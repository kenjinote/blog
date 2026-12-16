---
slug: content-credentials-c2pa-explained
title: "Content Credentials et C2PA : Prouver la provenance des images IA avec la cryptographie"
description: "La C2PA enregistre et permet de vérifier des déclarations de provenance ; elle ne détermine pas à elle seule si le contenu est vrai."
categories: ["technology", "security"]
tags: ["tech", "security", "c2pa", "ai"]
date: 2026-09-25T16:29:55+09:00
image: eyecatch.jpg
---

## 1. Contexte de la Content Authenticity Initiative (CAI) et de la C2PA

Ces dernières années, la technologie de synthèse d'images, de voix et de vidéos par l'IA générative a connu une évolution fulgurante. Si cette innovation technologique offre aux créateurs de nouveaux moyens d'expression, elle facilite également la création de deepfakes extrêmement sophistiqués, devenant un problème de société qui menace l'intégrité de l'espace informationnel. Face aux craintes de propagation de fausses nouvelles, de fraudes et de manipulation de l'opinion publique, garantir la fiabilité des contenus numériques est devenu une urgence.

Pour relever ce défi, Adobe a fondé la "Content Authenticity Initiative (CAI)" en 2019. La CAI cherche à faciliter l'enregistrement et la vérification de la provenance, plutôt qu'à décider si un média est "authentique". En 2021, Adobe, Arm, Intel, Microsoft et Truepic ont cofondé la "Coalition for Content Provenance and Authenticity (C2PA)" afin d'élaborer des spécifications techniques ouvertes pour enregistrer et vérifier les informations de provenance. La CAI soutient une communauté et des outils open source ; la C2PA élabore le standard technique.

## 2. Détection (Detection) vs Provenance (Provenance)

Dans la lutte contre les deepfakes, les approches se divisent généralement en deux catégories : la "détection" et la "preuve de provenance".

**La détection (Detection)** est une méthode d'analyse a posteriori utilisant des technologies d'analyse d'images ou des modèles d'IA pour vérifier si le contenu contient des traces de manipulation artificielle (frontières de pixels non naturelles, reflets de lumière contraires aux lois de la physique, etc.). Cependant, l'évolution des technologies de génération dépasse toujours les technologies de détection, créant un jeu du chat et de la souris. Il est mathématiquement difficile de détecter à 100% les fakes générés par des algorithmes inconnus.

En revanche, l'approche C2PA d'**enregistrement et de vérification de la provenance** signe cryptographiquement les déclarations et l'historique de traitement associés au contenu afin de détecter les modifications ultérieures. Une signature aide à vérifier l'intégrité des déclarations enregistrées et les justificatifs du signataire ; elle ne prouve ni la véracité d'un événement représenté ni l'exhaustivité du dossier. Dans les flux habituels, ces informations sont associées au contenu sous forme de métadonnées, qui peuvent être perdues. Certaines implémentations les combinent à un filigrane ; les deux méthodes ne se remplacent pas nécessairement.

## 3. Structure des données C2PA : Manifest Store, Ingredients, Assertions

Dans la spécification C2PA, les informations de provenance du contenu sont encapsulées dans une structure de données appelée "Manifest (Manifeste)". En cas d'historique de modifications multiples, ceux-ci sont regroupés dans un "Manifest Store".

- **Manifest Store** : Conteneur de Manifest associés à l'actif. En général, le dernier Manifest est considéré comme actif. Les Manifest associés aux ressources (Ingredients) peuvent aussi être conservés.
- **Manifest** : Ensemble d'informations concernant un événement de création ou d'édition unique.
- **Assertions** : Déclarations individuelles sur un actif, incluses dans un Manifest. Elles peuvent porter, par exemple, sur les outils ou appareils photo utilisés, les actions de modification et les liaisons cryptographiques avec le contenu. Les informations enregistrées dépendent du générateur et du flux de travail ; la présence du créateur, du lieu ou d'un indicateur de génération par IA n'est pas garantie.
- **Ingredients** : Informations de provenance des éléments utilisés lors de l'édition (images parentes, etc.). Si plusieurs images sont combinées, chaque image est enregistrée en tant qu'ingrédient dans le manifeste, formant un arbre généalogique complexe.

Le Manifest Store est sérialisé au format **JUMBF**, et de nombreuses Assertions standard sont sérialisées en CBOR conformément à la spécification. Certaines Assertions utilisent JSON ou JSON-LD. Les données de provenance C2PA ne sont donc pas toutes décrites en JSON-LD.

```mermaid
graph TD
    A["Original Photo (Manifest A)"] -- "Ingredient" --> C["Edited Image (Manifest C)"]
    B["AI Generated Element (Manifest B)"] -- "Ingredient" --> C
    C -- "Published" --> D["Final Content with Manifest Store"]
```

## 4. Liaison cryptographique : Hachage et détection des altérations

Une caractéristique importante de la C2PA est la liaison cryptographique des déclarations d'un Manifest à un actif. Un Manifest standard contient une liaison forte (hard binding) qui vérifie les données ou la structure de l'actif selon son format. Les fonctions de hachage servent à détecter les changements, pas à empêcher les altérations.

La liaison forte calcule le hachage des parties pertinentes de l'actif ; le Claim contient des références et les hachages des Assertions, puis le Claim Signature signe le Claim. Les détails de validation dépendent du format de fichier et du type d'Assertion. Un **arbre de Merkle (Merkle Tree)** n'est pas une structure universelle obligatoire pour toutes les images ou tous les Ingredients C2PA ; certaines méthodes de hachage pour les médias BMFF l'utilisent, par exemple.

Si des données couvertes par une liaison ou une déclaration signée sont modifiées après la signature, la validation de la liaison ou de la signature échoue. Cette vérification nécessite un validateur compatible C2PA ; l'affichage des résultats et l'évaluation de la confiance dépendent aussi de son implémentation et de sa configuration.

## 5. Infrastructure à clés publiques (PKI) et signatures électroniques

En plus de garantir la cohérence des données via les valeurs de hachage, des signatures électroniques sont utilisées pour prouver que le manifeste a été créé par une "entité de confiance (logiciel, appareil photo ou service de signature)".

La C2PA utilise des **certificats X.509** comme justificatifs des signataires. Les algorithmes pris en charge par la spécification comprennent ECDSA, RSA-PSS et Ed25519 ; la spécification actuelle inclut aussi l'algorithme de signature post-quantique ML-DSA. Les justificatifs et algorithmes acceptés dépendent de la version de la spécification et de la politique du validateur.

1. **Génération de la signature** : Le générateur signe le Claim à l'aide d'une clé privée. Signer n'est pas chiffrer : cela ne masque pas les informations.
2. **Justificatifs** : Un justificatif contenant la clé publique du signataire est associé à la signature. Avec les certificats X.509, la chaîne de certificats et les informations de révocation peuvent aussi être vérifiées.
3. **Validation** : Le validateur vérifie la signature et la liaison, puis évalue le signataire selon les ancres de confiance et les politiques qu'il a configurées. La C2PA n'impose ni liste de confiance unique ni politique commune à tous les validateurs.

Une signature acceptée peut montrer que le Claim a été signé avec une clé correspondant à un justificatif et que les données couvertes n'ont pas été modifiées depuis la signature. Elle ne prouve pas mathématiquement qu'une déclaration sur un produit ou une méthode de capture est vraie, ni que la scène réelle a été fidèlement enregistrée.

## 6. Intégration matérielle : signature à la capture et protection des clés

Outre la signature au niveau logiciel (par exemple, lors de l'exportation depuis un logiciel d'édition d'images), la mise en œuvre de la C2PA au niveau matériel sur l'appareil de capture, source de l'information, est considérée comme essentielle.

Certains flux de capture permettent à un appareil compatible de signer les informations de provenance au moment de la prise de vue. Une implémentation peut utiliser du matériel sécurisé ou un TEE pour protéger les clés, mais la spécification C2PA n'impose ni architecture d'appareil photo ni méthode particulière de protection des clés.

La signature au moment de la capture peut fournir une déclaration vérifiable sur le signataire ou le flux de capture. À elle seule, elle ne garantit ni que la scène réelle a été fidèlement enregistrée ni que l'image n'a pas été modifiée ensuite par une autre voie.

## 7. Méthode d'intégration : JUMBF (JPEG Universal Metadata Box Format)

Comment le Manifest Store généré et la signature cryptographique sont-ils stockés dans le fichier ? La C2PA utilise **JUMBF (ISO/IEC 19566-5)**, un format de conteneur standardisé, pour prendre en charge divers formats de fichiers (JPEG, PNG, WebP, MP4, etc.).

JUMBF est une norme qui définit des boîtes de métadonnées (Box) hiérarchiques et extensibles au sein des données binaires.
Par exemple, dans un fichier JPEG, le Manifest Store C2PA est intégré sous forme JUMBF dans des segments marqueurs `APP11`. Un logiciel non compatible avec la C2PA peut ne pas reconnaître ces données ; leur effet sur l'affichage et la conservation des métadonnées dépend donc de l'implémentation du logiciel.

## 8. Adoption dans le monde réel et défis (Real-world Adoption)

La prise en charge de la C2PA se développe dans les outils de création, les appareils photo, les validateurs et les services de diffusion. Son étendue et les informations visibles par les utilisateurs varient selon les produits. La présence d'informations de provenance dans un fichier et l'affichage d'explications cohérentes aux lecteurs sont deux enjeux distincts. L'adoption évolue ; toute affirmation sur un produit particulier devrait citer une source officielle et une date de vérification.

Un défi est la perte des métadonnées lors d'une recompression, d'une conversion de format ou d'un traitement visant à protéger la vie privée, qui peut empêcher d'obtenir les informations de provenance depuis le fichier. Le traitement varie selon le service et la suppression n'est donc pas systématique. La C2PA comprend des liaisons souples pour retrouver des versions dérivées et des mécanismes permettant de référencer des données de provenance externes, sans garantir la récupération de la provenance d'origine.

## 9. Vulnérabilités et mesures d'atténuation (Vulnerabilities and Mitigations)

Bien que la C2PA soit robuste d'un point de vue cryptographique, plusieurs vecteurs d'attaque sont envisageables pour l'ensemble du système.

1. **La faille analogique (Analog Hole)** : Le fait d'afficher une image prise avec un appareil compatible C2PA sur un moniteur et de la rephotographier avec un autre appareil. Ou encore, le fait de faire une capture d'écran d'une image signée C2PA. Cela rompt la provenance.
   * **Mesure d'atténuation** : Certaines conceptions combinent filigranes et liaisons souples. Ces techniques peuvent aider à retrouver des informations de provenance candidates, mais ne garantissent ni une correspondance exacte ni la récupération du dossier d'origine. Les filigranes peuvent aussi disparaître lors de copies ou de conversions, ou être détectés à tort.
2. **Compromission de certificat** : Si la clé privée utilisée pour la signature est divulguée, une personne malveillante peut se faire passer pour un outil légitime et attribuer de fausses informations de provenance.
   * **Mesure d'atténuation** : Vérifier la révocation des justificatifs selon l'infrastructure de confiance et utiliser des mécanismes permettant de valider la date de signature. Les méthodes et résultats dépendent du justificatif, de la liste de confiance et de la politique du validateur ; tous ne consultent pas les mêmes informations de révocation.
3. **Abus de l'UI/UX** : Profiter du fait que les utilisateurs font aveuglément confiance à la coche verte (l'icône des Content Credentials) pour attribuer un manifeste apparemment correct mais au contenu vide.
   * **Mesure d'atténuation** : Les visualiseurs devraient distinguer les résultats de signature, de liaison et de confiance, sans présenter la validité de la signature comme une preuve de la véracité du contenu.

## 10. Spécifications futures et perspectives (Future Specs)

Les spécifications C2PA continuent d'évoluer. Il convient de vérifier l'état des fonctions suivantes selon la version de la spécification et les implémentations, plutôt que de les présenter simplement comme des projets futurs.

- **Soft Binding (liaison souple)** : Des mécanismes comme les hachages perceptuels et les filigranes peuvent relier un Manifest à une version dérivée dont les bits diffèrent. Ils ne remplacent pas les liaisons fortes (hard bindings) pour démontrer l'intégrité, et les faux positifs restent possibles.
- **Vidéo et médias en direct** : Des spécifications existent aussi pour la vidéo et les médias en direct. Les codecs et les fonctions de génération ou de validation disponibles dépendent de la version de la spécification et de l'implémentation du produit.
- **Confidentialité et caviardage (Redaction)** : Un Claim ultérieur peut caviarder certaines Assertions. Les informations masquées ne sont généralement pas lisibles lors de la validation, mais le caviardage ne prouve ni leur contenu ni leur exactitude.

## Conclusion

Les Content Credentials et la C2PA ne déterminent pas si un média est vrai ; ce sont des spécifications permettant d'enregistrer et de valider des déclarations de provenance et des signatures associées au contenu. Les hachages et signatures numériques aident à vérifier l'intégrité des informations enregistrées et les justificatifs du signataire, mais ne garantissent pas automatiquement l'exactitude ou l'exhaustivité du dossier, ni qu'un événement réel s'est déroulé comme le montre l'image. Il faut examiner ce qui est affirmé, qui l'a signé et quelles informations n'ont pas été enregistrées.

## Références

- [C2PA Technical Specification 2.5](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html)
- [C2PA Content Credentials](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html)
- [Content Authenticity Initiative: How it works](https://contentauthenticity.org/how-it-works)

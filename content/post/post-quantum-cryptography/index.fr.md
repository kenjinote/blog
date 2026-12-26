---
title: '[PQC] La menace des ordinateurs quantiques et le panorama complet de la cryptographie post-quantique de nouvelle génération'
date: "2026-09-24T19:44:38+09:00"
slug: "post-quantum-cryptography"
tags: ["Technologie de chiffrement", "PQC", "Sécurité", "Technologie de nouvelle génération"]
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'La cryptographie à clé publique comporte le risque d''être déchiffrée à l''avenir avec l''application pratique des ordinateurs quantiques. Cet article explique en détail les mécanismes et l''importance de la technologie de sécurité de nouvelle génération, la ''Cryptographie Post-Quantique (PQC)'', développée pour contrer cette menace (problème Y2Q).'
---

## Introduction : La "menace" de l'informatique quantique pour la technologie de cryptographie

Dans HTTPS ainsi que dans certains systèmes de paiement et de messagerie en ligne, la cryptographie à clé publique aide à authentifier l’autre partie ou à établir une clé partagée. Des clés de session en sont ensuite dérivées, et les données sont généralement protégées par une cryptographie symétrique plus efficace. Les systèmes à clé publique comme RSA et la [cryptographie sur les courbes elliptiques (ECC)](/fr/p/elliptic-curve-cryptography-math-cpp/) restent des composants importants du monde numérique.

Ces méthodes de cryptographie reposent sur des problèmes mathématiques difficiles, tels que la "factorisation en nombres premiers de très grands nombres" et le "problème du logarithme discret", dont la résolution par les ordinateurs classiques actuels (y compris les supercalculateurs) prendrait un temps astronomique, garantissant ainsi leur sécurité. Cependant, avec la mise en pratique des **ordinateurs quantiques** , qui connaissent des progrès remarquables ces dernières années, cette prémisse sera fondamentalement renversée.

En 1994, Peter Shor a montré que [son algorithme](/fr/p/quantum-computing-shors-algorithm/) pouvait résoudre efficacement la factorisation entière et le logarithme discret avec un ordinateur quantique suffisamment grand et tolérant aux pannes. Cela menace les systèmes de chiffrement à clé publique et de signature comme RSA et ECC, dont la sécurité repose sur la difficulté de ces problèmes. Cela ne signifie pas que tout le chiffrement d’Internet serait cassé de la même façon : la cryptographie symétrique et les fonctions de hachage sont affectées différemment, et des mesures comme l’allongement des clés sont étudiées.

Encore plus préoccupante est l'existence d'une méthode d'attaque appelée "Harvest Now, Decrypt Later" (Récolter maintenant, déchiffrer plus tard : voler les données maintenant, les stocker, et les déchiffrer à l'avenir quand cela deviendra possible). Les données nécessitant une confidentialité sur plusieurs décennies, telles que les secrets d'État, la propriété intellectuelle des entreprises et les données biométriques personnelles, pourraient déjà faire l'objet de vols en vue d'un déchiffrement futur.

Pour faire face à cette crise sans précédent, des cryptographes et des instituts de recherche du monde entier concentrent leurs efforts pour développer la **cryptographie post-quantique (PQC : Post-Quantum Cryptography)** , une technologie de chiffrement de nouvelle génération capable de maintenir la sécurité même contre les attaques d'ordinateurs quantiques. Dans cet article, nous expliquerons en détail depuis les bases de la PQC jusqu'aux mécanismes de ses principaux algorithmes, ainsi que les dernières tendances de normalisation mondiale menées par l'Institut national des normes et de la technologie (NIST) des États-Unis.

---

## Qu'est-ce que la cryptographie post-quantique (PQC) ?

La cryptographie post-quantique (Post-Quantum Cryptography, PQC) est un terme générique désignant les algorithmes de chiffrement conçus pour fonctionner sur les ordinateurs classiques existants, tout en résistant aux attaques (comme l'algorithme de Shor) menées par de futurs ordinateurs quantiques à grande échelle.

La distribution quantique de clés (QKD) utilise des états quantiques pour aider deux parties à établir une clé partagée. Sous les hypothèses du protocole, une perturbation des signaux quantiques peut révéler certaines tentatives d’interception. En pratique, la QKD ne rend toutefois pas toute interception physiquement impossible : des défauts des appareils et des attaques par canal auxiliaire peuvent échapper à la détection, et le canal classique doit être authentifié. La QKD exige aussi du matériel spécialisé et souvent une fibre dédiée, avec des contraintes de coût et de distance. Voir la [présentation du NIST](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).

La PQC désigne, en revanche, des algorithmes cryptographiques conçus pour fonctionner sur des ordinateurs classiques. Ils peuvent être implémentés en logiciel, en matériel ou dans les deux, et la migration dépend du produit et de son environnement. L’intégration de la PQC dans l’infrastructure, les serveurs, les téléphones et les navigateurs existants exige de vérifier la compatibilité des protocoles, bibliothèques et modules cryptographiques, en plus des mises à jour logicielles nécessaires. Les fonctions à clé publique fondées sur RSA ou ECC sont migrées selon leurs usages.

---

## Les 4 principales approches mathématiques soutenant la PQC

Les schémas de PQC sont conçus à partir de familles de problèmes pour lesquels aucun algorithme classique ou quantique efficace n’est actuellement connu. Cela ne prouve pas leur sécurité face à l’informatique quantique, et la NP-difficulté d’un problème général ne suffit pas à garantir la sécurité d’un schéma particulier. L’évaluation porte sur la formulation précise, les paramètres et les cryptanalyses. Quatre grandes familles de constructions sont présentées ci-dessous.



### Approches principales de la cryptographie post-quantique (PQC)

```mermaid
graph LR
    PQC["Cryptographie post-quantique PQC"] --> L["Cryptographie fondée sur les réseaux Lattice-based"]
    PQC --> H["Cryptographie fondée sur le hachage Hash-based"]
    PQC --> M["Cryptographie multivariée Multivariate"]
    PQC --> C["Cryptographie fondée sur les codes Code-based"]
    
    L --> L1("FIPS 203: ML-KEM")
    L --> L2("FIPS 204: ML-DSA")
    
    H --> H1("FIPS 205: SLH-DSA")
    
    style PQC fill:#f9f,stroke:#333,stroke-width:2px
```

### 1. Cryptographie fondée sur les réseaux (Lattice-based Cryptography)

Un réseau est défini par des vecteurs de base ; trouver un point quelconque n’est pas le problème difficile. Les problèmes pertinents incluent la recherche du vecteur le plus court ou le plus proche et leurs variantes d’approximation. Aucun algorithme classique ou quantique efficace n’est connu pour les instances de grande dimension concernées. LWE ajoute de petites erreurs à des relations linéaires sur un corps fini, compliquant la récupération du secret ou la distinction d’échantillons bruités.

**Aperçu du mécanisme :** 
Imaginez un nombre infini de points disposés en réseau dans un espace à très haute dimension (des centaines à des milliers de dimensions). Trouver un point de réseau spécifique est facile en 2 ou 3 dimensions, mais avec des centaines de dimensions, aucun algorithme efficace n'a été découvert pour y parvenir, ni pour les ordinateurs classiques ni pour les quantiques. En particulier, le problème LWE exploite la propriété selon laquelle « ajouter intentionnellement un petit "bruit (erreur)" à un système d'équations linéaires rend considérablement plus difficile la déduction des variables originales ».

**Avantages :** 
- Applicable à la fois à l'échange de clés (KEM) et aux signatures numériques.
- Vitesse de traitement très rapide (parfois plus rapide que [RSA](https://kenji.blog/fr/p/modern-cryptography-public-key-hash-signature/) ou [ECC](/fr/p/elliptic-curve-cryptography-math-cpp/)).
- Bon équilibre avec des tailles de clé et de texte chiffré relativement petites.

La plupart des algorithmes actuellement normalisés par le NIST (tels que ML-KEM et ML-DSA) adoptent cette cryptographie basée sur les réseaux.

### 2. Cryptographie fondée sur le hachage (Hash-based Cryptography)

La cryptographie fondée sur le hachage est un algorithme PQC spécialisé dans les signatures numériques. Sa sécurité repose uniquement sur la résistance aux collisions et l'unidirectionnalité de "fonctions de hachage cryptographiques" sûres comme SHA-2 ou SHA-3.

**Aperçu du mécanisme :** 
Le point de départ est un schéma de signature à usage unique appelé "signature de Lamport (Lamport Signature)". En les regroupant dans une structure de données arborescente appelée "arbre de Merkle (Merkle [Tree](https://kenji.blog/fr/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/))", il devient possible d'effectuer plusieurs signatures avec une seule paire de clés.

**Avantages :** 
- Le fondement de la sécurité est extrêmement solide, avec une forte preuve que "c'est sûr tant que la fonction de hachage est sûre".
- Moins dépendant d'une structure mathématique, réduisant le risque de découvrir des méthodes de décryptage inattendues.

**Inconvénients :** 
- Ne peut pas être utilisé pour l'échange de clés (KEM), uniquement pour les signatures numériques.
- La taille de la signature a tendance à être grande.
- Il existe des approches "avec état (stateful)" et "sans état (stateless)" ; les méthodes avec état (comme XMSS) nécessitent une gestion stricte du nombre d'utilisations de la clé, ce qui les rend difficiles à implémenter.

Le NIST a normalisé "SLH-DSA (anciennement SPHINCS+)" en tant que signature basée sur le hachage sans état.

### 3. Cryptographie multivariée (Multivariate Cryptography)

Le problème MQ général — résoudre des systèmes d’équations quadratiques multivariées — est NP-difficile selon certaines formulations. Il s’agit toutefois d’un résultat de complexité dans le pire cas, qui ne démontre pas à lui seul la sécurité d’un cryptosystème particulier. La sécurité pratique dépend de la génération des instances et des clés publiques, des paramètres et des attaques connues. Des propositions antérieures comme Rainbow ont été cassées par des attaques classiques.

**Aperçu du mécanisme :** 
L'expéditeur crée un texte chiffré (ou une signature) en substituant le texte clair (ou la valeur de hachage) dans une équation complexe à plusieurs variables fournie en tant que clé publique. Le destinataire légitime possède une "information cachée (trappe)" sous forme de clé secrète permettant de transformer facilement la structure de l'équation sous une forme soluble, et l'utilise pour déchiffrer (ou vérifier la signature).

**Avantages :** 
- La taille de la signature est très petite.
- La vitesse de vérification de la signature est extrêmement rapide. Convient aux appareils IoT aux ressources limitées.

**Inconvénients :** 
- La taille de la clé publique est très grande (peut atteindre des dizaines à des centaines de kilo-octets).
- Dans le passé, des algorithmes prometteurs (comme Rainbow) ont été compromis par des attaques classiques, ce qui rend la confiance en leur sécurité plus difficile à établir que pour d'autres méthodes.

### 4. Cryptographie fondée sur les codes (Code-based Cryptography)

La cryptographie fondée sur les codes applique à la cryptographie la théorie des "codes correcteurs d'erreurs" utilisés pour corriger les erreurs sur les canaux de communication. La "cryptographie de McEliece", proposée en 1978, est la plus célèbre et l'une des plus anciennes du domaine de la PQC.

**Aperçu du mécanisme :** 
Le décodage général de syndrome est NP-difficile selon les formulations usuelles, mais il s’agit d’un résultat dans le pire cas. La sécurité cryptographique dépend aussi de la résistance aux attaques visant les distributions concrètes utilisées, par exemple des codes générés aléatoirement. Les variantes de McEliece sont évaluées selon leurs codes, paramètres et attaques classiques ou quantiques connues.

**Avantages :** 
- Les variantes de McEliece sont étudiées depuis leur proposition en 1978, mais cela ne constitue pas une garantie de sécurité. À ce jour, aucune attaque pratique connue ne casse les variantes dotées de paramètres adaptés ; les analyses se poursuivent et de nouveaux résultats pourraient modifier l’évaluation.
- Le traitement du chiffrement et du déchiffrement est rapide.

**Inconvénients :** 
- La taille de la clé publique est énorme (peut atteindre plusieurs mégaoctets). Par conséquent, il est difficile de l'utiliser dans des environnements où la bande passante ou la mémoire sont limitées (comme le handshake TLS).

---

## Dernières tendances de la normalisation de la PQC par le NIST

L'Institut national des normes et de la technologie (NIST) des États-Unis a lancé un appel public mondial en 2016 pour les algorithmes de cryptographie post-quantique de nouvelle génération, menant des évaluations rigoureuses sur plusieurs années.

En 2024, le NIST a finalement annoncé les trois algorithmes suivants en tant que normes fédérales de traitement de l'information (FIPS) officielles. Cela fournit une base solide aux organisations du monde entier pour commencer leur implémentation en environnement de production.

### Normes FIPS établies (2024)

1. **FIPS 203: ML-KEM (anciennement : CRYSTALS-Kyber)** 
   - **Utilisation :** Mécanisme d'encapsulation de clé (KEM) / Établissement d'un secret partagé
   - **Technologie de base :** Cryptographie fondée sur les réseaux (Module-LWE)
   - **Caractéristiques :** FIPS 203 normalise un KEM qui établit un secret partagé. Le protocole de communication dérive de ce secret des clés symétriques pour chiffrer les données. Cette norme peut servir à intégrer la PQC dans des protocoles comme TLS et la messagerie sécurisée.

2. **FIPS 204: ML-DSA (anciennement : CRYSTALS-Dilithium)** 
   - **Utilisation :** Signature numérique
   - **Technologie de base :** Cryptographie fondée sur les réseaux (Module-LWE)
   - **Caractéristiques :** Norme principale pour les signatures numériques. Permettant un traitement efficace, elle deviendra la nouvelle norme pour toutes les applications de signature électronique, telles que la signature de logiciels et l'authentification de documents.

3. **FIPS 205: SLH-DSA (anciennement : SPHINCS+)** 
   - **Utilisation :** Signature numérique
   - **Technologie de base :** Cryptographie fondée sur le hachage (sans état)
   - **Caractéristiques :** Joue un rôle crucial car il sert de sauvegarde au cas où des vulnérabilités seraient découvertes dans la cryptographie sur les réseaux à l'avenir. Bien que la taille de la signature soit plus grande, elle convient aux applications nécessitant une fiabilité à long terme.

### La recherche d'une plus grande diversité

En mars 2025, le NIST a sélectionné HQC comme KEM supplémentaire pour compléter ML-KEM, fondé sur les réseaux ; la norme FIPS pour HQC est encore en préparation. FALCON est également en cours de développement sous la désignation FIPS 206. En octobre 2026, le NIST a publié IR 8547, une feuille de route prévoyant le retrait progressif des algorithmes vulnérables à l’informatique quantique de ses normes d’ici 2035, avec une migration plus précoce pour les systèmes à haut risque. Voir l’[état de la PQC au NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) et le [résumé d’IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).
---

## Scénarios de transition vers la PQC et défis : L'importance de la "Crypto-Agilité"

Avec la publication de normes officielles par le NIST, les agences gouvernementales, les institutions financières et les entreprises technologiques du monde entier accélèrent leur migration (transition) des systèmes existants [RSA](https://kenji.blog/fr/p/modern-cryptography-public-key-hash-signature/)/[ECC](/fr/p/elliptic-curve-cryptography-math-cpp/) vers la PQC. Les directives d'organismes tels que la NSA (Agence nationale de sécurité américaine) recommandent également d'achever cette migration rapidement.

### Adoption d'une approche hybride

Étant donné que les algorithmes PQC sont nouveaux, ils n'ont pas subi l'épreuve du temps contrairement aux cryptographies classiques. En tenant compte du risque de bugs cachés dans l'implémentation ou de la découverte de nouvelles méthodes d'attaque, une **"approche hybride"** est recommandée pendant la période de transition. Il s'agit d'une méthode d'échange de clés combinant une cryptographie existante éprouvée (ex. : ECDHE) et une nouvelle PQC (ex. : ML-KEM). Actuellement, les principaux navigateurs et services cloud adoptent rapidement cette méthode à titre expérimental.

### Réalisation de la crypto-agilité (Crypto-Agility)

Ce dont les entreprises et les développeurs de systèmes devront être le plus conscients à l'avenir, c'est d'assurer la **"crypto-agilité (Crypto-Agility)"** . Il est essentiel de concevoir une architecture flexible permettant d'échanger et de mettre à jour rapidement les algorithmes de chiffrement sans arrêter le système, au cas où des failles seraient découvertes dans un algorithme ou si de nouvelles normes apparaissaient à l'avenir.

La création d'un inventaire cryptographique (CBOM : Cryptography Bill of Materials) pour identifier avec précision "où", "quelle cryptographie" et "dans quel but" est utilisée au sein des systèmes de l'entreprise constitue une première étape importante vers la migration PQC.

---

## Conclusion : Se préparer au futur "Q-Day"

L'évolution de l'informatique quantique apportera d'énormes avantages à l'humanité, mais elle représente également la plus grande menace pour la sécurité cryptographique qui constitue le fondement de notre société numérique actuelle. La cryptographie post-quantique (PQC) n'est plus un "thème de recherche d'un futur lointain". Après avoir franchi l'étape de la publication des normes FIPS par le NIST, la PQC est entrée dans une véritable phase d'"implémentation et de migration".

Pour se préparer aux attaques « récolter maintenant, déchiffrer plus tard », les organisations qui traitent des données devant rester confidentielles pendant de nombreuses années devraient commencer par inventorier les usages cryptographiques, cartographier les dépendances et planifier la migration. Les priorités et les délais doivent tenir compte de la durée de confidentialité requise, du risque système et des contraintes de migration ; ils ne sont pas identiques partout. IR 8547 du NIST décrit une transition jusqu’en 2035, plus rapide pour les systèmes à haut risque.


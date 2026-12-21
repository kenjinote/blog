---
title: "Science des cultures génétiquement modifiées et édition génomique : Principes moléculaires, biosécurité, cadres juridiques et sécurité alimentaire future"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "Livre blanc scientifique et stratégique sur les OGM et l'édition génomique par CRISPR-Cas9 en agriculture. Mécanismes d'Agrobacterium, toxines Bt, équivalence en substance, flux de gènes, approches réglementaires comparées et défis alimentaires à l'horizon 2050."
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## Introduction : Les biotechnologies végétales en contexte

Les cultures ont évolué au fil des millénaires sous l’effet de la sélection, des croisements et des pratiques agricoles. La domestication a modifié des caractères et la fréquence de variantes génétiques, mais elle ne consistait pas à réécrire délibérément le génome au sens moderne ; ses résultats variaient aussi selon les cultures et les milieux.

Les techniques d’ADN recombinant puis l’édition du génome ont offert des moyens différents d’étudier et de développer des caractères. Le résultat d’une édition dépend de la cible, de l’outil, de la réparation cellulaire et de la sélection des plantes. Une méthode ciblée ne garantit pas que chaque changement soit parfaitement précis ou exempt d’effets imprévus.

Ces technologies soulèvent des questions sur les mécanismes biologiques, la sécurité propre à chaque produit, les effets environnementaux, l’économie et la réglementation. Les opinions du public ne s’expliquent pas par les connaissances seules. Cet article examine les données, leur contexte et leurs limites, sans généraliser les bénéfices ou les risques à tous les produits.

```mermaid
flowchart TD
    BIO["Vue d’ensemble"]
    BIO --> M1["Mécanismes moléculaires"]
    BIO --> M2["Sécurité des produits et environnement"]
    BIO --> M3["Économie et réglementation"]
    BIO --> M4["Agriculture et climat"]
    M1 & M2 & M3 & M4 --> S["Données, contexte et limites"]
```

---

## Chapitre 1 : Histoire de l’amélioration des plantes et principes de l’ADN recombinant

### 1.1 Domestication, croisements et mutations induites

Depuis le début de l’agriculture, les humains sélectionnent les plantes pour des caractères comme le rendement, le goût ou la facilité de récolte. Le maïs a été domestiqué à partir de la téosinte ; une modification du régulateur transcriptionnel *tga1* a contribué à exposer les grains auparavant enfermés dans des glumes dures. La domestication ne s’explique toutefois pas par un seul gène, mais par l’accumulation de changements génétiques et de sélection. ([Wang et al., Nature 2005](https://www.nature.com/articles/nature03863))

En croisement, les sélectionneurs accouplent des lignées parentales et choisissent des caractères souhaités parmi les descendants. L’hétérosis, par lequel un hybride F1 peut dépasser ses parents pour certains caractères, a contribué aux gains de productivité de certaines cultures. Le transfert de gènes par croisement est généralement limité aux espèces et ressources de sélection compatibles ; des croisements éloignés et des techniques comme le sauvetage d’embryons peuvent parfois franchir des barrières. Une région voisine indésirable peut accompagner un gène recherché (traînée de liaison), mais cela n’est ni inévitable ni résolu dans un délai fixe.

La sélection par mutation induit une variation génétique par irradiation ou agents chimiques, puis sélectionne les variants utiles dans une population. Elle ne vise pas à l’avance une mutation précise ; la sélection, puis si nécessaire le croisement et l’évaluation, font partie du processus. Elle ne détruit pas uniformément tout le génome : les plantes porteuses de changements indésirables peuvent être écartées. La base FAO/AIEA recense les variétés mutantes que les pays participants ont déclarées officiellement diffusées. ([Base FAO/AIEA des variétés mutantes](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["Plantes sauvages"] --> SEL["Domestication et sélection : caractères de récolte et des grains"]
 SEL --> CROSS["Croisements : sélection de matériel compatible"]
 CROSS --> MUT["Mutagenèse : sélection de variations induites"]
 MUT --> RDNA["ADN recombinant : introduire une construction conçue"]
 RDNA --> EDIT["Édition du génome : modifier des sites ciblés ; résultat selon la méthode"]
```

### 1.2 Outils de l’ADN recombinant

La technologie de l’ADN recombinant a permis d’assembler in vitro des fragments d’ADN et de créer des molécules capables de se répliquer et de se maintenir dans des cellules. Les enzymes de restriction reconnaissent et coupent des séquences précises ; leurs sites de reconnaissance et les extrémités produites varient, et toutes ne reconnaissent pas des séquences palindromiques. Les ligases relient les extrémités de l’ADN par des liaisons covalentes ; selon l’enzyme, leur cofacteur peut être l’ATP ou le NAD+. Des plasmides et des phages peuvent servir de vecteurs pour transporter l’ADN dans des cellules hôtes et permettre sa réplication ou son maintien.

En 1973, Stanley Cohen, Annie Chang, Herbert Boyer et Robert Helling ont assemblé in vitro des fragments coupés par des enzymes de restriction provenant de plasmides distincts, puis introduit des plasmides recombinants fonctionnels dans *E. coli*. L’expérience a montré qu’il était possible de combiner du matériel génétique d’origines différentes et de le maintenir dans des bactéries ; elle ne signifiait pas qu’une technologie générale permettant de transférer exactement comme prévu n’importe quel gène unique était déjà au point. ([Cohen et al., PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 Méthodes de transfert d’ADN dans les plantes : Agrobacterium et biolistique

Deux méthodes représentatives d’introduction d’ADN dans les plantes sont le transfert médié par *Agrobacterium* et le bombardement de particules. Leur disponibilité et leur efficacité dépendent de l’espèce, de la variété, du tissu et du protocole.

#### ① Transformation médiée par *Agrobacterium tumefaciens*

Certaines souches d’*Agrobacterium* transfèrent le T-DNA d’un plasmide Ti dans les cellules végétales et peuvent provoquer la galle du collet. La transformation emploie des souches et vecteurs désarmés, privés des régions tumorales ; le gène d’intérêt est placé entre les bordures du T-DNA. Les produits des gènes *vir* contribuent à former et transférer le T-DNA simple brin. Celui-ci atteint le noyau et peut s’intégrer au hasard au génome ; le mécanisme ne se réduit pas à une voie unique. ([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/), [van Kregten et al. 2016](https://www.nature.com/articles/nplants2016164))

Les premiers travaux portaient surtout sur les dicotylédones, mais la transformation du riz par *Agrobacterium* a été publiée en 1994. La méthode est maintenant utilisée sur de nombreuses cultures, y compris des monocotylédones. Son efficacité dépend toujours de la variété et des conditions expérimentales ; elle n’est pas uniformément élevée ni à faible nombre de copies. ([Hiei et al. 1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["Agrobacterium modifié"] --> TDNA["Formation et transfert du T-DNA"]
TDNA --> NUC["Entrée dans le noyau et intégration aléatoire"]
NUC --> CALLUS["Culture de tissus et régénération"]
CALLUS --> SELECT["Sélection et évaluation des cellules transformées"]
```

#### ② Bombardement de particules (canon à gènes)

Cette méthode physique accélère vers le tissu végétal des particules, souvent d’or ou de tungstène, recouvertes d’ADN. Sanford et ses collègues en ont décrit une première forme en 1987. Particules, appareil et conditions varient selon le protocole ; aucune taille ni pression n’est universelle. L’intégration est variable et peut produire des insertions complexes. La méthode a aussi largement servi à transformer les plastes, dont les chloroplastes. ([Sanford et al. 1987](https://doi.org/10.1080/02726358708904533), [Ye et al. 1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 Cassettes d’expression
Une cassette peut comprendre un promoteur, une séquence codante, une région de terminaison/traitement de l’ARN et un marqueur de sélection. L’optimisation des codons ne garantit pas à elle seule une expression plus élevée ; certains dispositifs permettent ensuite d’éliminer un marqueur, mais ce n’est pas universel.

---

## Chapitre 2 : Biochimie des caractères transgéniques majeurs

### 2.1 Tolérance aux herbicides : glyphosate et glufosinate

Les cultures tolérantes peuvent simplifier le désherbage dans les conditions d’utilisation autorisées. L’efficacité dépend de la culture, des adventices, du produit et de l’application ; la dépendance répétée à un même mode d’action peut sélectionner des adventices résistantes.

#### ① Tolérance au glyphosate

Le glyphosate inhibe l’EPSPS de la voie du shikimate, utilisée par les plantes et de nombreux microorganismes pour synthétiser les acides aminés aromatiques. L’EPSPS utilise le S3P et le PEP. Le glyphosate se lie au site du PEP : il est compétitif vis-à-vis du PEP et incompétitif vis-à-vis du S3P. Les animaux n’ont pas cette voie et obtiennent ces acides aminés par l’alimentation. ([Étude structurale](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Les cultures Roundup Ready expriment CP4-EPSPS d’*Agrobacterium* sp. souche CP4. Cette enzyme est moins sensible au glyphosate et peut conserver son activité ; la culture le tolère donc dans les conditions autorisées, sans en être totalement immunisée. ([Étude CP4-EPSPS](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["Phosphoénolpyruvate (PEP)"] & S3P["Shikimate-3-phosphate (S3P)"] --> ENZEnzyme EPSPS
GLY["Glyphosate"] -. "se lie au site PEP et inhibe" .-> ENZ
ENZ -- "l’inhibition perturbe la voie" --> ARO["réduction de la synthèse d’acides aminés aromatiques"]
CP4["CP4-EPSPS introduite"] -- "moins sensible au glyphosate" --> BYPASS["Tolérance dans les conditions autorisées"]
```

#### ② Tolérance au glufosinate

Le glufosinate est apparenté à la phosphinothricine (PPT) microbienne et inhibe la glutamine synthétase (GS), impliquée dans l’assimilation de l’azote par les plantes. Cela peut entraîner une accumulation d’ammoniac et une baisse de glutamine. ([Évaluation EPA de PAT](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

Les gènes introduits *pat* et *bar* codent la PAT. Avec l’acétyl-CoA, elle N-acétyle le PPT et le transforme en produit qui n’inhibe pas la GS. *pat* est associé à *Streptomyces viridochromogenes* et *bar* à *S. hygroscopicus*. ([Évaluation FAO](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 Résistance aux insectes : Toxines Cry de Bacillus thuringiensis

Les cultures Bt expriment des protéines Cry insecticides dérivées de la bactérie du sol *Bacillus thuringiensis* et peuvent lutter contre des ravageurs cibles sensibles. Selon la culture, la pression des ravageurs et la gestion locale, elles peuvent réduire certaines applications d’insecticides chimiques. La lutte intégrée, la gestion de la résistance et l’évaluation des effets sur les organismes non ciblés restent nécessaires. ([EPA : cultures Bt et gestion de la résistance](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

Pour certaines protéines Cry, le précurseur cristallin ingéré est solubilisé ou transformé dans l’intestin moyen de l’insecte cible ; la protéine active interagit ensuite avec des composants de surface cellulaire. Dans une étude sur Cry1Ab, la liaison à un récepteur de type cadhérine a favorisé le clivage protéolytique et la formation d’un prépore oligomérique. La formation de pores est un modèle représentatif ; récepteurs et mécanismes varient selon les protéines Cry et les espèces cibles. Une atteinte de l’intestin peut influer sur l’alimentation et la survie, mais la réponse et sa chronologie ne se généralisent pas à tous les Cry et insectes. ([Étude primaire sur Cry1Ab](https://pubmed.ncbi.nlm.nih.gov/11904158/))

La sécurité ne peut être établie par une seule affirmation, par exemple que toutes les protéines sont immédiatement détruites par l’acide gastrique ou que les organismes non ciblés n’ont aucun récepteur pertinent. Chaque culture et caractère sont évalués pour la toxicité et l’allergénicité de la protéine introduite, la composition alimentaire, l’expression, l’exposition alimentaire et environnementale ainsi que les effets pertinents sur les organismes non ciblés. ([Guide de l’EPA sur l’évaluation des risques pour les arthropodes non ciblés](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["Des larves sensibles consomment du tissu Bt"] --> PROCESS["L’activation de Cry varie selon toxine, insecte et intestin"]
 PROCESS --> BIND["Cry actif peut se lier aux récepteurs d’insectes sensibles"]
 BIND --> MODE["Voie représentative : oligomérisation et pores membranaires"]
 MODE --> EFFECT["Une atteinte intestinale peut influer sur alimentation et survie"]
 MAMMAL["Exposition des mammifères : évaluer au cas par cas"]
```

### 2.3 Résistance virale et biofortification
- **Papayes Rainbow et SunUp** : elles expriment un gène de protéine de capside du PRSV et ont montré une résistance à plusieurs isolats hawaïens. Le silençage post-transcriptionnel dépendant de la séquence y contribue ; cela ne signifie pas une immunité complète contre toutes les souches.
- **Riz doré** : il a été conçu pour produire du β-carotène, précurseur de la vitamine A, dans l’endosperme. La version de *psy* varie entre les premières lignées et Golden Rice 2 ; *crtI* est d’origine bactérienne. Une évaluation de sécurité ne démontre pas à elle seule une réduction des carences dans une population ; l’effet dépend aussi de la consommation et de la biodisponibilité.

Sources: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 Biofortification : riz doré

La carence en vitamine A est un problème de santé publique dans certaines régions d’Afrique et d’Asie du Sud-Est. L’endosperme du riz blanchi contient très peu de β-carotène, une provitamine A. L’OMS estime que 250 000 à 500 000 enfants carencés deviennent aveugles chaque année. ([OMS](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

Le riz doré vise à produire du β-carotène dans l’endosperme. Les premières lignées utilisaient *psy* de la jonquille et *crtI* de *Pantoea ananatis* (anciennement *Erwinia uredovora*). Golden Rice 2 a utilisé *psy* du maïs pour accroître les caroténoïdes. CrtI catalyse des étapes du phytoène vers le lycopène ; les enzymes propres au riz peuvent ensuite transformer le lycopène en β-carotène. ([Étude initiale](https://pubmed.ncbi.nlm.nih.gov/11880581/), [étude Golden Rice 2](https://www.nature.com/articles/nbt1082))

L’organisme convertit le β-carotène en vitamine A, mais la quantité disponible dépend aussi de la préparation et du régime alimentaire. Santé Canada n’a pas évalué si GR2E réduit la carence dans une population. C’est une source potentielle de provitamine A, pas un remède démontré ni une quantité garantie par portion. ([Évaluation de GR2E](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["Diphosphate de géranylgéranyle (GGPP)"] -- "psy" --> PHY["Phytoène"]
PHY -- "crtI" --> LYCO["Lycopène"]
LYCO -- "enzymes du riz" --> BETA["β-carotène"]
BETA --> VITA["Vitamine A ; disponibilité liée à l’alimentation"]
```

### 2.5 Tolérance à la sécheresse : maïs MON 87460
Le maïs commercial MON 87460 (DroughtGard) exprime le gène *cspB* de la bactérie du sol *Bacillus subtilis*. La protéine CSPB, qui se lie à l’ARN, est censée contribuer à sa stabilisation et au maintien de la fonction cellulaire sous stress ; le mécanisme détaillé de tolérance à la sécheresse dans la culture n’est toutefois pas entièrement établi. ([évaluation de l’Agence canadienne d’inspection des aliments](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

Lors d’essais au champ menés de 2009 à 2011, le rendement moyen en grain était supérieur de 6 % à celui du témoin conventionnel en conditions de disponibilité en eau limitée. Ce résultat était associé à une croissance foliaire et une consommation d’eau moindres autour de l’apparition des soies, ainsi qu’à des changements de croissance de l’épi et du nombre de grains. Aucune différence constante n’a été observée avec une irrigation suffisante. MON 87460 peut aussi subir des pertes de rendement en cas de manque d’eau, notamment pendant la floraison et le remplissage des grains ; les données ne démontrent pas le maintien systématique de la photosynthèse ni une prévention complète des dommages dus à la sécheresse. ([étude au champ](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## Chapitre 3 : Différenciation fondamentale : OGM vs Édition génomique CRISPR

## Chapitre 3 : Édition ciblée du génome
### 3.1 Modification ciblée

« OGM classique » et « édition du génome » ne sont pas deux catégories uniformes et mutuellement exclusives. On distingue ici la transformation courante qui introduit de l’ADN des méthodes qui modifient une séquence choisie avec une nucléase ciblée. Lors d’une transformation, la position d’insertion et le nombre de copies peuvent ne pas être entièrement maîtrisés ; les lignées obtenues sont donc sélectionnées et caractérisées. L’édition vise une région choisie, mais les réparations varient ; les changements hors cible et les altérations importantes au site ciblé peuvent aussi nécessiter une évaluation. ([Évaluation par l’EFSA des plantes éditées](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| Critère | Transformation courante avec ADN introduit | Exemples d’édition ciblée du génome |
| :--- | :--- | :--- |
| **Conception de la modification** | Ajoute une séquence ou un caractère avec de l’ADN introduit ; la position d’insertion peut être difficile à maîtriser selon la méthode. | Modifie une région choisie avec une nucléase ou un autre outil. SDN-1/2/3 diffèrent par l’emploi d’un modèle et l’insertion d’ADN. |
| **ADN étranger** | L’ADN introduit reste souvent dans la lignée finale ; une cisgenèse provenant d’un donneur sexuellement compatible est aussi possible. | Certaines méthodes n’utilisent pas d’ADN étranger, mais le mode d’apport et les croisements influent sur ce qui subsiste. Il faut vérifier la lignée finale. |
| **Nature de la modification** | Le site d’insertion, le nombre de copies et l’expression peuvent varier selon la lignée et sont caractérisés pour chacune. | Certaines modifications sont d’un type pouvant aussi apparaître naturellement ou par sélection conventionnelle, mais la mutation précise et son effet biologique ne sont pas automatiquement identiques. |
| **Détection et origine** | Les séquences introduites ou leurs jonctions peuvent souvent être détectées lorsqu’elles sont connues. | La séquence seule ne révèle pas toujours comment une petite variante a été créée. Détection et détermination de l’origine sont deux questions distinctes ; les dossiers et la validation comptent aussi. |

Cibler un site ne signifie pas que chaque résultat soit parfaitement prévisible ni que la méthode garantisse la sécurité. L’évaluation doit porter sur le produit final et son usage prévu.

### 3.2 ZFN, TALEN et CRISPR-Cas
ZFN et TALEN reconnaissent la cible par des protéines ; CRISPR-Cas utilise un ARN guide. SpCas9 requiert généralement un PAM tel que NGG, tandis que d’autres Cas ont d’autres exigences.


Ces nucléases coupent des sites choisis de l’ADN, puis la réparation cellulaire produit les modifications. La conception, la délivrance, l’efficacité et les changements involontaires doivent être évalués pour chaque application ; la spécificité n’est pas toujours garantie. L’étude de 2012 a montré Cas9, issu d’un système CRISPR bactérien, comme une enzyme de coupure de l’ADN programmable par ARN.
Sources: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 Catégories SDN et réglementation

Les catégories SDN décrivent des façons de concevoir des éditions par nucléase ciblée, sans correspondre partout terme à terme aux catégories juridiques.

| Catégorie | Modèle de réparation | Résultat typique | Précision |
| :--- | :--- | :--- | :--- |
| **SDN-1** | Aucun | La réparation au site de coupure peut produire de petites insertions ou délétions. | Leur taille varie ; vérifier si l’ADN de délivrance subsiste dans la lignée finale. |
| **SDN-2** | Modèle court | Petite modification guidée par le modèle. | Vérifier le type de modèle et la séquence finale. |
| **SDN-3** | Fragment d’ADN plus grand | Insertion d’ADN à un site choisi. | Selon l’origine et la conception, le résultat peut être cisgénique ou transgénique. |

La réglementation varie selon la juridiction, le produit final, l’ADN résiduel et l’usage. L’UE a adopté le 17 juin 2026 des règles pour les plantes issues de mutagenèse ciblée et de cisgenèse ; elles sont entrées en vigueur le 16 juillet 2026 et s’appliqueront le 17 juillet 2028. D’ici là, les règles actuelles sur les OGM restent applicables ; des actes d’exécution sont en préparation. ([Commission européenne : législation](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

Le Japon publie des notifications d’aliments édités, notamment une tomate à teneur accrue en GABA et une daurade à partie comestible augmentée. Une notification ou une variation de composition ne prouve pas à elle seule un bénéfice pour la santé. ([Liste du ministère japonais de la Santé](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 Édition de bases et prime editing
Les éditeurs de bases visent souvent C→T ou A→G sans provoquer volontairement de cassure double brin ; un nick, des changements voisins dans la fenêtre d’édition et des effets hors cible restent possibles. Le prime editing associe Cas9 nickase, transcriptase inverse et pegRNA pour introduire substitutions, insertions ou délétions, avec une efficacité et des sous-produits variables selon l’organisme et la cible.

Sources: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 Exemples et limites
Le Japon publie des notifications de tomate riche en GABA et de poissons édités pour modifier croissance ou part comestible ; une hausse de composant ne prouve pas un bénéfice clinique. En 2016, l’USDA-APHIS a estimé qu’un champignon anti-brunissement décrit dans une demande précise n’était pas réglementé par les règles phytosanitaires alors administrées par l’agence ; ce n’est ni une approbation générale de sécurité ni une exemption mondiale. Réduire certains allergènes ne prouve pas l’absence d’allergènes ou la sécurité pour tous ; la maladie cœliaque n’est pas une allergie ordinaire au blé.

Sources: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## Chapitre 4 : Tendances mondiales et impacts socio-économiques
Selon ISAAA, plus de 20 cultures biotechnologiques/GM ont été cultivées dans 31 pays en 2024 ; les États-Unis ont déclaré la plus grande superficie, soit 79,9 millions d'hectares. Cette valeur relève d'une série de données précise et ne se compare pas directement aux estimations reposant sur d'autres définitions ou périmètres de cultures. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/) ; [synthèse ISAAA pour 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

Pour 1996–2020, PG Economics estime le gain cumulé de revenu agricole à 261,3 milliards de dollars : 72 % seraient attribuables aux gains de rendement/production et 28 % à la baisse des coûts. Le rapport estime aussi, sur la même période, une baisse de 748,6 millions de kg (7,2 %) de matières actives pesticides et un EIQ inférieur de 17,3 % par rapport à un scénario conventionnel modélisé. Ce sont des estimations dépendant des méthodes et hypothèses du rapport, pas des effets mesurés universellement. Le semis direct n'est pas propre aux systèmes GM ; les effets sur le sol et le carbone dépendent du lieu et des pratiques. ([rapport de PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf) ; [analyse évaluée par les pairs sur les pesticides](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

La concentration varie selon la culture, le pays, l'année et la définition du marché. Le droit de ressemer des graines récoltées dépend du droit national, de la protection des variétés ou des brevets et des conditions d'achat ; il n'existe pas d'interdiction unique applicable à tous les agriculteurs et semences GM. ([OCDE](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html) ; [FAQ de l'UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## Chapitre 5 : Innocuité sanitaire et consensus scientifique
**Équivalence en substance** : Chaque aliment est évalué au cas par cas par comparaison avec un équivalent conventionnel approprié, en tenant compte des changements voulus et non voulus. Cette comparaison ne garantit pas automatiquement l’absence de risque.
**Toxicité et allergénicité** : Les données et essais complémentaires dépendent du produit et du caractère introduit. L’évaluation de l’allergénicité combine plusieurs indices ; une recherche de séquence ou une digestion à la pepsine ne prédit pas à elle seule une allergie. Il n’existe pas de règle universelle de dégradation complète en deux minutes.
**Lecture des données** : Le rapport 2016 des National Academies des États-Unis n’a pas trouvé de preuve étayée d’une différence de risque pour la santé entre les cultures modifiées alors commercialisées et les cultures conventionnelles, tout en reconnaissant les limites pour détecter les effets subtils ou à long terme. L’OMS demande une évaluation au cas par cas, sans généralisation à tous les aliments GM.
- **Interpréter deux études souvent citées** : La Royal Society a jugé l'étude de Pusztai méthodologiquement défaillante et impropre à toute conclusion ; l'article de Séralini a été rétracté en 2013, les données ayant été jugées non concluantes et ses conclusions peu fiables. Cela ne constitue pas une preuve de fraude et ne permet pas de généraliser à tous les aliments GM.

---

## Chapitre 6 : Biosécurité et risques écologiques
- **Protocole de Cartagena** : La procédure d’accord préalable s’applique en principe avant le premier mouvement transfrontière intentionnel d’un OVM destiné à être introduit délibérément dans l’environnement du pays importateur. Des règles ou exceptions différentes concernent l’alimentation, la transformation, le transit et l’utilisation confinée.
- **Organismes non ciblés** : Les évaluations américaines ont estimé faible ou négligeable, dans les conditions étudiées, le risque pour les populations de monarques lié au pollen de certains événements de maïs Bt. Cette conclusion ne vaut pas pour tous les événements, insectes ou milieux.
- **Flux de gènes** : Les croisements dépendent de l’espèce, des apparentés compatibles et du lieu. Des repousses et des croisements de colza ont été documentés ; leur fréquence et leurs effets écologiques doivent être évalués séparément. Les distances d’isolement varient.
- **Gestion de la résistance** : La répétition d’herbicides aux modes d’action similaires peut sélectionner des adventices résistantes. Les refuges non-Bt peuvent ralentir la résistance sous certaines hypothèses, sans la prévenir à coup sûr ; les exigences varient selon le caractère, le ravageur et la région.

## Chapitre 7 : Comparaison des systèmes réglementaires

### 4.1 Indicateurs d’adoption de l’ISAAA

Le rapport et le résumé de l’ISAAA indiquent qu’en 2024, plus de 20 cultures biotechnologiques/GM étaient cultivées dans 31 pays. Les États-Unis ont déclaré la plus grande superficie, soit 79,9 millions d’hectares. Ce chiffre appartient à une série de rapports précise pour 2024 ; il ne se compare pas directement à des estimations fondées sur d’autres définitions ou ensembles de cultures. Les superficies et parts de 2019 présentées ensuite sont historiques, et non des taux actuels. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/), [résumé 2024 par culture et pays](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 Principaux pays producteurs

Le résumé 2024 de l’ISAAA cite le Brésil, l’Argentine, l’Inde et le Canada après les États-Unis parmi les principaux pays producteurs. Les superficies, les cultures et les taux d’adoption doivent être rattachés à une année et à une série de données précises. Un classement annuel ne prouve pas qu’un caractère soit indispensable à l’agriculture d’un pays et n’explique pas ses choix politiques. Regrouper l’Europe masque les différences entre pays, cultures et usages autorisés. ([Résumé 2024 de l’ISAAA](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 Évaluation de la productivité, de l’économie et du semis direct

Pour 1996–2020, le rapport de PG Economics estime à 261,3 milliards de dollars le gain cumulé de revenu agricole : 72 % seraient attribués aux gains de rendement et de production, y compris le soja de seconde culture en Amérique du Sud, et 28 % à la baisse des coûts. Par rapport à un scénario modélisé de cultures conventionnelles, il estime aussi une baisse cumulée de 748,6 millions de kg de substances actives (7,2 %) et de 17,3 % de l’EIQ. Ce sont des estimations fondées sur la méthode et les hypothèses du rapport, pas des effets mesurés universels ni un consensus indépendant. ([Rapport PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf), [analyse évaluée par les pairs sur les pesticides](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Les cultures tolérantes aux herbicides peuvent influer sur le désherbage et le travail du sol. Le semis direct et les pratiques de conservation dépendent aussi de la culture, de la région, de la gestion et des adventices. Le semis direct n’est pas propre aux cultures GM ; le carbone du sol et les émissions dépendent du sol, du climat et des pratiques.

### 4.4 Concentration des entreprises agricoles et souveraineté semencière

Toute analyse de la concentration des marchés des semences et des caractères doit préciser la culture, le pays, l’année et l’inclusion éventuelle des semences conservées par les agriculteurs. Une étude de l’OCDE publiée en 2018, fondée surtout sur des données de 2016, relève des différences selon les cultures et les pays ; les marchés des caractères GM peuvent être plus concentrés que ceux des semences. Elle ne confirme pas une affirmation mondiale actuelle selon laquelle quatre entreprises domineraient la plupart des semences et pesticides. ([OCDE](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

La possibilité de ressemer des graines récoltées dépend du droit national, de la protection variétale ou des brevets, du contrat d’achat et de la culture. L’exception UPOV pour les semences de ferme est facultative pour les membres sous certaines conditions : aucune règle unique ne s’applique à tous. La Cour suprême des États-Unis a tranché un cas précis de multiplication non autorisée de semences brevetées. Prix, choix, variétés locales et autonomie des agriculteurs sont des enjeux politiques importants, mais l’adoption de cultures GM n’impose pas à elle seule d’acheter chaque année semences et pesticides auprès d’une seule entreprise. ([FAQ de l’UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/), [décision américaine](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 Équivalence substantielle et évaluation au cas par cas

La directive du Codex compare un aliment issu d’une plante à ADN recombinant à un équivalent conventionnel approprié, en examinant les changements prévus et imprévus. Cette comparaison amorce l’évaluation de l’innocuité ; elle ne conclut pas automatiquement à la sécurité parce que deux aliments se ressemblent et ne prouve pas l’absence de risque. La toxicité, l’allergénicité possible, les composants nutritionnels importants et la stabilité du matériel génétique introduit sont évalués à partir de données propres au produit. ([Directive du Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf), [présentation de l’OMS](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 Évaluation de la toxicité, de l’allergénicité et de la composition

Les données et examens complémentaires dépendent du caractère introduit, de l’usage alimentaire prévu et des connaissances disponibles. Il n’existe pas de batterie identique de tests de toxicité aiguë imposée à tous les aliments GM, ni de séquence uniforme d’essais comparable à celle des médicaments.

L’allergénicité potentielle d’une nouvelle protéine est examinée à partir de plusieurs éléments : organisme source, similitude avec des allergènes connus, digestibilité et stabilité à la chaleur. Les recherches de similarité de séquence et la digestion par la pepsine sont des indices, pas des prédicteurs décisifs à eux seuls. Aucune règle générale n’exige la dégradation complète de toute protéine en deux minutes à pH 1,2. Les nutriments et composés toxiques ou antinutritionnels propres à la culture sont aussi comparés si nécessaire. ([Directive du Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 Interpréter les données scientifiques

Le rapport 2016 des National Academies des États-Unis n’a trouvé aucun élément étayé montrant une différence de risques pour la santé humaine entre les cultures génétiquement modifiées alors commercialisées et les cultures issues de sélection conventionnelle. Il reconnaît toutefois les limites de détection d’effets subtils ou à long terme. L’OMS indique que les aliments GM actuellement commercialisés ont fait l’objet d’évaluations de sécurité, tout en demandant une évaluation au cas par cas. Cela ne constitue pas une garantie absolue pour toutes les cultures et tous les caractères. ([National Academies 2016](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report), [OMS](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 Ce que les études de Pusztai et Séralini peuvent – ou non – montrer

Ces études sont citées dans les débats sur l’innocuité des aliments GM ; leurs résultats et limites doivent être distingués :
- **Étude de Pusztai sur la pomme de terre GM :** les résultats d’alimentation de rats ont paru comme lettre de recherche dans *The Lancet* en 1999. La Royal Society a relevé plusieurs défauts de conception, d’exécution et d’analyse, déconseillé toute conclusion et n’a trouvé aucun élément convaincant d’effets nocifs des pommes de terre testées. Une seule étude ne permet pas de généraliser à tous les aliments GM. L’examen n’a établi ni le retrait de l’article ni que le manque de protéines expliquait seul les résultats. ([Royal Society](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1), [PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **Étude de Séralini sur le maïs NK603 :** l’article de 2012 a signalé tumeurs et mortalité chez des rats recevant du maïs NK603 et/ou du Roundup. La revue l’a retiré en 2013, son rédacteur jugeant les données non concluantes et les conclusions peu fiables. L’EFSA a estimé les groupes trop petits pour conclure sur le cancer ou la mortalité à long terme. Ces critiques ne prouvent ni que le maïs GM a causé les tumeurs ni une fraude. ([Avis de retrait](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html), [EFSA](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1 Protocole de Cartagena et biodiversité

Le Protocole de Cartagena fournit un cadre international pour traiter les effets potentiels sur la biodiversité des mouvements transfrontières d’organismes vivants modifiés (OVM). La procédure d’accord préalable en connaissance de cause s’applique en général avant le premier mouvement intentionnel destiné à introduire l’OVM dans l’environnement de la Partie importatrice. Des dispositions ou exceptions distinctes concernent l’alimentation humaine ou animale, la transformation, le transit et l’utilisation en milieu confiné. Les contrôles nationaux dépendent de la culture, de l’usage et du droit du pays. ([Article 7](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07), [FAQ](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["Questions clés de l’évaluation des risques environnementaux"]
BIO --> NT["Effets sur les organismes non ciblés et exposition réelle"]
BIO --> GF["Flux de gènes par pollen/graines et possibilité de croisement"]
BIO --> RES["Évolution des résistances des adventices et ravageurs"]
NT --> MON["Pollen de maïs Bt : évaluer selon le caractère et la région"]
GF --> ISO["Mesures de coexistence selon la culture et le contexte local"]
RES --> REF["Refuges et autres mesures de gestion des résistances"]
```

### 6.2 Insectes non ciblés : pollen de maïs Bt et monarques

Une étude de laboratoire de 1999 a signalé des effets sur des chenilles de monarques ayant consommé de l’asclépiade saupoudrée de pollen de maïs Bt, ce qui a conduit à évaluer davantage les risques pour les organismes non ciblés. Des travaux américains ultérieurs ont montré que la teneur en toxine et la toxicité du pollen varient selon l’événement Bt ; l’exposition et sa période varient aussi selon le lieu. Les évaluations américaines d’événements commerciaux majeurs ont jugé le risque pour les populations faible ou négligeable dans les conditions étudiées. Cela ne signifie ni que le pollen Bt est inoffensif pour tous les insectes ni que tout risque est absent partout. ([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm), [National Academies](https://www.nationalacademies.org/read/10258/chapter/7))

Les cultures Bt peuvent réduire les insecticides à large spectre dans certains systèmes. Les effets sur les organismes non ciblés et la biodiversité dépendent de la culture, du ravageur, de la région, de l’habitat et des solutions de remplacement ; ils ne prouvent pas une amélioration uniforme dans toutes les exploitations.

### 6.3 Flux de gènes et croisements

L’existence et l’importance d’un flux de gènes par le pollen ou les graines dépendent de la biologie de la culture, de parents sauvages compatibles, de l’écologie locale et des pratiques de culture et de transport. Sans parent sauvage compatible, il n’y a pas de flux vers ces espèces ; le pollen vers des variétés non GM de la même culture et le mélange de graines restent des possibilités distinctes. Le soja exige un contexte régional, car son parent sauvage *Glycine soja* existe notamment au Japon.

Le colza (*Brassica napus*) peut se croiser avec d’autres colzas cultivés et certains parents sauvages ; des graines perdues pendant le transport peuvent donner des repousses férales. La fréquence du flux et les effets écologiques d’une tolérance aux herbicides établie sont deux questions distinctes. Distances d’isolement et mesures de coexistence varient selon culture, région, usage et droit national ; aucune distance légale unique ne vaut partout. ([Évaluation du colza par l’USDA-APHIS](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 Adventices résistantes aux herbicides et gestion de la résistance à Bt

#### ① Adventices résistantes aux herbicides

Le recours répété au même herbicide ou à peu de modes d’action peut sélectionner des adventices résistantes. Des résistances au glyphosate ont été documentées là où sont cultivées des variétés tolérantes ; chez l’amarante de Palmer, l’augmentation du nombre de copies du gène EPSPS est un mécanisme connu. La résistance dépend de la gestion et de la pression de sélection, pas du seul caractère de la culture. Empiler les tolérances ne suffit pas : la gestion intégrée combine, selon le contexte, modes d’action appropriés, rotation des cultures, couverts et moyens mécaniques. ([National Academies 2016](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Résistance à Bt et refuges

Les refuges non-Bt fournissent des insectes sensibles pouvant s’accoupler avec des individus résistants et ralentir la propagation. Un modèle simplifié « forte dose-refuge » suppose notamment une résistance rare et récessive, le contrôle des hétérozygotes par Bt et l’accouplement entre insectes sensibles du refuge et survivants résistants. Les résultats changent si ces hypothèses, le ravageur ou le caractère diffèrent.

La taille, l’emplacement et la culture du refuge dépendent du ravageur, du caractère Bt et des règles locales. Les exigences actuelles de l’EPA américaine varient, par exemple, de 5 % à 50 % selon culture et caractère. Le refuge ne garantit pas une prévention permanente ; il s’inscrit dans une gestion qui demande conception, respect et surveillance. ([Exigences EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated), [document EPA](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 États-Unis : compétences des agences
Le cadre fédéral coordonné de 1986 répartit la surveillance selon l’usage prévu et les lois applicables. USDA-APHIS traite certains organismes modifiés susceptibles de présenter un risque pour la santé des plantes. La FDA assume la responsabilité principale de la sécurité des aliments et des aliments pour animaux ; sa consultation sur les nouvelles variétés est volontaire et il n’existe pas d’autorisation préalable générale de la FDA pour toute nouvelle variété. L’EPA réglemente les protecteurs incorporés aux plantes (PIP), comme certaines protéines Bt, selon les lois sur les pesticides. Résumer l’ensemble du système américain comme « fondé sur le produit » est donc inexact.

Un tribunal fédéral a annulé la règle SECURE de l’USDA de 2020 le 2 décembre 2024. L’APHIS a repris en 2025 les procédures de permis et les démarches connexes. Cette règle annulée ne doit pas être présentée comme actuellement en vigueur ni comme une exemption générale des plantes SDN-1.

### 7.2 Union européenne : droit actuel et règlement NGT de 2026
La législation européenne sur les OGM, dont la directive 2001/18/CE, tient aussi compte des méthodes d’obtention. En 2018, la Cour de justice de l’Union européenne a jugé que les organismes issus de nouvelles techniques de mutagenèse relèvent en principe du droit sur les OGM, avec une exception pour les techniques utilisées de façon conventionnelle et bénéficiant d’un long historique de sécurité.

Le règlement (UE) 2026/1388 est entré en vigueur le 16 juillet 2026 et s’appliquera à partir du 17 juillet 2028. D’ici là, les plantes et produits alimentaires ou aliments pour animaux couverts, issus de la mutagenèse ciblée et de la cisgenèse, restent soumis aux règles actuelles sur les OGM. Le nouveau règlement crée des catégories distinctes pour certaines plantes NGT ; il ne signifie pas que toutes les plantes SDN-1 sont déjà exemptées.

### 7.3 Japon : décisions distinctes pour l’environnement, l’alimentation et l’étiquetage
Au titre de la loi japonaise de Cartagena, le classement d’un organisme édité dépend notamment de la présence éventuelle d’acide nucléique traité à l’extérieur de l’organisme après l’édition. Les organismes sans acide nucléique externe résiduel sont considérés comme hors du champ de cette loi sur les organismes vivants modifiés. Pour l’agriculture et l’environnement, les autorités demandent des informations aux développeurs et les examinent avant publication ; cela ne crée pas une obligation légale uniforme de notification préalable pour chaque organisme édité.

Dans la procédure japonaise actuelle sur les aliments, les développeurs consultent l’Agence de la consommation avant la notification ; les produits soumis à cette obligation doivent être déclarés avant leur mise sur le marché. Les aliments relevant de la technologie de l’ADN recombinant nécessitent une évaluation de sécurité. L’étiquetage est distinct : les aliments édités classés hors de cette technologie ne relèvent pas de l’étiquetage obligatoire des OGM ; les informations supplémentaires des entreprises sont volontaires.

Les règles évoluent ; vérifier les décisions applicables à chaque produit auprès des autorités. Sources : [APHIS et SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations), [FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties), [EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants), [Commission européenne](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en), [MAFF du Japon](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html) et [Agence japonaise de la consommation](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf).

---

Sources: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## Chapitre 8 : Psychologie du consommateur, étiquetage et communication scientifique

### 8.1 La perception du risque ne dépend pas seulement de sa probabilité
Les personnes tiennent aussi compte de la gravité possible, du choix et du contrôle qu’elles perçoivent, de la familiarité, de la confiance envers les institutions et de la répartition des bénéfices et des charges. La recherche décrit ces facteurs ; elle ne prouve pas que les personnes inquiètes sont généralement irrationnelles ou biaisées. Pour les aliments génétiquement modifiés, il faut distinguer les preuves de sécurité d’un produit précis des questions de confiance, d’éthique et de politique agricole.

### 8.2 Langage péjoratif et mentions « sans OGM »
Des termes péjoratifs comme « Frankenfood » peuvent réduire une technique complexe à des associations avec le monstrueux ou l’artificiel. Chaque camp devrait éviter de prêter des intentions à l’autre ou d’accuser sans preuve des organisations ou des entreprises. Une mention « sans OGM » décrit un produit selon une norme d’étiquetage ou de vérification et les ingrédients concernés ; elle ne prouve pas, à elle seule, qu’il est plus sûr qu’un produit comparable.

### 8.3 Étiquetage volontaire au Japon
Les règles japonaises d’étiquetage volontaire ont changé le 1er avril 2023. Pour le soja, le maïs et leurs produits transformés, une gestion appropriée de la séparation peut être indiquée si le mélange involontaire ne dépasse pas 5 %. La mention « non génétiquement modifié » exige des documents sur la séparation ainsi qu’une vérification scientifique de l’absence d’OGM dans le soja ou le maïs concerné. Le seuil de 5 % ne s’applique pas uniformément aux autres cultures.

### 8.4 Communiquer la science avec son contexte
Les connaissances peuvent influencer les attitudes, sans les déterminer à elles seules ; le contexte social et institutionnel compte aussi. La communication devrait accueillir les questions et expliquer les preuves, les limites, l’incertitude, les bénéfices et le rôle de la réglementation, sans supposer qu’une information unilatérale répondra à toute inquiétude. L’« effet boomerang » n’est pas une règle générale : des expériences de correction n’ont pas constaté d’augmentation de la dépendance à la désinformation dans des conditions ordinaires ; les résultats étaient mixtes lorsque le scepticisme envers la correction était provoqué.


Sources : [perception du risque](https://doi.org/10.1126/science.3563507), [risque et émotion](https://doi.org/10.1111/j.0272-4332.2004.00433.x), [connaissances et attitudes](https://doi.org/10.1177/0963662504042690), [expériences sur les corrections](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/) et [règles japonaises d’étiquetage](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/).

---

## Chapitre 9 : Climat, sécurité alimentaire et recherche agricole

### 9.1 Population et demande alimentaire
L’ONU projette environ 9,7 milliards d’habitants en 2050. Une projection de la FAO publiée en 2017 estimait qu’il faudrait produire environ 50 % de nourriture, d’aliments pour animaux et de biocarburants de plus en 2050 qu’en 2012 pour répondre à la demande. Les chiffres varient selon l’année de référence et l’indicateur ; ce n’est pas un objectif minimum universel.

### 9.2 Effets du climat sur les cultures
Le GIEC évalue que le changement climatique affecte déjà la production et que des extrêmes tels que chaleur et sécheresse accroissent les risques de rendement. Les effets varient selon la culture, la région, le stade de croissance, l’eau, le sol et l’adaptation. Un seuil de température unique ne décrit pas les dommages dus à la chaleur pour toutes les cultures ; il ne faut pas non plus généraliser une proportion fixe de terres irriguées rendues incultivables par le sel.

### 9.3 Riz C4 : objectifs et état de la recherche
Des équipes cherchent à introduire dans le riz et d’autres cultures C3 des voies biochimiques et des traits foliaires associés à la photosynthèse C4. Les gains de rendement et d’efficacité de l’eau annoncés par le projet C4 Rice sont des objectifs ou prévisions, pas des résultats généraux déjà obtenus avec un riz C4 achevé. Des prototypes métaboliques et anatomiques partiels existent ; combiner les traits et démontrer les bénéfices au champ reste difficile.

### 9.4 Engrais azotés et fixation biologique
La production d’ammoniac représente environ 2 % de la consommation finale mondiale d’énergie et constitue la base des engrais minéraux azotés. Une mauvaise gestion de l’azote peut aussi affecter le climat et l’eau. Les chercheurs étudient le transfert aux céréales de mécanismes de symbiose entre légumineuses et rhizobiums ainsi que l’emploi de microbes fixateurs d’azote. Les céréales ne sont pas pour autant devenues indépendantes des engrais ; les effets des produits microbiens varient selon la culture, le sol, le climat, la gestion et le protocole d’essai.

### 9.5 Adaptation à la sécheresse et à la salinité
Les stomates, les racines et le transport ionique sont étudiés en sélection et en génie génétique. La tolérance dépend du milieu et du stade de croissance et peut s’accompagner de compromis sur le rendement. Un gène particulier ne rend pas automatiquement une culture « résistante à la sécheresse » ou adaptée à l’irrigation par l’eau de mer ; les résultats au champ et les effets environnementaux doivent être évalués.

Sources : [projections de l’ONU](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022), [FAO](https://www.fao.org/3/i6583e/i6583e.pdf), [GIEC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/), [objectifs du riz C4](https://c4rice.com/project-goal/), [actualités du projet](https://c4rice.com/our-news/) et [AIE sur l’ammoniac](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary).

---

## Chapitre 10 : Édition du génome et agriculture moléculaire

### 10.1 Domestication de novo de plantes sauvages
Des chercheurs ont utilisé CRISPR pour modifier plusieurs loci liés à la domestication chez des tomates sauvages, afin d’ajouter des caractères cultivés tout en conservant certaines caractéristiques utiles. Deux études de 2018 ont rapporté des changements touchant notamment la taille et le nombre des fruits ainsi que l’architecture de la plante. Dans les accessions testées, certains descendants édités conservaient aussi une résistance aux maladies ou une tolérance au sel. Il s’agit de preuves de concept, pas de variétés commerciales équivalentes aux tomates modernes obtenues en une génération. Le rendement, la qualité et la stabilité nécessitent davantage de sélection et d’essais au champ.

### 10.2 Agriculture moléculaire : produire des protéines dans les plantes
L’agriculture moléculaire utilise des plantes ou leurs cellules pour produire des protéines pharmaceutiques ou alimentaires. C’est une plateforme possible, mais elle n’est pas automatiquement plus rapide ou moins coûteuse que les méthodes existantes. La purification, la constance de fabrication, l’évaluation de la sécurité et de l’efficacité, l’autorisation réglementaire et le passage à grande échelle restent des défis.

Le Canada a autorisé en 2022 Covifenz, un vaccin contre la COVID-19 fabriqué à partir de particules pseudo-virales produites dans des plantes ; l’autorisation a été annulée à la demande du promoteur en mars 2023. La faisabilité de la production végétale et la disponibilité durable d’un produit sont deux questions distinctes. Les anticorps et les protéines alimentaires produits dans des plantes nécessitent eux aussi une évaluation propre à chaque produit.

Sources : [domestication de novo de la tomate sauvage (Zsögön et al., 2018)](https://www.nature.com/articles/nbt.4272), [édition de tomates sauvages (Li et al., 2018)](https://www.nature.com/articles/nbt.4273) et [Santé Canada : statut de Covifenz](https://covid-vaccine.canada.ca/covifenz/product-details).
---

## Conclusion : Réconcilier raison scientifique et résilience planétaire

Les biotechnologies végétales offrent des méthodes pour étudier et développer des caractères qui peuvent être difficiles à obtenir par d’autres approches de sélection. Les caractéristiques et les bénéfices obtenus dépendent toutefois de la culture, du caractère, de l’environnement et des conditions de production. La sécurité et les effets environnementaux doivent donc être évalués pour chaque produit et son usage prévu, puis suivis après son introduction. Les enjeux alimentaires, climatiques et de durabilité appellent une combinaison de sélection végétale, de pratiques agricoles, d’accès équitable et de protection des écosystèmes.

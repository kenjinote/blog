---
title: "Microscopie électronique (TEM/SEM) : physique des faisceaux et résolution pratique"
description: "Introduction aux longueurs d’onde électroniques, aux sources, aux lentilles, aux aberrations, aux contrastes SEM/TEM et à la cryomicroscopie, avec leurs limites pratiques."
slug: "electron-microscopy-tem-sem-imaging-physics"
date: "2026-10-03T05:00:00+09:00"
categories: ["engineering", "physics"]
tags: ["microscopy", "electron-microscopy", "nanotechnology", "quantum-physics"]
image: "eyecatch.jpg"
---

# Introduction : Ce que permet la microscopie électronique

La diffraction limite la résolution des microscopes optiques : la longueur d’onde de la lumière et l’ouverture de l’objectif déterminent les détails spatiaux qui peuvent être transmis à l’image. Les microscopes électroniques utilisent des ondes électroniques de longueur d’onde bien plus courte, mais celle-ci ne détermine pas à elle seule la résolution pratique. Les sources, les aberrations des lentilles, l’épaisseur et la stabilité de l’échantillon, les dommages du faisceau, le détecteur et le traitement des images interviennent aussi.

Cet article présente la microscopie électronique à balayage (SEM), la microscopie électronique en transmission (TEM), le STEM et la cryomicroscopie électronique (cryo-EM). Il aborde les longueurs d’onde de de Broglie, les sources d’électrons, les lentilles électromagnétiques, la formation du contraste et les limites de résolution. Des informations à l’échelle atomique ont été rapportées dans des conditions précises ; elles ne sont pas garanties pour tous les instruments et échantillons.

## Chapitre 1 : Limites des microscopes optiques et le saut de de Broglie : L'aube de la nature ondulatoire et de la mécanique quantique

### 1.1 Limite de diffraction d'Abbe : Nature ondulatoire de la lumière et contraintes physiques de la fréquence spatiale
En imagerie optique, l'acte de « voir un objet » implique un processus de transformée de Fourier spatiale dans lequel un système de lentilles est utilisé pour reconstruire le front d'onde de la lumière diffusée et diffractée par l'objet. En 1873, le physicien allemand Ernst Abbe a formulé le mécanisme de formation d'image du microscope comme un phénomène de diffraction. Lorsqu'une onde plane de longueur d'onde $\lambda$ frappe un objet (par exemple un réseau de diffraction de période $d$), la lumière est diffractée à différents angles $\theta$. La condition minimale de formation de l'image est que, outre l'onde d'ordre zéro qui se propage en ligne droite, au moins l'onde de diffraction du premier ordre soit captée par la pupille (ouverture) de l'objectif et produise une interférence.

Dans l'équation fondamentale de diffraction $d \sin \theta = n\lambda$, si l'on considère la diffraction du premier ordre ($n=1$), la résolution est déterminée par l'angle maximal que la lentille peut capter (lié à l'ouverture numérique $NA = n \sin \theta$). La formule de la limite de diffraction d'Abbe est la suivante :

$$ d = \frac{\lambda}{2NA} $$

Ici, $d$ est la résolution (la distance minimale permettant de distinguer deux points), $\lambda$ est la longueur d'onde de la lumière utilisée, et $NA$ est l'ouverture numérique de l'objectif (Numerical Aperture). Plus rigoureusement, la résolution $\delta$, en tant que rayon du disque d'Airy d'une ouverture circulaire basée sur le critère de Rayleigh, est exprimée par $\delta = 0.61 \frac{\lambda}{NA}$. Ces critères décrivent la résolution limitée par la diffraction selon des hypothèses différentes. Les deux valeurs varient comme la longueur d’onde $\lambda$ et inversement comme l’ouverture numérique $NA$, mais dépendent du critère choisi et des conditions d’imagerie.

Dans l’air ordinaire (indice de réfraction $n \approx 1$), $NA$ reste inférieur à 1 ; environ 1,4 est une valeur limite indicative avec immersion dans l’huile. Pour 400 nm et $NA=1{,}4$, $d=\lambda/(2NA)$ donne environ 143 nm, tandis que le critère de Rayleigh $0{,}61\lambda/NA$ donne environ 174 nm. Ce sont des estimations fondées sur des définitions différentes de la résolution ; 200 nm n’est pas le résultat avec ces paramètres. La taille des virus varie, et leur détection optique dépend aussi de la coloration, du marquage et de la méthode. Une courte longueur d’onde électronique ne détermine pas seule la résolution pratique : les aberrations, la source, l’échantillon, le détecteur et le traitement imposent aussi des limites.

### 1.2 Onde de matière de de Broglie et approche de la mécanique quantique
La clé pour briser ce mur désespérant est venue d'une direction totalement inattendue. En 1924, le physicien français Louis de Broglie a proposé l'hypothèse de l'« onde de matière (onde de de Broglie) », postulant que si la lumière possède la dualité onde-particule, alors les particules de matière dotées d'une masse, telles que les électrons, doivent également posséder une nature ondulatoire. Par analogie avec l'hypothèse des quanta de lumière d'Einstein $E = h\nu$ et la relativité restreinte $E = mc^2$, la longueur d'onde $\lambda$ de l'onde de de Broglie est inversement proportionnelle à la quantité de mouvement $p$ de la particule (le produit de sa masse $m$ par sa vitesse $v$) et s'exprime avec la constante de Planck $h$ de la façon suivante :

$$ \lambda = \frac{h}{p} = \frac{h}{mv} $$

Lorsqu'un électron est accéléré dans un champ électrique avec une différence de potentiel $V$ (tension d'accélération), l'énergie cinétique $E_k$ acquise par l'électron, avec la charge de l'électron $e$, est $E_k = eV$. Dans le domaine non relativiste, la relation entre l'énergie cinétique et la quantité de mouvement est $E_k = \frac{p^2}{2m}$, par conséquent, la quantité de mouvement $p$ est $p = \sqrt{2meV}$. En substituant cela dans l'équation de la longueur d'onde de de Broglie, on peut calculer la longueur d'onde de l'électron comme suit :

$$ \lambda = \frac{h}{\sqrt{2meV}} $$

### 1.3 Dérivation stricte de la tension d'accélération avec correction relativiste et de la longueur d'onde électronique
Dans les microscopes électroniques en transmission (TEM) réels, on utilise des tensions d'accélération extrêmement élevées, allant de dizaines de kV à plusieurs milliers de kV. Par exemple, la vitesse d'un électron accéléré à 200 kV atteint environ 70 % de la vitesse de la lumière, et environ 78 % à 300 kV. Dans de tels domaines à ultra-haute vitesse, l'effet d'augmentation de masse selon la théorie de la relativité restreinte (facteur de Lorentz $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$) ne peut être ignoré, et de graves erreurs surviennent avec les formules de la mécanique classique.

L'énergie totale $E$ s'exprime comme la somme de l'énergie cinétique $E_k$ et de l'énergie de masse au repos $m_0 c^2$.
$$ E = E_k + m_0 c^2 = eV + m_0 c^2 $$

D'autre part, la relation entre l'énergie relativiste et la quantité de mouvement $p$ est donnée par :
$$ E^2 = (pc)^2 + (m_0 c^2)^2 $$

En éliminant l'énergie $E$ de ces deux équations, on résout pour la quantité de mouvement $p$.
$$ (eV + m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (eV)^2 + 2eV m_0 c^2 + (m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (pc)^2 = (eV)^2 + 2eV m_0 c^2 $$
$$ p = \frac{1}{c} \sqrt{(eV)^2 + 2eV m_0 c^2} = \sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)} $$

En substituant cette quantité de mouvement relativiste $p$ dans l'équation de de Broglie $\lambda = \frac{h}{p}$, on dérive la formule de la longueur d'onde du faisceau d'électrons avec la correction relativiste.
$$ \lambda = \frac{h}{\sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)}} $$

En substituant les constantes physiques (constante de Planck $h \approx 6,626 \times 10^{-34} \text{ J s}$, masse au repos de l'électron $m_0 \approx 9,109 \times 10^{-31} \text{ kg}$, charge élémentaire $e \approx 1,602 \times 10^{-19} \text{ C}$, vitesse de la lumière $c \approx 2,998 \times 10^8 \text{ m/s}$), on peut calculer de manière approchée la longueur d'onde $\lambda$ [nm] par rapport à la tension d'accélération $V$ [volts] comme suit :

$$ \lambda \approx \frac{1,226}{\sqrt{V \left(1 + 0,978 \times 10^{-6} V\right)}} \text{ [nm]} $$

Une longueur d’onde électronique bien inférieure aux distances interatomiques typiques permet l’imagerie à haute résolution, mais ne signifie pas à elle seule que les atomes peuvent être résolus ou visualisés. La résolution pratique dépend aussi des aberrations, de l’épaisseur et de la stabilité de l’échantillon, des dommages du faisceau, du détecteur et du mode d’imagerie.


## Chapitre 2 : Sources et canons à électrons

Dans un microscope électronique permettant une ultra-haute résolution, il est d'une importance vitale de savoir « comment produire un faisceau d'électrons qui soit à la fois brillant, doté d'une longueur d'onde uniforme et capable d'être focalisé très finement ». Pour évaluer les performances d'une source de faisceau d'électrons, les trois indicateurs physiques suivants ont une signification cruciale.

1. **Brillance (Brightness, $\beta$)**
La brillance est définie comme la densité de courant par unité de surface et par unité d'angle solide. Lors de la focalisation d'un faisceau par un système de lentilles de focalisation, la brillance est un invariant conservé dans un système de lentilles idéal, en vertu du théorème de Liouville (loi de conservation du volume dans l'espace des phases).
$$ \beta = \frac{I}{\pi r^2 \cdot \pi \alpha^2} = \frac{J}{\pi \alpha^2} $$
(Ici, $I$ est le courant du faisceau, $r$ le rayon effectif de la source, $\alpha$ le demi-angle d'ouverture du faisceau, $J$ la densité de courant)
Dans les STEM et SEM à haute résolution, étant donné qu'il est nécessaire d'obtenir un signal suffisant (un grand $I$) avec une sonde microscopique ($r$ extrêmement petit), la brillance de la source elle-même affecte directement les performances.

2. **Étalement en énergie (Energy spread, $\Delta E$)**
Les électrons émis par le canon à électrons ne possèdent pas tous une énergie unique, mais ont une distribution d'énergie due à l'énergie thermique ou aux caractéristiques de l'effet tunnel. Si cette dispersion $\Delta E$ est importante, elle provoque l'aberration chromatique (Chromatic Aberration) des lentilles électromagnétiques, dont nous parlerons plus tard, dégradant significativement la résolution.

3. **Cohérence spatiale (Spatial coherence)**
Plus la taille de la source est petite, plus la cohérence spatiale (interférence) est élevée. Pour former des franges d'interférence claires de l'onde électronique dans un TEM à haute résolution (HRTEM) ou en holographie électronique, une source de faisceau d'électrons avec une cohérence spatiale élevée (proche d'une source ponctuelle) est indispensable.

Les mécanismes des « canons à électrons » qui émettent des électrons dans le vide sont largement classés en deux types selon la manière dont les électrons franchissent la barrière de potentiel appelée travail de sortie (work function) du matériau : le type « à émission thermoïonique » et le type « à émission de champ ».

### 2.1 Émission thermoïonique
Lorsqu'une substance est chauffée à haute température, les électrons proches du niveau de Fermi acquièrent une énergie thermique $kT$ élevée ($k$ est la constante de Boltzmann, $T$ est la température absolue). Lorsque cette énergie dépasse le travail de sortie (Work function, $\Phi$) du matériau, les électrons peuvent s'échapper dans le vide. C'est ce qu'on appelle l'effet Richardson-Dushman, et la densité de courant émis $J$ est décrite par l'équation suivante :

$$ J = A T^2 \exp\left( -\frac{\Phi}{kT} \right) $$
Où $A$ est la constante de Richardson (environ $1,2 \times 10^6 \text{ A/m}^2\text{K}^2$).

Les premiers microscopes électroniques utilisaient des filaments en épingle à cheveux en tungstène (W). Le tungstène a un point de fusion élevé (environ 3400 K) et est utilisé chauffé à environ 2800 K, mais comme son travail de sortie est élevé (environ 4,5 eV), une température ultra-haute est requise pour obtenir un courant suffisant. Les sources en tungstène fonctionnent à haute température et présentent généralement un étalement énergétique plus large que les sources à émission de champ. Les valeurs dépendent du filament et des conditions de fonctionnement.
Cela a été amélioré par le monocristal d'hexaborure de lanthane (LaB6). Étant donné que le LaB6 a un travail de sortie nettement plus faible, d'environ 2,4 eV, il permet d'atteindre une brillance plus de 10 fois supérieure à celle du tungstène ($10^6 \text{ A/cm}^2\cdot\text{sr}$) à une température plus basse (environ 1800 K). Les sources thermoïoniques ont généralement une source effective plus grande que les sources à émission de champ, ce qui peut limiter la cohérence et le courant dans une petite sonde.

### 2.2 Sources à émission de champ
Le canon à électrons à émission de champ (FEG), qui utilise l'effet tunnel de la mécanique quantique, a permis d'améliorer de manière spectaculaire la brillance, la monochromaticité en énergie et la cohérence spatiale.
L'extrémité (pointe) d'un monocristal de tungstène extrêmement acérée, avec un rayon de courbure allant de quelques nm à plusieurs dizaines de nm, est maintenue à un potentiel fortement négatif par rapport à l'anode, et un champ électrique intense (de l'ordre de $10^9 \text{ V/m}$) est appliqué. La barrière de potentiel de la surface devient alors extrêmement mince, et les électrons sont directement émis dans le vide par effet tunnel quantique, sans emprunter d'énergie thermique. C'est ce qu'on appelle l'effet Fowler-Nordheim.

Il existe principalement deux méthodes pour l'émission à effet de champ.

**① Émission à effet de champ par cathode froide (Cold FEG, C-FEG)**
Les électrons sont extraits uniquement par le champ électrique intense tandis que la pointe est maintenue à température ambiante. Les sources à cathode froide peuvent offrir un étalement énergétique relativement étroit dans certaines conditions, ce qui réduit sans supprimer la contribution de l’aberration chromatique. De plus, comme la taille de la source est minuscule (quelques nm), elle se vante d'une ultra-haute brillance (plus de $10^8 \text{ A/cm}^2\cdot\text{sr}$) et d'une cohérence spatiale extrêmement élevée. Ces caractéristiques la rendent idéale pour l'holographie électronique et le STEM ultra-haute résolution avec une sonde microscopique. Cependant, lorsque des molécules de gaz résiduel s'adsorbent sur la pointe, le travail de sortie change et le courant d'émission devient instable. Il est donc difficile de l'opérer, nécessitant un ultra-vide (de l'ordre de $10^{-9}$ Pa) et un flash régulier (nettoyage de la surface par un chauffage instantané).

**② Type Schottky (Schottky FEG, émission à effet de champ thermique)**
La surface d'une pointe de monocristal de tungstène (100) est recouverte d'oxyde de zirconium (ZrO2), ce qui réduit considérablement le travail de sortie (environ 2,7 eV). La pointe est alors chauffée à environ 1800 K et simultanément, un champ électrique intense est appliqué pour extraire les électrons. Rigoureusement, ce n'est pas un effet tunnel, mais une extension de l'émission thermoïonique utilisant l'« effet Schottky », où le travail de sortie diminue de façon apparente sous l'effet du champ électrique.
Bien que l'étalement énergétique soit légèrement plus large (environ 0,7 eV) que le C-FEG, la pointe étant constamment chauffée, l'adsorption des gaz résiduels est empêchée, rendant le courant d'émission extrêmement stable sur une longue période. De plus, comme le courant total pouvant être émis à la fois est élevé, ce type de canon est largement répandu dans le monde comme source principale pour les fonctions d'analyse telles que l'EDS (spectroscopie de rayons X à dispersion d'énergie) et l'EELS (spectroscopie de perte d'énergie des électrons), ainsi que pour les SEM/TEM polyvalents à haute résolution.


## Chapitre 3 : Lentilles électromagnétiques et aberrations

De même que la lumière est réfractée par des lentilles en verre, le rôle de dévier le faisceau d'électrons pour former une image incombe à la « lentille électromagnétique (Electromagnetic Lens) ». Dans l'optique électronique, il existe des lentilles électrostatiques utilisant des champs électriques, et des lentilles magnétiques utilisant des champs magnétiques, mais pour l'objectif et les lentilles de focalisation des microscopes électroniques, on utilise principalement des lentilles magnétiques, car elles présentent moins d'aberrations et une force de focalisation extrêmement puissante (courte distance focale).

### 3.1 Force de Lorentz et distance focale
La structure de base d'une lentille magnétique est une bobine de fil de cuivre (solénoïde) recouverte d'un matériau magnétique doux tel que le fer pur (pièce polaire). Un entrefer de quelques millimètres est prévu dans la pièce polaire près de l'axe optique, et lorsqu'un courant continu traverse la bobine, un champ magnétique de fuite $B_z$ puissant et symétrique axialement se forme le long de l'axe optique (axe Z). Dans les objectifs les plus performants, un champ magnétique intense de 2 à 3 Tesla est concentré dans l'entrefer.

Lorsqu'un électron (charge $-e$, vitesse $\mathbf{v}$) entre dans ce champ magnétique $\mathbf{B}$, il subit la force de Lorentz $\mathbf{F} = -e(\mathbf{v} \times \mathbf{B})$ selon la règle de la main gauche de Fleming.
Un électron entrant avec un angle faible par rapport à l'axe optique possède une composante de vitesse $v_z$ dans la direction de l'axe optique et une composante de vitesse $v_r$ dans la direction radiale.
1. Près de l'entrée de la lentille, la vitesse radiale $v_r$ de l'électron interagit avec le champ magnétique radial de fuite $B_r$, générant une force dans la direction azimutale (direction $\theta$). Par conséquent, l'électron commence à tourner en spirale autour de l'axe optique (vitesse de rotation $v_\theta$).
2. Ensuite, cette vitesse de rotation $v_\theta$ interagit avec le puissant champ magnétique axial $B_z$ au centre de la lentille, générant une force centripète (force de convergence) $F_r = -e v_\theta B_z$ qui attire en permanence l'électron vers l'axe optique.

En résolvant l'équation du mouvement avec l'approximation paraxiale (Paraxial approximation), qui suppose que l'orbite de l'électron est proche de l'axe optique, la distance focale $f$ d'une lentille mince est dérivée comme suit :

$$ \frac{1}{f} = \frac{e}{8m_0 V_r} \int_{-\infty}^{\infty} B_z^2(z) dz $$

Ici, $V_r$ est la tension d'accélération corrigée par la relativité ($V_r = V(1 + \frac{eV}{2m_0 c^2})$).
Dans ce modèle paraxial de lentille mince, l’intégrale est non négative et la lentille magnétique axiale idéalisée est convergente. Ce résultat ne doit pas être généralisé à tous les éléments ou systèmes d’optique électronique.

### 3.2 Classification des aberrations géométriques, aberrations sphériques et aberrations chromatiques
Tout comme les lentilles optiques, les lentilles électromagnétiques ne peuvent pas réaliser une formation d'image ponctuelle idéale et s'accompagnent inévitablement d'« aberrations (Aberrations) ». Les principales aberrations sont les suivantes :

**Aberration sphérique (Spherical Aberration, $C_s$)**
C'est un phénomène où les électrons qui entrent dans la lentille à une certaine distance de l'axe optique (électrons avec un grand angle d'incidence) sont déviés plus fortement que les électrons proches de l'axe optique, et forment une image en avant du foyer idéal. Le rayon du cercle de confusion $\Delta r_s$ dans le plan focal augmente de manière exponentielle, proportionnellement au cube de l'angle d'incidence $\alpha$.
$$ \Delta r_s = C_s \alpha^3 $$
Le coefficient d'aberration sphérique $C_s$ a généralement une valeur (quelques mm) comparable à la distance focale $f$ de la lentille. Un angle d’ouverture $\alpha$ plus grand peut transmettre des fréquences spatiales plus élevées, mais il augmente aussi le flou dû à l’aberration sphérique dans cette approximation. La longueur d’onde dépend de l’énergie des électrons, pas de l’angle d’ouverture.

**Aberration chromatique (Chromatic Aberration, $C_c$)**
Comme mentionné au chapitre précédent, la dispersion d'énergie de la source d'électrons $\Delta E$, ainsi que les fluctuations de la tension d'accélération $\Delta V$ et du courant de la lentille $\Delta I$, entraînent une variation de la quantité de mouvement (longueur d'onde) des électrons. Les électrons de plus faible énergie (plus lents) sont plus fortement courbés, tandis que les électrons de haute énergie (plus rapides) le sont moins, ce qui crée un décalage de la distance focale.
$$ \Delta r_c = C_c \alpha \sqrt{\left(\frac{\Delta V}{V}\right)^2 + \left(\frac{2\Delta I}{I}\right)^2 + \left(\frac{\Delta E}{E}\right)^2} $$

### 3.3 Théorème de Scherzer et domaine d’application

Le théorème de Scherzer concerne les lentilles électroniques statiques, à symétrie de rotation et sans charge d’espace : dans ces conditions, leurs coefficients d’aberration sphérique et chromatique sont positifs. Cette conclusion porte sur cette classe de lentilles. Elle n’exclut pas la compensation par des champs multipolaires et des symétries supplémentaires. Les correcteurs compensent certaines aberrations du système, sans supprimer les dépendances à la source, à l’échantillon, à l’alignement et au détecteur.

## Chapitre 4 : Principe de fonctionnement et observation de surface du microscope électronique à balayage (SEM)

Les microscopes électroniques comprennent le SEM, qui détecte les signaux produits près de la surface balayée, et le TEM, qui forme des images à partir des électrons transmis et diffusés par un échantillon mince. Les informations accessibles dépendent du signal mesuré et des conditions d’imagerie.

Le principe de formation d'image du SEM est d'utiliser un faisceau d'électrons extrêmement focalisé (diamètre de sonde : de quelques nm à quelques dizaines de nm) pour balayer (scanner) bidimensionnellement (directions X-Y) la surface de l'échantillon, de détecter les divers signaux générés par l'interaction entre les électrons et la matière, et de synchroniser leur intensité avec la luminosité des pixels correspondants sur un écran pour former une image. Le « grossissement $M$ » du SEM est déterminé uniquement par le rapport entre la largeur de balayage sur l'écran $W_d$ et la largeur de balayage réelle du faisceau d'électrons sur l'échantillon $W_s$ ($M = W_d / W_s$). En d'autres termes, le concept est fondamentalement différent du TEM, qui agrandit et forme une image réelle avec des lentilles.

### 4.1 Volume d'interaction (Interaction Volume) entre les électrons et la matière
Lorsque les électrons primaires accélérés (de l'ordre de quelques kV à 30 kV) pénètrent dans un échantillon solide, ils subissent un nombre infini de collisions (dispersions élastiques et inélastiques) avec les noyaux atomiques et les électrons des atomes constituant l'échantillon, diffusant progressivement vers l'intérieur tout en perdant de l'énergie. La région où les électrons primaires sont dispersés et produisent différents signaux est appelée « volume d’interaction ». Sa taille et sa forme dépendent de la tension d’accélération, de la composition, de la densité et de la géométrie ; elle n’a pas de profondeur maximale unique pour tous les échantillons.
Au cours de ce processus, différents types de signaux sont émis depuis diverses profondeurs.

### 4.2 Électrons secondaires (Secondary Electrons : SE) et contraste topographique
Les électrons primaires subissent des dispersions inélastiques avec les électrons de valence et les électrons libres des atomes de l'échantillon, leur transférant de l'énergie et éjectant des électrons à l'extérieur. Ceux-ci sont appelés électrons secondaires. Ces électrons ont une énergie extrêmement faible (généralement moins de 50 eV) et ceux générés au plus profond de l'échantillon sont réabsorbés avant d'atteindre la surface. Par conséquent, seuls les électrons secondaires générés à la surface très peu profonde de l'échantillon (profondeur d'environ 1 à 10 nm) peuvent s'échapper dans le vide.
Le signal dépend de l’inclinaison locale, des bords, de la composition, des conditions du faisceau et de la géométrie du détecteur. Ces facteurs créent un contraste topographique, mais l’image n’est pas une simple ombre optique et son interprétation dépend de la configuration du détecteur.

### 4.3 Électrons rétrodiffusés (Backscattered Electrons : BSE) et contraste de composition
Les électrons de haute énergie qui subissent une dispersion élastique (rétrodiffusion) en raison du champ coulombien puissant des noyaux atomiques de l'échantillon et qui rebondissent hors de l'échantillon presque sans perdre d'énergie, sont appelés électrons rétrodiffusés. La profondeur de génération va de quelques dizaines de nm à quelques $\mu\text{m}$.
Le rendement BSE tend à augmenter avec le numéro atomique moyen ; selon le détecteur, les zones contenant des éléments plus lourds peuvent donc paraître plus brillantes. Le contraste dépend aussi de la topographie, de l’orientation cristalline, de la tension et de la géométrie du détecteur. Une image BSE seule n’est pas une carte élémentaire ; une analyse EDS ou une autre méthode peut être nécessaire.

### 4.4 Rayons X caractéristiques et cartographie élémentaire par analyse EDS
Lorsque des électrons primaires éjectent des électrons des couches internes d'un atome (comme la couche K) créant une vacance, l'atome passe dans un état excité. Un électron d’une couche supérieure peut remplir cette lacune et émettre un rayon X dont l’énergie est caractéristique de l’élément.
En détectant et en dispersant ces rayons X avec un spectromètre de rayons X à dispersion d'énergie (EDS : Energy Dispersive X-ray Spectrometer), on peut identifier les éléments présents. Avec des étalons, un étalonnage et des modèles adaptés, leur concentration peut aussi être estimée. Le balayage produit des cartes élémentaires dont la résolution spatiale dépend du volume d’interaction et des conditions de mesure.


## Chapitre 5 : Formation d’image et contraste en TEM/STEM

Le MEB utilise principalement les signaux émis par la surface, tandis que le MET utilise les électrons transmis et diffusés par un échantillon mince. L’épaisseur adaptée dépend du matériau, de la tension d’accélération et de l’objectif ; elle n’est pas universellement limitée à quelques dizaines de nanomètres. Le FIB et le polissage ionique sont des méthodes de préparation possibles.### 5.1 Mécanismes de formation d'image : Image en champ clair et image en champ sombre
Dans le TEM, le faisceau d'électrons qui traverse l'échantillon passe par l'objectif pour former d'abord un motif de diffraction (image de transformée de Fourier spatiale) dans le plan focal arrière (Back Focal Plane), et se recombine dans le plan d'image pour former une image agrandie (transformée de Fourier inverse).
En insérant un « diaphragme d'objectif » dans le plan focal arrière, on peut sélectionner uniquement des faisceaux spécifiques pour former l'image, et obtenir un contraste puissant basé sur le phénomène de diffraction.

- **Image en champ clair (Bright Field Image : image BF)**
Seule l'onde transmise (onde d'ordre 0) se propageant en ligne droite sans diffraction est sélectionnée par le diaphragme pour la formation de l'image. Les zones où l'échantillon est épais, celles composées d'éléments lourds où la diffusion est forte, ou les plans cristallins qui répondent aux conditions de réflexion de Bragg et diffractent fortement le faisceau d'électrons, apparaîtront « sombres » parce que l'intensité de l'onde transmise diminue. C'est ce qu'on appelle le contraste d'amplitude ou le contraste de diffraction.

- **Image en champ sombre (Dark Field Image : image DF)**
L'onde se propageant en ligne droite est bloquée, et seule une onde de diffraction spécifique (une onde réfléchie par un plan cristallin particulier) est sélectionnée pour former l'image. Seuls les grains cristallins ou précipités spécifiques qui génèrent cette onde de diffraction apparaissent alors « brillants » sur un fond noir, ce qui rend cette méthode extrêmement puissante pour l'identification de minuscules défauts et de champs de contrainte.

### 5.1 Images en champ clair et en champ sombre

Dans le TEM, l’objectif forme un motif de diffraction dans son plan focal arrière et une image dans le plan image. En champ clair, le diaphragme sélectionne principalement le faisceau transmis ; le contraste dépend notamment de l’épaisseur, de la composition et des conditions de diffraction. En champ sombre, il sélectionne un faisceau diffracté. Les zones qui répondent à cette condition peuvent apparaître brillantes, sans que le fond soit nécessairement complètement noir.

### 5.2 Mathématiques du TEM à haute résolution (HRTEM) et fonction de transfert de contraste (CTF)
La méthode qui repousse les limites de la résolution pour observer directement les réseaux cristallins et les arrangements atomiques est le HRTEM (High Resolution TEM). Ici, l'onde transmise et de nombreuses ondes de diffraction passent simultanément par le diaphragme, pour interférer les unes avec les autres sur le plan d'image.
L'onde électronique traversant l'échantillon mince subit un décalage de phase causé par le potentiel atomique (approximation de l'objet de phase faible). Cependant, le détecteur d'électrons ou l'œil humain ne peut percevoir que l'« intensité (amplitude au carré) » de l'onde, et les minuscules variations de phase n'apparaissent pas telles quelles en tant que contraste (problème de phase).

Ceci est résolu par la combinaison exquise de l'aberration sphérique de l'objectif $C_s$ et d'une quantité de défocalisation intentionnelle (défocalisation) $\Delta f$. L'aberration de la lentille et la défocalisation imposent un décalage de phase artificiel $\chi(k)$ par rapport à la fréquence spatiale $k$ de l'onde électronique (l'inverse de la longueur d'onde spatiale, $k = 1/d$). L'équation décrivant les caractéristiques de cette modulation de phase s'appelle la « fonction de transfert de contraste (Contrast Transfer Function : CTF) ».

La fonction de décalage de phase $\chi(k)$ de la CTF est strictement donnée par l'équation suivante :
$$ \chi(k) = \pi \Delta f \lambda k^2 + \frac{1}{2} \pi C_s \lambda^3 k^4 $$

La composante de contraste de l'intensité de l'image, due à l'interférence entre l'onde transmise et l'onde dispersée, est proportionnelle au sinus de ce décalage de phase, $\sin(\chi(k))$. Ainsi, dans la bande de fréquences spatiales où $\sin(\chi(k)) \approx \pm 1$, le déphasage est converti en différence d'amplitude, et un contraste élevé est obtenu.
Les termes de défocalisation $\Delta f$ et d'aberration sphérique $C_s$ peuvent être configurés pour avoir des signes opposés (par exemple, adopter une sous-focalisation $\Delta f < 0$ pour un $C_s > 0$). Il existe alors une condition de défocalisation optimale où la CTF maintient un décalage de phase constant ($\sin(\chi(k)) \approx -1$) sur une large bande de fréquences spatiales. C'est ce qu'on appelle la « défocalisation de Scherzer (Scherzer defocus) », donnée par l'équation suivante :

$$ \Delta f_S = -1,2 \sqrt{C_s \lambda} $$

Cette condition est une approximation utile pour un objectif non corrigé et un objet de phase faible. Les franges du réseau ne correspondent pas toujours directement aux positions atomiques ; l’interprétation dépend de l’épaisseur, de la mise au point et des aberrations résiduelles. La résolution ponctuelle de Scherzer est approximativement $d = 0,66 C_s^{1/4} \lambda^{3/4}$.

### 5.3 STEM et contraste HAADF
En STEM, une sonde électronique focalisée balaie un échantillon mince et l’image est formée à partir des électrons transmis et diffusés. Le mode HAADF collecte les électrons diffusés à grands angles dans la plage du détecteur annulaire. La diffusion élastique à grand angle et la diffusion thermique diffuse contribuent au signal ; selon les conditions, l’intensité varie approximativement comme $Z^{1.5}$ à $Z^2$. L’image n’est pas un contraste Z pur : épaisseur et orientation cristalline de l’échantillon, alignement du faisceau et angles du détecteur interviennent aussi. Le HAADF est moins sensible aux éléments légers et ne garantit pas à lui seul la détection de l’hydrogène ou du lithium ; d’autres modes STEM ou la spectroscopie peuvent être nécessaires.

## Chapitre 6 : Correction des aberrations et cryomicroscopie

### 6.1 Correcteurs d’aberration sphérique

Le théorème de Scherzer concerne les lentilles électroniques statiques, à symétrie de rotation et sans charge d’espace. Les correcteurs utilisent des champs multipolaires et des symétries supplémentaires pour compenser certaines aberrations. Les conceptions varient ; certains systèmes de type Rose-Haider emploient deux étages hexapolaires et des lentilles de transfert. Le réglage réduit certains termes d’aberration, mais l’alignement et les aberrations résiduelles restent importants.

Une résolution proche de 0,04 nm a été rapportée pour certains TEM/STEM corrigés, dans des conditions précises d’instrument, de tension, d’échantillon et de mesure. Ce n’est pas une valeur générale. L’interprétation dépend aussi de l’épaisseur et de l’orientation de l’échantillon, des aberrations résiduelles et du détecteur. La détection de l’hydrogène ou du lithium ne peut pas être généralisée à partir des seules images HAADF.

### 6.2 Cryomicroscopie électronique (Cryo-EM) et analyse de la structure tridimensionnelle des biomolécules
Parallèlement à la révolution de la correction des aberrations matérielles, c'est la technologie de la « cryomicroscopie électronique (Cryo-EM) » qui a apporté le plus grand changement de paradigme à la microscopie électronique du 21e siècle, particulièrement en sciences de la vie. Pour leurs brillantes réalisations, Jacques Dubochet, Joachim Frank et Richard Henderson ont reçu le prix Nobel de chimie 2017.

Les protéines et les acides nucléiques fonctionnent dans un environnement aqueux. Un échantillon non fixé perd son eau dans le vide poussé du microscope électronique, et le faisceau provoque aussi des dommages dus au rayonnement. La cryo-EM permet l’observation d’échantillons congelés et hydratés à basse température et sous vide, sans garantir un état parfaitement natif.

Les travaux de Dubochet et d’autres équipes ont permis de congeler rapidement des échantillons biologiques aqueux et de les observer dans de la glace vitrifiée plutôt que cristalline. La vitesse dépend de l’échantillon, du support et de l’appareil ; une valeur unique ne peut être généralisée. Le froid peut limiter les mouvements et les dommages, mais n’élimine pas les dommages dus au rayonnement ni ne préserve parfaitement toutes les structures.

De son côté, Frank et ses collaborateurs ont développé un algorithme mathématique d'« analyse de particules isolées (Single Particle Analysis : SPA) » pour reconstruire en 3D la structure tridimensionnelle. Ce procédé s'appuie sur la classification, l'alignement et le calcul de la moyenne, par ordinateur, d'innombrables images 2D en transmission bruitées, de la même molécule prise à l'état cryogénique (les molécules pointant selon des angles aléatoires dans la glace).

Les structures de cryo-EM proches de 1,5 Å sont des exemples de haute résolution pour certains échantillons, pas un résultat typique. La cryo-EM ne dépasse pas systématiquement la cristallographie aux rayons X ; les méthodes sont complémentaires. La glace vitrifiée facilite l’observation sous vide et à basse température, mais ne garantit pas un état parfaitement natif et n’élimine pas les dommages dus au rayonnement.

## Références

- [JEOL: SEM basics and signals](https://www.jeol.com/products/science/sem.php)
- [JEOL: TEM bright-field and dark-field images](https://www.jeol.com/words/emterms/20121023.072658.php)
- [JEOL: Scherzer focus and aberration-corrected TEM](https://www.jeol.com/words/emterms/20121023.040959.php)
- [Nellist et al.: HAADF-STEM Z dependence](https://www.nature.com/articles/s41598-018-30941-5)
- [Patwardhan et al. (2026): Single-particle cryo-EM](https://doi.org/10.1017/S0033583526100249)
- [EMDB: Electron Microscopy Data Bank](https://www.ebi.ac.uk/emdb/)

# Conclusion : Comprendre les limites pratiques

Les microscopes électroniques utilisent les ondes électroniques et les lentilles électromagnétiques pour imager des surfaces, des échantillons minces et des particules biologiques. Leur courte longueur d’onde permet de transférer des détails fins, mais la résolution dépend également des aberrations, de la source, de l’échantillon, des dommages du faisceau, du détecteur et du traitement des données. Le SEM, le TEM, le STEM et la cryo-EM fournissent des informations différentes ; il faut donc interpréter chaque image selon le signal qui l’a formée.

La microscopie électronique ultrarapide et les méthodes computationnelles continuent d’évoluer. Leur résolution temporelle varie selon la technique ; toute affirmation sur le mouvement des atomes doit être liée à un instrument, un échantillon et une mesure précis.

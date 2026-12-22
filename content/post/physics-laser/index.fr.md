---
title: "Physique : Principes du Laser - Émission Stimulée, Inversion de Population et Amplification Optique"
description: "Explorez la physique quantique du laser : les trois processus radiatifs d'Einstein, l'inversion de population, la cavité résonnante, les équations de taux et les impulsions femtoseconde/attoseconde."
slug: "physics-laser"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["laser", "optics", "quantum"]
---

# Physique : Principes du Laser - Émission Stimulée, Inversion de Population et Amplification Optique

Les lasers sont utilisés dans de nombreux domaines, notamment les communications par fibre optique, la lecture de codes-barres, la médecine, le traitement des matériaux et le LiDAR.

« LASER » est l’acronyme de « Light Amplification by Stimulated Emission of Radiation » (amplification de la lumière par émission stimulée de rayonnement).

Cet article présente trois éléments essentiels du fonctionnement d’un laser : l’émission stimulée, l’inversion de population et le résonateur optique.

## 1. Lumière et atomes : absorption, émission spontanée et émission stimulée

Dans un article de 1917, Albert Einstein a traité l’interaction entre le rayonnement et la matière et introduit des coefficients pour l’absorption, l’émission spontanée et l’émission stimulée ([article](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf)). Distinguer ces processus est important pour comprendre les lasers.

### Absorption
Lorsqu’un atome se trouve dans un état d’énergie inférieur ($E_1$), il peut absorber une lumière dont l’énergie correspond à l’écart de transition $h\nu=E_2-E_1$ et passer à l’état supérieur ($E_2$). Ici, $h$ est la constante de Planck et $\nu$ la fréquence de la lumière.

### Émission spontanée
Un atome excité peut passer de façon probabiliste à un état d’énergie inférieur sans être stimulé par un champ lumineux externe et émettre une lumière dont l’énergie correspond à l’écart entre les niveaux. Cette émission n’est pas synchronisée en phase avec un champ incident ; ses distributions angulaire et de polarisation dépendent de la transition et de l’environnement. L’émission spontanée intervient dans la fluorescence, mais la lumière du Soleil est un rayonnement thermique de matière chaude et ne s’explique pas simplement par l’émission spontanée d’atomes isolés.

### Émission stimulée
L’émission stimulée est au cœur du fonctionnement du laser. Lorsqu’une lumière résonnant avec l’énergie de transition $h\nu=E_2-E_1$ interagit avec un atome dans l’état excité $E_2$, celui-ci peut passer à l’état inférieur $E_1$ et émettre de la lumière. Dans la description quantique, cette émission s’ajoute au même mode optique que le champ stimulant et augmente son occupation en photons. La relation de phase, la direction de propagation et la polarisation dépendent du mode du champ et de la transition. Ce processus permet l’amplification optique.

```mermaid
flowchart TD
    A["Atome dans un état excité"] --> B["Lumière incidente dans un mode optique"]
    B --> C["L’émission stimulée ajoute de la lumière au même mode"]
    C --> D["Ce mode optique est amplifié"]
```

## 2. Inversion de population : condition du gain optique net

Pour qu’un milieu laser fournisse un gain optique net, l’émission stimulée doit l’emporter sur l’absorption pour la transition utilisée. À l’équilibre thermique, la distribution de Boltzmann favorise généralement le niveau d’énergie inférieur, de sorte que l’absorption domine. Dans un modèle simple à deux niveaux de même dégénérescence, l’inversion se traduit par une population plus élevée au niveau supérieur qu’au niveau inférieur, $N_2>N_1$. Dans les lasers réels, la dégénérescence des niveaux et la force des transitions comptent aussi ; la condition pertinente est un gain net sur la transition laser.

### Excitation (pompage)
Pour créer l’inversion, il faut fournir de l’énergie de l’extérieur afin d’éloigner le milieu de l’équilibre thermique. C’est le pompage. On peut notamment utiliser le pompage optique par lampe ou autre laser, le pompage électrique par décharge ou injection de courant, et le pompage chimique qui exploite l’énergie d’une réaction chimique.

### Systèmes à trois et quatre niveaux
Le laser à rubis est un exemple classique de système à trois niveaux. Les atomes sont pompés depuis l’état fondamental vers un niveau supérieur, puis se relaxent rapidement vers un niveau laser supérieur métastable. La transition laser les ramène à l’état fondamental. Comme le niveau laser inférieur est l’état fondamental, une grande fraction des atomes doit être pompée pour obtenir l’inversion.

Le laser Nd:YAG est un exemple classique de système à quatre niveaux. Les atomes pompés se relaxent vers le niveau laser supérieur puis, après la transition laser, quittent rapidement le niveau laser inférieur vers l’état fondamental. Ce niveau inférieur restant peu peuplé, l’inversion est généralement plus facile à obtenir que dans un système à trois niveaux. Le laser hélium-néon est lui aussi un système à plusieurs niveaux, mais il comporte un transfert d’énergie par collision de l’hélium excité vers le néon ; il ne se résume pas à un pompage direct simple du néon.

Pour des exemples de schémas de niveaux d’énergie, consultez les [notes de cours d’optique laser de l’Université d’Arizona](https://wp.optics.arizona.edu/opti544/wp-content/uploads/sites/54/2021/03/OPTI-544-Lecture-Posted-03222021.pdf).

## 3. Le résonateur optique : rétroaction et oscillation laser

En présence d’une inversion de population, un milieu amplificateur peut amplifier un mode optique donné. Le maintien de l’oscillation nécessite une rétroaction qui renvoie la lumière dans le milieu amplificateur. Beaucoup de lasers utilisent un résonateur optique composé de deux miroirs de part et d’autre du milieu, mais il existe d’autres configurations, comme les résonateurs en anneau. Un miroir réfléchit la majeure partie de la lumière ; le coupleur de sortie en transmet une fraction déterminée par la conception. Il n’existe pas de pourcentage fixe de réflexion ou de transmission valable pour tous les lasers.

1. Le pompage crée l’inversion de population, tandis que l’émission spontanée et d’autres sources fournissent une lumière initiale dans les modes du résonateur.
2. La lumière circulant dans les modes pris en charge par le résonateur est amplifiée lorsqu’elle traverse le milieu amplificateur.
3. Le résonateur renvoie une partie de la lumière à travers le milieu. L’oscillation commence lorsque le gain par tour complet peut compenser les pertes ; une partie de la lumière sort alors par le coupleur.
4. Un laser réel possède une largeur de raie et une cohérence finies, qui dépendent du résonateur, du milieu amplificateur, des pertes et du bruit. Un laser peut fonctionner en continu ou par impulsions.

### Seuil laser et équations de taux

Le seuil laser correspond à la condition où le gain sur un tour complet du résonateur compense les pertes. L’évolution temporelle des populations et du champ optique est généralement décrite par des équations de taux couplées, qui comprennent les populations des niveaux et le nombre de photons dans le résonateur. À titre d’exemple limité, un modèle simple à deux niveaux de même dégénérescence peut utiliser l’équation suivante pour la densité de population du niveau supérieur :

$$
\frac{dN_2}{dt}=R-\frac{N_2}{\tau}-B\rho(\nu)(N_2-N_1)
$$

Ici, $N_2,N_1$ sont les densités de population des niveaux, $R$ le taux de pompage par unité de volume, $\tau$ la durée de vie de l’émission spontanée, $B$ le coefficient d’Einstein des transitions stimulées et $\rho(\nu)$ la densité d’énergie du rayonnement près de la fréquence $\nu$. Cette équation seule décrit uniquement la variation de la population du niveau supérieur. Le calcul de la sortie, du démarrage ou des oscillations de relaxation exige un modèle couplé plus complet comprenant le niveau inférieur, le champ dans le résonateur et les pertes.

## 4. Propriétés Courantes du Rayonnement Laser

L’oscillation laser résulte du gain optique produit par l’émission stimulée et de la rétroaction d’un résonateur optique. Les propriétés observées dépendent du milieu amplificateur, du résonateur et des conditions de fonctionnement. Les points suivants décrivent des tendances courantes, et non des propriétés idéales parfaitement réalisées par chaque laser.

1. **Largeur spectrale étroite** : De nombreux lasers ont un spectre plus étroit que les sources à large bande, car le résonateur sélectionne les fréquences amplifiées. La largeur de raie réelle dépend du laser et de ses conditions de fonctionnement ; la lumière laser n’est pas parfaitement monochromatique.
2. **Directivité** : Le résonateur favorise la propagation dans certaines directions ; le faisceau émis est donc généralement relativement étroit. Il diverge néanmoins selon un angle fini, qui dépend notamment de sa conception et de sa longueur d’onde.
3. **Cohérence** : L’émission stimulée amplifie la lumière dans un mode optique qui conserve une relation de phase avec le champ stimulant. Dans un laser réel, la corrélation de phase est limitée dans le temps et l’espace et dépend de la largeur de raie et du bruit.
4. **Forte intensité** : Concentrer une puissance optique suffisante sur une petite zone peut produire une forte intensité. Celle-ci dépend de la puissance de sortie, de la taille du foyer, de la durée d’impulsion et d’autres conditions ; elle n’est pas identique pour tous les lasers.

Pour une introduction à l’oscillation et à la directivité des lasers, voir [OpenStax](https://openstax.org/books/university-physics-volume-3/pages/8-6-lasers) et [Cambridge University Press](https://www.cambridge.org/core/books/abs/principles-of-photonics/laser-oscillation/EAE57C0DF25BCAC5FD21ECF4984F72C9).

## 5. Frontières Technologiques et Perspectives d'Avenir

Les systèmes laser utilisent différents milieux amplificateurs et différentes architectures.

- **Les lasers à semi-conducteurs (diodes laser)** sont compacts et très utilisés dans les communications optiques ainsi que dans les lecteurs CD, DVD et Blu-ray.
- **Les lasers à solide**, comme Nd:YAG et titane-saphir, utilisent un cristal ou un verre comme milieu amplificateur. Selon leur conception, ils servent au traitement des matériaux, en médecine et en recherche.
- **Les lasers à fibre** utilisent une fibre optique dopée avec des éléments de terres rares comme milieu amplificateur. Ils peuvent fournir une puissance moyenne élevée et une bonne qualité de faisceau ; ils servent notamment au traitement industriel des matériaux.

Le verrouillage de modes synchronise les phases de plusieurs modes longitudinaux de la cavité et sert couramment à produire des impulsions ultracourtes, notamment dans le domaine des femtosecondes ($10^{-15}$ s). Les impulsions attosecondes ($10^{-18}$ s) sont produites par des méthodes telles que la génération d’harmoniques élevées, dont les composantes cohérentes se combinent pour former une impulsion ultracourte. Le Nobel de physique 2023 a récompensé des méthodes expérimentales produisant des impulsions lumineuses attosecondes pour étudier la dynamique des électrons dans la matière ([Nobel Prize](https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2023-2.pdf)).

Pour des exemples, voir [Cambridge University Press sur les lasers à semi-conducteurs](https://www.cambridge.org/core/books/abs/lasers-and-electrooptics/semiconductor-lasers/EAA0554B0EF2F6C4607891E1A8FB8D95), le [manuel de sécurité laser de l’Université de Boston](https://www.bu.edu/research/files/2017/03/BU-BMC-Laser-Safety-Manual-Rev3-V3-2016-10-13-reformat-FINAL1.pdf) et la présentation des [lasers à fibre par le Lawrence Livermore National Laboratory](https://lmf.llnl.gov/science/expanding-photonics-frontiers/fiber-lasers).

## Conclusion

En 1917, la théorie quantique du rayonnement d’Einstein traitait de l’émission stimulée, un processus utilisé plus tard dans les lasers. En mai 1960, Theodore Maiman et ses collègues ont démontré le premier laser fonctionnel, dont le rubis était le milieu amplificateur. Les lasers associent gain optique, inversion de population et rétroaction ; leurs propriétés dépendent de leur conception. Ils sont aujourd’hui utilisés dans les communications, la mesure, la recherche, la fabrication et la médecine ([article d’Einstein de 1917](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf) ; [histoire du premier laser par HRL Laboratories](https://www.hrl.com/lasers/lsr_laser.html)).

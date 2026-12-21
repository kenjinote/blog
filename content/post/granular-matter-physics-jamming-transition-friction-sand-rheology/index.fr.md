---
title: "Le sable est-il solide ou liquide ? La physique fascinante de la matière granulaire et la transition de blocage"
date: 2026-10-14T01:00:00+09:00
slug: "granular-matter-physics-jamming-transition-friction-sand-rheology"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Science"
  - "Physique"
tags:
  - "Matière granulaire"
  - "Transition de blocage"
  - "Chaînes de force"
  - "Sablier"
  - "Dilatance"
  - "Physique non linéaire"
---

Prenez une poignée de sable sec sur la plage : les grains s'écoulent entre vos doigts avec la fluidité de l'eau. Pourtant, empilez ce même sable en tas et montez dessus : il soutient le poids d'un adulte avec la rigidité d'une dalle de béton. Versez du sable dans un entonnoir ou un sablier : il s'écoule comme un fluide. Pour une ouverture suffisamment grande, le débit granulaire en régime stationnaire peut dépendre assez peu de la hauteur de remplissage. Secouez une boîte de noix mélangées : les grosses noix du Brésil ne coulent pas, mais remontent spontanément à la surface.

Sable, céréales, poudres pharmaceutiques, minerais broyés ou régolithe recouvrant les astéroïdes : tous ces ensembles macroscopiques de particules discrètes constituent ce que la physique nomme la <strong>matière granulaire (Granular Matter)</strong>.

La matière granulaire n'appartient à aucun des trois états classiques de la matière (solide, liquide, gaz). L'énergie potentielle gravitationnelle des grains dépasse de plusieurs billions de fois l'agitation thermique ($k_B T$), et l'énergie mécanique est dissipée de manière irréversible par frottement et collisions inélastiques. Le lauréat du prix Nobel Pierre-Gilles de Gennes qualifiait la matière granulaire de « quatrième état de la matière ».

Cet article explore la mécanique de ces milieux singuliers : de l'effet Janssen visualisant la saturation des contraintes, aux chaînes de force photoélastiques, en passant par la dilatance de Reynolds, la loi de Beverloo et la révolutionnaire transition de blocage (Jamming Transition).

---

## 1. Le « quatrième état » de la matière : nature athermique et dissipation

### 1.1 Fluctuations thermiques négligeables à l’échelle du grain

En thermodynamique, l’énergie thermique $k_B T$ des fluides moléculaires et des milieux continus comme l’eau et l’air est proportionnelle à la température absolue $T$. À température ambiante ($300\,\text{K}$), $k_B T$ vaut environ $4.14 \times 10^{-21}\,\text{J}$ ; $k_B$ est la constante de Boltzmann. Cette énergie entraîne le mouvement brownien des molécules et contribue notamment à la diffusion.

Considérons un grain de quartz courant de diamètre $d = 1\,\text{mm}$ et de masse volumique $\rho = 2.5 \times 10^3\,\text{kg/m}^3$. Sa masse $m$ vaut :
$$m = \frac{\pi}{6} \rho d^3 \approx \frac{3.1416}{6} \times (2500) \times (10^{-3})^3 \approx 1.31 \times 10^{-6}\,\text{kg} = 1.31\,\text{mg}$$

L’énergie potentielle gravitationnelle $\Delta E_g$ nécessaire pour élever ce grain d’une hauteur égale à son diamètre ($h = 1\,\text{mm}$) vaut :
$$\Delta E_g = m g h = (1.31 \times 10^{-6}\,\text{kg}) \times (9.8\,\text{m/s}^2) \times (10^{-3}\,\text{m}) \approx 1.28 \times 10^{-8}\,\text{J}$$

Le rapport entre cette énergie et l’énergie thermique est :
$$\frac{\Delta E_g}{k_B T} \approx \frac{1.28 \times 10^{-8}}{4.14 \times 10^{-21}} \approx 3.1 \times 10^{12}$$

Cette comparaison montre que, pour des grains d’environ 1 mm, les fluctuations thermiques sont généralement négligeables à l’échelle du grain pour provoquer des réarrangements. Cela ne signifie pas que la température thermodynamique, ni toute grandeur appelée « température effective », soit égale au zéro absolu. Dans les systèmes granulaires entraînés, la température granulaire peut plutôt décrire les fluctuations de vitesse ; son sens et sa valeur dépendent de l’état du système et de la définition retenue ([Baldassarri et al. (2005)](https://arxiv.org/abs/cond-mat/0501488) ; [Bi et al. (2015)](https://arxiv.org/abs/1404.1854)).

```mermaid
flowchart TD
    subgraph ComparaisonThermodynamique["Systèmes moléculaires et matière granulaire"]
        Moleculaire["Systèmes moléculaires (eau et gaz)<br>Énergie thermique k_B T ≫ gravité<br>Mouvement brownien spontané et entropie"]
        Granulaire["Matière granulaire (sable et grains)<br>Gravité mgh ≫ k_B T (rapport de 10^12)<br>Réarrangement thermique négligeable à l’échelle du grain"]
    end
    Moleculaire --> Equilibre["Régime de thermodynamique d’équilibre"]
    Granulaire --> HorsEquilibre["Hors équilibre, dissipation par frottement et blocage métastable"]
```

### 1.2 Dissipation d’énergie lors des collisions inélastiques

Les collisions entre grains secs dissipent souvent une partie de l’énergie cinétique par frottement ou déformation des grains. Un modèle de collision simplifié représente ce phénomène par un coefficient de restitution $e<1$. Celui-ci dépend toutefois du matériau et des conditions de collision ; une valeur unique ne convient pas à tous les systèmes ni à toutes les collisions.

Dans un gaz granulaire sans apport d’énergie extérieur, les collisions répétées réduisent les fluctuations de vitesse. Des amas peuvent se former dans certaines conditions, mais cela ne signifie pas que le système se solidifie nécessairement en un temps fini. Les systèmes entraînés par vibration ou cisaillement peuvent rester hors équilibre si l’apport d’énergie compense la dissipation (voir cette [étude expérimentale d’un gaz granulaire en refroidissement libre](https://arxiv.org/abs/0803.3567)).

---

## 2. Le modèle de Janssen : saturation des contraintes dans un silo et hypothèses

### 2.1 Différence avec la pression hydrostatique

Dans un liquide au repos de masse volumique $\rho_f$, la pression relative à la profondeur $z$ vaut $P(z)=\rho_f g z$. Un matériau granulaire peut se comporter différemment, car le frottement contre la paroi cylindrique du silo porte une partie de la charge. Le modèle de Janssen de 1895 idéalise la saturation de la contrainte verticale dans un silo.

### 2.2 Équilibre des forces et hypothèses du modèle

La profondeur $z$ est mesurée vers le bas depuis la surface libre et le silo a un rayon $R$. Pour une masse volumique apparente $\rho_b$, une contrainte verticale $\sigma_v$ et une contrainte de cisaillement pariétale $\tau_w$, l’équilibre d’une fine tranche horizontale donne
$$\frac{d\sigma_v}{dz}=\rho_b g-\frac{2}{R}\tau_w.$$
Le modèle suppose un frottement pariétal suffisamment mobilisé, $\tau_w=\mu_w\sigma_h$, et un rapport de contraintes constant $K=\sigma_h/\sigma_v$. Ici, $\mu_w$ est le coefficient de frottement à la paroi et $\sigma_h$ la contrainte horizontale. Ce sont des hypothèses ; le rapport et l’état de frottement peuvent varier avec la profondeur dans un silo réel.

Avec $\lambda=R/(2K\mu_w)$ et la condition $\sigma_v(0)=0$ à la surface libre, on obtient
$$\sigma_v(z)=\rho_b g\lambda\left(1-e^{-z/\lambda}\right).$$
Le modèle idéal prévoit $\sigma_v\approx\rho_bgz$ près de la surface et une convergence vers $\rho_b g\lambda$ en profondeur. Les mesures peuvent s’écarter de cette forme exponentielle simple (voir ce [commentaire sur l’article original de Janssen](https://arxiv.org/abs/cond-mat/0511618)). Cette équation n’explique pas à elle seule un débit de sablier presque indépendant de la hauteur de remplissage : l’écoulement dépend aussi de la taille de l’ouverture et des grains, du frottement et du régime d’écoulement ; la contrainte à la base ne suffit pas à expliquer le débit observé (voir cette [étude sur l’écoulement d’un sablier](https://arxiv.org/abs/2104.08186)).
## 3. Chaînes de force : transmission hétérogène des charges

### 3.1 Réseaux de forces observés en photoélasticité

Les forces de contact dans un matériau granulaire ne se répartissent pas nécessairement de façon uniforme entre tous les grains. Des expériences quasi bidimensionnelles avec des particules photoélastiques montrent des charges concentrées sur certains contacts, formant des réseaux ramifiés en chaînes. Ces motifs sont appelés chaînes ou réseaux de force. Leur structure dépend de l’arrangement des particules, du frottement, de la charge et de l’échelle d’observation ; les forces de contact individuelles ne sont pas le champ de contraintes macroscopique.

### 3.2 Distribution des forces de contact

On peut normaliser une force de contact par $f=F/\langle F\rangle$. Dans de nombreux empilements granulaires statiques, la partie correspondant aux grandes forces présente une décroissance approximativement exponentielle. La région des faibles forces et les détails de la distribution varient selon le matériau, l’empilement, le frottement, les conditions aux limites et la méthode de mesure. La forme ou le taux de décroissance n’est donc pas une constante universelle ; les contacts faibles ne sont pas non plus dépourvus de charge.

### 3.3 Réorganisation des chemins de charge

Lorsque la charge ou les conditions aux limites changent, le réseau de contacts et les chemins de forces importantes peuvent se réorganiser. Des modifications locales peuvent affecter la réponse globale, mais les chaînes de force ne sont pas de simples colonnes élancées soumises à une règle universelle de flambement. Le déplacement d’une petite fraction fixe de grains ne provoque pas non plus nécessairement un effondrement. La liquéfaction des sols et les ruptures de pente dépendent de plusieurs facteurs, dont la pression interstitielle, la densité, le drainage et les forces entre grains.

[Kollmer et Daniels (2017)](https://arxiv.org/abs/1703.09169) présentent des exemples de mesures photoélastiques et de statistiques de réseaux de force. [Goldenberg et Goldhirsch (2003)](https://arxiv.org/abs/cond-mat/0308603) distinguent les forces à l’échelle des grains des contraintes moyennées à plus grande échelle.
## 4. Dilatance de Reynolds : variation de volume sous cisaillement

### 4.1 Pourquoi le sable humide peut paraître brièvement clair et sec

Un pas sur du sable saturé près de l’eau peut laisser autour de l’empreinte une zone temporairement claire qui semble sèche. Lorsque le sable dense se dilate sous cisaillement, le volume des pores augmente et la pression locale de l’eau diminue. L’eau migre alors du sable saturé voisin vers les nouveaux pores ; avant son arrivée, la surface peut paraître sèche. Lorsque les grains se réarrangent et que l’eau revient, l’aspect change. Cet exemple dépend du degré de saturation et du drainage.

### 4.2 Empilement dense sous cisaillement

Les particules ne peuvent pas se chevaucher. Lorsqu’un assemblage dense et frottant est cisaillé, les grains peuvent monter et passer au-dessus de leurs voisins, ce qui augmente le volume de l’empilement. C’est la dilatance de Reynolds. Un assemblage lâche peut au contraire se compacter sous cisaillement. L’expansion ou la contraction dépend de la densité initiale, de la pression de confinement, de la forme des grains et du chemin de contrainte.

### 4.3 État critique et résistance au cisaillement

À l’état critique en mécanique des sols, le cisaillement se poursuit à volume et contrainte stables, et le taux de dilatance tend vers zéro. La densité de cet état dépend de la pression de confinement et du matériau. Un sable dense peut se dilater au début du cisaillement et atteindre une résistance maximale, mais la relation entre contrainte et dilatance dépend du matériau, de la densité, du chemin de contrainte et du modèle constitutif ; elle ne se réduit pas à une équation universelle unique.

Sur le séchage temporaire du sable humide et la compétition entre dilatance et compaction induite par l’écoulement, voir [Kabla et Senden (2009)](https://doi.org/10.1103/PhysRevLett.102.228301). Cette étude de [rhéologie quasi-statique](https://arxiv.org/abs/0805.0178) illustre une réponse dépendant de la forme des particules.
## 5. Loi de Beverloo et écoulement granulaire

Pour un liquide idéal s’écoulant par un petit orifice, la relation de Torricelli $v=\sqrt{2gH}$ fait dépendre la vitesse de sortie de la hauteur $H$. À l’inverse, l’écoulement granulaire stationnaire par une ouverture assez grande peut dépendre peu de la hauteur de remplissage. Cela ne signifie pas que le débit soit parfaitement constant dans tous les systèmes : les propriétés des grains, la forme de l’ouverture, le frottement aux parois, le tassement et les transitoires interviennent aussi.

Pour un écoulement tridimensionnel par un orifice circulaire, la loi de Beverloo est un ajustement empirique du débit massique observé :

$$W = C \rho_b g^{1/2} (D - k d)^{5/2}$$

Ici, $W$ est le débit massique, $\rho_b$ la masse volumique apparente, $g$ l’accélération de la pesanteur, $D$ le diamètre de l’orifice et $d$ un diamètre représentatif des grains. Les coefficients sans dimension $C$ et $k$ dépendent des grains, de l’orifice et des conditions d’écoulement ; ce ne sont pas des constantes universelles. Cette forme s’applique principalement aux orifices circulaires assez grands pour éviter un blocage persistant. D’autres géométries, comme une fente, ne suivent pas nécessairement le même exposant.

La dépendance en $D^{5/2}$ est cohérente avec une aire effective de l’ordre de $D^2$ multipliée par une vitesse caractéristique de l’ordre de $\sqrt{gD}$, estimée à partir de la gravité et de l’échelle de l’ouverture. Cet argument dimensionnel motive la loi d’échelle sans prouver à lui seul un mécanisme microscopique unique. Le terme $(D-kd)$ est une correction empirique liée à la taille finie des grains. L’« anneau vide » est une représentation de cette correction ; il n’implique pas nécessairement la formation d’une zone vide nettement délimitée ([Beverloo, Leniger et van de Velde (1961)](https://doi.org/10.1016/0009-2509(61)85030-6)).

Quand l’ouverture devient petite par rapport aux grains, des arches temporaires ou persistantes peuvent l’obstruer et arrêter l’écoulement. La probabilité de blocage dépend de plus que du rapport des tailles : la forme et le frottement des grains, la géométrie de l’orifice, la déformabilité et les vibrations comptent aussi. Il n’existe donc pas de valeur critique universelle unique de $D/d$ ([Wang et al. (2021)](https://arxiv.org/abs/2102.00958)).

---
## 6. Transition de blocage : modèles et domaine de validité

Le jamming décrit le moment où un ensemble désordonné de particules peut porter des contraintes et résister à l’écoulement sans cristalliser. Liu et Nagel ont proposé un diagramme de phase conceptuel, défini par la densité, la contrainte et la température, afin de comparer le jamming des matériaux granulaires, des colloïdes, des mousses et des émulsions. Ce diagramme sert de cadre de comparaison ; il ne démontre ni un mécanisme commun ni une transition thermodynamique identique pour tous les systèmes. Assimiler le sable à température ambiante à $T=0$ est une limite de modélisation athérmique où les fluctuations thermiques sont négligées ([Liu et Nagel (1998)](https://www.nature.com/articles/23819)).

Le « point J » désigne une frontière de jamming pour des particules répulsives à température et contrainte appliquée nulles. Pour des sphères tridimensionnelles sans frottement et presque monodisperses, des protocoles courants peuvent donner une fraction d’empilement critique proche de $0{,}64$. Cette valeur dépend toutefois de la distribution des tailles et de la préparation ; l’« empilement aléatoire compact » (RCP) n’a pas de définition universelle unique. Dans les empilements de sphères avec frottement, la fraction de jamming et le nombre moyen de contacts varient avec le frottement et l’histoire de préparation ; le nombre de contacts n’est pas toujours égal à six ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306) ; [Silbert (2010)](https://doi.org/10.1039/C001973A) ; [Kamien et Liu (2007)](https://arxiv.org/abs/cond-mat/0701343)).

Le nombre de coordination $Z$ est le nombre moyen de contacts par particule. Au seuil idéal de jamming des sphères sans frottement, le comptage des contraintes donne, dans la limite thermodynamique, la valeur isostatique $Z_c=2D$, où $D$ est la dimension de l’espace ; en trois dimensions, $Z_c=6$. Cette règle ne s’applique pas telle quelle à tout empilement frottant ni à tout système fini. De plus, les lois de puissance décrivant la coordination et les modules élastiques près du jamming dépendent du potentiel d’interaction, de la préparation et de la grandeur mesurée ; les exposants et les sauts de module ne sont donc pas des constantes universelles ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306)).

---

## 7. Ségrégation sous vibration : l’effet noix du Brésil

Dans un mélange soumis à des vibrations, les grosses particules peuvent s’accumuler au-dessus des petites. Ce tri selon la taille est appelé effet noix du Brésil. Les grosses particules, ou les plus lourdes, ne remontent toutefois pas toujours. Le sens dépend de l’intensité et de la fréquence des vibrations, de la densité, de la forme et du frottement des particules, ainsi que de la géométrie du récipient.

Parmi les mécanismes proposés figurent l’infiltration des petites particules dans les interstices ouverts par les vibrations, des effets analogues à la flottabilité dus au mouvement et la convection granulaire entraînée par les parois. Ils peuvent se concurrencer ou agir ensemble ; leur importance dépend des conditions. Il n’existe pas d’explication universelle où deux mécanismes coopèrent toujours, et les grosses particules ne restent pas nécessairement piégées en surface ([Knight et al. (1993)](https://doi.org/10.1103/PhysRevLett.70.3728)).

Dans certaines conditions, les grosses particules descendent : c’est l’effet noix du Brésil inverse. Modifier les vibrations peut changer le sens de la ségrégation pour un même mélange ([Huerta et Ruiz-Suárez (2003)](https://doi.org/10.1103/PhysRevLett.90.014302) ; [Ellenberger et al. (2006)](https://doi.org/10.1016/j.powtec.2006.03.012)).

---

## 8. Avalanches, angles de pente et criticité auto-organisée (SOC)

### 8.1 Angles de pente à l’arrêt et en écoulement

Le frottement et l’imbrication des grains peuvent maintenir une pente granulaire au repos jusqu’à une certaine inclinaison, au-delà de laquelle une avalanche peut commencer. En mouvement, la pente peut s’arrêter à un angle inférieur. Les appellations et les valeurs mesurées des angles de départ et d’arrêt dépendent notamment de la distribution granulométrique, de l’humidité, du récipient, de la préparation et du protocole expérimental. Il n’existe donc pas de valeur unique valable pour tous les sables.

### 8.2 Le modèle de tas de sable BTW et la criticité auto-organisée

Le modèle de tas de sable proposé en 1987 par Bak, Tang et Wiesenfeld est un modèle de réseau connu pour étudier la criticité auto-organisée (SOC). Des grains sont ajoutés lentement au réseau. Si la hauteur locale dépasse un seuil, ils sont redistribués vers des sites voisins ; d’autres dépassements peuvent déclencher une avalanche. Dans les versions où des grains sont perdus aux bords, l’apport lent alterne avec la relaxation par les avalanches.

Selon ses hypothèses, le modèle peut produire une plage de tailles d’avalanche présentant un comportement en loi de puissance. L’exposant et la distribution dépendent toutefois du modèle, de la dimension et des conditions aux limites. La SOC n’est pas une loi générale établie expliquant tous les phénomènes complexes, tels que les séismes ou les fluctuations des marchés. Identifier une SOC dans un système réel exige des observations et des vérifications indépendantes. Voir le modèle original de [Bak, Tang et Wiesenfeld (1987)](https://doi.org/10.1103/PhysRevLett.59.381).

## 9. Applications industrielles et exploration planétaire

La mécanique des matériaux granulaires concerne l’ingénierie des poudres et des particules, ainsi que les sciences de la Terre et des planètes. L’écoulement, la ségrégation, le compactage et le colmatage dépendent du matériau, de la géométrie des équipements, de l’humidité et des conditions d’exploitation. Ces phénomènes sont donc évalués en combinant expériences, modèles numériques et données de terrain.

| Domaine | Exemples de problèmes granulaires |
|---|---|
| Procédés pharmaceutiques et chimiques | Écoulement des poudres, ségrégation au mélange, compactage et alimentation régulière |
| Génie civil et prévention des risques | Mouvement et dépôt lors de coulées de débris, glissements de terrain et avalanches |
| Construction et matériaux | Granulométrie et empilement des granulats ; écoulement et mise en forme des poudres et constituants du béton |
| Mines, stockage et transport | Transport de matériaux concassés, vidange des silos et trémies, formation de voûtes et colmatage |
| Sciences planétaires | Mouvement du régolithe, impacts et prélèvements en faible gravité |

### 9.1 L’astéroïde Ryugu et la mécanique du régolithe

Hayabusa2 a effectué un premier contact avec la surface de l’astéroïde Ryugu en février 2019 et y a prélevé des matériaux de surface. En avril, la sonde a activé le Small Carry-on Impactor (SCI), qui a formé un cratère artificiel ; en juillet, un second contact a permis de prélever des matériaux sous la surface. Il s’agissait d’opérations distinctes ([JAXA : premier contact](https://www.isas.jaxa.jp/en/topics/002051.html) ; [JAXA : cratère artificiel du SCI](https://www.isas.jaxa.jp/en/topics/002146.html)).

Les observations de la sonde montrent que Ryugu est couvert de blocs et présente une forte porosité, ce qui est compatible avec une structure de type « tas de débris ». La gravité très faible à la surface de l’astéroïde modifie les rôles relatifs de la gravité, des contacts entre grains, des chocs et de la cohésion par rapport à la Terre. L’importance de chaque force dépend de la taille des grains, de l’état de surface et du mouvement. Voir [Watanabe et al. (2019)](https://doi.org/10.1126/science.aav8032) sur la forme et la structure interne de Ryugu, et [Arakawa et al. (2020)](https://doi.org/10.1126/science.aaz1701) sur l’expérience d’impact.

---

## 10. Conclusion : la réponse des matériaux granulaires dépend de leur état

Au repos, le sable porte les charges par un réseau de contacts. En écoulement, les grains se réarrangent ; sous une forte agitation, ils subissent des collisions répétées. Les analogies avec un solide, un liquide ou un gaz décrivent certains aspects de ces états, mais la matière granulaire est un système hors équilibre dont la réponse varie selon les conditions.

La forme et l’empilement des grains, le frottement, les collisions inélastiques et le forçage extérieur interviennent tous. Pour comprendre les tas de sable, les silos ou les surfaces d’astéroïdes, il faut établir les conditions propres à chaque cas et confronter les modèles aux observations.

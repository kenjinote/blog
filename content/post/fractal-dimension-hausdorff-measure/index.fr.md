---
title: "Dimension fractale et mesure de Hausdorff : les dimensions décimales au-delà du mur des entiers et la science de l'autosimilarité"
description: "L'ensemble de Mandelbrot, le paradoxe du littoral et les dimensions fractionnaires entre 1D et 2D. L'ordre naturel révélé par la géométrie et la théorie de la mesure."
slug: "fractal-dimension-hausdorff-measure"
date: "2026-10-03T05:00:00+09:00"
categories: ["mathematics", "physics"]
tags: ["fractal", "hausdorff-dimension", "mandelbrot", "measure-theory"]
image: "eyecatch.jpg"
---

## Introduction : repenser le concept de dimension

L'espace que nous expérimentons au quotidien est perçu comme un espace euclidien en 3 dimensions. Une ligne sur du papier est en 1 dimension, un plan en 2 dimensions et un solide en 3 dimensions. Il s'agit d'une intuition solide qui sert de fondement à la perception spatiale humaine depuis des milliers d'années, depuis Euclide dans la Grèce antique. Cependant, lorsque l'on observe les formes complexes de la nature, ce paradigme de « dimension entière » fait face à une limite décisive. Les nuages ne sont pas des sphères, les montagnes ne sont pas des cônes, les côtes ne sont pas des arcs de cercle. Les branches des arbres, les réseaux sanguins, les trajectoires de la foudre et bien d'autres formes trouvées dans la nature possèdent une « rugosité » fondamentalement différente des objets de la géométrie euclidienne lisse.

La « géométrie fractale » est née comme un nouveau langage pour décrire mathématiquement cette complexité de la nature. Ses fondements théoriques reposent sur la « mesure de Hausdorff » et la « dimension de Hausdorff » associée, des concepts issus des profondeurs de l'analyse réelle et de la théorie de la mesure. Dans cet article, nous expliquerons en profondeur comment la dimension fractale est définie, calculée et appliquée à la compréhension des phénomènes naturels, de la géométrie intuitive à la théorie de la mesure rigoureuse.

---

## Chapitre 1 : Les limites de la géométrie euclidienne et la « rugosité de la nature »

### La question de Benoît Mandelbrot : « Quelle est la longueur de la côte de la Grande-Bretagne ? »

Il existe une question célèbre symbolisant l'aube de la géométrie fractale : « Quelle est la longueur de la côte de la Grande-Bretagne ? (How Long Is the Coast of Britain?) », qui est le titre d'un article publié par Benoît Mandelbrot (Benoit Mandelbrot) dans la revue scientifique "Science" en 1967.

À première vue, cette question semble n'être qu'un problème d'arpentage. Cependant, un profond paradoxe s'y cachait. Supposons que nous voulions mesurer la longueur du littoral en l'approchant avec une règle d'une certaine longueur (par exemple, une longueur de $\eta = 100 \text{ km}$). Que se passe-t-il avec la longueur totale mesurée si nous réduisons la longueur de la règle ($\eta = 10 \text{ km}, 1 \text{ km}, 1 \text{ m}, \dots$) ? S'il s'agit d'une courbe lisse (comme un cercle ou une parabole), la mesure converge vers une certaine valeur finie au fur et à mesure que la règle devient plus petite. C'est la définition classique de la longueur d'une courbe (longueur d'arc).

La précision de mesure d’un littoral réel dépend de la résolution de la carte et du relief décrit. Une règle plus courte peut inclure des baies et des irrégularités plus petites, ce qui augmente la mesure. La relation empirique n’est étayée que sur une plage finie d’échelles.

### L'effet Richardson

Cette dépendance à l’échelle est associée aux mesures empiriques du météorologue Lewis Fry Richardson. Il a mesuré des frontières et des côtes à différentes échelles ; Mandelbrot a repris ces résultats dans son article de 1967. Sa bibliographie cite le travail correspondant de Richardson dans *General Systems Yearbook* 6 (1961).

$$ L(\eta) \propto \eta^{1-D} $$

Dans cette loi de puissance empirique, $D$ est un exposant estimé à partir des mesures. Mandelbrot l’a interprété comme une dimension fractale sur une plage d’échelles appropriée ; cela ne signifie pas qu’une dimension fixe s’applique à toutes les échelles.

Dans le modèle d’une courbe lisse, $D=1$ et la longueur ne dépend pas de l’échelle. À partir des données de Richardson, Mandelbrot a estimé $D \approx 1{,}25$ pour la côte ouest de la Grande-Bretagne. Prolongé mathématiquement jusqu’à $\eta \to 0$, le modèle fait diverger la longueur lorsque $D>1$, mais la loi empirique n’a pas été mesurée jusqu’à cette limite. Les littoraux réels ont des échelles caractéristiques minimale et maximale déterminées par le relief et les matériaux. Il faut donc préciser, avec toute mesure, l’échelle, la carte et la définition du littoral utilisées.

---

## Chapitre 2 : Autosimilarité et dimension de similitude

Le mot fractale (fractal) vient du latin « fractus » (brisé, fragmenté) et a été inventé par Mandelbrot. L'une des caractéristiques les plus fondamentales des fractales est l'« autosimilarité » (self-similarity). Cela fait référence à la propriété où, si vous agrandissez le tout, vous y trouvez la même structure que l'ensemble.

En utilisant cette autosimilarité, nous pouvons dériver une définition intuitive de la dimension appelée « dimension de similitude » (Similarity Dimension).

### Dérivation intuitive de la dimension de similitude $D$

Considérons les propriétés des figures euclidiennes lisses.
- Si on réduit un segment de droite en 1 dimension à l'échelle $1/r$, il faut $r^1$ de ces segments réduits pour reconstituer le segment de droite d'origine.
- Si on réduit un carré en 2 dimensions de $1/r$ sur chaque côté, il faut $r^2$ petits carrés pour reconstituer le carré d'origine.
- Si on réduit un cube en 3 dimensions de $1/r$ sur chaque côté, il faut $r^3$ petits cubes pour reconstituer le cube d'origine.

En général, lorsqu'une figure dans un espace de dimension $d$ est réduite de $1/r$, le nombre de copies $N$ nécessaires pour reconstruire la figure d'origine satisfait la relation :
$$ N = r^d $$
En prenant le logarithme des deux côtés de cette équation, on obtient :
$$ \log N = d \log r $$
et en résolvant pour la dimension $d$, nous pouvons la définir comme suit :

$$ d = \frac{\log N}{\log r} $$

Cette définition étendue aux figures autosimilaires qui n'ont pas de dimension entière est la « dimension de similitude ».

$$ D_s = \frac{\log N}{\log(1/r)} $$

Pour un ensemble auto-similaire engendré par des similitudes, sa dimension de similitude est égale à sa dimension de Hausdorff lorsque la condition de l’ouvert est satisfaite.

Ici, $r$ est le taux de réduction ($0 < r < 1$), et $N$ est le nombre de pièces nécessaires pour recouvrir entièrement la figure d'origine en utilisant cette figure réduite. (Si $r$ est le taux de réduction, le dénominateur est $\log(1/r)$. Dans l'exemple précédent, $r$ était utilisé comme multiplicateur, faites donc attention à la définition des symboles).

### L'ensemble de Cantor (Cantor Set)

Introduit par Georg Cantor en 1883, cet ensemble est l'un des contre-exemples les plus importants de la théorie de la mesure.
La méthode de construction est la suivante :
1. Commencer avec l'intervalle $[0, 1]$ (Étape 0).
2. Retirer le tiers central $(1/3, 2/3)$ (Étape 1 : les intervalles sont $[0, 1/3] \cup [2/3, 1]$).
3. Retirer le tiers central de chaque intervalle restant.
4. Répéter cela à l'infini.

L'ensemble obtenu à la limite (l'ensemble triadique de Cantor) a une propriété d'autosimilarité. Il est composé de $2$ copies de l'ensemble réduit de $1/3$.
Par conséquent, la dimension de similitude est
$$ D = \frac{\log 2}{\log 3} \approx 0.6309 $$
Il s'agit d'un ensemble plus grand que 0 dimension (un point) et plus petit qu'une dimension (une ligne). Étonnamment, la mesure de Lebesgue (la longueur) de cet ensemble est de $0$, tout en contenant un nombre infini indénombrable de points.

### La courbe de Koch (Koch Curve)

C'est une courbe continue mais non dérivable partout inventée par Helge von Koch en 1904.
1. Diviser un segment en trois parties égales.
2. Remplacer le segment central par les deux côtés d'un triangle équilatéral ayant ce segment pour base.
3. Répéter cette opération pour tous les segments de droite.

En une seule opération, la longueur du segment est multipliée par $4/3$. Si on répète à l'infini, la longueur devient $(4/3)^\infty \to \infty$ (longueur infinie). D'un autre côté, la surface délimitée par ceci (le flocon de Koch) est finie. La dimension de similitude de cette courbe avec une surface nulle et une longueur infinie est obtenue par l'assemblage de $N = 4$ copies réduites au taux $r = 1/3$, donc :
$$ D = \frac{\log 4}{\log 3} \approx 1.2618 $$

### Le triangle de Sierpiński (Sierpinski Gasket)

C'est une figure obtenue en creusant répétitivement un triangle inversé au centre d'un triangle équilatéral.
Étant donné qu'il est composé de $N = 3$ copies au taux de réduction $r = 1/2$, la dimension de similitude est
$$ D = \frac{\log 3}{\log 2} \approx 1.5849 $$
La surface (mesure de Lebesgue en 2D) est de 0, mais la longueur 1D est infinie.

---

## Chapitre 3 : Définitions rigoureuses de la mesure extérieure de Hausdorff et de la dimension de Hausdorff

La dimension de similitude est intuitive et facile à calculer, mais ne s’applique qu’aux figures strictement autosimilaires. Felix Hausdorff a établi en 1918 un cadre fondé sur la théorie de la mesure pour des dimensions plus générales. Mandelbrot n’a pas introduit la dimension de Hausdorff ; son article de 1967 a contribué à faire connaître les fractales et la loi d’échelle de Richardson.

En 1918, Felix Hausdorff a étendu la méthode de la théorie de la mesure de Carathéodory et a défini la mesure extérieure de dimension $d$ pour tout nombre réel non négatif $d$.

### $\delta$-recouvrement ($\delta$-cover)

Considérons un sous-ensemble $E$ de $\mathbb{R}^n$. Pour tout $\delta > 0$, une famille de sous-ensembles $\{U_i\}_{i=1}^\infty$ de $E$ telle que
$$ E \subset \bigcup_{i=1}^\infty U_i \quad \text{et} \quad \operatorname{diam}(U_i) \leq \delta $$
est appelée un **$\delta$-recouvrement** de $E$. Ici, $\operatorname{diam}(U_i)$ est le diamètre de $U_i$ (la borne supérieure des distances) $\sup_{x,y \in U_i} \|x - y\|$.

### Mesure extérieure de Hausdorff $\mathcal{H}^d(E)$

Fixons un nombre réel non négatif $d \geq 0$. Pour tout $\delta$-recouvrement $\{U_i\}$ de $E$, considérons la somme des diamètres à la puissance $d$, et prenons son infimum.

$$ \mathcal{H}_\delta^d(E) = \inf \left\{ \sum_{i=1}^\infty (\operatorname{diam} U_i)^d \mathrel{\Big|} \{U_i\} \text{ est un } \delta\text{-recouvrement de } E \right\} $$

Lorsque $\delta$ diminue, la famille des recouvrements admissibles se réduit. Par conséquent, $\mathcal{H}_\delta^d(E)$ ne diminue pas et la limite lorsque $\delta \to 0$ existe (y compris $\infty$).

$$ \mathcal{H}^d(E) = \lim_{\delta \to 0} \mathcal{H}_\delta^d(E) = \sup_{\delta > 0} \mathcal{H}_\delta^d(E) $$

Ce $\mathcal{H}^d(E)$ est appelé la **mesure de Hausdorff de dimension $d$**. Tout ensemble borélien est mesurable au sens de Carathéodory pour la mesure extérieure de Hausdorff. Sa restriction à la tribu borélienne est donc une mesure σ-additive.

Dans le cas où la dimension est un entier $d = n$, $\mathcal{H}^n(E)$ diffère de la mesure de Lebesgue classique de dimension $n$ seulement par un multiple constant (elles correspondent parfaitement si la constante de normalisation est ajustée).

### La dimension de Hausdorff $\dim_H(E)$ en tant que valeur critique de saut

La propriété la plus importante de la mesure de Hausdorff est le comportement de $\mathcal{H}^d(E)$ lorsqu'on modifie la valeur de $d$.
Si nous supposons que pour un certain $d$, $\mathcal{H}^d(E) < \infty$. Alors, pour tout $s > d$,
$$ \sum (\operatorname{diam} U_i)^s = \sum (\operatorname{diam} U_i)^{s-d} (\operatorname{diam} U_i)^d \leq \delta^{s-d} \sum (\operatorname{diam} U_i)^d $$
Lorsque $\delta \to 0$, $\delta^{s-d} \to 0$, de sorte que $\mathcal{H}^s(E) = 0$.
Inversement, si $\mathcal{H}^s(E) > 0$, alors pour tout $d < s$, $\mathcal{H}^d(E) = \infty$.

Si $d < \dim_H(E)$, alors $\mathcal{H}^d(E)=\infty$ ; si $d > \dim_H(E)$, alors $\mathcal{H}^d(E)=0$. Au seuil $d=\dim_H(E)$, la mesure dépend de l’ensemble et peut être nulle, finie et positive, ou infinie.

$$ \dim_H(E) = \inf \{ d \geq 0 \mid \mathcal{H}^d(E) = 0 \} = \sup \{ d \geq 0 \mid \mathcal{H}^d(E) = \infty \} $$

La beauté écrasante de cette définition réside dans le fait que la dimension est strictement et uniquement déterminée pour n'importe quel sous-ensemble de n'importe quel espace métrique, même si l'ensemble cible $E$ n'a pas d'autosimilarité ou s'il s'agit d'un ensemble pathologique. Les dimensions de Hausdorff de l'ensemble de Cantor ou de la courbe de Koch correspondent exactement à la dimension de similitude mentionnée précédemment.

---

## Chapitre 4 : Dimension de comptage de boîtes (dimension de capacité), dimension d'information et dimension d'emballage

Comme la définition fait intervenir l’infimum sur tous les recouvrements admissibles, puis une limite, le calcul direct peut être difficile pour un ensemble général. En mathématiques appliquées et en physique, on utilise donc souvent des grandeurs plus faciles à estimer à partir des données, comme la dimension de comptage de boîtes.

### Dimension de comptage de boîtes (dimension de capacité, Box-counting Dimension)

Découpons l’espace en boîtes de grille de côté $\varepsilon$ et notons $N(\varepsilon)$ le nombre de boîtes qui rencontrent l’ensemble $E$.

Nous utilisons ici la définition standard de la dimension de comptage de boîtes pour un ensemble borné $E$.
Les dimensions de boîte inférieure et supérieure sont définies à l’aide des limites inférieure et supérieure correspondantes :

$$ \underline{\dim}_B(E) = \liminf_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon}, \qquad \overline{\dim}_B(E) = \limsup_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon} $$

Si ces limites coïncident, leur valeur commune est la dimension de boîte. Sinon, il faut distinguer les dimensions inférieure et supérieure.

Cette définition est très pratique et constitue la base des algorithmes (méthode de couverture) pour estimer la dimension fractale dans l'analyse d'images. Cependant, elle présente également des défauts mathématiques. Par exemple, la dimension de comptage de boîtes de l'ensemble des nombres rationnels $\mathbb{Q} \cap [0,1]$ est de $1$, mais la dimension de Hausdorff est de $0$ puisqu'il s'agit d'un ensemble dénombrable. En général, on a $\dim_H(E) \leq \underline{\dim}_B(E) \leq \overline{\dim}_B(E)$.

### Dimension d'information (Information Dimension) et dimensions généralisées

Si l'ensemble fractal a une distribution non uniforme, il ne suffit pas de simplement compter les boîtes. Soit $P_i$ la mesure (probabilité) contenue dans chaque boîte $i$. En utilisant l'entropie de Shannon $I(\varepsilon) = - \sum P_i \log P_i$, la dimension d'information $D_1$ est définie :

$$ D_1 = \lim_{\varepsilon \to 0} \frac{\sum P_i \log P_i}{\log \varepsilon} $$

La dimension d’information $D_1$ est définie lorsque cette limite existe ; sinon, on distingue les dimensions d’information inférieure et supérieure.

De plus, la théorie des « multifractales » (fractales multiples) basée sur l'entropie étendue d'Alfréd Rényi conduit au concept de dimensions généralisées (dimensions de Rényi) $D_q$.

### Dimension d'emballage (Packing Dimension)

Tricot et Taylor ont introduit la dimension de packing en 1982 comme pendant de la dimension de Hausdorff. Sa construction formelle commence par des sommes de packing sur des petites boules disjointes centrées dans $E$, puis définit la mesure de packing par régularisation extérieure à l’aide de recouvrements. « Empiler des boules dans l’ensemble » donne une intuition de cette construction.
Pour tout ensemble, $\dim_H(E) \leq \dim_P(E) \leq \overline{\dim}_B(E)$.

---

## Chapitre 5 : L'ensemble de Mandelbrot et l'ensemble de Julia en dynamique complexe

En discutant de la géométrie fractale, il est impossible d'éviter le monde de la dynamique complexe (Complex Dynamics). En particulier, l'« ensemble de Mandelbrot » (Mandelbrot set), généré à partir d'applications quadratiques extrêmement simples sur le plan complexe, est considéré comme l'une des figures les plus complexes et les plus belles de l'histoire des mathématiques.

### Application quadratique complexe $z_{n+1} = z_n^2 + c$

Considérons un système dynamique paramétré par un nombre complexe $c \in \mathbb{C}$. En partant de la valeur initiale $z_0 = 0$, nous générons une suite $\{z_n\}$ avec la relation de récurrence suivante :

$$ z_{n+1} = z_n^2 + c $$

L'ensemble des paramètres $c$ pour lesquels cette suite ne diverge pas lorsque $n \to \infty$ et reste bornée est appelé l'**ensemble de Mandelbrot $\mathcal{M}$**.

$$ \mathcal{M} = \left\{ c \in \mathbb{C} \mathrel{\Big|} \sup_{n} |z_n| < \infty, \text{ avec } z_0 = 0 \right\} $$

Pour $c$ fixé, l’ensemble des valeurs initiales dont les orbites sont bornées est l’ensemble de Julia rempli $K_c$, et sa frontière $J_c=\partial K_c$ est l’ensemble de Julia. Dans cette famille quadratique, $c \in \mathcal{M}$ si et seulement si $K_c$ est connexe. L’ensemble de Mandelbrot est donc le lieu des paramètres qui classe la connexité des ensembles de Julia remplis.

### Théorème de Shishikura : dimension du bord de Mandelbrot

Le bord de l’ensemble de Mandelbrot est complexe. En agrandissant certaines zones, on peut trouver de petites copies qui lui ressemblent. Le même motif n’apparaît toutefois ni en tout point du bord ni à toute échelle : il ne s’agit pas d’une autosimilarité exacte partout.

Quelle est la « complexité » de cette frontière mathématiquement ? En 1998, le mathématicien japonais Mitsuhiro Shishikura a prouvé un théorème monumental en dynamique complexe.

**Théorème (Shishikura, 1998)**
La dimension de Hausdorff de la frontière de l'ensemble de Mandelbrot $\partial \mathcal{M}$ est exactement de $2$.
$$ \dim_H(\partial \mathcal{M}) = 2 $$

Le théorème de Shishikura établit que le bord de Mandelbrot est de dimension de Hausdorff $2$, soit la dimension du plan. Cela témoigne de sa complexité géométrique, mais ne signifie ni que le bord ait une aire positive ni qu’il remplisse le plan. La question de savoir si sa mesure de Lebesgue bidimensionnelle (aire) est positive reste ouverte.

---

## Chapitre 6 : Les fractales dans la physique et la nature

La géométrie fractale et la dimension de Hausdorff servent en physique, en biologie, en cosmologie et dans d’autres domaines à décrire des formes complexes et leur dépendance à l’échelle. De nombreuses structures naturelles peuvent être approchées par des modèles fractals sur certains intervalles.

### Turbulence et dynamique des fluides

Les tourbillons et les transferts d’énergie dans la turbulence couvrent plusieurs échelles. La cascade de Richardson–Kolmogorov est l’un des modèles décrivant ce comportement. Toute turbulence n’est pas un fractal exact, même si certains écoulements ou structures dissipatives sont étudiés comme fractals sur des plages d’échelles finies. Cette analyse décrit la structure de l’écoulement ; elle ne résout pas à elle seule les équations de Navier–Stokes.

### Trajectoire du mouvement brownien $D=2$

Le mouvement brownien (processus de Wiener) modélise le déplacement irrégulier de particules dans un liquide ou un gaz. Une trajectoire brownienne standard est presque sûrement continue partout et dérivable nulle part.
$$ \dim_H(\text{Brownian path}) = 2 \quad \text{almost surely} $$
Une dimension de Hausdorff égale à 2 signifie que la trajectoire atteint la dimension du plan ambiant. Cela ne signifie pas qu’elle possède une aire positive.

À petite échelle, les galaxies se regroupent en amas et en filaments, et leur distribution peut présenter une dépendance d’échelle de type fractal. Certaines campagnes d’observation trouvent aussi une transition vers l’homogénéité à grande échelle, autour de 70–100 $h^{-1}$ Mpc dans certaines analyses. Cette transition dépend de l’échantillon et de la méthode ; décrire tout l’Univers comme un seul fractal de dimension $D \approx 1{,}2$–$2{,}0$ est donc trompeur.

### Réseaux de transport optimaux des alvéoles et des vaisseaux sanguins

Certaines structures biologiques ramifiées, comme les voies respiratoires et les vaisseaux sanguins, peuvent être approchées par des lois d’échelle fractales sur des plages finies. L’autosimilarité ne vaut que pour un nombre limité de générations et de longueurs ; la taille des organes et les tissus en fixent les limites.
Les ramifications peuvent faciliter les échanges et le transport de matière dans un espace limité. La surface d’un poumon réel est finie ; cela ne signifie pas que la sélection naturelle ait choisi un fractal mathématique idéal ou créé une surface infinie.

## Conclusion : décrire les dimensions avec précision

Les dimensions réelles sont utiles pour décrire la géométrie de certains ensembles. Des exemples comme l’ensemble de Cantor et la courbe de Koch montrent que la dimension peut s’écarter de l’intuition euclidienne. Dans les applications naturelles, la dimension fractale dépend du modèle et de la plage de mesure.

La dimension de Hausdorff quantifie la structure géométrique et l’irrégularité. Pour l’appliquer aux littoraux, aux arbres ou à la turbulence, il faut préciser la grandeur mesurée, sa définition et l’échelle d’observation.

## Références

- [Benoit B. Mandelbrot, “How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension,” *Science* 156 (1967), 636–638](https://doi.org/10.1126/science.156.3775.636)
- [Mitsuhiro Shishikura, “The Hausdorff Dimension of the Boundary of the Mandelbrot Set and Julia Sets,” *Annals of Mathematics* 147 (1998)](https://arxiv.org/abs/math/9201282)
- [The WiggleZ Dark Energy Survey: the transition to large-scale cosmic homogeneity, *MNRAS* 425 (2012)](https://academic.oup.com/mnras/article/425/1/116/996621)
- [T. R. Nelson, B. J. West, and A. L. Goldberger, “The fractal lung: universal and species-related scaling patterns,” *Experientia* 46, no. 3 (1990), 251–254](https://pubmed.ncbi.nlm.nih.gov/2311717/)
- [Wolfram MathWorld: Coastline Paradox](https://mathworld.wolfram.com/CoastlineParadox.html)
- [Kenneth Falconer, “A Selective Survey of Projections,” section “Packing measure and dimension”](https://people.maths.bris.ac.uk/~matmj/falconer.pdf)
- [John E. Hutchinson, “Fractals and Self-Similarity,” *Indiana University Mathematics Journal* 30 (1981), 713–747](https://doi.org/10.1512/iumj.1981.30.30055)
- [H. G. E. Hentschel and I. Procaccia, “The infinite number of generalized dimensions of fractals and strange attractors,” *Physica D* 8 (1983), 435–444](https://doi.org/10.1016/0167-2789(83)90235-X)

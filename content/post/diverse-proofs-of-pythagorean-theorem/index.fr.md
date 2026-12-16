---
title: "Preuves diverses du théorème de Pythagore : De la géométrie et l'algèbre à Einstein"
description: "Découvrez des preuves fascinantes du théorème de Pythagore. Explorez la beauté des mathématiques d'Euclide à Einstein à travers différentes perspectives."
slug: "diverse-proofs-of-pythagorean-theorem"
date: "2026-09-20T15:15:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: 
  - "Géométrie"
  - "Algèbre"
  - "Preuve"
  - "Histoire"
  - "Théorème de Pythagore"
---

## Introduction

Le théorème de Pythagore relie les longueurs des côtés d’un triangle rectangle. [Des documents babyloniens](https://plato.stanford.edu/archives/sum2022/entries/pythagoras/) contiennent des exemples de triplets d’entiers aujourd’hui appelés triplets pythagoriciens, mais on ignore qui a formulé ou démontré en premier la relation générale. La proposition I.47 des *Éléments* d’Euclide est un ancien raisonnement systématique qui nous est parvenu.

Cet article présente la preuve par les aires d’Euclide, une preuve par similitude, la preuve par trapèze de James Garfield et une reconstruction inspirée du souvenir d’Einstein. Le nombre de preuves connues dépend de la manière de compter les variantes ; « des centaines » n’est pas un total définitif.

```mermaid
graph TD
  A["Triangle rectangle"] -->|"Longueur de l'hypoténuse c"| B["c^2"]
  A -->|"Longueur de la base a"| C["a^2"]
  A -->|"Longueur de la hauteur b"| D["b^2"]
  C -->|"Additionner"| E["a^2 + b^2"]
  D -->|"Additionner"| E
  E -->|"Égale"| B
```

---

## 1. Preuve géométrique basée sur les "Éléments" d'[Euclide](https://kenji.blog/fr/p/euclid/)

L'ancien mathématicien grec [Euclide](https://kenji.blog/fr/p/euclid/) a fourni une preuve visuelle et rigoureuse dans son livre "Éléments" (Livre I, Proposition 47), parfois appelée **la preuve du moulin à vent**.

### Idée de la preuve

Tracez trois carrés, chacun utilisant l'un des côtés du triangle rectangle comme côté. La preuve utilise la congruence des triangles et l'équivalence des aires pour montrer que l'aire du plus grand carré (celui sur l'hypoténuse $c$) est égale à la somme des aires des deux autres carrés (sur les côtés $a$ et $b$).

1. Tracez, par le sommet de l'angle droit, une droite parallèle à un côté du carré construit sur l'hypoténuse. Elle divise ce carré en deux parallélogrammes.
2. Dans la preuve d'Euclide, la congruence de triangles permet de montrer que l'aire du petit carré $a^2$ est égale à celle du parallélogramme correspondant.
3. De même, l'aire du carré moyen $b^2$ est égale à celle de l'autre parallélogramme.
4. En conséquence, $a^2 + b^2$ correspond exactement à l'aire du grand carré $c^2$.

Bien que cette méthode paraisse complexe en raison des nombreuses lignes auxiliares, c'est une preuve profondément magnifique réalisée entièrement par la géométrie pure.

---

## 2. Preuve algébrique utilisant des triangles semblables

Ensuite, nous présentons une preuve qui utilise le rapport de similitude des triangles. Cette méthode nécessite un minimum de calculs et présente une progression logique très élégante.

### Étapes de la preuve

Dans un triangle rectangle $ABC$, tracez une ligne perpendiculaire $CD$ depuis le sommet de l'angle droit $C$ vers l'hypoténuse $AB$. Cela divise le grand triangle d'origine en deux triangles rectangles plus petits.

```mermaid
graph LR
  T1["Grand triangle ABC"] -->|"Semblable"| T2["Petit triangle ACD"]
  T1 -->|"Semblable"| T3["Petit triangle CBD"]
```

À ce stade, les trois triangles (le triangle d'origine et les deux plus petits divisés) sont tous semblables les uns aux autres.

- $\triangle ABC \sim \triangle ACD$
- $\triangle ABC \sim \triangle CBD$

Étant donné que le rapport des côtés correspondants dans les triangles semblables est égal, les relations suivantes sont vérifiées :

1. Pour $\triangle ABC$ et $\triangle ACD$ :
   $$ \frac{c}{b} = \frac{b}{AD} \implies b^2 = c \cdot AD $$

2. Pour $\triangle ABC$ et $\triangle CBD$ :
   $$ \frac{c}{a} = \frac{a}{DB} \implies a^2 = c \cdot DB $$

Ajoutez ces deux équations ensemble :

$$ a^2 + b^2 = c \cdot DB + c \cdot AD = c \cdot (DB + AD) $$

Ici, puisque $DB + AD = c$ (la longueur totale de l'hypoténuse),

$$ a^2 + b^2 = c \cdot c = c^2 $$

Ainsi, le théorème est prouvé. Cette approche démontre brillamment la fusion de **l'algèbre** et de la **géométrie**.

---

## 3. La preuve du président James A. Garfield

James A. Garfield était un homme politique qui devint plus tard le vingtième président des États-Unis. En 1876, alors qu’il était membre du Congrès, une démonstration de sa part calculant l’aire d’un trapèze de deux façons fut publiée. La configuration et les calculs sont présentés ci-dessous. Voir [l’explication de la Mathematical Association of America](https://old.maa.org/press/periodicals/convergence/mathematical-treasure-james-a-garfields-proof-of-the-pythagorean-theorem).

Garfield place deux triangles rectangles congruents dans un trapèze de manière à y délimiter un triangle rectangle isocèle dont les côtés de l’angle droit sont les hypoténuses $c$. Les côtés parallèles du trapèze mesurent $a$ et $b$, et sa hauteur vaut $a+b$.

Placez deux triangles rectangles congruents (avec des longueurs de côté $a, b, c$) en ligne droite le long d'un seul axe, et connectez leurs sommets pour former un trapèze.

L'aire du trapèze peut être calculée de deux manières différentes.

**Méthode 1 : Utilisation de la formule du trapèze**
Les longueurs des deux côtés parallèles sont $a$ et $b$, et la hauteur est $a + b$.
$$ \text{Aire} = \frac{1}{2} \cdot (a + b) \cdot (a + b) = \frac{1}{2} (a^2 + 2ab + b^2) $$

**Méthode 2 : Comme somme des aires de trois triangles**
À l'intérieur du trapèze se trouvent les deux triangles rectangles d'origine et un triangle rectangle isocèle dont deux côtés sont de longueur $c$.
$$ \text{Aire} = \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} c^2 \right) = ab + \frac{1}{2} c^2 $$

Puisque ces deux aires sont égales, nous pouvons établir une équation :

$$ \frac{1}{2} (a^2 + 2ab + b^2) = ab + \frac{1}{2} c^2 $$

Multiplier les deux côtés par 2 et développer donne :

$$ a^2 + 2ab + b^2 = 2ab + c^2 $$

Soustraire $2ab$ des deux côtés permet de déduire brillamment le **théorème de [Pythagore](/fr/p/pythagoras/)** :

$$ a^2 + b^2 = c^2 $$

La preuve de Garfield, créée par quelqu'un qui était à la fois un politicien et un talent mathématique, se caractérise par sa simplicité et sa facilité de compréhension extrême.

---

## 4. Reconstruction de la preuve d’Einstein par similitude et rapports d’aires

### De la similitude au rapport d’aires

Dans ses notes autobiographiques, Einstein raconte qu’aux environs de douze ans il a trouvé seul une « démonstration » du théorème de [Pythagore](/fr/p/pythagoras/) à l’aide de triangles semblables. Il n’a toutefois pas laissé cette démonstration par écrit. L’argument ci-dessous est une reconstruction couramment présentée, fondée sur la similitude et les rapports d’aires ; ce n’est pas une copie vérifiée de sa preuve originale. Voir [cette présentation de la reconstruction](https://www.newyorker.com/tech/annals-of-technology/einsteins-first-proof-pythagorean-theorem).

Dans un triangle rectangle, abaissons une hauteur du sommet de l’angle droit jusqu’à l’hypoténuse. Le triangle initial est ainsi partagé en deux triangles rectangles plus petits, et les trois triangles sont semblables.

Pour des triangles semblables, le rapport entre l’aire du triangle et celle du carré construit sur son hypoténuse est constant. Appelons ce rapport positif $f$. Les aires des triangles dont les hypoténuses mesurent $c$, $a$ et $b$ sont alors $fc^2$, $fa^2$ et $fb^2$.

L’aire du grand triangle est la somme des aires des deux petits ; ainsi,

$$
fc^2=fa^2+fb^2
$$

En divisant par $f$, on obtient

$$
c^2=a^2+b^2
$$

Le raisonnement repose sur le rapport d’aires commun aux triangles semblables et sur l’additivité de l’aire ; l’analyse dimensionnelle seule ne suffit pas à établir ce rapport.

---

## Conclusion

Le théorème de Pythagore peut se démontrer à l’aide d’idées différentes : aires de carrés, triangles semblables ou comparaison des aires d’un trapèze. La section sur Einstein est une reconstruction inspirée de son souvenir, et non un original de sa preuve qui aurait été conservé. Le nombre de démonstrations dépend de la manière de compter les variantes. Les comparer montre comment une même relation apparaît sous plusieurs angles mathématiques.

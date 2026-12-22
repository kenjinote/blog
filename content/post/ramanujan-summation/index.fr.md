---
title: "Sommation de Ramanujan et sens régularisé de 1+2+3+…=-1/12"
description: "La somme ordinaire des entiers positifs diverge, tandis que le prolongement analytique donne ζ(-1)=-1/12. Cet article distingue la sommation de Ramanujan de la régularisation zêta et présente la somme d'Abel, l'effet Casimir et la théorie des cordes bosoniques."
slug: "ramanujan-summation"
date: "2026-09-14T13:20:38+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "physics"]
tags:
  - "Séries infinies"
  - "Prolongement analytique"
  - "Ramanujan"
  - "Fonction zêta"
  - "Mécanique quantique"
---

## 1. Introduction : L'idée étrange d'additionner une infinité de termes

Dans une addition ordinaire, les sommes partielles croissent sans limite lorsque l'on ajoute des nombres positifs. La série $1+2+3+4+\dots$ diverge donc vers $+\infty$ au sens usuel.

Cependant, certaines méthodes de sommation ou de régularisation associent une valeur finie à des séries divergentes. Une écriture abrégée bien connue est

$$
1+2+3+4+\dots=-\frac{1}{12}.
$$

Cela ne signifie pas que la somme ordinaire des entiers positifs est négative. Cette écriture abrège une valeur régularisée, par exemple celle qu'on obtient par prolongement analytique de la fonction zêta. Le mathématicien indien [Srinivasa Ramanujan](https://kenji.blog/fr/p/ramanujan/) a lui aussi étudié une méthode de sommation des séries divergentes, mais la sommation de Ramanujan et la régularisation zêta ont des définitions distinctes qu'il ne faut pas confondre.

Cet article distingue les sommes ordinaires des valeurs régularisées, présente la sommation d'Abel et le prolongement analytique de la fonction zêta, puis explique comment des méthodes de régularisation apparentées interviennent dans les discussions sur l'effet Casimir et la théorie des cordes bosoniques.

---

## 2. Séries divergentes et différentes méthodes de sommation

### La série de Grandi

Commençons par la série de Grandi :

$$
1-1+1-1+\dots
$$

Ses sommes partielles ordinaires alternent entre $1$ et $0$ et n'ont donc pas de limite. La série diverge au sens usuel ; il n'est pas justifié de regrouper ses termes pour obtenir $0$ ou $1$.

La sommation d'Abel est une autre méthode. Pour $0<x<1$, la série entière converge, puis on prend sa limite lorsque $x\to1^-$ :

$$
\lim_{x\to1^-}(1-x+x^2-x^3+\dots)
=\lim_{x\to1^-}\frac{1}{1+x}=\frac{1}{2}.
$$

Ainsi, $1/2$ est la somme d'Abel de la série de Grandi, et non sa somme ordinaire.

### Une autre série : la série alternée

Considérons maintenant

$$
1-2+3-4+5-\dots.
$$

Cette série ne converge pas non plus au sens usuel. Pour $0<x<1$, sa série entière régularisée par la méthode d'Abel vaut

$$
1-2x+3x^2-4x^3+\dots=\frac{1}{(1+x)^2}.
$$

Sa limite lorsque $x\to1^-$ est $1/4$. C'est la somme d'Abel de la série alternée, et non sa somme ordinaire.

### Vers la sommation de Ramanujan

Les sommes partielles ordinaires des entiers positifs croissent sans limite :

$$
1+2+3+4+\dots=+\infty\quad (\text{somme ordinaire}).
$$

Les raisonnements sur la somme d'Abel et les règles algébriques habituelles pour les sommes finies ne peuvent pas être appliqués sans justification aux séries divergentes. Par exemple, soustraire terme à terme $1-2+3-4+\dots$ de $1+2+3+\dots$ ne démontre pas l'existence d'une somme ordinaire finie.

Il existe des méthodes de sommation et de régularisation qui associent des valeurs finies à des séries divergentes. La valeur connue $-1/12$ est la valeur $\zeta(-1)$ obtenue par prolongement analytique de la fonction zêta et apparaît dans d'autres contextes de régularisation ; ce n'est pas la somme ordinaire. Il faut préciser la méthode et sa définition ([Bietenholz, « From Ramanujan to renormalization »](https://arxiv.org/abs/2102.09371)).

---

## 3. Prolongement analytique et fonction zêta de [Riemann](https://kenji.blog/fr/p/riemann/)

Les manipulations algébriques parfois présentées pour les séries divergentes peuvent ressembler à des artifices. On ne peut pas appliquer des règles arithmétiques à une série divergente sans vérifier que les opérations sont valides.

Le prolongement analytique fournit une méthode précise pour étendre une fonction au-delà du domaine où sa série initiale converge.

### La fonction zêta de [Riemann](https://kenji.blog/fr/p/riemann/)

Pour les nombres complexes $s$ tels que $\operatorname{Re}(s)>1$, la fonction zêta de Riemann est définie par la série convergente

$$
\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}
=1^{-s}+2^{-s}+3^{-s}+4^{-s}+\dots.
$$

Pour $s=2$, on retrouve le problème de Bâle, avec $\zeta(2)=\pi^2/6$.

### Extension par prolongement analytique

Pour $s=-1$, la série initiale $\sum_{n=1}^{\infty}n^{-s}$ ne converge pas, mais la fonction zêta prolongée analytiquement possède une valeur en ce point :

$$
\zeta(-1)=-\frac{B_2}{2}=-\frac{1}{12},
$$

où $B_2=1/6$ est le deuxième nombre de Bernoulli. Ainsi, $-1/12$ est la valeur obtenue par prolongement analytique, c'est-à-dire la valeur régularisée par la fonction zêta. Écrire $1+2+3+\dots=-1/12$ est une notation abrégée qui omet cette régularisation ; cela ne signifie pas que la somme ordinaire soit négative. Le lien avec la sommation de Ramanujan dépend lui aussi de la méthode de sommation précise employée ([Bietenholz, « Ramanujan summation and the Casimir effect »](https://arxiv.org/abs/2201.00076)).

---

## 4. Applications en physique : effet Casimir et théorie des cordes bosoniques

La valeur $-1/12$ apparaît aussi dans les discussions sur la régularisation des sommes divergentes de modes en physique. À elle seule, elle n'explique pas une force mesurée expérimentalement.

### L'effet Casimir

Les fréquences permises d'un champ quantique dépendent de ses conditions aux limites. Dans l'effet Casimir, la disposition des plaques conductrices modifie les modes du champ électromagnétique et produit une force entre les plaques.

L'énergie de point zéro $\frac{1}{2}\sum\hbar\omega$ diverge pour chaque configuration. Pour calculer la force physique, on compare la configuration à une référence où les plaques sont séparées d'une distance infinie et on régularise la différence si nécessaire. Pour deux plaques conductrices idéales et parallèles, l'énergie par unité de surface et la pression sont

$$
\frac{E}{A}=-\frac{\pi^2\hbar c}{720a^3},\qquad
P=-\frac{\pi^2\hbar c}{240a^4}.
$$

Le calcul porte sur l'ensemble du spectre des modes ; il ne consiste pas simplement à remplacer $1+2+3+\dots$ par $-1/12$ ([Casimir, 1948](https://web.mit.edu/kardar/www/research/seminars/Casimir/Casimir1948.pdf), [Bietenholz, 2022](https://arxiv.org/abs/2201.00076)).

La régularisation par la fonction zêta est l'une des méthodes permettant de traiter ce type de somme de modes. La régularisation est un outil de calcul ; elle ne transforme pas une somme ordinaire divergente en série convergente.

### Théorie des cordes bosoniques

La théorie des cordes bosoniques est une théorie distincte, et non une version primitive de la théorie des supercordes. Dans la quantification standard en jauge du cône de lumière d'une corde bosonique en espace-temps plat, il existe $D-2$ modes transverses physiques. La régularisation zêta de leur énergie de point zéro donne l'intercept $a$ du spectre de la corde ouverte :

$$
a=-\frac{D-2}{2}\sum_{n=1}^{\infty}n
\;\overset{\text{régularisation zêta}}{=}\;
\frac{D-2}{24}.
$$

Pour que le spectre standard de la corde ouverte préserve la symétrie de Lorentz, il faut $a=1$. On obtient alors la dimension critique $D=26$. Ce résultat découle de la régularisation de l'énergie de point zéro des oscillateurs et d'une condition de cohérence de la théorie quantique ; il ne signifie pas que la somme ordinaire vaut $-1/12$.

La dimension critique de la théorie des supercordes est $10$ et découle de conditions de cohérence dans une théorie qui inclut des fermions. Elle ne résulte pas de l'application directe du calcul précédent pour la corde bosonique ([Krishnan, « An Invitation to String Theory »](https://arxiv.org/abs/hep-th/0603102)).

---

## 5. Conclusion

La notation abrégée $1+2+3+4+\dots=-1/12$ peut induire en erreur si l'on ne distingue pas la somme ordinaire d'une valeur régularisée. Les sommes partielles ordinaires divergent vers $+\infty$ ; $-1/12$ est une valeur associée à une méthode de sommation ou de régularisation explicitement indiquée, comme le prolongement analytique de la fonction zêta.

Le prolongement analytique et la régularisation sont des outils mathématiques permettant d'étendre des fonctions ou de traiter des sommes divergentes de modes. Lorsqu'on les utilise, il faut préciser leur définition et les conditions appliquées dans le calcul physique.

La sommation de Ramanujan illustre les différences subtiles entre les méthodes de sommation et les outils mathématiques employés en physique.

```mermaid
graph LR
    A1["La somme ordinaire diverge"] -->|"Préciser la méthode de sommation"| A2["Valeur régularisée (méthode indiquée)"]
    A3["Fonction zêta de Riemann"] -->|"Prolongement analytique"| A2
    A2 -->|"Régularisation zêta"| B1["Calcul de l'effet Casimir"]
    A2 -->|"Régularisation zêta et condition de cohérence"| B2["Corde bosonique (D=26)"]
    B1 --> C["Différence entre configurations"]
```

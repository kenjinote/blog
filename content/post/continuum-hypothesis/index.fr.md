---
title: "L’hypothèse du continu : la question de Cantor et son indépendance de ZFC"
description: "Une plongée approfondie dans l'histoire et le contexte mathématique de l'hypothèse du continu (HC) proposée par Georg Cantor, ainsi que les preuves de son indépendance par Gödel et Cohen."
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Hypothèse du continu", "Cantor", "Infini", "Mathématiques"]
---

## 1. Introduction : Mesurer la taille de l'infini

L’infini fait depuis longtemps l’objet de débats philosophiques. Dans la seconde moitié du XIXe siècle, [Georg Cantor](https://kenji.blog/fr/p/cantor/) a développé la théorie des ensembles et des méthodes rigoureuses pour comparer les ensembles infinis. Des idées antérieures sur la comparaison des infinis existaient, mais ses travaux ont contribué à établir le cadre mathématique moderne et à montrer que les ensembles infinis peuvent avoir **des cardinalités différentes**.

En considérant l'ensemble des entiers naturels $\mathbb{N}$ et l'ensemble des nombres réels $\mathbb{R}$, [l'argument de la diagonale de Cantor](/fr/p/cantors-diagonal-argument/) a montré que l'ensemble des nombres réels est « strictement plus grand » que l'ensemble des entiers naturels. Le cardinal des entiers naturels est noté $\aleph_0$ (aleph-zéro), et le cardinal des nombres réels est $\mathfrak{c}$ (cardinalité du continu) ou $2^{\aleph_0}$. Selon le théorème de Cantor, $\aleph_0 < 2^{\aleph_0}$.

Ici, Cantor s'est posé une question naturelle. « Existe-il un ensemble dont la cardinalité se situe au **milieu** , entre la cardinalité des entiers naturels et celle des nombres réels ? »
C'est le début de l'**Hypothèse du continu** ([Continuum Hypothesis](https://kenji.blog/fr/p/continuum-hypothesis/), HC), qui allait plus tard ébranler les fondements des mathématiques.

## 2. Définition rigoureuse de l'hypothèse du continu (HC)

L'hypothèse du continu est formulée comme suit.

> **Hypothèse du continu (HC)**
> Il n'existe aucun ensemble dont la cardinalité est strictement supérieure à celle des entiers naturels $\aleph_0$ et strictement inférieure à celle des nombres réels $2^{\aleph_0}$.
> C'est-à-dire, $\aleph_1 = 2^{\aleph_0}$.

Ici, $\aleph_1$ désigne la cardinalité infinie immédiatement supérieure à $\aleph_0$. Si l'HC est vraie, la taille de l'ensemble des nombres réels est le deuxième infini le plus grand après celui de l'ensemble des entiers naturels.

### Représentation des formules avec KaTeX

Mathématiquement, pour tout ensemble infini $S$, la cardinalité de son ensemble des parties $\mathcal{P}(S)$ est strictement supérieure à la cardinalité de l'ensemble d'origine (théorème de Cantor).
$$ |S| < |\mathcal{P}(S)| $$
Par conséquent, pour l'ensemble des entiers naturels $\mathbb{N}$, on a :
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
L'HC affirme qu'il n'existe aucune autre cardinalité entre les deux.

## 3. Le premier problème de Hilbert

Lors du Congrès international des mathématiciens tenu à Paris en 1900, [David Hilbert](https://kenji.blog/fr/p/hilbert/) a présenté 23 problèmes mathématiques. Le **premier problème** portait sur l’hypothèse du continu et le théorème du bon ordre (dans la formulation de l’époque, le problème de bien ordonner les nombres réels). Il est donc inexact de résumer tout le premier problème à la « preuve de l’hypothèse du continu ».

## 4. Axiomatisation de la théorie des ensembles : ZFC

Les axiomes de **ZFC** constituent l’une des principales formalisation de la théorie des ensembles, développée à partir des travaux d’Ernst Zermelo, d’Adolf Fraenkel et d’autres. ZFC désigne la théorie des ensembles de Zermelo-Fraenkel avec l’axiome du choix. Elle est largement utilisée en mathématiques, parmi d’autres approches des fondements.

Une liste courante distingue les schémas de Séparation et de Remplacement ; le nombre total dépend du regroupement des axiomes :
1. Axiome d’extensionnalité
2. Axiome de l’ensemble vide
3. Axiome de la paire
4. Axiome de la réunion
5. Axiome de l’ensemble des parties
6. Schéma de Séparation (sélectionner des sous-ensembles définissables)
7. Schéma de Remplacement (former l’image d’un ensemble par une fonction définissable)
8. Axiome de l’infini
9. Axiome de fondation ou de régularité
10. Axiome du choix

## 5. [Kurt Gödel](https://kenji.blog/fr/p/godel/) et l’univers constructible

En 1940, [Kurt Gödel](https://kenji.blog/fr/p/godel/) a montré que **si ZFC est cohérente, alors ZFC augmenté de HC l’est aussi**. C’est un résultat de cohérence relative ; il ne démontre pas la cohérence de ZFC elle-même.

Gödel a étudié l’univers constructible $L$. Les axiomes de ZFC et HC y sont satisfaits. Le résultat signifie donc que, si ZFC est cohérente, ajouter HC ne produit pas de contradiction. À lui seul, il ne montre pas que ZFC ne peut pas réfuter HC.

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. Paul Cohen et le forcing

En 1963, Paul Cohen a utilisé le **forcing** pour montrer que **si ZFC est cohérente, alors ZFC augmenté de la négation de HC l’est aussi**.

Une extension par forcing se construit à partir d’un filtre $G$ générique sur un modèle de base $M$, pour obtenir $M[G]$. Sous des hypothèses appropriées, on obtient un modèle de ZFC où HC est fausse. Donner au continu la cardinalité $\aleph_2$ est un exemple de construction de ce type.

```mermaid
graph TD
    M["Ground Model (ZFC)"]
    G["Generic Filter"]
    MG["Generic Extension M[G]"]
    M -->|"forcing"| MG
    G -->|"generic over M"| MG
    MG -->|"satisfies"| NOT_CH["Not CH"]
```

## 7. Conclusion : l’indépendance

Ensemble, les résultats de Gödel et de Cohen montrent, sous l’hypothèse que ZFC est cohérente, que ZFC ne démontre ni HC ni sa négation. En ce sens, HC est **indépendante** de ZFC.

Cela signifie que ZFC seule ne détermine pas la cardinalité du continu. Le sujet est lié aux questions de fondements soulevées par les théorèmes d’incomplétude de Gödel, mais l’indépendance de HC n’est pas simplement un cas de ces théorèmes.

### Perspectives de la théorie des ensembles actuelle

Les chercheurs étudient si des axiomes supplémentaires, comme ceux des grands cardinaux ou les axiomes de forcing, peuvent orienter la question de HC. Dans des cadres tels que la logique Ω de W. Hugh Woodin, certains arguments en faveur de HC fausse reposent sur des axiomes forts. D’autres estiment qu’il serait préférable que HC soit vraie ; il n’existe pas de conclusion définitive commune.

## 8. Exploration approfondie du contexte mathématique

Pour mieux comprendre l'hypothèse du continu, examinons de plus près les concepts de nombres ordinaux (Ordinal numbers) et de nombres cardinaux (Cardinal numbers).

### Nombres ordinaux et ensembles bien ordonnés
Les nombres ordinaux sont un concept abstrait de la façon dont les ensembles sont « ordonnés ». L'ensemble des entiers naturels $\mathbb{N}$ est bien ordonné par la relation d'ordre habituelle. Le type d'ordre de cette séquence entière est appelé $\omega$ (oméga). Après $\omega$, la séquence continue indéfiniment avec $\omega+1, \omega+2, \dots$, et plus loin encore avec $\omega+\omega, \omega \times \omega, \omega^{\omega}$. Tous ceux-ci sont dénombrables (ont la même cardinalité que les entiers naturels).

Si l'on considère l'ensemble de tous les nombres ordinaux dénombrables, il devient lui-même un ensemble bien ordonné, et son type d'ordre n'est plus dénombrable. C'est ce qu'on appelle le premier nombre ordinal indénombrable, noté $\omega_1$. La cardinalité de $\omega_1$ est $\aleph_1$.

### Nombres Aleph (Aleph Numbers)
Cantor a nommé les cardinalités infinies de la plus petite à la plus grande $\aleph_0, \aleph_1, \aleph_2, \dots$.
- $\aleph_0$ : Cardinalité des entiers naturels $\mathbb{N}$
- $\aleph_1$ : Cardinalité de $\omega_1$ (cardinalité de l'ensemble de tous les ordinaux dénombrables)
- $\dots$

L'HC est l'affirmation que $2^{\aleph_0} = \aleph_1$. Si l'HC est fausse, elle pourrait correspondre à une cardinalité plus grande telle que $2^{\aleph_0} = \aleph_2$ ou $2^{\aleph_0} = \aleph_{\omega+1}$ (cependant, selon le théorème de König, il y a des restrictions comme $2^{\aleph_0} \neq \aleph_{\omega}$).

### Mécanisme du forcing de Cohen
Le forcing est une technique très difficile, mais son idée centrale est la suivante.
Pour un modèle de base $M$, on considère un ensemble $P$ de conditions (Poset) qui approximent un nouveau sous-ensemble « petit à petit ». On trouve un filtre $G$ (appelé filtre générique, une chose spéciale qui n'appartient pas à $M$) regroupant des conditions non contradictoires dans $P$, puis on ajoute $G$ à $M$ pour créer un nouveau modèle $M[G]$.

Cohen a construit un forcing qui ajoute une grande quantité nouvelle (par exemple $\aleph_2$) de fonctions des entiers naturels vers $\{0, 1\}$ (qui correspondent aux nombres réels). En conséquence, le nombre de réels dans $M[G]$ devient au moins $\aleph_2$, rendant l'HC fausse.

## 9. Implications philosophiques

L’indépendance de HC concerne aussi la philosophie des mathématiques, dont les positions sont diverses.
- **Un point de vue platonicien** considère que les objets mathématiques existent indépendamment des notations humaines et que HC possède une valeur de vérité objective. Les platoniciens peuvent néanmoins diverger sur les axiomes à accepter.
- **Un accent formaliste** porte sur l’étude des systèmes formels et de leurs preuves. La cohérence relative de ZFC+HC et de ZFC+¬HC permet de comparer des systèmes ayant des axiomes différents. Réduire le formalisme à l’idée que « les mathématiques ne sont qu’un jeu » est excessif.

## 10. Résumé

Gödel et Cohen ont montré, en supposant ZFC cohérente, que l’ajout de HC ou de sa négation à ZFC est cohérent. C’est l’indépendance de HC par rapport à ZFC. Les travaux ultérieurs, notamment le forcing, ont ouvert d’autres voies pour étudier les modèles de la théorie des ensembles et les axiomes supplémentaires.

L’hypothèse du continu reste un exemple important dans l’étude des cardinaux infinis et des fondements des mathématiques.

## Supplément : Nouvelles réflexions sur l'infini

L'exploration de l'infini en mathématiques se poursuit activement depuis Cantor jusqu'à nos jours. Depuis la preuve de l'indépendance de l'hypothèse du continu, nous avons appris que l'on peut dessiner divers « univers » selon le choix du système d'axiomes. Le débat sur la question de savoir si les objets mathématiques existent réellement dans le monde physique ou s'ils sont de pures créations de l'esprit humain est entré dans une nouvelle phase, se croisant avec le traitement de l'infini dans la théorie de l'information et la mécanique quantique.


### Références

- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.
- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.
- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.

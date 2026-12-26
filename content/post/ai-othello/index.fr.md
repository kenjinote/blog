---
title: "Jeux de plateau et IA : Othello, ses règles et la solution faible de 2023"
description: "Présentation des règles et des stratégies d’Othello, ainsi que de la preuve de 2023 selon laquelle le jeu parfait depuis la position initiale aboutit à une nulle."
slug: "ai-othello"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Othello", "Reversi", "Artificial Intelligence"]
---

# Jeux de plateau et IA : Othello, ses règles et la solution faible de 2023

Othello, également appelé Reversi, est un jeu de plateau pour deux joueurs qui utilisent des pions noirs et blancs sur un plateau de 8 × 8 cases. Lorsqu’un coup encadre des pions adverses, ceux-ci sont retournés. Les règles sont simples, mais le choix des coups légaux et le calcul de la finale demandent une réflexion stratégique.

Cet article présente les règles, des estimations de la taille du jeu, l’IA d’Othello fondée sur la recherche et quelques notions stratégiques. Il se termine par la solution faible publiée dans un article de 2023 par Hiroki Takizawa : depuis la position initiale, la valeur théorique du jeu avec un jeu parfait des deux côtés est la nulle.

## 1. Règles d’Othello et complexité de l’arbre de jeu

Les Noirs commencent, puis les Blancs jouent à tour de rôle. Un coup doit poser un pion de manière à placer un ou plusieurs pions adverses sur une ligne droite entre le nouveau pion et un autre pion de sa couleur, sans case vide entre eux. Les pions adverses ainsi encadrés sont retournés. Un coup qui ne retourne aucun pion est illégal. Si un joueur n’a aucun coup légal, il passe son tour. La partie se termine lorsque le plateau est plein ou lorsqu’aucun des deux joueurs n’a de coup légal. Le joueur qui possède le plus de pions à la fin gagne.

```mermaid
flowchart LR
    Start["Tour des Noirs"] --> Move["Poser un pion"]
    Move --> Flip["Retourner les pions encadrés"]
    Flip --> Check{Coup légal disponible ?}
    Check -- Oui --> Next["Tour de l’adversaire"]
    Check -- Non --> Pass["Passer"]
    Pass --> Next
```

Les estimations du nombre de configurations du plateau et de déroulements possibles décrivent l’ordre de grandeur d’un jeu. Elles ne constituent pas nécessairement un décompte exact des positions accessibles ou des parties réellement jouées.

Dans sa thèse de doctorat de 1994, L. V. Allis estimait la complexité de l’espace d’états d’Othello à environ $10^{28}$ et celle de l’arbre de jeu à environ $10^{58}$.

$$
\text{Complexité de l’arbre de jeu} \approx 10^{58}
$$

Énumérer toutes les branches possibles à cette échelle n’est pas praticable. Les programmes réels utilisent l’élagage de la recherche et l’évaluation des positions. Ces estimations de complexité ne mesurent pas à elles seules les performances d’une méthode de recherche particulière.

## 2. L’IA d’Othello et son évolution technique

Les recherches sur les programmes d’Othello remontent aux années 1970. Les premiers programmes reposaient principalement sur l’**algorithme minimax** et l’**élagage alpha-bêta**, qui appartiennent à la famille des [algorithmes de recherche](/p/search-algorithms-linear-binary-hash-table-principles/).

### Minimax et élagage alpha-bêta

Minimax explore plusieurs coups à l’avance en supposant que chaque joueur choisit ce qui maximise son propre résultat. L’élagage alpha-bêta ignore les branches qui ne peuvent pas modifier la décision finale et réduit ainsi la quantité de recherche nécessaire.

### Évolution des fonctions d’évaluation

Une **fonction d’évaluation** attribue une valeur numérique à une position afin d’estimer quel camp est avantagé. Les premiers programmes s’appuyaient sur des heuristiques telles que le nombre de pions et la valeur de certaines cases, notamment les coins.

Dans les années 1990, des méthodes d’apprentissage automatique ont servi à ajuster automatiquement les paramètres d’évaluation. En 1997, Logistello, un programme développé par Michael Buro, a battu le champion du monde en titre Takeshi Murakami par 6 à 0 lors d’un match en six parties. Ce résultat a montré que les meilleurs programmes d’Othello avaient dépassé les joueurs humains en match.

## 3. Motifs stratégiques à Othello

La stratégie d’Othello ne se réduit pas au nombre de pions. La valeur des coins, les possibilités de coups légaux et la disposition des cases vides varient selon la position et le stade de la partie.

### 1. Coins et pions stables

Un pion placé dans un coin ne peut plus être retourné. On l’appelle un **pion stable**. Prendre un coin est souvent avantageux, mais il faut également évaluer la séquence nécessaire pour l’obtenir et le reste de la position.

### 2. Mobilité

La **mobilité** désigne le nombre de coups légaux disponibles dans une position. Au milieu de partie, il est souvent utile de préserver ses propres options et de réduire celles de l’adversaire. Le nombre de coups ne détermine toutefois pas à lui seul quel camp est mieux placé ; le calcul de la finale et la stabilité des pions comptent aussi.

### 3. Cases dangereuses : cases X et C

La case en diagonale immédiate d’un coin est une **case X** ; une case adjacente au coin sur le bord est une **case C**. Jouer sur ces cases peut permettre à l’adversaire de prendre le coin ; il faut donc évaluer soigneusement le coup. Le risque dépend de la position environnante : ces coups ne sont pas toujours interdits.

### 4. Parité

En finale, la **parité** consiste à prendre en compte le nombre pair ou impair de cases vides dans des régions distinctes, ainsi que l’ordre des coups. Jouer le dernier coup d’une région peut être utile, mais la parité seule ne garantit ni le dernier coup ni la victoire. Il faut aussi calculer les coups légaux, les liens entre les régions et les retournements de pions.

## 4. Le résultat de 2023 : une solution faible d’Othello

Pendant des années, les chercheurs se sont demandé si un jeu parfait depuis la position initiale donnerait la victoire aux Noirs, aux Blancs ou aboutirait à une partie nulle.

En 2023, l’article de Hiroki Takizawa a annoncé une **solution faible** d’Othello sur un plateau de 8 × 8. Il établit que la valeur théorique de la position initiale est la nulle avec un jeu parfait. L’article présente une partie optimale et une stratégie qui garantit au moins la nulle si l’adversaire s’en écarte. Il décrit le résultat comme une nulle ; il ne prétend pas que le décompte final soit précisément de 32 à 32.

### Méthode de preuve informatique

La preuve n’a pas consisté à énumérer les $10^{58}$ parties possibles. L’auteur a amélioré la configuration de la recherche alpha-bêta, utilisé le programme Edax pour résoudre des positions ayant 36 cases vides, puis combiné ces résultats pour prouver la valeur de la position initiale. Les calculs ont été exécutés sur un cluster informatique. Selon l’article, la configuration de recherche a permis de réduire le nombre de positions nécessaires par rapport aux estimations antérieures.

### Catégories de jeux résolus

La résolution des jeux est souvent décrite au moyen des catégories suivantes :
- **Solution ultra-faible** : la valeur théorique de la position initiale est connue, mais aucune stratégie permettant de l’atteindre n’a été présentée.
- **Solution faible** : des stratégies sont présentées pour que les deux joueurs atteignent la valeur théorique depuis la position initiale.
- **Solution forte** : la valeur et les meilleurs coups sont connus pour toutes les positions accessibles.

L’article rapporte une solution faible, et non une solution forte de toutes les positions accessibles. L’auteur ne prétend pas que le programme transforme toujours une erreur adverse en victoire. L’article situe ce résultat parmi les grands défis de résolution de jeux après la solution faible des dames en 2007.

## 5. IA et avenir des jeux de plateau

Savoir qu’un jeu parfait depuis la position initiale aboutit à la nulle ne retire pas son attrait à Othello. Les humains et les programmes continuent de commettre des erreurs ; les parties et les compétitions réelles gardent donc tout leur intérêt.

Ce résultat montre comment combiner des algorithmes de recherche et des ressources de calcul pour prouver la valeur d’une position initiale et construire une stratégie. Les [algorithmes de recherche](/p/search-algorithms-linear-binary-hash-table-principles/) servent aussi en dehors des jeux, mais les méthodes de résolution d’Othello ne se transposent pas automatiquement à la découverte de médicaments, à la logistique ou à l’informatique quantique. Chaque problème exige son propre modèle et sa propre validation.

La mobilité et la parité aident à raisonner sur les positions, mais elles n’expliquent pas à elles seules une ligne de jeu parfaite. La solution faible a nécessité une recherche et une preuve explicites.

## 6. Références

- [Hiroki Takizawa, “Othello is Solved” (2023)](https://arxiv.org/abs/2310.19387)
- [L. V. Allis, “Searching for Solutions in Games and Artificial Intelligence” (1994)](https://doi.org/10.26481/dis.19940923la)
- [Michael Buro, “The Othello Match of the Year: Takeshi Murakami vs. Logistello” (1997)](https://doi.org/10.3233/ICG-1997-20311)

---
title: "Jeux de plateau et IA : les échecs, de Deep Blue à aujourd’hui"
description: "Présentation des règles et de la complexité des échecs, ainsi que des approches de Deep Blue, AlphaZero et Stockfish, avec le contexte des chiffres et comparaisons publiés."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
---

# Jeux de plateau et IA : les échecs, de Deep Blue à aujourd’hui

Les jeux de plateau sont utilisés depuis longtemps en recherche sur l’intelligence artificielle (IA) pour étudier la recherche de solutions et la prise de décision. Les échecs sont un jeu déterministe à somme nulle, à information parfaite et à deux joueurs, qui occupent une place importante dans l’histoire de l’IA. Cet article présente les règles de base et les phases stratégiques, puis compare les conceptions de Deep Blue, AlphaZero et Stockfish à partir de sources primaires.

## 1. Règles et structure des échecs

Les échecs se jouent sur un échiquier de 8 × 8 cases. Chaque joueur commence avec 16 pièces et les Blancs jouent en premier. Le but est de mater le roi adverse : le mettre en échec sans qu’aucun coup légal ne puisse supprimer la menace.

### Pièces et déplacements
Il existe six types de pièces, chacun régi par ses propres règles :
- **Roi** : avance d’une case dans n’importe quelle direction, mais ne peut aller sur une case attaquée par une pièce adverse.
- **Dame** : se déplace d’autant de cases que souhaité horizontalement, verticalement ou en diagonale, si le chemin est libre.
- **Tour** : se déplace d’autant de cases que souhaité horizontalement ou verticalement, si le chemin est libre.
- **Fou** : se déplace d’autant de cases que souhaité en diagonale, si le chemin est libre.
- **Cavalier** : avance de deux cases horizontalement ou verticalement, puis d’une case à angle droit. Il peut sauter par-dessus les autres pièces.
- **Pion** : avance d’une case, ou de deux depuis sa case de départ si les règles le permettent, et capture une case en diagonale vers l’avant. Ses règles spéciales comprennent la prise en passant et la promotion, au dernier rang, en dame, tour, fou ou cavalier.

### Les trois phases d’une partie

```mermaid
flowchart TD
    Opening["Ouverture (phase 1)\nDévelopper les pièces, lutter pour le centre, protéger le roi"] --> Middlegame["Milieu de partie (phase 2)\nTactique, plans positionnels et ruptures de pions"]
    Middlegame --> Endgame["Finale (phase 3)\nPromotions, activité du roi et calcul précis"]
```

1. **Ouverture** : les joueurs développent leurs pièces, se disputent des cases centrales comme d4, e4, d5 et e5, et roquent souvent pour améliorer la sécurité du roi. Des siècles de pratique ont produit une vaste théorie des ouvertures.
2. **Milieu de partie** : les armées développées s’affrontent. Les plans positionnels portant sur la structure de pions, les avant-postes et les cases faibles se combinent aux tactiques, telles que les combinaisons et les sacrifices.
3. **Finale** : de nombreuses pièces ont été échangées. Les pions et l’activité des rois prennent une importance particulière ; une promotion peut décider de la partie.

### Complexité de l’arbre de jeu : l’estimation de Shannon

Dans un article publié en 1950, Claude Shannon a utilisé une estimation du nombre moyen de coups possibles pour évaluer à environ $10^{120}$ le nombre de variantes de l’arbre de jeu depuis la position initiale. Il s’agit d’une estimation, pas d’un décompte des parties réellement jouées. L’article donne aussi une estimation simplifiée d’environ $10^{43}$ dispositions possibles des pièces. Une position complète comprend également des informations comme le joueur au trait, les droits au roque et le droit à la prise en passant.

Ces estimations illustrent pourquoi une recherche exhaustive n’est pas praticable. Elles ne prouvent pas mathématiquement que les échecs ne peuvent pas être résolus.

## 2. Motifs stratégiques et jugement humain

Comment les joueurs font-ils face au grand nombre de coups possibles ? L’expérience et la reconnaissance des motifs les aident à repérer les plans et les coups candidats pertinents sans examiner toutes les continuations légales.

La stratégie échiquéenne associe deux dimensions :
- **Tactique** : suites courtes et forcées pouvant gagner du matériel ou mener au mat. Parmi les motifs fréquents figurent le clouage, la fourchette, l’attaque à la découverte et la déviation.
- **Jeu positionnel** : plans à long terme autour de la structure de pions, des avant-postes, des colonnes ouvertes, de la paire de fous et de la sécurité du roi.

Pendant une grande partie de l’histoire de l’IA échiquéenne, les chercheurs ont cherché à associer la recherche à l’évaluation des caractéristiques positionnelles.

## 3. Deep Blue : recherche et matériel spécialisé

Les premiers programmes d’échecs utilisaient l’**algorithme minimax** et l’**élagage alpha-bêta**, une optimisation qui ignore les branches sans effet possible sur le résultat, avec une **fonction d’évaluation** qui attribue un score aux positions. Ces méthodes appartiennent à la famille des [algorithmes de recherche](/p/search-algorithms-linear-binary-hash-table-principles/).

### La conception de Deep Blue

En 1997, Deep Blue, conçu par IBM, a battu le champion du monde en titre Garry Kasparov par 3,5 à 2,5 lors d’un match en six parties. C’était le premier ordinateur à vaincre un champion du monde en titre dans un match joué selon les conditions habituelles d’un tournoi.

Deep Blue associait un ordinateur parallèle à des puces spécialisées pour les échecs et examinait en moyenne environ 200 millions de positions par seconde. Il utilisait aussi une fonction d’évaluation conçue par des humains, une base d’ouvertures et des bases de finales. Le système associait une recherche à grande échelle à une évaluation et à des données spécialisées.

### Ce que le résultat montrait, et ce qu’il ne montrait pas

Le match a démontré la puissance d’un système informatique dans un domaine de jeu précis. Deep Blue n’apprenait pas sa politique de jeu par autojeu : il combinait recherche, évaluation conçue par des humains et matériel spécialisé. Une victoire aux échecs ne doit pas être assimilée à l’acquisition d’une intelligence générale.

## 4. L’approche différente d’AlphaZero

Après Deep Blue, les recherches se sont poursuivies sur l’association des réseaux neuronaux et de l’apprentissage par renforcement à la recherche. AlphaZero en est un exemple.

L’article de 2017 sur AlphaZero rapporte, pour une évaluation de 100 parties contre Stockfish, 28 victoires, 72 nulles et aucune défaite pour AlphaZero. Chaque programme disposait d’une minute par coup. AlphaZero fonctionnait sur une machine équipée de quatre TPU ; Stockfish utilisait 64 threads et une table de hachage de 1 Go. Cette comparaison concerne les conditions précises de l’expérience et ne peut pas être généralisée telle quelle à d’autres matériels ou cadences.

### Le fonctionnement d’AlphaZero

AlphaZero a reçu les règles du jeu, sans connaissances échiquéennes spécifiques fournies par des humains, puis a appris une politique de coups et une estimation de valeur grâce à l’apprentissage par renforcement et à l’autojeu.

1. **Apprentissage par autojeu** : le système a appris à partir de nombreuses parties contre lui-même et a mis à jour ses estimations de politique et de valeur à partir des résultats.
2. **Réseaux neuronaux et recherche** : le réseau estimait la valeur d’une position et une politique indiquant les coups prometteurs afin de guider la recherche. Dans les conditions de l’article, AlphaZero examinait environ 80 000 positions par seconde, contre environ 70 millions pour Stockfish. Ce sont des vitesses de recherche expérimentales ; elles ne signifient pas que le système raisonne comme une personne.
3. **Recherche arborescente Monte-Carlo (MCTS)** : elle combine les estimations de politique et de valeur et privilégie les branches prometteuses. Les résultats dépendent notamment du réseau, du matériel et du temps de recherche.

Les parties d’AlphaZero comportaient des coups privilégiant l’activité des pièces et des facteurs positionnels, ce qui a attiré l’attention de chercheurs et de joueurs. Il faut comprendre chaque coup comme le produit de l’apprentissage et de la recherche, et non comme une preuve d’intuition humaine ou une règle stratégique universelle.

## 5. Moteurs modernes et Stockfish

Les résultats d’AlphaZero n’ont pas rendu obsolètes les moteurs fondés sur la recherche. Stockfish continue d’associer la recherche alpha-bêta à une évaluation par réseau neuronal.

Stockfish 12 a introduit l’évaluation NNUE en 2020 et l’a associée à la recherche alpha-bêta. En septembre 2026, Stockfish 19 a annoncé le réseau SFNNv16 ainsi que des mises à jour de ses méthodes d’entraînement. Stockfish reste parmi les moteurs les plus puissants, mais le classement dépend des conditions de compétition et du matériel. Il serait également inexact d’affirmer que NNUE surpasse toujours les approches de pur apprentissage profond.

## 6. Conclusion : les personnes et les moteurs d’échecs

L’IA échiquéenne s’est développée selon des approches distinctes : de la recherche associée à des fonctions d’évaluation conçues par des humains aux systèmes combinant autojeu, réseaux neuronaux et recherche.

Les moteurs servent à analyser les parties et à étudier les ouvertures. Leurs analyses peuvent aider la recherche, mais ne remplacent pas automatiquement les compétences ou la compréhension humaines. Les coups candidats doivent être interprétés en tenant compte du temps de calcul, des paramètres et de l’évaluation du moteur.

La recherche, l’apprentissage par renforcement et les réseaux neuronaux développés pour les jeux ont des applications dans d’autres domaines. Les résultats obtenus aux échecs ne se transposent toutefois pas directement à la découverte de médicaments ou aux prévisions météorologiques : chaque domaine exige ses propres données, objectifs et méthodes de validation.

## 7. Références

- [Lois des échecs de la FIDE](https://handbook.fide.com/chapter/E012023)
- [Claude Shannon, “Programming a Computer for Playing Chess” (1950)](https://people.math.harvard.edu/~knill/various/queengambit/shannon_chess.pdf)
- [IBM : Deep Blue](https://www.ibm.com/history/deep-blue)
- [Silver et al., “Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm”](https://arxiv.org/abs/1712.01815)
- [Stockfish 12 : introduction de NNUE](https://stockfishchess.org/blog/2020/stockfish-12/)
- [Publication de Stockfish 19](https://stockfishchess.org/blog/2026/stockfish-19/)

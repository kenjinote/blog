---
title: "Jeux de plateau et IA : règles du shogi, modèles stratégiques et évolution de l'intelligence artificielle"
date: "2026-09-24T19:44:38+09:00"
lastmod: 2026-12-22T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Shogi", "Board Games", "Artificial Intelligence"]
slug: "ai-shogi"
---

# Jeux de plateau et IA : Règles du Shogi, modèles stratégiques et l'évolution de l'intelligence artificielle

Le shogi est un jeu de plateau traditionnel japonais dont la profondeur et la complexité fascinent de nombreuses personnes depuis des siècles. Depuis longtemps, il constitue aussi une référence importante en informatique, notamment dans la recherche sur l'intelligence artificielle (IA). Après la résolution des échecs par l'IA, le shogi est devenu le prochain grand défi.

Cet article présente les règles de base et les modèles stratégiques du shogi, l'évolution de l'IA pour ce jeu et son influence actuelle sur la pratique des professionnels et des amateurs.

## 1. Règles fondamentales et complexité structurelle : Pourquoi le Shogi défie la force brute

Le shogi est un jeu à somme nulle, fini, déterministe et à information parfaite opposant deux joueurs sur une grille de 9x9 cases. Chaque camp dispose au départ de 20 pièces. L'objectif fondamental est analogue à celui des échecs : mater (*Tsumi*) le Roi adverse (*Osho* ou *Gyokuso*).

Une caractéristique qui distingue le shogi des jeux proches des échecs, comme les échecs et le xiangqi, est la règle des pièces capturées. Un joueur peut remettre sur le plateau une pièce capturée pour l'utiliser comme l'une de ses propres pièces. Cette règle augmente rapidement le nombre de choix possibles au fil de la partie.

Deux mesures permettent de décrire la complexité d'un jeu : la complexité de l'espace d'états et celle de l'arbre de jeu. Les estimations pour le shogi sont :

$$
\text{Complexité de l'espace d'états} \approx 10^{71}
$$
$$
\text{Complexité de l'arbre de jeu} \approx 10^{226}
$$

À titre de comparaison, on estime à environ $10^{47}$ le nombre d'états aux échecs et à $10^{123}$ la complexité de leur arbre de jeu. Comme les pièces capturées peuvent être remises en jeu, les options restent nombreuses au shogi, même en fin de partie.

```mermaid
flowchart TD
    A["Position initiale"] --> B["Ouverture"]
    B --> C["Milieu de partie"]
    C --> D["Finale"]
    D --> E["Échec et mat"]
    C -. "Partie nulle par répétition" .-> A
```

## 2. Déroulement de la partie et paradigmes stratégiques

Une partie de shogi se divise en trois phases : l'ouverture (*Joban*), le milieu de partie (*Chuban*) et la finale (*Shuban*). Chacune a ses propres modèles stratégiques :

### 1. Ouverture : formations et choix du style
À l'ouverture, les joueurs déplacent leurs pièces depuis leur position initiale, construisent une forteresse autour du roi et préparent une formation d'attaque. On distingue principalement le style Tour statique et le style Tour mobile :

- **Tour statique** : la tour reste sur le côté droit du plateau, près de sa position initiale. Le Yagura, l'échange des fous et l'attaque des deux ailes en sont quelques exemples.
- **Tour mobile** : la tour se déplace vers le côté gauche ou le centre du plateau. La tour sur la quatrième colonne, la tour sur la troisième colonne et la tour centrale en sont quelques exemples.

Des forteresses comme Mino et Anaguma sont également importantes. Il est essentiel de construire une défense adaptée au style d'ouverture de l'adversaire.

### 2. Milieu de partie : échanges de pièces et vision globale
Au milieu de partie, les pièces s'affrontent à partir des formations construites par les deux joueurs. Il faut une vision globale et la capacité à calculer des variantes :

- **Tesuji** : un coup tactique efficace dans une position donnée. Parmi les exemples figurent l'attaque par un pion et la tactique de la tour en croix ; il existe de nombreux modèles.
- **Matériel et activité des pièces** : la position dépend non seulement du nombre de pièces de valeur possédées, mais aussi de l'efficacité des pièces sur le plateau et de celles qui restent inactives.

Les joueurs doivent décider quand déclencher le combat et comment répondre à l'attaque adverse.

### 3. Finale : calcul de vitesse et échec et mat
La finale est une course pour mater le roi adverse tout en protégeant le sien. La vitesse relative est essentielle.

- **Calcul de vitesse** : les joueurs comparent le nombre de coups nécessaires pour mater le roi adverse à celui qu'il leur faut pour mater l'adversaire ou mettre leur propre roi à l'abri. Ils cherchent une suite qui leur permet de gagner, même avec un coup d'avance.
- **Tsumi et hisshi** : le *tsumi* est une position de mat. Le *hisshi* est une position où aucune défense ne peut empêcher un mat ultérieur. Il faut calculer les variantes avec précision pour les reconnaître.

## 3. L'évolution de l'IA pour le shogi : de la recherche exhaustive à l'apprentissage profond

L'histoire de l'IA pour le shogi reflète les progrès de l'informatique. Après la victoire de Deep Blue, le programme d'échecs d'IBM, contre le champion du monde en 1997, de nombreux chercheurs se sont consacrés au développement de programmes de shogi.

### Les débuts et le réglage manuel de la fonction d'évaluation
Les premiers programmes de shogi associaient une fonction d'évaluation, qui attribue une valeur numérique à une position, à un [algorithme de recherche](/p/search-algorithms-linear-binary-hash-table-principles/) qui examine les positions suivantes. Parmi les méthodes de recherche figuraient minimax et l'élagage alpha-bêta, qui le rend plus efficace.

Les développeurs et les joueurs qui les aidaient réglaient manuellement les paramètres de la fonction d'évaluation. Cette méthode avait ses limites pour évaluer avec précision les positions complexes du shogi.

### Bonanza : l'introduction de l'apprentissage automatique
Le programme Bonanza, apparu en 2005, a marqué un tournant. Il a utilisé des parties de professionnels et l'apprentissage automatique pour optimiser automatiquement les poids de sa fonction d'évaluation. Cette méthode est connue sous le nom de méthode Bonanza.

La capacité du programme à évaluer les positions s'en est trouvée améliorée. Cette approche est devenue une référence pour le développement ultérieur des programmes de shogi.

### Denou-sen et les victoires de l'IA
Dans les années 2010, les programmes se sont rapprochés du niveau des meilleurs professionnels. Lors des matchs officiels entre professionnels et programmes, l'IA a commencé à battre des joueurs professionnels. En 2017, Amahiko Sato, alors Meijin, a perdu contre Ponanza.

### AlphaZero et l'arrivée de l'apprentissage profond
AlphaZero, développé par Google DeepMind, a appris les règles puis s'est amélioré en jouant contre lui-même grâce à l'apprentissage par renforcement. En quelques heures, il a battu elmo, l'un des programmes de shogi les plus puissants de l'époque ([article de recherche](https://doi.org/10.1126/science.aar6404)).

Aujourd'hui, des programmes comme Suisho et dlshogi, qui utilisent l'évaluation par apprentissage profond, sont développés notamment en open source. Ils peuvent jouer à un niveau élevé sur des ordinateurs personnels ordinaires.

## 4. Les changements apportés par l'IA au monde du shogi

Maintenant que l'IA dépasse les humains, le rôle des professionnels a évolué : il s'agit moins de la battre que d'apprendre avec elle et de progresser. Sa présence a transformé le shogi actuel de plusieurs façons.

### 1. Révision des théories d'ouverture
Les évaluations de l'IA ont montré que certains coups considérés comme défavorables ou hors théorie peuvent être efficaces. Par exemple, les programmes ont tendance à préférer un roi moins protégé et une position équilibrée permettant de contre-attaquer plutôt qu'une défense très compacte. Des stratégies anciennes sont réévaluées et de nouvelles ont été imaginées à partir des analyses de l'IA.

### 2. Un outil d'étude essentiel
Des jeunes du Shoreikai, l'institution qui forme les futurs professionnels, jusqu'aux meilleurs joueurs titrés, l'IA est couramment utilisée pour étudier. Après une partie, les joueurs analysent leurs erreurs et les bons coups qu'ils n'ont pas vus, puis préparent les parties suivantes. Le degré de correspondance avec les coups recommandés par l'IA peut aussi servir d'indicateur de niveau.

### 3. Un nouvel intérêt pour le jeu humain
L'IA a aussi ravivé l'intérêt pour les parties humaines : la pression du temps, la tension psychologique et les décisions intuitives font partie de leur attrait. Même lorsqu'un coup est considéré comme le meilleur par l'IA, il reste intéressant d'observer la réflexion et la décision de chaque joueur.

## 5. Conclusion : l'IA et l'avenir des jeux de plateau

La relation entre le shogi et l'IA témoigne d'une longue histoire de défis techniques et constitue aussi un exemple de coexistence entre les personnes et les machines. L'IA est un outil puissant pour étudier le jeu, et son arrivée n'en a pas diminué l'attrait. Au contraire, en tant que nouvelle enseignante et partenaire d'étude, elle a accéléré l'évolution du shogi.

Les progrès de l'IA pour le shogi pourraient contribuer à résoudre des problèmes complexes de la société, notamment en médecine, dans la finance et pour la conduite autonome. L'intelligence développée dans l'univers limité du plateau pourrait un jour améliorer la société dans son ensemble.

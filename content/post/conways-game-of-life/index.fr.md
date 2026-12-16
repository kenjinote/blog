---
title: "Le jeu de la vie de Conway : Un automate cellulaire où la complexité de la vie émerge de règles simples"
description: "Le \"Jeu de la vie de Conway\" est un automate cellulaire incroyable qui produit des comportements complexes semblables à ceux de la vie à partir de seulement quatre règles simples. Cet article explore en profondeur son contexte mathématique, ses règles détaillées, ses modèles célèbres et des exemples d'implémentation."
slug: "conways-game-of-life"
date: 2026-09-15T10:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "computer-science"]
tags:
  - "Jeu de la vie de Conway"
  - "Automate cellulaire"
  - "Simulation"
  - "Émergence"
  - "Python"
---

## 1. Qu'est-ce que le jeu de la vie de Conway ?

Le jeu de la vie de Conway est un automate cellulaire conçu par le mathématicien britannique John Horton Conway. Martin Gardner l’a présenté à un large public dans le numéro d’octobre 1970 de *Scientific American*. Après la définition de l’état initial, les générations évoluent selon les règles sans intervention des joueurs.

Le plus grand attrait de ce système réside dans le fait que **des comportements complexes et imprévisibles semblables à la vie (émergence) sont générés à partir de règles déterministes extrêmement simples**.

## 2. Règles du jeu de la vie

Le jeu de la vie se déroule sur une grille bidimensionnelle non bornée. Chaque position de la grille est une cellule, qui peut être vivante ou morte.
L’état de chaque cellule à la génération suivante dépend de celui de ses huit voisines (voisinage de Moore).

Il n'y a que quatre règles :

1. **Naissance** (Reproduction) :
   Toute cellule morte avec exactement trois cellules voisines vivantes devient une cellule vivante à la génération suivante.
2. **Survie** (Survival) :
   Toute cellule vivante avec deux ou trois voisines vivantes survit à la génération suivante.
3. **Sous-population** (Underpopulation) :
   Toute cellule vivante avec moins de deux voisines vivantes meurt à la génération suivante, comme si elle était causée par la sous-population.
4. **Surpopulation** (Overpopulation) :
   Toute cellule vivante avec plus de trois voisines vivantes meurt à la génération suivante, en raison de la surpopulation.

En exprimant cela mathématiquement, soit l'état d'une cellule $(x, y)$ au temps $t$, $S_{t}(x, y) \in \{0, 1\}$, et le nombre de voisines vivantes $N$.

Toutes les cellules sont mises à jour simultanément à partir du seul état de la génération précédente.

$$
N = \sum_{i=-1}^{1} \sum_{j=-1}^{1} S_{t}(x+i, y+j) - S_{t}(x, y)
$$

La fonction de transition d'état $f$ est définie comme suit :

$$
S_{t+1}(x, y) = 
\begin{cases} 
1 & \text{if } S_{t}(x, y) = 0 \text{ and } N = 3 \\
1 & \text{if } S_{t}(x, y) = 1 \text{ and } (N = 2 \text{ or } N = 3) \\
0 & \text{otherwise}
\end{cases}
$$

L'organigramme de ces règles est le suivant :

```mermaid
flowchart TD
    A["Cellule vivante"] -->|"2 à 3 voisines vivantes"| B["Survie (Vivante)"]
    A -->|"1 ou moins, ou 4 ou plus voisines vivantes"| C["Meurt de sous-population ou surpopulation (Morte)"]
    D["Cellule morte"] -->|"Exactement 3 voisines vivantes"| E["Naissance (Vivante)"]
    D -->|"Sinon"| F["Reste morte (Morte)"]
```

## 3. Modèles célèbres

Malgré les règles simples, une variété de modèles existent dans le jeu de la vie. Ils sont principalement classés dans les catégories suivantes.

### 3.1 Vies stables (Still Lifes)
Modèles dont l'état ne change pas du tout à mesure que les générations progressent.
- **Bloc** (Block) : 2x2 cellules vivantes.
- **Ruche** (Beehive) : Un hexagone composé de 6 cellules.

### 3.2 Oscillateurs (Oscillators)
Modèles qui reviennent à leur état d'origine dans une période fixe.
- **Clignotant** (Blinker) : 3 cellules vivantes disposées en ligne droite, basculant verticalement et horizontalement avec une période de 2.
- **Pulsar** : Un grand modèle qui change avec une période de 3.

### 3.3 Vaisseaux spatiaux (Spaceships)
Modèles qui se déplacent dans l'espace tout en conservant leur forme.
- **Planeur** (Glider) : Composé de 5 cellules, se déplaçant en diagonale, c'est le vaisseau spatial le plus célèbre. Il est également connu comme un symbole de la culture hacker.

## 4. Importance en informatique : Complétude de Turing

Le modèle standard du jeu de la vie sur une grille non bornée est complet au sens de Turing : des motifs adaptés peuvent simuler un calcul universel. Un plateau fini de taille fixe ne comporte qu’un nombre fini d’états et n’est pas universel à lui seul.

Il a été prouvé mathématiquement que des opérations logiques peuvent être effectuées en utilisant des planeurs comme signaux et en plaçant des vies stables comme circuits logiques (portes ET, portes OU, portes NON, etc.).

## 5. Exemple d'implémentation en Python

Le jeu de la vie est également très populaire comme exercice de programmation. Voici un exemple d'implémentation simple utilisant Python et NumPy.

La théorie ci-dessus suppose une grille non bornée. L’exemple suivant utilise un plateau fini de 50 × 50 avec des conditions toroïdales : les bords supérieur et inférieur sont reliés, tout comme les bords gauche et droit. Les cellules de part et d’autre d’un bord sont voisines ; la simulation diffère donc du modèle non borné.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

def update(frameNum, img, grid, N):
    """Fonction pour calculer et mettre à jour la grille pour la génération suivante"""
    newGrid = grid.copy()
    for i in range(N):
        for j in range(N):
            # Calculer la somme des cellules voisines avec des conditions aux limites toroïdales
            total = int((grid[i, (j-1)%N] + grid[i, (j+1)%N] +
                         grid[(i-1)%N, j] + grid[(i+1)%N, j] +
                         grid[(i-1)%N, (j-1)%N] + grid[(i-1)%N, (j+1)%N] +
                         grid[(i+1)%N, (j-1)%N] + grid[(i+1)%N, (j+1)%N]))
            
            # Appliquer les règles de Conway
            if grid[i, j] == 1:
                if (total < 2) or (total > 3):
                    newGrid[i, j] = 0
            else:
                if total == 3:
                    newGrid[i, j] = 1
                    
    # Mettre à jour les données
    img.set_data(newGrid)
    grid[:] = newGrid[:]
    return img,

# Taille de la grille
N = 50
# Générer un état initial aléatoire (20% de probabilité d'être vivant)
grid = np.random.choice([0, 1], N*N, p=[0.8, 0.2]).reshape(N, N)

fig, ax = plt.subplots()
img = ax.imshow(grid, interpolation='nearest', cmap='gray_r')
ani = animation.FuncAnimation(fig, update, fargs=(img, grid, N),
                              frames=10, interval=200, save_count=50)
plt.show()
```

## Références

- [La présentation de Martin Gardner dans Scientific American (1970)](https://www.ibiblio.org/lifepatterns/october1970.html)
- [Circuits logiques formellement vérifiés dans le jeu de la vie](https://arxiv.org/abs/2504.00263)
- [Référence NumPy pour `random.choice`](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html)
- [Référence Matplotlib pour `FuncAnimation`](https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html)

## 6. Conclusion

Le jeu de la vie de Conway est l'un des exemples les plus beaux et les plus intuitifs d'**émergence**, où la complexité est générée à partir de règles simples. Situé aux frontières des mathématiques, de l'informatique, de la physique et de la biologie, ce modèle continue de fournir une métaphore puissante pour notre compréhension des concepts de « vie » et de « calcul ».

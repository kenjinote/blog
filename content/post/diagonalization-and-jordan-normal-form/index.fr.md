---
title: "Diagonalisation et forme de Jordan : la méthode ultime pour simplifier les matrices complexes"
description: "Une explication détaillée de la diagonalisation en algèbre linéaire et de la forme de Jordan pour les matrices non diagonalisables, couvrant le sens intuitif, les définitions mathématiques et les applications."
slug: "diagonalization-and-jordan-normal-form"
date: "2026-09-20T14:50:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "matrix", "eigenvalue", "jordan-normal-form"]
---

## Introduction

Lors de l'apprentissage de l'algèbre linéaire, l'un des obstacles majeurs est la **diagonalisation** et la **réduite de Jordan**. Les matrices sont de puissants outils pour décrire les déformations spatiales (transformations linéaires), mais leurs propriétés sont souvent difficiles à lire. Cet article explique en détail la diagonalisation pour simplifier à l'extrême les matrices, ainsi que la forme de Jordan qui sauve celles qui ne peuvent pas être diagonalisées, de la compréhension intuitive aux applications en physique.

## Qu'est-ce qu'une matrice : perspective de transformation

Une matrice carrée $A$ de $n \times n$ représente une transformation linéaire. Cette transformation dépend de la "base" adoptée. En changeant de base, la représentation matricielle peut devenir radicalement plus simple. C'est la motivation des "transformations de similitude".

```mermaid
graph TD
    A["Matrice $A$ dans la base d'origine"] -->|"Matrice de passage $P$"| B["Matrice $B = P^{-1}AP$ dans la nouvelle base"]
    B -->|"Exécution du calcul"| C["Résultat dans la nouvelle base"]
    C -->|"Transformation inverse $P$"| D["Résultat dans la base d'origine"]
```

## Concepts de base de la diagonalisation

### Compréhension intuitive

Une matrice $A$ est diagonalisable si, d'un point de vue approprié (nouvelle base), la transformation est simplement "un étirement et un rétrécissement le long de chaque axe". Les glissements (cisaillements) disparaissent.

### Définition mathématique

Une matrice $A$ est diagonalisable s'il existe une matrice inversible $P$ telle qu'une matrice diagonale $D$ satisfasse :

$$
P^{-1} A P = D
$$

Les éléments diagonaux de $D$ sont les **valeurs propres** $\lambda_i$, et les colonnes de $P$ sont les **vecteurs propres** $\mathbf{v}_i$.

Une condition nécessaire et suffisante est que $A$ possède $n$ vecteurs propres linéairement indépendants sur le corps considéré.

## Exemple de calcul concret

### Exemple de matrice 3x3

Diagonalisons :

$$
A = \begin{pmatrix}
4 & -1 & 6 \\
2 & 1 & 6 \\
2 & -1 & 8
\end{pmatrix}
$$

**Étape 1 : Valeurs propres**
L'équation caractéristique est :

$$
\det\begin{pmatrix}4-\lambda&-1&6\\2&1-\lambda&6\\2&-1&8-\lambda\end{pmatrix}=-(\lambda-2)^2(\lambda-9)=0
$$

Les valeurs propres sont donc $\lambda=2$ (multiplicité algébrique 2) et $\lambda=9$.

**Étape 2 : Vecteurs propres**
Pour $\lambda = 2$ :
$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} -3 \\ 0 \\ 1 \end{pmatrix}
$$
Pour $\lambda = 9$ :
$$
\mathbf{v}_3 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
$$

**Étape 3 : Diagonalisation**
Avec $P = (\mathbf{v}_1 \ \mathbf{v}_2 \ \mathbf{v}_3)$, on a :

$$
P^{-1} A P = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 9
\end{pmatrix}
$$

## Pourquoi certaines matrices ne sont-elles pas diagonalisables ?

La condition est d'avoir $n$ vecteurs propres linéairement indépendants.
La **multiplicité algébrique** est l'ordre d'une valeur propre comme racine du polynôme caractéristique. La **multiplicité géométrique** est la dimension de l'espace propre correspondant.

$$
1 \leq \text{Multiplicité géométrique} \leq \text{Multiplicité algébrique}
$$

Si la multiplicité géométrique est strictement inférieure à la multiplicité algébrique, la matrice ne peut pas être diagonalisée. C'est une **matrice défective**.

### Exemple non diagonalisable

$$
B = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}
$$
La valeur propre est $\lambda = 1$ (multiplicité algébrique 2), mais l'espace propre est engendré par $\begin{pmatrix} 1 \\ 0 \end{pmatrix}$, donc la multiplicité géométrique est 1.

En effet, $(B-I)\mathbf{x}=\mathbf{0}$ impose $x_2=0$ :

$$
(B-I)\mathbf{x}=\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}
$$

## La forme de Jordan

Sur les complexes (ou lorsque le polynôme caractéristique se scinde en facteurs linéaires sur le corps de base), la **forme de Jordan** donne une forme standard semblable à toute matrice, y compris celles qui ne sont pas diagonalisables.

### Blocs de Jordan

Elle est composée de **blocs de Jordan** :

$$
J_k(\lambda) = \begin{pmatrix}
\lambda & 1 & 0 & \cdots & 0 \\
0 & \lambda & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & 1 \\
0 & 0 & \cdots & 0 & \lambda
\end{pmatrix}
$$

### Vecteurs propres généralisés

On introduit les **vecteurs propres généralisés** :
$$
(A - \lambda I)^k \mathbf{v} = \mathbf{0} \quad \text{et} \quad (A - \lambda I)^{k-1} \mathbf{v} \neq \mathbf{0}
$$

Dans une chaîne de Jordan, ils vérifient aussi :

$$
(A-\lambda I)\mathbf{v}_k=\mathbf{v}_{k-1},\quad (A-\lambda I)\mathbf{v}_{k-1}=\mathbf{v}_{k-2},\quad \dots,\quad (A-\lambda I)\mathbf{v}_2=\mathbf{v}_1
$$

Ici, $\mathbf{v}_1$ est un vecteur propre ordinaire.

## Exemple de construction de la forme de Jordan

Pour $B$, prenons $\mathbf{v}_1=(1,0)^T$. Un vecteur propre généralisé $\mathbf{v}_2$ satisfait $(B-I)\mathbf{v}_2=\mathbf{v}_1$ :

$$
\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}
$$

On obtient $y=1$ et $x$ est libre. En choisissant $x=0$, $\mathbf{v}_2=(0,1)^T$. Pour $P=(\mathbf{v}_1\ \mathbf{v}_2)=I$, on a $P^{-1}BP=B$ : $B$ est déjà un unique bloc de Jordan.

## Applications : Équations différentielles et exponentielle de matrice

### Définition de l'exponentielle matricielle $e^{At}$
La solution de $\frac{d\mathbf{x}}{dt}=A\mathbf{x}$ est $\mathbf{x}(t)=e^{At}\mathbf{x}(0)$, où l'exponentielle matricielle est définie par la série de Taylor :

$$
e^{At}=I+At+\frac{1}{2!}(At)^2+\frac{1}{3!}(At)^3+\cdots
$$

### Calcul avec la forme de Jordan
Si $A = PDP^{-1}$, alors :
$$
e^{At} = P e^{Dt} P^{-1}
$$

Pour un bloc de Jordan $J_k(\lambda)$ :
$$
e^{J_k(\lambda)t} = e^{\lambda t} \begin{pmatrix}
1 & t & \frac{t^2}{2!} & \cdots & \frac{t^{k-1}}{(k-1)!} \\
0 & 1 & t & \cdots & \frac{t^{k-2}}{(k-2)!} \\
\vdots & \vdots & \ddots & \ddots & \vdots \\
0 & 0 & \cdots & 1 & t \\
0 & 0 & \cdots & 0 & 1
\end{pmatrix}
$$
Cela explique les termes résonants $te^{\lambda t}$ en physique.

## [Théorème de Cayley-Hamilton](https://kenji.blog/fr/p/cayley-hamilton-theorem/) et polynôme minimal

Toute matrice $n\times n$ $A$ annule son polynôme caractéristique $p(\lambda)=\det(\lambda I-A)$ : $p(A)=0$ (matrice nulle). C'est le **[théorème de Cayley-Hamilton](https://kenji.blog/fr/p/cayley-hamilton-theorem/)**.

Le **polynôme minimal** $m(\lambda)$ est le polynôme unitaire de plus bas degré tel que $m(A)=0$. Lorsque le polynôme caractéristique se scinde sur le corps de base, $A$ est diagonalisable si et seulement si $m$ est un produit de facteurs linéaires distincts. Dans la forme de Jordan, l'exposant de $(\lambda-\lambda_i)$ dans $m$ égale la taille du plus grand bloc associé à $\lambda_i$.

## Différence avec la décomposition en valeurs singulières (SVD)

La diagonalisation $A=PDP^{-1}$ s'applique aux matrices carrées et aide à calculer les puissances ou les exponentielles de matrices. La [SVD](/fr/p/singular-value-decomposition/) $A=U\Sigma V^*$ s'applique à toute matrice $m\times n$. Sur les complexes, $U$ et $V$ sont unitaires et $\Sigma$ est rectangulaire, avec les valeurs singulières non négatives sur sa diagonale ; pour une matrice réelle, les facteurs sont orthogonaux et $V^*=V^T$. La SVD combine changements de base unitaires (orthogonaux dans le cas réel) et mise à l'échelle, et sert notamment à la compression et au calcul de pseudo-inverses.

```mermaid
graph LR
    A["Matrice quelconque $A$"] -->|"SVD"| B["$U \Sigma V^*$"]
    B -->|"Unitaire sur C ; orthogonale sur R"| C["Compression de données"]
    D["Matrice carrée $A$"] -->|"Diagonalisation"| E["$P D P^{-1}$"]
    E -->|"Idéal pour l'itération"| F["Systèmes dynamiques"]
```

## Applications aux systèmes dynamiques et aux [chaînes de Markov](https://kenji.blog/fr/p/markov-chain/)

Pour un système discret $\mathbf{x}_{k+1}=A\mathbf{x}_k$, l'état après $k$ étapes est $\mathbf{x}_k=A^k\mathbf{x}_0$. Si $A=PDP^{-1}$ est diagonalisable, alors :

$$
A^k=PD^kP^{-1}
$$

On calcule $D^k$ en élevant chaque valeur propre à la puissance $k$. Les modules des valeurs propres et les multiplicités de celles situées sur le cercle unité aident à analyser le comportement à long terme. Dans des processus stochastiques comme PageRank, l'analyse des valeurs propres et l'itération peuvent être utiles, mais une implémentation n'a pas forcément besoin de diagonaliser la matrice.

## Sens de la diagonalisation en mécanique quantique

Les observables physiques sont représentées par des matrices hermitiennes, qui ont des valeurs propres réelles et se diagonalisent par une matrice unitaire. Diagonaliser le Hamiltonien revient à trouver les états propres d'énergie du système.

## Contrôlabilité et observabilité en automatique moderne

Un système linéaire invariant dans le temps (LTI) s'écrit dans l'espace d'état :

$$
\frac{d\mathbf{x}}{dt}=A\mathbf{x}+B\mathbf{u}
$$
$$
\mathbf{y}=C\mathbf{x}+D\mathbf{u}
$$

Si $A$ est diagonalisable, un changement de base exprime le système en modes indépendants. Pour un système défectif en forme de Jordan, les couplages au sein de chaque chaîne de Jordan subsistent. Cette représentation aide à étudier quelles entrées affectent chaque mode (**contrôlabilité**) et quels modes sont observables dans la sortie (**observabilité**).

## Programmation

Exemple Python de calcul des valeurs propres et de la forme de Schur complexe d'une matrice réelle :
```python
import numpy as np
from scipy.linalg import schur, eigvals

# Matrice réelle 4x4
A = np.array([[5, 4, 2, 1],
              [0, 1, -1, -1],
              [-1, -1, 3, 0],
              [1, 1, -1, 2]])

# Valeurs propres
eigenvalues = eigvals(A)
print("Valeurs propres:", eigenvalues)

# Décomposition de Schur
# En forme de Schur complexe, Z est unitaire et T triangulaire supérieure.
# En calcul numérique, Schur est souvent préféré au calcul de la forme de Jordan.
T, Z = schur(A, output='complex')
print("Matrice triangulaire T :")
print(np.round(T, 4))
```

## Conclusion

La diagonalisation et la forme de Jordan sont des piliers des mathématiques modernes, de la mécanique quantique au machine learning.

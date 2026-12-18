---
title: "Exploration des structures de données en arbre et en graphe (DFS, BFS, Algorithme de Dijkstra)"
description: "Structures de données en arbre et en graphe pour représenter des relations complexes. Explication détaillée de la recherche en profondeur (DFS), de la recherche en largeur (BFS) et du problème du plus court chemin (algorithme de Dijkstra)."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# À propos de l'exploration des structures en arbre et en graphe

## Introduction
Dans cet article, nous expliquerons en détail les concepts de base et les algorithmes d'exploration pour les **structures en arbre** (Tree) et les **structures en graphe** (Graph), qui sont des structures de données jouant un rôle très important en informatique.

Dans le domaine des structures de données et des algorithmes, ce sont des thèmes incontournables. En particulier, la **recherche en profondeur** (DFS), la **recherche en largeur** (BFS) et l' **algorithme de Dijkstra** (Dijkstra's Algorithm) pour résoudre le problème du plus court chemin apparaissent fréquemment dans les concours de programmation et dans la pratique.


## 1. Bases de la structure en arbre (Tree)
La structure en arbre est une structure de données adaptée pour représenter des données ayant une relation hiérarchique. Elle est utilisée dans diverses situations telles que les systèmes de fichiers, les organigrammes et les arbres DOM HTML.

Une structure en arbre se compose des éléments suivants :
- **Nœud** (Node) : Élément qui contient les données
- **Arête** (Edge) : Ligne reliant les nœuds
- **Nœud racine** (Root Node) : Le nœud tout en haut de l'arbre. C'est un nœud qui n'a pas de parent.
- **Nœud feuille** (Leaf Node) : C'est un nœud qui n'a pas d'enfant.

```mermaid
graph TD
  Racine --> NoeudA
  Racine --> NoeudB
  NoeudA --> Feuille1
  NoeudA --> Feuille2
  NoeudB --> Feuille3
```

Comme base de l'exploration dans une structure en arbre, il y a la recherche en profondeur (DFS) et la recherche en largeur (BFS).

## 2. Recherche en profondeur (DFS: Depth-First Search)
La recherche en profondeur est un algorithme qui part d'un certain nœud, va aussi loin que possible et, lorsqu'il atteint une impasse, retourne au nœud précédent pour continuer la recherche. En utilisant une fonction récursive, il peut être implémenté très simplement. Il utilise parfois aussi une structure de données appelée pile (Stack).

### Exemple d'implémentation Python de DFS pour une structure en arbre

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.children = []

def dfs_tree(node):
    if node is None:
        return
    print(f"Visiting {node.value}")
    for child in node.children:
        dfs_tree(child)

# Construction de l'arbre
root = TreeNode("Racine")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS Traversal:")
dfs_tree(root)
```

## 3. Recherche en largeur (BFS: Breadth-First Search)
La recherche en largeur est un algorithme qui part du nœud racine, explore tous les nœuds de la même profondeur, puis passe aux nœuds de la profondeur suivante. Il utilise une structure de données appelée file d'attente (Queue). Il est souvent utilisé pour trouver le plus court chemin.

### Exemple d'implémentation Python de BFS pour une structure en arbre

```python
from collections import deque

def bfs_tree(root):
    if root is None:
        return
    queue = deque([root])
    while queue:
        current = queue.popleft()
        print(f"Visiting {current.value}")
        for child in current.children:
            queue.append(child)

print("BFS Traversal:")
bfs_tree(root)
```

## 4. Bases de la structure de graphe (Graph)

Un arbre non orienté est un graphe connexe sans cycle. Un arbre enraciné peut aussi être représenté par un graphe orienté dont les arêtes vont du parent vers les enfants et où chaque sommet sauf la racine a exactement un parent. Un graphe est composé de sommets (nœuds) et des arêtes qui les relient.

Il existe les types de graphes suivants :
- **Graphe non orienté** (Undirected Graph) : Graphe où les arêtes n'ont pas de direction
- **Graphe orienté** (Directed Graph) : Graphe où les arêtes ont une direction
- **Graphe pondéré** (Weighted Graph) : Graphe où les arêtes ont un poids (coût)

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

Les graphes généraux peuvent contenir des cycles ; DFS et BFS doivent donc mémoriser les sommets visités, par exemple dans `visited`, afin d’éviter de les revisiter sans fin. Les exemples d’arbres supposent une entrée sans cycle.

## 5. Algorithme de Dijkstra (Dijkstra's Algorithm)
L'algorithme de Dijkstra est un algorithme permettant de trouver le plus court chemin d'un point de départ à tous les autres sommets dans un graphe pondéré. Cependant, les poids des arêtes doivent être non négatifs (0 ou plus).

Pour en savoir plus sur le concepteur de l’algorithme : [Edsger Dijkstra](https://kenji.blog/fr/p/biography-edsger-dijkstra/).

Une file de priorité accélère les sélections successives. Lors du traitement d’une arête $(u,v)$ de poids $w(u,v)$, la relaxation met à jour la distance provisoire avec $d(v) = \min(d(v), d(u) + w(u,v))$. Une fois les distances minimales établies, chaque arête issue d’un sommet accessible vérifie $d(v) \le d(u) + w(u,v)$.

### Exemple d'implémentation Python de l'algorithme de Dijkstra

```python
import heapq
from itertools import count

def dijkstra(graph, start):
    if start not in graph:
        raise ValueError("start must be a vertex in graph")
    for edges in graph.values():
        for neighbor, weight in edges.items():
            if neighbor not in graph:
                raise ValueError(f"{neighbor!r} is not a vertex in graph")
            if weight < 0:
                raise ValueError("Dijkstra's algorithm requires non-negative weights")

    distances = {node: float('inf') for node in graph}
    distances[start] = 0
    tie_breaker = count()
    priority_queue = [(0, next(tie_breaker), start)]
    while priority_queue:
        current_distance, _, current_node = heapq.heappop(priority_queue)
        if current_distance > distances[current_node]:
            continue
        for neighbor, weight in graph[current_node].items():
            distance = current_distance + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(priority_queue, (distance, next(tie_breaker), neighbor))
    return distances

# Definition of the graph (adjacency list format)
graph = {
    'A': {'B': 5, 'C': 2},
    'B': {'D': 1},
    'C': {'D': 8, 'E': 4},
    'D': {'E': 3},
    'E': {}
}
start_node = 'A'
shortest_paths = dijkstra(graph, start_node)
print(f"Shortest paths from {start_node}: {shortest_paths}")
```

## 6. Comparer et choisir les algorithmes

DFS explore en profondeur et sert aux parcours et au retour arrière ; BFS explore par niveaux et trouve les chemins comportant le moins d’arêtes dans un graphe non pondéré ; Dijkstra calcule les plus courts chemins avec des poids non négatifs. Avec des listes d’adjacence, DFS et BFS coûtent O(V + E) ; Dijkstra avec un tas binaire coûte O((V + E) log V) pour un graphe simple.

## 7. Conclusion

Les arbres et les graphes représentent des relations hiérarchiques et des réseaux. Choisir le parcours adapté et vérifier ses hypothèses, notamment sur les poids des arêtes, fournit des bases utiles pour des applications plus vastes.

Références : documentation Python sur [deque](https://docs.python.org/3/library/collections.html#collections.deque) et les [files de priorité heapq](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

Pour une introduction plus générale, consultez le guide associé sur les [algorithmes de recherche](https://kenji.blog/fr/p/search-algorithms-linear-binary-hash-table-principles/).

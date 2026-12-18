---
title: "Búsqueda en estructuras de datos de árboles y grafos (DFS, BFS, algoritmo de Dijkstra)"
description: "Estructuras de datos de árboles y grafos para representar relaciones de datos complejas. Una explicación exhaustiva desde la búsqueda en profundidad (DFS) y en anchura (BFS) hasta el problema del camino más corto (algoritmo de Dijkstra)."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# Acerca de la búsqueda en estructuras de datos de árboles y grafos

## Introducción
En este artículo, explicaremos en detalle desde los conceptos básicos hasta los algoritmos de búsqueda para la **estructura de árbol** (Tree) y la **estructura de grafo** (Graph), que son estructuras de datos que juegan un papel muy importante en la ciencia de la computación.

En el campo de las estructuras de datos y algoritmos, estos son temas inevitables. Especialmente la **búsqueda en profundidad** (DFS), la **búsqueda en anchura** (BFS) y el **algoritmo de Dijkstra** (Dijkstra's Algorithm) para resolver el problema del camino más corto aparecen con frecuencia tanto en concursos de programación como en la práctica.


## 1. Conceptos básicos de la estructura de árbol (Tree)
La estructura de árbol es una estructura de datos adecuada para representar datos con relaciones jerárquicas. Se utiliza en diversas situaciones, como sistemas de archivos, organigramas, árboles DOM de HTML, etc.

Una estructura de árbol consta de los siguientes elementos:
- **Nodo** (Node): Elemento que contiene los datos
- **Arista** (Edge): Línea que conecta los nodos
- **Nodo raíz** (Root Node): El nodo en la parte superior del árbol. Es un nodo sin padre.
- **Nodo hoja** (Leaf Node): Es un nodo sin hijos.

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

Como conceptos básicos de búsqueda en la estructura de árbol, existen la búsqueda en profundidad (DFS) y la búsqueda en anchura (BFS).

## 2. Búsqueda en profundidad (DFS: Depth-First Search)
La búsqueda en profundidad es un algoritmo que parte de un cierto nodo, avanza lo más profundo posible, y al llegar a un callejón sin salida, regresa al nodo anterior para continuar la búsqueda. Se puede implementar de manera muy simple utilizando funciones recursivas. También se suele utilizar una estructura de datos llamada pila (Stack).

### Ejemplo de implementación en Python de DFS en una estructura de árbol

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.children = []

def dfs_tree(node):
    if node is None:
        return
    print(f"Visitando {node.value}")
    for child in node.children:
        dfs_tree(child)

# Construcción del árbol
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("Recorrido DFS:")
dfs_tree(root)
```

## 3. Búsqueda en anchura (BFS: Breadth-First Search)
La búsqueda en anchura es un algoritmo que parte del nodo raíz, explora todos los nodos en la misma profundidad y luego avanza a los nodos de la siguiente profundidad. Utiliza una estructura de datos llamada cola (Queue). A menudo se utiliza para encontrar el camino más corto, entre otras cosas.

### Ejemplo de implementación en Python de BFS en una estructura de árbol

```python
from collections import deque

def bfs_tree(root):
    if root is None:
        return
    queue = deque([root])
    while queue:
        current = queue.popleft()
        print(f"Visitando {current.value}")
        for child in current.children:
            queue.append(child)

print("Recorrido BFS:")
bfs_tree(root)
```

## 4. Conceptos básicos de la estructura de grafo (Graph)

Un árbol no dirigido es un grafo conexo y sin ciclos. Un árbol enraizado también puede representarse como grafo dirigido, con aristas del padre a sus hijos y exactamente un padre para cada nodo distinto de la raíz. Un grafo está formado por vértices (nodos) y las aristas que los conectan.

Existen los siguientes tipos de grafos:
- **Grafo no dirigido** (Undirected Graph): Grafo en el que las aristas no tienen dirección
- **Grafo dirigido** (Directed Graph): Grafo en el que las aristas tienen dirección
- **Grafo ponderado** (Weighted Graph): Grafo en el que se asigna un peso (costo) a las aristas

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

En los grafos generales puede haber ciclos; por eso DFS y BFS deben registrar los nodos visitados (por ejemplo, con `visited`) para no repetirlos indefinidamente. Los ejemplos de árboles presuponen una entrada sin ciclos.

## 5. Algoritmo de Dijkstra (Dijkstra's Algorithm)
El algoritmo de Dijkstra es un algoritmo que encuentra el camino más corto desde un punto de inicio a todos los demás vértices en un grafo ponderado. Sin embargo, los pesos de las aristas deben ser no negativos (0 o más).

Para saber más sobre el creador del algoritmo: [Edsger Dijkstra](https://kenji.blog/es/p/biography-edsger-dijkstra/).

Una cola de prioridad agiliza la selección repetida. Al procesar una arista $(u,v)$ de peso $w(u,v)$, la relajación actualiza la distancia provisional mediante $d(v) = \min(d(v), d(u) + w(u,v))$. Una vez fijadas las distancias mínimas, para cada arista que parte de un vértice alcanzable se cumple $d(v) \le d(u) + w(u,v)$.

### Ejemplo de implementación en Python del algoritmo de Dijkstra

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

## 6. Comparación y elección de algoritmos

DFS explora primero en profundidad y sirve para recorridos y retroceso; BFS explora por niveles y obtiene caminos con el mínimo número de aristas en grafos sin pesos; Dijkstra calcula caminos mínimos con pesos no negativos. Con listas de adyacencia, DFS y BFS tardan O(V + E); Dijkstra con un heap binario tarda O((V + E) log V) en un grafo simple.

## 7. Conclusión

Los árboles y los grafos representan relaciones jerárquicas y redes. Elegir el recorrido adecuado y comprobar sus requisitos, como los pesos de las aristas, permite usar estos algoritmos como base de aplicaciones mayores.

Referencias: documentación de Python sobre [deque](https://docs.python.org/3/library/collections.html#collections.deque) y [colas de prioridad heapq](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

Para una introducción más amplia, consulta la guía relacionada sobre [algoritmos de búsqueda](https://kenji.blog/es/p/search-algorithms-linear-binary-hash-table-principles/).

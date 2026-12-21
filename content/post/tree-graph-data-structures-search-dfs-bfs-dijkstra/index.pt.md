---
title: "Exploração de Estruturas de Dados de Árvore e Grafo (DFS, BFS, Dijkstra)"
description: "Estruturas de árvore e grafo para representar relações complexas de dados. Explicaremos detalhadamente desde a Busca em Profundidade (DFS) e Busca em Largura (BFS) até o problema do caminho mais curto (Algoritmo de Dijkstra)."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# Sobre a exploração de estruturas de árvore e estruturas de grafo

## Introdução
Neste artigo, explicaremos detalhadamente desde os conceitos básicos até os algoritmos de busca para a **estrutura de árvore** (Tree) e a **estrutura de grafo** (Graph), que são estruturas de dados que desempenham um papel extremamente importante na ciência da computação.

Na área de estruturas de dados e algoritmos, esses são temas inevitáveis. Em particular, a **busca em profundidade** (DFS), a **busca em largura** (BFS) e o **algoritmo de Dijkstra** (Dijkstra's Algorithm) para resolver o problema do caminho mais curto aparecem com frequência em concursos de programação e na prática profissional.

## 1. O básico da estrutura de árvore (Tree)
A estrutura de árvore é uma estrutura de dados adequada para representar dados que têm relações hierárquicas. Ela é usada em várias situações, como sistemas de arquivos, organogramas e árvores DOM HTML.

Uma estrutura de árvore consiste nos seguintes elementos:
- **Nó** (Node): Elemento que armazena os dados
- **Aresta** (Edge): Linha que conecta os nós
- **Nó raiz** (Root Node): O nó que está no topo da árvore. É um nó que não possui um pai.
- **Nó folha** (Leaf Node): É um nó que não possui filhos.

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

Como base para a exploração em uma estrutura de árvore, temos a busca em profundidade (DFS) e a busca em largura (BFS).

## 2. Busca em Profundidade (DFS: Depth-First Search)
A busca em profundidade é um algoritmo que parte de um certo nó, avança o mais fundo possível e, ao chegar a um beco sem saída, retorna ao nó anterior para continuar a exploração. Usando funções recursivas, pode ser implementado de forma muito simples. Uma estrutura de dados chamada pilha (Stack) também pode ser utilizada.

### Exemplo de implementação em Python de DFS em uma estrutura de árvore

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

# Construção da árvore
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("Travessia DFS:")
dfs_tree(root)
```

## 3. Busca em Largura (BFS: Breadth-First Search)
A busca em largura é um algoritmo que parte do nó raiz, explora todos os nós na mesma profundidade e, em seguida, avança para os nós da próxima profundidade. Ele utiliza uma estrutura de dados chamada fila (Queue). É frequentemente usado ao procurar o caminho mais curto.

### Exemplo de implementação em Python de BFS em uma estrutura de árvore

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

print("Travessia BFS:")
bfs_tree(root)
```

## 4. O básico da estrutura de grafo (Graph)

Uma árvore não direcionada é um grafo conexo e sem ciclos. Uma árvore enraizada também pode ser representada por um grafo direcionado, com arestas do pai para os filhos e exatamente um pai para cada nó que não seja a raiz. Um grafo é formado por vértices (nós) e pelas arestas que os conectam.

Existem os seguintes tipos de grafos:
- **Grafo não direcionado** (Undirected Graph): Um grafo onde as arestas não têm direção
- **Grafo direcionado** (Directed Graph): Um grafo onde as arestas têm direção
- **Grafo ponderado** (Weighted Graph): Um grafo onde as arestas têm um peso (custo) configurado

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

Grafos gerais podem ter ciclos; por isso, DFS e BFS devem registrar os vértices visitados, por exemplo em um conjunto `visited`, para evitar visitas repetidas sem fim. Os exemplos de árvore pressupõem uma entrada sem ciclos.

## 5. Algoritmo de Dijkstra (Dijkstra's Algorithm)
O algoritmo de Dijkstra é um algoritmo para encontrar o caminho mais curto de um ponto de partida para todos os outros vértices em um grafo ponderado. No entanto, o peso da aresta deve ser não negativo (0 ou mais).

Saiba mais sobre o criador do algoritmo: [Edsger Dijkstra](https://kenji.blog/pt/p/biography-edsger-dijkstra/).

Uma fila de prioridade agiliza as seleções sucessivas. Ao processar uma aresta $(u,v)$ com peso $w(u,v)$, a relaxação atualiza a distância provisória por $d(v) = \min(d(v), d(u) + w(u,v))$. Quando as distâncias mínimas estão definidas, cada aresta que parte de um vértice alcançável satisfaz $d(v) \le d(u) + w(u,v)$.

### Exemplo de implementação em Python do algoritmo de Dijkstra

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

## 6. Comparação e escolha dos algoritmos

DFS explora primeiro em profundidade e é útil para percursos e retrocesso; BFS explora por níveis e encontra caminhos com o menor número de arestas em grafos sem pesos; Dijkstra calcula caminhos mínimos com pesos não negativos. Com listas de adjacência, DFS e BFS custam O(V + E); Dijkstra com heap binário custa O((V + E) log V) em um grafo simples.

## 7. Conclusão

Árvores e grafos representam relações hierárquicas e redes. Escolher a busca adequada e verificar pressupostos como os pesos das arestas fornece uma base para aplicações maiores.

Referências: documentação do Python para [deque](https://docs.python.org/3/library/collections.html#collections.deque) e [filas de prioridade heapq](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

Para uma introdução mais ampla, consulte o guia relacionado sobre [algoritmos de busca](https://kenji.blog/pt/p/search-algorithms-linear-binary-hash-table-principles/).

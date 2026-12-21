---
title: "Search in Tree and Graph Data Structures (DFS, BFS, Dijkstra)"
description: "Tree and graph structures expressing complex data relationships. A thorough explanation from Depth-First Search (DFS) and Breadth-First Search (BFS) to the shortest path problem (Dijkstra's Algorithm)."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# About Searching in Tree and Graph Data Structures

## Introduction
In this article, we will provide a detailed explanation of **Tree** and **Graph** data structures, which play extremely important roles in computer science, from their basic concepts to search algorithms.

In the field of data structures and algorithms, these are unavoidable themes. In particular, **Depth-First Search** (DFS), **Breadth-First Search** (BFS), and **Dijkstra's Algorithm** for solving the shortest path problem frequently appear in programming contests and practical business.


## 1. Basics of Tree Data Structure
The tree structure is a data structure suitable for representing data with hierarchical relationships. It is used in various situations such as file systems, organization charts, and HTML DOM trees.

A tree structure consists of the following elements:
- **Node** : The element that holds data
- **Edge** : The line connecting nodes
- **Root Node** : The topmost node in the tree. It is a node that does not have a parent.
- **Leaf Node** : A node that does not have children.

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

As the basics of searching in tree structures, there are Depth-First Search (DFS) and Breadth-First Search (BFS).

## 2. Depth-First Search (DFS)
Depth-First Search is an algorithm that starts from a certain node, goes as deep as possible, and when it reaches a dead end, returns to the previous node to continue the search. It can be implemented very simply by using recursive functions. It also sometimes uses a data structure called a Stack.

### Python Implementation Example of DFS in a Tree Structure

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

# Tree construction
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS Traversal:")
dfs_tree(root)
```

## 3. Breadth-First Search (BFS)
Breadth-First Search is an algorithm that starts from the root node, searches all nodes at the same depth, and then proceeds to the nodes at the next depth. It uses a data structure called a Queue. It is often used when finding the shortest path.

### Python Implementation Example of BFS in a Tree Structure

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

## 4. Basics of Graph Data Structure

An undirected tree is a connected, acyclic graph. A rooted tree can also be represented as a directed graph with edges from each parent to its children and exactly one parent for every non-root node. A graph consists of vertices (nodes) and edges that connect them.

Graphs have the following types:
- **Undirected Graph** : A graph where edges have no direction
- **Directed Graph** : A graph where edges have a direction
- **Weighted Graph** : A graph where edges have weights (costs)

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

For general graphs, cycles are possible, so DFS and BFS should track visited nodes to avoid revisiting indefinitely. The tree examples assume an acyclic tree input.

## 5. Dijkstra's Algorithm
Dijkstra's Algorithm is an algorithm for finding the shortest path from a starting point to all other vertices in a weighted graph. However, the edge weights must be non-negative (0 or greater).

More about the person behind the algorithm: [Edsger Dijkstra](https://kenji.blog/en/p/biography-edsger-dijkstra/).

A priority queue makes the repeated selection efficient. When processing an edge $(u,v)$ with weight $w(u,v)$, relaxation updates the tentative distance with $d(v) = \min(d(v), d(u) + w(u,v))$. Once the shortest distances are settled, every edge from a reachable vertex satisfies $d(v) \le d(u) + w(u,v)$.

### Python Implementation Example of Dijkstra's Algorithm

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

## 6. Comparing and choosing the algorithms

DFS explores deeply and is useful for traversal and backtracking; BFS explores by layers and gives minimum-edge paths in unweighted graphs; Dijkstra finds shortest paths when edge weights are non-negative. With adjacency lists, DFS and BFS take O(V + E); a binary-heap Dijkstra implementation takes O((V + E) log V) for a simple graph.

## 7. Conclusion

Trees and graphs model hierarchical and network relationships. Choosing the traversal based on the problem—and checking assumptions such as edge weights—makes these algorithms useful building blocks for larger applications.

References: Python documentation for [deque](https://docs.python.org/3/library/collections.html#collections.deque) and [heapq priority queues](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

For a broader introduction, see the related guide to [search algorithms](https://kenji.blog/en/p/search-algorithms-linear-binary-hash-table-principles/).

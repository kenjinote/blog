---
title: "Erkundung von Baum- und Graphendatenstrukturen (DFS, BFS, Dijkstra-Algorithmus)"
description: "Baum- und Graphenstrukturen zur Darstellung komplexer Datenbeziehungen. Eine umfassende Erklärung der Tiefensuche (DFS), der Breitensuche (BFS) und des Kürzeste-Wege-Problems (Dijkstra-Algorithmus)."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# Über die Suche in Baum- und Graphenstrukturen

## Einführung
In diesem Artikel werden die **Baumstruktur** (Tree) und die **Graphenstruktur** (Graph), die als Datenstrukturen in der Informatik eine sehr wichtige Rolle spielen, im Detail erklärt, von ihren grundlegenden Konzepten bis hin zu Suchalgorithmen.

Im Bereich der Datenstrukturen und Algorithmen sind dies unvermeidliche Themen. Insbesondere die **Tiefensuche** (DFS), die **Breitensuche** (BFS) und der **Dijkstra-Algorithmus** (Dijkstra's Algorithm) zur Lösung des Kürzeste-Wege-Problems treten in Programmierwettbewerben und in der Praxis häufig auf.


## 1. Grundlagen der Baumstruktur (Tree)
Die Baumstruktur ist eine Datenstruktur, die sich zur Darstellung von Daten mit hierarchischen Beziehungen eignet. Sie wird in verschiedenen Situationen verwendet, wie z. B. in Dateisystemen, Organigrammen, HTML-DOM-Bäumen usw.

Eine Baumstruktur besteht aus den folgenden Elementen:
- **Knoten** (Node): Das Element, das Daten enthält
- **Kante** (Edge): Die Linie, die die Knoten verbindet
- **Wurzelknoten** (Root Node): Der Knoten ganz oben im Baum. Es ist ein Knoten ohne Eltern.
- **Blattknoten** (Leaf Node): Ein Knoten ohne Kinder.

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

Als Grundlage für die Suche in Baumstrukturen gibt es die Tiefensuche (DFS) und die Breitensuche (BFS).

## 2. Tiefensuche (DFS: Depth-First Search)
Die Tiefensuche ist ein Algorithmus, der an einem bestimmten Knoten beginnt, so tief wie möglich vordringt und bei einer Sackgasse zum vorherigen Knoten zurückkehrt, um die Suche fortzusetzen. Durch die Verwendung rekursiver Funktionen kann er sehr einfach implementiert werden. Manchmal wird auch eine Datenstruktur namens Stapel (Stack) verwendet.

### Python-Implementierungsbeispiel für DFS in einer Baumstruktur

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.children = []

def dfs_tree(node):
    if node is None:
        return
    print(f"Besuche {node.value}")
    for child in node.children:
        dfs_tree(child)

# Baum aufbauen
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS-Durchlauf:")
dfs_tree(root)
```

## 3. Breitensuche (BFS: Breadth-First Search)
Die Breitensuche ist ein Algorithmus, der beim Wurzelknoten beginnt, alle Knoten auf derselben Tiefe durchsucht, bevor er zu den Knoten der nächsten Tiefe übergeht. Er verwendet eine Datenstruktur namens Warteschlange (Queue). Er wird häufig verwendet, um den kürzesten Weg zu finden.

### Python-Implementierungsbeispiel für BFS in einer Baumstruktur

```python
from collections import deque

def bfs_tree(root):
    if root is None:
        return
    queue = deque([root])
    while queue:
        current = queue.popleft()
        print(f"Besuche {current.value}")
        for child in current.children:
            queue.append(child)

print("BFS-Durchlauf:")
bfs_tree(root)
```

## 4. Grundlagen der Graphenstruktur (Graph)

Ein ungerichteter Baum ist ein zusammenhängender, zyklenfreier Graph. Ein gewurzelter Baum lässt sich auch gerichtet darstellen: Die Kanten führen vom Elternknoten zu den Kindern, und jeder Knoten außer der Wurzel hat genau einen Elternknoten. Ein Graph besteht aus Knoten (Vertices) und den Kanten, die sie verbinden.

Es gibt folgende Arten von Graphen:
- **Ungerichteter Graph** (Undirected Graph): Ein Graph ohne Richtung an den Kanten
- **Gerichteter Graph** (Directed Graph): Ein Graph mit Richtung an den Kanten
- **Gewichteter Graph** (Weighted Graph): Ein Graph, bei dem den Kanten Gewichte (Kosten) zugewiesen sind

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

In allgemeinen Graphen können Zyklen auftreten. DFS und BFS sollten daher besuchte Knoten mit einer Menge wie `visited` markieren, um wiederholte Besuche zu vermeiden. Die Baumbeispiele setzen eine zyklenfreie Eingabe voraus.

## 5. Dijkstra-Algorithmus (Dijkstra's Algorithm)
Der Dijkstra-Algorithmus ist ein Algorithmus, um in einem gewichteten Graphen den kürzesten Weg von einem Startknoten zu allen anderen Knoten zu finden. Die Kantengewichte müssen jedoch nicht-negativ (0 oder größer) sein.

Mehr über den Namensgeber des Algorithmus: [Edsger Dijkstra](https://kenji.blog/de/p/biography-edsger-dijkstra/).

Eine Prioritätswarteschlange beschleunigt die wiederholte Auswahl. Beim Bearbeiten einer Kante $(u,v)$ mit Gewicht $w(u,v)$ aktualisiert die Relaxierung die vorläufige Distanz mit $d(v) = \min(d(v), d(u) + w(u,v))$. Sobald die kürzesten Distanzen feststehen, gilt für jede Kante von einem erreichbaren Knoten $d(v) \le d(u) + w(u,v)$.

### Python-Implementierungsbeispiel für den Dijkstra-Algorithmus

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

## 6. Algorithmen vergleichen und auswählen

DFS geht zunächst in die Tiefe und eignet sich für Traversierung und Backtracking; BFS durchsucht Ebene für Ebene und findet Wege mit den wenigsten Kanten in ungewichteten Graphen; Dijkstra berechnet kürzeste Wege bei nichtnegativen Kantengewichten. Mit Adjazenzlisten benötigen DFS und BFS O(V + E); Dijkstra mit binärem Heap benötigt bei einfachen Graphen O((V + E) log V).

## 7. Schluss

Bäume und Graphen bilden hierarchische Beziehungen und Netzwerke ab. Wer den Algorithmus passend zur Aufgabe auswählt und Voraussetzungen wie Kantengewichte prüft, erhält nützliche Bausteine für größere Anwendungen.

Quellen: Python-Dokumentation zu [deque](https://docs.python.org/3/library/collections.html#collections.deque) und [heapq-Prioritätswarteschlangen](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

Einen breiteren Überblick bietet der zugehörige Leitfaden zu [Suchalgorithmen](https://kenji.blog/de/p/search-algorithms-linear-binary-hash-table-principles/).

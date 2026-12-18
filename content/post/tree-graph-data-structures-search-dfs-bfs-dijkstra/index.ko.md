---
title: "트리 구조와 그래프 구조 탐색 (DFS, BFS, 다익스트라 알고리즘)"
description: "복잡한 데이터 관계를 표현하는 트리 구조와 그래프 구조. 깊이 우선 탐색(DFS), 너비 우선 탐색(BFS)부터 최단 경로 문제(다익스트라 알고리즘)까지 철저히 해설합니다."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# 트리 구조와 그래프 구조의 탐색에 대하여

## 처음으로
본 기사에서는 컴퓨터 과학에서 매우 중요한 역할을 하는 데이터 구조인 **트리 구조** (Tree) 및 **그래프 구조** (Graph)에 대하여, 그 기본 개념부터 탐색 알고리즘까지 상세히 해설합니다.

데이터 구조와 알고리즘 분야에서 이들은 피할 수 없는 주제입니다. 특히 **깊이 우선 탐색** (DFS), **너비 우선 탐색** (BFS), 그리고 최단 경로 문제를 풀기 위한 **다익스트라 알고리즘** (Dijkstra's Algorithm)은 프로그래밍 대회나 실무에서도 빈번하게 등장합니다.


## 1. 트리 구조(Tree)의 기본
트리 구조는 계층적인 관계를 가진 데이터를 표현하는 데 적합한 데이터 구조입니다. 파일 시스템이나 조직도, HTML의 DOM 트리 등 다양한 장면에서 이용되고 있습니다.

트리 구조는 다음 요소로 구성됩니다.
- **노드** (Node): 데이터를 유지하는 요소
- **에지** (Edge): 노드끼리 연결하는 선
- **루트 노드** (Root Node): 트리의 맨 위에 있는 노드. 부모를 가지지 않는 노드입니다.
- **리프 노드** (Leaf Node): 자식을 가지지 않는 노드입니다.

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

트리 구조에서의 탐색의 기본으로서 깊이 우선 탐색(DFS)과 너비 우선 탐색(BFS)이 있습니다.

## 2. 깊이 우선 탐색(DFS: Depth-First Search)
깊이 우선 탐색은 어느 노드에서 출발하여 가능한 한 깊이 나아가고, 막다른 곳에 도달하면 하나 전의 노드로 돌아가서 탐색을 계속하는 알고리즘입니다. 재귀 함수를 이용함으로써 매우 단순하게 구현할 수 있습니다. 스택(Stack)이라고 불리는 데이터 구조를 이용하기도 합니다.

### 트리 구조에서의 DFS의 Python 구현 예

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

# 트리 구축
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS Traversal:")
dfs_tree(root)
```

## 3. 너비 우선 탐색(BFS: Breadth-First Search)
너비 우선 탐색은 루트 노드에서 출발하여 같은 깊이의 노드를 모두 탐색한 후, 다음 깊이의 노드로 나아가는 알고리즘입니다. 큐(Queue)라고 불리는 데이터 구조를 이용합니다. 최단 경로를 구할 때 등에 자주 이용됩니다.

### 트리 구조에서의 BFS의 Python 구현 예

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

## 4. 그래프 구조(Graph)의 기본

무방향 트리는 연결되어 있고 사이클이 없는 그래프입니다. 루트 트리는 부모에서 자식으로 향하는 간선을 가진 방향 그래프로 표현할 수도 있으며, 루트를 제외한 각 노드는 부모가 정확히 하나입니다. 그래프는 정점(노드)과 정점을 연결하는 간선으로 이루어집니다.

그래프에는 다음 종류가 있습니다.
- **무향 그래프** (Undirected Graph): 에지에 방향이 없는 그래프
- **유향 그래프** (Directed Graph): 에지에 방향이 있는 그래프
- **가중치 그래프** (Weighted Graph): 에지에 가중치(비용)가 설정되어 있는 그래프

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

일반 그래프에는 사이클이 있을 수 있으므로 DFS와 BFS는 무한히 재방문하지 않도록 `visited` 집합 등에 방문한 정점을 기록해야 합니다. 트리 예제는 입력에 사이클이 없다고 가정합니다.

## 5. 다익스트라 알고리즘(Dijkstra's Algorithm)
다익스트라 알고리즘은 가중치 그래프에서 어느 시작점으로부터 다른 모든 정점까지의 최단 경로를 구하는 알고리즘입니다. 단, 에지의 가중치가 비음수(0 이상)이어야 합니다.

알고리즘의 이름이 된 인물에 대해서는 [에츠허르 다익스트라](https://kenji.blog/ko/p/biography-edsger-dijkstra/)의 소개를 참고하세요.

우선순위 큐는 매번 최소 거리를 선택하는 작업을 효율적으로 만듭니다. 가중치가 $w(u,v)$인 간선 $(u,v)$를 처리할 때 완화(relaxation)는 임시 거리를 $d(v) = \min(d(v), d(u) + w(u,v))$로 갱신합니다. 최단 거리가 확정되면 도달 가능한 정점에서 나가는 각 간선에 대해 $d(v) \le d(u) + w(u,v)$가 성립합니다.

### 다익스트라 알고리즘의 Python 구현 예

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

## 6. 알고리즘 비교와 선택

DFS는 깊이 우선으로 탐색하며 순회와 백트래킹에 유용합니다. BFS는 층별로 탐색하여 무가중치 그래프에서 간선 수가 가장 적은 경로를 찾습니다. Dijkstra는 간선 가중치가 음수가 아닐 때 최단 경로를 구합니다. 인접 리스트에서 DFS와 BFS의 시간 복잡도는 O(V + E)이며, 단순 그래프에서 이진 힙을 사용하는 Dijkstra는 O((V + E) log V)입니다.

## 7. 마무리

트리와 그래프는 계층 관계와 네트워크를 표현합니다. 문제에 맞는 탐색 방법을 고르고 간선 가중치 등의 전제를 확인하면 더 큰 응용 프로그램을 만드는 기반이 됩니다.

참고: Python 문서의 [deque](https://docs.python.org/3/library/collections.html#collections.deque) 및 [heapq 우선순위 큐](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

더 넓은 개요는 관련 [탐색 알고리즘](https://kenji.blog/ko/p/search-algorithms-linear-binary-hash-table-principles/) 안내에서 확인할 수 있습니다.

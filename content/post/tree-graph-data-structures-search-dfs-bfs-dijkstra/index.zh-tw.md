---
title: "樹狀結構與圖結構的搜尋（DFS, BFS, Dijkstra 演算法）"
description: "表達複雜資料關係的樹狀結構與圖結構。從深度優先搜尋(DFS)、廣度優先搜尋(BFS)到最短路徑問題(Dijkstra演算法)徹底解說。"
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# 關於樹狀結構與圖結構的搜尋

## 前言
本文將針對在電腦科學中扮演非常重要角色的資料結構 **樹狀結構** （Tree）以及 **圖結構** （Graph），從其基本概念到搜尋演算法進行詳細的解說。

在資料結構與演算法的領域中，這些是無法避開的主題。特別是 **深度優先搜尋** （DFS）、 **廣度優先搜尋** （BFS），以及用於解決最短路徑問題的 **Dijkstra 演算法** （Dijkstra's Algorithm），在程式設計競賽或實務中也經常出現。


## 1. 樹狀結構（Tree）的基礎
樹狀結構是適合用來表達具有階層關係的資料的資料結構。在檔案系統、組織圖、HTML 的 DOM 樹等各種場景中被廣泛使用。

樹狀結構由以下元素構成。
- **節點** （Node）: 保存資料的元素
- **邊** （Edge）: 連結節點之間的線
- **根節點** （Root Node）: 位於樹最上方的節點。是不具有父節點的節點。
- **葉節點** （Leaf Node）: 不具有子節點的節點。

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

作為樹狀結構中搜尋的基礎，有深度優先搜尋（DFS）與廣度優先搜尋（BFS）。

## 2. 深度優先搜尋（DFS: Depth-First Search）
深度優先搜尋是從某個節點出發，盡可能深地前進，當到達死胡同時，則返回前一個節點繼續進行搜尋的演算法。藉由使用遞迴函式，可以非常簡單地進行實作。有時也會利用稱為堆疊（Stack）的資料結構。

### 樹狀結構中 DFS 的 Python 實作範例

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

# 構建樹狀結構
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS Traversal:")
dfs_tree(root)
```

## 3. 廣度優先搜尋（BFS: Breadth-First Search）
廣度優先搜尋是從根節點出發，將相同深度的節點全部搜尋完畢後，再前進至下一個深度的節點的演算法。它利用稱為佇列（Queue）的資料結構。在求取最短路徑時等情況下經常被使用。

### 樹狀結構中 BFS 的 Python 實作範例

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

## 4. 圖結構（Graph）的基礎

無向樹是連通且無環的圖。根樹也可表示為有向圖，邊由父節點指向子節點，除根節點外每個節點恰有一個父節點。 圖由頂點（節點）及連接它們的邊組成。

圖有以下種類。
- **無向圖** （Undirected Graph）: 邊沒有方向的圖
- **有向圖** （Directed Graph）: 邊具有方向的圖
- **權重圖** （Weighted Graph）: 邊設定有權重（成本）的圖

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

一般圖中可能有環，因此 DFS 與 BFS 應使用 `visited` 集合記錄已造訪的節點，避免無限重複走訪。樹的範例假設輸入本身無環。

## 5. Dijkstra 演算法（Dijkstra's Algorithm）
Dijkstra 演算法是在權重圖中，求取從某個起點到其他所有頂點之最短路徑的演算法。不過，邊的權重必須為非負數（0 以上）。

想了解演算法的提出者，可閱讀[艾茲赫爾·戴克斯特拉](https://kenji.blog/zh-tw/p/biography-edsger-dijkstra/)的介紹。

優先佇列可加快反覆選取目前最小距離節點的過程。處理權重為 $w(u,v)$ 的邊 $(u,v)$ 時，鬆弛操作會以 $d(v) = \min(d(v), d(u) + w(u,v))$ 更新暫定距離。最短距離確定後，從可達頂點出發的每條邊都滿足 $d(v) \le d(u) + w(u,v)$。

### Dijkstra 演算法的 Python 實作範例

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

## 6. 演算法比較與選擇

DFS 優先深入，適用於走訪與回溯；BFS 逐層搜尋，可在無權重圖中找出邊數最少的路徑；Dijkstra 在邊權重非負時求最短路徑。使用相鄰串列時，DFS 與 BFS 的複雜度為 O(V + E)；簡單圖中使用二元堆積的 Dijkstra 為 O((V + E) log V)。

## 7. 結語

樹與圖用來表示階層關係及網路。依問題選擇走訪方式，並確認邊權重等前提，可作為建構大型應用的基礎。

參考：Python 文件中的 [deque](https://docs.python.org/3/library/collections.html#collections.deque) 與 [heapq 優先佇列](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes)。

更完整的入門內容可參閱相關的[搜尋演算法](https://kenji.blog/zh-tw/p/search-algorithms-linear-binary-hash-table-principles/)指南。

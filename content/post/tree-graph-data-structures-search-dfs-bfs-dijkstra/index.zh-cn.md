---
title: "树形结构与图结构的搜索（DFS, BFS, Dijkstra算法）"
description: "表达复杂数据关系的树形结构与图结构。从深度优先搜索(DFS)、广度优先搜索(BFS)到最短路径问题(Dijkstra算法)，为您进行全面解析。"
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# 树形结构与图结构的搜索

## 引言
本文将详细解析在计算机科学中扮演极其重要角色的数据结构—— **树形结构** （Tree）和 **图结构** （Graph），从其基本概念一直讲到搜索算法。

在数据结构与算法领域，这些是不可避免的主题。特别是 **深度优先搜索** （DFS）、 **广度优先搜索** （BFS），以及用于解决最短路径问题的 **Dijkstra算法** （Dijkstra's Algorithm），在编程竞赛和实际业务中也经常出现。


## 1. 树形结构（Tree）的基础
树形结构是适合用来表达具有层级关系数据的结构。它被广泛应用于文件系统、组织架构图、HTML的DOM树等各种场景。

树形结构由以下元素组成：
- **节点** （Node）: 保存数据的元素
- **边** （Edge）: 连接节点之间的线
- **根节点** （Root Node）: 位于树最顶端的节点。它是一个没有父节点的节点。
- **叶节点** （Leaf Node）: 没有子节点的节点。

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

作为树形结构中搜索的基础，主要有深度优先搜索（DFS）和广度优先搜索（BFS）。

## 2. 深度优先搜索（DFS: Depth-First Search）
深度优先搜索是从某个节点出发，尽可能深地前进，遇到死胡同时则返回上一个节点继续搜索的算法。通过使用递归函数，可以非常简单地实现它。有时也会使用称为栈（Stack）的数据结构。

### 树形结构中DFS的Python实现示例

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

# 构建树
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS Traversal:")
dfs_tree(root)
```

## 3. 广度优先搜索（BFS: Breadth-First Search）
广度优先搜索是从根节点出发，在探索完相同深度的所有节点之后，再进入下一深度节点的算法。它使用称为队列（Queue）的数据结构。在求最短路径等场景中经常被使用。

### 树形结构中BFS的Python实现示例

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

## 4. 图结构（Graph）的基础

无向树是连通且无环的图。根树也可表示为有向图，边从父节点指向子节点，除根节点外每个节点恰有一个父节点。 图由顶点（节点）及连接它们的边组成。

图有以下几种类型：
- **无向图** （Undirected Graph）: 边没有方向的图
- **有向图** （Directed Graph）: 边有方向的图
- **带权图** （Weighted Graph）: 边被设定了权重（成本）的图

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

一般图中可能存在环，因此 DFS 和 BFS 应使用 `visited` 集合记录已访问节点，避免无限重复遍历。树的示例假设输入本身无环。

## 5. Dijkstra算法（Dijkstra's Algorithm）
Dijkstra算法是在带权图中，求从某一起点到其他所有顶点的最短路径的算法。不过，它要求边的权重必须是非负（大于等于0）。

关于算法提出者的更多信息，可阅读[埃兹赫尔·戴克斯特拉](https://kenji.blog/zh-cn/p/biography-edsger-dijkstra/)的介绍。

优先队列可加快反复选择当前最小距离节点的过程。处理权重为 $w(u,v)$ 的边 $(u,v)$ 时，松弛操作按 $d(v) = \min(d(v), d(u) + w(u,v))$ 更新暂定距离。最短距离确定后，从可达顶点出发的每条边都满足 $d(v) \le d(u) + w(u,v)$。

### Dijkstra算法的Python实现示例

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

## 6. 算法比较与选择

DFS 优先深入，适用于遍历与回溯；BFS 按层搜索，可在无权图中找到边数最少的路径；Dijkstra 在边权非负时求最短路径。使用邻接表时，DFS 和 BFS 的复杂度为 O(V + E)；简单图中使用二叉堆的 Dijkstra 为 O((V + E) log V)。

## 7. 总结

树和图用于表示层级关系与网络。根据问题选择遍历方式，并检查边权等前提，可为更大型的应用提供基础。

参考：Python 文档中的 [deque](https://docs.python.org/3/library/collections.html#collections.deque) 和 [heapq 优先队列](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes)。

更全面的入门内容可参阅相关的[搜索算法](https://kenji.blog/zh-cn/p/search-algorithms-linear-binary-hash-table-principles/)指南。

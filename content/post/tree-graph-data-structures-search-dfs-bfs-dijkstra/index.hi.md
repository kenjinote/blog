---
title: "ट्री और ग्राफ डेटा संरचनाओं की खोज (DFS, BFS, डिजक्स्ट्रा एल्गोरिदम)"
description: "ट्री और ग्राफ संरचनाएं जो जटिल डेटा संबंधों का प्रतिनिधित्व करती हैं। गहराई-प्रथम खोज (DFS), चौड़ाई-प्रथम खोज (BFS) से लेकर सबसे छोटे पथ की समस्या (डिजक्स्ट्रा एल्गोरिदम) तक विस्तृत विवरण।"
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# ट्री और ग्राफ डेटा संरचनाओं की खोज के बारे में

## परिचय
इस लेख में, हम **ट्री संरचना** (Tree) और **ग्राफ संरचना** (Graph) के बारे में विस्तार से चर्चा करेंगे, जो कंप्यूटर विज्ञान में एक अत्यंत महत्वपूर्ण भूमिका निभाने वाली डेटा संरचनाएं हैं, इनकी मूल अवधारणाओं से लेकर खोज एल्गोरिदम तक।

डेटा संरचनाओं और एल्गोरिदम के क्षेत्र में, ये ऐसे विषय हैं जिन्हें नजरअंदाज नहीं किया जा सकता है। विशेष रूप से **गहराई-प्रथम खोज** (DFS), **चौड़ाई-प्रथम खोज** (BFS), और सबसे छोटे पथ की समस्या को हल करने के लिए **डिजक्स्ट्रा एल्गोरिदम** (Dijkstra's Algorithm) अक्सर प्रोग्रामिंग प्रतियोगिताओं और व्यावहारिक कार्यों में दिखाई देते हैं।

## 1. ट्री संरचना (Tree) की मूल बातें
ट्री संरचना एक डेटा संरचना है जो पदानुक्रमित संबंधों वाले डेटा का प्रतिनिधित्व करने के लिए उपयुक्त है। इसका उपयोग विभिन्न स्थितियों में किया जाता है, जैसे कि फ़ाइल सिस्टम, संगठन चार्ट और HTML के DOM ट्री में।

ट्री संरचना निम्नलिखित तत्वों से बनी होती है:
- **नोड** (Node): वह तत्व जो डेटा रखता है
- **एज** (Edge): नोड्स को जोड़ने वाली रेखा
- **रूट नोड** (Root Node): ट्री के शीर्ष पर स्थित नोड। यह ऐसा नोड है जिसका कोई पैरेंट नहीं होता है।
- **लीफ नोड** (Leaf Node): वह नोड जिसका कोई चाइल्ड नहीं होता है।

```mermaid
graph TD
  Root --> NodeA
  Root --> NodeB
  NodeA --> Leaf1
  NodeA --> Leaf2
  NodeB --> Leaf3
```

ट्री संरचना में खोज के मूल आधार के रूप में, गहराई-प्रथम खोज (DFS) और चौड़ाई-प्रथम खोज (BFS) हैं।

## 2. गहराई-प्रथम खोज (DFS: Depth-First Search)
गहराई-प्रथम खोज एक एल्गोरिदम है जो किसी नोड से शुरू होता है, जहाँ तक संभव हो गहराई तक जाता है, और जब यह एक डेड-एंड पर पहुँच जाता है, तो यह पिछले नोड पर वापस आ जाता है और खोजना जारी रखता है। रिकर्सिव फ़ंक्शन का उपयोग करके, इसे बहुत ही सरलता से लागू किया जा सकता है। यह स्टैक (Stack) नामक डेटा संरचना का भी उपयोग कर सकता है।

### ट्री संरचना में DFS का Python कार्यान्वयन उदाहरण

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

# ट्री का निर्माण
root = TreeNode("Root")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("DFS Traversal:")
dfs_tree(root)
```

## 3. चौड़ाई-प्रथम खोज (BFS: Breadth-First Search)
चौड़ाई-प्रथम खोज एक एल्गोरिदम है जो रूट नोड से शुरू होता है, समान गहराई वाले सभी नोड्स की खोज करता है, और फिर अगली गहराई केেম गहराई के नोड्स पर आगे बढ़ता है। यह क्यू (Queue) नामक डेटा संरचना का उपयोग करता है। इसका उपयोग अक्सर सबसे छोटे पथ को खोजने के लिए किया जाता है।

### ट्री संरचना में BFS का Python कार्यान्वयन उदाहरण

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

## 4. ग्राफ संरचना (Graph) की मूल बातें

अनिर्देशित ट्री एक संयोजित और चक्र-रहित ग्राफ होता है। Rooted tree को निर्देशित ग्राफ के रूप में भी दिखाया जा सकता है, जिसमें किनारे parent से children की ओर जाते हैं और root को छोड़कर हर node का ठीक एक parent होता है। ग्राफ में vertices (nodes) और उन्हें जोड़ने वाले edges होते हैं।

ग्राफ के निम्नलिखित प्रकार होते हैं:
- **अप्रत्यक्ष ग्राफ** (Undirected Graph): ऐसा ग्राफ जिसमें एजेज की कोई दिशा नहीं होती है
- **निर्देशित ग्राफ** (Directed Graph): ऐसा ग्राफ जिसमें एजेज की दिशा होती है
- **वेटेड ग्राफ** (Weighted Graph): ऐसा ग्राफ जिसमें एजेज का वजन (लागत) निर्धारित होता है

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

सामान्य ग्राफ में cycles हो सकते हैं, इसलिए DFS और BFS को बार-बार घूमने से बचने के लिए `visited` जैसे set में देखे गए nodes दर्ज करने चाहिए। ट्री के उदाहरण मानते हैं कि input में cycle नहीं है।

## 5. डिजक्स्ट्रा एल्गोरिदम (Dijkstra's Algorithm)
डिजक्स्ट्रा एल्गोरिदम एक वेटेड ग्राफ में, किसी दिए गए प्रारंभिक बिंदु से अन्य सभी शीर्षों तक के सबसे छोटे पथ को खोजने के लिए एक एल्गोरिदम है। हालाँकि, एजेज का वजन गैर-नकारात्मक (0 या अधिक) होना चाहिए।

एल्गोरिदम के नाम से जुड़े गणितज्ञ के बारे में: [एड्सखर डाइक्स्ट्रा](https://kenji.blog/hi/p/biography-edsger-dijkstra/).

Priority queue बार-बार न्यूनतम दूरी वाला node चुनने को तेज़ करती है। $(u,v)$ वजन $w(u,v)$ वाली edge को देखते समय relaxation अस्थायी दूरी को $d(v) = \min(d(v), d(u) + w(u,v))$ से अपडेट करता है। न्यूनतम दूरियाँ तय होने पर, पहुँच योग्य vertex से निकलने वाली हर edge के लिए $d(v) \le d(u) + w(u,v)$ होता है।

### डिजक्स्ट्रा एल्गोरिदम का Python कार्यान्वयन उदाहरण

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

## 6. एल्गोरिदम की तुलना और चयन

DFS गहराई में खोजता है और traversal तथा backtracking के लिए उपयोगी है; BFS स्तर-दर-स्तर खोजता है और बिना भार वाले ग्राफ में न्यूनतम किनारों वाला मार्ग देता है; Dijkstra गैर-ऋणात्मक edge weights पर shortest paths निकालता है। Adjacency list में DFS और BFS की समय जटिलता O(V + E), जबकि सरल ग्राफ में binary heap वाला Dijkstra O((V + E) log V) लेता है।

## 7. निष्कर्ष

ट्री और ग्राफ पदानुक्रमित संबंधों तथा नेटवर्क को दर्शाते हैं। समस्या के अनुसार traversal चुनना और edge weights जैसी शर्तों की जाँच करना बड़े अनुप्रयोगों के लिए उपयोगी आधार देता है।

संदर्भ: Python दस्तावेज़ में [deque](https://docs.python.org/3/library/collections.html#collections.deque) और [heapq priority queues](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes)।

विस्तृत परिचय के लिए संबंधित [सर्च एल्गोरिदम](https://kenji.blog/hi/p/search-algorithms-linear-binary-hash-table-principles/) मार्गदर्शिका देखें।

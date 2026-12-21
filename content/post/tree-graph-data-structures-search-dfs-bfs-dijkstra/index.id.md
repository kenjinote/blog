---
title: "Pencarian Struktur Pohon dan Struktur Graf (DFS, BFS, Algoritma Dijkstra)"
description: "Struktur pohon dan struktur graf yang merepresentasikan hubungan data yang kompleks. Penjelasan mendalam dari Pencarian Mendalam Pertama (DFS), Pencarian Melebar Pertama (BFS) hingga masalah jalur terpendek (Algoritma Dijkstra)."
slug: "tree-graph-data-structures-search-dfs-bfs-dijkstra"
date: 2026-09-22T03:00:00+09:00
image: "eyecatch.jpg"
categories: ["computer-science"]
tags: ["algorithms", "graph", "tree", "dfs", "bfs", "dijkstra"]
---

# Tentang Pencarian Struktur Pohon dan Struktur Graf

## Pendahuluan
Dalam artikel ini, kami akan menjelaskan secara detail tentang **struktur pohon** (Tree) dan **struktur graf** (Graph), yang merupakan struktur data yang memainkan peran sangat penting dalam ilmu komputer, mulai dari konsep dasar hingga algoritma pencarian.

Dalam bidang struktur data dan algoritma, ini adalah tema yang tidak dapat dihindari. Khususnya **pencarian mendalam pertama** (DFS), **pencarian melebar pertama** (BFS), dan **algoritma Dijkstra** (Dijkstra's Algorithm) untuk memecahkan masalah jalur terpendek sering muncul dalam kontes pemrograman dan praktik di lapangan.


## 1. Dasar-dasar Struktur Pohon (Tree)
Struktur pohon adalah struktur data yang cocok untuk merepresentasikan data yang memiliki hubungan hierarkis. Ini digunakan dalam berbagai situasi seperti sistem file, bagan organisasi, dan pohon DOM HTML.

Struktur pohon terdiri dari elemen-elemen berikut:
- **Simpul** (Node): Elemen yang menyimpan data
- **Sisi** (Edge): Garis yang menghubungkan antar simpul
- **Simpul Akar** (Root Node): Simpul yang berada di bagian paling atas dari pohon. Ini adalah simpul yang tidak memiliki induk.
- **Simpul Daun** (Leaf Node): Ini adalah simpul yang tidak memiliki anak.

```mermaid
graph TD
  Akar --> SimpulA
  Akar --> SimpulB
  SimpulA --> Daun1
  SimpulA --> Daun2
  SimpulB --> Daun3
```

Sebagai dasar pencarian dalam struktur pohon, terdapat pencarian mendalam pertama (DFS) dan pencarian melebar pertama (BFS).

## 2. Pencarian Mendalam Pertama (DFS: Depth-First Search)
Pencarian mendalam pertama adalah algoritma yang dimulai dari suatu simpul, bergerak sedalam mungkin, dan ketika mencapai jalan buntu, ia akan kembali ke simpul sebelumnya dan melanjutkan pencarian. Dengan menggunakan fungsi rekursif, ini dapat diimplementasikan dengan sangat sederhana. Terkadang ini juga memanfaatkan struktur data yang disebut tumpukan (Stack).

### Contoh Implementasi Python dari DFS pada Struktur Pohon

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.children = []

def dfs_tree(node):
    if node is None:
        return
    print(f"Mengunjungi {node.value}")
    for child in node.children:
        dfs_tree(child)

# Membangun pohon
root = TreeNode("Akar")
node_a = TreeNode("A")
node_b = TreeNode("B")
root.children.extend([node_a, node_b])
node_a.children.extend([TreeNode("C"), TreeNode("D")])

print("Penelusuran DFS:")
dfs_tree(root)
```

## 3. Pencarian Melebar Pertama (BFS: Breadth-First Search)
Pencarian melebar pertama adalah algoritma yang dimulai dari simpul akar, menjelajahi semua simpul pada kedalaman yang sama sebelum melanjutkan ke simpul pada kedalaman berikutnya. Ini memanfaatkan struktur data yang disebut antrean (Queue). Ini sering digunakan saat mencari jalur terpendek dan sebagainya.

### Contoh Implementasi Python dari BFS pada Struktur Pohon

```python
from collections import deque

def bfs_tree(root):
    if root is None:
        return
    queue = deque([root])
    while queue:
        current = queue.popleft()
        print(f"Mengunjungi {current.value}")
        for child in current.children:
            queue.append(child)

print("Penelusuran BFS:")
bfs_tree(root)
```

## 4. Dasar-dasar Struktur Graf (Graph)

Pohon tak berarah adalah graf terhubung tanpa siklus. Pohon berakar juga dapat direpresentasikan sebagai graf berarah dengan sisi dari induk ke anak dan tepat satu induk untuk setiap simpul selain akar. Graf terdiri atas simpul (vertex) dan sisi yang menghubungkannya.

Terdapat jenis-jenis graf berikut:
- **Graf Tak Berarah** (Undirected Graph): Graf yang sisi-sisinya tidak memiliki arah
- **Graf Berarah** (Directed Graph): Graf yang sisi-sisinya memiliki arah
- **Graf Berbobot** (Weighted Graph): Graf yang sisi-sisinya memiliki bobot (biaya)

```mermaid
graph LR
  A -- "5" --> B
  A -- "2" --> C
  B -- "1" --> D
  C -- "8" --> D
  C -- "4" --> E
  D -- "3" --> E
```

Graf umum dapat memiliki siklus, jadi DFS dan BFS perlu mencatat simpul yang sudah dikunjungi, misalnya dalam set `visited`, agar tidak mengunjunginya berulang kali tanpa akhir. Contoh pohon mengasumsikan masukan tanpa siklus.

## 5. Algoritma Dijkstra (Dijkstra's Algorithm)
Algoritma Dijkstra adalah algoritma untuk mencari jalur terpendek dari suatu titik awal ke semua titik (simpul) lainnya dalam graf berbobot. Namun, bobot dari sisi harus non-negatif (0 atau lebih).

Baca juga biografi [Edsger Dijkstra](https://kenji.blog/id/p/biography-edsger-dijkstra/).

Antrean prioritas mempercepat pemilihan berulang. Saat memproses sisi $(u,v)$ berbobot $w(u,v)$, relaksasi memperbarui jarak sementara dengan $d(v) = \min(d(v), d(u) + w(u,v))$. Setelah jarak terpendek ditetapkan, setiap sisi dari simpul yang dapat dicapai memenuhi $d(v) \le d(u) + w(u,v)$.

### Contoh Implementasi Python dari Algoritma Dijkstra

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

## 6. Perbandingan dan pemilihan algoritma

DFS menelusuri kedalaman terlebih dahulu dan berguna untuk traversal serta backtracking; BFS menelusuri per lapisan dan menemukan jalur dengan jumlah sisi minimum pada graf tanpa bobot; Dijkstra mencari jalur terpendek jika bobot sisi tidak negatif. Dengan daftar ketetanggaan, DFS dan BFS berbiaya O(V + E); Dijkstra dengan heap biner berbiaya O((V + E) log V) pada graf sederhana.

## 7. Penutup

Pohon dan graf memodelkan hubungan hierarkis serta jaringan. Memilih traversal sesuai masalah dan memeriksa asumsi seperti bobot sisi menjadi dasar yang berguna untuk aplikasi yang lebih besar.

Referensi: dokumentasi Python untuk [deque](https://docs.python.org/3/library/collections.html#collections.deque) dan [antrean prioritas heapq](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes).

Untuk pengantar yang lebih luas, lihat panduan terkait tentang [algoritma pencarian](https://kenji.blog/id/p/search-algorithms-linear-binary-hash-table-principles/).

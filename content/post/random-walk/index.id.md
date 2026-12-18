---
title: "Jalan Acak: Matematika Difusi dan Gerak Brown"
description: "Penjelasan lengkap tentang jalan acak, difusi, gerak Brown, teorema kekambuhan Pólya, dan penerapannya dalam keuangan."
slug: "random-walk"
date: "2026-09-20T15:30:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["Jalan Acak", "Teori Probabilitas", "Persamaan Difusi", "Gerak Brown", "Python"]
---

# Pendahuluan: apa itu [jalan acak](https://kenji.blog/id/p/random-walk/)?

Jalan acak adalah konsep matematika untuk gerakan yang posisi berikutnya ditentukan secara acak, atau menurut probabilitas. Konsep ini kadang disebut “langkah pemabuk” karena menyerupai orang mabuk yang terhuyung ke kiri dan ke kanan. Gerakannya tampak kacau, tetapi setelah banyak langkah, pola matematika yang teratur dan menarik mulai muncul.

Artikel ini berangkat dari jalan acak satu dimensi yang paling sederhana, lalu menjelaskan hubungannya dengan difusi dan gerak Brown dalam fisika serta sifatnya pada dimensi yang lebih tinggi. Konsep ini juga berguna dalam matematika keuangan dan ilmu komputer.

## Latar belakang sejarah: pertanyaan Karl Pearson

Istilah “random walk” dikenal luas setelah ahli statistik matematika Inggris Karl Pearson mengajukan pertanyaan di jurnal *Nature* pada 1905:

> “Seseorang berangkat dari titik O, berjalan lurus sejauh l, lalu berbelok ke arah mana pun dan berjalan sejauh l lagi. Jika proses ini diulang n kali, berapa probabilitas ia berada pada jarak antara r dan r + dr dari titik awal O?”

Lord Rayleigh menjawab bahwa persoalan ini setara dengan penjumlahan beberapa gelombang bunyi beramplitudo sama dan fase acak, topik yang pernah ia kaji dalam akustika. Jawaban tersebut membantu memperkenalkan teori jalan acak kepada kalangan ilmiah.

## Formulasi matematika jalan acak satu dimensi

### Definisi gerakan probabilistik

Bayangkan partikel di titik asal $x=0$ pada garis bilangan. Pada setiap satuan waktu, partikel bergerak $+1$ ke kanan dengan probabilitas $p$ atau $-1$ ke kiri dengan probabilitas $q=1-p$. Kita membahas jalan acak simetris, yaitu $p=q=1/2$.

Perpindahan pada langkah ke-$i$ adalah variabel acak $X_i$:

$$
X_i = \begin{cases}
+1 & (\text{dengan probabilitas } 1/2) \\
-1 & (\text{dengan probabilitas } 1/2)
\end{cases}
$$

Posisi $S_n$ setelah $n$ langkah merupakan jumlah semua perpindahan:

$$
S_n = X_1 + X_2 + \dots + X_n = \sum_{i=1}^n X_i
$$

```mermaid
flowchart LR
    A["Posisi 0"] -->|"+1 (probabilitas 1/2)"| B["Posisi +1"]
    A -->|"-1 (probabilitas 1/2)"| C["Posisi -1"]
    B -->|"+1"| D["Posisi +2"]
    B -->|"-1"| A
    C -->|"+1"| A
    C -->|"-1"| E["Posisi -2"]
```

### Probabilitas mencapai posisi dan distribusi binomial

Dari $n$ langkah, misalkan partikel bergerak ke kanan sebanyak $k$ kali dan ke kiri sebanyak $n-k$ kali. Posisi akhirnya adalah:

$$
S_n = k \times (+1) + (n-k) \times (-1) = 2k-n
$$

Agar mencapai posisi $m$, harus berlaku $m=2k-n$, sehingga diperlukan $k=(n+m)/2$ langkah ke kanan. Probabilitasnya:

$$
P(S_n=m)=\binom{n}{\frac{n+m}{2}}\left(\frac{1}{2}\right)^n
$$

Jika $n$ dan $m$ berbeda paritasnya, probabilitas ini bernilai $0$.

## Nilai harapan dan varians: seberapa jauh sebarannya?

Pertama, hitung nilai harapan $E[X_i]$ dan varians $V(X_i)$ untuk satu langkah:

$$
E[X_i]=(+1)\times\frac{1}{2}+(-1)\times\frac{1}{2}=0
$$

$$
V(X_i)=E[X_i^2]-(E[X_i])^2=(1)^2\times\frac{1}{2}+(-1)^2\times\frac{1}{2}-0=1
$$

Karena setiap langkah saling bebas, setelah $n$ langkah diperoleh:

$$
E[S_n]=\sum_{i=1}^n E[X_i]=0
$$

$$
V(S_n)=\sum_{i=1}^n V(X_i)=n
$$

Nilai harapan $0$ berarti bahwa secara rata-rata partikel tetap di titik asal. Namun, varians bertambah sebanding dengan $n$, sehingga simpangan bakunya $\sqrt{n}$. Jadi, meskipun waktu bertambah seperti $n$, jarak tipikal hanya bertambah seperti $\sqrt{n}$.

## Aproksimasi Stirling dan [teorema limit pusat](https://kenji.blog/id/p/central-limit-theorem/): menuju distribusi Gaussian

Untuk $n$ yang sangat besar, menghitung distribusi binomial secara langsung menjadi sulit. Aproksimasi Stirling untuk faktorial, $n!\approx\sqrt{2\pi n}(n/e)^n$, menunjukkan bahwa distribusi diskret mendekati distribusi normal atau Gaussian yang kontinu.

Jika posisi $x$ dianggap sebagai variabel kontinu dan variansnya $n$, fungsi kepadatan probabilitasnya mendekati:

$$
f(x,n)\approx\frac{1}{\sqrt{2\pi n}}\exp\left(-\frac{x^2}{2n}\right)
$$

Secara tepat, teorema limit pusat membahas konvergensi setelah pemusatan dan penskalaan. Rumus di atas mendekati fungsi kepadatan jumlah $S_n$ yang belum distandardisasi dan memiliki varians $n$.

Ini menggambarkan teorema limit pusat: jumlah variabel acak independen yang berdistribusi sama mendekati distribusi normal ketika jumlahnya bertambah.

## Menurunkan persamaan difusi: dari diskret ke kontinu

Jalan acak menggambarkan gerak partikel pada skala mikroskopis. Dalam limit kontinu, perilaku makroskopisnya dapat dinyatakan dengan **persamaan difusi**.

Bagi ruang menjadi interval kecil $\Delta x$ dan waktu menjadi interval kecil $\Delta t$. Misalkan $P(x,t)$ adalah probabilitas partikel berada di posisi $x$ pada waktu $t$. Agar berada di $x$ pada $t+\Delta t$, partikel harus datang dari $x-\Delta x$ atau $x+\Delta x$:

$$
P(x,t+\Delta t)=\frac{1}{2}P(x-\Delta x,t)+\frac{1}{2}P(x+\Delta x,t)
$$

Kurangi kedua sisi dengan $P(x,t)$:

$$
P(x,t+\Delta t)-P(x,t)=\frac{1}{2}\left[P(x-\Delta x,t)-2P(x,t)+P(x+\Delta x,t)\right]
$$

Bagi dengan $\Delta t$, lalu kalikan ruas kanan dengan $(\Delta x)^2/(\Delta x)^2$:

$$
\frac{P(x,t+\Delta t)-P(x,t)}{\Delta t}=\frac{(\Delta x)^2}{2\Delta t}\frac{P(x-\Delta x,t)-2P(x,t)+P(x+\Delta x,t)}{(\Delta x)^2}
$$

Ambil limit $\Delta x\to0$ dan $\Delta t\to0$. Jika $D=\lim (\Delta x)^2/(2\Delta t)$ menjadi konstanta hingga, yaitu koefisien difusi, kita memperoleh:

$$
\frac{\partial P}{\partial t}=D\frac{\partial^2P}{\partial x^2}
$$

Inilah **persamaan difusi**, yang bentuknya sama dengan persamaan hantaran panas. Gerak acak pada skala kecil menghasilkan penyebaran kontinu pada skala besar.

```mermaid
stateDiagram-v2
    direction LR
    state "Sudut pandang mikroskopis" as Micro {
        [*] --> RandomWalk
        RandomWalk --> DiscreteSteps
    }
    state "Sudut pandang makroskopis" as Macro {
        [*] --> DiffusionEquation
        DiffusionEquation --> ContinuousSpread
    }
    Micro --> Macro : "Limit kontinu (Δx, Δt → 0)"
```

## Gerak Brown dan proses Wiener: kontribusi Einstein

Limit kontinu dari jalan acak disebut **gerak Brown**. Pada 1827, ahli botani Robert Brown mengamati partikel serbuk sari yang tersuspensi dalam air bergerak tak beraturan. Pada 1905, Albert Einstein menjelaskan fenomena ini secara matematis sebagai akibat tumbukan acak molekul air dengan partikel. Dari persamaan difusi, ia memperoleh hubungan perpindahan kuadrat rata-rata dengan waktu, $\langle x^2\rangle=2Dt$.

Formulasi matematis yang ketat untuk gerak Brown disebut **proses Wiener** $W(t)$. Sifatnya:

1. $W(0)=0$.
2. Pertambahan $W(t)-W(s)$ berdistribusi normal $\mathcal{N}(0,t-s)$.
3. Pertambahan pada interval yang tidak tumpang tindih saling independen.
4. Lintasannya kontinu dengan probabilitas $1$, tetapi tidak terdiferensialkan di titik mana pun.

## Perluasan ke dimensi lebih tinggi: teorema kekambuhan Pólya

Saat ruang diperluas ke bidang 2D atau ruang 3D, berlaku hasil menarik yang dibuktikan George Pólya pada 1921, yaitu **teorema kekambuhan Pólya**.

Pada kisi tak berhingga, probabilitas jalan acak kembali ke titik awal bergantung pada dimensinya:


Pada jalan acak simetris dengan langkah ke tetangga terdekat di kisi $\mathbb{Z}^d$, setiap satu dari $2d$ titik tetangga dipilih dengan probabilitas yang sama. Probabilitas kembali bergantung pada dimensinya:
- **1D dan 2D:** probabilitas kembali adalah $1$; dengan waktu tak terbatas, jalan kembali ke asal dengan probabilitas satu.
- **3D atau lebih:** probabilitasnya kurang dari $1$; untuk 3D nilainya sekitar $0.3405$. Ada peluang positif untuk tidak pernah kembali.

Shizuo Kakutani dikaitkan dengan lelucon terkenal berikut:

> “Orang mabuk akan menemukan jalan pulang, tetapi burung mabuk bisa tersesat selamanya.”

Orang yang berjalan di permukaan (2D) pada akhirnya kembali, sedangkan burung yang terbang di ruang 3D mungkin tidak kembali ke titik asal.

```mermaid
flowchart TD
    Start["Mulai dari titik asal"] --> Dim12{"1D atau 2D?"}
    Dim12 -- "Ya" --> Ret12["Kembali dengan probabilitas 1 (rekuren)"]
    Dim12 -- "Tidak (3D atau lebih)" --> Ret3["Probabilitas < 1 (transien)"]
```

## Penerapan dalam keuangan: gerak Brown geometrik dan Black–Scholes

Teori jalan acak juga digunakan dalam keuangan. Menurut hipotesis pasar efisien, perubahan harga saham sering dimodelkan sebagai jalan acak.

Harga saham $S_t$ dapat dimodelkan sebagai **gerak Brown geometrik** dengan distribusi lognormal agar nilainya tidak negatif:

$$
dS_t=\mu S_t\,dt+\sigma S_t\,dW_t
$$

Di sini $\mu$ adalah drift atau imbal hasil harapan, $\sigma$ adalah volatilitas, dan $W_t$ adalah proses Wiener. Model ini menjadi dasar persamaan **Black–Scholes** untuk menghitung nilai wajar opsi dan merupakan landasan keuangan modern.

## Simulasi [jalan acak](https://kenji.blog/id/p/random-walk/) dengan Python

Menjalankan program dan melihat hasilnya membantu memperjelas teori. Berikut simulasi jalan acak 2D dengan Python:

```python
import numpy as np
import matplotlib.pyplot as plt

def simulate_random_walk_2d(steps):
    """
    Function to simulate a 2-dimensional random walk
    """
    # Movement vectors for 4 directions (up, down, left, right)
    directions = np.array([[1, 0], [-1, 0], [0, 1], [0, -1]])
    # Randomly select indices from 0 to 3 at each step
    random_steps = np.random.randint(0, 4, size=steps)
    movements = directions[random_steps]
    # Calculate the trajectory by taking the cumulative sum (starting from origin [0,0])
    path = np.vstack([[0, 0], np.cumsum(movements, axis=0)])
    return path

# Simulation of 50000 steps
steps = 50000
path = simulate_random_walk_2d(steps)

# Plot settings
plt.figure(figsize=(10, 10))
plt.plot(path[:, 0], path[:, 1], alpha=0.6, color='royalblue', linewidth=0.5)
plt.scatter(0, 0, color='red', marker='x', s=150, label='Start', zorder=5)
plt.scatter(path[-1, 0], path[-1, 1], color='darkorange', marker='o', s=100, label='End', zorder=5)
plt.title(f"2D Random Walk ({steps} steps)", fontsize=16)
plt.xlabel("X axis", fontsize=12)
plt.ylabel("Y axis", fontsize=12)
plt.legend(fontsize=12)
plt.grid(True, linestyle='--', alpha=0.7)
plt.axis('equal')
plt.show()
```

Hasilnya adalah lintasan yang bergerak acak di bidang. Walaupun setiap langkah tidak teratur, pola penyebaran keseluruhannya dapat diamati.

## Kesimpulan

Kita telah membahas jalan acak dari dasar, pendekatan distribusi Gaussian melalui teorema limit pusat, penurunan persamaan difusi, penjelasan Einstein tentang gerak Brown, teorema Pólya, dan penerapan dalam keuangan.

Pengulangan aturan acak yang sederhana dapat menghasilkan hukum universal seperti distribusi normal dan persamaan diferensial. Itulah salah satu hal paling menarik dalam matematika dan fisika; jalan acak akan terus menjadi alat untuk memahami berbagai fenomena.

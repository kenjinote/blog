---
title: "Game of Life Conway: Cellular Automaton Tempat Kompleksitas Seperti Kehidupan Muncul dari Aturan Sederhana"
description: "\"Game of Life Conway\" adalah cellular automaton luar biasa yang menghasilkan perilaku kompleks seperti kehidupan hanya dari empat aturan sederhana. Artikel ini mengeksplorasi secara mendalam latar belakang matematika, aturan terperinci, pola terkenal, dan contoh implementasinya."
slug: "conways-game-of-life"
date: 2026-09-15T10:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "computer-science"]
tags:
  - "Game of Life Conway"
  - "Cellular Automata"
  - "Simulasi"
  - "Kemunculan"
  - "Python"
---

## 1. Apa itu Game of Life Conway?

Game of Life Conway adalah automata seluler yang dirancang oleh matematikawan Inggris John Horton Conway. Martin Gardner memperkenalkannya kepada khalayak luas melalui *Scientific American* edisi Oktober 1970. Setelah keadaan awal ditetapkan, generasi berjalan mengikuti aturan tanpa masukan pemain.

Daya tarik terbesar dari sistem ini terletak pada fakta bahwa **perilaku tidak terduga dan kompleks seperti kehidupan (kemunculan) dihasilkan dari aturan deterministik yang sangat sederhana**.

## 2. Aturan Game of Life

Game of Life berlangsung pada kisi dua dimensi yang tak terbatas. Setiap posisi pada kisi merupakan sel, yang berada dalam keadaan hidup atau mati.
Keadaan setiap sel pada generasi berikutnya ditentukan oleh keadaan delapan sel tetangganya (lingkungan Moore).

Hanya ada empat aturan:

1. **Kelahiran** (Reproduction):
   Setiap sel mati dengan tepat tiga tetangga hidup menjadi sel hidup di generasi berikutnya.
2. **Kelangsungan Hidup** (Survival):
   Setiap sel hidup dengan dua atau tiga tetangga hidup bertahan ke generasi berikutnya.
3. **Kekurangan Populasi** (Underpopulation):
   Setiap sel hidup dengan kurang dari dua tetangga hidup mati di generasi berikutnya, seolah-olah disebabkan oleh kekurangan populasi.
4. **Kelebihan Populasi** (Overpopulation):
   Setiap sel hidup dengan lebih dari tiga tetangga hidup mati di generasi berikutnya, seolah-olah karena kelebihan populasi.

Mengekspresikan ini secara matematis, biarkan keadaan sel $(x, y)$ pada waktu $t$ menjadi $S_{t}(x, y) \in \{0, 1\}$, dan jumlah tetangga yang hidup menjadi $N$.

Semua sel diperbarui secara bersamaan dan hanya menggunakan keadaan generasi sebelumnya.

$$
N = \sum_{i=-1}^{1} \sum_{j=-1}^{1} S_{t}(x+i, y+j) - S_{t}(x, y)
$$

Fungsi transisi keadaan $f$ didefinisikan sebagai berikut:

$$
S_{t+1}(x, y) = 
\begin{cases} 
1 & \text{if } S_{t}(x, y) = 0 \text{ and } N = 3 \\
1 & \text{if } S_{t}(x, y) = 1 \text{ and } (N = 2 \text{ or } N = 3) \\
0 & \text{otherwise}
\end{cases}
$$

Bagan alur untuk aturan ini adalah sebagai berikut:

```mermaid
flowchart TD
    A["Sel Hidup"] -->|"2 hingga 3 tetangga hidup"| B["Bertahan Hidup (Hidup)"]
    A -->|"1 atau kurang, atau 4 atau lebih tetangga hidup"| C["Mati karena kekurangan atau kelebihan populasi (Mati)"]
    D["Sel Mati"] -->|"Tepat 3 tetangga hidup"| E["Kelahiran (Hidup)"]
    D -->|"Jika tidak"| F["Tetap mati (Mati)"]
```

## 3. Pola Terkenal

Meskipun aturannya sederhana, berbagai pola ada di Game of Life. Mereka terutama diklasifikasikan ke dalam kategori berikut.

### 3.1 Kehidupan Diam (Still Lifes)
Pola yang keadaannya tidak berubah sama sekali seiring berjalannya generasi.
- **Blok** (Block): 2x2 sel hidup.
- **Sarang Lebah** (Beehive): Segi enam yang terdiri dari 6 sel.

### 3.2 Osilator (Oscillators)
Pola yang kembali ke keadaan aslinya dalam periode waktu yang tetap.
- **Blinker**: 3 sel hidup tersusun dalam garis lurus, beralih secara vertikal dan horizontal dengan periode 2.
- **Pulsar**: Pola besar yang berubah dengan periode 3.

### 3.3 Pesawat Luar Angkasa (Spaceships)
Pola yang bergerak melintasi ruang angkasa sambil mempertahankan bentuknya.
- **Glider**: Terdiri dari 5 sel, bergerak secara diagonal, adalah pesawat luar angkasa yang paling terkenal. Ia juga dikenal sebagai simbol budaya peretas.

## 4. Signifikansi dalam Ilmu Komputer: Kelengkapan Turing

Model standar Game of Life pada kisi tak terbatas bersifat Turing-complete: pola yang sesuai dapat menyimulasikan komputasi universal. Papan berukuran tetap yang terbatas hanya memiliki sejumlah keadaan terbatas dan tidak universal dengan sendirinya.

Telah dibuktikan secara matematis bahwa operasi logis dapat dilakukan dengan menggunakan glider sebagai sinyal dan menempatkan kehidupan diam sebagai sirkuit logika (gerbang AND, gerbang OR, gerbang NOT, dll.).

## 5. Contoh Implementasi di Python

Game of Life juga sangat populer sebagai latihan pemrograman. Berikut adalah contoh implementasi sederhana menggunakan Python dan NumPy.

Teori di atas mengasumsikan kisi tak terbatas. Contoh berikut memakai papan terbatas 50 × 50 dengan kondisi batas toroidal: tepi atas terhubung ke bawah, dan tepi kiri terhubung ke kanan. Sel di seberang tepi dianggap bertetangga sehingga simulasinya berbeda dari model tak terbatas.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

def update(frameNum, img, grid, N):
    """Fungsi untuk menghitung dan memperbarui kisi untuk generasi berikutnya"""
    newGrid = grid.copy()
    for i in range(N):
        for j in range(N):
            # Hitung jumlah sel tetangga dengan kondisi batas toroidal
            total = int((grid[i, (j-1)%N] + grid[i, (j+1)%N] +
                         grid[(i-1)%N, j] + grid[(i+1)%N, j] +
                         grid[(i-1)%N, (j-1)%N] + grid[(i-1)%N, (j+1)%N] +
                         grid[(i+1)%N, (j-1)%N] + grid[(i+1)%N, (j+1)%N]))
            
            # Terapkan aturan Conway
            if grid[i, j] == 1:
                if (total < 2) or (total > 3):
                    newGrid[i, j] = 0
            else:
                if total == 3:
                    newGrid[i, j] = 1
                    
    # Perbarui data
    img.set_data(newGrid)
    grid[:] = newGrid[:]
    return img,

# Ukuran kisi
N = 50
# Hasilkan keadaan awal acak (probabilitas 20% untuk hidup)
grid = np.random.choice([0, 1], N*N, p=[0.8, 0.2]).reshape(N, N)

fig, ax = plt.subplots()
img = ax.imshow(grid, interpolation='nearest', cmap='gray_r')
ani = animation.FuncAnimation(fig, update, fargs=(img, grid, N),
                              frames=10, interval=200, save_count=50)
plt.show()
```

## Referensi

- [Pengenalan Martin Gardner di Scientific American (1970)](https://www.ibiblio.org/lifepatterns/october1970.html)
- [Rangkaian logika terverifikasi formal dalam Game of Life](https://arxiv.org/abs/2504.00263)
- [Dokumentasi NumPy `random.choice`](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html)
- [Dokumentasi Matplotlib `FuncAnimation`](https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html)

## 6. Kesimpulan

Game of Life Conway adalah salah satu contoh **kemunculan** (emergence) yang paling indah dan intuitif, tempat kompleksitas dihasilkan dari aturan sederhana. Berada di perbatasan matematika, ilmu komputer, fisika, dan biologi, model ini terus memberikan metafora yang kuat untuk pemahaman kita tentang konsep "kehidupan" dan "komputasi".

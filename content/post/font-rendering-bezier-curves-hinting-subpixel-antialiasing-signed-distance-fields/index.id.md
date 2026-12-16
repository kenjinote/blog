---
title: "Mengapa Teks Sangat Kecil Tetap Tajam dan Terbaca: Matematika Rendering Font, Kurva Bézier, VM Hinting, dan Subpixel Antialiasing"
description: "Kajian mendalam matematika dan rekayasa sistem di balik rendering font modern: polinomial basis Bernstein, geometri kurva Bézier kuadratik vs. kubik, algoritma subdivisi De Casteljau, topologi aturan lilitan tak-nol, integrasi luas trapesium analitik, mesin virtual hinting TrueType, filter FIR 5-tap ClearType, pencampuran alfa linier terkoreksi gamma, hingga Multi-Channel Signed Distance Fields (MSDF) dan shader Bézier GPU langsung (Slug)."
slug: "font-rendering-bezier-curves-hinting-subpixel-antialiasing-signed-distance-fields"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ilmu Komputer"
tags:
  - "Computer Graphics"
  - "Typography"
  - "Computational Geometry"
  - "Signal Processing"
  - "Computer Science"
math: true
draft: false
---

Bayangkan mengamati teks yang sedang Anda baca di layar saat ini menggunakan kaca pembesar berkekuatan tinggi. Pada ukuran teks standar $12\,\text{px}$ ($9\,\text{pt}$ pada monitor desktop konvensional $96\,\text{DPI}$), seluruh kotak karakter hanyalah papan catur diskrit mungil berukuran lebar $12$ piksel kali tinggi $12$ piksel—total hanya $144$ kotak pemancar cahaya mikroskopis.

Namun, di dalam kisi sempit $12 \times 12$ tersebut, sistem operasi Anda merender puluhan ribu glif rumit setiap detik secara *real-time*: mulai dari kanji «鬱» yang memiliki $29$ guratan, huruf kecil serif Latin «`g`» bertingkat dua, hingga huruf «`m`» dengan tiga batang vertikal (Stems) berjarak sama. Setiap batang vertikal mempertahankan ketebalan dan kepekatan yang seragam, garis-garis horizontal yang rapat tidak pernah menyatu menjadi gumpalan hitam maupun hilang tertelan celah antar-piksel (Dropout), dan lengkungan diagonal mengalir mulus tanpa gerigi tangga (Jaggies).

Perenderan font tidak menghapus batas sampling. Kisi piksel kecil tidak dapat mempertahankan semua detail; karena itu, bergantung pada font dan perender, desain huruf, hinting, perkiraan cakupan, dan antialiasing dipadukan untuk menyeimbangkan keterbacaan dengan kesetiaan bentuk. Jumlah goresan saja tidak menentukan keterbacaan.

Rendering font memadukan geometri komputasional, aturan pengisian kontur, hinting opsional, perkiraan cakupan piksel, antialiasing, dan komposisi warna. Metode GPU mencakup MSDF dan rendering outline vektor secara langsung. Detailnya bergantung pada font, sistem, dan rasterizer.

---

## 1. Dari Belenggu Font Bitmap ke Font Kontur Vektor Independen Resolusi

Sistem komputer generasi awal mengandalkan <strong>Font Bitmap</strong> yang menyimpan setiap glif sebagai matriks biner $M \in \{0, 1\}^{H \times W}$. Meskipun sangat tajam pada ukuran aslinya, font bitmap menderita <strong>ketergantungan resolusi</strong> yang fatal: pembesaran atau rotasi menghasilkan gerigi kasar, dan bitmap layar $72\,\text{DPI}$ tidak dapat digunakan pada printer laser $300\,\text{DPI}$ atau mesin cetak $2400\,\text{DPI}$.

Terobosan hadir melalui <strong>Font Kontur Vektor (Outline Fonts)</strong>: diawali oleh <strong>PostScript Type 1</strong> (1984) karya <strong>John Warnock</strong> dan <strong>Chuck Geschke</strong> di Adobe (berbasis kurva Bézier kubik), diikuti oleh <strong>TrueType</strong> (`.ttf`, 1991) dari Apple dan Microsoft (berbasis kurva Bézier kuadratik dan mesin virtual hinting berbasis tumpukan), hingga akhirnya disatukan pada tahun 1996 dalam standar <strong>OpenType</strong> (tabel `glyf` dan `CFF`/`CFF2`).

```mermaid
flowchart TD
    A["File font OpenType<br/>(.ttf atau .otf)"] --> B["① Pembentukan teks<br/>Unicode → ID glif<br/>dan posisi"]
    B --> C["② Ekstraksi dan skala kontur<br/>EM → kisi piksel"]
    C --> D["③ Hinting opsional<br/>Bergantung pada font dan perender"]
    D --> E["④ Rasterisasi kurva<br/>Pendekatan dan aturan isian"]
    E --> F["⑤ Cakupan piksel<br/>Skala abu-abu atau LCD"]
    F --> G["⑥ Komposisi warna<br/>Keluaran sesuai manajemen warna"]
```

---

## 2. Geometri Komputasional Font Kontur: Polinomial Bernstein dan Kurva Bézier

### Sifat Umum Basis Bernstein

Polinomial eksplisit dalam basis pangkat $y = a_3 x^3 + a_2 x^2 + a_1 x + a_0$ tidak mampu merepresentasikan garis singgung vertikal dan tidak stabil secara numerik saat dirotasi. Insinyur otomotif Prancis <strong>Paul de Casteljau</strong> (Citroën, 1959) dan <strong>Pierre Bézier</strong> (Renault, 1962) merumuskan kurva parametrik menggunakan <strong>polinomial basis Bernstein</strong> berderajat $n$ dengan $n+1$ titik kontrol $\mathbf{P}_0, \dots, \mathbf{P}_n \in \mathbb{R}^2$:

$$\mathbf{B}_n(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i, \qquad B_{i,n}(t) = \binom{n}{i} (1 - t)^{n - i} t^i, \qquad t \in [0, 1]$$

1. <strong>Non-negativitas, Partisi Satu, dan Sifat Selubung Konveks (Convex Hull Property)</strong>:
   Untuk setiap $t \in [0, 1]$ berlaku $B_{i,n}(t) \ge 0$, dan menurut teorema binomial jumlah seluruh fungsi basis selalu identik dengan $1$:
   $$\sum_{i=0}^{n} B_{i,n}(t) = \bigl((1 - t) + t\bigr)^n = 1$$
   Sebagai kombinasi konveks, kurva $\mathbf{B}_n(t)$ berada di dalam <strong>selubung konveks (Convex Hull)</strong> titik-titik kontrolnya. Batas titik kontrol dapat membantu menyingkirkan sebagian kurva; biaya pemeriksaan bergantung pada derajat kurva dan implementasi.
2. <strong>Invariansi Afin</strong>:
   Untuk sembarang transformasi afin $\Phi(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$, berlaku $\Phi(\mathbf{B}_n(t)) = \sum B_{i,n}(t)\,\Phi(\mathbf{P}_i)$: cukup mentransformasikan titik-titik kontrolnya saja.
3. <strong>Interpolasi Titik Ujung dan Kendali Garis Singgung</strong>:
   $\mathbf{B}_n(0) = \mathbf{P}_0$, $\mathbf{B}_n(1) = \mathbf{P}_n$, dengan vektor turunan di ujung $\mathbf{B}_n'(0) = n(\mathbf{P}_1 - \mathbf{P}_0)$ dan $\mathbf{B}_n'(1) = n(\mathbf{P}_n - \mathbf{P}_{n-1})$.
4. <strong>Sifat Pengurangan Variasi (Variation Diminishing Property)</strong>:
   Tidak ada garis lurus yang memotong kurva Bézier lebih banyak daripada jumlah potongannya terhadap poligon kontrol.

---

### Kurva Bézier Kuadratik ($n=2$, TrueType) vs. Kubik ($n=3$, OpenType CFF)

- <strong>Kurva Bézier Kuadratik ($n=2$, tabel `glyf` TrueType)</strong>:
  $$\mathbf{B}_2(t) = (1-t)^2 \mathbf{P}_0 + 2(1-t)t \mathbf{P}_1 + t^2 \mathbf{P}_2$$
Dalam format TrueType `glyf`, titik tengah dari dua titik kontrol off-curve yang berurutan diperlakukan sebagai titik on-curve implisit. Koordinatnya tidak perlu disimpan secara terpisah; penghematan ukuran sebenarnya bergantung pada font dan pengodeannya.
- <strong>Kurva Bézier Kubik ($n=3$, PostScript / tabel `CFF` OpenType)</strong>:
  $$\mathbf{B}_3(t) = (1-t)^3 \mathbf{P}_0 + 3(1-t)^2 t \mathbf{P}_1 + 3(1-t)t^2 \mathbf{P}_2 + t^3 \mathbf{P}_3$$
  Karena turunan kedua kurva kuadratik bernilai konstan ($\mathbf{B}_2''(t) = \text{const}$), satu segmen kuadratik tidak pernah bisa memuat <strong>titik belok (Inflection Point)</strong> seperti tulang punggung huruf «`S`». Kurva kubik memiliki turunan kedua yang linier terhadap $t$, sehingga mampu merepresentasikan titik belok dalam satu segmen dan mengatur kelengkungan $G^2$ secara independen di kedua ujungnya.

| Karakteristik | Bézier Kuadratik ($n=2$, TrueType `glyf`) | Bézier Kubik ($n=3$, OpenType `CFF`) |
| :--- | :--- | :--- |
| <strong>Persamaan Parametrik $\mathbf{B}(t)$</strong> | $(1-t)^2\mathbf{P}_0 + 2(1-t)t\mathbf{P}_1 + t^2\mathbf{P}_2$ | $(1-t)^3\mathbf{P}_0 + 3(1-t)^2t\mathbf{P}_1 + 3(1-t)t^2\mathbf{P}_2 + t^3\mathbf{P}_3$ |
| <strong>Titik Belok per Segmen</strong> | $0$ (busur parabola, tanda kelengkungan tetap) | Hingga $2$ (merepresentasikan lengkungan «`S`» dalam 1 segmen) |
| <strong>Derajat Kebebasan (Garis Singgung Tetap)</strong> | $0$ ($\mathbf{P}_1$ terkunci di perpotongan garis singgung) | $2$ (panjang lengan mengatur jari-jari kelengkungan $G^2$) |
| <strong>Strategi Kompresi Biner</strong> | Titik tengah implisit $\mathbf{M} = \frac{1}{2}(\mathbf{P}_1 + \mathbf{P}_2)$ | Subrutin tumpukan CFF CharString dan pengkodean delta |

Melalui <strong>algoritma De Casteljau</strong> $\mathbf{P}_i^{(r)}(t) = (1-t)\mathbf{P}_i^{(r-1)}(t) + t\mathbf{P}_{i+1}^{(r-1)}(t)$ (pada aritmetika bilangan bulat untuk $t = \frac{1}{2}$, perataan dapat melibatkan pembulatan) serta <strong>rumus Wang (1985)</strong>

$$N = \left\lceil \sqrt{ \frac{n(n-1)}{8\tau} \max_{0 \le i \le n-2} \|\mathbf{P}_{i+2} - 2\mathbf{P}_{i+1} + \mathbf{P}_i\| } \right\rceil$$

kurva diratakan menjadi $N$ segmen garis lurus dalam batas toleransi $\tau$ tanpa *overhead* rekursi.

---

## 3. Rasterisasi Scanline: Aturan Bilangan Lilitan dan Integrasi Luas Trapesium

### Aturan Ganjil-Genap vs. Aturan Bilangan Lilitan Tak-Nol

Untuk menentukan area dalam dan ruang kosong kontur, dapat digunakan <strong>aturan ganjil-genap (Even-Odd Rule)</strong> atau <strong>aturan bilangan lilitan tak-nol (Non-Zero Winding Rule)</strong>. Aturan pertama melihat paritas jumlah persilangan; aturan kedua memperhitungkan arah persilangan. Perilakunya bergantung pada data font dan rasterizer, bukan hanya pada Variable Fonts.

$$w(P) = \frac{1}{2\pi} \oint_{\partial\Gamma} d\theta = \sum_{\text{crossings}} \operatorname{sgn}(\Delta y)$$

Menurut aturan lilitan tak-nol, area terisi jika $w(P) \ne 0$ dan kosong jika $w(P)=0$. Tanda lilitan bergantung pada konvensi arah kontur, sehingga tidak sebaiknya digeneralisasi untuk semua format font.

### Akumulasi cakupan sel melalui pemindaian baris

Sebagian rasterizer, seperti FreeType `ftgrays`, mengakumulasikan kontribusi segmen selama pemindaian baris untuk memperkirakan cakupan sel. Perhitungannya berlaku pada representasi geometri yang diproses dan dapat melibatkan pendekatan; jangan menyebutnya luas eksak kurva asli atau menganggap semua pustaka memakai algoritma yang sama. Kuantisasi cakupan bergantung pada format keluaran.

Rincian perhitungan dan kuantisasi berbeda antarimplementasi.

---

## 4. Hinting dan penyesuaian kontur ke kisi piksel

Pada ukuran kecil, batang yang serupa dapat tampak berbeda ketika posisinya terhadap kisi piksel berbeda. Hinting berupaya mengurangi variasi ini, tetapi hasilnya bergantung pada font, rasterizer, dan pengaturan.

Sebagian font TrueType berisi instruksi hinting yang dapat dijalankan oleh mesin virtual TrueType; tidak semua font memilikinya. Rasterizer juga dapat menggunakan hinting otomatis atau mengabaikan instruksi font. Jika dijalankan, instruksi tersebut menyesuaikan posisi titik outline untuk ukuran tertentu.

- <strong>Hinting bawaan</strong>: rasterizer dapat menjalankan instruksi TrueType yang ada di dalam font untuk menyesuaikan titik kontur pada ukuran tertentu.
- <strong>Hinting otomatis atau dinonaktifkan</strong>: pilihan yang tersedia berbeda menurut platform dan pengaturan; perilaku produk atau sistem tidak dapat diringkas menjadi satu kebijakan tetap.

---

## 5. Rendering subpiksel dan komposisi warna

Pada panel LCD dengan susunan garis vertikal RGB yang kompatibel, rendering subpiksel dapat memanfaatkan pemisahan horizontal subpiksel untuk penempatan teks yang tampak lebih presisi. Ini tidak melipatgandakan resolusi horizontal layar; dukungan dan hasil bergantung pada panel, sistem, dan rasterizer. Filter dapat mengurangi pinggiran warna. Sebagai contoh, filter LCD default FreeType menggunakan koefisien $[8,77,86,77,8]/256$, dan filter lain dapat dipilih.

Untuk sRGB, konversi tepat memakai fungsi transfer berbentuk bagian; $\gamma\approx2.2$ adalah pendekatan umum, bukan rumus eksak. Tampilan komposisi juga bergantung pada manajemen warna dan jalur keluaran.

---

## 6. Era GPU: SDF, MSDF (`msdfgen`), dan Shader Bézier Langsung (`Slug`)

```mermaid
flowchart TD
    subgraph CPU["Rasterisasi CPU (FreeType / DirectWrite)"]
        C1["Kurva Bézier + VM Hinting"] --> C2["Integrasi Trapesium + Filter FIR 5-Tap"]
        C2 --> C3["Cache Bitmap per Ukuran<br/>Keunggulan: Ketajaman terbaik pada 10–14px<br/>Batas: Buram atau hitung ulang saat zoom/rotasi 3D"]
    end
    subgraph MSDF["Medan Jarak GPU (Valve SDF / Chlumský MSDF)"]
        S1["Pemanggangan Offline Medan Jarak Bertanda"] --> S2["MSDF: Pewarnaan Tepi RGB untuk Menjaga Sudut Tajam"]
S2 --> S3["d = median(r, g, b), lalu penghalusan tepi<br/>Sudut lebih terjaga; kualitas bergantung pada resolusi"]
    end
    subgraph Slug["Shader GPU Bézier Langsung (Eric Lengyel 'Slug')"]
        G1["Titik Kontrol Bézier di Buffer GPU"] --> G2["Partisi Spasial ke Pita Horizontal & Vertikal"]
        G2 --> G3["Rendering vektor langsung<br/>Kualitas dan kinerja bergantung pada implementasi"]
    end
```

Untuk grafik 3D *real-time*, <strong>Chris Green (Valve, 2007)</strong> memperkenalkan <strong>Signed Distance Fields (SDF)</strong> yang menyimpan jarak Euklides bertanda $d(\mathbf{p})$ ke kontur terdekat. Agar sudut tajam tidak membulat saat diperbesar, <strong>Viktor Chlumský (2015)</strong> menciptakan <strong>MSDF (`msdfgen`)</strong> yang mengkodekan tepi-tepi sudut ke dalam tiga kanal RGB dan merekonstruksi sudut tajam di dalam *fragment shader* menggunakan nilai median:

$$d_{\text{MSDF}} = \operatorname{median}(r, g, b) = \max\Bigl(\min(r, g),\; \min\bigl(\max(r, g),\; b\bigr)\Bigr)$$

`Slug` karya Eric Lengyel merender outline vektor langsung di GPU tanpa atlas tekstur glif yang dipra-render. `Vello` adalah proyek perenderan 2D terpisah dengan implementasi CPU, GPU, dan komputasi GPU eksperimental. Arsitekturnya berbeda dan keduanya tidak menjamin hasil bebas artefak pada setiap skala, perspektif, atau beban kerja.
## Referensi
- [Microsoft OpenType: TrueType fundamentals](https://learn.microsoft.com/en-us/typography/opentype/spec/ttch01)
- [Microsoft: ClearType antialiasing and supported LCD layout](https://learn.microsoft.com/en-us/windows/win32/gdi/cleartype-antialiasing)
- [FreeType API: LCD subpixel rendering and filter weights](https://freetype.org/freetype2/docs/reference/ft2-lcd_rendering.html)
- [Chlumský, Sloup, and Šimeček: Improved Corners with Multi-Channel Signed Distance Fields (2018)](https://dcgi.fel.cvut.cz/en/publications/2018/sloup-cgf-msdf/)
- [Lengyel: GPU-Centered Font Rendering Directly from Glyph Outlines (JCGT, 2017)](https://jcgt.org/published/0006/02/02/)
- [Lengyel: A Decade of Slug (2026)](https://terathon.com/blog/decade-slug.html)
- [Vello renderer architecture](https://github.com/linebender/vello/blob/main/ARCHITECTURE.md)

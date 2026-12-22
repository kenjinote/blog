---
title: "Penjumlahan Ramanujan dan Makna Terregularisasi dari 1+2+3+…=-1/12"
description: "Jumlah biasa bilangan bulat positif divergen, sedangkan kelanjutan analitik menghasilkan ζ(-1)=-1/12. Artikel ini membedakan penjumlahan Ramanujan dari regularisasi zeta serta menjelaskan penjumlahan Abel, efek Casimir, dan teori dawai bosonik."
slug: "ramanujan-summation"
date: "2026-09-14T13:20:38+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "physics"]
tags:
  - "Deret tak hingga"
  - "Kelanjutan analitik"
  - "Ramanujan"
  - "Fungsi zeta"
  - "Mekanika kuantum"
---

## 1. Pendahuluan: Gagasan aneh tentang menjumlahkan tak hingga banyak suku

Dalam penjumlahan biasa, jumlah parsial terus bertambah tanpa batas ketika bilangan positif ditambahkan. Karena itu, deret $1+2+3+4+\dots$ divergen menuju $+\infty$ dalam pengertian biasa.

Namun, suatu metode penjumlahan atau regularisasi dapat menetapkan nilai berhingga untuk beberapa deret divergen. Salah satu notasi ringkas yang terkenal adalah

$$
1+2+3+4+\dots=-\frac{1}{12}.
$$

Ini tidak berarti jumlah biasa bilangan bulat positif bernilai negatif. Notasi tersebut merupakan singkatan untuk nilai terregularisasi, misalnya nilai yang diperoleh dari kelanjutan analitik fungsi zeta. Matematikawan India [Srinivasa Ramanujan](https://kenji.blog/id/p/ramanujan/) juga meneliti metode penjumlahan untuk deret divergen, tetapi penjumlahan Ramanujan dan regularisasi zeta memiliki definisi yang berbeda dan tidak boleh disamakan.

Artikel ini membedakan jumlah biasa dari nilai terregularisasi, memperkenalkan penjumlahan Abel dan kelanjutan analitik fungsi zeta, lalu menjelaskan kemunculan metode regularisasi terkait dalam pembahasan efek Casimir dan teori dawai bosonik.

---

## 2. Deret divergen dan berbagai metode penjumlahan

### Deret Grandi

Pertama, perhatikan deret Grandi:

$$
1-1+1-1+\dots
$$

Jumlah parsial biasanya bergantian antara $1$ dan $0$, sehingga tidak memiliki limit. Deret ini divergen dalam pengertian biasa; pengelompokan ulang sukunya untuk memperoleh $0$ atau $1$ tidak dapat dibenarkan.

Penjumlahan Abel adalah metode yang berbeda. Untuk $0<x<1$, deret pangkatnya konvergen, lalu kita ambil limit saat $x\to1^-$:

$$
\lim_{x\to1^-}(1-x+x^2-x^3+\dots)
=\lim_{x\to1^-}\frac{1}{1+x}=\frac{1}{2}.
$$

Jadi, $1/2$ adalah jumlah Abel deret Grandi, bukan jumlah biasanya.

### Deret lain: deret berselang-seling

Sekarang perhatikan

$$
1-2+3-4+5-\dots.
$$

Deret ini juga tidak konvergen dalam pengertian biasa. Untuk $0<x<1$, deret pangkat yang diregularisasi dengan metode Abel adalah

$$
1-2x+3x^2-4x^3+\dots=\frac{1}{(1+x)^2}.
$$

Limitnya saat $x\to1^-$ adalah $1/4$. Ini merupakan jumlah Abel deret berselang-seling, bukan jumlah biasanya.

### Menuju penjumlahan Ramanujan

Jumlah parsial biasa dari bilangan bulat positif bertambah tanpa batas:

$$
1+2+3+4+\dots=+\infty\quad (\text{jumlah biasa}).
$$

Argumen penjumlahan Abel di atas dan aturan aljabar yang lazim untuk jumlah berhingga tidak dapat diterapkan begitu saja pada deret divergen. Sebagai contoh, mengurangkan $1-2+3-4+\dots$ suku demi suku dari $1+2+3+\dots$ tidak membuktikan adanya jumlah biasa yang berhingga.

Ada metode penjumlahan dan regularisasi yang mengaitkan nilai berhingga dengan deret divergen. Nilai $-1/12$ yang terkenal adalah nilai $\zeta(-1)$ dari kelanjutan analitik fungsi zeta dan juga muncul dalam konteks regularisasi lain; nilai ini bukan jumlah biasa. Metode dan definisinya harus disebutkan ([Bietenholz, “From Ramanujan to renormalization”](https://arxiv.org/abs/2102.09371)).

---

## 3. Kelanjutan analitik dan fungsi zeta [Riemann](https://kenji.blog/id/p/riemann/)

Manipulasi aljabar yang kadang ditampilkan untuk deret divergen mungkin tampak seperti trik. Aturan aritmetika tidak boleh diterapkan pada deret divergen tanpa memeriksa keabsahan setiap operasi.

Kelanjutan analitik menyediakan cara yang tepat untuk memperluas fungsi melampaui wilayah tempat deret asalnya konvergen.

### Fungsi zeta [Riemann](https://kenji.blog/id/p/riemann/)

Untuk bilangan kompleks $s$ dengan $\operatorname{Re}(s)>1$, fungsi zeta Riemann didefinisikan oleh deret konvergen

$$
\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}
=1^{-s}+2^{-s}+3^{-s}+4^{-s}+\dots.
$$

Untuk $s=2$, diperoleh masalah Basel dengan $\zeta(2)=\pi^2/6$.

### Perluasan melalui kelanjutan analitik

Pada $s=-1$, deret asal $\sum_{n=1}^{\infty}n^{-s}$ tidak konvergen, tetapi fungsi zeta yang telah dilanjutkan secara analitik memiliki nilai di titik tersebut:

$$
\zeta(-1)=-\frac{B_2}{2}=-\frac{1}{12},
$$

dengan $B_2=1/6$ adalah bilangan Bernoulli kedua. Jadi, $-1/12$ adalah nilai dari kelanjutan analitik, atau nilai yang diregularisasi dengan fungsi zeta. Penulisan $1+2+3+\dots=-1/12$ merupakan singkatan yang menghilangkan keterangan regularisasi; bukan berarti jumlah biasanya negatif. Hubungannya dengan penjumlahan Ramanujan juga bergantung pada metode penjumlahan yang dipakai ([Bietenholz, “Ramanujan summation and the Casimir effect”](https://arxiv.org/abs/2201.00076)).

---

## 4. Penerapan dalam fisika: efek Casimir dan teori dawai bosonik

Nilai $-1/12$ juga muncul dalam pembahasan regularisasi jumlah mode divergen dalam fisika. Nilai itu sendiri tidak menjelaskan gaya yang terukur dalam eksperimen.

### Efek Casimir

Frekuensi yang diizinkan untuk suatu medan kuantum bergantung pada kondisi batasnya. Pada efek Casimir, perubahan susunan pelat konduktor mengubah mode medan elektromagnetik dan menimbulkan gaya di antara pelat.

Energi titik nol $\frac{1}{2}\sum\hbar\omega$ divergen untuk setiap konfigurasi. Untuk menghitung gaya fisik, konfigurasi tersebut dibandingkan dengan konfigurasi acuan ketika pelat terpisah sejauh tak hingga; selisihnya diregularisasi bila diperlukan. Untuk pelat konduktor ideal yang sejajar, energi per satuan luas dan tekanannya adalah

$$
\frac{E}{A}=-\frac{\pi^2\hbar c}{720a^3},\qquad
P=-\frac{\pi^2\hbar c}{240a^4}.
$$

Perhitungan tersebut mencakup seluruh spektrum mode; hasilnya tidak diperoleh hanya dengan mengganti $1+2+3+\dots$ menjadi $-1/12$ ([Casimir, 1948](https://web.mit.edu/kardar/www/research/seminars/Casimir/Casimir1948.pdf), [Bietenholz, 2022](https://arxiv.org/abs/2201.00076)).

Regularisasi fungsi zeta adalah salah satu cara untuk menangani jumlah mode seperti ini. Regularisasi merupakan alat perhitungan; metode ini tidak mengubah jumlah biasa yang divergen menjadi deret konvergen.

### Teori dawai bosonik

Teori dawai bosonik adalah teori dawai tersendiri, bukan versi awal teori superdawai. Dalam kuantisasi standar dengan gauge kerucut cahaya untuk dawai bosonik di ruang-waktu datar, terdapat $D-2$ mode transversal fisik. Regularisasi zeta atas energi titik nolnya menghasilkan intersep dawai terbuka $a$:

$$
a=-\frac{D-2}{2}\sum_{n=1}^{\infty}n
\;\overset{\text{regularisasi zeta}}{=}\;
\frac{D-2}{24}.
$$

Agar spektrum standar dawai terbuka mempertahankan simetri Lorentz, diperlukan $a=1$. Maka dimensi kritisnya adalah $D=26$. Hasil ini berasal dari regularisasi energi titik nol osilator dan penerapan syarat konsistensi pada teori kuantum; bukan karena jumlah biasa sama dengan $-1/12$.

Dimensi kritis teori superdawai adalah $10$, yang diturunkan dari syarat konsistensi dalam teori yang mencakup fermion. Hasil ini tidak diperoleh dengan langsung menerapkan perhitungan dawai bosonik di atas ([Krishnan, “An Invitation to String Theory”](https://arxiv.org/abs/hep-th/0603102)).

---

## 5. Kesimpulan

Notasi ringkas $1+2+3+4+\dots=-1/12$ dapat menyesatkan jika jumlah biasa tidak dibedakan dari nilai terregularisasi. Jumlah parsial biasa divergen menuju $+\infty$; $-1/12$ adalah nilai yang terkait dengan metode penjumlahan atau regularisasi yang dinyatakan secara eksplisit, seperti kelanjutan analitik fungsi zeta.

Kelanjutan analitik dan regularisasi adalah alat matematika untuk memperluas fungsi atau menangani jumlah mode divergen. Saat menggunakannya, definisi dan syarat yang diterapkan dalam perhitungan fisika harus dijelaskan.

Penjumlahan Ramanujan merupakan salah satu contoh hubungan rumit antara berbagai metode penjumlahan dan perangkat matematika yang dipakai dalam fisika.

```mermaid
graph LR
    A1["Jumlah biasa divergen"] -->|"Tentukan metode penjumlahan"| A2["Nilai terregularisasi (metode dinyatakan)"]
    A3["Fungsi zeta Riemann"] -->|"Kelanjutan analitik"| A2
    A2 -->|"Regularisasi zeta"| B1["Perhitungan efek Casimir"]
    A2 -->|"Regularisasi zeta dan syarat konsistensi"| B2["Dawai bosonik (D=26)"]
    B1 --> C["Selisih antar konfigurasi"]
```

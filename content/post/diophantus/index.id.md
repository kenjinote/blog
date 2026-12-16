---
title: "Diophantus: Bapak Aljabar dan Warisan Besarnya"
description: "Penjelasan mendetail tentang kehidupan matematikawan Yunani kuno Diophantus, mahakaryanya 'Arithmetica', persamaan Diophantine, dan misteri yang tersembunyi di batu nisannya."
slug: "diophantus"
date: 2026-09-20T18:40:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Diophantus"
  - "Aljabar"
  - "Matematika Yunani"
  - "Sejarah Matematika"
---

## 1. Pendahuluan

Diophantus terkadang disebut sebagai bapak aljabar. Ia adalah matematikawan kuno yang aktif di Alexandria. Karyanya, *Arithmetica*, memengaruhi perkembangan matematika di dunia Islam dan Eropa pada masa Renaisans. Catatan pinggir Fermat yang terkenal di dalam buku itu berkaitan dengan pernyataan yang kemudian dikenal sebagai Teorema Terakhir Fermat.

Artikel ini membahas konteks Diophantus, *Arithmetica*, dan persamaan yang dinamai menurutnya. Artikel ini juga meninjau puisi matematika dari masa kemudian yang sering disebut “epitaf”-nya. Teka-tekinya menghasilkan jawaban 84, tetapi angka itu bukan bukti sejarah tentang usia Diophantus yang sebenarnya.

## 2. Kehidupan [Diophantus](https://kenji.blog/id/p/diophantus/) dan Latar Belakang Sejarah

### 2.1

Tidak ada sumber sezaman yang memastikan tanggal lahir atau wafat Diophantus. Ia biasanya ditempatkan di Aleksandria pada abad ketiga Masehi, tetapi kronologinya tidak pasti; “200–284” adalah dugaan, bukan rentang hidup yang terdokumentasi. Rujukan kepada Hypsicles dan Theon hanya memberi petunjuk waktu secara umum. [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/) menjelaskan ketidakpastian ini.

### 2.2 Budaya Helenistik dan Alexandria

Alexandria merupakan pusat keilmuan penting pada masa Helenistik dan Romawi. Namun, tidak ada bukti bahwa Diophantus menggunakan Perpustakaan Besar atau catatan tentang sarjana dan teks yang ia pelajari. Pengaruh Babilonia adalah hipotesis yang dibahas para sejarawan, bukan fakta pasti tentang pendidikannya.

```mermaid
timeline
    title "Garis Waktu Sejarah Terkait dengan Diophantus"
    "Abad ke-3 SM" : "Euclid menulis 'Elements'"
    "Abad ke-3 M" : "Diophantus aktif di Alexandria" : "Menulis karya utamanya 'Arithmetica'"
    "Akhir abad ke-4 M" : "Sumber belakangan mengaitkan komentar dengan Hypatia; atribusi diperdebatkan"
    "Abad ke-7 M" : "Penaklukan Islam di Alexandria"
    "Abad ke-9 M" : "Terjemahan ke dalam bahasa Arab mengalami kemajuan"
    "Abad ke-17 M" : "Fermat membaca terjemahan Latin 'Arithmetica'"
    "1993–1995" : "Wiles mengumumkan, memperbaiki, dan menerbitkan bukti bersama Taylor"
```

## 3. Dampak Mahakaryanya *Arithmetica*

Pencapaian terbesar [Diophantus](https://kenji.blog/id/p/diophantus/) adalah bukunya *Arithmetica*, yang dikatakan terdiri dari 13 volume. Sayangnya, hanya enam di antaranya yang bertahan dalam bahasa Yunani hingga saat ini, dan empat lagi telah ditemukan dalam terjemahan bahasa Arab.

### 3.1

Diophantus memakai singkatan untuk peubah tak diketahui dan pangkat-pangkatnya; karena itu metodenya sering disebut aljabar sinkopasi. Persamaan di bawah ini hanyalah contoh polinomial modern, bukan persamaan yang ditemukan dalam karya Diophantus yang tersisa.

$$
3x^3 - 2x^2 + 5x - 1 = 0
$$


### 3.2

*Arithmetica* memuat soal persamaan tertentu dan tak tentu. Jumlahnya bergantung pada cara teks dikelompokkan; sekitar 130 soal tak tentu adalah perkiraan yang sering dikutip, bukan jumlah seluruh soal dalam karya itu. Diophantus terutama mencari solusi rasional positif. Perlakuannya terhadap jawaban negatif, nol, dan bilangan irasional perlu dipahami dalam konteks kuno, bukan disamakan dengan matematika modern. Lihat [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/).

Sebagai ilustrasi modern, persamaan $4x+20=4$ memiliki solusi $x=-4$. Tidak ada sumber yang menunjukkan bahwa Diophantus pernah mengajukan soal ini; contoh ini hanya memperlihatkan bahwa solusi negatif berada di luar jenis solusi rasional positif yang terutama ia cari.

## 4. Persamaan Diophantine

Saat ini, istilah "Persamaan Diophantine" merujuk pada **persamaan polinomial dengan koefisien bilangan bulat yang mana hanya solusi bilangan bulat yang dicari**. Meskipun [Diophantus](https://kenji.blog/id/p/diophantus/) sendiri juga mencari solusi bilangan rasional, hal ini berkembang menjadi cabang penting dari "teori bilangan" dalam matematika selanjutnya.

### 4.1 Persamaan Diophantine Linear

Persamaan Diophantine yang paling sederhana adalah persamaan linear dengan dua variabel (Persamaan Diophantine Linear).

$$
ax + by = c \quad (a, b, c \text{ adalah bilangan bulat})
$$

Diasumsikan bahwa $a$ dan $b$ tidak keduanya nol. Kondisi yang diperlukan dan cukup agar persamaan ini memiliki solusi bilangan bulat $(x, y)$ adalah bahwa faktor persekutuan terbesar (FPB) dari $a$ dan $b$, $\gcd(a, b)$, membagi habis $c$ (Identitas Bézout).

**Contoh:**
Perhatikan persamaan $4x + 6y = 8$.
Karena $\gcd(4, 6) = 2$, dan $2$ membagi habis $8$, maka solusi bilangan bulat ada.
Salah satu solusinya adalah $x = 2, y = 0$ ($4(2) + 6(0) = 8$).
Selain itu, solusi umum dapat dinyatakan sebagai $x = 2 + 3k, y = -2k$ (di mana $k$ adalah sembarang bilangan bulat).

### 4.2 Tripel [Pythagoras](https://kenji.blog/id/p/pythagoras/) dan Persamaan Diophantine Non-linear

Persamaan yang tidak asing dari teorema [Pythagoras](https://kenji.blog/id/p/pythagoras/) juga merupakan jenis persamaan Diophantine.

$$
x^2 + y^2 = z^2
$$

Himpunan bilangan bulat positif $(x, y, z)$ yang memenuhi persamaan ini disebut **Tripel [Pythagoras](https://kenji.blog/id/p/pythagoras/)**. Contoh terkenal antara lain $(3, 4, 5)$ dan $(5, 12, 13)$. Dalam Buku II, Masalah 8 dari *Arithmetica*, [Diophantus](https://kenji.blog/id/p/diophantus/) membahas masalah pembagian suatu bilangan kuadrat menjadi jumlah dari dua bilangan kuadrat (misalnya, mencari bilangan rasional $x, y$ sehingga $16 = x^2 + y^2$).

Di bagian pinggir di sebelah masalah ini, [Pierre de Fermat](https://kenji.blog/id/p/fermat/), seorang hakim Prancis abad ke-17 dan matematikawan amatir, meninggalkan catatan berikut:

> "Tidak mungkin untuk memisahkan bilangan pangkat tiga menjadi dua bilangan pangkat tiga, atau pangkat empat menjadi dua bilangan pangkat empat, atau secara umum, setiap pangkat yang lebih tinggi dari pangkat dua, menjadi dua pangkat yang sama. Saya telah menemukan bukti yang benar-benar menakjubkan dari hal ini, yang mana pinggir halaman ini terlalu sempit untuk memuatnya."

**[Teorema Terakhir Fermat](https://kenji.blog/id/p/fermats-last-theorem/)**: untuk $n>2$, persamaan $x^n+y^n=z^n$ tidak memiliki solusi bilangan bulat positif. Andrew Wiles mengumumkan pembuktian pada 1993; setelah ditemukan celah, ia memperbaikinya bersama Richard Taylor. Versi final diterbitkan pada 1995. Lebih dari 350 tahun berlalu antara catatan Fermat dan penerbitan pembuktiannya.

```mermaid
graph TD
    A["Persamaan Diophantine"] --> B["Persamaan Linear (ax + by = c)"]
    A --> C["Persamaan Non-linear"]
    C --> D["Tripel Pythagoras (x^2 + y^2 = z^2)"]
    C --> E["Persamaan Pell (x^2 - ny^2 = 1)"]
    D -.->|"Generalisasi oleh Fermat"| F["Teorema Terakhir Fermat (x^n + y^n = z^n, n>=3)"]
    B --> G["Penyelesaian via Algoritma Euclidean"]
```

## 5.

“Epitaf Diophantus” yang disebut-sebut tidak membuktikan lokasi makam atau usia hidupnya. Itu adalah puisi matematika dari masa kemudian, tercatat sebagai *Antologi Yunani* 14.126 dan secara tradisional dikaitkan dengan Metrodorus. Kompilasi utama antologi tersebut dikaitkan dengan Constantine Cephalas sekitar tahun 900. Puisi itu merupakan teka-teki tentang kehidupan, bukan kisah autobiografis. [Kajian akademis](https://www.cambridge.org/core/books/poetry-and-number-in-graecoroman-antiquity/arithmetical-poems-in-ap-14/7E6F138C7C2FA3AFCF9C61F2428F2D3B) membahasnya sebagai karya puitis belakangan.

### 5.1 Isi Batu Nisan

> Di sini terbaring [Diophantus](https://kenji.blog/id/p/diophantus/). Angka-angka menceritakan panjang hidupnya.
> Selama $\frac{1}{6}$ dari hidupnya ia adalah seorang anak laki-laki.
> Setelah $\frac{1}{12}$ lagi, janggutnya mulai tumbuh.
> Setelah $\frac{1}{7}$ lagi, ia menikah.
> Lima tahun setelah pernikahannya, putranya lahir.
> Namun sayang, sang putra meninggal pada separuh usia ayahnya.
> Empat tahun setelah kematian putranya, ia pun menghembuskan napas terakhirnya dalam kesedihan.

### 5.2 Penyelesaian melalui Persamaan

Dalam cerita puisi, misalkan usia totalnya $x$. Tahap-tahapnya dinyatakan dengan:

$$
\frac{x}{6}+\frac{x}{12}+\frac{x}{7}+5+\frac{x}{2}+4=x
$$

KPK penyebutnya adalah 84, sehingga:

$$
14x+7x+12x+420+42x+336=84x \\
75x+756=84x \\
756=9x \\
x=84
$$

Jadi, usia 84 tahun berlaku di dalam alur puisi: ia menikah pada usia 33, putranya lahir lima tahun kemudian dan hidup 42 tahun, lalu Diophantus meninggal empat tahun setelah putranya. Ini bukan bukti sejarah tentang usia Diophantus yang sebenarnya.

## 6.

Karya-karya Diophantus dilestarikan dan dipelajari di dunia Bizantium dan Islam. *Suda*, sumber yang lebih kemudian, menghubungkan Hypatia dengan komentar atas *Arithmetica*, tetapi atribusi ini diperdebatkan dan komentarnya tidak bertahan.

Empat buku *Arithmetica* (IV–VII) bertahan dalam terjemahan Arab abad pertengahan yang dikaitkan dengan Qusta ibn Luqa. Rincian transmisi naskahnya masih dikaji. Lihat [kajian kritis modern](https://api.pageplace.de/preview/DT0400.9781351694971_A43413058/preview-9781351694971_A43413058.pdf#page=27).

## 7. Kesimpulan

Diophantus adalah matematikawan penting pada zaman kuno. Karyanya tentang masalah bilangan rasional memengaruhi perkembangan aljabar dan teori bilangan sesudahnya. Jawaban “84” berasal dari puisi belakangan dan tidak membuktikan usia hidup Diophantus.

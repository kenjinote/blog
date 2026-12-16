---
title: "Berbagai Bukti Teorema Pythagoras: Dari Geometri dan Aljabar hingga Einstein"
description: "Temukan bukti-bukti menarik dari teorema Pythagoras. Jelajahi keindahan matematika dari Euclid hingga Einstein melalui berbagai perspektif."
slug: "diverse-proofs-of-pythagorean-theorem"
date: "2026-09-20T15:15:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: 
  - "Geometri"
  - "Aljabar"
  - "Bukti"
  - "Sejarah"
  - "Teorema Pythagoras"
---

## Pengantar

Teorema Pythagoras menghubungkan panjang sisi-sisi segitiga siku-siku. [Catatan Babilonia](https://plato.stanford.edu/archives/sum2022/entries/pythagoras/) memuat contoh tiga bilangan bulat yang kini disebut tripel Pythagoras, tetapi kita tidak mengetahui siapa yang pertama kali merumuskan atau membuktikan hubungan umumnya. Proposisi I.47 dalam *Elements* karya Euclid merupakan salah satu bukti sistematis kuno yang masih bertahan.

Artikel ini menyajikan bukti luas Euclid, bukti dengan kesebangunan, bukti trapesium James Garfield, dan rekonstruksi yang terinspirasi oleh kenangan Einstein. Jumlah bukti yang diketahui bergantung pada cara varian dihitung; “ratusan” bukan jumlah pasti yang final.

```mermaid
graph TD
  A["Segitiga siku-siku"] -->|"Panjang sisi miring c"| B["c^2"]
  A -->|"Panjang alas a"| C["a^2"]
  A -->|"Panjang tinggi b"| D["b^2"]
  C -->|"Tambahkan"| E["a^2 + b^2"]
  D -->|"Tambahkan"| E
  E -->|"Sama dengan"| B
```

---

## 1. Bukti Geometris Berdasarkan "Elements" karya [Euclid](https://kenji.blog/id/p/euclid/)

Matematikawan Yunani kuno [Euclid](https://kenji.blog/id/p/euclid/) memberikan bukti visual dan teliti dalam bukunya "Elements" (Buku I, Proposisi 47), yang terkadang disebut sebagai **bukti Kincir Angin**.

### Ide Bukti

Gambarlah tiga persegi, masing-masing menggunakan salah satu sisi dari segitiga siku-siku sebagai sebuah sisi. Bukti ini menggunakan kekongruenan segitiga dan ekuivalensi luas untuk menunjukkan bahwa luas dari persegi terbesar (yang berada pada sisi miring $c$) sama dengan jumlah luas dari dua persegi lainnya (pada sisi $a$ dan $b$).

1. Tarik garis melalui titik sudut siku-siku, sejajar dengan salah satu sisi persegi pada sisi miring. Garis ini membagi persegi tersebut menjadi dua jajaran genjang.
2. Dalam bukti Euclid, kekongruenan segitiga digunakan untuk menunjukkan bahwa luas persegi kecil $a^2$ sama dengan luas jajaran genjang yang bersesuaian.
3. Demikian pula, luas persegi sedang $b^2$ sama dengan luas jajaran genjang yang lain.
4. Hasilnya, $a^2 + b^2$ sama persis dengan luas persegi besar $c^2$.

Meskipun metode ini terlihat rumit karena banyaknya garis bantu, ini adalah bukti yang sangat indah yang diselesaikan sepenuhnya melalui geometri murni.

---

## 2. Bukti Aljabar Menggunakan Segitiga Sebangun

Selanjutnya, kita memperkenalkan sebuah bukti yang menggunakan rasio kesebangunan dari segitiga. Metode ini membutuhkan perhitungan minimal dan menampilkan progresi logis yang sangat elegan.

### Langkah-langkah Bukti

Pada sebuah segitiga siku-siku $ABC$, tarik garis tegak lurus $CD$ dari titik sudut siku-siku $C$ ke sisi miring $AB$. Ini membagi segitiga besar asli menjadi dua segitiga siku-siku yang lebih kecil.

```mermaid
graph LR
  T1["Segitiga besar ABC"] -->|"Sebangun"| T2["Segitiga kecil ACD"]
  T1 -->|"Sebangun"| T3["Segitiga kecil CBD"]
```

Pada titik ini, ketiga segitiga tersebut (segitiga asli dan dua segitiga yang lebih kecil yang telah dibagi) sebangun satu sama lain.

- $\triangle ABC \sim \triangle ACD$
- $\triangle ABC \sim \triangle CBD$

Karena rasio sisi-sisi yang bersesuaian dalam segitiga sebangun adalah sama, maka berlaku hubungan berikut:

1. Untuk $\triangle ABC$ dan $\triangle ACD$:
   $$ \frac{c}{b} = \frac{b}{AD} \implies b^2 = c \cdot AD $$

2. Untuk $\triangle ABC$ dan $\triangle CBD$:
   $$ \frac{c}{a} = \frac{a}{DB} \implies a^2 = c \cdot DB $$

Tambahkan kedua persamaan ini secara bersamaan:

$$ a^2 + b^2 = c \cdot DB + c \cdot AD = c \cdot (DB + AD) $$

Di sini, karena $DB + AD = c$ (panjang total dari sisi miring),

$$ a^2 + b^2 = c \cdot c = c^2 $$

Dengan demikian, teorema tersebut terbukti. Pendekatan ini secara brilian menunjukkan perpaduan antara **aljabar** dan **geometri**.

---

## 3. Bukti Presiden James A. Garfield

James A. Garfield adalah seorang politikus yang kemudian menjadi presiden Amerika Serikat ke-20. Pada 1876, ketika ia masih menjadi anggota Kongres, diterbitkan sebuah buktinya yang menghitung luas trapesium dengan dua cara. Susunan gambar dan perhitungannya dijelaskan berikut ini. Lihat [uraian Mathematical Association of America](https://old.maa.org/press/periodicals/convergence/mathematical-treasure-james-a-garfields-proof-of-the-pythagorean-theorem).

Garfield menyusun dua segitiga siku-siku kongruen di dalam sebuah trapesium sehingga keduanya mengapit segitiga siku-siku sama kaki yang kaki-kakinya adalah hipotenusa $c$. Sisi-sisi sejajar trapesium panjangnya $a$ dan $b$, sedangkan tingginya $a+b$.

Tempatkan dua segitiga siku-siku yang kongruen (dengan panjang sisi $a, b, c$) dalam garis lurus sepanjang sumbu tunggal, dan hubungkan titik-titik sudutnya untuk membentuk sebuah trapesium.

Luas trapesium dapat dihitung dengan dua cara yang berbeda.

**Metode 1: Menggunakan rumus trapesium**
Panjang dari dua sisi sejajar adalah $a$ dan $b$, dan tingginya adalah $a + b$.
$$ \text{Luas} = \frac{1}{2} \cdot (a + b) \cdot (a + b) = \frac{1}{2} (a^2 + 2ab + b^2) $$

**Metode 2: Sebagai jumlah luas tiga segitiga**
Di dalam trapesium, terdapat dua segitiga siku-siku asli dan satu segitiga siku-siku sama kaki dengan dua sisi yang panjangnya $c$.
$$ \text{Luas} = \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} c^2 \right) = ab + \frac{1}{2} c^2 $$

Karena kedua luas ini sama, kita dapat membuat sebuah persamaan:

$$ \frac{1}{2} (a^2 + 2ab + b^2) = ab + \frac{1}{2} c^2 $$

Mengalikan kedua ruas dengan 2 dan menjabarkannya akan menghasilkan:

$$ a^2 + 2ab + b^2 = 2ab + c^2 $$

Mengurangkan $2ab$ dari kedua ruas secara brilian akan menurunkan **Teorema [Pythagoras](https://kenji.blog/id/p/pythagoras/)**:

$$ a^2 + b^2 = c^2 $$

Bukti Garfield, yang diciptakan oleh seseorang yang merupakan seorang politikus sekaligus orang yang berbakat dalam matematika, ditandai dengan kesederhanaannya dan sangat mudah untuk dipahami.

---

## 4. Rekonstruksi bukti Einstein dengan kesebangunan dan rasio luas

### Dari kesebangunan ke rasio luas

Dalam catatan autobiografinya, Einstein mengenang bahwa sekitar usia dua belas tahun ia menemukan sendiri sebuah “bukti” Teorema Pythagoras dengan menggunakan segitiga-segitiga sebangun. Namun, ia tidak meninggalkan bukti itu dalam bentuk tertulis. Uraian berikut adalah rekonstruksi yang umum, berdasarkan kesebangunan dan rasio luas, bukan salinan terverifikasi dari bukti asli Einstein. Lihat [pembahasan rekonstruksi ini](https://www.newyorker.com/tech/annals-of-technology/einsteins-first-proof-pythagorean-theorem).

Tarik garis tinggi dari titik sudut siku-siku ke hipotenusa. Segitiga semula terbagi menjadi dua segitiga siku-siku yang lebih kecil, dan ketiga segitiga itu sebangun.

Pada segitiga-segitiga sebangun, rasio antara luas segitiga dan luas persegi pada hipotenusanya sama. Sebut rasio positif ini $f$. Luas segitiga dengan hipotenusa $c$, $a$, dan $b$ masing-masing adalah $fc^2$, $fa^2$, dan $fb^2$.

Luas segitiga besar sama dengan jumlah luas kedua segitiga kecil, sehingga

$$
fc^2=fa^2+fb^2
$$

Dengan membagi kedua ruas dengan $f$, diperoleh

$$
c^2=a^2+b^2
$$

Argumen ini menggunakan kesamaan rasio luas pada segitiga sebangun serta sifat luas yang aditif; analisis dimensi saja tidak cukup untuk menetapkan rasio tersebut.

---

## Kesimpulan

Teorema Pythagoras dapat dibuktikan melalui berbagai gagasan, termasuk luas persegi, segitiga sebangun, dan perbandingan luas trapesium. Bagian Einstein merupakan rekonstruksi yang terinspirasi oleh kenangannya, bukan naskah bukti asli yang masih ada. Jumlah bukti bergantung pada cara varian dihitung. Membandingkannya menunjukkan bagaimana satu hubungan dapat dipahami dari sudut pandang matematika yang berbeda.

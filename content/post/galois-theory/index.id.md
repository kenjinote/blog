---
title: "Teori Galois (Galois Theory) - Alasan Mengapa Tidak Ada Rumus Solusi untuk Persamaan Derajat 5 atau Lebih dan Lahirnya Teori Grup"
description: "Apa itu Teori Galois? Mengapa tidak ada rumus solusi untuk persamaan derajat 5 atau lebih? Kami akan menjelaskan secara mudah dipahami dasar-dasar teori grup yang ditinggalkan oleh Évariste Galois, serta keindahan simetri dalam matematika."
slug: "galois-theory"
date: "2026-09-14T13:04:13+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "algebra"]
tags:
  - "Teori Galois"
  - "Teori Grup"
  - "Simetri"
  - "Sejarah"
---

# 1. Pendahuluan: Apa itu Teori [Galois](https://kenji.blog/id/p/galois/)?

Dalam sejarah matematika, salah satu teori yang paling dramatis dan paling mendalam adalah **Teori [Galois](https://kenji.blog/id/p/galois/)** ([Galois Theory](https://kenji.blog/id/p/galois-theory/)).
Teori ini dibangun pada awal abad ke-19 oleh seorang matematikawan muda Prancis, [Évariste Galois](https://kenji.blog/id/p/galois/).
Teori [Galois](https://kenji.blog/id/p/galois/) berhasil memecahkan masalah sulit yang sudah ada sejak lama, "Mengapa tidak ada rumus solusi umum untuk persamaan derajat 5 atau lebih?", dengan menggunakan konsep yang sama sekali baru yaitu **Grup** (Group).

Dalam artikel ini, kami akan menjelaskan mulai dari ide dasar Teori [Galois](https://kenji.blog/id/p/galois/), latar belakang sejarahnya, hingga pengaruhnya terhadap matematika modern, sedalam dan semudah mungkin. Mari kita buka pintu aljabar dan sentuh keindahan simetri.

## 1.1 Apa itu Rumus Solusi Persamaan?

Pada persamaan kuadrat $ax^2 + bx + c = 0$ yang kita pelajari di sekolah menengah pertama, terdapat rumus solusi berikut:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

Dengan mengasumsikan $a \ne 0$, rumus ini menyatakan solusi persamaan kuadrat melalui sejumlah terbatas operasi aritmetika (penjumlahan, pengurangan, perkalian, pembagian) dan ekstraksi akar pada koefisien $a, b, c$.
Untuk persamaan pangkat tiga (kubik) dan pangkat empat (kuartik), meskipun lebih rumit, rumus solusi menggunakan empat operasi aritmetika dan akar pangkat yang serupa ditemukan oleh para matematikawan Italia pada abad ke-16 (seperti Cardano, Tartaglia, dan Ferrari). Ini merupakan terobosan besar dalam sejarah matematika.

Persamaan umum berderajat lima dapat ditulis sebagai $ax^5 + bx^4 + cx^3 + dx^2 + ex + f = 0$. Pernyataan ini berarti tidak ada rumus dengan radikal untuk persamaan umum berderajat lima dengan koefisien sembarang; beberapa persamaan quintik tertentu tetap dapat diselesaikan dengan radikal. [Lagrange](https://kenji.blog/id/p/lagrange/) menelaah permutasi akar, dan Ruffini menerbitkan upaya awal untuk membuktikan bahwa solusi umum mustahil, tetapi buktinya belum diterima luas sebagai bukti yang tuntas. Pada 1824, [Abel](https://kenji.blog/id/p/abel/) membuktikan bahwa tidak ada rumus dengan radikal untuk persamaan umum berderajat lima. Hasil ini dikenal sebagai teorema [Abel](https://kenji.blog/id/p/abel/)-Ruffini. Namun, teorema tersebut belum memberikan kriteria untuk menentukan apakah suatu persamaan tertentu dapat diselesaikan dengan radikal. ([Ruffini](https://mathshistory.st-andrews.ac.uk/Biographies/Ruffini/); [[Abel](https://kenji.blog/id/p/abel/)](https://mathshistory.st-andrews.ac.uk/Biographies/[Abel](https://kenji.blog/id/p/abel/)/))

# 2. Simetri dan Lahirnya Teori Grup

Pencapaian terbesar [Galois](https://kenji.blog/id/p/galois/) adalah ia tidak sekadar menganggap solusi persamaan sebagai "angka" semata, melainkan berfokus pada **simetri** (Symmetry) di antara solusi-solusi tersebut. Ia mendeskripsikan struktur unik yang dimiliki oleh persamaan menggunakan konsep baru yang disebut "grup".

## 2.1 Permutasi Solusi dan Grup [Galois](https://kenji.blog/id/p/galois/)

Mari kita pertimbangkan operasi menukar posisi (permutasi) dari solusi-solusi suatu persamaan.
Jika hubungan yang berlaku di antara solusi (hubungan sebagai polinomial dengan koefisien bilangan rasional) tetap dipertahankan meskipun solusi tersebut ditukar posisinya, maka permutasi tersebut dapat dikatakan "mempertahankan simetri persamaan".
[Galois](https://kenji.blog/id/p/galois/) menemukan bahwa kumpulan permutasi yang mempertahankan simetri tersebut memiliki struktur matematis yang disebut **Grup**. Grup ini disebut **Grup Galois** ([Galois](https://kenji.blog/id/p/galois/) Group) dari persamaan tersebut.

```mermaid
graph TD
    A["Persamaan"] -->|"Mencari solusi"| B["Himpunan solusi"]
    B -->|"Operasi permutasi"| C["Kumpulan simetri"]
    C -->|"Strukturisasi"| D["Grup Galois"]
    D -->|"Analisis sifat"| E["Menentukan ada/tidaknya rumus solusi"]
```

## 2.2 Dasar-dasar Teori Grup dan Grup Solvabel

Di sini, mari kita perkenalkan konsep dasar teori grup.
Grup $G$ adalah himpunan dengan operasi biner internal (misalnya, perkalian atau komposisi pemetaan) yang asosiatif, memiliki elemen identitas, dan setiap elemennya memiliki invers.

1. **Hukum Asosiatif** : Untuk sembarang $a, b, c \in G$, berlaku $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
2. **Eksistensi Elemen Identitas** : Terdapat suatu elemen $e \in G$ sehingga untuk sembarang $a \in G$ berlaku $a \cdot e = e \cdot a = a$.
3. **Eksistensi Elemen Invers** : Untuk sembarang $a \in G$, terdapat $a^{-1} \in G$ sehingga $a \cdot a^{-1} = a^{-1} \cdot a = e$.

Untuk polinomial di atas lapangan berkarakteristik nol, dapat dipecahkan dengan akar ekuivalen dengan grup Galois dari lapangan pemisahnya bersifat solvabel. Grup $G$ disebut solvabel jika memiliki deret subnormal $\{e\}=G_0 \triangleleft G_1 \triangleleft \cdots \triangleleft G_m=G$, dengan setiap $G_i$ merupakan subgrup normal dari $G_{i+1}$ dan setiap grup hasil bagi $G_{i+1}/G_i$ bersifat abelian. Grup hasil bagi tersebut tidak harus siklik.

# 3. Mengapa Persamaan Pangkat Lima Tidak Dapat Dipecahkan?

Dengan menggunakan Teori [Galois](https://kenji.blog/id/p/galois/), menjadi sangat jelas mengapa tidak ada rumus solusi untuk persamaan derajat 5 atau lebih.

## 3.1 Perluasan Lapangan dan Korespondensi [Galois](https://kenji.blog/id/p/galois/)

Untuk mempelajari lapangan yang memuat akar-akar suatu persamaan, kita membentuk perluasan dari lapangan dasar seperti lapangan bilangan rasional $\mathbb{Q}$. Lapangan terkecil yang memuat semua akar suatu polinomial disebut lapangan pemisahnya.

Pada perluasan Galois berhingga $L/K$, terdapat korespondensi yang membalik inklusi antara lapangan antara $K \subseteq M \subseteq L$ dan subgrup dari grup Galois $\mathrm{Gal}(L/K)$ (**korespondensi Galois**). Subgrup yang berkorespondensi dengan lapangan antara $M$ adalah $\mathrm{Gal}(L/M)$. Teorema ini mensyaratkan perluasannya merupakan perluasan Galois berhingga.

```mermaid
graph LR
    subgraph "Perluasan Lapangan"
        E["Lapangan Perluasan E"]
        M["Lapangan Menengah M"]
        K["Lapangan Dasar K"]
        E --- M
        M --- K
    end
    subgraph "Grup Galois"
        I["Grup Identitas {e}"]
        H["Subgrup H"]
        G["Grup Galois G"]
        I --- H
        H --- G
    end
    E -.->|"Korespondensi"| I
    M -.->|"Korespondensi"| H
    K -.->|"Korespondensi"| G
```

## 3.2 Sifat Non-Solvabel dari Grup Alternating Derajat 5

Grup Galois polinomial umum berderajat $n$ dengan koefisien independen adalah **grup simetrik** $S_n$, yang terdiri dari seluruh permutasi atas $n$ akar. Grup Galois suatu polinomial tertentu dapat berupa subgrup sejati dari $S_n$; tidak selalu sama dengan $S_n$.
Untuk $n=2, 3, 4$, diketahui bahwa grup simetrik $S_n$ adalah grup solvabel. Ini berkorespondensi dengan adanya rumus solusi untuk persamaan derajat 2, 3, dan 4.

Namun, untuk $n \ge 5$, struktur grup simetrik $S_n$ berubah drastis. **Grup Alternating** $A_5$ (grup yang hanya terdiri dari permutasi genap) yang terdapat dalam $S_5$ adalah "grup simpel" yang hanya memiliki subgrup normal yang trivial, dan bersifat non-abelian (non-komutatif).
Grup simpel non-komutatif semacam itu bukanlah grup solvabel.
Oleh karena itu, grup [Galois](https://kenji.blog/id/p/galois/) $S_5$ dari persamaan pangkat lima umum bukanlah grup solvabel, dan akibatnya terbukti bahwa "tidak ada rumus solusi menggunakan akar pangkat".

$$
\text{Grup [Galois](https://kenji.blog/id/p/galois/) } S_5 \text{ dari persamaan pangkat lima umum bukanlah grup solvabel}
$$

Ini bukan sekadar "rumusnya belum ditemukan", melainkan menunjukkan fakta menentukan bahwa "rumus semacam itu secara matematis tidak mungkin ada".

# 4. Kehidupan [Évariste Galois](https://kenji.blog/id/p/galois/)

Meskipun keindahan Teori [Galois](https://kenji.blog/id/p/galois/) bersinar cemerlang dalam sejarah matematika, kehidupan dramatis [Galois](https://kenji.blog/id/p/galois/) sendiri juga tak henti-hentinya memikat banyak orang.

Galois lahir di dekat Paris pada 1811. Ia mengembangkan kajiannya tentang persamaan dan mengirimkan makalah ke Akademi Ilmu Pengetahuan Prancis pada 1829. [Cauchy](https://kenji.blog/id/p/cauchy/) menyarankannya untuk merevisi dan mengirim ulang karyanya. Memoar revisi yang diajukan untuk hadiah Akademi pada 1830 tidak ditemukan di antara berkas Fourier setelah ia meninggal, padahal Fourier ditugaskan menanganinya. Tentang memoar lain yang diajukan pada 1831, Poisson mengatakan bahwa paparannya belum cukup jelas atau lengkap untuk menilai ketatnya pembuktian, lalu mendorong Galois menerbitkan uraian yang lebih lengkap. Galois juga dua kali gagal dalam ujian masuk École Polytechnique, tetapi kegagalan itu tidak tepat jika semata-mata dikaitkan dengan pertengkaran dengan penguji. [Biografi MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) merangkum pengajuan-pengajuan tersebut.

Selain itu, ia juga membenamkan dirinya dalam aktivitas politik sebagai pendukung republik (republikan) yang fanatik. Kata-katanya yang radikal terhadap monarki menyebabkan ia dikeluarkan dari sekolah, dan bahkan mengalami penahanan. Meskipun ia seorang jenius matematika, hasratnya selalu diarahkan pada revolusi politik dan sosial juga.

Pada 29 Mei 1832, Galois menulis surat kepada temannya Auguste Chevalier yang merangkum hasil-hasil matematis. Surat itu memang memuat ungkapan yang berarti “saya tidak punya waktu”, tetapi bukan catatan di tepi surat tentang firasat akan kematian: ungkapan itu muncul dalam pembahasan bidang penelitian lain, ketika Galois mengatakan waktunya tidak cukup dan gagasannya belum matang. [Teks suratnya](https://fr.wikisource.org/wiki/%C5%92uvres_math%C3%A9matiques/6) dapat dibaca di sini. Kisah mengenai latar belakang duel berbeda-beda, dan catatan yang tersisa tidak memastikan motifnya.

Galois tertembak di bagian perut dalam duel pada 30 Mei dan meninggal keesokan harinya, 31 Mei, pada usia 20 tahun. Setelah kematiannya, Joseph [Liouville](https://kenji.blog/id/p/liouville/) mempelajari dan menyunting tulisan-tulisannya, lalu menerbitkannya dalam jurnal matematika pada 1846. Dengan demikian, karya Galois dikenal oleh lebih banyak matematikawan. [Biografi MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) juga mencatat riwayat penerbitan ini.

# 5. Pengaruh Teori [Galois](https://kenji.blog/id/p/galois/) terhadap Matematika Modern

Benih-benih abstrak seperti "grup" dan "perluasan lapangan" yang ditaburkan oleh [Galois](https://kenji.blog/id/p/galois/) telah mengubah wajah matematika secara signifikan setelahnya.
Teori Galois memberikan kontribusi besar terhadap perkembangan **aljabar abstrak** modern melalui konsep seperti grup dan perluasan lapangan. Tidak hanya bilangan, tetapi polinomial, matriks, fungsi, dan himpunan objek apa pun kini dianalisis strukturnya, dan gaya penelitian ini menjadi mapan.

Selain itu, gagasan untuk menganggap simetri sebagai grup memainkan peran fundamental di berbagai bidang luas, bukan hanya di matematika, melainkan juga di fisika, kimia, dan ilmu komputer.
Misalnya, Model Standar dalam fisika partikel dibangun berdasarkan teori grup kontinu yang disebut grup Lie. Kriptografi yang berkaitan dengan keamanan komunikasi dan kode koreksi kesalahan (seperti kode Reed–Solomon yang digunakan pada CD, DVD, dan kode QR) memanfaatkan matematika lapangan berhingga. Hal-hal ini terkait dengan teori lapangan berhingga, tetapi tidak tepat jika semuanya disebut aplikasi langsung Teori Galois.

# 6. Kesimpulan dan Prospek

Teori [Galois](https://kenji.blog/id/p/galois/) mengajarkan kita bahwa di balik persamaan, yang sepintas hanya terlihat seperti deretan rumus matematika rumit, tersembunyi struktur geometris simetri yang indah.
Fakta bahwa sebuah teori yang lahir untuk menunjukkan hasil "negatif" bahwa persamaan pangkat lima tidak dapat dipecahkan, pada akhirnya menjadi cahaya raksasa yang menerangi seluruh matematika modern dan membuka dunia matematika yang sama sekali baru, dapat dikatakan sebagai paradoks terbesar dan keajaiban dalam sejarah sains.

Perjalanan untuk mengeksplorasi keindahan simetri yang tersembunyi dalam persamaan dimulai dari [Galois](https://kenji.blog/id/p/galois/) dan berlanjut hingga saat ini ke matematika mutakhir (seperti Program Langlands). Kilatan pencerahan yang ditinggalkan [Galois](https://kenji.blog/id/p/galois/) dalam hidupnya yang singkat, terus memberikan inspirasi tak terbatas bagi kita bahkan setelah hampir 200 tahun berlalu.

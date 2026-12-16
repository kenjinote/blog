---
title: "Hipotesis Kontinum: pertanyaan Cantor dan independensinya dari ZFC"
description: "Menggali lebih dalam sejarah, latar belakang matematika dari Hipotesis Kontinum (CH) yang diusulkan oleh Georg Cantor, serta bukti independensinya oleh Gödel dan Cohen."
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Hipotesis Kontinum", "Cantor", "Ketakterhinggaan", "Matematika"]
---

## 1. Pengantar: Mengukur Ukuran Ketakterhinggaan

Di dunia matematika, konsep "ketakterhinggaan" (infinitas) telah lama menjadi topik perdebatan filosofis. Namun, hingga munculnya [Georg Cantor](https://kenji.blog/id/p/cantor/) pada akhir abad ke-19, tidak ada metode matematis yang ketat untuk membandingkan ukuran ketakterhinggaan. Cantor mendirikan teori himpunan dan membuktikan bahwa ketakterhinggaan juga memiliki **ukuran yang berbeda** (kardinalitas).

Mempertimbangkan himpunan bilangan asli $\mathbb{N}$ dan himpunan bilangan real $\mathbb{R}$, melalui [argumen diagonal Cantor](/id/p/cantors-diagonal-argument/), ditunjukkan bahwa himpunan bilangan real "benar-benar lebih besar" daripada himpunan bilangan asli. Kardinalitas bilangan asli dilambangkan dengan $\aleph_0$ (Aleph-nol), dan kardinalitas bilangan real dilambangkan dengan $\mathfrak{c}$ (kardinalitas kontinum) atau $2^{\aleph_0}$. Menurut Teorema Cantor, $\aleph_0 < 2^{\aleph_0}$.

Di sini, Cantor memiliki satu pertanyaan alami. "Apakah ada himpunan dengan kardinalitas yang terletak di **tengah-tengah** antara kardinalitas bilangan asli dan kardinalitas bilangan real?"
Ini adalah awal dari **Hipotesis Kontinum** ([Continuum Hypothesis](https://kenji.blog/id/p/continuum-hypothesis/), CH) yang kelak akan mengguncang dasar-dasar matematika.

## 2. Definisi Ketat Hipotesis Kontinum (CH)

Hipotesis Kontinum dirumuskan sebagai berikut.

> **Hipotesis Kontinum (CH)**
> Tidak ada himpunan yang kardinalitasnya lebih besar dari kardinalitas bilangan asli $\aleph_0$ dan lebih kecil dari kardinalitas bilangan real $2^{\aleph_0}$.
> Dengan kata lain, $\aleph_1 = 2^{\aleph_0}$.

Di sini, $\aleph_1$ merujuk pada kardinalitas tak terhingga terbesar berikutnya setelah $\aleph_0$. Jika CH bernilai benar, maka ukuran himpunan bilangan real adalah ketakterhinggaan terbesar berikutnya setelah himpunan bilangan asli.

### Representasi Rumus dengan KaTeX

Secara matematis, untuk sembarang himpunan tak terhingga $S$, kardinalitas dari himpunan kuasanya (power set) $\mathcal{P}(S)$ benar-benar lebih besar dari kardinalitas himpunan aslinya (Teorema Cantor).
$$ |S| < |\mathcal{P}(S)| $$
Oleh karena itu, untuk himpunan bilangan asli $\mathbb{N}$,
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
berlaku. CH adalah klaim bahwa tidak ada kardinalitas lain di antara keduanya.

## 3. Masalah pertama Hilbert

Pada Kongres Internasional Matematikawan di Paris tahun 1900, [David Hilbert](https://kenji.blog/id/p/hilbert/) mengajukan 23 masalah matematika. **Masalah pertama** membahas Hipotesis Kontinum dan teorema pengurutan baik (dalam rumusan pada masa itu, masalah mengurutkan bilangan real dengan baik). Karena itu, tidak tepat menyebut seluruh masalah pertama sekadar sebagai "pembuktian Hipotesis Kontinum".

## 4. Aksiomatisasi teori himpunan: ZFC

**Aksioma ZFC** adalah salah satu formalisasi penting dalam teori himpunan, yang dikembangkan berdasarkan karya Ernst Zermelo, Adolf Fraenkel, dan lainnya. ZFC adalah teori himpunan Zermelo-Fraenkel dengan aksioma pilihan. Kerangka ini banyak digunakan dalam matematika, meskipun ada pendekatan lain untuk fondasi matematika.

Salah satu daftar umum memisahkan skema Pemisahan dan Penggantian; jumlah total bergantung pada cara aksioma dikelompokkan:
1. Aksioma Ekstensonalitas
2. Aksioma Himpunan Kosong
3. Aksioma Pasangan
4. Aksioma Gabungan
5. Aksioma Himpunan Kuasa
6. Skema Pemisahan (memilih subhimpunan yang dapat didefinisikan)
7. Skema Penggantian (membentuk citra himpunan melalui fungsi yang dapat didefinisikan)
8. Aksioma Ketakterhinggaan
9. Aksioma Keteraturan
10. Aksioma Pilihan

## 5. [Kurt Gödel](https://kenji.blog/id/p/godel/) dan alam semesta konstruktibel

Pada 1940, [Kurt Gödel](https://kenji.blog/id/p/godel/) menunjukkan bahwa **jika ZFC konsisten, maka ZFC ditambah CH juga konsisten**. Ini adalah hasil konsistensi relatif; hasil ini tidak membuktikan konsistensi ZFC itu sendiri.

Gödel mempelajari alam semesta konstruktibel $L$. Di dalamnya, aksioma ZFC dan CH terpenuhi. Jadi, jika ZFC konsisten, penambahan CH tidak menghasilkan kontradiksi. Hasil ini saja tidak menunjukkan bahwa ZFC tidak dapat membantah CH.

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. Paul Cohen dan forcing

Pada 1963, Paul Cohen menggunakan **forcing** untuk menunjukkan bahwa **jika ZFC konsisten, maka ZFC ditambah negasi CH juga konsisten**.

Dalam ekstensi forcing, filter $G$ yang generik atas model dasar $M$ digunakan untuk membentuk model yang lebih besar $M[G]$. Dengan asumsi yang sesuai, kita dapat memperoleh model ZFC tempat CH salah. Menjadikan kardinalitas kontinum $\aleph_2$ adalah salah satu contoh konstruksi semacam ini.

```mermaid
graph TD
    M["Ground Model (ZFC)"]
    G["Generic Filter"]
    MG["Generic Extension M[G]"]
    M -->|"forcing"| MG
    G -->|"generic over M"| MG
    MG -->|"satisfies"| NOT_CH["Not CH"]
```

## 7. Kesimpulan: "Independensi" yang Tidak Dapat Dibuktikan maupun Dibantah

Jika digabungkan, hasil Gödel dan Cohen menunjukkan bahwa dengan asumsi ZFC konsisten, ZFC tidak membuktikan CH maupun negasinya. Dalam pengertian ini, CH **independen** dari ZFC.

Artinya, ZFC saja tidak menentukan kardinalitas kontinum. Topik ini berkaitan dengan persoalan fondasi matematika yang muncul dalam teorema ketaklengkapan Gödel, tetapi independensi CH tidak sama begitu saja dengan salah satu contoh langsung teorema tersebut.

### Prospek Teori Himpunan Modern

Bahkan setelah diketahui bahwa Hipotesis Kontinum bersifat independen, para matematikawan tidak berhenti berpikir di situ. Saat ini, upaya untuk menentukan kebenaran Hipotesis Kontinum dengan menambahkan aksioma baru (seperti aksioma kardinal besar atau aksioma pemaksaan) ke ZFC terus berlanjut.

Sebagai contoh, dalam kerangka seperti logika-$\Omega$ melalui penelitian oleh W. Hugh Woodin dan lainnya, telah diusulkan pandangan bahwa dengan mengasumsikan jenis aksioma kuat tertentu, adalah lebih alami untuk menganggap CH sebagai "salah". Di sisi lain, dari perspektif yang berbeda ada juga pandangan yang menganggap bahwa diharapkan CH bernilai "benar", sehingga kesimpulan akhir belum tercapai.

## 8. Eksplorasi Latar Belakang Matematika yang Detail

Untuk memperdalam pemahaman tentang Hipotesis Kontinum, mari kita lihat lebih dekat konsep bilangan ordinal (Ordinal numbers) dan bilangan kardinal (Cardinal numbers).

### Bilangan Ordinal dan Himpunan Terurut Baik
Bilangan ordinal adalah konsep yang mengabstraksi "urutan" himpunan. Himpunan bilangan asli $\mathbb{N}$ diurutkan dengan relasi besar-kecil yang biasa. Tipe dari seluruh urutan ini disebut $\omega$ (omega). Setelah $\omega$ berlanjut tak terhingga sebagai $\omega+1, \omega+2, \dots$, dan berlanjut lagi sebagai $\omega+\omega, \omega \times \omega, \omega^{\omega}$. Semuanya ini dapat dihitung (kardinalitas yang sama dengan bilangan asli).

Jika kita mempertimbangkan himpunan dari semua bilangan ordinal yang dapat dihitung, itu sendiri menjadi himpunan terurut baik, dan tipe urutannya tidak lagi dapat dihitung. Ini disebut bilangan ordinal tak terhitung pertama, dilambangkan dengan $\omega_1$. Kardinalitas dari $\omega_1$ adalah $\aleph_1$.

### Bilangan Aleph (Aleph Numbers)
Cantor menamai kardinalitas tak terhingga dalam urutan menaik sebagai $\aleph_0, \aleph_1, \aleph_2, \dots$.
- $\aleph_0$ : Kardinalitas bilangan asli $\mathbb{N}$
- $\aleph_1$ : Kardinalitas $\omega_1$ (kardinalitas dari seluruh himpunan bilangan ordinal yang dapat dihitung)
- $\dots$

CH adalah klaim bahwa $2^{\aleph_0} = \aleph_1$. Jika CH salah, ada kemungkinan menjadi kardinalitas yang lebih besar, seperti $2^{\aleph_0} = \aleph_2$ atau $2^{\aleph_0} = \aleph_{\omega+1}$ (namun, ada batasan seperti $2^{\aleph_0} \neq \aleph_{\omega}$ menurut Teorema König).

### Mekanisme Metode Pemaksaan Cohen
Metode pemaksaan adalah teknik yang sangat sulit, tetapi gagasan intinya adalah sebagai berikut.
Untuk model dasar $M$, kita mempertimbangkan himpunan $P$ dari kondisi (Poset) yang mendekati bagian himpunan baru "sedikit demi sedikit". Temukan filter $G$ (disebut filter generik, sesuatu yang khusus dan tidak termasuk dalam $M$) yang mengumpulkan kondisi tak kontradiktif di dalam $P$, dan tambahkan $G$ ke $M$ untuk membuat model baru $M[G]$.

Cohen menyusun metode pemaksaan yang menambahkan sejumlah besar fungsi (sesuai dengan bilangan real) baru dari bilangan asli ke $\{0, 1\}$ (misalnya $\aleph_2$ buah). Akibatnya, jumlah bilangan real di dalam $M[G]$ menjadi $\aleph_2$ atau lebih, membuat CH bernilai salah.

## 9. Implikasi filosofis

Independensi CH juga berkaitan dengan filsafat matematika, yang memiliki beragam posisi.
- **Salah satu pandangan Platonis** menganggap objek matematika ada terlepas dari notasi manusia dan CH memiliki nilai kebenaran objektif. Bahkan di antara penganut Platonisme, ada perbedaan pendapat tentang aksioma mana yang sebaiknya diterima.
- **Salah satu penekanan formalis** adalah kajian sistem formal dan pembuktiannya. Konsistensi relatif ZFC+CH dan ZFC+¬CH menjadi contoh untuk membandingkan sistem dengan aksioma berbeda. Merangkum formalisme sebagai "matematika hanyalah permainan" terlalu menyederhanakan.

## 10. Ringkasan

Dengan asumsi ZFC konsisten, Gödel dan Cohen menunjukkan bahwa menambahkan CH maupun negasinya ke ZFC tetap konsisten. Inilah independensi CH terhadap ZFC. Penelitian selanjutnya, termasuk forcing, membuka jalan untuk mengkaji model teori himpunan dan aksioma tambahan.

Hipotesis Kontinum tetap menjadi contoh penting dalam kajian kardinalitas tak terhingga dan fondasi matematika.

## Tambahan: Pertimbangan Lebih Lanjut tentang Ketakterhinggaan

Eksplorasi ketakterhinggaan dalam matematika terus dilakukan secara aktif sejak Cantor hingga saat ini. Sejak pembuktian independensi Hipotesis Kontinum, kita telah belajar bahwa berbagai "alam semesta" dapat digambarkan dengan pemilihan sistem aksioma. Perdebatan apakah objek matematis benar-benar ada di dunia fisik atau hanya murni ciptaan pikiran manusia kini memasuki fase baru, bersilangan dengan penanganan ketakterhinggaan dalam teori informasi dan mekanika kuantum.

\n### Referensi\n\n- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.\n- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.\n- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.\n
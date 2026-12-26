---
title: "Permainan papan dan AI: aturan Othello dan solusi lemahnya pada 2023"
description: "Pengantar aturan dan strategi Othello serta pembuktian pada 2023 bahwa permainan sempurna dari posisi awal berakhir seri."
slug: "ai-othello"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Othello", "Reversi", "Artificial Intelligence"]
---

# Permainan papan dan AI: aturan Othello dan solusi lemahnya pada 2023

Othello, yang juga dikenal sebagai Reversi, adalah permainan papan dua pemain dengan keping hitam dan putih di papan 8 × 8. Jika sebuah langkah menjepit keping lawan, keping yang terjepit dibalik. Aturannya sederhana, tetapi memilih langkah legal dan menghitung permainan akhir memerlukan strategi.

Artikel ini membahas aturan, perkiraan ukuran permainan, AI Othello berbasis pencarian, dan beberapa konsep strategi. Bagian akhir menjelaskan solusi lemah yang dilaporkan dalam makalah Hiroki Takizawa pada 2023: dari posisi awal, nilai teoretis permainan dengan permainan sempurna dari kedua pihak adalah seri.

## 1. Aturan Othello dan kompleksitas pohon permainan

Hitam bergerak lebih dahulu, lalu kedua pemain bergiliran. Sebuah langkah harus menempatkan keping sehingga satu atau lebih keping lawan berada pada garis lurus antara keping baru dan keping lain milik pemain, tanpa petak kosong di antaranya. Keping lawan yang terjepit dibalik. Pemain tidak boleh menaruh keping di tempat yang tidak membalik keping lawan. Jika tidak memiliki langkah legal, pemain harus lewat. Permainan berakhir ketika papan penuh atau kedua pemain tidak memiliki langkah legal. Pemain dengan keping terbanyak pada akhir permainan menang.

```mermaid
flowchart LR
    Start["Giliran Hitam"] --> Move["Letakkan keping"]
    Move --> Flip["Balik keping yang terjepit"]
    Flip --> Check{Ada langkah legal?}
    Check -- Ya --> Next["Giliran lawan"]
    Check -- Tidak --> Pass["Lewat"]
    Pass --> Next
```

Perkiraan jumlah susunan papan dan kelanjutan permainan digunakan untuk menggambarkan skala suatu permainan. Angka tersebut belum tentu merupakan hitungan tepat atas posisi yang dapat dicapai atau partai yang benar-benar dimainkan.

Dalam disertasi doktoralnya pada 1994, L. V. Allis memperkirakan kompleksitas ruang keadaan Othello sekitar $10^{28}$ dan kompleksitas pohon permainannya sekitar $10^{58}$.

$$
\text{Kompleksitas pohon permainan} \approx 10^{58}
$$

Menghitung semua cabang pada skala ini tidak praktis. Program nyata menggunakan pemangkasan pencarian dan evaluasi posisi. Perkiraan kompleksitas ini saja tidak mengukur kinerja metode pencarian tertentu.

## 2. AI Othello dan perkembangan teknisnya

Riset program yang bermain Othello sudah berlangsung sejak 1970-an. Program awal terutama menggunakan **algoritma minimax** dan **pemangkasan alpha-beta**, yang termasuk dalam keluarga [algoritma pencarian](/p/search-algorithms-linear-binary-hash-table-principles/).

### Minimax dan pemangkasan alpha-beta

Minimax menelusuri beberapa langkah ke depan dengan asumsi bahwa setiap pemain memilih langkah yang memaksimalkan hasilnya sendiri. Pemangkasan alpha-beta melewati cabang yang tidak dapat mengubah keputusan akhir sehingga jumlah pencarian berkurang.

### Perkembangan fungsi evaluasi

**Fungsi evaluasi** memberikan nilai numerik pada suatu posisi untuk memperkirakan pihak mana yang lebih unggul. Program awal menggunakan heuristik seperti jumlah keping dan nilai petak tertentu, misalnya sudut.

Pada 1990-an, metode pembelajaran mesin digunakan untuk menyesuaikan parameter evaluasi secara otomatis. Pada 1997, program Logistello yang dikembangkan Michael Buro mengalahkan juara dunia saat itu, Takeshi Murakami, dengan skor 6–0 dalam pertandingan enam gim. Hasil tersebut menunjukkan bahwa program Othello terkemuka telah melampaui pemain manusia dalam pertandingan.

## 3. Pola strategi dalam Othello

Strategi Othello tidak hanya menyangkut jumlah keping. Nilai sudut, banyaknya langkah legal, dan susunan petak kosong bergantung pada posisi dan tahap permainan.

### 1. Sudut dan keping stabil

Keping yang ditempatkan di sudut tidak dapat dibalik lagi. Keping semacam ini disebut **keping stabil**. Menguasai sudut sering kali menguntungkan, tetapi urutan langkah untuk mencapainya dan posisi keseluruhan juga perlu dinilai.

### 2. Mobilitas

**Mobilitas** adalah jumlah langkah legal yang tersedia pada suatu posisi. Pada pertengahan permainan, mempertahankan pilihan sendiri dan mengurangi pilihan lawan merupakan gagasan yang umum. Namun, jumlah langkah saja tidak menentukan pihak yang unggul; perhitungan akhir permainan dan kestabilan keping juga penting.

### 3. Petak berisiko: petak X dan C

Petak yang bersebelahan secara diagonal dengan sudut disebut **petak X**; petak yang berada di tepi dan tepat di sebelah sudut disebut **petak C**. Bermain di sana dapat memberi lawan kesempatan mengambil sudut, sehingga langkah tersebut perlu dinilai dengan cermat. Risikonya bergantung pada posisi sekitar; petak-petak ini tidak selalu terlarang.

### 4. Paritas

Dalam permainan akhir, **paritas** mempertimbangkan jumlah petak kosong yang genap atau ganjil di wilayah-wilayah terpisah, beserta giliran pemain. Mendapat langkah terakhir di suatu wilayah dapat menguntungkan, tetapi paritas saja tidak menjamin langkah terakhir atau kemenangan. Langkah legal, hubungan antarwilayah, dan pembalikan keping juga harus dihitung.

## 4. Hasil 2023: solusi lemah Othello

Selama bertahun-tahun, peneliti mempertanyakan apakah permainan sempurna dari posisi awal akan menghasilkan kemenangan Hitam, kemenangan Putih, atau seri.

Pada 2023, makalah Hiroki Takizawa melaporkan **solusi lemah** untuk Othello papan 8 × 8. Makalah tersebut membuktikan bahwa nilai teoretis posisi awal adalah seri jika kedua pihak bermain sempurna. Makalah itu menyajikan catatan permainan optimal dan strategi yang menjamin setidaknya hasil seri jika lawan menyimpang. Hasilnya dinyatakan sebagai seri; makalah tersebut tidak mengklaim jumlah akhir keping tertentu sebesar 32–32.

### Cara pembuktiannya dihitung

Pembuktian itu tidak menghitung seluruh $10^{58}$ catatan permainan yang mungkin. Penulis memperbaiki konfigurasi pencarian alpha-beta, menggunakan program Edax untuk menyelesaikan posisi dengan 36 petak kosong, lalu menggabungkan hasilnya untuk membuktikan nilai posisi awal. Perhitungannya dijalankan pada klaster komputer. Menurut makalah, konfigurasi pencarian membuat jumlah posisi yang diperlukan lebih sedikit daripada perkiraan sebelumnya.

### Kategori permainan yang telah diselesaikan

Penyelesaian permainan sering dibagi ke dalam kategori berikut:
- **Solusi ultra-lemah**: nilai teoretis posisi awal diketahui, tetapi strategi untuk mencapainya belum ditunjukkan.
- **Solusi lemah**: strategi bagi kedua pemain ditunjukkan untuk mencapai nilai teoretis dari posisi awal.
- **Solusi kuat**: nilai dan langkah optimal diketahui untuk setiap posisi yang dapat dicapai.

Makalah tersebut melaporkan solusi lemah, bukan solusi kuat untuk semua posisi yang dapat dicapai. Penulis tidak menyatakan bahwa program selalu mengubah kesalahan lawan menjadi kemenangan. Makalah itu menempatkan hasil ini di antara tantangan besar penyelesaian permainan setelah solusi lemah untuk dam pada 2007.

## 5. AI dan masa depan permainan papan

Mengetahui bahwa permainan sempurna dari posisi awal berakhir seri tidak mengurangi daya tarik Othello. Manusia dan program masih dapat membuat kesalahan, sehingga partai dan kompetisi nyata tetap bermakna.

Hasil ini menunjukkan cara menggabungkan algoritma pencarian dan sumber daya komputasi untuk membuktikan nilai posisi awal dan menyusun strategi. [Algoritma pencarian](/p/search-algorithms-linear-binary-hash-table-principles/) juga digunakan di luar permainan, tetapi teknik untuk menyelesaikan Othello tidak otomatis dapat diterapkan pada penemuan obat, logistik, atau komputasi kuantum. Setiap masalah memerlukan model dan validasinya sendiri.

Mobilitas dan paritas membantu menalar posisi, tetapi keduanya saja tidak menjelaskan jalur permainan sempurna. Solusi lemah memerlukan pencarian dan pembuktian yang eksplisit.

## 6. Referensi

- [Hiroki Takizawa, “Othello is Solved” (2023)](https://arxiv.org/abs/2310.19387)
- [L. V. Allis, “Searching for Solutions in Games and Artificial Intelligence” (1994)](https://doi.org/10.26481/dis.19940923la)
- [Michael Buro, “The Othello Match of the Year: Takeshi Murakami vs. Logistello” (1997)](https://doi.org/10.3233/ICG-1997-20311)

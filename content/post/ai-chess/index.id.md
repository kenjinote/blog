---
title: "Permainan Papan & AI: Aturan Catur, Pola Strategis, dan Evolusi dari Deep Blue ke AlphaZero"
description: "Pelajari sejarah AI catur: dari bilangan Shannon dan pencarian minimax hingga kemenangan Deep Blue 1997, AlphaZero, dan Stockfish NNUE."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
lastmod: 2026-12-22T00:00:00+09:00
---

# Permainan Papan & AI: Aturan Catur, Pola Strategis, dan Evolusi dari Deep Blue ke AlphaZero

Dalam sejarah riset Kecerdasan Buatan (AI), permainan papan telah lama dijuluki sebagai "lalat buah (Drosophila) bagi riset AI": sebuah lingkungan tertutup yang terukur dan ideal untuk membedah rahasia kognisi manusia serta menguji algoritma komputasi mutakhir. Di antara sekian banyak permainan strategi, catur menduduki puncak tertinggi. Sebagai cabang olahraga otak paling populer di dunia, catur telah mendorong tonggak-tonggak krusial dalam ilmu komputer.

Artikel ini menyajikan ulasan terpadu mengenai aturan dasar catur, kompleksitas pohon permainan, pola strategis, serta perjalanan panjang dari fondasi teoretis Claude Shannon, kemenangan bersejarah IBM Deep Blue pada 1997, revolusi pembelajaran mendalam AlphaZero, hingga dominasi mesin saraf hibrida Stockfish NNUE saat ini.

## 1. Aturan Dasar dan Kompleksitas Permainan Catur

Catur adalah permainan dua pemain, zero-sum, berhingga, deterministik, dan berinformasi sempurna. Permainan berlangsung di atas papan kotak-kotak $8 \times 8$ yang terdiri dari 64 petak berwarna gelap dan terang bergantian. Setiap pihak mengendalikan 16 buah catur (Putih melangkah lebih dahulu), dengan tujuan utama menjebak Raja lawan dalam ancaman serang tanpa jalan keluar: **skakmat (Checkmate)**.

### Jenis Buah Catur dan Vektor Gerakan
Masing-masing pihak mengendalikan enam jenis buah dengan karakteristik geometris unik:
- **Raja (King)**: Bergerak satu petak ke arah mana pun. Raja tidak ditangkap; permainan berakhir dengan skakmat.
- **Ratu / Menteri (Queen)**: Buah terkuat; bergerak bebas secara horizontal, vertikal, maupun diagonal sejauh tidak terhalang.
- **Benteng (Rook)**: Bergerak lurus sepanjang baris horizontal dan lajur vertikal.
- **Gajah / Peluncur (Bishop)**: Meluncur secara diagonal, terikat seumur hidup pada petak sewarna.
- **Kuda (Knight)**: Melompat membentuk pola huruf "L" (dua petak lurus dan satu petak menyiku); satu-satunya buah yang mampu melompati buah lain.
- **Pion (Pawn)**: Maju satu petak (boleh dua pada langkah pertamanya) dan menangkap secara diagonal. Pion promosi saat mencapai baris terakhir: baris ke-8 untuk Putih dan baris ke-1 untuk Hitam.

### Tiga Babak dalam Catur
Sebuah duel catur terbagi secara sistematis ke dalam tiga fase:

```mermaid
flowchart TD
    Opening["Pembukaan (The Opening)\nPengembangan perwira, perebutan petak pusat & rokade raja"] --> Middlegame["Babak Tengah (The Middlegame)\nPertarungan taktis, struktur pion & manuver posisi"]
    Middlegame --> Endgame["Babak Akhir (The Endgame)\nKalkulasi eksak, perlombaan promosi pion & aktivitas raja"]
```

1. **Pembukaan (Opening)**: Mengembangkan buah dari posisi awal ke petak aktif, merebut kendali empat petak pusat ($d4, e4, d5, e5$), dan mengamankan Raja lewat rokade. Analisis manusia telah dihimpun ke dalam ensiklopedia teori pembukaan (kode ECO).
2. **Babak Tengah (Middlegame)**: Pertempuran terbuka meletus setelah pengembangan selesai. Fase ini menuntut perpaduan intuisi posisi makro (struktur pion, petak lemah, pos terdepan) dan kalkulasi taktis tajam (pin, fork, serangan tersembunyi, pengorbanan buah).
3. **Babak Akhir (Endgame)**: Mayoritas perwira telah ditukarkan. Promosi pion menjadi kunci mutlak kemenangan. Kalkulasi harus sangat akurat, karena selisih satu tempo langkah menentukan hidup dan mati.

### Kompleksitas Pohon Permainan: Bilangan Shannon

Dalam makalahnya pada 1950, Claude Shannon memperkirakan secara kasar sekitar $10^{120}$ variasi permainan dalam pohon permainan dan sekitar $10^{43}$ susunan bidak di papan. Angka kedua adalah perkiraan kombinatorial, bukan hitungan yang hanya mencakup posisi legal.
$$ \text{Variasi permainan yang mungkin} \approx 10^{120} $$
$$ \text{Perkiraan jumlah susunan bidak} \approx 10^{43} $$
Ini adalah perkiraan kasar yang bergantung pada definisi dan metode penghitungan. Angka tersebut menunjukkan mengapa pencarian menyeluruh atas seluruh pohon permainan tidak praktis, tetapi tidak membuktikan bahwa semua metode komputasi masa depan mustahil menyelesaikan catur. ([Shannon, 1950](https://doi.org/10.1080/14786445008521796))

## 2. Pola Strategis dan Intuisi Grandmaster Manusia

Bagaimana para pecatur terbaik dunia mampu mengatasi ledakan kombinatorika tersebut? Riset psikologi kognitif (Herbert Simon dkk.) menunjukkan bahwa rahasianya terletak pada **pengenalan pola (Pattern Recognition) dan pemilahan informasi (Chunking)**.

Pemain kuat tidak menghitung seluruh kelanjutan legal secara lengkap. Pengalaman dan pengenalan pola membantu mereka memusatkan analisis pada langkah kandidat yang menjanjikan. Tidak ada dasar yang cukup di sini untuk menyebut persentase yang pasti.

Kemampuan catur memadukan dua aspek:
- **Taktik (Tactics)**: Kombinasi langkah paksaan untuk meraih keunggulan materi atau skakmat seketika (pin, garpuan, serangan terbuka).
- **Strategi Posisi (Positional Play)**: Visi jangka panjang, seperti penguasaan lajur terbuka, keunggulan sepasang gajah, dan perusakan struktur pion lawan.

Tantangan terbesar AI selama puluhan tahun adalah bagaimana menerjemahkan intuisi posisi ini ke dalam bahasa komputer.

## 3. Kejutan Deep Blue: Keunggulan Daya Komputasi Kasar

Program catur masa awal mengandalkan **algoritma Minimax** dengan optimasi **pemangkasan Alfa-Beta (Alpha-Beta Pruning)**, yang dipandu oleh **fungsi evaluasi heuristik** manual berbobot numerik.

### Arsitektur Mesin Deep Blue
Pada Mei 1997, superkomputer rancangan IBM **Deep Blue** mencetak rekor dunia dengan menaklukkan Juara Dunia Garry Kasparov dalam duel enam babak ($3\frac{1}{2} - 2\frac{1}{2}$).

Kunci kemenangan Deep Blue bersumber dari kecepatan komputasi paralel masif:
- **Perangkat keras khusus paralel**: Deep Blue menggunakan perangkat keras paralel khusus untuk mengevaluasi banyak langkah. IBM menyebut sekitar 200 juta posisi per detik; jumlah prosesor dan chip catur menggambarkan lapisan sistem yang berbeda. ([IBM: Deep Blue](https://www.ibm.com/history/deep-blue))

- **Pengetahuan catur**: Evaluasinya menggunakan keahlian catur manusia; sistem ini juga memakai basis data pembukaan dan babak akhir. ([IBM: Deep Blue](https://www.ibm.com/history/deep-blue))

### Makna Sejarah dan Keterbatasan
Kekalahan Kasparov menggemparkan dunia. Namun para ilmuwan menyadari: Deep Blue bukanlah kecerdasan umum adaptif. Deep Blue tidak "memahami" konsep catur dan tidak dapat belajar sendiri; ia merupakan puncak dari kehebatan komputasi perangkat keras khusus.

## 4. Pergeseran Paradigma: Lahirnya AlphaZero

Dua puluh tahun setelah Deep Blue, mesin catur terus mengandalkan pencarian alfa-beta pada prosesor standar. Namun pada Desember 2017, Google DeepMind mengumumkan **AlphaZero**, mengubah peta kecerdasan buatan untuk selamanya.

Dalam eksperimen yang diterbitkan, AlphaZero memainkan 100 partai melawan Stockfish 8 dengan waktu satu menit per langkah, mencatat 28 kemenangan, 72 remis, dan tanpa kekalahan. Hasil ini berlaku untuk protokol eksperimen tersebut, bukan peringkat umum semua mesin catur. ([makalah AlphaZero](https://arxiv.org/abs/1712.01815))

### Terobosan Algoritma AlphaZero
AlphaZero merombak seluruh metodologi pendahulunya:

1. **Belajar dari Nol (Tabula Rasa)**: Tanpa buku pembukaan, tanpa data babak akhir, dan tanpa arsip partai manusia—hanya dibekali aturan dasar catur.
2. **Bermain Mandiri (Self-Play)**: Melalui jutaan partai melawan dirinya sendiri, AlphaZero menemukan teori catur dari ketiadaan lewat pembelajaran penguatan (Reinforcement Learning).
3. **Jaringan Saraf Tiruan Ganda**: Jaringan konvolusional mendalam mengevaluasi probabilitas langkah terbaik (**Policy**) sekaligus menaksir peluang kemenangan posisi (**Value**).
4. **Pencarian Pohon Monte Carlo (MCTS)**: Makalah tersebut melaporkan sekitar 80.000 posisi per detik untuk AlphaZero dan sekitar 70 juta untuk Stockfish pada konfigurasi yang diuji. Perangkat keras dan metode evaluasinya berbeda, jadi angka ini bukan perbandingan langsung waktu jalan atau kekuatan bermain. ([makalah AlphaZero](https://arxiv.org/abs/1712.01815))

Gaya bermain AlphaZero memukau komunitas internasional. Para master menggambarkan permainannya sebagai "seni catur dari peradaban lain": ia rela mengorbankan pion dan perwira demi merebut dominasi ruang dan melumpuhkan mobilitas lawan.

## 5. Mesin Catur Modern dan Stockfish NNUE

Stockfish terus dikembangkan sebagai mesin catur sumber terbuka. Stockfish 12 yang dirilis pada 2020 menggabungkan pencarian alpha-beta dengan jaringan evaluasi NNUE. Proyek ini menyoroti efisiensinya pada CPU dan tetap menyediakan evaluasi klasik. Peringkat Elo bergantung pada perangkat keras, kontrol waktu, dan metode pengujian; satu angka bukan peringkat universal. ([Stockfish 12](https://stockfishchess.org/blog/2020/stockfish-12/))

## 6. Kesimpulan: Koevolusi Manusia dan Kecerdasan Buatan

Sejarah AI catur berevolusi dari pemodelan aturan logika manual, penaklukan melalui daya komputasi perangkat keras, hingga otonomi pembelajaran mendalam mandiri.

Saat ini, AI bukan lagi musuh manusia, melainkan mitra dan guru terhebat:
- Para pecatur profesional menganalisis partai dan merancang variasi pembukaan baru bersama mesin catur.
- Langkah-langkah agresif pion sayap ($h4/a4$) yang digali oleh AI menyuntikkan napas segar pada teori pembukaan klasik.
- Pembelajaran mendalam juga digunakan di luar catur, misalnya untuk prediksi struktur protein oleh AlphaFold. Ini bukan penerapan pencarian pohon Monte Carlo dari catur.

Di atas 64 petak hitam-putih, akal budi manusia dan kecerdasan buatan terus berdampingan memperluas batas-batas pengetahuan.

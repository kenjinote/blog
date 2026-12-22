---
title: "Permainan Papan dan AI: Aturan Shogi, Pola Strategis, dan Evolusi Kecerdasan Buatan"
date: "2026-09-24T19:44:38+09:00"
lastmod: 2026-12-22T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Shogi", "Board Games", "Artificial Intelligence"]
slug: "ai-shogi"
---

# Permainan Papan dan AI: Aturan Shogi, Pola Strategis, dan Evolusi Kecerdasan Buatan

Shogi adalah permainan papan tradisional Jepang yang kedalaman dan kerumitannya telah memikat banyak orang selama berabad-abad. Selama bertahun-tahun, shogi juga menjadi tolok ukur penting dalam ilmu komputer, khususnya penelitian kecerdasan buatan (AI). Setelah AI menaklukkan catur, shogi menjadi tantangan besar berikutnya.

Artikel ini menjelaskan aturan dasar dan pola strategis shogi, perkembangan AI untuk permainan ini, serta pengaruhnya saat ini terhadap praktik pemain profesional dan amatir.

## 1. Aturan Dasar dan Keunikan Struktural: Mengapa Shogi Kebal Brute Force

Shogi adalah permainan zero-sum, berhingga, deterministik, dan berinformasi sempurna yang dimainkan oleh dua pemain di atas papan 9x9 petak. Setiap pemain memulai dengan 20 buah bidak. Tujuan akhirnya serupa dengan catur konvensional: melakukan skakmat (*Tsumi*) terhadap Raja lawan (*Osho* atau *Gyokuso*).

Salah satu ciri yang membedakan shogi dari permainan sejenis catur, seperti catur dan xiangqi, adalah aturan bidak tangkapan. Pemain dapat menempatkan kembali bidak yang ditangkap ke papan sebagai bidaknya sendiri. Aturan ini membuat jumlah pilihan yang tersedia meningkat pesat seiring berlangsungnya permainan.

Ada dua ukuran untuk menggambarkan kompleksitas permainan: kompleksitas ruang keadaan dan kompleksitas pohon permainan. Perkiraan untuk shogi adalah:

$$
\text{Kompleksitas Ruang Status} \approx 10^{71}
$$
$$
\text{Kompleksitas Pohon Permainan} \approx 10^{226}
$$

Dibandingkan sebagai acuan, catur diperkirakan memiliki sekitar $10^{47}$ keadaan dan kompleksitas pohon permainan $10^{123}$. Karena bidak yang ditangkap dapat dimainkan kembali, pilihan dalam shogi tetap banyak bahkan menjelang akhir permainan.

```mermaid
flowchart TD
    A["Posisi awal"] --> B["Pembukaan"]
    B --> C["Permainan tengah"]
    C --> D["Babak akhir"]
    D --> E["Skakmat"]
    C -. "Seri karena pengulangan" .-> A
```

## 2. Progresi Permainan dan Pola Strategis

Permainan shogi terbagi menjadi tiga tahap: pembukaan (*Joban*), permainan tengah (*Chuban*), dan babak akhir (*Shuban*). Setiap tahap memiliki pola strategis tersendiri:

### 1. Pembukaan: formasi dan pilihan gaya
Pada pembukaan, pemain menggerakkan bidak dari posisi awal, membangun benteng pertahanan di sekitar raja, dan menyiapkan formasi serangan. Secara umum, gaya bermain dibagi menjadi Benteng Statis dan Benteng Bergerak:

- **Benteng Statis**: benteng tetap di sisi kanan papan, dekat posisi awalnya. Yagura, pertukaran gajah, dan serangan dua sayap adalah beberapa contohnya.
- **Benteng Bergerak**: benteng berpindah ke sisi kiri atau tengah papan. Benteng jalur keempat, Benteng jalur ketiga, dan Benteng Tengah adalah beberapa contohnya.

Benteng seperti Mino dan Anaguma juga penting. Membangun pertahanan yang sesuai dengan gaya pembukaan lawan adalah kunci.

### 2. Permainan tengah: pertukaran bidak dan pandangan menyeluruh
Pada permainan tengah, bidak kedua pemain saling berhadapan berdasarkan formasi yang telah dibangun. Pemain memerlukan pandangan menyeluruh dan kemampuan menghitung variasi:

- **Tesuji**: langkah taktis yang efektif dalam posisi tertentu. Contohnya adalah menyerang dengan pion dan taktik Benteng Silang; ada banyak pola lainnya.
- **Nilai dan keaktifan bidak**: posisi ditentukan bukan hanya oleh jumlah bidak bernilai tinggi yang dimiliki, tetapi juga oleh seberapa efektif bidak di papan dan apakah ada bidak yang tidak aktif.

Pemain harus menentukan kapan memulai pertarungan dan bagaimana menanggapi serangan lawan.

### 3. Babak akhir: perhitungan kecepatan dan skakmat
Babak akhir adalah perlombaan untuk menskakmat raja lawan sambil menjaga raja sendiri. Kecepatan relatif sangat penting.

- **Perhitungan kecepatan**: pemain membandingkan jumlah langkah yang diperlukan untuk menskakmat raja lawan dengan jumlah langkah untuk menskakmat lawan atau menyelamatkan rajanya sendiri. Tujuannya menemukan urutan langkah yang menang, bahkan dengan selisih satu langkah.
- **Tsumi dan hisshi**: *tsumi* adalah posisi skakmat. *Hisshi* adalah posisi ketika tidak ada pertahanan yang dapat mencegah skakmat berikutnya. Untuk mengenalinya, pemain harus menghitung variasi dengan tepat.

## 3. Perkembangan AI untuk shogi: dari pencarian menyeluruh hingga deep learning

Sejarah AI untuk shogi mencerminkan kemajuan ilmu komputer. Setelah program catur IBM, Deep Blue, mengalahkan juara dunia pada 1997, banyak peneliti mulai mengembangkan program shogi.

### Program awal dan penyesuaian manual fungsi evaluasi
Program shogi awal terdiri atas fungsi evaluasi yang memberi nilai numerik pada posisi dan [algoritma pencarian](/p/search-algorithms-linear-binary-hash-table-principles/) untuk memeriksa posisi berikutnya. Metode pencariannya mencakup minimax dan pemangkasan alpha-beta yang membuatnya lebih efisien.

Pengembang dan pemain yang membantu menyesuaikan parameter fungsi evaluasi secara manual. Cara ini memiliki keterbatasan dalam menilai posisi shogi yang rumit secara akurat.

### Bonanza: penggunaan pembelajaran mesin
Program Bonanza yang muncul pada 2005 menjadi perubahan penting. Program ini menggunakan catatan pertandingan profesional dan pembelajaran mesin untuk mengoptimalkan bobot fungsi evaluasi secara otomatis. Metode ini dikenal sebagai Metode Bonanza.

Kemampuan program dalam menilai posisi pun meningkat. Pendekatan ini menjadi rujukan bagi pengembangan program shogi berikutnya.

### Denou-sen dan kemenangan AI
Pada 2010-an, program shogi mendekati tingkat pemain profesional terbaik. Dalam pertandingan resmi antara profesional dan program, AI mulai mengalahkan pemain profesional. Pada 2017, Amahiko Sato, Meijin saat itu, kalah dari Ponanza.

### AlphaZero dan hadirnya deep learning
AlphaZero, yang dikembangkan Google DeepMind, mempelajari aturan dan meningkatkan kemampuannya dengan bermain melawan dirinya sendiri melalui pembelajaran penguatan. Dalam beberapa jam, program ini mengalahkan elmo, salah satu program shogi terkuat pada masa itu ([makalah penelitian](https://doi.org/10.1126/science.aar6404)).

Kini, program seperti Suisho dan dlshogi menggunakan evaluasi berbasis deep learning dan dikembangkan secara terbuka. Program tersebut dapat bermain pada tingkat tinggi di komputer pribadi biasa.

## 4. Perubahan yang dibawa AI ke dunia shogi

Setelah AI melampaui manusia, peran pemain profesional berubah dari berusaha mengalahkan AI menjadi belajar dan berkembang bersamanya. Kehadiran AI membawa beberapa perubahan pada shogi masa kini.

### 1. Peninjauan kembali teori pembukaan
Evaluasi AI menunjukkan bahwa beberapa langkah yang dianggap merugikan atau di luar teori dapat efektif. Misalnya, program cenderung menyukai posisi seimbang dengan raja yang tidak terlalu terlindungi dan peluang untuk melakukan serangan balik, dibandingkan pertahanan yang sangat rapat. Strategi lama kembali dinilai dan strategi baru muncul dari analisis AI.

### 2. Sarana belajar yang penting
Mulai dari siswa Shoreikai, lembaga pelatihan calon profesional, hingga pemain bergelar terbaik, AI umum digunakan untuk belajar. Setelah pertandingan, pemain menganalisis kesalahan dan langkah bagus yang terlewat, lalu mempersiapkan pertandingan berikutnya. Tingkat kesesuaian dengan langkah yang disarankan AI juga dapat menjadi salah satu ukuran kemampuan.

### 3. Apresiasi baru terhadap permainan manusia
AI juga membuat orang kembali menghargai permainan manusia: tekanan waktu, ketegangan psikologis, dan keputusan intuitif merupakan bagian dari daya tariknya. Meski AI menunjukkan langkah terbaik, cara pemain berpikir dan mengambil keputusan tetap menarik untuk diamati.

## 5. Kesimpulan: AI dan masa depan permainan papan

Hubungan shogi dan AI menunjukkan sejarah panjang tantangan teknis sekaligus contoh hidup berdampingan antara manusia dan mesin. AI adalah alat yang kuat untuk mempelajari permainan, dan kehadirannya tidak mengurangi daya tarik shogi. Sebagai guru dan rekan belajar baru, AI justru mempercepat perkembangan shogi.

Perkembangan AI untuk shogi kelak mungkin membantu menyelesaikan persoalan masyarakat yang rumit, seperti dalam bidang medis, keuangan, dan kendaraan otonom. Kecerdasan yang dikembangkan di dunia terbatas di atas papan dapat membantu memperkaya masyarakat.

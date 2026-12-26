---
title: "Permainan papan dan AI: Catur dari Deep Blue hingga kini"
description: "Gambaran aturan dan kompleksitas catur serta rancangan Deep Blue, AlphaZero, dan Stockfish, dengan konteks untuk angka dan perbandingan yang dilaporkan."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
---

# Permainan papan dan AI: Catur dari Deep Blue hingga kini

Permainan papan telah lama digunakan dalam riset kecerdasan buatan (AI) untuk mempelajari pencarian dan pengambilan keputusan. Catur adalah permainan dua pemain, jumlah-nol, deterministik, dan berinformasi sempurna; permainan ini menjadi topik penting dalam sejarah AI. Artikel ini menguraikan aturan dasar dan fase strateginya, lalu membandingkan rancangan Deep Blue, AlphaZero, dan Stockfish berdasarkan sumber primer.

## 1. Aturan dan struktur permainan catur

Catur dimainkan di papan 8 × 8. Setiap pemain memulai dengan 16 buah, dan Putih bergerak lebih dahulu. Tujuannya adalah melakukan skakmat terhadap raja lawan: raja diserang dan tidak ada langkah legal untuk menghilangkan ancaman tersebut.

### Jenis buah dan cara bergerak
Ada enam jenis buah catur dengan aturan gerak masing-masing:
- **Raja**: Bergerak satu petak ke segala arah, tetapi tidak boleh menuju petak yang diserang buah lawan.
- **Ratu**: Bergerak sejauh apa pun secara vertikal, horizontal, atau diagonal selama jalurnya kosong.
- **Benteng**: Bergerak sejauh apa pun secara vertikal atau horizontal di jalur yang kosong.
- **Gajah**: Bergerak sejauh apa pun secara diagonal di jalur yang kosong.
- **Kuda**: Bergerak dua petak secara horizontal atau vertikal, lalu satu petak tegak lurus. Kuda dapat melompati buah lain.
- **Pion**: Bergerak maju satu petak, atau dua petak dari posisi awal jika diizinkan, dan menangkap satu petak secara diagonal ke depan. Aturan khususnya mencakup en passant dan promosi di baris terakhir menjadi ratu, benteng, gajah, atau kuda.

### Tiga fase permainan

```mermaid
flowchart TD
    Opening["Pembukaan (Fase 1)\nMengembangkan buah, menguasai pusat, menjaga raja"] --> Middlegame["Pertengahan (Fase 2)\nTaktik, rencana posisi, dan terobosan pion"]
    Middlegame --> Endgame["Akhir (Fase 3)\nPromosi, raja aktif, dan perhitungan cermat"]
```

1. **Pembukaan**: Pemain mengembangkan buah, memperebutkan petak pusat seperti d4, e4, d5, dan e5, serta sering melakukan rokade untuk menjaga raja. Berabad-abad permainan telah menghasilkan teori pembukaan yang luas.
2. **Pertengahan permainan**: Buah-buah yang telah berkembang saling berhadapan. Rencana posisi tentang struktur pion, pos terdepan, dan petak lemah berpadu dengan taktik seperti kombinasi dan pengorbanan.
3. **Akhir permainan**: Banyak buah telah ditukar. Pion dan raja yang aktif menjadi sangat penting; promosi dapat menentukan hasil permainan.

### Kompleksitas pohon permainan: perkiraan Shannon

Dalam makalah tahun 1950, Claude Shannon menggunakan perkiraan rata-rata jumlah langkah yang tersedia untuk memperkirakan sekitar $10^{120}$ variasi dalam pohon permainan dari posisi awal. Angka ini merupakan perkiraan, bukan hitungan partai yang benar-benar dimainkan. Makalah itu juga memberikan perkiraan sederhana sekitar $10^{43}$ kemungkinan susunan buah. Posisi catur lengkap turut mencatat informasi seperti giliran pemain, hak rokade, dan hak en passant.

Perkiraan ini menjelaskan mengapa pencarian menyeluruh tidak praktis. Perkiraan tersebut bukan bukti matematis bahwa catur tidak dapat diselesaikan.

## 2. Pola strategis dan penilaian manusia

Bagaimana pemain menghadapi banyaknya kemungkinan langkah? Pengalaman dan pengenalan pola membantu mereka menemukan rencana dan langkah kandidat yang relevan tanpa memeriksa semua kelanjutan legal.

Strategi catur menggabungkan dua sisi yang berkaitan:
- **Taktik**: Rangkaian pendek yang memaksa dan dapat memenangkan materi atau berujung skakmat. Motif umum mencakup pin, garpu, serangan terbuka, dan pengalihan.
- **Permainan posisi**: Rencana jangka panjang terkait struktur pion, pos terdepan, lajur terbuka, pasangan gajah, dan keselamatan raja.

Dalam sebagian besar sejarah AI catur, peneliti berupaya menggabungkan pencarian dengan penilaian atas ciri-ciri posisi.

## 3. Deep Blue: pencarian dan perangkat keras khusus

Program catur awal menggunakan **algoritma minimax** dan **pemangkasan alpha-beta**, yaitu optimasi yang melewati cabang yang tidak dapat memengaruhi hasil, bersama **fungsi evaluasi** yang memberi nilai pada posisi. Metode ini termasuk keluarga [algoritma pencarian](/p/search-algorithms-linear-binary-hash-table-principles/).

### Rancangan Deep Blue

Pada 1997, Deep Blue buatan IBM mengalahkan juara dunia bertahan Garry Kasparov dengan skor 3,5–2,5 dalam pertandingan enam gim. Deep Blue menjadi komputer pertama yang mengalahkan juara dunia bertahan dalam pertandingan dengan kondisi turnamen standar.

Deep Blue memadukan komputer paralel dengan chip catur khusus dan rata-rata menelusuri sekitar 200 juta posisi per detik. Sistem ini juga menggunakan fungsi evaluasi yang dirancang manusia, basis data pembukaan, dan basis data akhir permainan. Rancangannya menggabungkan pencarian berskala besar dengan evaluasi khusus dan pengetahuan catur tersimpan.

### Makna hasil tersebut dan batasnya

Pertandingan itu menunjukkan kemampuan komputasi dalam satu ranah permainan tertentu. Deep Blue tidak mempelajari kebijakan langkah melalui permainan mandiri; sistem ini memadukan pencarian, evaluasi rancangan manusia, dan perangkat keras khusus. Kemenangan dalam catur tidak sama dengan tercapainya kecerdasan umum.

## 4. Pendekatan AlphaZero yang berbeda

Setelah Deep Blue, riset terus menggabungkan jaringan saraf dan pembelajaran penguatan dengan pencarian. AlphaZero adalah salah satu contohnya.

Makalah AlphaZero tahun 2017 melaporkan 28 kemenangan, 72 remis, dan tanpa kekalahan bagi AlphaZero dalam evaluasi 100 gim melawan Stockfish. Setiap program mendapat satu menit per langkah. AlphaZero berjalan pada satu mesin dengan empat TPU, sedangkan Stockfish memakai 64 utas dan hash 1 GB. Perbandingan ini berlaku untuk kondisi eksperimen khusus dalam makalah dan tidak dapat langsung digeneralisasi ke perangkat keras atau batas waktu yang berbeda.

### Cara kerja AlphaZero

AlphaZero diberi aturan permainan, bukan pengetahuan catur khusus dari manusia, lalu mempelajari kebijakan langkah dan perkiraan nilai melalui pembelajaran penguatan dari permainan mandiri.

1. **Belajar melalui permainan mandiri**: AlphaZero belajar dari banyak gim melawan dirinya sendiri dan memperbarui perkiraan kebijakan serta nilai berdasarkan hasil permainan.
2. **Jaringan saraf dan pencarian**: Jaringan memperkirakan nilai posisi dan kebijakan langkah yang menjanjikan untuk memandu pencarian. Dalam kondisi yang dilaporkan makalah, AlphaZero menelusuri sekitar 80.000 posisi per detik, sedangkan Stockfish sekitar 70 juta. Ini adalah laju pencarian eksperimen; angka tersebut tidak berarti sistem bernalar seperti manusia.
3. **Pencarian pohon Monte Carlo (MCTS)**: Metode ini menggabungkan perkiraan kebijakan dan nilai serta memprioritaskan cabang yang menjanjikan. Hasil bergantung antara lain pada jaringan, perangkat keras, dan lama pencarian.

Permainan AlphaZero mencakup langkah yang menekankan aktivitas buah dan faktor posisi, sehingga menarik perhatian peneliti dan pemain. Langkah-langkah tersebut perlu dipahami sebagai hasil pembelajaran dan pencarian, bukan bukti intuisi manusia atau aturan strategi universal.

## 5. Mesin modern dan Stockfish

Hasil AlphaZero tidak membuat mesin berbasis pencarian menjadi usang. Stockfish terus menggabungkan pencarian alpha-beta dengan evaluasi jaringan saraf.

Stockfish 12 memperkenalkan evaluasi NNUE pada 2020 dan menggabungkannya dengan pencarian alpha-beta. Pada September 2026, Stockfish 19 mengumumkan jaringan SFNNv16 dan pembaruan metode pelatihannya. Stockfish tetap termasuk mesin terkuat, tetapi peringkat bergantung pada kondisi kompetisi dan perangkat keras. Tidak tepat pula untuk menyatakan bahwa NNUE selalu mengungguli pendekatan pembelajaran mendalam murni.

## 6. Kesimpulan: manusia dan mesin catur

AI catur berkembang melalui pendekatan yang berbeda, dari pencarian dengan fungsi evaluasi rancangan manusia hingga sistem yang menggabungkan pembelajaran permainan mandiri, jaringan saraf, dan pencarian.

Mesin digunakan untuk menganalisis partai dan mempelajari pembukaan. Analisisnya dapat membantu riset, tetapi tidak otomatis menggantikan kemampuan atau pemahaman manusia. Langkah kandidat perlu ditafsirkan dengan mempertimbangkan batas waktu, pengaturan, dan evaluasi mesin.

Pencarian, pembelajaran penguatan, dan jaringan saraf yang dikembangkan dalam AI permainan memiliki penerapan di bidang lain. Namun, hasil di catur tidak dapat langsung diterapkan pada penemuan obat atau prakiraan cuaca; setiap bidang memerlukan data, tujuan, dan metode validasinya sendiri.

## 7. Referensi

- [Peraturan Catur FIDE](https://handbook.fide.com/chapter/E012023)
- [Claude Shannon, “Programming a Computer for Playing Chess” (1950)](https://people.math.harvard.edu/~knill/various/queengambit/shannon_chess.pdf)
- [IBM: Deep Blue](https://www.ibm.com/history/deep-blue)
- [Silver dkk., “Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm”](https://arxiv.org/abs/1712.01815)
- [Stockfish 12: pengenalan NNUE](https://stockfishchess.org/blog/2020/stockfish-12/)
- [Rilis Stockfish 19](https://stockfishchess.org/blog/2026/stockfish-19/)

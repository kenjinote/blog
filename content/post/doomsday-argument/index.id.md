---
title: "Argumen Kiamat: Dapatkah urutan kelahiran menjelaskan masa depan umat manusia?"
image: "eyecatch.jpg"
date: 2026-09-14T00:00:51+09:00
description: "Pembahasan probabilistik Argumen Kiamat tentang urutan kelahiran dan seleksi pengamat, termasuk asumsi serta batas kesimpulannya."
categories: ["probability-theory", "thought-experiment", "philosophy"]
tags: ["Inferensi Bayesian", "Argumen Hari Kiamat", "Doomsday Argument", "Matematika"]
slug: "doomsday-argument"
---

## 1. Pendahuluan: Apakah Kita Hidup pada Zaman yang “Istimewa”?

Argumen Kiamat (Doomsday Argument) membahas kapan manusia akan punah melalui urutan kelahiran seorang pengamat, dengan menggunakan probabilitas, inferensi Bayesian, dan seleksi pengamat. Argumen ini tidak langsung menentukan tanggal kepunahan; hasilnya bergantung pada cara pengamat disampel, kelas referensi yang dipilih, dan prior yang digunakan.

Pembahasannya berkaitan dengan karya Brandon Carter dan John Leslie. Argumen delta-t J. Richard Gott merupakan gagasan terpisah yang membahas posisi waktu pengamatan di sepanjang masa hidup suatu objek.

Artikel ini menjelaskan model sederhana tersebut dan perdebatan di sekitarnya, sekaligus batas kesimpulan yang dapat ditarik.

## 2. Latar Belakang: Prinsip Copernicus dan Seleksi Pengamat

Secara umum, Prinsip Copernicus menyatakan bahwa posisi kita belum tentu istimewa. Namun, prinsip itu sendiri tidak membuktikan bahwa urutan kelahiran merupakan sampel acak. Dalam beberapa versi Argumen Kiamat, anggapan tersebut merupakan asumsi tambahan yang diperdebatkan.

Population Reference Bureau (PRB) memperkirakan sekitar 117 miliar manusia dari spesies kita telah lahir hingga 2022; estimasi ini bergantung pada asumsi tentang populasi dan angka kelahiran masa lalu. Di sini $n \approx 1.17 \times 10^{11}$ digunakan sebagai ilustrasi, bukan urutan kelahiran persis siapa pun.

Penalaran ini menghubungkan urutan kelahiran yang diasumsikan dengan jumlah kelahiran total dalam beberapa skenario. Bobot bukti bergantung pada aturan pemilihan pengamat, kelas referensi, dan prior, sehingga kesimpulan itu tidak mengikuti dari Prinsip Copernicus saja.

## 3. Analogi Guci untuk Menjelaskan Urutan Kelahiran

Contoh guci berikut adalah analogi skematis untuk membandingkan likelihood berdasarkan urutan kelahiran; contoh ini tidak diatribusikan kepada penulis tertentu.

Ada guci tertutup dengan dua kemungkinan: guci kecil berisi 10 bola bernomor 1 sampai 10, atau guci besar berisi 1.000 bola bernomor 1 sampai 1.000. Jika bola yang diambil secara acak bernomor 7, likelihood pengamatan itu adalah $1/10$ untuk guci kecil dan $1/1.000$ untuk guci besar. Dengan prior yang sama, pengamatan tersebut mendukung guci kecil dalam model ini.

Sebagai analogi, misalkan urutan kelahiran sekitar $1.17 \times 10^{11}$ atau 117 miliar. Skenario kecil menetapkan total kelahiran $2 \times 10^{11}$, sedangkan skenario besar $2 \times 10^{13}$. Dengan prior sama dan sampling seragam, urutan yang diasumsikan itu mendukung hipotesis dengan lebih sedikit total kelahiran. Ini contoh bersyarat, bukan pengukuran probabilitas kepunahan.

```mermaid
graph TD
    A["Ambil bola secara acak"] --> B{"Amati angka 7"}
    B --> C["Guci kecil: P=1/10"]
    B --> D["Guci besar: P=1/1000"]
    C --> E["Dengan prior sama, guci kecil didukung dalam model ini"]
    D --> E
```

## 4. Formulasi Matematika Menggunakan Inferensi Bayesian

Mari kita formulasikan intuisi ini secara matematis dengan ketat menggunakan **inferensi Bayesian**. [Teorema Bayes](https://kenji.blog/id/p/bayes-theorem/) adalah teorema yang menunjukkan bagaimana kita harus memperbarui probabilitas suatu hipotesis (probabilitas posterior) ketika ada bukti baru (data observasi) yang diperoleh.

$$ P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)} $$

Di sini, setiap variabel memiliki arti sebagai berikut:
*   $H$ : Hipotesis yang sedang dipertimbangkan (Hypothesis)
*   $E$ : Bukti yang diamati (Evidence)
*   $P(H)$ : Probabilitas prior (Probabilitas hipotesis sebelum melihat bukti)
*   $P(E|H)$ : Likelihood (Probabilitas bukti tersebut diamati jika hipotesis tersebut benar)
*   $P(H|E)$ : Probabilitas posterior (Probabilitas hipotesis setelah mempertimbangkan bukti)

Misalkan $N$ adalah total kelahiran manusia dalam skenario dan $n$ adalah urutan kelahiran yang diamati.
Untuk penyederhanaan di sini, kita asumsikan hanya ada 2 hipotesis yang bersaing.

*   $H_{DOOM}$: Dalam model ini, total kelahiran dibatasi pada $N_{DOOM}=2 \times 10^{11}$ (200 miliar kelahiran).
*   $H_{BOOM}$: Dalam model ini, total kelahiran adalah $N_{BOOM}=2 \times 10^{13}$ (20 triliun kelahiran).

Bukti $E$ adalah fakta bahwa "urutan kelahiran Anda $n$ adalah sekitar $1.17 \times 10^{11}$ (117 miliar)".

Kita asumsikan bahwa probabilitas prior sebelum memperoleh informasi adalah sama.
$$ P(H_{DOOM}) = P(H_{BOOM}) = 0.5 $$

Selanjutnya, likelihood $P(E|H)$ dihitung dengan asumsi pemilihan pengamat yang seragam dalam kelas referensi yang ditetapkan. Ini merupakan premis model yang sejalan dengan versi tertentu dari SSA; asumsi tersebut tidak diturunkan dari Prinsip Copernicus dan masih diperdebatkan.

$$ P(n | H_{DOOM}) = \frac{1}{N_{DOOM}} = \frac{1}{2 \times 10^{11}} $$
$$ P(n | H_{BOOM}) = \frac{1}{N_{BOOM}} = \frac{1}{2 \times 10^{13}} $$

Dengan menggunakan ini, kita menghitung probabilitas posterior untuk $H_{DOOM}$. Jika kita menjabarkan [Teorema Bayes](https://kenji.blog/id/p/bayes-theorem/) menggunakan Hukum Probabilitas Total, hasilnya adalah sebagai berikut:

$$ P(H_{DOOM} | n) = \frac{P(n | H_{DOOM}) P(H_{DOOM})}{P(n | H_{DOOM}) P(H_{DOOM}) + P(n | H_{BOOM}) P(H_{BOOM})} $$

Substitusikan nilai-nilai tersebut untuk melanjutkan perhitungan.

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}} \times 0.5}{\frac{1}{2 \times 10^{11}} \times 0.5 + \frac{1}{2 \times 10^{13}} \times 0.5} $$

Coret $0.5$ dari pembilang dan penyebut, lalu sederhanakan.

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}}}{\frac{1}{2 \times 10^{11}} + \frac{1}{2 \times 10^{13}}} $$

Kalikan kedua ruas dengan $2 \times 10^{11}$.

$$ P(H_{DOOM} | n) = \frac{1}{1 + \frac{2 \times 10^{11}}{2 \times 10^{13}}} = \frac{1}{1 + \frac{1}{100}} = \frac{1}{1.01} \approx 0.9901 $$

Dalam model terbatas ini, nilai posterior $H_{DOOM}$ sekitar 99% hanya dengan dua hipotesis, prior yang sama, dan pengambilan urutan kelahiran secara seragam. Perubahan asumsi dapat mengubah hasilnya; angka ini bukan pengukuran probabilitas kepunahan manusia di dunia nyata.

```mermaid
pie
    title Probabilitas Prior (Sebelum Observasi)
    "H_DOOM (model ilustratif terbatas)" : 50
    "H_BOOM (Kemakmuran Jangka Panjang)" : 50
```
```mermaid
pie
    title Probabilitas Posterior (Setelah Mempertimbangkan Bukti n=117 miliar)
    "H_DOOM (model ilustratif terbatas)" : 99
    "H_BOOM (Kemakmuran Jangka Panjang)" : 1
```

## 5. Argumen delta-t J. Richard Gott

Argumen delta-t Gott berbeda dari penalaran berdasarkan urutan kelahiran. Argumen ini mengasumsikan waktu pengamatan dipilih secara acak dan seragam dari seluruh masa hidup objek. Saat mengunjungi Tembok Berlin pada 1969, Gott telah melewati $t_{past}=8$ tahun sejak tembok itu dibangun.

Jika waktu kunjungan berada pada rentang tengah 95% dari keseluruhan masa hidup tembok, model tersebut menghasilkan rentang sisa waktu berikut:

$$ 0.025 \leq \frac{t_{past}}{t_{past}+t_{future}} \leq 0.975 $$

Dengan menyelesaikan pertidaksamaan untuk $t_{future}$, diperoleh:

$$ \frac{1}{39}t_{past} \leq t_{future} \leq 39t_{past} $$

Untuk Tembok Berlin, rentangnya sekitar 0,2 hingga 312 tahun. Tembok itu runtuh 20 tahun kemudian. Namun, satu contoh yang diketahui secara retrospektif dan kebetulan berada dalam rentang tersebut tidak membuktikan akurasi atau kalibrasi umum metode ini.

Sebagai ilustrasi saja, jika asumsi yang sama diterapkan pada masa keberadaan Homo sapiens, bukti fosil menunjukkan spesies ini telah ada setidaknya sekitar 300.000 tahun. Dengan pembulatan $t_{past}=300{,}000$ tahun, rentangnya menjadi:

$$ \frac{300,000}{39} \leq t_{future} \leq 39 \times 300,000 $$

atau sekitar 7.692 hingga 11,7 juta tahun: $$ 7,692 \leq t_{future} \leq 11,700,000 $$

Rentang ini bersyarat pada model waktu pengamatan acak dan seragam. Ini bukan bukti bahwa manusia memiliki peluang 95% untuk punah dalam rentang itu, dan bukan ramalan tanggal kepunahan.

```mermaid
graph LR
    A["Awal masa hidup objek"] --> B["Waktu pengamatan: t_past"] --> C["Akhir masa hidup: t_past + t_future"]
    B --- D["Rentang tengah 95% waktu pengamatan, dengan asumsi sampling seragam"]
```

## 6. Sanggahan Terhadap Argumen Hari Kiamat: SSA dan SIA

Ada dua asumsi berbeda di sini tentang bukti yang berkaitan dengan diri sendiri dan pemilihan pengamat.

### Asumsi Sampling Diri (SSA: Self-Sampling Assumption)
Secara ringkas, SSA memperlakukan orang yang bernalar seolah-olah dipilih secara acak dari kelas referensi pengamat yang ditentukan. Ini memungkinkan perbandingan likelihood urutan kelahiran, tetapi aturan sampling dan pilihan kelas referensi masih diperdebatkan.

### Asumsi Indikasi Diri (SIA: Self-Indication Assumption)
SIA adalah prinsip lokasi diri: dengan hal lain setara, bukti bahwa kita ada mendukung hipotesis yang memuat lebih banyak pengamat. Prinsip ini tidak seharusnya disederhanakan menjadi klaim bahwa kita diambil dari himpunan semua pengamat yang “mungkin”.

Dalam model terbatas ini, pembobotan prior dengan $N$ dan penggunaan likelihood urutan yang sama menghapus faktor ukuran populasi; akibatnya, urutan kelahiran tidak lagi mengubah probabilitas relatif. Ini adalah hasil untuk model ini. Perdebatan tentang memilih SSA atau SIA dan menangani kelas referensi tak terhingga masih berlangsung.

$$ P_{SIA}(H_{BOOM}) \propto N_{BOOM} \times P(H_{BOOM}) $$
$$ P_{SIA}(H_{DOOM}) \propto N_{DOOM} \times P(H_{DOOM}) $$

## 7. Masalah Kelas Referensi (The Reference Class Problem)

Kritik utama lain terhadap Argumen Hari Kiamat adalah mengenai definisi **Kelas Referensi (Reference Class)**.

Dalam perhitungan sejauh ini, kita menghitung diri kita sebagai "satu dari seluruh 'umat manusia' yang pernah lahir". Namun, batas definisi dari "umat manusia (pengamat)" ini mencakup apa saja?

*   Apakah spesies kerabat dekat yang telah punah seperti Neanderthal juga harus dimasukkan?
*   Di masa depan, jika umat manusia berevolusi menjadi "Posthuman" melalui manipulasi genetik atau sibernetika, haruskah mereka juga dimasukkan ke dalam hitungan?
*   Apakah kehidupan ekstraterestrial, atau kecerdasan buatan (AI) yang memiliki kesadaran tingkat tinggi, termasuk dalam kelas referensi sebagai "pengamat"?

Penafsiran hasil dapat berubah ketika kelas referensi berubah. Apakah posthuman atau AI di masa depan termasuk dalam kelas yang sama masih diperdebatkan; pilihan kelas saja tidak menentukan apakah skenarionya berarti kepunahan total atau peralihan ke bentuk lain.

```mermaid
graph TD
    subgraph "Perbedaan Berdasarkan Pengaturan Kelas Referensi"
        A["Sebagai apa kita menghitung diri kita?"] -->|"Hanya Homo Sapiens"| B["N = 117 miliar\n(urutan kelahiran ilustratif)"]
        A -->|"Seluruh eksistensi yang memiliki kesadaran"| C["N skala kosmis\n(perbandingan berubah sesuai kelas)"]
        A -->|"Manusia modern + Posthuman"| D["N = Sangat besar\n(Kemungkinan evolusi)"]
    end
```

## 8. Asumsi, Cakupan, dan Sumber

- Nilai sekitar 99% pada bagian 4 hanya muncul dalam model terbatas dengan dua hipotesis, prior yang sama, dan sampling urutan kelahiran secara seragam. Prior, kelas referensi, atau aturan pemilihan pengamat yang berbeda dapat mengubah hasilnya. Nilai tersebut bukan pengukuran probabilitas kepunahan nyata.
- Argumen delta-t Gott berkaitan, tetapi terpisah dari Argumen Kiamat. Rentang 95% bergantung pada asumsi waktu pengamatan dipilih secara seragam sepanjang masa hidup objek. Contoh Tembok Berlin adalah satu kasus retrospektif, bukan bukti kalibrasi.
- Estimasi PRB sekitar 117 miliar kelahiran hingga 2022 bergantung pada sejumlah asumsi. Bukti fosil menunjukkan Homo sapiens telah ada setidaknya sekitar 300.000 tahun. Angka yang dibulatkan di sini hanya ilustrasi, bukan urutan individu yang persis atau ramalan.

[FAQ Argumen Kiamat oleh Nick Bostrom](https://anthropic-principle.com/faq/) · [J. Richard Gott, Nature (1993)](https://doi.org/10.1038/363315a0) · [Population Reference Bureau: How Many People Have Ever Lived?](https://www.prb.org/news/how-many-people-have-ever-lived-on-earth/) · [Smithsonian: Homo sapiens](https://humanorigins.si.edu/evidence/human-fossils/species/homo-sapiens)


## 9. Kesimpulan: Bagaimana Menyikapi Argumen Kiamat?

Argumen Kiamat adalah perdebatan dalam teori probabilitas dan filsafat tentang seleksi pengamat dan posisi diri. Argumen ini tidak membuktikan kapan manusia akan punah. Nilainya terletak pada penjelasan asumsi yang menopang penalaran tersebut; risiko nyata perlu dinilai secara terpisah berdasarkan bukti.

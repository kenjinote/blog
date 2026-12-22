---
title: "Keajaiban Fisika: Cara Kerja LED dan Kisah Pengembangan LED Biru"
description: "Prinsip fisika emisi cahaya LED dan sejarah pengembangan LED biru yang diakui dengan Hadiah Nobel."
slug: "physics-led-mechanism"
date: "2026-09-23T02:00:00+09:00"
image: eyecatch.jpg
categories:
    - "science"
    - "physics"
tags:
    - "physics"
    - "led"
    - "semiconductor"
    - "nobel-prize"
---

## Pendahuluan

LED (dioda pemancar cahaya) telah menjadi bagian penting kehidupan modern. LED menerangi lampu lalu lintas dan berbagai perangkat penerangan, serta digunakan pada layar ponsel pintar dan televisi. Hingga beberapa dekade lalu, lampu pijar dan lampu fluoresen masih menjadi sumber penerangan utama. Kehadiran LED membawa perubahan besar. Bagaimana chip semikonduktor sekecil itu dapat memancarkan cahaya yang terang sekaligus efisien?

Artikel ini menjelaskan mekanisme emisi cahaya LED dari sudut pandang fisika. Artikel ini juga mengulas kisah luar biasa pengembangan LED biru, yang dahulu dianggap mustahil diwujudkan pada abad ke-20, serta perjalanan para peneliti Jepang yang berkontribusi terhadap pencapaiannya.

## 1. Apa itu LED? Perbedaan utama dari lampu pijar dan lampu fluoresen

Mari kita lihat terlebih dahulu bagaimana LED (Light Emitting Diode) berbeda dari perangkat pemancar cahaya tradisional.

### Cara kerja lampu pijar: radiasi termal

Lampu pijar yang dibuat praktis oleh Edison mengalirkan arus listrik melalui filamen, misalnya tungsten, lalu memanaskannya hingga sekitar 3.000 derajat melalui pemanasan Joule. Filamen tersebut memancarkan cahaya melalui fenomena fisika yang disebut radiasi termal (radiasi benda hitam). Cahayanya terasa hangat, tetapi lebih dari 90% energi listrik yang digunakan terbuang sebagai panas sehingga efisiensi energinya sangat rendah.

### Cara kerja lampu fluoresen: pelepasan muatan dan fluoresensi

Lampu fluoresen berisi gas merkuri di dalam tabung kaca. Tegangan tinggi antara elektroda menimbulkan pelepasan muatan listrik. Proses ini mengeksitasi atom merkuri sehingga memancarkan sinar ultraviolet. Lapisan bahan fluoresen pada bagian dalam tabung menyerap sinar tersebut dan mengubahnya menjadi cahaya tampak. Prosesnya berlangsung dalam dua tahap. Lampu fluoresen lebih efisien daripada lampu pijar, tetapi menggunakan merkuri beracun, dapat memerlukan waktu untuk menyala, dan memiliki umur pakai yang relatif pendek.

### Cara kerja LED: elektroluminesensi

LED memanfaatkan fenomena yang disebut elektroluminesensi (EL). LED menghasilkan sangat sedikit panas dan mengubah energi listrik secara langsung menjadi energi cahaya. LED tidak memiliki filamen yang dapat putus dan tidak menggunakan merkuri. Karena itu, LED dapat mencapai efisiensi energi yang sangat tinggi dan umur pakai yang panjang, umumnya sekitar 40.000 jam.

## 2. Inti LED: fisika semikonduktor

Untuk memahami mekanisme emisi cahaya LED, kita perlu mengetahui dasar semikonduktor yang dipelajari dalam mekanika kuantum dan fisika zat padat.

### Apa itu semikonduktor?

Berdasarkan kemudahan mengalirkan listrik, bahan dibagi menjadi konduktor seperti logam, isolator seperti kaca dan karet, serta semikonduktor yang sifatnya berada di antara keduanya. Silikon (Si) dan germanium (Ge) adalah bahan semikonduktor yang umum. Pada suhu nol mutlak (-273,15 °C), bahan tersebut sama sekali tidak menghantarkan listrik. Pada suhu ruang atau saat terkena cahaya, bahan itu dapat menghantarkan sedikit listrik.

### Teori pita dan celah energi

Menurut teori pita dalam mekanika kuantum, tingkat energi yang dapat ditempati elektron di dalam kristal membentuk pita energi. Pita yang penuh elektron disebut pita valensi. Pita tempat elektron dapat bergerak bebas dan membawa arus disebut pita konduksi.

Hal penting pada semikonduktor adalah selisih energi antara pita valensi dan pita konduksi, yang disebut celah pita atau celah terlarang. Elektron tidak dapat berada pada tingkat energi di dalam celah ini. Agar dapat meloncat dari pita valensi ke pita konduksi, elektron harus menerima energi dari luar setidaknya sebesar celah pita.

### Semikonduktor tipe P dan tipe N

Semikonduktor intrinsik yang murni sulit menghantarkan listrik. Sifat listriknya dapat diubah dengan menambahkan sedikit zat pengotor, proses yang disebut doping.

- **Semikonduktor tipe N (negatif)**: Menambahkan fosfor atau arsenik (golongan 15) ke silikon (golongan 14) menyisakan satu elektron. Elektron bebas ini membawa muatan negatif dan berfungsi sebagai pembawa muatan.
- **Semikonduktor tipe P (positif)**: Menambahkan boron atau galium (golongan 13) ke silikon membuat satu elektron kurang sehingga terbentuk ruang kosong yang disebut “hole”. Hole berperilaku seperti partikel bermuatan positif dan bertindak sebagai pembawa muatan.

## 3. Saat cahaya terbentuk: sambungan PN dan rekombinasi

LED memiliki struktur yang disebut sambungan PN, yaitu sambungan antara semikonduktor tipe P dan tipe N. Cahaya dihasilkan di bagian sambungan ini.

### Apa yang terjadi saat arus mengalir? (bias maju)

Tegangan positif diberikan pada sisi P dan tegangan negatif pada sisi N. Kondisi ini disebut bias maju. Elektron dalam semikonduktor N ditolak oleh terminal negatif dan bergerak menuju sambungan, yaitu batas antara wilayah P dan N. Hole dalam semikonduktor P juga ditolak oleh terminal positif dan bergerak ke arah sambungan.

```mermaid
graph LR
    Electron["Elektron (semikonduktor N)"] --> Junction["Sambungan PN (rekombinasi)"]
    Hole["Hole (semikonduktor P)"] --> Junction
    Junction --> Photon["Foton (emisi cahaya)"]
```

### Rekombinasi dan pelepasan energi

Di sambungan, elektron berenergi tinggi yang bergerak di pita konduksi bertemu dengan hole, yaitu keadaan kosong berenergi lebih rendah di pita valensi. Elektron jatuh ke dalam hole. Proses ini disebut rekombinasi.

Saat berpindah dari tingkat energi lebih tinggi ke tingkat lebih rendah, elektron melepaskan kelebihan energi. Selisih energi tersebut keluar dari bahan sebagai cahaya (foton). Inilah mekanisme dasar yang membuat LED menyala.

### Persamaan yang menentukan warna cahaya

Warna (panjang gelombang) cahaya yang dipancarkan LED ditentukan oleh energi celah pita ($E_g$) semikonduktor. Hubungan ini dinyatakan melalui persamaan penting berikut, berdasarkan hipotesis kuantum cahaya Einstein dan hukum Planck:

$$
E = h \nu = \frac{hc}{\lambda}
$$

Dengan:

- $E$: energi celah pita, dalam eV atau joule (J).
- $h$: konstanta Planck ($6.626 \times 10^{-34} \text{ J}\cdot\text{s}$).
- $\nu$: frekuensi cahaya.
- $c$: kecepatan cahaya ($3 \times 10^8 \text{ m/s}$).
- $\lambda$: panjang gelombang cahaya yang menentukan warnanya.

Dengan mengubah susunan persamaan, diperoleh $\lambda = \frac{hc}{E}$. Bahan dengan celah pita lebih besar (nilai $E$ lebih tinggi) memancarkan cahaya dengan panjang gelombang lebih pendek, seperti biru atau ungu. Bahan dengan celah lebih kecil (nilai $E$ lebih rendah) memancarkan panjang gelombang lebih besar, seperti merah atau inframerah.

## 4. Rintangan abad ke-20: mengapa LED biru sulit dikembangkan?

Sejarah LED lebih panjang daripada yang mungkin dibayangkan. LED merah dan hijau ditemukan secara berurutan pada 1960-an. Pengembangannya menggunakan bahan seperti GaAsP (galium arsenida fosfida) relatif berjalan lancar.

Namun, LED biru mutlak diperlukan untuk menggabungkan tiga warna primer cahaya (merah, hijau, dan biru) menjadi cahaya putih atau membuat layar berwarna penuh. Cahaya biru memiliki panjang gelombang pendek dan energi tinggi, sehingga diperlukan bahan semikonduktor dengan celah pita sangat besar, sekitar 2,6 eV atau lebih.

### Tiga bahan kandidat

Saat itu, ada tiga kandidat bahan yang berpotensi memancarkan cahaya biru:

1. Seng selenida (ZnSe)
2. Silikon karbida (SiC)
3. **Galium nitrida (GaN)**

Banyak perusahaan besar dan lembaga penelitian menginvestasikan dana besar pada seng selenida karena kristalnya relatif mudah ditumbuhkan. Galium nitrida memiliki celah pita ideal sebesar 3,4 eV, tetapi kristal berkualitas tinggi sangat sulit dibuat. Kesulitannya begitu besar sehingga pengembangan LED biru pada abad ke-20 disebut mustahil. GaN memiliki titik leleh sangat tinggi dan tidak tersedia substrat yang cocok untuk menumbuhkannya. Akibatnya, yang dapat dibuat hanyalah kristal berkualitas buruk dengan permukaan penuh retakan.

## 5. Kegigihan peneliti Jepang dan terobosan mereka

Para peneliti Jepang berani menghadapi tantangan yang tampaknya mustahil: menumbuhkan kristal galium nitrida. Pendekatan khas dan kegigihan mereka mengubah sejarah.

### Isamu Akasaki dan Hiroshi Amano: lapisan penyangga suhu rendah

Profesor Isamu Akasaki dari Universitas Nagoya dan Hiroshi Amano, yang saat itu mahasiswa pascasarjana, terus melakukan riset sulit tentang GaN. Pada 1986, mereka merancang gagasan terobosan: alih-alih menumbuhkan GaN langsung di atas substrat safir, mereka menyisipkan lapisan tipis “bantalan” aluminium nitrida (AlN), yang disebut lapisan penyangga suhu rendah. Cara ini mengurangi tegangan akibat ketidakcocokan kisi kristal dan memungkinkan mereka membuat kristal GaN berkualitas tinggi untuk pertama kalinya di dunia.

Pada 1989, mereka menambahkan magnesium ke GaN dan menyinarinya dengan berkas elektron. Mereka berhasil membuat GaN tipe P pertama di dunia dan membangun dasar bagi LED sambungan PN yang memancarkan cahaya biru.

### Shuji Nakamura: metode MOCVD dua aliran dan InGaN

Shuji Nakamura, peneliti di Nichia Corporation, memulai riset GaN secara mandiri. Pada 1990, ia mengembangkan sendiri perangkat inovatif “MOCVD dua aliran” (deposisi uap kimia organologam) yang mengalirkan gas bahan baku ke substrat dari atas dan samping. Ia menetapkan metode untuk memproduksi kristal GaN berkualitas sangat tinggi dalam jumlah besar.

Nakamura juga mengembangkan struktur hetero ganda dengan InGaN (indium galium nitrida), yang mencampurkan indium (In) ke lapisan pemancar cahaya. Pada 1993, ia berhasil memasarkan LED biru berintensitas tinggi dengan tingkat kecerahan luar biasa untuk penggunaan praktis dan mengejutkan dunia.

### Hadiah Nobel Fisika 2014

Isamu Akasaki, Hiroshi Amano, dan Shuji Nakamura bersama-sama menerima Hadiah Nobel Fisika 2014 atas penemuan dioda pemancar cahaya biru yang efisien, yang memungkinkan terciptanya cahaya putih terang dan hemat energi. Teknologi dari Jepang, dari riset dasar hingga penerapan praktis, saat itu menerangi dunia.

## 6. Masa depan yang dibuka oleh LED

Dengan lahirnya LED biru, tiga warna primer cahaya—merah, hijau, dan biru—akhirnya lengkap. Penggabungannya memungkinkan cahaya putih dihasilkan oleh LED, memberi umat manusia sumber cahaya yang benar-benar baru untuk pertama kalinya dalam ribuan tahun.

Kini, cara umum menghasilkan cahaya putih adalah menyinari fosfor kuning dengan LED biru. Metode ini digunakan luas, mulai dari lampu plafon rumah hingga lampu latar ponsel pintar. LED menghasilkan kecerahan yang sama dengan sekitar sepersepuluh listrik yang dipakai lampu pijar. Karena itu, LED sangat membantu mengurangi emisi karbon dioksida dunia dan mengatasi masalah energi.

UV-LED yang memancarkan sinar ultraviolet semakin banyak diterapkan untuk sterilisasi dan bidang medis. LED inframerah digunakan, antara lain, dalam sensor kendaraan otonom (LiDAR).

## Kesimpulan

LED menyala ketika elektron dan hole berekombinasi lalu melepaskan selisih energinya sebagai foton—fenomena mekanika kuantum yang sangat elegan. Semangat dan kemampuan teknis para peneliti Jepang yang menguasai hukum fisika tersebut dan mewujudkan LED biru yang semula dianggap mustahil benar-benar layak disebut keajaiban modern.

Di balik cahaya yang menerangi ruangan setiap malam saat kita menyalakan sakelar terdapat hukum alam semesta (fisika) dan sejarah panjang penyelidikan manusia. Lain kali Anda melihat cahaya LED yang terang, bayangkan tarian elektron dan foton di dunia mikroskopis itu.

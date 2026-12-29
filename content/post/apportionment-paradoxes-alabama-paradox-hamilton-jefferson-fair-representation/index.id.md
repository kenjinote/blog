---
title: "Total Kursi Bertambah, tetapi Kursi Negara Bagian Anda Berkurang? Paradoks Matematika dalam Pembagian Kursi yang Adil"
description: "Dari veto kepresidenan pertama George Washington tahun 1792 hingga Teorema Ketidakmungkinan Balinski-Young (1982), mencakup Paradoks Alabama, Paradoks Populasi, Paradoks Negara Bagian Baru, serta Metode Pembagi (Jefferson/D'Hondt, Adams, Webster/Sainte-Laguë, Huntington-Hill)."
slug: "apportionment-paradoxes-alabama-paradox-hamilton-jefferson-fair-representation"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matematika"
tags:
  - "Pembagian Kursi"
  - "Teori Pilihan Sosial"
  - "Matematika Diskrit"
  - "Paradoks"
  - "Matematika"
math: true
draft: false
---

"Bagilah kursi bilangan bulat di parlemen secara adil di antara negara-negara bagian (atau partai politik) secara proporsional terhadap jumlah penduduknya."

Jika diberi tugas ini, hampir setiap orang akan menggunakan aritmetika proporsi dan pembulatan yang diajarkan di sekolah dasar: bagi total populasi nasional dengan total kursi parlemen untuk mendapatkan "pembagi standar" (jumlah penduduk per kursi), lalu bagi populasi setiap negara bagian dengan pembagi standar tersebut. Karena pembagian ini menghasilkan angka desimal seperti $7{,}73$ atau $1{,}36$ kursi, berikan terlebih dahulu bagian bilangan bulatnya ($7$ dan $1$ kursi), kemudian bagikan sisa kursi satu per satu kepada negara bagian dengan sisa pecahan desimal terbesar ($,73$, $,36$, dst.). Adakah metode yang lebih alami dan adil daripada ini?

Namun pada tahun 1880, Charles W. Seaton, kepala juru tulis Kantor Sensus Amerika Serikat, menemukan mimpi buruk matematika saat menghitung alokasi kursi DPR AS dengan metode ini (<strong>Metode Hamilton</strong> atau <strong>Metode Sisa Terbesar / Hare-Niemeyer</strong>): ketika total kursi DPR <strong>ditambah satu kursi</strong> dari $299$ menjadi $300$ kursi—tanpa perubahan satu orang pun dalam data sensus—negara bagian <strong>Alabama justru kehilangan kursinya dari $8$ kursi menjadi $7$ kursi</strong>!

Memperbesar kue secara keseluruhan justru memperkecil potongan seorang peserta: <strong>Paradoks Alabama</strong> ini kemudian disusul oleh penemuan <strong>Paradoks Populasi</strong> (negara bagian dengan laju pertumbuhan penduduk lebih cepat kehilangan kursi ke negara bagian yang tumbuh lebih lambat) dan <strong>Paradoks Negara Bagian Baru</strong> (masuknya negara bagian baru beserta jatah kursinya yang pas justru membalikkan perolehan kursi di antara negara-negara bagian lama). Akhirnya pada tahun 1982, matematikawan <strong>Michel Balinski</strong> dan <strong>H. Peyton Young</strong> membuktikan <strong>Teorema Ketidakmungkinan Balinski-Young</strong>: <strong>secara matematis tidak ada metode pembagian kursi yang dapat secara bersamaan menjamin Aturan Kuota dan monotonisitas populasi</strong>.

---

## 1. Krisis Konstitusional 1792: Hamilton vs. Jefferson dan Veto Kepresidenan Pertama

Pasal I, Ayat 2 Konstitusi AS tahun 1787 mengamanatkan bahwa anggota DPR dibagi di antara negara-negara bagian "menurut jumlah penduduk masing-masing", tidak melebihi satu wakil untuk setiap $30.000$ penduduk. Setelah sensus pertama tahun 1790 ($P = 3.615.920$ jiwa di $15$ negara bagian), Kongres mengesahkan RUU dengan $H = 120$ kursi (pembagi standar $D = P/H = 30.132{,}67$).

Menteri Keuangan <strong>Alexander Hamilton</strong> mengusulkan <strong>Metode Sisa Terbesar (Metode Hamilton)</strong>: berikan bagian bulat $\lfloor p_i / D \rfloor$ terlebih dahulu (total $112$ kursi), lalu berikan sisa $R = 8$ kursi kepada $8$ negara bagian dengan sisa desimal terbesar. Menteri Luar Negeri <strong>Thomas Jefferson</strong> dan Presiden <strong>George Washington</strong> (keduanya berasal dari Virginia) menentang keras: selain merugikan Virginia, negara bagian kecil yang dibulatkan ke atas—seperti Delaware ($55.540$ jiwa, $2$ kursi)—memperoleh <strong>satu wakil untuk setiap $27.770$ penduduk</strong>, melanggar batas konstitusi $30.000$!

Jefferson mengusulkan <strong>Metode Jefferson (dikenal di Eropa dan Indonesia sebagai Metode D'Hondt)</strong>: pilih satu pembagi bersama $x$ (misalnya $x = 33.000$) dan bulatkan semua hasil bagi ke bawah ($a_i = \lfloor p_i / x \rfloor$) hingga jumlahnya tepat $H$. Pada <strong>5 April 1792</strong>, Presiden Washington menggunakan <strong>veto kepresidenan pertama dalam sejarah Amerika Serikat</strong> untuk membatalkan RUU Hamilton—sebuah veto bersejarah yang dipicu oleh perselisihan tentang <strong>algoritma pembulatan matematika</strong>!

---

## 2. Formulasi Matematika dan Aturan Kuota (Quota Rule)

Misalkan terdapat $s \ge 2$ negara bagian dengan vektor populasi $\mathbf{p} = (p_1, \dots, p_s)$, total populasi $P = \sum_{i=1}^s p_i$, dan ukuran parlemen $H \in \mathbb{Z}_{>0}$. <strong>Pembagi Standar $D$</strong> dan <strong>Kuota Eksak $q_i$</strong> untuk negara bagian $i$ adalah:

$$D = \frac{P}{H}, \qquad q_i = \frac{p_i}{D} = H \cdot \frac{p_i}{P}, \qquad \sum_{i=1}^s q_i = H$$

Saat membulatkan bilangan riil $q_i$ menjadi bilangan bulat $a_i \in \mathbb{Z}_{\ge 0}$ ($\sum_{i=1}^s a_i = H$), aksioma keadilan minimum menuntut agar setiap negara bagian menerima <strong>Kuota Bawah $\lfloor q_i \rfloor$</strong> atau <strong>Kuota Atas $\lceil q_i \rceil$</strong>. Inilah <strong>Aturan Kuota (Quota Rule)</strong>:

$$\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil \quad (\forall i \in \{1, 2, \dots, s\})$$

<strong>Metode Hamilton (Sisa Terbesar / Hare-Niemeyer)</strong> menguraikan $q_i = \lfloor q_i \rfloor + r_i$ dengan $r_i \in [0, 1)$, memberikan $\lfloor q_i \rfloor$ kursi, lalu membagikan sisa $R = H - \sum \lfloor q_i \rfloor = \sum r_i$ kursi kepada $R$ negara bagian dengan sisa $r_i$ terbesar:

$$q_i = \lfloor q_i \rfloor + r_i \quad (0 \le r_i < 1), \qquad R = H - \sum_{i=1}^s \lfloor q_i \rfloor = \sum_{i=1}^s r_i \in \{0, 1, \dots, s-1\}$$

$$a_i = \begin{cases} \lfloor q_i \rfloor + 1 & (r_i \text{ termasuk di antara } R \text{ sisa terbesar}) \\ \lfloor q_i \rfloor & (\text{selain itu}) \end{cases}$$

Berdasarkan konstruksinya, Metode Hamilton <strong>memenuhi Aturan Kuota $100\%$ setiap saat</strong>.

---

## 3. Algoritma Metode Hamilton (sisa terbesar / Hare-Niemeyer)

Metode Hamilton terdiri atas tiga langkah:

1. Hitung kuota eksak $q_i=H(p_i/P)$ setiap negara bagian dan pisahkan bagian bulat dari sisanya: $q_i=\lfloor q_i\rfloor+r_i$, dengan $0\le r_i<1$.
2. Bagikan kuota bawah terlebih dahulu, lalu hitung jumlah kursi yang tersisa:

$$R=H-\sum_{i=1}^s\lfloor q_i\rfloor=\sum_{i=1}^s r_i, \qquad 0\le R\le s-1$$

3. Pilih $R$ sisa terbesar dan tambahkan satu kursi kepada setiap negara bagian terpilih:

$$a_i=\begin{cases}\lfloor q_i\rfloor+1 & (r_i \text{ termasuk di antara } R \text{ sisa terbesar})\\\lfloor q_i\rfloor & (\text{selain itu})\end{cases}$$

Dengan demikian, setiap negara bagian menerima kuota bawahnya atau satu kursi lebih banyak. Pada 1850, Kongres AS secara resmi mengadopsinya dengan nama <strong>Metode Vinton</strong>, sesuai nama anggota kongres Samuel Vinton. Metode ini selalu memenuhi Aturan Kuota, tetapi paradoks berikut memperlihatkan keterbatasannya.

---

## 4. Anatomi Lengkap Tiga Paradoks Pembagian Kursi Klasik

Antara tahun 1880 dan 1907, data sensus AS mengungkap tiga paradoks matematika pada Metode Hamilton:

```mermaid
flowchart TD
    H["Metode Hamilton (Sisa Terbesar / Hare-Niemeyer)<br/>Menjamin 100% Aturan Kuota ⌊q_i⌋ ≤ a_i ≤ ⌈q_i⌉"]
    P1["1. Paradoks Alabama (1880)<br/>Total kursi H bertambah, tetapi suatu negara bagian kehilangan kursi<br/>(Pelanggaran Monotonisitas Parlemen)"]
    P2["2. Paradoks Populasi (1900)<br/>Negara bagian yang tumbuh lebih cepat kehilangan kursi ke yang lebih lambat<br/>(Pelanggaran Monotonisitas Populasi)"]
    P3["3. Paradoks Negara Bagian Baru (1907)<br/>Bergabungnya negara bagian baru dengan kursi wajarnya membalikkan kursi negara bagian lama<br/>(Pelanggaran Konsistensi)"]
    CAUSE["Akar Matematika: Kuota eksak q_i = H·(p_i/P) bertambah dengan kecepatan sebanding<br/>proporsi p_i/P, membuat sisa r_i negara bagian besar menyalip negara bagian kecil"]

    H --> P1
    H --> P2
    H --> P3
    P1 --> CAUSE
    P2 --> CAUSE
    P3 --> CAUSE
```

### 4.1 Paradoks Alabama (1880) dan Bukti Numerik 3 Negara Bagian ($H = 10 \to 11$)

Pada tahun 1880, saat $H$ naik dari $299$ ke $300$, kuota Alabama hanya naik $+0{,}025$ ($7{,}646 \to 7{,}671$), sedangkan Texas ($9{,}640 \to 9{,}672$, $+0{,}032$) dan Illinois ($18{,}640 \to 18{,}702$, $+0{,}062$) meningkatkan sisa desimalnya lebih cepat dan menyalip Alabama secara bersamaan. Setelah sensus 1880, Charles W. Seaton, pejabat utama Biro Sensus, menghitung pembagian untuk ukuran Dewan Perwakilan dari $H=275$ hingga $H=350$. Perbandingan $H=299$ dan $H=300$ menunjukkan paradoks ini:

| Negara bagian | Kuota eksak ($H=299$) | Kursi ($H=299$) | Kuota eksak ($H=300$) | Kursi ($H=300$) | Perubahan |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Alabama | $7{,}646$ (sisa $0{,}646$) | $8$ | $7{,}671$ (sisa $0{,}671$) | $7$ | $-1$ |
| Texas | $9{,}640$ (sisa $0{,}640$) | $9$ | $9{,}672$ (sisa $0{,}672$) | $10$ | $+1$ |
| Illinois | $18{,}640$ (sisa $0{,}640$) | $18$ | $18{,}702$ (sisa $0{,}702$) | $19$ | $+1$ |

Pada $H=299$, sisa Alabama sedikit lebih besar, sehingga mendapat kursi terakhir. Saat $H$ bertambah satu, kuota bertambah sebanding dengan proporsi penduduk; sisa Texas dan Illinois kemudian melampaui Alabama.

Mari kita buktikan dengan model $3$ negara bagian ($P = 1000$):

| Negara Bagian | Populasi $p_i$ | Kuota $q_i$ ($H=10$) | Bulat $\lfloor q_i \rfloor$ & Sisa $r_i$ ($H=10$) | <strong>Kursi $a_i$ ($H=10$)</strong> | Kuota $q_i'$ ($H=11$) | Bulat $\lfloor q_i' \rfloor$ & Sisa $r_i'$ ($H=11$) | <strong>Kursi $a_i'$ ($H=11$)</strong> |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong>Negara Bagian A</strong> | $433$ | $4{,}330$ | $4$ ($r_A = 0{,}330$: Peringkat 2) | <strong>$4$ kursi</strong> | $4{,}763$ | $4$ ($r_A' = \mathbf{0{,}763}$: Peringkat 1) | <strong>$5$ kursi</strong> ($+1$) |
| <strong>Negara Bagian B</strong> | $431$ | $4{,}310$ | $4$ ($r_B = 0{,}310$: Peringkat 3) | <strong>$4$ kursi</strong> | $4{,}741$ | $4$ ($r_B' = \mathbf{0{,}741}$: Peringkat 2) | <strong>$5$ kursi</strong> ($+1$) |
| <strong>Negara Bagian C</strong> | $136$ | $1{,}360$ | $1$ ($r_C = \mathbf{0{,}360}$: Peringkat 1) | <strong>$2$ kursi</strong> | $1{,}496$ | $1$ ($r_C' = 0{,}496$: Peringkat 3) | <strong>$1$ kursi</strong> (<strong>$-1$</strong>) |
| <strong>Total</strong> | <strong>$1000$</strong> | <strong>$10{,}000$</strong> | Jumlah bulat $= 9$ ($R=1$) | <strong>$10$ kursi</strong> | <strong>$11{,}000$</strong> | Jumlah bulat $= 9$ ($R'=2$) | <strong>$11$ kursi</strong> |

Saat $H$ naik dari $10$ ke $11$, negara bagian besar A dan B bertambah $+0{,}433$ dan $+0{,}431$ sedangkan Negara Bagian C yang kecil hanya bertambah $+0{,}136$: sisa A dan B ($0{,}763$ dan $0{,}741$) menyalip $r_C' = 0{,}496$, sehingga Negara Bagian C turun dari <strong>$2$ kursi menjadi $1$ kursi</strong> (melanggar <strong>Monotonisitas Parlemen</strong>).

### 4.2 Paradoks Populasi (1900)

Antara 1890 dan 1900, penduduk Virginia bertambah dari sekitar 1,656 juta menjadi 1,854 juta ($+12{,}0\%$), sedangkan Maine bertambah dari sekitar 661 ribu menjadi 694 ribu ($+5{,}0\%$). Namun, pada pembagian $H=386$, Virginia kehilangan satu kursi (dari $10$ menjadi $9$), sedangkan Maine mendapat satu (dari $3$ menjadi $4$).

Dalam model tiga negara bagian dengan $H=10$ dan jumlah penduduk tetap $P=1000$:

| Negara bagian | Penduduk awal | Kuota awal (sisa) | Kursi awal | Pertumbuhan | Penduduk akhir | Kuota akhir (sisa) | Kursi akhir | Perubahan |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $427$ | $4{,}270$ ($0{,}270$) | $4$ | $-9{,}84\%$ | $385$ | $3{,}850$ ($0{,}850$) | $4$ | $0$ |
| B | $435$ | $4{,}350$ ($0{,}350$) | $4$ | $+6{,}90\%$ | $465$ | $4{,}650$ ($0{,}650$) | $5$ | $+1$ |
| C | $138$ | $1{,}380$ ($0{,}380$) | $2$ | $+8{,}70\%$ | $150$ | $1{,}500$ ($0{,}500$) | $1$ | $-1$ |
| Total | $1000$ | $10{,}000$ (1 kursi sisa) | $10$ | — | $1000$ | $10{,}000$ (2 kursi sisa) | $10$ | — |

Pada awalnya, sisa C adalah yang terbesar sehingga pembagiannya $(4,4,2)$. Kemudian, pertumbuhan relatif C melampaui B, tetapi kenaikan kuota absolut B lebih besar. Penurunan kuota A juga membuat sisanya naik menjadi $0{,}850$. Pembagian baru menjadi $(4,5,1)$: C kehilangan kursi kepada B walaupun laju pertumbuhannya lebih tinggi.

### 4.3 Paradoks Negara Bagian Baru (1907)

Pada 1907, Oklahoma bergabung dengan lima kursi sehingga ukuran Dewan Perwakilan naik dari $386$ menjadi $391$. Setelah penghitungan ulang, New York kehilangan satu kursi kepada Maine, padahal penduduk negara bagian lama tidak berubah.

Dalam model sederhana, dua negara bagian memiliki jumlah penduduk $P=1000$ dan $H=10$ kursi: $p_A=842$, $p_B=158$, sehingga pembagian awal $(8,2)$. Negara bagian C dengan $p_C=165$ kemudian bergabung dengan dua kursi; total baru $P'=1165$, $H'=12$:

| Negara bagian | Penduduk | Kuota awal | Kursi awal | Kuota baru | Sisa baru | Kursi baru |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $842$ | $8{,}420$ | $8$ | $8{,}673$ | $0{,}673$ | $9$ |
| B | $158$ | $1{,}580$ | $2$ | $1{,}627$ | $0{,}627$ | $1$ |
| C (baru) | $165$ | — | — | $1{,}700$ | $0{,}700$ | $2$ |
| Total | $1000 \to 1165$ | $10 \to 12$ | $10$ | $12{,}000$ | 2 kursi sisa | $12$ |

Pembagi standar turun dari $100$ menjadi $1165/12 \approx 97{,}083$, sehingga kuota negara bagian lama dikalikan sekitar $1{,}03004$. Kuota A bertambah $0{,}253$, sedangkan B hanya $0{,}047$. Sisa A melampaui sisa B, lalu B kehilangan kursi meskipun tidak terjadi perubahan penduduk di antara negara bagian lama. Inilah Paradoks Negara Bagian Baru, yang melanggar konsistensi.
---

## 5. Teori Terpadu Metode Pembagi (Rata-rata Tertinggi) dan Fungsi Penunjuk $d(n)$

### 5.1 Prinsip fungsi penunjuk dan pembulatan umum

<strong>Metode Pembagi (Divisor Methods)</strong> membagi setiap populasi $p_i$ dengan pembagi bersama $x > 0$ yang dapat disesuaikan, lalu membulatkan hasil bagi $q = p_i / x$ menggunakan <strong>Fungsi Penunjuk (Signpost Function) $d(n) \in [n, n+1]$</strong>:

$$[q]_d = n \iff d(n-1) < q < d(n), \qquad a_i = \left[\frac{p_i}{x}\right]_d, \qquad \sum_{i=1}^s a_i = H$$

Dengan $d(-1)=0$. Jika $q=d(n)$ tepat berada di batas, penetapan kursi mengikuti aturan pemecah seri yang digunakan.

### 5.2 Kesetaraan dengan Metode Rata-rata Tertinggi

Jika hasil bagi tidak tepat berada di tanda penunjuk, maka $d(a_i-1)<p_i/x<d(a_i)$. Dengan menyelesaikan terhadap $x$:

$$\frac{p_i}{d(a_i)} < x < \frac{p_i}{d(a_i-1)}$$

Untuk $a_i=0$, batas atas ditafsirkan sebagai $+\infty$; jika tepat pada batas, aturan pemecah seri berlaku. Nilai prioritas untuk kursi berikutnya $(n+1)$ didefinisikan secara terpisah:

$$\text{Priority}(i,n)=\frac{p_i}{d(n)}$$

Memberikan $H$ kursi sama persis dengan memberikan kursi kepada $H$ <strong>nilai prioritas terbesar $\text{Priority}(i, n) = \frac{p_i}{d(n)}$</strong>. Karena urutan global tidak berubah saat $H$ bertambah dan rasio prioritas memenuhi:

$$\frac{p_i'}{p_j'} \ge \frac{p_i}{p_j} \implies \frac{p_i' / d(n)}{p_j' / d(m)} = \frac{p_i'}{p_j'} \cdot \frac{d(m)}{d(n)} \ge \frac{p_i}{p_j} \cdot \frac{d(m)}{d(n)} = \frac{p_i / d(n)}{p_j / d(m)}$$

<strong>semua Metode Pembagi sepenuhnya kebal terhadap ketiga paradoks tersebut!</strong>

### 5.3 Perbandingan Lima Metode Pembagi Historis

| Nama Metode (Alias Pemilu) | Pengusul & Tahun | Fungsi Penunjuk $d(n)$ | Barisan Pembagi $d(0), d(1), d(2), \dots$ | Kursi Min. | Bias Ukuran & Kriteria Optimisasi | Risiko terhadap Aturan Kuota |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>1. Metode Jefferson</strong> (<strong>D'Hondt</strong>) | Jefferson (1792)<br/>D'Hondt (1878) | $n + 1$ (Bulat Bawah) | $1, 2, 3, 4, \dots$ | $0$ kursi | <strong>Sangat menguntungkan negara bagian / partai besar</strong> | Melanggar <strong>Kuota Atas</strong> ($a_i > \lceil q_i \rceil$) |
| <strong>2. Metode Webster</strong> (<strong>Sainte-Laguë</strong>) | Webster (1832)<br/>Sainte-Laguë (1910) | $n + 0{,}5$ (Rerata Aritmetika) | $0{,}5, \; 1{,}5, \; 2{,}5, \dots$ (atau $1, 3, 5, \dots$) | $0$ kursi | <strong>Sepenuhnya netral (tanpa bias ukuran)</strong>; Pemilu DPR RI | Dapat melanggar (jarang) Kuota Atas dan Bawah |
| <strong>3. Huntington-Hill</strong> (<strong>Proporsi Setara</strong>) | Hill (1911)<br/>Huntington (1921) | $\sqrt{n(n+1)}$ (Rerata Geometrik) | $0, \sqrt{2}, \sqrt{6}, \sqrt{12}, \dots$ | $1$ kursi | Meminimalkan ketimpangan relatif $T_{ij}$; <strong>DPR AS sejak 1941</strong> | Dapat melanggar Kuota Atas dan Bawah |
| <strong>4. Metode Dean</strong> (<strong>Rerata Harmonik</strong>) | J. Dean (1832) | $\frac{2n(n+1)}{2n+1}$ (Rerata Harmonik) | $0, \frac{4}{3}, \frac{12}{5}, \frac{24}{7}, \dots$ | $1$ kursi | Meminimalkan selisih absolut penduduk per kursi $p_i/a_i$ | Dapat melanggar Kuota Atas dan Bawah |
| <strong>5. Metode Adams</strong> (<strong>Pembagi Terkecil</strong>) | J. Q. Adams (1832) | $n$ (Bulat Atas) | $0, 1, 2, 3, \dots$ | $1$ kursi | <strong>Sangat menguntungkan negara bagian kecil</strong> | Melanggar <strong>Kuota Bawah</strong> ($a_i < \lfloor q_i \rfloor$) |

Berdasarkan ketaksamaan klasik rata-rata aritmetika, geometrik, dan harmonik (AM-GM-HM):

$$T_{ij} = \frac{a_i / p_i}{a_j / p_j} - 1, \qquad d(n) = \sqrt{n(n+1)}$$

$$n < \underbrace{\frac{2n(n+1)}{2n+1}}_{\text{Dean (HM)}} < \underbrace{\sqrt{n(n+1)}}_{\text{Huntington-Hill (GM)}} < \underbrace{n + 0.5}_{\text{Webster (AM)}} < n + 1$$

---

## 6. Teorema Ketidakmungkinan Balinski-Young (1982)

### 6.1 Contoh pelanggaran kuota oleh Metode Webster

Bahkan <strong>Metode Webster / Sainte-Laguë ($d(n) = n + 0{,}5$, pembulatan ke bilangan bulat terdekat)</strong> yang paling netral sekalipun melanggar Kuota Bawah maupun Kuota Atas:
1. <strong>Pelanggaran Kuota Bawah ($H = 10, P = 1000$)</strong>: Misalkan Negara Bagian A besar ($p_A = 832 \implies q_A = 8{,}320$, Kuota Bawah <strong>$8$ kursi</strong>) dan tiga negara bagian kecil B, C, D ($p_i = 56 \implies q_i = 0{,}560$). Dengan pembagi $x = 111$, ketiga negara bagian kecil memperoleh $56/111 \approx 0{,}5045 > 0{,}5$ dan dibulatkan ke atas menjadi $1$ kursi masing-masing (total $3$ kursi), sedangkan Negara Bagian A memperoleh $832/111 \approx 7{,}4955 < 7{,}5$ dan dibulatkan ke bawah menjadi <strong>$7$ kursi</strong>—melanggar Kuota Bawahnya ($8$ kursi)!
2. <strong>Pelanggaran Kuota Atas ($H = 10, P = 1000$)</strong>: Misalkan Negara Bagian A besar ($p_A = 795 \implies q_A = 7{,}950$, Kuota Atas <strong>$8$ kursi</strong>) dan lima negara bagian kecil B–F ($p_i = 41 \implies q_i = 0{,}410$). Dengan $x = 83$, kelima negara bagian kecil memperoleh $41/83 \approx 0{,}4940 < 0{,}5$ ($0$ kursi), sedangkan Negara Bagian A memperoleh $795/83 \approx 9{,}5783 > 9{,}5$ dan memborong seluruh <strong>$10$ kursi</strong>—melampaui Kuota Atasnya sebanyak $2$ kursi!

### 6.2 Pernyataan teorema dan gagasan pembuktian

Pada tahun 1982, Balinski dan Young membuktikan teorema pamungkas mereka:
- <strong>Teorema 1 (Karakterisasi Metode Pembagi)</strong>: Metode yang terdefinisi untuk semua masalah pembagian, anonim, homogen, dan konsisten memenuhi <strong>Monotonisitas Populasi</strong> jika dan hanya jika merupakan <strong>Metode Pembagi</strong> dengan fungsi penunjuk monoton tak menurun.
- <strong>Teorema 2 (Teorema Ketidakmungkinan Balinski-Young, 1982)</strong>: Untuk $s \ge 4$ negara bagian dan $H \ge 7$ kursi, <strong>tidak ada metode pembagian kursi yang dapat secara bersamaan memenuhi Monotonisitas Populasi dan Aturan Kuota ($\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil$)</strong>.

Saat pembagi bersama $x$ disesuaikan, semua kuota eksak dikalikan dengan faktor yang sama $\lambda = D/x$ ($p_i/x = \lambda q_i$), sehingga pergeseran absolut $\Delta q_A = |1 - \lambda| q_A$ pada negara bagian besar tumbuh sebanding dengan ukurannya $q_A$, yang niscaya melintasi batas bilangan bulat.

```mermaid
flowchart TD
    GOAL["Syarat pembagian kursi yang ideal"]
    MONO["Monotonisitas populasi: pertumbuhan lebih cepat tidak kehilangan kursi"]
    QUOTA["Aturan kuota: ⌊qᵢ⌋ ≤ aᵢ ≤ ⌈qᵢ⌉"]
    CHAR["Karakterisasi: dengan asumsi teorema, metode monoton adalah metode pembagi"]
    LIMIT["Pembagi bersama dapat mendorong kuota negara besar melewati batas"]
    IMPOSS["Untuk s ≥ 4 dan H ≥ 7, keduanya tidak selalu dapat dipenuhi"]
    GOAL --> MONO
    GOAL --> QUOTA
    MONO --> CHAR --> LIMIT
    QUOTA --> LIMIT --> IMPOSS
```

Gagasan pembuktiannya menggabungkan kedua teorema. Dengan syarat pada Teorema 1, monotonisitas populasi membatasi pilihan pada metode pembagi. Jika beberapa negara bagian kecil berada dekat ambang pembulatan, pembagi bersama $x$ mungkin harus dinaikkan melebihi pembagi standar $D=P/H$ agar jumlah kursi tetap $H$. Semua kuota turun dalam proporsi yang sama, tetapi pergeseran absolut pada negara bagian besar lebih besar; kuotanya dapat jatuh di bawah batas bawah. Jika pembagi diturunkan, kuota dapat melampaui batas atas.

Pada 1975, Balinski dan Young juga merancang Metode Kuota yang memenuhi Aturan Kuota dan Monotonisitas Parlemen, tetapi masih dapat mengalami Paradoks Populasi. Menghindari satu paradoks tidak berarti semua paradoks hilang.

---

## 7. Hubungan dengan Teorema Ketidakmungkinan Arrow

Teorema Balinski-Young (1982) sering dibandingkan dengan <strong>Teorema Ketidakmungkinan Arrow</strong> (1951) dalam teori pilihan sosial:

- <strong>Arrow, agregasi preferensi</strong>: dengan tiga atau lebih pilihan, tidak ada aturan pemeringkatan kolektif yang dapat sekaligus memenuhi, misalnya, efisiensi Pareto, independensi alternatif yang tidak relevan (IIA), dan non-diktator.
- <strong>Balinski-Young, pembagian proporsional</strong>: dalam kondisi teorema, Aturan Kuota dan Monotonisitas Populasi tidak dapat dijamin bersamaan untuk semua kasus.

Hasil ini tidak membuat keadilan matematis menjadi sia-sia. Keduanya menunjukkan bahwa kriteria keadilan yang masuk akal dapat saling bertentangan; desain kelembagaan perlu menjelaskan kompromi yang dipilih.

1. <strong>Mengutamakan Aturan Kuota (Hamilton / sisa terbesar)</strong>: sesuai ketika jumlah kursi tetap dan setiap negara bagian harus berada di antara kuota bawah dan atasnya.
2. <strong>Mengutamakan monotonisitas dan menghindari paradoks yang dibahas (Metode Pembagi)</strong>: berguna ketika populasi atau jumlah kursi berubah, meski tidak selalu menjamin Aturan Kuota. Jefferson/D'Hondt cenderung menguntungkan negara bagian atau partai besar; Webster/Sainte-Laguë mengupayakan netralitas ukuran; Huntington-Hill mengurangi ukuran ketimpangan relatif dan digunakan di DPR AS; Adams melindungi representasi minimum wilayah kecil.

Persoalan serupa muncul saat membagi sumber daya komputasi, staf antardepartemen, iuran internasional, atau hak suara. Setiap kali proporsi kontinu diubah menjadi unit utuh dengan jumlah total tetap, pilihan tentang keadilan harus dibuat.

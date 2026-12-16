---
title: "Bagaimana Merancang Set Kartu di Mana Setiap Pasang Kartu Berbagi Tepat Satu Simbol? Dunia Geometri Hingga"
description: "Matematika Dobble dan bidang proyektif hingga: bidang Fano, lapangan hingga, desain kombinatorial, ketidakberadaan bidang berorde 6 dan 10, serta pertanyaan terbuka tentang orde 12."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "Matematika"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

Jika Anda pernah membuka kaleng bundar permainan pesta terlaris di dunia <strong>Dobble</strong> (dijual di Amerika Utara dengan nama <strong>Spot It!</strong>), Anda tentu tahu aturannya yang tampak sangat sederhana: pada setiap kartu bundar tercetak <strong>delapan simbol berbeda</strong>. Saat dua kartu dibuka di atas meja, para pemain berlomba menemukan dan meneriakkan nama simbol yang sama terlebih dahulu.

Siapa pun yang memainkannya selama beberapa menit akan terpukau oleh sifat matematika yang nyaris ajaib: <strong>tidak peduli dua kartu mana pun yang Anda ambil dari seluruh tumpukan, keduanya selalu memiliki satu simbol yang sama — dan tidak pernah lebih dari satu!</strong>

Di balik kaleng sederhana ini terdapat perpaduan menarik antara <strong>geometri proyektif hingga</strong>, <strong>lapangan hingga ($\mathbb{F}_q$)</strong>, dan <strong>teori desain kombinatorial</strong>. Konstruksi bidang proyektif lengkap membawa kita ke Masalah 36 Perwira Euler, teorema Bruck-Ryser-Chowla, bukti bahwa bidang berorde 10 tidak ada, dan pertanyaan terbuka tentang orde 12.

---

## Bab 1: Tiga Misteri Matematika di Dalam Kaleng Dobble

Konstruksi lengkap bidang proyektif orde 7 yang dibahas nanti menggunakan 57 simbol. Aturan kecocokan setiap pasangan kartu saja tidak menentukan jumlah ini. Banyaknya kandidat kartu berisi 8 simbol yang dapat dibentuk dari 57 simbol adalah:

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1.652.411.475$$

Ada lebih dari <strong>1,65 miliar kandidat kartu</strong>. Memilih keluarga besar yang saling cocok dari kandidat sebanyak itu merupakan masalah kombinatorial; konstruksi aljabar memberikan strukturnya secara langsung. Hal ini memunculkan tiga misteri:
1. <strong>Bidang proyektif lengkap berorde 7</strong>: bidang ini memiliki <strong>57 kartu dan 57 simbol</strong>. Sumber yang diperiksa tidak menjelaskan mengapa kaleng komersial berisi 55 kartu.
2. <strong>Cetak Biru Aljabar</strong>: Bagaimana cara menuliskan seluruh 57 kartu sekaligus tanpa coba-coba menggunakan aljabar?
3. <strong>Keberadaan bidang proyektif lengkap</strong>: mengapa bidang berorde $2,3,4,5,7$ ada, sementara bidang proyektif berorde $6$ dan $10$ terbukti tidak ada? Hasil ini berlaku untuk bidang proyektif lengkap, bukan untuk setiap kumpulan kartu yang setiap pasangnya berbagi tepat satu simbol.

---

## Bab 2: Dari Geometri Euklides ke Geometri Proyektif — Titik di Tak Hingga dan Dualitas

### 2.1 Menghilangkan pengecualian garis sejajar

Pada bidang Euklides klasik ($\mathbb{R}^2$), dua titik berbeda menentukan satu garis lurus unik, tetapi dua garis berbeda berpotongan di satu titik unik <em>kecuali jika kedua garis tersebut sejajar</em>. Pada abad ke-17 dan ke-19, <strong>Girard Desargues (1639)</strong> dan <strong>Jean-Victor Poncelet (1822)</strong> menghapus pengecualian garis sejajar ini dengan memformalkan titik hilang (*vanishing point*) pada lukisan perspektif Renaisans:
1. Setiap berkas garis sejajar bergradien $m$ diberi satu <strong>Titik di Tak Hingga $P_\infty(m)$</strong> yang dilalui oleh semua garis bergradien $m$.
2. Seluruh titik di tak hingga $\{P_\infty(m)\}$ dihimpun pada satu garis baru, yaitu <strong>Garis di Tak Hingga $\ell_\infty$</strong> (cakrawala).

### 2.2 Aksioma bidang proyektif dan prinsip dualitas

Lahirlah <strong>Bidang Proyektif $(\mathcal{P}, \mathcal{L}, \mathcal{I})$</strong> yang memenuhi tiga aksioma:
- <strong>Aksioma P1</strong>: Melalui setiap dua titik berbeda $P \neq Q$ terdapat <strong>tepat satu</strong> garis $\ell$.
- <strong>Aksioma P2</strong>: Setiap dua garis berbeda $\ell_1 \neq \ell_2$ berpotongan di <strong>tepat satu</strong> titik $P$.
- <strong>Aksioma P3 (Non-Degenerasi)</strong>: Terdapat sedikitnya <strong>empat titik dalam posisi umum</strong> (tidak ada tiga titik yang segaris).

Menukar kata «Titik» dan «Garis» mempertahankan seluruh aksioma (<strong>Prinsip Dualitas</strong>), yang memberikan kamus penerjemahan langsung ke permainan Dobble:

| Konsep Geometri Proyektif | Interpretasi A (Kamus Standar) | Interpretasi B (Kamus Dual) |
| :--- | :--- | :--- |
| <strong>Titik $P \in \mathcal{P}$</strong> | <strong>Simbol (Gambar)</strong> | <strong>Kartu</strong> |
| <strong>Garis $\ell \in \mathcal{L}$</strong> | <strong>Kartu (Himpunan simbol)</strong> | <strong>Simbol (Himpunan kartu tempat ia muncul)</strong> |
| <strong>Insidensi $(P, \ell) \in \mathcal{I}$</strong> | Simbol $P$ tercetak pada Kartu $\ell$ | Kartu $P$ menampilkan Simbol $\ell$ |
| <strong>Makna Aksioma P2</strong> | <strong>Setiap pasang kartu berbagi tepat satu simbol</strong> | Setiap pasang simbol muncul bersama pada tepat satu kartu |

```mermaid
flowchart TD
    subgraph Affine["1. Bidang Euklides / Afin Klasik"]
        A1["Setiap 2 titik berbeda menentukan 1 garis unik"]
        A2["Garis sejajar tidak pernah berpotongan (Pengecualian)"]
    end
    subgraph Completion["2. Penyelesaian Proyektif (Desargues 1639 & Poncelet 1822)"]
        B1["Tambahkan Titik di Tak Hingga P_inf(m) untuk setiap gradien m"]
        B2["Hubungkan semua Titik di Tak Hingga menjadi Garis di Tak Hingga l_inf"]
    end
    subgraph Projective["3. Aksioma Bidang Proyektif (P, L, I)"]
        C1["Aksioma P1: Setiap 2 titik berbeda terletak pada 1 garis unik"]
        C2["Aksioma P2: Setiap 2 garis berbeda berpotongan di 1 titik unik"]
        C3["Aksioma P3: Terdapat 4 titik tanpa 3 titik yang segaris"]
    end
    subgraph Dobble["4. Translasi Dual ke Permainan Dobble (Spot It!)"]
        D1["Titik P  <--->  Simbol"]
        D2["Garis l  <--->  Kartu (Himpunan Simbol)"]
        D3["Setiap pasang kartu berpotongan pada tepat satu simbol yang sama!"]
    end
    Affine --> Completion --> Projective --> Dobble
```

---

## Bab 3: Teorema Pencacahan Orde $n$ dan Bidang Fano $PG(2, 2)$

### 3.1 Rumus pencacahan orde $n$: $N=n^2+n+1$

> <strong>Teorema 3.1 (Teorema Pencacahan Bidang Proyektif Hingga)</strong>:
> Untuk setiap bidang proyektif hingga $(\mathcal{P}, \mathcal{L}, \mathcal{I})$, terdapat bilangan bulat $n \ge 2$ (disebut <strong>orde</strong> bidang) sedemikian sehingga setiap garis memuat tepat $k = n + 1$ titik, setiap titik dilalui tepat $r = n + 1$ garis, dan jumlah total titik maupun garis adalah:
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>Bukti</strong>: Pilih satu titik acuan $P_0$. Setiap titik lain $Q \neq P_0$ (menurut P1 dan P2) terletak pada tepat satu dari $n + 1$ garis yang melalui $P_0$. Karena masing-masing garis tersebut memuat $n$ titik selain $P_0$, diperoleh $|\mathcal{P}| = 1 + (n + 1)n = n^2 + n + 1$. Jadi bidang proyektif berorde 7 memiliki 57 titik dan 57 garis. Hitungan ini menjelaskan struktur bidang lengkap, bukan batas maksimum untuk semua dek yang hanya memenuhi aturan kecocokan.

### 3.2 Geometri hingga terkecil: Bidang Fano $PG(2, 2)$ ($n = 2$)

#### Metode A: tujuh vektor biner tak-nol di $\mathbb{F}_2^3$

Tiga vektor tak-nol membentuk garis ketika jumlah XOR-nya nol.

#### Metode B: himpunan selisih siklik $\{1,2,4\} \pmod 7$

Untuk $n = 2$ ($k = 3$ simbol per kartu, $N = 7$ kartu), matematikawan Italia <strong>Gino Fano (1892)</strong> menemukan <strong>Bidang Fano $PG(2, 2)$</strong>. Ketujuh titiknya bersesuaian dengan 7 vektor biner tak-nol di $\mathbb{F}_2^3 \setminus \{\mathbf{0}\}$ (tiga titik membentuk satu garis jika dan hanya jika jumlah XOR-nya $u \oplus v \oplus w = \mathbf{0}$) atau pergeseran siklik dari <strong>himpunan selisih sempurna $\{1, 2, 4\} \pmod 7$</strong>:

| Kartu | Geseran Siklik $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | 3 Simbol pada Kartu | Peran Geometris pada Diagram Fano |
| :---: | :---: | :---: | :--- |
| <strong>Kartu $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | Sisi luar 1 segitiga sama sisi |
| <strong>Kartu $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | Sisi luar 2 segitiga sama sisi |
| <strong>Kartu $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | Sisi luar 3 segitiga sama sisi |
| <strong>Kartu $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | Garis berat 1 (titik sudut ke titik tengah) |
| <strong>Kartu $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | Garis berat 2 (titik sudut ke titik tengah) |
| <strong>Kartu $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | Garis berat 3 (titik sudut ke titik tengah) |
| <strong>Kartu $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>Lingkaran melalui tiga titik tengah sisi.</strong> |

---

## Bab 4: Koordinat Homogen di Atas Lapangan Galois $\mathbb{F}_q$ dan Resep 57 Kartu Dobble ($n = 7$)

### 4.1 Lapangan hingga $\mathbb{F}_q$ dan aturan perpangkatan prima

Sebuah <strong>lapangan hingga (lapangan Galois) $\mathbb{F}_q$</strong> dengan $q$ elemen ada <strong>jika dan hanya jika $q = p^r$ adalah perpangkatan bilangan prima $p$</strong>.

### 4.2 Konstruksi aljabar $PG(2,q)$ dengan koordinat homogen $[x:y:z]$

Dalam ruang vektor $\mathbb{F}_q^3$, kelas vektor tak-nol modulo perkalian skalar disebut koordinat homogen; persamaan linier menentukan garis bidang proyektif.

Setiap titik proyektif adalah kelas dari semua kelipatan skalar tak-nol suatu vektor; karena itu jumlah titiknya $\frac{q^3-1}{q-1}=q^2+q+1$. Persamaan linier $ax+by+cz=0$ memberi jumlah garis yang sama. Dua titik proyektif berbeda menentukan ruang vektor dua dimensi yang tunggal; dua ruang dua dimensi berbeda di $\mathbb{F}_q^3$ berpotongan pada ruang satu dimensi. Jadi setiap pasangan titik menentukan satu garis dan setiap pasangan garis berpotongan di satu titik. Titik $[1:0:0]$, $[0:1:0]$, $[0:0:1]$, dan $[1:1:1]$ menunjukkan bahwa aksioma non-degenerasi juga terpenuhi.

### 4.3 Konstruksi lengkap 57 kartu dan 57 simbol Dobble ($q=7$)

#### 57 simbol (titik $[x:y:z]$)

Untuk Dobble ($q = 7$, aritmetika modulo $7$ di $\mathbb{F}_7 = \{0,\dots,6\}$), 57 simbol terbagi menjadi <strong>49 titik kisi afin</strong> $P_{x,y} = [x : y : 1]$ dan <strong>8 titik di tak hingga</strong> $I_m = [1 : m : 0]$ serta $I_\infty = [0 : 1 : 0]$.

#### 57 kartu (garis)

Ke-57 kartu terdiri atas:
1. <strong>49 kartu garis miring/horizontal $L_{m,b}$</strong>: 7 titik $\{(x, mx+b \bmod 7)\}$ ditambah titik $I_m$.
2. <strong>7 kartu garis vertikal $V_c$</strong>: 7 titik $\{(c, y)\}$ ditambah titik vertikal $I_\infty$.
3. <strong>1 kartu garis cakrawala $L_\infty$</strong>: seluruh 8 titik di tak hingga $\{I_0, \dots, I_6, I_\infty\}$.

Atau melalui <strong>Teorema Singer (1938)</strong>, himpunan selisih siklik $D = \{0, 1, 3, 13, 32, 36, 43, 52\} \pmod{57}$ menghasilkan ke-57 kartu lewat pergeseran $D + i \pmod{57}$.

### 4.4 Mengapa Dobble komersial berisi 55, bukan 57 kartu?

Menghapus dua garis mana pun dari bidang lengkap tetap menyisakan tepat satu titik bagi setiap pasangan garis yang tersisa; hal itu tidak membuktikan bahwa permainan komersial dibuat dengan cara tersebut. Sumber yang diperiksa tidak menjelaskan alasan jumlah 55 kartu.

---

## Bab 5: 36 Perwira Euler, Bruck-Ryser-Chowla, dan Batas Pengetahuan pada $n = 10$ serta $n = 12$

### 5.1 Desain blok tak lengkap seimbang (BIBD) dan ketaksamaan Fisher

Untuk BIBD dengan $v$ titik dan $b$ blok, ukuran blok $k$, setiap titik muncul dalam $r$ blok, dan setiap pasangan titik muncul bersama dalam $\lambda$ blok, pencacahan ganda memberi $vr=bk$ dan $r(k-1)=\lambda(v-1)$. Matriks insidensi memenuhi $MM^\top=(r-\lambda)I+\lambda J$ dengan determinan $(r-\lambda)^{v-1}rk>0$. Jadi peringkatnya $v$; karena ukuran $M$ adalah $v\times b$, diperoleh $b\ge v$.

Bidang proyektif berorde $n$ merupakan desain blok simetris $(n^2+n+1, n+1, 1)$-BIBD (memenuhi kesamaan $b = v$ pada pertidaksamaan Fisher) dan menurut <strong>Teorema Ekuivalensi R. C. Bose (1938)</strong> ada jika dan hanya jika terdapat <strong>$n - 1$ Bujursangkar Latin Saling Ortogonal (MOLS) berorde $n$</strong>.

### 5.2 Bujursangkar Latin saling ortogonal (MOLS) dan masalah 36 Perwira Euler

Dalam teka-teki Euler, 36 perwira dari enam resimen dan enam pangkat ditempatkan pada kisi $6\times6$ agar setiap resimen dan pangkat muncul tepat sekali pada tiap baris dan kolom. Susunan resimen dan pangkat membentuk dua bujursangkar Latin ortogonal. Teorema Bose menyatakan bahwa bidang proyektif berorde $n$ ada jika dan hanya jika ada $n-1$ bujursangkar Latin saling ortogonal berorde $n$.

$$\text{Bidang proyektif orde } n \text{ ada} \iff \text{ada } n-1 \text{ MOLS berorde } n.$$

- <strong>Orde $n = 6$</strong>: Bidang proyektif pada orde ini membutuhkan lima MOLS berorde 6. <strong>Masalah 36 Perwira Euler</strong> hanya menanyakan keberadaan dua bujursangkar Latin ortogonal; Gaston Tarry membuktikan pada 1900 bahwa keduanya tidak ada. Karena itu, bidang proyektif berorde 6 tidak ada. Ini tidak meniadakan setiap dek 43 kartu dengan tujuh simbol per kartu.
### 5.3 Teorema Bruck-Ryser-Chowla (1949)

- <strong>Teorema Bruck-Ryser-Chowla (1949)</strong>: Jika bidang proyektif hingga berorde $n$ ada dan $n \equiv 1 \text{ atau } 2 \pmod 4$, maka $n$ harus dapat dinyatakan sebagai <strong>jumlah dua bilangan kuadrat bulat</strong>:
  $$n = a^2 + b^2 \quad (a, b \in \mathbb{Z})$$
  Teorema ini langsung menggugurkan $n = 6, 14, 21, 22, 30, \dots$!
### 5.4 Ketidakberadaan orde 10 dan masalah terbuka orde 12

- <strong>Orde $n = 10$</strong>: Karena $10 = 1^2 + 3^2$, Bruck-Ryser-Chowla tidak menyingkirkan kasus ini. Pencarian Lam, Thiel, dan Swiercz pada 1989 menyimpulkan bahwa bidang proyektif berorde 10 tidak ada. Bagian komputasi memeriksa konfigurasi berbobot 19 dalam kode biner; bobot sebelumnya telah disingkirkan pada 1973, 1983, dan 1986. Kajian berbasis SAT pada 2021 menyediakan sertifikat yang dapat diperiksa pihak ketiga dan juga melaporkan perbedaan pada beberapa hitungan antara pencarian 1989 dan verifikasi independen 2011. Para penulis menyatakan bahwa keseluruhan argumen itu bukan bukti formal sepenuhnya karena beberapa hasil teoretis pendukung dan skrip belum diverifikasi secara formal. Bukti ini menyangkut bidang proyektif, bukan setiap dek 111 kartu.
- <strong>Orde $n = 12$</strong>: Karena $12 \equiv 0 \pmod 4$, syarat perlu Bruck-Ryser-Chowla tidak berlaku. Keberadaan bidang proyektif berorde 12 masih terbuka; ini tidak membuktikan bahwa dek sembarang berisi 157 kartu dengan 13 simbol per kartu mustahil.

```mermaid
flowchart TD
    Start["Pertanyaan: Apakah bidang proyektif hingga berorde n ada?<br/>(k = n + 1 titik per garis; N = n^2 + n + 1 titik dan garis)"]
    CheckPP{"Apakah orde n merupakan perpangkatan prima?<br/>n = p^r (p prima, r >= 1)"}
    ConstructGF["[ADA — YA]<br/>Bangun PG(2, q) via Koordinat Homogen di atas Lapangan Galois F_q!<br/>Contoh: n=2 (7 kartu), n=3 (13), n=4 (21), n=5 (31),<br/>n=7 (Dobble: 57 kartu), n=8 (73), n=9 (91)"]
    CheckBRC{"Apakah n ≡ 1 atau 2 (mod 4)?"}
    CheckSumSq{"Dapatkah n ditulis sebagai jumlah dua kuadrat?<br/>n = a^2 + b^2"}
    RejectBRC["[BIDANG PROYEKTIF TIDAK ADA]<br/>Disingkirkan oleh Bruck-Ryser-Chowla.<br/>Contoh: n=6 (juga oleh Tarry), n=14, 21, 22, 30..."]
    Case10{"Apakah n = 10?<br/>(10 = 1^2 + 3^2)"}
    Reject10["[BIDANG PROYEKTIF TIDAK ADA]<br/>Lam, Thiel & Swiercz (1989); sertifikat SAT terbit pada 2021.<br/>Tidak berlaku untuk setiap dek 111 kartu."]
    OpenProblem["[MASALAH TERBUKA BELUM TERPECAHKAN]<br/>Garis depan Konjektur Perpangkatan Prima (PPC)!<br/>Orde terbuka terkecil: n = 12 (13 simbol, 157 kartu),<br/>diikuti oleh n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "Ya" --> ConstructGF
    CheckPP -- "Tidak (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "Ya" --> CheckSumSq
    CheckSumSq -- "Tidak" --> RejectBRC
    CheckSumSq -- "Ya (n = 10, 18, 26...)" --> Case10
    Case10 -- "Ya" --> Reject10
    Case10 -- "Tidak" --> OpenProblem
    CheckBRC -- "Tidak (n ≡ 0, 3 mod 4)" --> OpenProblem
```

### 5.5 Status bidang proyektif yang diketahui untuk orde $n=2$ hingga $14$

| Orde $n$ | Simbol per Kartu $k = n+1$ | Kartu & Simbol $N = n^2+n+1$ | Apakah Ada? | Konstruksi Matematika atau Bukti Ketidakadaan |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>Ada (unik)</strong> | Prima $2$: bidang proyektif terkecil <strong>Bidang Fano $PG(2, 2)$</strong> |
| <strong>$n = 3, 4, 5$</strong> | $4, 5, 6$ | <strong>$13, 21, 31$</strong> | <strong>Ada (unik)</strong> | Perpangkatan prima $3, 2^2, 5$: $PG(2, q)$ di atas $\mathbb{F}_q$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>Bidang tidak ada</strong> | $6 \equiv 2 \pmod 4$, $6 \neq a^2+b^2$. <strong>36 Perwira Euler / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>Ada (unik)</strong> | Prima $7$: $PG(2, 7)$ di atas $\mathbb{F}_7$. <strong>Permainan Dobble komersial (55 kartu di kaleng)</strong> |
| <strong>$n = 8, 9$</strong> | $9, 10$ | <strong>$73, 91$</strong> | <strong>Ada ($1$ & $4$ tipe)</strong> | Perpangkatan prima $2^3, 3^2$: untuk $n=9$ ada $PG(2,9)$ serta bidang Hall, dual Hall, dan Hughes yang non-Desarguesian |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>Bidang tidak ada</strong> | $10 = 1^2+3^2$, tetapi hasil Lam dkk. (1989) meniadakannya; sertifikat SAT yang dapat diperiksa diterbitkan pada 2021, tanpa klaim bahwa seluruh argumen merupakan bukti formal sepenuhnya. |
| <strong>$n = 11, 13$</strong> | $12, 14$ | <strong>$133, 183$</strong> | <strong>Ada</strong> | Prima $11, 13$: $PG(2, 11)$ dan $PG(2, 13)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>[Masalah Terbuka]</strong> | $12 \equiv 0 \pmod 4$: Bruck-Ryser-Chowla tidak berlaku. <strong>Orde terkecil yang masih terbuka.</strong> |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>Tidak ada (mustahil)</strong> | $14 \equiv 2 \pmod 4$ dan $14 \neq a^2+b^2$. <strong>Digugurkan oleh Bruck-Ryser-Chowla</strong> |

Kesimpulan ketidakberadaan di tabel berlaku untuk bidang proyektif lengkap, bukan untuk semua kumpulan kartu yang setiap pasangnya berbagi tepat satu simbol.

## Kesimpulan: matematika di dalam kaleng permainan

Aturan sederhana Dobble menghubungkan permainan dengan geometri proyektif hingga dan desain kombinatorial. Konstruksi orde 7 menghasilkan bidang lengkap dengan 57 kartu, sedangkan kaleng komersial berisi 55 kartu; sumber yang tersedia tidak membuktikan bahwa produk dibuat dengan menghapus dua garis. Rumus pencacahan, konstruksi lapangan hingga, dan teorema ketidakberadaan menghubungkan teka-teki kartu ini dengan pertanyaan matematika yang mendalam.

## Referensi

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- C. W. H. Lam, L. Thiel, S. Swiercz, “The non-existence of finite projective planes of order 10”, *Canadian Journal of Mathematics* (1989), [DOI](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., “A SAT-Based Resolution of Lam’s Problem”, *AAAI* (2021), [paper](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf) dan [sertifikat](https://zenodo.org/records/4310317).
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- University of Chicago, [catatan tentang bidang proyektif hingga](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).
- R. Lidl and H. Niederreiter, *Finite Fields*, Cambridge University Press.
- C. W. H. Lam, L. Thiel, and S. Swiercz, [search history and supporting material](https://www.cecm.sfu.ca/organics/papers/lam/paper/html/node2.html).
- [TheoremDB: status bidang orde 12](https://theoremdb.org/records/pp12-claim-open-status).

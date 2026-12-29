---
title: "Teori Lelang dan Teori Permainan: Dari Analisis Vickrey hingga Desain Mekanisme Modern"
slug: "auction-theory-game-theory-vickrey-mechanism-design-guide"
description: "Kajian komprehensif teori lelang dan teori permainan: Teorema Ekuivalensi Pendapatan, lelang Vickrey, kutukan pemenang (Winner's Curse), lelang spektrum FCC, dan algoritma iklan digital GSP."
date: 2026-03-31T09:00:00+09:00
image: "eyecatch.jpg"
categories:
  - "Ekonomi"
  - "Matematika"
tags:
  - "Teori Lelang"
  - "Teori Permainan"
  - "Keseimbangan Nash"
  - "William Vickrey"
  - "Desain Mekanisme"
  - "Spektrum FCC"
  - "Periklanan Digital"
math: true
draft: false
---

Teori lelang merupakan salah satu pencapaian intelektual paling elegan yang menjembatani matematika teori permainan terapan dan mikroekonomi modern. Sejak zaman kuno di Babilonia hingga pelelangan kekaisaran Romawi oleh Pengawal Praetorian pada 193 M, lelang telah menjadi mekanisme alokasi sumber daya langka yang paling efisien di bawah asimetri informasi. Transformasi lelang menjadi disiplin sains yang presisi bermula dari karya monumental William Vickrey pada tahun 1961, yang kemudian dikembangkan menjadi teori desain mekanisme (Mechanism Design) oleh peraih Nobel Leonid Hurwicz, Eric Maskin, dan Roger Myerson.

```mermaid
flowchart TD
    A[Masalah Asimetri Informasi] --> B[Format Lelang Kanonikal]
    B --> C1[Lelang Terbuka Inggris Naik]
    B --> C2[Lelang Terbuka Belanda Turun]
    B --> C3[Lelang Tertutup Penawaran Pertama FPSB]
    B --> C4[Lelang Tertutup Penawaran Kedua Vickrey]
    C1 & C2 & C3 & C4 --> D[Teorema Ekuivalensi Pendapatan RET]
    D --> E[Model Nilai Bersama dan Kutukan Pemenang]
    E --> F[Aplikasi Dunia Nyata: Spektrum FCC dan Iklan Web GSP/VCG]
```

## 1. Empat Format Lelang dan Struktur Informasi

Dalam konteks formal, lelang adalah permainan non-kooperatif dengan informasi tidak lengkap (Bayesian Game). Terdapat $n$ penawar dalam himpunan $N = \{1, 2, \dots, n\}$. Setiap penawar $i$ memiliki penilaian pribadi $v_i \in [0, \bar{v}]$, yang merupakan variabel acak berdistribusi identik dan independen (i.i.d.) dengan fungsi distribusi kumulatif $F(v)$ dan fungsi kepadatan probabilitas $f(v) = F'(v) > 0$.

```mermaid
flowchart TD
    subgraph Empat format lelang standar
        A[Lelang terbuka] --> A1[Inggris: harga naik]
        A --> A2[Belanda: harga turun]
        B[Penawaran tertutup] --> B1[Harga pertama: pemenang membayar tawarannya]
        B --> B2[Harga kedua / Vickrey: pemenang membayar tawaran kedua tertinggi]
    end
```

### 1.1 Aturan Empat Format Dasar
Terdapat empat format lelang standar untuk alokasi satu barang indivisibel:

1. **Lelang Inggris (English Auction)**: Harga dinaikkan bertahap oleh juru lelang. Peserta mundur ketika harga melampaui nilai pribadi mereka. Pemenangnya adalah penawar terakhir dengan harga setara tawaran tertinggi kedua.
2. **Lelang Belanda (Dutch Auction)**: Harga diturunkan bertahap dari angka yang sangat tinggi hingga peserta pertama berseru menerima harga saat itu.
3. **Lelang Tertutup Harga Pertama (First-Price Sealed-Bid, FPSB)**: Setiap peserta memasukkan penawaran rahasia $b_i$. Penawar tertinggi menang dan membayar tepat sebesar $b_i$.
4. **Lelang Tertutup Harga Kedua (Second-Price Sealed-Bid, SPSB / Vickrey)**: Setiap peserta memasukkan penawaran rahasia. Penawar tertinggi menang, namun hanya membayar harga dari tawaran tertinggi kedua ($P = \max_{j \neq i^*} b_j$).

| Tipe Lelang | Mekanisme Penentuan Harga | Strategi Keseimbangan | Kompleksitas Informasi |
| :--- | :--- | :--- | :--- |
| **Inggris** | Terbuka Naik | Bertahan hingga $p = v_i$ | Rendah |
| **Belanda** | Terbuka Turun | Shading penawaran $b(v) < v$ | Tinggi |
| **Harga Pertama** | Tertutup Amplop | Optimasi trade-off probabilitas dan margin | Tinggi |
| **Harga Kedua (Vickrey)** | Tertutup Amplop | Mengungkapkan nilai sejati $b_i = v_i$ | Strategi Dominan Lemah |

### 1.2 Kesetaraan Strategis
- **Lelang Belanda dan lelang tertutup harga pertama**: peserta lelang Belanda memilih kapan menghentikan jam harga yang terus turun sebelum mengetahui pilihan lawan. Memilih satu ambang berhenti setara dengan memilih satu tawaran tertutup.
- **Lelang Inggris dan lelang tertutup harga kedua**: dalam model nilai pribadi, lelang Inggris berakhir ketika penawar dengan penilaian tertinggi kedua keluar. Harga pemenang mendekati penilaian tertinggi kedua, sehingga hasilnya mirip lelang Vickrey.

### 1.3 Struktur Informasi: Nilai Pribadi dan Nilai Bersama
- **Nilai pribadi independen (IPV)**: penawar mengetahui penilaian subjektifnya sendiri $v_i$; informasi tentang penilaian orang lain tidak mengubah nilai pribadinya.
- **Nilai bersama**: nilai objektif $V$ sama bagi semua peserta tetapi belum diketahui. Setiap penawar menerima sinyal berisik $s_i=V+\epsilon_i$; informasi tentang sinyal lawan dapat mengubah perkiraan nilainya.

## 2. William Vickrey: Lelang Harga Kedua dan Pelaporan Jujur

William Vickrey membuktikan bahwa dalam lelang harga kedua dengan nilai pribadi independen, menawar tepat sebesar nilai intrinsik sejati ($b_i = v_i$) adalah **strategi dominan lemah** (Weakly Dominant Strategy Equilibrium).

```mermaid
flowchart TD
    Truth[Menawar jujur b_i = v_i] --> Over[Tawaran terlalu tinggi: risiko membayar melebihi nilai]
    Truth --> Under[Tawaran terlalu rendah: kehilangan kemenangan yang menguntungkan]
    Over --> Conclusion[Menawar jujur adalah strategi dominan lemah]
    Under --> Conclusion
```

Bukti matematisnya sangat intuitif:
Misalkan nilai sejati peserta $i$ adalah $v_i$. Misalkan $r_i = \max_{j \neq i} b_j$ adalah penawaran tertinggi dari semua lawan. Keuntungan bersih (payoff) penawar $i$ adalah:

$$\pi_i(b_i, r_i) = \begin{cases} v_i - r_i & \text{jika } b_i > r_i \\ 0 & \text{jika } b_i < r_i \end{cases}$$

### 2.1 Bukti Matematis Strategi Dominan Lemah
Analisis terhadap penyimpangan strategi:
#### Kasus 1: Menawar di Atas Nilai Sejati
- **Jika menawar lebih tinggi dari nilai sebenarnya ($b_i > v_i$)**:
  - Jika $r_i < v_i$, hasil tidak berubah: menang dan untung $v_i - r_i$.
  - Jika $r_i > b_i$, tetap kalah dengan keuntungan 0.
  - Jika $v_i < r_i < b_i$, penawar menang tetapi harus membayar $r_i > v_i$, menghasilkan kerugian riil $\pi_i = v_i - r_i < 0$.
#### Kasus 2: Menawar di Bawah Nilai Sejati
- **Jika menawar lebih rendah dari nilai sebenarnya ($b_i < v_i$)**:
  - Jika $r_i < b_i$, menang dan untung $v_i - r_i$.
  - Jika $r_i > v_i$, kalah dengan keuntungan 0.
  - Jika $b_i < r_i < v_i$, penawar kehilangan kesempatan menang yang menguntungkan di mana ia seharusnya memperoleh keuntungan positif $v_i - r_i > 0$.

#### Kesimpulan
Karena itu, menawar jujur tidak menghasilkan keuntungan yang lebih rendah dalam keadaan apa pun, dan pada keadaan tertentu memberikan keuntungan yang lebih tinggi. Aturan pemecah seri harus ditentukan secara terpisah.

### 2.2 Revolusi dalam Desain Mekanisme
Dalam lelang harga pertama, menawar sebesar nilai sejati memberi surplus nol jika menang: $v_i-v_i=0$. Karena itu, peserta biasanya menurunkan tawaran dari nilainya (bid shading) dan mencoba menebak tawaran lawan. Aturan Vickrey memisahkan pembayaran dari tawaran pemenang dan membuat harga ditentukan oleh tawaran peserta lain.

### 2.3 Perluasan ke Banyak Barang: Mekanisme VCG
Edward Clarke (1971) dan Theodore Groves (1973) memperluas gagasan Vickrey untuk alokasi banyak barang dan penyediaan barang publik. Hasilnya dikenal sebagai **mekanisme Vickrey–Clarke–Groves (VCG)**.

```mermaid
flowchart TD
    Allocation[Pilih alokasi yang memaksimalkan surplus total yang dilaporkan] --> Payment[Tentukan pembayaran dengan aturan pivot Clarke]
    Payment --> Externality[Peserta membayar eksternalitas yang ditimbulkan pada orang lain]
```

#### Rumus Aturan Pivot Clarke
Misalkan $N$ adalah himpunan peserta, $X$ himpunan alokasi yang mungkin, dan $v_i(x)$ nilai peserta $i$ pada alokasi $x$. VCG memilih:
$$x^*=\arg\max_{x\in X}\sum_{j\in N}v_j(x)$$
Pembayaran peserta $i$ adalah:
$$P_i=\max_{x\in X}\sum_{j\ne i}v_j(x)-\sum_{j\ne i}v_j(x^*)$$
Besaran ini adalah selisih antara surplus maksimum peserta lain tanpa kehadiran $i$ dan surplus yang mereka peroleh ketika $i$ ikut serta. Dengan demikian, peserta membayar pengurangan surplus yang ditimbulkannya pada orang lain.

#### Mengapa VCG Tidak Dipakai di Semua Tempat?
Secara teori, VCG menarik, tetapi praktiknya menghadapi risiko kolusi, tidak menjamin penerimaan bagi penjual, dan pencarian alokasi optimal dapat menjadi sangat sulit secara komputasi (termasuk masalah NP-hard).

## 3. Teorema Ekuivalensi Pendapatan (Revenue Equivalence Theorem)

Pilar utama dalam teori lelang adalah Teorema Ekuivalensi Pendapatan (RET), yang dirumuskan secara komprehensif oleh Roger Myerson (1981):

### 3.1 Pernyataan Formal Teorema

> **Teorema**: Jika $n$ penawar netral risiko memiliki nilai pribadi yang berdistribusi independen dan identik (i.i.d.) pada interval $[\underline{v}, \bar{v}]$, maka mekanisme lelang apa pun di mana:
> 1. Barang selalu dialokasikan kepada penawar dengan penilaian tertinggi;
> 2. Penawar dengan penilaian terendah $\underline{v}$ memperoleh surplus ekspektasi nol;
> 
> akan menghasilkan ekspektasi penerimaan total yang identik bagi penjual, dan menyisakan ekspektasi surplus yang sama bagi setiap pembeli.

```mermaid
graph LR
    subgraph Ekuivalensi Pendapatan Penjual (RET)
        ENG[Lelang Inggris]
        DUT[Lelang Belanda]
        FP[Harga Pertama FPSB]
        SP[Harga Kedua Vickrey]
    end
    ENG ---|Ekspektasi Pendapatan Sama| FP
    FP ---|Ekspektasi Pendapatan Sama| SP
    SP ---|Ekspektasi Pendapatan Sama| DUT
```

Pada lelang harga pertama dengan distribusi seragam $F(v) = v / \bar{v}$, fungsi strategi penawaran keseimbangan Bayesian Nash adalah:

$$b(v) = \frac{n-1}{n} v$$

Ekspektasi tawaran tertinggi pada lelang harga pertama tepat sama dengan ekspektasi statistik urutan kedua dari nilai sejati pada lelang harga kedua, membuktikan kesetaraan pendapatan secara analitis.

### 3.2 Intuisi: Penurunan Tawaran Strategis
Dalam lelang harga kedua, pemenang membayar tawaran tertinggi kedua. Dalam lelang harga pertama, pemenang membayar tawarannya sendiri, sehingga peserta menurunkan tawaran agar tetap memperoleh surplus jika menang. Di bawah asumsi teorema dan dalam keseimbangan simetris, kedua mekanisme menghasilkan penerimaan yang sama dalam ekspektasi. Hasil ini tidak berlaku tanpa syarat, misalnya ketika peserta menghindari risiko atau distribusi nilai tidak simetris.

### 3.3 Menurunkan Keseimbangan Simetris Lelang Harga Pertama
#### Pengaturan Model
Misalkan ada $n$ penawar dengan nilai independen dari distribusi seragam $U[0,1]$, dan semua menggunakan strategi naik yang sama $b(v)$. Penawar bernilai $v$ dapat bertindak seolah-olah nilainya $r$ dan mengajukan $b(r)$. Peluang menang adalah $r^{n-1}$, sehingga utilitas ekspektasi:
$$E[\pi(r;v)]=(v-b(r))r^{n-1}$$
Pada keseimbangan, pilihan $r=v$ memaksimalkan utilitas:
$$\left.\frac{\partial E[\pi(r;v)]}{\partial r}\right|_{r=v}=0$$
Turunan pada $r=v$ menghasilkan:
$$ (n-1)v\cdot v^{n-2}-b'(v)v^{n-1}-(n-1)b(v)v^{n-2}=0 $$
atau
$$vb'(v)+(n-1)b(v)=(n-1)v$$
Kalikan dengan faktor integrasi $v^{n-2}$:
$$\frac{d}{dv}[v^{n-1}b(v)]=(n-1)v^{n-1}$$
Integrasi dari $0$ hingga $v$, dengan syarat $b(0)=0$, memberi:
$$v^{n-1}b(v)=\int_0^v(n-1)t^{n-1}dt=\frac{n-1}{n}v^n$$
Jadi:
$$b(v)=\frac{n-1}{n}v$$
#### Interpretasi Ekonomi
Jika $n=2$, strategi ini memberi $b(v)=v/2$. Ketika jumlah penawar meningkat, faktor $(n-1)/n$ mendekati satu; persaingan membuat penawar mengurangi tawarannya lebih sedikit.

## 4. Kutukan Pemenang (Winner's Curse) dalam Nilai Bersama

### 4.1 Pemenang Cenderung Memiliki Sinyal Paling Optimistis

Dalam lelang dunia nyata seperti eksplorasi blok migas atau lelang frekuensi radio, nilai barang bersifat **Nilai Bersama** (Common Value). Nilai sejati $V$ sama bagi semua orang, namun tidak diketahui secara pasti. Masing-masing peserta hanya memperoleh sinyal estimasi acak $X_i = V + \epsilon_i$, dengan $\mathbb{E}[\epsilon_i] = 0$.

Jika peserta menawar sesuai estimasi naif mereka $\mathbb{E}[V \mid X_i]$, pemenang sering kali memiliki sinyal paling tinggi. Ini adalah efek seleksi akibat kondisi menang, bukan jaminan bahwa kesalahan estimasinya selalu positif:

$$\max_j X_j = V + \max_j \epsilon_j$$

```mermaid
flowchart TD
    Value[Nilai sejati V sama bagi semua, tetapi belum diketahui] --> Signals[Sinyal tiap penawar mengandung derau]
    Signals --> Winner[Penawar dengan sinyal tertinggi dapat menang]
    Winner --> Selection[Perkiraan bersyarat pada kemenangan bisa lebih rendah]
```

Hal ini menimbulkan **Kutukan Pemenang** (Winner's Curse): memenangkan lelang menjadi pertanda bahwa estimasi penawar tersebut terlalu optimis dibanding perkiraan rata-rata pasar, yang berujung pada kerugian finansial telak. Penawar rasional harus mengoreksi tawaran ke bawah dengan memperhitungkan kondisi bahwa ia menang hanya jika sinyalnya adalah yang tertinggi:

$$b_i(x_i) \approx \mathbb{E}\left[V \;\middle|\; X_i=x_i,\ X_i\geq X_j\ \text{untuk semua }j\ne i\right]$$

### 4.2 Penyesuaian Tawaran Berdasarkan Sinyal
Penawar rasional memperhitungkan informasi yang terkandung dalam fakta bahwa ia menang: sinyal para pesaing kemungkinan lebih rendah. Dalam lelang Inggris, keluarnya pesaing dapat mengungkapkan informasi tambahan dan membantu mengurangi ketidakpastian serta dampak kutukan pemenang.

### 4.3 Lelang Spektrum Selandia Baru (1990)
Lelang spektrum Selandia Baru tahun 1990 kerap dijadikan contoh penting dalam desain lelang. [Laporan pemerintah Selandia Baru](https://www.rsm.govt.nz/assets/Uploads/documents/8380f2d85e/spectrum-auction-design-in-new-zealand.pdf) menyebut satu kasus ketika tawaran tertinggi NZ$100.000 berhadapan dengan tawaran kedua hanya NZ$6; laporan itu mengaitkan selisih besar dengan tipisnya pasar, kurangnya informasi nilai, dan dalam beberapa kasus tidak adanya harga cadangan. [Artikel John McMillan di American Economic Association](https://www.aeaweb.org/articles?id=10.1257/jep.8.3.145) juga mencatat seorang mahasiswa Otago University yang mengajukan NZ$1 untuk lisensi televisi di kota kecil dan tidak membayar karena tidak ada penawar lain. Kasus-kasus ini menunjukkan aturan harga kedua saja tidak menjamin penerimaan pemerintah; jumlah pesaing, harga cadangan, syarat lisensi, dan informasi pasar turut menentukan hasil.

## 5. Implementasi Spektakuler: Lelang Spektrum Frekuensi FCC

Tahun 1994 menandai era baru kebijakan publik ketika Komisi Komunikasi Federal AS (FCC) merancang **Lelang Naik Simultan Banyak Putaran** (Simultaneous Multiple-Round Auction, SMRA) yang digagas Paul Milgrom, Robert Wilson, dan Preston McAfee.

Tantangan utama alokasi gelombang elektromagnetik adalah masalah sinergi geografis (komplementaritas). Perusahaan telekomunikasi memerlukan lisensi bersambung antar wilayah (misalnya New York, New Jersey, dan Boston). Lelang sekuensial tradisional berisiko menimbulkan masalah paparan (Exposure Problem), di mana perusahaan membeli satu kota dengan harga tinggi tetapi gagal memenangkan kota tetangganya.

```mermaid
flowchart TD
    Start[Beberapa lisensi ditawarkan secara bersamaan] --> Round[Penawaran berlangsung dalam beberapa putaran]
    Round --> Info[Informasi putaran memberi umpan balik kepada penawar]
    Info --> Package[Penawar menyesuaikan strategi untuk lisensi pelengkap]
    Package --> Continue{Ada tawaran baru?}
    Continue -- Ya --> Round
    Continue -- Tidak --> End[Lelang berakhir]
```

### 5.1 Desain Lelang Naik Simultan Banyak Putaran (SMRA)
Desain SMRA memperkenalkan:
1. Lelang terbuka bersamaan untuk semua lisensi regional.
2. Aturan aktivitas ketat (Milgrom-Wilson Activity Rules) untuk mencegah perilaku wait-and-see (sniping).
3. Transparansi putaran yang memungkinkan operator menyesuaikan strategi agregasi spektrum secara fleksibel.

SMRA menjadi pendekatan penting untuk alokasi spektrum di berbagai negara. Milgrom dan Wilson kemudian menerima Hadiah Nobel Ekonomi tahun 2020 atas perbaikan teori lelang dan penemuan format lelang baru.

## 6. Iklan Digital dan Mekanisme GSP

Aplikasi penting teori lelang terdapat dalam iklan pencarian digital. GSP merupakan salah satu mekanisme berpengaruh dalam sistem iklan; aturan yang dipakai dapat berbeda menurut platform dan periode.

```mermaid
flowchart TD
    Query[Pengguna melakukan pencarian] --> Match[Pilih iklan yang relevan]
    Match --> Rank[Hitung peringkat dari tawaran dan kualitas]
    Rank --> Slots[Alokasikan slot iklan]
    Slots --> Price[Tentukan harga untuk melewati peringkat berikutnya]
```

### 6.1 Apa Itu Generalized Second Price (GSP)?
Dalam lelang penempatan iklan berperingkat $k \in \{1, 2, \dots, K\}$ dengan rasio klik-tayang (CTR) menurun $\alpha_1 > \alpha_2 > \dots$:
- Pengiklan diurutkan berdasarkan skor gabungan $S_i = \text{Bid}_i \times \text{CTR}_i$.
- Pengiklan pada posisi $k$ membayar tarif minimum untuk mengalahkan skor posisi di bawahnya:

$$P_k = \frac{\text{Bid}_{k+1} \times \text{CTR}_{k+1}}{\text{CTR}_k} + 0.01$$

### 6.2 Insentif dan Batasan GSP
GSP umumnya tidak memiliki strategi pelaporan jujur yang dominan seperti lelang Vickrey atau mekanisme VCG. Dalam beberapa asumsi, GSP memiliki keseimbangan lokal bebas iri (Locally Envy-Free Equilibrium), tetapi sifat ini tidak membuat GSP secara strategis identik dengan VCG.

### 6.3 Header Bidding dan Pergeseran ke Harga Pertama
Header bidding memungkinkan penerbit meminta tawaran secara bersamaan dari beberapa pihak pembeli iklan, sehingga mengurangi ketergantungan pada proses waterfall yang menghubungi pembeli satu per satu. Perubahan ini ikut memperluas penggunaan lelang harga pertama. Penerapannya berbeda-beda antarplatform dan waktu.

```mermaid
flowchart TD
    Waterfall[Permintaan pembeli secara berurutan] --> Limit[Tidak semua pembeli bersaing pada saat yang sama]
    Limit --> Header[Header bidding mengumpulkan tawaran paralel]
    Header --> FirstPrice[Penggunaan lelang harga pertama meningkat]
```

## 7. Pelajaran Masa Kini dan Arah Berikutnya

Teori lelang dan desain mekanisme menunjukkan bahwa aturan dapat dirancang agar insentif peserta lebih selaras dengan alokasi yang bermanfaat secara sosial. Namun, tidak ada satu format yang selalu terbaik: informasi, persaingan, risiko, biaya komputasi, dan tujuan kebijakan perlu dipertimbangkan.

| Konsep | Penerapan | Pelajaran desain |
| :--- | :--- | :--- |
| Lelang Vickrey | Lelang dengan pembayaran berdasarkan tawaran pesaing | Memisahkan tawaran dari pembayaran dapat mendorong pengungkapan nilai yang jujur. |
| Ekuivalensi pendapatan | Membandingkan pengadaan dan lelang | Asumsi dan insentif lebih penting daripada bentuk aturan yang tampak. |
| Kutukan pemenang | Sumber daya dan akuisisi perusahaan | Perhitungkan informasi yang terkandung dalam fakta bahwa kita menang. |
| SMRA | Alokasi lisensi pelengkap | Umpan balik bertahap membantu peserta menyesuaikan strategi. |
| GSP | Iklan digital | Periksa bagaimana peringkat, kualitas, dan harga berinteraksi. |

### Kesimpulan
Lelang Vickrey, ekuivalensi pendapatan, kutukan pemenang, SMRA, dan iklan digital memperlihatkan bahwa aturan pasar merupakan bagian penting dari teknologi ekonomi. Desain yang baik harus menggabungkan sifat matematis mekanisme dengan konteks kelembagaan dan batasan penerapannya.

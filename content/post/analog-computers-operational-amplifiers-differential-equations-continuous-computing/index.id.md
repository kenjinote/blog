---
title: "Menghitung Tanpa Membilang Angka: Sejarah, Fisika, dan Kebangkitan Komputer Analog"
description: "Dari mekanisme Antikythera, mesin prediksi pasang surut Lord Kelvin, dan penganalisis diferensial Vannevar Bush hingga integrator penguat operasional (Op-Amp), metode bootstrap umpan balik Kelvin, batas derau termal Johnson-Nyquist, serta kebangkitan komputasi analog dalam-memori (memristor) dan fotonik untuk AI."
slug: "analog-computers-operational-amplifiers-differential-equations-continuous-computing"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ilmu Komputer & Sains"
tags:
  - "Analog Computing"
  - "Operational Amplifiers"
  - "Differential Equations"
  - "Computer Architecture"
  - "History of Computing"
math: true
draft: false
---

## 1. Pendahuluan: Apakah "Komputasi" Selalu Berarti Menghitung Digit?

Ketika kita mendengar kata "komputer" saat ini, kita hampir selalu membayangkan <strong>komputer digital (Digital Computer)</strong>. Dalam paradigma digital, setiap fenomena kontinu di alam semesta fisik—gelombang suara, turbulensi fluida, orbit planet, hingga inferensi jaringan saraf—harus terlebih dahulu didiskritisasi melalui pencuplikan (*sampling*) dan kuantisasi menjadi barisan bit biner ($0$ dan $1$). Miliaran gerbang logika kemudian beralih mengikuti detak jam (*clock*) global untuk menghampiri matematika kontinu melalui miliaran langkah aritmetika elementer.

Namun, dari sudut pandang sejarah sains dan fisika, mereduksi seluruh perhitungan menjadi pencacahan digit diskrit (dari bahasa Latin *digitus*, "jari") sebenarnya adalah jalan memutar yang relatif baru. Hukum-hukum dasar alam—mekanika Newton, elektrodinamika Maxwell, persamaan fluida Navier-Stokes, dan persamaan gelombang Schrödinger—dirumuskan secara alami dalam bahasa <strong>variabel kontinu bernilai riil yang diatur oleh persamaan diferensial</strong>.

Jauh sebelum komputer digital mendominasi dunia pada pertengahan abad ke-20, para ilmuwan dan insinyur mengembangkan filosofi komputasi yang sama sekali berbeda: <strong>Komputer Analog (Analog Computer)</strong>.

Komputer analog sama sekali tidak membilang angka. Ia tidak memiliki alamat memori, penghitung program (*program counter*), siklus *clock* diskrit, maupun perulangan integrasi numerik iteratif (seperti metode Euler atau Runge-Kutta). Sebaliknya, komputer analog memecahkan masalah matematika dengan membangun <strong>sistem fisik—terdiri dari roda gigi, integrator gesekan cakram mekanis, penguat operasional (Op-Amp), kapasitor, atau interferometer optik—yang persamaan fisika pengaturnya bersifat isomorfik (identik secara matematis) dengan persamaan diferensial dari masalah yang sedang diteliti</strong>. Begitu sakelar dinyalakan, hukum Kirchhoff dan kekekalan muatan memaksa tegangan simpul kontinu $V(t)$ dan arus cabang $I(t)$ berevolusi secara waktu-nyata (*real-time*) mengikuti solusi eksak persamaan diferensial tersebut—tanpa galat pemotongan diskritisasi dan tanpa kemacetan von Neumann (*von Neumann bottleneck*) akibat perpindahan data antara memori dan prosesor.

Artikel ini mengupas tuntas sejarah dan fisika komputasi analog: mulai dari integrator mekanis James Thomson, Lord Kelvin, dan Vannevar Bush, penemuan penguat operasional (Op-Amp) dan metode *bootstrap* umpan balik Kelvin, batas termodinamika derau termal Johnson-Nyquist, hingga <strong>kebangkitan kembali komputasi analog pada abad ke-21</strong> melalui *Analog In-Memory Computing* (barisan *crossbar* memristor), fotonika silikon, dan rekayasa neuromorfik.

---

## 2. Silsilah Mekanis: Menjalankan Kalkulus dengan Roda Gigi dan Cakram

### 2.1 Dari Mekanisme Antikythera hingga Mistar Hitung

Komputer analog kompleks tertua yang diketahui dalam sejarah manusia adalah <strong>Mekanisme Antikythera</strong>, dibuat di Yunani Helenistik sekitar abad ke-2 SM. Dengan lebih dari tiga puluh roda gigi perunggu presisi (termasuk roda gigi diferensial episiklik), alat ini menghitung posisi ekliptika kontinu Matahari, Bulan, dan planet-planet serta siklus gerhana Saros. Pada tahun 1622, berlandaskan penemuan logaritma oleh John Napier, William Oughtred menciptakan <strong>mistar hitung (Slide Rule)</strong> yang memetakan bilangan riil positif $x$ ke panjang fisik yang sebanding dengan $\log_{10} x$, mengubah perkalian $x \cdot y$ menjadi penjumlahan mekanis kontinu dari dua pergeseran panjang $\log_{10} x + \log_{10} y = \log_{10}(xy)$.

### 2.2 James Thomson, Lord Kelvin, dan Integrator Cakram-Roda

Lompatan besar untuk memecahkan <strong>persamaan diferensial</strong> secara mekanis terjadi pada tahun 1876 ketika <strong>James Thomson</strong>, kakak laki-laki William Thomson (<strong>Lord Kelvin</strong>), menemukan <strong>Integrator Cakram-dan-Roda Gesek (Wheel-and-Disk Integrator)</strong>:

1. Sebuah <strong>cakram horizontal</strong> berputar sebesar sudut infinitesimal $dx$ yang sebanding dengan variabel bebas $x$.
2. Sebuah <strong>roda gesek vertikal</strong> kecil berjari-jari $a$ menekan permukaan cakram pada jarak radial $y(x)$ dari pusat cakram (mewakili fungsi integran).
3. Saat cakram berputar sebesar $dx$, panjang busur yang ditempuh di bawah titik kontak adalah $y(x)\,dx$. Dengan asumsi menggelinding sempurna tanpa selip, sudut putar $dz$ roda gesek memenuhi $a\,dz = y(x)\,dx$, sehingga total sudut rotasi roda $z(x)$ secara fisik menghitung integral tentu:

$$z(x) = \frac{1}{a} \int_{x_0}^{x} y(x')\,dx'$$

Lord Kelvin menggunakan integrator ini untuk membangun <strong>Mesin Prediksi Pasang Surut (Tide-Predicting Machine)</strong> yang menjumlahkan komponen harmonik gravitasi Bulan dan Matahari $\sum_k A_k \cos(\omega_k t + \phi_k)$ untuk menggambar kurva pasang surut kontinu selama satu tahun penuh hanya dalam empat jam.

### 2.3 Penganalisis Diferensial Vannevar Bush dan Penguat Torsi

Menggabungkan beberapa integrator mekanis secara berantai sempat terhambat selama puluhan tahun oleh <strong>rendahnya torsi keluaran</strong> roda gesek yang mudah selip jika diberi beban mekanis. Pada tahun 1931 di MIT, <strong>Vannevar Bush</strong> memecahkan masalah ini dengan menciptakan <strong>Penguat Torsi Mekanis (Torque Amplifier)</strong> berbasis prinsip kerekan kapal (*capstan*), yang melipatgandakan torsi ribuan kali menggunakan motor listrik eksternal tanpa membebani roda integrator. Pada tahun 1941, <strong>Claude Shannon</strong> membuktikan dalam *Mathematical Theory of the Differential Analyzer* bahwa fungsi yang dapat dibangkitkan oleh sejumlah berhingga integrator ekuivalen secara eksak dengan solusi <strong>Persamaan Diferensial Aljabar (ADE)</strong>.

```mermaid
flowchart TD
    subgraph Mechanical ["Komputer Analog Mekanis (1876–1940-an: Kelvin & Bush)"]
        M1["Representasi Fisik: Sudut Putar Poros θ(t) & Pergeseran Linear y(t)"]
        M2["Operator Inti: Integrator Cakram-dan-Roda (dz = (1/a) y dx)"]
        M3["Penguatan Sinyal: Penguat Torsi Mekanis Capstan"]
        M4["Batas Fisik: Celah Roda Gigi, Selip Gesekan & Inersia (Menit per Komputasi)"]
        M1 --> M2 --> M3 --> M4
    end

    subgraph Electronic ["Komputer Analog Elektronik (1940–1970-an: Bell Labs & Op-Amp)"]
        E1["Representasi Fisik: Tegangan Simpul V(t) & Arus Cabang I(t)"]
        E2["Operator Inti: Penguat Operasional (Op-Amp) + Resistor R + Kapasitor C"]
        E3["Rangkaian Inti: Penjumlah Pembalik & Integrator Miller (V_out = -(1/RC) ∫ V_in dt)"]
        E4["Keunggulan: Kecepatan Milidetik/Mikrodetik & Konfigurasi Panel Kabel"]
        E1 --> E2 --> E3 --> E4
    end

    Mechanical ==>|"Penemuan Umpan Balik Negatif & Op-Amp Elektronik"| Electronic
```

---

## 3. Jantung Komputasi Analog Elektronik: Penguat Operasional (Op-Amp)

Selama Perang Dunia II, <strong>Karl D. Swartzel Jr.</strong> (Bell Labs), <strong>Helmut Hoelzer</strong> (perancang komputer analog pemandu roket V-2), dan <strong>John R. Ragazzini</strong> (Universitas Columbia) menggantikan poros baja mekanis dengan rangkaian tabung vakum elektronik. Istilah <strong>"Operational Amplifier (Op-Amp)"</strong> sendiri diciptakan oleh Ragazzini pada tahun 1947 untuk menyebut penguat arus searah berpenguatan tinggi yang dirancang khusus guna melakukan <strong>operasi matematika</strong> (penjumlahan, penskalaan, dan integrasi).

### 3.1 Op-Amp Ideal dan Keajaiban "Ground Semu (Virtual Ground)"

Dengan penguatan simpal terbuka $A_{\text{OL}} \sim 10^5 \text{–} 10^8$, tegangan keluaran adalah $V_{\text{out}} = A_{\text{OL}}(V_+ - V_-)$. Dengan menghubungkan terminal non-pembalik ke *ground* ($V_+ = 0\,\text{V}$) dan menerapkan <strong>umpan balik negatif (Negative Feedback)</strong> ke terminal pembalik $V_-$, batas $A_{\text{OL}} \to \infty$ (dan impedansi masukan tak hingga $Z_{\text{in}} \to \infty$) menghasilkan:

$$V_+ - V_- = \frac{V_{\text{out}}}{A_{\text{OL}}} \to 0 \implies V_- = V_+ = 0\,\text{V}, \quad I_- = 0$$

Simpul $V_-$ terkunci pada potensial $0\,\text{V}$ meskipun tidak terhubung secara fisik ke *ground*: inilah <strong>Ground Semu (Virtual Ground)</strong>, yang menghapus ketidakstabilan internal penguat dari persamaan matematika!

### 3.2 Penurunan Eksak Penjumlah dan Integrator Miller

1. <strong>Penjumlah Pembalik Berbobot (Summing Amplifier)</strong>:
   Dengan menerapkan Hukum Arus Kirchhoff (KCL) pada simpul *virtual ground* ($V_- = 0$) untuk $N$ tegangan masukan $V_k(t)$ melalui resistor $R_k$ dan resistor umpan balik $R_f$:
   $$\sum_{k=1}^N \frac{V_k(t)}{R_k} + \frac{V_{\text{out}}(t)}{R_f} = 0 \implies V_{\text{out}}(t) = -\sum_{k=1}^N \left(\frac{R_f}{R_k}\right) V_k(t)$$
2. <strong>Integrator Waktu-Kontinu Miller (Miller Integrator)</strong>:
   Mengganti $R_f$ dengan kapasitor $C$ menghasilkan arus pengisian $I_C(t) = C \frac{d V_{\text{out}}(t)}{dt}$, sehingga berdasarkan KCL:
   $$\frac{V_{\text{in}}(t)}{R} + C \frac{d V_{\text{out}}(t)}{dt} = 0 \implies V_{\text{out}}(t) = -\frac{1}{RC} \int_0^t V_{\text{in}}(\tau)\,d\tau + V_{\text{out}}(0)$$
3. <strong>Mengapa Komputer Analog Pantang Menggunakan Diferensiator dan Hanya Menggunakan Integrator</strong>:
   Dalam domain frekuensi ($s = j\omega$), integrator memiliki penguatan $|H_{\text{int}}(\omega)| = \frac{1}{\omega RC}$ yang bekerja sebagai <strong>filter lolos-rendah (low-pass filter)</strong> peredam derau frekuensi tinggi. Sebaliknya, diferensiator memiliki penguatan $|H_{\text{diff}}(\omega)| = \omega RC$ (<strong>filter lolos-tinggi</strong>) yang memperkuat derau frekuensi tinggi $\varepsilon \sin(\omega_{\text{high}} t)$ sebesar faktor $\omega_{\text{high}}$, langsung membuat Op-Amp jenuh dan berosilasi.

---

## 4. Memecahkan Persamaan Diferensial lewat Pengabelan: Metode Bootstrap Kelvin

### 4.1 Sintesis rangkaian osilator harmonik teredam

Untuk menyelesaikan persamaan osilator harmonik teredam $m \ddot{x} + c \dot{x} + k x = F(t)$ hanya dengan integrator, <strong>metode umpan balik (Bootstrap) Kelvin</strong> dilakukan dalam empat langkah:

1. <strong>Isolasi turunan orde tertinggi</strong>: $\ddot{x}(t) = -\frac{c}{m}\dot{x}(t) - \frac{k}{m}x(t) + \frac{1}{m}F(t)$.
2. <strong>Asumsikan kabel pembawa sinyal tegangan $\ddot{x}(t)$ sudah tersedia</strong>.
3. <strong>Integrasikan secara berantai</strong>: Integrator pembalik pertama (kondisi awal $-v_0$) menghasilkan $-\dot{x}(t)$, dan integrator pembalik kedua (kondisi awal $+x_0$) menghasilkan solusi $+x(t)$.
4. <strong>Tutup simpal umpan balik (Bootstrap)</strong>: Gabungkan $-\dot{x}(t)$, $-x(t)$, dan $F(t)$ melalui potensiometer dan penjumlah untuk membentuk ruas kanan persamaan, lalu <strong>hubungkan keluarannya langsung kembali ke simpul masukan $\ddot{x}(t)$ yang diasumsikan pada langkah 2!</strong>

```mermaid
flowchart LR
    F["Tegangan Gaya +F(t)"] -->|"Potensiometer 1/m"| SUM["Penjumlah Pembalik (Σ)"]
    SUM -->|"Simpul Bootstrap: d²x/dt²"| INT1["Integrator 1 (-∫dt)<br/>Kondisi Awal: -v₀"]
    INT1 -->|"Keluaran: -dx/dt"| INT2["Integrator 2 (-∫dt)<br/>Kondisi Awal: +x₀"]
    INT2 -->|"Solusi: +x(t)"| OUT["Osiloskop / Plotter"]
    INT1 -->|"Redaman: -c/m"| SUM
    INT2 -->|"Kekakuan Pegas: +k/m"| INV["Inverter (-1)"]
    INV -->|"- (k/m) x(t)"| SUM
```

---

### 4.2 Penskalaan amplitudo dan waktu serta operasi nonlinear

Penskalaan amplitudo (misalnya, $\pm 10\,\text{V}$ sebagai satu unit mesin) dan penskalaan waktu menyesuaikan rentang sinyal serta kecepatan simulasi. Pengali quarter-square berdasarkan identitas $XY=\frac{1}{4}[(X+Y)^2-(X-Y)^2]$ dan generator fungsi dioda dapat mendekati operasi nonlinear untuk menyelesaikan persamaan diferensial nonlinear secara real-time.

---


## 5. Fisika presisi dan derau: mengapa digital menggeser analog?

Komputer analog menyelesaikan sistem persamaan diferensial secara paralel dalam waktu real-time $O(1)$, tetapi presisi fisiknya dibatasi oleh derau dan toleransi komponen.

### 5.1 Derau termal, derau tembakan, dan hanyutan integrator

Pada suhu mutlak $T>0\,\text{K}$, resistor $R$ menghasilkan derau termal Johnson-Nyquist dalam lebar pita $\Delta f$:

$$v_{\text{rms}}=\sqrt{4k_BTR\Delta f}$$

Selain itu terdapat derau tembakan $i_{\text{rms}}=\sqrt{2eI_{\text{DC}}\Delta f}$, derau flicker $1/f$ berfrekuensi rendah, serta hanyutan tegangan offset DC $V_{\text{os}}$ akibat perubahan suhu. Integrator mengakumulasi offset kecil sebagai $-\frac{V_{\text{os}}}{RC}t$ dan dapat membuat keluaran jenuh. Penguat stabilisasi chopper yang diperkenalkan Edwin Goldberg pada 1949 mengurangi masalah ini.

### 5.2 Biaya eksponensial untuk meningkatkan presisi

Untuk rentang penuh $V_{\max}$ dan lantai derau $v_{\text{noise}}$, jumlah bit efektif (ENOB) adalah:

$$b_{\text{analog}}=\log_2\left(\frac{V_{\max}}{v_{\text{noise}}}\right)=\frac{1}{2}\log_2(\text{SNR}_{\text{power}})$$

Empat digit desimal (galat relatif $10^{-4}$) setara dengan sekitar 13,3 bit; sepuluh digit memerlukan sekitar 34 bit. Presisi ganda IEEE 754 memiliki mantisa 53 bit dan mencapai kira-kira 16 digit desimal. Untuk menyatakan $b$ bit secara analog, rasio daya sinyal terhadap derau harus mencapai $2^{2b}$: setiap bit tambahan memerlukan daya sinyal empat kali lebih besar atau sumber daya fisik tambahan untuk menekan derau. Karena itu biaya presisi analog tumbuh eksponensial $O(2^{2b})$, sementara biaya digital biasanya tumbuh linear atau polinomial $O(b)$ hingga $O(b^2)$.

| Dimensi | Komputer analog elektronik | Komputer digital (Von Neumann) |
| :--- | :--- | :--- |
| <strong>Representasi informasi</strong> | Besaran fisik kontinu $V(t), I(t)$ | Kata biner diskret selebar $b$ bit |
| <strong>Integrasi</strong> | Integrasi fisik kontinu muatan kapasitor | Aproksimasi numerik pada langkah waktu $\Delta t$ |
| <strong>Paralelisme dan waktu</strong> | Paralelisme spasial; real-time $O(1)$ terhadap $N$ | Multiplexing waktu pada ALU terbatas; $O(N\sim N^3)$ |
| <strong>Presisi praktis</strong> | 3–4 digit desimal (10–14 bit) | Dapat ditingkatkan; presisi ganda 64 bit sekitar 16 digit |
| <strong>Biaya untuk presisi $b$</strong> | Eksponensial $O(2^{2b})$ | Linear/polinomial $O(b\sim b^2)$ |
| <strong>Perangkat keras menurut $N$</strong> | Satu rangkaian fisik untuk tiap variabel | ALU yang sama dapat digunakan ulang |
| <strong>Pemrograman ulang</strong> | Mengubah kabel panel secara manual | Mengubah perangkat lunak tersimpan |

---

## 6. Era keemasan komputer hibrida dalam program Apollo

Pada 1960-an dan 1970-an, simulasi real-time dinamika penerbangan enam derajat kebebasan (6-DoF), aktuator, dan mesin membutuhkan paralelisme komputer analog. Navigasi lunar jarak jauh membutuhkan presisi digital agar galat tidak terakumulasi.

**Komputer hibrida** menghubungkan kedua sistem dengan konverter analog-ke-digital (A/D) dan digital-ke-analog (D/A) berkecepatan tinggi. Bagian analog menyimulasikan dinamika penerbangan dan propulsi secara real-time; bagian digital menangani navigasi lunar presisi, interpolasi tabel, logika misi, serta penyetelan dan kalibrasi rangkaian analog secara otomatis. Sistem EAI di pusat NASA seperti Marshall dan Houston menjadi inti fisik simulator modul lunar Apollo.

---

## 7. Kebangkitan abad ke-21: komputasi analog untuk AI, fotonika, dan fisika kuantum

Penskalaan CMOS mendekati batas atomik, sementara perpindahan data antara memori dan prosesor menghabiskan banyak energi pada pembelajaran mendalam dan model bahasa besar.

### 7.1 Bottleneck von Neumann dan energi komputasi AI

Lebih dari 99% operasi jaringan saraf dalam modern berupa perkalian matriks-vektor:

$$y_i=\sum_{j=1}^{N}W_{ij}x_j$$

Memindahkan bobot dari DRAM dapat menghabiskan energi 100–1.000 kali lebih besar daripada perkalian digital. Banyak model juga memadai dengan presisi 4–8 bit (`INT4`/`INT8`), kondisi yang cocok untuk komputasi analog.

### 7.2 Komputasi analog dalam memori dan crossbar memristor

Matriks memristor (ReRAM/PCM) menyimpan bobot sebagai konduktansi $G_{ij}=1/R_{ij}$. Tegangan $V_j$ pada kabel baris menghasilkan arus $I_{ij}=G_{ij}V_j$ menurut hukum Ohm; hukum arus Kirchhoff menjumlahkan arus kolom:

$$I_i=\sum_{j=1}^{N}G_{ij}V_j$$

```mermaid
flowchart TD
    subgraph Crossbar ["Crossbar analog (komputasi dalam memori)"]
        V["Vektor input: tegangan V₁, V₂, ..., Vₙ pada baris"]
        G["Konduktansi Gᵢⱼ (= 1/Rᵢⱼ) menyimpan bobot Wᵢⱼ"]
        O["Arus kolom Iᵢ = Σⱼ Gᵢⱼ Vⱼ (hukum Ohm dan Kirchhoff)"]
        M["Perkalian matriks-vektor berlangsung di dalam memori"]
        V --> G --> O --> M
    end
```

### 7.3 Prosesor fotonik, chip neuromorfik, dan mesin Ising

Jaringan interferometer Mach-Zehnder (MZI) menggunakan interferensi cahaya untuk mengalikan matriks. Chip neuromorfik memodelkan dinamika neuron pada wilayah subthreshold transistor. Neural ODE dan jaringan saraf cair menyatakan jaringan sebagai persamaan diferensial kontinu, sedangkan mesin Ising menggunakan sistem fisik untuk mencari solusi optimasi.

---

## 8. Kesimpulan: sintesis diskret dan kontinu

Gagasan komputer analog—menghitung tanpa menghitung digit—bukan peninggalan masa lalu. Komputasi merupakan manipulasi simbol abstrak sekaligus proses fisik alam. Pada abad ke-20, logika digital dipilih untuk mengatasi batas derau dan toleransi komponen; pada abad ke-21, biaya energi pemindahan data membuat paralelisme hukum fisika kembali menarik.

Komputasi digital menyediakan kontrol logika presisi dan koreksi kesalahan; komputasi analog menyelesaikan aljabar linear, persamaan diferensial, dan simulasi fisik secara paralel dengan energi rendah. Perpaduan keduanya pada silikon dan fotonik dapat membuka jalan bagi komputasi generasi berikutnya.
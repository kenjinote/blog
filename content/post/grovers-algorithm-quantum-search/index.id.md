---
title: "Algoritma Grover: Seberapa Cepat Komputer Kuantum Melakukan Pencarian"
description: "Penjelasan mendetail mengenai algoritma pencarian kuantum, latar belakang matematika, implementasi dengan Qiskit, serta dampaknya pada kriptografi."
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. Pendahuluan: pencarian tak terstruktur dan komputasi kuantum

Pencarian muncul dalam banyak tugas komputasi, misalnya mencari entri basis data atau menguji kandidat kunci kriptografi. Beberapa masalah, seperti mencari rute optimal, memiliki struktur yang dapat dimanfaatkan dan tidak otomatis tergolong pencarian tak terstruktur.

Di sini kita mempertimbangkan pencarian di antara $N$ kandidat, dengan satu-satunya pengujian untuk menentukan apakah kandidat merupakan solusi. Jika hanya ada satu solusi, pencarian oracle klasik memerlukan hingga $N$ kueri pada kasus terburuk, atau sekitar $N/2$ kueri rata-rata jika posisi solusi seragam. Dalam model kompleksitas kueri standar, algoritma kuantum Grover mengurangi jumlahnya menjadi $O(\sqrt{N})$, yaitu peningkatan kuadratik untuk masalah ini. Lihat makalah asli Grover dan bukti optimalitas berikutnya. ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Batas $O(N)$ dan $O(\sqrt{N})$ menghitung kueri oracle. Batas ini tidak mencakup biaya implementasi oracle, penyiapan data, akses memori, waktu jalan total, atau energi. Jadi, hasil tersebut bukan batas fisik bagi semua masalah pencarian maupun keunggulan waktu jalan umum komputer kuantum.

Dalam pencarian kunci seperti AES-128 terdapat $2^{128}$ kemungkinan kunci, dan pencarian Grover ideal memerlukan sekitar $(\pi/4)2^{64}$ kueri oracle. Angka itu saja tidak menentukan kelayakan serangan kriptografi nyata; biaya praktis dibahas pada Bagian 6.

## 2. Dasar-dasar Mekanika Kuantum: Superposisi dan Amplitudo Probabilitas

Untuk memahami algoritma Grover, pertama-tama kita perlu memahami metode representasi dasar dari informasi kuantum. Pada komputer klasik, unit terkecil informasi adalah "Bit" yang mengambil kondisi "0" atau "1". Pada komputer kuantum, unit terkecilnya disebut "Qubit (Quantum Bit)".

Ciri utama dari qubit adalah sifat "Superposisi (Superposition)", di mana qubit bisa berada pada keadaan "0" dan "1" secara bersamaan. Secara matematis, status suatu qubit $|\psi\rangle$ dinyatakan sebagai kombinasi linear dari status basis $|0\rangle$ dan $|1\rangle$:

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

Di sini, $\alpha$ dan $\beta$ adalah bilangan kompleks, dan disebut "Amplitudo Probabilitas (Probability Amplitude)". Ketika sebuah qubit diamati, probabilitas untuk mendapatkan status $|0\rangle$ adalah $|\alpha|^2$, dan untuk status $|1\rangle$ adalah $|\beta|^2$. Karena total probabilitas harus bernilai 1, maka kondisi normalisasi berikut harus terpenuhi:

$$ |\alpha|^2 + |\beta|^2 = 1 $$

Jika kita menyusun n buah qubit, dimensi ruang statusnya menjadi $2^n$. Misalnya, status 3 qubit bisa direpresentasikan sebagai superposisi dari $2^3 = 8$ basis status.

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

Algoritma Grover menggunakan mekanisme di mana ke-$2^n$ probabilitas ini (semua kemungkinan target pencarian) diinisialisasi dengan amplitudo probabilitas yang sama, kemudian menggunakan interferensi kuantum (Quantum Interference) untuk memperkuat amplitudo probabilitas dari kondisi jawaban yang benar saja, sehingga jawaban yang benar akan diperoleh dengan probabilitas tinggi saat diamati. Proses ini disebut "Amplifikasi Amplitudo (Amplitude Amplification)".

## 3. Formulasi Masalah: Apa itu Oracle?

Pada algoritma Grover, masalah pencarian diformulasikan secara matematis sebagai berikut:

Misalkan indeks yang menjadi target pencarian adalah $x \in \{0, 1\}^n$. Jumlah total elemennya adalah $N = 2^n$. Misalkan ada fungsi $f(x)$ yang mengembalikan nilai $1$ hanya jika input $x$ adalah indeks yang benar (target), dan $0$ pada kasus lainnya.

- Untuk target: $f(x) = 1$
- Bukan target: $f(x) = 0$

Tujuan kita adalah mengevaluasi fungsi $f(x)$ guna menemukan $x$ (mari kita sebut $w$) yang menghasilkan $f(x) = 1$. Dalam algoritma klasik, tidak ada cara lain selain mencoba berbagai kemungkinan $x$ satu per satu (kueri) sampai hasil $1$ didapat.

Pada komputasi kuantum, operator mirip *black box* yang mengevaluasi fungsi $f(x)$ ini disebut "Oracle Kuantum (Quantum Oracle)". Oracle $U_f$ melakukan transformasi uniter terhadap status kuantum sebagai berikut:

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

Di sini, $|y\rangle$ adalah qubit bantu (ancilla bit), dan $\oplus$ merupakan penjumlahan modulo 2 (XOR).

Dalam algoritma Grover, ada teknik yang digunakan di mana qubit bantu $|y\rangle$ diinisialisasi ke status $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ lalu diaplikasikan ke Oracle (teknik *Phase Kickback*). Hasilnya, kerja dari Oracle disederhanakan menjadi:

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

Dengan kata lain, Oracle $U_f$ membalikkan fasa (tanda) pada status jawaban yang benar $|w\rangle$, sementara status lainnya dibiarkan apa adanya.

- Jika jawaban benar: $U_f |w\rangle = -|w\rangle$
- Jika jawaban salah: $U_f |x\rangle = |x\rangle \quad (x \neq w)$

Jika direpresentasikan dalam matriks, $U_f$ menjadi matriks diagonal di mana hanya komponen diagonal dari indeks jawaban benar yang bernilai $-1$, dan yang lainnya $1$.

## 4. Mekanisme Iterasi Grover (Grover Iteration)

Algoritma Grover terdiri dari 4 langkah utama berikut:

1. **Inisialisasi (Initialization)**
2. **Pembalikan Fasa oleh Oracle (Oracle Phase Flip)**
3. **Pembalikan terhadap Nilai Rata-rata (Inversion About the Mean / Diffusion Operator)**
4. **Pengukuran (Measurement)**

Kombinasi langkah 2 dan 3 disebut "Iterasi Grover (Grover Iteration)". Dengan mengulang langkah ini beberapa kali secara optimal, amplitudo probabilitas dari status jawaban yang benar akan dimaksimalkan.

```mermaid
flowchart TD
    A["Status Awal |0...0>"] --> B["Transformasi Hadamard (H)"]
    B --> C["Status superposisi merata |s>"]
    
    subgraph GroverIteration ["Iterasi Grover (O(√N) kali)"]
        C --> D["Oracle U_f (Pembalikan Fasa)"]
        D --> E["Operator Difusi U_s (Pembalikan thd Rata-rata)"]
    end
    
    E --> F["Pengukuran (Mendapat jawaban benar |w> prob. tinggi)"]
```

### 4.1 Inisialisasi

Pertama-tama, inisialisasi semua n qubit ke status $|0\rangle$. Kemudian terapkan Gerbang Hadamard (Hadamard Gate, $H$) ke setiap qubit untuk menciptakan status superposisi merata $|s\rangle$ di mana semua status memiliki amplitudo probabilitas yang sama.

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

Pada status ini, probabilitas untuk mengamati semua status adalah sama, yaitu $1/N$. Semua amplitudo probabilitas bernilai $\frac{1}{\sqrt{N}}$.

### 4.2 Pembalikan Fasa oleh Oracle

Terapkan Oracle $U_f$ ke status superposisi $|s\rangle$. Seperti yang dijelaskan sebelumnya, hanya tanda (fasa) amplitudo probabilitas jawaban benar $|w\rangle$ yang akan dibalik.

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

Operasi ini hanya membuat amplitudo dari jawaban benar menjadi negatif, namun nilai probabilitasnya (kuadrat absolut amplitudo) tidak berubah. Jadi pada titik ini probabilitas mendapatkan jawaban benar tetap $1/N$. Karenanya kita perlu langkah selanjutnya.

### 4.3 Operator Difusi (Pembalikan terhadap Rata-rata)

Berikutnya kita terapkan Operator Difusi (Diffusion Operator) $U_s$. Operasi ini membalikkan amplitudo probabilitas setiap status menggunakan "nilai rata-rata" amplitudo seluruh status sebagai titik pusatnya.

Secara matematis, $U_s$ didefinisikan sebagai:

$$ U_s = 2|s\rangle\langle s| - I $$

Di sini $I$ adalah matriks identitas. Mari kita coba memahaminya secara intuitif.

1. Setelah Oracle diterapkan, amplitudo jawaban benar menjadi minus, sementara yang lain positif.
2. Rata-rata seluruh amplitudo pun menjadi sedikit lebih kecil dari awal $\frac{1}{\sqrt{N}}$.
3. Karena amplitudo jawaban yang salah (positif) lebih besar dari rata-rata baru ini, ketika dibalikkan thd rata-rata nilainya akan menjadi **lebih kecil**.
4. Sebaliknya, amplitudo jawaban yang benar (minus) berada jauh di bawah nilai rata-rata (positif). Maka ketika dibalik, nilainya melesat tajam dan menjadi **jauh lebih besar** (positif).

Hasilnya, probabilitas jawaban salah akan turun dan jawaban benar akan dikuatkan. Pasangan (Oracle dan Difusi) ini $U_s U_f$ adalah satu "Iterasi Grover" (Grover Operator, $G$).

$$ G = U_s U_f $$

### 4.4 Interpretasi Geometris dan Perhitungan Jumlah Iterasi

Iterasi Grover dapat direpresentasikan secara elegan dalam geometri rotasi di bidang 2 dimensi.

Bayangkan ruang status sebagai bidang 2D yang dibentuk oleh dua vektor ortogonal: status jawaban benar $|w\rangle$ dan $|s'\rangle$ yang merupakan superposisi merata dari semua jawaban salah.

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

Status awal $|s\rangle$ dapat direpresentasikan di bidang ini sebagai vektor yang miring dari $|s'\rangle$ ke arah $|w\rangle$ dengan sudut $\theta$.

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

Di mana $\sin\theta = \frac{1}{\sqrt{N}}$. Jika $N$ cukup besar, bisa didekati dengan $\theta \approx \frac{1}{\sqrt{N}}$.

Secara matematis telah dibuktikan bahwa mengaplikasikan iterasi Grover $G$ satu kali sama dengan merotasi vektor status pada bidang 2D tersebut ke arah $|w\rangle$ sebesar $2\theta$.

Maka status setelah $k$ iterasi, yaitu $|\psi_k\rangle$, menjadi:

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

Tujuan kita adalah mendekatkan vektor ke $|w\rangle$ sedekat mungkin, yaitu membuat $\sin((2k+1)\theta) \approx 1$. Hal ini berarti sudutnya menjadi $\pi/2$ (90 derajat).

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

Jika $\theta \approx \frac{1}{\sqrt{N}}$ disubstitusikan lalu kita pecahkan untuk $k$, didapat:

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

Inilah bukti matematika mengapa algoritma Grover kompleksitasnya menjadi $O(\sqrt{N})$. Menariknya, jika iterasi dilakukan terlalu banyak, vektornya akan melewati $|w\rangle$ dan malah mengurangi probabilitas untuk mendapatkan jawaban benar. Jadi kita harus menghentikan iterasi pada jumlah yang optimal.

## 5. Implementasi di Python Menggunakan Qiskit

Sekarang mari kita lihat praktiknya menggunakan "Qiskit", *framework* kuantum *open source* milik IBM.

Demi kesederhanaan, mari kita gunakan $N=4$ ($n=2$ qubit). Misal jawabannya adalah $w = |11\rangle$ (indeks 3). Jumlah iterasi yang dibutuhkan adalah $\frac{\pi}{4}\sqrt{4} \approx 1.57$, artinya dengan 1 iterasi kita akan mendapatkan probabilitas yang sangat tinggi.

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Jumlah qubit
n = 2

# Inisialisasi sirkuit (2 qubit kuantum + 2 bit klasik untuk pengukuran)
qc = QuantumCircuit(n, n)

# 1. Inisialisasi: Terapkan Hadamard Gate
qc.h([0, 1])
qc.barrier()

# 2. Oracle: Membalikkan fasa |11> (Bisa menggunakan CZ gate)
# Kalikan -1 hanya pada |11>
qc.cz(0, 1)
qc.barrier()

# 3. Operator Difusi
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. Pengukuran
qc.measure([0, 1], [0, 1])

# Menggambar sirkuit (dapat dilihat di terminal/Jupyter)
print(qc.draw())

# Eksekusi di simulator
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\nHasil Pengukuran:", counts)
# Akan memperoleh {'11': 1000}, probabilitas 100% untuk jawaban benar
```

Pada contoh sederhana ini, kita membuat Oracle dan operator difusi hanya menggunakan *gate* dasar (H, X, CZ). Untuk $N=4$, secara teoritis satu kali iterasi akan menjamin 100% peluang mendapatkan $|11\rangle$. Dari kode di atas, Anda bisa langsung merasakan kekuatan dari "Paralelisme" dan "Interferensi" sirkuit kuantum.

Jika skalanya lebih besar, mendesain Oracle maupun Multi-Controlled Toffoli akan makin rumit, tapi prinsip dasarnya akan tetap sama berapapun jumlah qubitnya.

## 6. Algoritma Grover dan kriptografi

### Dampak pada kriptografi kunci simetris

AES-128 memiliki $2^{128}$ kemungkinan kunci. Dalam pencarian tak terstruktur ideal untuk satu kunci yang benar, Grover memerlukan sekitar $(\pi/4)2^{64}$ kueri ke oracle kuantum. Ini tidak sama dengan mencoba AES sebanyak $2^{64}$ kali pada komputer klasik: oracle harus menjalankan AES sebagai sirkuit kuantum reversibel dan memeriksa kunci kandidat.

Biaya serangan nyata mencakup jumlah dan kedalaman gerbang kuantum, koreksi kesalahan, waktu jalan, dan paralelisasi. Iterasi Grover harus dijalankan secara serial; paralelisasi tidak mempertahankan percepatan kuadratik yang sama tanpa biaya. NIST menjelaskan bahwa biaya perangkat keras kuantum dan kebutuhan serial ini dapat membuat keunggulan praktis Grover terhadap AES kecil atau tidak ada. Panduan NIST saat ini mengizinkan penggunaan AES-128, AES-192, dan AES-256 berlanjut, dengan asumsi tidak ditemukan kelemahan kriptanalisis baru. Karena itu, tidak tepat mengatakan komputer kuantum telah membuat AES-128 tidak aman dalam praktik atau NIST mewajibkan migrasi umum ke AES-256. ([FAQ NIST tentang kriptografi pascakuantum](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

Untuk AES-256, jumlah kueri Grover ideal sekitar $(\pi/4)2^{128}$. Ruang kunci yang lebih besar memberi margin tambahan, tetapi kompleksitas kueri saja tidak membuktikan bahwa serangan praktis dilakukan.

### Fungsi hash dan kriptografi kunci publik

Grover mengurangi kueri pencarian preimage generik secara kuadratik. Pencarian collision hash adalah masalah berbeda dan tidak seharusnya diberi kompleksitas Grover untuk preimage. Kriteria evaluasi pascakuantum NIST memperlakukan pencarian kunci AES dan pencarian collision SHA-3 sebagai serangan acuan yang berbeda. Ini tidak mendukung klaim bahwa Grover telah memicu migrasi umum ke SHA-384 atau SHA-512. ([Kriteria evaluasi NIST](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

Kriptografi kunci publik menghadapi ancaman berbeda: komputer kuantum toleran-kesalahan yang cukup besar dapat mengancam RSA dan kriptografi kurva eliptik melalui algoritma Shor. Ini berbeda dari pencarian kunci simetris oleh Grover.

## 7. Aplikasi dan arah penelitian

### Pencarian pada masalah NP-complete

Untuk masalah SAT dengan $n$ variabel, pencarian brute-force dapat memeriksa hingga $2^n$ penetapan. Dalam model oracle ideal, pencarian Grover mengurangi jumlah kueri menjadi $O(2^{n/2})$ jika terdapat satu solusi. Ini merupakan peningkatan kuadratik, tetapi tetap eksponensial terhadap $n; hal ini tidak membuat masalah NP-complete menjadi mudah secara umum. Metode hibrida yang menggabungkan heuristik klasik dan pencarian kuantum juga diteliti.

### Pembelajaran mesin kuantum dan quantum walk

Amplifikasi amplitudo dan estimasi amplitudo diteliti sebagai komponen beberapa algoritma pembelajaran mesin kuantum dan optimisasi. Manfaatnya bergantung pada konstruksi oracle, pemuatan data, koreksi kesalahan, dan model biaya; hal itu tidak membuktikan percepatan umum untuk pembelajaran.

Quantum walk merupakan kerangka lain untuk pencarian pada ruang terstruktur seperti graf. Beberapa konstruksinya berkaitan dengan amplifikasi amplitudo ala Grover, tetapi tidak tepat menyebut semua quantum walk sebagai generalisasi sederhana algoritma Grover. Kinerja bergantung pada graf dan model biaya. ([Algoritma pencarian](/id/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. Kesimpulan: kompleksitas kueri dan biaya eksekusi ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Hasil Grover adalah pengurangan kuadratik jumlah kueri untuk pencarian tak terstruktur dalam model oracle ideal. Dengan $N$ kandidat dan satu solusi, pencarian klasik memerlukan $O(N)$ kueri, sedangkan pencarian kuantum memerlukan $O(\sqrt{N})$. Hasil ini saja tidak membuktikan bahwa waktu nyata, energi, atau biaya total lebih rendah daripada komputasi klasik.

Perbandingan praktis perlu memasukkan implementasi dan pemeriksaan oracle, persiapan data, koreksi kesalahan kuantum, dan eksekusi serial. Kemungkinan memperoleh keuntungan bergantung pada struktur masalah, akses data, serta kinerja perangkat keras kuantum dan metode klasik. Pencarian Grover merupakan hasil dasar algoritma kuantum, tetapi kompleksitas kuerinya tidak sama dengan keunggulan waktu eksekusi yang umum.

---
title: '[PQC] Ancaman Komputer Kuantum dan Gambaran Utuh Kriptografi Pasca-Kuantum Generasi Berikutnya'
date: "2026-09-24T19:44:38+09:00"
slug: "post-quantum-cryptography"
tags: ["Teknologi Kriptografi", "PQC", "Keamanan", "Teknologi Generasi Berikutnya"]
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Kriptografi kunci publik memiliki risiko untuk didekripsi di masa mendatang akibat komersialisasi komputer kuantum. Artikel ini menjelaskan secara detail mekanisme dan pentingnya teknologi keamanan generasi berikutnya ''Kriptografi Pasca-Kuantum (PQC)'', yang sedang dikembangkan untuk melawan ancaman ini (Masalah Y2Q).'
---

## Pengantar: "Ancaman" terhadap Teknologi Kriptografi yang Dibawa oleh Komputer Kuantum

Dalam HTTPS serta sebagian sistem pembayaran dan pesan daring, kriptografi kunci publik membantu mengautentikasi pihak lain atau membentuk kunci bersama. Kunci sesi kemudian diturunkan, sedangkan data biasanya dilindungi dengan kriptografi simetris yang lebih efisien. Sistem kunci publik seperti RSA dan [kriptografi kurva eliptik (ECC)](/id/p/elliptic-curve-cryptography-math-cpp/) tetap menjadi komponen penting dunia digital.

Metode kriptografi ini didasarkan pada masalah matematika yang sulit, seperti "faktorisasi bilangan prima besar" atau "masalah logaritma diskrit", yang membutuhkan waktu astronomis untuk dipecahkan oleh komputer klasik saat ini (termasuk superkomputer). Namun, seiring dengan kemajuan pesat **Komputer Kuantum** dalam beberapa tahun terakhir, premis ini akan runtuh secara mendasar jika komputer tersebut dipraktikkan.

Pada 1994, Peter Shor menunjukkan bahwa [algoritmanya](/id/p/quantum-computing-shors-algorithm/) dapat menyelesaikan faktorisasi bilangan bulat dan logaritma diskret secara efisien dengan komputer kuantum yang cukup besar dan toleran terhadap kesalahan. Hal ini mengancam sistem enkripsi kunci publik dan tanda tangan seperti RSA dan ECC, yang keamanannya bergantung pada sulitnya masalah tersebut. Namun, bukan berarti semua enkripsi internet akan dibobol dengan cara yang sama: kriptografi simetris dan fungsi hash terdampak secara berbeda, dan langkah seperti penggunaan kunci yang lebih panjang sedang dipertimbangkan.

Lebih parah lagi, ada metode serangan yang disebut "Harvest Now, Decrypt Later (Curi data sekarang dan simpan, dekripsi nanti saat kriptografi dapat dipecahkan)". Data yang perlu dirahasiakan selama beberapa dekade, seperti informasi rahasia negara, kekayaan intelektual perusahaan, dan informasi biometrik individu, mungkin telah menjadi sasaran pencurian dengan premis bahwa mereka akan didekripsi di masa depan.

Untuk mengatasi krisis yang belum pernah terjadi sebelumnya ini, kriptografer dan lembaga penelitian di seluruh dunia mengerahkan seluruh upaya untuk mengembangkan teknologi kriptografi generasi berikutnya yang dapat mempertahankan keamanan dari serangan komputer kuantum, yaitu **Kriptografi Pasca-Kuantum (PQC: Post-Quantum Cryptography)** . Artikel ini akan menjelaskan secara rinci mulai dari dasar-dasar PQC, mekanisme algoritma utama, hingga tren standardisasi global terbaru yang didorong oleh Institut Nasional Standar dan Teknologi AS (NIST).

---

## Apa itu Kriptografi Pasca-Kuantum (PQC)?

Kriptografi Pasca-Kuantum (Post-Quantum Cryptography, PQC) adalah istilah umum untuk algoritma kriptografi yang dirancang agar dapat beroperasi di komputer klasik yang ada, namun tetap tahan terhadap serangan oleh komputer kuantum skala besar di masa depan (seperti Algoritma Shor).

Distribusi kunci kuantum (QKD) menggunakan keadaan kuantum untuk membantu dua pihak membentuk kunci bersama. Dengan asumsi protokol terpenuhi, gangguan pada sinyal kuantum dapat mengungkap sebagian upaya penyadapan. Namun dalam praktiknya QKD tidak membuat penyadapan selalu mustahil secara fisik: kelemahan perangkat dan serangan saluran samping dapat lolos dari deteksi, dan kanal komunikasi klasik harus diautentikasi. QKD juga memerlukan peralatan khusus dan sering kali serat optik khusus, dengan kendala biaya dan jarak. Lihat [penjelasan NIST](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).

Sebaliknya, PQC mencakup algoritma kriptografi yang dirancang untuk berjalan pada komputer klasik. Algoritma ini dapat diterapkan dalam perangkat lunak, perangkat keras, atau keduanya; jalur migrasi bergantung pada produk dan lingkungannya. Dukungan PQC pada infrastruktur, server, ponsel, dan peramban yang ada memerlukan pemeriksaan kompatibilitas protokol, pustaka, dan modul kriptografi, selain pembaruan perangkat lunak bila diperlukan. Fungsi kunci publik berbasis RSA atau ECC dimigrasikan ke PQC sesuai kasus penggunaannya.

---

## 4 Pendekatan Matematis Utama yang Mendukung PQC

Skema PQC dirancang berdasarkan keluarga masalah yang saat ini belum diketahui memiliki algoritma klasik atau kuantum yang efisien. Hal ini tidak membuktikan keamanan pascakuantum, dan sifat NP-sulit dari suatu masalah umum saja tidak menjamin keamanan skema tertentu. Penilaian keamanan bergantung pada formulasi masalah, parameter, dan analisis kriptografi yang spesifik. Berikut empat keluarga konstruksi utama.

### Pendekatan Utama Kriptografi Pasca-Kuantum (PQC)

```mermaid
graph LR
    PQC["Kriptografi Pasca-Kuantum PQC"] --> L["Kriptografi Berbasis Kisi Lattice-based"]
    PQC --> H["Kriptografi Berbasis Hash Hash-based"]
    PQC --> M["Kriptografi Polinomial Multivariabel Multivariate"]
    PQC --> C["Kriptografi Berbasis Kode Code-based"]
    
    L --> L1("FIPS 203: ML-KEM")
    L --> L2("FIPS 204: ML-DSA")
    
    H --> H1("FIPS 205: SLH-DSA")
    
    style PQC fill:#f9f,stroke:#333,stroke-width:2px
```

### 1. Kriptografi Berbasis Kisi (Lattice-based Cryptography)

Kisi didefinisikan oleh vektor basis; menemukan sembarang titik kisi bukanlah masalah sulit. Masalah yang relevan mencakup pencarian vektor terpendek atau terdekat beserta varian aproksimasinya. Belum diketahui algoritma klasik maupun kuantum yang efisien untuk contoh berdimensi tinggi terkait. LWE menambahkan galat kecil pada relasi linear di atas medan berhingga, sehingga pemulihan rahasia atau pembedaan sampel berderau menjadi sulit.

**Ringkasan Mekanisme:** 
Bayangkan titik-titik yang tak terhitung jumlahnya tersusun dalam pola kisi dalam ruang berdimensi sangat tinggi (ratusan hingga ribuan dimensi). Menemukan titik kisi tertentu itu mudah dalam 2 atau 3 dimensi, tetapi pada ratusan dimensi, baik komputer klasik maupun kuantum belum menemukan algoritma untuk menemukannya secara efisien. Secara khusus, masalah LWE memanfaatkan sifat di mana "menambahkan 'kebisingan (kesalahan)' kecil secara sengaja ke dalam sistem persamaan linear membuat sangat sulit untuk menebak variabel aslinya".

**Kelebihan:** 
- Berlaku untuk pembagian kunci (KEM) maupun tanda tangan digital.
- Kecepatan pemrosesan sangat tinggi (terkadang lebih cepat dari [RSA](https://kenji.blog/id/p/modern-cryptography-public-key-hash-signature/) atau [ECC](/id/p/elliptic-curve-cryptography-math-cpp/)).
- Ukuran kunci dan ciphertext relatif kecil, sehingga seimbang.

Sebagian besar algoritma yang saat ini distandarisasi oleh NIST (seperti ML-KEM dan ML-DSA) mengadopsi kriptografi berbasis kisi ini.

### 2. Kriptografi Berbasis Hash (Hash-based Cryptography)

Skema berbasis hash terutama digunakan untuk tanda tangan digital dan mengandalkan sifat keamanan fungsi hash kriptografis. Ini bukan bukti keamanan tanpa syarat; keamanannya bergantung pada fungsi hash, konstruksi, parameter, dan implementasi yang dipilih.

**Ringkasan Mekanisme:** 
Ini dimulai dengan skema tanda tangan sekali pakai (one-time signature) yang disebut "Tanda Tangan Lamport (Lamport Signature)", yang hanya dapat digunakan sekali. Dengan menggabungkannya ke dalam format data [struktur pohon](/id/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/) yang disebut "Merkle [Tree](https://kenji.blog/id/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/)", ia memungkinkan beberapa tanda tangan dengan satu pasang kunci.

**Kelebihan:** 
- Pada beberapa konstruksi, argumen keamanan dapat diturunkan ke sifat fungsi hash yang mendasarinya, tetapi tetap bergantung pada batas keamanan dan asumsi implementasi yang konkret.
- Skema ini menawarkan asumsi keamanan yang berbeda dari skema kisi, tetapi tidak menghilangkan risiko pada fungsi hash atau konstruksi tanda tangan.

**Kekurangan:** 
- Tidak dapat digunakan untuk pembagian kunci (KEM), hanya tanda tangan digital.
- Ukuran tanda tangan cenderung lebih besar.
- Ada versi "stateful" dan "stateless". Versi stateful (seperti XMSS) memiliki tingkat kesulitan implementasi yang tinggi karena perlu mengelola jumlah penggunaan kunci dengan ketat.

NIST menstandarisasi "SLH-DSA (sebelumnya SPHINCS+)" sebagai tanda tangan berbasis hash yang stateless.

### 3. Kriptografi Berbasis Polinomial Multivariabel (Multivariate Cryptography)

Masalah MQ umum, yaitu menyelesaikan sistem persamaan kuadrat multivariabel, bersifat NP-sulit dalam formulasi tertentu. Namun, ini adalah hasil kompleksitas kasus terburuk dan tidak dengan sendirinya membuktikan keamanan sistem kriptografi tertentu. Keamanan praktis bergantung pada cara sampel dan kunci publik dibuat, parameter, serta serangan yang diketahui. Proposal terdahulu seperti Rainbow telah dipatahkan oleh serangan klasik.

**Ringkasan Mekanisme:** 
Banyak skema multivariabel merupakan skema tanda tangan. Dalam konstruksi umum, trapdoor rahasia memungkinkan penyelesaian sistem kuadrat untuk membuat tanda tangan; persamaan pada kunci publik digunakan untuk memverifikasinya. Konstruksinya berbeda-beda, sehingga pembuatan tanda tangan tidak boleh digambarkan sebagai enkripsi teks biasa dengan kunci publik.

**Kelebihan:** 
- Beberapa konstruksi dapat menghasilkan tanda tangan berukuran kecil, tetapi tidak semua skema memiliki sifat ini.
- Kecepatan verifikasi juga bergantung pada skema dan implementasi; kecocokan untuk IoT perlu mempertimbangkan ukuran kunci dan tanda tangan serta biaya komputasi.

**Kekurangan:** 
- Ukuran kunci publik sangat besar (bisa mencapai puluhan hingga ratusan kilobyte).
- Di masa lalu, beberapa algoritma yang menonjol (seperti Rainbow) telah dipecahkan oleh serangan klasik, sehingga sedikit lebih sulit untuk membangun kepercayaan terhadap keamanannya dibandingkan dengan metode lain.

### 4. Kriptografi Berbasis Kode (Code-based Cryptography)

Kriptografi berbasis kode adalah penerapan teori "kode koreksi kesalahan" yang digunakan untuk memperbaiki kesalahan di jalur komunikasi ke dalam kriptografi. "Kriptografi McEliece" yang diusulkan pada tahun 1978 adalah yang paling terkenal, dan merupakan salah satu yang tertua di PQC.

**Ringkasan Mekanisme:** 
Dekode sindrom umum bersifat NP-sulit dalam formulasi standar, tetapi itu merupakan hasil untuk kasus terburuk. Keamanan kriptografi juga bergantung pada ketahanan terhadap serangan atas distribusi spesifik yang digunakan, seperti kode yang dibangkitkan secara acak. Varian McEliece dinilai berdasarkan kode, parameter, serta serangan klasik dan kuantum yang diketahui.

**Kelebihan:** 
- Varian McEliece telah diteliti selama puluhan tahun sejak diusulkan pada 1978, tetapi hal itu bukan jaminan keamanan. Saat ini belum diketahui serangan praktis yang mematahkan varian dengan parameter yang sesuai; analisis kriptografi terus berlangsung dan hasil baru dapat mengubah penilaian.
- Proses enkripsi dan dekripsi yang cepat.

**Kekurangan:** 
- Ukuran kunci publik sangat besar (bisa mencapai beberapa megabyte). Akibatnya, sulit digunakan dalam lingkungan dengan keterbatasan bandwidth atau memori (seperti handshake TLS).

---

## Tren Standardisasi PQC Terbaru oleh NIST

Institut Nasional Standar dan Teknologi AS (NIST) meluncurkan panggilan global untuk algoritma kriptografi pasca-kuantum generasi berikutnya pada tahun 2016, dan telah melalui beberapa putaran evaluasi ketat selama bertahun-tahun.

Pada tahun 2024, NIST akhirnya mengumumkan tiga algoritma berikut sebagai Standar Pemrosesan Informasi Federal (FIPS) resmi. Hal ini menyelesaikan fondasi yang kuat bagi organisasi di seluruh dunia untuk mulai mengimplementasikannya di lingkungan produksi.

### Standar FIPS yang Ditetapkan (2024)

1. **FIPS 203: ML-KEM (sebelumnya: CRYSTALS-Kyber)** 
   - **Tujuan:** Mekanisme enkapsulasi kunci (KEM) / Pembentukan rahasia bersama
   - **Teknologi Dasar:** Kriptografi Kisi (Module-LWE)
   - **Karakteristik:** FIPS 203 menstandarkan KEM untuk membentuk rahasia bersama. Protokol komunikasi menurunkan kunci simetris dari rahasia tersebut untuk mengenkripsi data. Standar ini dapat digunakan untuk menerapkan PQC pada protokol seperti TLS dan pesan aman. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

2. **FIPS 204: ML-DSA (sebelumnya: CRYSTALS-Dilithium)** 
   - **Tujuan:** Tanda Tangan Digital
   - **Teknologi Dasar:** Tanda tangan digital berbasis kisi modul. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
   - **Karakteristik:** FIPS 204 menetapkan ML-DSA untuk membuat dan memverifikasi tanda tangan digital. Penggunaannya untuk penandatanganan perangkat lunak atau dokumen bergantung pada dukungan protokol dan produk serta kebutuhan tiap penggunaan. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

3. **FIPS 205: SLH-DSA (sebelumnya: SPHINCS+)** 
   - **Tujuan:** Tanda Tangan Digital
   - **Teknologi Dasar:** Kriptografi Berbasis Hash (Stateless)
   - **Karakteristik:** FIPS 205 menetapkan tanda tangan stateless berbasis hash SLH-DSA dengan konstruksi berbeda dari ML-DSA. Ukuran tanda tangan dan kinerjanya perlu dipertimbangkan sesuai kebutuhan aplikasi; algoritma ini bukan cadangan universal yang dijamin untuk setiap kelemahan skema kisi. [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

### Mengejar Keragaman Lebih Lanjut

Pada Maret 2025, NIST memilih HQC sebagai KEM tambahan untuk melengkapi ML-KEM; standar FIPS-nya masih dikembangkan. FN-DSA yang berbasis FALCON juga sedang dikembangkan sebagai FIPS 206. NIST IR 8547 yang diterbitkan pada Oktober 2026 menetapkan penghapusan bertahap algoritma rentan kuantum dari standar NIST pada 2035, dengan migrasi lebih awal untuk sistem berisiko tinggi. Lihat [status PQC NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) dan [ringkasan IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).

## Skenario dan Tantangan Migrasi PQC: Pentingnya "Agility Kripto"

Setelah standar NIST diterbitkan, organisasi merencanakan migrasi PQC sesuai penggunaan dan risikonya. Untuk Sistem Keamanan Nasional AS (NSS), NSA menetapkan transisi bertahap ke CNSA 2.0 dan pada Desember 2026 meminta percepatan inventaris dependensi kriptografi serta rencana modernisasi. Panduan itu khusus untuk NSS; organisasi lain perlu mengikuti aturan dan standar yang berlaku serta menilai risikonya sendiri. Lihat [rencana NSA CNSA 2.0](https://www.nsa.gov/Resources/CNSA-Suite/) dan [anjuran migrasinya](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

### Mengadopsi Pendekatan Hibrida

Pendekatan hibrida menggabungkan algoritma klasik dan PQC untuk fungsi yang sama. Jika protokol mendukungnya, misalnya ECDHE dan ML-KEM dapat dipadukan untuk pembentukan kunci. Kombiner yang dirancang dengan benar dapat mempertahankan keamanan jika salah satu algoritma dipatahkan, tetapi menambah kompleksitas negosiasi, implementasi, dan interoperabilitas serta dapat meningkatkan risiko kesalahan. NSA tidak mewajibkan produk bersertifikat hibrida secara universal bagi NSS; penerapannya bergantung pada standar dan kebutuhan interoperabilitas. Lihat [FAQ NSA CNSA 2.0](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf).

### Mencapai Agility Kripto (Kelincahan Kriptografi)

Hal terpenting yang perlu disadari oleh perusahaan dan pengembang sistem ke depan adalah memastikan **"Agility Kripto (Crypto-Agility)"** . Desain arsitektur yang fleksibel yang memungkinkan algoritma kriptografi untuk dipertukarkan atau diperbarui dengan cepat tanpa menghentikan sistem saat cacat ditemukan pada algoritma atau standar baru muncul sangatlah penting.

Langkah pertama yang penting menuju migrasi PQC adalah membuat Inventaris Kriptografi (CBOM: Cryptography Bill of Materials) untuk memahami secara akurat "di mana", "kriptografi apa", dan "untuk tujuan apa" ia digunakan di dalam sistem internal.

---

## Kesimpulan: Bersiap untuk "Q-Day" yang Akan Datang

Sementara evolusi komputer kuantum akan membawa manfaat besar bagi umat manusia, itu juga merupakan ancaman terbesar bagi keamanan kriptografi yang merupakan fondasi masyarakat digital kita saat ini. Kriptografi Pasca-Kuantum (PQC) bukan lagi sekadar "topik penelitian masa depan yang jauh". Menyusul tonggak penerbitan standar FIPS oleh NIST, PQC kini telah memasuki fase "implementasi dan migrasi" berskala penuh.

Untuk bersiap menghadapi ancaman “curi sekarang, dekripsi nanti”, organisasi yang menangani data yang harus tetap rahasia selama bertahun-tahun sebaiknya mulai dengan menginventarisasi penggunaan kriptografi, memetakan dependensi, dan merencanakan migrasi. Prioritas dan jadwal perlu mempertimbangkan masa kerahasiaan data, risiko sistem, serta kendala migrasi; jadwalnya tidak sama untuk semua sistem. NIST IR 8547 menguraikan transisi hingga 2035, dengan tindakan lebih awal untuk sistem berisiko tinggi.


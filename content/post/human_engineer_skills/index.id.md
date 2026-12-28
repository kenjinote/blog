---
title: 'Keterampilan Insinyur Khas Manusia yang Dibutuhkan di Era AI Menulis Kode'
slug: "human-engineer-skills-ai-era"
date: "2026-09-12T12:00:00+09:00"
image: "img/eyecatch.jpg"
math: true
mermaid: true
categories: ["career", "ai", "software-engineering"]
tags: ["Generative AI", "DDD", "Architecture", "Future of Work"]
---

# Keterampilan Insinyur Khas Manusia yang Dibutuhkan di Era AI Menulis Kode

Dalam beberapa tahun terakhir, dengan evolusi dramatis AI Generatif (Generative AI) dan [Large Language Models](https://kenji.blog/id/p/large-language-models-llm-transformer-prompt-engineering/) ([LLM](https://kenji.blog/id/p/large-language-models-llm-transformer-prompt-engineering/)), lanskap rekayasa perangkat lunak telah berubah secara drastis. GitHub Copilot dan berbagai asisten pengkodean AI kini digunakan setiap hari, dan fenomena "memberikan instruksi dalam bahasa alami, dan AI akan secara instan menghasilkan kode" tidak lagi menjadi fiksi ilmiah masa depan melainkan realitas hari ini.

Di era seperti ini, wajar bagi banyak insinyur untuk merasa cemas bahwa "pekerjaan saya mungkin akan direbut oleh AI." Memang benar bahwa "sekadar pekerjaan pengkodean (Typing Code)" seperti membuat boilerplate untuk aplikasi CRUD standar, mengimplementasikan algoritma sederhana, atau memanggil API dari pustaka terkenal, dengan cepat menjadi komoditas.

Namun, esensi dari rekayasa perangkat lunak bukanlah "mengetik kode." Ini tentang menyelesaikan tantangan bisnis melalui teknologi dan membangun sistem yang skalabel dan dapat dipelihara. Dalam artikel ini, kita akan membahas "keterampilan insinyur khas manusia" yang nilainya semakin meningkat justru di era saat AI menulis kode. Kita akan menelaahnya secara sangat rinci dan teknis dari sudut pandang keterbatasan teknis LLM, Domain-Driven Design (DDD), arsitektur sistem, dan proses debug [sistem terdistribusi](/id/p/cap-theorem-distributed-systems-tradeoff/).

---

## 1. Memahami Keterbatasan Struktural dari Large Language Models (LLM)

Untuk mengevaluasi kemampuan AI dengan benar dan menentukan di area mana manusia harus memberikan nilai, pertama-tama kita perlu memahami keterbatasan struktural AI (terutama LLM) dari perspektif matematis dan arsitektural.

### 1.1 Kompleksitas Komputasi dan Batas Konteks dalam Arsitektur [Transformer](https://kenji.blog/id/p/large-language-models-llm-transformer-prompt-engineering/)

Sebagian besar LLM saat ini didasarkan pada arsitektur "Transformer" yang diumumkan oleh Google pada tahun 2017. Inti dari Transformer terletak pada "Mekanisme Self-Attention" (Self-Attention Mechanism). Mekanisme ini menghitung seberapa besar setiap token dalam urutan input terkait dengan semua token lainnya.

Rumus perhitungan attention ini dinyatakan sebagai berikut:

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

Di sini, $Q$ (Query), $K$ (Key), dan $V$ (Value) adalah transformasi linear dari urutan input, dan $d_k$ adalah jumlah dimensi key.
Pada self-attention padat standar, perkalian $QK^T$ memerlukan operasi aritmetika berorde $O(N^2 \cdot d)$. Jika seluruh matriks skor attention $N \times N$ diwujudkan, memorinya dapat berorde $O(N^2)$. Penggunaan memori bergantung pada implementasi; beberapa algoritma tidak menyimpan seluruh matriks tersebut.

$$ \text{Complexity} = O(N^2 \cdot d) $$

[FlashAttention](https://arxiv.org/abs/2205.14135) menggunakan tiling untuk mengurangi perpindahan data antartingkat memori GPU, sementara komputasi attention padat tetap kuadratik terhadap panjang urutan. Sparse Attention dapat mengurangi komputasi dengan membatasi interaksi. [Mamba](https://arxiv.org/abs/2312.00752) adalah arsitektur ruang-keadaan selektif yang terpisah dan memiliki penskalaan linear terhadap panjang urutan pada implementasi yang dikaji dalam papernya; perbandingan bergantung pada tugas dan sumber daya.

Beberapa pengujian pencarian informasi dan tanya-jawab dengan konteks panjang menunjukkan bahwa performa sebagian model bergantung pada posisi informasi: performa dapat lebih tinggi saat informasi relevan berada di awal atau akhir, dan lebih rendah saat berada di tengah ([studi Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)). Ini tidak berarti setiap model selalu mengabaikan informasi di tengah untuk semua tugas.

### 1.2 Karakteristik Model Generatif Probabilistik dan "Halusinasi"

Model bahasa besar autoregresif memperkirakan distribusi probabilitas token berikutnya berdasarkan konteks sebelumnya. Metode decoding menentukan apakah token dengan probabilitas tertinggi dipilih atau token diambil melalui sampling; jadi token paling mungkin tidak selalu menjadi keluaran.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Model mempelajari pola dan representasi dari data pelatihan, tetapi hal itu tidak menjamin setiap jawaban benar atau berlandaskan informasi tepercaya dan terbaru. Model dapat menghasilkan teks atau kode yang tampak masuk akal tetapi salah; hal ini umum disebut halusinasi. Penyebabnya tidak terbatas pada kemunculan bersama kata, tetapi juga dapat mencakup data, konteks, decoding, dan evaluasi.
Contohnya adalah memanggil fungsi pustaka yang tidak ada atau menggunakan tipe yang tidak kompatibel. Keluaran seperti itu perlu diperiksa dengan dokumentasi dan pengujian; hal tersebut bukan akibat yang pasti dari satu mekanisme generasi saja.

### 1.3 Kurangnya Grounding di Dunia Nyata

AI tidak otomatis memiliki akses ke batasan fisik atau fakta khusus bisnis dan lingkungan. Misalnya, dampak latensi pembayaran terhadap konversi atau dampak proses batch malam pada basis data lama terhadap transaksi tidak dapat dinilai secara andal tanpa pengukuran tepercaya dan konteks operasional.

Berdasarkan batasan teknis dan struktural ini, terbukti bahwa AI sangat unggul sebagai "alat yang dengan cepat menghasilkan kode untuk cakupan yang sempit dan didefinisikan dengan jelas (fungsi, kelas, modul)", tetapi "merancang keseluruhan sistem dari persyaratan yang ambigu dan menyelaraskannya dengan batasan dunia nyata" adalah area yang hanya dapat dilakukan oleh manusia.

---

## 2. Keterampilan Khas Manusia ①: Mengekstraksi "Masalah Sejati" dari Persyaratan yang Ambigu

Tantangan terbesar dalam pengembangan perangkat lunak bukanlah menulis kode itu sendiri.
Frederick Brooks, penulis buku klasik rekayasa perangkat lunak "The Mythical Man-Month", menyatakan hal berikut:

> "The hardest single part of building a software system is deciding precisely what to build."
> (Bagian tersulit dari membangun sebuah sistem perangkat lunak adalah memutuskan dengan tepat apa yang harus dibangun.)

Pemangku kepentingan non-teknis (manajemen, departemen penjualan, pelanggan) seringkali tidak dapat mengartikulasikan apa yang sebenarnya mereka inginkan. Persyaratan yang sangat ambigu dan penuh kontradiksi seperti "Saya ingin Anda membuat sistem yang meningkatkan penjualan menggunakan AI" atau "Saya ingin layar di mana semuanya diotomatisasi hanya dengan menekan satu tombol" adalah hal yang biasa terjadi sehari-hari.

Bahkan jika Anda memasukkan prompt "Tuliskan kode untuk sistem yang akan meningkatkan penjualan" ke AI, sistem yang dapat digunakan tidak akan dihasilkan. Proses berikut inilah yang dituntut dari seorang insinyur:

1. **Eksplorasi Domain**: Menggali "masalah bisnis yang sebenarnya" di balik kata-kata pemangku kepentingan melalui dialog.
2. **Definisi Ruang Lingkup Persyaratan**: Menimbang kelayakan teknis dan biaya (ROI), dan memutuskan "apa yang tidak akan dilakukan."
3. **Formalisasi Spesifikasi**: Mengubah persyaratan yang ambigu menjadi batasan logis yang jelas (prompt atau diagram arsitektur) yang dapat dipahami oleh AI.

Komunikasi dengan pemangku kepentingan dan pemahaman atas konteks mereka tetap penting. Alat AI dapat membantu merangkum informasi dan menyusun pertanyaan, tetapi kebutuhan tetap perlu divalidasi dan keputusan dibuat bersama pihak yang bertanggung jawab.

## 3. Keterampilan Khas Manusia ②: Domain-Driven Design (DDD) dan Pemodelan

Domain-Driven Design (DDD) adalah pendekatan pemodelan perangkat lunak yang dapat membantu saat aturan domain atau batas antartim kompleks. Batas yang jelas dapat mengatur kebutuhan yang dikerjakan alat AI, tetapi tidak menjamin kode yang benar.

### 3.1 Perumusan Bahasa Ubiquitous (Ubiquitous Language)

Perbedaan makna istilah di antara pemangku kepentingan dapat menimbulkan kebutuhan yang bertentangan, baik yang ditangani manusia maupun alat AI. Misalnya, “user” dapat berarti calon pelanggan bagi pemasaran dan akun yang sudah berkontrak bagi dukungan pelanggan.

Dalam DDD, ubiquitous language disusun bersama di dalam setiap bounded context. Satu kosakata untuk seluruh sistem tidak selalu tepat jika istilah domain memiliki arti berbeda menurut konteks. Istilah perlu didokumentasikan dan digunakan secara konsisten dalam model, kode, serta instruksi untuk alat AI.

### 3.2 Desain Bounded Context (Konteks Terbatas)

Memodelkan sistem besar dengan satu model dapat menjadi sulit ketika aturan domain berbeda. DDD memisahkan model ke dalam bounded context dengan batas eksplisit. Contohnya, “Product” dapat memiliki atribut dan perilaku yang berbeda dalam konteks katalog dan pengelolaan inventaris.

Batas dan kebutuhan yang jelas dapat memberi alat AI konteks yang lebih sempit dan relevan, tetapi tidak otomatis membuat kode yang dihasilkan benar. Pengujian, tinjauan desain, dan validasi terhadap kebutuhan bisnis tetap diperlukan.

```mermaid
flowchart TD
    A["Persyaratan Bisnis / Permintaan Pemangku Kepentingan"] --> B["Domain-Driven Design (Peran Manusia)"]
    B --> C["Definisi Bounded Context"]
    B --> D["Perumusan Bahasa Ubiquitous"]
    C --> E["Input Prompt ke AI / Pembuatan Kode"]
    D --> E
    E --> F["Tinjauan Kode / Validasi Arsitektur"]
    F --> G["Penerapan Sistem dan Pemantauan Operasional"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

Membatasi tugas AI pada bounded context dengan kebutuhan yang jelas dapat berguna untuk pekerjaan tertentu. Pendekatan harus sesuai dengan sistem dan tim, serta hasilnya tetap perlu ditinjau; ini bukan aturan universal untuk semua pengembangan perangkat lunak.

---

Perancangan sistem terdistribusi perlu mempertimbangkan interaksi antara kegagalan parsial, partisi, percobaan ulang, dan konsistensi data. Alat AI dapat membantu analisis dan implementasi, tetapi hasilnya tetap harus diperiksa terhadap kebutuhan sistem.

### 4.1 Teorema CAP dan Penilaian Trade-off

Teorema CAP tidak berarti bahwa sistem selalu dapat memilih sembarang dua dari tiga sifat. Dalam formalisasi Gilbert dan Lynch, saat terjadi partisi jaringan, layanan tidak dapat menjamin konsistensi linearizable dan ketersediaan secara bersamaan. Di sini, ketersediaan berarti setiap permintaan ke node yang tidak gagal memperoleh respons. Toleransi partisi menjelaskan perilaku sistem ketika komunikasi antarkelompok node tertunda atau hilang.

- **Consistency (konsistensi)**: hasil baca dan tulis setara dengan satu eksekusi berurutan yang valid (linearizability)
- **Availability (ketersediaan)**: permintaan ke node yang tidak gagal tetap memperoleh respons saat terjadi partisi
- **Partition Tolerance (toleransi partisi)**: sistem memiliki perilaku yang terdefinisi meskipun komunikasi antar-node terpartisi, tertunda, atau hilang

AI dapat membantu membandingkan pilihan dan menampilkan risiko, tetapi penentuan risiko yang dapat diterima membutuhkan kriteria bisnis yang jelas dan pemilik keputusan yang bertanggung jawab. Alat seharusnya mendukung keputusan itu, bukan menggantikan peninjauan dan akuntabilitas.

### 4.2 Komunikasi Asinkron dan Konsistensi Akhir ([Eventual Consistency](https://kenji.blog/id/p/cap-theorem-distributed-systems-tradeoff/))

Sistem terdistribusi dapat menggunakan komunikasi permintaan-respons sinkron seperti REST atau peristiwa asinkron melalui antrean pesan. Sistem tidak harus beralih ke komunikasi asinkron hanya karena ukurannya bertambah; pilihan bergantung pada latensi, perilaku saat gagal, percobaan ulang, urutan, dan biaya operasional.
Sistem asinkron mungkin perlu menangani konsistensi eventual antar-layanan. Pola seperti Saga dan CQRS dapat membantu masalah tertentu, tetapi menambah kompleksitas dan sebaiknya diterapkan bila ada kebutuhan yang jelas.

```mermaid
flowchart LR
    Client["Klien"] --> API["API Gateway"]
    API --> Order["Layanan Pesanan (Konteks)"]
    Order -. Peristiwa Asinkron (Kafka) .-> Inventory["Layanan Inventaris"]
    Order -. Peristiwa Asinkron (Kafka) .-> Payment["Layanan Pembayaran"]
    
    Inventory --> DB1["DB Inventaris"]
    Payment --> DB2["DB Pembayaran"]
    Order --> DB3["DB Pesanan"]
```

Ini adalah contoh sederhana dari pemisahan berbasis peristiwa. Jaminan pengiriman, penanganan duplikasi, urutan, konsistensi antara pembaruan basis data dan penerbitan peristiwa, serta tindakan kompensasi perlu dirancang secara terpisah.

---

## 5. Keterampilan Khas Manusia ④: Debugging dan Troubleshooting Sistem Kompleks

Ketika volume kode yang dihasilkan AI bertambah, memahami dan meninjau setiap perubahan bisa menjadi lebih sulit, bergantung pada proses pengembangan dan kompleksitas sistem. Investigasi serta pemulihan insiden merupakan bagian dari pekerjaan rekayasa: insinyur membantu mempersempit penyebab, menilai dampak, dan menentukan respons.

### 5.1 Desain Observabilitas (Kejelasan Sistem)

Dalam lingkungan microservices, satu permintaan dapat melewati beberapa layanan; log yang berdiri sendiri mungkin tidak cukup untuk menjelaskan keterlambatan atau kegagalan. ID korelasi dan distributed trace membantu menghubungkan peristiwa antar-layanan.
Log, metrik, dan trace sering disebut sebagai tiga sinyal observabilitas yang umum, bukan daftar lengkap. OpenTelemetry membantu menghasilkan, mengumpulkan, dan mengekspor telemetri; alat lain menangani penyimpanan dan visualisasi. Instrumentasi perlu disesuaikan dengan kebutuhan operasi, privasi, dan biaya.

### 5.2 Bug Terkait Lingkungan dan Chaos Engineering

Analisis statis saja mungkin tidak menemukan masalah runtime ini; telemetri operasional serta pengujian yang dapat direproduksi atau pengujian beban juga penting.

Chaos engineering menetapkan indikator terukur untuk perilaku normal, memasukkan gangguan terkendali seperti kegagalan atau latensi, lalu membandingkan perilaku yang diamati dengan hipotesis untuk menemukan kelemahan. Eksperimen perlu dipantau dan dibatasi dampaknya ([prinsip](https://principlesofchaos.org/)).

Dengan alat yang sesuai dan izin yang dibatasi, agen AI dapat membantu menganalisis telemetri atau menjalankan diagnostik terbatas. Akses produksi harus mengikuti prinsip hak akses minimum, memerlukan persetujuan manusia, dan dapat diaudit.
Pengetahuan tingkat rendah dan investigasi berbasis hipotesis dapat membantu dalam beberapa insiden, tetapi keahlian yang diperlukan bergantung pada sistem dan jenis kegagalannya.

---

## 6. Fungsi Nilai Insinyur dan Alokasi Waktu di Era AI

Nilai seorang engineer dan alokasi waktunya di era AI tidak dapat diwakili oleh satu rumus universal atau persentase tetap. Hal itu bergantung pada peran, pekerjaan, alat, dan praktik organisasi. Yang penting adalah memadukan pengetahuan domain, klarifikasi kebutuhan, desain, implementasi, dan verifikasi, sambil tetap bertanggung jawab atas hasil yang dibantu oleh alat AI.

Jika pekerjaan coding yang berulang membutuhkan lebih sedikit waktu, waktu tambahan mungkin dapat digunakan untuk kebutuhan, desain, peninjauan kode, pemeriksaan keamanan, dan operasi. Tidak ada persentase standar untuk perubahan ini; setiap organisasi dan proyek perlu mengukur pekerjaannya sendiri.

## 7. Kesimpulan: Jangan Menolak Evolusi, Kendarailah Gelombangnya

Dampak kode yang dihasilkan AI berbeda-beda menurut peran, alat, dan cara kerja. Alat tersebut dapat mempercepat sebagian tugas implementasi, tetapi tidak menghilangkan kebutuhan untuk memahami masalah, memperjelas kebutuhan, merancang sistem, memverifikasi kode, dan mengoperasikan sistem dengan aman. Gunakan AI sebagai alat bantu dan ukur dampaknya di setiap tim dan proyek, bukan mengasumsikan peningkatan produktivitas yang tetap.

Pengetahuan domain, desain, pengujian, peninjauan, dan operasi tetap menjadi keterampilan praktis. Pengembangan profesional berarti memadukan keterampilan tersebut dengan alat baru, memeriksa hasilnya, dan bertanggung jawab atas dampaknya.


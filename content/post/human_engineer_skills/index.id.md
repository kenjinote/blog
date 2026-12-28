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

Inti dari LLM adalah "model generatif probabilistik" yang memprediksi token dengan probabilitas kemunculan tertinggi berikutnya berdasarkan konteks (prompt) yang dimasukkan dan hasil yang dihasilkan sejauh ini.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Model hanya mempelajari "hubungan kemunculan bersama statistik dari kata-kata" dari data pelatihan yang sangat besar, dan tidak memahami "makna (Semantics)" dari kode yang dihasilkan atau "dampak dari hasil eksekusi di dunia nyata." Hal ini memicu terjadinya "Halusinasi" (Hallucination).
Bug seperti memanggil fungsi pustaka fiktif yang tidak ada atau meneruskan variabel dengan tipe yang sedikit tidak cocok tidak lain adalah hasil dari LLM yang menghasilkan "urutan token yang secara tata bahasa tampak masuk akal (probabilitas tinggi)."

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

"Komunikasi dan negosiasi tingkat tinggi antara manusia dan manusia" ini adalah keterampilan yang bergantung pada individu dan bernilai tinggi yang tidak akan pernah bisa digantikan oleh AI.

---

## 3. Keterampilan Khas Manusia ②: Domain-Driven Design (DDD) dan Pemodelan

Setelah mengekstraksi persyaratan, senjata terkuat untuk menerjemahkannya ke dalam struktur perangkat lunak adalah "Domain-Driven Design (DDD)". Semakin banyak AI secara otomatis menghasilkan kode lokal, semakin penting konsep DDD tentang di mana harus menarik "batas" keseluruhan sistem.

### 3.1 Perumusan Bahasa Ubiquitous (Ubiquitous Language)

Dalam pengembangan sistem, jika ada perbedaan "makna kata" antara sisi bisnis dan sisi pengembangan, AI akan menghasilkan kode dalam konteks yang salah. Misalnya, kata "pengguna" mungkin merujuk pada "prospek" bagi departemen pemasaran, dan merujuk pada "akun yang sudah dikontrak" bagi dukungan pelanggan.
Insinyur manusia harus merumuskan "Bahasa Ubiquitous" yang disatukan di seluruh proyek, dan menegakkannya di mana-mana, mulai dari nama kelas dan nama metode dalam kode, hingga prompt untuk AI.

### 3.2 Desain Bounded Context (Konteks Terbatas)

Mencoba merepresentasikan sistem besar dengan satu model pasti akan gagal. Dalam DDD, sistem dibagi menjadi batas-batas yang bermakna (Bounded Context).
Misalnya, di situs e-commerce, konsep "Produk" (Product) memiliki atribut dan perilaku yang sama sekali berbeda antara konteks katalog (tampilan) dan konteks inventaris (manajemen).

Hanya ketika arsitek manusia menarik batas konteks yang benar dan memberikan AI spesifikasi serta prompt independen untuk setiap konteks, barulah AI dapat menghasilkan "kode berdasarkan pengetahuan domain yang benar."

Diagram berikut menunjukkan pendekatan DDD dan pembagian peran di era AI.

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

Paradigma dasar pengembangan perangkat lunak di masa depan bukanlah menginstruksikan AI untuk "membuat keseluruhan sistem", melainkan mendelegasikan implementasi ke AI terbatas pada batasan internal "Bounded Context" yang ditentukan oleh manusia.

---

## 4. Keterampilan Khas Manusia ③: Desain Arsitektur dan Penskalaan Sistem Terdistribusi

Perancangan sistem terdistribusi perlu mempertimbangkan interaksi antara kegagalan parsial, partisi, percobaan ulang, dan konsistensi data. Alat AI dapat membantu analisis dan implementasi, tetapi hasilnya tetap harus diperiksa terhadap kebutuhan sistem.

### 4.1 Teorema CAP dan Penilaian Trade-off

Teorema CAP tidak berarti bahwa sistem selalu dapat memilih sembarang dua dari tiga sifat. Dalam formalisasi Gilbert dan Lynch, saat terjadi partisi jaringan, layanan tidak dapat menjamin konsistensi linearizable dan ketersediaan secara bersamaan. Di sini, ketersediaan berarti setiap permintaan ke node yang tidak gagal memperoleh respons. Toleransi partisi menjelaskan perilaku sistem ketika komunikasi antarkelompok node tertunda atau hilang.

- **Consistency (konsistensi)**: hasil baca dan tulis setara dengan satu eksekusi berurutan yang valid (linearizability)
- **Availability (ketersediaan)**: permintaan ke node yang tidak gagal tetap memperoleh respons saat terjadi partisi
- **Partition Tolerance (toleransi partisi)**: sistem memiliki perilaku yang terdefinisi meskipun komunikasi antar-node terpartisi, tertunda, atau hilang

AI dapat membantu membandingkan pilihan dan menampilkan risiko, tetapi penentuan risiko yang dapat diterima membutuhkan kriteria bisnis yang jelas dan pemilik keputusan yang bertanggung jawab. Alat seharusnya mendukung keputusan itu, bukan menggantikan peninjauan dan akuntabilitas.

### 4.2 Komunikasi Asinkron dan Konsistensi Akhir ([Eventual Consistency](https://kenji.blog/id/p/cap-theorem-distributed-systems-tradeoff/))

Ketika sistem menjadi berskala besar, koordinasi antar layanan beralih dari komunikasi sinkron melalui [REST API](https://kenji.blog/id/p/graphql-vs-rest-api-overfetching-type-safety/) ke komunikasi asinkron menggunakan message queue (seperti [Kafka, RabbitMQ](/id/p/event-driven-architecture-message-queue-kafka-rabbitmq/)). Konsistensi data di sini berubah dari konsistensi instan menjadi "konsistensi akhir" (Eventual [Consistency](https://kenji.blog/id/p/cap-theorem-distributed-systems-tradeoff/)).
Kapan pola arsitektur tingkat lanjut seperti Saga Pattern atau [CQRS](https://kenji.blog/id/p/event-driven-architecture-async/) (Command Query Responsibility Segregation) harus diperkenalkan? Membuat keputusan kompleks ini dan menggambar cetak biru keseluruhan sistem adalah kompetensi utama dari insinyur senior (senior engineer).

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

---

## 5. Keterampilan Khas Manusia ④: Debugging dan Troubleshooting Sistem Kompleks

Semakin banyak kode yang dihasilkan oleh AI, semakin tinggi risiko bahwa "kode yang tidak sepenuhnya dipahami oleh siapa pun" akan berjalan di lingkungan produksi. Bahkan jika sistem berjalan tanpa masalah pada waktu normal, nilai sebenarnya dari seorang insinyur manusia akan diuji dalam pemecahan masalah ketika terjadi kegagalan (troubleshooting).

### 5.1 Desain Observabilitas (Kejelasan Sistem)

Untuk mengatasi kegagalan sistem dengan cepat, sekadar menempelkan log kesalahan (error log) ke AI tidaklah cukup. Dalam lingkungan layanan mikro, satu permintaan melintasi puluhan layanan.
Insinyur harus memasukkan "tiga pilar observabilitas" dengan tepat ke dalam sistem: Log (Logs), Metrik (Metrics), dan Jejak (Traces). Memanfaatkan alat seperti OpenTelemetry untuk membangun fondasi yang dapat mengidentifikasi "kueri database mana di layanan mana yang mengalami keterlambatan" melalui pelacakan terdistribusi (distributed tracing) adalah peran manusia.

### 5.2 Bug Terkait Lingkungan dan Chaos Engineering

Analisis statis saja mungkin tidak menemukan masalah runtime ini; telemetri operasional serta pengujian yang dapat direproduksi atau pengujian beban juga penting.

Dengan alat yang sesuai dan izin yang dibatasi, agen AI dapat membantu menganalisis telemetri atau menjalankan diagnostik terbatas. Akses produksi harus mengikuti prinsip hak akses minimum, memerlukan persetujuan manusia, dan dapat diaudit.
Semakin kompleks sebuah sistem, semakin tinggi nilai dari seorang insinyur yang memiliki "pengetahuan tingkat rendah (low-layer)" seperti infrastruktur fisik, protokol jaringan, dan OS kernel tuning, serta "kemampuan penalaran hipotesis intuitif."

---

## 6. Fungsi Nilai Insinyur dan Alokasi Waktu di Era AI

Seperti yang telah dibahas sejauh ini, set keterampilan yang dibutuhkan oleh insinyur di era AI mengalami pergeseran paradigma (paradigm shift) yang besar. Jika kita memodelkannya dalam rumus matematika, nilai yang diciptakan oleh seorang insinyur ($V$) dapat dinyatakan sebagai berikut:

$$ V = \left( \sum_{i=1}^{n} \text{DomainKnowledge}_i + \text{ArchitectureSkill} + \text{ProblemSolving} \right) \times \text{AI\_Leverage}^{\alpha} $$

"Kecepatan coding" dan "Daya ingat sintaksis" tradisional telah dikecualikan dari rumus ini. Sebagai gantinya, "jumlah" dari pengetahuan domain yang mendalam, kemampuan desain arsitektur, dan kemampuan pemecahan masalah yang kompleks dikalikan dengan leverage dari penggunaan AI ($\text{AI\_Leverage}^{\alpha}$), menciptakan struktur yang menghasilkan nilai secara eksponensial.

Pergeseran paradigma ini juga dengan jelas tercermin dalam bagaimana insinyur menggunakan waktu sehari-hari mereka (alokasi waktu).

```mermaid
pie title Alokasi Waktu Insinyur (Sebelum Adopsi AI)
  "Pemecahan Error Sintaksis dan Pengkodean": 50
  "Definisi Persyaratan dan Desain Sistem": 20
  "Implementasi dan Eksekusi Pengujian": 20
  "Operasi Lingkungan Produksi dan Debugging": 10
```

```mermaid
pie title Alokasi Waktu Insinyur (Di Era AI)
  "Pemodelan Domain dan Desain Arsitektur": 40
  "Prompting ke AI dan Verifikasi Kode": 20
  "Debugging Tingkat Lanjut dan Operasi di Produksi": 30
  "Pengkodean Sendiri (Area Inti)": 10
```

Di era AI, insinyur ditingkatkan dari "pengetik kode" menjadi "konduktor yang mengorkestrasi keseluruhan sistem." Justru karena AI menulis kode dalam jumlah besar, peran sebagai "reviewer" dan "arsitek" yang memantau dan mengontrol apakah kode tersebut mengarah ke arah yang benar, apakah memenuhi persyaratan keamanan, dan apakah konsisten dengan arsitektur sistem secara keseluruhan, menjadi persyaratan bagi semua insinyur mulai dari tingkat junior hingga senior.

---

## 7. Kesimpulan: Jangan Menolak Evolusi, Kendarailah Gelombangnya

"Era di mana AI menulis kode" bukanlah ancaman bagi insinyur, melainkan peluang terbesar dalam sejarah. Sama seperti transisi dari bahasa assembly ke bahasa C di masa lalu, atau evolusi dari manajemen [pointer](/id/p/c-language-pointers-memory-management-stack-heap/) memori ke garbage collection di [Java](https://kenji.blog/id/p/programming-languages-history-paradigm-evolution/), pembuatan kode oleh AI hanyalah "satu tingkat abstraksi yang naik."

Insinyur masa depan tidak perlu khawatir tentang detail spesifikasi bahasa pemrograman tertentu atau pembaruan versi dari kerangka kerja (framework), tetapi dapat memusatkan sumber daya mereka pada penyelesaian masalah yang lebih esensial dan tingkat tinggi yang khas manusia, seperti **"Apa masalah bisnisnya?", "Bagaimana data harus dibagi dan dihubungkan?", dan "Bagaimana cara memulihkan dengan cepat saat sistem mati?"**

Insinyur sejati bukanlah seseorang yang menulis kode, melainkan seseorang yang memecahkan masalah.
Pemodelan domain, desain arsitektur yang dapat diskalakan, komunikasi dengan pemangku kepentingan, dan debugging sistem yang kompleks. Bagi mereka yang terus mengasah "keterampilan insinyur khas manusia" ini, AI bukan musuh yang mencuri pekerjaan, melainkan mitra terkuat yang akan melipatgandakan kreativitas dan produktivitas mereka puluhan kali lipat.





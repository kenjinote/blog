---
title: "Mendalami Desain Arsitektur Agen AI: Dari Prompt hingga Agen Multi-Otonom"
description: "Panduan komprehensif untuk membangun sistem AI generasi berikutnya, mencakup evolusi agen AI, pola ReAct, Plan-and-Solve, mekanisme memori, refleksi, dan sistem multi-agen"
date: 2026-09-25T23:13:32+09:00
slug: ai-agent-architecture-design
categories: ["technology", "software-development"]
tags: ["tech", "ai", "agent", "architecture", "design"]
image: eyecatch.jpg
---

# Mendalami Desain Arsitektur Agen AI: Dari Prompt hingga Agen Multi-Otonom

Agen berbasis LLM merupakan bidang riset dan pengembangan perangkat lunak yang aktif. Sebagian sistem menggabungkan penggunaan alat, state, perencanaan, dan evaluasi hasil, tetapi tingkat otonomi bergantung pada tugas dan izin; desainnya dapat menyertakan persetujuan manusia.

Artikel ini memperkenalkan pola desain agen yang representatif. Pola tersebut adalah pilihan, bukan satu arsitektur yang cocok untuk semua tugas.

## 1. Dari Prompting ke Sistem Agen

Penggunaan LLM awal sering memakai prompt zero-shot atau few-shot untuk menghasilkan teks dari satu masukan. Konfigurasi dasar tanpa eksekusi alat atau state tidak melanjutkan pekerjaan bertahap dengan sendirinya.

*   **Melupakan Konteks dan Kurangnya Penalaran Jangka Panjang**: Karena prosesnya selesai dalam satu siklus input/output, sulit untuk mempertahankan penalaran yang konsisten berdasarkan langkah-langkah sebelumnya dalam tugas multi-tahap yang kompleks.
* **Pemeriksaan fakta terbatas**: Tanpa pencocokan dengan informasi eksternal, model dapat menyampaikan isi yang salah dengan yakin. Pencarian, alat, validator, dan tinjauan manusia dapat mengurangi risiko, tetapi tidak menghapus semua kesalahan.
*   **Kurangnya Kemampuan Bertindak**: Model tidak memiliki sarana untuk secara aktif berinteraksi dengan dunia digital (API, sistem file, basis data).

Untuk mengatasi masalah ini, konsep "agen" muncul. Agen memperlakukan LLM bukan sekadar "generator teks", melainkan sebagai "otak sistem" (mesin penalaran).

### Komponen Dasar Arsitektur Agen

Agen AI otonom umumnya terdiri dari komponen inti berikut:

1.  **Profil / Persona**: Mendefinisikan peran, tujuan, dan batasan agen.
2.  **Modul Perencanaan (Planning)**: Memecah tugas menjadi sub-tugas dan merumuskan langkah-langkah eksekusi.
3.  **Sistem Memori (Memory)**: Mengelola memori jangka pendek (dalam context window) dan memori jangka panjang (basis data eksternal), serta mengakumulasi pengalaman.
4.  **Alat / Aksi (Tools / Actions)**: Antarmuka untuk berinteraksi dengan lingkungan, seperti pemanggilan API, eksekusi kode, dan pencarian web.
5.  **Modul Refleksi (Reflection)**: Mekanisme refleksi diri yang mengevaluasi hasil eksekusi dan memodifikasi rencana jika diperlukan.

Bagaimana menghubungkan komponen-komponen ini adalah kunci utama dalam desain arsitektur.

## 2. Integrasi Penalaran dan Tindakan: Dasar dan Praktik Pola ReAct

Salah satu paradigma paling penting yang menjadi fondasi agen AI adalah pola "ReAct (Reasoning and Acting)". Diusulkan oleh para peneliti dari Universitas Princeton dan Google Research, metode ini memungkinkan agen untuk memecahkan tugas kompleks dengan secara bergantian mengulangi proses "Berpikir" (Thought) dan "Bertindak" (Action).

### Mekanisme Kerja ReAct

Siklus ReAct umumnya berjalan dalam urutan berikut:

1.  **Thought (Pemikiran)**: LLM menganalisis situasi saat ini dalam bahasa alami untuk menyimpulkan apa yang harus dilakukan selanjutnya.
2.  **Action (Tindakan)**: Berdasarkan penalaran tersebut, agen memilih alat yang tersedia (misalnya, pencarian web, kalkulator, API) dan menjalankannya dengan argumen tertentu.
3.  **Observation (Observasi)**: Menerima hasil eksekusi alat dari sistem.

```mermaid
graph TD
    A["Task Input"] --> B["Thought: Analyze situation"]
    B --> C["Action: Select Tool & Execute"]
    C --> D["Observation: Get Tool Result"]
    D --> E{"Is Task Complete?"}
    E -- "No" --> B
    E -- "Yes" --> F["Final Answer"]
```

### Keuntungan dan Keterbatasan ReAct

**Keuntungan:**
*   **Memeriksa jejak eksekusi**: Mencatat Thought, Action, dan Observation dapat membantu meninjau jalannya eksekusi. Namun, hal itu tidak menjamin Thought menjelaskan penalaran internal secara setia atau membuat perilaku sepenuhnya transparan.
*   **Kemampuan Adaptasi terhadap Lingkungan**: Karena langkah pemikiran berikutnya didasarkan pada hasil tindakan (Observation), agen dapat beradaptasi secara fleksibel terhadap kesalahan tak terduga atau perubahan lingkungan yang dinamis.

**Keterbatasan:**
*   **Peningkatan Konsumsi Token**: Setiap kali siklus berulang, riwayat masa lalu (Thought, Action, Observation) harus disertakan dalam konteks, yang dengan cepat menghabiskan context window.
*   **Siklus Jangka Pendek (Miopik)**: Terlalu fokus pada Action yang ada di depan mata berisiko membuat agen kehilangan pandangan terhadap tujuan keseluruhan, terjebak dalam "loop tak terbatas" di mana ia terus mengulangi Action yang sama.

Untuk mengatasi "siklus miopik" ini, pendekatan "Plan-and-Solve" diperkenalkan, yang akan dibahas pada bagian berikutnya.

## 3. Memiliki Perspektif Makro: Pendekatan Plan-and-Solve

ReAct memilih langkah berikutnya dari hasil tindakan, sedangkan Plan-and-Solve merencanakan subtugas terlebih dahulu. Perencanaan dapat membantu tugas bertahap yang saling bergantung, tetapi menambah biaya dan mungkin perlu diperbarui saat keadaan berubah.

### Proses Plan-and-Solve

Arsitektur ini secara garis besar membagi sistem menjadi "Perencana" (Planner) dan "Pelaksana" (Executor).

1.  **Planning (Tahap Perencanaan)**:
    *   Planner menerima permintaan pengguna dan memecahnya menjadi beberapa sub-tugas yang independen atau saling bergantung.
    *   Terkadang urutan eksekusi tugas ditentukan dalam bentuk DAG (Directed Acyclic Graph).
2.  **Solving/Executing (Tahap Eksekusi)**:
    *   Executor memproses setiap sub-tugas secara berurutan (atau paralel).
    *   Umumnya, Executor itu sendiri berfungsi sebagai agen ReAct kecil.

```mermaid
graph TD
    A["User Request"] --> B["Planner Agent"]
    B --> C["Subtask 1"]
    B --> D["Subtask 2"]
    B --> E["Subtask 3"]
    C --> F["Executor Agent"]
    D --> F
    E --> F
    F --> G["Synthesizer Agent"]
    G --> H["Final Output"]
```

### Pentingnya Modifikasi Rencana Dinamis (Replanning)

Dalam tugas di dunia nyata, sering kali hal-hal tidak berjalan sesuai rencana awal. Misalnya, hasil pencarian web di Sub-tugas 1 mungkin membuat pemrosesan yang direncanakan di Sub-tugas 2 menjadi tidak perlu, atau mungkin memerlukan pendekatan yang sama sekali baru.

Oleh karena itu, dalam arsitektur Plan-and-Solve tingkat lanjut, **mekanisme untuk memodifikasi rencana yang tersisa secara dinamis (Replanning)** diintegrasikan dengan mengevaluasi hasil pada akhir setiap sub-tugas. Ini memungkinkan agen bertindak secara fleksibel tanpa kehilangan fokus pada tujuan akhir.

## 4. Mengubah Masa Lalu Menjadi Kekuatan: Integrasi Memori Jangka Pendek dan Jangka Panjang

Memori agen dirancang untuk menyimpan informasi percakapan atau tugas agar dapat digunakan kembali. Informasi yang relevan dapat membantu, tetapi data usang atau hasil retrieval yang keliru dapat merusak keputusan; tentukan apa yang disimpan, diperbarui, dihapus, dan dikaitkan dengan sumber.

Memisahkan state dalam percakapan dari informasi yang disimpan lintas percakapan adalah salah satu model. Jenis dan cara penyimpanannya bergantung pada aplikasi.

### Memori Jangka Pendek (Short-term Memory)

Memori jangka pendek adalah informasi yang disimpan **di dalam context window LLM**. Ini mencakup riwayat percakapan saat ini, riwayat siklus ReAct terbaru, dan konteks tugas yang sedang berjalan.

*   **Tantangan**: Batas context window berbeda menurut model. Riwayat panjang dan banyak hasil alat dapat memengaruhi batas input dan biaya.
*   **Solusi**: Strategi manajemen konteks diperlukan, seperti menyimpan ringkasan informasi lama (Summary Buffer Memory) atau menghapus riwayat yang kurang penting.

### Memori Jangka Panjang (Long-term Memory) dan Basis Data Vektor

Memori jangka panjang menyimpan informasi lintas percakapan. Pencarian vektor adalah salah satu cara mengambil informasi yang mirip secara semantik; penyimpanan terstruktur, pencarian teks lengkap, dan key-value juga merupakan pilihan dan dapat digabungkan.

1.  **Menyimpan Memori**: Ketika agen menyelesaikan tugas, wawasan yang diperoleh, cuplikan kode yang berhasil, atau preferensi pengguna diekstraksi sebagai teks, diubah menjadi vektor berdimensi tinggi menggunakan Model Embedding, dan disimpan dalam Vector DB.
2.  **Mencari Memori (RAG: Retrieval-Augmented Generation)**: Saat menangani tugas baru, agen melakukan vektorisasi pada situasi atau kueri saat ini dan melakukan pencarian kemiripan terhadap Vector DB.
3.  **Memanfaatkan Memori**: Kenangan relevan dari masa lalu yang ditemukan disajikan kepada LLM sebagai konteks untuk mendorong penalaran yang lebih akurat.

### Desain Router Memori

Dalam sistem tingkat lanjut, "modul router memori" diimplementasikan untuk menentukan informasi apa yang harus disimpan sebagai memori dan kapan harus dicari. Agen tidak hanya memanggil "alat pencarian pengetahuan" secara eksplisit, tetapi ada juga arsitektur di mana sistem secara implisit menyuntikkan informasi terkait ke dalam prompt.

## 5. Jalan Menuju Evolusi Mandiri: Mekanisme Refleksi (Reflection)

Sangat sulit untuk menyempurnakan prompt dalam satu percobaan, dan agen juga sering gagal dalam tindakan awalnya. Agen yang benar-benar otonom memiliki kemampuan untuk belajar dari kegagalan dan memodifikasi pendekatannya sendiri, yang dikenal sebagai mekanisme "Refleksi" (Reflection).

### Pola Dasar Reflection

Reflection diwujudkan dengan membangun siklus "Tindakan" (Action) -> "Evaluasi" (Evaluation) -> "Perbaikan" (Refinement).

1.  **Actor (Pelaksana)**: Menghasilkan solusi atau kode awal.
2.  **Evaluator (Pengevaluasi)**: Mengevaluasi output dari Actor. Ini dapat mencakup pemeriksaan logis oleh prompt LLM lain, pemeriksaan sintaks oleh kompiler, atau eksekusi pengujian unit.
3.  **Critique (Kritik)**: Memberikan umpan balik mengenai masalah atau area yang perlu ditingkatkan yang ditemukan oleh Evaluator, yang diungkapkan sebagai "kritik" dalam bahasa alami.
4.  **Refinement (Perbaikan)**: Actor menerima instruksi asli dan Kritik, lalu menghasilkan solusi baru yang telah disempurnakan.

```mermaid
graph TD
    A["Task"] --> B["Actor Agent"]
    B --> C["Output"]
    C --> D["Evaluator"]
    D --> E{"Passes Criteria?"}
    E -- "Yes" --> F["Final Result"]
    E -- "No" --> G["Critique / Error Log"]
    G --> B
```

### Self-Refine dan Reflexion

Dua pendekatan umum meliputi:

*   **Self-Refine**: LLM tunggal bertindak sebagai Actor dan Evaluator, melakukan "kritik diri" pada outputnya sendiri, dan mengulangi proses perbaikan.
*   **Reflexion**: Sebuah arsitektur canggih di mana agen menerima umpan balik dari lingkungan (misalnya, skor permainan, pesan kesalahan API), menggunakan itu untuk merumuskan pelajaran tentang "mengapa sistem ini gagal" dalam bahasa alami (Memori Episodik), dan menerapkannya pada percobaan berikutnya.

Reflection menunjukkan peningkatan pada tugas dan benchmark tertentu, tetapi tidak menjamin pengurangan halusinasi atau keberhasilan yang lebih tinggi secara umum. Kritik juga bisa keliru; validasi hasil serta batasi percobaan ulang dan waktu proses.

## 6. Frontier Berikutnya: Komposisi dan Praktik Sistem Multi-Agen

Pada tugas kompleks, menempatkan semua tanggung jawab pada satu agen dapat menyulitkan. Pembagian peran ke beberapa agen adalah pilihan, tetapi menambah biaya koordinasi, komunikasi, dan verifikasi; hasilnya tidak selalu lebih baik daripada satu agen atau workflow biasa.

### Kolaborasi melalui Pembagian Peran

Dalam sistem multi-agen, peran dibagi-bagi seperti halnya dalam tim pengembangan perangkat lunak.

*   **Product Manager Agent**: Bertanggung jawab atas definisi persyaratan dan pembagian tugas.
*   **Researcher Agent**: Bertanggung jawab untuk mencari dan meringkas informasi yang diperlukan.
*   **Coder Agent**: Bertanggung jawab atas implementasi kode aktual.
*   **QA/Reviewer Agent**: Bertanggung jawab atas pemeriksaan kualitas kode dan pengujian.

Hal ini memungkinkan setiap agen untuk fokus pada bidang keahliannya sendiri (system prompt dan alatnya), yang pada akhirnya meningkatkan kualitas keseluruhan.

### Framework Terkemuka: LangGraph dan Microsoft Agent Framework

Framework untuk membangun sistem multi-agen juga berkembang pesat.

**1. LangGraph (Ekosistem LangChain)**
LangGraph adalah runtime orkestrasi yang mendefinisikan workflow melalui state bersama, node, dan edge, serta memadukan langkah deterministik dengan langkah berbasis model. Ini dapat dipilih saat kontrol eksplisit atas state dan alur eksekusi diperlukan; framework saja tidak menjamin kualitas produksi.

**2. Microsoft Agent Framework (penerus AutoGen)**
Microsoft Agent Framework adalah SDK untuk agen dan workflow yang meneruskan pengalaman AutoGen dan Semantic Kernel. Proyek AutoGen telah diarsipkan dan tidak lagi dipelihara. Pengguna lama sebaiknya membaca panduan migrasi; proyek baru perlu memeriksa dokumentasi dan dukungan terkini.

### Topologi Arsitektur Multi-Agen

Pilih topologi berdasarkan dependensi tugas, dampak kegagalan, komunikasi, biaya, dan titik tinjauan manusia, lalu bandingkan dengan agen tunggal atau workflow biasa memakai set evaluasi kecil.

1.  **Sekuensial (Sequential)**: Tipe pipeline di mana tugas dialihkan secara berurutan, seperti A -> B -> C.
2.  **Hierarkis (Hierarchical)**: Agen manajer mengawasi beberapa agen pekerja, mendistribusikan instruksi, dan mengumpulkan hasil.
3.  **Debat (Debate/Group Chat)**: Beberapa agen ahli dengan bebas bertukar pendapat untuk mencapai konsensus.

Kunci desain arsitektur ini adalah memilih topologi yang optimal berdasarkan sifat tugas yang dihadapi.

## 7. Penutup: Prospek Masa Depan Agen AI Otonom

Desain agen mencakup pola untuk alat, perencanaan, state, evaluasi, dan kolaborasi. Ini bukan tahap perkembangan yang pasti atau solusi universal; pilih dan evaluasi sesuai tugas.

Ke depannya, area-area berikut ini diharapkan akan berkembang lebih jauh.

*   **Agen Multi-Modal**: Penyebaran agen yang tidak hanya memahami teks tetapi juga penglihatan dan suara, serta dapat mengoperasikan GUI secara langsung (misalnya, agen operasi komputer).
*   **Agen AI Edge**: Pengembangan agen ringan yang menyelesaikan proses penalaran dan tindakan secara lokal di perangkat tanpa bergantung pada cloud.
*   **Kolaborasi dengan Manusia (Human-in-the-Loop)**: Penyempurnaan sistem hybrid di mana agen tidak sepenuhnya otonom, melainkan meminta bantuan manusia secara mulus dalam pengambilan keputusan penting atau situasi yang tidak pasti.

Merancang arsitektur agen AI lebih dari sekadar pemrograman belaka; ini adalah tantangan yang sangat intelektual dan menarik tentang "bagaimana mengimplementasikan model kognitif sebagai sebuah sistem". Kami berharap pola dan prinsip yang dibahas dalam artikel ini dapat membantu Anda dalam membangun sistem generasi berikutnya.

## 8. Referensi

* [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
* [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)
* [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)
* [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
* [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
* [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
* [AutoGen archive and Microsoft Agent Framework migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen)

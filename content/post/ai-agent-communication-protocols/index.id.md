---
title: "Sejarah Protokol Komunikasi Antar Agen AI"
description: "Dari KQML dan FIPA-ACL hingga A2A dan MCP: sejarah serta standar komunikasi agen saat ini."
date: 2026-09-27T13:55:36+09:00
slug: ai-agent-communication-protocols
categories:
  - technology
  - software-development
tags:
  - tech
  - ai
  - agent
  - protocol
  - architecture
image: eyecatch.jpg
---

# Sejarah Protokol Komunikasi Antar Agen AI

**Sistem multiagen (MAS)**, tempat agen perangkat lunak bekerja sama untuk menyelesaikan tugas, telah ada sebelum model bahasa besar (LLM). LLM menambahkan generasi bahasa alami dan penggunaan alat yang fleksibel ke sebagian rancangan agen, tetapi tidak menggantikan pesan terstruktur, API, atau komunikasi berbasis peristiwa. Sistem menggabungkan mekanisme tersebut sesuai kebutuhan.

Artikel ini menelusuri komunikasi antaragen dari KQML dan FIPA-ACL hingga sistem berbasis LLM saat ini, serta membedakan pesan khusus framework dari protokol terbuka A2A dan MCP.

## 1. Era Awal Komunikasi Agen: Berbagi Pengetahuan dan Penyampaian Niat

Pada tahun 1990-an, ketika rekayasa perangkat lunak berorientasi agen sedang diteliti secara aktif, sebuah metode komunikasi standar dicari agar beberapa agen dapat berbagi pengetahuan dan mengambil tindakan kolaboratif satu sama lain.

### KQML (Knowledge Query and Manipulation Language)

KQML adalah bahasa dan protokol pertukaran informasi di antara perangkat lunak berbasis pengetahuan, yang dikembangkan melalui Knowledge Sharing Effort yang didukung DARPA.
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** adalah bahasa komunikasi agen yang distandardisasi oleh FIPA. Tindakan pesannya berlandaskan Speech Act Theory dan menyatakan tindakan komunikasi yang dimaksud secara eksplisit.

Struktur pesan FIPA-ACL utamanya terdiri dari elemen-elemen berikut:

- **Performative**: Niat komunikasi seperti `inform`, `request`, `propose`, `cfp` (Call for Proposal).
- **Sender / Receiver**: Pengidentifikasi pengirim dan penerima.
- **Content**: Isi spesifik dari pesan.
- **Language / Ontology**: Bahasa (misalnya: KIF, SL) untuk mendeskripsikan Content dan ontologi yang dirujuk.
- **Protocol**: Protokol dialog yang sedang berlangsung (misalnya: Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

Di atas adalah contoh dari **Contract Net Protocol (CNP)** yang terkenal. Proses kolaboratif di mana agen yang ingin mendelegasikan tugas (Initiator) meminta proposal dari agen lain (Participants) menggunakan (cfp), dan menugaskan tugas kepada agen yang memberikan proposal terbaik (accept-proposal) telah didefinisikan dengan jelas.

## 2. Titik Balik Menuju Era Modern: Layanan Mikro (Microservices) dan REST/gRPC

Dari akhir 2000-an hingga 2010-an, seiring dengan evolusi Web, arsitektur perangkat lunak beralih dari SOA (Service-Oriented Architecture) ke **arsitektur layanan mikro (microservices architecture)**.
Di era ini, komunikasi antar agen menjadi lebih bergantung pada teknologi Web standar (HTTP/REST, WebSockets, message queue, dan kemudian gRPC) daripada protokol kepemilikan (seperti FIPA-ACL).

API berbasis JSON menjadi umum untuk integrasi layanan. Kontraknya sering ditentukan oleh skema API; tindakan tutur atau ontologi bersama mungkin tidak ada, tetapi kejelasan maksud dan makna bergantung pada desain tiap API.
## 3. Agen LLM dan Komunikasi Antar-Framework

Agen berbasis LLM dapat berdialog dalam bahasa alami dan menggunakan alat, tetapi komunikasi tidak bergeser satu arah dari JSON atau API ke prompt. Sistem nyata sering menggabungkan data tugas, status, argumen alat, dan peristiwa yang terstruktur dengan konten bahasa alami.

### AutoGen: contoh historis dan penerusnya

**AutoGen** dari Microsoft adalah salah satu framework untuk aplikasi yang menggunakan percakapan antaragen. Repositorinya diarsipkan pada November 2026 dan tidak lagi dipelihara. Microsoft menyarankan Microsoft Agent Framework untuk proyek baru dan menyediakan panduan migrasi bagi pengguna AutoGen yang sudah ada. Diagram di bawah menunjukkan siklus percakapan historis, bukan protokol komunikasi agen yang universal.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "Instruksi tugas (bahasa alami)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Usulan kode Python" --> UserProxy
    UserProxy -- "Hasil eksekusi / pesan kesalahan" --> Assistant
    Assistant -- "Kode yang diperbaiki" --> UserProxy
```

Jenis pesan dan perilaku percakapan bergantung pada framework dan aplikasi. Peran dan prompt dapat mengarahkan agen, tetapi tidak dengan sendirinya membentuk protokol yang interoperabel.

### CrewAI dan Orkestrasi Tugas

CrewAI memungkinkan pengaturan agen berdasarkan peran dan tugas. Aplikasi menentukan deskripsi tugas dan format hasilnya; bahasa alami, keluaran terstruktur, atau keduanya dapat digunakan. Ini adalah model eksekusi di dalam framework, bukan protokol bersama antarproduk yang berbeda.

### LangGraph dan Alur Kerja Stateful

LangGraph adalah framework dan runtime orkestrasi untuk alur kerja yang ditentukan oleh state bersama, node, dan edge. LangGraph dapat menggabungkan langkah deterministik dengan langkah yang diarahkan model. State yang dibagi di dalam grafik bukan dengan sendirinya standar komunikasi antaragen dari framework yang berbeda.

## 4. Tantangan Desain dan Interoperabilitas

Komunikasi agen perlu menyeimbangkan konten yang fleksibel dengan data yang dapat divalidasi dan diarahkan oleh perangkat lunak.

1. **Interpretasi dan validasi**: Pesan bahasa alami dan keluaran model dapat bersifat ambigu. Bila perlu, gabungkan data bertipe, validasi skema, pemeriksaan izin, dan peninjauan manusia.
2. **Pengelolaan riwayat dan konteks**: Menyimpan seluruh percakapan dapat memperbesar masukan dan biaya. Ringkasan dan state eksplisit membantu, tetapi tetap periksa apakah informasi penting hilang atau diteruskan secara keliru.
3. **Interoperabilitas**: Framework dan layanan memiliki format pesan dan siklus tugas yang berbeda. Protokol terbuka A2A menyediakan model umum untuk komunikasi antaragen, tetapi dukungan dan adopsinya bervariasi sehingga kompatibilitas tetap perlu diperiksa.

## 5. A2A dan MCP Menangani Koneksi yang Berbeda

Sistem saat ini menggabungkan metadata terstruktur dengan konten bahasa alami. A2A dan MCP menstandarkan bagian komunikasi yang berbeda.

### A2A: Komunikasi Antaragen

Protokol terbuka **Agent2Agent (A2A)** menetapkan model interaksi umum bagi agen independen, termasuk penemuan kemampuan dan pertukaran tugas. Keberadaan standar tidak otomatis menyamakan makna, izin, atau implementasi antaragen; integrasi dan validasi tetap diperlukan.

### MCP: Aplikasi AI dan Sistem Eksternal

**MCP (Model Context Protocol)** adalah standar terbuka untuk menghubungkan aplikasi AI dengan sistem eksternal. Server MCP dapat menyediakan alat, sumber daya, dan prompt agar ditemukan dan digunakan oleh klien. Peran MCP berbeda dari A2A yang berfokus pada komunikasi antaragen; keduanya dapat digunakan bersama.

### Keamanan Lintas Organisasi

Komunikasi agen lintas organisasi memerlukan aturan yang jelas untuk autentikasi, otorisasi, batas kepercayaan, audit, dan penanganan kegagalan. Tanda tangan dan deteksi perubahan dapat menjadi bagian dari desain, tetapi tidak dengan sendirinya membuktikan identitas, kemampuan, atau perilaku aman suatu agen.

## Kesimpulan

Komunikasi agen menggunakan mekanisme yang berbeda dalam KQML dan FIPA-ACL, API Web, serta sistem berbasis LLM. Pesan terstruktur dan bahasa alami tetap digunakan berdampingan. A2A menangani interaksi antaragen, sedangkan MCP menghubungkan aplikasi AI dengan sistem eksternal. Setiap rancangan perlu menetapkan interoperabilitas, autentikasi, otorisasi, dan validasi sesuai kebutuhannya.

## 6. Referensi

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)

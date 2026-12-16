---
title: "Arsitektur Internal SQLite: Bagaimana Satu File Melindungi Transaksi"
description: "Penjelasan praktis tentang bagaimana SQLite mengimplementasikan B-tree, WAL, dan penguncian (lock) dalam satu file untuk mewujudkan transaksi yang aman."
date: 2026-09-25T16:11:50+09:00
slug: sqlite-internal-architecture
categories: ["technology", "engineering"]
tags: ["tech", "database", "sqlite", "architecture"]
image: eyecatch.jpg
---

## Pendahuluan

Dalam pengembangan perangkat lunak modern, basis data adalah keberadaan yang sangat penting. Di antaranya, "SQLite", yang digunakan mulai dari aplikasi ponsel cerdas hingga sistem tertanam (embedded systems), peramban web, dan bahkan server web berskala kecil, dapat dikatakan sebagai salah satu mesin basis data yang paling banyak digunakan di dunia.

SQLite adalah pustaka yang berjalan di dalam proses aplikasi, bukan server basis data terpisah yang dikelola sendiri. Basis data utama biasanya disimpan dalam satu file, tetapi file tambahan seperti rollback journal atau WAL juga dapat digunakan saat basis data terbuka. Model operasi ini berbeda dari sistem client-server seperti MySQL dan PostgreSQL.

SQLite mendukung transaksi ACID dan mengoordinasikan koneksi bersamaan bila digunakan dengan pengaturan yang sesuai dan sistem file lokal. Tingkat konkurensi dan daya tahan setelah listrik padam bergantung pada mode jurnal, pengaturan sinkronisasi, VFS, dan sistem file.

Dalam artikel ini, kita akan menggali lebih dalam tentang bagaimana keajaiban ini diwujudkan, dengan membahas arsitektur internal SQLite (B-tree, WAL, mekanisme penguncian), dan menjelaskannya dari sudut pandang praktis.

---

## 1. Keajaiban File Tunggal: Arsitektur Halaman (Page) dan B-tree

File data SQLite, jika dilihat dari OS, hanyalah sebuah file biner biasa. Namun, di dalam SQLite, file ini dibagi dan dikelola dalam blok berukuran tetap (biasanya 4KB) yang disebut "halaman (page)".

### Struktur Halaman

Seluruh file diindeks dengan nomor halaman yang dimulai dari 1. Halaman 1 adalah halaman khusus yang berisi informasi header basis data (versi, ukuran halaman, pengkodean (encoding), dll.), serta simpul akar (root node) dari tabel khusus (`sqlite_schema`) yang menyimpan informasi skema basis data.

Halaman dalam file basis data memiliki fungsi yang berbeda, antara lain:
- **Halaman B-tree**: Menyimpan kunci dan record tabel atau indeks
- **Halaman overflow**: Menyimpan bagian dari record atau kunci besar yang tidak muat pada halaman B-tree
- **Halaman freelist**: Mengelola halaman yang dapat digunakan kembali setelah dihapus
- **Halaman pointer map**: Melacak referensi halaman untuk fitur terkait auto-vacuum

### Manajemen Data dengan B-tree

SQLite menggunakan **B-tree** berbasis halaman untuk tabel dan indeks. Pada table B-tree, data baris disimpan di halaman daun; halaman internal berisi penunjuk halaman anak dan kunci integer untuk mengarahkan pencarian. Pada index B-tree, kunci disimpan di halaman daun maupun halaman internal.

```mermaid
graph TD
    Root["Halaman Akar (Page N)"] --> Internal1["Halaman Internal (Page X)"]
    Root --> Internal2["Halaman Internal (Page Y)"]
    Internal1 --> Leaf1["Halaman Daun (Data 1-10)"]
    Internal1 --> Leaf2["Halaman Daun (Data 11-20)"]
    Internal2 --> Leaf3["Halaman Daun (Data 21-30)"]
    Internal2 --> Leaf4["Halaman Daun (Data 31-40)"]
```

Karena tinggi B-tree bertambah secara logaritmis terhadap jumlah data, pencarian pada tabel besar dapat memakai jumlah halaman yang terbatas. Jumlah pembacaan disk yang sebenarnya bergantung pada tinggi pohon, cache, ukuran halaman, dan jenis pencarian.

---

## 2. Mekanisme Melindungi Transaksi: Dari Rollback Journal hingga WAL

Salah satu tugas terpenting dalam basis data adalah "ketahanan terhadap kerusakan (crash)". Bahkan jika terjadi pemadaman listrik atau OS macet (freeze) di tengah penulisan data, kita harus memastikan bahwa data tidak jatuh ke dalam keadaan yang tidak konsisten.

SQLite menyediakan dua mode jurnal: rollback journal dan WAL. WAL ditambahkan pada SQLite 3.7.0 dan meningkatkan konkurensi antara pembaca dan penulis, dengan batasan serta kompromi yang bergantung pada lingkungan dan beban kerja.

### Metode Lama: Rollback Journal

Dalam metode Rollback Journal, sebelum data diubah, "keadaan sebelum perubahan" dari halaman yang akan diubah disalin ke file lain (file journal).
Jika transaksi gagal atau terjadi crash, pada saat dihidupkan ulang (startup) berikutnya, perubahan tersebut akan di-"rollback (dikembalikan)" menggunakan file journal ini untuk memulihkan konsistensi.

Dalam mode rollback journal, koneksi lain tetap dapat membaca saat penulis memegang kunci RESERVED. Untuk menerapkan perubahan ke file basis data utama, penulis memerlukan kunci EXCLUSIVE yang sementara mencegah akses lain. Jika halaman dikeluarkan dari cache sebelum commit, kunci ini dapat bertahan sampai transaksi selesai.

### Metode Baru: WAL (Write-Ahead Logging)

Mode WAL yang diperkenalkan pada SQLite 3.7.0 meningkatkan konkurensi antara pembacaan dan penulisan.

Dalam mode WAL, halaman yang diubah tidak langsung ditulis ke file basis data utama, melainkan ditambahkan ke file pendamping terpisah yang biasanya diberi akhiran "-wal" setelah nama file basis data.

```mermaid
sequenceDiagram
    participant App as Aplikasi
    participant DB as File db
    participant WAL as File db-wal
    
    App->>WAL: Mulai Transaksi
    App->>WAL: Tambahkan Halaman yang Diubah (Write)
    Note over WAL: Data hanya ada<br/>di dalam WAL
    App->>WAL: Commit
    App->>DB: Baca (Read)
    Note over App, DB: Data terbaru diambil<br/>dengan merujuk pada WAL dan DB
```

**Keuntungan WAL:**
1. **Peningkatan konkurensi**: Penulisan ditambahkan ke file `-wal`, sehingga satu penulis dapat berjalan bersamaan dengan beberapa pembaca. WAL tetap hanya mengizinkan satu penulis pada satu waktu dan biasanya mengharuskan semua koneksi berada di host yang sama karena menggunakan memori bersama; jangan gunakan WAL untuk basis data pada sistem file jaringan.
2. **Perilaku penulisan**: Penulisan WAL terutama berupa penambahan berurutan dan dapat lebih cepat daripada rollback journal pada beban kerja tertentu. Kinerja baca juga dipengaruhi ukuran WAL dan checkpoint.

"**Checkpoint**" menyalin perubahan yang terkumpul di WAL kembali ke file basis data utama. Checkpoint otomatis biasanya berjalan saat WAL mencapai 1.000 halaman, meskipun konfigurasi atau checkpoint eksplisit dapat mengubah waktunya. Transaksi baca yang berlangsung lama dapat menghambat checkpoint dan membuat WAL tetap besar.

---

## 3. Mengontrol Akses Bersamaan: Mekanisme Penguncian (Lock)

Ketika beberapa proses (atau thread) mengakses SQLite yang merupakan file tunggal secara bersamaan, mekanisme penguncian sangat penting untuk mencegah konflik data (data race).

### Status Penguncian SQLite

Dalam mode rollback journal, penguncian file oleh sistem operasi menggunakan lima status berikut untuk melindungi file basis data utama. Mode WAL menggunakan mekanisme konkurensi yang berbeda.

1. **UNLOCKED (Tidak Terkunci)**: Status di mana koneksi tidak mengakses basis data.
2. **SHARED (Kunci Bersama)**: Kunci untuk membaca data. Beberapa koneksi dapat memperoleh kunci SHARED secara bersamaan (pembacaan bersamaan dimungkinkan).
3. **RESERVED (Kunci Reservasi)**: Kunci yang menyatakan niat untuk menulis data di masa mendatang. Hanya satu koneksi di seluruh basis data yang dapat memperolehnya. Dalam status ini, koneksi lain masih dapat memperoleh kunci SHARED.
4. **PENDING (Kunci Tertunda)**: Status di mana persiapan penulisan telah selesai, dan sedang menunggu kunci SHARED yang sedang aktif untuk dilepaskan. Perolehan kunci SHARED baru diblokir.
5. **EXCLUSIVE (Kunci Eksklusif)**: Kunci untuk melakukan penulisan yang sebenarnya. Dalam status ini, koneksi lain mana pun tidak dapat membaca atau menulis.

### Eskalasi Kunci

Dalam transaksi tertunda (DEFERRED) default pada mode rollback journal, `BEGIN` sendiri belum memperoleh kunci. Pembacaan pertama memperoleh SHARED dan penulisan pertama memperoleh RESERVED. SQLite mungkin memerlukan PENDING lalu EXCLUSIVE saat perlu menulis halaman ke file utama atau melakukan commit. Jika halaman dikeluarkan dari cache, hal ini dapat terjadi sebelum commit. Penjelasan lima status ini tidak berlaku langsung untuk mode WAL.

- `SELECT` pertama dalam transaksi tertunda memperoleh kunci **SHARED** pada mode rollback journal.
- Pernyataan penulisan pertama dalam transaksi tertunda memperoleh kunci **RESERVED** pada mode rollback journal.
- Saat halaman harus ditulis ke file basis data utama, SQLite mencoba memperoleh kunci **EXCLUSIVE** melalui status **PENDING**. Pengeluaran halaman dari cache dapat memicu tahap ini sebelum commit.

Jika proses lain menahan kunci SHARED untuk waktu yang lama, proses penulisan tidak dapat memperoleh kunci EXCLUSIVE, dan akan muncul kesalahan (error) `SQLITE_BUSY` (basis data terkunci).

### Pengaturan Busy Timeout

Dalam pengembangan aplikasi, metode paling sederhana dan efektif untuk menangani kesalahan `SQLITE_BUSY` ini adalah dengan mengatur **batas waktu (busy_timeout)**.

```sql
PRAGMA busy_timeout = 5000; -- Menunggu 5000 milidetik (5 detik)
```

Untuk konflik kunci yang ditangani busy handler, SQLite menunggu dan mencoba kembali sampai batas waktu habis. Jika konflik berlanjut, `SQLITE_BUSY` akan dikembalikan; timeout tidak mencegah semua kesalahan kunci. Aplikasi tetap perlu menentukan operasi mana yang aman untuk dicoba ulang.

---

## 4. Praktik Terbaik untuk Memaksimalkan Kinerja

Setelah memahami arsitektur internal SQLite, berikut adalah beberapa pengaturan praktis (PRAGMA) untuk memaksimalkan kinerja dan keamanan aplikasi.

### 1. Mengaktifkan Mode WAL
WAL dapat dipertimbangkan saat beberapa koneksi perlu membaca dan menulis secara bersamaan. Ada batasan, termasuk penggunaan pada host yang sama, dan WAL tidak mengizinkan beberapa penulis sekaligus.
```sql
PRAGMA journal_mode = WAL;
```

### 2. Optimalisasi Mode Sinkronisasi
Dalam mode WAL, `NORMAL` dapat meningkatkan kinerja penulisan dengan tidak melakukan sinkronisasi pada setiap transaksi. Basis data tetap konsisten, tetapi commit terbaru dapat hilang setelah sistem operasi crash atau listrik padam (daya tahan berkurang). Bandingkan dengan `FULL` sesuai kebutuhan aplikasi.
```sql
PRAGMA synchronous = NORMAL;
```

### 3. Meningkatkan Cache Memori
Sesuaikan batas cache halaman dengan beban kerja dan anggaran memori. Nilai default yang umum disarankan sekitar 2.000.000 byte (sekitar 2 MB), bukan jumlah tetap 2.000 halaman. Pengaturan `cache_size` berlaku untuk koneksi saat ini.
```sql
-- Nilai negatif menentukan batas dalam KiB. Contoh berikut sekitar 64 MiB.
PRAGMA cache_size = -65536; -- Batas sekitar 64 MiB untuk koneksi ini
```

### 4. Pembacaan Cepat dengan mmap
Memory-mapped I/O (mmap) membaca basis data melalui memori virtual OS. Efeknya bergantung pada platform dan beban kerja sehingga tidak selalu mempercepat pembacaan. Build SQLite dan pengaturan runtime juga membatasi nilainya; ukur manfaatnya sebelum mengaktifkan.
```sql
PRAGMA mmap_size = 268435456; -- Contoh: maksimum 256 MiB, bergantung pada batas runtime
```

---

## Penutup

Di balik tampilan "file tunggal" yang sangat sederhana, SQLite menyembunyikan struktur data yang rumit menggunakan B-tree, manajemen transaksi tingkat lanjut menggunakan WAL, dan mekanisme penguncian yang canggih.

"Tidak bisa digunakan untuk penggunaan serius karena ringan" adalah kesalahpahaman besar. Dengan memahami arsitektur internalnya secara benar dan melakukan pengaturan yang tepat (seperti mengaktifkan mode WAL dan mengatur batas waktu), SQLite akan menunjukkan kinerja dan stabilitas yang luar biasa.

Lain kali saat Anda memilih basis data untuk proyek Anda, "basis data yang paling banyak digunakan di dunia" ini, mungkin saja menjadi pilihan yang paling masuk akal.

## Referensi

- [SQLite Database File Format](https://www.sqlite.org/fileformat.html)
- [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [File Locking And Concurrency](https://www.sqlite.org/lockingv3.html)
- [PRAGMA Statements](https://www.sqlite.org/pragma.html)
- [Memory-Mapped I/O](https://www.sqlite.org/mmap.html)

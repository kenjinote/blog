---
title: "Harga dari Context Switch dan Pemrosesan Asinkron (async/await)"
description: "Manajemen proses dan thread sistem operasi serta alasan di balik adanya event loop."
date: 2026-09-27T14:20:15+09:00
slug: context-switch-async-await-os
categories: ["computer-science", "algorithms"]
tags: ["tech", "os", "async", "concurrency", "performance"]
image: eyecatch.jpg
---

Dalam pengembangan perangkat lunak modern, performa dan skalabilitas merupakan tema penting, terutama pada sistem yang melayani situs web dengan lalu lintas tinggi atau komunikasi real-time. Efisiensi pemrosesan permintaan memengaruhi kemampuan sistem memenuhi kebutuhannya.

Salah satu pendekatan untuk menangani hal ini adalah sintaks pemrosesan asinkron `async` dan `await`, yang tersedia dalam banyak bahasa. Model satu thread per koneksi dapat sesuai dalam beberapa kasus, tetapi ketika jumlah koneksi atau waktu tunggunya bertambah, biaya pengelolaan thread dan memori dapat menjadi penting sehingga model konkurensi lain mungkin berguna.

Pilihan tersebut berkaitan dengan mekanisme "context switch" di kernel sistem operasi dan biayanya, serta batasan arsitektur perangkat keras. Artikel ini membahas manajemen proses dan thread, biaya yang terkait dengan context switch, tantangan C10K, arsitektur event-driven (`epoll` dan `kqueue`), serta coroutine dan `async/await` di ruang pengguna.

## 1. Dasar Manajemen Proses dan Thread OS

### 1.1 Apa Itu Proses
Proses adalah program yang sedang dijalankan beserta sumber daya dan statusnya, dan merupakan salah satu unit pengelolaan dalam sistem operasi. Banyak sistem operasi menetapkan ruang alamat virtual untuk setiap proses, tetapi wilayah memori juga dapat dibagikan melalui memori bersama. Struktur internal dan penamaannya berbeda-beda; PCB adalah model konseptual dan tidak berarti setiap sistem menyimpan status register proses dalam satu struktur. Di Linux, tugas yang dapat dijalankan, baik disebut proses maupun thread, terutama dikelola dengan struktur seperti `task_struct`.

### 1.2 Kemunculan Thread dan Peringanannya
Proses maupun thread dapat digunakan untuk mengatur eksekusi konkuren. Biaya pembuatan dan peralihan masing-masing bergantung pada sistem operasi, implementasi, dan beban kerja.

Thread adalah cara untuk mengelola beberapa alur eksekusi dalam sebuah proses. Thread dalam proses yang sama biasanya berbagi ruang alamat virtual dan heap, sedangkan setiap thread memiliki stack dan status eksekusinya sendiri, seperti posisi instruksi dan register. Cara sistem operasi merepresentasikan dan mengelola thread bergantung pada implementasinya; TCB adalah istilah konseptual dan belum tentu nama struktur kernel yang digunakan bersama oleh semua sistem.

```mermaid
graph TD
    P[Proses] --> T1[Thread 1]
    P --> T2[Thread 2]
    P --> T3[Thread 3]
    
    T1 -.-> S1[Stack/Register Khusus]
    T2 -.-> S2[Stack/Register Khusus]
    T3 -.-> S3[Stack/Register Khusus]
    
    P ==> M[Memori Bersama: Heap/Kode/Data]
```

Berbagi memori memudahkan pertukaran data antar-thread dalam proses, tetapi penjadwalan dan peralihan thread yang dikelola kernel tetap dapat menimbulkan biaya.

## 2. Harga Sebenarnya dari Context Switch

Dalam OS multitasking, untuk membuatnya tampak seolah-olah beberapa thread dieksekusi secara bersamaan pada core CPU yang terbatas, thread yang dieksekusi dialihkan dengan cepat secara pembagian waktu (time-slicing). Selain itu, ketika sebuah thread menunggu (terblokir) hingga I/O disk atau komunikasi jaringan selesai, OS juga melakukan peralihan untuk menyerahkan CPU ke thread lain. Operasi peralihan ini disebut **Context Switch**.

Context switch memiliki biaya perangkat lunak langsung dan juga dapat memengaruhi lokalitas data cache. Besarnya dampak bergantung pada sistem dan beban kerja.

### 2.1 Penyimpanan dan Pemulihan Register dan Status
Saat thread dialihkan, kernel menyimpan status prosesor yang diperlukan agar eksekusi dapat dilanjutkan, lalu memulihkan status thread berikutnya. Status yang disimpan dan caranya berbeda menurut prosesor, sistem operasi, dan jenis peralihan; karena itu biayanya tidak dapat dinyatakan sebagai jumlah siklus tetap. Perpindahan masuk dan keluar kernel, penjadwalan, sinkronisasi, serta lokalitas cache juga memengaruhi biaya yang terukur.

### 2.2 Pengosongan TLB (Translation Lookaside Buffer)
TLB menyimpan hasil translasi alamat virtual ke alamat fisik. Saat beralih ke ruang alamat lain, entri TLB perlu dikelola, tetapi tidak selalu seluruhnya dihapus. Fitur perangkat keras seperti PCID dan optimasi sistem operasi dapat mengidentifikasi dan menggunakan kembali entri atau membatalkan hanya bagian yang diperlukan. TLB miss dapat memerlukan akses ke page table, tetapi tidak setiap akses setelah peralihan mengharuskan page walk.

### 2.3 Pencemaran dan Pembatalan Cache CPU (L1/L2/L3)
Peralihan thread itu sendiri tidak membatalkan cache CPU. Namun, jika thread berikutnya menggunakan data yang berbeda, persaingan kapasitas cache bersama atau lokalitas yang lebih buruk dapat meningkatkan cache miss. Dampaknya bergantung pada prosesor, penempatan thread, set data, dan beban kerja.

Karena itu, biaya context switch dapat mencakup penyimpanan dan pemulihan status secara langsung serta, dalam beberapa kasus, penurunan lokalitas TLB atau cache. Pengukuran pada sistem dan beban kerja yang sebenarnya diperlukan untuk menentukan faktor yang dominan.

## 3. Masalah C10K dan Batas dari "Thread per Koneksi"

Pada awal populernya internet, server Web (misalnya Apache awal) mengadopsi model **"mengalokasikan satu thread OS (atau proses) untuk satu koneksi jaringan"** (Thread-per-connection).

Model ini memiliki keuntungan karena kode menjadi sangat sederhana. Saat memanggil fungsi untuk membaca data dari jaringan, thread tersebut hanya perlu memblokir (tidur) sampai data tiba.

```c
// Kode semu dari model Thread-per-connection
void handle_connection(int socket) {
    char buffer[1024];
    // Thread ini diblokir (dihentikan) oleh kernel sampai data tiba
    int bytes = read(socket, buffer, 1024); 
    process_data(buffer, bytes);
    write(socket, response);
}
```

Ketika jumlah koneksi bertambah, biaya mengalokasikan thread sistem operasi untuk setiap koneksi, termasuk ruang stack yang dicadangkan, penjadwalan, dan sinkronisasi, dapat menjadi masalah desain. Tantangan melayani banyak koneksi ini dikenal sebagai **masalah C10K**. Sepuluh ribu koneksi bukan batas kegagalan yang pasti; hasilnya bergantung pada sistem operasi, konfigurasi, aktivitas koneksi, dan penggunaan memori.

### Alasan Batasan 1: Kehabisan Memori
Thread sistem operasi biasanya memerlukan ruang alamat virtual untuk stack dan sumber daya pengelolaan. Nilai default berbeda menurut sistem, runtime, dan konfigurasi; ruang virtual yang dicadangkan juga tidak berarti semuanya terus-menerus memakai memori fisik. Jadi, kebutuhan puluhan gigabita untuk sepuluh ribu koneksi tidak dapat disimpulkan tanpa memeriksa konfigurasi dan penggunaan stack yang sebenarnya.

### Alasan Batasan 2: Badai Context Switch
Jika beban kerja membuat banyak thread terus-menerus siap dijalankan, penjadwalan, peralihan, dan lokalitas data dapat memengaruhi performa. Namun, banyaknya thread yang tidur menunggu I/O saja tidak berarti sebagian besar waktu CPU habis untuk peralihan. Ukur hambatan yang benar-benar terjadi.

## 4. Arsitektur Event-Driven dan I/O Non-Blokir

Salah satu pendekatan untuk melayani banyak koneksi menggabungkan **arsitektur event-driven** dengan **I/O non-blokir**. Sistem seperti Nginx, Node.js, dan Redis menggunakan variasi arsitektur ini.

### 4.1 I/O Non-Blokir
Ketika Anda mengoperasikan soket dalam mode non-blokir, meskipun data belum tiba, kernel tidak akan memblokir thread tersebut dan akan segera mengembalikan error (`EAGAIN` atau `EWOULDBLOCK`). Dengan ini, satu thread tidak perlu berada dalam status tunggu dan dapat melanjutkan pemrosesan lainnya.

### 4.2 Mekanisme Pemberitahuan Event Tingkat Kernel (epoll / kqueue)
Namun, sangat tidak efisien (polling) untuk terus-menerus bertanya "apakah data sudah datang?" kepada puluhan ribu soket non-blokir secara bergantian.

Oleh karena itu, kernel OS menyediakan sistem call yang canggih untuk **I/O Multiplexing**.
- Linux: **`epoll`**
- BSD/macOS: **`kqueue`**
- Windows: **IOCP (I/O Completion Ports)**

Antarmuka seperti `select` dan `poll` memerlukan pemeriksaan kumpulan file descriptor yang dipantau; pemeriksaan berulang dapat menjadi mahal untuk kumpulan besar. `epoll` di Linux menyimpan kumpulan pemantauan dan daftar FD siap di kernel, lalu memungkinkan aplikasi mengambil FD yang memiliki event. Mekanisme ini sesuai untuk penskalaan dengan banyak FD, tetapi tidak tepat menyebut seluruh operasi `epoll` sebagai O(1): biaya registrasi, perubahan, dan pemrosesan event bergantung pada operasi serta jumlah event.

### 4.3 Lahirnya Event Loop
Penggabungan notifikasi event dan I/O non-blokir dapat memungkinkan banyak koneksi ditangani oleh sedikit thread. Event loop menunggu notifikasi lalu menjalankan pekerjaan terkait; jumlah thread dan performanya bergantung pada jenis pekerjaan dan runtime.

```mermaid
graph TD
    Start["Mulai Event Loop"] --> Wait["Menunggu event dengan epoll_wait() dll. (Delegasi ke OS)"]
    Wait -- "Event terjadi (Contoh: Terima soket)" --> Dispatch["Memasukkan ke dalam antrean callback atau tugas"]
    Dispatch --> Execute["Mengeluarkan dari antrean dan mengeksekusi pemrosesan"]
    Execute -- "Menerbitkan I/O non-blokir" --> Start
```

Event loop bekerja bersama mekanisme notifikasi sistem operasi untuk menjalankan pemrosesan terkait event. Ini dapat mengurangi kebutuhan menyediakan satu thread untuk setiap koneksi, tetapi tidak menghilangkan semua system call, penjadwalan, atau context switch. Tujuannya adalah menangani koneksi yang menunggu dengan lebih sedikit sumber daya eksekusi, bukan menjaga CPU selalu terpakai penuh.

## 5. Coroutine Ruang Pengguna dan async/await

Arsitektur event-driven dapat efisien untuk beberapa beban kerja, tetapi juga dapat menambah kompleksitas program bagi pengembang. Salah satu contohnya adalah **Callback Hell**.

Mereka harus mendaftarkan fungsi callback setiap kali ada operasi I/O, yang memecah alur eksekusi kode dan membuat penanganan error serta manajemen status yang kompleks menjadi sulit.

### 5.1 Memindahkan Coroutine dan Context Switch ke Ruang Pengguna
Beberapa runtime menjadwalkan banyak unit eksekusi logis pada lebih sedikit thread sistem operasi. Penanganan I/O yang memblokir bergantung pada runtime dan API I/O: runtime dapat menjalankan unit lain, thread sistem operasi dapat terblokir, atau notifikasi event dapat digunakan. Peralihan di ruang pengguna kadang menghindari pemanggilan scheduler kernel, tetapi tidak selalu menghindari system call atau context switch sistem operasi. Ukur biaya aktual pada implementasi dan lingkungan yang digunakan, alih-alih mengasumsikan angka tetap.

### 5.2 Keajaiban async/await: Transformasi Mesin Status oleh Kompiler
Lebih lanjut, banyak bahasa pemrograman modern (C#, JavaScript/TypeScript, Python, Rust, dll.) telah memperkenalkan `async` dan `await`, yang mengintegrasikan pemrosesan asinkron ini sebagai sintaks bahasa.

`async/await` membuat titik penangguhan dan pelanjutan pemrosesan asinkron lebih mudah dinyatakan dalam kode. Implementasinya berbeda antarbahasa; dapat melibatkan transformasi kompiler, Future/Promise, dan penjadwalan runtime. Penggunaan fungsi asinkron saja tidak menjamin bahwa implementasi memakai event loop tertentu atau `epoll`.

Jika Future/Promise yang ditunggu oleh `await` belum selesai, eksekusi fungsi dapat ditangguhkan dan kontrol dikembalikan ke scheduler implementasi tersebut. Cara status disimpan dan penyelesaian I/O diberitahukan berbeda antarbahasa dan runtime. Di Rust, jika `poll` pada Future menghasilkan `Pending`, executor mendaftarkan task agar dapat memanggil `poll` lagi nanti. Jika hasilnya sudah selesai, `await` mungkin tidak menangguhkan eksekusi.

```rust
// Contoh konseptual; untuk dijalankan diperlukan tipe, trait, dan executor yang sesuai.
async fn fetch_data() -> Result<Data, Error> {
    // Memulai koneksi jaringan secara asinkron
    let mut stream = TcpStream::connect("example.com").await?; 
    // Jika Future menghasilkan Pending, fungsi dapat ditangguhkan dan dipoll kembali oleh executor.
    
    let mut buffer = Vec::new();
    // Contoh API baca asinkron; await saja tidak menjamin thread OS tidak terblokir.
    stream.read_to_end(&mut buffer).await?;
    
    Ok(parse(buffer))
}
```

Di Rust, `async fn` menghasilkan Future dan kompiler membuat tipe anonim yang menyimpan status yang diperlukan. Lokasi penyimpanan Future, alokasi memori, dan biaya eksekusi bergantung pada executor serta implementasi I/O; alokasi dinamis tidak selalu dihilangkan atau diminimalkan.

## 6. Tantangan Pemrosesan Asinkron: "Fungsi Berwarna (What Color is Your Function?)"

`async/await` memang kuat, tetapi bukan peluru perak. Tantangan arsitektur yang paling terkenal adalah "masalah penamaan warna fungsi".

Dalam beberapa bahasa, menunggu operasi asinkron mengharuskan fungsi pemanggil juga asinkron; ini salah satu bentuk masalah pewarnaan fungsi. Batas dengan API sinkron mungkin memerlukan jembatan eksplisit, seperti menjalankan executor. Aturan dan solusinya berbeda menurut bahasa dan runtime.

Pada executor dengan penjadwalan kooperatif, pekerjaan yang intensif CPU dan tidak menyerahkan eksekusi dalam waktu lama dapat menunda task lain pada thread eksekusi yang sama. Pekerjaan tersebut dapat dipindahkan ke thread pool atau dibagi sambil memberi kesempatan untuk beralih. Penanganan I/O yang memblokir dan batasan lainnya bergantung pada desain executor, jadi batasan yang sama tidak berlaku untuk semua lingkungan asinkron.

## 7. Kesimpulan

`async/await` adalah salah satu pendekatan untuk mengatur pekerjaan yang memiliki waktu tunggu. Performanya dipengaruhi oleh sistem operasi, bahasa, runtime, implementasi I/O, dan beban kerja.

- Dapat mengurangi biaya stack dan penjadwalan yang terkait dengan thread sistem operasi untuk setiap koneksi.
- Implementasi dapat menggunakan mekanisme notifikasi sistem operasi seperti `epoll`, `kqueue`, atau `IOCP` melalui runtime.
- Juga dapat membantu mengurangi kompleksitas pengorganisasian pemrosesan dibandingkan callback asinkron yang bertumpuk.

Dalam beberapa desain, `async/await` menggabungkan notifikasi I/O sistem operasi, penjadwalan runtime, dan fitur bahasa. Memahami mekanisme serta batasannya dan mengukur beban kerja sasaran membantu memilih model konkurensi yang sesuai.

## Referensi

- [Linux man-pages: epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Dokumentasi kernel Linux: Cache dan TLB Flushing](https://www.kernel.org/doc/html/latest/core-api/cachetlb.html)
- [Dokumentasi kernel Linux: Page Table Isolation dan PCID](https://www.kernel.org/doc/html/v5.18/x86/pti.html)
- [The Rust Reference: Ekspresi await](https://doc.rust-lang.org/reference/expressions/await-expr.html)
- [Bahasa pemrograman Go: Effective Go, Goroutines](https://go.dev/doc/effective_go)

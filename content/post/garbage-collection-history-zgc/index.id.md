---
title: "Sejarah Evolusi Pengumpulan Sampah (GC)"
description: "Perjalanan dari Mark & Sweep ke ZGC/Shenandoah modern. Penjelasan menyeluruh dari penderitaan manajemen memori manual hingga teknologi terbaru yang mewujudkan waktu henti dalam skala milidetik."
date: 2026-09-27T14:20:15+09:00
slug: garbage-collection-history-zgc
categories: ["computer-science", "algorithms"]
tags: ["tech", "garbage-collection", "memory-management", "java", "performance"]
image: eyecatch.jpg
---

# Sejarah Evolusi Pengumpulan Sampah (GC): Perjalanan dari Manajemen Manual ke ZGC

Dalam pengembangan perangkat lunak modern, kemampuan untuk memprogram tanpa menyadari manajemen memori semata-mata berkat evolusi teknologi yang disebut "Pengumpulan Sampah" (Garbage Collection, GC). Banyak bahasa pemrograman yang digunakan secara luas saat ini, seperti Java, C#, Python, JavaScript, dan Go, memiliki semacam pengumpulan sampah bawaan.

Namun, jalan untuk mencapai titik ini tidaklah mulus. Dimulai dari era di mana pemrogram sepenuhnya mengontrol alokasi dan dealokasi memori, ada sejarah otomatisasi manajemen memori secara bertahap sambil melawan berbagai bug yang muncul seiring dengan meningkatnya kompleksitas program.

Artikel ini menelusuri sejarah manajemen memori dalam ilmu komputer, menjelajahi proses evolusi dari keterbatasan manajemen memori manual, penghitungan referensi (reference counting), mark and sweep, GC generasional, G1GC, hingga teknologi modern yang menakjubkan seperti ZGC dan Shenandoah, yang akan dibahas secara mendalam dari perspektif algoritma dan arsitektur.

---

## 1. Era Kekacauan: Manajemen Memori Manual dan Keterbatasannya

Dalam lingkungan tanpa tracing garbage collection seperti C dan C++, pemrogram mengelola alokasi memori dan masa hidup objek secara eksplisit. Rust memakai pendekatan berbeda: kompiler memeriksa aturan ownership dan borrowing.

### Dunia `malloc` dan `free`

Dalam bahasa C, fungsi dari keluarga `malloc` digunakan untuk alokasi memori dinamis, dan `free` digunakan untuk dealokasi.

```c
#include <stdlib.h>
#include <stdio.h>

void process_data() {
    // Mengalokasikan memori di heap untuk 100 bilangan bulat (integer)
    int* data = (int*)malloc(100 * sizeof(int));
    if (data == NULL) {
        // Penanganan kesalahan saat alokasi memori gagal
        return;
    }

    // Pemrosesan menggunakan data
    for (int i = 0; i < 100; i++) {
        data[i] = i * 2;
    }

    // Membebaskan memori setelah pemrosesan selesai
    free(data);
}
```

Keuntungan terbesar dari pendekatan ini adalah "kontrolabilitas" dan "kinerja". Pemrogram secara eksplisit menentukan kapan memori dialokasikan dan dibebaskan. Dalam sistem komputer awal dengan kendala perangkat keras yang ketat, kontrol eksplisit ini sangat penting.

### 3 Dosa Besar yang Disebabkan oleh Manajemen Manual

Namun, seiring dengan ukuran perangkat lunak yang membengkak menjadi puluhan ribu atau jutaan baris, dan banyak utas (thread) menjadi terjalin secara kompleks, manajemen memori manual mulai melampaui batas kognitif manusia. Akibatnya, bug serius berikut mulai sering terjadi:

1. **Kebocoran Memori (Memory Leak)**
   Masalah lupa membebaskan memori yang telah dialokasikan. Ketika kebocoran memori terjadi di aplikasi server yang berjalan lama, memori yang tersedia berkurang secara bertahap, dan akhirnya OS secara paksa menghentikan proses (OOM: Out Of Memory).

2. **Dangling Pointer dan Use-After-Free**
   Bug di mana pointer yang menunjuk ke area memori terus digunakan meskipun memori tersebut telah dibebaskan dengan `free`. Ada kemungkinan bahwa area memori yang dibebaskan telah dialokasikan dengan data baru, dan jika diakses atau ditulis, hal itu akan menghancurkan data yang sama sekali tidak terkait. Ini menjadi tempat berkembang biaknya kerentanan keamanan (seperti eksekusi kode arbitrer).

3. **Pembebasan Ganda (Double Free)**
   Masalah memanggil `free` dua kali untuk area memori yang sama. Hal ini menghancurkan struktur data internal (seperti free list) dari alokator memori, dan menyebabkan crash atau kelemahan keamanan yang fatal.

```c
// Contoh Use-After-Free
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
// ... pemrosesan kompleks ...
*ptr = 100; // Bahaya! Menulis ke area yang sudah dibebaskan
```

Untuk mengatasi masalah ini, C++ memperkenalkan konsep seperti RAII (Resource Acquisition Is Initialization) dan smart pointers, tetapi pengumpulan sampah lahir dari ide: "Bisakah kita mengambil manajemen memori dari pemrogram dan menyerahkannya pada sistem?"

---

## 2. Langkah Pertama Menuju Otomatisasi: Penghitungan Referensi (Reference Counting)

Pendekatan besar pertama untuk mengatasi keterbatasan manajemen memori manual adalah "Penghitungan Referensi" (Reference Counting). Bahkan hari ini, ini banyak digunakan dalam Python, PHP, Objective-C/Swift (ARC: Automatic Reference Counting), `std::shared_ptr` pada C++, dll.

Detail implementasi berbeda-beda. CPython dan PHP menggunakan pengumpul siklus selain penghitungan referensi. ARC di Swift/Objective-C dan `std::shared_ptr` di C++ memiliki mekanisme berbeda, dan model kepemilikannya tidak sama.

### Prinsip Dasar Penghitungan Referensi

Penjelasan berikut adalah model sederhana. Yang dihitung adalah referensi kuat, bukan jumlah variabel. Lokasi dan cara pembaruan penghitung bergantung pada implementasi; penghitung dapat berada di header objek atau blok kontrol untuk kepemilikan bersama.

- Saat objek baru dibuat dan ditugaskan ke variabel, hitungan disetel ke `1`.
- Ketika variabel lain mulai mereferensikan objek tersebut, hitungan ditambah `+1`.
- Saat variabel keluar dari cakupan (scope) atau referensinya dihapus, hitungan dikurangi `-1`.
- Saat jumlah referensi kuat mencapai `0`, tidak ada lagi referensi kuat yang memiliki objek tersebut dan objek biasanya dihancurkan. Kapan dan bagaimana memori dikembalikan ke sistem operasi bergantung pada allocator.

```mermaid
graph TD;
    Root1["Root Variable (Scope)"] -- "ref count: 2" --> ObjA["Object A"];
    Root2["Another Variable"] -- "ref count: 2" --> ObjA;
    ObjA -- "ref count: 1" --> ObjB["Object B"];
```

### Kelebihan dan Kekurangan Penghitungan Referensi

**Kelebihan:**
1. **Pembebasan Deterministik:** Karena memori dibebaskan segera setelah referensi mencapai nol, siklus hidup sumber daya mudah diprediksi.
2. **Dampak pada Waktu Jeda (Pause Time):** Penghitungan referensi biasanya tidak memerlukan fase STW yang memindai seluruh heap. Namun, pembaruan penghitung dan penghancuran saat nilainya nol berlangsung di dalam operasi; dealokasi berantai dapat menyebabkan jeda panjang.

**Kekurangan:**
1. **Overhead Pembaruan Penghitung:** Menambahkan atau melepas referensi memerlukan pembaruan penghitung. Jika objek dibagikan oleh beberapa utas, operasi atomik atau sinkronisasi lain mungkin diperlukan dan biayanya dapat memengaruhi kinerja.
2. **Referensi Melingkar:** Penghitungan referensi saja tidak dapat mengambil kembali siklus yang sudah tidak dapat dijangkau dari luar. Diperlukan pengumpul siklus atau rancangan kepemilikan yang memutus siklus referensi kuat.

CPython dan PHP juga menggunakan pengumpul siklus. Pada ARC Swift/Objective-C dan `std::shared_ptr` C++, referensi lemah seperti `std::weak_ptr` mungkin diperlukan untuk memutus siklus referensi kuat.

---

## 3. Tantangan Menuju Pemberantasan: Mark and Sweep dan Tracing GC

"Tracing Garbage Collection" adalah hal yang secara fundamental memecahkan masalah referensi melingkar dan mewujudkan manajemen memori otomatis sejati, dan algoritma perwakilannya adalah "Mark and Sweep".

Makalah John McCarthy tentang LISP yang terbit pada 1960 menjelaskan sistem awal untuk pengelolaan memori otomatis. Mark & Sweep adalah salah satu algoritma GC tracing: algoritma ini menandai objek yang dapat dijangkau dan membebaskan memori yang tidak ditandai. GC modern menggunakan beragam algoritma; misalnya, Go menggunakan Mark & Sweep, sedangkan Major GC pada V8 menggunakan Mark-Compact.

### Konsep Keterjangkauan (Reachability)

Mark and Sweep tidak melacak "siapa yang merujuk kepada saya" seperti penghitungan referensi. Sebaliknya, ia memutuskan hidup atau mati berdasarkan "apakah ia dapat dijangkau dengan menelusuri dari titik awal (root) program" (Reachability).

Titik awal yang disebut **GC Roots** meliputi yang berikut ini:
- Variabel lokal di call stack dari utas yang sedang dieksekusi
- Variabel global, variabel statis (static)
- Register CPU

### Dua Fase Mark and Sweep

Seperti namanya, algoritma ini terdiri dari dua fase.

1. **Fase Mark (Mark Phase):**
   Dimulai dari GC root dan mengikuti pointer untuk menandai (mark) semua objek yang dapat diakses sebagai "hidup" (Live). Ini sering diimplementasikan dengan menyetel bit tunggal (mark bit) di header objek.

2. **Fase Sweep (Sweep Phase):**
   Memindai (sweep) seluruh memori heap dari awal hingga akhir. Objek yang tidak ditandai dinilai sebagai "sampah (Garbage) yang tidak dapat dijangkau lagi dari program", dan memori tersebut direklamasi (diambil kembali) dan dikembalikan ke daftar kosong (Free List). Objek yang ditandai dibersihkan tandanya untuk persiapan GC berikutnya.

```mermaid
graph TD;
    Root["GC Root"] --> Obj1["Object 1 (Marked)"];
    Root --> Obj2["Object 2 (Marked)"];
    Obj1 --> Obj3["Object 3 (Marked)"];
    Obj4["Object 4 (Unmarked / Garbage)"] --> Obj5["Object 5 (Unmarked / Garbage)"];
    Obj5 --> Obj4;
```
*(Obj4 dan Obj5 pada gambar di atas memiliki referensi melingkar, tetapi karena tidak dapat dijangkau dari GC Root, mereka dikumpulkan secara bersamaan sebagai Garbage.)*

### Stop-The-World (STW) dan Fragmentasi

Mark and Sweep tampak seperti cara yang sempurna untuk memecahkan referensi melingkar, tetapi itu harus dibayar mahal.

Biaya pertama adalah **Stop-The-World (STW)**. Jika thread aplikasi (mutator) mengubah referensi antarobjek selama proses penandaan, GC dapat melewatkan objek yang masih hidup. Karena itu, implementasi Stop-The-World yang sederhana menghentikan thread aplikasi selama GC untuk menjaga konsistensi. Lama jeda bergantung pada GC, heap, dan aplikasi; jeda dapat cukup panjang pada heap besar.

Harga kedua adalah **Fragmentasi Memori**.
Tempat di mana sampah dikumpulkan di fase sweep tersebar di seluruh heap seperti keju berlubang. Meskipun jumlah total ruang kosong cukup, sebuah blok memori besar yang berkelanjutan tidak dapat dialokasikan, yang mengakibatkan OutOfMemoryError.

Untuk mengatasi ini, muncullah teknik yang disebut "Mark and Compact". Dengan menggeser objek hidup ke satu sisi area memori (kompaksi/pemadatan), ini menciptakan ruang kosong besar yang berkelanjutan. Namun, karena lokasi objek (alamat memori) berubah, maka diperlukan pembaruan semua pointer yang menunjuk pada objek tersebut, yang menyebabkan STW menjadi semakin lama.

---

## 4. Kelahiran GC Generasional dan Pengenalan Heuristik

"Pengumpulan Sampah Generasional (Generational GC)" diciptakan untuk mematahkan inefisiensi dari metode Mark and Sweep, yang "memindai seluruh heap setiap saat". Ini bisa dikatakan sebagai salah satu heuristik (pengoptimalan berdasarkan aturan praktis) paling sukses dalam ilmu komputer.

### Hipotesis Generasional Lemah (Weak Generational Hypothesis)

Peneliti seperti dari IBM melakukan pemrofilan memori untuk berbagai aplikasi dan menemukan sebuah hukum yang kuat.

**"Sebagian besar objek yang baru dialokasikan segera menjadi tidak dibutuhkan (berumur pendek)."**
**"Objek yang lebih tua cenderung bertahan lebih lama di kemudian hari."**

Misalnya, sebuah string yang dibuat sementara di dalam loop atau objek DTO yang menyimpan nilai balikan dari suatu metode akan menjadi sampah dalam hitungan milidetik. Di sisi lain, data cache atau pool koneksi akan bertahan hingga aplikasi berhenti (terminate).

### Pemisahan Heap: Young dan Old

Berdasarkan hipotesis ini, GC Generasional secara logis membagi memori heap.

1. **Generasi Muda (Young Generation):**
   Ini adalah tempat objek yang baru dibuat pertama kali ditempatkan. Ruang Young lebih lanjut dibagi menjadi "Ruang Eden" dan dua "Ruang Survivor (From/To)".
   Objek awalnya dialokasikan di Eden. Ketika Eden penuh, **Minor GC** terjadi.
   Minor GC hanya mengeksekusi mark and copy di dalam area Young. Objek yang selamat dipindahkan ke ruang Survivor, dan hanya objek yang bertahan dari beberapa Minor GC di sana (mencapai batas usia) yang akan dipromosikan (Promotion) ke area Old sebagai "objek berumur panjang".
   Karena banyak objek berumur pendek, hanya sedikit objek yang selamat di area Young, yang memungkinkan proses penyalinan selesai dengan sangat cepat dan waktu STW tetap sangat pendek.

2. **Generasi Old (Old Generation / Tenured):**
   Area untuk objek yang berumur panjang. Pada GC generasional klasik, pengumpulan generasi Old atau seluruh heap bergantung pada tingkat penggunaan, ruang kosong, dan kondisi khusus kolektor. Aturan “Old penuh lalu Full GC” adalah penyederhanaan; arti dan pemicu Major GC serta Full GC berbeda-beda menurut kolektor. Full GC dapat memakan waktu. GC generasional mengumpulkan objek berumur pendek di area Young untuk mengurangi frekuensi pengumpulan di area Old, tetapi frekuensi sebenarnya bergantung pada aplikasi dan perilaku kolektor.

```mermaid
graph TD;
    subgraph "Young Generation"
    Eden["Eden Space"]
    S0["Survivor 0 (From)"]
    S1["Survivor 1 (To)"]
    end
    subgraph "Old Generation"
    Old["Tenured Space"]
    end
    Eden -- "Minor GC (Survive)" --> S0;
    S0 -- "Minor GC (Survive)" --> S1;
    S1 -- "Age Threshold Reached" --> Old;
```

### Optimalisasi dengan Card Table

Untuk mewujudkan GC Generasional, ada tantangan teknis lain. "Jika objek di area Old mereferensikan objek di area Young, bagaimana kita bisa dengan aman mengeksekusi GC hanya pada area Young (Minor GC)?" Jika kita hanya menelusuri dari GC root, kita harus memindai seluruh area Old.

Untuk mengatasinya, diperkenalkan struktur data bernama Card Table. Generasi Old dibagi menjadi kartu-kartu kecil. Write Barrier menandai kartu sebagai Dirty saat referensi dari Old ke Young ditulis. Minor GC memeriksa kartu-kartu Dirty tersebut bersama GC Roots, sehingga kebutuhan memindai seluruh generasi Old setiap kali berkurang.

Dengan munculnya GC Generasional (seperti CMS: Concurrent Mark Sweep), Java mendapatkan pangsa pasar yang luar biasa di sektor enterprise.

---

## 5. Menangani Heap Berkapasitas Besar: Kebangkitan G1GC (Garbage-First GC)

Seiring dengan turunnya harga memori dan memori server menjadi semakin besar dari beberapa GB menjadi puluhan atau ratusan GB, arsitektur GC Generasional konvensional menghadapi dinding baru.
Ketika Full GC terjadi di heap berukuran puluhan GB, bahkan dengan menggunakan GC konkuren (paralel) seperti CMS, penyelesaian fragmentasi (kompaksi) akan menyebabkan STW selama beberapa detik.

Untuk mengatasi ini, **G1GC (Garbage-First GC)** diadopsi sebagai GC default di Java 9.

### Arsitektur Berbasis Region

Karakteristik terbesar G1GC adalah ia berhenti membagi memori secara fisik ke dalam area memori berkelanjutan yang besar seperti "area Young" dan "area Old" tradisional.
Sebaliknya, seluruh heap dibagi menjadi ribuan area kecil (biasanya 1MB hingga 32MB) seperti kotak di papan catur, yang disebut "Region".

Setiap region secara dinamis mengasumsikan peran sebagai Eden, Survivor, atau Old.

### Makna "Garbage-First" dan Model Prediksi

Nama "Garbage-First" (Sampah Pertama) dari G1GC berasal dari strategi reklamasinya.
Melalui proses concurrent marking (proses penandaan yang berjalan secara paralel dengan eksekusi aplikasi), G1GC selalu menghitung "berapa banyak objek sampah yang terkandung (seberapa sedikit objek yang bertahan)" di setiap region.

Selama GC, daripada mengkompaksi seluruh heap sekaligus, G1GC secara aktif **"memprioritaskan reklamasi dari region yang paling banyak mengandung sampah dan paling efisien (objek yang bertahan paling sedikit)"**.

Lebih lanjut, G1GC memiliki fitur soft real-time yang mencoba mematuhi "target waktu henti (misalnya, 200 milidetik)" yang ditentukan pengguna. Berdasarkan data statistik dari GC masa lalu, ia secara heuristik menghitung "berapa banyak region yang dapat diklaim kembali (disalin) kali ini jika berada dalam waktu 200 milidetik" dan secara dinamis menentukan jumlah region yang akan direklamasi (CSet: Collection Set).

---



G1GC memungkinkan penetapan target jeda, tetapi tidak menjaminnya. Durasi sebenarnya bergantung pada faktor seperti root set, collection set, dan kondisi heap.

---

## 6. Puncak GC Modern: ZGC dan Shenandoah yang Membuka Dunia Skala Milidetik

G1GC meningkatkan pengumpulan pada heap besar dengan memilih region dan menyediakan target jeda, tetapi tidak menghapus jeda, dan durasinya tidak bertambah secara sederhana sebanding dengan ukuran heap. Jeda aktual bergantung pada pekerjaan GC, kumpulan root, dan beban aplikasi. ZGC dan Shenandoah dirancang untuk menjalankan lebih banyak pekerjaan secara konkuren agar jeda tetap singkat.

ZGC dan Shenandoah adalah GC berlatensi rendah yang menjalankan sebagian besar pekerjaannya secara konkuren dengan aplikasi. Panduan Oracle untuk JDK 24 menyatakan ZGC tidak menghentikan thread aplikasi lebih dari satu milidetik. Panduan Shenandoah dari OpenJDK menjelaskan bahwa jeda terutama dipengaruhi pemindaian dan pembaruan kumpulan root. Ini adalah karakteristik kinerja, bukan jaminan tenggat waktu real-time yang ketat.

### Relokasi konkuren (Concurrent Relocation)

Pada GC pemadat yang menghentikan aplikasi, pemindahan objek mengharuskan referensi diperbarui agar aplikasi tidak menggunakan alamat lama. Thread aplikasi dijeda selama pekerjaan ini; jika tidak, thread dapat mengakses objek melalui alamat sebelumnya.

ZGC dan Shenandoah menjalankan sebagian besar relokasi objek dan pembaruan referensi secara konkuren dengan aplikasi. Ini menjaga jeda tetap singkat, tetapi tidak menghilangkannya: jeda singkat masih dapat diperlukan untuk persiapan, pemindaian dan pembaruan root, serta koordinasi antarthread.

### Teknologi Inti ZGC: Colored Pointers dan Load Barrier

ZGC, yang dipimpin oleh Oracle, menggunakan teknologi revolusioner yang disebut **Colored Pointers** yang sepenuhnya memanfaatkan karakteristik arsitektur 64-bit. Mulai JDK 24, ZGC adalah GC generasional; mode non-generasionalnya dihapus (JEP 490).

Pada konfigurasi 64-bit yang didukung, skema colored pointer ZGC memakai 44 bit untuk alamat sehingga ruang alamat hingga 16 TB dapat digunakan. Rentang yang tersedia bergantung pada JVM dan platform. Diagram ini disederhanakan.

```
[ Unused ] [ Marked0 ] [ Marked1 ] [ Remapped ] [ Finalizable ] [   Object Address (44 bits)   ]
   ...          1           0           0              0        1010101010101010...
```

Saat referensi objek dimuat, kode JIT/kompiler menerapkan load barrier untuk memeriksa metadata pointer. Barrier memakai instruksi mesin; bukan instruksi assembly kecil yang disisipkan secara dinamis pada setiap pembacaan di kode sumber.

**Cara kerja Load Barrier:**
1. Utas aplikasi memuat (load) sebuah pointer.
2. Ia memeriksa "warna (metadata)" dari pointer tersebut.
3. Jika objek sedang "dipindahkan ke lokasi lain oleh GC (atau telah dipindahkan tetapi pointer masih menunjuk ke alamat lama)", maka load barrier akan melakukan intervensi.
4. Barrier membaca Forwarding Table (tabel penerusan) yang dikelola ZGC untuk memperoleh alamat baru yang benar.
5. Pointer itu sendiri diperbarui ke alamat baru (Self-Healing), lalu objek pada alamat baru dikembalikan kepada aplikasi.

Mekanisme pemulihan mandiri ini memungkinkan thread aplikasi mengakses objek yang benar saat thread GC memindahkan objek. Panduan Oracle menyatakan jeda ZGC tidak bergantung pada ukuran heap, tetapi itu tidak berarti jedanya sama untuk setiap ukuran; pemrosesan root dan beban kerja tetap berpengaruh. Panduan Shenandoah OpenJDK juga menyebut pemindaian dan pembaruan root sebagai penentu utama jeda.

### Teknologi Inti Shenandoah: Brooks Pointers

Shenandoah GC, yang dipimpin oleh Red Hat, juga mencapai concurrent relocation (relokasi konkuren) namun menggunakan pendekatan yang berbeda.

Shenandoah menempatkan sebuah forwarding pointer (pointer penerusan) yang disebut **Brooks Pointer** di depan area header seluruh objek.
Secara normal, pointer ini menunjuk pada "dirinya sendiri". Namun, saat GC mulai menyalin objek ke area baru, ia secara atomik memperbarui Brooks pointer objek lama agar menunjuk pada "alamat dari objek baru".

Setiap kali aplikasi membaca atau menulis pada sebuah objek, hal itu akan selalu dirutekan melalui Brooks pointer ini (Read Barrier / Write Barrier), sehingga memastikan akses secara transparan dialihkan ke objek baru meskipun saat objek tersebut sedang dipindahkan.

---

## Kesimpulan: Masa Depan Manajemen Memori

Perjalanan GC dimulai pada era pengelolaan manual yang kacau dengan `malloc/free` di C, lalu berlanjut melalui Mark and Sweep yang lahir bersama LISP dan GC generasional yang menopang aplikasi enterprise. Setelah G1GC mengatasi heap berukuran besar, ZGC dan Shenandoah hadir untuk mencapai latensi yang sangat rendah.

Sejarah garbage collection juga mencerminkan upaya mengelola kompleksitas perangkat lunak. GC modern memanfaatkan kemajuan perangkat keras dan algoritma untuk menjalankan sebagian besar pekerjaan secara konkuren dan menjaga jeda tetap singkat. Jeda singkat masih dapat terjadi untuk pemrosesan root dan koordinasi, sehingga tidak tepat menyebut GC modern sepenuhnya konkuren dan tanpa jeda.

Pendekatan lain seperti manajemen memori statis melalui "model kepemilikan waktu kompilasi (compile-time ownership model)" yang terlihat di bahasa Rust juga mendapatkan tempat, namun di dalam aplikasi berskala besar yang menangani grafik objek kompleks dan dinamis, pengumpulan sampah akan terus menjadi infrastruktur penting.
Tidak ada salahnya sesekali merenungkan algoritma GC yang bekerja diam-diam namun dengan keterampilan tingkat tinggi di balik layar, mengelola memori secara konstan.

---
*References: [McCarthy's 1960 Lisp paper](https://www-formal.stanford.edu/jmc/recursive/), [Go GC guide](https://go.dev/doc/gc-guide), [V8 GC article](https://v8.dev/blog/trash-talk), [Oracle JDK 24 ZGC guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [OpenJDK Shenandoah performance guidelines](https://wiki.openjdk.org/display/shenandoah/Main), [JEP 333](https://openjdk.org/jeps/333), [JEP 189](https://openjdk.org/jeps/189), [JEP 439](https://openjdk.org/jeps/439), and [JEP 490](https://openjdk.org/jeps/490).*

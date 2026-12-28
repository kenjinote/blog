---
title: "Arsitektur GPU Paralel Masif dan CUDA: SIMT, Warp, dan Tensor Core"
description: "Bagaimana SM, penjadwalan warp, Tensor Core, dan memori bersama mendukung komputasi paralel pada GPU."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# Arsitektur GPU Paralel Masif dan CUDA: SIMT, Warp, dan Tensor Core

Teknologi mendasar yang mendukung ilmu komputasi tingkat lanjut modern, kecerdasan buatan, pembelajaran mendalam (deep learning), dan grafik komputer definisi tinggi adalah GPU (Graphics Processing Unit). Dalam artikel ini, kita akan menggali lebih dalam aspek fisik dan perangkat keras dari arsitektur GPU dan CUDA (Compute Unified Device Architecture), platform komputasi paralel yang berjalan di atasnya. Bukan sekadar tata bahasa pemrograman, tetapi anatomi menyeluruh dari perangkat keras mengenai "mengapa dirancang seperti itu" dan "bagaimana ia mencapai throughput komputasi yang ekstrem" dari perspektif Streaming Multiprocessor (SM), model eksekusi SIMT, penjadwalan warp, tensor core, dan hierarki memori.

## Bab 1: Titik Percabangan Filosofi Desain CPU dan GPU

### 1.1 Mengejar Latensi Rendah vs Mengejar Throughput Tinggi
CPU dan GPU biasanya dirancang dengan keseimbangan yang berbeda antara latensi dan throughput. CPU cenderung memberikan kinerja per-thread yang kuat untuk pekerjaan umum, sedangkan GPU menargetkan throughput tinggi ketika banyak operasi dapat berjalan secara paralel. Ini adalah kecenderungan umum; rancangan sebenarnya bergantung pada arsitektur, produk, dan beban kerja.

CPU dapat menggunakan prediksi percabangan, eksekusi out-of-order, dan cache untuk mengurangi dampak dependensi serta waktu tunggu memori. Ukuran dan penerapan sumber daya ini berbeda antarproduk, dan keberadaannya saja tidak menjamin kinerja single-thread yang lebih tinggi untuk setiap tugas.

Secara historis, beban kerja grafis, termasuk penerapan operasi shading pada banyak elemen, turut mendorong perkembangan GPU. GPU modern juga memiliki cache dan logika kontrol. Sesuai tujuan desainnya, GPU menyeimbangkan sumber daya tersebut dengan sumber daya untuk eksekusi paralel; GPU tidak hanya terdiri dari unit aritmetika sederhana.
### 1.2 Rasio Alokasi Cache, Sirkuit Kontrol, dan ALU pada Area Die
Bagaimana mengalokasikan area terbatas (anggaran transistor) dari die silikon (chip semikonduktor) sangat menentukan perbedaan arsitektur di antara keduanya.

- **Alokasi area die CPU**: Luas untuk cache dan logika kontrol berbeda pada tiap CPU. Tidak ada dasar untuk menggeneralisasi bahwa bagian tersebut menempati lebih dari separuh setiap die CPU.
- **Alokasi area die GPU**: GPU mencurahkan banyak area untuk unit eksekusi paralel di dalam SM, tetapi juga memiliki cache dan logika kontrol. Proporsinya berbeda menurut produk dan generasi; jadi tidak tepat menyatakan bahwa sebagian besar die selalu berupa CUDA core. NVIDIA menjelaskan GPU sebagai gabungan SM, cache L2, dan DRAM berbandwidth tinggi ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPU tidak menyembunyikan latensi memori dengan menghindari cache. GPU memakai hierarki memori yang mencakup cache dan dapat mengeluarkan instruksi dari warp lain yang siap saat satu warp menunggu. Besarnya latensi yang tersembunyi bergantung pada warp siap yang aktif dan dependensi instruksi; occupancy saja tidak menentukan kinerja. Lihat [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Bab 2: Esensi Model Eksekusi SIMT

### 2.1 Perbedaan Antara SIMD dan SIMT
Sebagai klasifikasi pemrosesan paralel, ada Taksonomi Flynn (Flynn's taxonomy), dan model eksekusi GPU sering dibandingkan dengan SIMD (Single Instruction, Multiple Data). Instruksi ekstensi vektor CPU (seperti AVX) adalah SIMD murni, yang memproses beberapa data secara bersamaan dengan satu instruksi (misalnya, delapan bilangan floating-point 32-bit yang disimpan dalam register 256-bit). Dalam SIMD, sangat sulit untuk melakukan percabangan yang berbeda (if-else) untuk setiap elemen data. [panduan vektorisasi Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Di sisi lain, model eksekusi CUDA yang diusulkan oleh NVIDIA disebut **SIMT (Single Instruction, Multiple Threads)**. Dalam SIMT, beberapa "utas" independen membentuk sebuah grup (disebut "warp", yang akan dibahas nanti) dan berbagi serta mengeksekusi instruksi yang sama. Namun, tidak seperti SIMD, setiap utas dalam SIMT memiliki **status register independen dan penghitung alamat instruksi (pada model pemrograman)**. Hal ini memungkinkan programmer untuk menulis kode seolah-olah setiap utas beroperasi secara independen. Ini menjelaskan model pemrograman; detail eksekusi fisik dapat berbeda menurut arsitektur GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 "Warp" dalam Unit 32 Utas
GPU mengatur eksekusi dalam warp yang terdiri atas 32 utas. Penjadwal warp memilih warp yang siap dan mengeluarkan instruksi bersama untuk lane yang aktif. Setiap lane memproses datanya sendiri, sedangkan lebar eksekusi fisik dan tingkat konkurensi bergantung pada arsitektur.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Penalti Fisik dari Warp Divergence (Ketidaksesuaian Percabangan)

Dalam model SIMT CUDA, satu instruksi bersama diterbitkan kepada lane aktif dalam sebuah warp. Jika lane dalam warp mengambil jalur percabangan yang berbeda, instruksi pada setiap jalur yang diperlukan dijalankan dengan lane yang mengikuti jalur tersebut aktif dan lane lainnya tidak aktif. Compiler juga dapat mengubah percabangan bersyarat menjadi instruksi predikatif, sehingga urutan instruksi yang dihasilkan bergantung pada kode dan arsitektur.

Divergensi dapat mengurangi pemanfaatan lane atau menambah jumlah instruksi yang dijalankan. Dampaknya bergantung pada panjang jalur, thread yang berpartisipasi, dan instruksi yang dihasilkan; 32 kemungkinan jalur tidak selalu membuat seluruh kernel 32 kali lebih lambat. Ukur dampaknya melalui profiling sebelum melakukan optimasi. Lihat [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Bab 3: Anatomi Perangkat Keras Streaming Multiprocessor (SM)

GPU dikonfigurasi sebagai kumpulan dari banyak **Streaming Multiprocessor (SM)**. SM adalah mesin komputasi GPU yang sebenarnya. Dalam arsitektur terbaru (misalnya Hopper H100), lebih dari 100 SM disematkan pada satu die GPU. Dokumen arsitektur H100 NVIDIA mencantumkan 132 SM untuk H100 SXM5 dan 114 SM untuk H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Konfigurasi Pipeline Internal SM
Jumlah dan susunan subpartisi SM berbeda menurut arsitektur GPU. Penjadwal warp dan unit dispatch mengirim instruksi warp ke unit eksekusi.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Penjadwal Warp (Warp Scheduler)**: Memilih warp yang instruksi berikutnya siap dijalankan, lalu menerbitkan instruksi tersebut. Konteks eksekusi warp tetap berada di SM selama warp hidup, sehingga pergantian warp tidak memerlukan penyimpanan konteks ke memori. Memilih warp lain yang siap dapat membantu menyamarkan waktu tunggu, tetapi hasilnya bergantung pada warp yang siap dan dependensi instruksi, sehingga tidak dijamin ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Unit Dispatch (Dispatch Unit)**: Menerbitkan instruksi ke warp yang telah dijadwalkan.
- **CUDA Core (INT32 / FP32 / FP64 ALU)**: Unit yang melakukan operasi bilangan bulat aktual dan operasi floating-point.
- **Unit Load/Store (LD/ST Unit)**: Bertanggung jawab untuk membaca dari dan menulis ke memori.
- **Special Function Unit (SFU)**: Perangkat keras khusus yang dengan cepat menghitung fungsi transenden seperti sin, cos, exp, dan nilai kebalikan.

Rincian pipeline dan latensi instruksi bergantung pada arsitektur GPU serta jenis instruksi. NVIDIA menerbitkan throughput aritmetika menurut Compute Capability. Mengeluarkan instruksi dari warp lain yang siap dapat membantu menutupi latensi, tetapi tidak menjamin pipeline selalu penuh. Lihat [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 File Register Raksasa dan Register Pressure
Setiap SM memiliki file register untuk menyimpan nilai lokal utas. Kapasitasnya berbeda menurut arsitektur GPU dan merupakan sumber daya terbatas yang digunakan bersama oleh utas yang menetap di SM. Compiler menentukan penggunaan register per utas, yang memengaruhi jumlah blok dan warp yang dapat menetap secara bersamaan.

Konteks eksekusi warp, termasuk penghitung program dan register, tetap berada di SM selama warp tersebut hidup. Karena itu, perpindahan antarwarp tidak perlu menyimpan lalu memulihkan konteks tersebut ke memori. Penggunaan register yang lebih besar per utas dapat mengurangi jumlah warp yang dapat menetap secara bersamaan. Jika kebutuhan register melampaui alokasi yang tersedia, compiler dapat melakukan spill nilai ke memori lokal; lalu lintas memori tambahan ini dapat memengaruhi kinerja.
Di sini, “lokal” menjelaskan cakupan logis per utas, bukan lokasi fisik di dalam SM: memori lokal secara fisik berada di memori perangkat. Biaya aksesnya bergantung pada pola akses dan caching. Lihat [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Memori Bersama (Shared Memory) dan Konflik Bank
Shared memory adalah penyimpanan on-chip yang dikelola programmer untuk bertukar dan menggunakan kembali data di dalam blok utas (dan, pada konfigurasi yang didukung, di dalam kluster). Pada GPU yang mendukungnya, L1 dan shared memory menggunakan sumber daya cache data terpadu; kapasitas yang dapat dialokasikan dan pembagiannya bergantung pada arsitektur serta pengaturan kernel.

Struktur fisik memori bersama dibagi menjadi beberapa modul independen (biasanya 32) yang disebut **Bank Memori (Memory Banks)**. Alamat 32-bit yang berurutan akan di-interleave (dialokasikan) ke bank yang berbeda.

Jika akses warp dipetakan ke bank yang berbeda, akses dapat dilayani tanpa serialisasi akibat konflik bank. Namun, ini tidak berarti seluruh instruksi selesai dalam satu siklus; perilakunya bergantung pada lebar akses, bentuk permintaan, dan generasi GPU.
Jika beberapa utas mengakses alamat berbeda pada bank yang sama, akses akan diserialisasi dan terjadi konflik bank. Dampaknya bergantung pada permintaan dan pola akses; tingkat konflik bukan pengali tetap untuk seluruh waktu akses. Padding dapat mengurangi konflik pada pola tertentu seperti transpos matriks, tetapi manfaatnya perlu diperiksa berdasarkan pola akses sebenarnya dan hasil profiling.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Bab 4: Pipeline Operasi Perkalian-Penjumlahan Tensor Core

NVIDIA memperkenalkan Tensor Core bersama arsitektur Volta untuk mempercepat operasi perkalian matriks yang didukung. Generasi GPU berikutnya memperluas tipe data dan operasi yang didukung. Tensor Core digunakan pada banyak beban kerja AI dan deep learning, tetapi tidak semua beban kerja menggunakannya. Lihat [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 Implementasi Perangkat Keras dari Matrix Multiply-Accumulate (MMA)
Perkalian matriks (GEMM) merupakan komponen umum dalam beban kerja jaringan saraf, termasuk operasi pada matriks bobot dan aktivasi. Operasi matrix multiply-accumulate dapat ditulis sebagai $D = A \times B + C$, dengan dimensi A dan B yang kompatibel, C sebagai matriks akumulator, dan D sebagai hasilnya.

Tensor Core adalah perangkat keras khusus untuk mempercepat operasi matrix multiply-accumulate (MMA) dengan tipe data dan fragmen matriks yang didukung. Bentuk serta tipe data yang didukung bergantung pada arsitektur dan API. Dimensi tile tidak berarti operasi 4×4 atau 16×16 selesai dalam satu siklus. Lihat [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor Core menjalankan operasi MMA dengan perangkat keras paralel khusus, tetapi jumlah multiplier dan susunan adder berbeda menurut produk dan generasi. Akumulator MMA direpresentasikan sebagai fragmen register, sehingga tidak tepat menyatakan bahwa hasil antara tidak pernah ditulis ke register. Lihat [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 Rahasia Presisi Campuran (Mixed-Precision)
Format input, operasi MMA, dan kombinasi akumulator pada Tensor Core bergantung pada generasi GPU serta instruksi/API; dukungannya tidak sama pada semua GPU.
FP16 dan BF16 umum digunakan untuk pelatihan. BF16 memiliki eksponen 8-bit seperti FP32 dan mantisa yang lebih pendek, sehingga rentang dinamisnya lebih lebar daripada FP16, tetapi tidak menjamin hilangnya masalah vanishing gradient.
FP8, INT8, dan INT4 tersedia pada generasi serta instruksi tertentu. Presisi lebih rendah dapat mengurangi volume data dan meningkatkan throughput teoretis, tetapi akurasi dan kecepatan nyata bergantung pada kuantisasi/penskalaan, model, dan kernel. Sebagai contoh, Tensor Core Hopper mendukung input FP8 dengan akumulasi FP16 atau FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Bab 5: Hierarki Memori CUDA dan Teknik Optimasi

Kinerja komputasi yang tinggi juga memerlukan pasokan data yang efisien. Bandwidth atau latensi memori dapat menjadi hambatan pada sebagian beban kerja, tetapi sasaran optimasi bergantung pada beban tersebut. Gunakan profiling untuk menemukan bottleneck ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Format input, operasi MMA, dan kombinasi akumulator pada Tensor Core bergantung pada generasi GPU serta instruksi/API; dukungannya tidak sama pada semua GPU.
FP16 dan BF16 umum digunakan untuk pelatihan. BF16 memiliki eksponen 8-bit seperti FP32 dan mantisa yang lebih pendek, sehingga rentang dinamisnya lebih lebar daripada FP16, tetapi tidak menjamin hilangnya masalah vanishing gradient.
FP8, INT8, dan INT4 tersedia pada generasi serta instruksi tertentu. Presisi lebih rendah dapat mengurangi volume data dan meningkatkan throughput teoretis, tetapi akurasi dan kecepatan nyata bergantung pada kuantisasi/penskalaan, model, dan kernel. Sebagai contoh, Tensor Core Hopper mendukung input FP8 dengan akumulasi FP16 atau FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 Akses Coalescing ke Memori Global
Memori global adalah DRAM yang terpasang pada GPU, seperti HBM atau GDDR. Kapasitas, bandwidth, dan latensinya berbeda menurut produk dan kondisi akses; biaya aksesnya dapat lebih tinggi daripada memori on-chip.

Saat beberapa utas mengakses alamat yang berdekatan, coalescing merupakan optimasi penting yang dapat mengurangi transaksi memori. Penerapan dan manfaatnya bergantung pada pola akses dan hasil profiling.
Koalesensi akses memori global bergantung pada generasi GPU dan pola akses. Panduan NVIDIA saat ini menunjukkan bahwa pada Compute Capability 6.0 atau lebih baru, warp yang membaca 32 nilai 32-bit berurutan dari array selaras menggunakan empat transaksi 32-byte. Ketidakselarasan atau thread yang tidak aktif dapat mengubah jumlahnya; satu transaksi tidak dijamin. Lihat [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Jika akses warp tidak dapat dikoalesensikan, transaksi memori yang diperlukan bisa bertambah dan bandwidth efektif dapat turun. Dampaknya bergantung pada alignment, pola akses, dan generasi GPU; tidak ada rasio penurunan tetap.

### 5.2 Contoh Kode C++ CUDA: Optimasi Transpos Matriks dan Memori Bersama

Ini adalah contoh kernel transpose dengan memori bersama. Contoh ini mengasumsikan `TILE_DIM=32`, `BLOCK_ROWS=8`, dimensi blok `(32,8)`, dan dimensi grid `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; kode peluncuran host tidak disertakan. Contoh ini menunjukkan pengaturan akses di dalam tile, tetapi tidak menjamin peningkatan kinerja. Ukur pada ukuran matriks dan GPU target.

```cpp
// Kernel transpos matriks yang dioptimalkan menggunakan memori bersama
// Ditetapkan TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Pada pola transpose float 32-bit ini, lebar baris ditambah satu elemen untuk menghindari konflik bank saat pembacaan kolom
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Indeks global pada matriks masukan (untuk membaca)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Indeks global pada matriks keluaran (untuk menulis)
    // Tukar koordinat blok untuk menghitung indeks keluaran pada tile yang ditranspos.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Membaca dari memori global ke memori bersama (Akses Coalesced)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Utas membaca alamat yang berdekatan/berurutan
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Sinkronisasi penyelesaian pembacaan seluruh utas di dalam blok
    __syncthreads();

    // 2. Menulis dari memori bersama ke memori global (Akses Coalesced)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Membaca dari posisi yang telah ditransposisi dari memori bersama.
            // Ini berlaku untuk bentuk tile dan pola akses ini; pola lain belum tentu bebas dari konflik.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Ada 3 poin penting dalam kode ini:
**Pembacaan input**: Di setiap baris tile, lane `threadIdx.x` yang berdekatan membaca nilai float yang berdekatan. Tile tepi dapat memiliki lane nonaktif; jumlah transaksi juga bergantung pada alignment dan tata letak.
**Penulisan output**: Pertukaran koordinat blok membuat posisi output berdekatan sepanjang `threadIdx.x`. Lane tepi dapat nonaktif, dan jumlah transaksi sebenarnya bergantung antara lain pada alignment.
**Padding shared memory**: Stride baris `TILE_DIM+1` menghindari konflik bank pada pola transpose float 32-bit ini. Hal ini khusus untuk bentuk tile dan pemetaan bank tersebut, bukan jaminan bebas konflik untuk pola sembarang.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Hierarki Cache dan Memori Khusus
- **Kebijakan Cache L1/L2**: Operator cache PTX adalah petunjuk yang efeknya bergantung pada instruksi. `.cg` melewati L1 dan melakukan cache pada tingkat global (L2 dan di bawahnya), sedangkan `.cs` menandakan perlakuan streaming atau evict-first. Ini tidak berarti bahwa data yang dipakai sekali selalu melewati L2. Lihat [operator cache PTX ISA NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Memori Tekstur/Permukaan dan Memori Konstanta**: Pembacaan tekstur dan permukaan menggunakan cache tekstur yang dioptimalkan untuk lokalitas spasial 2D. Cache hit mengurangi kebutuhan bandwidth DRAM, tetapi tidak selalu mengurangi latensi pengambilan. Memori konstanta dapat melayani warp secara efisien ketika thread-threadnya membaca alamat yang sama; permintaan ke alamat berbeda akan dipecah dan dapat menurunkan throughput. Lihat [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Bab 6: Masa Depan GPU di Era Deep Learning

Bukan hanya peningkatan performa dari satu GPU tunggal, tetapi penskalaan keseluruhan sistem kini menjadi garda terdepan dari ilmu komputasi.

### 6.1 Interkoneksi Berkecepatan Ultra dengan NVLink dan NVSwitch
Bobot, aktivasi, dan KV cache LLM besar dapat melebihi memori satu GPU, bergantung pada model, presisi, ukuran batch, dan panjang konteks. Paralelisme model, seperti paralelisme tensor atau pipeline, merupakan salah satu cara membagi pekerjaan ke beberapa GPU. Volume komunikasi dan kebutuhan bandwidth bergantung pada strategi serta beban kerja; tidak semua konfigurasi memerlukan lalu lintas antar-GPU hingga terabyte per detik.
Sistem NVIDIA menggunakan NVLink dan NVSwitch untuk komunikasi antar-GPU. Sistem HGX dengan delapan GPU menyediakan komunikasi non-blocking; NVLink Switch System generasi H100 dijelaskan untuk klaster hingga 256 GPU H100. Ini adalah fabric interkoneksi, bukan satu GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Ekosistem Transformer Engine dan FP8
Transformer Engine menyediakan resep penskalaan untuk kuantisasi dan komputasi FP8, serta mendukung beban kerja FP8 yang menggunakan Tensor Core Hopper. Resepnya mencakup metode berdasarkan nilai tensor saat ini dan penskalaan tertunda berdasarkan riwayat nilai absolut maksimum (amax). Format yang didukung serta dampaknya terhadap akurasi dan kecepatan bergantung pada resep, model, dan perangkat keras. Karena itu, akurasi tidak dijamin dan hasilnya perlu dievaluasi pada beban kerja sebenarnya.

### 6.3 Hukum Penskalaan Kluster GPU dan Prospek Masa Depan
Hukum penskalaan yang diusulkan OpenAI menjelaskan hubungan empiris antara loss model bahasa, ukuran model, jumlah data, dan komputasi pelatihan. Hukum ini tidak menjamin bahwa penambahan parameter atau komputasi saja akan meningkatkan kemampuan tanpa batas. Kluster GPU menghubungkan banyak GPU terpisah dan mengoordinasikannya dengan perangkat lunak terdistribusi; kluster tidak benar-benar menjadi satu GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Interkoneksi optik dan co-packaged optics masih dikembangkan; adopsi serta waktunya bergantung pada desain produk dan sistem. HBM adalah DRAM yang terhubung ke GPU, sedangkan cache on-chip berada pada tingkat hierarki memori yang berbeda. Desain sebenarnya bervariasi menurut generasi produk dan beban kerja. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [co-packaged optics NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## [Analisis Tambahan] Analisis Matematis Penjadwalan dan Occupancy pada GPU

Teknologi mendasar yang mendukung ilmu komputasi tingkat lanjut modern, kecerdasan buatan, pembelajaran mendalam (deep learning), dan grafik komputer definisi tinggi adalah Prosesor Komputasi Grafis (Graphics Processing Unit). Dalam artikel ini, kita akan menggali lebih dalam aspek fisik dan perangkat keras dari arsitektur prosesor komputasi grafis dan CUDA (Compute Unified Device Architecture), platform komputasi paralel yang berjalan di atasnya. Bukan sekadar tata bahasa pemrograman, tetapi anatomi menyeluruh dari perangkat keras mengenai "mengapa dirancang seperti itu" dan "bagaimana ia mencapai throughput komputasi yang ekstrem" dari perspektif Streaming Multiprocessor (SM), model eksekusi SIMT, penjadwalan warp, tensor core, dan hierarki memori.

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

Jumlah warp yang dapat menetap dibatasi oleh sumber daya seperti register dan shared memory, serta batas arsitektur. Occupancy yang lebih tinggi tidak menjamin kinerja lebih tinggi; manfaatnya untuk menyamarkan latensi bergantung pada beban kerja. Evaluasi dengan pengukuran dan [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy).
## Suplemen Tambahan Bab 1: Titik Percabangan Filosofi Desain Prosesor Komputasi Tujuan Umum dan Prosesor Komputasi Grafis

### 1.1 Mengejar Latensi Rendah vs Mengejar Throughput Tinggi
CPU dan GPU biasanya dirancang dengan keseimbangan yang berbeda antara latensi dan throughput. CPU cenderung memberikan kinerja per-thread yang kuat untuk pekerjaan umum, sedangkan GPU menargetkan throughput tinggi ketika banyak operasi dapat berjalan secara paralel. Ini adalah kecenderungan umum; rancangan sebenarnya bergantung pada arsitektur, produk, dan beban kerja.

CPU dapat menggunakan prediksi percabangan, eksekusi out-of-order, dan cache untuk mengurangi dampak dependensi serta waktu tunggu memori. Ukuran dan penerapan sumber daya ini berbeda antarproduk, dan keberadaannya saja tidak menjamin kinerja single-thread yang lebih tinggi untuk setiap tugas.

Secara historis, beban kerja grafis, termasuk penerapan operasi shading pada banyak elemen, turut mendorong perkembangan GPU. GPU modern juga memiliki cache dan logika kontrol. Sesuai tujuan desainnya, GPU menyeimbangkan sumber daya tersebut dengan sumber daya untuk eksekusi paralel; GPU tidak hanya terdiri dari unit aritmetika sederhana.
### 1.2 Rasio Alokasi Cache, Sirkuit Kontrol, dan ALU pada Area Die
Bagaimana mengalokasikan area terbatas (anggaran transistor) dari die silikon (chip semikonduktor) sangat menentukan perbedaan arsitektur di antara keduanya.

- **Alokasi area die CPU**: Luas untuk cache dan logika kontrol berbeda pada tiap CPU. Tidak ada dasar untuk menggeneralisasi bahwa bagian tersebut menempati lebih dari separuh setiap die CPU.
- **Alokasi area die GPU**: GPU mencurahkan banyak area untuk unit eksekusi paralel di dalam SM, tetapi juga memiliki cache dan logika kontrol. Proporsinya berbeda menurut produk dan generasi; jadi tidak tepat menyatakan bahwa sebagian besar die selalu berupa CUDA core. NVIDIA menjelaskan GPU sebagai gabungan SM, cache L2, dan DRAM berbandwidth tinggi ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPU tidak menyembunyikan latensi memori dengan menghindari cache. GPU memakai hierarki memori yang mencakup cache dan dapat mengeluarkan instruksi dari warp lain yang siap saat satu warp menunggu. Besarnya latensi yang tersembunyi bergantung pada warp siap yang aktif dan dependensi instruksi; occupancy saja tidak menentukan kinerja. Lihat [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Suplemen Tambahan Bab 2: Esensi Model Eksekusi SIMT

### 2.1 Perbedaan Antara SIMD dan SIMT
Sebagai klasifikasi pemrosesan paralel, ada Taksonomi Flynn (Flynn's taxonomy), dan model eksekusi GPU sering dibandingkan dengan SIMD (Single Instruction, Multiple Data). Instruksi ekstensi vektor CPU (seperti AVX) adalah SIMD murni, yang memproses beberapa data secara bersamaan dengan satu instruksi (misalnya, delapan bilangan floating-point 32-bit yang disimpan dalam register 256-bit). Dalam SIMD, sangat sulit untuk melakukan percabangan yang berbeda (if-else) untuk setiap elemen data. [panduan vektorisasi Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Di sisi lain, model eksekusi CUDA yang diusulkan oleh NVIDIA disebut **SIMT (Single Instruction, Multiple Threads)**. Dalam SIMT, beberapa "utas" independen membentuk sebuah grup (disebut "warp", yang akan dibahas nanti) dan berbagi serta mengeksekusi instruksi yang sama. Namun, tidak seperti SIMD, setiap utas dalam SIMT memiliki **status register independen dan penghitung alamat instruksi (pada model pemrograman)**. Hal ini memungkinkan programmer untuk menulis kode seolah-olah setiap utas beroperasi secara independen. Ini menjelaskan model pemrograman; detail eksekusi fisik dapat berbeda menurut arsitektur GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 "Warp" dalam Unit 32 Utas
GPU mengatur eksekusi dalam warp yang terdiri atas 32 utas. Penjadwal warp memilih warp yang siap dan mengeluarkan instruksi bersama untuk lane yang aktif. Setiap lane memproses datanya sendiri, sedangkan lebar eksekusi fisik dan tingkat konkurensi bergantung pada arsitektur.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Penalti Fisik dari Warp Divergence (Ketidaksesuaian Percabangan)

Dalam model SIMT CUDA, satu instruksi bersama diterbitkan kepada lane aktif dalam sebuah warp. Jika lane dalam warp mengambil jalur percabangan yang berbeda, instruksi pada setiap jalur yang diperlukan dijalankan dengan lane yang mengikuti jalur tersebut aktif dan lane lainnya tidak aktif. Compiler juga dapat mengubah percabangan bersyarat menjadi instruksi predikatif, sehingga urutan instruksi yang dihasilkan bergantung pada kode dan arsitektur.

Divergensi dapat mengurangi pemanfaatan lane atau menambah jumlah instruksi yang dijalankan. Dampaknya bergantung pada panjang jalur, thread yang berpartisipasi, dan instruksi yang dihasilkan; 32 kemungkinan jalur tidak selalu membuat seluruh kernel 32 kali lebih lambat. Ukur dampaknya melalui profiling sebelum melakukan optimasi. Lihat [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Suplemen Tambahan Bab 3: Anatomi Perangkat Keras Streaming Multiprocessor (SM)

Prosesor komputasi grafis dikonfigurasi sebagai kumpulan dari banyak **Streaming Multiprocessor (SM)**. SM adalah mesin komputasi yang sebenarnya. Dalam arsitektur terbaru (misalnya Hopper H100), lebih dari 100 SM disematkan pada satu die prosesor komputasi grafis. Dokumen arsitektur H100 NVIDIA mencantumkan 132 SM untuk H100 SXM5 dan 114 SM untuk H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Konfigurasi Pipeline Internal SM
Jumlah dan susunan subpartisi SM berbeda menurut arsitektur GPU. Penjadwal warp dan unit dispatch mengirim instruksi warp ke unit eksekusi.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Penjadwal Warp (Warp Scheduler)**: Memilih warp yang instruksi berikutnya siap dijalankan, lalu menerbitkan instruksi tersebut. Konteks eksekusi warp tetap berada di SM selama warp hidup, sehingga pergantian warp tidak memerlukan penyimpanan konteks ke memori. Memilih warp lain yang siap dapat membantu menyamarkan waktu tunggu, tetapi hasilnya bergantung pada warp yang siap dan dependensi instruksi, sehingga tidak dijamin ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Unit Dispatch (Dispatch Unit)**: Menerbitkan instruksi ke warp yang telah dijadwalkan.
- **CUDA Core (INT32 / FP32 / FP64 ALU)**: Unit yang melakukan operasi bilangan bulat aktual dan operasi floating-point.
- **Unit Load/Store (LD/ST Unit)**: Bertanggung jawab untuk membaca dari dan menulis ke memori.
- **Special Function Unit (SFU)**: Perangkat keras khusus yang dengan cepat menghitung fungsi transenden seperti sin, cos, exp, dan nilai kebalikan.

Rincian pipeline dan latensi instruksi bergantung pada arsitektur GPU serta jenis instruksi. NVIDIA menerbitkan throughput aritmetika menurut Compute Capability. Mengeluarkan instruksi dari warp lain yang siap dapat membantu menutupi latensi, tetapi tidak menjamin pipeline selalu penuh. Lihat [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 File Register Raksasa dan Register Pressure
Setiap SM memiliki file register untuk menyimpan nilai lokal utas. Kapasitasnya berbeda menurut arsitektur GPU dan merupakan sumber daya terbatas yang digunakan bersama oleh utas yang menetap di SM. Compiler menentukan penggunaan register per utas, yang memengaruhi jumlah blok dan warp yang dapat menetap secara bersamaan.

Konteks eksekusi warp, termasuk penghitung program dan register, tetap berada di SM selama warp tersebut hidup. Karena itu, perpindahan antarwarp tidak perlu menyimpan lalu memulihkan konteks tersebut ke memori. Penggunaan register yang lebih besar per utas dapat mengurangi jumlah warp yang dapat menetap secara bersamaan. Jika kebutuhan register melampaui alokasi yang tersedia, compiler dapat melakukan spill nilai ke memori lokal; lalu lintas memori tambahan ini dapat memengaruhi kinerja.
Di sini, “lokal” menjelaskan cakupan logis per utas, bukan lokasi fisik di dalam SM: memori lokal secara fisik berada di memori perangkat. Biaya aksesnya bergantung pada pola akses dan caching. Lihat [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Memori Bersama (Shared Memory) dan Konflik Bank
Shared memory adalah penyimpanan on-chip yang dikelola programmer untuk bertukar dan menggunakan kembali data di dalam blok utas (dan, pada konfigurasi yang didukung, di dalam kluster). Pada GPU yang mendukungnya, L1 dan shared memory menggunakan sumber daya cache data terpadu; kapasitas yang dapat dialokasikan dan pembagiannya bergantung pada arsitektur serta pengaturan kernel.

Struktur fisik memori bersama dibagi menjadi beberapa modul independen (biasanya 32) yang disebut **Bank Memori (Memory Banks)**. Alamat 32-bit yang berurutan akan di-interleave (dialokasikan) ke bank yang berbeda.

Jika akses warp dipetakan ke bank yang berbeda, akses dapat dilayani tanpa serialisasi akibat konflik bank. Namun, ini tidak berarti seluruh instruksi selesai dalam satu siklus; perilakunya bergantung pada lebar akses, bentuk permintaan, dan generasi GPU.
Jika beberapa utas mengakses alamat berbeda pada bank yang sama, akses akan diserialisasi dan terjadi konflik bank. Dampaknya bergantung pada permintaan dan pola akses; tingkat konflik bukan pengali tetap untuk seluruh waktu akses. Padding dapat mengurangi konflik pada pola tertentu seperti transpos matriks, tetapi manfaatnya perlu diperiksa berdasarkan pola akses sebenarnya dan hasil profiling.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Suplemen Tambahan Bab 4: Pipeline Operasi Perkalian-Penjumlahan Tensor Core

NVIDIA memperkenalkan Tensor Core bersama arsitektur Volta untuk mempercepat operasi perkalian matriks yang didukung. Generasi GPU berikutnya memperluas tipe data dan operasi yang didukung. Tensor Core digunakan pada banyak beban kerja AI dan deep learning, tetapi tidak semua beban kerja menggunakannya. Lihat [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

api tidak semua beban kerja menggunakannya. Lihat [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
### 4.1 Implementasi Perangkat Keras dari Matrix Multiply-Accumulate (MMA)
Perkalian matriks (GEMM) merupakan komponen umum dalam beban kerja jaringan saraf, termasuk operasi pada matriks bobot dan aktivasi. Operasi matrix multiply-accumulate dapat ditulis sebagai $D = A \times B + C$, dengan dimensi A dan B yang kompatibel, C sebagai matriks akumulator, dan D sebagai hasilnya.

Tensor Core adalah perangkat keras khusus untuk mempercepat operasi matrix multiply-accumulate (MMA) dengan tipe data dan fragmen matriks yang didukung. Bentuk serta tipe data yang didukung bergantung pada arsitektur dan API. Dimensi tile tidak berarti operasi 4×4 atau 16×16 selesai dalam satu siklus. Lihat [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor Core menjalankan operasi MMA dengan perangkat keras paralel khusus, tetapi jumlah multiplier dan susunan adder berbeda menurut produk dan generasi. Akumulator MMA direpresentasikan sebagai fragmen register, sehingga tidak tepat menyatakan bahwa hasil antara tidak pernah ditulis ke register. Lihat [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 Rahasia Presisi Campuran (Mixed-Precision)
Format input, operasi MMA, dan kombinasi akumulator pada Tensor Core bergantung pada generasi GPU serta instruksi/API; dukungannya tidak sama pada semua GPU.
FP16 dan BF16 umum digunakan untuk pelatihan. BF16 memiliki eksponen 8-bit seperti FP32 dan mantisa yang lebih pendek, sehingga rentang dinamisnya lebih lebar daripada FP16, tetapi tidak menjamin hilangnya masalah vanishing gradient.
FP8, INT8, dan INT4 tersedia pada generasi serta instruksi tertentu. Presisi lebih rendah dapat mengurangi volume data dan meningkatkan throughput teoretis, tetapi akurasi dan kecepatan nyata bergantung pada kuantisasi/penskalaan, model, dan kernel. Sebagai contoh, Tensor Core Hopper mendukung input FP8 dengan akumulasi FP16 atau FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Suplemen Tambahan Bab 5: Hierarki Memori CUDA dan Teknik Optimasi

Kinerja komputasi yang tinggi juga memerlukan pasokan data yang efisien. Bandwidth atau latensi memori dapat menjadi hambatan pada sebagian beban kerja, tetapi sasaran optimasi bergantung pada beban tersebut. Gunakan profiling untuk menemukan bottleneck ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 Akses Coalescing ke Memori Global
Memori global adalah DRAM yang terpasang pada GPU, seperti HBM atau GDDR. Kapasitas, bandwidth, dan latensinya berbeda menurut produk dan kondisi akses; biaya aksesnya dapat lebih tinggi daripada memori on-chip.

Saat beberapa utas mengakses alamat yang berdekatan, coalescing merupakan optimasi penting yang dapat mengurangi transaksi memori. Penerapan dan manfaatnya bergantung pada pola akses dan hasil profiling.
Koalesensi akses memori global bergantung pada generasi GPU dan pola akses. Panduan NVIDIA saat ini menunjukkan bahwa pada Compute Capability 6.0 atau lebih baru, warp yang membaca 32 nilai 32-bit berurutan dari array selaras menggunakan empat transaksi 32-byte. Ketidakselarasan atau thread yang tidak aktif dapat mengubah jumlahnya; satu transaksi tidak dijamin. Lihat [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Jika akses warp tidak dapat dikoalesensikan, transaksi memori yang diperlukan bisa bertambah dan bandwidth efektif dapat turun. Dampaknya bergantung pada alignment, pola akses, dan generasi GPU; tidak ada rasio penurunan tetap.

### 5.2 Contoh Kode C++ CUDA: Optimasi Transpos Matriks dan Memori Bersama

Ini adalah contoh kernel transpose dengan memori bersama. Contoh ini mengasumsikan `TILE_DIM=32`, `BLOCK_ROWS=8`, dimensi blok `(32,8)`, dan dimensi grid `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; kode peluncuran host tidak disertakan. Contoh ini menunjukkan pengaturan akses di dalam tile, tetapi tidak menjamin peningkatan kinerja. Ukur pada ukuran matriks dan GPU target.

```cpp
// Kernel transpos matriks yang dioptimalkan menggunakan memori bersama
// Ditetapkan TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Pada pola transpose float 32-bit ini, lebar baris ditambah satu elemen untuk menghindari konflik bank saat pembacaan kolom
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Indeks global pada matriks masukan (untuk membaca)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Indeks global pada matriks keluaran (untuk menulis)
    // Tukar koordinat blok untuk menghitung indeks keluaran pada tile yang ditranspos.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Membaca dari memori global ke memori bersama (Akses Coalesced)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Utas membaca alamat yang berdekatan/berurutan
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Sinkronisasi penyelesaian pembacaan seluruh utas di dalam blok
    __syncthreads();

    // 2. Menulis dari memori bersama ke memori global (Akses Coalesced)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Membaca dari posisi yang telah ditransposisi dari memori bersama.
            // Ini berlaku untuk bentuk tile dan pola akses ini; pola lain belum tentu bebas dari konflik.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Ada 3 poin penting dalam kode ini:
**Pembacaan input**: Di setiap baris tile, lane `threadIdx.x` yang berdekatan membaca nilai float yang berdekatan. Tile tepi dapat memiliki lane nonaktif; jumlah transaksi juga bergantung pada alignment dan tata letak.
**Penulisan output**: Pertukaran koordinat blok membuat posisi output berdekatan sepanjang `threadIdx.x`. Lane tepi dapat nonaktif, dan jumlah transaksi sebenarnya bergantung antara lain pada alignment.
**Padding shared memory**: Stride baris `TILE_DIM+1` menghindari konflik bank pada pola transpose float 32-bit ini. Hal ini khusus untuk bentuk tile dan pemetaan bank tersebut, bukan jaminan bebas konflik untuk pola sembarang.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Hierarki Cache dan Memori Khusus
- **Kebijakan Cache L1/L2**: Operator cache PTX adalah petunjuk yang efeknya bergantung pada instruksi. `.cg` melewati L1 dan melakukan cache pada tingkat global (L2 dan di bawahnya), sedangkan `.cs` menandakan perlakuan streaming atau evict-first. Ini tidak berarti bahwa data yang dipakai sekali selalu melewati L2. Lihat [operator cache PTX ISA NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Memori Tekstur/Permukaan dan Memori Konstanta**: Pembacaan tekstur dan permukaan menggunakan cache tekstur yang dioptimalkan untuk lokalitas spasial 2D. Cache hit mengurangi kebutuhan bandwidth DRAM, tetapi tidak selalu mengurangi latensi pengambilan. Memori konstanta dapat melayani warp secara efisien ketika thread-threadnya membaca alamat yang sama; permintaan ke alamat berbeda akan dipecah dan dapat menurunkan throughput. Lihat [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Suplemen Tambahan Bab 6: Masa Depan Prosesor Komputasi Grafis di Era Deep Learning

Bukan hanya peningkatan performa dari satu prosesor komputasi grafis tunggal, tetapi penskalaan keseluruhan sistem kini menjadi garda terdepan dari ilmu komputasi.

### 6.1 Interkoneksi Berkecepatan Ultra dengan NVLink dan NVSwitch
Bobot, aktivasi, dan KV cache LLM besar dapat melebihi memori satu GPU, bergantung pada model, presisi, ukuran batch, dan panjang konteks. Paralelisme model, seperti paralelisme tensor atau pipeline, merupakan salah satu cara membagi pekerjaan ke beberapa GPU. Volume komunikasi dan kebutuhan bandwidth bergantung pada strategi serta beban kerja; tidak semua konfigurasi memerlukan lalu lintas antar-GPU hingga terabyte per detik.
Sistem NVIDIA menggunakan NVLink dan NVSwitch untuk komunikasi antar-GPU. Sistem HGX dengan delapan GPU menyediakan komunikasi non-blocking; NVLink Switch System generasi H100 dijelaskan untuk klaster hingga 256 GPU H100. Ini adalah fabric interkoneksi, bukan satu GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Ekosistem Transformer Engine dan FP8
Transformer Engine menyediakan resep penskalaan untuk kuantisasi dan komputasi FP8, serta mendukung beban kerja FP8 yang menggunakan Tensor Core Hopper. Resepnya mencakup metode berdasarkan nilai tensor saat ini dan penskalaan tertunda berdasarkan riwayat nilai absolut maksimum (amax). Format yang didukung serta dampaknya terhadap akurasi dan kecepatan bergantung pada resep, model, dan perangkat keras. Karena itu, akurasi tidak dijamin dan hasilnya perlu dievaluasi pada beban kerja sebenarnya.

### 6.3 Hukum Penskalaan Kluster Prosesor Komputasi Grafis dan Prospek Masa Depan
Hukum penskalaan yang diusulkan OpenAI menjelaskan hubungan empiris antara loss model bahasa, ukuran model, jumlah data, dan komputasi pelatihan. Hukum ini tidak menjamin bahwa penambahan parameter atau komputasi saja akan meningkatkan kemampuan tanpa batas. Kluster GPU menghubungkan banyak GPU terpisah dan mengoordinasikannya dengan perangkat lunak terdistribusi; kluster tidak benar-benar menjadi satu GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Interkoneksi optik dan co-packaged optics masih dikembangkan; adopsi serta waktunya bergantung pada desain produk dan sistem. HBM adalah DRAM yang terhubung ke GPU, sedangkan cache on-chip berada pada tingkat hierarki memori yang berbeda. Desain sebenarnya bervariasi menurut generasi produk dan beban kerja. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [co-packaged optics NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Daftar Istilah (Glossary)

- **SM (Streaming Multiprocessor)**: Unit eksekusi utama di dalam GPU. Unit ini menjadwalkan warp dan menyediakan pipeline eksekusi serta sumber daya seperti register dan shared memory; unit ini tidak setara satu banding satu dengan inti CPU.
- **SIMT (Single Instruction, Multiple Threads)**: Model eksekusi khas GPU di mana semua utas di dalam sebuah warp berbagi instruksi yang sama sambil melakukan perhitungan terhadap data yang independen.
- **Warp**: Sekumpulan 32 utas. Unit minimum penjadwalan dan penerbitan instruksi oleh perangkat keras.
- **Warp Divergence (Ketidaksesuaian Percabangan)**: Fenomena di mana utas di dalam sebuah warp memiliki kondisi percabangan yang berbeda, menyebabkan jalur eksekusi diserialisasi dan throughput menurun.
- **Tensor Core**: Unit eksekusi untuk mempercepat operasi matrix multiply-accumulate (MMA) yang didukung. Format data, bentuk matriks, dan kinerja yang didukung berbeda menurut generasi GPU dan API.
- **Coalesced Access**: Perangkat keras menggabungkan permintaan memori global yang berdekatan dari thread dalam warp untuk mengurangi jumlah transaksi. Ukuran dan jumlah transaksi bergantung pada generasi GPU, pola akses, dan alignment; hasilnya tidak selalu satu transaksi ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (Memori Bersama)**: Memori on-chip yang dikelola programmer untuk bertukar dan menggunakan kembali data di dalam blok utas (atau kluster pada konfigurasi yang didukung). Pembagian sumber dayanya dengan L1 bergantung pada arsitektur.
- **Bank Conflict (Konflik Bank)**: Pada memori bersama, penalti ketika beberapa utas mencoba mengakses alamat berbeda di bank yang sama pada saat bersamaan, yang menyebabkan akses diserialisasi.
- **Occupancy (Tingkat Hunian)**: Perbandingan jumlah warp yang menetap di SM selama kernel berjalan dengan jumlah maksimum yang didukung perangkat keras. Occupancy lebih tinggi dapat membantu menyamarkan latensi, tetapi tidak menentukan kinerja dengan sendirinya.
- **Register Spilling (Pelimpahan Register)**: Compiler menempatkan nilai lokal utas ke memori lokal ketika kebutuhan register atau batas sumber daya mengharuskannya. Lalu lintas memori tambahan dapat memengaruhi kinerja.

## Referensi dan Daftar Bacaan yang Disarankan

1. **NVIDIA CUDA C++ Programming Guide**: Referensi resmi untuk model eksekusi, memori, dan fitur pemrograman CUDA ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Materi resmi NVIDIA tentang SM Hopper, Tensor Core, FP8, dan Transformer Engine. Detailnya khusus untuk generasi dan produk tertentu ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Laporan riset yang mengkaji mikroarsitektur Volta melalui microbenchmark dan analisis instruksi. Temuannya berlaku untuk konfigurasi Volta yang diuji dan tidak dapat langsung digeneralisasi ke generasi berikutnya ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

Pengetahuan tentang arsitektur yang dijelaskan dalam artikel ini mungkin ada yang menjadi usang seiring dengan evolusi perangkat keras, namun prinsip-prinsip dasar fisik mengenai "memaksimalkan bandwidth, memanfaatkan paralelisme, dan menyembunyikan latensi" akan terus bertahan sebagai kebenaran universal dalam ilmu komputer.

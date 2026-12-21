---
title: "Sejarah NVIDIA: dari grafis 3D hingga jantung AI"
description: "Bagaimana produsen chip grafis menjadi penggerak revolusi AI modern"
slug: "history-of-nvidia"
date: "2026-09-23T01:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "business"
tags:
    - "nvidia"
    - "gpu"
    - "ai"
    - "history"
    - "jensen-huang"
---

Sulit menjalani sehari di industri teknologi tanpa mendengar nama NVIDIA. Dalam beberapa tahun terakhir, pesatnya penyebaran AI generatif seperti ChatGPT menjadikan prosesor NVIDIA bagian penting dari infrastruktur komputasi yang menopang AI. Perusahaan ini tumbuh menjadi salah satu perusahaan teknologi paling bernilai di dunia.

NVIDIA tidak bermula sebagai perusahaan AI. Awalnya, perusahaan mengembangkan chip untuk merender grafis 3D dengan lebih cepat dalam gim PC. Bagaimana produsen chip grafis berubah menjadi pemasok utama infrastruktur AI dunia? Artikel ini menelusuri perjalanan NVIDIA yang penuh gejolak dan inovasi sejak didirikan pada 1993.

## 1. Didirikan di Denny’s dan awal grafis 3D (1993–1999)

Kisah NVIDIA dimulai pada 1993 di sebuah bilik restoran Denny’s di San Jose, California. Jensen Huang, insinyur LSI Logic kelahiran Taiwan, bersama insinyur Sun Microsystems Chris Malachowsky dan Curtis Priem yakin bahwa grafis akan memimpin generasi komputasi berikutnya. Mereka mendirikan perusahaan berdasarkan keyakinan tersebut.

Saat itu, PC sedang beralih dari antarmuka berbasis teks ke antarmuka pengguna grafis (GUI), sedangkan gim 3D masih merupakan pasar ceruk. Produk pertama NVIDIA, chip multimedia NV1, gagal besar secara komersial. Chip ini memakai standar teknologi proprietari yang tidak kompatibel dengan DirectX, standar industri yang didorong Microsoft.

Di ambang kebangkrutan dan terpaksa memberhentikan pegawai, NVIDIA mengubah arah. Perusahaan memprioritaskan kompatibilitas dengan DirectX dan memilih siklus produk yang sangat cepat: menargetkan chip baru setiap enam bulan, kira-kira separuh waktu pengembangan pesaing. Strategi ini berhasil. RIVA 128, yang dirilis pada 1997, menjadi hit berkat performanya.

Pada 1999, NVIDIA meluncurkan GeForce 256 dan mendefinisikannya sebagai “GPU” (unit pemroses grafis) pertama di dunia. Chip tersebut menjalankan perhitungan grafis kompleks, termasuk transformasi dan pencahayaan (T&L), pada perangkat keras khusus, bukan membebankan tugas itu kepada CPU melalui perangkat lunak. Produk ini membantu mengubah gim PC dan mengangkat NVIDIA menjadi pemimpin industri.

## 2. Taruhan besar: CUDA dan komputasi serbaguna dengan GPU (2006)

Pada awal 2000-an, NVIDIA berkembang di tengah persaingan sengit dengan ATI, yang kemudian diakuisisi AMD, di pasar grafis. Namun CEO Jensen Huang sudah memikirkan lebih dari sekadar peningkatan grafis gim.

GPU dapat menjalankan ribuan inti komputasi kecil secara paralel dan memproses data dalam jumlah besar sekaligus. Huang dan tim bertanya apakah arsitektur ini dapat digunakan untuk komputasi ilmiah, simulasi cuaca, pemodelan keuangan, dan tugas lain selain menggambar piksel. Gagasan itu melahirkan CUDA (Compute Unified Device Architecture), platform pengembangan untuk komputasi serbaguna pada GPU, atau GPGPU.

Ketika CUDA diumumkan pada 2006, analis Wall Street dan investor melontarkan kritik keras. Dukungan CUDA memerlukan die chip yang lebih besar, meningkatkan biaya produksi dan menekan margin. Pada awalnya hampir tidak ada pengembang yang menulis program untuk platform ini. Selama beberapa tahun, harga saham NVIDIA lemah dan kritik mempertanyakan mengapa perusahaan menginvestasikan begitu banyak dana pada lingkungan perangkat lunak yang hampir tak digunakan.

Namun Huang tetap yakin bahwa kemampuan komputasi paralel GPU suatu hari akan mengubah dunia komputasi. NVIDIA terus berinvestasi pada CUDA dan pendidikan di universitas serta lembaga lainnya. Komitmen jangka panjang itu menjadi salah satu taruhan paling menentukan dalam sejarah perusahaan.

## 3. Terobosan deep learning: ImageNet dan AlexNet (2012)

Potensi CUDA mengejutkan dunia pada 2012. Dalam ImageNet, kompetisi internasional untuk mengukur akurasi pengenalan gambar, AlexNet menang dengan selisih besar. Model AI ini dikembangkan oleh tim yang dipimpin Geoffrey Hinton, profesor di University of Toronto.

AlexNet menonjol bukan hanya karena menggunakan deep learning, teknik yang terinspirasi jaringan saraf otak manusia, tetapi juga karena cara pelatihannya. Tim menggunakan dua GPU gim NVIDIA GeForce GTX 580 untuk memproses banyak parameter model selama beberapa hari.

Pelatihan deep learning memerlukan pengulangan operasi matriks dalam jumlah sangat besar secara paralel, jutaan bahkan miliaran kali. Tugas ini kurang cocok untuk CPU yang unggul dalam pemrosesan berurutan, tetapi sesuai dengan GPU yang dirancang untuk pemrosesan paralel. Hasil tersebut membuktikan bahwa GPU komersial NVIDIA dapat melatih model AI jauh lebih cepat dan murah dibanding komputasi berbulan-bulan dengan superkomputer.

Setelah titik balik yang kadang disebut “big bang AI” ini, peneliti di seluruh dunia mulai membeli GPU NVIDIA. Perusahaan segera memahami perubahan tersebut dan mengalihkan investasi serta sumber daya rekayasa dari grafis ke perangkat keras dan perangkat lunak AI.

## 4. Jantung AI: dominasi pusat data dan ekosistem yang sulit ditandingi

Riset AI keluar dari laboratorium universitas dan berubah menjadi perlombaan di antara perusahaan teknologi besar. Google, Amazon, Microsoft, [Meta](/id/p/history-of-meta-facebook/) (dahulu [Facebook](/id/p/history-of-meta-facebook/)), dan perusahaan lain mulai memasang puluhan ribu GPU NVIDIA di pusat data mereka untuk layanan cloud dan pengembangan AI internal.

Investasi jangka panjang NVIDIA di CUDA menjadi keunggulan utama. Perusahaan tidak hanya menjual chip, tetapi juga menyediakan pustaka yang dioptimalkan untuk deep learning, seperti cuDNN, secara gratis. CUDA menjadi standar de facto pengembangan AI.

Kerangka kerja AI utama seperti TensorFlow dan PyTorch dibangun agar dapat menggunakan CUDA. Terbentuklah ekosistem kuat dan hambatan ekonomi tinggi bagi pesaing di sekitar GPU NVIDIA dan CUDA. Bagi banyak tim, mengembangkan AI mutakhir tanpa kombinasi tersebut menjadi sulit.

NVIDIA juga meluncurkan arsitektur baru dengan Tensor Core khusus AI, termasuk Volta, Ampere, dan Hopper. A100 yang diumumkan pada 2020 dan H100 yang diumumkan pada 2022 menjadi komponen penting infrastruktur AI di pusat data seluruh dunia.

## 5. ChatGPT dan lonjakan menuju kapitalisasi pasar tertinggi (2022–sekarang)

Ketika OpenAI membuka ChatGPT untuk publik pada November 2022, AI memasuki babak baru: era AI generatif. Sistem ini mampu menghasilkan teks alami, menulis kode, dan melakukan penalaran logis, sehingga mengguncang berbagai industri.

GPU NVIDIA juga digunakan untuk melatih dan menjalankan [model bahasa besar](/id/p/large-language-models-llm-transformer-prompt-engineering/) yang mendasari ChatGPT dan sistem lainnya. Superkomputer Microsoft yang dibangun untuk OpenAI memuat puluhan ribu GPU NVIDIA. Ledakan AI generatif menjadikan akses ke chip ini persoalan daya saing dan strategi bagi perusahaan maupun negara. Elon Musk merangkum ketatnya persaingan dengan mengatakan bahwa GPU “lebih sulit didapat daripada narkoba”.

Pendapatan dan laba divisi pusat data NVIDIA kemudian tumbuh dengan laju yang jarang terlihat pada perusahaan sebesar itu. Pendapatan kuartalannya berlipat ganda dari tahun ke tahun dan kapitalisasi pasarnya menembus US$1 triliun pada 2023. Pada 2024, NVIDIA melampaui Apple dan Microsoft dan sempat menjadi perusahaan terbuka paling bernilai di dunia.

## 6. Evolusi berikutnya: perusahaan platform yang melampaui perangkat keras

Kini NVIDIA jauh lebih besar daripada produsen GPU. Perusahaan merancang CPU server Grace, menyediakan teknologi jaringan InfiniBand setelah mengakuisisi Mellanox, serta menjual sistem lengkap seperti DGX. NVIDIA telah menjadi perusahaan komputasi skala pusat data yang mengintegrasikan perangkat keras dan perangkat lunak untuk seluruh sistem.

NVIDIA juga mengembangkan bidang lain: Omniverse, platform kembaran digital untuk menyimulasikan lingkungan fisik dalam ruang virtual; NVIDIA DRIVE, platform komputasi yang digunakan produsen mobil untuk sistem mengemudi otonom; serta sistem AI khusus untuk penemuan obat dan pemodelan iklim.

Dalam pidato utama, Jensen Huang menyebut AI generatif sebagai revolusi industri baru dan NVIDIA sebagai penyedia “pabrik AI” yang menggerakkannya. Jika dahulu listrik menggerakkan pabrik, kini “kecerdasan” yang dihasilkan pusat data menjadi sumber kegiatan ekonomi baru.

## Kesimpulan: buah dari visi dan keyakinan

NVIDIA bermula dari perjuangan bertahan di pasar ceruk grafis 3D, di sebuah bilik Denny’s. Kesuksesan saat ini bukan hasil kebetulan.

Jensen Huang lebih awal dari banyak orang mempercayai potensi komputasi paralel dan terus berinvestasi besar pada CUDA meskipun dikritik pemegang saham. Saat deep learning berkembang, NVIDIA memahami pentingnya dan segera mengalihkan fokus perusahaan ke AI. Visi, ketekunan, dan kecepatan eksekusi Huang mengubah NVIDIA dari produsen chip gim di balik layar menjadi [jantung AI](/id/p/technology-deep-learning/).

Perubahan yang dibawa AI bagi masyarakat dan bisnis akan bergantung sebagian pada daya komputasi GPU serta platform perangkat lunak yang dibangun NVIDIA di sekelilingnya. Dunia menantikan masa depan yang akan dirancang pemimpin teknologi ini.

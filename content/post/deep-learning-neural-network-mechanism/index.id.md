---
title: "Cara Kerja Deep Learning: Pembelajaran dan Representasi Jaringan Saraf"
description: "Pengantar tentang cara jaringan saraf belajar, arsitektur utamanya, dan kaitannya dengan sumber daya komputasi—dari perceptron hingga Transformer."
date: 2026-10-02T02:39:59+09:00
lastmod: "2026-12-02T00:00:00+09:00"
slug: "deep-learning-neural-network-mechanism"
categories: ["technology", "ai"]
tags: ["tech", "deep-learning", "ai", "machine-learning"]
image: "eyecatch.jpg"
---

## Pengantar: Interpretasi Mekanistik tentang Kecerdasan

Otak manusia diperkirakan memiliki sekitar 86 miliar neuron. Jaringan saraf tiruan memang meminjam beberapa istilah dan gagasan dari biologi, tetapi bukan simulator yang mereproduksi sinyal listrik atau proses belajar otak. Deep learning modern mengoptimalkan fungsi berparameter untuk tugas yang ditentukan oleh data dan mempelajari representasi berguna yang memetakan masukan ke keluaran.

Artikel ini menjelaskan cara jaringan saraf mempelajari representasi dari data, mulai dari perceptron hingga model Transformer, serta membahas konteks historis, matematis, teknis, dan ekonominya.

## Bab 1: Latar Belakang Sejarah dan Fajar Jaringan Saraf Tiruan

### Kelahiran dan Keterbatasan Perceptron

Sejarah jaringan saraf tiruan kembali ke "perceptron" yang diusulkan oleh Frank Rosenblatt pada tahun 1957. Perceptron adalah pengklasifikasi linear yang sangat sederhana, yang memberikan bobot pada beberapa input, dan hanya "menembak" (output menjadi 1) jika jumlah totalnya melebihi ambang batas tertentu. Ini adalah model matematis pertama yang meniru perilaku neuron biologis, dan pada saat itu bahkan diharapkan bahwa ia akan "belajar sendiri, dan akhirnya akan berjalan, berbicara, serta mereplikasi diri".

Namun, perceptron satu lapis tidak dapat merepresentasikan masalah yang tidak terpisah secara linear, seperti XOR (exclusive OR). Dalam buku *Perceptrons* (1969), Minsky dan Papert menganalisis batasan semacam ini secara matematis. Mengaitkan kemunduran riset jaringan saraf hanya dengan buku tersebut terlalu menyederhanakan sejarah; pendanaan, kapasitas komputasi, dan faktor lain juga berpengaruh.

### Terobosan Backpropagation dan Multilayering

Salah satu metode penting untuk melatih jaringan berlapis banyak adalah backpropagation, yang menggunakan aturan rantai untuk menghitung gradien kesalahan secara terbalik. Gagasan terkait sudah ada sebelum 1980-an, tetapi Rumelhart, Hinton, Williams, dan rekan-rekannya menunjukkan manfaatnya untuk pembelajaran dan membantu memopulerkannya pada dekade itu. Jaringan dengan lapisan tersembunyi dapat merepresentasikan fungsi non-linear yang lebih kompleks daripada model satu lapis; penerapan deep learning juga bergantung pada kemajuan data, sumber daya komputasi, inisialisasi, dan optimisasi.

Dengan ini, jaringan tersebut memperoleh kemampuan representasi non-linear dan memungkinkan pengenalan pola yang kompleks. Namun, terhambat oleh keterbatasan kekuatan komputasi pada masa itu dan masalah gradien hilang (fenomena di mana sinyal pembelajaran melemah ketika lapisan semakin dalam), pembelajaran "mendalam (deep)" yang sebenarnya masih harus menunggu puluhan tahun lagi serta evolusi perangkat keras.

## Bab 2: Fondasi Matematis dan Fisik Deep Learning

### Pengenalan Fungsi Aktivasi dan Non-linearitas

Non-linearitas penting agar jaringan saraf dapat merepresentasikan hubungan yang kompleks. Banyak tugas yang melibatkan gambar, audio, atau bahasa sulit diklasifikasikan atau diprediksi dengan satu transformasi linear. Fungsi aktivasi di antara lapisan memberi jaringan kemampuan representasi non-linear.

Di masa lalu, fungsi sigmoid dan tanh adalah arus utama, tetapi mereka memiliki kelemahan yaitu mudah menyebabkan masalah gradien hilang. Dalam deep learning modern, ReLU (Rectified Linear Unit) dan variannya adalah yang paling banyak digunakan.

$$ f(x) = \max(0, x) $$

ReLU sederhana dihitung dan mempertahankan gradien untuk masukan positif; dibanding fungsi berbasis sigmoid, hal ini dapat membantu optimisasi jaringan yang dalam. Namun, ReLU tidak menghilangkan vanishing gradient atau masalah pelatihan lainnya.

### Fungsi Kerugian dan Gradient Descent: Eksplorasi Lanskap Energi

Pembelajaran model pada dasarnya adalah masalah optimisasi untuk menemukan parameter (bobot dan bias) yang meminimalkan "Fungsi Kerugian (Loss Function)". Dari sudut pandang fisika, hal ini dapat diibaratkan seperti sebuah bola yang menggelinding ke dasar lembah terendah (solusi optimal) di dalam "Lanskap Energi (Energy Landscape)" yang luas dan berdimensi tinggi.

Metode yang umum mencakup gradient descent serta variasi stokastik dan mini-batch-nya. Pengoptimal adaptif seperti Adam dan RMSprop juga banyak digunakan. Lanskap energi adalah analogi untuk membantu intuisi, tetapi pelatihan sebenarnya bukan sekadar bola yang menggelinding dan umumnya tidak menjamin optimum global.

### Representasi Data dan Hipotesis Manifold (Manifold Hypothesis)

Salah satu penjelasan tentang cara deep learning menangani data berdimensi tinggi seperti gambar dan bahasa adalah "Hipotesis Manifold". Hipotesis ini menyatakan bahwa, setidaknya untuk sebagian data nyata, pengamatan tidak tersebar merata di seluruh ruang berdimensi tinggi, tetapi terkonsentrasi di dekat struktur berdimensi lebih rendah. Ini bukan teorema yang berlaku untuk semua data; relevansinya bergantung pada bidang dan kumpulan datanya.

Dengan menumpuk lapisan, jaringan saraf mengubah representasi dan dapat mempelajari fitur yang berguna bagi pengklasifikasi berikutnya. Menggambarkannya sebagai proses bertahap "mengurai" manifold adalah intuisi yang berguna, tetapi tidak menjamin setiap lapisan bekerja demikian atau representasi akhirnya selalu terpisah secara linear.

## Bab 3: Evolusi Arsitektur dan Cara Mengenali Dunia

Deep learning telah mengembangkan arsitektur khusus sesuai dengan sifat data yang ditanganinya.

### CNN (Convolutional Neural Network): Pengenalan Ruang

Yang membawa revolusi dalam pengenalan gambar adalah CNN. Terinspirasi oleh bidang reseptif lokal pada korteks visual biologis, model ini mengekstraksi fitur dari gambar dengan mengulangi "Lapisan Konvolusional (Convolutional Layer)" dan "Lapisan Pooling (Pooling Layer)".

```mermaid
graph TD
    A["Citra Input (Piksel)"] -->|"Konvolusi"| B["Deteksi Tepi / Kontur (Fitur Tingkat Rendah)"]
    B -->|"Konvolusi + Pooling"| C["Deteksi Tekstur / Bagian (Fitur Tingkat Menengah)"]
    C -->|"Konvolusi + Pooling"| D["Pengenalan Objek Keseluruhan (Fitur Tingkat Tinggi)"]
    D -->|"Fully Connected Layer"| E["Klasifikasi Kelas (Contoh: Kucing)"]
```

Konvolusi bersifat ekuivarian terhadap translasi: jika masukan bergeser, peta fiturnya ikut bergeser. Pooling, stride, dan augmentasi data dapat meningkatkan ketahanan terhadap perubahan posisi, tetapi CNN umumnya tidak menjamin objek akan dikenali dengan cara yang sama di setiap lokasi. Penurunan tingkat kesalahan AlexNet yang besar pada ImageNet Large Scale Visual Recognition Challenge 2012 turut menarik perhatian pada CNN dalam.

### RNN dan LSTM: Pengenalan Waktu

RNN (Recurrent Neural Network) dirancang untuk memproses data berurutan seperti audio dan teks, ketika urutan penting. RNN menyimpan informasi masa lalu dalam keadaan internal, tetapi gradien atau informasi sulit dipertahankan pada urutan panjang. LSTM (Long Short-Term Memory) dirancang untuk mengurangi masalah tersebut. Keadaan sel dan gerbangnya (lupa, masukan, dan keluaran) mengatur penyimpanan serta pembaruan informasi. LSTM tidak sepenuhnya mengatasi ketergantungan jangka panjang, tetapi berguna untuk terjemahan mesin, pengenalan suara, dan tugas lain.

### Transformer: Self-Attention dan Pemrosesan Konteks

Lalu pada tahun 2017, dunia berubah secara drastis melalui makalah "Attention Is All You Need" yang diterbitkan oleh para peneliti Google. Ini adalah kemunculan model Transformer.

Transformer menggunakan self-attention untuk menghitung langsung hubungan antara posisi-posisi dalam urutan. Encoder dalam makalah aslinya dapat menghitung antarposisi secara paralel dan merepresentasikan ketergantungan jarak jauh melalui jalur yang pendek. Sebaliknya, decoder autoregresif menutupi posisi masa depan dan menghasilkan token secara berurutan. Komputasi dan memori self-attention standar juga meningkat tajam seiring panjang urutan, sehingga masukan panjang memerlukan teknik tambahan. Ini tidak berarti model "memahami sepenuhnya" konteks seperti manusia.

Banyak model bahasa besar, termasuk seri GPT, serta beberapa sistem pembuat gambar menggunakan Transformer. Namun, tidak semua sistem AI mutakhir dibangun dengan arsitektur ini; struktur lain juga digunakan sesuai tugasnya.

## Bab 4: Fondasi Ekonomi dan Fisik yang Mendukung Deep Learning

### Hukum Penskalaan (Scaling Laws)

Hukum penskalaan menggambarkan hubungan yang mendekati hukum pangkat dan diamati, dalam kondisi serta rentang tertentu, antara ukuran model, data, komputasi pelatihan, dan loss. Ini tidak berarti kinerja meningkat secara eksponensial; kualitas data, metode pelatihan, biaya inferensi, dan komputasi yang tersedia juga membatasi hasilnya. Penelitian selanjutnya juga membahas pembagian anggaran komputasi tetap antara ukuran model dan data pelatihan. Penskalaan adalah salah satu arah riset penting, bukan pengganti perbaikan algoritma atau data.

### Arsitektur Komputer dan Fisika Tenaga Listrik

Deep learning mendapat manfaat dari perangkat keras untuk komputasi paralel, seperti GPU dan TPU, serta kemajuan memori, jaringan, dan format numerik yang efisien. Melatih dan menjalankan model besar dapat memerlukan banyak komputasi dan listrik, sehingga efisiensi juga penting. Komputer kuantum dan chip neuromorfik masih merupakan bidang riset, belum menjadi pengganti praktis yang mapan untuk deep learning serbaguna, dan peralihan ke teknologi tersebut bukan keharusan.

## Kesimpulan: AI dan Pemahaman Kita

Jaringan saraf yang bermula dari model matematis sederhana perceptron telah berkembang menjadi sistem yang memproses bahasa dan gambar serta digunakan di banyak bidang, termasuk riset ilmiah. Hal ini tidak membuktikan bahwa sistem tersebut memahami atau mencipta dengan cara yang sama seperti manusia. Deep learning adalah landasan teknis yang mempertemukan data, matematika, perangkat lunak, perangkat keras komputasi, dan sumber daya ekonomi.

Memahami cara sistem AI memproses masukan untuk menghasilkan prediksi atau keluaran membantu kita menilai kemampuan dan keterbatasannya. Ini juga menjadi titik awal untuk mempertimbangkan dengan cermat persamaan dan perbedaan antara sistem tersebut dan kecerdasan manusia.

## Referensi

- Azevedo et al., [Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain](https://doi.org/10.1371/journal.pbio.1000047) (2009)
- Rumelhart, Hinton, dan Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0) (1986)
- Glorot, Bordes, dan Bengio, [Deep Sparse Rectifier Neural Networks](https://proceedings.mlr.press/v15/glorot11a.html) (2011)
- Bengio, Courville, dan Vincent, [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) (2013)
- Hochreiter dan Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) (1997)
- Krizhevsky, Sutskever, dan Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html) (2012)
- Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)
- Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)

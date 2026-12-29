---
title: "Teknologi Rendering AR (Augmented Reality) dan VR (Virtual Reality)"
description: "Display dan pelacakan untuk mengelabui otak manusia."
slug: "augmented-reality-ar-virtual-reality-vr"
date: "2026-09-28T00:16:09+09:00"
categories: ["software-development", "graphics"]
tags: ["tech", "ar", "vr", "computer-graphics", "hardware"]
image: "eyecatch.jpg"
---

# Garis Depan Teknologi Rendering yang Mendukung Pengalaman Imersif

Augmented Reality (AR) dan Virtual Reality (VR) kini digunakan dalam industri, medis, hiburan, dan sejumlah kegiatan sehari-hari. Pengalaman imersif bergantung pada perangkat, perangkat lunak, konten, serta kondisi penggunaan; teknologi pelacakan dan visual yang baik membantu menghadirkan pengalaman yang meyakinkan, tetapi tidak dapat menjamin ilusi yang sempurna.

Dalam artikel ini, kita akan menggali lebih dalam dan membahas secara komprehensif mengenai mekanisme rendering yang menjadi inti dari teknologi pendukung AR dan VR, teknologi pengenalan ruang (spatial awareness), serta metode-metode terbaru untuk mengurangi beban komputasi.

## Mekanisme Penglihatan Stereoskopik Binokular (Stereo Rendering) pada VR

Salah satu faktor utama yang memungkinkan manusia mengenali objek dalam tiga dimensi adalah "disparitas binokular" (binocular disparity). Karena mata kanan dan mata kiri terpisah sejauh beberapa sentimeter, masing-masing mata melihat dunia dari sudut pandang yang sedikit berbeda. Headset VR menciptakan disparitas binokular ini secara buatan untuk menghasilkan ilusi kedalaman ruang pada layar layar datar.

### Pipeline dari Stereo Rendering

Dalam stereo rendering, adegan yang sama menghasilkan tampilan terpisah untuk mata kiri dan kanan. Besarnya pekerjaan tambahan bergantung pada mesin dan adegan yang digunakan.

```mermaid
graph TD
    A["Persiapan Data Scene"] --> B["Pengaturan Kamera Mata Kiri"]
    A --> C["Pengaturan Kamera Mata Kanan"]
    B --> D["Rendering Pass Mata Kiri"]
    C --> E["Rendering Pass Mata Kanan"]
    D --> F["Koreksi Distorsi Lensa (Post-processing)"]
    E --> F
    F --> G["Output Display"]
```

Kedua tampilan dapat menambah biaya rendering, tetapi peningkatannya tidak selalu tepat dua kali lipat. API dan engine tertentu menyediakan Single Pass Stereo atau Multiview untuk berbagi sebagian pekerjaan, termasuk setup atau geometri. Proyeksi dan shading per mata tetap diperlukan, dan manfaatnya bergantung pada perangkat, API, engine, serta adegan.

## Pentingnya Latensi Motion-to-Photon dan Efek Mabuk VR (VR Sickness)

Salah satu metrik yang paling kritis dalam dunia VR adalah latensi "Motion-to-Photon". Istilah ini merujuk pada waktu jeda atau penundaan sejak pengguna menggerakkan kepalanya, hingga citra visual yang mencerminkan gerakan tersebut berhasil dipancarkan oleh layar sebagai partikel cahaya (Foton) dan masuk ke dalam mata pengguna.

### Mekanisme Mabuk VR (Simulator Sickness)

Ketika informasi visual tidak selaras dengan sinyal sistem vestibular, sebagian pengguna dapat mengalami mual atau pusing. Latensi motion-to-photon yang rendah umumnya diinginkan; angka sekitar 20 ms sering digunakan sebagai sasaran desain, bukan ambang universal yang berlaku sama bagi semua orang dan perangkat.

Sebagai upaya dan pendekatan untuk meminimalisir latensi ini, beberapa teknologi canggih berikut telah diterapkan secara luas:

- **Asynchronous Timewarp (ATW)**: Pada sistem yang mendukungnya, gambar yang telah dirender dapat diproyeksikan ulang berdasarkan estimasi rotasi kepala terbaru untuk mengurangi ketidakcocokan visual. Teknik ini tidak menghilangkan semua latensi dan dapat menimbulkan artefak.
- **Asynchronous Spacewarp (ASW)**: Beberapa sistem memperkirakan gerakan dan menyintesis frame perantara dari frame sebelumnya. Hasilnya dapat membantu menjaga kelancaran saat frame rate turun, tetapi gerakan sintetis dapat menimbulkan artefak dan tidak menjamin posisi kepala yang tepat.

## SLAM dan Pemetaan Lingkungan pada AR

Berbeda dengan VR yang merender dan menggambar sebuah dunia maya yang sepenuhnya buatan, AR (Augmented Reality) bekerja dengan cara menempatkan dan menumpuk informasi digital di atas dunia nyata. Untuk dapat melakukan hal ini dengan mulus, perangkat harus mampu secara presisi memahami "di mana posisi dirinya sendiri berada di dalam dunia nyata". Teknologi inti yang merealisasikan kemampuan ini disebut SLAM (Simultaneous Localization and Mapping).

### Prinsip Dasar SLAM

SLAM adalah teknologi yang memungkinkan sebuah sistem atau perangkat untuk bergerak menelusuri lingkungan yang belum dipetakan sebelumnya, seraya secara bersamaan melakukan estimasi posisi dirinya sendiri (Localization) sekaligus membangun peta lingkungan di sekitarnya (Mapping).

```mermaid
graph LR
    A["Input Sensor (Kamera, IMU, LiDAR)"] --> B["Ekstraksi Titik Fitur"]
    B --> C["Pencocokan & Pelacakan Titik Fitur"]
    C --> D["Estimasi Posisi Diri (Pose Estimation)"]
    D --> E["Pembaruan Peta Lingkungan"]
    E -- "Umpan Balik" --> B
```

Perangkat seperti ponsel pintar (menggunakan ARKit atau ARCore) serta kacamata pintar AR dapat memanfaatkan Visual-Inertial SLAM (VI-SLAM), yang menggabungkan citra kamera dengan data akselerasi dan kecepatan sudut dari IMU (Inertial Measurement Unit). Sensor fusion ini dapat membantu pelacakan, tetapi akurasi dan kecepatannya bergantung pada perangkat serta kondisi lingkungan. LiDAR menyediakan pengukuran kedalaman tambahan; kinerjanya dalam kondisi gelap atau pada permukaan polos bergantung pada sensor, jangkauan, material, dan perangkat lunak.

## Pelacakan Mata (Eye Tracking) dan Foveated Rendering

Resolusi layar yang lebih tinggi dapat menambah pekerjaan GPU, terutama karena lebih banyak piksel perlu diproses. Beban keseluruhan juga bergantung pada kompleksitas adegan dan shader. Foveated rendering dapat mengurangi sebagian pekerjaan pada area perifer, tetapi tidak menghapus biaya rendering beresolusi tinggi.

### Optimasi Melalui Pemanfaatan Karakteristik Visual Manusia

Pada mata manusia, fovea adalah area kecil di retina yang memberikan penglihatan paling tajam. Ukuran sudut dan karakteristik penglihatan bervariasi antarindividu; kisaran 1 hingga 2 derajat merupakan perkiraan, bukan batas yang persis sama bagi semua orang.

Foveated rendering memanfaatkan perbedaan ketajaman penglihatan: resolusi tinggi diberikan pada area yang dilihat, sementara detail area perifer dapat dikurangi. Implementasinya bisa tetap pada wilayah tertentu atau menyesuaikan pandangan melalui eye tracking; hasilnya bergantung pada sistem.

1. **Pelacakan Mata (Eye Tracking)**: Kamera inframerah pada headset dapat mengestimasi arah pandangan. Akurasi, latensi, dan laju pembaruannya berbeda menurut perangkat, kalibrasi, serta kondisi penggunaan; ketepatan dalam orde milidetik bukan jaminan umum.
2. **Variable Rate Shading (VRS)**: Pada perangkat keras dan API yang mendukungnya, VRS memungkinkan shader dihitung dengan tingkat berbeda pada area berbeda. Data gaze dapat membantu menentukan zona pada foveated rendering yang bergantung pada pandangan, tetapi VRS tidak selalu memerlukan eye tracking.

Teknik ini dapat mengurangi beban GPU, tetapi besarnya penghematan bergantung pada perangkat dan aplikasi. Penurunan kualitas yang terlihat juga bergantung pada implementasi dan pengguna; penghematan lebih dari 50% tanpa perubahan visual bukan hasil yang terjamin.

## Kesimpulan

Teknologi rendering mendukung pengalaman AR dan VR melalui stereo rendering, pengelolaan latensi, pemetaan ruang dengan SLAM, serta teknik penghematan komputasi seperti eye tracking dan foveated rendering. Pengalaman imersif tetap bergantung pada layar, pelacakan gerak, konten, kenyamanan, dan karakteristik pengguna.

Neural rendering dan layar yang lebih ringan dapat memperluas kemungkinan penggunaan AR dan VR. Penerapannya dalam kegiatan sehari-hari akan bergantung pada kematangan teknologi, biaya, kenyamanan, privasi, dan kebutuhan pengguna.

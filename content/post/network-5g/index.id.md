---
title: "Komunikasi Generasi Berikutnya: Mekanisme dan Fitur 5G - Masa Depan yang Diciptakan oleh 'Kecepatan Sangat Tinggi, Latensi Sangat Rendah, dan Koneksi Simultan Masif'"
description: "Sistem komunikasi seluler generasi ke-5 (5G) tidak hanya diharapkan untuk ponsel pintar, tetapi juga sebagai infrastruktur untuk mengemudi otonom dan telemedis. Kami menjelaskan teknologi dasar yang mewujudkannya, seperti gelombang milimeter, beamforming, dan edge computing."
slug: "network-5g"
date: "2026-09-23T10:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "network"
    - "5g"
    - "mobile"
    - "infrastructure"
---

## 1. Tiga Skenario Penggunaan IMT-2020

"**5G (komunikasi seluler generasi kelima)**" hadir setelah 4G/LTE. Selain menghadirkan broadband seluler yang lebih cepat, 5G dirancang untuk mendukung kebutuhan kinerja yang berbeda sesuai penggunaannya.

Persyaratan kinerja teknis [IMT-2020 dari ITU-R](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2020/Documents/S01-1_Requirements%20for%20IMT-2020_Rev.pdf) mencakup skenario penggunaan berikut. Angka-angka ini adalah target atau persyaratan dalam kondisi pengujian tertentu, bukan hasil yang akan selalu dialami setiap pengguna.

1. **Mobile broadband yang ditingkatkan (eMBB)**: Salah satu persyaratan laju puncak adalah 20 Gbit/s untuk downlink. Kecepatan nyata bergantung pada pita frekuensi, bandwidth, kondisi radio, perangkat, kepadatan trafik, dan faktor lain.
2. **Komunikasi ultraandal dan latensi rendah (URLLC)**: Dalam kondisi tertentu, terdapat persyaratan keandalan untuk mengirim paket Layer 2 berukuran 32 byte dalam 1 ms. Ini adalah target antarmuka radio, bukan jaminan waktu pulang-pergi 1 ms hingga aplikasi.
3. **Komunikasi mesin masif (mMTC)**: Salah satu target kepadatan koneksi adalah 1 juta perangkat per km². Ini tidak berarti semua perangkat dapat bertukar data berukuran besar secara bersamaan, dan tidak menjamin bebas macet di stadion.

## 2. Teknologi Inti yang Mewujudkan 5G

Skenario-skenario ini didukung oleh kombinasi spektrum radio, teknik antena, dan desain jaringan.

### ① Pita Frekuensi Tinggi "Gelombang Milimeter" dan "Sub6"
Bandwidth yang lebih lebar dapat mendukung laju data yang lebih tinggi. Bergantung pada alokasi spektrum setempat, 5G NR menggunakan pita di bawah 6 GHz (Sub-6) dan pita di atas 24 GHz, termasuk gelombang milimeter. Pita gelombang milimeter dapat menyediakan bandwidth lebar, tetapi umumnya lebih terpengaruh kehilangan propagasi dan penghalang dibanding Sub-6. Jangkauan dan cakupan dalam ruangan bergantung pada frekuensi, bahan bangunan, dan penerapan jaringan. Penggabungan pita bervariasi menurut wilayah, operator, dan desain jaringan.

### ② Beamforming dan Massive MIMO
**Beamforming** menyesuaikan sinyal dari beberapa elemen antena untuk memperkuat pengiriman atau penerimaan ke arah tertentu. Jika dipadukan dengan Massive MIMO, teknik ini dapat memperbaiki tautan radio dan mendukung multiplexing spasial, tetapi tidak menghilangkan pelemahan akibat jarak atau penghalang.

```mermaid
graph LR
    Antenna["Antena BTS (Massive MIMO)"] -->|"Memfokuskan dan menembakkan gelombang radio"| Smartphone1["Ponsel Pintar A"]
    Antenna -->|"Memfokuskan dan menembakkan gelombang radio"| Smartphone2["Ponsel Pintar B"]
```

BTS dapat mengoordinasikan beberapa antena untuk menyesuaikan arah sinyal yang dikirim atau diterima. Beamforming yang menyesuaikan lokasi perangkat dan kondisi radio dapat memperbaiki penerimaan, tetapi hasilnya bergantung pada penerapan, frekuensi, penghalang, dan interferensi. Massive MIMO juga digunakan pada 5G Sub-6, bukan hanya gelombang milimeter.

### ③ Multi-access edge computing (MEC)
**MEC** dapat menempatkan aplikasi atau sumber daya komputasi lebih dekat ke pengguna atau jaringan akses radio, sehingga beberapa rute ke jaringan inti atau cloud yang jauh dapat dipersingkat. Ini dapat mengurangi latensi, tetapi tidak menjamin latensi end-to-end sebesar 1 ms; akses radio, perutean, waktu pemrosesan, dan kepadatan trafik juga berpengaruh.

## 3. Contoh Kasus Penggunaan Masa Depan yang Diubah oleh 5G

5G dapat mendukung penggunaan industri maupun ponsel pintar; kesesuaiannya bergantung pada kebutuhan dan desain jaringan.

- **Kendaraan terhubung (V2X)**: Komunikasi antara kendaraan dan infrastruktur jalan dapat melengkapi informasi tentang lingkungan sekitar. Penggunaan untuk keselamatan memerlukan infrastruktur serta keandalan dan latensi yang memadai; teknologi ini tidak menggantikan sensor atau kendali keselamatan pada kendaraan.
- **Telemedis**: Koneksi stabil dengan latensi rendah dapat membantu telemedis dan pengoperasian jarak jauh. Operasi dengan bantuan robot juga memerlukan rekayasa keselamatan, redundansi, kesiapan operasional, dan persetujuan regulator.
- **Pabrik pintar**: 5G privat dapat menjadi salah satu pilihan untuk menghubungkan sensor dan peralatan industri. Kapasitas bergantung pada desain dan kondisi radio; optimasi AI memerlukan sistem terpisah dan bukan fungsi 5G itu sendiri.

## 4. Kesimpulan

5G adalah platform komunikasi seluler yang dirancang untuk skenario seperti eMBB, URLLC, dan mMTC. Fitur, pita frekuensi, dan cakupan yang tersedia berbeda menurut negara, operator, perangkat, dan penerapan. Aplikasi potensial juga perlu dinilai dari sisi keselamatan, biaya, dan kebutuhan operasional, bukan hanya kinerja radio.

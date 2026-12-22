---
title: "Fisika: Cara Kerja Laser - Emisi Terstimulasi, Inversi Populasi, dan Penguatan Cahaya"
description: "Pahami fisika kuantum laser: tiga proses radiasi Einstein, inversi populasi, resonator optik, persamaan laju, dan pulsa ultracepat femtodetik/attodetik."
slug: "physics-laser"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["laser", "optics", "quantum"]
---

# Fisika: Cara Kerja Laser - Emisi Terstimulasi, Inversi Populasi, dan Penguatan Cahaya

Laser digunakan di banyak bidang, termasuk komunikasi serat optik, pemindaian kode batang, kedokteran, pemrosesan material, dan LiDAR.

“LASER” merupakan singkatan dari “Light Amplification by Stimulated Emission of Radiation” (penguatan cahaya melalui emisi terstimulasi radiasi).

Artikel ini menjelaskan tiga bagian dasar kerja laser: emisi terstimulasi, inversi populasi, dan resonator optik.

## 1. Cahaya dan Atom: Absorpsi, Emisi Spontan, dan Emisi Terstimulasi

Dalam makalah tahun 1917, Albert Einstein membahas interaksi radiasi dengan materi dan memperkenalkan koefisien untuk absorpsi, emisi spontan, dan emisi terstimulasi ([makalah](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf)). Membedakan proses-proses ini penting untuk memahami laser.

### Absorpsi
Ketika atom berada pada keadaan energi yang lebih rendah ($E_1$), atom dapat menyerap cahaya dengan energi yang sesuai dengan selisih transisi $h\nu=E_2-E_1$ dan berpindah ke keadaan yang lebih tinggi ($E_2$). Di sini, $h$ adalah konstanta Planck dan $\nu$ adalah frekuensi cahaya.

### Emisi Spontan
Atom tereksitasi dapat berpindah secara probabilistik ke keadaan energi yang lebih rendah tanpa dirangsang oleh medan cahaya eksternal, sambil memancarkan cahaya dengan energi yang sesuai dengan selisih tingkat. Emisi ini tidak tersinkron fase dengan medan yang datang; distribusi arah dan polarisasinya bergantung pada transisi serta lingkungannya. Emisi spontan berperan dalam fluoresensi, tetapi cahaya Matahari adalah radiasi termal dari materi panas dan tidak dapat dijelaskan hanya sebagai emisi spontan dari atom yang terisolasi.

### Emisi Terstimulasi
Emisi terstimulasi merupakan proses utama dalam kerja laser. Ketika cahaya yang sesuai dengan energi transisi $h\nu=E_2-E_1$ berinteraksi dengan atom dalam keadaan tereksitasi $E_2$, atom dapat berpindah ke keadaan yang lebih rendah $E_1$ sambil memancarkan cahaya. Dalam deskripsi kuantum, emisi ini menambah foton ke mode optik yang sama dengan medan pemicunya sehingga okupansi foton pada mode tersebut meningkat. Hubungan fase, arah rambat, dan polarisasi bergantung pada mode medan dan transisinya. Proses ini memungkinkan penguatan optik.

```mermaid
flowchart TD
    A["Atom dalam keadaan tereksitasi"] --> B["Cahaya datang dalam satu mode optik"]
    B --> C["Emisi terstimulasi menambahkan cahaya ke mode yang sama"]
    C --> D["Mode optik tersebut diperkuat"]
```

## 2. Inversi Populasi: Syarat untuk Penguatan Optik Bersih

Agar medium laser menghasilkan penguatan optik bersih, emisi terstimulasi harus melampaui absorpsi pada transisi yang digunakan. Dalam kesetimbangan termal, distribusi Boltzmann biasanya membuat tingkat energi yang lebih rendah memiliki populasi lebih besar sehingga absorpsi dominan. Pada model sederhana dua tingkat dengan degenerasi yang sama, inversi dinyatakan dengan populasi tingkat atas yang lebih besar daripada tingkat bawah, $N_2>N_1$. Pada laser nyata, degenerasi tingkat dan kekuatan transisi juga berpengaruh; syarat yang relevan adalah adanya penguatan bersih pada transisi laser.

### Eksitasi (pemompaan)
Untuk membentuk inversi, energi harus diberikan dari luar agar medium dijauhkan dari kesetimbangan termal. Proses ini disebut pemompaan. Metodenya meliputi pemompaan optik menggunakan lampu atau laser lain, pemompaan listrik melalui pelepasan muatan atau injeksi arus, serta pemompaan kimia yang memanfaatkan energi reaksi kimia.

### Sistem tiga tingkat dan empat tingkat
Laser rubi merupakan contoh umum sistem tiga tingkat. Atom dipompa dari keadaan dasar ke tingkat yang lebih tinggi, lalu dengan cepat relaksasi ke tingkat laser atas yang metastabil. Transisi laser mengembalikannya ke keadaan dasar. Karena tingkat laser bawah adalah keadaan dasar, sebagian besar atom perlu dipompa agar inversi tercapai.

Laser Nd:YAG merupakan contoh umum sistem empat tingkat. Atom yang dipompa relaksasi ke tingkat laser atas, lalu setelah transisi laser segera meninggalkan tingkat laser bawah menuju keadaan dasar. Karena tingkat laser bawah tetap berpopulasi rendah, inversi umumnya lebih mudah dicapai daripada pada sistem tiga tingkat. Laser helium-neon juga merupakan sistem multitingkat, tetapi melibatkan perpindahan energi melalui tumbukan dari helium tereksitasi ke neon; sistem ini tidak tepat dijelaskan sebagai pemompaan langsung neon yang sederhana.

Contoh diagram tingkat energi dapat dilihat pada [catatan kuliah optika laser dari University of Arizona](https://wp.optics.arizona.edu/opti544/wp-content/uploads/sites/54/2021/03/OPTI-544-Lecture-Posted-03222021.pdf).

## 3. Resonator Optik: Umpan Balik dan Osilasi Laser

Dengan inversi populasi, medium penguat dapat memperkuat mode optik tertentu. Osilasi yang berkelanjutan memerlukan umpan balik untuk mengembalikan cahaya ke medium penguat. Banyak laser menggunakan resonator optik yang dibentuk oleh dua cermin di sekitar medium, tetapi ada pula rancangan lain seperti resonator cincin. Satu cermin memantulkan sebagian besar cahaya; kopler keluaran meneruskan sebagian cahaya sesuai rancangan. Tidak ada persentase refleksi atau transmisi tetap yang berlaku untuk semua laser.

1. Pemompaan membentuk inversi populasi, sedangkan emisi spontan dan sumber lain menyediakan cahaya awal dalam mode resonator.
2. Cahaya yang merambat dalam mode yang didukung resonator diperkuat saat melewati medium penguat.
3. Resonator mengembalikan sebagian cahaya melalui medium. Osilasi dimulai ketika penguatan dalam satu putaran penuh dapat mengatasi rugi-rugi; sebagian cahaya lalu keluar melalui kopler keluaran.
4. Laser nyata memiliki lebar garis dan koherensi yang terbatas, bergantung pada resonator, medium penguat, rugi-rugi, dan derau. Laser dapat beroperasi kontinu atau berpulsa.

### Ambang Laser dan Persamaan Laju

Ambang laser adalah kondisi saat penguatan dalam satu putaran penuh resonator mengimbangi rugi-rugi. Perubahan populasi dan medan optik terhadap waktu biasanya dijelaskan dengan persamaan laju yang saling terkopel, termasuk populasi tingkat energi dan jumlah foton di dalam resonator. Sebagai contoh terbatas, model sederhana dua tingkat dengan degenerasi sama dapat memakai persamaan berikut untuk kerapatan populasi tingkat atas:

$$
\frac{dN_2}{dt}=R-\frac{N_2}{\tau}-B\rho(\nu)(N_2-N_1)
$$

Di sini, $N_2,N_1$ adalah kerapatan populasi tingkat, $R$ laju pemompaan per satuan volume, $\tau$ umur emisi spontan, $B$ koefisien Einstein untuk transisi terstimulasi, dan $\rho(\nu)$ kerapatan energi radiasi di sekitar frekuensi $\nu$. Persamaan tunggal ini hanya menggambarkan perubahan populasi tingkat atas. Perhitungan keluaran, proses penyalaan, atau osilasi relaksasi memerlukan model terkopel yang lebih lengkap, termasuk tingkat bawah, medan di dalam resonator, dan rugi-rugi resonator.

## 4. Karakteristik Umum Radiasi Laser

Osilasi laser terjadi karena penguatan optik melalui emisi terstimulasi dan umpan balik dari resonator optik. Sifat yang teramati bergantung pada medium penguat, resonator, dan kondisi operasi. Berikut ini adalah kecenderungan umum, bukan sifat ideal yang selalu tercapai sempurna pada setiap laser.

1. **Lebar spektrum yang sempit**: Banyak laser memiliki spektrum lebih sempit daripada sumber pita lebar karena resonator memilih frekuensi yang diperkuat. Lebar garis sebenarnya bergantung pada jenis laser dan kondisi operasinya; cahaya laser tidak benar-benar monokromatik.
2. **Direksionalitas**: Resonator mengutamakan cahaya yang merambat pada arah tertentu, sehingga keluaran laser biasanya berupa berkas yang relatif sempit. Berkas tetap menyebar pada sudut tertentu yang bergantung pada desain dan panjang gelombang.
3. **Koherensi**: Emisi terstimulasi memperkuat cahaya dalam mode optik yang mempertahankan hubungan fase dengan medan pemicunya. Pada laser nyata, korelasi fase terbatas dalam waktu dan jarak, serta dipengaruhi lebar garis dan derau.
4. **Intensitas tinggi**: Memfokuskan daya optik yang cukup ke titik kecil dapat menghasilkan intensitas tinggi. Besarnya bergantung pada daya keluaran, ukuran titik fokus, durasi pulsa, dan kondisi operasi lainnya; tidak semua laser memiliki intensitas yang sama.

Untuk pengantar tentang osilasi dan direksionalitas laser, lihat [OpenStax](https://openstax.org/books/university-physics-volume-3/pages/8-6-lasers) dan [Cambridge University Press](https://www.cambridge.org/core/books/abs/principles-of-photonics/laser-oscillation/EAE57C0DF25BCAC5FD21ECF4984F72C9).

## 5. Teknologi Terkini dan Prospek Masa Depan

Sistem laser menggunakan berbagai medium penguat dan arsitektur.

- **Laser semikonduktor (dioda laser)** berukuran ringkas dan banyak digunakan dalam komunikasi optik serta perangkat CD, DVD, dan Blu-ray.
- **Laser zat padat**, seperti Nd:YAG dan titanium-safir, menggunakan kristal atau kaca sebagai medium penguat. Bergantung pada rancangannya, laser ini digunakan untuk pemrosesan material, kedokteran, dan penelitian.
- **Laser serat** menggunakan serat optik yang didoping unsur tanah jarang sebagai medium penguat. Laser ini dapat menghasilkan daya rata-rata tinggi dan kualitas berkas yang baik, serta digunakan antara lain untuk pemrosesan material industri.

Penguncian mode menyelaraskan fase beberapa mode longitudinal di dalam resonator dan umum digunakan untuk menghasilkan pulsa ultra-pendek, terutama pada rentang femtodetik ($10^{-15}$ s). Pulsa attodetik ($10^{-18}$ s) dihasilkan dengan metode seperti pembangkitan harmonik tinggi; komponen harmonik yang koheren digabungkan untuk membentuk pulsa ultrasingkat. Nobel Fisika 2023 diberikan untuk metode eksperimental yang menghasilkan pulsa cahaya attodetik guna mempelajari dinamika elektron dalam materi ([Nobel Prize](https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2023-2.pdf)).

Contoh-contohnya dijelaskan oleh [Cambridge University Press tentang laser semikonduktor](https://www.cambridge.org/core/books/abs/lasers-and-electrooptics/semiconductor-lasers/EAA0554B0EF2F6C4607891E1A8FB8D95), [panduan keselamatan laser dari Boston University](https://www.bu.edu/research/files/2017/03/BU-BMC-Laser-Safety-Manual-Rev3-V3-2016-10-13-reformat-FINAL1.pdf), dan [Lawrence Livermore National Laboratory tentang laser serat](https://lmf.llnl.gov/science/expanding-photonics-frontiers/fiber-lasers).

## Kesimpulan

Pada 1917, teori kuantum radiasi Einstein membahas emisi terstimulasi, proses yang kemudian digunakan pada laser. Pada Mei 1960, Theodore Maiman dan rekan-rekannya mendemonstrasikan laser pertama yang berfungsi, dengan rubi sebagai medium penguat. Laser menggabungkan penguatan optik, inversi populasi, dan umpan balik; sifatnya bergantung pada desain. Kini laser digunakan dalam komunikasi, pengukuran, penelitian, manufaktur, dan kedokteran ([makalah Einstein tahun 1917](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf); [sejarah laser pertama dari HRL Laboratories](https://www.hrl.com/lasers/lsr_laser.html)).

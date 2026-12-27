---
title: "Kode yang Membawa Umat Manusia ke Bulan: Margaret Hamilton dan Rekayasa Perangkat Lunak Apollo 11"
date: "2026-09-24T19:44:38+09:00"
description: "Pada tahun 1969, Apollo 11 berhasil melakukan pendaratan di bulan pertama bagi umat manusia. Di balik itu, terdapat perangkat lunak tangguh yang dikembangkan oleh Margaret Hamilton dan timnya. Kami akan membahas secara mendalam pencapaiannya yang meletakkan dasar bagi rekayasa perangkat lunak modern, serta gambaran umum kode sumber Apollo Guidance Computer (AGC)."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. Pendahuluan: Tantangan yang Belum Pernah Terjadi Sebelumnya untuk Mendarat di Bulan

Pada 20 Juli 1969 waktu musim panas Timur AS, wahana lunar Apollo 11 mendarat di Laut Ketenangan dan Komandan Neil Armstrong melangkah pertama kali ke permukaan Bulan. [Catatan misi NASA](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html) mendokumentasikan pendaratan dan kegiatan di permukaan.

Apollo Guidance Computer (AGC) memandu modul lunar dan modul komando serta menggunakan sirkuit terpadu, teknologi yang saat itu masih relatif baru. Margaret Hamilton memimpin pengembangan perangkat lunak penerbangan di Instrumentation Laboratory MIT; pekerjaan itu dilakukan oleh tim yang mencakup dirinya dan rekan-rekannya. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [Sejarah komputasi NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Artikel ini membahas AGC, perangkat lunak penerbangannya, serta pekerjaan Hamilton bersama rekan-rekannya. Hamilton memperjuangkan pengakuan pengembangan perangkat lunak sebagai pekerjaan rekayasa, sementara tim Apollo mengembangkan praktik untuk melakukannya. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. Apa itu Apollo Guidance Computer (AGC)?

Sistem panduan, navigasi, dan kendali Apollo menggunakan data sensor dan sumber lain untuk menentukan posisi serta kecepatan wahana, lalu mengirim sinyal kendali ke sistem propulsi bila diperlukan. Stasiun bumi mengirim perintah dan data melalui radio serta menerima telemetri wahana. Untuk pemrosesan waktu nyata dan kendali onboard yang peka terhadap tenggat, AGC dipasang di modul komando maupun modul lunar. [NASA Apollo News Reference](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### Batasan Perangkat Keras dan Arsitektur Unik

AGC adalah salah satu komputer terawal yang secara luas mengadopsi sirkuit terpadu (IC). Spesifikasinya sangat minim jika dibandingkan dengan standar modern.

- **Frekuensi Clock**: 1,024 MHz (osilator utama: 2,048 MHz)
- **RAM (Erasable Memory)**: 2.048 word (setiap word 16 bit berisi 15 bit data dan 1 bit paritas ganjil; total sekitar 4 KiB)
- **ROM (Fixed Memory)**: 36,864 word (sekitar 72 kilobyte)
- **Berat**: Sekitar 32 kg
[spesifikasi AGC dan sejarah komputasi NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Dengan sumber daya yang terbatas ini, ia harus melakukan perhitungan orbit waktu nyata, kontrol pendorong, rendering tampilan, dan pemrosesan input dari astronot secara bersamaan.

### Core Rope Memory: Kode yang Dianyam Secara Fisik

Pekerja terampil di Raytheon memasang kabel dengan tangan. Peserta proyek AGC kemudian mengenang bahwa beberapa insinyur menyebut para pekerja perempuan “Little Old Ladies”. [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

Perangkat lunak untuk memori tetap harus diserahkan beberapa bulan sebelum misi agar rope dapat dibuat dan diuji. Mengubah modul yang sudah disegel sulit dan memerlukan pemasangan ulang kabel, meskipun kesalahan yang ditemukan sebelum produksi selesai masih dapat diperbaiki di pabrik. Karena itu, sulitnya mengubah rope mendorong verifikasi lebih awal, tetapi bukan jaminan harfiah bahwa perangkat lunak pasti sempurna. [Sejarah komputasi antariksa NASA](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. Margaret Hamilton dan rekayasa perangkat lunak

Hamilton belajar matematika di Earlham College dan meraih gelar sarjana pada 1958. Ia kemudian bekerja di MIT bersama Edward Lorenz mengembangkan perangkat lunak prakiraan cuaca, lalu bergabung dengan proyek SAGE di Lincoln Laboratory pada 1961. Ia masuk proyek Apollo sebagai programmer pada 1965 dan kemudian memimpin tim perangkat lunak penerbangan untuk misi berawak. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) dan [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### Hamilton dan pengakuan rekayasa perangkat lunak

Pada awal proyek Apollo, pengembangan perangkat lunak belum memperoleh kedudukan profesional yang sama dengan rekayasa perangkat keras. Hamilton kemudian menceritakan bahwa timnya mengembangkan metode dan alat untuk perangkat lunak penerbangan waktu nyata. Pengalaman itu mendasari tuntutannya agar pengembangan perangkat lunak diakui sebagai pekerjaan rekayasa. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Hamilton memperjuangkan pengakuan pengembangan perangkat lunak sebagai disiplin rekayasa. Ia menjelaskan bahwa ia mulai menggunakan istilah “software engineering” untuk membedakan pekerjaan ini dari rekayasa perangkat keras dan menuntut pengakuan yang setara. Metode dan alat untuk perangkat lunak penerbangan Apollo dikembangkan oleh tim yang lebih besar. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Sebuah foto terkenal memperlihatkan Hamilton berdiri di samping tumpukan cetakan perangkat lunak Apollo. Foto itu memberi gambaran tentang banyaknya dokumentasi dalam pengembangan perangkat lunak penerbangan.

***

## 4. Gambaran Umum Kode Sumber Apollo 11

Kode sumber program modul komando Comanche 055 dan program modul lunar Luminary 099 didigitalisasi melalui Virtual AGC dan MIT Museum, lalu tersedia di GitHub. Transkripsi ini memperlihatkan metode kerja dan solusi praktis para insinyur pada masa itu. [Repositori sumber AGC Apollo 11](https://github.com/chrislgarry/Apollo-11).

### Bahasa Assembly AGC dan Interpreter

Selain bahasa assembly, AGC menggunakan bahasa interpretif tingkat tinggi yang dikembangkan di MIT. Interpreter menjalankan instruksinya melalui rangkaian tautan subrutin dasar, sehingga operasi seperti perhitungan vektor dan matriks dapat ditulis secara ringkas. Cara ini menghemat ruang penyimpanan dibanding implementasi langsung dalam kode mesin, tetapi memerlukan waktu eksekusi lebih lama. [Sejarah komputasi NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Penjadwalan dengan Executive dan Waitlist

Executive dan Waitlist pada AGC mengatur jenis pekerjaan yang berbeda. Executive mengelola hingga tujuh job yang menunggu berdasarkan prioritas yang ditetapkan sebelumnya, lalu menjalankan job berprioritas tertinggi. Waitlist mengelola hingga enam task terjadwal dalam waktu dekat; ketika waktunya tiba, task akan menyela job yang kurang mendesak. [Memo teknis AGC tentang Executive/Waitlist](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### Penanganan Kesalahan dan Mekanisme Restart (Fungsi BAILOUT)

Saat terjadi beban berlebih, mekanisme restart menginisialisasi ulang komputer lalu memulai kembali program tertentu dari titik restart yang telah ditentukan dalam alur eksekusinya. Dengan demikian, pekerjaan penting dapat berlanjut tanpa memulai ulang tugas yang menyebabkan beban berlebih.

Sumber: [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Alarm Program Apollo 11: 1202 dan 1201

Saat penurunan akhir, AGC menampilkan alarm program 1202 lalu 1201. Keduanya menandakan Executive tidak dapat mengalokasikan area memori yang diperlukan.

### Penyebab Alarm

Sakelar mode radar rendezvous yang salah konfigurasi membuat AGC berulang kali menjadwalkan job untuk memproses data radar yang sebenarnya tidak tersedia. Ketika tidak ada core set yang tersisa, alarm 1202 muncul. Alarm 1201 menyusul saat permintaan area VAC tidak dapat dipenuhi. Alarm ini bukan pembacaan penggunaan CPU.

### Penanganan Restart dan Respons Awak

Pada setiap alarm, AGC melakukan reboot dan inisialisasi ulang, lalu melanjutkan program terpilih dari titik restart yang telah ditentukan. Job radar penyebab masalah tidak dijalankan kembali. Jack Garman, yang telah menyiapkan daftar kode alarm, mengenali 1202 dan menyarankan agar penurunan dilanjutkan; Steve Bales memberi keputusan “Go.” [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "Radar rendezvous"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "Logika restart"
    participant D as "Panduan dan tampilan awak"

    R->>A: "Setelan sakelar mengulang job data radar"
    A->>E: "Permintaan job memakai core set hingga habis"
    E->>A: "Core set kosong: alarm 1202"
    E->>A: "Permintaan VAC berikutnya tak mendapat ruang: alarm 1201"
    A->>S: "AGC reboot dan inisialisasi ulang"
    S->>D: "Lanjutkan program terpilih, jangan ulangi job radar penyebab"
    D->>A: "Lanjutkan panduan dan tampilan awak"
```

## 6. Pengaruh terhadap Pengembangan Perangkat Lunak Modern

Kode Apollo 11 meninggalkan lebih dari sekadar fakta bahwa kita telah pergi ke bulan.

### Pelopor Pemrosesan Asinkron dan Desain Fail-Safe

Dalam pengumuman NASA tahun 2003, perangkat lunak asinkron, penjadwalan prioritas, pengujian menyeluruh, dan keterlibatan manusia dalam pengambilan keputusan oleh tim Hamilton disebut sebagai dasar desain perangkat lunak andal modern. Contoh ini menunjukkan cara mengatur pekerjaan di bawah keterbatasan sumber daya, tetapi tidak membuktikan hubungan langsung dengan setiap sistem modern. [Pengumuman NASA](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### Reaksi Open Source dan Komunitas

Kode tersebut sudah tersedia secara daring sebelum repositori GitHub Chris Garry menarik perhatian lebih luas pada 2016. Berkasnya memuat nama dan komentar jenaka, seperti BURN_BABY_BURN dan sebuah kutipan Shakespeare. [FAQ Virtual AGC](https://www.ibiblio.org/apollo/faq.html) dan [repositori Apollo 11](https://github.com/chrislgarry/Apollo-11).

***

## 7. Kesimpulan: karya dan warisan Hamilton

Hamilton memimpin tim yang mengembangkan perangkat lunak penerbangan onboard Apollo dan memperjuangkan pengakuan pengembangan perangkat lunak sebagai pekerjaan rekayasa. Banyak insinyur dan peneliti berkontribusi pada metode Apollo dan perkembangan rekayasa perangkat lunak. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

Pada 2016, Presiden Barack Obama menganugerahkan Presidential Medal of Freedom kepadanya, penghargaan sipil tertinggi di Amerika Serikat. [Pengumuman Gedung Putih](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

AGC Apollo 11 memiliki 36.864 word memori tetap dan 2.048 word memori yang dapat dihapus. Sejarah perancangan dan pengujian perangkat lunak penerbangan di bawah batasan tersebut menunjukkan kerja sama Hamilton, rekan-rekannya, dan banyak pihak lain dalam mendukung operasi waktu nyata. [Spesifikasi AGC NASA](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)

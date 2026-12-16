---
title: "Keselamatan dan Cara Kerja Lift: Traksi, Pengereman, Kendali Grup, dan Kecepatan Tinggi"
description: "Dari demonstrasi perangkat keselamatan Otis pada 1854 hingga penyeimbang, proteksi kecepatan berlebih, kendali grup, serta tantangan lift berkecepatan tinggi."
date: 2026-10-12T00:00:00+09:00
image: "eyecatch.jpg"
slug: "elevator-safety-engineering-traction-control-skyscraper-guide"
categories:
  - "mechanical-engineering"
  - "urban-technology"
  - "control-systems"
tags:
  - "elevator"
  - "skyscraper"
  - "safety-engineering"
  - "traction-machine"
  - "control-engineering"
  - "fluid-dynamics"
math: true
---

## Pendahuluan: bagaimana lift mengelola risiko

Lift yang digunakan sehari-hari mengandalkan gabungan fungsi mekanis, elektris, dan kendali, disertai pemeriksaan serta perawatan berkala untuk mengelola risiko. Konstruksi dan ventilasi kabin bergantung pada peralatan dan instalasinya.

Sarana suspensi, rem mesin, deteksi kecepatan berlebih, rem pengaman, dan proteksi batas perjalanan memiliki fungsi yang berbeda. Tidak ada mesin yang dapat menjamin bebas dari kegagalan. Keselamatan bergantung pada desain, pemasangan, pemeriksaan, perawatan, dan aturan yang berlaku.

Perbandingan kecelakaan lift dengan moda transportasi lain memerlukan definisi, rentang waktu, wilayah hukum, dan data paparan yang konsisten. Artikel ini tidak menyajikan peringkat atau probabilitas tanpa dasar; fokusnya adalah fungsi dan batas perangkat proteksi.

Perangkat keselamatan membantu menjadikan lift penumpang layak digunakan, tetapi perkembangan gedung tinggi juga bergantung pada kemajuan struktur, pasokan energi, kendali, perlindungan kebakaran, dan regulasi. Bagian berikut mengulas lift traksi, penggerak berbasis gesekan, pengereman, proteksi kecepatan berlebih, kendali grup, serta tantangan operasi berkecepatan tinggi. Nilai dan konfigurasi berbeda menurut produk, gedung, dan wilayah hukum. Untuk keputusan desain atau keselamatan, rujuk dokumentasi produsen dan persyaratan setempat yang berlaku.

```mermaid
flowchart TD
    subgraph ElevatorStructure["Arsitektur mekanis dasar lift traksi"]
        direction TB
        MachineRoom["Ruang mesin atau bagian atas hoistway<br/>Motor sinkron magnet permanen (PMSM) dan rem"]
        TractionSheave["Puli traksi"]
        Governor["Governor (jika terpasang)"]
        MachineRoom --> TractionSheave
        MachineRoom -.-> Governor
        TractionSheave -->|Sarana suspensi (konfigurasi bervariasi)| Car["Rangka dan kabin penumpang<br/>Penggerak pintu"]
        TractionSheave -->|Sisi penyeimbang| CWT["Rangka penyeimbang<br/>Massa kabin ditambah sebagian beban nominal sesuai desain"]
        Governor -.->|Kabel atau mekanisme governor| SafetyGear["Rem pengaman<br/>Pengereman pada rel pemandu"]
        SafetyGear -.-> Car
        GuideRail["Rel pemandu"]
        Car --- GuideRail
        CWT --- GuideRail
        Buffer["Buffer dasar pit"]
        Car -.->|Jarak bebas batas bawah| Buffer
        CWT -.->|Jarak bebas batas bawah| Buffer
    end
```

---

## Bab 1: perangkat keselamatan Elisha Otis dan sejarah lift

### 1.1 Demonstrasi 1854 di Crystal Palace

Elisha Graves Otis merancang perangkat yang dimaksudkan untuk menghentikan platform angkat pada rel pemandunya jika tali pengerek gagal. Catatan Library of Congress dan Smithsonian menempatkan demonstrasi publik Otis pada pameran Crystal Palace di New York tahun 1854 ([Library of Congress](https://www.loc.gov/item/today-in-history/september-20/), [National Academies](https://www.nationalacademies.org/read/24906/chapter/19)). Pameran tersebut pertama kali dibuka pada 1853; tahun pembukaan itu perlu dibedakan dari tahun demonstrasi.

Kisah demonstrasi menyebut Otis berdiri di atas platform dan meminta tali pengereknya dipotong. Perangkat awalnya menggunakan perubahan tegangan tali untuk mengaktifkan mekanisme. Desain dan kondisi kerjanya berbeda dari governor dan rem pengaman modern.

### 1.2 Cara kerja perangkat keselamatan awal

Menurut National Academies, perangkat awal Otis menggunakan pegas daun yang ditekuk oleh tegangan tali pengerek. Ketika tegangan hilang, pegas kembali ke bentuk semula dan sepatu pada kedua ujungnya mengait ke takik pada rel pemandu. Mekanisme historis ini dirancang untuk platform angkat pada masanya, bukan gambaran semua sistem proteksi lift modern.

Lift modern menggabungkan perangkat dengan fungsi yang berbeda, seperti rem mesin, deteksi kecepatan berlebih, sirkuit keselamatan, rem pengaman, dan proteksi batas perjalanan. Susunan serta interaksinya bergantung pada produk dan aturan yang berlaku.

## Bab 2: mekanika lift traksi

Traksi banyak digunakan pada lift penumpang, terutama di gedung tinggi, meskipun sistem dan penerapannya beragam. Pada lift traksi, motor menggerakkan kabin dan penyeimbang melalui sarana suspensi yang melewati puli traksi. Penyeimbang mengurangi selisih beban gravitasi, tetapi penggerak tetap harus menangani ketidakseimbangan itu, percepatan, gesekan, dan beban sistem lainnya.

### 2.1 Penyeimbang dan keseimbangan beban

Sebagai analogi sederhana, bayangkan dua massa yang tergantung pada kedua sisi puli. Penyeimbang mengimbangi sebagian beban kabin sehingga mengurangi selisih gravitasi yang harus ditangani penggerak.

Massa penyeimbang $M_{\text{cwt}}$ tidak sama dengan massa kabin kosong $M_{\text{car}}$. Karena beban penumpang berubah-ubah, sebagian produsen memberi contoh penyeimbang berupa massa kabin ditambah sebagian beban nominal (sering kali sekitar 40–50%). Faktor keseimbangan ($\alpha$) ini bergantung pada produk dan bukan nilai universal:

$$M_{\text{cwt}} = M_{\text{car}} + \alpha \cdot Q \quad (\alpha \approx 0.40 \sim 0.50)$$

```
[Contoh sederhana keseimbangan beban pada sistem traksi]
1. Kabin kosong: penyeimbang dapat lebih berat.
2. Beban keseimbangan desain: massa kabin dan penyeimbang dapat sama dalam contoh sederhana ini.
3. Kabin terisi penuh: kabin dapat lebih berat.
```

Ukuran penyeimbang bergantung pada beban nominal dan desain produk. Rentang di atas adalah contoh, bukan aturan universal. Beban penggerak aktual juga bergantung pada jumlah penumpang, arah perjalanan, percepatan, massa tali, gesekan, dan peralatan bantu.

Penyeimbang mengurangi ketidakseimbangan gravitasi antara kabin dan penyeimbang, tetapi tidak menghilangkan beban motor. Daya yang dibutuhkan bergantung pada massa, kecepatan, percepatan, efisiensi, dan gesekan instalasi.

Bergantung pada beban dan arah perjalanan, penggerak dapat beroperasi secara regeneratif. Energi yang dipulihkan dapat digunakan di dalam instalasi atau dikembalikan melalui peralatan konversi daya. Ketersediaan dan dampak regenerasi bergantung pada peralatan dan sistem kelistrikan gedung.

### 2.2 Persamaan gesekan Euler dan puli traksi

Tali suspensi baja pada lift tidak dibaut ke puli penggerak; tali bertumpu pada alur di tepi puli. Gesekan antara tali dan puli meneruskan gerak tanpa selip pada kondisi operasi yang ditentukan.

Hubungan ini dijelaskan oleh **persamaan gesekan sabuk Euler**, yang juga disebut persamaan capstan. Untuk tali yang melilit puli dengan sudut kontak $\theta$ (dalam radian), batas ideal rasio tegangan sisi kencang ($T_1$) terhadap sisi kendur ($T_2$) sebelum mulai selip adalah:

$$\frac{T_1}{T_2} \le e^{\mu' \theta}$$

Di sini, $e$ adalah basis logaritma natural (sekitar 2,718), $\theta$ adalah sudut lilit, dan $\mu'$ adalah **koefisien gesekan semu atau efektif** yang memperhitungkan bentuk alur. Gesekan bergantung pada bahan permukaan, pelumasan, kondisi, dan geometri kontak; karena itu satu koefisien tidak berlaku untuk semua lift. Alur puli dirancang dengan mempertimbangkan traksi dan keausan.

```
[Contoh profil alur puli]
1. Alur membulat: tali bertumpu pada profil lengkung; kontak dan keausan bergantung pada bahan serta desain.
2. Alur undercut: bagian dasar dibuat lebih dalam agar tali menyentuh sisi-sisinya.
3. Alur V: efek baji bergantung pada geometri kontak dan desain.
```

Bentuk alur memengaruhi traksi, tetapi koefisien efektif dan batas rasio tegangan bergantung pada alur, tali atau sabuk, keausan, kontaminasi, sudut lilit, dan kondisi operasi. Nilai yang diizinkan harus mengikuti desain, sertifikasi, dan spesifikasi produsen. Persamaan ideal di atas saja tidak dapat memastikan instalasi bebas selip saat pengereman darurat.

### 2.3 Sarana suspensi dan faktor keselamatan

Lift penumpang menggunakan beberapa tali baja atau sarana suspensi lain yang disetujui, dipilih berdasarkan peralatan, beban, kecepatan, susunan, dan aturan yang berlaku. Jumlah tali tidak universal.

Faktor keselamatan tali suspensi didefinisikan untuk kondisi pembebanan tertentu. Artinya bukan satu tali yang tersisa dijamin mampu menopang kabin terisi penuh dengan aman. Jumlah dan diameter minimum, faktor keselamatan, serta aturan inspeksi berbeda menurut wilayah hukum dan desain. Perancang dan petugas perawatan perlu mengikuti aturan yang berlaku dan instruksi produsen.

Beberapa elemen suspensi memberi redundansi, tetapi tidak membuat kegagalan serentak mustahil terjadi. Penyetara tegangan dan prosedur inspeksi juga berbeda antarinstalasi. Perangkat lain menangani kondisi seperti kecepatan berlebih, yang dibahas berikutnya.

---

## Bab 3: perangkat proteksi lift

Gerak kabin setelah kegagalan suspensi bergantung pada jenis kegagalan, desain sistem, dan kondisi perangkat proteksinya. Tidak ada satu perangkat atau kombinasi yang menjamin perlindungan terhadap semua skenario kegagalan.

```mermaid
flowchart TD
    subgraph SafetyCascade["Fungsi proteksi lift (konfigurasi bervariasi)"]
        Normal["Operasi normal"] -->|Kondisi abnormal terdeteksi| Abnormal["Kecepatan atau kondisi tertentu terdeteksi"]
        Abnormal --> Monitor["Perangkat pemantau mendeteksi batas yang ditentukan"]
        Monitor --> Response["Kontrol atau sirkuit keselamatan memulai respons yang ditetapkan"]
        Response --> Brake{"Apakah rem mesin menghentikan kabin?"}
        Brake -->|Perlambatan normal| Stop["Berhenti terkendali"]
        Brake -->|Kondisi proteksi lain tercapai| Governor["Governor atau perangkat lain bekerja pada kondisi yang ditetapkan"]
        Governor --> Gear["Tali atau mekanisme mengaktifkan rem pengaman (bergantung desain)"]
        Gear --> Rail["Rem pengaman memberi gaya pengereman pada rel"]
        Rail --> Result["Hasil berhenti bergantung pada kecepatan, beban, dan peralatan"]
    end
```

### 3.1 Rem mesin dan perilaku saat listrik padam

Rem mekanis pada mesin membantu menghentikan dan menahan kabin. Banyak desain menggunakan pegas untuk memberi gaya pengereman dan listrik untuk melepas rem, tetapi susunan, kendali, dan kondisi operasinya bergantung pada produk dan aturan.

Rem yang bekerja saat listrik padam adalah salah satu pendekatan desain yang mengarah ke kondisi aman ketika terjadi kegagalan. Ini tidak berarti rem saja mampu menangani setiap gangguan, beban, atau kecepatan. Jarak henti dan kemampuan menahan bergantung pada desain peralatan, beban, dan kondisi perawatan.

### 3.2 Governor dan deteksi kecepatan berlebih

Governor memantau kecepatan kabin dan mengaktifkan sirkuit keselamatan atau rem pengaman ketika kondisi kecepatan berlebih yang ditentukan tercapai. Beberapa governor mekanis memakai tali atau mekanisme khusus yang terhubung dengan kabin.

Metode deteksi, kecepatan trip, dan urutan berhenti berbeda menurut peralatan dan aturan yang berlaku. Mekanisme sentrifugal mekanis dapat dipadukan dengan deteksi kecepatan berlebih elektris. Governor tidak mencegah setiap skenario jatuh atau kegagalan secara mandiri; perangkat ini bekerja bersama rem dan proteksi lain.

### 3.3 Rem pengaman

Ketika governor mendeteksi kecepatan berlebih yang ditentukan, tali atau mekanismenya dapat mengaktifkan rem pengaman pada kabin. Rem ini memberi gaya pengereman ke rel pemandu untuk memperlambat dan menghentikan kabin.

Jenis rem pengaman memiliki karakteristik kecepatan operasi dan perlambatan yang berbeda. Nama, batas kecepatan, dan kondisi pengujian bergantung pada aturan, wilayah hukum, dan produk. Pemilihan serta inspeksi harus mengikuti spesifikasi peralatan tersertifikasi dan persyaratan yang berlaku.

Kinerja berhenti dievaluasi dalam pengujian keselamatan tertentu, tetapi perangkat ini tidak menjamin penumpang bebas cedera. Jarak henti dan dampaknya pada penumpang bergantung pada kecepatan, beban, peralatan, dan kondisi perawatan.

### 3.4 Buffer dasar pit

Buffer pit disediakan untuk kondisi overtravel tertentu ketika kabin atau penyeimbang mencapai bagian bawah hoistway. Ini adalah perangkat proteksi batas perjalanan, bukan rem untuk berhenti normal atau jaminan bebas cedera. Tersedia desain pegas dan oli; pemilihannya bergantung pada peralatan, kecepatan nominal, instalasi, dan aturan yang berlaku.

Dalam neraca energi sederhana untuk buffer hidrolik, kerja yang diserap sepanjang langkah $S$ dapat ditulis:

$$E_k = \frac{1}{2} M v^2 = \int_0^S F_{\text{hydraulic}}(x) \, dx$$

Buffer menyerap energi sepanjang langkah yang ditentukan dalam kondisi uji tertentu. Keberadaannya tidak menjamin berhenti tanpa cedera; hasilnya bergantung pada kecepatan dan beban kabin, peralatan, serta instalasi.

---

## Bab 4: kendali grup dan pemilihan tujuan

Di gedung dengan beberapa lift, kendali grup membagikan panggilan ke kabin-kabin yang tersedia. Algoritma dan metode optimasinya berbeda menurut sistem.

```mermaid
flowchart LR
    subgraph ControlEvolution["Gambaran umum perkembangan kendali grup lift"]
        Gen1["Sistem awal<br/>Operator dan tombol kabin"] --> Gen2["Logika relai<br/>Sebagian memakai zona tetap"]
        Gen2 --> Gen3["Kendali berbasis mikroprosesor"]
        Gen3 --> Gen4["Sistem input tujuan"]
        Gen4 --> Gen5["Sistem terkini<br/>Kendali grup sesuai produk"]
    end
```

### 4.1 Contoh fungsi evaluasi untuk kendali grup

Pada gedung dengan beberapa kabin, panggilan dari lantai yang berbeda harus dibagikan. Penugasan yang sesuai bergantung pada posisi kabin saat ini, pola lalu lintas penumpang, dan tujuan sistem.

Penugasan sederhana ke kabin terdekat dapat membuat beberapa kabin berkumpul di satu area pada pola lalu lintas tertentu. Dampak dan cara menguranginya bergantung pada gedung dan kontrolernya.

Fungsi biaya multiobjektif sederhana berikut memberi contoh cara mempertimbangkan penugasan:

$$J(k) = w_1 T_{\text{wait}}(k) + w_2 T_{\text{ride}}(k) + w_3 P_{\text{long}}(k) + w_4 E_{\text{energy}}(k), \qquad k^* = \arg\min_k J(k)$$

Keterangan:
- $T_{\text{wait}}(k)$: perkiraan waktu tunggu jika kabin $k$ ditugaskan
- $T_{\text{ride}}(k)$: tambahan waktu perjalanan bagi penumpang yang sudah berada di kabin $k$
- $P_{\text{long}}(k)$: suku contoh untuk menggambarkan risiko waktu tunggu panjang
- $E_{\text{energy}}(k)$: energi yang terkait dengan perjalanan
- $w_1, w_2, w_3, w_4$: koefisien bobot yang dapat mencerminkan tujuan operasi dan kondisi lalu lintas

Fungsi ini hanya contoh skematis yang mempertimbangkan waktu tunggu, waktu perjalanan, risiko antrean panjang, dan energi. Fungsi tujuan, bobot, dan algoritma optimasi sebenarnya berbeda menurut produsen, instalasi, dan kondisi lalu lintas; penggunaan metode AI tertentu tidak dapat diasumsikan.

### 4.2 Sistem input tujuan

Sebagian gedung menggunakan sistem input tujuan. Penumpang memasukkan lantai tujuan sebelum naik, lalu pengendali dapat menugaskan penumpang dengan tujuan yang sama atau berdekatan ke kabin yang sama.

Dengan demikian, pengendali menerima informasi tujuan lebih awal dibanding sistem konvensional yang meminta penumpang memilih lantai setelah naik. Dampaknya pada waktu tunggu, waktu perjalanan, dan kapasitas angkut bergantung pada tinggi gedung, permintaan, jumlah kabin, konfigurasi sistem, dan metode perbandingan. Tidak ada persentase peningkatan universal yang dapat disimpulkan.

```mermaid
flowchart TD
    Passenger["Penumpang memasukkan tujuan"] --> Controller["Pengendali mempertimbangkan panggilan dan status kabin"]
    Controller --> Assignment["Sistem menetapkan kabin"]
    Assignment --> Board["Penumpang naik ke kabin yang ditetapkan"]
    Board --> Outcome["Jumlah berhenti dan waktu tunggu bergantung pada sistem serta lalu lintas"]
```

---

## Bab 5: tantangan teknis lift berkecepatan tinggi

Instalasi lift berkecepatan tinggi perlu memperhitungkan kecepatan, kapasitas angkut, kenyamanan, konfigurasi peralatan, dan kondisi operasi.

| Gedung (kota) | Tahun selesai | Kecepatan nominal maksimum | Kecepatan (km/jam) | Jarak tempuh vertikal |
| :--- | :--- | :--- | :--- | :--- |
| **Sunshine 60 (Tokyo)** | 1978 | 600 m/menit | 36,0 km/jam | Sekitar 240 m |
| **Yokohama Landmark Tower (Yokohama)** | 1993 | 750 m/menit | 45,0 km/jam | Sekitar 290 m |
| **Taipei 101 (Taipei)** | 2004 | 1.010 m/menit | 60,6 km/jam | Sekitar 382 m |
| **Shanghai Tower (Shanghai)** | 2016 | 1.230 m/menit | 73,8 km/jam | Sekitar 578 m |
| **Guangzhou CTF Finance Centre (Guangzhou)** | 2019 | 1.260 m/menit | 75,6 km/jam | Sekitar 500 m |

Tabel ini memuat contoh instalasi pada gedung dan kondisi yang berbeda. Pada 2019, Hitachi melaporkan bahwa lift yang dipasang di Guangzhou CTF Finance Centre memiliki kecepatan nominal 1.260 meter per menit (21 m/s atau 75,6 km/jam). Nilai ini berlaku untuk instalasi tertentu, bukan kecepatan operasi umum atau klaim rekor dunia terkini ([Hitachi](https://www.hitachi.com/en/press/articles/2019/09/0927/)).

### 5.1 Efek piston dan hambatan aerodinamis

Saat kabin bergerak cepat di dalam hoistway, udara di antara kabin dan dinding terdorong. Perubahan tekanan dan hambatan aerodinamis yang terjadi bergantung pada bentuk kabin dan hoistway, ventilasi, serta kecepatan. Fenomena ini juga disebut **efek piston**.

Bentuk sederhana untuk menyatakan gaya hambat aerodinamis adalah:

$$F_{\text{aero}} = \frac{1}{2} C_d \cdot \rho_{\text{air}} \cdot A_{\text{frontal}} \cdot v^2$$

Lift berkecepatan tinggi mengelola hambatan udara, kebisingan, dan getaran melalui desain kabin dan hoistway, ventilasi atau kendali tekanan, serta sistem pemandu. Tindakan khusus, termasuk penggunaan fairing, berbeda menurut produk; tidak semua lift cepat memakai susunan yang sama.

```mermaid
flowchart TD
    subgraph HighSpeed["Pertimbangan desain lift cepat (bergantung produk)"]
        Aero["Aerodinamika dan pengelolaan tekanan"]
        Shape["Bentuk kabin dan hoistway"]
        Vent["Ventilasi dan aliran udara"]
        Pressure["Kendali tekanan (jika tersedia)"]
        Vibration["Pengelolaan getaran"]
        Guide["Sistem pemandu atau roller (bergantung desain)"]
        Aero --- Shape
        Aero --- Vent
        Aero --- Pressure
        Vibration --- Guide
    end
```

### 5.2 Mengelola perubahan tekanan selama perjalanan cepat

Di gedung tinggi, perjalanan vertikal cepat dapat menimbulkan perbedaan tekanan antara kabin dan sekitarnya yang mungkin menyebabkan rasa tidak nyaman pada telinga. Besarnya perbedaan bergantung pada ketinggian, waktu perjalanan, ventilasi kabin, dan kerapatan kabin.

Sebagian lift cepat menggunakan kabin yang lebih rapat atau kendali tekanan untuk mengurangi ketidaknyamanan. Desain dan rentang kendalinya bergantung pada produk dan tidak menjamin gejala akan hilang sepenuhnya. Kepekaan terhadap perubahan tekanan juga berbeda pada setiap orang.

### 5.3 Mengurangi getaran

Pada kecepatan tinggi, kondisi rel, aliran udara di hoistway, dan struktur kabin dapat memengaruhi kenyamanan.

Sebagian lift cepat menggunakan sistem pemandu atau roller aktif untuk mengurangi getaran. Hasilnya bergantung pada keselarasan rel, aliran udara, struktur kabin, kecepatan, dan penyetelan. Anekdot seperti koin yang tetap berdiri tidak boleh dianggap sebagai jaminan kinerja umum.

---

## Bab 6: perkembangan saat ini dan konsep masa depan

Selain lift konvensional berbasis tali, konsep sistem tanpa tali dengan beberapa kabin juga dikembangkan.

### 6.1 Lift tanpa ruang mesin (MRL)

Pada instalasi tanpa ruang mesin (MRL), sebagian peralatan penggerak dan kendali ditempatkan di dalam atau dekat hoistway, bukan di ruang mesin terpisah. Tata letak, kapasitas, kecepatan, jarak tempuh, dan ruang bangunan yang diperlukan berbeda menurut produk dan instalasi. MRL tidak berarti semua peralatan di atap dihilangkan.

### 6.2 MULTI: konsep beberapa kabin tanpa tali

Pada sistem konvensional berbasis tali, operasi umumnya diatur dengan satu kabin per hoistway. MULTI adalah konsep pengembangan berbeda yang dirancang untuk mengedarkan beberapa kabin tanpa tali.

TK Elevator memperkenalkan MULTI sebagai sistem tanpa tali yang memakai motor linier untuk menggerakkan beberapa kabin. Materi publik menjelaskan fasilitas pengembangan dan pengujian; konsep ini perlu dibedakan dari sistem yang telah digunakan secara luas di gedung biasa.

```mermaid
flowchart LR
    subgraph MultiSystem["Konsep lift sirkulasi MULTI tanpa tali"]
        direction TB
        Up["Hoistway vertikal naik"] --> Top["Bagian transfer atas"]
        Top --> Down["Hoistway vertikal turun"]
        Down --> Bottom["Bagian transfer bawah"]
        Bottom --> Up
    end
```

TK Elevator menjelaskan MULTI sebagai konsep sirkulasi beberapa kabin tanpa tali dengan perpindahan horizontal selain gerak vertikal. Deskripsi publik dan fasilitas uji bukan bukti penerapan komersial secara luas; diagram ini menggambarkan konsep yang diumumkan.

### 6.3 Konsep lift luar angkasa

Lift luar angkasa untuk Bumi masih berupa konsep penelitian yang mencakup tether dari permukaan hingga melewati orbit geostasioner, kendaraan pemanjat, serta tantangan operasional dan lingkungan. Nanotube karbon dan bahan lain telah diteliti sebagai kandidat, tetapi tether dengan kekuatan dan kualitas yang dibutuhkan belum dibuat pada panjang dan skala produksi praktis. Biaya konstruksi dan tarif pengangkutan muatan juga belum memiliki perkiraan yang mapan.

---

## Kesimpulan: lift, keselamatan, dan lingkungan binaan

Lift menggabungkan sistem mekanis, elektris, dan kendali untuk memindahkan orang dan barang di dalam gedung. Perkembangannya didukung banyak kemajuan rekayasa, termasuk suspensi yang lebih baik, penggerak traksi, rem, dan kendali otomatis.

Lift mendukung pemanfaatan gedung tinggi, sementara bentuk kota juga dipengaruhi transportasi, tata guna lahan, konstruksi, energi, dan kebijakan. Operasi yang aman memerlukan desain dan pemasangan yang tepat, pemeriksaan, perawatan, serta kepatuhan terhadap persyaratan untuk setiap instalasi. Perangkat proteksi mengurangi risiko pada kondisi tertentu; perangkat itu tidak membuat kegagalan atau cedera mustahil terjadi.

## Referensi

- [Library of Congress: demonstrasi Otis di Crystal Palace pada Mei 1854](https://www.loc.gov/item/today-in-history/september-20/)
- [National Academies: sejarah dan mekanisme perangkat keselamatan Otis](https://www.nationalacademies.org/read/24906/chapter/19)
- [Smithsonian: perkembangan awal lift dan demonstrasi Otis tahun 1854](https://www.govinfo.gov/content/pkg/GOVPUB-SI-PURL-gpo20744/pdf/GOVPUB-SI-PURL-gpo20744.pdf)
- [Otis: sistem keselamatan lift gedung tinggi](https://www.otis.com/tools-resources/high-rise-safety-systems)
- [TK Elevator: penyeimbang](https://www.tkelevator.com/us/tools/classroom-on-demand/counterweights.html)
- [ASME: Kode keselamatan A17.1 untuk lift dan eskalator](https://www.asme.org/codes-standards/find-codes-standards/safety-code-for-elevators-and-escalators/2022)
- [Hitachi: kecepatan nominal lift Guangzhou CTF 1.260 m/menit](https://www.hitachi.com/en/press/articles/2019/09/0927/)
- [Toshiba: teknologi kendali tekanan lift berkecepatan sangat tinggi](https://www.toshiba-elevator.co.jp/elv/infoeng/technology/fastest/tec02.html)
- [TK Elevator: pengumuman sistem MULTI](https://www.tkelevator.com/global-en/newsroom/press-releases/thyssenkrupp-makes-the-future-a-reality-inauguration-of-the-worlds-first-rope-less-horizontal-vertical-elevator-system-multi-119755.html)
- [NASA NTRS: teknologi kritis untuk sistem lift luar angkasa masa depan](https://ntrs.nasa.gov/citations/20060000015)
- [J-STAGE: kendali grup lift dengan input tujuan sebelum naik](https://www.jstage.jst.go.jp/article/ieejeiss/124/7/124_7_1471/_article/-char/en)

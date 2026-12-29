---
title: "Lembaran Es Antarktika, Danau Vostok, dan Rekaman Iklim Purba"
slug: "antarctica-ice-sheet-ecosystem-polar-exploration-climate-science"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
description: "Struktur dan dinamika lembaran es Antarktika, MISI dan MICI, petunjuk mikroba di Danau Vostok, Air Dasar Antarktika, ekspedisi Amundsen dan Scott, serta arsip iklim selama 800 ribu tahun."
categories:
  - "Ilmu Kebumian"
  - "Sains Iklim"
  - "Biologi Ekstremofil"
tags:
  - "Antarktika"
  - "Glasiologi"
  - "Perubahan Iklim"
  - "Danau Vostok"
  - "Inti Es"
  - "Eksplorasi Kutub"
  - "Sirkulasi Laut"
math: true
draft: false
---
Antarktika memiliki luas sekitar 14 juta kilometer persegi. Lembaran esnya rata-rata setebal 2.160 meter dan di beberapa tempat melebihi 4.800 meter. Wilayah ini menyimpan sekitar 90% es dan 70% air tawar di Bumi. Jika seluruh lembaran es mencair, permukaan laut rata-rata global dapat naik sekitar 58 meter.

Es Antarktika mengalir perlahan akibat gravitasi selama rentang waktu yang sangat panjang. Danau berada di bawah lapisan es setebal beberapa kilometer, sementara air berdensitas tinggi yang terbentuk di pesisir ikut menggerakkan sirkulasi samudra global. Artikel ini membahas dinamika lembaran es, lingkungan subglasial, sejarah penjelajahan kutub, dan rekaman iklim dalam inti es.

---

## 1. Struktur geofisika: perbedaan Antarktika Timur dan Barat

Pegunungan Transantarktika membagi benua ini menjadi wilayah timur dan barat dengan geologi dan kondisi dasar yang berbeda.

```mermaid
graph TD
    A["Struktur lembaran es Antarktika"] --> B["Lembaran Es Antarktika Timur (EAIS)"]
    A --> C["Lembaran Es Antarktika Barat (WAIS)"]
    A --> D["Lembaran Es Semenanjung Antarktika (APIS)"]
    B --> B1["Dasar umumnya di atas permukaan laut"]
    B --> B2["Setara kenaikan muka laut: sekitar 52 m"]
    B --> B3["Dataran tinggi pedalaman yang dingin"]
    C --> C1["Sebagian besar dasar berada di bawah laut"]
    C --> C2["Setara kenaikan muka laut: sekitar 5,3 m"]
    C --> C3["Dasar miring ke daratan: rentan terhadap MISI"]
    D --> D1["Gletser pegunungan dan paparan es"]
    D --> D2["Setara kenaikan muka laut: sekitar 0,2 m"]
```

### 1.1 Lembaran Es Antarktika Timur (EAIS): perisai benua purba

EAIS mencakup sekitar 10 juta kilometer persegi dan terutama bertumpu pada batuan dasar benua purba di atas permukaan laut. Ketinggian rata-ratanya melebihi 3.000 meter, sehingga termasuk lembaran es daratan. Kubah A, C, dan Fuji masing-masing mencapai sekitar 4.093, 3.233, dan 3.810 meter. Suhu rata-rata tahunan di pedalaman berada di bawah −50°C; Stasiun Vostok pernah mencatat −89,2°C. Curah salju tahunan setara dengan hanya beberapa sentimeter air. Kandungan es EAIS setara dengan sekitar 52 meter kenaikan muka laut.

### 1.2 Lembaran Es Antarktika Barat (WAIS): lembaran es laut yang rentan

WAIS mencakup sekitar 2 juta kilometer persegi. Sebagian besar batuan dasarnya berada di bawah permukaan laut, dan beberapa tempat seperti Palung Subglasial Bentley lebih dari 2.000 meter dalamnya. Di sejumlah cekungan, dasar makin dalam ke arah daratan. Kemiringan retrograd ini membuat WAIS rentan terhadap Ketidakstabilan Lembaran Es Laut (MISI). Kandungan esnya setara dengan sekitar 5,3 meter kenaikan muka laut.

---

## 2. Aliran es: reologi nonlinier dan keseimbangan mekanis

### 2.1 Es polikristalin dan Hukum Aliran Glen

Di bawah tegangan yang berlangsung lama, es mengalami deformasi rayapan. Hukum Aliran Glen menghubungkan tensor laju regangan dengan tensor tegangan deviatorik:

$$\dot{\varepsilon}_{ij}=A(T,P)\,\tau_e^{n-1}\,\tau_{ij}$$

Tegangan geser efektif didefinisikan sebagai:

$$\tau_e=\sqrt{\frac{1}{2}\sum_{i,j}\tau_{ij}^{2}}$$

Faktor pelunakan $A$ bergantung pada temperatur dan dapat didekati dengan hubungan Arrhenius:

$$A(T)=A_0\exp\left(-\frac{Q}{RT}\right)$$

Untuk es gletser alami, eksponen Glen umumnya mendekati $n\approx3$. Karena itu, penggandaan tegangan meningkatkan laju deformasi sekitar delapan kali.

```mermaid
graph LR
    G["Beban gravitasi es"] --> S["Tegangan geser dasar"]
    S --> C["Rayapan dan deformasi es"]
    C --> N["Respons nonlinier: laju sebanding dengan pangkat tiga tegangan"]
    N --> A["Aliran lebih cepat di zona konsentrasi tegangan"]
```

### 2.2 Pendekatan Lembaran Es Dangkal dan bentuk permukaan

Jika ketebalan es jauh lebih kecil daripada bentang horizontalnya, Pendekatan Lembaran Es Dangkal (SIA) menyederhanakan persamaan aliran. Tegangan geser pada kedalaman $z$ dapat ditulis:

$$\tau_{xz}(z)=-\rho_i g(h-z)\frac{\partial h}{\partial x}$$

Dalam kasus sederhana dengan dasar datar, profil permukaan dapat didekati dengan parabola:

$$h(x)=\left(\frac{2\tau_0}{\rho_i g}\right)^{1/2}(L-x)^{1/2}$$

---

## 3. Ketidakstabilan Lembaran Es Laut (MISI) dan daya penahan paparan es

Gesekan antara paparan es yang mengapung dan dinding pesisir atau dasar laut memperlambat aliran es dari daratan. Penipisan paparan dapat mengurangi daya penahannya.

```mermaid
graph TD
    subgraph MISI["Umpan balik ketidakstabilan laut"]
        W["Air dalam hangat di bawah paparan"] --> M["Pencairan dasar dan penipisan"]
        M --> B["Daya penahan melemah"]
        B --> A["Aliran es bertambah cepat"]
        A --> R["Garis landasan mundur ke daratan"]
        R --> H["Es lebih tebal di garis baru"]
        H --> Q["Debit aliran es meningkat"]
        Q --> R
    end
```

### 3.1 Fungsi mekanis daya penahan paparan es

Paparan es adalah perpanjangan gletser daratan yang mengapung di laut. Pencairannya saat mengapung hanya sedikit berdampak langsung pada permukaan laut, tetapi gesekan dengan pulau, pesisir, dan tonjolan dasar laut membatasi aliran es dari daratan. Efek penahan ini disebut *buttressing*. Jika paparan menipis atau runtuh, gletser di hulunya dapat mengalir lebih cepat.

### 3.2 Garis landasan dan debit aliran es

Garis landasan adalah batas antara es yang bertumpu pada dasar dan es yang mengapung. Menurut hubungan Schoof, debit es per satuan lebar $q$ bergantung secara nonlinier pada ketebalan es $H_g$ di garis ini:

$$q\propto H_g^{\frac{n+3}{n}}\xrightarrow{n=3}q\propto H_g^{2.0}\sim H_g^{2.5}$$

Di cekungan yang makin dalam ke arah daratan, garis landasan yang mundur dapat mencapai es yang lebih tebal. Debit pun meningkat dan dapat mendorong kemunduran lebih lanjut.

---

## 4. Danau subglasial Vostok: kegelapan dan tekanan tinggi

Lebih dari 400 danau subglasial telah terdeteksi di bawah Antarktika. Danau Vostok, yang terletak di bawah stasiun Rusia dengan nama yang sama, merupakan salah satu yang terbesar.

```mermaid
graph TD
    subgraph VOSTOK["Penampang vertikal Danau Vostok"]
        ATM["Atmosfer permukaan"] --> ICE["Es setebal sekitar 3.750 m"]
        ICE --> LAKE["Danau: lebih dari 1.000 m dalam, tekanan sekitar 40 MPa"]
        LAKE --> SED["Sedimen dasar danau"]
        SED --> BASE["Batuan dasar"]
    end
```

### 4.1 Kondisi ekstrem Danau Vostok

Danau ini panjangnya sekitar 250 kilometer, lebarnya 50 kilometer, luasnya sekitar 12.500 km², dan kedalaman maksimumnya lebih dari 1.000 meter. Di bawah lapisan es sekitar 3.750 meter, tekanannya mencapai sekitar 40 MPa atau 400 atmosfer. Danau ini gelap tanpa sinar matahari dan diperkirakan terisolasi dari atmosfer setidaknya selama 15 juta tahun. Gas yang terperangkap dalam es juga dapat melepaskan oksigen terlarut berkonsentrasi tinggi saat es mencair.

### 4.2 Jejak mikroba dalam inti es akresi

Es akresi terbentuk ketika air danau membeku kembali di dasar lembaran es. Sampelnya telah diteliti dengan metagenomik dan pengurutan gen 16S rRNA. Sejumlah urutan dikaitkan dengan mikroorganisme kemo-litotrof, psikrofil, dan piezofil; fragmen DNA yang dikaitkan dengan organisme termofil juga pernah dilaporkan. Temuan ini mungkin mengisyaratkan aktivitas panas bumi di dasar danau, tetapi harus ditafsirkan dengan hati-hati karena sulitnya pengambilan sampel dan pengendalian kontaminasi.

### 4.3 Relevansi bagi astrobiologi

Europa, satelit Jupiter, dan Enceladus, satelit Saturnus, mungkin memiliki samudra cair di bawah kerak esnya. Danau Vostok merupakan analog di Bumi untuk mengkaji kemungkinan kondisi kehidupan di lingkungan gelap dan subglasial; danau ini tidak dengan sendirinya membuktikan adanya kehidupan di samudra luar Bumi.

---

## 5. Pembentukan Air Dasar Antarktika (AABW) dan sirkulasi termohalin global

Samudra Selatan ikut menggerakkan sirkulasi laut dalam global. Pendinginan dan peningkatan salinitas di pesisir mendorong terbentuknya air berdensitas tinggi yang tenggelam ke dasar samudra.

```mermaid
sequenceDiagram
    autonumber
    participant Wind as Angin katabatik
    participant Pol as Polinia pesisir
    participant Ice as Pembentukan es laut
    participant Sh as Air landas kontinen bersalinitas tinggi (HSSW)
    participant Abyss as Dasar samudra global
    Wind->>Pol: Angin mendorong es laut ke laut terbuka
    Pol->>Ice: Air laut terbuka berulang kali membeku
    Ice->>Sh: Penolakan garam meningkatkan salinitas
    Sh->>Abyss: Air padat turun di lereng benua
    Note over Abyss: Berkontribusi pada pembentukan AABW
```

### 5.1 Polinia dan penolakan garam

Laut Weddell, Laut Ross, dan pesisir Adélie merupakan kawasan pembentukan penting. Angin katabatik yang turun dari dataran tinggi mendorong es laut menjauh dan mempertahankan polinia pesisir. Saat air membeku, garam seperti Na⁺ dan Cl⁻ terdorong keluar dari kristal es. Proses ini menghasilkan air landas kontinen bersalinitas tinggi (HSSW), dengan suhu sekitar −1,9°C dan salinitas di atas 34,7 PSU.

### 5.2 Tenggelam ke laut dalam dan dampak iklim

HSSW yang padat mengalir turun di lereng benua dan bercampur dengan air laut dalam untuk membentuk AABW. Densitas potensialnya melebihi 27,88 kg/m³. Air ini bergerak di dasar Samudra Atlantik, Hindia, dan Pasifik selama ratusan hingga lebih dari seribu tahun. AABW membawa oksigen dan panas serta berperan dalam penyimpanan karbon. Pengamatan menunjukkan pembentukannya menurun di sejumlah wilayah; teks sumber Jepang menyebut penurunan lebih dari 30% di beberapa kawasan dalam beberapa dekade terakhir, terkait penurunan salinitas akibat masuknya air lelehan.

---

## 6. Zaman Heroik penjelajahan kutub: Amundsen dan Scott

Pada 1911–1912, penjelajah Norwegia Roald Amundsen dan penjelajah Inggris Robert Falcon Scott berlomba mencapai Kutub Selatan. Pilihan transportasi, pakaian, dan perbekalan mereka berbeda.

| Perbandingan | Ekspedisi Amundsen | Ekspedisi Scott |
|---|---|---|
| Transportasi | 52 anjing Greenland dan ski | Kereta luncur bermotor, kuda poni, lalu ditarik manusia |
| Rute | Teluk Paus dan Gletser Axel Heiberg | McMurdo dan jalur Gletser Beardmore |
| Pakaian dan perbekalan | Pakaian berbulu dan perencanaan bahan pangan, termasuk daging segar | Wol dan gabardin; kendala transportasi dan jatah makanan |
| Tiba di kutub | 14 Desember 1911; seluruh tim kembali | 17 Januari 1912, terlambat 34 hari; seluruh tim tewas saat kembali |

```mermaid
graph TD
    A["Amundsen: anjing dan ski"] --> V["Perjalanan konsisten"]
    A --> P["Pakaian dan perbekalan direncanakan"]
    V --> WIN["Pertama di kutub; tim kembali"]
    P --> WIN
    S["Scott: kendaraan dan kuda poni gagal"] --> H["Kereta luncur ditarik manusia"]
    H --> DEF["Kebutuhan energi tinggi dan tekanan pada jatah"]
    DEF --> LOSS["Tim tewas saat perjalanan pulang"]
```

### 6.1 Logistik dan kebutuhan energi

Menarik kereta luncur di dataran tinggi Antarktika di atas 3.000 meter membutuhkan banyak energi. Teks sumber Jepang memperkirakan kebutuhan harian tim Scott sekitar 6.000–7.000 kkal, sedangkan jatahnya sekitar 4.500 kkal. Selisih ini menimbulkan defisit energi besar. Amundsen lebih banyak menggunakan ski dan kereta luncur anjing serta merencanakan rute, pakaian, dan perbekalan secara terpadu.

### 6.2 Warisan ekspedisi dan Traktat Antarktika

Fosil Glossopteris yang dibawa tim Scott menjadi salah satu bukti hubungan Antarktika dengan Gondwana purba. Setelah Tahun Geofisika Internasional 1957–1958, dua belas negara menandatangani Traktat Antarktika pada 1959. Prinsipnya mencakup penggunaan damai, kerja sama ilmiah, dan pembekuan klaim teritorial.

---

## 7. Paleoklimatologi inti es: rekaman iklim selama 800 ribu tahun

Salju di pedalaman Antarktika perlahan-lahan memadat menjadi es. Gelembung udara mengawetkan sampel atmosfer pada masa pembentukannya, sementara isotop stabil air memberikan petunjuk tentang temperatur.

```mermaid
flowchart LR
    SNOW["Salju dan kondensasi uap air"] --> ISO["Isotop stabil: petunjuk temperatur"]
    COMPACT["Pemadatan dan gelembung terisolasi"] --> AIR["Komposisi atmosfer masa lalu"]
    DUST["Debu dan abu vulkanik"] --> DATE["Petunjuk lingkungan dan penanggalan"]
```

### 7.1 Termometri dari isotop stabil air

Oksigen (¹⁶O, ¹⁸O) dan hidrogen (¹H, ²H atau deuterium) memiliki isotop stabil. Selisih rasio isotop sampel terhadap standar VSMOW dinyatakan dalam bagian per seribu:

$$\delta=\left(\frac{R_{\text{sample}}}{R_{\text{VSMOW}}}-1\right)\times1{,}000\quad[‰]$$

Selama uap air bergerak menuju kutub, fraksinasi Rayleigh membuat presipitasi pada suhu rendah relatif miskin isotop berat. Di pedalaman Antarktika, perubahan temperatur dapat diperkirakan dari perubahan isotop deuterium:

$$\Delta T_{\text{surface}}\approx\alpha\,\Delta(\delta D)\quad(\alpha\approx0.12\sim0.16\,\text{K}/‰)$$

### 7.2 Siklus orbit dan gas rumah kaca

Inti es EPICA Dome C mencapai kedalaman 3.270 meter dan merekam sekitar 800 ribu tahun. Inti es Dome Fuji Jepang mencapai 3.035 meter dan mencakup sekitar 720 ribu tahun. Selama siklus glasial dan interglasial, CO₂ atmosfer berfluktuasi sekitar 180–280 ppm. Sejak Revolusi Industri, angkanya telah melampaui 420 ppm. Rekaman berkaitan dengan siklus Milankovitch: eksentrisitas sekitar 100 ribu tahun, kemiringan sumbu 41 ribu tahun, serta presesi sekitar 23 ribu dan 19 ribu tahun.

---

## 8. Perubahan iklim abad ke-21 dan titik kritis Antarktika

Pemanasan samudra dan berkurangnya daya penahan paparan es dapat mengubah kestabilan lembaran es.

### 8.1 Air Dalam Sirkumpolar (CDW) yang hangat dan pencairan dasar

Air Dalam Sirkumpolar (CDW) bersuhu sekitar 1–2°C dapat memasuki landas kontinen Laut Amundsen dan mencapai bagian bawah paparan es Thwaites dan Pine Island. Suhunya lebih dari 3°C di atas titik beku lokal. Dalam teks sumber, laju pencairan dasar di beberapa wilayah mencapai puluhan meter per tahun dan dapat melemahkan daya penahan bagi gletser.

### 8.2 Ketidakstabilan Tebing Es Laut (MICI)

Hipotesis MICI menyatakan bahwa setelah paparan es runtuh, tebing es terbuka setinggi sekitar 1.000 meter mungkin melampaui kekuatan material es sekitar 1–2 MPa yang disebut dalam teks sumber dan runtuh karena beratnya sendiri. Teks sumber menyebut skenario kenaikan muka laut lebih dari satu meter pada abad ini, tetapi mekanisme dan proyeksinya masih diperdebatkan dan bukan prediksi pasti.

---

## 9. Kesimpulan: Antarktika sebagai cermin sistem Bumi

Aliran lembaran es, lingkungan subglasial, pembentukan AABW, dan arsip inti es menghubungkan Antarktika dengan samudra, iklim, dan permukaan laut global. Mengamati dan memahami benua ini membantu mengkaji perubahan jangka panjang sistem Bumi dan kemungkinan dampaknya bagi masyarakat.

---
title: "Sains Kopi: Fermentasi Pengolahan, Termodinamika Penyangraian, Hidrodinamika Ekstraksi, dan Kimia Rasa"
slug: "coffee-science-chemistry-roasting-extraction-flavor-guide"
date: 2026-10-14T00:30:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags:
  - "Sains Kopi"
  - "Kimia Organik"
  - "Mekanika Fluida"
  - "Termodinamika"
  - "Teknik Pangan"
  - "Ilmu Sensorik"
categories:
  - "Kimia & Fisika"
  - "Ilmu Pangan"
description: "Panduan ilmiah komprehensif tentang kopi: morfologi ceri, fermentasi anaerobik, pirolisis roasting, hukum aliran fluida berpori Darcy, TDS, dan kimia air SCA."
---

---
Secangkir kopi terbentuk melalui rangkaian perubahan biologis, pascapanen, termal, kimia, dan sensoris. Model perpindahan panas, aliran fluida, dan difusi membantu menjelaskan sebagian proses, tetapi hasil nyata juga bergantung pada biji, sangrai, air, peralatan, dan metode seduh.

```mermaid
flowchart TD
 A[Kopi hijau dan senyawa prekursor] --> B[Pengolahan dan fermentasi]
 B --> C[Sangrai dan reaksi kimia]
 C --> D[Penggilingan dan aliran berpori]
 D --> E[Ekstraksi dan komposisi air]
 E --> F[Aroma, rasa, dan sensasi di mulut]
```

---

### 1. Struktur buah kopi dan komposisi biji

#### 1.1 Lapisan jaringan buah kopi

Buah kopi tersusun atas beberapa lapisan jaringan yang berubah selama pematangan dan pengolahan:

1. **Eksokarp:** kulit terluar buah.
2. **Mesokarp:** daging buah yang mengandung air, gula, dan asam organik.
3. **Musilase:** lapisan kaya pektin yang mengelilingi biji.
4. **Endokarp (perkamen):** lapisan pelindung biji.
5. **Kulit ari perak:** selaput tipis yang dapat terlepas sebagian saat disangrai.
6. **Endosperma:** biji yang diperdagangkan sebagai kopi hijau setelah diolah dan dikeringkan.

```mermaid
flowchart TD
 A[Eksokarp] --> B[Mesokarp]
 B --> C[Musilase]
 C --> D[Endokarp: perkamen]
 D --> E[Kulit ari perak]
 E --> F[Endosperma: biji kopi]
```

#### 1.2 Perbandingan umum Arabika dan Canephora (Robusta)

*Coffea arabica* dan *Coffea canephora* (umumnya disebut robusta dalam perdagangan) berbeda dalam genetika dan komposisi rata-rata. Kisaran berikut merupakan perkiraan yang dilaporkan untuk kopi hijau. Angka dapat berubah menurut varietas, asal, panen, dan metode analisis; nama spesies saja tidak menentukan rasa atau mutu secangkir kopi.

| Komponen (kira-kira % berat kering) | Arabika | Canephora/Robusta |
| :--- | :---: | :---: |
| Jumlah kromosom | 2n = 4x = 44 | 2n = 2x = 22 |
| Sukrosa | sekitar 6–9 | sekitar 3–7 |
| Kafeina | sekitar 0,8–1,4 | sekitar 1,7–4,0 |
| Asam klorogenat | sekitar 6,7–9,2 | sekitar 7,1–12,1 |
| Trigonelina | sekitar 0,6–1,2 | sekitar 0,3–0,9 |

Secara rata-rata, canephora cenderung memiliki lebih banyak kafeina dan asam klorogenat, sedangkan arabika cenderung memiliki lebih banyak sukrosa dan trigonelina. Ini merupakan kecenderungan, bukan aturan untuk setiap lot. [Tinjauan komposisi kopi hijau](https://www.mdpi.com/2078-1547/7/2/19).

---

### 2. Pengolahan pascapanen dan fermentasi mikroba

#### 2.1 Proses basah: penguraian pektin

Dalam proses basah, daging buah dan sebagian musilase dihilangkan. Enzim seperti pektin metilesterase (PME) dan poligalakturonase (PG) membantu menguraikan struktur pektin. Reaksinya dapat disederhanakan sebagai berikut:

$$\text{Pektin termetilasi}\xrightarrow{\text{PME}}\text{asam pektat}+\text{metanol}$$

$$\text{Asam pektat}\xrightarrow{\text{PG}}\text{rantai galakturonan lebih pendek (lebih larut)}$$

Mikroba, lama fermentasi, dan profil rasa berbeda antarpenghasil dan lot; organisme serta cita rasa yang disebutkan bukan ciri wajib semua kopi proses basah.

#### 2.2 Proses natural: pengeringan dan perpindahan zat

Pada proses natural, buah dikeringkan utuh sebelum bijinya dikeluarkan. Laju pengeringan bergantung pada cuaca, ketebalan hamparan, aliran udara, dan pembalikan buah. Air dan zat larut dapat berpindah di dalam buah, sementara mikroba dapat mengubah sebagian substrat. Besarnya proses ini bervariasi; proses natural tidak menjamin rasa buah atau body tertentu.

#### 2.3 Fermentasi anaerob terkendali

Dalam wadah tertutup, pertukaran oksigen dibatasi. Ragi dan bakteri dapat mengubah gula menjadi asam dan senyawa volatil. Salah satu contoh sederhana pembentukan laktat dari glukosa adalah:

$$\text{C}_6\text{H}_{12}\text{O}_6\xrightarrow{\text{glikolisis}}2\,\text{CH}_3\text{COCOO}^-+2\,\text{H}^+\xrightarrow{\text{LDH}}2\,\text{CH}_3\text{CH(OH)COO}^-\quad(\text{laktat})$$

Persamaan ini menggambarkan satu jalur, bukan semua fermentasi. Suhu, durasi, pH, sanitasi, pengelolaan oksigen, dan bahan awal memengaruhi hasil; proses anaerob tidak menjamin cita rasa tertentu.

```mermaid
flowchart LR
 A[Gula dan substrat lain] --> B[Aktivitas mikroba]
 B --> C[Asam dan senyawa volatil]
 B --> D[Perubahan panas, pH, dan gas]
 C --> E[Pengeringan dan perkembangan biji]
 D --> E
```

---

### 3. Rekayasa sangrai dan perpindahan panas

#### 3.1 Cara perpindahan panas

Saat disangrai, panas mencapai biji melalui kontak, konveksi, dan radiasi. Neraca sederhana dapat ditulis:

$$\dot{Q}_{\text{total}}=\dot{Q}_{\text{konduksi}}+\dot{Q}_{\text{konveksi}}+\dot{Q}_{\text{radiasi}}$$

$$\dot{Q}_{\text{konduksi}}=h_{\text{kontak}}A_{\text{kontak}}(T_{\text{drum}}-T_{\text{biji}})$$

$$\dot{Q}_{\text{konveksi}}=h_{\text{konveksi}}A_{\text{biji}}(T_{\text{udara}}-T_{\text{biji}})$$

$$\dot{Q}_{\text{radiasi}}=\sigma\epsilon_{\text{biji}}A_{\text{biji}}(T_{\text{dinding}}^4-T_{\text{biji}}^4)$$

Kontribusi relatif tiap cara bergantung pada desain mesin sangrai, aliran udara, ukuran batch, dan metode pengukuran.

#### 3.2 Konduksi di dalam biji dan first crack

Pendekatan bola sederhana untuk perpindahan panas radial di dalam biji adalah:

$$\rho(t)c_p(T)\frac{\partial T}{\partial t}=\frac{1}{r^2}\frac{\partial}{\partial r}\left(k(T)r^2\frac{\partial T}{\partial r}\right)+\dot{q}_{\text{reaksi}}(T)$$

Selama penyangraian, biji kehilangan air, menghasilkan gas, dan mengalami perubahan struktur pori. Pelunakan dinding sel kadang dijelaskan sebagai transisi gelas, tetapi suhunya bergantung pada kadar air, komposisi, dan metode pengukuran. First crack mengacu pada peristiwa bunyi yang berkaitan dengan perubahan struktur; suhu dan waktunya bervariasi antara biji dan mesin sangrai. [Studi porositas dan sifat termofisika biji kopi selama penyangraian](https://doi.org/10.1016/j.jfoodeng.2024.112096).

#### 3.3 RoR dan DTR

Laju kenaikan suhu (RoR) menggambarkan turunan waktu dari kurva suhu yang diukur:

$$\text{RoR}=\frac{\mathrm{d}T_b}{\mathrm{d}t}\quad[^\circ\mathrm{C/min}]$$

Rasio waktu pengembangan (DTR) adalah bagian waktu sangrai total yang berlangsung setelah first crack:

$$\text{DTR}=\frac{t_{\text{total}}-t_{\text{first crack}}}{t_{\text{total}}}\times100\quad[\%]$$

Metrik ini membantu mendeskripsikan dan membandingkan profil sangrai, tetapi tidak dengan sendirinya memprediksi mutu sensoris.

```mermaid
flowchart LR
 A[Kehilangan kadar air] --> B[Reaksi dan perubahan struktur]
 B --> C[First crack: peristiwa bunyi]
 C --> D[Pengembangan hingga biji dikeluarkan]
 D --> E[Hasil juga dipengaruhi biji dan profil]
```

---

### 4. Reaksi kimia selama penyangraian

#### 4.1 Reaksi Maillard dan degradasi Strecker

Reaksi Maillard melibatkan gula pereduksi dan senyawa amino. Degradasi Strecker dapat membentuk aldehida dari asam amino. Persamaan berikut bersifat skematis dan bukan neraca reaksi lengkap:

$$\text{R-CH(NH}_2\text{)COOH}+\text{R'-CO-CO-R''}\longrightarrow\text{R-CHO}+\text{CO}_2+\text{R-CH(NH}_2\text{)-CO-R''}$$

Produk yang terbentuk bergantung pada prekursor, waktu, suhu, dan aktivitas air.

#### 4.2 Karamelisasi dan perubahan gula

Pada suhu tinggi, gula mengalami beragam perubahan termal. Produk bergantung pada waktu, suhu, ketersediaan air, dan matriks biji. Aroma karamel tidak berasal dari satu senyawa atau satu suhu tertentu saja.

#### 4.3 Asam klorogenat dan rasa pahit

Asam klorogenat berubah selama penyangraian dan dapat membentuk lakton serta produk degradasi lain. Senyawa ini berkontribusi pada rasa pahit, tetapi rasa pahit dan sepat memiliki berbagai penyebab. Kisaran suhu yang dikaitkan dengan perubahan tersebut bersifat perkiraan dan bergantung pada kopi serta profil sangrai; bukan ambang universal.

```mermaid
flowchart TD
 A[Gula dan senyawa amino] --> B[Reaksi Maillard dan Strecker]
 C[Gula] --> D[Karamelisasi dan degradasi]
 E[Asam klorogenat] --> F[Lakton dan produk lain]
 B --> G[Profil aroma dan rasa yang kompleks]
 D --> G
 F --> G
```

---

### 5. Penggilingan dan aliran dalam media berpori

#### 5.1 Distribusi ukuran partikel

Penggilingan menghasilkan partikel beragam ukuran. Partikel halus memiliki luas permukaan relatif terhadap massanya yang lebih besar; partikel kasar memiliki jarak perpindahan yang berbeda. Distribusi bergantung pada penggiling, pengaturan, biji, dan metode pengukuran; distribusinya tidak selalu bimodal.

```mermaid
flowchart LR
 A[Biji kopi] --> B[Penggilingan]
 B --> C[Partikel kasar: lintasan lebih panjang]
 B --> D[Partikel halus: luas permukaan spesifik lebih besar]
 C --> E[Ekstraksi bersama dalam bed kopi]
 D --> E
```

#### 5.2 Hukum Darcy dan hubungan Kozeny-Carman

Dalam kondisi sederhana, hukum Darcy mendeskripsikan aliran melalui bed berpori:

$$Q=\frac{-k_pA}{\mu}\frac{\Delta P}{L}$$

Hubungan ideal untuk permeabilitas dapat ditulis:

$$k_p=\frac{\epsilon^3}{K_{\text{CK}}S_v^2(1-\epsilon)^2}$$

Bed kopi nyata tidak seragam; persamaan tersebut adalah model, bukan prediksi tepat untuk setiap seduhan.

#### 5.3 Jalur aliran dan ekstraksi yang tidak merata

Retakan, distribusi kopi yang tidak merata, dan perbedaan kerapatan lokal dapat membentuk jalur dengan hambatan hidraulis berbeda. Hal ini dapat mengurangi keseragaman ekstraksi; dampaknya bergantung pada gilingan, dosis, dan aliran air.

```mermaid
flowchart LR
 A[Distribusi tidak merata atau retakan] --> B[Perbedaan hambatan lokal]
 B --> C[Jalur aliran berbeda]
 C --> D[Kontak dengan air tidak merata]
```

---

### 6. Ekstraksi dan perpindahan massa

#### 6.1 Difusi internal menurut hukum kedua Fick

Model sederhana difusi radial dalam partikel berbentuk bola adalah:

$$\frac{\partial C}{\partial t}=D_{\text{eff}}\left(\frac{\partial^2C}{\partial r^2}+\frac{2}{r}\frac{\partial C}{\partial r}\right)$$

Difusivitas efektif dapat merangkum porositas, penyempitan pori, dan kelokan jalur:

$$D_{\text{eff}}=D_0\frac{\epsilon_pK_c}{\tau}$$

Untuk larutan encer, hubungan Stokes-Einstein mengaitkan difusi dengan suhu, viskositas, dan ukuran hidrodinamis:

$$D_0=\frac{k_BT}{6\pi\mu r_H}$$

Model ini menyederhanakan struktur kompleks partikel kopi dan komposisi minuman yang berubah selama ekstraksi.

#### 6.2 Kinetika senyawa yang terekstraksi

Kelarutan, ukuran molekul, suhu, aliran, dan struktur partikel memengaruhi perpindahan senyawa ke minuman. Tidak ada urutan waktu yang ketat dan berlaku untuk semua metode seduh.

```mermaid
flowchart LR
 A[Air membasahi partikel] --> B[Senyawa yang mudah dijangkau larut]
 B --> C[Difusi dari bagian dalam]
 C --> D[Waktu, suhu, dan aliran mengubah profil]
```

---

### 7. Pengukuran: TDS dan hasil ekstraksi

#### 7.1 Padatan terlarut dan refraktometri

TDS memperkirakan proporsi zat terlarut dalam minuman. Sebagai fraksi massa, rumus sederhananya:

$$\text{TDS}=\frac{M_{\text{zat terlarut}}}{M_{\text{minuman}}}\times100\quad[\%]$$

Refraktometer memperkirakan konsentrasi dari perilaku pembiasan cahaya; hasil bergantung pada kalibrasi dan suhu sampel:

$$n_{\text{cairan}}=n_{\text{prisma}}\sin\theta_c$$

#### 7.2 Definisi matematis hasil ekstraksi (EY)

Hasil ekstraksi memperkirakan bagian dosis kopi kering yang berpindah ke minuman sebagai zat terlarut:

$$\text{EY}=\frac{M_{\text{minuman}}\times\text{TDS}}{M_{\text{dosis}}}\quad[\%]$$

Kisaran acuan dapat membantu membandingkan resep, tetapi bukan optimum rasa universal atau jaminan preferensi.

```mermaid
flowchart TD
 A[Dosis dan air] --> B[Seduh dan campur sampel]
 B --> C[Ukur TDS dengan alat terkalibrasi]
 C --> D[Hitung EY dari massa minuman dan dosis]
 D --> E[Cicipi sesuai konteks metode seduh]
```

---

### 8. Kimia air dan kesetimbangan asam-basa

#### 8.1 Kalsium, magnesium, dan senyawa kopi

Mineral terlarut dapat memengaruhi interaksi kimia dan ekstraksi. Dampaknya bergantung pada konsentrasi, komposisi total air, kopi, dan metode seduh. Aturan sederhana seperti “magnesium untuk aroma, kalsium untuk body” tidak berlaku universal.

#### 8.2 Bikarbonat sebagai penyangga

Bikarbonat dapat bereaksi dengan asam dan menyangga perubahan pH. Kesetimbangan sederhananya:

$$\text{HCO}_3^-+\text{H}_3\text{O}^+\rightleftharpoons\text{H}_2\text{CO}_3+\text{H}_2\text{O}\rightleftharpoons2\,\text{H}_2\text{O}+\text{CO}_2\uparrow$$

Keasaman yang dirasakan bergantung bersama-sama pada air, kopi, dan cara penyeduhan.

#### 8.3 Panduan air SCA dalam konteks historis

Panduan air yang diterbitkan berlaku untuk edisi tertentu dan tidak seharusnya dianggap sebagai optimum kimia yang berlaku sepanjang masa. Spesifikasi historis Specialty Coffee Association of America (SCAA) tahun 2009 mencantumkan TDS 75–250 mg/L (target 150 mg/L), kesadahan kalsium 17–85 mg/L (target 68 mg/L), alkalinitas sekitar 40 mg/L sebagai CaCO₃, serta pH 6,5–7,5 (target 7,0). Periksa edisi yang berlaku sebelum menerapkannya untuk kepatuhan formal. [Dokumen standar air historis tahun 2009](https://static1.squarespace.com/static/587af1d4db29d69a1a226b95/t/62d5e2682f806f1ecf0501d4/1658184296410/SCAE%2Bwater-standards.pdf).

```mermaid
flowchart TD
 A[Air seduh] --> B[Kalsium dan magnesium: interaksi]
 A --> C[Bikarbonat: kapasitas penyangga]
 B --> D[Komposisi keseluruhan]
 C --> D
 D --> E[Ekstraksi dan persepsi juga bergantung pada kopi dan metode]
```

---

### 9. Senyawa aroma dan persepsi sensoris

#### 9.1 Senyawa volatil dan ambang penciuman

Dampak aroma bergantung pada konsentrasi, ambang persepsi, dan media pengukuran. Nilai perkiraan di udara berikut dilaporkan dalam tinjauan ilmiah; nilainya dapat berbeda menurut sumber dan metode.

| Senyawa | Deskripsi aroma umum | Ambang perkiraan di udara |
| :--- | :--- | :---: |
| 2-furfuriltiol | kopi sangrai, sulfurik | 0,01–0,02 ng/L |
| 2-etil-3,5-dimetilpirazina | sangrai, kacang-kacangan | 0,007–0,014 ng/L |
| 3-metilbutanal | malt, buah | 2–4 ng/L |
| 4-vinilguaiakol | rempah, cengkih | 0,4–0,8 ng/L |

Ambang tersebut saja tidak mengukur mutu atau kesegaran aroma secara keseluruhan. [Tinjauan senyawa aroma dan ambang penciuman kopi](https://pmc.ncbi.nlm.nih.gov/articles/PMC8346979/). Sebuah studi mengaitkan perubahan 2-furfuriltiol dengan reaksi selama penyimpanan, tetapi penurunannya saja tidak menjelaskan seluruh perubahan kesegaran. [Studi tiol dan melanoidin](https://pubmed.ncbi.nlm.nih.gov/11782201/).

#### 9.2 Jalur ortonasal dan retronasal

Penciuman ortonasal terjadi saat menghirup aroma dari cangkir. Penciuman retronasal terjadi ketika senyawa volatil bergerak dari mulut ke rongga hidung saat minum dan menelan. Otak mengintegrasikan penciuman, pengecapan, dan sensasi di mulut untuk membentuk pengalaman rasa.

```mermaid
flowchart LR
 A[Kopi di cangkir] --> B[Penciuman ortonasal]
 A --> C[Pengecapan dan sensasi di mulut]
 C --> D[Penciuman retronasal saat minum]
 B --> E[Integrasi sensoris]
 D --> E
 C --> E
```

#### 9.3 Coffee Taster's Flavor Wheel WCR/SCA

Coffee Taster's Flavor Wheel yang dikembangkan melalui kolaborasi World Coffee Research dan Specialty Coffee Association pada 2016 menyediakan kosakata bersama untuk mendeskripsikan kesan sensoris. Alat ini membantu komunikasi dan kalibrasi, bukan mengukur rasa atau mengubah kesan subjektif menjadi fakta kimia. [Halaman resmi Flavor Wheel dari SCA](https://sca.coffee/store/flavor-wheel).

---

### 10. Kesimpulan: perpaduan fisika dan kimia dalam secangkir kopi

Karakter secangkir kopi terbentuk melalui interaksi proses biologis, mikroba, termal, kimia, dan sensoris. Persamaan dan pengukuran membantu mendeskripsikan sebagian proses, tetapi tidak menggantikan keragaman kopi, pencicipan, dan preferensi setiap orang.

## Referensi dan bacaan lanjutan

- [Tinjauan komposisi kopi hijau dan perbedaan varietas](https://www.mdpi.com/2078-1547/7/2/19)
- [Tinjauan fermentasi dan mikroorganisme kopi](https://doi.org/10.1016/J.AFRES.2022.100253)
- [Perubahan asam klorogenat selama penyangraian](https://pubs.acs.org/doi/10.1021/jf102110u)
- [Model ekstraksi kopi, University of California, Davis](https://escholarship.org/uc/item/8cd8n7j8)
- [Porositas dan sifat termofisika selama penyangraian](https://doi.org/10.1016/j.jfoodeng.2024.112096)

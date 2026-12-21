---
title: "Sains Tanaman Transgenik dan Penyuntingan Genom: Prinsip Molekuler, Biosafety, Regulasi Internasional, dan Ketahanan Pangan Masa Depan"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "Laporan komprehensif mengenai tanaman transgenik (GMO) dan penyuntingan genom CRISPR-Cas9 di bidang pertanian. Membahas mekanisme Agrobacterium, toksin Bt, toleransi glifosat, kesetaraan substansial, biosafety, regulasi global, dan solusi pangan 2050."
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## Pendahuluan: Bioteknologi tanaman dalam konteks

Tanaman budidaya telah berubah selama ribuan tahun melalui seleksi, persilangan, dan praktik pertanian. Domestikasi mengubah sifat tanaman dan frekuensi varian genetik, tetapi bukan penulisan ulang genom secara sengaja dalam pengertian modern; hasilnya juga berbeda menurut tanaman dan lingkungan.

Teknik DNA rekombinan dan kemudian penyuntingan genom memberi cara yang berbeda untuk meneliti dan mengembangkan sifat. Hasil penyuntingan bergantung pada target, alat, perbaikan sel, dan seleksi tanaman. Metode yang terarah tidak berarti setiap perubahan sepenuhnya presisi atau bebas dari efek yang tidak disengaja.

Teknologi ini menimbulkan pertanyaan tentang mekanisme biologis, keamanan tiap produk, dampak lingkungan, ekonomi, dan regulasi. Pandangan publik tidak dapat dijelaskan oleh pengetahuan saja. Artikel ini membahas bukti, konteks, dan keterbatasan tanpa menggeneralisasi manfaat atau risiko untuk semua produk.

```mermaid
flowchart TD
    BIO["Ikhtisar"]
    BIO --> M1["Mekanisme molekuler"]
    BIO --> M2["Keamanan produk dan lingkungan"]
    BIO --> M3["Ekonomi dan regulasi"]
    BIO --> M4["Pertanian dan iklim"]
    M1 & M2 & M3 & M4 --> S["Bukti, konteks, dan batasan"]
```

---

## Bab 1: Sejarah pemuliaan tanaman dan prinsip DNA rekombinan

### 1.1 Domestikasi, persilangan, dan mutasi terinduksi

Sejak pertanian dimulai, manusia menyeleksi tanaman berdasarkan sifat seperti hasil panen, rasa, dan kemudahan panen. Jagung didomestikasi dari teosinte; perubahan pada pengatur transkripsi *tga1* berperan penting dalam membuka biji yang sebelumnya tertutup gluma keras. Namun domestikasi bukan hasil satu gen saja, melainkan akumulasi berbagai perubahan genetik dan seleksi. ([Wang et al., Nature 2005](https://www.nature.com/articles/nature03863))

Dalam persilangan, pemulia mengawinkan galur induk lalu menyeleksi sifat yang diinginkan pada keturunannya. Heterosis, ketika hibrida F1 dapat melampaui induknya pada sifat tertentu, berkontribusi pada peningkatan produktivitas beberapa tanaman. Pemindahan gen lewat persilangan umumnya terbatas pada spesies dan bahan pemuliaan yang kompatibel, meski persilangan jauh dan teknik seperti penyelamatan embrio kadang dapat mengatasi hambatan. Wilayah yang tidak diinginkan di dekat gen sasaran dapat ikut terbawa (linkage drag), tetapi hal itu tidak selalu terjadi dan pengurangannya tidak memerlukan jangka waktu tetap.

Pemuliaan mutasi menghasilkan variasi genetik dengan radiasi atau bahan kimia, lalu menyeleksi varian berguna dari populasi pemuliaan. Metode ini tidak menargetkan mutasi tertentu sebelumnya; seleksi, serta persilangan dan evaluasi bila diperlukan, merupakan bagian proses. Ini bukan penghancuran seragam seluruh genom: tanaman dengan perubahan yang tidak diinginkan dapat disisihkan. Basis data FAO/IAEA mencatat varietas mutan yang dilaporkan telah dirilis secara resmi oleh negara peserta. ([Basis data Varietas Mutan FAO/IAEA](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["Tumbuhan liar"] --> SEL["Domestikasi dan seleksi: sifat panen dan biji"]
 SEL --> CROSS["Persilangan: seleksi bahan pemuliaan yang kompatibel"]
 CROSS --> MUT["Pemuliaan mutasi: seleksi variasi yang diinduksi"]
 MUT --> RDNA["DNA rekombinan: memasukkan konstruksi DNA yang dirancang"]
 RDNA --> EDIT["Penyuntingan genom: mengubah lokasi target; hasil bergantung pada metode"]
```

### 1.2 Perangkat DNA rekombinan

Teknologi DNA rekombinan memungkinkan fragmen DNA disambungkan secara in vitro untuk membuat molekul yang dapat bereplikasi dan dipertahankan di dalam sel. Enzim restriksi mengenali dan memotong urutan DNA tertentu; lokasi pengenalan dan ujung yang dihasilkan berbeda-beda, dan tidak semua enzim mengenali urutan palindromik. DNA ligase menyambungkan ujung DNA dengan ikatan kovalen; kofaktornya dapat berupa ATP atau NAD+, bergantung pada enzim. Plasmid dan fag dapat menjadi vektor untuk membawa DNA ke sel inang agar direplikasi atau dipertahankan.

Pada 1973, Stanley Cohen, Annie Chang, Herbert Boyer, dan Robert Helling menyambungkan secara in vitro fragmen hasil pemotongan enzim restriksi dari plasmid yang berbeda, lalu memasukkan plasmid rekombinan yang berfungsi ke *E. coli*. Eksperimen ini menunjukkan bahwa materi genetik dari sumber berbeda dapat digabungkan dan dipertahankan pada bakteri; eksperimen tersebut tidak berarti teknologi umum untuk memindahkan setiap gen tunggal persis sesuai rancangan sudah selesai dibuat. ([Cohen et al., PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 Metode memasukkan DNA ke sel tanaman: Agrobacterium dan bombardemen partikel

Dua metode yang umum untuk memasukkan DNA ke tanaman ialah transfer melalui *Agrobacterium* dan bombardemen partikel. Ketersediaan serta efisiensinya bergantung pada spesies, kultivar, jaringan, dan protokol.

#### ① Transformasi melalui *Agrobacterium tumefaciens*

Sebagian strain *Agrobacterium* memindahkan T-DNA dari plasmid Ti ke sel tanaman dan dapat menyebabkan crown gall. Transformasi memakai strain dan vektor yang telah dihilangkan bagian pemicu tumor; gen sasaran ditempatkan di antara batas T-DNA. Produk gen *vir* membantu membentuk dan memindahkan T-DNA untai tunggal. T-DNA masuk ke inti dan dapat berintegrasi secara acak ke genom; mekanismenya bukan satu jalur sederhana. ([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/), [van Kregten dkk. 2016](https://www.nature.com/articles/nplants2016164))

Riset awal banyak berfokus pada dikotil, tetapi transformasi padi melalui *Agrobacterium* dilaporkan pada 1994. Kini metode ini digunakan pada banyak tanaman, termasuk monokotil. Efisiensi tetap bergantung pada kultivar dan kondisi eksperimen; hasilnya tidak selalu berefisiensi tinggi atau berjumlah salinan rendah. ([Hiei dkk. 1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["Agrobacterium yang direkayasa"] --> TDNA["Pembentukan dan transfer T-DNA"]
TDNA --> NUC["Masuk ke inti dan integrasi acak"]
NUC --> CALLUS["Kultur jaringan dan regenerasi"]
CALLUS --> SELECT["Seleksi dan evaluasi sel transforman"]
```

#### ② Bombardemen partikel (gene gun)

Metode fisik ini mempercepat partikel, sering kali emas atau tungsten berlapis DNA, ke jaringan tanaman. Sanford dan kolega melaporkan bentuk awalnya pada 1987. Jenis partikel, alat, dan kondisinya bervariasi menurut protokol sehingga ukuran atau tekanan tunggal bukan standar universal. Hasil integrasi juga beragam dan dapat berupa sisipan kompleks. Metode ini banyak dipakai untuk transformasi plastida, termasuk kloroplas. ([Sanford dkk. 1987](https://doi.org/10.1080/02726358708904533), [Ye dkk. 1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 Kaset ekspresi
Kaset dapat memuat promotor, urutan pengkode, wilayah terminator/pemrosesan RNA, dan penanda seleksi. Optimasi kodon tidak dengan sendirinya menjamin ekspresi yang lebih tinggi; beberapa desain memungkinkan penanda dihapus kemudian, tetapi hal ini tidak berlaku universal.

---

## Bab 2: Biokimia Sifat Transgenik Utama

### 2.1 Toleransi herbisida: glifosat dan glufosinat

Tanaman toleran herbisida dapat memudahkan pengendalian gulma dalam kondisi penggunaan terdaftar. Efektivitasnya bergantung pada tanaman, gulma, produk, dan aplikasi; ketergantungan berulang pada satu cara kerja dapat menyeleksi gulma resisten.

#### ① Toleransi glifosat

Glifosat menghambat EPSPS pada jalur shikimat yang digunakan tanaman dan banyak mikroorganisme untuk membuat asam amino aromatik. EPSPS memakai S3P dan PEP sebagai substrat. Glifosat berikatan di situs PEP: penghambatannya kompetitif terhadap PEP dan unkompetitif terhadap S3P. Hewan tidak memiliki jalur ini dan memperoleh asam amino dari makanan. ([Studi struktur](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Tanaman Roundup Ready mengekspresikan CP4-EPSPS dari *Agrobacterium* sp. strain CP4. Enzim ini kurang peka terhadap glifosat dan dapat mempertahankan aktivitas, sehingga tanaman toleran saat herbisida digunakan sesuai ketentuan terdaftar; bukan berarti kebal sepenuhnya. ([Studi CP4-EPSPS](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["Fosfoenolpiruvat (PEP)"] & S3P["Shikimat-3-fosfat (S3P)"] --> ENZEnzim EPSPS
GLY["Glifosat"] -. "berikatan di situs PEP dan menghambat" .-> ENZ
ENZ -- "penghambatan mengganggu jalur" --> ARO["sintesis asam amino aromatik menurun"]
CP4["CP4-EPSPS yang dimasukkan"] -- "kurang peka terhadap glifosat" --> BYPASS["Tanaman toleran pada penggunaan terdaftar"]
```

#### ② Toleransi glufosinat

Glufosinat berkaitan dengan fosfinotrisin (PPT) mikroba dan menghambat glutamin sintetase (GS), yang terlibat dalam asimilasi nitrogen tanaman. Hal ini dapat meningkatkan amonia dan menurunkan glutamin. ([Penilaian PAT oleh EPA](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

Gen *pat* dan *bar* yang dimasukkan mengode PAT. Dengan asetil-KoA, PAT mengasetilasi PPT menjadi produk yang tidak menghambat GS. *pat* berasal dari *Streptomyces viridochromogenes* dan *bar* dari *S. hygroscopicus*. ([Penilaian FAO](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 Ketahanan Hama: Protein Cry dari Bacillus thuringiensis

Tanaman Bt menghasilkan protein Cry insektisida yang berasal dari bakteri tanah *Bacillus thuringiensis* dan dapat mengendalikan hama sasaran yang rentan. Bergantung pada tanaman, tekanan hama, dan pengelolaan setempat, tanaman ini dapat mengurangi sebagian penggunaan insektisida kimia. Pengelolaan hama terpadu, pengelolaan resistensi, dan penilaian dampak pada organisme non-target tetap diperlukan. ([EPA tentang tanaman Bt dan pengelolaan resistensi](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

Pada beberapa protein Cry, prekursor kristalin yang tertelan dilarutkan atau diproses di usus tengah serangga sasaran; protein aktif kemudian berinteraksi dengan komponen permukaan sel. Dalam satu studi Cry1Ab, ikatan pada reseptor mirip kadherin membantu pemotongan proteolitik dan pembentukan pra-pori oligomer. Pembentukan pori adalah salah satu model representatif; reseptor dan rinciannya berbeda menurut protein Cry dan spesies sasaran. Gangguan fungsi usus dapat memengaruhi makan dan kelangsungan hidup, tetapi respons serta waktunya tidak berlaku umum bagi semua protein Cry dan serangga. ([Studi primer Cry1Ab](https://pubmed.ncbi.nlm.nih.gov/11904158/))

Keamanan tidak dapat dibuktikan hanya dengan klaim bahwa semua protein langsung dihancurkan asam lambung atau bahwa organisme non-target sama sekali tidak memiliki reseptor terkait. Setiap tanaman dan sifat dinilai berdasarkan toksisitas dan potensi alergen protein yang dimasukkan, komposisi pangan, ekspresi, paparan pangan dan lingkungan, serta dampak relevan pada organisme non-target. ([Panduan EPA untuk penilaian risiko artropoda non-target](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["Larva rentan memakan jaringan tanaman Bt"] --> PROCESS["Aktivasi Cry bergantung pada toksin, serangga, dan kondisi usus"]
 PROCESS --> BIND["Cry aktif dapat mengikat reseptor serangga rentan"]
 BIND --> MODE["Jalur representatif: oligomerisasi dan pori membran"]
 MODE --> EFFECT["Gangguan usus dapat memengaruhi makan dan kelangsungan hidup"]
 MAMMAL["Paparan mamalia: penilaian per kasus"]
```

### 2.3 Ketahanan Virus dan Biofortifikasi
- **Pepaya Rainbow dan SunUp** mengekspresikan gen protein selubung PRSV dan menunjukkan ketahanan terhadap beberapa isolat Hawaii. Pembungkaman gen pascatranskripsi yang bergantung pada kemiripan sekuens berperan; ini bukan kekebalan penuh terhadap semua galur.
- **Beras Emas** dikembangkan agar endosperma menghasilkan β-karoten, provitamin A. Varian *psy* berbeda antara galur awal dan Golden Rice 2; *crtI* berasal dari bakteri. Penilaian keamanan pangan tidak dengan sendirinya membuktikan penurunan defisiensi pada populasi; dampaknya juga bergantung pada konsumsi dan bioavailabilitas.

Sumber: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 Biofortifikasi: Beras Emas

Kekurangan vitamin A merupakan masalah kesehatan masyarakat di sebagian Afrika dan Asia Tenggara. Endosperma beras poles mengandung sangat sedikit β-karoten, suatu provitamin A. WHO memperkirakan 250.000–500.000 anak dengan kekurangan ini menjadi buta setiap tahun. ([WHO](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

Beras Emas dikembangkan agar endosperma padi menghasilkan β-karoten. Galur awal memakai *psy* dari bakung dan *crtI* dari *Pantoea ananatis* (dahulu *Erwinia uredovora*). Beras Emas 2 memakai *psy* jagung untuk meningkatkan karotenoid. CrtI menjalankan reaksi dari fitoena menuju likopena; enzim bawaan padi kemudian dapat mengubah likopena menjadi β-karoten. ([Studi awal](https://pubmed.ncbi.nlm.nih.gov/11880581/), [studi Beras Emas 2](https://www.nature.com/articles/nbt1082))

Tubuh mengubah β-karoten menjadi vitamin A, tetapi jumlah yang tersedia dipengaruhi pengolahan dan pola makan. Health Canada tidak menilai apakah GR2E mengurangi kekurangan pada populasi sasaran. Beras Emas adalah sumber potensial, bukan pengobatan terbukti atau jaminan jumlah tetap per porsi. ([Penilaian GR2E](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["Difosfat geranilgeranil (GGPP)"] -- "psy" --> PHY["Fitoena"]
PHY -- "crtI" --> LYCO["Likopena"]
LYCO -- "enzim padi" --> BETA["β-karoten"]
BETA --> VITA["Vitamin A; ketersediaan dipengaruhi pola makan"]
```

### 2.5 Toleransi kekeringan: jagung MON 87460
Jagung komersial MON 87460 (DroughtGard) mengekspresikan gen *cspB* dari bakteri tanah *Bacillus subtilis*. Protein CSPB pengikat RNA diperkirakan membantu menstabilkan RNA dan mendukung fungsi sel saat stres, tetapi mekanisme rinci toleransi kekeringan pada tanaman ini belum sepenuhnya dipastikan. ([penilaian Badan Inspeksi Pangan Kanada](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

Dalam uji lapangan 2009–2011, hasil biji rata-rata 6% lebih tinggi daripada kontrol konvensional pada kondisi air terbatas. Hal ini berkaitan dengan pertumbuhan daun dan penggunaan air yang lebih rendah sekitar fase keluarnya rambut tongkol, serta perubahan pertumbuhan tongkol dan jumlah biji. Tidak ada perbedaan yang konsisten pada kondisi cukup air. MON 87460 tetap dapat mengalami kehilangan hasil saat kekurangan air, khususnya pada tahap peka seperti pembungaan dan pengisian biji. Bukti tersebut tidak menunjukkan bahwa fotosintesis selalu dipertahankan atau kerusakan akibat kekeringan selalu dicegah. ([studi lapangan](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## Bab 3: Perbedaan Mendasar: GMO Tradisional vs CRISPR

## Bab 3: Penyuntingan Genom Terarah
### 3.1 Perubahan terarah

“GMO konvensional” dan “penyuntingan genom” bukan dua kategori seragam yang saling meniadakan. Di sini dibedakan transformasi umum yang memasukkan DNA dari metode yang mengubah urutan terpilih dengan nuklease terarah. Pada transformasi, lokasi penyisipan dan jumlah salinan mungkin tidak sepenuhnya terkendali; karena itu galur hasilnya diseleksi dan dikarakterisasi. Penyuntingan genom menargetkan wilayah tertentu, tetapi hasil perbaikan bervariasi; perubahan di luar target dan perubahan besar di lokasi target juga mungkin perlu dinilai. ([Penilaian EFSA atas tanaman hasil penyuntingan genom](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| Kriteria | Transformasi umum dengan DNA yang dimasukkan | Contoh penyuntingan genom terarah |
| :--- | :--- | :--- |
| **Rancangan perubahan** | Menambahkan urutan atau sifat melalui DNA yang dimasukkan; lokasi penyisipan mungkin sulit dikendalikan, bergantung pada metodenya. | Mengubah wilayah terpilih dengan nuklease atau alat lain. SDN-1/2/3 berbeda dalam penggunaan templat dan penyisipan DNA. |
| **DNA asing** | DNA yang dimasukkan sering tetap ada pada galur akhir; cisgenesis dari donor yang kompatibel secara seksual juga mungkin. | Beberapa metode tidak menggunakan DNA asing, tetapi cara pengantaran dan pemuliaan memengaruhi apa yang tersisa. Galur akhir perlu diperiksa. |
| **Sifat perubahan** | Lokasi penyisipan, jumlah salinan, dan ekspresi dapat berbeda antargalur dan dikarakterisasi untuk tiap galur. | Beberapa suntingan bertipe perubahan yang juga dapat muncul secara alami atau melalui pemuliaan konvensional, tetapi mutasi tertentu dan dampak biologisnya tidak otomatis sama. |
| **Deteksi dan asal** | Urutan yang dimasukkan atau sambungan penyisipannya sering dapat dideteksi jika diketahui. | Urutan saja mungkin tidak mengungkap cara varian kecil dibuat. Kemampuan mendeteksi dan menentukan asal adalah dua hal berbeda; catatan dan validasi juga penting. |

Suntingan terarah tidak berarti semua hasil dapat diprediksi sempurna atau metodenya menjamin keamanan. Penilaian perlu mempertimbangkan produk akhir dan tujuan penggunaannya.

### 3.2 ZFN, TALEN, dan CRISPR-Cas
ZFN dan TALEN mengenali target dengan protein, sedangkan CRISPR-Cas memakai RNA pemandu. SpCas9 umumnya memerlukan PAM seperti NGG; Cas lain memiliki persyaratan berbeda.


Nuklease ini memotong lokasi DNA terpilih, lalu perbaikan sel menghasilkan perubahan. Setiap penerapan perlu menilai rancangan, pengantaran, efisiensi, dan perubahan yang tidak diinginkan; spesifisitas tidak selalu terjamin. Studi tahun 2012 menunjukkan Cas9 dari sistem CRISPR bakteri sebagai enzim pemotong DNA yang dapat diprogram dengan RNA.
Sumber: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 Kategori SDN dan regulasi

Kategori SDN menjelaskan rancangan penyuntingan dengan nuklease terarah, tetapi tidak selalu berpadanan satu per satu dengan kategori hukum tiap yurisdiksi.

| Kategori | Templat perbaikan | Hasil umum | Catatan |
| :--- | :--- | :--- | :--- |
| **SDN-1** | Tidak ada | Perbaikan pada lokasi potong dapat menghasilkan sisipan atau delesi kecil. | Ukurannya bervariasi; periksa apakah DNA pengantaran masih ada pada galur akhir. |
| **SDN-2** | Templat pendek | Perubahan kecil yang dipandu templat. | Periksa jenis templat dan urutan akhir. |
| **SDN-3** | Fragmen DNA lebih besar | Penyisipan urutan DNA pada lokasi terpilih. | Hasil dapat cisgenik atau transgenik menurut asal dan rancangan urutannya. |

Aturan berbeda menurut yurisdiksi, produk akhir, DNA tersisa, dan tujuan penggunaan. UE mengadopsi aturan tanaman hasil mutagenesis terarah dan cisgenesis pada 17 Juni 2026; aturan berlaku sejak 16 Juli 2026 dan diterapkan mulai 17 Juli 2028. Sampai saat itu, aturan GMO yang ada tetap berlaku; aturan pelaksanaan masih disiapkan. ([Komisi Eropa: peraturan](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

Jepang menerbitkan notifikasi pangan hasil penyuntingan genom, termasuk tomat dengan GABA lebih tinggi dan ikan kakap merah dengan bagian yang dapat dimakan lebih banyak. Notifikasi atau perubahan komposisi tidak dengan sendirinya membuktikan manfaat kesehatan. ([Daftar Kementerian Kesehatan Jepang](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 Penyuntingan Basa dan Prime Editing
Penyunting basa umumnya menargetkan perubahan C→T atau A→G tanpa sengaja membuat patahan untai ganda; nick satu untai, perubahan tetangga dalam jendela edit, dan efek di luar target tetap mungkin. Prime editing menggabungkan Cas9 nickase, transkriptase balik, dan pegRNA untuk membuat substitusi, insersi, atau delesi; efisiensi serta produk samping berbeda menurut organisme dan target.

Sumber: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 Contoh dan Batasan
Jepang menerbitkan notifikasi tomat tinggi GABA dan ikan hasil penyuntingan dengan perubahan pertumbuhan atau porsi yang dapat dimakan; kenaikan suatu komponen tidak membuktikan manfaat klinis. Pada 2016, USDA-APHIS menyatakan jamur anti-pencokelatan yang dijelaskan dalam pengajuan tertentu tidak diatur berdasarkan aturan hama tanaman yang saat itu dikelola badan tersebut; ini bukan persetujuan keamanan global. Riset pengurangan alergen tertentu tidak membuktikan pangan bebas alergen atau aman bagi semua pasien; penyakit celiac bukan alergi gandum biasa.

Sumber: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## Bab 4: Tren Budidaya Global dan Dampak Sosial-Ekonomi
ISAAA melaporkan bahwa pada 2024 lebih dari 20 tanaman bioteknologi/GM dibudidayakan di 31 negara; Amerika Serikat mencatat area terbesar, 79,9 juta hektar. Angka ini berasal dari seri data tertentu dan tidak dapat langsung dibandingkan dengan estimasi yang memakai definisi atau cakupan tanaman berbeda. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/); [ringkasan ISAAA 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

Untuk 1996–2020, PG Economics memperkirakan kenaikan kumulatif pendapatan petani sebesar US$261,3 miliar; laporan itu mengatribusikan 72% pada kenaikan hasil/produksi dan 28% pada penghematan biaya. Untuk periode yang sama, laporan memperkirakan penggunaan bahan aktif pestisida 748,6 juta kg (7,2%) lebih rendah serta EIQ 17,3% lebih rendah dibandingkan skenario tanaman konvensional yang dimodelkan. Angka tersebut merupakan estimasi berdasarkan metode dan asumsi laporan, bukan dampak universal yang diukur di semua tempat. Tanpa olah tanah tidak terbatas pada sistem GM, dan dampak karbon serta tanah bergantung pada lokasi dan pengelolaan. ([laporan PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf); [analisis pestisida yang ditelaah sejawat](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Konsentrasi pasar benih berbeda menurut tanaman, negara, tahun, dan definisi pasar. Aturan untuk menanam kembali benih hasil panen bergantung pada hukum nasional, perlindungan varietas atau paten, dan syarat pembelian; tidak ada larangan tunggal yang berlaku bagi semua petani dan benih GM. ([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html); [FAQ UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## Bab 5: Penilaian Keamanan Pangan dan Konsensus Ilmiah
**Kesetaraan Substansial**: Setiap pangan dinilai satu per satu dengan pembanding konvensional yang sesuai, termasuk perubahan yang disengaja maupun tidak disengaja. Perbandingan ini bukan jaminan otomatis bahwa risiko tidak ada.
**Toksisitas dan alergenisitas**: Data serta pengujian tambahan bergantung pada produk dan sifatnya. Penilaian alergenisitas menggabungkan beberapa bukti; pencarian sekuens atau uji pepsin saja tidak dapat memastikan alergi. Tidak ada aturan universal bahwa protein harus terurai sempurna dalam dua menit.
**Membaca bukti**: Laporan National Academies AS tahun 2016 tidak menemukan bukti kuat bahwa risiko kesehatan manusia berbeda antara tanaman rekayasa genetika yang tersedia saat itu dan tanaman konvensional, sambil mengakui keterbatasan dalam mendeteksi efek halus atau jangka panjang. WHO menekankan penilaian tiap pangan secara kasus per kasus, bukan generalisasi untuk semua pangan GM.
- **Cara menafsirkan dua studi yang sering dikutip**: Royal Society menilai studi kentang Pusztai memiliki kelemahan metodologis dan tidak mendukung kesimpulan; artikel Séralini ditarik pada 2013 karena datanya dinilai tidak konklusif dan kesimpulannya tidak andal. Hal ini bukan bukti penipuan dan tidak dapat digeneralisasi untuk semua pangan transgenik.

---

## Bab 6: Penilaian Risiko Ekologis dan Biosafety
- **Protokol Cartagena**: Prosedur persetujuan berdasarkan informasi awal umumnya berlaku sebelum perpindahan lintas batas pertama yang disengaja untuk pelepasan LMO ke lingkungan negara pengimpor. Pangan/pakan, pemrosesan, transit, dan penggunaan tertutup memiliki ketentuan atau pengecualian berbeda.
- **Organisme non-target**: Penilaian di AS memperkirakan risiko terhadap populasi kupu-kupu monarch dari serbuk sari beberapa event jagung Bt rendah atau dapat diabaikan dalam kondisi yang diteliti. Ini bukan kesimpulan umum untuk semua event, serangga, atau wilayah.
- **Aliran gen**: Persilangan bergantung pada spesies tanaman, kerabat yang kompatibel, dan lokasi. Tanaman canola liar dan persilangan telah ditemukan; frekuensi serta dampak ekologisnya perlu dinilai terpisah. Jarak isolasi berbeda-beda.
- **Pengelolaan resistensi**: Penggunaan berulang herbisida dengan cara kerja serupa dapat menyeleksi gulma resisten. Refuge non-Bt dapat memperlambat resistensi dengan asumsi tertentu, tetapi tidak menjamin pencegahan; ketentuan berbeda menurut sifat, hama, dan wilayah.

## Bab 7: Perbandingan Sistem Regulasi

### 4.1 Indikator adopsi menurut ISAAA

Laporan dan ringkasan ISAAA menyatakan bahwa lebih dari 20 tanaman biotek/GM dibudidayakan di 31 negara pada 2024. Amerika Serikat melaporkan area terbesar, 79,9 juta hektare. Angka ini berasal dari rangkaian pelaporan tertentu untuk 2024 dan tidak dapat dibandingkan langsung dengan estimasi yang memakai definisi atau cakupan tanaman berbeda. Luas dan pangsa tanaman tahun 2019 yang disebut kemudian adalah data historis, bukan tingkat adopsi terkini. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/), [ringkasan 2024 menurut tanaman dan negara](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 Negara produsen utama

Ringkasan ISAAA tahun 2024 mencantumkan Brasil, Argentina, India, dan Kanada setelah Amerika Serikat sebagai produsen utama. Luas lahan, komposisi tanaman, dan pangsa adopsi harus dikaitkan dengan tahun serta seri data tertentu. Peringkat pada satu tahun tidak membuktikan bahwa suatu sifat mutlak diperlukan dalam sistem pertanian negara tersebut atau menjelaskan motif kebijakannya. Mengelompokkan Eropa sebagai satu pola juga mengabaikan perbedaan negara, tanaman, dan penggunaan yang disetujui. ([Ringkasan ISAAA 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 Penilaian produktivitas, ekonomi, dan olah tanah konservasi

Laporan PG Economics memperkirakan kenaikan kumulatif pendapatan petani sebesar US$261,3 miliar selama 1996–2020: 72% dikaitkan dengan kenaikan hasil/produksi, termasuk kedelai tanam kedua di Amerika Selatan, dan 28% dengan penghematan biaya. Dibandingkan skenario model tanaman konvensional, laporan itu juga memperkirakan penggunaan bahan aktif pestisida 748,6 juta kg (7,2%) lebih rendah serta EIQ turun 17,3%. Angka ini adalah estimasi berdasarkan metode dan asumsi laporan, bukan dampak terukur universal atau angka konsensus independen. ([Laporan PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf), [analisis penggunaan pestisida yang ditelaah sejawat](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Tanaman toleran herbisida dapat memengaruhi pengendalian gulma dan pilihan olah tanah. Namun, penerapan olah tanah konservasi atau tanpa bajak juga bergantung pada tanaman, wilayah, pengelolaan, dan tekanan gulma. Tanpa olah tanah bukan praktik khusus sistem GM; dampak karbon tanah dan gas rumah kaca pun bergantung pada kondisi setempat.

### 4.4 Konsentrasi agribisnis dan kedaulatan benih

Pembahasan konsentrasi pasar benih dan sifat tanaman perlu menyebut tanaman, negara, tahun, serta apakah benih simpanan petani termasuk dalam pasar. Analisis OECD tahun 2018 yang terutama memakai data 2016 menemukan tingkat konsentrasi berbeda menurut tanaman dan negara; pasar sifat GM dapat lebih terkonsentrasi daripada pasar benih. Analisis itu tidak mendukung klaim global terkini bahwa empat perusahaan menguasai sebagian besar benih dan pestisida. ([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

Hak menanam kembali benih hasil panen bergantung pada hukum nasional, cakupan perlindungan varietas atau paten, syarat pembelian, dan jenis tanaman. Pengecualian benih simpanan petani dalam UPOV bersifat opsional bagi anggota dengan syarat tertentu; tidak ada satu aturan untuk semua petani atau benih GM. Mahkamah Agung AS memutus perkara tertentu tentang perbanyakan benih berpaten tanpa izin. Harga, pilihan, varietas lokal, dan otonomi petani tetap menjadi isu kebijakan, tetapi adopsi GM saja tidak berarti semua petani wajib membeli benih dan pestisida dari satu perusahaan setiap tahun. ([FAQ UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/), [putusan AS](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 Kesepadanan substansial dan penilaian kasus per kasus

Pedoman Codex membandingkan pangan dari tanaman dengan DNA rekombinan dengan pembanding konvensional yang sesuai, serta menelaah perubahan yang disengaja maupun tidak disengaja. Perbandingan ini merupakan titik awal penilaian keamanan, bukan kesimpulan otomatis bahwa pangan aman hanya karena serupa dan bukan bukti risiko nol. Toksisitas, kemungkinan alergenisitas, komponen penting secara gizi, dan kestabilan materi genetik yang dimasukkan dinilai berdasarkan data khusus produk. ([Pedoman Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf), [ikhtisar WHO](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 Penilaian toksisitas, alergenisitas, dan komposisi

Bukti dan pengujian tambahan bergantung pada sifat yang dimasukkan, tujuan penggunaan pangan, dan pengetahuan yang tersedia. Tidak ada rangkaian uji toksisitas akut yang sama untuk semua pangan GM, dan prosesnya bukan urutan uji seragam seperti pengembangan obat.

Potensi alergi dari protein baru dinilai dengan beberapa bukti: organisme sumber, kemiripan dengan alergen yang diketahui, serta sifat seperti daya cerna dan kestabilan terhadap panas. Pencarian kemiripan urutan dan uji pencernaan pepsin merupakan petunjuk, bukan prediktor alergi yang berdiri sendiri. Tidak ada aturan universal bahwa semua protein harus terurai sempurna dalam dua menit pada pH 1,2. Jika relevan, nutrien dan senyawa toksik atau antinutrisi khas tanaman juga dibandingkan. ([Pedoman Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 Membaca bukti ilmiah

Laporan National Academies AS tahun 2016 tidak menemukan bukti kuat tentang perbedaan risiko kesehatan manusia antara tanaman hasil rekayasa genetika yang saat itu dipasarkan dan tanaman hasil pemuliaan konvensional. Laporan tersebut juga mengakui keterbatasan dalam mendeteksi dampak halus atau jangka panjang. WHO menyatakan pangan GM yang kini dipasarkan telah melalui penilaian keamanan, tetapi setiap pangan tetap perlu dinilai secara kasus per kasus. Temuan itu bukan jaminan tanpa syarat untuk semua tanaman dan sifat. ([National Academies 2016](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report), [WHO](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 Hal yang dapat dan tidak dapat ditunjukkan oleh studi Pusztai dan Séralini

Kedua studi sering disebut dalam perdebatan keamanan pangan GM; hasil dan batasannya perlu dibedakan:
- **Studi kentang GM Pusztai:** hasil pemberian pakan kepada tikus diterbitkan sebagai surat penelitian di *The Lancet* pada 1999. Royal Society menilai desain, pelaksanaan, dan analisisnya memiliki beberapa kelemahan, menyatakan kesimpulan tidak semestinya ditarik, dan tidak menemukan bukti meyakinkan tentang dampak buruk kentang yang diuji. Satu studi tidak dapat digeneralisasi ke semua pangan GM. Tinjauan itu tidak membuktikan artikel ditarik atau kekurangan protein menjadi satu-satunya penjelasan. ([Royal Society](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1), [PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **Studi jagung NK603 Séralini:** artikel 2012 melaporkan tumor dan kematian pada tikus yang diberi NK603 dan/atau Roundup. Jurnal menariknya pada 2013 setelah editor menilai datanya tidak konklusif dan kesimpulannya tidak dapat diandalkan. EFSA menilai kelompok perlakuan terlalu kecil untuk menyimpulkan kanker atau kematian jangka panjang. Kritik ini tidak membuktikan jagung GM menyebabkan tumor ataupun adanya penipuan. ([Pemberitahuan penarikan](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html), [EFSA](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1 Protokol Cartagena dan keanekaragaman hayati

Protokol Cartagena menyediakan kerangka internasional untuk menangani kemungkinan dampak perpindahan lintas batas organisme hidup termodifikasi (LMO) terhadap keanekaragaman hayati. Prosedur Persetujuan Atas Dasar Informasi Awal umumnya berlaku sebelum perpindahan lintas batas pertama yang disengaja untuk pelepasan ke lingkungan Pihak pengimpor. Ketentuan atau pengecualian lain berlaku bagi LMO untuk pangan/pakan langsung, pemrosesan, transit, atau penggunaan terkendali. Pengawasan budidaya dan impor domestik bergantung pada tanaman, tujuan, dan aturan nasional. ([Pasal 7](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07), [FAQ](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["Pokok penilaian risiko lingkungan"]
BIO --> NT["Dampak pada organisme non-target dan paparan nyata"]
BIO --> GF["Aliran gen lewat serbuk sari/benih dan kemungkinan persilangan"]
BIO --> RES["Evolusi resistensi gulma dan hama dalam praktik pengelolaan"]
NT --> MON["Serbuk sari jagung Bt: nilai menurut sifat dan wilayah"]
GF --> ISO["Langkah koeksistensi sesuai tanaman dan kondisi lokal"]
RES --> REF["Refugia dan langkah pengelolaan resistensi lain"]
```

### 6.2 Serangga non-target: serbuk sari jagung Bt dan kupu-kupu monarch

Studi laboratorium tahun 1999 melaporkan dampak pada larva monarch yang memakan milkweed berlapis serbuk sari jagung Bt, sehingga mendorong penilaian lanjutan atas risiko bagi organisme non-target. Riset AS berikutnya menunjukkan kadar dan toksisitas racun dalam serbuk sari berbeda antar-event Bt; jumlah dan waktu paparan juga bervariasi menurut lokasi. Penilaian AS atas event komersial utama menyimpulkan risiko pada tingkat populasi rendah atau dapat diabaikan dalam kondisi yang diteliti. Ini bukan berarti serbuk sari Bt tidak berbahaya bagi semua serangga atau tidak berisiko pada setiap tanaman dan wilayah. ([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm), [National Academies](https://www.nationalacademies.org/read/10258/chapter/7))

Tanaman Bt dapat mengurangi insektisida spektrum luas pada sebagian sistem produksi. Dampak pada organisme non-target dan keanekaragaman hayati bergantung pada tanaman, hama sasaran, wilayah, habitat, dan cara pengendalian alternatif; tidak ada bukti peningkatan yang seragam di semua lahan.

### 6.3 Aliran gen dan persilangan

Terjadinya aliran gen melalui serbuk sari atau benih, serta arti dampaknya, bergantung pada biologi tanaman, kerabat liar yang kompatibel, ekologi setempat, dan praktik budidaya maupun transportasi. Jika tidak ada kerabat liar yang kompatibel, aliran gen ke kerabat tersebut tidak terjadi; penyerbukan silang dengan varietas non-GM dari tanaman yang sama dan pencampuran benih merupakan kemungkinan terpisah. Kedelai perlu konteks wilayah karena kerabat liarnya, *Glycine soja*, terdapat di Asia Timur termasuk Jepang.

Kanola (*Brassica napus*) dapat bersilang dengan kanola budidaya lain dan beberapa kerabat liar; benih yang tumpah saat diangkut dapat tumbuh menjadi tanaman feral. Frekuensi aliran gen dan dampak ekologis jika sifat toleransi herbisida menetap adalah dua hal berbeda. Jarak isolasi dan langkah koeksistensi bervariasi menurut tanaman, wilayah, tujuan, dan aturan nasional; tidak ada satu jarak wajib secara hukum untuk semua penanaman. ([Penilaian kanola USDA-APHIS](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 Gulma resisten herbisida dan pengelolaan resistensi Bt

#### ① Gulma resisten herbisida

Ketergantungan berulang pada herbisida yang sama atau sedikit cara kerja dapat menyeleksi gulma resisten. Gulma resisten glifosat ditemukan di wilayah penanaman tanaman toleran; pada Palmer amaranth, peningkatan jumlah salinan gen EPSPS merupakan salah satu mekanisme resistensi. Resistensi dipengaruhi praktik pengendalian dan tekanan seleksi, bukan sifat tanaman saja. Tumpukan toleransi herbisida tidak mencegah resistensi dengan sendirinya; pengelolaan terpadu dapat memadukan cara kerja berbeda, rotasi tanaman, tanaman penutup, dan pengendalian mekanis. ([National Academies 2016](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Resistensi hama Bt dan refugia

Refugia non-Bt menyediakan serangga rentan yang dapat kawin dengan serangga resisten dan memperlambat penyebaran resistensi. Model sederhana dosis-tinggi/refugia mengasumsikan, antara lain, resistensi jarang dan resesif, Bt cukup mengendalikan heterozigot, serta serangga rentan dari refugia kawin dengan penyintas resisten. Hasilnya berubah jika asumsi, hama, atau sifatnya berbeda.

Ukuran, lokasi, dan tanaman refugia bergantung pada hama sasaran, sifat Bt, dan aturan lokal. Persyaratan EPA AS saat ini bervariasi menurut tanaman dan sifat, misalnya 5%, 10%, 20%, atau 50%. Refugia bukan jaminan pencegahan permanen; efektivitasnya bergantung pada rancangan, kepatuhan, dan pemantauan. ([Persyaratan EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated), [makalah EPA](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 Amerika Serikat: kewenangan tiap lembaga
Kerangka Koordinasi federal tahun 1986 membagi pengawasan menurut tujuan penggunaan dan undang-undang yang berlaku. USDA-APHIS menangani organisme hasil rekayasa tertentu yang dapat berisiko bagi kesehatan tanaman. FDA terutama bertanggung jawab atas keamanan pangan dan pakan; konsultasi varietas tanaman baru bersifat sukarela dan tidak ada persetujuan awal FDA yang berlaku umum untuk semua varietas baru. EPA mengatur pelindung yang diproduksi tanaman (PIP), seperti protein Bt tertentu, berdasarkan hukum pestisida. Karena itu, menyebut seluruh sistem AS sekadar “berbasis produk” kurang tepat.

Pengadilan federal membatalkan aturan SECURE USDA tahun 2020 pada 2 Desember 2024. APHIS melanjutkan kembali perizinan dan proses terkait pada 2025. Aturan yang dibatalkan itu tidak boleh disebut masih berlaku atau sebagai pengecualian umum bagi semua tanaman SDN-1.

### 7.2 Uni Eropa: hukum GMO saat ini dan Regulasi NGT 2026
Hukum GMO Uni Eropa, termasuk Directive 2001/18/EC, juga mempertimbangkan metode yang digunakan untuk memperoleh organisme. Pada 2018, Mahkamah Uni Eropa memutuskan bahwa organisme dari teknik mutagenesis baru pada umumnya tercakup hukum GMO, dengan pengecualian bagi teknik yang telah lama digunakan secara konvensional dan memiliki rekam jejak keamanan panjang.

Regulasi (EU) 2026/1388 mulai berlaku pada 16 Juli 2026 dan akan diterapkan mulai 17 Juli 2028. Sampai saat itu, tanaman serta pangan/pakan yang tercakup dan dihasilkan melalui mutagenesis terarah atau cisgenesis tetap tunduk pada aturan GMO yang berlaku. Regulasi baru membentuk kategori berbeda untuk NGT tertentu; bukan berarti semua tanaman SDN-1 sudah dikecualikan.

### 7.3 Jepang: keputusan lingkungan, pangan, dan label terpisah
Menurut Undang-Undang Cartagena Jepang, klasifikasi organisme hasil penyuntingan genom antara lain bergantung pada apakah asam nukleat yang diproses di luar organisme masih tersisa setelah penyuntingan. Organisme tanpa sisa asam nukleat tersebut dianggap berada di luar cakupan LMO undang-undang itu. Untuk urusan pertanian dan lingkungan, otoritas meminta informasi dari pengembang dan meninjaunya sebelum dipublikasikan; hal ini bukan kewajiban hukum pemberitahuan awal yang seragam bagi setiap organisme hasil penyuntingan.

Dalam prosedur keamanan pangan Jepang saat ini, pengembang berkonsultasi dengan Badan Urusan Konsumen sebelum pemberitahuan; produk yang diwajibkan untuk diberitahukan harus dilaporkan sebelum dipasarkan. Pangan yang tercakup dalam aturan DNA rekombinan memerlukan penilaian keamanan. Pelabelan merupakan sistem terpisah: pangan hasil penyuntingan yang diklasifikasikan di luar teknologi DNA rekombinan tidak termasuk label GMO wajib; informasi tambahan dari perusahaan bersifat sukarela.

Aturan dapat berubah; periksa sumber resmi untuk keputusan tiap produk: [APHIS dan SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations), [FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties), [EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants), [Komisi Eropa](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en), [MAFF Jepang](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html), dan [CAA Jepang](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf)。

---

Sumber: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## Bab 8: Psikologi Konsumen, Pelabelan, dan Komunikasi Sains

### 8.1 Persepsi risiko tidak hanya ditentukan oleh probabilitas
Orang juga mempertimbangkan tingkat keparahan dampak, pilihan dan kendali yang dirasakan, kebiasaan, kepercayaan pada lembaga, serta pembagian manfaat dan beban. Riset persepsi risiko menggambarkan faktor-faktor ini; riset itu tidak membuktikan bahwa orang yang khawatir umumnya tidak rasional atau bias. Dalam pembahasan pangan hasil rekayasa genetika, bukti keamanan produk tertentu perlu dibedakan dari isu kepercayaan, etika, dan kebijakan pertanian.

### 8.2 Bahasa bernada dan klaim “Non-GMO”
Istilah merendahkan seperti “Frankenfood” dapat menyederhanakan teknologi kompleks menjadi gambaran menyeramkan atau tidak alami. Semua pihak sebaiknya tidak menebak motif lawan atau menuduh organisasi dan perusahaan melakukan pelanggaran tanpa bukti. Klaim “Non-GMO” menjelaskan produk menurut standar label/verifikasi tertentu dan bahan yang dicakup; klaim itu sendiri tidak membuktikan bahwa produk lebih aman daripada pangan sebanding.

### 8.3 Label sukarela di Jepang
Aturan label GMO sukarela Jepang berubah mulai 1 April 2023. Untuk kedelai, jagung, dan pangan olahannya, pengelolaan pemisahan yang menjaga campuran tak disengaja pada atau di bawah 5% dapat dinyatakan. Klaim “bukan hasil rekayasa genetika” memerlukan catatan pemisahan dan verifikasi ilmiah bahwa kedelai atau jagung yang dicakup tidak mengandung tanaman GMO. Aturan 5% tidak berlaku seragam bagi semua tanaman lain.

### 8.4 Komunikasi sains dengan konteks
Pengetahuan dapat memengaruhi sikap, tetapi tidak menentukannya sendiri; konteks sosial dan kelembagaan juga berperan. Komunikasi sebaiknya membuka ruang pertanyaan serta menjelaskan bukti, batas, ketidakpastian, manfaat, dan peran regulasi. Efek “backfire” bukan aturan umum: eksperimen koreksi tidak menemukan peningkatan ketergantungan pada informasi keliru dalam kondisi biasa; hasilnya beragam ketika skeptisisme terhadap koreksi sengaja ditimbulkan.

Sumber: [persepsi risiko](https://doi.org/10.1126/science.3563507), [risiko dan perasaan](https://doi.org/10.1111/j.0272-4332.2004.00433.x), [pengetahuan dan sikap](https://doi.org/10.1177/0963662504042690), [eksperimen koreksi](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/), [aturan label Jepang](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/)。

---

## Bab 9: Iklim, Ketahanan Pangan, dan Riset Pertanian

### 9.1 Populasi dan permintaan pangan
PBB memproyeksikan sekitar 9,7 miliar penduduk pada 2050. Proyeksi FAO tahun 2017 memperkirakan bahwa untuk memenuhi permintaan, produksi pangan, pakan, dan biofuel pada 2050 perlu sekitar 50% lebih tinggi dibanding 2012. Angka berubah menurut tahun dasar dan ukuran yang digunakan; ini bukan target minimum produksi yang berlaku universal.

### 9.2 Dampak iklim pada tanaman
IPCC menilai perubahan iklim telah memengaruhi produksi tanaman, sementara panas ekstrem dan kekeringan meningkatkan risiko hasil panen. Dampak berbeda menurut tanaman, wilayah, tahap pertumbuhan, air, tanah, dan adaptasi. Satu ambang suhu tidak menggambarkan kerusakan panas saat berbunga pada semua tanaman; jangan pula menggeneralisasi persentase tetap lahan irigasi yang menjadi tidak dapat ditanami akibat salinitas.

### 9.3 Padi C4: sasaran dan status riset
Peneliti berupaya memasukkan jalur biokimia dan anatomi daun yang terkait fotosintesis C4 ke tanaman C3 seperti padi. Kenaikan hasil dan efisiensi air yang dipaparkan Proyek Padi C4 adalah sasaran atau prediksi, bukan hasil umum yang telah dicapai oleh padi C4 lengkap. Prototipe metabolik dan anatomi parsial telah dilaporkan; menggabungkan sifat tersebut secara stabil dan membuktikan manfaat agronomis di lapangan masih menjadi tantangan.

### 9.4 Pupuk nitrogen dan fiksasi biologis
Produksi amonia memakai sekitar 2% konsumsi energi final dunia dan menjadi dasar pupuk nitrogen mineral. Pengelolaan nitrogen yang buruk juga berdampak pada iklim dan mutu air. Peneliti menguji pemindahan mekanisme simbiosis legum-rhizobium ke serealia dan penggunaan mikroba pemfiksasi nitrogen. Serealia belum menjadi bebas pupuk; hasil produk mikroba berbeda menurut tanaman, tanah, iklim, pengelolaan, dan rancangan uji.

### 9.5 Adaptasi terhadap kekeringan dan salinitas
Sifat stomata, akar, serta transport ion diteliti melalui pemuliaan dan rekayasa genetika. Toleransi bergantung pada lingkungan dan tahap pertumbuhan serta dapat mengurangi hasil atau pertumbuhan. Satu gen tidak otomatis membuat tanaman tahan kekeringan atau siap diairi air laut; kinerja lapangan dan dampak lingkungan perlu diuji.

Sumber: [proyeksi populasi PBB](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022), [FAO](https://www.fao.org/3/i6583e/i6583e.pdf), [IPCC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/), [sasaran Proyek Padi C4](https://c4rice.com/project-goal/), [pembaruan proyek](https://c4rice.com/our-news/), dan [IEA tentang amonia](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary).

---

## Bab 10: Penyuntingan Genom dan Molecular Farming

### 10.1 Domestikasi de novo tanaman liar
Peneliti menggunakan CRISPR untuk menyunting beberapa lokus terkait domestikasi pada tomat liar, dengan tujuan menambahkan sifat budidaya sambil mempertahankan sebagian ciri liar yang berguna. Dua studi pada 2018 melaporkan perubahan pada sifat seperti ukuran dan jumlah buah serta arsitektur tanaman. Pada aksesi yang diuji, sebagian keturunan hasil penyuntingan juga mempertahankan ketahanan terhadap penyakit atau toleransi garam. Ini merupakan bukti konsep, bukan bukti bahwa varietas komersial yang setara dengan tomat modern selesai dibuat dalam satu generasi. Hasil, mutu, dan kestabilan masih perlu diuji melalui pemuliaan dan uji lapangan lanjutan.

### 10.2 Molecular farming: produksi protein dalam tanaman
Molecular farming menggunakan tanaman atau sel tanaman untuk menghasilkan protein farmasi atau pangan. Ini salah satu platform produksi yang mungkin, tetapi tidak otomatis lebih cepat atau lebih murah daripada metode yang ada. Pemurnian, konsistensi manufaktur, penilaian keamanan dan efektivitas, persetujuan regulasi, serta peningkatan skala tetap menjadi tantangan.

Kanada mengizinkan Covifenz, vaksin COVID-19 yang dibuat dengan partikel mirip virus dari tanaman, pada 2022; izin tersebut dibatalkan atas permintaan sponsor pada Maret 2023. Kemampuan memproduksi sesuatu di tanaman dan ketersediaan produk secara berkelanjutan adalah dua hal berbeda. Antibodi dan protein pangan yang diproduksi di tanaman juga memerlukan penilaian khusus untuk setiap produk.

Sumber: [domestikasi de novo tomat liar (Zsögön et al., 2018)](https://www.nature.com/articles/nbt.4272), [penyuntingan tomat liar (Li et al., 2018)](https://www.nature.com/articles/nbt.4273), dan [Health Canada: status izin Covifenz](https://covid-vaccine.canada.ca/covifenz/product-details).
---

## Kesimpulan: Akal Sehat Ilmiah dan Keberlanjutan Bumi

Bioteknologi tanaman menyediakan metode untuk meneliti dan mengembangkan sifat yang mungkin sulit dicapai melalui pendekatan pemuliaan lain. Namun, karakteristik dan manfaat yang dihasilkan bergantung pada tanaman, sifat, lingkungan, dan kondisi budidaya. Karena itu, keamanan dan dampak lingkungan perlu dinilai untuk setiap produk dan tujuan penggunaannya, lalu dipantau setelah diperkenalkan. Tantangan ketahanan pangan, iklim, dan keberlanjutan memerlukan gabungan pemuliaan tanaman, praktik pertanian, akses yang adil, dan perlindungan ekosistem.

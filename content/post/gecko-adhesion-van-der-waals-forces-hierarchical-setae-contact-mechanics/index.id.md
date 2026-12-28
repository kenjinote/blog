---
title: "Mengapa Tokek Bisa Berjalan Terbalik di Langit-Langit Kaca: Gaya Van der Waals, Seta Nano Hierarkis, dan Mekanika Kontak"
description: "Bagaimana tokek bergerak di dinding kaca dan langit-langit tanpa lem atau isapan. Artikel ini membahas gaya dispersi London, struktur hierarkis seta dan spatula, mekanika kontak JKR, adhesi berarah, serta gerakan jari berdasarkan eksperimen dan model."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Sains"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. Dari Perbandingan Kuno ke Mekanika Adhesi Modern

Dalam *Historia Animalium* Buku IX, Bab 9, Aristoteles (384–322 SM) menggambarkan burung pelatuk yang berlari naik-turun pada pohon, bahkan dengan kepala menghadap ke bawah, lalu membandingkannya dengan kadal tokek. Subjek bagian itu adalah burung pelatuk; teks tersebut bukan uraian langsung tentang tokek yang berlari terbalik. Di sini bagian itu dikutip sebagai perbandingan kuno ([terjemahan bahasa Inggris, Buku IX, Bab 9](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)).

Tokek (*Gekko gecko*) merupakan spesies berukuran besar; ukuran tubuh berbeda menurut jenis kelamin dan individu. Studi pemanjatan vertikal pada spesies lain, *Hemidactylus garnotii*, melaporkan kecepatan maksimum $0,77\,\text{m/s}$ dan frekuensi langkah $15\,\text{Hz}$. Studi lain melaporkan interval langkah tipikal sekitar $20\,\text{ms}$. Kecepatan dan pola berjalan berbeda menurut spesies serta kondisi, sehingga angka tersebut bukan nilai universal ([pemanjatan vertikal](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adhesi dan pelepasan jari kaki](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Bantalan jari tokek menggunakan adhesi kering melalui seta berkeratin, bukan lem cair. Perkiraan sekitar $130\,\text{kgf}$ yang sering dikutip mengasumsikan sekitar 6,5 juta seta pada seekor tokek tokay melekat serentak dengan gaya maksimum. Ini adalah ekstrapolasi teoretis, bukan demonstrasi bahwa tokek benar-benar dapat menopang beban tersebut; gaya sebenarnya bergantung pada jumlah seta yang menyentuh permukaan dan orientasinya ([Autumn & Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Bagaimana tokek memanjat permukaan vertikal dan beralih cepat antara melekat dan terlepas? Bagian berikut membahas gaya van der Waals, mekanika kontak, dan gerakan jari kaki, sambil membedakan perkiraan gaya teoretis dari kinerja yang diamati.

## 2. Menilai Hipotesis Adhesi Berdasarkan Hasil Eksperimen

Berbagai penjelasan adhesi tokek mencakup isapan, sekresi, gesekan sederhana, penguncian mekanis, gaya elektrostatik, dan gaya kapiler. Studi tahun 2000 dan 2002 menguji prediksi tertentu; keduanya tidak membuktikan bahwa gaya lain sama sekali tidak berperan pada semua permukaan, tingkat kelembapan, atau gerakan.

Pada 2000, satu seta yang diarahkan dengan benar dan diberi prabeban tegak lurus menghasilkan gaya adhesi maksimum rata-rata 194 ± 25 μN (n=28) setelah bergeser sekitar 5 μm. Gaya juga diukur pada permukaan sensor yang halus, dan hasilnya sesuai dengan adhesi antarmolekul. Gaya seluruh hewan yang dihitung dengan asumsi semua seta menempel maksimal secara serentak merupakan ekstrapolasi, bukan gaya yang dibuktikan dihasilkan tokek. Hasil ini tidak meniadakan semua kemungkinan kontribusi mekanis pada permukaan lain ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

Pada 2002, peneliti membandingkan jari kaki tokek tokay hidup dan seta yang diisolasi pada substrat berpolarisasi tinggi. Tegangan geser jari kaki adalah 0,213 ± 0,007 N/mm² pada GaAs yang sangat hidrofobik dan 0,218 ± 0,008 N/mm² pada Si, tanpa perbedaan signifikan (P > 0,5). Hasil ini menentang anggapan bahwa jembatan air kapiler diperlukan dan mendukung adhesi van der Waals dalam kondisi yang diuji. Hasil ini tidak meniadakan semua pengaruh sekunder kelembapan ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Berdasarkan bukti tersebut, isapan atau gesekan saja tidak menjelaskan adhesi yang diamati, dan sekresi tidak didukung sebagai mekanisme utama. Gaya elektrostatik maupun jembatan kapiler juga tidak didukung sebagai penjelasan yang diperlukan. Gesekan tetap dapat bekerja bersama adhesi; eksperimen ini tidak membuktikan bahwa penguncian mekanis pada permukaan kasar atau pengaruh kelembapan selalu nol. Studi tersebut mendukung kontribusi penting interaksi van der Waals terhadap adhesi kering dalam kondisi yang diuji.

## 3. Struktur hierarkis multiskala bantalan jari tokek tokay (dari makro ke nano)

Jika gaya van der Waals bekerja di antara semua bahan, mengapa kita tidak dapat menekan telapak tangan ke dinding kaca lalu melekat seperti tokek?

Adhesi van der Waals menjadi penting ketika permukaan mendekat hingga jarak hampir setara skala atom. Kulit dan karet mungkin tampak halus, tetapi kekasaran mikroskopis membatasi kontak. Luas kontak nyata bergantung pada topografi permukaan, beban, dan kelenturan bahan; karena itu, satu persentase tidak dapat diterapkan pada semua permukaan kulit atau karet.

```mermaid
flowchart TD
    L1["Tokek tokay<br/>(Gekko gecko)"] --> L2["Lamela subdigital<br/>4 kaki · 20 jari<br/>~15–20 per jari"]
    L2 --> L3["Seta<br/>(bulu mikro)"]
    L3 --> L4["Percabangan hierarkis<br/>Cabang antara<br/>diameter ~1–2 μm"]
    L4 --> L5["Spatula nano"]
    L5 --> L6["Rantai β-keratin<br/>Dipol kuantum<br/>D₀: ~0,3–0,4 nm<br/>Gaya London menarik<br/>atom substrat"]
```

Hierarki ini menghubungkan lamela, seta, percabangan, dan spatula. Diagram mengelompokkannya sebagai kategori struktur utama; penelitian dan model dapat menghitung tingkat percabangan dengan cara berbeda.


Russell et al. (2026) memakai batas LDT berbasis tendon dan mengekstrapolasi luas total bantalan jari 402 mm², sekitar 5,73 juta batang seta, dan lebih dari 2,33 miliar ujung spatula untuk semua 20 jari. Ini perkiraan berbasis sampel, bukan hitungan langsung seluruh hewan; perbedaan dari angka lama juga dipengaruhi definisi batas bantalan dan metode ekstrapolasi ([Russell et al., 2026](https://doi.org/10.1111/joa.70251)).

Pada wilayah LDT berbatas tendon, studi tersebut mencatat sekitar 16.000–24.000 batang seta/mm²; kerapatannya berubah sepanjang bantalan jari.

Di wilayah itu, panjang seta yang dilaporkan sekitar 50–130 μm dan diameter pangkalnya 3,5–4,5 μm. Ini adalah pengukuran dari wilayah LDT berbatas tendon, bukan ukuran universal untuk setiap seta.

### 3.1 Dari lamela ke seta dan spatula

Di bawah setiap jari terdapat sekitar 15–20 lamela yang saling bertumpuk; perkiraan lama berdasarkan luas proyeksi menempatkan luas total bantalan keempat kaki sekitar $220\,\text{mm}^2$. Sinus vaskular berisi darah dan jaringan tendon lateral membantu bantalan mengikuti gelombang permukaan pada skala milimeter.

Lamela membawa barisan seta yang rapat. Panjang seta sekitar $30$–$130\,\mu\text{m}$ dan diameternya $4,2$–$5\,\mu\text{m}$; kerapatannya diperkirakan sekitar 14.000 per $\text{mm}^2$. Autumn et al. (2000) mencatat sekitar 500.000 seta per kaki, atau sekitar $2\times10^6$ untuk empat kaki. Perkiraan lain dari luas dan kerapatan menghasilkan sekitar $3,08\times10^6$, jadi jumlah total bergantung pada metode penghitungan.

Setiap seta bercabang beberapa tingkat dan berakhir pada sekitar 100–1.000 spatula. Bagian ujungnya sekitar $200\,\text{nm}$ lebar dan $5$–$10\,\text{nm}$ tebal, dengan tangkai sekitar $0,5\,\mu\text{m}$ panjang. Ekstrapolasi terdahulu memperkirakan total ujung spatula pada empat kaki sekitar $2\times10^8$ hingga $2\times10^9$; estimasi terbaru dengan batas bantalan berbeda tercantum di atas. Angka-angka ini merupakan estimasi dari studi, bukan hitungan tetap untuk setiap individu.

Untuk wilayah LDT yang dibatasi berdasarkan tendon, Russell et al. (2026) memperkirakan sekitar 250–560 ujung spatula per seta, dengan jumlah yang meningkat dari bagian proksimal ke distal bantalan. Ujung milik setiap seta sulit dipisahkan dan dihitung satu per satu, sehingga angka ini juga merupakan perkiraan.

### 3.2 Modulus Efektif dan Kriteria Dahlquist: Model dan Pengukuran

Kriteria Dahlquist adalah pedoman empiris untuk perekat peka tekanan: modulus Young sekitar 100 kPa atau kurang pada suhu ruang dan 1 Hz dikaitkan dengan sifat lengket. Ini bukan hukum universal atau uji langsung adhesi tokek.

Model sederhana memperlakukan seta silindris miring sebagai balok kantilever dan susunannya sebagai lapisan kontinu:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Dengan E_bulk=2 GPa, r=2.1 μm, L=100 μm, s=8.5 μm, dan α₀=45°, model menghasilkan sekitar 179 kPa. Ini perkiraan ideal, bukan hasil ukur. Autumn et al. (2006) mengukur susunan seta terisolasi: 83 ± 4.0 kPa pada kompresi vertikal, 86 ± 4.4 kPa pada +45° searah tarikan alami, dan 110 ± 4.7 kPa pada −45° berlawanan arah. Susunan itu bersifat elastis dengan kekakuan terarah, bukan perekat viskoelastis. Kesesuaian penuh dengan kriteria pada semua arah tidak terbukti ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Pengukuran satu seta dan ekstrapolasi teoretis untuk seluruh hewan

Dalam makalah *Nature* tahun 2000, Autumn, Liang (Y. A. Liang), Kenny, dan Full menggunakan sensor kantilever MEMS piezoresistif dua sumbu yang sangat sensitif dan dibuat dengan teknik mikro. Mereka mengukur secara langsung untuk pertama kalinya gaya adhesi dari satu seta yang diambil dengan pinset.

- <strong>Adhesi geser maksimum satu seta (gaya sejajar permukaan):</strong> Setelah diberi prabeban normal kecil, seta ditarik sekitar $5\,\mu\text{m}$ sejajar permukaan. Gaya maksimumnya adalah $F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$ (sekitar $200\,\mu\text{N} \approx 20\,\text{mgf}$).
- <strong>Adhesi normal saat pelepasan pada satu seta:</strong> Autumn et al. (2002) mengukur adhesi normal sekitar $40\,\mu\text{N}$ dengan menyentuhkan satu seta terisolasi ke kantilever MEMS lalu menariknya hingga terlepas. Ini bukan gaya geser awal dan merupakan pengukuran yang berbeda dari gaya geser maksimum setelah bergeser sekitar $5\,\mu\text{m}$.
- <strong>Ekstrapolasi teoretis adhesi normal saat pelepasan untuk empat kaki (bergantung pada perkiraan jumlah seta)</strong> Dengan $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$ dan jumlah $2 \times 10^6$ seta, hasil kalinya adalah:
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (sekitar 8{,}2\,\text{kgf})$$
  Autumn et al. (2000) memperkirakan sekitar 500.000 seta per kaki, atau sekitar 2 juta pada keempat kaki. Jika setiap seta secara bersamaan menghasilkan gaya geser maksimum $200\,\mu\text{N}$, batas teoretisnya adalah:
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{seta/kaki} \times 4\,\text{kaki}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (sekitar 41\,\text{kgf})$$
  Perkiraan terpisah dari Autumn dan Peattie (2002) menyebut $6{,}5 \times 10^6$ seta pada satu tokek tokay; dengan asumsi yang sama, hasilnya $1.300\,\text{N}$ (sekitar $133\,\text{kgf}$). Perkiraan jumlah seta dalam publikasi memang berbeda. Semua hasil ini merupakan nilai teoretis yang mengasumsikan setiap seta menyentuh permukaan secara bersamaan dengan orientasi optimal; ini bukan beban hasil pengukuran.
- <strong>Cara membaca perbandingan gaya sederhana:</strong> Berat hewan bermassa $50\,\text{g}$ sekitar $0{,}5\,\text{N}$. Jika setiap seta menghasilkan gaya geser maksimum $200\,\mu\text{N}$, secara aritmetis sekitar 2.500 seta akan menjumlahkan nilai tersebut. Ini bukan faktor keamanan atau jumlah kontak yang diukur; asumsinya gaya searah dan saling menjumlah. Adhesi normal saat pelepasan sekitar $40\,\mu\text{N}$ arahnya berbeda dan tidak dihitung sebagai gaya geser penopang berat.

## 4. Gaya van der Waals: dari molekul ke kontak makroskopis

Adhesi kering antara spatula tokek dan permukaan kaca atau semikonduktor dapat melibatkan interaksi van der Waals antarmolekul. Interaksi pasangan molekul harus dibedakan dari geometri permukaan nyata; persamaan berikut adalah model ideal.

### 4.1 Tiga komponen interaksi van der Waals

Untuk dua molekul netral yang berjarak $r$, potensial van der Waals merangkum kontribusi Keesom (orientasi dipol permanen), Debye (induksi), dan London (dispersi):
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$

Bentuk $r^{-6}$ berlaku pada rezim non-retarded, ketika jarak jauh lebih kecil daripada panjang gelombang transisi elektronik yang khas. Pada jarak yang jauh lebih besar, retardasi mengubah ketergantungan asimtotiknya menjadi $r^{-7}$ (interaksi Casimir–Polder).
Seta gecko berbasis keratin, tetapi lapisan terluarnya tidak tepat dianggap sebagai permukaan β-keratin nonpolar yang seragam. Studi peka-permukaan melaporkan lapisan lipid teratur setebal beberapa nanometer pada spatula, sementara kimia molekuler permukaannya masih diteliti (Rasmussen et al., 2022; Holler et al., 2022). Jari kaki gecko hidup sangat hidrofobik, tetapi tetap melekat dengan tingkat serupa pada permukaan polarizable yang sangat hidrofobik maupun hidrofilik (Autumn et al., 2002). Untuk pasangan molekul nonpolar hipotetis, suku Keesom dan Debye yang terkait dipol permanen bernilai nol, sedangkan dispersi London dapat tetap ada; hal ini tidak membuktikan bahwa adhesi gecko hanya disebabkan interaksi London.

Interaksi orientasi yang dirata-ratakan secara termal dinyatakan oleh suku Keesom dan Debye:
$$U_{\text{Keesom}}(r)=-\frac{2}{3k_BT}\frac{p_1^2p_2^2}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Keesom}}=\frac{2p_1^2p_2^2}{3(4\pi\varepsilon_0)^2k_BT}$$
$$U_{\text{Debye}}(r)=-\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Debye}}=\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2}$$
### 4.2 Penurunan kuantum dispersi London

Pertimbangkan dua atom atau molekul netral yang simetris bola, $1$ dan $2$, terpisah sejauh $r$ sepanjang sumbu $z$ ($r\gg a_0$, dengan $a_0$ sebagai jari-jari Bohr, sehingga fungsi gelombang elektronnya tidak saling tumpang tindih). Dalam model osilator Drude London, awan elektron valensi setiap partikel (muatan efektif $-e$, massa $m_e$) direpresentasikan sebagai osilator harmonik kuantum tiga dimensi isotropik, dengan perpindahan $\hat{\mathbf{u}}_i=(\hat{x}_i,\hat{y}_i,\hat{z}_i)$, momentum $\hat{\mathbf{p}}_i$, dan frekuensi resonansi karakteristik $\omega_i$. Secara pendekatan, $\hbar\omega_i\approx I_i$, dengan $I_i$ sebagai potensial ionisasi pertama (berorde $10\,\text{eV}$).

Dalam medan listrik statis $\mathbf{E}$, gaya pemulih klasik $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$ menginduksi momen dipol $\mathbf{d}_i=e\mathbf{u}_i=\frac{e^2}{m_e\omega_i^2}\mathbf{E}$. Karena itu, polarizabilitas elektronik statis $\alpha_i$ dalam satuan SI ($\mathbf{d}_i=\alpha_i\mathbf{E}$) adalah:

$$\alpha_i=\frac{e^2}{m_e\omega_i^2}$$

Hamiltonian tak terganggu $\hat{H}_0$ untuk kedua osilator yang tidak saling berinteraksi ialah:

$$\hat{H}_0=\sum_{i=1,2}\left(\frac{\hat{\mathbf{p}}_i^2}{2m_e}+\frac{1}{2}m_e\omega_i^2\hat{\mathbf{u}}_i^2\right)$$

Keadaan dasar $|0,0\rangle=|0_x,0_y,0_z\rangle_1\otimes|0_x,0_y,0_z\rangle_2$ memiliki energi titik nol total $E_{0,0}^{(0)}=\frac{3}{2}\hbar(\omega_1+\omega_2)$. Karena fungsi gelombang Gaussian keadaan dasar memiliki paritas genap, nilai harapan operator dipol listrik $\hat{\mathbf{d}}_i=e\hat{\mathbf{u}}_i$ tepat nol:

$$\langle0|\hat{\mathbf{d}}_i|0\rangle=\mathbf{0}$$

Namun, menurut <strong>prinsip ketidakpastian Heisenberg ($\Delta x_i\Delta p_{x,i}\ge\hbar/2$)</strong>, awan elektron tidak dapat diam di inti. Awan itu terus mengalami <strong>fluktuasi titik nol kuantum</strong>, sehingga varians dipol pada keadaan dasar tidak nol:

$$\langle0|\hat{\mathbf{d}}_i^2|0\rangle=e^2\langle0|\hat{x}_i^2+\hat{y}_i^2+\hat{z}_i^2|0\rangle=3e^2\left(\frac{\hbar}{2m_e\omega_i}\right)=\frac{3}{2}\hbar\omega_i\alpha_i\neq0$$

Pada suatu saat, <strong>dipol sesaat</strong> $\hat{\mathbf{d}}_1$ yang berfluktuasi pada molekul 1 menghasilkan medan listrik $\mathbf{E}_{1\to2}$ di molekul 2 dan menginduksi dipol berkorelasi yang sefase $\hat{\mathbf{d}}_2$. Hamiltonian gangguan elektrostatis dipol-dipol $\hat{V}_{\text{dd}}$ sepanjang sumbu $z$ adalah:

$$\hat{V}_{\text{dd}}=\frac{\hat{\mathbf{d}}_1\cdot\hat{\mathbf{d}}_2-3(\hat{\mathbf{d}}_1\cdot\hat{\mathbf{z}})(\hat{\mathbf{d}}_2\cdot\hat{\mathbf{z}})}{4\pi\varepsilon_0r^3}=\frac{e^2}{4\pi\varepsilon_0r^3}\left(\hat{x}_1\hat{x}_2+\hat{y}_1\hat{y}_2-2\hat{z}_1\hat{z}_2\right)$$

Terapkan teori gangguan Rayleigh–Schrödinger:

- <strong>Pergeseran energi orde pertama $\Delta E^{(1)}$:</strong>
  $$\Delta E^{(1)}=\langle0,0|\hat{V}_{\text{dd}}|0,0\rangle=0$$
  sebab $\langle0|\hat{x}_i|0\rangle=\langle0|\hat{y}_i|0\rangle=\langle0|\hat{z}_i|0\rangle=0$.
- <strong>Pergeseran energi orde kedua $\Delta E^{(2)}$:</strong>
  $$\Delta E^{(2)}=-\sum_{(n_1,n_2)\neq(0,0)}\frac{|\langle n_1,n_2|\hat{V}_{\text{dd}}|0,0\rangle|^2}{E_{n_1,n_2}^{(0)}-E_{0,0}^{(0)}}$$
  Operator pencipta dalam $\hat{x}_i=\sqrt{\frac{\hbar}{2m_e\omega_i}}(\hat{a}_{x,i}+\hat{a}_{x,i}^\dagger)$ hanya menghubungkan keadaan dasar $|0\rangle$ dengan keadaan tereksitasi pertama $|1\rangle$. Elemen matriksnya $\langle1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$, sedangkan penyebut energinya $E_{1,1}^{(0)}-E_{0,0}^{(0)}=\hbar(\omega_1+\omega_2)$. Karena itu, hanya tiga keadaan antara yang tereksitasi ganda, $|1_x,1_x\rangle$, $|1_y,1_y\rangle$, dan $|1_z,1_z\rangle$, yang berkontribusi. Jumlah kuadrat faktor arahnya adalah $1^2+1^2+(-2)^2=6$:
  $$U_{\text{London}}(r)=\Delta E^{(2)}=-\frac{6e^4}{(4\pi\varepsilon_0)^2r^6}\left(\frac{\hbar}{2m_e\omega_1}\right)\left(\frac{\hbar}{2m_e\omega_2}\right)\frac{1}{\hbar(\omega_1+\omega_2)}$$

Dengan mensubstitusikan $\frac{e^2}{m_e\omega_i}=\alpha_i\omega_i$, diperoleh <strong>potensial dispersi Fritz London (1930)</strong>:

$$U_{\text{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$

Jika frekuensi karakteristik eksitasi atau ionisasi kedua spesies serupa ($\omega_1\approx\omega_2=\omega_0$), persamaan ini menyederhana menjadi bentuk yang umum:

$$\boxed{U_{\text{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}\implies C_{\text{London}}=\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2}}$$

Persamaan ini memiliki beberapa konsekuensi fisik:

1. Persamaan ini berbanding lurus dengan konstanta Planck tereduksi $\hbar$: dispersi London merupakan kontribusi mekanika kuantum. Pada adhesi gecko, kontribusi ini hanyalah salah satu interaksi yang dibahas di sini; potensial pasangan ini saja tidak menentukan adhesi makroskopik antarmukaan atau kemampuan memanjat, yang juga bergantung pada bahan, jarak, dan geometri kontak.
2. Berbeda dengan interaksi orientasi Keesom ($\propto1/T$), suku dispersi London ideal tidak memiliki ketergantungan sederhana pada $1/T$. Hal ini saja tidak membuktikan bahwa perekat rekayasa mempertahankan kinerjanya pada suhu kriogenik; sistem material dan kontak secara keseluruhan harus diuji.
3. Dalam model osilator isotropik, kontribusi dispersi London antara atom dan molekul yang dapat dipolarisasi ($\alpha>0$) bersifat menarik dan tidak bergantung pada orientasi. Hal ini tidak berarti setiap pasangan bahan memiliki kekuatan adhesi makroskopik yang sama.

### 4.3 Integrasi volume Hamaker dan hukum gaya bola-bidang
Untuk satu molekul pada jarak $z$ di atas setengah-ruang datar, lalu untuk bola berjari-jari $R$ di atas bidang tersebut, integrasi volumenya menghasilkan:
$$U_{\text{mol-plane}}(z)=-\int_z^{\infty}dz'\int_0^{\infty}\frac{C\rho_2}{(\rho_{\text{cyl}}^2+z'^2)^3}\,2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}}=-\frac{\pi C\rho_2}{6z^3}$$
$$U_{\text{sphere-plane}}(D_0)=-\int_0^{\infty}\frac{\pi C\rho_2}{6(D_0+h)^3}\rho_1(2\pi Rh\,dh)=-\frac{\pi^2C\rho_1\rho_2R}{6D_0}=-\frac{A_HR}{6D_0}$$

Untuk bahan padat, konstanta Hamaker bergantung pada material; kisaran ilustratifnya adalah $(0{,}4\text{–}4{,}0)\times10^{-19}\,\text{J}$. Perhitungan ini memakai $10^{-19}\,\text{J}$ ($100\,\text{zJ}$) sebagai nilai representatif.

Integral ini menghasilkan potensial molekul-bidang yang sebanding dengan $z^{-3}$ dan potensial bola-bidang yang sebanding dengan $D_0^{-1}$. $A_H=\pi^2 C
ho_1
ho_2$ adalah konstanta Hamaker.

 Pendekatan Hamaker dan model bola-bidang

Pada 1937, Hamaker mengintegralkan potensial pasangan molekul pada dua benda makroskopis. Untuk ujung berbentuk bola berjari-jari $R$ pada jarak $D_0\ll R$ dari bidang datar, diperoleh:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Dengan asumsi $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$, dan $D_0=0{,}35\,\mathrm{nm}$, model memperkirakan gaya sekitar $13{,}6\,\mathrm{nN}$. Huber dkk. mengukur gaya adhesi sekitar $10\,\mathrm{nN}$ untuk satu spatula. Orde besarnya serupa, tetapi hitungan bergantung pada parameter material dan geometri kontak ideal yang diasumsikan; ini bukan pengukuran langsung atau prediksi universal ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

Kerja adhesi termodinamik per satuan luas diperoleh dengan mengintegrasikan tekanan tarik dari celah kesetimbangan hingga jarak tak terhingga:
$$W_{\text{ad}}=\int_{D_0}^{\infty}P_{\text{vdW}}(D)\,dD=\int_{D_0}^{\infty}\frac{A_H}{6\pi D^3}\,dD=\frac{A_H}{12\pi D_0^2}$$
Dengan nilai asumsi $A_H=1.0\times10^{-19}\,\text{J}$ dan $D_0=0.35\,\text{nm}$, diperoleh $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$ ($\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$). Untuk potensial Lennard–Jones 6–12 ideal:
$$w(D)=-\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2-\frac{1}{4}\left(\frac{D_0}{D}\right)^8\right],\qquad D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$$
$$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa}$$
Nilai ini adalah kekuatan teoretis lokal dalam model ideal, bukan hasil pengukuran adhesi kaki tokek.

### 4.4 Teori Lifshitz dan permukaan nyata

Penjumlahan pasangan Hamaker hanya mendekati efek elektromagnetik banyak-benda dalam material rapat. Teori Casimir–Lifshitz menggambarkan interaksi material 1 dan 2 melalui medium 3 berdasarkan respons dielektriknya. Salah satu pendekatan optik yang umum ialah:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$

Suku pertama mendekati kontribusi elektrostatik dan polar pada frekuensi nol (Keesom dan Debye). Suku kedua mendekati dispersi optik (London), dengan memakai frekuensi utama absorpsi elektron $\omega_e\approx3\times10^{16}\,\text{rad/s}$. Pendekatan dua suku ini menyederhanakan ketergantungan frekuensi; pendekatan ini tidak menggantikan respons dielektrik lengkap ketiga medium. Karena itu, indeks bias saja tidak dapat memprediksi adhesi nyata secara unik.

Kerangka ini mengusulkan mekanisme yang mungkin, sedangkan eksperimen hanya menetapkan perilaku dalam kondisi yang diuji:

1. <strong>Mengapa adhesi dapat terjadi pada GaAs hidrofobik?</strong> GaAs menolak air, tetapi indeks biasnya pada cahaya tampak cukup tinggi, sekitar $n_2\approx3{,}3\text{–}3{,}8$. Dalam pendekatan optik, perbedaan ini dapat berkontribusi pada suku dispersi London. Ini merupakan penjelasan model. Autumn et al. (2002) membandingkan GaAs dengan Si, bukan dengan kaca, dan tidak menemukan perbedaan signifikan pada tegangan geser jari kaki: $0{,}213\pm0{,}007\,\text{N/mm}^2$ pada GaAs dan $0{,}218\pm0{,}008\,\text{N/mm}^2$ pada Si ($P>0{,}5$; [studi primer](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).
2. <strong>Mengapa adhesi lemah pada PTFE kering?</strong> Adhesi yang lebih lemah pada PTFE kering telah dilaporkan. Indeks biasnya yang rendah dan respons polarisabilitasnya mungkin berkontribusi, tetapi keduanya tidak cukup untuk menetapkan penyebabnya. Stark et al. (2013) melaporkan pada pengujian hewan utuh bahwa adhesi geser lebih lemah pada PTFE kering dan lebih kuat pada PTFE di dalam air ([studi primer](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/); [studi 2015](https://doi.org/10.1098/rsif.2015.0464)).
3. <strong>Bagaimana adhesi berubah di dalam air?</strong> Mengganti udara dengan air sebagai medium 3 mengubah respons dielektrik dan energi antarmuka. Stark et al. (2013) melaporkan adhesi geser di dalam air lebih rendah pada permukaan hidrofilik, tidak berbeda pada permukaan dengan keterbasahan menengah atau hidrofobik, dan lebih kuat pada PTFE. Studi 2014 meneliti apakah lapisan udara (plastron) di sekitar bantalan jari kaki superhidrofobik mendorong air menjauh dari antarmuka ([studi primer](https://pubmed.ncbi.nlm.nih.gov/24944119/)). Hasil ini menunjukkan bahwa adhesi di dalam air bergantung pada permukaan dan kondisi pengujian; hasil ini tidak membuktikan mekanisme atau kekuatan yang sama pada semua permukaan hidrofobik.

Indeks bias pada cahaya tampak hanya merupakan petunjuk kasar tentang interaksi dispersi. Tanpa respons dielektrik yang bergantung pada frekuensi dari ketiga medium, konstanta Hamaker atau adhesi tidak dapat diurutkan secara unik antarpermukaan. Pengukuran GaAs/Si dan hasil PTFE kering/basah tidak menentukan konstanta Hamaker yang tepat maupun satu-satunya penyebab selip.


## 5. Bagaimana pembagian kontak dapat memperkuat adhesi: mekanika kontak JKR dan prinsip pembagian kontak

Sekarang kita membahas mekanika kontak yang menjelaskan mengapa pembagian kontak dapat mendukung adhesi. Jika luas tampak total bantalan $A_0$ tetap, mengapa luas itu dibagi di antara begitu banyak spatula berskala nano? Perkiraan terdahulu menempatkan jumlahnya sekitar satu hingga dua miliar pada keempat kaki.

Mengikuti kekasaran mikroskopis dinding adalah salah satu alasan geometris. Alasan lainnya adalah hasil ideal dari Arzt, Gorb, dan Spolenak (2003): dengan luas total tetap dan kontak yang serupa, pembagian menjadi $N$ kontak dapat meningkatkan gaya lepas total sebanding dengan $\sqrt{N}$. Hubungan ini bergantung pada asumsi model dan tidak berarti semua spatula nyata menahan beban secara bersamaan.

### 5.1 Penurunan gaya lepas JKR (Johnson, Kendall, dan Roberts, 1971)

Dalam mekanika kontak Hertz, adhesi permukaan diabaikan: bola elastis berjari-jari $R$ yang ditekan ke substrat datar dengan beban tekan $P$ membentuk kontak berjari-jari $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$. Karena mengabaikan adhesi permukaan, teori Hertz tidak dapat menahan beban tarik dan memprediksi gaya lepas nol. Pada 1971, Kenneth L. Johnson, Kevin Kendall, dan Alan D. Roberts memasukkan kerja adhesi termodinamika $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ ke teori kontak elastis, dalam kerangka mekanika retak Griffith (*Proc. R. Soc. Lond. A* 324:301–313). Untuk kontak van der Waals, estimasi yang digunakan di sini ialah $W_{\text{ad}}\approx A_H/(12\pi D_0^2)\approx30\text{–}60\,\text{mJ/m}^2$. Modulus efektifnya adalah $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

Energi total mencakup regangan elastis, potensial beban luar, dan energi permukaan yang diperoleh saat terbentuk area kontak $\pi a^2$, yaitu $U_S=-\pi a^2W_{\text{ad}}$. Meminimalkan energi total terhadap jari-jari kontak menghasilkan persamaan kesetimbangan JKR:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Bahkan tanpa beban luar ($P=0$), energi permukaan menghasilkan jari-jari kontak terbatas $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Saat beban tarik meningkat ($P<0$), solusi menjadi tak stabil ketika diskriminan di dalam akar mencapai nol:

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Karena itu, gaya lepas maksimum untuk kontak sferis adalah $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. Pada batas DMT untuk kontak lebih kaku dan berjari-jari lebih kecil, koefisiennya menjadi $2\pi W_{\text{ad}}R$. JKR dan DMT sama-sama memprediksi ketergantungan linear pada jari-jari; pada rezim antara Maugis–Dugdale (1992) koefisien berubah. Aturan penskalaan yang sama hanya boleh digunakan bila kontak tetap pada rezim yang sama.

### 5.2 Penurunan penguatan $\sqrt{N}$ melalui pemecahan kontak

Pertimbangkan satu bantalan sferis dengan jari-jari tampak $R_0$ dan luas proyeksi $A_0=\pi R_0^2$. Gaya lepas JKR-nya adalah $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Jika area yang sama dibagi menjadi $N$ subkontak sferis serupa berjari-jari $r_N$ dengan fraksi pengisian area tetap:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

Gaya tiap subkontak turun menjadi $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Jika $N$ subkontak bekerja paralel dan berbagi beban, gaya total idealnya adalah:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Jadi, dalam model ideal, membagi kontak menjadi $10^9$ elemen meningkatkan gaya sekitar $\sqrt{10^9}\approx31.623$ kali. Secara geometris, keliling kontak total bertambah dari $2\pi R_0$ menjadi $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Penurunan ini mengasumsikan luas tampak dan kondisi permukaan yang sebanding; tidak menjamin semua kontak nyata menahan beban serentak atau faktor yang sama berlaku ketika rezim mekanik berubah.

Sebagai contoh, $N=100$ menghasilkan faktor ideal $\sqrt{100}=10$, sedangkan $N=10\,000$ menghasilkan $\sqrt{10^4}=100$.

### 5.3 Penskalaan alometrik pada struktur adhesif komparatif

Dalam penskalaan geometris isometrik, massa tubuh $m$ bertambah sebanding dengan pangkat tiga panjang karakteristik $L$ ($m\propto L^3$), sedangkan luas bantalan mengikuti $A_0\propto L^2\propto m^{2/3}$. Agar gaya JKR ideal ($F_{\text{total}}\propto\sqrt{N}R_0$) mengikuti berat tubuh, diperlukan $N\propto m^{4/3}$. Karena itu, kerapatan areal kontak terminal $\rho_A=N/A_0$ mengikuti:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb, dan Spolenak (2003) membandingkan kerapatan elemen terminal pada sistem perekat berbulu dari beberapa kelompok hewan. Regresi yang dilaporkan adalah $\log N_A=13.8+0.699\log m$ ($m$ dalam kg, $N_A$ dalam $\text{m}^{-2}$, dan $R=0.919$), mendekati kemiringan teoretis $2/3$. Artikel itu tidak melaporkan pengukuran pada 300 spesies; hasil tersebut adalah kecenderungan dalam sampel perbandingan, bukan hukum universal. Diameter elemen terminal pada hewan yang diteliti berkisar $0.2$–$5.0\,\mu\text{m}$. Model menghubungkan massa dan kerapatan berdasarkan asumsinya, tetapi tidak dengan sendirinya membuktikan jalur evolusi tertentu.

### 5.4 Ketidakpekaan terhadap cacat dan adaptasi pada permukaan kasar fraktal

Pembagian kontak pada skala nanometer melibatkan pertimbangan mekanika fraktur selain aturan ideal $\sqrt{N}$.
Jari-jari kontak berskala nanometer yang dibahas di sini sekitar $r_N \approx 50\text{–}100\,\text{nm}$.

1. **Parameter Tabor dan transisi JKR–DMT.** Parameter Tabor tak berdimensi membantu membedakan rezim kontak adhesif:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   Untuk $\mu_T \gg 5$, kontak mendekati batas JKR, dengan $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; untuk $\mu_T \ll 0.1$, kontak mendekati batas DMT, dengan $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. Di rezim antara Maugis–Dugdale, koefisien bergantung pada parameter transisi yang juga berubah terhadap ukuran kontak. Karena itu, koefisien yang sama atau aturan universal $\sqrt{N}$ tidak dapat diasumsikan untuk kontak yang melintasi rezim berbeda.

2. **Sensitivitas bentuk kontak dan jari-jari kritis (Gao & Yao, 2004).** Cacat dan retakan dapat memusatkan tegangan sehingga kekuatan adhesi lebih rendah daripada kekuatan teoretis $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$. Model serat silindris Gao dan Yao memberikan hubungan jari-jari kritis:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   Dengan parameter ilustratif $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$, dan $\sigma_{\text{th}} \approx 30\,\text{MPa}$:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   Jari-jari kritis ini bergantung pada model dan parameternya. Nilai tersebut bukan lebar spatula; lebar 100–200 nm yang dilaporkan adalah besaran berbeda. Hasil ini juga tidak membuktikan bahwa retakan tidak muncul di semua spatula nyata atau bahwa evolusi menyesuaikan lebarnya dengan jari-jari tersebut.

3. **Kekasaran fraktal dan struktur hierarkis.** Sebagian permukaan swa-afine dapat didekati dengan spektrum daya $C(q)\propto q^{-2(1+H)}$; eksponen $H$ bergantung pada bahan dan rentang skala pengukuran. Model teoretis serat hierarkis Yao dan Gao (2006) memprediksi toleransi cacat yang lebih baik pada beberapa skala dengan asumsi tertentu. Patahnya serat itu sendiri membatasi toleransi tersebut; model tidak menjamin retakan tak pernah merambat atau sistem adhesi nyata tak dapat gagal.

---

## 6. Adhesi Terarah dan Pelepasan Bantalan Jari Kaki


### 6.1 Persamaan Pengelupasan Film Elastis Kendall (1975) sebagai Model Umum

Persamaan Kendall (1975) menjelaskan pengelupasan film elastis umum dari substrat kaku dengan memperhitungkan peregangannya:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

Dalam persamaan ini, $R(\dot{c})$ adalah energi fraktur antarmuka per satuan luas pada kecepatan retak $\dot{c}$; besaran ini bukan kerja adhesi termodinamika dan dapat bergantung pada kecepatan retak.

Jika front pengelupasan maju $\Delta x$ ($b$ lebar, $d$ tebal, $E$ modulus elastisitas), kontribusinya:
1. Energi pembentukan antarmuka baru: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. Energi regangan elastis tersimpan: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. Kerja gaya luar: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
Neraca energi $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$, dibagi $b\Delta x$, menghasilkan persamaan di atas. Ini model film umum, bukan model jari tokek.


Ini adalah model film umum, bukan dengan sendirinya model tervalidasi untuk pelepasan jari tokek.

Pada batas model film tipis umum, saat $\theta\to0$ suku geometris menghilang dan regangan elastis menentukan gaya. Jika regangan diabaikan, diperoleh $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$. Kasus batas ideal ini tidak menjelaskan pelepasan jari atau seta tokek secara kuantitatif.

### 6.2 Adhesi Friksional dan Sudut Pelepasan Terukur

Autumn et al. (2006) mengukur susunan seta terisolasi dan jari tokek hidup. Sudut pelepasan rata-rata adalah $25.5\pm0.2^\circ$ pada jari hidup ($N=181$), $24.6\pm0.9^\circ$ pada susunan terisolasi, dan $30.0\pm0.27^\circ$ pada seta terisolasi. Adhesi meningkat bersama gaya geser, sementara sudut pelepasan hampir tetap dalam rentang gaya yang diuji. Karena itu, penulis menolak model pengelupasan pita pada skala makro untuk jari tokek dan mengajukan adhesi gesek. Hiperekstensi jari kaki teramati saat pelepasan, tetapi tidak membuktikan bahwa persamaan Kendall memprediksi gaya atau waktu pelepasan tokek.

```mermaid
flowchart TD
    subgraph Attach["Pelekatan: adhesi gesek yang bergantung pada gaya geser"]
        A1["Bantalan jari menyentuh substrat"] --> A2["Susunan seta digeser mengikuti kelengkungan alaminya"]
        A2 --> A3["Adhesi meningkat seiring gaya geser"]
    end
    subgraph Detach["Pelepasan: hiperekstensi jari yang teramati"]
        D1["Jari mengalami hiperekstensi saat dilepaskan"] --> D2["Sudut lepas rata-rata: jari hidup 25.5 ± 0.2°"]
        D2 --> D3["Susunan terisolasi: 24.6 ± 0.9°; seta terisolasi: 30.0 ± 0.27°"]
    end
    Attach --> Detach
```

## 7. Pembersihan Diri Kering (*Self-Cleaning*) dan Aplikasi Biomimetika (Pencengkeram Antariksa NASA JPL)


### 7.1 Pembersihan Diri Kering melalui Kontak (Hansen & Autumn, 2005)

Hansen dan Autumn mengotori jari tokek hidup dan susunan seta terisolasi dengan mikrosfer silika–alumina berjari-jari rata-rata $2.5\,\mu\text{m}$, lalu mengukur gaya geser selama kontak berulang dengan kaca bersih. Setelah delapan langkah simulasi, jari hidup memulihkan rata-rata $35.65\%$ gaya yang hilang akibat kontaminasi (SD $34.09\%$), cukup untuk menopang berat tubuh hewan dengan satu jari. Susunan seta terisolasi memulihkan rata-rata $51.00\%$ gaya yang hilang setelah empat kontak simulasi (SD $23.64\%$).

Para penulis membandingkan energi interaksi antara partikel bulat dan dinding, serta antara partikel dan spatula. Dalam model dengan jari-jari partikel $R_p=2.5\,\mu\text{m}$ dan jari-jari kelengkungan spatula $R_s=0.1\,\mu\text{m}$, diperlukan lebih dari 26 kontak spatula serentak agar partikel lebih sulit dilepaskan dari spatula daripada dari dinding, dengan asumsi konstanta Hamaker dan jarak celah sebanding. Jika konstanta Hamaker berbeda hingga faktor dua, ambangnya menjadi 13 kontak. Jarak celah tidak diukur, dan menurut penulis relatif sedikit spatula yang menyentuh satu partikel. Jadi, perpindahan partikel ke substrat bersih merupakan penjelasan berbasis model. Dalam perkiraan untuk partikel berjari-jari $2.5\,\mu\text{m}$ pada lamela paling distal dengan frekuensi langkah 30 Hz, gaya inersia pada partikel lebih dari dua orde magnitudo lebih kecil daripada adhesi satu spatula. Karena itu, gerakan kaki saja tidak menjelaskan mekanisme dasar pembersihan. Gerakan jari seperti hiperekstensi mungkin membantu menggeser atau menggulingkan partikel, tetapi interaksi partikel–substrat diperlukan untuk menjelaskan proses dasarnya.

### 7.2 Perekat Terinspirasi Tokek dan Gripper Antariksa

1. <strong>Pilar mikro-fabrikasi (Geim et al., 2003)</strong>: Andre Geim dan rekan-rekannya membuat pilar mikro dari poliimida dan mendemonstrasikan figur Spider-Man kecil yang menempel pada kaca.

2. <strong>Manusia memanjat dinding kaca (Hawkes et al., 2015)</strong>: Peneliti Stanford menggabungkan tambalan perekat terinspirasi tokek dengan mekanisme pembagian beban; seseorang berbobot 70 kg memanjat kaca vertikal dengan luas perekat $140\,\text{cm}^2$ per tangan ([studi](https://doi.org/10.1098/rsif.2014.0675)). Secara terpisah, JPL menyatakan bahwa target terapung dilepas dengan “gaya hampir nol” dalam uji pesawat tanpa gravitasi; ini adalah deskripsi lembaga, bukan klaim bahwa gaya terukur tepat nol ([proyek JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)). Dalam demonstrasi DARPA Z-Man yang berbeda, pemanjat sekitar 99 kg naik dan turun pada dinding kaca setinggi sekitar 7,6 m, dan dalam satu percobaan membawa beban tambahan sekitar 23 kg ([laporan DARPA](https://www.darpa.mil/news/2014/z-man-program-demonstration)).

3. <strong>Susunan nanotabung karbon (Qu et al., 2008)</strong>: Nanotabung karbon yang tersusun vertikal dengan ujung atas melengkung dan saling kusut menghasilkan adhesi geser mendekati $100\,\text{N/cm}^2$ serta adhesi normal yang jauh lebih lemah sehingga mudah dilepas. Abstrak paper menyebut nilai geser ini hampir sepuluh kali nilai kaki tokek ([studi](https://doi.org/10.1126/science.1159503)).

4. <strong>Gripper NASA JPL dan Astrobee di ISS</strong>: JPL melaporkan pengujian pada lebih dari 30 jenis permukaan wahana antariksa dan di ruang termal-vakum pada $-60\,^{\circ}\text{C}$, tetapi tidak menyebut persentase kinerja yang dipertahankan ([laporan JPL 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)). Pada 2021, NASA melaporkan uji terpisah perekat terinspirasi tokek bersama Astrobee di ISS ([laporan NASA](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

---

## 8. Kesimpulan: adhesi tokek pada berbagai skala

Adhesi tokek menggabungkan gaya antarmolekul, struktur hierarkis, mekanika kontak, dan gerakan saat berjalan. Percobaan kering mendukung kontribusi penting interaksi van der Waals, tetapi tidak menunjukkan bahwa kekasaran, kelembapan, atau faktor lingkungan lain selalu dapat diabaikan.

Dengan parameter asumsi, model Hamaker bola-bidang memberi perkiraan ilustratif sekitar 13,6 nN untuk satu spatula. Huber dan kolega mengukur gaya adhesi AFM sekitar 10 nN pada satu spatula; keduanya seorde, tetapi model tidak terbukti mereplikasi kontak sebenarnya. Modulus efektif susunan seta berbeda menurut arah beban; nilai Dahlquist sekitar 100 kPa adalah panduan empiris untuk perekat peka tekanan, bukan jaminan universal. Dalam model JKR ideal dengan luas tetap, pembagian menjadi N kontak kecil memberi gaya lepas sebanding dengan √N, tetapi tidak membuktikan semua spatula nyata menanggung beban serentak atau menetapkan beban maksimum hewan. Percobaan menemukan adhesi gesek yang bergantung pada gaya geser, hiperekstensi saat pelepasan, dan pembersihan diri melalui kontak dalam kondisi tertentu. Persamaan Kendall adalah model umum film tipis, bukan hukum terukur untuk gaya atau waktu pelepasan tokek.


Hasil ini juga menunjukkan bahwa adhesi tokek tidak dapat dijelaskan hanya dengan satu persamaan atau satu sifat material.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.

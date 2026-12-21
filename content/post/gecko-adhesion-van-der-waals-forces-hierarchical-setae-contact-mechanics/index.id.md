---
title: "Mengapa Tokek Bisa Berjalan Terbalik di Langit-Langit Kaca: Gaya Van der Waals, Seta Nano Hierarkis, dan Mekanika Kontak"
description: "Analisis fisika mendalam tentang adhesi biologis kering pada tokek (Gekko gecko): dari catatan Aristoteles dan eksperimen Kellar Autumn yang mematahkan tujuh hipotesis klasik hingga gaya dispersi kuantum Fritz London, elektrodinamika Hamaker-Lifshitz, hierarki 7 tingkat seta-spatula, prinsip pemecahan kontak JKR, dan persamaan pengelupasan Kendall."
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

Dalam *Historia Animalium* Buku IX, Bab 9, Aristoteles (384–322 SM) menggambarkan burung pelatuk yang berlari naik-turun pada pohon, bahkan dengan kepala menghadap ke bawah, lalu membandingkannya dengan kadal tokek. Subjek bagian itu adalah burung pelatuk; teks tersebut bukan uraian langsung tentang tokek yang berlari terbalik. Di sini bagian itu dikutip sebagai perbandingan kuno ([terjemahan bahasa Inggris, Buku IX, Bab 9](https://penelope.uchicago.edu/aristotle/histanimals9.html)).

Tokek (*Gekko gecko*) merupakan spesies berukuran besar; ukuran tubuh berbeda menurut jenis kelamin dan individu. Studi pemanjatan vertikal pada spesies lain, *Hemidactylus garnotii*, melaporkan kecepatan maksimum $0,77\,	ext{m/s}$ dan frekuensi langkah $15\,	ext{Hz}$. Studi lain melaporkan interval langkah tipikal sekitar $20\,	ext{ms}$. Kecepatan dan pola berjalan berbeda menurut spesies serta kondisi, sehingga angka tersebut bukan nilai universal ([pemanjatan vertikal](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adhesi dan pelepasan jari kaki](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Bantalan jari tokek menggunakan adhesi kering melalui seta berkeratin, bukan lem cair. Perkiraan sekitar $130\,\text{kgf}$ yang sering dikutip mengasumsikan sekitar 6,5 juta seta pada seekor tokek tokay melekat serentak dengan gaya maksimum. Ini adalah ekstrapolasi teoretis, bukan demonstrasi bahwa tokek benar-benar dapat menopang beban tersebut; gaya sebenarnya bergantung pada jumlah seta yang menyentuh permukaan dan orientasinya ([Autumn & Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Bagaimana tokek memanjat permukaan vertikal dan beralih cepat antara melekat dan terlepas? Bagian berikut membahas gaya van der Waals, mekanika kontak, dan gerakan jari kaki, sambil membedakan perkiraan gaya teoretis dari kinerja yang diamati.

## 2. Menilai Hipotesis Adhesi Berdasarkan Hasil Eksperimen

Berbagai penjelasan adhesi tokek mencakup isapan, sekresi, gesekan sederhana, penguncian mekanis, gaya elektrostatik, dan gaya kapiler. Studi tahun 2000 dan 2002 menguji prediksi tertentu; keduanya tidak membuktikan bahwa gaya lain sama sekali tidak berperan pada semua permukaan, tingkat kelembapan, atau gerakan.

Pada 2000, satu seta yang diarahkan dengan benar dan diberi prabeban tegak lurus menghasilkan gaya adhesi maksimum rata-rata 194 ± 25 μN (n=28) setelah bergeser sekitar 5 μm. Gaya juga diukur pada permukaan sensor yang halus, dan hasilnya sesuai dengan adhesi antarmolekul. Gaya seluruh hewan yang dihitung dengan asumsi semua seta menempel maksimal secara serentak merupakan ekstrapolasi, bukan gaya yang dibuktikan dihasilkan tokek. Hasil ini tidak meniadakan semua kemungkinan kontribusi mekanis pada permukaan lain ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

Pada 2002, peneliti membandingkan jari kaki tokek tokay hidup dan seta yang diisolasi pada substrat berpolarisasi tinggi. Tegangan geser jari kaki adalah 0,213 ± 0,007 N/mm² pada GaAs yang sangat hidrofobik dan 0,218 ± 0,008 N/mm² pada Si, tanpa perbedaan signifikan (P > 0,5). Hasil ini menentang anggapan bahwa jembatan air kapiler diperlukan dan mendukung adhesi van der Waals dalam kondisi yang diuji. Hasil ini tidak meniadakan semua pengaruh sekunder kelembapan ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Berdasarkan bukti tersebut, isapan atau gesekan saja tidak menjelaskan adhesi yang diamati, dan sekresi tidak didukung sebagai mekanisme utama. Gaya elektrostatik maupun jembatan kapiler juga tidak didukung sebagai penjelasan yang diperlukan. Gesekan tetap dapat bekerja bersama adhesi; eksperimen ini tidak membuktikan bahwa penguncian mekanis pada permukaan kasar atau pengaruh kelembapan selalu nol. Studi tersebut mendukung kontribusi penting interaksi van der Waals terhadap adhesi kering dalam kondisi yang diuji.

## 3. Arsitektur Hierarkis 7 Tingkat dan Kriteria Dahlquist

Gaya van der Waals hanya bekerja pada jarak $D_0 \approx 0{,}3\text{–}0{,}4\,\text{nm}$. Untuk mengikuti kekasaran permukaan dari skala milimeter hingga nanometer, tokek mengembangkan arsitektur hierarkis 7 tingkat:

```mermaid
flowchart TD
    L1["Tingkat 1: Individu Tokek (Gekko gecko)"] --> L2["Tingkat 2: 4 Kaki & 20 Jari (Digits)<br/>Mampu melakukan hiperekstensi digital distal-ke-proksimal"]
    L2 --> L3["Tingkat 3: Lamela Subdigital (Scansors / Lamellae)<br/>15–20 lamela per jari | Luas total A₀ ≈ 220 mm² (2,2 cm²)"]
    L3 --> L4["Tingkat 4: Seta β-Keratin (Setae)<br/>Panjang L ≈ 100 μm, diameter d ≈ 4,2 μm | Kerapatan ~ 14.000/mm² (~ 2–3 juta total)"]
    L4 --> L5["Tingkat 5: Percabangan Hierarkis (Branches)<br/>Bifurkasi bertingkat menjadi cabang berdiameter 1–2 μm"]
    L5 --> L6["Tingkat 6: Nano-Spatula Terminal (Spatulae)<br/>100–1.000 spatula per seta (~ 1–2 miliar total!) | Lebar ~ 200 nm, tebal ujung ~ 5 nm"]
    L6 --> L7["Tingkat 7: Rantai β-Keratin & Dipol Kuantum<br/>Kontak rapat pada celah D₀ ≈ 0,35 nm melalui gaya dispersi London"]
```

### 3.1 Dari lamela ke seta dan spatula

Di bawah setiap jari terdapat sekitar 15–20 lamela yang saling bertumpuk; luas tampak seluruh bantalan kaki kira-kira $220\,\text{mm}^2$. Sinus vaskular berisi darah dan jaringan tendon lateral membantu bantalan mengikuti gelombang permukaan pada skala milimeter.

Lamela membawa barisan seta yang rapat. Panjang seta sekitar $30$–$130\,\mu\text{m}$ dan diameternya $4,2$–$5\,\mu\text{m}$; kerapatannya diperkirakan sekitar 14.000 per $\text{mm}^2$. Autumn et al. (2000) mencatat sekitar 500.000 seta per kaki, atau sekitar $2\times10^6$ untuk empat kaki. Perkiraan lain dari luas dan kerapatan menghasilkan sekitar $3,08\times10^6$, jadi jumlah total bergantung pada metode penghitungan.

Setiap seta bercabang beberapa tingkat dan berakhir pada sekitar 100–1.000 spatula. Bagian ujungnya sekitar $200\,\text{nm}$ lebar dan $5$–$10\,\text{nm}$ tebal, dengan tangkai sekitar $0,5\,\mu\text{m}$ panjang. Jumlah spatula untuk empat kaki diperkirakan sekitar $2\times10^8$ hingga $2\times10^9$. Angka-angka ini merupakan estimasi dari studi, bukan hitungan tetap untuk setiap individu.

### 3.2 Modulus Efektif dan Kriteria Dahlquist: Model dan Pengukuran

Kriteria Dahlquist adalah pedoman empiris untuk perekat peka tekanan: modulus Young sekitar 100 kPa atau kurang pada suhu ruang dan 1 Hz dikaitkan dengan sifat lengket. Ini bukan hukum universal atau uji langsung adhesi tokek.

Model sederhana memperlakukan seta silindris miring sebagai balok kantilever dan susunannya sebagai lapisan kontinu:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Dengan E_bulk=2 GPa, r=2.1 μm, L=100 μm, s=8.5 μm, dan α₀=45°, model menghasilkan sekitar 179 kPa. Ini perkiraan ideal, bukan hasil ukur. Autumn et al. (2006) mengukur susunan seta terisolasi: 83 ± 4.0 kPa pada kompresi vertikal, 86 ± 4.4 kPa pada +45° searah tarikan alami, dan 110 ± 4.7 kPa pada −45° berlawanan arah. Susunan itu bersifat elastis dengan kekakuan terarah, bukan perekat viskoelastis. Kesesuaian penuh dengan kriteria pada semua arah tidak terbukti ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Anggaran gaya kuantitatif: dari satu spatula hingga batas teoretis untuk seluruh hewan

Huber et al. (2005) mengukur gaya lepas sekitar $10\,\text{nN}$ pada satu spatula dengan mikroskop gaya atom. Dalam studi *Nature* tahun 2000, Autumn et al. memakai sensor kantilever MEMS piezoresistif dua sumbu untuk mengukur gaya satu seta tokek tokay yang diisolasi:

- Dalam kondisi kontak yang lazim, gaya lepas adhesif satu seta diperkirakan $40\,\mu\text{N}$; satu seta membawa sekitar 100–1.000 spatula.
- Pada eksperimen gaya, seta menerima prabeban normal maksimum sekitar $15\,\mu\text{N}$, lalu ditarik sejauh kira-kira $5\,\mu\text{m}$ sejajar substrat. Dalam kondisi ini, gaya geser puncak yang diukur adalah $194\pm25\,\mu\text{N}$, atau sekitar $200\,\mu\text{N}$.

Ekstrapolasi ke seluruh hewan adalah batas atas hipotetis, bukan beban angkut yang diukur. Dengan $2\times10^6$ seta dan $40\,\mu\text{N}$ per seta, hasil perkaliannya $80\,\text{N}$ (sekitar $8{,}2\,\text{kgf}$). Jika memakai gaya geser puncak sekitar $200\,\mu\text{N}$, hasil bergantung pada jumlah seta: $2\times10^6$ seta memberi $400\,\text{N}$ (sekitar $41\,\text{kgf}$); perkiraan kasar $220\,\text{mm}^2\times14.000$ seta/$\text{mm}^2$ memberi $3{,}08\times10^6$ seta dan $616\,\text{N}$ (sekitar $63\,\text{kgf}$). Autumn dan Peattie (2002) secara terpisah mengutip perkiraan $6{,}5\times10^6$ seta, setara $1.300\,\text{N}$ (sekitar $133\,\text{kgf}$). Semua perhitungan ini mengandaikan setiap seta membuat kontak serentak dengan orientasi ideal.

Sebagai pembanding in vivo yang terpisah, Irschick et al. (1996) mengukur gaya bertahan rata-rata $20{,}04\pm1{,}33\,\text{N}$ pada *Gekko gecko* di permukaan yang hampir vertikal. Dalam protokolnya, kedua kaki depan berada di atas pelat gaya dan kadal ditarik ke bawah; ini bukan pengukuran dengan keempat kaki. Massa tubuh rata-rata tokek tokay dalam sampel adalah $43{,}4\pm1{,}48\,\text{g}$. Hasil ini berbeda dari batas atas teoretis di atas dan tidak membuktikan bahwa hewan dapat membawa beban hasil perhitungan tersebut.

## 4. Gaya van der Waals: dari molekul ke kontak makroskopis

Adhesi kering antara spatula tokek dan permukaan kaca atau semikonduktor dapat melibatkan interaksi van der Waals antarmolekul. Interaksi pasangan molekul harus dibedakan dari geometri permukaan nyata; persamaan berikut adalah model ideal.

### 4.1 Tiga komponen interaksi van der Waals

Untuk dua molekul netral yang berjarak $r$, potensial van der Waals merangkum kontribusi Keesom (orientasi dipol permanen), Debye (induksi), dan London (dispersi):
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
Kontribusi Keesom bergantung pada orientasi termal dipol permanen, sedangkan Debye melibatkan dipol terinduksi. Dispersi London juga bekerja pada molekul nonpolar melalui dipol sesaat yang berkorelasi, sehingga relevan bagi β-keratin nonpolar.

### 4.2 Asal kuantum dispersi London

Dalam model sederhana London, awan elektron diperlakukan sebagai osilator harmonik terkopel dengan frekuensi $\omega_i$ dan polarizabilitas $\alpha_i$. Dipol rata-rata pada keadaan dasar bernilai nol, tetapi fluktuasi kuantumnya tidak hilang. Teori perturbasi orde kedua menghasilkan potensial tarik:
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 Pendekatan Hamaker dan model bola-bidang

Pada 1937, Hamaker mengintegralkan potensial pasangan molekul pada dua benda makroskopis. Untuk ujung berbentuk bola berjari-jari $R$ pada jarak $D_0\ll R$ dari bidang datar, diperoleh:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Dengan asumsi $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$, dan $D_0=0{,}35\,\mathrm{nm}$, model memperkirakan gaya sekitar $13{,}6\,\mathrm{nN}$. Huber dkk. mengukur gaya adhesi sekitar $10\,\mathrm{nN}$ untuk satu spatula. Orde besarnya serupa, tetapi hitungan bergantung pada parameter material dan geometri kontak ideal yang diasumsikan; ini bukan pengukuran langsung atau prediksi universal ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

### 4.4 Teori Lifshitz dan permukaan nyata

Penjumlahan pasangan Hamaker hanya mendekati efek elektromagnetik banyak-benda dalam material rapat. Teori Casimir–Lifshitz menggambarkan interaksi material 1 dan 2 melalui medium 3 berdasarkan respons dielektriknya. Salah satu pendekatan optik yang umum ialah:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
$\varepsilon_i$ dan $n_i$ masing-masing menyatakan respons dielektrik dan indeks bias material; pendekatan ini menyederhanakan ketergantungan frekuensinya. Dalam satu eksperimen kering, jari tokek menunjukkan adhesi geser serupa pada GaAs yang mudah terpolarisasi dan SiO$_2$ hidrofilik. Adhesi lebih lemah diamati pada PTFE kering, tetapi indeks bias saja tidak membuktikan penyebabnya. Perilaku berbeda dilaporkan pada PTFE basah, sehingga hasil tersebut tidak berlaku untuk semua permukaan dan kelembapan.

---

## 5. Prinsip Pemecahan Kontak ("Contact Splitting") melalui Mekanika Kontak JKR

### 5.1 Penurunan gaya lepas JKR (Johnson, Kendall, dan Roberts, 1971)

Dalam mekanika kontak Hertz, adhesi permukaan diabaikan: bola elastis berjari-jari $R$ yang ditekan dengan beban $P$ membentuk kontak berjari-jari $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$, tetapi tidak dapat menahan beban tarik. Pada 1971, Johnson, Kendall, dan Roberts memasukkan kerja adhesi termodinamika $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ ke teori kontak elastis. Modulus efektifnya adalah $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

Energi total mencakup regangan elastis, potensial beban luar, dan energi permukaan yang diperoleh saat terbentuk area kontak $\pi a^2$, yaitu $U_S=-\pi a^2W_{\text{ad}}$. Meminimalkan energi total terhadap jari-jari kontak menghasilkan persamaan kesetimbangan JKR:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Bahkan tanpa beban luar ($P=0$), energi permukaan menghasilkan jari-jari kontak terbatas $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Saat beban tarik meningkat ($P<0$), solusi menjadi tak stabil ketika diskriminan di dalam akar mencapai nol:

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Karena itu, gaya lepas maksimum untuk kontak hemisfer adalah $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. Pada batas DMT untuk kontak lebih kaku dan berjari-jari lebih kecil, koefisiennya menjadi $2\pi W_{\text{ad}}R$. JKR dan DMT sama-sama memprediksi ketergantungan linear pada jari-jari; pada rezim antara Maugis–Dugdale koefisien berubah. Aturan penskalaan yang sama hanya boleh digunakan bila kontak tetap pada rezim yang sama.

### 5.2 Penurunan penguatan $\sqrt{N}$ melalui pemecahan kontak

Pertimbangkan satu bantalan hemisfer dengan jari-jari tampak $R_0$ dan luas proyeksi $A_0=\pi R_0^2$. Gaya lepas JKR-nya adalah $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Jika area yang sama dibagi menjadi $N$ subkontak hemisfer serupa berjari-jari $r_N$ dengan fraksi pengisian area tetap:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

Gaya tiap subkontak turun menjadi $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Jika $N$ subkontak bekerja paralel dan berbagi beban, gaya total idealnya adalah:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Jadi, dalam model ideal, membagi kontak menjadi $10^9$ elemen meningkatkan gaya sekitar $\sqrt{10^9}\approx31.623$ kali. Secara geometris, keliling kontak total bertambah dari $2\pi R_0$ menjadi $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Penurunan ini mengasumsikan luas tampak dan kondisi permukaan yang sebanding; tidak menjamin semua kontak nyata menahan beban serentak atau faktor yang sama berlaku ketika rezim mekanik berubah.

### 5.3 Penskalaan alometrik pada struktur adhesif komparatif

Dalam penskalaan geometris isometrik, massa tubuh $m$ bertambah sebanding dengan pangkat tiga panjang karakteristik $L$ ($m\propto L^3$), sedangkan luas bantalan mengikuti $A_0\propto L^2\propto m^{2/3}$. Agar gaya JKR ideal ($F_{\text{total}}\propto\sqrt{N}R_0$) mengikuti berat tubuh, diperlukan $N\propto m^{4/3}$. Karena itu, kerapatan areal kontak terminal $\rho_A=N/A_0$ mengikuti:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb, dan Spolenak (2003) membandingkan kerapatan elemen terminal pada sistem perekat berbulu dari beberapa kelompok hewan. Regresi yang dilaporkan adalah $\log N_A=13.8+0.699\log m$ ($m$ dalam kg, $N_A$ dalam $\text{m}^{-2}$, dan $R=0.919$), mendekati kemiringan teoretis $2/3$. Artikel itu tidak melaporkan pengukuran pada 300 spesies; hasil tersebut adalah kecenderungan dalam sampel perbandingan, bukan hukum universal. Diameter elemen terminal pada hewan yang diteliti berkisar $0.2$–$5.0\,\mu\text{m}$. Model menghubungkan massa dan kerapatan berdasarkan asumsinya, tetapi tidak dengan sendirinya membuktikan jalur evolusi tertentu.

### 5.4 Ketidakpekaan terhadap cacat dan adaptasi pada permukaan kasar fraktal

Pembagian kontak pada skala nanometer melibatkan pertimbangan mekanika fraktur selain aturan ideal $\sqrt{N}$.

1. **Parameter Tabor dan transisi JKR–DMT.** Parameter Tabor tak berdimensi membantu membedakan rezim kontak adhesif:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   Untuk $\mu_T \gg 5$, kontak mendekati batas JKR, dengan $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; untuk $\mu_T \ll 0.1$, kontak mendekati batas DMT, dengan $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. Di rezim antara Maugis–Dugdale, koefisien bergantung pada parameter transisi yang juga berubah terhadap ukuran kontak. Karena itu, koefisien yang sama atau aturan universal $\sqrt{N}$ tidak dapat diasumsikan untuk kontak yang melintasi rezim berbeda.

2. **Sensitivitas bentuk kontak dan jari-jari kritis (Gao & Yao, 2004).** Cacat dan retakan dapat memusatkan tegangan sehingga kekuatan adhesi lebih rendah daripada kekuatan teoretis $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0$. Model serat silindris Gao dan Yao memberikan hubungan jari-jari kritis:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   Dengan parameter ilustratif $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$, dan $\sigma_{\text{th}} \approx 30\,\text{MPa}$:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   Jari-jari kritis ini bergantung pada model dan parameternya. Nilai tersebut bukan lebar spatula; lebar 100–200 nm yang dilaporkan adalah besaran berbeda. Hasil ini juga tidak membuktikan bahwa retakan tidak muncul di semua spatula nyata atau bahwa evolusi menyesuaikan lebarnya dengan jari-jari tersebut.

3. **Kekasaran fraktal dan struktur hierarkis.** Sebagian permukaan swa-afine dapat didekati dengan spektrum daya $C(q)\propto q^{-2(1+H)}$; eksponen $H$ bergantung pada bahan dan rentang skala pengukuran. Model teoretis serat hierarkis Yao dan Gao (2006) memprediksi toleransi cacat yang lebih baik pada beberapa skala dengan asumsi tertentu. Patahnya serat itu sendiri membatasi toleransi tersebut; model tidak menjamin retakan tak pernah merambat atau sistem adhesi nyata tak dapat gagal.

---

## 6. Adhesi Terarah dan Pelepasan Bantalan Jari Kaki

Persamaan Kendall (1975) menjelaskan pengelupasan film elastis umum dari substrat kaku dengan memperhitungkan peregangannya:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

Dalam persamaan ini, $R(\dot{c})$ adalah energi fraktur antarmuka per satuan luas pada kecepatan retak $\dot{c}$; besaran ini bukan kerja adhesi termodinamika dan dapat bergantung pada kecepatan retak.


Ini adalah model film umum, bukan dengan sendirinya model tervalidasi untuk pelepasan jari tokek.

Autumn et al. (2006) mengukur susunan seta terisolasi dan jari tokek hidup. Sudut pelepasan rata-rata adalah $25.5\pm0.2^\circ$ pada jari hidup ($N=181$), $24.6\pm0.9^\circ$ pada susunan terisolasi, dan $30.0\pm0.27^\circ$ pada seta terisolasi. Adhesi meningkat bersama gaya geser, sementara sudut pelepasan hampir tetap dalam rentang gaya yang diuji. Karena itu, penulis menolak model pengelupasan pita pada skala makro untuk jari tokek dan mengajukan adhesi gesek. Hiperekstensi jari kaki teramati saat pelepasan, tetapi tidak membuktikan bahwa persamaan Kendall memprediksi gaya atau waktu pelepasan tokek.

## 7. Pembersihan Diri Kering (*Self-Cleaning*) dan Aplikasi Biomimetika (Pencengkeram Antariksa NASA JPL)

1. <strong>Pembersihan diri lewat kontak (Hansen & Autumn, 2005)</strong>: Studi ini memakai mikrosfer silika-alumina dengan radius rata-rata $2{,}5\,\mu\text{m}$. Setelah delapan kontak simulasi, jari tokek hidup rata-rata memulihkan $35{,}65\%$ gaya yang hilang akibat kontaminasi (SD $34{,}09\%$), cukup agar satu jari dapat menopang berat tubuh. Susunan seta terisolasi memulihkan rata-rata $51{,}00\%$ gaya yang hilang setelah empat kontak. Penjelasan energi tentang perpindahan partikel ke substrat bersih bergantung pada asumsi konstanta Hamaker dan jarak celah yang sebanding; jarak celah tidak diukur.
2. <strong>Gripper NASA JPL yang terinspirasi tokek dan uji Astrobee di ISS</strong>: Halaman proyek JPL menjelaskan pengujian pada lebih dari 30 jenis permukaan wahana antariksa dan di ruang vakum bersuhu dingin. Laporan JPL tahun 2014 menyebut suhu −60 °C untuk uji termal-vakum, tetapi tidak mencantumkan persentase kinerja yang dipertahankan. Pada 2021, NASA melaporkan uji terpisah perekat tersebut dengan Astrobee di ISS ([proyek JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/); [laporan JPL 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/); [laporan NASA tentang Astrobee](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

## 8. Kesimpulan: adhesi tokek pada berbagai skala

Adhesi tokek menggabungkan gaya antarmolekul, struktur hierarkis, mekanika kontak, dan gerakan saat berjalan. Percobaan kering mendukung kontribusi penting interaksi van der Waals, tetapi tidak menunjukkan bahwa kekasaran, kelembapan, atau faktor lingkungan lain selalu dapat diabaikan.

Dengan parameter asumsi, model Hamaker bola-bidang memberi perkiraan ilustratif sekitar 13,6 nN untuk satu spatula. Huber dan kolega mengukur gaya adhesi AFM sekitar 10 nN pada satu spatula; keduanya seorde, tetapi model tidak terbukti mereplikasi kontak sebenarnya. Modulus efektif susunan seta berbeda menurut arah beban; nilai Dahlquist sekitar 100 kPa adalah panduan empiris untuk perekat peka tekanan, bukan jaminan universal. Dalam model JKR ideal dengan luas tetap, pembagian menjadi N kontak kecil memberi gaya lepas sebanding dengan √N, tetapi tidak membuktikan semua spatula nyata menanggung beban serentak atau menetapkan beban maksimum hewan. Percobaan menemukan adhesi gesek yang bergantung pada gaya geser, hiperekstensi saat pelepasan, dan pembersihan diri melalui kontak dalam kondisi tertentu. Persamaan Kendall adalah model umum film tipis, bukan hukum terukur untuk gaya atau waktu pelepasan tokek.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313.
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256.
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606.
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Irschick, D. J., Austin, C. C., Petren, K., Fisher, R. N., Losos, J. B., & Ellers, O. (1996). "A comparative analysis of clinging ability among pad-bearing lizards." *Biological Journal of the Linnean Society*, 59(1), 21–35. https://doi.org/10.1111/j.1095-8312.1996.tb01451.x.
22. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
23. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
24. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
25. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.

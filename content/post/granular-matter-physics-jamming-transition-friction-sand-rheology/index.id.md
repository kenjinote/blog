---
title: "Apakah Pasir Padat atau Cair? Fisika Ganjil Materi Butiran dan Transisi Jamming"
date: 2026-10-14T01:00:00+09:00
slug: "granular-matter-physics-jamming-transition-friction-sand-rheology"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Sains"
  - "Fisika"
tags:
  - "Materi Butiran"
  - "Transisi Jamming"
  - "Rantai Gaya"
  - "Jam Pasir"
  - "Dilatasi"
  - "Fisika Non-linear"
---

Ambil segenggam pasir pantai kering, butiran-butiran kecil akan mengalir lembut di sela-sela jari laksana air. Namun, tumpuk pasir tersebut menjadi gundukan dan berdirilah di atasnya: pasir itu akan menopang bobot tubuh Anda sekokoh pelat beton. Tuang pasir ke dalam corong atau jam pasir: pasir mengalir seperti fluida. Jika bukaannya cukup besar, laju aliran tunak bahan granular dapat hanya sedikit bergantung pada tinggi isi. Kocok toples kacang campuran: kacang Brasil yang paling besar dan berat justru terdorong ke permukaan.

Pasir, biji-bijian, bubuk farmasi, dan regolit pada asteroid: semua kumpulan makroskopis partikel diskrit ini disebut dalam fisika sebagai <strong>materi butiran (Granular Matter)</strong>.

Materi butiran tidak dapat diklasifikasikan ke dalam wujud zat biasa. Energi potensial gravitasi satu butir pasir jauh melampaui fluktuasi termal ($k_B T$), dan energi mekanik terdisipasi secara ireversibel melalui gesekan dan tumbukan inelastis. Fisikawan peraih Nobel Pierre-Gilles de Gennes menyebut materi butiran sebagai "wujud zat keempat".

Artikel ini mengupas mekanika tak lazim dari materi butiran: efek Janssen dan saturasi tegangan silo, rantai gaya (force chains), dilatasi Reynolds, hukum Beverloo pada jam pasir, hingga transisi jamming dan kekritisan swa-organisasi.

---

## 1. Keadaan materi keempat: sifat atermal dan disipasi energi

### 1.1 Fluktuasi termal dapat diabaikan pada skala butiran

Dalam termodinamika fluida molekuler dan medium kontinu seperti air dan udara, energi termal $k_B T$ sebanding dengan suhu absolut $T$. Pada suhu ruang ($300\,\text{K}$), $k_B T$ bernilai sekitar $4.14 \times 10^{-21}\,\text{J}$; $k_B$ adalah konstanta Boltzmann. Energi ini menggerakkan gerak Brown molekul dan berperan dalam difusi.

Ambil contoh sebutir pasir kuarsa biasa dengan diameter $d = 1\,\text{mm}$ dan massa jenis $\rho = 2.5 \times 10^3\,\text{kg/m}^3$. Massanya $m$ adalah:
$$m = \frac{\pi}{6} \rho d^3 \approx \frac{3.1416}{6} \times (2500) \times (10^{-3})^3 \approx 1.31 \times 10^{-6}\,\text{kg} = 1.31\,\text{mg}$$

Energi potensial gravitasi $\Delta E_g$ yang diperlukan untuk mengangkat butiran setinggi diameternya ($h = 1\,\text{mm}$) adalah:
$$\Delta E_g = m g h = (1.31 \times 10^{-6}\,\text{kg}) \times (9.8\,\text{m/s}^2) \times (10^{-3}\,\text{m}) \approx 1.28 \times 10^{-8}\,\text{J}$$

Perbandingan energi tersebut dengan energi termal adalah:
$$\frac{\Delta E_g}{k_B T} \approx \frac{1.28 \times 10^{-8}}{4.14 \times 10^{-21}} \approx 3.1 \times 10^{12}$$

Perbandingan ini menunjukkan bahwa pada butiran berukuran sekitar 1 mm, fluktuasi termal biasanya dapat diabaikan untuk penyusunan ulang pada skala butiran. Hal ini tidak berarti suhu termodinamika atau setiap besaran yang disebut “suhu efektif” sama dengan nol mutlak. Dalam sistem granular yang digerakkan dari luar, suhu granular dapat menggambarkan fluktuasi kecepatan; makna dan nilainya bergantung pada keadaan sistem dan definisi yang digunakan ([Baldassarri et al. (2005)](https://arxiv.org/abs/cond-mat/0501488); [Bi et al. (2015)](https://arxiv.org/abs/1404.1854)).

```mermaid
flowchart TD
    subgraph PerbandinganTermodinamika["Sistem molekuler dan materi granular"]
        Molekuler["Sistem molekuler (air dan gas)<br>Energi termal k_B T ≫ gravitasi<br>Gerak Brown spontan dan entropi"]
        Granular["Materi granular (pasir dan butiran)<br>Gravitasi mgh ≫ k_B T (rasio 10^12)<br>Penyusunan ulang termal dapat diabaikan pada skala butiran"]
    end
    Molekuler --> Kesetimbangan["Termodinamika kesetimbangan"]
    Granular --> TakSetimbang["Tak setimbang, disipasi oleh gesekan, dan penyumbatan metastabil"]
```

### 1.2 Disipasi energi dalam tumbukan tidak elastis

Tumbukan antarbutir kering sering menghilangkan sebagian energi kinetik melalui gesekan atau deformasi butir. Model tumbukan sederhana menggambarkannya dengan koefisien restitusi $e<1$. Namun, koefisien ini bergantung pada bahan dan kondisi tumbukan; satu nilai tidak berlaku untuk semua sistem atau tumbukan.

Dalam gas granular tanpa masukan energi dari luar, tumbukan berulang mengurangi fluktuasi kecepatan. Butiran dapat membentuk kluster pada kondisi tertentu, tetapi itu tidak berarti sistem pasti membeku dalam waktu terbatas. Sistem yang digerakkan oleh getaran atau geseran dapat mempertahankan keadaan nonequilibrium ketika masukan energi mengimbangi disipasi (lihat [studi eksperimen gas granular yang mendingin bebas](https://arxiv.org/abs/0803.3567)).

---

## 2. Model Janssen: kejenuhan tegangan di silo dan asumsi

### 2.1 Perbedaan dari tekanan hidrostatik

Dalam cairan diam berdensitas $\rho_f$, tekanan ukur pada kedalaman $z$ adalah $P(z)=\rho_f g z$. Material granular dapat berperilaku berbeda karena gesekan pada dinding silo silindris menopang sebagian beban. Model Janssen tahun 1895 mengidealkan kejenuhan tegangan vertikal di dalam silo.

### 2.2 Keseimbangan gaya dan asumsi model

Kedalaman $z$ diukur ke bawah dari permukaan bebas dan jari-jari silo adalah $R$. Untuk densitas curah $\rho_b$, tegangan vertikal $\sigma_v$, dan tegangan geser dinding $\tau_w$, keseimbangan gaya pada lapisan horizontal tipis memberi
$$\frac{d\sigma_v}{dz}=\rho_b g-\frac{2}{R}\tau_w.$$
Model Janssen mengasumsikan gesekan dinding cukup termobilisasi, $\tau_w=\mu_w\sigma_h$, serta rasio tegangan tetap $K=\sigma_h/\sigma_v$. Di sini $\mu_w$ adalah koefisien gesekan dinding dan $\sigma_h$ tegangan horizontal. Ini asumsi model; rasio dan keadaan gesekan dapat berubah terhadap kedalaman di silo nyata.

Dengan $\lambda=R/(2K\mu_w)$ dan syarat permukaan bebas $\sigma_v(0)=0$, model menghasilkan
$$\sigma_v(z)=\rho_b g\lambda\left(1-e^{-z/\lambda}\right).$$
Model ideal memprediksi $\sigma_v\approx\rho_bgz$ dekat permukaan dan mendekati $\rho_b g\lambda$ pada kedalaman besar. Hasil pengukuran dapat menyimpang dari bentuk eksponensial sederhana ini (lihat [komentar tentang makalah asli Janssen](https://arxiv.org/abs/cond-mat/0511618)). Persamaan ini saja tidak menjelaskan laju aliran jam pasir yang hampir tidak bergantung pada tinggi isiannya: aliran juga dipengaruhi ukuran lubang dan butir, gesekan, serta rezim aliran; tegangan dasar saja tidak menjelaskan laju terukur (lihat [studi aliran jam pasir](https://arxiv.org/abs/2104.08186)).
## 3. Rantai gaya: penyaluran beban yang tidak merata

### 3.1 Jaringan gaya dalam eksperimen fotoelastik

Gaya kontak dalam material granular tidak selalu terbagi merata ke semua butir. Eksperimen pada susunan partikel fotoelastik yang hampir dua dimensi menunjukkan beban terkonsentrasi pada sebagian kontak dan membentuk jaringan bercabang menyerupai rantai. Pola ini disebut rantai gaya atau jaringan gaya. Strukturnya bergantung pada susunan partikel, gesekan, pembebanan, dan skala pengamatan; gaya kontak individual berbeda dari medan tegangan makroskopik.

### 3.2 Distribusi gaya kontak

Gaya kontak dapat dinormalisasi sebagai $f=F/\langle F\rangle$. Pada banyak susunan granular statis, penelitian melaporkan ekor yang kira-kira eksponensial pada gaya besar. Bagian gaya kecil dan rincian distribusinya berubah menurut bahan, susunan, gesekan, kondisi batas, dan metode pengukuran. Jadi, bentuk atau laju peluruhannya bukan konstanta universal untuk semua sistem; kontak lemah pun tetap dapat menanggung beban.

### 3.3 Penyusunan ulang jalur beban

Saat pembebanan atau kondisi batas berubah, jaringan kontak dan jalur gaya besar dapat tersusun ulang. Perubahan kontak setempat dapat memengaruhi respons keseluruhan, tetapi rantai gaya bukan kolom ramping sederhana dengan aturan tekuk universal. Pergerakan suatu fraksi kecil butir yang tetap juga tidak selalu memicu keruntuhan. Likuefaksi tanah dan kegagalan lereng melibatkan banyak faktor, termasuk tekanan pori, kepadatan, drainase, dan gaya antarbutir.

Contoh pengukuran fotoelastik dan statistik jaringan gaya diberikan oleh [Kollmer dan Daniels (2017)](https://arxiv.org/abs/1703.09169). Perbedaan gaya pada skala butir dan tegangan rata-rata dibahas oleh [Goldenberg dan Goldhirsch (2003)](https://arxiv.org/abs/cond-mat/0308603).
## 4. Dilatansi Reynolds: perubahan volume saat digeser

### 4.1 Mengapa pasir basah dapat tampak pucat dan kering sesaat

Saat menginjak pasir jenuh di dekat garis air, area di sekitar jejak kaki dapat tampak pucat dan kering untuk sementara. Ketika pasir padat mengembang akibat geseran, ruang pori bertambah dan tekanan air setempat turun. Air kemudian berpindah dari pasir jenuh di sekitarnya ke pori baru; sebelum air tiba, permukaan dapat terlihat kering. Setelah butir mereda dan air kembali, tampilannya berubah lagi. Contoh ini bergantung pada tingkat kejenuhan dan kondisi drainase.

### 4.2 Susunan padat di bawah geseran

Partikel tidak dapat saling menembus. Ketika susunan padat yang memiliki gesekan mengalami geseran, butir dapat bergerak naik melewati tetangganya sehingga volume susunan bertambah. Inilah dilatansi Reynolds. Susunan yang longgar justru dapat memadat saat digeser. Ekspansi atau kontraksi bergantung pada kepadatan awal, tekanan kurungan, bentuk partikel, dan lintasan tegangan.

### 4.3 Keadaan kritis dan kekuatan geser

Pada keadaan kritis dalam mekanika tanah, geseran berlanjut pada volume dan tegangan yang stabil, sementara laju dilatansi mendekati nol. Kepadatan pada keadaan ini bergantung pada tekanan kurungan dan bahan. Pasir padat dapat mengembang pada awal geseran dan mencapai kekuatan puncak, tetapi hubungan tegangan-dilatansi bergantung pada bahan, kepadatan, lintasan tegangan, dan model; tidak ada satu persamaan universal yang berlaku untuk semua kasus.

Tentang pasir pantai basah yang sementara tampak kering serta persaingan antara dilatansi dan pemadatan akibat aliran, lihat [Kabla dan Senden (2009)](https://doi.org/10.1103/PhysRevLett.102.228301). Contoh respons geser yang bergantung pada bentuk partikel dibahas dalam studi [reologi kuasistatik](https://arxiv.org/abs/0805.0178).
## 5. Hukum Beverloo dan aliran granular

Pada cairan ideal yang mengalir melalui lubang kecil, hubungan Torricelli $v=\sqrt{2gH}$ mengaitkan kecepatan keluarnya dengan tinggi cairan $H$. Sebaliknya, aliran granular tunak melalui bukaan yang cukup besar dapat hanya sedikit bergantung pada tinggi isi. Ini tidak berarti laju aliran selalu benar-benar konstan: sifat partikel, bentuk bukaan, gesekan dinding, kepadatan susunan, dan keadaan transien juga berpengaruh.

Untuk aliran tiga dimensi melalui bukaan bundar, hukum Beverloo merupakan persamaan empiris yang mencocokkan laju aliran massa hasil pengamatan:

$$W = C \rho_b g^{1/2} (D - k d)^{5/2}$$

Di sini $W$ adalah laju aliran massa, $\rho_b$ massa jenis curah, $g$ percepatan gravitasi, $D$ diameter bukaan, dan $d$ diameter partikel yang mewakili. Koefisien tak berdimensi $C$ dan $k$ bergantung pada partikel, bukaan, dan kondisi aliran; keduanya bukan konstanta universal. Bentuk ini terutama digunakan untuk bukaan bundar yang cukup besar sehingga tidak terjadi penyumbatan persisten. Bukaan berbentuk lain, seperti celah, belum tentu mengikuti eksponen yang sama.

Skala $D^{5/2}$ selaras dengan luas efektif berorde $D^2$ dikalikan kecepatan karakteristik berorde $\sqrt{gD}$, yang diperkirakan dari gravitasi dan skala bukaan. Argumen dimensional ini memberi alasan bagi penskalaan tersebut, tetapi tidak membuktikan satu mekanisme mikroskopis tertentu. Suku $(D-kd)$ adalah koreksi empiris untuk ukuran partikel yang terbatas. “Cincin kosong” merupakan gambaran untuk koreksi itu dan tidak mengharuskan terbentuknya zona kosong yang tegas ([Beverloo, Leniger and van de Velde (1961)](https://doi.org/10.1016/0009-2509(61)85030-6)).

Saat bukaan menjadi kecil dibandingkan ukuran partikel, lengkungan sementara atau persisten dapat menyumbatnya dan menghentikan aliran. Kemungkinan tersumbat tidak hanya ditentukan oleh rasio ukuran; bentuk dan gesekan partikel, geometri bukaan, kemampuan berubah bentuk, serta getaran juga berpengaruh. Karena itu, tidak ada satu nilai kritis universal untuk $D/d$ ([Wang et al. (2021)](https://arxiv.org/abs/2102.00958)).

---
## 6. Transisi jamming: model dan batas cakupan

Jamming menggambarkan kumpulan partikel tak teratur yang mulai mampu menahan tegangan dan melawan aliran tanpa mengkristal. Liu dan Nagel mengusulkan diagram fase konseptual dengan sumbu kerapatan, tegangan, dan suhu untuk membandingkan jamming pada bahan granular, koloid, busa, dan emulsi. Diagram ini merupakan kerangka perbandingan; diagram tersebut tidak membuktikan bahwa semua sistem memiliki mekanisme yang sama atau mengalami transisi fase termodinamika yang identik. Menganggap pasir bersuhu ruang sebagai $T=0$ adalah batas pemodelan atermal yang mengabaikan fluktuasi termal ([Liu and Nagel (1998)](https://www.nature.com/articles/23819)).

“Point J” merujuk pada batas jamming partikel tolak-menolak dalam limit suhu dan tegangan luar nol. Untuk bola tiga dimensi yang tanpa gesekan dan hampir monodispers, prosedur persiapan yang lazim dapat menghasilkan fraksi pengemasan batas sekitar $0{,}64$. Namun nilai tersebut bergantung pada sebaran ukuran dan cara persiapan; “random close packing” (RCP) tidak memiliki satu definisi universal yang tunggal. Pada susunan bola bergesekan, fraksi jamming dan jumlah kontak rata-rata berubah mengikuti gesekan dan riwayat persiapan; jumlah kontak tidak selalu enam ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306); [Silbert (2010)](https://doi.org/10.1039/C001973A); [Kamien and Liu (2007)](https://arxiv.org/abs/cond-mat/0701343)).

Bilangan koordinasi $Z$ adalah jumlah kontak rata-rata per partikel. Pada ambang jamming ideal bola tanpa gesekan, penghitungan kendala menghasilkan nilai isostatik $Z_c=2D$ dalam limit sistem besar, dengan $D$ sebagai dimensi ruang; dalam tiga dimensi, $Z_c=6$. Aturan ini tidak berlaku tanpa perubahan untuk setiap susunan bergesekan atau sistem berukuran terbatas. Hukum pangkat untuk jumlah kontak dan modulus elastis dekat jamming juga bergantung pada potensial interaksi, prosedur persiapan, dan besaran yang diukur; karena itu eksponen dan lonjakan modulus tidak boleh disajikan sebagai konstanta universal ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306)).

---

## 7. Segregasi akibat getaran: efek kacang Brasil

Dalam campuran yang digetarkan, partikel besar dapat terkumpul di atas partikel kecil. Pola pemisahan menurut ukuran ini disebut efek kacang Brasil. Namun, partikel besar atau berat tidak selalu naik. Arahnya bergantung pada kuat dan frekuensi getaran, massa jenis, bentuk dan gesekan partikel, serta geometri wadah.

Mekanisme yang diusulkan mencakup partikel kecil yang meresap ke celah akibat getaran, efek mirip gaya apung dari gerak partikel, dan konveksi granular yang didorong dinding wadah. Mekanisme ini dapat bersaing atau bekerja bersama; kepentingannya bergantung pada kondisi. Tidak ada penjelasan universal bahwa dua mekanisme selalu bekerja sama atau bahwa partikel besar selalu terperangkap permanen di permukaan ([Knight et al. (1993)](https://doi.org/10.1103/PhysRevLett.70.3728)).

Dalam kondisi tertentu, partikel besar justru turun; ini disebut efek kacang Brasil terbalik. Perubahan getaran dapat mengubah arah segregasi pada campuran yang sama ([Huerta and Ruiz-Suárez (2003)](https://doi.org/10.1103/PhysRevLett.90.014302); [Ellenberger et al. (2006)](https://doi.org/10.1016/j.powtec.2006.03.012)).

---

## 8. Longsoran, Sudut Lereng, dan Kekritisan yang Mengatur Dirinya Sendiri (SOC)

### 8.1 Sudut lereng saat diam dan mengalir

Gesekan dan kait-mengait antarbutir dapat menjaga lereng granular tetap diam hingga kemiringan tertentu; longsoran dapat mulai ketika kemiringan itu terlampaui. Saat butiran bergerak, lereng dapat berhenti pada sudut yang lebih kecil. Istilah dan nilai terukur untuk sudut mulai dan berhenti bergantung pada distribusi ukuran butir, kelembapan, wadah, persiapan, dan protokol eksperimen. Tidak ada satu nilai tetap yang berlaku untuk semua pasir.

### 8.2 Model tumpukan pasir BTW dan kekritisan yang mengatur dirinya sendiri

Model tumpukan pasir yang diajukan Bak, Tang, dan Wiesenfeld pada 1987 merupakan model kisi yang dikenal untuk mempelajari kekritisan yang mengatur dirinya sendiri (SOC). Butiran ditambahkan perlahan ke kisi. Jika tinggi lokal melampaui ambang, butiran dipindahkan ke situs tetangga; pelampauan berikutnya dapat memicu longsoran. Pada versi yang kehilangan butiran di batas, pemasukan perlahan dan relaksasi melalui longsoran terjadi berulang.

Bergantung pada asumsi model, distribusi ukuran longsoran dapat menunjukkan rentang dengan perilaku hukum pangkat. Namun, eksponen dan distribusinya bergantung pada model, dimensi, dan kondisi batas. SOC bukan hukum umum mapan yang menjelaskan semua fenomena kompleks seperti gempa bumi atau fluktuasi pasar. Identifikasi SOC pada sistem nyata memerlukan bukti dan pengujian tersendiri. Lihat model asli [Bak, Tang, dan Wiesenfeld (1987)](https://doi.org/10.1103/PhysRevLett.59.381).

## 9. Penerapan teknik dan eksplorasi planet

Mekanika granular berkaitan dengan rekayasa pemrosesan bubuk dan partikel, serta ilmu Bumi dan planet. Aliran, segregasi, pemadatan, dan penyumbatan bergantung pada bahan, geometri peralatan, kelembapan, dan kondisi operasi. Karena itu, penilaiannya menggabungkan eksperimen, model numerik, dan data lapangan.

| Bidang | Contoh masalah material granular |
|---|---|
| Proses farmasi dan kimia | Aliran bubuk, segregasi saat pencampuran, pemadatan, dan pengumpanan yang stabil |
| Teknik sipil dan mitigasi bahaya | Pergerakan dan pengendapan aliran puing, longsor lereng, dan longsoran salju |
| Konstruksi dan material | Gradasi serta susunan agregat; aliran dan pembentukan bubuk serta bahan beton |
| Pertambangan, penyimpanan, dan transportasi | Pengangkutan material pecahan, pengosongan silo dan hopper, pembentukan lengkungan dan sumbatan |
| Ilmu planet | Pergerakan regolit, tumbukan, dan pengambilan sampel dalam gravitasi rendah |

### 9.1 Asteroid Ryugu dan mekanika regolit

Hayabusa2 melakukan kontak pertama dengan permukaan asteroid Ryugu pada Februari 2019 dan mengumpulkan material permukaan. Pada April, wahana mengoperasikan Small Carry-on Impactor (SCI) yang membentuk kawah buatan; pada Juli, kontak kedua digunakan untuk mengumpulkan material bawah permukaan. Ini adalah operasi yang terpisah ([JAXA: kontak pertama](https://www.isas.jaxa.jp/en/topics/002051.html); [JAXA: kawah buatan SCI](https://www.isas.jaxa.jp/en/topics/002146.html)).

Pengamatan wahana menunjukkan Ryugu tertutup bongkahan batu dan memiliki porositas tinggi, sesuai dengan struktur timbunan puing. Karena gravitasi di permukaan asteroid sangat lemah, peran relatif gravitasi, kontak antarbutir, tumbukan, dan kohesi berbeda dari di Bumi. Gaya yang paling berpengaruh bergantung pada ukuran butir, kondisi permukaan, dan gerakannya. Lihat [Watanabe dkk. (2019)](https://doi.org/10.1126/science.aav8032) mengenai bentuk dan struktur internal Ryugu, serta [Arakawa dkk. (2020)](https://doi.org/10.1126/science.aaz1701) mengenai eksperimen tumbukan.

---

## 10. Kesimpulan: respons material granular bergantung pada keadaannya

Saat diam, pasir menopang beban melalui jaringan kontak. Saat mengalir, butiran tersusun ulang; ketika digetarkan kuat, butiran berulang kali bertumbukan. Gambaran seperti padat, cair, dan gas menangkap sebagian sifat keadaan tersebut, tetapi material granular adalah sistem nonequilibrium yang responsnya berubah sesuai kondisi.

Bentuk dan susunan butir, gesekan, tumbukan tidak elastis, serta penggerak eksternal semuanya berperan. Untuk memahami tumpukan pasir, silo, atau permukaan asteroid, kondisi setiap kasus perlu ditentukan dan modelnya dibandingkan dengan pengamatan.

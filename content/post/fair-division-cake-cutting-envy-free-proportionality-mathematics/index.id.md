---
title: "Bagaimana Memotong Kue Secara 'Adil'? Matematika Pembagian Tanpa Iri Hati"
date: 2026-10-14T01:00:00+09:00
draft: false
slug: "fair-division-cake-cutting-envy-free-proportionality-mathematics"
tags:
  - Matematika
  - Teori Permainan
  - Pengambilan Keputusan
  - Algoritma
  - Ekonomi
categories:
  - Matematika
image: "eyecatch.jpg"
math: true
---

Dalam membagi warisan keluarga, menyepakati harta gono-gini saat perceraian, atau menentukan pembagian kamar dan sewa antar teman sekamar, manusia selalu berhadapan dengan konsep <strong>keadilan (fairness)</strong>.

Metode klasik tertua untuk dua orang adalah: *«Satu orang memotong, satu orang memilih (Cut and Choose)»*. Pemotong berusaha membagi kue seimbang agar tidak rugi, sementara pemilih bebas mengambil bagian favoritnya.

Namun bagaimana jika ada <strong>tiga orang atau lebih</strong>?
Dan bagaimana jika kue tersebut tidak seragam (setengah cokelat, setengah stroberi) dan para peserta memiliki selera yang sangat berbeda? Memotongnya menjadi tiga balok volume yang sama rata pasti akan memicu kemarahan orang yang tidak menyukai stroberi.

Apakah ada prosedur matematika yang memastikan setiap orang merasa mendapat bagian yang adil dan <strong>tidak ada satu pun yang iri pada bagian orang lain</strong>?

Inilah fokus dari <strong>Teori Pembagian Adil (Fair Division Theory)</strong> atau <strong>Masalah Pemotongan Kue (Cake-Cutting Problem)</strong>. Diformulasikan pada tahun 1940-an oleh Hugo Steinhaus, bidang ini memadukan teori ukuran (measure theory), topologi (lema Sperner), teori permainan, dan ilmu komputer. Pada tahun 2016, Haris Aziz dan Simon Mackenzie mencatat sejarah dengan menemukan algoritma berhingga dan berbatas pertama yang bebas iri hati untuk $n$ orang.

---

## 1. Dasar matematis kue: teori ukuran untuk nilai subjektif

Kue dimodelkan sebagai himpunan terukur kompak $X$, seperti interval $[0,1]$ atau himpunan bagian kompak $X\subset\mathbb{R}^d$. Potongan kue adalah anggota aljabar-$\sigma$ Borel $\mathcal{B}(X)$. Setiap peserta $i$ menilai potongan $A$ dengan ukuran subjektif $V_i:\mathcal{B}(X)\to[0,1]$ yang memenuhi:

1. <strong>Normalisasi:</strong> $V_i(X)=1$ dan $V_i(\emptyset)=0$.
2. <strong>Nonnegativitas:</strong> $V_i(A)\ge0$.
3. <strong>Aditivitas terhitung:</strong> untuk potongan terukur saling lepas $A_k$, berlaku $V_i(\bigcup_k A_k)=\sum_kV_i(A_k)$.
4. <strong>Tanpa atom:</strong> bila $V_i(A)>0$, untuk setiap $\alpha\in[0,1]$ ada $B\subseteq A$ dengan $V_i(B)=\alpha V_i(A)$.

Jika $V_i$ absolut kontinu terhadap ukuran Lebesgue, terdapat fungsi kepadatan nilai terintegralkan $v_i:X\to\mathbb{R}_{\ge0}$ dengan
$$
V_i(A)=\int_Av_i(x)\,dx,\qquad \int_Xv_i(x)\,dx=1.
$$
Kepadatan nilai tiap peserta dapat berbeda. Seseorang mungkin lebih menghargai stroberi, sedangkan orang lain lebih menyukai cokelat; ukuran atau berat fisik saja tidak menentukan keadilan.

## 2. Empat Kriteria Keadilan

| Kriteria | Definisi Matematis | Makna | Catatan |
| :---: | :---: | :---: | :---: |
| <strong>Proporsionalitas (PROP)</strong> | $\forall i, \quad V_i(X_i) \ge \frac{1}{n}$ | Setiap orang mendapat minimal $1/n$ nilai total menurut dirinya | Prosedur klasik telah dikaji sejak 1940-an ([Steinhaus, 1948](https://www.jstor.org/stable/1914289)). |
| <strong>Bebas Iri Hati (EF)</strong> | $\forall i, j, \quad V_i(X_i) \ge V_i(X_j)$ | Tidak ada yang menginginkan bagian orang lain | Menyusun alokasi lengkap yang bebas iri adalah tantangan utama dan teknis dalam teori modern. |
| <strong>Ekuitabilitas (EQ)</strong> | $\forall i, j, \quad V_i(X_i) = V_j(X_j)$ | Kepuasan subjektif secara numerik bernilai identik | Memerlukan skala utilitas yang dapat dibandingkan antarorang. |
| <strong>Efisiensi Pareto (PE)</strong> | Tidak ada realokasi yang menguntungkan satu pihak tanpa merugikan pihak lain | Tidak ada realokasi layak yang memperbaiki keadaan seseorang tanpa memperburuk keadaan orang lain | Kriteria baku dalam ekonomi dan optimisasi. |

Untuk $n \ge 3$, proporsionalitas saja tidak cukup mencegah iri: seseorang bisa menerima $35\%$ ($> 33.3\%$), tetapi menilai bagian orang lain sebesar $50\%$. Karena itu, <strong>Bebas Iri Hati (Envy-Freeness)</strong> adalah kriteria perbandingan berpasangan yang lebih ketat daripada proporsionalitas, bukan jaminan atas seluruh aspek keadilan atau kedamaian sosial.

### Asumsi dan hubungan antarkriteria

Diasumsikan potongan terukur membagi seluruh kue dan penilaian dinormalisasi dengan $V_i(X)=1$. Untuk dua orang ($n=2$), proporsionalitas mencegah iri: nilai bagian orang lain paling tinggi $1/2$. Sebaliknya, bebas iri mengakibatkan proporsionalitas untuk setiap $n$: jika $V_i(X_i)\ge V_i(X_j)$ untuk semua $j$, maka
$$
nV_i(X_i)\ge\sum_{j=1}^n V_i(X_j)=V_i(X)=1,
$$
sehingga $V_i(X_i)\ge1/n$. Implikasi sebaliknya umumnya tidak berlaku untuk tiga orang atau lebih.

Ekuitabilitas membandingkan utilitas numerik antarorang sehingga mengandaikan skala penilaian mereka dapat dibandingkan. Efisiensi Pareto berarti tidak ada realokasi layak yang membuat seseorang lebih baik tanpa membuat orang lain lebih buruk; ini bukan sekadar tidak adanya sumber daya tersisa.


---
## 3. Pembagian dua orang: “potong lalu pilih” (Cut and Choose)

Di sini kita memakai interval kue klasik satu dimensi $[0,1]$, kasus khusus dari model ukuran yang lebih umum pada Bagian 1.

Satu orang memotong kue menjadi dua bagian yang sama nilainya menurut penilaiannya sendiri. Orang kedua memilih bagian yang lebih disukai menurut penilaiannya; pemotong menerima sisanya.

~~~mermaid
sequenceDiagram
    actor A as Pemain 1: pemotong
    actor B as Pemain 2: pemilih
    A->>B: Menyajikan X1 dan X2 yang sama nilainya bagi A
    B->>B: Memilih bagian yang lebih bernilai baginya
    B->>A: Pemotong menerima bagian yang tersisa
    Note over A,B: Keduanya mendapat sedikitnya setengah menurut nilainya
~~~

Pemotong menilai kedua bagian sama, sehingga tidak iri. Pemilih mengambil bagian yang lebih bernilai baginya, sehingga tidak iri pada sisa bagian. Keduanya memperoleh sedikitnya setengah menurut penilaian masing-masing. Perbedaan selera dapat membuat pemilih memperoleh nilai lebih dari setengah menurut penilaiannya sendiri. Persentase ini memakai ukuran subjektif yang berbeda, sehingga tidak dapat dijumlahkan sebagai surplus sosial bersama. Prosedur ini juga tidak menjamin surplus dibagi rata.

## 4. Protokol Selfridge–Conway untuk Tiga Orang (1960)

Prosedur ini memberi tiga peserta alokasi bebas iri dengan paling banyak lima pemotongan.

~~~mermaid
flowchart TD
    Start([Pembagian untuk tiga orang]) --> Cut[P1 membagi A, B, C sama menurut nilainya]
    Cut --> Rank[P2 menilai 3 bagian]
    Rank --> Unique{P2 melihat satu bagian<br/>terbesar yang unik?}
    Unique -- Tidak: seri --> NoTrim[Tanpa pangkas:<br/>P3, P2, lalu P1 memilih]
    Unique -- Ya --> Trim[P2 pangkas yang terbesar<br/>agar seri dengan kedua;<br/>sisihkan T]
    Trim --> Main[P3 memilih dulu;<br/>jika ia melewatkan A',<br/>P2 harus mengambil A']
    Main --> Residual[Tout membagi T<br/>menurut nilainya menjadi<br/>3 bagian sama]
    Residual --> Pick[Tin, P1, lalu Tout memilih]
    NoTrim --> End([Alokasi bebas iri])
    Pick --> End
~~~

1. $P_1$ memotong kue menjadi tiga bagian $A,B,C$ yang sama menurut nilainya.
2. $P_2$ menilai ketiganya. Jika nilai terbesar seri pada dua atau tiga bagian, tidak ada pemangkasan. Jika satu bagian unik paling besar, $P_2$ memangkasnya hingga bagian tersisa $A'$ sama nilainya dengan bagian terbesar kedua; sisa pangkasan disebut $T$.
3. Untuk bagian utama, urutan memilih adalah $P_3$, $P_2$, lalu $P_1$. Jika $P_3$ tidak mengambil $A'$, $P_2$ wajib mengambilnya.
4. Jika ada pangkasan $T$, penerima $A'$ disebut $T_{\rm in}$ dan pemain lain di antara $P_2,P_3$ disebut $T_{\rm out}$. $T_{\rm out}$ membagi $T$ menjadi tiga bagian sama menurut nilainya sendiri; urutan memilih adalah $T_{\rm in}$, $P_1$, lalu $T_{\rm out}$.

$P_3$ memilih lebih dahulu, $P_2$ mendapat salah satu bagian yang bernilai tertinggi baginya, dan $P_1$ mendapat bagian utuh bernilai $1/3$ menurut ukurannya. Pada tahap pangkasan, $P_1$ memilih sebelum $T_{\rm out}$; seluruh $T$ sekalipun tidak dapat menaikkan nilai gabungan $A'\cup T$ di mata $P_1$ melebihi $1/3$. Jadi, kedua tahap bebas iri. Jumlah potongan paling banyak lima: dua untuk tiga bagian awal, satu pemangkasan, dan dua untuk membagi $T$.



$$
V_1(A' \cup T) = V_1(A) = \frac{1}{3}
$$

### Pemeriksaan akhir: dari jaminan tiap tahap ke alokasi keseluruhan
Pada tahap pertama, baik $T_{\text{in}}$ maupun $T_{\text{out}}$ tidak iri terhadap bagian utama milik pemain lain. Pada tahap kedua, $T_{\text{in}}$ memilih potongan sisa yang paling disukainya, sedangkan $T_{\text{out}}$ menerima satu dari tiga bagian yang sama menurut penilaiannya sendiri; jadi keduanya tidak iri terhadap potongan sisa pemain lain. Karena itu, keduanya tidak iri terhadap bundel gabungan siapa pun. $P_1$ juga tidak iri kepada $T_{\text{out}}$: menurut penilaian $P_1$, bagian utama miliknya setidaknya sama bernilainya dengan bagian utama $T_{\text{out}}$, dan ia memilih potongan sisa lebih dahulu. Untuk $T_{\text{in}}$, persamaan di atas membatasi nilai $A'$ ditambah potongan sisa yang diterimanya hingga paling banyak $1/3$ menurut penilaian $P_1$, sedangkan $P_1$ sudah memiliki bagian utama utuh bernilai $1/3$. Jadi $P_1$ juga tidak iri kepada $T_{\text{in}}$; alokasi akhir terbukti bebas iri.

Untuk uraian langkah demi langkah, lihat [panduan prosedur dari Florida International University](https://faculty.fiu.edu/~rosentha/MGF1107/SelfCon.htm).

## 5. Generalisasi untuk $n$ orang: dari terobosan 2016 ke batas kueri 2026

Untuk lebih dari tiga peserta, kompleksitas kueri menjadi pertanyaan utama: dapatkah jumlah kueri Robertson–Webb yang diperlukan untuk alokasi bebas iri dibatasi sebelumnya hanya sebagai fungsi dari $n$?

### 5.1 Model kueri Robertson–Webb

Dalam model kueri Robertson–Webb berikut, kue klasik satu dimensi dimodelkan sebagai interval $[0,1]$, kasus khusus dari model ukuran pada Bagian 1.

Dalam model kueri Robertson–Webb, kompleksitas protokol dihitung dari dua kueri: $\text{Eval}_i(x,y)$ menanyakan nilai interval $[x,y]$ kepada peserta $i$; $\text{Cut}_i(x,\alpha)$ meminta titik $y$ sehingga nilai dari $x$ hingga $y$ sama dengan $\alpha$.

### 5.2 Protokol Brams–Taylor (1995)

Prosedur Brams–Taylor (1995) menghasilkan pembagian bebas iri dan berhenti dalam jumlah langkah terbatas untuk setiap profil nilai. Namun jumlah langkahnya tidak memiliki batas atas seragam yang ditentukan sebelumnya hanya oleh jumlah peserta $n$; pemangkasan berulang dapat bergantung pada rasio nilai yang tepat. “Terbatas untuk setiap contoh” berbeda dari “dibatasi sebelumnya sebagai fungsi $n$”.

Pada 2016, Haris Aziz dan Simon Mackenzie membuktikan protokol bebas iri yang diskret dan terbatas untuk setiap $n$. Batas atas jumlah kueri potongnya adalah
$$
### 5.3 Hasil Aziz–Mackenzie (2016)

O\left(n^{n^{n^{n^{n^{n}}}}}\right).
$$
Batasnya sangat besar, tetapi hanya bergantung pada $n$, bukan nilai preferensi yang tepat. Ini hasil teoretis, bukan klaim bahwa algoritmenya praktis cepat.

Makalah asli Aziz dan Mackenzie (2016): [makalah](https://arxiv.org/abs/1604.03655).


Versi v13 yang terbit pada 1 Desember 2026 juga memberi jaminan parsial tanpa menjalankan seluruh protokol: dalam paling banyak $n^3(n^2)^n$ kueri, algoritme menemukan alokasi parsial yang proporsional dan bebas iri, dengan setiap peserta menerima setidaknya $1/n$ dari nilai total kue. Dengan batas kueri yang sama, algoritme dapat menemukan alokasi parsial bebas iri yang terdiri dari potongan terhubung dan memberi setiap peserta setidaknya $1/(3n)$ dari nilai total.



### 5.4 Perkembangan 2026: prapublikasi melaporkan $\Theta(n^3)$ kueri deterministik

Batas menara 2016 kemudian diperbaiki menjadi $n^{8n^2(1+o(1))}$ oleh Sokolov (2023), $n^{O(1)}2^n$ oleh Ye dan Bai (2026), lalu $O(n^6\log n)$ oleh Aziz (November 2026) ([Sokolov](https://arxiv.org/abs/2306.03854), [Ye–Bai](https://arxiv.org/abs/2609.05191v2), [Aziz](https://arxiv.org/abs/2611.30002v1)). Prapublikasi kolaboratif pada Desember 2026 melaporkan batas atas $O(n^3)$ dan batas bawah yang cocok $\Omega(n^3)$ untuk kueri Robertson–Webb deterministik pada pembagian lengkap yang tepat bebas iri, sehingga menyatakan kompleksitas kueri deterministik $\Theta(n^3)$ ([prapublikasi](https://hexagonmath.org/pdf/2612.00180v2)).

Karya sangat baru ini masih berupa prapublikasi, bukan publikasi yang ditelaah sejawat. Para kontributor menyatakan GPT-6.2 Astra mengembangkan sebagian besar buktinya; verifikasi formal menyeluruh untuk batas atas masih berjalan. Batas tersebut mengukur jumlah kueri, bukan waktu eksekusi aktual.

## 6. Topologi dan Sewa Harmonis: Lema Sperner

Teorema Rental Harmony dari Francis Su menjamin alokasi kamar dan sewa bebas iri dengan syarat tertentu: pada setiap pembagian sewa, setiap penyewa memiliki setidaknya satu kamar yang dapat diterima; setiap penyewa lebih menyukai kamar gratis (dengan sewa nol) daripada setiap kamar berbayar; dan himpunan preferensinya tertutup terhadap limit. Jadi, hasil ini bukan jaminan tanpa syarat untuk preferensi yang sewenang-wenang ([makalah Su](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf)).

~~~mermaid
flowchart TD
    Simplex["Simpleks sewa Δ<br/>jumlah p = R"] --> Mesh["Bagi menjadi segitiga kecil"]
    Mesh --> Owners["Tetapkan penyewa sebagai pemilik<br/>pada setiap simpul triangulasi"]
    Owners --> Labels["Tanya pemilik tiap simpul;<br/>labeli dengan kamar pilihannya"]
    Labels --> Boundary["Syarat kamar gratis<br/>membatasi label di batas"]
    Boundary --> Scarf["Lema Sperner dual (Scarf):<br/>simpleks kecil dengan semua label"]
    Scarf --> Limit["Perhalus jala; ambil limit"]
    Limit --> Result["Dengan preferensi tertutup,<br/>penyewa memilih kamar berbeda"]
~~~

Dalam subdivisi barycentrik yang cukup halus, tiap simpul diberi seorang penyewa sebagai pemilik, sehingga setiap simpleks kecil memuat label semua penyewa. Pada tiap simpul, pemiliknya ditanya kamar mana yang dipilih pada harga tersebut; kamar itu menjadi label simpul. Syarat kamar gratis membatasi label pada batas.

Ini bukan pelabelan Sperner biasa seperti pada contoh pembagian kue. Argumen Sperner dual (lema Scarf) menghasilkan simpleks kecil yang memuat semua label kamar. Saat jala diperhalus, kekompakan memberi subsekuens konvergen; preferensi yang tertutup memastikan bahwa pada vektor sewa limit, para penyewa dapat memilih kamar yang berbeda.

Francis Su dan Elisha Peterson mengembangkan Fair Division Calculator, applet Java untuk membagi barang, beban, atau sewa tanpa iri. Halaman proyek Su menjelaskan bahwa Applet aslinya tidak lagi berfungsi di peramban modern; halaman tersebut menautkan versi interaktif New York Times yang lebih baru beserta artikel terkait ([halaman proyek Su](https://math.hmc.edu/su/projects/)).

---

## 7. Pembagian tugas yang tidak diinginkan (Chore Division)

Beban seperti pekerjaan rumah, penanganan limbah atau utang bersama dapat dimodelkan dengan nilai nonpositif $V_i(A)\le0$ atau biaya nonnegatif $C_i(A)\ge0$. Jaminan berikut mengasumsikan biaya setiap orang bersifat aditif untuk kelompok tugas yang saling lepas dan pemotong dapat membagi tugas menjadi dua kelompok yang masing-masing bernilai tepat setengah dari total biayanya menurut penilaiannya. Untuk dua orang, pemotong membagi tugas menjadi dua kelompok yang sama berat menurut penilaiannya; pemilih mengambil kelompok yang dianggapnya lebih ringan dan pemotong menerima sisanya. Pemotong menanggung tepat setengah biaya menurut penilaiannya, sedangkan pemilih memilih beban yang tidak lebih dari setengah menurut penilaiannya sendiri. Karena itu, pembagian ini proporsional dan bebas iri bagi keduanya. Perbedaan selera dapat membuat pemilih menilai bebannya hanya 10–20% dari total biaya menurut ukurannya sendiri, tetapi persentase tersebut berasal dari skala biaya yang berbeda dan tidak dapat dibandingkan langsung. Jaminan keadilan ini tidak dengan sendirinya berarti bahwa prosedurnya tahan terhadap manipulasi laporan.

Jika seluruh tugas dibagi sebagai $X=\bigsqcup_{i=1}^n X_i$, proporsionalitas berarti $C_i(X_i)\le C_i(X)/n$, sedangkan bebas iri berarti $C_i(X_i)\le C_i(X_j)$ untuk setiap $i,j$.


[makalah IJCAI tentang pembagian tugas yang adil](https://ijcai.org/proceedings/2018/9)

## 8. Barang tak terbagi dan algoritme modern

Barang seperti mobil, rumah, karya seni atau perhiasan dapat kehilangan nilai jika dipotong. Jika hanya ada satu berlian untuk dua ahli waris, orang yang tidak mendapatkannya mungkin iri; pembagian bebas iri yang ketat tidak selalu mungkin.

### EF1 dan EFX

<strong>EF1</strong> mengharuskan bahwa untuk setiap pasangan $i,j$, iri hati hilang setelah menghapus paling banyak satu barang dari bundel $j$; barang itu tidak harus yang paling berharga bagi $i$. EF1 selalu ada untuk penilaian barang monoton dan dapat ditemukan dengan envy graph. Jaminan EF1 bersama efisiensi Pareto bergantung pada model dan waktu komputasi: hasil Lipton dkk. (2004) tidak membuktikan bahwa setiap alokasi umum EF1 sekaligus Pareto-optimal dapat dihitung dalam waktu polinomial. Untuk penilaian aditif, ada algoritme semipolinomial dan algoritme polinomial bila nilai dibatasi ([Barman dkk.](https://arxiv.org/abs/1707.04731)).

<strong>EFX</strong> mengharuskan iri hilang setelah setiap barang yang bernilai positif bagi orang yang menilai dihapus satu per satu. Dalam definisi EFX standar, barang yang bernilai nol bagi orang tersebut tidak diuji; jika barang itu juga diuji, variannya disebut EFX₀ dan lebih kuat. Untuk penilaian aditif nonnegatif, keberadaan alokasi EFX lengkap dalam kasus umum empat peserta atau lebih masih terbuka. Keberadaan alokasi EFX lengkap telah dibuktikan untuk tiga peserta dengan penilaian aditif ([Chaudhury dkk.](https://arxiv.org/abs/2002.05119)).

Sebuah preprint tahun 2026 membuktikan adanya alokasi EFX₀ (varian kuat yang juga menguji penghapusan barang bernilai nol) lengkap untuk empat peserta dengan penilaian aditif nonnegatif dan paling banyak sembilan barang. Ini kasus khusus dengan jumlah barang terbatas; hasil tersebut tidak menyelesaikan masalah umum untuk jumlah barang berapa pun ([makalah](https://arxiv.org/abs/2608.08590)).

Sebuah preprint November 2026 membuktikan bahwa, untuk penilaian aditif nonnegatif, alokasi lengkap α-EFX ada untuk sembarang jumlah agen dan barang yang berhingga, dengan α≈0,647799, serta memberikan algoritme waktu polinomial kuat. Definisi α-EFX dalam makalah itu juga menguji penghapusan barang yang dinilai nol oleh agen yang membandingkan. Ini adalah jaminan aproksimasi, bukan bukti adanya alokasi EFX eksak. Makalah tersebut menyatakan bahwa teorema keberadaannya diverifikasi secara formal dengan Lean 4.24 dan pembuktian dikembangkan dengan bantuan GPT-6.2 Astra ([preprint](https://arxiv.org/abs/2611.41829)).

### Maximum Nash Welfare (MNW)

MNW memaksimalkan produk utilitas aditif nonnegatif:
$$
\arg\max_{(X_1,\ldots,X_n)}\prod_{i=1}^n V_i(X_i).
$$
Jika tidak ada alokasi yang dapat memberi utilitas positif kepada semua peserta, definisi MNW standar terlebih dahulu memaksimalkan jumlah peserta yang menerima utilitas positif, lalu memaksimalkan hasil kali utilitas kelompok tersebut. Rumus argmax produk saja tidak menyatakan aturan untuk kasus khusus ini.

Kriteria ini berbeda dari maksimisasi jumlah utilitas dan tidak menjamin utilitas semua orang sama. Menghitung maksimum secara tepat umumnya NP-hard, sehingga algoritme aproksimasi juga dikaji ([penelitian Cole dan Gkatzelis](https://epubs.siam.org/doi/10.1137/15M1053682)). Caragiannis dkk. (2016) membuktikan bahwa alokasi MNW dengan penilaian aditif nonnegatif memenuhi EF1 dan efisiensi Pareto sekaligus ([makalah asli](https://eprints.gla.ac.uk/123283/)).


## 9. Kesimpulan: Jaminan Teorema Pembagian Adil

Teorema pembagian adil menjamin alokasi yang memenuhi kriteria terdefinisi, seperti proporsionalitas atau bebas iri, dengan model penilaian dan asumsi yang dinyatakan secara eksplisit. Teorema ini bukan “algoritme perdamaian” universal yang menghapus semua perselisihan.

Saat preferensi berbeda, protokol menjelaskan model penilaian dan sasaran keadilannya. Metode yang tersedia beserta jaminannya bergantung pada hal-hal seperti apakah barang dapat dibagi, apakah penilaiannya aditif, dan berapa banyak peserta.

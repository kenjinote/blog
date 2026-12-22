---
title: "Mengapa Mencampur Sampel Dapat Menemukan Kasus Positif dengan Lebih Sedikit Tes: Matematika Group Testing dan Pencarian Kombinatorial"
description: "Eksplorasi matematika mendalam tentang Group Testing dan pencarian kombinatorial: dari terobosan pooling dua tahap Robert Dorfman (1943) dan batas bawah teori informasi Shannon, hingga teka-teki 12 koin palsu, matriks disjunct Kautz-Singleton, desain polinomial Reed-Solomon, serta Compressed Sensing."
slug: "group-testing-combinatorial-search-dorfman-pooling-disjunct-matrices-information-theory"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matematika & Ilmu Komputer"
tags:
  - "Combinatorics"
  - "Information Theory"
  - "Group Testing"
  - "Algorithms"
  - "Mathematics"
math: true
draft: false
---

Bayangkan tepat satu orang yang terinfeksi berada di antara $1.000$ orang. Berapa banyak tes yang diperlukan untuk mengidentifikasi orang positif itu dengan kepastian $100\%$?

Jawaban intuitifnya adalah menguji semua orang satu per satu, sehingga diperlukan $1.000$ tes. Namun, matematika dan teori informasi memberikan jawaban yang sangat berbeda. Jika sampel dapat dicampur sehingga satu tes menjawab pertanyaan biner *“Apakah campuran ini mengandung setidaknya satu sampel positif?”*, pencarian adaptif dengan pembelahan dua hanya memerlukan $10$ tes. Bahkan bila pola pencampuran ditetapkan sejak awal dan semua tes dijalankan serentak secara non-adaptif, beberapa puluh tes dapat cukup untuk menemukan individu positif.

Metode ini berada di persimpangan probabilitas, matematika diskret, teori pengodean, dan teori informasi. Bidang ini dikenal sebagai <strong>Group Testing (pengujian kelompok)</strong> dan <strong>pencarian kombinatorial (Combinatorial Search)</strong>. Artikel ini membahas strukturnya dari metode Robert Dorfman tahun 1943 dan batas Shannon hingga teka-teki 12 koin, matriks $d$-disjunct Kautz-Singleton, konstruksi Reed-Solomon, Compressed Sensing, dan P-BEST.

---

## 1. Terobosan 1943: pooling dua tahap Robert Dorfman

### 1.1 Perang Dunia II dan kendala tes Wassermann

Sejarah matematika Group Testing dimulai pada Desember 1943, ketika ahli statistik Amerika <strong>Robert Dorfman</strong> menerbitkan artikel enam halaman *“The Detection of Defective Members of Large Populations”* di *The Annals of Mathematical Statistics*.

Selama Perang Dunia II, Angkatan Darat AS perlu menyaring sifilis pada jutaan anggota baru menggunakan tes darah Wassermann. Karena prevalensi $p$ rendah (sekitar $0{,}01$ hingga $0{,}001$), lebih dari $99\%$ tes individual hanya digunakan untuk memastikan bahwa prajurit sehat berstatus negatif.

Dorfman mengusulkan pembagian $N$ orang menjadi pool yang saling lepas, masing-masing berukuran $k$.

### 1.2 Algoritma dua tahap Dorfman

Anggap setiap orang secara independen positif dengan probabilitas $p$ dan negatif dengan $q=1-p$.

1. <strong>Tahap 1 (tes pool)</strong>: Campurkan $k$ sampel dan uji campuran itu satu kali.
   - Jika pool negatif, satu tes memastikan bahwa semua $k$ orang negatif.
   - Jika pool positif, setidaknya satu orang positif dan tahap kedua diperlukan.
2. <strong>Tahap 2 (tes individual)</strong>: Uji terpisah semua $k$ sampel asli dari pool positif. Total biaya pool tersebut adalah $1+k$ tes.

```mermaid
flowchart TD
    A["Bagi N sampel menjadi pool terpisah berukuran k"] --> B["Tahap 1: uji campuran k sampel"]
    B --> C{"Hasil tes pool?"}
    C -- "Negatif: probabilitas (1 - p)^k" --> D["Semua k orang dipastikan negatif<br/>(total 1 tes)"]
    C -- "Positif: probabilitas 1 - (1 - p)^k" --> E["Tahap 2: uji masing-masing dari k sampel<br/>(total 1 + k tes)"]
```

### 1.3 Ekspektasi jumlah tes dan ukuran pool optimal $k^*$

Probabilitas semua $k$ orang dalam pool negatif adalah $(1-p)^k$. Maka ekspektasi jumlah tes untuk satu pool ialah:

$$\mathbb{E}[T_{\text{pool}}]=1\cdot(1-p)^k+(1+k)\left[1-(1-p)^k\right]=1+k\left[1-(1-p)^k\right]$$

Dengan membaginya dengan $k$, diperoleh ekspektasi tes per orang:

$$f(k)=\frac{\mathbb{E}[T]}{N}=\frac{1}{k}+1-(1-p)^k$$

Untuk $p\ll1$ dan $kp\ll1$, pendekatan Taylor $(1-p)^k\approx1-kp$ menghasilkan:

$$f(k)\approx\frac{1}{k}+kp$$

Suku pertama adalah biaya tes pool awal per orang, sedangkan suku kedua memperkirakan biaya tes individual tambahan saat pool positif. Dengan memperlakukan $k$ sebagai variabel kontinu dan menyamakan turunannya dengan nol:

$$\frac{d}{dk}\left(\frac{1}{k}+kp\right)=-\frac{1}{k^2}+p=0\implies k^*\approx\frac{1}{\sqrt{p}}$$

Pada ukuran pool optimal ini, biaya minimum per orang mendekati:

$$\frac{\mathbb{E}[T]_{\min}}{N}\approx2\sqrt{p}$$

> [!TIP]
> <strong>Hukum akar kuadrat Dorfman dan penyempurnaan Finucan</strong>: Dengan menyertakan suku orde kedua $(1-p)^k\approx1-kp+\frac{k(k-1)}{2}p^2$, pendekatan Finucan (1964) untuk optimum bilangan bulat adalah $k^*\approx1/\sqrt{p}+1/2$.

### 1.4 Contoh numerik pengurangan tes

- Untuk $p=0{,}01$ ($1\%$), ukuran optimal pendekatan adalah $10$ dan optimum bilangan bulat tepat adalah $11$. Ekspektasinya $0{,}1956$ tes per orang, atau sekitar $196$ tes untuk $1.000$ orang: pengurangan $80{,}4\%$.
- Untuk $p=0{,}0001$ ($0{,}01\%$), ukuran pendekatan adalah $100$ (optimum bilangan bulat tepat $101$); biayanya sekitar $0{,}02$ tes per orang, turun $98\%$.

| Prevalensi $p$ | Rasio positif | Ukuran asimtotik $1/\sqrt{p}$ | Optimum tepat $k^*$ | Ekspektasi tes/orang | Tes per $1.000$ orang | Pengurangan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $0{,}10$ | $1$ dari $10$ | $3{,}16$ | $4$ | $0{,}5939$ | $594$ | $40{,}6\%$ |
| $0{,}05$ | $1$ dari $20$ | $4{,}47$ | $5$ | $0{,}4262$ | $426$ | $57{,}4\%$ |
| $0{,}01$ | $1$ dari $100$ | $10{,}0$ | $11$ | $0{,}1956$ | $196$ | <strong>$80{,}4\%$</strong> |
| $0{,}001$ | $1$ dari $1.000$ | $31{,}6$ | $32$ | $0{,}0628$ | $63$ | <strong>$93{,}7\%$</strong> |
| $0{,}0001$ | $1$ dari $10.000$ | $100{,}0$ | $101$ | $0{,}01995$ | $20$ | <strong>$98{,}0\%$</strong> |

Pada 1957, Andrew Sterrett memperbaiki tahap kedua: uji sampel satu per satu sampai positif pertama ditemukan, lalu campurkan sampel yang belum diuji dan tes sebagai pool kecil. Jika pool kecil itu negatif, cukup satu tes tambahan. Untuk prevalensi rendah, biaya asimtotik turun dari $2\sqrt p$ menjadi sekitar $\sqrt{2p}\approx1{,}414\sqrt p$ tes per orang.

---

## 2. Batas bawah teori informasi

Seberapa kecil jumlah tes dapat dibuat dengan algoritma bertahap atau pola campuran yang lebih rumit? Kombinatorika dan teori informasi menetapkan batas dasar yang tidak dapat dilampaui.

### 2.1 Batas pencacahan kombinatorial

Anggap tepat $d$ dari $N$ sampel positif, sehingga himpunan positif tak diketahui $S\subset[N]$ memiliki ukuran $d$. Ada $\binom{N}{d}$ kemungkinan. Setiap tes menanyakan apakah subset $Q$ mengandung unsur positif dan hanya menghasilkan satu bit. Jadi $T$ tes menghasilkan paling banyak $2^T$ urutan hasil. Identifikasi tanpa kesalahan mensyaratkan:

$$2^T\ge\binom{N}{d}\implies T\ge\log_2\binom{N}{d}$$

Jika ada paling banyak $d$ sampel positif, jumlah keadaan yang mungkin adalah $\sum_{i=0}^{d}\binom{N}{i}$. Untuk $d\ll N$, skala batasnya:

$$T\ge\log_2\binom{N}{d}=d\log_2\frac{N}{d}+O(d)$$

### 2.2 Batas entropi Shannon dalam model probabilistik

Jika setiap orang secara independen positif dengan probabilitas $p$, vektor keadaan $\mathbf{X}=(X_1,\ldots,X_N)$ berisi variabel Bernoulli independen. Entropi totalnya adalah:

$$H(\mathbf{X})=\sum_{i=1}^{N}H(X_i)=N H_2(p),\qquad H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$$

Satu tes biner memberi paling banyak satu bit informasi. Rekonstruksi tanpa kesalahan harus memenuhi:

$$\mathbb{E}[T]\ge N H_2(p)\implies\frac{\mathbb{E}[T]}{N}\ge H_2(p)$$

Untuk $p\ll1$, ekspansi entropinya:

$$H_2(p)\approx p\log_2\frac{1}{p}+\frac{p}{\ln2}$$

Dengan $d=Np$, suku utamanya kembali menjadi $d\log_2(N/d)$. Jika probabilitas kesalahan kecil diperbolehkan, ketaksamaan Fano memberi batas yang mendekati nilai ini.

> [!IMPORTANT]
> <strong>Selisih antara Dorfman dan batas informasi</strong>: Untuk $N=1.000$ dan satu positif ($d=1$, $p=0{,}001$), tes individual memerlukan $1.000$ tes. Metode Dorfman memerlukan sekitar $2\sqrt{Nd}\approx63$, sedangkan batas pencacahan hanya $\lceil\log_2\binom{1000}{1}\rceil=10$. Tahap adaptif tambahan atau desain non-adaptif yang lebih baik dapat memperkecil selisih ini.

---

## 3. Group Testing adaptif dan desain non-adaptif

### 3.1 Pencarian biner dan pembelahan umum Hwang

Dalam <strong>Group Testing adaptif</strong>, setiap pool berikutnya dipilih berdasarkan hasil sebelumnya. Jika tepat satu dari $N$ orang positif, pembelahan biner mengurangi separuh kandidat setiap tes dan memerlukan $\lceil\log_2N\rceil$ tes; untuk $N=1.000$, jumlahnya $10$.

Untuk $d>1$, mengulang pencarian terpisah memerlukan sekitar $d\log_2N$ tes. Algoritma pembelahan umum Frank K. Hwang (1972) memilih pool berukuran $2^\alpha$ di antara $n$ kandidat yang belum diklasifikasi, dengan $\alpha=\left\lfloor\log_2\frac{n-d+1}{d}\right\rfloor$. Ukuran tersebut berorde $n/d$. Pool negatif disingkirkan dengan satu tes; pool positif dicari lagi dengan pembelahan biner. Jumlah tes memenuhi:

$$T\le d\log_2\frac{N}{d}+O(d)$$

Ini mencapai orde batas kombinatorial. Dalam model probabilistik, algoritma rekursif Sobel dan Groll (1959) yang berbasis pemrograman dinamis juga mendekati batas entropi $NH_2(p)$.

### 3.2 Teka-teki 12 koin palsu: informasi ternary

Dari $12$ koin yang tampak sama, satu koin palsu dan dapat lebih berat atau lebih ringan. Ada $24$ hipotesis. Neraca dua lengan memiliki tiga hasil: kiri lebih berat $(-1)$, seimbang $(0)$, atau kanan lebih berat $(+1)$. Tiga penimbangan dapat membedakan paling banyak:

$$3^T=3^3=27\ge24$$

Menimbang $6$ lawan $6$ pada awal tidak berhasil: keseimbangan mustahil, sehingga masing-masing hasil yang tersisa menyisakan $12$ hipotesis; dua penimbangan hanya membedakan $3^2=9$ kasus. Sebaliknya, timbang $\{1,2,3,4\}$ melawan $\{5,6,7,8\}$ dan sisakan $\{9,10,11,12\}$ di luar. Masing-masing dari tiga hasil menyisakan delapan hipotesis.

1. **Penimbangan pertama: $\{1,2,3,4\}$ melawan $\{5,6,7,8\}$.**
   - **Seimbang:** Koin $1$ sampai $8$ asli; koin palsu ada di antara $9$ sampai $12$. Pada penimbangan kedua, timbang koin asli $1,2,3$ melawan $9,10,11$. Jika seimbang, koin $12$ palsu; timbang dengan koin asli pada langkah ketiga untuk menentukan berat/ringannya. Jika miring, arahnya memberi tahu apakah salah satu dari $9,10,11$ lebih berat atau ringan; pada langkah ketiga bandingkan $9$ dengan $10$. Jika seimbang, koin $11$ palsu.
   - **Sisi kiri turun:** Kemungkinannya $1H,2H,3H,4H,5L,6L,7L,8L$; $H$ berarti berat dan $L$ berarti ringan. Koin $9$ sampai $12$ telah dipastikan asli.
2. **Penimbangan kedua setelah sisi kiri turun: $\{1,2,5\}$ melawan $\{3,6,9\}$**, dengan koin $9$ asli dan koin $4,7,8$ di luar.
   - **Sisi kiri turun:** Tersisa $1H,2H,6L$. Timbang $1$ melawan $2$ pada langkah ketiga: yang lebih berat palsu; jika seimbang, koin $6$ palsu dan ringan.
   - **Sisi kanan turun:** Tersisa $3H,5L$. Timbang koin $3$ melawan koin asli $9$.
   - **Seimbang:** Tersisa $4H,7L,8L$. Timbang $7$ melawan $8$: yang lebih ringan palsu; jika seimbang, koin $4$ palsu dan berat.

Jika sisi kanan turun pada penimbangan pertama, gunakan prosedur yang simetris.

> [!NOTE]
> Batas pencacahan saja tidak membuktikan bahwa $13$ koin dapat dipecahkan dalam tiga penimbangan, walaupun $2\cdot13=26\le27$. Tanpa koin asli sebagai pembanding, penimbangan pertama harus menempatkan $k$ koin di tiap sisi. Agar hasil miring menyisakan paling banyak sembilan hipotesis, $2k\le9$, sehingga $k\le4$. Namun, sedikitnya $13-2k\ge5$ koin berada di luar; jika seimbang, tersisa sedikitnya $2(13-2k)\ge10$ hipotesis, terlalu banyak untuk dua penimbangan berikutnya.

### 3.3 Mengapa adaptasi sulit di laboratorium PCR

Satu proses RT-PCR berlangsung sekitar dua hingga tiga jam. Dalam sepuluh tahap adaptif, setiap pencampuran baru harus menunggu hasil sebelumnya sehingga diagnosis dapat memakan sekitar $30$ jam. Membuka dan memindahkan sampel berulang kali juga menambah pekerjaan dan risiko kontaminasi. Desain non-adaptif menetapkan pool sejak awal dan menjalankan semua tes secara paralel dalam satu putaran.

---

## 4. Group Testing non-adaptif dan matriks $d$-disjunct

### 4.1 Matriks pool $\mathbf{M}$ dan superposisi OR Boolean

William H. Kautz dan Richard C. Singleton (1964) merumuskan pengujian non-adaptif dengan matriks biner $T\times N$. $M_{i,j}=1$ berarti sampel $j$ masuk ke pool $i$, dan $x_j=1$ jika sampel tersebut positif. Hasil pool $i$ adalah:

$$y_i=\bigvee_{j=1}^{N}(M_{i,j}\land x_j)=\bigvee_{j\in S}M_{i,j}\qquad(i=1,2,\ldots,T)$$

Dalam bentuk vektor, hasilnya adalah superposisi OR kolom-kolom himpunan positif $S$, dengan $|S|\le d$:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

### 4.2 Matriks $d$-separable dan $d$-disjunct

Support sebuah kolom adalah himpunan baris tempat nilainya $1$. Matriks disebut <strong>$d$-separable</strong> jika setiap dua himpunan kolom berbeda yang masing-masing berukuran paling banyak $d$ menghasilkan OR yang berbeda:

$$\bigcup_{j\in S_1}\operatorname{supp}(\mathbf{M}_{*,j})\ne\bigcup_{j\in S_2}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(S_1\ne S_2,\ |S_1|,|S_2|\le d)$$

Ini menjamin himpunan positif dapat ditentukan secara unik, meskipun pencarian langsung dapat memerlukan hingga $O(N^d)$. Matriks disebut <strong>$d$-disjunct</strong> jika support setiap kolom negatif $j_0\notin S$ tidak termuat dalam gabungan support paling banyak $d$ kolom positif:

$$\operatorname{supp}(\mathbf{M}_{*,j_0})\not\subseteq\bigcup_{j\in S}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(|S|\le d,\ j_0\notin S)$$

Artinya, untuk setiap sampel negatif ada setidaknya satu <strong>tes saksi</strong> (baris $i^*$) yang memuatnya tetapi tidak memuat sampel positif mana pun: $M_{i^*,j_0}=1$ dan $y_{i^*}=0$.

```mermaid
flowchart TD
    subgraph DisjunctID["Struktur geometris matriks d-disjunct"]
        ColS["Superposisi OR dari d kolom positif<br/>y = ⋁_{j ∈ S} M_{*, j}"]
        ColJ["Kolom sampel negatif j0 ∉ S<br/>M_{*, j0}"]
        Witness["Baris saksi i* selalu tersedia:<br/>M_{i*, j0} = 1 DAN y_{i*} = 0 (tes negatif)"]
        ColS --> Witness
        ColJ --> Witness
        Witness --> Result["Sampel negatif tidak tertutup oleh S:<br/>dekode COMP O(TN), tanpa positif palsu"]
    end
```

### 4.3 Dekode COMP, DD, dan SCOMP

Dengan matriks $d$-disjunct, <strong>COMP (Combinatorial Orthogonal Matching Pursuit)</strong> memulihkan sampel positif dalam waktu $O(TN)$. Hapus semua sampel yang muncul pada setidaknya satu tes negatif; sampel yang tersisa tepat merupakan sampel positif karena setiap kolom negatif memiliki tes saksi.

Untuk desain probabilistik yang tidak menjamin sifat disjunct, tersedia variasi lain. <strong>DD (Definite Defectives)</strong> terlebih dahulu menghapus sampel negatif yang pasti, lalu menetapkan sebagai positif kandidat yang menjadi satu-satunya kandidat tersisa di suatu tes positif. <strong>SCOMP (Sequential COMP)</strong> menambahkan kandidat secara greedy untuk menjelaskan tes positif yang belum tercakup.

### 4.4 Contoh matriks 1-disjunct: 9 sampel dan 6 tes

Misalkan ada $N=9$ sampel dan paling banyak satu sampel positif ($d=1$). Matriks $6\times9$ berikut menempatkan setiap sampel dalam dua tes:

$$\mathbf{M}=\begin{pmatrix}
1&1&1&0&0&0&0&0&0\\
0&0&0&1&1&1&0&0&0\\
0&0&0&0&0&0&1&1&1\\
1&0&0&1&0&0&1&0&0\\
0&1&0&0&1&0&0&1&0\\
0&0&1&0&0&1&0&0&1
\end{pmatrix}$$

Jika hanya sampel $5$ positif, vektor hasilnya sama dengan kolom kelima:

$$\mathbf{y}=\mathbf{M}_{*,5}=(0,1,0,0,1,0)^\top$$

Pool $2$ dan $5$ positif. COMP menghapus semua sampel lain berdasarkan pool negatif $1,3,4,6$; hanya sampel $5$ yang tersisa.

---

## 5. Konstruksi pool: dari kisi 2D ke Reed-Solomon

### 5.1 Pooling kisi dan positif hantu

Susun $N=100$ sampel pada kisi $10\times10$, lalu uji sepuluh pool baris dan sepuluh pool kolom ($T=20$). Jika ada satu positif, perpotongan baris dan kolom positif menunjukkannya. Jika dua positif berada di $(2,4)$ dan $(6,9)$, baris $R_2,R_6$ serta kolom $C_4,C_9$ positif; titik $(2,9)$ dan $(6,4)$ yang sebenarnya negatif ikut tampak sebagai kandidat. Kisi tersebut 1-disjunct, tetapi bukan 2-disjunct.

### 5.2 Polinomial Kautz-Singleton di medan hingga

Kautz dan Singleton (1964) membangun pool dari evaluasi polinomial pada medan hingga $\mathbb{F}_q$, dengan $q$ berupa pangkat bilangan prima. Berikan setiap sampel $j$ polinomial berbeda berderajat paling tinggi $k-1$:

$$P_j(x)=a_{j,0}+a_{j,1}x+\cdots+a_{j,k-1}x^{k-1}\in\mathbb{F}_q[x]$$

Ada $q^k$ polinomial semacam ini, sehingga hingga $N=q^k$ sampel dapat direpresentasikan. Pilih $w$ titik evaluasi $x_m$ dan buat satu pool untuk setiap nilai $y\in\mathbb{F}_q$ pada tiap titik. Jumlah pool adalah $T=wq$; sampel $j$ masuk ke pool $(x_m,y)$ tepat ketika $y=P_j(x_m)$:

$$N=q^k,\qquad T=wq,\qquad M_{(m,y),j}=1\iff y=P_j(x_m)$$

Dua polinomial berbeda berderajat paling tinggi $k-1$ berimpit di paling banyak $k-1$ titik. Dengan memilih cukup banyak titik evaluasi, setiap sampel negatif memiliki setidaknya satu pool saksi:

$$w\ge d(k-1)+1\qquad(w\le q)$$

Contohnya, $q=11$, $k=2$, $d=2$, dan $w=3$ membedakan $121$ sampel dengan $33$ tes paralel.

### 5.3 Jumlah tes dan batas desain non-adaptif

Matriks biner acak yang memasukkan setiap sampel ke pool dengan probabilitas $1/(d+1)$ menghasilkan konstruksi $d$-disjunct dengan batas union:

$$T=O(d^2\log N)$$

Konstruksi eksplisit seperti Kautz-Singleton dan Porat-Rothschild mencapai orde yang sama. Untuk matriks $d$-disjunct dengan $d\ge2$, D’yachkov dan Rykov (1982), Ruszinkó (1994), serta Füredi (1996) membuktikan batas bawah asimtotik:

$$T=\Omega\left(\frac{d^2}{\log d}\log N\right)$$

Karena itu, jaminan tanpa kesalahan pada kasus terburuk non-adaptif umumnya memerlukan lebih banyak tes daripada metode adaptif. Desain probabilistik yang menerima peluang kesalahan kecil dapat mencapai $O(d\log N)$.

| Metode | Tes $T$ | Tahap | Dekode | Jaminan kesalahan |
| :--- | :--- | :--- | :--- | :--- |
| Tes individual | $N$ | $1$ | $O(N)$ | Tanpa kesalahan |
| Dorfman (1943) | $\mathbb{E}[T]\approx2\sqrt{Nd}$ | $2$ | $O(N)$ | Tanpa kesalahan |
| Pembelahan adaptif Hwang | $d\log_2(N/d)+O(d)$ | $O(d\log(N/d))$ | $O(d\log N)$ | Tanpa kesalahan |
| Matriks non-adaptif $d$-disjunct | $O(d^2\log N)$; batas bawah $\Omega((d^2/\log d)\log N)$ | $1$ | $O(TN)$ | Tanpa kesalahan untuk $|S|\le d$ |
| NAGT probabilistik (DD/LP) | $O(d\log(N/d))$ | $1$ | $O(TN)$ atau $\mathrm{poly}(N)$ | Peluang sukses tinggi |

---

## 6. Derau, Compressed Sensing, dan aplikasi modern

| Karakteristik | Group Testing adaptif | Group Testing non-adaptif ($d$-disjunct) | Compressed Sensing |
| :--- | :--- | :--- | :--- |
| <strong>Struktur aljabar</strong> | Pohon keputusan pada $\{0,1\}$ | Semiring Boolean $(\{0,1\},\lor,\land)$ | Medan real $(\mathbb{R},+,\times)$ |
| <strong>Syarat matriks</strong> | Pembagian adaptif | $d$-disjunctness | RIP atau koherensi rendah |
| <strong>Jumlah tes</strong> | $d\log_2(N/d)+O(d)$ | $O(d^2\log N)$ eksak / $O(d\log N)$ probabilistik | $O(d\log(N/d))$ |
| <strong>Algoritma dekode</strong> | Pencarian biner berurutan | COMP / DD / SCOMP | OMP / Basis Pursuit ($\ell_1$) |

### 6.1 Efek pengenceran dan Group Testing dengan derau

Dalam pool besar, pengenceran RNA virus dapat menurunkan sinyal positif di bawah batas deteksi dan menghasilkan negatif palsu. Pada RT-PCR, pengenceran sebesar faktor $k$ menaikkan Ct kira-kira $\log_2k$. Jika hingga $e$ hasil tes dapat salah, matriks $(d,2e)$-disjunct memerlukan setidaknya $2e+1$ tes saksi bagi setiap sampel negatif. NCOMP mengklasifikasikan secara lebih tangguh berdasarkan jumlah tes negatif; belief propagation dan pemrograman linear juga digunakan untuk model kesalahan probabilistik.

### 6.2 Hubungan dengan Compressed Sensing

Group Testing memulihkan vektor biner jarang dari pengukuran OR Boolean, sementara Compressed Sensing merekonstruksi vektor real jarang dari pengukuran linear:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x}+\mathbf{e}$$

Group Testing menggunakan sifat seperti $d$-disjunctness; Compressed Sensing menggunakan Restricted Isometry Property (RIP) atau koherensi rendah. OMP dan Basis Pursuit atau LASSO mengganti optimisasi $\ell_0$ dengan optimisasi $\ell_1$ (pada kasus tanpa derau):

$$\min_{\mathbf{x}\in\mathbb{R}^N}\|\mathbf{x}\|_1\quad\text{dengan kendala}\quad\mathbf{\Phi}\mathbf{x}=\mathbf{y}$$

Jika PCR mengukur jumlah konsentrasi RNA dalam pool, modelnya dapat menjadi kanal aditif atau compressed sensing non-negatif, sehingga pada asumsi yang sesuai jumlah pengukuran dapat turun ke $O(d\log(N/d))$.

### 6.3 Kanal akses jamak dan pemantauan jaringan

Dalam Wi-Fi, jaringan seluler, dan RFID, banyak perangkat berbagi kanal, tetapi hanya sedikit yang aktif pada saat tertentu. Jika tidak ada perangkat aktif dalam kelompok yang diuji, kanal tetap diam; jika satu atau lebih aktif, muncul sinyal atau tabrakan. Ini setara dengan pengujian kelompok terhadap perangkat aktif. Algoritma pohon membagi kandidat secara adaptif untuk mengatasi tabrakan; Count-Min Sketch membantu menemukan arus data berat atau tidak biasa.

### 6.4 Pustaka genomik dan P-BEST

Desain pengujian kombinatorial digunakan untuk mencari urutan tertentu dalam pustaka DNA. Selama pandemi COVID-19, P-BEST (Shental et al., *Science Advances*, 2020) menggunakan matriks pooling mirip Reed-Solomon untuk memeriksa $384$ sampel melalui $48$ reaksi PCR paralel; setiap sampel masuk ke enam pool. Artikel Jepang menyebut hingga empat atau lima sampel positif dapat diidentifikasi dalam satu putaran dan kapasitas meningkat delapan kali. Angka tersebut belum diverifikasi secara independen terhadap studi primer dalam peninjauan ini.

---

## 7. Kesimpulan: superposisi dan pemisahan sebagai prinsip matematika

1. Pooling dua tahap Dorfman menurunkan ekspektasi tes per orang menjadi sekitar $2\sqrt{p}$ saat prevalensi rendah.
2. Batas pencacahan kombinatorial dan entropi Shannon mensyaratkan setidaknya orde $d\log_2(N/d)$ tes.
3. Pembelahan umum Hwang mendekati skala tersebut dengan tes adaptif.
4. Matriks $d$-disjunct memungkinkan tes paralel dan dekode COMP dalam $O(TN)$, tetapi jaminan tanpa kesalahan pada kasus terburuk dapat memerlukan tes lebih banyak.
5. Gagasan yang sama muncul dalam Compressed Sensing, penyelesaian tabrakan, dan skrining genomik berthroughput tinggi.

Group Testing mencampur sampel dalam pola yang dihitung, lalu memisahkan sampel positif dari hasil logis tes. Dengan demikian, informasi lebih banyak dapat diperoleh dari jumlah pengukuran yang terbatas.

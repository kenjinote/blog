---
title: "Mengapa Strategi 'Melipatgandakan Taruhan Sampai Menang' Selalu Gagal: Masalah Kehancuran Penjudi dan Matematika Martingale"
description: "Analisis matematis mendalam tentang jebakan strategi penggandaan Martingale, solusi eksak Masalah Kehancuran Penjudi (Gambler's Ruin) dari Huygens dan Pascal, serta Teori Martingale modern dan Teorema Penghentian Opsional Doob."
slug: "gamblers-ruin-martingale-betting-doob-optional-stopping-theorem-stochastic-processes"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matematika"
tags:
  - "Probability Theory"
  - "Stochastic Processes"
  - "Martingales"
  - "Mathematical Finance"
  - "Mathematics"
math: true
draft: false
---
## Pendahuluan: Mitos kasino abad ke-18 yang menggoda

Pada 1754 di Venesia, <strong>Giacomo Casanova</strong> memakai sistem taruhan yang menggandakan taruhan setelah kalah dalam permainan *Faro*. Setelah beberapa kemenangan, rentetan kekalahan menghabiskan 5.000 zecchini dalam beberapa jam. Pada 1891, <strong>Charles Wells</strong> menghabiskan cadangan chip meja rolet Monte Carlo sebanyak dua belas kali. Ia kembali tahun berikutnya untuk mencari kemenangan besar lain, kehilangan kekayaannya dalam rentetan kekalahan, kemudian dipenjara karena penipuan dan meninggal tanpa uang di Paris pada 1922.

Mengapa sebagian penjudi dan spekulan tertarik pada penggandaan taruhan? Kemenangan jangka pendek mudah disalahartikan sebagai keunggulan yang bertahan.

Pertimbangkan permainan dengan pembayaran $1:1$: kemenangan memberi laba sebesar taruhan, sedangkan kekalahan menghilangkan taruhan. Peluang menang adalah $p\in(0,1)$ dan peluang kalah $q=1-p$. Anda bertaruh $\$1$; setiap kali kalah, gandakan menjadi $\$2,\$4,\$8,\ldots,\$2^{k-1}$. Jika kemenangan pertama terjadi pada ronde $k$, laba bersihnya adalah

$$\Delta W=2^{k-1}-\sum_{j=0}^{k-2}2^j=2^{k-1}-(2^{k-1}-1)=+\$1.$$

Peluang kalah selamanya adalah $\lim_{k\to\infty}q^k=0$, sehingga strategi ini tampak menjamin laba $\$1$ hampir pasti. Mengapa strategi ini gagal?

---

## 1. Modal terbatas dan “memungut uang receh di depan mesin giling”

### 1.1 Modal yang dibutuhkan dan batas meja

Untuk bertahan sampai $K$ kekalahan beruntun, total modal taruhan yang diperlukan ialah

$$B_K=\sum_{j=0}^{K-1}2^j=2^K-1.$$

Jika satu siklus berakhir setelah $K$ kekalahan, laba $+\$1$ terjadi dengan peluang $1-q^K$, sedangkan seluruh cadangan hilang dengan peluang $q^K$. Nilai harapan bersih satu siklus adalah

$$\mathbb{E}[\Delta W]=(1-q^K)-q^K(2^K-1)=1-(2q)^K.$$

Dalam permainan adil ($q=1/2$), nilainya nol. Jika kasino punya keunggulan ($q>1/2$), nilainya negatif.

Untuk taruhan merah/hitam pada rolet Eropa, $q=19/37$. Peluang mengalami $k$ kekalahan beruntun dan rata-rata waktu sampai rangkaian tersebut pertama kali muncul adalah:

| Kekalahan beruntun $k$ | Peluang $q^k$ | Perkiraan waktu pada 50 putaran/jam |
| :--- | :--- | :--- |
| 1 | $51,351\%$ | — |
| 3 | $13,541\%$ | sekitar 16 menit |
| 5 | $3,571\%$ | sekitar 1,1 jam |
| 10 | $0,1275\%$ (sekitar 1 dari 784) | sekitar 32 jam |
| 15 | $0,004553\%$ (sekitar 1 dari 21.965) | sekitar 38 hari |
| 20 | $0,0001626\%$ (sekitar 1 dari 615.124) | sekitar 2,9 tahun |
| 30 | $2,07\times10^{-9}$ (sekitar 1 dari 483 juta) | sekitar 2.264 tahun |

Waktu tunggu rata-rata dihitung dengan $\mathbb{E}[T_k]=(1-q^k)/((1-q)q^k)$ putaran. Itu adalah nilai rata-rata, bukan jadwal kemunculan yang teratur.

### 1.2 Nilai harapan siklus dengan modal terbatas

Jika $K$ kekalahan menjadi batas, ekspektasi total taruhan dalam satu siklus adalah

$$\mathbb{E}[S_K]=\sum_{j=0}^{K-1}(2q)^j=\frac{(2q)^K-1}{2q-1}\quad(2q\ne1).$$

Setiap unit taruhan memiliki ekspektasi hasil $p-q=-(2q-1)$, yang menghasilkan kembali $\mathbb{E}[\Delta W]=1-(2q)^K$. Pada rolet Eropa, ekspektasi laba per siklus sekitar $-\$0,0270$, $-\$0,3056$, dan $-\$0,7047$ untuk $K=1,10,20$.

```mermaid
flowchart TD
    Start["Awal siklus: cadangan untuk K kekalahan"] --> Round["Ronde k: taruhan 2^(k−1)"]
    Round -->|"Menang, peluang p"| Win["Kerugian sebelumnya tertutup; laba bersih +1"]
    Round -->|"Kalah, peluang q"| Check{"Batas K tercapai?"}
    Check -->|"Belum"| Double["Gandakan taruhan berikutnya"]
    Double --> Round
    Check -->|"Ya"| Ruin["Seluruh cadangan 2^K−1 hilang"]
    Win --> Expect["E[ΔW] = 1−(2q)^K"]
    Ruin --> Expect
```

Metafora Nassim Nicholas Taleb untuk profil seperti ini adalah “memungut uang receh di depan mesin giling”: sering mendapat laba kecil, tetapi sesekali mengalami kerugian besar. Metafora itu tidak berarti semua strategi dengan profil tersebut identik.

### 1.3 Ekspektasi taruhan maksimum yang tak terbatas dan analogi sejarah

Dalam permainan adil tanpa batas, kekayaan harapan pada setiap waktu tetap, tetapi ekspektasi taruhan maksimum dalam satu siklus tidak terbatas:

$$\mathbb{E}[2^{\tau-1}]=\sum_{k=1}^{\infty}2^{k-1}(1/2)^k=\infty.$$

Barings Bank dan LTCM menggambarkan risiko kerugian ekstrem yang diperbesar oleh leverage, tetapi keduanya bukan sistem Martingale kasino. Penyelidikan Inggris mencatat posisi futures dan opsi Nick Leeson yang tidak berizin, termasuk posisi beli besar pada futures Nikkei setelah gempa Kobe. Kelompok Kerja Presiden AS mengaitkan nyaris runtuhnya LTCM dengan leverage berlebihan. Analogi di sini terbatas pada risiko ekor akibat leverage.

## 2. Masalah kehancuran penjudi Huygens dan Pascal (1657)

### 2.1 Latar sejarah dan random walk terserap

Korespondensi Blaise Pascal dan Pierre de Fermat pada 1654 membantu meletakkan dasar teori probabilitas. Pada 1656 Pascal menyampaikan kepada Christiaan Huygens, melalui Carcavi, persoalan peluang dua pemain yang bermain sampai salah satunya kehilangan seluruh modal. Huygens memasukkannya sebagai salah satu dari lima masalah terbuka di akhir risalah *De ratiociniis in ludo aleae* (1657). Jacob Bernoulli (*Ars Conjectandi*, 1713) dan Abraham de Moivre (*The Doctrine of Chances*, 1711/1718) kemudian mengembangkan solusi umum.

Pemain memulai dengan $X_0=k$ unit dan kasino memiliki $N-k$; totalnya $N$. Perubahannya saling independen dan identik:

$$X_t=X_{t-1}+\xi_t,\qquad \mathbb{P}(\xi_t=+1)=p,\quad\mathbb{P}(\xi_t=-1)=q=1-p.$$

Permainan berakhir ketika modal mencapai batas penyerap $0$ atau $N$:

$$\tau=\inf\{t\ge0:X_t\in\{0,N\}\}.$$

Peluang mencapai sasaran lebih dahulu adalah $P_k=\mathbb{P}(X_\tau=N\mid X_0=k)$ dan peluang bangkrut $R_k=1-P_k$.

### 2.2 Persamaan beda dan solusi eksak

Dengan mengondisikan langkah pertama, untuk $1\le k\le N-1$:

$$P_k=pP_{k+1}+qP_{k-1},\qquad P_0=0,\quad P_N=1.$$

Karena $p+q=1$, selisih berurutan memenuhi $p(P_{k+1}-P_k)=q(P_k-P_{k-1})$. Jika $\Delta_k=P_{k+1}-P_k$, maka $\Delta_k=(q/p)\Delta_{k-1}$. Menjumlahkan selisih ini menghasilkan solusi.

Untuk permainan adil $p=q=1/2$, $P_k=k/N$ dan $R_k=(N-k)/N$. Jika $p\ne q$:

$$P_k=\frac{1-(q/p)^k}{1-(q/p)^N},\qquad R_k=1-P_k.$$

Saat $q/p$ mendekati satu, rumus ini menuju $k/N$.

## 3. Tiga konsekuensi rumus kehancuran penjudi

### 3.1 Bangkrut melawan kasino bermodal tak terbatas

Dalam permainan adil, $P_k=k/N$. Dengan modal pemain $k$ tetap dan batas atas $N$ menuju tak terbatas, $P_k\to0$ dan $R_k\to1$. Random walk simetris sederhana pada bilangan bulat bersifat rekuren; batas penyerap pemain di nol membuat kebangkrutan terjadi hampir pasti, meski waktu rata-ratanya tak terbatas.

Jika pemain memiliki keunggulan nyata ($p>1/2$), maka

$$\lim_{N\to\infty}P_k=1-(q/p)^k,\qquad \lim_{N\to\infty}R_k=(q/p)^k.$$

Keunggulan mengurangi risiko, tetapi tidak selalu menghapusnya saat modal awal kecil.

### 3.2 Dinding eksponensial keunggulan kasino

Pemain bermodal 100 dolar ingin mencapai 200 dolar. Dengan *Bold Play*, ia mempertaruhkan seluruh modal sekaligus; peluang suksesnya $18/37\approx48,65\%$ pada rolet Eropa dan $18/38\approx47,37\%$ pada rolet Amerika.

Dengan taruhan tetap 1 dolar, peluang mencapai 200 sebelum bangkrut adalah

$$P_{100}=\frac{1-(q/p)^{100}}{1-(q/p)^{200}}=\frac{1}{1+(q/p)^{100}}.$$

Pada rolet Eropa, $q/p=19/18$ dan $(19/18)^{100}\approx222,900$, sehingga peluang sukses sekitar $0,4466\%$ dan bangkrut sekitar $99,5534\%$. Taruhan 0,50 dolar memberi peluang sukses sekitar $0,00201\%$. Pada rolet Amerika, $q/p=10/9$ dan $(10/9)^{100}\approx37.648,62$; peluang sukses sekitar $0,00266\%$.

| Model | Peluang menang $p$ | $q/p$ | $k/N$ | Sukses | Bangkrut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Koin adil, taruhan 1 dolar | $0,5000$ | $1,0000$ | $100/200$ | $50,000\%$ | $50,000\%$ |
| Rolet Eropa, satu taruhan seluruh modal | $18/37$ | $19/18$ | $1/2$ | $48,649\%$ | $51,351\%$ |
| Rolet Eropa, taruhan 5 dolar | $18/37$ | $19/18$ | $20/40$ | $25,325\%$ | $74,675\%$ |
| Rolet Eropa, taruhan 1 dolar | $18/37$ | $19/18$ | $100/200$ | $0,447\%$ | $99,553\%$ |
| Rolet Eropa, taruhan 0,50 dolar | $18/37$ | $19/18$ | $200/400$ | $0,00201\%$ | $99,998\%$ |
| Rolet Amerika, taruhan 1 dolar | $18/38$ | $10/9$ | $100/200$ | $0,00266\%$ | $99,9973\%$ |

### 3.3 Kapan *Bold Play* optimal?

Hukum Bilangan Besar saja tidak membuktikan optimalitas strategi. Dubins dan Savage membuktikan *Bold Play* optimal dalam model klasik red-and-black yang tidak menguntungkan: ronde independen, pembayaran setara, horizon tak terbatas, dan tanpa batas taruhan dari kasino. Setiap ronde mempertaruhkan $\min(X_t,N-X_t)$ untuk memaksimalkan peluang mencapai sasaran. Horizon terbatas dan batas meja nyata membutuhkan analisis tersendiri.

## 4. Teori martingale modern Paul Lévy dan Joseph Doob

### 4.1 Dari sistem taruhan ke proses stokastik

Teori martingale memberi kerangka untuk menganalisis taruhan dinamis yang bergantung pada hasil sebelumnya. Dengan syarat integrabilitas yang sesuai, strategi prediktabel yang terbatas tidak meningkatkan kekayaan harapan pada waktu tetap dalam permainan adil. Sejarah istilahnya lebih rumit daripada cerita populer: Jean Ville memakai istilah “martingale” untuk proses modal taruhan dalam bukunya pada 1939. Dalam tulisan 1940, Doob menyebut kondisi terkait “sifat E”, lalu kemudian memakai istilah Ville. Istilah tersebut bukan diciptakan khusus untuk menyatakan bahwa penggandaan taruhan gagal.

### 4.2 Filtrasi dan kelas martingale

Misalkan $\mathcal{F}_t$ adalah informasi yang tersedia sampai waktu $t$, dengan $\mathcal{F}_0\subseteq\mathcal{F}_1\subseteq\cdots$. Proses $M_t$ adaptif jika terukur terhadap $\mathcal{F}_t$. Untuk proses adaptif yang integrabel:

- <strong>Martingale:</strong> $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t$.
- <strong>Submartingale:</strong> nilai harapan bersyarat setidaknya $M_t$.
- <strong>Supermartingale:</strong> nilai harapan bersyarat paling besar $M_t$.

Sifat menara ekspektasi memberi $\mathbb{E}[M_t]=\mathbb{E}[M_0]$ untuk setiap waktu tetap $t$.

### 4.3 Taruhan prediktabel dan transformasi martingale

Taruhan $H_k$ ditentukan sebelum ronde $k$ dan terukur terhadap $\mathcal{F}_{k-1}$; urutan seperti ini disebut prediktabel. Kekayaan menjadi

$$W_n=W_0+\sum_{k=1}^{n}H_k(M_k-M_{k-1}).$$

Dengan integrabilitas yang diperlukan, strategi prediktabel terbatas mempertahankan sifat martingale, sehingga $\mathbb{E}[W_n]=W_0$ pada waktu tetap. Taruhan nonnegatif pada supermartingale tidak meningkatkan ekspektasi. Taruhan tak terbatas dan waktu berhenti sembarang memerlukan syarat tambahan.

## 5. Teorema penghentian opsional Doob

Dalam penggandaan ideal pada permainan adil, $\mathbb{E}[W_n]=0$ untuk setiap waktu tetap $n$. Namun, jika pemain berhenti saat pertama kali mendapat laba bersih satu dolar, waktu berhentinya hampir pasti berhingga dan hasil akhir $W_\tau=1$. Tidak ada kontradiksi: penghentian pada waktu acak memerlukan asumsi tambahan.

### 5.1 Waktu berhenti dan syarat cukup

$\tau$ adalah waktu berhenti jika kejadian $\{\tau\le t\}$ dapat ditentukan hanya dari informasi yang tersedia pada waktu $t$. Misalkan $M_t$ martingale dan $\tau<\infty$ hampir pasti. Untuk setiap $t$ tetap, $t\wedge\tau$ terbatas dan $\mathbb{E}[M_{t\wedge\tau}]=\mathbb{E}[M_0]$. Jika keluarga proses yang dihentikan terintegrasi seragam (UI) dan konvergen hampir pasti ke $M_\tau$, konvergensi $L^1$ memberi kesamaan ekspektasi terminal. Kesamaan ekspektasi saja tidak menyiratkan UI. Syarat cukup standar mencakup salah satu hal berikut:

1. $\tau\le C$ hampir pasti untuk konstanta $C$ berhingga;
2. $|M_{t\wedge\tau}|\le K$ hampir pasti untuk konstanta $K$ berhingga;
3. $\mathbb{E}[\tau]<\infty$ dan untuk suatu $c$ berhingga, bagi setiap $t$,

$$\mathbf{1}_{\{\tau>t\}}\,\mathbb{E}[|M_{t+1}-M_t|\mid\mathcal{F}_t]\le c\quad\text{hampir pasti}.$$

Jika tidak satu pun syarat cukup itu diverifikasi, hal tersebut saja belum membuktikan bahwa ekspektasinya berbeda; periksa UI atau kriteria lain.

### 5.2 Mengapa penggandaan tak terbatas gagal memenuhi syarat

Rentetan kekalahan dapat berlangsung selama apa pun, jadi $\tau$ tidak terbatas. Setelah $t$ kekalahan, kekayaan $W_t=-(2^t-1)$ dan proses yang dihentikan juga tidak terbatas. Walaupun $\mathbb{E}[\tau]=2$, taruhan aktif berikutnya adalah $2^t$ dan tidak dibatasi konstanta berhingga; syarat ketiga tidak berlaku.

Untuk setiap horizon berhingga $t$ tetap berlaku

$$\mathbb{E}[W_{t\wedge\tau}]=1-2^{-t}-1+2^{-t}=0.$$

Namun $W_{t\wedge\tau}\to W_\tau=1$ hampir pasti. Cabang ekor berpeluang $2^{-t}$ masih membawa utang sekitar $2^t$, sehingga kontribusinya terhadap ekspektasi tidak hilang. Limit tidak dapat dipertukarkan dengan ekspektasi dan keluarga proses berhenti bukan UI. Modal terbatas atau batas meja mengubah model.

```mermaid
flowchart TD
    Start["Martingale dan waktu berhenti hampir pasti berhingga"] --> Check{"Periksa syarat cukup"}
    Check -->|"Waktu berhenti terbatas"| Yes["Pelestarian ekspektasi dijamin"]
    Check -->|"Proses yang dihentikan terbatas"| Yes
    Check -->|"E[tau] berhingga dan kenaikan aktif terbatas"| Yes
    Check -->|"Syarat belum dibuktikan"| Unknown["Belum menentukan kesamaan; periksa UI atau kriteria lain"]
    Check -->|"Hitung ekor penggandaan"| Example["Bukan UI: ekspektasi sebelum berhenti 0, terminal 1"]
```

## 6. Kehancuran penjudi dan durasi harapan: martingale serta identitas Wald

Misalkan $X_t\in\{0,1,\ldots,N\}$, $X_0=k$, dan $\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$.

### 6.1 Peluang bangkrut dalam permainan adil

Jika $p=q=1/2$, $X_t$ martingale dan $0\le X_{t\wedge\tau}\le N$. Teorema penghentian memberi $\mathbb{E}[X_\tau]=k$. Karena $X_\tau=N$ dengan peluang $P_k$ dan nol selainnya,

$$NP_k=k,\qquad P_k=\frac{k}{N}.$$

### 6.2 Permainan berat sebelah dan martingale eksponensial

Jika $p\ne q$, $M_t=(q/p)^{X_t}$ adalah martingale sebab

$$\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t\left(p\frac qp+q\frac pq\right)=M_t.$$

Untuk $N$ berhingga, proses berhenti terbatas, sehingga

$$P_k(q/p)^N+(1-P_k)=(q/p)^k,$$

yang menghasilkan rumus peluang di Bab 2.

### 6.3 Durasi harapan

Dalam permainan adil, $X_t^2-t$ adalah martingale. Menghentikannya pada $t\wedge\tau$ dan memakai sifat konvergensi memberi

$$\mathbb{E}[\tau]=\mathbb{E}[X_\tau^2]-k^2=N^2P_k-k^2=k(N-k).$$

Untuk $k=100,N=200$, durasi permainan rata-rata 10.000 ronde. Dengan kasino tanpa batas atas, kebangkrutan terjadi hampir pasti tetapi waktu rata-ratanya tak terbatas.

Untuk $p\ne q$, $X_t-(p-q)t$ adalah martingale. Jika $\mathbb{E}[\tau]<\infty$ dan kenaikan terbatas, identitas Wald memberi

$$\mathbb{E}[X_\tau]-k=(p-q)\mathbb{E}[\tau],\qquad \mathbb{E}[\tau]=\frac{NP_k-k}{p-q}=\frac{k-NP_k}{q-p}.$$

Dengan kasino tanpa batas atas dan $q>p$, durasi harapan menuju $k/(q-p)$.

## 7. Sintesis dan perspektif keuangan matematis

| Strategi dan model | Peluang mencapai target | Peluang bangkrut | Laba bersih harapan | Durasi harapan | Syarat penghentian |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Penggandaan tak terbatas, permainan adil | $1$ | $0$ | $+1$ (paradoks penghentian) | 2 ronde | Tak satu pun dari tiga syarat; bukan UI |
| Penggandaan dengan modal untuk $K$ kekalahan | $1-q^K$ | $q^K$ | $1-(2q)^K\le0$ | $(1-q^K)/p$ | Syarat 1 dan 2 untuk proses berhenti |
| Taruhan tetap adil, $N$ berhingga | $k/N$ | $1-k/N$ | $0$ | $k(N-k)$ | Syarat 2 |
| Taruhan tetap merugikan, $p<q$ | $\frac{1-(q/p)^k}{1-(q/p)^N}$ | $1-P_k$ | $(p-q)\mathbb{E}[\tau]<0$ | $\frac{k-NP_k}{q-p}$ | Syarat 2 dan 3 untuk $N$ berhingga; syarat 2 hilang pada batas tak hingga |

### 7.1 Teorema dasar penetapan harga aset dan kriteria Kelly

Di bawah asumsi standar pasar semimartingale dan batasan perdagangan yang sesuai, ketiadaan “No Free Lunch with Vanishing Risk” (NFLVR) berkaitan dengan adanya ukuran probabilitas $\mathbb{Q}$ yang ekuivalen dengan $\mathbb{P}$, sehingga harga terdiskonto merupakan martingale lokal. Integrabilitas tambahan dibutuhkan agar menjadi martingale sejati. Ekspektasi netral risiko dalam model seperti Black–Scholes berlaku di bawah asumsi model tersebut; tingkat kemenangan tinggi saja tidak membuktikan arbitrase atau risiko rendah.

Jika ada keunggulan nyata ($p>1/2$) dalam taruhan independen dengan pembayaran setara, kriteria Kelly menyarankan mempertaruhkan fraksi $f^*=p-q$ dari modal saat ini. Dalam model ideal,

$$X_t=X_0\prod_{i=1}^{t}(1+f^*\xi_i)$$

positif pada setiap waktu berhingga. Ini bukan jaminan bebas bangkrut di praktik yang memiliki biaya, batas, atau taruhan minimum. Tingkat pertumbuhan logaritmik ialah

$$g(f)=p\log(1+f)+q\log(1-f),$$

maksimum pada $f=f^*=p-q$ untuk model ini. Hasil Kelly hanya berlaku dengan asumsi ideal yang dinyatakan.

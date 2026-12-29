---
title: "Mengapa Makhluk Hidup Mempertahankan Ritme 24 Jam Bahkan dalam Kegelapan Total? Sains Jam Biologis dan Osilasi Molekuler"
description: "Dari eksperimen tanaman putri malu Mimosa pudica oleh de Mairan (1729) dan umpan balik transkripsi-translasi (CLOCK:BMAL1 dan PER:CRY, Hadiah Nobel 2017) hingga bifurkasi Hopf pada osilator Goodwin-Goldbeter, jam protein KaiABC sianobakteri di dalam tabung reaksi, serta misteri biofisika kompensasi suhu (Q10 ≈ 1,0)."
slug: "circadian-rhythms-molecular-clock-ttfl-kaiabc-cyanobacteria-temperature-compensation"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Sains"
tags:
  - "Chronobiology"
  - "Molecular Biology"
  - "Systems Biology"
  - "Nonlinear Dynamics"
  - "Biology"
math: true
draft: false
---

Apakah makhluk hidup kehilangan kemampuan membedakan siang dan malam jika berada dalam kegelapan terus-menerus? Sejumlah tumbuhan, hewan, dan mikroorganisme yang telah diteliti mempertahankan ritme internal mendekati 24 jam ketika isyarat harian yang biasa dihilangkan. Ritme ini disebut ritme sirkadian. Hal itu tidak berarti semua fungsi pada semua spesies dikendalikan oleh jam yang sama atau ritme tersebut sepenuhnya bebas dari lingkungan.

Kronobiologi mengajukan beberapa pertanyaan mendasar: bagaimana suatu siklus dapat berlangsung jauh lebih lama daripada reaksi kimia penyusunnya? Bagaimana ritme itu dipertahankan? Dan mengapa periode beberapa jam biologis berubah lebih sedikit terhadap suhu daripada laju satu reaksi terisolasi? Di sini kita membahas beberapa model dan contoh sambil membedakan hasil pengamatan dari penjelasan teoretis.

---

## 1. Dari putri malu dalam gelap hingga mutasi lalat buah

### 1.1 Percobaan de Mairan pada 1729 dan periode bebas berjalan $\tau$

Pada 1729, astronom Prancis Jean-Jacques d’Ortous de Mairan menempatkan tanaman putri malu (*Mimosa pudica*) dalam kegelapan dan mengamati gerak daunnya. Eksperimen berikutnya menunjukkan bahwa sebagian ritme pada tumbuhan dan organisme lain tetap berlangsung tanpa siklus terang-gelap harian. Periode yang terukur setelah isyarat lingkungan dihilangkan disebut periode bebas berjalan, $\tau$. Nilainya tidak selalu tepat 24 jam dan bergantung pada organisme serta kondisinya.

### 1.2 Temuan Konopka dan Benzer (1971): gen *period* mengubah periode ritme

Di laboratorium Seymour Benzer, Ronald Konopka mengidentifikasi mutasi pada gen *period* lalat buah. Mutasi yang berbeda dapat menghasilkan ritme aktivitas yang lebih pendek, lebih panjang, atau tidak terdeteksi. Temuan ini memberi bukti genetik kuat bahwa perilaku sirkadian terkait dengan gen tertentu. Eksperimen 1971 belum mengungkap keseluruhan mekanisme molekulernya.

## 2. Loop umpan balik transkripsi–translasi (TTFL) pada mamalia

### 2.1 Loop inti: CLOCK:BMAL1 mengatur PER dan CRY

Pada sel mamalia, protein CLOCK dan BMAL1 mengaktifkan transkripsi beberapa gen, termasuk *Period* (*Per*) dan *Cryptochrome* (*Cry*). Protein PER dan CRY kemudian terbentuk dan menekan kembali aktivasi tersebut. Proses pembentukan, perpindahan lokasi, dan penguraian protein memerlukan waktu sehingga berkontribusi pada osilasi. Ini adalah kerangka yang berguna, bukan gambaran lengkap untuk setiap spesies dan jaringan.

```mermaid
flowchart LR
  A[CLOCK:BMAL1] -->|transkripsi Per dan Cry| B[mRNA PER dan CRY]
  B --> C[protein PER dan CRY]
  C --> D[kompleks masuk ke nukleus]
  D --|menghambat CLOCK:BMAL1| A
```

### 2.2 Sindrom fase tidur lanjut familial (FASPS): perubahan satu asam amino dapat menggeser ritme

Beberapa perubahan genetik langka pada *PER2* atau kinase terkait telah dikaitkan dengan fase tidur yang lebih awal pada keluarga tertentu. Contoh ini menunjukkan bahwa modifikasi atau kestabilan suatu protein dapat memengaruhi waktu dan periode jam biologis. Tidak semua kasus FASPS memiliki penyebab genetik yang sama, dan satu perubahan tidak menghasilkan efek identik pada setiap orang.

### 2.3 Loop tambahan: REV-ERB/ROR serta DBP/E4BP4 membentuk arsitektur bertingkat

Faktor transkripsi lain yang terhubung dengan loop inti, seperti REV-ERB dan ROR, memengaruhi ekspresi *Bmal1* dengan arah yang berbeda. DBP dan NFIL3 (juga disebut E4BP4) membantu mengatur waktu ekspresi gen sasaran lainnya. Loop-loop yang saling terhubung ini membentuk ritme dan ekspresi gen sel, bukan rangkaian sederhana satu arah.

## 3. Teori osilator matematis: dapatkah umpan balik negatif berosilasi dengan sendirinya?

### 3.1 Batas kestabilan sistem umpan balik dua variabel (argumen Bendixson–Green)

Pertimbangkan sistem sederhana dengan jumlah mRNA $M$ dan protein $P$:

$$\frac{dM}{dt}=f(P)-\gamma_M M\equiv F_1(M,P),\qquad \frac{dP}{dt}=k_sM-\gamma_P P\equiv F_2(M,P)$$

Jika $f(P)$ menurun saat $P$ meningkat, sistem ini memiliki umpan balik negatif. Untuk model sederhana ini:

$$\nabla\cdot\mathbf{F}=\frac{\partial F_1}{\partial M}+\frac{\partial F_2}{\partial P}=-\gamma_M-\gamma_P<0$$

Dengan teorema Green pada wilayah terbatas yang terhubung sederhana:

$$\iint_{\Omega}(\nabla\cdot\mathbf{F})\,dM\,dP=\oint_{\Gamma}(\mathbf{F}\cdot\mathbf{n})\,ds=0$$

Karena ruas kiri selalu negatif, orbit tertutup tidak dapat terbentuk dalam model dua variabel tersebut. Kesimpulan ini bergantung pada asumsi model dan bukan teorema untuk semua sistem umpan balik biologis.

### 3.2 Osilator Goodwin (1965) dan model minimal Goldbeter (1995)

Model Goodwin menggunakan penekanan mRNA oleh protein dalam bentuk fungsi Hill untuk menghasilkan nonlinieritas dan jeda. Model Goldbeter juga mempelajari osilasi dengan memisahkan beberapa bentuk protein di dalam sel. Keduanya merupakan idealisasi, bukan inventaris lengkap semua reaksi dalam sel.

Hubungan stoikiometrik-titrasi sederhana untuk jumlah aktivator bebas dapat ditulis:

$$A_{\text{free}}=\frac{1}{2}\left[(A_T-I_T-K_d)+\sqrt{(A_T-I_T-K_d)^2+4A_TK_d}\right]$$

Matriks Jacobian hasil linearisasi di sekitar titik tetap:

$$J=\begin{pmatrix}-\gamma_M&f'(P^*)\\k_s&-\gamma_P\end{pmatrix}$$

Salah satu syarat kestabilan lokal yang umum adalah:

$$\operatorname{Tr}(J)=-(\gamma_M+\gamma_P)<0,\qquad \det(J)=\gamma_M\gamma_P-k_sf'(P^*)>0$$

### 3.3 Tiga syarat ketidakstabilan Hopf dan “batas koefisien Hill $n>8$”

Salah satu bentuk persamaan pada model Goodwin tiga variabel adalah:

$$\frac{dM}{dt}=\frac{v_sK_I^n}{K_I^n+P_N^n}-v_m\frac{M}{K_m+M},\quad\frac{dP_C}{dt}=k_sM-v_d\frac{P_C}{K_d+P_C}-k_1P_C+k_2P_N,\quad\frac{dP_N}{dt}=k_1P_C-k_2P_N$$

Untuk bentuk dan asumsi khusus ini, persamaan karakteristik dapat disederhanakan menjadi:

$$(\lambda+k)^3+g=0$$

Dalam bentuk tersebut, ambang osilasi adalah:

$$\cos\left(\frac{\pi}{3}\right)=\frac{1}{2}\implies\frac{g}{k^3}\geq\sec^3\left(\frac{\pi}{3}\right)=2^3=8$$

Hasil ini menunjukkan perlunya nonlinieritas yang kuat pada model tersebut. Nilai $n>8$ bukan hukum universal untuk semua jam biologis; penambahan variabel, mekanisme, dan pilihan model dapat mengubah ambangnya.

## 4. Jam protein KaiABC pada sianobakteri: osilasi tanpa RNA

### 4.1 Kelompok gen `kaiABC` yang mengukur waktu pada sianobakteri

Pada sianobakteri, protein KaiA, KaiB, dan KaiC terkait dengan ritme biokimia harian. Keadaan fosforilasi KaiC berubah seiring waktu, sementara KaiA dan KaiB memengaruhi siklus tersebut. Di dalam sel, mekanisme ini juga berhubungan dengan ekspresi gen dan metabolisme.

### 4.2 Eksperimen *Science* 2005: osilasi dalam tabung reaksi tanpa DNA dan mRNA

Pada 2005, siklus fosforilasi KaiC yang mendekati harian dapat direkonstruksi dalam tabung reaksi dengan protein KaiA, KaiB, KaiC murni serta ATP. Hasil ini menunjukkan bahwa mekanisme biokimia tertentu dapat direkonstitusi. Hasil tersebut tidak membuktikan bahwa seluruh jam sel hidup hanya dijalankan oleh komponen-komponen itu.

### 4.3 Fosforilasi dan dinamika struktural pada osilator protein KaiABC (PTO)

Aktivitas ATPase KaiC, fosforilasi, dan perubahan keadaan strukturnya berkontribusi pada ritme waktu. Laju ATPase yang diukur di laboratorium bergantung pada kondisi dan metode uji. KaiABC lebih tepat dipandang sebagai contoh osilator dengan organisasi molekuler yang berbeda dari TTFL eukariotik, bukan sebagai salinannya.

```mermaid
flowchart LR
  A[KaiC: fosforilasi rendah] -->|dibantu KaiA| B[KaiC: fosforilasi meningkat]
  B --> C[kompleks KaiC-P]
  C -->|KaiB mengikat KaiA| D[fosforilasi menurun]
  D --> A
```

## 5. Stabilitas skala waktu: teka-teki kompensasi suhu ($Q_{10}\approx1.0$)

### 5.1 Paradoks hukum Arrhenius: mengapa jam tidak berjalan secepat reaksi kimia biasa?

Kenaikan suhu umumnya meningkatkan laju reaksi kimia tunggal. Hubungan Arrhenius dapat ditulis:

$$k(T)=A\exp\left(-\frac{E_a}{RT}\right)$$

Untuk kenaikan suhu 10 derajat:

$$Q_{10}=\frac{k(T+10)}{k(T)}=\exp\left(\frac{10E_a}{RT(T+10)}\right)$$

Sebagai contoh, jika $E_a=60\,\mathrm{kJ/mol}$ dan suhu sekitar 300 K:

$$Q_{10}\approx\exp\left(\frac{10\times60{,}000}{8.314\times300\times310}\right)\approx e^{0.78}\approx2.2$$

Nilai berbeda antarreaksi; angka 2–3 hanyalah kisaran umum, bukan nilai tetap untuk semua proses biologis.

Koefisien $Q_{10}$ untuk periode jam didefinisikan sebagai:

$$Q_{10}^{(\tau)}=\frac{\tau(T)}{\tau(T+10^\circ\text{C})}\approx0.95\text{–}1.05\quad(\text{mendekati }1.0)$$

### 5.2 Adaptasi tingkat sistem: gagasan koefisien kontrol Peter Ruoff (1992)

Peter Ruoff mengusulkan bahwa pengaruh suhu pada proses yang memperpendek dan memperpanjang periode dapat saling mengimbangi. Jika $k_i$ adalah laju suatu proses dan $C_i^\tau$ koefisien kontrol periode, maka:

$$\frac{d\ln\tau}{dT}=\sum_{i=1}^{N}\left(\frac{\partial\ln\tau}{\partial\ln k_i}\right)\frac{d\ln k_i}{dT}=\frac{1}{RT^2}\sum_{i=1}^{N}C_i^\tau E_{a,i}$$

Dengan definisi:

$$C_i^\tau\equiv\frac{\partial\ln\tau}{\partial\ln k_i}=\frac{k_i}{\tau}\frac{\partial\tau}{\partial k_i}$$

Pada beberapa model, jumlah koefisien kontrol tersebut memenuhi:

$$\sum_{i=1}^{N}C_i^\tau=-1$$

Jika kontribusi antarproses berlawanan arah, jumlahnya dapat mendekati nol:

$$\sum_{i=1}^{N}C_i^\tau E_{a,i}=\sum_{i\in\text{proses pemendek periode}}|C_i^\tau|(-E_{a,i})+\sum_{j\in\text{proses pemanjang periode}}C_j^\tau E_{a,j}\approx0$$

Ini adalah gagasan berbasis model; dengan sendirinya, gagasan tersebut tidak menetapkan penyebab biologis kompensasi pada setiap spesies.

### 5.3 Perbandingan pada tingkat molekul: CK1δ/ε dan kompensasi suhu ATPase KaiC

Pada jam mamalia, fosforilasi PER oleh CK1δ/ε berhubungan dengan kestabilan protein dan periode jam. Aktivitas ATPase KaiC telah diukur dalam konteks sistem jam sianobakteri. Proses protein yang berbeda memiliki ketergantungan suhu yang berbeda pula; kompensasi periode dapat muncul dari interaksi beberapa proses, bukan dari satu enzim saja pada semua organisme.

## 6. Isyarat cahaya, nukleus suprakiasmatik (SCN), dan sinkronisasi jaringan saraf

### 6.1 Mengapa periode internal manusia bukan “tepat 24 jam”? Kurva respons fase (PRC) dan melanopsin

Periode internal manusia bervariasi antarindividu dan menurut metode penelitian. Salah satu studi dengan kondisi terkontrol melaporkan rerata sekitar 24,18 jam; angka itu bukan nilai tetap bagi setiap orang. Sel ganglion retina yang peka terhadap cahaya menyampaikan informasi melalui melanopsin ke jam otak. Dampak cahaya dapat memajukan atau menunda fase bergantung pada waktunya, dan pola itu digambarkan dengan kurva respons fase (PRC).

### 6.2 Sekitar 20.000 neuron SCN dan “jam terpadu”

SCN adalah wilayah di hipotalamus yang berisi banyak neuron yang saling terhubung. Sel-sel memiliki osilasi sendiri, dan sinyal antarsel dapat menyelaraskan ritme kelompok. Angka sekitar 20.000 neuron bukan hitungan universal yang tepat untuk manusia; jumlahnya merupakan perkiraan yang bergantung pada spesies dan metode. SCN juga bukan satu-satunya jam tubuh: jaringan lain memiliki jam lokal.

### 6.3 Garis depan kronomedisin dan kronoterapi

Kronomedisin mempelajari hubungan waktu biologis dengan kesehatan dan pengobatan. Petunjuk waktu terdapat pada sebagian label obat dan sejumlah studi klinis telah menguji waktu pemberian terapi. Studi observasional satu pusat pada melanoma menemukan hubungan antara waktu pemberian imunoterapi dan hasil pasien, tetapi tidak membuktikan sebab-akibat. Uji acak fase III satu pusat pada 2026 membandingkan dua jadwal kemoterapi-imunoterapi untuk kanker paru stadium lanjut; temuannya terbatas pada konteks terapi tersebut. Bukti ini tidak membentuk aturan universal untuk semua kanker atau obat. Keputusan terapi harus dibahas dengan tim medis.

## 7. Kesimpulan: jam biologis berinteraksi dengan lingkungan

Jam sirkadian menunjukkan bahwa jaringan gen dan protein dapat menghasilkan ritme serta menyelaraskannya dengan cahaya dan isyarat lingkungan lain. TTFL dan KaiABC menggambarkan arsitektur osilator yang berbeda. Kompensasi suhu dapat muncul dari interaksi banyak proses. Rinciannya bergantung pada spesies, jaringan, dan kondisi percobaan; hasil laboratorium perlu dibedakan dari bukti klinis.

## Referensi

- [Rekonstruksi fosforilasi KaiC *in vitro*, *Science* (2005)](https://pubmed.ncbi.nlm.nih.gov/15831759/)
- [Aktivitas ATPase KaiC dan jam sianobakteri (2007)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2042214/)
- [Fosforilasi terkait CK1ε/δ dan periode sirkadian mamalia (2009)](https://sys-pharm.m.u-tokyo.ac.jp/pdf/Isojima_2009.pdf)
- [Periode bebas berjalan manusia dalam kondisi terkontrol (Czeisler et al., 1999)](https://pubmed.ncbi.nlm.nih.gov/10381883/)
- [Studi observasional waktu imunoterapi melanoma (2021)](https://pubmed.ncbi.nlm.nih.gov/34780711/)
- [Uji acak kemoterapi-imunoterapi NSCLC stadium lanjut (2026)](https://pubmed.ncbi.nlm.nih.gov/41629425/)

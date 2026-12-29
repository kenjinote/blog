---
title: "Mengapa Ritme yang Berbeda Bisa Menyatu: Kunang-Kunang, Bandul, dan Matematika Sinkronisasi Kolektif"
date: 2026-10-14T01:00:00+09:00
slug: "collective-synchronization-kuramoto-model-coupled-oscillators-math"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Sains"
  - "Matematika"
tags:
  - "Model Kuramoto"
  - "Sinkronisasi Kolektif"
  - "Dinamika Non-linear"
  - "Osilator Terkopel"
  - "Transisi Fase"
---

Di hutan bakau Asia Tenggara, sebagian kunang-kunang menyesuaikan waktu kilatannya sebagai respons terhadap kilatan di sekitarnya. Interaksi lokal dapat menyelaraskan ritme kelompok; ini tidak berarti semua kunang-kunang selalu berkedip pada milidetik yang sama. Millennium Bridge di London juga menunjukkan bagaimana langkah pejalan kaki dan gerak struktur dapat saling memengaruhi. Pada sel pemacu jantung dan jaringan listrik, koordinasi ritme unit-unit yang saling terhubung juga penting.

Fenomena luar biasa yang merentang dari biologi, fisika statistik, teknik mesin, hingga astronomi ini dikenal sebagai <strong>sinkronisasi kolektif spontan (Collective Synchronization)</strong>.

Bagaimana ribuan osilator yang memiliki frekuensi alami berbeda dan ketidaksempurnaan mekanis atau biologis dapat menghasilkan keteraturan makroskopis yang sempurna tanpa adanya dirigen pengendali pusat?

Artikel ini mengupas tuntas dinamika non-linear dan matematika sistem kompleks: mulai dari observasi Christiaan Huygens terhadap jam bandul, reduksi fase Arthur Winfree, hingga <strong>Model Kuramoto</strong>, <strong>ansatz Ott-Antonsen</strong>, dan <strong>keadaan chimera (Chimera States)</strong>.

---

## 1. Penemuan Christiaan Huygens: Awal Mula Sains Sinkronisasi

Sains sinkronisasi bermula pada Februari 1665 ketika fisikawan Belanda penemu jam bandul, Christiaan Huygens, terbaring sakit. Di dinding kamarnya tergantung dua jam bandul presisi yang dipasang pada balok kayu yang sama.

Dalam catatannya, Huygens mengamati bahwa setelah beberapa waktu kedua bandul berayun dengan periode hampir sama dan dalam antifase (selisih fase kira-kira $\pi$). Ia juga melihat bahwa setelah salah satu bandul dihentikan, sistem terkopel kembali ke keadaan tersebut. Ia menyebut pengaruh timbal balik ini sebagai <strong>"an odd sympathy of clocks"</strong>.

```mermaid
flowchart LR
    subgraph HuygensSystem ["Sistem Bandul Terkopel Huygens"]
        ClockA["Jam A (Fase θ_A)"] <--> Beam["Balok kayu dengan getaran mikro (Kopling ε)"]
        Beam <--> ClockB["Jam B (Fase θ_B)"]
    end
    HuygensSystem --> Result["Terkunci dalam antifase: |θ_A - θ_B| = π"]
```

Ayunan bandul dapat menimbulkan getaran kecil pada balok kayu bersama. Melalui <strong>kopling lemah (Weak Coupling)</strong> ini, gerak satu jam memengaruhi jam lainnya. Menjelaskan hasilnya semata-mata sebagai pembatalan gaya atau keadaan dengan disipasi energi minimum akan terlalu menyederhanakan dinamika sistem terkopel.

---

## 2. Sinkronisasi di alam dan teknologi

Sinkronisasi muncul pada berbagai skala, tidak hanya pada bandul atau kunang-kunang.

### Ritme biologis
Sel pemacu di nodus sinoatrial jantung berinteraksi melalui sinyal elektrokimia. Sel-sel di nukleus suprakiasmatik (SCN) otak juga menyelaraskan jam sirkadiannya melalui interaksi. Meski periode alami setiap sel berbeda, jaringan dapat membentuk ritme kolektif.

### Jaringan listrik
Generator dan inverter dalam jaringan listrik saling terhubung melalui jaringan elektrik. Operasi yang stabil memerlukan koordinasi frekuensi dan fase; ini tidak berarti semua generator memiliki sudut fase yang persis sama.

### Kerumunan dan struktur: Millennium Bridge
Millennium Bridge di London mulai bergoyang lateral setelah dibuka pada 2000. Pejalan kaki tanpa sadar menyesuaikan langkah dengan gerak jembatan, sehingga ayunan lateralnya meningkat. Contoh ini menunjukkan interaksi antara manusia dan struktur, bukan bahwa setiap orang mengadopsi ritme yang identik.

---

## 3. Osilator Siklus Batas: Kekakuan Amplitudo dan Kelenturan Fase

Osilator harmonik linear sederhana memenuhi $\ddot{x}+\omega_0^2x=0$; jika gesekan ditambahkan, osilasinya mereda. Sebaliknya, banyak sistem biologis dan teknologi merupakan sistem terbuka yang menyerap dan membuang energi. Keadaan mereka kembali menuju orbit tertutup yang menarik di ruang fase, disebut <strong>siklus batas (Limit Cycle)</strong>.

Dalam ruang fase, osilator ini membentuk lintasan tertutup yang stabil yang disebut <strong>siklus batas (Limit Cycle)</strong>:
1. <strong>Kekakuan amplitudo (Amplitude Rigidity)</strong>: Gangguan tegak lurus terhadap orbit akan meluruh secara eksponensial kembali ke siklus batas.
2. <strong>Kelenturan fase (Phase Flexibility)</strong>: Sepanjang lintasan orbit (arah fase $\theta$), tidak ada gaya pemulih.

Sistem berdimensi tinggi dapat ditulis sebagai:

$$\frac{d\mathbf{x}}{dt}=\mathbf{F}(\mathbf{x}),\qquad \mathbf{x}\in\mathbb{R}^n$$

Karena gangguan transversal mereda, setelah transien berlalu dinamika dapat didekati dengan fase pada siklus:

$$\frac{d\theta}{dt}=\omega$$

Jika gaya luar $\mathbf{p}(t)$ bekerja, pendekatan untuk gangguan lemah menjadi:

$$\frac{d\theta}{dt}=\omega+\mathbf{Z}(\theta)\cdot\mathbf{p}(t)$$

Di sini $\mathbf{Z}(\theta)$ adalah kurva respons fase (Phase Response Curve), yang mengukur perubahan fase akibat sinyal pada tiap bagian siklus. Pendekatan ini paling sesuai di dekat siklus batas dan untuk gangguan lemah.

---

## 4. Model Kuramoto: Kerangka Matematika Sinkronisasi Kolektif

### Persamaan dasar

Pada tahun 1975, fisikawan teoretis Universitas Kyoto, <strong>Yoshiki Kuramoto</strong>, merumuskan model matematis yang sangat elegan untuk mendeskripsikan $N$ osilator fase dengan kopling global (All-to-All):

$$\frac{d\theta_i}{dt} = \omega_i + \frac{K}{N} \sum_{j=1}^N \sin(\theta_j - \theta_i) \quad (i = 1, \dots, N)$$

Keterangan:
- $\theta_i(t)$ adalah fase osilator ke-$i$;
- $\omega_i$ adalah <strong>frekuensi alami</strong> osilator yang diambil dari distribusi simetris $g(\omega)$;
- $K > 0$ menyatakan kekuatan <strong>kopling global</strong>;
- Fungsi sinus bertindak sebagai gaya tarik yang merapatkan selisih fase.

```mermaid
graph TD
    subgraph KuramotoInteraction ["Interaksi All-to-All Model Kuramoto"]
        O1(("Osilator 1")) ---|K/N| O2(("Osilator 2"))
        O2 ---|K/N| O3(("Osilator 3"))
        O3 ---|K/N| O4(("Osilator 4"))
        O4 ---|K/N| O1
        O1 ---|K/N| O3
        O2 ---|K/N| O4
    end
    KuramotoInteraction ==> Macro["Medan Rata-Rata Makroskopis: R * e^(iΨ)"]
```

### Parameter orde kompleks dan medan rata-rata

Kuramoto mendefinisikan <strong>parameter ordo kompleks</strong>:

$$r(t) e^{i \psi(t)} = \frac{1}{N} \sum_{j=1}^N e^{i \theta_j(t)}$$

Mengalikan definisi ini dengan $e^{-i\theta_i}$ lalu mengambil bagian imajiner memberi:

$$r\sin(\psi-\theta_i)=\frac{1}{N}\sum_{j=1}^{N}\sin(\theta_j-\theta_i)$$

- <strong>$r(t) \in [0, 1]$</strong>: Mengukur tingkat koherensi sistem ($r \approx 0$ kondisi acak tanpa sinkronisasi; $r \to 1$ sinkronisasi penuh).
- <strong>$\psi(t)$</strong>: Fase rata-rata makroskopis dari seluruh populasi.

Persamaan $N$-benda yang rumit tersebut terurai menjadi persamaan osilator tunggal yang ditarik oleh medan rata-rata bersama:

$$\frac{d\theta_i}{dt} = \omega_i + K r \sin(\psi - \theta_i)$$

---

## 5. Transisi fase dan kekuatan kopling kritis $K_c$

Dalam koordinat berputar, populasi terbagi menjadi dua fraksi:
1. <strong>Osilator terkunci fase ($|\omega_i| \le Kr$)</strong>: Terperangkap dalam medan makroskopis pada posisi $\sin \theta_i^* = \frac{\omega_i}{Kr}$.
2. <strong>Osilator hanyut ($|\omega_i| > Kr$)</strong>: Frekuensi alaminya terlalu jauh sehingga terus berputar tanpa terkunci.

Untuk distribusi frekuensi $g(\omega)$ yang simetris dan unimodal di sekitar frekuensi rata-rata, gunakan kerangka berputar dengan $\psi=0$:

$$\frac{d\theta_i}{dt}=\omega_i-Kr\sin\theta_i$$

Untuk osilator terkunci, $\sin\theta^*=\omega/(Kr)$. Kontribusinya terhadap parameter orde memenuhi:

$$r=\int_{-Kr}^{Kr}\cos(\theta^*(\omega))g(\omega)\,d\omega$$

$$r=\int_{-Kr}^{Kr}\sqrt{1-\left(\frac{\omega}{Kr}\right)^2}g(\omega)\,d\omega$$

Dengan substitusi $x=\omega/(Kr)$:

$$r=Kr\int_{-1}^{1}\sqrt{1-x^2}g(Krx)\,dx$$

Untuk $r>0$, bagi dengan $r$ dan ambil limit $r\to0^+$:

$$1=K\int_{-1}^{1}\sqrt{1-x^2}g(Krx)\,dx$$

$$1=K_cg(0)\frac{\pi}{2},\qquad K_c=\frac{2}{\pi g(0)}$$

Untuk distribusi Lorentzian berpusat di nol dengan lebar setengah maksimum $\gamma$:

$$g(\omega)=\frac{\gamma}{\pi(\omega^2+\gamma^2)}$$

$$K_c = \frac{2}{\pi g(0)}$$

Jika $g(\omega)$ adalah distribusi Lorentzian yang berpusat di nol dengan lebar setengah maksimum $\gamma$, maka $g(0)=1/(\pi\gamma)$ dan $K_c=2\gamma$. Untuk kelas distribusi simetris tertentu, dekat ambang koherensi tumbuh sebagai $r\propto(K-K_c)^{1/2}$; perilaku ini bergantung pada bentuk distribusi dan asumsi model.

---

## 6. Reduksi Ott-Antonsen

Pada 2008, <strong>Edward Ott dan Thomas Antonsen</strong> memberikan metode reduksi untuk model kontinu dengan distribusi frekuensi dan keadaan awal tertentu. Ini bukan penyederhanaan eksak universal untuk setiap populasi osilator. Persamaan kontinuitas untuk densitas fase $\rho$ ialah:

$$\frac{\partial\rho}{\partial t}+\frac{\partial}{\partial\theta}(\rho v)=0,\qquad v=\omega+Kr\sin(\psi-\theta)$$

Dalam ansatz OA, koefisien Fourier dinyatakan sebagai pangkat fungsi kompleks $\alpha$:

$$\rho(\theta,\omega,t)=\frac{g(\omega)}{2\pi}\left[1+\sum_{n=1}^{\infty}\left(f_n e^{in\theta}+\bar f_n e^{-in\theta}\right)\right]$$

$$f_n(\omega,t)=\alpha(\omega,t)^n,\qquad |\alpha|\le1$$

Penyisipan ansatz menghasilkan:

$$\frac{\partial\alpha}{\partial t}+i\omega\alpha+\frac{K}{2}(z\alpha^2-z^*)=0$$

Pada manifold OA, parameter orde diperoleh dari integral atas frekuensi:

$$z(t)=r(t)e^{-i\psi(t)}=\int_{-\infty}^{\infty}\alpha(\omega,t)g(\omega)\,d\omega$$

Untuk distribusi Lorentzian, integral dapat dievaluasi dengan teorema residu. Dengan frekuensi rata-rata nol, amplitudo parameter orde memenuhi:

$$\frac{dr}{dt}=\left(\frac{K}{2}-\gamma\right)r-\frac{K}{2}r^3$$

```mermaid
flowchart TD
    A["Distribusi fase kontinu"] --> B["Ansatz Fourier OA"] --> C["Integrasi untuk distribusi Lorentzian"] --> D["ODE berdimensi rendah untuk parameter orde"]
```

Saat $K<2\gamma$, $r=0$ stabil; saat $K>2\gamma$, muncul titik tetap stabil $r^*=\sqrt{1-2\gamma/K}$.

---

## 7. Keadaan chimera: koherensi dan incoherence berdampingan

```mermaid
flowchart LR
    A["Osilator identik dan kopling nonlokal"] --> B["Pecahnya simetri spasial"]
    B --> C["Wilayah koheren"]
    B --> D["Wilayah incoherent"]
```

Pada 2002, <strong>Yoshiki Kuramoto dan Dorjsuren Battogtokh</strong> mengkaji keadaan chimera pada jaringan osilator identik dengan kopling nonlokal yang sesuai. Daerah koheren dan incoherent dapat berdampingan. Daerah incoherent tidak selalu kacau; perilakunya bergantung pada kopling dan parameter sistem.

Keadaan ini menantang dugaan bahwa unit identik dalam jaringan simetris harus berperilaku sama. Keadaan chimera telah dipelajari pada sistem optik, kimia, dan mekanik. Keadaan ini juga diusulkan sebagai salah satu model untuk aspek tidur unihemisferik, tetapi model chimera saja tidak membuktikan mekanisme biologis tersebut.

Selain itu, pada tahun 2002, <strong>Kuramoto dan Shima</strong> menemukan <strong>keadaan chimera (Chimera States)</strong>: pada cincin osilator identik dengan kopling non-lokal, sebagian osilator bersinkronisasi secara sempurna sementara sebagian lainnya bergerak acak dan kacau (chaos). Penemuan ini menjelaskan fenomena tidur unihemisferik pada lumba-lumba dan burung migran.

---

## 8. Penerapan dalam teknik dan ilmu kehidupan

```mermaid
flowchart TD
    A["Model osilator terkopel"] --> B["Stabilitas jaringan listrik"]
    A --> C["Aktivitas jaringan saraf"]
    A --> D["Interaksi jembatan dan pejalan kaki"]
```

| Sektor | Sistem | Osilator Satuan | Media Kopling | Dampak jika Desinkronisasi |
|---|---|---|---|---|
| <strong>Jaringan Listrik</strong> | Smart Grid Antarwilayah | Generator Sinkron / Inverter | Saluran transmisi AC | Pemadaman massal (Blackout) |
| <strong>Neurosains</strong> | Jaringan saraf otak | Aktivitas neuron | Sinaps dan interaksi lainnya | Aktivitas sinkron abnormal pada kondisi tertentu |
| <strong>Kardiologi</strong> | Nodus sinoatrial | Sel pemacu jantung | Kopling elektrokimia | Gangguan irama dengan banyak kemungkinan penyebab |
| <strong>Teknik sipil</strong> | Jembatan pejalan kaki | Ritme langkah dan gerak jembatan | Respons timbal balik struktur | Goyangan yang mengganggu atau membesar |

### Jaringan listrik dan energi terbarukan berbasis inverter
Rotor generator konvensional memberi inersia pada keseimbangan daya. Sumber surya dan angin berbasis inverter memiliki kontrol yang berbeda, sehingga peningkatan penetrasinya mengubah persoalan stabilitas jaringan. Model sederhana untuk sudut rotor $\theta_i$ adalah persamaan ayun:

$$M_i\frac{d^2\theta_i}{dt^2}+D_i\frac{d\theta_i}{dt}=P_i-\sum_{j=1}^{N}K_{ij}\sin(\theta_i-\theta_j)$$

Besaran ini mewakili inersia, redaman, daya bersih, dan kopling jaringan secara sederhana; persamaan tersebut bukan gambaran lengkap setiap jaringan nyata. Kontrol seperti mesin sinkron virtual dapat meniru sebagian respons generator, tetapi tidak menjamin stabilitas dengan sendirinya.

### Aktivitas saraf dan stimulasi otak dalam
Sinkronisasi adalah bagian normal dari beberapa proses otak dan tidak selalu bersifat patologis. Pada penyakit Parkinson, aktivitas pita beta dalam jaringan ganglia basal dikaji terkait gejala motorik. Stimulasi otak dalam (DBS) memberikan sinyal listrik ke target tertentu. Protokol seperti coordinated reset diteliti untuk mengubah aktivitas jaringan abnormal; penggunaan dan hasil klinis bergantung pada pasien serta protokol.

## Kesimpulan

Model Kuramoto memperlihatkan keindahan mendalam dari keteraturan spontan di alam semesta: tanpa otoritas terpusat, interaksi timbal balik sederhana mampu melahirkan harmoni waktu yang luar biasa agung.

## Referensi pilihan

- Kuramoto, Y. (1975). *Self-entrainment of a population of coupled non-linear oscillators*. [https://doi.org/10.1007/BFb0013365](https://doi.org/10.1007/BFb0013365)
- Ott, E. & Antonsen, T. M. (2008). *Low dimensional behavior of large systems of globally coupled oscillators*. [https://arxiv.org/abs/0806.0004](https://arxiv.org/abs/0806.0004)
- Kuramoto, Y. & Battogtokh, D. (2002). *Coexistence of coherence and incoherence in nonlocally coupled phase oscillators*. [https://arxiv.org/abs/cond-mat/0210694](https://arxiv.org/abs/cond-mat/0210694)

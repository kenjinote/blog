---
title: 'Deepfake dan Literasi Informasi: Metode Deteksi dan Batasannya'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: 'Pengantar media sintetis, riset deteksi frekuensi dan rPPG, batasan forensik digital, serta peran informasi asal-usul C2PA.'
---

# Pendahuluan: Era di Mana Batas Antara Realitas dan Fiksi Memudar

AI generatif kini banyak digunakan untuk membuat dan menyunting teks, audio, gambar, serta video. Teknologi ini mendukung karya kreatif, tetapi penyalahgunaannya juga membawa risiko, seperti media sintetis yang menyamar sebagai seseorang atau disangka sebagai peristiwa nyata. Artikel ini membahas teknologi di balik deepfake, termasuk media sintetis dan manipulasi, serta metode deteksi dan keterbatasannya.

Contoh penyalahgunaan meliputi pidato yang meniru seseorang, penipuan yang menyamar sebagai pimpinan perusahaan, serta gambar atau video seksual tanpa persetujuan. Dampaknya, seperti penyebaran informasi palsu, berbeda menurut kasus dan konteks; jangan berasumsi bahwa media sintetis saja menyebabkan hasil politik atau sosial tertentu.

Gambar atau video yang tampak nyata saja tidak membuktikan asal-usul maupun kebenaran klaimnya. Artikel ini mengulas cara media sintetis dibuat, metode forensik digital yang sedang diteliti beserta batasannya, dan peran informasi asal-usul seperti C2PA, disertai contoh rumus dan kode. Hasil detektor juga tidak dapat sendirian memastikan keaslian media.

---

# 1. Mekanisme AI Generatif yang Mendukung Deepfake

Untuk memahami Deepfake, pertama-tama kita harus mengetahui mekanisme AI Generatif yang menjadi fondasinya. Saat ini, dua arsitektur representatif yang digunakan untuk menghasilkan gambar dan video definisi tinggi adalah "GAN (Generative Adversarial Networks)" dan "Diffusion Models (Model Difusi)".

## 1.1 Generative Adversarial Networks (GAN)

Diusulkan oleh Ian Goodfellow dan rekan-rekannya pada tahun 2014, GAN menjadi pemicu teknologi Deepfake. GAN menggunakan dua jaringan saraf yang masing-masing berperan layaknya "pemalsu" dan "polisi", saling bersaing (pembelajaran adversarial) untuk menghasilkan data yang sangat realistis.

- **Generator ($G$)**: Menerima gangguan acak (variabel laten $z$) sebagai input dan menghasilkan data (seperti gambar) yang terlihat persis seperti aslinya.
- **Diskriminator (Discriminator, $D$)**: Menentukan apakah data yang dimasukkan adalah "Asli (Real)" yang berasal dari dataset nyata, atau "Palsu (Fake)" yang dibuat oleh generator.

Kedua jaringan ini melanjutkan pembelajaran dengan mengoptimalkan fungsi kerugian (loss function) yang diformulasikan sebagai permainan minimax berikut:

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

Di sini, $x$ adalah data nyata dan $z$ adalah variabel laten (noise). Diskriminator $D$ memaksimalkan objektif, sedangkan generator $G$ mencoba meminimalkannya untuk mengecoh diskriminator. Persamaan ini menjelaskan tujuan pelatihan; persamaan ini tidak menjamin konvergensi ke ekuilibrium Nash ataupun bahwa hasil generasi akan selalu tak dapat dibedakan dari data nyata.

```mermaid
flowchart LR
    Z["Vektor Laten (Latent Vector Z)"] --> G["Generator (Generator)"]
    G --> F["Gambar Palsu (Fake Image)"]
    R["Gambar Asli (Real Image)"] --> D["Diskriminator (Discriminator)"]
    F --> D
    D --> O["Penilaian Kebenaran (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 Model Difusi (Diffusion Models)

Dalam beberapa tahun terakhir, model difusi banyak digunakan untuk menghasilkan gambar dan diterapkan pada sistem seperti Midjourney dan Stable Diffusion. Kinerjanya bergantung pada model dan tugasnya. Model ini mencakup proses maju yang secara bertahap menambahkan derau ke data dan proses balik yang menghasilkan data dari derau.

Dalam **Proses difusi maju (Forward Process)**, gaussian noise ditambahkan ke gambar bersih $x_0$ pada setiap langkah waktu $t$. Proses ini direpresentasikan sebagai [rantai Markov](/id/p/markov-chain/) dengan persamaan berikut:


Untuk latar belakang konsep ini, lihat [derau Gaussian](https://kenji.blog/id/p/gauss/), [rantai Markov](https://kenji.blog/id/p/markov-chain/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

Di sini, $\beta_t$ adalah parameter jadwal yang mengontrol varians noise. Setelah melalui langkah $T$ yang cukup, $x_T$ menjadi noise acak yang sempurna.

Dalam **Proses difusi mundur (Reverse Process)**, jaringan saraf (biasanya arsitektur U-Net) dilatih untuk memprediksi noise dari gambar bernoise $x_t$ dan memulihkan langkah sebelumnya, yaitu $x_{t-1}$. Dengan menggabungkan proses ini bersama pengondisian (seperti prompt teks), kita bisa menghasilkan gambar acak dari nol (noise).

---

# 2. Forensik Digital: Petunjuk pada Media Sintetis dan Manipulasi

Riset deteksi media sintetis dan manipulasi menelaah petunjuk seperti statistik piksel, komponen frekuensi, konsistensi temporal, serta sinkronisasi audio dan video. Tidak ada satu artefak yang pasti muncul pada setiap konten hasil generasi. Kinerja deteksi bergantung pada generator, data pelatihan, kompresi, penyuntingan, dan kondisi lainnya; kinerja dapat menurun pada metode yang belum dikenal atau media di dunia nyata. NIST menyebut generalisasi ke generator yang belum dikenal dan ketahanan terhadap pemrosesan lanjutan sebagai tantangan.

## 2.1 Analisis Domain Frekuensi dan DCT (Discrete Cosine Transform)

Analisis frekuensi adalah salah satu kelompok metode yang diteliti untuk mendeteksi gambar hasil generasi atau manipulasi. Beberapa metode generasi atau langkah pemrosesan dapat menghasilkan pola frekuensi, tetapi polanya berubah menurut model dan pemrosesan berikutnya, serta tidak sama pada semua GAN atau model difusi. Gambar alami juga mengandung komponen frekuensi tinggi.

**Discrete Cosine Transform (DCT)** sering digunakan untuk mendeteksi hal tersebut. DCT merepresentasikan gambar sebagai penjumlahan gelombang kosinus dengan frekuensi berbeda-beda. Rumus matematika untuk DCT 2D adalah sebagai berikut:

(Faktor normalisasi tidak ditampilkan di sini.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

Pada beberapa kumpulan data, statistik frekuensi gambar sintetis dan alami berbeda, tetapi polanya bergantung pada data dan dapat berubah akibat kompresi atau perubahan ukuran. Kode Python berikut menghitung jumlah nilai absolut koefisien frekuensi tinggi (fitur L1). Kode ini bukan detektor, dan nilainya tidak dapat dibandingkan langsung jika ukuran atau prapemrosesan gambar berbeda.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # Memuat gambar dan mengonversi ke grayscale
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # Menerapkan 2D Discrete Cosine Transform (DCT)
    # Terapkan DCT 1D pada baris terlebih dahulu, kemudian DCT 1D pada kolom
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # Mengekstrak komponen frekuensi tinggi (menyembunyikan/mask komponen frekuensi rendah di kiri atas menjadi nol)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # Masker 10% baris dan kolom di kiri atas (sekitar 1% luas gambar)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # Jumlahkan nilai absolut koefisien frekuensi tinggi (fitur L1)
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

Ketidakwajaran dalam domain frekuensi ini muncul karena meskipun AI dapat mempelajari "konsistensi lokal tingkat piksel", AI sangat sulit untuk sepenuhnya meniru "karakteristik frekuensi global dari gambar secara keseluruhan".

---

# 3. Sinyal biologis dalam video: potensi dan batasan rPPG

Selain teknologi deteksi untuk gambar (gambar diam), pendekatan revolusioner lainnya untuk deteksi Deepfake dalam video adalah **ekstraksi sinyal biologis (Biological Signals)**.

Perubahan volume darah pada setiap denyut jantung menyebabkan sedikit perubahan pada cahaya yang dipantulkan kulit. rPPG adalah bidang riset yang memperkirakan sinyal ini tanpa kontak dari video kamera. Pencahayaan, gerakan kepala, karakteristik kamera, kompresi, dan warna kulit dapat memengaruhi perkiraan; satu kanal warna saja tidak selalu menghasilkan sinyal denyut yang stabil.

Model rPPG dasar yang berbasis pada penyerapan dan pemantulan cahaya direpresentasikan berdasarkan hukum Beer-Lambert sebagai berikut:

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

Di sini, $I(t)$ adalah intensitas cahaya yang diamati oleh kamera, $I_0(t)$ adalah intensitas sumber cahaya, $\mu_{dc}$ adalah koefisien penyerapan cahaya statis jaringan, $\mu_{ac}(t)$ adalah koefisien penyerapan cahaya dinamis akibat fluktuasi aliran darah (detak jantung), dan $d$ adalah panjang jalur optik.

Sinyal denyut wajah tidak selalu dipertahankan sebagai sinyal biologis yang konsisten dalam video; hasilnya berbeda menurut metode manipulasi dan kondisi video. Sinyal rPPG yang lemah saja tidak membuktikan bahwa video itu palsu. Riset juga menunjukkan serangan yang mengganggu perkiraan denyut melalui perubahan digital berkala pada video atau pencahayaan berkala, sehingga evaluasi perlu mempertimbangkan pencahayaan, gerakan, kompresi, dan kondisi lainnya.

```mermaid
flowchart LR
    V["Video Input (Video Stream)"] --> F["Deteksi & Pelacakan Wajah (Face Tracking)"]
    F --> R["Ekstraksi Area yang Difokuskan (ROI Extraction)"]
    R --> S["Pengumpulan Spasial (Spatial Pooling)"]
    S --> B["Filter Bandpass (Bandpass Filter)"]
    B --> H["Ekstraksi Sinyal Detak Jantung (Heartbeat Signal)"]
    H --> A["Penilaian pendukung bersama bukti lain"]
```

Contoh berikut membuat deret waktu warna sederhana dari video. Contoh ini tidak mencakup pelacakan ROI wajah, koreksi pencahayaan, atau pembacaan laju bingkai kamera yang sebenarnya; contoh ini tidak sesuai untuk penggunaan medis atau klasifikasi media sebagai asli atau palsu.

```python
import cv2
import numpy as np
from scipy import signal

def extract_rppg_signal(video_path):
    cap = cv2.VideoCapture(video_path)
    green_signals = []
    
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
            
        # 1. Deteksi wajah dan ekstraksi ROI (Region of Interest: misalnya dahi atau pipi)
        # roi = detect_face_and_extract_roi(frame)
        # Di sini, untuk penyederhanaan, kita anggap bagian tengah keseluruhan frame sebagai ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# Urutan default OpenCV adalah BGR; indeks 1 memilih kanal hijau
# Beberapa metode rPPG menggunakan kanal hijau; kualitas sinyal bergantung pada kondisi perekaman
        g_channel = roi[:, :, 1]
        
        # 3. Pengumpulan spasial (Menghitung nilai rata-rata)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. Menghilangkan noise menggunakan Filter Bandpass
    # Mengekstrak pita frekuensi detak jantung manusia (contoh: 0.7Hz~2.5Hz = 42~150 bpm)
    fps = 30.0 # Anggap framerate adalah ini
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# Apabila spektrum frekuensi filtered_signal yang diekstrak dianalisis dan
# tidak ada puncak yang jelas (detak jantung), maka kemungkinan besar itu adalah deepfake.
```

---

# 4. Kejar-kejaran Tanpa Henti: Pembelajaran Adversarial dan Teknik Penghindaran

Analisis frekuensi dan rPPG adalah teknik penelitian, bukan detektor universal. Kinerjanya dapat berubah menurut metode generasi, dan pemrosesan biasa seperti kompresi atau penyuntingan dapat melemahkan petunjuk. Penyerang juga dapat mencoba pemrosesan yang dirancang untuk menghindari detektor; karena itu, evaluasi perlu mencakup generator yang belum dikenal dan kondisi nyata.

Riset telah mengkaji serangan yang melemahkan fitur yang digunakan detektor atau menambahkan sinyal lain. Namun, memasukkan detektor tertentu sebagai diskriminator GAN bukan cara umum untuk menghindari deteksi. Keberhasilan serangan bergantung pada model, data, dan detektor yang menjadi sasaran.

Sebagai contoh, Speth dan rekan-rekannya melaporkan eksperimen yang mengecoh estimasi rPPG dengan gangguan digital berkala pada video wajah atau pencahayaan LED berkala. Hasil tersebut menunjukkan serangan dalam kondisi tertentu; hasil ini tidak membuktikan semua metode rPPG dapat dikelabui dengan cara yang sama.

Hasil deteksi bergantung pada media dan kondisi evaluasi. Deteksi pasif dapat memberi petunjuk yang berguna, tetapi satu skor tidak boleh dianggap sebagai bukti konklusif; gabungkan dengan pemeriksaan asal-usul dan bukti independen lainnya.

---

# 5. Informasi Asal-usul dan Kerangka C2PA

C2PA (Coalition for Content Provenance and Authenticity) menerbitkan spesifikasi terbuka untuk mencatat dan memverifikasi asal-usul media. C2PA berbeda dari deteksi pasif: C2PA menangani informasi bertanda tangan tentang asal-usul dan penyuntingan aset. Informasi asal-usul saja tidak membuktikan bahwa isi media itu benar.

Menurut spesifikasi C2PA, pernyataan tentang asal-usul atau perubahan aset dapat dihimpun dalam manifest lalu diikat ke aset dengan hash dan tanda tangan digital. Informasi yang disertakan bergantung pada implementasi dan pernyataan yang diberikan; identitas asli pembuat atau riwayat lengkap tidak selalu dicantumkan. Tanda tangan membantu memeriksa integritas catatan dan ikatannya dengan aset, tetapi tidak menjamin bahwa pernyataan di dalamnya benar.

## 5.1 Mekanisme C2PA

Untuk latar belakang, baca pengantar tentang [kriptografi kunci publik dan tanda tangan digital](https://kenji.blog/id/p/modern-cryptography-public-key-hash-signature/).

C2PA menggunakan tanda tangan digital dan hash konten untuk mengikat informasi asal-usul ke aset.

1. **Pembuatan manifest**: Kamera atau perangkat lunak yang kompatibel mencatat pernyataan yang diberikan tentang asal-usul atau penyuntingan ke dalam manifest C2PA. Kolom yang dicatat berbeda menurut alat dan alur kerja.
2. **Tanda tangan kriptografis**: Hash dan [tanda tangan digital](https://kenji.blog/id/p/modern-cryptography-public-key-hash-signature/) memungkinkan alat verifikasi memeriksa ikatan antara manifest dan aset.
3. **Penyimpanan dan rujukan**: Manifest biasanya disematkan dalam aset, tetapi bergantung pada format atau layanan, manifest dapat disimpan atau dirujuk di tempat lain. Metadata juga dapat dihapus.

Alat verifikasi dapat memeriksa manifest yang tersedia dan ikatan kriptografisnya dengan aset, lalu melaporkan apakah tanda tangan atau catatan berubah sejak dibuat. Data C2PA bersifat opsional; data ini dapat dihapus atau tidak diperbarui saat aset disunting dengan alat yang tidak kompatibel. Tanda tangan yang valid tidak membuktikan bahwa pernyataan dalam manifest benar.

```mermaid
flowchart TD
    C["Kreator / Kamera (Creator/Camera)"] --> M["Pembuatan Metadata (Manifest Generation)"]
    M --> S["Tanda Tangan dan Binding (Cryptographic Signature)"]
    S --> A["Aset (Asset with C2PA Manifest)"]
    A --> P["Platform (Social Media Platform)"]
    P --> V["Proses Validasi (Validation Process)"]
    V --> U["Tampilan di Layar Pengguna (Content Credentials UI)"]
```

## 5.2 Memeriksa Content Credentials

Aplikasi dan alat verifikasi yang mendukung C2PA dapat menampilkan status tanda tangan dan asal-usul yang tercatat. Tampilan berbeda menurut layanan; tidak ada lencana universal pada setiap unggahan media sosial atau gambar. Ketiadaan Content Credentials bukan bukti bahwa gambar itu palsu. Informasi asal-usul bersifat opsional; jika metadata dihapus, mekanisme kredensial yang tahan lama terkadang dapat membantu menemukan kembali catatan terkait.

C2PA tidak otomatis mengesahkan sesuatu sebagai “asli”. C2PA menyediakan informasi untuk menilai tanda tangan, penanda tangan catatan, dan asal-usul yang tercatat. Informasi asal-usul saja tidak dapat memastikan apa yang ditampilkan gambar, apakah keterangannya akurat, atau apakah konteks perekamannya benar.

---

# 6. Literasi Informasi Generasi Berikutnya: Apa yang Bisa Kita Lakukan

Penanganan teknis (seperti detektor Deepfake atau pembuktian asal-usul seperti C2PA) pada akhirnya hanyalah infrastruktur untuk melindungi masyarakat. Pihak yang pada akhirnya meninjau dan menilai apakah akan mengkonsumsi lalu menyebarkan informasi tersebut adalah otak kita sebagai manusia.

Di era AI, "literasi informasi" generasi selanjutnya melibatkan sikap-sikap berikut:

1. **Hindari Penyebaran Reflektif (Stop and Think)**
   Justru ketika dihadapkan pada video yang mengejutkan atau konten yang membakar amarah (informasi yang mengaduk-aduk emosi), berhentilah sejenak, dan tahan keinginan untuk memposting ulang atau membagikan (share). Tujuan utama pembuat Deepfake adalah meretas emosi manusia demi membuat informasinya viral.
2. **Verifikasi Asal-usul Informasi (Verify the Source)**
   Apakah informasi diterbitkan oleh organisasi berita yang tepercaya? Jika informasi asal-usul tersedia, periksa siapa mencatat apa dan apakah tanda tangannya dapat diverifikasi, lalu bandingkan dengan sumber independen yang tepercaya. Jangan menilai keaslian hanya dari ketiadaan data asal-usul.
3. **Sikap Skeptis yang Sehat Bahwa "Semuanya Mungkin Saja Palsu" (Healthy Skepticism)**
   Audio, video, dan teks dapat disunting atau disintesis, tetapi jangan berasumsi semuanya mudah dipalsukan; periksa bukti dan sumber untuk setiap klaim.

# Penutup

Seiring meluasnya penggunaan AI generatif, risiko media sintetis dan media yang dimanipulasi juga perlu ditangani.

Riset analisis frekuensi dan rPPG menelaah petunjuk dalam kondisi tertentu, sedangkan C2PA memberikan informasi untuk memverifikasi asal-usul media. Tidak satu pun metode ini menjamin kebenaran dengan sendirinya. Gabungkan informasi sumber, catatan, pelaporan independen, dan sumber primer, serta bedakan fakta yang telah dikonfirmasi dari hal yang masih belum pasti.

Tepat karena kita berada pada era di mana batas antara realitas dan fiksi memudar, "kehendak" manusia untuk mengenali kebenaran menjadi jauh lebih penting dari sebelumnya.

---

## Referensi

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).

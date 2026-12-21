---
title: "Bisakah Kita Percaya dengan Alasan Benar dan Menebak Fakta Tanpa Benar-benar 'Tahu'?：Masalah Gettier dan Hakikat Pengetahuan"
slug: "gettier-problem-epistemology-justified-true-belief-epistemic-luck"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags: ["Filsafat", "Epistemologi", "Masalah Gettier", "Keyakinan Benar Terjustifikasi", "Keberuntungan Epistemik", "Filsafat Kontemporer", "Epistemologi AI"]
categories: ["Filsafat"]
description: "Bagaimana mungkin suatu keyakinan beralasan dan benar, tetapi tetap bukan pengetahuan? Pada 1963, Edmund Gettier mempertanyakan kecukupan analisis keyakinan benar yang terjustifikasi (JTB) dalam makalah tiga halaman. Dari teori kausal Goldman hingga halusinasi AI."
---

## Pendahuluan: Makalah Tiga Halaman yang Menguji Analisis Pengetahuan

Dalam keseharian, kita menggunakan kata "tahu" dengan keyakinan penuh:
- "Saya tahu di luar sedang hujan" (karena melihat tetesan air di jendela);
- "Saya tahu Bumi mengitari Matahari" (karena bukti sains astronomi);
- "Saya tahu $2 + 2 = 4$" (karena hukum aritmetika).

Namun, secara filosofis: <strong>apa arti sebenarnya ketika seseorang dikatakan 'mengetahui' sesuatu? Apa syarat mutlak dari pengetahuan?</strong>

Dalam *Theaetetus*, Plato menguji gagasan bahwa pengetahuan adalah penilaian benar yang disertai penjelasan (logos); *Meno* membahas bagaimana pendapat benar dapat menjadi pengetahuan yang mantap ketika “diikat” oleh penjelasan. Ini pendahulu penting, tetapi bukan rumusan JTB modern yang diterima selama 2.300 tahun. Analisis JTB dirumuskan dalam perdebatan pertengahan abad ke-20 tentang syarat perlu dan cukup bagi pengetahuan; pada 1963, Gettier menggugat kecukupannya.
Subjek $S$ tahu bahwa $P$ jika dan hanya jika:
1. <strong>Keyakinan (Belief)</strong>: $S$ percaya bahwa $P$;
2. <strong>Kebenaran (Truth)</strong>: $P$ benar secara objektif;
3. <strong>Justifikasi (Justification)</strong>: $S$ memiliki bukti rasional yang memadai untuk meyakini $P$.

```mermaid
flowchart TD
    subgraph JTB ["Definisi Pengetahuan Tradisional (JTB)"]
        direction LR
        J["Justifikasi (J)<br/>Bukti rasional memadai"] --- T["Kebenaran (T)<br/>Sesuai realitas objektif"]
        T --- B["Keyakinan (B)<br/>Persetujuan mental subjek"]
    end
    JTB ==>|Irisan ketiganya| K["Pengetahuan (K)<br/>S tahu bahwa P"]
```

Analisis JTB menjadi pokok perdebatan pada pertengahan abad ke-20. Pada <strong>Juni 1963</strong>, seorang dosen muda bernama <strong>Edmund L. Gettier (1927–2021)</strong> menerbitkan makalah sepanjang <strong>hanya tiga halaman</strong> di jurnal *Analysis*: *«Is Justified True Belief Knowledge?»*. Gettier menyajikan contoh tandingan yang membuktikan bahwa ketiga syarat JTB dapat terpenuhi sempurna tanpa menghasilkan pengetahuan sejati!

---

## 1. Kasus Tandingan Orisinal Gettier

### Kasus 1: Smith, Jones, dan Sepuluh Koin
Smith dan Jones melamar pekerjaan yang sama. Direktur perusahaan memberi tahu Smith bahwa Jones yang akan diterima. Sepuluh menit sebelumnya, Smith telah menghitung sepuluh koin di saku Jones. Smith menyimpulkan secara logis:
> *(e) Orang yang akan mendapatkan pekerjaan memiliki sepuluh koin di sakunya.*

Namun tanpa sepengetahuan Smith, ia sendiri—bukan Jones—yang mendapat pekerjaan itu. Ia juga tidak menyadari bahwa sakunya sendiri berisi <strong>tepat sepuluh koin</strong>.
Pernyataan *(e)* bernilai benar, diyakini Smith, dan terjustifikasi penuh. Namun apakah Smith tahu? <strong>Tidak!</strong> Itu hanyalah kebetulan murni.

---

### Kasus 2: Ford dan Brown di Barcelona

Smith memiliki bukti kuat untuk mempercayai $(f)$, yaitu Jones memiliki mobil Ford: sejauh yang Smith ingat, Jones selalu memiliki mobil Ford dan baru saja menawarkan tumpangan kepadanya dengan mengendarai Ford. Namun, Smith tidak tahu di mana temannya, Brown, berada. Berdasarkan keyakinannya yang terjustifikasi pada $(f)$, Smith menyimpulkan:
> <strong>$(h)$ Jones memiliki mobil Ford, atau Brown berada di Barcelona.</strong>

Inferensi dari $(f)$ ke $(h)$ valid secara logis, sehingga keyakinan Smith pada $(h)$ terjustifikasi. Namun, mobil yang sedang dikendarai Jones bukan miliknya; mobil itu adalah mobil sewaan. Secara kebetulan, Brown memang berada di Barcelona, tanpa sepengetahuan Smith. Jadi, $(h)$ benar, dipercaya Smith, dan terjustifikasi. Meski demikian, Smith tidak mengetahui bahwa $(h)$ benar: kebenarannya bergantung pada lokasi Brown yang tidak diketahui Smith, bukan pada bukti Smith tentang kepemilikan mobil Jones.

---
## 2. Salah Satu Tafsir Berpengaruh: Keberuntungan Epistemik (Epistemic Luck)

Kasus klasik sepuluh koin sering dijelaskan sebagai perpaduan <strong>nasib buruk dan nasib baik</strong>:
1. <strong>Nasib buruk</strong>: premis dasar justifikasi ternyata salah (Jones tidak diterima);
2. <strong>Nasib baik penyeimbang</strong>: peristiwa kebetulan lain membuat kesimpulan menjadi benar (Smith punya sepuluh koin).
Menurut diagnosis ini, kebenaran keyakinan bergantung pada kebetulan dan terlepas dari dasar pembenarannya. Dalam beberapa pandangan, keberuntungan semacam ini mengancam pengetahuan, tetapi jenis keberuntungan yang tidak cocok dengan pengetahuan masih diperdebatkan.

---

## 3. Perburuan Syarat Keempat

- <strong>Tanpa Premis Palsu (No False Lemmas)</strong>: Mendapat tantangan dari kasus <strong>jam yang berhenti</strong> (melihat jam rusak 24 jam lalu tepat pada pukul 8:20).
- <strong>Teori Kausal Goldman</strong>: Batasnya tampak dalam eksperimen pikiran <strong>negeri lumbung palsu (Fake Barn Country)</strong>.
- <strong>Pelacakan Kebenaran Nozick (Truth-Tracking)</strong>: Menuntut kepekaan kontrafaktual: "jika $P$ salah, $S$ tidak akan percaya $P$".

---

### 3.4 Internalisme dan Eksternalisme

<strong>Internalisme</strong> dan <strong>eksternalisme</strong> adalah keluarga pandangan tentang faktor yang penting bagi justifikasi dan pengetahuan, bukan dua doktrin tunggal. Sebagian pandangan internalis mensyaratkan agar alasan atau bukti yang relevan bagi justifikasi dapat diakses oleh subjek melalui refleksi atau penalaran. Sebagian pandangan eksternalis mengizinkan faktor seperti keandalan proses pembentukan keyakinan ikut menentukan, meskipun subjek tidak sepenuhnya menyadarinya lewat refleksi. Perbedaan ini tidak muncul hanya karena masalah Gettier, dan masing-masing keluarga memiliki beragam versi. [Pengantar perbedaan internalisme dan eksternalisme](https://academic.oup.com/edited-volume/28233/chapter-abstract/213291819)

### 3.5 Pendekatan Knowledge First dari Timothy Williamson

Setelah perdebatan tanpa henti selama puluhan tahun, filsuf Oxford Timothy Williamson melalui bukunya *Knowledge and Its Limits* (2000) mengembangkan pendekatan Knowledge First: <strong>Knowledge First</strong>. Bagi Williamson, pengetahuan menjadi dasar penjelasan, bukan gabungan keyakinan, kebenaran, dan justifikasi. Mengetahui adalah keadaan mental faktif: yang diketahui hanya hal yang benar. Keyakinan dan justifikasi dijelaskan dengan bertolak dari pengetahuan, bukan sebaliknya. [Uraian Williamson tentang Knowledge First](https://academic.oup.com/book/12538/chapter-abstract/162294855)

### 3.6 Usulan Anti-Keberuntungan Duncan Pritchard

Duncan Pritchard membela pendekatan anti-keberuntungan yang menyatakan bahwa pengetahuan mensyaratkan <strong>keamanan (safety)</strong>. Secara garis besar, dalam kemungkinan-kemungkinan terdekat ketika seseorang membentuk keyakinan yang sama dengan cara serupa, keyakinan itu tidak mudah menjadi keliru. Ini berbeda dari syarat <strong>sensitivitas</strong> Nozick, yang menanyakan apakah orang tersebut tidak akan mempercayai $P$ jika $P$ ternyata salah.

Pritchard membela keamanan sebagai syarat yang <strong>perlu, tetapi tidak cukup</strong> bagi pengetahuan. Jadi, keamanan saja bukan definisi lengkap; penentuan kemungkinan mana yang dianggap “terdekat” juga masih diperdebatkan. Ini adalah satu usulan teoretis, bukan definisi pengetahuan yang disepakati semua pihak. [Pembelaan Pritchard atas pendekatan anti-keberuntungan yang moderat](https://www.cambridge.org/core/books/abs/sensitivity-principle-in-epistemology/in-defence-of-modest-antiluck-epistemology/4BADF2C07E0A6B97E41C6C64F4952466)

## 4. Epistemologi Kebajikan dan AI

- <strong>Model AAA Ernest Sosa</strong>: Pengetahuan ibarat memanah: harus tepat (Accurate), terampil (Adroit), dan pas (Apt) — keberhasilan harus berasal dari kebajikan intelektual sang agen, bukan dorongan angin kebetulan. Jika diterapkan pada keyakinan: Accurate berarti keyakinannya benar, Adroit berarti keyakinan itu menunjukkan kompetensi kognitif, dan Apt berarti keyakinan itu benar karena kompetensi tersebut. Sosa menyebut keyakinan apt sebagai animal knowledge dan membedakannya dari pengetahuan reflektif, yang juga menuntut subjek mengenali dan membela keaptan itu secara tepat. [tulisan Sosa](https://media.philosophy.ox.ac.uk/assets/pdf_file/0018/909/A_VIRTUE_EPISTEMOLOGY.pdf)
- <strong>Model Bahasa Besar (LLM)</strong>: Perbandingan dengan Gettier adalah analogi, bukan diagnosis umum atas semua model bahasa: jawaban yang benar saja tidak membuktikan bahwa sistem memiliki pengetahuan atau dasar jawabannya dapat diandalkan.

### Penjelasan Genealogis Edward Craig tentang Konsep Pengetahuan

Dalam *Knowledge and the State of Nature* (1990), Edward Craig menelaah kemungkinan fungsi sosial konsep pengetahuan, alih-alih langsung mencari syarat perlu dan cukup. Melalui eksperimen pikiran tentang keadaan alamiah yang hipotetis, ia mengkaji bagaimana orang mungkin bergantung pada orang lain untuk memperoleh informasi. Menurut hipotesisnya, konsep “mengetahui” membantu mengenali dan merekomendasikan <strong>pemberi informasi yang dapat diandalkan</strong>. Jawaban yang kebetulan benar tidak menjamin seseorang akan dapat diandalkan dalam kasus lain. Ini adalah penjelasan filosofis tentang kemungkinan fungsi konsep tersebut, bukan catatan sejarah yang terbukti tentang asal-usulnya. [Deskripsi buku dari OUP](https://academic.oup.com/book/2660)

## 5. Masalah Gettier di Era AI: Apakah Model Bahasa Bisa Mengetahui?

Membandingkan keluaran model bahasa dengan kasus Gettier adalah analogi, bukan kesimpulan tentang apakah model memiliki keyakinan, justifikasi, atau pengetahuan. Jawaban yang benar saja tidak membuktikan bahwa dasarnya dapat diandalkan.

Sejumlah eksperimen menunjukkan bahwa penjelasan rantai pemikiran dapat mengabaikan faktor yang memengaruhi jawaban atau merasionalisasikannya setelah itu; tingkat kesetiaannya berbeda menurut tugas dan kondisi ([Turpin dkk., 2023](https://arxiv.org/abs/2305.04388); [Lanham dkk., 2023](https://arxiv.org/abs/2307.13702)). Karena itu, sumber dan bukti perlu diperiksa, jawaban diuji saat pertanyaan diubah, dan penggunaan berisiko tinggi dilengkapi verifikasi independen serta pengawasan manusia. Temuan ini terbatas pada tugas dan model tertentu, dan tidak memutuskan apakah mesin dapat memiliki pengetahuan.

## Kesimpulan

Contoh tandingan Gettier menunjukkan bahwa keyakinan benar yang dibenarkan belum cukup untuk menjadi pengetahuan. Para filsuf masih memperdebatkan syarat tambahan apa yang diperlukan; belum ada satu jawaban yang diterima secara umum.

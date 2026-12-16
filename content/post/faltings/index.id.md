---
title: "Gerd Faltings dan Dugaan Mordell"
description: "Ulasan tentang karier Faltings, pembuktiannya atas Dugaan Mordell, serta kontribusinya pada geometri aritmetika dan teori Hodge p-adik."
slug: "faltings"
date: "2026-09-20T20:40:00+09:00"
image: "eyecatch-v2.png"
categories: ["mathematics", "biography"]
tags:
  - "Gerd Faltings"
  - "Teori Bilangan"
  - "Dugaan Mordell"
  - "Medali Fields"
  - "Geometri Aljabar"
  - "Teori Hodge p-adic"
---

## 1. Pendahuluan

Gerd Faltings adalah salah satu matematikawan terkemuka dalam geometri aritmetika. Buktinya atas Konjektur Mordell pada 1983 kini dikenal sebagai Teorema Faltings. Artikel ini mengulas perjalanan kariernya, gagasan utama di balik bukti tersebut, serta kontribusinya pada geometri Arakelov dan teori Hodge p-adik.

## 2. Kehidupan Awal dan Karier

Faltings lahir pada 1954 di Gelsenkirchen, Jerman. Ia belajar matematika di Universitas Münster mulai 1972. Setelah studinya terhenti sementara karena wajib militer, ia meraih gelar doktor dalam aljabar komutatif pada 1978 di bawah bimbingan Hans-Joachim Nastold. Ia kemudian menjalani satu tahun penelitian di Harvard, kembali ke Münster, dan menyelesaikan habilitasi pada 1981. Pada 1982 ia menjadi profesor penuh di Universitas Wuppertal. Lihat [biografi resmi Hadiah Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 3. Pembuktian Dugaan Mordell

Pada 1983, Faltings membuktikan Dugaan Mordell: kurva aljabar mulus dan proyektif ber-genus setidaknya 2 di atas suatu lapangan bilangan hanya memiliki sejumlah titik rasional yang berhingga.

Pernyataan dugaannya adalah sebagai berikut:

> Kurva aljabar yang mulus dan proyektif di atas lapangan bilangan $K$ dengan genus $g \ge 2$ hanya memiliki sejumlah titik rasional yang berhingga pada $K$.

Masalah ini menjadi pokok penting dalam geometri aritmetika karena menghubungkan geometri kurva dengan aritmetika titik-titik rasionalnya. Masalah ini tetap terbuka selama 61 tahun hingga dibuktikan Faltings pada 1983.

Pembuktian Faltings bertumpu pada perangkat geometri aljabar seperti teori skema dan kohomologi étale, yang dikembangkan melalui karya Grothendieck dan matematikawan lain. Ia juga menggunakan geometri Arakelov, yang sebelumnya dikembangkan oleh Suren Arakelov.

Makalah Faltings pada 1983 membuktikan beberapa hasil keterhinggaan untuk varietas abelian, termasuk teorema homomorfisme Tate. Jalur menuju Dugaan Mordell menggunakan teorema keterhinggaan Shafarevich dan reduksi Parshin. [makalah asli tahun 1983](https://link.springer.com/article/10.1007/BF01388432)
```mermaid
graph TD
    A["Makalah 1983"] --> B["Keterhinggaan Shafarevich (varietas abelian)"]
    A --> D["Teorema homomorfisme Tate"]
    B --> C["Keterhinggaan kurva (Torelli)"]
    C -->|"Reduksi Parshin"| E["Dugaan Mordell"]
    F["Geometri Arakelov"] --> B
```

Dalam notasi matematis, jika $C$ adalah kurva proyektif mulus di atas lapangan bilangan $K$ dan $g(C) \ge 2$, maka $C(K)$ berhingga.
$$ |C(K)| < \infty \quad \text{untuk } g(C) \ge 2 $$

Faltings menerima Medali Fields pada Kongres Internasional Matematikawan di Berkeley pada 1986.

Pada 2026, Akademi Sains dan Sastra Norwegia menganugerahkan Hadiah Abel kepada Faltings atas pengenalan perangkat yang kuat dalam geometri aritmetika dan penyelesaian konjektur Diophantine Mordell dan Lang yang telah lama terbuka. Lihat [pengumuman resmi Hadiah Abel](https://abelprize.no/article/2026/gerd-faltings-awarded-2026-abel-prize).

## 4. Geometri Arakelov dan Ketinggian Faltings

Geometri Arakelov, yang diperkenalkan Suren Arakelov pada 1970-an, memasukkan data analitik di tempat tak hingga ke dalam geometri di atas gelang bilangan bulat suatu lapangan bilangan. Dengan demikian, teori irisan dapat diterapkan pada objek aritmetika.

Faltings menerapkan geometri ini pada varietas abelian dan menggunakan invariant aritmetika yang kini disebut ketinggian Faltings dalam pembuktian hasil keterhinggaan. Hasil terkait tercantum dalam [makalah asli tahun 1983](https://link.springer.com/article/10.1007/BF01388432).

## 5. Kontribusi pada teori Hodge p-adik

Melanjutkan hasil sebelumnya dari Fontaine dan para peneliti lain, Faltings mengembangkan hasil perbandingan yang menghubungkan kohomologi étale p-adik dengan kohomologi de Rham. Dalam makalahnya pada 1988, ia menggunakan almost mathematics untuk membuktikan teorema perbandingan p-adik bagi varietas yang halus dan proper.

Untuk varietas halus dan proper $X$ di atas perluasan berhingga $K/\mathbb{Q}_p$, isomorfisme perbandingannya berbentuk

$$
H^i_{\mathrm{et}}(X_{\overline K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \cong H^i_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.
$$

Di sini $B_{\mathrm{dR}}$ adalah gelang periode p-adik, dan isomorfisme tersebut kompatibel dengan aksi Galois. Lihat [makalah Faltings tahun 1988](https://doi.org/10.1090/S0894-0347-1988-0924705-1) untuk teorema dan hipotesisnya.

Kerangka perbandingan dan gagasan almost mathematics ini memengaruhi perkembangan selanjutnya dalam geometri aritmetika, termasuk teori ruang perfectoid oleh Scholze.

## 6. Karier Selanjutnya dan Riset yang Berlanjut

Pada 1985 Faltings menjadi profesor di Universitas Princeton. Ia kembali ke Jerman pada 1994 dan bergabung dengan Institut Matematika Max Planck di Bonn; pada 1995 ia menjadi direkturnya. Sejak menjadi direktur emeritus pada 2023, ia tetap melanjutkan penelitiannya di bidang geometri aritmetika. Lihat [biografi resmi Hadiah Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 7. Kesimpulan

Faltings membuktikan Konjektur Mordell dan berkontribusi pada perkembangan geometri aritmetika serta teori Hodge p-adik. Hasilnya pada 1983 kini dikenal sebagai Teorema Faltings. Hadiah Abel 2026 mengakui kontribusinya pada geometri aritmetika dan penyelesaian konjektur Mordell serta Lang.

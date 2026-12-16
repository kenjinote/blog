---
title: "Pemrograman Dinamis dan Persamaan Bellman"
slug: dynamic-programming-bellman-equation
description: "Pengantar pemrograman dinamis, rekurensi knapsack 0-1, dan persamaan Bellman, dengan syarat kapasitas, transisi stokastik, serta perbedaan iterasi nilai dan Q-learning."
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## Gagasan pemrograman dinamis

Pemrograman dinamis (DP) adalah metode perancangan yang merepresentasikan masalah sebagai state dan submasalah, menyimpan nilai yang telah dihitung, lalu menggunakannya kembali. DP dapat lebih cepat daripada brute force, tetapi tidak otomatis efisien untuk setiap masalah. Waktu komputasi bergantung pada jumlah state, banyaknya transisi per state, dan besaran nilai masukan.

Substruktur optimal dan submasalah yang tumpang tindih sering menjadi petunjuk bahwa DP dapat membantu; keduanya bukan daftar syarat mutlak untuk semua formulasi DP. Rekursi Fibonacci naif membutuhkan waktu eksponensial, sedangkan memoization atau iterasi menghitungnya dalam $O(n)$.

## Sejarah dan nama

Richard Bellman meneliti masalah keputusan bertahap dan mengembangkan pemrograman dinamis pada awal 1950-an. Dalam autobiografinya yang terbit kemudian, ia mengenang pemilihan nama itu di lingkungan yang tidak mendukung penelitian matematika. Ini adalah kisah berdasarkan ingatannya, bukan bukti independen atas setiap detail. “Programming” di sini berarti perencanaan atau optimasi, bukan menulis kode.

## Memoisasi dan tabulasi

Memoisasi top-down mulai dari state yang diminta, menelusuri dependensinya secara rekursif, dan menyimpan setiap hasil. Cara ini dapat menghindari penghitungan state yang tidak terjangkau, tetapi kedalaman rekursi dan ukuran cache tetap perlu diperhatikan.

Tabulasi bottom-up mengisi tabel setelah menghitung dependensi terlebih dahulu. Cara ini menghindari pemanggilan rekursif dan memperjelas state yang diperlukan. Memori kadang dapat dikurangi jika tiap langkah hanya memerlukan sedikit nilai sebelumnya, tetapi tabel mungkin perlu dipertahankan untuk merekonstruksi jalur atau pilihan.

## Contoh: knapsack 0–1

Diberikan barang dengan bobot $w_i$ dan nilai $v_i$. Maksimalkan nilai total tanpa melampaui kapasitas $W$; setiap barang hanya boleh dipilih paling banyak sekali. Anggap kapasitas bilangan bulat dan definisikan $D_i(c)$ sebagai nilai terbaik dari $i$ barang pertama dengan kapasitas paling banyak $c$. Kasus dasar adalah $D_0(c)=0$.

Jika barang $i$ tidak muat, barang itu tidak dapat dipilih. Jika muat, bandingkan pilihan untuk melewatkannya atau mengambilnya:

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

Syarat ini mencegah akses ke kapasitas negatif dan pemakaian ulang barang yang sama. Mengisi seluruh tabel memerlukan waktu dan ruang $O(nW)$. Karena waktu bergantung pada nilai numerik $W$, bukan hanya jumlah bitnya, kompleksitas ini pseudo-polinomial, bukan polinomial terhadap panjang masukan.

## Persamaan Bellman

Persamaan Bellman memisahkan nilai optimal menjadi imbalan langsung dan nilai optimal state berikutnya. Untuk masalah horizon tak hingga dengan diskonto dan transisi deterministik $f(s,a)$, dengan asumsi keterbatasan yang sesuai, salah satu bentuknya:

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ adalah himpunan tindakan yang tersedia pada state $s$, $r$ imbalan langsung, dan $\gamma$ faktor diskonto imbalan mendatang. Masalah horizon terbatas dan state terminal juga memerlukan nilai batas eksplisit, sering kali dengan indeks waktu.

Dalam Markov decision process (MDP) dengan transisi stokastik, ambil ekspektasi atas state berikutnya:

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

Persamaan ekspektasi Bellman untuk kebijakan tetap $\pi$ mengambil ekspektasi atas tindakan menurut $\pi(a\mid s)$, bukan nilai maksimum. Kedua persamaan menjawab pertanyaan yang berbeda.

## Iterasi nilai dan Q-learning

Untuk MDP diskonto berhingga dengan model yang diketahui, iterasi nilai berulang kali menerapkan operator optimalitas Bellman. Q-learning adalah metode tanpa model yang memperbarui nilai tindakan dari transisi teramati $(s,a,r,s')$ tanpa mengetahui model transisi secara eksplisit. Salah satu pembaruan yang umum:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

Keduanya berhubungan dengan optimalitas Bellman, tetapi bukan perhitungan yang sama. Konvergensi bergantung pada syarat seperti eksplorasi yang memadai dan jadwal laju belajar; masalah praktis besar mungkin membutuhkan aproksimasi fungsi serta teknik lain.

## Ringkasan

DP mendefinisikan state, kasus dasar, dan transisi, lalu menggunakan kembali submasalah yang diperlukan. Persamaan Bellman menyatakan keputusan berurutan secara rekursif melalui fungsi nilai. Formulasi harus menjelaskan himpunan tindakan, model transisi, horizon, imbalan, dan asumsi diskonto.

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)

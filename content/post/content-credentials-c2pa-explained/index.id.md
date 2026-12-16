---
slug: content-credentials-c2pa-explained
title: "Content Credentials dan C2PA: Membuktikan Asal Usul Gambar AI dengan Kriptografi"
description: "C2PA mencatat dan memungkinkan verifikasi klaim asal-usul, tetapi tidak dengan sendirinya menentukan apakah konten itu benar."
categories: ["technology", "security"]
tags: ["tech", "security", "c2pa", "ai"]
date: 2026-09-25T16:29:55+09:00
image: eyecatch.jpg
---

## 1. Latar Belakang Content Authenticity Initiative (CAI) dan C2PA

Dalam beberapa tahun terakhir, teknologi sintesis gambar, suara, dan video oleh AI generatif telah mencapai kemajuan pesat. Inovasi teknologi ini memberikan metode ekspresi baru bagi para kreator, tetapi di sisi lain juga memudahkan pembuatan deepfake yang sangat canggih, yang telah menjadi masalah sosial karena mengancam integritas ruang informasi. Dengan adanya kekhawatiran penyalahgunaan untuk penyebaran berita palsu, penipuan, dan manipulasi opini publik, mengamankan keandalan konten digital telah menjadi masalah yang mendesak.

Untuk mengatasi masalah ini, Adobe mendirikan "Content Authenticity Initiative (CAI)" pada tahun 2019. CAI berfokus pada kemudahan pencatatan dan verifikasi asal-usul, bukan memutuskan apakah suatu media "asli". Pada tahun 2021, Adobe, Arm, Intel, Microsoft, dan Truepic bersama-sama mendirikan "Coalition for Content Provenance and Authenticity (C2PA)" untuk mengembangkan spesifikasi teknis terbuka guna mencatat dan memverifikasi informasi asal-usul. CAI mendukung komunitas dan perangkat sumber terbuka; C2PA mengembangkan standar teknisnya.

## 2. Deteksi (Detection) vs Asal Usul (Provenance)

Dalam langkah-langkah melawan deepfake, pendekatan umumnya dibagi menjadi dua: "Deteksi" dan "Bukti Asal Usul".

**Deteksi (Detection)** adalah metode yang menggunakan teknologi analisis gambar dan model AI untuk menganalisis secara retrospektif apakah konten tersebut mengandung jejak manipulasi buatan (misalnya, batas piksel yang tidak alami, pantulan cahaya yang bertentangan dengan hukum fisika, dll.). Namun, evolusi teknologi generatif selalu melampaui teknologi deteksi, menciptakan situasi "kucing dan tikus", dan secara matematis dianggap sulit untuk 100% mendeteksi kepalsuan yang dihasilkan oleh algoritma yang tidak diketahui.

Di sisi lain, pendekatan **pencatatan dan verifikasi asal-usul** C2PA menandatangani secara kriptografis klaim dan riwayat pemrosesan yang terkait dengan konten agar perubahan berikutnya dapat diketahui. Tanda tangan membantu memeriksa integritas klaim yang dicatat dan kredensial penanda tangan; tanda tangan tidak membuktikan bahwa peristiwa yang digambarkan benar atau bahwa catatan itu lengkap. Dalam alur kerja umum, informasi ini dikaitkan dengan konten sebagai metadata yang dapat hilang. Beberapa implementasi menggabungkannya dengan tanda air; keduanya tidak selalu saling menggantikan.

## 3. Struktur Data C2PA: Manifest Store, Ingredients, Assertions

Dalam spesifikasi C2PA, informasi asal usul konten dienkapsulasi dalam struktur data yang disebut "Manifest". Jika terdapat beberapa riwayat pengeditan, ini akan dikumpulkan sebagai "Manifest Store".

- **Manifest Store**: Wadah untuk Manifest yang terkait dengan aset. Biasanya Manifest terakhir dianggap aktif. Manifest yang terkait dengan bahan (Ingredient) juga dapat dipertahankan.
- **Manifest**: Kumpulan informasi tentang satu acara pembuatan atau pengeditan.
- **Assertions**: Pernyataan individual tentang aset yang disertakan dalam Manifest. Contohnya informasi alat atau kamera, tindakan pengeditan, dan ikatan kriptografis dengan konten. Informasi yang dicatat bergantung pada generator dan alur kerja; kreator, lokasi, atau penanda hasil AI tidak selalu disertakan.
- **Ingredients**: Informasi asal usul materi (gambar induk, dll.) yang digunakan saat mengedit. Jika beberapa gambar digabungkan, masing-masing gambar dicatat di dalam Manifest sebagai Ingredient, membentuk pohon silsilah yang kompleks.

Manifest Store diserialisasi dalam format **JUMBF**, dan banyak Assertion standar diserialisasi sebagai CBOR sesuai spesifikasi. Beberapa Assertion menggunakan JSON atau JSON-LD. Jadi, tidak semua data asal-usul C2PA dideskripsikan dalam JSON-LD.

```mermaid
graph TD
    A["Original Photo (Manifest A)"] -- "Ingredient" --> C["Edited Image (Manifest C)"]
    B["AI Generated Element (Manifest B)"] -- "Ingredient" --> C
    C -- "Published" --> D["Final Content with Manifest Store"]
```

## 4. Pengikatan Kriptografis: Hash dan Deteksi Perubahan

Salah satu fitur penting C2PA adalah pengikatan kriptografis klaim dalam Manifest dengan suatu aset. Manifest standar mencakup ikatan kuat (hard binding) yang memeriksa data atau struktur aset sesuai format berkasnya. Fungsi hash digunakan untuk mendeteksi perubahan, bukan mencegah perubahan itu sendiri.

Ikatan kuat menghitung hash bagian aset yang relevan; Claim memuat referensi dan hash Assertion, lalu Claim Signature menandatangani Claim. Rincian validasi bergantung pada format berkas dan jenis Assertion. **Merkle Tree** bukan struktur universal yang diwajibkan untuk semua gambar atau Ingredient C2PA; misalnya, struktur ini digunakan oleh beberapa metode hash untuk media BMFF.

Jika data yang dicakup oleh ikatan atau pernyataan bertanda tangan diubah setelah penandatanganan, validasi ikatan atau tanda tangan akan gagal. Pemeriksaan ini membutuhkan validator yang mendukung C2PA; tampilan hasil dan penilaian kepercayaan juga bergantung pada implementasi serta konfigurasi validator.

## 5. Infrastruktur Kunci Publik (PKI) dan Tanda Tangan Digital

Selain menjamin konsistensi data melalui nilai hash, tanda tangan digital digunakan untuk membuktikan bahwa Manifest dibuat oleh "entitas tepercaya" (seperti perangkat lunak, perangkat kamera, layanan tanda tangan).

C2PA menggunakan **sertifikat X.509** sebagai kredensial penanda tangan. Algoritma yang didukung spesifikasi mencakup ECDSA, RSA-PSS, dan Ed25519; spesifikasi saat ini juga mencakup algoritma tanda tangan pascakuantum ML-DSA. Kredensial dan algoritma yang diterima bergantung pada versi spesifikasi dan kebijakan validator.

1. **Pembuatan tanda tangan**: Generator menandatangani Claim dengan kunci privat. Tanda tangan bukan enkripsi dan tidak menyembunyikan informasi.
2. **Kredensial**: Kredensial yang memuat kunci publik penanda tangan dikaitkan dengan tanda tangan. Jika menggunakan sertifikat X.509, rantai sertifikat dan informasi pencabutan juga dapat diperiksa.
3. **Verifikasi**: Validator memeriksa tanda tangan dan ikatan, lalu mengevaluasi penanda tangan berdasarkan jangkar kepercayaan dan kebijakan yang dikonfigurasikan. C2PA tidak mewajibkan satu Trust List universal atau satu kebijakan kepercayaan untuk semua validator.

Tanda tangan yang diterima dapat menunjukkan bahwa Claim ditandatangani dengan kunci yang cocok dengan suatu kredensial dan data yang dicakup tidak berubah sejak ditandatangani. Namun, tanda tangan itu tidak membuktikan secara matematis bahwa klaim tentang produk atau cara pengambilan gambar benar, ataupun bahwa adegan nyata direkam dengan setia.

## 6. Integrasi Perangkat Keras: Tanda Tangan Saat Pengambilan dan Perlindungan Kunci

Tidak hanya tanda tangan di tingkat perangkat lunak (seperti saat mengekspor pada perangkat lunak pengedit gambar), tetapi implementasi C2PA tingkat perangkat keras pada perangkat pemotretan yang menjadi "sumber" informasi juga sangat dipentingkan.

Beberapa alur pemotretan memungkinkan perangkat yang kompatibel menandatangani informasi asal-usul saat pengambilan gambar. Implementasi dapat menggunakan perangkat keras aman atau TEE untuk melindungi kunci, tetapi spesifikasi C2PA tidak mewajibkan arsitektur kamera atau metode perlindungan kunci tertentu.

Tanda tangan saat pengambilan gambar dapat memberikan klaim yang dapat diverifikasi tentang penanda tangan atau alur pemotretan. Dengan sendirinya, hal ini tidak menjamin bahwa adegan nyata direkam secara akurat atau bahwa gambar tidak diedit kemudian melalui jalur lain.

## 7. Metode Penyematan: JUMBF (JPEG Universal Metadata Box Format)

Bagaimana Manifest Store yang dihasilkan dan tanda tangan kriptografis disimpan di dalam file? C2PA menggunakan **JUMBF (ISO/IEC 19566-5)**, format kontainer yang distandardisasi, untuk mendukung beragam format file (JPEG, PNG, WebP, MP4, dll.).

JUMBF adalah standar yang mendefinisikan kotak metadata (Box) yang bersifat hierarkis dan dapat diperluas dalam data biner.
Sebagai contoh, pada JPEG, Manifest Store C2PA disematkan sebagai JUMBF dalam segmen penanda `APP11`. Perangkat lunak yang tidak mendukung C2PA mungkin tidak mengenali data ini; dampak pada tampilan gambar dan penyimpanan metadata bergantung pada implementasi perangkat lunak.

## 8. Adopsi Dunia Nyata dan Tantangan (Real-world Adoption)

Dukungan C2PA berkembang di alat kreasi, kamera, validator, dan layanan distribusi. Cakupan dukungan dan informasi yang terlihat oleh pengguna berbeda-beda menurut produk. Adanya data asal-usul dalam berkas dan penyajian penjelasan yang konsisten oleh platform kepada pembaca merupakan dua tantangan berbeda. Adopsi berubah dari waktu ke waktu; klaim tentang produk tertentu sebaiknya mencantumkan sumber resmi dan tanggal pemeriksaan.

Salah satu tantangannya adalah metadata dapat hilang saat gambar dikompresi ulang, formatnya dikonversi, atau diproses untuk privasi sehingga informasi asal-usul tidak lagi tersedia dari berkas. Pemrosesan berbeda-beda menurut layanan, jadi metadata tidak selalu dihapus. C2PA mencakup soft binding untuk mencari versi turunan dan mekanisme rujukan ke data asal-usul eksternal, tetapi tidak menjamin asal-usul awal selalu dapat dipulihkan.

## 9. Kerentanan dan Langkah Mitigasi (Vulnerabilities and Mitigations)

Meskipun C2PA kuat sebagai teknologi kriptografi, beberapa vektor serangan dapat diasumsikan untuk sistem secara keseluruhan.

1. **Analog Hole**: Tindakan menampilkan gambar yang dipotret dengan kamera yang mendukung C2PA di monitor, kemudian memotretnya kembali dengan kamera lain. Atau, mengambil tangkapan layar (screenshot) dari gambar yang memiliki tanda tangan C2PA. Hal ini akan memutus riwayat asal usul.
   * **Mitigasi**: Beberapa rancangan menggabungkan tanda air dengan soft binding. Cara ini dapat membantu menemukan informasi asal-usul yang mungkin cocok, tetapi tidak menjamin kecocokan yang tepat atau pemulihan catatan awal. Tanda air juga dapat hilang saat disalin atau dikonversi, atau terdeteksi secara keliru.
2. **Kompromi Sertifikat**: Jika kunci privat yang digunakan untuk tanda tangan bocor, entitas jahat dapat berpura-pura menggunakan alat yang sah untuk melampirkan informasi asal usul palsu.
   * **Mitigasi**: Periksa pencabutan kredensial sesuai infrastruktur kepercayaan dan gunakan mekanisme untuk memvalidasi waktu penandatanganan. Metode dan hasilnya bergantung pada kredensial, daftar kepercayaan, dan kebijakan validator; tidak semua validator menggunakan informasi pencabutan yang sama.
3. **Penyalahgunaan UI/UX**: Memanfaatkan kepercayaan tanpa syarat pengguna terhadap tanda centang hijau (ikon Content Credentials) untuk melampirkan manifes yang tampak benar di luar tetapi isinya kosong.
   * **Mitigasi**: Penampil sebaiknya membedakan hasil tanda tangan, ikatan, dan penilaian kepercayaan, serta tidak menampilkan tanda tangan yang valid seolah-olah membuktikan konten itu benar.

## 10. Spesifikasi Masa Depan dan Prospek (Future Specs)

Spesifikasi C2PA terus berkembang. Status fitur-fitur berikut perlu diperiksa berdasarkan versi spesifikasi dan implementasinya, bukan sekadar disebut sebagai rencana masa depan.

- **Soft Binding (ikatan lunak)**: Mekanisme seperti hash perseptual dan tanda air dapat mengaitkan Manifest dengan versi turunan yang bit-bitnya berbeda. Mekanisme ini tidak menggantikan hard binding untuk membuktikan integritas; kemungkinan kecocokan keliru juga perlu diperhitungkan.
- **Video dan media langsung**: Spesifikasi untuk video dan media langsung juga tersedia. Codec serta fitur pembuatan dan validasi yang didukung bergantung pada versi spesifikasi dan implementasi produk.
- **Privasi dan penyamaran (Redaction)**: Claim berikutnya dapat menyamarkan beberapa Assertion. Informasi yang disamarkan umumnya tidak dapat dibaca saat validasi, tetapi penyamaran tidak membuktikan isi maupun keakuratan informasi tersebut.

## Kesimpulan

Content Credentials dan C2PA bukan sistem untuk menentukan apakah suatu media benar; keduanya adalah spesifikasi untuk mencatat dan memvalidasi klaim asal-usul serta tanda tangan yang terkait dengan konten. Hash dan tanda tangan digital membantu memeriksa integritas informasi yang dicatat dan kredensial penanda tangan, tetapi tidak otomatis menjamin catatan tersebut akurat atau lengkap, maupun bahwa peristiwa nyata terjadi seperti yang ditampilkan. Pengguna perlu mempertimbangkan apa yang diklaim, siapa yang menandatanganinya, dan informasi apa yang tidak dicatat.

## Referensi

- [C2PA Technical Specification 2.5](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html)
- [C2PA Content Credentials](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html)
- [Content Authenticity Initiative: How it works](https://contentauthenticity.org/how-it-works)

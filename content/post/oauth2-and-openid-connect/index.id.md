---
title: "OAuth 2.0 dan OpenID Connect: Apa Perbedaan Antara 'Autentikasi' dan 'Otorisasi'"
description: "Di balik layar login modern dan cara kerja JWT (JSON Web Token)."
date: 2026-09-27T13:55:42+09:00
slug: oauth2-and-openid-connect
categories: ["technology", "software-development"]
tags: ["tech", "security", "authentication", "authorization", "oauth2"]
image: eyecatch.jpg
---

Melihat tombol seperti "Login dengan Google" atau "Login dengan X (sebelumnya Twitter)" saat menggunakan layanan web adalah hal yang biasa setiap hari. Namun, di balik layar, secara mengejutkan mungkin sedikit pengembang yang benar-benar memahami apa yang terjadi.

Protokol yang mendukung mekanisme ini adalah dua standar: **OAuth 2.0** dan **OpenID Connect (OIDC)**. Dan langkah pertama yang paling penting untuk memahami keduanya adalah mengenali perbedaan antara "Autentikasi (Authentication)" dan "Otorisasi (Authorization)" dengan benar.

Artikel ini akan dimulai dari perbedaan antara dua konsep ini, lalu menggali lebih dalam alur otorisasi OAuth 2.0, latar belakang sejarahnya, risiko menggunakan OAuth untuk autentikasi dan OpenID Connect yang lahir untuk menyelesaikan masalah tersebut, hingga cara kerja JWT (JSON Web Token) yang sangat penting untuk infrastruktur autentikasi dan otorisasi modern.

## 1. Perbedaan Mendasar antara Autentikasi (Authentication) dan Otorisasi (Authorization)

Dalam dunia keamanan, autentikasi dan otorisasi adalah konsep yang sama sekali berbeda. Mencampurkan keduanya dapat menyebabkan celah keamanan yang serius.

### Autentikasi (Authentication / AuthN)
Ini adalah proses untuk memastikan **"Siapa Anda? (Who are you?)"**.
Dalam dunia nyata, ini setara dengan tindakan membuktikan identitas Anda dengan menunjukkan paspor atau SIM.
Pada sistem, ini berupa memasukkan ID pengguna dan kata sandi, autentikasi biometrik (sidik jari atau wajah), atau autentikasi multi-faktor (MFA) menggunakan smartphone.

### Otorisasi (Authorization / AuthZ)
Paspor dapat membuktikan identitas, tetapi tidak dengan sendirinya menentukan apakah Anda boleh memasuki ruang VIP atau melihat berkas rahasia.
Dalam dunia nyata, terlepas dari apakah Anda memiliki paspor atau tidak, ini adalah tindakan untuk menilai "apakah Anda memiliki wewenang untuk memasuki ruang VIP ini" atau "apakah Anda dapat melihat dokumen rahasia ini".
Pada sistem, ini berupa kontrol akses seperti "pengguna umum hanya diizinkan untuk membaca, sedangkan administrator juga diizinkan untuk menulis/menghapus".

### Hubungan Keduanya
Biasanya, **otorisasi dilakukan setelah autentikasi**. Karena hanya setelah "siapa Anda (autentikasi)" dipastikan, baru dapat dinilai "apa yang diizinkan untuk orang tersebut (otorisasi)".
Namun, keduanya adalah konsep yang independen, dan keadaan di mana "diotentikasi dengan benar, tetapi tidak diotorisasi untuk operasi tertentu" sangat umum terjadi.

## 2. Esensi dan Latar Belakang Sejarah OAuth 2.0

OAuth 2.0 sering disalahpahami sebagai "protokol untuk login", tetapi pada dasarnya ini adalah **kerangka kerja untuk "Otorisasi (Authorization)"**.

### Latar Belakang Sejarah dan Lahirnya OAuth
Di masa lalu, ketika sebuah layanan web ingin menggunakan data dari layanan lain (misalnya, layanan berbagi foto menggunakan daftar teman SNS), digunakan metode yang sangat berbahaya dengan meminta pengguna untuk secara langsung memasukkan "ID dan kata sandi SNS". Ini disebut "Anti-pola kata sandi (Password anti-pattern)".

Pengguna harus menyerahkan kata sandi mereka ke aplikasi pihak ketiga, dan jika aplikasi tersebut memiliki niat buruk, akun mereka bisa sepenuhnya dibajak.

Untuk menyelesaikan masalah ini, lahirlah **OAuth**. Ide dasar dari OAuth adalah "daripada menyerahkan kata sandi, serahkan 'kunci (akses token)' yang memiliki wewenang terbatas".

### Peran Utama dalam OAuth 2.0
Untuk memahami OAuth 2.0, kita perlu memahami 4 peran (roles) ini.

1. **Pemilik Sumber Daya (Resource Owner)**: Pengguna yang memiliki hak akses ke data.
2. **Klien (Client)**: Aplikasi yang ingin mengakses data pengguna (misal: aplikasi cetak foto).
3. **Server Otorisasi (Authorization Server)**: Server yang mengautentikasi pengguna dan menerbitkan akses token ke klien (misal: server autentikasi Google).
4. **Server Sumber Daya (Resource Server)**: Server yang menyimpan data pengguna, memverifikasi akses token, dan menyediakan data (misal: Google Photo API).

### Alur Kode Otorisasi (Authorization Code Flow)
Panduan keamanan OAuth 2.0 saat ini merekomendasikan Authorization Code grant dengan PKCE. PKCE wajib untuk public client dan juga direkomendasikan untuk confidential client ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)).

```mermaid
sequenceDiagram
    participant User as Pemilik Sumber Daya(User)
    participant Client as Klien(App)
    participant AuthZ as Server Otorisasi
    participant Resource as Server Sumber Daya

    User->>Client: Mulai menggunakan layanan
    Client->>User: Mengalihkan ke server otorisasi (PKCE code_challenge)
    User->>AuthZ: Login dan persetujuan wewenang (layar persetujuan)
    AuthZ->>User: Memberikan kode otorisasi dan redirect
    User->>Client: Menyerahkan kode otorisasi
    Client->>AuthZ: Tukarkan kode bersama `code_verifier` (PKCE); autentikasi confidential client juga
    AuthZ->>Client: Menerbitkan akses token
    Client->>Resource: Menunjukkan akses token dan meminta data
    Resource->>Client: Mengembalikan data
```

Authorization Code grant mengirim kode otorisasi berumur singkat melalui browser, lalu menukarnya dengan token di endpoint token. Confidential client di sisi server melakukan pertukaran di backend sehingga access token tidak melewati browser. SPA berbasis browser dan aplikasi native adalah public client yang menerima token sendiri. Client secret yang disematkan di aplikasi seperti itu tidak benar-benar rahasia; gunakan PKCE dan lindungi token agar tidak terekspos.

## 3. Risiko Menggunakan OAuth untuk Autentikasi

Ketika OAuth 2.0 mulai populer, banyak pengembang berpikir "Jika kita menggunakan mekanisme ini, kita dapat mengimplementasikan fitur login tanpa mengharuskan pengguna mengelola ID/kata sandi, bukan?". Inilah awal mula "Social Login".

Namun, seperti yang disebutkan sebelumnya, OAuth adalah protokol "otorisasi", bukan protokol "autentikasi". Jika OAuth digunakan untuk autentikasi seperti apa adanya, risiko serius berikut akan muncul.

### 1. Kesalahpahaman "Memiliki akses token = Pengguna tersebut"
Akses token hanya menunjukkan "wewenang untuk mengakses sumber daya tertentu", dan tidak membuktikan "siapa yang telah diautentikasi".
Ada risiko seperti "Serangan Substitusi Token (Token Substitution Attack)" di mana klien berbahaya lain (Aplikasi B) yang telah memperoleh akses token mengirimkannya ke klien target (Aplikasi A) dan mencoba untuk login.

### 2. Kurangnya Informasi Peristiwa Autentikasi
OAuth 2.0 tidak menstandarkan klaim peristiwa autentikasi di dalam access token. Format dan atributnya bergantung pada implementasi; token tertentu dapat memuat data autentikasi khusus. Karena itu, jangan anggap access token sebagai bukti autentikasi pengguna. Jika aplikasi memerlukan waktu atau metode autentikasi, gunakan ID Token OIDC dan validasi klaim seperti `auth_time`, `acr`, atau `amr` jika tersedia.

## 4. Lahirnya OpenID Connect (OIDC)

Untuk secara fundamental menyelesaikan "masalah saat menggunakan OAuth untuk autentikasi", **OpenID Connect (OIDC)** dilahirkan.

OIDC dibuat sebagai ekstensi dari spesifikasi OAuth 2.0. Singkatnya, ini adalah **"sebuah 'Sertifikat Autentikasi' berupa ID Token (ID Token) yang diletakkan di atas alur otorisasi OAuth 2.0"**.

Jika OAuth 2.0 menerbitkan "akses token (kunci kamar hotel)", OIDC menerbitkan "ID Token (kartu identitas)" sebagai tambahannya.

### Peran ID Token
OpenID Connect menetapkan ID Token sebagai JWT. RFC 7519 menjelaskan format umum JWT yang dapat ditandatangani, dilindungi dengan MAC, atau dienkripsi.

## 5. Cara Kerja dan Verifikasi JWT (JSON Web Token)
Bagian ini menjelaskan struktur JWT dan pemeriksaan yang diperlukan saat memvalidasi ID Token OIDC.

### Struktur JWT
JWT merepresentasikan klaim dalam format ringkas yang aman untuk URL ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)). JWS melindungi integritas dengan tanda tangan atau MAC; JWE mengenkripsi klaim.

JWS ringkas yang ditandatangani memiliki tiga bagian berikut secara berurutan:

`Header.Payload.Signature`

Bentuk tiga bagian di bawah adalah contoh JWS ringkas; JWE ringkas biasanya memiliki lima bagian. Base64URL adalah pengodean, bukan enkripsi. Payload JWT bertanda tangan tetap dapat dibaca jika tidak dienkripsi secara terpisah; jangan menyimpan rahasia dalam JWT yang tidak dienkripsi. Dalam OIDC, `sub` mengidentifikasi pengguna dalam ruang nama issuer dan `aud` mencakup client ID.

1. **Header (Header)**:
   Berisi informasi meta seperti jenis token (JWT) dan algoritma yang digunakan untuk tanda tangan (misal: RS256).
2. **Payload (Payload)**:
   Berisi data aktual (klaim). Untuk ID Token OIDC, biasanya terdapat informasi (klaim standar) berikut.
   - `iss` (Issuer): URL server otorisasi yang menerbitkan token.
   - `sub` (Subject): Pengidentifikasi unik dari pengguna.
   - `aud` (Audience): Penerima token (ID Klien).
   - `exp` (Expiration Time): Waktu kedaluwarsa token.
   - `iat` (Issued At): Waktu saat token diterbitkan.

3. **Tanda tangan / tag autentikasi**: Tanda tangan JWS atau MAC melindungi header dan payload dari perubahan tanpa terdeteksi, tetapi tidak menyembunyikan isinya. Tanda tangan asimetris memakai kunci privat untuk menandatangani dan kunci publik pasangannya untuk memverifikasi; MAC memakai rahasia bersama.

### Proses Verifikasi JWT
Sebelum mengandalkan ID Token, ikuti aturan validasi dalam [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html). Dalam Authorization Code flow, spesifikasi juga mengizinkan validasi server TLS untuk token yang diterima langsung dari endpoint token sebagai pengganti validasi tanda tangan.

1. **Tanda tangan dan algoritme**: Terima hanya algoritme tanda tangan yang dikonfigurasi untuk issuer, lalu verifikasi dengan material kunci issuer yang sesuai (misalnya kunci publik JWKS untuk tanda tangan asimetris atau rahasia bersama yang dikonfigurasi untuk MAC).
2. **Konfirmasi `iss` (Issuer)**: Memastikan apakah token diterbitkan oleh server otorisasi yang diharapkan.
3. **Konfirmasi `aud` (Audience)**: Memastikan apakah token diterbitkan untuk aplikasi Anda sendiri. (Untuk mencegah token yang ditujukan untuk aplikasi lain disalahgunakan).
4. **Konfirmasi `exp` (Expiration)**: Memastikan apakah masa berlaku token belum berakhir.

5. **Periksa `nonce`**: Jika permintaan autentikasi mengirim `nonce`, pastikan ID Token berisi nilai yang sama.

Dalam OIDC, `aud` harus mencakup `client_id` Anda; percayai audience tambahan hanya jika memang diharapkan, dan validasi `azp` jika ada beberapa audience. `iss` harus sama persis dengan issuer yang diharapkan. Terima hanya algoritme yang dikonfigurasi untuk issuer tersebut.

## Kesimpulan

*   **Autentikasi (AuthN)** mengonfirmasi "siapa", dan **Otorisasi (AuthZ)** mengontrol "apa yang dapat dilakukan".
*   **OAuth 2.0** adalah protokol "otorisasi" untuk mendelegasikan hak akses (akses token) secara aman ke sumber daya.
*   Sangat berbahaya menggunakan OAuth seperti apa adanya untuk login (autentikasi).
*   **OpenID Connect (OIDC)** adalah protokol "autentikasi" yang memperluas OAuth 2.0 untuk mewujudkan login yang aman.
*   **ID Token (JWT)** yang diterbitkan oleh OIDC membuktikan hasil autentikasi pengguna, dan verifikasi yang tepat (Tanda Tangan, `iss`, `aud`, `exp`) sangatlah penting.

Dengan memahami dan mengimplementasikan protokol dan konsep ini secara tepat, Anda dapat membangun aplikasi yang sangat nyaman bagi pengguna dan sekaligus aman. Dalam pengembangan web/mobile modern, pengetahuan tentang OAuth 2.0 dan OIDC bisa dibilang merupakan pengetahuan yang wajib dimiliki.

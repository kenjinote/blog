---
title: "Perbedaan Mendasar Antara XSS dan CSRF serta Langkah Pertahanan Modern"
description: "Bagaimana dua kerentanan terbesar pada aplikasi web dieksploitasi."
slug: cross-site-scripting-xss-csrf-security
categories:
  - software-development
  - security
tags:
  - tech
  - security
  - xss
  - csrf
  - web-security
image: eyecatch.jpg
date: 2026-09-27T23:49:42+09:00
lastmod: 2026-12-26T15:30:00+09:00
---

## Pendahuluan

Dalam aplikasi Web modern, keamanan bukan sekadar fitur tambahan, melainkan salah satu elemen paling penting yang membentuk fondasi sistem. Di antara masalah keamanan tersebut, **XSS (Cross-Site Scripting)** dan **CSRF (Cross-Site Request Forgery)** adalah kerentanan serius dengan sejarah panjang yang masih sering ditemukan pada banyak aplikasi web saat ini. Keduanya sering kali membingungkan, padahal mekanisme serangan maupun langkah pertahanannya pada dasarnya berbeda.

Dalam artikel ini, kami akan mengungkap perbedaan mendasar antara XSS dan CSRF, menjelaskan bagaimana penyerang mengeksploitasi kerentanan ini, dan merinci langkah pertahanan modern yang harus diterapkan oleh pengembang, beserta perubahan sejarahnya.

---

## 1. Menyelami XSS (Cross-Site Scripting)

XSS adalah metode serangan di mana penyerang menyuntikkan skrip berbahaya (biasanya JavaScript) ke dalam halaman Web dan mengeksekusinya di browser pengguna lain yang melihat halaman tersebut. Inti dari serangan ini adalah "data tidak tepercaya yang diinterpretasikan sebagai kode yang dapat dieksekusi tanpa pemrosesan yang tepat".

### 3 Jenis Utama XSS

XSS dapat dijelaskan menurut cara data disimpan atau dipantulkan serta tempat terjadinya interpretasi yang tidak aman. Kategori ini tidak saling terpisah: data tersimpan atau terpantul juga dapat diproses secara tidak aman di sisi klien.

#### 1. Stored XSS (XSS Tersimpan)
XSS tersimpan dapat memengaruhi banyak pengunjung. Skrip berbahaya disimpan di server, misalnya dalam database atau sistem file. Ketika pengguna membuka halaman yang memuat data itu, skrip dikirim ke browser dan dijalankan. Tingkat keparahannya bergantung pada hak akses dan konteks eksekusi.
*   **Lokasi umum terjadinya:** Kolom komentar, papan buletin, profil pengguna, fitur ulasan, dll.
*   **Ancaman:** Area dampaknya sangat luas, dan semua pengguna yang membuka halaman dapat menjadi korban.

#### 2. Reflected XSS (XSS Terpantul)
Reflected XSS terjadi ketika skrip berbahaya tidak disimpan di server, melainkan dikirim sebagai bagian dari permintaan (seperti parameter URL atau data formulir) dan "dipantulkan" kembali ke dalam respons dari server sebagaimana adanya.
*   **Lokasi umum terjadinya:** Halaman hasil pencarian, tampilan pesan kesalahan, transfer data antar langkah, dll.
*   **Metode serangan:** Penyerang membuat korban mengeklik URL yang mengandung parameter berbahaya (menggunakan email phishing atau media sosial) agar serangan berhasil.

#### 3. DOM-based XSS
XSS berbasis DOM terjadi saat JavaScript di sisi klien memproses data tidak tepercaya melalui sink yang tidak aman. Data juga mungkin melewati server; ciri penentunya adalah pemrosesan tidak aman berlangsung di sisi klien.
*   **Mekanisme:** Ini terjadi ketika JavaScript dalam aplikasi membaca data dari sumber yang dapat dikontrol oleh penyerang, seperti `window.location` atau `document.referrer`, dan meneruskannya langsung ke sink (titik eksekusi) berbahaya seperti `innerHTML` atau `eval()`.
*   **Ancaman:** Seringkali tidak tertinggal di log server, sehingga mungkin sulit dideteksi oleh WAF (Web Application Firewall).

### Kerusakan Akibat XSS dan Taktik Eksekusi Skrip Dalam Konteks

Jika XSS berhasil, skrip penyerang akan dijalankan di browser pengguna dengan origin (hak istimewa) yang sama dengan situs web tersebut. Hal ini menyebabkan kerusakan parah seperti berikut:

1.  **Pembajakan sesi (Session Hijacking):** Jika cookie autentikasi tidak memiliki `HttpOnly`, penyerang dapat mencuri ID sesinya melalui `document.cookie`. Bahkan dengan `HttpOnly`, XSS masih dapat mengirim permintaan terautentikasi atas nama pengguna.
2.  **Mengeksekusi Operasi Tanpa Izin:** Menjalankan operasi sewenang-wenang dalam aplikasi (mengubah kata sandi, mentransfer uang, mengirim pesan, dll.) di latar belakang dengan hak istimewa pengguna.
3.  **Phishing:** Menggambar formulir login palsu di DOM untuk mencuri informasi autentikasi pengguna secara langsung.
4.  **Distribusi Malware:** Dalam kampanye yang juga mengeksploitasi kerentanan browser yang belum ditambal, pengalihan ke konten berbahaya dapat turut menyebabkan infeksi malware.

### Langkah Pertahanan Modern Terhadap XSS

Untuk mencegah XSS, pendekatan pertahanan berlapis (Defense in Depth) sangat penting.

#### 1. Proses Escape Sesuai Konteks (Output Encoding)
Langkah yang paling dasar dan penting adalah proses escape (encoding) yang mengubah input pengguna menjadi string yang tidak berbahaya saat menampilkannya di halaman web. Hal yang penting adalah memilih metode escape yang sesuai dengan **konteks (teks HTML, atribut HTML, di dalam JavaScript, di dalam CSS, di dalam URL, dll.)** tempat data tersebut dikeluarkan. Banyak framework web modern (React, Vue, Angular, dll.) melakukan HTML escape secara default, namun kehati-hatian tetap diperlukan.

#### 2. Implementasi CSP (Content Security Policy)
CSP membatasi skrip dan sumber daya lain yang boleh dimuat atau dijalankan browser; ini merupakan lapisan pertahanan tambahan yang dapat membatasi dampak XSS.
```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com;
```
Ini adalah contoh sederhana dengan daftar host yang diizinkan. CSP merupakan lapisan pertahanan tambahan, bukan pengganti pengodean output sesuai konteks, API DOM yang aman, atau sanitasi HTML. Untuk produksi, utamakan kebijakan ketat berbasis nonce atau hash jika memungkinkan, dan batasi host tepercaya dengan cermat.

#### 3. Pemanfaatan Atribut HttpOnly Cookie
Dengan menambahkan atribut `HttpOnly` ke Cookie yang menyimpan ID sesi, Cookie tersebut tidak dapat diakses dari JavaScript (misalnya, `document.cookie`). Walaupun hal ini tidak mencegah terjadinya XSS itu sendiri, ini merupakan langkah mitigasi penting yang secara drastis mengurangi risiko pembajakan sesi karena XSS.


#### 4. API DOM Aman dan Sanitasi HTML

Jika hanya perlu menyisipkan teks biasa, gunakan API DOM seperti `textContent` yang tidak mengurai nilainya sebagai HTML; jangan teruskan string yang tidak tepercaya ke sink yang mengurai HTML seperti `innerHTML`. Jika fitur memang perlu menerima HTML kaya, bersihkan sebelum menyisipkannya ke DOM dengan sanitizer HTML yang terawat, seperti DOMPurify. Jangan mengubah markup setelah dibersihkan, dan selalu perbarui sanitizer. Atribut yang menerima URL seperti `href` dan `src` juga memerlukan validasi skema yang diizinkan; jangan hanya mengandalkan sanitasi. Jika didukung browser, Trusted Types bersama CSP dapat membatasi nilai yang diterima sink DOM yang dicakup. Trusted Types tidak membersihkan data dengan sendirinya; kebijakannya tetap harus memvalidasi atau membersihkan data dengan benar. Lihat juga [panduan pencegahan XSS OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

---

## 2. Esensi CSRF (Cross-Site Request Forgery)

CSRF adalah serangan di mana penyerang memancing pengguna ke situs jebakan, dan memaksa mereka untuk mengirimkan permintaan yang tidak diinginkan ke situs web lain tempat pengguna tersebut sudah diautentikasi (login).

Perbedaan utamanya adalah XSS "mengeksekusi skrip berbahaya di dalam browser", sementara CSRF "menyalahgunakan perilaku standar browser (pengiriman otomatis Cookie) untuk mengirim permintaan palsu".

### Mekanisme CSRF: Penyalahgunaan "Pengiriman Otomatis Cookie"

Browser melampirkan cookie secara otomatis jika syarat pengirimannya terpenuhi, termasuk pada sebagian permintaan yang dipicu gambar atau formulir di situs lain. Namun, `SameSite`, `Secure`, Domain, Path, dan pembatasan browser dapat mencegah pengirimannya.

**Skenario serangan:**

Contoh pembelajaran ini mengasumsikan aplikasi yang rentan: cookie autentikasinya mengizinkan pengiriman lintas situs dengan `SameSite=None; Secure`, tanpa validasi token CSRF maupun pemeriksaan Origin. `bank.example` dan `attacker.invalid` adalah domain cadangan untuk contoh yang berada di situs berbeda.
Contoh ini juga mengasumsikan bahwa pengaturan dan fitur privasi browser pengguna mengizinkan pengiriman cookie lintas situs (pihak ketiga) ini.
1.  Pengguna login ke situs bank (`bank.example`) dan menerima Cookie sesi.
2.  Pengguna membuka situs jebakan penyerang (`attacker.invalid`) di tab lain.
3.  Situs jebakan dilengkapi dengan formulir tersembunyi dan skrip pengiriman otomatis seperti berikut:
    ```html
    <form action="https://bank.example/transfer" method="POST" id="csrf-form">
        <input type="hidden" name="toAccount" value="ATTACKER_ACCOUNT">
        <input type="hidden" name="amount" value="1000000">
    </form>
    <script>document.getElementById('csrf-form').submit();</script>
    ```
4.  Browser mengirim permintaan POST ke `bank.example`. Pada saat ini, **Cookie sesi situs bank ditambahkan secara otomatis.**
5.  Karena permintaan tersebut berisi Cookie sesi yang sah, server bank memprosesnya sebagai permintaan dari pengguna yang sah, dan transfer uang ilegal dieksekusi.

### Perjalanan Sejarah Langkah Pertahanan CSRF dan Praktik Terbaru

Untuk mencegah CSRF, Anda perlu memverifikasi apakah permintaan "dikirim dari halaman sah yang dimaksudkan".

#### 1. Token CSRF (Anti-CSRF Tokens): Pertahanan Tradisional dan Andal
Langkah pertahanan yang paling tua dan paling banyak digunakan adalah Token CSRF (Synchronizer Token Pattern).
*   Server membuat token acak yang tidak dapat diprediksi untuk setiap sesi dan menyimpannya di sisi server (seperti dalam sesi).
*   Token ini disematkan sebagai kolom tersembunyi (hidden field) di dalam formulir HTML yang dikirim ke klien.
*   Saat mengirimkan formulir, server membandingkan token yang dikirim dengan token yang disimpan di server, dan memproses permintaan hanya jika keduanya cocok.
Penyerang dapat mengirim permintaan dari situs jebakan, tetapi tidak dapat membaca halaman situs target untuk mendapatkan token yang benar (karena Same-Origin Policy), sehingga serangan gagal.

#### 2. Pola Double Submit Cookie
Ini adalah teknik yang sering digunakan di API tanpa status (stateless) di sisi server.
*   Server membuat token acak dan mengirimkannya ke klien sebagai Cookie.
*   JavaScript di klien membaca nilai Cookie tersebut dan meletakkannya di header permintaan (misalnya, `X-CSRF-Token`) sebelum dikirim.
*   Server memverifikasi apakah nilai token di dalam Cookie dan nilai token di dalam header sama.
Langkah di atas hanya menjelaskan pemeriksaan kesamaan sederhana. Mengandalkan kesamaan saja tidak disarankan jika penyerang dapat menyuntikkan cookie. Utamakan perlindungan bawaan framework. Jika memakai Double Submit, verifikasi token Signed Double Submit yang diautentikasi dengan HMAC menggunakan rahasia server dan diikat ke sesi terautentikasi saat ini. API dengan header khusus juga harus menghindari pemberian akses CORS berkredensial kepada origin yang tidak tepercaya.

#### 3. Atribut SameSite Cookie: Pertahanan Kuat oleh Browser Modern
Atribut `SameSite` mengatur pengiriman cookie lintas situs dan merupakan salah satu lapisan pertahanan. Pada aplikasi umum, gabungkan dengan token CSRF atau validasi Origin, bukan sebagai penggantinya.

*   `SameSite=Strict`: Cookie tidak dikirim dalam permintaan lintas situs apa pun, termasuk navigasi tingkat atas (top-level navigation) seperti klik tautan. Ini adalah yang paling aman, tetapi dapat memengaruhi UX karena status login tidak akan dipertahankan saat mengikuti tautan dari situs lain.
*   `SameSite=Lax`: Cookie tidak dikirim pada permintaan lintas situs seperti pemuatan gambar atau permintaan POST, tetapi dikirim pada navigasi tingkat atas dengan metode aman, misalnya klik tautan GET. Ini dapat memblokir sebagian besar serangan CSRF melalui formulir POST lintas situs yang berbahaya, tetapi tidak melindungi endpoint GET yang mengubah keadaan. Jika atribut dihilangkan, sebagian browser menerapkan Lax secara default. Hanya pada nilai default ini, cookie dapat ikut dikirim pada permintaan POST lintas situs selama sekitar dua menit setelah ditetapkan. Tetapkan SameSite secara eksplisit dan jangan mengandalkan nilai default; pengecualian dua menit tidak berlaku jika `SameSite=Lax` ditetapkan secara eksplisit.
*   `SameSite=None`: Menghapus pembatasan SameSite untuk pengiriman lintas situs dan memerlukan `Secure`. Syarat pengiriman cookie serta pembatasan browser lainnya tetap berlaku.

SameSite membedakan situs, bukan origin: subdomain saudara pada domain terdaftar yang sama dapat dianggap satu situs. Lax juga tidak melindungi endpoint yang mengubah status melalui GET. Gunakan metode HTTP yang tepat untuk perubahan status beserta validasi CSRF di server. Karena perilaku Lax bawaan browser dapat memiliki pengecualian, tetapkan atribut cookie yang diperlukan secara eksplisit.

---

## Korelasi Antara XSS dan CSRF serta Ringkasan

Diagram berikut menunjukkan perbedaan dalam alur serangan.

```mermaid
graph TD
    subgraph XSS Attack
        A["Penyerang"] -- "Injeksi skrip berbahaya" --> B["Server Web"]
        B -- "Halaman dengan skrip" --> C["Browser korban"]
        C -- "Pencurian ID sesi (tanpa HttpOnly)" --> A
    end

    subgraph CSRF Attack
        D["Korban"] -- "Login" --> E["Server Web"]
        D -- "Menjelajahi" --> F["Situs jebakan penyerang"]
        F -- "Permintaan paksa (dengan Cookie)" --> E
    end
```

XSS dan CSRF adalah kerentanan yang berbeda, tetapi **jika XSS ada, sebagian besar perlindungan CSRF menjadi tidak valid**. Hal ini karena skrip yang dieksekusi melalui XSS berjalan di dalam halaman yang sah, sehingga memungkinkan skrip untuk membaca token CSRF atau mengirim permintaan dari origin (asal) yang sama.

Oleh karena itu, untuk memastikan keamanan aplikasi web, diperlukan pembangunan fondasi yang kuat dengan pertama-tama membendung XSS secara menyeluruh (escaping yang tepat dan CSP), lalu menerapkan pertahanan CSRF (SameSite Cookie dan token CSRF).

Penting bagi pengembang untuk tidak terlalu percaya pada fitur keamanan yang disediakan oleh framework, melainkan memahami mekanisme mendasar dari kerentanan ini dan merancang pertahanan pada lapisan yang tepat.

## Referensi

- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP: DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [OWASP: Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [MDN: Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [MDN: Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

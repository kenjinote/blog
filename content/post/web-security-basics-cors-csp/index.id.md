---
title: "Dasar-Dasar Keamanan Web dan Tren Terbaru: Dari XSS, CSRF hingga CORS, CSP"
description: "Langkah-langkah keamanan untuk melindungi aplikasi web dari ancaman. Membahas secara komprehensif mulai dari XSS dan CSRF klasik hingga teknologi esensial modern seperti CORS, CSP, dan Cookie SameSite."
slug: "web-security-basics-cors-csp"
date: 2026-09-20T17:10:00+09:00
image: eyecatch.jpg
categories:
  - "security"
  - "web-development"
tags:
  - "xss"
  - "csrf"
  - "cors"
  - "csp"

---

# Pendahuluan
Aplikasi web terus berkembang, berubah dari sekadar penampil dokumen menjadi sistem bisnis yang canggih dan platform hiburan. Seiring dengan itu, data yang ditangani oleh aplikasi web menjadi semakin sensitif dan lebih rentan menjadi target serangan siber.

Artikel ini membahas secara komprehensif dan mendetail mulai dari kerentanan klasik seperti [XSS](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) dan [CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/), yang masih menjadi ancaman hingga saat ini, hingga mekanisme pertahanan terbaru yang menjadi esensial dalam pengembangan web modern, seperti CORS, CSP, dan Cookie SameSite. Lebih lanjut, kami juga akan menjelaskan bagaimana teknologi-teknologi ini bekerja sama untuk membangun aplikasi web yang tangguh, menggunakan contoh kode dan diagram Mermaid agar mudah dipahami.

---

# 1. Kerentanan Klasik yang Masih Menjadi Ancaman Saat Ini

Kerentanan yang telah ada sejak lama dalam sejarah aplikasi web dan masih sering muncul di [OWASP](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) Top 10 adalah kerentanan yang terkait dengan **injeksi** dan **kelemahan kontrol akses**. Di sini, kita akan membahas lebih dalam mengenai dua di antaranya: Cross-Site Scripting (XSS) dan Cross-Site Request Forgery (CSRF).

## 1.1 Cross-Site Scripting (XSS)

Kerentanan XSS memungkinkan input yang tidak tepercaya menjalankan kode di browser dengan hak situs tersebut. Kode dapat membaca data yang tersedia bagi halaman atau bertindak atas nama pengguna. Kode tidak dapat membaca langsung nilai cookie HttpOnly, tetapi dapat mengirim permintaan terautentikasi.

### 1.1.1 Jenis-Jenis XSS

XSS secara umum diklasifikasikan menjadi tiga jenis berikut:

1.  **Reflected XSS (XSS Terpantul)**
    Penyerang mendorong pengguna membuka tautan berisi input. Aplikasi memantulkan input itu ke HTML tanpa encoding sesuai konteks, sehingga kode dapat berjalan di browser.
2.  **Stored XSS (XSS Tersimpan)**
    Input pengguna disimpan lalu ditampilkan sebagai HTML yang tidak aman; kode dapat berjalan di browser pengunjung. Jangkauannya bergantung pada fitur dan cara output dibuat.
3.  **DOM-based XSS**
    Terjadi ketika JavaScript sisi klien meneruskan input seperti URL ke tujuan DOM berbahaya tanpa pemrosesan aman. Respons server tidak selalu diperlukan.

### 1.1.2 Alur Serangan XSS (Contoh Stored XSS)

Diagram di bawah ini menunjukkan alur serangan dari Stored XSS.

```mermaid
sequenceDiagram
    participant Attacker as "Penyerang"
    participant Server as "Server Rentan"
    participant Victim as "Korban"

    Attacker->>Server: "Kirim komentar dengan skrip berbahaya"
    Note over Server: "Simpan skrip di DB"
    Server-->>Attacker: "Posting selesai"
    Victim->>Server: "Minta halaman daftar komentar"
    Server-->>Victim: "Respons HTML dengan skrip berbahaya"
    Note over Victim: "Browser mengeksekusi skrip"
    Note over Victim: "Kode belum tentu dapat membaca Cookie HttpOnly langsung<br>tetapi dapat mengirim permintaan terautentikasi"
    Victim->>Attacker: "Informasi halaman yang dapat dibaca atau hasil tindakan dapat dikirim"
```

### 1.1.3 Contoh Kode dan Langkah Pencegahan [XSS](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/)

**Contoh kode rentan (Node.js / Express)**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // Karena input pengguna langsung dikeluarkan ke HTML, ini rentan terhadap XSS
    res.send(`<h1>Hasil pencarian: ${query}</h1>`);
});
```

Mengirim nilai ini saja tidak mengeksekusi skrip. Kerentanan XSS terjadi jika aplikasi memasukkan nilai pengguna ke HTML tanpa encoding yang sesuai dengan konteks output.

**Pencegahan: Proses Escaping**

Untuk mencegah [XSS](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/), enkode data yang dikendalikan pengguna sesuai konteks keluaran. Saat menyisipkan teks ke dalam body HTML, ubah `<`, `>`, `&`, `"`, dan `'` menjadi entitas HTML agar tidak ditafsirkan sebagai markup.

```javascript
function escapeHTML(str) {
    return str.replace(/[&<>'"]/g, function(match) {
        const escapeMap = {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            "'": '&#39;',
            '"': '&quot;'
        };
        return escapeMap[match];
    });
}

app.get('/search', (req, res) => {
    const query = escapeHTML(req.query.q);
    res.send(`<h1>Hasil pencarian: ${query}</h1>`);
});
```

Contoh ini hanya berlaku untuk output teks di dalam body HTML; atribut, JavaScript, CSS, dan URL memerlukan penanganan yang sesuai konteks. React dan Vue.js meng-encode output template biasa, tetapi itu tidak otomatis mengamankan `dangerouslySetInnerHTML`, `v-html`, operasi DOM yang tidak aman, atau dependensi rentan. Escaping juga berbeda dari validasi input dan sanitasi HTML.

---

## 1.2 Cross-Site Request Forgery ([CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/))

Cross-Site Request Forgery (CSRF) memanfaatkan browser yang otomatis mengirim kredensial seperti cookie untuk memicu permintaan perubahan status yang tidak diinginkan ke situs tepercaya. Keberhasilan serangan bergantung pada metode autentikasi dan desain aplikasi.

### 1.2.1 Alur Serangan CSRF

```mermaid
sequenceDiagram
    participant Victim as "Korban"
    participant BankServer as "Situs Bank (Terautentikasi)"
    participant AttackerSite as "Situs Jebakan Penyerang"

    Victim->>BankServer: "Login"
    BankServer-->>Victim: "Beri Cookie sesi"
    Victim->>AttackerSite: "Kunjungi situs jebakan"
    Note over AttackerSite: "Skrip atau formulir tersemat<br>mengirim permintaan transfer otomatis"
    AttackerSite->>BankServer: "Permintaan transfer (Cookie Victim otomatis terlampir)"
    BankServer-->>Victim: "Respons transfer"
    Note over AttackerSite: "SOP mencegah situs jebakan membaca respons lintas origin"
```

Menurut spesifikasi browser, permintaan ke domain tertentu secara otomatis menyertakan Cookie yang terkait dengan domain tersebut. [CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) menyalahgunakan mekanisme ini.

### 1.2.2 Langkah Pencegahan CSRF

Untuk mencegah CSRF, perlu diverifikasi apakah permintaan tersebut benar-benar berasal dari tindakan yang disengaja oleh pengguna.

**1. Penggunaan Token CSRF**

Langkah paling umum adalah menghasilkan string acak yang sulit ditebak (token CSRF) di sisi server dan menyematkannya sebagai field tersembunyi ( `hidden` ) di dalam formulir. Saat permintaan diterima, bandingkan token yang tersimpan di sesi dengan token yang dikirim; jika tidak cocok, tolak permintaan tersebut.

```html
<!-- Menyematkan token CSRF ke dalam form -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="String acak yang dihasilkan oleh server">
    <input type="text" name="amount" value="10000">
    <button type="submit">Kirim Uang</button>
</form>
```

**2. Pemanfaatan Atribut Cookie SameSite**

Atribut **SameSite** membatasi pengiriman cookie pada beberapa permintaan lintas situs sebagai perlindungan tambahan. Atribut ini tidak menggantikan token CSRF atau validasi di server.

---

# 2. Mekanisme Pertahanan yang Mendukung Keamanan Web Modern

Seiring aplikasi web semakin kompleks dan SPA (Single Page Application) berbasis API semakin luas digunakan, kontrol browser atas berbagi respons dan pemuatan sumber daya juga menjadi penting. Di sini dibahas fungsi **CORS**, **CSP**, dan Cookie **SameSite**, serta serangan yang tidak dapat dicegah oleh mekanisme tersebut jika berdiri sendiri.

## 2.1 Cross-Origin Resource Sharing (CORS)

Web telah lama memiliki model keamanan yang kuat bernama **Same-Origin Policy (SOP)**. Antara lain, SOP membatasi dokumen atau skrip dari suatu origin untuk membaca respons dari origin lain. SOP tidak secara umum mencegah permintaan lintas origin seperti pengiriman formulir.

Namun, di web modern frontend (misalnya `https://frontend.example.com`) dan API backend (misalnya `https://api.example.com`) sering memiliki origin berbeda. Menurut SOP, skrip frontend tidak dapat membaca respons API kecuali API mengizinkannya. Permintaannya sendiri masih dapat dikirim.

**CORS (Cross-Origin Resource Sharing)** memungkinkan server mengizinkan kode browser dari origin tertentu untuk membaca respons. CORS bukan otorisasi di sisi server dan tidak secara umum mencegah pengiriman permintaan sederhana.

### 2.1.1 Mekanisme Permintaan Preflight (Preflight Request)

Untuk beberapa permintaan lintas origin yang tidak memenuhi syarat daftar aman, browser mengirim **permintaan preflight** sebelum permintaan sebenarnya. Contohnya `PUT`, `DELETE`, header yang tidak termasuk daftar aman, atau tipe konten seperti `application/json`. `POST` yang memenuhi syarat permintaan sederhana, misalnya dengan tipe konten formulir, dapat dikirim tanpa preflight. Karena itu, CORS tidak boleh dianggap sebagai perlindungan CSRF.

Permintaan preflight menggunakan metode `OPTIONS` dan menyertakan header berikut:
- `Origin`: Origin dari peminta
- `Access-Control-Request-Method`: Metode yang akan digunakan pada permintaan sebenarnya
- `Access-Control-Request-Headers`: Header kustom yang akan digunakan pada permintaan sebenarnya

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant API as "Server API (api.example.com)"

    Note over Browser: "Siapkan permintaan POST<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Validasi Preflight berhasil"
    Browser->>API: "[Actual Request] POST /data"
    API-->>Browser: "200 OK (Data)"
```

### 2.1.2 Praktik Terbaik Pengaturan CORS dan Performa

**Pengaturan `Access-Control-Allow-Origin` yang Tepat**

`Access-Control-Allow-Origin: *` mengizinkan berbagi respons dengan semua origin untuk permintaan tanpa kredensial. Pada permintaan berkredensial seperti XHR dengan `withCredentials: true`, wildcard tidak diterima: server harus mengembalikan origin yang diizinkan secara tepat dan menetapkan `Access-Control-Allow-Credentials: true`. Batasi origin yang diizinkan dengan tepat.

**Peningkatan Performa Melalui Caching Preflight**

Permintaan preflight menambah lalu lintas. `Access-Control-Max-Age` menentukan berapa lama browser dapat menggunakan kembali hasilnya, dengan batas yang dapat berbeda antar browser.

```http
Access-Control-Max-Age: 86400
```
(Satuannya detik. Browser dapat membatasi durasi cache yang sebenarnya.)

**Perbandingan Performa (Model Matematis)**

Untuk model sederhana ini, $L$ adalah latensi satu arah, $2L$ adalah waktu pulang-pergi, dan $S$ adalah waktu pemrosesan server. Estimasi ini tidak mencakup pembentukan koneksi, batas cache browser, atau paralelisasi.

Permintaan origin yang sama pada umumnya:
$$
T_{normal} = 2L + S
$$

Permintaan CORS yang tidak dicache (dengan preflight):
$$
T_{cors\_uncached} = 4L + S_{options} + S_{actual}
$$

Untuk permintaan dengan preflight yang dicache, perkiraan waktu yang disederhanakan adalah:

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\\\
&\approx T_{normal}
\end{aligned}
$$

Dalam model ini, cache preflight menghindari waktu pulang-pergi OPTIONS dan waktu pemrosesannya. Penghematan sebenarnya bergantung pada koneksi, batas browser, dan kondisi jaringan.

---

## 2.2 Content Security Policy (CSP)

**Content Security Policy (CSP)** adalah lapisan pertahanan tambahan yang membatasi sumber daya yang dapat dimuat atau dijalankan browser. CSP dapat mengurangi dampak XSS, tetapi bukan pengganti encoding output sesuai konteks, API DOM yang aman, atau sanitasi HTML bila diperlukan.

### 2.2.1 Sintaks Dasar CSP

CSP disampaikan ke browser melalui header respons HTTP `Content-Security-Policy`.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: Menetapkan origin sendiri sebagai sumber fallback untuk jenis sumber daya tanpa direktif pemuatan yang lebih spesifik.
- `script-src 'self' https://trusted.cdn.com`: Mengizinkan skrip JavaScript dimuat hanya dari origin sendiri dan CDN yang ditentukan.
- `img-src *`: Gambar dapat dimuat dari mana saja.

### 2.2.2 Mengurangi dampak [XSS](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) dengan membatasi skrip inline

`script-src` (atau `default-src` bila `script-src` tidak ada) dapat membatasi skrip inline dan atribut event handler. Nonce dan hash dapat mengizinkan elemen `<script>` tertentu; atribut event sebaiknya dihapus dan diganti dengan `addEventListener`. Kebijakan contoh tidak mengizinkan eksekusi inline. Kesalahan konfigurasi dan skrip tepercaya yang disusupi tetap mungkin, jadi CSP tidak menjamin XSS hilang.

```mermaid
flowchart TD
    A["Pengguna mengakses halaman"] --> B["Server merespons dengan header CSP"]
    B --> C{"Apakah ada skrip<br>inline dalam HTML?"}
    C -- "Ya" --> D{"Apakah diizinkan<br>oleh CSP (nonce/hash)?"}
    D -- "Tidak" --> E["Browser memblokir eksekusi skrip<br>(Mengurangi dampak XSS)"]
    D -- "Ya" --> F["Eksekusi skrip"]
    C -- "Tidak" --> G["Lanjut ke evaluasi skrip eksternal"]
```

### 2.2.3 Pemanfaatan Nonce dan Hash

Jika skrip inline benar-benar harus digunakan (misalnya: tag Google Analytics), ada metode aman untuk mengizinkannya.

**1. Penggunaan Nonce**

Untuk setiap respons dengan kebijakan CSP, server membuat nonce baru yang tidak dapat diprediksi menggunakan generator acak yang aman secara kriptografis. Nonce dicantumkan pada header CSP dan atribut setiap elemen `<script>` yang diizinkan. Nilai yang digunakan ulang atau dapat diprediksi bukan nonce yang aman.

Header HTTP:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("Skrip ini akan dieksekusi");
</script>
<script>
    alert("Skrip penyerang akan diblokir");
</script>
```

**2. Penggunaan Hash**

Hitung hash (misalnya SHA-256) dari byte persis konten skrip dan cantumkan pada header CSP. Nilai yang ditampilkan adalah placeholder format, bukan hash yang dapat langsung digunakan.

Header HTTP:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 Fitur Laporan Pelanggaran CSP

Saat terjadi pelanggaran kebijakan, browser dapat mengirim laporan ke endpoint yang dikonfigurasi. Laporan ini membantu menemukan pelanggaran dan kemungkinan kesalahan konfigurasi, tetapi tidak dengan sendirinya membuktikan adanya upaya XSS.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
Direktif `report-uri` sudah usang dalam spesifikasi saat ini, tetapi dapat dipertahankan demi kompatibilitas. Untuk konfigurasi baru, nyatakan tujuan dengan header `Reporting-Endpoints` dan pilih namanya melalui direktif CSP `report-to`. Jangan menyajikan header lama `Report-To` sebagai rekomendasi terkini.

---

## 2.3 Perlindungan [CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) dengan Cookie SameSite

Pada autentikasi berbasis Cookie, pengiriman Cookie secara otomatis pada permintaan lintas situs dapat berkontribusi terhadap CSRF. **Atribut SameSite** membatasi sebagian pengiriman tersebut sebagai perlindungan tambahan, tetapi tidak menggantikan token CSRF atau perlindungan lain yang sesuai.

### 2.3.1 Tiga Mode Atribut SameSite

Atribut SameSite memiliki tiga nilai pengaturan berikut:

1.  **Strict**
    Cookie biasanya tidak dikirim pada permintaan lintas situs. “Situs” tidak sama dengan “origin”; penilaiannya mempertimbangkan skema dan domain yang dapat didaftarkan. Hal ini dapat memengaruhi pengalaman saat pengguna datang melalui tautan eksternal.

2.  **Lax**
    Cookie biasanya tidak dikirim pada subpermintaan lintas situs atau metode yang tidak aman, tetapi dikirim pada navigasi tingkat atas dengan metode aman seperti GET. Perilaku saat atribut dihilangkan berbeda antar browser; beberapa implementasi memiliki pengecualian sementara. Atur SameSite secara eksplisit.

3.  **None**
    Mengizinkan pengiriman cookie dalam konteks lintas situs. Browser modern mensyaratkan `Secure` bersama `SameSite=None`.

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 Mekanisme Perlindungan SameSite = Lax

Tabel berikut menunjukkan perilaku Cookie (dengan pengaturan SameSite=Lax) ketika permintaan dikirim dari situs domain yang berbeda (situs jebakan) ke situs bank.

| Tindakan Pengguna (Di Situs Jebakan) | Metode HTTP | Jenis Permintaan | Pengiriman Cookie | Pengaruh pada [CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) |
| :--- | :--- | :--- | :--- | :--- |
| Klik Tautan (`<a>`) | GET | Navigasi Tingkat Atas | **Dikirim** | GET aman karena tidak mengubah keadaan |
| Kirim Formulir (`<form>`) | GET | Navigasi Tingkat Atas | **Dikirim** | GET aman karena tidak mengubah keadaan |
| Kirim Formulir (`<form>`) | POST | Navigasi tingkat atas | **Biasanya tidak dikirim** | Mengurangi risiko CSRF, tetapi bukan perlindungan lengkap |
| Komunikasi asinkron (fetch, XHR) | GET/POST | Sub-permintaan lintas situs | **Biasanya tidak dikirim** | Pertimbangkan origin lain dalam situs yang sama secara terpisah |
| Pemuatan gambar (`<img>`) | GET | Sub-permintaan lintas situs | **Biasanya tidak dikirim** | Jangan mengubah status dengan GET |

`SameSite=Lax` biasanya tidak mengirim cookie pada POST lintas situs, tetapi tidak menghilangkan CSRF secara umum. Jangan mengubah status dengan GET; gunakan token CSRF atau perlindungan framework dan pertimbangkan ancaman dari origin lain yang masih berada dalam situs yang sama. Perilaku saat atribut dihilangkan bergantung pada browser.

---

# 3. Pertukaran (Trade-off) dalam Langkah-langkah Keamanan

Saat menerapkan tindakan keamanan yang kuat, Anda harus selalu mempertimbangkan keseimbangan (trade-off) antara **kenyamanan** dan **performa**.

## 3.1 Keamanan vs Kenyamanan

Sebagai contoh, mengatur SameSite ke `Strict` membatasi pengiriman beberapa Cookie dari situs lain dan dapat mengurangi risiko [CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/). Pengaturan ini tidak mencakup semua ancaman, termasuk permintaan dari origin lain di situs yang sama. Pengaturan ini juga dapat memengaruhi kemudahan penggunaan: pengguna yang datang melalui tautan email promosi mungkin dianggap belum login. Pilih `Lax` sesuai karakteristik aplikasi, serta pertimbangkan OTP atau [autentikasi ulang](https://kenji.blog/id/p/oauth2-oidc-authentication-authorization-difference/) untuk operasi penting.

## 3.2 Keamanan vs Performa

Jika dikonfigurasi dengan tepat, CSP menambahkan lapisan perlindungan, tetapi efektivitasnya bergantung pada kebijakan dan cakupan penerapannya. Membangun dan memelihara kebijakan yang ketat memerlukan biaya operasional. Pembuatan nonce untuk setiap permintaan dan preflight CORS juga dapat menggunakan sebagian sumber daya server dan bandwidth jaringan.

Dalam CORS, nilai `Access-Control-Max-Age` yang sesuai memungkinkan browser menggunakan kembali hasil preflight dan mengurangi permintaan jaringan berulang. Browser menerapkan batas durasi cache masing-masing, dan manfaat sebenarnya juga bergantung pada browser serta kondisi jaringan.

---

# 4. Kesimpulan dan Prospek Masa Depan

Dalam artikel ini, kami telah menjelaskan mulai dari pengetahuan dasar hingga teknologi terkini untuk melindungi aplikasi web dari berbagai ancaman.

*   **[XSS](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/) dan [CSRF](https://kenji.blog/id/p/web-application-vulnerability-owasp-top-10/)**: Kerentanan klasik yang hingga saat ini masih menimbulkan kerusakan fatal. Pencegahan dasar meliputi penggunaan token dan escape yang tepat.
*   **CORS**: Mengatur respons lintas origin mana yang dibagikan browser kepada skrip. CORS bukan otorisasi dan tidak dengan sendirinya mencegah pengiriman permintaan sederhana.
*   **CSP**: Lapisan pertahanan tambahan yang dapat mengurangi dampak XSS; gunakan bersama encoding output sesuai konteks dan API DOM yang aman.
*   **Cookie SameSite**: Membatasi pengiriman cookie lintas situs, tetapi tidak menggantikan token CSRF atau pemeriksaan server.

Dunia keamanan web adalah permainan kucing-kucingan yang konstan. Meskipun vendor browser menyediakan mekanisme pertahanan yang kuat (seperti CSP dan SameSite), penyerang akan menciptakan metode bypass yang baru (seperti DOM Clobbering atau CSS Injection).

Pengembang harus menyadari bahwa "tidak ada solusi ajaib", dan penting untuk menerapkan pendekatan **Pertahanan Berlapis (Defense in Depth)** yang menggabungkan validasi nilai input, escaping saat output, pengaturan header HTTP yang sesuai (CSP, CORS, HSTS, dll.), dan diagnostik kerentanan berkelanjutan.

Teruslah ikuti tren terbaru dan bangun aplikasi web yang lebih aman dan terpercaya.

Referensi: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), dan [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).

---
Hugo adalah generator situs statis berbasis Go, sedangkan Tailwind CSS menyusun gaya dari utility class. Keduanya dapat menghasilkan gaya saat build. Waktu build bergantung pada halaman, template, pemrosesan gambar, dependensi, dan lingkungan.
slug: 'hugo-tailwind-css-customization-guide'
date: '2026-09-13T03:00:00+09:00'
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["web", "design", "hugo"]
tags: ["Hugo", "Tailwind CSS", "CSS", "Frontend"]
---

# Pengantar: Sinergi Kuat antara Hugo Static Site Generator dan Tailwind CSS

Hugo adalah generator situs statis berbasis Go, sedangkan Tailwind CSS menyusun gaya dari utility class. Keduanya dapat menghasilkan gaya saat build. Waktu build bergantung pada halaman, template, pemrosesan gambar, dependensi, dan lingkungan.

Hugo ditulis dalam [Go](https://kenji.blog/id/p/programming-languages-history-paradigm-evolution/) dan dapat membangun situs besar dengan cepat. Namun, waktu build aktual bergantung pada struktur situs dan lingkungan build; jumlah halaman saja tidak cukup untuk menjamin build selesai dalam hitungan detik atau milidetik. Tailwind CSS memungkinkan kelas utilitas seperti `flex`, `text-center`, dan `mt-4` ditulis langsung di HTML. Cara ini dapat mengurangi perpindahan antara file CSS dan HTML serta memudahkan iterasi desain.

Dalam artikel ini, kami akan menjelaskan langkah-langkah untuk mengimplementasikan Tailwind CSS pada tema Hugo, dan selanjutnya membangun asset pipeline tingkat lanjut (Hugo Pipes) menggunakan PostCSS. Kami akan membahas ini secara detail, mulai dari fondasi arsitektur hingga optimasi performa matematis.

---
## 1. Evolusi CSS Utility-First dan Pendekatan Berorientasi Komponen

Sebelum masuk ke langkah-langkah implementasi Tailwind CSS, sangat bermanfaat untuk memahami secara mendalam sejarah dan evolusi filosofi desain CSS di balik mengapa kita harus menggunakan Tailwind CSS.

### Keterbatasan Desain CSS Tradisional (BEM dan OOCSS)
Dalam pengembangan web di masa lalu, memberikan penamaan kelas semantik dianggap sebagai praktik terbaik. Misalnya, saat membuat komponen kartu, kita memisahkan HTML dan CSS seperti ini.

```html
<div class="card">
  <img class="card__image" src="image.jpg" alt="thumbnail">
  <div class="card__content">
    <h2 class="card__title">Judul</h2>
    <p class="card__description">Teks deskripsi ada di sini.</p>
  </div>
</div>
```

```css
.card {
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  background-color: #ffffff;
  overflow: hidden;
}
.card__title {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333333;
}
/* Kode gaya (style) lebih lanjut berikutnya */
```

Desain berbasis BEM (Block Element Modifier) seperti ini berfungsi baik saat ukuran proyek masih kecil, tetapi cenderung menimbulkan masalah berikut:

1. **Penamaan yang Melelahkan dan Habis**: Setiap kali kita membuat komponen serupa, kita harus memikirkan nama kelas baru (misalnya, `card-news`, `card-featured`).
2. **Pembengkakan CSS**: Setiap kali fitur baru ditambahkan, baris CSS terus bertambah. Karena rasa takut "tidak tahu di mana CSS tersebut digunakan", kode jarang dihapus, dan dead code menumpuk.
3. **Berpindah berkas**: Memisahkan HTML dan CSS dapat mengharuskan perpindahan berkas saat mengedit. Dampaknya bergantung pada ukuran proyek dan alur kerja.
### Pergeseran Paradigma oleh Tailwind CSS
Tailwind CSS dapat mengurangi sebagian masalah tersebut dengan menggabungkan utility class. Komponen kartu di atas dapat ditulis dengan Tailwind CSS seperti berikut:

```html
<div class="rounded-lg shadow-md bg-white overflow-hidden">
  <img class="w-full h-48 object-cover" src="image.jpg" alt="thumbnail">
  <div class="p-6">
    <h2 class="text-2xl font-bold text-gray-800">Judul</h2>
    <p class="mt-2 text-gray-600">Teks deskripsi ada di sini.</p>
  </div>
</div>
```

Tailwind v4 memindai sumber yang didaftarkan dan menghasilkan CSS untuk kandidat class yang terdeteksi. Class yang dirangkai dinamis dari potongan teks mungkin tidak terdeteksi.

---

## 2. Arsitektur Hugo Pipes dan PostCSS

Hugo Pipes dapat menjalankan plugin PostCSS dengan `resources.PostCSS` dan memasukkan hasilnya ke pipeline aset Hugo. Pada Tailwind CSS v4, plugin PostCSS tersedia dalam paket terpisah `@tailwindcss/postcss`. Tailwind mendeteksi kandidat class pada sumber yang didaftarkan dan menghasilkan utility CSS yang sesuai. Versi 4 juga menangani import dan vendor prefix.

```mermaid
flowchart TD
    A["CSS source"] --> B["PostCSS parser"]
    B --> C["@tailwindcss/postcss v4"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Import handling and vendor prefixes"]
    F --> G["Compiled CSS"]
```

## 3. Pengaturan Lingkungan dan Prasyarat

### Prasyarat

Pipeline PostCSS ini cukup menggunakan edisi standard Hugo terbaru, Node.js (LTS disarankan), dan npm. Hugo Extended tidak diperlukan untuk PostCSS. Jika memakai Sass/SCSS, periksa persyaratan versi Hugo Anda.

### Paket npm

Di root proyek (sejajar dengan `hugo.toml`), inisialisasi npm dan pasang plugin PostCSS Tailwind v4 serta CLI yang dipanggil Hugo sebagai dev dependencies.

Tailwind CSS v4 menggunakan fitur CSS modern. Periksa rentang browser yang didukung sebelum mengadopsinya.

```bash
hugo version
node -v
npm -v
npm init -y
npm install -D tailwindcss @tailwindcss/postcss postcss postcss-cli
```

## 4. Pembuatan File Konfigurasi (PostCSS & Tailwind CSS)

### Konfigurasi PostCSS dan CSS

Tailwind v4 tidak memuat `tailwind.config.js` secara otomatis. Contoh ini mendaftarkan Markdown, layout, dan template tema Hugo dengan direktif CSS `@source`. Path dihitung relatif terhadap berkas CSS. Class yang dirangkai secara dinamis dari potongan string mungkin tidak terdeteksi; tulis nama class lengkap atau daftarkan sumbernya secara eksplisit.

**File: `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

**File: `postcss.config.js`**

```javascript
module.exports = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

## 5. Membangun Asset [Pipeline](https://kenji.blog/id/p/cicd-pipeline-github-actions-best-practices/) CSS di Hugo

Setelah konfigurasi selesai, mari integrasikan Tailwind CSS ke sisi tema Hugo.

### 5-1. Membuat file CSS sebagai Entry Point

Buat file CSS sebagai entry point di direktori `assets/css/` (buat direktorinya jika belum ada). Kita akan menyebutnya `main.css`.

**Path file: `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

### 5-2. Mengedit File [Layout](https://kenji.blog/id/p/browser-rendering-mechanism-dom-paint/) (head.html)

Selanjutnya, ambil file CSS di atas dari template Hugo dan tulis pipeline untuk memprosesnya menggunakan PostCSS. Umumnya, Anda mengedit sebagian template (partial template) yang mendefinisikan tag `<head>` (contoh: `layouts/partials/head.html`).

**Path file: `layouts/partials/head.html`**

```go-html-template
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ .Title }} | {{ .Site.Title }}</title>

  <!-- Mengambil assets/css/main.css -->
  {{ $css := resources.Get "css/main.css" }}

  <!-- Process CSS with PostCSS -->
  {{ $css = $css | resources.PostCSS }}

  <!-- Pipeline optimasi aset untuk Production -->
  {{ if hugo.IsProduction }}
    <!-- 1. Minify (Kompresi) -->
    {{ $css = $css | minify }}
    <!-- 2. Fingerprint (Penambahan hash untuk cache busting) -->
    {{ $css = $css | fingerprint "sha512" }}
    <!-- 3. Mencetak tag termasuk SRI (Subresource Integrity) -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}" integrity="{{ $css.Data.Integrity }}" crossorigin="anonymous">
  {{ else }}
    <!-- Tanpa kompresi di lingkungan Development, output langsung (memprioritaskan kecepatan build) -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}">
  {{ end }}
</head>
```

#### Penjelasan [Pipeline](https://kenji.blog/id/p/cicd-pipeline-github-actions-best-practices/) dan Diagram Mermaid

Kami akan menggambarkan bagaimana kode template [Go](https://kenji.blog/id/p/programming-languages-history-paradigm-evolution/) di atas memproses file CSS secara terstruktur melalui pipeline.

```mermaid
flowchart TD
    A["assets/css/main.css"] --> B["Hugo resources.PostCSS"]
    B --> C["Tailwind CSS v4 plugin"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Minify and fingerprint in production"]
```

1. **`resources.Get`**: Mencari file yang ditentukan dalam direktori `assets` dan memuatnya sebagai objek sumber daya di memori.
2. **`resources.PostCSS`**: Hugo membaca konfigurasi PostCSS proyek dan menggunakan `@tailwindcss/postcss` untuk memindai sumber serta menghasilkan CSS. Tailwind v4 menangani import dan vendor prefix, sehingga Autoprefixer tidak perlu ditambahkan terpisah.
3. **`minify`**: Selama build produksi (seperti `hugo --environment production`), menghapus spasi atau komentar yang tidak diperlukan untuk mengecilkan ukuran file.
4. **`fingerprint`**: Menghitung hash SHA berdasarkan konten file dan menambahkannya ke nama file (contoh: `main.ab12cd...css`). Hal ini mewujudkan "cache busting" yang memaksa browser untuk memuat ulang file baru ketika CSS diperbarui, meskipun tetap memanfaatkan caching yang kuat.
5. **`integrity`**: Menghasilkan atribut SRI untuk mencegah peretasan melalui CDN atau hal lainnya menggunakan nilai hash yang dihitung oleh Fingerprint.

---
## 6. Analisis Kinerja Matematis dalam Optimasi CSS

Tailwind menghasilkan CSS dari kandidat class yang terdeteksi, tetapi tidak ada persentase pengurangan atau ukuran keluaran yang berlaku umum. Hasilnya bergantung pada tema, CSS khusus, plugin, sumber yang dipindai, dan class yang digunakan.

Sebagai model sederhana, ukuran transfer setelah kompresi dapat ditulis sebagai berikut. Ukur rasio kompresi dengan CSS dan konfigurasi server yang sebenarnya.

$$ S_{wire} \approx S_{css} \times (1 - R_{compress}) $$

First Contentful Paint (FCP) bergantung pada jalur kritis: pengiriman HTML dan CSS yang memblokir render, parsing CSS, serta pengecatan. HTTP/2 atau HTTP/3, penggunaan ulang koneksi, cache, pemuatan stylesheet, dan perangkat juga berpengaruh, sehingga penjumlahan RTT sederhana bukan model umum yang akurat. Pengurangan CSS dapat membantu FCP jika transfer CSS benar-benar menjadi bottleneck. Ukur ukuran CSS dan Core Web Vitals pada situs yang diterbitkan.

## 7. Menjalankan Server Pengembangan dan Memeriksa Hot Reload

Setelah semua pengaturan selesai, jalankan server pengembangan Hugo dan pastikan Tailwind CSS berfungsi dengan baik.

```bash
hugo server -D
```

Akses `http://localhost:1313/` pada browser dan pastikan situs ditampilkan.
Buka file konten Markdown atau template Hugo (file di bawah `layouts/`), dan cobalah menambahkan beberapa kelas.

```html
<!-- Contoh penerapan kelas Tailwind untuk pengujian -->
<div class="bg-gradient-to-r from-blue-500 to-purple-600 text-white p-8 rounded-xl shadow-2xl text-center transform transition duration-500 hover:scale-105">
  <h1 class="text-4xl font-extrabold tracking-tight">Tailwind CSS + Hugo is Awesome!</h1>
  <p class="mt-4 text-lg font-medium">Pastikan hot reload langsung terefleksi dalam hitungan detik.</p>
</div>
```

Setelah disimpan, Hugo dan PostCSS dapat mendeteksi perubahan, membuat ulang CSS, lalu memberi tahu browser melalui server pengembangan. Waktunya bergantung pada berkas yang dipantau, plugin, dan lingkungan; pembaruan instan atau dalam milidetik tidak dijamin.

### Pemecahan Masalah (Troubleshooting): Jika Style Tidak Terefleksikan

Jika perubahan tidak terefleksikan, harap periksa poin-poin berikut:

1. **Deteksi sumber Tailwind v4**: Periksa path `@source` relatif terhadap `assets/css/main.css`, path tema, dan keberadaan nama class lengkap pada sumber yang dipindai.
2. **Error PostCSS**: Pastikan `postcss-cli` dan `@tailwindcss/postcss` terpasang serta `postcss.config.js` di root proyek valid.
3. **Membersihkan Cache Hugo**
   Dalam kasus yang jarang terjadi, cache Hugo dapat menyisakan file CSS lama. Hentikan server, dan jalankan lagi dengan `hugo server --ignoreCache`, atau hapus direktori sementara OS (seperti `/tmp/hugo_cache/`).

---

## 8. Build Lingkungan Produksi dan Peningkatan Lebih Lanjut

Untuk membuat CSS produksi, jalankan `hugo --minify --environment production`. Hugo tidak memerlukan `NODE_ENV` untuk memilih lingkungan produksi.

### Menata Markdown dengan plugin Typography

Plugin Typography dapat menerapkan gaya bawaan pada heading, paragraf, dan elemen HTML lain yang dihasilkan dari Markdown. Tailwind v4 memuat plugin melalui direktif CSS `@plugin`.

1. Pasang
   ```bash
   npm install -D @tailwindcss/typography
   ```
2. Tambahkan ke `assets/css/main.css`
   ```css
   @plugin "@tailwindcss/typography";
   ```
3. Terapkan di template
   ```go-html-template
   <article class="prose prose-lg prose-blue mx-auto mt-10">
     {{ .Content }}
   </article>
   ```

Class `prose` menata elemen HTML yang dihasilkan dari Markdown. Sesuaikan hasilnya dengan plugin dan tema yang digunakan.

## 9. Kesimpulan: Ekosistem Frontend yang Sangat Maintenable (Dapat Dipelihara)

Tailwind CSS v4 dapat menghasilkan CSS situs statis melalui Hugo Pipes dan PostCSS. Sesuaikan plugin PostCSS, deteksi sumber, dan pipeline resource Hugo. Ukuran CSS, Core Web Vitals, dan waktu build ulang saat pengembangan bergantung pada proyek dan lingkungan. Periksa deteksi class dan hasil render, lalu ukur situs yang diterbitkan.

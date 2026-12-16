---
title: "Evolusi CI/CD: Jejak dari Jenkins ke GitHub Actions dan GitOps"
description: "Teknologi yang menjadikan rilis perangkat lunak sebagai 'pekerjaan membosankan'. Mengungkap sejarah dan praktik dari teror penerapan manual hingga GitOps."
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## Pengantar: "Teror" Bernama Deployment dan Toil

Dulu, merilis perangkat lunak identik dengan "teror". Para insinyur berkumpul pada malam hari atau hari libur, secara manual mengoperasikan klien FTP, dan mengunggah file ke server. Sebuah file Excel panjang bernama "Panduan Langkah-langkah" dipenuhi daftar periksa yang tak terhitung jumlahnya, dan jika ada satu kesalahan saja, sistem akan diam, diikuti dengan kerja semalaman (death march) untuk melakukan rollback.

Deployment manual ini adalah contoh utama dari "toil" (upaya berulang yang tidak produktif). Toil mengurangi motivasi insinyur dan merampas waktu untuk inovasi. Artikel ini akan membahas lebih dalam tentang jejak epik bagaimana CI/CD (Continuous Integration/Continuous Delivery) berevolusi dari era kelam deployment manual hingga GitOps modern, dan bagaimana hal itu secara fundamental mengubah dunia pengembangan perangkat lunak.

## Bab 1: Extreme Programming (XP) dan Lahirnya Continuous Integration

Continuous Integration (CI) adalah praktik pengembangan yang mengintegrasikan perubahan secara sering dan memvalidasinya setiap kali melalui build dan pengujian. Extreme Programming (XP), yang dikemukakan Kent Beck dan lainnya pada akhir 1990-an, adalah contoh penting yang membantu memopulerkan dan memformalkan praktik ini bagi tim. Sejarah CI tidak hanya berasal dari XP.

Pada saat itu, pendekatan "Big Bang Integration" sangat umum di lapangan. Setiap pengembang akan menulis kode secara independen selama berminggu-minggu hingga berbulan-bulan, lalu mencoba menggabungkan (mengintegrasikan) semua kode pada akhirnya. Namun, hampir setiap saat, "badai konflik merge" akan terjadi. Mereka membuang banyak waktu hanya untuk mengidentifikasi perubahan siapa yang menyebabkan sistem rusak.

XP mencoba memecahkan masalah ini dengan "sering menggabungkan". Pengembang menggabungkan kode ke cabang utama (main branch) beberapa kali sehari dan menjalankan pengujian otomatis setiap kalinya. Filosofinya adalah "jika rusak, segera sadari dan perbaiki". Namun, untuk mempraktikkan ini, diperlukan sistem di mana kompilasi dan pengujian dapat diotomatisasi dan dijalankan dengan mudah oleh siapa saja.

## Bab 2: Demokratisasi Otomatisasi dengan Hudson (Jenkins)

Pada pertengahan 2000-an, "Hudson", yang kemudian dikenal sebagai "Jenkins", mulai banyak digunakan untuk mengotomatiskan CI.

Dikembangkan oleh Kohsuke Kawaguchi, Hudson mendapatkan popularitas luar biasa sebagai server CI sumber terbuka berbasis Java. Yang membuat Jenkins revolusioner adalah ekosistem plugin-nya yang kuat. Ia dapat berintegrasi dengan lancar dengan berbagai alat, mulai dari sistem kontrol versi (Subversion atau Git), alat kompilasi (Ant, Maven, Gradle), kerangka pengujian, hingga alat notifikasi (email atau Slack).

```mermaid
graph TD
    A["Pengembang"] -- "Komit Kode" --> B["Repositori Git"]
    B -- "Webhook" --> C["Server Jenkins"]
    C -- "Jalankan Build" --> D["Kompilasi"]
    D -- "Sukses" --> E["Pengujian Otomatis"]
    E -- "Sukses" --> F["Persiapan Deployment"]
    E -- "Gagal" --> G["Notifikasi Error"]
```

Jenkins menghubungkan beragam alat melalui plugin dan memudahkan tim menerapkan build serta pengujian otomatis. Berbagi hasil build juga membantu tim mendeteksi dan memperbaiki kegagalan lebih awal.

Namun, Jenkins juga memiliki tantangan. Pemeliharaan operasi server diperlukan, dan seringkali terjebak dalam "neraka plugin" di mana ketergantungan plugin menjadi rumit. Selain itu, konfigurasi sering dilakukan melalui GUI, yang dirasa kurang memadai dari perspektif Infrastructure as Code (Infrastruktur sebagai Kode).

## Bab 3: Penggabungan dengan Teknologi Kontainer (Docker)

Pada tahun 2013, dengan munculnya Docker, paradigma pengembangan perangkat lunak berubah drastis. Alasan lama "ini berjalan di mesin saya" (It works on my machine) menjadi masa lalu berkat teknologi kontainer.

Penggunaan CI/CD bersama kontainer dapat membantu menyelaraskan lingkungan dan meningkatkan reproduktibilitas delivery. Mengemas aplikasi, pustaka, dan runtime ke dalam image tidak menghilangkan semua perbedaan kernel host, perangkat keras, konfigurasi, atau layanan eksternal. Kontainer saja tidak dapat sepenuhnya menghapus perbedaan antara lingkungan pengembangan, pengujian, dan produksi.

Tim yang menggunakan kontainer dapat membuat image kontainer sebagai artefak CI selain file yang dapat dieksekusi. Image dapat disimpan di registri, lalu didistribusikan dan di-deploy ke berbagai lingkungan melalui proses CD. Artefak dan prosedur rilis berbeda-beda menurut proyek.

## Bab 4: GitHub Actions dan Runner CI/CD Terkelola

Layanan CI/CD berbasis cloud seperti Travis CI dan CircleCI berkembang sebagai pilihan untuk mengurangi beban pengelolaan server Jenkins; kemudian GitHub juga menyediakan GitHub Actions. Pilihan layanan bergantung pada platform pengembangan yang ada, kebutuhan, biaya, dan model operasi.

GitHub Actions memungkinkan definisi workflow yang merespons peristiwa di repositori GitHub. Workflow biasanya disimpan sebagai file YAML di `.github/workflows`. Job dapat berjalan pada runner yang di-host GitHub atau dikelola sendiri; izin, akses jaringan, dan pengelolaan lingkungan bergantung pada konfigurasi.

Runner yang di-host GitHub mengurangi kebutuhan tim untuk memelihara host runner sendiri. Jika menggunakan runner yang dikelola sendiri, tim tetap bertanggung jawab atas host dan keamanannya. Actions yang dapat digunakan kembali bisa digabungkan ke dalam pipeline, tetapi izin dan keandalan Actions pihak ketiga juga perlu dinilai.

```mermaid
graph LR
    A["Pull Request"] -- "Pemicu (Trigger)" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["Pemeriksaan Status"]
    C -- "Lulus" --> D["Izinkan Merge"]
    D -- "Merge" --> E["Build Kontainer Produksi"]
```

## Bab 5: GitOps — Pengelolaan Keadaan dengan Pendekatan Pull

GitOps adalah praktik operasi yang mendeklarasikan keadaan yang diinginkan dari sistem terkelola, mengambilnya dari sumber berversi melalui agen, lalu terus-menerus merekonsiliasikannya dengan keadaan aktual. OpenGitOps menjelaskan prinsipnya sebagai deklaratif, berversi dan tidak berubah, diambil secara otomatis, serta direkonsiliasi terus-menerus. Repositori Git dapat menjadi sumber keadaan yang diinginkan untuk sumber daya terkelola; ini tidak berarti semua fakta sistem atau rahasia harus disimpan dalam satu repositori Git.

Deployment tanpa agen GitOps dapat menerapkan perubahan ke lingkungan sasaran dari pipeline CI/CD. Pipeline tersebut mungkin memiliki kredensial untuk lingkungan itu, sehingga izinnya perlu dikelola. Dalam model apa pun, perubahan manual pada produksi dapat menyebabkan drift antara konfigurasi yang dideklarasikan dan keadaan aktual.

Alat seperti Argo CD dan Flux dapat menerapkan model pull, dengan agen yang mengambil dan merekonsiliasi keadaan yang diinginkan.

1. **Definisi deklaratif**: Deklarasikan keadaan yang diinginkan dari infrastruktur dan aplikasi terkelola menggunakan manifest Kubernetes, chart Helm, atau konfigurasi serupa.
2. **Pengambilan otomatis**: Agen GitOps mengambil keadaan yang diinginkan dari sumber seperti repositori Git. Frekuensi pengambilan dan metode notifikasi bergantung pada konfigurasi alat.
3. **Rekonsiliasi berkelanjutan**: Jika keadaan yang dideklarasikan berbeda dari keadaan aktual, agen mendeteksi perbedaan dan mencoba menyinkronkan menuju keadaan yang diinginkan sesuai kebijakan yang dikonfigurasi. Sinkronisasi dapat gagal atau memerlukan persetujuan maupun konfigurasi tambahan.

```mermaid
graph TD
    A["Repositori Git Kode Aplikasi"] -- "Pipeline CI" --> B["Registri Kontainer"]
    B -- "Pembaruan Citra" --> C["Repositori Git Manifes"]
    D["Pengembang"] -- "Komit Perubahan Konfigurasi" --> C
    C -- "Memantau (Pull)" --> E["ArgoCD (Dalam Cluster Kubernetes)"]
    E -- "Menerapkan Keadaan" --> F["Lingkungan Produksi"]
    E -- "Penyembuhan Diri" --> F
```

Dengan GitOps, tim dapat meninjau dan mencatat perubahan keadaan yang diinginkan di Git, lalu men-deploy melalui rekonsiliasi agen. Untuk membatalkan perubahan, konfigurasi yang diinginkan dapat dikembalikan ke keadaan terdahulu di Git dan disinkronkan ulang. Penerapan tidak selalu langsung terjadi; kesalahan sinkronisasi atau perubahan basis data dapat membuat Git revert saja tidak cukup untuk pemulihan yang aman.

## Kesimpulan: Untuk Menjadikan Rilis "Membosankan"

Praktik CI/CD dan GitOps yang matang bertujuan membuat rilis lebih dapat diprediksi melalui prosedur yang dapat diverifikasi dan diulang.

Dari unggahan FTP manual dan praktik XP hingga plugin Jenkins, standardisasi lingkungan dengan Docker, runner GitHub Actions yang dikelola, dan rekonsiliasi berkelanjutan oleh agen GitOps, perubahan ini merupakan bagian dari upaya mengurangi pekerjaan manual dan membantu pengembang berfokus pada pekerjaan bernilai.

Teknologi dan praktik operasi akan terus berubah. Mengotomatiskan pekerjaan berulang dan menyampaikan nilai sambil memeriksa kualitas tetap menjadi gagasan berguna saat merancang CI/CD.

## Referensi

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

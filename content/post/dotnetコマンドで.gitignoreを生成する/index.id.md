---
title: "Membuat .gitignore dengan Perintah dotnet"
slug: "dotnetPerintahで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "Cara membuat .gitignore untuk proyek dengan .NET SDK, memasang SDK LTS yang masih didukung, dan mencegah penggantian file yang sudah ada tanpa sengaja."
---
## Memasang .NET SDK

`dotnet new gitignore` adalah templat bawaan .NET SDK. Per 12 Desember 2026, .NET 10 adalah rilis LTS yang masih didukung. Dukungan .NET 6 berakhir pada 12 November 2024, jadi jangan gunakan versi itu untuk instalasi baru.

Di Windows, pasang .NET 10 SDK dengan WinGet. Buka terminal sebagai administrator jika memasangnya untuk seluruh sistem.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Periksa SDK yang terpasang dengan:

```sh
dotnet --list-sdks
```

## Membuat .gitignore

Di terminal, pindah ke direktori utama repositori lalu jalankan:

```sh
dotnet new gitignore
```

Perintah tersebut membuat `.gitignore`. Tinjau file sebelum melakukan commit. Templat disertakan dalam SDK, sehingga aturannya dapat berubah ant versi SDK. Cuplikan ini dihasilkan dengan .NET SDK 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

Jika `.gitignore` sudah ada, perintah berhenti dengan kode keluar 73 dan mempertahankan file tersebut. Untuk menggantinya secara sengaja, tinjau atau cadangkan file lama terlebih dahulu, lalu gunakan `--force`. Opsi `--dry-run` dapat dipakai untuk melihat ringkasan sebelum menjalankan perubahan.

Menambahkan file yang sudah dilacak Git ke `.gitignore` tidak menghapusnya dari indeks Git.

## Referensi

- [Memasang .NET di Windows](https://learn.microsoft.com/en-us/dotnet/core/install/windows)
- [Kebijakan dukungan .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [Templat bawaan untuk dotnet new](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-sdk-templates)

Informasi diperiksa pada 12 Desember 2026.

---
title: 'Wajib Dilihat oleh Pengembang Aplikasi Windows! Cara Menyematkan Sertifikat Mandiri ke MSIX untuk Instalasi Lokal'
slug: "msixにSertifikat Diri SendiriをつけてInstalasiできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "sertifikat yang ditandatangani sendiri", "instalasi"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Panduan PowerShell dan SignTool untuk membuat, memercayai, dan menggunakan sertifikat bertanda tangan sendiri saat menandatangani MSIX untuk pengembangan dan pengujian lokal.'
---

# Menginstal MSIX dengan Sertifikat yang Ditandatangani Sendiri

Paket MSIX memerlukan tanda tangan yang valid agar dapat dipasang. Untuk pengembangan dan pengujian, sertifikat bertanda tangan sendiri dapat digunakan, tetapi nama Publisher harus cocok dengan manifes dan setiap perangkat uji harus memercayainya. Cara ini bukan untuk distribusi publik.
---

## 1. Membuat Sertifikat yang Ditandatangani Sendiri

Buat sertifikat untuk pengembangan dan pengujian. `CN=MyPublisher` hanyalah contoh: ganti dengan nilai persis atribut `Identity Publisher` di `AppxManifest.xml`. Perintah ini membuat sertifikat penandatanganan kode di penyimpanan sertifikat pengguna saat ini. Sertifikat bertanda tangan sendiri hanya untuk pengembangan dan pengujian.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Ekspor sertifikat publik (.cer)

Ekspor bagian publik sertifikat penandatanganan sebagai berkas `.cer`. Berkas ini tidak berisi kunci privat.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Percayai sertifikat pada perangkat uji

Di setiap perangkat uji, buka PowerShell sebagai administrator lalu impor sertifikat publik ke penyimpanan `TrustedPeople` pada Local Computer. Jangan memasukkan sertifikat penandatanganan bertanda tangan sendiri ke Trusted Root Certification Authorities; sertifikat non-root di sana akan memperluas kepercayaan perangkat secara tidak perlu.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. Tandatangani dan verifikasi MSIX

Gunakan `SignTool` dari Windows SDK dengan thumbprint sertifikat dalam penyimpanan, lalu verifikasi tanda tangannya. `/fd SHA256` harus sesuai dengan metode hash paket; SHA256 lazim untuk MSIX. Subjek sertifikat juga harus cocok dengan Publisher paket.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. Memasang MSIX secara lokal

Setelah sertifikat dipercaya, klik dua kali berkas `.msix` di File Explorer atau jalankan perintah berikut. Pada Windows 10 versi 2004 ke atas dan Windows 11, MSIX bertanda tangan non-Store umumnya dapat dipasang tanpa mengaktifkan sideloading secara terpisah. Windows 10 versi lama atau perangkat terkelola mungkin memerlukan perubahan setelan atau kebijakan. `Add-AppxPackage` memasang aplikasi untuk pengguna saat ini.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Kesimpulan

Gunakan sertifikat bertanda tangan sendiri hanya pada perangkat pengembangan atau pengujian yang dikelola, dan berikan hanya berkas publik `.cer` kepada penguji. Jangan membagikan kunci privat atau PFX. Untuk distribusi publik, gunakan penandatanganan Microsoft Store, Azure Artifact Signing, atau metode lain yang dipercaya perangkat tujuan.

## 7. Referensi

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---

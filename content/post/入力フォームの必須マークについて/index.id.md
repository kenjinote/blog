---
title: 'Optimasi Tanda Wajib di Formulir Input | Praktik Terbaik yang Dipelajari dari Pedoman UI Luar Negeri'
slug: "Formulir Inputの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["Formulir Input", "Pengembangan Web", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'Cara menandai kolom formulir wajib berdasarkan panduan W3C WAI, menggunakan label yang jelas dan atribut native HTML required.'
---

## 1. Cara menandai kolom wajib

Sebelum formulir, jelaskan kolom mana yang wajib atau opsional dan sampaikan format masukan yang diperlukan. Jika semua kolom wajib, nyatakan demikian. Jika keduanya ada, bedakan secara konsisten.

Kata “wajib” pada label setiap kolom yang harus diisi membuat statusnya jelas. Jika memakai tanda bintang (*), jelaskan artinya sebelum formulir. Jangan hanya mengandalkan warna atau simbol.

Penanda visual dan status wajib yang dibaca program memiliki fungsi berbeda. Pasang atribut native `required` pada kontrol HTML wajib dan hubungkan setiap kontrol dengan labelnya. Pada input HTML native, menambahkan `aria-required` di samping `required` umumnya tidak diperlukan.

## 2. Contoh HTML

Contoh ini menempatkan instruksi sebelum formulir, mencantumkan kata “wajib” di label, dan memakai atribut native `required` pada input.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

Gunakan satu cara penandaan yang konsisten dan tunjukkan kolom yang perlu diperbaiki saat terjadi kesalahan. Validasi masukan juga di server; validasi browser saja tidak cukup.

## 3. Referensi

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)

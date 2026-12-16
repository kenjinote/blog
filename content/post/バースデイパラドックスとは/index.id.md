---
title: 'Apa itu Paradoks Ulang Tahun? Alasan Mengapa Peluang Dua Orang Berulang Tahun Sama dalam Grup Berisi 23 Orang Lebih dari 50%'
slug: "バースデイParadoksとは"
date: 2024-04-02T01:20:50+09:00
tags: ["Matematika", "Paradoks"]
draft: false
math: true
image: "img.webp"
categories: ["math-cryptography-quantum"]
description: 'Apakah mungkin peluang ada dua orang dengan hari ulang tahun yang sama dalam sebuah grup berisi 23 orang mencapai lebih dari 50%!? Kami akan menjelaskan fenomena aneh yang berlawanan dengan intuisi ini, yaitu ''Paradoks Ulang Tahun'', dengan alasan matematis dan rumus perhitungan yang mudah dipahami. Mari rasakan keajaiban probabilitas.'
---

## Tahukah Anda tentang paradoks ulang tahun?

Saya akan menceritakan kisah yang sedikit aneh.
Menurut Anda, berapa banyak orang yang harus berkumpul agar "probabilitas ada orang yang memiliki hari ulang tahun yang sama" menjadi tinggi?

Misalnya, satu tahun memiliki 365 hari, jadi ketika dikatakan "jika 23 orang berkumpul, probabilitas ada orang yang berulang tahun sama adalah 50% atau lebih"... rasanya sedikit bertentangan dengan intuisi, bukan?

Namun ini **benar-benar 50% atau lebih.**


Baca penurunan lengkap: [Paradoks ulang tahun: penjelasan lengkap](/id/p/birthday-paradox/)
---

## Mengapa hal seperti itu bisa terjadi?

Fenomena ini disebut "[paradoks ulang tahun](/id/p/birthday-paradox/)".
Namanya memang "paradoks", tetapi ada alasan matematis yang masuk akal.

Jika jumlah orang adalah "n", maka **probabilitas tidak ada orang yang ulang tahunnya sama** dapat dihitung dengan rumus berikut:

Perhitungan ini mengasumsikan ulang tahun setiap orang saling independen dan setiap hari dari 365 hari memiliki peluang yang sama; tanggal kabisat diabaikan. Tanggal lahir sebenarnya tidak tersebar secara seragam sempurna.

1 ≤ n ≤ 365:

```text
P(tidak ada yang sama) = 365/365 × 364/365 × 363/365 × ... × (365 - n + 1)/365
```

Untuk n > 365, probabilitas kecocokan adalah 1.

Dengan menguranginya dari 1, kita akan mendapatkan "probabilitas ulang tahun sama dengan seseorang".

---

## Melihat hasilnya...

| Jumlah Orang | Probabilitas orang dengan ulang tahun sama |
| --- | ------------------ |
| 10 orang | Sekitar 11,7% |
| 20 orang | Sekitar 41,1% |
| 23 orang | **Sekitar 50,7% (Perhatikan di sini!)** |
| 30 orang | Sekitar 70,6% |
| 70 orang | **Luar biasa sekitar 99,9%!** |

Dengan kata lain, dengan hanya **23 orang**, ada kemungkinan lebih dari setengah bahwa ada orang yang berulang tahun pada hari yang sama.
Sepertinya ini juga sangat berlaku di kelas sekolah atau rapat di tempat kerja.

---

Yang dihitung adalah kecocokan antara pasangan mana pun dalam kelompok, bukan kecocokan dengan satu orang tertentu. Di antara 23 orang terdapat 253 pasangan. Jika jumlahnya lebih dari 365, kecocokan pasti terjadi menurut prinsip rumah merpati.

## Kesimpulan: Perbedaan antara intuisi dan matematika itu menarik

"[Paradoks ulang tahun](/id/p/birthday-paradox/)" adalah contoh menarik di mana intuisi kita berbeda dengan probabilitas matematika yang sebenarnya.
Jika Anda mengetahui hal-hal seperti ini, Anda mungkin bisa memeriahkan obrolan ringan atau kuis!

---

## Tautan Referensi

- [Columbia University: The birthday problem (uniform 365-day model and 23-person calculation)](https://www.cs.columbia.edu/~gtchuang/discrete/lectures/Lecture17.pdf)
- [Wolfram MathWorld: Birthday Problem (general formula and assumptions)](https://mathworld.wolfram.com/BirthdayProblem.html)

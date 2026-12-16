---
title: "Algoritma Euclidean: cara efisien menghitung FPB"
description: "Panduan komprehensif tentang Algoritma Euclidean untuk menghitung Faktor Persekutuan Terbesar (FPB), mencakup mekanika, implementasi, kompleksitas, teorema Lamé, Algoritma Euclidean Diperluas, dan aplikasinya dalam kriptografi RSA."
slug: "euclidean-algorithm"
date: 2026-09-20T15:00:00+09:00
lastmod: 2026-12-13T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["algorithm", "math", "python", "cpp", "gcd", "cryptography"]
---

# Apa itu Algoritma Euclidean?

Algoritma Euclidean adalah metode iteratif untuk mencari Faktor Persekutuan Terbesar (FPB) dari dua bilangan bulat nonnegatif, dengan mengecualikan pasangan (0, 0). Proposisi 1–2 Buku VII *Elements* menjelaskan prosedur berulang untuk mencari ukuran bersama. Bentuk modern dengan hasil bagi dan sisa menyatakan gagasan dasar yang sama, tetapi asal-usul tepat metode ini dan apakah Euclid yang menciptakannya tidak diketahui dengan pasti. Lihat [Proposisi 2 Buku VII](https://www.claymath.org/library/historical/euclid/files/elem.7.2.html).

Metode ini mengulang pembagian dan pengambilan sisa; faktorisasi prima kedua bilangan tidak diperlukan. FPB bilangan bulat besar pun dapat dihitung secara efisien. Jumlah langkahnya tumbuh secara logaritmik terhadap nilai masukan; ini menghitung langkah pembagian, bukan biaya setiap pembagian bilangan berpresisi arbitrer.

## Teorema Dasar dan Mekanika

Misalkan $\gcd(a, b)$ menyatakan faktor persekutuan terbesar dari dua bilangan asli $a$ dan $b$ (di mana $a \ge b$).
Algoritma Euclidean didasarkan pada teorema sederhana berikut:

$$
a = bq + r \implies \gcd(a, b) = \gcd(b, r)
$$

Dengan kata lain, ini memanfaatkan properti: "Ketika $a$ dibagi $b$ , dengan hasil bagi $q$ dan sisa $r$ , FPB dari $a$ dan $b$ sama dengan FPB dari $b$ dan $r$ ."

Pada rumus ini, anggap $a\ge b>0$, dengan $q$ sebagai hasil bagi dan sisa $r$ memenuhi $0\le r<b$. Jika $b=0$, algoritma berhenti dan mengembalikan $a$.

### Bukti Teorema

Mengapa $\gcd(a, b) = \gcd(b, r)$ berlaku? Mari kita buktikan secara singkat.

1. Misalkan $d$ adalah sembarang pembagi persekutuan dari $a$ dan $b$ . Kemudian, kita dapat menyatakan $a = md$ dan $b = nd$ (di mana $m, n$ adalah bilangan bulat).
2. Dari $a = bq + r$ , kita dapatkan $r = a - bq$ .
3. Mensubstitusikan ekspresi ke dalam ini memberikan $r = md - (nd)q = d(m - nq)$ .
4. Karena $m - nq$ adalah bilangan bulat, $d$ juga merupakan pembagi dari $r$ . Oleh karena itu, sembarang pembagi persekutuan $d$ dari $a$ dan $b$ juga merupakan pembagi persekutuan dari $b$ dan $r$ .
5. Sebaliknya, misalkan $e$ adalah pembagi persekutuan dari $b$ dan $r$ , yang dapat ditulis sebagai $b = k e$ dan $r = l e$ .
6. $a = bq + r = (k e)q + l e = e(kq + l)$ , menjadikan $e$ pembagi dari $a$ . Dengan demikian, sembarang pembagi persekutuan $e$ dari $b$ dan $r$ juga merupakan pembagi persekutuan dari $a$ dan $b$ .
7. Oleh karena itu, himpunan pembagi persekutuan dari $\{a, b\}$ sangat cocok dengan himpunan pembagi persekutuan dari $\{b, r\}$ , dan nilai maksimumnya (faktor persekutuan terbesar) juga sama. $\blacksquare$

## Diagram Alir Algoritma

Dengan memanfaatkan properti ini, algoritma Euclidean berulang kali melakukan pembagian hingga sisanya mencapai $0$ .

```mermaid
flowchart TD
    Start["Mulai: Masukkan a, b"] --> Check{"b == 0 ?"}
    Check -- "Yes" --> End["FPB adalah a"]
    Check -- "No" --> Calc["r = a % b"]
    Calc --> Update["a = b, b = r"]
    Update --> Check
```

## Contoh Perhitungan Langkah demi Langkah

Sebagai contoh, mari kita cari faktor persekutuan terbesar dari $a = 1071$ dan $b = 1029$ .

1. $1071 \div 1029 = 1 \cdots 42$ (perbarui ke $a=1029, b=42$)
2. $1029 \div 42 = 24 \cdots 21$ (perbarui ke $a=42, b=21$)
3. $42 \div 21 = 2 \cdots 0$ (berakhir karena sisa adalah $0$)

Pembagi terakhir yang tersisa, $21$ , adalah faktor persekutuan terbesar dari $1071$ dan $1029$ .

## Implementasi Programmatik

### Implementasi dalam Python

Dalam Python, ada metode yang menggunakan fungsi rekursif dan metode yang menggunakan perulangan `while` . Metode perulangan lebih cepat karena tidak ada overhead dari pemanggilan fungsi.

Versi rekursif berguna untuk belajar, tetapi Python membatasi kedalaman rekursi; gunakan versi perulangan untuk masukan yang sangat besar.

```python
def gcd_loop(a: int, b: int) -> int:
    """
    Implementasi algoritma Euclidean menggunakan perulangan
    """
    while b != 0:
        a, b = b, a % b
    return a

def gcd_recursive(a: int, b: int) -> int:
    """
    Implementasi algoritma Euclidean menggunakan rekursi
    """
    if b == 0:
        return a
    return gcd_recursive(b, a % b)

print(gcd_loop(1071, 1029))  # Output: 21
```

### Implementasi dalam C++

Dalam C++17 dan versi lebih baru, `std::gcd` distandarisasi di header `<numeric>` , tetapi jika Anda mengimplementasikannya sendiri, akan terlihat seperti ini: [cppreference](https://en.cppreference.com/w/cpp/numeric/gcd).

```cpp
#include <iostream>

// Fungsi untuk menghitung faktor persekutuan terbesar (versi rekursif)
int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}

int main() {
    std::cout << "GCD: " << gcd(1071, 1029) << std::endl; // Output: 21
    return 0;
}
```

## Kompleksitas Waktu dan Teorema [Lamé](https://kenji.blog/id/p/lame/)

Seberapa cepat algoritma Euclidean? Mengenai kompleksitas komputasinya, **teorema Lamé** (Lamé's theorem), yang dibuktikan oleh matematikawan Prancis [Gabriel Lamé](https://kenji.blog/id/p/lame/) pada tahun 1844, sangat terkenal.

> **Teorema [Lamé](https://kenji.blog/id/p/lame/)**
> Jumlah langkah pembagian yang diperlukan untuk menerapkan algoritma Euclidean ke dua bilangan asli $a, b$ ($a > b$) paling banyak $5$ kali jumlah digit representasi desimal dari $b$ . [Statement](https://mathworld.wolfram.com/LamesTheorem.html).

Sebagai hasil, kompleksitas waktu algoritma adalah [$O(\log(\min(a, b)))$](https://kenji.blog/id/p/time-space-complexity-big-o-notation-examples/) .

Batas logaritmik ini mengasumsikan kedua masukan positif. Jika salah satu masukan nol, perulangan berhenti dalam paling banyak satu iterasi.

Ini adalah batas jumlah pembagian; pada bilangan berpresisi arbitrer, biaya setiap pembagian juga bertambah seiring panjang masukan.

Skenario terburuk (di mana jumlah pembagian dimaksimalkan) terjadi ketika dua bilangan berurutan dari deret [Fibonacci](https://kenji.blog/id/p/fibonacci/) disediakan. Misalnya, dalam proses mencari FPB dari $F_{n+2}$ dan $F_{n+1}$ , hasil baginya selalu $1$ , secara kontinu bertransisi ke bilangan [Fibonacci](https://kenji.blog/id/p/fibonacci/) yang lebih kecil.

## Algoritma Euclidean Diperluas

Perluasan algoritma untuk menemukan bilangan bulat $x, y$ yang memenuhi identitas Bézout (Bézout's identity) berikut, selain mencari faktor persekutuan terbesar, disebut **Algoritma Euclidean Diperluas** (Extended Euclidean algorithm).

$$
ax + by = \gcd(a, b)
$$

### Implementasi Algoritma Euclidean Diperluas

Dalam proses pengembalian dari pemanggilan rekursif, kita mundur untuk menghitung koefisien $x$ dan $y$ .

```python
def ext_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    Fungsi mengembalikan (gcd, x, y) yang memenuhi ax + by = gcd(a, b)
    """
    if b == 0:
        return a, 1, 0
    
    g, x1, y1 = ext_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    
    return g, x, y

g, x, y = ext_gcd(111, 30)
print(f"gcd: {g}, x: {x}, y: {y}")
# Output: gcd: 3, x: 3, y: -11
# Periksa: 111 * 3 + 30 * (-11) = 333 - 330 = 3
```

## Aplikasi dalam Masyarakat Modern (Kriptografi [RSA](https://kenji.blog/id/p/modern-cryptography-public-key-hash-signature/), dll.)

Algoritma Euclidean Diperluas bukan sekadar teka-teki matematika, melainkan teknologi esensial yang mendukung masyarakat internet modern.
Contoh utamanya adalah **kriptografi [RSA](https://kenji.blog/id/p/modern-cryptography-public-key-hash-signature/)** . Dalam proses pembuatan kunci enkripsi RSA, perlu ditemukan kunci privat $d$ (invers modular) yang memenuhi $e d \equiv 1 \pmod{\phi(N)}$ untuk suatu bilangan $e$ dan [fungsi totient Euler](https://kenji.blog/id/p/euler/) $\phi(N)$ .

Dalam pembuatan kunci RSA, $e$ dipilih agar $\gcd(e, \phi(N))=1$; syarat ini menjamin bahwa invers modular $d$ ada.
Karena ini dapat disusun ulang ke dalam bentuk $ed + k\phi(N) = 1$ , kita dapat menggunakan Algoritma Euclidean Diperluas untuk menghitung $d$ pada kecepatan yang sangat tinggi.

## Kesimpulan

Buku VII *Elements* memuat prosedur kuno untuk mencari ukuran bersama yang berkaitan dengan metode ini. Saat ini, algoritma tersebut tetap menjadi cara praktis untuk menghitung FPB; versi perluasannya juga membantu mencari invers modular yang digunakan dalam RSA.

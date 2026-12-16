---
title: "Pengetahuan Dasar Komputer"
slug: "KomputerのPengetahuan Dasar"
date: 2024-09-19T01:10:20+09:00
tags: ["Komputer", "Pengetahuan Dasar"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "Pengantar fungsi komputer dan cara menjalankan program, disertai contoh penjumlahan C++ dengan validasi masukan."
---
# Pengetahuan Dasar Komputer

Apa itu komputer?

## Definisi komputer

Model dasar membagi fungsi komputer menjadi lima unit berikut:

1. Unit masukan
2. Unit keluaran
3. Unit penyimpanan
4. Unit kontrol
5. Unit aritmetika dan logika

Model pengantar yang umum menjelaskan komputer melalui lima fungsi ini. Ini adalah model konseptual, bukan berarti setiap komputer memiliki lima komponen fisik yang terpisah. Dalam praktiknya, beberapa fungsi dapat digabungkan dalam CPU atau system-on-chip.

## Apa yang dibutuhkan untuk menjalankan komputer

Selain perangkat keras, komputer memerlukan program (perangkat lunak) yang menentukan tugas. Program ditulis dalam bahasa pemrograman dan dijalankan dengan compiler, interpreter, atau alat lain; caranya bergantung pada bahasa dan lingkungannya.

Program C++ untuk menjumlahkan bilangan bulat dari 1 sampai nilai yang dimasukkan (menerima 1 sampai 2.000.000.000)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "Masukkan bilangan bulat n: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "Masukkan bilangan bulat antara 1 dan 2.000.000.000.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "Jumlah dari 1 hingga " << n << " adalah " << sum << "\n";
    return 0;
}
```

Program dapat dijalankan dengan beberapa cara. Compiler dapat menghasilkan kode mesin; interpreter dapat menjalankan instruksi, atau runtime menerjemahkan representasi perantara.

## Bacaan lanjutan

- [ANU COMP2300: Computer systems (unit fungsi dasar)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (representasi perantara dan kompilasi)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (rentang tipe bilangan bulat bertanda)](https://eel.is/c++draft/basic.fundamental)

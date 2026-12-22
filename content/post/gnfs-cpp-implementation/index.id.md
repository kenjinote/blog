---
title: 'Mengenal General Number Field Sieve (GNFS) | Kerangka Pembelajaran C++'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Matematika", "Kriptografi"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Pengantar tahap-tahap GNFS melalui kerangka pembelajaran C++. Sejumlah tahap inti masih berupa placeholder; kode ini tidak memfaktorkan masukan contoh atau membobol RSA.'
---

# Mengenal GNFS: kerangka pembelajaran C++

Keamanan [RSA](https://kenji.blog/id/p/modern-cryptography-public-key-hash-signature/) sebagian bergantung pada sulitnya memfaktorkan bilangan komposit besar yang menjadi modulus publiknya.

Pada komputer klasik, GNFS merupakan salah satu algoritme terdepan untuk memfaktorkan bilangan bulat besar yang umum. GNFS menangani faktorisasi bilangan bulat, bukan kriptanalisis serbaguna.

Artikel ini menjelaskan tahap-tahap utama GNFS dan menyertakan kerangka pembelajaran C++ dengan `boost::multiprecision`. Ini bukan implementasi GNFS yang berfungsi: pembuatan factor base dihilangkan, sieve mengembalikan relasi palsu, filtering tidak melakukan apa pun, linear algebra mengembalikan data dummy, dan tahap akar kuadrat memakai placeholder. Kode ini tidak memfaktorkan masukan contoh atau membobol RSA.

Gunakan kode ini untuk memahami susunan tahap GNFS, bukan sebagai program faktorisasi.

---

## 1. Gambaran pipeline GNFS (kerangka kode pembelajaran)

Kode berikut menunjukkan lima tahap besar GNFS sebagai kelas C++. Algoritme yang melakukan perhitungan sebenarnya dihilangkan; komentar dan bagian setelahnya menjelaskan pekerjaan yang dilakukan implementasi sungguhan.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Using Boost.Multiprecision for multiple-precision integers
using namespace boost::multiprecision;

// ============================================================================
// [GNFS teaching skeleton] High-level pipeline layout; not a factoring implementation
// 
// Core GNFS algorithms are omitted or replaced with placeholders in this example.
// ============================================================================

struct Relation {
    int64_t a;
    int64_t b;
    std::vector<uint32_t> rational_primes;
    std::vector<uint32_t> algebraic_primes;
};

// ============================================================================
// Phase 1: Illustrative base-m polynomial construction (not production selection)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Algebraic side polynomial f(x)
    std::vector<cpp_int> g; // Rational side polynomial g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

    // A simple base-m expansion; production polynomial selection uses much more.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // Simple base-m expansion (degree d)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // Simple approximation of m (approximation without using Boost functions)
        cpp_int low = 1, high = N;
        while (low <= high) {
            cpp_int mid = low + (high - low) / 2;
            cpp_int p = 1;
            for(int i=0; i<degree; ++i) p *= mid;
            if (p <= N) { m = mid; low = mid + 1; }
            else { high = mid - 1; }
        }

        f.resize(degree + 1);
        cpp_int temp = N;
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        
        g = {-m, 1}; // g(x) = x - m
        
        std::cout << "          -> m = " << m << std::endl;
        std::cout << "          -> f(x) = ";
        for(int i = degree; i >= 0; --i) {
            std::cout << f[i] << "x^" << i << (i > 0 ? " + " : "");
        }
        std::cout << "\n[Phase 1] Complete." << std::endl;
    }
};

// ============================================================================
// Phase 2: Lattice Sieving
// ============================================================================
// Special-q lattice sieving is one widely used way to collect GNFS relations.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Factor-base generation omitted (bounds: " << rational_bound << ", " << algebraic_bound << ")" << std::endl;
        // (Omitted) In reality, it generates primes and filters them using Legendre symbols, etc.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q lattice sieving omitted; returning a mock relation..." << std::endl;
        std::vector<Relation> relations;
        // Placeholder only: this does not perform lattice sieving or test relations.
        
        // Add one dummy relation for demo
        Relation r; r.a = 17; r.b = 3; 
        r.rational_primes = {2, 5}; 
        r.algebraic_primes = {3, 7};
        relations.push_back(r);
        
        std::cout << "[Phase 2] Returned " << relations.size() << " mock relation." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (singleton purge and structured merge)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering Relations..." << std::endl;
        // Placeholder only: no singleton purge or relation merge is performed.
        std::cout << "[Phase 3] Filtering placeholder; matrix unchanged." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann method)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // Block Wiedemann is one sparse solver used by modern GNFS implementations.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Block Wiedemann algorithm over GF(2) starting..." << std::endl;
        // Placeholder only: no matrix is built and no kernel is computed.
        
        std::vector<std::vector<int>> dependencies; // List of dependencies
        // Dummy data
        dependencies.push_back({0}); 
        
        std::cout << "[Phase 4] Returned " << dependencies.size() << " placeholder dependency entries." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic Square Root computation..." << std::endl;
        
        // Placeholder values only; neither square root is computed.
        // 1. Rational-side square root V
        cpp_int V = 1; 
        // V = sqrt( prod(a - bm) ) mod N
        
        // 2. Algebraic-side square root gamma
        // Placeholder only: no algebraic square root or homomorphism is computed.
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        std::cout << "          -> Placeholder values; homomorphism was not applied." << std::endl;
        std::cout << "[Phase 5] Placeholder gcd step (using placeholder roots)..." << std::endl;
        
        cpp_int factor = gcd(V - Y, N); // GCD(X-Y, N)
        
        if (factor > 1 && factor < N) {
            std::cout << "\n================================================================" << std::endl;
            std::cout << "[SUCCESS] Non-trivial factor found: " << factor << std::endl;
            std::cout << "          Other factor: " << N / factor << std::endl;
            std::cout << "================================================================" << std::endl;
        } else {
            std::cout << "[FAILURE] Trivial solution. Trying next dependency..." << std::endl;
        }
    }
};

// ============================================================================
// Main Execution Pipeline
// ============================================================================
int main() {
    std::cout << "================================================================" << std::endl;
    std::cout << "  [GNFS teaching skeleton] (Boost C++)                         " << std::endl;
    std::cout << "================================================================" << std::endl;
    
    // Example composite N; this skeleton does not attempt to factor it.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");
    
    // Degree of the polynomial (normally select degree 5-6 for numbers over 130 digits)
    int degree = 6; 
    
    // Initialize pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Placeholder values; not tuned GNFS parameters
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. Polynomial selection
    poly_select.select(N);
    
    // 2. Sieving process
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);
    
    // 3. Filtering (matrix compression)
    filter.reduce_matrix(relations);
    
    // 4. Linear algebra (nullspace search over GF(2))
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);
    
    // 5. Algebraic square root computation and GCD
    for (const auto& dep : dependencies) {
        sqrt_step.compute_and_factor(relations, dep, N);
    }
    
    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = end_time - start_time;
    std::cout << "\n[System] Teaching skeleton finished in " << elapsed.count() << " seconds; no factorization was performed." << std::endl;
    
    return 0;
}
```

Lalu, bagaimana kode ini bekerja menghancurkan dinding kriptografi? Kita akan memecah dan menjelaskan algoritma yang cermat dan matematika lanjutan untuk setiap 5 fase.

---

## 2. Tujuan Akhir GNFS: $X^2 \equiv Y^2 \pmod N$

Tidak hanya GNFS, tujuan dari sebagian besar algoritma faktorisasi prima raksasa modern adalah menemukan pasangan non-trivial $(X, Y)$ yang memenuhi persamaan kongruensi berikut:

$$X^2 \equiv Y^2 \pmod N$$

Persamaan ini berarti "sisa pembagian $X^2$ dan $Y^2$ oleh $N$ adalah sama". Jika kita mengubah ini,
$X^2 - Y^2 \equiv 0 \pmod N$
Dengan kata lain, $(X-Y)(X+Y)$ adalah kelipatan $N$.

Jika $X \not\equiv \pm Y \pmod N$ (solusi non-trivial), maka akan ada "pembagi persekutuan yang lebih besar dari 1 dan lebih kecil dari $N$" antara $(X-Y)$ dan $N$.
Di sini, jika kita menggunakan [Algoritma Euclidean](https://kenji.blog/p/euclidean-algorithm/) untuk menghitung ** $\gcd(X-Y, N)$ **, kita dapat dengan mudah menemukan faktor prima dari $N$.

Namun, menemukan $X$ dan $Y$ ini seperti mencari jarum di padang pasir. Oleh karena itu, GNFS mengambil pendekatan jenius dengan mendistribusikan komputasi dengan menciptakan ** dua dunia **: "dunia bilangan bulat nyata" dan "dunia field aljabar polinomial".

---

## 3. Fase 1: Pemilihan Polinomial (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // Calculation of m = N^(1/d) and base-m expansion
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

Pemilihan polinomial mencari polinomial yang memiliki akar bersama modulo $N$ dan sifat yang memudahkan pencarian relasi smooth.
Untuk bilangan $N$ yang sangat besar, kita memilih bilangan bulat $m$. Biasanya kita memilih agar $m \approx N^{1/d}$ (dalam kode, kita mengasumsikan polinomial derajat $d=6$).

Kemudian, $N$ diekspansi ke basis $m$, dan polinomial $f(x)$ dibangun menggunakan koefisien tersebut:
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Polinomial $f(x)$ ini memiliki sifat yang sangat penting yaitu ** "jika kita menyubstitusikan $m$ ke variabel $x$, nilainya tepat $N$ ($f(m) = N$)" **. Dengan kata lain, $f(m) \equiv 0 \pmod N$.
Polinomial sisi rasional didefinisikan sebagai $g(x) = x - m$.

Jika $f$ irreducible, akarnya $\alpha$ mendefinisikan number field. Ring $\mathbb{Z}[\alpha]$ adalah sebuah order di field itu dan belum tentu ring bilangan bulat penuhnya. Pemetaan $\alpha$ ke $m$ modulo $N$ menghubungkan sisi aljabar dan rasional.

Sistem produksi seperti CADO-NFS menggunakan algoritme khusus untuk pemilihan polinomial. Reduksi kisi dapat menjadi bagian pencarian, tetapi ekspansi basis-$m$ di sini bukan cara memilih polinomial berkualitas produksi.

---

## 4. Fase 2: Special-q Lattice Sieving (Penyaringan Kisi q-Khusus)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // A real special-q sieve searches a sublattice of (a, b) pairs.
        // ...
    }
};
```

Setelah kedua dunia disiapkan, langkah selanjutnya adalah mencari "bilangan mulus (smooth number - bilangan yang hanya terdiri dari faktor prima kecil)" di kedua dunia tersebut.
Jumlah pasangan integer $(a, b)$ yang tak terhingga dihasilkan, dan dua nilai berikut dihitung:

1. **Nilai sisi rasional** : $a - bm$
2. **Norma sisi aljabar** : $b^d f(a/b)$

Sieving mengumpulkan relasi yang nilainya smooth terhadap factor base yang dipilih; beberapa parameter dapat mengizinkan sejumlah kecil faktor yang lebih besar.

Line sieving dan lattice sieving adalah dua cara mengatur pengumpulan relasi. Kinerjanya bergantung pada parameter dan implementasi; perbedaannya tidak dapat diringkas sebagai jaminan penggunaan cache yang lebih baik.

Oleh karena itu, kode modern tercanggih menggunakan metode yang disebut ** "Special-q Lattice Sieve" **.
Dalam special-$q$ lattice sieving, pencarian dibatasi ke kisi pasangan $(a,b)$ yang nilai pada sisi terpilihnya habis dibagi $q$. Ini menata ruang pencarian, tetapi tidak menjamin akses memori muat dalam cache CPU tertentu.

---

## 5. Fase 3: Filtering (Penyaringan)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

Pengumpulan relasi dapat menghasilkan himpunan besar dan berulang. Filtering menghapus duplikat dan kolom singleton beserta relasi terkait, lalu menggabungkan relasi untuk mengurangi matriks bagi tahap linear algebra.

Oleh karena itu, proses kompresi ekstrem dari matriks yang disebut ** Filtering ** dilakukan.

1. **Menghapus kolom singleton**
   Jika satu kolom factor base memiliki entri ganjil hanya pada satu relasi tersisa, relasi itu tidak dapat ikut dalam dependency yang membuat paritas kolom tersebut genap. Penghapusannya bisa membuka singleton lain, sehingga proses diulang.

2. **Penggabungan relasi**
   Eliminasi terstruktur menggabungkan relasi untuk mengurangi dimensi matriks sambil mengendalikan fill-in. Penggabungan tanpa kendali membuat matriks sparse lebih padat dan lebih mahal untuk diselesaikan.

Melalui pengoptimalan ini, matriks sparse raksasa dikompresi secara dramatis menjadi ukuran yang dapat dihitung.

---

## 6. Fase 4: Aljabar Linier atas GF(2) (Metode Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

Kini kita tiba di inti teka-teki.
Kita mengalikan relasi yang terkumpul untuk mencari ** "kombinasi di mana pangkat semua faktor prima menjadi genap" **.

Secara matematis, menggunakan matriks raksasa $M$ yang elemen-elemennya mewakili "genap atau ganjil (yaitu 0 atau 1)" dari pangkat setiap prima, dan vektor $x$ yang merepresentasikan relasi mana yang digunakan, kita perlu menyelesaikan vektor $x$ (Null space / Kernel) sehingga:
**$M \cdot x \equiv 0 \pmod 2$** 

Matriks dapat memiliki jutaan baris dan kolom. Eliminasi Gauss padat tidak praktis pada skala ini, sehingga digunakan metode sparse yang memanfaatkan struktur matriks.

Block Wiedemann adalah salah satu metode subruang Krylov yang digunakan beberapa implementasi, termasuk CADO-NFS. Metode ini mengulang perkalian matriks-vektor sparse dan mendukung komputasi paralel atau terdistribusi. Implementasi lain dapat memilih metode berbeda, termasuk Block Lanczos.

---

## 7. Fase 5: akar kuadrat aljabar dan ekstraksi faktor

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 1. Compute the rational side square root V
        cpp_int V = 1; 
        
        // 2. Compute the algebraic side square root gamma
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N); // GCD(X-Y, N)
    }
};
```

Melalui perhitungan matriks di Fase 4, kita mendapatkan himpunan relasi $S$ yang "jika dikalikan, semua faktor primanya akan berpangkat genap".
Dengan ini, kita dapat menyusun "kuadrat" pada masing-masing dunia rasional dan aljabar.

Karena sisi rasional hanyalah perkalian bilangan bulat, akar kuadrat $V$ mudah dihitung.
$$V^2 = \prod_{S} (a - bm)$$

**Namun, neraka sesungguhnya terletak di "sisi aljabar".** 
Di dunia field aljabar $\mathbb{Z}[\alpha]$, keunikan faktorisasi prima tidak berlaku, maka komputasi dilakukan menggunakan ideal. Perhitungan matriks hanya memastikan itu ** "menjadi kuadrat sebuah ideal", tetapi tidak "menjamin bahwa ia merupakan kuadrat dari sebuah elemen ($\gamma^2$)" **.

Di sinilah hambatan (Obstruction) kuat teori bilangan aljabar menghalangi, yang disebut "Hambatan Grup Kelas Ideal" dan "Hambatan Grup Unit".
GNFS menembus dinding ini dengan menggunakan keajaiban yang disebut ** "Karakter Kuadrat (Quadratic Characters)" **.
Ke dalam matriks Fase 4, kita diam-diam menambahkan beberapa kolom residu kuadrat (Simbol [Legendre](https://kenji.blog/id/p/legendre/)) untuk beberapa puluh ideal prima khusus sebelumnya. Informasi karakter membantu memilih dependency yang sesuai untuk tahap akar kuadrat, tetapi tidak menjamin keberhasilan; beberapa dependency mungkin perlu dicoba.

Akar kuadrat aljabar adalah tahap terpisah dan tidak sepele yang dihitung dengan algoritme khusus.

Kemudian homomorfisme yang memetakan $\alpha$ ke $m$ menghasilkan nilai modulo $N$. Bersama akar sisi rasional, nilai ini memberikan kandidat kongruensi kuadrat.

**$$X^2 \equiv Y^2 \pmod N$$** 

Implementasi kemudian menghitung $\gcd(X-Y,N)$. Hasilnya dapat trivial, sehingga dependency lain dicoba. Memfaktorkan modulus RSA tertentu dapat membahayakan kunci terkait, tetapi bukan berarti RSA secara keseluruhan telah dipatahkan. Kode ini tidak menjalankan langkah-langkah tersebut.

---

## Kesimpulan

GNFS memadukan teori bilangan aljabar dengan rekayasa komputasi berskala besar. Implementasi produksi membutuhkan pemilihan polinomial, sieving skala besar, filtering, aljabar linear sparse, dan algoritme akar kuadrat aljabar.

Kerangka pembelajaran ini menggambarkan tahap dan aliran data GNFS; ini bukan implementasi produksi dan tidak memfaktorkan masukan contoh.


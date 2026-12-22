---
title: '認識一般數域篩法（GNFS）｜C++教學用框架'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "數學", "密碼學"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: '通過C++教學用框架介紹GNFS的主要階段。多個核心步驟是佔位程式碼；此程式碼不會分解示例整數，也不會破解RSA。'
---

# 認識GNFS：C++教學用框架

支撐現代網際網路根基的「[RSA](https://kenji.blog/zh-tw/p/modern-cryptography-public-key-hash-signature/)加密」。其堅固性依賴於一種數學信念：“以目前的計算機，想要對巨大的合數進行素數分解實際上是不可能的”。

對於經典計算機，GNFS是分解大型一般整數的主要演算法之一。GNFS解決的是整數分解問題，並非通用密碼分析演算法。

本文介紹GNFS的主要階段，並展示一個使用 `boost::multiprecision` 的C++教學用框架。這不是可用的GNFS實現：因子基底生成被省略，篩法返回偽造關係，過濾不執行操作，線性代數返回虛構資料，平方根步驟也使用佔位值。程式碼不會分解示例輸入，也不會破解RSA。

請把程式碼當作GNFS階段結構的示意，而不是因數分解程式。

---

## 1. GNFS流程概覽（教學用程式碼框架）

下面的程式碼用C++類展示GNFS的五個主要階段。實際完成計算的演算法均被省略；註釋和後文說明真實實現需要執行的工作。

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

這段程式碼是教學用框架。下面介紹GNFS的實際階段及相關數學。

---

## 2. GNFS的最終目的： $X^2 \equiv Y^2 \pmod N$

GNFS最終試圖為合數 $N$ 找到平方同餘關係：

$$X^2 \equiv Y^2 \pmod N$$

這個式子意味著，“$X^2$ 和 $Y^2$ 除以 $N$ 的餘數相等”。將其變形可得，
$X^2 - Y^2 \equiv 0 \pmod N$
也就是說，$(X-Y)(X+Y)$ 是 $N$ 的倍數。

若 $X^2\equiv Y^2\pmod N$ 且 $X\not\equiv\pm Y\pmod N$，則 $\gcd(X-Y,N)$ 是 $N$ 的真非平凡因子。某個依賴關係仍可能產生平凡的最大公約數，實現會嘗試其他依賴關係。

GNFS在有理側和代數數域側收集關係，再將它們組合，使素理想的指數具有偶數奇偶性。其他因數分解演算法使用的方法可能不同。

---

## 3. Phase 1: 多項式選擇（Polynomial Selection）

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

多項式選擇會尋找模 $N$ 下具有共同根、且有利於尋找光滑關係的多項式。
對於巨大的數 $N$，我們選取一個整數 $m$。通常選取 $m \approx N^{1/d}$（程式碼中假設為 $d=6$ 次多項式）。

然後，將 $N$ 展開為 $m$ 進位制，利用其係數構建多項式 $f(x)$。
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

這個多項式 $f(x)$ 具有一個極其重要的性質： **“當變數 $x$ 代入 $m$ 時，結果正好是 $N$（$f(m) = N$）”** 。換句話說，$f(m) \equiv 0 \pmod N$。
有理側的多項式定義為 $g(x) = x - m$。

當 $f$ 不可約時，其根 $\alpha$ 定義一個數域。環 $\mathbb{Z}[\alpha]$ 是該數域的一個階，不一定等於完整整數環。將 $\alpha$ 映到模 $N$ 的 $m$，連線了代數側與有理側。

CADO-NFS等生產系統使用專門的多項式選擇演算法。格約化可以參與搜尋，但此處展示的以 $m$ 為底展開不是生產級多項式選擇方法。

---

## 4. Phase 2: 特殊 $q$ 格篩選法（Special-q Lattice Sieving）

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

準備好兩個世界後，下一步就是在這兩個世界中尋找“平滑數（僅由小素陣列成的數）”。
生成無數個整數對 $(a, b)$，並計算以下兩個值：

1. **有理側的值** ： $a - bm$
2. **代數側的範數** ： $b^d f(a/b)$

GNFS的目的是收集幾千萬到幾億個 **“有理側和代數側的值都能被小素因子完全分解的整數對（Relation：關係）”** 。

線篩和格篩是組織關係收集的兩種方式。其效能取決於引數和實現；不能簡單說其中一種必然更符合快取。

因此，在當前的尖端程式碼中使用了 **“特殊 $q$ 格篩選（Special-q Lattice Sieve）”** 技術。
特殊 $q$ 格篩將搜尋限制在一個格點集合中，其中所選一側的值可被素數 $q$ 整除。這種結構化搜尋空間的方法並不能保證記憶體訪問適合特定CPU快取。

---

## 5. Phase 3: 過濾（Filtering）

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

Phase 2中全球計算機花費數月收集到的數億個關係。但是，如果直接將這些關係丟給下一個“解方程組步驟（矩陣計算）”，超級計算機的記憶體也會被撐爆。

因此，需要進行稱為 **Filtering（過濾）** 的矩陣超壓縮過程。

1. **清除單例列**
   如果因子基底的一列在剩餘關係中只有一項奇數值，那麼該關係無法參與使這一列具有偶數奇偶性的依賴關係。清除它可能會暴露新的單例列，因此需要重複處理。

2. **關係合併**
   結構化消元會組合關係以減少矩陣維數，並控制填充；不加控制的合併會使稀疏矩陣變密，增加求解成本。

通過這種最佳化，巨大的稀疏矩陣被戲劇性地壓縮到了可以計算的規模。

---

## 6. Phase 4: GF(2) 上的線性代數（Block Wiedemann法）

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

終於到了拼圖的核心。
將收集到的關係相乘，尋找 **“所有素因子的指數都變成偶數次方的組合”** 。

這在數學上等同於，用一個元素為各素數指數的“偶數/奇數（即0或1）”的巨大矩陣 $M$，和一個表示使用哪些關係的向量 $x$，
求解滿足 **$M \cdot x \equiv 0 \pmod 2$** 的解向量 $x$（零空間、核）。

矩陣可能有數百萬行和列。在這種規模下，稠密高斯消元並不實用，因此會使用稀疏方法來利用矩陣結構。

Block Wiedemann是部分實現（包括CADO-NFS）使用的一種Krylov子空間方法。它反覆進行稀疏矩陣向量乘法，並支援並行或分散式計算。其他實現也可能使用Block Lanczos等不同方法。

---

## 7. Phase 5: 代數平方根與因子提取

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

通過Phase 4的矩陣計算，我們得到了“一旦相乘，所有素因子都會變為偶數次方的關係集合 $S$”。
藉此，我們能夠在有理側和代數側各自的世界中構建出“平方”。

有理側只是簡單的整數乘法，計算平方根 $V$ 很容易。
$$V^2 = \prod_{S} (a - bm)$$

**然而，真正的地獄在於“代數側”。**
在代數域的世界 $\mathbb{Z}[\alpha]$ 中，素因子分解的唯一性不成立，因此我們一直使用理想（Ideal）進行計算。矩陣計算所保證的僅僅是 **“成為了理想的平方”，而並未保證“成為元素的平方（$\gamma^2$）”** 。

在此，代數數論中兩堵堅固的高牆——“理想類群的障礙”與“單位群的障礙”——攔住了去路。
在GNFS中，為了打破這堵牆，使用了 **“二次剩餘特徵（Quadratic Characters）”** 這種魔法。
即在Phase 4的矩陣中，事先悄悄加入了針對數十個特定素理想的二次剩餘（勒讓德符號）列。字元資訊有助於選擇適合平方根步驟的依賴關係，但不能保證成功；可能需要嘗試多個依賴關係。

代數平方根是獨立且非平凡的步驟，需要使用專門演算法計算。

隨後，將 $\alpha$ 映到 $m$ 的同態會給出模 $N$ 的值。它與有理側的平方根共同構成候選平方同餘關係：

**$$X^2 \equiv Y^2 \pmod N$$**

接下來實現計算 $\gcd(X-Y,N)$。最大公約數可能是平凡值，此時會嘗試其他依賴關係。分解某個RSA模數可能危及對應金鑰，但不意味著RSA整體被破解。這裡的程式碼並未執行這些步驟。

---

## 結語

GNFS結合了代數數論與大量計算工程。生產級實現需要多項式選擇、大規模篩法、過濾、稀疏線性代數以及代數平方根演算法。

此教學框架展示了GNFS的階段和資料流，但不是生產級實現，也無法分解示例輸入。



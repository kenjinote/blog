---
title: "以C++教學骨架理解GNFS"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "數學", "密碼學"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "概述GNFS的五個主要階段。本文程式碼是用來說明流程的教學骨架，不會實際完成整數分解。"
---

# GNFS的五個階段：C++教學骨架

在[RSA公開金鑰](https://kenji.blog/zh-tw/p/modern-cryptography-public-key-hash-signature/)中，模數 $N=pq$ 是兩個大質數的乘積。一般數域篩法（GNFS）是已知的經典大型整數分解方法之一。RSA的安全性取決於使用現有運算資源實際分解金鑰模數的難度。

本文概述GNFS的五個階段，並以C++教學骨架說明各階段的作用。

---

注意：以下程式碼不是GNFS求解器，而是展示階段名稱與資料流程的教學骨架。因子基底生成、篩法、過濾、零空間計算與代數平方根步驟均被省略或以虛構資料取代，因此不會分解輸入 N。完整實作可參閱 [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)。

## 1. 以C++教學骨架展示GNFS的五個階段

以下程式碼將GNFS的五個概念階段對應到C++類別。不同於CADO-NFS等完整數域篩法實作，這裡省略了核心計算。

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// 使用 Boost.Multiprecision 的多精度整數
using namespace boost::multiprecision;

// ============================================================================
// [GNFS Educational Skeleton] General Number Field Sieve
// Educational outline only; core computations are omitted or mocked.
// ============================================================================

struct Relation {
    int64_t a;
    int64_t b;
    std::vector<uint32_t> rational_primes;
    std::vector<uint32_t> algebraic_primes;
};

// ============================================================================
// Phase 1: Polynomial Selection (Kleinjung 演算法)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // 代數側多項式 f(x)
    std::vector<cpp_int> g; // 有理側多項式 g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // 簡易的 base-m 展開 (d次)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // 簡易的 m 近似值計算 (不使用 Boost 函式的近似)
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
// Phase 2: Lattice Sieving (晶格篩法)
// ============================================================================
// 近年的 GNFS 已不再使用 Line Sieve (直線篩法)，而是以 Franke-Kleinjung 等人的
// 特殊 q 晶格篩法 (Special-q Lattice Sieving) 為業界標準。
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (省略) 實際上會進行質數生成與勒讓德符號等的篩選
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // 模擬實作：實際的晶格篩法會以區塊為單位掃描數百 GB 的記憶體空間
        // 將 (a, b) 的數對映射到每個特殊質數 q 的晶格 (a = i*q + j*...) 上，
        // Placeholder only; this example does not model cache behavior.

        // 為了展示，加入一個虛擬的 Relation (關係)
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (奇異點清除與派系合併)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (刪除只出現過一次的質數的 Relation)
        // 2. Clique merging (為使稀疏矩陣變密集而合併 Relation)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann 法)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // 在近年的超級電腦環境中，相較於 Block Lanczos 法，更適合分散式運算的
    // Block Wiedemann 法 (Coppersmith 實作) 被作為最尖端技術使用。
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // 反覆進行稀疏矩陣 (Sparse Matrix) 與向量的乘法運算，
        // 找到多個滿足 M * x = 0 mod 2 的解向量 (核, Kernel)。

        std::vector<std::vector<int>> dependencies; // 依賴關係列表
        // 虛擬資料
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (代數平方根)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. 有理側的平方根 V 的計算 (單純的整數運算)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. 代數側的平方根 gamma 的計算 (Montgomery's method 等)
        // 求出巨大代數體 O_K 的元素 gamma，並透過同態映射 phi 映射到現實世界中
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // 為迴避理想類群 (Ideal Class Group) 與單位群 (Unit Group) 的障礙 (Obstruction)，
        // 假設在 Phase 2 與 4 中已經加入了二次剩餘特徵 (Quadratic Characters) 序列。

        std::cout << "          -> Placeholder only; no homomorphism was evaluated." << std::endl;
        std::cout << "[Phase 5] Trying both GCD(V-Y,N) and GCD(V+Y,N)..." << std::endl;

        cpp_int factor = gcd(V - Y, N);

        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);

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
    std::cout << "  [GNFS Educational Skeleton] General Number Field Sieve Engine (Boost C++)     " << std::endl;
    std::cout << "================================================================" << std::endl;

    // Illustrative input only; not a named RSA challenge or degree rule.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");

    // Illustrative degree only; real selection depends on the input and tuning.
    int degree = 6;

    // 管線初始化
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. 多項式選擇
    poly_select.select(N);

    // 2. 篩法 (Sieve) 處理
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. 過濾 (矩陣壓縮)
    filter.reduce_matrix(relations);

    // 4. 線性代數 (GF(2) 上的零空間搜尋)
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. 代數平方根的計算與 GCD
    for (const auto& dep : dependencies) {
        sqrt_step.compute_and_factor(relations, dep, N);
    }

    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = end_time - start_time;
    std::cout << "\n[System] GNFS Educational Skeleton Pipeline completed in " << elapsed.count() << " seconds." << std::endl;

    return 0;
}
```

---

## 2. GNFS 的最終目的： $X^2 \equiv Y^2 \pmod N$

GNFS的最後階段要建構滿足 $X^2\equiv Y^2\pmod N$ 的平方根對，再透過GCD尋找因數。

$$X^2 \equiv Y^2 \pmod N$$

此同餘式推出 $N\mid(X-Y)(X+Y)$。若 $N$ 是兩個奇質數的乘積，且平方根對滿足 $X\not\equiv\pm Y\pmod N$，則 $\gcd(X-Y,N)$ 與 $\gcd(X+Y,N)$ 至少有一個會給出非平凡因數。單獨一個GCD可能是平凡值，因此要同時嘗試兩者。

GNFS的難點是建構這樣的平方根對。本文程式碼沒有實作這項計算，因此不會產生因數。

---

## 3. Phase 1: 多項式選擇（Polynomial Selection）

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // m = N^(1/d) 的計算與 base-m 展開
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

GNFS 的第一步，是建立用來橋接這兩個世界的「魔法多項式」。
對於巨大的數字 $N$，我們選擇一個整數 $m$。通常會選擇讓 $m \approx N^{1/d}$ （在程式碼中假設為 $d=6$ 次的多項式）。

接著，將 $N$ 進行 $m$ 進位展開，並使用其係數來建構多項式 $f(x)$。
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

這個多項式 $f(x)$ 有一個極為重要的性質： **「當變數 $x$ 代入 $m$ 時，剛好會等於 $N$（$f(m) = N$）」** 。換句話說，$f(m) \equiv 0 \pmod N$。
有理側的多項式則定義為 $g(x) = x - m$。
這種以 $m$ 為底的展開滿足 $f(m)=N$，但不保證 $f(x)$ 不可約。實際GNFS會在多項式選擇與最佳化時檢查不可約性及其他性質。

藉此，由 $f(x)=0$ 的根 $\alpha$ 所支配的 **「代數體的世界 $\mathbb{Z}[\alpha]$」 ** ，與一般的 ** 「有理數（整數）的世界 $\mathbb{Z}$」** ，將透過 $x \to m$ 這個「環同態映射（Homomorphism）」被緊密地連結起來。

多項式選擇需權衡係數大小、根的性質與後續數值平滑的可能性。Kleinjung類方法及LLL最佳化的耗時取決於輸入和參數，不能一概說數月。

---

## 4. Phase 2: 特殊 $q$ 晶格篩法（Special-q Lattice Sieving）

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // 將 (a, b) 的數對映射到每個特殊質數 q 的晶格上，
        // Placeholder only; this example does not model cache behavior.
        // ...
    }
};
```

準備好兩個世界後，接下來進入在兩個世界中尋找「平滑數（僅由小質數構成的數）」的步驟。
產生無數個整數對 $(a, b)$，並計算以下兩個值：

1. **有理側的值** ： $a - bm$
2. **代數側的範數 (Norm)** ： $b^d f(a/b)$

GNFS 的目標是收集數千萬至數億個 **「有理側與代數側的值，兩者都能完全被小質因數分解的數對（Relation：關係）」** 。

早期的 GNFS 使用「直線篩法（Line Sieve）」，將 $(a, b)$ 排列在 $xy$ 平面上，從頭開始依序用質數去除。但這種方法會造成記憶體到處存取而頻繁發生快取未命中（Cache Miss），這是一個非常慢的弱點。

因此，現在最尖端的程式碼中使用了 **「特殊 $q$ 晶格篩法（Special-q Lattice Sieve）」** 。
特殊$q$條件將候選限制在晶格上，但不保證符合CPU快取或具有固定的記憶體存取步幅。
導入這個晶格篩法後，GNFS 的計算速度獲得了戲劇性的提升。

---

## 5. Phase 3: 過濾（Filtering）

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

收集關係式後，過濾會為線性代數整理資料。

1. **單例刪除**：若某個質數或素理想只出現在一條關係式中，該關係式無法參與使對應指數為偶數的相依關係；刪除它可能引發後續刪除。

2. **團合併**：組合共用因子的關係式以減少列數或矩陣權重，並非讓矩陣變稠密。實際過濾還包含其他結構化步驟。

---

## 6. Phase 4: GF(2) 上的線性代數（Block Wiedemann 法）

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // 反覆進行稀疏矩陣 (Sparse Matrix) 與向量的乘法運算，
        // 找到多個滿足 M * x = 0 mod 2 的解向量 (核, Kernel)。
    }
};
```

終於來到了謎題的核心。
將收集到的 Relation 相乘，尋找 **「所有質因數的指數都變成偶數的組合」** 。

這在數學上，等同於使用一個以各質數指數的「偶數・奇數（亦即 0 或 1）」為元素的巨大矩陣 $M$，以及一個表示要使用哪些 Relation 的向量 $x$，來求解滿足
**$M \cdot x \equiv 0 \pmod 2$**
的解向量 $x$ （零空間・核，Nullspace / Kernel）。

這需要解開數百萬行 × 數百萬列這種龐大尺寸矩陣的聯立方程式。若使用一般的基斯消去法（高斯消去法），計算複雜度將達到 $O(N^3)$，就算到宇宙毀滅也算不完。

因此，最尖端的實作採用了 **「Block Wiedemann（區塊・維德曼）法」** 。
這是一種克雷洛夫子空間法（Krylov Subspace Method），利用矩陣 $M$ 「非常稀疏（幾乎都是 0）」的特性，反覆進行矩陣與向量的乘法來導出解。
與舊有的 Block Lanczos 法不同，Block Wiedemann 法可以將計算過程完全分割到多個叢集中，因此在現代的分散式雲端運算或超級電腦的平行計算中，能發揮壓倒性的威力。

---

## 7. Phase 5: 代數平方根與因數提取

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // Placeholder: compute the rational square root from even exponents.
        cpp_int V = 1;

        // Placeholder: compute the algebraic square root separately.
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```


相依關係得到偶數指數並不能單獨保證代數理想是某個元素的平方。還需要二次特徵等限制，以及獨立的代數平方根計算。程式碼中的 V=1、Y=1 只是佔位值，本文並未執行這些計算。

以 V 表示有理側平方根。由於 $f(m)\equiv0\pmod N$，求值映射 $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$（$\alpha\mapsto m$）可將代數平方根映為 Y。令 X=V，則 $X^2\equiv Y^2\pmod N$。同時嘗試 $\gcd(X-Y,N)$ 與 $\gcd(X+Y,N)$；若都得到平凡結果，則改用其他相依關係。

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## 結語

實際執行GNFS需要收集足夠多的關係式，進行過濾、線性代數與代數平方根計算。本文程式碼並未實作這些步驟，因此不會得到任何因數。它只是教學骨架；實際分解可參考 [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)。


---
title: '认识一般数域筛法（GNFS）｜C++教学用框架'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "数学", "密码学"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: '通过C++教学用框架介绍GNFS的主要阶段。多个核心步骤是占位代码；此代码不会分解示例整数，也不会破解RSA。'
---

# 认识GNFS：C++教学用框架

支撑现代互联网根基的「[RSA](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)加密」。其坚固性依赖于一种数学信念：“以目前的计算机，想要对巨大的合数进行素数分解实际上是不可能的”。

对于经典计算机，GNFS是分解大型一般整数的主要算法之一。GNFS解决的是整数分解问题，并非通用密码分析算法。

本文介绍GNFS的主要阶段，并展示一个使用 `boost::multiprecision` 的C++教学用框架。这不是可用的GNFS实现：因子基底生成被省略，筛法返回伪造关系，过滤不执行操作，线性代数返回虚构数据，平方根步骤也使用占位值。代码不会分解示例输入，也不会破解RSA。

请把代码当作GNFS阶段结构的示意，而不是因数分解程序。

---

## 1. GNFS流程概览（教学用代码框架）

下面的代码用C++类展示GNFS的五个主要阶段。实际完成计算的算法均被省略；注释和后文说明真实实现需要执行的工作。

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

这段代码是教学用框架。下面介绍GNFS的实际阶段及相关数学。

---

## 2. GNFS的最终目的： $X^2 \equiv Y^2 \pmod N$

GNFS最终试图为合数 $N$ 找到平方同余关系：

$$X^2 \equiv Y^2 \pmod N$$

这个式子意味着，“$X^2$ 和 $Y^2$ 除以 $N$ 的余数相等”。将其变形可得，
$X^2 - Y^2 \equiv 0 \pmod N$
也就是说，$(X-Y)(X+Y)$ 是 $N$ 的倍数。

若 $X^2\equiv Y^2\pmod N$ 且 $X\not\equiv\pm Y\pmod N$，则 $\gcd(X-Y,N)$ 是 $N$ 的真非平凡因子。某个依赖关系仍可能产生平凡的最大公约数，实现会尝试其他依赖关系。

GNFS在有理侧和代数数域侧收集关系，再将它们组合，使素理想的指数具有偶数奇偶性。其他因数分解算法使用的方法可能不同。

---

## 3. Phase 1: 多项式选择（Polynomial Selection）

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

多项式选择会寻找模 $N$ 下具有共同根、且有利于寻找光滑关系的多项式。
对于巨大的数 $N$，我们选取一个整数 $m$。通常选取 $m \approx N^{1/d}$（代码中假设为 $d=6$ 次多项式）。

然后，将 $N$ 展开为 $m$ 进制，利用其系数构建多项式 $f(x)$。
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

这个多项式 $f(x)$ 具有一个极其重要的性质： **“当变量 $x$ 代入 $m$ 时，结果正好是 $N$（$f(m) = N$）”** 。换句话说，$f(m) \equiv 0 \pmod N$。
有理侧的多项式定义为 $g(x) = x - m$。

当 $f$ 不可约时，其根 $\alpha$ 定义一个数域。环 $\mathbb{Z}[\alpha]$ 是该数域的一个阶，不一定等于完整整数环。将 $\alpha$ 映到模 $N$ 的 $m$，连接了代数侧与有理侧。

CADO-NFS等生产系统使用专门的多项式选择算法。格约化可以参与搜索，但此处展示的以 $m$ 为底展开不是生产级多项式选择方法。

---

## 4. Phase 2: 特殊 $q$ 格筛选法（Special-q Lattice Sieving）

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

准备好两个世界后，下一步就是在这两个世界中寻找“平滑数（仅由小素数组成的数）”。
生成无数个整数对 $(a, b)$，并计算以下两个值：

1. **有理侧的值** ： $a - bm$
2. **代数侧的范数** ： $b^d f(a/b)$

GNFS的目的是收集几千万到几亿个 **“有理侧和代数侧的值都能被小素因子完全分解的整数对（Relation：关系）”** 。

线筛和格筛是组织关系收集的两种方式。其性能取决于参数和实现；不能简单说其中一种必然更符合缓存。

因此，在当前的尖端代码中使用了 **“特殊 $q$ 格筛选（Special-q Lattice Sieve）”** 技术。
特殊 $q$ 格筛将搜索限制在一个格点集合中，其中所选一侧的值可被素数 $q$ 整除。这种结构化搜索空间的方法并不能保证内存访问适合特定CPU缓存。

---

## 5. Phase 3: 过滤（Filtering）

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

Phase 2中全球计算机花费数月收集到的数亿个关系。但是，如果直接将这些关系丢给下一个“解方程组步骤（矩阵计算）”，超级计算机的内存也会被撑爆。

因此，需要进行称为 **Filtering（过滤）** 的矩阵超压缩过程。

1. **清除单例列**
   如果因子基底的一列在剩余关系中只有一项奇数值，那么该关系无法参与使这一列具有偶数奇偶性的依赖关系。清除它可能会暴露新的单例列，因此需要重复处理。

2. **关系合并**
   结构化消元会组合关系以减少矩阵维数，并控制填充；不加控制的合并会使稀疏矩阵变密，增加求解成本。

通过这种优化，巨大的稀疏矩阵被戏剧性地压缩到了可以计算的规模。

---

## 6. Phase 4: GF(2) 上的线性代数（Block Wiedemann法）

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

终于到了拼图的核心。
将收集到的关系相乘，寻找 **“所有素因子的指数都变成偶数次方的组合”** 。

这在数学上等同于，用一个元素为各素数指数的“偶数/奇数（即0或1）”的巨大矩阵 $M$，和一个表示使用哪些关系的向量 $x$，
求解满足 **$M \cdot x \equiv 0 \pmod 2$** 的解向量 $x$（零空间、核）。

矩阵可能有数百万行和列。在这种规模下，稠密高斯消元并不实用，因此会使用稀疏方法来利用矩阵结构。

Block Wiedemann是部分实现（包括CADO-NFS）使用的一种Krylov子空间方法。它反复进行稀疏矩阵向量乘法，并支持并行或分布式计算。其他实现也可能使用Block Lanczos等不同方法。

---

## 7. Phase 5: 代数平方根与因子提取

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

通过Phase 4的矩阵计算，我们得到了“一旦相乘，所有素因子都会变为偶数次方的关系集合 $S$”。
借此，我们能够在有理侧和代数侧各自的世界中构建出“平方”。

有理侧只是简单的整数乘法，计算平方根 $V$ 很容易。
$$V^2 = \prod_{S} (a - bm)$$

**然而，真正的地狱在于“代数侧”。** 
在代数域的世界 $\mathbb{Z}[\alpha]$ 中，素因子分解的唯一性不成立，因此我们一直使用理想（Ideal）进行计算。矩阵计算所保证的仅仅是 **“成为了理想的平方”，而并未保证“成为元素的平方（$\gamma^2$）”** 。

在此，代数数论中两堵坚固的高墙——“理想类群的障碍”与“单位群的障碍”——拦住了去路。
在GNFS中，为了打破这堵墙，使用了 **“二次剩余特征（Quadratic Characters）”** 这种魔法。
即在Phase 4的矩阵中，事先悄悄加入了针对数十个特定素理想的二次剩余（勒让德符号）列。字符信息有助于选择适合平方根步骤的依赖关系，但不能保证成功；可能需要尝试多个依赖关系。

代数平方根是独立且非平凡的步骤，需要使用专门算法计算。

随后，将 $\alpha$ 映到 $m$ 的同态会给出模 $N$ 的值。它与有理侧的平方根共同构成候选平方同余关系：

**$$X^2 \equiv Y^2 \pmod N$$** 

接下来实现计算 $\gcd(X-Y,N)$。最大公约数可能是平凡值，此时会尝试其他依赖关系。分解某个RSA模数可能危及对应密钥，但不意味着RSA整体被破解。这里的代码并未执行这些步骤。

---

## 结语

GNFS结合了代数数论与大量计算工程。生产级实现需要多项式选择、大规模筛法、过滤、稀疏线性代数以及代数平方根算法。

此教学框架展示了GNFS的阶段和数据流，但不是生产级实现，也无法分解示例输入。



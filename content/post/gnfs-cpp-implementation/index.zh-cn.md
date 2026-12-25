---
title: "用C++教学骨架理解GNFS"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "数学", "密码学"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "概述GNFS的五个主要阶段。所示代码是用于说明流程的教学骨架，不会实际完成整数分解。"
---

# GNFS的五个阶段：C++教学骨架

在[RSA公钥](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)中，模数 $N=pq$ 是两个大素数的乘积。一般数域筛法（GNFS）是已知的经典大整数分解方法之一。RSA的安全性取决于使用现有计算资源实际分解密钥模数的难度。

本文概述GNFS的五个阶段，并用C++教学骨架说明各阶段的作用。

---

注意：下面的代码不是GNFS求解器，而是展示阶段名称和数据流的教学骨架。因子基生成、筛法、过滤、零空间计算和代数平方根步骤均被省略或以虚构数据代替，因此不会分解输入 N。完整实现可参阅 [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)。

## 1. 用C++教学骨架展示GNFS的五个阶段

下面的代码将GNFS的五个概念阶段对应到C++类。与CADO-NFS等完整数域筛法实现不同，这里省略了核心计算。

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// 使用Boost.Multiprecision的多精度整数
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
// Phase 1: Polynomial Selection (Kleinjung算法)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // 代数侧多项式 f(x)
    std::vector<cpp_int> g; // 有理侧多项式 g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // 简单的 base-m 展开 (d次)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // 简单的m估算 (不使用Boost函数的近似)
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
// Phase 2: Lattice Sieving (格筛选法)
// ============================================================================
// 近年的GNFS中，相较于线筛选 (Line Sieve)，Franke-Kleinjung等人的
// 特殊q格筛选 (Special-q Lattice Sieving) 是事实上的标准。
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (省略) 实际上会进行素数生成以及利用勒让德符号等进行过滤
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // 模拟实现: 实际的格筛选会以块为单位扫描数百GB的内存空间
        // 将 (a, b) 的对映射到每个特殊素数 q 的格子 (a = i*q + j*...) 上，
        // 执行将缓存效率提升到极限的筛选。

        // 为演示添加一个虚拟关系
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (奇异点清除与团合并)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (删除仅出现1次的素数所对应的关系)
        // 2. Clique merging (合并关系以使稀疏矩阵变稠密)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann 法)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // 在近年的超算环境中，比起 Block Lanczos 法，更适合分布式计算的
    // Block Wiedemann 法 (Coppersmith实现) 被作为最尖端技术使用。
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // 迭代进行稀疏矩阵与向量的乘积运算，
        // 找到多个满足 M * x = 0 mod 2 的解向量(零空间)。

        std::vector<std::vector<int>> dependencies; // 依赖关系列表
        // 虚拟数据
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (代数平方根)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. 有理侧平方根 V 的计算 (简单的整数运算)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. 代数侧平方根 gamma 的计算 (Montgomery法等)
        // 求出巨大代数域 O_K 的元素 gamma，并通过同态映射 phi 映射到现实世界
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // 为了回避理想类群与单位群的障碍(Obstruction)，
        // 前提是在Phase 2和4中添加了二次剩余特征(Quadratic Characters)的列。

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

    // 初始化流水线
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. 多项式选择
    poly_select.select(N);

    // 2. 筛选 (Sieve) 处理
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. 过滤 (矩阵压缩)
    filter.reduce_matrix(relations);

    // 4. 线性代数 (GF(2)上的零空间搜索)
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. 代数平方根的计算与GCD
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

## 2. GNFS的最终目的： $X^2 \equiv Y^2 \pmod N$

GNFS的最后阶段要构造满足 $X^2\equiv Y^2\pmod N$ 的平方根对，再通过GCD寻找因子。

$$X^2 \equiv Y^2 \pmod N$$

该同余式推出 $N\mid(X-Y)(X+Y)$。若 $N$ 是两个奇素数的乘积，且平方根对满足 $X\not\equiv\pm Y\pmod N$，则 $\gcd(X-Y,N)$ 与 $\gcd(X+Y,N)$ 至少有一个会给出非平凡因子。单独一个GCD可能是平凡值，因此要同时尝试两者。

GNFS的难点是构造这样的平方根对。本文代码没有实现这项计算，因此不会产生因子。

---

## 3. Phase 1: 多项式选择（Polynomial Selection）

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // m = N^(1/d) 的计算与 base-m 展开
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

GNFS的第一步，是构建连接两个世界的“魔法多项式”。
对于巨大的数 $N$，我们选取一个整数 $m$。通常选取 $m \approx N^{1/d}$（代码中假设为 $d=6$ 次多项式）。

然后，将 $N$ 展开为 $m$ 进制，利用其系数构建多项式 $f(x)$。
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

这个多项式 $f(x)$ 具有一个极其重要的性质： **“当变量 $x$ 代入 $m$ 时，结果正好是 $N$（$f(m) = N$）”** 。换句话说，$f(m) \equiv 0 \pmod N$。
有理侧的多项式定义为 $g(x) = x - m$。
这种以 $m$ 为基数的展开满足 $f(m)=N$，但不能保证 $f(x)$ 不可约。实际GNFS会在多项式选择和优化时检查不可约性及其他性质。

这样，由 $f(x)=0$ 的根 $\alpha$ 所支配的 **“代数域世界 $\mathbb{Z}[\alpha]$” ** ，与普通的 **“有理数（整数）世界 $\mathbb{Z}$”** ，通过 $x \to m$ 的“环同态映射（Homomorphism）”被紧密地连接在了一起。

多项式选择需权衡系数大小、根的性质和后续数值平滑的可能性。已有Kleinjung类方法及LLL优化；耗时取决于输入和参数，不能一概说数月。

---

## 4. Phase 2: 特殊 $q$ 格筛选法（Special-q Lattice Sieving）

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // 将 (a, b) 的对映射到每个特殊素数 q 的格子中，
        // 执行将缓存效率提升到极限的筛选。
        // ...
    }
};
```

准备好两个世界后，下一步就是在这两个世界中寻找“平滑数（仅由小素数组成的数）”。
生成无数个整数对 $(a, b)$，并计算以下两个值：

1. **有理侧的值** ： $a - bm$
2. **代数侧的范数** ： $b^d f(a/b)$

GNFS的目的是收集几千万到几亿个 **“有理侧和代数侧的值都能被小素因子完全分解的整数对（Relation：关系）”** 。

在早期的GNFS中，使用“线筛选（Line Sieve）”，即把 $(a, b)$ 排列在 $xy$ 平面上，从头开始依次用素数去除。然而，这种做法会导致在内存各处跳跃访问，引发频繁的缓存未命中，速度非常慢。

因此，在当前的尖端代码中使用了 **“特殊 $q$ 格筛选（Special-q Lattice Sieve）”** 技术。
特殊$q$条件将候选限制在格上，但不保证适合CPU缓存或具有固定的内存访问步长。
通过引入格筛选，GNFS的计算速度得到了戏剧性的提升。

---

## 5. Phase 3: 过滤（Filtering）

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

收集关系式后，过滤会为线性代数整理数据。

1. **单例删除**：若某个素数或素理想只出现在一个关系式中，该关系式无法参与使对应指数为偶数的依赖关系；删除它可能引发后续删除。

2. **团合并**：组合共享因子的关系式以减少行数或矩阵权重，并非让矩阵变稠密。实际过滤还包含其他结构化步骤。

---

## 6. Phase 4: GF(2) 上的线性代数（Block Wiedemann法）

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // 迭代进行稀疏矩阵与向量的乘积运算，
        // 找到多个满足 M * x = 0 mod 2 的解向量(零空间)。
    }
};
```

终于到了拼图的核心。
将收集到的关系相乘，寻找 **“所有素因子的指数都变成偶数次方的组合”** 。

这在数学上等同于，用一个元素为各素数指数的“偶数/奇数（即0或1）”的巨大矩阵 $M$，和一个表示使用哪些关系的向量 $x$，
求解满足 **$M \cdot x \equiv 0 \pmod 2$** 的解向量 $x$（零空间、核）。

我们需要解开数百万行 × 数百万列这种惊人规模矩阵的联立方程式。如果使用普通的高斯消元法，计算复杂度将达到 $O(N^3)$，即使到宇宙终结也算不完。

因此，最尖端的实现采用了 **“Block Wiedemann（分块维德曼）法”** 。
这是一种Krylov子空间法，利用矩阵 $M$ “非常稀疏（几乎全是0）”的特点，通过迭代进行矩阵与向量的乘法运算来推导出解。
与传统的Block Lanczos法不同，Block Wiedemann法可以将计算过程完全分割给多个集群，因此在现代的分布式云计算或超级计算机的并行计算中能发挥压倒性的威力。

---

## 7. Phase 5: 代数平方根与因数提取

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


依赖关系得到偶数指数并不能单独保证代数理想是某个元素的平方。还需要二次特征等约束，以及单独的代数平方根计算。代码中的 V=1、Y=1 只是占位值，本文并未执行这些计算。

记有理侧平方根为 V。由于 $f(m)\equiv0\pmod N$，求值映射 $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$（$\alpha\mapsto m$）可将代数平方根映为 Y。令 X=V，则 $X^2\equiv Y^2\pmod N$。同时尝试 $\gcd(X-Y,N)$ 和 $\gcd(X+Y,N)$；若均为平凡结果，则换用其他依赖关系。

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## 结语

实际运行GNFS需要收集足够多的关系式，执行过滤、线性代数和代数平方根计算。本文代码没有实现这些步骤，因此不会得到任何因子。它只是教学骨架；实际分解可参考 [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)。


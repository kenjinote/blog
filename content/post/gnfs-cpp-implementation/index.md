---
title: "一般数体篩法（GNFS）の仕組みをC++の学習用骨格で解説"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "数学", "暗号"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "一般数体篩法（GNFS）の主要5段階を概説します。掲載コードは処理の流れを示す教育用の骨格で、実際の素因数分解は行いません。"
---

# GNFSの5段階を学ぶ：C++の教育用スケルトン

現代の[RSA公開鍵](https://kenji.blog/p/modern-cryptography-public-key-hash-signature/)では、法 $N=pq$ は二つの大きな素数の積です。一般数体篩法（GNFS）は、大きな整数を分解するための代表的な古典アルゴリズムです。RSAの安全性は、鍵の法を現実的な計算資源で因数分解することが難しい点に依存します。

この記事ではGNFSの5段階を概説し、各段階の役割を示すC++の学習用骨格を掲載します。

---

注意：以下のコードはGNFSソルバーではなく、5段階の名前とデータの流れを示す学習用の骨組みです。素数基底生成、篩、フィルタリング、ヌル空間計算、代数的平方根計算は省略またはダミーで、入力 N の因数分解は成功しません。実用実装については[CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)を参照してください。

## 1. GNFSの5段階を示すC++学習用スケルトン

以下のコードは、GNFSの5つの概念段階をクラスに対応付けた説明用の骨組みです。実際の数体篩法ソフトウェアであるCADO-NFSとは異なり、ここでは計算の中核を省略しています。

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Boost.Multiprecisionの多倍長整数を使用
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
// Phase 1: Polynomial Selection (Kleinjungのアルゴリズム)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // 代数側多項式 f(x)
    std::vector<cpp_int> g; // 有理側多項式 g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // 簡易的な base-m 展開 (d次)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // 簡易なmの概算 (Boostの関数を利用しない近似)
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
// Phase 2: Lattice Sieving (格子篩法)
// ============================================================================
// 近年のGNFSは、Line Sieve（直線篩）ではなく、Franke-Kleinjungらによる
// 特殊q格子篩 (Special-q Lattice Sieving) を用いるのがデファクトスタンダードです。
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (省略) 実際には素数生成とルジャンドル記号等での絞り込みを行う
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // モック実装: 実際の格子篩は数百GBのメモリ空間をブロック単位でスキャンする
        // (a, b) のペアを特殊素数 q ごとの格子 (a = i*q + j*...) にマッピングし、
        // Placeholder only; this example does not model cache behavior.

        // デモ用にダミーのリレーションを1つ追加
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (特異点パージとクリークマージ)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (1度しか出現しない素数を持つリレーションの削除)
        // Combining relations can reduce matrix rows or weight; details are omitted.
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann 法)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // 近年のスパコン環境では Block Lanczos 法よりも、分散コンピューティングに
    // 適した Block Wiedemann 法 (Coppersmith実装) が最先端として利用される。
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // スパース行列(疎行列)とベクトルの積演算を反復し、
        // M * x = 0 mod 2 となる解ベクトル(カーネル)を複数見つける。

        std::vector<std::vector<int>> dependencies; // 依存関係のリスト
        // ダミーデータ
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (代数的平方根)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. 有理側の平方根 V の計算 (単純な整数演算)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. 代数側の平方根 gamma の計算 (Montgomery's method 等)
        // 巨大な代数体 O_K の要素 gamma を求め、準同型写像 phi で現実の世界にマッピングする
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // イデアル類群と単数群の障害(Obstruction)を回避するため、
        // Phase 2と4で平方剰余指標(Quadratic Characters)の列が追加されている前提。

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

    // パイプラインの初期化
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. 多項式選択
    poly_select.select(N);

    // 2. 篩（シーブ）処理
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. フィルタリング（行列圧縮）
    filter.reduce_matrix(relations);

    // 4. 線形代数（GF(2)上のヌルスペース探索）
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. 代数的平方根の計算とGCD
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

## 2. GNFSの最終目的： $X^2 \equiv Y^2 \pmod N$

GNFSの最終段階では、合同式 $X^2\equiv Y^2\pmod N$ を満たす平方根の組を構成し、GCDから因数を取り出します。

$$X^2 \equiv Y^2 \pmod N$$

この合同式から $N\mid(X-Y)(X+Y)$ が従います。$N$ が奇数の半素数で、$X\not\equiv\pm Y\pmod N$ となる平方根の組が得られれば、通常は $\gcd(X-Y,N)$ と $\gcd(X+Y,N)$ の少なくとも一方から非自明な因数を得られます。片方だけでは自明な値になることがあるため、両方を試します。

GNFSの難所はこの合同式を満たす組を作ることです。掲載コードはその計算を実装していないため、因数を生成しません。

---

## 3. Phase 1: 多項式選択（Polynomial Selection）

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // m = N^(1/d) の計算と base-m 展開
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

GNFSの最初のステップは、2つの世界を橋渡しするための「魔法の多項式」を作ることです。
巨大な数 $N$ に対して、整数 $m$ を選びます。通常 $m \approx N^{1/d}$ となるように選びます（コード中では $d=6$ 次の多項式を想定）。

そして、$N$ を $m$ 進数展開し、その係数を使って多項式 $f(x)$ を構築します。
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

この多項式 $f(x)$ には、 **「変数 $x$ に $m$ を代入すると、ちょうど $N$ になる（$f(m) = N$）」** という極めて重要な性質があります。言い換えれば、$f(m) \equiv 0 \pmod N$ です。
有理側の多項式は $g(x) = x - m$ と定義されます。
この基数展開は $f(m)=N$ を満たしますが、$f(x)$ の既約性は保証しません。実用のGNFSでは、多項式の既約性などを確認し、選択・最適化します。

$f(m)\equiv0\pmod N$ なので、評価 $\alpha\mapsto m$ は $\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ の環準同型を定めます。

多項式選択では係数の大きさや根の性質、後続段階で滑らかな値が得られる見込みを考慮します。Kleinjungの方法やLLLを使う最適化がありますが、所要時間は入力と設定に依存し、数か月と一律には言えません。

---

## 4. Phase 2: 特殊 $q$ 格子篩法（Special-q Lattice Sieving）

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
// Special-q の合同条件で候補を格子に制限する処理のプレースホルダー。
        // Placeholder only; this example does not model cache behavior.
        // ...
    }
};
```

2つの世界を用意したら、次はその両方の世界で「滑らかな数（小さな素数だけで構成される数）」を探すステップに入ります。
整数ペア $(a, b)$ を無数に生成し、以下の2つの値を計算します。

1. **有理側の値** ： $a - bm$
2. **代数側のノルム** ： $b^d f(a/b)$

ここでは両側が因子基底の範囲で滑らかな関係式を基本例として説明します。実用実装では大きな素因数を一つ以上含む部分関係式も受け入れ、後で組み合わせることがあります。必要な関係式数は入力と設定で変わります。

初期のGNFSでは、$(a, b)$ を $xy$ 平面上に並べて端から順に素数で割っていく「直線篩（Line Sieve）」が使われていました。しかし、これではメモリのあちこちへアクセスするためキャッシュミスが多発し、非常に遅いという弱点がありました。

そこで、現在の最先端コードでは **「特殊 $q$ 格子篩（Special-q Lattice Sieve）」** という手法が用いられます。
特殊$q$条件は候補を格子に制限しますが、キャッシュ適合や一定のメモリアクセス幅を保証しません。
この格子篩の導入により、GNFSの計算速度は劇的に向上しました。

---

## 5. Phase 3: フィルタリング（Filtering）

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

関係式を集めた後、Filteringで線形代数に渡すデータを整理します。

1. **Singleton removal**: ある素数（素イデアル）が一つの関係式にしか現れない場合、その関係式を除くと、その列の指数を偶数にする依存関係を作れません。この操作を繰り返すと、不要な関係式を連鎖的に除けます。

2. **Clique merging**: 共有する素因数を持つ関係式を組み合わせ、行数や非零要素数を減らします。行列を密にする操作ではありません。実際のフィルタリングは、より多くの構造化された処理を含みます。

---

## 6. Phase 4: GF(2) 上の線形代数（Block Wiedemann法）

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // スパース行列(疎行列)とベクトルの積演算を反復し、
        // M * x = 0 mod 2 となる解ベクトル(カーネル)を複数見つける。
    }
};
```

いよいよ、パズルの核心です。
集めたリレーションを掛け合わせて **「素因数の指数がすべて偶数になる組み合わせ」** を探します。

これは数学的には、各素数の指数の「偶数・奇数（つまり0か1）」を要素とする巨大な行列 $M$ と、どのリレーションを使うかを表すベクトル $x$ を用いて、
**$M \cdot x \equiv 0 \pmod 2$**
となる解ベクトル $x$ （ヌルスペース・カーネル）を求めることに他なりません。

数百万行 × 数百万列という、とてつもないサイズの行列の連立方程式を解かなければなりません。通常の[ガウス](https://kenji.blog/p/gauss/)の消去法では計算量が $O(N^3)$ となり、宇宙が終わるまで計算が終わりません。

そこで、最先端の実装では **「Block Wiedemann（ブ[ロック](https://kenji.blog/p/rdbms-transaction-acid-isolation-level-lock/)・ヴィーデマン）法」** が採用されています。
これは、行列 $M$ が「非常にスパース（0がほとんど）」であることを利用し、行列とベクトルの掛け算を反復的に行うことで解を導き出すクリロフ部分空間法の一種です。
Block Wiedemann法は疎なGF(2)行列に使われるKrylov部分空間法の一つで、実装によって複数プロセスへ分散できます。並列化の効率は行列と実装に依存します。

---

## 7. Phase 5: 代数的平方根と因数の抽出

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


線形代数の依存関係で指数を偶数にしても、代数側のイデアルが要素の平方になるとは限りません。二次指標などの制約と、別途の代数的平方根計算が必要です。掲載コードの V=1, Y=1 はダミーで、この計算をしません。

有理側の平方根を V とします。$f(m)\equiv0\pmod N$ なので、評価写像 $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$（$\alpha\mapsto m$）で代数側の平方根を Y に写します。X=V と置くと $X^2\equiv Y^2\pmod N$ です。$\gcd(X-Y,N)$ と $\gcd(X+Y,N)$ を試し、両方が自明なら別の依存関係を使います。

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## 結び

GNFSの実計算では、十分な関係式の収集、フィルタリング、線形代数、代数的平方根の計算が必要です。掲載コードはこれらを実装していないため、因数分解結果は出せません。ここでのC++コードは各段階を把握するための学習用骨格であり、実用的な処理は[CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)などの実装を参照してください。


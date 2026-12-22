---
title: '一般数体篩法（GNFS）の主要段階を学ぶ｜C++の教育用スケルトン'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "数学", "暗号"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: '一般数体篩法（GNFS）の主要段階をC++の教育用スケルトンで紹介します。篩い・フィルタ・線形代数・平方根処理は省略または仮置きで、入力の因数分解は行いません。'
---

# 一般数体篩法（GNFS）の主要段階を学ぶ：C++の教育用スケルトン

RSAの安全性は、公開鍵の法である大きな合成数の素因数分解が難しいことに一部依存しています。一般数体篩法（GNFS）は、古典計算機で大きな一般形整数を因数分解する有力なアルゴリズムです。ただし、GNFSは一般的な暗号解読アルゴリズムではありません。

この記事では、GNFSの主要段階を概説し、Boostの `boost::multiprecision` を使ったC++の教育用スケルトンを示します。このコードはGNFSの実装ではありません。因子基底の生成は省略され、篩いは作り物の関係を返し、フィルタは何もせず、線形代数はダミーデータを返し、平方根も仮置きです。例に示す数の因数分解は行いません。

コードは因数分解プログラムではなく、GNFSの段階構成を追うための例として読んでください。

---

## 1. GNFSの段階構成（教育用コード例）

次のコードは、GNFSの大きな5段階をC++のクラスで示す骨組みです。計算の中核となるアルゴリズムは省略または仮置きです。実際に因数分解を行うコードではありません。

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
// [GNFS教育用スケルトン] 段階構成の例。因数分解の実装ではありません。
// GNFSの中核アルゴリズムは省略または仮置きです。
// ============================================================================

struct Relation {
    int64_t a;
    int64_t b;
    std::vector<uint32_t> rational_primes;
    std::vector<uint32_t> algebraic_primes;
};

// ============================================================================
// Phase 1: 教育用のm進多項式構成（実用的な多項式選択ではない）
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // 代数側多項式 f(x)
    std::vector<cpp_int> g; // 有理側多項式 g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

    // 単純なm進展開。実用的な多項式選択には、より多くの処理が必要。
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
// 特殊q格子篩は、GNFSの関係収集に使われる方法の一つ。
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Factor-base generation omitted (bounds: " << rational_bound << ", " << algebraic_bound << ")" << std::endl;
        // 仮置き: 因子基底の生成も絞り込みも行わない。
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q lattice sieving omitted; returning a mock relation..." << std::endl;
        std::vector<Relation> relations;
        // 仮置き: ここでは格子篩も関係の検証も行わない。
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
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann 法)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // Block Wiedemann法は、実用GNFSで使われる疎線形代数の方法の一つ。
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Block Wiedemann algorithm over GF(2) starting..." << std::endl;
        // 仮置き: 行列を作らず、カーネルも計算しない。
        
        std::vector<std::vector<int>> dependencies; // 依存関係のリスト
        // ダミーデータ
        dependencies.push_back({0}); 
        
        std::cout << "[Phase 4] Returned " << dependencies.size() << " placeholder dependency entry." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (代数的平方根)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic Square Root computation..." << std::endl;
        
        // 仮置きの値。どちらの平方根も計算しない。
        // 1. 有理側の平方根 V
        cpp_int V = 1; 
        // V = sqrt( prod(a - bm) ) mod N
        
        // 2. 代数側の平方根 gamma
        // 仮置き: 代数的平方根も準同型写像も計算しない。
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
    
    // 例示用の合成数 N。ここでは因数分解を実行しない。
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");
    
    // 多項式の次数 (130桁超えの場合は通常 5次〜6次 を選択)
    int degree = 6; 
    
    // パイプラインの初期化
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // 仮の値。実用GNFSのパラメータではない。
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
    std::cout << "\n[System] Teaching skeleton finished in " << elapsed.count() << " seconds; no factorization was performed." << std::endl;
    
    return 0;
}
```

以下では実用GNFSの段階と数学的な役割を概説します。上のコードはそれらの計算を実装していません。

---

## 2. GNFSの最終目的： $X^2 \equiv Y^2 \pmod N$

GNFSが最終的に目指すのは、合成数 $N$ を法とする次の平方剰余の合同式です。

$$X^2 \equiv Y^2 \pmod N$$

この式は、「$X^2$ と $Y^2$ を $N$ で割った余りが等しい」ことを意味します。これを変形すると、
$X^2 - Y^2 \equiv 0 \pmod N$
つまり、$(X-Y)(X+Y)$ が $N$ の倍数になります。

もし $X^2\equiv Y^2\pmod N$ かつ $X\not\equiv\pm Y\pmod N$ なら、$\gcd(X-Y,N)$ は $N$ の自明でない真の因数です。[ユークリッドの互除法](https://kenji.blog/p/euclidean-algorithm/)でこの最大公約数を計算します。候補によっては最大公約数が1または $N$ になるため、実装では別の依存関係も試します。

GNFSは有理側と代数体側の両方で関係を集め、素イデアルの指数の偶奇がすべて偶数になる組み合わせを探します。適切な依存関係から上の合同式を得ます。この流れはGNFSに特有で、他の因数分解アルゴリズムには異なる方法があります。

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

多項式選択では、$N$ を法として共通の根を持ち、滑らかな関係を見つけやすい性質の多項式を選びます。この例は $m\approx N^{1/d}$ の整数を取り、$N$ の $m$ 進展開から $f$ を作り、$g(x)=x-m$ とします。これは簡単な例であり、実用GNFSの多項式選択ではありません。

そして、$N$ を $m$ 進数展開し、その係数を使って多項式 $f(x)$ を構築します。
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

この構成では $f(m)=N$、$g(m)=0$ なので、両方の多項式は $N$ を法として $m$ を根に持ちます。実用GNFSの多項式選択では、適切な既約性なども満たし、係数の大きさや根の性質を最適化します。このコードはその検査や最適化を行いません。

多項式 $f$ が既約なら、その根 $\alpha$ は代数体を定めます。$\mathbb{Z}[\alpha]$ はその中の整環であり、整数環全体と一致するとは限りません。$\alpha$ を $N$ を法として $m$ に写すことで代数側と有理側を結びます。

実用システムのCADO-NFSなどでは、多項式選択専用のアルゴリズムを用います。格子基底簡約が探索の一部になる場合もありますが、ここに示した $m$ 進展開は実用向け多項式の選択方法ではありません。

---

## 4. Phase 2: 特殊 $q$ 格子篩法（Special-q Lattice Sieving）

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // 実際の特殊q篩いは (a, b) の部分格子を探索する。
        // ...
    }
};
```

次は、有理側と代数側の両方で因子基底に関して滑らかな値を探します。実用実装では、少数の大きな素因数を許容する方式もあります。
整数ペア $(a, b)$ を無数に生成し、以下の2つの値を計算します。

1. **有理側の値**：$a-bm$
2. **代数側のノルム**：$b^d f(a/b)$

篩いでは、有理側と代数側の値が選んだ因子基底に関して滑らかな関係を集めます。実装によっては、少数の大きな素因数を許容する方式も使われます。

直線篩と格子篩は、関係収集を組み立てる二つの方法です。どちらが速いかはパラメータと実装によります。単純にキャッシュへの適合だけで優劣を説明することはできません。

特殊 $q$ 格子篩では素数 $q$ を固定し、選んだ側の値が $q$ で割り切れる $(a,b)$ の格子に探索を限定します。探索対象を絞って篩いを構造化しますが、CPUキャッシュに必ず収まることを保証するものではありません。

---

## 5. Phase 3: フィルタリング（Filtering）

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Singleton列と、それに依存する関係の除去。
        // 2. フィルインを管理しながら行う構造化マージ。
    }
};
```

関係収集で得た大量の重複を含むデータを、そのまま線形代数に渡すことはできません。**Filtering（フィルタリング）** では重複を取り除き、シングルトン列とそれに依存する関係を除去し、関係をマージして行列を縮小します。

1. **Singleton purging（シングルトンの除去）**
   ある因子基底の列に奇数の値が残りの関係のうち一つだけに現れる場合、その関係はその列の偶奇をゼロにする依存関係に含められません。その関係を除くと別のシングルトンが生じることがあるため、処理を繰り返します。

2. **マージ**
   構造化消去によって関係を組み合わせ、行列の次元を減らします。過剰なマージで疎行列が密になり計算費用が増えないよう、フィルインを管理します。

フィルタリングによって、線形代数で扱う疎行列を小さくします。

---

## 6. Phase 4: GF(2) 上の線形代数（Block Wiedemann法）

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // 仮置き: 行列を作らず、カーネルも計算しない。
    }
};
```

いよいよ、パズルの核心です。
集めたリレーションを掛け合わせて **「素因数の指数がすべて偶数になる組み合わせ」** を探します。

これは数学的には、各素数の指数の「偶数・奇数（つまり0か1）」を要素とする巨大な行列 $M$ と、どのリレーションを使うかを表すベクトル $x$ を用いて、
**$M \cdot x \equiv 0 \pmod 2$** 
となる解ベクトル $x$ （ヌルスペース・カーネル）を求めることに他なりません。

行列は数百万行・列になる場合があります。この規模では密行列向けのガウス消去法は実用的でないため、疎性を利用するLanczos法やWiedemann法などが使われます。

Block Wiedemann法は、CADO-NFSなどで使われるクリロフ部分空間法の一つです。疎行列とベクトルの積を反復し、並列・分散計算を支援します。実装によってはBlock Lanczos法など別の手法も使われます。

---

## 7. Phase 5: 代数的平方根と因数の抽出

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 仮置きの値。どちらの平方根も計算しない。
        // 1. 有理側の平方根 V
        cpp_int V = 1; 
        
        // 2. 代数側の平方根 gamma の計算
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N); // GCD(X-Y, N)
    }
};
```

Phase 4の依存関係では、符号を含めて有理側の指数が偶数になり、代数側の素イデアル指数も偶数になります。有理側の積は整数の平方として平方根を計算できます。

代数側では、イデアルの積が平方であることだけでは、その積が数体の元の平方であるとは限りません。イデアル類や単数に関する条件も確認する必要があります。実装では指標の情報を加えて平方根計算に適した依存関係を選びますが、成功が保証されるわけではないため、複数の依存関係を試す場合があります。

$$V^2 = \prod_{i\in S} (a_i - b_i m)$$

$\gamma$ を求める代数的平方根計算は、専用の複雑なアルゴリズムを必要とする独立した段階です。

代数側の平方根は、$\alpha$ を $N$ を法として $m$ に写す準同型写像で剰余類へ写します。有理側の平方根と合わせ、$N$ を法とする平方の合同式の候補を得ます。

**$$X^2 \equiv Y^2 \pmod N$$** 

実装では $\gcd(X-Y,N)$ を計算します。結果が自明な因数なら別の依存関係を試します。あるRSA法の因数分解に成功すれば、その鍵は危殆化しますが、RSA全体が一律に破られるという意味ではありません。上のコード例はこれらの計算を実行しません。

---

## 結び

GNFSは代数的整数論と大規模な計算工学を組み合わせます。実用実装には、多項式選択、大規模な篩い、フィルタリング、疎線形代数、代数的平方根計算が必要です。

RSAの安全性は、利用する鍵サイズと前提のもとで公開法を因数分解する難しさに依存します。

この教育用スケルトンはGNFSの段階とデータの流れを示す例です。実用GNFSの実装ではなく、例の入力を因数分解できません。




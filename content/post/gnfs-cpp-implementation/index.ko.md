---







title: '일반 수체 체(GNFS) 이해하기｜C++ 교육용 골격'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "수학", "암호"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'C++ 교육용 골격으로 GNFS의 주요 단계를 소개합니다. 핵심 단계 중 일부는 자리표시자이며, 이 코드는 예제 입력을 인수분해하거나 RSA를 깨지 않습니다.'
---

# GNFS 이해하기: C++ 교육용 골격

현대 인터넷의 근간을 지탱하는 「[RSA](https://kenji.blog/ko/p/modern-cryptography-public-key-hash-signature/) 암호」. 그 견고함은 「거대한 합성수를 소인수분해하는 것은 현재의 컴퓨터로는 사실상 불가능하다」는 수학적 신념에 의존하고 있습니다.

고전 컴퓨터에서 GNFS는 큰 일반 정수의 인수분해에 쓰이는 주요 알고리즘 중 하나입니다. GNFS는 정수 인수분해 문제를 다루며 범용 암호분석 알고리즘은 아닙니다.

이 글에서는 GNFS의 주요 단계를 설명하고 `boost::multiprecision`을 사용하는 C++ 교육용 골격을 소개합니다. 실제 GNFS 구현은 아닙니다. 인수 기저 생성은 생략되고, 체는 가짜 관계를 반환하며, 필터링은 아무 작업도 하지 않고, 선형 대수는 더미 데이터를 반환하고, 제곱근 단계는 자리표시자 값을 사용합니다. 예제 입력을 인수분해하거나 RSA를 깨지 않습니다.

코드는 GNFS 단계의 구조를 살펴보는 예시로 읽어주세요. 인수분해 프로그램이 아닙니다.

---

## 1. GNFS 파이프라인 개요 (교육용 코드 골격)

아래 코드는 GNFS의 다섯 주요 단계를 C++ 클래스로 개략적으로 보여줍니다. 실제 계산을 수행하는 알고리즘은 생략되어 있습니다. 다음 설명에서 실제 구현이 수행해야 하는 작업을 설명합니다.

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

이 코드는 교육용 골격입니다. 이어서 GNFS의 실제 단계와 관련 수학을 설명합니다.

---

## 2. GNFS의 최종 목적: $X^2 \equiv Y^2 \pmod N$

GNFS뿐만 아니라 현대의 거대 소인수분해 알고리즘 대부분이 목표로 하는 것은 다음 합동식을 만족하는 자명하지 않은 쌍 $(X, Y)$를 찾는 것입니다.

$$X^2 \equiv Y^2 \pmod N$$

이 식은 「$X^2$과 $Y^2$을 $N$으로 나눈 나머지가 같다」는 것을 의미합니다. 이를 변형하면,
$X^2 - Y^2 \equiv 0 \pmod N$
즉, $(X-Y)(X+Y)$가 $N$의 배수가 됩니다.

만약 $X \not\equiv \pm Y \pmod N$ (비자명한 해)라면, $(X-Y)$와 $N$ 사이에는 「1보다 크고 $N$보다 작은 공약수」가 존재하게 됩니다.
여기서 [유클리드 호제법](https://kenji.blog/p/euclidean-algorithm/)을 사용하여 **$\gcd(X-Y, N)$** 을 계산하면, $N$의 소인수를 아주 쉽게 구할 수 있습니다.

하지만 이 $X$와 $Y$를 찾는 것은 사막에서 바늘을 찾는 것과 같습니다. 그래서 GNFS는 「현실의 정수 세계」와 「다항식의 대수체 세계」라는 **두 세계** 를 만들어내고, 계산을 분산시키는 천재적인 접근법을 취합니다.

---

## 3. Phase 1: 다항식 선택 (Polynomial Selection)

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

다항식 선택은 $N$을 법으로 공통 근을 갖고 매끄러운 관계를 찾기 쉬운 성질을 가진 다항식을 찾습니다.
거대한 수 $N$에 대해, 정수 $m$을 선택합니다. 보통 $m \approx N^{1/d}$이 되도록 선택합니다(코드에서는 $d=6$차 다항식을 가정).

그리고 $N$을 $m$진수로 전개하고, 그 계수를 사용하여 다항식 $f(x)$를 구성합니다.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

이 다항식 $f(x)$에는 **「변수 $x$에 $m$을 대입하면 정확히 $N$이 된다 ($f(m) = N$)」** 는 매우 중요한 성질이 있습니다. 다시 말해, $f(m) \equiv 0 \pmod N$입니다.
유리 측 다항식은 $g(x) = x - m$으로 정의됩니다.

$f$가 기약이면 근 $\alpha$는 수체를 정의합니다. 환 $\mathbb{Z}[\alpha]$는 그 수체의 하나의 오더이며 완전한 정수환과 같지 않을 수 있습니다. $\alpha$를 modulo $N$에서 $m$으로 보내는 사상이 대수적 측과 유리적 측을 연결합니다.

CADO-NFS 같은 생산용 시스템은 전문적인 다항식 선택 알고리즘을 사용합니다. 격자 축약이 검색에 쓰일 수 있지만, 여기의 $m$진 전개는 생산 품질 다항식 선택 방법이 아닙니다.

---

## 4. Phase 2: 특수 $q$ 격자 체 (Special-q Lattice Sieving)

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

두 세계를 준비했다면, 다음은 양쪽 세계 모두에서 「매끄러운 수(작은 소수들로만 이루어진 수)」를 찾는 단계로 들어갑니다.
정수 쌍 $(a, b)$를 무수히 생성하고, 다음 두 값을 계산합니다.

1. **유리 측의 값**: $a - bm$
2. **대수 측의 노름(Norm)**: $b^d f(a/b)$

체는 선택한 인수 기저에 대해 값이 매끄러운 관계를 모읍니다. 일부 설정에서는 소수의 큰 인수를 허용할 수 있습니다.

선형 체와 격자 체는 관계 수집을 구성하는 두 방식입니다. 성능은 매개변수와 구현에 따라 달라지므로, 차이를 캐시 사용의 보장으로 단순화해서는 안 됩니다.

Special-$q$ 격자 체는 관계 수집을 구성하는 널리 쓰이는 방법 중 하나이며 성능은 매개변수와 구현에 따라 달라집니다.
특수-$q$ 격자 체는 선택한 측의 값이 $q$로 나누어지는 $(a,b)$ 쌍의 격자로 검색을 제한합니다. 이는 검색 공간을 구조화하지만, 메모리 접근이 특정 CPU 캐시에 들어맞는다는 보장은 아닙니다.

---

## 5. Phase 3: 필터링 (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

관계 수집으로 크고 중복된 집합이 생길 수 있습니다. 필터링은 중복 항목과 싱글턴 열 및 관련 관계를 제거하고, 선형 대수 단계에서 사용할 행렬을 줄이도록 관계를 병합합니다.

그래서 **필터링(Filtering)** 이라 불리는, 행렬의 초압축 프로세스가 수행됩니다.

1. **싱글턴 열 제거**
   인수 기저 열에 남은 관계 중 하나에만 홀수 항목이 있다면, 해당 관계는 그 열의 패리티가 짝수가 되는 종속 관계에 포함될 수 없습니다. 이를 제거하면 다른 싱글턴 열이 드러날 수 있어 과정을 반복합니다.

2. **관계 병합**
   구조화된 소거는 채움 증가를 제어하면서 관계를 결합해 행렬 차원을 줄입니다. 통제되지 않은 병합은 희소 행렬을 더 조밀하게 만들어 풀이 비용을 높입니다.

이 최적화를 통해 거대한 스파스 행렬은 계산 가능한 크기로 극적으로 압축됩니다.

---

## 6. Phase 4: GF(2) 상의 선형 대수 (Block Wiedemann 법)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

드디어 퍼즐의 핵심입니다.
수집한 관계식을 곱하여 **「소인수의 지수가 모두 짝수승이 되는 조합」** 을 찾습니다.

이는 수학적으로 각 소수 지수의 「짝수·홀수(즉, 0 또는 1)」를 원소로 하는 거대한 행렬 $M$과, 어떤 관계식을 사용할지를 나타내는 벡터 $x$를 사용하여,
**$M \cdot x \equiv 0 \pmod 2$**
가 되는 해 벡터 $x$(널 스페이스·커널)를 구하는 것과 다름없습니다.

행렬은 수백만 개의 행과 열을 가질 수 있습니다. 이 규모에서는 밀집 가우스 소거가 비실용적이므로, 행렬 구조를 이용하는 희소 기법을 사용합니다.

Block Wiedemann은 CADO-NFS를 포함한 일부 구현에서 쓰이는 Krylov 부분공간 기법입니다. 희소 행렬-벡터 곱을 반복하고 병렬 또는 분산 계산을 지원합니다. 다른 구현은 Block Lanczos 등 다른 방법을 쓸 수 있습니다.

---

## 7. Phase 5: 대수적 제곱근과 인수 추출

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

Phase 4의 행렬 계산으로 인해 우리는 「곱하면 모든 소인수가 짝수승이 되는 관계식의 집합 $S$」를 손에 넣었습니다.
이로써 유리 측과 대수 측, 각각의 세계에서 「제곱」을 구성할 수 있습니다.

유리 측은 단순한 정수의 곱셈이므로 제곱근 $V$를 계산하는 것은 쉽습니다.
$$V^2 = \prod_{S} (a - bm)$$

**하지만 진짜 지옥은 「대수 측」에 있습니다.**
대수체의 세계 $\mathbb{Z}[\alpha]$에서는 소인수분해의 유일성이 성립하지 않기 때문에, 아이디얼을 사용하여 계산을 수행해 왔습니다. 행렬 계산으로 보장된 것은 **「아이디얼의 제곱」이 되는 것뿐이며, 「원소의 제곱($\gamma^2$)」이 되는 것은 보장되지 않은** 것입니다.

여기에는 「아이디얼 군의 장애물」과 「단수 군의 장애물」이라는 대수적 정수론의 거대한 벽이 가로막고 있습니다.
GNFS에서는 이 벽을 깨뜨리기 위해 **「이차 잉여 기호 (Quadratic Characters)」** 라는 마법을 사용합니다.
Phase 4의 행렬에 미리 수십 개의 특별한 소아이디얼에 대한 이차 잉여(르장드르 기호)의 열을 몰래 추가해 두는 것입니다. 문자 정보는 제곱근 단계에 적합한 종속 관계를 선택하는 데 도움이 되지만 성공을 보장하지는 않습니다. 여러 종속 관계를 시도해야 할 수 있습니다.

대수적 제곱근 계산은 별도의 비자명한 단계이며 전문 알고리즘을 사용합니다.

이어서 $\alpha$를 $m$으로 보내는 준동형이 modulo $N$의 값을 줍니다. 유리 측의 제곱근과 함께 제곱 합동식의 후보를 만듭니다.

**$$X^2 \equiv Y^2 \pmod N$$**

구현은 $\gcd(X-Y,N)$을 계산합니다. 결과가 자명할 수 있으므로 다른 종속 관계를 시도합니다. 특정 RSA 모듈러스를 인수분해하면 해당 키가 손상될 수 있지만 RSA 전체가 깨지는 것은 아닙니다. 여기의 코드는 이 단계를 실행하지 않습니다.

---

## 맺음말

GNFS는 대수적 정수론과 대규모 계산 공학을 결합합니다. 실제 운영용 구현에는 다항식 선택, 대규모 체질, 필터링, 희소 선형 대수, 대수적 제곱근 알고리즘이 필요합니다.

이 교육용 골격은 GNFS의 단계와 데이터 흐름을 보여주지만 실제 GNFS 구현은 아니며 예제 입력을 인수분해하지 않습니다.



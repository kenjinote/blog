---








title: "C++ 학습용 뼈대로 이해하는 GNFS"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "수학", "암호"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "GNFS의 주요 다섯 단계를 소개합니다. 코드는 흐름을 보여 주는 학습용 뼈대이며 실제 인수분해를 수행하지 않습니다."
---









# GNFS의 다섯 단계: C++ 학습용 뼈대

[RSA 공개키](https://kenji.blog/ko/p/modern-cryptography-public-key-hash-signature/)의 모듈러스 $N=pq$는 큰 두 소수의 곱입니다. 일반 수체 체(General Number Field Sieve, GNFS)는 큰 정수를 인수분해하는 것으로 알려진 고전적 방법 중 하나입니다. RSA 보안은 사용 가능한 계산 자원으로 키의 모듈러스를 현실적으로 인수분해하기 어렵다는 점에 의존합니다.

이 글은 GNFS의 다섯 단계를 개괄하고 각 단계의 역할을 보여 주는 C++ 학습용 뼈대를 소개합니다.

---

참고: 아래 코드는 GNFS 솔버가 아니라 단계와 데이터 흐름을 보여 주는 학습용 뼈대입니다. 인수 기저 생성, 체질, 필터링, 영공간 계산, 대수적 제곱근 단계는 생략되었거나 더미 데이터를 사용하므로 입력 N을 인수분해하지 않습니다. 완전한 구현은 [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/)를 참고하세요.

## 1. GNFS 다섯 단계를 보여 주는 C++ 학습용 뼈대

아래 코드는 GNFS의 개념적 다섯 단계를 C++ 클래스로 연결합니다. CADO-NFS 같은 완전한 수체 체 구현과 달리 핵심 계산은 생략되어 있습니다.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Boost.Multiprecision의 다정밀도 정수를 사용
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
// Phase 1: Polynomial Selection (Kleinjung의 알고리즘)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // 대수 측 다항식 f(x)
    std::vector<cpp_int> g; // 유리 측 다항식 g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // 간단한 base-m 전개 (d차)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // 간단한 m의 근사 (Boost 함수를 사용하지 않는 근사)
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
// Phase 2: Lattice Sieving (격자 체)
// ============================================================================
// 최근의 GNFS는 Line Sieve(직선 체)가 아닌 Franke-Kleinjung 등이 제안한
// 특수 q 격자 체 (Special-q Lattice Sieving)를 사용하는 것이 사실상 표준(de facto standard)입니다.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (생략) 실제로는 소수 생성 및 르장드르 기호 등으로 필터링을 수행
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // 모의 구현: 실제 격자 체는 수백 GB의 메모리 공간을 블록 단위로 스캔한다.
        // (a, b)의 쌍을 특수 소수 q마다의 격자 (a = i*q + j*...) 에 매핑하고,
        // 캐시 효율을 극한까지 높인 체(Sieve)를 실행한다.

        // 데모용으로 더미 관계식(relation)을 1개 추가
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (특이점 제거 및 클리크 병합)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (1번밖에 출현하지 않는 소수를 가진 관계식 삭제)
        // 2. Clique merging (희소 행렬을 조밀하게 만들기 위한 관계식 결합)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann 법)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // 최근의 슈퍼컴퓨터 환경에서는 Block Lanczos 법보다 분산 컴퓨팅에
    // 적합한 Block Wiedemann 법(Coppersmith 구현)이 최첨단 기술로 사용된다.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // 스파스(희소) 행렬과 벡터의 곱셈 연산을 반복하여,
        // M * x = 0 mod 2 가 되는 해 벡터(커널)를 여러 개 찾는다.

        std::vector<std::vector<int>> dependencies; // 의존 관계 리스트
        // 더미 데이터
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (대수적 제곱근)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. 유리 측 제곱근 V의 계산 (단순 정수 연산)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. 대수 측 제곱근 gamma의 계산 (Montgomery's method 등)
        // 거대한 대수체 O_K의 원소 gamma를 구하고, 준동형 사상 phi로 현실 세계에 매핑한다.
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // 아이디얼 군과 단수 군의 장애물(Obstruction)을 회피하기 위해,
        // Phase 2와 4에서 이차 잉여 기호(Quadratic Characters) 열이 추가되어 있다는 전제.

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

    // 파이프라인 초기화
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. 다항식 선택
    poly_select.select(N);

    // 2. 체(Sieve) 처리
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. 필터링 (행렬 압축)
    filter.reduce_matrix(relations);

    // 4. 선형 대수 (GF(2)에서의 널 스페이스 탐색)
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. 대수적 제곱근 계산 및 GCD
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

## 2. GNFS의 최종 목적: $X^2 \equiv Y^2 \pmod N$

GNFS의 마지막 단계에서는 $X^2\equiv Y^2\pmod N$을 만족하는 제곱근 쌍을 구성하고 GCD로 인수를 찾습니다.

$$X^2 \equiv Y^2 \pmod N$$

이 합동식에서 $N\mid(X-Y)(X+Y)$가 나옵니다. $N$이 두 홀수 소수의 곱이고 제곱근 쌍이 $X\not\equiv\pm Y\pmod N$을 만족하면 $\gcd(X-Y,N)$과 $\gcd(X+Y,N)$ 중 적어도 하나가 진인수를 줍니다. 한쪽 GCD는 자명할 수 있으므로 둘 다 시도합니다.

GNFS의 어려운 부분은 이 쌍을 구성하는 것입니다. 이 글의 코드는 그 계산을 구현하지 않아 인수를 내지 않습니다.

---

## 3. Phase 1: 다항식 선택 (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // m = N^(1/d) 의 계산 및 base-m 전개
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

GNFS의 첫 번째 단계는 두 세계를 이어주는 「마법의 다항식」을 만드는 것입니다.
거대한 수 $N$에 대해, 정수 $m$을 선택합니다. 보통 $m \approx N^{1/d}$이 되도록 선택합니다(코드에서는 $d=6$차 다항식을 가정).

그리고 $N$을 $m$진수로 전개하고, 그 계수를 사용하여 다항식 $f(x)$를 구성합니다.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

이 다항식 $f(x)$에는 **「변수 $x$에 $m$을 대입하면 정확히 $N$이 된다 ($f(m) = N$)」** 는 매우 중요한 성질이 있습니다. 다시 말해, $f(m) \equiv 0 \pmod N$입니다.
유리 측 다항식은 $g(x) = x - m$으로 정의됩니다.
이 기저-$m$ 전개는 $f(m)=N$을 만족하지만 $f(x)$의 기약성을 보장하지 않습니다. 실제 GNFS는 다항식 선택과 최적화 중 기약성 등 여러 성질을 확인합니다.

이로 인해, $f(x)=0$의 근 $\alpha$가 지배하는 **「대수체의 세계 $\mathbb{Z}[\alpha]$」 ** 와 일반적인 ** 「유리수(정수)의 세계 $\mathbb{Z}$」** 가 $x \to m$이라는 「환 준동형 사상(Homomorphism)」에 의해 강력하게 연결됩니다.

다항식 선택은 계수 크기, 근의 성질, 후속 단계에서 매끄러운 값을 얻을 가능성을 고려합니다. Kleinjung 계열 및 LLL 기반 최적화가 있지만 시간은 입력과 매개변수에 따라 달라집니다.

---

## 4. Phase 2: 특수 $q$ 격자 체 (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // (a, b)의 쌍을 특수 소수 q마다의 격자에 매핑하고,
        // 캐시 효율을 극한까지 높인 체(Sieve)를 실행한다.
        // ...
    }
};
```

두 세계를 준비했다면, 다음은 양쪽 세계 모두에서 「매끄러운 수(작은 소수들로만 이루어진 수)」를 찾는 단계로 들어갑니다.
정수 쌍 $(a, b)$를 무수히 생성하고, 다음 두 값을 계산합니다.

1. **유리 측의 값**: $a - bm$
2. **대수 측의 노름(Norm)**: $b^d f(a/b)$

기본 설명은 선택한 인수 기저에서 매끄러운 값으로 분해되는 관계식을 사용합니다. 실제 구현은 큰 소인수 여인수를 하나 이상 포함한 부분 관계식도 받아들여 나중에 결합할 수 있습니다. 필요한 관계식 수는 입력과 매개변수에 따라 달라집니다.

초기 GNFS에서는 $(a, b)$를 $xy$ 평면에 나열하고 가장자리부터 차례로 소수로 나누어가는 「직선 체(Line Sieve)」가 사용되었습니다. 하지만 이 방식은 메모리의 여기저기를 접근하기 때문에 캐시 미스가 다발하여, 매우 느리다는 약점이 있었습니다.

그래서 현재의 최첨단 코드에서는 **「특수 $q$ 격자 체 (Special-q Lattice Sieve)」** 라는 기법이 사용됩니다.
특수-$q$ 조건은 후보를 격자로 제한할 뿐, 캐시 적합성이나 고정된 메모리 접근 간격을 보장하지 않습니다.
이 격자 체의 도입으로 GNFS의 계산 속도는 비약적으로 향상되었습니다.

---

## 5. Phase 3: 필터링 (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

관계식을 모은 뒤 필터링으로 선형대수에 넘길 데이터를 정리합니다.

1. **싱글턴 제거**: 소수나 소 아이디얼이 관계식 하나에만 있으면 해당 관계식은 지수를 짝수로 만드는 종속 관계에 참여할 수 없습니다. 이를 제거하면 추가 제거가 이어질 수 있습니다.

2. **클리크 병합**: 인수를 공유하는 관계식을 결합해 행 수나 행렬 가중치를 줄이며, 행렬을 조밀하게 만들지는 않습니다. 실제 필터링에는 추가 구조화 단계가 있습니다.

---

## 6. Phase 4: GF(2) 상의 선형 대수 (Block Wiedemann 법)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // 스파스(희소) 행렬과 벡터의 곱셈 연산을 반복하여,
        // M * x = 0 mod 2 가 되는 해 벡터(커널)를 여러 개 찾는다.
    }
};
```

드디어 퍼즐의 핵심입니다.
수집한 관계식을 곱하여 **「소인수의 지수가 모두 짝수승이 되는 조합」** 을 찾습니다.

이는 수학적으로 각 소수 지수의 「짝수·홀수(즉, 0 또는 1)」를 원소로 하는 거대한 행렬 $M$과, 어떤 관계식을 사용할지를 나타내는 벡터 $x$를 사용하여,
**$M \cdot x \equiv 0 \pmod 2$**
가 되는 해 벡터 $x$(널 스페이스·커널)를 구하는 것과 다름없습니다.

수백만 행 × 수백만 열이라는 엄청난 크기의 행렬 연립방정식을 풀어야 합니다. 일반적인 가우스 소거법으로는 계산량이 $O(N^3)$이 되어 우주가 끝날 때까지 계산이 끝나지 않습니다.

그래서 최첨단 구현에서는 **「Block Wiedemann (블록 비데만) 법」** 이 채택되어 있습니다.
이는 행렬 $M$이 「매우 스파스함(대부분이 0)」을 이용하여, 행렬과 벡터의 곱셈을 반복적으로 수행하여 해를 도출해내는 크릴로프 부분공간법의 일종입니다.
기존의 Block Lanczos 법과 달리 Block Wiedemann 법은 계산 프로세스를 여러 클러스터로 완전히 분할할 수 있기 때문에, 현대의 분산 클라우드 컴퓨팅이나 슈퍼컴퓨터에서의 병렬 계산에서 압도적인 위력을 발휘합니다.

---

## 7. Phase 5: 대수적 제곱근과 인수 추출

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 1. 유리 측 제곱근 V의 계산
        cpp_int V = 1;

        // 2. 대수 측 제곱근 gamma의 계산
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

종속 관계에서 지수가 짝수여도 대수적 아이디얼이 원소의 제곱임을 보장하지 않습니다. 이차 특성 같은 추가 조건과 별도의 대수적 제곱근 계산이 필요합니다. 코드의 V=1, Y=1은 자리표시자이며 이 계산은 수행하지 않습니다.

유리 측 제곱근을 V라 하겠습니다. $f(m)\equiv0\pmod N$이므로 평가 사상 $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$, $\alpha\mapsto m$이 대수적 제곱근을 Y로 보냅니다. X=V로 두면 $X^2\equiv Y^2\pmod N$입니다. $\gcd(X-Y,N)$과 $\gcd(X+Y,N)$을 모두 시도하고, 둘 다 자명하면 다른 종속 관계를 사용합니다.

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## 맺음말

실제 GNFS 계산에는 충분한 관계식 수집, 필터링, 선형대수, 대수적 제곱근 계산이 필요합니다. 여기의 코드는 이 단계를 구현하지 않으므로 인수를 구하지 못합니다. 이는 학습용 뼈대이며, 실제 인수분해에는 [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/) 같은 구현을 참고하세요.


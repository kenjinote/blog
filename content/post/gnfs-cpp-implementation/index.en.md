---
title: "GNFS Explained with an Educational C++ Skeleton"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Math", "Cryptography"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "An overview of GNFS’s five main stages. The code is an educational skeleton that illustrates the flow; it does not perform an actual factorization."
---

# Five GNFS Stages: An Educational C++ Skeleton

In a [public RSA key](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/), the modulus $N=pq$ is the product of two large primes. The General Number Field Sieve (GNFS) is one of the established classical methods for factoring large integers. RSA security depends on the practical difficulty of factoring a key’s modulus with available computing resources.

This article outlines five GNFS stages and uses an educational C++ skeleton to illustrate their roles.

---

Note: The code below is not a GNFS solver. It is an educational skeleton showing stage names and data flow. Factor-base generation, sieving, filtering, nullspace computation, and the algebraic square-root step are omitted or replaced with dummy data, so the input N is not factored. For a full implementation, see [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).

## 1. An Educational C++ Skeleton for the Five GNFS Stages

The code below maps five conceptual GNFS stages to C++ classes. Unlike a complete number field sieve implementation such as CADO-NFS, it omits the core computations.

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
// Phase 1: Polynomial Selection (Kleinjung's algorithm)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Algebraic side polynomial f(x)
    std::vector<cpp_int> g; // Rational side polynomial g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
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
// In recent GNFS, instead of Line Sieve, Special-q Lattice Sieving by
// Franke-Kleinjung et al. is the de facto standard.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (Omitted) In reality, it generates primes and filters them using Legendre symbols, etc.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // Mock implementation: Actual lattice sieving scans hundreds of GB of memory space block by block.
        // It maps (a, b) pairs to lattices for each special prime q (a = i*q + j*...),
        // Placeholder for candidate enumeration under q-specific congruence conditions.

        // Add one dummy relation for demo
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (Singleton removal and clique merging)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (removing relations with primes that appear only once)
        // Combining relations can reduce matrix rows or weight; details are omitted.
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann method)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // In modern supercomputing environments, the Block Wiedemann method (Coppersmith implementation),
    // Block Wiedemann is one method for sparse GF(2) linear algebra.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.

        std::vector<std::vector<int>> dependencies; // List of dependencies
        // Dummy data
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. Compute the rational side square root V (simple integer arithmetic)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. Compute the algebraic side square root gamma (Montgomery's method, etc.)
        // Placeholder: a real implementation computes an algebraic square root and evaluates it modulo N.
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // Assuming that sequences of Quadratic Characters were added in Phases 2 and 4
        // to bypass the obstruction of the ideal class group and the unit group.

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

    // Initialize pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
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
    std::cout << "\n[System] GNFS Educational Skeleton Pipeline completed in " << elapsed.count() << " seconds." << std::endl;

    return 0;
}
```

---

## 2. The Final Goal of GNFS: $X^2 \equiv Y^2 \pmod N$

In the final stage of GNFS, one constructs a square-root pair satisfying $X^2\equiv Y^2\pmod N$ and uses gcds to seek a factor.

$$X^2 \equiv Y^2 \pmod N$$

This congruence implies $N\mid(X-Y)(X+Y)$. For an odd semiprime $N$, a square-root pair with $X\not\equiv\pm Y\pmod N$ lets a proper factor be obtained from at least one of $\gcd(X-Y,N)$ and $\gcd(X+Y,N)$. Either gcd alone can be trivial, so both are tested.

The hard part in GNFS is constructing such a pair. The code in this article does not implement that computation and does not produce factors.

---

## 3. Phase 1: Polynomial Selection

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

The first step of GNFS is to create a "magic polynomial" to bridge the two worlds.
For a huge number $N$, we choose an integer $m$. Usually, it is chosen such that $m \approx N^{1/d}$ (in the code, a polynomial of degree $d=6$ is assumed).

Then, $N$ is expanded in base $m$, and its coefficients are used to construct the polynomial $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

This polynomial $f(x)$ has the extremely important property that **"substituting $m$ for the variable $x$ evaluates exactly to $N$ ($f(m) = N$)"**. In other words, $f(m) \equiv 0 \pmod N$.
The rational side polynomial is defined as $g(x) = x - m$.
This base-$m$ construction gives $f(m)=N$ but does not guarantee that $f(x)$ is irreducible. Practical GNFS must validate irreducibility and other polynomial properties during selection and optimization.

$f(m)\equiv0\pmod N$, so evaluation at $\alpha\mapsto m$ defines a ring homomorphism $\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$.

Polynomial selection balances coefficient size, root properties, and expected smoothness later. Methods include Kleinjung-style selection and LLL-based optimization; runtime depends on the input and parameters, so there is no general months-long estimate.

---

## 4. Phase 2: Special-q Lattice Sieving

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
// Placeholder for candidate enumeration under special-q congruence conditions.
// Placeholder for candidate enumeration under special-q congruence conditions.
        // ...
    }
};
```

Once the two worlds are prepared, the next step is to search for "smooth numbers (numbers composed entirely of small prime factors)" in both worlds.
An infinite number of integer pairs $(a, b)$ are generated, and the following two values are calculated:

1. **Rational side value**: $a - bm$
2. **Algebraic side norm**: $b^d f(a/b)$

The basic description uses relations whose values are smooth over the chosen factor bases. Practical implementations may also accept partial relations with one or more large prime cofactors and combine them later. The required relation count depends on the input and parameters.

In the early GNFS, a "Line Sieve" was used, lining up $(a, b)$ on the $xy$ plane and sequentially dividing them by primes from the edges. However, this caused frequent cache misses due to accessing various parts of memory, and its weakness was being extremely slow.

Therefore, the current state-of-the-art code uses the **"Special-q Lattice Sieve"** method.
The special-$q$ condition restricts candidates to a lattice; it does not guarantee cache fit or a fixed memory-access stride.
With the introduction of this lattice sieving, the calculation speed of GNFS improved dramatically.

---

## 5. Phase 3: Filtering

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

After relation collection, filtering prepares the data for linear algebra.

1. **Singleton removal**: If a prime or prime ideal occurs in only one relation, its relation cannot participate in a dependency that makes the corresponding exponent even; removing it can trigger further removals.

2. **Clique merging**: Relations sharing factors are combined to reduce row count or matrix weight. This does not make the matrix dense. Production filtering includes additional structured steps.

---

## 6. Phase 4: Linear Algebra over GF(2) (Block Wiedemann Method)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

Finally, the core of the puzzle.
We multiply the collected relations to find the **"combination where the exponents of all prime factors become even"**.

Mathematically, this means using a huge matrix $M$ whose elements are the "even/odd (i.e., 0 or 1)" of the exponent of each prime, and a vector $x$ representing which relations to use,
and finding the solution vector $x$ (nullspace/kernel) such that:
**$M \cdot x \equiv 0 \pmod 2$**

We must solve a system of simultaneous equations for a matrix of an enormous size, millions of rows by millions of columns. With standard Gaussian elimination, the computational complexity would be $O(N^3)$, and the calculation wouldn't finish until the end of the universe.

Thus, the **"Block Wiedemann method"** is adopted in state-of-the-art implementations.
This is a type of Krylov subspace method that leverages the fact that the matrix $M$ is "extremely sparse (mostly 0s)" to derive a solution by iteratively performing matrix-vector multiplications.
Block Wiedemann is a Krylov-subspace method used for sparse GF(2) matrices and can be distributed across processes in some implementations. Parallel efficiency depends on the matrix and implementation.

---

## 7. Phase 5: Algebraic Square Root and Factor Extraction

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


Even exponents from a dependency do not by themselves ensure that the algebraic ideal is the square of an element. Extra constraints such as quadratic characters and a separate algebraic-square-root computation are needed. The code's V=1 and Y=1 are placeholders; it performs neither computation.

Let V be the rational square root. Since $f(m)\equiv0\pmod N$, evaluation $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ with $\alpha\mapsto m$ maps the algebraic square root to Y. Setting X=V gives $X^2\equiv Y^2\pmod N$. Try both $\gcd(X-Y,N)$ and $\gcd(X+Y,N)$; if both are trivial, use another dependency.

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## Conclusion

A real GNFS computation requires enough relations, filtering, linear algebra, and an algebraic square-root calculation. The code shown here does not implement those steps and therefore produces no factors. It is an educational skeleton; for practical factoring, see [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).


---
title: 'Conheça o General Number Field Sieve (GNFS) | Estrutura didática em C++'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Matemática", "Criptografia"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Introdução às etapas do GNFS por meio de uma estrutura didática em C++. Várias etapas centrais são placeholders; este código não fatora a entrada de exemplo nem quebra o RSA.'
---

# Conheça o GNFS: uma estrutura didática em C++

A segurança do [RSA](https://kenji.blog/pt/p/modern-cryptography-public-key-hash-signature/) depende em parte da dificuldade de fatorar o grande número composto usado como módulo público.

Em computadores clássicos, o GNFS é um dos principais algoritmos para fatorar inteiros grandes de uso geral. Ele trata da fatoração de inteiros e não é um algoritmo genérico de criptoanálise.

Este artigo apresenta as principais etapas do GNFS e um esqueleto didático em C++ com `boost::multiprecision`. Não é uma implementação funcional: a geração das bases de fatores foi omitida, o crivo retorna uma relação fictícia, a filtragem não faz nada, a álgebra linear retorna dados fictícios e a etapa de raiz quadrada usa valores provisórios. O código não fatora a entrada de exemplo nem quebra o RSA.

Leia o código como um esquema das etapas do GNFS, não como um programa de fatoração.

---

## 1. Visão geral do pipeline GNFS (estrutura didática)

O código abaixo esboça cinco etapas gerais do GNFS como classes C++. Os algoritmos que fazem o trabalho real foram omitidos; os comentários e as seções seguintes descrevem o que uma implementação de verdade precisa executar.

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

O código é apenas uma estrutura didática. A seguir, explicamos as etapas reais do GNFS e a matemática envolvida.

---

## 2. Objetivo Final do GNFS: $X^2 \equiv Y^2 \pmod N$

O objetivo da maioria dos algoritmos modernos de fatoração de grandes números, não apenas o GNFS, é encontrar um par não trivial $(X, Y)$ que satisfaça a seguinte congruência:

$$X^2 \equiv Y^2 \pmod N$$

Esta fórmula significa que "o resto de $X^2$ e $Y^2$ quando divididos por $N$ é o mesmo". Se reescrevermos isso, obtemos:
$X^2 - Y^2 \equiv 0 \pmod N$
Em outras palavras, $(X-Y)(X+Y)$ é um múltiplo de $N$.

Se $X \not\equiv \pm Y \pmod N$ (uma solução não trivial), então haverá um "divisor comum maior que 1 e menor que $N$" entre $(X-Y)$ e $N$.
Aqui, usando o algoritmo de [Euclides](https://kenji.blog/p/euclid/) para calcular **$\gcd(X-Y, N)$** , os fatores primos de $N$ podem ser encontrados muito facilmente.

No entanto, encontrar esses $X$ e $Y$ é como procurar uma agulha em um palheiro. Portanto, o GNFS tem uma abordagem genial: criar **dois mundos** - "o mundo dos inteiros reais" e "o mundo dos corpos algébricos dos polinômios" - e distribuir a computação.

---

## 3. Fase 1: Seleção Polinomial (Polynomial Selection)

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

A seleção de polinômios procura polinômios com uma raiz comum módulo $N$ e propriedades que facilitem encontrar relações suaves.
Para um número muito grande $N$, escolhemos um número inteiro $m$. Normalmente o escolhemos de modo que $m \approx N^{1/d}$ (no código, assumimos um polinômio de grau $d=6$).

Em seguida, o $N$ é expandido na base $m$, e esses coeficientes são usados para construir um polinômio $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Este polinômio $f(x)$ tem uma propriedade muito importante: **"Se substituirmos $x$ por $m$, o resultado será exatamente $N$ ($f(m) = N$)"** . Em outras palavras, $f(m) \equiv 0 \pmod N$.
O polinômio do lado racional é definido como $g(x) = x - m$.

Se $f$ for irredutível, uma raiz $\alpha$ define um corpo de números. O anel $\mathbb{Z}[\alpha]$ é uma ordem nesse corpo e pode não ser o anel completo dos inteiros. Enviar $\alpha$ para $m$ módulo $N$ conecta os lados algébrico e racional.

Sistemas de produção como o CADO-NFS usam algoritmos especializados de seleção de polinômios. A redução de reticulados pode fazer parte da busca, mas a expansão na base $m$ mostrada aqui não é um método de seleção de polinômios para produção.

---

## 4. Fase 2: Crivo de Reticulado $q$ Especial (Special-q Lattice Sieving)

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

Com os dois mundos prontos, o próximo passo é procurar "números lisos" (números compostos apenas por números primos pequenos) em ambos os mundos.
Geramos inúmeros pares de inteiros $(a, b)$ e calculamos os dois valores a seguir:

1. **Valor racional:** $a - bm$
2. **Norma algébrica:** $b^d f(a/b)$

O crivo coleta relações cujos valores são suaves em relação às bases de fatores escolhidas; algumas configurações permitem um pequeno número de fatores maiores.

Crivo linear e crivo de reticulados são duas formas de organizar a coleta de relações. O desempenho depende dos parâmetros e da implementação; a diferença não pode ser resumida como uma garantia de melhor ajuste ao cache.

Por isso, na vanguarda, utiliza-se a técnica **"Crivo de Reticulado $q$ Especial (Special-q Lattice Sieve)"**.
No crivo de reticulados special-$q$, a busca fica restrita a uma rede de pares $(a,b)$ cujo valor do lado escolhido é divisível por $q$. Isso estrutura o espaço de busca, mas não garante que os acessos à memória caibam em um cache específico.

---

## 5. Fase 3: Filtragem (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

A coleta de relações pode produzir um conjunto grande e redundante. A filtragem remove duplicatas e colunas singleton com as relações associadas, e combina relações para reduzir a matriz usada na álgebra linear.

Portanto, ocorre um processo de supercompressão de matriz chamado **Filtering (Filtragem)** .

1. **Expurgo de colunas singleton**
   Se uma coluna da base de fatores tiver uma entrada ímpar em apenas uma relação restante, essa relação não pode participar de uma dependência que torne par a paridade dessa coluna. Removê-la pode revelar outras colunas singleton, então o processo se repete.

2. **Combinação de relações**
   A eliminação estruturada combina relações para reduzir a dimensão da matriz e controlar o preenchimento. Combinações sem controle deixariam a matriz esparsa mais densa e mais cara de resolver.

Com essas otimizações, a gigantesca matriz esparsa é comprimida a um tamanho possível de calcular.

---

## 6. Fase 4: Álgebra Linear em GF(2) (Método Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

Finalmente, a essência do quebra-cabeça.
Multiplicamos as relações recolhidas buscando as **"combinações que tornam o expoente de todos os fatores primos par"** .

Em termos matemáticos, isso equivale a encontrar um vetor de solução $x$ (espaço nulo / kernel) onde, utilizando uma matriz gigante $M$ com elementos sendo o expoente de cada número primo no "par ou ímpar (ou seja, 0 ou 1)" e um vetor $x$ que diz quais relações usar, temos:
**$M \cdot x \equiv 0 \pmod 2$**

A matriz pode ter milhões de linhas e colunas. A eliminação de Gauss densa é impraticável nessa escala, por isso são usados métodos esparsos que aproveitam a estrutura da matriz.

Block Wiedemann é um método de subespaço de Krylov usado por algumas implementações, incluindo o CADO-NFS. Ele repete produtos de matriz esparsa por vetor e permite computação paralela ou distribuída. Outras implementações podem escolher métodos diferentes, como Block Lanczos.

---

## 7. Fase 5: raiz quadrada algébrica e extração de fatores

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

Pelo cálculo matricial na Fase 4, adquirimos o "conjunto de relações $S$ cujos expoentes de todos os fatores primos formam um expoente par quando multiplicados juntos".
Isto possibilita construir o "quadrado perfeito" em ambos os mundos: o lado racional e o lado algébrico.

No lado racional, o cálculo é uma simples multiplicação de números inteiros, por isso é simples calcular sua raiz quadrada $V$.
$$V^2 = \prod_{S} (a - bm)$$

**Porém, o real pesadelo encontra-se no "lado algébrico".** 
No mundo do corpo algébrico $\mathbb{Z}[\alpha]$, dado que a unicidade da fatoração em primos não é mantida, realizávamos cálculos usando ideais. A garantia dada pelo cálculo matricial era **"apenas que seria o quadrado de um ideal, e não garantia que seria o quadrado de um elemento ($\gamma^2$)"**.

Deste modo, surge uma imensa barreira provinda da teoria algébrica dos números, as chamadas "Obstrução do grupo de classes de ideais" e a "Obstrução do grupo das unidades".
No GNFS, usamos a mágica do **"Caracter Quadrático (Quadratic Characters)"** para quebrar essa parede.
Informações de caracteres ajudam a escolher dependências adequadas para a etapa de raiz quadrada, mas não garantem sucesso; pode ser necessário tentar várias dependências.

A raiz quadrada algébrica é uma etapa separada e não trivial, calculada com algoritmos especializados.

Em seguida, o homomorfismo que envia $\alpha$ para $m$ produz um valor módulo $N$. Junto com a raiz do lado racional, ele fornece uma candidata à congruência de quadrados.

**$$X^2 \equiv Y^2 \pmod N$$** 

A implementação calcula então $\gcd(X-Y,N)$. O resultado pode ser trivial, e nesse caso outra dependência é tentada. Fatorar um módulo RSA específico pode comprometer a chave correspondente, mas não significa que o RSA em geral foi quebrado. O código aqui não executa essas etapas.

---

## Conclusão

O GNFS combina teoria algébrica dos números com engenharia computacional de grande escala. Uma implementação de produção exige seleção de polinômios, crivagem em larga escala, filtragem, álgebra linear esparsa e algoritmos de raiz quadrada algébrica.

Esta estrutura didática ilustra as etapas e o fluxo de dados do GNFS, mas não é uma implementação de produção e não fatora a entrada de exemplo.


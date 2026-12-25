---
title: "GNFS explicado com um esqueleto didático em C++"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Matemática", "Criptografia"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "Visão geral das cinco etapas principais do GNFS. O código é um esqueleto didático que ilustra o fluxo e não realiza uma fatoração real."
---

# Cinco etapas do GNFS: um esqueleto didático em C++

Em uma [chave pública RSA](https://kenji.blog/pt/p/modern-cryptography-public-key-hash-signature/), o módulo $N=pq$ é o produto de dois números primos grandes. O General Number Field Sieve (GNFS) é um dos métodos clássicos conhecidos para fatorar inteiros grandes. A segurança do RSA depende da dificuldade prática de fatorar o módulo de uma chave com os recursos computacionais disponíveis.

Este artigo apresenta cinco etapas do GNFS e usa um esqueleto didático em C++ para explicar a função de cada uma.

---

Nota: o código abaixo não é um solucionador GNFS, mas um esqueleto didático que apresenta as etapas e o fluxo de dados. A geração da base de fatores, o crivo, a filtragem, o cálculo do núcleo e a raiz quadrada algébrica são omitidos ou usam dados fictícios; por isso, a entrada N não é fatorada. Para uma implementação completa, consulte [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).

## 1. Esqueleto didático em C++ para as cinco etapas do GNFS

O código abaixo associa cinco etapas conceituais do GNFS a classes C++. Ao contrário de uma implementação completa como o CADO-NFS, ele omite os cálculos centrais.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Usando inteiros de multiprecisão do Boost.Multiprecision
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
// Fase 1: Polynomial Selection (Seleção Polinomial - Algoritmo de Kleinjung)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Polinômio do lado algébrico f(x)
    std::vector<cpp_int> g; // Polinômio do lado racional g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Fase 1] Seleção Polinomial (Grau " << degree << ") iniciando..." << std::endl;
        // Expansão base-m simples (grau d)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // Aproximação simples de m (Aproximação sem usar as funções do Boost)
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
        std::cout << "\n[Fase 1] Concluída." << std::endl;
    }
};

// ============================================================================
// Fase 2: Lattice Sieving (Crivo de Reticulado)
// ============================================================================
// Nos últimos anos, em vez de Line Sieve (Crivo de Linha), o Special-q Lattice Sieving (Crivo de Reticulado q Especial)
// de Franke-Kleinjung e outros é o padrão de fato.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Fase 2] Gerando Bases de Fator (Limite Racional: " << rational_bound << ", Limite Algébrico: " << algebraic_bound << ")" << std::endl;
        // (Omitido) Na realidade, ele gera números primos e restringe usando o símbolo de Legendre etc.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Fase 2] Special-q Lattice Sieving ativo..." << std::endl;
        std::vector<Relation> relations;
        // Implementação simulada: O crivo de reticulado real varre centenas de GB de espaço de memória em unidades de bloco.
        // Mapeia o par (a, b) para a grade para cada primo especial q (a = i*q + j*...) e
        // Placeholder only; this example does not model cache behavior.

        // Adicionando uma relação simulada para fins de demonstração
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Fase 2] Encontradas " << relations.size() << " relações." << std::endl;
        return relations;
    }
};

// ============================================================================
// Fase 3: Filtering (Expurgo de Singularidades e Fusão de Cliques)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Fase 3] Filtrando Relações..." << std::endl;
        // 1. Singleton removal (Remoção de relações com números primos que aparecem apenas uma vez)
        // Combining shared-factor relations can reduce matrix weight; details are omitted.
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Fase 3] Tamanho da matriz reduzido idealmente." << std::endl;
    }
};

// ============================================================================
// Fase 4: Linear Algebra over GF(2) (Método Block Wiedemann)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // Em ambientes de supercomputadores recentes, o Método Block Wiedemann (Implementação de Coppersmith)
    // é usado como a tecnologia mais avançada porque é mais adequado para computação distribuída
    // do que o Método Block Lanczos.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Fase 4] Algoritmo de Block Wiedemann sobre GF(2) iniciando..." << std::endl;
        // Repete a operação de produto da matriz esparsa e vetor,
        // e encontra vários vetores de solução (kernel) em que M * x = 0 mod 2.

        std::vector<std::vector<int>> dependencies; // Lista de dependências
        // Dados simulados
        dependencies.push_back({0});

        std::cout << "[Fase 4] Encontradas " << dependencies.size() << " dependências lineares (quadrados perfeitos)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Fase 5: Algebraic Square Root (Raiz Quadrada Algébrica)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Fase 5] Computação da Raiz Quadrada Algébrica..." << std::endl;

        // 1. Cálculo da raiz quadrada V no lado racional (Operação de inteiro simples)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. Cálculo da raiz quadrada gamma no lado algébrico (Método de Montgomery, etc.)
        // Obtém o elemento gamma do enorme corpo algébrico O_K e o mapeia para o mundo real com o homomorfismo phi
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // Pressupõe que sequências de Caracteres Quadráticos (Quadratic Characters)
        // foram adicionadas nas Fases 2 e 4 para evitar a obstrução (Obstruction) do grupo de classes de ideais e o grupo de unidades.

        std::cout << "          -> Mapa de homomorfismo phi aplicado." << std::endl;
        std::cout << "[Fase 5] Calculando GCD(V - Y, N)..." << std::endl;

        cpp_int factor = gcd(V - Y, N);

        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);

        if (factor > 1 && factor < N) {
            std::cout << "\n================================================================" << std::endl;
            std::cout << "[SUCESSO] Fator não trivial encontrado: " << factor << std::endl;
            std::cout << "          Outro fator: " << N / factor << std::endl;
            std::cout << "================================================================" << std::endl;
        } else {
            std::cout << "[FALHA] Solução trivial. Tentando próxima dependência..." << std::endl;
        }
    }
};

// ============================================================================
// Main Execution Pipeline (Pipeline de Execução Principal)
// ============================================================================
int main() {
    std::cout << "================================================================" << std::endl;
    std::cout << "  [GNFS Educational Skeleton] Motor do General Number Field Sieve (Boost C++)   " << std::endl;
    std::cout << "================================================================" << std::endl;

    // Illustrative input only; not a named RSA challenge or degree rule.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");

    // Illustrative degree only; real selection depends on the input and tuning.
    int degree = 6;

    // Inicializando pipelines
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. Seleção Polinomial
    poly_select.select(N);

    // 2. Processamento do Sieve (Crivo)
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. Filtragem (Compressão de Matriz)
    filter.reduce_matrix(relations);

    // 4. Álgebra Linear (Busca de espaço nulo (Nullspace) em GF(2))
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. Cálculo da Raiz Quadrada Algébrica e GCD
    for (const auto& dep : dependencies) {
        sqrt_step.compute_and_factor(relations, dep, N);
    }

    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = end_time - start_time;
    std::cout << "\n[Sistema] Pipeline GNFS Avançado concluído em " << elapsed.count() << " segundos." << std::endl;

    return 0;
}
```

---

## 2. Objetivo Final do GNFS: $X^2 \equiv Y^2 \pmod N$

Na etapa final do GNFS, constrói-se um par de raízes que satisfaz $X^2\equiv Y^2\pmod N$ e usam-se MDCs para buscar um fator.

$$X^2 \equiv Y^2 \pmod N$$

Esta congruência implica $N\mid(X-Y)(X+Y)$. Se $N$ é o produto de dois primos ímpares e um par de raízes satisfaz $X\not\equiv\pm Y\pmod N$, pelo menos um entre $\gcd(X-Y,N)$ e $\gcd(X+Y,N)$ fornece um fator próprio. Um dos MDCs pode ser trivial; por isso, ambos são testados.

A parte difícil do GNFS é construir esse par. O código do artigo não implementa esse cálculo nem produz fatores.

---

## 3. Fase 1: Seleção Polinomial (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // Cálculo de m = N^(1/d) e expansão base-m
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

O primeiro passo do GNFS é criar os "polinômios mágicos" para fazer a ponte entre os dois mundos.
Para um número muito grande $N$, escolhemos um número inteiro $m$. Normalmente o escolhemos de modo que $m \approx N^{1/d}$ (no código, assumimos um polinômio de grau $d=6$).

Em seguida, o $N$ é expandido na base $m$, e esses coeficientes são usados para construir um polinômio $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Este polinômio $f(x)$ tem uma propriedade muito importante: **"Se substituirmos $x$ por $m$, o resultado será exatamente $N$ ($f(m) = N$)"** . Em outras palavras, $f(m) \equiv 0 \pmod N$.
O polinômio do lado racional é definido como $g(x) = x - m$.
Esta expansão na base $m$ satisfaz $f(m)=N$, mas não garante que $f(x)$ seja irredutível. O GNFS prático verifica a irredutibilidade e outras propriedades do polinômio durante a seleção e otimização.

Com isso, "o mundo do corpo algébrico $\mathbb{Z}[\alpha]$" governado pela raiz $\alpha$ de $f(x)=0$, e "o mundo dos números racionais (inteiros) $\mathbb{Z}$" estão fortemente ligados pelo "mapa de homomorfismo de anel" $x \to m$.

A seleção equilibra tamanho dos coeficientes, raízes e expectativa de valores suaves. Há métodos Kleinjung e otimizações LLL; o tempo depende da entrada e dos parâmetros, não sendo sempre de meses.

---

## 4. Fase 2: Crivo de Reticulado $q$ Especial (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // Mapeia os pares (a, b) para reticulados baseados em cada número primo especial q
// Marcador para enumerar candidatos sob congruências special-q.
        // ...
    }
};
```

Com os dois mundos prontos, o próximo passo é procurar "números lisos" (números compostos apenas por números primos pequenos) em ambos os mundos.
Geramos inúmeros pares de inteiros $(a, b)$ e calculamos os dois valores a seguir:

1. **Valor racional:** $a - bm$
2. **Norma algébrica:** $b^d f(a/b)$

O objetivo do GNFS é coletar de dezenas a centenas de milhões desses **"pares (Relação) em que os valores dos lados racional e algébrico podem ser completamente decompostos em fatores primos pequenos"** .

No GNFS inicial, era usado o "Line Sieve" (Crivo de Linha), no qual $(a, b)$ são alinhados em um plano $xy$ e sequencialmente divididos por números primos da borda. Mas esse método apresentava a fraqueza de ser muito lento por acessar memórias espalhadas causando muitos erros de cache.

Por isso, na vanguarda, utiliza-se a técnica **"Crivo de Reticulado $q$ Especial (Special-q Lattice Sieve)"**.
A condição especial-$q$ restringe os candidatos a um reticulado; ela não garante adequação ao cache nem um passo fixo de acesso à memória.
Graças a essa introdução do Crivo de Reticulado, a velocidade de computação do GNFS aumentou drasticamente.

---

## 5. Fase 3: Filtragem (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

Após coletar as relações, o filtering prepara os dados para a álgebra linear.

1. **Remoção de singletons**: Se um primo ou ideal primo aparece em uma única relação, ela não pode participar de uma dependência que torne o expoente par; removê-la pode desencadear outras remoções.

2. **Combinação de cliques**: Relações com fatores compartilhados são combinadas para reduzir linhas ou o peso da matriz, não para torná-la densa. O filtering real inclui outras etapas estruturadas.

---

## 6. Fase 4: Álgebra Linear em GF(2) (Método Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Repete a operação de produto da matriz esparsa e vetor,
        // e encontra vários vetores de solução (kernel) em que M * x = 0 mod 2.
    }
};
```

Finalmente, a essência do quebra-cabeça.
Multiplicamos as relações recolhidas buscando as **"combinações que tornam o expoente de todos os fatores primos par"** .

Em termos matemáticos, isso equivale a encontrar um vetor de solução $x$ (espaço nulo / kernel) onde, utilizando uma matriz gigante $M$ com elementos sendo o expoente de cada número primo no "par ou ímpar (ou seja, 0 ou 1)" e um vetor $x$ que diz quais relações usar, temos:
**$M \cdot x \equiv 0 \pmod 2$**

É necessário resolver equações simultâneas de uma matriz de milhões de linhas por milhões de colunas. O uso tradicional do método de eliminação de Gauss levaria $O(N^3)$ em tempo de cálculo e não acabaria antes do fim do universo.

Por esse motivo, as implementações de ponta utilizam o **"Método de Block Wiedemann"**.
Esse método aproveita que a matriz $M$ é "extremamente esparsa (quase totalmente zeros)" para obter a solução multiplicando iterativamente matrizes por vetores. É um tipo de método do subespaço de Krylov.
Diferente do antigo Block Lanczos, o método Block Wiedemann pode particionar totalmente o processo computacional entre vários clusters, tornando seu uso extremamente valioso em clusters modernos e em sistemas paralelos de computação distribuída (cloud e supercomputadores).

---

## 7. Fase 5: Raiz quadrada algébrica e extração de fatores

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 1. Cálculo da raiz quadrada V no lado racional
        cpp_int V = 1;

        // 2. Cálculo da raiz quadrada gamma no lado algébrico
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

Expoentes pares de uma dependência não garantem que o ideal algébrico seja o quadrado de um elemento. São necessárias condições como caracteres quadráticos e uma etapa separada de raiz algébrica. V=1 e Y=1 no código são marcadores; esse cálculo não é feito.

Seja V a raiz racional. Como $f(m)\equiv0\pmod N$, a avaliação $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ com $\alpha\mapsto m$ leva a raiz algébrica a Y. Com X=V, temos $X^2\equiv Y^2\pmod N$. Testam-se $\gcd(X-Y,N)$ e $\gcd(X+Y,N)$; se ambos forem triviais, usa-se outra dependência.

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## Conclusão

Um cálculo real de GNFS exige reunir relações suficientes, filtrá-las, resolver a álgebra linear e calcular uma raiz quadrada algébrica. O código apresentado não implementa essas etapas e, portanto, não encontra fatores. É um esqueleto didático; para fatoração prática, consulte [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).


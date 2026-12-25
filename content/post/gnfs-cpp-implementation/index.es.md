---








title: "GNFS explicado con un esqueleto educativo en C++"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Matemáticas", "Criptografía"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "Descripción general de las cinco etapas principales del GNFS. El código es un esqueleto didáctico que ilustra el flujo y no realiza una factorización real."
---









# Cinco etapas del GNFS: un esqueleto educativo en C++

En una [clave pública RSA](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/), el módulo $N=pq$ es el producto de dos primos grandes. La criba general de cuerpos de números (GNFS) es uno de los métodos clásicos conocidos para factorizar enteros grandes. La seguridad de RSA depende de la dificultad práctica de factorizar el módulo de una clave con los recursos informáticos disponibles.

Este artículo presenta cinco etapas del GNFS y usa un esqueleto educativo en C++ para explicar su función.

---

Nota: el código siguiente no es un solucionador GNFS; es un esqueleto educativo que muestra las etapas y el flujo de datos. La generación de la base de factores, el cribado, el filtrado, el cálculo del núcleo y la raíz cuadrada algebraica se omiten o usan datos ficticios, por lo que no factoriza la entrada N. Para una implementación completa, consulte [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).

## 1. Esqueleto educativo en C++ para las cinco etapas del GNFS

El código siguiente relaciona cinco etapas conceptuales del GNFS con clases de C++. A diferencia de una implementación completa como CADO-NFS, omite los cálculos centrales.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Usando enteros de precisión múltiple de Boost.Multiprecision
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
// Fase 1: Selección Polinomial (Algoritmo de Kleinjung)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Polinomio lado algebraico f(x)
    std::vector<cpp_int> g; // Polinomio lado racional g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Fase 1] Polynomial Selection (Grado " << degree << ") iniciando..." << std::endl;
        // Expansión simple en base m (grado d)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // Aproximación simple de m (sin usar funciones de Boost)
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
        std::cout << "\n[Fase 1] Completo." << std::endl;
    }
};

// ============================================================================
// Fase 2: Lattice Sieving (Criba de Retículos)
// ============================================================================
// En el GNFS moderno, el estándar de facto no es Line Sieve (Criba Lineal), sino
// la Criba de Retículos q-Especial (Special-q Lattice Sieving) de Franke-Kleinjung y otros.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Fase 2] Generando Factor Bases (Límite Racional: " << rational_bound << ", Límite Algebraico: " << algebraic_bound << ")" << std::endl;
        // (Omitido) En realidad realiza generación de primos y filtrado con el símbolo de Legendre, etc.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Fase 2] Special-q Lattice Sieving activo..." << std::endl;
        std::vector<Relation> relations;
        // Implementación Mock: La criba de retículos real escanea cientos de GB de espacio de memoria en bloques,
        // mapea pares (a, b) a retículos para cada primo especial q (a = i*q + j*...),
        // y ejecuta un sieving (criba) maximizando la eficiencia de la caché al extremo.

        // Añadiendo una relación dummy para la demo
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Fase 2] Encontradas " << relations.size() << " relaciones." << std::endl;
        return relations;
    }
};

// ============================================================================
// Fase 3: Filtering (Purga de singletons y mezcla de cliques)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Fase 3] Filtrando Relaciones..." << std::endl;
        // 1. Eliminación de Singletons (eliminación de relaciones con primos que aparecen solo 1 vez)
        // 2. Fusión de Cliques (combinación de relaciones para hacer densa una matriz dispersa)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Fase 3] Tamaño de la matriz reducido óptimamente." << std::endl;
    }
};

// ============================================================================
// Fase 4: Álgebra Lineal sobre GF(2) (Método Block Wiedemann)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // En los entornos de supercomputadoras recientes, se utiliza como vanguardia el método Block Wiedemann
    // (implementación de Coppersmith) que es más adecuado para computación distribuida que el método Block Lanczos.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Fase 4] Algoritmo Block Wiedemann sobre GF(2) iniciando..." << std::endl;
        // Repite la operación de producto de matrices dispersas y vectores,
        // y encuentra múltiples vectores solución (kernels) donde M * x = 0 mod 2.

        std::vector<std::vector<int>> dependencies; // Lista de dependencias
        // Datos dummy
        dependencies.push_back({0});

        std::cout << "[Fase 4] Encontradas " << dependencies.size() << " dependencias lineales (cuadrados perfectos)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Fase 5: Raíz Cuadrada Algebraica (Algebraic Square Root)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Fase 5] Computación de Raíz Cuadrada Algebraica..." << std::endl;

        // 1. Cálculo de la raíz cuadrada racional V (operación de enteros simple)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. Cálculo de la raíz cuadrada algebraica gamma (Método de Montgomery, etc.)
        // Encuentra el elemento gamma del cuerpo algebraico gigante O_K, y lo mapea al mundo real con el homomorfismo phi
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // Asumiendo que se añadieron columnas de Caracteres Cuadráticos (Quadratic Characters) en la Fase 2 y 4
        // para evitar la obstrucción del grupo de clases de ideales y el grupo de unidades.

        std::cout << "          -> Mapa de homomorfismo phi aplicado." << std::endl;
        std::cout << "[Fase 5] Calculando GCD(V - Y, N)..." << std::endl;

        cpp_int factor = gcd(V - Y, N);

        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);

        if (factor > 1 && factor < N) {
            std::cout << "\n================================================================" << std::endl;
            std::cout << "[ÉXITO] Factor no trivial encontrado: " << factor << std::endl;
            std::cout << "          Otro factor: " << N / factor << std::endl;
            std::cout << "================================================================" << std::endl;
        } else {
            std::cout << "[FALLO] Solución trivial. Probando la siguiente dependencia..." << std::endl;
        }
    }
};

// ============================================================================
// Pipeline de Ejecución Principal
// ============================================================================
int main() {
    std::cout << "================================================================" << std::endl;
    std::cout << "  [GNFS Educational Skeleton] Motor General Number Field Sieve (Boost C++)      " << std::endl;
    std::cout << "================================================================" << std::endl;

    // Illustrative input only; not a named RSA challenge or degree rule.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");

    // Illustrative degree only; real selection depends on the input and tuning.
    int degree = 6;

    // Inicialización del pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. Selección Polinomial
    poly_select.select(N);

    // 2. Proceso de Criba (Sieving)
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. Filtrado (Compresión de matriz)
    filter.reduce_matrix(relations);

    // 4. Álgebra Lineal (Búsqueda del espacio nulo sobre GF(2))
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. Cálculo de Raíz Cuadrada Algebraica y GCD
    for (const auto& dep : dependencies) {
        sqrt_step.compute_and_factor(relations, dep, N);
    }

    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = end_time - start_time;
    std::cout << "\n[Sistema] Pipeline GNFS Educational Skeleton completado en " << elapsed.count() << " segundos." << std::endl;

    return 0;
}
```

---

## 2. El objetivo final de GNFS: $X^2 \equiv Y^2 \pmod N$

En la etapa final de GNFS se construye un par de raíces que cumple $X^2\equiv Y^2\pmod N$ y se buscan factores mediante MCD.

$$X^2 \equiv Y^2 \pmod N$$

Esta congruencia implica $N\mid(X-Y)(X+Y)$. Si $N$ es el producto de dos primos impares y se obtiene un par de raíces con $X\not\equiv\pm Y\pmod N$, al menos uno de $\gcd(X-Y,N)$ y $\gcd(X+Y,N)$ da un factor propio. Un solo MCD puede ser trivial; por eso se prueban ambos.

La parte difícil del GNFS es construir ese par. El código del artículo no implementa ese cálculo ni produce factores.

---

## 3. Fase 1: Selección Polinomial (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // Cálculo de m = N^(1/d) y expansión en base m
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

El primer paso de GNFS es crear un "polinomio mágico" que sirva de puente entre los dos mundos.
Para un número gigante $N$, elegimos un entero $m$. Usualmente se elige de tal manera que $m \approx N^{1/d}$ (el código asume un polinomio de grado $d=6$).

Luego, expandimos $N$ en base $m$ y usamos esos coeficientes para construir el polinomio $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Este polinomio $f(x)$ tiene una propiedad extremadamente importante: **"al sustituir la variable $x$ con $m$, resulta ser exactamente $N$ ($f(m) = N$)"**. En otras palabras, $f(m) \equiv 0 \pmod N$.
El polinomio en el lado racional se define como $g(x) = x - m$.
Esta expansión en base $m$ cumple $f(m)=N$, pero no garantiza que $f(x)$ sea irreducible. GNFS práctico verifica la irreducibilidad y otras propiedades del polinomio durante su selección y optimización.

Con esto, el **"mundo del cuerpo algebraico $\mathbb{Z}[\alpha]$"** dominado por la raíz $\alpha$ de $f(x)=0$ y el **"mundo normal de los racionales (enteros) $\mathbb{Z}$"** quedan firmemente conectados por un "homomorfismo de anillos" (Homomorphism) de $x \to m$.

La selección polinómica equilibra coeficientes, raíces y la expectativa de valores lisos posteriores. Hay métodos de Kleinjung y optimizaciones LLL; el tiempo depende de entrada y parámetros, no se puede generalizar a meses.

---

## 4. Fase 2: Criba de Retículos q-Especial (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // mapea pares (a, b) a retículos para cada primo especial q,
        // y ejecuta un sieving (criba) maximizando la eficiencia de la caché al extremo.
        // ...
    }
};
```

Una vez preparados ambos mundos, el siguiente paso es buscar "números lisos" (números formados solo por factores primos pequeños) en ambos mundos.
Generamos infinitos pares de enteros $(a, b)$ y calculamos los siguientes dos valores:

1. **Valor racional**: $a - bm$
2. **Norma algebraica**: $b^d f(a/b)$

La explicación básica usa relaciones cuyos valores son lisos sobre las bases de factores elegidas. Las implementaciones prácticas también pueden aceptar relaciones parciales con uno o más cofactores primos grandes y combinarlas después. La cantidad necesaria depende de la entrada y los parámetros.

En los primeros GNFS, se utilizaba una "Criba Lineal (Line Sieve)" que alineaba $(a, b)$ en el plano $xy$ y dividía por primos desde un extremo. Sin embargo, esto causaba muchas fallas de caché al acceder a la memoria en todas partes, y tenía la debilidad de ser muy lento.

Por lo tanto, el código de vanguardia actual utiliza un método llamado **"Criba de Retículos q-Especial (Special-q Lattice Sieve)"**.
La condición especial-$q$ limita los candidatos a un retículo; no garantiza el ajuste a la caché ni un paso fijo de acceso a memoria.
Gracias a la introducción de esta criba de retículos, la velocidad de cálculo de GNFS ha mejorado drásticamente.

---

## 5. Fase 3: Filtrado (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

Tras recopilar relaciones, el filtrado prepara los datos para el álgebra lineal.

1. **Eliminación de elementos únicos**: Si un primo o ideal primo aparece en una sola relación, esta no puede participar en una dependencia que haga par el exponente; eliminarla puede desencadenar más eliminaciones.

2. **Combinación de cliques**: Se combinan relaciones con factores compartidos para reducir filas o el peso de la matriz, no para densificarla. El filtrado real incluye otros pasos estructurados.

---

## 6. Fase 4: Álgebra Lineal sobre GF(2) (Método Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Repite la operación de producto de matrices dispersas y vectores,
        // y encuentra múltiples vectores solución (kernels) donde M * x = 0 mod 2.
    }
};
```

Por fin, el núcleo del rompecabezas.
Multiplicamos las relaciones recolectadas para buscar **"combinaciones donde los exponentes de los factores primos sean todos números pares"**.

Matemáticamente, esto no es más que encontrar un vector solución $x$ (espacio nulo/kernel) usando una matriz gigante $M$ cuyos elementos son "par/impar (es decir, 0 o 1)" de los exponentes de cada primo y un vector $x$ que indica qué relaciones utilizar:
**$M \cdot x \equiv 0 \pmod 2$**

Tenemos que resolver un sistema de ecuaciones de una matriz de tamaño absurdo de millones de filas × millones de columnas. Con el método normal de eliminación de Gauss, la complejidad sería $O(N^3)$, y el cálculo no terminaría hasta el final del universo.

Por lo tanto, la implementación más avanzada utiliza el **"Método Block Wiedemann (Bloque Wiedemann)"**.
Este es un tipo de método del subespacio de Krylov que aprovecha el hecho de que la matriz $M$ es "extremadamente dispersa (casi toda ceros)" y deriva la solución iterando la multiplicación de matriz y vector.
A diferencia del antiguo método Block Lanczos, el método Block Wiedemann puede dividir completamente el proceso de cálculo en múltiples grupos, por lo que ejerce un poder abrumador en la computación en nube distribuida moderna y en la computación paralela en supercomputadoras.

---

## 7. Fase 5: Raíz cuadrada algebraica y extracción de factores

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // Placeholder: actual square-root computations are omitted.
        cpp_int V = 1;

        // Placeholder: actual square-root computations are omitted.
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

Los exponentes pares de una dependencia no garantizan que el ideal algebraico sea el cuadrado de un elemento. Se necesitan restricciones como caracteres cuadráticos y un cálculo separado de la raíz algebraica. En el código, V=1 e Y=1 son marcadores; no se realiza ese cálculo.

Sea V la raíz racional. Como $f(m)\equiv0\pmod N$, la evaluación $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ con $\alpha\mapsto m$ lleva la raíz algebraica a Y. Al fijar X=V, se cumple $X^2\equiv Y^2\pmod N$. Se prueban $\gcd(X-Y,N)$ y $\gcd(X+Y,N)$; si ambos son triviales, se usa otra dependencia.

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## Conclusión

Una ejecución real de GNFS requiere reunir suficientes relaciones, filtrarlas, resolver el sistema lineal y calcular una raíz cuadrada algebraica. El código mostrado no implementa esos pasos y, por tanto, no obtiene factores. Es un esqueleto educativo; para factorizar en la práctica, consulte [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).


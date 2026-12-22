---
title: 'Las fases principales del GNFS | Un esqueleto didáctico en C++'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Matemáticas", "Criptografía"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Introducción a las fases principales del General Number Field Sieve (GNFS) con un esqueleto didáctico en C++. Varias fases son marcadores; el código no factoriza la entrada de ejemplo ni rompe RSA.'
---









# Las fases principales del General Number Field Sieve (GNFS): esqueleto didáctico en C++

La seguridad de RSA depende en parte de la dificultad de factorizar su módulo público, un número compuesto grande. El General Number Field Sieve (GNFS) es un algoritmo clásico destacado para factorizar enteros grandes de forma general. Sin embargo, no es un algoritmo general de criptoanálisis.

Este artículo presenta las fases principales del GNFS y muestra un esqueleto didáctico en C++ con `boost::multiprecision`. El código no es una implementación de GNFS: omite la generación de bases de factores, devuelve una relación inventada en el cribado, no hace nada en el filtrado, devuelve datos ficticios en el álgebra lineal y usa valores de relleno para las raíces. No factoriza el número de ejemplo.

Lee el código como una guía de la estructura de una tubería GNFS, no como un programa de factorización.

---

## 1. Esquema de la tubería GNFS (código didáctico)

El siguiente código esquematiza cinco fases generales del GNFS mediante clases de C++. Omite o sustituye con marcadores los algoritmos que realizan el trabajo; no factoriza ningún número.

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
// [Esqueleto didáctico GNFS] Ejemplo de fases; no es una implementación de factorización.
// Los algoritmos centrales del GNFS se omiten o se sustituyen por marcadores.
// ============================================================================

struct Relation {
    int64_t a;
    int64_t b;
    std::vector<uint32_t> rational_primes;
    std::vector<uint32_t> algebraic_primes;
};

// ============================================================================
// Fase 1: Construcción ilustrativa con base m (no es selección de producción)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Polinomio lado algebraico f(x)
    std::vector<cpp_int> g; // Polinomio lado racional g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

    // Expansión simple en base m; la selección para producción requiere mucho más.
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
// El cribado de retículos special-q es un método usado para recolectar relaciones GNFS.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Fase 2] Generación de bases de factores omitida (límites: " << rational_bound << ", " << algebraic_bound << ")" << std::endl;
        // Marcador: no genera ni filtra elementos de las bases de factores.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Fase 2] Se omite el cribado special-q; se devuelve una relación ficticia..." << std::endl;
        std::vector<Relation> relations;
        // Marcador: aquí no se realiza el cribado ni se validan relaciones.
        Relation r; r.a = 17; r.b = 3; 
        r.rational_primes = {2, 5}; 
        r.algebraic_primes = {3, 7};
        relations.push_back(r);
        
        std::cout << "[Fase 2] Se devuelve una relación ficticia: " << relations.size() << " relación ficticia." << std::endl;
        return relations;
    }
};

// ============================================================================
// Fase 3: Filtering (purga de singletons y combinación estructurada)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Fase 3] Filtrando Relaciones..." << std::endl;
        // Marcador: no elimina singletons ni combina relaciones.
        std::cout << "[Fase 3] Marcador de filtrado; la matriz no cambia." << std::endl;
    }
};

// ============================================================================
// Fase 4: Álgebra Lineal sobre GF(2) (Método Block Wiedemann)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // Block Wiedemann es uno de los métodos de álgebra lineal dispersa usados en GNFS.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Fase 4] Algoritmo Block Wiedemann sobre GF(2) iniciando..." << std::endl;
        // Marcador: no construye la matriz ni calcula su núcleo.
        
        std::vector<std::vector<int>> dependencies; // Lista de dependencias
        // Datos dummy
        dependencies.push_back({0}); 
        
        std::cout << "[Fase 4] Se devuelve una entrada ficticia: " << dependencies.size() << " entrada ficticia." << std::endl;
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
        
        // Valores ficticios: no se calcula ninguna de las raíces.
        // 1. Raíz cuadrada racional V
        cpp_int V = 1; 
        // V = sqrt( prod(a - bm) ) mod N
        
        // 2. Raíz cuadrada algebraica gamma
        // Marcador: no se calcula la raíz ni se aplica el homomorfismo.
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        std::cout << "          -> Valores ficticios; no se aplicó el homomorfismo." << std::endl;
        std::cout << "[Fase 5] Paso GCD ficticio (con raíces de relleno)..." << std::endl;
        
        cpp_int factor = gcd(V - Y, N); // GCD(X-Y, N)
        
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
    std::cout << "  [Esqueleto didáctico GNFS] (Boost C++)                        " << std::endl;
    std::cout << "================================================================" << std::endl;
    
    // Número compuesto de ejemplo N; este esqueleto no intenta factorizarlo.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");
    
    // Grado del polinomio (para más de 130 dígitos usualmente se selecciona grado 5 a 6)
    int degree = 6; 
    
    // Inicialización del pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Valores de relleno, no parámetros GNFS ajustados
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
    std::cout << "\n[Sistema] Esqueleto didáctico terminado en " << elapsed.count() << " segundos; no se factorizó ningún número." << std::endl;
    
    return 0;
}
```

Las secciones siguientes resumen las fases del GNFS real y su función matemática. El código anterior no implementa esos cálculos.

---

## 2. El objetivo final de GNFS: $X^2 \equiv Y^2 \pmod N$

El GNFS busca obtener una congruencia de cuadrados módulo un número compuesto $N$:

$$X^2 \equiv Y^2 \pmod N$$

Esta fórmula significa que "los restos al dividir $X^2$ y $Y^2$ por $N$ son iguales". Reorganizando esto:
$X^2 - Y^2 \equiv 0 \pmod N$
En otras palabras, $(X-Y)(X+Y)$ es un múltiplo de $N$.

Si $X^2\equiv Y^2\pmod N$ y $X\not\equiv\pm Y\pmod N$, entonces $\gcd(X-Y,N)$ es un factor propio y no trivial de $N$. El algoritmo de Euclides calcula este máximo común divisor. Un candidato puede dar un MCD trivial; en ese caso, las implementaciones prueban otras dependencias.

El GNFS reúne relaciones en un lado racional y otro de cuerpo numérico algebraico, y las combina para que los exponentes de los ideales primos tengan paridad par. Una dependencia adecuada produce la congruencia anterior. Este procedimiento es propio del GNFS; otros algoritmos de factorización usan métodos diferentes.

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

La selección polinomial elige polinomios con una raíz común módulo $N$ y propiedades favorables para encontrar relaciones lisas. Este ejemplo toma un entero $m$ cercano a $N^{1/d}$, construye $f$ a partir de la expansión de $N$ en base $m$ y define $g(x)=x-m$. Es una ilustración sencilla, no un método de selección para GNFS de producción.

Luego, expandimos $N$ en base $m$ y usamos esos coeficientes para construir el polinomio $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

En esta construcción, $f(m)=N$ y $g(m)=0$, así que ambos polinomios tienen la raíz $m$ módulo $N$. La selección para un GNFS real también requiere propiedades como la irreducibilidad y optimiza el tamaño de los coeficientes y las propiedades de las raíces. Este código no realiza esas comprobaciones ni optimizaciones.

Si $f$ es irreducible, una raíz $\alpha$ define un cuerpo numérico. $\mathbb{Z}[\alpha]$ es un orden de ese cuerpo y no tiene por qué ser su anillo completo de enteros. La aplicación $\alpha\mapsto m$ módulo $N$ conecta el lado algebraico con el racional.

Los sistemas de producción, como CADO-NFS, usan algoritmos especializados de selección polinomial. La reducción de retículos puede formar parte de la búsqueda, pero la construcción en base $m$ mostrada aquí no selecciona polinomios adecuados para una factorización de producción.

---

## 4. Fase 2: Criba de Retículos q-Especial (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // Un cribado real special-q explora un subretículo de pares (a, b).
        // ...
    }
};
```

El siguiente paso busca valores lisos respecto de las bases de factores en los lados racional y algebraico. Un método de producción también puede admitir un número reducido de factores primos grandes. Para pares enteros $(a,b)$ calcula:

1. **Valor racional**: $a - bm$
2. **Norma algebraica**: $b^d f(a/b)$

El cribado reúne relaciones cuyos valores en ambos lados son lisos respecto de las cotas elegidas para las bases de factores.

El cribado lineal y el de retículos son dos formas de organizar la recolección de relaciones. Su rendimiento relativo depende de los parámetros y la implementación; no se explica simplemente por el ajuste a la caché.

En el cribado de retículos special-$q$, se fija un primo $q$ y la búsqueda se limita a un retículo de pares $(a,b)$ cuyo valor en el lado elegido es divisible por $q$. Esto reduce y estructura el espacio de búsqueda, pero no garantiza que los accesos a memoria quepan en una caché concreta de CPU.

---

## 5. Fase 3: Filtrado (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Eliminar columnas singleton y las relaciones que dependen de ellas.
        // 2. Combinar relaciones de forma estructurada y controlar el fill-in.
    }
};
```

La recolección de relaciones puede producir muchos datos redundantes. En **Filtering (filtrado)** se eliminan duplicados y columnas singleton junto con las relaciones que dependen de ellas; también se combinan relaciones para reducir la matriz que usará el álgebra lineal.

1. **Purga de singletons**
   Si una columna de la base de factores tiene una entrada impar en una sola relación restante, esa relación no puede formar parte de una dependencia que anule la paridad de esa columna. Al eliminarla pueden aparecer otras columnas singleton, por lo que se repite el proceso.

2. **Combinación**
   La eliminación estructurada combina relaciones para reducir las dimensiones de la matriz. Controla el fill-in para evitar que la matriz dispersa se vuelva demasiado densa y costosa.

El filtrado prepara una matriz dispersa más pequeña para el álgebra lineal.

---

## 6. Fase 4: Álgebra Lineal sobre GF(2) (Método Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Marcador: no construye la matriz ni calcula su núcleo.
    }
};
```

Por fin, el núcleo del rompecabezas.
Multiplicamos las relaciones recolectadas para buscar **"combinaciones donde los exponentes de los factores primos sean todos números pares"**.

Matemáticamente, esto no es más que encontrar un vector solución $x$ (espacio nulo/kernel) usando una matriz gigante $M$ cuyos elementos son "par/impar (es decir, 0 o 1)" de los exponentes de cada primo y un vector $x$ que indica qué relaciones utilizar:
**$M \cdot x \equiv 0 \pmod 2$**

La matriz puede tener millones de filas y columnas. La eliminación gaussiana densa no es práctica a esta escala; se usan métodos dispersos como Lanczos o Wiedemann para aprovechar la estructura de la matriz.

Block Wiedemann es un método de subespacios de Krylov usado por implementaciones como CADO-NFS. Repite productos de una matriz dispersa por vectores y admite cómputo paralelo y distribuido. Otras implementaciones pueden usar Block Lanczos u otros métodos.

---

## 7. Fase 5: Raíz cuadrada algebraica y extracción de factores

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // Valores ficticios: no se calcula ninguna de las raíces.
        // 1. Raíz cuadrada racional V
        cpp_int V = 1; 
        
        // 2. Cálculo de la raíz cuadrada algebraica gamma
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N); // GCD(X-Y, N)
    }
};
```

La dependencia de la Fase 4 hace pares los exponentes del lado racional (incluido el signo) y también los exponentes de los ideales primos algebraicos. Por eso, el producto racional es un cuadrado entero.

$$V^2 = \prod_{i\in S} (a_i - b_i m)$$

En el lado algebraico, que el producto de ideales sea un cuadrado no demuestra automáticamente que el producto sea el cuadrado de un elemento del cuerpo. También hay que tratar las condiciones del grupo de clases de ideales y de las unidades. Las implementaciones añaden información de caracteres para seleccionar dependencias adecuadas para el paso de raíz cuadrada; el éxito no está garantizado y pueden probarse varias dependencias.

La raíz cuadrada algebraica es una fase independiente y no trivial que requiere algoritmos especializados.

La raíz cuadrada algebraica se mapea a clases residuales mediante un homomorfismo que lleva $\alpha$ a $m$ módulo $N$. Junto con la raíz racional, se obtiene una congruencia candidata de cuadrados módulo $N$.

**$$X^2 \equiv Y^2 \pmod N$$**

Una implementación calcula entonces $\gcd(X-Y,N)$. Si el resultado es trivial, prueba otra dependencia. Factorizar un módulo RSA concreto compromete esa clave; no significa que RSA en general esté roto. El código anterior no ejecuta estos pasos.

---

## Conclusión

El GNFS combina teoría algebraica de números y computación a gran escala. Las implementaciones de producción necesitan selección polinomial, cribado de gran escala, filtrado, álgebra lineal dispersa y cálculo de raíces cuadradas algebraicas.

La seguridad de RSA depende de la dificultad de factorizar el módulo público para los tamaños de clave y supuestos utilizados.

Este esqueleto didáctico muestra las fases y el flujo de datos del GNFS. No es una implementación de producción y no factoriza la entrada de ejemplo.


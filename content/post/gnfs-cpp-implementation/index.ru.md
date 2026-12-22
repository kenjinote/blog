---
title: 'Знакомство с общим решетом числового поля (GNFS) | Учебный каркас на C++'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Математика", "Криптография"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Введение в этапы GNFS на примере учебного каркаса на C++. Несколько ключевых этапов представлены заглушками: код не факторизует входное число и не взламывает RSA.'
---

# Знакомство с GNFS: учебный каркас на C++

«Шифрование [RSA](https://kenji.blog/ru/p/modern-cryptography-public-key-hash-signature/)» фундаментально поддерживает современный Интернет. Его надежность опирается на математическое убеждение, что «факторизация огромного составного числа практически невозможна для современных компьютеров».

Для классических компьютеров GNFS — один из ведущих алгоритмов факторизации больших целых чисел общего вида. GNFS решает задачу факторизации и не является универсальным алгоритмом криптоанализа.

В статье описаны основные этапы GNFS и приведён учебный каркас на C++ с `boost::multiprecision`. Это не рабочая реализация: генерация факторных баз пропущена, решето возвращает фиктивное отношение, фильтрация ничего не делает, линейная алгебра выдаёт фиктивные данные, а этап извлечения квадратного корня использует заглушки. Код не факторизует пример и не взламывает RSA.

Читайте этот код как схему этапов GNFS, а не как программу факторизации.

---

## 1. Структура конвейера GNFS (учебный каркас)

Ниже пять основных этапов GNFS представлены в виде классов C++. Алгоритмы, выполняющие основную работу, пропущены; комментарии и последующие разделы описывают, что должна делать настоящая реализация.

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

Это учебный каркас. Далее описаны реальные этапы GNFS и соответствующая математика.

---

## 2. Конечная цель GNFS: $X^2 \equiv Y^2 \pmod N$

GNFS в итоге ищет сравнение квадратов по модулю составного числа $N$:

$$X^2 \equiv Y^2 \pmod N$$

Это означает, что «остаток от деления $X^2$ и $Y^2$ на $N$ одинаков». Преобразовав это, получим:
$X^2 - Y^2 \equiv 0 \pmod N$
Другими словами, $(X-Y)(X+Y)$ кратно $N$.

Если $X^2\equiv Y^2\pmod N$, но $X\not\equiv\pm Y\pmod N$, то $\gcd(X-Y,N)$ — собственный нетривиальный делитель $N$. Для некоторых зависимостей НОД оказывается тривиальным, поэтому реализация может попробовать другие зависимости.

GNFS собирает отношения с рациональной и алгебраической сторон, затем объединяет их так, чтобы показатели простых идеалов имели чётную чётность. Подходы других алгоритмов факторизации могут отличаться.

---

## 3. Фаза 1: Выбор полинома (Polynomial Selection)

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

Выбор полиномов ищет полиномы с общей особенностью: у них есть общий корень по модулю $N$ и свойства, облегчающие поиск гладких отношений.
Для гигантского числа $N$ выбираем целое $m$. Обычно так, чтобы $m \approx N^{1/d}$ (в коде предполагается полином степени $d=6$).

Затем мы разлагаем $N$ по основанию $m$ и используем его коэффициенты для построения полинома $f(x)$:
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Этот полином $f(x)$ обладает крайне важным свойством: ** «если подставить $m$ в переменную $x$, получится ровно $N$ ($f(m) = N$)» **. То есть $f(m) \equiv 0 \pmod N$.
Рациональный полином определяется как $g(x) = x - m$.

В результате ** «мир алгебраического поля $\mathbb{Z}[\alpha]$» **, управляемый корнем $\alpha$ из $f(x)=0$, и обычный ** «мир рациональных чисел (целых) $\mathbb{Z}$» ** прочно связываются «гомоморфизмом колец» $x \to m$.

В системах промышленного уровня, таких как CADO-NFS, применяются специализированные алгоритмы выбора полиномов. Редукция решётки может быть частью поиска, но показанное здесь разложение по основанию $m$ не является способом получить полином производственного качества.

---

## 4. Фаза 2: Решето на специальной q-решетке (Special-q Lattice Sieving)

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

Подготовив оба мира, мы переходим к поиску «гладких чисел (состоящих только из маленьких простых множителей)» в обоих мирах.
Генерируются бесчисленные пары целых чисел $(a, b)$ и вычисляются два значения:

1. **Рациональное значение** : $a - bm$
2. **Алгебраическая норма** : $b^d f(a/b)$

Цель GNFS состоит в том, чтобы собрать от десятков до сотен миллионов ** «пар (отношений), в которых и рациональное, и алгебраическое значения могут быть полностью факторизованы только малыми простыми множителями» **.

Линейное и решётчатое решета — два способа организовать сбор отношений. Их производительность зависит от параметров и реализации; разницу нельзя свести к гарантированному улучшению работы кэша.

Поэтому современные коды используют метод, называемый ** "Special-q Lattice Sieve" **.
Фиксируется достаточно большое простое число $q$, и вычисляются только пары $(a, b)$, где «алгебраическое значение гарантированно делится на $q$». Такие пары образуют решётку в плоскости и структурируют область поиска, но это не гарантирует, что обращения к памяти поместятся в конкретный кэш.

---

## 5. Фаза 3: Фильтрация (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

Сбор отношений может дать большой и избыточный набор. Фильтрация удаляет дубликаты и синглтон-столбцы с зависимыми отношениями, а затем объединяет отношения, уменьшая матрицу для линейной алгебры.

Следовательно, происходит экстремальный процесс сжатия матрицы, называемый ** Фильтрацией (Filtering) **.

1. **Удаление синглтонов (Singleton removal)** 
   Если в единственном оставшемся отношении в столбце факторной базы стоит нечётная запись, это отношение не может входить в зависимость с чётной чётностью данного столбца. Его удаление может выявить новые синглтоны, поэтому процесс повторяют.

2. **Объединение отношений**
   Структурированное исключение сочетает отношения, уменьшая размерность матрицы и контролируя заполнение. Неконтролируемое объединение сделало бы разреженную матрицу плотнее и усложнило её решение.

Благодаря этой оптимизации, гигантская разреженная матрица радикально сжимается до вычислимых размеров.

---

## 6. Фаза 4: Линейная алгебра над GF(2) (метод Блока Видемана)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

Теперь мы подходим к сути головоломки.
Мы объединяем собранные отношения для поиска ** «комбинаций, в которых степени всех простых множителей становятся четными» **.

Математически, используя гигантскую матрицу $M$, элементы которой представляют собой «четность или нечетность (т.е. 0 или 1)» степени каждого простого числа, и вектор $x$, показывающий, какие отношения используются, мы решаем уравнение (поиск нуль-пространства):
**$M \cdot x \equiv 0 \pmod 2$** 

Матрица может иметь миллионы строк и столбцов. Плотное исключение Гаусса непрактично в таком масштабе, поэтому используют разреженные методы, учитывающие её структуру.

Block Wiedemann — один из методов подпространства Крылова, используемых некоторыми реализациями, включая CADO-NFS. Он повторяет умножения разреженной матрицы на векторы и допускает параллельные и распределённые вычисления. Другие реализации могут использовать, например, Block Lanczos.

---

## 7. Фаза 5: алгебраический квадратный корень и поиск делителя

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

Через вычисления матрицы на Фазе 4 мы получили набор отношений $S$, которые «при перемножении дают четные степени для всех простых множителей».
Это позволяет нам создать «квадрат» в обоих мирах — рациональном и алгебраическом.

Поскольку рациональная сторона — это просто умножение целых чисел, вычислить квадратный корень $V$ легко.
$$V^2 = \prod_{S} (a - bm)$$

**Но настоящий ад ждет на «алгебраической стороне».** 
В мире алгебраических полей $\mathbb{Z}[\alpha]$ уникальность факторизации на простые не сохраняется, поэтому мы вычисляли, используя идеалы. Расчеты матрицы гарантировали лишь ** «создание квадрата идеала», но не «гарантировали, что это квадрат элемента ($\gamma^2$)» **.

Здесь возникают грозные барьеры алгебраической теории чисел — «препятствие группы классов идеалов» и «препятствие группы единиц».
Чтобы преодолеть эту стену, GNFS использует магию ** «Квадратичных характеров (Quadratic Characters)» **.
В матрицу Фазы 4 заранее добавляются несколько десятков специальных столбцов квадратичных вычетов (символов Лежандра) для особых простых идеалов. Дополнительная информация о характерах помогает выбирать зависимости для этапа извлечения корня, но не гарантирует успеха; могут потребоваться другие зависимости.

Извлечение алгебраического квадратного корня — отдельный нетривиальный этап, для которого применяются специализированные алгоритмы.

Затем гомоморфизм, переводящий $\alpha$ в $m$, даёт значение по модулю $N$. Вместе с рациональным корнем оно образует кандидат на сравнение квадратов:

**$$X^2 \equiv Y^2 \pmod N$$** 

Затем реализация вычисляет $\gcd(X-Y,N)$. Результат может быть тривиальным, и тогда пробуют другую зависимость. Факторизация конкретного модуля RSA может скомпрометировать соответствующий ключ, но это не означает, что RSA как система полностью взломана. Приведённый код этих операций не выполняет.

---

## Заключение

GNFS сочетает алгебраическую теорию чисел со значительной вычислительной инженерией. Промышленная реализация требует выбора полиномов, масштабного решета, фильтрации, разреженной линейной алгебры и алгоритмов извлечения алгебраического квадратного корня.

Этот учебный каркас иллюстрирует этапы и поток данных, но не является реализацией GNFS и не факторизует число из примера.


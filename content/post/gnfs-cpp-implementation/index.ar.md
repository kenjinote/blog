---
title: 'التعرّف إلى غربال حقل الأعداد العام (GNFS) | هيكل تعليمي بلغة C++'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "رياضيات", "تشفير"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'مقدمة إلى مراحل GNFS من خلال هيكل تعليمي بلغة C++. بعض المراحل الأساسية مجرد عناصر نائبة؛ لا يحلل هذا الكود العدد التجريبي ولا يكسر RSA.'
---

# التعرّف إلى GNFS: هيكل تعليمي بلغة C++

يعتمد أمان [RSA](https://kenji.blog/ar/p/modern-cryptography-public-key-hash-signature/) جزئيا على صعوبة تحليل العدد المركب الكبير الذي يمثّل معامل المفتاح العام إلى عوامله الأولية.

للحواسيب الكلاسيكية، يُعد غربال حقل الأعداد العام (GNFS) من الخوارزميات الرائدة لتحليل الأعداد الصحيحة الكبيرة العامة إلى عواملها. يعالج GNFS مسألة التحليل إلى عوامل، وليس خوارزمية عامة لتحليل الشفرات.

تشرح هذه المقالة المراحل الرئيسية لـ GNFS وتعرض هيكلا تعليميا بلغة C++ يستخدم `boost::multiprecision`. هذا ليس تنفيذا فعليا: إنشاء قواعد العوامل محذوف، والمنخل يعيد علاقة وهمية، والتصفية لا تنفذ شيئا، والجبر الخطي يعيد بيانات وهمية، وخطوة الجذر التربيعي تستخدم قيما نائبة. لا يحلل الكود العدد التجريبي ولا يكسر RSA.

اقرأ الكود بوصفه مخططا لمراحل GNFS، لا برنامجا للتحليل إلى عوامل.

---

## 1. نظرة عامة على مراحل GNFS (هيكل تعليمي)

يعرض الكود التالي خمس مراحل رئيسية من GNFS على هيئة أصناف C++. الخوارزميات التي تنفذ العمل الفعلي محذوفة؛ وتشرح التعليقات والأقسام التالية ما يجب أن يفعله التنفيذ الحقيقي.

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

إذن، كيف يقوم هذا الكود بتحطيم جدران التشفير؟ سنقوم بتقسيم وشرح الخوارزميات الدقيقة والرياضيات المتقدمة لكل من المراحل الخمس.

---

## 2. الهدف النهائي لـ GNFS: $X^2 \equiv Y^2 \pmod N$

ليس فقط GNFS، بل إن هدف معظم الخوارزميات الحديثة لتحليل الأعداد العملاقة هو العثور على زوج غير بديهي $(X, Y)$ يحقق المعادلة التطابقية التالية:

$$X^2 \equiv Y^2 \pmod N$$

تعني هذه المعادلة تساوي باقي قسمة $X^2$ و$Y^2$ على $N$، أي إن $X^2-Y^2 \equiv 0 \pmod N$ ومن ثم $(X-Y)(X+Y)$ من مضاعفات $N$.

إذا كان $X^2\equiv Y^2\pmod N$ و$X\not\equiv\pm Y\pmod N$، فإن $\gcd(X-Y,N)$ قاسم حقيقي غير تافه للعدد $N$. قد تعطي بعض الاعتماديات قاسما تافها، لذا قد تجرب التطبيقات اعتماديات أخرى.

يجمع GNFS علاقات من الجانب النسبي ومن جانب حقل الأعداد الجبري، ثم يدمجها لتصبح أسس المثاليات الأولية زوجية. وقد تختلف طرق خوارزميات التحليل الأخرى.

---

## 3. المرحلة 1: اختيار كثير الحدود (Polynomial Selection)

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

يبحث اختيار كثيرات الحدود عن كثيرات حدود لها جذر مشترك بترديد $N$ وخصائص تساعد في العثور على علاقات ملساء.
بالنسبة للعدد الضخم $N$، نختار عددا صحيحا $m$. عادة نختار $m \approx N^{1/d}$ (في الكود يُفترض كثير حدود من الدرجة $d=6$).

ثم نقوم بتوسيع $N$ للأساس $m$، ونستخدم معاملاته لبناء كثير الحدود $f(x)$:
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

يتمتع كثير الحدود $f(x)$ بخصائص مهمة للغاية وهي ** "إذا عوضنا $m$ في المتغير $x$، فإن القيمة ستكون بالضبط $N$ ($f(m) = N$)" **. وبعبارة أخرى، $f(m) \equiv 0 \pmod N$.
يتم تعريف كثير الحدود النسبي على أنه $g(x) = x - m$.

إذا كان $f$ غير قابل للاختزال، فإن جذره $\alpha$ يعرّف حقل أعداد. الحلقة $\mathbb{Z}[\alpha]$ ترتيب في ذلك الحقل، وقد لا تساوي حلقة أعداده الصحيحة الكاملة. يربط إرسال $\alpha$ إلى $m$ بترديد $N$ بين الجانبين الجبري والنسبي.

تستخدم أنظمة الإنتاج مثل CADO-NFS خوارزميات متخصصة لاختيار كثيرات الحدود. وقد يكون اختزال الشبكة جزءا من البحث، لكن التوسيع بقاعدة $m$ هنا ليس طريقة لاختيار كثير حدود بجودة إنتاجية.

---

## 4. المرحلة 2: غربلة الشبكة الخاصة (Special-q Lattice Sieving)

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

بعد إعداد العالمين، تتمثل الخطوة التالية في البحث عن "أعداد ملساء (أعداد تتكون فقط من عوامل أولية صغيرة)" في كلا العالمين.
يتم توليد أزواج لا حصر لها من الأعداد الصحيحة $(a, b)$، ويتم حساب القيمتين التاليتين:

1. **القيمة الجانبية النسبية** : $a - bm$
2. **المعيار الجانبي الجبري** : $b^d f(a/b)$

يجمع المنخل علاقات تكون قيمها في الجانبين قابلة للتحليل بعوامل من قواعد مختارة، وقد تسمح بعض الإعدادات بعدد محدود من العوامل الأكبر.

غربال الخط وغربال الشبكة طريقتان لتنظيم جمع العلاقات. ويعتمد أداؤهما على المعلمات والتنفيذ؛ ولا يصح تلخيص الفرق بضمان أن إحداهما تلائم ذاكرة التخزين المؤقت على نحو أفضل.

لذلك، تستخدم الأكواد الحديثة طريقة تسمى ** "Special-q Lattice Sieve" **.
يتم تثبيت عدد أولي كبير بما فيه الكفاية $q$، وتُحسب فقط أزواج $(a, b)$ حيث "القيمة الجبرية يجب أن تقبل القسمة على $q$". تقيد طريقة special-$q$ البحث بشبكة من الأزواج التي تكون قيمة الجانب المختار فيها قابلة للقسمة على $q$. ينظم ذلك فضاء البحث، لكنه لا يضمن ملاءمة الوصول إلى الذاكرة لذاكرة تخزين مؤقت بعينها.

---

## 5. المرحلة 3: التصفية (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

قد تنتج مرحلة جمع العلاقات مجموعة كبيرة ومتكررة. تزيل التصفية التكرارات وأعمدة المفردات مع العلاقات التابعة لها، ثم تدمج العلاقات لتقليل المصفوفة المستخدمة في الجبر الخطي.

لذلك، تُستخدم مرحلة التصفية لإعداد مصفوفة أصغر للخطوة التالية.

1. **حذف أعمدة المفردات**
   إذا احتوى عمود في قاعدة العوامل على مدخل فردي في علاقة واحدة فقط من العلاقات المتبقية، فلا يمكن أن تشارك تلك العلاقة في اعتماد تكون فيه قيمة ذلك العمود زوجية. وقد يكشف حذفها عن مفردات أخرى، لذا تتكرر العملية.

2. **دمج العلاقات**
   يجمع الحذف المنظم العلاقات لتقليل أبعاد المصفوفة مع ضبط الامتلاء. فالدمج غير المنضبط يجعل المصفوفة المتفرقة أكثف ويزيد تكلفة حلها.

من خلال هذا التحسين، يتم ضغط المصفوفة المتفرقة الضخمة بشكل كبير إلى حجم يمكن حسابه.

---

## 6. المرحلة 4: الجبر الخطي فوق GF(2) (طريقة Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

الآن نصل إلى جوهر اللغز.
نقوم بضرب العلاقات المجمعة للعثور على ** "التركيبة التي تصبح فيها كل قوى العوامل الأولية زوجية" **.

من الناحية الرياضية، باستخدام مصفوفة ضخمة $M$ تمثل عناصرها "الزوجي والفردي (أي 0 أو 1)" لقوى كل عدد أولي، والمتجه $x$ الذي يمثل العلاقة المستخدمة، فإننا نحل (البحث في الفضاء الفارغ):
**$M \cdot x \equiv 0 \pmod 2$** 

قد تضم المصفوفة ملايين الصفوف والأعمدة. والحذف الغاوسي الكثيف غير عملي بهذا الحجم، لذا تستخدم طرق متفرقة تستفيد من بنية المصفوفة.

Block Wiedemann إحدى طرق فضاء كريلوف التي تستخدمها بعض التطبيقات، ومنها CADO-NFS. وهي تكرر ضرب المصفوفة المتفرقة في المتجهات وتدعم الحساب المتوازي والموزع. وقد تستخدم تطبيقات أخرى طرقا مختلفة، مثل Block Lanczos.

---

## 7. المرحلة 5: الجذر التربيعي الجبري واستخراج عامل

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

من خلال حسابات المصفوفة في المرحلة 4، حصلنا على مجموعة من العلاقات $S$ والتي "إذا تم ضربها معا، ستصبح كل أسس العوامل الأولية زوجية".
يتيح لنا ذلك بناء "مربعات" في كل من العوالم النسبية والجبرية.

نظرا لأن الجانب النسبي هو مجرد ضرب لأعداد صحيحة، فمن السهل حساب الجذر التربيعي $V$.
$$V^2 = \prod_{S} (a - bm)$$

**لكن الجحيم الحقيقي يكمن في "الجانب الجبري".** 
في عالم الحقل الجبري $\mathbb{Z}[\alpha]$، لا يتم الحفاظ على تفرد التحليل إلى العوامل الأولية، لذلك أجرينا الحسابات باستخدام المثاليات. تضمن حسابات المصفوفة فقط أن النتيجة ** "مربع مثالي"، لكنها لا "تضمن أنها مربع لعنصر ($\gamma^2$)" **.

هنا يظهر عائق هائل في نظرية الأعداد الجبرية، والذي يسمى "عائق مجموعة أصناف المثاليات" و "عائق مجموعة الوحدات".
يخترق GNFS هذا الجدار باستخدام سحر يسمى ** "الرموز التربيعية (Quadratic Characters)" **.
في مصفوفة المرحلة 4، تتم إضافة عدد قليل من أعمدة البقايا التربيعية (رمز [Legendre](https://kenji.blog/ar/p/legendre/)) سراً لمثاليات أولية خاصة. تساعد معلومات المحارف في اختيار اعتماديات ملائمة لمرحلة الجذر التربيعي، لكنها لا تضمن النجاح؛ وقد يلزم تجربة اعتماديات متعددة.

استخراج الجذر التربيعي الجبري مرحلة مستقلة وغير بسيطة، وتستخدم لها خوارزميات متخصصة.

بعد ذلك، يعطي التماثل الذي يرسل $\alpha$ إلى $m$ قيمة بترديد $N$. ومع الجذر من الجانب النسبي، ينتج مرشحا لمعادلة المربعات:

**$$X^2 \equiv Y^2 \pmod N$$** 

تحسب عملية التنفيذ $\gcd(X-Y,N)$. وقد تكون النتيجة تافهة، وعندئذ تجرب اعتمادا آخر. قد يؤدي تحليل معامل RSA معيّن إلى اختراق المفتاح المقابل، لكنه لا يعني انهيار RSA عموما. ولا ينفذ الكود المعروض هذه الخطوات.

---

## خاتمة

يجمع GNFS بين نظرية الأعداد الجبرية وهندسة حاسوبية كبيرة. ويتطلب التنفيذ الإنتاجي اختيار كثيرات الحدود، والغربلة على نطاق واسع، والتصفية، والجبر الخطي المتفرق، وخوارزميات الجذر التربيعي الجبري.

يوضح هذا الهيكل التعليمي مراحل GNFS وتدفق البيانات، لكنه ليس تنفيذا إنتاجيا ولا يحلل العدد التجريبي إلى عوامله.



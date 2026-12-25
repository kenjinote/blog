---
title: "شرح خوارزمية GNFS بهيكل تعليمي بلغة C++"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "رياضيات", "تشفير"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "نظرة عامة على المراحل الخمس الرئيسية في GNFS. الشفرة نموذج تعليمي لتدفق العمل وليست برنامجاً لتحليل عدد إلى عوامله."
---

# خمس مراحل في GNFS: هيكل تعليمي بلغة C++

في [مفتاح RSA العام](https://kenji.blog/ar/p/modern-cryptography-public-key-hash-signature/)، يكون العدد $N=pq$ حاصل ضرب عددين أوليين كبيرين. ومن الخوارزميات الكلاسيكية المعروفة لتحليل الأعداد الكبيرة إلى عواملها منخل حقل الأعداد العام (GNFS). وتعتمد سلامة RSA على صعوبة تحليل معامل المفتاح عملياً بالموارد الحسابية المتاحة.

تستعرض هذه المقالة المراحل الخمس لـ GNFS وتستخدم هيكل C++ تعليمياً لتوضيح دور كل مرحلة.

---

ملاحظة: الشفرة أدناه ليست برنامج GNFS فعلياً، بل هيكل تعليمي يوضح أسماء المراحل وتدفق البيانات. توليد قواعد العوامل، والغربلة، والتصفية، وحساب الفضاء الصفري، وحساب الجذر التربيعي الجبري إما محذوف أو يستخدم بيانات وهمية؛ لذلك لا تحلل الشفرة العدد N. للاطلاع على تنفيذ عملي، راجع [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).

## 1. هيكل تعليمي بلغة C++ يوضح مراحل GNFS الخمس

الشفرة التالية هيكل تعليمي يربط المراحل الخمس المفاهيمية في GNFS بأصناف C++. وعلى خلاف برنامج CADO-NFS الفعلي، تحذف هذه الشفرة العمليات الحسابية الأساسية.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// استخدام الأعداد الصحيحة متعددة الدقة Boost.Multiprecision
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
// المرحلة 1: اختيار كثير الحدود (خوارزمية Kleinjung)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // كثير الحدود الجبري f(x)
    std::vector<cpp_int> g; // كثير الحدود النسبي g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[المرحلة 1] اختيار كثير الحدود (الدرجة " << degree << ") يبدأ..." << std::endl;
        // توسيع أساس m بسيط (الدرجة d)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // تقريب بسيط لـ m (بدون استخدام دوال Boost)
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
        std::cout << "\n[المرحلة 1] اكتملت." << std::endl;
    }
};

// ============================================================================
// المرحلة 2: غربال الشبكة (Lattice Sieving)
// ============================================================================
// لا يستخدم GNFS الحديث Line Sieve، بل يستخدم
// Special-q Lattice Sieving الذي طوره Franke-Kleinjung كمعيار.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[المرحلة 2] توليد قواعد العوامل (الحد النسبي: " << rational_bound << "، الحد الجبري: " << algebraic_bound << ")" << std::endl;
        // (محذوف) في الواقع يتم توليد الأعداد الأولية والتصفية باستخدام رموز Legendre
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[المرحلة 2] Special-q Lattice Sieving نشط..." << std::endl;
        std::vector<Relation> relations;
        // تنفيذ وهمي: يقوم غربال الشبكة الفعلي بمسح مئات الجيجابايت من الذاكرة في كتل
        // يتم تعيين الأزواج (a, b) لشبكة (a = i*q + j*...) لكل عدد أولي خاص q،
        // ويتم تشغيل غربلة ترفع كفاءة ذاكرة التخزين المؤقت إلى أقصى حد.

        // إضافة علاقة وهمية واحدة للتوضيح
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[المرحلة 2] تم العثور على " << relations.size() << " علاقة." << std::endl;
        return relations;
    }
};

// ============================================================================
// المرحلة 3: التصفية (إزالة الفردية ودمج الزمرة)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[المرحلة 3] تصفية العلاقات..." << std::endl;
        // 1. إزالة الفردية (إزالة العلاقات التي تحتوي على أعداد أولية تظهر مرة واحدة فقط)
        // 2. دمج الزمرة (دمج العلاقات لتحويل مصفوفة متفرقة إلى كثيفة)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[المرحلة 3] تم تقليل حجم المصفوفة بشكل مثالي." << std::endl;
    }
};

// ============================================================================
// المرحلة 4: الجبر الخطي فوق GF(2) (طريقة Block Wiedemann)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // في بيئات الحواسيب العملاقة الحديثة، وبدلا من طريقة Block Lanczos،
    // تُستخدم طريقة Block Wiedemann (تنفيذ Coppersmith) الملائمة للحوسبة الموزعة كأحدث تقنية.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[المرحلة 4] خوارزمية Block Wiedemann فوق GF(2) تبدأ..." << std::endl;
        // التكرار على حسابات ضرب المصفوفة المتفرقة في المتجه،
        // والعثور على متجهات الحلول (نواة) بحيث M * x = 0 mod 2.

        std::vector<std::vector<int>> dependencies; // قائمة التبعيات
        // بيانات وهمية
        dependencies.push_back({0});

        std::cout << "[المرحلة 4] تم العثور على " << dependencies.size() << " تبعيات خطية (مربعات كاملة)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// المرحلة 5: الجذر التربيعي الجبري (Algebraic Square Root)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[المرحلة 5] حساب الجذر التربيعي الجبري..." << std::endl;

        // 1. حساب الجذر التربيعي النسبي V
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. حساب الجذر التربيعي الجبري gamma (باستخدام طريقة Montgomery، إلخ)
        // العثور على العنصر gamma في الحقل الجبري الضخم O_K وتحويله إلى العالم الحقيقي باستخدام التماثل phi
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // نفترض أنه تمت إضافة سلسلة من الرموز التربيعية (Quadratic Characters) في المرحلتين 2 و 4
        // لتجنب عقبات (Obstruction) مجموعة أصناف المثاليات ومجموعة الوحدات.

        std::cout << "          -> تم تطبيق التماثل phi." << std::endl;
        std::cout << "[المرحلة 5] جار حساب القاسم المشترك الأكبر (V - Y, N)..." << std::endl;

        cpp_int factor = gcd(V - Y, N);

        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);

        if (factor > 1 && factor < N) {
            std::cout << "\n================================================================" << std::endl;
            std::cout << "[نجاح] تم العثور على عامل غير بديهي: " << factor << std::endl;
            std::cout << "          العامل الآخر: " << N / factor << std::endl;
            std::cout << "================================================================" << std::endl;
        } else {
            std::cout << "[فشل] حل بديهي. جاري تجربة التبعية التالية..." << std::endl;
        }
    }
};

// ============================================================================
// مسار التنفيذ الرئيسي
// ============================================================================
int main() {
    std::cout << "================================================================" << std::endl;
    std::cout << "  [GNFS Educational Skeleton] محرك General Number Field Sieve (Boost C++)     " << std::endl;
    std::cout << "================================================================" << std::endl;

    // Illustrative input only; not a named RSA challenge or degree rule.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");

    // Illustrative degree only; real selection depends on the input and tuning.
    int degree = 6;

    // تهيئة المسار
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. اختيار كثير الحدود
    poly_select.select(N);

    // 2. معالجة الغربلة (sieve)
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. التصفية (ضغط المصفوفة)
    filter.reduce_matrix(relations);

    // 4. الجبر الخطي (البحث في الفضاء الفارغ فوق GF(2))
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. حساب الجذر التربيعي الجبري و GCD
    for (const auto& dep : dependencies) {
        sqrt_step.compute_and_factor(relations, dep, N);
    }

    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = end_time - start_time;
    std::cout << "\n[النظام] اكتمل مسار GNFS Educational Skeleton في " << elapsed.count() << " ثانية." << std::endl;

    return 0;
}
```

---

## 2. الهدف النهائي لـ GNFS: $X^2 \equiv Y^2 \pmod N$

في المرحلة الأخيرة من GNFS يُنشأ زوج جذور يحقق $X^2\equiv Y^2\pmod N$، ثم تُستخدم القواسم المشتركة للبحث عن عامل.

$$X^2 \equiv Y^2 \pmod N$$

ينتج عن هذا التطابق أن $N\mid(X-Y)(X+Y)$. عندما يكون $N$ حاصل ضرب عددين أوليين فرديين، يمكن الحصول على عامل غير تافه من أحد $\gcd(X-Y,N)$ و$\gcd(X+Y,N)$ على الأقل إذا كان $X\not\equiv\pm Y\pmod N$. قد تكون إحدى القيمتين تافهة، لذا نختبرهما كلتيهما.

الصعوبة في GNFS هي إنشاء هذا الزوج. الشيفرة في المقال لا تنفذ ذلك ولا تنتج عوامل.

---

## 3. المرحلة 1: اختيار كثير الحدود (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // حساب m = N^(1/d) والتوسيع بأساس m
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

الخطوة الأولى في GNFS هي إنشاء "كثير حدود سحري" لربط العالمين.
بالنسبة للعدد الضخم $N$، نختار عددا صحيحا $m$. عادة نختار $m \approx N^{1/d}$ (في الكود يُفترض كثير حدود من الدرجة $d=6$).

ثم نقوم بتوسيع $N$ للأساس $m$، ونستخدم معاملاته لبناء كثير الحدود $f(x)$:
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

يتمتع كثير الحدود $f(x)$ بخصائص مهمة للغاية وهي ** "إذا عوضنا $m$ في المتغير $x$، فإن القيمة ستكون بالضبط $N$ ($f(m) = N$)" **. وبعبارة أخرى، $f(m) \equiv 0 \pmod N$.
يتم تعريف كثير الحدود النسبي على أنه $g(x) = x - m$.
يضمن هذا التمثيل بالأساس $m$ أن $f(m)=N$، لكنه لا يضمن أن $f(x)$ غير قابل للاختزال. تتحقق تطبيقات GNFS العملية من عدم القابلية للاختزال وخصائص أخرى أثناء اختيار كثير الحدود وتحسينه.

نتيجة لذلك، يتم ربط ** "عالم الحقل الجبري $\mathbb{Z}[\alpha]$" ** المحكوم بجذور $\alpha$ لـ $f(x)=0$ مع ** "عالم الأعداد النسبية (الصحيحة) $\mathbb{Z}$" ** المعتاد من خلال تماثل الحلقات $x \to m$.

يراعي اختيار كثير الحدود حجم المعاملات وخصائص الجذور واحتمال الحصول على قيم ملساء لاحقًا. تشمل الأساليب Kleinjung وتحسينات LLL؛ ويتوقف الزمن على المدخلات والمعلمات ولا يصح تعميم مدة أشهر.

---

## 4. المرحلة 2: غربلة الشبكة الخاصة (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // يتم تعيين أزواج (a, b) في شبكة لكل عدد أولي خاص q،
        // وتشغيل غربال يحقق أقصى كفاءة لذاكرة التخزين المؤقت.
        // ...
    }
};
```

بعد إعداد العالمين، تتمثل الخطوة التالية في البحث عن "أعداد ملساء (أعداد تتكون فقط من عوامل أولية صغيرة)" في كلا العالمين.
يتم توليد أزواج لا حصر لها من الأعداد الصحيحة $(a, b)$، ويتم حساب القيمتين التاليتين:

1. **القيمة الجانبية النسبية** : $a - bm$
2. **المعيار الجانبي الجبري** : $b^d f(a/b)$

يهدف GNFS إلى جمع عشرات إلى مئات الملايين من ** "الأزواج (العلاقات) التي يمكن تحليل قيمها الجانبية النسبية والجبرية بالكامل باستخدام عوامل أولية صغيرة فقط" **.

في السابق، تم استخدام "غربال الخط (Line Sieve)"، حيث يتم ترتيب أزواج $(a, b)$ على مستوى $xy$ وقسمتها على الأعداد الأولية. ومع ذلك، كان هذا بطيئا جدا لأنه يسبب فشلا كبيرا في ذاكرة التخزين المؤقت بسبب الوصول العشوائي للذاكرة.

لذلك، تستخدم الأكواد الحديثة طريقة تسمى ** "Special-q Lattice Sieve" **.
يقيّد شرط $q$ الخاص المرشحين بشبكة، لكنه لا يضمن ملاءمة الذاكرة المخبئية أو ثبات خطوة الوصول إلى الذاكرة.
أدى هذا التحسين إلى زيادة سرعة حسابات GNFS بشكل هائل.

---

## 5. المرحلة 3: التصفية (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

بعد جمع العلاقات، تهيئ التصفية البيانات للجبر الخطي.

1. **حذف العناصر المنفردة**: إذا ظهر عدد أولي أو مثالي أولي في علاقة واحدة فقط، فلا يمكن أن تشارك تلك العلاقة في اعتماد يجعل الأس زوجيًا؛ وقد يؤدي حذفها إلى حذف علاقات أخرى.

2. **دمج المجموعات**: تُدمج العلاقات ذات العوامل المشتركة لتقليل الصفوف أو وزن المصفوفة، لا لجعلها كثيفة. وتتضمن التصفية الفعلية خطوات منظمة أخرى.

---

## 6. المرحلة 4: الجبر الخطي فوق GF(2) (طريقة Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // حسابات ضرب المصفوفة المتفرقة في المتجه،
        // وإيجاد متجهات حلول بحيث M * x = 0 mod 2.
    }
};
```

الآن نصل إلى جوهر اللغز.
نقوم بضرب العلاقات المجمعة للعثور على ** "التركيبة التي تصبح فيها كل قوى العوامل الأولية زوجية" **.

من الناحية الرياضية، باستخدام مصفوفة ضخمة $M$ تمثل عناصرها "الزوجي والفردي (أي 0 أو 1)" لقوى كل عدد أولي، والمتجه $x$ الذي يمثل العلاقة المستخدمة، فإننا نحل (البحث في الفضاء الفارغ):
**$M \cdot x \equiv 0 \pmod 2$**

علينا حل نظام معادلات مصفوفة بملايين الصفوف وملايين الأعمدة. في الحذف الغاوسي العادي، سيكون التعقيد $O(N^3)$، مما يعني أن الحساب لن يكتمل حتى نهاية الكون.

لذلك، تعتمد التطبيقات الحديثة ** "طريقة Block Wiedemann" **.
هذه طريقة فضاء جزئي لـ Krylov تعثر على الحل عبر تكرار عمليات ضرب المصفوفات والمتجهات، مستغلة حقيقة أن المصفوفة $M$ "متفرقة جدا (معظمها 0)".
على عكس طريقة Block Lanczos القديمة، تقوم Block Wiedemann بتقسيم عملية الحساب تماما على مجموعات منفصلة، وتظهر قوة هائلة في الحوسبة السحابية الموزعة الحديثة والحواسيب العملاقة.

---

## 7. المرحلة 5: الجذر التربيعي الجبري واستخراج العوامل

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 1. حساب الجذر التربيعي النسبي V
        cpp_int V = 1;

        // 2. حساب الجذر التربيعي الجبري gamma
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

لا تضمن الأسس الزوجية الناتجة عن علاقة اعتماد وحدها أن يكون المثالي الجبري مربع عنصر. تلزم قيود إضافية مثل المحارف التربيعية وحساب مستقل للجذر الجبري. القيمتان V=1 وY=1 في الشيفرة مجردتان؛ ولا تنفذ الشيفرة أيًا من الحسابين.

لنسمِّ الجذر النسبي V. وبما أن $f(m)\equiv0\pmod N$، يرسل التقييم $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ مع $\alpha\mapsto m$ الجذر الجبري إلى Y. بوضع X=V نحصل على $X^2\equiv Y^2\pmod N$. نختبر $\gcd(X-Y,N)$ و$\gcd(X+Y,N)$؛ وإذا كانا تافهين نستخدم علاقة اعتماد أخرى.

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## خاتمة

يتطلب GNFS الفعلي جمع عدد كافٍ من العلاقات، ثم التصفية والجبر الخطي وحساب الجذر التربيعي الجبري. لا تنفذ الشفرة المنشورة هذه العمليات، ولذلك لا تنتج عوامل. إنها هيكل تعليمي لفهم المراحل؛ وللتطبيق العملي راجع [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).


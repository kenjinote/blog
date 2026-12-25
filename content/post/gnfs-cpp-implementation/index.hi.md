---
title: "C++ के शैक्षिक ढाँचे से GNFS को समझें"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "गणित", "क्रिप्टोग्राफी"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "GNFS के पाँच मुख्य चरणों का परिचय। दिया गया कोड केवल प्रवाह समझाने वाला शैक्षिक ढाँचा है; यह वास्तव में गुणनखंड नहीं करता।"
---

# GNFS के पाँच चरण: C++ का शैक्षिक ढाँचा

एक [सार्वजनिक RSA कुंजी](https://kenji.blog/hi/p/modern-cryptography-public-key-hash-signature/) में modulus $N=pq$ दो बड़ी अभाज्य संख्याओं का गुणनफल होता है। सामान्य संख्या-क्षेत्र छलनी (GNFS) बड़े पूर्णांकों के गुणनखंड करने की ज्ञात शास्त्रीय विधियों में से एक है। RSA की सुरक्षा इस बात पर निर्भर करती है कि उपलब्ध संगणना संसाधनों से कुंजी के modulus का गुणनखंड करना व्यावहारिक रूप से कठिन हो।

यह लेख GNFS के पाँच चरणों का परिचय देता है और उनकी भूमिकाएँ समझाने के लिए C++ का शैक्षिक ढाँचा दिखाता है।

---

ध्यान दें: नीचे दिया गया कोड GNFS सॉल्वर नहीं, बल्कि चरणों और डेटा प्रवाह को दिखाने वाला शैक्षिक ढाँचा है। फैक्टर-बेस बनाना, सिविंग, फ़िल्टरिंग, नलस्पेस गणना और बीजीय वर्गमूल चरण छोड़े गए हैं या नकली डेटा का उपयोग करते हैं, इसलिए इनपुट N का गुणनखंडन नहीं होता। पूर्ण कार्यान्वयन के लिए [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/) देखें।

## 1. GNFS के पाँच चरणों के लिए C++ का शैक्षिक ढाँचा

नीचे का कोड GNFS के पाँच वैचारिक चरणों को C++ क्लासों से जोड़ता है। CADO-NFS जैसे पूर्ण कार्यान्वयन के विपरीत, इसमें मुख्य गणनाएँ शामिल नहीं हैं।

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Boost.Multiprecision के मल्टीपल-प्रिसीजन इंटीजर का उपयोग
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
// Phase 1: Polynomial Selection (Kleinjung का एल्गोरिदम)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // बीजीय पक्ष बहुपद f(x)
    std::vector<cpp_int> g; // परिमेय पक्ष बहुपद g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // सरल base-m विस्तार (d घात)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // सरल m का अनुमान (Boost फ़ंक्शन के बिना अनुमान)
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
// Phase 2: Lattice Sieving (जालक चलनी)
// ============================================================================
// हाल के वर्षों में GNFS में Line Sieve (सरल रेखा चलनी) के बजाय Franke-Kleinjung आदि द्वारा
// Special-q Lattice Sieving (विशेष-q जालक चलनी) का उपयोग करना डिफ़ॉल्ट मानक है।
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (छोड़ा गया) वास्तव में अभाज्य संख्या निर्माण और लेजेंड्रे प्रतीक आदि से फ़िल्टरिंग की जाती है
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // मॉक कार्यान्वयन: वास्तविक जालक चलनी सैकड़ों GB मेमोरी स्पेस को ब्लॉक द्वारा स्कैन करती है
        // (a, b) युग्मों को विशेष अभाज्य q के जालक (a = i*q + j*...) में मैप करती है,
        // और कैश दक्षता को अधिकतम करने वाली चलनी (sieve) चलाती है।

        // डेमो के लिए एक डमी रिलेशन जोड़ा गया
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (सिंगलटन रिमूवल और क्लीक मर्जिंग)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (केवल 1 बार आने वाले अभाज्य संख्या वाले रिलेशन को हटाना)
        // 2. Clique merging (विरल मैट्रिक्स को सघन बनाने के लिए रिलेशन को मिलाना)
        // वास्तव में यूनियन-फाइंड एल्गोरिदम आदि द्वारा करोड़ों पंक्तियों वाले मैट्रिक्स को लाखों पंक्तियों में संकुचित किया जाता है।
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann विधि)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // हाल के सुपरकंप्यूटर वातावरण में Block Lanczos विधि की तुलना में, वितरित कंप्यूटिंग के लिए
    // अधिक उपयुक्त Block Wiedemann विधि (Coppersmith कार्यान्वयन) को अत्याधुनिक माना जाता है।
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // विरल मैट्रिक्स (sparse matrix) और वेक्टर के गुणन की पुनरावृत्ति करके,
        // M * x = 0 mod 2 को संतुष्ट करने वाले कई हल वेक्टर (कर्नेल) खोजना।

        std::vector<std::vector<int>> dependencies; // निर्भरता की सूची
        // डमी डेटा
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (बीजीय वर्गमूल)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. परिमेय पक्ष का वर्गमूल V की गणना (सरल पूर्णांक गणना)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. बीजीय पक्ष का वर्गमूल gamma की गणना (Montgomery's method आदि)
        // विशाल बीजीय क्षेत्र O_K का तत्व gamma ज्ञात करना, और समरूपता (homomorphism) phi द्वारा वास्तविक दुनिया में मैप करना
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // आदर्श वर्ग समूह (Ideal Class Group) और इकाई समूह (Unit Group) की बाधाओं (Obstruction) से बचने के लिए,
        // यह मानकर चलते हैं कि Phase 2 और 4 में द्विघाती वर्णों (Quadratic Characters) की पंक्तियाँ जोड़ी गई हैं।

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

    // पाइपलाइन इनिशियलाइज़ेशन
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. बहुपद चयन
    poly_select.select(N);

    // 2. चलनी (sieve) प्रसंस्करण
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. फ़िल्टरिंग (मैट्रिक्स संपीड़न)
    filter.reduce_matrix(relations);

    // 4. रेखीय बीजगणित (GF(2) पर शून्यस्थान खोज)
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. बीजीय वर्गमूल की गणना और GCD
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

## 2. GNFS का अंतिम लक्ष्य: $X^2 \equiv Y^2 \pmod N$

GNFS के अंतिम चरण में $X^2\equiv Y^2\pmod N$ पूरा करने वाला square-root pair बनाया जाता है और GCD से factor खोजा जाता है।

$$X^2 \equiv Y^2 \pmod N$$

इस congruence से $N\mid(X-Y)(X+Y)$ मिलता है। यदि $N$ दो विषम primes का गुणनफल है और square-root pair में $X\not\equiv\pm Y\pmod N$, तो $\gcd(X-Y,N)$ और $\gcd(X+Y,N)$ में से कम-से-कम एक proper factor देता है। कोई एक GCD trivial हो सकता है, इसलिए दोनों आज़माए जाते हैं।

GNFS की कठिनाई ऐसा pair बनाना है। लेख का code यह गणना लागू नहीं करता और factors नहीं देता।

---

## 3. Phase 1: बहुपद चयन (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // m = N^(1/d) की गणना और base-m विस्तार
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

GNFS का पहला कदम दोनों दुनियाओं को जोड़ने के लिए एक "जादुई बहुपद" बनाना है।
एक विशाल संख्या $N$ के लिए, हम एक पूर्णांक $m$ चुनते हैं। आमतौर पर, हम इसे इस तरह चुनते हैं कि $m \approx N^{1/d}$ हो (कोड में $d=6$ घात के बहुपद की कल्पना की गई है)।

फिर, हम $N$ का $m$-आधार विस्तार करते हैं, और इसके गुणांकों का उपयोग करके बहुपद $f(x)$ का निर्माण करते हैं।
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

इस बहुपद $f(x)$ में एक अत्यंत महत्वपूर्ण गुण है कि ** "चर $x$ में $m$ रखने पर, यह ठीक $N$ बन जाता है ($f(m) = N$)" ** । दूसरे शब्दों में, $f(m) \equiv 0 \pmod N$।
परिमेय पक्ष के बहुपद को $g(x) = x - m$ के रूप में परिभाषित किया जाता है।
यह base-$m$ विस्तार $f(m)=N$ देता है, लेकिन $f(x)$ के irreducible होने की गारंटी नहीं देता। वास्तविक GNFS में चयन और अनुकूलन के दौरान irreducibility तथा अन्य बहुपद गुण जाँचे जाते हैं।

इसके कारण, $f(x)=0$ के मूल $\alpha$ द्वारा शासित ** "बीजीय क्षेत्र की दुनिया $\mathbb{Z}[\alpha]$" ** और सामान्य ** "परिमेय (पूर्णांक) संख्याओं की दुनिया $\mathbb{Z}$" ** को $x \to m$ नामक "रिंग होमोमोर्फिज्म (Ring Homomorphism)" द्वारा दृढ़ता से जोड़ा जाता है।

बहुपद चयन में गुणांकों का आकार, मूलों के गुण और आगे चिकने मान मिलने की संभावना देखी जाती है। Kleinjung व LLL-आधारित तरीके हैं; समय इनपुट व मानकों पर निर्भर है, महीनों का दावा सामान्य नियम नहीं।

---

## 4. Phase 2: विशेष $q$ जालक चलनी (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // (a, b) युग्मों को विशेष अभाज्य q के जालक में मैप करता है,
        // और कैश दक्षता को अधिकतम करने वाली चलनी (sieve) चलाता है।
        // ...
    }
};
```

एक बार जब दोनों दुनियाएँ तैयार हो जाती हैं, तो अगला कदम उन दोनों दुनियाओं में "स्मूथ संख्याएँ (केवल छोटी अभाज्य संख्याओं से बनी संख्याएँ)" खोजना है।
पूर्णांक युग्मों $(a, b)$ की अनगिनत संख्या उत्पन्न की जाती है, और निम्नलिखित दो मानों की गणना की जाती है:

1. ** परिमेय पक्ष का मान ** : $a - bm$
2. ** बीजीय पक्ष का नॉर्म ** : $b^d f(a/b)$

GNFS का लक्ष्य ऐसे ** "युग्मों (Relation: संबंध) को करोड़ों की संख्या में इकट्ठा करना है जहाँ परिमेय और बीजीय दोनों मानों को पूरी तरह से केवल छोटे अभाज्य कारकों में विभाजित किया जा सकता है" ** ।

शुरुआती GNFS में, एक "सरल रेखा चलनी (Line Sieve)" का उपयोग किया जाता था जो $(a, b)$ को $xy$-तल पर रखता था और उन्हें एक सिरे से अभाज्य संख्याओं द्वारा क्रमिक रूप से विभाजित करता था। हालाँकि, इसमें मेमोरी के कई स्थानों तक पहुँचने के कारण लगातार कैश मिस होने और बहुत धीमा होने की कमजोरी थी।

इसलिए, वर्तमान अत्याधुनिक कोड में ** "विशेष $q$ जालक चलनी (Special-q Lattice Sieve)" ** नामक तकनीक का उपयोग किया जाता है।
Special-$q$ शर्त उम्मीदवारों को lattice तक सीमित करती है; यह cache में फिट होने या memory-access stride निश्चित होने की गारंटी नहीं देती।
इस जालक चलनी की शुरुआत के साथ, GNFS की गणना गति में नाटकीय रूप से सुधार हुआ।

---

## 5. Phase 3: फ़िल्टरिंग (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

Relations एकत्र करने के बाद filtering, linear algebra के लिए डेटा तैयार करता है।

1. **Singleton removal**: यदि prime या prime ideal केवल एक relation में आता है, तो वह even exponent वाली dependency में भाग नहीं ले सकता; उसे हटाने से और removals शुरू हो सकते हैं।

2. **Clique merging**: साझा factors वाली relations को rows या matrix weight घटाने के लिए जोड़ा जाता है, matrix को dense बनाने के लिए नहीं। वास्तविक filtering में अतिरिक्त संरचित चरण होते हैं।

---

## 6. Phase 4: GF(2) पर रेखीय बीजगणित (Block Wiedemann विधि)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // विरल मैट्रिक्स (sparse matrix) और वेक्टर के गुणन की पुनरावृत्ति करके,
        // M * x = 0 mod 2 को संतुष्ट करने वाले कई हल वेक्टर (कर्नेल) खोजना।
    }
};
```

यह पहेली का मूल है।
हम एकत्र किए गए रिलेशन को गुणा करते हैं ताकि ** "ऐसे संयोजन को खोज सकें जहाँ सभी अभाज्य कारकों के घातांक सम हो जाते हैं" ** ।

गणितीय रूप से, यह एक विशाल मैट्रिक्स $M$ जिसमें प्रत्येक अभाज्य संख्या के घातांक की "सम/विषम (यानी 0 या 1)" स्थिति होती है, और यह दर्शाने वाला एक वेक्टर $x$ कि किन रिलेशन का उपयोग किया जाए, का उपयोग करके:
** $M \cdot x \equiv 0 \pmod 2$ **
संतुष्ट करने वाले हल वेक्टर $x$ (शून्यस्थान / कर्नेल) को खोजने के अलावा और कुछ नहीं है।

हमें लाखों पंक्तियों × लाखों स्तंभों वाले मैट्रिक्स के युगपत समीकरणों को हल करना होगा। सामान्य गाऊसी उन्मूलन (Gaussian elimination) से गणना की जटिलता $O(N^3)$ हो जाएगी, और गणना ब्रह्मांड के अंत तक भी समाप्त नहीं होगी।

इसलिए, अत्याधुनिक कार्यान्वयन ** "Block Wiedemann (ब्लॉक विडमैन) विधि" ** को अपनाता है।
यह क्रिलोव सबस्पेस विधि का एक प्रकार है जो इस तथ्य का लाभ उठाता है कि मैट्रिक्स $M$ "अत्यंत विरल (लगभग सभी 0)" है, और मैट्रिक्स और वेक्टर के गुणन को बार-बार करके हल निकालता है।
पुरानी Block Lanczos विधि के विपरीत, Block Wiedemann विधि गणना प्रक्रिया को पूरी तरह से कई क्लस्टरों में विभाजित कर सकती है, इसलिए यह आधुनिक वितरित क्लाउड कंप्यूटिंग और सुपरकंप्यूटर पर समानांतर गणना में अत्यधिक शक्तिशाली है।

---

## 7. Phase 5: बीजीय वर्गमूल और गुणनखंड निकालना

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 1. परिमेय पक्ष का वर्गमूल V की गणना
        cpp_int V = 1;

        // 2. बीजीय पक्ष का वर्गमूल gamma की गणना
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

Dependency से सम exponents मिलना यह सुनिश्चित नहीं करता कि algebraic ideal किसी element का square है। Quadratic-character शर्तें और अलग algebraic-square-root गणना आवश्यक हैं। कोड में V=1 और Y=1 placeholder हैं; यह गणना यहाँ नहीं होती।

परिमेय वर्गमूल को V कहें। $f(m)\equiv0\pmod N$ होने से evaluation $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$, $\alpha\mapsto m$, बीजीय वर्गमूल को Y पर भेजता है। X=V रखने पर $X^2\equiv Y^2\pmod N$ मिलता है। $\gcd(X-Y,N)$ और $\gcd(X+Y,N)$ जाँचें; दोनों trivial हों तो दूसरी dependency लें.

$$V^2 = \prod_{S} (a - bm)$$

** $$X^2 \equiv Y^2 \pmod N$$ **

---

## निष्कर्ष

वास्तविक GNFS गणना के लिए पर्याप्त relations जुटाना, filtering, linear algebra और बीजीय वर्गमूल निकालना आवश्यक है। यहाँ दिया गया कोड ये चरण लागू नहीं करता, इसलिए कोई गुणनखंड नहीं देता। यह सीखने के लिए बनाया गया ढाँचा है; व्यावहारिक factorization के लिए [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/) देखें।


---
title: 'सामान्य संख्या क्षेत्र छलनी (GNFS) का परिचय｜C++ शिक्षण ढाँचा'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "गणित", "क्रिप्टोग्राफी"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'C++ के शिक्षण ढाँचे के माध्यम से GNFS के प्रमुख चरणों का परिचय। कई मुख्य चरण केवल स्थानापन्न हैं; यह कोड उदाहरण का गुणनखंडन नहीं करता और RSA नहीं तोड़ता।'
---

# GNFS का परिचय: C++ शिक्षण ढाँचा

आधुनिक इंटरनेट का आधार "[RSA](https://kenji.blog/hi/p/modern-cryptography-public-key-hash-signature/) क्रिप्टोग्राफी" है। इसकी मजबूती इस गणितीय विश्वास पर निर्भर करती है कि "वर्तमान कंप्यूटरों के लिए एक विशाल भाज्य संख्या (composite number) का अभाज्य गुणनखंडन (prime factorization) करना लगभग असंभव है"।

शास्त्रीय कंप्यूटरों पर GNFS बड़े सामान्य पूर्णांकों के गुणनखंडन के प्रमुख एल्गोरिदमों में से एक है। यह पूर्णांक गुणनखंडन की समस्या हल करता है, सामान्य क्रिप्टविश्लेषण एल्गोरिदम नहीं है।

यह लेख GNFS के प्रमुख चरणों को बताता है और `boost::multiprecision` वाला C++ शिक्षण ढाँचा दिखाता है। यह कार्यशील GNFS कार्यान्वयन नहीं है: factor-base निर्माण छोड़ा गया है, sieve एक नकली relation लौटाता है, filtering कुछ नहीं करती, linear algebra dummy data लौटाता है और square-root चरण placeholder मान रखता है। यह उदाहरण का गुणनखंडन नहीं करता और RSA नहीं तोड़ता।

कोड को GNFS चरणों की रूपरेखा समझें, गुणनखंडन प्रोग्राम नहीं।

---

## 1. GNFS पाइपलाइन का अवलोकन (शिक्षण कोड ढाँचा)

नीचे का कोड GNFS के पाँच बड़े चरणों को C++ classes के रूप में दिखाता है। वास्तविक गणना करने वाले एल्गोरिदम छोड़े गए हैं; टिप्पणियाँ और आगे के खंड बताते हैं कि असली कार्यान्वयन क्या करेगा।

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

तो यह कोड क्रिप्टोग्राफी की दीवारों को कैसे तोड़ता है? आइए इन 5 चरणों में से प्रत्येक के पीछे के सटीक एल्गोरिदम और उन्नत गणित को विस्तार से समझें।

---

## 2. GNFS का अंतिम लक्ष्य: $X^2 \equiv Y^2 \pmod N$

GNFS ही नहीं, बल्कि लगभग सभी आधुनिक विशाल अभाज्य गुणनखंडन एल्गोरिदम का लक्ष्य एक ऐसा गैर-तुच्छ (non-trivial) युग्म $(X, Y)$ खोजना है जो निम्नलिखित सर्वांगसमता (congruence) को संतुष्ट करता हो:

$$X^2 \equiv Y^2 \pmod N$$

इस समीकरण का अर्थ है कि "$X^2$ और $Y^2$ को $N$ से विभाजित करने पर शेषफल समान होता है"। यदि हम इसे रूपांतरित करें, तो:
$X^2 - Y^2 \equiv 0 \pmod N$
अर्थात, $(X-Y)(X+Y)$, $N$ का गुणज है।

यदि $X \not\equiv \pm Y \pmod N$ (गैर-तुच्छ हल) है, तो $(X-Y)$ और $N$ के बीच "1 से बड़ा और $N$ से छोटा एक सार्व भाजक (common divisor)" मौजूद होगा।
यहाँ, यदि हम [यूक्लिड](https://kenji.blog/hi/p/euclid/) के एल्गोरिदम का उपयोग करके ** $\gcd(X-Y, N)$ ** की गणना करते हैं, तो $N$ का अभाज्य गुणनखंड आसानी से मिल जाएगा।

हालाँकि, इस $X$ और $Y$ को खोजना रेगिस्तान में सुई खोजने जैसा है। इसलिए, GNFS "वास्तविक पूर्णांकों की दुनिया" और "बहुपदों की बीजीय दुनिया" नामक ** 2 दुनियाएँ ** बनाने और संगणना को वितरित करने का एक प्रतिभाशाली दृष्टिकोण अपनाता है।

---

## 3. Phase 1: बहुपद चयन (Polynomial Selection)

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

Polynomial selection ऐसे बहुपद खोजता है जिनका modulo $N$ साझा root हो और जिनके गुण smooth relations खोजना आसान बनाएँ।
एक विशाल संख्या $N$ के लिए, हम एक पूर्णांक $m$ चुनते हैं। आमतौर पर, हम इसे इस तरह चुनते हैं कि $m \approx N^{1/d}$ हो (कोड में $d=6$ घात के बहुपद की कल्पना की गई है)।

फिर, हम $N$ का $m$-आधार विस्तार करते हैं, और इसके गुणांकों का उपयोग करके बहुपद $f(x)$ का निर्माण करते हैं।
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

इस बहुपद $f(x)$ में एक अत्यंत महत्वपूर्ण गुण है कि ** "चर $x$ में $m$ रखने पर, यह ठीक $N$ बन जाता है ($f(m) = N$)" ** । दूसरे शब्दों में, $f(m) \equiv 0 \pmod N$।
परिमेय पक्ष के बहुपद को $g(x) = x - m$ के रूप में परिभाषित किया जाता है।

जब $f$ irreducible हो, उसका root $\alpha$ एक number field निर्धारित करता है। Ring $\mathbb{Z}[\alpha]$ उस field का एक order है, जरूरी नहीं कि पूरा ring of integers हो। $\alpha$ को modulo $N$ के $m$ पर भेजना algebraic और rational पक्षों को जोड़ता है।

CADO-NFS जैसे production systems विशेष polynomial-selection algorithms इस्तेमाल करते हैं। Lattice reduction खोज का हिस्सा हो सकता है, लेकिन यहाँ का base-$m$ expansion production-quality polynomial चयन नहीं है।

---

## 4. Phase 2: विशेष $q$ जालक चलनी (Special-q Lattice Sieving)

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

एक बार जब दोनों दुनियाएँ तैयार हो जाती हैं, तो अगला कदम उन दोनों दुनियाओं में "स्मूथ संख्याएँ (केवल छोटी अभाज्य संख्याओं से बनी संख्याएँ)" खोजना है।
पूर्णांक युग्मों $(a, b)$ की अनगिनत संख्या उत्पन्न की जाती है, और निम्नलिखित दो मानों की गणना की जाती है:

1. ** परिमेय पक्ष का मान ** : $a - bm$
2. ** बीजीय पक्ष का नॉर्म ** : $b^d f(a/b)$

GNFS का लक्ष्य ऐसे ** "युग्मों (Relation: संबंध) को करोड़ों की संख्या में इकट्ठा करना है जहाँ परिमेय और बीजीय दोनों मानों को पूरी तरह से केवल छोटे अभाज्य कारकों में विभाजित किया जा सकता है" ** ।

Line sieving और lattice sieving relation collection को व्यवस्थित करने के दो तरीके हैं। उनका प्रदर्शन parameters और implementation पर निर्भर करता है; अंतर को cache-fit की गारंटी की तरह बताना सही नहीं है।

Special-$q$ lattice sieving संबंधों के संग्रह को व्यवस्थित करने का एक व्यापक रूप से इस्तेमाल होने वाला तरीका है; प्रदर्शन implementation और parameters पर निर्भर करता है।
एक उपयुक्त रूप से बड़ी अभाज्य संख्या $q$ तय की जाती है, और केवल उन $(a, b)$ युग्मों की गणना की जाती है जहाँ "बीजीय पक्ष का मान निश्चित रूप से $q$ द्वारा विभाज्य है"। Special-$q$ lattice sieving खोज को उन $(a,b)$ जोड़ों की lattice तक सीमित करता है जिनके चुने हुए पक्ष का मान $q$ से विभाज्य है। यह खोज को व्यवस्थित करता है, लेकिन यह गारंटी नहीं देता कि memory accesses किसी खास CPU cache में फिट हों।

---

## 5. Phase 3: फ़िल्टरिंग (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

Relation collection से बड़ा और redundant set बन सकता है। Filtering duplicates तथा singleton columns और उनसे जुड़ी relations हटाती है, फिर linear algebra के लिए matrix घटाने हेतु relations merge करती है।

इसलिए, ** फ़िल्टरिंग (Filtering) ** नामक एक अति-संपीड़न प्रक्रिया की जाती है।

1. ** Singleton removal (सिंगलटन रिमूवल) ** 
   मान लें कि करोड़ों रिलेशन में कोई विशाल अभाज्य संख्या $p$ "केवल 1 बार" आती है। हमारा लक्ष्य "सभी अभाज्य संख्याओं के घातांकों को सम (2 का गुणज) बनाना" है, इसलिए जो अभाज्य संख्या केवल 1 बार आती है उसे कभी सम नहीं किया जा सकता।
   इसलिए, उस अभाज्य संख्या वाले रिलेशन को तुरंत "कचरा" मानकर हटा (पर्ज) दिया जाता है। चूँकि यह एक श्रृंखला प्रतिक्रिया में होता है, करोड़ों पंक्तियों वाला डेटा तेज़ी से कम हो जाता है।

2. **Relations merge करना**
   Structured elimination relations को मिलाकर matrix dimension घटाती है और fill-in नियंत्रित करती है। अनियंत्रित merging sparse matrix को dense और solve करना महँगा बना सकती है।

इस अनुकूलन के साथ, विशाल विरल मैट्रिक्स को गणना योग्य आकार में नाटकीय रूप से संकुचित किया जाता है।

---

## 6. Phase 4: GF(2) पर रेखीय बीजगणित (Block Wiedemann विधि)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

यह पहेली का मूल है।
हम एकत्र किए गए रिलेशन को गुणा करते हैं ताकि ** "ऐसे संयोजन को खोज सकें जहाँ सभी अभाज्य कारकों के घातांक सम हो जाते हैं" ** ।

गणितीय रूप से, यह एक विशाल मैट्रिक्स $M$ जिसमें प्रत्येक अभाज्य संख्या के घातांक की "सम/विषम (यानी 0 या 1)" स्थिति होती है, और यह दर्शाने वाला एक वेक्टर $x$ कि किन रिलेशन का उपयोग किया जाए, का उपयोग करके:
** $M \cdot x \equiv 0 \pmod 2$ ** 
संतुष्ट करने वाले हल वेक्टर $x$ (शून्यस्थान / कर्नेल) को खोजने के अलावा और कुछ नहीं है।

Matrix में लाखों rows और columns हो सकते हैं। इस आकार पर dense Gaussian elimination व्यावहारिक नहीं है, इसलिए matrix structure का लाभ लेने वाली sparse methods इस्तेमाल होती हैं।

Block Wiedemann एक Krylov-subspace method है जिसका उपयोग CADO-NFS समेत कुछ implementations करती हैं। यह sparse matrix-vector products दोहराती है और parallel या distributed computation का समर्थन करती है। दूसरी implementations Block Lanczos जैसे अलग तरीके चुन सकती हैं।

---

## 7. Phase 5: बीजीय वर्गमूल और factor निकालना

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

Phase 4 में मैट्रिक्स गणनाओं के माध्यम से, हमने "रिलेशन का एक सेट $S$ प्राप्त किया है जो, जब गुणा किया जाता है, तो सभी अभाज्य कारकों की सम घात में परिणत होता है"।
यह हमें परिमेय और बीजीय दोनों दुनियाओं में "वर्ग (Squares)" बनाने की अनुमति देता है।

चूँकि परिमेय पक्ष केवल पूर्णांक गुणन है, इसलिए वर्गमूल $V$ की गणना करना आसान है।
$$V^2 = \prod_{S} (a - bm)$$

** लेकिन असली चुनौती "बीजीय पक्ष" पर है। ** 
बीजीय क्षेत्र $\mathbb{Z}[\alpha]$ की दुनिया में, अभाज्य गुणनखंडन की विशिष्टता (unique factorization) लागू नहीं होती है, इसलिए हमने आदर्शों (ideals) का उपयोग करके गणना की है। मैट्रिक्स गणना केवल यह गारंटी देती है कि यह "आदर्श का वर्ग" है, और ** यह गारंटी नहीं देता है कि यह "तत्व का वर्ग ($\gamma^2$)" बन जाता है ** ।

यहाँ बीजीय संख्या सिद्धांत में एक दुर्जेय दीवार है, जिसे "आदर्श वर्ग समूह (Ideal Class Group) की बाधा" और "इकाई समूह (Unit Group) की बाधा" कहा जाता है।
GNFS में, इस दीवार को तोड़ने के लिए ** "द्विघाती वर्णों (Quadratic Characters)" ** नामक जादू का उपयोग किया जाता है।
Phase 4 के मैट्रिक्स में, दर्जनों विशेष अभाज्य आदर्शों के लिए द्विघाती अवशेषों (लेजेंड्रे प्रतीक) की पंक्तियों को चुपके से पहले से जोड़ दिया जाता है। Character information उपयुक्त dependencies चुनने में मदद करती है, लेकिन सफलता की गारंटी नहीं देती; कई dependencies आजमानी पड़ सकती हैं।

बीजीय वर्गमूल निकालना एक अलग और गैर-तुच्छ चरण है, जिसके लिए विशेष एल्गोरिदम इस्तेमाल होते हैं।

फिर $\alpha$ को $m$ पर भेजने वाला homomorphism modulo $N$ एक मान देता है। rational-side square root के साथ यह square congruence का candidate देता है।

** $$X^2 \equiv Y^2 \pmod N$$ ** 
 
इसके बाद implementation $\gcd(X-Y,N)$ निकालता है। परिणाम trivial हो सकता है, तब दूसरी dependency आजमाई जाती है। किसी RSA modulus का factor मिलना उस key को compromise कर सकता है; इसका अर्थ यह नहीं कि RSA पूरी तरह टूट गया है। यहाँ का code ये steps नहीं करता।

---

## निष्कर्ष

GNFS बीजीय संख्या सिद्धांत को बड़े पैमाने की संगणनात्मक इंजीनियरिंग के साथ जोड़ता है। Production implementation में polynomial selection, large-scale sieving, filtering, sparse linear algebra और algebraic square-root algorithms चाहिए।

यह शिक्षण ढाँचा GNFS के चरण और data flow दिखाता है; यह production implementation नहीं है और उदाहरण संख्या का factorization नहीं करता।


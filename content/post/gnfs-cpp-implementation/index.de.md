---
title: 'Die Hauptphasen des GNFS verstehen | Ein C++-Lehrgerüst'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Mathematik", "Kryptographie"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Einführung in die Hauptphasen des General Number Field Sieve (GNFS) anhand eines C++-Lehrgerüsts. Zentrale Schritte sind Platzhalter; der Code faktorisiert seine Beispielzahl nicht und bricht RSA nicht.'
---

# Die Hauptphasen des General Number Field Sieve (GNFS): Ein C++-Lehrgerüst

Die Sicherheit von RSA hängt unter anderem davon ab, dass sich der öffentliche Modulus, eine große zusammengesetzte Zahl, schwer faktorisieren lässt. Das General Number Field Sieve (GNFS) ist ein führender klassischer Algorithmus zur Faktorisierung großer allgemeiner Ganzzahlen. Es ist jedoch kein allgemeiner Kryptoanalyse-Algorithmus.

Dieser Artikel skizziert die Hauptphasen des GNFS und zeigt ein C++-Lehrgerüst mit `boost::multiprecision`. Der Code ist keine GNFS-Implementierung: Die Erzeugung der Faktorbasis ist ausgelassen, das Sieben liefert eine erfundene Relation zurück, das Filtern ist wirkungslos, die lineare Algebra gibt Dummy-Daten zurück und die Quadratwurzeln sind Platzhalter. Die Beispielzahl wird nicht faktorisiert.

Das Listing dient dazu, den Ablauf eines GNFS zu verfolgen; es ist kein Faktorisierungsprogramm.

---

## 1. Überblick über die GNFS-Pipeline (veranschaulichendes Codegerüst)

Das folgende Listing skizziert fünf übergeordnete GNFS-Phasen als C++-Klassen. Die eigentlichen Algorithmen sind ausgelassen oder durch Platzhalter ersetzt; der Code faktorisiert keine Zahl.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Multipräzisions-Ganzzahlen von Boost.Multiprecision verwenden
using namespace boost::multiprecision;

// ============================================================================
// [GNFS-Lehrgerüst] Beispiel für den Phasenablauf, keine Faktorisierungsimplementierung.
// Zentrale GNFS-Algorithmen sind ausgelassen oder durch Platzhalter ersetzt.
// ============================================================================

struct Relation {
    int64_t a;
    int64_t b;
    std::vector<uint32_t> rational_primes;
    std::vector<uint32_t> algebraic_primes;
};

// ============================================================================
// Phase 1: Veranschaulichende m-Basis-Konstruktion (keine produktive Polynomauswahl)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Polynom der algebraischen Seite f(x)
    std::vector<cpp_int> g; // Polynom der rationalen Seite g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

    // Einfache m-Basis-Entwicklung; produktive Polynomauswahl benötigt deutlich mehr.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // Einfache base-m Entwicklung (Grad d)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // Einfache Näherung für m (Näherung ohne Verwendung von Boost-Funktionen)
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
// Phase 2: Lattice Sieving (Gittersieb)
// ============================================================================
// Special-q-Gittersieben ist eine verbreitete Methode zur GNFS-Relationensammlung.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Faktorbasis-Erzeugung ausgelassen (Schranken: " << rational_bound << ", " << algebraic_bound << ")" << std::endl;
        // Platzhalter: Es werden keine Faktorbasis-Elemente erzeugt oder gefiltert.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q-Gittersieben ausgelassen; eine Mock-Relation wird zurückgegeben..." << std::endl;
        std::vector<Relation> relations;
        // Platzhalter: Hier werden weder Gittersieben noch Relationsprüfung ausgeführt.
        Relation r; r.a = 17; r.b = 3; 
        r.rational_primes = {2, 5}; 
        r.algebraic_primes = {3, 7};
        relations.push_back(r);
        
        std::cout << "[Phase 2] " << relations.size() << " Mock-Relation zurückgegeben." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (Singleton-Purge und strukturiertes Merging)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering Relations..." << std::endl;
        // Platzhalter: kein Singleton-Purge und kein Relations-Merging.
        std::cout << "[Phase 3] Filtering-Platzhalter; Matrix unverändert." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann Methode)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // Block Wiedemann ist eines der Verfahren für sparse lineare Algebra in GNFS.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Block Wiedemann algorithm over GF(2) starting..." << std::endl;
        // Platzhalter: Es wird keine Matrix aufgebaut und kein Kern berechnet.
        
        std::vector<std::vector<int>> dependencies; // Liste der Abhängigkeiten
        // Dummy-Daten
        dependencies.push_back({0}); 
        
        std::cout << "[Phase 4] " << dependencies.size() << " Platzhalter-Eintrag zurückgegeben." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (Algebraische Quadratwurzel)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic Square Root computation..." << std::endl;
        
        // Platzhalterwerte; keine der beiden Quadratwurzeln wird berechnet.
        // 1. Quadratwurzel V der rationalen Seite
        cpp_int V = 1; 
        // V = sqrt( prod(a - bm) ) mod N
        
        // 2. Algebraische Quadratwurzel gamma
        // Platzhalter: Weder Quadratwurzel noch Homomorphismus werden berechnet.
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        std::cout << "          -> Platzhalterwerte; Homomorphismus nicht angewendet." << std::endl;
        std::cout << "[Phase 5] Platzhalter-GCD-Schritt mit Platzhalterwurzeln..." << std::endl;
        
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
    std::cout << "  [GNFS-Lehrgerüst] (Boost C++)                                " << std::endl;
    std::cout << "================================================================" << std::endl;
    
    // Beispielzahl N; dieses Lehrgerüst faktorisiert sie nicht.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");
    
    // Der Grad des Polynoms (bei mehr als 130 Stellen wird normalerweise Grad 5 bis 6 gewählt)
    int degree = 6; 
    
    // Initialisierung der Pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Platzhalterwerte, keine GNFS-Parameter
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. Polynom-Selektion
    poly_select.select(N);
    
    // 2. Sieb-Verarbeitung (Sieving)
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);
    
    // 3. Filterung (Matrixkompression)
    filter.reduce_matrix(relations);
    
    // 4. Lineare Algebra (Nullraum-Suche über GF(2))
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);
    
    // 5. Berechnung der algebraischen Quadratwurzel und GCD
    for (const auto& dep : dependencies) {
        sqrt_step.compute_and_factor(relations, dep, N);
    }
    
    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> elapsed = end_time - start_time;
    std::cout << "\n[System] Lehrgerüst beendet nach " << elapsed.count() << " Sekunden; keine Faktorisierung ausgeführt." << std::endl;
    
    return 0;
}
```

Nun, wie durchbricht dieser Code die kryptographischen Mauern? Wir werden für jede der 5 Phasen die detaillierten Algorithmen und die fortgeschrittene Mathematik verdaulich erklären.

---

## 2. Das ultimative Ziel von GNFS: $X^2 \equiv Y^2 \pmod N$

GNFS zielt letztlich auf eine Quadratresiduenkongruenz modulo einer zusammengesetzten Zahl $N$:

$$X^2 \equiv Y^2 \pmod N$$

Diese Gleichung bedeutet, dass "die Reste von $X^2$ und $Y^2$, wenn man sie durch $N$ teilt, gleich sind". Umgeformt ergibt das:
$X^2 - Y^2 \equiv 0 \pmod N$
Das heißt, $(X-Y)(X+Y)$ ist ein Vielfaches von $N$.

Gilt $X^2\equiv Y^2\pmod N$, aber $X\not\equiv\pm Y\pmod N$, dann ist $\gcd(X-Y,N)$ ein echter, nichttrivialer Faktor von $N$. Der euklidische Algorithmus berechnet diesen größten gemeinsamen Teiler. Ein Kandidat kann dennoch einen trivialen ggT ergeben; Implementierungen probieren dann weitere Abhängigkeiten.

GNFS sammelt Relationen auf einer rationalen und einer algebraischen Zahlkörperseite und kombiniert sie so, dass die Exponenten der Primideale gerade sind. Eine geeignete Abhängigkeit liefert die obige Kongruenz. Dieser Ablauf gehört zu GNFS; andere Faktorisierungsalgorithmen verwenden andere Verfahren.

---

## 3. Phase 1: Polynom-Selektion (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // Berechnung von m = N^(1/d) und base-m Entwicklung
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

Bei der Polynomauswahl werden Polynome mit einer gemeinsamen Nullstelle modulo $N$ und günstigen Eigenschaften für die Suche nach glatten Relationen gewählt. Dieses Beispiel wählt ein $m$ nahe $N^{1/d}$, konstruiert $f$ aus der $m$-Basis-Darstellung von $N$ und setzt $g(x)=x-m$. Das ist ein einfaches Beispiel, keine produktive Polynomauswahl.

Dann entwickeln wir $N$ im $m$-adischen System (Basis $m$) und verwenden die Koeffizienten, um das Polynom $f(x)$ zu konstruieren.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Bei dieser Konstruktion gilt $f(m)=N$ und $g(m)=0$; beide Polynome haben also modulo $N$ die Nullstelle $m$. Eine produktive GNFS-Auswahl prüft außerdem geeignete Irreduzibilität und optimiert Koeffizientengröße sowie Wurzeleigenschaften. Dieser Code führt solche Prüfungen und Optimierungen nicht aus.

Ist $f$ irreduzibel, definiert eine Nullstelle $\alpha$ einen Zahlkörper. $\mathbb{Z}[\alpha]$ ist eine Ordnung in diesem Körper und muss nicht mit dessen vollem Ganzheitsring übereinstimmen. Die Abbildung $\alpha\mapsto m$ modulo $N$ verbindet die algebraische mit der rationalen Seite.

Produktive Systeme wie CADO-NFS verwenden spezielle Algorithmen zur Polynomauswahl. Gitterreduktion kann Teil der Suche sein; die hier gezeigte $m$-Basis-Konstruktion wählt jedoch keine Polynome für produktive Faktorisierungen aus.

---

## 4. Phase 2: Spezielles $q$-Gittersieb (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // Ein echtes Special-q-Sieb durchsucht ein Teilgitter der (a, b)-Paare.
        // ...
    }
};
```

Als Nächstes suchen wir auf der rationalen und der algebraischen Seite nach Werten, die bezüglich der Faktorbasis glatt sind. Ein produktives Verfahren kann auch eine kleine Zahl größerer Primfaktoren zulassen. Für ganzzahlige Paare $(a,b)$ berechnet es:

1. ** Wert auf der rationalen Seite ** : $a - bm$
2. ** Norm auf der algebraischen Seite ** : $b^d f(a/b)$

Die Siebung sammelt Relationen, deren Werte auf beiden Seiten bezüglich ausgewählter Faktorbasisgrenzen glatt sind.

Linien- und Gittersieben sind zwei Möglichkeiten, die Relationssammlung zu organisieren. Welche Methode schneller ist, hängt von Parametern und Implementierung ab; der Unterschied lässt sich nicht einfach durch die Cache-Anpassung erklären.

Beim Special-q-Gittersieben wird eine Primzahl $q$ festgelegt und die Suche auf ein Gitter von Paaren $(a,b)$ beschränkt, für die der gewählte Seitenwert durch $q$ teilbar ist. Das verkleinert den Suchraum und strukturiert die Siebung; es garantiert nicht, dass Speicherzugriffe in einen bestimmten CPU-Cache passen.

---

## 5. Phase 3: Filterung (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Singleton-Spalten und davon abhängige Relationen entfernen.
        // 2. Relationen strukturiert zusammenführen und dabei Fill-in kontrollieren.
    }
};
```

Die Relationssammlung kann viele redundante Relationen liefern. Beim **Filtering** werden Duplikate entfernt, Singleton-Spalten samt abhängigen Relationen bereinigt und Relationen zusammengeführt, um die Matrix für die lineare Algebra zu verkleinern.

1. **Singleton-Purge**
   Hat eine Faktorbasis-Spalte nur in einer verbliebenen Relation einen ungeraden Eintrag, kann diese Relation nicht zu einer Abhängigkeit mit gerader Parität dieser Spalte gehören. Wird sie entfernt, können weitere Singleton-Spalten entstehen; deshalb wird der Vorgang wiederholt.

2. **Merging**
   Strukturiertes Eliminieren kombiniert Relationen, um die Matrixdimension zu verringern. Das Fill-in wird kontrolliert, damit die dünnbesetzte Matrix nicht zu dicht und damit zu teuer wird.

Filtering bereitet eine kleinere dünnbesetzte Matrix für die lineare Algebra vor.

---

## 6. Phase 4: Lineare Algebra über GF(2) (Block Wiedemann Methode)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Platzhalter: Es wird keine Matrix aufgebaut und kein Kern berechnet.
    }
};
```

Endlich der Kern des Puzzles.
Wir multiplizieren die gesammelten Relationen miteinander, um nach einer ** "Kombination zu suchen, bei der die Exponenten aller Primfaktoren gerade Zahlen werden" **.

Mathematisch gesehen geht es darum, eine riesige Matrix $M$, deren Elemente die Exponenten der Primzahlen ("gerade oder ungerade", also 0 oder 1) sind, und einen Vektor $x$, der angibt, welche Relationen verwendet werden, zu verwenden,
um Lösungsvektoren $x$ (Nullraum / Kern) zu finden, für die gilt:
** $M \cdot x \equiv 0 \pmod 2$ **

Die Matrix kann Millionen Zeilen und Spalten haben. Dichte Gauß-Elimination ist in dieser Größenordnung unpraktisch; dünnbesetzte Verfahren wie Lanczos oder Wiedemann nutzen die Struktur der Matrix.

Block Wiedemann ist ein Krylow-Unterraumverfahren, das etwa von CADO-NFS verwendet wird. Es nutzt wiederholte Produkte einer dünnbesetzten Matrix mit Vektoren und unterstützt parallele und verteilte Berechnungen. Andere Implementierungen können auch Block Lanczos oder andere Verfahren einsetzen.

---

## 7. Phase 5: Algebraische Quadratwurzel und Faktorgewinnung

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // Platzhalterwerte; keine der beiden Quadratwurzeln wird berechnet.
        // 1. Quadratwurzel V der rationalen Seite
        cpp_int V = 1; 
        
        // 2. Berechnung der Quadratwurzel gamma der algebraischen Seite
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N); // GCD(X-Y, N)
    }
};
```

Die Abhängigkeit aus Phase 4 sorgt dafür, dass die Exponenten auf der rationalen Seite (einschließlich des Vorzeichens) gerade sind und auch die Exponenten der algebraischen Primideale gerade sind. Daher ist das Produkt auf der rationalen Seite ein ganzzahliges Quadrat.

$$V^2 = \prod_{i\in S} (a_i - b_i m)$$

Auf der algebraischen Seite beweist ein ideales Quadrat jedoch nicht automatisch, dass das Produkt das Quadrat eines Elements des Zahlkörpers ist. Auch Bedingungen zu Idealklassen und Einheiten müssen berücksichtigt werden. Implementierungen ergänzen Charakterinformationen, um Abhängigkeiten auszuwählen, die für den Quadratwurzelschritt geeignet sind. Der Erfolg ist nicht garantiert; es können mehrere Abhängigkeiten geprüft werden.

Die algebraische Quadratwurzel ist ein eigener, nichttrivialer Schritt, für den spezielle Algorithmen benötigt werden.

Die algebraische Quadratwurzel wird mit einem Homomorphismus, der $\alpha$ modulo $N$ auf $m$ abbildet, in Restklassen abgebildet. Zusammen mit der rationalen Quadratwurzel ergibt sich eine Kandidatenkongruenz von Quadraten modulo $N$.

** $$X^2 \equiv Y^2 \pmod N$$ **

Eine Implementierung berechnet anschließend $\gcd(X-Y,N)$. Ist das Ergebnis trivial, wird eine andere Abhängigkeit versucht. Die Faktorisierung eines bestimmten RSA-Modulus gefährdet den zugehörigen Schlüssel; das bedeutet nicht, dass RSA allgemein gebrochen ist. Der obige Code führt diese Schritte nicht aus.

---

## Fazit

GNFS verbindet algebraische Zahlentheorie mit umfangreicher Rechenarbeit. Produktive Implementierungen benötigen Polynomauswahl, groß angelegte Siebung, Filtering, dünnbesetzte lineare Algebra und algebraische Quadratwurzelberechnung.

Die RSA-Sicherheit hängt bei den verwendeten Schlüsselgrößen und Annahmen von der Schwierigkeit ab, den öffentlichen Modulus zu faktorisieren.

Dieses Lehrgerüst zeigt den Ablauf und Datenfluss von GNFS. Es ist keine produktive GNFS-Implementierung und faktorisiert seine Beispielzahl nicht.


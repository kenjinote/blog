---
title: "GNFS mit einem didaktischen C++-Gerüst erklärt"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Mathematik", "Kryptographie"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "Ein Überblick über die fünf Hauptphasen von GNFS. Der gezeigte Code ist ein Lern-Gerüst und führt keine tatsächliche Faktorisierung aus."
---

# Fünf GNFS-Phasen: ein didaktisches C++-Gerüst

Bei einem [öffentlichen RSA-Schlüssel](https://kenji.blog/de/p/modern-cryptography-public-key-hash-signature/) ist der Modulus $N=pq$ das Produkt zweier großer Primzahlen. Das Allgemeine Zahlkörpersieb (GNFS) gehört zu den bekannten klassischen Verfahren zur Faktorisierung großer Zahlen. Die Sicherheit von RSA beruht darauf, dass sich der Schlüsselmodulus mit praktisch verfügbaren Rechenressourcen nur schwer faktorisieren lässt.

Dieser Artikel gibt einen Überblick über fünf GNFS-Phasen und nutzt ein didaktisches C++-Gerüst, um ihre Aufgaben zu veranschaulichen.

---

Hinweis: Der folgende Code ist kein GNFS-Faktorisierer, sondern ein Lern-Gerüst, das Phasen und Datenfluss skizziert. Faktorbasis-Erzeugung, Siebung, Filterung, Nullraum-Berechnung und algebraische Quadratwurzel sind ausgelassen oder durch Dummy-Daten ersetzt; die Eingabe N wird daher nicht faktorisiert. Eine vollständige Implementierung ist [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).

## 1. Ein C++-Lern-Gerüst für die fünf GNFS-Phasen

Der folgende Code ordnet fünf konzeptionelle GNFS-Phasen C++-Klassen zu. Anders als die vollständige Zahlkörpersieb-Software CADO-NFS lässt er die zentralen Berechnungen aus.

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
// Phase 1: Polynomial Selection (Kleinjung Algorithmus)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Polynom der algebraischen Seite f(x)
    std::vector<cpp_int> g; // Polynom der rationalen Seite g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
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
// Aktuelle GNFS verwenden anstelle des Line Sieve (Liniensieb) das Special-q Lattice Sieving
// (Spezielles q-Gittersieb) von Franke, Kleinjung et al. als De-facto-Standard.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (Ausgelassen) In Wirklichkeit werden Primzahlen generiert und mit Legendre-Symbolen etc. gefiltert
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // Mock-Implementierung: Das tatsächliche Gittersieb scannt blockweise Hunderte von GB an Speicherraum,
        // ordnet (a, b) Paare Gittern pro spezieller Primzahl q (a = i*q + j*...) zu
        // Placeholder only; this example does not model cache behavior.

        // Füge zu Demonstrationszwecken eine Dummy-Relation hinzu
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3: Filtering (Singularitäten bereinigen und Cliquen zusammenführen)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Singleton removal (Löschen von Relationen mit Primzahlen, die nur einmal vorkommen)
        // 2. Clique merging (Zusammenführen von Relationen, um spärliche Matrizen dicht zu machen)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4: Linear Algebra over GF(2) (Block Wiedemann Methode)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // In neueren Supercomputer-Umgebungen wird die für verteiltes Rechnen besser geeignete
    // Block Wiedemann is one method for sparse GF(2) linear algebra.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // Iteriert das Produkt von spärlichen Matrizen (Sparse Matrix) und Vektoren,
        // und findet mehrere Lösungsvektoren (Kerne), für die M * x = 0 mod 2 gilt.

        std::vector<std::vector<int>> dependencies; // Liste der Abhängigkeiten
        // Dummy-Daten
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5: Algebraic Square Root (Algebraische Quadratwurzel)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. Berechnung der Quadratwurzel V der rationalen Seite (einfache Ganzzahlarithmetik)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. Berechnung der Quadratwurzel gamma der algebraischen Seite (Montgomery's Methode etc.)
        // Findet das Element gamma des riesigen algebraischen Körpers O_K und bildet es mit dem Homomorphismus phi auf die reale Welt ab
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // Es wird vorausgesetzt, dass in Phase 2 und 4 Folgen von quadratischen Resten (Quadratic Characters) hinzugefügt wurden,
        // um die Hindernisse (Obstructions) der Idealklassengruppe und der Einheitengruppe zu umgehen.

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

    // Initialisierung der Pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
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
    std::cout << "\n[System] GNFS Educational Skeleton Pipeline completed in " << elapsed.count() << " seconds." << std::endl;

    return 0;
}
```

---

## 2. Das ultimative Ziel von GNFS: $X^2 \equiv Y^2 \pmod N$

Im letzten GNFS-Schritt wird ein Quadratwurzelpaar mit $X^2\equiv Y^2\pmod N$ konstruiert; anschließend sucht man mit ggT-Berechnungen einen Faktor.

$$X^2 \equiv Y^2 \pmod N$$

Aus der Kongruenz folgt $N\mid(X-Y)(X+Y)$. Ist $N$ ein Produkt zweier ungerader Primzahlen und gilt für ein Quadratwurzelpaar $X\not\equiv\pm Y\pmod N$, liefert mindestens eines der beiden Werte $\gcd(X-Y,N)$ und $\gcd(X+Y,N)$ einen echten Faktor. Ein einzelner ggT kann trivial sein, daher werden beide geprüft.

Die schwierige Aufgabe in GNFS ist, ein solches Paar zu konstruieren. Der Code in diesem Artikel implementiert diese Berechnung nicht und erzeugt keine Faktoren.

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

Der erste Schritt von GNFS ist die Schaffung eines "magischen Polynoms", um die beiden Welten zu überbrücken.
Für eine riesige Zahl $N$ wählen wir eine ganze Zahl $m$. Normalerweise wählt man $m \approx N^{1/d}$ (im Code wird ein Polynom $d=6$. Grades angenommen).

Dann entwickeln wir $N$ im $m$-adischen System (Basis $m$) und verwenden die Koeffizienten, um das Polynom $f(x)$ zu konstruieren.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Dieses Polynom $f(x)$ hat eine äußerst wichtige Eigenschaft: ** "Wenn man $m$ für die Variable $x$ einsetzt, ergibt es genau $N$ ($f(m) = N$)" **. Mit anderen Worten, $f(m) \equiv 0 \pmod N$.
Das Polynom der rationalen Seite ist definiert als $g(x) = x - m$.
Diese Darstellung zur Basis $m$ liefert $f(m)=N$, garantiert aber nicht die Irreduzibilität von $f(x)$. Praktisches GNFS prüft Irreduzibilität und weitere Polynomeigenschaften bei Auswahl und Optimierung.

Dadurch werden die ** "Welt des algebraischen Zahlkörpers $\mathbb{Z}[\alpha]$" **, die durch die Wurzel $\alpha$ von $f(x)=0$ beherrscht wird, und die gewöhnliche ** "Welt der rationalen Zahlen (ganzen Zahlen) $\mathbb{Z}$" ** durch einen Ringhomomorphismus $x \to m$ fest miteinander verbunden.

Bei der Polynomwahl werden Koeffizientengröße, Wurzeleigenschaften und erwartete Glattheit abgewogen. Verfahren nach Kleinjung und LLL-Optimierungen sind möglich; der Aufwand hängt von Eingabe und Parametern ab und dauert nicht allgemein Monate.

---

## 4. Phase 2: Spezielles $q$-Gittersieb (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // Ordnet (a, b) Paare Gittern pro spezieller Primzahl q zu
// Platzhalter für Kandidaten unter Special-q-Kongruenzbedingungen.
        // ...
    }
};
```

Nachdem die beiden Welten vorbereitet sind, betreten wir den nächsten Schritt: die Suche nach "glatten Zahlen" (Zahlen, die nur aus kleinen Primfaktoren bestehen) in beiden Welten.
Wir generieren unzählige ganzzahlige Paare $(a, b)$ und berechnen die folgenden zwei Werte:

1. ** Wert auf der rationalen Seite ** : $a - bm$
2. ** Norm auf der algebraischen Seite ** : $b^d f(a/b)$

Die Grundbeschreibung verwendet Relationen, deren Werte über den gewählten Faktorbasis glatt sind. Praktische Implementierungen können auch Teilrelationen mit einem oder mehreren großen Primfaktoren annehmen und später kombinieren. Die benötigte Relationszahl hängt von Eingabe und Parametern ab.

In frühen GNFS-Versionen wurde das "Liniensieb (Line Sieve)" verwendet, bei dem die $(a, b)$ auf der $xy$-Ebene aufgereiht und der Reihe nach durch Primzahlen geteilt wurden. Da dies jedoch auf den Speicher überall verstreut zugriff, traten häufig Cache-Misses auf, was es sehr langsam machte.

Deshalb verwenden moderne High-End-Codes die Methode des ** "Speziellen $q$-Gittersiebs (Special-q Lattice Sieve)" **.
Die Special-$q$-Bedingung beschränkt Kandidaten auf ein Gitter; sie garantiert weder Cache-Passung noch einen festen Speicherzugriffsschritt.
Die Einführung dieses Gittersiebs hat die Rechengeschwindigkeit von GNFS dramatisch erhöht.

---

## 5. Phase 3: Filterung (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

Nach dem Sammeln bereitet das Filtering die Daten für die lineare Algebra auf.

1. **Singleton-Entfernung**: Kommt eine Primzahl oder ein Primideal nur in einer Relation vor, kann diese nicht an einer Abhängigkeit mit geradem Exponenten teilnehmen; ihre Entfernung kann weitere Entfernungen auslösen.

2. **Clique-Merging**: Relationen mit gemeinsamen Faktoren werden kombiniert, um Zeilenzahl oder Matrixgewicht zu senken. Die Matrix wird dadurch nicht dicht. Produktives Filtering umfasst weitere strukturierte Schritte.

---

## 6. Phase 4: Lineare Algebra über GF(2) (Block Wiedemann Methode)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iteriert das Produkt von spärlichen Matrizen (Sparse Matrix) und Vektoren,
        // und findet mehrere Lösungsvektoren (Kerne), für die M * x = 0 mod 2 gilt.
    }
};
```

Endlich der Kern des Puzzles.
Wir multiplizieren die gesammelten Relationen miteinander, um nach einer ** "Kombination zu suchen, bei der die Exponenten aller Primfaktoren gerade Zahlen werden" **.

Mathematisch gesehen geht es darum, eine riesige Matrix $M$, deren Elemente die Exponenten der Primzahlen ("gerade oder ungerade", also 0 oder 1) sind, und einen Vektor $x$, der angibt, welche Relationen verwendet werden, zu verwenden,
um Lösungsvektoren $x$ (Nullraum / Kern) zu finden, für die gilt:
** $M \cdot x \equiv 0 \pmod 2$ **

Wir müssen ein Gleichungssystem mit einer Matrix von enormer Größe, Millionen von Zeilen × Millionen von Spalten, lösen. Mit der üblichen Gaußschen Elimination wäre die Komplexität $O(N^3)$ und die Berechnung würde nicht enden, bevor das Universum sein Ende findet.

Daher wird in hochmodernen Implementierungen die ** "Block Wiedemann Methode" ** verwendet.
Dies ist eine Art Krylov-Unterraum-Methode, die die Tatsache nutzt, dass die Matrix $M$ "sehr spärlich (meistens 0)" ist, und durch wiederholte Multiplikationen von Matrix und Vektoren eine Lösung ableitet.
Block Wiedemann ist ein Krylow-Unterraumverfahren für dünn besetzte GF(2)-Matrizen und lässt sich in manchen Implementierungen auf Prozesse verteilen. Die Parallelleistung hängt von Matrix und Implementierung ab.

---

## 7. Phase 5: Algebraische Quadratwurzel und Faktorextraktion

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // Placeholder: compute the rational square root from even exponents.
        cpp_int V = 1;

        // Placeholder: compute the algebraic square root separately.
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

Gerade Exponenten einer Abhängigkeit garantieren allein nicht, dass das algebraische Ideal das Quadrat eines Elements ist. Zusätzliche Bedingungen wie quadratische Charaktere und ein eigener Schritt zur algebraischen Quadratwurzel sind nötig. V=1 und Y=1 im Code sind Platzhalter; diese Berechnungen finden hier nicht statt.

Sei V die rationale Quadratwurzel. Da $f(m)\equiv0\pmod N$ gilt, bildet die Auswertung $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ mit $\alpha\mapsto m$ die algebraische Wurzel auf Y ab. Mit X=V gilt $X^2\equiv Y^2\pmod N$. Man prüft $\gcd(X-Y,N)$ und $\gcd(X+Y,N)$; sind beide trivial, braucht man eine andere Abhängigkeit.

$$V^2 = \prod_{S} (a - bm)$$

** $$X^2 \equiv Y^2 \pmod N$$ **

---

## Fazit

Eine echte GNFS-Berechnung erfordert genügend Relationen, Filterung, lineare Algebra und die Berechnung einer algebraischen Quadratwurzel. Der gezeigte Code implementiert diese Schritte nicht und liefert daher keine Faktoren. Er ist ein Lern-Gerüst; für praktische Faktorisierung siehe [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).


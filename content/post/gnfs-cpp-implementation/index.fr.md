---
title: 'Comprendre le crible général du corps de nombres (GNFS) | Squelette pédagogique en C++'
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Mathématiques", "Cryptographie"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Introduction aux étapes du GNFS avec un squelette pédagogique en C++. Plusieurs étapes centrales sont des espaces réservés ; ce code ne factorise pas son entrée et ne casse pas RSA.'
---

# Comprendre le GNFS : un squelette pédagogique en C++

La cryptographie [RSA](https://kenji.blog/fr/p/modern-cryptography-public-key-hash-signature/), qui soutient l'Internet moderne, repose sur une croyance mathématique : « il est virtuellement impossible pour les ordinateurs actuels de factoriser d'énormes nombres composés ».

Cependant, l'humanité n'a jamais abandonné. Pour les ordinateurs classiques, le crible général du corps de nombres (GNFS) est un algorithme de référence pour factoriser de grands entiers généraux. Le GNFS n'est pas un algorithme général de cryptanalyse.

Cet article présente les principales étapes du GNFS à l'aide d'un squelette pédagogique en C++ utilisant `boost::multiprecision`. Ce code n'est pas une implémentation fonctionnelle : la génération des bases de facteurs est omise, le crible renvoie une relation fictive, le filtrage ne fait rien, l'algèbre linéaire renvoie une donnée factice et l'étape de racine carrée utilise des valeurs de remplacement. Il ne factorise pas l'entrée d'exemple et ne casse pas RSA.

Lisez le code comme une illustration de l'organisation du pipeline, pas comme un programme de factorisation.

---

## 1. Vue d'ensemble du pipeline GNFS (squelette pédagogique)

Le code ci-dessous présente cinq grandes étapes du GNFS sous forme de classes C++. Les algorithmes qui réalisent effectivement le travail sont omis ; les commentaires et les sections suivantes décrivent les opérations attendues dans une vraie implémentation.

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

Le code est un squelette pédagogique ; les sections suivantes présentent les étapes réelles du GNFS et leurs mathématiques.

---

## 2. Objectif final du GNFS : $X^2 \equiv Y^2 \pmod N$

Le GNFS cherche finalement une congruence de carrés modulo un entier composé $N$ :

$$X^2 \equiv Y^2 \pmod N$$

Cette équation signifie que « le reste de la division de $X^2$ et $Y^2$ par $N$ est égal ». En transformant cela, on obtient :
$X^2 - Y^2 \equiv 0 \pmod N$
C'est-à-dire que $(X-Y)(X+Y)$ est un multiple de $N$.

Si $X^2\equiv Y^2\pmod N$ mais $X\not\equiv\pm Y\pmod N$, alors $\gcd(X-Y,N)$ est un facteur non trivial propre de $N$. Une dépendance candidate peut toutefois produire un PGCD trivial ; les implémentations essaient alors d'autres dépendances.

Le GNFS construit des relations du côté rationnel et du côté du corps de nombres algébriques, puis les combine pour obtenir une congruence de carrés. D'autres algorithmes de factorisation suivent d'autres méthodes.

---

## 3. Phase 1 : Sélection de polynômes (Polynomial Selection)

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

La sélection des polynômes cherche des polynômes ayant une racine commune modulo $N$ et des propriétés adaptées à la recherche de relations friables.
Pour un grand nombre $N$, nous choisissons un entier $m$. Habituellement, nous choisissons $m \approx N^{1/d}$ (le code suppose un polynôme de degré $d=6$).

Ensuite, nous développons $N$ en base $m$ et utilisons ces coefficients pour construire un polynôme $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Ce polynôme $f(x)$ a une propriété extrêmement importante : **« si l'on substitue $m$ à la variable $x$, cela devient exactement $N$ ($f(m) = N$) »**. En d'autres termes, $f(m) \equiv 0 \pmod N$.
Le polynôme côté rationnel est défini comme $g(x) = x - m$.

Quand $f$ est irréductible, une racine $\alpha$ définit un corps de nombres. L'anneau $\mathbb{Z}[\alpha]$ est un ordre de ce corps et n'est pas nécessairement son anneau complet des entiers. L'application de $\alpha$ vers $m$ modulo $N$ relie les côtés algébrique et rationnel.

Les systèmes de production tels que CADO-NFS utilisent des algorithmes spécialisés de sélection de polynômes. La réduction de réseau peut intervenir dans la recherche, mais le développement en base $m$ montré ici n'est pas une sélection de polynôme de qualité production.

---

## 4. Phase 2 : Crible de réseau spécial-$q$ (Special-q Lattice Sieving)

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

Après avoir préparé les deux mondes, l'étape suivante consiste à rechercher des « nombres friables (nombres composés uniquement de petits facteurs premiers) » dans ces deux mondes.
Nous générons d'innombrables paires d'entiers $(a, b)$ et calculons les deux valeurs suivantes :

1. **Valeur côté rationnel** : $a - bm$
2. **Norme côté algébrique** : $b^d f(a/b)$

Le crible collecte des relations dont les valeurs sont friables par rapport aux bases de facteurs choisies, parfois avec un petit nombre de facteurs plus grands.

Le crible linéaire et le crible de réseau sont deux façons d'organiser la collecte des relations. Leurs performances dépendent des paramètres et de l'implémentation ; leur différence ne se résume pas à une garantie de meilleure utilisation du cache.

Le crible de réseau spécial-$q$ est une méthode utilisée pour organiser la collecte des relations ; les performances dépendent de l'implémentation et des paramètres.
Un nombre premier raisonnablement grand $q$ est fixé, et seules les paires $(a, b)$ « dont la valeur côté algébrique est toujours divisible par $q$ » sont calculées. Ces $(a, b)$ remplissant la condition forment un « réseau (Lattice) » sur le plan, ce qui structure l'espace de recherche, sans garantir que les accès mémoire tiennent dans un cache donné.
Cette méthode structure l'espace de recherche, sans garantir que les accès mémoire tiennent dans un cache donné.

---

## 5. Phase 3 : Filtrage (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // 1. Purge singleton columns and the relations that depend on them.
        // 2. Merge relations with structured elimination while controlling fill-in.
    }
};
```

Des centaines de millions de relations ont été collectées en plusieurs mois par des ordinateurs du monde entier lors de la Phase 2. Cependant, si on les injecte telles quelles dans « l'étape de résolution du système d'équations (calcul matriciel) » suivante, la mémoire des supercalculateurs explosera.

C'est pourquoi un processus de super compression matricielle appelé **Filtrage (Filtering)** est effectué.

1. **Suppression des singletons (Purge des singularités)** 
   Si une colonne de la base de facteurs n'a une entrée impaire que dans une seule relation restante, cette relation ne peut pas participer à une dépendance de parité paire pour cette colonne. La purge peut révéler d'autres singletons, donc l'opération est répétée.

2. **Fusion de relations**
   Une élimination structurée combine des relations pour réduire la dimension, tout en contrôlant le remplissage : des fusions incontrôlées rendraient la matrice creuse plus dense et plus coûteuse à résoudre.

Grâce à cette optimisation, la gigantesque matrice creuse est drastiquement compressée à une taille calculable.

---

## 6. Phase 4 : Algèbre linéaire sur GF(2) (Méthode de Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Iterates matrix-vector multiplication of a sparse matrix,
        // and finds multiple solution vectors (kernels) where M * x = 0 mod 2.
    }
};
```

C'est enfin le cœur du puzzle.
Nous multiplions les relations collectées pour trouver la **« combinaison où les exposants de tous les facteurs premiers deviennent pairs »**.

Mathématiquement, cela équivaut à utiliser une immense matrice $M$ dont les éléments sont la parité de l'exposant de chaque nombre premier (c'est-à-dire 0 ou 1) et un vecteur $x$ représentant quelles relations utiliser,
pour trouver un vecteur solution $x$ (noyau, nullspace) tel que :
**$M \cdot x \equiv 0 \pmod 2$** 

La matrice peut comporter des millions de lignes et de colonnes. L'élimination de Gauss dense est impraticable à cette échelle ; on utilise des méthodes creuses pour exploiter sa structure.

On utilise des méthodes creuses comme Lanczos ou Wiedemann pour exploiter la structure de la matrice. Block Wiedemann est une méthode de sous-espace de Krylov utilisée par certaines implémentations ; d'autres peuvent choisir Block Lanczos.
Block Wiedemann est une méthode de sous-espace de Krylov utilisée par certaines implémentations, dont CADO-NFS. Elle permet des calculs parallèles ou distribués ; d'autres implémentations peuvent utiliser une méthode différente, notamment Block Lanczos.

---

## 7. Phase 5 : racine carrée algébrique et extraction d'un facteur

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

Grâce au calcul matriciel de la Phase 4, nous avons obtenu « un ensemble $S$ de relations qui, lorsqu'elles sont multipliées ensemble, ont des facteurs premiers élevés à une puissance paire ».
Cela nous permet de construire des « carrés » dans les mondes rationnel et algébrique respectivement.

Côté rationnel, comme il s'agit d'une simple multiplication d'entiers, il est facile de calculer la racine carrée $V$.
$$V^2 = \prod_{S} (a - bm)$$

**Cependant, le véritable enfer réside du « côté algébrique ».** 
Dans le monde du corps algébrique $\mathbb{Z}[\alpha]$, comme l'unicité de la factorisation première ne tient pas, nous avons utilisé des idéaux pour les calculs. Ce qui a été garanti par le calcul matriciel, c'est **« seulement qu'il devient le carré d'un idéal », et il n'est pas garanti qu'il devienne « le carré d'un élément ($\gamma^2$) »**.

Ici, nous faisons face à de puissants murs en théorie algébrique des nombres : « l'obstruction du groupe des classes d'idéaux » et « l'obstruction du groupe des unités ».
Le GNFS utilise la magie des **« caractères quadratiques (Quadratic Characters) »** pour briser ces murs.
Nous ajoutons secrètement à la matrice de la Phase 4 les colonnes des résidus quadratiques (symbole de [Legendre](https://kenji.blog/fr/p/legendre/)) pour plusieurs dizaines d'idéaux premiers spéciaux. Ces contrôles aident à choisir des dépendances adaptées, mais ne garantissent pas la réussite ; plusieurs dépendances peuvent être essayées.

La racine carrée algébrique est une étape distincte et non triviale, calculée par des algorithmes spécialisés.

On applique ensuite l'homomorphisme qui envoie $\alpha$ sur $m$ pour obtenir une valeur modulo $N$. Avec la racine du côté rationnel, elle fournit une congruence candidate de carrés.

**$$X^2 \equiv Y^2 \pmod N$$** 

Ensuite, il suffit de calculer $\gcd(X-Y, N)$. Le PGCD peut être trivial ; une implémentation essaie alors une autre dépendance. Factoriser un module RSA donné peut compromettre la clé correspondante, sans signifier que RSA est universellement cassé. Le code présenté ici n'effectue pas cette opération.

---

## Conclusion

Le GNFS associe la théorie algébrique des nombres à une ingénierie informatique importante. Une implémentation de production nécessite la sélection de polynômes, le criblage à grande échelle, le filtrage, l'algèbre linéaire creuse et des algorithmes de racine carrée algébrique.

Ce squelette pédagogique illustre les étapes ; ce n'est pas une implémentation de production et il ne factorise pas l'entrée d'exemple.



---
title: "Comprendre le GNFS avec un squelette pédagogique en C++"
slug: "gnfs-cpp-implementation"
date: 2026-09-05T13:04:59+09:00
tags: ["GNFS", "C++", "RSA", "Mathématiques", "Cryptographie"]
draft: false
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: "Présentation des cinq grandes étapes du GNFS. Le code est un squelette pédagogique qui illustre le flux et n’effectue pas de factorisation réelle."
---

# Les cinq étapes du GNFS : un squelette pédagogique en C++

Dans une [clé publique RSA](https://kenji.blog/fr/p/modern-cryptography-public-key-hash-signature/), le module $N=pq$ est le produit de deux grands nombres premiers. Le crible général du corps de nombres (GNFS) fait partie des méthodes classiques connues pour factoriser de grands entiers. La sécurité de RSA repose sur la difficulté pratique de factoriser le module d’une clé avec les ressources de calcul disponibles.

Cet article présente cinq étapes du GNFS et s’appuie sur un squelette pédagogique en C++ pour en expliquer le rôle.

---

Remarque : le code ci-dessous n’est pas un solveur GNFS, mais un squelette pédagogique présentant les étapes et le flux des données. La génération de la base de facteurs, le crible, le filtrage, le calcul du noyau et la racine carrée algébrique sont omis ou remplacés par des données factices ; l’entrée N n’est donc pas factorisée. Pour une implémentation complète, voir [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).

## 1. Squelette pédagogique en C++ pour les cinq étapes du GNFS

Le code ci-dessous associe cinq étapes conceptuelles du GNFS à des classes C++. Contrairement à une implémentation complète comme CADO-NFS, il omet les calculs essentiels.

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <map>
#include <set>
#include <chrono>
#include <boost/multiprecision/cpp_int.hpp>

// Utilisation des entiers à précision multiple de Boost.Multiprecision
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
// Phase 1 : Sélection de polynômes (Algorithme de Kleinjung)
// ============================================================================
class PolynomialSelector {
public:
    int degree;
    std::vector<cpp_int> f; // Polynôme côté algébrique f(x)
    std::vector<cpp_int> g; // Polynôme côté rationnel g(x) = x - m
    cpp_int m;

    PolynomialSelector(int d) : degree(d) {}

        // Placeholder; production polynomial selection and optimization are omitted.
    void select(const cpp_int& N) {
        std::cout << "[Phase 1] Polynomial Selection (Degree " << degree << ") starting..." << std::endl;
        // Expansion simplifiée en base m (degré d)
        // m = N^(1/d)
        cpp_int N_copy = N;
        m = 1;
        // Approximation simple de m (sans utiliser les fonctions de Boost)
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
// Phase 2 : Crible de réseau (Lattice Sieving)
// ============================================================================
// Le GNFS récent utilise, au lieu du crible linéaire (Line Sieve),
// le crible de réseau spécial-q (Special-q Lattice Sieving) de Franke-Kleinjung etc., comme standard de facto.
class LatticeSieve {
    uint32_t rational_bound;
    uint32_t algebraic_bound;
    std::vector<uint32_t> rational_fb;
    std::vector<uint32_t> algebraic_fb;

public:
    LatticeSieve(uint32_t rb, uint32_t ab) : rational_bound(rb), algebraic_bound(ab) {}

    void generate_factor_bases() {
        std::cout << "[Phase 2] Generating Factor Bases (Rational Bound: " << rational_bound << ", Algebraic Bound: " << algebraic_bound << ")" << std::endl;
        // (Omis) En réalité, on génère des nombres premiers et on filtre avec le symbole de Legendre etc.
    }

    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        std::cout << "[Phase 2] Special-q Lattice Sieving active..." << std::endl;
        std::vector<Relation> relations;
        // Implémentation factice : le crible de réseau réel scanne des centaines de Go d'espace mémoire par blocs.
        // Mappe les paires (a, b) sur un réseau (a = i*q + j*...) pour chaque nombre premier spécial q,
        // Placeholder only; this example does not model cache behavior.

        // Ajout d'une relation factice pour la démonstration
        Relation r; r.a = 17; r.b = 3;
        r.rational_primes = {2, 5};
        r.algebraic_primes = {3, 7};
        relations.push_back(r);

        std::cout << "[Phase 2] Created " << relations.size() << " placeholder relation(s)." << std::endl;
        return relations;
    }
};

// ============================================================================
// Phase 3 : Filtrage (Purge des singularités et fusion de cliques)
// ============================================================================
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        std::cout << "[Phase 3] Filtering placeholder reached..." << std::endl;
        // 1. Suppression des singletons (suppression des relations ayant des nombres premiers n'apparaissant qu'une fois)
        // 2. Fusion de cliques (combinaison de relations pour densifier une matrice creuse)
        // Filtering is a placeholder; the real algorithms are omitted.
        std::cout << "[Phase 3] Placeholder returned; no matrix filtering was performed." << std::endl;
    }
};

// ============================================================================
// Phase 4 : Algèbre linéaire sur GF(2) (Méthode de Block Wiedemann)
// ============================================================================
class LinearAlgebraGF2 {
public:
    // Dans les environnements de supercalculateurs récents, la méthode de Block Wiedemann
    // (implémentation de Coppersmith), plus adaptée au calcul distribué que Block Lanczos, est utilisée à la pointe.
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        std::cout << "[Phase 4] Linear-algebra placeholder reached..." << std::endl;
        // Répète les opérations de produit entre une matrice creuse et un vecteur,
        // et trouve plusieurs vecteurs solutions (noyau) tels que M * x = 0 mod 2.

        std::vector<std::vector<int>> dependencies; // Liste des dépendances
        // Données factices
        dependencies.push_back({0});

        std::cout << "[Phase 4] Found " << dependencies.size() << " placeholder dependencies (not computed squares)." << std::endl;
        return dependencies;
    }
};

// ============================================================================
// Phase 5 : Racine carrée algébrique (Algebraic Square Root)
// ============================================================================
class AlgebraicSquareRoot {
public:
    void compute_and_factor(const std::vector<Relation>& relations, const std::vector<int>& dep, const cpp_int& N) {
        std::cout << "[Phase 5] Algebraic-square-root placeholder reached..." << std::endl;

        // 1. Calcul de la racine carrée côté rationnel V (opérations entières simples)
        cpp_int V = 1;
        // V = sqrt( prod(a - bm) ) mod N

        // 2. Calcul de la racine carrée côté algébrique gamma (méthode de Montgomery etc.)
        // Trouve l'élément gamma de l'énorme corps algébrique O_K et le mappe dans le monde réel par homomorphisme phi
        // Y = phi(gamma) mod N
        cpp_int Y = 1;

        // On suppose que des colonnes de caractères quadratiques (Quadratic Characters) ont été ajoutées
        // en Phase 2 et 4 pour éviter les obstructions du groupe des classes d'idéaux et du groupe des unités.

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
// Pipeline d'exécution principal
// ============================================================================
int main() {
    std::cout << "================================================================" << std::endl;
    std::cout << "  [GNFS Educational Skeleton] General Number Field Sieve Engine (Boost C++)     " << std::endl;
    std::cout << "================================================================" << std::endl;

    // Illustrative input only; not a named RSA challenge or degree rule.
    cpp_int N("233108530344407544527637656910680524145619812480305449042948611968495918245135782867888369318577116418213919268572658314913060672626911354027609793166341626693946596196427744273886601876896313468704059066746903123910748277606548649151920812699309766587514735456594993207");

    // Illustrative degree only; real selection depends on the input and tuning.
    int degree = 6;

    // Initialisation du pipeline
    PolynomialSelector poly_select(degree);
    LatticeSieve sieve(10000000, 20000000); // Toy bounds only; not a recommended parameter set.
    Filter filter;
    LinearAlgebraGF2 linalg;
    AlgebraicSquareRoot sqrt_step;

    auto start_time = std::chrono::high_resolution_clock::now();

    // 1. Sélection de polynômes
    poly_select.select(N);

    // 2. Traitement du crible (sieve)
    sieve.generate_factor_bases();
    std::vector<Relation> relations = sieve.sieve(poly_select);

    // 3. Filtrage (Compression de matrice)
    filter.reduce_matrix(relations);

    // 4. Algèbre linéaire (Recherche du noyau sur GF(2))
    std::vector<std::vector<int>> dependencies = linalg.solve_nullspace(relations);

    // 5. Calcul de la racine carrée algébrique et PGCD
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

## 2. Objectif final du GNFS : $X^2 \equiv Y^2 \pmod N$

À la dernière étape du GNFS, on construit une paire de racines vérifiant $X^2\equiv Y^2\pmod N$, puis on cherche un facteur par des PGCD.

$$X^2 \equiv Y^2 \pmod N$$

Cette congruence implique $N\mid(X-Y)(X+Y)$. Si $N$ est le produit de deux nombres premiers impairs et si une paire de racines vérifie $X\not\equiv\pm Y\pmod N$, au moins l’un de $\gcd(X-Y,N)$ et $\gcd(X+Y,N)$ fournit un facteur propre. Un seul PGCD peut être trivial ; on teste donc les deux.

La difficulté du GNFS est de construire cette paire. Le code de l’article n’effectue pas ce calcul et ne produit aucun facteur.

---

## 3. Phase 1 : Sélection de polynômes (Polynomial Selection)

```cpp
class PolynomialSelector {
    // ...
    void select(const cpp_int& N) {
        // Calcul de m = N^(1/d) et expansion en base m
        // ...
        for (int i = 0; i <= degree; ++i) {
            f[i] = temp % m;
            temp /= m;
        }
        g = {-m, 1}; // g(x) = x - m
    }
};
```

La première étape du GNFS consiste à créer un « polynôme magique » pour relier les deux mondes.
Pour un grand nombre $N$, nous choisissons un entier $m$. Habituellement, nous choisissons $m \approx N^{1/d}$ (le code suppose un polynôme de degré $d=6$).

Ensuite, nous développons $N$ en base $m$ et utilisons ces coefficients pour construire un polynôme $f(x)$.
$$N = c_d m^d + c_{d-1} m^{d-1} + \dots + c_1 m + c_0$$
$$f(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0$$

Ce polynôme $f(x)$ a une propriété extrêmement importante : **« si l'on substitue $m$ à la variable $x$, cela devient exactement $N$ ($f(m) = N$) »**. En d'autres termes, $f(m) \equiv 0 \pmod N$.
Le polynôme côté rationnel est défini comme $g(x) = x - m$.
Cette représentation en base $m$ donne $f(m)=N$, sans garantir que $f(x)$ soit irréductible. Un GNFS pratique vérifie l’irréductibilité et d’autres propriétés du polynôme lors de sa sélection et de son optimisation.

Ainsi, le **« monde du corps algébrique $\mathbb{Z}[\alpha]$ » ** régi par la racine $\alpha$ de $f(x)=0$ et le ** « monde des nombres rationnels (entiers) habituels $\mathbb{Z}$ »** sont solidement liés par un « homomorphisme d'anneaux » $x \to m$.

Le choix équilibre taille des coefficients, racines et lissage attendu. Des méthodes Kleinjung et optimisations LLL existent ; la durée dépend de l’entrée et des paramètres, et ne se compte pas systématiquement en mois.

---

## 4. Phase 2 : Crible de réseau spécial-$q$ (Special-q Lattice Sieving)

```cpp
class LatticeSieve {
    // ...
    std::vector<Relation> sieve(const PolynomialSelector& poly) {
        // ...
        // Mappe les paires (a, b) sur un réseau pour chaque nombre premier spécial q,
// Emplacement réservé à l’énumération sous congruences special-q.
        // ...
    }
};
```

Après avoir préparé les deux mondes, l'étape suivante consiste à rechercher des « nombres friables (nombres composés uniquement de petits facteurs premiers) » dans ces deux mondes.
Nous générons d'innombrables paires d'entiers $(a, b)$ et calculons les deux valeurs suivantes :

1. **Valeur côté rationnel** : $a - bm$
2. **Norme côté algébrique** : $b^d f(a/b)$

Le but du GNFS est de collecter des dizaines à centaines de millions de **« paires (Relations) où les valeurs des côtés rationnel et algébrique peuvent toutes deux être complètement factorisées uniquement avec de petits facteurs premiers »**.

Dans les premiers GNFS, on utilisait un « crible linéaire (Line Sieve) » qui alignait $(a, b)$ sur le plan $xy$ et les divisait par des nombres premiers de bout en bout. Cependant, cette méthode causait de nombreux défauts de cache en accédant partout dans la mémoire et était très lente.

Par conséquent, les codes de pointe actuels utilisent une méthode appelée **« Crible de réseau spécial-$q$ (Special-q Lattice Sieve) »**.
La condition spécial-$q$ restreint les candidats à un réseau ; elle ne garantit ni l’adaptation au cache ni un pas mémoire fixe.
Grâce à l'introduction de ce crible de réseau, la vitesse de calcul du GNFS a considérablement augmenté.

---

## 5. Phase 3 : Filtrage (Filtering)

```cpp
class Filter {
public:
    void reduce_matrix(std::vector<Relation>& relations) {
        // Singleton removal and clique merging are omitted in this skeleton.
    }
};
```

Après la collecte, le filtrage prépare les données pour l’algèbre linéaire.

1. **Élimination des singletons** : si un nombre premier ou un idéal premier n’apparaît que dans une relation, celle-ci ne peut participer à une dépendance rendant l’exposant pair ; sa suppression peut en entraîner d’autres.

2. **Fusion de cliques** : les relations partageant des facteurs sont combinées pour réduire les lignes ou le poids de la matrice, et non pour la rendre dense. Le filtrage réel comprend d’autres étapes structurées.

---

## 6. Phase 4 : Algèbre linéaire sur GF(2) (Méthode de Block Wiedemann)

```cpp
class LinearAlgebraGF2 {
public:
    std::vector<std::vector<int>> solve_nullspace(const std::vector<Relation>& relations) {
        // Répète les opérations de produit entre une matrice creuse et un vecteur,
        // et trouve plusieurs vecteurs solutions (noyau) tels que M * x = 0 mod 2.
    }
};
```

C'est enfin le cœur du puzzle.
Nous multiplions les relations collectées pour trouver la **« combinaison où les exposants de tous les facteurs premiers deviennent pairs »**.

Mathématiquement, cela équivaut à utiliser une immense matrice $M$ dont les éléments sont la parité de l'exposant de chaque nombre premier (c'est-à-dire 0 ou 1) et un vecteur $x$ représentant quelles relations utiliser,
pour trouver un vecteur solution $x$ (noyau, nullspace) tel que :
**$M \cdot x \equiv 0 \pmod 2$**

Nous devons résoudre un système d'équations pour une matrice d'une taille incroyable de millions de lignes × millions de colonnes. Avec l'élimination de Gauss habituelle, la complexité algorithmique serait de $O(N^3)$, et le calcul ne se terminerait pas avant la fin de l'univers.

Ainsi, la **« Méthode de Block Wiedemann »** est adoptée dans les implémentations de pointe.
Il s'agit d'un type de méthode du sous-espace de Krylov qui exploite le fait que la matrice $M$ est « très creuse (presque que des 0) » pour dériver des solutions en effectuant itérativement la multiplication de la matrice et du vecteur.
Contrairement à l'ancienne méthode de Block Lanczos, la méthode de Block Wiedemann peut diviser entièrement le processus de calcul sur plusieurs clusters, démontrant ainsi une puissance écrasante dans le cloud computing distribué moderne et le calcul parallèle sur supercalculateurs.

---

## 7. Phase 5 : Racine carrée algébrique et extraction de facteurs

```cpp
class AlgebraicSquareRoot {
public:
    void compute_and_factor(...) {
        // 1. Calcul de la racine carrée côté rationnel V
        cpp_int V = 1;

        // 2. Calcul de la racine carrée côté algébrique gamma
        cpp_int Y = 1;

        // ...
        cpp_int factor = gcd(V - Y, N);
        if (factor <= 1 || factor >= N) factor = gcd(V + Y, N);
    }
};
```

Des exposants pairs issus d’une dépendance ne garantissent pas que l’idéal algébrique soit le carré d’un élément. Il faut des contraintes comme les caractères quadratiques et un calcul distinct de racine carrée algébrique. Dans le code, V=1 et Y=1 sont des valeurs fictives ; ce calcul n’est pas effectué.

Notons V la racine rationnelle. Comme $f(m)\equiv0\pmod N$, l’évaluation $\phi:\mathbb{Z}[\alpha]\to\mathbb{Z}/N\mathbb{Z}$ avec $\alpha\mapsto m$ envoie la racine algébrique sur Y. En posant X=V, on obtient $X^2\equiv Y^2\pmod N$. On teste $\gcd(X-Y,N)$ et $\gcd(X+Y,N)$ ; s’ils sont triviaux, on essaie une autre dépendance.

$$V^2 = \prod_{S} (a - bm)$$

**$$X^2 \equiv Y^2 \pmod N$$**

---

## Conclusion

Un calcul GNFS réel exige de collecter suffisamment de relations, de les filtrer, de résoudre le système linéaire et de calculer une racine carrée algébrique. Le code présenté n’implémente pas ces étapes et ne produit donc aucun facteur. Il s’agit d’un squelette pédagogique ; pour une factorisation pratique, voir [CADO-NFS](https://cado-nfs.gitlabpages.inria.fr/).


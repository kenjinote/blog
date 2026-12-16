---
title: "Connaissances de base sur les ordinateurs"
slug: "OrdinateurのConnaissances de base"
date: 2024-09-19T01:10:20+09:00
tags: ["Ordinateur", "Connaissances de base"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "Présentation des fonctions d’un ordinateur et de l’exécution des programmes, avec un exemple C++ qui valide la saisie."
---
# Connaissances de base sur les ordinateurs

Qu’est-ce qu’un ordinateur ?

## Définition d’un ordinateur

Un modèle de base répartit les fonctions de l’ordinateur en ces cinq unités :

1. Unité d’entrée
2. Unité de sortie
3. Unité de stockage
4. Unité de contrôle
5. Unité arithmétique et logique

Un modèle pédagogique courant décrit l’ordinateur à l’aide de ces cinq fonctions. Il s’agit d’un modèle conceptuel : cela ne signifie pas que chaque ordinateur comporte cinq composants physiques distincts. En pratique, plusieurs fonctions peuvent être intégrées au processeur ou à un système sur puce.

## Ce qui est nécessaire pour faire fonctionner un ordinateur

En plus du matériel, un ordinateur a besoin de programmes (logiciels) qui décrivent les tâches à effectuer. Ils sont écrits dans des langages de programmation et exécutés au moyen de compilateurs, d’interpréteurs ou d’autres outils ; le procédé dépend du langage et de l’environnement.

Un programme C++ qui additionne les entiers de 1 à la valeur saisie (valeurs acceptées : de 0 à 2 000 000 000)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "Saisissez un entier n : ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "Saisissez un entier entre 1 et 2 000 000 000.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "La somme de 1 à " << n << " est " << sum << "\n";
    return 0;
}
```

Un programme peut être exécuté de plusieurs façons. Un compilateur peut produire du code machine ; un interpréteur peut exécuter des instructions, ou un environnement d’exécution traduire une représentation intermédiaire.

## Pour aller plus loin

- [ANU COMP2300: Computer systems (unités fonctionnelles de base)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (représentation intermédiaire et compilation)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (plages des types entiers signés)](https://eel.is/c++draft/basic.fundamental)

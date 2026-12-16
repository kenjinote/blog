---
title: "Grundwissen über Computer"
slug: "ComputerのGrundwissen"
date: 2024-09-19T01:10:20+09:00
tags: ["Computer", "Grundwissen"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "Grundfunktionen von Computern, verschiedene Ausführungswege für Programme und ein C++-Beispiel mit Eingabeprüfung."
---
# Grundwissen über Computer

Was ist ein Computer?

## Definition eines Computers

Ein Grundmodell teilt die Computerfunktionen in diese fünf Einheiten ein:

1. Eingabeeinheit
2. Ausgabeeinheit
3. Speichereinheit
4. Steuereinheit
5. Rechenwerk

Ein gängiges Einführungsmodell beschreibt Computer anhand dieser fünf Funktionen. Es ist ein Denkmodell und bedeutet nicht, dass jeder Computer fünf getrennte Bauteile besitzt. In der Praxis sind mehrere Funktionen oft in CPU oder System-on-a-Chip integriert.

## Was zum Betrieb eines Computers benötigt wird

Zusätzlich zur Hardware braucht ein Computer Programme (Software), die Aufgaben vorgeben. Programme werden in Programmiersprachen geschrieben und etwa mit Compilern oder Interpretern ausgeführt; der Ablauf hängt von Sprache und Umgebung ab.

Ein C++-Programm, das die Zahlen von 1 bis zum eingegebenen Wert addiert (Eingabe von 0 bis 2.000.000.000)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "Geben Sie eine ganze Zahl n ein: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "Geben Sie eine ganze Zahl zwischen 1 und 2.000.000.000 ein.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "Summe von 1 bis " << n << " ist " << sum << "\n";
    return 0;
}
```

Programme können auf unterschiedliche Weise ausgeführt werden. Ein Compiler kann Maschinencode erzeugen; ein Interpreter kann Anweisungen direkt ausführen oder eine Laufzeitumgebung eine Zwischendarstellung übersetzen.

## Weiterführende Quellen

- [ANU COMP2300: Computer systems (grundlegende Funktionseinheiten)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (Zwischendarstellung und Kompilierung)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (Wertebereiche vorzeichenbehafteter Ganzzahlen)](https://eel.is/c++draft/basic.fundamental)

---








title: "Conocimientos básicos de computación"
slug: "ComputadoraのConocimiento básico"
date: 2024-09-19T01:10:20+09:00
tags: ["Computadora", "Conocimientos básicos"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "Introducción a las funciones del computador y la ejecución de programas, con un ejemplo de suma en C++ que valida la entrada."
---
# Conocimientos básicos de computación

¿Qué es una computadora?

## Definición de una computadora

Un modelo básico divide las funciones del computador en estas cinco unidades:

1. Unidad de entrada
2. Unidad de salida
3. Unidad de almacenamiento
4. Unidad de control
5. Unidad aritmética y lógica

Un modelo introductorio habitual describe la computadora mediante estas cinco funciones. Es un modelo conceptual: no significa que cada computadora tenga cinco componentes físicos separados. En la práctica, varias funciones pueden integrarse en la CPU o en un sistema en chip.

## Qué se necesita para hacer funcionar una computadora

Además del hardware, una computadora necesita programas (software) que indiquen las tareas. Se escriben en lenguajes de programación y se ejecutan mediante compiladores, intérpretes u otras herramientas; el proceso depende del lenguaje y del entorno.

Programa en C++ que suma los enteros desde 1 hasta el valor introducido (acepta valores de 0 a 2.000.000.000)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "Introduce un entero n: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "Introduce un entero entre 1 y 2.000.000.000.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "La suma de 1 a " << n << " es " << sum << "\n";
    return 0;
}
```

Hay varias formas de ejecutar un programa. Un compilador puede generar código máquina; un intérprete puede ejecutar instrucciones, o un entorno de ejecución puede traducir una representación intermedia.

## Fuentes para ampliar

- [ANU COMP2300: Computer systems (unidades funcionales básicas)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (representación intermedia y compilación)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (rangos de los tipos enteros con signo)](https://eel.is/c++draft/basic.fundamental)

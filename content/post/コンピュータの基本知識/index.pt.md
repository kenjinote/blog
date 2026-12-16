---
title: "Conhecimentos básicos de computador"
slug: "ComputadorのConhecimento Básico"
date: 2024-09-19T01:10:20+09:00
tags: ["Computador", "Conhecimentos Básicos"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "Introdução às funções do computador e à execução de programas, com um exemplo de soma em C++ que valida a entrada."
---
# Conhecimentos básicos de computador

O que é um computador?

## Definição de computador

Um modelo básico divide as funções do computador nestas cinco unidades:

1. Unidade de entrada
2. Unidade de saída
3. Unidade de armazenamento
4. Unidade de controle
5. Unidade aritmética e lógica

Um modelo introdutório comum descreve o computador por meio destas cinco funções. É um modelo conceitual; não significa que todo computador tenha cinco componentes físicos separados. Na prática, várias funções podem estar integradas à CPU ou a um sistema em chip.

## O que é necessário para operar um computador

Além do hardware, o computador precisa de programas (software) que especifiquem tarefas. Eles são escritos em linguagens de programação e executados por compiladores, interpretadores ou outras ferramentas; o processo depende da linguagem e do ambiente.

Programa em C++ que soma os inteiros de 1 até o valor informado (aceita valores de 1 a 2.000.000.000)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "Digite um inteiro n: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "Digite um inteiro entre 1 e 2.000.000.000.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "A soma de 1 até " << n << " é " << sum << "\n";
    return 0;
}
```

Há mais de uma forma de executar um programa. Um compilador pode gerar código de máquina; um interpretador pode executar instruções, ou um ambiente de execução pode traduzir uma representação intermediária.

## Para saber mais

- [ANU COMP2300: Computer systems (unidades funcionais básicas)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (representação intermediária e compilação)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (intervalos dos tipos inteiros com sinal)](https://eel.is/c++draft/basic.fundamental)

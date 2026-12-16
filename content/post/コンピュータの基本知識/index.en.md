---
title: "Basic Knowledge of Computers"
slug: "ComputerのBasic Knowledge"
date: 2024-09-19T01:10:20+09:00
tags: ["Computer", "Basic Knowledge"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "An introduction to computer functions and program execution, with a C++ summation example that validates input."
---
# Basic Knowledge of Computers

What is a computer?

## Definition of a computer

A basic model divides computer functions into these five units:

1. Input unit
2. Output unit
3. Storage unit
4. Control unit
5. Arithmetic and logic unit

A common introductory model describes a computer in terms of these five functions. This is a conceptual model; it does not mean every computer has five separate physical components. In practice, several functions may be integrated into a CPU or system-on-chip.

## What is needed to operate a computer

In addition to hardware, a computer needs programs (software) that specify tasks. Programs are written in programming languages and executed through tools such as compilers or interpreters; the execution path depends on the language and environment.

A C++ program that sums the integers from 1 to the entered value (accepts values from 0 to 2,000,000,000)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "Enter an integer n: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "Enter an integer from 1 to 2,000,000,000.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "Sum from 1 to " << n << " is " << sum << "\n";
    return 0;
}
```

There is more than one way to run a program. A compiler may produce machine code; an interpreter may execute instructions, or a runtime may translate an intermediate representation.

## Further reading

- [ANU COMP2300: Computer systems (basic functional units)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (intermediate representation and compilation)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (ranges of signed integer types)](https://eel.is/c++draft/basic.fundamental)

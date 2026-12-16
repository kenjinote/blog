---
title: "计算机基础知识"
slug: "计算机の基础知识"
date: 2024-09-19T01:10:20+09:00
tags: ["计算机", "基础知识"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "介绍计算机的基本功能和程序执行方式，并提供带输入验证的 C++ 求和示例。"
---
# 计算机基础知识

什么是计算机？

## 计算机的定义

基础模型将计算机功能分为以下五个单元：

1. 输入功能
2. 输出功能
3. 存储功能
4. 控制功能
5. 算术与逻辑运算功能

常见的入门模型用这五种功能来说明计算机。这是概念模型，并不表示每台计算机都由五个独立的实体部件组成。实际系统中，多种功能可能集成在 CPU 或片上系统中。

## 运行计算机所需的内容

除了硬件，计算机还需要用于指示任务的程序（软件）。程序用编程语言编写，并通过编译器、解释器等工具运行；具体执行方式取决于语言和运行环境。

一个用 C++ 计算从 1 到输入值之和的程序（接受 1 到 2,000,000,000）

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "请输入整数 n：";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "请输入 1 到 2,000,000,000 之间的整数。\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "从 1 到 " << n << " 的总和是 " << sum << "\n";
    return 0;
}
```

程序的运行方式不止一种。编译器可以生成机器码；解释器可以执行指令，运行时环境也可以转换中间表示。

## 延伸阅读

- [ANU COMP2300: Computer systems（基本功能单元）](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture（中间表示与编译）](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types（有符号整数类型的范围）](https://eel.is/c++draft/basic.fundamental)

---
title: "電腦的基礎知識"
slug: "電腦の基本知識"
date: 2024-09-19T01:10:20+09:00
tags: ["電腦", "基礎知識"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "介紹電腦的基本功能和程式執行方式，並提供含輸入驗證的 C++ 加總範例。"
---
# 電腦的基礎知識

什麼是電腦？

## 電腦的定義

基礎模型將電腦功能分為以下五個單元：

1. 輸入功能
2. 輸出功能
3. 儲存功能
4. 控制功能
5. 算術與邏輯運算功能

常見的入門模型以這五種功能說明電腦。這是概念模型，不表示每台電腦都由五個彼此獨立的實體零件組成。實際系統中，多種功能可能整合在 CPU 或單晶片系統內。

## 運行電腦所需的事物

除了硬體，電腦還需要用來指示任務的程式（軟體）。程式以程式語言撰寫，並透過編譯器、直譯器等工具執行；實際方式取決於語言和執行環境。

以 C++ 計算從 1 到輸入值總和的程式（接受 1 到 2,000,000,000）

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "請輸入整數 n：";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "請輸入 1 到 2,000,000,000 之間的整數。\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "從 1 到 " << n << " 的總和是 " << sum << "\n";
    return 0;
}
```

程式有多種執行方式。編譯器可以產生機器碼；直譯器可以執行指令，執行環境也可以轉換中間表示。

## 延伸閱讀

- [ANU COMP2300: Computer systems（基本功能單元）](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture（中間表示與編譯）](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types（帶正負號整數型別的範圍）](https://eel.is/c++draft/basic.fundamental)

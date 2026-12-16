---
title: "コンピュータの基本知識"
slug: "コンピュータの基本知識"
date: 2024-09-19T01:10:20+09:00
tags: ["コンピュータ", "基本知識"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "コンピュータの基本機能とソフトウェアの実行方式を説明し、入力検証を備えたC++の合計計算例を紹介します。"
---
# コンピュータの基本知識

コンピュータとは

## コンピュータの定義

基本モデルでは、コンピュータの機能を次の5つに分けます。

1. 入力装置
2. 出力装置
3. 記憶装置
4. 制御装置
5. 演算装置

代表的なコンピュータの構成は、次の5つの機能に分けて説明できます。これは基本モデルであり、すべてのコンピュータに独立した5つの部品があるという意味ではありません。実際には複数の機能がCPUやシステム・オン・チップに統合されます。

## コンピュータを動かすために必要なもの

ハードウェアに加えて、コンピュータに処理を指示するプログラム（ソフトウェア）が必要です。プログラムはプログラミング言語などで記述され、コンパイラやインタープリターなどを通じて実行されます。実行方式は言語や環境によって異なります。

0から入力された正の整数までの合計を求めるC++プログラム（0から2,000,000,000までを受け付けます）

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "整数 n を入力してください: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "1から2,000,000,000までの整数を入力してください。\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "1から" << n << "までの合計は" << sum << "\n";
    return 0;
}
```

プログラムの実行方法は一つではありません。コンパイラが機械語を生成する場合もあれば、インタープリターが命令を実行したり、中間表現を実行時に変換したりする場合もあります。

## 参考資料

- [ANU COMP2300: Computer systems (basic functional units)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture（中間表現とコンパイル）](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types（符号付き整数型の範囲）](https://eel.is/c++draft/basic.fundamental)

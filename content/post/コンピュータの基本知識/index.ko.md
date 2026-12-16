---








title: "컴퓨터의 기본 지식"
slug: "컴퓨터の기본 지식"
date: 2024-09-19T01:10:20+09:00
tags: ["컴퓨터", "기본 지식"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: "컴퓨터의 기능과 프로그램 실행 방식을 소개하고 입력을 검증하는 C++ 합계 계산 예제를 설명합니다."
---
# 컴퓨터의 기본 지식

컴퓨터란 무엇인가요?

## 컴퓨터의 정의

기본 모델에서는 컴퓨터의 기능을 다음 다섯 단위로 나눕니다.

1. 입력 기능
2. 출력 기능
3. 기억 기능
4. 제어 기능
5. 연산 및 논리 기능

일반적인 입문 모델에서는 컴퓨터를 이 다섯 기능으로 설명합니다. 이는 개념적 모델이며, 모든 컴퓨터에 물리적으로 분리된 다섯 부품이 있다는 뜻은 아닙니다. 실제로 여러 기능이 CPU나 시스템 온 칩에 통합되기도 합니다.

## 컴퓨터를 작동시키기 위해 필요한 것

하드웨어 외에도 작업을 지시하는 프로그램(소프트웨어)이 필요합니다. 프로그램은 프로그래밍 언어로 작성되며 컴파일러, 인터프리터 등으로 실행됩니다. 구체적인 방식은 언어와 실행 환경에 따라 다릅니다.

입력값까지 0부터의 정수 합을 구하는 C++ 프로그램 (1부터 2,000,000,000까지 입력 가능)

```cpp
#include <iostream>

int main() {
    long long n;
    std::cout << "정수 n을 입력해 주세요: ";
    if (!(std::cin >> n) || n < 1 || n > 2000000000LL) {
        std::cerr << "1부터 2,000,000,000 사이의 정수를 입력해 주세요.\n";
        return 1;
    }

    long long sum = 0;
    for (long long i = 1; i <= n; ++i) {
        sum += i;
    }

    std::cout << "1부터 " << n << "까지의 합은 " << sum << "\n";
    return 0;
}
```

프로그램 실행 방식은 하나가 아닙니다. 컴파일러가 기계어를 만들 수도 있고, 인터프리터가 명령을 실행하거나 런타임이 중간 표현을 변환할 수도 있습니다.

## 참고 자료

- [ANU COMP2300: Computer systems (기본 기능 단위)](https://comp.anu.edu.au/courses/comp2300/assets/lectures/2024-lectures/week1.pdf)
- [LLVM: Compiler Architecture (중간 표현과 컴파일)](https://llvm.org/devmtg/2008-08-23/llvm_intro.pdf)
- [C++ draft: Basic types (signed 정수형의 범위)](https://eel.is/c++draft/basic.fundamental)

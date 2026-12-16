---
title: "프로그램을 실행하지 않고 명세된 속성을 어떻게 검증할 수 있을까? 형식 검증과 모델 체킹"
description: "다익스트라의 격언과 라이스의 결정 불가능성 정리부터 플로이드-호어 논리, Z3 SMT 솔버, 시제 논리와 모델 체킹(TLA+), 아리안 5호 사고, 추상 해석과 대화형 정리 증명기까지 살펴본다. 명시된 모델과 가정 아래에서 프로그램의 특정 속성을 확인하는 형식 검증의 원리와 한계를 설명한다."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "컴퓨터 과학"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. 테스트의 한계와 결정 불가능성: 100만 번의 테스트 통과만으로 정확성을 증명할 수 없는 이유

### 1.1 다익스트라의 불멸의 격언과 입력 공간의 천문학적 폭발

튜링상 수상자이자 구조적 프로그래밍의 선구자인 <strong>에츠허르 다익스트라(Edsger W. Dijkstra)</strong>는 1970년 발표한 *Notes on Structured Programming*에 테스트에 관한 유명한 문장을 썼다. [원문(EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (프로그램 테스팅은 버그의 <strong>존재</strong>를 보여주는 데는 사용할 수 있지만, 버그의 <strong>부재</strong>를 보여주는 데는 결코 사용할 수 없다!)

현대 소프트웨어 개발에서 단위 테스트, 통합 테스트, 퍼징(Fuzzing)은 널리 쓰인다. 유한한 입력 영역의 모든 경우를 검사하는 예외를 빼면, 유한한 테스트 통과만으로 프로그램의 완전한 정확성을 일반적으로 증명할 수는 없다. 두 개의 64비트 부호 있는 정수 `(x, y)`를 받는 순수 함수 하나만 생각해도 가능한 입력 쌍의 총수는 다음과 같다.

$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3.4028 \times 10^{38}$$

초당 10억 번($10^9$번)의 테스트를 쉬지 않고 실행하는 슈퍼컴퓨터를 동원하더라도, 모든 입력을 전수 조사하는 데 걸리는 시간은 약 <strong>$1.08 \times 10^{22}$년</strong>으로 우주 나이(약 $1.38 \times 10^{10}$년)의 7,800억 배에 달한다. 동적 힙 메모리, 네트워크 패킷 지연, 멀티스레드 스케줄러의 비결정적 인터리빙(Interleaving)을 고려하면, 모델과 가정에 따라 실행 공간이 유계가 아니거나 무한할 수도 있다.

2006년 구글의 <strong>조슈아 블로크(Joshua Bloch)</strong>가 폭로한 Java 표준 라이브러리(`java.util.Arrays.binarySearch`)의 <strong>이진 탐색 정수 오버플로 버그</strong>는 테스트의 한계를 극적으로 보여주었다.

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ 치명적 버그: low + high >= 2^31일 때 음수로 오버플로!
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Bloch에 따르면 JDK 버전의 이 버그는 실제 프로그램에서 장애를 일으켜 보고되기까지 약 <strong>9년</strong> 동안 발견되지 않았다. 배열이 충분히 커서 `low + high`가 32비트 정수 최댓값($2^{31}-1 = 2,147,483,647$)을 넘으면 Java의 덧셈 결과는 음수로 오버플로되어 되돌아가며, 덧셈 자체가 예외를 던지지는 않는다. 다만 음수가 된 `mid`로 `a[mid]`에 접근하면 `ArrayIndexOutOfBoundsException`이 발생할 수 있다. 이 사례는 해당 배열 크기와 검색 구간을 시험하지 않으면 경계 버그를 놓칠 수 있음을 보여준다. [Bloch의 보고](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) ([Java 언어 명세 §4.2.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2.2))

### 1.2 튜링의 정지 문제(1936)와 라이스의 정리(1953)

일반 분석기가 모든 프로그램 $P$와 입력에 대해 종료 여부를 판정할 수 없는 이유는 무엇일까? 정지 문제는 모든 프로그램과 입력에 대해 항상 종료하면서 정확한 답을 내는 판정기의 존재를 배제한다. Rice의 정리는 이 한계를 프로그램이 계산하는 부분 함수의 비자명한 외연적 속성으로 일반화한다:

$$\text{정리 (Rice, 1953): 부분 계산 가능 함수의 모든 비자명한 외연적 성질 } \mathcal{S} \text{ 은 결정 불가능하다.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

Rice의 정리는 프로그램이 계산하는 부분 함수만으로 결정되는 비자명한 외연적 속성에 적용되며, 0으로 나누기 같은 실행 사건을 직접 판정하지는 않는다. 특정 사건의 결정 불가능성은 별도의 형식화와 환원으로 증명해야 한다. 따라서 모든 Turing-complete 프로그램의 정지 여부와 이런 속성을 모두 판정하는 일반 절차는 없다. 실용 도구는 지원 범위를 제한하거나 일부 사례를 미해결 상태로 남겨 둔다.

### 1.3 결정 불가능성에도 형식 검증으로 증명할 수 있는 것

형식 검증은 결정 불가능성의 한계를 없애지 않는다. 명시된 모델과 가정 안에서 지정한 성질을 증명한다. 건전한 분석이 과대 근사 집합과 모델링된 위험 상태가 서로소임을 보이면, 결론은 그 모델의 해당 성질에 한정되며 프로그램에 모든 종류의 버그가 없다는 뜻은 아니다. 일부 방법은 사람이 루프 불변식을 제공해야 하고, 분석 도구는 증명 대신 경고, `unknown`, 시간 초과를 반환할 수도 있다.

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

```mermaid
flowchart TD
    A["임의 프로그램의 일반적인 도달 가능성·안전성 문제(일부는 정지 문제로의 환원을 통해 판정 불가능)"] --> B["형식 검증의 4대 핵심 기둥"]
    B --> C["기둥 1: 연역적 검증 (Floyd-Hoare 논리 & SMT)"]
    B --> D["기둥 2: 모델 체킹 (시제 논리 & TLA+)"]
    B --> E["기둥 3: 추상 해석 (갈루아 연결 & Astrée)"]
    B --> F["기둥 4: 대화형 정리 증명 (Coq / Lean 4 / Isabelle)"]
    C --> C1["루프 불변식 I를 제공하면 Z3가 지원되는 이론에서 VC의 자동 증명을 시도"]
    D --> D1["유한 상태 Kripke 구조 M로 모델링하고 BDD/SAT/IC3로 상태 공간을 탐색"]
    E --> E1["건전한 과대 근사 R_exact ⊆ γ(a#)를 자동 계산하여 γ(a#) ∩ Bad = ∅ 증명"]
    F --> F1["시스템에 따라 신뢰된 커널 또는 추론 규칙이 형식 증명을 검사"]
```

---

## 2. 제1기둥: 연역적 검증 — 플로이드-호어 논리, 최약 사전조건, 그리고 SMT 솔버

### 2.1 호어 삼중항(Hoare Triple)과 부분 정당성·전체 정당성

1969년 <strong>토니 호어(C. A. R. Hoare)</strong>는 명령형 프로그램의 동작을 논리학으로 추론하는 <strong>플로이드-호어 논리(Floyd-Hoare Logic)</strong>를 창시했다. 기본 단위는 <strong>호어 삼중항</strong>이다.

$$\{P\}\; C \;\{Q\}$$

- <strong>부분 정당성(Partial Correctness)</strong>: 사전조건 $P$가 성립할 때 명령 $C$를 실행하여 <strong>만약 종료한다면</strong>, 종료 상태에서 사후조건 $Q$가 반드시 성립한다.
- <strong>전체 정당성(Total Correctness)</strong>: 사전조건 $P$에서 $C$는 <strong>반드시 유한 스텝 내에 종료하며</strong>, 종료 후 $Q$가 성립한다.

### 최약 사전 조건 계산

최약 사전 조건(weakest precondition, wp) 계산은 사후 조건 $Q$를 명령 $C$가 종료하여 $Q$를 만족하도록 보장하는 초기 상태의 가장 약한 술어로 바꾼다. 예를 들면 $\mathrm{wp}(\mathrm{skip},Q)=Q$, $\mathrm{wp}(x:=E,Q)=Q[E/x]$, $\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$이다. 여기서 Q[E/x]는 변수 포획을 피하며, 필요하면 묶인 변수의 이름을 바꾸어 수행하는 치환을 뜻한다. 조건 분기에서는 각 가드 아래에서 해당 분기의 증명 의무를 만족해야 한다. 반복문은 불변식의 초기화와 보존, 종료 시 조건을 검증해야 하며, 전체 정확성에는 정초 순서에서 감소하는 척도도 필요하다. 이러한 의무는 증명을 체계화하지만 임의의 프로그램을 완전히 자동 검증해 주지는 않는다. [Dijkstra, EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 호어 논리의 추론 규칙과 루프 불변식(Loop Invariant)

1. <strong>대입 공리(Assignment Axiom)</strong>: 사후조건 $Q$의 자유변수 $x$에 표현식 $E$를 역방향으로 대입한다.
   $$\frac{}{\{Q[E/x]\}\; x := E \;\{Q\}}$$
2. <strong>While 루프 규칙과 랭킹 함수(Ranking Function)</strong>:
   무한히 반복될 수 있는 루프를 유한한 논리식으로 증명하기 위해 매 반복 전후에 항상 유지되는 <strong>루프 불변식(Loop Invariant)</strong> $I$와, 매 반복마다 엄격히 감소하는 자연수 값 <strong>랭킹 함수(Loop Variant)</strong> $V \in \mathbb{N}$을 도입한다.
   $$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

1975년 다익스트라는 <strong>최약 사전조건 변환기(Weakest Precondition, $\text{wp}(C, Q)$)</strong>를 도입하여 프로그램 검증을 순수 수리논리학적 <strong>검증 조건(Verification Condition, VC)</strong> $P \implies \text{wp}(C, Q)$로 환원시켰다.

<strong>wp 규칙 요약.</strong> [원문 EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) 계산은 원하는 사후조건 $Q$에서 거꾸로 진행한다:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

루프는 불변식의 초기화, 보존, 종료 조건을 증명해야 하며, 이것만으로는 부분 정당성만 보인다. 전체 정당성에는 매 반복마다 정초적 순서에서 감소하는 척도도 필요하다. 아래 Dafny 예제의 `decreases high - low`가 그 역할을 한다. 이 증명 조건이 있다고 해서 모든 프로그램을 완전히 자동 검증할 수 있는 것은 아니다.
### 2.3 Dafny로 이진 탐색의 명세와 증명 조건 살펴보기

참고: Dafny의 `int`는 범위가 제한되지 않은 수학적 정수이므로, 이 예제만으로 고정 폭 기계 정수의 오버플로가 없다고 증명할 수는 없다. 이를 확인하려면 `bv32`나 명시적인 값 범위 제약을 모델링해야 한다. 증명은 작성된 명세와 가정에만 적용된다. 이 코드는 설명을 위한 예시이며 정적으로 검토했지만 Dafny에서 실행하지 않았다.

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int는 수학적 정수이며, 기계 오버플로는 별도로 모델링한다.
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### SMT 솔버와 심볼릭 실행

SMT 솔버는 불리언 SAT 탐색을 선형 산술, 미해석 함수의 등식, 고정 폭 비트벡터, 배열과 같은 지원되는 배경 이론으로 확장한다. DPLL(T)/CDCL(T) 구조에서는 SAT 엔진이 각 이론 전용 솔버와 협력한다. 검증 조건의 부정이 만족 불가능(`unsat`)이면 인코딩된 이론과 가정 아래에서 해당 조건이 성립한다. `sat`이면 반례 모델을 얻으며, 솔버가 `unknown`을 반환하거나 시간 제한에 도달할 수도 있다.

**심볼릭 실행**은 구체적인 값 대신 기호 입력을 사용한다. 분기마다 분기 조건 또는 그 부정을 경로 조건에 추가하고, SMT 솔버로 해당 경로가 가능한지 확인한다. 탐색한 경로를 실행할 구체적인 테스트 입력을 만들 수 있지만, 경로 수가 빠르게 늘 수 있으므로 모든 경로 탐색이 보장되지는 않는다. [Z3 문서](https://z3prover.github.io/papers/programmingz3), [KLEE 개요](https://github.com/klee/klee/blob/master/docs/overview)

## 3. 제2기둥: 모델 체킹과 시제 논리 — 동시성 및 분산 시스템의 전 상태 공간 탐색

### 3.1 크립키 구조(Kripke Structure)와 시제 논리(LTL / CTL)

시간 논리 모델 체킹은 Clarke와 Emerson의 1981년 연구, 그리고 Queille와 Sifakis의 1982년 독립 연구에서 발전했다. Clarke, Emerson, Sifakis는 모델 체킹 발전에 기여한 공로로 2007년 튜링상을 공동 수상했다. Leslie Lamport는 TLA+를 개발했으며 분산·동시성 시스템에 대한 기여로 2013년 튜링상을 받았다. 시스템은 보통 유한 상태 모델이나 유한 추상화로 표현하고, 속성은 LTL 또는 CTL로 명세한다. 검증 결과는 모델에 인코딩된 동작과 가정에 한정된다. ([Clarke and Lerda, 2007](https://www.cs.cmu.edu/~flerda/publications/clarke07model.pdf); [ACM award announcement](https://www.acm.org/binaries/content/assets/press_releases/turing-award-13b.pdf))

시스템을 크립키 구조 $M = (S, S_0, R, L)$로 모델링하고, <strong>선형 시제 논리(LTL)</strong>와 <strong>계산 트리 논리(CTL)</strong>를 사용하여 두 가지 핵심 성질을 명세한다.

1. <strong>안전성(Safety — "나쁜 일은 결코 일어나지 않는다")</strong>: 두 프로세스가 동시에 임계 구역에 들어가지 않음.
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>활성(Liveness — "좋은 일은 언젠가 반드시 일어난다")</strong>: 리소스를 요청하면 언젠가 반드시 승인됨(기아 상태 없음).
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

이 식은 진행 요구사항을 나타내지만, 그 자체로 구현의 진행을 보장하지는 않습니다. 진행이 스케줄링에 달려 있다면 관련 동작에 대한 공정성 가정을 명시해야 합니다. 그런 가정이 없으면 실행 가능한 프로세스가 끝없이 미뤄지는 경로를 모델이 허용할 수 있습니다.

이 liveness 식은 모델 안의 진행 요구를 표현하지만, 구현이 실제로 진행된다는 보장을 그 자체로 제공하지는 않는다. 진행이 스케줄링에 달려 있다면 관련 공정성 가정을 모델에 명시해야 한다. 그렇지 않으면 실행 가능한 프로세스가 무기한 미뤄지는 경로가 허용될 수 있다.

### 3.2 뷰히 오토마타(Büchi Automata), 기호 모델 체킹(BDD/IC3), 그리고 AWS의 TLA+ 혁신

<a href="https://spinroot.com/spin/Man/ltl.html">SPIN</a>과 같은 오토마톤 기반 LTL 모델 체커는 명세의 부정 $\neg \varphi$를 수리하는 <strong>뷰히 오토마타(Büchi Automaton)</strong> $A_{\neg \varphi}$를 생성한 뒤, 동기 곱 오토마타의 공집합 여부($\mathcal{L}(M \times A_{\neg \varphi}) = \emptyset$)를 검사한다. 위반 사이클이 발견되면 모델 안의 구체적인 <strong>반례 실행 경로(Counterexample Trace)</strong>를 출력한다. 실제 구현에서도 재현될지는 모델과 구현의 대응 관계에 달려 있다.

기호 모델 체킹은 BDD 같은 표현으로 상태 집합과 전이를 나타내고 각 상태를 하나씩 열거하지 않고 도달 가능성을 계산할 수 있다. 표현의 크기는 모델 구조와 변수 순서에 크게 좌우된다. 일부 문제에서는 BDD가 작지만, 다른 문제에서는 크게 늘어날 수 있으므로 일반적인 상태 수 한계나 성능 보장은 없다.

DynamoDB 복제 및 장애 허용 알고리즘에 대해 [AWS 논문](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf)은 데이터 손실로 이어질 수 있는 버그를 보고한다. 이 버그를 보여 주는 가장 짧은 반례 추적은 상위 수준 연산 35단계였다. 이는 모델과 그 가정 안에서의 추적이며, 운영 환경의 모든 동작을 모델링했다거나 테스트로는 버그를 찾을 수 없었다는 뜻은 아니다.

---

### 상태 공간 증가: BDD, BMC, k-귀납법, IC3/PDR

프로세스와 변수 수가 늘면 가능한 상태 수가 빠르게 증가할 수 있다. **이진 결정 다이어그램(BDD)**은 상태 집합을 불리언 함수로 표현한다. 표현이 작아질 수도 있지만 크기는 모델 구조와 변수 순서에 크게 좌우되며 급격히 커질 수도 있다.

**유계 모델 검사(BMC)**는 전이 관계를 한계 $k$까지 펼친 뒤 그 안에서 오류 상태에 도달하는 경로가 있는지 SAT로 묻는다. `sat`이면 반례 경로를 얻고, `unsat`이면 $k$까지 인코딩한 경로만 배제된다. 무한한 범위의 안전성을 증명하려면 완전성 한계나 별도의 증명이 필요하다. **k-귀납법**은 처음 $k$단계의 기저 사례와, 임의의 연속된 $k$개 안전 상태에서 다음 상태도 안전하다는 귀납 단계를 결합한다. 더 강한 불변식이 필요할 수도 있다.

**IC3/PDR**은 안전성 검사에 초점을 두고 SAT 질의로 귀납 절을 점진적으로 학습한다. 귀납적 불변식이나 반례 경로를 얻을 수 있다. 이 방법들은 상호 보완적이며 상태 공간 폭발을 일반적으로 없애지는 못한다. [BDD 논문](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [BMC 논문](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [SAT 기반 귀납 논문](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. 제3기둥: 추상 해석(Abstract Interpretation)과 아리안 5호 로켓 폭발의 교훈

### 4.1 1996년 6월 4일: 아리안 5 Flight 501의 사고

조사위원회 보고서에 따르면 주 엔진 점화 약 37초 뒤(이륙 후 약 30초)에 유도 및 자세 정보가 끊겼고, 발사체는 H0+39초에 공기역학적 힘으로 분해되었다. Cluster 위성 4기도 함께 손실되었다. 대기 SRI가 H0+36.7초에 먼저 정지했고 약 50밀리초 뒤 같은 원인으로 작동 SRI도 정지했다. 작동 SRI가 버스로 보낸 진단 정보를 탑재 컴퓨터가 비행 데이터로 오인해 노즐에 큰 보정 명령을 내렸다.

사고 경과와 기술적 결론은 <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">Ariane 501 조사위원회의 원문 보고서(영문 PDF)</a>에 기록되어 있다. 보고서에 따르면 아리안 4에서 물려받은 Ada 정렬 모듈이 기존 요구사항 때문에 이륙 후 약 40초 동안 계속 작동했다. 수평 속도와 관련된 BH 값을 64비트 부동소수점에서 16비트 부호 있는 정수로 변환할 때 표현 범위를 넘었다. 이 변환은 Operand Error에 대한 보호가 없었고, 이 오류로 발생한 소프트웨어 예외가 SRI를 정지시켰다.


### 4.2 추상 해석(1977)과 Airbus A340에서 Astrée가 거둔 문서화된 결과

프랑스의 <strong>파트리크 쿠조(Patrick Cousot)</strong>와 <strong>라디아 쿠조(Radhia Cousot)</strong>가 1977년에 제시한 <strong>추상 해석(Abstract Interpretation)</strong>은 아리안 5 사고보다 앞선 이론이다. 이 이론은 구체 상태 집합과 구간·팔각형·볼록 다면체 등의 추상 영역을 갈루아 연결로 잇는다. 적절한 모델과 가정이 있으면 지정한 실행 시간 안전성 속성을 증명하는 정적 분석의 기반이 된다. 이 이론만으로 아리안 5의 특정 고장을 분석기가 반드시 탐지했을 것이라 단정할 수는 없다.

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{where} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

도달 가능성을 나타내기 위해 초기 상태 집합을 $S_0$, 집합 $S$에서 한 단계 뒤 도달할 수 있는 상태를 $\operatorname{Post}(S)$라 하자. $F(S)=S_0 \cup \operatorname{Post}(S)$로 정의하면 그 최소 고정점이 도달 가능한 모든 상태다. 추상 변환이 건전하고 $a^{\#}$가 초기 상태를 포함하며 $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$를 만족하면 $a^{\#}$는 모든 도달 가능 상태를 포함한다. 와이드닝은 이러한 건전한 post-fixpoint를 유한 단계 안에 구하도록 도울 수 있지만, 결과가 최소 추상 고정점이라는 보장은 없으며 정밀도는 추상 도메인과 분석 설정에 달려 있다.

$\mathcal{B}$를 모델에서 정의한 오류 상태의 집합이라 하자. $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$이면, 분석은 모델의 의미론과 가정 아래에서 해당 상태에 도달할 수 없음을 보인다. 모델 밖의 오류까지 배제하는 것은 아니다.

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["구체 영역 C = P(Σ)"]
        S["구체 상태 집합 S"] -->|"한 단계 전이 Post"| FS["후속 상태 집합 Post(S)"]
        LFP_C["도달 가능 상태 R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["추상 영역 A (구간 / 팔각형 / 볼록 다면체 영역)"]
        A_elem["추상 상태 a#"] -->|"추상 한 단계 전이 Post#"| FA["추상 다음 상태 Post#(a#)"]
        LFP_A["건전한 추상 post-fixpoint a#에서 S₀ ⊆ γ(a#) (와이드닝 ∇으로 계산 가능)"]
    end
    S -->|"추상화 α(S)"| A_elem
    FA -->|"구체화 γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"건전한 과대 근사: R_exact ⊆ γ(a#)"| LFP_C
```

정적 분석기 <strong>Astrée</strong>는 지원되는 C 프로그램에서 지정된 런타임 오류가 없음을 증명하도록 설계되었다. 프로젝트 기록에 따르면 2003년 11월 Astrée는 Airbus A340의 주 Fly-by-Wire 비행 제어 소프트웨어(C 코드 132,000줄)를 자동 분석해 런타임 오류가 없음을 증명했다. 2.8 GHz 32비트 PC와 메모리 300 MB 환경에서 분석에는 1시간 20분이 걸렸다. 안전이 중요한 반응형 소프트웨어에서 거짓 경보가 없었던 첫 문서화 사례였다. 이 결론은 분석한 런타임 오류와 프로그램, 모델 가정에 한정되며 모든 종류의 결함이 없다는 뜻은 아니다. Astrée는 2004년부터 A380 계열의 전기 비행 제어 코드 분석으로도 확장되었다. [Astrée 프로젝트 개요](https://www.astree.ens.fr/)

---

### 4.3 수치 추상 도메인: 구간, 옥타곤, 볼록 다면체

수치 도메인은 변수 사이의 어떤 관계를 보존하는지에 따라 다르다. **구간 도메인**은 각 변수의 하한과 상한을 따로 추적한다. 단순하지만 보통 $x=y$ 같은 관계는 잃는다. **옥타곤 도메인**은 $\pm x_i \pm x_j \le c$ 형태의 제약을 표현한다. 따라서 `y := x` 뒤에 $x=y$를 보존하고 `z := x - y`에서 $z=0$을 도출할 수 있다. **볼록 다면체**는 일반 선형 부등식을 표현해 더 풍부한 관계를 나타낼 수 있다.

| 도메인 | 제약 형태 | 주요 절충점 |
| :--- | :--- | :--- |
| 구간 | $l_i \le x_i \le u_i$ | 비용이 낮지만 변수 사이 관계는 보존하지 못함 |
| 옥타곤 | $\pm x_i \pm x_j \le c$ | 변수 쌍의 관계를 보존하며 표준 DBM 폐쇄 비용은 유리수/실수 제약에서 $O(n^3)$이며, 고정밀 정수 처리는 최악의 경우 $O(n^4)$까지 이를 수 있다 |
| 볼록 다면체 | 일반 선형 부등식 | 표현력이 높지만 최악의 비용은 차원·표현·연산에 따라 지수적으로 증가할 수 있음 |

정적 분석은 보통 도달 가능한 상태의 안전한 상위 근사를 계산하므로 오탐 경고가 생길 수 있다. 결론은 분석한 속성, 모델, 가정의 범위에 한정된다. [옥타곤 도메인 논문](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [볼록 다면체 계산 비용에 관한 논문](https://doi.org/10.1016/j.entcs.2018.03.004)

루프 분석에서는 고정점을 근사하기 위해 추상 상태를 반복 계산한다. <strong>와이딩(widening, ∇) 연산자</strong>는 증가하는 수열을 외삽해 수렴을 앞당기며 유한한 단계 안에 sound한 post-fixpoint에 도달하게 한다. narrowing은 정밀도를 높일 수 있지만 결과는 연산자와 반복 순서에 따라 달라지고, 일반적으로 가장 작은 추상 고정점이라고 보장되지 않는다. [Cousot와 Cousot의 1977년 원논문](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

계산 비용도 다르다. 옥타곤 도메인의 표준 Difference Bound Matrix(DBM) 폐쇄 연산은 유리수/실수 제약에서 $O(n^3)$이며, 고정밀 정수 처리는 최악의 경우 $O(n^4)$가 될 수 있다. 볼록 다면체 연산은 차원에 따라 최악의 경우 지수 복잡도를 가지며, 실제 비용은 표현 방식과 연산에 따라 달라진다. 실제 비용은 표현 방식과 연산에 따라 달라진다.

## 5. 대화형 정리 증명과 검증된 소프트웨어 시스템

Curry-Howard 대응은 Coq/Rocq와 Lean 4 같은 종속 타입 시스템에 직접 적용되어 명제는 타입에, 증명은 항(term)에 대응한다. 반면 Isabelle/HOL은 LCF 스타일의 추론 아키텍처를 따른다. 아래 CompCert와 seL4 사례는 형식화된 명세 안에서 증명된 속성을 보여 준다.

Coq/Rocq의 핵심 언어는 <strong>Calculus of Inductive Constructions(CIC)</strong>이며, Lean 4 커널은 귀납형을 추가한 <strong>Calculus of Constructions</strong>의 한 변형을 검사한다. 두 시스템 모두 종속 타입 이론에 기반한다(<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">Rocq 명세</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean 커널 참고문서</a>).
1. <strong>CompCert (Xavier Leroy, INRIA)</strong>: Coq로 검증한 C 컴파일러. Csmith 시험(PLDI 2011)에서 CompCert의 검증된 middle-end에서는 잘못된 코드를 생성하는 오류가 발견되지 않았고 GCC와 LLVM에서는 오류가 발견되었다. 이는 검사한 부분에 한정된 시험 결과이며 모든 결함이 없다는 일반적 보증은 아니다. 3년간의 테스트에서 저자들은 이전에 알려지지 않은 컴파일러 버그 325건 이상을 개발자에게 보고했다. [Csmith 연구(PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong>: 최초 증명은 검증 대상 C 구현이 추상 명세를 따른다는 것을 보였다. 당시 약 7,500줄의 C가 증명 범위에 포함되었고 컴파일러, 어셈블리, 부트 코드, 하드웨어의 정확성은 가정했다. 이후 특정 구성과 플랫폼에 대해 바이너리 및 보안 증명이 추가되었으며, 모든 seL4 빌드에 일괄 적용되는 것은 아니다. [CompCert 문서](https://compcert.org/doc/), [2009년 seL4 논문](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [검증 범위](https://sel4.org/Verification/proofs.html), [증명 통계](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| 검증 패러다임 | 수학적 기반 | 대표 도구 및 언어 | 자동화 수준 | 산업계 대표 적용 사례 | 핵심 강점 및 트레이드오프 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. 연역적 검증</strong> | 호어 논리, 최약 사전조건 $\text{wp}$, SMT 솔버 | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | 반자동 (불변식 제공 시 SMT가 자동 증명) | 암호 라이브러리, 항공 관제, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (Dafny로 검증)</a> 및 <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (Dafny 모델 증명, Rust 구현과 차등 테스트) | 형식 명세에 대해 지정된 기능적 속성을 증명할 수 있다. 결론은 명세와 가정에 의존하며, 루프 불변식이 필요한 경우가 많다. |
| <strong>2. 모델 체킹</strong> | Kripke 구조, 시제 논리 (LTL/CTL), 뷰히 오토마타, BDD | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | 유한 상태 모델과 검사할 속성을 지정한 뒤 탐색은 자동으로 진행된다 (<a href="https://spinroot.com/spin/Man/Manual.html">SPIN 공식 매뉴얼</a>) | <strong>AWS S3 / DynamoDB</strong>, Paxos/Raft 프로토콜, CPU 회로 | 분석한 모델 안에서 구체적인 반례 경로를 생성할 수 있다. 구현에서 실제로 발생하는지는 모델의 대응 관계에 달려 있으며, 상태 폭발은 여전히 한계다. |
| <strong>3. 추상 해석</strong> | 완비 격자, 갈루아 연결, 고정점 근사 | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | 지원되는 속성은 자동 분석; 가정과 경보 검토 필요 | Airbus A340 비행 제어 분석, 이후 A380 코드 분석으로 확장 | 대규모 프로그램의 지정된 안전 속성을 분석하며 근사로 거짓 경보가 생길 수 있다. |
| <strong>4. 대화형 정리 증명</strong> | Coq/Rocq·Lean 4: Curry-Howard 대응 / 종속 타입 이론<br>Isabelle/HOL: 고차 논리(HOL) / LCF 스타일 추론 | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq·Lean은 작은 커널로 증명 항을 검사하고, Isabelle/HOL은 신뢰된 LCF 추론 규칙을 사용 | CompCert, seL4의 검증된 속성, 그리고 <a href="https://project-everest.github.io/record/">Project Everest의 TLS 1.3 레코드 계층</a> | 가정 아래 명세된 속성을 보장하며 증명 작성 비용이 크다. |

대규모 언어 모델(LLM)은 코드, 불변식, 증명 전략의 후보를 제안할 수 있지만 오류가 있을 수 있다. 형식 검증기는 형식화된 명제와 가정에 대해 결과를 검사하며, 모든 결함이 없음을 보장하지는 않는다.

seL4의 초기 기능 정확성 증명에는 약 20인년이 들었으며, 여기에는 연구와 형식 언어 프레임워크, 증명 도구·자동화, 라이브러리 개발이 포함된다. seL4 팀은 설계·문서화·구현·검증을 포함한 프로젝트 전체에 약 25인년이 들었다고 보고했다. 이는 해당 프로젝트의 역사적 수치이지 일반적인 비용 추정치는 아니다. [2009년 seL4 원논문](https://trustworthy.systems/publications/nicta_full_text/3783.pdf), [증명 통계](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

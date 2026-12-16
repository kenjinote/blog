---
title: "대각화와 조르단 표준형: 복잡한 행렬을 극한까지 단순하게 표현하는 분류법"
description: "선형대수학의 대각화와 대각화할 수 없는 행렬을 위한 조르단 표준형에 대해 직관적인 의미부터 수학적 정의, 그리고 응용까지 상세하게 해설합니다."
slug: "diagonalization-and-jordan-normal-form"
date: "2026-09-20T14:50:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "matrix", "eigenvalue", "jordan-normal-form"]
---

## 머리말

선형대수학을 배우는 과정에서 많은 사람이 직면하는 큰 벽 중 하나가 바로 **대각화**와 **조르단 표준형**입니다. 행렬은 공간의 변형(선형 변환)을 기술하는 강력한 도구이지만, 그 형태 그대로는 성질을 파악하기 어려운 경우가 많습니다. 이 글에서는 복잡한 행렬을 극한까지 단순하게 표현하기 위한 대각화와, 대각화할 수 없는 행렬을 구제하는 조르단 표준형에 대해 자세히 알아봅니다.

## 행렬이란 무엇인가: 변환으로서의 관점

행렬 $n \times n$은 선형 변환을 나타냅니다. 그러나 이 변환은 현재 채택하고 있는 '기저(basis)'에 의존하는 표현일 뿐입니다. 적절한 새로운 기저를 선택함으로써 행렬 표현은 극적으로 단순해질 수 있습니다.

```mermaid
graph TD
    A["원래 기저에서의 행렬 $A$"] -->|"기저 변환 행렬 $P$"| B["새로운 기저에서의 행렬 $B = P^{-1}AP$"]
    B -->|"계산 실행"| C["새로운 기저에서의 결과"]
    C -->|"역변환 $P$"| D["원래 기저에서의 결과"]
```

## 대각화의 기본 개념

### 직관적 이해

행렬 $A$가 대각화 가능하다는 것은, 적절한 시점(새로운 기저)에서 보면 그 행렬이 나타내는 변환이 '각 좌표축을 따른 단순한 신축(늘어나고 줄어듦)'에 불과하다는 것을 의미합니다.

### 수학적 정의

$n \times n$ 행렬 $A$가 대각화 가능하다는 것은, 가역행렬 $P$가 존재하여 다음을 만족하는 대각행렬 $D$를 만들 수 있음을 의미합니다:

$$
P^{-1} A P = D
$$

여기서 $D$의 대각 성분은 $A$의 **고윳값** $\lambda_i$이며, $P$의 각 열벡터는 대응하는 **고유벡터** $\mathbf{v}_i$입니다.

필요충분조건은 고려하는 체 위에서 $n$개의 선형독립 고유벡터를 갖는 것입니다.

## 대각화의 구체적인 계산 예

### 3차 정방행렬의 예

$$
A = \begin{pmatrix}
4 & -1 & 6 \\
2 & 1 & 6 \\
2 & -1 & 8
\end{pmatrix}
$$

**1단계: 고윳값 계산**
특성방정식을 풀면:

$$
\det\begin{pmatrix}4-\lambda&-1&6\\2&1-\lambda&6\\2&-1&8-\lambda\end{pmatrix}=-(\lambda-2)^2(\lambda-9)=0
$$

따라서 고윳값은 $\lambda=2$ (대수적 중복도 2)와 $\lambda=9$입니다.

**2단계: 고유벡터 계산**
$\lambda = 2$일 때:
$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} -3 \\ 0 \\ 1 \end{pmatrix}
$$
$\lambda = 9$일 때:
$$
\mathbf{v}_3 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
$$

**3단계: 대각화 실행**
$P = (\mathbf{v}_1 \ \mathbf{v}_2 \ \mathbf{v}_3)$로 두면:
$$
P^{-1} A P = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 9
\end{pmatrix}
$$

## 왜 대각화할 수 없는 행렬이 존재하는가?

대수적 중복도는 특성다항식에서 고윳값이 근으로 나타나는 횟수이고, 기하학적 중복도는 대응하는 고유공간의 차원입니다. 다음 관계가 성립합니다:
$$
1 \leq \text{기하학적 중복도} \leq \text{대수적 중복도}
$$
기하학적 중복도가 대수적 중복도보다 엄밀히 작을 경우, 행렬은 충분한 수의 고유벡터를 가지지 못해 대각화할 수 없습니다.

### 대각화할 수 없는 구체적 예

$$
B=\begin{pmatrix}1&1\\0&1\end{pmatrix}
$$

고윳값 $\lambda=1$의 대수적 중복도는 2입니다. $(B-I)\mathbf{x}=\mathbf{0}$을 풀면 $x_2=0$이므로 고유벡터는 $(1,0)^T$의 배수뿐입니다. 기하학적 중복도는 1이고, $B$는 대각화할 수 없습니다.

$$
(B-I)\mathbf{x}=\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}
$$

## 조르단 표준형의 이론

복소수체 위에서(더 일반적으로 특성다항식이 기저체 위에서 일차식으로 분해될 때) **조르단 표준형**은 대각화할 수 없는 행렬도 포함하는 표준 유사형입니다.

### 조르단 블록의 정의
$$
J_k(\lambda) = \begin{pmatrix}
\lambda & 1 & 0 & \cdots & 0 \\
0 & \lambda & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & 1 \\
0 & 0 & \cdots & 0 & \lambda
\end{pmatrix}
$$

### 일반화된 고유벡터
다음을 만족하는 벡터를 일반화된 고유벡터라고 합니다:
$$
(A - \lambda I)^k \mathbf{v} = \mathbf{0} \quad \text{및} \quad (A - \lambda I)^{k-1} \mathbf{v} \neq \mathbf{0}
$$

조르단 사슬의 벡터들은 다음 관계도 만족합니다:

$$
(A-\lambda I)\mathbf{v}_k=\mathbf{v}_{k-1},\quad (A-\lambda I)\mathbf{v}_{k-1}=\mathbf{v}_{k-2},\quad \dots,\quad (A-\lambda I)\mathbf{v}_2=\mathbf{v}_1
$$

여기서 $\mathbf{v}_1$은 보통의 고유벡터입니다.

## 조르단 표준형 유도 예

$B$의 고유벡터 $\mathbf{v}_1=(1,0)^T$에서 일반화된 고유벡터 $\mathbf{v}_2$를 구하려면 $(B-I)\mathbf{v}_2=\mathbf{v}_1$을 풉니다:

$$
\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}
$$

$y=1$이고 $x$는 임의입니다. $x=0$을 고르면 $\mathbf{v}_2=(0,1)^T$입니다. $P=(\mathbf{v}_1\ \mathbf{v}_2)=I$이므로 $P^{-1}BP=B$이고, $B$는 이미 하나의 조르단 블록입니다.

## 응용: 선형 미분방정식과 행렬 지수 함수

### 행렬 지수 함수 $e^{At}$의 정의

시스템 $\frac{d\mathbf{x}}{dt}=A\mathbf{x}$의 해는 $\mathbf{x}(t)=e^{At}\mathbf{x}(0)$이며, 행렬 지수 함수는 다음 테일러 급수로 정의됩니다.

$$
e^{At}=I+At+\frac{1}{2!}(At)^2+\frac{1}{3!}(At)^3+\cdots
$$

### 조르단 표준형을 사용한 $e^{At}$ 계산

대각화 가능하여 $A=PDP^{-1}$이면:
$$
e^{At} = P e^{Dt} P^{-1}
$$

크기 $k$인 조르단 블록의 지수 함수는 다음과 같습니다:

$$
e^{J_k(\lambda)t}=e^{\lambda t}\begin{pmatrix}
1&t&\frac{t^2}{2!}&\cdots&\frac{t^{k-1}}{(k-1)!}\\
0&1&t&\cdots&\frac{t^{k-2}}{(k-2)!}\\
\vdots&\vdots&\ddots&\ddots&\vdots\\
0&0&\cdots&1&t\\
0&0&\cdots&0&1
\end{pmatrix}
$$

이 결과는 미분방정식 해에 $te^{\lambda t}$와 $t^2e^{\lambda t}$ 같은 세큘러 항이 나타나는 이유를 보여주며, 공명이나 임계 감쇠와 같은 현상을 설명합니다.

## 케일리-해밀턴 정리와 최소다항식

모든 $n$차 정사각행렬 $A$는 특성다항식 $p(\lambda)=\det(\lambda I-A)$를 만족하여 $p(A)=0$ (영행렬)이 됩니다. 이를 **케일리-해밀턴 정리**라고 합니다.

**최소다항식** $m(\lambda)$은 $m(A)=0$을 만족하는 최고차항 계수가 1인 다항식 중 차수가 가장 작은 것입니다. 특성다항식이 기저체 위에서 일차식으로 분해될 때, $A$가 대각화 가능한 것과 $m$이 서로 다른 일차식의 곱인 것은 동치입니다. 조르단 표준형에서 $(\lambda-\lambda_i)$의 지수는 고윳값 $\lambda_i$에 대응하는 가장 큰 조르단 블록의 크기와 같습니다.

## 대각화와 특이값 분해(SVD)의 차이

대각화 $A=PDP^{-1}$는 정사각행렬에 적용되며 행렬의 거듭제곱과 지수 함수 계산에 유용합니다. 반면 [특이값 분해](/ko/p/singular-value-decomposition/) $A=U\Sigma V^*$는 모든 $m\times n$ 행렬에 적용됩니다. 복소수체에서 $U,V$는 유니터리 행렬이고 $\Sigma$는 대각에 음이 아닌 특이값을 갖는 직사각 행렬입니다. 실수 행렬에서는 두 인자가 직교행렬이며 $V^*=V^T$입니다. SVD는 유니터리(실수의 경우 직교) 기저변환과 스케일링으로 변환을 분해하며 데이터 압축과 의사역행렬 계산에 쓰입니다.

```mermaid
graph LR
    A["임의의 행렬 $A$"] -->|"SVD"| B["$U \Sigma V^*$"]
    B -->|"복소수에서는 유니터리, 실수에서는 직교행렬로 분해 가능"| C["데이터 분석 및 압축"]
    D["정방행렬 $A$"] -->|"대각화"| E["$P D P^{-1}$"]
    E -->|"반복 계산에 최적"| F["동역학계 및 미분방정식"]
```

## 동역학계와 [마르코프 연쇄](https://kenji.blog/ko/p/markov-chain/)에 대한 응용

이산 동역학계에서 상태가 $\mathbf{x}_{k+1}=A\mathbf{x}_k$로 주어지면 $k$단계 뒤에는 $\mathbf{x}_k=A^k\mathbf{x}_0$입니다. $A=PDP^{-1}$로 대각화할 수 있다면:

$$
A^k=PD^kP^{-1}
$$

$D^k$는 대각 성분을 각각 $k$제곱하면 됩니다. 고윳값의 절댓값과 단위원 위 고윳값의 중복도는 장기 거동을 분석하는 데 도움이 됩니다. PageRank와 같은 확률 과정에서는 고유벡터 분석과 반복법이 유용할 수 있지만, 구현에 행렬 대각화가 반드시 필요한 것은 아닙니다.

## 양자역학에서 대각화의 의미

양자역학의 물리적 관측량은 에르미트 행렬로 표현됩니다. 에르미트 행렬은 실수 고윳값을 가지며 유니터리 행렬로 대각화할 수 있습니다. 해밀토니안을 대각화하면 계의 에너지 고유상태를 구할 수 있습니다.

## 현대 제어이론의 가제어성과 가관측성

선형 시불변(LTI) 시스템은 상태공간에서 다음과 같이 표현됩니다:

$$
\frac{d\mathbf{x}}{dt}=A\mathbf{x}+B\mathbf{u}
$$
$$
\mathbf{y}=C\mathbf{x}+D\mathbf{u}
$$

$A$가 대각화 가능하면 기저를 바꾸어 서로 독립적인 모드로 나타낼 수 있습니다. 결함이 있는 시스템을 조르단 표준형으로 나타내면 각 조르단 사슬 안에 결합이 남습니다. 이러한 모드 표현은 어떤 입력이 각 모드에 영향을 미치는지(**가제어성**), 어떤 모드가 출력에서 관측되는지(**가관측성**) 분석하는 데 도움이 됩니다.

## 프로그래밍을 통한 수치 계산

```python
import numpy as np
from scipy.linalg import schur, eigvals

# 실수 성분을 갖는 4×4 행렬
A = np.array([[5, 4, 2, 1],
              [0, 1, -1, -1],
              [-1, -1, 3, 0],
              [1, 1, -1, 2]])

# 고윳값
eigenvalues = eigvals(A)
print("고윳값:", eigenvalues)

# 복소 Schur 형식에서 Z는 유니터리이고 T는 상삼각행렬입니다.
# 수치 계산에서는 Jordan 표준형 계산보다 Schur 분해를 주로 사용합니다.
T, Z = schur(A, output='complex')
print("상삼각행렬 T:")
print(np.round(T, 4))
```

## 결론
[대각화와 조르단 표준형](https://kenji.blog/ko/p/diagonalization-and-jordan-normal-form/)은 복잡한 시스템의 행동을 명확하게 파악할 수 있도록 해주는 수학적 기초입니다.

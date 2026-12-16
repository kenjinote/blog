---
title: "어느 두 장을 뽑아도 공통 그림이 딱 하나뿐인 카드는 어떻게 만들까: 유한기하학의 세계"
description: "도블과 유한사영평면의 수학: 파노 평면, 유한체, 조합 설계, 6차와 10차 평면의 비존재 증명, 그리고 12차 평면의 미해결 문제."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "수학"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

동그란 틴케이스에 담긴 세계적인 베스트셀러 파티 게임 <strong>『도블(Dobble, 북미명: Spot It!)』</strong>을 해본 적이 있는가? 규칙은 놀라울 정도로 간단하다. 둥근 카드마다 눈사람, 열쇠, 선글라스, 닻, 하트, 공룡 같은 다채로운 그림(기호)이 <strong>한 장당 8개씩</strong> 서로 다른 크기와 각도로 그려져 있다. 카드 더미에서 임의의 두 장을 뒤집어 놓았을 때, 두 카드에 공통으로 그려진 그림을 가장 먼저 찾아 이름을 외치는 사람이 승리한다.

이 게임을 처음 접한 사람들은 누구나 강렬한 수학적 경이로움을 느낀다. 바로 <strong>"카드 더미에서 어떤 두 장을 뽑아 비교하더라도 공통된 그림이 반드시 존재하며, 그것도 정확히 단 1개만 존재한다"</strong>는 사실이다. 공통 그림이 2개 이상 겹치는 일도 없고, 아예 없는 일도 절대 일어나지 않는다.

이 작은 통에는 <strong>유한사영기하학</strong>, <strong>유한체($\mathbb{F}_q$)</strong>, <strong>조합 설계 이론</strong>이 만나는 흥미로운 수학이 담겨 있다. 완전한 사영평면의 구성 문제는 오일러의 36장교 문제와 브룩-라이저-초울라 정리, 10차 사영평면이 존재하지 않는다는 증명, 그리고 아직 풀리지 않은 12차 평면의 존재 문제로 이어진다.

---

## 제1장: 『도블(Spot It!)』 틴케이스 속에 숨겨진 3가지 수학적 미스터리

뒤에서 구성할 7차 완전 사영평면은 57종류의 그림을 사용한다. 그러나 카드 쌍의 일치 규칙만으로 그림의 수가 57개로 정해지는 것은 아니다. 이 57종류에서 8개를 골라 만들 수 있는 후보 카드 수는 다음과 같다.

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1,652,411,475$$

후보 카드는 <strong>약 16억 5,241만 가지</strong>다. 이 가운데 서로 일치 조건을 만족하는 카드 집합을 고르는 일은 조합적 탐색 문제이며, 대수적 구성은 전체 구조를 직접 제시한다. 여기서 세 가지 근본적인 수수께끼가 떠오른다.

1. <strong>첫 번째 수수께끼(7차 완전 사영평면)</strong>: 이 평면에는 카드와 그림이 각각 <strong>57개</strong> 있다. 조사한 자료로는 시판 도블에 55장이 들어 있는 이유를 확인할 수 없다.
2. <strong>두 번째 수수께끼(대수적 설계 알고리즘)</strong>: 시행착오 없이 단번에 57장의 카드 구성을 뽑아내는 대수적 공식은 무엇인가?
3. <strong>세 번째 수수께끼(완전 사영평면의 존재)</strong>: 왜 2, 3, 4, 5, 7차 평면은 존재하지만 6차와 10차 사영평면은 존재하지 않는다고 증명되었을까? 이 결과는 완전 사영평면에 관한 것이며, 임의의 카드 쌍마다 공통 그림이 하나뿐인 모든 카드 모음에 관한 것은 아니다.

---

## 제2장: 유클리드 기하학에서 사영기하학으로 —— 무한원점과 쌍대성의 마법

### 2.1 평행선이라는 '예외'를 제거하다

우리가 학교에서 배우는 유클리드 평면 기하학($\mathbb{R}^2$)에서는 다음 두 성질이 성립한다.
- <strong>성질 A</strong>: 서로 다른 두 점을 지나는 직선은 <strong>오직 하나</strong> 존재한다.
- <strong>성질 B'</strong>: 서로 다른 두 직선은 <strong>오직 한 점</strong>에서 만난다——<em>단, 두 직선이 평행할 때는 만나지 않는다.</em>

15세기 르네상스 시대의 원근법 화가들과 17세기 프랑스 수학자 <strong>지라르 데자르그(Girard Desargues)</strong>, 19세기의 <strong>장빅토르 퐁슬레(Jean-Victor Poncelet)</strong>는 지평선 위의 <strong>소실점(Vanishing Point)</strong> 개념을 수학으로 끌어올려 평행선의 예외를 제거했다.

1. <strong>무한원점(Point at Infinity)의 추가</strong>: 같은 기울기 $m$을 갖는 모든 평행선 다발에 대해 새로운 이상점 $P_\infty(m)$을 하나씩 추가하고, 기울기 $m$인 모든 직선이 $P_\infty(m)$을 지난다고 약속한다(수직선 다발은 $P_\infty(\infty)$를 지난다).
2. <strong>무한원직선(Line at Infinity)의 추가</strong>: 모든 방향의 무한원점 $\{P_\infty(m)\}$을 하나로 묶어 지나는 새로운 직선 $\ell_\infty$(지평선)를 한 줄 추가한다.

이제 평행했던 두 직선도 무한원점 $P_\infty(m)$에서 정확히 한 번 만나며, <strong>'평행'이라는 예외가 완전히 사라져 모든 두 직선이 예외 없이 단 한 점에서 교차하게 된다!</strong>

### 2.2 사영평면의 3가지 공리와 쌍대 원리(Principle of Duality)

점의 집합 $\mathcal{P}$, 직선의 집합 $\mathcal{L}$, 결합 관계 $\mathcal{I} \subset \mathcal{P} \times \mathcal{L}$로 이루어진 구조 $(\mathcal{P}, \mathcal{L}, \mathcal{I})$가 다음 세 공리를 만족할 때 이를 <strong>사영평면(Projective Plane)</strong>이라 부른다.

- <strong>공리 P1</strong>: 임의의 서로 다른 두 점 $P, Q \in \mathcal{P}$를 동시에 지나는 직선 $\ell \in \mathcal{L}$이 <strong>유일하게</strong> 존재한다.
- <strong>공리 P2</strong>: 임의의 서로 다른 두 직선 $\ell_1, \ell_2 \in \mathcal{L}$이 동시에 지나는 교점 $P \in \mathcal{P}$가 <strong>유일하게</strong> 존재한다.
- <strong>공리 P3(비퇴화 공리)</strong>: 어느 세 점도 한 직선 위에 놓이지 않는 <strong>점 네 개가 존재한다</strong>.

공리 P1과 P2에서 '점'과 '직선'이라는 단어를 서로 맞바꾸어도 명제가 그대로 성립하는데, 이를 <strong>쌍대 원리(Principle of Duality)</strong>라고 한다. 이를 도블에 그대로 번역하면 놀라운 일치가 드러난다.

| 사영기하학의 개념 | 해석 A (표준 번역) | 해석 B (쌍대 번역) |
| :--- | :--- | :--- |
| <strong>점 $P \in \mathcal{P}$</strong> | <strong>그림(기호)</strong> | <strong>카드</strong> |
| <strong>직선 $\ell \in \mathcal{L}$</strong> | <strong>카드(그림들의 집합)</strong> | <strong>그림(그 그림이 그려진 카드들의 집합)</strong> |
| <strong>결합 $(P, \ell) \in \mathcal{I}$</strong> | 그림 $P$가 카드 $\ell$에 그려져 있다 | 카드 $P$에 그림 $\ell$이 그려져 있다 |
| <strong>공리 P2의 의미</strong> | <strong>임의의 두 카드는 공통 그림을 정확히 1개만 공유한다</strong> | 임의의 두 그림은 함께 그려진 카드가 정확히 1장뿐이다 |
| <strong>공리 P1의 의미</strong> | 임의의 두 그림은 함께 그려진 카드가 정확히 1장뿐이다 | <strong>임의의 두 카드는 공통 그림을 정확히 1개만 공유한다</strong> |

```mermaid
flowchart TD
    subgraph Affine["1. 고전 유클리드 / 아핀 평면"]
        A1["서로 다른 2개의 점은 유일한 1개의 직선을 결정"]
        A2["평행한 두 직선은 만나지 않음 (비대칭적 예외)"]
    end

    subgraph Completion["2. 사영 완비화 (데자르그 1639 & 퐁슬레 1822)"]
        B1["기울기 m인 각 평행선 다발에 무한원점 P_inf(m) 추가"]
        B2["모든 무한원점을 잇는 무한원직선 l_inf 추가"]
    end

    subgraph Projective["3. 유한사영평면 (P, L, I)의 공리계"]
        C1["공리 P1: 임의의 두 점은 유일한 직선을 공유"]
        C2["공리 P2: 임의의 두 직선은 유일한 점에서 교차"]
        C3["공리 P3: 어느 세 점도 한 직선 위에 없는 4점 존재"]
    end

    subgraph Dobble["4. 『도블 (Spot It!)』 카드 게임으로의 번역"]
        D1["점 P  <--->  그림 (심볼)"]
        D2["직선 l  <--->  카드 (그림들의 부분집합)"]
        D3["어느 두 카드를 뽑아도 정확히 단 하나의 그림에서 교차!"]
    end

    Affine --> Completion
    Completion --> Projective
    Projective --> Dobble
```

---

## 제3장: 위수 $n$의 유한사영평면 개수 정리와 '파노 평면 $PG(2,2)$'

### 3.1 총 카드 수 공식 $N = n^2 + n + 1$의 엄밀한 유도

> <strong>정리 3.1 (유한사영평면의 개수 정리)</strong>:
> 임의의 유한사영평면 $(\mathcal{P}, \mathcal{L}, \mathcal{I})$에는 <strong>위수(Order)</strong>라 불리는 자연수 $n \ge 2$가 존재하여 다음을 만족한다.
> 1. 모든 직선은 정확히 <strong>$k = n + 1$개의 점</strong>을 포함한다(카드 한 장당 $n+1$개의 그림).
> 2. 모든 점은 정확히 <strong>$r = n + 1$개의 직선</strong> 위에 놓인다(그림 하나당 $n+1$장의 카드에 등장).
> 3. 전체 점의 개수와 전체 직선의 개수는 같으며 다음과 같다.
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>【증명 핵심】</strong>:
두 직선 $\ell_1, \ell_2$ 밖의 한 점 $O$를 중심으로 사영 대응 $X \mapsto Y$를 잡으면 전단사(일대일 대응)가 되어 모든 직선 위의 점의 개수가 $k = n + 1$로 일정함을 알 수 있다.
이제 기준점 $P_0 \in \mathcal{P}$ 하나를 고정하자. 평면 위의 $P_0$가 아닌 모든 점 $Q$는 공리 P1, P2에 의해 '$P_0$를 지나는 $n + 1$개의 직선' 중 정확히 하나 위에만 놓인다. 각 직선에는 $P_0$를 제외하고 $n$개의 점이 있으므로, 전체 점의 개수는 다음과 같이 분할된다.

$$|\mathcal{P}| = \underbrace{1}_{\text{기준점 } P_0} + \underbrace{(n + 1)}_{P_0\text{를 지나는 직선 수}} \times \underbrace{n}_{\text{각 직선 위 } P_0 \text{ 이외의 점 수}} = n^2 + n + 1 \quad \blacksquare$$

도블 한 장에는 그림이 $k = 8$개 있다. 이를 완전한 사영평면으로 구성할 경우 위수는 $n = k - 1 = 7$이고, 그 평면의 카드와 그림 수는 다음과 같다.

$$N = 7^2 + 7 + 1 = 49 + 7 + 1 = 57\text{장 (57종류의 그림)}$$

### 3.2 최소의 유한기하: 파노 평면 $PG(2, 2)$ ($n = 2$, 7장짜리 미니 도블)

$n = 2$일 때 우리는 1892년 이탈리아 수학자 <strong>지노 파노(Gino Fano)</strong>가 발견한 세계 최소의 사영평면 <strong>파노 평면(Fano Plane, $PG(2, 2)$)</strong>을 얻는다($k = 3$개 그림, 총 $N = 2^2 + 2 + 1 = 7$장).
#### 방법 A: $\mathbb{F}_2^3$의 0이 아닌 벡터

영벡터를 제외한 7개 벡터를 점으로 둔다. 서로 다른 두 점 $u,v$가 주어지면, 같은 직선 위의 세 번째 점은 $w=u\oplus v$로 정해진다.

#### 방법 B: 순환 차집합 $\{1, 2, 4\} \pmod 7$

7개 그림에 $0\sim6$을 붙이고 첫 카드를 $\ell_0=\{1,2,4\}$로 잡는다. 서로 다른 원소의 차가 0이 아닌 나머지 $1\sim6$을 각각 한 번씩 이루므로, 순환 이동하면 7장의 카드가 완성된다.

| 카드 번호 | 순환 이동 $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | 카드에 그려진 3개 그림 | 파노 평면 다이어그램에서의 기하학적 형태 |
| :---: | :---: | :---: | :--- |
| <strong>카드 $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | 정삼각형의 외곽 변 1 |
| <strong>카드 $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | 정삼각형의 외곽 변 2 |
| <strong>카드 $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | 정삼각형의 외곽 변 3 |
| <strong>카드 $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | 꼭짓점과 대변 중점을 잇는 중선 1 |
| <strong>카드 $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | 꼭짓점과 대변 중점을 잇는 중선 2 |
| <strong>카드 $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | 꼭짓점과 대변 중점을 잇는 중선 3 |
| <strong>카드 $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>세 변의 중점을 지나는 내접원 (일곱 번째 직선!)</strong> |

---

## 제4장: 갈루아 체 $\mathbb{F}_q$ 위의 동차좌표와 57장 『도블($n=7$)』의 완전 설계

### 4.1 갈루아 체(유한체) $\mathbb{F}_q$와 소수 거듭제곱 법칙

일반적인 위수 $n = q$에서 사영평면 $PG(2, q)$를 대수적으로 건설하려면 사칙연산(0이 아닌 원소의 나눗셈 포함)이 닫혀 있는 유한 집합, 즉 <strong>에바리스트 갈루아(Évariste Galois)</strong>의 이름을 딴 <strong>갈루아 체 $\mathbb{F}_q = GF(q)$</strong>가 필요하다.

> <strong>정리 4.1 (갈루아 체의 존재 정리)</strong>:
> 원소 개수가 $q$개인 유한체 $\mathbb{F}_q$가 존재할 필요충분조건은 $q$가 <strong>소수 $p$의 거듭제곱(Prime Power)</strong>인 것이다.
> $$q = p^r \quad (p\text{는 소수}, \; r \in \{1, 2, 3, \dots\})$$
> $q = p$가 소수일 때는 $\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$(모듈러 $p$ 연산)이고, $q = 4, 8, 9$ 같은 합성 소수 거듭제곱일 때는 기약다항식 몫환 $\mathbb{F}_p[x]/(f(x))$로 구성된다. 반면 $q = 6, 10, 12, 14, \dots$처럼 소수 거듭제곱이 아닐 때는 유한체 $\mathbb{F}_q$가 <strong>절대로 존재하지 않는다!</strong>

### 4.2 동차좌표 $[x : y : z]$와 도블($q = 7$)의 57장 완전 레시피

3차원 벡터 공간 $\mathbb{F}_q^3 \setminus \{\mathbf{0}\}$에서 상수배 동치관계 $(x,y,z) \sim (\lambda x, \lambda y, \lambda z)$($\lambda \in \mathbb{F}_q^\times$)로 묶은 <strong>동차좌표 $[x : y : z]$</strong>는 총 $\frac{q^3-1}{q-1} = q^2 + q + 1$개의 점을 만들고, 선형방정식 $ax + by + cz = 0$은 $q^2 + q + 1$개의 직선(카드)을 만든다. 3차원 공간의 서로 다른 2차원 부분공간은 1차원에서 만나므로 사영평면의 두 직선은 점 하나에서 교차한다.

### 4.3 위수 7의 완전 구성

도블($q = 7$, $\mathbb{F}_7 = \{0, 1, 2, 3, 4, 5, 6\} \pmod 7$)의 57개 그림과 57장 카드는 다음과 같이 분해된다.
#### 57개의 그림(점)

- <strong>57개의 그림(점)</strong>: $z \neq 0$을 정규화한 <strong>49개의 아핀 격자점</strong> $P_{x,y} = [x : y : 1]$ ($x, y \in \mathbb{F}_7$) + $z = 0$인 <strong>8개의 무한원점</strong> $I_m = [1 : m : 0]$ ($m \in \mathbb{F}_7$) 및 $I_\infty = [0 : 1 : 0]$.
#### 57장의 카드(직선)

- <strong>57장의 카드(직선)</strong>:
  1. <strong>49장의 사선·수평선 카드 $L_{m,b}$</strong>: 직선 $y \equiv mx + b \pmod 7$ 위의 격자점 7개 + 무한원점 $I_m$ (총 8개 그림).
  2. <strong>7장의 수직선 카드 $V_c$</strong>: 직선 $x \equiv c \pmod 7$ 위의 격자점 7개 + 수직 무한원점 $I_\infty$ (총 8개 그림).
  3. <strong>1장의 무한원직선 카드 $L_\infty$</strong>: 8개의 무한원점 $\{I_0, \dots, I_6, I_\infty\}$를 모두 모은 지평선 카드.

(또는 <strong>싱어의 정리(Singer's Theorem, 1938)</strong>에 의해 모듈러 57의 순환 차집합 $D = \{0, 1, 3, 13, 32, 36, 43, 52\} \pmod{57}$에 $+1 \pmod{57}$씩 더해 57장을 즉시 생성할 수도 있다!)

### 4.4 왜 시판 도블은 55장일까?

<strong>왜 시판용 도블은 57장이 아니라 55장일까?</strong>
확인한 자료로는 시판용 도블이 55장인 이유를 알 수 없다. 위수 7 사영평면의 직선 57개 중 임의의 두 직선을 제거해도 남은 직선들은 쌍마다 정확히 한 점에서 만난다. 다만 이 사실만으로 상업용 게임이 그런 방식으로 만들어졌다고 단정할 수는 없다.

---

## 제5장: 조합 디자인, 오일러의 36장교 문제, 브룩-라이저-초울라 정리와 미해결 난제

### 5.1 균형 불완전 블록 디자인(BIBD)과 피셔 부등식

로널드 피셔(Ronald Fisher)의 블록 디자인 이론에서 유한사영평면은 <strong>피셔 부등식($b \ge v$)</strong>의 등호가 성립하는 <strong>대칭 $(n^2+n+1, n+1, 1)$-BIBD</strong>이자 <strong>슈타이너 시스템 $S(2, n+1, n^2+n+1)$</strong>이다. 또한 <strong>보스(R. C. Bose, 1938)의 동치 정리</strong>에 의해 다음이 성립한다.

BIBD에서 $v$개 점, $b$개 블록, 점마다 $r$개 블록, 블록마다 $k$개 점, 두 점을 함께 포함하는 블록 수 $\lambda$를 두면 이중 계산으로 $vr=bk$, $r(k-1)=\lambda(v-1)$을 얻는다. 결합행렬은 $MM^\top=(r-\lambda)I+\lambda J$를 만족한다. 비자명한 설계에서 이 행렬의 계수는 $v$이므로 $v\times b$ 행렬인 $M$에 대해 $b\ge v$이다. 사영평면은 $b=v=n^2+n+1$, $r=k=n+1$, $\lambda=1$로 등호를 이룬다.

### 5.2 직교 라틴 방진과 오일러의 36장교 문제

> <strong>정리 5.1 (사영평면과 상호 직교 라틴 방진 MOLS의 동치성)</strong>:
> 위수 $n$의 유한사영평면이 존재할 필요충분조건은 <strong>위수 $n$의 상호 직교 라틴 방진(MOLS)이 $n - 1$개 존재하는 것</strong>이다.

최초의 비(非)소수 거듭제곱인 <strong>$n = 6$</strong>을 보자. 위수 6의 사영평면이 존재하려면 5개의 상호 직교 라틴 방진이 필요하지만, 1782년 <strong>오일러의 36장교 문제</strong>는 단 2개의 직교 6차 라틴 방진을 묻는다. 프랑스의 <strong>가스통 타리(Gaston Tarry)</strong>는 1900년 그러한 두 방진도 존재하지 않음을 증명했다. 따라서 6차 사영평면은 존재하지 않는다. 이것이 그림 7개를 가진 임의의 43장 카드 묶음까지 불가능하다는 뜻은 아니다.

### 5.3 브룩-라이저-초울라 정리(1949)

1949년 리처드 브룩(Bruck), 허버트 라이저(Ryser), 사르바다만 초울라(Chowla)는 결합행렬 항등식 $M M^\top = n I_N + J_N$에 유리수 이차형식 이론을 적용해 역사적인 비존재 정리를 증명했다.

> <strong>정리 5.2 (브룩-라이저-초울라 정리, 1949)</strong>:
> 위수 $n$의 유한사영평면이 존재하고 $n \equiv 1 \text{ 또는 } 2 \pmod 4$이면, $n$은 반드시 <strong>두 정수의 제곱합</strong>으로 표현되어야 한다.
> $$n = a^2 + b^2 \quad (a, b \in \mathbb{Z})$$

이 정리는 $n = 6$ ($6 \neq a^2+b^2$), $n = 14$ ($14 \neq a^2+b^2$), $n = 21, 22, 30, \dots$을 단숨에 불가능으로 판정한다!
### 5.4 위수 10의 비존재 증명과 위수 12의 미해결 문제

그러나 <strong>$n = 10$</strong>은 $10 \equiv 2 \pmod 4$이면서 동시에

$$10 = 1^2 + 3^2 = 1 + 9$$

를 만족하여 정리 5.2만으로는 배제되지 않는다. Lam, Thiel, Swiercz의 1989년 탐색은 위수 10 사영평면이 존재하지 않는다는 결론을 제시했다. 컴퓨터 탐색은 관련 이진 부호에서 무게 19의 구성을 다뤘으며, 더 이른 무게들은 1973년, 1983년, 1986년에 차례로 배제되었다. 2021년 SAT 연구는 제3자가 검사할 수 있는 인증서를 제공하는 한편, 1989년 탐색과 2011년 독립 검증의 일부 경우 수가 서로 다르다고 보고했다. 저자들은 근거가 되는 일부 이론 결과와 스크립트가 형식적으로 검증되지 않았으므로 전체가 완전한 형식 증명은 아니라고 명시했다. 이 결과는 사영평면에 대한 증명이지, 11개 그림을 가진 모든 111장 카드 묶음에 대한 주장이 아니다.

반면 <strong>$n = 12$</strong>는 $12 \equiv 0 \pmod 4$이므로 브룩-라이저-초울라 정리의 필요조건이 적용되지 않는다. 위수 12 사영평면의 존재 여부는 여전히 열린 문제다. 이것이 그림 13개를 가진 임의의 157장 카드 묶음이 불가능하다는 뜻은 아니다.

```mermaid
flowchart TD
    Start["질문: 위수 n의 유한사영평면이 존재하는가?<br/>(직선마다 k = n + 1개 점; 점과 직선은 각각 N = n^2 + n + 1개)"]
    CheckPP{"위수 n이 소수 거듭제곱인가?<br/>n = p^r (p는 소수, r >= 1)"}
    ConstructGF["【존재 확정 (YES)】<br/>갈루아 체 F_q 위의 동차좌표로 PG(2, q) 완벽 구성 가능!<br/>예: n=2 (7장), n=3 (13장), n=4 (21장), n=5 (31장),<br/>n=7 (도블 57장), n=8 (73장), n=9 (91장)"]
    CheckBRC{"n mod 4가 1 또는 2인가?"}
    CheckSumSq{"n을 두 정수의 제곱합으로 쓸 수 있는가?<br/>n = a^2 + b^2"}
    RejectBRC["【사영평면은 존재하지 않음】<br/>브룩-라이저-초울라 정리로 배제.<br/>예: n=6 (Tarry로도 배제), n=14, 21, 22, 30..."]
    Case10{"n = 10 인가?<br/>(10 = 1^2 + 3^2)"}
    Reject10["【사영평면은 존재하지 않음】<br/>Lam, Thiel, Swiercz (1989); SAT 인증서 2021년 발표.<br/>임의의 111장 카드 묶음에 대한 주장은 아님."]
    OpenProblem["【현대 수학의 미해결 난제 (OPEN)】<br/>소수 거듭제곱 추측 (PPC)의 최전선!<br/>최소 미해결 위수: n = 12 (그림 13개·157장),<br/>그 외 n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "예" --> ConstructGF
    CheckPP -- "아니오 (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "예 (n ≡ 1, 2 mod 4)" --> CheckSumSq
    CheckSumSq -- "아니오" --> RejectBRC
    CheckSumSq -- "예 (n = 10, 18, 26...)" --> Case10
    Case10 -- "예 (n = 10)" --> Reject10
    Case10 -- "아니오 (n = 18, 26...)" --> OpenProblem
    CheckBRC -- "아니오 (n ≡ 0, 3 mod 4: n = 12, 15...)" --> OpenProblem
```

### 5.5 위수 $n = 2 \sim 14$ 사영평면의 알려진 상황

| 위수 $n$ | 직선당 점의 수 $k = n+1$ | 점과 직선의 수 $N = n^2+n+1$ | 사영평면 존재 여부 | 수학적 구조 및 존재/비존재 증명 근거 |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>존재 (유일)</strong> | 소수 $2$: 최소 사영평면 <strong>'파노 평면 $PG(2, 2)$'</strong> |
| <strong>$n = 3$</strong> | $4$ | <strong>$13$</strong> | <strong>존재 (유일)</strong> | 소수 $3$: $\mathbb{F}_3$ 위의 사영평면 $PG(2, 3)$ |
| <strong>$n = 4$</strong> | $5$ | <strong>$21$</strong> | <strong>존재 (유일)</strong> | 소수 거듭제곱 $2^2$: 확대체 $\mathbb{F}_4$ 위의 $PG(2, 4)$ |
| <strong>$n = 5$</strong> | $6$ | <strong>$31$</strong> | <strong>존재 (유일)</strong> | 소수 $5$: $\mathbb{F}_5$ 위의 $PG(2, 5)$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>사영평면 없음</strong> | $6 \equiv 2 \pmod 4$ 및 $6 \neq a^2+b^2$. <strong>오일러 36장교 문제 / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>존재 (유일)</strong> | 소수 $7$: $\mathbb{F}_7$ 위의 $PG(2, 7)$. <strong>시판 게임 『도블』(제품판은 55장 수록)</strong> |
| <strong>$n = 8$</strong> | $9$ | <strong>$73$</strong> | <strong>존재 (유일)</strong> | 소수 거듭제곱 $2^3$: 확대체 $\mathbb{F}_8$ 위의 $PG(2, 8)$ |
| <strong>$n = 9$</strong> | $10$ | <strong>$91$</strong> | <strong>존재 (총 4종)</strong> | 소수 거듭제곱 $3^2$: $PG(2, 9)$ 외 3종의 비(非)데자르그 평면(Hall, 쌍대 Hall, Hughes 평면) |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>사영평면 없음</strong> | $10 = 1^2+3^2$를 만족하지만 Lam 연구팀(1989)이 배제했고 2021년 SAT 인증서가 발표됨. |
| <strong>$n = 11$</strong> | $12$ | <strong>$133$</strong> | <strong>존재</strong> | 소수 $11$: $\mathbb{F}_{11}$ 위의 $PG(2, 11)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>【미해결 난제】</strong> | $12 \equiv 0 \pmod 4$이므로 정리 5.2 적용 불가. <strong>인류가 직면한 최소의 미해결 위수!</strong> |
| <strong>$n = 13$</strong> | $14$ | <strong>$183$</strong> | <strong>존재</strong> | 소수 $13$: $\mathbb{F}_{13}$ 위의 $PG(2, 13)$ |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>비존재 (불가능)</strong> | $14 \equiv 2 \pmod 4$ 및 $14 \neq a^2+b^2$. <strong>브룩-라이저-초울라 정리에 의해 불가능</strong> |

이 표에서 사영평면이 존재하지 않는다는 결론은 완전한 사영평면에 관한 것이다. 모든 카드 쌍이 그림 하나만 공유하는 임의의 카드 묶음이 불가능하다는 뜻은 아니다.

## 맺음말: 장난감 상자 속 수학의 보편성

도블의 일치 규칙은 간단한 게임을 유한사영기하학과 조합론에 연결한다. 위수 7의 완전한 구성은 카드 57장의 구조를 주지만, 시판 제품의 55장을 그 구조에서 두 장 뺀 결과라고 단정할 근거는 없다. 개수 공식, 유한체를 이용한 구성, 비존재 정리를 따라가면 카드 퍼즐이 이산수학의 깊은 질문으로 이어진다.

## 참고 문헌

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- C. W. H. Lam, L. Thiel, S. Swiercz, “The non-existence of finite projective planes of order 10”, *Canadian Journal of Mathematics* (1989), [DOI](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., “A SAT-Based Resolution of Lam’s Problem”, *AAAI* (2021), [논문](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf) 및 [인증서](https://zenodo.org/records/4310317).
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- University of Chicago, [유한사영평면 강의 노트](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).

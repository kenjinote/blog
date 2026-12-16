---
title: "콘웨이의 생명 게임: 단순한 규칙에서 생명과 같은 복잡성이 창발하는 셀룰러 오토마타"
description: "'콘웨이의 생명 게임'은 단 4개의 단순한 규칙에서 생명과 같은 복잡한 행동이 창발하는 놀라운 셀룰러 오토마타입니다. 이 글에서는 그 수학적 배경, 규칙의 세부 사항, 유명 패턴 및 구현 예제를 깊이 있게 탐구합니다."
slug: "conways-game-of-life"
date: 2026-09-15T10:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "computer-science"]
tags:
  - "콘웨이의 생명 게임"
  - "셀룰러 오토마타"
  - "시뮬레이션"
  - "창발"
  - "Python"
---

## 1. 콘웨이의 생명 게임이란?

콘웨이의 생명 게임은 영국의 수학자 존 호튼 콘웨이가 고안한 셀룰러 오토마타입니다. 마틴 가드너가 *Scientific American* 1970년 10월호에서 소개해 널리 알려졌습니다. 초기 상태를 정한 뒤에는 플레이어의 입력 없이 규칙에 따라 세대가 진행됩니다.

이 시스템의 가장 큰 매력은 **극히 단순한 결정론적 규칙에서 예측 불가능하고 복잡한 생명과 같은 행동(창발)이 만들어진다**는 점에 있습니다.

## 2. 생명 게임의 규칙

라이프 게임은 무한히 이어지는 2차원 격자에서 진행됩니다. 격자의 각 위치를 셀이라고 하며, 셀은 살아 있거나 죽은 상태 중 하나입니다.
다음 세대에서 각 셀의 상태는 주변 8개 셀(무어 이웃)의 상태에 따라 결정됩니다.

규칙은 다음 4가지뿐입니다.

1. **탄생** (Reproduction):
   죽은 셀에 인접한 살아있는 셀이 정확히 3개 있으면, 다음 세대에서 그 셀은 '생'이 됩니다.
2. **생존** (Survival):
   살아있는 셀에 인접한 살아있는 셀이 2개나 3개라면, 다음 세대에서도 생존합니다.
3. **인구 부족** (Underpopulation):
   살아있는 셀에 인접한 살아있는 셀이 1개 이하라면, 인구 부족으로 인해 다음 세대에서 '사'가 됩니다.
4. **인구 과밀** (Overpopulation):
   살아있는 셀에 인접한 살아있는 셀이 4개 이상이라면, 인구 과밀로 인해 다음 세대에서 '사'가 됩니다.

이를 수식으로 표현하면, 시간 $t$에서의 어떤 셀 $(x, y)$의 상태를 $S_{t}(x, y) \in \{0, 1\}$이라 하고, 이웃한 살아있는 셀의 수를 $N$이라고 합니다.

모든 셀은 직전 세대의 상태만을 바탕으로 동시에 갱신됩니다.

$$
N = \sum_{i=-1}^{1} \sum_{j=-1}^{1} S_{t}(x+i, y+j) - S_{t}(x, y)
$$

상태 전이 함수 $f$는 다음과 같이 정의됩니다.

$$
S_{t+1}(x, y) = 
\begin{cases} 
1 & \text{if } S_{t}(x, y) = 0 \text{ and } N = 3 \\
1 & \text{if } S_{t}(x, y) = 1 \text{ and } (N = 2 \text{ or } N = 3) \\
0 & \text{otherwise}
\end{cases}
$$

이 규칙의 순서도는 다음과 같습니다.

```mermaid
flowchart TD
    A["살아있는 셀"] -->|"주변에 2~3개의 살아있는 셀"| B["생존 (생)"]
    A -->|"주변에 1개 이하, 또는 4개 이상의 살아있는 셀"| C["인구 부족 또는 과밀로 인해 사멸 (사)"]
    D["죽은 셀"] -->|"주변에 정확히 3개의 살아있는 셀"| E["탄생 (생)"]
    D -->|"그 외"| F["죽은 상태 유지 (사)"]
```

## 3. 유명한 패턴

단순한 규칙에도 불구하고 생명 게임에는 다양한 패턴이 존재합니다. 주로 다음 범주로 분류됩니다.

### 3.1 고정 물체 (Still Lifes)
세대가 지나도 상태가 전혀 변하지 않는 패턴입니다.
- **블록** (Block): 2x2의 살아있는 셀.
- **벌집** (Beehive): 6개의 셀로 구성된 육각형.

### 3.2 진동자 (Oscillators)
일정한 주기로 원래 상태로 돌아가는 패턴입니다.
- **블링커** (Blinker): 3개의 살아있는 셀이 일직선으로 늘어선 것으로, 주기 2로 가로세로가 전환됩니다.
- **펄사** (Pulsar): 주기 3으로 변하는 큰 패턴.

### 3.3 이동 물체 (Spaceships)
형태를 유지하면서 공간을 이동하는 패턴입니다.
- **글라이더** (Glider): 5개의 셀로 구성되어 대각선 방향으로 나아가는 가장 유명한 이동 물체입니다. 해커 문화의 상징으로도 알려져 있습니다.

## 4. 컴퓨터 과학에서의 의의: 튜링 완전성

무한 격자를 사용하는 표준 생명 게임 모델은 적절한 패턴으로 범용 계산을 모방할 수 있어 튜링 완전합니다. 크기가 고정된 유한 보드에는 상태가 유한 개뿐이므로 그 자체로 범용 계산을 할 수 없습니다.

글라이더를 신호로 사용하고 고정 물체를 논리 회로(AND 게이트, OR 게이트, NOT 게이트 등)로 배치함으로써 논리 연산을 수행할 수 있음이 수학적으로 증명되었습니다.

## 5. Python을 활용한 구현 예시

생명 게임은 프로그래밍 연습 문제로도 매우 인기가 있습니다. 여기서는 Python과 NumPy를 사용한 간단한 구현 예시를 소개합니다.

앞의 이론은 무한 격자를 전제로 합니다. 아래 예제는 50 × 50 유한 보드에 토러스형 경계 조건을 적용합니다. 위·아래와 왼쪽·오른쪽 가장자리가 연결되므로 가장자리 너머의 셀도 이웃으로 계산되어 무한 격자 모델과 다른 시뮬레이션이 됩니다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

def update(frameNum, img, grid, N):
    """다음 세대의 그리드를 계산하고 업데이트하는 함수"""
    newGrid = grid.copy()
    for i in range(N):
        for j in range(N):
            # 원환면(Torus) 형태의 경계 조건으로 이웃 셀의 합 계산
            total = int((grid[i, (j-1)%N] + grid[i, (j+1)%N] +
                         grid[(i-1)%N, j] + grid[(i+1)%N, j] +
                         grid[(i-1)%N, (j-1)%N] + grid[(i-1)%N, (j+1)%N] +
                         grid[(i+1)%N, (j-1)%N] + grid[(i+1)%N, (j+1)%N]))
            
            # 콘웨이의 규칙 적용
            if grid[i, j] == 1:
                if (total < 2) or (total > 3):
                    newGrid[i, j] = 0
            else:
                if total == 3:
                    newGrid[i, j] = 1
                    
    # 데이터 업데이트
    img.set_data(newGrid)
    grid[:] = newGrid[:]
    return img,

# 그리드 크기
N = 50
# 무작위 초기 상태 생성 (살아있을 확률 20%)
grid = np.random.choice([0, 1], N*N, p=[0.8, 0.2]).reshape(N, N)

fig, ax = plt.subplots()
img = ax.imshow(grid, interpolation='nearest', cmap='gray_r')
ani = animation.FuncAnimation(fig, update, fargs=(img, grid, N),
                              frames=10, interval=200, save_count=50)
plt.show()
```

## 참고 자료

- [Scientific American에 실린 마틴 가드너의 1970년 소개](https://www.ibiblio.org/lifepatterns/october1970.html)
- [Game of Life의 형식 검증 논리 회로 연구](https://arxiv.org/abs/2504.00263)
- [NumPy `random.choice` 문서](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html)
- [Matplotlib `FuncAnimation` 문서](https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html)

## 6. 결론

콘웨이의 생명 게임은 단순한 규칙에서 복잡성이 만들어지는 **창발**의 가장 아름답고 직관적인 예 중 하나입니다. 수학, 컴퓨터 과학, 물리학, 생물학의 경계에 있는 이 모델은 우리가 '생명'과 '계산'이라는 개념을 이해하기 위한 강력한 은유를 계속해서 제공하고 있습니다.

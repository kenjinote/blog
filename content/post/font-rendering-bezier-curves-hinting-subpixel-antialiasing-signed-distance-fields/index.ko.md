---
title: "작은 글씨는 왜 뭉개지지 않고 선명하게 읽힐까: 폰트 렌더링, 베지어 곡선, 힌팅 가상머신과 서브픽셀 안티에일리어싱의 수학"
description: "베지어 윤곽, 래스터화, 선택적 TrueType 힌팅, LCD 서브픽셀 필터링, 색 합성과 SDF·MSDF 및 GPU 렌더링의 특성과 한계를 설명합니다."
slug: "font-rendering-bezier-curves-hinting-subpixel-antialiasing-signed-distance-fields"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "컴퓨터 과학"
tags:
  - "Computer Graphics"
  - "Typography"
  - "Computational Geometry"
  - "Signal Processing"
  - "Computer Science"
math: true
draft: false
---

작은 글자를 표시할 때는 가는 획이 픽셀 격자에서 위치에 따라 다르게 덮이거나, 사라지거나, 서로 붙을 수 있다. 렌더러는 글꼴과 표시 장치에 따라 윤곽 처리, 선택적 힌팅, 안티앨리어싱을 조합해 가독성과 형태 충실도의 균형을 잡는다. 명목 글자 크기가 모든 글리프의 경계 상자가 같은 크기의 정사각형이라는 뜻은 아니다.

폰트 렌더링이 샘플링의 한계를 없애는 것은 아니다. 이 글은 곡선 기하, 래스터화와 GPU 방식의 대표적인 기법을 다루며, 실제 처리는 글꼴, 렌더러, 설정과 디스플레이에 따라 달라진다.



---

## 1. 비트맵 폰트의 한계에서 해상도 독립적 외곽선 폰트의 탄생으로

컴퓨터 여명기부터 1980년대 후반까지 화면의 글자는 각 글리프(Glyph)를 2차원 이진 행렬 $M \in \{0, 1\}^{H \times W}$로 직접 기록하는 <strong>비트맵 폰트(Bitmap Font)</strong>였다. 비트맵 방식은 특정 크기에서는 선명했지만 <strong>해상도 종속성(Resolution Dependence)</strong>이라는 치명적 결함을 안고 있었다. 크기를 $1.3$배 확대하거나 회전시키면 심각한 계단 현상이나 블러가 발생했고, $72\,\text{DPI}$ 화면용 비트맵은 $300\,\text{DPI}$ 레이저 프린터나 $2400\,\text{DPI}$ 인쇄기에서 쓸모가 없었다.

이 한계를 돌파한 것이 글자의 외곽선(Outline)을 연속적인 매개변수 곡선으로 기술하는 <strong>외곽선 폰트(Outline Font)</strong>다. 1980년대 초 Xerox PARC를 나온 <strong>John Warnock</strong>과 <strong>Chuck Geschke</strong>는 Adobe를 설립하여 <strong>PostScript Type 1</strong> 폰트(3차 베지어 곡선 기반)를 발표했고, 이에 맞서 Apple과 Microsoft는 1991년 2차 베지어 곡선과 스택 기반 바이트코드 가상머신을 탑재한 <strong>TrueType</strong>(`.ttf`)을 공개했다. 이후 1996년 양측은 기술을 통합한 <strong>OpenType</strong> 표준을 제정하여 오늘날의 `glyf`(2차 곡선) 및 `CFF`/`CFF2`(3차 곡선) 체계를 완성했다.

```mermaid
flowchart TD
    A["OpenType 글꼴 파일<br/>(.ttf 또는 .otf)"] --> B["① 텍스트 셰이핑<br/>Unicode → 글리프 ID<br/>및 배치"]
    B --> C["② 윤곽 추출과 크기 조정<br/>EM → 픽셀 격자"]
    C --> D["③ 선택적 힌팅<br/>글꼴과 렌더러에 따라 다름"]
    D --> E["④ 곡선 래스터화<br/>곡선 근사와 채우기 규칙"]
    E --> F["⑤ 픽셀 커버리지<br/>그레이스케일 또는 LCD"]
    F --> G["⑥ 색 합성과 출력<br/>색 관리에 따라 다름"]
```

---

## 2. 외곽선 폰트의 계산기하학: 번스타인 기저 다항식과 베지어 곡선

### 번스타인 기저의 일반적인 성질

일반적인 멱기저 다항식 $y = a_3 x^3 + a_2 x^2 + a_1 x + a_0$는 수직 접선($dx = 0$)을 표현할 수 없고 회전 변환에 수치적으로 불안정하다. 시트로엥의 <strong>Paul de Casteljau(1959)</strong>와 르노의 <strong>Pierre Bézier(1962)</strong>는 $n+1$개의 제어점 $\mathbf{P}_0, \dots, \mathbf{P}_n \in \mathbb{R}^2$과 <strong>번스타인 기저 다항식(Bernstein Basis Polynomials)</strong> $B_{i,n}(t)$의 선형 결합으로 매개변수 곡선을 정의했다:

$$\mathbf{B}_n(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i, \qquad B_{i,n}(t) = \binom{n}{i} (1 - t)^{n - i} t^i, \qquad t \in [0, 1]$$

1. <strong>비음수성과 1의 분할(Partition of Unity)에 의한 볼록 껍질 성질(Convex Hull Property)</strong>:
   $t \in [0, 1]$에서 $B_{i,n}(t) \ge 0$이며, 이항정리에 의해 가중치의 총합은 항등적으로 $1$이다:
   $$\sum_{i=0}^{n} B_{i,n}(t) = \bigl((1 - t) + t\bigr)^n = 1$$
   따라서 곡선 위의 모든 점은 제어점들의 <strong>볼록 결합(Convex Combination)</strong>이며, 곡선 전체는 제어점들이 이루는 <strong>볼록 껍질(Convex Hull)</strong> 안에 있다. 제어점의 경계는 일부 곡선을 제외하는 데 사용할 수 있지만, 검사 비용은 곡선 차수와 구현에 따라 달라진다.
2. <strong>아핀 불변성(Affine Invariance)</strong>:
   임의의 아핀 변환 $\Phi(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$에 대해 $\Phi(\mathbf{B}_n(t)) = \sum B_{i,n}(t)\,\Phi(\mathbf{P}_i)$가 성립하므로, 곡선 위의 무수한 점 대신 몇 개의 제어점만 변환하면 된다.
3. <strong>끝점 보간 및 접선 벡터 제어</strong>:
   $\mathbf{B}_n(0) = \mathbf{P}_0, \mathbf{B}_n(1) = \mathbf{P}_n$이며, 양 끝점에서의 1계 도함수는 $\mathbf{B}_n'(0) = n(\mathbf{P}_1 - \mathbf{P}_0)$, $\mathbf{B}_n'(1) = n(\mathbf{P}_n - \mathbf{P}_{n-1})$이다.
4. <strong>변동 감소 성질(Variation Diminishing Property)</strong>:
   어떤 직선도 제어 다각형과 교차하는 횟수보다 더 많이 베지어 곡선과 교차할 수 없다.

---

### 2차 베지어 곡선(TrueType) vs. 3차 베지어 곡선(OpenType CFF)

- <strong>2차 베지어 곡선($n=2$, TrueType `glyf` 테이블)</strong>:
  $$\mathbf{B}_2(t) = (1-t)^2 \mathbf{P}_0 + 2(1-t)t \mathbf{P}_1 + t^2 \mathbf{P}_2$$
TrueType `glyf` 형식에서는 연속된 두 오프커브 제어점의 중점을 암묵적인 온커브 점으로 취급한다. 따라서 해당 좌표를 별도로 저장하지 않아도 된다. 실제 파일 크기 절감은 글꼴 윤곽과 인코딩에 따라 달라진다.
- <strong>3차 베지어 곡선($n=3$, PostScript / OpenType `CFF` 테이블)</strong>:
  $$\mathbf{B}_3(t) = (1-t)^3 \mathbf{P}_0 + 3(1-t)^2 t \mathbf{P}_1 + 3(1-t)t^2 \mathbf{P}_2 + t^3 \mathbf{P}_3$$
  2차 곡선은 2계 도함수 $\mathbf{B}_2''(t) = 2(\mathbf{P}_0 - 2\mathbf{P}_1 + \mathbf{P}_2)$가 상수이므로 단일 세그먼트 내에서 곡률의 부호가 바뀌는 <strong>변곡점(Inflection Point, 예: ‘`S`’의 등뼈 곡선)</strong>을 절대 표현할 수 없다. 반면 3차 곡선은 2계 도함수가 $t$에 대해 선형이므로 단일 세그먼트로 변곡점과 $G^2$ 곡률 연속성을 자유자재로 표현한다.

| 비교 항목 | 2차 베지어 곡선 ($n=2$, TrueType `glyf`) | 3차 베지어 곡선 ($n=3$, OpenType `CFF`/`CFF2`) |
| :--- | :--- | :--- |
| <strong>매개변수 방정식 $\mathbf{B}(t)$</strong> | $(1-t)^2\mathbf{P}_0 + 2(1-t)t\mathbf{P}_1 + t^2\mathbf{P}_2$ | $(1-t)^3\mathbf{P}_0 + 3(1-t)^2t\mathbf{P}_1 + 3(1-t)t^2\mathbf{P}_2 + t^3\mathbf{P}_3$ |
| <strong>단일 세그먼트 내 변곡점</strong> | 불가능 ($0$개, 포물선 호) | 가능 (최대 $2$개, `S`자 곡선 단일 표현) |
| <strong>양 끝 접선 고정 시 자유도</strong> | $0$ ($\mathbf{P}_1$이 두 접선의 교점에 고정됨) | $2$ (양쪽 핸들 길이로 $G^2$ 곡률 반경 독립 제어) |
| <strong>데이터 압축 방식</strong> | 연속 오프커브 점의 중점 $\frac{1}{2}(\mathbf{P}_1+\mathbf{P}_2)$ 암묵적 보간 | CharString 스택 서브루틴 및 차분 부호화 |

### 드 카스텔조(De Casteljau) 알고리즘과 왕의 평탄화 공식

드 카스텔조 알고리즘은 반복 보간으로 곡선을 평가하고 분할한다. $t=\frac{1}{2}$에서는 각 단계가 평균이 된다. 정수 좌표에서는 덧셈과 우측 시프트를 쓸 수 있지만 홀수 좌표 합을 처리할 반올림 규칙이 필요하다. 왕의 공식은 기하 오차 허용치에 필요한 분할 수를 추정하는 한 방법이다:

$$N = \left\lceil \sqrt{ \frac{n(n-1)}{8\tau} \max_{0 \le i \le n-2} \|\mathbf{P}_{i+2} - 2\mathbf{P}_{i+1} + \mathbf{P}_i\| } \right\rceil$$

---

## 3. 스캔라인 래스터화: 비제로 와인딩 규칙과 해석적 사다리꼴 면적 적분

### 기우 규칙과 비제로 와인딩 규칙

<strong>기우 규칙(Even-Odd)</strong>은 윤곽선 교차 횟수를 홀짝으로 판정한다. 겹친 윤곽선이 있는 영역은 바깥으로 분류될 수 있지만, 실제로 흰 틈이 보이는지는 도형의 구성과 채우기 규칙에 달려 있다. <strong>비제로 와인딩 규칙</strong>은 방향이 있는 교차를 합산하고 와인딩 수가 0이 아닌 지점을 채운다.

$$w(P)=\frac{1}{2\pi}\oint_{\partial\Gamma}d\theta, \qquad w(P)=\sum_{\text{crossings}}\operatorname{sgn}(\Delta y), \qquad \text{채움 조건: }w(P)\ne0$$

같은 방향의 윤곽선이 겹치면 와인딩 기여가 더해진다. 실제 윤곽 방향과 결과는 글꼴 형식과 디자인에 달려 있으며, 이 규칙만으로 가변 폰트의 동작을 단정할 수 없다.

### 근사된 윤곽선의 픽셀 커버리지

일부 래스터라이저는 이미 근사된 윤곽선의 부호 있는 면적 기여를 누적하고, 접두 합으로 행별 값을 재구성한다. 픽셀 열 하나에 들어가는 선분의 수직 변화량을 $\Delta y$, 픽셀 내 정규화된 수평 중간 위치를 $\bar{x}$라 하면 예를 들어 다음처럼 기여할 수 있다:

$$\text{delta\_area}[i] \mathrel{+}= (1-\bar{x})\Delta y, \qquad \text{delta\_cover}[i+1] \mathrel{+}= \Delta y$$

이 면적은 근사된 선분 기하에 대한 값이다. 베지어 곡선 평탄화와 수치 반올림에 따른 오차가 남고, 구현마다 픽셀 커버리지 변환 방식도 다르다. 원래 곡선의 정확한 커버리지나 고정된 256단계 정밀도를 보장하지 않는다.



---

## 4. 선택적인 TrueType 힌팅과 가상 머신

### 픽셀 격자에서 획의 위치가 달라지는 효과

간단한 예로, 폭이 $0.8$픽셀인 획은 한 열 안에 거의 들어갈 수도 있고 픽셀 경계를 걸쳐 두 픽셀에 나뉠 수도 있다. 실제 커버리지 값은 글꼴과 렌더러에 따라 달라진다.

TrueType 래스터라이저는 스택 기반 가상 머신에서 선택적 힌팅 프로그램을 실행할 수 있다. `fpgm`과 `prep` 같은 글꼴 전역 프로그램과 `glyf`의 글리프별 명령은 선택 사항이며, 모든 TrueType 글꼴에 바이트코드가 들어 있는 것은 아니다. 명령 동작과 수치 표현은 가상 머신 상태와 렌더러 지원에 따라 달라진다.

운영체제와 라이브러리는 힌팅, 그레이스케일 안티앨리어싱, 서브픽셀 배치와 LCD 필터를 서로 다르게 조합한다. 동작은 버전, 글꼴, 설정과 화면에 따라 달라지므로 운영체제 이름만으로 고정된 렌더링 방식을 설명할 수 없다.
일부 렌더러는 글꼴에 포함된 명령을 실행하고, 다른 경우 자동 힌팅을 사용하거나 힌팅을 비활성화할 수 있다. 선택지는 플랫폼과 설정에 따라 달라지며, 제품별 동작을 하나의 고정된 정책으로 일반화할 수 없다.

---

## 5. LCD 서브픽셀 처리와 색 합성

### LCD 필터의 한 예

일부 LCD 패널은 규칙적인 RGB 스트라이프 구조를 가진다. 호환되는 화면에서는 서브픽셀 렌더링으로 글리프 경계의 수평 위치를 더 세밀하게 표현할 수 있다. 화면 전체의 수평 해상도가 3배가 되는 것은 아니며, 패널 배열, 필터와 관찰 조건이 결과에 영향을 준다.

필터링하지 않은 서브픽셀 커버리지는 색 프린지를 만들 수 있다. LCD 필터는 구현별 선택이며, 모든 ClearType 렌더러가 공유하는 단일 커널은 없다. FreeType은 설정 가능한 필터를 제공하고, 기본 `FT_LCD_FILTER_DEFAULT`의 5탭 계수는 $\frac{1}{256}[8,77,86,77,8]$이다.

색을 합성할 때는 색 공간과 출력 파이프라인을 고려해야 한다. sRGB 전달 함수는 구간별로 정의되며, $\gamma\approx2.2$ 거듭제곱식은 근사다. 선형광에서 합성하려면 먼저 색을 선형화하고 커버리지를 적용한 뒤 출력 색 공간으로 다시 변환한다:

$$C_{\mathrm{out},c}=T_{\mathrm{sRGB}}\!\left(\alpha_c T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{fg},c})+(1-\alpha_c)T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{bg},c})\right), \quad c\in\{R,G,B\}$$

흑백과 커버리지 $0.5$의 예에서 sRGB 값을 직접 평균하면 $0.5$가 되지만, 선형광에서 평균한 뒤 sRGB로 변환하면 약 $0.735$가 된다. 실제 사용되는 파이프라인은 구현마다 다르며, 글자의 겉보기 굵기 변화를 하나의 감마 효과만으로 설명할 수 없다.



---

## 6. GPU 시대의 폰트 렌더링: SDF, MSDF, 그리고 직접 베지어 셰이더(`Slug`)

```mermaid
flowchart TD
    subgraph CPU["CPU 래스터화 방식 (FreeType / DirectWrite)"]
        C1["윤곽과 선택적 힌팅"] --> C2["래스터화 및 커버리지 추정; 구현마다 다름"]
        C2 --> C3["글리프 비트맵 또는 캐시<br/>크기 변경 시 재래스터화가 필요할 수 있음"]
    end
    subgraph MSDF["GPU 다채널 거리장 방식 (Valve SDF / Chlumský MSDF)"]
        S1["윤곽선까지의 부호화 거리장 오프라인 베이킹"] --> S2["MSDF: 모서리 간선을 RGB 3채널로 분할 색칠"]
S2 --> S3["d = median(r, g, b) 후 에지 평활화<br/>모서리 보존에 유리하나 해상도에 따라 달라짐"]
    end
    subgraph Slug["GPU 렌더링: 서로 다른 프로젝트와 방식"]
        G1["Slug: GPU에서 벡터 윤곽을 직접 렌더링"] --> G2["품질과 성능은 구현에 따라 다름"]
        V1["Vello: 별도 2D 렌더링 프로젝트"]
    end
```

SDF(부호 거리장)는 윤곽까지의 부호 있는 거리를 텍스처에 저장한다. 가장 가까운 윤곽이 직선인 영역에서는 거리가 선형으로 변하므로 쌍선형 보간으로 거리를 복원할 수 있지만, 곡선과 모서리에서는 유한 해상도 텍스처가 근사이므로 세부를 항상 정확히 복원하지는 않는다. 셰이더는 거리와 픽셀 도함수를 이용해 `smoothstep` 같은 함수로 경계를 부드럽게 할 수 있다.

단일 채널 SDF에서 뾰족한 모서리가 둥글게 깎이는 문제는 <strong>Viktor Chlumský(2015)</strong>의 <strong>다채널 SDF(MSDF / `msdfgen`)</strong>가 해결했다. 모서리를 이루는 두 간선의 방향별 의사 거리를 RGB 3채널에 나누어 담고 셰이더에서 <strong>중앙값(Median)</strong>을 사용해 단일 채널 방식보다 모서리 재구성을 개선한다. 결과는 해상도와 모서리 색칠, 보간에 따라 달라진다:

$$d_{\text{MSDF}} = \operatorname{median}(r, g, b) = \max\Bigl(\min(r, g),\; \min\bigl(\max(r, g),\; b\bigr)\Bigr)$$

Eric Lengyel의 `Slug`는 미리 만든 글리프 아틀라스 없이 벡터 윤곽선을 GPU에서 직접 렌더링한다. `Vello`는 구조가 다른 독립적인 2D 렌더링 프로젝트다. 품질과 성능은 구현과 장면에 따라 다르며 모든 조건에서 아티팩트가 없다고 보장하지 않는다.
## 참고 자료
- [Microsoft OpenType: TrueType fundamentals](https://learn.microsoft.com/en-us/typography/opentype/spec/ttch01)
- [Microsoft: ClearType antialiasing and supported LCD layout](https://learn.microsoft.com/en-us/windows/win32/gdi/cleartype-antialiasing)
- [FreeType API: LCD subpixel rendering and filter weights](https://freetype.org/freetype2/docs/reference/ft2-lcd_rendering.html)
- [Chlumský, Sloup, and Šimeček: Improved Corners with Multi-Channel Signed Distance Fields (2018)](https://dcgi.fel.cvut.cz/en/publications/2018/sloup-cgf-msdf/)
- [Lengyel: GPU-Centered Font Rendering Directly from Glyph Outlines (JCGT, 2017)](https://jcgt.org/published/0006/02/02/)
- [Lengyel: A Decade of Slug (2026)](https://terathon.com/blog/decade-slug.html)
- [Vello renderer architecture](https://github.com/linebender/vello/blob/main/ARCHITECTURE.md)
- [W3C CSS Color 4: sRGB와 선형광](https://www.w3.org/TR/css-color-4/)
- [Khronos: GLSL `smoothstep` 정의](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.1.20.pdf)

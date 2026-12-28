---
title: "도마뱀붙이(Gecko)는 어떻게 유리 천장을 거꾸로 걸을 수 있는가: 반데르발스 힘과 계층적 나노 강모(Setae)의 응착 과학"
description: "접착제나 흡반 없이 수직 벽과 천장을 오르는 토케이도마뱀붙이의 건식 응착 메커니즘을 설명합니다. 런던 분산력, 세타와 스파튤라의 계층 구조, JKR 접촉역학, 방향성 마찰 응착과 발가락의 분리 동작을 실험과 이론에 따라 살펴봅니다."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "과학"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. 고대의 비교에서 현대의 접착 역학까지

아리스토텔레스(기원전 384–322년)는 *Historia Animalium* 제9권 9장에서 딱따구리가 머리를 아래로 향한 채 나무를 오르내리는 모습을 묘사하며 이를 게코도마뱀에 비유합니다. 이 대목의 주어는 딱따구리이며, 게코가 거꾸로 달리는 모습을 직접 기술한 것은 아닙니다. 여기서는 고대의 비교 표현으로 소개합니다([제9권 9장 영어 번역](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)).

토케이도마뱀붙이(*Gekko gecko*)는 큰 도마뱀붙이 종이며, 몸 크기는 성별과 개체에 따라 다릅니다. 다른 종인 *Hemidactylus garnotii*의 수직 등반 연구에서는 최고 속도 $0.77\,\text{m/s}$와 보행 주기 $15\,\text{Hz}$가 보고되었습니다. 또 다른 연구에서는 일반적인 걸음 간격이 약 $20\,\text{ms}$라고 보고합니다. 속도와 보행 양상은 종과 조건에 따라 달라지므로 이 수치가 모든 경우에 적용되지는 않습니다([수직 등반](https://pubmed.ncbi.nlm.nih.gov/16391348/), [발가락 접착·분리](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

도마뱀의 발가락 패드는 액체 접착제가 아니라 케라틴 세타를 이용해 건식 접착을 합니다. 자주 인용되는 약 $130\,\text{kgf}$라는 추정치는 토케이도마뱀의 세타 약 650만 개가 모두 동시에 최대 힘으로 붙는다고 가정한 값입니다. 이는 이론적 외삽이지 도마뱀이 실제로 그 하중을 지탱했다는 실험 결과가 아닙니다. 실제 힘은 표면에 닿는 세타의 수와 방향에 좌우됩니다([Autumn과 Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

도마뱀은 어떻게 수직면을 오르고 접착과 분리를 빠르게 전환할까요? 이어지는 내용에서는 반데르발스 힘, 접촉 역학, 발가락 움직임을 살펴보며 이론적 힘 추정치와 실제 관찰된 등반 성능을 구분합니다.

---

## 2. 실험 결과로 접착 가설 평가하기

도마뱀붙이의 접착을 설명하기 위해 흡착, 분비물, 단순 마찰, 기계적 맞물림, 정전기력, 모세관력 등이 제안되어 왔습니다. 2000년과 2002년 연구는 특정 예측을 시험했으며, 모든 표면·습도·움직임 조건에서 다른 힘이 전혀 기여하지 않는다는 것을 증명한 것은 아닙니다.

2000년 연구에서는 올바른 방향으로 놓고 표면에 수직으로 예압한 단일 세타가 약 5 μm 미끄러진 뒤 평균 최대 194 ± 25 μN의 접착력을 냈습니다(n=28). 매끄러운 센서 표면에서도 힘이 측정되었으며, 결과는 분자 간 접착과 일치합니다. 모든 세타가 동시에 최대 접촉한다는 가정으로 계산한 개체 전체의 힘은 이론적 외삽이지 실제 도마뱀이 발휘한 힘은 아닙니다. 이 결과가 다른 표면에서 가능한 모든 기계적 기여를 배제하는 것도 아닙니다([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

2002년에는 분극성이 높은 기판에서 살아 있는 토케이도마뱀붙이의 발가락과 분리한 세타를 비교했습니다. 강한 소수성 GaAs에서 발가락 전단응력은 0.213 ± 0.007 N/mm², Si에서는 0.218 ± 0.008 N/mm²였으며 유의한 차이가 없었습니다(P > 0.5). 이는 모세관 물 다리가 필수라는 설명에 반하고, 시험 조건에서 반데르발스 접착을 지지합니다. 습도의 모든 부차적 영향을 배제하지는 않습니다([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

이 증거에 따르면 흡착이나 마찰만으로는 관찰된 접착을 설명할 수 없고, 분비물이 주요 기전이라는 근거도 없습니다. 정전기 인력이나 모세관 다리 역시 필수 설명으로 뒷받침되지 않습니다. 마찰은 접착과 함께 작용할 수 있으며, 거친 표면의 기계적 맞물림이나 습도 영향이 언제나 0이라는 뜻도 아닙니다. 이 연구들은 시험된 조건의 건식 접착에서 반데르발스 상호작용이 중요한 역할을 한다는 설명을 지지합니다.

## 3. 토케이도마뱀붙이 발바닥의 다중 규모 계층 구조 (거시에서 나노까지)

반데르발스 힘이 모든 물질 사이에서 작용한다면, 왜 사람은 손바닥을 유리 벽에 대고 도마뱀붙이처럼 붙어 있을 수 없을까요?

반데르발스 접착은 표면 사이 거리가 원자 규모에 가까워질 때 중요해집니다. 피부와 고무는 눈으로 보면 매끄러워도 미세한 거칠기가 접촉을 제한합니다. 실제 접촉 면적은 표면 형상, 하중, 재료의 변형성에 따라 달라지므로 피부나 고무의 모든 표면에 하나의 비율을 적용할 수 없습니다.

```mermaid
flowchart TD
    L1["토케이도마뱀붙이<br/>(Gekko gecko)"] --> L2["발가락밑 라멜라<br/>네 발 · 발가락 20개<br/>발가락당 약 15–20개"]
    L2 --> L3["강모<br/>(Setae)"]
    L3 --> L4["계층형 분기<br/>중간 가지 지름<br/>약 1–2 μm"]
    L4 --> L5["나노 스파튤라"]
    L5 --> L6["β-케라틴 사슬<br/>양자 쌍극자<br/>D₀: 약 0.3–0.4 nm<br/>기판 원자를 끌어당기는<br/>런던 분산력"]
```

이 계층 구조는 라멜라, 강모, 가지 구조, 스파튤라를 연결합니다. 그림은 이를 넓은 구조 범주로 묶어 보여 주며, 가지 단계의 수는 연구와 모델의 정의에 따라 다를 수 있습니다.


Russell 등(2026)은 힘줄 기준 LDT 경계를 사용해 20개 발가락 전체의 패드 면적 약 402 mm², 세타 줄기 약 573만 개, 스파튤라 끝 약 23억 3천만 개 이상으로 외삽했습니다. 이는 표본에 기반한 추정이지 동물 전체를 직접 센 값이 아닙니다. 이전 추정치와의 차이는 패드 경계 정의와 외삽 방법에도 좌우됩니다([Russell et al., 2026](https://doi.org/10.1111/joa.70251)).

힘줄 기준 LDT 영역에서 이 연구는 약 16,000–24,000개/mm²의 세타 줄기 밀도를 보고했으며, 밀도는 발가락 패드 위치에 따라 달랐습니다.

이 영역에서 보고된 세타 길이는 약 50–130 μm, 기부 직경은 3.5–4.5 μm였습니다. 이는 힘줄 기준 LDT 영역의 측정값이며 모든 세타에 보편적으로 적용되는 치수는 아닙니다.

### 3.1 라멜라에서 강모와 스파튤라까지

발가락 하나에는 약 15–20개의 겹친 라멜라가 있으며, 이전의 투영 면적 기반 추정에서는 네 발 패드의 총면적을 약 $220\,\text{mm}^2$로 보았다. 혈액이 찬 혈관동과 측면 힘줄망은 패드가 밀리미터 규모의 표면 요철을 따라가도록 돕는다.

라멜라에는 가는 강모가 빽빽하게 나 있다. 길이는 약 $30$–$130\,\mu\text{m}$, 지름은 $4.2$–$5\,\mu\text{m}$이며, 추정 밀도는 $\text{mm}^2$당 약 14,000개다. Autumn 등(2000)은 발 하나에 약 500,000개, 네 발에 약 $2\times10^6$개라고 추정했다. 면적과 밀도를 곱하면 약 $3.08\times10^6$개가 되며, 총수는 계수 방법에 따라 달라진다.

각 강모는 여러 번 갈라져 약 100–1,000개의 스파튤라로 끝난다. 끝의 납작한 구조는 폭 약 $200\,\text{nm}$, 두께 $5$–$10\,\text{nm}$이며 줄기는 약 $0.5\,\mu\text{m}$다. 이전 외삽에서는 네 발 전체의 스파튤라 끝 수를 약 $2\times10^8$–$2\times10^9$개로 추정했다. 경계를 다르게 정의한 최신 추정치는 위에 제시했다. 이는 연구의 추정치이며 개체마다 고정된 수는 아니다.

Russell 등(2026)은 힘줄로 구분한 LDT 영역에서 세타 하나당 납작한 끝부분이 약 250–560개라고 추정했으며, 그 수는 발바닥 패드의 근위부에서 원위부로 갈수록 증가했습니다. 세타별 끝부분을 분리해 세기 어렵기 때문에 이 값도 근사치입니다.

### 3.2 유효 탄성률과 달퀴스트 기준: 모델과 측정

달퀴스트 기준은 감압 접착제의 경험적 지침으로, 실온·1 Hz에서 약 100 kPa 이하의 영률이 점착성과 관련됩니다. 보편적 물리 법칙이나 도마뱀붙이 접착력의 직접 측정 기준은 아닙니다.

단순화된 모델은 기울어진 원통형 세타를 외팔보로, 배열을 연속층으로 취급합니다.

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

E_bulk=2 GPa, r=2.1 μm, L=100 μm, s=8.5 μm, α₀=45°를 대입하면 약 179 kPa입니다. 이는 모델 추정치이지 측정값이 아닙니다. Autumn et al. (2006)은 분리한 세타 배열에서 수직 압축 83 ± 4.0 kPa, 자연스러운 끌림 방향 +45° 압축 86 ± 4.4 kPa, 반대 −45° 압축 110 ± 4.7 kPa를 측정했습니다. 배열은 방향에 따라 강성이 달라지는 탄성체이며 점탄성 접착테이프와 다릅니다. 모든 방향에서 기준을 충족한다는 뜻은 아닙니다([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 단일 강모 측정과 개체 전체의 이론적 외삽

2000년 *Nature* 논문에서 Autumn, Liang(Y. A. Liang), Kenny, Full은 반도체 미세 가공으로 제작한 고감도 2축 압저항 MEMS 캔틸레버 센서를 사용했습니다. 이들은 핀셋으로 분리한 강모 하나가 내는 접착력을 처음으로 직접 측정했습니다.

- <strong>단일 강모의 최대 전단 접착력(표면과 평행한 힘):</strong> 작은 법선 예하중을 준 뒤 강모를 표면과 평행하게 약 $5\,\mu\text{m}$ 끌었습니다. 이때 최대 힘은 $F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$ (약 $200\,\mu\text{N} \approx 20\,\text{mgf}$)였습니다.
- <strong>단일 세타의 법선 방향 인발 접착력:</strong> Autumn et al. (2002)은 분리한 세타를 MEMS 캔틸레버에 접촉시킨 뒤 떼어 내며 약 $40\,\mu\text{N}$의 법선 방향 접착력을 측정했습니다. 이는 초기 전단력이 아니며, 약 $5\,\mu\text{m}$ 미끄러뜨린 뒤 측정한 최대 전단력과는 다른 측정입니다.
- <strong>네 발의 법선 방향 인발 접착력에 대한 이론적 외삽 (세타 수 추정에 의존)</strong> $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$, 네 발의 세타 수 $2 \times 10^6$개를 가정하면 곱은 다음과 같습니다.
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (약 8.2\,\text{kgf})$$
  Autumn et al. (2000)은 발 하나에 약 500,000개, 네 발에 약 200만 개라고 추정했습니다. 모든 강모가 동시에 최대 전단력 $200\,\mu\text{N}$을 낸다면 이론적 상한은 다음과 같습니다.
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{강모/발} \times 4\,\text{발}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (약 41\,\text{kgf})$$
  Autumn과 Peattie(2002)의 별도 추정치는 토케이도마뱀붙이 한 개체에 강모 $6.5 \times 10^6$개입니다. 같은 가정이면 $1{,}300\,\text{N}$ (약 $133\,\text{kgf}$)입니다. 문헌의 강모 수 추정치는 서로 다릅니다. 두 결과 모두 모든 강모가 최적 방향으로 동시에 접촉한다고 가정한 이론값이며, 실제 측정 하중은 아닙니다.
- <strong>단순한 힘 비교의 해석:</strong> 질량 $50\,\text{g}$인 동물의 무게는 약 $0.5\,\text{N}$입니다. 세타 하나가 최대 전단력 $200\,\mu\text{N}$을 낸다고 가정하면 산술상 약 2,500개가 같은 크기의 힘을 냅니다. 이는 측정된 안전계수나 실제 접촉 수가 아니며 힘이 같은 방향으로 합산된다는 가정입니다. 약 $40\,\mu\text{N}$의 법선 인발 접착력은 다른 방향의 힘이므로 체중을 지탱하는 전단력으로 세지 않습니다.

## 4. 반데르발스 힘과 런던 분산력: 분자에서 거시적 접촉까지

도마뱀붙이의 스파튤라와 유리·반도체 표면 사이의 건식 부착에는 분자 간 반데르발스 상호작용이 기여합니다. 이를 정량화하려면 분자 쌍 사이의 힘과 실제 표면의 재료·기하를 구분해야 합니다. 아래의 식은 대표적인 이상화 모델이며, 실제 부착력을 그대로 예측하는 보편 법칙은 아닙니다.

### 4.1 반데르발스 상호작용의 세 성분

거리 $r$인 중성 분자 두 개 사이의 분산 영역에서 반데르발스 퍼텐셜은 보통 $r^{-6}$ 항들의 합으로 나타냅니다.

$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$

$r^{-6}$ 형태는 분자 간 거리가 대표적인 전자 전이 파장보다 훨씬 짧은 비지연 영역에서 적용됩니다. 거리가 그 파장보다 훨씬 커지면 지연 효과로 점근적 거리 의존성이 $r^{-7}$로 바뀝니다(Casimir–Polder 상호작용).

도마뱀붙이의 강모는 케라틴 기반이지만, 가장 바깥 표면을 균일한 비극성 β-케라틴 표면으로 단정해서는 안 된다. 표면 민감 분석 연구는 주걱돌기 표면에 정렬된 수 nm 두께의 지질막이 있음을 보고했으며, 분자 수준의 표면 화학은 계속 연구 중이다(Rasmussen et al., 2022; Holler et al., 2022). 살아 있는 도마뱀붙이의 발가락은 매우 소수성이었지만, 강한 소수성 및 친수성의 분극 가능한 표면에 비슷한 정도로 부착했다(Autumn et al., 2002). 가상의 비극성 분자 쌍에서는 영구 쌍극자와 관련된 Keesom 항과 Debye 항이 사라지지만 런던 분산력은 남을 수 있다. 이것만으로 도마뱀붙이 접착이 런던 상호작용만으로 생긴다고 결론 내릴 수는 없다.

열적 방향 평균 상호작용은 Keesom 항과 Debye 항으로 나타낸다.
$$U_{\text{Keesom}}(r)=-\frac{2}{3k_BT}\frac{p_1^2p_2^2}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Keesom}}=\frac{2p_1^2p_2^2}{3(4\pi\varepsilon_0)^2k_BT}$$
$$U_{\text{Debye}}(r)=-\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Debye}}=\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2}$$
### 4.2 런던 분산력의 양자역학적 유도

$z$축을 따라 거리 $r$만큼 떨어진 두 중성 구대칭 원자 또는 분자 $1$, $2$를 생각하자. 여기서 $r\gg a_0$이며 $a_0$는 보어 반지름이므로 전자 파동함수는 서로 겹치지 않는다. 런던의 드루드 진동자 모형에서는 각 입자의 원자가 전자 구름(유효 전하 $-e$, 질량 $m_e$)을 변위 $\hat{\mathbf{u}}_i=(\hat{x}_i,\hat{y}_i,\hat{z}_i)$, 운동량 $\hat{\mathbf{p}}_i$, 특성 공명 주파수 $\omega_i$를 갖는 3차원 등방성 양자 조화 진동자로 나타낸다. $\hbar\omega_i\approx I_i$이며, $I_i$는 제1 이온화 에너지로 대략 $10\,\text{eV}$ 규모다.

정전기장 $\mathbf{E}$에서는 고전적 복원력 $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$가 쌍극자 모멘트 $\mathbf{d}_i=e\mathbf{u}_i=\frac{e^2}{m_e\omega_i^2}\mathbf{E}$를 유도한다. 따라서 SI 단위에서 정적 전자 분극률 $\alpha_i$($\mathbf{d}_i=\alpha_i\mathbf{E}$)는 다음과 같다.

$$\alpha_i=\frac{e^2}{m_e\omega_i^2}$$

상호작용하지 않는 두 진동자의 비섭동 해밀토니안 $\hat{H}_0$은 다음과 같다.

$$\hat{H}_0=\sum_{i=1,2}\left(\frac{\hat{\mathbf{p}}_i^2}{2m_e}+\frac{1}{2}m_e\omega_i^2\hat{\mathbf{u}}_i^2\right)$$

바닥 상태 $|0,0\rangle=|0_x,0_y,0_z\rangle_1\otimes|0_x,0_y,0_z\rangle_2$의 총 영점 에너지는 $E_{0,0}^{(0)}=\frac{3}{2}\hbar(\omega_1+\omega_2)$이다. 바닥 상태 가우스 파동함수의 짝함수 대칭성 때문에 전기 쌍극자 연산자 $\hat{\mathbf{d}}_i=e\hat{\mathbf{u}}_i$의 기댓값은 정확히 0이다.

$$\langle0|\hat{\mathbf{d}}_i|0\rangle=\mathbf{0}$$

하지만 <strong>하이젠베르크 불확정성 원리($\Delta x_i\Delta p_{x,i}\ge\hbar/2$)</strong>에 따라 전자 구름은 원자핵에서 정지할 수 없다. 전자 구름은 지속적인 <strong>양자 영점 요동</strong>을 겪으므로 바닥 상태의 쌍극자 분산은 0이 아니다.

$$\langle0|\hat{\mathbf{d}}_i^2|0\rangle=e^2\langle0|\hat{x}_i^2+\hat{y}_i^2+\hat{z}_i^2|0\rangle=3e^2\left(\frac{\hbar}{2m_e\omega_i}\right)=\frac{3}{2}\hbar\omega_i\alpha_i\neq0$$

어느 한 순간 분자 1의 요동하는 <strong>순간 쌍극자</strong> $\hat{\mathbf{d}}_1$는 분자 2 위치에 전기장 $\mathbf{E}_{1\to2}$를 만들고, 같은 위상으로 상관된 쌍극자 $\hat{\mathbf{d}}_2$를 유도한다. $z$축 방향의 정전기 쌍극자-쌍극자 섭동 해밀토니안 $\hat{V}_{\text{dd}}$은 다음과 같다.

$$\hat{V}_{\text{dd}}=\frac{\hat{\mathbf{d}}_1\cdot\hat{\mathbf{d}}_2-3(\hat{\mathbf{d}}_1\cdot\hat{\mathbf{z}})(\hat{\mathbf{d}}_2\cdot\hat{\mathbf{z}})}{4\pi\varepsilon_0r^3}=\frac{e^2}{4\pi\varepsilon_0r^3}\left(\hat{x}_1\hat{x}_2+\hat{y}_1\hat{y}_2-2\hat{z}_1\hat{z}_2\right)$$

Rayleigh–Schrödinger 섭동 이론을 적용하자.

- <strong>1차 에너지 변화 $\Delta E^{(1)}$:</strong>
  $$\Delta E^{(1)}=\langle0,0|\hat{V}_{\text{dd}}|0,0\rangle=0$$
  이는 $\langle0|\hat{x}_i|0\rangle=\langle0|\hat{y}_i|0\rangle=\langle0|\hat{z}_i|0\rangle=0$이기 때문이다.
- <strong>2차 에너지 변화 $\Delta E^{(2)}$:</strong>
  $$\Delta E^{(2)}=-\sum_{(n_1,n_2)\neq(0,0)}\frac{|\langle n_1,n_2|\hat{V}_{\text{dd}}|0,0\rangle|^2}{E_{n_1,n_2}^{(0)}-E_{0,0}^{(0)}}$$
  $\hat{x}_i=\sqrt{\frac{\hbar}{2m_e\omega_i}}(\hat{a}_{x,i}+\hat{a}_{x,i}^\dagger)$의 생성 연산자는 바닥 상태 $|0\rangle$를 첫 번째 들뜬 상태 $|1\rangle$에만 연결한다. 행렬 원소는 $\langle1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$이고 들뜸 에너지 분모는 $E_{1,1}^{(0)}-E_{0,0}^{(0)}=\hbar(\omega_1+\omega_2)$이다. 따라서 두 진동자가 함께 들뜬 세 중간 상태 $|1_x,1_x\rangle$, $|1_y,1_y\rangle$, $|1_z,1_z\rangle$만 기여한다. 방향 계수 제곱의 합은 $1^2+1^2+(-2)^2=6$이다.
  $$U_{\text{London}}(r)=\Delta E^{(2)}=-\frac{6e^4}{(4\pi\varepsilon_0)^2r^6}\left(\frac{\hbar}{2m_e\omega_1}\right)\left(\frac{\hbar}{2m_e\omega_2}\right)\frac{1}{\hbar(\omega_1+\omega_2)}$$

$\frac{e^2}{m_e\omega_i}=\alpha_i\omega_i$를 대입하면 <strong>프리츠 런던의 1930년 분산 퍼텐셜</strong>을 얻는다.

$$U_{\text{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$

두 물질의 특성 들뜸 또는 이온화 주파수가 비슷하면($\omega_1\approx\omega_2=\omega_0$) 다음과 같은 표준형으로 단순화된다.

$$\boxed{U_{\text{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}\implies C_{\text{London}}=\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2}}$$

이 식에서 다음과 같은 물리적 결과를 볼 수 있다.

1. 환산 플랑크 상수 $\hbar$에 비례하므로 런던 분산력은 양자역학적 기여다. 도마뱀붙이의 접착에서는 여기서 다루는 여러 상호작용 중 하나다. 이 쌍 퍼텐셜만으로 거시적인 표면 접착력이나 벽을 오르는 능력을 결정할 수는 없으며, 이는 재료와 간격, 접촉 기하에도 좌우된다.
2. Keesom 배향 상호작용($\propto1/T$)과 달리 이상화된 런던 분산 항에는 단순한 $1/T$ 의존성이 없다. 이것만으로 공학적 접착제가 극저온에서도 성능을 유지한다고 결론 내릴 수는 없으며, 재료와 접촉계를 통째로 시험해야 한다.
3. 등방성 진동자 모형에서 분극 가능한 원자와 분자($\alpha>0$) 사이의 런던 분산 기여는 인력이며 방향에 무관하다. 그렇다고 모든 재료 조합의 거시적 접착력이 같다는 뜻은 아니다.

### 4.3 Hamaker 체적 적분과 구-평면 힘 법칙
평면 반무한체 위 거리 $z$에 있는 분자와, 이어서 평면 위 반지름 $R$인 구에 대해 부피 적분을 하면 다음을 얻는다.
$$U_{\text{mol-plane}}(z)=-\int_z^{\infty}dz'\int_0^{\infty}\frac{C\rho_2}{(\rho_{\text{cyl}}^2+z'^2)^3}\,2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}}=-\frac{\pi C\rho_2}{6z^3}$$
$$U_{\text{sphere-plane}}(D_0)=-\int_0^{\infty}\frac{\pi C\rho_2}{6(D_0+h)^3}\rho_1(2\pi Rh\,dh)=-\frac{\pi^2C\rho_1\rho_2R}{6D_0}=-\frac{A_HR}{6D_0}$$

고체의 Hamaker 상수는 재료에 따라 달라지며, 예시 범위는 $(0.4\text{–}4.0)\times10^{-19}\,\text{J}$입니다. 여기서는 대표값으로 $10^{-19}\,\text{J}$($100\,\text{zJ}$)를 사용합니다.

이 적분으로 분자-평면 퍼텐셜은 $z^{-3}$에, 구-평면 퍼텐셜은 $D_0^{-1}$에 비례한다. $A_H=\pi^2 C
ho_1
ho_2$는 Hamaker 상수이다.

 하마커 근사와 구-평면 접촉 모델

하마커는 분자 쌍의 $-C/r^6$ 퍼텐셜을 두 물체의 체적에 걸쳐 합산해 거시적 인력을 추정했습니다. 두 재료의 분자 수밀도를 $\rho_1,\rho_2$라 두면, 비지연 상호작용의 하마커 상수는
$$A_H=\pi^2 C\rho_1\rho_2$$
로 씁니다. 구형 끝단 반경 $R$이 표면 간격 $D_0$보다 훨씬 큰 구-평면 근사에서
$$U_{\mathrm{sphere-plane}}(D_0)=-\frac{A_HR}{6D_0},\qquad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2}.$$
평행한 두 평면의 인력 압력은 $P_{\mathrm{vdW}}=A_H/(6\pi D_0^3)$입니다.

예를 들어 $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$, $D_0=0.35\,\mathrm{nm}$를 가정하면 구-평면 모델은 약 $13.6\,\mathrm{nN}$을 줍니다. 단일 스파튤라의 AFM 측정에서는 약 $10\,\mathrm{nN}$의 인력이 보고되었습니다. 두 값은 자릿수 수준에서 비슷하지만, 계산은 가정한 재료상수·끝단 곡률·간격에 의존하며 실제 접촉 형상과 환경을 재현하지 않습니다 ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

단위 면적당 열역학적 접착 일은 평형 간격부터 무한 거리까지 인력 압력을 적분해 구한다.
$$W_{\text{ad}}=\int_{D_0}^{\infty}P_{\text{vdW}}(D)\,dD=\int_{D_0}^{\infty}\frac{A_H}{6\pi D^3}\,dD=\frac{A_H}{12\pi D_0^2}$$
가정한 $A_H=1.0\times10^{-19}\,\text{J}$와 $D_0=0.35\,\text{nm}$를 대입하면 $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$ ($\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$)이다. 이상적인 Lennard–Jones 6–12 퍼텐셜은 다음과 같다.
$$w(D)=-\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2-\frac{1}{4}\left(\frac{D_0}{D}\right)^8\right],\qquad D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$$
$$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa}$$
이 값은 이상화된 국소 이론 강도이며, 도마뱀붙이 발의 접착력을 측정한 값은 아니다.

### 4.4 리프시츠 이론과 실제 표면

하마커의 쌍별 합산은 조밀한 물질에서의 전자기적 다체 효과를 충분히 반영하지 못할 수 있습니다. 카시미르–리프시츠 이론은 두 재료 1, 2가 매질 3을 사이에 둔 상호작용을 각 재료의 주파수 의존 유전 응답으로 다룹니다. 광학 주파수 근사에서 흔히 쓰는 형태의 예는 다음과 같습니다.

$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}\left(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2}\right)}.$$

첫 번째 항은 0주파수의 정전기 및 극성 기여(Keesom, Debye)를 근사합니다. 두 번째 항은 주 전자 흡수 주파수 $\omega_e\approx3\times10^{16}\,\text{rad/s}$를 사용해 광학 분산(London)을 근사합니다. 이 두 항 근사는 주파수 의존성을 단순화한 것이며 세 매질의 전체 유전 응답을 대체하지 않습니다. 따라서 굴절률만으로 실제 접착을 유일하게 예측할 수는 없습니다.

이 틀은 가능한 메커니즘을 제시하지만, 실험 결과는 시험한 조건에서 관찰된 거동에 한정됩니다.

1. <strong>소수성 GaAs에서 왜 접착이 일어날 수 있을까요?</strong> GaAs는 물을 튕겨 내지만 가시광선 영역 굴절률이 약 $n_2\approx3.3\text{–}3.8$로 높습니다. 광학 근사에서는 이 차이가 London 분산 항에 기여할 수 있습니다. 이는 모델에 근거한 설명입니다. Autumn 등(2002)은 GaAs와 유리를 직접 비교한 것이 아니라 GaAs와 Si를 비교했습니다. 발가락 전단응력은 GaAs에서 $0.213\pm0.007\,\text{N/mm}^2$, Si에서 $0.218\pm0.008\,\text{N/mm}^2$였으며 유의한 차이가 없었습니다($P>0.5$; [원 논문](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).
2. <strong>건조 PTFE에서는 왜 접착이 약할까요?</strong> 건조 PTFE에서 약한 접착이 보고되었습니다. 낮은 굴절률과 분극 응답이 기여할 수 있지만, 그것만으로 원인을 확정할 수는 없습니다. Stark 등(2013)은 전체 개체 시험에서 건조 PTFE의 전단 접착이 약하고 물속 PTFE에서는 더 강하다고 보고했습니다([원 논문](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/); [2015년 연구](https://doi.org/10.1098/rsif.2015.0464)).
3. <strong>물속에서 접착은 어떻게 달라질까요?</strong> 매질 3이 공기에서 물로 바뀌면 유전 응답과 계면 에너지도 달라집니다. Stark 등(2013)은 친수성 표면에서는 물속 전단 접착이 감소하고, 중간 정도로 젖는 표면이나 소수성 시험면에서는 차이가 없으며, PTFE에서는 물속 접착이 더 강하다고 보고했습니다. 2014년 연구는 초소수성 발가락 패드 주위의 공기층(플라스트론)이 계면에서 물을 밀어내는지 조사했습니다([원 논문](https://pubmed.ncbi.nlm.nih.gov/24944119/)). 이 결과는 물속 접착이 표면과 시험 조건에 따라 달라짐을 보여 주며, 모든 소수성 표면에 동일한 메커니즘이나 접착력이 적용된다는 뜻은 아닙니다.

가시광선 굴절률은 분산 상호작용의 대략적인 지표일 뿐입니다. 세 매질의 주파수 의존 유전 응답을 모두 다루지 않고서는 표면별 Hamaker 상수나 접착력을 유일하게 순위화할 수 없습니다. GaAs/Si 측정과 PTFE의 건조·수중 결과만으로 정확한 Hamaker 상수나 미끄러짐의 단일 원인이 결정되지는 않습니다.


## 5. 접촉을 나누면 접착력이 커질 수 있는 이유: JKR 접촉 역학과 접촉 분할 원리

이제 접촉을 분할하면 접착에 왜 유리할 수 있는지 설명하는 접촉 역학을 살펴본다. 발바닥 패드의 전체 겉보기 면적 $A_0$가 같다면, 왜 이를 그렇게 많은 나노 크기 스파튤라로 나누는가? 과거 추정에서는 네 발 전체에 약 10억~20억 개가 있는 것으로 보았다.

벽의 미세한 거칠기에 맞춰 변형되는 것은 기하학적 이유 중 하나다. 또 다른 근거는 Arzt, Gorb, Spolenak(2003)의 이상화된 결과다. 전체 면적이 일정하고 접촉들이 서로 비슷하다고 가정하면, 면적을 $N$개의 접촉으로 나눌 때 총 분리력이 $\sqrt{N}$에 비례해 커질 수 있다. 이 관계는 모델의 가정에 따른 것이며 실제 모든 스파튤라가 동시에 하중을 지탱한다는 뜻은 아니다.

### 5.1 JKR 분리력의 유도 (Johnson, Kendall, Roberts, 1971)

고전 Hertz 접촉역학은 표면 응착을 무시합니다. 반경 $R$인 탄성 구를 평면 기판에 압축 하중 $P$로 누르면 반경 $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$인 접촉을 형성합니다. 표면 응착을 무시하므로 Hertz 이론은 인장 하중을 지탱하지 못하고 분리력을 0으로 예측합니다. 1971년 Kenneth L. Johnson, Kevin Kendall, Alan D. Roberts는 Griffith 파괴역학의 관점에서 열역학적 응착 일 $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$을 탄성 접촉 이론에 포함했습니다 (*Proc. R. Soc. Lond. A* 324:301–313). 반데르발스 접촉에서는 $W_{\text{ad}}\approx A_H/(12\pi D_0^2)\approx30\text{–}60\,\text{mJ/m}^2$로 추정합니다. 유효 탄성률은 $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$입니다.

전체 에너지는 탄성 변형 에너지, 외부 하중의 퍼텐셜 에너지, 그리고 접촉 면적 $\pi a^2$ 형성으로 얻는 표면 에너지 $U_S=-\pi a^2W_{\text{ad}}$로 구성됩니다. 접촉 반경에 대해 전체 에너지를 최소화하면 JKR 평형식이 나옵니다.

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

외부 하중이 없어도($P=0$) 표면 에너지는 유한한 접촉 반경 $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$을 만듭니다. 인장 하중($P<0$)을 높이면 제곱근 안 판별식이 0에 이르는 순간 해가 불안정해집니다.

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

따라서 구형 접촉의 최대 분리력은 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$입니다. 반경이 작고 더 단단한 접촉에 적용되는 DMT 극한에서는 계수가 $2\pi W_{\text{ad}}R$로 바뀝니다. JKR과 DMT 모두 분리력이 반경에 선형 비례한다고 예측하지만 Maugis–Dugdale (1992) 중간 영역에서는 계수가 달라집니다. 접촉이 같은 역학 영역에 머무는지 확인하지 않고 같은 스케일링 법칙을 적용해서는 안 됩니다.

### 5.2 접촉 분할에 따른 $\sqrt{N}$ 증폭 유도

겉보기 반경 $R_0$, 투영 면적 $A_0=\pi R_0^2$인 구형 패드 하나를 생각합니다. JKR 분리력은 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$입니다. 같은 면적을 점유율을 유지하면서 반경 $r_N$인 서로 닮은 $N$개의 구형 하위 접촉으로 나누면:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

하위 접촉 하나의 분리력은 $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$로 줄어듭니다. $N$개 접촉이 병렬로 작용하고 하중을 나눠 받는다면 이상적인 전체 분리력은:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

따라서 이상 모델에서는 접촉을 $10^9$개 요소로 나누면 힘이 약 $\sqrt{10^9}\approx31,623$배 커집니다. 기하학적으로 총 접촉 둘레도 $2\pi R_0$에서 $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$로 증가합니다. 이 유도는 겉보기 면적과 표면 조건이 비슷하다고 가정합니다. 실제 모든 접촉이 동시에 하중을 지탱한다거나 역학 영역을 넘나들어도 같은 증폭률을 유지한다는 보장은 없습니다.

예를 들어 $N=100$이면 이상적인 증폭률은 $\sqrt{100}=10$배이고, $N=10\,000$이면 $\sqrt{10^4}=100$배입니다.

### 5.3 비교 접착 구조의 알로메트릭 스케일링

기하학적 등척 스케일링에서 체질량 $m$은 대표 길이 $L$의 세제곱에 비례해 증가하고($m\propto L^3$), 발바닥 면적은 $A_0\propto L^2\propto m^{2/3}$에 따라 증가합니다. 이상적인 JKR 힘($F_{\text{total}}\propto\sqrt{N}R_0$)이 체중에 맞춰 증가하려면 $N\propto m^{4/3}$이어야 합니다. 따라서 말단 접촉의 면밀도 $\rho_A=N/A_0$는 다음과 같이 스케일됩니다.

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb, Spolenak(2003)은 여러 동물 집단의 털형 접착 구조에서 말단 요소 밀도를 비교했습니다. 논문이 보고한 회귀식은 $\log N_A=13.8+0.699\log m$($m$: kg, $N_A$: $\text{m}^{-2}$, $R=0.919$)으로, 이론적 기울기 $2/3$에 가깝습니다. 논문은 300종의 측정을 보고하지 않았으며 보편 법칙도 입증하지 않습니다. 연구된 동물의 말단 요소 직경은 $0.2$–$5.0\,\mu\text{m}$ 범위였습니다. 이 모델은 가정하에서 질량과 접촉 밀도의 관계를 제시할 뿐, 구체적인 진화 경로를 입증하지 않습니다.

### 5.4 결함 둔감성과 프랙탈 거친 표면에 대한 적응

나노미터 규모로 접촉을 세분화하면 이상화된 $\sqrt{N}$ 규칙 외에도 파괴역학의 고려 사항이 생깁니다.
여기서 다루는 나노미터 규모 접촉 반지름은 약 $r_N \approx 50\text{–}100\,\text{nm}$입니다.

1. **Tabor 매개변수와 JKR–DMT 전이.** 무차원 Tabor 매개변수는 접착 접촉의 역학적 영역을 구분하는 데 도움이 됩니다:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   $\mu_T \gg 5$이면 JKR 한계에 가까워 $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$이고, $\mu_T \ll 0.1$이면 DMT 한계에 가까워 $F_{\text{pull}} = 2\pi W_{\text{ad}}R$입니다. 중간의 Maugis–Dugdale 영역에서는 계수가 전이 매개변수에 의존하며, 그 매개변수는 접촉 크기에도 좌우됩니다. 그러므로 서로 다른 영역을 가로지르는 접촉에 같은 계수나 보편적인 $\sqrt{N}$ 규칙을 적용할 수 없습니다.

2. **접촉 형상 민감도와 임계 반경(Gao와 Yao, 2004).** 결함과 균열은 응력을 집중시켜 접착 강도를 이론 강도 $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$보다 낮출 수 있습니다. Gao와 Yao의 원통형 섬유 모델이 제시하는 임계 반경 관계는 다음과 같습니다:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   예시 매개변수 $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$, $\sigma_{\text{th}} \approx 30\,\text{MPa}$를 넣으면:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   이 임계 반경은 모델과 매개변수에 따라 달라집니다. 스파튤라 폭과는 다른 양이며, 보고된 폭 100–200 nm와 동일하게 비교할 수 없습니다. 또한 모든 실제 스파튤라에서 균열이 생기지 않는다거나 진화가 폭을 이 반경에 맞췄다는 증거가 아닙니다.

3. **프랙탈 거칠기와 계층 구조.** 일부 자기아핀 표면은 파워 스펙트럼 $C(q)\propto q^{-2(1+H)}$로 근사할 수 있으며, 지수 $H$는 재료와 측정 범위에 따라 달라집니다. Yao와 Gao(2006)의 계층형 섬유 이론 모델은 가정 아래 여러 규모에서 결함 허용성이 커질 것으로 예측합니다. 섬유 자체의 파단은 그 허용성에 한계를 주므로, 이 모델이 균열 전파나 실제 접착 시스템의 파손을 배제하지는 않습니다.

---

## 6. 방향성 응착과 발가락 패드의 분리


### 6.1 일반 모델로서의 Kendall 탄성 필름 박리 방정식(1975)

Kendall(1975) 방정식은 강체 기판에서 일반적인 탄성 필름을 박리할 때 필름의 신장을 포함해 설명합니다.

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

이 식에서 $R(\dot{c})$는 균열 속도 $\dot{c}$에서의 단위 면적당 계면 파괴 에너지입니다. 열역학적 접착 일과 같은 양이 아니며 균열 속도에 따라 달라질 수 있습니다.

박리 전선이 $\Delta x$만큼 진행할 때($b$: 폭, $d$: 두께, $E$: 탄성률) 각 에너지 항은 다음과 같습니다.
1. 새 계면 형성 에너지: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. 저장된 탄성 변형 에너지: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. 외력이 한 일: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
에너지 수지 $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$를 $b\Delta x$로 나누면 위 식이 됩니다. 이는 일반 필름 모델이며 도마뱀붙이 발가락 모델은 아닙니다.


이는 일반적인 필름 모델이며, 그 자체로 도마뱀붙이 발가락의 분리를 검증한 모델은 아닙니다.

일반 박막 모델의 극한에서 $\theta\to0$이면 기하학적 항이 사라지고 탄성 신장이 힘을 결정합니다. 신장을 무시할 수 있는 박막에서는 $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$가 됩니다. 이 이상화된 극한은 도마뱀붙이 발가락이나 강모의 분리를 정량적으로 설명하지 않습니다.

### 6.2 마찰 응착과 측정된 분리 각도

Autumn 등(2006)은 분리한 강모 배열과 살아 있는 도마뱀붙이의 발가락을 측정했습니다. 평균 분리 각도는 살아 있는 발가락에서 $25.5\pm0.2^\circ$($N=181$), 분리한 배열에서 $24.6\pm0.9^\circ$, 개별 강모에서 $30.0\pm0.27^\circ$였습니다. 시험한 힘 범위에서 접착은 전단력에 따라 증가했고 분리 각도는 거의 일정했습니다. 이에 저자들은 발가락 분리를 거시적인 테이프 박리로 설명하는 가설을 기각하고 마찰 응착 모델을 제시했습니다. 발가락 과신전은 분리 때 관찰되는 움직임이지만, Kendall 방정식이 도마뱀붙이의 분리력이나 시간을 예측한다는 증거는 아닙니다.

```mermaid
flowchart TD
    subgraph Attach["부착: 전단력 의존 마찰 응착"]
        A1["발가락 패드가 기판에 접촉"] --> A2["세타 배열을 자연 곡률 방향으로 전단"]
        A2 --> A3["전단력이 커질수록 응착력이 증가"]
    end
    subgraph Detach["분리: 관찰된 발가락 과신전"]
        D1["분리 중 발가락이 과신전"] --> D2["평균 분리 각도: 살아 있는 발가락 25.5 ± 0.2°"]
        D2 --> D3["분리한 배열: 24.6 ± 0.9°; 분리한 세타: 30.0 ± 0.27°"]
    end
    Attach --> Detach
```

## 7. 건식 자가 세정(Self-Cleaning)과 우주 데브리 포획 로봇 응용


### 7.1 접촉에 의한 건식 자가 세정(Hansen & Autumn, 2005)

Hansen과 Autumn은 평균 반경 $2.5\,\mu\text{m}$인 실리카–알루미나 미세 구슬로 살아 있는 도마뱀붙이 발가락과 분리된 세타 배열을 오염시킨 뒤, 깨끗한 유리와 반복 접촉할 때의 전단력을 측정했습니다. 모의 보행 8회 후 살아 있는 발가락은 오염으로 잃은 힘의 평균 $35.65\%$(SD $34.09\%$)를 회복했고, 이는 발가락 하나로 몸무게를 지탱하기에 충분했습니다. 분리한 세타 배열은 모의 접촉 4회 후 잃은 힘의 평균 $51.00\%$(SD $23.64\%$)를 회복했습니다.

저자들은 구형 입자와 벽, 그리고 입자와 스파튤라 사이의 상호작용 에너지를 비교했습니다. 입자 반경이 $R_p=2.5\,\mu\text{m}$이고 스파튤라 곡률 반경이 $R_s=0.1\,\mu\text{m}$인 모델에서는, 입자가 벽에서보다 스파튤라에서 더 떼어내기 어려워지려면 26개를 넘는 스파튤라가 동시에 접촉해야 합니다. 이는 Hamaker 상수와 틈 간격이 비슷하다는 가정에 따른 값이며, 상수 차이가 최대 2배라면 임계값은 13개입니다. 틈 간격은 측정되지 않았고, 저자들은 실제로 한 입자에 접촉하는 스파튤라 수가 비교적 적다고 보고했습니다. 따라서 깨끗한 기판으로 입자가 옮겨간다는 설명은 모델에 근거합니다. 가장 먼 라멜라 위의 반경 $2.5\,\mu\text{m}$ 입자와 보행 빈도 30 Hz를 가정한 계산에서, 입자에 작용하는 관성력은 스파튤라 하나의 접착력보다 두 자릿수 이상 작았습니다. 따라서 발의 움직임만으로 기본 세정 메커니즘을 설명할 수 없습니다. 과신전 같은 발가락 움직임이 입자를 미끄러뜨리거나 굴려 제거를 도울 수는 있지만, 기본 과정은 입자와 기판의 상호작용으로 설명해야 합니다.

### 7.2 도마뱀붙이 모사 접착재와 우주 그리퍼

1. <strong>미세 가공 기둥(Geim et al., 2003)</strong>: Andre Geim과 동료들은 폴리이미드 미세 기둥을 제작하고 작은 Spider-Man 인형을 유리에 붙여 보였습니다.

2. <strong>사람의 유리벽 등반(Hawkes et al., 2015)</strong>: Stanford 연구진은 도마뱀붙이 모사 접착 패치에 하중 분산 장치를 결합해, 70 kg인 사람이 손당 $140\,\text{cm}^2$의 접착 면적으로 수직 유리를 오르게 했습니다([논문](https://doi.org/10.1098/rsif.2014.0675)). 이와 별도로 JPL은 무중력 비행기 시험에서 떠 있는 표적을 “거의 0에 가까운 힘”으로 놓았다고 설명합니다. 이는 기관의 표현이며 측정된 힘이 정확히 0이었다는 뜻은 아닙니다([JPL 프로젝트](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)). 별도의 DARPA Z-Man 시연에서는 약 99 kg인 등반자가 약 7.6 m 유리벽을 오르내렸고, 한 시험에서는 약 23 kg의 추가 하중도 운반했습니다([DARPA 보고서](https://www.darpa.mil/news/2014/z-man-program-demonstration)).

3. <strong>탄소 나노튜브 배열(Qu et al., 2008)</strong>: 위쪽 끝이 휘고 얽힌 수직 정렬 탄소 나노튜브는 약 $100\,\text{N/cm}^2$의 전단 접착력을 냈고, 수직 방향 접착력은 훨씬 약해 쉽게 떼어낼 수 있었습니다. 논문 초록은 이 전단 접착력이 도마뱀붙이 발의 값보다 거의 10배라고 보고합니다([논문](https://doi.org/10.1126/science.1159503)).

4. <strong>NASA JPL 그리퍼와 ISS Astrobee</strong>: JPL은 30종이 넘는 우주선 표면과 $-60\,^{\circ}\text{C}$ 열진공 챔버에서 시험했다고 보고하지만, 성능 유지율은 제시하지 않습니다([2014년 JPL 보고서](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)). NASA는 2021년 ISS에서 Astrobee와 함께한 별도의 도마뱀붙이 모사 접착재 시험을 보고했습니다([NASA 보고서](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

---

## 8. 결론: 여러 규모에 걸친 도마뱀붙이의 부착

도마뱀붙이의 부착은 분자간 힘, 계층 구조, 접촉 역학, 보행 중 움직임이 결합된 현상입니다. 건조 조건의 실험은 반데르발스 상호작용의 중요한 기여를 뒷받침하지만, 모든 환경에서 거칠기나 습도 등 다른 요인이 무시될 수 있음을 뜻하지는 않습니다.

가정한 매개변수를 넣은 구-평면 Hamaker 모델은 단일 스파튤라에 대해 약 13.6 nN의 예시적 추정치를 줍니다. Huber 등은 개별 스파튤라의 AFM 부착력을 약 10 nN으로 측정했습니다. 이는 자릿수 수준의 일치이지 실제 접촉 형상과 환경의 재현을 뜻하지 않습니다. 강모 배열의 유효 탄성률은 하중 방향에 따라 달라지며, 약 100 kPa의 Dahlquist 값은 감압성 접착제에 대한 경험적 지침이지 보편적 보장은 아닙니다. 총면적을 고정한 이상화 JKR 모델에서는 접촉을 N개로 나눌 때 분리력이 √N에 비례하지만, 실제 모든 스파튤라가 함께 하중을 지거나 동물의 최대 지지 하중을 정한다는 뜻은 아닙니다. 실험에서는 전단력 의존 마찰 응착, 분리 중 발가락 과신전, 특정 조건에서의 접촉 자가 세정이 관찰되었습니다. Kendall 박막 박리 방정식은 일반 모델이지 도마뱀붙이의 분리력이나 시간을 측정한 법칙은 아닙니다.


이 결과는 또한 도마뱀붙이의 부착을 하나의 방정식이나 재료 특성만으로 설명할 수 없음을 보여 줍니다.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.

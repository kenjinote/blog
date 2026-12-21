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

아리스토텔레스(기원전 384–322년)는 *Historia Animalium* 제9권 9장에서 딱따구리가 머리를 아래로 향한 채 나무를 오르내리는 모습을 묘사하며 이를 게코도마뱀에 비유합니다. 이 대목의 주어는 딱따구리이며, 게코가 거꾸로 달리는 모습을 직접 기술한 것은 아닙니다. 여기서는 고대의 비교 표현으로 소개합니다([제9권 9장 영어 번역](https://penelope.uchicago.edu/aristotle/histanimals9.html)).

토케이도마뱀붙이(*Gekko gecko*)는 큰 도마뱀붙이 종이며, 몸 크기는 성별과 개체에 따라 다릅니다. 다른 종인 *Hemidactylus garnotii*의 수직 등반 연구에서는 최고 속도 $0.77\,	ext{m/s}$와 보행 주기 $15\,	ext{Hz}$가 보고되었습니다. 또 다른 연구에서는 일반적인 걸음 간격이 약 $20\,	ext{ms}$라고 보고합니다. 속도와 보행 양상은 종과 조건에 따라 달라지므로 이 수치가 모든 경우에 적용되지는 않습니다([수직 등반](https://pubmed.ncbi.nlm.nih.gov/16391348/), [발가락 접착·분리](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

도마뱀의 발가락 패드는 액체 접착제가 아니라 케라틴 세타를 이용해 건식 접착을 합니다. 자주 인용되는 약 $130\,\text{kgf}$라는 추정치는 토케이도마뱀의 세타 약 650만 개가 모두 동시에 최대 힘으로 붙는다고 가정한 값입니다. 이는 이론적 외삽이지 도마뱀이 실제로 그 하중을 지탱했다는 실험 결과가 아닙니다. 실제 힘은 표면에 닿는 세타의 수와 방향에 좌우됩니다([Autumn과 Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

도마뱀은 어떻게 수직면을 오르고 접착과 분리를 빠르게 전환할까요? 이어지는 내용에서는 반데르발스 힘, 접촉 역학, 발가락 움직임을 살펴보며 이론적 힘 추정치와 실제 관찰된 등반 성능을 구분합니다.

---

## 2. 실험 결과로 접착 가설 평가하기

도마뱀붙이의 접착을 설명하기 위해 흡착, 분비물, 단순 마찰, 기계적 맞물림, 정전기력, 모세관력 등이 제안되어 왔습니다. 2000년과 2002년 연구는 특정 예측을 시험했으며, 모든 표면·습도·움직임 조건에서 다른 힘이 전혀 기여하지 않는다는 것을 증명한 것은 아닙니다.

2000년 연구에서는 올바른 방향으로 놓고 표면에 수직으로 예압한 단일 세타가 약 5 μm 미끄러진 뒤 평균 최대 194 ± 25 μN의 접착력을 냈습니다(n=28). 매끄러운 센서 표면에서도 힘이 측정되었으며, 결과는 분자 간 접착과 일치합니다. 모든 세타가 동시에 최대 접촉한다는 가정으로 계산한 개체 전체의 힘은 이론적 외삽이지 실제 도마뱀이 발휘한 힘은 아닙니다. 이 결과가 다른 표면에서 가능한 모든 기계적 기여를 배제하는 것도 아닙니다([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

2002년에는 분극성이 높은 기판에서 살아 있는 토케이도마뱀붙이의 발가락과 분리한 세타를 비교했습니다. 강한 소수성 GaAs에서 발가락 전단응력은 0.213 ± 0.007 N/mm², Si에서는 0.218 ± 0.008 N/mm²였으며 유의한 차이가 없었습니다(P > 0.5). 이는 모세관 물 다리가 필수라는 설명에 반하고, 시험 조건에서 반데르발스 접착을 지지합니다. 습도의 모든 부차적 영향을 배제하지는 않습니다([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

이 증거에 따르면 흡착이나 마찰만으로는 관찰된 접착을 설명할 수 없고, 분비물이 주요 기전이라는 근거도 없습니다. 정전기 인력이나 모세관 다리 역시 필수 설명으로 뒷받침되지 않습니다. 마찰은 접착과 함께 작용할 수 있으며, 거친 표면의 기계적 맞물림이나 습도 영향이 언제나 0이라는 뜻도 아닙니다. 이 연구들은 시험된 조건의 건식 접착에서 반데르발스 상호작용이 중요한 역할을 한다는 설명을 지지합니다.

## 3. 토케이도마뱀붙이 발바닥의 7단계 계층 구조와 달퀴스트 기준 (Dahlquist Criterion)

반데르발스 힘은 작동 거리가 $D_0 \approx 0.3\text{–}0.4\,\text{nm}$에 불과한 극단적인 단거리 힘이다. 표면 거칠기의 장벽을 넘어 발바닥 전체를 원자 간 거리까지 밀착시키기 위해 도마뱀붙이는 7자릿수 스케일의 계층 구조를 진화시켰다.

```mermaid
flowchart TD
    L1["1단계: 토케이도마뱀붙이 개체 (Gekko gecko)"] --> L2["2단계: 네 발과 20개의 발가락 (Digits)<br/>발끝에서부터 위로 말아 올리는 과신전(Digital Hyperextension) 가능"]
    L2 --> L3["3단계: 발가락 밑 주름판 (박판: Scansors / Lamellae)<br/>발가락당 15–20개의 기와 모양 박판 | 4발 총 면적 A₀ ≈ 220 mm²"]
    L3 --> L4["4단계: 마이크로 강모 배열 (Setae)<br/>길이 L ≈ 100 μm, 직경 d ≈ 4.2–5 μm | 밀도 ~ 14,000개/mm² (4발 합계 약 200만–300만 개)"]
    L4 --> L5["5단계: 다단계 미세 가지 (Branches)<br/>각 강모 끝이 직경 1–2 μm의 유연한 가지로 수차례 분기"]
    L5 --> L6["6단계: 나노 주걱 돌기 (스파튤라: Spatulae)<br/>강모 1개당 100–1,000개의 삼각형 나노 팁 | 폭 ~ 200 nm, 끝 두께 ~ 5 nm (4발 합계 약 10억–20억 개!)"]
    L6 --> L7["7단계: β-케라틴 단백질 사슬과 양자 쌍극자<br/>간격 D₀ ≈ 0.35 nm에서 런던 분산력으로 기판 원자와 응착"]
```

### 3.1 라멜라에서 강모와 스파튤라까지

발가락 하나에는 약 15–20개의 겹친 라멜라가 있으며, 네 발가락 패드의 겉보기 총면적은 약 $220\,\text{mm}^2$이다. 혈액이 찬 혈관동과 측면 힘줄망은 패드가 밀리미터 규모의 표면 요철을 따라가도록 돕는다.

라멜라에는 β-케라틴 강모가 빽빽하게 나 있다. 길이는 약 $30$–$130\,\mu\text{m}$, 지름은 $4.2$–$5\,\mu\text{m}$이며, 추정 밀도는 $\text{mm}^2$당 약 14,000개다. Autumn 등(2000)은 발 하나에 약 500,000개, 네 발에 약 $2\times10^6$개라고 추정했다. 면적과 밀도를 곱하면 약 $3.08\times10^6$개가 되며, 총수는 계수 방법에 따라 달라진다.

각 강모는 여러 번 갈라져 약 100–1,000개의 스파튤라로 끝난다. 끝의 납작한 구조는 폭 약 $200\,\text{nm}$, 두께 $5$–$10\,\text{nm}$이며 줄기는 약 $0.5\,\mu\text{m}$다. 네 발 전체의 스파튤라 수는 약 $2\times10^8$–$2\times10^9$개로 추정된다. 이는 연구의 추정치이며 개체마다 고정된 수는 아니다.

### 3.2 유효 탄성률과 달퀴스트 기준: 모델과 측정

달퀴스트 기준은 감압 접착제의 경험적 지침으로, 실온·1 Hz에서 약 100 kPa 이하의 영률이 점착성과 관련됩니다. 보편적 물리 법칙이나 도마뱀붙이 접착력의 직접 측정 기준은 아닙니다.

단순화된 모델은 기울어진 원통형 세타를 외팔보로, 배열을 연속층으로 취급합니다.

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

E_bulk=2 GPa, r=2.1 μm, L=100 μm, s=8.5 μm, α₀=45°를 대입하면 약 179 kPa입니다. 이는 모델 추정치이지 측정값이 아닙니다. Autumn et al. (2006)은 분리한 세타 배열에서 수직 압축 83 ± 4.0 kPa, 자연스러운 끌림 방향 +45° 압축 86 ± 4.4 kPa, 반대 −45° 압축 110 ± 4.7 kPa를 측정했습니다. 배열은 방향에 따라 강성이 달라지는 탄성체이며 점탄성 접착테이프와 다릅니다. 모든 방향에서 기준을 충족한다는 뜻은 아닙니다([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 정량적 힘 예산: 단일 스파튤라에서 개체 전체의 이론적 상한까지

- <strong>단일 스파튤라(Spatula) 인장력</strong>: $F_{\text{spatula}} \approx 10\,\text{nN}$ (Huber et al., 2005 AFM 측정).
- <strong>단일 강모(Seta) 응착력</strong>: 평균 $F_{\text{seta}} \approx 40\,\mu\text{N}$; 수직 예하중 후 평행하게 $5\,\mu\text{m}$ 끌었을 때 최대 전단력 <strong>$F_{\parallel,\text{seta, max}} = 194 \pm 25\,\mu\text{N} \approx 200\,\mu\text{N}$</strong> (Autumn et al., 2000 *Nature*).
Autumn et al. (2000)은 최대 약 $15\,\mu\text{N}$의 법선 예하중 뒤 표면과 평행하게 약 $5\,\mu\text{m}$ 끌었을 때 단일 강모의 최대 전단력 $194\pm25\,\mu\text{N}$을 측정했다. $40\,\mu\text{N}$은 다른 조건에서의 일반적인 접착력에 대한 보수적 추정치다. 강모 200만 개를 가정하면 이 값으로 $80\,\text{N}$이 된다. 최대 힘을 적용할 때 Autumn et al. (2000)의 발당 약 $500{,}000$개 추정은 총 $2\times10^6$개와 이론상 $400\,\text{N}$을 준다. 면적과 밀도를 이용한 거친 계산($220\,\text{mm}^2\times14{,}000\,\text{개/mm}^2$)은 $3.08\times10^6$개와 $616\,\text{N}$을 준다. Autumn과 Peattie (2002)의 별도 $6.5\times10^6$개 추정은 $1{,}300\,\text{N}$에 해당한다. 모두 동시에 이상적으로 접촉한다는 가정의 이론적 상한이며 실험으로 입증된 하중이 아니다.

별개의 생체 내 비교에서 Irschick et al. (1996)은 거의 수직인 표면에서 *Gekko gecko*의 평균 매달림 힘을 $20.04\pm1.33\,\text{N}$으로 보고했다. 실험에서는 앞발 두 개를 힘 측정판에 올리고 동물을 아래쪽으로 당겼으므로, 네 발 전체의 측정값은 아니다. 표본의 평균 체중은 $43.4\pm1.48\,\text{g}$이었다. 이 측정은 이론적 상한과 구분해야 하며, 계산된 하중을 동물이 운반할 수 있다는 증거가 아니다.

---

## 4. 반데르발스 힘과 런던 분산력: 분자에서 거시적 접촉까지

도마뱀붙이의 스파튤라와 유리·반도체 표면 사이의 건식 부착에는 분자 간 반데르발스 상호작용이 기여합니다. 이를 정량화하려면 분자 쌍 사이의 힘과 실제 표면의 재료·기하를 구분해야 합니다. 아래의 식은 대표적인 이상화 모델이며, 실제 부착력을 그대로 예측하는 보편 법칙은 아닙니다.

### 4.1 반데르발스 상호작용의 세 성분

거리 $r$인 중성 분자 두 개 사이의 분산 영역에서 반데르발스 퍼텐셜은 보통 $r^{-6}$ 항들의 합으로 나타냅니다.

$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$

케이솜 성분은 영구 쌍극자 사이의 열적 배향 상호작용, 데바이 성분은 영구 쌍극자가 다른 분자에 유도하는 쌍극자와의 상호작용, 런던 성분은 순간적인 양자 요동이 유도하는 쌍극자 사이의 분산력입니다. 비극성 분자에서는 앞의 두 성분이 사라질 수 있지만 런던 분산력은 남습니다. 따라서 비극성 성분이 많은 케라틴 표면에도 반데르발스 상호작용이 가능합니다.

### 4.2 런던 분산력의 양자적 기원

런던의 단순화된 모델은 두 분자의 전자 구름을 특성 각주파수 $\omega_1,\omega_2$와 분극률 $\alpha_1,\alpha_2$를 가진 결합 조화 진동자로 취급합니다. 바닥 상태의 평균 쌍극자는 0이지만 양자 요동의 평균 제곱은 0이 아닙니다. 2차 섭동 이론에서 나오는 유인 퍼텐셜은 다음과 같습니다.

$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$

특성 주파수가 비슷한 $\omega_1\approx\omega_2=\omega_0$의 근사에서는
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

이는 이상화된 분자 모델의 결과입니다. 복잡한 분자와 실제 표면의 힘을 계산하려면 재료의 분극 응답과 표면 형상을 추가로 고려해야 합니다.

### 4.3 하마커 근사와 구-평면 접촉 모델

하마커는 분자 쌍의 $-C/r^6$ 퍼텐셜을 두 물체의 체적에 걸쳐 합산해 거시적 인력을 추정했습니다. 두 재료의 분자 수밀도를 $\rho_1,\rho_2$라 두면, 비지연 상호작용의 하마커 상수는
$$A_H=\pi^2 C\rho_1\rho_2$$
로 씁니다. 구형 끝단 반경 $R$이 표면 간격 $D_0$보다 훨씬 큰 구-평면 근사에서
$$U_{\mathrm{sphere-plane}}(D_0)=-\frac{A_HR}{6D_0},\qquad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2}.$$
평행한 두 평면의 인력 압력은 $P_{\mathrm{vdW}}=A_H/(6\pi D_0^3)$입니다.

예를 들어 $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$, $D_0=0.35\,\mathrm{nm}$를 가정하면 구-평면 모델은 약 $13.6\,\mathrm{nN}$을 줍니다. 단일 스파튤라의 AFM 측정에서는 약 $10\,\mathrm{nN}$의 인력이 보고되었습니다. 두 값은 자릿수 수준에서 비슷하지만, 계산은 가정한 재료상수·끝단 곡률·간격에 의존하며 실제 접촉 형상과 환경을 재현하지 않습니다 ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

### 4.4 리프시츠 이론과 실제 표면

하마커의 쌍별 합산은 조밀한 물질에서의 전자기적 다체 효과를 충분히 반영하지 못할 수 있습니다. 카시미르–리프시츠 이론은 두 재료 1, 2가 매질 3을 사이에 둔 상호작용을 각 재료의 주파수 의존 유전 응답으로 다룹니다. 광학 주파수 근사에서 흔히 쓰는 형태의 예는 다음과 같습니다.

$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}\left(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2}\right)}.$$

여기서 $\varepsilon_i$와 $n_i$는 각각 재료 $i$의 유전 응답과 굴절률을 나타내며, 이 근사는 주파수 응답을 단순화합니다. 건식 실험에서 도마뱀붙이 발가락은 GaAs와 SiO$_2$에서 비슷한 전단 부착을 보였습니다. 건조 PTFE에서는 부착이 약하다는 보고가 있지만, 굴절률만으로 그 원인을 확정할 수는 없습니다. 젖은 PTFE에서는 다른 거동도 관찰되어, 결과를 모든 표면·습도 조건에 일반화하면 안 됩니다.

---
## 5. JKR 접촉역학과 '접촉 분할의 원리' (Contact Splitting Principle: Arzt et al., 2003)

<strong>Johnson-Kendall-Roberts (JKR, 1971) 탄성 응착 접촉 이론</strong>에 따르면, 반경 $R$, 응착 일 $W_{\text{ad}} = \Delta\gamma$인 단일 반구형 접촉의 접촉 반경 $a$와 최대 분리력(Pull-off force) $F_{\text{JKR}}^{(1)}$은 다음과 같다:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right) \implies F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R$$

즉 분리력은 면적 $\pi R^2$이 아니라 <strong>선형 반경 $R$에 비례</strong>한다! 따라서 겉보기 반경 $R_0$(면적 $A_0 = \pi R_0^2$)인 단일 패드를 동일한 총면적을 갖는 $N$개의 작은 하위 접촉(반경 $r_N = R_0 / \sqrt{N}$)으로 분할하면, 전체 분리력 $F_{\text{total}}(N)$은 다음과 같이 증폭된다(Arzt, Gorb, & Spolenak, 2003 *PNAS*):

$$\boxed{F_{\text{total}}(N) = N \cdot \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \sqrt{N} \, F_{\text{JKR}}^{(1)}}$$

### 5.1 JKR 분리력의 유도 (Johnson, Kendall, Roberts, 1971)

고전 Hertz 접촉역학은 표면 응착을 무시합니다. 반경 $R$인 탄성 구가 압축 하중 $P$를 받으면 반경 $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$인 접촉을 형성하지만 인장 하중을 지탱하지 못합니다. 1971년 Johnson, Kendall, Roberts는 열역학적 응착 일 $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$을 탄성 접촉 이론에 포함했습니다. 유효 탄성률은 $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$입니다.

전체 에너지는 탄성 변형 에너지, 외부 하중의 퍼텐셜 에너지, 그리고 접촉 면적 $\pi a^2$ 형성으로 얻는 표면 에너지 $U_S=-\pi a^2W_{\text{ad}}$로 구성됩니다. 접촉 반경에 대해 전체 에너지를 최소화하면 JKR 평형식이 나옵니다.

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

외부 하중이 없어도($P=0$) 표면 에너지는 유한한 접촉 반경 $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$을 만듭니다. 인장 하중($P<0$)을 높이면 제곱근 안 판별식이 0에 이르는 순간 해가 불안정해집니다.

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

따라서 반구형 접촉의 최대 분리력은 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$입니다. 반경이 작고 더 단단한 접촉에 적용되는 DMT 극한에서는 계수가 $2\pi W_{\text{ad}}R$로 바뀝니다. JKR과 DMT 모두 분리력이 반경에 선형 비례한다고 예측하지만 Maugis–Dugdale 중간 영역에서는 계수가 달라집니다. 접촉이 같은 역학 영역에 머무는지 확인하지 않고 같은 스케일링 법칙을 적용해서는 안 됩니다.

### 5.2 접촉 분할에 따른 $\sqrt{N}$ 증폭 유도

겉보기 반경 $R_0$, 투영 면적 $A_0=\pi R_0^2$인 반구형 패드 하나를 생각합니다. JKR 분리력은 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$입니다. 같은 면적을 점유율을 유지하면서 반경 $r_N$인 서로 닮은 $N$개의 반구형 하위 접촉으로 나누면:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

하위 접촉 하나의 분리력은 $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$로 줄어듭니다. $N$개 접촉이 병렬로 작용하고 하중을 나눠 받는다면 이상적인 전체 분리력은:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

따라서 이상 모델에서는 접촉을 $10^9$개 요소로 나누면 힘이 약 $\sqrt{10^9}\approx31,623$배 커집니다. 기하학적으로 총 접촉 둘레도 $2\pi R_0$에서 $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$로 증가합니다. 이 유도는 겉보기 면적과 표면 조건이 비슷하다고 가정합니다. 실제 모든 접촉이 동시에 하중을 지탱한다거나 역학 영역을 넘나들어도 같은 증폭률을 유지한다는 보장은 없습니다.

### 5.3 비교 접착 구조의 알로메트릭 스케일링

기하학적 등척 스케일링에서 체질량 $m$은 대표 길이 $L$의 세제곱에 비례해 증가하고($m\propto L^3$), 발바닥 면적은 $A_0\propto L^2\propto m^{2/3}$에 따라 증가합니다. 이상적인 JKR 힘($F_{\text{total}}\propto\sqrt{N}R_0$)이 체중에 맞춰 증가하려면 $N\propto m^{4/3}$이어야 합니다. 따라서 말단 접촉의 면밀도 $\rho_A=N/A_0$는 다음과 같이 스케일됩니다.

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb, Spolenak(2003)은 여러 동물 집단의 털형 접착 구조에서 말단 요소 밀도를 비교했습니다. 논문이 보고한 회귀식은 $\log N_A=13.8+0.699\log m$($m$: kg, $N_A$: $\text{m}^{-2}$, $R=0.919$)으로, 이론적 기울기 $2/3$에 가깝습니다. 논문은 300종의 측정을 보고하지 않았으며 보편 법칙도 입증하지 않습니다. 연구된 동물의 말단 요소 직경은 $0.2$–$5.0\,\mu\text{m}$ 범위였습니다. 이 모델은 가정하에서 질량과 접촉 밀도의 관계를 제시할 뿐, 구체적인 진화 경로를 입증하지 않습니다.

### 5.4 결함 둔감성과 프랙탈 거친 표면에 대한 적응

나노미터 규모로 접촉을 세분화하면 이상화된 $\sqrt{N}$ 규칙 외에도 파괴역학의 고려 사항이 생깁니다.

1. **Tabor 매개변수와 JKR–DMT 전이.** 무차원 Tabor 매개변수는 접착 접촉의 역학적 영역을 구분하는 데 도움이 됩니다:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   $\mu_T \gg 5$이면 JKR 한계에 가까워 $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$이고, $\mu_T \ll 0.1$이면 DMT 한계에 가까워 $F_{\text{pull}} = 2\pi W_{\text{ad}}R$입니다. 중간의 Maugis–Dugdale 영역에서는 계수가 전이 매개변수에 의존하며, 그 매개변수는 접촉 크기에도 좌우됩니다. 그러므로 서로 다른 영역을 가로지르는 접촉에 같은 계수나 보편적인 $\sqrt{N}$ 규칙을 적용할 수 없습니다.

2. **접촉 형상 민감도와 임계 반경(Gao와 Yao, 2004).** 결함과 균열은 응력을 집중시켜 접착 강도를 이론 강도 $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0$보다 낮출 수 있습니다. Gao와 Yao의 원통형 섬유 모델이 제시하는 임계 반경 관계는 다음과 같습니다:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   예시 매개변수 $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$, $\sigma_{\text{th}} \approx 30\,\text{MPa}$를 넣으면:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   이 임계 반경은 모델과 매개변수에 따라 달라집니다. 스파튤라 폭과는 다른 양이며, 보고된 폭 100–200 nm와 동일하게 비교할 수 없습니다. 또한 모든 실제 스파튤라에서 균열이 생기지 않는다거나 진화가 폭을 이 반경에 맞췄다는 증거가 아닙니다.

3. **프랙탈 거칠기와 계층 구조.** 일부 자기아핀 표면은 파워 스펙트럼 $C(q)\propto q^{-2(1+H)}$로 근사할 수 있으며, 지수 $H$는 재료와 측정 범위에 따라 달라집니다. Yao와 Gao(2006)의 계층형 섬유 이론 모델은 가정 아래 여러 규모에서 결함 허용성이 커질 것으로 예측합니다. 섬유 자체의 파단은 그 허용성에 한계를 주므로, 이 모델이 균열 전파나 실제 접착 시스템의 파손을 배제하지는 않습니다.

---

## 6. 방향성 응착과 발가락 패드의 분리

Kendall(1975) 방정식은 강체 기판에서 일반적인 탄성 필름을 박리할 때 필름의 신장을 포함해 설명합니다.

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

이 식에서 $R(\dot{c})$는 균열 속도 $\dot{c}$에서의 단위 면적당 계면 파괴 에너지입니다. 열역학적 접착 일과 같은 양이 아니며 균열 속도에 따라 달라질 수 있습니다.


이는 일반적인 필름 모델이며, 그 자체로 도마뱀붙이 발가락의 분리를 검증한 모델은 아닙니다.

Autumn 등(2006)은 분리한 강모 배열과 살아 있는 도마뱀붙이의 발가락을 측정했습니다. 평균 분리 각도는 살아 있는 발가락에서 $25.5\pm0.2^\circ$($N=181$), 분리한 배열에서 $24.6\pm0.9^\circ$, 개별 강모에서 $30.0\pm0.27^\circ$였습니다. 시험한 힘 범위에서 접착은 전단력에 따라 증가했고 분리 각도는 거의 일정했습니다. 이에 저자들은 발가락 분리를 거시적인 테이프 박리로 설명하는 가설을 기각하고 마찰 응착 모델을 제시했습니다. 발가락 과신전은 분리 때 관찰되는 움직임이지만, Kendall 방정식이 도마뱀붙이의 분리력이나 시간을 예측한다는 증거는 아닙니다.

## 7. 건식 자가 세정(Self-Cleaning)과 우주 데브리 포획 로봇 응용

1. <strong>건식 접촉 자가 세정(Hansen & Autumn, 2005)</strong>: 연구에서는 평균 반경 $2.5\,\mu\text{m}$의 실리카-알루미나 미세 구슬을 사용했습니다. 모의 접촉 8회 후 살아 있는 발가락은 오염으로 잃은 힘의 평균 $35.65\%$(SD $34.09\%$)를 회복했고, 한 발가락으로 몸무게를 지탱할 수 있는 수준이었습니다. 분리한 세타 배열은 접촉 4회 후 잃은 힘의 평균 $51.00\%$를 회복했습니다. 깨끗한 기판으로 입자가 옮겨간다는 에너지 모델은 Hamaker 상수와 간극이 비슷하다고 가정하며, 간극은 측정되지 않았습니다.
2. <strong>NASA JPL의 게코 모사 그리퍼와 ISS Astrobee 시험</strong>: JPL 프로젝트는 30종이 넘는 우주선 표면과 저온 진공 챔버에서의 시험을 설명합니다. JPL의 2014년 보고서는 열진공 시험 온도를 −60 °C로 제시하지만 성능 유지율은 제시하지 않습니다. NASA는 2021년 ISS의 Astrobee를 이용한 별도 접착재 시험을 보고했습니다([JPL 프로젝트](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/), [JPL 2014년 보고서](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/), [NASA Astrobee 시험 보고](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

## 8. 결론: 여러 규모에 걸친 도마뱀붙이의 부착

도마뱀붙이의 부착은 분자간 힘, 계층 구조, 접촉 역학, 보행 중 움직임이 결합된 현상입니다. 건조 조건의 실험은 반데르발스 상호작용의 중요한 기여를 뒷받침하지만, 모든 환경에서 거칠기나 습도 등 다른 요인이 무시될 수 있음을 뜻하지는 않습니다.

가정한 매개변수를 넣은 구-평면 Hamaker 모델은 단일 스파튤라에 대해 약 13.6 nN의 예시적 추정치를 줍니다. Huber 등은 개별 스파튤라의 AFM 부착력을 약 10 nN으로 측정했습니다. 이는 자릿수 수준의 일치이지 실제 접촉 형상과 환경의 재현을 뜻하지 않습니다. 강모 배열의 유효 탄성률은 하중 방향에 따라 달라지며, 약 100 kPa의 Dahlquist 값은 감압성 접착제에 대한 경험적 지침이지 보편적 보장은 아닙니다. 총면적을 고정한 이상화 JKR 모델에서는 접촉을 N개로 나눌 때 분리력이 √N에 비례하지만, 실제 모든 스파튤라가 함께 하중을 지거나 동물의 최대 지지 하중을 정한다는 뜻은 아닙니다. 실험에서는 전단력 의존 마찰 응착, 분리 중 발가락 과신전, 특정 조건에서의 접촉 자가 세정이 관찰되었습니다. Kendall 박막 박리 방정식은 일반 모델이지 도마뱀붙이의 분리력이나 시간을 측정한 법칙은 아닙니다.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313.
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256.
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606.
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Irschick, D. J., Austin, C. C., Petren, K., Fisher, R. N., Losos, J. B., & Ellers, O. (1996). "A comparative analysis of clinging ability among pad-bearing lizards." *Biological Journal of the Linnean Society*, 59(1), 21–35. https://doi.org/10.1111/j.1095-8312.1996.tb01451.x.
22. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
23. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
24. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
25. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.

---
title: '딥페이크와 정보 리터러시: 탐지 방법과 한계'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: '합성 미디어, 주파수 및 rPPG 탐지 연구, 디지털 포렌식 도구의 한계, C2PA 출처 정보의 역할을 소개합니다.'
---

# 들어가며: 현실과 허구의 경계가 녹아내리는 시대

생성형 AI는 이제 텍스트, 음성, 이미지, 동영상을 만들고 편집하는 데 널리 사용됩니다. 이러한 기술은 창작을 지원하지만, 사람을 사칭하거나 실제 사건으로 오인될 수 있는 합성 미디어처럼 악용에 따른 위험도 있습니다. 이 글에서는 합성·조작 미디어를 포함한 딥페이크 기술과 탐지 방법 및 그 한계를 다룹니다.

악용 사례로는 인물을 사칭한 연설, 기업 임원을 사칭한 사기, 동의 없이 제작된 성적 이미지나 영상 등이 있습니다. 허위 정보의 확산과 같은 영향은 사례와 맥락에 따라 다르므로, 합성 미디어만으로 특정 정치·사회적 결과가 발생했다고 단정해서는 안 됩니다.

그럴듯해 보이는 이미지나 영상만으로는 출처나 주장의 진실성을 확인할 수 없습니다. 이 글은 합성 미디어의 생성 방식, 연구 중인 디지털 포렌식 방법과 한계, C2PA와 같은 출처 정보의 역할을 수식과 코드 예제와 함께 설명합니다. 탐지기 결과만으로도 미디어의 진위를 확정할 수 없습니다.

---

# 1. 딥페이크를 지탱하는 생성형 AI의 메커니즘

딥페이크를 이해하기 위해서는 먼저 그 기반이 되는 생성형 AI의 원리를 알아야 합니다. 현재 고화질 이미지나 동영상 생성에 사용되는 대표적인 아키텍처는 'GAN(Generative Adversarial Networks: 적대적 생성 신경망)'과 'Diffusion Models(확산 모델)' 두 가지입니다.

## 1.1 적대적 생성 신경망 (GAN)

2014년 Ian Goodfellow 등이 제안한 GAN은 딥페이크 기술의 기폭제가 되었습니다. GAN은 두 개의 신경망이 '위조자'와 '경찰관'과 같은 역할을 맡아 서로 경쟁(적대적 학습)함으로써 매우 사실적인 데이터를 생성합니다.

- **생성자(Generator, $G$)**: 무작위 노이즈(잠재 변수 $z$)를 입력으로 받아 진짜와 똑같은 데이터(이미지 등)를 생성합니다.
- **판별자(Discriminator, $D$)**: 입력된 데이터가 실제 데이터셋에서 온 '진짜(Real)'인지, 생성자가 만든 '가짜(Fake)'인지를 판별합니다.

이 두 신경망은 다음과 같은 미니맥스(Minimax) 게임으로 공식화되는 손실 함수를 최적화하도록 학습을 진행합니다.

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

여기서 $x$는 실제 데이터이고 $z$는 잠재 변수(노이즈)입니다. 판별자 $D$는 목적 함수를 최대화하고 생성자 $G$는 판별자를 속이기 위해 이를 최소화하려 합니다. 이 식은 학습 목표를 나타낼 뿐, 내시 균형으로의 수렴이나 생성 결과가 항상 실제 데이터와 구별되지 않게 되는 것을 보장하지 않습니다.

```mermaid
flowchart LR
    Z["잠재 변수 (Latent Vector Z)"] --> G["생성자 (Generator)"]
    G --> F["생성 이미지 (Fake Image)"]
    R["실제 이미지 (Real Image)"] --> D["판별자 (Discriminator)"]
    F --> D
    D --> O["진위 판별 (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 확산 모델 (Diffusion Models)

최근 확산 모델은 이미지 생성에 널리 사용되며 Midjourney와 Stable Diffusion 같은 시스템에도 채택되었습니다. 성능은 모델과 작업에 따라 다릅니다. 이 모델은 데이터에 점진적으로 노이즈를 더하는 순방향 과정과 노이즈에서 데이터를 생성하는 역방향 과정으로 이루어집니다.

**전방 확산 과정(Forward Process)** 에서는 깨끗한 이미지 $x_0$에 대해 시간 스텝 $t$마다 가우스 노이즈를 더해갑니다. 이 과정은 마르코프 연쇄로서 다음 수식으로 표현됩니다.


관련 배경은 다음을 참고하세요: [가우스 잡음](https://kenji.blog/ko/p/gauss/), [마르코프 연쇄](https://kenji.blog/ko/p/markov-chain/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

여기서 $\beta_t$는 노이즈의 분산을 제어하는 스케줄 파라미터입니다. 충분한 스텝 $T$를 거치면 $x_T$는 완전한 무작위 노이즈가 됩니다.

**역방향 확산 과정(Reverse Process)** 에서는 신경망(일반적으로 U-Net 아키텍처)이 노이즈 이미지 $x_t$로부터 노이즈를 예측하고, 이전 스텝 $x_{t-1}$을 복원하도록 학습합니다. 이 과정을 조건부 부여(텍스트 프롬프트 등)와 결합함으로써 임의의 이미지를 제로(노이즈)에서 생성하는 것이 가능해집니다.

---

# 2. 디지털 포렌식: 합성·조작 미디어에서 찾는 단서

합성·조작 미디어 탐지 연구에서는 픽셀 통계, 주파수 성분, 시간적 일관성, 음성과 영상의 동기화 등 여러 단서를 살펴봅니다. 모든 생성물에 반드시 남는 단일한 흔적은 없습니다. 탐지 성능은 생성기, 학습 데이터, 압축, 편집 및 기타 조건에 따라 달라지며, 알려지지 않은 방식이나 실제 환경의 미디어에서는 낮아질 수 있습니다. NIST는 미지의 생성기에 대한 일반화와 후처리 강건성을 과제로 꼽습니다.

## 2.1 주파수 영역 해석과 DCT (이산 코사인 변환)

주파수 분석은 생성·조작 이미지를 탐지하기 위해 연구되는 여러 방법 중 하나입니다. 일부 생성 방식이나 처리 단계에서 주파수 패턴이 나타날 수 있지만, 패턴은 모델과 후속 처리에 따라 달라지며 모든 GAN이나 확산 모델에 공통적이지 않습니다. 자연 이미지에도 고주파 성분이 있습니다.

이를 탐지하기 위해 자주 사용되는 것이 **이산 코사인 변환(Discrete Cosine Transform, DCT)** 입니다. DCT는 이미지를 서로 다른 주파수를 가진 코사인파의 합으로 표현합니다. 2차원 DCT의 수식은 다음과 같습니다.

(정규화 계수는 여기서 생략했습니다.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

일부 데이터셋에서는 생성 이미지와 자연 이미지의 주파수 통계가 다르지만, 패턴은 데이터에 따라 달라지고 압축이나 크기 변경으로 달라질 수 있습니다. 아래 Python 코드는 고주파 계수 절댓값의 합(L1 특징)을 계산합니다. 이것은 탐지기가 아니며, 이미지 크기나 전처리 방식이 다르면 값을 직접 비교할 수 없습니다.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # 이미지 불러오기 및 그레이스케일 변환
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # 2차원 이산 코사인 변환(DCT) 적용
    # 먼저 행에 대해 1차원 DCT를 적용하고, 다음으로 열에 대해 1차원 DCT를 적용한다
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # 고주파 성분 추출 (좌측 상단의 저주파 성분을 마스킹하여 0으로 만듦)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # 왼쪽 위에서 행과 열의 각 10%를 마스킹합니다(전체 면적의 약 1%)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # 고주파 계수 절댓값의 합(L1 특징)을 계산합니다
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

주파수 특징은 다른 증거와 함께 평가할 수 있는 후보 단서입니다. 모든 생성기가 특정 패턴을 재현하지 못한다거나 간단한 수치 하나로 생성 이미지를 식별할 수 있다는 뜻은 아닙니다.

---

# 3. 동영상의 생체 신호: rPPG의 가능성과 한계

동영상 탐지 연구에서는 얼굴 영역의 색 변화로 맥박 신호를 추정하는 원격 광용적맥파(rPPG)를 보조 단서로 살펴보기도 합니다.

심장 박동에 따른 혈액량 변화는 피부에서 반사되는 빛에 미세한 변화를 일으킵니다. rPPG는 카메라 영상으로 이 신호를 비접촉 추정하는 연구 분야입니다. 조명, 머리 움직임, 카메라 특성, 압축, 피부색이 추정에 영향을 줄 수 있으므로 단일 색상 채널이 항상 안정적인 맥박 신호를 제공하는 것은 아닙니다.

빛의 흡수와 반사에 기반한 rPPG의 기본 모델은 램버트-비어 법칙(Lambert-Beer law)에 의해 다음과 같이 표현됩니다.

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

여기서 $I(t)$는 카메라로 관측되는 빛의 강도, $I_0(t)$는 광원의 강도, $\mu_{dc}$는 정적인 조직에 의한 광흡수 계수, $\mu_{ac}(t)$는 혈류 변동(심박)에 의한 동적인 광흡수 계수, $d$는 빛의 경로 길이입니다.

얼굴 영상에서 맥박 신호가 일관된 생체 신호로 항상 보존되는 것은 아니며, 결과는 조작 방식과 영상 조건에 따라 다릅니다. 약한 rPPG 신호만으로 영상이 가짜라고 단정할 수 없습니다. 주기적인 디지털 영상 변경이나 주기적 조명을 이용해 맥박 추정을 교란하는 공격도 연구에서 제시되었으므로 조명, 움직임, 압축 등의 조건을 고려해 평가해야 합니다.

```mermaid
flowchart LR
    V["입력 비디오 (Video Stream)"] --> F["얼굴 검출 및 추적 (Face Tracking)"]
    F --> R["관심 영역 추출 (ROI Extraction)"]
    R --> S["공간 풀링 (Spatial Pooling)"]
    S --> B["대역 통과 필터 (Bandpass Filter)"]
    B --> H["심박 신호 추출 (Heartbeat Signal)"]
    H --> A["다른 증거와 함께 보조적으로 평가"]
```

다음 예제는 동영상에서 단순한 색상 시계열을 만듭니다. 얼굴 영역 추적, 조명 보정, 카메라의 실제 프레임 속도 확인을 생략했으므로 의료 용도나 미디어 진위 판정에 사용할 수 없습니다.

```python
import cv2
import numpy as np
from scipy import signal

def extract_rppg_signal(video_path):
    cap = cv2.VideoCapture(video_path)
    green_signals = []
    
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
            
        # 1. 얼굴 검출과 ROI(관심 영역: 예로서 이마나 뺨) 추출
        # roi = detect_face_and_extract_roi(frame)
        # 여기서는 간략화를 위해 프레임 전체의 중앙 부분을 ROI로 한다
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV 프레임은 기본적으로 BGR 순서이며 인덱스 1은 녹색 채널입니다
# 일부 rPPG 방법은 녹색 채널을 사용하며 신호 품질은 촬영 조건에 따라 달라집니다
        g_channel = roi[:, :, 1]
        
        # 3. 공간 풀링 (평균값 산출)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. 대역 통과 필터에 의한 노이즈 제거
    # 인간의 심박 주파수 대역(예: 0.7Hz~2.5Hz = 42~150 bpm)을 추출
    fps = 30.0 # 임시 프레임 레이트
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# 이 시계열만으로 건강 상태를 평가하거나 동영상의 진위를 판정하지 않는다.
# 연구 평가는 미지의 데이터와 오탐률을 포함한 여러 신호와 조건을 사용한다.
```

---

# 4. 끝나지 않는 '쫓고 쫓기는 싸움': 적대적 학습과 우회 기술

주파수 분석과 rPPG는 연구 기법이지 범용 탐지기가 아닙니다. 생성 방식에 따라 성능이 달라질 수 있고 압축이나 편집 같은 일반적인 처리도 단서를 약화할 수 있습니다. 탐지기를 피하기 위한 처리가 시도될 수도 있으므로 평가에는 미지의 생성기와 실제 환경 조건이 포함되어야.

탐지기가 사용하는 특징을 약화하거나 다른 신호를 추가하는 공격이 연구되어 왔습니다. 하지만 특정 탐지기를 GAN 판별자로 넣는 것이 일반적인 우회 방법은 아닙니다. 공격의 성립 여부는 모델, 데이터, 표적 탐지기에 따라 다릅니다.

예를 들어 Speth 등은 얼굴 영상에 주기적인 디지털 교란을 주거나 주기적으로 LED를 비춰 rPPG 추정을 속이는 실험을 보고했습니다. 이는 특정 조건에서의 공격을 보여 주는 결과이지, 모든 rPPG 방식이 같은 방법으로 속는다는 뜻은 아닙니다.

탐지 결과는 미디어와 평가 조건에 따라 달라집니다. 수동 탐지는 유용한 단서를 제공할 수 있지만, 단일 점수를 결정적 증거로 취급해서는 안 됩니다. 출처 확인과 다른 독립적인 증거를 함께 살펴야 합니다.

---

# 5. 출처 정보와 C2PA 프레임워크

C2PA(Coalition for Content Provenance and Authenticity)는 미디어의 출처를 기록하고 검증하기 위한 공개 규격을 제공합니다. 수동 탐지와 달리 C2PA는 디지털 자산의 출처와 편집에 관한 서명된 정보를 다룹니다. 출처 정보만으로 콘텐츠 자체가 진실임을 증명할 수는 없습니다.

C2PA 규격에서는 자산의 출처나 변경 사항에 관한 선언을 매니페스트에 모아 해시와 전자 서명으로 자산에 연결할 수 있습니다. 포함되는 정보는 구현과 제공된 선언에 따라 다르며, 제작자의 실명이나 완전한 이력이 항상 포함되는 것은 아닙니다. 서명은 기록의 무결성과 자산과의 연결을 확인하는 데 도움이 되지만, 기록에 적힌 내용이 진실임을 보장하지 않습니다.

## 5.1 C2PA의 원리

관련 배경은 [공개 키 암호와 전자 서명 소개](https://kenji.blog/ko/p/modern-cryptography-public-key-hash-signature/)를 참고하세요.

C2PA는 디지털 서명과 콘텐츠 해시를 사용해 출처 정보를 자산에 연결합니다.

1. **매니페스트 생성**: 호환되는 카메라나 소프트웨어가 제공된 출처 또는 편집 관련 선언을 C2PA 매니페스트에 기록합니다. 기록 항목은 도구와 작업 흐름에 따라 다릅니다.
2. **암호학적 서명**: 해시와 [전자 서명](https://kenji.blog/ko/p/modern-cryptography-public-key-hash-signature/)으로 검증 도구가 매니페스트와 자산의 연결을 확인할 수 있습니다.
3. **저장 및 참조**: 매니페스트는 대개 자산에 포함되지만 형식이나 서비스에 따라 다른 곳에 저장되거나 참조될 수 있습니다. 메타데이터가 제거될 수도 있습니다.

검증 도구는 사용 가능한 매니페스트와 자산 사이의 암호학적 연결을 확인하고 서명이나 기록이 생성 이후 변경되었는지 보고할 수 있습니다. C2PA 데이터는 선택 사항이며 제거될 수 있고, 호환되지 않는 도구로 자산을 편집하면 갱신되지 않을 수 있습니다. 서명이 유효해도 매니페스트의 진술이 진실임을 증명하지는 않습니다.

```mermaid
flowchart TD
    C["크리에이터 / 카메라 (Creator/Camera)"] --> M["메타데이터 생성 (Manifest Generation)"]
    M --> S["서명 및 바인딩 (Cryptographic Signature)"]
    S --> A["에셋 (Asset with C2PA Manifest)"]
    A --> P["플랫폼 (Social Media Platform)"]
    P --> V["검증 프로세스 (Validation Process)"]
    V --> U["사용자 화면 표시 (Content Credentials UI)"]
```

## 5.2 Content Credentials 확인하기

C2PA를 지원하는 앱과 검증 도구는 서명 상태와 기록된 출처를 표시할 수 있습니다. 표시 방식은 서비스마다 다르며 모든 소셜 미디어 게시물이나 이미지에 공통 배지가 있는 것은 아닙니다. Content Credentials가 없다고 해서 이미지가 가짜라는 뜻은 아닙니다. 출처 정보는 선택 사항이며, 메타데이터가 삭제되어도 내구성 자격 증명 메커니즘이 관련 기록을 다시 찾는 데 도움이 될 수 있습니다.

C2PA는 콘텐츠를 자동으로 “진짜”라고 인증하지 않습니다. 서명, 기록의 서명자, 기록된 출처를 평가하는 정보를 제공합니다. 출처 정보만으로 이미지가 무엇을 묘사하는지, 설명문이 정확한지, 촬영 맥락이 사실인지 알 수는 없습니다.

---

# 6. 차세대 정보 리터러시: 우리가 할 수 있는 일

기술적인 대책(딥페이크 탐지기나 C2PA 같은 출처 증명)은 어디까지나 사회를 보호하기 위한 인프라스트럭처에 불과합니다. 궁극적으로 정보를 소비하고 확산할지 여부를 판단하는 것은 우리 인간의 뇌입니다.

AI 시대의 차세대 '정보 리터러시'란 다음과 같은 자세를 가지는 것입니다.

1. **반사적인 확산을 피한다 (Stop and Think)**
   충격적인 영상이나 분노를 부추기는 콘텐츠(감정에 호소하는 정보)를 접했을 때일수록 잠시 멈춰 서서 리포스트나 공유를 멈추는 것. 딥페이크 제작자의 주요 목적은 인간의 감정을 해킹하여 정보를 확산시키는 것입니다.
2. **정보의 '출처'를 확인한다 (Verify the Source)**
   해당 정보가 신뢰할 수 있는 언론사에서 발표되었는가? 출처 정보가 있다면 누가 무엇을 기록했는지, 서명이 검증되는지 확인한 뒤 독립적이고 신뢰할 수 있는 자료와 대조합니다. 출처 정보가 없다는 이유만으로 진위를 판단하지 않습니다.
3. **'모든 것이 가짜일지도 모른다'는 건전한 회의주의 (Healthy Skepticism)**
   음성, 영상, 텍스트는 편집되거나 합성될 수 있지만 모든 것이 쉽게 위조된다고 일반화하지 말고 각 주장에 대한 근거와 출처를 살펴야 합니다.

# 마치며

AI 기술의 진화는 판도라의 상자를 열어버렸습니다. 이제 딥페이크를 만들어내는 기술 그 자체를 없애는 것은 불가능합니다.

주파수 분석과 rPPG 연구는 특정 조건에서 단서를 살펴보고, C2PA는 미디어 출처를 검증할 정보를 제공합니다. 어느 방법도 그 자체로 진실을 보장하지 않습니다. 출처 정보, 기록, 독립 보도, 1차 자료를 함께 살피고 확인된 사실과 불확실한 점을 구분하는 것이 중요합니다.

현실과 허구의 경계가 녹아내리는 시대이기에, 진실을 파악하려는 인간의 '의지'가 그 어느 때보다도 중요해지고 있습니다.

---

## 참고 자료

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).

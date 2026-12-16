---
title: '深偽技術與資訊素養：偵測方法及其限制'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: '介紹合成媒體、頻率與 rPPG 偵測研究、數位鑑識工具的限制，以及 C2PA 來源資訊的作用。'
---

# 前言：現實與虛構邊界消融的時代

生成式 AI 如今廣泛用於建立與編輯文字、音訊、圖像及影片。這些技術支援創作，但濫用也會帶來風險，例如冒充他人的合成媒體，或被誤認為真實事件的內容。本文介紹深偽技術背後的原理，包括合成與遭竄改的媒體，以及偵測方法和其限制。

濫用例子包括冒充政治人物發表演說、冒充企業主管行騙，以及未經同意製作的性影像或影片。假訊息傳播等影響會因個案與情境而異；不應輕率地認為合成媒體本身造成了某個特定政治或社會結果。

僅憑圖像或影片看起來逼真，無法確定其來源或其中主張是否屬實。本文概述合成媒體的製作方式、正在研究的數位鑑識方法及其限制，以及 C2PA 等來源資訊的作用，並提供公式與程式碼範例。偵測器的輸出本身也無法判定媒體真偽。

---

# 1. 支撐深偽技術的生成式 AI 機制

要了解深偽技術，首先必須認識其基礎——生成式 AI 的運作原理。目前，用於生成高畫質圖像與影片的代表性架構有兩種：「GAN（生成對抗網路）」與「Diffusion Models（擴散模型）」。

## 1.1 生成對抗網路（GAN）

由 Ian Goodfellow 等人於 2014 年提出的 GAN，是點燃深偽技術熱潮的推手。GAN 由兩個神經網路組成，分別扮演「偽造者」和「警察」的角色，透過相互競爭（對抗式學習），生成極度逼真的資料。

- **生成器（Generator, $G$）** ：接收隨機雜訊（潛在變數 $z$）作為輸入，生成栩栩如生的資料（如圖像）。
- **判別器（Discriminator, $D$）** ：判斷輸入的資料是來自實際資料集的「真實（Real）」，還是由生成器製造的「偽造（Fake）」。

這兩個網路會透過最佳化以下被公式化為極小極大（Minimax）賽局的損失函數來進行學習：

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

其中，$x$ 為真實資料，$z$ 為潛在變數（雜訊）。判別器 $D$ 嘗試最大化目標函數，生成器 $G$ 則嘗試最小化它以欺騙判別器。此公式描述訓練目標，並不保證訓練會收斂至納許均衡，也不保證生成結果總能與真實資料難以區分。

```mermaid
flowchart LR
    Z["潛在變數 (Latent Vector Z)"] --> G["生成器 (Generator)"]
    G --> F["生成圖像 (Fake Image)"]
    R["真實圖像 (Real Image)"] --> D["判別器 (Discriminator)"]
    F --> D
    D --> O["真偽判定 (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 擴散模型（Diffusion Models）

近年來，擴散模型廣泛用於影像生成，也應用於 Midjourney 和 Stable Diffusion 等系統。效能會因模型和任務而異。擴散模型包含逐步對資料加入雜訊的前向過程，以及從雜訊生成資料的反向過程。

在 **前向擴散過程（Forward Process）** 中，會對乾淨的圖像 $x_0$，在每個時間步長 $t$ 加入高斯雜訊。這個過程以[馬可夫鏈](https://kenji.blog/zh-tw/p/markov-chain/)的數學公式表示如下：


相關概念可參閱：[高斯雜訊](https://kenji.blog/zh-tw/p/gauss/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

其中 $\beta_t$ 是控制雜訊變異數的排程參數。經過足夠的步長 $T$ 後，$x_T$ 將變成完全隨機的雜訊。

在 **反向擴散過程（Reverse Process）** 中，神經網路（通常是 U-Net 架構）會學習從雜訊圖像 $x_t$ 中預測雜訊，並還原出上一步的 $x_{t-1}$。將這個過程與條件設定（如文字提示）結合，就能從零（雜訊）開始生成任意圖像。

---

# 2. 數位鑑識：合成與遭竄改媒體中的線索

合成與遭竄改媒體的偵測研究會檢視像素統計、頻率成分、時間一致性及音訊與影片同步等線索。並不存在一種必定出現在所有生成內容中的共同偽影。偵測成效會受生成器、訓練資料、壓縮、編輯及其他條件影響；面對未知方法或真實環境媒體時，效能可能下降。NIST 將對未知生成器的泛化能力和對後製處理的穩健性列為挑戰。

## 2.1 頻域分析與 DCT（離散餘弦轉換）

頻率分析是研究生成或遭竄改圖像偵測的多種方法之一。某些生成方法或處理步驟會產生頻率模式，但這些模式會隨模型和後續處理而改變，並非所有 GAN 或擴散模型都具有相同模式。自然圖像也含有高頻成分。

為了檢測這一點，經常使用的是 **離散餘弦轉換（Discrete Cosine Transform, DCT）** 。DCT 將圖像表示為不同頻率餘弦波的疊加。二維 DCT 的數學公式如下：

（此處省略正規化係數。）

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

在某些資料集中，生成影像與自然影像的頻率統計有所差異，但具體模式取決於資料，並會隨壓縮或縮放而改變。以下 Python 程式會計算高頻係數絕對值的總和（L1 特徵）。它不是偵測器；影像尺寸或前處理方式不同，數值就不能直接比較。

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # 讀取圖像並轉換為灰階
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # 套用二維離散餘弦轉換（DCT）
    # 首先對列套用一維 DCT，接著對行套用一維 DCT
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # 提取高頻成分（遮罩左上的低頻成分使其為零）
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # 遮罩左上角各占列數與行數 10% 的區域（約占總面積 1%)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # 計算高頻係數絕對值的總和（L1 特徵）
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

頻率特徵只是可與其他證據一併評估的線索之一。這並不表示所有生成器都會缺少某種模式，也不表示單一簡單數值就能識別生成圖像。

---

# 3. 影片中的生物訊號：rPPG 的潛力與限制

在影片偵測研究中，有研究探討遠端光體積變化描記法（rPPG）：它透過臉部區域的顏色變化估計脈搏訊號，作為可能的輔助線索。

每次心跳引起的血容量變化，會讓皮膚反射的光產生細微變化。rPPG 是透過攝影機影片以非接觸方式估計此訊號的研究領域。照明、頭部動作、攝影機特性、壓縮和膚色都會影響估計，因此單一色彩通道不一定能提供穩定的脈搏訊號。

基於光吸收與反射的 rPPG 基本模型，可透過比爾-朗伯定律表示如下：

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

其中，$I(t)$ 是攝影機觀測到的光強度，$I_0(t)$ 是光源強度，$\mu_{dc}$ 是靜態組織的光吸收係數，$\mu_{ac}(t)$ 是血流變化（心跳）引起的動態光吸收係數，$d$ 是光的路徑長度。

人臉影片中的脈搏訊號不一定會一致地保留為生理訊號；結果會因竄改方式和影片條件而異。單獨的微弱 rPPG 訊號不能證明影片是偽造的。已有研究也展示透過週期性數位改動影片或週期性照明干擾脈搏估計的攻擊，因此評估時還需考慮照明、動作、壓縮及其他條件。

```mermaid
flowchart LR
    V["輸入影片 (Video Stream)"] --> F["臉部偵測與追蹤 (Face Tracking)"]
    F --> R["感興趣區域提取 (ROI Extraction)"]
    R --> S["空間池化 (Spatial Pooling)"]
    S --> B["帶通濾波器 (Bandpass Filter)"]
    B --> H["心跳訊號提取 (Heartbeat Signal)"]
    H --> A["結合其他證據進行輔助評估"]
```

以下範例從影片建立簡單的色彩時間序列。它省略人臉區域追蹤、照明校正與讀取攝影機實際影格率，因此不適用於醫療用途，也不能用來判斷媒體真偽。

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
            
        # 1. 臉部偵測與 ROI（感興趣區域：如額頭或臉頰）提取
        # roi = detect_face_and_extract_roi(frame)
        # 這裡為了簡化，取整個影格的中央部分作為 ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV 預設使用 BGR 順序；索引 1 對應綠色通道
# 有些 rPPG 方法會使用綠色通道；訊號品質取決於拍攝條件
        g_channel = roi[:, :, 1]
        
        # 3. 空間池化（計算平均值）
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. 使用帶通濾波器去除雜訊
    # 提取人類心跳頻率區間（例如：0.7Hz～2.5Hz = 42～150 bpm）
    fps = 30.0 # 假設的幀率
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# 不要單獨用這條時間序列評估健康狀況或判斷影片是否偽造。
# 研究評估會使用多種訊號和條件，包括未知資料及誤報率。
```

---

# 4. 無止盡的「貓捉老鼠」：對抗式學習與規避技術

頻率分析和 rPPG 是研究中的技術，並非通用偵測器。偵測成效可能隨生成方法改變，壓縮或剪輯等常見處理也會削弱線索。攻擊者還可能嘗試專門規避偵測器的處理，因此評估應納入未知生成器和真實環境條件。

研究人員探討過削弱偵測器所用特徵或加入其他訊號的攻擊。不過，將某個偵測器作為 GAN 判別器並不是普遍適用的規避方法。攻擊能否奏效取決於模型、資料和目標偵測器。

例如，Speth 等人報告了透過對人臉影片施加週期性數位擾動或使用週期性 LED 照明來欺騙 rPPG 估計的實驗。這些結果顯示特定條件下的攻擊，並不表示所有 rPPG 方法都會以相同方式受騙。

偵測結果取決於媒體本身和評估條件。被動偵測可能提供有用線索，但單一分數不應視為決定性證據；還應結合來源查證和其他獨立證據。

---

# 5. 來源資訊與 C2PA 框架

C2PA（Coalition for Content Provenance and Authenticity）發布了用於記錄與驗證媒體來源的開放規範。它與被動偵測不同，處理的是關於數位資產來源和編輯的簽署資訊。來源資訊本身無法證明內容為真。

根據 C2PA 規範，關於資產來源或變更的聲明可以彙整至清單，並透過雜湊和數位簽章與資產綁定。記錄內容取決於實作方式和所提供的聲明；其中不一定包含創作者真實身分或完整歷史。簽章有助於驗證記錄完整性及其與資產的綁定，但不保證記錄中的陳述為真。

## 5.1 C2PA 的運作機制

相關背景可參閱[公開金鑰密碼學與數位簽章簡介](https://kenji.blog/zh-tw/p/modern-cryptography-public-key-hash-signature/)。

C2PA 的核心技術是使用公開金鑰基礎建設（PKI）的數位簽章，以及內容雜湊值的綁定。

1. **建立清單**：相容的相機或軟體會將提供的來源或編輯聲明記錄在 C2PA 清單中。記錄欄位會依工具和工作流程而異。
2. **密碼學簽章**：雜湊和[數位簽章](https://kenji.blog/zh-tw/p/modern-cryptography-public-key-hash-signature/)讓驗證工具能檢查清單與資產之間的綁定。
3. **儲存與參照**：清單通常嵌入資產中，但也可能依格式或服務儲存或參照於其他位置。詮釋資料也可能遭到移除。

驗證工具可以檢查目前可用的清單及其與資產之間的密碼學綁定，並回報簽章或記錄自建立後是否有變更。C2PA 資料是選用的，可能遭移除，也可能在使用不相容工具編輯資產後未更新。簽章有效並不能證明清單中的陳述為真。

```mermaid
flowchart TD
    C["創作者 / 相機 (Creator/Camera)"] --> M["詮釋資料生成 (Manifest Generation)"]
    M --> S["簽章與綁定 (Cryptographic Signature)"]
    S --> A["資產 (Asset with C2PA Manifest)"]
    A --> P["平台 (Social Media Platform)"]
    P --> V["驗證過程 (Validation Process)"]
    V --> U["使用者介面顯示 (Content Credentials UI)"]
```

## 5.2 查看 Content Credentials

支援 C2PA 的應用程式和驗證工具可以顯示簽章狀態及記錄的來源資訊。顯示方式因服務而異，並非每則社群貼文或每張圖像都有通用標記。沒有 Content Credentials 並不代表圖像是偽造的。來源資訊是選用的；即使詮釋資料遭移除，耐久憑證機制有時仍能協助找回關聯記錄。

C2PA 不會自動認證內容為「真實」。它提供資訊，供人們評估簽章、記錄簽署者及所記錄的來源。單靠來源資訊無法判定圖像描繪了什麼、說明文字是否準確，或拍攝情境是否屬實。

---

# 6. 次世代的資訊素養：我們能做的事

技術層面的對策（如深偽檢測器或 C2PA 來源證明）終究只是保護社會的基礎設施。最終決定是否要消費並散播資訊的，是我們人類的大腦。

在 AI 時代，次世代的「資訊素養」應該具備以下態度：

1. **避免反射性散播（Stop and Think）**
   當接觸到令人震驚的影像或煽動憤怒的內容（訴諸情感的資訊）時，更應該先停下來，停止轉發或分享的動作。深偽製造者的主要目的，就是駭入人類的情感以散播資訊。
2. **確認資訊的「來源」（Verify the Source）**
   該資訊是否由可信賴的新聞媒體發布？若有來源資訊，請確認是誰記錄了什麼、簽章是否通過驗證，再與獨立可靠來源交叉查證。不能只憑缺少來源資料就判斷真偽。
3. **抱持「一切都可能是偽造」的健康懷疑態度（Healthy Skepticism）**
   音訊、影片和文字可以被編輯或合成，但不應一概假設所有內容都很容易偽造；應根據每項主張的證據和來源進行判斷。

# 結語

隨著生成式 AI 的應用日益普及，社會也需要妥善應對合成與經過修改的媒體所帶來的風險。

頻率分析與 rPPG 研究會在特定條件下檢視偵測線索，而 C2PA 提供用於驗證媒體來源的資訊。這些方法都不能單獨保證內容真實。應結合來源資訊、記錄、獨立報導和一手資料，並區分已證實事實與不確定之處。

正因為處於這個現實與虛構邊界消融的時代，人類試圖看清真實的「意志」，變得比以往任何時候都更加重要。

---

## 參考資料

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).

---
title: '深度伪造与信息素养：检测方法及其局限'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: '介绍合成媒体、频率与rPPG检测研究、数字取证工具的局限，以及C2PA来源信息的作用。'
---

# 引言：现实与虚构边界消融的时代

生成式AI如今广泛用于创建和编辑文本、音频、图像与视频。这些技术为创作提供支持，但滥用也会带来风险，例如冒充他人的合成媒体，或被误认为真实事件的内容。本文介绍深度伪造背后的技术，包括合成与篡改媒体，以及检测方法和它们的局限。

滥用示例包括冒充政要发表演说、冒充企业高管进行诈骗，以及未经同意制作性图像或视频。虚假信息传播等影响会因个案和情境而异；不应轻率地认为合成媒体本身造成了某种具体政治或社会结果。

仅凭图像或视频看起来逼真，无法确定它的来源或其中主张是否属实。本文概述合成媒体的制作方式、正在研究的数字取证方法及其局限，以及C2PA等来源信息的作用，并提供公式和代码示例。检测器的输出本身也不能判定媒体真假。

---

# 1. 支撑深度伪造的生成式AI机制

要理解深度伪造，首先需要了解其底层生成式AI的原理。目前，用于生成高精度图像和视频的代表性架构主要有“GAN（生成对抗网络，Generative Adversarial Networks）”和“扩散模型（Diffusion Models）”两种。

## 1.1 生成对抗网络（GAN）

由Ian Goodfellow等人在2014年提出的GAN，是深度伪造技术的推手。GAN由两个神经网络扮演“造假者”和“警察”的角色，通过相互竞争（对抗性训练），生成极为逼真的数据。

- **生成器（Generator, $G$）** ：接收随机噪声（潜在变量 $z$）作为输入，生成以假乱真的数据（如图像等）。
- **判别器（Discriminator, $D$）** ：判断输入的数据是来自真实数据集的“真品（Real）”，还是生成器制造的“赝品（Fake）”。

这两个网络会不断推进训练，以优化被公式化为以下极小极大（Minimax）博弈的损失函数：

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

其中，$x$ 为真实数据，$z$ 为潜变量（噪声）。判别器 $D$ 尝试最大化目标函数，生成器 $G$ 则尝试最小化它以欺骗判别器。该公式描述训练目标，并不保证训练会收敛到纳什均衡，也不保证生成结果总能与真实数据难以区分。

```mermaid
flowchart LR
    Z["潜在变量 (Latent Vector Z)"] --> G["生成器 (Generator)"]
    G --> F["生成图像 (Fake Image)"]
    R["真实图像 (Real Image)"] --> D["判别器 (Discriminator)"]
    F --> D
    D --> O["真伪判定 (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 扩散模型（Diffusion Models）

近年来，扩散模型被广泛用于图像生成，也应用于 Midjourney 和 Stable Diffusion 等系统。性能因模型和任务而异。扩散模型包含逐步向数据添加噪声的前向过程，以及从噪声生成数据的反向过程。

**前向扩散过程（Forward Process）** ：针对清晰图像 $x_0$，在每个时间步 $t$ 中加入高斯噪声。该过程作为[马尔可夫链](https://kenji.blog/zh-cn/p/markov-chain/)，用以下公式表示：


相关概念可参阅：[高斯噪声](https://kenji.blog/zh-cn/p/gauss/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

这里 $\beta_t$ 是控制噪声方差的调度参数。经过足够的步骤 $T$ 后，$x_T$ 将变成完全的随机噪声。

**逆向扩散过程（Reverse Process）** ：神经网络（通常是U-Net架构）学习从噪声图像 $x_t$ 中预测噪声，从而恢复出前一步 $x_{t-1}$。通过将这一过程与条件控制（如文本提示词）相结合，就能从零（噪声）生成任意图像。

---

# 2. 数字取证：合成与篡改媒体中的线索

合成与篡改媒体检测研究会考察像素统计、频率成分、时间一致性以及音视频同步等线索。并不存在一种必定出现在所有生成内容中的共同伪影。检测效果会受生成器、训练数据、压缩、编辑及其他条件影响；遇到未知方法或真实环境媒体时，性能可能下降。NIST将对未知生成器的泛化能力和对后处理的稳健性列为挑战。

## 2.1 频域分析与DCT（离散余弦变换）

频率分析是研究生成或篡改图像检测的多类方法之一。某些生成方法或处理步骤会产生频率模式，但它们会随模型和后续处理而变化，并非所有GAN或扩散模型都具有相同模式。自然图像也包含高频成分。

为了检测这一点，通常使用的是 **离散余弦变换（Discrete Cosine Transform, DCT）** 。DCT将图像表示为不同频率余弦波的叠加。二维DCT的公式如下：

（此处省略归一化系数。）

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

在一些数据集中，生成图像与自然图像的频率统计存在差异，但具体模式取决于数据，并会随压缩或缩放而变化。下面的 Python 代码计算高频系数绝对值之和（L1 特征）。它不是检测器；图像尺寸或预处理方式不同，数值就不能直接比较。

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # 读取图像并转换为灰度图
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # 应用二维离散余弦变换（DCT）
    # 首先对行应用一维DCT，然后对列应用一维DCT
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # 提取高频分量（掩蔽左上角的低频分量使其为零）
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # 屏蔽左上角各占行数和列数 10% 的区域（约占总面积 1%）
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # 计算高频系数绝对值之和（L1 特征）
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

频率特征只是可与其他证据一起评估的线索之一。这并不意味着所有生成器都会缺少某种模式，也不意味着一个简单数值就能识别生成图像。

---

# 3. 视频中的生物信号：rPPG 的潜力与局限

在视频检测研究中，有研究考察远程光电容积描记法（rPPG）：它通过人脸区域的颜色变化估计脉搏信号，作为辅助线索之一。

每次心跳引起的血容量变化会让皮肤反射光产生细微变化。rPPG是通过摄像机视频非接触式估计这一信号的研究领域。照明、头部运动、摄像机特性、压缩和肤色都会影响估计，因此单一颜色通道不一定能提供稳定的脉搏信号。

基于光的吸收与反射的rPPG基本模型，可通过比尔-朗伯定律表示如下：

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

其中，$I(t)$ 为摄像头观测到的光强，$I_0(t)$ 为光源强度，$\mu_{dc}$ 为静态组织的吸光系数，$\mu_{ac}(t)$ 为血流波动（心跳）引起的动态吸光系数，$d$ 为光程长。

人脸视频中的脉搏信号不一定会作为一致的生物信号保留下来；结果会因篡改方式和视频条件而异。单独的弱rPPG信号不能证明视频是伪造的。已有研究还展示了通过周期性数字改动视频或周期性照明来干扰脉搏估计的攻击，因此评估时还需考虑照明、运动、压缩及其他条件。

```mermaid
flowchart LR
    V["输入视频 (Video Stream)"] --> F["人脸检测与追踪 (Face Tracking)"]
    F --> R["感兴趣区域提取 (ROI Extraction)"]
    R --> S["空间池化 (Spatial Pooling)"]
    S --> B["带通滤波 (Bandpass Filter)"]
    B --> H["心跳信号提取 (Heartbeat Signal)"]
    H --> A["结合其他证据进行辅助评估"]
```

以下示例从视频生成简单的颜色时间序列。它省略了人脸区域跟踪、照明校正和读取摄像机的实际帧率，因此不适用于医疗用途，也不能用来判断媒体真假。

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
            
        # 1. 人脸检测与ROI（感兴趣区域：例如额头或脸颊）的提取
        # roi = detect_face_and_extract_roi(frame)
        # 为简化起见，这里将画面的中心部分作为ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV 默认使用 BGR 顺序；索引 1 对应绿色通道
# 一些 rPPG 方法使用绿色通道；信号质量取决于拍摄条件
        g_channel = roi[:, :, 1]
        
        # 3. 空间池化（计算平均值）
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. 通过带通滤波器去除噪声
    # 提取人类心跳频率频段（例如：0.7Hz〜2.5Hz = 42〜150 bpm）
    fps = 30.0 # 假设的帧率
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# 不要单独用这条时间序列评估健康状况或判断视频是否伪造。
# 研究评估会使用多种信号和条件，包括未知数据及误报率。
```

---

# 4. 无止境的“猫鼠游戏”：对抗性训练与规避技术

频率分析和rPPG是研究中的技术，并非通用检测器。检测效果可能随生成方法变化，压缩或编辑等常见处理也会削弱线索。攻击者还可能尝试针对检测器设计的处理，因此评估应纳入未知生成器和真实环境条件。

研究人员考察过削弱检测器所用特征或添加其他信号的攻击。不过，把某个检测器作为GAN判别器并不是普遍适用的绕过检测方法。攻击是否奏效取决于模型、数据和目标检测器。

例如，Speth等人报告了通过对人脸视频施加周期性数字扰动或使用周期性LED照明来欺骗rPPG估计的实验。这些结果显示了特定条件下的攻击，并不意味着所有rPPG方法都能以相同方式被欺骗。

检测结果取决于媒体本身和评估条件。被动检测可能提供有用线索，但单一分数不应被视为决定性证据；还应结合来源核查和其他独立证据。

---

# 5. 来源信息与C2PA框架

C2PA（Coalition for Content Provenance and Authenticity）发布了一套用于记录和验证媒体来源的开放规范。它与被动检测不同，处理的是关于数字资产来源和编辑的签名信息。来源信息本身不能证明内容为真。

根据C2PA规范，关于资产来源或变更的声明可以汇总到清单中，并通过哈希和数字签名与资产绑定。记录的信息取决于实现方式和所提供的声明；其中不一定包含创作者的真实身份或完整历史。签名有助于验证记录完整性及其与资产的绑定，但不保证记录中的陈述为真。

## 5.1 C2PA的机制

相关背景可参阅[公钥密码学与数字签名简介](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)。

C2PA使用数字签名和内容哈希，将来源信息与资产绑定。

1. **创建清单**：兼容的相机或软件会将所提供的来源或编辑声明记录在C2PA清单中。记录字段随工具和工作流程而异。
2. **密码学签名**：哈希与[数字签名](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)使验证工具能够检查清单与资产之间的绑定。
3. **存储和引用**：清单通常嵌入资产中，但也可能因格式或服务而存储或引用于其他位置。元数据也可能被移除。

验证工具可以检查当前可用的清单及其与资产之间的加密绑定，并报告签名或记录自创建后是否发生变化。C2PA数据是可选的，可能被删除，也可能在使用不兼容的工具编辑资产后未更新。签名有效并不证明清单中的陈述为真。

```mermaid
flowchart TD
    C["创作者 / 相机 (Creator/Camera)"] --> M["元数据生成 (Manifest Generation)"]
    M --> S["签名与绑定 (Cryptographic Signature)"]
    S --> A["资产 (Asset with C2PA Manifest)"]
    A --> P["平台 (Social Media Platform)"]
    P --> V["验证过程 (Validation Process)"]
    V --> U["用户界面显示 (Content Credentials UI)"]
```

## 5.2 查看Content Credentials

支持C2PA的应用和验证工具可以显示签名状态及记录的来源信息。显示方式因服务而异，并非每条社交媒体内容或每张图片上都有通用标记。没有Content Credentials并不证明图像是伪造的。来源信息是可选的；即使元数据被删除，耐久凭证机制有时也能帮助重新找到关联记录。

C2PA不会自动认证内容为“真实”。它提供信息，供人们评估签名、记录签署者和所记录的来源。单靠来源信息无法确定图像描绘了什么、说明文字是否准确，或拍摄背景是否属实。

---

# 6. 下一代信息素养：我们能做什么

技术对策（如深度伪造检测器或C2PA这样的内容溯源）终究只是保护社会的基础设施。最终判断是否消费并传播信息的，还是我们人类的大脑。

AI时代所谓的下一代“信息素养”，就是具备以下态度：

1. **避免反射性地传播（Stop and Think）**
   遇到令人震惊的影像或煽动愤怒的内容时，应先核实背景再决定是否分享。一些宣传活动会试图引发情绪反应以扩大传播，但具体动机因案例而异。
2. **确认信息的“出处”（Verify the Source）**
   该信息是否由可信赖的新闻机构发布？如果有来源信息，请核实由谁记录了什么、签名是否验证通过，再与独立可靠来源交叉核对。不能仅凭没有来源数据就判断真伪。
3. **抱有“一切都可能是伪造的”的健康怀疑精神（Healthy Skepticism）**
   音频、视频和文本可以被编辑或合成，但不应一概假定所有内容都很容易伪造；应根据每项主张的证据和来源进行判断。

# 结语

AI技术的演进打开了潘多拉的魔盒。要消除产生深度伪造的技术本身已不再可能。

频率分析和rPPG研究会在特定条件下考察检测线索，而C2PA提供用于核验媒体来源的信息。这些方法都不能单独保证内容真实。应结合来源信息、记录、独立报道和一手资料，并区分已证实事实与不确定之处。

正因为这是一个现实与虚构边界消融的时代，人类力求辨明真相的“意志”，才变得比以往任何时候都更加重要。

---

## 参考资料

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).

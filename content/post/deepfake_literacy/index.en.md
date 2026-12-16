---
title: 'Deepfakes and Information Literacy: Detection Methods and Their Limits'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: 'An introduction to synthetic media, research into frequency and rPPG detection, the limits of forensic tools, and the role of C2PA provenance information.'
---

# Introduction: The Era Where the Boundary Between Reality and Fiction Melts

Generative AI is now widely used to create and edit text, audio, images, and video. These technologies support creative work, but misuse also creates risks, such as synthetic media that impersonates a person or is mistaken for a real event. This article discusses the technology behind "deepfakes," including synthetic and manipulated media, along with detection methods and their limitations.

Examples of misuse include impersonated speeches, scams that pose as company executives, and non-consensual sexual imagery. Effects such as the spread of false information vary by case and context; avoid assuming that synthetic media alone caused a particular political or social outcome.

A realistic-looking image or video alone cannot establish where it came from or whether its claims are true. This article outlines how synthetic media is made, forensic techniques under research and their limitations, and the role of provenance information such as C2PA, with examples of equations and code. A detector's output cannot by itself establish whether media is genuine.

---

# 1. The Mechanisms of Generative AI Supporting Deepfakes

To understand deepfakes, you must first know the mechanisms of the generative AI that forms their foundation. Currently, the two representative architectures used for generating high-definition images and videos are "GAN (Generative Adversarial Networks)" and "Diffusion Models."

## 1.1 Generative Adversarial Networks (GAN)

Proposed by Ian Goodfellow and others in 2014, GANs ignited the deepfake technology trend. In a GAN, two neural networks take on roles like a "forger" and a "police officer," and by competing with each other (adversarial training), they generate extremely realistic data.

- **Generator ($G$)**: Takes random noise (latent variable $z$) as input and generates data (such as images) that looks exactly like the real thing.
- **Discriminator ($D$)**: Determines whether the inputted data is "Real" coming from an actual dataset or "Fake" created by the generator.

These two networks proceed with training to optimize a loss function formulated as the following Minimax game:

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

Here, $x$ is real data and $z$ is a latent variable (noise). The discriminator $D$ maximizes the objective, while the generator $G$ minimizes it in an attempt to fool the discriminator. This equation describes the training objective; it does not guarantee convergence to a Nash equilibrium or that generated outputs will always be indistinguishable from real data.

```mermaid
flowchart LR
    Z["Latent Variable (Latent Vector Z)"] --> G["Generator"]
    G --> F["Generated Image (Fake Image)"]
    R["Actual Image (Real Image)"] --> D["Discriminator"]
    F --> D
    D --> O["Truth/False Judgment (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 Diffusion Models

In recent years, diffusion models have been widely used for image generation and are used in systems such as Midjourney and Stable Diffusion. Performance varies by model and task. These models include a forward process that gradually adds noise to data and a reverse process that generates data from noise.

In the **Forward Process**, [Gaussian noise](https://kenji.blog/en/p/gauss/) is added step by step over time $t$ to a clean image $x_0$. This process is expressed as a [Markov chain](https://kenji.blog/en/p/markov-chain/) with the following formula:

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

Here, $\beta_t$ is a schedule parameter that controls the variance of the noise. After a sufficient number of steps $T$, $x_T$ becomes complete random noise.

In the **Reverse Process**, a neural network (usually a U-Net architecture) learns to predict the noise from the noisy image $x_t$ and restore the previous step $x_{t-1}$. By combining this process with conditioning (such as text prompts), it becomes possible to generate any image from zero (noise).

---

# 2. Digital Forensics: Clues in Synthetic and Manipulated Media

Research into detecting synthetic and manipulated media examines clues such as pixel statistics, frequency components, temporal consistency, and audio-video synchronization. There is no single artifact that must appear in every generated item. Detection performance depends on the generator, training data, compression, editing, and other conditions; performance may fall on unfamiliar methods or real-world media. NIST identifies generalization to unfamiliar generators and resilience to post-processing as challenges.

## 2.1 Frequency Domain Analysis and DCT (Discrete Cosine Transform)

Frequency analysis is one family of methods studied for detecting generated or manipulated images. Some generation methods or processing steps can produce frequency patterns, but these vary with the model and subsequent processing and are not shared by every GAN or diffusion model. Natural images also contain high-frequency components.

To detect this, the **Discrete Cosine Transform (DCT)** is often used. DCT represents an image as a sum of cosine waves of different frequencies. The formula for the 2D DCT is as follows:

(Normalization factors are omitted here.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

In some datasets, frequency statistics differ between generated and natural images, but the pattern depends on the data and can change with compression or resizing. The Python code below calculates the sum of the absolute high-frequency coefficients (an L1 feature). It is not a detector, and values from images with different sizes or preprocessing cannot be compared directly.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # Load image and convert to grayscale
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # Apply 2D Discrete Cosine Transform (DCT)
    # First apply 1D DCT to rows, then 1D DCT to columns
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # Extract high-frequency components (mask the top-left low-frequency components to zero)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # Mask the top-left 10% of rows and columns (about 1% of the area)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # Sum the absolute high-frequency coefficients (L1 feature)
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

Frequency features are one candidate clue to assess alongside other evidence. This does not mean every generator fails to reproduce a particular pattern or that one simple score can identify generated images.

---

# 3. Biological signals in video: potential and limits of rPPG

In video, researchers have studied remote photoplethysmography (rPPG), which estimates a pulse signal from color changes in facial regions, as a possible supporting clue for detection.

Changes in blood volume with each heartbeat produce small variations in light reflected from the skin. rPPG is a research area that estimates this signal from camera video without contact. Lighting, head motion, camera characteristics, compression, and skin tone can affect the estimate, so a single color channel does not always provide a stable pulse signal.

The basic rPPG model based on light absorption and reflection is expressed by the Beer-Lambert law as follows:

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

Here, $I(t)$ is the light intensity observed by the camera, $I_0(t)$ is the light source intensity, $\mu_{dc}$ is the static light absorption coefficient by tissue, $\mu_{ac}(t)$ is the dynamic light absorption coefficient due to blood flow fluctuation (heartbeat), and $d$ is the path length of the light.

A facial pulse signal is not guaranteed to remain consistent as a biological signal in a face video; results vary with the manipulation method and video conditions. A weak rPPG signal alone cannot establish that a video is fake. Published research has also demonstrated attacks on pulse estimation using periodic digital changes to video or periodic illumination, so evaluations need to consider lighting, motion, compression, and other conditions.

```mermaid
flowchart LR
    V["Input Video (Video Stream)"] --> F["Face Detection & Tracking (Face Tracking)"]
    F --> R["Region of Interest Extraction (ROI Extraction)"]
    R --> S["Spatial Pooling"]
    S --> B["Bandpass Filter"]
    B --> H["Heartbeat Signal Extraction (Heartbeat Signal)"]
    H --> A["Supporting assessment with other evidence"]
```

The example below creates a simple color time series from video. It omits face-ROI tracking, illumination correction, and retrieval of the camera's actual frame rate; it is not suitable for medical use or for classifying media as real or fake.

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
            
        # 1. Face detection and extraction of ROI (Region of Interest: e.g., forehead or cheeks)
        # roi = detect_face_and_extract_roi(frame)
        # Here, for simplicity, the central part of the entire frame is used as the ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV video frames are normally BGR-ordered; index 1 selects the green channel
# Some rPPG methods use the green channel; signal quality depends on recording conditions
        g_channel = roi[:, :, 1]
        
        # 3. Spatial pooling (calculating the mean value)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. Noise removal with a bandpass filter
    # Extract the human heart rate frequency band (e.g., 0.7Hz - 2.5Hz = 42 - 150 bpm)
    fps = 30.0 # Assumed frame rate
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# Do not use this time series alone to assess health or decide whether a video is fake.
# Research evaluations use multiple signals and conditions, including unseen data and false-positive rates.
```

---

# 4. The Never-ending "Cat-and-Mouse Game": Adversarial Training and Evasion Techniques

Frequency analysis and rPPG are research techniques, not universal detectors. Performance can change with generation methods, and ordinary processing such as compression or editing can weaken clues. Attackers may also try processing designed to evade detectors, so evaluations should include unfamiliar generators and real-world conditions.

Researchers have studied attacks that weaken features used by detectors or add other signals. However, incorporating a particular detector as a GAN discriminator is not a general recipe for bypassing detection. Whether an attack works depends on the model, data, and detector being targeted.

For example, Speth et al. reported experiments that fooled rPPG estimation using periodic digital perturbations to face videos or periodic LED illumination. These results show attacks under specific conditions; they do not show that every rPPG method can be defeated in the same way.

Detection results depend on the media and evaluation conditions. Passive detection can provide useful clues, but a single score should not be treated as conclusive evidence; combine it with provenance checks and other independent evidence.

---

# 5. Provenance Information and the C2PA Framework

The C2PA (Coalition for Content Provenance and Authenticity) publishes an open specification for recording and verifying media provenance. It is distinct from passive detection: C2PA handles signed information about an asset's origin and edits. Provenance information alone cannot establish whether the content itself is true.

Under the C2PA specification, assertions about an asset's origin or changes can be assembled into a manifest and bound to the asset with hashes and a digital signature. The information included depends on the implementation and the assertions provided; a creator's real identity or a complete history is not always present. A signature helps verify the integrity of the record and its binding to the asset, but does not guarantee that the statements in the record are true.

## 5.1 How C2PA Works

For background, see this introduction to [public-key cryptography and digital signatures](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/).

C2PA uses digital signatures and content hashes to bind provenance information to an asset.

1. **Manifest creation**: A compatible camera or software records provided assertions about origin or edits in a C2PA manifest. The recorded fields vary by tool and workflow.
2. **Cryptographic signature**: Hashes and a [digital signature](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/) let a verifier check the binding between the manifest and the asset.
3. **Storage and reference**: A manifest is usually embedded in an asset, but may be stored or referenced elsewhere depending on the format or service. Metadata can also be removed.

A verification tool can check an available manifest and its cryptographic binding to the asset, and report whether the signature or record has changed since it was created. C2PA data is optional; it may be removed or may not be updated when an asset is edited with a tool that does not support it. A valid signature does not prove that the statements in the manifest are true.

```mermaid
flowchart TD
    C["Creator / Camera"] --> M["Manifest Generation"]
    M --> S["Signature and Binding (Cryptographic Signature)"]
    S --> A["Asset with C2PA Manifest"]
    A --> P["Platform (Social Media Platform)"]
    P --> V["Validation Process"]
    V --> U["Display on User Screen (Content Credentials UI)"]
```

## 5.2 Checking Content Credentials

C2PA-enabled apps and validators may show signature status and recorded provenance. The display varies by service; there is no universal badge on every social-media post or image. The absence of Content Credentials is not evidence that an image is fake. Provenance is optional, and if metadata is removed, durable-credential mechanisms may sometimes help rediscover the associated record.

C2PA does not automatically certify something as "real." It provides information for assessing a signature, the record's signer, and the provenance that was recorded. The provenance alone cannot establish what an image depicts, whether a caption is accurate, or whether the recording context is truthful.

---

# 6. Next-Generation Information Literacy: What We Can Do

Technical countermeasures (such as deepfake detectors or provenance proofs like C2PA) are merely infrastructure to protect society. Ultimately, it is our human brains that decide whether to consume and spread information.

"Information literacy" in the AI era means adopting the following attitudes:

1. **Avoid Reflexive Spreading (Stop and Think)**
   Especially when exposed to shocking footage or content that incites anger (information appealing to emotions), stop for a moment and halt your hands from reposting or sharing. The primary goal of deepfake creators is to hack human emotions and make the information spread.
2. **Verify the Source of the Information (Verify the Source)**
   Was the information published by a reliable news organization? If provenance information is available, check who recorded what and whether its signature verifies, then cross-check with independent, reliable sources. Do not judge authenticity solely from the absence of provenance data.
3. **Healthy Skepticism that "Everything Might be Fake" (Healthy Skepticism)**
   Audio, video, and text can be edited or synthesized, but do not assume that everything can be forged easily; assess the evidence and source for each claim.

# Conclusion

As generative AI becomes more widely used, society must also address the risks of synthetic and manipulated media.

Frequency analysis and rPPG research examine clues under particular conditions, while C2PA provides information for verifying media provenance. None of these approaches guarantees truth by itself. It is important to combine source information, records, independent reporting, and primary evidence, while distinguishing confirmed facts from uncertainty.

Precisely because we are in an era where the boundary between reality and fiction is melting, the human "will" to try and discern the truth has become more important than ever.
---

## References

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).

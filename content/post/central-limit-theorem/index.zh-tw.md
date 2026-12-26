---
title: "中央極限定理（CLT）：樣本平均數趨近常態分配的條件與原理"
description: "詳細解說統計學中最重要的定理之一：中央極限定理。從直觀理解、數學證明到使用Python進行模擬驗證，為您深入剖析。"
date: 2026-09-14T13:20:38+09:00
lastmod: 2026-12-16T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "statistics"]
tags: ["中央極限定理", "機率論", "資料科學", "Python"]
slug: "central-limit-theorem"
---

## 1. 前言

**中央極限定理**（Central Limit Theorem，CLT）是資料科學與統計學的重要基礎。本文討論觀測值獨立同分配、平均數有限且變異數有限並為正的基本情形。在這些條件下，標準化樣本平均數的分配會隨著樣本數增加而趨近標準常態分配；原始觀測值本身並不會變成常態分配。

本文將針對中央極限定理進行廣泛的解說，從直觀的印象到嚴謹的數學定義，再到實際的應用案例。

## 2. 什麼是中央極限定理？

中央極限定理（CLT）是機率論與統計學的重要定理。在其基本形式中，如果隨機變數獨立同分配，共同平均數有限且變異數有限並為正，那麼適當標準化後的和或平均數將依分配收斂於標準常態分配。[柯西分配](/zh-tw/p/cauchy/)等不滿足條件的分配不能直接套用這一基本形式。

### 2.1 直觀理解

想像一下擲骰子。當擲一顆骰子時，出現的點數分配是均勻分配。然而，如果擲兩顆骰子並將其點數相加，分配就會呈現出以中央的7為頂點的三角形。進一步增加骰子的數量，其總和的分配就會越來越接近平滑的鐘形曲線，亦即 **常態分配** 。

### 2.2 數學定義

假設從某母體中隨機抽取的 $n$ 個觀測值 $X_1, X_2, \dots, X_n$ 獨立同分配（i.i.d.），共同平均數 $\mu$ 有限，且變異數滿足 $0<\sigma^2<\infty$。

設樣本平均數為 $\bar{X}_n = \frac{1}{n} \sum_{i=1}^{n} X_i$。根據中央極限定理，當 $n$ 足夠大時，如下所示標準化後的變數 $Z_n$ 將收斂於標準常態分配 $\mathcal{N}(0, 1)$。


$$
Z_n = \frac{\bar{X}_n - \mu}{\frac{\sigma}{\sqrt{n}}} \xrightarrow{d} \mathcal{N}(0, 1) \text{ 當 } n \to \infty
$$


這裡，$\xrightarrow{d}$ 表示依分配收斂。$\text{ 當 } n \to \infty$ 表示樣本數趨近於無限大。

## 3. 中央極限定理的視覺化

為了直觀地理解中央極限定理的運作方式，以下使用Mermaid繪製了流程圖。

```mermaid
graph TD
    A["i.i.d.母體（有限變異數；不必服從常態分配）"] --> B["抽取樣本數為n的樣本"]
    B --> C["計算樣本平均值"]
    C --> D["將樣本平均值標準化"]
    D --> E["Zₙ 的分布 → N(0,1)"]
```

## 4. 使用Python進行模擬

除了理論之外，讓我們實際執行程式來驗證一下。我們將從均勻分配中抽取資料，並模擬其平均數的分配情況。

```python
import numpy as np
import matplotlib.pyplot as plt

# 母體的參數（均勻分配 [0, 1]）
mu = 0.5
sigma = np.sqrt(1/12)

# 模擬設定
sample_sizes = [1, 5, 30, 100]
num_simulations = 10000

# 圖表繪製設定
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
axes = axes.flatten()

for i, n in enumerate(sample_sizes):
    # 從均勻分配中抽取 n 個樣本，進行 num_simulations 次試驗
    samples = np.random.uniform(0, 1, (num_simulations, n))
    
    # 計算每次試驗的樣本平均數
    sample_means = np.mean(samples, axis=1)
    
    # 繪製直方圖
    ax = axes[i]
    ax.hist(sample_means, bins=50, density=True, alpha=0.7, color='skyblue')
    ax.set_title(f"n={n}")
    
    # 加上理論上的常態分配曲線
    x = np.linspace(mu - 4*sigma/np.sqrt(n), mu + 4*sigma/np.sqrt(n), 100)
    y = (1 / (np.sqrt(2 * np.pi) * (sigma/np.sqrt(n)))) * np.exp(-0.5 * ((x - mu) / (sigma/np.sqrt(n)))**2)
    ax.plot(x, y, 'r-', lw=2)

plt.tight_layout()
plt.show()
```

執行這段程式碼可以發現，當 $n=1$ 時是均勻分配，但隨著 $n$ 的增大，直方圖越來越接近紅線的常態分配。

## 5. 中央極限定理的重要性與應用

中央極限定理的重要性在於：當適用條件成立且樣本數足夠大時，即使不知道母體的精確分配，也可以使用樣本平均數抽樣分配的常態近似進行假說檢定與建構信賴區間。小樣本或厚尾分配等情形仍須另行評估近似精確度。

### 5.1 統計推論的基礎
無論是在民意調查、品質管制還是A/B測試中，當我們從資料中推論某些結論時，其依據大多仰賴於中央極限定理。

### 5.2 誤差的累積
測量誤差與自然界中的許多雜訊可以建模為許多微小因素之和。只有在獨立性、有限變異數等假設合理時，常態近似才可能適用。常態分配也稱為[高斯分配](/zh-tw/p/gauss/)。

## 6. 深入探討：證明的方法

中央極限定理的嚴格證明需要使用特徵函數與[泰勒展開式](/zh-tw/p/taylor-and-maclaurin-series/)。這裡簡要介紹一下。

利用特徵函數 $\phi_X(t) = E[e^{itX}]$，獨立隨機變數之和的特徵函數等於各個特徵函數的乘積。透過計算標準化變數 $Z_n$ 的特徵函數並取 $n \to \infty$ 的極限，可以證明其收斂於標準常態分配的特徵函數 $e^{-t^2/2}$。這表明標準化變數的分配收斂於標準常態分配。

## 7. 結語

中央極限定理是一個極其優美的定理，它揭示了混亂資料背後隱藏的秩序。透過理解這個定理，您將能在資料分析與統計模型建構中獲得更深刻的洞察。


## 附錄：詳細的數學背景與歷史

### 附錄 1：在機率論中的發展
中央極限定理有著深厚的歷史，起源於亞伯拉罕·棣美弗證明了二項分配的常態近似。之後，皮埃爾-西蒙·拉普拉斯對其進行了推廣，亞歷山大·李亞普諾夫在更一般的條件下給出了證明。在現代機率論中，存在林德伯格條件與李亞普諾夫條件等各種擴充。這些條件確保了個別隨機變數對總和沒有決定性的影響。這就解答了一個根本性的問題：為什麼自然界與社會科學中各種各樣的現象都能用常態分配來近似。

### 附錄 2：適用條件與定理的含義

本文討論的基本形式中，獨立同分配、有限平均數 $\mu$ 與有限正變異數 $0<\sigma^2<\infty$ 是一組充分條件。在附加條件下，中央極限定理還有更一般的形式，例如適用於獨立但不同分配的隨機變數。

### 附錄 3：標準誤與[大數法則](/zh-tw/p/law-of-large-numbers/)

由獨立性可知，樣本平均數的期望值與變異數如下。標準誤是樣本平均數的標準差，而不是單筆觀測值的標準差。

$$
E[\bar X_n]=\mu,\qquad \operatorname{Var}(\bar X_n)=\frac{\sigma^2}{n},\qquad \operatorname{SE}(\bar X_n)=\frac{\sigma}{\sqrt n}.
$$

大數法則指出樣本平均數依機率收斂至 $\mu$。中央極限定理則描述偏離該值的波動在乘以 $\sqrt{n}$ 縮放後所呈現的分配形狀。


### 附錄 4：基於特徵函數證明的補充

設 $Y_i=(X_i-\mu)/\sigma$，$Z_n=n^{-1/2}\sum_{i=1}^nY_i$。由於 $E[Y_i]=0$，$E[Y_i^2]=1$，其特徵函數在原點附近可展開為：

$$
\phi_Y(t)=E[e^{itY}]=1-\frac{t^2}{2}+o(t^2)\quad(t\to0).
$$

根據獨立性可得下式。極限是標準常態分配的特徵函數，因此根據萊維連續性定理可知其依分配收斂。特徵函數與動差母函數不同，此證明並不需要動差母函數的存在。

$$
\phi_{Z_n}(t)=\left[\phi_Y\!\left(\frac{t}{\sqrt n}\right)\right]^n
=\left[1-\frac{t^2}{2n}+o\!\left(\frac1n\right)\right]^n
\longrightarrow e^{-t^2/2}.
$$

### 附錄 5：不適用的例子與近似精確度

柯西分配既沒有有限的平均數，也沒有有限的變異數，獨立的標準柯西變數的樣本平均數仍然是標準柯西分配。此外，如果所有的 $X_i$ 都等於同一個非退化隨機變數，則它們是不獨立的，取平均值也不會減少離散程度。也沒有保證「只要 $n\ge30$ 就足夠了」。所需的樣本數因偏度與尾部厚度而異。對於獨立但不同分配的擴充，必須確認諸如林德伯格條件或李亞普諾夫條件等附加條件。

## 參考資料

- [MIT 18.05: Central Limit Theorem and the Law of Large Numbers](https://math.mit.edu/~dav/05.dir/class6-prep.pdf)


- J. W. Lindeberg, “Eine neue Herleitung des Exponentialgesetzes in der Wahrscheinlichkeitsrechnung,” *Mathematische Zeitschrift* 15 (1922), 211–225. [DOI](https://doi.org/10.1007/BF01494395) · [Zenodo PDF](https://zenodo.org/records/2412242)

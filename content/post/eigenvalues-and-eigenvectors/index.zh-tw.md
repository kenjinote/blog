---
title: "特徵值與特徵向量：矩陣變換中「方向不變」的特殊向量及其應用"
description: "詳細講解線性代數中最重要的概念之一：特徵值與特徵向量，從幾何意義、具體計算方法到機器學習與物理學中的應用。結合Python實現範例，旨在幫助讀者獲得直觀的理解。"
slug: "eigenvalues-and-eigenvectors"
date: "2026-09-20T14:40:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["線性代數", "特徵值", "特徵向量", "數學", "機器學習", "python", "資料科學"]
---

## 引言

在學習線性代數時，許多人遇到的第一個難關可能是「矩陣乘法」或「[行列式](/zh-tw/p/geometric-meaning-of-determinant/)」。然而，跨越這些障礙之後，真正的威力源泉在於 **特徵值** (Eigenvalue) 與 **特徵向量** (Eigenvector)，它們正是線性代數在現代科學與工程中發揮巨大作用的核心。

從機器學習中的降維技術 (PCA)、支撐Google搜尋引擎的PageRank演算法，到建築物的抗震設計以及量子力學中的薛丁格方程式，特徵值和特徵向量無處不在。

本文的目標不僅是推導數學公式，更在於直觀地理解其「幾何意義」。我們將從具體的計算方法一直講解到它們在現實世界中的廣泛應用。

## 矩陣線性變換與幾何直觀

為了理解特徵值和特徵向量，你首先需要轉變對「什麼是矩陣」的看法。矩陣不僅僅是數字的排列，它是空間中的 **變換器 (Transformation)**。

將一個向量 $\mathbf{v}$ 乘以矩陣 $A$ 的操作 $A\mathbf{v}$，意味著將向量 $\mathbf{v}$ 轉換為另一個新向量 $\mathbf{v}'$。

$$ \mathbf{v}' = A\mathbf{v} $$

一般來說，將向量乘以矩陣後，該向量的「方向」和「大小」都會發生改變。然而，無論整個空間如何扭曲，可能存在一種特殊的向量，其 **「方向完全不發生改變（或恰好完全反向）」**。這就是 **特徵向量**。而表示該向量在變換後「被拉伸或壓縮了多少」的倍率，就是 **特徵值**。

從幾何學上看，在進行拉伸或旋轉空間的線性變換時，這其實就是尋找在變換前後依然保持在同一直線上的向量的過程。

```mermaid
graph LR
    A["輸入向量 v"] -->|"矩陣 A 的變換"| B["輸出向量 Av"]
    C["特徵向量 x"] -->|"矩陣 A 的變換"| D["輸出向量 Ax = λx"]
    style C stroke:#ff9900,stroke-width:2px
    style D stroke:#ff9900,stroke-width:2px
```

## [特徵值與特徵向量](https://kenji.blog/zh-tw/p/eigenvalues-and-eigenvectors/)的定義及數學背景

在數學上，對於一個方陣 $A$，如果存在一個非零向量 $\mathbf{v}$ 和一個純量 $\lambda$，滿足以下條件，那麼 $\mathbf{v}$ 就被稱為矩陣 $A$ 的 **特徵向量**，而 $\lambda$ 則被稱為 **特徵值**。

$$ A\mathbf{v} = \lambda \mathbf{v} $$

這裡的關鍵在於，等式的左邊是「矩陣與向量的乘積」，而右邊是「純量與向量的乘積」。矩陣所帶來的複雜的多維變換，對於特定的方向（特徵向量）來說，退化為了簡單的常數倍乘（一維縮放）。

讓我們來變換一下這個等式。設 $I$ 為單位矩陣，所以我們可以寫成 $\mathbf{v} = I\mathbf{v}$：

$$ A\mathbf{v} = \lambda I\mathbf{v} $$
$$ A\mathbf{v} - \lambda I\mathbf{v} = \mathbf{0} $$
$$ (A - \lambda I)\mathbf{v} = \mathbf{0} $$

為了讓滿足此方程式的非零向量 $\mathbf{v}$ 存在，其充要條件是矩陣 $(A - \lambda I)$ 沒有反矩陣，也就是說它的[行列式](/zh-tw/p/geometric-meaning-of-determinant/)必須為零。

$$ \det(A - \lambda I) = 0 $$

這被稱為 **特徵方程式 (Characteristic Equation)**。

## 特徵方程式與具體計算步驟

接下來，讓我們使用一個具體的 $2 \times 2$ 矩陣，手動計算其特徵值和特徵向量。這是線性代數考試中非常常見的一步。

作為一個例子，我們考慮以下矩陣 $A$：

$$
A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}
$$

### 步驟 1: 計算特徵值

首先，求解特徵方程式 $\det(A - \lambda I) = 0$ 來得到特徵值 $\lambda$。

$$
A - \lambda I = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix} - \begin{pmatrix} \lambda & 0 \\ 0 & \lambda \end{pmatrix} = \begin{pmatrix} 4-\lambda & 1 \\ 2 & 3-\lambda \end{pmatrix}
$$

計算其[行列式](/zh-tw/p/geometric-meaning-of-determinant/)：

$$
\det(A - \lambda I) = (4-\lambda)(3-\lambda) - (1)(2) = (\lambda^2 - 7\lambda + 12) - 2 = \lambda^2 - 7\lambda + 10
$$

將其設為零：

$$
\lambda^2 - 7\lambda + 10 = 0
$$

透過因式分解：

$$
(\lambda - 2)(\lambda - 5) = 0
$$

因此，特徵值為 $\lambda_1 = 2$ 和 $\lambda_2 = 5$。

### 步驟 2: 計算特徵向量

對於每一個特徵值，我們來求解對應的特徵向量。即解方程式 $(A - \lambda I)\mathbf{v} = \mathbf{0}$。設 $\mathbf{v} = \begin{pmatrix} x \\ y \end{pmatrix}$。

**情況 1: 當特徵值為 2 時**

$$
(A - 2I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

由此得到方程式 $2x + y = 0$。因為 $y = -2x$，所以使用常數 $c$，特徵向量可以寫成 $\begin{pmatrix} c \\ -2c \end{pmatrix}$。取最簡單的整數形式令 $x = 1$：

$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ -2 \end{pmatrix}
$$

**情況 2: 當特徵值為 5 時**

$$
(A - 5I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

由此得到 $-x + y = 0$，即 $x = y$。和前面一樣選擇簡單的整數比，其中一個特徵向量為：

$$
\mathbf{v}_2 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}
$$

現在，我們求出了矩陣 $A$ 的所有特徵值和特徵向量。

## 使用Python計算[特徵值與特徵向量](https://kenji.blog/zh-tw/p/eigenvalues-and-eigenvectors/)

在現代實際應用中，我們絕不會手工去計算大型矩陣的特徵值。藉助Python的數值計算庫NumPy，只需短短幾行程式碼即可完成。

```python
import numpy as np

# 定義矩陣A
A = np.array([[4, 1],
              [2, 3]])

# 計算特徵值和特徵向量
eigenvalues, eigenvectors = np.linalg.eig(A)

print("特徵值 (Eigenvalues):", eigenvalues)
print("特徵向量 (Eigenvectors):\n", eigenvectors)

# 輸出範例:
# 特徵值 (Eigenvalues): [5. 2.]
# 特徵向量 (Eigenvectors):
#  [[ 0.70710678 -0.4472136 ]
#   [ 0.70710678  0.89442719]]
```

NumPy的 `np.linalg.eig` 函式返回的是標準化（長度為1）後的特徵向量。可以看出它們是我們手算的向量 $\begin{pmatrix} 1 \\ 1 \end{pmatrix}$ 和 $\begin{pmatrix} 1 \\ -2 \end{pmatrix}$ 的常數倍，這證實了它們指向完全相同的方向。

## 矩陣的對角化及其強大優勢

特徵值和特徵向量最重要的應用之一是 **矩陣的[對角化](/zh-tw/p/diagonalization-and-jordan-normal-form/)**。[對角化](/zh-tw/p/diagonalization-and-jordan-normal-form/)是指將一個複雜的矩陣 $A$ 利用一個容易計算的對角矩陣 $D$ 分解為如下形式：

只有當$A$可對角化時，分解$A=PDP^{-1}$才成立；也就是說，$n\times n$矩陣必須有$n$個線性獨立的特徵向量。

$$ A = P D P^{-1} $$

其中，$P$ 是將特徵向量作為列向量排列成的矩陣，而 $D$ 是以對應的特徵值作為對角線元素的對角矩陣。

使用之前的例子：

$$
P = \begin{pmatrix} 1 & 1 \\ -2 & 1 \end{pmatrix}, \quad D = \begin{pmatrix} 2 & 0 \\ 0 & 5 \end{pmatrix}
$$

為什麼這種[對角化](/zh-tw/p/diagonalization-and-jordan-normal-form/)如此重要？那是因為 **它使矩陣的次方運算變得極其簡單**。

例如，假設你想計算 $A$ 的 $100$ 次方。直接計算 $A^{100}$ 的計算量大得驚人。但是，如果利用[對角化](/zh-tw/p/diagonalization-and-jordan-normal-form/)：

$$
A^{100} = (P D P^{-1})(P D P^{-1}) \dots (P D P^{-1}) = P D^{100} P^{-1}
$$

中間的 $P^{-1}P$ 全部化為單位矩陣 $I$ 從而被消去，這就變成了一個非常簡單的等式。對角矩陣 $D$ 的次方運算，只需要將其對角元素進行次方運算即可：

$$
D^{100} = \begin{pmatrix} 2^{100} & 0 \\ 0 & 5^{100} \end{pmatrix}
$$

這一性質在預測[馬可夫鏈](https://kenji.blog/zh-tw/p/markov-chain/)等機率模型中的長期狀態、求解微分方程式組，甚至在推導費氏數列的一般項公式時，都是不可或缺的技巧。

## [特徵值與特徵向量](https://kenji.blog/zh-tw/p/eigenvalues-and-eigenvectors/)在現實世界中的應用

剛才我們探討了數學層面，但這些概念在解決現實世界的各種挑戰時發揮著引擎般的作用。

### 1. 主成分分析 (PCA) 與資料科學

在機器學習和資料科學領域，有一種被稱為 **主成分分析 (Principal Component Analysis, PCA)** 的技術，它可以將高維資料（例如包含數百像素的圖像資料或大量使用者行為紀錄）壓縮為可分析的低維度。

在PCA中，我們會計算資料共變異數矩陣的特徵值和特徵向量。
- **特徵向量**：代表資料變異數最大的「新軸（主成分）」方向。
- **特徵值**：代表資料沿著該新軸的變異數大小（資訊量）。

透過按照特徵值降序選擇特徵向量，我們可以最大限度地減少資訊損失，同時降低資料的維度。這不僅有助於資料視覺化、加快機器學習模型的訓練速度，還能有效去除雜訊。

```mermaid
flowchart TD
    A["高維資料集"] --> B["資料中心化"]
    B --> C["計算共變異數矩陣"]
    C --> D["計算特徵值和特徵向量"]
    D --> E["按特徵值降序排序"]
    E --> F["提取前 k 個特徵向量"]
    F --> G["將資料轉換到新的低維空間"]
```

### 2. Google的PageRank演算法

在網際網路黎明期，將Google搜尋引擎推向世界第一的正是 **PageRank** 演算法。該演算法將網頁間的連結結構表示為一個巨大的矩陣，並將「被重要網頁連結的網頁也是重要的」這一思想用數學模型表達出來。

在常見的PageRank表述中，PageRank是Google轉移矩陣的穩態分布；該矩陣會處理沒有外連結的節點，並包含阻尼（隨機跳轉），因此不能只由原始連結矩陣直接得出。PageRank向量是特徵值1對應的機率特徵向量，可以透過反覆計算近似求得。

### 3. 量子力學與物理系統

在量子力學中，能量和動量等可觀測量由厄米（自伴）算符表示。 對於具有離散譜的可觀測量，理想投影測量的可能結果是其特徵值。若存在簡併，測量後的狀態屬於相應的特徵子空間，不一定是某一個特定的特徵向量。有些可觀測量也具有連續譜。

著名的薛丁格方程式：

$$ \hat{H}\psi = E\psi $$

這是與時間無關的薛丁格方程式，也是哈密頓算符$\hat{H}$的特徵值問題。對於離散本徵態，$E$是能量特徵值，$\psi$是對應的狀態。完整的薛丁格方程式還包括並非此特徵值問題的含時形式。

對於結構物的無阻尼自由振動，通常會求解$K\phi=\omega^2M\phi$這類廣義特徵值問題，其中$K$是剛度矩陣，$M$是質量矩陣。特徵值是固有角頻率的平方，特徵向量表示振動模態。實際的頻率與共振評估還需考慮單位、阻尼和激振力。

## 概念範圍與應用說明

特徵值與特徵向量的存在及性質，取決於向量空間是實數域還是複數域。矩陣只有在擁有與維度相同數量的線性獨立特徵向量時才能對角化。PCA 通常使用中心化資料的對稱共變異數矩陣；是否標準化則依特徵尺度決定。PageRank 是包含阻尼與懸掛節點處理的機率轉移矩陣之穩態分布，不是原始連結矩陣。

在結果離散的理想投影測量中，可能結果是特徵值；若有簡併，測量後狀態屬於對應特徵子空間，不一定是某一個特徵向量。無阻尼結構自由振動通常求解 $K\phi=\omega^2 M\phi$，因此特徵值是固有角頻率的平方。NumPy 不保證特徵值順序，應將每個值與相同欄位的特徵向量配對。

## 總結

乍看之下，[特徵值與特徵向量](https://kenji.blog/zh-tw/p/eigenvalues-and-eigenvectors/)可能像是抽象的數學謎題。但在幾何上，它是從矩陣產生的複雜變換中，提取出「絕不改變的本質軸」的操作。它的應用範圍非常廣泛，涵蓋了計算機科學、資料科學、理論物理和機械工程等領域。

- **特徵向量**：變換後方向不變的，系統最本質的方向或模式。
- **特徵值**：代表該方向在變換後被拉伸或壓縮了多少的縮放因子（重要度、能量、頻率等）。

掌握了這種直觀的意象，你就會發現線性代數不僅僅是一堆計算規則，它是一門極其強大的語言，能夠用簡單的方式描述複雜的世界，並揭示其隱藏的結構。在學習更高級的數學或機器學習演算法時，這些基礎概念將成為你最可靠的武器。

## 參考資料

- [MIT OpenCourseWare: Diagonalization and powers of A](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-22-diagonalization-and-powers-of-a/)
- [NumPy: numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html)
- [scikit-learn: PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [Cornell: PageRank algorithm](https://pi.math.cornell.edu/~mec/Winter2009/RalucaRemus/Lecture3/lecture3.html)
- [MIT OpenCourseWare: Frequencies and mode shapes](https://ocw.mit.edu/courses/res-2-002-finite-element-procedures-for-solids-and-structures-spring-2010/resources/lecture-12/)
- [University of Glasgow: Introduction to Quantum Information](https://www.gla.ac.uk/media/Media_344957_smxx.pdf)

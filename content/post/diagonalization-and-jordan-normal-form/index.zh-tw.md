---
title: "對角化與喬丹標準型：將複雜矩陣極致簡化的分類法"
description: "詳細講解線性代數中的對角化以及無法對角化的矩陣的喬丹標準型，涵蓋其直觀含義、數學定義以及在物理和工程中的應用。"
slug: "diagonalization-and-jordan-normal-form"
date: "2026-09-20T14:50:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "matrix", "eigenvalue", "jordan-normal-form"]
---

## 引言

在學習線性代數的過程中，許多人面臨的一大障礙就是 **對角化** 和 **喬丹標準型**。矩陣是描述空間變形（線性變換）的強大工具，但如果不加處理，通常很難直接看出其性質。本文將極其詳細地介紹對角化這一將複雜矩陣極致簡化的強大方法，以及用來拯救無法對角化的矩陣的喬丹標準型，內容涵蓋其背後的直觀含義、嚴格的數學定義，直到在物理學和工程學中的應用。

## 什麼是矩陣：作為變換的視角

直觀理解對角化的第一步，是不要將矩陣僅僅看作「數字的排列」，而是將其理解為「如何扭曲空間」的幾何變換規則。透過重新選擇合適的基底，即使是完全相同的變換，其矩陣表示也可能變得極其簡單。

```mermaid
graph TD
    A["原基底下的矩陣 $A$"] -->|"基底變換矩陣 $P$"| B["新基底下的矩陣 $B = P^{-1}AP$"]
    B -->|"執行計算"| C["新基底下的結果"]
    C -->|"逆變換 $P$"| D["原基底下的結果"]
```

## 對角化的基本概念

### 直觀理解

矩陣 $A$ 可對角化意味著，從合適的視角（新基底）來看，該矩陣表示的變換不過是「沿著各個座標軸單純地拉伸和收縮」。

### 數學定義與定理

$n \times n$ 矩陣 $A$ 可對角化，是指存在一個可逆矩陣 $P$，使得可以構造出一個對角矩陣 $D$，滿足：

$$
P^{-1} A P = D
$$

在這裡，$D$ 的對角元素是 $A$ 的 **[特徵值](/zh-tw/p/eigenvalues-and-eigenvectors/)** $\lambda_i$，而 $P$ 的各個欄向量是對應的 **特徵向量** $\mathbf{v}_i$。必要且充分條件是：在所考慮的數域上，$A$ 有 $n$ 個線性獨立的特徵向量。

## 對角化的具體計算示例

### 3階方陣示例

$$
A = \begin{pmatrix}
4 & -1 & 6 \\
2 & 1 & 6 \\
2 & -1 & 8
\end{pmatrix}
$$

**步驟1：計算[特徵值](/zh-tw/p/eigenvalues-and-eigenvectors/)**
解特徵方程式：

$$
\det\begin{pmatrix}4-\lambda&-1&6\\2&1-\lambda&6\\2&-1&8-\lambda\end{pmatrix}=-(\lambda-2)^2(\lambda-9)=0
$$

得到[特徵值](/zh-tw/p/eigenvalues-and-eigenvectors/) $\lambda=2$（代數重數為2）和 $\lambda=9$。

**步驟2：計算特徵向量**
當 $\lambda = 2$ 時：
$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} -3 \\ 0 \\ 1 \end{pmatrix}
$$
當 $\lambda = 9$ 時：
$$
\mathbf{v}_3 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
$$

**步驟3：執行對角化**
令 $P = (\mathbf{v}_1 \ \mathbf{v}_2 \ \mathbf{v}_3)$，則：
$$
P^{-1} A P = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 9
\end{pmatrix}
$$

## 為什麼存在無法對角化的矩陣？

代數重數是特徵值作為特徵多項式根的重複次數；幾何重數是對應特徵空間的維度。兩者滿足：
$$
1 \leq \text{幾何重數} \leq \text{代數重數}
$$
如果幾何重數嚴格小於代數重數，該矩陣就不會有足夠數量的特徵向量，從而無法被對角化。

### 無法對角化的矩陣範例

$$
B=\begin{pmatrix}1&1\\0&1\end{pmatrix}
$$

特徵值 $\lambda=1$ 的代數重數為2。由 $(B-I)\mathbf{x}=\mathbf{0}$ 可得 $x_2=0$，因此特徵向量只有 $(1,0)^T$ 的倍數，幾何重數為1。

## 喬丹標準型的理論

在複數域上（更一般地說，當特徵多項式在基礎數域上可分解為一次因式時），**喬丹標準型**為矩陣提供一種相似標準形，也適用於無法對角化的矩陣。

### 喬丹區塊的定義

喬丹標準型是由 **喬丹區塊** 所組成：
$$
J_k(\lambda) = \begin{pmatrix}
\lambda & 1 & 0 & \cdots & 0 \\
0 & \lambda & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & 1 \\
0 & 0 & \cdots & 0 & \lambda
\end{pmatrix}
$$

### 廣義特徵向量
為了構造喬丹標準型，引入了 **廣義特徵向量**：
$$
(A - \lambda I)^k \mathbf{v} = \mathbf{0} \quad \text{以及} \quad (A - \lambda I)^{k-1} \mathbf{v} \neq \mathbf{0}
$$

喬丹鏈中的向量也滿足：

$$
(A-\lambda I)\mathbf{v}_k=\mathbf{v}_{k-1},\quad (A-\lambda I)\mathbf{v}_{k-1}=\mathbf{v}_{k-2},\quad \dots,\quad (A-\lambda I)\mathbf{v}_2=\mathbf{v}_1
$$

其中 $\mathbf{v}_1$ 是一般特徵向量。

## 喬丹標準型的推導範例

對矩陣 $B$，令 $\mathbf{v}_1=(1,0)^T$。求廣義特徵向量 $\mathbf{v}_2$ 時，解 $(B-I)\mathbf{v}_2=\mathbf{v}_1$：

$$
\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}
$$

可得 $y=1$，而 $x$ 任意。取 $x=0$，得到 $\mathbf{v}_2=(0,1)^T$。令 $P=(\mathbf{v}_1\ \mathbf{v}_2)=I$，則 $P^{-1}BP=B$，所以 $B$ 已是單一喬丹區塊。

## 應用：微分方程式與矩陣指數函數

系統 $\frac{d\mathbf{x}}{dt}=A\mathbf{x}$ 的解為 $\mathbf{x}(t)=e^{At}\mathbf{x}(0)$。矩陣指數函數以泰勒級數定義：
$$
e^{At}=I+At+\frac{1}{2!}(At)^2+\frac{1}{3!}(At)^3+\cdots
$$

### 使用對角化計算 $e^{At}$

若 $A=PDP^{-1}$，則：
$$
e^{At} = P e^{Dt} P^{-1}
$$

### 喬丹標準型下的 $e^{At}$

對於喬丹區塊 $J_k(\lambda)$：
$$
e^{J_k(\lambda)t}=e^{\lambda t}\begin{pmatrix}
1&t&\frac{t^2}{2!}&\cdots&\frac{t^{k-1}}{(k-1)!}\\
0&1&t&\cdots&\frac{t^{k-2}}{(k-2)!}\\
\vdots&\vdots&\ddots&\ddots&\vdots\\
0&0&\cdots&1&t\\
0&0&\cdots&0&1
\end{pmatrix}
$$
因此解中會出現 $te^{\lambda t}$ 等項。

## [凱萊-哈密頓定理](https://kenji.blog/zh-tw/p/cayley-hamilton-theorem/)與最小多項式

每個方陣 $A$ 都滿足自己的特徵多項式 $p(\lambda)=\det(\lambda I-A)$，亦即 $p(A)=0$（零矩陣），這就是凱萊－哈密頓定理。**最小多項式** $m(\lambda)$ 是滿足 $m(A)=0$ 的首一最低次多項式。若特徵多項式在底域上可分解為一次因式，則 $A$ 可對角化若且唯若 $m$ 是互異一次因式的乘積；其中 $m$ 中 $(\lambda-\lambda_i)$ 的指數，等於特徵值 $\lambda_i$ 對應的最大喬丹區塊大小。

## 對角化與[奇異值分解 (SVD)](https://kenji.blog/zh-tw/p/singular-value-decomposition/) 的區別

對角化 $A=PDP^{-1}$ 只適用於方陣。SVD $A=U\Sigma V^*$ 則適用於任意 $m\times n$ 矩陣；複數情形的 $U,V$ 為酉矩陣，實數情形則為正交矩陣。矩形矩陣 $\Sigma$ 的對角線包含非負奇異值。SVD 可用於資料壓縮與計算偽逆。

```mermaid
graph LR
    A["任意矩陣 $A$"] -->|"SVD"| B["$U \Sigma V^*$"]
    B -->|"複數：酉；實數：正交"| C["資料分析與壓縮"]
    D["方陣 $A$"] -->|"對角化"| E["$P D P^{-1}$"]
    E -->|"非常適合迭代計算"| F["動力系統與微分方程式"]
```

## 力學系與[馬可夫鏈](https://kenji.blog/zh-tw/p/markov-chain/)的應用

離散系統 $\mathbf{x}_{k+1}=A\mathbf{x}_k$ 經過 $k$ 步後為 $\mathbf{x}_k=A^k\mathbf{x}_0$。若 $A=PDP^{-1}$，則 $A^k=PD^kP^{-1}$，而計算 $D^k$ 只需分別將對角元素取 $k$ 次方。特徵值的大小及單位圓上特徵值的重數，有助於分析長期行為。PageRank 等隨機過程可運用特徵向量與迭代法，但演算法不一定需要先對角化矩陣。

## 量子力學中對角化的意義

量子力學中的可觀測量以厄米矩陣表示，具有實特徵值，且可由酉矩陣對角化。對角化哈密頓量可找出系統的能量本徵態。

## 現代控制理論中的可控性與可觀測性

線性時不變（LTI）系統可寫成狀態空間形式：
$$
\frac{d\mathbf{x}}{dt}=A\mathbf{x}+B\mathbf{u},\qquad
\mathbf{y}=C\mathbf{x}+D\mathbf{u}.
$$
若 $A$ 可對角化，換基底後可用互相獨立的模態表示系統；若系統有缺陷，喬丹鏈內的耦合仍然存在。此表示有助於分析哪些輸入能影響模態（**可控性**），以及哪些模態能在輸出中觀察到（**可觀測性**）。

在量子力學中，將矩陣對角化無非就是尋找系統的能量本徵態。在控制理論中，這能直觀評估系統的 **可控性** 與 **可觀測性**。

## 數值計算與程式設計

以下 Python 範例計算實矩陣的特徵值與複數 Schur 分解：
```python
import numpy as np
from scipy.linalg import schur, eigvals

# 由實數元素構成的 4×4 矩陣
A = np.array([[5, 4, 2, 1],
              [0, 1, -1, -1],
              [-1, -1, 3, 0],
              [1, 1, -1, 2]])

# 特徵值
eigenvalues = eigvals(A)
print("特徵值:", eigenvalues)

# 複數 Schur 分解中，Z 為酉矩陣而 T 為上三角矩陣；數值計算通常優先使用 Schur 分解，而非 Jordan 標準型。
T, Z = schur(A, output='complex')
print("上三角矩陣 T:")
print(np.round(T, 4))
```

## 總結
對角化能簡化可對角化的矩陣；喬丹標準型則描述無法對角化時仍可得到的標準形式。

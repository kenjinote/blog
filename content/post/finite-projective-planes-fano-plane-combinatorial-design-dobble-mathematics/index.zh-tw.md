---
title: "如何設計一副任意兩張都恰好只有一個共同圖案的卡牌？走進有限幾何的世界"
description: "Dobble 與有限射影平面的數學：法諾平面、有限體、組合設計、6 階與 10 階射影平面的不存在性證明，以及 12 階平面的開放問題。"
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "數學"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

如果你玩過裝在圓形鐵盒裡的全球暢銷派對卡牌遊戲<strong>《Dobble》（北美版名為《Spot It!》，台灣與港澳常譯作《哆寶》）</strong>，你一定會對它簡單卻神奇的規則印象深刻。鐵盒裡裝有一疊圓形卡牌，<strong>每張卡牌上印有 8 個不同的圖案（符號）</strong>——雪人、鑰匙、太陽眼鏡、船錨、愛心、恐龍、閃電等，大小和旋轉角度各不相同。當任意翻開兩張卡牌時，玩家們要比拚眼力，率先找出兩張卡牌上共同擁有的那個圖案並喊出它的名字。

任何玩過幾局的人都會產生一種強烈的數學震撼：<strong>無論你從整副牌中任意抽出哪兩張卡牌，它們之間必定存在共同的圖案，而且永遠恰好只有 1 個共同圖案！</strong>既不會出現毫無交集的情況，也絕不會出現兩個以上圖案重複的情況。整副牌中的每一對卡牌，都被唯一的一座橋樑精確地連接在一起。

這個簡單的遊戲呈現了<strong>有限射影幾何</strong>、<strong>有限體（$\mathbb{F}_q$）</strong>與<strong>組合設計理論</strong>之間的聯繫。研究完整射影平面的構造，會遇到歐拉三十六軍官問題、Bruck-Ryser-Chowla 定理、10 階射影平面的不存在性證明，以及 12 階平面至今仍未解的存在問題。

---

## 第一章：藏在《Dobble》鐵盒裡的三大數學之謎

讓我們先用數學家的眼光審視市售版《Dobble》的規格。打開鐵盒，裡面共有 <strong>55 張卡牌</strong>，每張卡牌印有 <strong>8 個不同的圖案</strong>。

下文構造的 7 階完整射影平面使用 57 種圖案。但「任意兩張卡恰好共享一個圖案」這項規則本身並不能推出圖案總數為 57。從這 57 種圖案中任選 8 種所形成的候選卡牌數為:

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1,652,411,475$$

候選卡牌超過 <strong>16.5 億種</strong>。從中挑選兩兩滿足唯一匹配條件的卡組是一個組合搜尋問題；代數構造可以直接給出完整結構。由此，我們面臨<strong>三大核心數學之謎</strong>：

1. <strong>第一之謎（7 階完整射影平面）</strong>：它包含<strong>57 張卡與 57 種圖案</strong>。查閱的資料沒有說明市售盒裝產品為何只有 55 張。
2. <strong>第二之謎（代數構造藍圖）</strong>：如何不靠任何試錯，利用純粹的代數演算法一次性寫出全部 57 張卡牌的圖案分配方案？
3. <strong>第三之謎（完整射影平面的存在性）</strong>：為何 2、3、4、5、7 階射影平面存在，而 6 階與 10 階射影平面已被證明不存在？這些結果針對完整射影平面，並不表示所有滿足「任意兩張卡恰有一個共同圖案」的卡牌集合都不存在。

解開這三大謎團的鑰匙，源於文藝復興時期的透視繪畫與<strong>射影幾何學（Projective Geometry）</strong>。

---

## 第二章：從歐幾里得幾何到射影幾何 —— 無窮遠點與對偶原理

### 2.1 消除「平行線不相交」的例外

在我們熟悉的歐幾里得平面幾何（$\mathbb{R}^2$）中，「點」與「直線」遵循兩條基本性質：
- <strong>性質 A</strong>：任意兩個不同的點，確定<strong>唯一一條</strong>直線。
- <strong>性質 B'</strong>：任意兩條不同的直線，相交於<strong>唯一一個</strong>點——<em>除非這兩條直線互相平行（此時它們永不相交）</em>。

對於追求完美對稱的數學家而言，性質 B' 末尾的「除非平行」是一個破壞點線對稱性的刺眼瑕疵。15 世紀義大利文藝復興時期的畫家（如布魯內萊斯基、阿爾伯蒂、杜勒）在研究<strong>線性透視法</strong>時發現：地面上向遠方無限延伸的兩條平行鐵軌，在畫布的地平線上會匯聚並相交於同一個點——<strong>消失點（Vanishing Point）</strong>。

17 世紀法國數學家<strong>吉拉德·笛沙格（Girard Desargues, 1591–1661）</strong>與 19 世紀法國幾何學家<strong>讓-維克托·彭賽列（Jean-Victor Poncelet, 1788–1867）</strong>將這一藝術直覺嚴格化，透過對普通仿射平面 $\mathbb{A}^2$ 進行三步「射影完備化」手術，徹底消滅了平行線：

1. <strong>平行線束與無窮遠點</strong>：將平面上所有具有相同斜率 $m$ 的平行線歸為一族（稱為平行線束，鉛直線斜率記為 $m = \infty$）。為每一個斜率 $m$ 引入一個新的理想點 $P_\infty(m)$，稱為<strong>無窮遠點（Point at Infinity）</strong>，並規定所有斜率為 $m$ 的直線都穿過 $P_\infty(m)$。
2. <strong>不同斜率的交點</strong>：斜率不同（$m_1 \neq m_2$）的兩條直線已經在普通平面內相交於唯一一點，它們不共享無窮遠點。
3. <strong>無窮遠直線</strong>：將所有方向的無窮遠點 $\{P_\infty(m)\}$ 收集起來，規定它們共同位於一條全新的直線 $\ell_\infty$ 上，稱為<strong>無窮遠直線（Line at Infinity，即數學地平線）</strong>。

經過這番改造，原本平行的兩條斜率為 $m$ 的直線在無窮遠點 $P_\infty(m)$ 唯一相交；普通直線與無窮遠直線 $\ell_\infty$ 也在 $P_\infty(m)$ 唯一相交。<strong>在射影平面中，「平行」的概念徹底消失，任何兩條不同的直線都毫無例外地相交於唯一一點！</strong>

### 2.2 射影平面的三條公理與點線對偶原理

設 $\mathcal{P}$ 為點的集合，$\mathcal{L}$ 為直線的集合，$\mathcal{I} \subset \mathcal{P} \times \mathcal{L}$ 為關聯關係（點 $P$ 在直線 $\ell$ 上）。若三元組 $(\mathcal{P}, \mathcal{L}, \mathcal{I})$ 滿足以下三條公理，則稱之為<strong>射影平面（Projective Plane）</strong>：

- <strong>公理 P1</strong>：任意兩個不同的點 $P, Q \in \mathcal{P}$，恰好共同位於<strong>唯一一條</strong>直線 $\ell \in \mathcal{L}$ 上。
- <strong>公理 P2</strong>：任意兩條不同的直線 $\ell_1, \ell_2 \in \mathcal{L}$，恰好相交於<strong>唯一一個</strong>點 $P \in \mathcal{P}$。
- <strong>公理 P3（非退化四點公理）</strong>：存在至少<strong>四個處於一般位置的點</strong>，使得其中任意三點都不共線。

觀察公理 P1 和 P2：如果我們將公理中的「點」與「直線」互換，「位於……上」與「穿過……」互換，公理體系保持完全不變！這被稱為射影幾何的<strong>對偶原理（Principle of Duality）</strong>。當我們把射影幾何的語言翻譯成《Dobble》時，奇蹟出現了：

| 射影幾何概念 | 解釋 A（標準字典） | 解釋 B（對偶字典） |
| :--- | :--- | :--- |
| <strong>點 $P \in \mathcal{P}$</strong> | <strong>圖案（符號）</strong> | <strong>卡牌</strong> |
| <strong>直線 $\ell \in \mathcal{L}$</strong> | <strong>卡牌（包含若干圖案的集合）</strong> | <strong>圖案（印有該圖案的卡牌集合）</strong> |
| <strong>關聯 $(P, \ell) \in \mathcal{I}$</strong> | 圖案 $P$ 印在卡牌 $\ell$ 上 | 卡牌 $P$ 上印有圖案 $\ell$ |
| <strong>公理 P2 的含義</strong> | <strong>任意兩張不同的卡牌，恰好共享唯一 1 個圖案</strong> | 任意兩個不同的圖案，恰好同時出現在唯一 1 張卡牌上 |
| <strong>公理 P1 的含義</strong> | 任意兩個不同的圖案，恰好同時出現在唯一 1 張卡牌上 | <strong>任意兩張不同的卡牌，恰好共享唯一 1 個圖案</strong> |

```mermaid
flowchart TD
    subgraph Affine["1. 經典歐幾里得 / 仿射平面"]
        A1["任意 2 個不同點確定唯一 1 條直線"]
        A2["平行線永不相交（破壞對稱性的例外）"]
    end

    subgraph Completion["2. 射影完備化（笛沙格 1639 & 彭賽列 1822）"]
        B1["為每束斜率為 m 的平行線添加無窮遠點 P_inf(m)"]
        B2["將所有無窮遠點連成一條無窮遠直線 l_inf"]
    end

    subgraph Projective["3. 有限射影平面 (P, L, I) 公理體系"]
        C1["公理 P1: 任意 2 點恰好共線於唯一 1 條直線"]
        C2["公理 P2: 任意 2 直線恰好相交於唯一 1 個點"]
        C3["公理 P3: 存在無三點共線的 4 個獨立點"]
    end

    subgraph Dobble["4. 映射至《Dobble (哆寶)》卡牌設計"]
        D1["點 P  <--->  圖案（符號）"]
        D2["直線 l  <--->  卡牌（圖案子集）"]
        D3["任意兩張卡牌必然相交於唯一一個共同圖案！"]
    end

    Affine --> Completion
    Completion --> Projective
    Projective --> Dobble
```

---

## 第三章：$n$ 階有限射影平面的計數定理與「法諾平面 $PG(2,2)$」

### 3.1 總卡牌數公式 $N = n^2 + n + 1$ 的嚴格推導

當射影平面的點集 $\mathcal{P}$ 和線集 $\mathcal{L}$ 為有限集合時，公理 P1–P3 賦予了它極其嚴格的數量規律：

> <strong>定理 3.1（有限射影平面計數定理）</strong>：
> 對任意有限射影平面 $(\mathcal{P}, \mathcal{L}, \mathcal{I})$，存在正整數 $n \ge 2$（稱為該射影平面的<strong>階 / Order</strong>），使得：
> 1. 每條直線恰好包含 <strong>$k = n + 1$ 個點</strong>（每張卡牌印有 $n+1$ 個圖案）。
> 2. 每個點恰好位於 <strong>$r = n + 1$ 條直線</strong>上（每個圖案出現在 $n+1$ 張卡牌上）。
> 3. 點的總數與直線的總數完全相等，均為：
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>【證明精要】</strong>：
首先，任取兩條直線 $\ell_1, \ell_2$，由公理 P3 可在兩直線外取一點 $O$。過 $O$ 作射線連接 $\ell_1$ 上的點 $X$ 與 $\ell_2$ 上的交點 $Y$，公理 P1 與 P2 保證映射 $X \mapsto Y$ 是雙射（一對一對應），故所有直線包含相同數量的點，記為 $k = n + 1$。由對偶原理，穿過每個點的直線數也等於 $r = n + 1$。
接著，固定平面上一個基準點 $P_0 \in \mathcal{P}$。平面上除 $P_0$ 以外的任何點 $Q$，都與 $P_0$ 確定唯一一條穿過 $P_0$ 的直線（公理 P1），且不同直線除 $P_0$ 外無其他交點（公理 P2）。穿過 $P_0$ 的直線共有 $n + 1$ 條，每條直線上除了 $P_0$ 自身外，還包含恰好 $n$ 個其他的點。因此，平面上點的總數為：

$$|\mathcal{P}| = \underbrace{1}_{\text{基準點 } P_0} + \underbrace{(n + 1)}_{\text{過 } P_0 \text{ 的直線數}} \times \underbrace{n}_{\text{每條線上除 } P_0 \text{ 外的點數}} = n^2 + n + 1$$

由對偶原理，直線的總數 $|\mathcal{L}|$ 同樣為 $n^2 + n + 1$。$\blacksquare$

若將每張卡有 $k = 8$ 個圖案的完整射影平面模型代入公式，可得階數 $n = k - 1 = 7$；該完整平面含有以下數量的卡牌與圖案：

$$N = 7^2 + 7 + 1 = 49 + 7 + 1 = 57 \text{ 張卡（57 種圖案）}$$

### 3.2 最小的有限幾何：法諾平面 $PG(2, 2)$（$n = 2$，7 張迷你版 Dobble）

#### 構造法 A：$\mathbb{F}_2^3$ 中的七個非零向量

當 $n = 2$ 時，我們得到世界上最小的有限射影平面——1892 年由義大利數學家<strong>吉諾·法諾（Gino Fano, 1871–1952）</strong>發現的<strong>法諾平面（Fano Plane, $PG(2, 2)$）</strong>。其中每張卡有 $k = 2 + 1 = 3$ 個圖案，共有 $N = 2^2 + 2 + 1 = 7$ 張卡和 7 個圖案。

透過二元體 $\mathbb{F}_2 = \{0,1\}$ 的 7 個非零三位向量構造 7 個點。三點 $\{u,v,w\}$ 共線（構成一張卡）若且唯若按位 XOR 和為零：$u \oplus v \oplus w=(0,0,0)$。

#### 構造法 B：循環差集 $\{1,2,4\} \pmod 7$

將 7 個圖案編號為 $\{0,1,2,3,4,5,6\} \pmod 7$，取 $\ell_0=\{1,2,4\}$。集合中任意兩數之差模 7 恰好遍歷所有非零剩餘類，因此將 $\ell_0$ 依次平移 $+i \pmod 7$（$i=0,\dots,6$），即可生成全部 7 張卡：

| 卡牌編號 | 循環平移 $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | 卡牌上的 3 個圖案 | 在經典法諾平面圖中的幾何形態 |
| :---: | :---: | :---: | :--- |
| <strong>卡牌 $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | 正三角形的外邊 1 |
| <strong>卡牌 $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | 正三角形的外邊 2 |
| <strong>卡牌 $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | 正三角形的外邊 3 |
| <strong>卡牌 $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | 頂點連向對邊中點的中線 1 |
| <strong>卡牌 $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | 頂點連向對邊中點的中線 2 |
| <strong>卡牌 $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | 頂點連向對邊中點的中線 3 |
| <strong>卡牌 $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>穿過三個邊中點的圓（第 7 條直線！）</strong> |

---

## 第四章：伽羅瓦體 $\mathbb{F}_q$ 上的齊次座標與 57 張《Dobble》的完整構造

### 4.1 伽羅瓦體 $\mathbb{F}_q$ 與質數冪定律

為了把座標構造推廣到任意階 $n = q$，我們需要一個包含 $q$ 個元素且能自由進行加、減、乘、除（非零元求逆）四則運算的代數系統——即<strong>有限體（伽羅瓦體 $\mathbb{F}_q$ 或 $GF(q)$）</strong>。抽象代數的基本定理指出：

> <strong>定理 4.1（伽羅瓦體存在定理）</strong>：
> 含 $q$ 個元素的有限體 $\mathbb{F}_q$ 存在，<strong>若且唯若 $q$ 是質數的正整數次冪（Prime Power）</strong>：
> $$q = p^r \quad （p \text{ 為質數}, \; r \in \{1, 2, 3, \dots\}）$$
> 當 $q = p$ 為質數時，$\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$（模 $p$ 剩餘類體）；當 $q = p^r$（$r \ge 2$，如 $q = 4, 8, 9$）時，$\mathbb{F}_q$ <strong>不是</strong>模 $q$ 整數環 $\mathbb{Z}/q\mathbb{Z}$，而是透過 $r$ 次不可約多項式構造的商體 $\mathbb{F}_p[x]/(f(x))$。而當 $q = 6, 10, 12, 14, 15, \dots$ 不是質數冪時，有限體 $\mathbb{F}_q$ <strong>絕對不存在</strong>！

### 4.2 齊次座標 $[x:y:z]$ 與 $PG(2,q)$ 的代數構造

給定有限體 $\mathbb{F}_q$，考慮三維向量空間 $\mathbb{F}_q^3$ 中去掉原點 $(0,0,0)$ 後的 $q^3 - 1$ 個非零向量。定義等價關係 $(x, y, z) \sim (\lambda x, \lambda y, \lambda z)$（$\lambda \in \mathbb{F}_q^\times$），每個等價類記為<strong>齊次座標 $[x : y : z]$</strong>，代表射影平面 $PG(2, q)$ 中的一個<strong>點</strong>。因為每個等價類包含 $q - 1$ 個非零向量，點的總數恰好為：

$$|\mathcal{P}| = \frac{q^3 - 1}{q - 1} = q^2 + q + 1$$

同樣，齊次線性方程 $ax + by + cz = 0$（$[a:b:c] \neq [0:0:0]$）的解集構成一條<strong>射影直線 $\ell_{[a:b:c]}$</strong>。任意兩個不同的射影點所代表的一維子空間張成唯一的二維子空間，因此兩點決定唯一一條直線。由格拉斯曼維數公式 $\dim(W_1 \cap W_2) = 2 + 2 - 3 = 1$，任意兩條不同直線（二維子空間）必相交於唯一一個點（一維子空間）；四點 $[1:0:0]$, $[0:1:0]$, $[0:0:1]$, $[1:1:1]$ 則說明非退化公理成立。

### 4.3 《Dobble》（$q=7$）的 57 個圖案與卡牌

#### 57 個圖案（點 $[x:y:z]$）

對於《Dobble》（$q = 7$，$\mathbb{F}_7 = \{0, 1, 2, 3, 4, 5, 6\} \pmod 7$），57 個圖案和 57 張卡牌可分為以下兩組：
- <strong>57 個圖案（點）</strong>：
  1. <strong>49 個普通網格點</strong>：$P_{x,y} = [x : y : 1]$，其中 $x, y \in \{0, \dots, 6\}$。
  2. <strong>8 個無窮遠點</strong>：代表 7 種斜率的 $I_m = [1 : m : 0]$（$m \in \{0, \dots, 6\}$），以及代表鉛直方向的 $I_\infty = [0 : 1 : 0]$。
#### 57 張卡牌（直線）


  1. <strong>49 張斜線與水平線卡 $L_{m,b}$</strong>：對應方程 $y \equiv mx + b \pmod 7$ 上的 7 個網格點，外加第 8 個圖案——無窮遠點 $I_m$。
  2. <strong>7 張鉛直線卡 $V_c$</strong>：對應方程 $x \equiv c \pmod 7$ 上的 7 個網格點，外加第 8 個圖案——無窮遠點 $I_\infty$。
  3. <strong>1 張無窮遠直線卡 $L_\infty$</strong>：由全部 8 個無窮遠點 $\{I_0, I_1, \dots, I_6, I_\infty\}$ 組成的「地平線卡」。

（或者根據 <strong>Singer 定理 (1938)</strong>，取模 57 的循環差集 $D = \{0, 1, 3, 13, 32, 36, 43, 52\} \pmod{57}$，依次加 $+1 \pmod{57}$ 即可一行程式碼生成全部 57 張 Dobble 卡牌！）

### 4.4 為什麼市售版《Dobble》有 55 張而不是 57 張？
僅憑這裡查閱的資料，無法確認市售產品採用 55 張卡的原因。從 57 條直線中任意刪去兩條，剩餘直線仍然兩兩恰好交於一點；但這不能證明商業產品就是這樣製作的。

---

## 第五章：組合設計、歐拉三十六軍官問題、Bruck-Ryser-Chowla 定理與 10 階、12 階前沿

### 5.1 均衡不完全區組設計（BIBD）與費雪不等式

設一般 BIBD 有 $v$ 個點與 $b$ 個區組，每區組含 $k$ 點，每點出現在 $r$ 個區組，每對點共同出現在 $\lambda$ 個區組。雙重計數得 $vr=bk$ 與 $r(k-1)=\lambda(v-1)$。關聯矩陣滿足 $MM^\top=(r-\lambda)I+\lambda J$，其行列式為 $(r-\lambda)^{v-1}rk>0$，故矩陣秩為 $v$。由於矩陣大小為 $v\times b$，得 $b\ge v$，即費雪不等式。有限射影平面在 $b=v$ 時達到等號。

在<strong>羅納德·費雪（Ronald Fisher）</strong>開創的組合設計理論中，有限射影平面等價於參數為 $\lambda = 1, k = n+1, v = b = n^2+n+1$ 的<strong>對稱均衡不完全區組設計（Symmetric BIBD）</strong>，也即<strong>史坦納系統 $S(2, n+1, n^2+n+1)$</strong>，它達到了<strong>費雪不等式（$b \ge v$）</strong>的等號極限。

### 5.2 正交拉丁方（MOLS）與歐拉三十六軍官問題

1938 年，數學家<strong>博斯（R. C. Bose）</strong>證明了一條連接射影幾何與拉丁方的核心等價定理：

> <strong>定理 5.1（射影平面與正交拉丁方 MOLS 等價定理）</strong>：
> $n$ 階有限射影平面存在，<strong>若且唯若存在 $n - 1$ 個 $n$ 階兩兩正交拉丁方（Mutually Orthogonal Latin Squares, MOLS）</strong>。

現在考察第一個非質數冪階數：<strong>$n = 6$（每張卡 $k = 7$ 個圖案，共 $N = 6^2 + 6 + 1 = 43$ 張卡）</strong>。
如果 6 階射影平面存在，就必須有 5 個兩兩正交的 $6 \times 6$ 拉丁方。歐拉的<strong>三十六軍官問題</strong>只要求找到兩個正交的 6 階拉丁方；法國數學家<strong>加斯頓·塔里（Gaston Tarry）</strong>於 1900 年證明這樣的兩個方陣也不存在。因此 6 階射影平面不存在。這不等於所有每張含 7 個圖案、共 43 張卡的集合都不可能存在。

### 5.3 Bruck-Ryser-Chowla 定理（1949）

1949 年，Richard Bruck、Herbert Ryser 與 Sarvadaman Chowla 利用關聯矩陣方程 $M M^\top = n I_N + J_N$ 上的有理二次型理論（Hasse-Minkowski 定理與拉格朗日四平方和定理），證明了震撼數學界的非存在性定理：

> <strong>定理 5.2（Bruck-Ryser-Chowla 定理, 1949）</strong>：
> 若 $n$ 階有限射影平面存在，且 $n \equiv 1 \text{ 或 } 2 \pmod 4$，則 $n$ 必須能表示為<strong>兩個整數的平方和</strong>：
> $$n = a^2 + b^2 \quad (a, b \in \mathbb{Z})$$

這一定理瞬間秒殺了無窮多個非質數冪階數：
- <strong>$n = 6$</strong>：$6 \equiv 2 \pmod 4$，但 $6$ 不能寫成兩個平方數之和（$6 \neq a^2 + b^2$），故<strong>不存在</strong>！
- <strong>$n = 14$</strong>：$14 \equiv 2 \pmod 4$，且 $14 = 2 \times 7 \neq a^2 + b^2$，故<strong>不存在</strong>！
- <strong>$n = 21, 22, 30, 33, \dots$</strong>：全部同理直接排除！

### 5.4 10 階射影平面的不存在性與 12 階未解問題

然而對於 <strong>$n = 10$</strong>，雖然 $10 \equiv 2 \pmod 4$，但恰好有：

$$10 = 1^2 + 3^2 = 1 + 9$$

因此 Bruck-Ryser-Chowla 條件本身無法排除該階數。Lam、Thiel 和 Swiercz 於 1989 年發表的搜尋得出 10 階射影平面不存在的結論。其電腦搜尋部分檢驗了相關二元碼中重量為 19 的配置；較早的重量已分別於 1973、1983 和 1986 年排除。2021 年的 SAT 研究提供了可由第三方檢查的證書，同時指出 1989 年搜尋與 2011 年獨立驗證的部分候選計數存在差異。作者也明確說明，整體論證並非完全形式化證明，因為部分基礎理論結果和腳本尚未經過形式化驗證。這項結論針對射影平面，並不表示任意 111 張卡的集合都不存在。

而 <strong>$n = 12$</strong> 滿足 $12 \equiv 0 \pmod 4$，因此 Bruck-Ryser-Chowla 的必要條件不適用。12 階射影平面是否存在仍是開放問題；這並不證明任意每張含 13 種圖案、共 157 張卡的集合都不可能。

```mermaid
flowchart TD
    Start["問題：是否存在 n 階有限射影平面？<br/>(每條直線有 k = n + 1 個點；點與直線各有 N = n^2 + n + 1 個)"]
    CheckPP{"階數 n 是否為質數冪？<br/>n = p^r (p 為質數, r >= 1)"}
    ConstructGF["【確定存在 (YES)】<br/>利用伽羅瓦體 F_q 上的齊次座標構造 PG(2, q)！<br/>例: n=2 (7張), n=3 (13張), n=4 (21張), n=5 (31張),<br/>n=7 (Dobble 57張), n=8 (73張), n=9 (91張)"]
    CheckBRC{"n mod 4 是否等於 1 或 2？"}
    CheckSumSq{"n 能否寫成兩個整數平方和？<br/>n = a^2 + b^2"}
    RejectBRC["【不存在該階射影平面】<br/>由 Bruck-Ryser-Chowla 排除。<br/>例如：n=6 (Tarry 也排除), n=14, 21, 22, 30..."]
    Case10{"是否 n = 10？<br/>(10 = 1^2 + 3^2)"}
    Reject10["【不存在該階射影平面】<br/>Lam、Thiel、Swiercz (1989)；SAT 可檢查證書於 2021 年發表，但整體論證並非完全形式化證明。<br/>不代表任意 111 張卡的集合都不存在。"]
    OpenProblem["【當代數學未解之謎 (OPEN)】<br/>質數冪猜想 (PPC) 的最前線！<br/>最小未解階數: n = 12 (13 圖案、157 張),<br/>以及 n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "是" --> ConstructGF
    CheckPP -- "否 (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "是 (n ≡ 1, 2 mod 4)" --> CheckSumSq
    CheckSumSq -- "否" --> RejectBRC
    CheckSumSq -- "是 (n = 10, 18, 26...)" --> Case10
    Case10 -- "是 (n = 10)" --> Reject10
    Case10 -- "否 (n = 18, 26...)" --> OpenProblem
    CheckBRC -- "否 (n ≡ 0, 3 mod 4: n = 12, 15...)" --> OpenProblem
```

### 5.5 $n=2$ 至 $n=14$ 階有限射影平面的已知狀況

| 階數 $n$ | 每條直線上的點數 $k = n+1$ | 點與直線數 $N = n^2+n+1$ | 射影平面是否存在？ | 數學結構與存在/不存在性證明依據 |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>存在（唯一）</strong> | 質數 $2$：最小射影平面<strong>「法諾平面 $PG(2, 2)$」</strong> |
| <strong>$n = 3$</strong> | $4$ | <strong>$13$</strong> | <strong>存在（唯一）</strong> | 質數 $3$：$\mathbb{F}_3$ 上的射影平面 $PG(2, 3)$ |
| <strong>$n = 4$</strong> | $5$ | <strong>$21$</strong> | <strong>存在（唯一）</strong> | 質數冪 $2^2$：擴體 $\mathbb{F}_4$ 上的 $PG(2, 4)$ |
| <strong>$n = 5$</strong> | $6$ | <strong>$31$</strong> | <strong>存在（唯一）</strong> | 質數 $5$：$\mathbb{F}_5$ 上的 $PG(2, 5)$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>不存在該階平面</strong> | $6 \equiv 2 \pmod 4$ 且 $6 \neq a^2+b^2$。<strong>歐拉 36 軍官問題 / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>存在（唯一）</strong> | 質數 $7$：$\mathbb{F}_7$ 上的 $PG(2, 7)$。<strong>市售《Dobble / 哆寶》（鐵盒內含 55 張）</strong> |
| <strong>$n = 8$</strong> | $9$ | <strong>$73$</strong> | <strong>存在（唯一）</strong> | 質數冪 $2^3$：擴體 $\mathbb{F}_8$ 上的 $PG(2, 8)$ |
| <strong>$n = 9$</strong> | $10$ | <strong>$91$</strong> | <strong>存在（共 4 種）</strong> | 質數冪 $3^2$：$PG(2, 9)$ 及 3 種非笛沙格平面（Hall 平面、對偶 Hall、Hughes 平面） |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>不存在該階平面</strong> | 滿足 $10 = 1^2+3^2$，仍由 Lam 等人 (1989) 排除；2021 年發表可由第三方檢查的 SAT 證書；整體論證並非完全形式化證明。 |
| <strong>$n = 11$</strong> | $12$ | <strong>$133$</strong> | <strong>存在</strong> | 質數 $11$：$\mathbb{F}_{11}$ 上的 $PG(2, 11)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>【未解之謎】</strong> | $12 \equiv 0 \pmod 4$ 不適用定理 5.2。<strong>目前最小的未解階數。</strong> |
| <strong>$n = 13$</strong> | $14$ | <strong>$183$</strong> | <strong>存在</strong> | 質數 $13$：$\mathbb{F}_{13}$ 上的 $PG(2, 13)$ |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>不存在（不可能）</strong> | $14 \equiv 2 \pmod 4$ 且 $14 \neq a^2+b^2$。由 <strong>Bruck-Ryser-Chowla 定理排除</strong> |

表中的不存在性結論針對完整射影平面，並不排除任意符合「每兩張卡恰有一個共同圖案」規則的卡牌集合。

## 結語：玩具鐵盒中的普遍數學

Dobble 的簡單規則連結了有限射影幾何與組合設計。7 階構造給出完整的 57 張卡牌，而市售鐵盒有 55 張；現有資料不足以證明產品是從完整平面中刪去兩條直線製成。計數公式、有限體構造與不存在性定理，展示了卡牌謎題如何引向深刻的數學問題。

## 參考文獻

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- C. W. H. Lam, L. Thiel, S. Swiercz, “The non-existence of finite projective planes of order 10”, *Canadian Journal of Mathematics* (1989), [DOI](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., “A SAT-Based Resolution of Lam’s Problem”, *AAAI* (2021), [論文](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf)及[證書](https://zenodo.org/records/4310317)。
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- University of Chicago, [有限射影平面講義](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).
- R. Lidl and H. Niederreiter, *Finite Fields*, Cambridge University Press.
- C. W. H. Lam, L. Thiel, and S. Swiercz, [search history and supporting material](https://www.cecm.sfu.ca/organics/papers/lam/paper/html/node2.html).
- [TheoremDB：12 階射影平面狀態](https://theoremdb.org/records/pp12-claim-open-status).

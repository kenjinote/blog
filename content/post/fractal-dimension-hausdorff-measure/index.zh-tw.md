---
title: "碎形維度與豪斯多夫測度：超越整數壁壘的小數維度與自我相似性的科學"
description: "曼德布洛特集合、海岸線悖論，以及介於一維與二維之間的分數維度。幾何學與測度論所揭示的自然秩序。"
slug: "fractal-dimension-hausdorff-measure"
date: "2026-10-03T05:00:00+09:00"
categories: ["mathematics", "physics"]
tags: ["fractal", "hausdorff-dimension", "mandelbrot", "measure-theory"]
image: "eyecatch.jpg"
---

## 前言：重新思考維度的概念

我們日常經驗中的空間，通常被認知為三維的歐幾里得空間。紙上的線是一維的，平面是二維的，而立體是三維的。這是自古希臘歐幾里得以來，數千年間作為人類空間認知基礎的堅定直覺。然而，當我們觀察自然界中複雜的形狀時，這種「整數維度」的典範便面臨了決定性的極限。雲朵不是球體，山脈不是圓錐，海岸線不是圓弧。樹木的分支、血管的網絡、閃電的軌跡等，自然界中可見的許多形態，都具有本質上不同於平滑歐幾里得幾何學對象的「粗糙度（roughness）」。

為了解決以數學來描述這種自然界複雜性的問題，「碎形幾何學（Fractal Geometry）」作為一種新語言誕生了。支撐其理論根基的，是源自實分析與測度論深淵的概念：「豪斯多夫測度（Hausdorff measure）」以及隨之而來的「豪斯多夫維度（Hausdorff dimension）」。本文將從直覺的幾何學到嚴謹的測度論，徹底解說碎形維度是如何被定義、計算，並應用於理解自然現象。

---

## 第一章：歐幾里得幾何學的極限與「自然的粗糙度」

### 本華·曼德布洛特的提問『英國的海岸線有多長？』

有一個象徵著碎形幾何學開端的著名問題。「英國的海岸線有多長？（How Long Is the Coast of Britain?）」這是本華·曼德布洛特（Benoit Mandelbrot）於1967年發表在科學期刊《Science》上的論文標題。

乍看之下，這個問題似乎只是個測量問題。但其中卻潛藏著深刻的悖論。假設為了測量海岸線的長度，我們使用一把固定長度的尺（例如長度 $\eta = 100 \text{ km}$）來近似海岸線。如果將尺的長度變小（$\eta = 10 \text{ km}, 1 \text{ km}, 1 \text{ m}, \dots$），測量出的總長度會如何變化呢？如果是平滑的曲線（如圓或拋物線等），隨著尺變小，長度會收斂到一個固定的有限值。這是古典曲線長度（弧長）的定義。

真實海岸線能測量到多細，取決於地圖解析度與所描述的地形。縮短測量尺可能納入更小的海灣和起伏，使測量值增加。不過，經驗關係只在有限的尺度範圍內獲得支持。

### 理查森效應

這種尺度依賴性來自氣象學家路易斯·弗萊·理查森的實證測量。他以不同尺度測量國界與海岸線；曼德博在1967年的論文中討論這些結果。該文參考文獻列出理查森於1961年刊載在《General Systems Yearbook》第6卷的相關研究。

$$ L(\eta) \propto \eta^{1-D} $$

在這項經驗冪律中，$D$ 是依據測量資料估計的指數。曼德博在適當的尺度範圍內將它解讀為碎形維度；這不表示所有尺度都適用同一個固定維度。

在平滑曲線模型中，$D=1$，長度不隨尺度改變。曼德博根據理查森的資料估計英國西岸的 $D \approx 1.25$。若在數學上將模型延伸至 $\eta \to 0$，當 $D>1$ 時長度會發散；但經驗規律並未測量驗證至此極限。真實海岸受地形與材料性質影響，存在特徵尺度上下限。因此，報告測量結果時應註明所用的尺度、地圖與海岸線定義。

---

## 第二章：自我相似性與相似維度

碎形（fractal）一詞源自拉丁語「fractus（破碎的、斷裂的）」，由曼德布洛特創造。碎形最基本的特徵之一就是「自我相似性（self-similarity）」。這指的是將整體放大後，其中包含了與整體相同結構的性質。

利用這種自我相似性，可以導出「相似維度（Similarity Dimension）」這種直覺的維度定義。

### 相似維度 $D$ 的直覺推導

讓我們思考一下平滑歐幾里得圖形的性質。
- 將一維的線段縮小為 $1/r$ 的尺度時，要構成原本的線段，需要 $r^1$ 個縮小的線段。
- 將二維的正方形各邊縮小為 $1/r$ 時，要構成原本的正方形，需要 $r^2$ 個小正方形。
- 將三維的立方體各邊縮小為 $1/r$ 時，要構成原本的立方體，需要 $r^3$ 個小立方體。

一般來說，當 $d$ 維空間中的圖形縮小為 $1/r$ 時，重建原圖形所需複製的數量 $N$ 滿足以下關係：
$$ N = r^d $$
將此方程式兩邊取對數，
$$ \log N = d \log r $$
解出維度 $d$，可得以下定義：

$$ d = \frac{\log N}{\log r} $$

將此定義擴展至不具備整數維度的自我相似圖形，就是「相似維度」。

$$ D_s = \frac{\log N}{\log(1/r)} $$

對於由相似變換生成的自我相似集合，若滿足開集條件，其相似維度就等於豪斯多夫維度。

這裡的 $r$ 是縮小率（$0 < r < 1$），$N$ 是使用該縮小圖形來完全覆蓋原圖形所需的數量。（當 $r$ 作為縮小率時，分母會是 $\log(1/r)$。在前面的例子中 $r$ 是倍率，因此請注意符號的定義）。

### 康托爾集合（Cantor Set）

由格奧爾格·康托爾（Georg Cantor）於1883年引入的這集合，是測度論中最重要的反例之一。
其建構方法如下：
1. 從區間 $[0, 1]$ 開始（步驟0）。
2. 移除中間的 1/3，即 $(1/3, 2/3)$（步驟1：區間變為 $[0, 1/3] \cup [2/3, 1]$）。
3. 移除剩下每個區間中間的 1/3。
4. 無限重複此過程。

作為極限得到的集合（康托爾三分集），具有自我相似性。它是由 $2$ 個縮小為整體 $1/3$ 的部分所構成。
因此，相似維度為
$$ D = \frac{\log 2}{\log 3} \approx 0.6309 $$
這是一個大於0維（點）且小於1維（線）的集合。令人驚訝的是，這個集合的勒貝格測度（長度）為 $0$，卻包含了不可數無限個點。

### 科赫曲線（Koch Curve）

這是由海里格·馮·科赫（Helge von Koch）於1904年提出，連續但在任何地方皆不可微的曲線。
1. 將線段三等分。
2. 將中間的區間替換為以該區間為底邊的正三角形的兩邊。
3. 對所有的線段重複此過程。

進行一次操作，線段長度會變成 $4/3$ 倍。無限重複後，長度會是 $(4/3)^\infty \to \infty$（無限長）。另一方面，由其圍成的面積（科赫雪花）則是有限的。這條具有零面積與無限長度的曲線，其相似維度是由 $N = 4$ 個縮小率為 $r = 1/3$ 的複製體所構成，因此
$$ D = \frac{\log 4}{\log 3} \approx 1.2618 $$

### 謝爾賓斯基墊片（Sierpinski Gasket）

這是藉由從正三角形中不斷挖去中心倒三角形的操作所得到的圖形。
因為聚集了 $N = 3$ 個縮小率 $r = 1/2$ 的複製體，所以相似維度為
$$ D = \frac{\log 3}{\log 2} \approx 1.5849 $$
面積（二維勒貝格測度）為0，但一維長度卻是無限大。

---

## 第三章：豪斯多夫外測度與豪斯多夫維度的嚴謹定義

相似維度直覺且易於計算，但只適用於嚴格自我相似的圖形。費利克斯·豪斯多夫於1918年建立了以測度論為基礎的更一般維度架構。豪斯多夫維度並非由曼德博提出；他在1967年的論文等作品協助推廣碎形概念與理查森的尺度關係。

1918年，費利克斯·豪斯多夫（Felix Hausdorff）擴展了卡拉西奧多里（Carathéodory）的測度論方法，為任意非負實數 $d$ 定義了 $d$-維外測度。

### $\delta$-覆蓋（$\delta$-cover）

考慮 $\mathbb{R}^n$ 的子集 $E$。對於任意 $\delta > 0$，若 $E$ 的子集族 $\{U_i\}_{i=1}^\infty$ 滿足
$$ E \subset \bigcup_{i=1}^\infty U_i \quad \text{且} \quad \operatorname{diam}(U_i) \leq \delta $$
則稱之為 $E$ 的 **$\delta$-覆蓋**。在此，$\operatorname{diam}(U_i)$ 是 $U_i$ 的直徑（上確界距離）$\sup_{x,y \in U_i} \|x - y\|$。

### 豪斯多夫外測度 $\mathcal{H}^d(E)$

固定一個非負實數 $d \geq 0$。對於 $E$ 的任意 $\delta$-覆蓋 $\{U_i\}$，考慮其各自直徑的 $d$ 次方之和，並取其下確界。

$$ \mathcal{H}_\delta^d(E) = \inf \left\{ \sum_{i=1}^\infty (\operatorname{diam} U_i)^d \mathrel{\Big|} \{U_i\} \text{ 是 } E \text{ 的 } \delta\text{-覆蓋} \right\} $$

隨著 $\delta$ 變小，允許的覆蓋族會縮小。因此，$\mathcal{H}_\delta^d(E)$ 不會減小，且 $\delta \to 0$ 時極限存在（包括 $\infty$）。

$$ \mathcal{H}^d(E) = \lim_{\delta \to 0} \mathcal{H}_\delta^d(E) = \sup_{\delta > 0} \mathcal{H}_\delta^d(E) $$

這個 $\mathcal{H}^d(E)$ 被稱為 **$d$ 維的豪斯多夫測度**。對於豪斯多夫外測度，每個波萊爾集合都滿足卡拉西奧多里可測性。因此，將外測度限制在波萊爾 σ-代數上，就得到一個可數可加的測度。

在整數維度 $d = n$ 的情況下，$\mathcal{H}^n(E)$ 與一般的 $n$ 維勒貝格測度只有常數倍的差異（若調整正規化常數則會完全一致）。

### 作為跳躍臨界值的豪斯多夫維度 $\dim_H(E)$

豪斯多夫測度最重要的性質，在於改變 $d$ 值時 $\mathcal{H}^d(E)$ 的行為表現。
假設對於某個 $d$，$\mathcal{H}^d(E) < \infty$。此時，對於任意 $s > d$，
$$ \sum (\operatorname{diam} U_i)^s = \sum (\operatorname{diam} U_i)^{s-d} (\operatorname{diam} U_i)^d \leq \delta^{s-d} \sum (\operatorname{diam} U_i)^d $$
當 $\delta \to 0$ 時，$\delta^{s-d} \to 0$，因此 $\mathcal{H}^s(E) = 0$。
反過來說，若 $\mathcal{H}^s(E) > 0$，則對於任意 $d < s$，$\mathcal{H}^d(E) = \infty$。

當 $d < \dim_H(E)$ 時，$\mathcal{H}^d(E)=\infty$；當 $d > \dim_H(E)$ 時，$\mathcal{H}^d(E)=0$。在臨界值 $d=\dim_H(E)$ 處，測度取決於集合本身，可能為零、有限正值或無限大。

$$ \dim_H(E) = \inf \{ d \geq 0 \mid \mathcal{H}^d(E) = 0 \} = \sup \{ d \geq 0 \mid \mathcal{H}^d(E) = \infty \} $$

這個定義有著令人驚嘆的優雅：即使目標集合 $E$ 不具備自我相似性，甚至是任何病態的集合，都能為所有度量空間的子集嚴格且唯一地確定其維度。康托爾集合和科赫曲線的豪斯多夫維度，與前述的相似維度完全一致。

---

## 第四章：計盒維度（容量維度）、資訊維度與堆積維度

由於定義需要對所有允許的覆蓋取下確界，再進一步求極限，因此直接對一般集合進行數值計算可能很困難。應用數學與物理學中常使用較容易從資料估算的量，例如計盒維度。

### 計盒維度（容量維度, Box-counting Dimension）

將空間劃分為邊長為 $\varepsilon$ 的網格盒，並令 $N(\varepsilon)$ 表示與集合 $E$ 相交的盒子數量。

此處採用有界集合 $E$ 的標準計盒維度定義。
下盒維度與上盒維度分別以相應的下極限與上極限定義：

$$ \underline{\dim}_B(E) = \liminf_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon}, \qquad \overline{\dim}_B(E) = \limsup_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon} $$

兩種極限相等時，其共同值稱為計盒維度；若不相等，則應區分下盒維度與上盒維度。

這個定義極具實用性，也是在影像分析等領域估算碎形維度演算法（覆蓋法）的基礎。不過，它也有數學上的缺點。例如，有理數集合 $\mathbb{Q} \cap [0,1]$ 的計盒維度是 $1$，但因為是可數集合，其豪斯多夫維度為 $0$。一般而言，$\dim_H(E) \leq \underline{\dim}_B(E) \leq \overline{\dim}_B(E)$ 必定成立。

### 資訊維度（Information Dimension）與廣義維度

當碎形集合具有不均勻分布時，單純計算盒子數量是不夠的。假設每個盒子 $i$ 所包含的測度（機率）為 $P_i$，利用夏農熵（Shannon entropy） $I(\varepsilon) = - \sum P_i \log P_i$ ，可以定義資訊維度 $D_1$。

$$ D_1 = \lim_{\varepsilon \to 0} \frac{\sum P_i \log P_i}{\log \varepsilon} $$

當此極限存在時，定義資訊維度 $D_1$；否則應區分下資訊維度與上資訊維度。

此外，在基於阿爾弗雷德·雷尼（Alfréd Rényi）廣義熵的「多重碎形（Multifractal）」理論中，進一步發展出了廣義維度（Rényi維度） $D_q$ 的概念。

### 堆積維度（Packing Dimension）

Tricot與Taylor於1982年引入了堆積維度，作為豪斯多夫維度的對應概念。其形式化構造先對中心位於 $E$ 內、彼此不相交的小球計算堆積和，再透過覆蓋進行外正則化以得到堆積測度。「在集合內裝球」只是此構造的直觀說法。
對任意集合，都有 $\dim_H(E) \leq \dim_P(E) \leq \overline{\dim}_B(E)$。

---

## 第五章：曼德布洛特集合與朱利亞集合的複動力系統

談論碎形幾何學時，絕對無法避開複動力系統（Complex Dynamics）的世界。特別是由複平面上極為簡單的二次映射所產生的「曼德布洛特集合（Mandelbrot set）」，被認為是數學史上最複雜美麗的圖形之一。

### 複二次映射 $z_{n+1} = z_n^2 + c$

考慮以複數 $c \in \mathbb{C}$ 為參數的動力系統。從初始值 $z_0 = 0$ 出發，用以下的遞迴方程式產生數列 $\{z_n\}$。

$$ z_{n+1} = z_n^2 + c $$

當 $n \to \infty$ 時，不會使數列發散而保持有界的參數 $c$ 之集合，我們稱之為 **曼德布洛特集合 $\mathcal{M}$**。

$$ \mathcal{M} = \left\{ c \in \mathbb{C} \mathrel{\Big|} \sup_{n} |z_n| < \infty, \text{ 其中 } z_0 = 0 \right\} $$

固定 $c$ 時，所有軌跡保持有界的初始值構成填滿朱利亞集合 $K_c$，其邊界 $J_c=\partial K_c$ 稱為朱利亞集合。在此二次映射族中，$c \in \mathcal{M}$ 若且唯若 $K_c$ 連通。因此，曼德布洛特集合是刻畫填滿朱利亞集合連通性的參數空間。

### 宍倉光廣定理：曼德博集合邊界的維度

曼德博集合的邊界結構複雜。在適當區域放大後，可以看到類似該集合的小副本；但並非邊界上的每個點、每種尺度都會重複相同圖樣，因此不能說處處都具有精確的自我相似性。

這條邊界線的「複雜度」在數學上究竟有多高呢？1998年，日本數學家宍倉光廣（Mitsuhiro Shishikura）證明了複動力系統中具有紀念碑意義的定理。

**定理（Shishikura, 1998）**
曼德布洛特集合邊界 $\partial \mathcal{M}$ 的豪斯多夫維度，精確地等於 $2$。
$$ \dim_H(\partial \mathcal{M}) = 2 $$

Shishikura 定理指出，曼德博集合邊界的豪斯多夫維度為 $2$，與平面的維度相同。這顯示其幾何結構十分複雜，但不代表邊界具有正面積或填滿整個平面。其二維勒貝格測度（面積）是否為正，仍是未解問題。

---

## 第六章：物理學與自然界中的碎形

碎形幾何與豪斯多夫維度被用於物理學、生物學、宇宙學等領域，以描述複雜形態及其尺度依賴性。自然界的許多結構都可以在一定範圍內以碎形模型近似。

### 亂流（Turbulence）與流體力學

亂流中的渦旋與能量傳遞涉及多種尺度。理查森–柯爾莫哥洛夫級聯是描述此行為的模型之一。並非所有亂流都是精確碎形，不過部分流動或耗散結構會在有限尺度範圍內以碎形方式研究。這類分析用於描述流動結構，並不等於解出納維–斯托克斯方程。

### 布朗運動軌跡 $D=2$

布朗運動（維納過程）描述粒子在液體或氣體中的不規則運動。標準布朗運動的樣本路徑幾乎必然處處連續且處處不可微。
$$ \dim_H(\text{Brownian path}) = 2 \quad \text{almost surely} $$
豪斯多夫維度為2，表示軌跡的維度達到其所在平面的維度。這不代表軌跡具有正面積。

在較小尺度上，星系聚集成星系團與絲狀結構，其分布可能呈現碎形狀的尺度依賴性。一些星系巡天也發現，在較大尺度上分布會朝均勻性過渡；部分分析估計約為70–100 $h^{-1}$ Mpc。過渡尺度取決於樣本與方法，因此將整個宇宙概括為單一的 $D \approx 1.2$–$2.0$ 碎形並不恰當。

### 肺泡與血管網的最佳傳輸網絡

氣道與血管等部分生物分支結構，可在有限範圍內以碎形尺度律近似。自我相似性只在有限的分支代數與長度範圍內成立，器官大小及組織結構會限制適用範圍。
分支結構有助於在有限空間內進行物質交換與運輸。真實肺部的表面積有限；這不表示自然選擇選中了一個理想數學碎形，或形成了無限表面積。

## 結論：謹慎描述維度

實數維度是描述某些集合幾何形態的有用工具。康托爾集與科赫曲線等例子說明，維度可以超出歐幾里得直覺。在自然科學應用中，碎形維度是依賴模型與測量範圍的描述。

豪斯多夫維度可以量化集合的幾何結構與粗糙程度。將它用於海岸線、樹木或亂流時，應說明測量對象、定義方式與觀測尺度。

## 參考資料

- [Benoit B. Mandelbrot, “How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension,” *Science* 156 (1967), 636–638](https://doi.org/10.1126/science.156.3775.636)
- [Mitsuhiro Shishikura, “The Hausdorff Dimension of the Boundary of the Mandelbrot Set and Julia Sets,” *Annals of Mathematics* 147 (1998)](https://arxiv.org/abs/math/9201282)
- [The WiggleZ Dark Energy Survey: the transition to large-scale cosmic homogeneity, *MNRAS* 425 (2012)](https://academic.oup.com/mnras/article/425/1/116/996621)
- [T. R. Nelson, B. J. West, and A. L. Goldberger, “The fractal lung: universal and species-related scaling patterns,” *Experientia* 46, no. 3 (1990), 251–254](https://pubmed.ncbi.nlm.nih.gov/2311717/)
- [Wolfram MathWorld: Coastline Paradox](https://mathworld.wolfram.com/CoastlineParadox.html)
- [Kenneth Falconer, “A Selective Survey of Projections,” section “Packing measure and dimension”](https://people.maths.bris.ac.uk/~matmj/falconer.pdf)
- [John E. Hutchinson, “Fractals and Self-Similarity,” *Indiana University Mathematics Journal* 30 (1981), 713–747](https://doi.org/10.1512/iumj.1981.30.30055)
- [H. G. E. Hentschel and I. Procaccia, “The infinite number of generalized dimensions of fractals and strange attractors,” *Physica D* 8 (1983), 435–444](https://doi.org/10.1016/0167-2789(83)90235-X)

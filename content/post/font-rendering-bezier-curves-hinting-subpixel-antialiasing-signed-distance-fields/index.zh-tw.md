---
title: "為什麼極小的文字依然清晰銳利：字體渲染、貝茲曲線、微調虛擬機與次像素抗鋸齒的數學原理"
description: "介紹小字級文字算繪中的貝茲輪廓、光柵化、可選 TrueType 微調、LCD 次像素濾波、色彩合成，以及 SDF／MSDF 與 GPU 方法的特性和限制。"
slug: "font-rendering-bezier-curves-hinting-subpixel-antialiasing-signed-distance-fields"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "電腦科學"
tags:
  - "Computer Graphics"
  - "Typography"
  - "Computational Geometry"
  - "Signal Processing"
  - "Computer Science"
math: true
draft: false
---

小字級文字中的細筆畫會因相對於像素網格的位置不同而呈現不同覆蓋率，也可能消失或黏連。算繪器會依字型和顯示裝置，組合輪廓處理、可選的微調（hinting）與反鋸齒，在可讀性和形狀忠實度之間取得平衡。字級並不代表每個字形都占據相同大小的正方形邊界框。

字型算繪無法消除取樣限制。本文介紹幾何、光柵化與 GPU 算繪的若干方法；實際流程取決於字型、算繪器、設定和顯示裝置。



---

## 1. 從點陣字體的桎梏到解析度無關的輪廓字體

電腦早期（如日本PC-9801的 $16 \times 16$ 漢字ROM、早期Macintosh系統字體以及X11的BDF格式）普遍採用<strong>點陣字體（Bitmap Font）</strong>，即將每個字形（Glyph）直接儲存為二維二值矩陣 $M \in \{0, 1\}^{H \times W}$。雖然人工逐像素雕刻的點陣在特定字級下極為銳利，但它具有致命的<strong>解析度依賴性（Resolution Dependence）</strong>：一旦進行非整數倍縮放或旋轉，就會產生嚴重的鋸齒或模糊；為 $72\,\text{DPI}$ 螢幕設計的點陣無法用於 $300\,\text{DPI}$ 雷射印表機或 $2400\,\text{DPI}$ 商業照排機。

向量輪廓字型使用數學曲線描述字形。<strong>PostScript Type 1</strong>（1984）由 Adobe 的 <strong>John Warnock</strong> 和 <strong>Chuck Geschke</strong>推出，採用三次貝茲曲線。Apple 與 Microsoft 於 1991 年推出 <strong>TrueType</strong>，其 `glyf` 輪廓採用二次曲線，並可包含可選的微調指令；相容的光柵化器可用堆疊式虛擬機執行這些指令。OpenType 支援 TrueType（`glyf`）和 CFF（`CFF`／`CFF2`）輪廓。

```mermaid
flowchart TD
    A["OpenType 字型檔案<br/>(.ttf 或 .otf)"] --> B["① 文字塑形<br/>Unicode → 字形 ID<br/>與排版位置"]
    B --> C["② 提取並縮放輪廓<br/>EM 座標 → 像素格線"]
    C --> D["③ 可選微調<br/>取決於字型與算繪器"]
    D --> E["④ 曲線光柵化<br/>曲線近似與填充規則"]
    E --> F["⑤ 像素覆蓋率<br/>灰階或可選 LCD"]
    F --> G["⑥ 色彩合成與輸出<br/>取決於色彩管理"]
```

---

## 2. 輪廓字體的計算幾何學：伯恩斯坦基底多項式與貝茲曲線

### 伯恩斯坦基底多項式的常見性質

為什麼字體輪廓不使用普通的冪基底多項式 $y = a_3 x^3 + a_2 x^2 + a_1 x + a_0$？因為顯式函數 $y(x)$ 無法表示垂直切線（斜率 $\infty$），在旋轉變換下數值極不穩定，且係數毫無幾何直觀性。法國汽車工程師 <strong>Paul de Casteljau</strong>（雪鐵龍，1959）與 <strong>Pierre Bézier</strong>（雷諾，1962）引入了以<strong>伯恩斯坦基底多項式（Bernstein Basis Polynomials）</strong>為基礎的參數曲線。給定 $n+1$ 個控制點 $\mathbf{P}_0, \mathbf{P}_1, \dots, \mathbf{P}_n \in \mathbb{R}^2$，$n$ 次貝茲曲線定義為：

$$\mathbf{B}_n(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i, \qquad B_{i,n}(t) = \binom{n}{i} (1 - t)^{n - i} t^i, \qquad t \in [0, 1]$$

伯恩斯坦基底函數具有多項常用數學性質，以下列出四項：

1. <strong>非負性與單位分解（Partition of Unity）帶來的凸包性（Convex Hull Property）</strong>：
   在 $t \in [0, 1]$ 上恆有 $B_{i,n}(t) \ge 0$，且由二項式定理可知權重之和恆等於 $1$：
   $$\sum_{i=0}^{n} B_{i,n}(t) = \sum_{i=0}^{n} \binom{n}{i} (1 - t)^{n - i} t^i = \bigl((1 - t) + t\bigr)^n = 1$$
   這表示曲線上的任意一點都是控制點的<strong>凸組合（Convex Combination）</strong>，整條曲線位於控制點構成的<strong>凸包（Convex Hull）</strong>內。控制點的界限可用來排除某些曲線；檢查成本取決於曲線次數和實作方式。
2. <strong>仿射不變性（Affine Invariance）</strong>：
   對整條曲線進行任意旋轉、縮放、斜切或平移變換 $\Phi(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$，完全等價於先對寥寥幾個控制點執行變換 $\Phi(\mathbf{P}_i)$，再求值貝茲曲線：$\Phi(\mathbf{B}_n(t)) = \sum B_{i,n}(t)\,\Phi(\mathbf{P}_i)$。
3. <strong>端點插值與切線方向控制</strong>：
   $\mathbf{B}_n(0) = \mathbf{P}_0$，$\mathbf{B}_n(1) = \mathbf{P}_n$，且端點導數為 $\mathbf{B}_n'(0) = n(\mathbf{P}_1 - \mathbf{P}_0)$ 與 $\mathbf{B}_n'(1) = n(\mathbf{P}_n - \mathbf{P}_{n-1})$。連接點與兩側控制點共線可形成相同切線方向（$G^1$）；要達到參數連續（$C^1$），還需兩側導數向量相等。
4. <strong>變差縮減性（Variation Diminishing Property）</strong>：
   任何直線（如掃描線 $y = y_s$）與貝茲曲線的交點個數，絕不會超過該直線與控制多邊形的交點個數，保證曲線不會產生多餘的寄生振盪。

---

### 二次貝茲曲線（TrueType） vs. 三次貝茲曲線（OpenType CFF）

- <strong>二次貝茲曲線（$n=2$，TrueType `glyf` 表）</strong>：
  $$\mathbf{B}_2(t) = (1-t)^2 \mathbf{P}_0 + 2(1-t)t \mathbf{P}_1 + t^2 \mathbf{P}_2 = (\mathbf{P}_0 - 2\mathbf{P}_1 + \mathbf{P}_2)t^2 + 2(\mathbf{P}_1 - \mathbf{P}_0)t + \mathbf{P}_0$$
在 TrueType `glyf` 格式中，連續兩個曲線外控制點的中點會視為隱式曲線上點，因此無須另外儲存其座標。實際節省的檔案大小取決於字形輪廓和編碼方式。

- <strong>三次貝茲曲線（$n=3$，PostScript / OpenType `CFF` 表）</strong>：
  $$\mathbf{B}_3(t) = (1-t)^3 \mathbf{P}_0 + 3(1-t)^2 t \mathbf{P}_1 + 3(1-t)t^2 \mathbf{P}_2 + t^3 \mathbf{P}_3$$
  二次曲線的二階導數 $\mathbf{B}_2''(t) = 2(\mathbf{P}_0 - 2\mathbf{P}_1 + \mathbf{P}_2)$ 是常數向量（拋物線弧），其有向曲率 $\kappa(t) = (\mathbf{B}' \times \mathbf{B}'') / \|\mathbf{B}'\|^3$ 的分子符號永遠不變，因此<strong>單段二次曲線絕不可能包含反曲點（Inflection Point，如字母 `S` 的脊線）</strong>，且固定兩端切線方向後曲率半徑毫無調節自由度。而三次曲線的二階導數是 $t$ 的線性函數，不僅能用單段曲線優雅地描繪 `S` 形反曲點，還能獨立調節兩端控制桿長度以實現 $G^2$ 曲率連續。

| 對比維度 | 二次貝茲曲線 ($n=2$, TrueType `glyf`) | 三次貝茲曲線 ($n=3$, OpenType `CFF`/`CFF2`) |
| :--- | :--- | :--- |
| <strong>參數方程 $\mathbf{B}(t)$</strong> | $(1-t)^2\mathbf{P}_0 + 2(1-t)t\mathbf{P}_1 + t^2\mathbf{P}_2$ | $(1-t)^3\mathbf{P}_0 + 3(1-t)^2t\mathbf{P}_1 + 3(1-t)t^2\mathbf{P}_2 + t^3\mathbf{P}_3$ |
| <strong>單段曲線內的反曲點數量</strong> | $0$（曲率符號恆定，無法單獨表示 `S` 形） | 最多 $2$ 個（單段即可表示 `S` 形反曲點與環） |
| <strong>固定端點切線後的自由度</strong> | $0$（控制點 $\mathbf{P}_1$ 被鎖定在兩切線交點） | $2$（可透過兩端控制桿長度獨立調節 $G^2$ 曲率） |
| <strong>二進位壓縮機制</strong> | 連續離軌點自動插值隱式中點 $\mathbf{M} = \frac{1}{2}(\mathbf{P}_1+\mathbf{P}_2)$ | 基於堆疊的 CharString 子常式與差分編碼 |

### 德卡斯特里奧（De Casteljau）細分演算法與王氏平坦化公式

光柵化器透過<strong>德卡斯特里奧遞迴線性插值</strong>同時完成求值與曲線二分：

$$\mathbf{P}_i^{(r)}(t) = (1 - t)\,\mathbf{P}_i^{(r-1)}(t) + t\,\mathbf{P}_{i+1}^{(r-1)}(t) \qquad (r = 1, \dots, n;\; i = 0, \dots, n - r)$$

在中點 $t=\frac{1}{2}$ 分割時，每一步插值都是取平均。整數座標實作可用加法和右移，但座標和為奇數時必須規定捨入方式。王氏公式是依據幾何誤差容限估算分段數的一種方法：

$$N = \left\lceil \sqrt{ \frac{n(n-1)}{8\tau} \max_{0 \le i \le n-2} \|\mathbf{P}_{i+2} - 2\mathbf{P}_{i+1} + \mathbf{P}_i\| } \right\rceil$$

---

## 3. 掃描線光柵化：填充規則與像素覆蓋率

### 奇偶規則與非零環繞數規則

<strong>奇偶規則（Even-Odd）</strong>依交點數的奇偶判定內部。重疊輪廓圍成的區域可能因此被判定為外部；是否會出現可見空隙，取決於形狀的建構方式和採用的填充規則。<strong>非零環繞數規則</strong>則累加帶方向的交點，並填充環繞數不為零的位置。

$$w(P)=\frac{1}{2\pi}\oint_{\partial\Gamma}d\theta, \qquad w(P)=\sum_{\text{crossings}}\operatorname{sgn}(\Delta y), \qquad \text{填充條件：}w(P)\ne0$$

方向相同的重疊輪廓會累加其貢獻。輪廓方向和結果取決於字型格式與設計；這條規則本身不決定可變字型的具體行為。

### 近似輪廓的面積與像素覆蓋率

部分光柵化器會累加已近似輪廓的有向面積貢獻，再用前綴和重建掃描列數值。對於位於一個像素欄內的線段，若其有向垂直跨度為 $\Delta y$、正規化水平中點為 $\bar{x}$，面積貢獻可寫為：

$$\text{delta\_area}[i] \mathrel{+}= (1-\bar{x})\Delta y, \qquad \text{delta\_cover}[i+1] \mathrel{+}= \Delta y$$

此面積針對線段近似的幾何。貝茲曲線的平坦化誤差與數值捨入仍然存在，像素覆蓋率的轉換也因實作而異，因此不能據此聲稱原始曲線面積完全精確或灰階數固定為 256。

## 4. 可選的 TrueType 微調與虛擬機

未微調的細筆畫會因落在像素網格中的相位不同而呈現不同覆蓋率。簡化來說，寬 $0.8$ 像素的筆畫可能幾乎落在一欄內，也可能跨越像素邊界而分布到兩欄。實際數值取決於字型和光柵化器。

相容的 TrueType 光柵化器可在堆疊式虛擬機中執行微調指令。`fpgm`、`prep` 等字型層級程式和 `glyf` 中的字形指令都是可選的；並非每個 TrueType 字型都含有微調位元組碼。指令行為與數值格式會依虛擬機狀態和算繪器支援而異。

不同作業系統和函式庫會以不同方式組合微調、灰階反鋸齒、次像素定位和 LCD 濾波；行為也會隨版本、字型、設定和螢幕改變。作業系統名稱不能代表固定的算繪流程。

## 5. LCD 次像素處理與色彩合成

部分 LCD 面板具有規則的 RGB 條紋排列。在相容螢幕上，次像素算繪可更細緻地定位字形邊緣，但不會讓整個螢幕的水平解析度變成三倍。面板排列、濾波和觀看條件都會影響結果。

未濾波的次像素覆蓋率可能產生彩色邊緣。LCD 濾波器是各實作的取捨，並沒有適用於所有 ClearType 算繪器的單一核心。FreeType 提供可設定的濾波器；其預設 `FT_LCD_FILTER_DEFAULT` 的五抽頭係數為 $\frac{1}{256}[8,77,86,77,8]$。

色彩合成需考量色彩空間和輸出流程。sRGB 傳遞函數是分段定義的，$\gamma\approx2.2$ 冪次式只是近似。若在線性光空間合成，先將顏色解碼為線性值、套用覆蓋率，再編碼至輸出色彩空間：

$$C_{\mathrm{out},c}=T_{\mathrm{sRGB}}\!\left(\alpha_c T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{fg},c})+(1-\alpha_c)T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{bg},c})\right), \quad c\in\{R,G,B\}$$

以黑白和覆蓋率 $0.5$ 為例，直接平均 sRGB 編碼值會得到 $0.5$；在線性光中平均後再編碼為 sRGB 則約為 $0.735$。實際採用的流程取決於算繪器；文字的視覺粗細不能只用單一伽瑪效應解釋。

## 6. GPU 時代的字體渲染：SDF、MSDF 與直接貝茲著色器（`Slug`）

```mermaid
flowchart TD
    subgraph CPU["CPU 光柵化管線 (FreeType / DirectWrite)"]
        C1["輪廓和可選微調"] --> C2["光柵化與覆蓋率估算；方法依實作而異"]
        C2 --> C3["字形位圖或快取<br/>字級改變時可能需要重新光柵化"]
    end
    subgraph MSDF["GPU 多通道距離場 (Valve SDF / Chlumský MSDF)"]
        S1["離線烘焙有向距離場紋理"] --> S2["MSDF: 將輪廓邊按 RGB 三通道著色以保留角點半平面"]
S2 --> S3["d = median(r, g, b) 並平滑邊緣<br/>有助於保留銳角；效果受解析度影響"]
    end
    subgraph Slug["GPU 算繪：不同專案與方法"]
        G1["Slug：直接在 GPU 上算繪向量輪廓"] --> G2["品質與效能取決於具體實作"]
        V1["Vello：獨立的 2D 算繪專案"]
    end
```

在 3D 遊戲引擎與高刷 UI 中，<strong>Chris Green（Valve, 2007）</strong>提出了<strong>有向距離場（SDF）</strong>渲染：紋理不再儲存覆蓋率 $\alpha$，而是儲存到最近輪廓邊界的有向歐氏距離 $d(\mathbf{p})$。由於直線邊界的距離場是線性平面，雙線性插值可在局部插值距離場。曲線和角點附近的有限解析度 SDF 仍是近似，無法在任意倍率下還原紋理未記錄的細節。

為解決單通道 SDF 放大時尖角變圓的缺陷，<strong>Viktor Chlumský（2015）</strong>提出<strong>多通道有向距離場（MSDF / `msdfgen`）</strong>方法：將邊緣資訊編碼到 RGB 通道，再用中位數改善角點重建。結果仍會受到解析度、邊緣著色和插值影響：

$$d_{\text{MSDF}} = \operatorname{median}(r, g, b) = \max\Bigl(\min(r, g),\; \min\bigl(\max(r, g),\; b\bigr)\Bigr)$$

MSDF 通常比單通道 SDF 更能保留銳角，但有限解析度和邊緣著色仍會影響重建。Eric Lengyel 的 `Slug` 可不依賴預先產生的字形紋理圖集，而直接在 GPU 上算繪向量輪廓。`Vello` 是架構不同的獨立 2D 算繪專案。兩者的品質和效能取決於實作與場景，無法保證在所有條件下都沒有瑕疵。

## 參考資料
- [Microsoft OpenType: TrueType fundamentals](https://learn.microsoft.com/en-us/typography/opentype/spec/ttch01)
- [Microsoft: ClearType antialiasing and supported LCD layout](https://learn.microsoft.com/en-us/windows/win32/gdi/cleartype-antialiasing)
- [FreeType API: LCD subpixel rendering and filter weights](https://freetype.org/freetype2/docs/reference/ft2-lcd_rendering.html)
- [Chlumský, Sloup, and Šimeček: Improved Corners with Multi-Channel Signed Distance Fields (2018)](https://dcgi.fel.cvut.cz/en/publications/2018/sloup-cgf-msdf/)
- [Lengyel: GPU-Centered Font Rendering Directly from Glyph Outlines (JCGT, 2017)](https://jcgt.org/published/0006/02/02/)
- [Lengyel: A Decade of Slug (2026)](https://terathon.com/blog/decade-slug.html)
- [Vello renderer architecture](https://github.com/linebender/vello/blob/main/ARCHITECTURE.md)
- [W3C CSS Color 4：sRGB 與線性光](https://www.w3.org/TR/css-color-4/)
- [Khronos：GLSL `smoothstep` 定義](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.1.20.pdf)

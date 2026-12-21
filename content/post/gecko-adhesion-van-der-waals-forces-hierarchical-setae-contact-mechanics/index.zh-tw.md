---
title: "為什麼壁虎能在玻璃天花板上倒立行走：凡得瓦力與階層式奈米剛毛（Setae）的凝著科學"
description: "解析大壁虎（Gekko gecko）的乾式生物凝著機制：從倫敦色散力、剛毛與匙突的階層結構和JKR接觸力學，到實驗測得的方向性摩擦凝著與趾部釋放動作。"
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "科學"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. 從古代比較到現代黏附力學

亞里斯多德（西元前384–322年）在《動物誌》第九卷第九章中，描述一隻啄木鳥沿著樹木上下攀行，甚至頭朝下，並將牠比作「壁虎」。該段的主詞是啄木鳥，並非直接描述壁虎倒掛奔跑。本文將此處作為古代的比較說法介紹（[《動物誌》第九卷第九章英譯](https://penelope.uchicago.edu/aristotle/histanimals9.html)）。

蛤蚧（*Gekko gecko*）是體型較大的壁虎，個體大小會因性別與個體而異。針對另一物種 *Hemidactylus garnotii* 的垂直攀爬研究報告，其最高速度為 $0.77\,	ext{m/s}$，步頻為 $15\,	ext{Hz}$。另一項研究報告壁虎典型步間隔約為 $20\,	ext{ms}$。速度與步態會隨物種及實驗條件改變，因此這些數值並非通用固定值（[垂直攀爬](https://pubmed.ncbi.nlm.nih.gov/16391348/)、[趾部黏附與脫離](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)）。

壁虎趾墊透過角蛋白剛毛實現乾式凝著，而非依靠液態膠水。常被引用的約 $130\,\text{kgf}$ 估算，假設一隻蛤蚧約650萬根剛毛同時以最大力量凝著。這是理論外推，並非證明壁虎實際能承載這項重量；實際力量取決於有多少剛毛接觸表面以及它們的方向（[Autumn與Peattie，2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)）。

壁虎如何攀爬垂直表面，並在凝著與脫離之間迅速切換？下文將從范德華力、接觸力學與趾部運動解釋其機制，並區分理論力量估算與實際觀察到的攀爬表現。

---

## 2. 依據實驗結果評估黏附假說

對壁虎黏附的解釋曾包括吸附、分泌物、單純摩擦、機械嵌合、靜電力與毛細力。2000年和2002年的研究檢驗了特定預測，但沒有證明其他力量在所有表面、濕度或動作條件下都毫無作用。

2000年的研究中，一根方向正確、先受到垂直預載的剛毛，沿表面滑動約5 μm後，平均最大黏附力為194 ± 25 μN（n=28）。研究也在光滑感測器表面測得黏附力，結果與分子間黏附相符。假設所有剛毛同時達到最大接觸而推算出的整隻動物力量屬於外推，並非壁虎實際展現的力量。這些結果也未排除其他表面上所有可能的機械作用（[Autumn 等人，2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)）。

2002年的研究比較了活體蛤蚧趾部及分離剛毛在高極化率基板上的表現。強疏水GaAs上的趾部剪應力為0.213 ± 0.007 N/mm²，Si上為0.218 ± 0.008 N/mm²，差異不顯著（P > 0.5）。這不支持毛細水橋為必要條件，並支持范德華黏附在受測條件下發揮作用；但不能排除濕度的一切次要影響（[Autumn 等人，2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。

這些證據顯示，單靠吸附或摩擦不足以解釋觀察到的黏附，分泌物也沒有獲得主要機制的支持。靜電吸引和毛細水橋同樣不是必要解釋。摩擦仍可能與黏附共同作用；實驗並未證明粗糙表面上的機械嵌合或濕度影響在所有情況下都為零。研究支持范德華交互作用在受測條件下對乾式黏附有重要貢獻。

## 3. 大壁虎足底的7級多尺度階層結構與達爾奎斯特準則（Dahlquist Criterion）

范德瓦力黏附在表面接近原子尺度時才會顯著。皮膚和橡膠看起來平滑，但微觀粗糙度會限制接觸。實際接觸面積取決於表面形貌、載荷和材料的可變形性，因此不能把某個固定百分比套用於所有皮膚或橡膠表面。

```mermaid
flowchart TD
    L1["第1級：大壁虎個體 (Gekko gecko)"] --> L2["第2級：四肢與20根腳趾（Digits）<br/>可獨立進行遠端向近端反向捲曲（Digital Hyperextension）"]
    L2 --> L3["第3級：趾下皮瓣／薄板（Scansors / Lamellae）<br/>每趾 15–20 片疊瓦狀皮瓣 | 四足總表觀面積 A₀ ≈ 220 mm²"]
    L3 --> L4["第4級：微米剛毛陣列（Setae）<br/>長 L ≈ 100 μm, 直徑 d ≈ 4.2–5 μm | 密度 ~ 14,000 根/mm²（四足共約 200萬–300萬根）"]
    L4 --> L5["第5級：多級次生分枝（Branches）<br/>每根剛毛末端分叉為數級直徑 1–2 μm 的柔性細枝"]
    L5 --> L6["第6級：奈米匙突（Spatulae）<br/>每根剛毛末端含 100–1,000 個三角形奈米小鏟 | 寬 ~ 200 nm, 尖端厚僅 ~ 5 nm（四足共約 10億–20億個！）"]
    L6 --> L7["第7級：β-角蛋白分子鏈與量子偶極子<br/>在間距 D₀ ≈ 0.35 nm 處與基底產生倫敦色散引力"]
```

### 3.1 從趾下皮瓣到剛毛與匙突

每根腳趾下約有15–20片互相重疊的皮瓣；四足趾墊的可見總面積約為$220\,\text{mm}^2$。充血的血管竇與側向肌腱網絡有助於趾墊貼合毫米尺度的表面起伏。

皮瓣上密布β-角蛋白剛毛，長度約$30$–$130\,\mu\text{m}$、直徑約$4.2$–$5\,\mu\text{m}$，估計密度約為每平方毫米14,000根。Autumn等人（2000）估計每隻腳約有500,000根，四足約$2\times10^6$根。按面積乘以密度粗估約為$3.08\times10^6$根；總數會隨計數方法而異。

每根剛毛多次分枝，末端約有100–1,000個匙突。末端匙突寬約$200\,\text{nm}$、厚約$5$–$10\,\text{nm}$，柄長約$0.5\,\mu\text{m}$。四足匙突總數估計為$2\times10^8$至$2\times10^9$。這些是研究估值，並非每隻動物固定不變的數量。

### 3.2 有效彈性模量與達爾奎斯特準則：模型與測量

達爾奎斯特準則是壓敏膠領域的經驗參考：室溫、1 Hz下約100 kPa或更低的楊氏模量與黏性相關。它不是普遍物理定律，也不是對壁虎黏附力的直接測試。

簡化模型把傾斜的圓柱形剛毛視為懸臂樑，把陣列視為連續層：

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

取 E_bulk=2 GPa、r=2.1 μm、L=100 μm、s=8.5 μm、α₀=45°，模型得到約179 kPa。這是模型估算，並非實測值。Autumn 等人（2006）測得分離剛毛陣列在垂直壓縮時為83 ± 4.0 kPa，沿自然拖曳方向+45°壓縮時為86 ± 4.4 kPa，反向−45°壓縮時為110 ± 4.7 kPa。陣列表現為剛度具有方向性的彈性固體，而非黏彈性壓敏膠。研究沒有證明陣列在所有方向都完全符合該準則（[Autumn 等人，2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)）。

### 3.3 定量力學預算：從單個匙突到全身理論上限

- <strong>單個奈米匙突（Spatula）脫附力</strong>：$F_{\text{spatula}} \approx 10\,\text{nN}$（Huber et al., 2005 AFM實測）。
- <strong>單根剛毛（Seta，含 $100\text{–}1,000$ 個匙突）</strong>：常規拉力 $F_{\text{seta}} \approx 40\,\mu\text{N}$；在約 $15\,\mu\text{N}$ 的最大法向預載後平行拖曳 $5\,\mu\text{m}$，測得單根剛毛最大剪切凝著力為 <strong>$F_{\parallel,\text{seta, max}} = 194 \pm 25\,\mu\text{N} \approx 200\,\mu\text{N}$</strong>（Autumn et al., 2000 *Nature*）。
- <strong>四足整體的理論力估算</strong>：保守地按 $2\times10^6$ 根剛毛、每根 $40\,\mu\text{N}$ 計算，合力為 $80\,\text{N}$（約 $8.2\,\text{kgf}$）。Autumn 等人（2000）報告的每足約 $5\times10^5$ 根估算，對應四足約 $2\times10^6$ 根；按最大單根剪切力 $194\pm25\,\mu\text{N}$ 取約 $200\,\mu\text{N}$，理論上限約為 $400\,\text{N}$（約 $41\,\text{kgf}$）。按面積與密度粗估（$220\,\text{mm}^2\times14{,}000\,\text{根/mm}^2$）約有 $3.08\times10^6$ 根，對應約 $616\,\text{N}$。Autumn 與 Peattie（2002）另引述一隻蛤蚧約 $6.5\times10^6$ 根的估算，對應 $1{,}300\,\text{N}$。這些都是假設所有剛毛同時以理想方向接觸的理論上限，並非實測承載力。

作為獨立的活體測量，Irschick 等人（1996）報告 *Gekko gecko* 在近乎垂直表面上的平均附著力為 $20.04\pm1.33\,\text{N}$。實驗時兩隻前足放在測力板上，並向下拉動蜥蜴，因此這不是四足同時工作的測量。樣本中蛤蚧的平均體重為 $43.4\pm1.48\,\text{g}$。此測量應與上述理論上限區分，不能證明動物能承載這些計算值。

---

## 4. 凡得瓦力：從分子作用到宏觀接觸

壁虎匙突與玻璃或半導體表面之間的乾式黏附可能包含分子間凡得瓦作用。需要區分分子對作用與真實表面幾何；以下公式屬於理想化模型。

### 4.1 凡得瓦作用的三種成分

相距 $r$ 的兩個中性分子之間，凡得瓦位能通常寫成基索姆（永久偶極取向）、德拜（誘發偶極）和倫敦（色散）三項之和：
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
基索姆項取決於永久偶極的熱取向，德拜項來自誘發偶極。倫敦色散也能透過相關的瞬時偶極作用於非極性分子，因此對非極性的 β-角蛋白同樣重要。

### 4.2 倫敦色散力的量子起源

在倫敦的簡化模型中，電子雲被視為頻率為 $\omega_i$、極化率為 $\alpha_i$ 的耦合諧振子。基態的平均偶極矩為零，但量子漲落不為零。二階微擾理論給出吸引位能：
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 哈梅克近似與球－平面模型

1937年，哈梅克將分子對位能對兩個宏觀物體的體積進行積分。對於半徑 $R$、距平面 $D_0\ll R$ 的球形尖端，可得：
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
取 $A_H=10^{-19}\,\mathrm{J}$、$R=100\,\mathrm{nm}$、$D_0=0.35\,\mathrm{nm}$ 時，模型估算約為 $13.6\,\mathrm{nN}$。Huber 等人測得單個匙突的黏附力約為 $10\,\mathrm{nN}$。兩者數量級相近，但計算依賴假設的材料參數與理想化接觸幾何，並非直接測量或普適預測（[Huber 等人（2005）](https://doi.org/10.1098/rsbl.2004.0254)）。

### 4.4 里夫希茨理論與真實表面

哈梅克的分子對求和只能近似描述緻密材料中的多體電磁效應。卡西米爾－里夫希茨理論利用材料的介電響應，描述材料1和材料2隔著介質3時的交互作用。常用的一種光學近似為：
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
其中 $\varepsilon_i$ 和 $n_i$ 分別表示材料的介電響應與折射率；此近似簡化了頻率依賴性。一項乾燥實驗發現，壁虎趾部在可極化的 GaAs 與親水 SiO$_2$ 上具有相近的剪切黏附力。乾燥 PTFE 上的黏附較弱，但僅憑折射率不能確定原因；濕潤 PTFE 上也觀察到不同表現。因此，不能將這些結果推廣到所有表面與濕度條件。

---

## 5. JKR接觸力學與「接觸分割原理」（Contact Splitting Principle: Arzt, Gorb, & Spolenak, 2003）

根據<strong>Johnson-Kendall-Roberts（JKR, 1971）彈性凝著接觸理論</strong>，半徑為 $R$、凝著功為 $W_{\text{ad}} = \Delta\gamma$ 的單個球形接觸的接觸半徑 $a$ 滿足：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

當根號內判別式為零時發生失穩脫附，最大拉脫力（Pull-off force）<strong>正比於線性半徑 $R$，而非面積 $\pi R^2$</strong>：

$$F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R$$

2003年，Arzt、Gorb與Spolenak（*PNAS* 100:10603）證明：若將半徑為 $R_0$（表觀面積 $A_0 = \pi R_0^2$）的單一接觸墊等面積分割為 $N$ 個半徑為 $r_N = R_0 / \sqrt{N}$ 的奈米子接觸，則總拉脫力為：

$$\boxed{F_{\text{total}}(N) = N \cdot \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \sqrt{N} \, F_{\text{JKR}}^{(1)}}$$

### 5.1 JKR 拉脫力的推導（Johnson、Kendall 與 Roberts，1971）

經典 Hertz 接觸力學忽略表面黏著：半徑 $R$ 的彈性球受壓縮載荷 $P$ 時，形成半徑 $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$ 的接觸，但無法承受拉伸載荷。1971年，Johnson、Kendall 與 Roberts 將熱力學黏著功 $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ 納入彈性接觸理論。有效模數為 $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$。

總能量包含彈性應變能、外加載荷的位能，以及形成 $\pi a^2$ 接觸面積所獲得的表面能 $U_S=-\pi a^2W_{\text{ad}}$。對接觸半徑將總能量極小化，可得 JKR 平衡方程：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

即使外載為零（$P=0$），表面能仍會形成有限接觸半徑 $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$。當拉伸載荷增加（$P<0$），根號內的判別式降至零時，解會變得不穩定：

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

因此，半球形接觸的最大拉脫力為 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$。在適用於較硬、半徑較小接觸的 DMT 極限中，係數改為 $2\pi W_{\text{ad}}R$。JKR 與 DMT 都預測拉脫力與半徑成正比；在中間的 Maugis–Dugdale 區域，係數會改變。因此，只有在確認接觸維持於同一力學區域時，才可沿用相同的縮放關係。

### 5.2 接觸分割造成 $\sqrt{N}$ 放大的推導

先考慮一個表觀半徑 $R_0$、投影面積 $A_0=\pi R_0^2$ 的半球形接觸墊，其 JKR 拉脫力為 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$。若將相同面積分割成 $N$ 個相似的半球形子接觸，半徑為 $r_N$，並維持面積佔有率不變：

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

每個子接觸的拉脫力降為 $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$。若 $N$ 個子接觸並聯且共同承載，理想總拉脫力為：

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

因此，在理想模型中將接觸分割為 $10^9$ 個元素會使力放大約 $\sqrt{10^9}\approx31,623$ 倍。從幾何上看，總接觸周長由 $2\pi R_0$ 增至 $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$。此推導假設表觀面積與表面條件相近；它不保證所有真實接觸點同時承載，也不保證跨越不同力學區域時仍適用相同放大倍數。

### 5.3 比較性黏著結構的異速生長縮放

在等比例幾何縮放下，體重 $m$ 隨特徵長度 $L$ 的三次方增加（$m\propto L^3$），趾墊面積則依 $A_0\propto L^2\propto m^{2/3}$ 增加。若理想 JKR 力（$F_{\text{total}}\propto\sqrt{N}R_0$）要隨體重增加，就需要 $N\propto m^{4/3}$。因此，末端接觸元件的面密度 $\rho_A=N/A_0$ 滿足：

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt、Gorb 與 Spolenak（2003）比較多個動物類群毛狀黏著結構中末端元件的密度。論文報告的迴歸為 $\log N_A=13.8+0.699\log m$（$m$ 以 kg 計、$N_A$ 以 $\text{m}^{-2}$ 計，且 $R=0.919$），接近模型預測的 $2/3$ 斜率。論文沒有報告對 300 個物種的測量；這是比較樣本中的趨勢，並非普遍定律。研究動物的末端元件直徑範圍為 $0.2$–$5.0\,\mu\text{m}$。模型在其假設下連結體重與接觸密度，本身並未證明特定的演化途徑。

### 5.4 缺陷鈍感性與對分形粗糙表面的適應

奈米尺度的接觸細分除了理想化的 $\sqrt{N}$ 規律，也涉及斷裂力學問題。

1. **Tabor 參數與 JKR–DMT 轉換。** 無因次 Tabor 參數可用於區分黏附接觸的不同力學區域：

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   當 $\mu_T \gg 5$ 時，接觸趨近 JKR 極限，$F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$；當 $\mu_T \ll 0.1$ 時，趨近 DMT 極限，$F_{\text{pull}} = 2\pi W_{\text{ad}}R$。在中間的 Maugis–Dugdale 區域，係數取決於轉換參數，而該參數也會隨接觸尺度改變。因此，跨越不同區域的接觸不能直接套用相同係數或普遍的 $\sqrt{N}$ 規律。

2. **接觸形狀敏感性與臨界半徑（Gao 與 Yao，2004）。** 缺陷與裂縫會集中應力，使黏附強度低於理論強度 $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0$。Gao 與 Yao 的圓柱纖維模型給出的臨界半徑關係為：

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   代入示例參數 $E^* \approx 2\,\text{GPa}$、$W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ 與 $\sigma_{\text{th}} \approx 30\,\text{MPa}$：

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   此臨界半徑依模型與參數而定，並非匙突寬度；已報告的 100–200 nm 匙突寬度是另一種量。此結果也不能證明所有真實匙突都不會形成裂縫，或演化曾將匙突寬度調整到這個半徑。

3. **分形粗糙度與階層結構。** 部分自仿射表面可用功率譜 $C(q)\propto q^{-2(1+H)}$ 近似；指數 $H$ 取決於材料與量測尺度範圍。Yao 與 Gao（2006）的階層纖維理論模型在其假設下預測，多尺度結構可能提高缺陷容忍度。纖維本身的斷裂會限制此容忍度，因此模型不保證裂縫絕不擴展，也不保證真實黏附系統不會失效。

---

## 6. 方向性黏附與趾墊釋放

Kendall（1975）方程描述一般彈性薄膜自剛性基板剝離時的受力，並計入薄膜伸長：

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

在此方程中，$R(\dot{c})$表示裂縫速度$\dot{c}$下單位面積的界面破壞能；它不等同於熱力學黏著功，且可能隨裂縫速度改變。


這是通用薄膜模型，本身並非經驗證的壁虎趾部脫離模型。

Autumn等人（2006）測量了孤立剛毛陣列與活體壁虎的趾部。平均脫離角分別為：活體趾部$25.5\pm0.2^\circ$（$N=181$）、孤立陣列$24.6\pm0.9^\circ$、孤立剛毛$30.0\pm0.27^\circ$。在測試的力範圍內，黏附力隨剪切力增加，而脫離角大致維持不變。因此作者否定了用巨觀膠帶剝離模型解釋壁虎趾部脫離的假設，並提出摩擦黏附模型。趾部過伸展是釋放時觀察到的運動，但這不能證明Kendall方程可預測壁虎的脫離力或時間。

## 7. 乾式接觸自清潔與NASA太空碎片抓捕器應用

1. <strong>乾式接觸自清潔（Hansen & Autumn，2005）</strong>：研究使用平均半徑為 $2.5\,\mu\text{m}$ 的矽鋁酸鹽微球。經過8次模擬接觸，活體壁虎趾部平均恢復了污染造成力損失的 $35.65\%$（標準差 $34.09\%$），足以由一趾支撐體重。分離的剛毛陣列經過4次接觸後，平均恢復了損失力的 $51.00\%$。顆粒轉移至潔淨基板的能量解釋依賴Hamaker常數與間隙相近的假設；間隙並未測量。
2. <strong>NASA JPL仿壁虎抓手與國際太空站Astrobee測試</strong>：JPL專案頁說明此材料曾在30多種太空載具表面及低溫真空艙中測試。JPL於2014年的報告列出熱真空測試溫度為−60 °C，但未提供性能保留率。NASA於2021年另行報告了在國際太空站使用Astrobee測試仿壁虎黏著材料的情況（[JPL專案](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)；[JPL 2014年報告](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)；[NASA的Astrobee測試報告](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)）。

## 8. 結論：跨尺度的壁虎黏附

壁虎黏附結合了分子間作用、階層結構、接觸力學與行走時的動作。乾燥條件下的實驗支持凡得瓦交互作用對黏附有重要貢獻，但並未證明表面粗糙度、濕度或其他環境因素在所有情況下都可忽略。

採用假設參數時，球-平面 Hamaker 模型給出單個匙突約 13.6 nN 的示例估值。Huber 等以 AFM 測得單個匙突約 10 nN 的附著力；兩者數量級相符，但不表示模型重現了真實接觸。剛毛陣列的有效模量會隨負載方向而變；約 100 kPa 的 Dahlquist 值是壓敏膠的經驗參考，不是普遍保證。在總面積固定的理想化 JKR 模型中，將接觸分成 N 個較小接觸，拉脫力按 √N 縮放；這不能證明所有真實匙突會同時承載，也不能給出動物最大承載力。實驗觀察到隨剪切力變化的摩擦黏附、釋放時趾部過度伸展，以及特定條件下的接觸自清潔。Kendall 薄膜剝離方程是一般模型，並非壁虎脫離力或脫離時間的實測定律。
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313.
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256.
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606.
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Irschick, D. J., Austin, C. C., Petren, K., Fisher, R. N., Losos, J. B., & Ellers, O. (1996). "A comparative analysis of clinging ability among pad-bearing lizards." *Biological Journal of the Linnean Society*, 59(1), 21–35. https://doi.org/10.1111/j.1095-8312.1996.tb01451.x.
22. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
23. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
24. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
25. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.

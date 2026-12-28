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

亞里斯多德（西元前384–322年）在《動物誌》第九卷第九章中，描述一隻啄木鳥沿著樹木上下攀行，甚至頭朝下，並將牠比作「壁虎」。該段的主詞是啄木鳥，並非直接描述壁虎倒掛奔跑。本文將此處作為古代的比較說法介紹（[《動物誌》第九卷第九章英譯](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)）。

蛤蚧（*Gekko gecko*）是體型較大的壁虎，個體大小會因性別與個體而異。針對另一物種 *Hemidactylus garnotii* 的垂直攀爬研究報告，其最高速度為 $0.77\,\text{m/s}$，步頻為 $15\,\text{Hz}$。另一項研究報告壁虎典型步間隔約為 $20\,\text{ms}$。速度與步態會隨物種及實驗條件改變，因此這些數值並非通用固定值（[垂直攀爬](https://pubmed.ncbi.nlm.nih.gov/16391348/)、[趾部黏附與脫離](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)）。

壁虎趾墊透過角蛋白剛毛實現乾式凝著，而非依靠液態膠水。常被引用的約 $130\,\text{kgf}$ 估算，假設一隻蛤蚧約650萬根剛毛同時以最大力量凝著。這是理論外推，並非證明壁虎實際能承載這項重量；實際力量取決於有多少剛毛接觸表面以及它們的方向（[Autumn與Peattie，2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)）。

壁虎如何攀爬垂直表面，並在凝著與脫離之間迅速切換？下文將從范德華力、接觸力學與趾部運動解釋其機制，並區分理論力量估算與實際觀察到的攀爬表現。

---

## 2. 依據實驗結果評估黏附假說

對壁虎黏附的解釋曾包括吸盤、分泌物、單純摩擦、機械嵌合、靜電力與毛細力。2000年和2002年的研究檢驗了特定預測，但沒有證明其他力量在所有表面、濕度或動作條件下都毫無作用。

2000年的研究中，一根方向正確、先受到垂直預載的剛毛，沿表面滑動約5 μm後，平均最大黏附力為194 ± 25 μN（n=28）。研究也在光滑感測器表面測得黏附力，結果與分子間黏附相符。假設所有剛毛同時達到最大接觸而推算出的整隻動物力量屬於外推，並非壁虎實際展現的力量。這些結果也未排除其他表面上所有可能的機械作用（[Autumn 等人，2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)）。

2002年的研究比較了活體蛤蚧趾部及分離剛毛在高極化率基板上的表現。強疏水GaAs上的趾部剪應力為0.213 ± 0.007 N/mm²，Si上為0.218 ± 0.008 N/mm²，差異不顯著（P > 0.5）。這不支持毛細水橋為必要條件，並支持范德華黏附在受測條件下發揮作用；但不能排除濕度的一切次要影響（[Autumn 等人，2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。

這些證據顯示，單靠吸盤或摩擦不足以解釋觀察到的黏附，分泌物也沒有獲得主要機制的支持。靜電吸引和毛細水橋同樣不是必要解釋。摩擦仍可能與黏附共同作用；實驗並未證明粗糙表面上的機械嵌合或濕度影響在所有情況下都為零。研究支持范德華交互作用在受測條件下對乾式黏附有重要貢獻。

## 3. 大壁虎足底的多尺度階層結構（從巨觀到奈米）

如果凡得瓦力存在於所有物質之間，為什麼人不能把手掌按在玻璃牆上，像壁虎一樣黏住？

當表面彼此接近至原子尺度時，凡得瓦黏附才會變得重要。皮膚和橡膠肉眼看起來平滑，但微觀粗糙度會限制接觸。實際接觸面積取決於表面形貌、負載與材料的可變形性，因此不能把固定比例套用於所有皮膚或橡膠表面。

```mermaid
flowchart TD
    L1["大壁虎<br/>(Gekko gecko)"] --> L2["趾下薄板<br/>四足 · 20個腳趾<br/>每趾約15–20片"]
    L2 --> L3["剛毛<br/>(Setae)"]
    L3 --> L4["階層分枝<br/>中間枝直徑<br/>約1–2 μm"]
    L4 --> L5["奈米匙突"]
    L5 --> L6["β-角蛋白鏈<br/>量子偶極<br/>D₀：約0.3–0.4 nm<br/>倫敦力吸引<br/>基板原子"]
```

此階層結構連結趾下薄板、剛毛、分枝結構與匙突。圖中將它們歸為較廣泛的結構類別；不同研究與模型對分枝層數的計數方式可能不同。


Russell等人（2026）採用由肌腱界定的LDT邊界，並外推估計全部20趾的趾墊總面積為402 mm²、剛毛莖約573萬根、匙突末端超過23.3億個。這些是根據樣本推估的數值，並非對整隻動物直接計數；與舊估值的差異也取決於趾墊邊界定義與外推方法（[Russell等，2026](https://doi.org/10.1111/joa.70251)）。

在肌腱界定的LDT區域，該研究記錄的剛毛莖密度約為16,000–24,000根/mm²，且會隨趾墊位置改變。

該區域報告的剛毛長度約為50–130 μm，基部直徑為3.5–4.5 μm。這些是肌腱界定的LDT區域測量值，並非適用於每根剛毛的普遍尺寸。

### 3.1 從趾下皮瓣到剛毛與匙突

每根腳趾下約有15–20片互相重疊的皮瓣；早期依投影面積估算的四足趾墊總面積約為$220\,\text{mm}^2$。充血的血管竇與側向肌腱網絡有助於趾墊貼合毫米尺度的表面起伏。

皮瓣上密布細小剛毛，長度約$30$–$130\,\mu\text{m}$、直徑約$4.2$–$5\,\mu\text{m}$，估計密度約為每平方毫米14,000根。Autumn等人（2000）估計每隻腳約有500,000根，四足約$2\times10^6$根。按面積乘以密度粗估約為$3.08\times10^6$根；總數會隨計數方法而異。

每根剛毛多次分枝，末端約有100–1,000個匙突。末端匙突寬約$200\,\text{nm}$、厚約$5$–$10\,\text{nm}$，柄長約$0.5\,\mu\text{m}$。早期外推估計四足匙突末端總數為$2\times10^8$至$2\times10^9$；採用不同趾墊邊界的新估值見上文。這些是研究估值，並非每隻動物固定不變的數量。

Russell等人（2026）估計，在肌腱界定的LDT區域內，每根剛毛約有250–560個匙狀末端，數量由趾墊近端往遠端增加。由於難以分離單根剛毛的末端並逐一計數，這項估值也是近似值。

### 3.2 有效彈性模量與達爾奎斯特準則：模型與測量

達爾奎斯特準則是壓敏膠領域的經驗參考：室溫、1 Hz下約100 kPa或更低的楊氏模量與初黏性相關。它不是普遍物理定律，也不是對壁虎黏附力的直接測試。

簡化模型把傾斜的圓柱形剛毛視為懸臂樑，把陣列視為連續層：

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

取 E_bulk=2 GPa、r=2.1 μm、L=100 μm、s=8.5 μm、α₀=45°，模型得到約179 kPa。這是模型估算，並非實測值。Autumn 等人（2006）測得分離剛毛陣列在垂直壓縮時為83 ± 4.0 kPa，沿自然拖曳方向+45°壓縮時為86 ± 4.4 kPa，反向−45°壓縮時為110 ± 4.7 kPa。陣列表現為剛度具有方向性的彈性固體，而非黏彈性壓敏膠。研究沒有證明陣列在所有方向都完全符合該準則（[Autumn 等人，2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)）。

### 3.3 單根剛毛測量與整隻動物的理論外推

在2000年發表於 *Nature* 的論文中，Autumn、Liang（Y. A. Liang）、Kenny和Full使用半導體微製程製作的高靈敏度雙軸壓阻式MEMS懸臂感測器。他們首次直接測量了以鑷子分離出的單根剛毛所產生的黏附力。

- <strong>單根剛毛的最大剪切黏附力（平行於表面的力）：</strong>施加小的法向預載後，將剛毛沿表面拖動約$5\,\mu\text{m}$。測得最大力為$F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$（約$200\,\mu\text{N} \approx 20\,\text{mgf}$）。
- <strong>單根剛毛的法向拉脫黏附力：</strong>Autumn等人（2002）將分離出的單根剛毛接觸MEMS懸臂梁後再拉開，測得約$40\,\mu\text{N}$的法向黏附力。這不是初始剪切力，也不同於沿表面滑動約$5\,\mu\text{m}$後測得的最大剪切力。
- <strong>四足法向拉脫黏附力的理論外推（取決於剛毛數量估計)</strong>:若$F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$且四足共有$2 \times 10^6$根剛毛，則乘積為：
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (約8.2\,\text{kgf})$$
  Autumn等人（2000）估計每足約有500,000根剛毛，四足約200萬根。若每根剛毛同時產生$200\,\mu\text{N}$的最大剪切力，理論上限為：
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{根/足} \times 4\,\text{足}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (約41\,\text{kgf})$$
  Autumn與Peattie（2002）另有一項估計：一隻蛤蚧約有$6.5 \times 10^6$根剛毛；採用相同假設時可得$1{,}300\,\text{N}$（約$133\,\text{kgf}$）。文獻中的剛毛數估計並不相同。這些都是理論值，假設所有剛毛同時以最佳方向接觸表面，並非實測負載。
- <strong>如何理解簡單的力比較：</strong>質量為$50\,\text{g}$的動物重約$0.5\,\text{N}$。若每根剛毛產生$200\,\mu\text{N}$的最大剪切力，按算術約2,500根剛毛可合計達到此數值。這不是實測安全係數或接觸數量；它假設各力方向一致並可相加。約$40\,\mu\text{N}$的法向拉脫黏附力方向不同，不計作支撐體重的剪切力。

## 4. 凡得瓦力：從分子作用到宏觀接觸

壁虎匙突與玻璃或半導體表面之間的乾式黏附可能包含分子間凡得瓦作用。需要區分分子對作用與真實表面幾何；以下公式屬於理想化模型。

### 4.1 凡得瓦作用的三種成分

1873年，荷蘭物理學家約翰尼斯・范德瓦耳斯（Johannes Diderik van der Waals，1910年諾貝爾物理學獎得主）在真實氣體狀態方程 $\left(P + \frac{a}{V_m^2}\right)(V_m - b) = RT$ 中引入參數 $a$，表示電中性分子之間也存在普遍的吸引作用。此後，Keesom（1915）、Debye（1920）和Fritz London（1930）的研究指出，距離為 $r$ 的兩個中性分子之間的凡得瓦位能，可寫成三個與距離六次方成反比的吸引項之和：

$$U_{\text{vdW}}(r) = -\frac{C_{\text{total}}}{r^6} = -\frac{C_{\text{Keesom}} + C_{\text{Debye}} + C_{\text{London}}}{r^6}$$

$r^{-6}$ 形式適用於非遲延區域，也就是分子間距遠小於特徵電子躍遷波長的情況。當間距遠大於這些波長時，遲延效應會使漸近距離依賴關係變為 $r^{-7}$（卡西米爾–波德作用）。

1. <strong>基索姆取向作用（永久偶極—永久偶極）</strong>：具有永久電偶極矩 $p_1,p_2$ 的極性分子（例如水分子），在溫度 $T$ 下熱運動時，統計上較常形成相互吸引的取向：
   $$U_{\text{Keesom}}(r) = -\frac{2}{3 k_B T} \frac{p_1^2 p_2^2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Keesom}} = \frac{2 p_1^2 p_2^2}{3 (4\pi\varepsilon_0)^2 k_B T}$$
2. <strong>德拜誘發作用（永久偶極—誘發偶極）</strong>：一個分子的永久偶極 $p_1$ 產生電場，並在另一分子的極化率 $\alpha_2$ 中誘發偶極（反向作用亦然）：
   $$U_{\text{Debye}}(r) = -\frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Debye}} = \frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2}$$
3. <strong>倫敦色散作用（瞬時量子偶極—誘發偶極）</strong>：壁虎剛毛以角蛋白為基礎，但不能把最外層表面簡單視為均一的非極性β-角蛋白。表面敏感研究報告了匙突上的有序奈米級薄脂質膜，而分子層次的表面化學仍在研究中（Rasmussen et al., 2022; Holler et al., 2022）。活體壁虎趾端雖呈現高度疏水性，對強疏水與親水的可極化表面仍有相近的黏附表現（Autumn et al., 2002）。對假設的非極性分子對，永久偶極相關的Keesom項和Debye項為零，但倫敦色散仍可能存在；這不能證明壁虎黏附完全由倫敦作用造成。
### 4.2 倫敦色散力的量子力學推導（耦合諧振子的二階微擾論）

設兩個中性原子（或分子）1與2相距 $r$。依據德魯德（Drude）模型，可將每個分子的電子雲（電荷為 $-e$、有效質量為 $m_e$）近似為受原子核束縛、以角頻率 $\omega_1$、$\omega_2$ 作三維各向同性諧振的系統。在靜電場 $\mathbf{E}$ 中，電子極化率 $\alpha_i$ 定義為誘發偶極矩 $\mathbf{p}_{\text{ind}}=\alpha_i\mathbf{E}$（也可用極化體積 $\alpha_i'=\alpha_i/(4\pi\varepsilon_0)$ 表示）。由虎克定律 $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$ 可得 $\alpha_i=\frac{e^2}{m_e\omega_i^2}$。

兩個分子尚未相互作用時，未微擾哈密頓量為：

$$\hat{H}_0 = \sum_{i=1,2} \left( \frac{\hat{\mathbf{p}}_i^2}{2m_e} + \frac{1}{2} m_e \omega_i^2 \hat{\mathbf{u}}_i^2 \right)$$

在基態 $|0,0\rangle$ 中，電子位移的期望值為零，因此時間平均的永久偶極矩也為零：

$$\langle 0 | e\hat{\mathbf{u}}_i | 0 \rangle = \mathbf{0}$$

但海森堡不確定性原理（$\Delta x\Delta p_x\geq\hbar/2$）表示電子即使在基態也不會靜止，而具有零點能量 $E_0=\frac{3}{2}\hbar\omega_i$，並持續產生量子漲落。因此，偶極矩平方的平均值（變異數）不為零：

$$\langle 0 | (e\hat{\mathbf{u}}_i)^2 | 0 \rangle = \frac{3 e^2 \hbar}{2 m_e \omega_i} \neq 0$$

分子1的電子雲在某一瞬間漲落，會形成瞬時偶極矩 $\mathbf{p}_1=e\mathbf{u}_1$。它在距離 $r$（取為 $z$ 軸方向）處產生隨 $1/r^3$ 衰減的偶極電場，使分子2的電子雲同步偏移，形成誘發偶極矩 $\mathbf{p}_2=e\mathbf{u}_2$。兩個瞬時偶極之間的靜電交互作用哈密頓量為：

$$\hat{V}_{\text{dd}} = \frac{e^2}{4\pi\varepsilon_0 r^3} \left( \hat{x}_1 \hat{x}_2 + \hat{y}_1 \hat{y}_2 - 2\hat{z}_1 \hat{z}_2 \right)$$

由對稱性可知，一階微擾能量為零：

$$\Delta E^{(1)} = \langle 0, 0 | \hat{V}_{\text{dd}} | 0, 0 \rangle = 0$$

接著計算二階微擾能量 $\Delta E^{(2)}$。由基態躍遷至兩個分子同時進入第一激發態 $|1_x,1_x\rangle$、$|1_y,1_y\rangle$、$|1_z,1_z\rangle$ 的矩陣元素為 $\langle 1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$；方向因子的平方和為 $1^2+1^2+(-2)^2=6$。代入後能量變化為負值，代表吸引作用：

$$\Delta E^{(2)} = -\sum_{(n_1, n_2) \neq (0,0)} \frac{|\langle n_1, n_2 | \hat{V}_{\text{dd}} | 0, 0 \rangle|^2}{E_{n_1, n_2}^{(0)} - E_{0,0}^{(0)}} = -\frac{6 e^4}{(4\pi\varepsilon_0)^2 r^6} \frac{\hbar}{2 m_e \omega_1} \frac{\hbar}{2 m_e \omega_2} \frac{1}{\hbar(\omega_1 + \omega_2)}$$

代入 $\frac{e^2}{m_e\omega_i^2}=\alpha_i$（以高斯單位或極化體積表示時，$4\pi\varepsilon_0\alpha_i'=\frac{e^2}{m_e\omega_i^2}$），可得倫敦色散勢：

$$U_{\text{London}}(r) = -\frac{3}{2} \frac{\hbar \omega_1 \omega_2}{\omega_1 + \omega_2} \frac{\alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6}$$

當兩種材料的特徵激發能（第一游離能 $I\approx\hbar\omega_0\sim10\,\text{eV}$）相近，即 $\omega_1\approx\omega_2=\omega_0$ 時，公式可簡化為：

$$U_{\text{London}}(r) = -\frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{London}} = \frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2}$$

此式顯示倫敦色散力是與普朗克常數 $\hbar$ 成正比的量子效應；即使溫度趨近絕對零度，零點漲落仍然存在。它描述含電子、可極化物質之間的色散吸引貢獻；宏觀表面的實際黏附還取決於材料、間距和接觸幾何，須與後文的界面模型一併理解。

### 4.3 哈梅克（Hamaker，1937）的體積積分與宏觀物體黏附力公式

分子對位能 $U(r)=-C/r^6$ 會隨距離六次方快速衰減，但宏觀物體（例如匙突尖端與玻璃基板）每單位體積含有約 $\rho_1,\rho_2\approx3\times10^{28}\,\text{個/m}^3$ 的大量分子。1937年，荷蘭物理學家Hugo C. Hamaker以體積積分計算半無限平面基板（數密度 $\rho_2$）與曲率半徑為 $R$、數密度為 $\rho_1$ 的球體之間的總范德瓦作用力；球體距基板的最小間隙為 $D_0$，且 $R\gg D_0$。

1. <strong>單一分子與半無限平面基板的交互作用：</strong>
   對於距基板表面垂直距離為 $z$ 的一個分子，將它與基板內所有分子之間的 $-C/r^6$ 位能以柱座標 $(\rho_{\text{cyl}},\phi,z')$ 積分。三維體積積分會使距離六次方規律轉為距離三次方規律：
   $$U_{\text{mol-plane}}(z) = -\int_z^\infty dz' \int_0^\infty \frac{C \rho_2}{\left(\rho_{\text{cyl}}^2 + z'^2\right)^3} 2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}} = -\frac{\pi C \rho_2}{6z^3}$$
2. <strong>半徑 $R$ 的球體（匙突尖端模型）與平面基板的交互作用（Derjaguin近似）：</strong>
   將最小間隙為 $D_0$ 的球體分解為與基板平行的薄圓盤切片，在高度 $z=D_0+h$ 處，其微小體積約為 $dV(h)\approx2\pi R h\,dh$。積分後，位能與間隙 $D_0$ 成反比：
   $$U_{\text{sphere-plane}}(D_0) = -\frac{\pi^2 C \rho_1 \rho_2 R}{6D_0} = -\frac{A_H R}{6D_0}$$
   比例常數 $A_H$ 稱為<strong>哈梅克常數</strong>：
   $$A_H \equiv \pi^2 C \rho_1 \rho_2 \approx (0.4\sim4.0)\times10^{-19}\,\text{J} \quad (\text{典型值：}A_H\approx10^{-19}\,\text{J}=100\,\text{zJ})$$
3. <strong>匙突尖端的范德瓦吸引力 $F_{\text{vdW}}(D_0)$：</strong>
   對球－平面位能以間隙 $D_0$ 微分，可得球形匙突尖端與平面基板之間吸引力的大小：
   $$|F_{\text{vdW}}(D_0)| = \left| -\frac{\partial U_{\text{sphere-plane}}(D_0)}{\partial D_0} \right| = \frac{A_H R}{6D_0^2}$$
   面積為 $A$ 的平行平板之間，每單位面積的范德瓦壓力（黏附應力）為：
   $$P_{\text{vdW}}(D_0) = \frac{A_H}{6\pi D_0^3}$$
   將兩平面從間隙 $D_0$ 拉開至無限遠所需的單位面積功（熱力學黏附功 $W_{\text{ad}}=2\gamma$），可由壓力積分求得：
   $$W_{\text{ad}} = \int_{D_0}^{\infty} P_{\text{vdW}}(D)\,dD = \int_{D_0}^{\infty} \frac{A_H}{6\pi D^3}\,dD = \frac{A_H}{12\pi D_0^2}$$
   取 $A_H=1.0\times10^{-19}\,\text{J}$、$D_0=0.35\,\text{nm}$，可得 $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$，表面能 $\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$。理論最大拉伸黏附應力（理論黏附強度 $\sigma_{\text{th}}$）可由Lennard–Jones 6–12位能 $w(D)=-\frac{A_H}{12\pi D_0^2}\left[(\frac{D_0}{D})^2-\frac14(\frac{D_0}{D})^8\right]$ 的拐點 $D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$ 估算：
   $$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa} \quad (\text{約600個大氣壓})$$
   這是理想模型所給的局部理論值，不應直接視為整個趾墊的實測承載能力。

<strong>數值例：計算一個壁虎匙突的范德瓦吸引力</strong>

將壁虎匙突的估計參數代入球－平面模型：
- 哈梅克常數：$A_H\approx1.0\times10^{-19}\,\text{J}$（角蛋白與玻璃／二氧化矽之間的典型估值）
- 尖端有效曲率半徑：$R\approx100\,\text{nm}=1.0\times10^{-7}\,\text{m}$
- 原子尺度接觸間距：$D_0\approx0.35\,\text{nm}=3.5\times10^{-10}\,\text{m}$

$$F_{\text{vdW, 1 spatula}} = \frac{(1.0 \times 10^{-19}\,\text{J}) \times (1.0 \times 10^{-7}\,\text{m})}{6 \times (3.5 \times 10^{-10}\,\text{m})^2} = \frac{1.0 \times 10^{-26}}{7.35 \times 10^{-19}} \approx 1.36 \times 10^{-8}\,\text{N} = 13.6\,\text{nN}$$

Huber等人（2005，*Biology Letters*）報告，AFM測得單個匙突的黏附力約為$10\,\text{nN}$。此處的$13.6\,\text{nN}$是將假設的哈梅克常數、尖端半徑和間距代入球－平面模型所得估值；數量級相近只表示尺度一致，並不代表計算重現了真實接觸形狀或環境條件。假設所有匙突同時承載再簡單加總，也不能預測真實足部的支撐力。

### 4.4 里夫希茨理論與真實表面

哈梅克的分子對求和只能近似描述緻密材料中的多體電磁效應。卡西米爾－里夫希茨理論利用材料的介電響應，描述材料1和材料2隔著介質3時的交互作用。常用的一種光學近似為：
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$

第一項近似零頻率下的靜電與極性貢獻（Keesom、Debye）；第二項近似光學色散作用（London），採用主要電子吸收頻率 $\omega_e\approx3\times10^{16}\,\text{rad/s}$。這兩項近似簡化了頻率依賴性，並不能取代三種介質完整的介電響應。因此，僅憑折射率無法唯一預測實際黏附力。

此架構提出可能的機制，而實驗結論僅適用於實際測試的條件：

1. <strong>疏水性 GaAs 上為何可能發生黏附？</strong>GaAs 會排斥水，但其可見光折射率較高，約為 $n_2\approx3.3\text{–}3.8$。在光學近似中，這種差異可能對 London 色散項有所貢獻。這只是模型解釋。Autumn 等人（2002）比較的是 GaAs 與 Si，而不是 GaAs 與玻璃；他們測得壁虎趾部在 GaAs 上的剪應力為 $0.213\pm0.007\,\text{N/mm}^2$，在 Si 上為 $0.218\pm0.008\,\text{N/mm}^2$，差異不顯著（$P>0.5$；[原始研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。
2. <strong>乾燥 PTFE 上為何黏附較弱？</strong>已有研究報告乾燥 PTFE 上的黏附較弱。較低的折射率與極化響應可能有所影響，但不能據此單獨確定原因。Stark 等人（2013）在整隻壁虎的測試中發現，乾燥 PTFE 上的剪切黏附較弱，而水下 PTFE 上較強（[原始研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/)；[2015 年研究](https://doi.org/10.1098/rsif.2015.0464)）。
3. <strong>水下黏附會如何變化？</strong>介質 3 從空氣換成水時，介電響應與界面能也會改變。Stark 等人（2013）報告，親水表面上的水下剪切黏附低於乾燥狀態；中等潤濕性或疏水測試表面上未見差異；PTFE 上的水下黏附則較強。2014 年的研究探討了超疏水趾墊周圍的空氣層（plastron）是否會將水從界面排開（[原始研究](https://pubmed.ncbi.nlm.nih.gov/24944119/)）。這些結果顯示水下黏附取決於表面與測試條件，並未證明所有疏水表面都具有相同機制或黏附強度。

可見光折射率只是判斷色散相互作用的粗略指標。若不考慮三種介質各自隨頻率變化的介電響應，就無法唯一地依表面排列 Hamaker 常數或黏附力。GaAs/Si 測量以及 PTFE 乾燥與水下的結果，都不能確定精確的 Hamaker 常數或滑移的唯一原因。


## 5. 接觸分割為何可能增強黏附：JKR 接觸力學與接觸分割原理

接下來討論用來解釋接觸分割為何可能有利於黏附的接觸力學。若趾墊的總表觀面積 $A_0$ 維持不變，為什麼還要把它分散到如此多的奈米級匙突上？早期估計認為四隻腳上約有十億至二十億個匙突。

順應牆面的微觀粗糙度是一個幾何原因。另一個依據是 Arzt、Gorb 和 Spolenak（2003）的理想化結果：在總面積固定且各接觸相似的假設下，把面積分成 $N$ 個接觸，理論總剝離力可按 $\sqrt{N}$ 增長。此關係取決於模型假設，並不表示現實中所有匙突都會同時承載。

### 5.1 JKR 拉脫力的推導（Johnson、Kendall 與 Roberts，1971）

經典 Hertz 接觸力學忽略表面黏著：半徑 $R$ 的彈性球受壓縮載荷 $P$ 推向平面基底時，形成半徑 $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$ 的接觸。Hertz 理論忽略表面黏著，因此無法承受拉伸載荷，並預測拉脫力為零。1971年，Kenneth L. Johnson、Kevin Kendall 與 Alan D. Roberts 在 Griffith 斷裂力學架構下，將熱力學黏著功 $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ 納入彈性接觸理論（*Proc. R. Soc. Lond. A* 324:301–313）。范德華接觸在此採用估算式 $W_{\text{ad}}\approx A_H/(12\pi D_0^2)\approx30\text{–}60\,\text{mJ/m}^2$。有效模數為 $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$。

總能量包含彈性應變能、外加載荷的位能，以及形成 $\pi a^2$ 接觸面積所獲得的表面能 $U_S=-\pi a^2W_{\text{ad}}$。對接觸半徑將總能量極小化，可得 JKR 平衡方程：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

即使外載為零（$P=0$），表面能仍會形成有限接觸半徑 $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$。當拉伸載荷增加（$P<0$），根號內的判別式降至零時，解會變得不穩定：

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

因此，球形接觸的最大拉脫力為 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$。在適用於較硬、半徑較小接觸的 DMT 極限中，係數改為 $2\pi W_{\text{ad}}R$。JKR 與 DMT 都預測拉脫力與半徑成正比；在中間的 Maugis–Dugdale (1992) 區域，係數會改變。因此，只有在確認接觸維持於同一力學區域時，才可沿用相同的縮放關係。

### 5.2 接觸分割造成 $\sqrt{N}$ 放大的推導

先考慮一個表觀半徑 $R_0$、投影面積 $A_0=\pi R_0^2$ 的球形接觸墊，其 JKR 拉脫力為 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$。若將相同面積分割成 $N$ 個相似的球形子接觸，半徑為 $r_N$，並維持面積佔有率不變：

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

每個子接觸的拉脫力降為 $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$。若 $N$ 個子接觸並聯且共同承載，理想總拉脫力為：

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

因此，在理想模型中將接觸分割為 $10^9$ 個元素會使力放大約 $\sqrt{10^9}\approx31,623$ 倍。從幾何上看，總接觸周長由 $2\pi R_0$ 增至 $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$。此推導假設表觀面積與表面條件相近；它不保證所有真實接觸點同時承載，也不保證跨越不同力學區域時仍適用相同放大倍數。

例如，$N=100$ 時理想放大倍數為 $\sqrt{100}=10$；$N=10\,000$ 時為 $\sqrt{10^4}=100$。

### 5.3 比較性黏著結構的異速生長縮放

在等比例幾何縮放下，體重 $m$ 隨特徵長度 $L$ 的三次方增加（$m\propto L^3$），趾墊面積則依 $A_0\propto L^2\propto m^{2/3}$ 增加。若理想 JKR 力（$F_{\text{total}}\propto\sqrt{N}R_0$）要隨體重增加，就需要 $N\propto m^{4/3}$。因此，末端接觸元件的面密度 $\rho_A=N/A_0$ 滿足：

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt、Gorb 與 Spolenak（2003）比較多個動物類群毛狀黏著結構中末端元件的密度。論文報告的迴歸為 $\log N_A=13.8+0.699\log m$（$m$ 以 kg 計、$N_A$ 以 $\text{m}^{-2}$ 計，且 $R=0.919$），接近模型預測的 $2/3$ 斜率。論文沒有報告對 300 個物種的測量；這是比較樣本中的趨勢，並非普遍定律。研究動物的末端元件直徑範圍為 $0.2$–$5.0\,\mu\text{m}$。模型在其假設下連結體重與接觸密度，本身並未證明特定的演化途徑。

### 5.4 缺陷鈍感性與對分形粗糙表面的適應

奈米尺度的接觸細分除了理想化的 $\sqrt{N}$ 規律，也涉及斷裂力學問題。
此處討論的奈米尺度接觸半徑約為 $r_N \approx 50\text{–}100\,\text{nm}$.

1. **Tabor 參數與 JKR–DMT 轉換。** 無因次 Tabor 參數可用於區分黏附接觸的不同力學區域：

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   當 $\mu_T \gg 5$ 時，接觸趨近 JKR 極限，$F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$；當 $\mu_T \ll 0.1$ 時，趨近 DMT 極限，$F_{\text{pull}} = 2\pi W_{\text{ad}}R$。在中間的 Maugis–Dugdale 區域，係數取決於轉換參數，而該參數也會隨接觸尺度改變。因此，跨越不同區域的接觸不能直接套用相同係數或普遍的 $\sqrt{N}$ 規律。

2. **接觸形狀敏感性與臨界半徑（Gao 與 Yao，2004）。** 缺陷與裂縫會集中應力，使黏附強度低於理論強度 $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$。Gao 與 Yao 的圓柱纖維模型給出的臨界半徑關係為：

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   代入示例參數 $E^* \approx 2\,\text{GPa}$、$W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ 與 $\sigma_{\text{th}} \approx 30\,\text{MPa}$：

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   此臨界半徑依模型與參數而定，並非匙突寬度；已報告的 100–200 nm 匙突寬度是另一種量。此結果也不能證明所有真實匙突都不會形成裂縫，或演化曾將匙突寬度調整到這個半徑。

3. **分形粗糙度與階層結構。** 部分自仿射表面可用功率譜 $C(q)\propto q^{-2(1+H)}$ 近似；指數 $H$ 取決於材料與量測尺度範圍。Yao 與 Gao（2006）的階層纖維理論模型在其假設下預測，多尺度結構可能提高缺陷容忍度。纖維本身的斷裂會限制此容忍度，因此模型不保證裂縫絕不擴展，也不保證真實黏附系統不會失效。

---

## 6. 方向性黏附與趾墊釋放


### 6.1 Kendall 彈性薄膜剝離方程（1975）：一般模型

Kendall（1975）方程描述一般彈性薄膜自剛性基板剝離時的受力，並計入薄膜伸長：

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

在此方程中，$R(\dot{c})$表示裂縫速度$\dot{c}$下單位面積的界面破壞能；它不等同於熱力學黏著功，且可能隨裂縫速度改變。

令剝離前緣前進 $\Delta x$（$b$為寬度、$d$為厚度、$E$為彈性模量），各能量項為：
1. 形成新界面的能量: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. 儲存的彈性應變能: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. 外力所作的功: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
將能量平衡 $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$ 兩邊除以 $b\Delta x$，即可得到上式。這是一般薄膜模型的推導，不是壁虎趾部模型。


這是通用薄膜模型，本身並非經驗證的壁虎趾部脫離模型。

在一般薄膜模型的極限情形下，當 $\theta\to0$ 時，幾何項消失，彈性伸長決定所需的力。若忽略伸長，則有 $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$。這些理想化極限不能定量描述壁虎趾部或剛毛的脫離。

### 6.2 摩擦黏附與實測脫離角

Autumn等人（2006）測量了孤立剛毛陣列與活體壁虎的趾部。平均脫離角分別為：活體趾部$25.5\pm0.2^\circ$（$N=181$）、孤立陣列$24.6\pm0.9^\circ$、孤立剛毛$30.0\pm0.27^\circ$。在測試的力範圍內，黏附力隨剪切力增加，而脫離角大致維持不變。因此作者否定了用巨觀膠帶剝離模型解釋壁虎趾部脫離的假設，並提出摩擦黏附模型。趾部過伸展是釋放時觀察到的運動，但這不能證明Kendall方程可預測壁虎的脫離力或時間。

```mermaid
flowchart TD
    subgraph Attach["附著：依賴剪切力的摩擦黏附"]
        A1["趾墊接觸基板"] --> A2["剛毛陣列沿其自然彎曲方向受剪"]
        A2 --> A3["黏附力隨剪切力增加"]
    end
    subgraph Detach["釋放：觀察到的趾部過度伸展"]
        D1["釋放時趾部過度伸展"] --> D2["平均脫離角：活體趾部 25.5 ± 0.2°"]
        D2 --> D3["分離陣列：24.6 ± 0.9°；分離剛毛：30.0 ± 0.27°"]
    end
    Attach --> Detach
```

## 7. 乾式接觸自清潔與NASA太空碎片抓捕器應用


### 7.1 接觸式乾燥自清潔（Hansen & Autumn，2005）

Hansen和Autumn以平均半徑為 $2.5\,\mu\text{m}$ 的矽鋁酸鹽微球污染活體壁虎趾部和分離的剛毛陣列，接著測量它們反覆接觸潔淨玻璃時的剪切力。經過8次模擬步行，活體趾部平均恢復了污染造成力損失的 $35.65\%$（標準差 $34.09\%$），足以由一趾支撐動物體重。分離的剛毛陣列經過4次模擬接觸後，平均恢復了損失力的 $51.00\%$（標準差 $23.64\%$）。

作者比較了球形顆粒與壁面，以及顆粒與匙狀末端之間的交互作用能。在顆粒半徑 $R_p=2.5\,\mu\text{m}$、匙狀末端曲率半徑 $R_s=0.1\,\mu\text{m}$ 的模型中，若要使顆粒更難從匙狀末端而非壁面脫離，需要超過26個匙狀末端同時接觸；此估計假設Hamaker常數和間隙距離相近。若常數相差最多兩倍，門檻為13個接觸。間隙距離沒有測量；作者指出，實際接觸同一顆粒的匙狀末端相對較少。因此，顆粒轉移到潔淨基板的解釋仍以模型為依據。在作者對最遠端層板上半徑為 $2.5\,\mu\text{m}$ 的顆粒、步頻為30 Hz的估算中，作用於顆粒的慣性力比單一匙狀末端的黏附力小兩個數量級以上。因此，只靠足部運動無法解釋基本清潔機制。趾部過度伸展等動作仍可能透過滑動或滾動顆粒來協助清除；基本過程則需要以顆粒和基板之間的交互作用來解釋。

### 7.2 仿壁虎黏附材料與太空抓手

1. <strong>微加工柱（Geim等人，2003）</strong>：Andre Geim及同事製作了聚醯亞胺微柱，並展示一個小型蜘蛛人玩偶黏附在玻璃上的情況。

2. <strong>人體攀爬玻璃牆（Hawkes等人，2015）</strong>：Stanford研究人員將仿壁虎黏附墊與載荷分配機構結合，使一名70 kg的人以每隻手約 $140\,\text{cm}^2$ 的黏附面積攀爬垂直玻璃牆（[研究論文](https://doi.org/10.1098/rsif.2014.0675)）。另據JPL，零重力飛機測試中漂浮目標以「近乎為零的力」釋放；這是機構的描述，並非實測力恰好為零（[JPL專案](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)）。在另一項DARPA Z-Man展示中，一名約99 kg的攀爬者上下攀爬約7.6 m高的玻璃牆，並在一次測試中額外攜帶約23 kg載荷（[DARPA報告](https://www.darpa.mil/news/2014/z-man-program-demonstration)）。

3. <strong>碳奈米管陣列（Qu等人，2008）</strong>：頂端彎曲並纏結的垂直排列碳奈米管產生接近 $100\,\text{N/cm}^2$ 的剪切黏附力，而法向黏附力弱得多，因此較容易剝離。論文摘要指出，這項剪切值接近壁虎足部的10倍（[研究論文](https://doi.org/10.1126/science.1159503)）。

4. <strong>NASA JPL抓手與國際太空站Astrobee</strong>：JPL報告指出，該黏附材料曾在30多種太空載具表面及 $-60\,^{\circ}\text{C}$ 熱真空艙中測試，但未提供性能保留率（[JPL 2014年報告](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)）。NASA於2021年另行報告了在國際太空站使用Astrobee測試仿壁虎黏附材料的情況（[NASA報告](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)）。

---

## 8. 結論：跨尺度的壁虎黏附

壁虎黏附結合了分子間作用、階層結構、接觸力學與行走時的動作。乾燥條件下的實驗支持凡得瓦交互作用對黏附有重要貢獻，但並未證明表面粗糙度、濕度或其他環境因素在所有情況下都可忽略。

採用假設參數時，球-平面 Hamaker 模型給出單個匙突約 13.6 nN 的示例估值。Huber 等以 AFM 測得單個匙突約 10 nN 的附著力；兩者數量級相符，但不表示模型重現了真實接觸。剛毛陣列的有效模量會隨負載方向而變；約 100 kPa 的 Dahlquist 值是壓敏膠的經驗參考，不是普遍保證。在總面積固定的理想化 JKR 模型中，將接觸分成 N 個較小接觸，拉脫力按 √N 縮放；這不能證明所有真實匙突會同時承載，也不能給出動物最大承載力。實驗觀察到隨剪切力變化的摩擦黏附、釋放時趾部過度伸展，以及特定條件下的接觸自清潔。Kendall 薄膜剝離方程是一般模型，並非壁虎脫離力或脫離時間的實測定律。


這些結果也顯示，壁虎的黏附無法僅以一個方程式或一種材料性質來解釋。
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.

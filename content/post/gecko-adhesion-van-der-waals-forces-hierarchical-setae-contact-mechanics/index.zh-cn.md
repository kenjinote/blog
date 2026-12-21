---
title: "为什么壁虎能在玻璃天花板上倒立行走：范德华力与分级纳米刚毛（Setae）的黏附科学"
description: "解析大壁虎（Gekko gecko）的干式生物黏附机制：从伦敦色散力、刚毛与匙突的层级结构和JKR接触力学，到实验测得的方向性摩擦黏附与趾部释放动作。"
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "科学"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. 从古代比较到现代黏附力学

亚里士多德（公元前384—322年）在《动物志》第九卷第九章中描述了一只啄木鸟沿树上下攀行，甚至头朝下，并将其与“壁虎”作比较。该段的主语是啄木鸟，并非直接描述壁虎倒挂奔跑。本文将其作为古代的比较说法介绍（[《动物志》第九卷第九章英译](https://penelope.uchicago.edu/aristotle/histanimals9.html)）。

蛤蚧（*Gekko gecko*）是一种体型较大的壁虎，个体大小会因性别和个体而异。针对另一物种 *Hemidactylus garnotii* 的垂直攀爬研究报告，其最高速度为 $0.77\,	ext{m/s}$，步频为 $15\,	ext{Hz}$。另一项研究报告壁虎典型步间隔约为 $20\,	ext{ms}$。速度和步态会随物种与实验条件变化，因此这些数值不是普遍固定值（[垂直攀爬](https://pubmed.ncbi.nlm.nih.gov/16391348/)、[趾部黏附与脱离](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)）。

壁虎趾垫通过角蛋白刚毛实现干式黏附，而非依靠液体胶水。常被引用的约 $130\,\text{kgf}$ 估算，假设一只蛤蚧约650万根刚毛同时以最大力量黏附。这是理论外推，并非证明壁虎实际能承载这一重量；实际力量取决于有多少刚毛接触表面及其朝向（[Autumn与Peattie，2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)）。

壁虎如何攀爬垂直表面，并在黏附与脱离之间迅速切换？下文将从范德华力、接触力学和趾部运动解释其机制，并区分理论力量估算与实际观察到的攀爬表现。

---

## 2. 根据实验结果评估黏附假说

关于壁虎黏附，曾提出吸附、分泌物、单纯摩擦、机械嵌合、静电力和毛细力等解释。2000年和2002年的研究检验了具体预测，但并未证明在所有表面、湿度或运动条件下，其他力都毫无作用。

2000年的研究中，一根方向正确、先受到垂直预载的刚毛，在沿表面滑动约5 μm后，平均最大黏附力为194 ± 25 μN（n=28）。研究也在光滑传感器表面测得黏附力，结果与分子间黏附相符。假设所有刚毛同时达到最大接触而推算出的整只动物力量属于外推，并非壁虎实际展示的力量。这些结果没有排除其他表面上所有可能的机械作用（[Autumn 等，2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)）。

2002年的研究比较了活体蛤蚧趾部和分离刚毛在高极化率基板上的表现。强疏水GaAs上的趾部剪切应力为0.213 ± 0.007 N/mm²，Si上为0.218 ± 0.008 N/mm²，差异不显著（P > 0.5）。这不支持毛细水桥为必要条件，并支持范德华黏附在所测条件下发挥作用；但不能排除湿度的一切次要影响（[Autumn 等，2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。

这些证据表明，单靠吸附或摩擦不足以解释观察到的黏附，分泌物也没有得到主要机制的支持。静电吸引和毛细水桥同样不是必要解释。摩擦仍可与黏附共同作用；实验并未证明粗糙表面上的机械嵌合或湿度影响在所有情况下都为零。研究支持范德华相互作用在所测条件下对干式黏附有重要贡献。

## 3. 大壁虎足底的7级多尺度分层结构与达尔奎斯特准则（Dahlquist Criterion）

范德华黏附在表面接近原子尺度时才会显著。皮肤和橡胶看起来平滑，但微观粗糙度会限制接触。实际接触面积取决于表面形貌、载荷和材料的可变形性，因此不能把某个固定百分比套用于所有皮肤或橡胶表面。

```mermaid
flowchart TD
    L1["第1级：大壁虎个体 (Gekko gecko)"] --> L2["第2级：四肢与20根脚趾（Digits）<br/>可独立进行远端向近端反向卷曲（Digital Hyperextension）"]
    L2 --> L3["第3级：趾下皮瓣／薄板（Scansors / Lamellae）<br/>每趾 15–20 片叠瓦状皮瓣 | 四足总表观面积 A₀ ≈ 220 mm²"]
    L3 --> L4["第4级：微米刚毛阵列（Setae）<br/>长 L ≈ 100 μm, 直径 d ≈ 4.2–5 μm | 密度 ~ 14,000 根/mm²（四足共约 200万–300万根）"]
    L4 --> L5["第5级：多级次生分枝（Branches）<br/>每根刚毛末端分叉为数级直径 1–2 μm 的柔性细枝"]
    L5 --> L6["第6级：纳米匙突（Spatulae）<br/>每根刚毛末端含 100–1,000 个三角形纳米小铲 | 宽 ~ 200 nm, 尖端厚仅 ~ 5 nm（四足共约 10亿–20亿个！）"]
    L6 --> L7["第7级：β-角蛋白分子链与量子偶极子<br/>在间距 D₀ ≈ 0.35 nm 处与基底产生伦敦色散引力"]
```

### 3.1 从趾下皮瓣到刚毛和匙突

每根脚趾下约有15–20片相互重叠的皮瓣；四足趾垫的可见总面积约为$220\,\text{mm}^2$。充血的血管窦和侧向肌腱网络有助于趾垫贴合毫米尺度的表面起伏。

皮瓣上密布β-角蛋白刚毛，长度约$30$–$130\,\mu\text{m}$、直径约$4.2$–$5\,\mu\text{m}$，估计密度约为每平方毫米14,000根。Autumn等人（2000）估计每只脚约有500,000根，四足约$2\times10^6$根。按面积乘以密度粗算约为$3.08\times10^6$根；总数会随计数方法而变。

每根刚毛多次分枝，末端约有100–1,000个匙突。末端匙突宽约$200\,\text{nm}$、厚约$5$–$10\,\text{nm}$，柄长约$0.5\,\mu\text{m}$。四足匙突总数估计为$2\times10^8$至$2\times10^9$。这些是研究估值，并非每只动物固定不变的数量。

### 3.2 有效弹性模量与达尔奎斯特准则：模型和测量

达尔奎斯特准则是压敏胶领域的经验参考：室温、1 Hz下约100 kPa或更低的杨氏模量与黏性相关。它不是普遍物理定律，也不是对壁虎黏附力的直接测试。

简化模型把倾斜的圆柱形刚毛视作悬臂梁，把阵列视作连续层：

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

取 E_bulk=2 GPa、r=2.1 μm、L=100 μm、s=8.5 μm、α₀=45°，模型得到约179 kPa。这是模型估算，不是实测值。Autumn 等人（2006）测得分离刚毛阵列在垂直压缩时为83 ± 4.0 kPa，沿自然拖曳方向+45°压缩时为86 ± 4.4 kPa，反向−45°压缩时为110 ± 4.7 kPa。阵列表现为刚度具有方向性的弹性固体，而非黏弹性压敏胶。研究没有证明阵列在所有方向都完全符合该准则（[Autumn 等，2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)）。

### 3.3 定量力学预算：从单个匙突到全身理论上限

- <strong>单个纳米匙突（Spatula）脱附力</strong>：$F_{\text{spatula}} \approx 10\,\text{nN}$（Huber et al., 2005 AFM实测）。
- <strong>单根刚毛（Seta，含 $100\text{–}1,000$ 个匙突）</strong>：常规拉力 $F_{\text{seta}} \approx 40\,\mu\text{N}$；在约 $15\,\mu\text{N}$ 的最大法向预载后平行拖曳 $5\,\mu\text{m}$，测得单根刚毛最大剪切黏附力为 <strong>$F_{\parallel,\text{seta, max}} = 194 \pm 25\,\mu\text{N} \approx 200\,\mu\text{N}$</strong>（Autumn et al., 2000 *Nature*）。
- <strong>四足整体的理论力估算</strong>：保守地按 $2\times10^6$ 根刚毛、每根 $40\,\mu\text{N}$ 计算，合力为 $80\,\text{N}$（约 $8.2\,\text{kgf}$）。Autumn 等人（2000）报告的每足约 $5\times10^5$ 根估算对应四足约 $2\times10^6$ 根；按最大单根剪切力 $194\pm25\,\mu\text{N}$ 取约 $200\,\mu\text{N}$，理论上限约为 $400\,\text{N}$（约 $41\,\text{kgf}$）。按面积和密度粗算（$220\,\text{mm}^2\times14{,}000\,\text{根/mm}^2$）约有 $3.08\times10^6$ 根，对应约 $616\,\text{N}$。Autumn 与 Peattie（2002）另引述一只蛤蚧约 $6.5\times10^6$ 根的估算，对应 $1{,}300\,\text{N}$。这些都是假设所有刚毛同时以理想方向接触的理论上限，并非实测承载力。

作为独立的活体测量，Irschick 等人（1996）报告 *Gekko gecko* 在近乎垂直的表面上平均附着力为 $20.04\pm1.33\,\text{N}$。实验时两只前足放在测力板上，并向下拉动蜥蜴，因此这不是四足同时工作的测量。样本中蛤蚧的平均体重为 $43.4\pm1.48\,\text{g}$。该测量应与上述理论上限区分，不能证明动物可以承载这些计算值。

---

## 4. 范德华力：从分子作用到宏观接触

壁虎匙突与玻璃或半导体表面之间的干式黏附可能包含分子间范德华作用。需要区分分子对作用与真实表面几何；以下公式属于理想化模型。

### 4.1 范德华作用的三种成分

相距 $r$ 的两个中性分子之间，范德华势通常写成基索姆（永久偶极取向）、德拜（诱导偶极）和伦敦（色散）三项之和：
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
基索姆项取决于永久偶极的热取向，德拜项来自诱导偶极。伦敦色散也能通过相关的瞬时偶极作用于非极性分子，因此对非极性的 β-角蛋白同样重要。

### 4.2 伦敦色散力的量子起源

在伦敦的简化模型中，电子云被视为频率为 $\omega_i$、极化率为 $\alpha_i$ 的耦合谐振子。基态的平均偶极矩为零，但量子涨落不为零。二阶微扰理论给出吸引势：
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 哈梅克近似与球-平面模型

1937年，哈梅克将分子对势对两个宏观物体的体积进行积分。对于半径 $R$、距平面 $D_0\ll R$ 的球形尖端，可得：
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
取 $A_H=10^{-19}\,\mathrm{J}$、$R=100\,\mathrm{nm}$、$D_0=0.35\,\mathrm{nm}$ 时，模型估算约为 $13.6\,\mathrm{nN}$。Huber 等测得单个匙突的黏附力约为 $10\,\mathrm{nN}$。两者数量级相近，但计算依赖假设的材料参数和理想化接触几何，并非直接测量或普适预测（[Huber 等（2005）](https://doi.org/10.1098/rsbl.2004.0254)）。

### 4.4 里夫希茨理论与真实表面

哈梅克的分子对求和只能近似描述致密材料中的多体电磁效应。卡西米尔–里夫希茨理论利用材料的介电响应，描述材料1和材料2隔着介质3时的相互作用。常用的一种光学近似为：
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
其中 $\varepsilon_i$ 和 $n_i$ 分别表示材料的介电响应和折射率；该近似简化了频率依赖性。一项干燥实验发现，壁虎趾部在可极化的 GaAs 与亲水 SiO$_2$ 上具有相近的剪切黏附力。干燥 PTFE 上的黏附较弱，但仅凭折射率不能确定原因；湿润 PTFE 上还观察到不同表现。因此，不能把这些结果推广到所有表面和湿度条件。

---

## 5. JKR接触力学与“接触分裂原理”（Contact Splitting Principle: Arzt, Gorb, & Spolenak, 2003）

根据<strong>Johnson-Kendall-Roberts（JKR, 1971）弹性黏附接触理论</strong>，半径为 $R$、黏附功为 $W_{\text{ad}} = \Delta\gamma$ 的单个球形接触的接触半径 $a$ 满足：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

当根号内判别式为零时发生失稳脱附，最大拉脱力（Pull-off force）<strong>正比于线性半径 $R$，而非面积 $\pi R^2$</strong>：

$$F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R$$

2003年，Arzt、Gorb与Spolenak（*PNAS* 100:10603）证明：若将半径为 $R_0$（表观面积 $A_0 = \pi R_0^2$）的单一接触垫等面积分裂为 $N$ 个半径为 $r_N = R_0 / \sqrt{N}$ 的纳米子接触，则总拉脱力为：

$$\boxed{F_{\text{total}}(N) = N \cdot \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \sqrt{N} \, F_{\text{JKR}}^{(1)}}$$

### 5.1 JKR 拉脱力的推导（Johnson、Kendall 和 Roberts，1971）

经典 Hertz 接触力学忽略表面黏附：半径为 $R$ 的弹性球在压缩载荷 $P$ 下形成半径 $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$ 的接触，但不能承受拉伸载荷。1971年，Johnson、Kendall 和 Roberts 将热力学黏附功 $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ 纳入弹性接触理论。有效模量为 $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$。

总能量包括弹性应变能、外加载荷的势能，以及形成 $\pi a^2$ 接触面积所获得的表面能 $U_S=-\pi a^2W_{\text{ad}}$。对接触半径最小化总能量，得到 JKR 平衡方程：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

即使外载荷为零（$P=0$），表面能也会形成有限接触半径 $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$。随着拉伸载荷增大（$P<0$），根号内判别式达到零时解变得不稳定：

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

因此，半球形接触的最大拉脱力为 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$。对于半径更小、刚度更高的接触，DMT 极限的系数为 $2\pi W_{\text{ad}}R$。JKR 和 DMT 都预测拉脱力与半径成正比；在中间的 Maugis–Dugdale 区域，系数会变化。因此，只有确认接触保持在同一力学区域时，才可沿用相同的缩放关系。

### 5.2 接触分割产生 $\sqrt{N}$ 放大的推导

先考虑一个表观半径为 $R_0$、投影面积 $A_0=\pi R_0^2$ 的半球形接触垫，其 JKR 拉脱力为 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$。若将相同面积分为 $N$ 个相似的半球形子接触，半径为 $r_N$，并保持面积占有率不变，则：

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

单个子接触的拉脱力降为 $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$。若 $N$ 个子接触并联并共同承载，理想总拉脱力为：

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

因此，在理想模型中，将接触分为 $10^9$ 个元素会使力放大约 $\sqrt{10^9}\approx31,623$ 倍。从几何上看，总接触周长由 $2\pi R_0$ 增至 $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$。该推导假定表观面积和表面条件相近；它不保证所有真实接触点同时承载，也不保证接触跨越不同力学区域时仍适用同一放大倍数。

### 5.3 比较性黏附结构的异速生长缩放

在等比例几何缩放下，体重 $m$ 随特征长度 $L$ 的三次方增长（$m\propto L^3$），趾垫面积则按 $A_0\propto L^2\propto m^{2/3}$ 增长。若理想 JKR 力（$F_{\text{total}}\propto\sqrt{N}R_0$）要随体重增长，就需要 $N\propto m^{4/3}$。因此，末端接触点的面密度 $\rho_A=N/A_0$ 满足：

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt、Gorb 和 Spolenak（2003）比较了多个动物类群毛状黏附结构中末端元素的密度。论文报告的拟合为 $\log N_A=13.8+0.699\log m$（$m$ 以 kg 计，$N_A$ 以 $\text{m}^{-2}$ 计，$R=0.919$），接近模型预测的 $2/3$ 斜率。论文没有报告对300个物种的测量；这是比较样本中的趋势，不是普遍定律。研究动物的末端元素直径范围为 $0.2$–$5.0\,\mu\text{m}$。该模型在其假设下联系体重与接触密度，本身并未证明特定的进化路径。

### 5.4 缺陷不敏感性与对分形粗糙表面的适应

纳米尺度的接触细分除理想化的 $\sqrt{N}$ 规律外，还涉及断裂力学问题。

1. **Tabor 参数与 JKR–DMT 转变。** 无量纲 Tabor 参数可用于区分黏附接触的不同力学区域：

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   当 $\mu_T \gg 5$ 时，接触接近 JKR 极限，$F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$；当 $\mu_T \ll 0.1$ 时，接近 DMT 极限，$F_{\text{pull}} = 2\pi W_{\text{ad}}R$。在中间的 Maugis–Dugdale 区域，系数取决于过渡参数，而该参数也随接触尺度变化。因此，跨越不同区域的接触不能直接套用同一系数或普适的 $\sqrt{N}$ 规律。

2. **接触形状敏感性与临界半径（Gao 和 Yao，2004）。** 缺陷和裂纹会集中应力，使黏附强度低于理论强度 $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0$。Gao 和 Yao 的圆柱纤维模型给出的临界半径关系为：

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   采用示例参数 $E^* \approx 2\,\text{GPa}$、$W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ 和 $\sigma_{\text{th}} \approx 30\,\text{MPa}$：

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   此临界半径取决于模型及参数，不是匙突的宽度；已报告的匙突宽度 100–200 nm 是另一种量。该结果也不能证明所有真实匙突都不会形成裂纹，或进化曾将匙突宽度调整到这个半径。

3. **分形粗糙度与层级结构。** 一些自仿射表面可用功率谱 $C(q)\propto q^{-2(1+H)}$ 近似；指数 $H$ 取决于材料和测量尺度范围。Yao 和 Gao（2006）的层级纤维理论模型在其假设下预测，多尺度结构可能提高缺陷容限。纤维本身的断裂会限制这种容限，因此该模型不保证裂纹永不扩展，也不保证真实黏附系统不会失效。

---

## 6. 方向性黏附与趾垫释放

Kendall（1975）方程描述一般弹性薄膜从刚性基底剥离时的受力，并计入薄膜伸长：

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

在此方程中，$R(\dot{c})$表示裂纹速度$\dot{c}$下单位面积的界面断裂能；它不等同于热力学黏附功，并且可能随裂纹速度变化。


这是通用薄膜模型，本身并非经过验证的壁虎趾部脱离模型。

Autumn等（2006）测量了孤立刚毛阵列和活体壁虎的趾部。平均脱离角分别为：活体趾部$25.5\pm0.2^\circ$（$N=181$）、孤立阵列$24.6\pm0.9^\circ$、孤立刚毛$30.0\pm0.27^\circ$。在测试的力范围内，黏附力随剪切力增加，而脱离角基本保持不变。因此作者否定了用宏观胶带剥离模型解释壁虎趾部脱离的假设，并提出摩擦黏附模型。趾部过伸展是释放时观察到的运动，但这并不能证明Kendall方程可预测壁虎的脱离力或脱离时间。

## 7. 干式接触自清洁与NASA太空碎片抓捕器应用

1. <strong>干式接触自清洁（Hansen & Autumn，2005）</strong>：研究使用平均半径为 $2.5\,\mu\text{m}$ 的硅铝酸盐微球。经过8次模拟接触，活体壁虎趾部平均恢复了污染所致力损失的 $35.65\%$（标准差 $34.09\%$），足以由一趾支撑体重。分离的刚毛阵列经过4次接触后，平均恢复了损失力的 $51.00\%$。关于颗粒转移到洁净基底的能量解释依赖Hamaker常数和间隙相近的假设；间隙并未测量。
2. <strong>NASA JPL仿壁虎抓手与国际空间站Astrobee测试</strong>：JPL项目页介绍了该材料在30多种航天器表面及低温真空舱中的测试。JPL于2014年的报告给出热真空测试温度为−60 °C，但未提供性能保持率。NASA于2021年另行报告了在国际空间站上使用Astrobee测试仿壁虎黏附材料的情况（[JPL项目](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)；[JPL 2014年报告](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)；[NASA的Astrobee测试报告](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)）。

## 8. 结论：跨尺度的壁虎黏附

壁虎黏附结合了分子间作用、层级结构、接触力学和行走时的动作。干燥条件下的实验支持范德华相互作用对黏附有重要贡献，但并未证明表面粗糙度、湿度或其他环境因素在所有情况下都可忽略。

采用假设参数时，球-平面 Hamaker 模型给出单个匙突约 13.6 nN 的示例估值。Huber 等用 AFM 测得单个匙突约 10 nN 的附着力；二者数量级相符，但不表示模型复现了真实接触。刚毛阵列的有效模量随加载方向而变；约 100 kPa 的 Dahlquist 值是压敏胶的经验参考，不是普遍保证。在总面积固定的理想化 JKR 模型中，将接触分为 N 个较小接触，拉脱力按 √N 缩放；这不能证明所有真实匙突会同时承载，也不能给出动物最大承载力。实验观察到随剪切力变化的摩擦黏附、释放时趾部过伸展，以及特定条件下的接触自清洁。Kendall 薄膜剥离方程是一般模型，并非壁虎脱离力或脱离时间的实测定律。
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

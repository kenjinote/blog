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

亚里士多德（公元前384—322年）在《动物志》第九卷第九章中描述了一只啄木鸟沿树上下攀行，甚至头朝下，并将其与“壁虎”作比较。该段的主语是啄木鸟，并非直接描述壁虎倒挂奔跑。本文将其作为古代的比较说法介绍（[《动物志》第九卷第九章英译](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)）。

蛤蚧（*Gekko gecko*）是一种体型较大的壁虎，个体大小会因性别和个体而异。针对另一物种 *Hemidactylus garnotii* 的垂直攀爬研究报告，其最高速度为 $0.77\,\text{m/s}$，步频为 $15\,\text{Hz}$。另一项研究报告壁虎典型步间隔约为 $20\,\text{ms}$。速度和步态会随物种与实验条件变化，因此这些数值不是普遍固定值（[垂直攀爬](https://pubmed.ncbi.nlm.nih.gov/16391348/)、[趾部黏附与脱离](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)）。

壁虎趾垫通过角蛋白刚毛实现干式黏附，而非依靠液体胶水。常被引用的约 $130\,\text{kgf}$ 估算，假设一只蛤蚧约650万根刚毛同时以最大力量黏附。这是理论外推，并非证明壁虎实际能承载这一重量；实际力量取决于有多少刚毛接触表面及其朝向（[Autumn与Peattie，2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)）。

壁虎如何攀爬垂直表面，并在黏附与脱离之间迅速切换？下文将从范德华力、接触力学和趾部运动解释其机制，并区分理论力量估算与实际观察到的攀爬表现。

---

## 2. 根据实验结果评估黏附假说

关于壁虎黏附，曾提出吸盘、分泌物、单纯摩擦、机械嵌合、静电力和毛细力等解释。2000年和2002年的研究检验了具体预测，但并未证明在所有表面、湿度或运动条件下，其他力都毫无作用。

2000年的研究中，一根方向正确、先受到垂直预载的刚毛，在沿表面滑动约5 μm后，平均最大黏附力为194 ± 25 μN（n=28）。研究也在光滑传感器表面测得黏附力，结果与分子间黏附相符。假设所有刚毛同时达到最大接触而推算出的整只动物力量属于外推，并非壁虎实际展示的力量。这些结果没有排除其他表面上所有可能的机械作用（[Autumn 等，2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)）。

2002年的研究比较了活体蛤蚧趾部和分离刚毛在高极化率基板上的表现。强疏水GaAs上的趾部剪切应力为0.213 ± 0.007 N/mm²，Si上为0.218 ± 0.008 N/mm²，差异不显著（P > 0.5）。这不支持毛细水桥为必要条件，并支持范德华黏附在所测条件下发挥作用；但不能排除湿度的一切次要影响（[Autumn 等，2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。

这些证据表明，单靠吸盘或摩擦不足以解释观察到的黏附，分泌物也没有得到主要机制的支持。静电吸引和毛细水桥同样不是必要解释。摩擦仍可与黏附共同作用；实验并未证明粗糙表面上的机械嵌合或湿度影响在所有情况下都为零。研究支持范德华相互作用在所测条件下对干式黏附有重要贡献。

## 3. 大壁虎足底的多尺度层级结构（从宏观到纳米）

如果范德华力存在于所有物质之间，为什么人不能把手掌按在玻璃墙上，像壁虎一样黏住？

当表面彼此接近到原子尺度时，范德华黏附才会变得重要。皮肤和橡胶肉眼看起来平滑，但微观粗糙度会限制接触。实际接触面积取决于表面形貌、载荷和材料的可变形性，因此不能把一个固定比例套用于所有皮肤或橡胶表面。

```mermaid
flowchart TD
    L1["大壁虎<br/>(Gekko gecko)"] --> L2["趾下薄板<br/>四足 · 20个脚趾<br/>每趾约15–20片"]
    L2 --> L3["刚毛<br/>(Setae)"]
    L3 --> L4["层级分枝<br/>中间枝直径<br/>约1–2 μm"]
    L4 --> L5["纳米匙突"]
    L5 --> L6["β-角蛋白链<br/>量子偶极<br/>D₀：约0.3–0.4 nm<br/>伦敦力吸引<br/>基底原子"]
```

这一层级结构连接了趾下薄板、刚毛、分枝结构和匙突。图中将它们归为较宽泛的结构类别；不同研究和模型对分枝层数的计数方式可能不同。


Russell等人（2026）采用由肌腱界定的LDT边界，并外推估计全部20趾的趾垫总面积为402 mm²、刚毛茎约573万根、匙突末端超过23.3亿个。这些是基于样本的估算，并非对整只动物的直接计数；与旧估值的差异也取决于趾垫边界定义和外推方法（[Russell等，2026](https://doi.org/10.1111/joa.70251)）。

在肌腱界定的LDT区域，该研究记录的刚毛茎密度约为16,000–24,000根/mm²，并且沿趾垫位置而变化。

该区域报告的刚毛长度约为50–130 μm，基部直径为3.5–4.5 μm。这些是肌腱界定的LDT区域测量值，并非适用于每根刚毛的普遍尺寸。

### 3.1 从趾下皮瓣到刚毛和匙突

每根脚趾下约有15–20片相互重叠的皮瓣；早期按投影面积估算的四足趾垫总面积约为$220\,\text{mm}^2$。充血的血管窦和侧向肌腱网络有助于趾垫贴合毫米尺度的表面起伏。

皮瓣上密布细小刚毛，长度约$30$–$130\,\mu\text{m}$、直径约$4.2$–$5\,\mu\text{m}$，估计密度约为每平方毫米14,000根。Autumn等人（2000）估计每只脚约有500,000根，四足约$2\times10^6$根。按面积乘以密度粗算约为$3.08\times10^6$根；总数会随计数方法而变。

每根刚毛多次分枝，末端约有100–1,000个匙突。末端匙突宽约$200\,\text{nm}$、厚约$5$–$10\,\text{nm}$，柄长约$0.5\,\mu\text{m}$。早期外推估计四足匙突末端总数为$2\times10^8$至$2\times10^9$；采用不同趾垫边界的新估值见上文。这些是研究估值，并非每只动物固定不变的数量。

Russell等人（2026）估计，在肌腱界定的LDT区域内，每根刚毛约有250–560个匙状末端，数量从趾垫近端向远端增加。由于难以把单根刚毛的末端分离出来逐个计数，这一估值也是近似值。

### 3.2 有效弹性模量与达尔奎斯特准则：模型和测量

达尔奎斯特准则是压敏胶领域的经验参考：室温、1 Hz下约100 kPa或更低的杨氏模量与初粘性相关。它不是普遍物理定律，也不是对壁虎黏附力的直接测试。

简化模型把倾斜的圆柱形刚毛视作悬臂梁，把阵列视作连续层：

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

取 E_bulk=2 GPa、r=2.1 μm、L=100 μm、s=8.5 μm、α₀=45°，模型得到约179 kPa。这是模型估算，不是实测值。Autumn 等人（2006）测得分离刚毛阵列在垂直压缩时为83 ± 4.0 kPa，沿自然拖曳方向+45°压缩时为86 ± 4.4 kPa，反向−45°压缩时为110 ± 4.7 kPa。阵列表现为刚度具有方向性的弹性固体，而非黏弹性压敏胶。研究没有证明阵列在所有方向都完全符合该准则（[Autumn 等，2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)）。

### 3.3 单根刚毛测量与整只动物的理论外推

在2000年发表于 *Nature* 的论文中，Autumn、Liang（Y. A. Liang）、Kenny和Full使用了半导体微加工制造的高灵敏度双轴压阻式MEMS悬臂传感器。他们首次直接测量了用镊子分离出的单根刚毛所产生的黏附力。

- <strong>单根刚毛的最大剪切黏附力（平行于表面的力）：</strong>施加小的法向预载后，将刚毛沿表面拖动约$5\,\mu\text{m}$。测得最大力为$F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$（约$200\,\mu\text{N} \approx 20\,\text{mgf}$）。
- <strong>单根刚毛的法向拉脱黏附力：</strong>Autumn等人（2002）将分离出的单根刚毛接触MEMS悬臂梁后再拉开，测得约$40\,\mu\text{N}$的法向黏附力。这不是初始剪切力，也不同于沿表面滑动约$5\,\mu\text{m}$后测得的最大剪切力。
- <strong>四足法向拉脱黏附力的理论外推（取决于刚毛数量估算）</strong>:若$F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$且四足共有$2 \times 10^6$根刚毛，则乘积为：
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (约8.2\,\text{kgf})$$
  Autumn等人（2000）估计每足约有500,000根刚毛，四足约200万根。若每根刚毛同时产生$200\,\mu\text{N}$的最大剪切力，理论上限为：
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{根/足} \times 4\,\text{足}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (约41\,\text{kgf})$$
  Autumn与Peattie（2002）另有一项估算：一只蛤蚧约有$6.5 \times 10^6$根刚毛；在相同假设下可得$1{,}300\,\text{N}$（约$133\,\text{kgf}$）。文献中的刚毛数量估算并不相同。这些都是理论数值，假设所有刚毛同时以最佳方向接触表面，并非实测载荷。
- <strong>如何理解简单的力比较：</strong>质量为$50\,\text{g}$的动物重约$0.5\,\text{N}$。若每根刚毛产生$200\,\mu\text{N}$的最大剪切力，按算术约2,500根刚毛可合计达到这一数值。这不是实测安全系数或接触数量；它假设各力方向一致并可相加。约$40\,\mu\text{N}$的法向拉脱黏附力方向不同，不计作支撑体重的剪切力。

## 4. 范德华力：从分子作用到宏观接触

壁虎匙突与玻璃或半导体表面之间的干式黏附可能包含分子间范德华作用。需要区分分子对作用与真实表面几何；以下公式属于理想化模型。

### 4.1 范德华作用的三种成分

1873年，荷兰物理学家约翰内斯·范德瓦耳斯（Johannes Diderik van der Waals，1910年诺贝尔物理学奖得主）在真实气体状态方程 $\left(P + \frac{a}{V_m^2}\right)(V_m - b) = RT$ 中引入参数 $a$，表示电中性分子之间也存在普遍的吸引作用。此后，Keesom（1915）、Debye（1920）和Fritz London（1930）的研究表明，距离为 $r$ 的两个中性分子之间的范德华势可写成三个与距离六次方成反比的吸引项之和：

$$U_{\text{vdW}}(r) = -\frac{C_{\text{total}}}{r^6} = -\frac{C_{\text{Keesom}} + C_{\text{Debye}} + C_{\text{London}}}{r^6}$$

$r^{-6}$ 形式适用于非迟延区域，即分子间距远小于特征电子跃迁波长的情况。当间距远大于这些波长时，迟延效应会使渐近距离依赖关系变为 $r^{-7}$（卡西米尔–波尔德相互作用）。

1. <strong>基索姆取向作用（永久偶极—永久偶极）</strong>：具有永久电偶极矩 $p_1,p_2$ 的极性分子（如水分子）在温度 $T$ 下热运动时，统计上更倾向于形成吸引取向：
   $$U_{\text{Keesom}}(r) = -\frac{2}{3 k_B T} \frac{p_1^2 p_2^2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Keesom}} = \frac{2 p_1^2 p_2^2}{3 (4\pi\varepsilon_0)^2 k_B T}$$
2. <strong>德拜诱导作用（永久偶极—诱导偶极）</strong>：一个分子的永久偶极 $p_1$ 产生电场，在另一分子的极化率 $\alpha_2$ 中诱导出偶极（反向作用亦然）：
   $$U_{\text{Debye}}(r) = -\frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Debye}} = \frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2}$$
3. <strong>伦敦色散作用（瞬时量子偶极—诱导偶极）</strong>：壁虎刚毛以角蛋白为基础，但不能把其最外层表面简单视为均一的非极性β-角蛋白。表面敏感研究报告了匙突上的有序纳米级薄脂质膜，而分子层面的表面化学仍在研究中（Rasmussen et al., 2022; Holler et al., 2022）。活体壁虎趾端虽表现出强疏水性，但对强疏水和亲水的可极化表面具有相近的黏附表现（Autumn et al., 2002）。对假设的非极性分子对，永久偶极相关的Keesom项和Debye项为零，但伦敦色散仍可存在；这并不能证明壁虎黏附完全由伦敦作用产生。
### 4.2 伦敦色散力的量子力学推导（耦合谐振子的二阶微扰论）

设两个中性原子（或分子）1和2相距 $r$。按照德鲁德（Drude）模型，可将每个分子的电子云（电荷为 $-e$、有效质量为 $m_e$）近似为受原子核束缚、以角频率 $\omega_1$、$\omega_2$ 作三维各向同性谐振动的体系。静电场 $\mathbf{E}$ 中的电子极化率 $\alpha_i$ 定义为诱导偶极矩 $\mathbf{p}_{\text{ind}}=\alpha_i\mathbf{E}$（也可用极化体积 $\alpha_i'=\alpha_i/(4\pi\varepsilon_0)$ 表示）。由胡克定律 $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$ 可得 $\alpha_i=\frac{e^2}{m_e\omega_i^2}$。

两分子尚未相互作用时，未微扰哈密顿量为：

$$\hat{H}_0 = \sum_{i=1,2} \left( \frac{\hat{\mathbf{p}}_i^2}{2m_e} + \frac{1}{2} m_e \omega_i^2 \hat{\mathbf{u}}_i^2 \right)$$

在基态 $|0,0\rangle$ 中，电子位移的期望值为零，因此时间平均的永久偶极矩也为零：

$$\langle 0 | e\hat{\mathbf{u}}_i | 0 \rangle = \mathbf{0}$$

但海森堡不确定性原理（$\Delta x\Delta p_x\geq\hbar/2$）意味着电子在基态也不会静止，而具有零点能量 $E_0=\frac{3}{2}\hbar\omega_i$ 并持续发生量子涨落。因此，偶极矩平方的平均值（方差）并不为零：

$$\langle 0 | (e\hat{\mathbf{u}}_i)^2 | 0 \rangle = \frac{3 e^2 \hbar}{2 m_e \omega_i} \neq 0$$

分子1的电子云在某一瞬间涨落，会产生瞬时偶极矩 $\mathbf{p}_1=e\mathbf{u}_1$。它在距离 $r$（取为 $z$ 轴方向）处产生随 $1/r^3$ 衰减的偶极电场，使分子2的电子云同步偏移并形成诱导偶极矩 $\mathbf{p}_2=e\mathbf{u}_2$。两个瞬时偶极之间的静电相互作用哈密顿量为：

$$\hat{V}_{\text{dd}} = \frac{e^2}{4\pi\varepsilon_0 r^3} \left( \hat{x}_1 \hat{x}_2 + \hat{y}_1 \hat{y}_2 - 2\hat{z}_1 \hat{z}_2 \right)$$

由对称性可知，一阶微扰能量为零：

$$\Delta E^{(1)} = \langle 0, 0 | \hat{V}_{\text{dd}} | 0, 0 \rangle = 0$$

接着计算二阶微扰能量 $\Delta E^{(2)}$。基态到两个分子同时进入第一激发态 $|1_x,1_x\rangle$、$|1_y,1_y\rangle$、$|1_z,1_z\rangle$ 的跃迁矩阵元为 $\langle 1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$；方向因子的平方和为 $1^2+1^2+(-2)^2=6$。代入后能量变化为负值，即表现为吸引：

$$\Delta E^{(2)} = -\sum_{(n_1, n_2) \neq (0,0)} \frac{|\langle n_1, n_2 | \hat{V}_{\text{dd}} | 0, 0 \rangle|^2}{E_{n_1, n_2}^{(0)} - E_{0,0}^{(0)}} = -\frac{6 e^4}{(4\pi\varepsilon_0)^2 r^6} \frac{\hbar}{2 m_e \omega_1} \frac{\hbar}{2 m_e \omega_2} \frac{1}{\hbar(\omega_1 + \omega_2)}$$

代入 $\frac{e^2}{m_e\omega_i^2}=\alpha_i$（以高斯单位或极化体积表示时，$4\pi\varepsilon_0\alpha_i'=\frac{e^2}{m_e\omega_i^2}$），可得到伦敦色散势：

$$U_{\text{London}}(r) = -\frac{3}{2} \frac{\hbar \omega_1 \omega_2}{\omega_1 + \omega_2} \frac{\alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6}$$

当两种材料的特征激发能（第一电离能 $I\approx\hbar\omega_0\sim10\,\text{eV}$）接近，即 $\omega_1\approx\omega_2=\omega_0$ 时，公式简化为：

$$U_{\text{London}}(r) = -\frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{London}} = \frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2}$$

该式表明，伦敦色散力是与普朗克常数 $\hbar$ 成正比的量子效应；即使温度趋近绝对零度，零点涨落仍然存在。它描述了有电子、可极化物质之间的色散吸引贡献；宏观表面的实际黏附还取决于材料、间距和接触几何，需与后文的界面模型一并理解。

### 4.3 哈梅克（Hamaker，1937）的体积积分与宏观物体黏附力公式

分子对势 $U(r)=-C/r^6$ 会随距离六次方迅速衰减，但宏观物体（例如匙突尖端与玻璃基板）每单位体积含有约 $\rho_1,\rho_2\approx3\times10^{28}\,\text{个/m}^3$ 的大量分子。1937年，荷兰物理学家Hugo C. Hamaker通过体积积分，计算了半无限平面基板（数密度 $\rho_2$）与曲率半径为 $R$、数密度为 $\rho_1$ 的球体之间的总范德华吸引力；球体距基板的最小间隙为 $D_0$，且 $R\gg D_0$。

1. <strong>单个分子与半无限平面基板的相互作用：</strong>
   对于距基板表面垂直距离为 $z$ 的一个分子，将它与基板内所有分子间的 $-C/r^6$ 势按柱坐标 $(\rho_{\text{cyl}},\phi,z')$ 积分。三维体积积分使距离六次方规律转为距离三次方规律：
   $$U_{\text{mol-plane}}(z) = -\int_z^\infty dz' \int_0^\infty \frac{C \rho_2}{\left(\rho_{\text{cyl}}^2 + z'^2\right)^3} 2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}} = -\frac{\pi C \rho_2}{6z^3}$$
2. <strong>半径为 $R$ 的球体（匙突尖端模型）与平面基板的相互作用（Derjaguin近似）：</strong>
   将最小间距为 $D_0$ 的球体分解为与基板平行的薄圆盘切片，在高度 $z=D_0+h$ 处其微小体积约为 $dV(h)\approx2\pi R h\,dh$。积分后，势能与间隙 $D_0$ 成反比：
   $$U_{\text{sphere-plane}}(D_0) = -\frac{\pi^2 C \rho_1 \rho_2 R}{6D_0} = -\frac{A_H R}{6D_0}$$
   比例常数 $A_H$ 称为<strong>哈梅克常数</strong>：
   $$A_H \equiv \pi^2 C \rho_1 \rho_2 \approx (0.4\sim4.0)\times10^{-19}\,\text{J} \quad (\text{典型值：}A_H\approx10^{-19}\,\text{J}=100\,\text{zJ})$$
3. <strong>匙突尖端的范德华吸引力 $F_{\text{vdW}}(D_0)$：</strong>
   对球—平面势能关于间隙 $D_0$ 求导，可得球形匙突尖端与平面基板之间吸引力的大小：
   $$|F_{\text{vdW}}(D_0)| = \left| -\frac{\partial U_{\text{sphere-plane}}(D_0)}{\partial D_0} \right| = \frac{A_H R}{6D_0^2}$$
   面积为 $A$ 的平行平板之间，单位面积的范德华压力（黏附应力）为：
   $$P_{\text{vdW}}(D_0) = \frac{A_H}{6\pi D_0^3}$$
   将两平面从间隙 $D_0$ 拉开至无穷远所需的单位面积功（热力学黏附功 $W_{\text{ad}}=2\gamma$），可由压力积分得到：
   $$W_{\text{ad}} = \int_{D_0}^{\infty} P_{\text{vdW}}(D)\,dD = \int_{D_0}^{\infty} \frac{A_H}{6\pi D^3}\,dD = \frac{A_H}{12\pi D_0^2}$$
   取 $A_H=1.0\times10^{-19}\,\text{J}$、$D_0=0.35\,\text{nm}$，可得 $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$，表面能 $\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$。理论最大拉伸黏附应力（理论黏附强度 $\sigma_{\text{th}}$）可由Lennard–Jones 6–12势 $w(D)=-\frac{A_H}{12\pi D_0^2}\left[(\frac{D_0}{D})^2-\frac14(\frac{D_0}{D})^8\right]$ 的拐点 $D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$ 估算：
   $$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa} \quad (\text{约600个大气压})$$
   这是理想模型给出的局部理论值，不应直接当作整个脚垫的实测承载能力。

<strong>数值例：计算一个壁虎匙突的范德华吸引力</strong>

将壁虎匙突的估计参数代入球—平面模型：
- 哈梅克常数：$A_H\approx1.0\times10^{-19}\,\text{J}$（角蛋白与玻璃/二氧化硅之间的典型估值）
- 尖端有效曲率半径：$R\approx100\,\text{nm}=1.0\times10^{-7}\,\text{m}$
- 原子尺度接触间距：$D_0\approx0.35\,\text{nm}=3.5\times10^{-10}\,\text{m}$

$$F_{\text{vdW, 1 spatula}} = \frac{(1.0 \times 10^{-19}\,\text{J}) \times (1.0 \times 10^{-7}\,\text{m})}{6 \times (3.5 \times 10^{-10}\,\text{m})^2} = \frac{1.0 \times 10^{-26}}{7.35 \times 10^{-19}} \approx 1.36 \times 10^{-8}\,\text{N} = 13.6\,\text{nN}$$

Huber等人（2005，*Biology Letters*）报告，AFM测得单个匙突的黏附力约为$10\,\text{nN}$。这里的$13.6\,\text{nN}$是把假设的哈梅克常数、尖端半径和间距代入球—平面模型所得的估算；数量级相近仅说明数值尺度一致，并不表示计算复现了真实接触形状或环境条件。假定全部匙突同时承载后再简单求和，也不能预测真实足部的支撑力。

### 4.4 里夫希茨理论与真实表面

哈梅克的分子对求和只能近似描述致密材料中的多体电磁效应。卡西米尔–里夫希茨理论利用材料的介电响应，描述材料1和材料2隔着介质3时的相互作用。常用的一种光学近似为：
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$

第一项近似零频率下的静电与极性贡献（Keesom、Debye）；第二项近似光学色散作用（London），采用主要电子吸收频率 $\omega_e\approx3\times10^{16}\,\text{rad/s}$。这两个项构成的近似简化了频率依赖性，并不能替代三个介质完整的介电响应。因此，仅凭折射率无法唯一预测实际黏附力。

该框架提出了可能的机制，而实验结论仅适用于实际测试的条件：

1. <strong>疏水性 GaAs 上为何可能发生黏附？</strong>GaAs 会排斥水，但其可见光折射率较高，约为 $n_2\approx3.3\text{–}3.8$。在光学近似中，这种差异可能对 London 色散项有所贡献。这只是模型解释。Autumn 等人（2002）比较的是 GaAs 与 Si，而不是 GaAs 与玻璃；他们测得壁虎趾部在 GaAs 上的剪切应力为 $0.213\pm0.007\,\text{N/mm}^2$，在 Si 上为 $0.218\pm0.008\,\text{N/mm}^2$，差异不显著（$P>0.5$；[原始研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。
2. <strong>干燥 PTFE 上为何黏附较弱？</strong>已有研究报告干燥 PTFE 上的黏附较弱。较低的折射率和极化响应可能有所影响，但不能据此单独确定原因。Stark 等人（2013）在整只壁虎的测试中发现，干燥 PTFE 上的剪切黏附较弱，而水下 PTFE 上较强（[原始研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/)；[2015 年研究](https://doi.org/10.1098/rsif.2015.0464)）。
3. <strong>水下黏附会如何变化？</strong>介质 3 从空气换成水时，介电响应和界面能也会改变。Stark 等人（2013）报告，亲水表面上的水下剪切黏附低于干燥状态；中等润湿性或疏水测试表面上未见差异；PTFE 上的水下黏附则更强。2014 年的研究考察了超疏水趾垫周围的空气层（plastron）是否会将水从界面排开（[原始研究](https://pubmed.ncbi.nlm.nih.gov/24944119/)）。这些结果表明水下黏附取决于表面和测试条件，并未证明所有疏水表面都具有相同机制或黏附强度。

可见光折射率只是判断色散相互作用的粗略指标。若不考虑三个介质各自随频率变化的介电响应，就无法唯一地按表面对 Hamaker 常数或黏附力进行排序。GaAs/Si 测量以及 PTFE 干燥和水下的结果，都不能确定精确的 Hamaker 常数或滑移的唯一原因。


## 5. 接触分割为何可能增强黏附：JKR接触力学与接触分割原理

下面讨论用于解释接触分割为何可能有利于黏附的接触力学。若趾垫的总表观面积 $A_0$ 保持不变，为什么还要把它分散到如此多的纳米级匙突上？早期估算认为四只脚上约有十亿至二十亿个匙突。

顺应墙面的微观粗糙度是一个几何原因。另一个依据是Arzt、Gorb和Spolenak（2003）的理想化结果：在总面积固定且各接触相似的假设下，把面积分成 $N$ 个接触，理论总剥离力可按 $\sqrt{N}$ 增长。这个关系依赖模型假设，并不表示现实中所有匙突都会同时承载。

### 5.1 JKR 拉脱力的推导（Johnson、Kendall 和 Roberts，1971）

经典 Hertz 接触力学忽略表面黏附：半径为 $R$ 的弹性球在压缩载荷 $P$ 下被压向平面基底，形成半径为 $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$ 的接触。Hertz 理论忽略表面黏附，因此不能承受拉伸载荷，并预测拉脱力为零。1971年，Kenneth L. Johnson、Kevin Kendall 和 Alan D. Roberts 在 Griffith 断裂力学框架下，将热力学黏附功 $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ 纳入弹性接触理论（*Proc. R. Soc. Lond. A* 324:301–313）。范德华接触在此采用估算式 $W_{\text{ad}}\approx A_H/(12\pi D_0^2)\approx30\text{–}60\,\text{mJ/m}^2$。有效模量为 $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$。

总能量包括弹性应变能、外加载荷的势能，以及形成 $\pi a^2$ 接触面积所获得的表面能 $U_S=-\pi a^2W_{\text{ad}}$。对接触半径最小化总能量，得到 JKR 平衡方程：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

即使外载荷为零（$P=0$），表面能也会形成有限接触半径 $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$。随着拉伸载荷增大（$P<0$），根号内判别式达到零时解变得不稳定：

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

因此，球形接触的最大拉脱力为 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$。对于半径更小、刚度更高的接触，DMT 极限的系数为 $2\pi W_{\text{ad}}R$。JKR 和 DMT 都预测拉脱力与半径成正比；在中间的 Maugis–Dugdale (1992) 区域，系数会变化。因此，只有确认接触保持在同一力学区域时，才可沿用相同的缩放关系。

### 5.2 接触分割产生 $\sqrt{N}$ 放大的推导

先考虑一个表观半径为 $R_0$、投影面积 $A_0=\pi R_0^2$ 的球形接触垫，其 JKR 拉脱力为 $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$。若将相同面积分为 $N$ 个相似的球形子接触，半径为 $r_N$，并保持面积占有率不变，则：

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

单个子接触的拉脱力降为 $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$。若 $N$ 个子接触并联并共同承载，理想总拉脱力为：

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

因此，在理想模型中，将接触分为 $10^9$ 个元素会使力放大约 $\sqrt{10^9}\approx31,623$ 倍。从几何上看，总接触周长由 $2\pi R_0$ 增至 $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$。该推导假定表观面积和表面条件相近；它不保证所有真实接触点同时承载，也不保证接触跨越不同力学区域时仍适用同一放大倍数。

例如，$N=100$ 时理想放大倍数为 $\sqrt{100}=10$；$N=10\,000$ 时为 $\sqrt{10^4}=100$。

### 5.3 比较性黏附结构的异速生长缩放

在等比例几何缩放下，体重 $m$ 随特征长度 $L$ 的三次方增长（$m\propto L^3$），趾垫面积则按 $A_0\propto L^2\propto m^{2/3}$ 增长。若理想 JKR 力（$F_{\text{total}}\propto\sqrt{N}R_0$）要随体重增长，就需要 $N\propto m^{4/3}$。因此，末端接触点的面密度 $\rho_A=N/A_0$ 满足：

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt、Gorb 和 Spolenak（2003）比较了多个动物类群毛状黏附结构中末端元素的密度。论文报告的拟合为 $\log N_A=13.8+0.699\log m$（$m$ 以 kg 计，$N_A$ 以 $\text{m}^{-2}$ 计，$R=0.919$），接近模型预测的 $2/3$ 斜率。论文没有报告对300个物种的测量；这是比较样本中的趋势，不是普遍定律。研究动物的末端元素直径范围为 $0.2$–$5.0\,\mu\text{m}$。该模型在其假设下联系体重与接触密度，本身并未证明特定的进化路径。

### 5.4 缺陷不敏感性与对分形粗糙表面的适应

纳米尺度的接触细分除理想化的 $\sqrt{N}$ 规律外，还涉及断裂力学问题。
这里讨论的纳米尺度接触半径约为 $r_N \approx 50\text{–}100\,\text{nm}$.

1. **Tabor 参数与 JKR–DMT 转变。** 无量纲 Tabor 参数可用于区分黏附接触的不同力学区域：

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   当 $\mu_T \gg 5$ 时，接触接近 JKR 极限，$F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$；当 $\mu_T \ll 0.1$ 时，接近 DMT 极限，$F_{\text{pull}} = 2\pi W_{\text{ad}}R$。在中间的 Maugis–Dugdale 区域，系数取决于过渡参数，而该参数也随接触尺度变化。因此，跨越不同区域的接触不能直接套用同一系数或普适的 $\sqrt{N}$ 规律。

2. **接触形状敏感性与临界半径（Gao 和 Yao，2004）。** 缺陷和裂纹会集中应力，使黏附强度低于理论强度 $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$。Gao 和 Yao 的圆柱纤维模型给出的临界半径关系为：

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   采用示例参数 $E^* \approx 2\,\text{GPa}$、$W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ 和 $\sigma_{\text{th}} \approx 30\,\text{MPa}$：

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   此临界半径取决于模型及参数，不是匙突的宽度；已报告的匙突宽度 100–200 nm 是另一种量。该结果也不能证明所有真实匙突都不会形成裂纹，或进化曾将匙突宽度调整到这个半径。

3. **分形粗糙度与层级结构。** 一些自仿射表面可用功率谱 $C(q)\propto q^{-2(1+H)}$ 近似；指数 $H$ 取决于材料和测量尺度范围。Yao 和 Gao（2006）的层级纤维理论模型在其假设下预测，多尺度结构可能提高缺陷容限。纤维本身的断裂会限制这种容限，因此该模型不保证裂纹永不扩展，也不保证真实黏附系统不会失效。

---

## 6. 方向性黏附与趾垫释放


### 6.1 Kendall 弹性薄膜剥离方程（1975）：一般模型

Kendall（1975）方程描述一般弹性薄膜从刚性基底剥离时的受力，并计入薄膜伸长：

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

在此方程中，$R(\dot{c})$表示裂纹速度$\dot{c}$下单位面积的界面断裂能；它不等同于热力学黏附功，并且可能随裂纹速度变化。

设剥离前沿前进 $\Delta x$（$b$为宽度、$d$为厚度、$E$为弹性模量），各能量项为：
1. 形成新界面的能量: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. 储存的弹性应变能: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. 外力所做的功: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
将能量平衡 $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$ 两边除以 $b\Delta x$，即可得到上式。这是一般薄膜模型的推导，不是壁虎趾部模型。


这是通用薄膜模型，本身并非经过验证的壁虎趾部脱离模型。

在一般薄膜模型的极限情形下，当 $\theta\to0$ 时，几何项消失，弹性伸长决定所需的力。若忽略伸长，则有 $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$。这些理想化极限不能定量描述壁虎趾部或刚毛的脱离。

### 6.2 摩擦黏附与实测脱离角

Autumn等（2006）测量了孤立刚毛阵列和活体壁虎的趾部。平均脱离角分别为：活体趾部$25.5\pm0.2^\circ$（$N=181$）、孤立阵列$24.6\pm0.9^\circ$、孤立刚毛$30.0\pm0.27^\circ$。在测试的力范围内，黏附力随剪切力增加，而脱离角基本保持不变。因此作者否定了用宏观胶带剥离模型解释壁虎趾部脱离的假设，并提出摩擦黏附模型。趾部过伸展是释放时观察到的运动，但这并不能证明Kendall方程可预测壁虎的脱离力或脱离时间。

```mermaid
flowchart TD
    subgraph Attach["附着：依赖剪切力的摩擦黏附"]
        A1["趾垫接触基底"] --> A2["刚毛阵列沿其自然弯曲方向受剪"]
        A2 --> A3["黏附力随剪切力增加"]
    end
    subgraph Detach["释放：观察到的趾部过伸展"]
        D1["释放时趾部过伸展"] --> D2["平均脱离角：活体趾部 25.5 ± 0.2°"]
        D2 --> D3["分离阵列：24.6 ± 0.9°；分离刚毛：30.0 ± 0.27°"]
    end
    Attach --> Detach
```

## 7. 干式接触自清洁与NASA太空碎片抓捕器应用


### 7.1 接触式干燥自清洁（Hansen & Autumn，2005）

Hansen和Autumn用平均半径为 $2.5\,\mu\text{m}$ 的硅铝酸盐微球污染活体壁虎趾部和分离的刚毛阵列，随后测量它们反复接触洁净玻璃时的剪切力。经过8次模拟步行，活体趾部平均恢复了污染造成力损失的 $35.65\%$（标准差 $34.09\%$），足以由一趾支撑动物体重。分离的刚毛阵列经过4次模拟接触后，平均恢复了损失力的 $51.00\%$（标准差 $23.64\%$）。

作者比较了球形颗粒与壁面、以及颗粒与铲状末端之间的相互作用能。在颗粒半径 $R_p=2.5\,\mu\text{m}$、铲状末端曲率半径 $R_s=0.1\,\mu\text{m}$ 的模型中，若要使颗粒更难从铲状末端而非壁面脱离，需要超过26个铲状末端同时接触；这一估计假设Hamaker常数和间隙距离相近。若常数相差最多两倍，阈值为13个接触。间隙距离没有测量；作者指出，实际接触同一颗粒的铲状末端相对较少。因此，颗粒转移到洁净基底的解释仍基于模型。在作者对最远端板层上半径为 $2.5\,\mu\text{m}$ 的颗粒、步频为30 Hz的估算中，作用于颗粒的惯性力比单个铲状末端的黏附力小两个数量级以上。因此，仅靠足部运动无法解释基本清洁机制。趾部过伸展等动作仍可能通过滑动或滚动颗粒来帮助清除；基本过程则需要用颗粒与基底之间的相互作用来解释。

### 7.2 仿壁虎黏附材料与太空抓手

1. <strong>微加工柱（Geim等，2003）</strong>：Andre Geim及同事制作了聚酰亚胺微柱，并演示了一个小型蜘蛛侠玩偶黏附在玻璃上的情况。

2. <strong>人体攀爬玻璃墙（Hawkes等，2015）</strong>：Stanford研究人员将仿壁虎黏附垫与载荷分配机构结合，使一名70 kg的人以每只手约 $140\,\text{cm}^2$ 的黏附面积攀爬垂直玻璃墙（[研究论文](https://doi.org/10.1098/rsif.2014.0675)）。另据JPL，零重力飞机测试中漂浮目标以“近乎为零的力”释放；这是机构的描述，并非实测力恰好为零（[JPL项目](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)）。在另一项DARPA Z-Man演示中，一名约99 kg的攀爬者上下攀爬约7.6 m高的玻璃墙，并在一次试验中额外携带约23 kg载荷（[DARPA报告](https://www.darpa.mil/news/2014/z-man-program-demonstration)）。

3. <strong>碳纳米管阵列（Qu等，2008）</strong>：顶部弯曲并缠结的垂直排列碳纳米管产生了接近 $100\,\text{N/cm}^2$ 的剪切黏附力，而法向黏附力弱得多，因而更容易剥离。论文摘要称这一剪切值接近壁虎足部的10倍（[研究论文](https://doi.org/10.1126/science.1159503)）。

4. <strong>NASA JPL抓手与国际空间站Astrobee</strong>：JPL报告称，该黏附材料在30多种航天器表面以及 $-60\,^{\circ}\text{C}$ 热真空舱中进行了测试，但没有给出性能保持率（[JPL 2014年报告](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)）。NASA于2021年另行报告了在国际空间站上用Astrobee测试仿壁虎黏附材料的情况（[NASA报告](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)）。

---

## 8. 结论：跨尺度的壁虎黏附

壁虎黏附结合了分子间作用、层级结构、接触力学和行走时的动作。干燥条件下的实验支持范德华相互作用对黏附有重要贡献，但并未证明表面粗糙度、湿度或其他环境因素在所有情况下都可忽略。

采用假设参数时，球-平面 Hamaker 模型给出单个匙突约 13.6 nN 的示例估值。Huber 等用 AFM 测得单个匙突约 10 nN 的附着力；二者数量级相符，但不表示模型复现了真实接触。刚毛阵列的有效模量随加载方向而变；约 100 kPa 的 Dahlquist 值是压敏胶的经验参考，不是普遍保证。在总面积固定的理想化 JKR 模型中，将接触分为 N 个较小接触，拉脱力按 √N 缩放；这不能证明所有真实匙突会同时承载，也不能给出动物最大承载力。实验观察到随剪切力变化的摩擦黏附、释放时趾部过伸展，以及特定条件下的接触自清洁。Kendall 薄膜剥离方程是一般模型，并非壁虎脱离力或脱离时间的实测定律。


这些结果还表明，壁虎的黏附不能仅用一个方程或一种材料属性来解释。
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

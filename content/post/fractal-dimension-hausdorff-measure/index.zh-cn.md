---
title: "分形维数与豪斯多夫测度：超越整数壁垒的小数维度与自相似性科学"
description: "曼德博集合、海岸线悖论，以及介于一维与二维之间的分数维度。几何学与测度论揭示的自然秩序。"
slug: "fractal-dimension-hausdorff-measure"
date: "2026-10-03T05:00:00+09:00"
categories: ["mathematics", "physics"]
tags: ["fractal", "hausdorff-dimension", "mandelbrot", "measure-theory"]
image: "eyecatch.jpg"
---

## 引言：重新思考维度的概念

我们日常体验的空间被认知为三维的欧几里得空间。纸上的线是一维的，平面是二维的，而立体是三维的。自古希腊欧几里得以来，这数千年来一直是我们人类空间认知基础的坚定直觉。然而，当我们观察自然界中复杂的形状时，这种“整数维度”的范式面临着决定性的局限。云不是球体，山不是圆锥，海岸线也不是圆弧。树木的分支、血管的网络、闪电的轨迹等，自然界中可见的许多形态，都具有与平滑的欧几里得几何学对象本质上不同的“粗糙度（roughness）”。

为了用数学来描述自然界的这种复杂性，“分形几何学”作为一种新的语言应运而生。支撑其理论基础的，是诞生于实分析与测度论深渊的概念——“豪斯多夫测度”及其附带的“豪斯多夫维数”。本文将从直观的几何学到严格的测度论，全面深入地讲解分形维数是如何定义、计算，并应用于理解自然现象的。

---

## 第一章：欧几里得几何学的局限与“自然的粗糙度”

### 本华·曼德博之问《英国的海岸线有多长？》

有一个著名的疑问标志着分形几何学的开端。那就是本华·曼德博（Benoit Mandelbrot）于1967年在科学杂志《Science》上发表的论文标题：“英国的海岸线有多长？（How Long Is the Coast of Britain?）”。

乍看之下，这个问题似乎只是个单纯的测量问题。然而，其中潜藏着深刻的悖论。为了测量海岸线的长度，假设我们使用一定长度的尺子（例如长度 $\eta = 100 \text{ km}$）来近似海岸线。如果我们将尺子的长度不断缩小（$\eta = 10 \text{ km}, 1 \text{ km}, 1 \text{ m}, \dots$），测量出的总长度会发生什么变化呢？如果是平滑的曲线（如圆或抛物线），随着尺子的缩小，它会收敛到一个特定的有限值。这就是经典的曲线长度（弧长）的定义。

真实海岸线能测量到多细，取决于地图分辨率和所描述的地形。缩短测量尺可能纳入更小的海湾和起伏，使测量值增加。不过，经验关系只在有限的尺度范围内得到支持。

### 理查森效应

这种尺度依赖性来自气象学家刘易斯·弗莱·理查森的经验测量。他用不同尺度测量国界和海岸线；曼德博在1967年的论文中讨论了这些结果。该文参考文献列出理查森发表于1961年《General Systems Yearbook》第6卷的相关研究。

$$ L(\eta) \propto \eta^{1-D} $$

在这一经验幂律中，$D$ 是根据测量数据估计的指数。曼德博在适当的尺度范围内将其解释为分形维数；这并不表示所有尺度都适用同一个固定维数。

在光滑曲线模型中，$D=1$，长度不随尺度变化。曼德博根据理查森的数据估计英国西海岸的 $D \approx 1.25$。若在数学上把模型延伸到 $\eta \to 0$，当 $D>1$ 时长度会发散；但经验规律并未测量验证到这一极限。真实海岸受地形和材料性质影响，存在特征尺度上下限。因此，报告测量结果时应注明所用的尺度、地图和海岸线定义。

---

## 第二章：自相似性与相似维数

分形（fractal）一词来源于拉丁语的“fractus（破碎的、断裂的）”，由曼德博创造。分形最基本的特征之一就是“自相似性（self-similarity）”。它指的是将整体放大后，其中包含了与整体相同结构的性质。

利用这种自相似性，我们可以推导出一种直观的维度定义，即“相似维数（Similarity Dimension）”。

### 相似维数 $D$ 的直观推导

让我们来思考一下平滑的欧几里得图形的性质。
- 将一维线段缩小到 $1/r$ 的尺度，为了重构原线段需要 $r^1$ 个缩小后的线段。
- 将二维正方形的各边缩小到 $1/r$，为了重构原正方形需要 $r^2$ 个小正方形。
- 将三维立方体的各边缩小到 $1/r$，为了重构原立方体需要 $r^3$ 个小立方体。

一般而言，当将 $d$ 维空间内的图形缩小到 $1/r$ 时，重构原图形所需副本的数量 $N$ 满足以下关系：
$$ N = r^d $$
对该等式两边取对数，得到：
$$ \log N = d \log r $$
求解维度 $d$，我们可以得出如下定义：

$$ d = \frac{\log N}{\log r} $$

将这一定义扩展到不具备整数维度的自相似图形上，就得到了“相似维数”。

$$ D_s = \frac{\log N}{\log(1/r)} $$

对于由相似变换生成的自相似集合，若满足开集条件，其相似维数就等于豪斯多夫维数。

这里，$r$ 是缩小率（$0 < r < 1$），$N$ 是使用缩小后的图形完全覆盖原图形所需的个数。（当 $r$ 为缩小率时，分母变为 $\log(1/r)$。在前面的例子中将 $r$ 视为放大倍率，因此请注意符号的定义）。

### 康托尔集合（Cantor Set）

1883年由格奥尔格·康托尔引入的这个集合，是测度论中最重要的反例之一。
构造方法如下：
1. 从区间 $[0, 1]$ 开始（第0步）。
2. 移除中间的 1/3，即 $(1/3, 2/3)$（第1步：区间变为 $[0, 1/3] \cup [2/3, 1]$）。
3. 移除剩余每个区间中间的 1/3。
4. 无限重复此操作。

作为极限得到的集合（康托尔三分集）具有自相似性。由 $2$ 个缩小至整体 $1/3$ 的部分集合构成了整体。
因此，其相似维数为：
$$ D = \frac{\log 2}{\log 3} \approx 0.6309 $$
这是一个大于0维（点）、小于1维（线）的集合。令人惊讶的是，这个集合的勒贝格测度（长度）为 $0$，却包含了不可数无穷多个点。

### 科赫曲线（Koch Curve）

这是海里格·冯·科赫在1904年构想出的一种连续但处处不可微的曲线。
1. 将线段分为3等分。
2. 将中间的区间替换为以其为底边的正三角形的另外两条边。
3. 对所有线段重复此操作。

每一次操作，线段的长度都会变为原来的 $4/3$ 倍。无限重复后，长度变为 $(4/3)^\infty \to \infty$（无限长）。另一方面，由此围成的面积（科赫雪花）却是有限的。这条拥有零面积和无限长度的曲线，由 $N = 4$ 个缩小率为 $r = 1/3$ 的副本构成，因此其相似维数为：
$$ D = \frac{\log 4}{\log 3} \approx 1.2618 $$

### 谢尔宾斯基三角形（Sierpinski Gasket）

通过不断从正三角形中挖去中间的倒三角形操作而得到的图形。
由于它由 $N = 3$ 个缩小率 $r = 1/2$ 的副本构成，因此其相似维数为：
$$ D = \frac{\log 3}{\log 2} \approx 1.5849 $$
它的面积（二维勒贝格测度）为0，但一维的长度却是无限大。

---

## 第三章：豪斯多夫外测度与豪斯多夫维数的严格定义

相似维数直观且易于计算，但只适用于严格自相似的图形。费利克斯·豪斯多夫于1918年建立了基于测度论的更一般维数框架。豪斯多夫维数并非由曼德博提出；他在1967年的论文等工作帮助推广了分形概念和理查森的尺度关系。

1918年，费利克斯·豪斯多夫扩展了卡拉西奥多里的测度论方法，定义了针对任意非负实数 $d$ 的 $d$-维外测度。

### $\delta$-覆盖（$\delta$-cover）

考虑 $\mathbb{R}^n$ 的子集 $E$。对于任意 $\delta > 0$，如果 $E$ 的子集族 $\{U_i\}_{i=1}^\infty$ 满足：
$$ E \subset \bigcup_{i=1}^\infty U_i \quad \text{且} \quad \operatorname{diam}(U_i) \leq \delta $$
则称其为 $E$ 的 **$\delta$-覆盖**。这里，$\operatorname{diam}(U_i)$ 是 $U_i$ 的直径（上确界距离）$\sup_{x,y \in U_i} \|x - y\|$。

### 豪斯多夫外测度 $\mathcal{H}^d(E)$

固定一个非负实数 $d \geq 0$。对于 $E$ 的任意 $\delta$-覆盖 $\{U_i\}$，考虑它们各自直径的 $d$ 次方之和，并取其下确界。

$$ \mathcal{H}_\delta^d(E) = \inf \left\{ \sum_{i=1}^\infty (\operatorname{diam} U_i)^d \mathrel{\Big|} \{U_i\} \text{ 是 } E \text{ 的 } \delta\text{-覆盖} \right\} $$

随着 $\delta$ 变小，允许的覆盖族会缩小。因此，$\mathcal{H}_\delta^d(E)$ 不会减小，且 $\delta \to 0$ 时极限存在（包括 $\infty$）。

$$ \mathcal{H}^d(E) = \lim_{\delta \to 0} \mathcal{H}_\delta^d(E) = \sup_{\delta > 0} \mathcal{H}_\delta^d(E) $$

这个 $\mathcal{H}^d(E)$ 被称为 **$d$ 维的豪斯多夫测度**。对于豪斯多夫外测度，每个博雷尔集都满足卡拉西奥多里可测性。因此，将外测度限制在博雷尔 σ-代数上，就得到一个可数可加的测度。

在整数维度 $d = n$ 的情况下，$\mathcal{H}^n(E)$ 与普通的 $n$ 维勒贝格测度之间只有常数倍的区别（调整归一化常数后便可完全一致）。

### 作为跳跃临界值的豪斯多夫维数 $\dim_H(E)$

豪斯多夫测度最重要的性质是，改变 $d$ 的值时 $\mathcal{H}^d(E)$ 的行为。
假设对于某个 $d$，有 $\mathcal{H}^d(E) < \infty$。此时，对于任意 $s > d$，有：
$$ \sum (\operatorname{diam} U_i)^s = \sum (\operatorname{diam} U_i)^{s-d} (\operatorname{diam} U_i)^d \leq \delta^{s-d} \sum (\operatorname{diam} U_i)^d $$
当 $\delta \to 0$ 时，$\delta^{s-d} \to 0$，因此 $\mathcal{H}^s(E) = 0$。
反过来说，如果 $\mathcal{H}^s(E) > 0$，那么对于任意 $d < s$，必有 $\mathcal{H}^d(E) = \infty$。

当 $d < \dim_H(E)$ 时，$\mathcal{H}^d(E)=\infty$；当 $d > \dim_H(E)$ 时，$\mathcal{H}^d(E)=0$。在临界值 $d=\dim_H(E)$ 处，测度取决于集合本身，可能为零、有限正值或无穷大。

$$ \dim_H(E) = \inf \{ d \geq 0 \mid \mathcal{H}^d(E) = 0 \} = \sup \{ d \geq 0 \mid \mathcal{H}^d(E) = \infty \} $$

这一定义压倒性的美妙之处在于，无论目标集合 $E$ 是否具有自相似性，或者是任何病态的集合，对于所有度量空间的子集，其维度都能被严格且唯一地确定。康托尔集合和科赫曲线的豪斯多夫维数与前述的相似维数完全一致。

---

## 第四章：计盒维数（容量维数）、信息维数与填充维数

由于定义需要对所有允许的覆盖取下确界，再进一步求极限，因此对一般集合直接进行数值计算可能很困难。应用数学和物理学中常使用更容易从数据估算的量，例如计盒维数。

### 计盒维数（容量维数, Box-counting Dimension）

将空间划分为边长为 $\varepsilon$ 的网格盒，并令 $N(\varepsilon)$ 表示与集合 $E$ 相交的盒子数量。

这里采用有界集合 $E$ 的标准计盒维数定义。
下盒维数和上盒维数分别用相应的下极限与上极限定义：

$$ \underline{\dim}_B(E) = \liminf_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon}, \qquad \overline{\dim}_B(E) = \limsup_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon} $$

两种极限相等时，其共同值称为盒计数维数；若不相等，则应区分下盒维数和上盒维数。

这个定义非常实用，并且成为在图像分析等领域估计分形维数的算法（覆盖法）基础。不过，它也有数学上的缺陷。例如，有理数集合 $\mathbb{Q} \cap [0,1]$ 的计盒维数是 $1$，但由于它是可数集，其豪斯多夫维数则是 $0$。一般而言，成立 $\dim_H(E) \leq \underline{\dim}_B(E) \leq \overline{\dim}_B(E)$。

### 信息维数（Information Dimension）与广义维数

当分形集合具有非均匀分布时，仅仅计算盒子数量是不够的。若设包含在每个盒子 $i$ 中的测度（概率）为 $P_i$，则利用香农熵 $I(\varepsilon) = - \sum P_i \log P_i$，可以定义出信息维数 $D_1$。

$$ D_1 = \lim_{\varepsilon \to 0} \frac{\sum P_i \log P_i}{\log \varepsilon} $$

当该极限存在时，定义信息维数 $D_1$；否则应区分下信息维数和上信息维数。

进一步，在基于阿尔弗雷德·雷尼（Alfréd Rényi）扩展熵的“多重分形”理论中，这发展成了广义维数（雷尼维数）$D_q$ 的概念。

### 填充维数（Packing Dimension）

Tricot和Taylor于1982年引入了填充维数，作为豪斯多夫维数的对应概念。其形式化构造先对中心位于 $E$ 内、彼此不相交的小球计算填充和，再通过覆盖进行外正则化以得到填充测度。“在集合内装球”只是这一构造的直观说法。
对任意集合，都有 $\dim_H(E) \leq \dim_P(E) \leq \overline{\dim}_B(E)$。

---

## 第五章：曼德博集合与朱利亚集合的复动力系统

在谈论分形几何学时，复动力系统（Complex Dynamics）的世界是不可避开的。特别是复平面上由极其简单的二次映射生成的“曼德博集合（Mandelbrot set）”，被认为是数学史上最复杂而美丽的图形之一。

### 复二次映射 $z_{n+1} = z_n^2 + c$

考虑以复数 $c \in \mathbb{C}$ 为参数的动力系统。从初始值 $z_0 = 0$ 出发，通过以下递推公式生成数列 $\{z_n\}$。

$$ z_{n+1} = z_n^2 + c $$

使得这个数列在 $n \to \infty$ 时不发散并保持有界的参数 $c$ 的集合，被称为 **曼德博集合 $\mathcal{M}$**。

$$ \mathcal{M} = \left\{ c \in \mathbb{C} \mathrel{\Big|} \sup_{n} |z_n| < \infty, \text{ 其中 } z_0 = 0 \right\} $$

固定 $c$ 时，所有轨道保持有界的初始值构成填充朱利亚集合 $K_c$，其边界 $J_c=\partial K_c$ 称为朱利亚集合。在这个二次映射族中，$c \in \mathcal{M}$ 当且仅当 $K_c$ 连通。因此，曼德博集合是刻画填充朱利亚集合连通性的参数空间。

### 宍仓光弘定理：曼德博集合边界的维数

曼德博集合的边界结构复杂。在适当区域放大后，可以看到类似该集合的小副本；但并非边界上的每个点、每种尺度都会重复同样的图案，因此不能说处处具有精确自相似性。

这条边界线的“复杂性”在数学上究竟如何呢？1998年，日本数学家宍仓光广（Mitsuhiro Shishikura）证明了复动力系统中具有纪念碑意义的定理。

**定理（Shishikura, 1998）**
曼德博集合边界 $\partial \mathcal{M}$ 的豪斯多夫维数精确为 $2$。
$$ \dim_H(\partial \mathcal{M}) = 2 $$

Shishikura 定理表明，曼德博集合边界的豪斯多夫维数为 $2$，与平面的维数相同。这说明其几何结构十分复杂，但并不意味着边界具有正面积或填满整个平面。其二维勒贝格测度（面积）是否为正，仍是一个未解问题。

---

## 第六章：物理学与自然界中的分形

分形几何和豪斯多夫维数被用于物理学、生物学、宇宙学等领域，以描述复杂形态及其尺度依赖性。自然界的许多结构都可以在一定范围内用分形模型近似。

### 湍流（Turbulence）与流体力学

湍流中的涡旋和能量传递涉及多个尺度。理查森–科尔莫戈罗夫级联是描述这种行为的模型之一。并非所有湍流都是精确分形，不过一些流动或耗散结构会在有限尺度范围内按分形方式研究。这类分析用于描述流动结构，并不等于解决了纳维–斯托克斯方程。

### 布朗运动的轨迹 $D=2$

布朗运动（维纳过程）描述粒子在液体或气体中的不规则运动。标准布朗运动的样本路径几乎必然处处连续且处处不可微。
$$ \dim_H(\text{Brownian path}) = 2 \quad \text{almost surely} $$
豪斯多夫维数为2，表示轨迹的维数达到其所在平面的维数。这并不意味着轨迹具有正面积。

在较小尺度上，星系聚集成星系团和丝状结构，其分布可能呈现分形状的尺度依赖性。一些星系巡天也发现，在较大尺度上分布会向均匀性过渡；部分分析给出的尺度约为70–100 $h^{-1}$ Mpc。过渡尺度取决于样本和方法，因此将整个宇宙概括为单一的 $D \approx 1.2$–$2.0$ 分形并不恰当。

### 肺泡与血管网的最优输运网络

气道和血管等部分生物分支结构，可在有限范围内用分形尺度律近似。自相似性只在有限的分支代数和长度范围内成立，器官大小及组织结构会限制适用范围。
分支结构有助于在有限空间内进行物质交换和运输。真实肺部的表面积有限；这并不意味着自然选择选中了一个理想数学分形或形成了无限表面积。

## 结论：谨慎描述维数

实数维数是描述某些集合几何形态的有用工具。康托尔集和科赫曲线等例子说明，维数可以超出欧几里得直觉。在自然科学应用中，分形维数是依赖模型和测量范围的描述。

豪斯多夫维数可以量化集合的几何结构和粗糙程度。将其用于海岸线、树木或湍流时，应说明测量对象、定义方式和观测尺度。

## 参考资料

- [Benoit B. Mandelbrot, “How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension,” *Science* 156 (1967), 636–638](https://doi.org/10.1126/science.156.3775.636)
- [Mitsuhiro Shishikura, “The Hausdorff Dimension of the Boundary of the Mandelbrot Set and Julia Sets,” *Annals of Mathematics* 147 (1998)](https://arxiv.org/abs/math/9201282)
- [The WiggleZ Dark Energy Survey: the transition to large-scale cosmic homogeneity, *MNRAS* 425 (2012)](https://academic.oup.com/mnras/article/425/1/116/996621)
- [T. R. Nelson, B. J. West, and A. L. Goldberger, “The fractal lung: universal and species-related scaling patterns,” *Experientia* 46, no. 3 (1990), 251–254](https://pubmed.ncbi.nlm.nih.gov/2311717/)
- [Wolfram MathWorld: Coastline Paradox](https://mathworld.wolfram.com/CoastlineParadox.html)
- [Kenneth Falconer, “A Selective Survey of Projections,” section “Packing measure and dimension”](https://people.maths.bris.ac.uk/~matmj/falconer.pdf)
- [John E. Hutchinson, “Fractals and Self-Similarity,” *Indiana University Mathematics Journal* 30 (1981), 713–747](https://doi.org/10.1512/iumj.1981.30.30055)
- [H. G. E. Hentschel and I. Procaccia, “The infinite number of generalized dimensions of fractals and strange attractors,” *Physica D* 8 (1983), 435–444](https://doi.org/10.1016/0167-2789(83)90235-X)

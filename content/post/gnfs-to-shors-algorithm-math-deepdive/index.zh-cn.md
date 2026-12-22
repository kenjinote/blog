---
title: '破解RSA密码？用公式彻底分析GNFS与Shor算法'
slug: "gnfs-to-shors-algorithm-math-deepdive"
date: 2026-09-06T12:00:00+09:00
tags: ["量子计算机", "GNFS", "Shor算法", "密码破解", "数学"]
image: "eyecatch.jpg"
mermaid: true
math: true
categories: ["math-cryptography-quantum"]
description: '支撑RSA密码安全性的因数分解问题。从经典最强算法“一般数域筛法（GNFS）”的数学机制，到量子计算机的“Shor算法”为何能将其击破，本文将结合公式和概念图进行彻底分析。'
---

现代互联网社会中的信息安全，是由以[RSA](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)密码为首的[公开密钥密码体制](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)来保障的。RSA密码安全性的依据依赖于这样一个事实： **“对巨大的合数进行因数分解在计算上是极其困难的”** 。

本文将为您剖析经典计算机中最强的因数分解算法—— **“一般数域筛法”** （General Number Field Sieve, GNFS）的数学机制，并通过公式和概念图深入探讨它为何会被彼得·肖尔发现的 **“Shor算法”** 彻底击败，揭示这场范式转变。

---

## 1. 经典计算中的因数分解方法：从[费马因数分解法](/zh-cn/p/fermat/)的发展

因数分解问题是指：对于给定的合数 $N$，找到素数 $p, q$ 使得 $N = p \times q$ 的问题。

基本的思路归结为寻找满足以下同余式的非平凡的 $x, y$：

$$ x^2 \equiv y^2 \pmod N $$

对其进行变形，得到：

$$ x^2 - y^2 \equiv 0 \pmod N $$
$$ (x - y)(x + y) \equiv 0 \pmod N $$

在此，如果 $x \not\equiv \pm y \pmod N$，则通过计算 $\gcd(x-y, N)$ 或 $\gcd(x+y, N)$，就可以得到 $N$ 的非平凡因子。这一事实构成了包括GNFS在内的现代因数分解算法的基础。

---

## 2. 经典最强算法：“一般数域筛法”（GNFS）的深渊

**“GNFS”** 是目前已知针对经典计算机的最快因数分解算法。其[时间复杂度](/zh-cn/p/time-space-complexity-big-o-notation-examples/)属于亚指数级（Sub-exponential）。

### GNFS的计算复杂度

设数字 $N$ 的位数为 $b = \log_2 N$，GNFS的计算复杂度可以表示为：

$$ O\left( \exp \left( \left(\frac{64}{9} b\right)^{1/3} (\log b)^{2/3} \right) \right) $$

从这个公式可以看出，计算复杂度并不是多项式时间，而是比指数函数稍慢的 **“亚指数时间”** 。尽管如此，随着位数的增加，计算时间仍会呈天文数字般增长。

### GNFS的数学机制

GNFS主要由四个步骤组成：

1. **多项式选择 (Polynomial Selection)**
2. **筛选 (Sieving)**
3. **矩阵化简 (Matrix Reduction)**
4. **平方根计算 (Square Root)**

#### 2.1. 多项式选择与代数数域

首先，选择以整数为系数的不可约多项式 $f(x)$ 和 $g(x)$。它们被设定为在模 $N$ 下具有公共根 $m$。即：

$$ f(m) \equiv 0 \pmod N $$
$$ g(m) \equiv 0 \pmod N $$

通常，$g(x)$ 被选择为一次多项式 $g(x) = x - m$。设 $f(x)$ 的根为 $\alpha$，则构造出一个名为 $\mathbb{Q}(\alpha)$ 的 **“代数数域”** （Number Field）。通过同态映射 $\phi: \alpha \mapsto m$，比较 $\mathbb{Q}(\alpha)$ 环中的运算与普通整数环 $\mathbb{Z}$ 中的运算。

#### 2.2. 筛选 (Sieving)

接着，寻找大量互素的整数对 $(a, b)$。目的是找到满足以下两个值分别为 **“B-smooth”** （仅由较小素因子组成）的整数对：

1. $a - bm$ （整数环上的值）
2. $b^d f(a/b)$ （对应代数数域上的范数 $N(a - b\alpha)$）

在这里采用被称为 **“筛选”** （Sieve）的高效搜索方法。这使得我们能够从庞大的候选集中高效提取满足条件的 $(a, b)$ 对。

#### 2.3. 矩阵化简 (Linear Algebra over GF(2))

由收集到的整数对 $(a, b)$ 构造指数向量，并在 $\mathbb{F}_2$ （仅包含0和1的域）上求解巨大稀疏矩阵的左零空间。

找到向量 $v$ 作为解，使得关系式 $ \prod (a_i - b_i m) $ 和 $ \prod (a_i - b_i \alpha) $ 都成为平方元。这无异于求解如下线性方程组：

$$ M \mathbf{x} \equiv \mathbf{0} \pmod 2 $$

在这里，使用了如[分块Lanczos法](/zh-cn/p/rdbms-transaction-acid-isolation-level-lock/)（Block Lanczos Algorithm）和分块Wiedemann法（Block Wiedemann Algorithm）等高级数值计算算法。

#### 2.4. 平方根计算

最后，在代数数域和整数环上同时取平方根，导出 $x^2 \equiv y^2 \pmod N$ 的关系式。然后计算 $\gcd(x-y, N)$ 从而得到因子。

---

## 3. 量子计算的突破：“Shor算法”

相较于GNFS需要亚指数级时间，彼得·肖尔在1994年发表的 **“Shor算法” ** ，利用[量子计算机](/zh-cn/p/quantum-computing-shors-algorithm/)可以在 **“多项式时间”** 内解决这一问题。

### Shor算法的计算复杂度

假设量子比特数为 $O(\log N)$，其[时间复杂度](/zh-cn/p/time-space-complexity-big-o-notation-examples/)如下：

$$ O((\log N)^3) $$

这表示其计算量不会随位数发生指数级爆炸。这一结果令人惊叹：对于经典计算需要耗费超过宇宙寿命才能处理的巨大合数，量子计算有望在数小时到数天内完成分解。

### Shor算法全貌：归结为寻找周期问题

Shor算法巧妙地将因数分解问题归结为**“寻找周期的问题”**。

1. 选择一个与 $N$ 互素的随机整数 $a$（$1 < a < N$）。
2. 定义函数 $f(x) = a^x \bmod N$。
3. 求出 $f(x)$ 的周期 $r$，也就是满足 $a^r \equiv 1 \pmod N$ 的最小正整数 $r$。
4. 如果 $r$ 是偶数，检查 $a^{r/2} \not\equiv -1 \pmod N$ 是否成立，再计算 $\gcd(a^{r/2} \pm 1, N)$，从而得到因子。

第3步“寻找周期 $r$”是经典计算机需要指数级时间的瓶颈。量子计算机通过**“量子叠加”**和**“量子傅里叶变换”**（QFT）来解决这一问题。

---

## 4. 量子傅里叶变换（QFT）与周期提取

下面用公式详细说明Shor算法核心的量子态操作。

### 4.1. 生成量子叠加态

首先准备两个量子寄存器：寄存器1保存输入 $x$ 的叠加态，寄存器2保存函数 $f(x)$ 的计算结果。对初始态 $|0\rangle |0\rangle$ 应用阿达马变换（Hadamard Transform），生成所有可能 $x$ 的叠加态：

$$ |\psi_1\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} |x\rangle |0\rangle $$

其中，$Q$ 是满足 $N^2 \le Q < 2N^2$ 的2的幂。

接着，使用量子预言机 $U_f$ 计算 $f(x) = a^x \bmod N$，并将结果存入寄存器2：

$$ |\psi_2\rangle = U_f |\psi_1\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} |x\rangle |a^x \bmod N\rangle $$

假设此时测量寄存器2（实际上，即使不测量，数学结构也相同）。如果观测到 $y = a^{x_0} \bmod N$，寄存器1的状态就会收缩为所有满足 $f(x)=y$ 的 $x$ 的叠加态。若周期为 $r$，这些 $x$ 为 $x_0, x_0+r, x_0+2r, \dots$：

$$ |\psi_3\rangle = \frac{1}{\sqrt{M}} \sum_{k=0}^{M-1} |x_0 + kr\rangle $$

其中，$M \approx Q/r$ 是项数。

该状态包含周期 $r$ 的信息，但直接测量只会得到随机的 $x_0+kr$，仍无法知道周期。这时就需要QFT。

### 4.2. 应用量子傅里叶变换（Quantum Fourier Transform）

QFT会对量子态的振幅执行离散傅里叶变换。它对状态 $|x\rangle$ 的作用定义如下：

$$ \text{QFT} |x\rangle = \frac{1}{\sqrt{Q}} \sum_{y=0}^{Q-1} e^{2\pi i \frac{xy}{Q}} |y\rangle $$

将其应用于 $|\psi_3\rangle$ 后，会产生相位干涉（量子干涉）：

$$ |\psi_4\rangle = \text{QFT} |\psi_3\rangle = \frac{1}{\sqrt{MQ}} \sum_{y=0}^{Q-1} \sum_{k=0}^{M-1} e^{2\pi i \frac{(x_0 + kr)y}{Q}} |y\rangle $$

展开求和后，其中一部分为：

$$ \sum_{k=0}^{M-1} e^{2\pi i \frac{kry}{Q}} $$

当 $ry/Q$ 接近整数时，这个等比数列的各项会相长干涉；其他情况下则会相消干涉。因此，高概率测得的整数 $y$ 满足：

$$ \frac{y}{Q} \approx \frac{c}{r} $$

其中 $c$ 是某个整数。

### 4.3. 通过连分数展开确定周期

测得 $y$ 后，使用经典计算机对 $y/Q$ 进行**“连分数展开”**（Continued Fraction Expansion），求出 $c/r$ 的近似值，并从分母中高效提取周期 $r$ 的候选值。

---

## 5. 概念模型比较与范式转变

为了直观理解GNFS与Shor算法的区别，下面用Mermaid表示Shor算法的概念流程。

### 基于量子电路的Shor算法概念图

```mermaid
graph TD
    A["初始状态: 0...0"] --> B["阿达马变换实现全状态叠加"]
    B --> C["模幂运算 a^x mod N"]
    C -->|"量子纠缠"| D["坍缩到具有周期性的状态"]
    D --> E["量子傅里叶变换 QFT"]
    E -->|"干涉概率放大"| F["测量: 得到y"]
    F --> G["经典处理: 连分数展开"]
    G --> H["找到周期 r"]
    H --> I["算出N的素因子"]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style I fill:#bfb,stroke:#333,stroke-width:2px
```

### 范式转变的本质

GNFS采取了 **“在数学空间（代数数域）中寻找关系式”** 的方法。然而，搜索空间随位数呈指数级扩展，因此在经典计算机的计算能力（即使包含并行化）下，当密钥长度超过2048位等时，实际上是无法解密的。

另一方面，Shor算法利用了 **“量子干涉的波特性” ** 。同时评估处于叠加态的所有计算路径，通过QFT抵消（减弱）不需要的答案，仅放大（增强）作为正确答案的周期概率振幅。由此实现了非遍历空间，而是 **“让正确答案浮现”** 的完全不同维度的途径。

## 6. 总结

本文深入比较了经典极限巅峰的 **“GNFS” ** 和展现量子计算力量的 ** “Shor算法”**，探讨了各自的数学背景和算法结构。

相较于GNFS倾尽多项式选择或巨大矩阵计算等数学技巧将计算复杂度降至亚指数时间，Shor算法将量子力学的基本原理——叠加与干涉与数学工具（QFT）融合，一举实现了向多项式时间的突破。

目前，能够以实用规模（数千个量子比特）运行Shor算法的容错[量子计算机](/zh-cn/p/quantum-computing-shors-algorithm/)（FTQC）尚不存在。然而，正是这种数学与理论范式转变的存在，构成了当今世界急切向[抗量子密码](https://kenji.blog/zh-cn/p/cryptocurrency-and-bitcoin/)（PQC，Post-Quantum Cryptography）过渡的最大理由。




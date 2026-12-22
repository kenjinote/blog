---
title: "Grover算法：量子计算机能将搜索速度提升到何种程度"
description: "深入解析量子搜索算法、数学背景、基于Qiskit的实现及其对密码技术的影响。"
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. 引言：非结构化搜索与量子计算

搜索出现在许多计算任务中，例如查找数据库记录或测试候选密码密钥。有些问题（如寻找最优路线）具有可利用的结构，不应一概视为非结构化搜索。

这里考虑在 $N$ 个候选项中搜索，唯一可用的测试是判断某个候选项是否为解。若只有一个解，经典预言机搜索最坏需要 $N$ 次查询；若解的位置均匀随机，平均约需 $N/2$ 次。在标准查询复杂度模型中，Grover量子算法将查询数降至 $O(\sqrt{N})$，对该问题实现二次改进。可参阅Grover原论文及后续最优性证明。([Grover，1996](https://arxiv.org/abs/quant-ph/9605043)；[Zalka，1999](https://arxiv.org/abs/quant-ph/9711070))

$O(N)$和$O(\sqrt{N})$表示预言机查询次数，不包括实现预言机、准备数据、访问内存以及总运行时间和能耗的成本。因此，这一结果不是所有搜索问题的物理极限，也不代表量子计算机具有普遍的运行速度优势。

对于AES-128这类密钥搜索，有 $2^{128}$ 种可能密钥；理想Grover搜索约需 $(\pi/4)2^{64}$ 次预言机查询。仅凭这个数字无法判断现实密码攻击是否可行；实际成本见第6章。

## 2. 量子力学的基础：叠加与概率幅

要理解Grover算法，首先需要了解量子信息的基本表示方法。经典计算机信息的最基本单位是取“0”或“1”状态的“比特（Bit）”，而量子计算机信息的最基本单位被称为“量子比特（Qubit）”。

量子比特最大的特点是拥有能够同时处于“0”和“1”状态的“叠加（Superposition）”特性。在数学上，一个量子比特的状态 $|\psi\rangle$ 可以表示为基态 $|0\rangle$ 和 $|1\rangle$ 的线性组合：

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

这里，$\alpha$ 和 $\beta$ 是复数，被称为“概率幅（Probability Amplitude）”。当观测该量子比特时，得到状态 $|0\rangle$ 的概率为 $|\alpha|^2$，得到状态 $|1\rangle$ 的概率为 $|\beta|^2$。因为概率总和必须为1，所以需要满足以下归一化条件：

$$ |\alpha|^2 + |\beta|^2 = 1 $$

如果排列 n 个量子比特，状态空间的维度将达到 $2^n$。例如，3个量子比特的状态可以表示为 $2^3 = 8$ 个基态的叠加：

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

Grover算法的机制是：将这 $2^n$ 个所有可能的状态（搜索目标的所有候选）以相等的概率幅进行初始化，并利用量子干涉（Quantum Interference）仅放大概率为正确答案的状态的概率幅，从而在观测时以极高的概率获得正确答案。这个过程被称为“振幅放大（Amplitude Amplification）”。

## 3. 问题的数学表述：什么是预言机（Oracle）

在Grover算法中，搜索问题在数学上被公式化如下：

假设搜索目标的索引为 $x \in \{0, 1\}^n$。总元素数量为 $N = 2^n$。考虑一个函数 $f(x)$，假设当输入 $x$ 为正确答案的索引（目标）时，该函数返回 $1$，否则返回 $0$。

- 目标情况：$f(x) = 1$
- 非目标情况：$f(x) = 0$

我们的目的是通过评估函数 $f(x)$，找到使得 $f(x) = 1$ 的 $x$（将其设为 $w$）。在经典算法中，我们只能对不同的 $x$ 评估（查询）$f(x)$，并不断重复尝试直到结果为 $1$。

在量子计算中，执行这个函数 $f(x)$ 评估的黑盒算子被称为“量子预言机（Quantum Oracle）”。预言机 $U_f$ 对量子态执行如下的幺正变换：

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

这里，$|y\rangle$ 是辅助量子比特（Ancilla Qubit），$\oplus$ 表示模2加法（XOR）。

在Grover算法中，使用了一种将辅助量子比特 $|y\rangle$ 初始化为状态 $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ 然后作用于预言机的技巧（相位反冲：Phase Kickback）。由此，预言机的作用可简化如下：

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

也就是说，预言机 $U_f$ 执行的操作是：仅反转正确状态 $|w\rangle$ 的相位（符号），而保持其他状态的相位不变。

- 答案正确时：$U_f |w\rangle = -|w\rangle$
- 答案错误时：$U_f |x\rangle = |x\rangle \quad (x \neq w)$

用矩阵表示的话，$U_f$ 是一个对角矩阵，只有对应正确答案索引的对角元素为 $-1$，其他全为 $1$。

## 4. Grover迭代（Grover Iteration）机制

Grover算法由以下4个主要步骤构成：

1. **初始化（Initialization）**
2. **预言机相位反转（Oracle Phase Flip）**
3. **绕均值反转（Inversion About the Mean / Diffusion Operator）**
4. **测量（Measurement）**

步骤2和步骤3的组合被称为“Grover迭代（Grover Iteration）”，通过重复最佳次数的迭代，可以最大化正确状态的概率幅。

```mermaid
flowchart TD
    A["初始状态 |0...0>"] --> B["Hadamard变换(H)"]
    B --> C["均匀叠加态 |s>"]
    
    subgraph GroverIteration ["Grover迭代（O(√N)次）"]
        C --> D["预言机 U_f (相位反转)"]
        D --> E["扩散算子 U_s (绕均值反转)"]
    end
    
    E --> F["测量 (以高概率获得正确答案 |w>)"]
```

### 4.1 初始化

首先，将所有 n 个量子比特初始化为 $|0\rangle$ 状态。接下来，对每个量子比特应用Hadamard门（Hadamard Gate, $H$），创建一个所有状态具有相等概率幅的均匀叠加态 $|s\rangle$。

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

在这种状态下，观测到所有状态的概率都相等，为 $1/N$。概率幅均为 $\frac{1}{\sqrt{N}}$。

### 4.2 预言机相位反转

对均匀叠加态 $|s\rangle$ 应用预言机 $U_f$。如前所述，只有正确答案状态 $|w\rangle$ 的概率幅的符号（相位）会被反转。

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

通过此操作，只有正确答案的振幅变为负数，但概率（振幅绝对值的平方）没有改变。因此，此时测量找到正确答案的概率依然是 $1/N$。这就需要进行下一步。

### 4.3 扩散算子（绕均值反转）

接下来，应用扩散算子（Diffusion Operator）$U_s$。该算子执行的操作是：以所有状态概率幅的“平均值”为基准，对每个状态的概率幅进行反转。

在数学上，$U_s$ 的定义如下：

$$ U_s = 2|s\rangle\langle s| - I $$

这里，$I$ 是单位矩阵。让我们直观地理解一下应用这个算子会发生什么。

1. 应用预言机后，正确答案的振幅变为负，错误答案的振幅保持为正。
2. 这样一来，所有振幅的“平均值”会变得比原来的 $\frac{1}{\sqrt{N}}$ 稍微小一点。
3. 错误答案的振幅（正数）大于这个新的平均值，因此以平均值为基准反转后，会变得比原来的值**更小**。
4. 另一方面，正确答案的振幅（负数）远低于平均值（正数），因此以平均值为基准反转后，会超过原来的值向**正方向大幅突升**。

结果，错误答案的概率幅减小，正确答案的概率幅被放大。我们将这对预言机和扩散算子的组合（$U_s U_f$）定义为一次Grover迭代（Grover Operator, $G$）。

$$ G = U_s U_f $$

### 4.4 几何解释与迭代次数推导

Grover迭代在二维平面上可以非常优美地用几何上的旋转运动来表示。

我们可以将状态空间视为由两个正交向量张成的二维平面：一个是正确状态 $|w\rangle$，另一个是所有错误状态的均匀叠加态 $|s'\rangle$。

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

初始状态 $|s\rangle$ 可以表示为该平面上一个从 $|s'\rangle$ 向 $|w\rangle$ 方向倾斜了角度 $\theta$ 的向量。

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

这里，$\sin\theta = \frac{1}{\sqrt{N}}$。当 $N$ 足够大时，可以近似为 $\theta \approx \frac{1}{\sqrt{N}}$。

数学上已经证明，应用一次Grover迭代 $G$ 就等于在该二维平面上将状态向量向 $|w\rangle$ 方向旋转 $2\theta$ 的角度。

因此，经过 $k$ 次迭代后的状态 $|\psi_k\rangle$ 如下：

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

我们的目标是让状态向量尽可能接近正确答案状态 $|w\rangle$，即让 $\sin((2k+1)\theta) \approx 1$。这意味着角度趋近于 $\pi/2$（90度）。

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

代入 $\theta \approx \frac{1}{\sqrt{N}}$ 并解出 $k$：

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

这就是Grover算法计算量为 $O(\sqrt{N})$ 的数学依据。有趣的是，如果迭代次数过多，向量会越过 $|w\rangle$，反而导致获得正确答案的概率下降。因此，必须准确在最佳次数时停止迭代。

## 5. 使用Qiskit的Python实现

除了理论之外，让我们实际编写量子电路来确认算法的运行。我们将使用IBM提供的开源量子计算框架“Qiskit”。

为了简单起见，我们考虑 $N=4$ ($n=2$ 个量子比特) 的情况。将正确答案设置为 $w = |11\rangle$ (索引3)。所需的迭代次数为 $\frac{\pi}{4}\sqrt{4} \approx 1.57$，因此通过1次迭代应该就能获得足够高的概率。

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# 量子比特数
n = 2

# 电路初始化 (2个量子比特 + 2个经典比特用于测量)
qc = QuantumCircuit(n, n)

# 1. 初始化：应用Hadamard门
qc.h([0, 1])
qc.barrier()

# 2. 预言机：反转 |11> 的相位 (可以通过CZ门实现)
# 仅在 |11> 的情况下乘以 -1
qc.cz(0, 1)
qc.barrier()

# 3. 扩散算子
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. 测量
qc.measure([0, 1], [0, 1])

# 绘制电路 (可以在终端或Jupyter中查看)
print(qc.draw())

# 在模拟器中执行
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\n测量结果:", counts)
# 会得到类似 {'11': 1000} 的结果，意味着以100%的概率得到正确答案
```

在这个简单的例子中，我们用基本门（H, X, CZ）的组合构建了预言机和扩散算子。在 $N=4$ 的情况下，通过1次迭代，理论上就能以100%的概率获得正确答案 $|11\rangle$。我们可以从代码中直接感受到量子电路所具备的“并行性”和“干涉”的力量。

当规模变大时，预言机的设计和扩散算子的多控门（如Multi-Controlled Toffoli）的实现会变得复杂，但无论量子比特数增加多少，其基本结构是相同的。

## 6. Grover算法与密码学

### 对对称密钥密码的影响

AES-128有 $2^{128}$ 个可能密钥。在理想的非结构化搜索中寻找唯一正确密钥，Grover算法约需 $(\pi/4)2^{64}$ 次量子预言机查询。这不等同于在经典计算机上试验 $2^{64}$ 次AES：预言机必须用可逆量子电路实现AES，并验证候选密钥。

实际攻击成本还包括量子门数量和电路深度、纠错、运行时间及并行化。Grover迭代需要串行执行；并行化不能无代价地保留同样的二次加速。NIST指出，量子硬件成本和串行执行要求可能使Grover攻击AES的实际优势很小甚至没有。NIST当前指南允许继续使用AES-128、AES-192和AES-256，前提是没有发现新的密码分析弱点。因此，不能说量子计算机已使AES-128在实际中不安全，也不能说NIST普遍要求迁移到AES-256。([NIST后量子密码常见问题](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

对AES-256，Grover理想查询数约为 $(\pi/4)2^{128}$。更大的密钥空间提供额外余量，但仅凭查询复杂度不能判断攻击是否现实可行。

### 哈希函数与公钥密码

Grover算法将通用原像搜索所需查询数平方级降低。哈希碰撞搜索是另一类问题，不能套用Grover原像搜索的复杂度。NIST后量子评估标准将AES密钥搜索和SHA-3碰撞搜索作为不同的参考攻击分别评估。这不足以支持“Grover已推动普遍迁移到SHA-384或SHA-512”的说法。([NIST评估标准](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

公钥密码面临另一种威胁：足够大型且具容错能力的量子计算机运行Shor算法后，可能威胁RSA和椭圆曲线密码。这与Grover搜索对称密钥是不同的问题。

## 7. 应用与研究方向

### 搜索NP完全问题

对于含 $n$ 个变量的SAT问题，穷举最多需要检查 $2^n$ 种赋值。在理想预言机模型中，若只有一个解，Grover搜索可将查询数降至 $O(2^{n/2})$。这是二次改进，但相对于 $n$ 仍是指数级，并不意味着NP完全问题普遍变得容易。结合经典启发式方法与量子搜索的混合方法也在研究中。

### 量子机器学习与量子游走

振幅放大和振幅估计正作为部分量子机器学习与优化算法的组成部分受到研究。其潜在收益取决于预言机构造、数据加载、纠错和成本模型，不能据此认定学习任务普遍加速。

量子游走是搜索图等结构化空间的另一种框架。某些构造与Grover式振幅放大有关，但把所有量子游走都称作Grover算法的简单推广并不准确。效果取决于图结构和成本模型。([搜索算法](/zh-cn/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. 结论：查询复杂度与执行成本 ([Grover，1996](https://arxiv.org/abs/quant-ph/9605043)；[Zalka，1999](https://arxiv.org/abs/quant-ph/9711070))

Grover算法的结果是在理想预言机模型中，将非结构化搜索所需查询数二次降低。候选数为 $N$ 且只有一个解时，经典搜索需要 $O(N)$ 次查询，量子搜索需要 $O(\sqrt{N})$ 次。这一结果本身不能证明实际运行时间、能耗或总成本低于经典计算。

实际比较还要考虑预言机的实现与验证、数据准备、量子纠错和串行执行。能否获得优势取决于问题结构、数据访问方式，以及量子硬件和经典方法的性能。Grover搜索是量子算法的基础成果，但其查询复杂度不能直接视为普遍的运行速度优势。

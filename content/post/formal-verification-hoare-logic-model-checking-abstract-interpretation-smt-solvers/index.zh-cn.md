---
title: "不运行程序，如何验证它满足指定性质？形式化验证与模型检测"
description: "本文介绍戴克斯特拉的格言、莱斯不可判定性定理、弗洛伊德-霍尔逻辑、Z3 SMT 求解器、时序逻辑与模型检测（TLA+）、阿丽亚娜 5 号事故、抽象解释和交互式定理证明，并说明形式化验证如何在明确的模型与假设下检查指定性质及其能力边界。"
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "计算机科学"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. 测试的局限与不可判定性：为什么通过100万次测试本身并不能证明程序正确

### 1.1 戴克斯特拉的不朽名言与输入空间的指数级爆炸

图灵奖得主、结构化编程先驱<strong>艾兹格·戴克斯特拉（Edsger W. Dijkstra）</strong>在1970年发表的*Notes on Structured Programming*中写下了这句有关测试的名言。[原文来源（EWD 268）](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> （程序测试可以用来证明Bug的<strong>存在</strong>，但绝不能用来证明Bug的<strong>不存在</strong>！）

在现代软件工程中，单元测试、集成测试与模糊测试（Fuzzing）构成了质量保障的基石。然而，从严格的数学角度来看，任何有限次数的动态测试都无法穷尽程序的全部可能行为。考虑一个仅接收两个64位有符号整数 `(x, y)` 的纯函数，其可能的输入组合总数高达：

如果穷举检查了有限输入域中的所有情况，有限测试可以证明程序在该输入域内满足某项性质。但通过非穷举的样本测试，通常不能证明程序对所有输入都正确。
$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3.4028 \times 10^{38}$$

即使动用每秒执行10亿次（$10^9$次）测试的超级计算机，穷举这一个简单函数的全部输入也需要约 <strong>$1.08 \times 10^{22}$ 年</strong>——相当于宇宙年龄（约 $1.38 \times 10^{10}$ 年）的7800亿倍！如果再加上堆内存指针、网络数据包乱序以及多线程调度的非确定性交错（Interleaving），执行空间可能无界或无限，具体取决于模型和假设。

2006年，Google工程师<strong>约书亚·布洛赫（Joshua Bloch）</strong>揭露了潜伏在Java标准库（`java.util.Arrays.binarySearch`）中长达<strong>9年</strong>的<strong>二分查找整数溢出Bug</strong>：

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ 致命算术溢出：当 low + high >= 2^31 时变为负数！
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Bloch的报告称，JDK版本中的这个缺陷直到造成实际程序故障并被报告，才在约<strong>9年</strong>后被发现。当数组足够大，使 `low + high` 超过32位有符号整数上限 $2^{31}-1 = 2,147,483,647$ 时，加法会发生补码溢出而变成负数，导致 `ArrayIndexOutOfBoundsException`。如果测试没有覆盖相应的数组规模和搜索区间，就可能漏掉这个边界问题。[Bloch的报告](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

### 1.2 图灵停机问题（1936）与莱斯定理（1953）

为什么通用分析器不能对每个程序 $P$ 和每个输入都判定程序是否会终止？停机问题排除了对所有程序和输入都始终终止并给出正确答案的判定器。莱斯定理将这一限制推广到程序所计算部分函数的非平凡外延性质：

<strong>阿兰·图灵的停机问题（Halting Problem, 1936）</strong>与<strong>亨利·戈登·莱斯的莱斯定理（Rice's Theorem, 1953）</strong>给出了否定回答：

$$\text{定理（Rice, 1953）：部分可计算函数的任何非平凡外延性质 } \mathcal{S} \text{ 都不可判定。}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

莱斯定理适用于程序所计算部分函数的非平凡外延性质；它不会直接判定除以零等运行时事件。证明某个具体事件不可判定，需要单独形式化并构造归约。因此，通用分析器不能判定任意图灵完备程序的所有停机问题及这类外延性质。实用工具会限制支持范围，或将部分情况留作未决。

### 1.3 面对不可判定性，形式化验证能证明什么

形式化验证并没有消除不可判定性的边界；它是在明确的模型和假设范围内证明指定性质。如果可靠分析证明过近似集合不包含模型化的危险状态，结论也仅适用于该模型中的这项性质，并不代表程序不存在任何其他缺陷。有些方法需要人工提供循环不变式，分析工具也可能返回警告、`unknown`或超时，而不是证明。

```mermaid
flowchart TD
    A["任意程序的一般可达性与安全性问题（部分问题可通过停机问题归约证明不可判定）"] --> B["形式化验证的四大核心支柱"]
    B --> C["支柱 1: 演绎验证 (Floyd-Hoare逻辑与SMT)"]
    B --> D["支柱 2: 模型检测 (时序逻辑与TLA+)"]
    B --> E["支柱 3: 抽象解释 (伽罗瓦连接与Astrée)"]
    B --> F["支柱 4: 交互式定理证明 (Coq / Lean 4 / Isabelle)"]
    C --> C1["提供循环不变式 I；Z3 尝试在支持的理论范围内自动证明生成的 VC"]
    D --> D1["将系统建模为有限状态 Kripke 结构 M，用 BDD/SAT/IC3 符号化探索状态空间"]
    E --> E1["自动计算可靠过近似 R_exact ⊆ γ(a#)，证明 γ(a#) ∩ Bad = ∅"]
    F --> F1["根据系统不同，形式证明由可信内核或推理规则检查"]
```

设程序 $P$ 的真实可达状态集为 $\mathcal{R}_{\text{exact}}$，危险状态集为 $\mathcal{B}$。验证器通过构造一个过近似包络集合 $\mathcal{R}_{\text{approx}} \supseteq \mathcal{R}_{\text{exact}}$，只要证明：

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

因此，只要可靠地分析所得过近似集合，并证明它与模型定义的危险状态集不相交，就能在给定模型和假设下得出：程序不会进入该危险状态集；这一结论不需要运行程序，但也不超出所分析的性质。

---

## 2. 第一支柱：演绎验证 —— 弗洛伊德-霍尔逻辑、最弱前置条件与SMT求解器

### 2.1 霍尔三元组（Hoare Triple）与部分正确性、完全正确性

1969年，<strong>东尼·霍尔（C. A. R. Hoare）</strong>在罗伯特·弗洛伊德工作的基础上提出了<strong>弗洛伊德-霍尔逻辑（Floyd-Hoare Logic）</strong>。其核心是<strong>霍尔三元组</strong>：

$$\{P\}\; C \;\{Q\}$$

其中 $P$ 为<strong>前置条件（Precondition）</strong>，$C$ 为程序命令，$Q$ 为<strong>后置条件（Postcondition）</strong>。
- <strong>部分正确性（Partial Correctness）</strong>：若初始状态满足 $P$，且 $C$ <strong>如果终止</strong>，则终止状态必满足 $Q$。
- <strong>完全正确性（Total Correctness）</strong>：若初始状态满足 $P$，则 $C$ <strong>必然在有限步内终止</strong>，且终止状态满足 $Q$。

### 最弱前置条件演算

最弱前置条件（wp）演算把后置条件 $Q$ 转换为初始状态上的最弱谓词，并保证命令 $C$ 终止且满足 $Q$。例如：$\mathrm{wp}(\mathrm{skip},Q)=Q$、$\mathrm{wp}(x:=E,Q)=Q[E/x]$、$\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$；条件分支则将各分支在其守卫下的证明义务合取。循环的验证条件包括不变式的初始化与保持，以及退出条件。完全正确性还需要一个在良基序中递减的度量。这些义务有助于组织证明，但不能自动完成任意程序的完整验证。[Dijkstra，EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 霍尔逻辑的核心推理规则与循环不变式（Loop Invariant）

霍尔逻辑将程序语法映射为形式推理规则：

1. <strong>赋值公理（Assignment Axiom）</strong>：
   $$\frac{}{\{Q[E/x]\}\; x := E \;\{Q\}}$$
   要使赋值 $x := E$ 后满足 $Q$，赋值前必须满足将 $Q$ 中所有自由变量 $x$ 替换为 $E$ 后的逻辑式 $Q[E/x]$；替换时须避免变量捕获，必要时先重命名量词绑定的变量。
2. <strong>顺序复合与条件分支规则</strong>：
   $$\frac{\{P\}\; C_1 \;\{R\} \qquad \{R\}\; C_2 \;\{Q\}}{\{P\}\; C_1 ; C_2 \;\{Q\}}, \qquad \frac{\{P \land B\}\; C_1 \;\{Q\} \qquad \{P \land \neg B\}\; C_2 \;\{Q\}}{\{P\}\; \text{if } B \text{ then } C_1 \text{ else } C_2 \;\{Q\}}$$
3. <strong>While循环规则（部分正确性与完全正确性）</strong>：
   为了在不展开无限循环的前提下证明循环正确，必须引入在每次迭代前后恒成立的<strong>循环不变式（Loop Invariant）</strong> $I$，以及取值于自然数 $\mathbb{N}$ 且每次迭代严格递减的<strong>秩函数（Ranking Function / Loop Variant）</strong> $V$：
   $$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

1975年，戴克斯特拉进一步提出<strong>最弱前置条件演算（Weakest Precondition, $\text{wp}(C, Q)$）</strong>，将 $\{P\}\; C \;\{Q\}$ 的证明自动转化为纯数学<strong>验证条件（Verification Condition, VC）</strong>：$P \implies \text{wp}(C, Q)$。

<strong>wp 规则简述。</strong> [EWD 472（1975年原文）](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)计算从期望的后置条件 $Q$ 开始，向前面的语句倒推：

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

验证循环时，需要给出不变式并证明其初始化、每轮保持以及退出时的条件；这些只证明部分正确性。要证明完全正确性，还要有一个按良基顺序逐轮严格下降的度量。下文 Dafny 示例中的 `decreases high - low` 就承担这一作用。这些验证条件并不意味着任意程序都能被全自动验证。
### 2.3 用 Dafny 说明二分查找的规格与证明条件

说明：Dafny 的 `int` 表示无界数学整数，因此这个示例本身不能证明定宽机器整数不会溢出。要验证这一点，需要使用 `bv32` 等位向量类型或显式范围约束进行建模。证明只适用于写明的规格和假设。此示例用于说明；代码经过静态检查，但未在 Dafny 中运行。

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int 是数学整数；机器整数溢出需单独建模。
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

当循环退出时，不变式 $0 \le \text{low} \le \text{high}$ 与循环条件否定 $\neg(\text{low} < \text{high})$ 结合，立即导出 $\text{low} = \text{high}$，半开区间 $[\text{low}, \text{high})$ 坍缩为空集 $\emptyset$，从而直接证明整个数组中都不存在 `key`！

---

### SMT 求解器与符号执行

SMT 求解器在布尔 SAT 搜索上结合受支持的背景理论，例如线性算术、未解释函数的等式、定宽位向量和数组。在 DPLL(T)/CDCL(T) 架构中，SAT 引擎与这些理论各自的求解器协同工作。如果验证条件的否定不可满足（`unsat`），则该条件在编码的理论和假设下成立；`sat` 会给出反例模型。求解器也可能返回 `unknown` 或超时。

**符号执行**使用符号输入而不是某个具体输入。遇到分支时，工具把分支条件或其否定加入路径条件，并询问 SMT 求解器该路径是否可满足。这样可以为已探索的路径生成具体测试输入。不过路径数可能迅速增长，因此不能保证遍历所有路径。[Z3 文档](https://z3prover.github.io/papers/programmingz3)、[KLEE 概览](https://github.com/klee/klee/blob/master/docs/overview)

## 3. 第二支柱：模型检测与时序逻辑 —— 并发与分布式系统的全状态空间探索

### 3.1 克里普克结构（Kripke Structure）与时序逻辑（LTL / CTL）

对于操作系统锁、CPU缓存一致性协议以及Amazon S3、DynamoDB等24小时运行的<strong>并发与分布式反应式系统（Reactive Systems）</strong>，2007年图灵奖得主<strong>克拉克（Clarke）</strong>、<strong>爱默生（Emerson）</strong>、<strong>希法基斯（Sifakis）</strong>创立了<strong>模型检测（Model Checking, 1981）</strong>，2013年图灵奖得主<strong>莱斯利·兰伯特（Leslie Lamport）</strong>创立了 <strong>TLA+</strong>。

系统被建模为克里普克结构 $M = (S, S_0, R, L)$。利用阿米尔·普努埃利（Amir Pnueli）引入的<strong>线性时序逻辑（LTL）</strong>与<strong>计算树逻辑（CTL）</strong>，我们可以精确刻画系统的两类核心属性：

1. <strong>安全性（Safety — “坏事永远不会发生”）</strong>：例如互斥锁绝不让两个进程同时进入临界区：
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>活性（Liveness — “好事最终一定会发生”）</strong>：例如进程请求锁后最终一定能获得锁（无饥饿性）：
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

该公式表达了进展要求，但本身不能保证实现一定取得进展。如果进展依赖调度，应明确相关动作的公平性假设；否则，模型可能允许一个始终可执行的进程被无限期推迟。

### 3.2 比奇自动机（Büchi Automata）、符号模型检测（BDD/IC3）与AWS TLA+实践

LTL模型检测器（如<a href="https://spinroot.com/spin/Man/ltl.html">SPIN</a>）将性质否定 $\neg \varphi$ 转化为接受无限字的<strong>比奇自动机（Büchi Automaton）</strong> $A_{\neg \varphi}$，并通过检验同步乘积自动机是否为空集：

$$\mathcal{L}(M \times A_{\neg \varphi}) = \emptyset$$

来验证系统。一旦找到可达的接受强连通分量（形成套索的循环），工具会给出一条模型中的反例轨迹。该轨迹是否能在实际实现中重现，取决于模型与实现的对应关系。

符号模型检测可以用 BDD 等表示状态集合和转移关系，并在不逐个枚举状态的情况下计算可达性。表示的大小高度依赖模型结构和变量顺序：有些问题中 BDD 很紧凑，另一些问题中则可能急剧膨胀。因此不存在通用的状态数量上限或性能保证。

对于 DynamoDB 的复制与容错算法，[AWS 论文](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf)报告了一个可能导致数据丢失的错误；展示该错误的最短反例轨迹包含 35 个高层步骤。这是模型及其假设下的一条轨迹，并不表示生产环境的所有行为都已建模，也不表示测试无法发现该错误。

---

### 状态空间增长：BDD、BMC、k归纳与IC3/PDR

进程和变量增加时，可能状态数会迅速增长。**二元决策图（BDD）**用布尔函数表示状态集合；表示有时可以很紧凑，但大小高度取决于模型结构和变量顺序，也可能急剧膨胀。

**有界模型检测（BMC）**将转移关系展开到界限 $k$，并用 SAT 检查该范围内是否存在到达错误状态的路径。`sat` 会给出反例路径；`unsat` 只排除截至 $k$ 所编码的路径。若要证明无界安全性，还需要完备性界限或其他证明论证。**k归纳法**结合前 $k$ 步的基例和归纳步骤：任意连续 $k$ 个安全状态都应推出下一状态安全；有时还需要更强的不变式。

**IC3/PDR**面向安全性检查，通过 SAT 查询逐步学习归纳子句，可能得到归纳不变式或反例路径。这些方法相互补充，但一般都不能消除状态空间爆炸。[BDD论文](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf)、[BMC论文](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf)、[SAT归纳论文](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf)、[IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. 第三支柱：抽象解释（Abstract Interpretation）与阿丽亚娜5号火箭爆炸的惨痛教训

### 4.1 1996年6月4日：阿丽亚娜5号 Flight 501 事故

调查委员会报告指出，主发动机点火约37秒后（离地约30秒后），飞行器失去了制导和姿态信息，并在H0+39秒时因空气动力载荷而解体；搭载的4颗Cluster卫星也一并损失。备用SRI先在H0+36.7秒停止，约50毫秒后，工作中的SRI因同一原因停止。机载计算机把工作SRI发出的诊断信息误当作飞行数据，进而向喷管发出大幅修正指令。

事故经过和技术结论见 <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">Ariane 501 调查委员会原始报告（英文 PDF）</a>。报告指出，继承自阿丽亚娜4号的Ada对准模块因沿用旧要求，在离地后仍运行约40秒。将与水平速度有关的BH值从64位浮点数转换为16位有符号整数时，数值超出可表示范围。由于该转换未针对Operand Error设置保护，这一错误触发了软件异常并使SRI停止运行。


### 4.2 抽象解释（1977）与 Astrée 在空客 A340 上的已记录成果

法国计算机科学家<strong>帕特里克·库索（Patrick Cousot）</strong>与<strong>拉迪亚·库索（Radhia Cousot）</strong>在1977年提出的<strong>抽象解释（Abstract Interpretation）</strong>早于阿丽亚娜5号事故。它为可靠地过近似程序行为的静态分析提供了数学基础；在模型和假设适当时，可用于证明指定的运行时安全属性。仅凭这套理论，不能断言某个分析器必然会发现阿丽亚娜5号的特定故障。

抽象解释在<strong>具体域</strong> $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ 与<strong>抽象域</strong> $(\mathcal{A}, \sqsubseteq^\#)$（如区间域 Intervals $[a,b]$、八边形域 Octagons $\pm x \pm y \le c$、凸多面体域 Polyhedra）之间建立<strong>伽罗瓦连接（Galois Connection）</strong>：

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{满足} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

为了描述可达性，令 $S_0$ 为初始状态集合，$\operatorname{Post}(S)$ 为从 $S$ 经过一步可达的后继状态集合。定义 $F(S)=S_0 \cup \operatorname{Post}(S)$；其最小不动点就是所有可达状态。如果抽象变换是可靠的，且 $a^{\#}$ 包含初始状态并满足 $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$，那么 $a^{\#}$ 就包含所有可达状态。加宽算子可以帮助在有限步内求得这样的可靠后不动点，但结果不一定是最小抽象不动点；精度取决于抽象域和分析配置。

设 $\mathcal{B}$ 为模型中定义的错误状态集合。若 $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$，则分析表明，在该模型的语义和假设范围内，这些状态不可达。这并不排除模型之外的错误。

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["具体域 C = P(Σ)"]
        S["具体状态集合 S"] -->|"单步转移 Post"| FS["后继状态集合 Post(S)"]
        LFP_C["可达状态 R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["抽象域 A (区间域 / 八边形域 / 凸多面体域)"]
        A_elem["抽象状态 a#"] -->|"抽象单步转移 Post#"| FA["抽象后继 Post#(a#)"]
        LFP_A["可靠的抽象后不动点 a#，且 S₀ ⊆ γ(a#)（可用加宽算子 ∇ 求得）"]
    end
    S -->|"抽象化函数 α(S)"| A_elem
    FA -->|"具体化函数 γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"可靠的过近似：R_exact ⊆ γ(a#)"| LFP_C
```

静态分析器 <strong>Astrée</strong>旨在证明受支持的 C 程序中不存在指定的运行时错误。根据项目记录，2003年11月，Astrée 自动分析了空客 A340 主飞控系统的 Fly-by-Wire 软件（132,000 行 C 代码），并证明不存在运行时错误。在一台 2.8 GHz、32 位、内存 300 MB 的电脑上，分析耗时 1 小时 20 分钟。这是安全关键反应式软件首次实现零误报的公开记录。该结论仅适用于所分析的运行时错误、程序及模型假设，并不表示软件不存在所有类型的缺陷。2004年起，Astrée 也扩展用于分析 A380 系列的电传飞控代码。[Astrée 项目概览](https://www.astree.ens.fr/)

---

### 4.3 数值抽象域：区间、八边形与凸多面体

数值抽象域的区别在于能够保留哪些变量关系。**区间域**分别跟踪每个变量的上下界，结构简单，但通常无法保留 $x=y$ 这样的关系。**八边形域**表示 $\pm x_i \pm x_j \le c$ 形式的约束。因此执行 `y := x` 后，它可以保留 $x=y$，并从 `z := x - y` 推出 $z=0$。**凸多面体域**可表示一般线性不等式，因而能表达更丰富的关系。

| 抽象域 | 约束形式 | 主要取舍 |
| :--- | :--- | :--- |
| 区间 | $l_i \le x_i \le u_i$ | 计算成本较低；会丢失变量间关系 |
| 八边形 | $\pm x_i \pm x_j \le c$ | 保留成对关系；标准 DBM 闭包处理有理数/实数约束时成本为 $O(n^3)$；高精度整数处理在最坏情况下可能达到 $O(n^4)$ |
| 凸多面体 | 一般线性不等式 | 表达能力强；最坏情况下成本可能随维数、表示方式和操作呈指数增长 |

静态分析通常对可达状态进行可靠的过近似，因此可能产生误报。结论仅适用于所分析的性质、模型和假设。[八边形域论文](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf)、[凸多面体成本讨论](https://doi.org/10.1016/j.entcs.2018.03.004)

循环分析通常通过迭代抽象状态来近似不动点。<strong>加宽算子（widening，∇）</strong>通过外推递增序列加速收敛，使计算在有限步内到达可靠的后不动点。缩窄可能改善精度，但结果取决于算子和迭代顺序，通常不能保证是最小抽象不动点。[Cousot 与 Cousot 1977 年原论文](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

计算成本也不同：八边形域的标准差分界矩阵（DBM）闭包运算处理有理数/实数约束时耗时为 $O(n^3)$；高精度整数处理在最坏情况下可能达到 $O(n^4)$；凸多面体运算在最坏情况下具有关于维数的指数复杂度。实际成本取决于表示方式和具体运算。

## 5. 交互式定理证明与已验证软件系统

Curry-Howard 对应直接适用于 Coq/Rocq、Lean 4 这类依值类型系统：命题对应类型，证明对应项（term）。而 Isabelle/HOL 采用 LCF 风格的推理架构。下文的 CompCert 和 seL4 案例展示了在形式化规约范围内证明的性质。

Coq/Rocq 的核心语言是 <strong>Calculus of Inductive Constructions（CIC）</strong>；Lean 4 内核检查的是加入归纳类型的 <strong>Calculus of Constructions</strong> 变体。两者都基于依赖类型论（<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">Rocq 规范</a>；<a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean 内核参考</a>）。
1. <strong>CompCert（Xavier Leroy, INRIA）</strong>：在 Coq 中验证的 C 编译器。Csmith 测试（PLDI 2011）没有在 CompCert 经验证的中端发现错误代码生成问题，而在 GCC 和 LLVM 中发现了问题。这是针对受测部分的测试结果，并非不存在所有缺陷的一般保证。 该研究历时三年，向开发者报告了325多个此前未知的编译器错误。[Csmith研究（PLDI 2011）](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4（Gerwin Klein 等）</strong>：最初的证明表明，经验证的 C 实现符合抽象规格。当时证明覆盖约 7,500 行 C，并假设编译器、汇编、启动代码和硬件正确。后来针对特定配置和平台补充了二进制正确性与安全性证明；这些结果不能一概套用于所有 seL4 构建版本。 [CompCert 文档](https://compcert.org/doc/), [seL4 2009 年论文](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [验证范围](https://sel4.org/Verification/proofs.html), [证明统计](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| 验证范式 | 数学基础 | 代表工具与语言 | 自动化程度 | 工业界标杆应用 | 核心优势与折中 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. 演绎验证</strong> | 霍尔逻辑、最弱前置条件 $\text{wp}$、SMT求解器 | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | 半自动（由使用者提供不变式，SMT 求解器自动证明验证条件） | 密码学、航空管制、<a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2（用Dafny验证）</a>与<a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a>（Dafny模型经过证明，Rust实现经差分测试） | 可相对于形式化规格证明指定的功能属性；结论取决于该规格及其假设，通常还需要构造循环不变式。 |
| <strong>2. 模型检测</strong> | Kripke结构、时序逻辑 (LTL/CTL)、比奇自动机、BDD | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | 给定有限状态模型和待检性质后，状态空间探索会自动进行（<a href="https://spinroot.com/spin/Man/Manual.html">SPIN官方手册</a>） | <strong>AWS S3 / DynamoDB</strong>、Paxos/Raft协议、CPU电路 | 可在所分析的模型中生成具体反例轨迹；它是否对应实现中的实际情况取决于模型与实现的对应关系，状态空间爆炸仍是限制。 |
| <strong>3. 抽象解释</strong> | 完备格、伽罗瓦连接与不动点近似 | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | 对支持的属性可自动分析；仍需检查假设和告警 | Astrée 对空客 A340 飞控的分析；之后扩展到 A380 | 面向大型程序中的指定安全属性；过近似可能产生误报。 |
| <strong>4. 交互式定理证明</strong> | Coq/Rocq 与 Lean 4：Curry-Howard 对应／依值类型论<br>Isabelle/HOL：高阶逻辑（HOL）／LCF 风格推理 | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq 和 Lean 用小型内核检查证明项；Isabelle/HOL 则采用 LCF 风格的可信推理规则 | CompCert、seL4 的已验证属性，以及 <a href="https://project-everest.github.io/record/">Project Everest 的 TLS 1.3 记录层</a> | 在明确假设下保证指定属性；证明成本较高。 |

大语言模型（LLM）可以提出代码、不变式和证明策略的候选方案，但输出可能有误。形式化验证器只针对形式化命题及其假设检查结果，并不能保证不存在所有缺陷。

seL4最初的功能正确性验证约耗费20人年证明工作；项目报告称，设计、文档、实现和验证总计约25人年。这是该项目的实际数据，不是通用工时估算。[seL4验证统计](https://trustworthy.systems/projects/OLD/l4.verified/numbers) [2009 seL4 proof paper](https://trustworthy.systems/publications/nicta_full_text/3783.pdf)

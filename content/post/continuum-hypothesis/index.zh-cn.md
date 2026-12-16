---
title: "连续统假设：康托尔的问题及其相对于 ZFC 的独立性"
description: "介绍连续统假设（CH）、哥德尔和科恩的相对无矛盾性结果及其数学背景。"
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["连续统假设", "康托尔", "无穷", "数学"]
---

## 1. 引入：测量无穷的大小

在数学的世界中，“无穷”的概念自古以来就是哲学讨论的焦点。然而，直到19世纪末[格奥尔格·康托尔](https://kenji.blog/zh-cn/p/cantor/)（[Georg Cantor](https://kenji.blog/zh-cn/p/cantor/)）登场为止，并不存在严格比较无穷大小的数学方法。康托尔创立了集合论，证明了无穷也存在 **不同的大小** （基数、势）。

考虑自然数集合 $\mathbb{N}$ 和实数集合 $\mathbb{R}$，根据[康托尔的对角线论证](/zh-cn/p/cantors-diagonal-argument/)，证明了实数集合比自然数集合“真正更大”。自然数的基数记为 $\aleph_0$（阿列夫零），实数的基数记为 $\mathfrak{c}$（连续统基数）或 $2^{\aleph_0}$。根据康托尔定理，$\aleph_0 < 2^{\aleph_0}$。

此时康托尔产生了一个自然的问题：“是否存在一个集合，其基数位于自然数基数和实数基数的 **中间** ？”
这就是后来震撼数学基础论的 **连续统假设** （[Continuum Hypothesis](https://kenji.blog/zh-cn/p/continuum-hypothesis/), CH）的开端。

## 2. 连续统假设（CH）的严格定义

连续统假设的表述如下：

> **连续统假设 (CH)**
> 不存在一个集合，其基数大于自然数的基数 $\aleph_0$ 且小于实数的基数 $2^{\aleph_0}$。
> 即，$\aleph_1 = 2^{\aleph_0}$。

这里，$\aleph_1$ 指的是仅次于 $\aleph_0$ 的下一个无穷基数。如果 CH 为真，那么实数集合的大小就是自然数集合之后的下一个无穷。

### KaTeX 的数学公式表示

在数学上，对于任意无穷集合 $S$，其幂集 $\mathcal{P}(S)$ 的基数严格大于原集合的基数（康托尔定理）。
$$ |S| < |\mathcal{P}(S)| $$
因此，对于自然数集合 $\mathbb{N}$，
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
成立。CH 就是主张在这之间不存在其他基数。

## 3. 希尔伯特的第一个问题

1900年，在巴黎举行的国际数学家大会上，[大卫·希尔伯特](https://kenji.blog/zh-cn/p/hilbert/)（David Hilbert）提出了23个数学问题。**第一个问题** 涉及连续统假设和良序定理（按当时的表述，是将实数集合良序化的问题）。因此，把整个第一问题简单说成“证明连续统假设”并不准确。

## 4. 集合论的公理化：ZFC公理系统

**ZFC公理** 是集合论的一种重要形式化基础，由恩斯特·策梅洛（Ernst Zermelo）、阿道夫·弗兰克尔（Adolf Fraenkel）等人的工作逐步建立。ZFC 指包含选择公理的策梅洛-弗兰克尔集合论，在数学中广泛使用；数学基础也有其他体系。

一种常见的列法将分离和替换分别列为公理模式；总数会随公理的分组方式而变化：
1. 外延公理
2. 空集公理
3. 配对公理
4. 并集公理
5. 幂集公理
6. 分离公理模式（按可定义性质选取子集）
7. 替换公理模式（取可定义函数作用于集合所得的像）
8. 无穷公理
9. 正则公理
10. [选择公理](/zh-cn/p/axiom-of-choice-and-zorns-lemma/)（Axiom of Choice）


利用这些公理，数学家们试图判定 CH 的真伪。

## 5. [库尔特·哥德尔](https://kenji.blog/zh-cn/p/godel/)与可构成宇宙

1940年，[库尔特·哥德尔](https://kenji.blog/zh-cn/p/godel/)证明：**如果 ZFC 无矛盾，那么 ZFC+CH 也无矛盾**。这是相对无矛盾性结果，并不表示他证明了 ZFC 本身无矛盾。

哥德尔研究了可构成宇宙 $L$。其中 ZFC 公理和 CH 均成立。因此，如果 ZFC 无矛盾，加入 CH 不会产生矛盾。单凭这一结果还不能说明 ZFC 无法证伪 CH。

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. 保罗·科恩与“力迫法”

1963年，保罗·科恩（Paul Cohen）利用 **力迫法** 证明：**如果 ZFC 无矛盾，那么加入 CH 的否定后的 ZFC 也无矛盾**。

力迫法用一个相对于基础模型 $M$ 泛型的滤子 $G$ 构造扩张模型 $M[G]$。在适当条件下，可以得到满足 ZFC 且 CH 为假的模型。令连续统的基数为 $\aleph_2$ 是这类构造的一个例子。

```mermaid
graph TD
    M["基模型 (ZFC)"]
    G["泛型滤子"]
    MG["泛型扩张 M[G]"]
    M -->|"力迫"| MG
    G -->|"添加到"| MG
    MG -->|"满足"| NOT_CH["非 CH"]
```

## 7. 结论：无法证明也无法证伪的“独立性”

结合两人的结果可知，在假设 ZFC 无矛盾的前提下，ZFC 既不能证明 CH，也不能证明其否定。因此，CH 在这个意义上独立于 ZFC。

这表明，单靠 ZFC 无法确定连续统的基数。这个问题与[哥德尔不完备定理](https://kenji.blog/zh-cn/p/godels-incompleteness-theorems/)引出的基础论问题有关，但不能把 CH 的独立性直接等同于不完备定理的一个实例。

### 现代集合论的展望

在连续统假设被证明为独立之后，数学家们并没有停止思考。今天，人们仍在继续尝试通过向ZFC添加新的公理（如大基数公理或力迫公理等）来决定连续统假设的真伪。

例如，通过休·伍丁（W. Hugh Woodin）等人的研究，在 $\Omega$-逻辑等框架下，有观点提出假设某种强公理时，认为 CH 为“假”是更自然的。另一方面，从其他视角来看，也有观点认为 CH 为“真”更为理想，目前尚未得出最终结论。

## 8. 深入探索数学背景

为了加深对连续统假设的理解，让我们详细看看序数（Ordinal numbers）和基数（Cardinal numbers）的概念。

### 序数与良序集
序数是抽象化集合“排列方式”的概念。自然数集合 $\mathbb{N}$ 按照通常的大小关系是良序的。这种整体排列方式的类型被称为 $\omega$（欧米伽）。在 $\omega$ 之后，$\omega+1, \omega+2, \dots$ 无限延续，接着是 $\omega+\omega, \omega \times \omega, \omega^{\omega}$ 等等。这些全都是可数的（与自然数基数相同）。

考虑所有可数序数的集合，它本身也是一个良序集，其序型不再是可数的。这被称为第一个不可数序数，记为 $\omega_1$。$\omega_1$ 的基数就是 $\aleph_1$。

### 阿列夫数（Aleph Numbers）
康托尔将无穷基数从小到大命名为 $\aleph_0, \aleph_1, \aleph_2, \dots$。
- $\aleph_0$ : 自然数 $\mathbb{N}$ 的基数
- $\aleph_1$ : $\omega_1$ 的基数（全体可数序数集合的基数）
- $\dots$

CH 的主张是 $2^{\aleph_0} = \aleph_1$。如果 CH 为假，那么可能会有 $2^{\aleph_0} = \aleph_2$ 或 $2^{\aleph_0} = \aleph_{\omega+1}$ 等更大的基数（不过，根据柯尼希定理，存在 $2^{\aleph_0} \neq \aleph_{\omega}$ 这样的限制）。

### 科恩力迫法的机制
力迫法是一项非常艰深的技术，但其核心思想如下。
对于基础模型 $M$，考虑一个条件（Poset）的集合 $P$，它“一点一点”地近似新的子集。在 $P$ 中找到一个收集了不矛盾条件的滤子 $G$（被称为泛型滤子，是不属于 $M$ 的特殊存在），将 $G$ 添加到 $M$ 中，形成新的模型 $M[G]$。

科恩构造了一种力迫法，可以新加入大量（例如 $\aleph_2$ 个）从自然数到 $\{0, 1\}$ 的函数（相当于实数）。结果，在 $M[G]$ 中实数的数量达到了 $\aleph_2$ 个以上，从而使 CH 为假。

## 9. 哲学含义

CH 的独立性也与数学哲学有关，但不同立场内部并非一致。
- **一种柏拉图主义观点**认为数学对象独立于人的符号而存在，CH 因而有客观真值；持这种观点的人对哪些公理应被接受仍可能有不同意见。
- **形式主义的一种侧重点**是研究形式系统及其证明。ZFC+CH 与 ZFC+¬CH 的相对无矛盾性，是比较采用不同公理的体系的一个例子。把形式主义简化为“数学只是一场游戏”并不准确。

## 10. 总结

[格奥尔格·康托尔](https://kenji.blog/zh-cn/p/cantor/)梦想探索无穷阶层的尝试，由哥德尔和科恩这两位天才画上了“无法证明也无法证伪”的戏剧性句号。但这绝不意味着数学的失败。相反，它催生了力迫法这一强大的工具，使集合论这一领域发展得比以往任何时候都更加丰富和复杂。

连续统假设至今仍在不断地向我们提出“无穷是什么”、“数学真理是什么”等根本性的问题。

## 补充：关于无穷的进一步思考

数学中对无穷的探索，从康托尔之后一直活跃到现代。自从连续统假设独立性被证明以来，我们了解到，通过选择不同的公理系统，可以描绘出各种各样的“宇宙”。关于数学对象到底是真实存在于物理世界中，还是纯粹是人类精神的创造物这一讨论，正与信息论和量子力学中对无穷的处理相交织，进入了一个新的阶段。

### 参考文献

- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.
- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.
- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.

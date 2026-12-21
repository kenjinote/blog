---
title: "库尔特·哥德尔：不完备性定理与天才数学家的轨迹"
description: "详细解读20世纪最伟大的逻辑学家库尔特·哥德尔的一生，以及震撼数学基础的不完备性定理。"
slug: "godel"
date: "2026-09-20T20:20:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["库尔特·哥德尔", "不完备性定理", "数学", "逻辑学", "历史"]
---

# 1. 引言：哥德尔的生平与研究

[库尔特·哥德尔](https://kenji.blog/zh-cn/p/godel/)是20世纪重要的逻辑学家之一。他在1931年发表的**[哥德尔不完备性定理](/zh-cn/p/godels-incompleteness-theorems/)**，揭示了能够表达算术的形式系统在可证明内容上的重要限制，对数理逻辑和数学基础研究产生了深远影响。这并不意味着数学或科学中的真理因此失效。

哥德尔的研究也涉及哲学、计算机科学和宇宙学。本文介绍他的生平与数学研究、他与阿尔伯特·爱因斯坦的交往，以及他晚年的一些经历。

# 2. 数学基础问题与希尔伯特计划

要理解哥德尔工作的背景，需要了解当时有关数学基础的讨论。19世纪末，[乔治·康托尔](https://kenji.blog/zh-cn/p/cantor/)创立的无穷集合论为数学带来了新的观点和有力工具。但人们也发现，一些不受限制的集合构造会导致矛盾，例如[罗素悖论](/zh-cn/p/russells-paradox/)。

这说明不受限制地构造集合会带来问题，并不意味着整个数学基础都只依赖直觉。罗素后来在1908年的类型论论文中，将这一悖论列为类型论试图解决的矛盾之一：[Mathematical Logic as Based on the Theory of Types](https://www.jstor.org/stable/2369948)。

大卫·[希尔伯特](https://kenji.blog/zh-cn/p/hilbert/)提出将数学形式化，并用有限方法证明形式系统一致性的计划。完备性和可判定性也是基础研究中的核心问题。因此，把希尔伯特计划简单概括为“从一个系统的公理证明所有真命题”并不准确。

# 3. 早年生活与维也纳学派的哲学

[库尔特·哥德尔](https://kenji.blog/zh-cn/p/godel/)于1906年4月28日出生在布尔诺（德语旧称 Brünn，今属捷克共和国），当时该地属于奥匈帝国的摩拉维亚。童年时他因好奇心强而被称为“为什么先生（Herr Warum）”。他六岁时从风湿热中康复；八岁读过一本医学书后，认定自己的心脏虚弱，对健康的担忧伴随了他一生。

1924年，哥德尔怀着学习物理的打算进入维也纳大学。听过数论学者菲利普·富特文格勒的课程后，他转向数学。作为学生，他参加了后来发展为维也纳学派的团体会议，并于1926年正式加入。该学派由哲学家莫里茨·石里克主持，鲁道夫·卡尔纳普等人也参与其中。

维也纳学派讨论语言、意义、逻辑关系和数学基础，并参与了逻辑实证主义的形成。哥德尔不赞同学派的反形而上学立场，后来支持数学柏拉图主义：数学对象客观存在，数学家是发现它们，而非创造它们。

各资料对入学年份的记载不同：IAS在2006年的介绍写作1923年，维也纳大学和《斯坦福哲学百科全书》则记为1924年。本文采用后两者。

资料来源: [IAS人物介绍](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy), [维也纳大学人物介绍](https://geschichte.univie.ac.at/en/persons/kurt-godel), [维也纳学派展览](https://online-ausstellungen.wienbibliothek.at/wiener-kreis/en/biografien/kurt-goedel-2/), [《斯坦福哲学百科全书》](https://plato.stanford.edu/entries/goedel/).

# 4. 一阶谓词逻辑的完备性定理

哥德尔在1929年的博士论文中证明了一阶逻辑完备性定理。他于1930年以 Die Vollständigkeit der Axiome des logischen Funktionenkalküls 为题发表了这一结果。一阶逻辑中的量词约束个体变量，而不对谓词变量进行量化。

哥德尔证明了一阶逻辑中每个逻辑有效公式都有有限的形式证明。这是逻辑本身的语义完备性，而不是算术理论的完备性。1931年的不完备性定理针对能够表达足够算术、并满足相关一致性与有效公理化条件的形式理论。这些理论的不完备性与一阶逻辑的语义完备性并不矛盾。

资料来源: Gödel, [Die Vollständigkeit der Axiome des logischen Funktionenkalküls (1930)](https://link.springer.com/article/10.1007/BF01696781); Gödel, [Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I (1931)](https://link.springer.com/article/10.1007/BF01700692); [SEP: Gödel, The Completeness Theorem](https://plato.stanford.edu/entries/goedel/#2.1); [SEP: Gödel Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 5. [第一不完备性定理](https://kenji.blog/zh-cn/p/godels-incompleteness-theorems/)的冲击与哥德尔数

1931年，哥德尔发表了《论〈数学原理〉及相关系统中的形式不可判定命题》。该论文证明了第一不完备性定理。

包含罗瑟改进的现代表述指出：任何包含足够算术、可有效公理化且一致的形式理论，都有一个该理论既不能证明也不能反驳的句子。哥德尔在1931年的论证中假设了ω-一致性，以证明他构造的哥德尔句子的独立性。1936年，罗瑟通过构造另一个句子证明，只需一致性也能得到独立性。详情参见[斯坦福哲学百科全书](https://plato.stanford.edu/entries/goedel-incompleteness/)。

构造哥德尔句子 $G_T$ 时使用的形式化关系常简写为：

$$ G_T \iff \neg \text{Prov}_T( \lceil G_T \rceil ) $$

其中，$\text{Prov}_T$ 是理论 $T$ 中可证明性的算术化谓词，$\lceil G_T \rceil$ 是 $G_T$ 的哥德尔数。该式是算术化构造的简写。更准确地说，对角线引理给出一个句子，其与可证明性谓词的关系可以在理论内部形式化。

```mermaid
flowchart TD
    A["包含足够算术的理论 T（ω-一致）"] -->|"通过对角化构造"| B["哥德尔句 G_T"]
    B -->|"在1931年证明的假设下"| C["G_T及其否定都不能在T中证明"]
    C -->|"1936年罗瑟的改进"| D["另一个独立句子只需一致性"]
```

哥德尔数化把符号、公式和证明编码为自然数。哥德尔在编码中使用了素因数分解，从而可以把可证明性等元数学关系当作自然数的算术性质来处理。

资料来源：Gödel, [Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I (1931)](https://link.springer.com/article/10.1007/BF01700692); Rosser, [Extensions of Some Theorems of Gödel and Church (1936)](https://doi.org/10.2307/2269028); [斯坦福哲学百科全书：Gödel’s Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 6. [第二不完备性定理](https://kenji.blog/zh-cn/p/godels-incompleteness-theorems/)与希尔伯特之梦的终结

第二不完备性定理指出：包含足够算术的一致形式化理论 $F$ 不能证明表达其自身一致性的标准句子 $\mathrm{Con}(F)$，前提是算术化的可证明性谓词满足该定理所需的导出条件。

$$ F \nvdash \mathrm{Con}(F) $$

这是一个元理论陈述，意思是“$F$ 不能证明 $\mathrm{Con}(F)$”。结论取决于可证明性谓词和一致性句子的形式化方式，因此必须满足相应的导出条件。仅说“如果理论证明自身一致性，它就会矛盾”会遗漏这些条件。

这对希尔伯特的算术一致性计划构成重要限制，但并不排除在更强的外部理论中证明 $F$ 的一致性。

资料来源：[斯坦福哲学百科全书：Gödel’s Incompleteness Theorems，第3.2节](https://plato.stanford.edu/entries/goedel-incompleteness/#3.2)。

# 7. 对[连续统假设](https://kenji.blog/zh-cn/p/continuum-hypothesis/)与可构成集 (L) 的贡献

**不完备性定理**之后，哥德尔继续研究集合论。连续统假设（CH）是希尔伯特第一问题，主张可数无穷的基数 $\aleph_0$ 与实数集的基数 $2^{\aleph_0}$ 之间不存在其他基数。这等价于 $2^{\aleph_0}=\aleph_1$。

可构成宇宙 $L$ 按序数阶段逐步构造：后继阶段收集可在前一阶段上定义的子集，极限阶段则取此前各阶段的并集。

哥德尔利用可构成宇宙 $L$ 证明：如果 ZF 一致，那么加入选择公理（AC）和广义连续统假设（GCH）后得到的体系也一致。这是相对一致性结果，并没有证明 CH 本身。

1963年，保罗·科恩用力迫法证明：如果 ZFC 一致，那么加入 CH 的否定后得到的体系也一致。结合哥德尔和科恩的结果，在假设 ZFC 一致的前提下，CH 独立于 ZFC。

一手资料: Gödel (1938), [The Consistency of the Axiom of Choice and of the Generalized Continuum-Hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC1077160/); Gödel (1940), [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis); Cohen (1963), [The Independence of the Continuum Hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/).

# 8. 流亡美国与爱因斯坦的友谊

1938年德奥合并后，纳粹德国吞并了奥地利。担心被征召入伍，哥德尔申请了美国签证。他与妻子阿黛尔于1939年末启程，乘坐西伯利亚铁路并转乘轮船，于1940年3月4日抵达旧金山。夫妇随后定居普林斯顿，哥德尔继续在高等研究院（IAS）工作。

在普林斯顿，哥德尔与阿尔伯特·爱因斯坦结下深厚友谊。两人常一起步行往返研究院，并用德语讨论相对论和哲学。那句常被归于爱因斯坦、称他去研究院的唯一理由是能与哥德尔一同步行回家的名言，在此没有可靠的一手资料支持，因此不予引用。

资料来源：[高等研究院传记](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy)；[斯坦福哲学百科全书](https://plato.stanford.edu/entries/goedel/)。

# 9. 哥德尔度规：旋转宇宙与闭合类时曲线

哥德尔与爱因斯坦都在高等研究院任职期间，哥德尔开始研究广义相对论。1949年，他的论文“An Example of a New Type of Cosmological Solutions of Einstein’s Field Equations of Gravitation”发表于纪念爱因斯坦70岁生日的《Reviews of Modern Physics》特刊，提出了一个描述旋转宇宙的精确解。

哥德尔受到与爱因斯坦交往的启发，深入研究广义相对论。1949年，在爱因斯坦70岁生日之际，哥德尔将爱因斯坦场方程的一个精确解作为礼物送给他；这个解后来被称为“哥德尔度规”或“哥德尔宇宙”。该模型具有整体旋转和负宇宙学常数，并包含闭合类时曲线。在这一特定解中，类时路径可以返回自身的过去；这不表示在现实宇宙中能够实施时间旅行。

哥德尔把该解联系到关于时间客观流逝的哲学讨论。但闭合类时曲线本身并不能证明时间只是主观幻觉；这属于哲学解释，而非该解单独推出的物理结论。

```mermaid
flowchart LR
    A["爱因斯坦场方程"] -->|"构造含旋转的解"| B["哥德尔旋转宇宙解"]
    B -->|"该解所定义的时空"| C["存在闭合类时曲线"]
    C -->|"在此解的时空中"| D["类时路径可能返回到较早的事件"]
    D -->|"结论的适用范围"| E["仅凭此解不能证明我们的宇宙存在这种现象，也不能证明时间旅行可实现"]
```

资料来源: Gödel, [An Example of a New Type of Cosmological Solutions of Einstein’s Field Equations of Gravitation (1949)](https://journals.aps.org/rmp/abstract/10.1103/RevModPhys.21.447); Ellis and Hájek, [Contributions of K. Gödel to Relativity and Cosmology](https://doi.org/10.1017/9781316716939.004).

# 10. 哲学与上帝存在的本体论证明

哥德尔捍卫数学柏拉图主义，认为数学真理具有客观性，不依赖于人的定义或构造。

他借鉴与安瑟伦、莱布尼茨等人相关的论证，用关于“正属性”的公理，在高阶模态逻辑中形式化了一种本体论论证。其形式结论是：在所采用的前提和模态原则下，符合“类神者”定义的存在者必然存在。

这个结论依赖所用的公理和模态假设。可能性前提以及“正属性”的定义是否可接受，是与形式推导不同的问题。哥德尔本人没有发表这套论证；约1970年的手稿和丹娜·斯科特整理的另一个版本后来得到研究和发表。

一项2025年的形式化研究指出，1970年手稿中呈现的哥德尔公理和定义按原样形式化时会产生矛盾；该研究将修订后的体系与斯科特的另一版本分别讨论。

资料来源：[哥德尔与斯科特论证版本研究（2025）](https://link.springer.com/article/10.1007/s00605-025-02078-x)；[斯坦福哲学百科全书](https://plato.stanford.edu/entries/ontological-arguments/#Gode)。

# 11. 对[图灵](/zh-cn/p/turing/)与计算机科学的遗产

哥德尔不完备定理是计算理论发展史上的重要背景之一。不过，图灵并非直接套用哥德尔逻辑来发明图灵机。他提出了自己的计算模型，并在1936年的论文中证明，判定问题不存在通用解法。图灵明确区分了这一结果与哥德尔关于形式系统中独立命题的结果。大致同时，阿隆佐·丘奇也借助λ演算得到了相关的不可判定性结果。另见[停机问题](/zh-cn/p/halting-problem/)和[λ演算](/zh-cn/p/lambda-calculus-functional-programming/)。

罗杰·彭罗斯后来提出了把不完备性与人类思维是否可计算联系起来的论证。其前提存在争议，包括被建模形式系统的无矛盾性，以及人类能否识别其哥德尔命题为真的假设。仅凭不完备定理，不能证明人类思维不可计算，也不能据此给人工智能能力设定某个具体上限。

资料来源：[图灵（1936），*On Computable Numbers*](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf)、[丘奇（1936），*An Unsolvable Problem of Elementary Number Theory*](https://ics.uci.edu/~lopes/teaching/inf212W12/readings/church.pdf)及[斯坦福哲学百科全书](https://plato.stanford.edu/entries/goedel-incompleteness/)。

# 12. 晚年与逝世

十二指肠溃疡导致严重出血后，哥德尔一直严格控制饮食，体重显著下降。晚年他坚信有人要毒害自己，因此妻子阿黛尔会先尝他的食物。阿黛尔住院后，哥德尔拒绝进食，[MacTutor传记](https://mathshistory.st-andrews.ac.uk/Biographies/Godel/)对此有所记述。[高等研究院（Institute for Advanced Study）的传记](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy)称，他的消化系统疾病，尤其是拒绝进食，最终导致了他的死亡，并记载他于1978年1月14日在普林斯顿去世。另据[《斯坦福哲学百科全书》](https://plato.stanford.edu/entries/goedel/)，死亡证明记录的死因为“因人格障碍导致的饥饿与衰竭”。这里转述的是死亡证明上的记载，并将其与事件的传记叙述区分开来。

# 13. 结论：永恒的真理探索者

哥德尔的研究阐明了能够表达足够算术的形式系统在可证明内容方面的限制，并对逻辑学和数学基础产生了持久影响。他的完备性定理、集合论中的相对一致性结果、关于广义相对论的研究，以及对数学哲学的贡献，至今仍在不同领域受到讨论。

理解这些成果时，需要把每个定理的前提与由此延伸出的哲学解释区分开来。哥德尔的工作仍是思考数学证明之力量与局限的重要起点。

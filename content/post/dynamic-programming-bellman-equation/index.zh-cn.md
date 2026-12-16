---
title: "动态规划与贝尔曼方程"
slug: dynamic-programming-bellman-equation
description: "介绍动态规划子问题、0-1背包递推式和贝尔曼方程，明确容量约束与随机状态转移，并区分价值迭代和Q学习。"
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## 动态规划的思路

动态规划（DP）把问题表示为状态和子问题，保存已计算的值并重复利用。它可能比穷举快，但并非对所有问题都自动高效。计算量取决于状态数、每个状态的转移数和输入数值的大小。

最优子结构和重叠子问题通常说明DP可能有帮助，但它们更适合作为诊断特征，而非适用于所有DP形式的严格必要条件。朴素递归计算斐波那契数需要指数时间；记忆化或迭代只需 $O(n)$ 时间。

## 历史与名称

理查德·贝尔曼研究多阶段决策问题，并在20世纪50年代初发展了动态规划。他在后来的自传中回忆，自己在不利于数学研究的氛围下选择了“dynamic programming”这个名称。这是基于本人回忆的轶事，并不表示所有细节都得到独立证实。这里的“programming”指计划与优化，而不是编写代码。

## 记忆化与表格填充

自顶向下记忆化从所需状态出发，递归求解其依赖并缓存结果，可能跳过不可达状态；但要考虑递归深度和缓存大小。

自底向上表格填充按先算依赖、再算当前状态的顺序构造表格。它没有递归调用，所需状态也更明确。如果每一步只依赖少数旧值，有时可压缩内存；若要还原路径或选择，则可能需要保留完整表格。

## 示例：0-1背包

物品 $i$ 的重量为 $w_i$、价值为 $v_i$，在总重量不超过容量 $W$ 的前提下最大化总价值。每件物品最多选一次。假设容量为整数，令 $D_i(c)$ 表示从前 $i$ 件物品中选取、总重不超过 $c$ 时的最大价值，初始条件为 $D_0(c)=0$。

若物品 $i$ 放不下，就不能选择。放得下时，比较不选和选入两种情况：

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

这个条件避免查询负容量，也避免重复使用同一物品。完整表格的时间和空间复杂度为 $O(nW)$。运行时间取决于 $W$ 的数值而不只是其二进制位数，因此属于伪多项式时间。

## 贝尔曼方程

贝尔曼方程把最优价值拆成即时奖励与下一状态的最优价值。对于转移为确定函数 $f(s,a)$ 的折扣无限期问题，在适当有界性等假设下可写成：

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ 是状态 $s$ 下可选动作，$r$ 是即时奖励，$\gamma$ 是折扣因子。有限期问题和终止状态还需设置边界值，通常也要加入时间索引。

在马尔可夫决策过程（MDP）的随机转移中，要对下一状态取期望：

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

固定策略 $\pi$ 的贝尔曼期望方程会按 $\pi(a\mid s)$ 对动作取期望，而不是最大化。两种方程回答的问题不同。

## 价值迭代与Q学习

对于模型已知的有限折扣MDP，价值迭代反复应用贝尔曼最优算子。Q学习则是无模型方法，根据观测到的转移 $(s,a,r,s')$ 更新动作价值，而不显式获知转移模型。常见更新为：

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

两者都与贝尔曼最优性有关，但不是同一种计算过程。收敛需要充分探索、合适学习率等条件；大型问题还可能需要函数逼近等技术。

## 小结

DP定义状态、初始条件和转移，并重复利用所需子问题。贝尔曼方程用价值函数递归表示连续决策。正确的方程应说明动作、转移、时间范围、奖励和折扣等假设。

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)

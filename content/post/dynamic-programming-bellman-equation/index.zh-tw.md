---
title: "動態規劃與貝爾曼方程式"
slug: dynamic-programming-bellman-equation
description: "介紹動態規劃子問題、0-1背包遞迴式與貝爾曼方程式，明確說明容量限制與隨機狀態轉移，並區分價值迭代和Q學習。"
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## 動態規劃的概念

動態規劃（DP）把問題表示成狀態與子問題，儲存已計算的值並重複利用。它可能比窮舉快，但並非對所有問題都自動有效率。計算量取決於狀態數、每個狀態的轉移數與輸入數值大小。

最優子結構與重疊子問題通常表示DP可能有幫助，但比較適合作為診斷特徵，而非所有DP形式都必須滿足的嚴格清單。樸素遞迴計算費波那契數需要指數時間；記憶化或迭代則只需 $O(n)$ 時間。

## 歷史與名稱

理查・貝爾曼研究多階段決策問題，並於1950年代初期發展動態規劃。他在後來的自傳中回憶，自己在不利於數學研究的氛圍中選用了「dynamic programming」這個名稱。這是根據本人回憶的軼事，不代表每個細節都經過獨立證實。此處的「programming」指規劃與最佳化，不是撰寫程式碼。

## 記憶化與表格填充

由上而下的記憶化從目標狀態開始，遞迴求解相依子問題並快取結果，因此可能略過無法到達的狀態；但須注意遞迴深度與快取容量。

由下而上的表格填充依照先算相依狀態的順序建表，不必遞迴呼叫，也能明確列出所需狀態。若每一步只需要少數先前值，有時可以縮小記憶體；若要還原路徑或選擇，則可能需要保留完整表格。

## 範例：0-1背包問題

物品 $i$ 的重量為 $w_i$、價值為 $v_i$，在總重量不超過容量 $W$ 的條件下最大化總價值。每件物品最多選一次。假設容量為整數，令 $D_i(c)$ 表示從前 $i$ 件物品中選擇、總重不超過 $c$ 時的最大價值，初始條件為 $D_0(c)=0$。

若物品 $i$ 放不進去，就不能選。放得進去時，比較不選與選入兩種情況：

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

這個條件避免查詢負容量，也避免重複使用同一物品。填滿整張表需要 $O(nW)$ 時間與空間。執行時間取決於 $W$ 的數值，而不只是它的位元長度，因此是偽多項式時間。

## 貝爾曼方程式

貝爾曼方程式把最優價值拆成即時報酬與下一狀態的最優價值。對於以確定函數 $f(s,a)$ 轉移的折扣無限期問題，在適當有界性等假設下可寫為：

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ 是狀態 $s$ 下可採取的動作，$r$ 是即時報酬，$\gamma$ 是折扣因子。有限期間與終止狀態也需要明確的邊界值，通常還要加入時間索引。

在馬可夫決策過程（MDP）的隨機轉移中，需對下一個狀態取期望值：

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

固定策略 $\pi$ 的貝爾曼期望方程式會依照 $\pi(a\mid s)$ 對動作取期望，而不是取最大值。兩種方程式回答不同問題。

## 價值迭代與Q學習

若有限折扣MDP的模型已知，價值迭代會反覆套用貝爾曼最優算子。Q學習則是無模型方法，根據觀察到的轉移 $(s,a,r,s')$ 更新動作價值，不必明確知道轉移模型。常見更新式為：

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

兩者都與貝爾曼最優性有關，但不是同一種計算程序。收斂需要充分探索與適當學習率等條件；大型問題通常還會用到函數近似等技術。

## 重點

DP定義狀態、初始條件與轉移，並重複利用所需子問題。貝爾曼方程式透過價值函數遞迴表示連續決策。正確的方程式應交代動作、轉移、期間、報酬和折扣假設。

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)

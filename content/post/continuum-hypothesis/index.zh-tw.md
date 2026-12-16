---
title: "連續統假設：康托爾的問題及其相對於 ZFC 的獨立性"
description: "介紹連續統假設（CH）、哥德爾與科恩的相對無矛盾性結果及其數學背景。"
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Continuum Hypothesis", "Cantor", "Infinity", "Math"]
---

## 1. 導入：測量無限的大小

在數學世界中，「無限」的概念自古以來就是哲學爭論的焦點。然而，直到 19 世紀末[格奧爾格·康托爾](https://kenji.blog/zh-tw/p/cantor/)（[Georg Cantor](https://kenji.blog/zh-tw/p/cantor/)）出現之前，並不存在嚴格比較無限大小的數學方法。康托爾創立了集合論，並證明了無限也存在 **不同的大小** （勢、基數）。

考慮自然數集合 $\mathbb{N}$ 和實數集合 $\mathbb{R}$，透過[康托爾的對角線論證](/zh-tw/p/cantors-diagonal-argument/)，證明了實數集合比自然數集合「真正更大」。我們將自然數的基數記為 $\aleph_0$（阿列夫零），實數的基數記為 $\mathfrak{c}$（連續統基數）或 $2^{\aleph_0}$。根據康托爾定理，$\aleph_0 < 2^{\aleph_0}$。

此時康托爾產生了一個自然的疑問：「是否存在一個集合，其基數剛好介於自然數基數與實數基數 **之間** ？」
這正是後來震撼數學基礎論的 **連續統假設** （[Continuum Hypothesis](https://kenji.blog/zh-tw/p/continuum-hypothesis/), CH）的開端。

## 2. 連續統假設（CH）的嚴格定義

連續統假設的公式化表述如下。

> **連續統假設 (CH)**
> 不存在一個集合，其基數嚴格大於自然數基數 $\aleph_0$ 且嚴格小於實數基數 $2^{\aleph_0}$。
> 也就是說，$\aleph_1 = 2^{\aleph_0}$。

在這裡，$\aleph_1$ 指的是大於 $\aleph_0$ 的下一個無限基數。如果 CH 為真，則實數集合的大小就是僅次於自然數集合的下一個無限。

### 透過 KaTeX 呈現的數學公式

在數學上，對於任意無限集合 $S$，其冪集 $\mathcal{P}(S)$ 的基數嚴格大於原集合的基數（康托爾定理）。
$$ |S| < |\mathcal{P}(S)| $$
因此，對於自然數集合 $\mathbb{N}$，
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
是成立的。CH 主張這兩者之間不存在其他基數。

## 3. 希爾伯特的第一個問題

1900年，在巴黎舉行的國際數學家大會上，[大衛·希爾伯特](https://kenji.blog/zh-tw/p/hilbert/)（David Hilbert）提出了 23 個數學問題。**第一個問題** 涉及連續統假設與良序定理（按當時的表述，是將實數集合良序化的問題）。因此，把整個第一問題簡單說成「證明連續統假設」並不準確。

## 4. 集合論的公理化：ZFC 公理系統

**ZFC 公理** 是集合論的一種重要形式化基礎，由恩斯特·策梅洛（Ernst Zermelo）、阿道夫·弗蘭克爾（Adolf Fraenkel）等人的工作逐步建立。ZFC 指包含選擇公理的策梅洛－弗蘭克爾集合論，在數學中廣泛使用；數學基礎也有其他體系。

一種常見的列法將分離與替換分別列為公理模式；總數會依公理的分組方式而異：
1. 外延公理
2. 空集合公理
3. 配對公理
4. 聯集公理
5. 冪集公理
6. 分離公理模式（按可定義性質選取子集）
7. 替換公理模式（取可定義函數作用於集合所得的像）
8. 無窮公理
9. 基礎公理（正則公理）
10. [選擇公理](/zh-tw/p/axiom-of-choice-and-zorns-lemma/)（Axiom of Choice）


數學家們試圖利用這些公理來判定 CH 的真偽。

## 5. [庫爾特·哥德爾](https://kenji.blog/zh-tw/p/godel/)與可構成宇宙

1940 年，[庫爾特·哥德爾](https://kenji.blog/zh-tw/p/godel/)證明：**如果 ZFC 無矛盾，則 ZFC+CH 也無矛盾**。這是相對無矛盾性結果，並不表示他證明了 ZFC 本身無矛盾。

哥德爾研究了可構成宇宙 $L$。其中 ZFC 公理和 CH 均成立。因此，如果 ZFC 無矛盾，加入 CH 不會產生矛盾。單憑這項結果還不能說明 ZFC 無法證偽 CH。

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. 保羅·科恩與「力迫法」

1963 年，保羅·科恩（Paul Cohen）利用 **力迫法** 證明：**如果 ZFC 無矛盾，加入 CH 的否定後的 ZFC 也無矛盾**。

力迫法以相對於基礎模型 $M$ 泛型的濾子 $G$ 建構擴張模型 $M[G]$。在適當條件下，可以得到滿足 ZFC 且 CH 為假的模型。令連續統的基數為 $\aleph_2$ 是這類建構的一個例子。

```mermaid
graph TD
    M["基模型 (ZFC)"]
    G["泛型濾子"]
    MG["泛型擴展 M[G]"]
    M -->|"力迫"| MG
    G -->|"加入至"| MG
    MG -->|"滿足"| NOT_CH["非 CH"]
```

## 7. 結論：無法證明也無法證偽的「獨立性」

結合兩人的結果可知，在假設 ZFC 無矛盾的前提下，ZFC 既不能證明 CH，也不能證明其否定。因此，CH 在這個意義上獨立於 ZFC。

這表示，單靠 ZFC 無法決定連續統的基數。此問題與[哥德爾不完備定理](https://kenji.blog/zh-tw/p/godels-incompleteness-theorems/)引出的基礎論問題有關，但不能把 CH 的獨立性直接等同於不完備定理的一個實例。

### 現代集合論的展望

即使連續統假設被證明是獨立的，數學家們也沒有因此停止思考。時至今日，人們仍在嘗試透過在 ZFC 中添加新公理（如大基數公理或力迫公理等）來決定連續統假設的真偽。

例如，根據威廉·休·伍丁（W. Hugh Woodin）等人的研究，在 $\Omega$-邏輯等框架下，如果假設某種強公理，認為 CH 為「假」是比較自然的觀點被提了出來。另一方面，也有其他觀點認為 CH 為「真」是比較理想的，至今尚未得出最終結論。

## 8. 深入探索數學背景

為了加深對連續統假設的理解，讓我們仔細看看序數（Ordinal numbers）與基數（Cardinal numbers）的概念。

### 序數與良序集合
序數是將集合的「排列方式」抽象化後的概念。自然數集合 $\mathbb{N}$ 按通常的小於關係構成良序。我們將這種整體的排列類型稱為 $\omega$（Omega）。$\omega$ 之後跟著 $\omega+1, \omega+2, \dots$ 無限延伸，接著是 $\omega+\omega, \omega \times \omega, \omega^{\omega}$。這些全都是可數的（與自然數基數相同）。

如果考慮所有可數序數的集合，它本身也構成一個良序集合，而其序型不再是可數的。這被稱為第一個不可數序數，記為 $\omega_1$。$\omega_1$ 的基數即為 $\aleph_1$。

### 阿列夫數（Aleph Numbers）
康托爾將無限基數由小到大命名為 $\aleph_0, \aleph_1, \aleph_2, \dots$。
- $\aleph_0$ : 自然數 $\mathbb{N}$ 的基數
- $\aleph_1$ : $\omega_1$ 的基數（所有可數序數集合的基數）
- $\dots$

CH 主張 $2^{\aleph_0} = \aleph_1$。如果 CH 為假，則可能會變成更大的基數，例如 $2^{\aleph_0} = \aleph_2$ 或 $2^{\aleph_0} = \aleph_{\omega+1}$（不過根據柯尼希定理，有 $2^{\aleph_0} \neq \aleph_{\omega}$ 等限制）。

### 科恩力迫法的機制
力迫法是一項非常深奧的技術，但其核心概念如下。
對於基本模型 $M$，考慮一個條件（Poset）集合 $P$，這些條件「一點一點地」近似一個新的子集。我們在 $P$ 中找到一個收集了不矛盾條件的濾子 $G$（稱為泛型濾子，這是一個不屬於 $M$ 的特殊物件），將 $G$ 加入到 $M$ 中，產生新模型 $M[G]$。

科恩構建了一種力迫法，大量地（例如 $\aleph_2$ 個）加入從自然數映射到 $\{0, 1\}$ 的函數（相當於實數）。結果在 $M[G]$ 中實數的數量達到 $\aleph_2$ 個以上，使得 CH 變為假。

## 9. 哲學意涵

CH 的獨立性也與數學哲學有關，但不同立場內部並非一致。
- **一種柏拉圖主義觀點**認為數學對象獨立於人的符號而存在，CH 因而有客觀真值；持這種觀點的人對哪些公理應被接受仍可能有不同意見。
- **形式主義的一種側重點**是研究形式系統及其證明。ZFC+CH 與 ZFC+¬CH 的相對無矛盾性，是比較採用不同公理的體系的一個例子。把形式主義簡化為「數學只是一場遊戲」並不準確。

## 10. 總結

[格奧爾格·康托爾](https://kenji.blog/zh-tw/p/cantor/)夢想著探索無限階層，卻在哥德爾與科恩兩位天才的手中，迎來了「無法證明也無法證偽」的戲劇性結局。然而，這絕不意味著數學的失敗。相反地，它催生了力迫法這個強大的工具，將集合論這個領域發展得前所未有的豐富且複雜。

連續統假設至今仍持續向我們拋出「無限究竟是什麼」「數學真理究竟是什麼」這些根本的問題。

## 補充：關於無限的進一步思考

數學中對無限的探索，從康托爾之後一直活躍到現代。自連續統假設的獨立性被證明以來，我們學會了可以透過[選擇公理](/zh-tw/p/axiom-of-choice-and-zorns-lemma/)系統來描繪出各種不同的「宇宙」。數學物件究竟是實際存在於物理世界中，還是人類精神的純粹產物，這個爭論也與資訊理論及量子力學中處理無限的方式產生交集，邁入了一個新的階段。

### 參考文獻

- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.
- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.
- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.

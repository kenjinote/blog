---
title: "不執行程式，如何驗證它符合指定性質？形式化驗證與模型檢測"
description: "本文介紹戴克斯特拉的格言、萊斯不可判定性定理、弗洛伊德-霍爾邏輯、Z3 SMT 求解器、時序邏輯與模型檢測（TLA+）、亞利安 5 號事故、抽象解釋和互動式定理證明，並說明形式化驗證如何在明確的模型與假設下檢查指定性質及其能力界限。"
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "計算機科學"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. 測試的限制與不可判定性：為何通過100萬次測試本身不足以證明程式正確

### 1.1 戴克斯特拉的不朽名言與輸入空間的指數級爆炸

圖靈獎得主、結構化程式設計先驅<strong>艾茲格·戴克斯特拉（Edsger W. Dijkstra）</strong>在1970年出版的*Notes on Structured Programming*中寫下了這句有關測試的名言。[原始資料（EWD 268）](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> （程式測試可以用來證明Bug的<strong>存在</strong>，但絕不能用來證明Bug的<strong>不存在</strong>！）

在現代軟體工程中，單元測試、整合測試與模糊測試（Fuzzing）構成了品質保障的基石。然而，從嚴格的數學角度來看，任何有限次數的動態測試都無法窮盡程式的全部可能行為。考慮一個僅接收兩個64位元有號整數 `(x, y)` 的純函數，其可能的輸入組合總數高達：

若已窮舉檢查有限輸入域中的所有情況，有限測試可以證明程式在該輸入域內符合某項性質。但通過非窮舉的樣本測試，通常不能證明程式對所有輸入都正確。
$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3.4028 \times 10^{38}$$

即使動用每秒執行10億次（$10^9$次）測試的超級電腦，窮舉這一個簡單函數的全部輸入也需要約 <strong>$1.08 \times 10^{22}$ 年</strong>——相當於宇宙年齡（約 $1.38 \times 10^{10}$ 年）的7800億倍！如果再加上堆積記憶體指標、網路封包亂序以及多執行緒排程的非確定性交錯（Interleaving），執行空間可能無界或無限，具體取決於模型和假設。

2006年，Google工程師<strong>約書亞·布洛赫（Joshua Bloch）</strong>揭露了潛伏在Java標準函式庫（`java.util.Arrays.binarySearch`）中長達<strong>9年</strong>的<strong>二分搜尋整數溢位Bug</strong>：

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ 致命算術溢位：當 low + high >= 2^31 時變為負數！
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Bloch的報告指出，JDK版本中的這項缺陷直到造成實際程式故障並被回報，約<strong>9年</strong>後才被發現。當陣列夠大，使 `low + high` 超過32位元有號整數上限 $2^{31}-1 = 2,147,483,647$ 時，加法會發生二補數溢位而變成負數，導致 `ArrayIndexOutOfBoundsException`。若測試沒有涵蓋相應的陣列規模與搜尋區間，就可能漏掉這個邊界問題。[Bloch的報告](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

### 1.2 圖靈停機問題（1936）與萊斯定理（1953）

為何通用分析器不能對每個程式 $P$ 和每個輸入都判定程式是否會終止？停機問題排除了對所有程式與輸入都永遠終止並給出正確答案的判定器。萊斯定理將此限制推廣至程式所計算部分函數的非平凡外延性質：

<strong>艾倫·圖靈的停機問題（Halting Problem, 1936）</strong>與<strong>亨利·戈登·萊斯的萊斯定理（Rice's Theorem, 1953）</strong>給出了否定回答：

$$\text{定理（Rice, 1953）：部分可計算函數的任何非平凡外延性質 } \mathcal{S} \text{ 都不可判定。}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

萊斯定理適用於程式所計算部分函數的非平凡外延性質；它不會直接判定除以零等執行時事件。證明某個具體事件不可判定，必須另行形式化並建立歸約。因此，通用分析器不能判定任意圖靈完備程式的所有停機問題與這類外延性質。實用工具會限制支援範圍，或將部分情況留作未決。

### 1.3 面對不可判定性，形式化驗證能證明什麼

形式化驗證並未消除不可判定性的界限；它是在明確的模型與假設範圍內證明指定性質。若可靠分析證明過度近似集合不包含模型化的危險狀態，結論也只適用於該模型中的這項性質，不代表程式沒有任何其他缺陷。有些方法需要人工提供迴圈不變式，分析工具也可能回報警告、`unknown`或逾時，而不是證明。

```mermaid
flowchart TD
    A["任意程式的一般可達性與安全性問題（部分問題可由停機問題歸約證明不可判定）"] --> B["形式化驗證的四大核心支柱"]
    B --> C["支柱 1: 演繹驗證 (Floyd-Hoare邏輯與SMT)"]
    B --> D["支柱 2: 模型檢測 (時序邏輯與TLA+)"]
    B --> E["支柱 3: 抽象解釋 (伽羅瓦連接與Astrée)"]
    B --> F["支柱 4: 互動式定理證明 (Coq / Lean 4 / Isabelle)"]
    C --> C1["提供迴圈不變式 I；Z3 嘗試在支援的理論範圍內自動證明生成的 VC"]
    D --> D1["將系統建模為有限狀態 Kripke 結構 M，用 BDD/SAT/IC3 符號化探索狀態空間"]
    E --> E1["自動計算可靠過近似 R_exact ⊆ γ(a#)，證明 γ(a#) ∩ Bad = ∅"]
    F --> F1["依系統而異，形式證明由可信核心或推論規則檢查"]
```

設程式 $P$ 的真實可達狀態集為 $\mathcal{R}_{\text{exact}}$，危險狀態集為 $\mathcal{B}$。驗證器透過構造一個過近似包絡集合 $\mathcal{R}_{\text{approx}} \supseteq \mathcal{R}_{\text{exact}}$，只要證明：

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

因此，只要可靠地分析所得過近似集合，並證明它與模型定義的危險狀態集不相交，就能在指定模型與假設下得出：程式不會進入該危險狀態集；此結論不需執行程式，但也不超出所分析的性質。

---

## 2. 第一支柱：演繹驗證 —— 弗洛伊德-霍爾邏輯、最弱前置條件與SMT求解器

### 2.1 霍爾三元組（Hoare Triple）與部分正確性、完全正確性

1969年，<strong>東尼·霍爾（C. A. R. Hoare）</strong>在羅伯特·弗洛伊德工作的基礎上提出了<strong>弗洛伊德-霍爾邏輯（Floyd-Hoare Logic）</strong>。其核心是<strong>霍爾三元組</strong>：

$$\{P\}\; C \;\{Q\}$$

其中 $P$ 為<strong>前置條件（Precondition）</strong>，$C$ 為程式命令，$Q$ 為<strong>後置條件（Postcondition）</strong>。
- <strong>部分正確性（Partial Correctness）</strong>：若初始狀態滿足 $P$，且 $C$ <strong>如果終止</strong>，則終止狀態必滿足 $Q$。
- <strong>完全正確性（Total Correctness）</strong>：若初始狀態滿足 $P$，則 $C$ <strong>必然在有限步內終止</strong>，且終止狀態滿足 $Q$。

### 最弱前置條件演算

最弱前置條件（wp）演算將後置條件 $Q$ 轉換為初始狀態上的最弱述詞，並保證命令 $C$ 終止且滿足 $Q$。例如：$\mathrm{wp}(\mathrm{skip},Q)=Q$、$\mathrm{wp}(x:=E,Q)=Q[E/x]$、$\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$；條件分支則將各分支在其守衛下的證明義務合取。迴圈的驗證條件包括不變式的初始化與保持，以及離開迴圈時的條件。完全正確性還需要一個在良基序中遞減的度量。這些義務有助於組織證明，但無法自動完成任意程式的完整驗證。[Dijkstra，EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 霍爾邏輯的核心推理規則與迴圈不變式（Loop Invariant）

霍爾邏輯將程式語法映射為形式推理規則：

1. <strong>賦值公理（Assignment Axiom）</strong>：
   $$\frac{}{\{Q[E/x]\}\; x := E \;\{Q\}}$$
   要使賦值 $x := E$ 後滿足 $Q$，賦值前必須滿足將 $Q$ 中所有自由變數 $x$ 替換為 $E$ 後的邏輯式 $Q[E/x]$；替換時須避免變數捕獲，必要時先重新命名量詞束縛的變數。
2. <strong>順序複合與條件分支規則</strong>：
   $$\frac{\{P\}\; C_1 \;\{R\} \qquad \{R\}\; C_2 \;\{Q\}}{\{P\}\; C_1 ; C_2 \;\{Q\}}, \qquad \frac{\{P \land B\}\; C_1 \;\{Q\} \qquad \{P \land \neg B\}\; C_2 \;\{Q\}}{\{P\}\; \text{if } B \text{ then } C_1 \text{ else } C_2 \;\{Q\}}$$
3. <strong>While迴圈規則（部分正確性與完全正確性）</strong>：
   為了在不展開無限迴圈的前提下證明迴圈正確，必須引入在每次迭代前後恆成立的<strong>迴圈不變式（Loop Invariant）</strong> $I$，以及取值於自然數 $\mathbb{N}$ 且每次迭代嚴格遞減的<strong>秩函數（Ranking Function / Loop Variant）</strong> $V$：
   $$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

1975年，戴克斯特拉進一步提出<strong>最弱前置條件演算（Weakest Precondition, $\text{wp}(C, Q)$）</strong>，將 $\{P\}\; C \;\{Q\}$ 的證明自動轉化為純數學<strong>驗證條件（Verification Condition, VC）</strong>：$P \implies \text{wp}(C, Q)$。

<strong>wp 規則簡述。</strong> [EWD 472（1975年原文）](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)計算從期望的後置條件 $Q$ 開始，往前面的敘述倒推：

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

驗證迴圈時，需要提供不變式並證明其初始化、每輪維持，以及離開迴圈時的條件；這些只能證明部分正確性。若要證明完全正確性，還需要一個依良基順序逐輪嚴格遞減的度量。下文 Dafny 範例中的 `decreases high - low` 就負責這項證明。這些驗證條件不代表任意程式都能全自動驗證。
### 2.3 用 Dafny 說明二分搜尋的規格與證明條件

說明：Dafny 的 `int` 代表無界數學整數，因此這個範例本身不能證明定寬機器整數不會溢位。若要驗證這點，必須使用 `bv32` 等位元向量型別或明確的範圍限制建模。證明只適用於已寫明的規格與假設。此範例僅供說明；程式碼已做靜態檢視，但未在 Dafny 中執行。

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
    var mid := low + (high - low) / 2; // Dafny int 是數學整數；機器整數溢位需另行建模。
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

當迴圈退出時，不變式 $0 \le \text{low} \le \text{high}$ 與迴圈條件否定 $\neg(\text{low} < \text{high})$ 結合，立即導出 $\text{low} = \text{high}$，半開區間 $[\text{low}, \text{high})$ 坍縮為空集 $\emptyset$，從而直接證明整個陣列中都不存在 `key`！

---

### SMT 求解器與符號執行

SMT 求解器在布林 SAT 搜尋上結合受支援的背景理論，例如線性算術、未解釋函數的等式、定寬位元向量與陣列。在 DPLL(T)/CDCL(T) 架構中，SAT 引擎與各理論的求解器協同運作。如果驗證條件的否定不可滿足（`unsat`），則該條件在編碼的理論與假設下成立；`sat` 會提供反例模型。求解器也可能回傳 `unknown` 或逾時。

**符號執行**使用符號輸入，而非某個具體輸入。遇到分支時，工具將分支條件或其否定加入路徑條件，並詢問 SMT 求解器該路徑是否可滿足。這能為已探索的路徑產生具體測試輸入；但路徑數可能迅速增加，因此不保證遍歷所有路徑。[Z3 文件](https://z3prover.github.io/papers/programmingz3)、[KLEE 概覽](https://github.com/klee/klee/blob/master/docs/overview)

## 3. 第二支柱：模型檢測與時序邏輯 —— 並行與分散式系統的全狀態空間探索

### 3.1 克里普克結構（Kripke Structure）與時序邏輯（LTL / CTL）

對於作業系統鎖、CPU快取一致性協定以及Amazon S3、DynamoDB等24小時執行的<strong>並行與分散式反應式系統（Reactive Systems）</strong>，2007年圖靈獎得主<strong>克拉克（Clarke）</strong>、<strong>愛默生（Emerson）</strong>、<strong>希法基斯（Sifakis）</strong>創立了<strong>模型檢測（Model Checking, 1981）</strong>，2013年圖靈獎得主<strong>萊斯利·蘭伯特（Leslie Lamport）</strong>創立了 <strong>TLA+</strong>。

系統被建模為克里普克結構 $M = (S, S_0, R, L)$。利用阿米爾·普努埃利（Amir Pnueli）引入的<strong>線性時序邏輯（LTL）</strong>與<strong>計算樹邏輯（CTL）</strong>，我們可以精確刻畫系統的兩類核心屬性：

1. <strong>安全性（Safety — 「壞事永遠不會發生」）</strong>：例如互斥鎖絕不讓兩個行程同時進入臨界區：
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>活性（Liveness — 「好事最終一定會發生」）</strong>：例如行程請求鎖後最終一定能獲得鎖（無飢餓性）：
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

此公式表達進展要求，但本身不能保證實作一定會推進。如果進展取決於排程，應明確列出相關動作的公平性假設；否則，模型可能允許一個持續可執行的程序被無限期延後。

### 3.2 比奇自動機（Büchi Automata）、符號模型檢測（BDD/IC3）與AWS TLA+實踐

LTL模型檢測器（如<a href="https://spinroot.com/spin/Man/ltl.html">SPIN</a>）將性質否定 $\neg \varphi$ 轉化為接受無限字的<strong>比奇自動機（Büchi Automaton）</strong> $A_{\neg \varphi}$，並透過檢驗同步乘積自動機是否為空集：

$$\mathcal{L}(M \times A_{\neg \varphi}) = \emptyset$$

來驗證系統。一旦找到可達的接受強連通分量（形成套索的循環），工具會給出一條模型中的反例軌跡。該軌跡能否在實際實作中重現，取決於模型與實作的對應關係。

符號模型檢測可以用 BDD 等方式表示狀態集合與轉移關係，並在不逐一列舉狀態的情況下計算可達性。表示大小高度取決於模型結構與變數順序：有些問題中的 BDD 很精簡，另一些問題中則可能急遽膨脹。因此沒有通用的狀態數上限或效能保證。

針對 DynamoDB 的複製與容錯演算法，[AWS 論文](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf)報告了一個可能導致資料遺失的錯誤；呈現該錯誤的最短反例軌跡包含 35 個高階步驟。這是模型及其假設下的軌跡，不代表正式環境的所有行為都已建模，也不代表測試無法發現該錯誤。

---

### 狀態空間增長：BDD、BMC、k 歸納與 IC3/PDR

程序與變數增加時，可能狀態數會快速成長。**二元決策圖（BDD）**以布林函數表示狀態集合；表示有時可以很精簡，但大小高度取決於模型結構與變數順序，也可能急遽膨脹。

**有界模型檢測（BMC）**將轉移關係展開至界限 $k$，並以 SAT 檢查該範圍內是否有路徑到達錯誤狀態。`sat` 會提供反例路徑；`unsat` 只排除截至 $k$ 所編碼的路徑。若要證明無界安全性，還需要完備性界限或其他證明論據。**k 歸納法**結合前 $k$ 步的基礎案例與歸納步驟：任意連續 $k$ 個安全狀態都須推出下一狀態安全；有時還需要更強的不變式。

**IC3/PDR**專注於安全性檢查，透過 SAT 查詢逐步學習歸納子句，可能得到歸納不變式或反例路徑。這些方法互為補充，但通常都無法消除狀態空間爆炸。[BDD 論文](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf)、[BMC 論文](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf)、[SAT 歸納論文](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf)、[IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. 第三支柱：抽象解釋（Abstract Interpretation）與亞利安5號火箭爆炸的慘痛教訓

### 4.1 1996年6月4日：亞利安5號 Flight 501 事故

調查委員會報告指出，主引擎點火約37秒後（離地約30秒後），飛行器失去導引與姿態資訊，並在H0+39秒時因空氣動力負載而解體；搭載的4顆Cluster衛星也一併損失。待命SRI先在H0+36.7秒停止，約50毫秒後，運作中的SRI因相同原因停止。機載電腦把運作中SRI送出的診斷資訊誤認為飛行資料，因而向噴嘴發出大幅修正指令。

事故經過與技術結論見於 <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">Ariane 501 調查委員會原始報告（英文 PDF）</a>。報告指出，沿用自亞利安4號的Ada對準模組因舊有需求，在離地後仍運作約40秒。將與水平速度相關的BH值從64位浮點數轉為16位有號整數時，數值超出可表示範圍。由於該轉換未針對Operand Error設置保護，這項錯誤觸發軟體例外並使SRI停止運作。


### 4.2 抽象解釋（1977）與 Astrée 在空中巴士 A340 的已記錄成果

法國計算機科學家<strong>帕特里克·庫索（Patrick Cousot）</strong>與<strong>拉迪亞·庫索（Radhia Cousot）</strong>於1977年提出的<strong>抽象解釋（Abstract Interpretation）</strong>早於亞利安5號事故。這套理論為可靠過度近似程式行為的靜態分析提供數學基礎；在模型與假設合適時，可用來證明指定的執行期安全性質。僅憑這套理論，不能斷言某個分析器必然會發現亞利安5號的特定故障。

抽象解釋在<strong>具體域</strong> $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ 與<strong>抽象域</strong> $(\mathcal{A}, \sqsubseteq^\#)$（如區間域 Intervals $[a,b]$、八邊形域 Octagons $\pm x \pm y \le c$、凸多面體域 Polyhedra）之間建立<strong>伽羅瓦連接（Galois Connection）</strong>：

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{滿足} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

為了描述可達性，令 $S_0$ 為初始狀態集合，$\operatorname{Post}(S)$ 為從 $S$ 經過一步可達的後繼狀態集合。定義 $F(S)=S_0 \cup \operatorname{Post}(S)$；其最小不動點就是所有可達狀態。如果抽象轉換是可靠的，且 $a^{\#}$ 包含初始狀態並滿足 $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$，那麼 $a^{\#}$ 就包含所有可達狀態。加寬算子可以幫助在有限步內求得這樣的可靠後不動點，但結果不一定是最小抽象不動點；精度取決於抽象域和分析設定。

設 $\mathcal{B}$ 為模型中定義的錯誤狀態集合。若 $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$，則分析表明，在該模型的語意與假設範圍內，這些狀態不可達。這不代表模型之外也沒有錯誤。

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["具體域 C = P(Σ)"]
        S["具體狀態集合 S"] -->|"單步轉移 Post"| FS["後繼狀態集合 Post(S)"]
        LFP_C["可達狀態 R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["抽象域 A (區間域 / 八邊形域 / 凸多面體域)"]
        A_elem["抽象狀態 a#"] -->|"抽象單步轉移 Post#"| FA["抽象後繼 Post#(a#)"]
        LFP_A["可靠的抽象後不動點 a#，且 S₀ ⊆ γ(a#)（可用加寬算子 ∇ 求得）"]
    end
    S -->|"抽象化函數 α(S)"| A_elem
    FA -->|"具體化函數 γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"可靠的過近似：R_exact ⊆ γ(a#)"| LFP_C
```

靜態分析器 <strong>Astrée</strong>旨在證明支援的 C 程式中不存在指定的執行期錯誤。根據專案紀錄，2003年11月，Astrée 自動分析了空中巴士 A340 主飛控系統的 Fly-by-Wire 軟體（132,000 行 C 程式碼），並證明沒有執行期錯誤。在一台 2.8 GHz、32 位元、記憶體 300 MB 的電腦上，分析耗時 1 小時 20 分鐘。這是安全關鍵反應式軟體首次達成零誤報的公開紀錄。此結論僅適用於所分析的執行期錯誤、程式及模型假設，並不表示軟體不存在所有類型的缺陷。2004年起，Astrée 也擴充用於分析 A380 系列的電傳飛控程式碼。[Astrée 專案概覽](https://www.astree.ens.fr/)

---

### 4.3 數值抽象域：區間、八邊形與凸多面體

數值抽象域的差異，在於能保留哪些變數關係。**區間域**分別追蹤每個變數的上下界，結構簡單，但通常無法保留 $x=y$ 這類關係。**八邊形域**表示 $\pm x_i \pm x_j \le c$ 形式的限制。因此執行 `y := x` 後，它能保留 $x=y$，並由 `z := x - y` 推得 $z=0$。**凸多面體域**可表示一般線性不等式，因而能表達更豐富的關係。

| 抽象域 | 限制形式 | 主要取捨 |
| :--- | :--- | :--- |
| 區間 | $l_i \le x_i \le u_i$ | 計算成本較低；會失去變數間關係 |
| 八邊形 | $\pm x_i \pm x_j \le c$ | 保留成對關係；標準 DBM 閉包處理有理數/實數限制時成本為 $O(n^3)$；高精度整數處理在最壞情況下可能達到 $O(n^4)$ |
| 凸多面體 | 一般線性不等式 | 表達能力強；最壞情況下成本可能隨維度、表示方式與操作呈指數成長 |

靜態分析通常對可達狀態進行可靠的過度近似，因此可能產生誤報。結論僅適用於所分析的性質、模型與假設。[八邊形域論文](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf)、[凸多面體成本討論](https://doi.org/10.1016/j.entcs.2018.03.004)

迴圈分析通常透過反覆計算抽象狀態來近似不動點。<strong>加寬運算子（widening，∇）</strong>藉由外推遞增序列加速收斂，使計算在有限步內到達可靠的後不動點。縮窄可能改善精度，但結果取決於運算子與迭代順序，通常不能保證是最小抽象不動點。[Cousot 與 Cousot 1977 年原論文](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

計算成本也不同：八邊形域的標準差分界矩陣（DBM）閉包運算處理有理數/實數限制時耗時為 $O(n^3)$；高精度整數處理在最壞情況下可能達到 $O(n^4)$；凸多面體運算在最壞情況下具有關於維度的指數複雜度。實際成本取決於表示方式與具體運算。

## 5. 互動式定理證明與已驗證軟體系統

Curry-Howard 對應直接適用於 Coq/Rocq、Lean 4 這類相依型別系統：命題對應型別，證明對應項（term）。而 Isabelle/HOL 採用 LCF 風格的推論架構。下文的 CompCert 與 seL4 案例展示了在形式化規格範圍內證明的性質。

Coq/Rocq 的核心語言是 <strong>Calculus of Inductive Constructions（CIC）</strong>；Lean 4 核心檢查的是加入歸納型別的 <strong>Calculus of Constructions</strong> 變體。兩者都以相依型別理論為基礎（<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">Rocq 規格</a>；<a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean 核心參考</a>）。
1. <strong>CompCert（Xavier Leroy, INRIA）</strong>：以 Coq 驗證的 C 編譯器。Csmith 測試（PLDI 2011）未在 CompCert 經驗證的中端發現錯誤程式碼生成問題，但在 GCC 與 LLVM 中發現了問題。這是針對受測部分的測試結果，並非不存在所有缺陷的一般保證。 在三年的測試期間，研究者向開發者回報了325多個先前未知的編譯器錯誤。[Csmith 研究（PLDI 2011）](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4（Gerwin Klein 等）</strong>：最初的證明顯示，經驗證的 C 實作符合抽象規格。當時證明涵蓋約 7,500 行 C，並假設編譯器、組合語言、開機程式碼與硬體正確。後續針對特定組態與平台補上二進位正確性及安全性證明；這些結果不能一概套用於所有 seL4 組建。 [CompCert 文件](https://compcert.org/doc/), [seL4 2009 年論文](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [驗證範圍](https://sel4.org/Verification/proofs.html), [證明統計](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| 驗證範式 | 數學基礎 | 代表工具與語言 | 自動化程度 | 工業界標竿應用 | 核心優勢與折衷 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. 演繹驗證</strong> | 霍爾邏輯、最弱前置條件 $\text{wp}$、SMT求解器 | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | 半自動（人工/AI提供不變式，SMT自動證明） | 密碼學、航空管制、<a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2（以Dafny驗證）</a>與<a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a>（Dafny模型經過證明，Rust實作經差異測試） | 可相對於形式規格證明指定的功能屬性；結論取決於該規格及其假設，通常也需要建立迴圈不變式。 |
| <strong>2. 模型檢測</strong> | Kripke結構、時序邏輯 (LTL/CTL)、比奇自動機、BDD | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | 給定有限狀態模型與待檢性質後，狀態空間探索會自動進行（<a href="https://spinroot.com/spin/Man/Manual.html">SPIN官方手冊</a>） | <strong>AWS S3 / DynamoDB</strong>、Paxos/Raft協定、CPU電路 | 可在所分析的模型中產生具體反例軌跡；是否對應實作中的實際情況取決於模型與實作的對應關係，狀態空間爆炸仍是限制。 |
| <strong>3. 抽象解釋</strong> | 完備格、伽羅瓦連接與不動點近似 | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | 對支援的屬性可自動分析；仍須檢查假設與警示 | Astrée 對空中巴士 A340 飛控的分析；之後擴充至 A380 | 分析大型程式中的指定安全屬性；過度近似可能產生誤報。 |
| <strong>4. 互動式定理證明</strong> | Coq/Rocq 與 Lean 4：Curry-Howard 對應／相依型別理論<br>Isabelle/HOL：高階邏輯（HOL）／LCF 風格推論 | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq 和 Lean 以小型核心檢查證明項；Isabelle/HOL 則採用 LCF 風格的可信推論規則 | CompCert、seL4 的已驗證屬性，以及 <a href="https://project-everest.github.io/record/">Project Everest 的 TLS 1.3 記錄層</a> | 在明確假設下保證指定屬性；證明成本較高。 |

大型語言模型（LLM）可以提出程式碼、不變式與證明策略的候選方案，但輸出可能有誤。形式化驗證器只會針對形式化命題及其假設檢查結果，不能保證不存在所有缺陷。

seL4 最初的功能正確性驗證約耗費 20 人年證明工作；專案報告指出，設計、文件、實作與驗證總計約 25 人年。這是該專案的實際數據，不是通用工時估算。[seL4 驗證統計](https://trustworthy.systems/projects/OLD/l4.verified/numbers) [2009 seL4 proof paper](https://trustworthy.systems/publications/nicta_full_text/3783.pdf)

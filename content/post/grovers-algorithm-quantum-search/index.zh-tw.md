---
title: "Grover 演算法：量子電腦能將搜尋速度提升到多快？"
description: "量子搜尋演算法的詳細解說、數學背景、使用 Qiskit 的實作，以及對密碼技術的影響。"
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. 前言：非結構化搜尋與量子計算

搜尋出現在許多計算任務中，例如尋找資料庫記錄或測試候選密碼金鑰。有些問題（例如尋找最佳路線）具有可利用的結構，不應一概視為非結構化搜尋。

此處考慮在 $N$ 個候選項目中搜尋，唯一可用的測試是判斷候選項目是否為解。若只有一個解，古典預言機搜尋最壞需要 $N$ 次查詢；若解的位置均勻隨機，平均約需 $N/2$ 次。在標準查詢複雜度模型中，Grover量子演算法將查詢數降至 $O(\sqrt{N})$，對這個問題達成二次改善。可參閱Grover原論文及後續的最佳性證明。([Grover，1996](https://arxiv.org/abs/quant-ph/9605043)；[Zalka，1999](https://arxiv.org/abs/quant-ph/9711070))

$O(N)$和$O(\sqrt{N})$表示預言機查詢次數，不包括實作預言機、準備資料、存取記憶體，以及總執行時間與耗能的成本。因此，這項結果不是所有搜尋問題的物理極限，也不代表量子電腦具有普遍的執行速度優勢。

對AES-128這類金鑰搜尋而言，有 $2^{128}$ 種可能金鑰；理想Grover搜尋約需 $(\pi/4)2^{64}$ 次預言機查詢。僅憑這個數字無法判定實際密碼攻擊是否可行；實務成本見第6章。

## 2. 量子力學的基礎：疊加與機率幅

為了理解 Grover 演算法，首先必須了解量子資訊的基本表達方式。相較於古典電腦的資訊最小單位是處於「0」或「1」狀態的「位元（Bit）」，量子電腦的資訊最小單位則被稱為「量子位元（Qubit）」。

量子位元最大的特徵是具備能夠同時處於「0」與「1」狀態的「疊加（Superposition）」性質。在數學上，一個量子位元的狀態 $|\psi\rangle$ 可以表示為基底狀態 $|0\rangle$ 和 $|1\rangle$ 的線性組合，如下所示：

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

這裡，$\alpha$ 和 $\beta$ 是複數，被稱為「機率幅（Probability Amplitude）」。當我們觀測量子位元時，得到狀態 $|0\rangle$ 的機率為 $|\alpha|^2$，得到狀態 $|1\rangle$ 的機率為 $|\beta|^2$。因為機率總和必須為 1，所以必須滿足以下的歸一化條件：

$$ |\alpha|^2 + |\beta|^2 = 1 $$

n 個量子位元並列時，狀態空間的維度會是 $2^n$。例如，3 個量子位元的狀態可以表示為 $2^3 = 8$ 個基底狀態的疊加：

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

Grover 演算法的機制是將這 $2^n$ 個所有可能狀態（搜尋目標的所有候選者）以相等的機率幅進行初始化，並利用量子干涉（Quantum Interference），僅放大正確解答狀態的機率幅，使得在觀測時能以很高的機率得到正確解答。這個過程被稱為「振幅放大（Amplitude Amplification）」。

## 3. 問題的公式化：什麼是神諭（Oracle）

在 Grover 演算法中，搜尋問題在數學上被公式化如下：

假設搜尋目標的索引為 $x \in \{0, 1\}^n$。總元素數量為 $N = 2^n$。考慮一個函數 $f(x)$，當輸入 $x$ 為正確解答的索引（目標）時，此函數回傳 $1$，在其他情況下回傳 $0$。

- 為目標時：$f(x) = 1$
- 非目標時：$f(x) = 0$

我們的目的是透過評估函數 $f(x)$，找出使得 $f(x) = 1$ 的 $x$（我們將其設為 $w$）。在古典演算法中，我們只能對各種 $x$ 評估（查詢） $f(x)$，並重複嘗試直到結果為 $1$。

在量子計算中，執行這個函數 $f(x)$ 評估的黑盒子運算子被稱為「量子神諭（Quantum Oracle）」。神諭 $U_f$ 對量子狀態進行如下的么正變換（Unitary Transformation）：

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

這裡，$|y\rangle$ 是輔助量子位元（Ancilla Qubit），$\oplus$ 代表模 2 加法（XOR）。

在 Grover 演算法中，我們使用將輔助量子位元 $|y\rangle$ 初始化為狀態 $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ 並套用於神諭的技巧（相位回踢：Phase Kickback）。這使得神諭的作用被簡化如下：

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

也就是說，神諭 $U_f$ 只會將正確解答狀態 $|w\rangle$ 的相位（正負號）反轉，而保持其他狀態的相位不變。

- 正確解答時：$U_f |w\rangle = -|w\rangle$
- 錯誤解答時：$U_f |x\rangle = |x\rangle \quad (x \neq w)$

若以矩陣表示，$U_f$ 會是一個對角矩陣，只有對應正確解答索引的對角元素為 $-1$，其他全為 $1$。

## 4. Grover 迭代（Grover Iteration）的機制

Grover 演算法由以下四個主要步驟組成：

1. **初始化（Initialization）**
2. **神諭相位反轉（Oracle Phase Flip）**
3. **平均值反轉（Inversion About the Mean / Diffusion Operator）**
4. **測量（Measurement）**

步驟 2 和步驟 3 的組合被稱為「Grover 迭代（Grover Iteration）」，透過重複最佳次數的迭代，能夠將正確解答狀態的機率幅最大化。

```mermaid
flowchart TD
    A["初始狀態 |0...0>"] --> B["阿達馬轉換(H)"]
    B --> C["均勻疊加狀態 |s>"]
    
    subgraph GroverIteration ["Grover 迭代（O(√N)次）"]
        C --> D["神諭 U_f (相位反轉)"]
        D --> E["擴散運算子 U_s (平均值反轉)"]
    end
    
    E --> F["測量 (以高機率獲得正確解答 |w>)"]
```

### 4.1 初始化

首先，將 n 個量子位元全數初始化為 $|0\rangle$ 狀態。接著，對每個量子位元應用阿達馬閘（Hadamard Gate, $H$），創造出所有狀態具有相等機率幅的均勻疊加狀態 $|s\rangle$。

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

在這個狀態下，觀測到所有狀態的機率都等於 $1/N$。機率幅全為 $\frac{1}{\sqrt{N}}$。

### 4.2 神諭相位反轉

對均勻疊加狀態 $|s\rangle$ 應用神諭 $U_f$。如前所述，只有正確解答狀態 $|w\rangle$ 的機率幅正負號（相位）會被反轉。

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

透過這個操作，只有正確解答的振幅會變成負值，但機率（振幅絕對值的平方）並未改變。因此，若在這個時間點進行測量，找到正確解答的機率依然是 $1/N$。所以這時需要進行下一個步驟。

### 4.3 擴散運算子（平均值反轉）

接著，應用擴散運算子（Diffusion Operator）$U_s$。這個運算子的操作是將各狀態的機率幅，以所有狀態機率幅的「平均值」為基準進行反轉。

在數學上，$U_s$ 被定義如下：

$$ U_s = 2|s\rangle\langle s| - I $$

這裡，$I$ 是單位矩陣。讓我們直觀地理解應用這個運算子會發生什麼事：

1. 應用神諭後，正確解答的振幅變為負值，而錯誤解答的振幅保持正值。
2. 如此一來，所有振幅的「平均值」會變得比原本的 $\frac{1}{\sqrt{N}}$ 略小。
3. 錯誤解答的振幅（正值）大於這個新的平均值，因此以平均值為基準反轉後，會比原來的值**更小**。
4. 另一方面，正確解答的振幅（負值）遠低於平均值（正值），因此以平均值為基準反轉後，會大幅度地**突破至正值方向**並大於原本的值。

結果，錯誤解答的機率幅減少，而正確解答的機率幅被放大。這個神諭與擴散運算子的組合（$U_s U_f$）被定義為一次 Grover 迭代（Grover Operator, $G$）。

$$ G = U_s U_f $$

### 4.4 幾何學解釋與迭代次數推導

Grover 迭代可以極其優美地用幾何方式表示為二維平面上的旋轉運動。

將狀態空間想像為由正確解答狀態 $|w\rangle$ 與所有錯誤解答狀態均勻疊加的 $|s'\rangle$ 這兩個正交向量所張成的二維平面。

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

初始狀態 $|s\rangle$ 可以在這個平面上表示為從 $|s'\rangle$ 朝 $|w\rangle$ 方向傾斜角度 $\theta$ 的向量。

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

這裡，$\sin\theta = \frac{1}{\sqrt{N}}$。當 $N$ 足夠大時，可以近似為 $\theta \approx \frac{1}{\sqrt{N}}$。

數學上已經證明，套用一次 Grover 迭代 $G$，等同於在這個二維平面上將狀態向量朝 $|w\rangle$ 的方向旋轉 $2\theta$ 的角度。

因此，進行 $k$ 次迭代後的狀態 $|\psi_k\rangle$ 如下所示：

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

我們的目標是讓狀態向量盡可能接近正確解答狀態 $|w\rangle$，也就是讓 $\sin((2k+1)\theta) \approx 1$。這意味著角度將變為 $\pi/2$（90 度）。

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

將 $\theta \approx \frac{1}{\sqrt{N}}$ 代入並解出 $k$：

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

這就是 Grover 演算法計算量為 $O(\sqrt{N})$ 的數學依據。有趣的是，如果迭代次數過多，向量會越過 $|w\rangle$，反而會導致獲得正確解答的機率下降。因此，必須準確地在最佳次數停止迭代。

## 5. 使用 Qiskit 在 Python 中實作

除了理論，讓我們實際撰寫量子電路來確認演算法的運作。我們將使用 IBM 提供的開源量子計算框架「Qiskit」。

在這裡，為了簡化，我們考慮 $N=4$（$n=2$ 個量子位元）的情況。將正確解答設定為 $w = |11\rangle$（索引 3）。所需的迭代次數為 $\frac{\pi}{4}\sqrt{4} \approx 1.57$，因此只要進行 1 次迭代，應該就能獲得足夠高的機率。

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# 量子位元數
n = 2

# 電路初始化 (2量子位元 + 測量用的2古典位元)
qc = QuantumCircuit(n, n)

# 1. 初始化：應用阿達馬閘
qc.h([0, 1])
qc.barrier()

# 2. 神諭：反轉 |11> 的相位 (可透過 CZ 閘實現)
# 僅在 |11> 的情況下乘上 -1
qc.cz(0, 1)
qc.barrier()

# 3. 擴散運算子
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. 測量
qc.measure([0, 1], [0, 1])

# 繪製電路 (可在終端機或 Jupyter 檢視)
print(qc.draw())

# 在模擬器中執行
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\n測量結果:", counts)
# 會以 100% 的機率得到正確解答，例如 {'11': 1000}
```

在這個簡單的範例中，我們結合基本閘（H, X, CZ）建構了神諭與擴散運算子。在 $N=4$ 的情況下，理論上僅需 1 次迭代就能以 100% 的機率獲得正確解答 $|11\rangle$。我們能從程式碼中直接感受到量子電路所具備的「並行性」與「干涉」力量。

當規模變大時，神諭的設計及擴散運算子的多重控制閘（如 Multi-Controlled Toffoli）的實作會變得複雜，但無論量子位元數如何增加，其基本結構是相同的。

## 6. Grover演算法與密碼學

### 對對稱式金鑰密碼的影響

AES-128有 $2^{128}$ 種可能金鑰。在理想的非結構化搜尋中尋找唯一正確金鑰，Grover演算法約需 $(\pi/4)2^{64}$ 次量子預言機查詢。這不等於在古典電腦上試驗 $2^{64}$ 次AES：預言機必須以可逆量子電路實作AES，並驗證候選金鑰。

實際攻擊成本還包括量子閘數量與電路深度、錯誤更正、執行時間及平行化。Grover迭代必須序列執行；平行化無法免費保留相同的二次加速。NIST指出，量子硬體成本和序列執行需求可能使Grover攻擊AES的實際優勢很小，甚至不存在。NIST現行指引允許繼續使用AES-128、AES-192和AES-256，前提是沒有發現新的密碼分析弱點。因此，不能說量子電腦已使AES-128在實務上不安全，也不能說NIST普遍要求改用AES-256。([NIST後量子密碼常見問題](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

對AES-256而言，Grover理想查詢數約為 $(\pi/4)2^{128}$。較大的金鑰空間提供額外餘裕，但僅憑查詢複雜度無法判定攻擊是否切實可行。

### 雜湊函數與公開金鑰密碼

Grover演算法可將一般原像搜尋的查詢數以平方根量級降低。雜湊碰撞搜尋是不同問題，不能套用Grover原像搜尋的複雜度。NIST後量子評估標準將AES金鑰搜尋和SHA-3碰撞搜尋視為不同的參考攻擊，分別評估。這不足以支持「Grover已促使普遍改用SHA-384或SHA-512」的說法。([NIST評估標準](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

公開金鑰密碼面臨另一種威脅：足夠大型且具容錯能力的量子電腦執行Shor演算法後，可能威脅RSA與橢圓曲線密碼。這與Grover搜尋對稱式金鑰是不同問題。

## 7. 應用與研究方向

### 搜尋NP完全問題

對含 $n$ 個變數的SAT問題，窮舉最多須檢查 $2^n$ 種指派。在理想預言機模型中，若只有一個解，Grover搜尋可將查詢數降至 $O(2^{n/2})$。這是二次改善，但相對於 $n$ 仍是指數級，並不代表NP完全問題普遍變得容易。結合古典啟發式方法與量子搜尋的混合方法也在研究中。

### 量子機器學習與量子漫步

振幅放大與振幅估計正作為部分量子機器學習和最佳化演算法的組成部分接受研究。其潛在效益取決於預言機建構、資料載入、錯誤更正及成本模型，不能據此認定學習任務普遍加速。

量子漫步是搜尋圖等結構化空間的另一種架構。部分建構與Grover式振幅放大有關，但把所有量子漫步都稱為Grover演算法的簡單推廣並不準確。效能取決於圖結構和成本模型。([搜尋演算法](/zh-tw/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. 結論：查詢複雜度與執行成本 ([Grover，1996](https://arxiv.org/abs/quant-ph/9605043)；[Zalka，1999](https://arxiv.org/abs/quant-ph/9711070))

Grover演算法的結果是在理想預言機模型中，將非結構化搜尋所需查詢數二次降低。候選數為 $N$ 且只有一個解時，古典搜尋需要 $O(N)$ 次查詢，量子搜尋則需要 $O(\sqrt{N})$ 次。這項結果本身不能證明實際執行時間、耗能或總成本低於古典計算。

實際比較還須納入預言機的實作與驗證、資料準備、量子錯誤更正和序列執行。能否取得優勢取決於問題結構、資料存取方式，以及量子硬體與古典方法的效能。Grover搜尋是量子演算法的基礎成果，但其查詢複雜度不能直接視為普遍的執行速度優勢。

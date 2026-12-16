---
title: "歐幾里得演算法：高效計算最大公因數的方法"
description: "全面解析用於計算最大公因數(GCD)的歐幾里得算法（輾轉相除法），涵蓋其原理、程式碼實作、時間複雜度、拉梅定理、擴展歐幾里得算法以及在RSA加密中的應用。"
slug: "euclidean-algorithm"
date: 2026-09-20T15:00:00+09:00
lastmod: 2026-12-13T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["algorithm", "math", "python", "cpp", "gcd", "cryptography"]
---

# 什麼是歐幾里得算法

歐幾里得演算法是一種反覆求解的方法，用來計算兩個非負整數的最大公因數（GCD）；此處不討論 (0, 0) 這組輸入。《幾何原本》第七卷命題1–2記載了反覆尋找公度的程序。現代使用商與餘數的形式表達相同的基本想法，但該方法的確切起源以及是否由歐幾里得發明，均未有定論。參見[第七卷命題2](https://www.claymath.org/library/historical/euclid/files/elem.7.2.html)。

此方法透過反覆進行帶餘數的除法求解，不需要將輸入數字做質因數分解。即使整數很大，也能有效率地計算最大公因數。步驟數相對於輸入數值呈對數增長；這裡計算的是除法步驟，不包含任意精度大整數每次除法本身的成本。

## 基本定理與原理

設兩個自然數 $a$ 和 $b$ （$a \ge b$）的最大公因數為 $\gcd(a, b)$。
歐幾里得算法基於以下簡單的定理：

$$
a = bq + r \implies \gcd(a, b) = \gcd(b, r)
$$

也就是說，它利用了這樣一個性質：「當 $a$ 除以 $b$ 的商數為 $q$ 、餘數為 $r$ 時， $a$ 和 $b$ 的最大公因數等於 $b$ 和 $r$ 的最大公因數。」

在此公式中，設 $a\ge b>0$，$q$ 為商，餘數 $r$ 滿足 $0\le r<b$。當 $b=0$ 時，演算法停止並回傳 $a$。

### 定理的證明

為什麼 $\gcd(a, b) = \gcd(b, r)$ 成立呢？讓我們簡單證明一下。

1. 設 $d$ 為 $a$ 和 $b$ 的任意公因數。此時，可以表示為 $a = md, b = nd$ （$m, n$ 為整數）。
2. 由 $a = bq + r$ 可得， $r = a - bq$。
3. 將前面的式子代入，得到 $r = md - (nd)q = d(m - nq)$。
4. 因為 $m - nq$ 是整數，所以 $d$ 也是 $r$ 的因數。因此， $a$ 和 $b$ 的公因數 $d$ 也是 $b$ 和 $r$ 的公因數。
5. 反之，設 $e$ 為 $b$ 和 $r$ 的公因數，可以表示為 $b = k e, r = l e$。
6. $a = bq + r = (k e)q + l e = e(kq + l)$，因此 $e$ 是 $a$ 的因數。所以， $b$ 和 $r$ 的公因數 $e$ 也是 $a$ 和 $b$ 的公因數。
7. 因此， $\{a, b\}$ 的公因數集合與 $\{b, r\}$ 的公因數集合完全一致，它們的最大值（即最大公因數）也相等。 $\blacksquare$

## 算法流程圖

利用這一性質，歐幾里得算法通過不斷重複除法運算，直到餘數為 $0$ 為止。

```mermaid
flowchart TD
    Start["開始: 輸入 a, b"] --> Check{"b == 0 ?"}
    Check -- "Yes" --> End["GCD 為 a"]
    Check -- "No" --> Calc["r = a % b"]
    Calc --> Update["a = b, b = r"]
    Update --> Check
```

## 具體計算範例

作為範例，讓我們求出 $a = 1071$ 和 $b = 1029$ 的最大公因數。

1. $1071 \div 1029 = 1 \cdots 42$ （更新為 $a=1029, b=42$）
2. $1029 \div 42 = 24 \cdots 21$ （更新為 $a=42, b=21$）
3. $42 \div 21 = 2 \cdots 0$ （餘數為 $0$ ，結束計算）

最後作為除數留下的 $21$ ，就是 $1071$ 和 $1029$ 的最大公因數。

## 程式實作

### Python實作

在Python中，可以使用遞迴函數或者 `while` 迴圈來實作。由於迴圈方法沒有函數呼叫的額外開銷，因此執行速度更快。

遞迴版本適合學習原理，但Python對遞迴深度有限制；處理非常大的輸入時請使用迴圈版本。

```python
def gcd_loop(a: int, b: int) -> int:
    """
    使用迴圈實作歐幾里得算法
    """
    while b != 0:
        a, b = b, a % b
    return a

def gcd_recursive(a: int, b: int) -> int:
    """
    使用遞迴實作歐幾里得算法
    """
    if b == 0:
        return a
    return gcd_recursive(b, a % b)

print(gcd_loop(1071, 1029))  # 輸出: 21
```

### C++實作

在C++17及更高版本中， `<numeric>` 標頭檔標準實作了 `std::gcd` ，但如果要自己編寫程式碼，可以參考以下方式： [cppreference](https://en.cppreference.com/w/cpp/numeric/gcd).

```cpp
#include <iostream>

// 計算最大公因數的函數（遞迴版）
int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}

int main() {
    std::cout << "GCD: " << gcd(1071, 1029) << std::endl; // 輸出: 21
    return 0;
}
```

## 時間複雜度與拉梅定理

歐幾里得算法到底有多快呢？關於其計算複雜度，法國數學家加布里埃爾·拉梅在1844年證明的 **拉梅定理** （[Lamé](https://kenji.blog/zh-tw/p/lame/)'s theorem）非常著名。

> **拉梅定理**
> 對兩個自然數 $a, b$ （$a > b$）應用歐幾里得算法時，除法的次數不超過 $b$ 在十進位下位數的 $5$ 倍。 [Statement](https://mathworld.wolfram.com/LamesTheorem.html).

由此可知，該算法的時間複雜度為 [$O(\log(\min(a, b)))$](https://kenji.blog/zh-tw/p/time-space-complexity-big-o-notation-examples/)。

這個對數級上界假設兩個輸入皆為正數。若其中一個輸入為 0，迴圈最多執行一次便會結束。

這是除法步驟數的上界；對任意精度整數而言，每次除法的成本也會隨輸入長度增加。

最壞的情況（即除法次數最多的情況）發生在輸入[費氏數列](https://kenji.blog/zh-tw/p/fibonacci/)的相鄰兩項時。例如，在求 $F_{n+2}$ 和 $F_{n+1}$ 的最大公因數的過程中，商數始終為 $1$，並不斷向更小的費氏數過渡。

## 擴展歐幾里得算法

不僅能求出最大公因數，還能求出滿足以下裴蜀定理（Bézout's identity）的整數 $x, y$ 的算法，被稱為 **擴展歐幾里得算法** （Extended Euclidean algorithm）。

$$
ax + by = \gcd(a, b)
$$

### 擴展歐幾里得算法的實作

在遞迴呼叫返回的過程中，逆向推導出 $x, y$ 的係數。

```python
def ext_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    返回滿足 ax + by = gcd(a, b) 的 (gcd, x, y) 的函數
    """
    if b == 0:
        return a, 1, 0
    
    g, x1, y1 = ext_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    
    return g, x, y

g, x, y = ext_gcd(111, 30)
print(f"gcd: {g}, x: {x}, y: {y}")
# 輸出: gcd: 3, x: 3, y: -11
# 驗證: 111 * 3 + 30 * (-11) = 333 - 330 = 3
```

## 在現代社會中的應用（[RSA](https://kenji.blog/zh-tw/p/modern-cryptography-public-key-hash-signature/)加密等）

擴展歐幾里得算法不僅僅是一個數學難題，它還是支撐現代網際網路社會不可或缺的技術。
一個典型的例子就是 **[RSA](https://kenji.blog/zh-tw/p/modern-cryptography-public-key-hash-signature/)加密** 。在RSA加密的金鑰生成過程中，對於某個數 $e$ 和[歐拉函數](https://kenji.blog/zh-tw/p/euler/) $\phi(N)$ ，需要求解滿足 $e d \equiv 1 \pmod{\phi(N)}$ 的私鑰 $d$ （模反元素）。

產生RSA金鑰時，$e$ 的選擇需滿足 $\gcd(e, \phi(N))=1$；此條件可確保模反元素 $d$ 存在。
因為它可以轉化為 $ed + k\phi(N) = 1$ 的形式，所以我們可以直接使用擴展歐幾里得算法以極快的速度計算出 $d$。

## 總結

《幾何原本》第七卷記載了一種與此方法相關的古代公度程序。如今，歐幾里得演算法仍是計算最大公因數的實用方法；其擴展形式也能協助求出RSA中使用的模反元素。

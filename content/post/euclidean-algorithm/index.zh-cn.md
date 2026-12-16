---
title: "欧几里得算法：高效计算最大公约数的方法"
description: "全面解析用于计算最大公约数(GCD)的欧几里得算法（辗转相除法），涵盖其原理、代码实现、时间复杂度、拉梅定理、扩展欧几里得算法以及在RSA加密中的应用。"
slug: "euclidean-algorithm"
date: 2026-09-20T15:00:00+09:00
lastmod: 2026-12-13T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["algorithm", "math", "python", "cpp", "gcd", "cryptography"]
---

# 什么是欧几里得算法

欧几里得算法是一种迭代求法，用于计算两个非负整数的最大公约数（GCD）；这里不讨论 (0, 0) 这一对输入。《几何原本》第七卷命题1–2记载了反复寻找公度的程序。现代的商与余数形式表达了相同的基本思想，但该方法的确切起源以及是否由欧几里得发明，均无定论。参见[第七卷命题2](https://www.claymath.org/library/historical/euclid/files/elem.7.2.html)。

该方法通过反复进行带余数的除法求解，不需要对输入数做质因数分解。即使整数很大，也能高效计算最大公约数。步骤数相对于输入数值呈对数增长；这里计算的是除法步骤，不包括任意精度大整数每次除法本身的成本。

## 基本定理与原理

设两个自然数 $a$ 和 $b$ （$a \ge b$）的最大公约数为 $\gcd(a, b)$。
欧几里得算法基于以下简单的定理：

$$
a = bq + r \implies \gcd(a, b) = \gcd(b, r)
$$

也就是说，它利用了这样一个性质：“当 $a$ 除以 $b$ 的商为 $q$ 、余数为 $r$ 时， $a$ 和 $b$ 的最大公约数等于 $b$ 和 $r$ 的最大公约数。”

在此公式中，设 $a\ge b>0$，$q$ 为商，余数 $r$ 满足 $0\le r<b$。当 $b=0$ 时，算法停止并返回 $a$。

### 定理的证明

为什么 $\gcd(a, b) = \gcd(b, r)$ 成立呢？让我们简单证明一下。

1. 设 $d$ 为 $a$ 和 $b$ 的任意公约数。此时，可以表示为 $a = md, b = nd$ （$m, n$ 为整数）。
2. 由 $a = bq + r$ 可得， $r = a - bq$。
3. 将前面的式子代入，得到 $r = md - (nd)q = d(m - nq)$。
4. 因为 $m - nq$ 是整数，所以 $d$ 也是 $r$ 的约数。因此， $a$ 和 $b$ 的公约数 $d$ 也是 $b$ 和 $r$ 的公约数。
5. 反之，设 $e$ 为 $b$ 和 $r$ 的公约数，可以表示为 $b = k e, r = l e$。
6. $a = bq + r = (k e)q + l e = e(kq + l)$，因此 $e$ 是 $a$ 的约数。所以， $b$ 和 $r$ 的公约数 $e$ 也是 $a$ 和 $b$ 的公约数。
7. 因此， $\{a, b\}$ 的公约数集合与 $\{b, r\}$ 的公约数集合完全一致，它们的最大值（即最大公约数）也相等。 $\blacksquare$

## 算法流程图

利用这一性质，欧几里得算法通过不断重复除法运算，直到余数为 $0$ 为止。

```mermaid
flowchart TD
    Start["开始: 输入 a, b"] --> Check{"b == 0 ?"}
    Check -- "Yes" --> End["GCD 为 a"]
    Check -- "No" --> Calc["r = a % b"]
    Calc --> Update["a = b, b = r"]
    Update --> Check
```

## 具体计算示例

作为例子，让我们求出 $a = 1071$ 和 $b = 1029$ 的最大公约数。

1. $1071 \div 1029 = 1 \cdots 42$ （更新为 $a=1029, b=42$）
2. $1029 \div 42 = 24 \cdots 21$ （更新为 $a=42, b=21$）
3. $42 \div 21 = 2 \cdots 0$ （余数为 $0$ ，结束计算）

最后作为除数留下的 $21$ ，就是 $1071$ 和 $1029$ 的最大公约数。

## 程序实现

### Python实现

在Python中，可以使用递归函数或者 `while` 循环来实现。由于循环方法没有函数调用的开销，因此运行速度更快。

递归版本适合学习原理，但Python对递归深度有限制；处理非常大的输入时请使用循环版本。

```python
def gcd_loop(a: int, b: int) -> int:
    """
    使用循环实现欧几里得算法
    """
    while b != 0:
        a, b = b, a % b
    return a

def gcd_recursive(a: int, b: int) -> int:
    """
    使用递归实现欧几里得算法
    """
    if b == 0:
        return a
    return gcd_recursive(b, a % b)

print(gcd_loop(1071, 1029))  # 输出: 21
```

### C++实现

在C++17及更高版本中， `<numeric>` 头文件标准实现了 `std::gcd` ，但如果要自己编写代码，可以参考以下方式： [cppreference](https://en.cppreference.com/w/cpp/numeric/gcd).

```cpp
#include <iostream>

// 计算最大公约数的函数（递归版）
int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}

int main() {
    std::cout << "GCD: " << gcd(1071, 1029) << std::endl; // 输出: 21
    return 0;
}
```

## 时间复杂度与拉梅定理

欧几里得算法到底有多快呢？关于其计算复杂度，法国数学家加布里埃尔·拉梅在1844年证明的 **拉梅定理** （[Lamé](https://kenji.blog/zh-cn/p/lame/)'s theorem）非常著名。

> **拉梅定理**
> 对两个自然数 $a, b$ （$a > b$）应用欧几里得算法时，除法的次数不超过 $b$ 在十进制下位数的 $5$ 倍。 [Statement](https://mathworld.wolfram.com/LamesTheorem.html).

由此可知，该算法的时间复杂度为 [$O(\log(\min(a, b)))$](https://kenji.blog/zh-cn/p/time-space-complexity-big-o-notation-examples/)。

这个对数级上界假设两个输入均为正数。如果其中一个输入为 0，循环最多执行一次便会结束。

这是对除法步骤数的上界；对于任意精度整数，每次除法的成本也会随输入长度增加。

最坏的情况（即除法次数最多的情况）发生在输入[斐波那契数列](https://kenji.blog/zh-cn/p/fibonacci/)的相邻两项时。例如，在求 $F_{n+2}$ 和 $F_{n+1}$ 的最大公约数的过程中，商始终为 $1$，并不断向更小的斐波那契数过渡。

## 扩展欧几里得算法

不仅能求出最大公约数，还能求出满足以下裴蜀定理（Bézout's identity）的整数 $x, y$ 的算法，被称为 **扩展欧几里得算法** （Extended Euclidean algorithm）。

$$
ax + by = \gcd(a, b)
$$

### 扩展欧几里得算法的实现

在递归调用返回的过程中，逆向推导出 $x, y$ 的系数。

```python
def ext_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    返回满足 ax + by = gcd(a, b) 的 (gcd, x, y) 的函数
    """
    if b == 0:
        return a, 1, 0
    
    g, x1, y1 = ext_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    
    return g, x, y

g, x, y = ext_gcd(111, 30)
print(f"gcd: {g}, x: {x}, y: {y}")
# 输出: gcd: 3, x: 3, y: -11
# 验证: 111 * 3 + 30 * (-11) = 333 - 330 = 3
```

## 在现代社会中的应用（[RSA](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)加密等）

扩展欧几里得算法不仅仅是一个数学难题，它还是支撑现代互联网社会不可或缺的技术。
一个典型的例子就是 **[RSA](https://kenji.blog/zh-cn/p/modern-cryptography-public-key-hash-signature/)加密** 。在RSA加密的密钥生成过程中，对于某个数 $e$ 和[欧拉函数](https://kenji.blog/zh-cn/p/euler/) $\phi(N)$ ，需要求解满足 $e d \equiv 1 \pmod{\phi(N)}$ 的私钥 $d$ （模逆元）。

生成RSA密钥时，$e$ 的选择需满足 $\gcd(e, \phi(N))=1$；该条件保证模逆元 $d$ 存在。
因为它可以转化为 $ed + k\phi(N) = 1$ 的形式，所以我们可以直接使用扩展欧几里得算法以极快的速度计算出 $d$。

## 总结

《几何原本》第七卷记载了一种与该方法相关的古代公度程序。如今，欧几里得算法仍是计算最大公约数的实用方法；其扩展形式还能帮助求出RSA中使用的模逆元。

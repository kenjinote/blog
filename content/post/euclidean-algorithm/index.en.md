---
title: "The Euclidean Algorithm: An Efficient Method for Finding the GCD"
description: "A comprehensive guide to the Euclidean Algorithm for calculating the Greatest Common Divisor (GCD), covering its mechanics, implementation, complexity, Lamé's theorem, the Extended Euclidean Algorithm, and its applications in RSA cryptography."
slug: "euclidean-algorithm"
date: 2026-09-20T15:00:00+09:00
lastmod: 2026-12-13T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["algorithm", "math", "python", "cpp", "gcd", "cryptography"]
---

# What is the Euclidean Algorithm?

The Euclidean algorithm is an iterative method for finding the greatest common divisor (GCD) of two nonnegative integers, excluding the pair (0, 0). Book VII, Propositions 1–2 of the *Elements* describe repeated common-measure procedures. The modern quotient-and-remainder form expresses the same basic idea, but the method's precise origin and whether Euclid invented it are uncertain. See [Book VII, Proposition 2](https://www.claymath.org/library/historical/euclid/files/elem.7.2.html).

The method uses repeated division with remainder; it does not require factoring either input. It computes GCDs efficiently even for large integers. Its step count is logarithmic in the input values; this counts division steps, not the cost of each arbitrary-precision division.

## Basic Theorem and Mechanics

Let $\gcd(a, b)$ denote the greatest common divisor of two natural numbers $a$ and $b$ (where $a \ge b$).
The Euclidean algorithm is based on the following simple theorem:

$$
a = bq + r \implies \gcd(a, b) = \gcd(b, r)
$$

In other words, it utilizes the property: "When $a$ is divided by $b$, with quotient $q$ and remainder $r$, the GCD of $a$ and $b$ is equal to the GCD of $b$ and $r$."

In this formula, assume $a\ge b>0$, let $q$ be the quotient, and choose the remainder $r$ with $0\le r<b$. If $b=0$, stop and return $a$.

### Proof of the Theorem

Why does $\gcd(a, b) = \gcd(b, r)$ hold true? Let's prove it briefly.

1. Let $d$ be any common divisor of $a$ and $b$. Then, we can express $a = md$ and $b = nd$ (where $m, n$ are integers).
2. From $a = bq + r$, we get $r = a - bq$.
3. Substituting the expressions into this gives $r = md - (nd)q = d(m - nq)$.
4. Since $m - nq$ is an integer, $d$ is also a divisor of $r$. Therefore, any common divisor $d$ of $a$ and $b$ is also a common divisor of $b$ and $r$.
5. Conversely, let $e$ be a common divisor of $b$ and $r$, which can be written as $b = k e$ and $r = l e$.
6. $a = bq + r = (k e)q + l e = e(kq + l)$, making $e$ a divisor of $a$. Thus, any common divisor $e$ of $b$ and $r$ is also a common divisor of $a$ and $b$.
7. Therefore, the set of common divisors of $\{a, b\}$ perfectly matches the set of common divisors of $\{b, r\}$, and their maximum values (the greatest common divisors) are also equal. $\blacksquare$

## Algorithm Flowchart

By taking advantage of this property, the Euclidean algorithm repeatedly performs division until the remainder reaches $0$.

```mermaid
flowchart TD
    Start["Start: Input a, b"] --> Check{"b == 0 ?"}
    Check -- "Yes" --> End["GCD is a"]
    Check -- "No" --> Calc["r = a % b"]
    Calc --> Update["a = b, b = r"]
    Update --> Check
```

## Step-by-step Calculation Example

As an example, let's find the greatest common divisor of $a = 1071$ and $b = 1029$.

1. $1071 \div 1029 = 1 \cdots 42$ (update to $a=1029, b=42$)
2. $1029 \div 42 = 24 \cdots 21$ (update to $a=42, b=21$)
3. $42 \div 21 = 2 \cdots 0$ (terminate since remainder is $0$)

The last divisor left, $21$, is the greatest common divisor of $1071$ and $1029$.

## Programmatic Implementation

### Implementation in Python

In Python, there are methods using recursive functions and methods using `while` loops. The loop method is faster because it lacks the overhead of function calls.

The recursive version is useful for learning, but Python limits recursion depth; use the loop version for very large inputs.

```python
def gcd_loop(a: int, b: int) -> int:
    """
    Implementation of the Euclidean algorithm using a loop
    """
    while b != 0:
        a, b = b, a % b
    return a

def gcd_recursive(a: int, b: int) -> int:
    """
    Implementation of the Euclidean algorithm using recursion
    """
    if b == 0:
        return a
    return gcd_recursive(b, a % b)

print(gcd_loop(1071, 1029))  # Output: 21
```

### Implementation in C++

In C++17 and later, `std::gcd` is standardized in the `<numeric>` header, but if you were to implement it yourself, it would look like this: [cppreference](https://en.cppreference.com/w/cpp/numeric/gcd).

```cpp
#include <iostream>

// Function to calculate the greatest common divisor (recursive version)
int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}

int main() {
    std::cout << "GCD: " << gcd(1071, 1029) << std::endl; // Output: 21
    return 0;
}
```

## Time Complexity and [Lamé](https://kenji.blog/en/p/lame/)'s Theorem

How fast is the Euclidean algorithm? Regarding its computational complexity, **Lamé's theorem**, proven by the French mathematician [Gabriel Lamé](https://kenji.blog/en/p/lame/) in 1844, is well known.

> **[Lamé](https://kenji.blog/en/p/lame/)'s Theorem**
> The number of division steps required to apply the Euclidean algorithm to two natural numbers $a, b$ ($a > b$) is at most $5$ times the number of digits in the decimal representation of $b$. [Statement](https://mathworld.wolfram.com/LamesTheorem.html).

As a result, the time complexity of the algorithm is [$O(\log(\min(a, b)))$](https://kenji.blog/en/p/time-space-complexity-big-o-notation-examples/).

This logarithmic bound assumes both inputs are positive. If one input is zero, the loop terminates after at most one iteration.

This is a bound on the number of divisions; with arbitrary-precision integers, the cost of each division also grows with the input length.

The worst-case scenario (where the number of divisions is maximized) occurs when two consecutive numbers of the [Fibonacci](https://kenji.blog/en/p/fibonacci/) sequence are provided. For example, in the process of finding the GCD of $F_{n+2}$ and $F_{n+1}$, the quotient is always $1$, continuously transitioning to smaller [Fibonacci](https://kenji.blog/en/p/fibonacci/) numbers.

## Extended Euclidean Algorithm

An extension of the algorithm to find integers $x, y$ that satisfy the following Bézout's identity, in addition to finding the greatest common divisor, is called the **Extended Euclidean algorithm**.

$$
ax + by = \gcd(a, b)
$$

### Implementation of the Extended Euclidean Algorithm

In the process of returning from recursive calls, we backtrack to calculate the coefficients $x$ and $y$.

```python
def ext_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    Function returning (gcd, x, y) satisfying ax + by = gcd(a, b)
    """
    if b == 0:
        return a, 1, 0
    
    g, x1, y1 = ext_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    
    return g, x, y

g, x, y = ext_gcd(111, 30)
print(f"gcd: {g}, x: {x}, y: {y}")
# Output: gcd: 3, x: 3, y: -11
# Check: 111 * 3 + 30 * (-11) = 333 - 330 = 3
```

## Applications in Modern Society ([RSA](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/) Cryptography, etc.)

The Extended Euclidean algorithm is not just a math puzzle, but an essential technology supporting modern internet society.
A prime example is **[RSA](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/) cryptography**. In the key generation process of RSA encryption, it is necessary to find a private key $d$ (modular inverse) that satisfies $e d \equiv 1 \pmod{\phi(N)}$ for a given number $e$ and [Euler's totient function](https://kenji.blog/en/p/euler/) $\phi(N)$.

In RSA key generation, $e$ is chosen so that $\gcd(e, \phi(N))=1$; this condition guarantees that the modular inverse $d$ exists.
Because this can be rearranged into the form $ed + k\phi(N) = 1$, we can use the Extended Euclidean algorithm to compute $d$ at extremely high speeds.

## Conclusion

Book VII of the *Elements* preserves an ancient common-measure procedure related to this method. Today, the algorithm remains a practical way to compute GCDs, and its extended form helps find modular inverses used in RSA.

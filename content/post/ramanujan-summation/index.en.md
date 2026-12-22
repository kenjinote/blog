---
title: "Ramanujan Summation and the Regularized Meaning of 1+2+3+…=-1/12"
description: "The ordinary sum of the positive integers diverges, while analytic continuation gives ζ(-1)=-1/12. This article distinguishes Ramanujan summation from zeta regularization and explains Abel sums, the Casimir effect, and the bosonic string."
slug: "ramanujan-summation"
date: "2026-09-14T13:20:38+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "physics"]
tags:
  - "Infinite series"
  - "Analytic continuation"
  - "Ramanujan"
  - "Zeta function"
  - "Quantum mechanics"
---

## 1. Introduction: The Strange Idea of Summing Infinitely Many Terms

In everyday arithmetic, repeatedly adding positive numbers makes the partial sums grow without bound. The series $1+2+3+4+\dots$ therefore diverges to $+\infty$ in the ordinary sense.

However, a summation method or regularization can assign a finite value to some divergent series. One famous shorthand is

$$
1+2+3+4+\dots=-\frac{1}{12}.
$$

This does not mean that the ordinary sum of positive integers is negative. It is shorthand for a regularized value, such as the value obtained by analytically continuing the zeta function. The Indian mathematician [Srinivasa Ramanujan](https://kenji.blog/en/p/ramanujan/) also studied a summation method for divergent series, but Ramanujan summation and zeta regularization have distinct definitions and should not be conflated.

This article distinguishes ordinary sums from regularized values, introduces Abel summation and analytic continuation of the zeta function, and explains how related regularization methods appear in discussions of the Casimir effect and bosonic string theory.

---

## 2. Divergent Series and Different Summation Methods

### Grandi's series

To begin, consider Grandi's series:

$$
1-1+1-1+\dots
$$

Its ordinary partial sums alternate between $1$ and $0$, so they have no limit. The series diverges in the ordinary sense, and regrouping its terms to obtain $0$ or $1$ is not justified.

Abel summation is a different method. For $0<x<1$, the power series converges, and we take its limit as $x\to1^-$:

$$
\lim_{x\to1^-}(1-x+x^2-x^3+\dots)
=\lim_{x\to1^-}\frac{1}{1+x}=\frac{1}{2}.
$$

Thus $1/2$ is the Abel sum of Grandi's series, not its ordinary sum.

### Another series: the alternating series

Now consider

$$
1-2+3-4+5-\dots.
$$

This series also fails to converge in the ordinary sense. For $0<x<1$, its Abel-regularized power series is

$$
1-2x+3x^2-4x^3+\dots=\frac{1}{(1+x)^2}.
$$

Taking the limit as $x\to1^-$ gives $1/4$. This is the Abel sum of the alternating series, not its ordinary sum.

### Toward Ramanujan summation

The ordinary partial sums of the positive integers grow without bound:

$$
1+2+3+4+\dots=+\infty\quad (\text{ordinary sum}).
$$

The Abel-sum arguments above and the usual algebraic rules for finite sums cannot be applied without justification to divergent series. For example, subtracting $1-2+3-4+\dots$ term by term from $1+2+3+\dots$ does not establish a finite ordinary sum.

There are summation and regularization methods that associate finite values with divergent series. The familiar value $-1/12$ is the value $\zeta(-1)$ obtained from analytic continuation of the zeta function, among other regularization contexts; it is not the ordinary sum. The method and its definition must be stated ([Bietenholz, “From Ramanujan to renormalization”](https://arxiv.org/abs/2102.09371)).

---

## 3. Analytic Continuation and the [Riemann](https://kenji.blog/en/p/riemann/) Zeta Function

The algebraic manipulations sometimes shown for divergent series may look like tricks. Ordinary arithmetic rules cannot be applied to divergent series without checking that the operations are valid.

Analytic continuation gives a precise way to extend a function beyond the region where its original series converges.

### The [Riemann](https://kenji.blog/en/p/riemann/) zeta function

For complex $s$ with $\operatorname{Re}(s)>1$, the Riemann zeta function is defined by the convergent series

$$
\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}
=1^{-s}+2^{-s}+3^{-s}+4^{-s}+\dots.
$$

At $s=2$, this is the Basel problem, with $\zeta(2)=\pi^2/6$.

### Extension by analytic continuation

At $s=-1$, the original series $\sum_{n=1}^{\infty}n^{-s}$ does not converge, but the analytically continued zeta function has a value there:

$$
\zeta(-1)=-\frac{B_2}{2}=-\frac{1}{12},
$$

where $B_2=1/6$ is the second Bernoulli number. Thus $-1/12$ is the value given by analytic continuation (the zeta-regularized value). Writing $1+2+3+\dots=-1/12$ is a shorthand that suppresses this regularization; it does not say that the ordinary sum is negative. The relationship to Ramanujan summation also depends on the precise summation method being used ([Bietenholz, “Ramanujan summation and the Casimir effect”](https://arxiv.org/abs/2201.00076)).

---

## 4. Physics Applications: The Casimir Effect and Bosonic String Theory

The value $-1/12$ also appears in discussions of regularizing divergent mode sums in physics. It does not, by itself, explain an experimentally observed force.

### The Casimir effect

The allowed frequencies of a quantum field depend on its boundary conditions. In the Casimir effect, changing the arrangement of conducting plates changes the electromagnetic field modes and produces a force between the plates.

The zero-point energy $\frac{1}{2}\sum\hbar\omega$ for each configuration diverges. To obtain the physical force, one compares the configuration with a reference in which the plates are infinitely far apart and regularizes the difference as needed. For ideal parallel conducting plates, the energy per unit area and pressure are

$$
\frac{E}{A}=-\frac{\pi^2\hbar c}{720a^3},\qquad
P=-\frac{\pi^2\hbar c}{240a^4}.
$$

The calculation involves the full mode spectrum; it is not obtained simply by replacing $1+2+3+\dots$ with $-1/12$ ([Casimir, 1948](https://web.mit.edu/kardar/www/research/seminars/Casimir/Casimir1948.pdf), [Bietenholz, 2022](https://arxiv.org/abs/2201.00076)).

Zeta-function regularization is one method used to handle this kind of mode sum. Regularization is a calculational method; it does not turn a divergent ordinary sum into a convergent series.

### Bosonic string theory

Bosonic string theory is a distinct string theory, not an early version of superstring theory. In the standard light-cone quantization of a bosonic string in flat spacetime, there are $D-2$ physical transverse modes. Zeta-regularizing their zero-point energy gives the open-string intercept $a$:

$$
a=-\frac{D-2}{2}\sum_{n=1}^{\infty}n
\;\overset{\zeta\text{ regularization}}{=}\;
\frac{D-2}{24}.
$$

For the standard open-string spectrum to preserve Lorentz symmetry, $a=1$ is required, giving the critical dimension $D=26$. This result follows from regularizing the oscillator zero-point energy and imposing a consistency condition on the quantum theory; it is not an ordinary sum equal to $-1/12$.

The critical dimension of superstring theory is $10$, derived from consistency conditions in a theory that includes fermions. It does not follow by directly applying the bosonic-string calculation above ([Krishnan, “An Invitation to String Theory”](https://arxiv.org/abs/hep-th/0603102)).

---

## 5. Conclusion

The shorthand $1+2+3+4+\dots=-1/12$ can be misleading unless the ordinary sum is distinguished from a regularized value. The ordinary partial sums diverge to $+\infty$; $-1/12$ is a value associated with an explicitly specified regularization or summation method, such as analytic continuation of the zeta function.

Analytic continuation and regularization are mathematical tools for extending functions or handling divergent mode sums. Their use requires stating how they are defined and which conditions apply in the physical calculation.

Ramanujan summation is one example of the subtle relationship between different summation methods and the mathematical tools used in physics.

```mermaid
graph LR
    A1["Ordinary sum diverges"] -->|"Specify a summation method"| A2["Regularized value (method stated)"]
    A3["Riemann zeta function"] -->|"Analytic continuation"| A2
    A2 -->|"Zeta regularization"| B1["Casimir-effect calculation"]
    A2 -->|"Zeta regularization and consistency condition"| B2["Bosonic string (D=26)"]
    B1 --> C["Difference between configurations"]
```

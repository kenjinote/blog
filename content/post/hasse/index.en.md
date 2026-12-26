---
title: "Helmut Hasse: A Number Theorist Who Bridged the Local and the Global"
description: "An overview of Helmut Hasse's life and mathematical contributions, including the Hasse principle, quadratic forms, and elliptic curves."
slug: "hasse"
date: "2026-09-20T20:10:00+09:00"
image: "eyecatch.jpg"
categories:
  - "mathematics"
  - "biography"
tags:
  - "Helmut Hasse"
  - "Number Theory"
  - "Hasse Principle"
  - "Elliptic Curves"
  - "History of Mathematics"
---

## 1. Introduction: Bridging the Local and the Global

Many readers of number theory will have encountered the local-global principle. The German mathematician **[Helmut Hasse](https://kenji.blog/en/p/hasse/)** (1898–1979) helped establish this approach and shaped 20th-century algebraic number theory. Building on his mentor [Kurt Hensel's](https://kenji.blog/en/p/hensel/) work on p-adic numbers, Hasse developed them into a powerful tool and helped create important frameworks in modern mathematics.

This article follows Hasse's life and surveys his mathematical work. The **Hasse principle** remains an important concept in modern mathematics.

## 2. Background and Early Life: From Kassel to the Navy

[Helmut Hasse](https://kenji.blog/en/p/hasse/) was born on August 25, 1898, in the city of Kassel, German Empire. His father was a judge, and he was raised in a strict, intellectual environment. Although Hasse showed an extraordinary talent for mathematics from a young age, his youth was deeply affected by the outbreak of World War I.

In 1915, while still a teenager, Hasse joined the Imperial German Navy and served aboard a warship. Even amid the hardships of military life during wartime, his passion for mathematics never faded. It is said that during every leave, he avidly read mathematical textbooks and independently worked on calculations, maintaining an unquenchable thirst for learning.

## 3. Göttingen and Marburg: Meeting [Kurt Hensel](https://kenji.blog/en/p/hensel/)

After the war ended in 1918, Hasse officially enrolled at the University of Göttingen. At the time, Göttingen was one of the world's leading mathematics centers, home to figures such as [David Hilbert](https://kenji.blog/en/p/hilbert/), Edmund Landau, and [Emmy Noether](https://kenji.blog/en/p/noether/). There, Hasse immersed himself in the latest mathematics and developed his abilities further.

Later, Hasse transferred to the University of Marburg, where he had a fateful encounter with **[Kurt Hensel](https://kenji.blog/en/p/hensel/)**, who would become his lifelong mentor. [Hensel](https://kenji.blog/en/p/hensel/) was the discoverer of an entirely new number system: the p-adic numbers. While many mathematicians at the time viewed p-adic numbers as mere mathematical curiosities, Hasse immediately recognized the immense potential of this new concept and developed it into a powerful tool for his research.

## 4. What are p-adic Numbers: A New Number System

Understanding Hasse's work begins with the concept of p-adic numbers. The real numbers we use daily are obtained by completing the rational numbers (fractions) based on the concept of "size (absolute value)"—a process of taking limits to fill in the gaps.

However, [Hensel](https://kenji.blog/en/p/hensel/) introduced a completely different concept of "distance." Fixing a prime number $p$, two rational numbers are defined as "close" if their difference can be divided by $p$ many times. Completing the rational numbers based on this strange distance yields the field of p-adic numbers $\mathbb{Q}_p$. In the world of p-adic numbers, infinite series that would diverge in the real world can converge, making it possible to treat congruence problems using analytical methods.

## 5. Establishment of the Hasse Principle (Local-Global Principle)

The local-global principle does not hold for every equation. A central example is the Hasse-Minkowski theorem for quadratic forms over the rational numbers. It states that a quadratic form $Q$ has a nontrivial rational zero if and only if it has a nontrivial zero over the real field $\mathbb{R}$ and over every $p$-adic field $\mathbb{Q}_p$. For a fixed quadratic form, arithmetic criteria for the local fields can reduce the checks in practice to finitely many places.

## 6. The Hasse-Minkowski Theorem: Application to Quadratic Forms

The most beautiful example of this local-global principle at work is the **Hasse-Minkowski Theorem** for quadratic forms.

Suppose we want to determine whether an equation $Q(x_1, x_2, \dots, x_n) = 0$, defined by a quadratic form $Q$ with rational coefficients, has a non-trivial rational solution (a solution where not all variables are zero). In this case, the following theorem holds:

$$
\text{The equation } Q(x) = 0 \text{ has a non-trivial solution over the rational field } \mathbb{Q} \iff \text{It has solutions over } \mathbb{Q}_p \text{ for all primes } p, \text{ and over the real field } \mathbb{R}
$$

The theorem gives a complete criterion for deciding whether a rational quadratic form has a nontrivial zero. This overwhelming success made Hasse's name resound throughout the mathematical world at a young age.

## 7. Hasse Diagram: Visualizing Order Structures and Algebra

Hasse's name also survives in the **Hasse Diagram**, frequently used in abstract algebra and discrete mathematics. This is a graph for visually representing partially ordered sets. Although Hasse himself was not the original inventor of this diagram, his name became attached to it because he used it so effectively to understand algebraic structures.

Below is an example of a Hasse diagram introducing the order of "divisibility" to the set of divisors of 30.

```mermaid
graph BT
    A["1"] --> B["2"]
    A --> C["3"]
    A --> D["5"]
    B --> E["6"]
    B --> F["10"]
    C --> E
    C --> G["15"]
    D --> F
    D --> G
    E --> H["30"]
    F --> H
    G --> H
```

In this way, Hasse was exceptionally skilled at intuitively and visually grasping abstract concepts.

## 8. Hasse-Weil Theorem: Rational Points on Elliptic Curves

Another extremely important contribution by Hasse is **Hasse's Theorem on Elliptic Curves** over finite fields. This was an epoch-making result, considered the first step toward an "analog of the [Riemann](https://kenji.blog/en/p/riemann/) Hypothesis" for algebraic varieties over finite fields.

Let $N$ be the number of rational points on an elliptic curve $E$ defined over a finite field $\mathbb{F}_q$ (a field with $q$ elements). Hasse proved that the number of rational points $N$ is close to $q + 1$ (the number of points on the projective line), and the error is bounded as follows:

$$
|N - (q + 1)| \le 2\sqrt{q}
$$

More generally, the Hasse-Weil bound for a smooth, projective, geometrically connected curve $C$ of genus $g$ over $\mathbb{F}_q$ is $\left|\#C(\mathbb{F}_q)-(q+1)\right|\leq 2g\sqrt{q}$. Separately, Weil formulated conjectures about zeta functions of varieties over finite fields; in 1974, Deligne proved the part corresponding to the Riemann hypothesis.

## 9. Contribution to Class Field Theory: Local Class Field Theory and Artin Reciprocity

When discussing Hasse's achievements, his massive contribution to **Class Field Theory** is indispensable. Class field theory describes the abelian extensions of a number field—finite extensions whose [Galois](https://kenji.blog/en/p/galois/) groups are abelian—in terms of arithmetic information about the base field.

Hasse played an important role in the proof of the reciprocity law proposed by Emil Artin. Using analytic methods and p-adic number theory, he gave Artin crucial advice and helped complete the proof. Hasse also played a central role in the development of local class field theory, relating global class field theory to the arithmetic of local fields.

## 10. Interaction with [Emmy Noether](https://kenji.blog/en/p/noether/) and Contemporaries

A particularly notable figure in Hasse's academic interactions is **[Emmy Noether](https://kenji.blog/en/p/noether/)**, often called the mother of abstract algebra. Hasse deeply resonated with Noether's abstract and structural approach, actively incorporating her framework of non-commutative algebra into his own number-theoretic research.

As a result of this collaboration, the **Albert-Brauer-Hasse-Noether Theorem**, proven by Hasse, Noether, Richard Brauer, and A. A. Albert, stands as a monumental achievement in the theory of algebras. This is also a beautiful example of the local-global principle.

## 11. The Masterpiece "Number Theory" and Educational Activities

Hasse was not only an outstanding researcher but also a very passionate and excellent educator. His textbook **"Number Theory"** (Zahlentheorie) became an influential reference for students of algebraic number theory. In this book, he carefully explained abstract and difficult concepts using concrete and intuitive examples. His emphasis on explicit, computable methods influenced many of his students.

## 12. Turbulent Times: World War II and Post-War Reconstruction
Hasse's relationship with the Nazi regime cannot be reduced to having been forced into political compromise. He held strong German nationalist views and approved of some of Hitler's policies, while maintaining academic ties with Jewish mathematicians, including his mentor Kurt Hensel, and resisting some Nazi attempts to subordinate mathematics to political doctrine. During the war, he worked on military problems in a naval research unit ([MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Hasse/), [Deutsche Biographie](https://www.deutsche-biographie.de/dbo063122.html)).

In September 1945, the British occupation authorities dismissed Hasse from his post at Göttingen and ended his right to teach. He later obtained a research post in Berlin, returned to teaching there in 1948, became a professor at Humboldt University in 1949, and moved to the University of Hamburg in 1950.

## 13. Editing Crelle's Journal and Later Years

Hasse also poured his passion into editing the specialized mathematics journal **"Crelle's Journal"** (Journal für die reine und angewandte Mathematik), where he served as chief editor. He continuously provided a platform to introduce talent to the world by actively publishing promising papers by young mathematicians. Even in the post-war chaos, his efforts toward the reconstruction of the German mathematical community and the resumption of international exchanges were immeasurable.

## 14. Conclusion: Legacy to Modern Mathematics

[Helmut Hasse](https://kenji.blog/en/p/hasse/) died in 1979. The fact that he always masterfully integrated the opposing concepts of "concrete and abstract" and "local and global" is proven by the numerous theorems he left behind.

His p-adic approach and the Hasse Principle have expanded their applications across a wide range of fields, including modern arithmetic geometry and cryptography. The figure of a scholar who continued to pursue truth while surviving a turbulent era, and the beautiful mathematical theories he wove, will surely remain a guiding light for those who aspire to study mathematics for a long time to come.

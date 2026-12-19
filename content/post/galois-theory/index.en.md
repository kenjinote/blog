---
title: "Galois Theory - Why There Is No Solvable Formula for Equations of Degree 5 or Higher and the Birth of Group Theory"
description: "What is Galois Theory? Why is there no formula for solving equations of degree 5 or higher? We will explain the foundations of group theory left by Évariste Galois and the beauty of symmetry in mathematics in an easy-to-understand way."
slug: "galois-theory"
date: "2026-09-14T13:04:13+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "algebra"]
tags:
  - "Galois Theory"
  - "Group Theory"
  - "Symmetry"
  - "History"
---

# 1. Introduction: What is [Galois Theory](https://kenji.blog/en/p/galois-theory/)?

In the history of mathematics, one of the most dramatic and profound theories is **[Galois Theory](https://kenji.blog/en/p/galois-theory/)**.
This theory was constructed in the early 19th century by the young French mathematician [Évariste Galois](https://kenji.blog/en/p/galois/).
[Galois Theory](https://kenji.blog/en/p/galois-theory/) brilliantly solved the age-old problem of "Why is there no general formula for equations of degree 5 or higher?" by using a completely new concept called a **Group**.

In this article, we will explain everything from the basic ideas of [Galois theory](https://kenji.blog/en/p/galois-theory/) to its historical background and its impact on modern mathematics as deeply and clearly as possible. Let's open the door to algebra and touch the beauty of symmetry.

## 1.1 What is a Solution Formula for an Equation?

The quadratic equation $ax^2 + bx + c = 0$ we learn in junior high school has the following solution formula:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

Here, assume $a \ne 0$. The formula expresses the solutions of a quadratic equation using finitely many arithmetic and root operations on its coefficients $a, b, c.
For cubic and quartic equations, although more complex, similar solution formulas using the four arithmetic operations and roots exist, which were discovered by 16th-century Italian mathematicians (Cardano, Tartaglia, Ferrari, etc.). These were major breakthroughs in the history of mathematics.

Write the general quintic as $ax^5 + bx^4 + cx^3 + dx^2 + ex + f = 0$. The claim concerns a formula in radicals for the general quintic with arbitrary coefficients; some particular quintic equations can be solved by radicals. [Lagrange](https://kenji.blog/en/p/lagrange/) studied permutations of the roots, and Ruffini published an early attempt to prove the impossibility of a general solution, though his proof was not widely accepted as conclusive. In 1824, [Abel](https://kenji.blog/en/p/abel/) proved that no formula in radicals exists for the general quintic. This result is known as the [Abel](https://kenji.blog/en/p/abel/)-Ruffini theorem. It did not yet provide a criterion for deciding whether an individual equation is solvable by radicals. ([Ruffini](https://mathshistory.st-andrews.ac.uk/Biographies/Ruffini/); [[Abel](https://kenji.blog/en/p/abel/)](https://mathshistory.st-andrews.ac.uk/Biographies/[Abel](https://kenji.blog/en/p/abel/)/))

# 2. Symmetry and the Birth of Group Theory

[Galois](https://kenji.blog/en/p/galois/)'s greatest achievement was not treating the solutions of equations as mere "numbers", but focusing on the **symmetry** among the solutions. He described the inherent structure of an equation using a new concept called a "group".

## 2.1 Permutation of Solutions and the [Galois](https://kenji.blog/en/p/galois/) Group

Consider the operation of swapping (permuting) the solutions of an equation.
If the relational expressions holding among the solutions (relations as polynomials with rational coefficients) are preserved even when the solutions are swapped, that permutation is said to "preserve the symmetry of the equation".
[Galois](https://kenji.blog/en/p/galois/) discovered that the collection of permutations preserving such symmetry has a mathematical structure called a **group**. This group is called the **[Galois](https://kenji.blog/en/p/galois/) Group** of the equation.

```mermaid
graph TD
    A["Equation"] -->|"Find solutions"| B["Set of solutions"]
    B -->|"Permutation operation"| C["Collection of symmetries"]
    C -->|"Structuring"| D["Galois Group"]
    D -->|"Analysis of properties"| E["Determine the existence of a solution formula"]
```

## 2.2 Basics of Group Theory and Solvable Groups

Here, let's introduce the basic concepts of group theory.
A group $G$ is a set equipped with a closed binary operation (such as multiplication or composition) satisfying the following three conditions:

1. **Associative law**: For any $a, b, c \in G$, $(a \cdot b) \cdot c = a \cdot (b \cdot c)$ holds.
2. **Existence of an identity element**: There exists an element $e \in G$ such that for any $a \in G$, $a \cdot e = e \cdot a = a$ holds.
3. **Existence of an inverse element**: For any $a \in G$, there exists an $a^{-1} \in G$ such that $a \cdot a^{-1} = a^{-1} \cdot a = e$ holds.

For polynomials over a field of characteristic zero, solvability by radicals is equivalent to the Galois group of the splitting field being solvable. A group $G$ is solvable if it has a subnormal series $\{e\}=G_0 \triangleleft G_1 \triangleleft \cdots \triangleleft G_m=G$, where each $G_i$ is normal in $G_{i+1}$ and every factor group $G_{i+1}/G_i$ is abelian. These factor groups need not be cyclic.

# 3. Why Can't Quintic Equations Be Solved?

By using [Galois theory](https://kenji.blog/en/p/galois-theory/), the reason why there is no solution formula for equations of degree 5 or higher becomes surprisingly clear.

## 3.1 Field Extensions and the [Galois](https://kenji.blog/en/p/galois/) Correspondence

To study the roots of a polynomial, we can extend a base field such as the rational numbers $\mathbb{Q}$. The smallest field containing all the roots is called its splitting field. For a finite Galois extension $L/K$, there is an inclusion-reversing correspondence (**Galois correspondence**) between the intermediate fields $K \subseteq M \subseteq L$ and the subgroups of $\mathrm{Gal}(L/K)$. The field $M$ corresponds to the subgroup $\mathrm{Gal}(L/M)$. The theorem requires the extension to be finite and Galois.

```mermaid
graph LR
    subgraph "Field Extension"
        E["Extension Field E"]
        M["Intermediate Field M"]
        K["Base Field K"]
        E --- M
        M --- K
    end
    subgraph "Galois Group"
        I["Trivial Group {e}"]
        H["Subgroup H"]
        G["Galois Group G"]
        I --- H
        H --- G
    end
    E -.->|"Correspondence"| I
    M -.->|"Correspondence"| H
    K -.->|"Correspondence"| G
```

## 3.2 Insolvability of the Alternating Group of Degree 5

The general degree-$n$ polynomial with independent coefficients has symmetric group $S_n$ as its Galois group; this group consists of all permutations of its roots. A particular polynomial may instead have a proper subgroup of $S_n$ as its Galois group.
For $n=2, 3, 4$, the symmetric group $S_n$ is known to be a solvable group. This corresponds to the existence of solution formulas for quadratic, cubic, and quartic equations.

However, for $n \ge 5$, the structure of the symmetric group $S_n$ changes significantly. The **alternating group** $A_5$ (a group consisting only of even permutations) contained in $S_5$ is a "simple group" that has no normal subgroups other than the trivial ones, and it is non-abelian (non-commutative).
Such simple non-commutative groups are not solvable groups.
Therefore, the [Galois](https://kenji.blog/en/p/galois/) group $S_5$ of a general quintic equation is no longer a solvable group, and as a result, it is proved that "a solution formula using radicals does not exist".

$$
\text{The [Galois](https://kenji.blog/en/p/galois/) group } S_5 \text{ of a general quintic equation is not a solvable group}
$$

This does not simply mean "a formula hasn't been found yet," but shows the definitive fact that "such a formula cannot mathematically exist."

# 4. The Life of [Évariste Galois](https://kenji.blog/en/p/galois/)

While the beauty of [Galois theory](https://kenji.blog/en/p/galois-theory/) shines brilliantly in the history of mathematics, [Galois](https://kenji.blog/en/p/galois/)'s own dramatic life also never ceases to captivate many people.

[Galois](https://kenji.blog/en/p/galois/) was born near Paris in 1811. He developed his work on equations and submitted papers to the French Academy of Sciences in 1829. [Cauchy](https://kenji.blog/en/p/cauchy/) advised him to revise and resubmit his work. A revised memoir entered for the Academy's prize in 1830 was not found among the papers after Fourier, who was to handle it, died. For a different memoir submitted in 1831, Poisson said the exposition was not clear or developed enough to judge the proof's rigor, and encouraged Galois to publish a fuller account. Galois also failed the École Polytechnique entrance examination twice; the failures cannot be attributed simply to clashes with examiners. The [MacTutor biography](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) summarizes these submissions.

Moreover, as an enthusiastic republican, he immersed himself in political activities. He was expelled from school for his radical statements against the monarchy, and even experienced imprisonment. Despite being a mathematical genius, his passion was always directed toward politics and social revolution as well.

On May 29, 1832, [Galois](https://kenji.blog/en/p/galois/) wrote to his friend Auguste Chevalier, outlining mathematical results. The letter does contain a phrase meaning “I have no time,” but it is not a marginal note about foreseeing his death: it appears in a passage about a different line of research, where Galois says he lacks time and his ideas are not yet fully developed. The [letter's text](https://fr.wikisource.org/wiki/%C5%92uvres_math%C3%A9matiques/6) can be read here. Accounts of what led to the duel differ, and the surviving record does not support a definite claim about its motive.

[Galois](https://kenji.blog/en/p/galois/) was shot in the abdomen in the duel on May 30 and died the next day, May 31, aged 20. After his death, Joseph [Liouville](https://kenji.blog/en/p/liouville/) studied and edited his papers; he published them in a mathematics journal in 1846, bringing Galois's work to a wider mathematical audience. The [MacTutor biography](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) also records this publication history.

# 5. The Impact of [Galois Theory](https://kenji.blog/en/p/galois-theory/) on Modern Mathematics

The abstract seeds of "groups" and "field extensions" that [Galois](https://kenji.blog/en/p/galois/) sowed greatly transformed subsequent mathematics.
It is no exaggeration to say that modern **abstract algebra** developed with [Galois theory](https://kenji.blog/en/p/galois-theory/) as its starting point. The style of finding structures in collections of all kinds of objects—not just numbers, but polynomials, matrices, and functions—and studying them has become firmly established.

Furthermore, the idea of capturing symmetry as a group plays a fundamental role not only in mathematics but also in a wide range of fields such as physics, chemistry, and information science.
For example, the Standard Model of particle physics is built on the continuous group theory called Lie groups. Cryptographic systems that help secure communications and error-correcting codes (such as Reed–Solomon codes used in CDs, DVDs, and QR codes) use arithmetic over finite fields. They are related to finite-field theory, but are not all direct applications of Galois theory itself. For more on cryptography, see [this history of cryptography](https://kenji.blog/en/p/history-of-cryptography-enigma-to-rsa/).

# 6. Conclusion and Outlook

[Galois theory](https://kenji.blog/en/p/galois-theory/) teaches us that behind the equations, which at first glance look like nothing more than a complex sequence of formulas, lies a beautiful geometric structure of symmetry.
It is perhaps the greatest paradox and miracle in the history of science that a theory born to show the "negative" result that quintic equations cannot be solved, ended up becoming an immense light that illuminated the entirety of modern mathematics, opening up a completely new mathematical world.

The journey exploring the beauty of symmetry hidden in equations started with [Galois](https://kenji.blog/en/p/galois/) and continues today into cutting-edge mathematics (such as the Langlands program). The flashes of brilliance left by [Galois](https://kenji.blog/en/p/galois/) in his short life continue to provide us with infinite inspiration even now, nearly 200 years later.

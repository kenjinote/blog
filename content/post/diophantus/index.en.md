---
title: "Diophantus: The Father of Algebra and His Great Legacy"
description: "A detailed explanation of the life of the ancient Greek mathematician Diophantus, his masterpiece 'Arithmetica', Diophantine equations, and the mystery hidden in his epitaph."
slug: "diophantus"
date: 2026-09-20T18:40:00+09:00
image: "eyecatch.jpg"
categories:
  - "mathematics"
  - "biography"
tags:
  - "Diophantus"
  - "Algebra"
  - "Greek Mathematics"
  - "History of Mathematics"
---

## 1. Introduction

Diophantus, sometimes called the father of algebra, was an ancient mathematician active in Alexandria. His *Arithmetica* influenced later mathematics in the Islamic world and Renaissance Europe. Fermat’s famous marginal note in the book concerned a claim later known as Fermat’s Last Theorem.

This article covers Diophantus’s context, the *Arithmetica*, and the equations named after him. It also examines a later mathematical poem often called his “epitaph.” Solving its riddle gives 84, but that answer is not historical evidence of Diophantus’s actual lifespan.

## 2. [Diophantus](https://kenji.blog/en/p/diophantus/)'s Life and Historical Background

### 2.1 A Life Shrouded in Mystery

Almost no contemporary records establish when Diophantus was born or died. He is commonly placed in third-century CE Alexandria, but the chronology is disputed; “200–284” is a conjectural estimate, not a documented lifespan. References to Hypsicles and Theon provide broad chronological clues, not precise dates. [MacTutor’s biography](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/) explains this uncertainty.

### 2.2 Hellenistic Culture and Alexandria

Alexandria was an important center of scholarship from the Hellenistic period into Roman times. However, no surviving evidence shows that Diophantus used the Great Library or identifies the scholars and texts he studied. Babylonian influence is one proposal discussed by historians, not an established fact about his education.

```mermaid
timeline
    title "Historical Timeline Related to Diophantus"
    "3rd Century BC" : "Euclid writes 'Elements'"
    "3rd Century AD" : "Diophantus is active in Alexandria" : "Writes his major work 'Arithmetica'"
    "Late 4th century" : "Hypatia is later credited with a commentary; attribution is debated"
    "7th Century AD" : "Islamic conquest of Alexandria"
    "9th Century AD" : "Translations into Arabic progress"
    "17th Century AD" : "Fermat reads the Latin translation of 'Arithmetica'"
    "1993–1995" : "Wiles announces, corrects, and publishes the proof with Taylor"
```

## 3. The Impact of His Masterpiece *Arithmetica*

[Diophantus](https://kenji.blog/en/p/diophantus/)'s greatest achievement is his book *Arithmetica*, which is said to have consisted of 13 volumes. Unfortunately, only six of them survive in Greek today, and four more have been discovered in Arabic translation.

### 3.1 The Dawn of Symbolic Algebra

In the *Arithmetica*, Diophantus used abbreviated signs for the unknown, its powers, and operations. His sign for the unknown served a role similar to modern $x$, but it was not the letter $x$ or a fully modern symbolic algebra. This notation is commonly called syncopated algebra.

Modern illustrative example (not a historical equation from Diophantus):

$$
3x^3 - 2x^2 + 5x - 1 = 0
$$

### 3.2 Problems Addressed and Rational Solutions

The *Arithmetica* contains problems with determinate and indeterminate equations. Counts vary with the text and how problems are grouped; about 130 indeterminate problems is a commonly cited estimate. See [MacTutor’s discussion](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/). Diophantus mainly sought positive rational solutions. He did not accept negative answers in this framework, but the ancient treatment of zero and irrational numbers should not be equated with modern number systems.

For illustration, the modern equation $4x+20=4$ has the solution $x=-4$. This is not a documented problem from Diophantus; it only illustrates why a negative answer falls outside the positive rational solutions usually sought in the *Arithmetica*.

## 4. Diophantine Equations

Today, the term "Diophantine equation" refers to a **polynomial equation with integer coefficients for which only integer solutions are sought**. Although [Diophantus](https://kenji.blog/en/p/diophantus/) himself also sought rational solutions, this developed into an important branch of "number theory" in later mathematics.

### 4.1 Linear Diophantine Equations

The simplest Diophantine equation is a linear equation with two variables (linear Diophantine equation).

$$
ax + by = c \quad (a, b, c \text{ are integers})
$$

Assume $a$ and $b$ are not both zero. A necessary and sufficient condition for this equation to have an integer solution $(x, y)$ is that the greatest common divisor of $a$ and $b$, $\gcd(a, b)$, divides $c$ (Bézout's identity).

**Example:**
Consider the equation $4x + 6y = 8$.
Since $\gcd(4, 6) = 2$, and $2$ divides $8$, integer solutions exist.
One solution is $x = 2, y = 0$ ($4(2) + 6(0) = 8$).
Also, the general solution can be expressed as $x = 2 + 3k, y = -2k$ (where $k$ is any integer).

### 4.2 Pythagorean Triples and Nonlinear Diophantine Equations

The familiar equation from the Pythagorean theorem is also a type of Diophantine equation.

$$
x^2 + y^2 = z^2
$$

A set of positive integers $(x, y, z)$ satisfying this equation is called a **Pythagorean triple**; $(3,4,5)$ and $(5,12,13)$ are familiar examples. Book II, Problem 8 of the *Arithmetica* asks how to divide a square into two squares. Fermat’s famous marginal note appears in Bachet’s edition beside this problem.

> "It is impossible to separate a cube into two cubes, or a fourth power into two fourth powers, or in general, any power higher than the second, into two like powers. I have discovered a truly marvelous proof of this, which this margin is too narrow to contain."

This is the famous **[Fermat’s Last Theorem](https://kenji.blog/en/p/fermats-last-theorem/)**: for $n>2$, $x^n+y^n=z^n$ has no positive integer solutions. [Andrew Wiles](/en/p/wiles/) announced a proof in 1993; after a gap was found, he and Richard Taylor completed the correction, which was published in 1995. More than 350 years passed between Fermat’s note and the published proof.

```mermaid
graph TD
    A["Diophantine Equations"] --> B["Linear Equations (ax + by = c)"]
    A --> C["Nonlinear Equations"]
    C --> D["Pythagorean Triples (x^2 + y^2 = z^2)"]
    C --> E["Pell's Equation (x^2 - ny^2 = 1)"]
    D -.->|"Generalization by Fermat"| F["Fermat's Last Theorem (x^n + y^n = z^n, n>=3)"]
    B --> G["Solving via Euclidean Algorithm"]
```

## 5. [Diophantus](https://kenji.blog/en/p/diophantus/)'s Epitaph

The so-called “epitaph of Diophantus” is not reliable evidence about his actual tomb or lifespan. It is a later mathematical poem about age, transmitted as Greek Anthology 14.126 and traditionally associated with Metrodorus. The main compilation of the Greek Anthology known today was made by Constantine Cephalas around 900. [A scholarly study of the poem](https://www.cambridge.org/core/books/poetry-and-number-in-graecoroman-antiquity/arithmetical-poems-in-ap-14/7E6F138C7C2FA3AFCF9C61F2428F2D3B) treats it as a later poetic work, not a text by Diophantus.

### 5.1 The Content of the Epitaph

> Here lies [Diophantus](https://kenji.blog/en/p/diophantus/). The numbers tell the length of his life.
> For $\frac{1}{6}$ of his life he was a boy.
> After $\frac{1}{12}$ more, his beard began to grow.
> After $\frac{1}{7}$ more, he married.
> Five years after his marriage, his son was born.
> But alas, the son died at half his father's age.
> Four years after his son's death, he too breathed his last in sorrow.

### 5.2 Solution via Equation

If we let $x$ be [Diophantus](https://kenji.blog/en/p/diophantus/)'s lifespan (years lived), the above text can be expressed as the following equation:

$$
\frac{x}{6} + \frac{x}{12} + \frac{x}{7} + 5 + \frac{x}{2} + 4 = x
$$

Let's solve this equation.

First, find the least common multiple of the denominators of the fractions. The least common multiple of 6, 12, 7, and 2 is 84.
Multiply both sides by 84.

$$
14x + 7x + 12x + 420 + 42x + 336 = 84x
$$

Combine the $x$ terms.

$$
(14 + 7 + 12 + 42)x + (420 + 336) = 84x \\
75x + 756 = 84x
$$

Collect $x$ on the right side.

$$
756 = 84x - 75x \\
756 = 9x
$$

Divide both sides by 9.

$$
x = 84
$$

In the poem, Diophantus dies at **84**. This is the answer implied by the poem, not evidence about his actual life. The ages implied by its conditions are as follows:

- Boyhood: $84 \times \frac{1}{6} = 14$ years (ages 0-14)
- Youth: $84 \times \frac{1}{12} = 7$ years (ages 14-21)
- Until marriage: $84 \times \frac{1}{7} = 12$ years (ages 21-33)
- Birth of son: 5 years after marriage (33 + 5 = 38 years old)
- Son's lifespan: $84 \times \frac{1}{2} = 42$ years
- Son's death: when [Diophantus](https://kenji.blog/en/p/diophantus/) was 80 (38 + 42 = 80 years old)
- [Diophantus](https://kenji.blog/en/p/diophantus/)'s death: 4 years after son's death (80 + 4 = 84 years old)

## 6. Influence on Later Generations and Legacy

Diophantus’s works were preserved and studied in the Byzantine world and the Islamic world. The later *Suda* associates Hypatia with a commentary on the *Arithmetica*, but that attribution is debated and no such commentary survives. It should not be presented as a confirmed fact.

Four books of the *Arithmetica* survive in a medieval Arabic translation: Books IV–VII. The translation is attributed to Qusṭā ibn Lūqā, though scholars discuss how the surviving manuscript transmits that translation. See this [modern critical study](https://api.pageplace.de/preview/DT0400.9781351694971_A43413058/preview-9781351694971_A43413058.pdf#page=27).

In the 16th century, as Greek classics were rediscovered in Renaissance Europe, *Arithmetica* was translated into Latin. A bilingual Greek and Latin edition published by [Claude Gaspard Bachet](https://kenji.blog/en/p/bachet/) de Méziriac in 1621 became widely read. It was this Bachet edition of *Arithmetica* that [Fermat](https://kenji.blog/en/p/fermat/) studied carefully, which triggered the opening of a new door in mathematics.

The theory of Diophantine equations was subsequently deeply studied by giants such as [Leonhard Euler](https://kenji.blog/en/p/euler/), [Joseph-Louis Lagrange](/en/p/lagrange/), and [Carl Friedrich Gauss](/en/p/gauss/). Their research grew into the vast mathematical fields of modern "algebraic number theory" and "algebraic geometry". The 10th of Hilbert's 23 problems was "to find a general algorithm to determine whether a given Diophantine equation is solvable," and in 1970 Yuri Matiyasevich proved that "no such algorithm exists." The name of [Diophantus](https://kenji.blog/en/p/diophantus/) is deeply engraved at the cutting edge of modern mathematics.

## 7. Conclusion

Diophantus was an important ancient pioneer in solving equations with abbreviated notation for unknowns and operations. The *Arithmetica* influenced the later development of number theory and algebra.

The answer “84” comes from solving the conditions in a later poem. It is not historical evidence that Diophantus himself lived to age 84.

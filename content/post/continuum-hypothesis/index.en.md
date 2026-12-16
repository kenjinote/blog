---
title: "The Continuum Hypothesis: Cantor's Question and Its Independence from ZFC"
description: "An introduction to the Continuum Hypothesis (CH), the relative consistency results of Gödel and Cohen, and its mathematical background."
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Continuum Hypothesis", "Cantor", "Infinity", "Math"]
---

## 1. Introduction: Measuring the Size of Infinity

The concept of infinity has long been debated. In the late 19th century, [Georg Cantor](https://kenji.blog/en/p/cantor/) developed set theory and rigorous methods for comparing infinite sets. Earlier ideas about comparing infinities existed, but Cantor helped establish the modern mathematical framework and showed that infinite sets can have **different cardinalities**.

Considering the set of natural numbers $\mathbb{N}$ and the set of real numbers $\mathbb{R}$, [Cantor's diagonal argument](/en/p/cantors-diagonal-argument/) showed that the set of real numbers is "strictly larger" than the set of natural numbers. The cardinality of the natural numbers is denoted by $\aleph_0$ (aleph-null), and the cardinality of the real numbers by $\mathfrak{c}$ (cardinality of the continuum) or $2^{\aleph_0}$. According to Cantor's theorem, $\aleph_0 < 2^{\aleph_0}$.

Here, Cantor had a natural question: "Does there exist a set with a cardinality positioned in the **middle** of the cardinality of the natural numbers and the cardinality of the real numbers?"
This is the origin of the **[Continuum Hypothesis](https://kenji.blog/en/p/continuum-hypothesis/)** (CH), which would later shake the foundations of mathematics.

## 2. Rigorous Definition of the [Continuum Hypothesis](https://kenji.blog/en/p/continuum-hypothesis/) (CH)

The continuum hypothesis is formulated as follows.

> **[Continuum Hypothesis](https://kenji.blog/en/p/continuum-hypothesis/) (CH)**
> There is no set whose cardinality is strictly between that of the integers $\aleph_0$ and the real numbers $2^{\aleph_0}$.
> That is, $\aleph_1 = 2^{\aleph_0}$.

Here, $\aleph_1$ refers to the next largest infinite cardinality after $\aleph_0$. If CH is true, the size of the set of real numbers is the next largest infinity after the set of natural numbers.

### Expressing Formulas with KaTeX

Mathematically, for any infinite set $S$, the cardinality of its power set $\mathcal{P}(S)$ is strictly greater than the cardinality of the original set (Cantor's theorem).
$$ |S| < |\mathcal{P}(S)| $$
Therefore, for the set of natural numbers $\mathbb{N}$,
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
holds. CH is the assertion that no other cardinality exists in between these.

## 3. Hilbert's First Problem

At the 1900 International Congress of Mathematicians in Paris, [David Hilbert](https://kenji.blog/en/p/hilbert/) presented 23 problems for mathematics. His **first problem** concerned the Continuum Hypothesis and the well-ordering theorem (in the formulation of the time, the problem of well-ordering the real numbers). It is therefore imprecise to describe the whole first problem simply as "proving the Continuum Hypothesis."

## 4. Axiomatization of Set Theory: The ZFC Axiom System

The **ZFC axioms** are a prominent formal foundation for set theory, developed through the work of Ernst Zermelo, Adolf Fraenkel, and others. ZFC is Zermelo-Fraenkel set theory with the axiom of choice. It is widely used in mathematics, alongside other approaches to foundations.

One common list treats Separation and Replacement as distinct axiom schemas. The total count depends on how axioms are grouped:
1. Axiom of extensionality
2. Axiom of empty set
3. Axiom of pairing
4. Axiom of union
5. Axiom of power set
6. Axiom schema of Separation (selecting definable subsets)
7. Axiom schema of Replacement (forming the image of a set under a definable function)
8. Axiom of infinity
9. Axiom of regularity (or foundation)
10. Axiom of Choice

Using these axioms, mathematicians attempted to determine the truth or falsehood of CH.

## 5. [Kurt Gödel](https://kenji.blog/en/p/godel/) and the "Constructible Universe"

In 1940, [Kurt Gödel](https://kenji.blog/en/p/godel/) showed that **if ZFC is consistent, then ZFC plus CH is also consistent**. This is a relative consistency result; it does not establish the consistency of ZFC itself.

Gödel constructed a model of sets called the **Constructible Universe** ($L$). In $L$, all sets are constructed hierarchically by logical formulas. Gödel showed that all ZFC axioms are satisfied in this $L$, and furthermore, **CH is also true**.

More precisely, Gödel's result shows that if ZFC is consistent, then adding CH does not produce a contradiction. By itself, it does not show that ZFC cannot refute CH.

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"is modeled by"| L
    L -->|"satisfies"| CH
    ZFC -.->|"Con(ZFC) implies Con(ZFC + CH)"| CH
```

## 6. Paul Cohen and "Forcing"

In 1963, Paul Cohen used **forcing** to show that **if ZFC is consistent, then ZFC plus the negation of CH is also consistent**.

In forcing, a model $M$ is extended using a filter $G$ that is generic over $M$, producing an extension $M[G]$. Under suitable assumptions, this can yield a model of ZFC in which CH is false. Making the continuum have cardinality $\aleph_2$ is one example of such a construction.

```mermaid
graph TD
    M["Ground Model (ZFC)"]
    G["Generic Filter"]
    MG["Generic Extension M[G]"]
    M -->|"forcing"| MG
    G -->|"added to"| MG
    MG -->|"satisfies"| NOT_CH["Not CH"]
```

## 7. Conclusion: The "Independence" That Can Neither Be Proved Nor Disproved

Together, Gödel's and Cohen's results show that, assuming ZFC is consistent, ZFC proves neither CH nor its negation. In this sense, CH is **independent** of ZFC.

The result shows that ZFC alone does not determine the cardinality of the continuum. This is related to foundational questions raised by [Gödel's incompleteness theorems](https://kenji.blog/en/p/godels-incompleteness-theorems/), but CH's independence is not simply an instance of those theorems.

### Perspectives on Modern Set Theory

Even after it was found that the continuum hypothesis is independent, mathematicians did not stop thinking there. Today, attempts continue to determine the truth or falsehood of the continuum hypothesis by adding new axioms (such as large cardinal axioms and forcing axioms) to ZFC.

For example, in frameworks such as $\Omega$-logic from the research of W. Hugh Woodin and others, a view is proposed that it is more natural to consider CH as "false" assuming certain strong axioms. On the other hand, from another perspective, there is an opinion that it is desirable for CH to be "true," and an ultimate conclusion has not been reached.

## 8. Exploring the Detailed Mathematical Background

To deepen our understanding of the continuum hypothesis, let's look more closely at the concepts of ordinal numbers and cardinal numbers.

### Ordinal Numbers and Well-Ordered Sets
Ordinal numbers are a concept that abstracts the "ordering" of a set. The set of natural numbers $\mathbb{N}$ is well-ordered by the usual less-than relation. The order type of this entire arrangement is called $\omega$ (omega). After $\omega$, it continues infinitely as $\omega+1, \omega+2, \dots$, and further continues as $\omega+\omega, \omega \times \omega, \omega^{\omega}$. All of these are countable (the same cardinality as the natural numbers).

If we consider the set of all countable ordinal numbers, it itself becomes a well-ordered set, and its order type is no longer countable. This is called the first uncountable ordinal number, and is denoted by $\omega_1$. The cardinality of $\omega_1$ is $\aleph_1$.

### Aleph Numbers
Cantor named the infinite cardinalities in increasing order as $\aleph_0, \aleph_1, \aleph_2, \dots$.
- $\aleph_0$ : Cardinality of the natural numbers $\mathbb{N}$
- $\aleph_1$ : Cardinality of $\omega_1$ (the cardinality of the set of all countable ordinal numbers)
- $\dots$

CH is the claim that $2^{\aleph_0} = \aleph_1$. If CH is false, there is a possibility that it could be a larger cardinality, such as $2^{\aleph_0} = \aleph_2$ or $2^{\aleph_0} = \aleph_{\omega+1}$ (however, there are restrictions such as $2^{\aleph_0} \neq \aleph_{\omega}$ due to König's theorem).

### The Mechanism of Cohen's Forcing
Forcing is a very difficult technique, but its core idea is as follows.
For a base model $M$, consider a set $P$ of conditions (Poset) that "gradually" approximate a new subset. We find a filter $G$ (a special object called a generic filter, not belonging to $M$) that collects consistent conditions in $P$, and add $G$ to $M$ to create a new model $M[G]$.

Cohen constructed a forcing method to add a large number of new functions from natural numbers to $\{0, 1\}$ (corresponding to real numbers), for example $\aleph_2$ of them. As a result, the number of real numbers in $M[G]$ became $\aleph_2$ or more, making CH false.

## 9. Philosophical Implications

CH's independence also bears on philosophy of mathematics, though philosophical positions are diverse.
- **One Platonist view** holds that mathematical objects exist independently of human notation and that CH has an objective truth value. Platonists differ over which axioms should be accepted.
- **One formalist emphasis** is the study of formal systems and their proofs. The relative consistency of ZFC+CH and ZFC+¬CH provides an example of comparing systems with different axioms. Formalism should not be reduced to the claim that mathematics is merely a game.

## 10. Summary

Gödel and Cohen showed, on the assumption that ZFC is consistent, that adding either CH or its negation to ZFC is consistent. This is the independence of CH from ZFC. Subsequent work, including forcing, opened further ways to study models of set theory and additional axioms.

The Continuum Hypothesis remains an important example in the study of infinite cardinalities, axioms, and mathematical foundations.

## Supplement: Further Thoughts on Infinity

Research into infinity has continued since Cantor. The independence results show how different set-theoretic universes can be studied by varying axioms. Philosophical questions about mathematical objects intersect with other fields, though these connections do not themselves settle CH.

### References

- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.
- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.
- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.

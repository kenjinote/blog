---
title: "The ABC Conjecture and IUT: A Claimed Proof and an Ongoing Debate"
date: "2026-09-14T13:00:00+09:00"
lastmod: 2026-12-28
slug: "abc-conjecture"
image: "eyecatch.jpg"
categories: ["mathematics", "science"]
tags: ["ABC Conjecture", "Number Theory", "IUT Theory", "Shinichi Mochizuki"]
draft: false
description: "An accessible account of the ABC conjecture, Shinichi Mochizuki’s claimed IUT proof, its publication in PRIMS, and the unresolved mathematical debate."
---

## What the ABC conjecture says

Let $a,b,c$ be pairwise coprime positive integers with $a+b=c$. The **radical** of a positive integer $n$ is the product of its distinct prime divisors:

$$\operatorname{rad}(n)=\prod_{p\mid n}p$$

For example, $\operatorname{rad}(2^3\cdot3^2)=6$. The radical ignores prime exponents and can therefore be much smaller than the integer itself.

The ABC conjecture says that for every $\varepsilon>0$ there is a constant $K_\varepsilon$ such that every such triple satisfies

$$c\le K_\varepsilon\operatorname{rad}(abc)^{1+\varepsilon}$$

The constant may depend on $\varepsilon$. Joseph Oesterlé and David Masser formulated the conjecture in 1985. It expresses a strong constraint linking addition to prime factorization; it is not the simple rule that small prime factors of $a$ and $b$ force $c$ to have a large prime factor.

## Mochizuki’s claimed proof through IUT

In 2012, Shinichi Mochizuki of Kyoto University released papers introducing Inter-universal Teichmüller theory (IUT) as a new framework for problems in Diophantine geometry, including the ABC conjecture. IUT is a highly technical theory involving arithmetic objects such as elliptic curves over number fields and ideas related to Teichmüller theory, Hodge–Arakelov theory, and anabelian geometry. Concepts such as Hodge theaters and the log-theta lattice are used to compare arithmetic data across structures. Describing it simply as “putting addition and multiplication in separate universes” would be misleading.

Mochizuki claims that the ABC conjecture follows from IUT. The four papers underwent a lengthy refereeing process and appeared in a 2021 special issue of *Publications of the Research Institute for Mathematical Sciences* (PRIMS). Publication is an important fact, but it does not by itself establish consensus across mathematics or end the dispute.

## What remains disputed

In a 2018 report, Peter Scholze and Jakob Stix argued that a key step—moving from Theorem 3.11 to Corollary 3.12 of IUT III, which is used in the route to the ABC inequality—has a gap. Mochizuki rejects their criticism as based on a misunderstanding of the theory and restated his position in an October 2025 report. This paragraph summarizes the authors’ stated positions; it is not an independent verification of the IUT proof.

The IUT dispute concerns Mochizuki’s proof claim and the objections by Scholze and Stix. The ABC formalization released in December 2026 is a separate development; the next section describes the scope of its checks and how its statements relate to the original files.

## A new announcement in December 2026

The 41 Lean files released on 7 December contained theorem statements only, with proofs replaced by `sorry`. Luke Sernau later published a readable Lean edition that includes proofs. Michael Rubinstein at the University of Waterloo reports independently compiling and checking proofs of statements 1–6, including ABC over the rationals and number fields, with Lean and six kernels. The edition’s statements are close to, but not always identical with, the 7 December files, and no Lean theorem connects the two. Formal verification checks a proof against its encoded statement and definitions; hand-written definitions still need comparison with the intended classical conjectures. This is a substantial formal development, whose scope and relation to the standard statements should be made clear. [Sernau’s edition](https://github.com/lsernau/abc-lean) · [Rubinstein’s account](https://math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

The public repository pins Lean 4.36.0. Its latest listed commit builds on 4.36.0 but is reported to fail on 4.37.1 and 4.38.0-rc2. This is a toolchain compatibility status, not evidence that the proof is mathematically false ([build status](https://reservoir.lean-lang.org/@lsernau/Arithmetic)).

## Connection to Fermat’s Last Theorem

If true, ABC would imply Fermat’s Last Theorem: there are no positive integer solutions to $x^n+y^n=z^n$ for $n\ge3$. This is a conditional consequence, not a claim that Fermat’s theorem remains unproved; Andrew Wiles and others already proved it. Here is the short implication.

Suppose a pairwise coprime solution $x,y,z$ existed. For every positive integer $k$, $(x^{nk},y^{nk},z^{nk})$ would also be a pairwise coprime positive-integer triple satisfying the same addition equation. Its radical would stay fixed, $\operatorname{rad}(x^{nk}y^{nk}z^{nk})=\operatorname{rad}(xyz)$, while $z^{nk}$ would grow without bound. Thus infinitely many triples would violate the ABC upper bound for any fixed $\varepsilon>0$, a contradiction.

[Archive of Lean statements (Levent Alpöge)](https://alpo.ge/statements_only.tar.gz); [Independent account (Michael O. Rubinstein, University of Waterloo)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

## References

- [A standard formulation of ABC (Jordan S. Ellenberg)](https://arxiv.org/abs/math/9909098)
- [The 2021 PRIMS IUT special issue](https://ems.press/journals/prims/issues/1507)
- [Scholze–Stix report (2018)](https://www.math.uni-bonn.de/people/scholze/WhyABCisStillaConjecture.pdf)
- [Mochizuki’s IUT report (October 2025)](https://www.kurims.kyoto-u.ac.jp/~motizuki/IUT-report-2025-10.pdf)
- [A panoramic overview of IUT (Mochizuki, 2012)](https://www.kurims.kyoto-u.ac.jp/~motizuki/Panoramic%20Overview%20of%20Inter-universal%20Teichmuller%20Theory.pdf)

This is a brief introduction to the conjecture and the public dispute, not a reconstruction or evaluation of the IUT proof.

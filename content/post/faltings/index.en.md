---
title: "Gerd Faltings and the Mordell Conjecture"
description: "An overview of Faltings’s career, his proof of the Mordell conjecture, and his contributions to arithmetic geometry and p-adic Hodge theory."
slug: "faltings"
date: "2026-09-20T20:40:00+09:00"
image: "eyecatch-v2.png"
categories: ["mathematics", "biography"]
tags:
  - "Gerd Faltings"
  - "Number Theory"
  - "Mordell Conjecture"
  - "Fields Medal"
  - "Algebraic Geometry"
  - "p-adic Hodge Theory"
---

## 1. Introduction

Gerd Faltings is a leading mathematician in arithmetic geometry. His 1983 proof of the Mordell conjecture is now known as Faltings’ theorem. This article outlines his career, the main ideas behind that proof, and his work in Arakelov geometry and p-adic Hodge theory.

## 2. Early Life and Career

Faltings was born in 1954 in Gelsenkirchen, Germany. He studied mathematics at the University of Münster from 1972 and, after an interruption for compulsory military service, earned a Ph.D. in commutative algebra in 1978 under Hans-Joachim Nastold. He spent a year as a research fellow at Harvard, returned to Münster, and completed his habilitation in 1981. In 1982 he became a full professor at the University of Wuppertal. See the [official Abel Prize biography](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 3. The Mordell Conjecture

In 1983, Faltings proved the Mordell conjecture: a smooth projective algebraic curve of genus at least 2 over a number field has only finitely many rational points.

The statement of the conjecture is as follows:

> A smooth projective algebraic curve over a number field $K$ with genus $g \ge 2$ has only finitely many rational points over $K$.

The problem became central to arithmetic geometry because it connects the geometry of a curve with the arithmetic of its rational points. It remained open for 61 years, until Faltings proved it in 1983.

Faltings’s proof built on tools of algebraic geometry such as scheme theory and étale cohomology, associated with Grothendieck and others, and also used Arakelov geometry, developed earlier by Suren Arakelov.

Faltings’s 1983 paper proves several finiteness results for abelian varieties, including the Tate homomorphism theorem. The route to the Mordell conjecture uses the Shafarevich finiteness theorem and Parshin’s reduction. [original 1983 paper](https://link.springer.com/article/10.1007/BF01388432)
```mermaid
graph TD
    A["1983 paper"] --> B["Shafarevich finiteness<br/>(abelian varieties)"]
    A --> D["Tate homomorphism<br/>theorem"]
    B --> C["Curve finiteness (Torelli)"]
    C -->|"Parshin reduction"| E["Mordell conjecture"]
    F["Arakelov geometry"] --> B
```

In symbols, if $C$ is a smooth projective curve over a number field $K$ and $g(C) \ge 2$, then $C(K)$ is finite.
$$ |C(K)| < \infty \quad \text{for } g(C) \ge 2 $$

Faltings received the Fields Medal at the 1986 International Congress of Mathematicians in Berkeley.

In 2026, the Norwegian Academy of Science and Letters awarded Faltings the Abel Prize for introducing powerful tools in arithmetic geometry and resolving the long-standing Diophantine conjectures of Mordell and Lang. See the [official Abel Prize announcement](https://abelprize.no/article/2026/gerd-faltings-awarded-2026-abel-prize).

## 4. Arakelov Geometry and Faltings Height

Arakelov geometry, introduced by Suren Arakelov in the 1970s, brings analytic data at infinite places into geometry over the ring of integers of a number field. This makes it possible to use intersection theory for arithmetic objects.

Faltings applied Arakelov geometry to abelian varieties and used the arithmetic invariant now called the Faltings height in finiteness arguments. Related results appear in his [original 1983 paper](https://link.springer.com/article/10.1007/BF01388432).

## 5. Contributions to p-adic Hodge Theory

Building on earlier work by Fontaine and others, Faltings developed comparison results linking p-adic étale cohomology with de Rham cohomology. In his 1988 paper, he used almost mathematics to prove a p-adic comparison theorem for smooth proper varieties.

For a smooth proper variety $X$ over a finite extension $K/\mathbb{Q}_p$, the comparison isomorphism has the form

$$
H^i_{\mathrm{et}}(X_{\overline K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \cong H^i_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.
$$

Here $B_{\mathrm{dR}}$ is a p-adic period ring, and the isomorphism is compatible with the Galois action. See [Faltings’s 1988 paper](https://doi.org/10.1090/S0894-0347-1988-0924705-1) for the theorem and its hypotheses.

This comparison framework and the ideas of almost mathematics influenced later work in arithmetic geometry. Subsequent developments include Scholze’s theory of perfectoid spaces.

## 6. Later Career and Continuing Research

Faltings became a professor at Princeton University in 1985 and returned to Germany in 1994 to join the Max Planck Institute for Mathematics in Bonn. He became a director there in 1995 and, since becoming emeritus director in 2023, has continued his research in arithmetic geometry. See the [official Abel Prize biography](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 7. Conclusion

Faltings proved the Mordell conjecture and contributed to the development of arithmetic geometry and p-adic Hodge theory. His 1983 result is now known as Faltings’ theorem. The 2026 Abel Prize recognized his contributions to arithmetic geometry and his resolution of the Mordell and Lang conjectures.

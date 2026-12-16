---
title: "Fractal Dimension and Hausdorff Measure: Fractional Dimensions Beyond the Wall of Integers and the Science of Self-Similarity"
description: "The Mandelbrot set, the coastline paradox, and the fractional dimensions between 1D and 2D. The order of nature unraveled by geometry and measure theory."
slug: "fractal-dimension-hausdorff-measure"
date: "2026-10-03T05:00:00+09:00"
categories: ["mathematics", "physics"]
tags: ["fractal", "hausdorff-dimension", "mandelbrot", "measure-theory"]
image: "eyecatch.jpg"
---

## Introduction: Rethinking the Concept of Dimension

The space we experience daily is recognized as a 3-dimensional Euclidean space. A line on paper is 1-dimensional, a plane is 2-dimensional, and a solid is 3-dimensional. This has been the firm intuition underlying humanity's spatial awareness for thousands of years since Euclid of ancient Greece. However, when observing the complex shapes of the natural world, this paradigm of "integer dimensions" faces a definitive limitation. Clouds are not spheres, mountains are not cones, and coastlines are not circular arcs. Many of the forms found in nature, such as the branching of trees, networks of blood vessels, and trajectories of lightning, possess a "roughness" that is fundamentally different from the subjects of smooth Euclidean geometry.

"Fractal geometry" was born as a new language to mathematically describe this complexity of the natural world. And supporting its theoretical foundation are the concepts of "Hausdorff measure" and the accompanying "Hausdorff dimension," born from the depths of real analysis and measure theory. In this article, we will thoroughly explain how fractal dimensions are defined, calculated, and applied to the understanding of natural phenomena, from intuitive geometry to rigorous measure theory.

---

## Chapter 1: The Limits of Euclidean Geometry and the "Roughness of Nature"

### Benoit Mandelbrot's Question "How Long Is the Coast of Britain?"

There is a famous question that symbolizes the dawn of fractal geometry. "How Long Is the Coast of Britain?" is the title of a paper published in the scientific journal *Science* by Benoit Mandelbrot in 1967.

At first glance, this question seems like a simple measurement problem. However, a deep paradox lay hidden within it. Suppose we approximate the coastline using a ruler of a certain fixed length (for example, length $\eta = 100 \text{ km}$) to measure it. As we make the length of the ruler smaller ($\eta = 10 \text{ km}, 1 \text{ km}, 1 \text{ m}, \dots$), what will happen to the total measured length? If it were a smooth curve (like a circle or parabola), it would converge to a certain finite value as the ruler gets smaller. This is the classical definition of the length (arc length) of a curve.

For a real coastline, the finest meaningful measurement depends on map resolution and the terrain being described. Shorter rulers can include smaller bays and irregularities, increasing the measured value. The empirical relation is supported only over a finite range of scales.

### The Richardson Effect

This scale dependence is associated with the empirical measurements of meteorologist Lewis Fry Richardson. He measured national borders and coastlines at different scales; Mandelbrot discussed these results in his 1967 paper. Its references cite Richardson's related work in *General Systems Yearbook* 6 (1961).

$$ L(\eta) \propto \eta^{1-D} $$

In this empirical power law, $D$ is an exponent estimated from measurement data. Mandelbrot interpreted it as a fractal dimension over an appropriate scale range; it does not imply that one fixed dimension applies at every scale.

For a smooth-curve model, $D=1$ and the length is scale independent. Based on Richardson's data, Mandelbrot estimated $D \approx 1.25$ for Britain's west coast. Extending the model mathematically to $\eta \to 0$ makes the length diverge when $D>1$, but the empirical law was not measured to that limit. Real coastlines have lower and upper characteristic scales set by terrain and material. When reporting a measurement, specify the scale, map, and coastline definition used.

---

## Chapter 2: Self-Similarity and Similarity Dimension

The word fractal is derived from the Latin "fractus" (broken, fragmented) and was coined by Mandelbrot. One of the most fundamental characteristics of a fractal is "self-similarity." It refers to the property where magnifying the whole reveals the same structure as the whole contained within it.

By utilizing this self-similarity, we can derive an intuitive definition of dimension called "Similarity Dimension."

### Intuitive Derivation of Similarity Dimension $D$

Let's consider the properties of smooth Euclidean figures.
- When a 1-dimensional line segment is reduced to a scale of $1/r$, $r^1$ of those reduced segments are needed to construct the original line segment.
- When a 2-dimensional square is reduced to $1/r$ on each side, $r^2$ small squares are needed to construct the original square.
- When a 3-dimensional cube is reduced to $1/r$ on each side, $r^3$ small cubes are needed to construct the original cube.

In general, when a figure in a $d$-dimensional space is reduced to $1/r$, the number of copies $N$ required to reconstruct the original figure satisfies the relationship:
$$ N = r^d $$
Taking the logarithm of both sides of this equation,
$$ \log N = d \log r $$
Solving for the dimension $d$, it can be defined as follows:

$$ d = \frac{\log N}{\log r} $$

The "Similarity Dimension" extends this definition to self-similar figures that do not have integer dimensions.

$$ D_s = \frac{\log N}{\log(1/r)} $$

For a self-similar set generated by similarity maps, its similarity dimension equals its Hausdorff dimension when the open set condition holds.

Here, $r$ is the reduction ratio ($0 < r < 1$), and $N$ is the number of reduced figures needed to completely cover the original figure. (Note that when $r$ is the reduction ratio, the denominator becomes $\log(1/r)$. In the previous example, $r$ was the magnification factor, so be careful with the definition of the symbols).

### Cantor Set

Introduced by Georg Cantor in 1883, this set is one of the most important counterexamples in measure theory.
The construction method is as follows:
1. Start with the interval $[0, 1]$ (Step 0).
2. Remove the middle 1/3, which is $(1/3, 2/3)$ (Step 1: the intervals are $[0, 1/3] \cup [2/3, 1]$).
3. Remove the middle 1/3 of each remaining interval.
4. Repeat this infinitely.

The set obtained as the limit (Cantor ternary set) possesses self-similarity. The whole is composed of $2$ copies of the whole reduced to $1/3$.
Therefore, the similarity dimension is
$$ D = \frac{\log 2}{\log 3} \approx 0.6309 $$
This is a set larger than 0-dimensional (a point) and smaller than 1-dimensional (a line). Surprisingly, the Lebesgue measure (length) of this set is $0$, yet it contains an uncountably infinite number of points.

### Koch Curve

This is a continuous but nowhere differentiable curve devised by Helge von Koch in 1904.
1. Divide a line segment into three equal parts.
2. Replace the middle segment with two sides of an equilateral triangle having that segment as its base.
3. Repeat this for all line segments.

With one operation, the length of the line segment becomes $4/3$ times longer. Repeated infinitely, the length becomes $(4/3)^\infty \to \infty$ (infinite length). On the other hand, the area enclosed by it (Koch snowflake) is finite. The similarity dimension of this curve, which has zero area and infinite length, is composed of $N = 4$ copies with a reduction ratio of $r = 1/3$, so
$$ D = \frac{\log 4}{\log 3} \approx 1.2618 $$

### Sierpinski Gasket

This is a figure obtained by repeatedly hollowing out a central inverted triangle from an equilateral triangle.
Since it is composed of $N = 3$ copies with a reduction ratio of $r = 1/2$, the similarity dimension is
$$ D = \frac{\log 3}{\log 2} \approx 1.5849 $$
Its area (2-dimensional Lebesgue measure) is 0, but its 1-dimensional length is infinite.

---

## Chapter 3: Rigorous Definitions of Hausdorff Outer Measure and Hausdorff Dimension

Similarity dimension is intuitive and easy to calculate, but it applies only to strictly self-similar figures. Felix Hausdorff established a measure-theoretic framework for more general dimensions in 1918. Mandelbrot did not introduce Hausdorff dimension; his 1967 paper helped popularize fractals and Richardson's scale relation.

In 1918, Felix Hausdorff extended Carathéodory's measure-theoretic method and defined the $d$-dimensional outer measure for any non-negative real number $d$.

### $\delta$-cover

Consider a subset $E$ of $\mathbb{R}^n$. For any $\delta > 0$, a collection of subsets $\{U_i\}_{i=1}^\infty$ of $E$ is called a **$\delta$-cover** of $E$ if it satisfies
$$ E \subset \bigcup_{i=1}^\infty U_i \quad \text{and} \quad \operatorname{diam}(U_i) \leq \delta $$
Here, $\operatorname{diam}(U_i)$ is the diameter (supremum distance) of $U_i$, defined as $\sup_{x,y \in U_i} \|x - y\|$.

### Hausdorff Outer Measure $\mathcal{H}^d(E)$

Fix a non-negative real number $d \geq 0$. For any $\delta$-cover $\{U_i\}$ of $E$, consider the sum of the $d$-th powers of their respective diameters, and take its infimum.

$$ \mathcal{H}_\delta^d(E) = \inf \left\{ \sum_{i=1}^\infty (\operatorname{diam} U_i)^d \mathrel{\Big|} \{U_i\} \text{ is a } \delta\text{-cover of } E \right\} $$

As $\delta$ decreases, the family of admissible covers becomes smaller. Therefore, $\mathcal{H}_\delta^d(E)$ does not decrease, and the limit as $\delta \to 0$ exists (including $\infty$).

$$ \mathcal{H}^d(E) = \lim_{\delta \to 0} \mathcal{H}_\delta^d(E) = \sup_{\delta > 0} \mathcal{H}_\delta^d(E) $$

This $\mathcal{H}^d(E)$ is called the **$d$-dimensional Hausdorff measure**. Every Borel set is Carathéodory-measurable with respect to Hausdorff outer measure. Its restriction to the Borel σ-algebra is therefore a countably additive measure.

For an integer dimension $d = n$, $\mathcal{H}^n(E)$ differs from the usual $n$-dimensional Lebesgue measure only by a constant multiple (it perfectly matches if the normalization constant is adjusted).

### Hausdorff Dimension $\dim_H(E)$ as a Jumping Critical Value

The most important property of the Hausdorff measure is the behavior of $\mathcal{H}^d(E)$ when the value of $d$ is changed.
Suppose that for a certain $d$, $\mathcal{H}^d(E) < \infty$. Then, for any $s > d$,
$$ \sum (\operatorname{diam} U_i)^s = \sum (\operatorname{diam} U_i)^{s-d} (\operatorname{diam} U_i)^d \leq \delta^{s-d} \sum (\operatorname{diam} U_i)^d $$
Taking $\delta \to 0$, we have $\delta^{s-d} \to 0$, so $\mathcal{H}^s(E) = 0$.
Conversely, if $\mathcal{H}^s(E) > 0$, then for any $d < s$, $\mathcal{H}^d(E) = \infty$.

For $d < \dim_H(E)$, $\mathcal{H}^d(E)=\infty$; for $d > \dim_H(E)$, $\mathcal{H}^d(E)=0$. At the critical value $d=\dim_H(E)$, the measure depends on the set and may be zero, finite and positive, or infinite.

$$ \dim_H(E) = \inf \{ d \geq 0 \mid \mathcal{H}^d(E) = 0 \} = \sup \{ d \geq 0 \mid \mathcal{H}^d(E) = \infty \} $$

The overwhelming beauty of this definition is that the dimension is rigorously and uniquely determined for subsets of any metric space, even if the target set $E$ has no self-similarity, or is any pathological set. The Hausdorff dimensions of the Cantor set and the Koch curve correspond exactly to the similarity dimensions mentioned earlier.

---

## Chapter 4: Box-Counting Dimension (Capacity Dimension), Information Dimension, and Packing Dimension

Because the definition involves an infimum over all admissible covers followed by a limit, direct computation for a general set can be difficult. Applied mathematics and physics therefore often use quantities that are easier to estimate from data, such as box-counting dimension.

### Box-counting Dimension (Capacity Dimension)

Partition space into grid boxes of side length $\varepsilon$, and let $N(\varepsilon)$ count the boxes that intersect the set $E$.

Here we use the standard box-counting definition for a bounded set $E$.
The lower and upper box-counting dimensions are defined using the corresponding lower and upper limits:

$$ \underline{\dim}_B(E) = \liminf_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon}, \qquad \overline{\dim}_B(E) = \limsup_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon} $$

When these limits agree, their common value is the box-counting dimension. Otherwise, the lower and upper dimensions must be distinguished.

This definition is extremely practical and forms the basis for algorithms (like the coverage method) used to estimate fractal dimensions in image analysis. However, it also has mathematical flaws. For example, the box-counting dimension of the set of rational numbers $\mathbb{Q} \cap [0,1]$ is $1$, but its Hausdorff dimension is $0$ because it is a countable set. In general, $\dim_H(E) \leq \underline{\dim}_B(E) \leq \overline{\dim}_B(E)$ holds.

### Information Dimension and Generalized Dimensions

When a fractal set has a non-uniform distribution, simply counting the boxes is insufficient. Letting $P_i$ be the measure (probability) contained in each box $i$, the information dimension $D_1$ is defined using the Shannon entropy $I(\varepsilon) = - \sum P_i \log P_i$:

$$ D_1 = \lim_{\varepsilon \to 0} \frac{\sum P_i \log P_i}{\log \varepsilon} $$

The information dimension $D_1$ is defined when this limit exists; otherwise, lower and upper information dimensions are distinguished.

Furthermore, in the "multifractal" theory based on Alfréd Rényi's extended entropy, this develops into the concept of generalized dimensions (Rényi dimensions) $D_q$.

### Packing Dimension

Packing dimension was introduced by Tricot and Taylor in 1982 as a counterpart to Hausdorff dimension. Its formal construction starts with packing sums over disjoint small balls centered in $E$, then obtains packing measure through an outer regularization by covers. “Packing balls into the set” is an intuition for this construction.
For every set, $\dim_H(E) \leq \dim_P(E) \leq \overline{\dim}_B(E)$.

---

## Chapter 5: Complex Dynamics of the Mandelbrot Set and Julia Sets

When talking about fractal geometry, one cannot avoid the world of Complex Dynamics. In particular, the "Mandelbrot set," generated from an extremely simple quadratic map on the complex plane, is considered one of the most complex and beautiful figures in the history of mathematics.

### Complex Quadratic Map $z_{n+1} = z_n^2 + c$

Consider a dynamical system parameterized by a complex number $c \in \mathbb{C}$. Starting from the initial value $z_0 = 0$, the sequence $\{z_n\}$ is generated by the following recurrence relation:

$$ z_{n+1} = z_n^2 + c $$

The set of parameters $c$ for which this sequence does not diverge to infinity as $n \to \infty$ but remains bounded is called the **Mandelbrot set $\mathcal{M}$**.

$$ \mathcal{M} = \left\{ c \in \mathbb{C} \mathrel{\Big|} \sup_{n} |z_n| < \infty, \text{ where } z_0 = 0 \right\} $$

For fixed $c$, the set of initial values with bounded orbits is the filled Julia set $K_c$, and its boundary $J_c=\partial K_c$ is the Julia set. In this quadratic family, $c \in \mathcal{M}$ exactly when $K_c$ is connected. Thus, the Mandelbrot set is the parameter locus for connectedness of the filled Julia sets.

### Shishikura's theorem: the Mandelbrot boundary dimension

The boundary of the Mandelbrot set is intricate. At suitable locations, zooming reveals small copies resembling the set, but the same pattern does not occur at every boundary point or scale; this is not exact self-similarity everywhere.

Mathematically, how great is the "complexity" of this boundary line? In 1998, the Japanese mathematician Mitsuhiro Shishikura proved a monumental theorem in complex dynamics.

**Theorem (Shishikura, 1998)**
The Hausdorff dimension of the boundary of the Mandelbrot set, $\partial \mathcal{M}$, is exactly $2$.
$$ \dim_H(\partial \mathcal{M}) = 2 $$

Shishikura’s theorem says that the Mandelbrot boundary has Hausdorff dimension $2$, the dimension of the plane. This shows its geometric complexity, but it does not mean that the boundary has positive area or fills the plane. Whether its two-dimensional Lebesgue measure (area) is positive remains an open problem.

---

## Chapter 6: Fractals in Physics and the Natural World

Fractal geometry and Hausdorff dimension are used in physics, biology, cosmology, and other fields to describe complex forms and scale dependence. Many natural structures can be approximated by fractal models over certain ranges.

### Turbulence and Fluid Dynamics

Turbulent vortices and energy transfer span multiple scales. The Richardson–Kolmogorov cascade is one model of this behavior. Turbulence is not universally an exact fractal, though some flows and dissipative structures are studied as fractal-like over finite scale ranges. This analysis describes flow structure; it does not by itself solve the Navier–Stokes equations.

### Trajectory of Brownian Motion $D=2$

Brownian motion (the Wiener process) models the irregular motion of particles in a fluid or gas. A standard Brownian sample path is almost surely continuous everywhere and differentiable nowhere.
$$ \dim_H(\text{Brownian path}) = 2 \quad \text{almost surely} $$
A Hausdorff dimension of 2 means that the path reaches the dimension of the surrounding plane. It does not mean that the path has positive area.

At small scales, galaxies cluster into groups and filaments, and their distribution can show scale-dependent, fractal-like behavior. Some galaxy surveys also find a transition toward homogeneity at large scales, around 70–100 $h^{-1}$ Mpc in particular analyses. The transition depends on the sample and method, so it is misleading to describe the entire universe as one fractal with $D \approx 1.2$–$2.0$.

### Optimal Transport Networks of Alveoli and Blood Vessels

Some branching biological structures, such as airways and blood vessels, can be approximated by fractal scaling laws over finite ranges. Self-similarity holds only across limited generations and lengths; organ size and tissue structure set limits.
Branching can support efficient exchange and transport within limited space. A real lung has finite surface area; this does not mean natural selection chose one ideal mathematical fractal or produced infinite area.

## Conclusion: a more careful view of dimension

Real-valued dimensions are useful for describing the geometry of particular sets. Examples such as the Cantor set and Koch curve show how dimension can differ from Euclidean intuition. In natural applications, fractal dimension is a model-based description tied to a measurement range.

Hausdorff dimension quantifies geometric structure and roughness. Applications to coastlines, trees, or turbulence should state what is measured, how it is defined, and at what scale.

## References

- [Benoit B. Mandelbrot, “How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension,” *Science* 156 (1967), 636–638](https://doi.org/10.1126/science.156.3775.636)
- [Mitsuhiro Shishikura, “The Hausdorff Dimension of the Boundary of the Mandelbrot Set and Julia Sets,” *Annals of Mathematics* 147 (1998)](https://arxiv.org/abs/math/9201282)
- [The WiggleZ Dark Energy Survey: the transition to large-scale cosmic homogeneity, *MNRAS* 425 (2012)](https://academic.oup.com/mnras/article/425/1/116/996621)
- [T. R. Nelson, B. J. West, and A. L. Goldberger, “The fractal lung: universal and species-related scaling patterns,” *Experientia* 46, no. 3 (1990), 251–254](https://pubmed.ncbi.nlm.nih.gov/2311717/)
- [Wolfram MathWorld: Coastline Paradox](https://mathworld.wolfram.com/CoastlineParadox.html)
- [Kenneth Falconer, “A Selective Survey of Projections,” section “Packing measure and dimension”](https://people.maths.bris.ac.uk/~matmj/falconer.pdf)
- [John E. Hutchinson, “Fractals and Self-Similarity,” *Indiana University Mathematics Journal* 30 (1981), 713–747](https://doi.org/10.1512/iumj.1981.30.30055)
- [H. G. E. Hentschel and I. Procaccia, “The infinite number of generalized dimensions of fractals and strange attractors,” *Physica D* 8 (1983), 435–444](https://doi.org/10.1016/0167-2789(83)90235-X)

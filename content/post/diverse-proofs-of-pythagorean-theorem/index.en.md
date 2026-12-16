---
title: "Diverse Proofs of the Pythagorean Theorem: From Geometry and Algebra to Einstein"
description: "Discover fascinating proofs of the Pythagorean theorem. Explore the beauty of mathematics from Euclid to Einstein through various perspectives."
slug: "diverse-proofs-of-pythagorean-theorem"
date: "2026-09-20T15:15:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: 
  - "Geometry"
  - "Algebra"
  - "Proof"
  - "History"
  - "Pythagorean Theorem"
---

## Introduction

The Pythagorean theorem relates the side lengths of a right triangle. [Babylonian records](https://plato.stanford.edu/archives/sum2022/entries/pythagoras/) include examples of integer triples now called Pythagorean triples, but we do not know who first formulated or proved the general relationship. Euclid’s *Elements* I.47 is a surviving systematic ancient proof.

This article presents Euclid’s area proof, a similar-triangles proof, James Garfield’s trapezoid proof, and a reconstruction inspired by Einstein’s recollection. The number of known proofs depends on how variants are counted, so “hundreds” is not a definitive total.

```mermaid
graph TD
  A["Right-angled triangle"] -->|"Hypotenuse length c"| B["c^2"]
  A -->|"Base length a"| C["a^2"]
  A -->|"Height length b"| D["b^2"]
  C -->|"Add"| E["a^2 + b^2"]
  D -->|"Add"| E
  E -->|"Equals"| B
```

---

## 1. Geometrical Proof Based on [Euclid](https://kenji.blog/en/p/euclid/)'s "Elements"

The ancient Greek mathematician [Euclid](https://kenji.blog/en/p/euclid/) provided a visual and rigorous proof in his book "Elements" (Book I, Proposition 47), which is sometimes referred to as the **Windmill proof**.

### Proof Idea

Draw three squares, each using one of the sides of the right-angled triangle as a side. The proof uses the congruence of triangles and the equivalence of areas to show that the area of the largest square (the one on the hypotenuse $c$) is equal to the sum of the areas of the other two squares (on sides $a$ and $b$).

1. Draw a line through the right-angle vertex parallel to a side of the square on the hypotenuse. This divides that square into two parallelograms.
2. In Euclid’s proof, congruent triangles are used to show that the small square $a^2$ has the same area as the corresponding parallelogram.
3. Similarly, the medium square $b^2$ has the same area as the other parallelogram.
4. As a result, $a^2 + b^2$ exactly matches the area of the large square $c^2$.

Although this method looks complex due to the numerous auxiliary lines, it is a profoundly beautiful proof completed entirely through pure geometry.

---

## 2. Algebraic Proof Using Similar Triangles

Next, we introduce a proof that utilizes the similarity ratio of triangles. This method requires minimal calculation and features a highly elegant logical progression.

### Proof Steps

In a right-angled triangle $ABC$, draw a perpendicular line $CD$ from the right-angled vertex $C$ to the hypotenuse $AB$. This divides the original large triangle into two smaller right-angled triangles.

```mermaid
graph LR
  T1["Large triangle ABC"] -->|"Similar"| T2["Small triangle ACD"]
  T1 -->|"Similar"| T3["Small triangle CBD"]
```

At this point, all three triangles (the original triangle and the two divided smaller ones) are similar to one another.

- $\triangle ABC \sim \triangle ACD$
- $\triangle ABC \sim \triangle CBD$

Because the ratio of corresponding sides in similar triangles is equal, the following relationships hold:

1. For $\triangle ABC$ and $\triangle ACD$:
   $$ \frac{c}{b} = \frac{b}{AD} \implies b^2 = c \cdot AD $$

2. For $\triangle ABC$ and $\triangle CBD$:
   $$ \frac{c}{a} = \frac{a}{DB} \implies a^2 = c \cdot DB $$

Add these two equations together:

$$ a^2 + b^2 = c \cdot DB + c \cdot AD = c \cdot (DB + AD) $$

Here, since $DB + AD = c$ (the total length of the hypotenuse),

$$ a^2 + b^2 = c \cdot c = c^2 $$

Thus, the theorem is proven. This approach brilliantly demonstrates the fusion of **algebra** and **geometry**.

---

## 3. President James A. Garfield's Proof

James A. Garfield was a politician who later became the 20th president of the United States. In 1876, while he was a congressman, a proof by him using two calculations of a trapezoid’s area was published. The setup and calculations are as follows. See the [Mathematical Association of America’s account](https://old.maa.org/press/periodicals/convergence/mathematical-treasure-james-a-garfields-proof-of-the-pythagorean-theorem).

Garfield arranges two congruent right triangles inside a trapezoid so that they enclose a right isosceles triangle whose legs are the hypotenuses $c$. The parallel sides of the trapezoid have lengths $a$ and $b$, and its height is $a+b$.

Place two congruent right-angled triangles (with side lengths $a, b, c$) in a straight line along a single axis, and connect their vertices to form a trapezoid.

The area of the trapezoid can be calculated in two different ways.

**Method 1: Using the trapezoid formula**
The lengths of the two parallel sides are $a$ and $b$, and the height is $a + b$.
$$ \text{Area} = \frac{1}{2} \cdot (a + b) \cdot (a + b) = \frac{1}{2} (a^2 + 2ab + b^2) $$

**Method 2: As the sum of the areas of three triangles**
Inside the trapezoid, there are the two original right-angled triangles and one isosceles right-angled triangle with two sides of length $c$.
$$ \text{Area} = \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} c^2 \right) = ab + \frac{1}{2} c^2 $$

Since these two areas are equal, we can set up an equation:

$$ \frac{1}{2} (a^2 + 2ab + b^2) = ab + \frac{1}{2} c^2 $$

Multiplying both sides by 2 and expanding yields:

$$ a^2 + 2ab + b^2 = 2ab + c^2 $$

Subtracting $2ab$ from both sides brilliantly derives the **Pythagorean Theorem**:

$$ a^2 + b^2 = c^2 $$

Garfield's proof, created by someone who was both a politician and a mathematical talent, is characterized by its simplicity and extreme ease of understanding.

---

## 4. Einstein's Proof, Reconstructed with Similarity and Area Ratios

### From Similarity to an Area Ratio

In autobiographical notes, Einstein recalled that at about age twelve he independently found a “proof” of the Pythagorean theorem using similar triangles. He did not leave the proof itself in writing. The argument below is a common reconstruction using similarity and area ratios, not a verified copy of Einstein’s original proof. See [this discussion of the reconstruction](https://www.newyorker.com/tech/annals-of-technology/einsteins-first-proof-pythagorean-theorem).

Drop an altitude from the right-angle vertex of a right triangle to its hypotenuse. This divides the original triangle into two smaller right triangles, and all three triangles are similar.

For similar triangles, the ratio of a triangle’s area to the area of the square on its hypotenuse is the same. Call this positive ratio $f$. The areas of the triangles whose hypotenuses are $c$, $a$, and $b$ are then $fc^2$, $fa^2$, and $fb^2$.

The area of the original triangle is the sum of the areas of the two smaller triangles, so

$$
fc^2=fa^2+fb^2
$$

Dividing by $f$ gives

$$
c^2=a^2+b^2
$$

The argument uses the common area ratio for similar triangles and additivity of area; dimensional analysis alone would not establish that ratio.

---

## Conclusion

The Pythagorean theorem can be proved with different ideas, including square areas, similar triangles, and comparing areas in a trapezoid. The Einstein section is a reconstruction inspired by his recollection, not a surviving original proof by him. The number of proofs depends on how variants are counted. Comparing them shows how one relationship can be seen from different mathematical perspectives.

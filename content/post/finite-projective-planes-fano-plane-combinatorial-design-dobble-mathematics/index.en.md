---
title: "How Can You Design a Deck Where Every Pair of Cards Shares Exactly One Symbol? The World of Finite Geometry"
description: "Explore how Dobble’s one-match rule relates to finite projective planes, the Fano plane, finite-field constructions, Euler’s 36 Officers problem, the order-10 nonexistence proof, and the open order-12 question."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "Mathematics"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

If you have ever opened the small circular tin of the worldwide bestselling party game <strong>Dobble</strong> (sold in North America as <strong>Spot It!</strong>), you already know how deceptively simple its premise is. Inside the tin is a deck of circular cards. Printed on the face of every card are <strong>eight distinct icons (symbols)</strong>—a snowman, a key, a pair of sunglasses, an anchor, a heart, a dinosaur, a lightning bolt—drawn at various sizes and orientations. When any two cards from the deck are flipped face-up on the table, players race to spot the matching icon and shout its name first.

The game’s matching rule is that two distinct cards share exactly one symbol. This condition alone does not make a deck a complete finite projective plane. For example, give every card one common symbol plus private symbols unique to that card: the pairwise rule still holds for any number of cards. The projective-plane results in this article require additional completeness and balance conditions, including the dual condition that every pair of symbols occurs on exactly one card.

Locked inside this unassuming toy tin is a striking connection between <strong>finite projective geometry</strong>, <strong>finite fields ($\mathbb{F}_q$)</strong>, and <strong>combinatorial design theory</strong>. Studying complete projective-plane constructions leads to Euler's Problem of the 36 Officers, the Bruck-Ryser-Chowla theorem, the proof that no projective plane of order 10 exists, and the still-open question of whether one exists at order 12.

In this article, we will journey from the parlor puzzle of Dobble to Renaissance perspective painting, build the axiomatic foundations of projective planes, construct Gino Fano's 7-point geometry and the full 57-card Dobble deck using linear algebra over finite fields, and explore which complete finite projective-plane orders are ruled out by number theory and coding theory.

---

## Chapter 1: Three Mathematical Mysteries Inside the Dobble Tin

Let us begin by inspecting a commercial Dobble deck with the eyes of a mathematician. When you count the cards in a standard retail tin, you find <strong>55 circular cards</strong>, each displaying <strong>8 distinct symbols</strong>.

Suppose you were hired as a game designer and asked to construct a deck in which each card has $8$ symbols and every pair shares exactly one. A complete 57-card construction satisfying this rule does exist, as shown later. But trial and error offers no systematic way to discover or verify it: each new card must satisfy the matching constraint against every card already chosen.

For the complete projective plane of order $7$ discussed here, the symbol set has $57$ elements. The matching rule alone does not impose this palette size. The total number of possible 8-symbol cards you could form from $57$ symbols is given by the binomial coefficient:

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1,652,411,475$$

The candidate pool contains over <strong>1.65 billion possible cards</strong>. Selecting a mutually compatible family from it is a combinatorial search; an algebraic construction gives the complete structure directly.

This confronts us with <strong>three fundamental mysteries</strong>:

1. <strong>Mystery 1 (A Complete Plane and the 55-Card Retail Deck)</strong>: A projective plane of order 7 has 57 lines/cards and 57 points/symbols. This is not an upper bound on every collection satisfying the matching rule. Why the retail deck has 55 cards is not established here; the publisher’s reason should not be guessed without a source.
2. <strong>Mystery 2 (The Algebraic Blueprint)</strong>: How can we write down all $57$ cards and their $8$ symbols each in a single stroke—with zero trial and error—using algebra?
3. <strong>Mystery 3 (Orders Without a Projective Plane)</strong>: In a projective plane of order $n$, each line contains $k=n+1$ points and the plane has $N=n^2+n+1$ points and lines. Such complete planes do not exist for orders 6 and 10. This does not rule out arbitrary partial or unbalanced decks that only obey the pairwise matching rule.

The key that unlocks all three mysteries is a geometric revolution that began during the Italian Renaissance: <strong>Projective Geometry</strong>.

---

## Chapter 2: From Euclidean Geometry to Projective Geometry — Points at Infinity and Duality

### 2.1 Eliminating the "Parallel Exception"

In the classical Euclidean plane geometry ($\mathbb{R}^2$) taught in school, points and lines obey two foundational incidence rules:

- <strong>Rule A</strong>: Any two distinct points lie on a <strong>unique</strong> line.
- <strong>Rule B'</strong>: Any two distinct lines intersect at a <strong>unique</strong> point—<em>unless the two lines are parallel, in which case they never intersect at all</em>.

To a geometer, that trailing caveat—"unless they are parallel"—is an annoying blemish that ruins the symmetry between points and lines. If only parallel lines also intersected at a unique point, Rule A and Rule B' would be mirror images of each other!

The inspiration for healing this asymmetry came not from pure algebra, but from 15th-century Renaissance masters of <strong>linear perspective</strong> such as Filippo Brunelleschi, Leon Battista Alberti, and Albrecht Dürer. When an artist paints a straight railroad track or a colonnade receding into the distance, the two parallel rails do not remain separated on the canvas; they converge and meet at a single <strong>vanishing point</strong> on the horizon line.

In 1639, the French architect and mathematician <strong>Girard Desargues (1591–1661)</strong>—followed in 1822 by <strong>Jean-Victor Poncelet (1788–1867)</strong>, who developed his ideas while imprisoned in Russia after Napoleon's retreat from Moscow—turned the artist's horizon into rigorous mathematics. We can surgically "complete" the ordinary affine plane $\mathbb{A}^2$ into a <strong>Projective Plane</strong> in three steps:

1. <strong>Parallel Pencils and Points at Infinity</strong>: Group all lines in the ordinary plane into families of mutually parallel lines (called <em>parallel pencils</em>), indexed by their slope $m$ (with $m = \infty$ for vertical lines). For each slope $m$, create one new ideal point $P_\infty(m)$, called a <strong>Point at Infinity</strong>, and declare that every line of slope $m$ passes through $P_\infty(m)$.
2. <strong>Distinct Slopes</strong>: Two lines with different slopes $m_1 \neq m_2$ already intersect at a unique ordinary point in the plane, and since their slopes differ, they do not share a point at infinity.
3. <strong>The Line at Infinity</strong>: Collect all the newly created points at infinity $\{P_\infty(m)\}$ and declare that they all lie on a single new line $\ell_\infty$, called the <strong>Line at Infinity</strong> (the mathematical horizon).

Look at what this surgery achieves. Two parallel lines of slope $m$ now intersect at the unique point $P_\infty(m)$. An ordinary line of slope $m$ and the horizon line $\ell_\infty$ also intersect at the unique point $P_\infty(m)$. <strong>In the resulting projective plane, parallel lines no longer exist—every pair of distinct lines intersects at one and only one point, without exception!</strong>

### 2.2 The Three Axioms of a Projective Plane and the Principle of Duality

Abstracting away coordinates and distances, we define an incidence structure $(\mathcal{P}, \mathcal{L}, \mathcal{I})$ consisting of a set of <strong>points</strong> $\mathcal{P}$, a set of <strong>lines</strong> $\mathcal{L}$, and an incidence relation $\mathcal{I} \subset \mathcal{P} \times \mathcal{L}$ ("point $P$ lies on line $\ell$", or "line $\ell$ passes through point $P$"). The triple $(\mathcal{P}, \mathcal{L}, \mathcal{I})$ is called a <strong>Projective Plane</strong> if it satisfies three axioms:

- <strong>Axiom P1 (Unique Line Through Two Points)</strong>: For any two distinct points $P, Q \in \mathcal{P}$ ($P \neq Q$), there exists a <strong>unique line</strong> $\ell \in \mathcal{L}$ incident with both $P$ and $Q$.
- <strong>Axiom P2 (Unique Intersection of Two Lines)</strong>: For any two distinct lines $\ell_1, \ell_2 \in \mathcal{L}$ ($\ell_1 \neq \ell_2$), there exists a <strong>unique point</strong> $P \in \mathcal{P}$ incident with both $\ell_1$ and $\ell_2$.
- <strong>Axiom P3 (Non-Degeneracy / Four-Point Axiom)</strong>: There exist at least <strong>four points in general position</strong>—that is, four points in $\mathcal{P}$ such that no three of them lie on the same line.

(Axiom P3 rules out trivial "degenerate" geometries, such as all points lying on a single line, or a "near-pencil" where $N-1$ points lie on one line and all other lines fan out from a single external point.)

Notice the breathtaking symmetry between Axiom P1 and Axiom P2: if you swap the words <strong>"Point"</strong> and <strong>"Line"</strong> (and swap "lies on" $\leftrightarrow$ "passes through", "collinear" $\leftrightarrow$ "concurrent") in any theorem proved from Axioms P1–P3, the resulting statement is automatically another valid theorem! This metamathematical superpower is called the <strong>Principle of Duality</strong>.

Now let us open a translation dictionary between Projective Geometry and the game of Dobble:

| Projective Geometry Concept | Interpretation A (Standard Dictionary) | Interpretation B (Dual Dictionary) |
| :--- | :--- | :--- |
| <strong>Point $P \in \mathcal{P}$</strong> | <strong>A Symbol (Icon)</strong> | <strong>A Card</strong> |
| <strong>Line $\ell \in \mathcal{L}$</strong> | <strong>A Card (a subset of symbols)</strong> | <strong>A Symbol (the set of cards it appears on)</strong> |
| <strong>Incidence $(P, \ell) \in \mathcal{I}$</strong> | Symbol $P$ is printed on Card $\ell$ | Card $P$ displays Symbol $\ell$ |
| <strong>Meaning of Axiom P2</strong> | <strong>Any two distinct cards share a unique symbol in common</strong> | Any two distinct symbols appear together on a unique card |
| <strong>Meaning of Axiom P1</strong> | Any two distinct symbols appear together on a unique card | <strong>Any two distinct cards share a unique symbol in common</strong> |

This correspondence is a useful way to understand the game, but the pairwise card-intersection rule alone does not imply the dual point-pair condition or equal incidence counts. A complete projective plane requires those additional properties too.

```mermaid
flowchart TD
    subgraph Affine["1. Classical Euclidean / Affine Plane"]
        A1["Any 2 distinct points determine 1 unique line"]
        A2["Parallel lines never intersect (Asymmetric Exception)"]
    end

    subgraph Completion["2. Projective Completion (Desargues 1639 & Poncelet 1822)"]
        B1["Add a Point at Infinity P_inf(m) for each parallel pencil of slope m"]
        B2["Join all Points at Infinity into a single Line at Infinity l_inf"]
    end

    subgraph Projective["3. Axioms of a Projective Plane (P, L, I)"]
        C1["Axiom P1: Any 2 distinct points lie on 1 unique line"]
        C2["Axiom P2: Any 2 distinct lines intersect at 1 unique point"]
        C3["Axiom P3: There exist 4 points with no 3 collinear"]
    end

    subgraph Dobble["4. Dual Translation to Dobble (Spot It!)"]
        D1["Point P  <--->  Symbol (Icon)"]
        D2["Line l  <--->  Card (Set of Symbols)"]
        D3["Every pair of cards intersects at a unique shared symbol!"]
    end

    Affine --> Completion
    Completion --> Projective
    Projective --> Dobble
```

---

## Chapter 3: The Counting Theorem for Order $n$ and Gino Fano's 7-Point Plane $PG(2, 2)$

### 3.1 Deriving the Exact Formula $N = n^2 + n + 1$

In the real projective plane $\mathbb{RP}^2$, there are infinitely many points and lines. What happens when the set of points $\mathcal{P}$ and the set of lines $\mathcal{L}$ are <strong>finite</strong>? Remarkably, Axioms P1–P3 force the entire geometry to be rigidly uniform.

> <strong>Theorem 3.1 (Counting Theorem for Finite Projective Planes)</strong>:
> For any finite projective plane $(\mathcal{P}, \mathcal{L}, \mathcal{I})$, there exists an integer $n \ge 2$, called the <strong>order</strong> of the projective plane, such that:
> 1. Every line $\ell \in \mathcal{L}$ contains exactly <strong>$k = n + 1$ points</strong> (every card has $n+1$ symbols).
> 2. Every point $P \in \mathcal{P}$ lies on exactly <strong>$r = n + 1$ lines</strong> (every symbol appears on $n+1$ cards).
> 3. The total number of points in $\mathcal{P}$ is <strong>$N = n^2 + n + 1$</strong>.
> 4. The total number of lines in $\mathcal{L}$ is also <strong>$N = n^2 + n + 1$</strong>.

Let us prove this theorem from scratch using nothing more than elementary bijections and counting.

<strong>Proof — Step 1 (Every line contains the same number of points $k = n + 1$):</strong>
Let $\ell_1, \ell_2 \in \mathcal{L}$ be any two distinct lines. Using Axiom P3 (four points with no three collinear), one readily verifies that there exists a point $O \in \mathcal{P}$ that lies on neither $\ell_1$ nor $\ell_2$.
Think of $O$ as a center of perspective projection. For every point $X \in \ell_1$, Axiom P1 guarantees a unique line $OX$ connecting $O$ and $X$. By Axiom P2, this line $OX$ must intersect the second line $\ell_2$ at a unique point $Y \in \ell_2$.
Conversely, for any point $Y \in \ell_2$, the unique line $OY$ intersects $\ell_1$ at a unique point $X \in \ell_1$. Thus the map $X \mapsto Y$ via lines through $O$ is a <strong>bijection (one-to-one correspondence)</strong> between the points of $\ell_1$ and the points of $\ell_2$!
Consequently, every line in $\mathcal{L}$ contains the exact same number of points, which we denote by $k = n + 1$ (with $n \ge 2$ forced by Axiom P3). By the Principle of Duality, every point lies on the exact same number of lines, and applying the same projection argument between the points of a line $\ell$ and the pencil of lines through $O$ shows that $r = k = n + 1$.

<strong>Proof — Step 2 (Counting all points in the plane: $|\mathcal{P}| = n^2 + n + 1$):</strong>
Fix a single reference point $P_0 \in \mathcal{P}$. We can partition all points of $\mathcal{P}$ as follows:
1. First, we have the reference point $P_0$ itself (<strong>$1$ point</strong>).
2. Consider any other point $Q \in \mathcal{P} \setminus \{P_0\}$. By Axiom P1, there is a <strong>unique</strong> line passing through both $P_0$ and $Q$. Thus, every point $Q \neq P_0$ lies on one and only one of the lines passing through $P_0$ (if $Q$ lay on two such lines, those two lines would share two points $P_0$ and $Q$, violating Axiom P2).
3. By Step 1, there are exactly <strong>$n + 1$ lines</strong> radiating out from $P_0$.
4. Each of those $n + 1$ lines contains $n + 1$ points in total; one of them is $P_0$ itself, leaving <strong>$n$ points other than $P_0$</strong> on each line.

Since those $n + 1$ sets of $n$ points are pairwise disjoint and exhaust $\mathcal{P} \setminus \{P_0\}$, we obtain:

$$|\mathcal{P}| = \underbrace{1}_{\text{Point } P_0} + \underbrace{(n + 1)}_{\text{Lines through } P_0} \times \underbrace{n}_{\text{Other points per line}} = n^2 + n + 1$$

By the Principle of Duality, swapping points and lines immediately gives the total number of lines (cards):

$$|\mathcal{L}| = |\mathcal{P}| = N = n^2 + n + 1 \quad \blacksquare$$

Look how effortlessly this solves Mystery 1 for Dobble! In a standard Dobble deck, every card displays $k = 8$ symbols. Therefore, the order of the underlying projective plane is

$$n = k - 1 = 8 - 1 = 7$$

and the number of cards and symbols in this complete projective-plane construction

$$N = 7^2 + 7 + 1 = 49 + 7 + 1 = 57 \text{ cards (and } 57 \text{ symbols)}$$

### 3.2 The Smallest Finite Geometry: Gino Fano's 7-Point Plane $PG(2, 2)$ ($n = 2$)

Before building the 57-card Dobble deck ($n = 7$), let us examine the smallest possible finite projective plane allowed by Axiom P3: the case of order <strong>$n = 2$</strong>, discovered in 1892 by the Italian geometer <strong>Gino Fano (1871–1952)</strong> and universally known as the <strong>Fano Plane $PG(2, 2)$</strong>.

Plugging $n = 2$ into Theorem 3.1 gives:
- Number of symbols per card: $k = n + 1 = 3$ symbols
- Number of cards each symbol appears on: $r = n + 1 = 3$ cards
- Total number of symbols $=$ Total number of cards: $N = 2^2 + 2 + 1 = 7$

Let us construct this "7-card Mini-Dobble" using two complementary algebraic methods.

#### Method A: Non-Zero 3-Bit Binary Vectors in $\mathbb{F}_2^3 \setminus \{\mathbf{0}\}$
Work over the binary field $\mathbb{F}_2 = \{0, 1\}$, where addition is modulo $2$ (bitwise XOR $\oplus$, so $1 \oplus 1 = 0$). There are $2^3 = 8$ three-bit vectors $(x, y, z) \in \mathbb{F}_2^3$. Discarding the zero vector $(0,0,0)$ leaves exactly $2^3 - 1 = 7$ non-zero vectors, which serve as our $7$ points (symbols):

$$\begin{aligned}
P_1 &= (0,0,1), & P_2 &= (0,1,0), & P_3 &= (0,1,1), & P_4 &= (1,0,0), \\
P_5 &= (1,0,1), & P_6 &= (1,1,0), & P_7 &= (1,1,1)
\end{aligned}$$

We define three distinct points $\{u, v, w\}$ to form a <strong>line (card)</strong> if and only if their bitwise XOR sum is zero:

$$u \oplus v \oplus w = (0, 0, 0) \iff w = u \oplus v$$

Because any two distinct non-zero vectors $u \neq v$ determine a unique third non-zero vector $w = u \oplus v$, every pair of symbols lies on a unique 3-symbol card!

#### Method B: The Cyclic Difference Set $\{1, 2, 4\} \pmod 7$
Even simpler: label the $7$ symbols with the residues $\{0, 1, 2, 3, 4, 5, 6\} \pmod 7$. Choose our first card $\ell_0$ to be the powers of two modulo $7$:

$$\ell_0 = \{1, 2, 4\} \pmod 7$$

Why $\{1, 2, 4\}$? Look at all $3 \times 2 = 6$ ordered differences $x - y \pmod 7$ between distinct elements of $\ell_0$:

$$\begin{aligned}
2 - 1 &\equiv 1 \pmod 7, & 1 - 2 &\equiv 6 \pmod 7, \\
4 - 2 &\equiv 2 \pmod 7, & 2 - 4 &\equiv 5 \pmod 7, \\
4 - 1 &\equiv 3 \pmod 7, & 1 - 4 &\equiv 4 \pmod 7
\end{aligned}$$

Every non-zero residue $\{1, 2, 3, 4, 5, 6\} \pmod 7$ appears as a difference <strong>once and only once</strong>! In combinatorics, such a subset is called a <strong>$(7, 3, 1)$ Cyclic Perfect Difference Set</strong>. Because every shift difference occurs uniquely, we can generate all $7$ cards simply by adding $+i \pmod 7$ ($i = 0, 1, \dots, 6$) to $\{1, 2, 4\}$:

| Card Label | Cyclic Shift $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | The 3 Symbols on the Card | Geometric Role in the Standard Fano Diagram |
| :---: | :---: | :---: | :--- |
| <strong>Card $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | Outer side 1 of the equilateral triangle |
| <strong>Card $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | Outer side 2 of the equilateral triangle |
| <strong>Card $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | Outer side 3 of the equilateral triangle |
| <strong>Card $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | Median 1 (vertex to opposite midpoint) |
| <strong>Card $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | Median 2 (vertex to opposite midpoint) |
| <strong>Card $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | Median 3 (vertex to opposite midpoint) |
| <strong>Card $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>The inscribed circle through the 3 midpoints!</strong> |

Pick any two rows in this table—say $\ell_1 = \{2, 3, 5\}$ and $\ell_5 = \{6, 0, 2\}$—and you will see they share the single symbol $2$. In the famous visual diagram of the Fano plane, six of the lines can be drawn as straight Euclidean segments (three sides and three medians of a triangle), while the seventh line $\{0, 1, 3\}$ must be drawn as an <strong>inscribed circle</strong> passing through the three midpoints, vividly illustrating that a "line" in incidence geometry is defined purely by set membership, not by Euclidean straightness.

---

## Chapter 4: Homogeneous Coordinates over Galois Fields $\mathbb{F}_q$ and the Full Anatomy of Dobble ($n = 7$)

### 4.1 Galois Fields $\mathbb{F}_q$ and the Prime Power Law

How do we generalize the coordinate construction of the Fano plane to higher orders $n = q$? To do linear algebra—solving linear equations $ax + by + cz = 0$ and normalizing slopes—we need our coordinates $(x, y, z)$ to belong to a finite number system where addition, subtraction, multiplication, and <strong>division by any non-zero element</strong> obey all the usual laws of arithmetic. Such a structure is called a <strong>Finite Field</strong> or <strong>Galois Field $\mathbb{F}_q$ (also written $GF(q)$)</strong>, named after the brilliant French mathematician <strong>Évariste Galois (1811–1832)</strong>.

A cornerstone theorem of abstract algebra completely classifies all finite fields:

> <strong>Theorem 4.1 (Classification of Finite Fields / Galois Fields)</strong>:
> A finite field $\mathbb{F}_q$ with $q$ elements exists <strong>if and only if $q$ is a prime power</strong>:
> $$q = p^r \quad (\text{where } p \text{ is a prime number and } r \in \{1, 2, 3, \dots\})$$
> Moreover, for any prime power $q = p^r$, the field $\mathbb{F}_q$ is unique up to isomorphism.

Two algebraic subtleties deserve special emphasis:

1. <strong>When $q = p$ is a prime number itself ($r = 1$)</strong>:
   For $q \in \{2, 3, 5, 7, 11, 13, \dots\}$, the Galois field $\mathbb{F}_p$ is simply modular arithmetic <strong>$\mathbb{Z}/p\mathbb{Z}$ (integers modulo $p$)</strong>. Because $p$ is prime, Bézout's identity ($ax + py = 1$) guarantees that every non-zero residue $a \in \{1, \dots, p-1\}$ has a unique multiplicative inverse $a^{-1} \pmod p$.
2. <strong>When $q = p^r$ is a composite prime power ($r \ge 2$)</strong>:
   For $q \in \{4 = 2^2, \, 8 = 2^3, \, 9 = 3^2, \, 16 = 2^4, \, 25 = 5^2, \, 27 = 3^3, \dots\}$, the field $\mathbb{F}_q$ is <strong>NOT</strong> the ring of integers modulo $q$ ($\mathbb{Z}/q\mathbb{Z}$)! Indeed, in $\mathbb{Z}/4\mathbb{Z}$, $2 \times 2 \equiv 0 \pmod 4$, so $2$ is a zero divisor and has no multiplicative inverse. Instead, $\mathbb{F}_{p^r}$ is constructed as the quotient ring of polynomials $\mathbb{F}_p[x] / (f(x))$, where $f(x)$ is an irreducible polynomial of degree $r$ over $\mathbb{F}_p$. For example, $\mathbb{F}_4 = \{0, 1, \alpha, \alpha+1\}$ is built using the rule $\alpha^2 + \alpha + 1 = 0$ over $\mathbb{F}_2$.
3. <strong>When $q$ is NOT a prime power ($q \in \{6, 10, 12, 14, 15, 18, 20, \dots\}$)</strong>:
   If $q$ is divisible by two or more distinct primes, <strong>no finite field of size $q$ can ever exist</strong>, because the characteristic of any field must be a single prime $p$, forcing its size to be a power of $p$.

### 4.2 Constructing $PG(2, q)$ via Homogeneous Coordinates $[x : y : z]$

Given any Galois field $\mathbb{F}_q$ ($q = p^r$), we construct the <strong>Desarguesian Finite Projective Plane $PG(2, q)$</strong> of order $q$ using 3-dimensional linear algebra over $\mathbb{F}_q$:

1. Start with the 3-dimensional vector space $V = \mathbb{F}_q^3$, which contains $q^3$ vectors $(x, y, z)$. Remove the origin $\mathbf{0} = (0, 0, 0)$ to obtain $q^3 - 1$ non-zero vectors.
2. Define two non-zero vectors to be equivalent if one is a non-zero scalar multiple of the other:
   $$(x, y, z) \sim (\lambda x, \lambda y, \lambda z) \quad \text{for any } \lambda \in \mathbb{F}_q^\times = \mathbb{F}_q \setminus \{0\}$$
   Each equivalence class is a 1-dimensional subspace (a line through the origin in $\mathbb{F}_q^3$) and is written in <strong>homogeneous coordinates</strong> as <strong>$[x : y : z]$</strong>.
3. <strong>Points of $PG(2, q)$</strong>: Each equivalence class $[x : y : z]$ is a projective point. Since $\mathbb{F}_q^\times$ has $q - 1$ non-zero scalars, each class bundles together $q - 1$ non-zero vectors, yielding:
   $$|\mathcal{P}| = \frac{q^3 - 1}{q - 1} = q^2 + q + 1 \text{ points}$$
4. <strong>Lines of $PG(2, q)$</strong>: Each dual homogeneous triple $[a : b : c]$ defines a projective line $\ell_{[a:b:c]}$ consisting of all points $[x : y : z]$ satisfying the homogeneous linear equation:
   $$a x + b y + c z = 0 \quad (\text{in } \mathbb{F}_q)$$
   Geometrically, $\ell_{[a:b:c]}$ is a 2-dimensional subspace (a plane through the origin) in $\mathbb{F}_q^3$, which contains $\frac{q^2 - 1}{q - 1} = q + 1$ projective points.

Why do Axioms P1 and P2 hold automatically? By Grassmann's dimension formula in $\mathbb{F}_q^3$, any two distinct 1-dimensional subspaces span a unique 2-dimensional subspace ($\dim(U_1 + U_2) = 1 + 1 - 0 = 2$, proving Axiom P1), and any two distinct 2-dimensional subspaces $W_1, W_2$ intersect in a unique 1-dimensional subspace:

$$\dim(W_1 \cap W_2) = \dim W_1 + \dim W_2 - \dim(W_1 + W_2) = 2 + 2 - 3 = 1$$

proving Axiom P2!

### 4.3 Explicit Recipe for the 57-Card Dobble Deck ($q = 7$)

Let us apply this machinery to $q = 7$, where $\mathbb{F}_7 = \mathbb{Z}/7\mathbb{Z} = \{0, 1, 2, 3, 4, 5, 6\}$ with all arithmetic performed modulo $7$. This gives the complete 57-symbol, 57-card Dobble deck!

#### Partitioning the 57 Symbols (Points $[x : y : z]$)
Depending on whether the third coordinate $z$ is non-zero or zero, the $57$ points split cleanly into two groups:

1. <strong>49 Affine Grid Points ($z \neq 0$)</strong>:
   When $z \neq 0$, we divide by $z \pmod 7$ to normalize the third coordinate to $1$, obtaining points of the form <strong>$P_{x, y} = [x : y : 1]$</strong> for $(x, y) \in \{0, 1, 2, 3, 4, 5, 6\}^2$ ($7 \times 7 = 49$ symbols).
2. <strong>8 Points at Infinity ($z = 0$)</strong>:
   When $z = 0$, the point has the form $[x : y : 0]$.
   - If $x \neq 0$, normalize $x$ to $1$ to get <strong>$I_m = [1 : m : 0]$</strong> for each of the $7$ slopes $m \in \{0, 1, 2, 3, 4, 5, 6\}$.
   - If $x = 0$, normalize $y$ to $1$ to get <strong>$I_\infty = [0 : 1 : 0]$</strong> (representing vertical slope $\infty$).

Total symbols: $49 + 7 + 1 = 57$ symbols!

#### Partitioning the 57 Cards (Lines $\ell$)
Correspondingly, the $57$ cards of $8$ symbols each decompose into three explicit families:

- <strong>Family 1: 49 Sloped & Horizontal Affine Line Cards ($L_{m, b}$)</strong>
  For each slope $m \in \{0, 1, 2, 3, 4, 5, 6\}$ and each $y$-intercept $b \in \{0, 1, 2, 3, 4, 5, 6\}$ ($7 \times 7 = 49$ cards), form the card:
  $$L_{m, b} = \bigl\{ P_{x, (mx + b \bmod 7)} \;\big|\; x \in \{0, 1, 2, 3, 4, 5, 6\} \bigr\} \cup \{ I_m \}$$
  That is, take the $7$ grid points on the line $y \equiv mx + b \pmod 7$, and adjoin the slope's Point at Infinity $I_m$ as the $8$-th symbol!

- <strong>Family 2: 7 Vertical Affine Line Cards ($V_c$)</strong>
  For each $x$-intercept $c \in \{0, 1, 2, 3, 4, 5, 6\}$ ($7$ cards), form the vertical line $x \equiv c \pmod 7$:
  $$V_c = \bigl\{ P_{c, y} \;\big|\; y \in \{0, 1, 2, 3, 4, 5, 6\} \bigr\} \cup \{ I_\infty \}$$
  Take the $7$ grid points in column $c$, and adjoin the vertical Point at Infinity $I_\infty$ as the $8$-th symbol.

- <strong>Family 3: 1 Line at Infinity Card ($L_\infty$)</strong>
  Finally, form the single horizon card ($z = 0$) containing all $8$ Points at Infinity:
  $$L_\infty = \{ I_0, I_1, I_2, I_3, I_4, I_5, I_6, I_\infty \}$$

Total cards: $49 + 7 + 1 = 57$ cards!

Alternatively, by <strong>James Singer's 1938 Theorem</strong>, every Desarguesian plane $PG(2, q)$ admits a cyclic difference set! If you number the $57$ symbols $0, 1, \dots, 56 \pmod{57}$ and define Card $0$ as the 8-element difference set:

$$D = \{0, 1, 3, 13, 32, 36, 43, 52\} \pmod{57}$$

then simply shifting $D + i \pmod{57}$ for $i = 0, 1, \dots, 56$ generates all $57$ Dobble cards in a single line of code! (Every non-zero residue $1, \dots, 56 \pmod{57}$ appears once among the $8 \times 7 = 56$ pairwise differences of $D$.)

### 4.4 Why Does the Commercial Dobble Tin Have 55 Cards Instead of 57?

The order-7 plane gives a complete 57-card construction, while the retail tin contains 55 cards. The publisher’s reason for choosing 55, and whether the retail deck is obtained by deleting two particular lines from this construction, should not be asserted without manufacturing or publisher documentation.

Mathematically, removing any two lines from a projective plane of order 7 preserves the property that every remaining pair of cards shares exactly one symbol. It removes some symbol pairs from the deck and may change how often symbols occur. This observation does not establish that the commercial deck was made by deleting those two cards.

---

## Chapter 5: Combinatorial Designs, Euler's 36 Officers, Bruck-Ryser-Chowla, and the Frontiers of $n = 10$ and $n = 12$

We now ask whether complete finite projective planes exist at particular orders. This is different from asking whether any deck can satisfy the pairwise matching rule.

### 5.1 Balanced Incomplete Block Designs (BIBD) and Fisher's Inequality

In the 1930s, the British statistician and geneticist <strong>Ronald A. Fisher (1890–1962)</strong> and Frank Yates developed the mathematical theory of <strong>Experimental Design</strong> to test agricultural crop varieties across soil blocks without bias.

A <strong>$(v, b, r, k, \lambda)$-Balanced Incomplete Block Design (BIBD)</strong> consists of $v$ points (varieties/symbols) and $b$ blocks (cards) such that:
- Every block contains exactly $k$ points.
- Every point belongs to exactly $r$ blocks.
- Every pair of distinct points belongs together to exactly $\lambda$ blocks.

Double-counting incidences yields the two fundamental parameter identities:

$$v r = b k, \qquad r(k - 1) = \lambda (v - 1)$$

Let $M \in \{0, 1\}^{v \times b}$ be the $v \times b$ <strong>incidence matrix</strong> ($m_{ij} = 1$ if point $i$ lies in block $j$, and $0$ otherwise). Multiplying $M$ by its transpose $M^\top$ gives a $v \times v$ matrix whose diagonal entries equal $r$ and whose off-diagonal entries equal $\lambda$:

$$M M^\top = (r - \lambda) I_v + \lambda J_v$$

where $I_v$ is the $v \times v$ identity matrix and $J_v$ is the all-ones matrix. Subtracting the first row from all other rows and adding all columns to the first column readily yields its determinant:

$$\det(M M^\top) = (r - \lambda)^{v - 1} \bigl(r + \lambda (v - 1)\bigr) = (r - \lambda)^{v - 1} r k$$

For any non-trivial design ($k < v$), we have $r > \lambda$, so $\det(M M^\top) > 0$. This means the $v \times v$ matrix $M M^\top$ has full rank $v$. Since $\operatorname{rank}(M M^\top) \le \operatorname{rank}(M) \le \min(v, b)$, we immediately deduce:

> <strong>Theorem 5.1 (Fisher's Inequality, 1940)</strong>:
> In any $(v, b, r, k, \lambda)$-BIBD with $k < v$, the number of blocks (cards) is at least the number of points (symbols):
> $$b \ge v$$

A BIBD achieving the extremal equality $b = v$ (and hence $r = k$) is called a <strong>Symmetric $(v, k, \lambda)$-BIBD</strong>. When $\lambda = 1$ and $k = n + 1$, we get $v = b = n^2 + n + 1$: <strong>a finite projective plane of order $n$ is equivalent to a Symmetric $(n^2+n+1, n+1, 1)$-BIBD, and also a Steiner System $S(2, n+1, n^2+n+1)$!</strong>

### 5.2 Mutually Orthogonal Latin Squares (MOLS) and Euler's 36 Officers Problem ($n = 6$)

The smallest integer $n \ge 2$ that is not a prime power is <strong>$n = 6$</strong> ($k = 7$ symbols per card, $N = 6^2 + 6 + 1 = 43$ cards). Even though no Galois field $\mathbb{F}_6$ exists, could we still arrange $43$ symbols onto $43$ cards of size $7$ by some clever non-algebraic combinatorial construction?

This question connects directly to the famous <strong>Thirty-Six Officers Problem</strong> posed by <strong>Leonhard Euler in 1782</strong>:
*Can $36$ officers, drawn from $6$ different regiments and holding $6$ different ranks (one officer of each rank per regiment), be arranged in a $6 \times 6$ square formation so that every row and every column contains one officer of each regiment and one officer of each rank?*

A $n \times n$ grid filled with $n$ symbols such that each symbol appears once in every row and once in every column is a <strong>Latin Square of order $n$</strong>. Two Latin squares $L^{(1)}, L^{(2)}$ are <strong>orthogonal</strong> if, when superimposed, every ordered pair of symbols $(a, b) \in \{1, \dots, n\}^2$ occurs exactly once among the $n^2$ cells. A family of Latin squares that are pairwise orthogonal is called a set of <strong>Mutually Orthogonal Latin Squares (MOLS)</strong>.

In 1938, <strong>Raj Chandra Bose (1901–1987)</strong> proved a fundamental equivalence linking projective geometry and Latin squares:

> <strong>Theorem 5.2 (Bose's Equivalence Theorem for Projective Planes and MOLS, 1938)</strong>:
> Deleting one line ($\ell_\infty$) and its $n + 1$ points from a projective plane of order $n$ leaves an <strong>Affine Plane of order $n$</strong> consisting of $n^2$ points and $n + 1$ parallel classes of $n$ lines each. Using the first two parallel classes to define the row and column coordinates of an $n \times n$ grid, the remaining $n - 1$ parallel classes correspond bijectively to a complete set of $n - 1$ Mutually Orthogonal Latin Squares of order $n$:
> $$\text{A projective plane of order } n \text{ exists} \iff \text{There exist } n - 1 \text{ MOLS of order } n$$

Now look at $n = 6$. A projective plane of order $6$ would have 43 points and 43 lines, with 7 points on each line. This is a complete incidence structure, not just any 43-card deck with 7 symbols per card.
Yet in 1900, the French mathematician <strong>Gaston Tarry (1843–1913)</strong> carried out a monumental exhaustive case analysis of all $9,408$ reduced $6 \times 6$ Latin squares by hand and proved that <strong>Euler's 36 Officers Problem has no solution—not even $2$ orthogonal Latin squares of order $6$ exist, let alone $5$!</strong>
Consequently, <strong>no finite projective plane of order $6$ exists.</strong> A projective plane of order 6 would require five mutually orthogonal Latin squares, while Tarry showed that even two orthogonal Latin squares of order 6 do not exist. This conclusion concerns complete projective planes, not arbitrary collections of 43 cards with seven symbols per card.

*(Historical footnote: Euler conjectured in 1782 that no pair of orthogonal Latin squares exists for any $n \equiv 2 \pmod 4$, i.e., $n = 6, 10, 14, 18, \dots$. In 1959–1960, Bose, S. S. Shrikhande, and E. T. Parker stunned the mathematical world—earning the nickname the "Euler Spoilers" on the front page of the New York Times—by proving that pairs of orthogonal Latin squares DO exist for every $n \ge 10$ with $n \equiv 2 \pmod 4$! Thus the "100 Officers Problem" for $n = 10$ is solvable. However, building a full projective plane of order $10$ requires $10 - 1 = 9$ MOLS of order $10$, not just $2$!)*

### 5.3 The Bruck-Ryser-Chowla Theorem (1949): Ruling Out Infinitely Many Orders at Once

Must we perform an exhaustive search like Tarry's for every non-prime-power $n$? In 1949, <strong>Richard H. Bruck</strong> and <strong>Herbert J. Ryser</strong> (generalized to all symmetric BIBDs with <strong>Sarvadaman Chowla</strong> in 1950) discovered a breathtaking shortcut using the arithmetic theory of quadratic forms over $\mathbb{Q}$.

Starting from the incidence matrix identity $M M^\top = n I_N + J_N$ where $N = n^2 + n + 1$, they interpreted $M M^\top$ as changing variables in a sum of $N$ squares and applied Lagrange's Four-Square Theorem together with Witt's Cancellation Theorem (Hasse-Minkowski invariants). The result is one of the most celebrated theorems in all of combinatorics:

> <strong>Theorem 5.3 (The Bruck-Ryser-Chowla Theorem, 1949)</strong>:
> If a finite projective plane of order $n$ exists and $n \equiv 1 \text{ or } 2 \pmod 4$, then $n$ must be expressible as the <strong>sum of two integer squares</strong>:
> $$n = a^2 + b^2 \quad \text{for some integers } a, b \in \mathbb{Z}$$

By Fermat's theorem on sums of two squares, a positive integer $n$ can be written as $a^2 + b^2$ if and only if every prime factor $p \equiv 3 \pmod 4$ divides $n$ to an <em>even</em> power. With a single line of arithmetic, the Bruck-Ryser-Chowla theorem annihilates infinitely many candidate orders $n$:

- <strong>$n = 6$</strong>: $6 \equiv 2 \pmod 4$ but is not a sum of two integer squares, so the Bruck–Ryser necessary condition rules out a projective plane of order 6. This is a statement about complete planes, not arbitrary partial decks.
- <strong>$n = 14$ ($15$ symbols, $211$ cards)</strong>: $14 \equiv 2 \pmod 4$, and $14 = 2 \times 7^1 \neq a^2 + b^2$. <strong>No projective plane of order 14 exists.</strong>
- <strong>$n = 21$ ($22$ symbols, $463$ cards)</strong>: $21 \equiv 1 \pmod 4$, and $21 = 3^1 \times 7^1 \neq a^2 + b^2$. <strong>No projective plane of order 21 exists.</strong>
- <strong>$n = 22, 30, 33, 38, 42, 46, \dots$</strong>: All ruled out immediately!

Now what about the next composite non-prime-power after $6$, namely <strong>$n = 10$ ($k = 11$ symbols per card, $N = 10^2 + 10 + 1 = 111$ cards)</strong>?
Here $10 \equiv 2 \pmod 4$, so the Bruck-Ryser-Chowla condition applies. Does $10$ fail the sum-of-two-squares test?

$$10 = 1^2 + 3^2 = 1 + 9$$

It <strong>passes</strong>! Because $10$ is the sum of two squares, the Bruck-Ryser-Chowla theorem does not rule out $n = 10$. For forty years after 1949, the existence of a projective plane of order $10$ stood as the most famous open question in finite geometry.

### 5.4 The Order-10 Nonexistence Result: Cray-1A Search and Later SAT Certificates

How could anyone possibly test whether a $111 \times 111$ binary incidence matrix $M$ exists for $n = 10$? Naive backtracking over $111$ cards of $11$ symbols is utterly out of reach.

The breakthrough came from bridging projective geometry to <strong>Algebraic Coding Theory (Error-Correcting Codes)</strong>. Consider the binary linear code $\mathcal{C} \subset \mathbb{F}_2^{111}$ spanned by the $111$ rows of the incidence matrix $M$ modulo $2$. In 1970, <strong>F. J. MacWilliams, N. J. A. Sloane, and J. G. Thompson</strong> proved that $\mathcal{C}$ has dimension $56$, its dual code $\mathcal{C}^\perp$ is contained in $\mathcal{C}$, and by the MacWilliams Identity, the entire weight enumerator polynomial of $\mathcal{C}$ (which records how many codewords have each Hamming weight $w$) is uniquely determined once you know just <strong>three numbers</strong>: the counts $\omega_{12}, \omega_{15}, \omega_{16}$ of codewords of weights $12, 15,$ and $16$! Even better, if a plane of order $10$ exists, at least one of $\omega_{12}, \omega_{15}, \omega_{16}$ must be strictly positive.

A worldwide mathematical relay race ensued:
1. <strong>Weight 15 ($\omega_{15}=0$, 1973)</strong>: MacWilliams, Sloane, and Thompson ruled out codewords of weight 15.
2. <strong>Weight 12 ($\omega_{12}=0$, 1983)</strong>: Lam, Thiel, Swiercz, and McKay ruled out the weight-12 case, which corresponds geometrically to an oval.
3. <strong>Weight 16 ($\omega_{16}=0$, 1986), followed by the weight-19 search</strong>: Earlier work had excluded weights 15, 12, and 16. If a plane of order 10 existed, the weight enumerator then required 24,675 codewords of weight 19. Lam, Thiel, and Swiercz classified 66 incidence structures of the six heavy lines with the 19 points; 21 were excluded theoretically and the remaining 45 by computer search. The reported Cray-1A time was about 2,000 hours.

> <strong>Theorem 5.4 (Lam, Thiel, and Swiercz, 1989)</strong>:
> <strong>No finite projective plane of order $n = 10$ exists.</strong> This rules out a complete plane with 111 points and 111 lines, not every partial deck of 111 cards.

The 2021 SAT-based resolution supplied certificates that third parties can check and reported discrepancies in some case counts from the 1989 search and Roy’s 2011 independent verification. Its authors also state that the overall result is not a completely formal proof because some supporting theoretical results and scripts were not formally verified.

And what happens when we move two steps higher to <strong>$n = 12$ ($k = 13$ symbols per card, $N = 12^2 + 12 + 1 = 157$ cards)</strong>?
1. $12 = 2^2 \times 3$ is not a prime power, so no Galois field $\mathbb{F}_{12}$ exists.
2. $12 \equiv 0 \pmod 4$, so the Bruck-Ryser-Chowla theorem imposes <strong>no condition whatsoever</strong> on $n = 12$.
3. Whether a projective plane of order 12 exists remains open. The size of the search space alone does not establish that current or future computers cannot resolve it.

Thus, <strong>whether a finite projective plane of order $n=12$ exists remains open.</strong> This would be a complete incidence structure with 157 points and 157 lines, 13 points on each line. It is not an unresolved question about arbitrary partial decks. All known finite projective planes have prime-power order, but whether every possible order must be a prime power remains a conjecture.

```mermaid
flowchart TD
    Start["Question: Does a complete projective plane of order n exist?<br/>Each line has n+1 points; there are n^2+n+1 points and lines"]
    CheckPP{"Is the order n a prime power?<br/>n = p^r (p prime, r >= 1)"}
    ConstructGF["[EXISTS — YES]<br/>Construct PG(2, q) via Homogeneous Coordinates over Galois Field F_q!<br/>Examples: n=2 (7 cards), n=3 (13 cards), n=4 (21 cards), n=5 (31 cards),<br/>n=7 (Dobble: 57 cards), n=8 (73 cards), n=9 (91 cards)"]
    CheckBRC{"Is n ≡ 1 or 2 (mod 4)?"}
    CheckSumSq{"Can n be written as a sum of two squares?<br/>n = a^2 + b^2 (a, b in Z)"}
    RejectBRC["[NO PROJECTIVE PLANE]<br/>Bruck–Ryser necessary condition fails<br/>Examples: n=6, 14, 21, 22, 30...<br/>This does not rule out arbitrary partial decks"]
    Case10{"Is n = 10?<br/>(10 = 1^2 + 3^2)"}
    Reject10["[NO PROJECTIVE PLANE]<br/>Coding theory and computer-assisted proof (1989)<br/>Order 10: 111 points and lines, 11 points per line<br/>Not a nonexistence result for partial decks"]
    OpenProblem["[OPEN PROJECTIVE-PLANE QUESTION]<br/>Prime-power conjecture<br/>Smallest unresolved order: n=12<br/>No claim about arbitrary partial decks"]

    Start --> CheckPP
    CheckPP -- "Yes" --> ConstructGF
    CheckPP -- "No (n = 6, 10, 12, 14, 15...)" --> CheckBRC
    CheckBRC -- "Yes (n ≡ 1, 2 mod 4)" --> CheckSumSq
    CheckSumSq -- "No" --> RejectBRC
    CheckSumSq -- "Yes (n = 10, 18, 26...)" --> Case10
    Case10 -- "Yes (n = 10)" --> Reject10
    Case10 -- "No (n = 18, 26...)" --> OpenProblem
    CheckBRC -- "No (n ≡ 0, 3 mod 4: n = 12, 15, 20...)" --> OpenProblem
```

### 5.5 Known Status of Finite Projective Planes

The table below summarizes the status of generalized Dobble decks (finite projective planes of order $n$) from $n = 2$ through $n = 14$. Note that for composite prime powers starting at $n = 9 = 3^2$, in addition to the classical Galois-field plane $PG(2, q)$, there also exist <strong>non-Desarguesian projective planes</strong> (such as the Hall planes and Hughes planes) that satisfy Axioms P1–P3 even though Desargues' theorem fails inside them!

| Order $n$ | Points per line $k=n+1$ | Points and lines $N=n^2+n+1$ | Existence status | Evidence and isomorphism notes |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>Yes (Unique)</strong> | Prime $2$: The <strong>Fano Plane $PG(2, 2)$</strong> (Gino Fano, 1892) |
| <strong>$n = 3$</strong> | $4$ | <strong>$13$</strong> | <strong>Yes (Unique)</strong> | Prime $3$: Desarguesian plane $PG(2, 3)$ over $\mathbb{F}_3$ |
| <strong>$n = 4$</strong> | $5$ | <strong>$21$</strong> | <strong>Yes (Unique)</strong> | Prime power $2^2$: $PG(2, 4)$ over the extension field $\mathbb{F}_4$ |
| <strong>$n = 5$</strong> | $6$ | <strong>$31$</strong> | <strong>Yes (Unique)</strong> | Prime $5$: $PG(2, 5)$ over $\mathbb{F}_5$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>No (Impossible)</strong> | $6 \equiv 2 \pmod 4$ and $6 \neq a^2+b^2$. <strong>Euler's 36 Officers / Gaston Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>Yes (Unique)</strong> | Prime $7$: $PG(2, 7)$ over $\mathbb{F}_7$. <strong>Commercial Dobble / Spot It! ($55$ cards in retail tin)</strong> |
| <strong>$n = 8$</strong> | $9$ | <strong>$73$</strong> | <strong>Yes (Unique)</strong> | Prime power $2^3$: $PG(2, 8)$ over the extension field $\mathbb{F}_8$ |
| <strong>$n = 9$</strong> | $10$ | <strong>$91$</strong> | <strong>Yes (4 Planes)</strong> | Prime power $3^2$: $PG(2, 9)$ plus 3 non-Desarguesian planes (Hall plane, Dual Hall, Hughes plane) |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>No (Impossible)</strong> | Passes Bruck-Ryser ($10 = 1^2+3^2$), but ruled out by <strong>Lam et al. (1989) via 2,000 hrs on Cray-1A</strong> |
| <strong>$n = 11$</strong> | $12$ | <strong>$133$</strong> | <strong>Yes</strong> | Prime $11$: $PG(2, 11)$ over $\mathbb{F}_{11}$ (uniqueness up to isomorphism still open) |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>[OPEN PROBLEM]</strong> | $12 \equiv 0 \pmod 4$, so Bruck-Ryser-Chowla does not apply. <strong>Smallest order whose projective-plane existence remains unresolved.</strong> |
| <strong>$n = 13$</strong> | $14$ | <strong>$183$</strong> | <strong>Yes</strong> | Prime $13$: $PG(2, 13)$ over $\mathbb{F}_{13}$ |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>No (Impossible)</strong> | $14 \equiv 2 \pmod 4$ and $14 \neq a^2+b^2$. Ruled out by the <strong>Bruck-Ryser-Chowla Theorem (1949)</strong> |

---

## Epilogue: Deep Mathematics Hiding in Plain Sight

Whenever children and adults gather around a table, flip over two circular cards, and shout *"Snowman!"* or *"Sunglasses!"*, they are playing with ideas from projective geometry developed by mathematicians such as Girard Desargues and Jean-Victor Poncelet, including intersections at infinity, and navigating the homogeneous coordinate space of Évariste Galois's finite field $\mathbb{F}_7$.

The matching rule for pairs of cards is one part of the story. A complete finite projective plane also requires the dual condition on every pair of symbols and uniform incidence counts. With those qualifications, the card puzzle connects finite geometry and combinatorial design theory to number-theoretic obstructions, Latin squares, and the order-12 existence problem.

## References

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- [https://people.cs.uchicago.edu/~laci/DMmaxi.pdf](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf)
- [https://cpb-us-w2.wpmucdn.com/sites.udel.edu/dist/d/5653/files/2017/02/RamanujanChapterHFiniteFields-wog9la.pdf](https://cpb-us-w2.wpmucdn.com/sites.udel.edu/dist/d/5653/files/2017/02/RamanujanChapterHFiniteFields-wog9la.pdf)
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- [https://doi.org/10.4153/CJM-1989-049-4](https://doi.org/10.4153/CJM-1989-049-4)
- [https://www.cecm.sfu.ca/organics/papers/lam/paper/html/node2.html](https://www.cecm.sfu.ca/organics/papers/lam/paper/html/node2.html)
- [https://theoremdb.org/records/pp12-claim-open-status/](https://theoremdb.org/records/pp12-claim-open-status/)

- [A SAT-based Resolution of Lam’s Problem (AAAI 2021)](https://arxiv.org/abs/2012.04715)
- [SAT instances and independently checkable certificates](https://zenodo.org/records/4310317)

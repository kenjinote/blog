---
title: "Why Tiny Text Stays Crisp and Legible: The Mathematics of Font Rendering, Bézier Curves, Hinting VMs, and Subpixel Antialiasing"
description: "A technical guide to small-text rendering, covering Bézier outlines, rasterization, optional TrueType hinting, LCD subpixel filtering, color compositing, SDF/MSDF, and GPU rendering trade-offs."
slug: "font-rendering-bezier-curves-hinting-subpixel-antialiasing-signed-distance-fields"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Computer Science"
tags:
  - "Computer Graphics"
  - "Typography"
  - "Computational Geometry"
  - "Signal Processing"
  - "Computer Science"
math: true
draft: false
---

At a nominal size of $12\,\text{px}$, a renderer maps glyph outlines to a pixel grid. The glyph’s actual bounds and the grid it covers depend on its design, placement, and rendering settings; “12 px text” does not mean every glyph occupies exactly a $12 \times 12$ square.

At small sizes, hinting and antialiasing can help preserve distinctions between strokes, but they cannot guarantee identical thickness or prevent every dropout or merge. Results depend on the typeface, pixel size, display, and renderer.

Font rendering does not remove the limits of sampling. A small pixel grid cannot preserve every detail, so type design, hinting, coverage estimation, and antialiasing balance legibility against fidelity to the outline. Stroke count alone does not determine how readable a glyph will be at a given size.

Behind small-text rendering lie ideas from computational geometry, topology, virtual-machine design, visual perception, digital filtering, color science, and GPU graphics. Which parts of this pipeline are used depends on the font, display, operating system, and renderer.

This article surveys selected parts of the pipeline, from outline geometry and pixel coverage to hinting, LCD subpixel filtering, color compositing, and GPU-based representations. Implementations differ, so no single pipeline applies to every font and display.

---

## 1. From the Tyranny of Bitmaps to Resolution-Independent Vector Outlines

From the dawn of computing through the late 1980s, digital typography relied on <strong>Bitmap Fonts</strong> (such as the $16 \times 16$ Kanji ROMs inside Japanese PC-9801 machines, Apple's early Macintosh system fonts, or the X Window System's BDF format). A bitmap font represents each visual character shape—known in typography as a <strong>glyph</strong> (as distinct from an abstract Unicode character code point)—explicitly as a binary matrix $M \in \{0, 1\}^{H \times W}$. Because human pixel artists painstakingly toggled every individual dot by hand for a specific target size (e.g., $12\,\text{px}$), bitmap fonts were exceptionally crisp at their native size.

Bitmap fonts are designed for particular sizes and rendering conditions, so reuse at other sizes or transformations can require resampling or another bitmap: <strong>resolution dependence</strong>.

1. <strong>Quality Changes Under Transformations</strong>: Scaling, zooming, or rotating a bitmap can introduce visible stair steps or blur, depending on the resampling method and transformation.
2. <strong>Limited Reuse Across Display and Print Media</strong>: A bitmap prepared for one output size or device may need resampling or a separate version for another size, resolution, or transformation. Maintaining many pre-rendered variants can require more storage, especially for large CJK character sets.

The paradigm shift came from abandoning "which pixels are black" and instead describing <strong>the continuous mathematical boundary (outline)</strong> of each glyph in an idealized, high-precision master coordinate space (the <strong>EM Square</strong>, typically divided into $1000 \times 1000$ or $2048 \times 2048$ integer design units, known as *funits* or *Units Per Em*).

In the early 1980s, <strong>John Warnock</strong> and <strong>Chuck Geschke</strong> left Xerox PARC to found Adobe Systems, launching the <strong>PostScript</strong> page description language alongside <strong>PostScript Type 1</strong> outline fonts (1984). Type 1 fonts described glyph boundaries using <strong>Cubic Bézier Curves</strong> ($n=3$) and relied on proprietary, encrypted <strong>hinting algorithms</strong> inside Adobe's ATM (Adobe Type Manager) rasterizer to keep text legible at low screen resolutions.

Apple began work on an outline-font format under the codename *"Royal"* in the late 1980s and released TrueType with Microsoft in 1991. TrueType `glyf` outlines use quadratic Bézier curves and can include instructions for grid fitting. Those instructions are optional, and their execution depends on the rasterizer; a TrueType font does not necessarily contain a hinting program.

In the late 1990s, Microsoft and Adobe developed <strong>OpenType</strong>, a font format that can contain different outline formats. OpenType fonts may use TrueType `glyf` outlines (quadratic Bézier curves) or PostScript-derived `CFF` / `CFF2` outlines (cubic Bézier curves). Other font formats also exist, and rendering or hinting behavior varies by font and software.

```mermaid
flowchart TD
    A["OpenType font file<br/>(.ttf or .otf)"] --> B["① Text shaping<br/>Unicode → glyph IDs<br/>and positions"]
    B --> C["② Outline extraction<br/>and scaling<br/>EM units → pixel grid"]
    C --> D["③ Optional hinting<br/>Font/renderer dependent"]
    D --> E["④ Rasterize curves<br/>Approximation + fill rule"]
    E --> F["⑤ Pixel coverage<br/>Grayscale or optional LCD"]
    F --> G["⑥ Color compositing<br/>Color-managed output"]
```

---

## 2. Computational Geometry of Outline Fonts: Bernstein Polynomials and Bézier Curves

### Why Not Power-Basis Polynomials?

An explicit function $y=f(x)$ cannot represent a vertical tangent, whereas a parametric polynomial curve can. Bézier curves are one parametric polynomial representation. Their Bernstein-basis control points provide useful geometric properties, including the convex-hull property and convenient subdivision, and give designers intuitive shape controls. The power and Bernstein bases can represent the same polynomial in different forms; their numerical conditioning and ease of manipulation depend on the operation. The power basis is not inherently incompatible with affine transformations.

The solution was independently discovered by two French automotive engineers seeking a mathematically rigorous way to sculpt car body panels: <strong>Paul de Casteljau</strong> at Citroën (1959) and <strong>Pierre Bézier</strong> at Renault (1962). Their breakthrough was to express a parametric curve $\mathbf{B}_n(t) = (x(t), y(t))^T$ as a weighted average of $n+1$ geometric <strong>Control Points</strong> $\mathbf{P}_0, \mathbf{P}_1, \dots, \mathbf{P}_n \in \mathbb{R}^2$, using the <strong>Bernstein Basis Polynomials</strong> $B_{i,n}(t)$ of degree $n$:

$$\mathbf{B}_n(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i, \qquad t \in [0, 1]$$

where the $i$-th Bernstein basis polynomial of degree $n$ is defined as:

$$B_{i,n}(t) = \binom{n}{i} (1 - t)^{n - i} t^i = \frac{n!}{i!(n - i)!} (1 - t)^{n - i} t^i \qquad (i = 0, 1, \dots, n)$$

### The Four Foundational Properties of the Bernstein Basis

Why do Bernstein polynomials make Bézier curves the undisputed gold standard for font rendering and vector graphics? Because $B_{i,n}(t)$ satisfies four extraordinary algebraic and geometric invariants:

1. <strong>Non-Negativity, Partition of Unity, and the Convex Hull Property</strong>:
   For every $t \in [0, 1]$, both $t \ge 0$ and $(1-t) \ge 0$, ensuring that every basis weight is strictly non-negative: $B_{i,n}(t) \ge 0$. Furthermore, by the <strong>Binomial Theorem</strong>, the sum of all basis functions is identically equal to $1$ everywhere on $[0, 1]$:
   $$\sum_{i=0}^{n} B_{i,n}(t) = \sum_{i=0}^{n} \binom{n}{i} (1 - t)^{n - i} t^i = \bigl((1 - t) + t\bigr)^n = 1^n = 1$$
   In linear algebra, a linear combination with non-negative weights that sum to $1$ is a <strong>Convex Combination</strong>. Geometrically, this proves that <strong>for all $t \in [0, 1]$, the curve $\mathbf{B}_n(t)$ is guaranteed to lie entirely inside the Convex Hull of its control points $\{\mathbf{P}_0, \dots, \mathbf{P}_n\}$</strong>!
   A rasterizer can use bounds derived from the control points to reject curves that cannot intersect a scanline before evaluating them. The cost of checking those bounds depends on the number of control points (the curve degree); low-degree curves used by fonts keep this work small.

2. <strong>Affine Invariance</strong>:
   Let $\Phi(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ be any arbitrary 2D affine transformation (scaling, rotation, shearing/obliquing, or translation), where $A \in \mathbb{R}^{2 \times 2}$ and $\mathbf{b} \in \mathbb{R}^2$. Because $\sum_{i=0}^n B_{i,n}(t) = 1$, applying $\Phi$ to every point on the curve is algebraically identical to applying $\Phi$ only to the $n+1$ control points:
   $$\Phi\bigl(\mathbf{B}_n(t)\bigr) = A\left(\sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i\right) + \mathbf{b}\sum_{i=0}^{n} B_{i,n}(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\bigl(A\mathbf{P}_i + \mathbf{b}\bigr) = \sum_{i=0}^{n} B_{i,n}(t)\,\Phi(\mathbf{P}_i)$$
   To rotate or scale an entire glyph outline, the rasterizer merely multiplies the discrete control points $\mathbf{P}_i$ by the transformation matrix once before rasterization!

3. <strong>Endpoint Interpolation and Explicit Tangent Control</strong>:
   At the endpoints $t=0$ and $t=1$, $\mathbf{B}_n(0) = \mathbf{P}_0$ and $\mathbf{B}_n(1) = \mathbf{P}_n$, meaning the curve always starts at $\mathbf{P}_0$ ("on-curve point") and ends at $\mathbf{P}_n$ ("on-curve point"), while intermediate points $\mathbf{P}_1, \dots, \mathbf{P}_{n-1}$ act as magnetic "off-curve handles." Differentiating $B_{i,n}(t)$ with respect to $t$ yields the clean recurrence:
   $$\mathbf{B}_n'(t) = n \sum_{i=0}^{n-1} B_{i,n-1}(t)\,\bigl(\mathbf{P}_{i+1} - \mathbf{P}_i\bigr)$$
   Evaluating at $t=0$ and $t=1$ gives the exact endpoint tangent vectors:
   $$\mathbf{B}_n'(0) = n(\mathbf{P}_1 - \mathbf{P}_0), \qquad \mathbf{B}_n'(1) = n(\mathbf{P}_n - \mathbf{P}_{n-1})$$
   Thus, tangent continuity ($G^1$) across two joined Bézier segments requires nothing more than keeping the shared on-curve junction point and its two adjacent off-curve handles collinear.

4. <strong>Variation Diminishing Property</strong>:
   No straight line (such as a horizontal raster scanline $y = y_s$) can intersect a planar Bézier curve $\mathbf{B}_n(t)$ more times than it intersects the piecewise-linear control polygon $\mathbf{P}_0 \mathbf{P}_1 \cdots \mathbf{P}_n$. Consequently, a Bézier curve never introduces spurious oscillations or wiggles beyond those present in its control points.

---

### Quadratic Bézier Curves ($n=2$, TrueType) vs. Cubic Bézier Curves ($n=3$, PostScript / OpenType CFF)

A pivotal architectural divide in digital typography lies between <strong>Quadratic Bézier Curves ($n=2$)</strong> used in TrueType (`.ttf` `glyf` table) and <strong>Cubic Bézier Curves ($n=3$)</strong> used in PostScript Type 1 and OpenType (`.otf` `CFF` / `CFF2` tables).

#### 1. Quadratic Bézier Curves ($n = 2$, TrueType `glyf` Table)

Expanding the Bernstein sum for $n=2$ with two on-curve endpoints $\mathbf{P}_0, \mathbf{P}_2$ and a single off-curve control point $\mathbf{P}_1$ gives:

$$\mathbf{B}_2(t) = (1-t)^2 \mathbf{P}_0 + 2(1-t)t \mathbf{P}_1 + t^2 \mathbf{P}_2 = (\mathbf{P}_0 - 2\mathbf{P}_1 + \mathbf{P}_2)t^2 + 2(\mathbf{P}_1 - \mathbf{P}_0)t + \mathbf{P}_0$$

For a quadratic curve, candidate intersections with a horizontal scanline can be found by solving a quadratic equation. Actual font formats and rasterizers use methods chosen for their accuracy, speed, and robustness requirements; this property alone does not establish the historical reason TrueType selected quadratic outlines or guarantee a performance advantage.
- <strong>Compression via Implicit On-Curve Midpoints</strong>: Suppose two quadratic Bézier segments $(\mathbf{P}_0, \mathbf{P}_1, \mathbf{M})$ and $(\mathbf{M}, \mathbf{P}_2, \mathbf{P}_3)$ meet at an on-curve point $\mathbf{M}$. For their first derivatives to match continuously ($C^1$ continuity), we require $\mathbf{B}_{\text{left}}'(1) = \mathbf{B}_{\text{right}}'(0)$:
  $$2(\mathbf{M} - \mathbf{P}_1) = 2(\mathbf{P}_2 - \mathbf{M}) \iff \mathbf{M} = \frac{\mathbf{P}_1 + \mathbf{P}_2}{2}$$
When two off-curve points occur consecutively in a TrueType `glyf` outline, their midpoint is treated as an implicit on-curve point. This lets the outline omit that point's separately stored coordinates. At this midpoint join, the adjacent quadratic segments have matching tangent vectors; the effect on file size depends on the outlines and encoding and is not a fixed percentage.

#### 2. Cubic Bézier Curves ($n = 3$, PostScript & OpenType `CFF` / `CFF2`)

Expanding the Bernstein basis for $n=3$ with endpoints $\mathbf{P}_0, \mathbf{P}_3$ and two off-curve handles $\mathbf{P}_1, \mathbf{P}_2$ gives:

$$\mathbf{B}_3(t) = (1-t)^3 \mathbf{P}_0 + 3(1-t)^2 t \mathbf{P}_1 + 3(1-t)t^2 \mathbf{P}_2 + t^3 \mathbf{P}_3$$

Font editors and production workflows support different curve models. Cubic curves offer additional control handles, while TrueType `glyf` stores quadratic curves; conversion may be needed when exporting between formats. The following geometric comparison describes individual curve segments, not an absolute ranking of authoring formats:

Differentiating $\mathbf{B}_2(t)$ twice yields a <strong>constant vector</strong>:
$$\mathbf{B}_2''(t) = 2(\mathbf{P}_0 - 2\mathbf{P}_1 + \mathbf{P}_2) = \text{const}$$
Every quadratic Bézier segment is merely a parabolic arc. Recall the formula for the signed planar curvature $\kappa(t)$:
$$\kappa(t) = \frac{\mathbf{B}'(t) \times \mathbf{B}''(t)}{\|\mathbf{B}'(t)\|^3} = \frac{x'(t)y''(t) - y'(t)x''(t)}{\bigl(x'(t)^2 + y'(t)^2\bigr)^{3/2}}$$
For a quadratic curve, the numerator $x'(t)y''(t) - y'(t)x''(t)$ simplifies to a constant determinant $4\bigl[(x_1 - x_0)(y_2 - y_1) - (y_1 - y_0)(x_2 - x_1)\bigr]$ that is independent of $t$! This proves two major limitations of quadratic curves:
1. <strong>Inability to Represent an Inflection Point</strong>: Because the numerator of $\kappa(t)$ never changes sign, a single quadratic Bézier segment can *never* contain an inflection point ($\kappa(t) = 0$) where curvature flips from clockwise to counter-clockwise (such as the spine of the letter `"S"` or a tilde `"~"`).
2. <strong>Zero Curvature Freedom Under Fixed Endpoint Tangents</strong>: Once a designer fixes the endpoint positions $\mathbf{P}_0, \mathbf{P}_2$ and their tangent directions, the single off-curve point $\mathbf{P}_1$ is uniquely locked at the intersection of the two tangent lines. The designer has *zero* remaining degrees of freedom to adjust the fullness ("tension") or $G^2$ curvature at the endpoints without subdividing the curve into multiple pieces.

In contrast, a cubic Bézier curve has a <strong>linearly varying second derivative</strong>:
$$\mathbf{B}_3''(t) = 6(1-t)(\mathbf{P}_2 - 2\mathbf{P}_1 + \mathbf{P}_0) + 6t(\mathbf{P}_3 - 2\mathbf{P}_2 + \mathbf{P}_1)$$
It can effortlessly capture an S-shaped inflection point within a single segment, and its two independent off-curve handles $\mathbf{P}_1, \mathbf{P}_2$ can slide along their respective tangent lines to fine-tune the endpoint curvatures $\kappa(0)$ and $\kappa(1)$ for seamless $G^2$ (curvature-continuous) transitions into straight stems.

| Feature / Property | Quadratic Bézier ($n=2$, TrueType `glyf`) | Cubic Bézier ($n=3$, PostScript / OpenType `CFF`) |
| :--- | :--- | :--- |
| <strong>Parametric Equation $\mathbf{B}(t)$</strong> | $(1-t)^2\mathbf{P}_0 + 2(1-t)t\mathbf{P}_1 + t^2\mathbf{P}_2$ | $(1-t)^3\mathbf{P}_0 + 3(1-t)^2t\mathbf{P}_1 + 3(1-t)t^2\mathbf{P}_2 + t^3\mathbf{P}_3$ |
| <strong>Algebraic Curve Class</strong> | Parabola segment ($\mathbf{B}_2''(t) = \text{const}$) | Cubic curve ($\mathbf{B}_3''(t)$ linear in $t$) |
| <strong>Inflection Points per Segment</strong> | $0$ (curvature sign cannot flip) | Up to $2$ (represents `"S"` spines in 1 segment) |
| <strong>Degrees of Freedom (Fixed Tangents)</strong> | $0$ ($\mathbf{P}_1$ locked at tangent intersection) | $2$ (handle lengths adjust $G^2$ curvature radii) |
| <strong>Binary Compression Strategy</strong> | Implicit on-curve midpoints $\mathbf{M} = \frac{1}{2}(\mathbf{P}_1 + \mathbf{P}_2)$ | Stack-based CFF CharString subroutines & deltas |
| <strong>Polynomial degree in a scanline equation</strong> | At most quadratic | At most cubic |

---

### De Casteljau's Subdivision Algorithm and Wang's Flattening Formula

How does a software rasterizer evaluate or subdivide a Bézier curve without suffering from floating-point instability? It uses <strong>De Casteljau's Algorithm (1959)</strong>, a geometric pyramid of repeated linear interpolations.

Starting from the initial control points $\mathbf{P}_i^{(0)} := \mathbf{P}_i \;(i = 0, \dots, n)$, we recursively compute intermediate points at level $r = 1, \dots, n$:

$$\mathbf{P}_i^{(r)}(t) = (1 - t)\,\mathbf{P}_i^{(r-1)}(t) + t\,\mathbf{P}_{i+1}^{(r-1)}(t) \qquad (r = 1, \dots, n;\; i = 0, \dots, n - r)$$

At the apex of the triangle ($r = n$), the single point $\mathbf{P}_0^{(n)}(t)$ equals the exact curve position $\mathbf{B}_n(t)$. Even better, the two outer edges of the De Casteljau triangle:

$$\text{Left Sub-Curve } [0, t]: \bigl(\mathbf{P}_0^{(0)},\; \mathbf{P}_0^{(1)}(t),\; \dots,\; \mathbf{P}_0^{(n)}(t)\bigr), \qquad \text{Right Sub-Curve } [t, 1]: \bigl(\mathbf{P}_0^{(n)}(t),\; \mathbf{P}_1^{(n-1)}(t),\; \dots,\; \mathbf{P}_n^{(0)}\bigr)$$

form the <strong>exact control points of the two subdivided Bézier curves</strong> partitioning the original curve at parameter $t$!

When we split at the midpoint $t = \frac{1}{2}$, each interpolation is the average $\frac{1}{2}(\mathbf{A} + \mathbf{B})$. Integer implementations can use addition and a right shift, but odd coordinate sums require a rounding or truncation rule; the result is then an approximation unless the representation preserves the half-unit. Repeated midpoint subdivision reduces the scale of the deviation quadratically with the parameter interval.

Wang's formula provides a way to choose a subdivision count $N$ for a target chordal approximation tolerance $\tau$. This bound is useful for planning tessellation; it does not imply that every rasterizer uses this formula or that the full rendering pipeline is exact:

$$N = \left\lceil \sqrt{ \frac{n(n-1)}{8\tau} \max_{0 \le i \le n-2} \|\mathbf{P}_{i+2} - 2\mathbf{P}_{i+1} + \mathbf{P}_i\| } \right\rceil$$

Knowing $N$ before entering the loop allows the rasterizer to step through the curve using <strong>Forward Differencing</strong> or SIMD vector instructions in a tight, branchless loop.

---

## 3. Scanline Rasterization: Winding Rules and Pixel Coverage

Once a glyph's Bézier contours have been scaled to device pixel coordinates and flattened into oriented line segments, the rasterizer must answer two fundamental questions for every pixel $(i, j)$:
1. <strong>Topological Interior Test</strong>: Is this point inside the filled body of the glyph, or is it outside (such as inside the hollow counter of an `"O"`, `"8"`, or `"e"`)?
2. <strong>Pixel Coverage</strong>: What fraction of the pixel area is covered by the represented glyph outline?

### Even-Odd Rule vs. Non-Zero Winding Number Rule

Computer graphics defines two distinct topological conventions for determining the interior of a closed planar boundary $\partial\Gamma$:

1. <strong>The Even-Odd (Parity) Rule</strong>:
   Cast a horizontal ray from point $P = (x, y)$ to $+\infty$ and count the total number of boundary intersections $N_{\text{cross}}$. By the Jordan Curve Theorem, $P$ is classified as <strong>inside if $N_{\text{cross}}$ is odd</strong> ($N_{\text{cross}} \equiv 1 \pmod 2$) and <strong>outside if $N_{\text{cross}}$ is even</strong>.
    The Even-Odd rule is simple and insensitive to contour direction. In a region enclosed by overlapping contours, a ray may cross the boundaries an even number of times, so that region is classified as outside. Whether this creates a visible gap depends on the shape construction and selected fill rule; it is not specific to variable fonts.

2. <strong>The Non-Zero Winding Number Rule</strong>:
   Assign an orientation (direction of travel) to every contour and compute the topological <strong>Winding Number</strong> $w(P) \in \mathbb{Z}$—the net number of counter-clockwise turns the boundary makes around $P$:
   $$w(P) = \frac{1}{2\pi} \oint_{\partial\Gamma} d\theta = \frac{1}{2\pi} \oint_{\partial\Gamma} \frac{(x - x_P)\,dy - (y - y_P)\,dx}{(x - x_P)^2 + (y - y_P)^2}$$
   Algorithmically, as our horizontal scanline ray from $P$ to $+\infty$ crosses each oriented contour edge, we add $+1$ if the edge crosses <strong>upward ($\Delta y > 0$)</strong> and $-1$ if the edge crosses <strong>downward ($\Delta y < 0$)</strong>:
   $$w(P) = \sum_{\text{crossings}} \operatorname{sgn}(\Delta y) \in \mathbb{Z}$$
    Point $P$ is filled (<strong>inside</strong>) when <strong>$w(P) \ne 0$</strong>, and left blank (<strong>outside</strong>) when <strong>$w(P) = 0$</strong>.

Notice how gracefully the Non-Zero Winding Rule handles both hollow counters and overlapping strokes:
- <strong>Outer Contours vs. Inner Holes</strong>: In a standard $y$-up Cartesian coordinate system, <strong>TrueType (`glyf`) mandates that outer contours wind Clockwise (CW, contributing $-1$) and inner holes wind Counter-Clockwise (CCW, contributing $+1$)</strong> (whereas PostScript/OpenType `CFF` uses the reverse convention: outer CCW, inner CW). Inside the hollow hole of an `"O"`, a ray crosses the inner contour ($+1$) and the outer contour ($-1$), summing to $w(P) = (+1) + (-1) = 0$ (unfilled hole!).
- <strong>Overlapping contours</strong>: If two contours have the same orientation, their winding contributions add in an overlap. For example, two clockwise contours can give $w(P)=-2$, which remains inside under the non-zero rule. Actual font outlines and variable-font designs depend on their contours and interpolation; this rule alone does not guarantee a particular design outcome.

---

### Scanline Area Accumulation for Pixel Coverage

How should we compute the anti-aliased opacity $\alpha \in [0, 1]$ of boundary pixels?
Point sampling only at pixel centers produces a binary inside/outside result and can show aliasing. In an idealized $4\times4$ uniform supersampling scheme, averaging 16 binary samples yields 17 possible coverage values; actual filters and implementations can differ.

Some rasterizers estimate pixel coverage by accumulating signed area contributions from line segments and then applying a scanline prefix sum. The area calculation can be exact for the represented line-segment geometry, but flattening Bézier curves introduces approximation, and implementations differ. FreeType, `stb_truetype`, and other libraries should not be assumed to share one identical algorithm or precision.

For illustration, consider a scanline row $y \in [j, j+1]$ of height $1$. We subdivide the already flattened contour edges at pixel boundaries, so each line segment lies within one pixel column. The following recurrence accumulates signed coverage for that line-segment representation; curve flattening and numeric precision remain approximation sources.

Define the segment's <strong>signed vertical displacement</strong> $\Delta y$ and its <strong>normalized horizontal midpoint</strong> $\bar{x}$ within pixel $i$:

$$\Delta y = y_1 - y_0 \in [-1, 1], \qquad \bar{x} = \frac{(x_0 - i) + (x_1 - i)}{2} \in [0, 1]$$

As a horizontal ray sweeps from left to right across scanline $j$, this single micro-segment inside pixel $i$ contributes to the signed area of the scanline in exactly two ways:
1. <strong>Inside Pixel $i$ Itself (Trapezoid Area)</strong>:
   The region inside pixel square $[i, i+1] \times [y_0, y_1]$ lying to the *right* of the segment forms a horizontal trapezoid of height $\Delta y$, top width $1 - (x_1 - i)$, and bottom width $1 - (x_0 - i)$. Its exact signed area is:
   $$\Delta A_i = (1 - \bar{x})\,\Delta y$$
2. <strong>To All Subsequent Pixels $k \ge i+1$ on the Right (Full Strip Coverage)</strong>:
   For every pixel $k \ge i+1$ strictly to the right of pixel $i$, the segment lies entirely to its left, shifting the winding coverage across the vertical band $[y_0, y_1]$ by a rectangle of width $1$ and height $\Delta y$:
   $$\Delta C_{i+1} = \Delta y$$

Therefore, the rasterizer maintains two sparse float/fixed-point accumulators per scanline row (`delta_area[W]` and `delta_cover[W]`). For each micro-segment in pixel $i$, it executes just two additions:

$$\text{delta\_area}[i] \mathrel{+}= (1 - \bar{x})\,\Delta y, \qquad \text{delta\_cover}[i+1] \mathrel{+}= \Delta y$$

Once all edges on scanline $j$ have been processed, a <strong>single linear pass (prefix sum)</strong> from $i = 0$ to $W - 1$ reconstructs the signed area contribution $A_i$ for every pixel on the row. In this simplified non-zero-winding model, the magnitude can be clamped to estimate coverage; even-odd filling and output quantization require their own handling:

$$C_i = C_{i-1} + \text{delta\_cover}[i], \qquad A_i = C_i + \text{delta\_area}[i], \qquad \alpha_i \approx \min\bigl(1.0,\; |A_i|\bigr)$$

This scanline approach avoids sorting all edge intersections separately for every pixel and can be implemented with fixed- or floating-point accumulators. Throughput and output precision depend on the renderer, hardware, glyph complexity, and workload; there is no general millions-of-glyphs-per-second guarantee.

---

## 4. Optional TrueType Instructions: Grid-Fitting and the Virtual Machine

Even when a renderer estimates pixel coverage accurately, unhinted outlines do not always look equally clear at every size and display density. Hinting is one way some renderers adjust outlines for small-size legibility; other systems use different combinations of hinting and antialiasing.

At lower pixel densities and small text sizes, differently positioned stems can receive different pixel coverage. The effect varies with the typeface, hinting, subpixel placement, and rasterizer; the numeric example below is illustrative, not a universal rendering result.

### Pixel-Grid Phase and Small Stems

As a simplified geometric example, consider three equal vertical stems in a lowercase Latin `"m"` at a nominal size of $12\,\text{px}$. Suppose each stem is $0.80\,\text{px}$ wide after scaling and adjacent stems are separated by $1.50\,\text{px}$. The example illustrates how their positions relative to pixel boundaries can change area coverage; it does not predict the appearance of a real font or renderer:
- <strong>Stem 1</strong> spans $x \in [1.10, 1.90]$, so its geometric coverage is $0.80$ of pixel column $x=1$.
- <strong>Stem 2</strong>, shifted by $2.30\,\text{px}$, spans $x \in [3.40, 4.20]$. Its geometric coverage is $0.60$ in column $3$ and $0.20$ in column $4$.
- <strong>Stem 3</strong>, shifted by another $2.30\,\text{px}$, spans $x \in [5.70, 6.50]$, with geometric coverage $0.30$ in column $5$ and $0.50$ in column $6$.

The coverage fractions are geometric inputs to a simplified area model. A real rasterizer may apply hinting, filtering, gamma or color management, and other processing, so coverage alone does not determine perceived sharpness or darkness. Without suitable adjustments, narrow strokes can look uneven or lose contrast at small sizes; the effect depends on the typeface and rendering conditions.

### Inside the TrueType Stack-Based Virtual Machine

<strong>Grid-fitting (hinting)</strong> can adjust outline points before rasterization to make selected stems, baselines, or counters more consistent at a target size. The adjustment strategy and visual effect depend on the font and rasterizer.

TrueType outlines can include instructions interpreted by a stack-based virtual machine. These instructions may be stored in font-wide tables or alongside individual glyphs, and they are optional: not every `.ttf` file contains hinting bytecode.

When a TrueType rasterizer (such as FreeType's `ttinterp.c` or Windows DirectWrite) loads a font, it initializes the TrueType VM state—including an operand stack, a storage area, a <strong>Control Value Table (`cvt `)</strong>, two point zones (<strong>Zone 0</strong>: the temporary "Twilight Zone", and <strong>Zone 1</strong>: the glyph's actual outline points), three reference point registers (`rp0`, `rp1`, `rp2`), and two unit direction vectors:
- <strong>The Projection Vector ($\mathbf{P}$)</strong>: The axis along which distances between points are measured.
- <strong>The Freedom Vector ($\mathbf{F}$)</strong>: The axis along which control points are permitted to move to satisfy a distance constraint.

Scaled outline coordinates in the TrueType interpreter commonly use 26.6 pixel units. Other values and vectors have their own representations and rules; this description is not a claim that every VM value uses the same fixed-point format.

| SFNT Table | Full Name | Execution Stage & Architectural Role |
| :--- | :--- | :--- |
| <strong>`cvt `</strong> | Control Value Table | A global array of master dimensions (standard vertical stem width, horizontal crossbar thickness, cap height, x-height, overshoot depths) stored in master `funits`. |
| <strong>`fpgm`</strong> | Font Program | Optional font-wide instructions that define functions with `FDEF` ... `ENDF`; the OpenType description says the program is executed when the font is first accessed by an application. |
| <strong>`prep`</strong> | Control Value Program | Optional font-wide setup instructions run before the first glyph after a relevant font, size, or transformation change; exact scheduling depends on the rasterizer. |
| <strong>`glyf`</strong> | Glyph Data | May contain instructions associated with an individual glyph. Whether and how they run depends on the font and rasterizer. |

The instruction set includes operations for measuring distances, moving outline points along the freedom vector, rounding coordinates, and interpolating points left untouched by explicit instructions. The behavior of individual instructions depends on graphics-state flags, control values, font programs, and rasterizer support. The examples above describe possible hinting behavior rather than a guaranteed result for every glyph.
### Rendering choices vary across systems

Different operating systems and rendering libraries have used different combinations of grid fitting, grayscale antialiasing, subpixel positioning, and LCD filtering. Their behavior has changed across versions and settings, and may differ between fonts and display layouts. Broad labels such as “Windows rendering” or “Apple rendering” do not describe one fixed pipeline, and no approach guarantees identical screen and print output.
## 5. Subpixel Rendering (ClearType) and Gamma-Correct Linear Alpha Blending

LCD subpixel rendering became practical as flat-panel displays spread. ClearType is one implementation; FreeType offers a separate configurable LCD filtering mode.

### Multiplexing Spatial Resolution Across Physical RGB Subpixels

On an LCD panel with a vertical RGB-stripe layout, each pixel contains red, green, and blue subpixels arranged horizontally. Other subpixel layouts exist, so this model does not apply to every display:

$$\text{Position}(R_i) = i - \frac{1}{3}, \qquad \text{Position}(G_i) = i, \qquad \text{Position}(B_i) = i + \frac{1}{3}$$

Human vision is generally more sensitive to fine spatial changes in luminance than to some chromatic changes, which helps explain the use of LCD subpixel filtering. The displayed coefficients below are linear-light RGB-to-Y coefficients; perceived luminance and subpixel layouts are more complex than this simplified model.
1. <strong>Relative luminance ($Y = 0.2126 R + 0.7152 G + 0.0722 B$)</strong>: These linear-light sRGB coefficients are useful for describing RGB luminance, but they do not fully model perceived brightness or display-specific color response.
2. <strong>Chromatic detail</strong>: Human vision does not respond identically to fine luminance and color changes. This helps motivate subpixel filtering, but is not a fixed acuity limit across colors, displays, and viewing conditions.

Subpixel rendering can use the individual RGB elements to improve horizontal edge placement on compatible panels. This can provide up to three addressable subpixel positions per pixel in the idealized stripe model, but it does not turn the panel into a general-purpose display with three times the horizontal resolution. Filtering, viewing conditions, color fringing, and display layout affect the result.

---

### Why Unfiltered Subpixel Coverages Can Cause Color Fringing

What happens if we take the $3\times$ horizontally oversampled coverage values $(\alpha_{3i-1}, \alpha_{3i}, \alpha_{3i+1})$ and map them directly to the $(R, G, B)$ subpixel alpha channels?

An idealized example illustrates why separate channel coverages can produce color fringing. For black text $(0,0,0)$ on white $(1,1,1)$, if a very narrow vertical edge covers only the red subpixel of pixel $i$, so $(\alpha_R,\alpha_G,\alpha_B)=(1,0,0)$, independent per-channel compositing gives $(R,G,B)=(0,1,1)$ at that pixel. Covering only the blue subpixel gives $(1,1,0)$. These limiting examples are not a prediction for a complete glyph: real coverages are often fractional, and renderers may filter them or apply other color processing. Because the RGB elements are at different horizontal positions, unfiltered channel coverages can differ around an edge and appear as colored fringes.

### Example: FreeType’s Configurable LCD Filters

LCD filters trade edge sharpness against color fringing. They are implementation choices, not a universal ClearType kernel. FreeType offers configurable LCD filters; its default five-tap filter uses coefficients $\frac{1}{256}[8, 77, 86, 77, 8]$. The selected filter and display layout affect the result.

---

### Color Compositing and the sRGB Transfer Function

For physically meaningful compositing, apply coverage to linear-light color values, then encode the result for display. sRGB uses a piecewise transfer function; a power law with $\gamma\approx2.2$ is only an approximation.

$$L_{\text{physical}} = V_{\text{sRGB}}^{\gamma}, \qquad V_{\text{sRGB}} = L_{\text{physical}}^{1/\gamma} \qquad (\gamma \approx 2.2)$$

If encoded sRGB values are blended directly, the result generally differs from blending the corresponding linear-light values:

$$V_{\text{naive}} = \alpha\,V_{\text{fg}} + (1 - \alpha)\,V_{\text{bg}} \qquad (\text{WRONG: Non-linear sRGB blending!})$$

then an edge pixel with $\alpha = 0.50$ between black ($0$) and white ($1$) produces code value $V_{\text{naive}} = 0.50$ (`128` in 8-bit). Under the approximate power-law model, this corresponds to luminance below $50\%$:

$$L = (0.50)^{2.2} \approx 0.2176 \quad (21.8\%\text{ brightness instead of } 50\%!)$$

For example, blending black and white at $\alpha=0.5$ in linear light gives a linear intensity of $0.5$, which encodes to an sRGB value of about $0.735$. Directly averaging the encoded sRGB values gives $0.5$. The visible effect depends on the display, colors, and rendering pipeline; it does not imply one universal text-weight change.

The same principle applies channel by channel in LCD subpixel compositing, using each filtered subpixel coverage:

$$C_{\text{out}, c} = T_{\text{sRGB}}\!\left( \alpha_c T_{\text{sRGB}}^{-1}(C_{\text{fg},c}) + (1-\alpha_c)T_{\text{sRGB}}^{-1}(C_{\text{bg},c}) \right), \quad c\in\{R,G,B\}$$

---

## 6. The GPU Era: Signed Distance Fields (SDF), Multi-Channel SDF (`msdfgen`), and Direct GPU Bézier Shaders (`Slug`)

GPU rendering techniques offer alternatives when text is transformed or displayed across a range of sizes. A cached bitmap may need rerasterization when its size changes, while sampled distance fields and direct vector rendering have their own resolution, quality, and performance trade-offs.

### Chris Green's Valve Paper (SIGGRAPH 2007): Single-Channel Signed Distance Fields (SDF)

In 2007, <strong>Chris Green</strong> at Valve Corporation introduced <strong>Signed Distance Field (SDF)</strong> font rendering. Instead of storing pixel opacity $\alpha \in [0, 1]$ inside the font texture atlas, the offline generator stores the <strong>signed Euclidean distance $d(\mathbf{p})$</strong> from each texel center $\mathbf{p}$ to the nearest point on the vector glyph outline $\partial\Omega$:

$$d(\mathbf{p}) = \operatorname{sgn}(\mathbf{p}) \min_{\mathbf{q} \in \partial\Omega} \|\mathbf{p} - \mathbf{q}\|_2, \qquad \operatorname{sgn}(\mathbf{p}) = \begin{cases} +1 & \text{if } \mathbf{p} \in \Omega \text{ (inside)} \\ -1 & \text{if } \mathbf{p} \notin \Omega \text{ (outside)} \end{cases}$$

Why can storing distance $d$ instead of opacity $\alpha$ remain useful when a glyph is scaled?
For an isolated straight edge, signed distance varies linearly and bilinear interpolation can reproduce that field within a texel region. Around corners and curved boundaries, a finite-resolution SDF only approximates the underlying distance field; magnification cannot recover details that were not represented in the texture.

In the fragment shader, screen-space partial derivatives `fwidth(d) = |ddx(d)| + |ddy(d)|` convert the interpolated distance directly into screen pixels for crisp analytical antialiasing:

$$w = 0.5\,\operatorname{fwidth}(d), \qquad \alpha = \operatorname{smoothstep}(-w,+w,d)$$

A distance field can also support effects such as outlines, weight adjustments, or shadows in a shader. These effects have computation and quality costs, and their appearance depends on the field’s resolution and range.

---

### Viktor Chlumský's Multi-Channel SDF (`msdfgen`, 2015): Preserving Sharp Corners via $\operatorname{median}(r, g, b)$

At finite resolution, a single-channel SDF can lose corner definition under magnification, depending on the distance range, sampling, and reconstruction.
Outside a convex $90^\circ$ corner, the true Euclidean distance isolines form circular arcs centered on the corner vertex. Worse, when the GPU bilinearly interpolates a single scalar distance across the four texels surrounding a corner, it averages the two perpendicular edge half-planes, rounding off the apex of `"A"`, `"M"`, `"N"`, and sharp serifs.

In 2015, <strong>Viktor Chlumský</strong> presented <strong>Multi-Channel Signed Distance Fields (MSDF / `msdfgen`)</strong> in his Master's thesis as a method for improving corner reconstruction.
Instead of storing a single scalar distance, MSDF decomposes the glyph contour by <strong>coloring its edges with combinations of Red, Green, and Blue channels</strong> (typically Cyan `GB`, Magenta `RB`, and Yellow `RG`) such that <strong>whenever two edges meet at a sharp corner, they share one channel and differ in the other two</strong>.

Each texture channel $(R, G, B)$ stores the signed pseudo-distance to its assigned subset of edges (extending smoothly along the infinite tangent lines past the corner vertex). In the fragment shader, the GPU fetches the bilinearly interpolated $(r, g, b)$ triplet and evaluates the <strong>median of the three channels</strong>:

$$d_{\text{MSDF}} = \operatorname{median}(r, g, b) = \max\Bigl(\min(r, g),\; \min\bigl(\max(r, g),\; b\bigr)\Bigr)$$

Why can $\operatorname{median}(r, g, b)$ preserve corners better than a single-channel SDF?
The median combines channel samples to retain more information about nearby contour edges than a single scalar field. This often keeps sharp corners better defined after interpolation, but it is a reconstruction method with finite-resolution and edge-coloring limitations, not an exact recovery for every shape. The `msdfgen` project includes error-correction routines because interpolation can produce artifacts.

---

### Direct GPU Bézier Evaluation: Eric Lengyel's `Slug` and Raph Levien's `Vello`

MSDF quality depends on atlas resolution, distance range, edge coloring, and shape complexity. Dense features can require more texels or careful configuration; there is no single per-texel Nyquist rule that predicts all failures.

Eric Lengyel's <strong>`Slug`</strong> renders vector outlines directly on the GPU without a precomputed glyph texture atlas; its published paper and reference shaders describe its own curve processing and numerical safeguards. <strong>Vello</strong> is a separate 2D rendering project with CPU, GPU, and experimental compute-renderer implementations. They use different architectures, and neither provides a general guarantee of artifact-free output at every scale, perspective, or workload.

| Rendering Architecture | Core Representation | 3D / Zoom / Rotation | Crispness at $10\text{–}14\,\text{px}$ | Complex CJK Scalability | Representative Engines |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>CPU rasterization with hinting</strong> | Rasterized glyphs, sometimes cached by size | May need rerasterization or another representation after scaling | Hinting can target small text; results depend on font and settings | Cache and renderer dependent | FreeType, DirectWrite, CoreText |
| <strong>Single-channel SDF</strong> | Sampled distance texture | Efficient scaling within the represented distance field; corners/details can degrade | Hinting is separate from the field | Dense details may require higher resolution | Valve-style SDF implementations |
| <strong>MSDF</strong> | Multi-channel sampled distance texture | Often preserves corners better than single-channel SDF; finite-resolution limits remain | Depends on atlas and reconstruction settings | Dense features may require more resolution | `msdfgen` and related renderers |
| <strong>Direct GPU vector rendering (`Slug`; Vello uses separate renderer designs)</strong> | Vector paths or renderer-specific intermediate data | Resolution-flexible; quality depends on method and workload | Depends on hinting, filtering, and target size | Avoids a fixed bitmap atlas in some designs; performance depends on scene and implementation | Eric Lengyel `Slug`; Linebender Vello |

---

## 7. Conclusion: A Rendering Pipeline with Many Trade-offs

Small-text rendering combines curve representation, fill rules, coverage estimation, optional hinting, filtering, color management, and display characteristics. The exact choices and visual results vary across typefaces and rendering systems.
- <strong>Bernstein basis polynomials</strong> and <strong>De Casteljau's subdivision</strong> represent scalable curves that lie within the convex hulls of their control points;
- <strong>Winding rules</strong> classify filled regions, while scanline accumulators can estimate pixel coverage for a chosen outline approximation;
- <strong>Optional TrueType instructions</strong> can adjust outlines in a compatible interpreter; not every font provides them and not every renderer uses them;
- <strong>LCD subpixel filtering</strong> can improve horizontal edge placement on compatible RGB-stripe panels; linear-light compositing is one color-management consideration, with the transfer function and pipeline depending on the renderer;
- <strong>GPU techniques such as MSDF and direct outline rendering</strong> offer different trade-offs in texture use, scaling, and reconstruction quality;

Text rendering is a combination of geometry, sampling, typography, and implementation choices. Understanding those trade-offs helps explain why the same text can look different across sizes, displays, and software.

## References
- [OpenType: Comparison of `glyf`, `CFF`, and `CFF2`](https://learn.microsoft.com/en-us/typography/opentype/spec/glyphformatcomparison)
- [Microsoft OpenType: TrueType fundamentals](https://learn.microsoft.com/en-us/typography/opentype/spec/ttch01)
- [Microsoft: ClearType antialiasing and supported LCD layouts](https://learn.microsoft.com/en-us/windows/win32/gdi/cleartype-antialiasing)
- [FreeType API: LCD subpixel rendering and filter weights](https://freetype.org/freetype2/docs/reference/ft2-lcd_rendering.html)
- [Chlumský, Sloup, and Šimeček: Improved Corners with Multi-Channel Signed Distance Fields (2018)](https://dcgi.fel.cvut.cz/en/publications/2018/sloup-cgf-msdf/)
- [Lengyel: GPU-Centered Font Rendering Directly from Glyph Outlines (JCGT, 2017)](https://jcgt.org/published/0006/02/02/)
- [Lengyel: A Decade of Slug (2026)](https://terathon.com/blog/decade-slug.html)
- [Vello renderer architecture](https://github.com/linebender/vello/blob/main/ARCHITECTURE.md)
- [W3C CSS Color 4: sRGB and linear-light color](https://www.w3.org/TR/css-color-4/)
- [Khronos: GLSL `smoothstep` definition](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.1.20.pdf)

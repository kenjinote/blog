---
title: "Eigenvalues and Eigenvectors: Special Vectors That Don't Change Direction Under Matrix Transformations and Their Applications"
description: "A detailed explanation of eigenvalues and eigenvectors, one of the most important concepts in linear algebra, from their geometric meaning and specific calculation methods to applications in machine learning and physics. We aim for an intuitive understanding with Python implementation examples."
slug: "eigenvalues-and-eigenvectors"
date: "2026-09-20T14:40:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "eigenvalue", "eigenvector", "math", "machine-learning", "python", "data-science"]
---

## Introduction

When learning linear algebra, the first hurdles many people face might be "matrix multiplication" or "determinants". However, beyond those lies the true source of linear algebra's immense power in modern science and engineering: **eigenvalues** and **eigenvectors**.

From dimensionality reduction (PCA) and PageRank to structural vibration analysis and quantum mechanics, eigenvalues and eigenvectors are used in many fields. The matrices or operators and their interpretation differ by application.

In this article, our goal is not just to follow the math formulas but to intuitively understand their "geometric meaning". We will comprehensively explain everything from practical calculation methods to real-world applications.

## Linear Transformations and Geometric Intuition

To understand eigenvalues and eigenvectors, you first need to shift your perspective on "what a matrix is". A matrix is not just a grid of numbers. It is a **transformation** in space.

The operation $A\mathbf{v}$, where you multiply a vector $\mathbf{v}$ by a matrix $A$, means transforming the vector $\mathbf{v}$ into a new vector $\mathbf{v}'$.

$$ \mathbf{v}' = A\mathbf{v} $$

An eigenvector is nonzero and remains in the same one-dimensional subspace after transformation. Even a real matrix can have complex eigenvalues and eigenvectors, with no corresponding real eigenvector. The eigenvalue is the scale factor along the invariant line; a negative value reverses direction.

Geometrically, when performing a linear transformation that stretches or rotates space, it is nothing more than the process of finding vectors that stay on the exact same line before and after the transformation.

```mermaid
graph LR
    A["Input vector v"] -->|"Transformation by matrix A"| B["Output vector Av"]
    C["Eigenvector x"] -->|"Transformation by matrix A"| D["Output vector Ax = λx"]
    style C stroke:#ff9900,stroke-width:2px
    style D stroke:#ff9900,stroke-width:2px
```

## Definition of [Eigenvalues and Eigenvectors](https://kenji.blog/en/p/eigenvalues-and-eigenvectors/) and Mathematical Background

Mathematically, for a square matrix $A$, if there exists a non-zero vector $\mathbf{v}$ and a scalar $\lambda$ that satisfy the following condition, $\mathbf{v}$ is called an **eigenvector** of matrix $A$, and $\lambda$ is called an **eigenvalue**.

$$ A\mathbf{v} = \lambda \mathbf{v} $$

What is important here is that the left side is a "product of a matrix and a vector", while the right side is a "product of a scalar and a vector". The complex multi-dimensional transformation by the matrix is reduced to a simple scalar multiplication (1D scaling) for specific directions (eigenvectors).

Let's rewrite this equation. Let $I$ be the identity matrix, so we can write $\mathbf{v} = I\mathbf{v}$:

$$ A\mathbf{v} = \lambda I\mathbf{v} $$
$$ A\mathbf{v} - \lambda I\mathbf{v} = \mathbf{0} $$
$$ (A - \lambda I)\mathbf{v} = \mathbf{0} $$

The necessary and sufficient condition for a non-zero vector $\mathbf{v}$ to satisfy this equation is that the matrix $(A - \lambda I)$ does not have an inverse, meaning its determinant must be zero.

$$ \det(A - \lambda I) = 0 $$

This is called the **Characteristic Equation**.

## Characteristic Equation and Specific Calculation Steps

Now, let's calculate the eigenvalues and eigenvectors by hand using a specific $2 \times 2$ matrix. This is a very common step in linear algebra exams.

As an example, consider the following matrix $A$:

$$
A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}
$$

### Step 1: Calculating the Eigenvalues

First, we solve the characteristic equation $\det(A - \lambda I) = 0$ to find the eigenvalues $\lambda$.

$$
A - \lambda I = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix} - \begin{pmatrix} \lambda & 0 \\ 0 & \lambda \end{pmatrix} = \begin{pmatrix} 4-\lambda & 1 \\ 2 & 3-\lambda \end{pmatrix}
$$

We calculate the determinant:

$$
\det(A - \lambda I) = (4-\lambda)(3-\lambda) - (1)(2) = (\lambda^2 - 7\lambda + 12) - 2 = \lambda^2 - 7\lambda + 10
$$

We set this to zero:

$$
\lambda^2 - 7\lambda + 10 = 0
$$

By factoring it out:

$$
(\lambda - 2)(\lambda - 5) = 0
$$

Therefore, the eigenvalues are $\lambda_1 = 2$ and $\lambda_2 = 5$.

### Step 2: Calculating the Eigenvectors

For each eigenvalue, we find the eigenvector. We solve $(A - \lambda I)\mathbf{v} = \mathbf{0}$. Let $\mathbf{v} = \begin{pmatrix} x \\ y \end{pmatrix}$.

**Case 1: When the eigenvalue is 2**

$$
(A - 2I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

This gives us the equation $2x + y = 0$. Since $y = -2x$, the eigenvector can be written as $\begin{pmatrix} c \\ -2c \end{pmatrix}$ using a constant $c$. Taking the simplest form by setting $x = 1$:

$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ -2 \end{pmatrix}
$$

**Case 2: When the eigenvalue is 5**

$$
(A - 5I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

This gives $-x + y = 0$, meaning $x = y$. Choosing a simple integer ratio as before, one of the eigenvectors is:

$$
\mathbf{v}_2 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}
$$

Now, we have found all the eigenvalues and eigenvectors for matrix $A$.

## Calculating [Eigenvalues and Eigenvectors](https://kenji.blog/en/p/eigenvalues-and-eigenvectors/) with Python

In modern practical work, you never calculate the eigenvalues of large matrices by hand. Using NumPy, a numerical computation library in Python, you can calculate them in just a few lines.

```python
import numpy as np

# Definition of matrix A
A = np.array([[4, 1],
              [2, 3]])

# Calculate eigenvalues and eigenvectors
eigenvalues, eigenvectors = np.linalg.eig(A)

print("Eigenvalues:", eigenvalues)
print("Eigenvectors:\n", eigenvectors)

# Output example:
# Eigenvalues: [5. 2.]
# Eigenvectors:
#  [[ 0.70710678 -0.4472136 ]
#   [ 0.70710678  0.89442719]]
```

NumPy’s `np.linalg.eig` returns eigenvalues and a matrix whose columns are the corresponding normalized right eigenvectors. The order is not guaranteed, so pair each value with the column at the same index. Any nonzero scalar multiple spans the same eigenspace, so signs and scales may differ from a hand calculation.

## Matrix Diagonalization and Its Powerful Benefits

One of the most important applications of eigenvalues and eigenvectors is **matrix [diagonalization](/en/p/diagonalization-and-jordan-normal-form/)**. Diagonalization writes a matrix in terms of a diagonal matrix and an invertible eigenvector matrix when it has n linearly independent eigenvectors. Not every square matrix is diagonalizable. For this example,

The factorization $A=PDP^{-1}$ holds only when $A$ is diagonalizable, meaning an $n\times n$ matrix has $n$ linearly independent eigenvectors.

$$ A = P D P^{-1} $$

Here, $P$ is a matrix with the eigenvectors arranged as column vectors, and $D$ is a diagonal matrix with the corresponding eigenvalues on its diagonal.

Using our previous example:

$$
P = \begin{pmatrix} 1 & 1 \\ -2 & 1 \end{pmatrix}, \quad D = \begin{pmatrix} 2 & 0 \\ 0 & 5 \end{pmatrix}
$$

Why is this [diagonalization](/en/p/diagonalization-and-jordan-normal-form/) so important? Because **it makes calculating matrix powers dramatically easier**.

For instance, suppose you want to calculate $A$ to the power of 100. Calculating $A^{100}$ directly is an enormous amount of computation. However, using [diagonalization](/en/p/diagonalization-and-jordan-normal-form/):

$$
A^{100} = (P D P^{-1})(P D P^{-1}) \dots (P D P^{-1}) = P D^{100} P^{-1}
$$

All the intermediate $P^{-1}P$ pairs become the identity matrix $I$ and cancel out, reducing it to a very simple equation. Raising the diagonal matrix $D$ to a power simply requires raising its diagonal elements to that power:

$$
D^{100} = \begin{pmatrix} 2^{100} & 0 \\ 0 & 5^{100} \end{pmatrix}
$$

This property is an indispensable technique when predicting long-term states in probability models like [Markov chains](/en/p/markov-chain/), when solving systems of differential equations, or even when finding the general term of the [Fibonacci](https://kenji.blog/en/p/fibonacci/) sequence.

## Real-World Applications of [Eigenvalues and Eigenvectors](https://kenji.blog/en/p/eigenvalues-and-eigenvectors/)

We have looked at the mathematical aspects so far, but these concepts serve as the engines that solve various real-world problems.

### 1. Principal Component Analysis (PCA) and Data Science

In the fields of machine learning and data science, there is a technique called **Principal Component Analysis (PCA)** which compresses high-dimensional data (for example, image data with hundreds of pixels or large amounts of user behavior history) into a lower dimension that can be analyzed.

In PCA, the usual procedure examines the covariance matrix of centered data, which is real symmetric. Its eigenvectors give principal directions and its eigenvalues give the variance along those directions. Components are selected in decreasing eigenvalue order. Feature scale affects the result, so whether to standardize features depends on the application.
- **Eigenvector**: Represents the direction of the "new axis (principal component)" where the data's variance is maximized.
- **Eigenvalue**: Represents the amount of variance (amount of information) of the data along that new axis.

By selecting the eigenvectors in descending order of their eigenvalues, we can reduce the dimensions of the data while minimizing information loss. This enables data visualization, speeds up the training of machine learning models, and removes noise.

```mermaid
flowchart TD
    A["High-dimensional dataset"] --> B["Data centering"]
    B --> C["Calculation of covariance matrix"]
    C --> D["Calculation of eigenvalues and eigenvectors"]
    D --> E["Sort eigenvalues in descending order"]
    E --> F["Extract the top k eigenvectors"]
    F --> G["Data transformation to the new low-dimensional space"]
```

### 2. Google's PageRank Algorithm

During the dawn of the internet, the algorithm that propelled Google's search engine to the top of the world was **PageRank**. It represented the link structure between web pages as a massive matrix and mathematically modeled the idea that "pages linked from important pages are also important."

PageRank is the stationary distribution of a probability transition matrix (the Google matrix), adjusted to handle dangling nodes and include damping (teleportation); it is not simply the raw link matrix. Under this model, the PageRank vector is a probability eigenvector for eigenvalue 1 and can be approximated by iteration.

### 3. Quantum Mechanics and Physical Systems

In the realm of physics, especially in quantum mechanics, observable physical quantities (such as energy and momentum) are represented as "Hermitian operators (matrices)". For an ideal projective measurement of an observable with a discrete spectrum, possible outcomes are its eigenvalues. With a degenerate eigenvalue, the post-measurement state lies in the corresponding eigenspace and need not be one particular eigenvector. Some observables have continuous spectra.

The famous Schrödinger equation:

$$ \hat{H}\psi = E\psi $$

This is the time-independent Schrödinger equation, an eigenvalue problem for the Hamiltonian $\hat{H}$. For a discrete eigenstate, $E$ is the energy eigenvalue and $\psi$ is its state. The full Schrödinger equation also includes time-dependent forms that are not simply this eigenvalue problem.

For undamped free vibration of a structure, one solves a generalized eigenvalue problem such as $K\phi=\omega^2M\phi$, with stiffness matrix $K$ and mass matrix $M$. The eigenvalues are squared natural angular frequencies, and eigenvectors are mode shapes. Frequency and resonance assessments also depend on units, damping, and forcing.

## Scope and Application Notes

The existence and properties of eigenvalues and eigenvectors depend on whether the vector space is real or complex. A matrix is diagonalizable only if it has as many linearly independent eigenvectors as its dimension. PCA usually uses the symmetric covariance matrix of centered data; whether to standardize depends on feature scales. PageRank is the stationary distribution of a probability transition matrix with damping and dangling-node handling, not the raw link matrix.

For ideal projective measurements with discrete outcomes, results are eigenvalues, but a degenerate outcome leaves the state in its eigenspace and not necessarily in one eigenvector. Undamped structural vibration commonly solves $K\phi=\omega^2 M\phi$, so the eigenvalues are squared natural angular frequencies. NumPy does not guarantee eigenvalue order; match each value with the eigenvector in the same column.

## Conclusion

At first glance, eigenvalues and eigenvectors might seem like abstract mathematical puzzles. Geometrically, however, it is the operation of extracting the "essential axes that never change amidst complex transformations by matrices", and its applications range widely across computer science, data science, theoretical physics, and mechanical engineering.

- **Eigenvector**: The essential direction or mode of a system that does not change its orientation after a transformation.
- **Eigenvalue**: The scale factor (importance, energy, frequency, etc.) representing how much that direction is expanded or contracted by the transformation.

By keeping this intuitive image in mind, you will come to see that linear algebra is not just a list of calculation rules, but an extremely powerful language for simply describing our complex world and uncovering its hidden structures. When learning more advanced mathematics or machine learning algorithms, these fundamental concepts will become your most reliable weapons.

## References

- [MIT OpenCourseWare: Diagonalization and powers of A](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-22-diagonalization-and-powers-of-a/)
- [NumPy: numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html)
- [scikit-learn: PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [Cornell: PageRank algorithm](https://pi.math.cornell.edu/~mec/Winter2009/RalucaRemus/Lecture3/lecture3.html)
- [MIT OpenCourseWare: Frequencies and mode shapes](https://ocw.mit.edu/courses/res-2-002-finite-element-procedures-for-solids-and-structures-spring-2010/resources/lecture-12/)
- [University of Glasgow: Introduction to Quantum Information](https://www.gla.ac.uk/media/Media_344957_smxx.pdf)

---
title: "Diagonalisierung und Jordansche Normalform: Die ultimative Methode zur Vereinfachung komplexer Matrizen"
description: "Eine detaillierte Erklärung der Diagonalisierung in der linearen Algebra und der Jordanschen Normalform für nicht-diagonalisierbare Matrizen, einschließlich intuitiver Bedeutung und Anwendungen."
slug: "diagonalization-and-jordan-normal-form"
date: "2026-09-20T14:50:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "matrix", "eigenvalue", "jordan-normal-form"]
---

## Einführung

Eine große Hürde in der linearen Algebra ist die **Diagonalisierung** und die **Jordansche Normalform**. Matrizen beschreiben räumliche Transformationen, aber ihre Eigenschaften sind in ihrer ursprünglichen Form oft schwer zu erkennen. Dieser Artikel erklärt ausführlich, wie man komplexe Matrizen extrem vereinfacht und wie man mit Matrizen umgeht, die nicht diagonalisierbar sind.

## Was ist eine Matrix? Eine Perspektive als Transformation

Eine $n \times n$ Matrix $A$ stellt eine lineare Transformation dar. Diese Darstellung hängt von der gewählten "Basis" ab. Durch einen Basiswechsel kann dieselbe Transformation wesentlich einfacher dargestellt werden.

```mermaid
graph TD
    A["Matrix $A$ in der ursprünglichen Basis"] -->|"Basiswechselmatrix $P$"| B["Matrix $B = P^{-1}AP$ in der neuen Basis"]
    B -->|"Berechnung ausführen"| C["Ergebnis in der neuen Basis"]
    C -->|"Rücktransformation $P$"| D["Ergebnis in der ursprünglichen Basis"]
```

## Grundkonzepte der Diagonalisierung

### Intuitive Bedeutung

Eine Matrix $A$ ist diagonalisierbar, wenn die Transformation in einer geeigneten Basis nur eine "einfache Streckung entlang der Koordinatenachsen" ist. Scherungen verschwinden komplett.

### Mathematische Definition

Eine $n \times n$ Matrix $A$ ist diagonalisierbar, wenn eine invertierbare Matrix $P$ existiert, sodass:

$$
P^{-1} A P = D
$$

Die Diagonalelemente von $D$ sind die **Eigenwerte** $\lambda_i$ von $A$, und die Spalten von $P$ sind die **Eigenvektoren** $\mathbf{v}_i$.

Notwendige und hinreichende Bedingung: Eine $n \times n$ Matrix ist über dem betrachteten Körper genau dann diagonalisierbar, wenn sie $n$ linear unabhängige Eigenvektoren über diesem Körper besitzt.

## Berechnungsbeispiel der Diagonalisierung

### Beispiel einer 3x3 Matrix

Wir diagonalisieren:
$$
A = \begin{pmatrix}
4 & -1 & 6 \\
2 & 1 & 6 \\
2 & -1 & 8
\end{pmatrix}
$$

**Schritt 1: Eigenwerte berechnen**
Wir lösen die charakteristische Gleichung $\det(A - \lambda I) = 0$:

$$
\det \begin{pmatrix}
4-\lambda & -1 & 6 \\
2 & 1-\lambda & 6 \\
2 & -1 & 8-\lambda
\end{pmatrix} = -(\lambda-2)^2(\lambda-9)=0
$$

Die Eigenwerte sind daher $\lambda=2$ mit algebraischer Vielfachheit 2 und $\lambda=9$.

**Schritt 2: Eigenvektoren berechnen**
Für $\lambda = 2$:
$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} -3 \\ 0 \\ 1 \end{pmatrix}
$$
Für $\lambda = 9$:
$$
\mathbf{v}_3 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
$$

**Schritt 3: Diagonalisierung**
Mit $P = (\mathbf{v}_1 \ \mathbf{v}_2 \ \mathbf{v}_3)$ ergibt sich:
$$
P^{-1} A P = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 9
\end{pmatrix}
$$

## Warum gibt es nicht-diagonalisierbare Matrizen?

Nicht alle Matrizen haben $n$ linear unabhängige Eigenvektoren.
Die algebraische Vielfachheit ist die Vielfachheit eines Eigenwerts als Nullstelle des charakteristischen Polynoms; die geometrische Vielfachheit ist die Dimension des zugehörigen Eigenraums.
Es gilt:
$$
1 \leq \text{Geometrische Vielfachheit} \leq \text{Algebraische Vielfachheit}
$$
Wenn die geometrische Vielfachheit echt kleiner als die algebraische Vielfachheit ist, ist die Matrix **defekt** und nicht diagonalisierbar.

### Beispiel einer nicht diagonalisierbaren Matrix

$$
B = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}
$$

Der Eigenwert $\lambda=1$ hat algebraische Vielfachheit 2. Aus $(B-I)\mathbf{x}=\mathbf{0}$ folgt $x_2=0$, sodass nur Vielfache von $\mathbf{v}=(1,0)^T$ Eigenvektoren sind. Die geometrische Vielfachheit beträgt somit 1; $B$ ist nicht diagonalisierbar.

$$
(B-I)\mathbf{x}=\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}
$$

## Jordansche Normalform

Über den komplexen Zahlen (allgemeiner: wenn das charakteristische Polynom über dem Grundkörper in Linearfaktoren zerfällt) besitzt jede Matrix eine **Jordansche Normalform**, auch wenn sie nicht diagonalisierbar ist.

### Jordan-Blöcke
Ein Jordan-Block hat die Form:
$$
J_k(\lambda) = \begin{pmatrix}
\lambda & 1 & 0 & \cdots & 0 \\
0 & \lambda & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & 1 \\
0 & 0 & \cdots & 0 & \lambda
\end{pmatrix}
$$

### Hauptvektoren
Zur Konstruktion benötigt man **Hauptvektoren** (verallgemeinerte Eigenvektoren):
$$
(A - \lambda I)^k \mathbf{v} = \mathbf{0} \quad \text{und} \quad (A - \lambda I)^{k-1} \mathbf{v} \neq \mathbf{0}
$$

Vektoren einer Jordan-Kette erfüllen außerdem:

$$
(A-\lambda I)\mathbf{v}_k=\mathbf{v}_{k-1},\quad (A-\lambda I)\mathbf{v}_{k-1}=\mathbf{v}_{k-2},\quad \dots,\quad (A-\lambda I)\mathbf{v}_2=\mathbf{v}_1
$$

Dabei ist $\mathbf{v}_1$ ein gewöhnlicher Eigenvektor.

## Beispiel zur Herleitung der Jordanschen Normalform

Für die Matrix $B$ ist $\mathbf{v}_1=(1,0)^T$ ein Eigenvektor. Einen verallgemeinerten Eigenvektor finden wir aus $(B-I)\mathbf{v}_2=\mathbf{v}_1$:

$$
\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}
$$

Daraus folgt $y=1$, während $x$ beliebig ist. Mit $x=0$ erhalten wir $\mathbf{v}_2=(0,1)^T$. Für $P=(\mathbf{v}_1\ \mathbf{v}_2)=I$ gilt $P^{-1}BP=B$; die Matrix ist also bereits ein einzelner Jordan-Block.

## Anwendungen: Differentialgleichungen und Matrixexponential

### Definition der Matrixexponentialfunktion $e^{At}$

Die Lösung von $\frac{d\mathbf{x}}{dt} = A \mathbf{x}$ lautet $\mathbf{x}(t) = e^{At} \mathbf{x}(0)$. Die Matrixexponentialfunktion ist durch ihre Taylorreihe definiert:

$$
e^{At}=I+At+\frac{1}{2!}(At)^2+\frac{1}{3!}(At)^3+\cdots
$$

### Berechnung mit der Jordanschen Normalform

Ist $A=PDP^{-1}$ diagonalisierbar, gilt:
$$
e^{At} = P e^{Dt} P^{-1}
$$
Für einen Jordan-Block:
$$
e^{J_k(\lambda)t} = e^{\lambda t} \begin{pmatrix}
1 & t & \frac{t^2}{2!} & \cdots & \frac{t^{k-1}}{(k-1)!} \\
0 & 1 & t & \cdots & \frac{t^{k-2}}{(k-2)!} \\
\vdots & \vdots & \ddots & \ddots & \vdots \\
0 & 0 & \cdots & 1 & t \\
0 & 0 & \cdots & 0 & 1
\end{pmatrix}
$$
Damit werden säkulare Terme wie $te^{\lambda t}$ und $t^2e^{\lambda t}$ in Lösungen sichtbar, etwa im Zusammenhang mit Resonanz und kritischer Dämpfung.

## Cayley-Hamilton-Theorem und Minimalpolynom

Jede $n \times n$ Matrix $A$ erfüllt ihr charakteristisches Polynom $p(\lambda)=\det(\lambda I-A)$, also $p(A)=0$ (die Nullmatrix). Das ist das **Cayley-Hamilton-Theorem**.

Das **Minimalpolynom** $m(\lambda)$ ist das normierte Polynom kleinsten Grades mit $m(A)=0$. Wenn das charakteristische Polynom über dem Grundkörper in Linearfaktoren zerfällt, ist $A$ genau dann diagonalisierbar, wenn $m(\lambda)$ aus verschiedenen Linearfaktoren besteht. In der Jordanschen Normalform entspricht der Exponent von $(\lambda-\lambda_i)$ in $m$ der Größe des größten Jordan-Blocks zum Eigenwert $\lambda_i$.

## Unterschied zur [Singulärwertzerlegung (SVD)](https://kenji.blog/de/p/singular-value-decomposition/)

Die Diagonalisierung $A=PDP^{-1}$ gilt nur für quadratische Matrizen und ist nützlich bei Matrixpotenzen und Matrixexponentialfunktionen. Die [Singulärwertzerlegung](https://kenji.blog/de/p/singular-value-decomposition/) $A=U\Sigma V^*$ ist dagegen für jede $m\times n$ Matrix möglich. Über den komplexen Zahlen sind $U$ und $V$ unitär und $\Sigma$ ist rechteckig mit nichtnegativen Singulärwerten auf der Diagonale; für reelle Matrizen sind die Faktoren orthogonal und $V^*=V^T$. Die SVD kombiniert unitäre (im reellen Fall orthogonale) Basiswechsel mit Skalierung und wird etwa für Datenkompression und Pseudoinverse verwendet.

```mermaid
graph LR
    A["Beliebige Matrix $A$"] -->|"SVD"| B["$U \Sigma V^*$"]
    B -->|"Immer zerlegbar"| C["Datenkompression"]
    D["Quadratische Matrix $A$"] -->|"Diagonalisierung"| E["$P D P^{-1}$"]
    E -->|"Ideal für Iterationen"| F["Dynamische Systeme"]
```

## Anwendungen auf dynamische Systeme und [Markov-Ketten](https://kenji.blog/de/p/markov-chain/)

Für ein diskretes dynamisches System mit Zustand $\mathbf{x}_{k+1}=A\mathbf{x}_k$ gilt nach $k$ Schritten $\mathbf{x}_k=A^k\mathbf{x}_0$. Ist $A=PDP^{-1}$ diagonalisierbar, dann:

$$
A^k=PD^kP^{-1}
$$

Die Diagonaleinträge von $D^k$ erhält man durch Potenzieren der Eigenwerte. Deren Beträge und die Vielfachheiten der Eigenwerte auf dem Einheitskreis helfen, das Langzeitverhalten zu analysieren. Bei stochastischen Prozessen wie PageRank sind Eigenvektoren und Iterationsverfahren nützlich; die Implementierung erfordert jedoch keine Diagonalisierung.

## Bedeutung der Diagonalisierung in der Quantenmechanik

Physikalische Observablen werden in der Quantenmechanik durch hermitesche Matrizen dargestellt. Sie haben reelle Eigenwerte und lassen sich unitär diagonalisieren. Die Diagonalisierung des Hamilton-Operators findet die Energieeigenzustände des Systems.

## Steuerbarkeit und Beobachtbarkeit in der modernen Regelungstheorie

Ein lineares zeitinvariantes System (LTI-System) lässt sich im Zustandsraum so schreiben:

$$
\frac{d\mathbf{x}}{dt}=A\mathbf{x}+B\mathbf{u}
$$
$$
\mathbf{y}=C\mathbf{x}+D\mathbf{u}
$$

Ist $A$ diagonalisierbar, stellt ein Basiswechsel das System in unabhängigen Moden dar. Bei einem defekten System in Jordanscher Normalform bleibt die Kopplung innerhalb der Jordan-Ketten bestehen. Die Modendarstellung hilft zu untersuchen, welche Eingänge welche Moden beeinflussen (**Steuerbarkeit**) und welche Moden am Ausgang beobachtbar sind (**Beobachtbarkeit**).

## Programmierung

Das folgende Python-Beispiel berechnet Eigenwerte und die komplexe Schur-Zerlegung einer reellen Matrix:
```python
import numpy as np
from scipy.linalg import schur, eigvals

# Reelle 4x4-Matrix
A = np.array([[5, 4, 2, 1],
              [0, 1, -1, -1],
              [-1, -1, 3, 0],
              [1, 1, -1, 2]])

# Eigenwerte
eigenvalues = eigvals(A)
print("Eigenwerte:", eigenvalues)

# In der komplexen Schur-Form ist Z unitär und T obere Dreiecksmatrix.
# Numerisch wird die Schur-Zerlegung oft der Jordan-Berechnung vorgezogen.
T, Z = schur(A, output='complex')
print("Obere Dreiecksmatrix T:")
print(np.round(T, 4))
```

## Fazit

[Diagonalisierung und Jordansche Normalform](https://kenji.blog/de/p/diagonalization-and-jordan-normal-form/) sind unverzichtbare Werkzeuge der modernen Mathematik und spielen in fast allen quantitativen Disziplinen eine Schlüsselrolle.

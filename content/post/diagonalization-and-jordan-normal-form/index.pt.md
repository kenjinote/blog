---
title: "Diagonalização e Forma Canônica de Jordan: O método definitivo para simplificar matrizes complexas"
description: "Uma explicação detalhada sobre a diagonalização em álgebra linear e a forma canônica de Jordan para matrizes não diagonalizáveis, cobrindo intuição, teoria e aplicações."
slug: "diagonalization-and-jordan-normal-form"
date: "2026-09-20T14:50:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "matrix", "eigenvalue", "jordan-normal-form"]
---

## Introdução

Ao estudar álgebra linear, um dos grandes obstáculos é a **diagonalização** e a **forma canônica de Jordan**. Matrizes são ferramentas poderosas para descrever transformações espaciais, mas entender suas propriedades pode ser difícil. Este artigo explica como simplificar matrizes complexas e o que fazer quando não podem ser diagonalizadas.

## O que é uma Matriz: Uma Perspectiva de Transformação

Uma matriz $A$ representa uma transformação linear, dependendo da "base" escolhida. Ao escolher uma nova base apropriada, a transformação torna-se muito mais simples.

```mermaid
graph TD
    A["Matriz $A$ na base original"] -->|"Matriz de mudança de base $P$"| B["Matriz $B = P^{-1}AP$ na nova base"]
    B -->|"Execução do cálculo"| C["Resultado na nova base"]
    C -->|"Transformação inversa $P$"| D["Resultado na base original"]
```

## Conceitos Básicos de Diagonalização

### Entendimento Intuitivo

Uma matriz $A$ é diagonalizável se, em uma nova base, a transformação for apenas "alongamento e compressão" ao longo dos eixos, sem cisalhamento.

### Definição Matemática

Uma matriz $A$ é diagonalizável se existir $P$ invertível tal que:

$$
P^{-1} A P = D
$$

Onde os elementos de $D$ são os **autovalores** $\lambda_i$, e as colunas de $P$ são os **autovetores** $\mathbf{v}_i$.

Uma condição necessária e suficiente é que $A$ tenha $n$ autovetores linearmente independentes sobre o corpo considerado.

## Exemplo de Cálculo

### Exemplo de Matriz 3x3

$$
A = \begin{pmatrix}
4 & -1 & 6 \\
2 & 1 & 6 \\
2 & -1 & 8
\end{pmatrix}
$$

**Passo 1: Autovalores**
Resolvemos a equação característica:

$$
\det\begin{pmatrix}4-\lambda&-1&6\\2&1-\lambda&6\\2&-1&8-\lambda\end{pmatrix}=-(\lambda-2)^2(\lambda-9)=0
$$

As raízes são $\lambda=2$, com multiplicidade algébrica 2, e $\lambda=9$.

**Passo 2: Autovetores**
Para $\lambda = 2$:
$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} -3 \\ 0 \\ 1 \end{pmatrix}
$$
Para $\lambda = 9$:
$$
\mathbf{v}_3 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
$$

**Passo 3: Diagonalização**
$$
P^{-1} A P = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 9
\end{pmatrix}
$$

## Por que existem matrizes não diagonalizáveis?

A relação matemática entre multiplicidades é:
$$
1 \leq \text{Multiplicidade geométrica} \leq \text{Multiplicidade algébrica}
$$
Se a multiplicidade geométrica for menor, a matriz não possui autovetores suficientes. É chamada de **matriz defectiva**.

A multiplicidade algébrica é a multiplicidade da raiz no polinômio característico; a geométrica é a dimensão do autoespaço correspondente.

### Exemplo de matriz não diagonalizável

$$
B=\begin{pmatrix}1&1\\0&1\end{pmatrix}
$$

O autovalor $\lambda=1$ tem multiplicidade algébrica 2. De $(B-I)\mathbf{x}=\mathbf{0}$ segue $x_2=0$, portanto os autovetores são múltiplos de $(1,0)^T$ e a multiplicidade geométrica é 1.

## A Forma Canônica de Jordan

Sobre os complexos (ou quando o polinômio característico se decompõe em fatores lineares no corpo base), a **Forma Canônica de Jordan** fornece uma forma semelhante padrão, inclusive para matrizes não diagonalizáveis.

### Blocos de Jordan
$$
J_k(\lambda) = \begin{pmatrix}
\lambda & 1 & 0 & \cdots & 0 \\
0 & \lambda & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & 1 \\
0 & 0 & \cdots & 0 & \lambda
\end{pmatrix}
$$

### Autovetores Generalizados
Um vetor $\mathbf{v}$ que satisfaz:
$$
(A - \lambda I)^k \mathbf{v} = \mathbf{0} \quad \text{e} \quad (A - \lambda I)^{k-1} \mathbf{v} \neq \mathbf{0}
$$

Os vetores de uma cadeia de Jordan também satisfazem:

$$
(A-\lambda I)\mathbf{v}_k=\mathbf{v}_{k-1},\quad (A-\lambda I)\mathbf{v}_{k-1}=\mathbf{v}_{k-2},\quad \dots,\quad (A-\lambda I)\mathbf{v}_2=\mathbf{v}_1
$$

Aqui, $\mathbf{v}_1$ é um autovetor comum.

## Exemplo de derivação da forma de Jordan

Para a matriz $B$, tome $\mathbf{v}_1=(1,0)^T$. Um autovetor generalizado $\mathbf{v}_2$ satisfaz $(B-I)\mathbf{v}_2=\mathbf{v}_1$:

$$
\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}
$$

Isso dá $y=1$, com $x$ arbitrário. Escolhendo $x=0$, temos $\mathbf{v}_2=(0,1)^T$. Para $P=(\mathbf{v}_1\ \mathbf{v}_2)=I$, vale $P^{-1}BP=B$; $B$ já é um único bloco de Jordan.

## Aplicações: Equações Diferenciais e Exponencial de Matrizes

A solução de $\frac{d\mathbf{x}}{dt}=A\mathbf{x}$ é $\mathbf{x}(t)=e^{At}\mathbf{x}(0)$. A exponencial de matrizes é definida pela série de Taylor:

$$
e^{At}=I+At+\frac{1}{2!}(At)^2+\frac{1}{3!}(At)^3+\cdots
$$

Se $A=PDP^{-1}$, então:
$$
e^{At} = P e^{Dt} P^{-1}
$$

Para um bloco de Jordan $J_k(\lambda)$:

$$
e^{J_k(\lambda)t}=e^{\lambda t}\begin{pmatrix}
1&t&\frac{t^2}{2!}&\cdots&\frac{t^{k-1}}{(k-1)!}\\
0&1&t&\cdots&\frac{t^{k-2}}{(k-2)!}\\
\vdots&\vdots&\ddots&\ddots&\vdots\\
0&0&\cdots&1&t\\
0&0&\cdots&0&1
\end{pmatrix}
$$

Isso explica o aparecimento de termos seculares como $te^{\lambda t}$ e $t^2e^{\lambda t}$ em soluções, por exemplo em fenômenos de ressonância e amortecimento crítico.

## [Teorema de Cayley-Hamilton](https://kenji.blog/pt/p/cayley-hamilton-theorem/) e Polinômio Mínimo

Toda matriz quadrada $A$ satisfaz seu polinômio característico $p(\lambda)=\det(\lambda I-A)$, ou seja, $p(A)=0$ (a matriz nula). Esse é o **[Teorema de Cayley-Hamilton](https://kenji.blog/pt/p/cayley-hamilton-theorem/)**.

O **polinômio mínimo** $m(\lambda)$ é o polinômio mônico de menor grau para o qual $m(A)=0$. Quando o polinômio característico se decompõe em fatores lineares no corpo base, $A$ é diagonalizável se, e somente se, $m$ é produto de fatores lineares distintos. Na forma de Jordan, o expoente de $(\lambda-\lambda_i)$ em $m$ é igual ao tamanho do maior bloco associado a $\lambda_i$.

## Diferença da [Decomposição em Valores Singulares (SVD)](https://kenji.blog/pt/p/singular-value-decomposition/)

A diagonalização $A=PDP^{-1}$ se aplica apenas a matrizes quadradas e é útil para calcular potências e exponenciais. A [SVD](/pt/p/singular-value-decomposition/) $A=U\Sigma V^*$ se aplica a qualquer matriz $m\times n$. Sobre os complexos, $U$ e $V$ são unitárias e $\Sigma$ é retangular, com valores singulares não negativos na diagonal; para matrizes reais, os fatores são ortogonais e $V^*=V^T$. A SVD combina mudanças de base unitárias (ortogonais no caso real) e escalonamento, e é usada em compressão e pseudoinversas.

```mermaid
graph LR
    A["Matriz arbitrária $A$"] -->|"SVD"| B["$U \Sigma V^*$"]
    B -->|"Sempre decomponível"| C["Compressão de dados"]
    D["Matriz quadrada $A$"] -->|"Diagonalização"| E["$P D P^{-1}$"]
    E -->|"Ideal para iterações"| F["Sistemas Dinâmicos"]
```

## Aplicações em Sistemas Dinâmicos e [Cadeias de Markov](https://kenji.blog/pt/p/markov-chain/)

Para um sistema discreto $\mathbf{x}_{k+1}=A\mathbf{x}_k$, o estado após $k$ passos é $\mathbf{x}_k=A^k\mathbf{x}_0$. Se $A=PDP^{-1}$ for diagonalizável, então:

$$
A^k=PD^kP^{-1}
$$

Calculamos $D^k$ elevando cada autovalor à potência $k$. Os módulos dos autovalores e as multiplicidades daqueles no círculo unitário ajudam a analisar o comportamento de longo prazo. Em processos estocásticos como PageRank, análise espectral e iteração podem ser úteis, mas a implementação não exige diagonalizar a matriz.

## Significado da Diagonalização na Mecânica Quântica

Observáveis físicos são representados por matrizes hermitianas, que têm autovalores reais e podem ser diagonalizadas por uma matriz unitária. Diagonalizar o Hamiltoniano permite encontrar os autoestados de energia do sistema.

## Controlabilidade e Observabilidade na Teoria de Controle Moderna

Um sistema linear invariante no tempo (LTI) é escrito no espaço de estados como:

$$
\frac{d\mathbf{x}}{dt}=A\mathbf{x}+B\mathbf{u}
$$
$$
\mathbf{y}=C\mathbf{x}+D\mathbf{u}
$$

Se $A$ for diagonalizável, uma mudança de base o representa em modos independentes. Em um sistema defectivo escrito na forma de Jordan, permanece o acoplamento dentro de cada cadeia. Essa representação ajuda a analisar quais entradas afetam cada modo (**controlabilidade**) e quais modos são observáveis na saída (**observabilidade**).

## Programação

Exemplo em Python para calcular autovalores e a decomposição de Schur complexa de uma matriz real:
```python
import numpy as np
from scipy.linalg import schur, eigvals

# Matriz real 4x4
A = np.array([[5, 4, 2, 1],
              [0, 1, -1, -1],
              [-1, -1, 3, 0],
              [1, 1, -1, 2]])

# Autovalores
eigenvalues = eigvals(A)
print("Autovalores:", eigenvalues)

# Decomposição de Schur
# Na forma de Schur complexa, Z é unitária e T é triangular superior.
# Em cálculos numéricos, Schur costuma ser preferível ao cálculo da forma de Jordan.
T, Z = schur(A, output='complex')
print("Matriz T:")
print(np.round(T, 4))
```

## Conclusão

Entender esses métodos permite analisar o comportamento assintótico de sistemas dinâmicos e [cadeias de Markov](/pt/p/markov-chain/) no mundo real.

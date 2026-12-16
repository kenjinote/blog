---
title: "Autovalores e Autovetores: Vetores Especiais Que Não Mudam de Direção Sob Transformações Matriciais e Suas Aplicações"
description: "Uma explicação detalhada sobre autovalores e autovetores, um dos conceitos mais importantes da álgebra linear, desde o seu significado geométrico e métodos de cálculo específicos até aplicações em aprendizado de máquina e física. Inclui exemplos em Python para um entendimento intuitivo."
slug: "eigenvalues-and-eigenvectors"
date: "2026-09-20T14:40:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["álgebra-linear", "autovalor", "autovetor", "matemática", "aprendizado-de-máquina", "python", "ciência-de-dados"]
---

## Introdução

Ao aprender álgebra linear, os primeiros obstáculos que muitas pessoas enfrentam podem ser a "multiplicação de matrizes" ou os "determinantes". No entanto, além desses obstáculos está a verdadeira fonte do imenso poder da álgebra linear na ciência e engenharia modernas: os **autovalores** (Eigenvalues) e **autovetores** (Eigenvectors).

Desde a redução de dimensionalidade (PCA) no aprendizado de máquina e o algoritmo PageRank que impulsionou o mecanismo de busca do Google, até o projeto sísmico de edifícios e a equação de Schrödinger na mecânica quântica, autovalores e autovetores aparecem em toda parte.

O objetivo deste artigo não é apenas seguir as fórmulas matemáticas, mas entender intuitivamente o seu "significado geométrico". Explicaremos de forma abrangente tudo, desde os métodos de cálculo práticos até suas aplicações no mundo real.

## Transformações Lineares e Intuição Geométrica

Para entender autovalores e autovetores, primeiro você precisa mudar sua perspectiva sobre "o que é uma matriz". Uma matriz não é apenas uma grade de números. É um **transformador (Transformation)** no espaço.

A operação $A\mathbf{v}$, onde você multiplica um vetor $\mathbf{v}$ por uma matriz $A$, significa transformar o vetor $\mathbf{v}$ em um novo vetor $\mathbf{v}'$.

$$ \mathbf{v}' = A\mathbf{v} $$

Geralmente, quando você multiplica um vetor por uma matriz, sua "direção" e "magnitude" mudam. No entanto, não importa como todo o espaço seja distorcido, podem existir vetores especiais cuja **"direção não muda de forma alguma (ou inverte exatamente)"**. Esses são os **autovetores**. E o fator de escala que representa "o quanto foi esticado (ou encolhido)" pela transformação é o **autovalor**.

Geometricamente, ao realizar uma transformação linear que estica ou rotaciona o espaço, isso nada mais é do que o processo de encontrar vetores que permanecem exatamente na mesma linha antes e depois da transformação.

```mermaid
graph LR
    A["Vetor de entrada v"] -->|"Transformação pela matriz A"| B["Vetor de saída Av"]
    C["Autovetor x"] -->|"Transformação pela matriz A"| D["Vetor de saída Ax = λx"]
    style C stroke:#ff9900,stroke-width:2px
    style D stroke:#ff9900,stroke-width:2px
```

## Definição de [Autovalores e Autovetores](https://kenji.blog/pt/p/eigenvalues-and-eigenvectors/) e Contexto Matemático

Matematicamente, para uma matriz quadrada $A$, se existir um vetor não nulo $\mathbf{v}$ e um escalar $\lambda$ que satisfaçam a seguinte condição, $\mathbf{v}$ é chamado de **autovetor** da matriz $A$, e $\lambda$ é chamado de **autovalor**.

$$ A\mathbf{v} = \lambda \mathbf{v} $$

O importante aqui é que o lado esquerdo é um "produto de uma matriz e um vetor", enquanto o lado direito é o "produto de um escalar e um vetor". A transformação multidimensional complexa da matriz é reduzida a uma simples multiplicação escalar (escala 1D) para direções específicas (os autovetores).

Vamos reescrever esta equação. Seja $I$ a matriz identidade, então podemos escrever $\mathbf{v} = I\mathbf{v}$:

$$ A\mathbf{v} = \lambda I\mathbf{v} $$
$$ A\mathbf{v} - \lambda I\mathbf{v} = \mathbf{0} $$
$$ (A - \lambda I)\mathbf{v} = \mathbf{0} $$

A condição necessária e suficiente para que um vetor não nulo $\mathbf{v}$ satisfaça esta equação é que a matriz $(A - \lambda I)$ não possua inversa, o que significa que seu determinante deve ser zero.

$$ \det(A - \lambda I) = 0 $$

Isto é chamado de **Equação Característica (Characteristic Equation)**.

## Equação Característica e Passos de Cálculo Específicos

Agora, vamos calcular os autovalores e os autovetores à mão usando uma matriz específica de $2 \times 2$. Este é um passo muito comum em provas de álgebra linear.

Como exemplo, considere a seguinte matriz $A$:

$$
A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}
$$

### Passo 1: Calculando os Autovalores

Primeiro, resolvemos a equação característica $\det(A - \lambda I) = 0$ para encontrar os autovalores $\lambda$.

$$
A - \lambda I = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix} - \begin{pmatrix} \lambda & 0 \\ 0 & \lambda \end{pmatrix} = \begin{pmatrix} 4-\lambda & 1 \\ 2 & 3-\lambda \end{pmatrix}
$$

Calculamos o seu determinante:

$$
\det(A - \lambda I) = (4-\lambda)(3-\lambda) - (1)(2) = (\lambda^2 - 7\lambda + 12) - 2 = \lambda^2 - 7\lambda + 10
$$

Igualamos isso a zero:

$$
\lambda^2 - 7\lambda + 10 = 0
$$

Fatorando:

$$
(\lambda - 2)(\lambda - 5) = 0
$$

Portanto, os autovalores são $\lambda_1 = 2$ e $\lambda_2 = 5$.

### Passo 2: Calculando os Autovetores

Para cada autovalor, encontramos o autovetor correspondente. Resolvemos $(A - \lambda I)\mathbf{v} = \mathbf{0}$. Seja $\mathbf{v} = \begin{pmatrix} x \\ y \end{pmatrix}$.

**Caso 1: Quando o autovalor é 2**

$$
(A - 2I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

Isso nos dá a equação $2x + y = 0$. Como $y = -2x$, o autovetor pode ser escrito como $\begin{pmatrix} c \\ -2c \end{pmatrix}$ usando uma constante $c$. Tomando a forma inteira mais simples definindo $x = 1$:

$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ -2 \end{pmatrix}
$$

**Caso 2: Quando o autovalor é 5**

$$
(A - 5I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

Isso dá $-x + y = 0$, o que significa que $x = y$. Escolhendo uma razão inteira simples como antes, um dos autovetores é:

$$
\mathbf{v}_2 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}
$$

Agora, encontramos todos os autovalores e autovetores para a matriz $A$.

## Calculando [Autovalores e Autovetores](https://kenji.blog/pt/p/eigenvalues-and-eigenvectors/) com Python

No trabalho prático moderno, nunca calculamos os autovalores de grandes matrizes à mão. Usando NumPy, uma biblioteca de computação numérica em Python, você pode calculá-los em apenas algumas linhas de código.

```python
import numpy as np

# Definição da matriz A
A = np.array([[4, 1],
              [2, 3]])

# Calcular autovalores e autovetores
eigenvalues, eigenvectors = np.linalg.eig(A)

print("Autovalores (Eigenvalues):", eigenvalues)
print("Autovetores (Eigenvectors):\n", eigenvectors)

# Exemplo de saída:
# Autovalores (Eigenvalues): [5. 2.]
# Autovetores (Eigenvectors):
#  [[ 0.70710678 -0.4472136 ]
#   [ 0.70710678  0.89442719]]
```

A função `np.linalg.eig` da biblioteca NumPy retorna autovetores normalizados (com comprimento 1). Você pode confirmar que eles são múltiplos constantes dos vetores $\begin{pmatrix} 1 \\ 1 \end{pmatrix}$ e $\begin{pmatrix} 1 \\ -2 \end{pmatrix}$ que calculamos à mão, confirmando que eles apontam exatamente na mesma direção.

## Diagonalização de Matrizes e Seus Benefícios Poderosos

Uma das aplicações mais importantes de autovalores e autovetores é a **[diagonalização](/pt/p/diagonalization-and-jordan-normal-form/) de matrizes**. A [diagonalização](/pt/p/diagonalization-and-jordan-normal-form/) é o processo de decompor uma matriz complexa $A$ usando uma matriz diagonal $D$ facilmente calculável, da seguinte forma:

A fatoração $A=PDP^{-1}$ só vale quando $A$ é diagonalizável, isto é, quando uma matriz $n\times n$ possui $n$ autovetores linearmente independentes.

$$ A = P D P^{-1} $$

Aqui, $P$ é uma matriz onde os autovetores estão dispostos como vetores coluna, e $D$ é uma matriz diagonal com os autovalores correspondentes em sua diagonal.

Usando nosso exemplo anterior:

$$
P = \begin{pmatrix} 1 & 1 \\ -2 & 1 \end{pmatrix}, \quad D = \begin{pmatrix} 2 & 0 \\ 0 & 5 \end{pmatrix}
$$

Por que essa [diagonalização](/pt/p/diagonalization-and-jordan-normal-form/) é tão importante? Porque **ela torna o cálculo de potências de matrizes dramaticamente mais fácil**.

Por exemplo, suponha que você queira calcular $A$ elevado a 100. Calcular $A^{100}$ diretamente exige uma quantidade imensa de cálculos. No entanto, usando a [diagonalização](/pt/p/diagonalization-and-jordan-normal-form/):

$$
A^{100} = (P D P^{-1})(P D P^{-1}) \dots (P D P^{-1}) = P D^{100} P^{-1}
$$

Todos os $P^{-1}P$ intermediários se tornam a matriz identidade $I$ e se cancelam, reduzindo a uma equação muito simples. Elevar a matriz diagonal $D$ a uma potência requer simplesmente elevar seus elementos da diagonal àquela potência:

$$
D^{100} = \begin{pmatrix} 2^{100} & 0 \\ 0 & 5^{100} \end{pmatrix}
$$

Esta propriedade é uma técnica indispensável ao prever estados de longo prazo em modelos de probabilidade como [cadeias de Markov](/pt/p/markov-chain/), ao resolver sistemas de equações diferenciais, ou mesmo ao procurar o termo geral da sequência de [Fibonacci](https://kenji.blog/pt/p/fibonacci/).

## Aplicações no Mundo Real de [Autovalores e Autovetores](https://kenji.blog/pt/p/eigenvalues-and-eigenvectors/)

Até agora examinamos os aspectos matemáticos, mas esses conceitos atuam como motores para resolver vários desafios no mundo real.

### 1. Análise de Componentes Principais (PCA) e Ciência de Dados

Nos campos do aprendizado de máquina e da ciência de dados, existe uma técnica chamada **Análise de Componentes Principais (PCA)** que comprime dados de alta dimensionalidade (por exemplo, dados de imagem com centenas de pixels ou uma grande quantidade de histórico de comportamento de usuários) em uma dimensão inferior e analisável.

No PCA, calculamos os autovalores e os autovetores da matriz de covariância dos dados.
- **Autovetor**: Representa a direção do "novo eixo (componente principal)" onde a variância dos dados é maximizada.
- **Autovalor**: Representa a quantidade de variância (quantidade de informação) dos dados ao longo desse novo eixo.

Ao selecionar os autovetores em ordem decrescente de seus autovalores, podemos reduzir as dimensões dos dados minimizando a perda de informação. Isso permite a visualização de dados, acelera o treinamento de modelos de aprendizado de máquina e remove ruídos.

```mermaid
flowchart TD
    A["Conjunto de dados de alta dimensionalidade"] --> B["Centralização de dados"]
    B --> C["Cálculo da matriz de covariância"]
    C --> D["Cálculo de autovalores e autovetores"]
    D --> E["Ordenar autovalores em ordem decrescente"]
    E --> F["Extrair os primeiros k autovetores"]
    F --> G["Transformação de dados para o novo espaço de baixa dimensão"]
```

### 2. O Algoritmo PageRank do Google

Nos primórdios da internet, o algoritmo que impulsionou o mecanismo de busca do Google para o topo do mundo foi o **PageRank**. Ele representou a estrutura de links entre páginas da web como uma matriz enorme e modelou matematicamente a ideia de que "páginas vinculadas a partir de páginas importantes também são importantes".

Na formulação usual do PageRank, o resultado é a distribuição estacionária da matriz de transição do Google, que trata nós sem links de saída e inclui amortecimento (teletransporte). Ele não é obtido simplesmente da matriz bruta de links. O vetor PageRank é um autovetor de probabilidade associado ao autovalor 1 e pode ser aproximado por iteração.

### 3. Mecânica Quântica e Sistemas Físicos

Na mecânica quântica, observáveis como energia e momento são representados por operadores hermitianos (autoadjuntos). Em uma medição projetiva ideal de um observável com espectro discreto, os resultados possíveis são seus autovalores. Em caso de degenerescência, o estado após a medição pertence ao subespaço próprio correspondente e não precisa ser um único autovetor. Alguns observáveis também têm espectro contínuo.

A famosa equação de Schrödinger:

$$ \hat{H}\psi = E\psi $$

Esta é a equação de Schrödinger independente do tempo, um problema de autovalor para o Hamiltoniano $\hat{H}$. Para um autoestado discreto, $E$ é o autovalor de energia e $\psi$ é o estado correspondente. A equação de Schrödinger completa também inclui formas dependentes do tempo que não são apenas este problema de autovalor.

Para vibrações livres não amortecidas de uma estrutura, costuma-se resolver um problema generalizado de autovalor como $K\phi=\omega^2M\phi$, em que $K$ é a matriz de rigidez e $M$ a matriz de massa. Os autovalores são os quadrados das frequências angulares naturais, e os autovetores descrevem os modos de vibração. A avaliação de frequência e ressonância também depende das unidades, do amortecimento e da excitação.

## Escopo e notas de aplicação

A existência e as propriedades dos autovalores e autovetores dependem de o espaço vetorial ser real ou complexo. Uma matriz só é diagonalizável se possuir tantos autovetores linearmente independentes quanto sua dimensão. A PCA normalmente usa a matriz de covariância simétrica de dados centralizados; a padronização depende da escala das características. PageRank é a distribuição estacionária de uma matriz de transição probabilística com amortecimento e tratamento de nós sem saída, não a matriz bruta de links.

Em medições projetivas ideais com resultados discretos, os resultados possíveis são autovalores; em caso de degenerescência, o estado após a medição pertence ao autoespaço correspondente e não precisa ser um único autovetor. Vibrações estruturais livres sem amortecimento geralmente resolvem $K\phi=\omega^2 M\phi$, portanto os autovalores são os quadrados das frequências angulares naturais. NumPy não garante a ordem dos autovalores; associe cada valor à coluna do autovetor de mesmo índice.

## Conclusão

À primeira vista, autovalores e autovetores podem parecer quebra-cabeças matemáticos abstratos. Geometricamente, no entanto, trata-se da operação de extrair os "eixos essenciais que nunca mudam no meio de transformações complexas por matrizes", e suas aplicações variam da ciência da computação à ciência de dados, física teórica e engenharia mecânica.

- **Autovetor**: A direção ou modo essencial de um sistema que não muda de orientação após uma transformação.
- **Autovalor**: O fator de escala (importância, energia, frequência, etc.) que representa o quanto essa direção é esticada ou encolhida pela transformação.

Tendo em mente essa imagem intuitiva, você verá que a álgebra linear não é apenas uma lista de regras de cálculo, mas uma linguagem extremamente poderosa para descrever de forma simples o nosso mundo complexo e revelar suas estruturas ocultas. Ao aprender matemática mais avançada ou algoritmos de aprendizado de máquina, esses conceitos fundamentais se tornarão suas armas mais confiáveis.

## Referências

- [MIT OpenCourseWare: Diagonalization and powers of A](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-22-diagonalization-and-powers-of-a/)
- [NumPy: numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html)
- [scikit-learn: PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [Cornell: PageRank algorithm](https://pi.math.cornell.edu/~mec/Winter2009/RalucaRemus/Lecture3/lecture3.html)
- [MIT OpenCourseWare: Frequencies and mode shapes](https://ocw.mit.edu/courses/res-2-002-finite-element-procedures-for-solids-and-structures-spring-2010/resources/lecture-12/)
- [University of Glasgow: Introduction to Quantum Information](https://www.gla.ac.uk/media/Media_344957_smxx.pdf)

---
title: "Passeio aleatório: a matemática da difusão e do movimento browniano"
description: "Uma explicação do passeio aleatório, da difusão e do movimento browniano, incluindo o teorema da recorrência de Pólya e aplicações financeiras."
slug: "random-walk"
date: "2026-09-20T15:30:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["Passeio aleatório", "Probabilidade", "Equação de difusão", "Movimento browniano", "Python"]
---

# Introdução: o que é um [passeio aleatório](https://kenji.blog/pt/p/random-walk/)?

Um passeio aleatório é um modelo matemático de movimento no qual a próxima posição é determinada ao acaso, isto é, por uma probabilidade. Também é chamado de “caminhada do bêbado”, pois lembra alguém cambaleando para a direita e para a esquerda. Embora pareça caótico, a repetição de muitos passos revela leis matemáticas regulares.

Começaremos pelo passeio aleatório unidimensional mais simples e veremos sua relação com a difusão e o movimento browniano na física, além de algumas propriedades em dimensões maiores. O tema também é útil em matemática financeira e ciência da computação.

## Contexto histórico: a pergunta de Karl Pearson

O termo “passeio aleatório” ganhou notoriedade acadêmica em 1905, quando o estatístico matemático britânico Karl Pearson publicou uma pergunta na revista *Nature*:

> “Uma pessoa parte de um ponto O, caminha em linha reta uma distância l, vira em qualquer direção e caminha novamente essa distância. Se repetir o processo n vezes, qual é a probabilidade de estar a uma distância entre r e r + dr do ponto inicial O?”

Lord Rayleigh respondeu que o problema correspondia à soma de ondas sonoras de mesma amplitude e período, mas com fases aleatórias, uma questão que já estudara em acústica. Essa resposta ajudou a difundir a teoria dos passeios aleatórios.

## Formulação matemática rigorosa do passeio aleatório unidimensional

### Definição do movimento probabilístico

Considere uma partícula na origem $x=0$ de uma reta. A cada unidade de tempo, ela avança $+1$ com probabilidade $p$ ou recua $-1$ com probabilidade $q=1-p$. Neste artigo consideramos o caso simétrico, $p=q=1/2$.

O deslocamento no passo $i$ é a variável aleatória $X_i$:

$$
X_i = \begin{cases}
+1 & (\text{com probabilidade } 1/2) \\
-1 & (\text{com probabilidade } 1/2)
\end{cases}
$$

Após $n$ passos, a posição $S_n$ é a soma dos deslocamentos:

$$
S_n = X_1 + X_2 + \dots + X_n = \sum_{i=1}^n X_i
$$

```mermaid
flowchart LR
    A["Posição 0"] -->|"+1 (probabilidade 1/2)"| B["Posição +1"]
    A -->|"-1 (probabilidade 1/2)"| C["Posição -1"]
    B -->|"+1"| D["Posição +2"]
    B -->|"-1"| A
    C -->|"+1"| A
    C -->|"-1"| E["Posição -2"]
```

### Probabilidade de chegada e distribuição binomial

Entre os $n$ passos, suponha que a partícula avance $k$ vezes à direita e $n-k$ vezes à esquerda. Sua posição será:

$$
S_n = k \times (+1) + (n-k) \times (-1) = 2k-n
$$

Para chegar à posição $m$, é necessário que $m=2k-n$, ou seja, $k=(n+m)/2$ passos à direita. Portanto:

$$
P(S_n=m)=\binom{n}{\frac{n+m}{2}}\left(\frac{1}{2}\right)^n
$$

Se $n$ e $m$ tiverem paridades diferentes, essa probabilidade será $0$.

## Cálculo da esperança e da variância: a dispersão do passeio

Primeiro calculamos a esperança $E[X_i]$ e a variância $V(X_i)$ de um passo:

$$
E[X_i]=(+1)\times\frac{1}{2}+(-1)\times\frac{1}{2}=0
$$

$$
V(X_i)=E[X_i^2]-(E[X_i])^2=(1)^2\times\frac{1}{2}+(-1)^2\times\frac{1}{2}-0=1
$$

Como os deslocamentos são independentes, depois de $n$ passos temos:

$$
E[S_n]=\sum_{i=1}^n E[X_i]=0
$$

$$
V(S_n)=\sum_{i=1}^n V(X_i)=n
$$

Esperança igual a $0$ significa que, em média, a partícula permanece na origem. Porém, a variância cresce proporcionalmente a $n$, e o desvio padrão é $\sqrt{n}$. Assim, o tempo cresce como $n$, mas a distância típica cresce apenas como $\sqrt{n}$.

## Aproximação de Stirling e [teorema central do limite](https://kenji.blog/pt/p/central-limit-theorem/): convergência à distribuição gaussiana

Para valores muito grandes de $n$, calcular a distribuição binomial diretamente se torna difícil. Usando a aproximação de Stirling para fatoriais, $n!\approx\sqrt{2\pi n}(n/e)^n$, a distribuição discreta se aproxima de uma distribuição normal, ou gaussiana, contínua.

Tratando a posição $x$ como variável contínua e considerando variância $n$, a densidade de probabilidade $f(x,n)$ é aproximadamente:

$$
f(x,n)\approx\frac{1}{\sqrt{2\pi n}}\exp\left(-\frac{x^2}{2n}\right)
$$

Tecnicamente, o teorema central do limite descreve a convergência após centralizar e padronizar. A fórmula acima aproxima a densidade da soma não padronizada $S_n$, cuja variância é $n$.

Esse é um exemplo do teorema central do limite: a soma de variáveis aleatórias independentes e identicamente distribuídas se aproxima de uma distribuição normal quando seu número aumenta.

## Derivação da equação de difusão: do discreto ao contínuo

O passeio aleatório descreve o movimento microscópico de partículas. No limite contínuo, seu comportamento macroscópico pode ser descrito pela **equação de difusão**.

Dividimos o espaço em intervalos pequenos $\Delta x$ e o tempo em intervalos $\Delta t$. Seja $P(x,t)$ a probabilidade de a partícula estar em $x$ no instante $t$. Para estar em $x$ no instante $t+\Delta t$, ela deve ter vindo de $x-\Delta x$ ou de $x+\Delta x$:

$$
P(x,t+\Delta t)=\frac{1}{2}P(x-\Delta x,t)+\frac{1}{2}P(x+\Delta x,t)
$$

Subtraindo $P(x,t)$ dos dois lados:

$$
P(x,t+\Delta t)-P(x,t)=\frac{1}{2}\left[P(x-\Delta x,t)-2P(x,t)+P(x+\Delta x,t)\right]
$$

Dividimos por $\Delta t$ e multiplicamos o lado direito por $(\Delta x)^2/(\Delta x)^2$:

$$
\frac{P(x,t+\Delta t)-P(x,t)}{\Delta t}=\frac{(\Delta x)^2}{2\Delta t}\frac{P(x-\Delta x,t)-2P(x,t)+P(x+\Delta x,t)}{(\Delta x)^2}
$$

Tomando os limites $\Delta x\to0$ e $\Delta t\to0$, e supondo que $D=\lim (\Delta x)^2/(2\Delta t)$ seja uma constante finita, o coeficiente de difusão, obtemos:

$$
\frac{\partial P}{\partial t}=D\frac{\partial^2P}{\partial x^2}
$$

Essa é a **equação de difusão**, que tem a mesma forma da equação de condução do calor. Movimentos aleatórios microscópicos produzem uma expansão contínua em escala macroscópica.

```mermaid
stateDiagram-v2
    direction LR
    state "Visão microscópica" as Micro {
        [*] --> RandomWalk
        RandomWalk --> DiscreteSteps
    }
    state "Visão macroscópica" as Macro {
        [*] --> DiffusionEquation
        DiffusionEquation --> ContinuousSpread
    }
    Micro --> Macro : "Limite contínuo (Δx, Δt → 0)"
```

## Movimento browniano e processo de Wiener: a contribuição de Einstein

A versão contínua do passeio aleatório é o **movimento browniano**. Em 1827, o botânico Robert Brown observou partículas de pólen suspensas em água movendo-se de maneira irregular. Em 1905, Albert Einstein explicou matematicamente o fenômeno como resultado de colisões aleatórias das moléculas de água com as partículas. Pela equação de difusão, obteve que o deslocamento quadrático médio é proporcional ao tempo: $\langle x^2\rangle=2Dt$.

A formulação matemática rigorosa do movimento browniano é o **processo de Wiener** $W(t)$, que satisfaz:

1. $W(0)=0$.
2. O incremento $W(t)-W(s)$ segue uma distribuição normal $\mathcal{N}(0,t-s)$.
3. Os incrementos são independentes.
4. A trajetória é contínua com probabilidade $1$, mas não é diferenciável em nenhum ponto.

## Extensão a dimensões superiores: teorema da recorrência de Pólya

Ao estender o espaço para duas dimensões ou três, surge o **teorema da recorrência de Pólya**, demonstrado por George Pólya em 1921.

Em uma rede infinita, a probabilidade de voltar à origem depende da dimensão:


No passeio simples e simétrico para vizinhos mais próximos na rede $\mathbb{Z}^d$, cada um dos $2d$ pontos vizinhos é escolhido com a mesma probabilidade. A probabilidade de retorno depende da dimensão:
- **1D e 2D:** a probabilidade de recorrência é $1$; com tempo ilimitado, o passeio retorna à origem.
- **3D ou mais:** a probabilidade é menor que $1$; em 3D, vale aproximadamente $0.3405$. Há uma probabilidade positiva de nunca retornar.

Shizuo Kakutani é associado a esta piada famosa:

> “Um homem bêbado encontra o caminho de casa, mas um pássaro bêbado pode se perder para sempre.”

Quem caminha no plano (2D) retorna ao ponto inicial com probabilidade um, mas um pássaro voando no espaço (3D) pode se perder.

```mermaid
flowchart TD
    Start["Partida da origem"] --> Dim12{"1D ou 2D?"}
    Dim12 -- "Sim" --> Ret12["Retorna com probabilidade 1 (recorrente)"]
    Dim12 -- "Não (3D ou mais)" --> Ret3["Probabilidade < 1 (transiente)"]
```

## Aplicações financeiras: movimento browniano geométrico e Black–Scholes

A teoria dos passeios aleatórios também se aplica às finanças. Sob a hipótese do mercado eficiente, as variações dos preços de ações são frequentemente modeladas como um passeio aleatório.

Para evitar preços negativos, o preço de uma ação $S_t$ é modelado por um **movimento browniano geométrico**, com distribuição lognormal:

$$
dS_t=\mu S_t\,dt+\sigma S_t\,dW_t
$$

Aqui, $\mu$ é a deriva ou retorno esperado, $\sigma$ é a volatilidade e $W_t$ é o processo de Wiener. Esse modelo fundamenta a equação de **Black–Scholes**, usada para calcular o preço teórico de opções e central para as finanças modernas.

## Simulação de um [passeio aleatório](https://kenji.blog/pt/p/random-walk/) em Python

Executar um programa e visualizar o resultado ajuda a compreender a teoria. Vamos simular um passeio aleatório bidimensional:

```python
import numpy as np
import matplotlib.pyplot as plt

def simulate_random_walk_2d(steps):
    """
    Function to simulate a 2-dimensional random walk
    """
    # Movement vectors for 4 directions (up, down, left, right)
    directions = np.array([[1, 0], [-1, 0], [0, 1], [0, -1]])
    # Randomly select indices from 0 to 3 at each step
    random_steps = np.random.randint(0, 4, size=steps)
    movements = directions[random_steps]
    # Calculate the trajectory by taking the cumulative sum (starting from origin [0,0])
    path = np.vstack([[0, 0], np.cumsum(movements, axis=0)])
    return path

# Simulation of 50000 steps
steps = 50000
path = simulate_random_walk_2d(steps)

# Plot settings
plt.figure(figsize=(10, 10))
plt.plot(path[:, 0], path[:, 1], alpha=0.6, color='royalblue', linewidth=0.5)
plt.scatter(0, 0, color='red', marker='x', s=150, label='Start', zorder=5)
plt.scatter(path[-1, 0], path[-1, 1], color='darkorange', marker='o', s=100, label='End', zorder=5)
plt.title(f"2D Random Walk ({steps} steps)", fontsize=16)
plt.xlabel("X axis", fontsize=12)
plt.ylabel("Y axis", fontsize=12)
plt.legend(fontsize=12)
plt.grid(True, linestyle='--', alpha=0.7)
plt.axis('equal')
plt.show()
```

O código desenha uma trajetória que percorre o plano. Cada passo é aleatório, mas a dispersão geral pode ser observada no gráfico.

## Conclusão

Partimos do passeio aleatório mais simples e percorremos a aproximação gaussiana pelo teorema central do limite, a equação de difusão, a explicação de Einstein para o movimento browniano, o teorema de Pólya e as aplicações financeiras.

É fascinante que regras simples e aleatórias, repetidas muitas vezes, produzam leis universais — como distribuições normais e equações diferenciais — que descrevem o mundo macroscópico. O passeio aleatório continua sendo uma ferramenta valiosa para compreender fenômenos diversos.

---
title: "Programação dinâmica e equação de Bellman"
slug: dynamic-programming-bellman-equation
description: "Introdução à programação dinâmica, à recorrência da mochila 0-1 e às equações de Bellman, com condições de capacidade e transição estocástica e a distinção entre iteração de valor e Q-learning."
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## A ideia da programação dinâmica

A programação dinâmica (DP) representa um problema por estados e subproblemas, guarda valores já calculados e os reutiliza. Ela pode superar a força bruta, mas não é automaticamente eficiente para todo problema. O tempo depende da quantidade de estados, das transições por estado e da magnitude dos valores de entrada.

Subestrutura ótima e subproblemas sobrepostos são indícios comuns de que DP pode ajudar, não uma lista universal de requisitos rígidos. A recursão ingênua de Fibonacci leva tempo exponencial; memoização ou iteração calcula em $O(n)$.

## História e nome

Richard Bellman estudou problemas de decisão em várias etapas e desenvolveu a programação dinâmica no início dos anos 1950. Em sua autobiografia posterior, ele recordou ter escolhido o nome em um ambiente pouco favorável à pesquisa matemática. É uma anedota baseada em seu relato, não uma confirmação independente de cada detalhe. “Programming” aqui significa planejamento ou otimização, não escrever código.

## Memoização e tabulação

A memoização top-down parte do estado solicitado, visita recursivamente suas dependências e armazena cada resultado. Pode evitar o cálculo de estados inalcançáveis, mas profundidade da recursão e tamanho do cache importam.

A tabulação bottom-up preenche uma tabela depois de calcular primeiro as dependências. Ela evita chamadas recursivas e deixa explícitos os estados necessários. Às vezes é possível reduzir a memória quando cada etapa precisa apenas de uma pequena janela de valores anteriores; para reconstruir o caminho ou as escolhas, pode ser necessário manter a tabela.

## Exemplo: mochila 0–1

Há itens com pesos $w_i$ e valores $v_i$. Maximize o valor total sem exceder a capacidade $W$; cada item pode ser escolhido no máximo uma vez. Suponha capacidades inteiras e defina $D_i(c)$ como o melhor valor usando os primeiros $i$ itens com capacidade de até $c$. O caso-base é $D_0(c)=0$.

Se o item $i$ não couber, ele não pode ser escolhido. Caso caiba, compare deixá-lo de fora com incluí-lo:

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

A condição evita consultar uma capacidade negativa e impede reutilizar o mesmo item. Preencher a tabela inteira leva tempo e espaço $O(nW)$. Como o tempo depende do valor numérico de $W$, e não apenas da quantidade de bits, a complexidade é pseudo-polinomial, não polinomial no tamanho da entrada.

## Equações de Bellman

Uma equação de Bellman separa o valor ótimo em recompensa imediata e valor ótimo do próximo estado. Para um problema descontado de horizonte infinito com transição determinística $f(s,a)$, sob hipóteses adequadas de limitação, uma forma é:

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ é o conjunto de ações disponíveis no estado $s$, $r$ é a recompensa imediata e $\gamma$ desconta recompensas futuras. Problemas de horizonte finito e estados terminais também precisam de valores de contorno explícitos, muitas vezes com um índice de tempo.

Em um processo de decisão de Markov (MDP) com transições estocásticas, toma-se a esperança sobre os próximos estados:

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

A equação de expectativa de Bellman para uma política fixa $\pi$ calcula a esperança das ações segundo $\pi(a\mid s)$ em vez de maximizar. As duas equações respondem a perguntas diferentes.

## Iteração de valor e Q-learning

Em um MDP finito e descontado cujo modelo é conhecido, a iteração de valor aplica repetidamente o operador de otimalidade de Bellman. Q-learning é um método sem modelo explícito, que atualiza valores de ação a partir de transições observadas $(s,a,r,s')$. Uma atualização comum é:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

Ambos se relacionam à otimalidade de Bellman, mas não são o mesmo cálculo. A convergência depende de condições como exploração suficiente e uma programação adequada da taxa de aprendizado; problemas práticos grandes também podem precisar de aproximação de função.

## Em resumo

DP define estados, condições iniciais e transições, e reutiliza os subproblemas necessários. As equações de Bellman representam decisões sequenciais recursivamente por meio de uma função de valor. Uma formulação correta deve especificar ações, transições, horizonte, recompensas e hipóteses de desconto.

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)

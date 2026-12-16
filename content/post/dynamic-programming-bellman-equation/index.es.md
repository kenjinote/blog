---
title: "Programación dinámica y ecuación de Bellman"
slug: dynamic-programming-bellman-equation
description: "Introducción a los subproblemas, la recurrencia de la mochila 0-1 y las ecuaciones de Bellman. Se explicitan las restricciones de capacidad y las transiciones probabilísticas, y se distingue la iteración de valores del aprendizaje Q."
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## La idea de la programación dinámica

La programación dinámica (DP) representa un problema mediante estados y subproblemas, guarda valores calculados y los reutiliza. Puede superar a la fuerza bruta, pero no es eficiente automáticamente para todo problema. El coste depende del número de estados, sus transiciones y la magnitud de los datos.

La subestructura óptima y los subproblemas superpuestos suelen indicar que DP puede ayudar. Son señales útiles, no una lista universal de requisitos estrictos. La recursión ingenua de Fibonacci tarda tiempo exponencial; con memorización o iteración se calcula en $O(n)$.

## Historia y nombre

Richard Bellman estudió decisiones en varias etapas y desarrolló la programación dinámica a comienzos de los años cincuenta. En su autobiografía posterior recordó que eligió el término «dynamic programming» en un entorno hostil a la investigación matemática. Es una anécdota basada en su recuerdo, no la confirmación independiente de todos los detalles. «Programming» aquí significa planificación u optimización, no escribir código.

## Memorización y tabulación

La memorización descendente parte del estado solicitado, resuelve recursivamente sus dependencias y guarda cada resultado. Puede evitar estados inaccesibles, aunque importan la profundidad de recursión y el tamaño de la caché.

La tabulación ascendente llena una tabla en un orden que calcula primero las dependencias. Evita llamadas recursivas y hace explícitos los estados necesarios. A veces se reduce memoria si cada paso necesita pocos valores anteriores; para reconstruir una ruta o selección puede ser necesario conservar la tabla.

## Ejemplo: mochila 0-1

Dados objetos de peso $w_i$ y valor $v_i$, se maximiza el valor total sin superar la capacidad $W$. Cada objeto puede elegirse una sola vez. Para capacidades enteras, sea $D_i(c)$ el mejor valor con los primeros $i$ objetos y capacidad máxima $c$. El caso base es $D_0(c)=0$.

Si el objeto $i$ no cabe, no se puede elegir. Si cabe, comparamos dejarlo fuera o incluirlo:

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

La condición evita consultar una capacidad negativa y reutilizar el mismo objeto. La tabla completa requiere tiempo y espacio $O(nW)$. Como depende del valor numérico de $W$, no solo de su longitud en bits, el tiempo es seudopolinómico.

## Ecuaciones de Bellman

Una ecuación de Bellman separa el valor óptimo en recompensa inmediata y valor óptimo del siguiente estado. Para un problema descontado de horizonte infinito con transición determinista $f(s,a)$, bajo supuestos adecuados de acotación, una forma es:

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ son las acciones disponibles, $r$ la recompensa inmediata y $\gamma$ el descuento. Los problemas con horizonte finito y estados terminales requieren también valores de frontera explícitos y, a menudo, un índice temporal.

En un proceso de decisión de Markov (MDP) con transiciones aleatorias, se toma la esperanza sobre los estados siguientes:

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

La ecuación de Bellman de esperanza para una política fija $\pi$ promedia las acciones según $\pi(a\mid s)$ en lugar de maximizar. Responden a preguntas distintas.

## Iteración de valores y Q-learning

Para un MDP finito y descontado cuyo modelo se conoce, la iteración de valores aplica repetidamente el operador de optimalidad de Bellman. Q-learning es un método sin modelo explícito que actualiza valores de acción a partir de transiciones observadas $(s,a,r,s')$. Una actualización habitual es:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

Ambos se relacionan con la optimalidad de Bellman, pero no son el mismo cálculo. La convergencia depende de condiciones como explorar suficientemente y programar la tasa de aprendizaje; los problemas grandes suelen necesitar aproximación funcional.

## En resumen

DP define estados, casos base y transiciones, y reutiliza los subproblemas necesarios. Las ecuaciones de Bellman expresan decisiones secuenciales de forma recursiva mediante una función de valor. La formulación debe especificar acciones, transiciones, horizonte, recompensas y descuento.

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)

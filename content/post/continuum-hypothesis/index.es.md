---
title: "La hipótesis del continuo: la pregunta de Cantor y su independencia de ZFC"
description: "Profundizamos en la historia de la Hipótesis del continuo (CH) propuesta por Georg Cantor, su trasfondo matemático y la demostración de su independencia por Gödel y Cohen."
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Hipótesis del continuo", "Cantor", "Infinito", "Matemáticas"]
---

## 1. Introducción: Medir el tamaño del infinito

En las matemáticas, el infinito ha sido objeto de debate. En la segunda mitad del siglo XIX, [Georg Cantor](https://kenji.blog/es/p/cantor/) desarrolló la teoría de conjuntos y métodos rigurosos para comparar conjuntos infinitos. Ya había ideas anteriores sobre cómo comparar infinitos, pero su trabajo contribuyó a establecer el marco matemático moderno y mostró que los conjuntos infinitos pueden tener **cardinalidades distintas**.

Al considerar el conjunto de los números naturales $\mathbb{N}$ y el conjunto de los números reales $\mathbb{R}$, el argumento de la diagonalización de Cantor demostró que el conjunto de los números reales es "verdaderamente mayor" que el conjunto de los números naturales. La cardinalidad de los números naturales se denota por $\aleph_0$ (álef sub cero), y la de los números reales por $\mathfrak{c}$ (cardinalidad del continuo) o $2^{\aleph_0}$. Según el teorema de Cantor, $\aleph_0 < 2^{\aleph_0}$.

Aquí, Cantor se planteó una pregunta natural: "¿Existe un conjunto con una cardinalidad que se encuentre en el **medio** de la cardinalidad de los números naturales y la de los números reales?"
Este fue el comienzo de la **Hipótesis del continuo** ([Continuum Hypothesis](https://kenji.blog/es/p/continuum-hypothesis/), CH), que más tarde sacudiría los fundamentos de las matemáticas.

## 2. Definición rigurosa de la Hipótesis del continuo (CH)

La Hipótesis del continuo se formula de la siguiente manera:

> **Hipótesis del continuo (CH)**
> No existe ningún conjunto cuya cardinalidad sea estrictamente mayor que la cardinalidad de los números naturales $\aleph_0$ y estrictamente menor que la cardinalidad de los números reales $2^{\aleph_0}$.
> Es decir, $\aleph_1 = 2^{\aleph_0}$.

Aquí, $\aleph_1$ se refiere a la cardinalidad infinita que sigue inmediatamente a $\aleph_0$. Si la CH es verdadera, el tamaño del conjunto de los números reales sería el siguiente infinito más grande después del conjunto de los números naturales.

### Expresión de fórmulas con KaTeX

Matemáticamente, para cualquier conjunto infinito $S$, la cardinalidad de su conjunto potencia $\mathcal{P}(S)$ es estrictamente mayor que la cardinalidad del conjunto original (Teorema de Cantor).
$$ |S| < |\mathcal{P}(S)| $$
Por lo tanto, para el conjunto de los números naturales $\mathbb{N}$, se cumple que:
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
La CH es la afirmación de que no existen otras cardinalidades entre estas dos.

## 3. El primer problema de Hilbert

En el Congreso Internacional de Matemáticos celebrado en París en 1900, [David Hilbert](https://kenji.blog/es/p/hilbert/) presentó 23 problemas matemáticos. El **primer problema** trataba la hipótesis del continuo y el teorema del buen orden (en la formulación de la época, el problema de bien ordenar los números reales). Por eso, no es preciso resumir todo el primer problema como «demostrar la hipótesis del continuo».

## 4. Axiomatización de la teoría de conjuntos: ZFC

Los axiomas de **ZFC** son una de las formalizaciones importantes de la teoría de conjuntos, desarrollada a partir del trabajo de Ernst Zermelo, Adolf Fraenkel y otros. ZFC es la teoría de conjuntos de Zermelo-Fraenkel con el axioma de elección. Se usa ampliamente en matemáticas, aunque existen otros enfoques fundacionales.

Una lista común distingue los esquemas de Separación y Reemplazo; el número total depende de cómo se agrupen los axiomas:
1. Axioma de extensionalidad
2. Axioma del conjunto vacío
3. Axioma del par
4. Axioma de la unión
5. Axioma del conjunto potencia
6. Esquema de Separación (seleccionar subconjuntos definibles)
7. Esquema de Reemplazo (formar la imagen de un conjunto por una función definible)
8. Axioma del infinito
9. Axioma de regularidad o fundación
10. Axioma de elección

## 5. [Kurt Gödel](https://kenji.blog/es/p/godel/) y el universo constructible

En 1940, [Kurt Gödel](https://kenji.blog/es/p/godel/) demostró que **si ZFC es consistente, también lo es ZFC más CH**. Es un resultado de consistencia relativa; no demuestra la consistencia de ZFC por sí sola.

Gödel estudió el universo constructible $L$. En él se cumplen los axiomas de ZFC y CH. Por tanto, si ZFC es consistente, añadir CH no produce una contradicción. Este resultado, por sí solo, no muestra que ZFC no pueda refutar CH.

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. Paul Cohen y el forcing

En 1963, Paul Cohen utilizó el **forcing** para demostrar que **si ZFC es consistente, también lo es ZFC más la negación de CH**.

En una extensión por forcing se usa un filtro $G$ genérico sobre un modelo base $M$ para construir $M[G]$. Bajo las hipótesis adecuadas se obtiene un modelo de ZFC en el que CH es falsa. Hacer que el continuo tenga cardinalidad $\aleph_2$ es un ejemplo de estas construcciones.

```mermaid
graph TD
    M["Ground Model (ZFC)"]
    G["Generic Filter"]
    MG["Generic Extension M[G]"]
    M -->|"forcing"| MG
    G -->|"generic over M"| MG
    MG -->|"satisfies"| NOT_CH["Not CH"]
```

## 7. Conclusión: independencia

En conjunto, los resultados de Gödel y Cohen muestran que, suponiendo que ZFC es consistente, ZFC no demuestra ni CH ni su negación. En este sentido, CH es **independiente** de ZFC.

Esto significa que ZFC por sí sola no determina la cardinalidad del continuo. El tema se relaciona con cuestiones fundacionales planteadas por los teoremas de incompletitud de Gödel, pero la independencia de CH no es simplemente un caso de esos teoremas.

### Perspectivas de la teoría de conjuntos actual

Los investigadores siguen estudiando si axiomas adicionales, como los de cardinales grandes o los axiomas de forcing, pueden orientar la cuestión de CH. En marcos como la lógica Ω de W. Hugh Woodin se han propuesto argumentos para considerar CH falsa bajo ciertos axiomas fuertes. Otros defienden que CH verdadera sería preferible; no existe una conclusión definitiva compartida.

## 8. Exploración detallada del trasfondo matemático

Para profundizar nuestra comprensión de la Hipótesis del continuo, veamos en detalle los conceptos de números ordinales (Ordinal numbers) y números cardinales (Cardinal numbers).

### Números ordinales y conjuntos bien ordenados
Los números ordinales son un concepto que abstrae la "forma de ordenar" un conjunto. El conjunto de los números naturales $\mathbb{N}$ está bien ordenado por la relación de orden habitual. A este tipo de orden total se le llama $\omega$ (omega). Después de $\omega$ siguen infinitamente $\omega+1, \omega+2, \dots$, y luego continúan $\omega+\omega, \omega \times \omega, \omega^{\omega}$. Todos estos son numerables (tienen la misma cardinalidad que los números naturales).

Si consideramos el conjunto de todos los números ordinales numerables, este también se convierte en un conjunto bien ordenado, y su tipo de orden ya no es numerable. A este se le llama el primer número ordinal no numerable, y se denota como $\omega_1$. La cardinalidad de $\omega_1$ es $\aleph_1$.

### Números álef (Aleph Numbers)
Cantor nombró a las cardinalidades infinitas en orden ascendente como $\aleph_0, \aleph_1, \aleph_2, \dots$.
- $\aleph_0$ : Cardinalidad de los números naturales $\mathbb{N}$
- $\aleph_1$ : Cardinalidad de $\omega_1$ (cardinalidad del conjunto de todos los números ordinales numerables)
- $\dots$

La CH es la afirmación de que $2^{\aleph_0} = \aleph_1$. Si la CH fuera falsa, existiría la posibilidad de que fuera una cardinalidad mayor, como $2^{\aleph_0} = \aleph_2$ o $2^{\aleph_0} = \aleph_{\omega+1}$ (sin embargo, debido al teorema de König, existen restricciones como $2^{\aleph_0} \neq \aleph_{\omega}$).

### El mecanismo del forcing de Cohen
El forcing es una técnica extremadamente difícil, pero su idea central es la siguiente.
Para un modelo base $M$, consideramos un conjunto $P$ de condiciones (Poset) que aproxima "poco a poco" un nuevo subconjunto. Encontramos un filtro $G$ que agrupa condiciones no contradictorias dentro de $P$ (algo especial que no pertenece a $M$, llamado filtro genérico), y lo añadimos a $M$ para crear un nuevo modelo $M[G]$.

Cohen construyó un método de forcing que añadía una gran cantidad nueva (por ejemplo, $\aleph_2$) de funciones desde los números naturales hacia $\{0, 1\}$ (equivalentes a números reales). Como resultado, dentro de $M[G]$, el número de números reales pasa a ser $\aleph_2$ o más, haciendo que la CH sea falsa.

## 9. Implicaciones filosóficas

La independencia de CH también se relaciona con la filosofía de las matemáticas, cuyas posiciones son diversas.
- **Una postura platónica** sostiene que los objetos matemáticos existen independientemente de la notación humana y que CH tiene un valor de verdad objetivo. Incluso entre platónicos hay desacuerdo sobre qué axiomas aceptar.
- **Un énfasis formalista** es estudiar los sistemas formales y sus demostraciones. La consistencia relativa de ZFC+CH y ZFC+¬CH permite comparar sistemas con axiomas distintos. Reducir el formalismo a «las matemáticas son solo un juego» lo simplifica en exceso.

## 10. Resumen

La búsqueda de la jerarquía de los infinitos que soñó [Georg Cantor](https://kenji.blog/es/p/cantor/) llegó a una conclusión dramática de "ni demostrable ni refutable" gracias a dos genios, Gödel y Cohen. Sin embargo, esto no significa en absoluto una derrota para las matemáticas. Al contrario, generó una herramienta poderosa llamada forcing y evolucionó el campo de la teoría de conjuntos hasta hacerlo más rico y complejo que nunca.

La Hipótesis del continuo sigue planteándonos hoy en día las preguntas fundamentales de "qué es el infinito" y "qué es la verdad matemática".

## Apéndice: Más reflexiones sobre el infinito

La investigación matemática del infinito continúa desde Cantor. Los resultados de independencia permiten estudiar distintos universos de la teoría de conjuntos mediante axiomas diferentes. Las cuestiones filosóficas sobre los objetos matemáticos también se relacionan con otros campos, pero esas conexiones no determinan por sí solas CH.


### Referencias

- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.
- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.
- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.

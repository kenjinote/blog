---
title: "Suma de Ramanujan y el significado regularizado de 1+2+3+…=-1/12"
description: "La suma ordinaria de los enteros positivos diverge, mientras que la continuación analítica da ζ(-1)=-1/12. Este artículo distingue la suma de Ramanujan de la regularización zeta y explica la suma de Abel, el efecto Casimir y la teoría de cuerdas bosónicas."
slug: "ramanujan-summation"
date: "2026-09-14T13:20:38+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "physics"]
tags:
  - "Series infinitas"
  - "Continuación analítica"
  - "Ramanujan"
  - "Función zeta"
  - "Mecánica cuántica"
---

## 1. Introducción: La idea extraña de sumar infinitos términos

En la suma ordinaria, los resultados parciales crecen sin límite cuando seguimos añadiendo números positivos. Por tanto, la serie $1+2+3+4+\dots$ diverge hacia $+\infty$ en el sentido ordinario.

Sin embargo, ciertos métodos de suma o regularización asignan un valor finito a algunas series divergentes. Una conocida expresión abreviada es:

$$
1+2+3+4+\dots=-\frac{1}{12}.
$$

Esto no significa que la suma ordinaria de los enteros positivos sea negativa. Es una forma abreviada de expresar un valor regularizado, como el que se obtiene al continuar analíticamente la función zeta. El matemático indio [Srinivasa Ramanujan](https://kenji.blog/es/p/ramanujan/) también estudió un método de suma para series divergentes, pero la suma de Ramanujan y la regularización zeta tienen definiciones distintas y no deben confundirse.

Este artículo distingue las sumas ordinarias de los valores regularizados, presenta la suma de Abel y la continuación analítica de la función zeta, y explica cómo métodos de regularización relacionados aparecen en los debates sobre el efecto Casimir y la teoría de cuerdas bosónicas.

---

## 2. Series divergentes y distintos métodos de suma

### La serie de Grandi

Empecemos por la serie de Grandi:

$$
1-1+1-1+\dots
$$

Sus sumas parciales ordinarias alternan entre $1$ y $0$, por lo que no tienen límite. La serie diverge en el sentido ordinario, y no está justificado reagrupar sus términos para obtener $0$ o $1$.

La suma de Abel es otro método. Para $0<x<1$, la serie de potencias converge; luego tomamos el límite cuando $x\to1^-$:

$$
\lim_{x\to1^-}(1-x+x^2-x^3+\dots)
=\lim_{x\to1^-}\frac{1}{1+x}=\frac{1}{2}.
$$

Así, $1/2$ es la suma de Abel de la serie de Grandi, no su suma ordinaria.

### Otra serie: la serie alternada

Consideremos ahora

$$
1-2+3-4+5-\dots.
$$

Esta serie tampoco converge en el sentido ordinario. Para $0<x<1$, su serie de potencias regularizada mediante la suma de Abel es

$$
1-2x+3x^2-4x^3+\dots=\frac{1}{(1+x)^2}.
$$

El límite cuando $x\to1^-$ es $1/4$. Este es el valor de Abel de la serie alternada, no su suma ordinaria.

### Hacia la suma de Ramanujan

Las sumas parciales ordinarias de los enteros positivos crecen sin límite:

$$
1+2+3+4+\dots=+\infty\quad (\text{suma ordinaria}).
$$

Los argumentos anteriores sobre la suma de Abel y las reglas algebraicas habituales para sumas finitas no se pueden aplicar sin justificación a series divergentes. Por ejemplo, restar término a término $1-2+3-4+\dots$ de $1+2+3+\dots$ no demuestra que exista una suma ordinaria finita.

Hay métodos de suma y regularización que asocian valores finitos a series divergentes. El conocido valor $-1/12$ es el valor $\zeta(-1)$ que se obtiene mediante la continuación analítica de la función zeta, y aparece también en otros contextos de regularización; no es la suma ordinaria. Es necesario indicar el método y su definición ([Bietenholz, “From Ramanujan to renormalization”](https://arxiv.org/abs/2102.09371)).

---

## 3. Continuación analítica y la función zeta de [Riemann](https://kenji.blog/es/p/riemann/)

Las manipulaciones algebraicas que a veces se muestran para series divergentes pueden parecer trucos. No se deben aplicar operaciones aritméticas a una serie divergente sin comprobar que son válidas.

La continuación analítica ofrece un método preciso para extender una función más allá de la región en la que converge su serie original.

### La función zeta de [Riemann](https://kenji.blog/es/p/riemann/)

Para valores complejos de $s$ con $\operatorname{Re}(s)>1$, la función zeta de Riemann se define mediante la serie convergente

$$
\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}
=1^{-s}+2^{-s}+3^{-s}+4^{-s}+\dots.
$$

Cuando $s=2$, se obtiene el problema de Basilea, con $\zeta(2)=\pi^2/6$.

### Extensión por continuación analítica

Para $s=-1$, la serie original $\sum_{n=1}^{\infty}n^{-s}$ no converge, pero la función zeta continuada analíticamente tiene un valor en ese punto:

$$
\zeta(-1)=-\frac{B_2}{2}=-\frac{1}{12},
$$

donde $B_2=1/6$ es el segundo número de Bernoulli. Por tanto, $-1/12$ es el valor obtenido por continuación analítica, es decir, el valor regularizado mediante la función zeta. Escribir $1+2+3+\dots=-1/12$ es una forma abreviada que omite esta regularización; no afirma que la suma ordinaria sea negativa. La relación con la suma de Ramanujan también depende del método de suma preciso que se utilice ([Bietenholz, “Ramanujan summation and the Casimir effect”](https://arxiv.org/abs/2201.00076)).

---

## 4. Aplicaciones en física: el efecto Casimir y la teoría de cuerdas bosónicas

El valor $-1/12$ también aparece al hablar de la regularización de sumas divergentes de modos en física. Por sí solo, no explica una fuerza observada experimentalmente.

### El efecto Casimir

Las frecuencias permitidas de un campo cuántico dependen de sus condiciones de contorno. En el efecto Casimir, cambiar la disposición de las placas conductoras modifica los modos del campo electromagnético y produce una fuerza entre ellas.

La energía de punto cero $\frac{1}{2}\sum\hbar\omega$ diverge para cada configuración. Para calcular la fuerza física, se compara la configuración con otra de referencia en la que las placas están infinitamente separadas y, cuando hace falta, se regulariza la diferencia. Para placas conductoras ideales y paralelas, la energía por unidad de área y la presión son:

$$
\frac{E}{A}=-\frac{\pi^2\hbar c}{720a^3},\qquad
P=-\frac{\pi^2\hbar c}{240a^4}.
$$

El cálculo incluye todo el espectro de modos; no se obtiene simplemente sustituyendo $1+2+3+\dots$ por $-1/12$ ([Casimir, 1948](https://web.mit.edu/kardar/www/research/seminars/Casimir/Casimir1948.pdf), [Bietenholz, 2022](https://arxiv.org/abs/2201.00076)).

La regularización mediante la función zeta es uno de los métodos utilizados para tratar este tipo de suma de modos. La regularización es una herramienta de cálculo; no convierte una suma ordinaria divergente en una serie convergente.

### Teoría de cuerdas bosónicas

La teoría de cuerdas bosónicas es una teoría de cuerdas distinta, no una versión temprana de la teoría de supercuerdas. En la cuantización estándar en cono de luz de una cuerda bosónica en un espacio-tiempo plano, hay $D-2$ modos transversales físicos. La regularización zeta de su energía de punto cero da el intercepto $a$ del espectro de la cuerda abierta:

$$
a=-\frac{D-2}{2}\sum_{n=1}^{\infty}n
\;\overset{\text{regularización zeta}}{=}\;
\frac{D-2}{24}.
$$

Para que el espectro estándar de la cuerda abierta conserve la simetría de Lorentz, se requiere $a=1$. De ahí se obtiene la dimensión crítica $D=26$. Este resultado se deriva al regularizar la energía de punto cero de los osciladores y aplicar una condición de consistencia a la teoría cuántica; no significa que la suma ordinaria sea $-1/12$.

La dimensión crítica de la teoría de supercuerdas es $10$ y se obtiene de condiciones de consistencia en una teoría que incluye fermiones. No se deduce aplicando directamente el cálculo anterior de la cuerda bosónica ([Krishnan, “An Invitation to String Theory”](https://arxiv.org/abs/hep-th/0603102)).

---

## 5. Conclusión

La expresión abreviada $1+2+3+4+\dots=-1/12$ puede inducir a error si no se distingue la suma ordinaria de un valor regularizado. Las sumas parciales ordinarias divergen hacia $+\infty$; $-1/12$ es un valor asociado a un método de suma o regularización indicado explícitamente, como la continuación analítica de la función zeta.

La continuación analítica y la regularización son herramientas matemáticas para extender funciones o tratar sumas divergentes de modos. Al utilizarlas, es necesario explicar cómo se definen y qué condiciones se aplican en el cálculo físico.

La suma de Ramanujan es un ejemplo de la sutil relación entre distintos métodos de suma y las herramientas matemáticas utilizadas en física.

```mermaid
graph LR
    A1["La suma ordinaria diverge"] -->|"Indicar un método de suma"| A2["Valor regularizado (método explícito)"]
    A3["Función zeta de Riemann"] -->|"Continuación analítica"| A2
    A2 -->|"Regularización zeta"| B1["Cálculo del efecto Casimir"]
    A2 -->|"Regularización zeta y condición de consistencia"| B2["Cuerda bosónica (D=26)"]
    B1 --> C["Diferencia entre configuraciones"]
```

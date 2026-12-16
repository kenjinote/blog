---
title: "Diversas demostraciones del teorema de Pitágoras: de la geometría y el álgebra a Einstein"
description: "Descubra fascinantes demostraciones del teorema de Pitágoras. Explore la belleza de las matemáticas desde Euclides hasta Einstein a través de diversas perspectivas."
slug: "diverse-proofs-of-pythagorean-theorem"
date: "2026-09-20T15:15:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: 
  - "Geometría"
  - "Álgebra"
  - "Demostración"
  - "Historia"
  - "Teorema de Pitágoras"
---

## Introducción

El teorema de Pitágoras relaciona las longitudes de los lados de un triángulo rectángulo. [Los registros babilónicos](https://plato.stanford.edu/archives/sum2022/entries/pythagoras/) incluyen ejemplos de ternas enteras que hoy se llaman ternas pitagóricas, pero no sabemos quién formuló o demostró primero la relación general. La proposición I.47 de los *Elementos* de Euclides es una demostración sistemática antigua que se conserva.

Este artículo presenta la prueba de áreas de Euclides, una prueba con triángulos semejantes, la prueba del trapecio de James Garfield y una reconstrucción inspirada en el recuerdo de Einstein. El número de pruebas conocidas depende de cómo se cuenten sus variantes; «cientos» no es un total definitivo.

```mermaid
graph TD
  A["Triángulo rectángulo"] -->|"Longitud de la hipotenusa c"| B["c^2"]
  A -->|"Longitud de la base a"| C["a^2"]
  A -->|"Longitud de la altura b"| D["b^2"]
  C -->|"Sumar"| E["a^2 + b^2"]
  D -->|"Sumar"| E
  E -->|"Igual a"| B
```

---

## 1. Demostración geométrica basada en los "Elementos" de [Euclides](https://kenji.blog/es/p/euclid/)

El antiguo matemático griego [Euclides](https://kenji.blog/es/p/euclid/) proporcionó una demostración visual y rigurosa en su libro "Elementos" (Libro I, Proposición 47), a la que a veces se hace referencia como la **demostración del molino de viento**.

### Idea de la demostración

Dibuje tres cuadrados, cada uno utilizando uno de los lados del triángulo rectángulo como lado. La demostración utiliza la congruencia de los triángulos y la equivalencia de áreas para mostrar que el área del cuadrado más grande (el de la hipotenusa $c$) es igual a la suma de las áreas de los otros dos cuadrados (en los catetos $a$ y $b$).

1. Trace por el vértice del ángulo recto una recta paralela a un lado del cuadrado construido sobre la hipotenusa. Así, el cuadrado queda dividido en dos paralelogramos.
2. En la demostración de Euclides, la congruencia de triángulos permite mostrar que el área del cuadrado pequeño $a^2$ es igual a la del paralelogramo correspondiente.
3. De forma análoga, el área del cuadrado mediano $b^2$ es igual a la del otro paralelogramo.
4. Como resultado, $a^2 + b^2$ coincide exactamente con el área del cuadrado grande $c^2$.

Aunque este método parece complejo debido a las numerosas líneas auxiliares, es una demostración profundamente bella que se completa enteramente mediante geometría pura.

---

## 2. Demostración algebraica con triángulos semejantes

A continuación, presentamos una demostración que utiliza la razón de semejanza de los triángulos. Este método requiere cálculos mínimos y presenta una progresión lógica muy elegante.

### Pasos de la demostración

En un triángulo rectángulo $ABC$, trace una línea perpendicular $CD$ desde el vértice del ángulo recto $C$ hasta la hipotenusa $AB$. Esto divide el gran triángulo original en dos triángulos rectángulos más pequeños.

```mermaid
graph LR
  T1["Triángulo grande ABC"] -->|"Semejante"| T2["Triángulo pequeño ACD"]
  T1 -->|"Semejante"| T3["Triángulo pequeño CBD"]
```

En este punto, los tres triángulos (el triángulo original y los dos más pequeños divididos) son semejantes entre sí.

- $\triangle ABC \sim \triangle ACD$
- $\triangle ABC \sim \triangle CBD$

Debido a que la razón de los lados correspondientes en triángulos semejantes es igual, se cumplen las siguientes relaciones:

1. Para $\triangle ABC$ y $\triangle ACD$:
   $$ \frac{c}{b} = \frac{b}{AD} \implies b^2 = c \cdot AD $$

2. Para $\triangle ABC$ y $\triangle CBD$:
   $$ \frac{c}{a} = \frac{a}{DB} \implies a^2 = c \cdot DB $$

Sumando estas dos ecuaciones:

$$ a^2 + b^2 = c \cdot DB + c \cdot AD = c \cdot (DB + AD) $$

Aquí, dado que $DB + AD = c$ (la longitud total de la hipotenusa),

$$ a^2 + b^2 = c \cdot c = c^2 $$

Por lo tanto, el teorema queda demostrado. Este enfoque demuestra de manera brillante la fusión del **álgebra** y la **geometría**.

---

## 3. Demostración del presidente James A. Garfield

James A. Garfield fue un político que más tarde se convirtió en el vigésimo presidente de Estados Unidos. En 1876, cuando era congresista, se publicó una demostración suya que calcula de dos maneras el área de un trapecio. A continuación se muestran la disposición y los cálculos. Véase [la explicación de la Mathematical Association of America](https://old.maa.org/press/periodicals/convergence/mathematical-treasure-james-a-garfields-proof-of-the-pythagorean-theorem).

Garfield coloca dos triángulos rectángulos congruentes dentro de un trapecio de modo que encierren un triángulo rectángulo isósceles cuyos catetos son las hipotenusas $c$. Los lados paralelos del trapecio miden $a$ y $b$, y su altura es $a+b$.

Coloque dos triángulos rectángulos congruentes (con longitudes de lado $a, b, c$) en línea recta a lo largo de un solo eje y conecte sus vértices para formar un trapecio.

El área del trapecio se puede calcular de dos formas diferentes.

**Método 1: Usando la fórmula del trapecio**
Las longitudes de los dos lados paralelos son $a$ y $b$, y la altura es $a + b$.
$$ \text{Área} = \frac{1}{2} \cdot (a + b) \cdot (a + b) = \frac{1}{2} (a^2 + 2ab + b^2) $$

**Método 2: Como la suma de las áreas de tres triángulos**
Dentro del trapecio, se encuentran los dos triángulos rectángulos originales y un triángulo rectángulo isósceles con dos lados de longitud $c$.
$$ \text{Área} = \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} c^2 \right) = ab + \frac{1}{2} c^2 $$

Dado que estas dos áreas son iguales, podemos establecer una ecuación:

$$ \frac{1}{2} (a^2 + 2ab + b^2) = ab + \frac{1}{2} c^2 $$

Multiplicando ambos lados por 2 y expandiendo se obtiene:

$$ a^2 + 2ab + b^2 = 2ab + c^2 $$

Al restar $2ab$ de ambos lados se deduce de forma brillante el **Teorema de [Pitágoras](/es/p/pythagoras/)**:

$$ a^2 + b^2 = c^2 $$

La demostración de Garfield, creada por alguien que era a la vez político y un talento matemático, se caracteriza por su simplicidad y su extrema facilidad de comprensión.

---

## 4. Reconstrucción de la prueba de Einstein mediante semejanza y razones de áreas

### De la semejanza a la razón de áreas

En sus notas autobiográficas, Einstein recordó que hacia los doce años encontró por su cuenta una «demostración» del teorema de [Pitágoras](/es/p/pythagoras/) usando triángulos semejantes. Sin embargo, no dejó escrita la demostración. Lo que sigue es una reconstrucción habitual basada en semejanza y razones de áreas, no una copia verificada de la prueba original de Einstein. Véase [esta explicación de la reconstrucción](https://www.newyorker.com/tech/annals-of-technology/einsteins-first-proof-pythagorean-theorem).

Desde el vértice del ángulo recto de un triángulo rectángulo, tracemos la altura a la hipotenusa. Así, el triángulo original queda dividido en dos triángulos rectángulos más pequeños, y los tres son semejantes.

En triángulos semejantes, la razón entre el área del triángulo y la del cuadrado construido sobre su hipotenusa es la misma. Llamemos $f$ a esa razón positiva. Las áreas de los triángulos cuyas hipotenusas miden $c$, $a$ y $b$ son entonces $fc^2$, $fa^2$ y $fb^2$.

El área del triángulo grande es la suma de las áreas de los dos pequeños, así que

$$
fc^2=fa^2+fb^2
$$

Al dividir entre $f$, obtenemos

$$
c^2=a^2+b^2
$$

El razonamiento usa la misma razón de áreas para triángulos semejantes y la aditividad del área; el análisis dimensional por sí solo no basta para establecer esa razón.

---

## Conclusión

El teorema de Pitágoras puede demostrarse con ideas distintas, como las áreas de cuadrados, los triángulos semejantes y la comparación de áreas en un trapecio. La sección sobre Einstein es una reconstrucción inspirada en sus recuerdos, no una prueba original suya que se conserve. El número de demostraciones depende de cómo se cuenten las variantes. Compararlas permite ver una misma relación desde distintas perspectivas matemáticas.

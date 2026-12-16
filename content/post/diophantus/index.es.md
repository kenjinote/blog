---
title: "Diofanto: El Padre del Álgebra y su Gran Legado"
description: "Una explicación detallada de la vida del antiguo matemático griego Diofanto, su obra maestra 'Arithmetica', las ecuaciones diofánticas y el misterio oculto en su epitafio."
slug: "diophantus"
date: 2026-09-20T18:40:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Diofanto"
  - "Álgebra"
  - "Matemáticas Griegas"
  - "Historia de las Matemáticas"
---

## 1. Introducción

A Diofanto se le llama a veces el padre del álgebra. Fue un matemático de la Antigüedad activo en Alejandría. Su *Arithmetica* influyó en las matemáticas posteriores del mundo islámico y de la Europa renacentista. La famosa nota marginal de Fermat en esta obra se refería a una afirmación que después se conocería como el Último Teorema de Fermat.

Este artículo presenta el contexto de Diofanto, la *Arithmetica* y las ecuaciones que llevan su nombre. También examina un poema matemático posterior conocido como su «epitafio». Al resolver su acertijo se obtiene 84, pero esa respuesta no es una prueba histórica de la edad real de Diofanto.

## 2. La Vida de [Diofanto](https://kenji.blog/es/p/diophantus/) y el Contexto Histórico

### 2.1

No se conservan fuentes contemporáneas que establezcan las fechas de nacimiento o muerte de Diofanto. Suele situársele en Alejandría durante el siglo III d. C., pero la cronología es incierta: «200–284» es una conjetura, no una vida documentada. Las referencias a Hipsicles y Teón solo permiten una datación amplia. [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/) resume esta incertidumbre.

### 2.2 La Cultura Helenística y Alejandría

Alejandría fue un importante centro de estudio durante los periodos helenístico y romano. Sin embargo, no hay pruebas de que Diofanto usara la Gran Biblioteca ni se conocen los estudiosos o textos que consultó. La influencia babilónica es una hipótesis debatida, no un hecho establecido sobre su formación.

```mermaid
timeline
    title "Línea de Tiempo Histórica Relacionada con Diofanto"
    "Siglo III a.C." : "Euclides escribe los 'Elementos'"
    "Siglo III d.C." : "Diofanto está activo en Alejandría" : "Escribe su obra principal 'Arithmetica'"
    "Finales del Siglo IV d.C." : "Una fuente posterior atribuye un comentario a Hipatia; la atribución es discutida"
    "Siglo VII d.C." : "Conquista islámica de Alejandría"
    "Siglo IX d.C." : "Progresan las traducciones al árabe"
    "Siglo XVII d.C." : "Fermat lee la traducción latina de 'Arithmetica'"
    "1993–1995" : "Wiles anuncia, corrige y publica la demostración con Taylor"
```

## 3. El Impacto de Su Obra Maestra *Arithmetica*

El mayor logro de [Diofanto](https://kenji.blog/es/p/diophantus/) es su libro *Arithmetica*, que se dice constaba de 13 volúmenes. Desafortunadamente, solo seis de ellos sobreviven en griego hoy en día, y se han descubierto cuatro más en traducción árabe.

### 3.1

Diofanto empleó abreviaturas para la incógnita y sus potencias; por eso su método suele describirse como álgebra sincopada. La ecuación siguiente es solo un ejemplo moderno de polinomio, no una ecuación conservada de Diofanto.

$$
3x^3 - 2x^2 + 5x - 1 = 0
$$


### 3.2

*Arithmetica* reúne problemas de ecuaciones determinadas e indeterminadas. El recuento depende de cómo se agrupen los textos; unos 130 problemas indeterminados es una estimación habitual, no el total de problemas de la obra. Diofanto buscaba sobre todo soluciones racionales positivas. Su tratamiento de las respuestas negativas y de conceptos como cero e irracionalidad debe entenderse en su contexto antiguo, no como una descripción de la matemática moderna. Véase [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/).

Como ejemplo moderno, la ecuación $4x+20=4$ tiene la solución $x=-4$. No consta que Diofanto planteara este problema; solo ilustra que una respuesta negativa queda fuera de las soluciones racionales positivas que solía buscar.

## 4. Ecuaciones Diofánticas

Hoy en día, el término "ecuación diofántica" se refiere a una **ecuación polinómica con coeficientes enteros para la cual solo se buscan soluciones enteras**. Aunque el propio [Diofanto](https://kenji.blog/es/p/diophantus/) también buscaba soluciones racionales, esto se desarrolló en una rama importante de la "teoría de números" en las matemáticas posteriores.

### 4.1 Ecuaciones Diofánticas Lineales

La ecuación diofántica más simple es una ecuación lineal con dos variables (ecuación diofántica lineal).

$$
ax + by = c \quad (a, b, c \text{ son números enteros})
$$

Se supone que $a$ y $b$ no son ambos cero. Una condición necesaria y suficiente para que esta ecuación tenga una solución entera $(x, y)$ es que el máximo común divisor de $a$ y $b$, $\gcd(a, b)$, divida a $c$ (Identidad de Bézout).

**Ejemplo:**
Considera la ecuación $4x + 6y = 8$.
Dado que $\gcd(4, 6) = 2$, y $2$ divide a $8$, existen soluciones enteras.
Una solución es $x = 2, y = 0$ ($4(2) + 6(0) = 8$).
Además, la solución general se puede expresar como $x = 2 + 3k, y = -2k$ (donde $k$ es cualquier número entero).

### 4.2 Ternas Pitagóricas y Ecuaciones Diofánticas No Lineales

La ecuación familiar del teorema de [Pitágoras](/es/p/pythagoras/) también es un tipo de ecuación diofántica.

$$
x^2 + y^2 = z^2
$$

Un conjunto de números enteros positivos $(x, y, z)$ que satisface esta ecuación se llama una **terna pitagórica**. Ejemplos famosos incluyen $(3, 4, 5)$ y $(5, 12, 13)$. En el Libro II, Problema 8 de la *Arithmetica*, [Diofanto](https://kenji.blog/es/p/diophantus/) aborda el problema de dividir un número cuadrado dado en la suma de dos cuadrados (por ejemplo, encontrar números racionales $x, y$ tales que $16 = x^2 + y^2$).

En el margen junto a este problema, [Pierre de Fermat](https://kenji.blog/es/p/fermat/), un juez y matemático aficionado francés del siglo XVII, dejó la siguiente nota:

> "Es imposible separar un cubo en dos cubos, o una cuarta potencia en dos cuartas potencias, o en general, cualquier potencia mayor que la segunda, en dos potencias iguales. He descubierto una demostración verdaderamente maravillosa de esto, que este margen es demasiado estrecho para contener."

**[Último Teorema de Fermat](https://kenji.blog/es/p/fermats-last-theorem/)**: para $n>2$, la ecuación $x^n+y^n=z^n$ no tiene soluciones enteras positivas. Andrew Wiles anunció una demostración en 1993; después de detectarse una laguna, la corrigió junto con Richard Taylor. La versión definitiva se publicó en 1995. Pasaron más de 350 años entre la nota de Fermat y la publicación de la demostración.

```mermaid
graph TD
    A["Ecuaciones Diofánticas"] --> B["Ecuaciones Lineales (ax + by = c)"]
    A --> C["Ecuaciones No Lineales"]
    C --> D["Ternas Pitagóricas (x^2 + y^2 = z^2)"]
    C --> E["Ecuación de Pell (x^2 - ny^2 = 1)"]
    D -.->|"Generalización por Fermat"| F["Último Teorema de Fermat (x^n + y^n = z^n, n>=3)"]
    B --> G["Resolución mediante el Algoritmo de Euclides"]
```

## 5.

El llamado «epitafio de Diofanto» no demuestra dónde estuvo su tumba ni cuánto vivió. Es un poema matemático posterior, recogido como *Antología griega* 14.126 y asociado tradicionalmente con Metrodoro. La compilación principal de la *Antología* se atribuye a Constantino Céfalas, hacia el año 900. El poema plantea un acertijo sobre una vida; no es un texto autobiográfico. [Un estudio académico](https://www.cambridge.org/core/books/poetry-and-number-in-graecoroman-antiquity/arithmetical-poems-in-ap-14/7E6F138C7C2FA3AFCF9C61F2428F2D3B) lo analiza como obra poética posterior.

### 5.1 El Contenido del Epitafio

> Aquí yace [Diofanto](https://kenji.blog/es/p/diophantus/). Los números cuentan la duración de su vida.
> Durante $\frac{1}{6}$ de su vida fue un niño.
> Después de $\frac{1}{12}$ más, su barba comenzó a crecer.
> Después de $\frac{1}{7}$ más, se casó.
> Cinco años después de su matrimonio, nació su hijo.
> Pero por desgracia, el hijo murió a la mitad de la edad de su padre.
> Cuatro años después de la muerte de su hijo, él también exhaló su último suspiro en dolor.

### 5.2 Solución mediante Ecuación

En el poema, sea $x$ la edad total. Sus etapas se expresan así:

$$
\frac{x}{6}+\frac{x}{12}+\frac{x}{7}+5+\frac{x}{2}+4=x
$$

El mínimo común múltiplo de 6, 12, 7 y 2 es 84. Al multiplicar por 84 y simplificar:

$$
14x+7x+12x+420+42x+336=84x \\
75x+756=84x \\
756=9x \\
x=84
$$

Por tanto, el poema atribuye a Diofanto 84 años dentro de su relato. Según sus condiciones, se casa a los 33 años, su hijo nace cinco años después, vive 42 años y Diofanto muere cuatro años más tarde. El resultado no es evidencia biográfica sobre el Diofanto histórico.

## 6.

Las obras de Diofanto se conservaron y estudiaron en los mundos bizantino e islámico. La *Suda*, una fuente posterior, relaciona a Hipatia con un comentario a la *Arithmetica*, pero la atribución es discutida y el comentario no se conserva.

Cuatro libros de la *Arithmetica* (IV–VII) sobreviven en una traducción árabe medieval atribuida a Qusta ibn Luqa. La transmisión de esa traducción plantea cuestiones que siguen estudiándose. Véase este [estudio crítico moderno](https://api.pageplace.de/preview/DT0400.9781351694971_A43413058/preview-9781351694971_A43413058.pdf#page=27).

## 7. Conclusión

Diofanto fue un importante matemático antiguo cuyo trabajo sobre problemas de números racionales influyó en la historia posterior del álgebra y la teoría de números. La respuesta «84» procede de un poema posterior y no establece cuánto vivió Diofanto.

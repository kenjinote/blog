---
title: "Gerd Faltings y la conjetura de Mordell"
description: "Un repaso de la trayectoria de Faltings, su demostración de la conjetura de Mordell y sus aportaciones a la geometría aritmética y la teoría de Hodge p-ádica."
slug: "faltings"
date: "2026-09-20T20:40:00+09:00"
image: "eyecatch-v2.png"
categories: ["mathematics", "biography"]
tags:
  - "Gerd Faltings"
  - "Teoría de números"
  - "Conjetura de Mordell"
  - "Medalla Fields"
  - "Geometría algebraica"
  - "Teoría de Hodge p-ádica"
---

## 1. Introducción

Gerd Faltings es uno de los principales matemáticos de la geometría aritmética. Su demostración de la conjetura de Mordell en 1983 se conoce hoy como el teorema de Faltings. Este artículo resume su trayectoria, las ideas centrales de esa demostración y sus aportaciones a la geometría de Arakelov y a la teoría de Hodge p-ádica.

## 2. Primeros años y carrera

Faltings nació en 1954 en Gelsenkirchen, Alemania. Desde 1972 estudió matemáticas en la Universidad de Münster y, tras interrumpir sus estudios para cumplir el servicio militar obligatorio, obtuvo en 1978 el doctorado en álgebra conmutativa bajo la dirección de Hans-Joachim Nastold. Pasó un año como investigador en Harvard, regresó a Münster y obtuvo la habilitación en 1981. En 1982 fue nombrado catedrático en la Universidad de Wuppertal. Véase la [biografía oficial del Premio Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 3. Demostración de la conjetura de Mordell

En 1983, Faltings demostró la conjetura de Mordell: una curva algebraica lisa y proyectiva de género al menos 2 sobre un cuerpo de números tiene solo un número finito de puntos racionales.

El enunciado de la conjetura es el siguiente:

> Una curva algebraica lisa y proyectiva sobre un cuerpo de números $K$ de género $g \ge 2$ tiene solo un número finito de puntos racionales sobre $K$.

El problema se convirtió en una cuestión central de la geometría aritmética porque relaciona la geometría de una curva con la aritmética de sus puntos racionales. Permaneció abierto durante 61 años, hasta que Faltings lo demostró en 1983.

La demostración de Faltings se apoyó en herramientas de geometría algebraica como la teoría de esquemas y la cohomología étale, asociadas a Grothendieck y otros matemáticos. También utilizó la geometría de Arakelov, desarrollada anteriormente por Suren Arakelov.

El artículo de Faltings de 1983 demuestra varios resultados de finitud para variedades abelianas, entre ellos el teorema de homomorfismos de Tate. Para llegar a la conjetura de Mordell se utilizan el teorema de finitud de Shafarevich y la reducción de Parshin. [artículo original de 1983](https://link.springer.com/article/10.1007/BF01388432)
```mermaid
graph TD
    A["Artículo de 1983"] --> B["Finitud de Shafarevich (variedades abelianas)"]
    A --> D["Teorema de homomorfismos de Tate"]
    B --> C["Finitud de curvas (Torelli)"]
    C -->|"Reducción de Parshin"| E["Conjetura de Mordell"]
    F["Geometría de Arakelov"] --> B
```

En términos matemáticos, si $C$ es una curva proyectiva lisa sobre un cuerpo de números $K$ y $g(C) \ge 2$, entonces $C(K)$ es finito.
$$ |C(K)| < \infty \quad \text{para } g(C) \ge 2 $$

Faltings recibió la Medalla Fields en el Congreso Internacional de Matemáticos celebrado en Berkeley en 1986.

En 2026, la Academia Noruega de Ciencias y Letras concedió a Faltings el Premio Abel por introducir herramientas poderosas en geometría aritmética y resolver las antiguas conjeturas diofánticas de Mordell y Lang. Véase el [anuncio oficial del Premio Abel](https://abelprize.no/article/2026/gerd-faltings-awarded-2026-abel-prize).

## 4. Geometría de Arakelov y altura de Faltings

La geometría de Arakelov, introducida por Suren Arakelov en la década de 1970, incorpora datos analíticos de los lugares infinitos a la geometría sobre el anillo de enteros de un cuerpo numérico. Así permite aplicar la teoría de intersección a objetos aritméticos.

Faltings aplicó esta geometría al estudio de variedades abelianas y empleó en argumentos de finitud el invariante aritmético que hoy se conoce como altura de Faltings. Los resultados relacionados aparecen en su [artículo original de 1983](https://link.springer.com/article/10.1007/BF01388432).

## 5. Aportaciones a la teoría de Hodge p-ádica

A partir de los trabajos previos de Fontaine y otros investigadores, Faltings desarrolló resultados de comparación entre la cohomología étale p-ádica y la cohomología de De Rham. En su artículo de 1988 utilizó las matemáticas «casi» para demostrar un teorema de comparación p-ádico para variedades lisas y propias.

Para una variedad lisa y propia $X$ sobre una extensión finita $K/\mathbb{Q}_p$, el isomorfismo de comparación tiene la forma

$$
H^i_{\mathrm{et}}(X_{\overline K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \cong H^i_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.
$$

Aquí $B_{\mathrm{dR}}$ es un anillo de períodos p-ádico y el isomorfismo es compatible con la acción de Galois. Véanse el teorema y sus hipótesis en el [artículo de Faltings de 1988](https://doi.org/10.1090/S0894-0347-1988-0924705-1).

Este marco de comparación y las ideas de las matemáticas «casi» influyeron en desarrollos posteriores de la geometría aritmética, entre ellos la teoría de los espacios perfectoid de Scholze.

## 6. Trayectoria posterior e investigación actual

Faltings se incorporó como profesor a la Universidad de Princeton en 1985 y regresó a Alemania en 1994 para trabajar en el Instituto Max Planck de Matemáticas de Bonn. En 1995 pasó a ser director del instituto. Desde que fue nombrado director emérito en 2023, ha continuado investigando en geometría aritmética. Véase la [biografía oficial del Premio Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 7. Conclusión

Faltings demostró la conjetura de Mordell y contribuyó al desarrollo de la geometría aritmética y de la teoría de Hodge p-ádica. Su resultado de 1983 se conoce hoy como el teorema de Faltings. El Premio Abel de 2026 reconoció sus contribuciones a la geometría aritmética y la resolución de las conjeturas de Mordell y Lang.

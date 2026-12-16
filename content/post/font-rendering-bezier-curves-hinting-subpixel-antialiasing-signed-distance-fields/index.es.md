---
title: "Por qué el texto diminuto se mantiene nítido y legible: Matemáticas del renderizado de fuentes, curvas de Bézier, VM de hinting y antialiasing subpíxel"
description: "Guía técnica del renderizado de texto pequeño: contornos de Bézier, rasterización, hinting TrueType opcional, filtros LCD subpíxel, composición de color y alternativas SDF/MSDF y GPU con sus límites."
slug: "font-rendering-bezier-curves-hinting-subpixel-antialiasing-signed-distance-fields"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciencias de la Computación"
tags:
  - "Computer Graphics"
  - "Typography"
  - "Computational Geometry"
  - "Signal Processing"
  - "Computer Science"
math: true
draft: false
---

Al mostrar texto pequeño, los trazos finos pueden cambiar de cobertura, desaparecer o unirse según su posición respecto de la cuadrícula de píxeles. Los renderizadores combinan, según la fuente y el dispositivo, el trazado de contornos, el hinting opcional y el antialiasing para equilibrar legibilidad y fidelidad. El tamaño nominal no implica que cada glifo ocupe una celda cuadrada de esas dimensiones.

El renderizado de fuentes no elimina los límites del muestreo. Este artículo presenta métodos geométricos, de rasterización y de GPU; el procesamiento concreto depende de la fuente, el renderizador, la configuración y la pantalla.

---

## 1. De la tiranía de los mapas de bits a las fuentes de contorno independientes de la resolución

Los primeros sistemas informáticos dependían de <strong>fuentes de mapa de bits (Bitmap Fonts)</strong>, que almacenaban cada glifo como una matriz binaria $M \in \{0, 1\}^{H \times W}$. Aunque eran nítidas a su tamaño nativo, sufrían de una <strong>dependencia total de la resolución</strong>: escalar o rotar el texto producía bordes dentados o borrosos, y los mapas de bits de $72\,\text{DPI}$ para pantalla eran inútiles en impresoras láser de $300\,\text{DPI}$ o filmadoras de $2400\,\text{DPI}$.

La solución llegó con las <strong>fuentes vectoriales de contorno (Outline Fonts)</strong>: primero <strong>PostScript Type 1</strong> (1984) de <strong>John Warnock</strong> y <strong>Chuck Geschke</strong> en Adobe (basado en curvas de Bézier cúbicas), seguido por <strong>TrueType</strong> (1991, con contornos cuadráticos `glyf` e instrucciones de hinting opcionales). Un rasterizador compatible puede ejecutar esas instrucciones en una máquina virtual basada en pila. OpenType admite contornos TrueType (`glyf`) y CFF (`CFF`/`CFF2`).

```mermaid
flowchart TD
    A["Archivo de fuente OpenType<br/>(.ttf u .otf)"] --> B["① Modelado de texto<br/>Unicode → glifos<br/>y posiciones"]
    B --> C["② Extraer y escalar contornos<br/>EM → cuadrícula de píxeles"]
    C --> D["③ Hinting opcional<br/>Depende de fuente y renderizador"]
    D --> E["④ Rasterizar curvas<br/>Aproximación y regla de relleno"]
    E --> F["⑤ Cobertura de píxeles<br/>Escala de grises o LCD opcional"]
    F --> G["⑥ Composición de color<br/>Salida según la gestión del color"]
```

---

## 2. Geometría computacional de contornos: Polinomios de Bernstein y curvas de Bézier

### Las cuatro propiedades fundamentales de la base de Bernstein

Una representación como función $y=f(x)$ no puede describir directamente tangentes verticales. Las curvas polinómicas paramétricas, como las de Bézier, sí pueden; las distintas bases tienen propiedades numéricas y de edición diferentes. <strong>Paul de Casteljau</strong> (Citroën, 1959) y <strong>Pierre Bézier</strong> (Renault, 1962) definieron curvas paramétricas mediante los <strong>polinomios base de Bernstein</strong> de grado $n$ y $n+1$ puntos de control $\mathbf{P}_0, \dots, \mathbf{P}_n \in \mathbb{R}^2$:

$$\mathbf{B}_n(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i, \qquad B_{i,n}(t) = \binom{n}{i} (1 - t)^{n - i} t^i, \qquad t \in [0, 1]$$

1. <strong>No negatividad, partición de la unidad y propiedad de la envolvente convexa</strong>:
   Para todo $t \in [0, 1]$ se cumple $B_{i,n}(t) \ge 0$, y por el teorema del binomio la suma de todos los polinomios base es idénticamente $1$:
   $$\sum_{i=0}^{n} B_{i,n}(t) = \bigl((1 - t) + t\bigr)^n = 1$$
   Al ser una combinación convexa, toda la curva $\mathbf{B}_n(t)$ se encuentra en la <strong>envolvente convexa (Convex Hull)</strong> de sus puntos de control. Esta envolvente proporciona un límite para la curva; calcularla depende del número de puntos de control.
2. <strong>Invariancia afín</strong>:
   Para cualquier transformación afín $\Phi(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$, se cumple $\Phi(\mathbf{B}_n(t)) = \sum B_{i,n}(t)\,\Phi(\mathbf{P}_i)$: basta con transformar los puntos de control.
3. <strong>Interpolación de extremos y control de tangentes</strong>:
   $\mathbf{B}_n(0) = \mathbf{P}_0$, $\mathbf{B}_n(1) = \mathbf{P}_n$, con derivadas en los extremos $\mathbf{B}_n'(0) = n(\mathbf{P}_1 - \mathbf{P}_0)$ y $\mathbf{B}_n'(1) = n(\mathbf{P}_n - \mathbf{P}_{n-1})$.
4. <strong>Propiedad de disminución de la variación</strong>:
   Ninguna línea recta puede cortar una curva de Bézier más veces de las que corta a su polígono de control.

---

### Curvas cuadráticas ($n=2$, TrueType) vs. Curvas cúbicas ($n=3$, OpenType CFF)

- <strong>Curvas de Bézier cuadráticas ($n=2$, tabla `glyf` de TrueType)</strong>:
  $$\mathbf{B}_2(t) = (1-t)^2 \mathbf{P}_0 + 2(1-t)t \mathbf{P}_1 + t^2 \mathbf{P}_2$$
En el formato TrueType `glyf`, el punto medio de dos puntos de control consecutivos fuera de la curva se trata como un punto implícito sobre ella. Así no es necesario guardar sus coordenadas por separado; el ahorro real depende de la fuente y su codificación.
- <strong>Curvas de Bézier cúbicas ($n=3$, PostScript / tabla `CFF` de OpenType)</strong>:
  $$\mathbf{B}_3(t) = (1-t)^3 \mathbf{P}_0 + 3(1-t)^2 t \mathbf{P}_1 + 3(1-t)t^2 \mathbf{P}_2 + t^3 \mathbf{P}_3$$
  Dado que la segunda derivada de una curva cuadrática es constante ($\mathbf{B}_2''(t) = \text{const}$), un solo segmento cuadrático jamás puede representar un <strong>punto de inflexión</strong> (como la espina dorsal de la letra «`S`»). Las curvas cúbicas tienen segunda derivada lineal en $t$, lo que permite capturar puntos de inflexión en un único segmento y controlar independientemente la curvatura $G^2$ en ambos extremos.

| Característica | Bézier cuadrática ($n=2$, TrueType `glyf`) | Bézier cúbica ($n=3$, OpenType `CFF`) |
| :--- | :--- | :--- |
| <strong>Ecuación paramétrica $\mathbf{B}(t)$</strong> | $(1-t)^2\mathbf{P}_0 + 2(1-t)t\mathbf{P}_1 + t^2\mathbf{P}_2$ | $(1-t)^3\mathbf{P}_0 + 3(1-t)^2t\mathbf{P}_1 + 3(1-t)t^2\mathbf{P}_2 + t^3\mathbf{P}_3$ |
| <strong>Puntos de inflexión por segmento</strong> | $0$ (arco de parábola, signo de curvatura fijo) | Hasta $2$ (representa la espina de la «`S`» en 1 segmento) |
| <strong>Grados de libertad (tangentes fijas)</strong> | $0$ ($\mathbf{P}_1$ bloqueado en la intersección tangente) | $2$ (longitudes de manejadores ajustan curvatura $G^2$) |
| <strong>Compresión binaria</strong> | Puntos medios implícitos $\mathbf{M} = \frac{1}{2}(\mathbf{P}_1 + \mathbf{P}_2)$ | Subrutinas CharString en pila y codificación delta |

El <strong>algoritmo de De Casteljau</strong> calcula las subdivisiones mediante interpolaciones repetidas: $\mathbf{P}_i^{(r)}(t) = (1-t)\mathbf{P}_i^{(r-1)}(t) + t\mathbf{P}_{i+1}^{(r-1)}(t)$. En coordenadas enteras, una interpolación en el punto medio puede calcularse con una suma y un desplazamiento a la derecha, pero necesita una regla de redondeo. La <strong>fórmula de Wang</strong> permite estimar el número de segmentos para una tolerancia geométrica dada:

$$N = \left\lceil \sqrt{ \frac{n(n-1)}{8\tau} \max_{0 \le i \le n-2} \|\mathbf{P}_{i+2} - 2\mathbf{P}_{i+1} + \mathbf{P}_i\| } \right\rceil$$

La fórmula supone que los puntos de control y la tolerancia $\tau$ usan la misma unidad. Los renderizadores emplean distintos métodos de aplanamiento; no implica que todos eviten la recursión.

---

## 3. Rasterización por línea de barrido: Número de devanado e integración trapezoidal

### Regla par-impar vs. Regla del número de devanado no nulo

La <strong>regla par-impar (Even-Odd)</strong> cuenta los cruces de contorno módulo dos. Una región rodeada por contornos superpuestos puede clasificarse como exterior; que eso produzca una abertura visible depende de cómo se construye la forma y de la regla de relleno elegida. La <strong>regla del número de devanado no nulo</strong> suma los cruces con signo y rellena los puntos cuyo número de devanado no es cero.

$$w(P) = \frac{1}{2\pi} \oint_{\partial\Gamma}d\theta, \qquad w(P)=\sum_{\text{crossings}}\operatorname{sgn}(\Delta y), \qquad \text{relleno si }w(P)\ne0$$

Los contornos de igual orientación suman sus contribuciones en las zonas superpuestas. La orientación y el resultado concretos dependen del formato y del diseño; la regla no determina por sí sola el comportamiento de una fuente variable.

### Estimación de área para contornos aproximados

Algunos rasterizadores acumulan contribuciones de área con signo de un contorno ya aproximado y reconstruyen los valores por fila mediante una suma prefija. Para un segmento lineal dentro de una columna, con desplazamiento vertical con signo $\Delta y$ y posición horizontal media normalizada $\bar{x}$, las contribuciones pueden escribirse así:

$$\text{delta\_area}[i] \mathrel{+}= (1-\bar{x})\Delta y, \qquad \text{delta\_cover}[i+1] \mathrel{+}= \Delta y$$

El cálculo de área se refiere a esa geometría lineal. La aproximación de las curvas de Bézier y el redondeo numérico siguen siendo fuentes de error; las implementaciones y la conversión a cobertura de píxel varían. Esto no asegura cobertura exacta de la curva original ni una cuantización fija de 256 niveles.

---

## 4. Hinting TrueType opcional y máquina virtual

Como ejemplo simplificado, un trazo de $0{,}8$ píxeles de ancho puede caer casi dentro de una columna o cruzar un límite del píxel y repartirse entre dos. La cobertura concreta depende de la fuente y el rasterizador.

Los contornos TrueType pueden incluir instrucciones opcionales. Su ejecución depende de las tablas de la fuente y del rasterizador; no todas las fuentes TrueType contienen bytecode de hinting.

Los sistemas operativos y las bibliotecas combinan de forma distinta el hinting, el antialiasing en escala de grises, el posicionamiento subpíxel y los filtros LCD. El comportamiento cambia según la versión, la fuente, la configuración y la pantalla; las etiquetas de un sistema operativo no describen una canalización fija.

---

## 5. Renderizado LCD subpíxel y composición de color

Algunos paneles LCD tienen franjas RGB regulares. En pantallas compatibles, el renderizado subpíxel puede colocar los bordes de los glifos con mayor precisión horizontal. No triplica la resolución horizontal general de la pantalla; influyen la disposición del panel, el filtrado y las condiciones de visualización.

Las coberturas subpíxel sin filtrar pueden producir halos de color. Los filtros LCD son decisiones específicas de cada implementación, no un único núcleo universal de ClearType. FreeType ofrece filtros configurables; su filtro predeterminado `FT_LCD_FILTER_DEFAULT` usa cinco coeficientes $\frac{1}{256}[8,77,86,77,8]$.

Al componer colores, hay que considerar el espacio de color y la canalización de salida. La función de transferencia sRGB es por tramos; una ley de potencia con $\gamma\approx2.2$ solo es una aproximación. Para mezclar en luz lineal, primero se decodifican los colores, después se aplica la cobertura y, por último, se vuelve a codificar:

$$C_{\mathrm{out},c}=T_{\mathrm{sRGB}}\!\left(\alpha_c T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{fg},c})+(1-\alpha_c)T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{bg},c})\right), \quad c\in\{R,G,B\}$$

Por ejemplo, con negro y blanco y una cobertura de $0{,}5$, promediar directamente los valores codificados sRGB produce $0{,}5$; promediar en luz lineal y volver a codificar en sRGB produce aproximadamente $0{,}735$. La canalización utilizada depende del renderizador; el grosor aparente no se explica por una única causa gamma.

---

## 6. La era de la GPU: SDF, MSDF (`msdfgen`) y shaders directos de Bézier (`Slug`)

```mermaid
flowchart TD
    subgraph CPU["Rasterización en CPU (FreeType / DirectWrite)"]
        C1["Contornos y hinting opcional"] --> C2["Rasterización y estimación de cobertura; el método varía"]
        C2 --> C3["Mapa de bits o caché de glifos<br/>El escalado puede requerir volver a rasterizar"]
    end
    subgraph MSDF["Campos de distancia en GPU (Valve SDF / Chlumský MSDF)"]
        S1["Horneado offline del campo de distancia con signo"] --> S2["MSDF: Codificación RGB de aristas para preservar esquinas"]
S2 --> S3["d = median(r, g, b) y suavizado del borde<br/>Mejora la conservación de esquinas; limitada por la resolución"]
    end
    subgraph Slug["Renderizado en GPU: proyectos y métodos distintos"]
        G1["Slug: contornos vectoriales directamente en GPU"] --> G2["Calidad y rendimiento dependen de la implementación"]
        V1["Vello: proyecto independiente de renderizado 2D"]
    end
```

Para gráficos 3D en tiempo real, <strong>Chris Green (Valve, 2007)</strong> introdujo los <strong>campos de distancia con signo (SDF)</strong> que almacenan la distancia euclidiana $d(\mathbf{p})$ al contorno. Para evitar que las esquinas agudas se redondeen al ampliar, <strong>Viktor Chlumský (2015)</strong> presentó el método <strong>MSDF (`msdfgen`)</strong>, que codifica grupos de aristas en canales RGB y usa la mediana para mejorar la reconstrucción de esquinas. El resultado sigue sujeto a la resolución, la coloración de aristas y la interpolación:

$$d_{\text{MSDF}} = \operatorname{median}(r, g, b) = \max\Bigl(\min(r, g),\; \min\bigl(\max(r, g),\; b\bigr)\Bigr)$$

`Slug`, de Eric Lengyel, renderiza contornos vectoriales directamente en la GPU sin un atlas de glifos precalculado. `Vello` es un proyecto independiente de renderizado 2D con otra arquitectura. La calidad y el rendimiento dependen de la implementación y la escena; no se garantizan resultados sin artefactos en todos los casos.
## Referencias
- [Microsoft OpenType: TrueType fundamentals](https://learn.microsoft.com/en-us/typography/opentype/spec/ttch01)
- [Microsoft: ClearType antialiasing and supported LCD layout](https://learn.microsoft.com/en-us/windows/win32/gdi/cleartype-antialiasing)
- [FreeType API: LCD subpixel rendering and filter weights](https://freetype.org/freetype2/docs/reference/ft2-lcd_rendering.html)
- [Chlumský, Sloup, and Šimeček: Improved Corners with Multi-Channel Signed Distance Fields (2018)](https://dcgi.fel.cvut.cz/en/publications/2018/sloup-cgf-msdf/)
- [Lengyel: GPU-Centered Font Rendering Directly from Glyph Outlines (JCGT, 2017)](https://jcgt.org/published/0006/02/02/)
- [Lengyel: A Decade of Slug (2026)](https://terathon.com/blog/decade-slug.html)
- [Vello renderer architecture](https://github.com/linebender/vello/blob/main/ARCHITECTURE.md)
- [W3C CSS Color 4: sRGB y luz lineal](https://www.w3.org/TR/css-color-4/)
- [Khronos: definición de `smoothstep` en GLSL](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.1.20.pdf)

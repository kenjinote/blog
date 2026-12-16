---
title: "Dimensión Fractal y Medida de Hausdorff: La Ciencia de las Dimensiones Fraccionarias y la Autosimilitud Más Allá de la Barrera Entera"
description: "El conjunto de Mandelbrot, la paradoja de la costa y las dimensiones fraccionarias entre 1 y 2 dimensiones. El orden natural revelado por la geometría y la teoría de la medida."
slug: "fractal-dimension-hausdorff-measure"
date: "2026-10-03T05:00:00+09:00"
categories: ["mathematics", "physics"]
tags: ["fractal", "hausdorff-dimension", "mandelbrot", "measure-theory"]
image: "eyecatch.jpg"
---

## Introducción: Repensando el concepto de dimensión

El espacio que experimentamos cotidianamente se reconoce como un espacio euclidiano de 3 dimensiones. Una línea sobre el papel es unidimensional, un plano es bidimensional y un cuerpo sólido es tridimensional. Esta es una intuición firme que ha sido la base de la percepción espacial humana durante miles de años desde Euclides en la antigua Grecia. Sin embargo, al observar las formas complejas de la naturaleza, este paradigma de "dimensión entera" se enfrenta a una limitación decisiva. Las nubes no son esferas, las montañas no son conos y las costas no son arcos circulares. Muchas de las formas que se encuentran en el mundo natural, como las ramas de los árboles, las redes de vasos sanguíneos y las trayectorias de los rayos, tienen una "rugosidad" (roughness) que es fundamentalmente diferente de los objetos de la geometría euclidiana suave.

La "geometría fractal" nació como un nuevo lenguaje matemático para describir esta complejidad del mundo natural. Y lo que sustenta su raíz teórica es el concepto de "medida de Hausdorff" y la "dimensión de Hausdorff" asociada, conceptos nacidos de las profundidades del análisis real y la teoría de la medida. En este artículo, explicaremos exhaustivamente cómo se definen y calculan las dimensiones fractales, y cómo se aplican a la comprensión de los fenómenos naturales, desde la geometría intuitiva hasta la rigurosa teoría de la medida.

---

## Capítulo 1: Los límites de la geometría euclidiana y la "rugosidad de la naturaleza"

### La pregunta de Benoit Mandelbrot "¿Cuánto mide la costa de Gran Bretaña?"

Hay una famosa pregunta que simboliza el amanecer de la geometría fractal. "¿Cuánto mide la costa de Gran Bretaña?" (How Long Is the Coast of Britain?), es el título de un artículo publicado por Benoit Mandelbrot en la revista científica "Science" en 1967.

A primera vista, esta pregunta parece ser un mero problema de topografía. Sin embargo, en el fondo se esconde una profunda paradoja. Supongamos que aproximamos la costa para medir su longitud utilizando una regla de cierta longitud (por ejemplo, longitud $\eta = 100 \text{ km}$). ¿Qué sucede con la longitud total medida si hacemos que la longitud de la regla sea cada vez más pequeña ($\eta = 10 \text{ km}, 1 \text{ km}, 1 \text{ m}, \dots$)? Si se trata de una curva suave (como un círculo o una parábola), a medida que la regla se hace más pequeña, converge a un cierto valor finito constante. Esta es la definición clásica de la longitud de una curva (longitud de arco).

La precisión con la que se puede medir una costa real depende de la resolución del mapa y del terreno descrito. Una regla más corta puede incluir bahías y irregularidades menores y aumentar la medida. La relación empírica solo está respaldada en un intervalo finito de escalas.

### El efecto Richardson

Esta dependencia de la escala se conoce a partir de las mediciones empíricas del meteorólogo Lewis Fry Richardson. Midió fronteras y costas con distintas escalas; Mandelbrot analizó esos resultados en su artículo de 1967. La bibliografía cita el trabajo pertinente de Richardson en *General Systems Yearbook* 6 (1961).

$$ L(\eta) \propto \eta^{1-D} $$

En esta ley de potencias empírica, $D$ es un exponente estimado a partir de datos de medición. Mandelbrot lo interpretó como dimensión fractal dentro de un intervalo de escalas adecuado; esto no significa que exista una dimensión fija para todas las escalas.

En el modelo de una curva suave, $D=1$ y la longitud no depende de la escala. A partir de los datos de Richardson, Mandelbrot estimó $D \approx 1{,}25$ para la costa occidental de Gran Bretaña. Si se prolonga matemáticamente el modelo hasta $\eta \to 0$, la longitud diverge cuando $D>1$, pero la ley empírica no se midió hasta ese límite. Las costas reales tienen escalas características inferior y superior determinadas por el terreno y el material. Al comunicar una medición, conviene indicar la escala, el mapa y la definición de costa utilizados.

---

## Capítulo 2: Autosimilitud y dimensión de similitud

La palabra fractal (fractal) proviene de la palabra latina "fractus" (roto, fragmentado), acuñada por Mandelbrot. Una de las características más fundamentales de un fractal es la "autosimilitud" (self-similarity). Se refiere a la propiedad de que cuando se amplía el todo, contiene la misma estructura que el todo en sí mismo.

Aprovechando esta autosimilitud, podemos derivar una definición intuitiva de dimensión llamada "Dimensión de Similitud" (Similarity Dimension).

### Derivación intuitiva de la dimensión de similitud $D$

Consideremos las propiedades de las figuras euclidianas suaves.
- Si un segmento de línea unidimensional se reduce a una escala de $1/r$, se necesitan $r^1$ segmentos reducidos para formar el segmento original.
- Si un cuadrado bidimensional se reduce a $1/r$ en cada lado, se necesitan $r^2$ cuadrados pequeños para formar el cuadrado original.
- Si un cubo tridimensional se reduce a $1/r$ en cada lado, se necesitan $r^3$ cubos pequeños para formar el cubo original.

En general, cuando una figura en un espacio de dimensión $d$ se reduce a $1/r$, el número de copias necesarias $N$ para reconstruir la figura original satisface la relación:
$$ N = r^d $$
Tomando el logaritmo de ambos lados de esta ecuación,
$$ \log N = d \log r $$
y resolviendo para la dimensión $d$, se puede definir de la siguiente manera:

$$ d = \frac{\log N}{\log r} $$

La "dimensión de similitud" es una extensión de esta definición a figuras autosimilares que no tienen una dimensión entera.

$$ D_s = \frac{\log N}{\log(1/r)} $$

Para un conjunto autosimilar generado por aplicaciones de semejanza, su dimensión de semejanza coincide con la dimensión de Hausdorff cuando se cumple la condición del conjunto abierto.

Aquí, $r$ es la tasa de reducción ($0 < r < 1$), y $N$ es el número necesario de estas figuras reducidas para cubrir completamente la figura original. (Si $r$ se toma como la tasa de reducción, el denominador es $\log(1/r)$. Tenga en cuenta la definición de los símbolos, ya que en el ejemplo anterior $r$ era el factor de aumento).

### Conjunto de Cantor (Cantor Set)

Introducido por Georg Cantor en 1883, este conjunto es uno de los contraejemplos más importantes en la teoría de la medida.
El método de construcción es el siguiente:
1. Comience con el intervalo $[0, 1]$ (paso 0).
2. Elimine el tercio central $(1/3, 2/3)$ (paso 1: los intervalos son $[0, 1/3] \cup [2/3, 1]$).
3. Elimine el tercio central de cada intervalo restante.
4. Repita esto infinitamente.

El conjunto obtenido en el límite (el conjunto ternario de Cantor) tiene autosimilitud. Está compuesto por $2$ copias del todo reducidas a $1/3$.
Por lo tanto, la dimensión de similitud es
$$ D = \frac{\log 2}{\log 3} \approx 0.6309 $$
Este es un conjunto que es mayor que 0 dimensiones (puntos) y menor que 1 dimensión (líneas). Sorprendentemente, la medida de Lebesgue (longitud) de este conjunto es $0$, pero contiene un número infinito no numerable de puntos.

### Curva de Koch (Koch Curve)

Es una curva continua pero no diferenciable en ninguna parte, ideada por Helge von Koch en 1904.
1. Divida un segmento de línea en 3 partes iguales.
2. Reemplace la sección central por dos lados de un triángulo equilátero que tiene a esta sección como base.
3. Repita esto para todos los segmentos de línea.

En una operación, la longitud del segmento se multiplica por $4/3$. Si se repite infinitamente, la longitud se convierte en $(4/3)^\infty \to \infty$ (longitud infinita). Por otro lado, el área encerrada por esto (el copo de nieve de Koch) es finita. La dimensión de similitud de esta curva, que tiene un área cero y una longitud infinita, se forma mediante el agrupamiento de $N = 4$ copias con una tasa de reducción $r = 1/3$, por lo que
$$ D = \frac{\log 4}{\log 3} \approx 1.2618 $$

### Triángulo de Sierpinski (Sierpinski Gasket)

Es una figura que se obtiene repitiendo la operación de ahuecar un triángulo invertido en el centro de un triángulo equilátero.
Dado que consta de $N = 3$ copias con una tasa de reducción $r = 1/2$, la dimensión de similitud es
$$ D = \frac{\log 3}{\log 2} \approx 1.5849 $$
El área (medida de Lebesgue bidimensional) es 0, pero la longitud unidimensional es infinita.

---

## Capítulo 3: Definición rigurosa de la medida exterior de Hausdorff y la dimensión de Hausdorff

La dimensión de similitud es intuitiva y fácil de calcular, pero solo se aplica a figuras estrictamente autosimilares. En 1918, Felix Hausdorff estableció un marco basado en la teoría de la medida para dimensiones más generales. Mandelbrot no introdujo la dimensión de Hausdorff; su artículo de 1967 ayudó a difundir los fractales y la relación de escala de Richardson.

En 1918, Felix Hausdorff amplió el método de la teoría de la medida de Carathéodory para definir la medida exterior de dimensión $d$ para cualquier número real no negativo $d$.

### $\delta$-cubrimiento ($\delta$-cover)

Considere un subconjunto $E$ de $\mathbb{R}^n$. Para cualquier $\delta > 0$, si una familia de subconjuntos $\{U_i\}_{i=1}^\infty$ de $E$ satisface
$$ E \subset \bigcup_{i=1}^\infty U_i \quad \text{y} \quad \operatorname{diam}(U_i) \leq \delta $$
a esto se le llama un **$\delta$-cubrimiento** de $E$. Aquí, $\operatorname{diam}(U_i)$ es el diámetro (distancia suprema) $\sup_{x,y \in U_i} \|x - y\|$ de $U_i$.

### Medida exterior de Hausdorff $\mathcal{H}^d(E)$

Fijamos un número real no negativo $d \geq 0$. Para cualquier $\delta$-cubrimiento $\{U_i\}$ de $E$, consideramos la suma de la potencia $d$ de cada diámetro, y tomamos su ínfimo.

$$ \mathcal{H}_\delta^d(E) = \inf \left\{ \sum_{i=1}^\infty (\operatorname{diam} U_i)^d \mathrel{\Big|} \{U_i\} \text{ es un } \delta\text{-cubrimiento de } E \right\} $$

Al disminuir $\delta$, se reduce la familia de recubrimientos admisibles. Por tanto, $\mathcal{H}_\delta^d(E)$ no disminuye y existe el límite cuando $\delta \to 0$ (incluido $\infty$).

$$ \mathcal{H}^d(E) = \lim_{\delta \to 0} \mathcal{H}_\delta^d(E) = \sup_{\delta > 0} \mathcal{H}_\delta^d(E) $$

A esta $\mathcal{H}^d(E)$ se le llama **medida de Hausdorff de dimensión $d$**. Todo conjunto de Borel es medible en el sentido de Carathéodory respecto de la medida exterior de Hausdorff. Por tanto, su restricción a la σ-álgebra de Borel es una medida numerablemente aditiva.

En el caso de una dimensión entera $d = n$, $\mathcal{H}^n(E)$ difiere de la medida de Lebesgue habitual de dimensión $n$ solo por una multiplicación constante (si se ajusta la constante de normalización, coinciden completamente).

### La dimensión de Hausdorff $\dim_H(E)$ como un valor crítico de salto

La propiedad más importante de la medida de Hausdorff es el comportamiento de $\mathcal{H}^d(E)$ cuando se cambia el valor de $d$.
Supongamos que para un cierto $d$, $\mathcal{H}^d(E) < \infty$. Entonces, para cualquier $s > d$,
$$ \sum (\operatorname{diam} U_i)^s = \sum (\operatorname{diam} U_i)^{s-d} (\operatorname{diam} U_i)^d \leq \delta^{s-d} \sum (\operatorname{diam} U_i)^d $$
Cuando $\delta \to 0$, $\delta^{s-d} \to 0$, por lo que $\mathcal{H}^s(E) = 0$.
Por el contrario, si $\mathcal{H}^s(E) > 0$, entonces para cualquier $d < s$, $\mathcal{H}^d(E) = \infty$.

Si $d < \dim_H(E)$, entonces $\mathcal{H}^d(E)=\infty$; si $d > \dim_H(E)$, entonces $\mathcal{H}^d(E)=0$. En el valor crítico $d=\dim_H(E)$, la medida depende del conjunto y puede ser cero, finita positiva o infinita.

$$ \dim_H(E) = \inf \{ d \geq 0 \mid \mathcal{H}^d(E) = 0 \} = \sup \{ d \geq 0 \mid \mathcal{H}^d(E) = \infty \} $$

La abrumadora belleza de esta definición reside en el hecho de que la dimensión está determinada única y estrictamente para los subconjuntos de cualquier espacio métrico, incluso si el conjunto objetivo $E$ no tiene autosimilitud o es un conjunto patológico. Las dimensiones de Hausdorff del conjunto de Cantor y la curva de Koch coinciden exactamente con la dimensión de similitud descrita anteriormente.

---

## Capítulo 4: Dimensión de recuento de cajas (dimensión de capacidad), dimensión de información y dimensión de empaquetamiento

Como la definición exige tomar el ínfimo sobre todos los recubrimientos admisibles y después calcular un límite, el cálculo directo para un conjunto general puede ser difícil. Por eso, en las aplicaciones se usan a menudo magnitudes más fáciles de estimar a partir de datos, como la dimensión de recuento de cajas.

### Dimensión de recuento de cajas (Dimensión de capacidad, Box-counting Dimension)

Dividamos el espacio en cajas de una cuadrícula de lado $\varepsilon$ y sea $N(\varepsilon)$ el número de cajas que intersectan el conjunto $E$.

Aquí usamos la definición estándar de dimensión de recuento de cajas para un conjunto acotado $E$.
Las dimensiones box inferior y superior se definen mediante los límites inferior y superior correspondientes:

$$ \underline{\dim}_B(E) = \liminf_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon}, \qquad \overline{\dim}_B(E) = \limsup_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{-\log \varepsilon} $$

Si ambos límites coinciden, su valor común es la dimensión box-counting. Si no coinciden, se distinguen las dimensiones inferior y superior.

Esta definición es sumamente práctica y constituye la base del algoritmo (método de cobertura) para estimar la dimensión fractal en el análisis de imágenes y otros campos. Sin embargo, también tiene deficiencias matemáticas. Por ejemplo, la dimensión de recuento de cajas del conjunto de números racionales $\mathbb{Q} \cap [0,1]$ es $1$, pero la dimensión de Hausdorff es $0$ porque es un conjunto numerable. En general, se cumple que $\dim_H(E) \leq \underline{\dim}_B(E) \leq \overline{\dim}_B(E)$.

### Dimensión de información (Information Dimension) y dimensión generalizada

Si un conjunto fractal tiene una distribución no uniforme, simplemente contar cajas no es suficiente. Suponiendo que la medida (probabilidad) contenida en cada caja $i$ es $P_i$, la dimensión de información $D_1$ se define utilizando la entropía de Shannon $I(\varepsilon) = - \sum P_i \log P_i$:

$$ D_1 = \lim_{\varepsilon \to 0} \frac{\sum P_i \log P_i}{\log \varepsilon} $$

La dimensión de información $D_1$ se define cuando existe este límite; de lo contrario, se distinguen las dimensiones de información inferior y superior.

Además, esto evoluciona hacia el concepto de la dimensión generalizada (dimensión de Rényi) $D_q$ en la teoría "multifractal" basada en la entropía generalizada de Alfréd Rényi.

### Dimensión de empaquetamiento (Packing Dimension)

Tricot y Taylor introdujeron la dimensión de empaquetamiento en 1982 como contraparte de la dimensión de Hausdorff. Su construcción formal parte de sumas sobre bolas pequeñas disjuntas con centros en $E$ y obtiene la medida de empaquetamiento mediante una regularización exterior por cubrimientos. “Empaquetar bolas dentro del conjunto” es una intuición de esta construcción.
Para todo conjunto, $\dim_H(E) \leq \dim_P(E) \leq \overline{\dim}_B(E)$.

---

## Capítulo 5: Sistemas dinámicos complejos del conjunto de Mandelbrot y el conjunto de Julia

Cuando se habla de geometría fractal, es imposible evitar el mundo de los sistemas dinámicos complejos (Complex Dynamics). En particular, el "conjunto de Mandelbrot" (Mandelbrot set), generado a partir de un mapa cuadrático extremadamente simple en el plano complejo, se considera una de las figuras más complejas y hermosas en la historia de las matemáticas.

### Mapa cuadrático complejo $z_{n+1} = z_n^2 + c$

Consideremos un sistema dinámico parametrizado por un número complejo $c \in \mathbb{C}$. Partiendo de un valor inicial $z_0 = 0$, generamos una sucesión $\{z_n\}$ utilizando la siguiente fórmula de recurrencia:

$$ z_{n+1} = z_n^2 + c $$

El conjunto de parámetros $c$ para los cuales esta sucesión no diverge a medida que $n \to \infty$ y permanece acotada, se llama **conjunto de Mandelbrot $\mathcal{M}$**.

$$ \mathcal{M} = \left\{ c \in \mathbb{C} \mathrel{\Big|} \sup_{n} |z_n| < \infty, \text{ con } z_0 = 0 \right\} $$

Para un valor fijo de $c$, el conjunto de valores iniciales con órbitas acotadas es el conjunto de Julia relleno $K_c$, y su frontera $J_c=\partial K_c$ es el conjunto de Julia. En esta familia cuadrática, $c \in \mathcal{M}$ si y solo si $K_c$ es conexo. Así, el conjunto de Mandelbrot es el conjunto de parámetros que clasifica la conectividad de los conjuntos de Julia rellenos.

### Teorema de Shishikura: dimensión del borde de Mandelbrot

El borde del conjunto de Mandelbrot es complejo. Al ampliar zonas adecuadas pueden aparecer copias pequeñas parecidas al conjunto, pero el mismo patrón no aparece en todos los puntos del borde ni a todas las escalas; no hay autosimilitud exacta en todas partes.

¿Cuál es la medida matemática de la "complejidad" de esta frontera? En 1998, el matemático japonés Mitsuhiro Shishikura demostró un teorema monumental en sistemas dinámicos complejos.

**Teorema (Shishikura, 1998)**
La dimensión de Hausdorff de la frontera $\partial \mathcal{M}$ del conjunto de Mandelbrot es exactamente $2$.
$$ \dim_H(\partial \mathcal{M}) = 2 $$

El teorema de Shishikura establece que la frontera de Mandelbrot tiene dimensión de Hausdorff $2$, igual a la dimensión del plano. Esto muestra su complejidad geométrica, pero no significa que la frontera tenga área positiva ni que llene el plano. Sigue sin resolverse si su medida de Lebesgue bidimensional (área) es positiva.

---

## Capítulo 6: Fractales en la física y el mundo natural

La geometría fractal y la dimensión de Hausdorff se utilizan en física, biología, cosmología y otros campos para describir formas complejas y su dependencia de la escala. Muchas estructuras naturales pueden aproximarse mediante modelos fractales en determinados intervalos.

### Turbulencia (Turbulence) y mecánica de fluidos

Los remolinos y la transferencia de energía en la turbulencia abarcan múltiples escalas. La cascada de Richardson–Kolmogórov es uno de los modelos que describen este comportamiento. No toda turbulencia es un fractal exacto, aunque algunos flujos y estructuras disipativas se analizan como fractales en intervalos finitos de escala. Este análisis describe la estructura del flujo, pero no resuelve por sí solo las ecuaciones de Navier–Stokes.

### La trayectoria del movimiento browniano $D=2$

El movimiento browniano (proceso de Wiener) modela el movimiento irregular de partículas en un líquido o gas. Una trayectoria del movimiento browniano estándar es, casi seguramente, continua en todas partes y no es diferenciable en ningún punto.
$$ \dim_H(\text{Brownian path}) = 2 \quad \text{almost surely} $$
Una dimensión de Hausdorff igual a 2 significa que la trayectoria alcanza la dimensión del plano que la contiene. Esto no implica que tenga área positiva.

A escalas pequeñas, las galaxias se agrupan en cúmulos y filamentos, y su distribución puede mostrar una dependencia de escala de tipo fractal. Algunos sondeos también encuentran una transición hacia la homogeneidad en escalas grandes, en torno a 70–100 $h^{-1}$ Mpc en ciertos análisis. La transición depende de la muestra y del método; por eso es engañoso describir todo el universo como un único fractal con $D \approx 1{,}2$–$2{,}0$.

### Red de transporte óptima de los alvéolos y los vasos sanguíneos

Algunas estructuras biológicas ramificadas, como las vías respiratorias y los vasos sanguíneos, pueden aproximarse mediante leyes de escala fractales en intervalos finitos. La autosimilitud solo se mantiene durante generaciones y longitudes limitadas; el tamaño del órgano y los tejidos marcan sus límites.
Las ramificaciones pueden facilitar el intercambio y el transporte de sustancias en un espacio limitado. La superficie de un pulmón real es finita; esto no significa que la selección natural eligiera un fractal matemático ideal ni que generara una superficie infinita.

## Conclusión: describir las dimensiones con cuidado

Las dimensiones reales son útiles para describir la geometría de ciertos conjuntos. Ejemplos como el conjunto de Cantor y la curva de Koch muestran que la dimensión puede diferir de la intuición euclidiana. En las aplicaciones naturales, la dimensión fractal es una descripción dependiente del modelo y del intervalo de medición.

La dimensión de Hausdorff cuantifica la estructura geométrica y la irregularidad. Al aplicarla a costas, árboles o turbulencia, conviene indicar qué se mide, cómo se define y a qué escala.

## Fuentes

- [Benoit B. Mandelbrot, “How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension,” *Science* 156 (1967), 636–638](https://doi.org/10.1126/science.156.3775.636)
- [Mitsuhiro Shishikura, “The Hausdorff Dimension of the Boundary of the Mandelbrot Set and Julia Sets,” *Annals of Mathematics* 147 (1998)](https://arxiv.org/abs/math/9201282)
- [The WiggleZ Dark Energy Survey: the transition to large-scale cosmic homogeneity, *MNRAS* 425 (2012)](https://academic.oup.com/mnras/article/425/1/116/996621)
- [T. R. Nelson, B. J. West, and A. L. Goldberger, “The fractal lung: universal and species-related scaling patterns,” *Experientia* 46, no. 3 (1990), 251–254](https://pubmed.ncbi.nlm.nih.gov/2311717/)
- [Wolfram MathWorld: Coastline Paradox](https://mathworld.wolfram.com/CoastlineParadox.html)
- [Kenneth Falconer, “A Selective Survey of Projections,” section “Packing measure and dimension”](https://people.maths.bris.ac.uk/~matmj/falconer.pdf)
- [John E. Hutchinson, “Fractals and Self-Similarity,” *Indiana University Mathematics Journal* 30 (1981), 713–747](https://doi.org/10.1512/iumj.1981.30.30055)
- [H. G. E. Hentschel and I. Procaccia, “The infinite number of generalized dimensions of fractals and strange attractors,” *Physica D* 8 (1983), 435–444](https://doi.org/10.1016/0167-2789(83)90235-X)

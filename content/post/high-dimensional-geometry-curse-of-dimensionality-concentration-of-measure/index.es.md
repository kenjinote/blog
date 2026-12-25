---
title: "Por qué nuestra intuición falla en altas dimensiones: los misterios de la distancia, el volumen y la concentración de la medida"
description: "Desde la desaparición del volumen de la bola unidad en alta dimensión y la paradoja de las esquinas del hipercubo hasta la concentración de la medida, la ortogonalidad de vectores aleatorios, la maldición de la dimensionalidad y el lema de Johnson-Lindenstrauss."
slug: "high-dimensional-geometry-curse-of-dimensionality-concentration-of-measure"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemáticas"
tags:
  - "High-Dimensional Geometry"
  - "Mathematics"
  - "Probability Theory"
  - "Machine Learning"
  - "Data Science"
math: true
draft: false
---

## 1. La desaparición del volumen de la esfera y la «paradoja de las puntas» del hipercubo

Nuestro cerebro evolucionó para orientarse en espacios euclídeos de dos y tres dimensiones ($d=2, 3$). Solemos extrapolar nuestras intuiciones tridimensionales —que una esfera inscrita ocupa gran parte de un cubo, que una distribución normal se agrupa cerca de su media en el origen o que dos direcciones elegidas al azar forman ángulos muy diversos— hacia los espacios de datos de cien, mil o un millón de dimensiones ($\mathbb{R}^d, d \gg 100$). Sin embargo, la matemática moderna demuestra que cuando la dimensión $d$ crece, nuestra intuición geométrica no solo pierde precisión, sino que <strong>se invierte por completo $180^\circ$</strong>.

Analicemos primero el volumen de una bola euclídea de radio $R$ en dimensión $d$: $V_d(R) = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)}R^d$. Como la función Gamma del denominador crece de forma superexponencial como $(d/2e)^{d/2}$, el volumen de la bola unidad ($R=1$) alcanza su <strong>máximo absoluto en $d = 5$ ($V_5 \approx 5.2638$)</strong> y luego decrece monótonamente: cuando $d \to \infty$, <strong>el volumen de la bola unidad tiende exactamente a cero ($\lim_{d\to\infty} V_d(1) = 0$)</strong>. Mientras tanto, el volumen del hipercubo circunscrito $[-1, 1]^d$ crece como $2^d$ y la distancia del centro a sus $2^d$ vértices es $\sqrt{d}$. Para un punto $\mathbf{X}$ elegido uniformemente en el cubo, $\mathbb{E}\|\mathbf{X}\|_2^2=d/3$: su distancia típica al centro es aproximadamente $\sqrt{d/3}$, mientras que los vértices están a $\sqrt{d}$. La mayor parte del volumen queda fuera de la bola unidad, pero no concentrada en vecindades diminutas de los vértices; en la célebre <strong>paradoja del empaquetamiento de esferas</strong>, la esfera central tangente a las $2^d$ esferas de radio $1/2$ inscritas en los ortantes de $[-1,1]^d$ tiene radio $r_c = \frac{\sqrt{d}-1}{2}$, que supera $1$ para $d \ge 10$: <strong>¡la esfera encerrada en el centro del cubo atraviesa las paredes del hipercubo hacia el exterior!</strong>

$$
V_d(R) = \frac{\pi^{d/2}}{\Gamma\!\left(\frac{d}{2} + 1\right)} R^d, \qquad \lim_{d \to \infty} V_d(1) = 0, \qquad \frac{V_d\big((1-\varepsilon)R\big)}{V_d(R)} = (1 - \varepsilon)^d \le e^{-\varepsilon d} \xrightarrow{d\to\infty} 0
$$


---

## 2. Concentración de la medida: naranjas huecas y vectores aleatorios ortogonales

¿Dónde se aloja el volumen dentro de una bola de alta dimensión? Dado que la razón de volumen entre una bola interior de radio $(1-\varepsilon)R$ y la bola total es $(1-\varepsilon)^d \le e^{-\varepsilon d}$, en dimensión $d = 1000$, incluso tomando $\varepsilon = 0.01$, el $99\%$ interior del radio apenas contiene el $0.99^{1000} \approx 0.000043$ del volumen. Es decir, <strong>en general, una capa que contiene una fracción fija $1-\delta$ del volumen tiene espesor $R(1-\delta^{1/d}) \sim -R\log(\delta)/d = O(R/d)$, donde $R$ es el radio de la bola. Para $d=1000$, una capa del $1\%$ del radio contiene aproximadamente el $99{,}9957\%$ del volumen.</strong>

Del mismo modo, el área superficial presenta una extraordinaria <strong>concentración ecuatorial</strong>: fijado cualquier polo norte $\mathbf{p}$, casi toda el área de $S^{d-1}$ se concentra en una franja de anchura $\pm O(1/\sqrt{d})$ alrededor del ecuador. De aquí se sigue que dos vectores unitarios independientes elegidos al azar $\mathbf{u}, \mathbf{v} \in S^{d-1}$ tienen producto escalar $\langle \mathbf{u}, \mathbf{v} \rangle$ con varianza $1/d$ ($\mathbb{P}(|\langle \mathbf{u}, \mathbf{v} \rangle| \ge \varepsilon) \le 2e^{-d\varepsilon^2/2}$): <strong>en alta dimensión, dos vectores unitarios independientes y uniformes son casi con certeza ortogonales ($\theta \approx 90^\circ$)</strong>. Incluso la distribución normal estándar $\mathbf{x} \sim \mathcal{N}(\mathbf{0}, I_d)$ alcanza su densidad máxima en el origen $\mathbf{0}$, pero para todo radio fijo $R>0$ se cumple $\Pr(\|\mathbf{x}\|_2 \le R) \to 0$ cuando $d \to \infty$; la masa se concentra sobre una cáscara esférica de radio $\sqrt{d} \pm O(1)$, como establece el <strong>teorema del anillo gaussiano (Gaussian Annulus Theorem)</strong>:

$$
\mathbb{P}\!\left( \big| \langle \mathbf{u}, \mathbf{v} \rangle \big| \ge \varepsilon \right) \le 2 \exp\!\left(-\frac{d \varepsilon^2}{2}\right), \qquad \|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^d x_i^2} = \sqrt{d} \pm \mathcal{O}(1) \quad (\mathbf{x} \sim \mathcal{N}(\mathbf{0}, I_d))
$$


```mermaid
flowchart TD
    accTitle: Geometría de alta dimensión: concentración y lema JL
    accDescr: El diagrama resume la concentración, la capa gaussiana, la pérdida de contraste y la proyección JL.
    A["Espacio de alta dimensión<br/>R^d, d ≫ 100"]
    B["Concentración<br/>de la medida"]
    C["Capa fina:<br/>volumen cerca del borde"]
    D["Ecuador:<br/>vectores casi ortogonales"]
    E["Capa gaussiana:<br/>radio ≈ √d"]
    F["El contraste de distancias<br/>tiende a cero"]
    G["Maldición dimensional:<br/>la búsqueda local empeora"]
    H["Lema JL:<br/>m=O(ε^-2 log N)<br/>preserva distancias"]
    A --> B
    B --> C
    B --> D
    B --> E
    A --> F
    F --> G
    B --> H

```

---

## 3. La maldición de la dimensionalidad y el colapso del contraste de distancias

Acuñada por Richard Bellman en 1957, la <strong>maldición de la dimensionalidad (Curse of Dimensionality)</strong> refleja la explosión exponencial del muestreo: una rejilla regular de paso $\varepsilon = 0.1$ en $[0,1]^d$ contiene aproximadamente $N = 10^d$ celdas ($10^{100}$ en dimensión $100$). Peor aún, Beyer et al. (1999) demostraron el <strong>colapso del contraste de distancias</strong>, que se cumple bajo supuestos adecuados sobre las distribuciones de datos y consultas: cuando $d \to \infty$, la diferencia relativa entre la distancia al vecino más cercano $D_{\min}$ y al más lejano $D_{\max}$ tiende a cero ($\frac{D_{\max}^{(d)} - D_{\min}^{(d)}}{D_{\min}^{(d)}} \xrightarrow{p} 0$). Para una consulta, las distancias a los puntos de datos se vuelven casi iguales, lo que puede dificultar la búsqueda ingenua de $k$ vecinos más cercanos ($k$-NN). La hubness es un fenómeno relacionado pero distinto, que puede aparecer bajo determinadas condiciones de los datos.

---

## 4. El rescate: hipótesis de la variedad y el lema de Johnson-Lindenstrauss (JL)

¿Por qué funcionan el aprendizaje profundo, los grandes modelos de lenguaje y las bases de datos vectoriales en algunas tareas de alta dimensión? La <strong>hipótesis de la variedad (Manifold Hypothesis)</strong> supone que ciertos datos pueden concentrarse cerca de un conjunto de baja dimensión; no es una ley universal y debe comprobarse para cada conjunto y tarea. Por separado, el <strong>lema de Johnson-Lindenstrauss (1984)</strong> garantiza conservar aproximadamente las distancias de cualquier conjunto finito de puntos al proyectarlo a una dimensión adecuada.

El lema JL garantiza que, para un conjunto finito de $N$ puntos, una proyección lineal definida mediante una matriz aleatoria gaussiana con entradas independientes hacia un espacio de dimensión $m = O(\varepsilon^{-2} \log N)$ conserva, con alta probabilidad, los cuadrados de todas las distancias euclidianas entre pares dentro de un factor $(1 \pm \varepsilon)$. La dimensión $m$ es <strong>independiente de la dimensión original $d$</strong>.

| Propiedad geométrica y probabilística | Intuición en baja dimensión ($d = 2, 3$) | Realidad matemática en alta dimensión ($d \gg 100$) |
| :--- | :--- | :--- |
| <strong>Distribución de volumen en la esfera</strong> | Repartido entre el centro y la superficie | <strong>Para cualquier fracción fija $1-\delta$ del volumen, el espesor de la capa es $R(1-\delta^{1/d}) \sim -R\log(\delta)/d = O(R/d)$, proporcional al radio dividido por $d$.</strong> |
| <strong>Ángulo entre dos vectores aleatorios</strong> | Amplia distribución entre $0^\circ$ y $180^\circ$ | <strong>Para dos vectores unitarios independientes y uniformes en la esfera, $0<\varepsilon<1,\quad \mathbb{P}(|\langle \mathbf{u}, \mathbf{v} \rangle| < \varepsilon) \ge 1 - 2e^{-d\varepsilon^2/2}$ (casi ortogonales en alta dimensión)</strong> |
| <strong>Normal estándar $\mathcal{N}(\mathbf{0}, I_d)$</strong> | Agrupada alrededor de la media $\mathbf{0}$ | <strong>Para todo radio fijo $R>0$, $\Pr(\|\mathbf{X}\|_2 \le R) \to 0$ cuando $d \to \infty$; la masa se concentra cerca del radio $\sqrt{d}$.</strong> |
| <strong>Contraste $(D_{\max}-D_{\min})/D_{\min}$</strong> | Vecino cercano y lejano bien diferenciados | <strong>Bajo supuestos adecuados, incluida la distribución independiente e idéntica de coordenadas, momentos adecuados y tamaño de muestra fijo: la diferencia relativa entre el dato más cercano y el más lejano a una consulta fija tiende a $0$</strong> |

$$
(1 - \varepsilon) \|\mathbf{x}_i - \mathbf{x}_j\|_2^2 \le \|f(\mathbf{x}_i) - f(\mathbf{x}_j)\|_2^2 \le (1 + \varepsilon) \|\mathbf{x}_i - \mathbf{x}_j\|_2^2, \qquad m = \mathcal{O}\!\left(\frac{\log N}{\varepsilon^2}\right)
$$


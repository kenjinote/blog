---
title: "Paseo aleatorio: las matemáticas de la difusión y el movimiento browniano"
description: "Una explicación detallada del paseo aleatorio, desde sus fundamentos hasta la difusión, el movimiento browniano, el teorema de recurrencia de Pólya y sus aplicaciones financieras."
slug: "random-walk"
date: "2026-09-20T15:30:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["Paseo aleatorio", "Probabilidad", "Ecuación de difusión", "Movimiento browniano", "Python"]
---

# Introducción: ¿qué es un [paseo aleatorio](https://kenji.blog/es/p/random-walk/)?

Un paseo aleatorio es un concepto matemático que describe un movimiento cuya siguiente posición se determina al azar, es decir, probabilísticamente. También se conoce como «paseo del borracho», porque recuerda a una persona ebria que avanza tambaleándose hacia la derecha y la izquierda. A primera vista parece caótico e impredecible, pero al acumular muchos pasos aparecen leyes matemáticas sorprendentemente bellas y regulares.

En este artículo partiremos del paseo aleatorio unidimensional más sencillo y veremos cómo se relaciona con la difusión y el movimiento browniano en física, además de estudiar algunas propiedades interesantes en dimensiones superiores. Comprender estos paseos es útil no solo en matemáticas y física, sino también en finanzas e informática.

## Antecedentes históricos: la pregunta de Karl Pearson

El término «paseo aleatorio» apareció en una pregunta publicada en 1905 por el estadístico matemático británico Karl Pearson en la revista científica *Nature*. Planteó el siguiente problema:

> «Una persona parte de un punto O y camina una distancia l en línea recta; luego gira en cualquier dirección y camina otra distancia l. Repite este proceso n veces. ¿Cuál es la probabilidad de que, al terminar, se encuentre a una distancia entre r y r + dr del punto de partida O?»

Lord Rayleigh respondió que el problema era equivalente al de sumar varias ondas sonoras de igual período y amplitud, con fases aleatorias, que ya había estudiado en acústica. Su respuesta contribuyó a difundir la teoría de los paseos aleatorios.

## Formulación matemática rigurosa del paseo aleatorio unidimensional

### Definición del movimiento aleatorio

Consideremos una partícula situada en el origen $x=0$ de una recta numérica. En cada unidad de tiempo avanza $+1$ con probabilidad $p$ o $-1$ con probabilidad $q=1-p$. Aquí estudiaremos el paseo simétrico, donde $p=q=1/2$.

Sea $X_i$ la variable aleatoria que representa el desplazamiento en el paso $i$:

$$
X_i = \begin{cases}
+1 & (\text{con probabilidad } 1/2) \\
-1 & (\text{con probabilidad } 1/2)
\end{cases}
$$

La posición $S_n$ después de $n$ pasos es la suma de los desplazamientos:

$$
S_n = X_1 + X_2 + \dots + X_n = \sum_{i=1}^n X_i
$$

```mermaid
flowchart LR
    A["Posición 0"] -->|"+1 (probabilidad 1/2)"| B["Posición +1"]
    A -->|"-1 (probabilidad 1/2)"| C["Posición -1"]
    B -->|"+1"| D["Posición +2"]
    B -->|"-1"| A
    C -->|"+1"| A
    C -->|"-1"| E["Posición -2"]
```

### Probabilidad de llegada y distribución binomial

Supongamos que, de los $n$ pasos, la partícula avanza $k$ veces a la derecha y $n-k$ veces a la izquierda. Entonces su posición es:

$$
S_n = k \times (+1) + (n-k) \times (-1) = 2k-n
$$

Para alcanzar la posición $m$, debe cumplirse $m=2k-n$, por lo que el número de pasos a la derecha es $k=(n+m)/2$. Así, la probabilidad de llegar a $m$ es:

$$
P(S_n=m)=\binom{n}{\frac{n+m}{2}}\left(\frac{1}{2}\right)^n
$$

Si $n$ y $m$ tienen distinta paridad, esta probabilidad es $0$.

## Esperanza y varianza: cuánto se dispersa el paseo

Examinemos las propiedades estadísticas de $S_n$. Primero calculamos la esperanza $E[X_i]$ y la varianza $V(X_i)$ de cada paso:

$$
E[X_i]=(+1)\times\frac{1}{2}+(-1)\times\frac{1}{2}=0
$$

$$
V(X_i)=E[X_i^2]-(E[X_i])^2=(1)^2\times\frac{1}{2}+(-1)^2\times\frac{1}{2}-0=1
$$

Como los desplazamientos de cada paso son independientes, para la posición tras $n$ pasos obtenemos:

$$
E[S_n]=\sum_{i=1}^n E[X_i]=0
$$

$$
V(S_n)=\sum_{i=1}^n V(X_i)=n
$$

Una esperanza igual a $0$ significa que, en promedio, la partícula permanece en el origen. Sin embargo, como la varianza crece proporcionalmente a $n$, la desviación típica es $\sqrt{n}$. Por tanto, el alcance del paseo se extiende en el orden de $\sqrt{n}$: aunque el tiempo avanza como $n$, la distancia típica solo lo hace como $\sqrt{n}$.

## Aproximación de Stirling y [teorema del límite central](https://kenji.blog/es/p/central-limit-theorem/): convergencia a la distribución gaussiana

Cuando $n$ es muy grande, calcular la distribución binomial directamente se vuelve difícil. Al aproximar los factoriales mediante la fórmula de Stirling, $n!\approx\sqrt{2\pi n}(n/e)^n$, la distribución discreta se aproxima por una distribución normal o gaussiana continua.

Si tratamos la posición $x$ como una variable continua y tenemos en cuenta que la varianza es $n$, la densidad de probabilidad $f(x,n)$ se aproxima a:

$$
f(x,n)\approx\frac{1}{\sqrt{2\pi n}}\exp\left(-\frac{x^2}{2n}\right)
$$

En sentido estricto, el teorema central del límite describe la convergencia después de centrar y escalar. La fórmula anterior aproxima la densidad de la suma no estandarizada $S_n$, cuya varianza es $n$.

Esto ilustra el teorema del límite central: la suma de variables aleatorias independientes e idénticamente distribuidas se aproxima a una distribución normal cuando aumenta su número.

## Derivación de la ecuación de difusión: de lo discreto a lo continuo

El paseo aleatorio describe el movimiento microscópico de partículas. En el límite continuo, su comportamiento macroscópico puede expresarse mediante la **ecuación de difusión**.

Dividimos el espacio en intervalos pequeños $\Delta x$ y el tiempo en intervalos $\Delta t$. Sea $P(x,t)$ la probabilidad de encontrar una partícula en la posición $x$ en el instante $t$. Para que esté en $x$ en $t+\Delta t$, tuvo que llegar desde $x-\Delta x$ o desde $x+\Delta x$:

$$
P(x,t+\Delta t)=\frac{1}{2}P(x-\Delta x,t)+\frac{1}{2}P(x+\Delta x,t)
$$

Restamos $P(x,t)$ a ambos lados:

$$
P(x,t+\Delta t)-P(x,t)=\frac{1}{2}\left[P(x-\Delta x,t)-2P(x,t)+P(x+\Delta x,t)\right]
$$

Dividimos entre $\Delta t$ y multiplicamos el lado derecho por $(\Delta x)^2/(\Delta x)^2$:

$$
\frac{P(x,t+\Delta t)-P(x,t)}{\Delta t}=\frac{(\Delta x)^2}{2\Delta t}\frac{P(x-\Delta x,t)-2P(x,t)+P(x+\Delta x,t)}{(\Delta x)^2}
$$

Tomamos los límites $\Delta x\to0$ y $\Delta t\to0$. Si $D=\lim (\Delta x)^2/(2\Delta t)$ tiende a una constante finita —el coeficiente de difusión—, el lado izquierdo se convierte en una derivada temporal y el derecho en una segunda derivada espacial:

$$
\frac{\partial P}{\partial t}=D\frac{\partial^2P}{\partial x^2}
$$

Esta es la **ecuación de difusión**, que tiene la misma forma que la ecuación del calor. Así, en el límite continuo, muchos movimientos microscópicos aleatorios producen una propagación macroscópica descrita por una ecuación diferencial.

```mermaid
stateDiagram-v2
    direction LR
    state "Vista microscópica" as Micro {
        [*] --> PaseoAleatorio
        PaseoAleatorio --> PasosDiscretos
    }
    state "Vista macroscópica" as Macro {
        [*] --> EcuacionDifusion
        EcuacionDifusion --> PropagacionContinua
    }
    Micro --> Macro : "Límite continuo (Δx, Δt → 0)"
```

## Movimiento browniano y proceso de Wiener: el trabajo de Einstein

La versión continua de un paseo aleatorio es el **movimiento browniano**. En 1827, el botánico Robert Brown observó el movimiento irregular de partículas de polen suspendidas en agua. En 1905, Albert Einstein explicó matemáticamente el fenómeno mediante los choques aleatorios de las moléculas de agua contra esas partículas. A partir de la ecuación de difusión obtuvo que el desplazamiento cuadrático medio es proporcional al tiempo: $\langle x^2\rangle=2Dt$.

La formulación matemática rigurosa del movimiento browniano se denomina **proceso de Wiener** $W(t)$. Cumple estas propiedades:

1. $W(0)=0$.
2. El incremento $W(t)-W(s)$ sigue una distribución normal $\mathcal{N}(0,t-s)$.
3. Tiene incrementos independientes.
4. Sus trayectorias son continuas con probabilidad $1$, pero no son diferenciables en ningún punto.

## Extensión a dimensiones superiores: teorema de recurrencia de Pólya

Al pasar a dos dimensiones (un plano) o tres (el espacio), aparece un resultado notable: el **teorema de recurrencia de Pólya**, demostrado por George Pólya en 1921.

En una retícula infinita, la probabilidad de volver al punto de partida depende de la dimensión:


Para el paseo simple y simétrico de vecinos más próximos en la retícula $\mathbb{Z}^d$, donde cada uno de los $2d$ sitios vecinos se elige con la misma probabilidad, la probabilidad de retorno depende de la dimensión:
- **1D y 2D:** la probabilidad de recurrencia es $1$. Con tiempo ilimitado, el paseo vuelve al origen con probabilidad uno.
- **3D o más:** la probabilidad es menor que $1$; en 3D es aproximadamente $0.3405$. Existe una probabilidad positiva de no volver jamás.

Shizuo Kakutani hizo famosa esta broma:

> «Un hombre borracho encontrará el camino a casa, pero un pájaro borracho puede perderse para siempre».

Una persona que camina por el suelo (2D) vuelve al origen con probabilidad uno, mientras que un pájaro que vuela en el espacio (3D) puede no regresar.

```mermaid
flowchart TD
    Start["Salida desde el origen"] --> Dim12{"¿1D o 2D?"}
    Dim12 -- "Sí" --> Ret12["Regresa con probabilidad 1 (recurrente)"]
    Dim12 -- "No (3D o más)" --> Ret3["Probabilidad < 1 (transitorio)"]
```

## Aplicaciones a las finanzas: movimiento browniano geométrico y Black-Scholes

La teoría de los paseos aleatorios también se aplica a las finanzas. Bajo la hipótesis de los mercados eficientes, se suele modelar la variación de los precios como un paseo aleatorio.

Para evitar precios negativos, el precio de una acción $S_t$ puede modelarse mediante un **movimiento browniano geométrico**, cuya distribución es lognormal:

$$
dS_t=\mu S_t\,dt+\sigma S_t\,dW_t
$$

Aquí, $\mu$ es la deriva o rendimiento esperado, $\sigma$ es la volatilidad y $W_t$ es el proceso de Wiener. Este modelo constituye una base de la ecuación de **Black-Scholes**, utilizada para calcular el precio teórico de opciones y fundamental en las finanzas modernas.

## Simulación de un [paseo aleatorio](https://kenji.blog/es/p/random-walk/) en Python

La intuición mejora al ejecutar un programa y visualizar el resultado. Simulemos un paseo aleatorio bidimensional con Python:

```python
import numpy as np
import matplotlib.pyplot as plt

def simulate_random_walk_2d(steps):
    """
    Simula un paseo aleatorio en dos dimensiones.
    """
    # Vectores de movimiento en las cuatro direcciones
    directions = np.array([[1, 0], [-1, 0], [0, 1], [0, -1]])
    # Elige al azar un índice entre 0 y 3 en cada paso
    random_steps = np.random.randint(0, 4, size=steps)
    movements = directions[random_steps]
    # Suma acumulada de los desplazamientos desde el origen [0, 0]
    path = np.vstack([[0, 0], np.cumsum(movements, axis=0)])
    return path

# Simulación de 50000 pasos
steps = 50000
path = simulate_random_walk_2d(steps)

# Configuración del gráfico
plt.figure(figsize=(10, 10))
plt.plot(path[:, 0], path[:, 1], alpha=0.6, color='royalblue', linewidth=0.5)
plt.scatter(0, 0, color='red', marker='x', s=150, label='Inicio', zorder=5)
plt.scatter(path[-1, 0], path[-1, 1], color='darkorange', marker='o', s=100, label='Final', zorder=5)
plt.title(f"Paseo aleatorio 2D ({steps} pasos)", fontsize=16)
plt.xlabel("Eje X", fontsize=12)
plt.ylabel("Eje Y", fontsize=12)
plt.legend(fontsize=12)
plt.grid(True, linestyle='--', alpha=0.7)
plt.axis('equal')
plt.show()
```

Al ejecutarlo, se dibuja una trayectoria que recorre el plano. Aunque cada paso es aleatorio, la vista global muestra cómo el paseo se dispersa alrededor del punto de partida.

## Conclusión

Hemos recorrido el paseo aleatorio desde sus fundamentos hasta la distribución gaussiana y el teorema del límite central, la ecuación de difusión, la explicación de Einstein del movimiento browniano, el teorema de Pólya y las aplicaciones financieras.

Resulta fascinante que la repetición de reglas sencillas y aleatorias dé lugar a leyes universales —como las distribuciones normales y las ecuaciones diferenciales— que describen fenómenos macroscópicos. El paseo aleatorio seguirá siendo una herramienta valiosa para entender fenómenos físicos, matemáticos y económicos.

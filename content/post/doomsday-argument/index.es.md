---
title: "Argumento del Juicio Final: ¿puede el orden de nacimiento revelar el futuro de la humanidad?"
image: "eyecatch.jpg"
date: 2026-09-14T00:00:51+09:00
description: "Explicación del Argumento del Juicio Final, el razonamiento bayesiano y delta-t, y los supuestos y objeciones de las inferencias basadas en el orden de nacimiento."
categories: ["probability-theory", "thought-experiment", "philosophy"]
tags: ["Inferencia Bayesiana", "Argumento del Juicio Final", "Doomsday Argument", "Matemáticas"]
slug: "doomsday-argument"
---

## 1. Introducción: ¿Vivimos en una época "especial"?

¿Cuándo se extinguirá la humanidad? Esta pregunta ha sido tratada desde la antigüedad como un tema recurrente en la religión, la filosofía y la ciencia ficción. Sin embargo, a partir de la década de 1980, aparecieron investigadores que intentaron abordar esta cuestión matemáticamente empleando la **teoría de la probabilidad** y la **inferencia bayesiana**. Ese es el **Argumento del Juicio Final (Doomsday Argument)** que presentaremos hoy.

El Argumento del Juicio Final se asocia con trabajos de Brandon Carter y John Leslie y se desarrolló como un debate sobre selección de observadores y orden de nacimiento. Su conclusión depende de cómo se muestreen los observadores, de la clase de referencia elegida y de las probabilidades previas asignadas. El argumento delta-t de Gott está relacionado, pero es distinto: parte de una hipótesis sobre la posición temporal de una observación.

En este artículo, desentrañaremos la estructura lógica del **Argumento del Juicio Final**, comenzando por el principio de Copérnico que subyace en él, continuando con la formulación de la inferencia bayesiana, y llegando incluso a las refutaciones y su relevancia en el mundo contemporáneo, explicándolo en detalle con la ayuda de diagramas.

## 2. Contexto: principio de Copérnico y selección de observadores

Una idea de contexto es el **principio de Copérnico**: en cosmología no se supone que nuestra ubicación sea privilegiada a escalas suficientemente grandes. El razonamiento basado en el orden de nacimiento no se deriva automáticamente de este principio; requiere supuestos adicionales sobre cómo se seleccionan y agrupan los observadores.

El modelo heliocéntrico situó la Tierra entre los planetas que orbitan el Sol. La cosmología moderna tampoco supone un lugar privilegiado a escalas muy grandes. Estas ideas invitan a tratar con cautela la posición del observador y los efectos de selección.

El Argumento del Juicio Final combina estas intuiciones con un supuesto de selección de observadores por tiempo u orden de nacimiento. En la práctica, trata a quien razona como si hubiera sido elegido al azar de una clase de referencia especificada. Este supuesto es controvertido y no equivale al principio de Copérnico.

Population Reference Bureau estimó que hasta 2022 habían nacido unos 117.000 millones de miembros de nuestra especie, según supuestos sobre población y natalidad pasadas. Usamos $n \approx 1.17 \times 10^{11}$ como valor ilustrativo, no como orden exacto de nacimiento de ninguna persona.

## 3. Una analogía de urnas para explicar el orden de nacimiento

El siguiente ejemplo de urnas es una analogía esquemática para comparar verosimilitudes según el orden de nacimiento; no se atribuye aquí a una persona concreta.

Tienes delante de ti una urna cuyo interior no puedes ver. Sabes que esta urna es de uno de **estos dos** tipos:

*   **Hipótesis 1 (urna pequeña):** Contiene 10 bolas numeradas del 1 al 10.
*   **Hipótesis 2 (urna grande):** Contiene 1000 bolas numeradas del 1 al 1000.

Extraes una bola al azar de la urna. El número escrito en esa bola es el **"7"**.

Si las probabilidades previas de ambas urnas son iguales, la verosimilitud de esta observación es $1/10$ para la urna pequeña y $1/1000$ para la grande. En este modelo, la probabilidad posterior favorece la pequeña. La conclusión también depende de los priors y del procedimiento de extracción.

Traslademos esto a la historia de la humanidad.

*   Número de la bola = Tu orden de nacimiento (aproximadamente 117.000 millones en este ejemplo).
*   Urna pequeña = Hipótesis con un total comparativamente bajo de nacimientos humanos (por ejemplo, 200.000 millones).
*   Urna grande = Hipótesis con un total mucho mayor de nacimientos humanos (por ejemplo, 20 billones).

En este ejemplo, con priors iguales y muestreo uniforme, el rango de «117.000 millones» favorece la hipótesis con menos nacimientos totales.

```mermaid
graph TD
    subgraph "Analogía de urnas y orden de nacimiento"
        A["Extraer una bola"] -->|"El número era '7'"| B{"¿Qué urna es?"}
        B -->|"Asumir probabilidades a priori iguales"| C["Hipótesis 1: Urna con 10 bolas"]
        B -->|"Asumir probabilidades a priori iguales"| D["Hipótesis 2: Urna con 1000 bolas"]
        C -.->|"P(E#124;H1) = 1/10"| E["La Hipótesis 1 tiene mayor verosimilitud"]
        D -.->|"P(E#124;H2) = 1/1000"| E
    end
```

## 4. Formalización matemática mediante Inferencia Bayesiana

Calculamos aquí un modelo finito sencillo mediante **inferencia bayesiana** y hacemos explícitos sus supuestos. No es un modelo que mida directamente la probabilidad real de extinción humana. El [teorema de Bayes](/es/p/bayes-theorem/) nos dice cómo debemos actualizar la probabilidad de una hipótesis (probabilidad a posteriori) al obtener nueva evidencia (datos observados).

$$ P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)} $$

Donde cada variable significa lo siguiente:
*   $H$ : La hipótesis bajo consideración (Hypothesis)
*   $E$ : La evidencia observada (Evidence)
*   $P(H)$ : Probabilidad a priori (probabilidad de la hipótesis antes de ver la evidencia)
*   $P(E|H)$ : Verosimilitud (probabilidad de observar esa evidencia asumiendo que la hipótesis es correcta)
*   $P(H|E)$ : Probabilidad a posteriori (probabilidad de la hipótesis después de considerar la evidencia)

Sea $N$ el número total de nacimientos humanos en el escenario y $n$ el orden de nacimiento observado. Para simplificar, usaremos solo dos hipótesis y fijaremos un total de nacimientos para cada una.

*   $H_{DOOM}$: total de $N_{DOOM}=2 \times 10^{11}$ (200.000 millones de nacimientos).
*   $H_{BOOM}$: total de $N_{BOOM}=2 \times 10^{13}$ (20 billones de nacimientos).

La observación ilustrativa es un orden de nacimiento $n$ cercano a $1.17 \times 10^{11}$ (117.000 millones).

Para esta demostración asignamos probabilidades previas iguales; no son valores establecidos empíricamente.
$$ P(H_{DOOM}) = P(H_{BOOM}) = 0.5 $$

A continuación calculamos las verosimilitudes. Según una versión de la **Self-Sampling Assumption (SSA)**, suponemos que un observador tiene la misma probabilidad de ser elegido entre todas las personas de la clase de referencia definida. Esta regla de muestreo es una premisa del modelo y no se deriva únicamente del principio de Copérnico.

$$ P(n | H_{DOOM}) = \frac{1}{N_{DOOM}} = \frac{1}{2 \times 10^{11}} $$
$$ P(n | H_{BOOM}) = \frac{1}{N_{BOOM}} = \frac{1}{2 \times 10^{13}} $$

Con esto calcularemos la probabilidad a posteriori de $H_{DOOM}$. Expandiendo el [teorema de Bayes](/es/p/bayes-theorem/) con la ley de la probabilidad total, nos queda lo siguiente:

$$ P(H_{DOOM} | n) = \frac{P(n | H_{DOOM}) P(H_{DOOM})}{P(n | H_{DOOM}) P(H_{DOOM}) + P(n | H_{BOOM}) P(H_{BOOM})} $$

Sustituimos los valores y continuamos con el cálculo:

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}} \times 0.5}{\frac{1}{2 \times 10^{11}} \times 0.5 + \frac{1}{2 \times 10^{13}} \times 0.5} $$

Cancelamos el $0.5$ del numerador y denominador, y simplificamos:

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}}}{\frac{1}{2 \times 10^{11}} + \frac{1}{2 \times 10^{13}}} $$

Multiplicamos ambos lados por $2 \times 10^{11}$:

$$ P(H_{DOOM} | n) = \frac{1}{1 + \frac{2 \times 10^{11}}{2 \times 10^{13}}} = \frac{1}{1 + \frac{1}{100}} = \frac{1}{1.01} \approx 0.9901 $$

En este modelo finito, la probabilidad posterior de $H_{DOOM}$ es aproximadamente del 99% al condicionar por el orden de nacimiento indicado. El cálculo depende de las dos hipótesis elegidas, los priors iguales, la clase de referencia y la regla de muestreo uniforme. No es evidencia empírica de que la extinción humana tenga un 99% de probabilidad ni de que ocurra en una fecha concreta.

```mermaid
pie
    title Probabilidad a priori (antes de observar; modelo ilustrativo)
    "H_DOOM (Menor total de nacimientos)" : 50
    "H_BOOM (Mayor total de nacimientos)" : 50
```
```mermaid
pie
    title Probabilidad a posteriori (condicionada por n; bajo estos supuestos)
    "H_DOOM (modelo finito ilustrativo)" : 99
    "H_BOOM (Prosperidad a largo plazo)" : 1
```

## 5. El argumento delta-t de J. Richard Gott

El físico J. Richard Gott propuso un argumento delta-t distinto del razonamiento por orden de nacimiento. Supone que el momento de una observación ocupa una posición aleatoria dentro de la duración total de un objeto. Su ejemplo del Muro de Berlín considera una visita en 1969.

Asumió que no lo estaba visitando en un momento "especial" de su historia, sino en un momento aleatorio (distribución uniforme). Sea $t_{past}$ el tiempo de existencia pasado del muro, y $t_{future}$ el tiempo de existencia futuro. La duración total del muro será $t_{total} = t_{past} + t_{future}$.

Si suponemos que el momento de la visita se eligió uniformemente durante toda la existencia del muro, encontrarse en el intervalo central del 95% corresponde al siguiente rango. Es condicional a ese modelo de tiempo aleatorio, no una probabilidad independiente de sus supuestos:

$$ 0.025 \leq \frac{t_{past}}{t_{past} + t_{future}} \leq 0.975 $$

Despejando para $t_{future}$, obtenemos:

$$ \frac{1}{39} t_{past} \leq t_{future} \leq 39 \cdot t_{past} $$

Con $t_{past}=8$ años para el Muro de Berlín, el modelo da un intervalo aproximado de 0,2 a 312 años para el tiempo restante. El muro cayó 20 años después, en 1989. Este ejemplo retrospectivo no demuestra la precisión general ni la calibración del método.

Apliquemos el argumento delta-t a la duración de Homo sapiens bajo el mismo supuesto de selección temporal uniforme.
Smithsonian indica que Homo sapiens existe desde hace al menos unos 300.000 años. Para simplificar, usamos $t_{past} \approx 300{,}000$ años; la fecha es una estimación basada en fósiles.
Si lo introducimos en la fórmula anterior, el cálculo es:

$$ \frac{300\,000}{39} \leq t_{future} \leq 39 \times 300\,000 $$
$$ 7\,692 \text{ años (aprox.)} \leq t_{future} \leq 11\,700\,000 \text{ años} $$

Con estos supuestos, el resultado es un intervalo del 95% dependiente del modelo para el tiempo restante de Homo sapiens. No debe leerse como una probabilidad definitiva de que los humanos se extingan realmente dentro de ese intervalo ni como una predicción sobre todas las formas posibles de vida inteligente futura.

```mermaid
graph LR
    subgraph "Intervalo del 95 % bajo el supuesto de tiempo uniforme"
        A["Inicio de la duración"] -. "Se excluye el primer 2,5 %" .-> B["Límite inferior de t_past"]
        B -->|"Intervalo central del 95 % de los momentos de observación"| C["Límite superior de t_past"]
        C -. "Se excluye el último 2,5 %" .-> D["Fin de la duración"]
    end
```

## 6. Refutaciones al Argumento del Juicio Final: SSA y SIA

Si bien este argumento es asombrosamente sencillo y potente, es lógico que haya suscitado críticas y refutaciones por parte de numerosos académicos. El núcleo del debate filosófico radica en las suposiciones sobre "cómo debemos tratar como evidencia el hecho de que uno mismo exista".

Existen principalmente dos posturas:

### Asunción del Auto-muestreo (Self-Sampling Assumption, SSA)
En resumen, SSA trata a quien razona como si hubiera sido seleccionado al azar entre los observadores de una clase de referencia especificada. Esto permite comparar verosimilitudes basadas en el orden de nacimiento, pero tanto la regla de muestreo como la clase elegida son objeto de debate.

### Asunción de la Auto-indicación (Self-Indication Assumption, SIA)
La **SIA** es un principio de ubicación propia según el cual, en igualdad de condiciones, la evidencia de que existimos favorece hipótesis con más observadores. No debe reducirse a la afirmación de que se nos selecciona de un conjunto de todos los observadores «posibles».

Expresado matemáticamente, cuando se adopta la SIA, se considera que las probabilidades a priori deben ajustarse proporcionalmente a la población total $N$ en cada hipótesis.

$$ P_{SIA}(H_{BOOM}) \propto N_{BOOM} \times P(H_{BOOM}) $$
$$ P_{SIA}(H_{DOOM}) \propto N_{DOOM} \times P(H_{DOOM}) $$

En este modelo finito, ponderar la probabilidad previa por $N$ y aplicar la misma verosimilitud uniforme del rango cancela el factor del tamaño poblacional; el rango deja de cambiar las probabilidades relativas. Es un resultado de este modelo. Siguen debatiéndose la elección entre SSA y SIA y el tratamiento de clases de referencia infinitas.

## 7. El problema de la Clase de Referencia (The Reference Class Problem)

Otra objeción crucial al Argumento del Juicio Final es el problema en torno a la definición de la **Clase de Referencia (Reference Class)**.

En los cálculos que efectuamos previamente, te computaste a ti mismo como "uno entre todos los 'seres humanos' nacidos a lo largo del tiempo". Sin embargo, ¿qué abarca exactamente esa concepción de "humanidad (observador)"?

*   ¿Debemos englobar especies extintas y emparentadas como el hombre de Neandertal?
*   Cuando, en el futuro, la raza humana evolucione a "posthumanos" vía manipulaciones genéticas o integración de tecnología cíborg, ¿habremos de contarles a ellos también?
*   ¿Las formas de vida alienígena o las inteligencias artificiales avanzadas (IA) con alto grado de autoconsciencia se contemplan como "observadores" dentro de esta clase referencial?

El orden de nacimiento y la interpretación del modelo pueden cambiar con la clase de referencia. Incluir a futuros posthumanos o inteligencias artificiales en esa clase es parte del debate; elegirla no determina por sí solo si el resultado sería una extinción total o una transición a otra forma.

```mermaid
graph TD
    subgraph "Diferencias según la configuración de la Clase de Referencia"
        A["¿Como qué nos contamos a nosotros mismos?"] -->|"Solo Homo sapiens"| B["N = 117 mil millones\n(rango ilustrativo para Homo sapiens)"]
        A -->|"Toda entidad con consciencia"| C["N a escala cósmica\n(otra clase de referencia)"]
        A -->|"Humanos actuales + Posthumanos"| D["N = Enorme\n(Posibilidad de evolución)"]
    end
```

## 8. Supuestos, alcance y fuentes

- El valor cercano al 99% solo resulta de un modelo finito con dos hipótesis, probabilidades previas iguales y muestreo uniforme del orden de nacimiento. Otros priors, clases de referencia o reglas de selección pueden cambiarlo. No es una medición de la probabilidad real de extinción.
- El argumento delta-t de Gott está relacionado, pero es distinto. Supone un momento de observación uniforme durante la duración del objeto; el intervalo del 95% es condicional a ese modelo. El Muro de Berlín es un ejemplo retrospectivo, no una prueba de calibración.
- La estimación de PRB de unos 117.000 millones de nacimientos hasta 2022 depende de supuestos. Los fósiles indican que Homo sapiens existe desde hace al menos unos 300.000 años. Los valores redondeados son ilustrativos, no órdenes exactos ni pronósticos.

[FAQ de Nick Bostrom sobre el Argumento del Juicio Final](https://anthropic-principle.com/faq/) · [J. Richard Gott, Nature (1993)](https://doi.org/10.1038/363315a0) · [Population Reference Bureau: How Many People Have Ever Lived?](https://www.prb.org/news/how-many-people-have-ever-lived-on-earth/) · [Smithsonian: Homo sapiens](https://humanorigins.si.edu/evidence/human-fossils/species/homo-sapiens)

## 9. Conclusión: ¿Cómo abordar el Argumento del Juicio Final?

El Argumento del Juicio Final es un debate de filosofía y probabilidad sobre selección de observadores y ubicación propia. No establece una predicción de extinción humana; su interés consiste en examinar los supuestos de la inferencia probabilística que incluye al propio observador. Los riesgos concretos requieren evaluaciones basadas en evidencia independiente.

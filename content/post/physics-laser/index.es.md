---
title: "Física: Cómo Funciona el Láser - Emisión Estimulada, Inversión de Población y Amplificación Óptica"
description: "Descubre la física cuántica del láser: los tres procesos radiativos de Einstein, la inversión de población, los resonadores ópticos, las ecuaciones de tasa y los pulsos ultracortos."
slug: "physics-laser"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["laser", "optics", "quantum"]
---

# Física: Cómo Funciona el Láser - Emisión Estimulada, Inversión de Población y Amplificación Óptica

Los láseres se utilizan en muchos ámbitos, como las comunicaciones por fibra óptica, la lectura de códigos de barras, la medicina, el procesamiento de materiales y LiDAR.

“LASER” es el acrónimo de “Light Amplification by Stimulated Emission of Radiation” (amplificación de luz mediante emisión estimulada de radiación).

Este artículo explica tres elementos básicos del funcionamiento del láser: emisión estimulada, inversión de población y resonador óptico.

## 1. Luz y átomos: absorción, emisión espontánea y emisión estimulada

En un artículo de 1917, Albert Einstein trató la interacción entre la radiación y la materia e introdujo coeficientes para la absorción, la emisión espontánea y la emisión estimulada ([artículo](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf)). Distinguir estos procesos es importante para comprender los láseres.

### Absorción
Cuando un átomo está en un estado de menor energía ($E_1$), puede absorber luz cuya energía coincide con la diferencia de transición $h\nu=E_2-E_1$ y pasar al estado superior ($E_2$). Aquí, $h$ es la constante de Planck y $\nu$ es la frecuencia de la luz.

### Emisión espontánea
Un átomo excitado puede pasar probabilísticamente a un estado de menor energía sin que lo estimule un campo luminoso externo y emitir luz con una energía correspondiente a la diferencia entre niveles. Esta emisión no queda sincronizada en fase con un campo incidente; sus distribuciones angular y de polarización dependen de la transición y del entorno. La emisión espontánea interviene en la fluorescencia, pero la luz solar es radiación térmica de materia caliente y no se explica simplemente como emisión espontánea de átomos aislados.

### Emisión estimulada
La emisión estimulada es fundamental para el funcionamiento del láser. Cuando una luz resonante con la energía de transición $h\nu=E_2-E_1$ interactúa con un átomo en el estado excitado $E_2$, el átomo puede pasar al estado de menor energía $E_1$ y emitir luz. En la descripción cuántica, esa emisión se suma al mismo modo óptico que el campo estimulador y aumenta la ocupación de fotones de dicho modo. La relación de fase, la dirección de propagación y la polarización dependen del modo del campo y de la transición. Este proceso permite la amplificación óptica.

```mermaid
flowchart TD
    A["Átomo en estado excitado"] --> B["Luz incidente en un modo óptico"]
    B --> C["La emisión estimulada añade luz al mismo modo"]
    C --> D["Se amplifica ese modo óptico"]
```

## 2. Inversión de población: condición para obtener ganancia óptica neta

Para que un medio láser produzca ganancia óptica neta, la emisión estimulada debe superar a la absorción en la transición utilizada. En equilibrio térmico, la distribución de Boltzmann suele hacer que el nivel de menor energía esté más poblado, por lo que predomina la absorción. En un modelo sencillo de dos niveles con igual degeneración, la inversión se representa mediante una población mayor en el nivel superior que en el inferior, $N_2>N_1$. En láseres reales también influyen la degeneración de los niveles y la intensidad de las transiciones; la condición relevante es que haya ganancia neta en la transición láser.

### Excitación (bombeo)
Para crear la inversión hay que aportar energía desde el exterior y alejar el medio del equilibrio térmico. Este proceso se denomina bombeo. Entre los métodos están el bombeo óptico con una lámpara u otro láser, el bombeo eléctrico mediante descarga o inyección de corriente y el bombeo químico, que aprovecha la energía de una reacción química.

### Sistemas de tres y cuatro niveles
El láser de rubí es un ejemplo típico de sistema de tres niveles. Los átomos se bombean desde el estado fundamental a un nivel superior y después se relajan rápidamente a un nivel láser superior metaestable. La transición láser los devuelve al estado fundamental. Como el nivel láser inferior es el fundamental, hay que bombear una fracción grande de los átomos para lograr la inversión.

El láser Nd:YAG es un ejemplo típico de sistema de cuatro niveles. Los átomos bombeados se relajan al nivel láser superior y, tras la transición láser, abandonan rápidamente el nivel láser inferior hacia el estado fundamental. Como el nivel láser inferior permanece poco poblado, la inversión suele ser más fácil de alcanzar que en un sistema de tres niveles. El láser de helio-neón también es un sistema multinivel, pero incluye transferencia de energía por colisiones del helio excitado al neón; no se describe correctamente como un simple bombeo directo del neón.

Para ver ejemplos de esquemas de niveles de energía, consulte los [apuntes de óptica láser de la Universidad de Arizona](https://wp.optics.arizona.edu/opti544/wp-content/uploads/sites/54/2021/03/OPTI-544-Lecture-Posted-03222021.pdf).

## 3. El resonador óptico: realimentación y oscilación láser

Con inversión de población, un medio de ganancia puede amplificar un modo óptico seleccionado. Para mantener la oscilación se necesita realimentación que devuelva luz al medio de ganancia. Muchos láseres usan un resonador óptico formado por dos espejos situados alrededor del medio, aunque existen otros diseños, como los resonadores en anillo. Un espejo refleja la mayor parte de la luz; el acoplador de salida transmite una fracción determinada por el diseño. No hay un porcentaje fijo de reflexión o transmisión aplicable a todos los láseres.

1. El bombeo crea la inversión de población, mientras que la emisión espontánea y otras fuentes aportan luz inicial a los modos del resonador.
2. La luz que viaja en los modos admitidos por el resonador se amplifica al atravesar el medio de ganancia.
3. El resonador devuelve parte de la luz a través del medio. La oscilación comienza cuando la ganancia por vuelta completa puede compensar las pérdidas; entonces una parte de la luz sale por el acoplador.
4. Un láser real tiene anchura de línea y coherencia finitas, condicionadas por el resonador, el medio de ganancia, las pérdidas y el ruido. Puede funcionar de forma continua o pulsada.

### Umbral de oscilación y ecuaciones de tasa

El umbral láser es la condición en que la ganancia en una vuelta completa del resonador compensa las pérdidas. La evolución temporal de las poblaciones y del campo óptico suele describirse mediante ecuaciones de tasa acopladas que incluyen las poblaciones de los niveles y el número de fotones dentro del resonador. Como ejemplo limitado, un modelo sencillo de dos niveles con igual degeneración puede usar la siguiente ecuación para la densidad de población del nivel superior:

$$
\frac{dN_2}{dt}=R-\frac{N_2}{\tau}-B\rho(\nu)(N_2-N_1)
$$

Aquí, $N_2,N_1$ son las densidades de población de los niveles, $R$ es la tasa de bombeo por unidad de volumen, $\tau$ es la vida media de la emisión espontánea, $B$ es el coeficiente de Einstein para las transiciones estimuladas y $\rho(\nu)$ es la densidad de energía de radiación cerca de la frecuencia $\nu$. Esta ecuación solo describe el cambio de población del nivel superior. Para calcular la salida, el encendido o las oscilaciones de relajación hace falta un modelo acoplado más completo que incluya el nivel inferior, el campo intracavidad y las pérdidas del resonador.

## 4. Propiedades Comunes de la Radiación Láser

La oscilación láser se produce por la ganancia óptica de la emisión estimulada y la realimentación de una cavidad resonante. Las propiedades observadas dependen del medio de ganancia, la cavidad y las condiciones de funcionamiento. Lo siguiente describe tendencias habituales, no propiedades ideales que todos los láseres alcancen perfectamente.

1. **Anchura espectral estrecha**: Muchos láseres tienen un espectro más estrecho que las fuentes de banda ancha porque la cavidad selecciona las frecuencias que se amplifican. La anchura de línea real depende del láser y de sus condiciones de funcionamiento; la luz láser no es perfectamente monocromática.
2. **Direccionalidad**: La cavidad favorece la luz que viaja en determinadas direcciones, por lo que la salida suele formar un haz relativamente estrecho. Aun así, el haz diverge con un ángulo finito que depende del diseño y de la longitud de onda.
3. **Coherencia**: La emisión estimulada amplifica luz en un modo óptico que mantiene una relación de fase con el campo que la estimula. En un láser real, la correlación de fase es finita tanto en el tiempo como en el espacio, y depende de la anchura espectral y del ruido.
4. **Alta intensidad**: Al concentrar suficiente potencia óptica en una zona pequeña se puede obtener una intensidad alta. El valor depende de la potencia de salida, el tamaño del foco, la duración del pulso y otras condiciones; no todos los láseres tienen la misma intensidad.

Para una introducción a la oscilación y direccionalidad de los láseres, véanse [OpenStax](https://openstax.org/books/university-physics-volume-3/pages/8-6-lasers) y [Cambridge University Press](https://www.cambridge.org/core/books/abs/principles-of-photonics/laser-oscillation/EAE57C0DF25BCAC5FD21ECF4984F72C9).

## 5. Tecnologías Láser de Vanguardia y Perspectivas Futuras

Los sistemas láser utilizan distintos medios de ganancia y arquitecturas.

- **Láseres semiconductores (diodos láser)**: son compactos y se usan ampliamente en comunicaciones ópticas y en equipos de CD, DVD y Blu-ray.
- **Láseres de estado sólido**, como Nd:YAG y titanio-zafiro: emplean un cristal o vidrio como medio de ganancia. Según su diseño, se usan en el procesamiento de materiales, la medicina y la investigación.
- **Láseres de fibra**: utilizan como medio de ganancia una fibra óptica dopada con elementos de tierras raras. Pueden ofrecer una potencia media alta y buena calidad del haz, y se emplean, entre otras aplicaciones, en el procesamiento industrial de materiales.

El bloqueo de modos sincroniza las fases de varios modos longitudinales de la cavidad y se usa habitualmente para generar pulsos ultracortos, sobre todo en el rango de los femtosegundos ($10^{-15}$ s). Los pulsos de attosegundos ($10^{-18}$ s) se producen mediante métodos como la generación de altos armónicos, cuyos componentes coherentes se combinan para formar un pulso ultracorto. El Nobel de Física de 2023 reconoció métodos experimentales para generar pulsos de luz de attosegundos con los que estudiar la dinámica de los electrones en la materia ([Nobel Prize](https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2023-2.pdf)).

Hay ejemplos en [Cambridge University Press sobre láseres semiconductores](https://www.cambridge.org/core/books/abs/lasers-and-electrooptics/semiconductor-lasers/EAA0554B0EF2F6C4607891E1A8FB8D95), el [manual de seguridad láser de la Universidad de Boston](https://www.bu.edu/research/files/2017/03/BU-BMC-Laser-Safety-Manual-Rev3-V3-2016-10-13-reformat-FINAL1.pdf) y la explicación sobre [láseres de fibra del Lawrence Livermore National Laboratory](https://lmf.llnl.gov/science/expanding-photonics-frontiers/fiber-lasers).

## Conclusión

En 1917, la teoría cuántica de la radiación de Einstein trató la emisión estimulada, un proceso que más tarde se empleó en los láseres. En mayo de 1960, Theodore Maiman y sus colegas demostraron el primer láser funcional, cuyo medio de ganancia era el rubí. Los láseres combinan ganancia óptica, inversión de población y realimentación; sus propiedades dependen de su diseño. Hoy se utilizan en comunicaciones, medición, investigación, fabricación y medicina ([artículo de Einstein de 1917](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf); [historia del primer láser de HRL Laboratories](https://www.hrl.com/lasers/lsr_laser.html)).

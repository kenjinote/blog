---
title: "¿Es la arena un sólido o un líquido? La extraña física de la materia granular y la transición de atascamiento"
date: 2026-10-14T01:00:00+09:00
slug: "granular-matter-physics-jamming-transition-friction-sand-rheology"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Ciencia"
  - "Física"
tags:
  - "Materia granular"
  - "Transición de atascamiento"
  - "Cadenas de fuerza"
  - "Reloj de arena"
  - "Dilatancia"
  - "Física no lineal"
---

Tome un puñado de arena seca en la playa y los granos resbalarán entre sus dedos con la fluidez del agua. Sin embargo, apile esa misma arena y camine sobre ella: sostendrá su peso corporal con la firmeza del hormigón armado. Vierta arena en un embudo o un reloj de arena y fluirá como un fluido. Con una abertura suficientemente grande, el caudal granular en régimen estacionario puede depender poco de la altura de llenado. Sacuda un recipiente de frutos secos y las nueces de Brasil más grandes ascenderán misteriosamente a la superficie.

Arena, granos agrícolas, polvos farmacéuticos y el regolito que recubre los asteroides: estos conjuntos macroscópicos de partículas discretas se denominan en física <strong>materia granular (Granular Matter)</strong>.

La materia granular no encaja en los tres estados clásicos de la materia (sólido, líquido, gas). La energía potencial gravitatoria de un solo grano supera por billones de veces la energía térmica ($k_B T$), y la energía mecánica se disipa de forma irreversible mediante fricción y choques inelásticos. El premio Nobel Pierre-Gilles de Gennes la bautizó como el "cuarto estado de la materia".

En este artículo exploraremos su singular mecánica: el efecto Janssen y la saturación de tensiones, las cadenas de fuerza reveladas por fotoelasticidad, la dilatancia de Reynolds, la ley de Beverloo y la revolucionaria transición de atascamiento (Jamming Transition).

---

## 1. El cuarto estado de la materia: naturaleza atérmica y disipación irreversible

### 1.1 Fluctuaciones térmicas despreciables a escala del grano

En la termodinámica que describe fluidos moleculares y medios continuos como el agua y el aire, la energía térmica $k_B T$ es proporcional a la temperatura absoluta $T$. A temperatura ambiente ($300\,\text{K}$), $k_B T$ vale aproximadamente $4.14 \times 10^{-21}\,\text{J}$; $k_B$ es la constante de Boltzmann. Esta energía impulsa el movimiento browniano de las moléculas y da lugar, entre otros fenómenos, a la difusión.

Consideremos un grano de cuarzo habitual de diámetro $d = 1\,\text{mm}$ y densidad $\rho = 2.5 \times 10^3\,\text{kg/m}^3$. Su masa $m$ es:
$$m = \frac{\pi}{6} \rho d^3 \approx \frac{3.1416}{6} \times (2500) \times (10^{-3})^3 \approx 1.31 \times 10^{-6}\,\text{kg} = 1.31\,\text{mg}$$

La energía potencial gravitatoria $\Delta E_g$ necesaria para elevar este grano una altura igual a su diámetro ($h = 1\,\text{mm}$) es:
$$\Delta E_g = m g h = (1.31 \times 10^{-6}\,\text{kg}) \times (9.8\,\text{m/s}^2) \times (10^{-3}\,\text{m}) \approx 1.28 \times 10^{-8}\,\text{J}$$

La relación entre esta energía y la térmica es:
$$\frac{\Delta E_g}{k_B T} \approx \frac{1.28 \times 10^{-8}}{4.14 \times 10^{-21}} \approx 3.1 \times 10^{12}$$

Esta comparación indica que, para granos de alrededor de 1 mm, las fluctuaciones térmicas suelen ser despreciables a la escala del grano para provocar reordenamientos. No significa que la temperatura termodinámica, ni toda magnitud denominada «temperatura efectiva», sea el cero absoluto. En sistemas granulares impulsados, la temperatura granular puede describir las fluctuaciones de velocidad; su significado y valor dependen del estado y de la definición utilizada ([Baldassarri et al. (2005)](https://arxiv.org/abs/cond-mat/0501488); [Bi et al. (2015)](https://arxiv.org/abs/1404.1854)).

```mermaid
flowchart TD
    subgraph ComparacionTermodinamica["Sistemas moleculares frente a materia granular"]
        Molecular["Sistemas moleculares (agua y gases)<br>Energía térmica k_B T ≫ gravedad<br>Movimiento browniano espontáneo y entropía"]
        Granular["Materia granular (arena y granos)<br>Gravedad mgh ≫ k_B T (relación de 10^12)<br>Reordenamiento térmico despreciable a escala del grano"]
    end
    Molecular --> Equilibrio["Rige la termodinámica de equilibrio"]
    Granular --> NoEquilibrio["No equilibrio, disipación por fricción y bloqueo metaestable"]
```

### 1.2 Disipación de energía en colisiones inelásticas

En las colisiones entre granos secos suele disiparse parte de la energía cinética por fricción o deformación. Un modelo de colisión simplificado lo representa mediante un coeficiente de restitución $e<1$. Este coeficiente depende del material y de las condiciones del choque; no existe un único valor aplicable a todos los sistemas o colisiones.

En un gas granular sin aporte externo de energía, las colisiones repetidas reducen las fluctuaciones de velocidad. En ciertas condiciones pueden formarse cúmulos, pero eso no implica que el sistema necesariamente se solidifique en un tiempo finito. Los sistemas impulsados por vibración o cizallamiento pueden mantenerse fuera del equilibrio si el aporte de energía compensa la disipación (véase este [estudio experimental de un gas granular en enfriamiento libre](https://arxiv.org/abs/0803.3567)).

---

## 2. El modelo de Janssen: saturación de tensiones en silos y supuestos

### 2.1 Diferencia frente a la presión hidrostática

En un líquido en reposo de densidad $\rho_f$, la presión manométrica a profundidad $z$ es $P(z)=\rho_f g z$. El material granular puede comportarse de otro modo porque la fricción con la pared cilíndrica del silo soporta parte de la carga. El modelo de Janssen de 1895 idealiza la saturación de la tensión vertical en un silo.

### 2.2 Equilibrio de fuerzas y supuestos del modelo

La profundidad $z$ se mide hacia abajo desde la superficie libre y el radio del silo es $R$. Para densidad aparente $\rho_b$, tensión vertical $\sigma_v$ y tensión cortante en la pared $\tau_w$, el equilibrio de una capa horizontal delgada da
$$\frac{d\sigma_v}{dz}=\rho_b g-\frac{2}{R}\tau_w.$$
El modelo de Janssen supone fricción de pared suficientemente movilizada, $\tau_w=\mu_w\sigma_h$, y una razón de tensiones constante $K=\sigma_h/\sigma_v$. Aquí $\mu_w$ es el coeficiente de fricción de pared y $\sigma_h$ la tensión horizontal. Son supuestos; la razón y el estado de fricción pueden variar con la profundidad en silos reales.

Con $\lambda=R/(2K\mu_w)$ y la condición $\sigma_v(0)=0$ en la superficie libre se obtiene
$$\sigma_v(z)=\rho_b g\lambda\left(1-e^{-z/\lambda}\right).$$
El modelo ideal predice $\sigma_v\approx\rho_bgz$ cerca de la superficie y una aproximación a $\rho_b g\lambda$ a gran profundidad. Las mediciones pueden diferir de esta forma exponencial simple (véase este [comentario sobre el trabajo original de Janssen](https://arxiv.org/abs/cond-mat/0511618)). La ecuación no explica por sí sola una tasa de descarga del reloj de arena casi independiente de la altura: el flujo también depende del tamaño de la abertura y los granos, el rozamiento y el régimen de flujo; la tensión basal por sí sola no explica la tasa observada (véase este [estudio del flujo en relojes de arena](https://arxiv.org/abs/2104.08186)).
## 3. Cadenas de fuerza: transmisión heterogénea de cargas

### 3.1 Redes de fuerzas en experimentos fotoelásticos

Las fuerzas de contacto en un material granular no tienen por qué repartirse uniformemente entre todos los granos. Experimentos casi bidimensionales con partículas fotoelásticas muestran cargas concentradas en algunos contactos, formando redes ramificadas parecidas a cadenas. Estos patrones se denominan cadenas o redes de fuerza. Su estructura depende de la disposición de las partículas, el rozamiento, la carga y la escala de observación; las fuerzas de contacto individuales no son lo mismo que el campo macroscópico de tensiones.

### 3.2 Distribución de las fuerzas de contacto

Una fuerza de contacto puede normalizarse como $f=F/\langle F\rangle$. En muchos empaquetamientos granulares estáticos se ha observado una cola aproximadamente exponencial para las fuerzas grandes. La región de fuerzas pequeñas y los detalles de la distribución varían con el material, el empaquetamiento, el rozamiento, las condiciones de contorno y el método de medida. Por tanto, la forma o la tasa de decaimiento no son constantes universales, y los contactos débiles no carecen de carga.

### 3.3 Reorganización de las rutas de carga

Al cambiar la carga o las condiciones de contorno, la red de contactos y las rutas de fuerzas grandes pueden reorganizarse. Cambios locales pueden afectar la respuesta global, pero no se deben tratar las cadenas como columnas delgadas con una regla universal de pandeo. Tampoco implica que el movimiento de una pequeña fracción fija de granos provoque necesariamente el colapso. La licuefacción del suelo y los fallos de ladera dependen de varios factores, como la presión intersticial, la densidad, el drenaje y las fuerzas entre partículas.

[Kollmer y Daniels (2017)](https://arxiv.org/abs/1703.09169) presentan ejemplos de mediciones fotoelásticas y estadísticas de redes de fuerza. [Goldenberg y Goldhirsch (2003)](https://arxiv.org/abs/cond-mat/0308603) explican la diferencia entre fuerzas a escala de grano y tensión promediada a mayor escala.
## 4. Dilatancia de Reynolds: cambio de volumen bajo cizallamiento

### 4.1 Por qué la arena mojada puede verse pálida y seca por un momento

Al pisar arena saturada cerca de la orilla, puede aparecer alrededor de la huella una zona temporalmente pálida que parece seca. Cuando la arena densa se dilata al cizallarse, aumenta el espacio poroso y baja la presión local del agua. Entonces el agua se desplaza desde la arena saturada cercana hacia los nuevos poros; hasta que llega, la superficie puede parecer seca. Cuando los granos se asientan y vuelve el agua, cambia el aspecto. Este ejemplo depende del grado de saturación y del drenaje.

### 4.2 Empaquetamiento denso bajo cizallamiento

Las partículas no pueden superponerse. Al cizallar un conjunto denso y friccional, los granos pueden subir y pasar sobre sus vecinos, aumentando el volumen del empaquetamiento. Esto es la dilatancia de Reynolds. Un conjunto suelto puede, en cambio, compactarse al cizallarse. La expansión o contracción depende de la densidad inicial, la presión de confinamiento, la forma de las partículas y la trayectoria de tensiones.

### 4.3 Estado crítico y resistencia al corte

En el estado crítico de la mecánica de suelos, el cizallamiento continúa con volumen y tensión estables, y la tasa de dilatancia se aproxima a cero. La densidad en ese estado depende de la presión de confinamiento y del material. La arena densa puede dilatarse al inicio del corte y alcanzar una resistencia máxima, pero la relación entre tensión y dilatancia depende del material, la densidad, la trayectoria de tensiones y el modelo constitutivo; no existe una única ecuación universal.

Sobre el secado temporal de la arena mojada y la competencia entre dilatancia y compactación inducida por el flujo, véase [Kabla y Senden (2009)](https://doi.org/10.1103/PhysRevLett.102.228301). Este estudio de [reología cuasiestática](https://arxiv.org/abs/0805.0178) muestra un ejemplo de respuesta dependiente de la forma de las partículas.
## 5. Ley de Beverloo y descarga granular

En un líquido idealizado que sale por un orificio pequeño, la relación de Torricelli $v=\sqrt{2gH}$ hace que la velocidad dependa de la altura $H$. En cambio, el flujo granular estacionario por una abertura suficientemente grande puede depender poco de la altura de llenado. Esto no significa que el caudal sea perfectamente constante en todos los sistemas: influyen las partículas, la forma del orificio, la fricción con las paredes, el empaquetamiento y los transitorios.

Para la descarga tridimensional por una abertura circular, la ley de Beverloo es un ajuste empírico del caudal másico observado:

$$W = C \rho_b g^{1/2} (D - k d)^{5/2}$$

Aquí $W$ es el caudal másico, $\rho_b$ la densidad aparente, $g$ la aceleración gravitatoria, $D$ el diámetro del orificio y $d$ un diámetro representativo de partícula. Los coeficientes adimensionales $C$ y $k$ dependen de las partículas, la abertura y las condiciones de flujo; no son constantes universales. Esta forma se usa principalmente con aberturas circulares suficientemente grandes para evitar atascos persistentes. Otras geometrías, como una ranura, no tienen por qué seguir el mismo exponente.

La escala $D^{5/2}$ concuerda con un área efectiva del orden de $D^2$ multiplicada por una velocidad característica del orden de $\sqrt{gD}$, estimada a partir de la gravedad y la escala de la abertura. Este argumento dimensional justifica la escala, pero no demuestra un mecanismo microscópico único. El término $(D-kd)$ es una corrección empírica por el tamaño finito de las partículas. El «anillo vacío» es una forma de visualizar esa corrección; no exige que se forme una región vacía bien delimitada ([Beverloo, Leniger y van de Velde (1961)](https://doi.org/10.1016/0009-2509(61)85030-6)).

Cuando la abertura es pequeña respecto a las partículas, pueden formarse arcos temporales o persistentes que obstruyen el paso y detienen el flujo. La probabilidad de atasco depende de más factores que la relación de tamaños: también cuentan la forma y fricción de las partículas, la geometría del orificio, la deformabilidad y las vibraciones. Por ello, no existe un único valor crítico universal de $D/d$ ([Wang et al. (2021)](https://arxiv.org/abs/2102.00958)).

---
## 6. Transición de atascamiento: modelos y alcance

El atascamiento describe cómo un conjunto desordenado de partículas puede sostener esfuerzos y resistir el flujo sin cristalizar. Liu y Nagel propusieron un diagrama de fases conceptual con densidad, esfuerzo y temperatura como ejes para comparar el atascamiento en materiales granulares, coloides, espumas y emulsiones. El diagrama sirve para comparar sistemas; no demuestra que compartan un único mecanismo ni que todos experimenten la misma transición termodinámica. Tratar la arena a temperatura ambiente como $T=0$ es un límite de modelado atérmico en el que se ignoran las fluctuaciones térmicas ([Liu y Nagel (1998)](https://www.nature.com/articles/23819)).

«Punto J» designa una frontera de atascamiento para partículas repulsivas en el límite de temperatura y esfuerzo aplicado nulos. En esferas tridimensionales, sin fricción y casi monodispersas, ciertos protocolos habituales producen una fracción de empaquetamiento crítica cercana a $0{,}64$. Sin embargo, ese valor depende de la distribución de tamaños y de la preparación, y el «empaquetamiento aleatorio compacto» (RCP) no tiene una definición universal única. En empaquetamientos de esferas con fricción, la fracción crítica y el número medio de contactos varían con la fricción y el historial de preparación; el número de contactos no siempre es seis ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306); [Silbert (2010)](https://doi.org/10.1039/C001973A); [Kamien y Liu (2007)](https://arxiv.org/abs/cond-mat/0701343)).

El número de coordinación $Z$ es el número medio de contactos por partícula. En el umbral ideal de atascamiento de esferas sin fricción, el recuento de restricciones da el valor isostático $Z_c=2D$ en el límite de un sistema grande, donde $D$ es la dimensión espacial; en tres dimensiones, $Z_c=6$. No es una regla aplicable sin cambios a todos los empaquetamientos con fricción ni a sistemas finitos. Además, las leyes de potencia de la coordinación y de los módulos elásticos cerca del atascamiento dependen del potencial de interacción, la preparación y la magnitud medida; sus exponentes y saltos de módulo no deben presentarse como constantes universales ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306)).

---

## 7. Segregación por vibración: el efecto nuez de Brasil

En una mezcla vibrada, las partículas grandes pueden acumularse por encima de las pequeñas. Este patrón de segregación por tamaño se conoce como efecto nuez de Brasil. Sin embargo, las partículas grandes o pesadas no siempre ascienden. La dirección depende de la intensidad y frecuencia de la vibración, la densidad, forma y fricción de las partículas y la geometría del recipiente.

Entre los mecanismos propuestos están la percolación de partículas pequeñas por huecos abiertos por la vibración, efectos similares a la flotabilidad causados por el movimiento y la convección granular impulsada por las paredes. Pueden competir o actuar juntos, y su importancia depende de las condiciones. No existe una explicación universal basada en dos mecanismos que siempre cooperen, ni las partículas grandes quedan siempre atrapadas en la superficie ([Knight et al. (1993)](https://doi.org/10.1103/PhysRevLett.70.3728)).

En ciertas condiciones, las partículas grandes descienden: es el efecto nuez de Brasil inverso. Cambiar la vibración puede cambiar la dirección de segregación incluso con la misma mezcla ([Huerta y Ruiz-Suárez (2003)](https://doi.org/10.1103/PhysRevLett.90.014302); [Ellenberger et al. (2006)](https://doi.org/10.1016/j.powtec.2006.03.012)).

---

## 8. Avalanchas, ángulos de pendiente y criticidad autoorganizada (SOC)

### 8.1 Ángulos de pendiente en reposo y durante el flujo

La fricción y el encaje entre granos pueden mantener una pendiente granular en reposo hasta cierta inclinación, a partir de la cual puede iniciarse una avalancha. Mientras los granos fluyen, la pendiente puede detenerse con un ángulo menor. Los nombres y valores medidos de los ángulos de inicio y detención dependen de la distribución de tamaños, la humedad, el recipiente, la preparación y el protocolo experimental. No hay un único valor fijo válido para toda arena.

### 8.2 El modelo de pila de arena BTW y la criticidad autoorganizada

El modelo de pila de arena propuesto por Bak, Tang y Wiesenfeld en 1987 es un modelo de red conocido para estudiar la criticidad autoorganizada (SOC). Se añaden granos lentamente a una red. Si la altura local supera un umbral, los granos se redistribuyen a sitios vecinos; otros desbordamientos pueden desencadenar una avalancha. En las variantes que pierden granos por los bordes, se alternan la entrada lenta y la relajación mediante avalanchas.

Según sus supuestos, el modelo puede producir un intervalo de tamaños de avalancha con comportamiento de ley de potencia. El exponente y la distribución dependen del modelo, la dimensión y las condiciones de contorno. La SOC no es una ley general establecida que explique todos los fenómenos complejos, como los terremotos o las fluctuaciones del mercado. Identificar SOC en un sistema real requiere pruebas y observaciones independientes. Véase el modelo original de [Bak, Tang y Wiesenfeld (1987)](https://doi.org/10.1103/PhysRevLett.59.381).

## 9. Aplicaciones industriales y exploración planetaria

La mecánica granular es relevante tanto para la ingeniería que procesa polvos y partículas como para las ciencias de la Tierra y los planetas. El flujo, la segregación, la compactación y los atascos dependen del material, la geometría del equipo, la humedad y las condiciones de operación. Por ello, se evalúan combinando experimentos, modelos numéricos y datos de campo.

| Campo | Ejemplos de problemas con materiales granulares |
|---|---|
| Procesos farmacéuticos y químicos | Flujo de polvos, segregación durante la mezcla, compactación y alimentación uniforme |
| Ingeniería civil y de riesgos | Movimiento y depósito en flujos de derrubios, deslizamientos y avalanchas |
| Construcción y materiales | Granulometría y empaquetamiento de áridos; flujo y moldeo de polvos y componentes del hormigón |
| Minería, almacenamiento y transporte | Transporte de material triturado, descarga de silos y tolvas, formación de arcos y atascos |
| Ciencias planetarias | Movimiento del regolito, impactos y recogida de muestras en baja gravedad |

### 9.1 El asteroide Ryugu y la mecánica del regolito

Hayabusa2 realizó su primer contacto con la superficie del asteroide Ryugu en febrero de 2019 y recogió material superficial. En abril activó el Small Carry-on Impactor (SCI), que formó un cráter artificial; en julio, un segundo contacto permitió recoger material del subsuelo. Fueron operaciones distintas ([JAXA: primer contacto](https://www.isas.jaxa.jp/en/topics/002051.html); [JAXA: cráter artificial del SCI](https://www.isas.jaxa.jp/en/topics/002146.html)).

Las observaciones de la nave muestran que Ryugu está cubierto de bloques y tiene una porosidad alta, compatible con una estructura de tipo cúmulo de escombros. Como la gravedad en la superficie del asteroide es muy débil, los papeles relativos de la gravedad, los contactos entre granos, los impactos y la cohesión difieren de los terrestres. La importancia de cada fuerza depende del tamaño de grano, el estado de la superficie y el movimiento. Véanse [Watanabe et al. (2019)](https://doi.org/10.1126/science.aav8032) sobre la forma y estructura interna de Ryugu y [Arakawa et al. (2020)](https://doi.org/10.1126/science.aaz1701) sobre el experimento de impacto.

---

## 10. Conclusión: los materiales granulares responden según su estado

En reposo, la arena soporta cargas mediante una red de contactos. Al fluir, los granos se reorganizan; bajo una agitación intensa, chocan repetidamente. Las descripciones de sólido, líquido y gas captan aspectos de estos estados, pero la materia granular es un sistema fuera del equilibrio cuya respuesta cambia con las condiciones.

La forma y el empaquetamiento de los granos, la fricción, las colisiones inelásticas y la acción externa influyen en su comportamiento. Para entender montones de arena, silos o superficies de asteroides, hay que determinar las condiciones de cada caso y contrastar los modelos con las observaciones.

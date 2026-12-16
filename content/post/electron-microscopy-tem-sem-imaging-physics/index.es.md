---
title: "Microscopía electrónica (TEM/SEM): física de los haces de electrones más allá del límite de difracción"
description: "De las ondas de materia y las lentes electromagnéticas a la corrección de aberraciones: principios, técnicas de imagen y límites prácticos de la microscopía electrónica."
slug: "electron-microscopy-tem-sem-imaging-physics"
date: "2026-10-03T05:00:00+09:00"
categories: ["engineering", "physics"]
tags: ["microscopy", "electron-microscopy", "nanotechnology", "quantum-physics"]
image: "eyecatch.jpg"
---

# Introducción: observar el mundo microscópico con electrones

El deseo de observar estructuras demasiado pequeñas para la vista impulsó el desarrollo de los microscopios. La microscopía óptica sigue siendo esencial, pero su resolución está limitada por la difracción de la luz. Para estudiar estructuras a escalas menores se desarrollaron técnicas que emplean haces de electrones.

Este artículo presenta los principios de los microscopios electrónicos de barrido (SEM) y de transmisión (TEM): la longitud de onda electrónica, las fuentes de electrones, las lentes y sus aberraciones, la formación del contraste y la criomicroscopía. Una longitud de onda corta ayuda a alcanzar alta resolución, pero el resultado también depende de las lentes, la muestra, el detector y el método de observación.

## Capítulo 1: Límite de la microscopía óptica y ondas de materia de de Broglie

### 1.1 Límite de difracción de Abbe

Una lente forma imágenes reuniendo luz que ha sido difractada por el objeto. En la descripción de Abbe, para distinguir detalles periódicos deben contribuir a la imagen tanto la onda transmitida de orden cero como, al menos, una onda difractada de primer orden. La distancia mínima resoluble depende de la longitud de onda $\lambda$ y de la apertura numérica $NA$:

$$ d = \frac{\lambda}{2NA} $$

El criterio de Rayleigh ofrece otra definición de resolución para una apertura circular: la separación correspondiente al radio del disco de Airy es $\delta = 0.61\lambda/NA$. Son criterios distintos, por lo que sus valores no coinciden exactamente. En aire, $NA$ suele ser menor que 1; con inmersión en aceite puede alcanzar aproximadamente 1.4. Para luz de 400 nm, las dos expresiones dan unos 143 nm y 174 nm, respectivamente. El valor de 200 nm citado a veces no se obtiene con esos parámetros. El tamaño de los virus varía, y detectarlos ópticamente depende también de la preparación y de la técnica. La difracción limita la resolución, pero no determina por sí sola si un objeto puede detectarse.

### 1.2 Ondas de materia de de Broglie

En 1924, Louis de Broglie propuso que las partículas materiales también tienen propiedades ondulatorias. La longitud de onda asociada a una partícula de momento $p$ viene dada por la constante de Planck $h$:

$$ \lambda = \frac{h}{p} = \frac{h}{mv} $$

Al acelerar un electrón mediante una diferencia de potencial $V$, este adquiere una energía cinética $E_k=eV$. En el régimen no relativista, $E_k=p^2/(2m)$; al despejar el momento e introducirlo en la relación de de Broglie se obtiene:

$$ \lambda = \frac{h}{\sqrt{2meV}} $$

Esta aproximación deja de ser suficiente a los voltajes usados habitualmente en TEM, donde la velocidad del electrón es una fracción importante de la velocidad de la luz.

### 1.3 Corrección relativista de la longitud de onda

La energía total relativista de un electrón acelerado por un voltaje $V$ es la suma de su energía cinética y su energía en reposo:

$$ E = E_k + m_0 c^2 = eV + m_0 c^2 $$

La relación entre energía total y momento es:

$$ E^2 = (pc)^2 + (m_0 c^2)^2 $$

Al sustituir la primera expresión en la segunda y despejar $p$:

$$ (eV + m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$

$$ (eV)^2 + 2eV m_0 c^2 + (m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$

$$ (pc)^2 = (eV)^2 + 2eV m_0 c^2 $$

$$ p = \frac{1}{c} \sqrt{(eV)^2 + 2eV m_0 c^2} = \sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)} $$

Por tanto, la longitud de onda relativista es:

$$ \lambda = \frac{h}{\sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)}} $$

Con los valores de las constantes físicas, la longitud de onda en nanómetros puede aproximarse mediante:

$$ \lambda \approx \frac{1.226}{\sqrt{V \left(1 + 0.978 \times 10^{-6} V\right)}} \text{ [nm]} $$

Para $V=200\,000$ V, la corrección relativista da aproximadamente $0.00251$ nm (2.5 pm), frente a $0.00274$ nm sin ella. La diferencia es cercana al 10 %, así que la corrección importa en estos instrumentos. Que la longitud de onda electrónica sea menor que los espaciamientos atómicos permite formar imágenes de alta resolución, pero no garantiza por sí sola que los átomos se resuelvan: también influyen las aberraciones de las lentes, la muestra, el daño por radiación, el detector y el modo de adquisición.

## Capítulo 2: Fuentes y cañones de electrones

La calidad de la fuente condiciona la corriente disponible en una sonda pequeña, la dispersión energética del haz y su coherencia. Estos factores influyen en la resolución y en las señales que pueden medirse.

La radiancia o brillo describe la corriente por área y ángulo sólido. En una aproximación sencilla se expresa como:

$$ \beta = \frac{I}{\pi r^2 \cdot \pi \alpha^2} = \frac{J}{\pi \alpha^2} $$

Aquí $I$ es la corriente del haz, $r$ el radio efectivo de la fuente, $\alpha$ el semíangulo de apertura y $J$ la densidad de corriente. Una fuente brillante ayuda a obtener una señal útil con una sonda pequeña. La dispersión energética $\Delta E$ puede contribuir a la aberración cromática; el tamaño de fuente y las condiciones de emisión también influyen en la coherencia espacial.

### 2.1 Emisión termoiónica

Al calentar un material, algunos electrones adquieren energía suficiente para superar su función de trabajo $\Phi$ y escapar al vacío. La densidad de corriente termoiónica se aproxima mediante la ley de Richardson-Dushman:

$$ J = A T^2 \exp\left( -\frac{\Phi}{kT} \right) $$

$A$ es la constante de Richardson, $T$ la temperatura absoluta y $k$ la constante de Boltzmann. Las fuentes de tungsteno requieren temperaturas altas y suelen tener una dispersión energética relativamente grande. Los cristales de LaB6 tienen una función de trabajo menor y pueden ofrecer mayor brillo a una temperatura inferior. El rendimiento real depende de la fuente y de sus condiciones de operación.

### 2.2 Emisión de campo

En una fuente de emisión de campo (FEG), un campo eléctrico intenso reduce la barrera superficial y permite que los electrones salgan por efecto túnel. Las fuentes de cátodo frío pueden ofrecer una fuente virtual pequeña y una dispersión energética estrecha, pero son sensibles a la contaminación de la punta y requieren un vacío muy alto y limpieza periódica.

Las fuentes Schottky calientan una punta de tungsteno recubierta y aplican un campo eléctrico. Su corriente suele ser más estable y elevada que la de una fuente de cátodo frío, aunque la dispersión energética es mayor. La elección depende de si se priorizan la coherencia, la estabilidad de corriente, la corriente total o el tipo de análisis.

## Capítulo 3: Lentes electromagnéticas y aberraciones

Las lentes electrónicas usan campos eléctricos o magnéticos para cambiar la trayectoria de los electrones. En los microscopios electrónicos se emplean principalmente lentes magnéticas, formadas por bobinas y piezas polares que concentran el campo cerca del eje óptico.

### 3.1 Fuerza de Lorentz y distancia focal

Una partícula con carga $-e$ y velocidad $\mathbf{v}$ en un campo magnético $\mathbf{B}$ experimenta la fuerza de Lorentz $\mathbf{F}=-e(\mathbf{v}\times\mathbf{B})$. En una lente magnética axial, los componentes radiales y axiales del campo hacen que los electrones describan trayectorias helicoidales y converjan cerca del eje. Bajo la aproximación paraxial y de lente delgada, la potencia de la lente se relaciona con el campo axial mediante:

$$ \frac{1}{f} = \frac{e}{8m_0 V_r} \int_{-\infty}^{\infty} B_z^2(z) dz $$

Aquí $f$ es la distancia focal, $m_0$ la masa en reposo del electrón y $V_r=V(1+eV/(2m_0c^2))$ incorpora la corrección relativista. Esta relación corresponde a un modelo de lente magnética axial; no describe todas las geometrías de lente ni todos los regímenes.

### 3.2 Aberraciones esférica y cromática

La aberración esférica hace que los electrones que entran con ángulos grandes enfoquen en posiciones distintas de los electrones próximos al eje. En aproximación paraxial, el radio del círculo de confusión escala como:

$$ \Delta r_s = C_s \alpha^3 $$

$C_s$ es el coeficiente de aberración esférica y $\alpha$ el ángulo de apertura. Aumentar la apertura puede recoger más información espacial, pero también aumenta esta aberración.

La aberración cromática se debe a diferencias en la energía del haz o a variaciones del voltaje de aceleración y de la corriente de las lentes. Una expresión aproximada para el desenfoque cromático es:

$$ \Delta r_c = C_c \alpha \sqrt{\left(\frac{\Delta V}{V}\right)^2 + \left(\frac{2\Delta I}{I}\right)^2 + \left(\frac{\Delta E}{E}\right)^2} $$

$C_c$ es el coeficiente de aberración cromática. La fórmula representa un modelo para pequeñas variaciones relativas; la contribución efectiva depende del instrumento y de cómo se caracterice el haz.

### 3.3 Teorema de Scherzer

El teorema de Scherzer se aplica a lentes electrónicas estáticas, sin carga espacial y con simetría rotacional: en esas condiciones, sus coeficientes de aberración esférica y cromática son positivos y la lente por sí sola no puede anularlos. Los correctores modernos usan campos multipolares y simetrías adicionales para compensar aberraciones; por eso la limitación no implica que la aberración del sistema completo sea incorregible. La resolución real también depende de la fuente, la estabilidad, la muestra y el detector.

## Capítulo 4: Microscopía electrónica de barrido (SEM)

El SEM forma imágenes al barrer la superficie con un haz de electrones enfocado y medir las señales que produce la interacción entre el haz y la muestra. La intensidad registrada en cada punto se asigna a un píxel. La ampliación depende de la relación entre el ancho del barrido en la pantalla y el ancho barrido sobre la muestra.

### 4.1 Volumen de interacción

Al entrar en una muestra sólida, los electrones primarios sufren múltiples dispersiones elásticas e inelásticas y pierden energía. La región donde se generan las distintas señales se denomina volumen de interacción. Su tamaño y forma dependen del voltaje de aceleración, la densidad y composición del material y la geometría de la muestra; por ello, no tienen un valor único.

### 4.2 Electrones secundarios y contraste topográfico

Los electrones secundarios son electrones de baja energía producidos principalmente por interacciones inelásticas. Solo una fracción de los que se originan cerca de la superficie logra escapar y llegar al detector. La señal depende de la inclinación local, los bordes, la composición, las condiciones del haz y la posición del detector. Estos factores generan contraste topográfico, pero la imagen no es una sombra óptica simple.

### 4.3 Electrones retrodispersados y contraste de composición

Los electrones retrodispersados son electrones primarios que salen de la muestra tras una o más dispersiones elásticas y conservan relativamente alta energía. Su rendimiento suele aumentar con el número atómico medio, por lo que las regiones con elementos más pesados pueden verse más brillantes. El contraste también depende de la topografía, la orientación cristalina, el voltaje y el detector; una imagen BSE no es por sí sola un mapa elemental. La identificación o cuantificación puede requerir EDS u otras técnicas.

### 4.4 Rayos X característicos y análisis EDS

Cuando el haz expulsa un electrón de una capa interna, otro electrón puede ocupar la vacante y emitir un fotón de rayos X con energía característica del elemento. El detector EDS mide la energía de esos fotones y permite identificar elementos; con calibración y modelos adecuados también puede estimarse su concentración. Al barrer el haz se pueden elaborar mapas de distribución, cuya resolución espacial depende del volumen de interacción y de las condiciones experimentales.

## Capítulo 5: TEM y STEM: formación de imagen y contraste

A diferencia del SEM, el TEM usa electrones transmitidos y dispersados por una muestra delgada. El espesor adecuado depende del material, el voltaje de aceleración y el objetivo de la observación. No existe una regla universal de “unas decenas de nanómetros o menos”; FIB y el pulido iónico son métodos posibles de preparación.

### 5.1 Imágenes de campo claro y campo oscuro

En el TEM, el objetivo forma un patrón de difracción en su plano focal posterior y una imagen en el plano imagen. En campo claro, la apertura del objetivo selecciona principalmente el haz transmitido; el contraste puede deberse al espesor, la composición y la difracción. En campo oscuro, se selecciona un haz difractado. Las regiones que cumplen la condición de difracción pueden aparecer brillantes, pero el fondo no tiene por qué ser completamente negro. La orientación cristalina y el espesor deben considerarse al interpretar defectos y deformaciones.

### 5.2 TEM de alta resolución y función de transferencia de contraste (CTF)

En la aproximación de objeto débilmente absorbente, el potencial de la muestra modifica la fase de la onda electrónica. El desenfoque y la aberración esférica del objetivo convierten parte de esa información de fase en contraste de intensidad. Un modelo de la función de aberración de fase es:

$$ \chi(k) = \pi \Delta f \lambda k^2 + \frac{1}{2} \pi C_s \lambda^3 k^4 $$

Aquí $k$ es la frecuencia espacial (con la convención $k=1/d$). La función de transferencia real también depende de la coherencia, el detector y otras aberraciones; el signo de $\Delta f$ puede variar según la convención usada.

Para un objetivo sin corrección de aberración y bajo las hipótesis de Scherzer, se usa como referencia el desenfoque:

$$ \Delta f_S = -1.2 \sqrt{C_s \lambda} $$

La resolución puntual de Scherzer se aproxima por $d = 0.66 C_s^{1/4} \lambda^{3/4}$. Estas expresiones son aproximaciones, no una garantía de que cada franja de red coincida directamente con una fila de átomos. La interpretación depende del espesor, el foco, las aberraciones residuales y, a menudo, de simulaciones de imagen.

### 5.3 STEM y contraste HAADF

En STEM se barre una sonda enfocada sobre una muestra delgada y se mide la intensidad de los electrones transmitidos o dispersados. HAADF recoge electrones dispersados a ángulos altos dentro del intervalo del detector anular. La dispersión elástica de alto ángulo y la dispersión térmica difusa contribuyen a la señal; según las condiciones, su intensidad puede variar aproximadamente como $Z^{1.5}$ a $Z^2$. La imagen no es un contraste Z puro: también influyen el espesor, la orientación cristalina, la canalización del haz y los ángulos del detector. HAADF es menos sensible a los elementos ligeros y no garantiza por sí solo detectar hidrógeno o litio; pueden necesitarse otros modos STEM o espectroscopía.

## Capítulo 6: Corrección de aberraciones y Cryo-EM

### 6.1 Correctores de aberración esférica

Los correctores multipolares introducen campos diseñados para compensar parte de las aberraciones de las lentes del microscopio. La configuración y los aberraciones residuales dependen del diseño y del ajuste del instrumento; no todos los correctores usan la misma disposición.

En algunos TEM/STEM corregidos se ha informado de transferencia de información o resolución cercana a 0,04 nm bajo condiciones específicas de instrumento, voltaje, muestra y medida. No es un valor estándar para todos los equipos ni muestras. La interpretación de imágenes atómicas depende del espesor y orientación de la muestra, las aberraciones residuales y el detector. Se han observado enlaces de elementos ligeros y átomos dopantes con técnicas apropiadas, pero la detección de hidrógeno o litio no puede generalizarse a partir solo de imágenes HAADF.

### 6.2 Criomicroscopía electrónica (Cryo-EM) y estructura de biomoléculas

La criomicroscopía electrónica transformó el estudio estructural de biomoléculas. Jacques Dubochet, Joachim Frank y Richard Henderson recibieron el Premio Nobel de Química de 2017 por avances que hicieron posible preparar muestras biológicas vitrificadas, procesar imágenes de partículas individuales y determinar estructuras con alta resolución.

Las proteínas y los ácidos nucleicos suelen funcionar en entornos acuosos. En el alto vacío de un microscopio electrónico, una muestra no protegida perdería agua; además, la irradiación electrónica causa daño. Cryo-EM permite observar muestras congeladas e hidratadas a baja temperatura y bajo vacío, pero no garantiza que conserven un estado perfectamente nativo ni elimina el daño por radiación.

La vitrificación congela rápidamente la muestra para reducir la formación de cristales de hielo. El resultado depende de la preparación, el soporte y el equipo, así que no existe una única velocidad de enfriamiento aplicable a todos los casos. En el análisis de partículas individuales (SPA), se clasifican y alinean imágenes bidimensionales ruidosas de muchas copias de una molécula, y se combinan para reconstruir un modelo tridimensional.

Los detectores directos de electrones permiten registrar películas que ayudan a corregir el movimiento de la muestra durante la exposición. La resolución alcanzada depende de la muestra, el número y la orientación de las partículas, la dosis, el equipo y el procesamiento. Se han publicado estructuras de Cryo-EM cercanas a 1,5 Å para muestras concretas, pero no es un resultado típico. Cryo-EM no supera de forma general a la cristalografía de rayos X: son métodos complementarios para muestras y preguntas diferentes.

- [JEOL: SEM basics and signals](https://www.jeol.com/products/science/sem.php)
- [JEOL: TEM bright-field and dark-field images](https://www.jeol.com/words/emterms/20121023.072658.php)
- [JEOL: Scherzer focus and aberration-corrected TEM](https://www.jeol.com/words/emterms/20121023.040959.php)
- [Nellist et al.: HAADF-STEM Z dependence](https://www.nature.com/articles/s41598-018-30941-5)
- [Patwardhan et al. (2026): Single-particle cryo-EM](https://doi.org/10.1017/S0033583526100249)
- [EMDB: Electron Microscopy Data Bank](https://www.ebi.ac.uk/emdb/)

# Conclusión: límites y posibilidades de la microscopía electrónica

La microscopía electrónica combina ondas de materia con campos eléctricos y magnéticos para formar imágenes y analizar materiales. Los avances en fuentes, detectores, procesamiento y correctores de aberración ampliaron la información que puede obtenerse, desde la topografía superficial hasta estructuras atómicas y biomoleculares.

La resolución indicada para un instrumento no garantiza el mismo resultado con cualquier muestra. La interpretación depende del contraste, el espesor y la estabilidad de la muestra, la dosis, las aberraciones y el detector. Por eso las imágenes y reconstrucciones deben analizarse teniendo en cuenta las condiciones experimentales.

La microscopía ultrarrápida y los métodos computacionales siguen desarrollándose. Sus escalas temporales y lo que puede inferirse varían según la técnica; no debe suponerse que cualquier instrumento observa directamente el movimiento de átomos en escalas de femtosegundos.

## Referencias

- [JEOL: SEM basics and signals](https://www.jeol.com/products/science/sem.php)
- [JEOL: TEM bright-field and dark-field images](https://www.jeol.com/words/emterms/20121023.072658.php)
- [JEOL: Scherzer focus and aberration-corrected TEM](https://www.jeol.com/words/emterms/20121023.040959.php)
- [Nellist et al.: HAADF-STEM Z dependence](https://www.nature.com/articles/s41598-018-30941-5)
- [Patwardhan et al. (2026): Single-particle cryo-EM](https://doi.org/10.1017/S0033583526100249)
- [EMDB: Electron Microscopy Data Bank](https://www.ebi.ac.uk/emdb/)

---
title: "Por qué los geckos pueden caminar boca abajo en techos de cristal: fuerzas de van der Waals, setas jerárquicas y mecánica de contacto"
description: "Cómo se desplazan los geckos por paredes de vidrio y techos sin pegamento ni succión. El artículo explora las fuerzas de dispersión de London, las estructuras jerárquicas de setas y espátulas, la mecánica de contacto JKR, la adhesión direccional y el movimiento de los dedos a partir de experimentos y modelos."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciencia"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. De una comparación antigua a la mecánica moderna de la adhesión

En el libro IX, capítulo 9 de *Historia animalium*, Aristóteles (384–322 a. C.) describe a un pájaro carpintero que sube y baja por un árbol, incluso con la cabeza hacia abajo, y lo compara con el «lagarto gecko». El sujeto es el pájaro carpintero; no es una descripción directa de un gecko corriendo cabeza abajo. Aquí se cita como comparación antigua ([traducción inglesa, libro IX, capítulo 9](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)).

El geco tokay (*Gekko gecko*) es de gran tamaño, aunque este varía según el sexo y el individuo. Un estudio de escalada vertical de otra especie, *Hemidactylus garnotii*, registró una velocidad máxima de $0,77\,\text{m/s}$ y una frecuencia de paso de $15\,\text{Hz}$. Otro estudio informa de intervalos típicos entre pasos de unos $20\,\text{ms}$. La velocidad y la marcha varían según la especie y las condiciones; estos valores no son universales ([escalada vertical](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adhesión y desprendimiento de los dedos](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Las almohadillas de los geckos se adhieren en seco mediante setas de queratina, no con un pegamento líquido. La estimación, citada con frecuencia, de unos $130\,\text{kgf}$ supone que aproximadamente 6,5 millones de setas de un geco tokay se adhieren simultáneamente con su fuerza máxima. Es una extrapolación teórica, no una demostración de que un gecko pueda cargar ese peso; la fuerza real depende de cuántas setas entren en contacto y de su orientación ([Autumn y Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

¿Cómo pueden los geckos trepar por superficies verticales y alternar rápidamente entre adherirse y despegarse? A continuación se examinan las fuerzas de van der Waals, la mecánica del contacto y el movimiento de los dedos, distinguiendo las estimaciones teóricas de fuerza del rendimiento observado.

## 2. Evaluar las hipótesis de adhesión a la luz de los experimentos

Para explicar la adhesión de los geckos se han propuesto la succión, las secreciones, la fricción simple, el enganche mecánico, la electrostática y las fuerzas capilares. Los estudios de 2000 y 2002 pusieron a prueba predicciones concretas; no demostraron que ninguna otra fuerza contribuya bajo todas las superficies, humedades o movimientos.

En 2000, una seta orientada correctamente y precargada en dirección normal produjo una fuerza adhesiva máxima media de 194 ± 25 μN (n=28) después de deslizarse unos 5 μm. La fuerza también se midió sobre una superficie lisa del sensor, y los resultados son compatibles con la adhesión intermolecular. La fuerza calculada para todo el animal suponiendo que todas las setas se adhieren simultáneamente al máximo es una extrapolación, no una fuerza demostrada por un gecko. Esto no descarta toda posible contribución mecánica en otras superficies ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

En 2002 se compararon dedos de geckos tokay vivos y setas aisladas sobre sustratos muy polarizables. La tensión de cizallamiento fue de 0,213 ± 0,007 N/mm² en GaAs muy hidrófobo y de 0,218 ± 0,008 N/mm² en Si, sin diferencia significativa (P > 0,5). Esto contradice que los puentes capilares de agua sean necesarios y respalda la adhesión de van der Waals en las condiciones probadas. No excluye todos los efectos secundarios de la humedad ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Según estas pruebas, ni la succión ni la fricción por sí solas explican la adhesión observada, y las secreciones no están respaldadas como mecanismo principal. Tampoco se sostienen como explicaciones necesarias la atracción electrostática o los puentes capilares. La fricción puede actuar junto con la adhesión, y los experimentos no demuestran que el enganche mecánico en superficies rugosas o los efectos de la humedad sean siempre nulos. Sí respaldan una contribución importante de las interacciones de van der Waals a la adhesión seca en las condiciones estudiadas.

## 3. Estructura jerárquica multiescala de las almohadillas del gecko tokay (de la macroescala a la nanoescala)

Si las fuerzas de van der Waals actúan entre todos los materiales, ¿por qué no podemos apoyar la palma de la mano sobre un vidrio y quedarnos adheridos como un gecko?

La adhesión de van der Waals cobra importancia cuando las superficies se aproximan a distancias casi atómicas. La piel y el caucho pueden parecer lisos a simple vista, pero la rugosidad microscópica limita el contacto. El área real de contacto depende de la topografía, la carga y la deformabilidad del material; por eso no se puede asignar un único porcentaje a todas las superficies de piel o caucho.

```mermaid
flowchart TD
    L1["Gecko tokay<br/>(Gekko gecko)"] --> L2["Laminillas subdigitales<br/>4 patas · 20 dedos<br/>~15–20 por dedo"]
    L2 --> L3["Setas<br/>(microcerdas)"]
    L3 --> L4["Ramificación jerárquica<br/>Ramas intermedias<br/>~1–2 μm de diámetro"]
    L4 --> L5["Espátulas nanométricas"]
    L5 --> L6["Cadenas de β-queratina<br/>Dipolos cuánticos<br/>D₀: ~0,3–0,4 nm<br/>Fuerzas de London<br/>atraen átomos del sustrato"]
```

La jerarquía conecta laminillas, setas, ramificaciones y espátulas. La figura agrupa estos elementos en categorías estructurales generales; los estudios y modelos pueden contar de distinta manera los niveles de ramificación.


Russell et al. (2026) usaron el límite LDT definido por los tendones y extrapolaron para los 20 dedos un área total de almohadillas de 402 mm², unos 5,73 millones de tallos de setas y más de 2.330 millones de puntas espatuladas. Son estimaciones basadas en muestras, no recuentos directos de todo el animal; las diferencias con cifras anteriores también dependen de cómo se delimita la almohadilla y del método de extrapolación ([Russell et al., 2026](https://doi.org/10.1111/joa.70251)).

En la región LDT delimitada por tendones, el estudio registró unas 16.000–24.000 setas/mm²; la densidad varía a lo largo de la almohadilla.

En esa región, las longitudes de las setas fueron de unos 50–130 μm y sus diámetros basales de 3,5–4,5 μm. Son mediciones de la región LDT delimitada por tendones, no dimensiones universales de todas las setas.

### 3.1 De las laminillas a las setas y las espátulas

Las laminillas subdigitales, unas $15$–$20$ bajo cada dedo, se disponen como pliegues solapados. Una estimación anterior del área proyectada de las almohadillas de las cuatro patas era de unos $220\,\text{mm}^2$. Contienen senos vasculares que forman un cojín de sangre y una red de tendones laterales vinculada a la flexión y extensión de los dedos; estas estructuras ayudan a que la almohadilla siga irregularidades de escala milimétrica. Sobre las laminillas hay filas densas de setas de unos $30$–$130\,\mu\text{m}$ de longitud y $4{,}2$–$5\,\mu\text{m}$ de diámetro. Se cita una densidad cercana a 14.000 setas/$\text{mm}^2$; Autumn et al. (2000) estimaron unas 500.000 por pata, alrededor de $2\times10^6$ en las cuatro patas. El cálculo alternativo de área por densidad produce cerca de $3{,}08\times10^6$, por lo que estas cifras dependen del método de estimación.

Cada seta se ramifica en niveles sucesivos y termina en unas 100–1.000 espátulas. El tallo mide aproximadamente $0{,}5\,\mu\text{m}$; el extremo triangular tiene unos $200\,\text{nm}$ de ancho y $5$–$10\,\text{nm}$ de grosor. Estimaciones anteriores situaban el total para las cuatro patas entre $2\times10^8$ y $2\times10^9$ espátulas. Estas cifras varían según el estudio y el método de recuento.

Para la región LDT delimitada por los tendones, Russell et al. (2026) estimaron unos 250–560 extremos espatulados por seta, con un aumento desde la zona proximal hacia la distal de la almohadilla. Es difícil aislar y contar los extremos de cada seta, por lo que esta estimación es aproximada.

### 3.2 Módulo efectivo y criterio de Dahlquist: modelo y mediciones

El criterio de Dahlquist es una pauta empírica para adhesivos sensibles a la presión: un módulo de Young de unos 100 kPa o menos a temperatura ambiente y 1 Hz se asocia con la pegajosidad. No es una ley universal ni una prueba directa de la adhesión del gecko.

Un modelo simplificado trata una seta cilíndrica inclinada como una viga en voladizo y el conjunto como una capa continua:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Con E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm y α₀=45°, se obtienen unos 179 kPa. Es una estimación idealizada, no una medición. Autumn et al. (2006) midieron conjuntos de setas aisladas: 83 ± 4,0 kPa en compresión vertical, 86 ± 4,4 kPa a +45° en la dirección natural de arrastre y 110 ± 4,7 kPa a −45° en sentido opuesto. Los conjuntos se comportan como sólidos elásticos con rigidez direccional, no como adhesivos viscoelásticos. No se demuestra que cumplan el criterio en todas las direcciones ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Medición de una seta y extrapolaciones teóricas al animal completo

En su artículo de *Nature* de 2000, Autumn, Liang (Y. A. Liang), Kenny y Full utilizaron un sensor MEMS de cantiléver piezorresistivo, microfabricado y de dos ejes, muy sensible. Con él midieron directamente por primera vez la fuerza adhesiva generada por una sola seta aislada con pinzas.

- <strong>Adhesión máxima de cizallamiento de una seta (fuerza paralela a la superficie):</strong> Tras aplicar una pequeña precarga normal, arrastraron la seta unos $5\,\mu\text{m}$ en paralelo a la superficie. La fuerza máxima fue $F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$ (unos $200\,\mu\text{N} \approx 20\,\text{mgf}$).
- <strong>Adhesión normal de desprendimiento de una seta aislada:</strong> Autumn et al. (2002) midieron unos $40\,\mu\text{N}$ de adhesión normal al poner una seta aislada en contacto con un voladizo MEMS y retirarla. No es una fuerza de cizallamiento inicial y constituye una medición distinta de la fuerza máxima de cizallamiento tras deslizar unos $5\,\mu\text{m}$.
- <strong>Extrapolación teórica de la adhesión normal de desprendimiento para las cuatro patas (depende del número estimado de setas)</strong>: Con $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$ y $2 \times 10^6$ setas, el producto es:
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (\text{unos } 8{,}2\,\text{kgf})$$
  Autumn et al. (2000) estimaron unas 500.000 setas por pata, alrededor de 2 millones en las cuatro patas. Si todas ejercieran simultáneamente la fuerza máxima de cizallamiento de $200\,\mu\text{N}$, el límite teórico sería:
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{setas/pata} \times 4\,\text{patas}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (\text{unos } 41\,\text{kgf})$$
  Una estimación distinta de Autumn y Peattie (2002) indica $6{,}5 \times 10^6$ setas por gecko tokay; bajo el mismo supuesto, daría $1.300\,\text{N}$ (unos $133\,\text{kgf}$). Las estimaciones publicadas del número de setas difieren. Ambos resultados son valores teóricos que suponen que todas las setas contactan la superficie simultáneamente y con una orientación óptima; no son cargas medidas.
- <strong>Cómo interpretar la comparación simple de fuerzas:</strong> Un animal de $50\,\text{g}$ pesa unos $0{,}5\,\text{N}$. Si cada seta aportara una fuerza máxima de cizallamiento de $200\,\mu\text{N}$, unas 2.500 setas sumarían ese valor según la aritmética. No es un factor de seguridad ni un número de contactos medidos; presupone que las fuerzas se alinean y suman. La adhesión normal de desprendimiento, de unos $40\,\mu\text{N}$, corresponde a otra dirección y no se cuenta como fuerza de cizallamiento que sostenga el peso.

## 4. Fuerzas de van der Waals: de las moléculas al contacto macroscópico

La adhesión seca entre una espátula de gecko y una superficie de vidrio o semiconductor puede incluir interacciones de van der Waals entre moléculas. Hay que distinguir la interacción entre pares moleculares de la geometría de las superficies reales; las ecuaciones siguientes son modelos idealizados.

### 4.1 Tres contribuciones a la interacción de van der Waals

Para moléculas neutras separadas por $r$, el potencial de van der Waals reúne las contribuciones de Keesom (orientación de dipolos permanentes), Debye (inducción) y London (dispersión):
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$

La forma $r^{-6}$ se aplica en el régimen no retardado, cuando la separación es mucho menor que las longitudes de onda características de las transiciones electrónicas. A distancias mucho mayores, el retardo cambia la dependencia asintótica a $r^{-7}$ (interacción de Casimir–Polder).
Las setas del gecko están basadas en queratina, pero no debe suponerse que su superficie más externa sea una capa uniforme de β-queratina apolar. Estudios sensibles a la superficie informan de una película lipídica ordenada de pocos nanómetros sobre las espátulas, mientras que la química molecular de la superficie sigue en estudio (Rasmussen et al., 2022; Holler et al., 2022). Los dedos de geckos vivos eran muy hidrófobos y, aun así, se adherían de forma similar a superficies polarizables muy hidrófobas e hidrófilas (Autumn et al., 2002). Para un par hipotético de moléculas apolares desaparecen los términos de Keesom y Debye asociados a dipolos permanentes, pero puede persistir la dispersión de London; esto no demuestra que la adhesión del gecko se deba exclusivamente a la interacción de London.

Los promedios térmicos de orientación se describen mediante los términos de Keesom y Debye:
$$U_{\text{Keesom}}(r)=-\frac{2}{3k_BT}\frac{p_1^2p_2^2}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Keesom}}=\frac{2p_1^2p_2^2}{3(4\pi\varepsilon_0)^2k_BT}$$
$$U_{\text{Debye}}(r)=-\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Debye}}=\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2}$$
### 4.2 Derivación cuántica de la dispersión de London

Consideremos dos átomos o moléculas neutros y esféricamente simétricos, $1$ y $2$, separados una distancia $r$ a lo largo del eje $z$ ($r\gg a_0$, donde $a_0$ es el radio de Bohr, de modo que las funciones de onda electrónicas no se solapan). En el modelo de oscilador de Drude de London, la nube de electrones de valencia de cada partícula (carga efectiva $-e$ y masa $m_e$) se representa como un oscilador armónico cuántico, tridimensional e isotrópico, con desplazamiento $\hat{\mathbf{u}}_i=(\hat{x}_i,\hat{y}_i,\hat{z}_i)$, momento $\hat{\mathbf{p}}_i$ y frecuencia de resonancia característica $\omega_i$. Se cumple aproximadamente $\hbar\omega_i\approx I_i$, donde $I_i$ es el primer potencial de ionización (del orden de $10\,\text{eV}$).

En un campo eléctrico estático $\mathbf{E}$, la fuerza clásica de restitución $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$ induce un momento dipolar $\mathbf{d}_i=e\mathbf{u}_i=\frac{e^2}{m_e\omega_i^2}\mathbf{E}$. Por tanto, la polarizabilidad electrónica estática $\alpha_i$, en unidades SI ($\mathbf{d}_i=\alpha_i\mathbf{E}$), es:

$$\alpha_i=\frac{e^2}{m_e\omega_i^2}$$

El hamiltoniano no perturbado $\hat{H}_0$ de los dos osciladores sin interacción es:

$$\hat{H}_0=\sum_{i=1,2}\left(\frac{\hat{\mathbf{p}}_i^2}{2m_e}+\frac{1}{2}m_e\omega_i^2\hat{\mathbf{u}}_i^2\right)$$

El estado fundamental $|0,0\rangle=|0_x,0_y,0_z\rangle_1\otimes|0_x,0_y,0_z\rangle_2$ tiene una energía total de punto cero $E_{0,0}^{(0)}=\frac{3}{2}\hbar(\omega_1+\omega_2)$. Como la función de onda gaussiana del estado fundamental tiene paridad par, el valor esperado del operador de dipolo eléctrico $\hat{\mathbf{d}}_i=e\hat{\mathbf{u}}_i$ es exactamente cero:

$$\langle0|\hat{\mathbf{d}}_i|0\rangle=\mathbf{0}$$

Sin embargo, según el <strong>principio de incertidumbre de Heisenberg ($\Delta x_i\Delta p_{x,i}\ge\hbar/2$)</strong>, la nube electrónica no puede permanecer inmóvil en el núcleo. Está sometida a <strong>fluctuaciones cuánticas de punto cero</strong> continuas, por lo que la varianza del dipolo en el estado fundamental no es cero:

$$\langle0|\hat{\mathbf{d}}_i^2|0\rangle=e^2\langle0|\hat{x}_i^2+\hat{y}_i^2+\hat{z}_i^2|0\rangle=3e^2\left(\frac{\hbar}{2m_e\omega_i}\right)=\frac{3}{2}\hbar\omega_i\alpha_i\neq0$$

En un instante dado, el <strong>dipolo instantáneo</strong> fluctuante $\hat{\mathbf{d}}_1$ de la molécula 1 genera un campo eléctrico $\mathbf{E}_{1\to2}$ en la molécula 2 e induce allí un dipolo correlacionado y en fase $\hat{\mathbf{d}}_2$. El hamiltoniano de perturbación electrostática dipolo-dipolo $\hat{V}_{\text{dd}}$, a lo largo del eje $z$, es:

$$\hat{V}_{\text{dd}}=\frac{\hat{\mathbf{d}}_1\cdot\hat{\mathbf{d}}_2-3(\hat{\mathbf{d}}_1\cdot\hat{\mathbf{z}})(\hat{\mathbf{d}}_2\cdot\hat{\mathbf{z}})}{4\pi\varepsilon_0r^3}=\frac{e^2}{4\pi\varepsilon_0r^3}\left(\hat{x}_1\hat{x}_2+\hat{y}_1\hat{y}_2-2\hat{z}_1\hat{z}_2\right)$$

Apliquemos la teoría de perturbaciones de Rayleigh-Schrödinger:

- <strong>Desplazamiento energético de primer orden $\Delta E^{(1)}$:</strong>
  $$\Delta E^{(1)}=\langle0,0|\hat{V}_{\text{dd}}|0,0\rangle=0$$
  porque $\langle0|\hat{x}_i|0\rangle=\langle0|\hat{y}_i|0\rangle=\langle0|\hat{z}_i|0\rangle=0$.
- <strong>Desplazamiento energético de segundo orden $\Delta E^{(2)}$:</strong>
  $$\Delta E^{(2)}=-\sum_{(n_1,n_2)\neq(0,0)}\frac{|\langle n_1,n_2|\hat{V}_{\text{dd}}|0,0\rangle|^2}{E_{n_1,n_2}^{(0)}-E_{0,0}^{(0)}}$$
  El operador de creación en $\hat{x}_i=\sqrt{\frac{\hbar}{2m_e\omega_i}}(\hat{a}_{x,i}+\hat{a}_{x,i}^\dagger)$ acopla el estado fundamental $|0\rangle$ únicamente con el primer estado excitado $|1\rangle$. El elemento de matriz es $\langle1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$, y el denominador de excitación es $E_{1,1}^{(0)}-E_{0,0}^{(0)}=\hbar(\omega_1+\omega_2)$. Por eso solo contribuyen los tres estados intermedios doblemente excitados $|1_x,1_x\rangle$, $|1_y,1_y\rangle$ y $|1_z,1_z\rangle$. La suma de los cuadrados de los factores direccionales es $1^2+1^2+(-2)^2=6$:
  $$U_{\text{London}}(r)=\Delta E^{(2)}=-\frac{6e^4}{(4\pi\varepsilon_0)^2r^6}\left(\frac{\hbar}{2m_e\omega_1}\right)\left(\frac{\hbar}{2m_e\omega_2}\right)\frac{1}{\hbar(\omega_1+\omega_2)}$$

Al sustituir $\frac{e^2}{m_e\omega_i}=\alpha_i\omega_i$ se obtiene el <strong>potencial de dispersión de Fritz London (1930)</strong>:

$$U_{\text{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$

Cuando las frecuencias características de excitación o ionización de ambas especies son similares ($\omega_1\approx\omega_2=\omega_0$), la expresión se simplifica a la forma habitual:

$$\boxed{U_{\text{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}\implies C_{\text{London}}=\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2}}$$

Esta ecuación tiene varias consecuencias físicas:

1. Es directamente proporcional a la constante de Planck reducida $\hbar$: la dispersión de London es una contribución cuántica. En la adhesión del gecko es una de las contribuciones descritas aquí; este potencial entre pares no determina por sí solo la adhesión macroscópica entre superficies ni la capacidad de trepar, que también dependen de los materiales, la separación y la geometría del contacto.
2. A diferencia de la interacción de orientación de Keesom ($\propto1/T$), el término idealizado de dispersión de London no tiene una dependencia simple de $1/T$. Esto por sí solo no demuestra que un adhesivo diseñado conserve su rendimiento a temperaturas criogénicas; hay que probar el sistema completo de material y contacto.
3. En el modelo de oscilador isotrópico, la contribución de dispersión de London entre átomos y moléculas polarizables ($\alpha>0$) es atractiva e independiente de la orientación. Esto no implica que todos los pares de materiales tengan la misma fuerza de adhesión macroscópica.

### 4.3 Integración de Hamaker y ley de fuerza esfera-plano
Para una molécula a distancia $z$ sobre un semiespacio plano y, después, para una esfera de radio $R$ frente al plano, la integración de volumen da:
$$U_{\text{mol-plane}}(z)=-\int_z^{\infty}dz'\int_0^{\infty}\frac{C\rho_2}{(\rho_{\text{cyl}}^2+z'^2)^3}\,2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}}=-\frac{\pi C\rho_2}{6z^3}$$
$$U_{\text{sphere-plane}}(D_0)=-\int_0^{\infty}\frac{\pi C\rho_2}{6(D_0+h)^3}\rho_1(2\pi Rh\,dh)=-\frac{\pi^2C\rho_1\rho_2R}{6D_0}=-\frac{A_HR}{6D_0}$$

En sólidos, la constante de Hamaker depende del material; un intervalo orientativo es $(0{,}4\text{–}4{,}0)\times10^{-19}\,\text{J}$. Aquí se usa $10^{-19}\,\text{J}$ ($100\,\text{zJ}$) como valor representativo.

Estas integrales producen un potencial molécula-plano proporcional a $z^{-3}$ y uno esfera-plano proporcional a $D_0^{-1}$. $A_H=\pi^2 C
ho_1
ho_2$ es la constante de Hamaker.

 Aproximación de Hamaker y modelo esfera-plano

En 1937, Hamaker integró el potencial molecular por pares sobre dos cuerpos macroscópicos. Para una punta esférica de radio $R$ a distancia $D_0\ll R$ de un plano se obtiene:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Con $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ y $D_0=0{,}35\,\mathrm{nm}$, el modelo estima unos $13{,}6\,\mathrm{nN}$. Huber et al. midieron cerca de $10\,\mathrm{nN}$ para una espátula individual. Coinciden en orden de magnitud, pero el cálculo depende de parámetros supuestos y de una geometría idealizada; no es una medición directa ni una predicción universal ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

El trabajo termodinámico de adhesión por unidad de área se obtiene integrando la presión atractiva desde la separación de equilibrio hasta el infinito:
$$W_{\text{ad}}=\int_{D_0}^{\infty}P_{\text{vdW}}(D)\,dD=\int_{D_0}^{\infty}\frac{A_H}{6\pi D^3}\,dD=\frac{A_H}{12\pi D_0^2}$$
Con los valores supuestos $A_H=1.0\times10^{-19}\,\text{J}$ y $D_0=0.35\,\text{nm}$ se obtiene $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$ ($\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$). Para un potencial ideal de Lennard–Jones 6–12:
$$w(D)=-\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2-\frac{1}{4}\left(\frac{D_0}{D}\right)^8\right],\qquad D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$$
$$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa}$$
Este valor es una resistencia teórica local idealizada, no una medición de la adhesión de la pata del gecko.

### 4.4 Teoría de Lifshitz y superficies reales

La suma por pares de Hamaker solo aproxima los efectos electromagnéticos de muchos cuerpos en materiales densos. La teoría de Casimir-Lifshitz describe la interacción entre los materiales 1 y 2 a través del medio 3 mediante su respuesta dieléctrica. Una aproximación óptica habitual es:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$

El primer término aproxima las contribuciones electrostáticas y polares de frecuencia cero (Keesom y Debye). El segundo aproxima la dispersión óptica (London) y utiliza una frecuencia principal de absorción electrónica de $\omega_e\approx3\times10^{16}\,\text{rad/s}$. Esta aproximación de dos términos simplifica la dependencia con la frecuencia; no sustituye la respuesta dieléctrica completa de los tres medios. Por tanto, el índice de refracción por sí solo no permite predecir de forma unívoca la adhesión real.

Este marco sugiere posibles mecanismos, pero los experimentos solo establecen el comportamiento en las condiciones que probaron:

1. <strong>¿Por qué puede haber adhesión sobre GaAs hidrófobo?</strong> El GaAs repele el agua, pero su índice de refracción en el visible es relativamente alto, $n_2\approx3{,}3\text{–}3{,}8$. En la aproximación óptica, ese contraste puede contribuir al término de dispersión de London. Es una explicación basada en el modelo. Autumn et al. (2002) compararon GaAs con Si, no con vidrio, y no encontraron diferencias significativas entre las tensiones de cizallamiento de los dedos: $0{,}213\pm0{,}007\,\text{N/mm}^2$ en GaAs y $0{,}218\pm0{,}008\,\text{N/mm}^2$ en Si ($P>0{,}5$; [estudio primario](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).
2. <strong>¿Por qué es débil la adhesión sobre PTFE seco?</strong> Se ha observado una adhesión débil sobre PTFE seco. Su bajo índice de refracción y su respuesta de polarización pueden contribuir, pero no bastan para determinar por sí solos la causa. Stark et al. (2013) observaron en pruebas con animales completos una menor adhesión por cizallamiento sobre PTFE seco y una adhesión mayor sobre PTFE bajo el agua ([estudio primario](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/); [estudio de 2015](https://doi.org/10.1098/rsif.2015.0464)).
3. <strong>¿Cómo cambia la adhesión bajo el agua?</strong> Sustituir el aire por agua como medio 3 cambia la respuesta dieléctrica y la energía interfacial. Stark et al. (2013) observaron una reducción de la adhesión por cizallamiento bajo el agua en superficies hidrófilas, ninguna diferencia en superficies de humectabilidad intermedia o hidrófobas, y una adhesión mayor en PTFE. Un estudio de 2014 examinó si una capa de aire (plastrón) alrededor de las almohadillas superhidrófobas de los dedos desplaza el agua de la interfaz ([estudio primario](https://pubmed.ncbi.nlm.nih.gov/24944119/)). Estos resultados muestran que la adhesión bajo el agua depende de la superficie y de las condiciones de ensayo; no establecen un mecanismo ni una intensidad iguales para todas las superficies hidrófobas.

El índice de refracción visible es solo un indicador aproximado de las interacciones de dispersión. Sin las respuestas dieléctricas dependientes de la frecuencia de los tres medios, no se pueden ordenar de manera unívoca las constantes de Hamaker ni la adhesión entre superficies. Las mediciones de GaAs/Si y los resultados de PTFE seco y húmedo no determinan las constantes de Hamaker exactas ni una causa única del deslizamiento.


## 5. Cómo puede aumentar la adhesión al dividir el contacto: mecánica JKR y principio de división del contacto

Pasemos a la mecánica del contacto que ayuda a explicar por qué su división puede favorecer la adhesión. Si el área aparente total $A_0$ de las almohadillas se mantiene fija, ¿por qué se reparte entre tantas espátulas nanométricas? Estimaciones anteriores situaban su número en torno a uno o dos mil millones en los cuatro pies.

Adaptarse a la rugosidad microscópica de la pared es una razón geométrica. Otra es el resultado idealizado de Arzt, Gorb y Spolenak (2003): con el área total fija y contactos semejantes, dividirla en $N$ contactos puede aumentar la fuerza total de desprendimiento en proporción a $\sqrt{N}$. La relación depende de los supuestos del modelo y no implica que todas las espátulas reales soporten carga simultáneamente.

### 5.1 Derivación de la fuerza de desprendimiento JKR (Johnson, Kendall y Roberts, 1971)

En la mecánica de contacto de Hertz, la adhesión superficial se omite: una esfera elástica de radio $R$ presionada contra un sustrato plano por una carga compresiva $P$ forma un contacto de radio $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$. Como omite la adhesión superficial, esta teoría no puede sostener una carga de tracción y predice una fuerza de desprendimiento nula. En 1971, Kenneth L. Johnson, Kevin Kendall y Alan D. Roberts incorporaron el trabajo termodinámico de adhesión $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ a la teoría del contacto elástico, en el marco de la mecánica de fractura de Griffith (*Proc. R. Soc. Lond. A* 324:301–313). Para el contacto de van der Waals se utiliza aquí la estimación $W_{\text{ad}}\approx A_H/(12\pi D_0^2)\approx30\text{–}60\,\text{mJ/m}^2$. El módulo efectivo es $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

La energía total combina la deformación elástica, el potencial de la carga aplicada y la energía superficial ganada al formar un área de contacto $\pi a^2$: $U_S=-\pi a^2 W_{\text{ad}}$. Al minimizar la energía total respecto al radio de contacto se obtiene la ecuación de equilibrio JKR:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Incluso con carga aplicada nula ($P=0$), la energía superficial produce un contacto finito, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Al aumentar la carga de tracción ($P<0$), la solución se vuelve inestable cuando el discriminante de la raíz llega a cero:

$$6\pi W_{\text{ad}} R P_{\text{crit}} + (3\pi W_{\text{ad}} R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Por tanto, la fuerza máxima de desprendimiento de un contacto esférico es $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. En el límite DMT, aplicable a contactos más rígidos y de menor radio, el coeficiente cambia a $2\pi W_{\text{ad}}R$. JKR y DMT predicen dependencia lineal con el radio, pero en el régimen intermedio de Maugis–Dugdale (1992) el coeficiente cambia; la misma regla de escalado no debe extenderse sin comprobar que los contactos permanecen en el mismo régimen.

### 5.2 Derivación de la amplificación $\sqrt{N}$ por división del contacto

Considérese primero una almohadilla esférica de radio aparente $R_0$ y área proyectada $A_0=\pi R_0^2$. Su fuerza JKR de desprendimiento es $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Si la misma área se divide en $N$ subcontactos esféricos semejantes de radio $r_N$, conservando la fracción de ocupación del área, entonces:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

La fuerza de cada subcontacto se reduce a $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Si los $N$ subcontactos actúan en paralelo y comparten la carga, la fuerza total ideal es:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Así, el modelo ideal predice que dividir el contacto en $10^9$ elementos multiplica la fuerza por $\sqrt{10^9}\approx31.623$. Una interpretación geométrica es que el perímetro total de los contactos crece como $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Esta deducción depende de conservar área aparente y condiciones superficiales comparables; no garantiza que todos los contactos reales soporten carga a la vez ni que la ampliación se mantenga al cruzar de un régimen de contacto a otro.

Como ejemplos, $N=100$ da el factor ideal $\sqrt{100}=10$, mientras que $N=10\,000$ da $\sqrt{10^4}=100$.

### 5.3 Escalado alométrico en estructuras adhesivas comparadas

Bajo escalado geométrico isométrico, la masa corporal $m$ crece como el cubo de una longitud característica $L$ ($m\propto L^3$), mientras que el área de la almohadilla crece como $A_0\propto L^2\propto m^{2/3}$. Para que la fuerza JKR ideal ($F_{\text{total}}\propto\sqrt{N}R_0$) siga el peso, se requiere $N\propto m^{4/3}$. Por tanto, la densidad areal de contactos terminales $\rho_A=N/A_0$ escala como:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb y Spolenak (2003) compararon la densidad de elementos terminales en sistemas adhesivos pilosos de varios grupos animales. El ajuste publicado fue $\log N_A=13.8+0.699\log m$ (con $m$ en kg, $N_A$ en $\text{m}^{-2}$ y $R=0.919$), próximo a la pendiente teórica $2/3$. El artículo no informa mediciones de 300 especies: es una tendencia de la muestra comparativa, no una ley universal. Los diámetros terminales informados para los animales estudiados abarcan $0.2$–$5.0\,\mu\text{m}$. El modelo relaciona la masa con la densidad bajo sus supuestos; no demuestra por sí solo una trayectoria evolutiva concreta.

### 5.4 Insensibilidad a los defectos y adaptación a superficies rugosas fractales

La subdivisión del contacto a escalas nanométricas introduce consideraciones de mecánica de fractura además de la regla idealizada de $\sqrt{N}$.
Los radios de contacto nanométricos considerados aquí son aproximadamente $r_N \approx 50\text{–}100\,\text{nm}$.

1. **Parámetro de Tabor y transición JKR–DMT.** El parámetro adimensional de Tabor ayuda a distinguir los regímenes de contacto adhesivo:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   Para $\mu_T \gg 5$ se aproxima el límite JKR, con $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; para $\mu_T \ll 0.1$ se aproxima el límite DMT, con $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. En el régimen intermedio de Maugis–Dugdale, el coeficiente depende del parámetro de transición, que también depende del tamaño del contacto. Por tanto, no se debe extender un mismo coeficiente ni una regla universal de $\sqrt{N}$ a contactos que cruzan de un régimen a otro.

2. **Sensibilidad a la forma del contacto y radio crítico (Gao y Yao, 2004).** Los defectos y grietas pueden concentrar tensiones y reducir la resistencia adhesiva respecto a la resistencia teórica $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$. En el modelo de fibras cilíndricas de Gao y Yao, la relación para el radio crítico es:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   Con los valores ilustrativos $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ y $\sigma_{\text{th}} \approx 30\,\text{MPa}$:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   Este radio crítico depende del modelo y de sus parámetros. No es el ancho de una espátula: el ancho reportado de 100–200 nm es una magnitud distinta. El resultado tampoco demuestra que no se formen grietas en todas las espátulas reales ni que la evolución haya ajustado su anchura a ese radio.

3. **Rugosidad fractal y estructura jerárquica.** Parte de las superficies autoafines se aproxima mediante un espectro de potencia $C(q)\propto q^{-2(1+H)}$; el exponente $H$ depende del material y del intervalo de escalas medido. El modelo teórico de fibras jerárquicas de Yao y Gao (2006) predice mayor tolerancia a defectos a varias escalas bajo sus supuestos. La rotura de las propias fibras limita esa tolerancia, de modo que el modelo no garantiza que una grieta nunca se propague ni que el sistema adhesivo real no pueda fallar.

---

## 6. Adhesión direccional y liberación de la almohadilla digital


### 6.1 Ecuación de pelado de películas elásticas de Kendall (1975): modelo general

La ecuación de Kendall (1975) describe el pelado de una película elástica genérica desde un sustrato rígido e incluye su estiramiento:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

En esta ecuación, $R(\dot{c})$ representa la energía de fractura interfacial por unidad de área a la velocidad de grieta $\dot{c}$; no es el trabajo termodinámico de adhesión y puede depender de esa velocidad.

Si el frente de pelado avanza $\Delta x$ (anchura $b$, espesor $d$ y módulo elástico $E$), las contribuciones son:
1. Energía de formación de la nueva interfaz: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. Energía de deformación elástica almacenada: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. Trabajo de la fuerza externa: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
Del balance $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$, dividido por $b\Delta x$, se obtiene la ecuación anterior. Es la derivación del modelo general de película, no un modelo del dedo del gecko.


Es un modelo general de película, no un modelo validado por sí solo para el desprendimiento de los dedos del gecko.

En los límites del modelo general de película delgada, cuando $\theta\to0$ desaparece el término geométrico y la elongación elástica determina la fuerza. Si se desprecia la elongación, resulta $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$. Estos casos límite idealizados no describen cuantitativamente el desprendimiento de los dedos ni de las setas del gecko.

### 6.2 Adhesión por fricción y ángulos de desprendimiento medidos

Autumn et al. (2006) midieron conjuntos de setas aisladas y dedos de geckos vivos. El ángulo medio de desprendimiento fue $25{,}5\pm0{,}2^\circ$ en un dedo vivo ($N=181$), $24{,}6\pm0{,}9^\circ$ en conjuntos aislados y $30{,}0\pm0{,}27^\circ$ en setas aisladas. La adhesión aumentó con la fuerza de cizallamiento y el ángulo se mantuvo casi constante en el intervalo de fuerzas probado. Por ello, los autores rechazaron el modelo macroscópico de pelado de cinta para los dedos y propusieron la adhesión por fricción. La hiperextensión digital se observa durante la liberación, pero no demuestra que la ecuación de Kendall prediga la fuerza o el tiempo de desprendimiento del gecko.

```mermaid
flowchart TD
    subgraph Attach["Adhesión: adhesión friccional dependiente del cizallamiento"]
        A1["La almohadilla digital contacta con el sustrato"] --> A2["La matriz de setas se cizalla siguiendo su curvatura natural"]
        A2 --> A3["La adhesión aumenta con la fuerza de cizallamiento"]
    end
    subgraph Detach["Liberación: hiperextensión observada del dedo"]
        D1["El dedo se hiperextiende durante la liberación"] --> D2["Ángulo medio de desprendimiento: dedo vivo 25,5 ± 0,2°"]
        D2 --> D3["Matriz aislada: 24,6 ± 0,9°; seta aislada: 30,0 ± 0,27°"]
    end
    Attach --> Detach
```

## 7. Autolimpieza en seco y aplicaciones biomiméticas (Pinzas espaciales de NASA JPL)


### 7.1 Autolimpieza por contacto en seco (Hansen & Autumn, 2005)

Hansen y Autumn contaminaron dedos de geckos vivos y conjuntos aislados de setas con microesferas de sílice-alúmina de radio medio $2{,}5\,\mu\text{m}$ y midieron la fuerza de cizallamiento durante contactos repetidos con vidrio limpio. Tras ocho pasos simulados, los dedos vivos recuperaron en promedio el $35{,}65\%$ de la fuerza perdida por contaminación (DE $34{,}09\%$), suficiente para que un dedo sostuviera el peso corporal del animal. Los conjuntos aislados de setas recuperaron en promedio el $51{,}00\%$ de la fuerza perdida tras cuatro contactos simulados (DE $23{,}64\%$).

Los autores compararon las energías de interacción de una partícula esférica con una pared y con las espátulas. En su modelo, para una partícula de radio $R_p=2{,}5\,\mu\text{m}$ y espátulas de radio de curvatura $R_s=0{,}1\,\mu\text{m}$, harían falta más de 26 contactos simultáneos con espátulas para que separar la partícula de ellas fuese más difícil que separarla de la pared, suponiendo constantes de Hamaker y separaciones similares. Si las constantes difieren hasta en un factor de dos, el umbral baja a 13 contactos. La separación no se midió y, según los autores, relativamente pocas espátulas contactan una misma partícula. Por tanto, la transferencia a un sustrato limpio es una explicación basada en un modelo. En su estimación para una partícula de $2{,}5\,\mu\text{m}$ en la lamela más distal y una frecuencia de paso de 30 Hz, la fuerza de inercia que actúa sobre la partícula era más de dos órdenes de magnitud menor que la adhesión de una sola espátula. Por ello, el movimiento del pie por sí solo no explica el mecanismo básico de limpieza. Movimientos de los dedos como la hiperextensión aún podrían ayudar a deslizar o hacer rodar las partículas; las interacciones entre partícula y sustrato explican el proceso subyacente.

### 7.2 Adhesivos inspirados en el gecko y pinzas espaciales

1. <strong>Micropilares fabricados por microtecnología (Geim et al., 2003)</strong>: Andre Geim y sus colegas fabricaron micropilares de poliimida y mostraron una pequeña figura de Spider-Man adherida al vidrio.

2. <strong>Escalada humana de paredes de vidrio (Hawkes et al., 2015)</strong>: Investigadores de Stanford combinaron parches adhesivos inspirados en el gecko con un mecanismo de reparto de carga; una persona de 70 kg escaló vidrio vertical con $140\,\text{cm}^2$ de adhesivo por mano ([estudio](https://doi.org/10.1098/rsif.2014.0675)). Por separado, JPL indica que en una prueba en avión de gravedad cero se soltaron objetivos flotantes con «fuerza casi nula»; es la descripción de la agencia, no una afirmación de que la fuerza medida fuera exactamente cero ([proyecto de JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)). En otra demostración, DARPA Z-Man, una persona de unos 99 kg subió y bajó una pared de vidrio de unos 7,6 m y llevó una carga adicional de unos 23 kg en una prueba ([informe de DARPA](https://www.darpa.mil/news/2014/z-man-program-demonstration)).

3. <strong>Conjuntos de nanotubos de carbono (Qu et al., 2008)</strong>: Los nanotubos alineados verticalmente, con extremos superiores curvados y enredados, generaron una adhesión por cizallamiento cercana a $100\,\text{N/cm}^2$ y una adhesión normal mucho menor, que facilita el desprendimiento. El resumen del artículo indica que el valor de cizallamiento es casi diez veces el de una pata de gecko ([estudio](https://doi.org/10.1126/science.1159503)).

4. <strong>Pinzas NASA JPL y Astrobee en la ISS</strong>: JPL informa de pruebas en más de 30 tipos de superficies de naves espaciales y en una cámara termovacío a $-60\,^{\circ}\text{C}$, pero no indica un porcentaje de rendimiento conservado ([informe de JPL de 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)). En 2021, NASA informó de una prueba distinta del adhesivo con Astrobee a bordo de la ISS ([informe de NASA](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

---

## 8. Conclusión: adhesión del gecko a varias escalas

La adhesión del gecko combina fuerzas intermoleculares, estructuras jerárquicas, mecánica del contacto y movimientos durante la marcha. Los experimentos en seco respaldan una contribución importante de las interacciones de van der Waals, pero no demuestran que la rugosidad, la humedad u otros factores ambientales sean irrelevantes en todas las condiciones.

Con parámetros supuestos, el modelo de Hamaker esfera-plano da una estimación ilustrativa de unos 13,6 nN para una espátula. Huber et al. midieron por AFM unos 10 nN en una espátula individual: concuerdan en orden de magnitud, sin demostrar que el modelo reproduzca el contacto real. El módulo efectivo medido de un conjunto de setas depende de la dirección de carga; los 100 kPa de Dahlquist son una pauta empírica para adhesivos sensibles a la presión, no una garantía universal. En un modelo JKR idealizado de área total fija, dividir el contacto en N contactos menores da una fuerza proporcional a √N, pero no prueba que todas las espátulas reales carguen a la vez ni determina la carga máxima del animal. Los experimentos observaron adhesión por fricción dependiente del cizallamiento, hiperextensión durante la liberación y autolimpieza por contacto en condiciones concretas. La ecuación de Kendall es un modelo general, no una ley medida de la fuerza o el tiempo de desprendimiento del gecko.


Estos resultados también muestran que la adhesión del gecko no puede explicarse únicamente mediante una ecuación o una propiedad del material.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.

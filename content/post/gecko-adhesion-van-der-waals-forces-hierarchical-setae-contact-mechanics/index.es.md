---
title: "Por qué los geckos pueden caminar boca abajo en techos de cristal: fuerzas de van der Waals, setas jerárquicas y mecánica de contacto"
description: "Análisis físico exhaustivo de la adhesión biológica seca en el gecko tokay (Gekko gecko): desde Aristóteles y la refutación experimental de las siete hipótesis clásicas por Kellar Autumn hasta las fuerzas cuánticas de dispersión de Fritz London, la teoría de Hamaker-Lifshitz, la jerarquía seta-espátula, la división de contacto JKR y la ecuación de pelado de Kendall."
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

En el libro IX, capítulo 9 de *Historia animalium*, Aristóteles (384–322 a. C.) describe a un pájaro carpintero que sube y baja por un árbol, incluso con la cabeza hacia abajo, y lo compara con el «lagarto gecko». El sujeto es el pájaro carpintero; no es una descripción directa de un gecko corriendo cabeza abajo. Aquí se cita como comparación antigua ([traducción inglesa, libro IX, capítulo 9](https://penelope.uchicago.edu/aristotle/histanimals9.html)).

El geco tokay (*Gekko gecko*) es de gran tamaño, aunque este varía según el sexo y el individuo. Un estudio de escalada vertical de otra especie, *Hemidactylus garnotii*, registró una velocidad máxima de $0,77\,	ext{m/s}$ y una frecuencia de paso de $15\,	ext{Hz}$. Otro estudio informa de intervalos típicos entre pasos de unos $20\,	ext{ms}$. La velocidad y la marcha varían según la especie y las condiciones; estos valores no son universales ([escalada vertical](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adhesión y desprendimiento de los dedos](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Las almohadillas de los geckos se adhieren en seco mediante setas de queratina, no con un pegamento líquido. La estimación, citada con frecuencia, de unos $130\,\text{kgf}$ supone que aproximadamente 6,5 millones de setas de un geco tokay se adhieren simultáneamente con su fuerza máxima. Es una extrapolación teórica, no una demostración de que un gecko pueda cargar ese peso; la fuerza real depende de cuántas setas entren en contacto y de su orientación ([Autumn y Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

¿Cómo pueden los geckos trepar por superficies verticales y alternar rápidamente entre adherirse y despegarse? A continuación se examinan las fuerzas de van der Waals, la mecánica del contacto y el movimiento de los dedos, distinguiendo las estimaciones teóricas de fuerza del rendimiento observado.

## 2. Evaluar las hipótesis de adhesión a la luz de los experimentos

Para explicar la adhesión de los geckos se han propuesto la succión, las secreciones, la fricción simple, el enganche mecánico, la electrostática y las fuerzas capilares. Los estudios de 2000 y 2002 pusieron a prueba predicciones concretas; no demostraron que ninguna otra fuerza contribuya bajo todas las superficies, humedades o movimientos.

En 2000, una seta orientada correctamente y precargada en dirección normal produjo una fuerza adhesiva máxima media de 194 ± 25 μN (n=28) después de deslizarse unos 5 μm. La fuerza también se midió sobre una superficie lisa del sensor, y los resultados son compatibles con la adhesión intermolecular. La fuerza calculada para todo el animal suponiendo que todas las setas se adhieren simultáneamente al máximo es una extrapolación, no una fuerza demostrada por un gecko. Esto no descarta toda posible contribución mecánica en otras superficies ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

En 2002 se compararon dedos de geckos tokay vivos y setas aisladas sobre sustratos muy polarizables. La tensión de cizallamiento fue de 0,213 ± 0,007 N/mm² en GaAs muy hidrófobo y de 0,218 ± 0,008 N/mm² en Si, sin diferencia significativa (P > 0,5). Esto contradice que los puentes capilares de agua sean necesarios y respalda la adhesión de van der Waals en las condiciones probadas. No excluye todos los efectos secundarios de la humedad ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Según estas pruebas, ni la succión ni la fricción por sí solas explican la adhesión observada, y las secreciones no están respaldadas como mecanismo principal. Tampoco se sostienen como explicaciones necesarias la atracción electrostática o los puentes capilares. La fricción puede actuar junto con la adhesión, y los experimentos no demuestran que el enganche mecánico en superficies rugosas o los efectos de la humedad sean siempre nulos. Sí respaldan una contribución importante de las interacciones de van der Waals a la adhesión seca en las condiciones estudiadas.

## 3. Arquitectura jerárquica de 7 niveles y el criterio de Dahlquist

Las fuerzas de van der Waals solo actúan a distancias de $D_0 \approx 0{,}3\text{–}0{,}4\,\text{nm}$. Para adaptarse a la rugosidad superficial desde milímetros hasta nanómetros, el gecko evolucionó una jerarquía de 7 niveles:

```mermaid
flowchart TD
    L1["Nivel 1: Gecko tokay (Gekko gecko)"] --> L2["Nivel 2: 4 patas y 20 dedos (Digits)<br/>Capaces de hiperextensión digital distal-proximal"]
    L2 --> L3["Nivel 3: Laminillas subdigitales (Scansors / Lamellae)<br/>15–20 laminillas por dedo | Área total A₀ ≈ 220 mm² (2,2 cm²)"]
    L3 --> L4["Nivel 4: Setas de β-queratina (Setae)<br/>Longitud L ≈ 100 μm, diámetro d ≈ 4,2 μm | Densidad ~ 14.000/mm² (~ 2–3 millones en total)"]
    L4 --> L5["Nivel 5: Ramificaciones jerárquicas (Branches)<br/>Bifurcaciones sucesivas en ramas de 1–2 μm"]
    L5 --> L6["Nivel 6: Nano-espátulas terminales (Spatulae)<br/>100–1.000 espátulas por seta (~ 1.000–2.000 millones en total) | Ancho ~ 200 nm, grosor ~ 5 nm"]
    L6 --> L7["Nivel 7: Cadenas de β-queratina y dipolos cuánticos<br/>Contacto íntimo a D₀ ≈ 0,35 nm mediante fuerzas de dispersión de London"]
```

### 3.1 De las laminillas a las setas y las espátulas

Las laminillas subdigitales se disponen en filas bajo cada dedo y ayudan a que la almohadilla siga ondulaciones de escala milimétrica. Sobre ellas crecen setas de β-queratina de unos $30$–$130\,\mu\text{m}$ de longitud y $4{,}2$–$5\,\mu\text{m}$ de diámetro. Se cita una densidad cercana a 14.000 setas/$\text{mm}^2$; el recuento de Autumn et al. (2000), de unas 500.000 por pata, da alrededor de $2\times10^6$ en las cuatro patas. El cálculo alternativo de área por densidad produce cerca de $3{,}08\times10^6$, por lo que estas cifras son estimaciones distintas.

Cada seta se ramifica en niveles sucesivos y termina en unas 100–1.000 espátulas. Se han descrito espátulas de aproximadamente $200\,\text{nm}$ de ancho y $5$–$10\,\text{nm}$ de grosor; al extrapolar el recuento por pata se obtiene un orden de $2\times10^8$ a $2\times10^9$ espátulas para el animal. La jerarquía aproxima los terminales a la superficie, pero las cifras dependen del estudio y del método de recuento.

### 3.2 Módulo efectivo y criterio de Dahlquist: modelo y mediciones

El criterio de Dahlquist es una pauta empírica para adhesivos sensibles a la presión: un módulo de Young de unos 100 kPa o menos a temperatura ambiente y 1 Hz se asocia con la pegajosidad. No es una ley universal ni una prueba directa de la adhesión del gecko.

Un modelo simplificado trata una seta cilíndrica inclinada como una viga en voladizo y el conjunto como una capa continua:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Con E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm y α₀=45°, se obtienen unos 179 kPa. Es una estimación idealizada, no una medición. Autumn et al. (2006) midieron conjuntos aislados: 83 ± 4,0 kPa en compresión vertical, 86 ± 4,4 kPa a +45° en la dirección natural de arrastre y 110 ± 4,7 kPa a −45° en sentido opuesto. Los conjuntos se comportan como sólidos elásticos con rigidez direccional, no como adhesivos viscoelásticos. No se demuestra que cumplan el criterio en todas las direcciones ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Presupuesto de fuerzas: de una espátula y una seta a los límites teóricos del animal

Huber et al. (2005) midieron mediante microscopía de fuerza atómica una fuerza de desprendimiento de aproximadamente $10\,\text{nN}$ para una espátula individual. En el estudio de 2000 de *Nature*, Autumn et al. usaron un sensor MEMS de cantiléver piezorresistivo de dos ejes para medir una seta aislada de gecko tokay:

- En condiciones de contacto habituales, la fuerza adhesiva de desprendimiento de una seta se estima en $40\,\mu\text{N}$; una seta puede portar entre 100 y 1.000 espátulas.
- En el ensayo de fuerza, la seta recibió una precarga normal máxima de aproximadamente $15\,\mu\text{N}$ y luego se arrastró unos $5\,\mu\text{m}$ en paralelo al sustrato. La fuerza máxima de cizallamiento medida fue $194\pm25\,\mu\text{N}$, aproximadamente $200\,\mu\text{N}$. Este máximo corresponde a esas condiciones de carga y arrastre.

Las extrapolaciones al animal completo son límites superiores hipotéticos, no cargas de transporte medidas. Con $2\times10^6$ setas y $40\,\mu\text{N}$ por seta, la multiplicación da $80\,\text{N}$ (unos $8{,}2\,\text{kgf}$). Si se usa el máximo de cizallamiento de unos $200\,\mu\text{N}$, el resultado depende del recuento: $2\times10^6$ setas dan $400\,\text{N}$ (unos $41\,\text{kgf}$); el cálculo aproximado de $220\,\text{mm}^2\times14.000$ setas/$\text{mm}^2$ da $3{,}08\times10^6$ setas y $616\,\text{N}$ (unos $63\,\text{kgf}$). Autumn y Peattie (2002) citaron por separado una estimación de $6{,}5\times10^6$ setas, que correspondería a $1.300\,\text{N}$ (unos $133\,\text{kgf}$). Los tres cálculos suponen que todas las setas hacen contacto simultáneo con orientación ideal.

Como referencia experimental in vivo, Irschick et al. (1996) midieron una fuerza media de sujeción de $20{,}04\pm1{,}33\,\text{N}$ en *Gekko gecko* sobre una superficie casi vertical. El protocolo apoyó las dos patas delanteras en la plataforma de fuerza y tiró del animal hacia abajo; no es una medición con las cuatro patas. La masa media de los tokay de la muestra fue $43{,}4\pm1{,}48\,\text{g}$. Este resultado debe distinguirse de los límites teóricos anteriores y no demuestra que el animal pueda transportar esas cargas calculadas.

## 4. Fuerzas de van der Waals: de las moléculas al contacto macroscópico

La adhesión seca entre una espátula de gecko y una superficie de vidrio o semiconductor puede incluir interacciones de van der Waals entre moléculas. Hay que distinguir la interacción entre pares moleculares de la geometría de las superficies reales; las ecuaciones siguientes son modelos idealizados.

### 4.1 Tres contribuciones a la interacción de van der Waals

Para moléculas neutras separadas por $r$, el potencial de van der Waals reúne las contribuciones de Keesom (orientación de dipolos permanentes), Debye (inducción) y London (dispersión):
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
La contribución de Keesom depende de la orientación térmica de dipolos permanentes; la de Debye, de dipolos inducidos. La dispersión de London también actúa entre moléculas apolares por dipolos instantáneos correlacionados, por lo que es relevante para la β-queratina apolar.

### 4.2 Origen cuántico de la dispersión de London

En el modelo simplificado de London, las nubes electrónicas se representan como osciladores armónicos acoplados, con frecuencias $\omega_i$ y polarizabilidades $\alpha_i$. El dipolo medio del estado fundamental es cero, pero sus fluctuaciones cuánticas no desaparecen. La teoría de perturbaciones de segundo orden da el potencial atractivo:
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 Aproximación de Hamaker y modelo esfera-plano

En 1937, Hamaker integró el potencial molecular por pares sobre dos cuerpos macroscópicos. Para una punta esférica de radio $R$ a distancia $D_0\ll R$ de un plano se obtiene:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Con $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ y $D_0=0{,}35\,\mathrm{nm}$, el modelo estima unos $13{,}6\,\mathrm{nN}$. Huber et al. midieron cerca de $10\,\mathrm{nN}$ para una espátula individual. Coinciden en orden de magnitud, pero el cálculo depende de parámetros supuestos y de una geometría idealizada; no es una medición directa ni una predicción universal ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

### 4.4 Teoría de Lifshitz y superficies reales

La suma por pares de Hamaker solo aproxima los efectos electromagnéticos de muchos cuerpos en materiales densos. La teoría de Casimir-Lifshitz describe la interacción entre los materiales 1 y 2 a través del medio 3 mediante su respuesta dieléctrica. Una aproximación óptica habitual es:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
$\varepsilon_i$ y $n_i$ representan la respuesta dieléctrica y el índice de refracción de cada material; esta aproximación simplifica su dependencia con la frecuencia. En un experimento en seco, los dedos del gecko mostraron una adhesión de cizalla similar sobre GaAs polarizable y SiO$_2$ hidrófilo. Se ha observado una adhesión menor sobre PTFE seco, pero el índice de refracción por sí solo no demuestra la causa. En PTFE húmedo se ha observado otro comportamiento, así que no cabe generalizar a todas las superficies y humedades.

---

## 5. El principio de división del contacto («Contact Splitting») mediante la mecánica JKR

### 5.1 Derivación de la fuerza de desprendimiento JKR (Johnson, Kendall y Roberts, 1971)

En la mecánica de contacto de Hertz, la adhesión superficial se omite: una esfera elástica de radio $R$ sometida a una carga compresiva $P$ forma un contacto de radio $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$, pero no puede sostener una carga de tracción. En 1971, Johnson, Kendall y Roberts incorporaron el trabajo termodinámico de adhesión $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ a la teoría del contacto elástico. El módulo efectivo es $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

La energía total combina la deformación elástica, el potencial de la carga aplicada y la energía superficial ganada al formar un área de contacto $\pi a^2$: $U_S=-\pi a^2 W_{\text{ad}}$. Al minimizar la energía total respecto al radio de contacto se obtiene la ecuación de equilibrio JKR:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Incluso con carga aplicada nula ($P=0$), la energía superficial produce un contacto finito, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Al aumentar la carga de tracción ($P<0$), la solución se vuelve inestable cuando el discriminante de la raíz llega a cero:

$$6\pi W_{\text{ad}} R P_{\text{crit}} + (3\pi W_{\text{ad}} R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Por tanto, la fuerza máxima de desprendimiento de un contacto hemisférico es $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. En el límite DMT, aplicable a contactos más rígidos y de menor radio, el coeficiente cambia a $2\pi W_{\text{ad}}R$. JKR y DMT predicen dependencia lineal con el radio, pero en el régimen intermedio de Maugis–Dugdale el coeficiente cambia; la misma regla de escalado no debe extenderse sin comprobar que los contactos permanecen en el mismo régimen.

### 5.2 Derivación de la amplificación $\sqrt{N}$ por división del contacto

Considérese primero una almohadilla hemisférica de radio aparente $R_0$ y área proyectada $A_0=\pi R_0^2$. Su fuerza JKR de desprendimiento es $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Si la misma área se divide en $N$ subcontactos hemisféricos semejantes de radio $r_N$, conservando la fracción de ocupación del área, entonces:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

La fuerza de cada subcontacto se reduce a $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Si los $N$ subcontactos actúan en paralelo y comparten la carga, la fuerza total ideal es:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Así, el modelo ideal predice que dividir el contacto en $10^9$ elementos multiplica la fuerza por $\sqrt{10^9}\approx31.623$. Una interpretación geométrica es que el perímetro total de los contactos crece como $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Esta deducción depende de conservar área aparente y condiciones superficiales comparables; no garantiza que todos los contactos reales soporten carga a la vez ni que la ampliación se mantenga al cruzar de un régimen de contacto a otro.

### 5.3 Escalado alométrico en estructuras adhesivas comparadas

Bajo escalado geométrico isométrico, la masa corporal $m$ crece como el cubo de una longitud característica $L$ ($m\propto L^3$), mientras que el área de la almohadilla crece como $A_0\propto L^2\propto m^{2/3}$. Para que la fuerza JKR ideal ($F_{\text{total}}\propto\sqrt{N}R_0$) siga el peso, se requiere $N\propto m^{4/3}$. Por tanto, la densidad areal de contactos terminales $\rho_A=N/A_0$ escala como:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb y Spolenak (2003) compararon la densidad de elementos terminales en sistemas adhesivos pilosos de varios grupos animales. El ajuste publicado fue $\log N_A=13.8+0.699\log m$ (con $m$ en kg, $N_A$ en $\text{m}^{-2}$ y $R=0.919$), próximo a la pendiente teórica $2/3$. El artículo no informa mediciones de 300 especies: es una tendencia de la muestra comparativa, no una ley universal. Los diámetros terminales informados para los animales estudiados abarcan $0.2$–$5.0\,\mu\text{m}$. El modelo relaciona la masa con la densidad bajo sus supuestos; no demuestra por sí solo una trayectoria evolutiva concreta.

### 5.4 Insensibilidad a los defectos y adaptación a superficies rugosas fractales

La subdivisión del contacto a escalas nanométricas introduce consideraciones de mecánica de fractura además de la regla idealizada de $\sqrt{N}$.

1. **Parámetro de Tabor y transición JKR–DMT.** El parámetro adimensional de Tabor ayuda a distinguir los regímenes de contacto adhesivo:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   Para $\mu_T \gg 5$ se aproxima el límite JKR, con $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; para $\mu_T \ll 0.1$ se aproxima el límite DMT, con $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. En el régimen intermedio de Maugis–Dugdale, el coeficiente depende del parámetro de transición, que también depende del tamaño del contacto. Por tanto, no se debe extender un mismo coeficiente ni una regla universal de $\sqrt{N}$ a contactos que cruzan de un régimen a otro.

2. **Sensibilidad a la forma del contacto y radio crítico (Gao y Yao, 2004).** Los defectos y grietas pueden concentrar tensiones y reducir la resistencia adhesiva respecto a la resistencia teórica $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0$. En el modelo de fibras cilíndricas de Gao y Yao, la relación para el radio crítico es:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   Con los valores ilustrativos $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ y $\sigma_{\text{th}} \approx 30\,\text{MPa}$:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   Este radio crítico depende del modelo y de sus parámetros. No es el ancho de una espátula: el ancho reportado de 100–200 nm es una magnitud distinta. El resultado tampoco demuestra que no se formen grietas en todas las espátulas reales ni que la evolución haya ajustado su anchura a ese radio.

3. **Rugosidad fractal y estructura jerárquica.** Parte de las superficies autoafines se aproxima mediante un espectro de potencia $C(q)\propto q^{-2(1+H)}$; el exponente $H$ depende del material y del intervalo de escalas medido. El modelo teórico de fibras jerárquicas de Yao y Gao (2006) predice mayor tolerancia a defectos a varias escalas bajo sus supuestos. La rotura de las propias fibras limita esa tolerancia, de modo que el modelo no garantiza que una grieta nunca se propague ni que el sistema adhesivo real no pueda fallar.

---

## 6. Adhesión direccional y liberación de la almohadilla digital

La ecuación de Kendall (1975) describe el pelado de una película elástica genérica desde un sustrato rígido e incluye su estiramiento:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

En esta ecuación, $R(\dot{c})$ representa la energía de fractura interfacial por unidad de área a la velocidad de grieta $\dot{c}$; no es el trabajo termodinámico de adhesión y puede depender de esa velocidad.


Es un modelo general de película, no un modelo validado por sí solo para el desprendimiento de los dedos del gecko.

Autumn et al. (2006) midieron arrays de setas aisladas y dedos de geckos vivos. El ángulo medio de desprendimiento fue $25.5\pm0.2^\circ$ en un dedo vivo ($N=181$), $24.6\pm0.9^\circ$ en arrays aislados y $30.0\pm0.27^\circ$ en setas aisladas. La adhesión aumentó con la fuerza de cizallamiento y el ángulo se mantuvo casi constante en el intervalo de fuerzas probado. Por ello, los autores rechazaron el modelo macroscópico de pelado de cinta para los dedos y propusieron la adhesión por fricción. La hiperextensión digital se observa durante la liberación, pero no demuestra que la ecuación de Kendall prediga la fuerza o el tiempo de desprendimiento del gecko.

## 7. Autolimpieza en seco y aplicaciones biomiméticas (Pinzas espaciales de NASA JPL)

1. <strong>Autolimpieza por contacto (Hansen & Autumn, 2005)</strong>: El estudio usó microesferas de sílice-alúmina con radio medio de $2{,}5\,\mu\text{m}$. Tras ocho contactos simulados, los dedos vivos recuperaron en promedio el $35{,}65\%$ de la fuerza perdida por contaminación (DE $34{,}09\%$), suficiente para sostener el peso del animal con un dedo. Los arrays de setas aislados recuperaron el $51{,}00\%$ de la fuerza perdida tras cuatro contactos. La explicación energética del traslado a una superficie limpia depende de supuestos sobre las constantes de Hamaker y las separaciones; estas últimas no se midieron.
2. <strong>Pinzas de NASA JPL inspiradas en el gecko y pruebas con Astrobee en la ISS</strong>: El proyecto de JPL describe pruebas en más de 30 tipos de superficies de naves espaciales y en una cámara de vacío fría. Un informe de JPL de 2014 especifica −60 °C para una prueba en cámara termovacío, pero no indica un porcentaje de rendimiento conservado. En 2021, NASA informó de una prueba distinta del adhesivo con Astrobee a bordo de la ISS ([proyecto de JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/); [informe de JPL de 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/); [informe de NASA sobre Astrobee](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

## 8. Conclusión: adhesión del gecko a varias escalas

La adhesión del gecko combina fuerzas intermoleculares, estructuras jerárquicas, mecánica del contacto y movimientos durante la marcha. Los experimentos en seco respaldan una contribución importante de las interacciones de van der Waals, pero no demuestran que la rugosidad, la humedad u otros factores ambientales sean irrelevantes en todas las condiciones.

Con parámetros supuestos, el modelo de Hamaker esfera-plano da una estimación ilustrativa de unos 13,6 nN para una espátula. Huber et al. midieron por AFM unos 10 nN en una espátula individual: concuerdan en orden de magnitud, sin demostrar que el modelo reproduzca el contacto real. El módulo efectivo medido de una matriz de setas depende de la dirección de carga; los 100 kPa de Dahlquist son una pauta empírica para adhesivos sensibles a la presión, no una garantía universal. En un modelo JKR idealizado de área total fija, dividir el contacto en N contactos menores da una fuerza proporcional a √N, pero no prueba que todas las espátulas reales carguen a la vez ni determina la carga máxima del animal. Los experimentos observaron adhesión por fricción dependiente del cizallamiento, hiperextensión durante la liberación y autolimpieza por contacto en condiciones concretas. La ecuación de Kendall es un modelo general, no una ley medida de la fuerza o el tiempo de desprendimiento del gecko.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313.
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256.
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606.
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Irschick, D. J., Austin, C. C., Petren, K., Fisher, R. N., Losos, J. B., & Ellers, O. (1996). "A comparative analysis of clinging ability among pad-bearing lizards." *Biological Journal of the Linnean Society*, 59(1), 21–35. https://doi.org/10.1111/j.1095-8312.1996.tb01451.x.
22. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
23. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
24. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
25. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.

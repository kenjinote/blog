---
title: "¿Cómo mantienen los seres vivos ritmos cercanos a 24 horas? Relojes biológicos y oscilaciones moleculares"
description: "Introducción a la historia del reloj circadiano, el TTFL, los osciladores matemáticos, KaiABC, la compensación de temperatura y las señales de luz."
slug: "circadian-rhythms-molecular-clock-ttfl-kaiabc-cyanobacteria-temperature-compensation"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciencia"
tags:
  - "Cronobiología"
  - "Biología molecular"
  - "Biología de sistemas"
  - "Dinámica no lineal"
  - "Biología"
math: true
draft: false
---

¿Pierden los seres vivos la noción del día y la noche si permanecen en oscuridad constante? Muchas plantas, animales y microorganismos estudiados conservan ritmos internos cercanos a 24 horas cuando se eliminan las señales diarias habituales. Estos ritmos se llaman circadianos. Esto no significa que todas las funciones de todas las especies sigan el mismo reloj ni que los ritmos sean inmunes al ambiente.

La cronobiología plantea preguntas fundamentales: ¿cómo surge un ritmo cuyo período es mucho más largo que las reacciones químicas individuales? ¿Cómo se mantiene estable? ¿Por qué el período de algunos relojes cambia menos con la temperatura que la velocidad de una reacción aislada? Aquí repasamos modelos y ejemplos, diferenciando los resultados experimentales de las explicaciones teóricas.

---

## 1. De la mimosa en la oscuridad a las mutaciones de la mosca de la fruta

### 1.1 El experimento de de Mairan y el período de curso libre $\tau$

En 1729, el astrónomo francés Jean-Jacques d'Ortous de Mairan colocó una mimosa (*Mimosa pudica*) en la oscuridad y observó que sus hojas seguían un patrón de movimiento diario. La observación respaldó la idea de que el movimiento de las hojas no era solo una respuesta inmediata a la luz solar, aunque por sí sola no explicaba el mecanismo molecular de un reloj.

Más tarde, entre otros investigadores, Augustin Pyramus de Candolle midió el ciclo de las hojas bajo condiciones constantes y observó que podía diferir de 24 horas. El período que mantiene un reloj interno sin señales temporales externas regulares se denomina período de curso libre y se representa con $\tau$. Varía según la especie, el individuo y las condiciones experimentales; valores como 23,5 o 24,2 horas son aproximaciones, no constantes universales.

La luz, la temperatura y también los horarios de alimentación pueden actuar como sincronizadores (*Zeitgeber*) que ajustan el reloj interno al entorno. La persistencia de un ritmo en condiciones constantes respalda la existencia de un oscilador endógeno. Franz Halberg acuñó el término «circadiano», formado a partir de las palabras latinas *circa* y *dies* («aproximadamente un día»).

### 1.2 Mutaciones del gen `period` en *Drosophila*

En 1971, Ronald Konopka y Seymour Benzer describieron mutaciones del gen `period` en la mosca de la fruta (*Drosophila melanogaster*) que alteraban los ritmos diarios: una eliminaba el ritmo observable, otra acortaba el período y una tercera lo alargaba. Los resultados mostraron que un gen puede influir en el horario de una conducta diaria, pero no que el reloj esté formado por un solo gen.

El gen se clonó en la década de 1980; después se identificaron otras moléculas que participan en los relojes biológicos. Jeffrey Hall, Michael Rosbash y Michael Young recibieron el Premio Nobel de Fisiología o Medicina de 2017 por sus descubrimientos sobre los mecanismos moleculares del reloj circadiano, no por haber resuelto todos sus detalles actuales.

---

## 2. Bucle de retroalimentación de transcripción y traducción (TTFL)

### 2.1 Bucle central: CLOCK:BMAL1 y PER:CRY

En las células de mamíferos, CLOCK y BMAL1 forman un factor de transcripción que activa genes como `Per` y `Cry` al unirse a regiones reguladoras del ADN, entre ellas las cajas E. Tras la traducción, las proteínas PER y CRY se acumulan, interactúan con otras proteínas y contribuyen a inhibir la actividad de CLOCK:BMAL1. Los retrasos de transcripción, traducción, modificación química, transporte y degradación separan temporalmente la activación de la inhibición.

```mermaid
flowchart TD
 A["CLOCK:BMAL1 activa la transcripción"] --> B["ARNm de Per y Cry"] --> C["Traducción y acumulación de PER y CRY"] --> D["Modificación y transporte de proteínas"] --> E["Inhibición de CLOCK:BMAL1"] --> F["Degradación de proteínas y fin de la inhibición"] --> A
```

Quinasas como CK1δ/ε regulan la estabilidad y el momento de acción de PER; también interviene la degradación por el proteasoma. Los componentes concretos difieren entre tejidos y especies. El modelo de mamíferos no es un esquema único para todos los eucariotas.

### 2.2 Síndrome familiar de fase avanzada del sueño (FASPS)

En algunas familias con fase de sueño adelantada se han identificado variantes de genes del reloj, entre ellas variantes de `PER2` o `CK1δ`. Un cambio molecular puede modificar el horario de un ritmo, pero el efecto depende de la variante y del contexto genético y ambiental. No se debe generalizar el hallazgo de una familia a todas las personas.

### 2.3 Bucles auxiliares y fases de expresión génica

Las vías REV-ERB y ROR regulan la expresión de `Bmal1` a través de elementos RORE; factores como DBP y NFIL3 actúan sobre otros genes mediante elementos D-box. Estos bucles se coordinan con el núcleo TTFL. La proporción de genes con expresión rítmica depende del órgano, el método de medición y la definición de ritmo; no existe un porcentaje único aplicable a todos los tejidos.

---

## 3. Biología matemática de los osciladores genéticos

### 3.1 Por qué no basta un bucle negativo de dos variables

Un modelo sencillo con ARN mensajero $M$ y una proteína represora $P$ puede escribirse así:

$$\frac{dM}{dt} = f(P) - \gamma_M M \equiv F_1(M, P), \qquad \frac{dP}{dt} = k_s M - \gamma_P P \equiv F_2(M, P)$$

En un bucle de retroalimentación negativa, $f'(P)<0$. La divergencia del campo vectorial en el espacio de fases es:

$$\nabla \cdot \mathbf{F} = \frac{\partial F_1}{\partial M} + \frac{\partial F_2}{\partial P} = -\gamma_M - \gamma_P < 0$$

Bajo las hipótesis del criterio de Bendixson, no puede haber una órbita periódica cerrada dentro de una región adecuada y simplemente conexa de este modelo bidimensional si la divergencia es distinta de cero y mantiene el mismo signo. Para una trayectoria cerrada hipotética, el flujo a través de su frontera sería cero porque el campo es tangente a la trayectoria. Por el teorema de Green:

$$\iint_{\Omega} (\nabla \cdot \mathbf{F}) \, dM dP = \oint_{\Gamma} (\mathbf{F} \cdot \mathbf{n}) \, ds = 0$$

Esto contradice una divergencia negativa en toda la región. Es una conclusión sobre el modelo y sus supuestos, no una demostración de que toda oscilación biológica con dos variables sea imposible.

En el punto de equilibrio, la matriz jacobiana es:

$$J = \begin{pmatrix} -\gamma_M & f'(P^*) \\ k_s & -\gamma_P \end{pmatrix}$$

Su traza y determinante son:

$$\operatorname{Tr}(J) = -(\gamma_M + \gamma_P) < 0, \qquad \det(J) = \gamma_M \gamma_P - k_s f'(P^*) > 0$$

Esto indica estabilidad local del equilibrio en el modelo linealizado. En modelos más detallados, la generación de oscilaciones depende de la estructura de la red y de sus parámetros, no solo del coeficiente de Hill.

### 3.2 Oscilador de Goodwin y modelo de Goldbeter

Los estados intermedios y los retrasos debidos a modificaciones, transporte y degradación permiten una dinámica más rica que la de un sistema de dos variables. Brian Goodwin propuso un modelo temprano de oscilador genético; Albert Goldbeter desarrolló modelos del reloj circadiano con ARN mensajero y proteínas en el citoplasma y el núcleo. Un sistema simplificado es:

$$\frac{dM}{dt} = \frac{v_s K_I^n}{K_I^n + P_N^n} - v_m \frac{M}{K_m + M}, \qquad \frac{dP_C}{dt} = k_s M - v_d \frac{P_C}{K_d + P_C} - k_1 P_C + k_2 P_N, \qquad \frac{dP_N}{dt} = k_1 P_C - k_2 P_N$$

$M$ representa el ARN mensajero, $P_C$ la proteína citoplasmática y $P_N$ la proteína nuclear. Los parámetros describen transcripción, traducción, degradación y transporte. Es un modelo simplificado, no una descripción completa del reloj de mamíferos.

### 3.3 Condiciones de oscilación y límites del modelo de Goodwin

En ciertas cadenas lineales simplificadas de tres etapas, una ganancia de retroalimentación suficiente y un retraso pueden desestabilizar el equilibrio. Para un caso simétrico, la ecuación característica puede escribirse:

$$(\lambda + k)^3 + g = 0$$

La condición de fase en el umbral de Hopf para este ejemplo es:

$$\cos\left(\frac{\pi}{3}\right) = \frac{1}{2} \implies \frac{g}{k^3} \ge \sec^3\left(\frac{\pi}{3}\right) = 2^3 = 8$$

Una condición como $n>8$ corresponde a una versión concreta del modelo de Goodwin, con supuestos sobre degradación lineal y retraso. No es una ley general de los relojes biológicos. La saturación enzimática, bucles adicionales, inhibición mutua y secuestro estequiométrico pueden cambiar las condiciones. En un modelo de unión entre un activador y un inhibidor, la concentración libre del activador puede aproximarse así:

$$A_{\text{free}} = \frac{1}{2}\left[ (A_T - I_T - K_d) + \sqrt{(A_T - I_T - K_d)^2 + 4 A_T K_d} \right]$$

Una unión fuerte cerca del punto de equivalencia estequiométrica puede producir una respuesta pronunciada, pero no implica que ese mecanismo explique por sí solo todos los relojes circadianos.

---

## 4. Oscilador KaiABC de las cianobacterias

### 4.1 Descubrimiento de los genes `kaiABC`

Los genes `kaiA`, `kaiB` y `kaiC` participan en la regulación circadiana de algunas cianobacterias, como *Synechococcus elongatus*. Estas proteínas actúan en una red celular que interactúa con la expresión génica y con las salidas del reloj.

### 4.2 Reconstitución de la oscilación in vitro

En 2005, Nakajima y colaboradores reconstituyeron in vitro una oscilación de la fosforilación de KaiC al mezclar KaiA, KaiB y KaiC purificadas con ATP y los demás componentes de reacción necesarios. Para reconstituir esa oscilación bioquímica en el tubo no se necesitó ADN ni ARNm; las salidas del reloj dentro de la célula incluyen, sin embargo, otros procesos.

### 4.3 Ciclo de fosforilación y sincronización

El patrón de fosforilación de KaiC cambia durante el ciclo. Sus interacciones con KaiA y KaiB influyen en las transiciones entre fosforilación y desfosforilación; las interacciones entre moléculas contribuyen a sincronizar el ciclo. Los detalles estructurales y las velocidades dependen de las condiciones experimentales, por lo que no conviene describir KaiC sin matices como la ATPasa más lenta de la naturaleza ni asignarle una tasa única de consumo de ATP para todas las condiciones.

```mermaid
flowchart LR
 U["KaiC sin fosforilar"] --> T["Fosforilación en Thr"] --> ST["Fosforilación en Thr y Ser"] --> S["Desfosforilación en Thr"] --> U
 A["KaiA"] -->|"favorece la fosforilación en fases del ciclo"| U
 B["KaiB"] -->|"contribuye a regular el complejo nocturno"| ST
```

---

## 5. Compensación de temperatura y $Q_{10}$

### 5.1 La paradoja de Arrhenius

Muchas reacciones químicas se aceleran al aumentar la temperatura. La ecuación de Arrhenius describe la dependencia de la constante cinética $k$ respecto de la temperatura absoluta $T$:

$$k(T) = A \exp\left(-\frac{E_a}{R T}\right)$$

El coeficiente térmico para un aumento de diez grados se define aproximadamente así:

$$Q_{10} = \frac{k(T + 10)}{k(T)} = \exp\left(\frac{10 E_a}{R T (T + 10)}\right)$$

Para una reacción aislada, valores ilustrativos de energía de activación y temperatura pueden dar un coeficiente cercano a 2 o 3. El valor depende de la reacción y del intervalo térmico; no hay uno que se aplique a todos los procesos.

$$Q_{10} \approx \exp\left(\frac{10 \times 60,000}{8.314 \times 300 \times 310}\right) \approx e^{0.78} \approx 2.2 \quad (\text{a menudo } Q_{10} \approx 2.0\text{–}3.0)$$

La compensación de temperatura significa que, dentro de cierto intervalo fisiológico, el período de algunos relojes circadianos cambia menos que la velocidad de una reacción aislada. $Q_{10}$ no es exactamente 1,0 en todas las especies ni a todas las temperaturas.

$$Q_{10}^{(\tau)} = \frac{\tau(T)}{\tau(T + 10^\circ\text{C})} \approx 0.95 \text{–} 1.05 \quad (\text{cerca de } 1.0)$$

### 5.2 Hipótesis del equilibrio antagónico

Peter Ruoff propuso que procesos con efectos opuestos sobre el período pueden compensar sus efectos térmicos. Si $C_i^\tau$ es el coeficiente de control de período de una reacción:

$$\frac{d \ln \tau}{d T} = \sum_{i=1}^{N} \left(\frac{\partial \ln \tau}{\partial \ln k_i}\right) \frac{d \ln k_i}{d T} = \frac{1}{R T^2} \sum_{i=1}^{N} C_i^{\tau} E_{a,i}$$

El coeficiente de control se define como:

$$C_i^{\tau} \equiv \frac{\partial \ln \tau}{\partial \ln k_i} = \frac{k_i}{\tau} \frac{\partial \tau}{\partial k_i}$$

En el modelo considerado se cumple:

$$\sum_{i=1}^{N} C_i^{\tau} = -1$$

Las contribuciones que aceleran o ralentizan el ciclo pueden compensarse aproximadamente:

$$\sum_{i=1}^{N} C_i^{\tau} E_{a,i} = \sum_{i \in \text{procesos que acortan el período}} |C_i^{\tau}| (-E_{a,i}) + \sum_{j \in \text{procesos que alargan el período}} C_j^{\tau} E_{a,j} \approx 0$$

Es una explicación a nivel de red, no una explicación única demostrada para todos los relojes.

### 5.3 Mecanismos en proteínas y enzimas

Los estudios de KaiC muestran que su actividad ATPasa se relaciona con el cronometraje del reloj cianobacteriano y que puede presentar compensación térmica bajo ciertas condiciones experimentales. En células de mamíferos se ha estudiado la fosforilación de PER2 dependiente de CK1δ/ε como posible contribución a la determinación del período y a la compensación de temperatura. Los mecanismos varían por especie y condiciones; el tema sigue en investigación.

---

## 6. Luz, núcleo supraquiasmático y cronomedicina

### 6.1 Luz y curva de respuesta de fase

Las células retinianas sensibles a la luz, incluidas las células ganglionares intrínsecamente fotosensibles que contienen melanopsina, envían información al núcleo supraquiasmático (SCN) por el tracto retinohipotalámico. La luz puede cambiar la fase del reloj interno. La dirección y la magnitud del cambio dependen, entre otros factores, del momento, la intensidad y el espectro de la exposición; estos efectos se resumen mediante una curva de respuesta de fase (PRC).

### 6.2 Sincronización del SCN y desfase horario

El SCN contiene una red de neuronas rítmicas. Señales locales, como VIP y AVP, contribuyen a coordinarlas; los relojes periféricos también responden a señales como el horario de alimentación. El desfase horario aparece cuando los relojes internos no se adaptan todos a la misma velocidad a una nueva zona horaria; no se reduce a una simple diferencia entre el SCN y el hígado o el intestino.

### 6.3 Cronomedicina: evidencia sobre el horario de los tratamientos

La cronomedicina estudia si el horario de administración puede modificar la eficacia o la toxicidad de un tratamiento. Los resultados clínicos varían según la enfermedad, el fármaco y el diseño del estudio. Por ejemplo, un estudio observacional de un solo centro halló una asociación entre el horario de algunas infusiones de inhibidores de puntos de control inmunitario y la supervivencia de pacientes con melanoma avanzado; no demuestra causalidad ni permite generalizar a todos los cánceres. Las decisiones sobre tratamientos deben seguir las indicaciones del equipo médico.

---

## 7. Conclusión: relojes moleculares en interacción con el entorno

Los relojes circadianos muestran cómo las redes de genes y proteínas pueden generar ritmos y sincronizarse con la luz y otras señales ambientales. TTFL y KaiABC ilustran arquitecturas distintas; la compensación de temperatura puede surgir de la interacción entre varios procesos. Los detalles dependen de la especie, el tejido y las condiciones, y los resultados de laboratorio deben distinguirse de la evidencia clínica.

## Referencias

- [Reconstitución in vitro de la fosforilación de KaiC, *Science* (2005)](https://pubmed.ncbi.nlm.nih.gov/15831759/)
- [Actividad ATPasa de KaiC y reloj cianobacteriano (2007)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2042214/)
- [Fosforilación dependiente de CK1ε/δ y período circadiano mamífero (2009)](https://sys-pharm.m.u-tokyo.ac.jp/pdf/Isojima_2009.pdf)
- [Estudio observacional sobre el horario de inmunoterapia en melanoma (2021)](https://pubmed.ncbi.nlm.nih.gov/34780711/)
- [Ensayo aleatorizado de quimioinmunoterapia en CPNM avanzado (2026)](https://pubmed.ncbi.nlm.nih.gov/41629425/)

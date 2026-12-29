---
title: "¿Calcular sin contar números?: historia, física y renacimiento de las computadoras analógicas"
description: "Desde el mecanismo de Anticitera, el predictor de mareas de Lord Kelvin y el analizador diferencial de Vannevar Bush hasta los integradores con amplificadores operacionales (Op-Amp), el método bootstrap de Kelvin, el límite de ruido térmico de Johnson-Nyquist y el renacimiento moderno de la computación analógica en memoria (memristores) y fotónica para la IA."
slug: "analog-computers-operational-amplifiers-differential-equations-continuous-computing"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informática y Ciencia"
tags:
  - "Analog Computing"
  - "Operational Amplifiers"
  - "Differential Equations"
  - "Computer Architecture"
  - "History of Computing"
math: true
draft: false
---

## 1. Introducción: ¿«Calcular» significa necesariamente contar dígitos?

Cuando hoy escuchamos la palabra «computadora», casi invariablemente imaginamos una <strong>computadora digital (Digital Computer)</strong>. En el paradigma digital, todo fenómeno continuo del universo físico —ondas sonoras, turbulencias de fluidos, órbitas planetarias o la inferencia de redes neuronales— debe primero discretizarse mediante muestreo y cuantificación en secuencias finitas de dígitos binarios ($0$ y $1$). Miles de millones de puertas lógicas conmutan al ritmo de un reloj global para aproximar las matemáticas continuas mediante miles de millones de pasos aritméticos elementales.

Sin embargo, desde la perspectiva de la física y la historia de la ciencia, reducir todo cálculo a contar dígitos discretos (del latín *digitus*, «dedo») es un desvío relativamente reciente. Las leyes fundamentales de la naturaleza —la mecánica de Newton, la electrodinámica de Maxwell, las ecuaciones de Navier-Stokes y la ecuación de Schrödinger— están formuladas de manera nativa en el lenguaje de las <strong>variables reales continuas gobernadas por ecuaciones diferenciales</strong>.

Mucho antes de que las computadoras digitales alcanzaran la hegemonía a mediados del siglo XX, los científicos e ingenieros desarrollaron una filosofía computacional radicalmente distinta: la <strong>computadora analógica (Analog Computer)</strong>.

Una computadora analógica no cuenta números. No posee direcciones de memoria, ni contador de programa, ni ciclos de reloj discretos, ni bucles iterativos de integración numérica (como los métodos de Euler o Runge-Kutta). En su lugar, resuelve un problema construyendo un <strong>sistema físico —compuesto por engranajes, integradores mecánicos de disco, amplificadores operacionales (Op-Amps), condensadores o interferómetros ópticos— cuyas ecuaciones físicas gobernantes son matemáticamente isomorfas a las ecuaciones diferenciales del problema estudiado</strong>. En el instante en que se cierra el interruptor, las leyes de Kirchhoff y la conservación de la carga obligan a los voltajes continuos de los nodos $V(t)$ y a las corrientes de rama $I(t)$ a evolucionar en tiempo real siguiendo la solución exacta de la ecuación diferencial, sin errores de truncamiento por discretización y sin el cuello de botella de von Neumann del movimiento de datos entre memoria y procesador.

En este artículo exploramos la historia y la física completas de la computación analógica: desde los integradores mecánicos de James Thomson, Lord Kelvin y Vannevar Bush hasta el amplificador operacional, el método de retroalimentación (Bootstrap) de Kelvin, los límites termodinámicos de ruido de Johnson-Nyquist y el espectacular <strong>renacimiento analógico del siglo XXI</strong> en la computación en memoria (memristores), la fotónica de silicio y los chips neuromórficos.

---

## 2. El linaje mecánico: cálculo infinitesimal con engranajes y discos

### 2.1 Del mecanismo de Anticitera a la regla de cálculo

La computadora analógica compleja más antigua conocida es el <strong>mecanismo de Anticitera</strong>, construido en la Grecia helenística hacia el siglo II a. C. Con más de treinta engranajes de bronce (incluido un mecanismo diferencial epicicloidal), calculaba las posiciones eclípticas continuas del Sol, la Luna y los planetas, así como los ciclos de eclipses de Saros. Hacia 1622, basándose en los logaritmos de John Napier, William Oughtred inventó la <strong>regla de cálculo (Slide Rule)</strong>, que mapeaba cada número real positivo $x$ en una longitud física proporcional a $\log_{10} x$, transformando la multiplicación $x \cdot y$ en la suma mecánica continua de dos desplazamientos espaciales $\log_{10} x + \log_{10} y = \log_{10}(xy)$.

### 2.2 James Thomson, Lord Kelvin y el integrador de disco y rueda

El salto decisivo para resolver mecánicamente <strong>ecuaciones diferenciales</strong> se produjo en 1876 cuando <strong>James Thomson</strong>, hermano mayor de William Thomson (<strong>Lord Kelvin</strong>), inventó el <strong>integrador de disco y rueda de fricción (Wheel-and-Disk Integrator)</strong>:

1. Un <strong>disco horizontal</strong> gira un ángulo infinitesimal $dx$ proporcional a la variable independiente $x$.
2. Una pequeña <strong>rueda de fricción vertical</strong> de radio $a$ apoya sobre el disco a una distancia radial $y(x)$ desde el centro (representando el integrando).
3. Al girar el disco un ángulo $dx$, el arco recorrido bajo el punto de contacto es $y(x)\,dx$. Suponiendo rodadura sin deslizamiento, el ángulo $dz$ girado por la rueda cumple $a\,dz = y(x)\,dx$, por lo que la rotación acumulada $z(x)$ evalúa físicamente la integral definida:

$$z(x) = \frac{1}{a} \int_{x_0}^{x} y(x')\,dx'$$

Lord Kelvin empleó este integrador para construir su célebre <strong>máquina predictora de mareas (Tide-Predicting Machine)</strong>, sumando las componentes armónicas lunares y solares $\sum_k A_k \cos(\omega_k t + \phi_k)$ para trazar en cuatro horas las curvas continuas de marea de todo un año.

### 2.3 El analizador diferencial de Vannevar Bush y el amplificador de par

Acoplar varios integradores mecánicos en serie fue imposible durante décadas debido al <strong>bajo par de salida</strong> de la rueda de fricción, que patinaba bajo carga. En 1931 en el MIT, <strong>Vannevar Bush</strong> resolvió este obstáculo inventando el <strong>amplificador mecánico de par (Torque Amplifier)</strong> basado en el cabrestante naval, multiplicando el par miles de veces mediante un motor externo sin cargar la rueda integradora. En 1941, <strong>Claude Shannon</strong> demostró en su *Teoría matemática del analizador diferencial* que las funciones generables por un número finito de integradores coinciden exactamente con las soluciones de las <strong>ecuaciones diferenciales algebraicas (ADE)</strong>.

```mermaid
flowchart TD
    subgraph Mechanical ["Computadoras analógicas mecánicas (1876–1940: Kelvin y Bush)"]
        M1["Magnitud física: Ángulos de rotación de ejes θ(t) y desplazamientos y(t)"]
        M2["Operador clave: Integrador de disco y rueda (dz = (1/a) y dx)"]
        M3["Amplificación: Amplificador mecánico de par tipo cabrestante"]
        M4["Límites: Holgura de engranajes, deslizamiento e inercia (minutos por cálculo)"]
        M1 --> M2 --> M3 --> M4
    end

    subgraph Electronic ["Computadoras analógicas electrónicas (1940–1970: Bell Labs y Op-Amp)"]
        E1["Magnitud física: Voltajes de nodo V(t) y corrientes de rama I(t)"]
        E2["Operador clave: Amplificador operacional (Op-Amp) + Resistencias R + Condensadores C"]
        E3["Circuitos clave: Sumador inversor e Integrador de Miller (V_out = -(1/RC) ∫ V_in dt)"]
        E4["Ventajas: Cálculo en milisegundos/microsegundos y paneles de conexiones"]
        E1 --> E2 --> E3 --> E4
    end

    Mechanical ==>|"Invención de la retroalimentación negativa y Op-Amps electrónicos"| Electronic
```

---

## 3. El corazón de la computación analógica electrónica: el amplificador operacional (Op-Amp)

Durante la Segunda Guerra Mundial, <strong>Karl D. Swartzel Jr.</strong> (Bell Labs), <strong>Helmut Hoelzer</strong> (creador de la computadora analógica de guiado del cohete V-2) y <strong>John R. Ragazzini</strong> (Universidad de Columbia) sustituyeron los ejes mecánicos por circuitos electrónicos de válvulas. El propio término <strong>«amplificador operacional (Operational Amplifier, Op-Amp)»</strong> fue acuñado por Ragazzini en 1947 para designar un amplificador de corriente continua de alta ganancia diseñado específicamente para ejecutar <strong>operaciones matemáticas</strong> (suma, escalado e integración).

### 3.1 El Op-Amp ideal y la magia de la «tierra virtual (Virtual Ground)»

Con una ganancia en lazo abierto $A_{\text{OL}} \sim 10^5 \text{–} 10^8$, el voltaje de salida es $V_{\text{out}} = A_{\text{OL}}(V_+ - V_-)$. Conectando la entrada no inversora a tierra ($V_+ = 0\,\text{V}$) y aplicando <strong>retroalimentación negativa (Negative Feedback)</strong> hacia la entrada inversora $V_-$, el límite $A_{\text{OL}} \to \infty$ (con impedancia de entrada infinita $Z_{\text{in}} \to \infty$) impone:

$$V_+ - V_- = \frac{V_{\text{out}}}{A_{\text{OL}}} \to 0 \implies V_- = V_+ = 0\,\text{V}, \quad I_- = 0$$

El nodo $V_-$ permanece clavado en $0\,\text{V}$ sin estar conectado físicamente a masa: es la <strong>tierra virtual (Virtual Ground)</strong>, que elimina las imperfecciones internas del amplificador de la ecuación matemática.

### 3.2 Derivación exacta del sumador y del integrador de Miller

1. <strong>Sumador inversor ponderado (Summing Amplifier)</strong>:
   Aplicando la ley de corrientes de Kirchhoff (KCL) en la tierra virtual ($V_- = 0$) para $N$ voltajes de entrada $V_k(t)$ a través de resistencias $R_k$ y una resistencia de retroalimentación $R_f$:
   $$\sum_{k=1}^N \frac{V_k(t)}{R_k} + \frac{V_{\text{out}}(t)}{R_f} = 0 \implies V_{\text{out}}(t) = -\sum_{k=1}^N \left(\frac{R_f}{R_k}\right) V_k(t)$$
2. <strong>Integrador continuo de Miller (Miller Integrator)</strong>:
   Sustituyendo $R_f$ por un condensador de capacidad $C$, la corriente de carga es $I_C(t) = C \frac{d V_{\text{out}}(t)}{dt}$, lo que arroja por KCL:
   $$\frac{V_{\text{in}}(t)}{R} + C \frac{d V_{\text{out}}(t)}{dt} = 0 \implies V_{\text{out}}(t) = -\frac{1}{RC} \int_0^t V_{\text{in}}(\tau)\,d\tau + V_{\text{out}}(0)$$
3. <strong>Por qué las computadoras analógicas nunca usan diferenciadores sino solo integradores</strong>:
   En el dominio de la frecuencia ($s = j\omega$), el integrador tiene ganancia $|H_{\text{int}}(\omega)| = \frac{1}{\omega RC}$ y actúa como un <strong>filtro paso bajo</strong> que atenúa el ruido térmico de alta frecuencia. En cambio, un diferenciador tiene ganancia $|H_{\text{diff}}(\omega)| = \omega RC$ (<strong>filtro paso alto</strong>), amplificando cualquier ruido de alta frecuencia $\varepsilon \sin(\omega_{\text{high}} t)$ por un factor $\omega_{\text{high}}$ y saturando el Op-Amp.

---

## 4. Resolver ecuaciones diferenciales mediante cableado: el método Bootstrap de Kelvin

### 4.1 Síntesis del oscilador armónico amortiguado

Para resolver el oscilador armónico amortiguado $m \ddot{x} + c \dot{x} + k x = F(t)$ usando únicamente integradores, el <strong>método de retroalimentación (Bootstrap) de Kelvin</strong> sigue cuatro pasos:

1. <strong>Despejar la derivada de mayor orden</strong>: $\ddot{x}(t) = -\frac{c}{m}\dot{x}(t) - \frac{k}{m}x(t) + \frac{1}{m}F(t)$.
2. <strong>Suponer que el cable con la señal $\ddot{x}(t)$ ya existe</strong>.
3. <strong>Integrar en cascada</strong>: Un primer integrador inversor (condición inicial $-v_0$) genera $-\dot{x}(t)$, y un segundo integrador inversor (condición inicial $+x_0$) genera $+x(t)$.
4. <strong>Cerrar el lazo de retroalimentación</strong>: Combinar $-\dot{x}(t)$, $-x(t)$ y $F(t)$ mediante potenciómetros y un sumador para sintetizar el miembro derecho y <strong>conectar su salida directamente al nodo de entrada $\ddot{x}(t)$ supuesto en el paso 2</strong>.

```mermaid
flowchart LR
    F["Voltaje de fuerza +F(t)"] -->|"Potenciómetro 1/m"| SUM["Sumador inversor (Σ)"]
    SUM -->|"Nodo Bootstrap: d²x/dt²"| INT1["Integrador 1 (-∫dt)<br/>Cond. inicial: -v₀"]
    INT1 -->|"Salida: -dx/dt"| INT2["Integrador 2 (-∫dt)<br/>Cond. inicial: +x₀"]
    INT2 -->|"Solución: +x(t)"| OUT["Osciloscopio / Trazador"]
    INT1 -->|"Amortiguamiento: -c/m"| SUM
    INT2 -->|"Rigidez: +k/m"| INV["Inversor (-1)"]
    INV -->|"- (k/m) x(t)"| SUM
```

---

### 4.2 Escalado de amplitud y tiempo y operaciones no lineales

El escalado de amplitud (por ejemplo, asignar $\pm 10\,\text{V}$ a una unidad de máquina) y el escalado temporal permiten ajustar el rango y la velocidad de simulación. Para operaciones no lineales pueden usarse multiplicadores de cuadrado diferencial, $XY = \frac{1}{4}[(X+Y)^2-(X-Y)^2]$, y generadores de funciones con diodos; así se resuelven ecuaciones diferenciales no lineales en tiempo real.

---

## 5. Física de la precisión y el ruido: por qué lo digital destronó a lo analógico

Aunque un computador analógico puede resolver sistemas de ecuaciones diferenciales en paralelo y en tiempo real $O(1)$, su precisión física está limitada por el ruido y las tolerancias de los componentes.

### 5.1 Ruido térmico, ruido de disparo y deriva del integrador

Toda resistencia $R$ a temperatura absoluta $T>0\,\text{K}$ genera ruido térmico de Johnson-Nyquist en un ancho de banda $\Delta f$:

$$v_{\text{rms}} = \sqrt{4 k_B T R \Delta f}$$

También aparecen ruido de disparo ($i_{\text{rms}}=\sqrt{2eI_{\text{DC}}\Delta f}$), ruido flicker $1/f$ y deriva de la tensión de offset continua $V_{\text{os}}$. En un integrador, incluso un offset de pocos microvoltios se acumula como $-\frac{V_{\text{os}}}{RC}t$ y puede saturar la salida; los amplificadores estabilizados por chopper, introducidos por Edwin Goldberg en 1949, redujeron este problema.

### 5.2 El costo exponencial de aumentar la precisión

El número efectivo de bits (ENOB) para un rango completo $V_{\max}$ y un piso de ruido $v_{\text{noise}}$ es:

$$b_{\text{analog}}=\log_2\left(\frac{V_{\max}}{v_{\text{noise}}}\right)=\frac{1}{2}\log_2(\text{SNR}_{\text{power}})$$

Cuatro cifras decimales (error relativo $10^{-4}$) equivalen aproximadamente a 13,3 bits; diez cifras requieren unos 34 bits. La doble precisión IEEE 754 tiene 53 bits de mantisa y ofrece cerca de 16 cifras decimales. Para representar $b$ bits, la relación señal-ruido de potencia debe ser $2^{2b}$: cada bit adicional exige cuadruplicar la potencia de señal o los recursos que reducen el ruido. Por eso la precisión analógica cuesta exponencialmente $O(2^{2b})$, mientras que ampliar el ancho de palabra digital suele costar $O(b)$ (o $O(b^2)$ en ciertas operaciones).

| Dimensión | Computador analógico electrónico | Computador digital (Von Neumann) |
| :--- | :--- | :--- |
| <strong>Representación</strong> | Magnitudes físicas continuas ($V(t), I(t)$) | Palabras binarias discretas de $b$ bits |
| <strong>Integración</strong> | Carga del condensador: integración física continua | Aproximación numérica en pasos discretos $\Delta t$ |
| <strong>Paralelismo y tiempo</strong> | Paralelismo espacial; tiempo real $O(1)$ respecto a $N$ | Multiplexación temporal en núcleos finitos; $O(N\sim N^3)$ |
| <strong>Precisión práctica</strong> | 3–4 cifras decimales (10–14 bits) | Escalable; doble precisión de 64 bits, alrededor de 16 cifras |
| <strong>Costo al aumentar $b$</strong> | Exponencial, $O(2^{2b})$ | Lineal o polinómico, $O(b\sim b^2)$ |
| <strong>Hardware según $N$</strong> | Un circuito físico por variable | La misma ALU puede reutilizarse por turnos |
| <strong>Reprogramación</strong> | Cambiar cables en el panel de conexiones | Cambiar el software almacenado |

---

## 6. La edad de oro de los computadores híbridos en el programa Apolo

En las décadas de 1960 y 1970, la simulación en tiempo real de la dinámica de vuelo de seis grados de libertad (6-DoF), actuadores y motores requería el paralelismo rápido de los computadores analógicos. La navegación lunar de largo alcance, en cambio, necesitaba la precisión de la aritmética digital para evitar que los errores se acumularan.

Los **computadores híbridos** conectaban ambos sistemas mediante convertidores analógico-digitales (A/D) y digital-analógicos (D/A): el subsistema analógico simulaba en tiempo real el movimiento de la nave; el digital calculaba la navegación, interpolaba tablas, ejecutaba la lógica de misión y ajustaba y calibraba el circuito analógico. Sistemas EAI instalados en centros de la NASA, como Marshall y Houston, servían de núcleo físico para simuladores del módulo lunar del Apolo.

---

## 7. El renacimiento del siglo XXI: computación analógica para IA, fotónica y física cuántica

La miniaturización CMOS se acerca a límites atómicos, mientras que el movimiento de datos entre memoria y procesador consume gran parte de la energía de los modelos de aprendizaje profundo y de lenguaje.

### 7.1 El cuello de botella de von Neumann y las cargas de trabajo de IA

Más del 99 % de las operaciones de redes neuronales profundas son multiplicaciones matriz-vector:

$$y_i=\sum_{j=1}^{N} W_{ij}x_j$$

Mover los pesos desde DRAM puede consumir entre 100 y 1.000 veces más energía que la multiplicación digital. Además, muchos modelos funcionan con precisión de 4–8 bits (`INT4`/`INT8`), una zona favorable para el cálculo analógico.

### 7.2 Computación analógica en memoria y matrices de memristores

Una matriz de memristores puede almacenar los pesos como conductancias $G_{ij}=1/R_{ij}$. Al aplicar voltajes $V_j$ a las filas, la ley de Ohm produce $I_{ij}=G_{ij}V_j$ en cada cruce y la ley de Kirchhoff suma las corrientes de columna:

$$I_i=\sum_{j=1}^{N}G_{ij}V_j$$

Así, el producto matriz-vector ocurre dentro de la memoria sin trasladar los pesos entre memoria y procesador.

```mermaid
flowchart TD
    subgraph Crossbar ["Matriz analógica de cruce (computación en memoria)"]
        V["Vector de entrada: voltajes V₁, V₂, ..., Vₙ en las filas"]
        G["Conductancias Gᵢⱼ (= 1/Rᵢⱼ) codifican los pesos Wᵢⱼ"]
        O["Corriente de columna Iᵢ = Σⱼ Gᵢⱼ Vⱼ (leyes de Ohm y Kirchhoff)"]
        M["Multiplicación matriz-vector en el propio dispositivo"]
        V --> G --> O --> M
    end
```

### 7.3 Procesadores fotónicos, chips neuromórficos y máquinas de Ising

Las redes de interferómetros de Mach-Zehnder realizan multiplicaciones matriciales mediante interferencia óptica. Los chips neuromórficos modelan la dinámica de las neuronas en la región subumbral de los transistores. Las Neural ODE representan redes mediante ecuaciones diferenciales continuas, y las máquinas de Ising aprovechan sistemas físicos para buscar soluciones de optimización.

---

## 8. Conclusión: la síntesis de lo discreto y lo continuo

La computación analógica recuerda que calcular no consiste solo en manipular símbolos abstractos: también puede ser un proceso físico. En el siglo XX, la humanidad eligió la lógica digital para superar los límites de ruido y tolerancia de los componentes analógicos. En el siglo XXI, el costo energético de mover datos impulsa una nueva síntesis.

La lógica digital aporta control preciso y corrección de errores; el cálculo analógico ofrece paralelismo físico de bajo consumo para álgebra lineal, ecuaciones diferenciales y simulación. Su integración en silicio y fotónica puede abrir el camino a la próxima generación de computación.
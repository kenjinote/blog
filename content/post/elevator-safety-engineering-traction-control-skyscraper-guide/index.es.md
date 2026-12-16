---
title: "Seguridad y funcionamiento de los ascensores: tracción, frenado, control y alta velocidad"
description: "Desde la demostración del dispositivo de seguridad de Otis en 1854 hasta los contrapesos, la protección contra el exceso de velocidad, el control de grupo y los retos del servicio de alta velocidad."
date: 2026-10-12T00:00:00+09:00
image: "eyecatch.jpg"
slug: "elevator-safety-engineering-traction-control-skyscraper-guide"
categories:
  - "mechanical-engineering"
  - "urban-technology"
  - "control-systems"
tags:
  - "elevator"
  - "skyscraper"
  - "safety-engineering"
  - "traction-machine"
  - "control-engineering"
  - "fluid-dynamics"
math: true
---

## Introducción: cómo los ascensores gestionan los riesgos

Los ascensores de uso cotidiano combinan funciones mecánicas, eléctricas y de control, además de inspecciones y mantenimiento periódicos, para gestionar los riesgos. La construcción de la cabina y la ventilación varían según el equipo y la instalación.

Los medios de suspensión, los frenos de máquina, la detección de exceso de velocidad, el paracaídas y la protección de los extremos del recorrido cumplen funciones distintas. Ninguna máquina puede garantizar que no vaya a fallar: la seguridad depende de un diseño, una instalación, unas inspecciones y un mantenimiento adecuados, así como de la normativa aplicable.

Para comparar los accidentes de ascensor con los de otros medios de transporte hacen falta definiciones, periodos, jurisdicciones y datos de exposición coherentes. Este artículo evita clasificaciones o probabilidades sin fundamento y explica la función y los límites de los sistemas de protección.

Los dispositivos de seguridad contribuyeron a que los ascensores de pasajeros fueran viables, pero el desarrollo de los edificios altos también dependió de avances estructurales, energéticos, de control y de protección contra incendios, además de cambios normativos. A continuación se describen los ascensores de tracción, la transmisión por fricción, el frenado, la protección contra el exceso de velocidad, el control de grupo y algunos retos de la alta velocidad. Los valores y las configuraciones cambian según el producto, el edificio y la jurisdicción. Para diseñar una instalación o tomar decisiones de seguridad, consulte la documentación del fabricante y los requisitos locales aplicables.

```mermaid
flowchart TD
    subgraph ElevatorStructure["Arquitectura mecánica básica de un ascensor de tracción"]
        direction TB
        MachineRoom["Cuarto de máquinas o parte superior del hueco<br/>Motor síncrono de imanes permanentes (PMSM) y freno"]
        TractionSheave["Polea tractora"]
        Governor["Limitador de velocidad (si está instalado)"]
        MachineRoom --> TractionSheave
        MachineRoom -.-> Governor
        TractionSheave -->|Medios de suspensión (configuración variable)| Car["Bastidor y cabina de pasajeros<br/>Accionamiento de puertas"]
        TractionSheave -->|Lado de compensación| CWT["Bastidor del contrapeso<br/>Masa de la cabina más una fracción de la carga nominal según diseño"]
        Governor -.->|Cable o mecanismo del limitador| SafetyGear["Paracaídas<br/>Frenado sobre las guías"]
        SafetyGear -.-> Car
        GuideRail["Guías"]
        Car --- GuideRail
        CWT --- GuideRail
        Buffer["Amortiguadores del foso"]
        Car -.->|Margen del extremo inferior| Buffer
        CWT -.->|Margen del extremo inferior| Buffer
    end
```

---

## Capítulo 1: el dispositivo de seguridad de Elisha Otis y la historia del ascensor

### 1.1 La demostración de 1854 en el Crystal Palace

Elisha Graves Otis diseñó un dispositivo para detener una plataforma elevadora sobre sus guías si fallaba la cable de suspensión. La Biblioteca del Congreso de Estados Unidos y el Smithsonian sitúan la demostración pública de Otis en la exposición del Crystal Palace de Nueva York en 1854 ([Biblioteca del Congreso](https://www.loc.gov/item/today-in-history/september-20/), [National Academies](https://www.nationalacademies.org/read/24906/chapter/19)). La exposición abrió por primera vez en 1853; esa fecha no debe confundirse con la de la demostración.

Los relatos de la demostración cuentan que Otis subió a la plataforma y pidió que cortaran la cable de suspensión. Su dispositivo inicial utilizaba un cambio en la tensión de la cable para activar el mecanismo. Su diseño y sus condiciones de funcionamiento eran distintos de los de los limitadores de velocidad y paracaídas actuales.

### 1.2 Cómo funcionaba el dispositivo de seguridad inicial

Según National Academies, el dispositivo inicial de Otis incluía una ballesta mantenida flexionada por la tensión de la cable de izado. Cuando la cable perdía tensión, la ballesta recuperaba su forma y unas piezas en sus extremos encajaban en muescas de las guías. Era un mecanismo histórico concebido para las plataformas elevadoras de su época, no una descripción de todos los sistemas de protección actuales.

Los ascensores modernos combinan dispositivos con funciones distintas, como frenos de máquina, detección de exceso de velocidad, circuitos de seguridad, paracaídas y protección de los extremos del recorrido. La configuración y la interacción entre ellos dependen del producto y de la normativa aplicable.

## Capítulo 2: mecánica de los ascensores de tracción

La tracción se utiliza ampliamente en ascensores de pasajeros, sobre todo en edificios altos, aunque existen sistemas y aplicaciones diferentes. En un ascensor de tracción, el motor mueve la cabina y el contrapeso mediante los elementos de suspensión que pasan por una polea tractora. El contrapeso reduce la diferencia de carga gravitatoria, pero el accionamiento también debe gestionar esa diferencia, la aceleración, la fricción y otras cargas del sistema.

### 2.1 Contrapesos y equilibrio de cargas

Como analogía simplificada, pensemos en dos masas suspendidas a ambos lados de una polea. El contrapeso compensa una parte de la carga de la cabina y reduce la diferencia gravitatoria que debe gestionar el accionamiento.

La masa del contrapeso $M_{\text{cwt}}$ no suele ser igual a la masa de la cabina vacía $M_{\text{car}}$. Como la carga de pasajeros varía, algunos fabricantes describen como ejemplo un contrapeso formado por la masa de la cabina más una fracción de la carga nominal (a menudo alrededor del 40–50 %). Este factor de equilibrado ($\alpha$) depende del producto y no es un valor universal:

$$M_{\text{cwt}} = M_{\text{car}} + \alpha \cdot Q \quad (\alpha \approx 0.40 \sim 0.50)$$

```
[Ejemplo simplificado de equilibrio de cargas]
1. Cabina vacía: el contrapeso puede ser más pesado.
2. Carga de equilibrio de diseño: las masas pueden ser iguales en este ejemplo simplificado.
3. Cabina a plena carga: la cabina puede ser más pesada.
```

El tamaño del contrapeso depende de la carga nominal y del diseño del producto. El valor anterior es un ejemplo, no una regla universal. La carga real del accionamiento también depende de la carga de pasajeros, la dirección del viaje, la aceleración, la masa de las cables, la fricción y los equipos auxiliares.

El contrapeso reduce el desequilibrio gravitatorio entre este y la cabina, pero no elimina la carga del motor. La potencia necesaria depende de las masas, la velocidad, la aceleración, el rendimiento y la fricción de la instalación.

Según la carga y el sentido de marcha, el accionamiento puede funcionar en modo regenerativo. La energía recuperada puede utilizarse en la propia instalación o devolverse a través del equipo de conversión eléctrica. La disponibilidad y el efecto de la regeneración dependen del equipo y de la instalación eléctrica del edificio.

### 2.2 Ecuación de fricción de Euler y poleas tractoras

Las cables de suspensión de acero no están atornilladas a la polea tractora: se apoyan en las gargantas de su borde. La fricción entre la cable y la polea transmite el movimiento sin deslizamiento bajo las condiciones de funcionamiento previstas.

La relación que describe este fenómeno es la **ecuación de fricción de Euler**, también llamada ecuación del cabrestante. Para una cable enrollada en una polea con un ángulo de contacto $\theta$ (en radianes), el límite idealizado de la razón entre la tensión del lado tenso ($T_1$) y la del lado flojo ($T_2$) antes de que empiece el deslizamiento se expresa así:

$$\frac{T_1}{T_2} \le e^{\mu' \theta}$$

Donde $e$ es la base del logaritmo natural (aprox. 2,718), $\theta$ es el ángulo de contacto y $\mu'$ es el **coeficiente de fricción aparente o efectivo**, que incorpora la geometría de la garganta. La fricción depende de los materiales, la lubricación, el estado de las superficies y las condiciones de contacto; por eso no existe un único coeficiente para todos los ascensores. Las gargantas se diseñan teniendo en cuenta tanto la tracción como el desgaste.

```
[Ejemplos de perfiles de garganta]
1. Garganta redondeada: la cable apoya en un perfil curvo; el contacto y el desgaste dependen del diseño y los materiales.
2. Garganta con entalla inferior (undercut): el fondo rebajado hace que la cable contacte con los laterales.
3. Garganta en V: el efecto de cuña depende de la geometría de contacto y del diseño.
```

La geometría influye en la tracción, pero el coeficiente efectivo y la razón límite de tensiones dependen de la garganta, la cable o correa, el desgaste, la contaminación, el ángulo de contacto y las condiciones de servicio. Los valores admisibles de una instalación deben ajustarse a su diseño, certificación y especificaciones del fabricante. La ecuación ideal por sí sola no certifica que un equipo no vaya a deslizar durante una frenada de emergencia.

### 2.3 Elementos de suspensión y factores de seguridad

Los ascensores de pasajeros utilizan varias cables de acero u otros elementos de suspensión aprobados, elegidos según el equipo, la carga, la velocidad, la disposición y la normativa aplicable. El número de cables no es universal.

El factor de seguridad de una cable de suspensión se define para unas condiciones de carga especificadas. No significa que una sola cable restante vaya a sostener con seguridad una cabina a plena carga. El número y diámetro mínimos, los factores de seguridad y las reglas de inspección varían según la jurisdicción y el diseño. Diseñadores y técnicos de mantenimiento deben seguir la normativa aplicable y las instrucciones del fabricante.

Varios elementos de suspensión aportan redundancia, pero no hacen imposible que fallen simultáneamente. Los dispositivos de igualación de tensión y los procedimientos de inspección también varían según la instalación. Otros equipos protegen frente a condiciones como el exceso de velocidad, que se describen a continuación.

---

## Capítulo 3: dispositivos de protección de los ascensores

Lo que ocurre después de un fallo en la suspensión depende del tipo de fallo, del diseño del sistema y del estado de sus dispositivos de protección. Ningún dispositivo ni combinación garantiza protección frente a todos los escenarios de fallo.

```mermaid
flowchart TD
    subgraph SafetyCascade["Funciones de protección del ascensor (configuración variable)"]
        Normal["Funcionamiento normal"] -->|Se detecta una condición anómala| Abnormal["Se detecta una velocidad o condición especificada"]
        Abnormal --> Monitor["Un dispositivo de supervisión detecta el límite establecido"]
        Monitor --> Response["El control o circuito de seguridad inicia la respuesta prevista"]
        Response --> Brake{"¿El freno de máquina detuvo la cabina?"}
        Brake -->|Desaceleración normal| Stop["Parada controlada"]
        Brake -->|Se alcanza otra condición de protección| Governor["Actúa el limitador u otro dispositivo según su condición de ajuste"]
        Governor --> Gear["Un cable o mecanismo activa el paracaídas (según diseño)"]
        Gear --> Rail["El paracaídas aplica fuerza de frenado a las guías"]
        Rail --> Result["El resultado depende de la velocidad, la carga y el equipo"]
    end
```

### 3.1 Freno de máquina y comportamiento ante un corte eléctrico

El freno mecánico de la máquina ayuda a detener y mantener la cabina. En muchos diseños, unos resortes aplican la fuerza de frenado y la alimentación eléctrica libera el freno, pero su configuración, control y condiciones de funcionamiento dependen del producto y de la normativa.

Aplicar el freno cuando se pierde la alimentación es un ejemplo de diseño que tiende a un estado seguro ante un fallo. No significa que el freno por sí solo pueda responder a cualquier fallo, carga o velocidad. La distancia de parada y la capacidad de retención dependen del diseño del equipo, de la carga y de su mantenimiento.

### 3.2 Limitador de velocidad y detección de exceso de velocidad

El limitador supervisa la velocidad de la cabina y, cuando se alcanza la condición de exceso de velocidad especificada, activa un circuito de seguridad o el paracaídas. Algunos limitadores mecánicos utilizan una cable o un mecanismo independiente conectado a la cabina.

El método de detección, la velocidad de disparo y la secuencia de parada varían según el equipo y la normativa aplicable. Un mecanismo centrífugo puede combinarse con detección eléctrica de exceso de velocidad. El limitador no evita por sí solo todos los escenarios de caída o fallo: trabaja junto con otros frenos y dispositivos de protección.

### 3.3 Paracaídas

Cuando el limitador detecta el exceso de velocidad especificado, su cable o mecanismo puede activar el paracaídas de la cabina. Este aplica fuerza de frenado a las guías para reducir la velocidad y detener la cabina.

Hay paracaídas con distintas características de velocidad de actuación y desaceleración. La denominación, los límites de velocidad y las condiciones de ensayo varían según la norma, la jurisdicción y el producto. La selección y la inspección deben seguir las especificaciones del equipo certificado y los requisitos aplicables.

El rendimiento de parada se evalúa con ensayos de seguridad especificados, pero el dispositivo no garantiza que los ocupantes salgan ilesos. La distancia de parada y sus efectos sobre los pasajeros dependen de la velocidad, la carga, el equipo y su mantenimiento.

### 3.4 Amortiguadores del foso

Los amortiguadores del foso están previstos para determinadas situaciones de sobrecarrera en las que la cabina o el contrapeso llegan a la parte inferior del hueco. Son dispositivos de protección de los extremos del recorrido, no frenos para las paradas normales ni una garantía contra las lesiones. Entre los diseños disponibles hay amortiguadores de resorte y de aceite; su selección depende del equipo, la velocidad nominal, la instalación y la normativa aplicable.

En un balance energético simplificado de un amortiguador hidráulico, el trabajo absorbido a lo largo de una carrera $S$ puede expresarse así:

$$E_k = \frac{1}{2} M v^2 = \int_0^S F_{\text{hydraulic}}(x) \, dx$$

El amortiguador absorbe energía a lo largo de una carrera especificada y bajo condiciones de ensayo definidas. Su presencia no garantiza una parada sin lesiones: el resultado depende de la velocidad y la carga de la cabina, del equipo y de la instalación.

---

## Capítulo 4: control de grupo y selección de destino

En edificios con varios ascensores, el control de grupo distribuye las llamadas entre las cabinas. Los algoritmos y métodos de optimización varían según el sistema.

```mermaid
flowchart LR
    subgraph ControlEvolution["Evolución del control de grupo (esquema general)"]
        Gen1["Sistemas iniciales<br/>Operación asistida y mandos en cabina"] --> Gen2["Lógica de relés<br/>Algunas asignaciones por zonas"]
        Gen2 --> Gen3["Control con microprocesadores"]
        Gen3 --> Gen4["Sistemas de selección de destino"]
        Gen4 --> Gen5["Sistemas recientes<br/>Control de grupo y selección según el producto"]
    end
```

### 4.1 Ejemplo de función de evaluación para el control de grupo

En un edificio con varias cabinas, hay que asignar llamadas de distintas plantas. La asignación adecuada depende de la posición actual de las cabinas, el flujo de pasajeros y los objetivos del sistema.

Una asignación sencilla a la cabina más cercana puede hacer que varias cabinas se concentren en una zona en ciertos patrones de tráfico. El efecto y las medidas para reducirlo dependen del edificio y del controlador.

La siguiente función de coste multiobjetivo simplificada ilustra una manera de razonar sobre la asignación:

$$J(k) = w_1 T_{\text{wait}}(k) + w_2 T_{\text{ride}}(k) + w_3 P_{\text{long}}(k) + w_4 E_{\text{energy}}(k), \qquad k^* = \arg\min_k J(k)$$

Donde:
- $T_{\text{wait}}(k)$: tiempo de espera previsto si se asigna la cabina $k$
- $T_{\text{ride}}(k)$: tiempo adicional que la asignación añade al trayecto de los pasajeros que ya están en la cabina $k$
- $P_{\text{long}}(k)$: término de ejemplo que representa el riesgo de una espera prolongada
- $E_{\text{energy}}(k)$: energía asociada al desplazamiento
- $w_1, w_2, w_3, w_4$: coeficientes de ponderación que pueden reflejar los objetivos y las condiciones de tráfico

La función es un ejemplo esquemático que considera la espera, el tiempo de viaje, el riesgo de esperas largas y la energía. Las funciones objetivo, las ponderaciones y los algoritmos de optimización reales varían según el fabricante, la instalación y el tráfico; no puede suponerse que se utilice un método de inteligencia artificial concreto.

### 4.2 Sistemas de selección de destino

Algunos edificios utilizan sistemas de selección de destino. Los pasajeros indican su planta antes de subir y el controlador puede asignar a una misma cabina a quienes se dirigen a plantas iguales o cercanas.

Así, el controlador recibe antes la información del destino que en un sistema convencional en el que se selecciona la planta después de subir. Los efectos sobre la espera, el tiempo de viaje y la capacidad de transporte dependen de la altura del edificio, la demanda, el número de cabinas, la configuración y el método de comparación; no se puede deducir un porcentaje de mejora universal.

```mermaid
flowchart TD
    Passenger["El pasajero introduce su destino"] --> Controller["El controlador considera las llamadas y el estado de las cabinas"]
    Controller --> Assignment["El sistema asigna una cabina"]
    Assignment --> Board["El pasajero sube a la cabina asignada"]
    Board --> Outcome["Las paradas y la espera dependen del sistema y del tráfico"]
```

---

## Capítulo 5: retos técnicos de los ascensores de alta velocidad

Las instalaciones de alta velocidad deben tener en cuenta la velocidad, la capacidad de transporte, el confort, la configuración del equipo y las condiciones de funcionamiento.

| Edificio (ciudad) | Año de finalización | Velocidad nominal máxima | Velocidad (km/h) | Recorrido vertical |
| :--- | :--- | :--- | :--- | :--- |
| **Sunshine 60 (Tokio)** | 1978 | 600 m/min | 36,0 km/h | Unos 240 m |
| **Yokohama Landmark Tower (Yokohama)** | 1993 | 750 m/min | 45,0 km/h | Unos 290 m |
| **Taipei 101 (Taipéi)** | 2004 | 1.010 m/min | 60,6 km/h | Unos 382 m |
| **Shanghai Tower (Shanghái)** | 2016 | 1.230 m/min | 73,8 km/h | Unos 578 m |
| **Guangzhou CTF Finance Centre (Cantón)** | 2019 | 1.260 m/min | 75,6 km/h | Unos 500 m |

La tabla recoge ejemplos de instalaciones en edificios y condiciones diferentes. En 2019, Hitachi comunicó que un ascensor instalado en Guangzhou CTF Finance Centre tenía una velocidad nominal de 1.260 m/min (21 m/s o 75,6 km/h). Es un dato de una instalación concreta; no representa una velocidad típica ni afirma cuál es el récord mundial actual ([Hitachi](https://www.hitachi.com/en/press/articles/2019/09/0927/)).

### 5.1 Efecto pistón y resistencia aerodinámica

Cuando una cabina se desplaza rápidamente por el hueco, desplaza el aire situado entre ella y las paredes. Los cambios de presión y la resistencia aerodinámica resultantes dependen de la geometría de la cabina y del hueco, la ventilación y la velocidad. A este fenómeno también se le llama **efecto pistón**.

Una forma simplificada de expresar la fuerza de arrastre aerodinámico es:

$$F_{\text{aero}} = \frac{1}{2} C_d \cdot \rho_{\text{air}} \cdot A_{\text{frontal}} \cdot v^2$$

En los ascensores rápidos, el diseño de la cabina y del hueco, la ventilación o el control de presión y los sistemas de guiado ayudan a gestionar la resistencia, el ruido y las vibraciones. Las medidas concretas, incluidos los carenados aerodinámicos, dependen del producto; no todos los ascensores rápidos tienen la misma configuración.

```mermaid
flowchart TD
    subgraph HighSpeed["Consideraciones de diseño en ascensores rápidos (según el producto)"]
        Aero["Aerodinámica y gestión de presión"]
        Shape["Geometría de la cabina y el hueco"]
        Vent["Ventilación y flujo de aire"]
        Pressure["Control de presión (si está instalado)"]
        Vibration["Gestión de vibraciones"]
        Guide["Sistemas de guiado o rodillos (según diseño)"]
        Aero --- Shape
        Aero --- Vent
        Aero --- Pressure
        Vibration --- Guide
    end
```

### 5.2 Gestión de los cambios de presión durante el trayecto

En un edificio alto, un desplazamiento vertical rápido puede producir una diferencia de presión entre la cabina y el entorno que contribuya a molestias en los oídos. La diferencia depende de la altitud, el tiempo de viaje, la ventilación de la cabina y su estanqueidad.

Algunos ascensores rápidos incorporan estanqueidad de cabina o control de presión para reducir las molestias. El diseño y el intervalo de control dependen del producto y no garantizan que se eviten los síntomas. Además, la sensibilidad a los cambios de presión varía de una persona a otra.

### 5.3 Reducción de las vibraciones

En los desplazamientos rápidos, el estado de las guías, el flujo de aire en el hueco y la estructura de la cabina pueden afectar al confort.

Algunos ascensores rápidos emplean sistemas activos de guiado o rodillos para reducir las vibraciones. Los resultados dependen de la alineación de las guías, el flujo de aire, la estructura de la cabina, la velocidad y el ajuste del sistema. Anécdotas como la de una moneda que permanece de canto no deben tratarse como una garantía general de rendimiento.

---

## Capítulo 6: desarrollos actuales y conceptos futuros

Junto a los ascensores convencionales con cables, también se desarrollan conceptos de sistemas sin cables con varias cabinas.

### 6.1 Ascensores sin cuarto de máquinas (MRL)

En una instalación sin cuarto de máquinas (MRL), parte del equipo de accionamiento y control se sitúa dentro del hueco o junto a él, en lugar de en una sala separada. La disposición, la capacidad, la velocidad, el recorrido y el espacio requerido varían según el producto y la instalación. MRL no significa que se eliminen todos los equipos de la azotea.

### 6.2 MULTI: concepto de varias cabinas sin cables

En los sistemas convencionales con cables, normalmente se organiza el servicio con una cabina por hueco. MULTI es un concepto de desarrollo distinto, pensado para hacer circular varias cabinas sin cables.

TK Elevator presentó MULTI como un sistema sin cables que utiliza motores lineales para mover varias cabinas. Los materiales públicos describen instalaciones de desarrollo y ensayo; debe distinguirse de un sistema ampliamente instalado en edificios corrientes.

```mermaid
flowchart LR
    subgraph MultiSystem["Concepto de ascensor circulante sin cables MULTI"]
        direction TB
        Shaft1["Hueco vertical de subida"] --> Top["Tramo de transferencia superior"]
        Top --> Shaft2["Hueco vertical de bajada"]
        Shaft2 --> Bottom["Tramo de transferencia inferior"]
        Bottom --> Shaft1
    end
```

TK Elevator ha descrito MULTI como un concepto para hacer circular varias cabinas sin cables, combinando desplazamientos verticales y transferencias horizontales. Las descripciones públicas y las instalaciones de ensayo no demuestran una implantación comercial generalizada; el diagrama representa el concepto anunciado.

### 6.3 El concepto de ascensor espacial

Un ascensor espacial terrestre sigue siendo un concepto de investigación que implica un cable o cinta que se extendería desde la superficie más allá de la órbita geoestacionaria, vehículos trepadores y retos ambientales y operativos. Se han estudiado materiales candidatos como los nanotubos de carbono, pero todavía no se ha fabricado a escala y longitud prácticas una cinta con la resistencia y calidad necesarias. El coste de construcción y el precio del transporte de carga tampoco cuentan con estimaciones establecidas.

---

## Conclusión: ascensores, seguridad y entorno construido

Los ascensores combinan sistemas mecánicos, eléctricos y de control para transportar personas y mercancías dentro de los edificios. Su desarrollo ha dependido de numerosos avances, como la suspensión, la tracción, los frenos y el control automático.

Los ascensores permiten utilizar edificios altos, pero la forma de las ciudades también depende del transporte, el uso del suelo, la construcción, la energía y las políticas públicas. Para operar con seguridad hacen falta un diseño y una instalación adecuados, inspecciones, mantenimiento y cumplimiento de los requisitos aplicables a cada instalación. Los dispositivos de protección reducen los riesgos en condiciones especificadas; no hacen imposibles los fallos ni las lesiones.

## Referencias

- [Biblioteca del Congreso: demostración de Otis en el Crystal Palace en mayo de 1854](https://www.loc.gov/item/today-in-history/september-20/)
- [National Academies: historia y mecanismo del dispositivo de seguridad de Otis](https://www.nationalacademies.org/read/24906/chapter/19)
- [Smithsonian: primeros ascensores y demostración de Otis de 1854](https://www.govinfo.gov/content/pkg/GOVPUB-SI-PURL-gpo20744/pdf/GOVPUB-SI-PURL-gpo20744.pdf)
- [Otis: sistemas de seguridad para ascensores de edificios altos](https://www.otis.com/tools-resources/high-rise-safety-systems)
- [TK Elevator: contrapesos](https://www.tkelevator.com/us/tools/classroom-on-demand/counterweights.html)
- [ASME: código de seguridad A17.1 para ascensores y escaleras mecánicas](https://www.asme.org/codes-standards/find-codes-standards/safety-code-for-elevators-and-escalators/2022)
- [Hitachi: velocidad nominal de 1.260 m/min en Guangzhou CTF](https://www.hitachi.com/en/press/articles/2019/09/0927/)
- [Toshiba: tecnología de control de presión para ascensores ultrarrápidos](https://www.toshiba-elevator.co.jp/elv/infoeng/technology/fastest/tec02.html)
- [TK Elevator: anuncio del sistema MULTI](https://www.tkelevator.com/global-en/newsroom/press-releases/thyssenkrupp-makes-the-future-a-reality-inauguration-of-the-worlds-first-rope-less-horizontal-vertical-elevator-system-multi-119755.html)
- [NASA NTRS: tecnologías críticas para futuros sistemas de ascensor espacial](https://ntrs.nasa.gov/citations/20060000015)
- [J-STAGE: control de grupo de ascensores con introducción anticipada del destino](https://www.jstage.jst.go.jp/article/ieejeiss/124/7/124_7_1471/_article/-char/en)

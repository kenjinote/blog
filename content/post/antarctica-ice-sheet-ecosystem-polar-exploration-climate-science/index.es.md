---
title: "Dinámica de la capa de hielo antártica, el lago Vostok y los archivos paleoclimáticos"
slug: "antarctica-ice-sheet-ecosystem-polar-exploration-climate-science"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
description: "Estudio de las capas de hielo antárticas, MISI y MICI, los indicios microbianos del lago Vostok, el agua de fondo antártica, las expediciones de Amundsen y Scott y 800.000 años de registros paleoclimáticos."
categories:
  - "Ciencias de la Tierra"
  - "Ciencias del Clima"
  - "Biología de Extremófilos"
tags:
  - "Antártida"
  - "Glaciología"
  - "Cambio Climático"
  - "Lago Vostok"
  - "Testigos de Hielo"
  - "Exploración Polar"
  - "Circulación Oceánica"
math: true
draft: false
---
La Antártida ocupa unos 14 millones de kilómetros cuadrados. Su capa de hielo tiene un espesor medio de aproximadamente 2.160 metros y supera localmente los 4.800 metros. Almacena cerca del 90 % del hielo terrestre y el 70 % del agua dulce del planeta. Si se fundiera por completo, el nivel medio global del mar podría subir unos 58 metros.

El hielo antártico fluye lentamente bajo la acción de la gravedad. También hay lagos bajo varios kilómetros de hielo, mientras que las aguas densas que se forman alrededor del continente participan en la circulación oceánica global. Este artículo examina la dinámica de las capas de hielo, los ecosistemas subglaciales, la historia de la exploración polar y los registros climáticos conservados en el hielo.

---

## 1. Estructura geofísica: diferencias entre la Antártida oriental y occidental

Los montes Transantárticos separan el continente en dos regiones con estructuras geológicas y condiciones basales distintas.

```mermaid
graph TD
    A["Estructura de la capa de hielo antártica"] --> B["Capa de hielo de la Antártida oriental (EAIS)"]
    A --> C["Capa de hielo de la Antártida occidental (WAIS)"]
    A --> D["Capa de hielo de la península Antártica (APIS)"]
    B --> B1["Lecho mayoritariamente sobre el nivel del mar"]
    B --> B2["Equivalente del nivel del mar: unos 52 m"]
    B --> B3["Mesetas interiores elevadas y frías"]
    C --> C1["Lecho en gran parte bajo el nivel del mar"]
    C --> C2["Equivalente del nivel del mar: unos 5,3 m"]
    C --> C3["Lecho retrógrado: riesgo de MISI"]
    D --> D1["Glaciares de montaña y plataformas de hielo"]
    D --> D2["Equivalente del nivel del mar: unos 0,2 m"]
```

### 1.1 Capa de hielo de la Antártida oriental (EAIS): un antiguo escudo continental

La EAIS ocupa unos 10 millones de kilómetros cuadrados y se apoya principalmente sobre un basamento continental antiguo situado por encima del nivel del mar. Su altitud media supera los 3.000 metros y pertenece al tipo de capa de hielo terrestre. Las cúpulas A, C y Fuji alcanzan aproximadamente 4.093, 3.233 y 3.810 metros. La temperatura media anual del interior baja de −50 °C; en la estación Vostok se registró un mínimo de −89,2 °C. Las precipitaciones equivalen a apenas unos centímetros de agua al año. El hielo de la EAIS equivale a unos 52 metros de nivel del mar.

### 1.2 Capa de hielo de la Antártida occidental (WAIS): una capa marina vulnerable

La WAIS cubre unos 2 millones de kilómetros cuadrados. Gran parte de su lecho rocoso está bajo el nivel del mar, en algunos lugares a más de 2.000 metros de profundidad, como en la fosa subglacial de Bentley. En varias cuencas el lecho se profundiza hacia el interior. Esta pendiente retrógrada hace que la capa sea vulnerable a la inestabilidad de las capas de hielo marinas (MISI). Su contenido de hielo equivale a unos 5,3 metros de nivel del mar.

---

## 2. Flujo del hielo: reología no lineal y equilibrio mecánico

### 2.1 Hielo policristalino y ley de flujo de Glen

Bajo una tensión sostenida, el hielo se deforma lentamente por fluencia. La ley de Glen relaciona el tensor de velocidad de deformación con el tensor de esfuerzos desviadores:

$$\dot{\varepsilon}_{ij}=A(T,P)\,\tau_e^{n-1}\,\tau_{ij}$$

El esfuerzo cortante efectivo se define como:

$$\tau_e=\sqrt{\frac{1}{2}\sum_{i,j}\tau_{ij}^{2}}$$

El factor de suavidad $A$ depende de la temperatura y puede aproximarse mediante una relación de Arrhenius:

$$A(T)=A_0\exp\left(-\frac{Q}{RT}\right)$$

En el hielo glaciar natural, el exponente de Glen suele ser $n\approx3$. Por ello, al duplicarse el esfuerzo, la tasa de deformación aumenta aproximadamente ocho veces.

```mermaid
graph LR
    G["Carga gravitatoria del hielo"] --> S["Esfuerzo cortante basal"]
    S --> C["Fluencia y deformación del hielo"]
    C --> N["Respuesta no lineal: tasa proporcional al cubo del esfuerzo"]
    N --> A["Flujo acelerado donde se concentra la tensión"]
```

### 2.2 Aproximación de hielo poco profundo y forma de la superficie

Cuando el espesor del hielo es mucho menor que su extensión horizontal, la aproximación de hielo poco profundo (SIA) simplifica las ecuaciones del flujo. El esfuerzo cortante a profundidad $z$ se expresa como:

$$\tau_{xz}(z)=-\rho_i g(h-z)\frac{\partial h}{\partial x}$$

En un caso simplificado con lecho plano, el perfil superficial puede aproximarse mediante una parábola:

$$h(x)=\left(\frac{2\tau_0}{\rho_i g}\right)^{1/2}(L-x)^{1/2}$$

---

## 3. Inestabilidad de las capas marinas (MISI) y función de apoyo de las plataformas

La fricción de las plataformas flotantes contra las paredes costeras y los relieves del fondo marino frena el flujo de hielo situado tierra adentro. Si las plataformas se adelgazan, este apoyo puede debilitarse.

```mermaid
graph TD
    subgraph MISI["Retroalimentación de la inestabilidad marina"]
        W["Agua profunda cálida bajo la plataforma"] --> M["Fusión basal y adelgazamiento"]
        M --> B["Pérdida de apoyo"]
        B --> A["Aceleración del flujo de hielo"]
        A --> R["Retroceso de la línea de apoyo hacia el interior"]
        R --> H["Hielo más grueso en la nueva línea"]
        H --> Q["Aumento del flujo de descarga"]
        Q --> R
    end
```

### 3.1 Función mecánica de apoyo de las plataformas de hielo

Las plataformas son prolongaciones flotantes de los glaciares continentales. Su fusión mientras flotan apenas afecta directamente al nivel del mar, pero la fricción con las costas, las islas y los bancos someros limita el flujo de hielo terrestre. Este efecto de contención se conoce como *buttressing*. Si una plataforma se adelgaza o colapsa, los glaciares situados aguas arriba pueden acelerar.

### 3.2 Línea de apoyo y flujo de hielo

La línea de apoyo (*grounding line*) marca la transición entre el hielo asentado sobre el lecho y el hielo flotante. Según la relación de Schoof, el flujo por unidad de anchura $q$ depende de forma no lineal del espesor $H_g$ en esa línea:

$$q\propto H_g^{\frac{n+3}{n}}\xrightarrow{n=3}q\propto H_g^{2.0}\sim H_g^{2.5}$$

En una cuenca cuyo lecho se profundiza hacia el interior, el retroceso puede dejar la línea sobre hielo más grueso, aumentar el flujo y favorecer un nuevo retroceso. Esta retroalimentación puede desestabilizar la capa.

---

## 4. El lago subglacial Vostok: oscuridad y alta presión

Se han detectado más de 400 lagos subglaciales bajo la Antártida. El lago Vostok, situado bajo la estación rusa del mismo nombre, es uno de los mayores.

```mermaid
graph TD
    subgraph VOSTOK["Sección vertical del lago Vostok"]
        ATM["Atmósfera superficial"] --> ICE["Unos 3.750 m de hielo"]
        ICE --> LAKE["Lago: hasta más de 1.000 m de profundidad, cerca de 40 MPa"]
        LAKE --> SED["Sedimentos del fondo"]
        SED --> BASE["Basamento rocoso"]
    end
```

### 4.1 Condiciones extremas del lago Vostok

El lago mide unos 250 kilómetros de largo y 50 de ancho, ocupa cerca de 12.500 km² y supera los 1.000 metros de profundidad máxima. La presión bajo unos 3.750 metros de hielo alcanza aproximadamente 40 MPa, unas 400 atmósferas. El lago permanece sin luz solar y aislado de la atmósfera desde hace al menos 15 millones de años. El hielo suprayacente también puede aportar oxígeno disuelto en alta concentración.

### 4.2 Indicios microbianos en el hielo de acreción

El hielo de acreción se forma cuando el agua del lago vuelve a congelarse contra la base de la capa de hielo. En muestras de estos núcleos se han realizado análisis metagenómicos y secuenciación del gen 16S rRNA. Se han descrito secuencias relacionadas con microorganismos quimiolitotróficos, psicrófilos y piezófilos, además de fragmentos de ADN atribuidos a organismos termófilos. Estos resultados podrían indicar actividad geotérmica en el fondo, pero deben interpretarse con cautela por las dificultades de muestreo y control de contaminación.

### 4.3 Analogía para la astrobiología

Europa, luna de Júpiter, y Encélado, luna de Saturno, podrían albergar océanos líquidos bajo sus cortezas heladas. Vostok ofrece un análogo terrestre para estudiar las condiciones de vida en ambientes oscuros y subglaciales; no demuestra por sí mismo que haya vida en esos océanos extraterrestres.

---

## 5. Formación del agua de fondo antártica (AABW) y circulación termohalina

El océano Austral contribuye a la circulación profunda global. El enfriamiento y la salinización de las aguas costeras favorecen la formación de agua densa que se hunde hacia el fondo.

```mermaid
sequenceDiagram
    autonumber
    participant Wind as Vientos catabáticos
    participant Pol as Polinia costera
    participant Ice as Formación de hielo marino
    participant Sh as Agua de plataforma salina (HSSW)
    participant Abyss as Abismo oceánico global
    Wind->>Pol: El viento desplaza el hielo marino hacia el océano abierto
    Pol->>Ice: El agua expuesta se congela repetidamente
    Ice->>Sh: El rechazo de salmuera aumenta la salinidad
    Sh->>Abyss: El agua densa desciende por el talud continental
    Note over Abyss: Contribuye al agua de fondo antártica (AABW)
```

### 5.1 Polinias y rechazo de salmuera

El mar de Weddell, el mar de Ross y la costa de Adelia son zonas importantes de formación. Los vientos catabáticos, que descienden desde el interior, alejan el hielo marino y mantienen polinias costeras. Al congelarse el agua, las sales —como Na⁺ y Cl⁻— quedan fuera de los cristales y pasan al agua circundante. Este proceso, llamado rechazo de salmuera, produce agua de plataforma de alta salinidad (HSSW), a unos −1,9 °C y con salinidad superior a 34,7 PSU.

### 5.2 Descenso hacia el fondo y efectos climáticos

El agua HSSW, densa, desciende por el talud continental y se mezcla con aguas profundas. La AABW resultante tiene una densidad potencial superior a 27,88 kg/m³ y se desplaza por los fondos de los océanos Atlántico, Índico y Pacífico durante siglos o más de un milenio. Transporta oxígeno y calor y contribuye al almacenamiento de carbono. Las observaciones indican que su formación ha disminuido en algunas zonas; el texto fuente señala descensos superiores al 30 % en ciertos sectores durante las últimas décadas, asociados a cambios de salinidad por el aporte de agua de deshielo.

---

## 6. La edad heroica de la exploración polar: Amundsen y Scott

Entre 1911 y 1912, el noruego Roald Amundsen y el británico Robert Falcon Scott compitieron por llegar al polo Sur. Sus decisiones sobre transporte, vestimenta y abastecimiento fueron distintas.

| Aspecto | Expedición de Amundsen | Expedición de Scott |
|---|---|---|
| Transporte | 52 perros de Groenlandia y esquís | Trineos motorizados, ponis y, finalmente, arrastre humano |
| Ruta | Bahía de las Ballenas y glaciar Axel Heiberg | McMurdo y ruta del glaciar Beardmore |
| Vestimenta y provisiones | Pieles y planificación de alimentos, incluida carne fresca | Prendas de lana y gabardina; dificultades de transporte y racionamiento |
| Llegada al polo | 14 de diciembre de 1911; todo el equipo regresó | 17 de enero de 1912, 34 días después; el grupo murió durante el regreso |

```mermaid
graph TD
    A["Amundsen: perros y esquís"] --> V["Desplazamiento constante"]
    A --> P["Vestimenta y provisiones planificadas"]
    V --> WIN["Primero en el polo; el equipo regresó"]
    P --> WIN
    S["Scott: fallaron vehículos y ponis"] --> H["Arrastre de trineos por personas"]
    H --> DEF["Alto gasto de energía y presión sobre las raciones"]
    DEF --> LOSS["El grupo murió durante el regreso"]
```

### 6.1 Logística y necesidades energéticas

Arrastrar trineos en la meseta antártica, a más de 3.000 metros de altitud, requería un gasto elevado. Las estimaciones del texto japonés sitúan el consumo diario de los hombres de Scott en unos 6.000–7.000 kcal, frente a raciones de alrededor de 4.500 kcal. Esa diferencia suponía un déficit energético. Amundsen recurrió más a los esquís y a los perros, y planificó la ruta, el equipo y el abastecimiento.

### 6.2 Legado de las expediciones y Tratado Antártico

Los fósiles de Glossopteris transportados por el equipo de Scott contribuyeron a las pruebas de la antigua conexión entre la Antártida y Gondwana. Tras el Año Geofísico Internacional de 1957–1958, doce países firmaron el Tratado Antártico en 1959. Entre sus principios figuran el uso pacífico del continente, la cooperación científica y la suspensión de las reclamaciones territoriales.

---

## 7. Paleoclimatología de los núcleos de hielo: 800.000 años de registros

La nieve se compacta gradualmente en el interior antártico. Las burbujas conservan muestras de la atmósfera de la época, y los isótopos estables del agua aportan indicios sobre la temperatura.

```mermaid
flowchart LR
    SNOW["Nieve y condensación del vapor"] --> ISO["Isótopos estables: indicios de temperatura"]
    COMPACT["Compactación y burbujas aisladas"] --> AIR["Composición de la atmósfera antigua"]
    DUST["Polvo y cenizas volcánicas"] --> DATE["Indicios ambientales y cronología"]
```

### 7.1 Termometría mediante isótopos estables del agua

El oxígeno (¹⁶O y ¹⁸O) y el hidrógeno (¹H y ²H, o deuterio) tienen isótopos estables. La diferencia entre la razón isotópica de una muestra y la referencia VSMOW se expresa en partes por mil:

$$\delta=\left(\frac{R_{\text{sample}}}{R_{\text{VSMOW}}}-1\right)\times1{,}000\quad[‰]$$

El fraccionamiento de Rayleigh durante el transporte del vapor hacia los polos hace que los isótopos pesados se reduzcan en la precipitación a bajas temperaturas. En el interior antártico, la variación térmica se aproxima mediante:

$$\Delta T_{\text{surface}}\approx\alpha\,\Delta(\delta D)\quad(\alpha\approx0.12\sim0.16\,\text{K}/‰)$$

### 7.2 Ciclos orbitales y gases de efecto invernadero

El núcleo EPICA Dome C alcanza 3.270 metros y registra unos 800.000 años; el núcleo japonés Dome Fuji llega a 3.035 metros y unos 720.000 años. En los ciclos glacial-interglacial registrados, el CO₂ atmosférico osciló aproximadamente entre 180 y 280 ppm. Desde la revolución industrial ha superado los 420 ppm. Los registros reflejan ciclos de Milankovitch: excentricidad de unos 100.000 años, oblicuidad de 41.000 años y precesión de unos 23.000 y 19.000 años.

---

## 8. Cambio climático del siglo XXI y puntos críticos de la Antártida

El calentamiento del océano y la pérdida del apoyo de las plataformas pueden alterar la estabilidad de las capas de hielo.

### 8.1 Aguas profundas circumpolares cálidas (CDW) y fusión basal

Las aguas profundas circumpolares cálidas (CDW), con temperaturas aproximadas de 1–2 °C y más de 3 °C por encima del punto de congelación local, pueden entrar en la plataforma continental del mar de Amundsen y alcanzar la base de las plataformas de Thwaites y Pine Island. En algunos sectores, la fusión basal descrita llega a decenas de metros por año y puede debilitar el apoyo de los glaciares.

### 8.2 Inestabilidad de acantilados de hielo marinos (MICI)

La hipótesis MICI plantea que, tras el colapso de una plataforma, un acantilado de hielo expuesto de unos 1.000 metros podría superar la resistencia del material —estimada en el texto fuente en 1–2 MPa— y derrumbarse por gravedad. El texto menciona escenarios de más de un metro de subida del nivel del mar durante este siglo, pero tanto el mecanismo como esas proyecciones siguen siendo objeto de debate y no constituyen una predicción cierta.

---

## 9. Conclusión: la Antártida como espejo del sistema terrestre

La dinámica de las capas de hielo, los ecosistemas subglaciales, la formación de AABW y los registros de los núcleos de hielo conectan la Antártida con los océanos, el clima y el nivel global del mar. Observar y comprender el continente ayuda a estudiar la evolución del sistema terrestre y sus posibles consecuencias para las sociedades humanas.

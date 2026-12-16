---
title: "Fuentes hidrotermales de aguas profundas: quimiosíntesis, extremófilos e hipótesis sobre el origen de la vida"
slug: "deep-sea-hydrothermal-vent-ecosystem-chemosynthesis-guide"
date: 2026-10-12T14:40:00+09:00
lastmod: "2026-12-02T00:00:00+09:00"
author: "Kenji"
description: "Una introducción a la circulación hidrotermal, la quimiosíntesis, los organismos de las fuentes, las hipótesis sobre el origen de la vida, los océanos de lunas heladas y la conservación marina."
categories:
  - "Oceanography"
  - "Biochemistry"
  - "Earth Science"
  - "Astrobiology"
tags:
  - "Deep Sea"
  - "Hydrothermal Vents"
  - "Chemosynthesis"
  - "Origin of Life"
  - "Extremophiles"
  - "Astrobiology"
math: true
image: "eyecatch.jpg"
draft: false
---

La luz solar sostiene la producción primaria en muchos ecosistemas. Sin embargo, algunos ecosistemas hidrotermales de aguas profundas se basan en microorganismos que aprovechan la energía química. En 1977 se observaron fuentes hidrotermales y comunidades biológicas hasta entonces desconocidas cerca de las islas Galápagos, a unos 2.500 metros de profundidad.

El sumergible tripulado *Alvin* encontró fluidos calientes y animales agrupados alrededor de las fuentes en un fondo marino sin luz solar. Las fuentes que expulsan fluidos calientes con partículas minerales oscuras —los fumadores negros— se describieron por primera vez en 1979, en la dorsal del Pacífico Oriental. En las zonas donde los fluidos hidrotermales se mezclan con el agua marina también se congregan animales grandes, como los gusanos tubícolas.

El hallazgo mostró que la producción primaria independiente de la luz solar puede sostener algunos ecosistemas de aguas profundas. Los microorganismos obtienen energía de reacciones entre sustancias reducidas, como el sulfuro de hidrógeno o el hidrógeno, y aceptores de electrones adecuados; esa energía y el poder reductor pueden impulsar la fijación de dióxido de carbono. No todas las fuentes ni todos los organismos utilizan el mismo metabolismo. La relación de estos ambientes con el origen de la vida y la posible vida extraterrestre sigue siendo objeto de hipótesis e investigación.

Este artículo presenta la circulación hidrotermal, la quimiosíntesis, los organismos de las fuentes, varias hipótesis sobre el origen de la vida, la habitabilidad de las lunas heladas y la conservación de las profundidades marinas. Distingue las observaciones establecidas de las cuestiones que aún se están estudiando.

---

## 1. Geofísica y geología de la actividad hidrotermal profunda

### 1.1 Cómo funciona la circulación hidrotermal

Las fuentes hidrotermales se forman principalmente cerca de límites divergentes de placas, como las dorsales oceánicas y las cuencas de trasarco, donde el magma asciende hacia la corteza somera. El agua fría del mar se infiltra por fracturas, circula a través de rocas calientes y reacciona con ellas. Después, el fluido, menos denso, asciende de nuevo hacia el fondo marino. La profundidad de circulación, la temperatura, la presión y la composición del fluido varían según el lugar.

```mermaid
flowchart TD
    A[El agua fría se infiltra por fracturas de la corteza] --> B[Circula y se calienta cerca de rocas calientes]
    B --> C[Las reacciones agua-roca modifican la química del fluido]
    C --> D[Algunos fluidos incorporan metales y gases reducidos]
    D --> E[La flotabilidad hace ascender los fluidos]
    E --> F[Mezcla con agua marina más fría]
    F --> G[Precipitan minerales y se forman chimeneas en algunos lugares]
```

En muchos sistemas, el magnesio procedente del agua marina se elimina durante las reacciones con las rocas. Los fluidos calientes pueden volverse ácidos y transportar hierro, cobre, zinc, manganeso y otros elementos; también pueden contener gases como sulfuro de hidrógeno, metano o hidrógeno. Las proporciones dependen de la roca huésped y de las condiciones locales, por lo que el proceso no es idéntico en todas las fuentes.

### 1.2 Fumadores negros, fumadores blancos y sistemas alcalinos

Las fuentes varían en temperatura, composición química y contexto geológico. La tabla ofrece descripciones representativas, no límites universales para todos los campos hidrotermales.

| Característica | Fumador negro | Fumador blanco o flujo difuso | Sistema alcalino como Lost City |
| :--- | :--- | :--- | :--- |
| Temperatura | Los fluidos concentrados pueden alcanzar aproximadamente 300–400°C o más, según el lugar | Amplio intervalo; a menudo menor que el de los fluidos concentrados de los fumadores negros | Fluidos templados o calientes; la máxima temperatura observada en Lost City es de unos 90°C |
| pH | Algunos campos tienen fluidos ácidos | Varía según el fluido, los minerales y la mezcla | Alcalino; en Lost City se han medido valores de pH cercanos a 9–11 |
| Partículas y minerales | Partículas finas de sulfuros de hierro, cobre y zinc | Puede haber sílice, sulfatos y varios sulfuros | Son comunes los carbonatos y el hidróxido de magnesio; la química del fluido difiere de la de los sistemas volcánicos |
| Contexto geológico | A menudo asociado con actividad magmática y reacciones agua-roca | Depende del enfriamiento, la mezcla y la geología local | Suele relacionarse con la serpentinización de rocas ultramáficas |

Los sistemas alcalinos como Lost City se forman cuando el agua marina reacciona con rocas ultramáficas, mediante procesos como la serpentinización. Los fluidos ricos en hidrógeno y los desequilibrios químicos interesan a varias hipótesis sobre el origen de la vida. No hay pruebas de que la vida se originara allí ni se ha establecido un único escenario de origen.

---

## 2. Bioquímica de la quimiosíntesis

### 2.1 Fotosíntesis y quimiosíntesis

La fotosíntesis utiliza la energía de los fotones para impulsar reacciones que reducen el dióxido de carbono y producen materia orgánica. Cuando el agua aporta los electrones, se libera oxígeno. Algunas bacterias y arqueas, en cambio, obtienen energía de reacciones entre donantes de electrones —como sulfuro de hidrógeno, hidrógeno o metano— y aceptores como oxígeno, nitrato o sulfato. Los compuestos utilizados dependen del organismo y del ambiente. La energía y el poder reductor resultantes pueden impulsar la fijación de carbono.

```mermaid
graph LR
    subgraph Fotosíntesis
        Sun[Luz solar] --> Light[Fotosistemas]
        Water[H2O] -->|oxidación| O2[O2]
        Light --> ATP1[ATP y poder reductor]
        CO2a[CO2] --> Bio1[Materia orgánica]
    end
    subgraph Quimiosíntesis
        Donor[Donante de electrones reducido] --> Resp[Respiración y transferencia electrónica]
        Acceptor[Aceptor adecuado de electrones] --> Resp
        Resp --> ATP2[ATP y poder reductor]
        CO2b[CO2] --> Bio2[Materia orgánica]
    end
```

### 2.2 Ejemplos de metabolismo y termodinámica

Las siguientes son reacciones de oxidación-reducción simplificadas que algunos microorganismos pueden utilizar en ambientes hidrotermales. La energía libre real depende de las concentraciones, la temperatura, la presión y el pH; un valor único no representa todos los ambientes.

**Oxidación del sulfuro**

$$H_2S + 2O_2 \rightarrow SO_4^{2-} + 2H^+$$

$$2H_2S + O_2 \rightarrow 2S^0 + 2H_2O$$

Algunos microorganismos almacenan temporalmente azufre elemental y pueden oxidarlo después, según la especie y las condiciones. Entre los simbiontes de gusanos tubícolas y ciertas almejas hay bacterias oxidantes de azufre.

**Oxidación del hidrógeno y reducción del sulfato**

$$2H_2 + O_2 \rightarrow 2H_2O$$

En condiciones anóxicas, los microorganismos reductores de sulfato pueden utilizar hidrógeno como donante de electrones:

$$4H_2 + SO_4^{2-} + 2H^+ \rightarrow H_2S + 4H_2O$$

**Oxidación del metano**

Oxidación aerobia del metano:

$$CH_4 + 2O_2 \rightarrow CO_2 + 2H_2O$$

La oxidación anaerobia del metano (AOM) puede realizarse mediante comunidades microbianas que incluyen arqueas anaerobias oxidantes de metano (ANME) y bacterias reductoras de sulfato:

$$CH_4 + SO_4^{2-} \rightarrow HCO_3^- + HS^- + H_2O$$

### 2.3 Vías de fijación del carbono

Los microorganismos fijan carbono mediante varias vías conocidas, como el ciclo de Calvin-Benson, el ciclo inverso del ácido tricarboxílico (rTCA) y la vía de Wood-Ljungdahl. El diagrama muestra dos ejemplos, no una lista exhaustiva.

```mermaid
flowchart TD
    subgraph Ciclo de Calvin-Benson
        A[CO2] --> B[Fijación por Rubisco]
        B --> C[3-fosfoglicerato]
        C --> D[Consumo de ATP y NADPH]
        D --> E[Biomasa]
    end
    subgraph Ciclo rTCA
        F[CO2 e intermediarios del ciclo cítrico] --> G[Algunas reacciones ocurren en sentido inverso]
        G --> H[Se requieren enzimas y poder reductor]
        H --> I[Acetil-CoA y otros compuestos de carbono]
    end
```

El ciclo rTCA invierte algunas reacciones relacionadas con el ciclo del ácido cítrico para fijar carbono. Se encuentra en microorganismos de ambientes hidrotermales, pero los organismos que lo utilizan y sus necesidades energéticas varían. No se ha establecido que fuera la primera vía de fijación de carbono en la Tierra.

---

## 3. Organismos de las fuentes y simbiosis

### 3.1 *Riftia pachyptila* y sus bacterias simbiontes

El gusano tubícola *Riftia pachyptila* vive en agregaciones junto a algunas fuentes de la dorsal del Pacífico Oriental y puede alcanzar entre 1,5 y 2 metros de longitud. Los adultos no tienen boca, estómago, intestino ni ano. Un órgano especializado llamado trofosoma contiene bacterias simbiontes oxidantes de azufre dentro de sus células.

```mermaid
flowchart LR
    A[Pluma roja] -->|O2, H2S y carbono inorgánico| B[Transporte en la sangre]
    B --> C[Trofosoma y bacterias simbiontes]
    C --> D[Oxidación del azufre y fijación de carbono]
    D --> E[Compuestos orgánicos aprovechados por el hospedador]
```

Hemoglobinas extracelulares especializadas transportan oxígeno y sulfuro hasta los simbiontes. El sistema incluye varias hemoglobinas de distinto tamaño; se han descrito moléculas de aproximadamente 3,5 millones y 400.000 daltons. El oxígeno y el sulfuro pueden unirse a sitios diferentes. Esta adaptación facilita el suministro a los simbiontes y protege los tejidos del hospedador en este contexto; no vuelve inocuo al sulfuro de hidrógeno en general.

### 3.2 El caracol de pie escamoso

El caracol de pie escamoso (*Chrysomallon squamiferum*) se conoce en el campo hidrotermal de Kairei, situado en la dorsal del Índico Central. Tiene escamas en el pie, y su concha y sus escamas pueden contener minerales de sulfuro de hierro. El grado de mineralización depende en parte de las condiciones locales y de la disponibilidad de hierro.

```mermaid
classDiagram
    class ScalyFoot
    ScalyFoot : concha en capas con componentes orgánicos y minerales
    ScalyFoot : escamas en el pie
    ScalyFoot : el revestimiento mineralizado puede contener sulfuros de hierro
    ScalyFoot : la composición varía con la química local del fluido
```

Los investigadores estudian la estructura en capas de la concha y sus propiedades mecánicas. Ese interés no significa que ya exista una aplicación de ingeniería establecida.

### 3.3 Microorganismos hipertermófilos

Algunos ambientes hidrotermales albergan microorganismos que prosperan a temperaturas elevadas. Un récord de crecimiento a alta temperatura corresponde a la arquea *Methanopyrus kandleri* cepa 116, cuyo crecimiento se observó a 122°C bajo una presión de 20 MPa. El resultado se refiere a condiciones de cultivo específicas, no a la temperatura de todas las fuentes ni a la tolerancia térmica de todos los microorganismos.

| Área de adaptación | Ejemplos |
| :--- | :--- |
| Estabilidad de la membrana | En algunos grupos hay lípidos con enlaces éter y lípidos tetraéter |
| Estabilidad del ADN | En ciertos hipertermófilos, la girasa inversa contribuye al superenrollamiento positivo del ADN |
| Estabilidad de las proteínas | Diversos mecanismos, incluidas las chaperonas moleculares, varían según el organismo y la proteína |
| Solutos compatibles | Compuestos como el difosfoglicerato cíclico 2,3 y el mannosilglicerato pueden contribuir a estabilizar algunas proteínas o enzimas |

---

## 4. Hipótesis sobre el origen de la vida y las fuentes alcalinas

Aún no se sabe dónde ni mediante qué procesos se originó la vida. Se estudian varios ambientes posibles, desde aguas someras hasta sistemas hidrotermales de aguas profundas. La propuesta de Darwin de un “pequeño estanque cálido” y los experimentos de descarga eléctrica de Miller son hitos históricos de la química prebiótica, no explicaciones completas del origen de la vida.

La hipótesis de las fuentes alcalinas es uno de los escenarios desarrollados por investigadores como Michael Russell y Nick Lane. Examina si el hidrógeno, los gradientes químicos y las superficies minerales pudieron favorecer reacciones prebióticas. No constituye un consenso científico establecido.

```mermaid
flowchart TD
    A[Fluidos alcalinos ricos en H2 en algunas fuentes] --> B[Reacciones agua-roca y formación de minerales]
    C[La composición y el pH del océano primitivo son inciertos] --> B
    B --> D[Podrían formarse gradientes locales de pH y redox]
    D --> E[El uso de gradientes en barreras minerales es una hipótesis]
    E --> F[Los efectos prebióticos se estudian con modelos y experimentos]
    F --> G[La ruta hasta la vida sigue sin resolverse]
    G --> H[No hay pruebas directas que indiquen dónde comenzó la vida]
```

### 4.1 El gradiente de protones como hipótesis

Todas las células modernas conocidas aprovechan gradientes electroquímicos a través de sus membranas para producir ATP. Una expresión de la fuerza protón-motriz es:

$$\Delta p = \Delta \Psi - \frac{2.3 RT}{F} \Delta \text{pH}$$

En los sistemas modernos de serpentinización se observan fluidos con pH alto. Sin embargo, se conocen con incertidumbre el pH y la composición global del océano hadeano, por lo que no se pueden trasladar directamente a la Tierra primitiva los valores actuales del océano o de Lost City.

En el límite entre el fluido alcalino y el agua marina pudo formarse un gradiente químico, pero siguen en debate las condiciones del océano primitivo, la magnitud y duración del gradiente y la posibilidad de que la química temprana lo aprovechara. No se ha demostrado que en la Tierra primitiva persistiera un gradiente como el de las células actuales y que este impulsara el origen de la vida.

---

## 5. Astrobiología: la habitabilidad de los mundos oceánicos

Los sistemas hidrotermales terrestres sirven como referencia para estudiar la habitabilidad de mundos con poca luz solar. El calentamiento por mareas podría mantener océanos subterráneos en algunas lunas de Júpiter y Saturno, pero no se han confirmado allí fuentes hidrotermales ni ecosistemas en el fondo oceánico.

```mermaid
flowchart LR
    A[Fuerzas de marea] --> B[Posible calentamiento interno]
    B --> C[Calentamiento del interior rocoso]
    C --> D[Posibles reacciones entre agua y roca]
    D --> E[Observación remota de penachos y composición]
```

### 5.1 Encélado y Europa

- **Encélado:** La sonda *Cassini* de la NASA observó penachos cerca del polo sur y detectó sales, compuestos orgánicos e hidrógeno molecular. Las partículas finas de sílice y las mediciones de hidrógeno aportan varias líneas de evidencia que apoyan la existencia de reacciones entre agua y roca y de actividad hidrotermal en el fondo oceánico. Son observaciones indirectas: la nave no observó directamente ese fondo. Se desconocen la escala y la duración de la actividad, y no se ha detectado vida.
- **Europa:** Los indicios apuntan a un gran océano bajo una corteza de hielo, quizá con más del doble de agua que todos los océanos de la Tierra juntos. La misión *Europa Clipper* de la NASA se lanzó en 2024 y tiene previsto llegar a Júpiter en 2030. Realizará múltiples sobrevuelos para investigar si Europa tiene ambientes capaces de sustentar vida; no es una misión destinada a detectar vida.

---

## 6. Recursos minerales del fondo marino y conservación

Algunos campos hidrotermales contienen depósitos de sulfuros masivos del fondo marino (SMS), que pueden incluir cobre, plomo, zinc, oro y plata. Los tipos y las concentraciones de metales varían entre depósitos; esto no significa que todos los campos puedan explotarse de forma rentable.

```mermaid
flowchart TD
    A[Posible aprovechamiento de recursos marinos] --> B[Posible alteración del hábitat y resuspensión de sedimentos]
    B --> C[Posibles efectos sobre organismos y ecosistemas]
    A --> D[Valor económico potencial]
    D <-->|evaluación y protección| E[Normas de la ISA y marcos internacionales]
```

Los hábitats hidrotermales activos ocupan una pequeña parte del fondo marino, y la distribución y las comunidades biológicas varían entre regiones. La minería podría dañar hábitats y resuspender sedimentos, por lo que son importantes la evaluación de impacto y una gestión preventiva. Las actividades minerales en aguas internacionales se rigen por el marco de la Autoridad Internacional de los Fondos Marinos (ISA); en 2026, sus normas de explotación seguían en desarrollo. El Acuerdo BBNJ entró en vigor el 17 de enero de 2026. Ofrece un marco para conservar la biodiversidad marina fuera de las jurisdicciones nacionales y no sustituye las normas mineras de la ISA.

---

## 7. Exploración de aguas profundas e ingeniería de alta presión

La exploración hidrotermal y la toma de muestras requieren equipos diseñados para soportar la presión y operar con frío, oscuridad y fluidos localmente muy calientes. Las especificaciones dependen de cada vehículo.

```mermaid
flowchart TD
    P[Alta presión exterior] --> H[Casco de presión y materiales estructurales]
    C[Agua fría y oscuridad] --> L[Sistemas de iluminación e imagen]
    V[Fluido hidrotermal localmente caliente] --> M[Brazos manipuladores y herramientas de muestreo]
```

### 7.1 Cascos de presión

A 6.500 metros de profundidad, la presión ambiental es de aproximadamente 65 MPa. Algunos sumergibles tripulados utilizan cascos esféricos de aleación de titanio, como Ti-6Al-4V. El material, las dimensiones y la fabricación dependen del diseño del vehículo. La geometría esférica y la resistencia del material son importantes, pero no existe una única tolerancia de esfericidad aplicable a todos los sumergibles.

### 7.2 Espuma sintáctica

Los sumergibles deben compensar el peso de las baterías y del casco de presión y mantener una flotabilidad neutra. Algunos utilizan espuma sintáctica, un material compuesto con microesferas huecas de vidrio dentro de una matriz de resina. Su composición, densidad y resistencia a la presión se eligen para el vehículo y la profundidad de operación.

---

## 8. Zonación mineral y precipitación en chimeneas

Las chimeneas hidrotermales pueden presentar zonas de sulfuros, sulfatos y sílice. Su composición y distribución dependen de la roca huésped, la química del fluido, la temperatura, la mezcla con agua marina y la etapa de crecimiento. No hay una secuencia fija de capas que se aplique a todos los lugares.

```mermaid
classDiagram
    class Chimenea
    Chimenea : sulfuros internos como calcopirita o pirrotita, según el lugar
    Chimenea : pueden aparecer esfalerita o pirita en zonas intermedias
    Chimenea : anhidrita u otros sulfatos pueden formarse hacia el exterior
    Chimenea : sílice u óxidos de hierro y manganeso pueden formarse en ciertas condiciones
```

### 8.1 Precipitación de anhidrita

La solubilidad de la anhidrita ($CaSO_4$) varía con la temperatura, la salinidad y otras condiciones. Puede precipitar donde se mezclan el agua marina y el fluido hidrotermal. El lugar y la velocidad de precipitación dependen de la química local, por lo que no hay una temperatura universal ni el proceso ocurre siempre de forma instantánea.

$$Ca^{2+} + SO_4^{2-} \rightarrow CaSO_4$$

La anhidrita y los sulfuros pueden contribuir al crecimiento de las chimeneas. La composición y la estructura mineral registran la mezcla, el enfriamiento y los cambios a lo largo del tiempo, pero las chimeneas no son tubos metálicos uniformes.

---

## 9. Adaptaciones a la presión en microorganismos de aguas profundas

Los microorganismos del fondo marino soportan presiones hidrostáticas además de las condiciones de temperatura. La presión puede afectar equilibrios que implican cambios de volumen y modificar estructuras moleculares. Dentro de las células interactúan numerosas reacciones y efectos cinéticos; este principio por sí solo no permite predecir la respuesta de todos los organismos.

Para una reacción en equilibrio, la dependencia de la constante de equilibrio respecto a la presión, a temperatura constante, puede expresarse así:

$$\left(\frac{\partial \ln K}{\partial P}\right)_T = -\frac{\Delta V^\circ}{RT}$$

```mermaid
flowchart LR
    P[Aumento de la presión ambiental] --> M[Posibles efectos sobre la membrana]
    M --> L[Los lípidos pueden cambiar según la especie y las condiciones]
    P --> R[Posibles efectos sobre la función de las proteínas]
    R --> S[Los solutos compatibles pueden intervenir en algunos organismos]
    P --> C[Efectos en varias funciones celulares]
    C --> A[Respuesta según presión, temperatura y especie]
```

### 9.1 Lípidos de membrana

La presión elevada afecta las propiedades de las membranas y la función de las proteínas. En algunos microorganismos piezófilos se han descrito cambios en la proporción de ácidos grasos insaturados y en otros lípidos de membrana. Los mecanismos varían con la especie, la temperatura y la presión; ningún ácido graso explica por sí solo todas las adaptaciones a alta presión.

### 9.2 Piezolitos y estabilidad de las proteínas

En algunos peces de aguas profundas, solutos compatibles como el óxido de trimetilamina (TMAO) podrían amortiguar los efectos de la presión en las proteínas. Un estudio extrapoló la relación entre la concentración de TMAO y la profundidad para proponer un posible límite cercano a los 8.200 metros en algunos peces óseos. Es una hipótesis basada en una extrapolación, no un límite físico confirmado para todos los peces.

---

## 10. Enzimas extremófilas

Las enzimas de microorganismos adaptados a altas temperaturas, presiones o salinidad se utilizan en investigación y en algunas aplicaciones industriales. Sus propiedades y usos dependen de cada enzima; no todas las enzimas procedentes de las profundidades marinas están ampliamente comercializadas.

| Ejemplo | Origen o propiedad | Uso o contexto |
| :--- | :--- | :--- |
| ADN polimerasa KOD | *Thermococcus kodakarensis* KOD1, aislada de una solfatara costera de la isla Kodakara, prefectura de Kagoshima | Polimerasa termoestable con corrección de errores, usada en amplificación de ADN como PCR; el rendimiento depende del producto y de las condiciones de reacción |
| ADN polimerasa Pfu | *Pyrococcus furiosus*; tiene actividad de corrección de pruebas | PCR e investigación en biología molecular |
| Amilasas y pululanasas termoestables | Producidas por diversos microorganismos | Se estudian o utilizan en algunos procesos de conversión de almidones y carbohidratos |
| Proteasas y lipasas adaptadas a la presión | Hay ejemplos en microorganismos de aguas profundas | Las aplicaciones dependen de cada enzima y siguen en estudio |

Las polimerasas termoestables fueron importantes para hacer práctica la PCR y permiten análisis de ADN en investigación y diagnóstico. El uso y la precisión de cada enzima dependen del producto y de las condiciones de reacción.

---

## 11. Investigación hidrotermal cerca de Japón

Varias placas tectónicas interactúan en torno a Japón. Hay campos hidrotermales en regiones como la surco de Okinawa y el arco de Izu-Ogasawara, cuyas condiciones geológicas y químicas varían según el lugar.

```mermaid
flowchart TD
    O[Surco de Okinawa] --> S[Algunos campos interactúan con sedimentos gruesos]
    I[Arco de Izu-Ogasawara] --> V[Campos volcánicos e hidrotermales]
    K[Campo Kairei en la dorsal del Índico Central] --> B[Hábitats hidrotermales profundos]
    J[JAMSTEC y equipos de investigación] --> R[Prospección, muestreo y estudios geoquímicos]
```

### 11.1 Sistemas cubiertos por sedimentos en la surco de Okinawa

Algunos sistemas hidrotermales de la surco de Okinawa están cubiertos por sedimentos y presentan fluidos diferentes de los sistemas dominados por basaltos de dorsal oceánica. El espesor de los sedimentos y la composición del fluido varían según el lugar. Las reacciones con materia orgánica pueden aportar metano, amoníaco y otros compuestos a ciertos fluidos; sus concentraciones y la movilidad de los metales dependen de la geología local, por lo que no todos los componentes aumentan de forma uniforme.

### 11.2 Investigación sobre generación de electricidad

La generación de electricidad a partir de sistemas hidrotermales profundos sigue en fase de investigación. Estudios anteriores de JAMSTEC y otros grupos analizaron corrientes a través de chimeneas y pilas de combustible en entornos hidrotermales. En 2026 se informó de una prueba en el mar en la que electricidad obtenida del fluido hidrotermal de la surco de Okinawa alimentó luces LED submarinas. La operación a largo plazo, la potencia, los efectos ambientales y la viabilidad económica requieren más estudios.

---

## 12. Qué muestra la investigación de las fuentes hidrotermales

Las fuentes hidrotermales plantean preguntas fundamentales sobre la vida y permiten estudiar conjuntamente la geología, la química y la biología.

1. **Fuentes de energía:** Algunos ecosistemas pueden depender de reacciones químicas en lugar de una producción primaria impulsada directamente por la luz solar.
2. **Origen de la vida:** Las sustancias reducidas y los gradientes químicos generados por las reacciones agua-roca pudieron favorecer la química prebiótica. Los sistemas hidrotermales son una de varias hipótesis; no se ha demostrado que la vida comenzara allí.
3. **Búsqueda de vida más allá de la Tierra:** El estudio de los sistemas hidrotermales terrestres ofrece una referencia para evaluar la habitabilidad de las lunas heladas. No demuestra que exista vida extraterrestre ni garantiza que vaya a encontrarse.

---

## Referencias

- NOAA Ocean Service, [What is a hydrothermal vent?](https://oceanservice.noaa.gov/facts/vents.html)
- Hsu et al. (2015), [Ongoing hydrothermal activities within Enceladus](https://doi.org/10.1038/nature14262)
- Waite et al. (2017), [Cassini finds molecular hydrogen in the Enceladus plume](https://doi.org/10.1126/science.aai8703)
- Kelley et al. (2005), [A Serpentinite-Hosted Ecosystem: The Lost City Hydrothermal Field](https://doi.org/10.1126/science.1102556)
- Van Dover et al. (2018), [Scientific rationale and international obligations for protection of active hydrothermal vent ecosystems](https://doi.org/10.1126/science.aat2985)
- NASA, [Europa Clipper mission FAQ](https://science.nasa.gov/mission/europa-clipper/mission-faq/)
- International Seabed Authority, [Q&A on the ISA](https://isa.org.jm/faq-for-media/)
- MOL (2026), [LED lighting experiment powered by seafloor hydrothermal energy](https://www.mol.co.jp/en/pr/2026/26017.html)
- Takai et al. (2008), [Cell proliferation at 122°C under high-pressure cultivation](https://doi.org/10.1073/pnas.0712334105)
- Sun et al. (2020), [The Scaly-foot Snail genome and biomineralised armour](https://doi.org/10.1038/s41467-020-15522-3)
- Yancey et al. (2014), [Marine fish may be biochemically constrained from inhabiting the deepest ocean depths](https://doi.org/10.1073/pnas.1322003111)
- Cardoso et al. (2016), [Natural pH gradients in hydrothermal alkali vents and origin-of-life hypotheses](https://doi.org/10.1007/s00239-016-9756-6)
- JAMSTEC BISMAL, [Rimicaris kairei and the Kairei Field](https://www.godac.jamstec.go.jp/bismal/e/view/9000172)
- United Nations, [BBNJ Agreement](https://www.un.org/bbnjagreement/en)
- Zal et al. (1998), [S-Sulfohemoglobin and disulfide exchange: The mechanisms of sulfide binding by Riftia pachyptila hemoglobins](https://pmc.ncbi.nlm.nih.gov/articles/PMC21191/)
- Fukui et al. (2005), [Complete genome sequence of Thermococcus kodakaraensis KOD1](https://pmc.ncbi.nlm.nih.gov/articles/PMC551561/)

---
title: "¿Por qué la Tierra es un imán gigante?: Geomagnetismo, inversiones y teoría dínamo"
slug: "geomagnetism-dynamo-theory-magnetic-reversal-earth-core-physics"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
description: "La aguja de la brújula apuntando hacia el norte encierra uno de los mayores enigmas de la física planetaria: ¿cómo puede la Tierra mantener un campo magnético global si su interior está miles de grados por encima del punto de Curie de cualquier imán permanente? Desde el tratado De Magnete de William Gilbert hasta la magnetohidrodinámica (MHD), el ciclo alfa-omega, la congelación de líneas de campo de Alfvén, las inversiones registradas en el Chibaniense y el escudo protector de la magnetosfera frente al viento solar."
categories:
  - "Ciencias Naturales"
  - "Geofísica y Ciencias Planetarias"
  - "Electromagnetismo y Dinámica de Fluidos"
tags:
  - "Geomagnetismo"
  - "Teoría Dínamo"
  - "Magnetohidrodinámica"
  - "Inversión Magnética"
  - "Núcleo Externo"
  - "Chibaniense"
  - "Magnetosfera"
math: true
draft: false
---

Sostenga una brújula en su mano y observe cómo la aguja imantada oscila brevemente antes de fijar su rumbo invariable hacia el norte. Esta fuerza invisible ha guiado expediciones marítimas a través de los océanos y hoy calibra la orientación espacial de nuestros teléfonos. Damos por sentado que <strong>la Tierra es un imán colosal</strong>.

Sin embargo, la física de la materia condensada plantea una contradicción irreconciliable: <strong>¿cómo puede existir magnetismo en el abrasador corazón del planeta?</strong>

A menudo se representa la Tierra con una barra magnética en su centro. En realidad, la temperatura aumenta con la profundidad y se estima en torno a <strong>5.000–6.000 °C (unos 5.300–6.300 K) cerca del centro</strong>, comparable a la de la superficie del Sol. ([NASA](https://science.nasa.gov/svs/a-guide-to-cosmic-temperatures/))

Todo material ferromagnético (como el hierro metálico) posee una frontera térmica inmutable: la <strong>temperatura de Curie ($T_C$)</strong>, que para el hierro es de solo <strong>770 °C</strong>. Superado este umbral, la violencia del movimiento térmico destruye la alineación paralela de los espines electrónicos, haciendo desaparecer el ferromagnetismo.

El campo principal se genera mediante la geodinamo en el núcleo externo líquido y conductor. Las rocas magnetizadas de la litosfera también producen anomalías locales; la profundidad a la que conservan su magnetización varía según el flujo térmico y los minerales presentes.

¿Cómo genera la Tierra su magnetismo y por qué los polos se han <strong>invertido cientos de veces</strong> a lo largo de las eras geológicas?

```mermaid
flowchart TD
    subgraph GEODYNAMO_ES ["Arquitectura Física del Geodínamo Terrestre"]
        direction TB
        HEAT["Fuentes de Energía Térmica y Química\n- Calor residual de acreción planetaria\n- Calor latente de cristalización del núcleo interno\n- Flotabilidad por expulsión de elementos ligeros"]
        
        OUTER_CORE["Núcleo Externo Líquido\n- Profundidad: 2.900 a 5.150 km\n- Aleación metálica hierro-níquel fundida\n- Conductividad eléctrica σ ~ 10^6 S/m\n- ¡Viscosidad tan fluida como el agua!"]
        
        ROTATION["Rotación Planetaria y Fuerza de Coriolis\n- Alinea las columnas convectivas en vórtices de Taylor\n- Introduce helicidad cinética en el fluido"]
        
        MHD_ENGINE["Bucle Dínamo Magnetohidrodinámico (MHD)\n- Ecuación de inducción: ∂B/∂t = ∇ × (u × B) + η ∇^2 B\n- Efecto ω: Cizallamiento diferencial estira el campo en anillos toroidales\n- Efecto α: Remolinos helicoidales regeneran el dipolo norte-sur"]
        
        SHIELD["Escudo Espacial: La Magnetosfera\n- Desviación del plasma del viento solar por fuerza de Lorentz\n- Cinturones de radiación de Van Allen y auroras polares"]

        HEAT --> OUTER_CORE
        OUTER_CORE --> ROTATION
        ROTATION --> MHD_ENGINE
        MHD_ENGINE --> SHIELD
    end
```

---

## 1. La caída del imán permanente: Gilbert y la barrera de Curie

En 1600, <strong>William Gilbert</strong> publicó *De Magnete*, y usó una esfera de magnetita (*terrella*) para apoyar la idea de que la Tierra se comporta como un gran imán.

En 1895, <strong>Pierre Curie</strong> mostró que el hierro pierde su magnetización espontánea por encima de 770 °C. El campo principal se genera por el movimiento del metal conductor en el núcleo externo; las rocas de la corteza también contribuyen con anomalías locales.

---

## 2. El núcleo externo: Un océano de hierro tan fluido como el agua

La sismología moderna ha determinado la estructura interna:
- <strong>Núcleo interno sólido</strong> (5.150 a 6.371 km): Esfera metálica cristalizada por la colosal presión;
- <strong>Núcleo externo líquido</strong> (2.900 a 5.150 km): Capa fundida de 2.260 km de espesor.

A más de un millón de atmósferas, el hierro fundido posee una viscosidad de apenas $10^{-6} \, \text{m}^2/\text{s}$, <strong>prácticamente idéntica a la del agua líquida</strong>. El núcleo externo es un turbulento océano metálico ultraconductor en incesante agitación.


La comparación con el agua es aproximada: $10^{-6}\,\mathrm{m^2/s}$ es una estimación de la viscosidad cinemática molecular, no una medición directa en el núcleo. El transporte efectivo por turbulencia puede diferir.
---

## 3. Magnetohidrodinámica y el dínamo autoexcitado

El movimiento de fluidos conductores genera el <strong>geodínamo</strong>, gobernado por la <strong>ecuación de inducción</strong>:

$$\frac{\partial \mathbf{B}}{\partial t} = \nabla \times (\mathbf{u} \times \mathbf{B}) + \eta \nabla^2 \mathbf{B}$$

donde $\eta = \frac{1}{\mu_0 \sigma}$ representa la difusividad magnética.

Sin fluidos en movimiento, el campo magnético terrestre se disiparía por resistencia eléctrica en unos <strong>20.000 años</strong>. Con un número de Reynolds magnético $R_m \sim 100 \text{ a } 1000 \gg 1$, rige el <strong>teorema de las líneas congeladas de Alfvén</strong>: las líneas de fuerza magnética viajan atrapadas por el fluido, estirándose y amplificándose continuamente.


Los aproximadamente 20.000 años son una estimación del tiempo de decaimiento libre bajo ciertos valores de conductividad y escala terrestre. La amplificación inductiva depende del flujo y de las condiciones de contorno; el movimiento por sí solo no garantiza un dinamo autosostenido.
---

## 4. El ciclo $\alpha$-$\omega$: La fuerza motriz de la rotación

El teorema de Cowling demuestra que un flujo puramente simétrico no puede mantener un dínamo. La rotación terrestre induce corrientes helicoidales tridimensionales:

```mermaid
flowchart LR
    subgraph DYNAMO_ES ["Ciclo de Retroalimentación Dínamo α-ω"]
        direction TB
        POL_ES["Campo Poloidal Dipolar (Norte-Sur)"] -->|Rotación Diferencial| TOR_ES["Efecto ω: Estiramiento azimutal en un intenso campo toroidal interno (Este-Oeste)"]
        TOR_ES -->|Convección Térmica + Fuerza de Coriolis| HELIX_ES["Columnas Helicoidales de Taylor"]
        HELIX_ES -->|Efecto α: Torsión y regeneración dipolar| POL_ES
    end
```

1. <strong>Efecto $\omega$:</strong> La rotación diferencial enrolla las líneas poloidales norte-sur, generando un potente <strong>campo toroidal</strong> interno de cientos de gauss.
2. <strong>Efecto $\alpha$:</strong> El calor del núcleo interno genera penachos ascendentes que la <strong>fuerza de Coriolis</strong> retuerce en vórtices helicoidales (<strong>columnas de Taylor</strong>). Estos remolinos retuercen el campo toroidal en bucles verticales, reconstruyendo el <strong>campo dipolar poloidal</strong>.


El ciclo α–ω es un esquema conceptual de la teoría de campo medio. El flujo y el campo reales del núcleo son tridimensionales y más complejos; la fuerza de Coriolis no gira simplemente cada línea de campo un ángulo fijo de 90°. Se estudian varios mecanismos del dinamo y su importancia relativa sigue siendo un tema de investigación.
---

## 5. El registro geológico: Inversiones magnéticas y el Chibaniense

Al enfriarse la lava por debajo del punto de Curie, los minerales magnéticos sellan la orientación del campo terrestre en ese momento (<strong>magnetización termorremanente</strong>).

En 1906, Bernard Brunhes describió lavas de Francia cuya magnetización tenía sentido opuesto al campo actual. En 1929, el geofísico japonés <strong>Motonori Matsuyama</strong> estudió rocas volcánicas más antiguas y concluyó que el campo terrestre había tenido polaridad inversa a comienzos del Cuaternario. Esto no demuestra que las inversiones sigan una periodicidad fija. La época entre hace 774.000 y 2,58 millones de años se bautizó como <strong>Época de Matsuyama</strong>. El patrón de bandas magnéticas simétricas en los fondos marinos demostró la tectónica de placas.

En 2020, la IUGS ratificó el piso <strong>Chibaniense (Chibanian)</strong>: una sección en Chiba (Japón) que registra con asombrosa resolución geológica la última inversión de polaridad (límite Matuyama-Brunhes hace 774.000 años).

---

## 6. Simulaciones del caos magnético

En 1995, Glatzmaier y Roberts publicaron una simulación tridimensional y autoconsistente del geodínamo que mantuvo un campo magnético durante más de 40.000 años y produjo una inversión. El modelo muestra que una inversión puede ocurrir sin un desencadenante externo; no demuestra que las inversiones sean inevitables ni que todas sigan ese mismo mecanismo.

---

## 7. El escudo espacial de la vida

El campo magnético terrestre modifica la interacción del viento solar con la atmósfera superior y forma la <strong>magnetosfera</strong>. Para una partícula de carga $q$ y velocidad $\mathbf{v}$, la fuerza de Lorentz es $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$. Algunas partículas quedan atrapadas en los <strong>cinturones de Van Allen</strong>; las partículas que llegan a las regiones polares contribuyen a las <strong>auroras</strong>. La posición de la magnetopausa varía con las condiciones del viento solar.

En <strong>Marte</strong> no existe un campo magnético intrínseco global como el de la Tierra. Las mediciones de MAVEN indican que el viento solar y la radiación solar contribuyen a la pérdida de gases atmosféricos, aunque la evolución de la atmósfera tiene varias causas. No se puede afirmar que el viento solar arrastrara directamente los océanos marcianos: parte del agua podría permanecer congelada o bajo la superficie.

Ese océano de hierro líquido que hierve en las profundidades de la Tierra es el guardián silencioso de la vida en nuestro planeta.


---

## 8. Comparación de planetas y lunas

La comparación muestra que una dinamo no depende de una sola condición. Mercurio tiene un campo global débil. Marte no tiene hoy un campo global, pero partes de su corteza conservan la magnetización de un campo antiguo. Júpiter posee un campo propio intenso y Ganímedes es la única luna conocida con campo magnético propio.

Venus tampoco tiene actualmente un campo global propio como el terrestre. Su rotación lenta, por sí sola, no explica esa ausencia. Se han propuesto varias posibilidades, relacionadas con el crecimiento del núcleo interno, el flujo de calor a través del manto y la historia de formación del planeta; la cuestión sigue abierta.

## 9. Cambios actuales y anomalía del Atlántico Sur

Desde que comenzaron las mediciones en la década de 1830, la intensidad media del campo en la superficie terrestre ha disminuido cerca de un 10 %. El campo también puede variar sin invertirse, por lo que esta disminución no demuestra que una inversión sea inminente. Los intervalos entre inversiones son irregulares.

La anomalía del Atlántico Sur (SAA) es una región de campo más débil sobre partes de Sudamérica y del Atlántico Sur. Los satélites que la atraviesan pueden afrontar mayores riesgos de radiación para sus instrumentos, pero sus cambios no prueban que haya comenzado una inversión. Las observaciones de NASA muestran que su forma cambia y que aparecen dos zonas débiles.

Según el registro geológico, una inversión suele durar de cientos a miles de años. El campo actual, por sí solo, no permite predecir cuándo ocurrirá la próxima. El campo magnético es un factor de la interacción de la Tierra con el entorno espacial, pero no es el único que afecta a la atmósfera o a la vida.

Fuentes: [USGS](https://www.usgs.gov/faqs/are-we-about-have-a-magnetic-reversal) · [NASA: anomalía del Atlántico Sur](https://science.nasa.gov/svs/south-atlantic-anomaly-2015-through-2025/) · [NASA: estudio de Venus](https://science.nasa.gov/wp-content/uploads/2023/11/venus-flagship-mission.pdf)

## Conclusión: un campo terrestre cambiante

El campo que orienta una brújula no es un imán permanente e inmutable. Se genera por el movimiento de fluido conductor en el núcleo externo líquido y cambia con el tiempo. La magnetización conservada en las rocas registra parte de esa historia.

El geomagnetismo conecta el interior de un planeta con su entorno espacial. Para comprenderlo hay que combinar observaciones, registros geológicos y modelos físicos, distinguiendo las pruebas firmes de las cuestiones abiertas.

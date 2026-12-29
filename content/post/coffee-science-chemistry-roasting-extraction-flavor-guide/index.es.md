---
title: "La Ciencia del Café: Fermentación, Termodinámica del Tueste, Hidrodinámica de Extracción y Química de Aromas"
slug: "coffee-science-chemistry-roasting-extraction-flavor-guide"
date: 2026-10-14T00:30:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags:
  - "Ciencia del café"
  - "Química orgánica"
  - "Mecánica de fluidos"
  - "Termodinámica"
  - "Ingeniería de alimentos"
  - "Ciencia sensorial"
categories:
  - "Química y Física"
  - "Ciencia de Alimentos"
description: "Tratado científico exhaustivo sobre el café: morfología del fruto, microbiología de la fermentación, pirólisis del tueste, dinámica de fluidos de lecho poroso (Darcy), TDS y química del agua SCA."
---

---
Una taza de café refleja cambios biológicos, de procesamiento, térmicos, químicos y sensoriales. Los modelos de transferencia de calor, flujo y difusión ayudan a describir algunos procesos, pero simplifican un sistema que también depende del café, el tueste, el agua, el equipo y el método de preparación.

```mermaid
flowchart TD
 A[Café verde y sus precursores] --> B[Procesamiento y fermentación]
 B --> C[Tueste y reacciones químicas]
 C --> D[Molienda y flujo poroso]
 D --> E[Extracción y composición del agua]
 E --> F[Olfato, gusto y sensación en boca]
```

---

### 1. Estructura de la cereza y composición del grano

#### 1.1 Capas de la cereza de café

La cereza de café está formada por tejidos que cambian durante la maduración y el procesamiento:

1. **Exocarpio:** piel exterior del fruto.
2. **Mesocarpio:** pulpa con agua, azúcares y ácidos orgánicos.
3. **Mucílago:** capa rica en pectinas que rodea las semillas.
4. **Endocarpio (pergamino):** cubierta protectora de la semilla.
5. **Película plateada:** cubierta fina que puede desprenderse parcialmente durante el tueste.
6. **Endospermo:** semilla que, tras el procesamiento y secado, se comercializa como café verde.

```mermaid
flowchart TD
 A[Exocarpio] --> B[Mesocarpio]
 B --> C[Mucílago]
 C --> D[Endocarpio: pergamino]
 D --> E[Película plateada]
 E --> F[Endospermo: grano de café]
```

#### 1.2 Comparación general entre arábica y canephora (robusta)

*Coffea arabica* y *Coffea canephora* (comercializada como robusta) difieren en genética y composición promedio. Los rangos siguientes son aproximados y publicados para café verde; varían según variedad, origen, cosecha y método analítico, y no permiten predecir por sí solos el sabor de una taza.

| Componente (aprox. % de materia seca) | Arábica | Canephora/robusta |
| :--- | :---: | :---: |
| Dotación cromosómica | 2n = 4x = 44 | 2n = 2x = 22 |
| Sacarosa | aprox. 6–9 | aprox. 3–7 |
| Cafeína | aprox. 0,8–1,4 | aprox. 1,7–4,0 |
| Ácidos clorogénicos | aprox. 6,7–9,2 | aprox. 7,1–12,1 |
| Trigonelina | aprox. 0,6–1,2 | aprox. 0,3–0,9 |

En promedio, canephora suele contener más cafeína y ácidos clorogénicos, mientras que arábica suele presentar más sacarosa y trigonelina. Son tendencias, no reglas para cada lote. [Revisión sobre la composición del café verde](https://www.mdpi.com/2078-1547/7/2/19).

---

### 2. Procesamiento y fermentación microbiana

#### 2.1 Proceso lavado: degradación de pectinas

En el proceso lavado se retira la pulpa y parte del mucílago. Enzimas como la pectina metilesterasa (PME) y la poligalacturonasa (PG) intervienen en la degradación de estructuras pécticas. Las reacciones se esquematizan así:

$$\text{Pectina metilada}\xrightarrow{\text{PME}}\text{ácido péctico}+\text{metanol}$$

$$\text{Ácido péctico}\xrightarrow{\text{PG}}\text{cadenas más cortas de galacturonano (más solubles)}$$

Las especies microbianas, la duración y el perfil en taza varían entre lotes y productores; las especies y sabores descritos son ejemplos, no características obligatorias de todo café lavado.

#### 2.2 Proceso natural: secado y transferencia de sustancias

En el proceso natural, las cerezas se secan con la pulpa antes de extraer la semilla. El ritmo de secado depende del clima, el grosor de la capa, la ventilación y el volteo. Durante el proceso pueden desplazarse agua y sustancias solubles dentro del fruto, y los microorganismos pueden transformar algunos sustratos. El grado de transferencia varía; este método no garantiza un sabor frutal ni un cuerpo determinados.

#### 2.3 Fermentación anaerobia controlada

En un recipiente cerrado se limita el intercambio de oxígeno. Levaduras y bacterias pueden transformar azúcares en ácidos y compuestos volátiles. Un ejemplo simplificado de formación de lactato a partir de glucosa es:

$$\text{C}_6\text{H}_{12}\text{O}_6\xrightarrow{\text{glucólisis}}2\,\text{CH}_3\text{COCOO}^-+2\,\text{H}^+\xrightarrow{\text{LDH}}2\,\text{CH}_3\text{CH(OH)COO}^-\quad(\text{lactato})$$

La ecuación ilustra una vía y no describe todas las fermentaciones. Temperatura, duración, pH, higiene, oxígeno y materia prima influyen en el resultado; el proceso anaerobio no garantiza notas sensoriales concretas.

```mermaid
flowchart LR
 A[Azúcares y otros sustratos] --> B[Actividad microbiana]
 B --> C[Ácidos y compuestos volátiles]
 B --> D[Cambios de calor, pH y gases]
 C --> E[Secado y desarrollo del grano]
 D --> E
```

---

### 3. Ingeniería del tueste y transferencia de calor

#### 3.1 Modos de transferencia de calor

Durante el tueste, el calor llega al grano por contacto, convección y radiación. Un balance simplificado es:

$$\dot{Q}_{\text{total}}=\dot{Q}_{\text{conducción}}+\dot{Q}_{\text{convección}}+\dot{Q}_{\text{radiación}}$$

$$\dot{Q}_{\text{conducción}}=h_{\text{contacto}}A_{\text{contacto}}(T_{\text{tambor}}-T_{\text{grano}})$$

$$\dot{Q}_{\text{convección}}=h_{\text{convección}}A_{\text{grano}}(T_{\text{aire}}-T_{\text{grano}})$$

$$\dot{Q}_{\text{radiación}}=\sigma\epsilon_{\text{grano}}A_{\text{grano}}(T_{\text{pared}}^4-T_{\text{grano}}^4)$$

La contribución relativa de cada modo depende del diseño del tostador, el flujo de aire, el tamaño del lote y el método de medición.

#### 3.2 Conducción interna y primer crack

Una aproximación esférica simplificada para la temperatura radial dentro del grano es:

$$\rho(t)c_p(T)\frac{\partial T}{\partial t}=\frac{1}{r^2}\frac{\partial}{\partial r}\left(k(T)r^2\frac{\partial T}{\partial r}\right)+\dot{q}_{\text{reacción}}(T)$$

Durante el tueste el grano pierde agua, genera gases y cambia su estructura porosa. El ablandamiento de los componentes de la pared celular se describe a veces como una transición vítrea, pero no existe una temperatura única independiente de la humedad, la composición y el método de medición. El primer crack se refiere a eventos acústicos asociados con cambios estructurales; la temperatura y el momento varían entre granos y tostadores. [Estudio sobre porosidad y propiedades termofísicas durante el tueste](https://doi.org/10.1016/j.jfoodeng.2024.112096).

#### 3.3 RoR y DTR

La tasa de ascenso (RoR) describe la derivada temporal de una curva de temperatura medida:

$$\text{RoR}=\frac{\mathrm{d}T_b}{\mathrm{d}t}\quad[^\circ\mathrm{C/min}]$$

La proporción de tiempo de desarrollo (DTR) es la fracción del tueste transcurrida después del primer crack:

$$\text{DTR}=\frac{t_{\text{total}}-t_{\text{primer crack}}}{t_{\text{total}}}\times100\quad[\%]$$

Estas métricas ayudan a describir y comparar perfiles, pero ninguna predice por sí sola la calidad sensorial.

```mermaid
flowchart LR
 A[Pérdida de humedad] --> B[Reacciones y cambios estructurales]
 B --> C[Primer crack: eventos acústicos]
 C --> D[Desarrollo hasta la descarga]
 D --> E[El resultado también depende del grano y el perfil]
```

---

### 4. Reacciones químicas durante el tueste

#### 4.1 Reacción de Maillard y degradación de Strecker

En la reacción de Maillard participan azúcares reductores y compuestos amino. La degradación de Strecker puede formar aldehídos a partir de aminoácidos. La siguiente ecuación es esquemática y no representa un balance completo:

$$\text{R-CH(NH}_2\text{)COOH}+\text{R'-CO-CO-R''}\longrightarrow\text{R-CHO}+\text{CO}_2+\text{R-CH(NH}_2\text{)-CO-R''}$$

Los productos dependen de los precursores, el tiempo, la temperatura y la actividad del agua.

#### 4.2 Caramelización y transformación de azúcares

A temperaturas elevadas los azúcares sufren distintas transformaciones térmicas. Los productos dependen del tiempo, la temperatura, el agua disponible y la matriz del grano. Los aromas caramelizados no se deben a un único compuesto ni a una temperatura fija.

#### 4.3 Ácidos clorogénicos y amargor

Los ácidos clorogénicos se transforman durante el tueste y pueden formar lactonas y otros productos de degradación. Contribuyen al amargor, pero la percepción de amargor y astringencia tiene varias causas. Las temperaturas que se asocian a estas transformaciones son aproximadas y dependen del café y del perfil de tueste; no son umbrales universales.

```mermaid
flowchart TD
 A[Azúcares y compuestos amino] --> B[Reacciones de Maillard y Strecker]
 C[Azúcares] --> D[Caramelización y degradación]
 E[Ácidos clorogénicos] --> F[Lactonas y otros productos]
 B --> G[Perfil complejo de aroma y sabor]
 D --> G
 F --> G
```

---

### 5. Molienda y flujo en medios porosos

#### 5.1 Distribución de tamaños de partícula

La molienda produce partículas de distintos tamaños. Las partículas finas tienen más superficie en relación con su masa; las gruesas presentan otras distancias de transporte. La distribución depende del molino, su ajuste, el grano y el método de medición: no siempre es bimodal.

```mermaid
flowchart LR
 A[Grano de café] --> B[Molienda]
 B --> C[Partículas gruesas: trayectos mayores]
 B --> D[Partículas finas: mayor superficie específica]
 C --> E[Extracción conjunta en el lecho]
 D --> E
```

#### 5.2 Ley de Darcy y relación de Kozeny-Carman

En condiciones simplificadas, la ley de Darcy describe el flujo a través de un lecho poroso:

$$Q=\frac{-k_pA}{\mu}\frac{\Delta P}{L}$$

Una relación idealizada para la permeabilidad es:

$$k_p=\frac{\epsilon^3}{K_{\text{CK}}S_v^2(1-\epsilon)^2}$$

El lecho real es heterogéneo: estas ecuaciones son modelos, no una predicción exacta de cada preparación.

#### 5.3 Canales de flujo y extracción desigual

Las grietas, la distribución irregular del café y las diferencias locales de densidad pueden crear trayectorias con distinta resistencia hidráulica. Estos efectos pueden reducir la uniformidad de la extracción, aunque su magnitud depende de la molienda, la dosis y el flujo.

```mermaid
flowchart LR
 A[Distribución irregular o grieta] --> B[Diferencias locales de resistencia]
 B --> C[Trayectorias de flujo distintas]
 C --> D[Contacto desigual con el agua]
```

---

### 6. Extracción y transferencia de masa

#### 6.1 Difusión interna según la segunda ley de Fick

Un modelo simplificado de difusión radial en una partícula esférica es:

$$\frac{\partial C}{\partial t}=D_{\text{eff}}\left(\frac{\partial^2C}{\partial r^2}+\frac{2}{r}\frac{\partial C}{\partial r}\right)$$

La difusividad efectiva puede resumir la porosidad, la constricción y la tortuosidad del trayecto:

$$D_{\text{eff}}=D_0\frac{\epsilon_pK_c}{\tau}$$

Para soluciones diluidas, la relación de Stokes-Einstein expresa la dependencia de la difusión con la temperatura, la viscosidad y el tamaño hidrodinámico:

$$D_0=\frac{k_BT}{6\pi\mu r_H}$$

Estos modelos simplifican la estructura del grano y la composición cambiante de la bebida.

#### 6.2 Cinética de los compuestos extraídos

La solubilidad, el tamaño molecular, la temperatura, el flujo y la estructura de las partículas influyen en el paso de los compuestos a la bebida. No existe una secuencia temporal estricta que prediga el resultado sensorial de toda preparación.

```mermaid
flowchart LR
 A[El agua moja las partículas] --> B[Se disuelven sustancias accesibles]
 B --> C[Difusión desde el interior]
 C --> D[Tiempo, temperatura y flujo modifican el perfil]
```

---

### 7. Medición: TDS y rendimiento de extracción

#### 7.1 Sólidos disueltos y refractometría

TDS estima la proporción de sólidos disueltos en la bebida. Como fracción másica se expresa de forma simplificada así:

$$\text{TDS}=\frac{M_{\text{solutos}}}{M_{\text{bebida}}}\times100\quad[\%]$$

Un refractómetro estima la concentración a partir del comportamiento de la luz; el resultado depende de la calibración y de la temperatura de la muestra:

$$n_{\text{líquido}}=n_{\text{prisma}}\sin\theta_c$$

#### 7.2 Definición matemática del rendimiento de extracción (EY)

El rendimiento estima qué proporción de la dosis seca de café pasó a la bebida como material disuelto:

$$\text{EY}=\frac{M_{\text{bebida}}\times\text{TDS}}{M_{\text{dosis}}}\quad[\%]$$

Los rangos de referencia pueden ayudar a comparar recetas, pero no son un óptimo universal ni garantizan una preferencia sensorial.

```mermaid
flowchart TD
 A[Dosis y agua] --> B[Preparar y mezclar la muestra]
 B --> C[Medir TDS con equipo calibrado]
 C --> D[Calcular EY a partir de masa y dosis]
 D --> E[Probar el resultado según el método]
```

---

### 8. Química del agua y equilibrio ácido-base

#### 8.1 Calcio, magnesio y compuestos del café

Los minerales disueltos pueden influir en las interacciones y la extracción. El efecto depende de la concentración, la composición total del agua, el café y el método. Reglas simplificadas como «magnesio para aroma y calcio para cuerpo» no son universales.

#### 8.2 Bicarbonato como tampón

El bicarbonato puede reaccionar con ácidos y amortiguar cambios de pH. Una ecuación simplificada es:

$$\text{HCO}_3^-+\text{H}_3\text{O}^+\rightleftharpoons\text{H}_2\text{CO}_3+\text{H}_2\text{O}\rightleftharpoons2\,\text{H}_2\text{O}+\text{CO}_2\uparrow$$

La acidez percibida depende del agua, el café y la preparación en conjunto.

#### 8.3 Recomendaciones históricas de agua de SCA

Las recomendaciones publicadas corresponden a una edición y no deben presentarse como un óptimo químico atemporal. Una especificación histórica de la Specialty Coffee Association of America (SCAA) de 2009 indicaba TDS de 75–250 mg/L (objetivo 150 mg/L), dureza de calcio de 17–85 mg/L (objetivo 68 mg/L), alcalinidad cercana a 40 mg/L como CaCO₃ y pH de 6,5–7,5 (objetivo 7,0). Antes de aplicar un estándar formal, debe consultarse la versión vigente. [Documento histórico de calidad del agua de 2009](https://static1.squarespace.com/static/587af1d4db29d69a1a226b95/t/62d5e2682f806f1ecf0501d4/1658184296410/SCAE%2Bwater-standards.pdf).

```mermaid
flowchart TD
 A[Agua de preparación] --> B[Calcio y magnesio: interacciones]
 A --> C[Bicarbonato: capacidad tampón]
 B --> D[Composición total]
 C --> D
 D --> E[Extracción y percepción dependen también del café y el método]
```

---

### 9. Compuestos aromáticos y percepción sensorial

#### 9.1 Compuestos volátiles y umbrales olfativos

El impacto aromático depende de la concentración, el umbral y la matriz de medición. Los siguientes valores aproximados en aire aparecen en revisiones; pueden variar según la fuente y el método.

| Compuesto | Descripción aromática frecuente | Umbral aproximado en aire |
| :--- | :--- | :---: |
| 2-furfuriltiol | café tostado, nota azufrada | 0,01–0,02 ng/L |
| 2-etil-3,5-dimetilpirazina | tostado, frutos secos | 0,007–0,014 ng/L |
| 3-metilbutanal | malta, fruta | 2–4 ng/L |
| 4-vinilguayacol | especiado, clavo | 0,4–0,8 ng/L |

Los umbrales por sí solos no miden la calidad ni la frescura globales. [Revisión de aromas del café y umbrales olfativos](https://pmc.ncbi.nlm.nih.gov/articles/PMC8346979/). Un estudio relaciona cambios del 2-furfuriltiol con reacciones durante el almacenamiento, pero su pérdida no explica por sí sola todos los cambios de frescura. [Estudio sobre tioles y melanoidinas](https://pubmed.ncbi.nlm.nih.gov/11782201/).

#### 9.2 Vías ortonasal y retronasal

La percepción ortonasal ocurre al inhalar el aroma de la taza. La percepción retronasal ocurre cuando los compuestos volátiles pasan de la boca hacia la cavidad nasal al beber y tragar. El cerebro integra olfato, gusto y sensación en boca para formar la experiencia del sabor.

```mermaid
flowchart LR
 A[Café en la taza] --> B[Olfato ortonasal]
 A --> C[Gusto y sensación en boca]
 C --> D[Olfato retronasal al beber]
 B --> E[Integración sensorial]
 D --> E
 C --> E
```

#### 9.3 La rueda de sabores WCR/SCA

La Coffee Taster's Flavor Wheel, desarrollada en colaboración entre World Coffee Research y la Specialty Coffee Association en 2016, ofrece un vocabulario compartido para describir impresiones sensoriales. Es una herramienta de comunicación y calibración; no mide el sabor ni convierte una impresión subjetiva en un hecho químico. [Página oficial de la rueda de sabores de SCA](https://sca.coffee/store/flavor-wheel).

---

### 10. Conclusión: interacción de física y química

Las características de una taza surgen de procesos biológicos, microbianos, térmicos, químicos y sensoriales que se relacionan entre sí. Las ecuaciones y mediciones ayudan a describir algunos procesos, pero no sustituyen la diversidad del café ni la degustación y las preferencias de las personas.

## Referencias y lecturas adicionales

- [Composición del café verde y diferencias entre variedades](https://www.mdpi.com/2078-1547/7/2/19)
- [Revisión sobre fermentación y microorganismos del café](https://doi.org/10.1016/J.AFRES.2022.100253)
- [Cambios de ácidos clorogénicos durante el tueste](https://pubs.acs.org/doi/10.1021/jf102110u)
- [Modelo de extracción del café, Universidad de California en Davis](https://escholarship.org/uc/item/8cd8n7j8)
- [Porosidad y propiedades termofísicas del grano durante el tueste](https://doi.org/10.1016/j.jfoodeng.2024.112096)

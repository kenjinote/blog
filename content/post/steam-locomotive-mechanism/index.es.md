---
title: "Cómo funcionan las locomotoras de vapor: Símbolo de la Revolución Industrial"
description: "Cómo trabajan juntos la caldera, los cilindros, las ruedas motrices y la distribución de una locomotora de vapor."
slug: steam-locomotive-mechanism
categories: ["technology", "history"]
tags: ["tech", "history", "steam-engine", "locomotive"]
date: 2026-10-01T21:47:14+09:00
image: eyecatch.jpg
---

Una locomotora de vapor convierte la energía química del combustible en calor y presión del vapor, y usa pistones y bielas para girar las ruedas. Se presenta de forma simplificada una caldera pirotubular y una máquina alternativa típicas; el diseño varía según la locomotora y la época.

## 1. Intercambio de calor en la caldera: El nacimiento de la energía
El combustible arde en el hogar y los gases calientes atraviesan los tubos de la caldera, calentando el agua. En las locomotoras con sobrecalentador, el vapor saturado se calienta más; no todas tienen sobrecalentador.
```mermaid
graph TD
    A["Carbón y Aire"] -- "Combustión" --> B["Hogar (Calor)"]
    B -- "Gases de combustión" --> C["Tubos de fuego"]
    C -- "Intercambio de calor" --> D["Agua a Vapor"]
    D -- "Sobrecalentamiento" --> E["Vapor sobrecalentado de alta presión"]
```

## 2. Cilindro y pistón: De la presión al movimiento alternativo
El regulador y la distribución admiten vapor alternadamente a ambos lados del cilindro. El vapor de escape pasa por el tubo de escape y el tubo de soplado hacia la caja de humos y la chimenea. El chorro reduce la presión allí y hace entrar aire por la parrilla, el hogar y los tubos, favoreciendo la combustión. La locomotora aún necesita combustible y agua, por lo que no es un sistema «autosuficiente».

## 3. Mecanismo de manivela: Del movimiento alternativo al rotatorio
El vástago y la cruceta transmiten el movimiento a la biela motriz, que gira el muñón de una rueda motriz. Las bielas de acoplamiento enlazan varias ruedas. En locomotoras de varios cilindros, las manivelas suelen estar desfasadas para reducir irregularidades y puntos muertos. La fuerza de tracción también está limitada por la adherencia entre rueda y raíl.

## 4. Distribución Walschaerts: control del flujo de vapor
La distribución Walschaerts (también llamada Heusinger en Gran Bretaña) combina piezas como la contramanivela, la barra excéntrica y el sector de expansión para regular la admisión, el escape y el corte de vapor. El inversor permite ajustar el corte y elegir marcha adelante o atrás. Puede usarse un corte más largo al arrancar o con carga pesada y uno más corto durante la marcha; el ajuste depende de la locomotora y las condiciones y no garantiza una eficiencia concreta.

## Fuentes para ampliar

- [Thermal Engineering Laboratory: The Walschaert System (flujo de vapor y distribución)](https://mech.sliet.ac.in/files/2025/03/Thermal-Engineering-Lab-PCME-211.pdf)
- [Locomotive Engine Running and Management: Draft Appliances (tiro por vapor de escape)](https://www.catskillarchive.com/rrextra/chapt23.Html)

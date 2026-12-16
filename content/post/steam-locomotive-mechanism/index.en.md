---
title: "How Steam Locomotives Work: A Symbol of the Industrial Revolution"
description: "How a steam locomotive’s boiler, cylinders, driving wheels and valve gear work together."
slug: steam-locomotive-mechanism
categories: ["technology", "history"]
tags: ["tech", "history", "steam-engine", "locomotive"]
date: 2026-10-01T21:47:14+09:00
image: eyecatch.jpg
---

A steam locomotive turns fuel’s chemical energy into steam heat and pressure, then uses pistons and connecting rods to turn its wheels. This is a simplified account of a typical fire-tube boiler and reciprocating steam engine; designs vary by locomotive and period.

## 1. Heat Exchange in the Boiler: The Birth of Energy
Fuel burns in the firebox, and hot gases pass through boiler tubes to heat the surrounding water. Steam forms in the boiler. On locomotives with a superheater, saturated steam is heated further; not every locomotive has a superheater.
```mermaid
graph TD
    A["Coal and Air"] -- "Combustion" --> B["Firebox (Heat)"]
    B -- "Combustion Gases" --> C["Fire Tubes"]
    C -- "Heat Exchange" --> D["Water to Steam"]
    D -- "Superheating" --> E["High-Pressure Superheated Steam"]
```

## 2. Cylinder and Piston: From Pressure to Reciprocating Motion
The regulator and valve gear admit steam alternately to each side of the cylinder, moving the piston back and forth. Exhaust steam passes through the exhaust pipe and blastpipe into the smokebox and chimney. This jet lowers smokebox pressure and draws air through the grate, firebox and boiler tubes, helping combustion. The locomotive still needs fuel and water, so the whole machine is not a “self-contained” system.

## 3. Crank Mechanism: From Reciprocating to Rotary Motion
The piston rod and crosshead transmit motion to the connecting rod, which turns the crankpin on a driving wheel. Coupling rods link multiple driving wheels. Multi-cylinder locomotives commonly offset crank phases to reduce uneven rotation and the effects of dead centres. Tractive force at the rail is also limited by wheel-rail adhesion.

## 4. Walschaerts valve gear: controlling steam flow
Walschaerts valve gear (also called Heusinger gear in Britain) combines parts such as a return crank, eccentric rod and expansion link to control steam admission and exhaust timing, including cut-off—the point at which admission stops. The reverser lets the driver adjust cut-off and choose forward or reverse. A longer cut-off may be used for starting or heavy loads and a shorter one while running, but the right setting depends on the locomotive and conditions; it does not guarantee a particular efficiency.

## Further reading

- [Thermal Engineering Laboratory: The Walschaert System (steam flow and valve gear)](https://mech.sliet.ac.in/files/2025/03/Thermal-Engineering-Lab-PCME-211.pdf)
- [Locomotive Engine Running and Management: Draft Appliances (exhaust-steam draft)](https://www.catskillarchive.com/rrextra/chapt23.Html)

---
title: "Teselados de Einstein y Penrose: La intersección del problema del teselado aperiódico y la cristalografía"
description: "Explorando los antecedentes matemáticos del teselado aperiódico, desde los teselados de Penrose y los cuasicristales de Shechtman, hasta el descubrimiento en 2023 del teselado de 'Einstein (Sombrero)'."
date: "2026-09-25T02:00:00+09:00"
categories: ["mathematics", "science"]
tags: ["geometry", "math", "tiling", "crystallography"]
slug: "aperiodic-tiling-problem"
image: "eyecatch.jpg"
---

En el mundo de las matemáticas, existen problemas no resueltos que a primera vista parecen simples, pero que han desconcertado a los matemáticos durante siglos. El problema de la "teselación" (o recubrimiento) es uno de ellos, con un impacto profundo más allá de la geometría pura, llegando a la física y la ciencia de los materiales.

## Conceptos básicos del problema de teselación

Cubrir un plano con formas geométricas sin dejar huecos ni superposiciones se llama "teselación". Los ejemplos más simples son las teselaciones "periódicas", donde un patrón se repite infinitamente al trasladarse en direcciones específicas.

```mermaid
graph TD
    A["Teselación"] -- "Coincide por traslación" --> B["Teselación Periódica"]
    A -- "No coincide por traslación" --> C["Teselación Aperiódica"]
    B -- "Polígonos regulares" --> D["Cuadrados, Hexágonos, etc."]
    C -- "Múltiples tipos de teselas" --> E["Teselas de Penrose"]
    C -- "Un solo tipo de tesela" --> F["Tesela de Einstein"]
```

## Explorando la Teselación Aperiódica

En 1961, Hao Wang introdujo los "teselados de Wang". Más tarde, en los años 70, Roger Penrose descubrió que con solo dos formas se puede cubrir un plano de forma completamente aperiódica.

## Cambio de Paradigma en la Cristalografía

En 1982, Dan Shechtman descubrió los cuasicristales, ganando el Premio Nobel de Química en 2011, demostrando que estructuras ordenadas pero no periódicas existen en la naturaleza.

## El Problema de Einstein y el Avance de 2023

En 2023, David Smith y su equipo resolvieron el "problema de Einstein" al descubrir "El Sombrero" (The Hat), una sola tesela que cubre el plano aperiódicamente.

Estos descubrimientos abren la puerta a nuevos metamateriales y aplicaciones prácticas.

Hay una distinción importante: toda teselación con The Hat requiere copias sin reflejar y copias reflejadas. En cambio, Spectre permite teselar de forma aperiódica mediante rotaciones y traslaciones, sin reflexiones. El [artículo sobre The Hat](https://arxiv.org/abs/2303.10798) demuestra la aperiodicidad; el [artículo sobre Spectre](https://arxiv.org/abs/2305.17743) presenta la forma que no requiere reflexiones. ([Premio Nobel de 2011](https://www.nobelprize.org/prizes/chemistry/2011/press-release/))

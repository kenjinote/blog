---
title: "Juegos de mesa e IA: Othello, sus reglas y la solución débil de 2023"
description: "Una introducción a las reglas y estrategias de Othello y a la prueba de 2023 de que el juego perfecto desde la posición inicial termina en tablas."
slug: "ai-othello"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Othello", "Reversi", "Artificial Intelligence"]
---

# Juegos de mesa e IA: Othello, sus reglas y la solución débil de 2023

Othello, también conocido como Reversi, es un juego de mesa para dos personas que se juega con fichas negras y blancas en un tablero de 8 × 8. Cuando una jugada encierra fichas del rival, estas se voltean. Las reglas son sencillas, pero elegir jugadas legales y calcular el final requiere estrategia.

Este artículo presenta las reglas, estimaciones del tamaño del juego, la IA de Othello basada en búsqueda y algunos conceptos estratégicos. Al final explica la solución débil publicada en un artículo de 2023 por Hiroki Takizawa: el valor teórico del juego desde la posición inicial, con juego perfecto de ambos lados, es tablas.

## 1. Reglas de Othello y complejidad del árbol de juego

Empiezan las negras y luego juegan las blancas, por turnos. Una jugada debe colocar una ficha de modo que una o más fichas rivales queden en línea recta entre la nueva ficha y otra ficha propia, sin casillas vacías entre ellas. Las fichas rivales encerradas se voltean. No se puede jugar en una casilla que no voltee ninguna ficha. Si un jugador no tiene una jugada legal, pasa. La partida termina cuando el tablero se llena o cuando ninguno de los dos tiene una jugada legal. Gana quien tenga más fichas al terminar.

```mermaid
flowchart LR
    Start["Turno de negras"] --> Move["Colocar ficha"]
    Move --> Flip["Voltear fichas encerradas"]
    Flip --> Check{¿Hay jugada legal?}
    Check -- Sí --> Next["Turno del rival"]
    Check -- No --> Pass["Pasar"]
    Pass --> Next
```

Las estimaciones del número de disposiciones del tablero y de continuaciones de juego se usan para describir la escala de un juego. No son necesariamente recuentos exactos de posiciones alcanzables ni de partidas reales.

En su tesis doctoral de 1994, L. V. Allis estimó la complejidad del espacio de estados de Othello en unos $10^{28}$ y la complejidad del árbol de juego en unos $10^{58}$.

$$
\text{Complejidad del árbol de juego} \approx 10^{58}
$$

Enumerar todas las ramas posibles a esta escala no es práctico. Los programas reales usan poda de búsqueda y evaluación de posiciones. Estas estimaciones, por sí solas, no miden el rendimiento de un método de búsqueda concreto.

## 2. La IA de Othello y su evolución técnica

La investigación sobre programas que juegan a Othello se remonta a la década de 1970. Los primeros programas se basaban sobre todo en el **algoritmo minimax** y la **poda alfa-beta**, parte de la familia de los [algoritmos de búsqueda](/p/search-algorithms-linear-binary-hash-table-principles/).

### Minimax y poda alfa-beta

Minimax examina varias jugadas por adelantado y supone que cada jugador elige la jugada que maximiza su propio resultado. La poda alfa-beta omite ramas que no pueden cambiar la decisión final y reduce la búsqueda necesaria.

### Evolución de las funciones de evaluación

Una **función de evaluación** asigna una puntuación numérica a una posición para estimar qué lado tiene ventaja. Los primeros programas empleaban heurísticas como el número de fichas y el valor de determinadas casillas, entre ellas las esquinas.

En la década de 1990 se empezaron a usar métodos de aprendizaje automático para ajustar automáticamente los parámetros de evaluación. En 1997, Logistello, programa desarrollado por Michael Buro, derrotó al entonces campeón mundial Takeshi Murakami por 6–0 en un match de seis partidas. El resultado mostró que los mejores programas de Othello habían superado a los jugadores humanos en matches.

## 3. Patrones estratégicos de Othello

La estrategia de Othello no se limita al número de fichas. El valor de las esquinas, las opciones de jugadas legales y la distribución de casillas vacías dependen de la posición y de la fase de la partida.

### 1. Esquinas y fichas estables

Una ficha colocada en una esquina ya no puede voltearse. Se denomina **ficha estable**. Conseguir una esquina suele ser valioso, pero también hay que evaluar la secuencia necesaria para obtenerla y el resto de la posición.

### 2. Movilidad

La **movilidad** es el número de jugadas legales disponibles en una posición. Mantener las propias opciones y reducir las del rival es una idea común en el medio juego. El número de jugadas, por sí solo, no determina qué lado está mejor; también importan el cálculo del final y la estabilidad de las fichas.

### 3. Casillas peligrosas: X y C

La casilla diagonalmente adyacente a una esquina se llama **casilla X**; una casilla junto a una esquina en el borde se llama **casilla C**. Jugar allí puede dar al rival la oportunidad de tomar la esquina, por lo que conviene evaluar bien la jugada. El riesgo depende de la posición; no son casillas prohibidas en todos los casos.

### 4. Paridad

En el final, la **paridad** consiste en considerar si hay un número par o impar de casillas vacías en regiones separadas, además de quién tiene el turno. Jugar en último lugar en una región puede ser útil, pero la paridad por sí sola no garantiza la última jugada ni la victoria. También hay que calcular las jugadas legales, las conexiones entre regiones y los volteos.

## 4. El resultado de 2023: una solución débil de Othello

Durante años, los investigadores se preguntaron si el juego perfecto desde la posición inicial daría la victoria a las negras, a las blancas o terminaría en tablas.

En 2023, el artículo de Hiroki Takizawa informó de una **solución débil** para Othello en tablero de 8 × 8. Estableció que el valor teórico del juego desde la posición inicial es tablas con juego perfecto. El artículo presenta una partida óptima y una estrategia que garantiza al menos tablas si el rival se desvía. Describe el resultado como tablas; no afirma que el recuento final de fichas sea exactamente 32–32.

### Cómo se obtuvo la prueba

La prueba no enumeró los $10^{58}$ registros posibles. El autor mejoró la configuración de búsqueda alfa-beta, utilizó el programa Edax para resolver posiciones con 36 casillas vacías y combinó esos resultados para demostrar el valor de la posición inicial. El cálculo se ejecutó en un clúster de ordenadores. El artículo atribuye a la configuración de búsqueda que el número de posiciones necesario fuera menor que las estimaciones anteriores.

### Categorías de juegos resueltos

La resolución de juegos suele describirse con estas categorías:
- **Solución ultradébil**: se conoce el valor teórico desde la posición inicial, pero no se ha mostrado una estrategia para alcanzarlo.
- **Solución débil**: se muestran estrategias para que ambos jugadores alcancen el valor teórico desde la posición inicial.
- **Solución fuerte**: se conocen el valor y las jugadas óptimas de todas las posiciones alcanzables.

El artículo informa de una solución débil, no de una solución fuerte de todas las posiciones alcanzables. El autor no afirma que el programa siempre convierta un error del rival en una victoria. El artículo sitúa este resultado entre los grandes retos de resolución de juegos posteriores a la solución débil de las damas en 2007.

## 5. IA y futuro de los juegos de mesa

Saber que el juego perfecto desde la posición inicial de Othello acaba en tablas no le quita atractivo. Las personas y los programas siguen cometiendo errores, por lo que las partidas y las competiciones reales siguen teniendo sentido.

El resultado muestra cómo combinar algoritmos de búsqueda y recursos informáticos para demostrar el valor de una posición inicial y construir una estrategia. Los [algoritmos de búsqueda](/p/search-algorithms-linear-binary-hash-table-principles/) también se usan fuera de los juegos, pero las técnicas empleadas para resolver Othello no se trasladan automáticamente al descubrimiento de fármacos, la logística o la computación cuántica. Cada problema requiere su propio modelo y validación.

La movilidad y la paridad sirven para analizar posiciones, pero no bastan para explicar una línea perfecta de juego. La solución débil requirió búsqueda y una demostración explícita.

## 6. Referencias

- [Hiroki Takizawa, “Othello is Solved” (2023)](https://arxiv.org/abs/2310.19387)
- [L. V. Allis, “Searching for Solutions in Games and Artificial Intelligence” (1994)](https://doi.org/10.26481/dis.19940923la)
- [Michael Buro, “The Othello Match of the Year: Takeshi Murakami vs. Logistello” (1997)](https://doi.org/10.3233/ICG-1997-20311)

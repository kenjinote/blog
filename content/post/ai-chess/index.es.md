---
title: "Juegos de mesa e IA: el ajedrez, de Deep Blue a la actualidad"
description: "Una introducción a las reglas y la complejidad del ajedrez y a los diseños de Deep Blue, AlphaZero y Stockfish, con contexto para sus cifras y comparaciones."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
---

# Juegos de mesa e IA: el ajedrez, de Deep Blue a la actualidad

Los juegos de mesa se han utilizado durante mucho tiempo en la investigación de la inteligencia artificial (IA) para estudiar la búsqueda y la toma de decisiones. El ajedrez es un juego de suma cero, determinista, de información perfecta y para dos jugadores, y ha sido un tema importante en la historia de la IA. Este artículo presenta sus reglas básicas y sus fases estratégicas, y compara los diseños de Deep Blue, AlphaZero y Stockfish a partir de fuentes primarias.

## 1. Reglas y estructura del ajedrez

El ajedrez se juega en un tablero de 8 × 8 casillas. Cada jugador empieza con 16 piezas y las blancas mueven primero. El objetivo es dar jaque mate al rey rival: atacarlo de modo que no exista una jugada legal que elimine la amenaza.

### Piezas y movimientos
Hay seis tipos de piezas, cada uno con sus propias reglas:
- **Rey**: se mueve una casilla en cualquier dirección, pero no puede ir a una casilla atacada por una pieza rival.
- **Dama**: se mueve cualquier número de casillas en horizontal, vertical o diagonal, siempre que el camino esté libre.
- **Torre**: se mueve cualquier número de casillas en horizontal o vertical por un camino libre.
- **Alfil**: se mueve cualquier número de casillas en diagonal por un camino libre.
- **Caballo**: avanza dos casillas en horizontal o vertical y luego una en perpendicular. Puede saltar por encima de otras piezas.
- **Peón**: avanza una casilla, o dos desde su posición inicial cuando está permitido, y captura una casilla en diagonal hacia delante. Entre sus reglas especiales están la captura al paso y la promoción al llegar a la última fila, a dama, torre, alfil o caballo.

### Las tres fases de una partida

```mermaid
flowchart TD
    Opening["Apertura (fase 1)\nDesarrollar piezas, disputar el centro y proteger al rey"] --> Middlegame["Medio juego (fase 2)\nTáctica, planes posicionales y rupturas de peones"]
    Middlegame --> Endgame["Final (fase 3)\nPromoción, actividad del rey y cálculo preciso"]
```

1. **Apertura**: se desarrollan las piezas, se disputan casillas centrales como d4, e4, d5 y e5, y a menudo se enroca para proteger al rey. Siglos de práctica han producido una extensa teoría de aperturas.
2. **Medio juego**: las piezas ya desarrolladas se enfrentan. Se combinan planes posicionales sobre la estructura de peones, las casillas fuertes y las débiles con tácticas como combinaciones y sacrificios.
3. **Final**: quedan menos piezas. Los peones y la actividad de los reyes cobran especial importancia, y la promoción puede decidir la partida.

### Complejidad del árbol de juego: la estimación de Shannon

En un artículo de 1950, Claude Shannon utilizó una estimación del número medio de jugadas disponibles para aproximar en unos $10^{120}$ las variaciones del árbol de juego desde la posición inicial. Es una estimación, no un recuento de partidas realmente jugadas. El artículo también ofrece una estimación simplificada de unos $10^{43}$ posibles disposiciones de las piezas. Una posición completa de ajedrez incluye además información como quién tiene el turno, los derechos de enroque y el derecho a capturar al paso.

Estas estimaciones muestran por qué la búsqueda exhaustiva no resulta práctica. No demuestran matemáticamente que sea imposible resolver el ajedrez.

## 2. Patrones estratégicos y criterio humano

¿Cómo afrontan las personas la gran cantidad de jugadas posibles? La experiencia y el reconocimiento de patrones ayudan a identificar planes y jugadas candidatas relevantes sin analizar todas las continuaciones legales.

La estrategia ajedrecística combina dos dimensiones relacionadas:
- **Táctica**: secuencias cortas y forzadas que pueden ganar material o conducir al jaque mate. Entre los motivos comunes están la clavada, la horquilla, el ataque descubierto y la desviación.
- **Juego posicional**: planes a largo plazo sobre la estructura de peones, las casillas avanzadas, las columnas abiertas, la pareja de alfiles y la seguridad del rey.

Durante gran parte de la historia de la IA ajedrecística, los investigadores han intentado combinar la búsqueda con la evaluación de características posicionales.

## 3. Deep Blue: búsqueda y hardware especializado

Los primeros programas de ajedrez utilizaban el **algoritmo minimax** y la **poda alfa-beta**, una optimización que omite ramas que no pueden afectar al resultado, junto con una **función de evaluación** que asigna puntuaciones a las posiciones. Estas ideas pertenecen a la familia de los [algoritmos de búsqueda](/p/search-algorithms-linear-binary-hash-table-principles/).

### El diseño de Deep Blue

En 1997, Deep Blue, de IBM, derrotó al entonces campeón mundial Garry Kasparov por 3,5 a 2,5 en un encuentro de seis partidas. Fue el primer ordenador que venció a un campeón mundial vigente en un encuentro disputado bajo condiciones de torneo estándar.

Deep Blue combinaba un ordenador paralelo con chips de ajedrez especializados y buscaba, de media, unos 200 millones de posiciones por segundo. También usaba una función de evaluación diseñada por personas, una base de datos de aperturas y bases de finales. Su diseño combinaba una búsqueda a gran escala con evaluación y datos especializados.

### Qué mostró el resultado y qué no

El encuentro demostró la potencia de un sistema informático en un dominio de juego concreto. Deep Blue no aprendía su política mediante partidas contra sí mismo: combinaba búsqueda, evaluación diseñada por personas y hardware especializado. Una victoria en ajedrez no debe confundirse con la adquisición de inteligencia general.

## 4. El enfoque distinto de AlphaZero

Después de Deep Blue, la investigación siguió combinando redes neuronales y aprendizaje por refuerzo con métodos de búsqueda. AlphaZero es un ejemplo.

El artículo de AlphaZero de 2017 informó de 28 victorias, 72 tablas y ninguna derrota en una evaluación de 100 partidas contra Stockfish. Cada programa disponía de un minuto por jugada. AlphaZero se ejecutó en una máquina con cuatro TPU; Stockfish utilizó 64 hilos y una tabla hash de 1 GB. La comparación corresponde a las condiciones concretas del experimento y no debe generalizarse sin cambios a otro hardware o control de tiempo.

### Cómo funcionaba AlphaZero

AlphaZero recibió las reglas, pero no conocimientos ajedrecísticos específicos procedentes de personas, y aprendió una política y una estimación de valor mediante aprendizaje por refuerzo y partidas contra sí mismo.

1. **Aprendizaje mediante autojuego**: aprendió de muchas partidas contra sí mismo y actualizó sus estimaciones de política y valor a partir de los resultados.
2. **Redes neuronales y búsqueda**: la red estimaba el valor de una posición y una política de jugadas prometedoras para orientar la búsqueda. En las condiciones del artículo, AlphaZero buscaba unas 80.000 posiciones por segundo, frente a unos 70 millones de Stockfish. Son tasas experimentales de búsqueda; no significan que el sistema razone igual que una persona.
3. **Búsqueda de árbol de Monte Carlo (MCTS)**: combina estimaciones de política y valor y prioriza las ramas prometedoras. Los resultados dependen de la red, el hardware y el tiempo de búsqueda, entre otros factores.

Las partidas de AlphaZero incluyeron jugadas que daban importancia a la actividad de las piezas y a factores posicionales, y llamaron la atención de investigadores y ajedrecistas. Las jugadas individuales deben entenderse como productos del aprendizaje y la búsqueda, no como prueba de intuición humana o de una regla estratégica universal.

## 5. Motores modernos y Stockfish

Los resultados de AlphaZero no volvieron obsoletos a los motores basados en búsqueda. Stockfish sigue combinando la búsqueda alfa-beta con la evaluación mediante redes neuronales.

Stockfish 12 introdujo la evaluación NNUE en 2020 y la combinó con búsqueda alfa-beta. En septiembre de 2026, Stockfish 19 anunció la red SFNNv16 y actualizaciones en sus métodos de entrenamiento. Stockfish sigue estando entre los motores más fuertes, aunque la clasificación depende de las condiciones de competición y del hardware. Tampoco es correcto afirmar que NNUE supera siempre a los enfoques de aprendizaje profundo puro.

## 6. Conclusión: las personas y los motores de ajedrez

La IA ajedrecística ha evolucionado mediante enfoques distintos: desde la búsqueda con funciones de evaluación diseñadas por personas hasta sistemas que combinan aprendizaje por autojuego, redes neuronales y búsqueda.

Los motores se usan para analizar partidas y estudiar aperturas. Sus análisis pueden ayudar a la investigación, pero no sustituyen automáticamente la habilidad ni la comprensión humanas. Las jugadas candidatas deben interpretarse teniendo en cuenta el límite de tiempo, la configuración y la evaluación del motor.

La búsqueda, el aprendizaje por refuerzo y las redes neuronales desarrollados en la IA de juegos tienen aplicaciones en otros ámbitos. Sin embargo, los resultados ajedrecísticos no se trasladan directamente al descubrimiento de fármacos o a la predicción meteorológica: cada campo requiere sus propios datos, objetivos y métodos de validación.

## 7. Referencias

- [Leyes del Ajedrez de la FIDE](https://handbook.fide.com/chapter/E012023)
- [Claude Shannon, “Programming a Computer for Playing Chess” (1950)](https://people.math.harvard.edu/~knill/various/queengambit/shannon_chess.pdf)
- [IBM: Deep Blue](https://www.ibm.com/history/deep-blue)
- [Silver y otros, “Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm”](https://arxiv.org/abs/1712.01815)
- [Stockfish 12: introducción de NNUE](https://stockfishchess.org/blog/2020/stockfish-12/)
- [Lanzamiento de Stockfish 19](https://stockfishchess.org/blog/2026/stockfish-19/)

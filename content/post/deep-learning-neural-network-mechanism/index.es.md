---
title: "Cómo funciona el aprendizaje profundo: aprendizaje y representación en redes neuronales"
description: "Una introducción al aprendizaje de las redes neuronales, sus principales arquitecturas y su relación con los recursos de cómputo, desde el perceptrón hasta los Transformers."
date: 2026-10-02T02:39:59+09:00
lastmod: "2026-12-02T00:00:00+09:00"
slug: "deep-learning-neural-network-mechanism"
categories: ["technology", "ai"]
tags: ["tech", "deep-learning", "ai", "machine-learning"]
image: "eyecatch.jpg"
---

## Introducción: Una interpretación mecanicista de la inteligencia

Se estima que el cerebro humano contiene unos 86 mil millones de neuronas. Aunque las redes neuronales artificiales toman de la biología algunos nombres e ideas, no son simuladores que reproduzcan las señales eléctricas ni el aprendizaje del cerebro. El aprendizaje profundo moderno optimiza funciones parametrizadas para tareas definidas a partir de datos y aprende representaciones útiles que relacionan entradas con salidas.

Este artículo explica cómo las redes neuronales aprenden representaciones a partir de datos, desde el perceptrón hasta los modelos Transformer, y presenta su contexto histórico, matemático, técnico y económico.

## Capítulo 1: Antecedentes históricos y el amanecer de las redes neuronales

### El nacimiento del perceptrón y sus límites

La historia de las redes neuronales artificiales se remonta al "perceptrón" propuesto por Frank Rosenblatt en 1957. El perceptrón era un clasificador lineal muy simple que aplicaba pesos a múltiples entradas y se activaba (la salida era 1) solo si la suma superaba un cierto umbral. Este fue el primer modelo matemático que imitó el comportamiento de las neuronas biológicas, y en aquel entonces se esperaba que "aprendiera por sí mismo y eventualmente caminara, hablara y se reprodujera".

Sin embargo, un perceptrón de una sola capa no puede representar problemas que no sean linealmente separables, como XOR (O exclusivo). El libro *Perceptrons* de Minsky y Papert (1969) analizó matemáticamente límites de este tipo. Atribuir el estancamiento de la investigación en redes neuronales únicamente a ese libro sería simplificar demasiado: también influyeron la financiación, la capacidad de cómputo y otros factores.

### El avance de la retropropagación y la multicapa

Un método importante para entrenar redes multicapa es la retropropagación, que usa la regla de la cadena para calcular en sentido inverso los gradientes del error. Hay ideas relacionadas anteriores a los años ochenta, pero Rumelhart, Hinton, Williams y otros mostraron su eficacia para el aprendizaje y contribuyeron a popularizarla en esa década. Las redes con capas ocultas pueden representar funciones no lineales más complejas que los modelos de una sola capa; para hacer práctico el aprendizaje profundo también fueron necesarias mejoras en datos, cómputo, inicialización y optimización.

Con esto, la red adquirió un poder expresivo no lineal y se hizo posible el reconocimiento de patrones complejos. Sin embargo, bloqueado por barreras como la capacidad de cálculo de las computadoras de la época y el problema del desvanecimiento del gradiente (un fenómeno donde la señal de aprendizaje se atenúa al profundizar las capas), fue necesario esperar varias décadas más y la evolución del hardware para que se lograra un verdadero aprendizaje "profundo" (deep).

## Capítulo 2: Fundamentos matemáticos y físicos del aprendizaje profundo

### Función de activación y la introducción de la no linealidad

La no linealidad es importante para que una red neuronal represente relaciones complejas. Muchas tareas con imágenes, audio o lenguaje son difíciles de clasificar o predecir mediante una sola transformación lineal. Las funciones de activación entre capas aportan a la red capacidad de representación no lineal.

En el pasado, la función sigmoide y la función tanh eran las principales, pero tenían el inconveniente de causar fácilmente el problema del desvanecimiento del gradiente. En el aprendizaje profundo moderno, se utiliza principalmente ReLU (Rectified Linear Unit) y sus derivados.

$$ f(x) = \max(0, x) $$

ReLU es sencilla de calcular y conserva el gradiente para entradas positivas, lo que puede ayudar a optimizar redes profundas frente a funciones basadas en sigmoides. No elimina el desvanecimiento del gradiente ni otros problemas de entrenamiento.

### Función de pérdida y descenso de gradiente: Exploración del paisaje energético

El aprendizaje del modelo es esencialmente un problema de optimización para encontrar los parámetros (pesos y sesgos) que minimizan la "función de pérdida" (Loss Function). Visto desde una perspectiva física, se puede comparar con el proceso de una pelota rodando hacia el fondo del valle más profundo (la solución óptima) en un vasto y de alta dimensión "paisaje energético" (Energy Landscape).

Entre los métodos habituales están el descenso de gradiente y sus variantes estocásticas y por mini lotes. También se usan ampliamente optimizadores adaptativos como Adam y RMSprop. El paisaje energético sirve como intuición, pero el entrenamiento real no es simplemente una pelota que rueda cuesta abajo y, por lo general, no garantiza un óptimo global.

### Representaciones de datos e hipótesis de la variedad (Manifold Hypothesis)

Una explicación de cómo el aprendizaje profundo maneja datos de alta dimensión, como imágenes y lenguaje, es la "hipótesis de la variedad". Propone que, para al menos algunos datos reales, las observaciones no se distribuyen uniformemente por todo el espacio de alta dimensión, sino que se concentran cerca de estructuras de menor dimensión. No es un teorema aplicable a todos los datos: su validez depende del dominio y del conjunto de datos.

Al apilar capas, una red transforma las representaciones y puede aprender características útiles para un clasificador posterior. Describirlo como "desenredar" gradualmente una variedad es una intuición útil, pero no garantiza que cada capa actúe así ni que la representación final siempre sea linealmente separable.

## Capítulo 3: Evolución de la arquitectura y métodos de percepción del mundo

El aprendizaje profundo ha desarrollado arquitecturas especializadas según la naturaleza de los datos que maneja.

### CNN (Redes Neuronales Convolucionales): Reconocimiento del espacio

Lo que trajo una revolución en el reconocimiento de imágenes fue la CNN. Inspirado en los campos receptivos locales del córtex visual biológico, este modelo extrae características de las imágenes repitiendo la "capa convolucional" (Convolutional Layer) y la "capa de agrupación" (Pooling Layer).

```mermaid
graph TD
    A["Imagen de entrada (píxeles)"] -->|"Convolución"| B["Detección de bordes y contornos (características de bajo nivel)"]
    B -->|"Convolución + Agrupación"| C["Detección de texturas y partes (características de nivel medio)"]
    C -->|"Convolución + Agrupación"| D["Reconocimiento del objeto completo (características de alto nivel)"]
    D -->|"Capa totalmente conectada"| E["Clasificación (Ej: Gato)"]
```

La convolución es equivariante a traslaciones: si se desplaza la entrada, también se desplaza el mapa de características. El pooling, los strides y el aumento de datos pueden mejorar la robustez ante cambios de posición, pero una CNN no garantiza en general reconocer un objeto igual en cualquier lugar. La gran reducción del error de AlexNet en el reto ImageNet Large Scale Visual Recognition de 2012 ayudó a atraer la atención hacia las CNN profundas.

### RNN y LSTM: Reconocimiento del tiempo

La RNN (red neuronal recurrente) se diseñó para procesar datos secuenciales, como voz o texto, donde importa el orden. Mantiene información pasada en un estado interno, pero puede ser difícil conservar gradientes o información a lo largo de secuencias extensas. La LSTM (Long Short-Term Memory) se diseñó para mitigar este problema. Su estado de celda y sus puertas (de olvido, entrada y salida) regulan cómo se conserva y actualiza la información. No elimina por completo las dependencias a largo plazo, pero ha sido útil en traducción automática, reconocimiento de voz y otras tareas.

### Transformer: Autoatención (Self-Attention) y relaciones contextuales

Y en 2017, el mundo cambió drásticamente con la publicación del documento "Attention Is All You Need" por investigadores de Google. Fue la llegada del modelo Transformer.

Transformer usa autoatención para calcular directamente las relaciones entre posiciones de una secuencia. El codificador del artículo original puede calcular entre posiciones en paralelo y representar dependencias lejanas mediante rutas cortas. En cambio, un decodificador autorregresivo enmascara las posiciones futuras y genera tokens de forma secuencial. La autoatención estándar también requiere cómputo y memoria que crecen considerablemente con la longitud de la secuencia, por lo que las entradas largas requieren técnicas adicionales. Esto no significa que el modelo "comprenda por completo" el contexto como una persona.

Muchos modelos de lenguaje grandes, incluida la serie GPT, y algunos sistemas de generación de imágenes utilizan Transformers. No todos los sistemas de IA de vanguardia se basan en esta arquitectura; según la tarea también se emplean otras estructuras.

## Capítulo 4: Base económica y física que sustenta el aprendizaje profundo

### Leyes de escala (Scaling Laws)

Las leyes de escala describen relaciones cercanas a leyes de potencia observadas, bajo ciertas condiciones y rangos medidos, entre el tamaño del modelo, los datos, el cómputo de entrenamiento y la pérdida. No significan que el rendimiento aumente exponencialmente, y están sujetas a límites como la calidad de los datos, los métodos de entrenamiento, el coste de inferencia y el cómputo disponible. Trabajos posteriores también estudiaron cómo repartir un presupuesto fijo de cómputo entre el tamaño del modelo y los datos de entrenamiento. Escalar es una línea de investigación importante, pero no sustituye las mejoras en algoritmos o datos.

### Arquitectura de computadoras y la física de la energía

El aprendizaje profundo se ha beneficiado del hardware para cálculo paralelo, como las GPU y las TPU, además de avances en memoria, redes y formatos numéricos eficientes. Entrenar y ejecutar modelos grandes puede requerir mucho cómputo y electricidad, por lo que la eficiencia también es importante. Las computadoras cuánticas y los chips neuromórficos son áreas de investigación, pero aún no se han consolidado como sustitutos prácticos del aprendizaje profundo de propósito general, y no es obligatorio migrar a ellos.

## Conclusión: La IA y nuestro futuro

Las redes neuronales que comenzaron con el sencillo modelo matemático del perceptrón han evolucionado hasta convertirse en sistemas que trabajan con lenguaje e imágenes y se utilizan en muchos ámbitos, incluida la investigación científica. Esto no demuestra que comprendan o creen en el mismo sentido que las personas. El aprendizaje profundo es una base técnica en la que se conectan datos, matemáticas, software, hardware de cómputo y recursos económicos.

Comprender cómo un sistema de IA procesa entradas para hacer predicciones o generar resultados ayuda a evaluar tanto sus capacidades como sus límites. También es un punto de partida para considerar con cuidado las semejanzas y diferencias entre estos sistemas y la inteligencia humana.

## Referencias

- Azevedo et al., [Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain](https://doi.org/10.1371/journal.pbio.1000047) (2009)
- Rumelhart, Hinton y Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0) (1986)
- Glorot, Bordes y Bengio, [Deep Sparse Rectifier Neural Networks](https://proceedings.mlr.press/v15/glorot11a.html) (2011)
- Bengio, Courville y Vincent, [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) (2013)
- Hochreiter y Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) (1997)
- Krizhevsky, Sutskever y Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html) (2012)
- Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)
- Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)

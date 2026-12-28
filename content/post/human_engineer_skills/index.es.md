---
title: "Habilidades de ingeniería 'exclusivas de los humanos' requeridas en la era en que la IA escribe código"
slug: "human-engineer-skills-ai-era"
date: "2026-09-12T12:00:00+09:00"
image: "img/eyecatch.jpg"
math: true
mermaid: true
categories: ["career", "ai", "software-engineering"]
tags: ["Generative AI", "DDD", "Architecture", "Future of Work"]
---

# [Habilidades de ingeniería 'exclusivas de los humanos' requeridas en la era en que la IA escribe código](https://kenji.blog/es/p/human_engineer_skills/)

En los últimos años, la rápida evolución de la IA Generativa y los Grandes Modelos de Lenguaje ([LLM](https://kenji.blog/es/p/large-language-models-llm-transformer-prompt-engineering/)) ha cambiado drásticamente el panorama de la ingeniería de software. GitHub Copilot y varios asistentes de codificación de IA se utilizan a diario, y el fenómeno de "dar instrucciones en lenguaje natural y hacer que la IA genere código al instante" ya no es ciencia ficción del futuro, sino una realidad de hoy.

En esta era, es natural que muchos ingenieros alojen la preocupación de que "sus trabajos puedan ser arrebatados por la IA". De hecho, la "simple tarea de codificar (Typing Code)" - como crear el código repetitivo para aplicaciones CRUD típicas, implementar algoritmos simples o llamar a APIs de bibliotecas conocidas - se está comoditizando rápidamente.

Sin embargo, la esencia de la ingeniería de software no es "teclear código". Es resolver problemas de negocio a través de la tecnología y construir sistemas escalables y mantenibles. En este artículo, exploraremos profundamente y desde un punto de vista técnico las "habilidades de ingeniería exclusivas de los humanos" cuyo valor aumenta precisamente en la era en que la IA escribe código, desde la perspectiva de las limitaciones técnicas de los LLM, el Diseño Guiado por el Dominio (DDD), la arquitectura de sistemas y la depuración de [sistemas distribuidos](/es/p/cap-theorem-distributed-systems-tradeoff/).

---

## 1. Comprender las limitaciones estructurales de los Grandes Modelos de Lenguaje (LLM)

Para evaluar correctamente las capacidades de la IA y determinar en qué áreas los humanos deben aportar valor, primero debemos comprender las limitaciones estructurales de la IA (especialmente los LLM) desde un punto de vista matemático y arquitectónico.

### 1.1 Complejidad computacional y límites de contexto en la arquitectura [Transformer](https://kenji.blog/es/p/large-language-models-llm-transformer-prompt-engineering/)

La gran mayoría de los LLM actuales se basan en la arquitectura "Transformer" anunciada por Google en 2017. El núcleo del Transformer radica en el "Mecanismo de Autoatención (Self-Attention Mechanism)". El mecanismo de autoatención calcula qué tan relacionado está cada token en la secuencia de entrada con todos los demás tokens.

La fórmula para calcular esta atención se expresa de la siguiente manera:

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

Aquí, $Q$ (Consulta), $K$ (Clave) y $V$ (Valor) son transformaciones lineales de la secuencia de entrada, y $d_k$ es la dimensión de la clave.
En la autoatención densa estándar, la multiplicación $QK^T$ requiere un trabajo aritmético del orden de $O(N^2 \cdot d)$. Materializar la matriz completa de puntuaciones de atención $N \times N$ puede requerir memoria del orden de $O(N^2)$. El uso de memoria depende de la implementación; algunos algoritmos evitan almacenar la matriz completa.

$$ \text{Complexity} = O(N^2 \cdot d) $$

[FlashAttention](https://arxiv.org/abs/2205.14135) reduce el movimiento de datos entre niveles de memoria de la GPU mediante bloques, aunque el cálculo de la atención densa sigue siendo cuadrático respecto a la longitud de la secuencia. Sparse Attention puede reducir el trabajo al limitar las interacciones. [Mamba](https://arxiv.org/abs/2312.00752) es una arquitectura distinta de espacio de estados selectivo con escalado lineal respecto a la longitud de secuencia en la implementación estudiada en su artículo; la comparación depende de la tarea y los recursos.

Algunas pruebas de recuperación y respuesta a preguntas con contextos largos muestran que el rendimiento de ciertos modelos depende de la posición de la información: puede ser mayor cuando aparece al principio o al final y menor cuando está en el medio ([estudio Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)). Esto no significa que todos los modelos ignoren siempre la información intermedia.

### 1.2 Características de los modelos generativos probabilísticos y "Alucinaciones"

Los modelos de lenguaje autorregresivos estiman una distribución de probabilidad sobre el siguiente token a partir del contexto anterior. El método de decodificación determina si se elige el token más probable o se toma una muestra; por eso, el token de mayor probabilidad no siempre es el que se genera.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Los modelos aprenden patrones y representaciones de los datos de entrenamiento, pero eso no garantiza que cada respuesta sea verdadera ni que se base en información fiable y actual. Pueden generar texto o código verosímil pero falso, fenómeno que suele llamarse alucinación. Sus causas no se limitan a la coocurrencia de palabras; también pueden influir los datos, el contexto, la decodificación y la evaluación.
Algunos ejemplos son invocar una función de biblioteca inexistente o usar tipos incompatibles. Conviene comprobar esas salidas con la documentación y pruebas; no son una consecuencia inevitable de un único mecanismo de generación.

### 1.3 Falta de anclaje en el mundo real (Grounding)

La IA no recibe automáticamente las restricciones físicas ni los datos específicos del negocio y del entorno. Por ejemplo, no se puede evaluar con fiabilidad cómo afecta la latencia de los pagos a las conversiones o cómo influye un proceso nocturno por lotes de una base de datos heredada en las transacciones sin mediciones fiables y contexto operativo.

Teniendo en cuenta estas limitaciones técnicas y estructurales, es evidente que la IA es una herramienta extremadamente excelente para "generar código rápidamente para ámbitos estrechos y claramente definidos (funciones, clases, módulos)", pero "diseñar todo un sistema a partir de requisitos ambiguos y alinearlo con las restricciones del mundo real" es un dominio exclusivo de los humanos.

---

## 2. Habilidad humana ①: Extraer los "verdaderos problemas" a partir de requisitos ambiguos

El mayor obstáculo en el desarrollo de software no es escribir el código en sí.
Frederick Brooks, autor del clásico de la ingeniería de software "El Mítico Hombre-Mes", afirma lo siguiente:

> "The hardest single part of building a software system is deciding precisely what to build."
> (La parte individual más difícil de construir un sistema de software es decidir con precisión qué construir.)

En la mayoría de los casos, los actores no técnicos (dirección, ventas, clientes) no pueden articular verbalmente lo que realmente quieren. Peticiones extremadamente ambiguas y contradictorias como "Quiero que construyan un sistema que aumente las ventas usando IA" o "Quiero una pantalla donde todo se automatice con solo presionar un botón" ocurren a diario.

Incluso si introduces en un prompt de IA "Escribe el código para un sistema que aumente las ventas", no saldrá un sistema útil. Lo que se requiere de un ingeniero es el siguiente proceso:

1. **Profundización en el dominio**: Extraer el "verdadero problema de negocio" detrás de las palabras de las partes interesadas a través del diálogo.
2. **Definición del alcance de los requisitos**: Sopesar la viabilidad técnica frente al costo (ROI) y decidir "qué no hacer".
3. **Formalización de especificaciones**: Convertir solicitudes ambiguas en restricciones lógicas claras (prompts o diagramas de arquitectura) que la IA pueda entender.

La comunicación con las partes interesadas y la comprensión de su contexto siguen siendo importantes. Las herramientas de IA pueden resumir información y proponer preguntas, pero los requisitos deben validarse y las decisiones tomarse con las personas responsables.

## 3. Habilidad humana ②: Diseño Guiado por el Dominio (DDD) y modelado

El diseño guiado por el dominio (DDD) es un enfoque de modelado de software que puede ayudar cuando las reglas del dominio o los límites entre equipos son complejos. Los límites claros organizan requisitos que las herramientas de IA pueden implementar, pero no garantizan que el código sea correcto.

### 3.1 Establecimiento del Lenguaje Ubicuo (Ubiquitous Language)

Las diferencias en el significado de un término entre las partes interesadas pueden generar requisitos contradictorios, tanto si actúa una persona como una herramienta de IA. Por ejemplo, «usuario» puede significar un cliente potencial para marketing y una cuenta contratada para soporte.

En DDD, el lenguaje ubicuo se desarrolla en colaboración dentro de cada contexto delimitado. No siempre conviene imponer un único vocabulario a todo el sistema si los términos del dominio cambian según el contexto. Los términos deben documentarse y usarse de forma coherente en los modelos, el código y las instrucciones para herramientas de IA.

### 3.2 Diseño del Contexto Delimitado (Bounded Context)

Representar un sistema grande con un solo modelo puede resultar difícil cuando las reglas del dominio difieren. DDD separa los modelos en contextos delimitados con fronteras explícitas. Por ejemplo, «Producto» puede tener atributos y comportamientos distintos en el catálogo y en la gestión de inventario.

Los límites y requisitos claros pueden proporcionar a una herramienta de IA un contexto más acotado y pertinente, pero no hacen que el código generado sea correcto por sí solo. Siguen siendo necesarias las pruebas, la revisión del diseño y la validación de los requisitos del negocio.

```mermaid
flowchart TD
    A["Requisitos de negocio y solicitudes de las partes interesadas"] --> B["Diseño Guiado por el Dominio (Rol humano)"]
    B --> C["Definición de límites de contexto"]
    B --> D["Establecimiento del lenguaje ubicuo"]
    C --> E["Entrada de prompt a IA y generación de código"]
    D --> E
    E --> F["Revisión de código y validación de la arquitectura"]
    F --> G["Despliegue y monitoreo de operaciones del sistema"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

Limitar una tarea de IA a un contexto delimitado con requisitos claros puede ser útil para ciertos trabajos. El enfoque debe ajustarse al sistema y al equipo, y los resultados deben revisarse; no es una regla universal para todo desarrollo de software.

---

El diseño de sistemas distribuidos exige razonar sobre la interacción entre fallos parciales, particiones, reintentos y consistencia de datos. Las herramientas de IA pueden ayudar en el análisis y la implementación, pero sus resultados deben contrastarse con los requisitos del sistema.

### 4.1 Teorema CAP y juicio de compensaciones (trade-offs)

El teorema CAP no significa que un sistema pueda elegir siempre dos propiedades cualesquiera de tres. En la formalización de Gilbert y Lynch, durante una partición de red un servicio no puede garantizar a la vez la consistencia linealizable y la disponibilidad. Aquí, disponibilidad significa que cada solicitud a un nodo que no ha fallado obtiene respuesta. La tolerancia a particiones describe el funcionamiento cuando la comunicación entre grupos de nodos se retrasa o se pierde.

- **Consistency (consistencia)**: las lecturas y escrituras equivalen a una única ejecución secuencial válida (linealizabilidad)
- **Availability (disponibilidad)**: las solicitudes a nodos que no han fallado reciben respuesta durante una partición
- **Partition Tolerance (tolerancia a particiones)**: el sistema tiene un comportamiento definido aunque la comunicación entre nodos se divida, se retrase o se pierda

La IA puede ayudar a comparar opciones y hacer visibles los riesgos, pero elegir cuáles son aceptables exige criterios de negocio explícitos y una persona responsable. Las herramientas deben apoyar esa decisión, no sustituir la revisión ni la responsabilidad.

### 4.2 Comunicación asíncrona y Consistencia Eventual ([Eventual Consistency](https://kenji.blog/es/p/cap-theorem-distributed-systems-tradeoff/))

En los sistemas distribuidos se puede elegir entre la comunicación síncrona de petición y respuesta, como REST, y los eventos asíncronos mediante colas de mensajes. Un sistema no tiene que pasar a la comunicación asíncrona solo por crecer; la elección depende de la latencia, el comportamiento ante fallos, los reintentos, el orden y el coste operativo.
Los sistemas asíncronos pueden tener que gestionar la consistencia eventual entre servicios. Patrones como Saga y CQRS pueden ayudar con problemas concretos, pero añaden complejidad y conviene introducirlos cuando exista una necesidad clara.

```mermaid
flowchart LR
    Client["Cliente"] --> API["API Gateway"]
    API --> Order["Servicio de pedidos (Contexto)"]
    Order -. Evento asíncrono (Kafka) .-> Inventory["Servicio de inventario"]
    Order -. Evento asíncrono (Kafka) .-> Payment["Servicio de pago"]
    
    Inventory --> DB1["DB de inventario"]
    Payment --> DB2["DB de pago"]
    Order --> DB3["DB de pedidos"]
```

Este es un ejemplo simplificado de una arquitectura basada en eventos. Las garantías de entrega, el tratamiento de duplicados, el orden, la coherencia entre las escrituras en la base de datos y la publicación de eventos, y las acciones compensatorias requieren un diseño aparte.

---

## 5. Habilidad humana ④: Depuración y resolución de problemas de sistemas complejos

A medida que aumenta el volumen de código generado por IA, puede resultar más difícil comprender y revisar cada cambio, según los procesos de desarrollo y la complejidad del sistema. Investigar y resolver incidentes forma parte del trabajo de ingeniería: los ingenieros ayudan a acotar las causas, evaluar el impacto y decidir cómo responder.

### 5.1 Diseño de Observabilidad (Observability)

En un entorno de microservicios, una solicitud puede atravesar varios servicios; por eso, los registros aislados quizá no basten para explicar retrasos o fallos. Los identificadores de correlación y las trazas distribuidas ayudan a relacionar eventos entre servicios.
Los registros, las métricas y las trazas suelen describirse como tres señales habituales de observabilidad, no como una lista exhaustiva. OpenTelemetry ayuda a generar, recopilar y exportar telemetría; otras herramientas se encargan del almacenamiento y la visualización. La instrumentación debe ajustarse a las preguntas operativas, la privacidad y el coste.

### 5.2 Errores dependientes del entorno e Ingeniería del Caos

El análisis estático por sí solo puede no detectar estos problemas de ejecución; también son importantes la telemetría operativa y las pruebas reproducibles o de carga.

La ingeniería del caos define indicadores medibles del comportamiento normal, introduce perturbaciones controladas —como fallos o latencia— y compara el comportamiento observado con una hipótesis para descubrir debilidades. Los experimentos deben supervisarse y limitar su radio de impacto ([principios](https://principlesofchaos.org/)).

Con herramientas adecuadas y permisos limitados, un agente de IA puede ayudar a analizar telemetría o ejecutar diagnósticos acotados. El acceso a producción debe seguir el principio de mínimo privilegio, contar con aprobación humana y poder auditarse.
Los conocimientos de bajo nivel y la investigación guiada por hipótesis pueden ayudar en algunos incidentes, pero la experiencia necesaria depende del sistema y del tipo de fallo.

---

## 6. La función de valor y la asignación de tiempo del ingeniero en la era de la IA

El valor de un ingeniero y su distribución del tiempo en la era de la IA no pueden representarse mediante una fórmula universal ni porcentajes fijos. Dependen del puesto, las tareas, las herramientas y las prácticas de la organización. Lo importante es combinar el conocimiento del dominio, la aclaración de requisitos, el diseño, la implementación y la verificación, y asumir la responsabilidad por los resultados a los que contribuyen las herramientas de IA.

Si la programación repetitiva requiere menos tiempo, puede quedar más tiempo para aclarar requisitos, diseñar, revisar código, comprobar la seguridad y operar sistemas. No existen porcentajes estándar para ese cambio; cada organización y proyecto debe medir su propio trabajo.

## 7. Conclusión: No rechaces la evolución, surfea la ola

El efecto del código generado con IA varía según el puesto, las herramientas y la forma de trabajar. Estas herramientas pueden acelerar algunas tareas de implementación, pero no eliminan la necesidad de comprender los problemas, aclarar requisitos, diseñar sistemas, verificar el código y operar los sistemas de forma segura. Conviene usar la IA como apoyo y medir su impacto en cada equipo y proyecto, en lugar de suponer una mejora fija de productividad.

El conocimiento del dominio, el diseño, las pruebas, la revisión y la operación siguen siendo habilidades prácticas. El desarrollo profesional consiste en combinarlas con nuevas herramientas, comprobar sus resultados y asumir la responsabilidad correspondiente.


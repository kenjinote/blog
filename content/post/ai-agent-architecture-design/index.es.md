---
title: "Profundidades del diseño de la arquitectura de agentes de IA: desde prompts hasta agentes autónomos múltiples"
description: "Una guía completa para construir sistemas de IA de próxima generación, que abarca la evolución de los agentes de IA, el patrón ReAct, Plan-and-Solve, mecanismos de memoria, reflexión y sistemas multiagente"
date: 2026-09-25T23:13:32+09:00
slug: ai-agent-architecture-design
categories: ["technology", "software-development"]
tags: ["tech", "ai", "agent", "architecture", "design"]
image: eyecatch.jpg
---

# Profundidades del diseño de la arquitectura de agentes de IA: desde prompts hasta agentes autónomos múltiples

Los agentes basados en LLM son un campo activo de investigación y desarrollo de software. Algunos sistemas combinan herramientas, estado, planificación y evaluación de resultados, pero la autonomía depende de la tarea y los permisos; el diseño puede incluir aprobación humana.

Este artículo presenta patrones representativos de diseño de agentes. Son opciones, no una arquitectura válida para cualquier tarea.

## 1. Del prompting a los sistemas de agentes

Las primeras aplicaciones de LLM solían usar prompts zero-shot o few-shot para generar texto a partir de una sola entrada. Una configuración básica, sin herramientas ni estado, no continúa por sí sola un trabajo de varios pasos.

*   **Olvido de contexto y falta de razonamiento a largo plazo**: Como se completaba en una única entrada/salida, era difícil mantener un razonamiento consistente basado en pasos pasados en tareas complejas de múltiples etapas.
* **Verificación limitada de hechos**: Sin contrastar con información externa, un modelo puede producir contenido incorrecto con seguridad. La búsqueda, las herramientas, los validadores y la revisión humana reducen el riesgo, pero no eliminan los errores.
*   **Falta de capacidad de acción**: No tenían medios para interactuar activamente con el mundo digital (APIs, sistemas de archivos, bases de datos).

Para resolver estos problemas surgió el concepto de "agentes". Un agente trata al LLM no solo como un "generador de texto", sino como el "cerebro del sistema (motor de razonamiento)".

### Componentes básicos de la arquitectura de agentes

Un agente de IA autónomo típico consta de los siguientes componentes centrales:

1.  **Perfil / Persona**: Define el rol, el propósito y las restricciones del agente.
2.  **Módulo de planificación**: Descompone las tareas en subtareas y formula los pasos de ejecución.
3.  **Sistema de memoria**: Gestiona la memoria a corto plazo (dentro de la ventana de contexto) y la memoria a largo plazo (base de datos externa), y acumula experiencia.
4.  **Herramientas / Acciones**: Interfaces para actuar sobre el entorno, como llamadas a APIs, ejecución de código, búsqueda web, etc.
5.  **Módulo de reflexión**: Un mecanismo de autoevaluación que evalúa los resultados de la ejecución y modifica el plan si es necesario.

La forma en que se integran estos componentes es donde el diseño de la arquitectura demuestra su valía.

## 2. Integración de razonamiento y acción: Fundamentos y práctica del patrón ReAct

Uno de los paradigmas más importantes que forman la base de los agentes de IA es el patrón "ReAct" (Reasoning and Acting). Este enfoque, propuesto por investigadores de la Universidad de Princeton y Google Research, permite a los agentes resolver tareas complejas alternando entre "pensar (Thought)" y "actuar (Action)".

### Mecanismo de funcionamiento de ReAct

El ciclo ReAct generalmente se desarrolla en las siguientes fases:

1.  **Thought (Pensamiento)**: El LLM analiza la situación actual y razona en lenguaje natural lo que debe hacer a continuación.
2.  **Action (Acción)**: Basándose en el razonamiento, selecciona una herramienta disponible (por ejemplo, búsqueda web, calculadora, API), especifica los argumentos y la ejecuta.
3.  **Observation (Observación)**: Recibe el resultado de la ejecución de la herramienta por parte del sistema.

```mermaid
graph TD
    A["Task Input"] --> B["Thought: Analyze situation"]
    B --> C["Action: Select Tool & Execute"]
    C --> D["Observation: Get Tool Result"]
    D --> E{"Is Task Complete?"}
    E -- "No" --> B
    E -- "Yes" --> F["Final Answer"]
```

### Ventajas y limitaciones de ReAct

**Ventajas:**
*   **Inspección de la trayectoria**: Registrar Thought, Action y Observation facilita revisar una ejecución, pero no garantiza que Thought explique fielmente el razonamiento interno ni una transparencia completa.
*   **Adaptabilidad al entorno**: Como el siguiente pensamiento se basa en el resultado de la acción (Observation), puede responder de manera flexible a errores inesperados o cambios dinámicos en el entorno.

**Limitaciones:**
*   **Aumento en el consumo de tokens**: Cada vez que el bucle se repite, el historial pasado (Thought, Action, Observation) debe incluirse en el contexto, consumiendo rápidamente la ventana de contexto.
*   **Bucle miope**: Existe el riesgo de caer en un "bucle infinito" donde se repite la misma Acción, perdiendo de vista el objetivo general al concentrarse demasiado en la Acción inmediata.

Para resolver este "bucle miope", se introdujo el enfoque "Plan-and-Solve", que se explica en la siguiente sección.

## 3. Tener una visión global: Enfoque Plan-and-Solve

ReAct elige el siguiente paso según los resultados de las acciones; Plan-and-Solve planifica primero las subtareas. Puede ayudar en tareas de varias etapas con dependencias, pero planificar tiene un coste y puede requerir cambios.

### El proceso de Plan-and-Solve

Esta arquitectura divide ampliamente el sistema en un "Planificador (Planner)" y un "Ejecutor (Executor)".

1.  **Planning (Fase de planificación)**:
    *   El planificador recibe la solicitud del usuario y la desglosa en múltiples subtareas independientes o dependientes.
    *   A veces, el orden de ejecución de las tareas se determina en forma de un DAG (Grafo Acíclico Dirigido).
2.  **Solving/Executing (Fase de ejecución)**:
    *   El ejecutor procesa cada subtarea de forma secuencial (o en paralelo).
    *   El propio ejecutor generalmente funciona como un pequeño agente ReAct aquí.

```mermaid
graph TD
    A["User Request"] --> B["Planner Agent"]
    B --> C["Subtask 1"]
    B --> D["Subtask 2"]
    B --> E["Subtask 3"]
    C --> F["Executor Agent"]
    D --> F
    E --> F
    F --> G["Synthesizer Agent"]
    G --> H["Final Output"]
```

### La importancia de la reprogramación dinámica (Replanning)

En las tareas reales, las cosas a menudo no salen según lo planeado. Por ejemplo, el resultado de una búsqueda web en la subtarea 1 puede hacer que el procesamiento planificado para la subtarea 2 sea innecesario, o puede requerir un enfoque completamente nuevo.

Por lo tanto, en las arquitecturas avanzadas Plan-and-Solve, se incorpora un **mecanismo para evaluar dinámicamente los resultados al final de cada subtarea y modificar el plan restante (Replanning)**. Esto permite acciones que mantienen la flexibilidad sin perder de vista el objetivo global.

## 4. Convertir el pasado en poder: Integración de la memoria a corto y largo plazo

La memoria del agente permite conservar información de conversaciones o tareas para usarla después. La información pertinente puede ayudar, pero datos obsoletos o recuperaciones incorrectas pueden perjudicar las decisiones; hay que definir qué guardar, actualizar, borrar y atribuir a fuentes.

Distinguir entre el estado de la conversación y la información conservada entre conversaciones es un modelo posible. Los tipos y el almacenamiento dependen de la aplicación.

### Memoria a corto plazo (Short-term Memory)

La memoria a corto plazo es la información que se retiene **dentro de la ventana de contexto del LLM**. Esto incluye el historial de conversación actual, el historial del bucle ReAct más reciente, el contexto de la tarea actual, etc.

*   **Desafío**: Los límites de la ventana de contexto varían según el modelo. Los historiales largos y muchos resultados de herramientas pueden afectar los límites de entrada y el coste.
*   **Solución**: Se requieren estrategias de gestión del contexto, como resumir y mantener información antigua (Summary Buffer Memory) y eliminar el historial de menor importancia.

### Memoria a largo plazo (Long-term Memory) y bases de datos vectoriales

La memoria a largo plazo conserva información entre conversaciones. La búsqueda vectorial es una forma de recuperar contenido semánticamente parecido; también existen el almacenamiento estructurado, la búsqueda de texto completo y las claves-valor, que pueden combinarse.

1.  **Almacenamiento de memoria**: Cuando un agente completa una tarea, los conocimientos adquiridos, los fragmentos de código exitosos o las preferencias del usuario se extraen como texto, se convierten en vectores de alta dimensión utilizando un modelo de incrustación (Embedding Model) y se guardan en la base de datos vectorial.
2.  **Recuperación de memoria (RAG: Retrieval-Augmented Generation)**: Al abordar una nueva tarea, la situación actual o la consulta se vectorizan y se realiza una búsqueda de similitud en la base de datos vectorial.
3.  **Utilización de la memoria**: Las memorias pasadas relevantes recuperadas se presentan al LLM como contexto, promoviendo un razonamiento más preciso.

### Diseño del enrutador de memoria

En sistemas avanzados, se implementa un "módulo enrutador de memoria" para determinar qué información guardar como memoria y cuándo buscarla. Existen arquitecturas donde el agente no solo llama explícitamente a una "herramienta para buscar conocimientos", sino donde el sistema inyecta implícitamente información relevante en el prompt.

## 5. El camino hacia la autoevolución: Mecanismos de Reflexión (Reflection)

Es difícil tener éxito con un prompt en el primer intento, y los agentes a menudo fallan en sus acciones iniciales. Un agente verdaderamente autónomo tiene la capacidad de aprender de los fracasos y modificar su propio enfoque, es decir, un mecanismo de "Reflexión (Reflection)".

### Patrón básico de Reflexión

La reflexión se logra construyendo un bucle de "Acción" -> "Evaluación" -> "Mejora".

1.  **Actor (Ejecutor)**: Genera soluciones o código inicial.
2.  **Evaluator (Evaluador)**: Evalúa el output del Actor. Esto puede incluir comprobaciones lógicas mediante otro prompt LLM, comprobaciones de sintaxis por parte del compilador o la ejecución de pruebas unitarias.
3.  **Critique (Crítica)**: Retroalimenta los problemas o áreas de mejora encontrados por el Evaluador como una "crítica" en lenguaje natural.
4.  **Refinement (Refinamiento)**: El Actor recibe la instrucción original y la crítica, y genera una nueva solución mejorada.

```mermaid
graph TD
    A["Task"] --> B["Actor Agent"]
    B --> C["Output"]
    C --> D["Evaluator"]
    D --> E{"Passes Criteria?"}
    E -- "Yes" --> F["Final Result"]
    E -- "No" --> G["Critique / Error Log"]
    G --> B
```

### Self-Refine y Reflexion

Dos enfoques representativos son:

*   **Self-Refine**: Un único LLM desempeña los roles tanto de Actor como de Evaluador, realizando una "autocrítica" sobre su propio output y repitiendo la mejora.
*   **Reflexion**: Una arquitectura avanzada donde el agente recibe feedback del entorno (por ejemplo, puntuaciones de juegos, mensajes de error de API), verbaliza la lección de "por qué falló" (Memoria Episódica) basándose en eso, y lo utiliza para el siguiente intento.

La reflexión ha mejorado resultados en tareas y benchmarks concretos, pero no garantiza en general menos alucinaciones ni más éxito. Las críticas también pueden ser erróneas; conviene validarlas y limitar los intentos y el tiempo de ejecución.

## 6. La próxima frontera: Configuración y práctica de sistemas multiagente

En tareas complejas, concentrar todas las responsabilidades en un solo agente puede resultar difícil. Repartir funciones entre varios agentes es una opción, pero aumenta el coste de coordinación, comunicación y verificación, y no siempre supera a un agente o un flujo de trabajo convencional.

### Cooperación mediante la división de roles

En un sistema multiagente, los roles se dividen de manera similar a un equipo de desarrollo de software.

*   **Product Manager Agent**: Responsable de definir requisitos y desglosar tareas.
*   **Researcher Agent**: Responsable de buscar y resumir la información necesaria.
*   **Coder Agent**: Responsable de la implementación real del código.
*   **QA/Reviewer Agent**: Responsable del control de calidad y las pruebas del código.

Esto permite que cada agente se centre en su propia área de especialización (prompt del sistema y herramientas), mejorando la calidad general.

### Frameworks representativos: LangGraph y Microsoft Agent Framework

Los frameworks para construir multiagentes también están evolucionando rápidamente.

**1. LangGraph (Ecosistema LangChain)**
LangGraph es un entorno de orquestación que define flujos con estado compartido, nodos y aristas, y combina pasos deterministas con pasos guiados por modelos. Puede servir cuando se necesita controlar explícitamente el estado y la ejecución; el marco por sí solo no garantiza calidad de producción.

**2. Microsoft Agent Framework (sucesor de AutoGen)**
Microsoft Agent Framework es un SDK para agentes y flujos de trabajo que aprovecha la experiencia de AutoGen y Semantic Kernel. El proyecto AutoGen está archivado y ya no recibe mantenimiento. Quienes ya lo usan deberían consultar la guía de migración; para proyectos nuevos hay que revisar la documentación y el soporte vigentes.

### Topologías de la arquitectura multiagente

Elija la topología según las dependencias, el impacto de los fallos, la comunicación, el coste y los puntos de revisión humana; compárela con un agente único o un flujo normal mediante un conjunto pequeño de evaluación.

1.  **Secuencial (Sequential)**: Un tipo de canalización donde las tareas se traspasan en orden como A -> B -> C.
2.  **Jerárquica (Hierarchical)**: Un agente gerente supervisa múltiples agentes trabajadores y consolida instrucciones y resultados.
3.  **Debate (Debate/Group Chat)**: Múltiples agentes expertos intercambian opiniones libremente y llegan a un consenso.

La clave del diseño arquitectónico es seleccionar la topología óptima dependiendo de la naturaleza de la tarea deseada.

## 7. Conclusión: Perspectivas futuras de los agentes de IA autónomos

El diseño de agentes emplea patrones de herramientas, planificación, estado, evaluación y colaboración. No son etapas inevitables ni soluciones universales: selecciónelos y evalúelos según la tarea.

En cuanto a las perspectivas futuras, se espera que las siguientes áreas se desarrollen aún más:

*   **Agentes multimodales**: Expansión de agentes que comprenden no solo texto, sino también visión y audio, y manipulan GUIs directamente (por ejemplo, agentes de uso informático).
*   **Agentes de Edge AI**: Desarrollo de agentes ligeros que no dependen de la nube, completando el razonamiento y la acción localmente en el dispositivo.
*   **Colaboración con humanos (Human-in-the-Loop)**: Refinamiento de sistemas híbridos donde el agente no es completamente autónomo, sino que solicita ayuda humana sin problemas en decisiones importantes o situaciones de incertidumbre.

El diseño de arquitecturas de agentes de IA va más allá de la mera programación; es un desafío muy intelectual y emocionante de "cómo implementar modelos cognitivos como sistemas". Esperamos que los patrones y principios discutidos en este artículo ayuden a nuestros lectores a construir la próxima generación de sistemas.

## 8. Referencias

* [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
* [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)
* [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)
* [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
* [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
* [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
* [AutoGen archive and Microsoft Agent Framework migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen)

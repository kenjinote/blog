---
title: "Historia de los protocolos de comunicación entre agentes de IA"
description: "De KQML y FIPA-ACL a A2A y MCP: historia y estándares actuales de comunicación entre agentes."
date: 2026-09-27T13:55:36+09:00
slug: ai-agent-communication-protocols
categories:
  - technology
  - software-development
tags:
  - tech
  - ai
  - agent
  - protocol
  - architecture
image: eyecatch.jpg
---

# Historia de los protocolos de comunicación entre agentes de IA

Los **sistemas multiagente (MAS)**, en los que agentes de software colaboran para resolver tareas, existían antes de los grandes modelos de lenguaje (LLM). Los LLM han añadido generación de lenguaje natural y uso flexible de herramientas a algunos diseños de agentes, pero no han sustituido los mensajes estructurados, las API ni la comunicación basada en eventos. Cada sistema combina estos mecanismos según sus necesidades.

Este artículo recorre la comunicación entre agentes desde KQML y FIPA-ACL hasta los sistemas actuales basados en LLM, y distingue los mensajes propios de cada framework de los protocolos abiertos A2A y MCP.

## 1. Los albores de la comunicación entre agentes: Compartir el conocimiento y transmitir la intención

En la década de 1990, mientras se investigaba activamente la ingeniería de software orientada a agentes, se buscaron métodos de comunicación estándar para que múltiples agentes compartieran conocimientos entre sí y tomaran acciones coordinadas.

### KQML (Knowledge Query and Manipulation Language)

KQML es un lenguaje y protocolo de intercambio de información entre programas basados en conocimiento, desarrollado en el marco de la iniciativa Knowledge Sharing Effort, respaldada por DARPA.
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** es un lenguaje de comunicación entre agentes estandarizado por FIPA. Sus actos de mensaje se basan en la teoría de los actos de habla y expresan explícitamente el acto comunicativo previsto.

La estructura de un mensaje FIPA-ACL consta principalmente de los siguientes elementos:

- **Performative**: La intención de la comunicación, como `inform`, `request`, `propose`, `cfp` (Call for Proposal), etc.
- **Sender / Receiver**: Los identificadores del remitente y del receptor.
- **Content**: El contenido específico del mensaje.
- **Language / Ontology**: El lenguaje en el que se describe el Content (ej. KIF, SL) y la ontología a la que hace referencia.
- **Protocol**: El protocolo de interacción en curso (ej. Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

El diagrama anterior es un ejemplo del famoso **Contract Net Protocol (CNP)**. Se definía claramente un proceso colaborativo en el que un agente que desea delegar una tarea (Initiator) pide propuestas a otros agentes (Participants) mediante un cfp, y luego asigna la tarea al agente que ha hecho la mejor propuesta (accept-proposal).

## 2. El punto de inflexión hacia la era moderna: Microservicios y REST/gRPC

Desde finales de la década de 2000 y durante la década de 2010, junto con la evolución de la Web, la arquitectura de software pasó de SOA (Arquitectura Orientada a Servicios) a la **arquitectura de microservicios**.
En esta era, la comunicación entre agentes llegó a depender más de tecnologías Web estándar (HTTP/REST, WebSockets, colas de mensajes, y más tarde gRPC) que de protocolos propietarios (como FIPA-ACL).

Las API basadas en JSON se generalizaron para integrar servicios. Sus contratos suelen definirse mediante esquemas de API; pueden no incluir actos de habla u ontologías compartidos, pero que la intención y el significado queden explícitos depende de cada diseño.
## 3. Agentes LLM y comunicación entre frameworks

Los agentes basados en LLM pueden dialogar en lenguaje natural y usar herramientas, pero la comunicación no ha pasado en una sola dirección de JSON o las API a los prompts. Los sistemas suelen combinar datos estructurados de tareas, estado, argumentos de herramientas y eventos con contenido en lenguaje natural.

### AutoGen: ejemplo histórico y sucesor

**AutoGen**, de Microsoft, fue uno de los frameworks para aplicaciones con conversaciones entre varios agentes. Su repositorio se archivó en noviembre de 2026 y ya no recibe mantenimiento. Microsoft recomienda Microsoft Agent Framework para proyectos nuevos y ofrece una guía de migración a quienes ya usan AutoGen. El diagrama siguiente muestra un ciclo de conversación histórico, no un protocolo universal de comunicación entre agentes.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "Instrucción de tarea (lenguaje natural)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Propuesta de código Python" --> UserProxy
    UserProxy -- "Resultado de ejecución / mensaje de error" --> Assistant
    Assistant -- "Código corregido" --> UserProxy
```

Los tipos de mensaje y el comportamiento de las conversaciones dependen del framework y de la aplicación. Los roles y prompts pueden orientar a un agente, pero por sí solos no definen un protocolo interoperable.

### CrewAI y orquestación de tareas

CrewAI permite organizar agentes con roles y tareas. La aplicación define las descripciones de las tareas y el formato de los resultados; puede usar lenguaje natural, salidas estructuradas o ambos. Este es un modelo de ejecución del framework, no un protocolo compartido por productos distintos.

### LangGraph y flujos con estado

LangGraph es un framework y runtime de orquestación para flujos definidos mediante estado compartido, nodos y aristas. Permite combinar pasos deterministas con pasos guiados por modelos. El estado compartido dentro de un grafo no constituye por sí mismo un estándar de comunicación entre agentes de distintos frameworks.

## 4. Retos de diseño e interoperabilidad

La comunicación entre agentes debe equilibrar el contenido flexible con datos que el software pueda validar y enrutar.

1. **Interpretación y validación**: los mensajes en lenguaje natural y las salidas de los modelos pueden ser ambiguos. Cuando haga falta, se pueden combinar datos tipados, validación de esquemas, comprobaciones de permisos y revisión humana.
2. **Gestión del historial y del contexto**: conservar toda una conversación puede aumentar el tamaño de entrada y el coste. Los resúmenes y el estado explícito ayudan, pero hay que comprobar que no se pierda ni se transfiera mal información importante.
3. **Interoperabilidad**: los frameworks y servicios difieren en formatos de mensajes y ciclos de vida de tareas. El protocolo abierto A2A ofrece un modelo común para la comunicación entre agentes, pero el soporte y la adopción varían; es necesario verificar la compatibilidad.

## 5. A2A y MCP resuelven conexiones distintas

Los sistemas actuales combinan metadatos estructurados y contenido en lenguaje natural. A2A y MCP estandarizan partes distintas de esa comunicación.

### A2A: comunicación entre agentes

El protocolo abierto **Agent2Agent (A2A)** define un modelo común de interacción entre agentes independientes, incluido el descubrimiento de capacidades y el intercambio de tareas. La existencia de un estándar no hace que los significados, permisos ni implementaciones de los agentes sean compatibles automáticamente; la integración y la validación siguen siendo necesarias.

### MCP: aplicaciones de IA y sistemas externos

**MCP (Model Context Protocol)** es un estándar abierto para conectar aplicaciones de IA con sistemas externos. Los servidores MCP pueden exponer herramientas, recursos y prompts para que los clientes los descubran y utilicen. MCP tiene una función distinta de A2A, que se centra en la comunicación entre agentes; ambos pueden usarse conjuntamente.

### Seguridad entre organizaciones

La comunicación entre organizaciones requiere definir claramente autenticación, autorización, límites de confianza, auditoría y gestión de fallos. Las firmas y la detección de manipulaciones pueden formar parte del diseño, pero no demuestran por sí solas la identidad, capacidad ni seguridad del comportamiento de un agente.

## Conclusión

La comunicación entre agentes ha adoptado mecanismos distintos en KQML y FIPA-ACL, las API web y los sistemas basados en LLM. Los mensajes estructurados y el lenguaje natural siguen coexistiendo. A2A aborda la interacción entre agentes; MCP conecta aplicaciones de IA con sistemas externos. Cada diseño debe concretar interoperabilidad, autenticación, autorización y validación según sus requisitos.

## 6. Referencias

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)

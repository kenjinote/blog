---
title: 'Análisis exhaustivo de ChatGPT dots (OpenAI dots): La era de los agentes de IA autónomos Always-On'
description: 'Desglose técnico y estratégico de OpenAI dots presentado en el DevDay 2026. Descubra GPT-6 Astra, ordenadores dedicados en la nube, sandboxes de navegación headless, Proactive Research, integración en Slack/Teams y gobernanza.'
date: "2026-10-05T22:00:00+09:00"
image: "eyecatch.jpg"
categories: ["technology", "artificial-intelligence"]
tags: ["OpenAI", "ChatGPT", "ChatGPT dots", "AI Agent", "GPT-6", "Always-on Agent", "DevDay 2026", "Autonomous Agents"]
slug: "chatgpt-dots-openai-always-on-agents"
---

## Introducción: De la IA conversacional al compañero digital autónomo

El 29 de septiembre de 2026, en el OpenAI DevDay celebrado en San Francisco, OpenAI presentó **ChatGPT dots (OpenAI dots)**. Desde la aparición de ChatGPT a finales de 2022, la IA generativa se había basado sobre todo en el diálogo: la persona escribe una instrucción y el modelo responde. Este formato mejoró la productividad, pero mantiene al usuario frente a la pantalla; si se cierra el navegador, la tarea se detiene.

La propuesta de dots, según el artículo japonés, es superar ese límite mediante agentes autónomos con ordenadores virtuales y navegadores propios en la nube. Podrían investigar, utilizar herramientas y avanzar hacia los objetivos empresariales durante las 24 horas, incluso mientras el usuario duerme, viaja o participa en una reunión. Este texto revisa la traducción de esas afirmaciones; no verifica de forma independiente la disponibilidad ni las características del producto.

---

## 1. Cambio de paradigma: del chat al agente siempre activo

### 1.1 Tres límites estructurales de la IA conversacional

El artículo identifica tres problemas de los sistemas tradicionales. **Pasividad**: sin una instrucción humana, el modelo permanece inactivo. **Pérdida de contexto entre sesiones**: las hipótesis y la evolución de un proyecto pueden desaparecer al terminar la conversación o resumirse al alcanzar el límite de contexto. **Dependencia del horario humano**: una investigación extensa exige que alguien revise los resultados y formule nuevas instrucciones.

Como ejemplo, el texto menciona analizar los comunicados y documentos de relaciones con inversores (IR) de más de 100 competidores. Con dots, la interacción pasaría de los micro-prompts a la **delegación de objetivos (Goal Delegation)**: la persona define metas, restricciones y una vía de escalado, y el agente planifica los pasos.

```mermaid
flowchart LR
  subgraph Conversación tradicional
    U1["Persona"] -->|"Prompt"| LLM["LLM"]
    LLM -->|"Respuesta"| U1
    U1 -.->|"Requiere presencia"| LLM
  end
  subgraph Agente siempre activo
    U2["Persona"] -->|"Delegar objetivo"| D["ChatGPT dot"]
    subgraph Nube["Entorno dedicado, 24/7"]
      D --> B["Navegador headless"]
      D --> C["Ordenador en la nube"]
      D --> A["APIs de aplicaciones"]
    end
    D -->|"Solicitar aprobación / avisar"| U2
  end
```

### 1.2 De chatbot a compañero personal: arquitectura de delegación

El artículo presenta dots como un **compañero de trabajo personal (Personal Coworker)**, no solo como software. Al delegar una tarea a un miembro del equipo se fijan el objetivo, las restricciones y la vía de escalado. Del mismo modo, el usuario podría pedir al agente que siga la actividad de un competidor durante el trimestre y entregue un informe cada lunes, o que revise periódicamente las incidencias de un repositorio y prepare un borrador de Pull Request. El agente descompondría el objetivo en subtareas, las planificaría y las ejecutaría.

### 1.3 El funcionamiento continuo como analogía histórica

El texto compara los agentes siempre activos con las máquinas hidráulicas y de vapor de la primera revolución industrial. El cambio no consistió únicamente en sustituir la fuerza muscular, sino también en mantener las máquinas en funcionamiento durante más tiempo. En el trabajo del conocimiento, los algoritmos podrían recorrer y analizar el espacio de información cuando las personas están ausentes. Es una analogía y una tesis prospectiva del artículo.

---

## 2. Fundamentos de ChatGPT dots y cambio de perspectiva

### 2.1 Qué son los dots: conectar puntos de información

El nombre **dots** alude a los muchos puntos aislados que componen el trabajo diario: mensajes sin leer en Slack, tickets de Jira, especificaciones en Notion, Pull Requests de GitHub, hojas de cálculo de Google y noticias de la web. El agente personal conectaría esos datos y tareas para formar una visión coherente. A diferencia de los GPTs personalizados distribuidos como plantillas de diálogo, cada dot tendría, según el artículo, recursos de cómputo, sistema de archivos e identidad persistente propios.

### 2.2 Diferencias fundamentales frente a ChatGPT Plus

| Aspecto | ChatGPT Plus / GPTs tradicionales | ChatGPT dots, según el artículo |
| :--- | :--- | :--- |
| Funcionamiento | Conversación por sesión | Ejecución autónoma continua en segundo plano |
| Unidad de tarea | Prompt | Objetivo o misión |
| Entorno | Contenedor compartido y temporal | PC virtual y navegador independientes por dot |
| Comunicación externa | API al ejecutar una solicitud | Consultas periódicas y eventos webhook |
| Interfaz | Web y aplicación de ChatGPT | ChatGPT, Slack y Microsoft Teams |
| Memoria | Historial con límite de contexto | Memoria episódica persistente y grafo de conocimiento |
| Participación humana | En cada paso | En excepciones y decisiones importantes |

### 2.3 DevDay 2026 y el ecosistema de agentes descrito

El artículo sitúa dots en la cúspide de un ecosistema y enumera cuatro tecnologías relacionadas: **GPT-6.1 Sol**, modelo rápido y económico para tareas secundarias; **ChatGPT Space**, espacio para que personas y varios agentes editen documentos, código y tableros; **Agents API**, plataforma para integrar operaciones de ordenador y flujos autónomos en sistemas externos; y **Decisions API**, API ligera de enrutamiento que, según la fuente, puede procesar miles de decisiones por segundo. Son afirmaciones del original japonés y no se han verificado aquí.

---

## 3. Arquitectura técnica y componentes

```mermaid
flowchart TD
  UI["ChatGPT / Slack / Teams"] <--> R["Decisions API y router"]
  R <--> S["Máquina de estados y scheduler"]
  S <--> G["Custom Rules"]
  G <--> A["GPT-6 Astra"]
  A <--> W["GPT-6.1 Sol"]
  A <--> M["Memoria y almacén vectorial"]
  A <--> VM["Cloud Computer"]
  VM <--> B["Navegador"]
  VM <--> F["Sistema de archivos"]
  VM <--> X["Integraciones y seguridad"]
```

### 3.1 GPT-6 Astra: planificación a largo plazo y autocorrección

La fuente describe **GPT-6 Astra** como el modelo central y le atribuye tres capacidades: mantener planes de decenas o cientos de pasos sin perder de vista el objetivo; analizar errores, como páginas que no cargan, fallos de API o formatos inesperados, y probar alternativas; y reconocer interfaces de forma multimodal. Además del árbol DOM, interpretaría capturas renderizadas para localizar botones y comprender ventanas emergentes. Estas son capacidades atribuidas por el artículo.

### 3.2 Cloud Computer y navegador headless: un sandbox independiente

Cada dot tendría una máquina virtual Linux aislada, con sistema de archivos persistente, Python, Node.js, shell Bash y Chromium headless. En ese entorno se podrían descargar y procesar datos, ejecutar scripts, generar PDF y analizar CSV. El artículo también menciona sesiones de inicio de sesión y cookies cifradas para operar entre servicios SaaS autenticados.

### 3.3 Mecanismo de Proactive Research

**Proactive Research** describe la exploración continua sin esperar una nueva orden. El agente revisaría periódicamente RSS, endpoints de API y sitios web, y reaccionaría a alertas de Slack o webhooks. La Decisions API filtraría diferencias relevantes entre grandes volúmenes de datos para reducir el ruido, el consumo de contexto y las falsas alarmas. La fuente menciona más de 4.000 integraciones de aplicaciones.

### 3.4 Sincronización entre Slack, Teams y ChatGPT

El agente no estaría limitado a la interfaz de ChatGPT: podría funcionar como aplicación o bot en Slack y Microsoft Teams, conservando el mismo contexto y memoria a largo plazo en los distintos canales. El artículo describe un flujo en el que se da una instrucción en Slack, se consulta el progreso desde el móvil y se revisa el archivo generado desde el ordenador de escritorio.

---

## 4. Precios, planes y barreras de adopción

### 4.1 Comparación de planes según la fuente japonesa

| Plan | Precio citado | Acceso a dots citado | Características citadas |
| :--- | :--- | :--- | :--- |
| Free | Gratis | No | Sin dot |
| ChatGPT Plus | 20 USD al mes | No | Chat y GPTs tradicionales |
| ChatGPT Pro | 100–500 USD al mes | Sí | Un dot incluido y Proactive Research |
| Business Premium | Precio por contrato | Sí | Dots de equipo y consola de administración |
| Enterprise | Contrato personalizado | Beta | Instancias dedicadas, ZDR, SLA y auditoría |

La fuente también afirma que las cuentas Pro personales no tendrían acceso inicialmente en el EEE, el Reino Unido y Suiza. Esta tabla reproduce el texto japonés y no es una descripción verificada de los planes vigentes.

### 4.2 Por qué el artículo excluye Plus de 20 USD al mes

La explicación de la fuente es económica: mantener máquinas virtuales dedicadas con memoria, CPU y almacenamiento disponibles todo el día tiene un coste; además, la investigación autónoma y la navegación repetida consumirían muchos tokens. El artículo sostiene que una cuota fija de 20 USD no cubriría esos gastos y que por eso el acceso quedaría limitado a Pro y a los planes empresariales. Es la explicación del original, no una evaluación independiente de costes.

### 4.3 Promoción inicial y posible cobro por uso

El texto menciona un primer dot incluido para algunos usuarios Pro y Business Premium, una **gracia de 30 días** durante la cual el consumo en segundo plano no contaría contra el límite habitual y posibles costes futuros para operar varios dots a la vez. Entre los modelos previstos cita el cobro por tokens y tiempo de cómputo o por plazas adicionales.

### 4.4 Restricciones en el EEE, Reino Unido y Suiza

El artículo atribuye el aplazamiento de acceso para cuentas Pro personales a cuestiones de cumplimiento del **EU AI Act** y el **RGPD**, en particular al tratamiento transfronterizo y al consentimiento para la recopilación y elaboración de perfiles. Contrasta esa situación con una beta empresarial con registros de auditoría. Esta explicación jurídica pertenece a la fuente y debe revisarse por separado; no constituye asesoramiento ni verificación legal.

---

## 5. Cinco casos de uso empresariales

```mermaid
sequenceDiagram
  actor H as Persona
  participant D as dot
  participant J as Jira/Linear
  participant G as GitHub
  participant S as Slack
  H->>D: Delegar la supervisión del sprint
  loop Comprobación continua
    D->>J: Revisar tickets y fechas
    D->>G: Revisar PR y fallos de CI
  end
  D->>S: Informar del bloqueo con contexto
  D-->>H: Entregar resumen y acciones sugeridas
```

### Caso de uso 1: Gestión de proyectos y seguimiento autónomo

El objetivo de ejemplo pide al agente vigilar Linear, GitHub y `#dev-sprint` en Slack. Debe detectar tareas sin iniciar cuando quedan menos de 48 horas del sprint, PR con fallos repetidos de CI e incidencias bloqueadas, y entregar cada día a las 09:00 un resumen priorizado. La fuente describe el seguimiento de la API GraphQL de Linear, los webhooks de GitHub y las dependencias de revisión en Slack. En el informe de ejemplo, la PR **#342** lleva **18 horas** detenida por un error de memoria en CI y bloquea la tarea **#104**. El agente prepara un cambio en `jest.config.js`, en la rama `fix/ci-memory-leak`, y espera aprobación humana antes de fusionarlo.

### Caso de uso 2: Seguimiento de competidores, mercado e IR

El agente vigilaría cinco competidores globales, sus sitios oficiales, patentes, documentos de la SEC (10-K/10-Q) y medios tecnológicos internacionales. Ante una nueva función, cambio directivo, modificación de precios o patente de IA, produciría un resumen y analizaría el impacto en el negocio. El ejemplo propone detectar diferencias en el DOM, descartar cambios cosméticos y comparar los anuncios importantes con la hoja de ruta propia.

### Caso de uso 3: Ingeniería de software, triaje y borradores de PR

Para el repositorio `backend-core`, el agente supervisaría alertas de Sentry e incidencias nuevas de GitHub. Ante un error de gravedad **High**, analizaría el stack trace, prepararía una reproducción mínima y una prueba en Python o TypeScript, propondría un parche y generaría un borrador de Pull Request. El envío externo requeriría aprobación humana.

### Caso de uso 4: Viajes de negocios y logística compleja

Para una conferencia en Las Vegas, el agente comprobaría el calendario y la política de gastos, seguiría precios de vuelos y disponibilidad hotelera y prepararía dos itinerarios. Tendría en cuenta escalas y desfase horario, podría dejar un evento provisional en el calendario y solicitaría autorización antes de reservar o pagar.

### Caso de uso 5: Voz del cliente y soporte

El agente agruparía tickets de Zendesk, reseñas de App Store y Google Play y menciones del producto en X. Clasificaría errores, solicitudes y dudas de uso; agruparía mensajes similares; y avisaría si aumenta un problema o cae con fuerza el sentimiento. Cada viernes elaboraría una matriz de prioridad para las mejoras solicitadas.

---

## 6. Human-in-the-Loop, seguridad y gobernanza

El artículo plantea como preocupaciones centrales las acciones autónomas no deseadas y las brechas de seguridad en las organizaciones.

```mermaid
flowchart TD
  T["Detección de evento"] --> R["Evaluación de riesgo"] --> C{{"Custom Rules"}}
  C -->|"Bajo riesgo"| A["Allow"]
  C -->|"Requiere aprobación"| H["Requires Approval"]
  C -->|"Prohibido"| B["Block y registro de auditoría"]
  A --> X["Ejecutar en sandbox"]
  H --> U{{"Decisión humana"}}
  U -->|"Aprobar"| X
  U -->|"Rechazar / modificar"| P["Detener y volver a planificar"]
```

### 6.1 Tres niveles de permisos con Custom Rules

**Allow** cubriría lectura de páginas, búsqueda de documentos internos, ejecución de código de prueba dentro del entorno y borradores sin efectos externos. **Requires Approval** se aplicaría al envío de correos externos, mensajes en canales públicos de Slack, publicación en ramas principales de GitHub, cambios de infraestructura y pagos. **Block** impediría acciones expresamente prohibidas, como mostrar contraseñas o claves API en texto claro, enviar datos a dominios no autorizados o borrar directorios protegidos. La fuente afirma que esas barreras serían resistentes a la inyección de prompts; esa garantía no se ha verificado.

### 6.2 Defensa de vulnerabilidades con Codex Security Cloud

El artículo afirma que **Codex Security Cloud** inspeccionaría código generado y parches para detectar SQL injection, XSS y dependencias inseguras, y que el agente podría refactorizar los problemas encontrados antes de presentar la propuesta. Esta descripción se traduce como una afirmación de la fuente, no como una función confirmada.

### 6.3 Privacidad empresarial: Private Intelligence y ZDR

La fuente afirma que **Zero Data Retention (ZDR)** impediría contractual y técnicamente, al 100 %, reutilizar para entrenamiento los documentos internos, registros de comunicación y datos personales procesados por dots. También presenta **Private Inference** dentro de un entorno **TEE (Trusted Execution Environment)** como una posible evolución futura. Las condiciones contractuales y la disponibilidad técnica deben comprobarse aparte.

---

## 7. Comparación con otras plataformas de agentes

### 7.1 Comparación de cuatro plataformas

| Aspecto | OpenAI dots, según la fuente | Anthropic Computer Use | Google Project Astra / Gemini | Microsoft Copilot Actions |
| :--- | :--- | :--- | :--- | :--- |
| Enfoque | Compañero personal siempre activo en la nube | Control GUI del sistema local | Multimodalidad móvil y espacial | Automatización con Microsoft 365 y Windows |
| Entorno | PC Linux y navegador dedicados | Equipo del usuario, por ejemplo Docker | Infraestructura Google Cloud | Nube de Microsoft 365 |
| Disponibilidad continua | 24/365 según el artículo | Solo mientras el equipo está activo | Ejecución en segundo plano | Reglas y ejecución periódica con IA |
| Interfaz | ChatGPT, Slack, Teams | API y escritorio de desarrollo | Móvil y gafas inteligentes | Teams, Outlook, Word y Excel |
| Ecosistema | Más de 4.000 integraciones | Scripts personalizados | Google Workspace | Microsoft Graph y Power Platform |
| Seguridad | Custom Rules y Private Intelligence | Sandbox del dispositivo | Gobernanza de Workspace | Microsoft Purview empresarial |
| Público principal | Conocimiento, ingeniería y gestión de proyectos | Desarrollo y QA | Consumidores y personal de campo | Grandes empresas |

### 7.2 Diferencias que el artículo atribuye a dots

El texto destaca dos puntos. Primero, la independencia del ordenador personal: un agente alojado en una máquina virtual en la nube podría seguir trabajando aunque el usuario cierre su equipo, a diferencia de un agente que controla la interfaz local. Segundo, la integración con Slack y Teams situaría al agente en los canales habituales del trabajo en vez de encerrarlo en una aplicación separada. Es la comparación de la fuente, no un análisis independiente del mercado.

---

## 8. Conclusión: organizaciones donde personas y agentes trabajan juntos

### 8.1 De un agente por persona a un equipo personal

El artículo prevé que cada profesional pueda coordinar varios agentes especializados en investigación, desarrollo y seguimiento de proyectos, y dirigir una fuerza de trabajo equivalente a **cinco o diez personas**. La labor humana pasaría de recopilar datos y escribir código rutinario a definir objetivos, evaluar resultados y asumir responsabilidad estratégica y ética. Se trata de una previsión del texto.

### 8.2 La orquestación de agentes como competencia clave

La fuente denomina **Agent Orchestration** a la capacidad de convertir metas ambiguas en subtareas ejecutables, decidir qué tareas pueden ser autónomas y dónde hace falta aprobación, y evaluar los hallazgos antes de tomar decisiones. En un entorno donde el software trabaja continuamente, queda abierta la pregunta de qué responsabilidades y decisiones requieren el criterio humano.

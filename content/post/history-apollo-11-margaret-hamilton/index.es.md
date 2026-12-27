---
title: "El código que llevó a la humanidad a la Luna: Margaret Hamilton y la ingeniería de software del Apolo 11"
date: "2026-09-24T19:44:38+09:00"
description: "En 1969, el Apolo 11 logró el primer alunizaje tripulado. Detrás de ello estaba el robusto software desarrollado por Margaret Hamilton y su equipo. Explicaremos en detalle sus logros, que sentaron las bases de la ingeniería de software moderna, y una panorámica del código fuente del Apolo Guidance Computer (AGC)."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. Introducción: El desafío sin precedentes del alunizaje

El 20 de julio de 1969, hora de verano del este de Estados Unidos, el módulo lunar del Apolo 11 aterrizó en el Mar de la Tranquilidad y el comandante Neil Armstrong dio el primer paso sobre la superficie lunar. Los [registros de la misión de la NASA](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html) documentan el alunizaje y la actividad extravehicular.

El Apollo Guidance Computer (AGC) guiaba los módulos lunar y de mando y empleaba circuitos integrados, una tecnología entonces relativamente nueva. Margaret Hamilton dirigió el desarrollo del software de vuelo en el Instrumentation Laboratory del MIT; el trabajo lo realizó un equipo amplio del que ella formaba parte. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [Historia informática de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Este artículo examina el AGC, su software de vuelo y el trabajo de Hamilton junto con sus colegas. Hamilton defendió que el desarrollo de software se reconociera como trabajo de ingeniería, y el equipo del Apolo desarrolló prácticas para llevarlo a cabo. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. ¿Qué es el Computador de Navegación del Apolo (AGC)?

El sistema de guiado, navegación y control del Apolo utilizaba datos de sensores y otras fuentes para calcular la posición y la velocidad de la nave y, cuando era necesario, enviaba señales de control a los sistemas de propulsión. Las estaciones terrestres transmitían órdenes y datos por radio y recibían telemetría de la nave. Para el procesamiento en tiempo real y el control con plazos críticos a bordo, había un AGC tanto en el módulo de mando como en el lunar. [Apollo News Reference de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### Restricciones de hardware y arquitectura única

El AGC fue una de las primeras computadoras en adoptar masivamente circuitos integrados (IC). Sus especificaciones eran sorprendentemente pobres para los estándares modernos.

- **Frecuencia de reloj**: 1,024 MHz (oscilador maestro: 2,048 MHz)
- **RAM (Memoria borrable)**: 2.048 palabras (cada palabra de 16 bits contiene 15 bits de datos y 1 bit de paridad impar; unos 4 KiB en total)
- **ROM (Memoria fija)**: 36.864 palabras (aproximadamente 72 kilobytes)
- **Peso**: Aproximadamente 32 kg
[datos del AGC e historia informática de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Con estos recursos limitados, tenía que manejar simultáneamente el cálculo de órbitas en tiempo real, el control de los propulsores, el renderizado de la pantalla y el procesamiento de la entrada de los astronautas.

### Memoria de núcleos magnéticos (Core Rope Memory): Código tejido físicamente

Personal cualificado de Raytheon pasaba los cables a mano. Participantes del proyecto AGC recordaron después que algunos ingenieros llamaban a las trabajadoras «Little Old Ladies». [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

El software destinado a la memoria fija debía entregarse meses antes de la misión para fabricar y probar las cuerdas. Cambiar un módulo sellado era difícil y requería volver a cablearlo, aunque los errores detectados antes de terminar la fabricación podían corregirse en la fábrica. La dificultad para modificar las cuerdas presionaba a los equipos para verificar el software pronto, pero no suponía una garantía literal de perfección. [Historia de la computación espacial de la NASA](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. Margaret Hamilton y la ingeniería de software

Hamilton estudió matemáticas en Earlham College y obtuvo la licenciatura en 1958. Después trabajó en el MIT con Edward Lorenz en software de predicción meteorológica y, desde 1961, en el sistema SAGE del Lincoln Laboratory. Se incorporó al proyecto Apollo como programadora en 1965 y más tarde dirigió el equipo de software de vuelo para misiones tripuladas. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) y [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### Hamilton y el reconocimiento de la ingeniería de software

En los primeros años de Apollo, el desarrollo de software aún no tenía el mismo reconocimiento profesional que la ingeniería de hardware. Hamilton explicó después que su equipo creó métodos y herramientas para el software de vuelo en tiempo real. Esa experiencia sustentó su defensa de que el desarrollo de software se reconociera como trabajo de ingeniería. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Hamilton defendió que el desarrollo de software merecía ser reconocido como una disciplina de ingeniería. Explicó que comenzó a usar la expresión «ingeniería de software» para distinguir ese trabajo de la ingeniería de hardware y reivindicar su reconocimiento. Los métodos y herramientas del software de vuelo de Apollo fueron obra de equipos más amplios. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Una fotografía conocida muestra a Hamilton junto a una pila de impresiones del software Apollo. La imagen permite apreciar la documentación que acompañó el desarrollo del software de vuelo.

***

## 4. Panorama del código fuente del Apolo 11

El código fuente del programa Comanche 055 del módulo de mando y del Luminary 099 del módulo lunar fue digitalizado mediante Virtual AGC y el MIT Museum, y está disponible en GitHub. Estas transcripciones permiten conocer los métodos de trabajo y las soluciones prácticas de los ingenieros. [Repositorio del código AGC del Apollo 11](https://github.com/chrislgarry/Apollo-11).

### Ensamblador AGC e Interpreter

Además del lenguaje ensamblador, el AGC utilizaba un lenguaje interpretativo de nivel superior desarrollado en el MIT. El Interpreter ejecutaba sus instrucciones mediante enlaces entre subrutinas básicas, lo que permitía describir de forma compacta operaciones como cálculos vectoriales y matriciales. Ahorraba memoria frente a una implementación directa en código máquina, aunque requería más tiempo de ejecución. [Historia informática de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Planificación con Executive y Waitlist

Executive y Waitlist coordinaban distintos tipos de trabajo en el AGC. Executive gestionaba hasta siete tareas pendientes según prioridades asignadas de antemano y ejecutaba la de mayor prioridad. Waitlist gestionaba hasta seis tareas programadas para un momento próximo; cuando llegaba la hora, la tarea interrumpía otra menos urgente. [Memorando técnico del AGC sobre Executive y Waitlist](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### Manejo de errores y mecanismo de reinicio (Función BAILOUT)

Ante una sobrecarga, el mecanismo de reinicio volvía a inicializar la computadora y reanudaba programas seleccionados desde puntos definidos de su ejecución. Así podían continuar las funciones necesarias sin volver a iniciar las tareas que causaban la sobrecarga.

Fuente: [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Alarmas de programa del Apolo 11: 1202 y 1201

Durante el descenso final, el AGC mostró la alarma de programa 1202 y más tarde la 1201. Ambas indicaban que Executive no podía asignar el área de memoria necesaria.

### Causa de las alarmas

La configuración incorrecta de los selectores de modo del radar de encuentro hizo que el AGC programara repetidamente tareas para procesar datos de radar que en realidad no estaban disponibles. Cuando ya no quedaban core sets libres, se activó la alarma 1202. Más tarde apareció la 1201 al no poder asignarse el área VAC solicitada. Estas alarmas no eran lecturas del uso de la CPU.

### Reinicio y respuesta de la tripulación

Con cada alarma, el AGC se reinició y volvió a inicializarse; después reanudó programas seleccionados en puntos de reinicio definidos. No volvió a iniciar las tareas de radar que causaron el problema. Jack Garman, que había preparado una lista de códigos de alarma, reconoció la 1202 y aconsejó continuar el descenso; Steve Bales dio el visto bueno («Go»). [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "Radar de encuentro"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "Reinicio"
    participant D as "Guiado y pantalla de la tripulación"

    R->>A: "La configuración repite tareas de datos del radar"
    A->>E: "Las solicitudes ocupan core sets hasta agotarlos"
    E->>A: "No queda core set: alarma 1202"
    E->>A: "Una solicitud posterior de VAC no encuentra espacio: alarma 1201"
    A->>S: "Reinicio y reinicialización del AGC"
    S->>D: "Reanudar programas seleccionados, omitir las tareas de radar causantes"
    D->>A: "Reanudar el guiado y la pantalla de la tripulación"
```

## 6. Impacto en el desarrollo de software moderno

El código del Apolo 11 nos dejó mucho más que el simple hecho de haber ido a la Luna.

### Pioneros en procesamiento asíncrono y diseño a prueba de fallos

Un comunicado de la NASA de 2003 describió el software asíncrono, la planificación por prioridades, las pruebas de extremo a extremo y la participación humana en las decisiones del equipo de Hamilton como bases del diseño moderno de software fiable. Son ejemplos de cómo gestionar el trabajo con recursos limitados, pero no demuestran una relación directa con todos los sistemas actuales. [Comunicado de la NASA](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### Código abierto y la reacción de la comunidad

El código ya estaba disponible en línea antes de que el repositorio de Chris Garry en GitHub recibiera más atención en 2016. Los archivos contienen nombres y comentarios humorísticos, como BURN_BABY_BURN y una cita de Shakespeare. [Preguntas frecuentes de Virtual AGC](https://www.ibiblio.org/apollo/faq.html) y [repositorio Apollo 11](https://github.com/chrislgarry/Apollo-11).

***

## 7. Conclusión: el trabajo y el legado de Hamilton

Hamilton dirigió el equipo que desarrolló el software de vuelo a bordo de Apollo y defendió que el desarrollo de software se reconociera como trabajo de ingeniería. Muchos ingenieros e investigadores contribuyeron a los métodos de Apollo y al desarrollo de la ingeniería de software. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

En 2016, el presidente Barack Obama le otorgó la Medalla Presidencial de la Libertad, la máxima distinción civil de Estados Unidos. [Comunicado de la Casa Blanca](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

El AGC del Apolo 11 contaba con 36.864 palabras de memoria fija y 2.048 palabras de memoria borrable. La historia del diseño y las pruebas del software de vuelo bajo esas restricciones muestra la colaboración de Hamilton, sus colegas y muchas otras personas para sostener las operaciones en tiempo real. [Especificaciones del AGC de la NASA](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)

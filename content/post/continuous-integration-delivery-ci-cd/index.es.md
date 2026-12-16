---
title: "La evolución de CI/CD: De Jenkins a GitHub Actions y GitOps"
description: "La tecnología que hace de los lanzamientos de software una 'tarea aburrida'. Desentrañando la historia y las prácticas desde el terror del despliegue manual hasta GitOps."
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## Introducción: El "terror" llamado despliegue y el "toil" (trabajo repetitivo)

En el pasado, el lanzamiento de software era sinónimo de "terror". Los ingenieros se reunían por las noches o los fines de semana, operaban manualmente clientes FTP y subían archivos a los servidores. Un enorme archivo Excel llamado "manual de procedimientos" contenía innumerables puntos de control, y si había un solo error, el sistema se silenciaba, y les esperaba un trabajo nocturno (marcha de la muerte) para revertir los cambios.

Este despliegue manual era el máximo ejemplo del llamado "toil" (esfuerzo repetitivo sin productividad). El "toil" merma la motivación de los ingenieros y roba tiempo para la innovación. En este artículo, profundizaremos en la gran trayectoria de cómo CI/CD (Integración Continua / Entrega Continua) ha evolucionado desde aquella era oscura del despliegue manual hasta el moderno GitOps, y cómo ha transformado fundamentalmente el mundo del desarrollo de software.

## Capítulo 1: Programación Extrema (XP) y el nacimiento de la Integración Continua

La Integración Continua (Continuous Integration: CI) es una práctica de desarrollo que integra cambios con frecuencia y los valida con compilaciones y pruebas. La Programación Extrema (XP), propuesta por Kent Beck y otros a finales de los años 90, es un ejemplo destacado que ayudó a popularizar y formalizar esta práctica para los equipos. La historia de CI no puede atribuirse únicamente a XP.

En el entorno de desarrollo de aquella época, la técnica predominante era la llamada "Integración Big Bang". Cada desarrollador escribía código de forma independiente durante semanas o meses, y al final intentaban combinar (integrar) todo el código a la vez. Sin embargo, en ese momento siempre se desataba una "tormenta de conflictos de fusión". Se perdía una enorme cantidad de tiempo solo en identificar el cambio de quién había provocado la ruptura del sistema.

XP intentó resolver este problema integrando con frecuencia. Los desarrolladores fusionaban su código en la rama principal varias veces al día y ejecutaban pruebas automáticas en cada ocasión. La filosofía era: "Si está roto, date cuenta y arréglalo de inmediato". Sin embargo, para poner esto en práctica, era indispensable contar con un mecanismo que automatizara la construcción y las pruebas, y que cualquiera pudiera ejecutar fácilmente.

## Capítulo 2: La democratización de la automatización gracias a Hudson (Jenkins)

A mediados de la década del 2000, "Hudson", más tarde conocido como "Jenkins", empezó a utilizarse ampliamente como herramienta para automatizar CI.

Desarrollado por Kohsuke Kawaguchi, Hudson ganó una popularidad explosiva como servidor de CI de código abierto basado en Java. Lo que hizo revolucionario a Jenkins fue su poderoso ecosistema de plugins. Permitía integrar sin problemas todo tipo de herramientas: sistemas de control de versiones (Subversion, Git), herramientas de construcción (Ant, Maven, Gradle), marcos de pruebas y herramientas de notificación (como correo electrónico y Slack).

```mermaid
graph TD
    A["Desarrollador"] -- "Hace un commit del código" --> B["Repositorio Git"]
    B -- "Webhook" --> C["Servidor Jenkins"]
    C -- "Ejecuta la construcción" --> D["Compilación"]
    D -- "Éxito" --> E["Pruebas automáticas"]
    E -- "Éxito" --> F["Preparación para despliegue"]
    E -- "Fallo" --> G["Notificación de error"]
```

Jenkins conectó numerosas herramientas mediante plugins y facilitó que los equipos adoptaran builds y pruebas automatizadas. Compartir los resultados también ayudó a detectar y corregir los fallos antes.

Sin embargo, Jenkins también tenía sus desafíos. Requería mantenimiento operativo del servidor, y era fácil caer en el "infierno de los plugins" debido a la complejidad de sus dependencias. Además, la configuración se hacía frecuentemente a través de una interfaz gráfica (GUI), lo cual era insuficiente desde el punto de vista de la infraestructura como código (Infrastructure as Code).

## Capítulo 3: Fusión con la tecnología de contenedores (Docker)

En 2013, con la aparición de Docker, el paradigma del desarrollo de software cambió drásticamente. La antigua excusa de "en mi máquina funcionaba (It works on my machine)" pasó a ser historia gracias a la tecnología de contenedores.

La combinación de CI/CD y contenedores puede facilitar la alineación de los entornos y mejorar la reproducibilidad de las entregas. Empaquetar una aplicación, sus bibliotecas y sus runtimes en una imagen no elimina todas las diferencias del kernel anfitrión, el hardware, la configuración ni los servicios externos. Los contenedores por sí solos no eliminan por completo las diferencias entre desarrollo, pruebas y producción.

Los equipos que usan contenedores pueden crear imágenes como artefactos de CI además de archivos ejecutables. Pueden guardar las imágenes en un registro y usar un proceso de CD para distribuirlas y desplegarlas en distintos entornos. Los artefactos y procedimientos varían según el proyecto.

## Capítulo 4: GitHub Actions y los runners gestionados de CI/CD

Los servicios de CI/CD en la nube, como Travis CI y CircleCI, se extendieron como alternativas para reducir el trabajo de administrar servidores Jenkins, y más adelante GitHub presentó GitHub Actions. La elección depende de la plataforma de desarrollo existente, los requisitos, los costes y el modelo operativo del equipo.

GitHub Actions permite definir flujos de trabajo que responden a eventos del repositorio. Normalmente, estos se guardan como archivos YAML en `.github/workflows`. Los trabajos pueden ejecutarse en runners alojados por GitHub o autogestionados; los permisos, el acceso a la red y la gestión del entorno dependen de la configuración.

Los runners alojados por GitHub reducen la necesidad de mantener hosts propios. Con runners autogestionados, el equipo sigue gestionando los equipos y su seguridad. Se pueden combinar Actions reutilizables, pero también hay que valorar los permisos y la fiabilidad de las Actions de terceros.

```mermaid
graph LR
    A["Pull Request"] -- "Desencadenante" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["Comprobación de estado"]
    C -- "Pasa" --> D["Permiso de fusión"]
    D -- "Fusión" --> E["Construcción de contenedor de producción"]
```

## Capítulo 5: GitOps — Gestión del estado con un enfoque pull

GitOps es una práctica operativa que declara el estado deseado de los sistemas administrados, lo obtiene mediante agentes desde una fuente versionada y lo reconcilia continuamente con el estado real. OpenGitOps describe sus principios como declarativo, versionado e inmutable, obtenido automáticamente y reconciliado de forma continua. Un repositorio Git puede ser la fuente del estado deseado de los recursos gestionados; esto no significa que todos los datos o secretos del sistema deban estar en un solo repositorio.

Los despliegues sin un agente GitOps pueden aplicar cambios al entorno de destino desde un pipeline de CI/CD. Ese pipeline puede tener credenciales para el entorno, por lo que es necesario gestionar sus permisos. Con cualquier modelo, los cambios manuales en producción pueden generar drift entre la configuración declarada y el estado real.

Herramientas como Argo CD y Flux pueden implementar un modelo pull en el que los agentes obtienen y reconcilian el estado deseado.

1. **Definición declarativa**: Declara el estado deseado de la infraestructura y las aplicaciones gestionadas mediante manifiestos de Kubernetes, gráficos de Helm u otras configuraciones.
2. **Obtención automática**: Un agente GitOps obtiene el estado deseado de una fuente como un repositorio Git. La frecuencia de consulta y el método de notificación dependen de la configuración de la herramienta.
3. **Reconciliación continua**: Si el estado declarado y el real difieren, el agente detecta la diferencia e intenta sincronizar hacia el estado deseado según la política configurada. La sincronización puede fallar o requerir aprobación o configuración adicional.

```mermaid
graph TD
    A["Git de código de aplicación"] -- "Pipeline de CI" --> B["Registro de contenedores"]
    B -- "Actualización de imagen" --> C["Repositorio Git de manifiestos"]
    D["Desarrollador"] -- "Commit de cambio de configuración" --> C
    C -- "Supervisión (Pull)" --> E["ArgoCD (Dentro del clúster de Kubernetes)"]
    E -- "Aplicación del estado" --> F["Entorno de producción"]
    E -- "Auto-reparación" --> F
```

Con GitOps, los equipos pueden revisar y registrar en Git los cambios del estado deseado y desplegarlos mediante la reconciliación de agentes. Para revertir un cambio, pueden restaurar en Git la configuración deseada a un estado anterior y sincronizar de nuevo. El cambio puede no ser inmediato y los errores de sincronización o las modificaciones en bases de datos pueden impedir una recuperación segura con solo revertir Git.

## Conclusión: Para que los lanzamientos sean "aburridos"

Las prácticas maduras de CI/CD y GitOps buscan que los lanzamientos sean más previsibles mediante procedimientos verificables y reproducibles.

Desde las subidas manuales por FTP y las prácticas XP hasta los plugins de Jenkins, la estandarización de entornos con Docker, los runners gestionados de GitHub Actions y la reconciliación continua de agentes GitOps, estos cambios forman parte del esfuerzo por reducir el trabajo manual y ayudar a los desarrolladores a centrarse en tareas valiosas.

La tecnología y las prácticas operativas seguirán cambiando. Automatizar tareas repetitivas y entregar valor comprobando la calidad siguen siendo ideas útiles al diseñar CI/CD.

## Referencias

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

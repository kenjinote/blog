---
title: "El campeón de la orquestación de contenedores: la arquitectura de Kubernetes (K8s)"
description: "Por qué Docker por sí solo no fue suficiente. Explicamos en profundidad la filosofía de diseño de Kubernetes, que se origina en Borg de Google, la estructura del Control Plane y los Worker Nodes, y la importancia de los Pods."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## Introducción: ¿Por qué "solo contenedores" no es suficiente?

Los contenedores empaquetan una aplicación y sus dependencias en una imagen, lo que puede facilitar la reproducción del entorno de ejecución. No eliminan diferencias como el kernel del host o los servicios externos, ni garantizan un comportamiento idéntico en desarrollo y producción.

Sin embargo, a medida que los sistemas crecen y se adoptan arquitecturas de microservicios, surge la necesidad de operar y gestionar cientos o miles de contenedores. Es aquí donde nos enfrentamos a desafíos de gestión de clústeres como los siguientes:

- **Programación (Scheduling)**: ¿En qué host (servidor) debe colocarse cada contenedor? ¿Cómo rastrear la disponibilidad de recursos (CPU, memoria)?
- **Autocorrección (Self-healing)**: Cuando un contenedor o host se cae, ¿se puede reiniciar automáticamente el contenedor en otro host?
- **Escalado**: ¿Se puede aumentar o disminuir el número de contenedores instantáneamente en respuesta a los cambios en el tráfico?
- **Descubrimiento de servicios y balanceo de carga (Service discovery & Load balancing)**: ¿Cómo se distribuye adecuadamente el tráfico a un grupo de contenedores cuyas direcciones IP cambian dinámicamente?
- **Gestión de secretos y configuración**: ¿Cómo pasar información confidencial como contraseñas o claves API, y archivos de configuración específicos del entorno de forma segura y flexible a los contenedores?

Con Docker por sí solo (o docker-compose en un solo host), es difícil satisfacer estos requisitos avanzados que abarcan múltiples hosts. Así surgió el concepto de "orquestación de contenedores", y **Kubernetes (K8s)** se convirtió en su estándar de facto.

---

## Los orígenes de Kubernetes: el sistema interno de Google "Borg"

Kubernetes recibió la influencia de la experiencia con Borg, el gestor de clústeres interno de Google, y se publicó como proyecto de código abierto en 2014. No es Borg hecho público ni una simple reimplementación. Se omite la cifra repetida de «miles de millones de contenedores por semana» porque no define claramente su alcance ni cómo se cuentan.

La experiencia operativa con Borg y Omega forma parte de los antecedentes de Kubernetes. En Kubernetes, los usuarios declaran el estado deseado mediante objetos de la API y los controladores ajustan continuamente el estado observado para acercarlo a ese objetivo.

### Filosofía de diseño de la API Declarativa (Estado Deseado)

La gestión de infraestructura tradicional (como los scripts de shell) era un enfoque **imperativo**, que decía "haz A, luego haz B, y luego haz C". Por el contrario, Kubernetes adopta un enfoque **declarativo**.

El administrador define "cuál debería ser el estado final (Desired State = Estado Deseado)" como un archivo de manifiesto en formato YAML y lo envía a Kubernetes. Por ejemplo, simplemente declara: "Quiero que siempre haya 3 contenedores de este servidor web en funcionamiento".

Internamente, Kubernetes supervisa continuamente el estado actual (Current State) y, si difiere del estado deseado (Desired State), toma medidas de forma autónoma para hacer que ambos coincidan. Este es el "bucle de reconciliación". Incluso si un contenedor se detiene debido a un fallo en el nodo, Kubernetes toma automáticamente la decisión: "Actualmente hay 2, lo deseado son 3. Por lo tanto, iniciaré 1 nuevo".

---

## Visión general de la arquitectura de Kubernetes

Kubernetes se compone principalmente de dos partes principales: el **Control Plane (Plano de control)** y los **Worker Nodes (Nodos de trabajo)**.

```mermaid
graph TD
    subgraph Control_Plane ["Control Plane"]
        API["kube-apiserver"]
        ETCD["etcd (API data store)"]
        SCHED["kube-scheduler"]
        CM["kube-controller-manager"]
        API -- "Read/Write API data" --> ETCD
        API -- "Watch" --> SCHED
        API -- "Watch" --> CM
    end

    subgraph Worker_Node_1 ["Worker Node 1"]
        KLET1["kubelet"]
        CRI1["CRI runtime"]
        PROXY1["kube-proxy or network equivalent"]
        POD1["Pod"]
        API -- "Pod spec / status" --> KLET1
        KLET1 -- "CRI" --> CRI1
        CRI1 --> POD1
        API -- "Service / EndpointSlice state" --> PROXY1
    end

    subgraph Worker_Node_2 ["Worker Node 2"]
        KLET2["kubelet"]
        CRI2["CRI runtime"]
        PROXY2["kube-proxy or network equivalent"]
        POD2["Pod"]
        API -- "Pod spec / status" --> KLET2
        KLET2 -- "CRI" --> CRI2
        CRI2 --> POD2
        API -- "Service / EndpointSlice state" --> PROXY2
    end
```

### Control Plane: el cerebro del clúster

El Control Plane reúne los componentes que exponen y almacenan el estado de la API del clúster y coordinan las cargas mediante bucles de control. Un clúster pequeño o de aprendizaje puede tener un único nodo de Control Plane; una configuración de alta disponibilidad puede distribuir estos componentes entre varios nodos.

#### 1. kube-apiserver
Este componente expone la API de Kubernetes. kubectl y los componentes del clúster usan solicitudes a la API para consultar y modificar objetos. El API Server autentica, autoriza y valida las solicitudes, y persiste los datos de la API en etcd.

#### 2. etcd
Un almacén de clave-valor coherente y de alta disponibilidad para los datos persistentes de la API de Kubernetes. Los datos de Secret no se cifran en etcd de forma predeterminada: habilita el cifrado en reposo, aplica RBAC con privilegios mínimos y protege las copias de seguridad de etcd.

#### 3. kube-scheduler
kube-scheduler observa los Pods que aún no tienen un nodo asignado. Filtra nodos según las solicitudes de recursos y las restricciones de ubicación, puntúa los candidatos viables y selecciona uno. No garantiza que sea el nodo «óptimo» en sentido matemático.

#### 4. kube-controller-manager
kube-controller-manager ejecuta varios controladores. Entre ellos están Node Controller, ReplicaSet Controller y EndpointSlice Controller, que mantiene actualizados los datos de endpoints de Services y Pods. Los controladores usan el API Server para acercar el estado observado al estado deseado.

### Worker Node: el entorno de ejecución de las cargas de trabajo

Un Worker Node es un servidor donde realmente se ejecutan los contenedores de las aplicaciones (Pods).

#### 1. kubelet
Es un agente en cada nodo que concilia las especificaciones de los Pods con los contenedores que realmente se ejecutan allí. Usa CRI para comunicarse con el runtime e informa del estado del nodo y los Pods al API Server. También ejecuta probes: un fallo de liveness puede reiniciar un contenedor; un fallo de readiness lo retira del tráfico del Service.

#### 2. kube-proxy
kube-proxy administra reglas en cada nodo para dirigir el tráfico de las IP virtuales de los Services a los endpoints adecuados; puede usar iptables o nftables. No es obligatorio en todos los clústeres: una implementación de red equivalente puede sustituirlo. El modo IPVS se declaró obsoleto en Kubernetes 1.35.

#### 3. Container Runtime
kubelet se comunica mediante Container Runtime Interface (CRI) con un runtime como containerd o CRI-O para ejecutar los contenedores de los Pods. Kubernetes eliminó dockershim, integrado en el proyecto, en v1.24. Si se usa Docker Engine como runtime, una opción es el adaptador compatible con CRI cri-dockerd.

---

## La unidad mínima de Kubernetes: la importancia del "Pod"

En Kubernetes, los contenedores nunca se despliegan directamente. En su lugar, se utiliza el concepto de **Pod**. Un Pod es la unidad de despliegue más pequeña en Kubernetes.

¿Por qué se introdujo el concepto de Pod en lugar de manejar los contenedores directamente?
Es para "ejecutar múltiples procesos fuertemente acoplados en el mismo entorno".

Un solo Pod puede contener uno o más contenedores. Un grupo de contenedores dentro del mismo Pod comparte lo siguiente:
- **Espacio de nombres de red (Network Namespace)**: La misma dirección IP y espacio de puertos (pueden comunicarse entre sí a través de localhost).
- **Volúmenes de almacenamiento (Storage Volumes)**: Los contenedores de un Pod pueden compartir datos si el manifiesto define un volumen y lo monta en cada contenedor que lo necesite. Los volúmenes no se montan automáticamente en todos los contenedores.

### Patrón Sidecar

El mayor beneficio que ha traído el concepto de Pod es la realización de patrones de diseño de contenedores como el **Patrón Sidecar**.
Sin modificar el contenedor principal de la aplicación, puedes añadir un "contenedor sidecar" en el mismo Pod para realizar tareas auxiliares (reenvío de registros, cifrado de tráfico o proxies, sincronización de datos, etc.).

En el modo sidecar de una malla de servicios, se puede añadir a los Pods un proxy como Envoy para gestionar el tráfico o proporcionar TLS mutuo sin cambiar el código de la aplicación. Los sidecars no son obligatorios en todas las mallas; también existen diseños sin sidecar.

---

## Documentación oficial

- [Arquitectura de Kubernetes](https://kubernetes.io/docs/concepts/architecture/)
- [Controladores](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Entornos de ejecución de contenedores](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Buenas prácticas para Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services y proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg y Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Conclusión: abstracción de infraestructura y ecosistema


Kubernetes es una plataforma para gestionar de forma declarativa cargas de trabajo en contenedores. Su API común puede facilitar el traslado entre entornos, pero no elimina las diferencias de almacenamiento, red, identidad ni operación. La portabilidad depende también de las funciones específicas del proveedor y del diseño del sistema.
Herramientas como Helm, Argo CD o Flux y Prometheus forman un ecosistema amplio. Kubernetes también implica costes de aprendizaje y operación, por lo que conviene evaluar si se ajusta a la escala y las necesidades de la carga de trabajo.

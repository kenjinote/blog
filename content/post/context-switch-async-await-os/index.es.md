---
title: "El costo del cambio de contexto y el procesamiento asíncrono (async/await)"
description: "La gestión de procesos e hilos del sistema operativo y la razón de ser del bucle de eventos."
date: 2026-09-27T14:20:15+09:00
slug: context-switch-async-await-os
categories: ["computer-science", "algorithms"]
tags: ["tech", "os", "async", "concurrency", "performance"]
image: eyecatch.jpg
---

En el desarrollo de software moderno, el rendimiento y la escalabilidad son temas importantes inseparables. Especialmente en servidores web de alto tráfico y sistemas que manejan comunicación en tiempo real, "cuán eficientemente se procesan las solicitudes" determina la vida o muerte del sistema.

Una forma de abordar este problema es usar sintaxis de procesamiento asíncrono como `async` / `await`, disponible en muchos lenguajes modernos. Asignar un hilo por conexión puede ser adecuado en algunos casos; pero, al crecer el número de conexiones y los tiempos de espera, los recursos destinados a hilos y memoria pueden convertirse en un problema, y otros modelos de concurrencia pueden resultar útiles.

La respuesta está profundamente arraigada en el mecanismo y costo del "cambio de contexto" (context switch) a nivel del kernel del sistema operativo (SO), así como en las restricciones de la arquitectura del hardware. En este artículo, exploraremos a fondo desde los mecanismos de gestión de procesos e hilos del SO, pasando por los costos de hardware del cambio de contexto, el problema C10K, la arquitectura orientada a eventos (epoll/kqueue), hasta los mecanismos de corrutinas en el espacio de usuario y `async/await`.

## 1. Fundamentos de la gestión de procesos e hilos del SO

### 1.1 ¿Qué es un proceso?
Un proceso es una unidad del sistema operativo para gestionar un programa en ejecución, sus recursos y su estado de ejecución. Muchos sistemas operativos asignan un espacio de direcciones virtuales a cada proceso, aunque los procesos también pueden compartir regiones mediante mecanismos como la memoria compartida. Las estructuras y los nombres internos dependen de la implementación; PCB es un modelo conceptual, y no siempre es exacto decir que el proceso posee un único conjunto de registros. Linux representa principalmente los procesos e hilos ejecutables como tareas gestionadas con estructuras como `task_struct`.

### 1.2 La aparición de los hilos y la reducción de peso
Los hilos permiten organizar varios flujos de ejecución dentro de un proceso. Algunos sistemas operativos usan `fork` para crear procesos, pero la concurrencia no siempre ha requerido usar procesos exclusivamente. El costo relativo de crear y cambiar entre procesos e hilos depende del sistema operativo, la implementación y la carga de trabajo.

Los hilos de un mismo proceso suelen compartir el espacio de direcciones virtuales y regiones como el heap. Cada hilo tiene su propia pila y estado de ejecución, incluida la posición de instrucción y los registros. La forma de representar y gestionar los hilos depende de cada sistema operativo; TCB es un término conceptual, no el nombre universal de una estructura del kernel.

```mermaid
graph TD
    P[Proceso] --> T1[Hilo 1]
    P --> T2[Hilo 2]
    P --> T3[Hilo 3]
    
    T1 -.-> S1[Pila/Registros propios]
    T2 -.-> S2[Pila/Registros propios]
    T3 -.-> S3[Pila/Registros propios]
    
    P ==> M[Memoria compartida: Heap, Código, Datos]
```

Al compartir memoria, los costos de creación de hilos y de comunicación se redujeron drásticamente en comparación con los procesos, pero el overhead fundamental del "programador (scheduler) y el cambio realizado por el kernel" siguió existiendo.

## 2. El verdadero costo del cambio de contexto

En un SO multitarea, para dar la ilusión de que se están ejecutando simultáneamente múltiples hilos en un número limitado de núcleos de CPU, los hilos en ejecución se cambian rápidamente en porciones de tiempo (time slicing). Además, cuando un hilo espera (se bloquea) la finalización de E/S de disco o comunicación de red, el SO realiza un cambio para ceder la CPU a otro hilo. A este trabajo de cambio se le llama **cambio de contexto (Context Switch)**.

El cambio de contexto tiene un costo, pero su magnitud depende de la CPU, el sistema operativo y la carga de trabajo. Además de guardar y restaurar el estado, el coste medido también depende de la planificación, la sincronización y la localidad de caché.

### 2.1 Guardado y restauración de registros y estados
Al cambiar de hilo, el kernel conserva el estado del procesador necesario para reanudar la ejecución interrumpida y restaura el estado del siguiente hilo. Los detalles y el estado que se guarda varían según la CPU, el sistema operativo y el tipo de cambio, por lo que no hay una cantidad fija de ciclos que describa el costo. La entrada y salida del kernel, la planificación, la sincronización y la localidad de caché también afectan las mediciones.

### 2.2 Gestión del TLB (Translation Lookaside Buffer)
El TLB almacena en caché traducciones de direcciones virtuales. Al cambiar a otro espacio de direcciones es necesario gestionarlo, pero no necesariamente se borran todas las entradas cada vez. Funciones de hardware como PCID y optimizaciones del sistema operativo pueden etiquetar las entradas para reutilizarlas o invalidar solo ciertos rangos. Un fallo del TLB puede requerir recorrer la tabla de páginas, pero no todas las traducciones tras un cambio de proceso requieren hacerlo.

### 2.3 Caché de CPU y localidad de datos
El cambio de hilo no invalida por sí mismo la caché de la CPU. Sin embargo, si el siguiente hilo usa datos diferentes, la competencia por la capacidad de la caché o una menor localidad pueden aumentar los fallos de caché. El efecto depende de la CPU, la ubicación de los hilos, los conjuntos de datos y la carga de trabajo.

Por tanto, los cambios de contexto tienen costos directos, como guardar y restaurar el estado, y también pueden tener costos indirectos si empeora la localidad de caché o del TLB. Para determinar cuál predomina hay que medir el entorno y la carga de trabajo concretos.

## 3. El problema C10K y los límites del "Hilo por Conexión"

En los inicios de la popularización de Internet, los servidores web (por ejemplo, el primer Apache) adoptaron el modelo de **"asignar un hilo del SO (o proceso) para cada conexión de red"** (Thread-per-connection).

Este modelo tenía la ventaja de que el código era muy simple. Al llamar a una función para leer datos de la red, el hilo simplemente se bloqueaba (dormía) hasta que llegaban los datos.

```c
// Pseudocódigo del modelo Thread-per-connection
void handle_connection(int socket) {
    char buffer[1024];
    // Este hilo es bloqueado (detenido) por el kernel hasta que llegan datos
    int bytes = read(socket, buffer, 1024); 
    process_data(buffer, bytes);
    write(socket, response);
}
```

Al aumentar el número de conexiones, asignar un hilo del sistema operativo a cada una puede hacer que recursos como el espacio de direcciones de las pilas, la planificación y la sincronización se conviertan en un problema. Este desafío de diseño se conoce como el **problema C10K**. No existe un umbral universal en el que 10.000 conexiones necesariamente fallen; el resultado depende del sistema operativo, la configuración, la actividad de las conexiones y el uso de memoria.

### Razón del límite 1: Agotamiento de la memoria
Los hilos del sistema operativo suelen necesitar espacio de direcciones virtuales para la pila y otros recursos de gestión. Los valores predeterminados varían según el sistema operativo, el runtime y la configuración; el espacio virtual reservado no necesariamente ocupa la misma cantidad de memoria física residente. No se puede deducir que se necesiten decenas de GB solo a partir del número de conexiones: hay que revisar el uso real de las pilas y la configuración.

### Razón del límite 2: Tormenta de cambios de contexto
Con cargas en las que muchos hilos pasan a estar ejecutables con frecuencia, la planificación, los cambios de hilo y la localidad de los datos pueden afectar el rendimiento. Pero tener muchos hilos dormidos mientras esperan E/S no significa por sí solo que la mayor parte del tiempo de CPU se consuma en cambios. Hay que medir la carga para identificar el cuello de botella real.

## 4. Arquitectura orientada a eventos y E/S no bloqueante

Para resolver el problema C10K, surgió un modelo que combinaba la **arquitectura orientada a eventos (Event-Driven Architecture)** y la **E/S no bloqueante**. Nginx, Node.js, Redis, entre otros, adoptaron esta arquitectura para lograr un rendimiento abrumador.

### 4.1 E/S no bloqueante
Al operar un socket en modo no bloqueante, incluso si los datos aún no han llegado, el kernel no bloquea el hilo y devuelve un error inmediatamente (`EAGAIN` o `EWOULDBLOCK`). Esto permite que un hilo no entre en estado de espera y pueda continuar con otros procesos.

### 4.2 Mecanismos de notificación de eventos a nivel del kernel (epoll / kqueue)
Sin embargo, preguntar (hacer polling) repetidamente "¿Han llegado datos?" a decenas de miles de sockets no bloqueantes es extremadamente ineficiente.

Por lo tanto, el kernel del SO proporcionó llamadas al sistema avanzadas para la **multiplexación de E/S (I/O Multiplexing)**.
- Linux: **`epoll`**
- BSD/macOS: **`kqueue`**
- Windows: **IOCP (I/O Completion Ports)**

Con `select` y `poll`, el llamador proporciona el conjunto de descriptores vigilados en cada llamada y examina los resultados, lo que puede añadir trabajo cuando el conjunto es grande. Linux `epoll` mantiene en el kernel una lista de interés y otra de descriptores listos, e informa de los que están listos; resulta adecuado para conjuntos grandes de descriptores. No es preciso describir todo `epoll` como O(1): los costos dependen de la operación, los registros y la cantidad de eventos procesados.

### 4.3 El nacimiento del bucle de eventos
La combinación de notificaciones de eventos y E/S no bloqueante puede permitir que unos pocos hilos gestionen muchas conexiones. Un bucle de eventos espera las notificaciones y ejecuta las tareas correspondientes. El número adecuado de hilos y la capacidad de conexiones dependen de la carga de trabajo y del runtime.

```mermaid
graph TD
    Start["Inicio del bucle de eventos"] --> Wait["Esperar evento con epoll_wait() etc. (Delegado al SO)"]
    Wait -- "Evento ocurrido (ej: recepción en socket)" --> Dispatch["Encolar callbacks o tareas"]
    Dispatch --> Execute["Sacar de la cola y ejecutar procesamiento"]
    Execute -- "Emitir E/S no bloqueante" --> Start
```

Un bucle de eventos colabora con los mecanismos de notificación del sistema operativo para procesar eventos. Esto puede evitar dedicar un hilo a cada conexión, pero no elimina las llamadas al sistema, la planificación ni los cambios de contexto del sistema operativo. Tampoco se busca llevar la CPU al límite: el diseño permite gestionar conexiones inactivas con menos recursos de ejecución.

## 5. Corrutinas en el espacio de usuario y async/await

La arquitectura orientada a eventos fue una solución perfecta en términos de rendimiento, pero trajo un gran sufrimiento a los programadores. Eso es el **Infierno de Callbacks (Callback Hell)**.

Cada vez que se realizaba una operación de E/S, era necesario registrar una función de callback, lo que dividía el flujo de ejecución del código y dificultaba el manejo de errores y la gestión compleja de estados.

### 5.1 Traslado de corrutinas y cambios de contexto al espacio de usuario
Para resolver esta complejidad mientras se mantenía el rendimiento, se popularizó el concepto de "**Corrutinas (Coroutine)**" o "**Hilos Verdes (Green Thread)**". Un ejemplo representativo son las Goroutines del lenguaje Go.

Las goroutines de Go son un ejemplo de cómo un runtime puede asignar muchas unidades lógicas de ejecución a un conjunto menor de hilos del sistema operativo. El tratamiento de la E/S bloqueante depende del runtime y de la API: el runtime puede ejecutar otra unidad, el hilo del sistema operativo puede bloquearse o se puede usar notificación de eventos. La planificación en espacio de usuario puede evitar cambios del planificador del kernel en algunos casos, pero no siempre evita las llamadas al sistema o los cambios de contexto del sistema operativo. Los costos deben medirse para la implementación y el entorno concretos, no expresarse como un número fijo de nanosegundos.

### 5.2 async/await: Suspensión y reanudación del trabajo asíncrono
Además, muchos lenguajes modernos (C#, JavaScript/TypeScript, Python, Rust, etc.) introdujeron `async` y `await`, integrando este procesamiento asíncrono como sintaxis del lenguaje.

La sintaxis `async/await` facilita expresar los puntos de suspensión y reanudación del código asíncrono. Las transformaciones del compilador, los modelos Future/Promise y la planificación del runtime dependen de cada implementación. Usar una función asíncrona no garantiza por sí solo un bucle de eventos concreto ni el uso de `epoll`.

Si el Future o Promise que se espera aún no está listo, la función asíncrona puede suspenderse y devolver el control al planificador de su runtime. La forma de guardar el estado y de notificar que terminó la E/S varía según el lenguaje y el runtime. En Rust, si `poll` de un Future devuelve `Pending`, el executor programa otra llamada a `poll` más adelante. Si el Future ya está listo, `await` puede no suspender la ejecución.

```rust
// Ejemplo conceptual de async en Rust; para ejecutarlo se necesitan los tipos, traits y executor adecuados
async fn fetch_data() -> Result<Data, Error> {
    // Iniciar conexión de red asincrónicamente
    let mut stream = TcpStream::connect("example.com").await?; 
    // Si el Future devuelve Pending, la función puede suspenderse; el executor volverá a hacer poll más adelante.
    
    let mut buffer = Vec::new();
    // Este ejemplo usa una API de lectura asíncrona; await por sí solo no garantiza que todas las API sean no bloqueantes.
    stream.read_to_end(&mut buffer).await?;
    
    Ok(parse(buffer))
}
```

En Rust, una `async fn` devuelve un Future y el compilador genera un tipo anónimo que conserva su estado. El costo real depende de dónde se almacena el Future, las decisiones de asignación, el executor y la implementación de E/S; no siempre se elimina o minimiza la asignación dinámica.

## 6. Desafíos del procesamiento asíncrono: "El color de las funciones (What Color is Your Function?)"

`async/await` es poderoso, pero no es una bala de plata. El desafío arquitectónico más conocido es el "problema de la coloración de funciones".

En algunos lenguajes, para esperar una operación asíncrona la función que la llama también debe ser asíncrona (el problema de la coloración de funciones); para cruzar a una API síncrona puede hacer falta un puente explícito, como iniciar un executor. Las reglas y soluciones concretas dependen del lenguaje y del runtime.

En un executor con planificación cooperativa, el trabajo intensivo de CPU que no cede el control durante mucho tiempo puede retrasar otras tareas en el mismo hilo de ejecución. Puede trasladarse a un pool de hilos separado o dividirse en partes que cedan el control. El tratamiento de la E/S bloqueante también depende del executor; no es una regla universal para todos los entornos asíncronos.

## 7. Conclusión

`async` / `await` es una de varias formas de organizar operaciones con mucha latencia. El rendimiento depende del sistema operativo, el lenguaje, el runtime, la implementación de E/S y la carga de trabajo.

- Para reducir, en algunos casos, los recursos de pila y planificación que requiere asignar un hilo del sistema operativo a cada conexión.
- Para conservar los **recursos de memoria (pilas de hilos)** que se agotan.
- Algunos runtimes usan mecanismos de notificación del sistema operativo como **epoll/kqueue/IOCP**.
- Y para **liberar a los desarrolladores** de la complejidad de los callbacks asíncronos.

`async/await` es un diseño que combina notificaciones de E/S del sistema operativo, planificación del runtime y funciones del lenguaje. Comprender sus mecanismos y límites, y medir la carga de trabajo objetivo, ayuda a elegir un modelo de concurrencia adecuado.

## Referencias

- [Manual de Linux: epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Documentación del kernel de Linux: caché y TLB](https://www.kernel.org/doc/html/latest/core-api/cachetlb.html)
- [Documentación del kernel de Linux: aislamiento de tablas de páginas y PCID](https://www.kernel.org/doc/html/v5.18/x86/pti.html)
- [Referencia de Rust: expresiones await](https://doc.rust-lang.org/reference/expressions/await-expr.html)
- [Go: Effective Go, goroutines](https://go.dev/doc/effective_go)

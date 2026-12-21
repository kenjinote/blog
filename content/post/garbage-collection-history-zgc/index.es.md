---
title: "La historia de la evolución de la recolección de basura (GC)"
description: "Desde Mark & Sweep hasta los actuales ZGC/Shenandoah. Una explicación detallada de las dificultades de la gestión manual de memoria hasta las últimas tecnologías que logran tiempos de pausa de milisegundos."
date: 2026-09-27T14:20:15+09:00
slug: garbage-collection-history-zgc
categories: ["computer-science", "algorithms"]
tags: ["tech", "garbage-collection", "memory-management", "java", "performance"]
image: eyecatch.jpg
---

# La historia de la evolución de la recolección de basura (GC): desde la gestión manual hasta ZGC

En el desarrollo de software moderno, el hecho de que podamos programar sin preocuparnos por la gestión de memoria se debe enteramente a la evolución de una tecnología llamada "Recolección de basura" (Garbage Collection, GC). Muchos de los lenguajes de programación ampliamente utilizados hoy en día, como Java, C#, Python, JavaScript y Go, tienen incorporada alguna forma de recolección de basura.

Sin embargo, el camino para llegar aquí no fue en absoluto fácil. Comenzó en una época en la que los propios programadores controlaban por completo la asignación y liberación de memoria, y es una historia de automatización gradual de la gestión de la memoria mientras se luchaba contra numerosos errores que surgían a medida que los programas se volvían más complejos.

En este artículo, desentrañaremos la historia de la gestión de memoria en ciencias de la computación, profundizando en el proceso de evolución desde las limitaciones de la gestión manual de memoria, pasando por el conteo de referencias (Reference Counting), Mark and Sweep, GC generacional, G1GC, hasta las asombrosas tecnologías modernas como ZGC y Shenandoah, todo ello explicado desde la perspectiva de algoritmos y arquitectura.

---

## 1. La era del caos: La gestión manual de memoria y sus límites

En entornos sin recolección de basura por rastreo, como C y C++, los programadores gestionan explícitamente la asignación de memoria y la vida útil de los objetos. Rust utiliza otro enfoque: el compilador comprueba las reglas de propiedad y préstamo.

### El mundo de `malloc` y `free`

En el lenguaje C, la familia de funciones `malloc` se usa para la asignación dinámica de memoria, y `free` se usa para su liberación.

```c
#include <stdlib.h>
#include <stdio.h>

void process_data() {
    // Asignar memoria en el heap (montículo) para 100 enteros
    int* data = (int*)malloc(100 * sizeof(int));
    if (data == NULL) {
        // Manejo de error si falla la asignación de memoria
        return;
    }

    // Procesamiento utilizando los datos
    for (int i = 0; i < 100; i++) {
        data[i] = i * 2;
    }

    // Liberar la memoria cuando el procesamiento haya terminado
    free(data);
}
```

La mayor ventaja de este enfoque es el "control" y el "rendimiento". Los programadores solicitan explícitamente la asignación y la liberación de memoria. En los primeros sistemas informáticos con estrictas limitaciones de hardware, este control explícito era especialmente importante.

### Los tres grandes pecados causados por la gestión manual

Sin embargo, a medida que la escala del software se inflaba a decenas de miles o millones de líneas de código y múltiples hilos se entrelazaban de manera compleja, la gestión manual de la memoria comenzó a superar los límites cognitivos humanos. Como resultado, comenzaron a ocurrir con frecuencia errores graves como los siguientes:

1. **Fuga de memoria (Memory Leak)**
   Es el problema de olvidar liberar la memoria asignada. Si se produce una fuga de memoria en una aplicación de servidor de larga duración, la memoria disponible disminuirá gradualmente y, finalmente, el sistema operativo cerrará el proceso a la fuerza (OOM: Out Of Memory).

2. **Punteros colgantes (Dangling Pointers) y Use-After-Free**
   Es un error en el que se continúa utilizando un puntero que apunta a un área de memoria a pesar de que la memoria se liberó con `free`. Es posible que se hayan asignado nuevos datos a la región de memoria liberada, y si se accede a ella o se escribe en ella, se destruirán datos completamente no relacionados. Esto se convirtió en un caldo de cultivo para vulnerabilidades de seguridad (como la ejecución de código arbitrario).

3. **Doble liberación (Double Free)**
   Es el problema de llamar a `free` dos veces para la misma área de memoria. Esto destruye las estructuras de datos internas del asignador de memoria (como la lista libre), causando bloqueos (crashes) o fallos de seguridad fatales.

```c
// Ejemplo de Use-After-Free
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
// ... procesamiento complejo ...
*ptr = 100; // ¡Peligro! Escritura en un área ya liberada
```

Para hacer frente a estos problemas, se introdujeron en C++ conceptos como RAII (Resource Acquisition Is Initialization) y punteros inteligentes (smart pointers), pero la recolección de basura nació de la idea: "¿No podemos quitarle la gestión de la memoria al programador y dejarla al sistema desde el principio?".

---

## 2. El primer paso hacia la automatización: Conteo de referencias (Reference Counting)

El primer enfoque importante para superar las limitaciones de la gestión manual de memoria es el "conteo de referencias". Hoy en día, todavía se usa ampliamente en lenguajes como Python, PHP, Objective-C/Swift (ARC: Automatic Reference Counting) y `std::shared_ptr` de C++.

Los detalles de implementación varían. CPython y PHP usan recolectores de ciclos además del conteo de referencias. ARC de Swift/Objective-C y `std::shared_ptr` de C++ funcionan de otra manera; sus modelos de propiedad tampoco son idénticos.

### Principio básico del conteo de referencias

Lo siguiente es un modelo simplificado. Se cuentan las referencias fuertes, no el número de variables. La ubicación y actualización del contador dependen de la implementación; puede estar en la cabecera del objeto o en un bloque de control de propiedad compartida.

- Cuando se crea un nuevo objeto y se asigna a una variable, el recuento se establece en `1`.
- Cuando otra variable comienza a referenciar a ese objeto, el recuento aumenta en `+1`.
- Cuando la variable sale de su alcance o se pierde la referencia, el recuento disminuye en `-1`.
- Cuando el contador de referencias fuertes llega a `0`, ya no quedan referencias fuertes propietarias y, normalmente, se destruye el objeto. El momento y la forma en que el asignador devuelve memoria al sistema operativo dependen del asignador.

```mermaid
graph TD;
    Root1["Variable Raíz (Alcance)"] -- "ref count: 2" --> ObjA["Objeto A"];
    Root2["Otra variable"] -- "ref count: 2" --> ObjA;
    ObjA -- "ref count: 1" --> ObjB["Objeto B"];
```

### Ventajas y desventajas del conteo de referencias

**Ventajas:**
1. **Liberación determinista:** Como la memoria se libera en el instante en que las referencias llegan a cero, es fácil predecir el ciclo de vida de los recursos.
2. **Efecto en el tiempo de pausa (Pause Time):** El conteo de referencias normalmente no requiere una fase STW que recorra todo el montón. Sin embargo, las actualizaciones del contador y la destrucción al llegar a cero ocurren durante la operación; las liberaciones en cascada pueden causar una pausa larga.

**Desventajas:**
1. **Sobrecoste de actualización del contador:** Añadir o eliminar una referencia requiere actualizar el contador. Si varios hilos comparten un objeto, pueden ser necesarias operaciones atómicas u otra sincronización, cuyo coste puede afectar al rendimiento.
2. **Referencias circulares:** El conteo de referencias por sí solo no puede recuperar un ciclo que ya no sea accesible desde fuera. Hace falta un recolector de ciclos o diseñar la propiedad para romper los ciclos de referencias fuertes.

CPython y PHP también usan recolectores de ciclos. Con ARC de Swift/Objective-C y `std::shared_ptr` de C++, puede ser necesario usar referencias débiles, como `std::weak_ptr`, para romper ciclos de referencias fuertes.

---

## 3. El desafío de la erradicación: Mark and Sweep (Marcado y barrido) y Tracing GC

El "Tracing Garbage Collection" (Recolección de basura por rastreo) es lo que resolvió fundamentalmente el problema de las referencias circulares y logró una verdadera gestión automática de la memoria, y su algoritmo representativo es "Mark and Sweep".

El artículo de John McCarthy sobre LISP, publicado en 1960, describe un sistema temprano de gestión automática de memoria. Mark & Sweep es uno de los algoritmos de recolección por trazado: marca los objetos alcanzables y recupera la memoria no marcada. Los recolectores modernos emplean algoritmos distintos; por ejemplo, Go usa Mark & Sweep, mientras que el GC principal de V8 usa Mark-Compact.

### El concepto de alcanzabilidad (Reachability)

Mark & Sweep no rastrea "quién está haciendo la referencia" como el conteo de referencias. En su lugar, toma decisiones de vida o muerte basándose en "si se puede alcanzar (Reachability) siguiendo el camino desde el punto de partida (raíz) del programa".

Los puntos de partida llamados **Raíces de GC (GC Roots)** incluyen lo siguiente:
- Variables locales en la pila de llamadas del hilo actualmente en ejecución
- Variables globales, variables estáticas (static)
- Registros de la CPU

### Las dos fases de Mark & Sweep

Como sugiere su nombre, el algoritmo consta de dos fases.

1. **Fase de marcado (Mark Phase):**
   A partir de las raíces del GC, rastrea los punteros y marca todos los objetos accesibles como "vivos (Live)". Esto se implementa frecuentemente estableciendo 1 bit (bit de marcado) en el encabezado del objeto.

2. **Fase de barrido (Sweep Phase):**
   Escanea (barre) toda la memoria del heap desde el principio hasta el final. Los objetos que no están marcados se consideran "basura (Garbage) a la que el programa ya no puede llegar", y esas áreas de memoria se recuperan y se devuelven a la lista libre (Free List). A los objetos que estaban marcados se les borra la marca para el próximo GC.

```mermaid
graph TD;
    Root["Raíz de GC"] --> Obj1["Objeto 1 (Marcado)"];
    Root --> Obj2["Objeto 2 (Marcado)"];
    Obj1 --> Obj3["Objeto 3 (Marcado)"];
    Obj4["Objeto 4 (No marcado / Basura)"] --> Obj5["Objeto 5 (No marcado / Basura)"];
    Obj5 --> Obj4;
```
*(En la figura anterior, Obj4 y Obj5 tienen una referencia circular, pero como no se pueden alcanzar desde la Raíz de GC, se recolectan juntos como basura.)*

### Stop-The-World (STW) y fragmentación

Mark & Sweep parecía ser la manera perfecta de resolver las referencias circulares, pero conllevaba un alto precio.

El primer coste es **Stop-The-World (STW)**. Si los hilos de la aplicación (mutadores) cambian las referencias entre objetos durante el marcado, el recolector puede pasar por alto objetos vivos. Por eso, las implementaciones sencillas de Stop-The-World detienen los hilos de la aplicación durante la GC para mantener la coherencia. La duración de la pausa depende del recolector, del heap y de la aplicación; puede ser considerable con heaps grandes.

El segundo precio a pagar es la **fragmentación de memoria**.
Los sitios de donde se recolectó la basura en la fase de barrido quedan esparcidos por todo el heap como un queso agujereado. Aunque la cantidad total de espacio libre es suficiente, no se puede asegurar un bloque de memoria grande y contiguo, lo que resulta en un OutOfMemoryError.

Para resolver esto, surgió un método llamado "Marcar y compactar (Mark and Compact)". Al mover los objetos vivos a un lado del área de memoria (compactación), se crean grandes áreas libres contiguas. Sin embargo, debido a que la ubicación del objeto (dirección de memoria) cambia, es necesario un proceso para reescribir todos los punteros que apuntan a ese objeto, lo que causó un STW aún más largo.

---

## 4. El nacimiento del GC generacional y la introducción de la heurística

Para superar la ineficiencia de que Mark & Sweep tenga que "escanear todo el heap cada vez", se inventó la "Recolección de basura generacional (Generational GC)". Se puede decir que es una de las heurísticas (optimizaciones basadas en la experiencia) más exitosas en informática.

### La hipótesis generacional débil (Weak Generational Hypothesis)

Los investigadores de IBM y otros realizaron perfiles de memoria de varias aplicaciones y descubrieron una regla muy poderosa.

**"La mayoría de los objetos recién asignados se vuelven innecesarios de inmediato (tienen una vida corta)."**
**"Los objetos antiguos tienden a sobrevivir más tiempo."**

Por ejemplo, las cadenas de texto creadas temporalmente dentro de un bucle o los objetos DTO que almacenan los valores de retorno de los métodos se convierten en basura unos milisegundos después. Por otro lado, los datos almacenados en caché o los grupos de conexiones (connection pools) sobreviven hasta que finaliza la aplicación.

### División del heap: Jóvenes (Young) y Viejos (Old)

Basándose en esta hipótesis, el GC generacional divide lógicamente la memoria del heap.

1. **Generación Joven (Young Generation):**
   Aquí es donde se colocan inicialmente los objetos recién creados. El espacio Young se divide a su vez en el "Espacio Eden" y dos "Espacios Survivor (From/To)".
   Los objetos se asignan primero a Eden. Cuando Eden se llena, se produce un **Minor GC**.
   En el Minor GC, Mark & Copy se ejecuta solo dentro del espacio Young. Los objetos sobrevivientes se mueven al espacio Survivor, y solo los objetos que sobreviven a varios Minor GC allí (es decir, han envejecido) son promovidos (Promotion) al espacio Old como "objetos longevos".
   Como hay muchos objetos de vida corta, quedan muy pocos objetos sobrevivientes en el espacio Young, por lo que la copia se completa rápidamente y el tiempo STW se puede mantener extremadamente corto.

2. **Generación antigua (Old Generation / Tenured):**
   Es el área donde se colocan los objetos longevos. En los recolectores generacionales clásicos, que se recoja la generación Old o todo el heap depende de la ocupación, el espacio disponible y las condiciones específicas del recolector. La regla «Old se llena y entonces hay Full GC» es una simplificación; el significado y los desencadenantes de Major GC y Full GC varían según el recolector.
   Un Full GC puede tardar. El GC generacional recupera los objetos de vida corta en Young y busca reducir la frecuencia de recolección de Old, aunque la frecuencia real depende de la aplicación y del comportamiento del recolector.

```mermaid
graph TD;
    subgraph "Generación Joven (Young Generation)"
    Eden["Espacio Eden"]
    S0["Survivor 0 (From)"]
    S1["Survivor 1 (To)"]
    end
    subgraph "Generación Antigua (Old Generation)"
    Old["Espacio Tenured (Tenured Space)"]
    end
    Eden -- "Minor GC (Sobrevive)" --> S0;
    S0 -- "Minor GC (Sobrevive)" --> S1;
    S1 -- "Umbral de edad alcanzado" --> Old;
```

### Optimización a través de la Tabla de Tarjetas (Card Table)

Para hacer realidad el GC generacional, hubo otro desafío técnico: "Si un objeto en el espacio Old hace referencia a un objeto en el espacio Young, ¿cómo podemos ejecutar un GC (Minor GC) solo en el espacio Young de forma segura?". Si solo hiciéramos el rastreo desde las raíces del GC, tendríamos que escanear todo el espacio Old.

Para resolverlo se introdujo una estructura llamada «Card Table». La generación Old se divide en tarjetas pequeñas. Una Write Barrier marca una tarjeta como «Dirty» al escribir una referencia de Old a Young. En un Minor GC se revisan esas tarjetas además de las raíces del GC, lo que reduce la necesidad de recorrer toda la generación Old cada vez.

Con la aparición de GC generacionales (como CMS: Concurrent Mark Sweep), Java ganó una cuota abrumadora en el ámbito empresarial.

---

## 5. Abordando los heaps de gran capacidad: El auge de G1GC (Garbage-First GC)

A medida que caía el precio de la memoria y la memoria de los servidores crecía enormemente de unos pocos GB a decenas o cientos de GB, la arquitectura de GC generacional tradicional se enfrentó a un nuevo obstáculo.
Cuando ocurre un Full GC en un heap de decenas de GB, incluso si se usa un GC concurrente (paralelo) como CMS, se produce un STW que dura varios segundos al resolver la fragmentación (compactación).

Para resolver esto, **G1GC (Garbage-First GC)** fue adoptado como el recolector de basura predeterminado a partir de Java 9.

### Arquitectura basada en Regiones (Region)

La mayor característica de G1GC es que abandonó la división física de bloques de memoria grandes y contiguos tradicionales: "Espacio Young" y "Espacio Old".
En cambio, todo el heap se dividió en miles de pequeñas áreas del mismo tamaño (generalmente de 1 MB a 32 MB) llamadas "Regiones (Regions)", similares a las casillas de un tablero de ajedrez.

Cada región tiene dinámicamente la función de Eden, Survivor o Old.

### Significado de "Garbage-First" y el modelo predictivo

El nombre de G1GC, "Garbage-First" (Basura Primero), proviene de su estrategia de recolección.
G1GC, mediante el marcado concurrente (el procesamiento de marcado se ejecuta en paralelo con la ejecución de la aplicación), calcula constantemente "cuántos objetos basura contiene cada región (o cuán pocos objetos sobrevivientes hay)".

Durante el GC, G1GC no compacta todo el heap a la vez, sino que **"prioriza la recolección de las regiones con la mayor cantidad de basura y la mejor eficiencia de recolección (las que tienen menos objetos sobrevivientes)"**.

Además, G1GC tiene la característica de un sistema de "tiempo real suave" que intenta adherirse a un "tiempo de pausa objetivo" especificado por el usuario (por ejemplo, 200 milisegundos). Basado en datos estadísticos de GC pasados, calcula heurísticamente "¿Cuántas regiones se pueden recolectar (copiar) esta vez en 200 milisegundos?", y determina dinámicamente el número de regiones a recolectar (CSet: Collection Set).



G1GC permite establecer un objetivo de pausa, pero no lo garantiza. La duración real varía según factores como el conjunto de raíces, el conjunto de recolección y el estado del heap.

---

## 6. La cúspide de los GC modernos: ZGC y Shenandoah abren el mundo de los milisegundos

G1GC mejoró la recolección en heaps grandes al seleccionar regiones y ofrecer un objetivo de pausa, pero no elimina las pausas ni su duración crece simplemente en proporción al tamaño del heap. Las pausas reales dependen del trabajo de recolección, del conjunto de raíces y de la carga de la aplicación. ZGC y Shenandoah están diseñados para ejecutar más trabajo en paralelo y mantenerlas cortas.

ZGC y Shenandoah son recolectores de baja latencia que ejecutan gran parte del trabajo en paralelo con la aplicación. La guía de Oracle para JDK 24 indica que ZGC no detiene los hilos de la aplicación durante más de un milisegundo. La guía de Shenandoah de OpenJDK explica que las pausas dependen en gran medida del recorrido y la actualización del conjunto de raíces. Son características de rendimiento, no garantías de plazos de tiempo real estricto.

### Reubicación concurrente (Concurrent Relocation)

En un recolector compactador que detiene la aplicación, después de mover objetos hay que actualizar las referencias para evitar que la aplicación use direcciones obsoletas. Los hilos de la aplicación se pausan durante este trabajo; de lo contrario, podrían acceder a un objeto en su dirección anterior.

ZGC y Shenandoah realizan gran parte de la reubicación de objetos y la actualización de referencias en paralelo con la aplicación. Así mantienen las pausas cortas, pero no las eliminan: aún pueden necesitarse pausas breves para preparar el ciclo, recorrer y actualizar las raíces y coordinar los hilos.

### Tecnología central de ZGC: Punteros coloreados (Colored Pointers) y Barreras de carga (Load Barriers)

ZGC, liderado por Oracle, emplea una tecnología revolucionaria llamada **Punteros Coloreados (Colored Pointers)** que aprovecha al máximo las características de la arquitectura de 64 bits. Desde JDK 24, ZGC es generacional; se eliminó su modo no generacional (JEP 490).

En configuraciones de 64 bits compatibles, el esquema de punteros coloreados de ZGC usa 44 bits para direcciones y permite un espacio de hasta 16 TB. El rango utilizable depende de la JVM y la plataforma. El diagrama está simplificado.

```
[ Sin usar ] [ Marcado0 ] [ Marcado1 ] [ Reasignado ] [ Finalizable ] [   Dirección del objeto (44 bits)   ]
   ...            1            0            0               0         1010101010101010...
```

Al cargar una referencia a un objeto, el código generado por el JIT o el compilador aplica una barrera de carga para comprobar los metadatos del puntero. Se implementa con instrucciones de máquina; no se inserta dinámicamente una pequeña instrucción ensambladora en cada lectura del código fuente.

**Funcionamiento de la Barrera de carga:**
1. El hilo de la aplicación lee el puntero.
2. Comprueba el "color (metadatos)" del puntero.
3. Si el objeto se está "moviendo a otra ubicación por el GC (o ya se ha movido, pero este puntero aún apunta a la dirección anterior)", la barrera de carga interviene.
4. Consulta una "Tabla de reenvío (Forwarding Table)" gestionada por ZGC y obtiene la nueva dirección correcta.
5. Reescribe el puntero en sí a la nueva dirección (Auto-reparación o Self-Healing) y devuelve el objeto en la nueva dirección a la aplicación.

Gracias a este mecanismo de autocorrección, los hilos de la aplicación pueden acceder al objeto correcto mientras los hilos del GC reubican objetos. La guía de Oracle dice que las pausas de ZGC son independientes del tamaño del heap, pero eso no significa que sean idénticas con cualquier tamaño: también influyen el procesamiento de raíces y la carga. La guía de Shenandoah de OpenJDK señala igualmente que el recorrido y la actualización de las raíces determinan en gran medida sus pausas.

### Tecnología central de Shenandoah: Punteros Brooks (Brooks Pointers)

Shenandoah GC, liderado por Red Hat, también implementa la reubicación concurrente, pero el enfoque es diferente.

Shenandoah coloca un puntero de reenvío llamado **Puntero Brooks (Brooks Pointer)** antes del área del encabezado de todos los objetos.
Normalmente, este puntero apunta a "sí mismo". Sin embargo, cuando el GC comienza a copiar el objeto a una nueva área, el puntero Brooks del objeto antiguo se reescribe de forma atómica a "la dirección del nuevo objeto".

Al hacer que la aplicación siempre pase a través de este puntero Brooks (Barreras de lectura y Barreras de escritura) cuando lee y escribe objetos, el sistema dirige el acceso de forma transparente al nuevo objeto incluso mientras se está moviendo.

---

## Conclusión: El futuro de la gestión de memoria

Comenzando desde la caótica era de `malloc/free` en C, Mark & Sweep que nació con LISP, GC generacional que apoyó las aplicaciones empresariales, G1GC que domestica los grandes heaps, y hasta ZGC y Shenandoah que lograron la máxima latencia baja.

La historia de la recolección de basura también refleja el reto de gestionar la complejidad del software. Los recolectores modernos aprovechan los avances de hardware y algoritmos para ejecutar gran parte del trabajo en paralelo y mantener cortas las pausas. Aún puede haber pausas breves para procesar las raíces y coordinar el trabajo, así que no es preciso afirmar que ya existe una recolección totalmente concurrente y sin pausas.

Aunque están surgiendo otros enfoques como la gestión estática de la memoria a través de un "modelo de propiedad en tiempo de compilación" como el de Rust, la recolección de basura seguirá siendo una infraestructura esencial para aplicaciones a gran escala que manejan gráficos de objetos dinámicos y complejos.
¿Por qué no dedicar un momento a reflexionar sobre los algoritmos de GC, que continúan gestionando la memoria de forma silenciosa pero con una técnica exquisita detrás de escena?

---
*References: [McCarthy's 1960 Lisp paper](https://www-formal.stanford.edu/jmc/recursive/), [Go GC guide](https://go.dev/doc/gc-guide), [V8 GC article](https://v8.dev/blog/trash-talk), [Oracle JDK 24 ZGC guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [OpenJDK Shenandoah performance guidelines](https://wiki.openjdk.org/display/shenandoah/Main), [JEP 333](https://openjdk.org/jeps/333), [JEP 189](https://openjdk.org/jeps/189), [JEP 439](https://openjdk.org/jeps/439), and [JEP 490](https://openjdk.org/jeps/490).*

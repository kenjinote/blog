---
title: "Arquitectura interna de SQLite: Cómo proteger transacciones en un solo archivo"
description: "Una guía práctica sobre cómo SQLite implementa B-tree, WAL y bloqueos en un solo archivo para lograr transacciones seguras."
date: 2026-09-25T16:11:50+09:00
slug: sqlite-internal-architecture
categories: ["technology", "engineering"]
tags: ["tech", "database", "sqlite", "architecture"]
image: eyecatch.jpg
---

## Introducción

En el desarrollo de software moderno, las bases de datos son indispensables. Entre ellas, "SQLite" es sin duda uno de los motores de bases de datos más utilizados en el mundo, presente en todo tipo de aplicaciones, desde aplicaciones para teléfonos inteligentes hasta sistemas integrados, navegadores web e incluso pequeños servidores web.

SQLite es una biblioteca que se ejecuta en el proceso de la aplicación, en lugar de funcionar como un servidor de bases de datos independiente. La base de datos principal suele almacenarse en un archivo, pero mientras está abierta también pueden usarse archivos auxiliares, como el journal de reversión o el WAL. Este modelo operativo difiere del de sistemas cliente-servidor como MySQL y PostgreSQL.

SQLite admite transacciones ACID y coordina las conexiones concurrentes cuando se usa con ajustes compatibles y sistemas de archivos locales. La concurrencia disponible y la durabilidad ante un corte eléctrico dependen del modo de journal, la sincronización, el VFS y el sistema de archivos.

En este artículo, profundizaremos en la estructura interna de SQLite (B-tree, WAL y mecanismos de bloqueo) y explicaremos desde una perspectiva práctica cómo se logra esta magia.

---

## 1. La magia del archivo único: Páginas y arquitectura B-tree

Para el sistema operativo, el archivo de datos de SQLite es solo un archivo binario. Sin embargo, internamente, SQLite divide y gestiona este archivo en bloques de tamaño fijo (generalmente 4KB) llamados "páginas".

### Estructura de las páginas

Todo el archivo está indexado por números de página que comienzan en 1. La página 1 es una página especial que contiene la información del encabezado de la base de datos (versión, tamaño de página, codificación, etc.) y el nodo raíz de una tabla especial (`sqlite_schema`) que almacena la información del esquema de la base de datos.

Las páginas cumplen distintas funciones en el archivo de base de datos, entre ellas:
- **Páginas B-tree**: almacenan claves y registros de tablas o índices.
- **Páginas de desbordamiento (overflow)**: guardan partes de registros o claves grandes que no caben en una página B-tree.
- **Páginas de lista libre (freelist)**: administran páginas que pueden reutilizarse tras una eliminación.
- **Páginas de mapa de punteros**: siguen referencias entre páginas para funciones relacionadas con auto-vacuum.

### Gestión de datos con B-tree

SQLite utiliza **árboles B** organizados por páginas tanto para las tablas como para los índices. En un árbol B de tabla, los datos de las filas se guardan en las páginas hoja; las páginas internas contienen punteros a páginas hijas y claves enteras que guían la búsqueda. En un árbol B de índice, las claves se almacenan tanto en páginas hoja como internas.

```mermaid
graph TD
    Root["Página raíz (Page N)"] --> Internal1["Página interna (Page X)"]
    Root --> Internal2["Página interna (Page Y)"]
    Internal1 --> Leaf1["Página hoja (Datos 1-10)"]
    Internal1 --> Leaf2["Página hoja (Datos 11-20)"]
    Internal2 --> Leaf3["Página hoja (Datos 21-30)"]
    Internal2 --> Leaf4["Página hoja (Datos 31-40)"]
```

Como la altura de un árbol B aumenta de forma logarítmica con la cantidad de datos, las búsquedas pueden requerir un número limitado de páginas incluso en tablas grandes. El número real de lecturas de disco depende de la altura del árbol, la caché, el tamaño de página y la búsqueda concreta.

---

## 2. Mecanismos para proteger las transacciones: Del Rollback Journal al WAL

Una de las tareas más importantes de una base de datos es la "resistencia a fallos (crashes)". Es necesario evitar que los datos queden en un estado inconsistente incluso si ocurre un corte de energía o el sistema operativo se congela a mitad de una escritura de datos.

SQLite ofrece dos modos de journal: el journal de reversión y WAL. WAL se incorporó en SQLite 3.7.0 y mejora la concurrencia entre lectores y escritores, con limitaciones y compensaciones que dependen del entorno y la carga de trabajo.

### El método antiguo: Rollback Journal

En el método Rollback Journal, antes de modificar los datos, el "estado anterior a la modificación" de las páginas que van a cambiar se copia en otro archivo (el archivo journal).
Si una transacción falla o hay un colapso, en el próximo inicio se usa este archivo journal para "revertir (rollback)" los cambios y recuperar la consistencia.

Con el journal de reversión, otras conexiones pueden seguir leyendo mientras quien escribe mantiene un bloqueo RESERVED. Para aplicar los cambios al archivo principal, el escritor necesita un bloqueo EXCLUSIVE, que impide temporalmente el acceso de otras conexiones. Si páginas salen de la caché antes del commit, este bloqueo puede mantenerse hasta que termine la transacción.

### El método nuevo: WAL (Write-Ahead Logging)

El modo WAL, introducido en SQLite 3.7.0, mejoró la concurrencia entre lectura y escritura.

En el modo WAL, las páginas modificadas no se escriben directamente en el archivo original de la base de datos, sino que se añaden a un archivo auxiliar separado, cuyo nombre normalmente se forma agregando «-wal» al nombre del archivo de la base de datos.

```mermaid
sequenceDiagram
    participant App as Aplicación
    participant DB as Archivo db
    participant WAL as Archivo db-wal
    
    App->>WAL: Inicio de transacción
    App->>WAL: Añadir página modificada (Write)
    Note over WAL: Los datos existen<br/>solo en WAL
    App->>WAL: Commit
    App->>DB: Lectura (Read)
    Note over App, DB: Los datos más recientes se<br/>obtienen consultando ambos (WAL y DB)
```

**Ventajas de WAL:**
1. **Mejora en la concurrencia**: Las escrituras se añaden al archivo `-wal`, por lo que un escritor y varios lectores pueden trabajar a la vez. WAL sigue permitiendo un solo escritor simultáneo y normalmente requiere que todas las conexiones estén en el mismo host, ya que usa memoria compartida; no debe usarse con bases de datos en sistemas de archivos de red.
2. **Comportamiento de escritura**: Las escrituras en WAL son principalmente anexos secuenciales y pueden ser más rápidas que con el journal de reversión en algunas cargas de trabajo. El rendimiento de lectura también depende del tamaño del WAL y de los checkpoints.

Un «**checkpoint**» copia los cambios acumulados en el WAL al archivo principal de la base de datos. Normalmente se ejecutan checkpoints automáticos cuando el WAL alcanza 1.000 páginas, aunque la configuración o los checkpoints explícitos pueden cambiar el momento. Las transacciones de lectura largas pueden impedir que avance un checkpoint y mantener grande el WAL.

---

## 3. Control del acceso simultáneo: Mecanismos de bloqueo

Cuando múltiples procesos (o hilos) acceden simultáneamente a SQLite, que es de un solo archivo, un mecanismo de bloqueo es esencial para prevenir conflictos de datos.

### Estados de bloqueo de SQLite

En el modo de journal de reversión, los bloqueos de archivos del sistema operativo usan estos cinco estados para proteger el archivo principal de la base de datos. En modo WAL, el mecanismo de concurrencia es distinto.

1. **UNLOCKED (Desbloqueado)**: La conexión no está accediendo a la base de datos.
2. **SHARED (Bloqueo compartido)**: Un bloqueo para leer datos. Múltiples conexiones pueden obtener un bloqueo SHARED simultáneamente (se permite la lectura concurrente).
3. **RESERVED (Bloqueo reservado)**: Un bloqueo que declara la intención de escribir datos en el futuro. Solo una conexión puede obtenerlo en toda la base de datos. Incluso en este estado, otras conexiones pueden seguir obteniendo bloqueos SHARED.
4. **PENDING (Bloqueo pendiente)**: Un estado en el que la escritura está lista y está esperando a que se liberen los bloqueos SHARED activos actualmente. Se bloquea la adquisición de nuevos bloqueos SHARED.
5. **EXCLUSIVE (Bloqueo exclusivo)**: Un bloqueo para realizar la escritura real. En este estado, ninguna otra conexión puede leer ni escribir.

### Escalada de bloqueos

Con una transacción diferida (DEFERRED), que es el comportamiento predeterminado, `BEGIN` no adquiere por sí solo un bloqueo en el modo de journal de reversión. La primera lectura adquiere SHARED y la primera escritura, RESERVED. SQLite puede necesitar PENDING y luego EXCLUSIVE cuando deba escribir páginas en la base principal o confirmar los cambios. Si páginas salen de la caché, esto puede ocurrir antes del commit. Esta descripción de cinco estados no se aplica directamente al modo WAL.

- La primera sentencia `SELECT` de una transacción diferida adquiere un bloqueo **SHARED** en el modo de journal de reversión.
- La primera sentencia de escritura de una transacción diferida adquiere un bloqueo **RESERVED** en el modo de journal de reversión.
- Cuando hay que escribir páginas en el archivo principal, SQLite intenta adquirir **EXCLUSIVE** pasando por **PENDING**. Si páginas salen de la caché, esto puede ocurrir antes del commit.

Si otro proceso mantiene un bloqueo SHARED durante mucho tiempo, el proceso de escritura no podrá obtener el bloqueo EXCLUSIVE y se producirá un error `SQLITE_BUSY` (la base de datos está bloqueada).

### Configuración del Busy Timeout

En el desarrollo de aplicaciones, la forma más sencilla y efectiva de lidiar con este error `SQLITE_BUSY` es establecer un **tiempo de espera (busy_timeout)**.

```sql
PRAGMA busy_timeout = 5000; -- Esperar 5000 milisegundos (5 segundos)
```

Para los conflictos de bloqueo que gestiona el busy handler, SQLite espera y reintenta hasta que vence el tiempo de espera. Si el conflicto continúa, devuelve `SQLITE_BUSY`; el timeout no evita todos los errores de bloqueo. La aplicación debe determinar qué operaciones se pueden reintentar con seguridad.

---

## 4. Mejores prácticas para maximizar el rendimiento

Una vez comprendida la estructura interna de SQLite, presentamos algunas configuraciones prácticas (PRAGMA) para maximizar el rendimiento y la seguridad de su aplicación.

### 1. Habilitación del modo WAL
WAL es una opción cuando varias conexiones necesitan leer y escribir concurrentemente. Tiene limitaciones, como el uso desde un mismo host, y no permite varios escritores simultáneos.
```sql
PRAGMA journal_mode = WAL;
```

### 2. Optimización del modo de sincronización
En modo WAL, `NORMAL` puede mejorar el rendimiento de escritura al evitar una sincronización en cada transacción. La base de datos se mantiene consistente, pero los commits recientes pueden perderse tras un fallo del sistema operativo o un corte eléctrico (menor durabilidad). Compárelo con `FULL` según los requisitos de la aplicación.
```sql
PRAGMA synchronous = NORMAL;
```

### 3. Aumento de la memoria caché
Ajuste el límite de la caché de páginas según la carga de trabajo y la memoria disponible. Un valor predeterminado sugerido habitual ronda los 2.000.000 bytes (unos 2 MB), no una cantidad fija de 2.000 páginas. `cache_size` se aplica a la conexión actual.
```sql
-- Un valor negativo establece el límite en KiB. El siguiente ejemplo equivale a unos 64 MiB.
PRAGMA cache_size = -65536; -- Límite aproximado para esta conexión
```

### 4. Lecturas más rápidas con mmap
La E/S mapeada en memoria (mmap) lee la base de datos mediante la memoria virtual del sistema operativo. Su efecto depende de la plataforma y de la carga de trabajo, así que no siempre acelera las lecturas. Las compilaciones y la configuración de SQLite imponen límites; mida el beneficio antes de activarla.
```sql
PRAGMA mmap_size = 268435456; -- Ejemplo: máximo de 256 MiB, sujeto a los límites del entorno
```

---

## Conclusión

Detrás de su apariencia extremadamente simple de ser un "archivo único", SQLite oculta una estructura de datos sofisticada basada en B-tree, una gestión avanzada de transacciones a través de WAL y un refinado mecanismo de bloqueo.

La idea de que "es ligero, por lo tanto no se puede usar para propósitos serios" es un gran malentendido. Comprendiendo correctamente su arquitectura interna y realizando las configuraciones adecuadas (como habilitar el modo WAL y configurar el tiempo de espera), SQLite ofrecerá un rendimiento y una estabilidad sorprendentes.

Para aplicaciones en un solo host o sistemas integrados, SQLite puede ser una opción sensata para su próximo proyecto.

## Referencias

- [SQLite Database File Format](https://www.sqlite.org/fileformat.html)
- [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [File Locking And Concurrency](https://www.sqlite.org/lockingv3.html)
- [PRAGMA Statements](https://www.sqlite.org/pragma.html)
- [Memory-Mapped I/O](https://www.sqlite.org/mmap.html)

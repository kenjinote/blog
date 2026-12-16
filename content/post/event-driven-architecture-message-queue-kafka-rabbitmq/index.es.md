---
title: "Arquitectura basada en eventos y colas de mensajes (Kafka, RabbitMQ)"
description: "El papel de los intermediarios de mensajes y el diseño basado en eventos que reduce el acoplamiento entre sistemas mediante comunicación asíncrona."
slug: "event-driven-architecture-message-queue-kafka-rabbitmq"
date: "2026-09-22T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "architecture"
    - "backend"
tags:
    - "event-driven"
    - "message-queue"
    - "kafka"
    - "rabbitmq"
    - "async"

---

# 1. Introducción a la arquitectura basada en eventos

Los sistemas de software modernos tienen una escala y complejidad sin precedentes. A medida que la arquitectura de [microservicios](/es/p/microservices-architecture-bff-api-gateway/) se convierte en la norma, la forma en que diseñamos la comunicación entre servicios es un factor crítico que determina el rendimiento, la disponibilidad y la mantenibilidad de todo el sistema. En este contexto, la **arquitectura basada en eventos** (Event-Driven Architecture: EDA) ha consolidado su posición como un poderoso paradigma para reducir el acoplamiento entre sistemas y lograr una alta escalabilidad.

# 2. Desafíos de la comunicación síncrona (REST / gRPC)

El enfoque más intuitivo para la comunicación entre servicios en [sistemas distribuidos](/es/p/cap-theorem-distributed-systems-tradeoff/) es la **comunicación síncrona** mediante API REST con solicitudes/respuestas HTTP, o gRPC como otra opción de RPC. Sin embargo, la comunicación síncrona presenta algunos desafíos inherentes.

## 2.1 Acoplamiento fuerte y fallas en cascada
En la comunicación síncrona, el llamador (cliente) y el llamado (servidor) están fuertemente acoplados en el tiempo. El cliente debe esperar hasta que el servidor responda, y si el servidor falla o su respuesta se retrasa debido a una alta carga, el impacto también se extiende al cliente. Si esto ocurre en cadena, existe el riesgo de provocar una **falla en cascada** que derribe todo el sistema.

## 2.2 Acumulación de latencia
En el procesamiento de transacciones en el que se llama a varios servicios secuencialmente, se suma la latencia de cada llamada. Por ejemplo, si en el procesamiento de un pedido se llama de forma síncrona a tres servicios: "verificación de inventario", "procesamiento de pago" y "gestión de envío", la suma de los tiempos de respuesta de cada servicio se convierte en el tiempo de espera del usuario.

## 2.3 Limitaciones de escalabilidad
Cuando se producen picos de tráfico temporales (tráfico en ráfagas), es difícil nivelar el tráfico en la comunicación síncrona, lo que obliga a escalar rápidamente los recursos de los servicios que reciben las solicitudes directamente. Si la escritura en la base de datos se convierte en un cuello de botella, la escalabilidad de todo el sistema se ve limitada.

# 3. Fundamentos de la arquitectura basada en eventos (EDA)

Para superar estos desafíos, surgió la **arquitectura basada en eventos**. En la EDA, los cambios de estado del sistema se representan como "eventos" y se intercambian de forma asíncrona entre componentes.

## 3.1 Modelo publicador-suscriptor (Pub/Sub)

El núcleo de la EDA es el **modelo publicador-suscriptor** (Pub/Sub). En este modelo, existe un "intermediario de mensajes" (message broker) que media los mensajes entre el creador del evento (publicador) y el consumidor del evento (suscriptor). El publicador solo necesita enviar el evento al intermediario y no necesita saber quién lo recibe. De manera similar, el suscriptor solo necesita recibir los eventos de su interés del intermediario y no necesita saber quién los publicó.

```mermaid
flowchart LR
    P1["Publicador A"] --> B["Intermediario de mensajes"]
    P2["Publicador B"] --> B
    B --> S1["Suscriptor X"]
    B --> S2["Suscriptor Y"]
    B --> S3["Suscriptor Z"]
```

Un broker o una cola puede almacenar mensajes temporalmente para absorber picos de tráfico, dentro de sus límites de capacidad y control de flujo. Aun así, hay que gestionar la saturación de la cola y los fallos posteriores.

## 3.2 Patrón de Event Sourcing

Un patrón de diseño importante relacionado con la EDA es el **Event Sourcing**. En las aplicaciones tradicionales basadas en CRUD, solo se guarda el "estado actual" de los datos en la base de datos. Por otro lado, en el Event Sourcing, todas las operaciones que cambian el estado del sistema se guardan como una "secuencia de eventos" inmutable.

Si se necesita el estado actual, se reconstruye reproduciendo los eventos conservados en orden. Esto puede proporcionar un historial de auditoría y permitir restaurar estados anteriores mientras se conserven los eventos necesarios. Hay que planificar los cambios de esquema, el coste de reproducción y la política de retención. Puede combinarse con CQRS (Command Query Responsibility Segregation), que separa los modelos de lectura y escritura, aunque son patrones independientes.

# 4. Colas de mensajes y streaming: RabbitMQ y Kafka

Históricamente, se han desarrollado dos tipos de middleware para permitir la entrega asíncrona de eventos: las colas de mensajes y las plataformas de streaming de eventos. Aquí compararemos a sus representantes, **RabbitMQ** y **Apache Kafka**, y examinaremos sus diferencias arquitectónicas.

## 4.1 RabbitMQ: Una cola de mensajes tradicional y robusta

RabbitMQ es un intermediario de mensajes muy consolidado diseñado sobre la base de AMQP (Advanced Message Queuing Protocol).

### 4.1.1 Flexibilidad de enrutamiento (Exchange y Queue)
La característica principal de RabbitMQ es su capacidad de enrutamiento de mensajes extremadamente rica. Los publicadores no envían mensajes directamente a las colas, sino a un componente llamado **Exchange**. El Exchange distribuye los mensajes a las colas adecuadas de acuerdo con reglas predefinidas (enlaces o bindings).

- **Direct Exchange**: Transfiere el mensaje si la clave de enrutamiento del mensaje coincide exactamente con la clave de enlace de la cola.
- **Topic Exchange**: Transfiere mediante una coincidencia de patrones flexible utilizando comodines.
- **Fanout Exchange**: Transmite incondicionalmente a todas las colas enlazadas.

### 4.1.2 Ciclo de vida del mensaje y gestión del estado
RabbitMQ ofrece confirmaciones de entrega (ACK) y opciones de reintento, por ejemplo, con una Dead Letter Queue. Con confirmación manual, el consumidor envía un ACK después de procesar el mensaje y este se elimina de la cola. Si la conexión se interrumpe antes del ACK, el mensaje puede volver a entregarse y procesarse más de una vez. La durabilidad depende también de la configuración de la cola, el mensaje y las confirmaciones del productor.

## 4.2 Apache Kafka: Streaming de eventos distribuido

Kafka fue desarrollado originalmente por LinkedIn y diseñado para procesar datos de registro a gran escala con velocidades y rendimiento ultra altos. Tiene un paradigma arquitectónico completamente diferente al de RabbitMQ.

### 4.2.1 Estructura distribuida mediante temas y particiones
En Kafka, los mensajes (eventos) se clasifican en categorías lógicas llamadas **temas**(topics). Y para lograr escalabilidad, un tema se divide físicamente en múltiples**particiones** (partitions). Cada partición persiste en el disco como un archivo de registro inmutable y ordenado (Commit Log) de solo adición.

```mermaid
flowchart TD
    subgraph "Clúster de Kafka"
        subgraph "Tema: user-events"
            P0["Partición 0"]
            P1["Partición 1"]
            P2["Partición 2"]
        end
    end
    
    subgraph "Grupo de consumidores A"
        C1["Consumidor 1"]
        C2["Consumidor 2"]
    end
    
    P0 --> C1
    P1 --> C1
    P2 --> C2
```

### 4.2.2 Compensaciones (Offsets) y "intermediario tonto, consumidor inteligente"
Kafka no elimina un mensaje en cuanto un consumidor lo lee. Los registros se conservan según la política configurada. El consumidor gestiona el **offset**, que indica hasta dónde ha leído una partición, y el grupo puede confirmar offsets en Kafka. Los registros disponibles dependen de la retención por tiempo o tamaño y de la compactación, por lo que no necesariamente se conservan todos los mensajes originales. El rendimiento real depende del tamaño de los mensajes, la configuración, el hardware, la replicación, los requisitos de durabilidad y la carga de trabajo; no hay una cifra fija válida para todos los sistemas.


## 4.3 Comparación y casos de uso de RabbitMQ y Kafka

- **Casos de uso adecuados para RabbitMQ**:
  Cuando se requiere un enrutamiento complejo, colas de trabajo que requieren un procesamiento confiable por mensaje y gestión de ACK (por ejemplo, tareas de envío de correo electrónico, procesamiento de imágenes pesado, gestión de tareas en el flujo de pedidos, etc.).
- **Casos de uso adecuados para Kafka**:
  Sistemas que necesitan procesar grandes cantidades de datos y volver a leer eventos dentro del período de retención, como agregación de registros, seguimiento del comportamiento del usuario, procesamiento de flujos (stream processing) y almacenes de eventos para Event Sourcing. La retención y compactación deben configurarse según la necesidad de reproducir eventos históricos.

# 5. Ejemplos de implementación: Código de RabbitMQ y Kafka

Veamos unas implementaciones de código simples usando cada middleware.

## 5.1 Ejemplo de implementación de RabbitMQ (Node.js / amqplib)

### Publicador (publisher.js)
```javascript
const amqp = require('amqplib');

async function send() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createConfirmChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    const msg = '¡Hola RabbitMQ!';
    
    channel.sendToQueue(queue, Buffer.from(msg), { persistent: true });
    await channel.waitForConfirms();
    console.log(" [x] Enviado '%s'", msg);
    
    await channel.close();
    await connection.close();
}
send();
```

### Consumidor (consumer.js) — RabbitMQ
```javascript
const amqp = require('amqplib');

async function receive() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    channel.prefetch(1); // Procesar uno a la vez
    
    console.log(" [*] Esperando mensajes en %s.", queue);
    channel.consume(queue, (msg) => {
        if (msg === null) return;
        console.log(" [x] Recibido '%s'", msg.content.toString());
        setTimeout(() => {
            console.log(" [x] Hecho");
            channel.ack(msg);
        }, 1000);
    }, { noAck: false });
}
receive();
```

## 5.2 Ejemplo de implementación de Kafka (Node.js / kafkajs)

### Productor (producer.js)
```javascript
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});

const producer = kafka.producer();

async function run() {
  await producer.connect();
  await producer.send({
    topic: 'test-topic',
    messages: [
      { value: '¡Hola Kafka!' },
    ],
  });
  console.log("Mensaje enviado a Kafka");
  await producer.disconnect();
}
run();
```

### Consumidor (consumer.js)
```javascript
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});

const consumer = kafka.consumer({ groupId: 'test-group' });

async function run() {
  await consumer.connect();
  await consumer.subscribe({ topic: 'test-topic', fromBeginning: true });

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      console.log({
        partition,
        offset: message.offset,
        value: message.value.toString(),
      });
    },
  });
}
run();
```

# 6. Conclusión

La arquitectura basada en eventos puede reducir el acoplamiento directo entre componentes, pero añade complejidad en el manejo de fallos asíncronos, duplicados y observabilidad. RabbitMQ ofrece enrutamiento flexible y confirmaciones por mensaje; Kafka ofrece un registro distribuido de eventos que puede volver a leerse dentro de sus parámetros de retención. La elección depende de los requisitos del sistema y de las características de los [sistemas distribuidos](/es/p/cap-theorem-distributed-systems-tradeoff/).

# 7. Patrones de diseño avanzados y operaciones en la arquitectura basada en eventos

Al introducir una arquitectura basada en eventos en sistemas empresariales reales, surgen nuevos desafíos. Estos incluyen la consistencia de los datos, el manejo de errores y la observabilidad del sistema. Aquí explicaremos patrones avanzados para resolver estos problemas.

## 7.1 Transacciones distribuidas mediante el patrón Saga

La confirmación en dos fases (2PC) y Saga tienen ventajas y costes distintos. Un 2PC síncrono entre servicios puede afectar a la disponibilidad y al rendimiento según el sistema; Saga es una opción para coordinar flujos de trabajo asíncronos.

En el patrón Saga, un flujo de trabajo distribuido se representa como una serie de transacciones locales. Cada servicio ejecuta una transacción local y, cuando finaliza, publica un evento para desencadenar el siguiente paso. Si un paso falla, puede ejecutarse una acción compensatoria para contrarrestar el efecto de los pasos anteriores; no necesariamente revierte literalmente sus efectos.

Saga tiene un "tipo de orquestación", en el que un controlador central dirige los pasos, y un "tipo de coreografía", en el que cada servicio se suscribe a los eventos de forma autónoma para operar. En EDA con un bus de eventos como Kafka, las sagas de tipo coreografía se pueden implementar de manera muy natural.


## 7.2 Patrón de bandeja de salida (Outbox) e idempotencia

Cuando un servicio actualiza su base de datos y publica un evento en Kafka o RabbitMQ, un fallo entre ambas operaciones puede causar incoherencias. Por ejemplo, el proceso puede detenerse después de actualizar la base de datos y antes de publicar el evento.

Esto se resuelve mediante el **patrón Outbox transaccional** (Transactional Outbox Pattern). El servicio escribe el evento en una tabla Outbox dentro de la misma transacción de base de datos que la actualización de los datos. Después, un proceso en segundo plano (por ejemplo, una herramienta CDC como Debezium) lee la tabla e intenta transferir el evento al intermediario. La garantía de entrega depende de cómo se implementen los reintentos, las confirmaciones del productor y el tratamiento de duplicados.

Junto con esto, es fundamental diseñar el lado del consumidor que recibe el evento para que tenga la propiedad de que el resultado no cambie incluso si recibe el mismo evento varias veces, es decir, **idempotencia** (Idempotency).

La garantía de entrega deseada requiere gestionar correctamente los reintentos, las confirmaciones del productor y los duplicados; el mismo evento puede llegar más de una vez.

## 7.3 Arquitectura detallada de Kafka: El secreto de su rendimiento

Exploraremos con mayor profundidad técnica por qué Kafka puede ofrecer un rendimiento tan alto en comparación con los intermediarios tradicionales como RabbitMQ.

### 7.3.1 Tecnología Zero-Copy y caché de páginas
Según el sistema operativo y la ruta de transferencia, Kafka puede usar optimizaciones zero-copy como la llamada `sendfile` de Linux. La caché de páginas del sistema operativo también puede favorecer las lecturas secuenciales. Las optimizaciones disponibles y su efecto dependen de la plataforma y la configuración.

### 7.3.2 Procesamiento por lotes y compresión de mensajes
Los productores de Kafka pueden agrupar mensajes en lotes y comprimirlos con algoritmos como LZ4 o Snappy. Esto puede reducir el uso de red y almacenamiento; el efecto depende del tamaño de los mensajes, la configuración y la carga.

## 7.4 Cola de mensajes fallidos (DLQ)

Los mensajes cuyo procesamiento falla repetidamente pueden enviarse a una DLQ después de configurar el número de reintentos y las demoras. Las condiciones dependen del broker y su configuración. Aun así, hacen falta alertas, investigación y un procedimiento seguro de reprocesamiento.


## 7.5 Garantizar la observabilidad (Observability)

En sistemas con procesamiento asíncrono encadenado, puede resultar difícil localizar retrasos y errores. El **rastreo distribuido** (por ejemplo, con OpenTelemetry) ayuda a conectar componentes mediante el contexto de traza. Un contexto puede abarcar varios mensajes, por lo que el Trace ID no sustituye al ID del evento de negocio. Conviene combinar el rastreo con registros, métricas y alertas.

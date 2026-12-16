---
title: "Event-Driven Architecture and Message Queues (Kafka, RabbitMQ)"
description: "Event-driven design that reduces coupling between systems through asynchronous communication, and the role of message brokers."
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

# 1. Introduction to Event-Driven Architecture

Modern software systems are unprecedented in scale and complexity. As microservice architecture becomes mainstream, how inter-service communication is designed is a critical factor that dictates overall system performance, availability, and maintainability. In this context, **Event-Driven Architecture** (EDA) has firmly established itself as a powerful paradigm for reducing the degree of coupling between systems and achieving high scalability.

# 2. Challenges of Synchronous Communication (REST / gRPC)

The most intuitive approach to inter-service communication in [distributed systems](/en/p/cap-theorem-distributed-systems-tradeoff/) is **synchronous communication**, such as REST APIs using HTTP requests/responses or gRPC as another RPC option. However, synchronous communication has several inherent challenges.

## 2.1 Tight Coupling and Cascading Failures
In synchronous communication, the caller (client) and the callee (server) are strongly coupled in time. The client must wait until the server returns a response, and if the server experiences a failure or delays responding due to high load, the impact ripples through to the client. If this occurs in a chain reaction, there is a danger of causing **cascading failures** that take down the entire system.

## 2.2 Accumulation of Latency
In transaction processing where multiple services are called sequentially, the latency of each call adds up. For example, in order processing, if three services—"inventory check," "payment processing," and "shipping arrangement"—are called synchronously, the sum of their response times becomes the user's wait time.

## 2.3 Limitations on Scalability
When a temporary traffic spike (burst traffic) occurs, it is difficult to level the traffic with synchronous communication, requiring the resources of the service directly receiving the requests to be scaled out rapidly. If writing to a database becomes a bottleneck, the scalability of the entire system is limited.

# 3. Basics of Event-Driven Architecture (EDA)

**Event-Driven Architecture** emerged to overcome these challenges. In EDA, state changes in the system are represented as "events" and exchanged asynchronously between components.

## 3.1 Publisher-Subscriber Model (Pub/Sub)

At the core of EDA is the **Publisher-Subscriber model** (Pub/Sub). In this model, a "message broker" exists as an intermediary for messages between the side generating the events (publisher) and the side consuming the events (subscriber). The publisher only needs to send events to the broker and does not need to know who will receive them. Similarly, the subscriber only needs to receive events of interest from the broker and does not need to know who published them.

```mermaid
flowchart LR
    P1["Publisher A"] --> B["Message Broker"]
    P2["Publisher B"] --> B["Message Broker"]
    B["Message Broker"] --> S1["Subscriber X"]
    B["Message Broker"] --> S2["Subscriber Y"]
    B["Message Broker"] --> S3["Subscriber Z"]
```

A broker or queue can temporarily buffer messages to absorb traffic spikes, subject to capacity and flow-control limits. Queue saturation and downstream failures still need to be handled.

## 3.2 Event Sourcing Pattern

An important design pattern related to EDA is **Event Sourcing**. In traditional CRUD-based applications, only the "current state" of the data is saved in the database. In contrast, with event sourcing, all operations that change the state of the system are saved as an immutable "sequence of events."

When the current state is needed, it is reconstructed by replaying retained events in order. This can provide an audit history and allow earlier states to be rebuilt while the required events remain available. Schema evolution, replay cost, and retention policy need to be planned. Event Sourcing can be combined with CQRS (Command Query Responsibility Segregation), which separates read and write models, but the two are independent patterns.

# 4. Message Queues and Streaming: RabbitMQ and Kafka

Historically, two types of middleware have developed to realize asynchronous event delivery: message queues and event streaming platforms. Here, we compare representative systems, **RabbitMQ** and **Apache Kafka**, and examine their architectural differences.

## 4.1 RabbitMQ: A Traditional and Robust Message Queue

RabbitMQ is a highly proven message broker designed based on AMQP (Advanced Message Queuing Protocol).

### 4.1.1 Routing Flexibility (Exchange and Queue)
RabbitMQ's greatest feature is its extremely rich message routing capabilities. Publishers do not send messages directly to a queue; instead, they send them to a component called an **Exchange**. The Exchange distributes messages to the appropriate queues according to predefined rules (bindings).

- **Direct Exchange**: Forwards messages when the routing key of the message and the binding key of the queue match exactly.
- **Topic Exchange**: Forwards messages using flexible pattern matching with wildcards.
- **Fanout Exchange**: Unconditionally broadcasts to all bound queues.

### 4.1.2 Message Lifecycle and State Management
RabbitMQ provides delivery acknowledgements (ACKs) and retry options, for example by routing to a Dead Letter Queue. With manual acknowledgements, a consumer sends an ACK after processing and the message can then be removed from the queue. If the connection closes before the ACK, the message may be redelivered and processed more than once. Durability also depends on queue and message settings and publisher confirms.

## 4.2 Apache Kafka: Distributed Event Streaming

Kafka was originally developed at LinkedIn and designed to process massive log data with ultra-high speed and high throughput. It has a completely different architectural paradigm from RabbitMQ.

### 4.2.1 Distributed Structure via Topics and Partitions
In Kafka, messages (events) are categorized into logical categories called **Topics**. To achieve scalability, a single topic is physically divided into multiple **Partitions**. Each partition is persisted to disk as an ordered, immutable, append-only Commit Log.

```mermaid
flowchart TD
    subgraph "Kafka Cluster"
        subgraph "Topic: user-events"
            P0["Partition 0"]
            P1["Partition 1"]
            P2["Partition 2"]
        end
    end
    
    subgraph "Consumer Group A"
        C1["Consumer 1"]
        C2["Consumer 2"]
    end
    
    P0["Partition 0"] --> C1["Consumer 1"]
    P1["Partition 1"] --> C1["Consumer 1"]
    P2["Partition 2"] --> C2["Consumer 2"]
```

### 4.2.2 Offsets and the "Dumb Broker, Smart Consumer" Model
Kafka does not delete a message as soon as a consumer reads it. Records remain available according to the configured retention policy. The consumer manages the **Offset**, which indicates how far it has read a partition; a consumer group can commit offsets to Kafka. Which records remain available depends on time- or size-based retention and compaction settings. This model reduces some broker-side bookkeeping, but actual throughput depends on message size, configuration, hardware, replication, durability requirements, and workload; no fixed figure applies to every system.


## 4.3 Comparison and Use Cases for RabbitMQ and Kafka

- **RabbitMQ Suitable Use Cases**:
  When complex routing is required, or for job queues that need reliable processing and ACK management per message (e.g., email sending tasks, heavy image processing, task management in order flows).
- **Kafka Suitable Use Cases**:
  Systems that need to process large amounts of data and reread events within the retention window, such as log aggregation, user behavior tracking, stream processing, and event stores for Event Sourcing. Retention and compaction must be configured for the required historical replay.

# 5. Implementation Examples: RabbitMQ and Kafka Code

Let's look at simple code implementations using each middleware.

## 5.1 RabbitMQ Implementation Example (Node.js / amqplib)

### Publisher (publisher.js)
```javascript
const amqp = require('amqplib');

async function send() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createConfirmChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    const msg = 'Hello RabbitMQ!';
    
    channel.sendToQueue(queue, Buffer.from(msg), { persistent: true });
    await channel.waitForConfirms();
    console.log(" [x] Sent '%s'", msg);
    
    await channel.close();
    await connection.close();
}
send();
```

### Consumer (consumer.js) — RabbitMQ
```javascript
const amqp = require('amqplib');

async function receive() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    channel.prefetch(1); // Process one by one
    
    console.log(" [*] Waiting for messages in %s.", queue);
    channel.consume(queue, (msg) => {
        if (msg === null) return;
        console.log(" [x] Received '%s'", msg.content.toString());
        setTimeout(() => {
            console.log(" [x] Done");
            channel.ack(msg);
        }, 1000);
    }, { noAck: false });
}
receive();
```

## 5.2 Kafka Implementation Example (Node.js / kafkajs)

### Producer (producer.js)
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
      { value: 'Hello Kafka!' },
    ],
  });
  console.log("Message sent to Kafka");
  await producer.disconnect();
}
run();
```

### Consumer (consumer.js)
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

# 6. Conclusion

Event-driven architecture can reduce direct coupling between components, but it adds work around asynchronous failures, duplicates, and observability. RabbitMQ offers flexible routing and per-message acknowledgements; Kafka offers a distributed event log that can be reread within its retention settings. Choose based on the system’s requirements and the trade-offs of [distributed systems](/en/p/cap-theorem-distributed-systems-tradeoff/).

# 7. Advanced Design Patterns and Operations in Event-Driven Architecture

When introducing event-driven architecture to an actual enterprise system, new challenges arise. These include data consistency, error handling, and system observability. Here, we explain advanced patterns for solving these issues.

## 7.1 Distributed [Transaction](https://kenji.blog/en/p/rdbms-transaction-acid-isolation-level-lock/)s via the Saga Pattern

Two-phase commit (2PC) and Saga have different trade-offs. A synchronous 2PC across services can affect availability and performance depending on the system; Saga is one option for coordinating asynchronous workflows.

In the Saga pattern, a distributed workflow is represented as a sequence of local transactions. Each service executes a local transaction and, upon completion, publishes an event to trigger the next step. If a step fails, a compensating action may offset the effects of earlier steps; it does not necessarily reverse them literally.

Sagas come in two flavors: an "orchestration" type where a central controller dictates the steps, and a "choreography" type where each service autonomously subscribes to events and acts. In an EDA using an event bus like Kafka, a choreographed saga can be implemented very naturally.


## 7.2 Outbox Pattern and Idempotency

When a service updates its own database and also needs to publish an event to Kafka or RabbitMQ, the database write and broker publish are normally separate operations. A local transaction does not make both atomic unless a distributed transaction protocol is explicitly used. If the process crashes between the steps, inconsistency can result.

The **Transactional Outbox Pattern** helps address this. The service writes an event record to an Outbox table within the same database transaction as the primary data update. A separate background process (for example, a CDC tool such as Debezium) reads the record and attempts to transfer it to the broker. The delivery guarantee depends on how retries, publisher confirms, and duplicates are handled.

Consequently, it is essential to design the consuming side that receives the events to have the property of producing the same result even if the same event is received multiple times, namely **idempotency**.

The desired delivery guarantee depends on correct retries, publisher confirmations, and duplicate handling; the same event may arrive more than once.

## 7.3 Kafka's Detailed Architecture: The Secret to Performance

Let's look at some mechanisms that can affect Kafka's throughput.

### 7.3.1 Zero-Copy Technology and Page Cache
Depending on the operating system and transfer path, Kafka can use OS-level zero-copy optimizations such as the Linux `sendfile` system call. The operating system's page cache can also support sequential reads. Which optimizations apply, and their effect, depends on the platform and configuration.

### 7.3.2 Message Batching and Compression
Kafka producers can batch messages and compress batches with algorithms such as LZ4 or Snappy. This can reduce network and storage use; the effect depends on message size, configuration, and workload.

## 7.4 Dead Letter Queue (DLQ)

Messages that repeatedly fail processing can be routed to a DLQ after configured retry counts and delays. The conditions depend on the broker and its configuration. Alerting, investigation, and a safe replay procedure are still needed.


## 7.5 Ensuring Observability

In systems with chained asynchronous processing, locating delays and errors can be difficult. **Distributed tracing** (for example, with OpenTelemetry) helps connect components through trace context. A trace context can span multiple messages, so a trace ID is not a substitute for a business event ID. Combine tracing with logs, metrics, and alerts.

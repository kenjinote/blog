---
title: "이벤트 기반 아키텍처와 메시지 큐 (Kafka, RabbitMQ)"
description: "비동기 통신을 통해 시스템 간 결합도를 낮추는 이벤트 기반 설계와 메시지 브로커의 역할."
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

# 1. 이벤트 기반 아키텍처로의 초대

현대 소프트웨어 시스템은 그 어느 때보다 거대한 규모와 복잡성을 가지고 있습니다. [마이크로서비스 아키텍처](/ko/p/microservices-architecture-bff-api-gateway/)가 주류가 됨에 따라 서비스 간의 통신을 어떻게 설계할 것인가는 시스템 전체의 성능, 가용성, 그리고 유지보수성을 좌우하는 매우 중요한 요소입니다. 이러한 맥락에서 **이벤트 기반 아키텍처** (Event-Driven Architecture: EDA)는 시스템 간의 결합도를 낮추고 높은 확장성을 실현하기 위한 강력한 패러다임으로서 확고한 입지를 다지고 있습니다.

# 2. 동기 통신 (REST / gRPC)의 과제

[분산 시스템](/ko/p/cap-theorem-distributed-systems-tradeoff/)에서 서비스 간 통신의 가장 직관적인 접근 방식은 HTTP 요청/응답을 사용하는 REST API나, gRPC라는 다른 RPC 방식을 통한 **동기 통신** 입니다. 하지만 동기 통신에는 몇 가지 본질적인 과제가 존재합니다.

## 2.1 강한 결합과 연쇄 장애
동기 통신에서는 호출자(클라이언트)와 피호출자(서버)가 시간적으로 강하게 결합됩니다. 클라이언트는 서버가 응답을 반환할 때까지 대기해야 하며, 서버에 장애가 발생하거나 높은 부하로 인해 응답이 지연될 경우 그 영향은 클라이언트에게도 파급됩니다. 이러한 현상이 연쇄적으로 발생하면 시스템 전체가 다운되는 **연쇄 장애** 를 일으킬 위험이 있습니다.

## 2.2 지연 시간의 축적
여러 서비스를 순서대로 호출하는 트랜잭션 처리에서는 각 호출의 지연 시간이 합산됩니다. 예를 들어, 주문 처리에서 '재고 확인', '결제 처리', '배송 수배'라는 3개의 서비스를 동기적으로 호출할 경우, 각 서비스의 응답 시간의 합이 사용자의 대기 시간이 되어 버립니다.

## 2.3 확장성의 제한
일시적인 트래픽 급증(버스트 트래픽)이 발생할 경우 동기 통신으로는 트래픽을 평준화하기 어려워 요청을 직접 처리하는 서비스의 리소스를 급격히 스케일 아웃해야 합니다. 데이터베이스 쓰기 등이 병목 현상의 원인이 되는 경우 시스템 전체의 확장성이 제한됩니다.

# 3. 이벤트 기반 아키텍처(EDA)의 기초

이러한 과제를 극복하기 위해 등장한 것이 **이벤트 기반 아키텍처** 입니다. EDA에서는 시스템 상태 변화를 '이벤트'로 표현하고 컴포넌트 간에 비동기적으로 주고받습니다.

## 3.1 퍼블리셔-서브스크라이버 모델 (Pub/Sub)

EDA의 핵심을 이루는 것은 **퍼블리셔-서브스크라이버 모델** (Pub/Sub)입니다. 이 모델에서는 이벤트를 생성하는 측(퍼블리셔)과 이벤트를 소비하는 측(서브스크라이버) 사이에 메시지 중개 역할을 하는 '메시지 브로커'가 존재합니다. 퍼블리셔는 이벤트를 브로커에게 전송하기만 하면 되며, 누가 그 이벤트를 수신하는지 알 필요가 없습니다. 마찬가지로 서브스크라이버는 관심 있는 이벤트를 브로커로부터 수신하기만 하면 되며, 누가 발행했는지 알 필요가 없습니다.

```mermaid
flowchart LR
    P1["Publisher A"] --> B["Message Broker"]
    P2["Publisher B"] --> B
    B --> S1["Subscriber X"]
    B --> S2["Subscriber Y"]
    B --> S3["Subscriber Z"]
```

브로커나 큐는 용량과 흐름 제어 한도 내에서 메시지를 임시로 버퍼링해 트래픽 급증을 흡수할 수 있습니다. 큐 포화와 하위 시스템 장애에 대한 대책은 여전히 필요합니다.

## 3.2 이벤트 소싱 패턴

EDA와 관련된 중요한 설계 패턴으로 **이벤트 소싱** (Event Sourcing)이 있습니다. 기존의 CRUD 기반 애플리케이션에서는 데이터베이스에 데이터의 '현재 상태'만이 저장됩니다. 반면 이벤트 소싱에서는 시스템 상태를 변경하는 모든 작업을 불변(Immutable)의 '이벤트 시퀀스'로 저장합니다.

현재 상태가 필요하면 보존된 이벤트를 순서대로 재생해 재구성합니다. 필요한 이벤트가 남아 있는 동안 감사 이력을 제공하고 이전 상태를 재구성할 수 있습니다. 스키마 변경, 재생 비용, 보존 정책을 함께 설계해야 합니다. Event Sourcing은 읽기와 쓰기 모델을 분리하는 CQRS(Command Query Responsibility Segregation)와 결합할 수 있지만 두 패턴은 독립적입니다.

# 4. 메시지 큐와 스트리밍: RabbitMQ와 Kafka

이벤트의 비동기 전송을 실현하기 위한 미들웨어로서 역사적으로 메시지 큐와 이벤트 스트리밍 플랫폼 두 가지가 발전해 왔습니다. 여기서는 각각의 대표 격인 **RabbitMQ** 와 **Apache Kafka** 를 비교하고 아키텍처의 차이를 깊이 파헤쳐 봅니다.

## 4.1 RabbitMQ: 전통적이고 견고한 메시지 큐

RabbitMQ는 AMQP(Advanced Message Queuing Protocol)를 기반으로 설계된 매우 검증된 메시지 브로커입니다.

### 4.1.1 라우팅의 유연성 (Exchange와 Queue)
RabbitMQ의 가장 큰 특징은 메시지 라우팅 기능이 매우 풍부하다는 점입니다. 퍼블리셔는 메시지를 큐로 직접 보내는 것이 아니라 **Exchange** 라고 불리는 컴포넌트로 전송합니다. Exchange는 미리 정의된 규칙(바인딩)에 따라 적절한 큐로 메시지를 분배합니다.

- **Direct Exchange** : 메시지의 라우팅 키와 큐의 바인딩 키가 완전히 일치할 경우 전송.
- **Topic Exchange** : 와일드카드를 사용한 유연한 패턴 매칭을 통한 전송.
- **Fanout Exchange** : 바인딩된 모든 큐에 무조건 브로드캐스트.

### 4.1.2 메시지의 수명 주기와 상태 관리
RabbitMQ는 메시지 전달 확인(ACK)과 재시도 옵션을 제공하며, 예를 들어 Dead Letter Queue로 라우팅할 수 있습니다. 수동 확인 모드에서는 컨슈머가 처리 후 ACK를 보내고, 메시지는 그 뒤 큐에서 제거될 수 있습니다. ACK 전에 연결이 끊기면 메시지가 재전달되어 여러 번 처리될 수 있습니다. 내구성은 큐와 메시지 설정, Publisher Confirm에도 좌우됩니다.

## 4.2 Apache Kafka: 분산 이벤트 스트리밍

Kafka 개발은 LinkedIn에서 분산 이벤트 스트리밍 플랫폼으로 시작되었습니다. 아키텍처 모델은 RabbitMQ와 다릅니다.

### 4.2.1 토픽과 파티션에 의한 분산 구조
Kafka에서 메시지(이벤트)는 **토픽** 이라는 논리적 범주로 분류됩니다. 그리고 확장성을 실현하기 위해 하나의 토픽은 여러 개의 **파티션** 으로 물리적으로 분할됩니다. 각 파티션은 순서가 지정된 불변의 추가 전용 로그 파일(Commit Log)로서 디스크에 영구 저장됩니다.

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
    
    P0 --> C1
    P1 --> C1
    P2 --> C2
```

### 4.2.2 오프셋과 '덤 브로커, 스마트 컨슈머'
Kafka는 컨슈머가 읽은 즉시 메시지를 삭제하지 않습니다. 레코드는 설정된 보존 정책에 따라 남습니다. 컨슈머는 파티션을 어디까지 읽었는지 나타내는 **오프셋**을 관리하며, Consumer Group은 커밋한 오프셋을 Kafka에 저장할 수 있습니다. 남는 레코드는 시간·크기 기반 보존과 로그 압축 설정에 따라 달라집니다. 이 모델은 브로커의 일부 관리 작업을 줄이지만 실제 처리량은 메시지 크기, 구성, 하드웨어, 복제, 내구성 요구사항, 부하에 따라 달라지며 모든 시스템에 적용되는 고정 수치는 없습니다.


## 4.3 RabbitMQ와 Kafka의 비교 및 사용 사례

- **RabbitMQ에 적합한 사용 사례** :
  복잡한 라우팅이 필요한 경우, 메시지별로 확실한 처리와 ACK 관리가 필요한 작업 큐 (예: 이메일 전송 작업, 무거운 이미지 처리, 주문 흐름에서의 작업 관리 등).
- **Kafka에 적합한 사용 사례** :
  로그 집계, 사용자 행동 추적, 스트림 처리, Event Sourcing의 이벤트 스토어 등 보존 기간 안에 이벤트를 다시 읽어야 하는 시스템. 과거 이벤트 재생 요구에 맞춰 보존과 압축을 설정해야 합니다.

# 5. 구현 예: RabbitMQ와 Kafka 코드

각각의 미들웨어를 사용한 간단한 코드 구현을 살펴보겠습니다.

## 5.1 RabbitMQ 구현 예 (Node.js / amqplib)

### 퍼블리셔 (publisher.js)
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

### 컨슈머 (consumer.js) — RabbitMQ
```javascript
const amqp = require('amqplib');

async function receive() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    channel.prefetch(1); // 1개씩 처리
    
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

## 5.2 Kafka 구현 예 (Node.js / kafkajs)

### 프로듀서 (producer.js)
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

### 컨슈머 (consumer.js)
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

# 6. 맺음말

이벤트 기반 아키텍처는 구성 요소 간 직접 결합을 줄일 수 있지만, 비동기 오류와 중복 처리, 관측 가능성을 다루는 일이 추가됩니다. RabbitMQ는 유연한 라우팅과 메시지별 확인 응답을 제공하고, Kafka는 보존 설정 범위에서 다시 읽을 수 있는 분산 이벤트 로그를 제공합니다. 선택은 시스템 요구사항과 [분산 시스템](/ko/p/cap-theorem-distributed-systems-tradeoff/)의 특성을 고려해 결정해야 합니다.

# 7. 이벤트 기반 아키텍처에서의 고급 설계 패턴과 운영

실제 엔터프라이즈 시스템에 이벤트 기반 아키텍처를 도입하면 새로운 과제가 떠오릅니다. 그것은 데이터의 일관성, 오류 처리, 시스템의 관찰 가능성(옵저버빌리티) 등입니다. 여기서는 이를 해결하기 위한 고급 패턴에 대해 설명합니다.

## 7.1 사가 (Saga) 패턴을 통한 분산 트랜잭션

2단계 커밋(2PC)과 Saga는 서로 다른 장단점이 있습니다. 서비스 간 동기식 2PC는 시스템에 따라 가용성과 성능에 영향을 줄 수 있으며, Saga는 비동기 워크플로를 조정하는 한 가지 방법입니다.

Saga 패턴에서는 분산 워크플로를 로컬 트랜잭션의 연속으로 표현합니다. 각 서비스는 로컬 트랜잭션을 실행하고 완료되면 다음 단계를 트리거하는 이벤트를 발행합니다. 단계가 실패하면 앞선 단계의 영향을 상쇄하는 보상 작업을 실행할 수 있지만, 이전 효과를 문자 그대로 되돌리는 것은 아닙니다.

사가에는 중앙 컨트롤러가 단계를 지시하는 '오케스트레이션(Orchestration) 방식'과 각 서비스가 자율적으로 이벤트를 구독하여 동작하는 '코레오그래피(Choreography) 방식'이 있습니다. Kafka와 같은 이벤트 버스를 사용하는 EDA에서는 코레오그래피 방식의 사가가 매우 자연스럽게 구현될 수 있습니다.


## 7.2 아웃박스 (Outbox) 패턴과 멱등성

서비스가 자체 데이터베이스를 갱신하면서 Kafka나 RabbitMQ에도 이벤트를 발행해야 하는 경우, 데이터베이스 쓰기와 외부 브로커 발행은 보통 별개의 작업입니다. 분산 트랜잭션 프로토콜을 명시적으로 사용하지 않는 한 로컬 트랜잭션만으로 두 단계를 원자적으로 처리할 수 없습니다. 두 작업 사이에 프로세스가 중단되면 불일치가 생길 수 있습니다.

**트랜잭셔널 아웃박스 패턴**은 이 문제를 다루는 데 도움이 됩니다. 서비스는 주요 데이터 갱신과 동일한 데이터베이스 트랜잭션 내에서 Outbox 테이블에 이벤트 레코드를 기록합니다. 이후 별도의 백그라운드 프로세스(예: Debezium 같은 CDC 도구)가 레코드를 읽어 브로커로 전송을 시도합니다. 전달 보장은 재시도, Publisher Confirm, 중복 처리를 어떻게 구현하는지에 따라 달라집니다.

이에 따라 이벤트를 수신하는 컨슈머 측은 같은 이벤트를 여러 번 받아도 결과가 변하지 않는 성질, 즉 **멱등성 (Idempotency)** 을 가지도록 설계하는 것이 필수적입니다.


## 7.3 Kafka의 세부 아키텍처: 성능의 비밀

Kafka의 처리량에 영향을 줄 수 있는 몇 가지 메커니즘을 살펴봅니다.

### 7.3.1 제로 카피 (Zero-Copy) 기술과 페이지 캐시
운영체제와 전송 경로에 따라 Kafka는 Linux `sendfile` 시스템 호출과 같은 OS 수준의 zero-copy 최적화를 사용할 수 있습니다. OS 페이지 캐시도 순차 읽기를 지원할 수 있습니다. 적용되는 최적화와 효과는 플랫폼과 구성에 따라 달라집니다.

### 7.3.2 메시지 일괄 처리 및 압축
Kafka producer는 메시지를 배치로 묶고 LZ4나 Snappy 같은 알고리즘으로 압축할 수 있습니다. 이 방식은 네트워크와 저장 공간 사용량을 줄일 수 있지만, 효과는 메시지 크기, 구성, 부하에 따라 달라집니다.

## 7.4 데드 레터 큐(DLQ)

처리에 반복적으로 실패하는 메시지는 재시도 횟수와 지연을 설정한 뒤 DLQ로 보낼 수 있습니다. 조건은 브로커와 구성에 따라 다릅니다. 이후에도 알림, 원인 조사, 안전한 재처리 절차가 필요합니다.


## 7.5 관찰 가능성 (Observability) 확보

비동기 처리가 연쇄되는 시스템에서는 지연과 오류의 위치를 찾기 어려울 수 있습니다. **분산 추적**(예: OpenTelemetry)은 trace context를 통해 구성 요소를 연결하는 데 도움이 됩니다. 하나의 context가 여러 메시지에 걸칠 수 있으므로 Trace ID는 업무 이벤트 ID의 대체물이 아닙니다. 추적은 로그, 메트릭, 알림과 함께 사용하세요.

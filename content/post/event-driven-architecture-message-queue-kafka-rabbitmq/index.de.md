---
title: "Ereignisgesteuerte Architektur und Message Queues (Kafka, RabbitMQ)"
description: "Ereignisgesteuertes Design, das die Kopplung zwischen Systemen durch asynchrone Kommunikation reduziert, und die Rolle von Message Brokern."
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

# 1. Einführung in die ereignisgesteuerte Architektur

Moderne Softwaresysteme weisen eine beispiellose Größenordnung und Komplexität auf. Da die [Microservices](https://kenji.blog/de/p/microservices-architecture-bff-api-gateway/)-Architektur zum Mainstream wird, ist die Frage, wie die Kommunikation zwischen Diensten gestaltet wird, ein äußerst wichtiger Faktor, der die Leistung, Verfügbarkeit und Wartbarkeit des gesamten Systems bestimmt. In diesem Zusammenhang hat sich die **ereignisgesteuerte Architektur** (Event-Driven Architecture: EDA) als starkes Paradigma zur Verringerung der Kopplung zwischen Systemen und zur Erzielung einer hohen Skalierbarkeit fest etabliert.

# 2. Herausforderungen der synchronen Kommunikation (REST / gRPC)

Der intuitivste Ansatz für die Kommunikation zwischen Diensten in [verteilten Systemen](/de/p/cap-theorem-distributed-systems-tradeoff/) ist die **synchrone Kommunikation** mittels REST-APIs (HTTP-Requests/Responses) oder gRPC als weiterer RPC-Option. Die synchrone Kommunikation birgt jedoch einige inhärente Herausforderungen.

## 2.1 Enge Kopplung und kaskadierende Ausfälle
Bei der synchronen Kommunikation sind der Aufrufer (Client) und der Aufgerufene (Server) zeitlich stark aneinander gekoppelt. Der Client muss warten, bis der Server antwortet. Wenn der Server ausfällt oder die Antwort aufgrund hoher Last verzögert wird, wirkt sich dies auch auf den Client aus. Geschieht dies in einer Kettenreaktion, besteht die Gefahr, dass es zu **kaskadierenden Ausfällen** kommt, die das gesamte System zum Absturz bringen.

## 2.2 Akkumulation von Latenzen
Bei Transaktionsverarbeitungen, die nacheinander mehrere Dienste aufrufen, addieren sich die Latenzen der einzelnen Aufrufe. Wenn beispielsweise bei der Bestellabwicklung drei Dienste – „Bestandsprüfung“, „Zahlungsabwicklung“ und „Versandvereinbarung“ – synchron aufgerufen werden, ergibt die Summe der Reaktionszeiten der einzelnen Dienste die Wartezeit des Benutzers.

## 2.3 Eingeschränkte Skalierbarkeit
Wenn temporäre Traffic-Spitzen (Burst Traffic) auftreten, ist es bei der synchronen Kommunikation schwierig, den Traffic auszugleichen. Stattdessen müssen die Ressourcen der Dienste, die die Anfragen direkt entgegennehmen, schnell skaliert werden. Wenn das Schreiben in die Datenbank zum Engpass wird, ist die Skalierbarkeit des gesamten Systems eingeschränkt.

# 3. Grundlagen der ereignisgesteuerten Architektur (EDA)

Um diese Herausforderungen zu überwinden, wurde die **ereignisgesteuerte Architektur** entwickelt. In der EDA werden Zustandsänderungen des Systems als „Ereignisse“ (Events) dargestellt und asynchron zwischen Komponenten ausgetauscht.

## 3.1 Publisher-Subscriber-Modell (Pub/Sub)

Den Kern der EDA bildet das **Publisher-Subscriber-Modell** (Pub/Sub). In diesem Modell gibt es zwischen dem Erzeuger eines Ereignisses (Publisher) und dem Konsumenten des Ereignisses (Subscriber) einen „Message Broker“, der als Vermittler von Nachrichten fungiert. Der Publisher muss das Ereignis lediglich an den Broker senden und nicht wissen, wer das Ereignis empfängt. Ebenso muss der Subscriber nur die ihn interessierenden Ereignisse vom Broker empfangen und nicht wissen, wer sie veröffentlicht hat.

```mermaid
flowchart LR
    P1["Publisher A"] --> B["Message Broker"]
    P2["Publisher B"] --> B
    B --> S1["Subscriber X"]
    B --> S2["Subscriber Y"]
    B --> S3["Subscriber Z"]
```

Ein Broker oder eine Queue kann Nachrichten vorübergehend puffern und so Verkehrsspitzen abfedern. Das hängt jedoch von Kapazität und Flusssteuerung ab; Überläufe und Ausfälle nachgelagerter Systeme müssen eingeplant werden.

## 3.2 Event-Sourcing-Muster

Ein wichtiges Entwurfsmuster im Zusammenhang mit EDA ist das **Event Sourcing**. In herkömmlichen CRUD-basierten Anwendungen wird in der Datenbank nur der „aktuelle Zustand“ der Daten gespeichert. Beim Event Sourcing hingegen werden alle Operationen, die den Systemzustand ändern, als unveränderliche (immutable) „Ereignissequenz“ gespeichert.

Wenn der aktuelle Zustand benötigt wird, wird er durch das Abspielen der aufbewahrten Ereignisse in Reihenfolge rekonstruiert. Dies kann einen Audit-Verlauf liefern und die Wiederherstellung früherer Zustände ermöglichen, sofern die benötigten Ereignisse noch vorhanden sind. Schemaänderungen, Replay-Kosten und Aufbewahrungsrichtlinien müssen eingeplant werden. Event Sourcing lässt sich mit CQRS (Command Query Responsibility Segregation) kombinieren, das Lese- und Schreibmodelle trennt; beide Muster sind jedoch unabhängig.

# 4. Message Queues und Streaming: RabbitMQ und Kafka

Als Middleware zur Realisierung der asynchronen Ereignisübermittlung haben sich historisch zwei Kategorien entwickelt: Message Queues und Event-Streaming-Plattformen. Hier vergleichen wir deren prominenteste Vertreter, **RabbitMQ** und **Apache Kafka**, und vertiefen ihre architektonischen Unterschiede.

## 4.1 RabbitMQ: Eine traditionelle und robuste Message Queue

RabbitMQ ist ein sehr bewährter Message Broker, der auf dem AMQP (Advanced Message Queuing Protocol) basiert.

### 4.1.1 Flexibilität beim Routing (Exchange und Queue)
Das Hauptmerkmal von RabbitMQ sind seine sehr umfangreichen Message-Routing-Funktionen. Publisher senden Nachrichten nicht direkt in eine Queue, sondern an eine Komponente namens **Exchange**. Der Exchange leitet die Nachrichten anhand vordefinierter Regeln (Bindings) in die entsprechenden Queues weiter.

- **Direct Exchange**: Weiterleitung, wenn der Routing Key der Nachricht exakt mit dem Binding Key der Queue übereinstimmt.
- **Topic Exchange**: Weiterleitung durch flexibles Pattern-Matching mittels Wildcards.
- **Fanout Exchange**: Bedingungsloser Broadcast an alle gebundenen Queues.

### 4.1.2 Lebenszyklus und Zustandsverwaltung von Nachrichten
RabbitMQ bietet Empfangsbestätigungen (ACK) und Optionen für Wiederholungsversuche, etwa durch Routing zu einer Dead Letter Queue. Bei manueller Bestätigung sendet der Consumer nach der Verarbeitung ein ACK; anschließend kann die Nachricht aus der Queue entfernt werden. Wird die Verbindung vor dem ACK unterbrochen, kann die Nachricht erneut zugestellt und mehrfach verarbeitet werden. Die Datenbeständigkeit hängt außerdem von Queue- und Nachrichteneinstellungen sowie Publisher Confirms ab.

## 4.2 Apache Kafka: Verteiltes Event-Streaming

Kafka wurde ursprünglich bei LinkedIn entwickelt und darauf ausgelegt, große Mengen an Logdaten mit ultrahoher Geschwindigkeit und hohem Durchsatz zu verarbeiten. Es besitzt ein völlig anderes architektonisches Paradigma als RabbitMQ.

### 4.2.1 Verteilte Struktur durch Topics und Partitionen
In Kafka werden Nachrichten (Ereignisse) in logische Kategorien namens **Topics** eingeteilt. Um Skalierbarkeit zu erreichen, wird ein Topic physisch in mehrere **Partitionen** unterteilt. Jede Partition wird als geordneter, unveränderlicher, nur anfügbarer Log auf der Festplatte gespeichert.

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

### 4.2.2 Offsets und „Dumb Broker, Smart Consumer“
Kafka löscht Nachrichten nicht sofort, nachdem ein Consumer sie gelesen hat. Datensätze bleiben entsprechend der konfigurierten Aufbewahrungsrichtlinie verfügbar. Der Consumer verwaltet den **Offset**, der angibt, wie weit er eine Partition gelesen hat; eine Consumer-Gruppe kann bestätigte Offsets in Kafka speichern. Welche Datensätze verfügbar bleiben, hängt von zeit- und größenbasierter Aufbewahrung sowie Log-Kompaktierung ab. Das Modell reduziert bestimmten Verwaltungsaufwand im Broker, doch der tatsächlich erreichbare Durchsatz hängt von Nachrichtengröße, Konfiguration, Hardware, Replikation und Haltbarkeitsanforderungen ab; eine allgemeingültige feste Zahl gibt es nicht.


## 4.3 Vergleich und Anwendungsfälle von RabbitMQ und Kafka

- **Ideale Anwendungsfälle für RabbitMQ**:
  Wenn komplexes Routing erforderlich ist; Job-Queues, die eine zuverlässige Verarbeitung jeder Nachricht und ACK-Verwaltung erfordern (z. B. Aufgaben für den E-Mail-Versand, ressourcenintensive Bildverarbeitung, Aufgabenverwaltung in Bestellabläufen).
- **Ideale Anwendungsfälle für Kafka**:
  Systeme, die große Datenmengen verarbeiten und Ereignisse innerhalb der Aufbewahrungsfrist erneut lesen müssen, etwa Log-Aggregation, Tracking des Benutzerverhaltens, Stream-Processing und Event Stores für Event Sourcing. Aufbewahrung und Kompaktierung müssen passend zum Bedarf an historischen Ereignissen konfiguriert werden.

# 5. Implementierungsbeispiele: Code für RabbitMQ und Kafka

Werfen wir einen Blick auf einfache Code-Implementierungen mit der jeweiligen Middleware.

## 5.1 Implementierungsbeispiel für RabbitMQ (Node.js / amqplib)

### Publisher (publisher.js)
```javascript
const amqp = require('amqplib');

async function send() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createConfirmChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    const msg = 'Hallo RabbitMQ!';
    
    channel.sendToQueue(queue, Buffer.from(msg), { persistent: true });
    await channel.waitForConfirms();
    console.log(" [x] '%s' gesendet", msg);
    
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
    channel.prefetch(1); // Eine nach der anderen verarbeiten
    
    console.log(" [*] Warten auf Nachrichten in %s.", queue);
    channel.consume(queue, (msg) => {
        if (msg === null) return;
        console.log(" [x] '%s' empfangen", msg.content.toString());
        setTimeout(() => {
            console.log(" [x] Fertig");
            channel.ack(msg);
        }, 1000);
    }, { noAck: false });
}
receive();
```

## 5.2 Implementierungsbeispiel für Kafka (Node.js / kafkajs)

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
      { value: 'Hallo Kafka!' },
    ],
  });
  console.log("Nachricht an Kafka gesendet");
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

# 6. Fazit

Eine ereignisgesteuerte Architektur kann die direkte Kopplung zwischen Komponenten verringern, bringt aber zusätzliche Anforderungen an asynchrone Fehlerbehandlung, Duplikate und Beobachtbarkeit mit sich. RabbitMQ bietet flexibles Routing und Bestätigungen auf Nachrichtenebene; Kafka bietet ein verteiltes Ereignisprotokoll, das innerhalb seiner Aufbewahrungseinstellungen erneut gelesen werden kann. Die Wahl hängt von den Anforderungen des Systems und den Eigenschaften [verteilter Systeme](/de/p/cap-theorem-distributed-systems-tradeoff/) ab.

# 7. Fortgeschrittene Entwurfsmuster und Betrieb in ereignisgesteuerten Architekturen

Wenn eine ereignisgesteuerte Architektur in tatsächlichen Enterprise-Systemen eingeführt wird, entstehen neue Herausforderungen. Dazu gehören Datenkonsistenz, Fehlerbehandlung und Systembeobachtbarkeit (Observability). Hier erläutern wir fortgeschrittene Muster zur Lösung dieser Probleme.

## 7.1 Verteilte Transaktionen mit dem Saga-Muster

Two-Phase Commit (2PC) und das Saga-Muster haben unterschiedliche Abwägungen. Ein synchrones 2PC über mehrere Dienste kann je nach System Verfügbarkeit und Leistung beeinträchtigen; Saga ist ein möglicher Ansatz zur Koordination asynchroner Abläufe.

Beim Saga-Muster wird ein verteilter Workflow als Abfolge lokaler Transaktionen dargestellt. Jeder Dienst führt eine lokale Transaktion aus und veröffentlicht nach Abschluss ein Ereignis, um den nächsten Schritt auszulösen. Wenn ein Schritt fehlschlägt, kann eine Kompensationsaktion die Auswirkungen vorheriger Schritte ausgleichen; sie macht diese nicht zwingend buchstäblich rückgängig.

Bei Sagas gibt es die „Orchestrierung“, bei der ein zentraler Controller die Schritte vorgibt, und die „Choreografie“, bei der die Dienste autonom Ereignisse abonnieren und darauf reagieren. In einer EDA mit einem Event-Bus wie Kafka lässt sich die Choreografie-Saga sehr natürlich implementieren.

Eine Kompensation setzt den Zustand nicht zwingend exakt zurück; sie ist eine neue Geschäftsoperation, die Auswirkungen früherer Schritte ausgleicht.

## 7.2 Outbox-Muster und Idempotenz

Wenn ein Dienst seine eigene Datenbank aktualisiert und gleichzeitig ein Ereignis an Kafka oder RabbitMQ senden muss, können Datenbankänderung und Broker-Publikation bei getrennten Systemen nicht ohne Weiteres atomar ausgeführt werden. Stürzt der Prozess zwischen diesen Schritten ab, kann eine Inkonsistenz entstehen.

Das **Transactional-Outbox-Muster** hilft, dieses Problem zu behandeln. Der Dienst schreibt innerhalb derselben Datenbanktransaktion wie die eigentliche Datenaktualisierung einen Eintrag für das zu sendende Ereignis in eine Outbox-Tabelle. Anschließend liest ein separater Hintergrundprozess (z. B. ein CDC-Tool wie Debezium) den Eintrag und versucht, das Ereignis an den Message Broker zu übertragen. Die Zustellgarantie hängt davon ab, wie Wiederholungen, Publisher Confirms und Duplikate behandelt werden.

Damit einhergehend ist es unabdingbar, dass der Consumer, der die Ereignisse empfängt, so konzipiert ist, dass sich das Ergebnis auch dann nicht ändert, wenn er dasselbe Ereignis mehrmals empfängt, er also die Eigenschaft der **Idempotenz** (Idempotency) besitzt.

Für die gewünschte Zustellgarantie müssen Wiederholungen, Publisher Confirms und Duplikate korrekt behandelt werden; dasselbe Ereignis kann mehrfach eintreffen.

## 7.3 Detaillierte Kafka-Architektur: Das Geheimnis der Leistung

Sehen wir uns einige Mechanismen an, die den Durchsatz von Kafka beeinflussen können.

### 7.3.1 Zero-Copy-Technologie und Page Cache
Kafka kann je nach Betriebssystem und Übertragungspfad Zero-Copy-Optimierungen wie den Linux-Systemaufruf `sendfile` nutzen. Außerdem kann der Page Cache des Betriebssystems sequenzielle Lesezugriffe unterstützen. Welche Optimierungen greifen und wie stark sie sich auswirken, hängt von Plattform und Konfiguration ab.

### 7.3.2 Batch-Verarbeitung und Komprimierung von Nachrichten
Kafka-Producer können Nachrichten in Batches zusammenfassen und diese mit Algorithmen wie LZ4 oder Snappy komprimieren. Das kann Netzwerk- und Speicherbedarf senken; die Wirkung hängt von Nachrichtengröße, Konfiguration und Last ab.

## 7.4 Dead Letter Queue (DLQ)

Nachrichten, deren Verarbeitung wiederholt fehlschlägt, können nach konfigurierten Wiederholungen und Wartezeiten in eine DLQ verschoben werden. Die Bedingungen hängen vom Broker und seiner Konfiguration ab. Auch danach sind Alarmierung, Ursachenanalyse und ein sicherer Wiederverarbeitungsablauf nötig.


## 7.5 Gewährleistung der Beobachtbarkeit (Observability)

Bei verketteter asynchroner Verarbeitung kann es schwierig sein, Verzögerungen und Fehler zu lokalisieren. **Distributed Tracing** (etwa mit OpenTelemetry) hilft, Komponenten über einen Trace-Kontext zu verbinden. Ein Kontext kann mehrere Nachrichten eines Ablaufs umfassen; die Trace-ID ersetzt daher keine fachliche Ereignis-ID. Tracing sollte mit Logs, Metriken und Alarmen kombiniert werden.

---
title: "Arquitetura Orientada a Eventos e Filas de Mensagens (Kafka, RabbitMQ)"
description: "Design orientado a eventos que reduz o acoplamento entre sistemas através de comunicação assíncrona, e o papel dos message brokers."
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

# 1. Um convite à Arquitetura Orientada a Eventos

Os sistemas de software modernos possuem uma escala e complexidade sem precedentes. Com a [arquitetura de microsserviços](/pt/p/microservices-architecture-bff-api-gateway/) se tornando a norma, como projetamos a comunicação entre os serviços é um fator crucial que determina o desempenho, a disponibilidade e a manutenibilidade de todo o sistema. Neste contexto, a **Arquitetura Orientada a Eventos** (Event-Driven Architecture: EDA) estabeleceu uma posição firme como um paradigma poderoso para reduzir o acoplamento entre sistemas e alcançar alta escalabilidade.

# 2. Desafios da Comunicação Síncrona (REST / gRPC)

A abordagem mais intuitiva para a comunicação entre serviços em [sistemas distribuídos](/pt/p/cap-theorem-distributed-systems-tradeoff/) é a **comunicação síncrona** via APIs REST usando requisições/respostas HTTP ou o gRPC como outra opção de RPC. No entanto, a comunicação síncrona tem vários desafios inerentes.

## 2.1 Alto Acoplamento e Falhas em Cascata
Na comunicação síncrona, o chamador (cliente) e o chamado (servidor) estão fortemente acoplados no tempo. O cliente deve esperar até que o servidor retorne uma resposta, e se o servidor falhar ou a resposta for atrasada devido à alta carga, o impacto se espalhará para o cliente. Se isso ocorrer em cadeia, corre-se o risco de causar uma **falha em cascata** que derrubará todo o sistema.

## 2.2 Acúmulo de Latência
No processamento de transações onde vários serviços são chamados sequencialmente, a latência de cada chamada é somada. Por exemplo, no processamento de pedidos, se chamarmos três serviços ("verificação de estoque", "processamento de pagamento" e "arranjos de envio") de forma síncrona, o tempo total de resposta de cada serviço se tornará o tempo de espera do usuário.

## 2.3 Limitações de Escalabilidade
Quando ocorrem picos de tráfego temporários (burst traffic), é difícil nivelar o tráfego com a comunicação síncrona, exigindo um rápido scale-out (aumento horizontal de escala) dos recursos do serviço que recebe as requisições diretamente. Se as gravações no banco de dados se tornarem um gargalo, a escalabilidade de todo o sistema será limitada.

# 3. Fundamentos da Arquitetura Orientada a Eventos (EDA)

A **Arquitetura Orientada a Eventos** surgiu para superar esses desafios. Na EDA, as mudanças de estado do sistema são representadas como "eventos" e trocadas de forma assíncrona entre os componentes.

## 3.1 Modelo Publisher-Subscriber (Pub/Sub)

O núcleo da EDA é o **modelo Publisher-Subscriber** (Pub/Sub). Neste modelo, um "message broker" (mediador de mensagens) existe entre o lado que gera os eventos (publisher) e o lado que consome os eventos (subscriber). O publisher só precisa enviar o evento para o broker e não precisa saber quem receberá esse evento. Da mesma forma, o subscriber só precisa receber os eventos de interesse do broker e não precisa saber quem os publicou.

```mermaid
flowchart LR
    P1["Publisher A"] --> B["Message Broker"]
    P2["Publisher B"] --> B
    B --> S1["Subscriber X"]
    B --> S2["Subscriber Y"]
    B --> S3["Subscriber Z"]
```

Um broker ou uma fila pode armazenar mensagens temporariamente para absorver picos de tráfego, respeitando os limites de capacidade e controle de fluxo. A saturação da fila e as falhas nos sistemas posteriores ainda precisam ser tratadas.

## 3.2 Padrão de Event Sourcing

Um padrão de design importante relacionado à EDA é o **Event Sourcing**. Nas aplicações tradicionais baseadas em CRUD, apenas o "estado atual" dos dados é salvo no banco de dados. Por outro lado, no Event Sourcing, todas as operações que alteram o estado do sistema são salvas como uma "sequência de eventos" imutável.

Se o estado atual for necessário, ele é reconstruído reproduzindo os eventos retidos em ordem. Isso pode fornecer um histórico de auditoria e permitir reconstruir estados anteriores enquanto os eventos necessários estiverem disponíveis. É preciso planejar a evolução do esquema, o custo do replay e a política de retenção. Event Sourcing pode ser combinado com CQRS (Command Query Responsibility Segregation), que separa os modelos de leitura e escrita, mas são padrões independentes.

# 4. Filas de Mensagens e Streaming: RabbitMQ e Kafka

Historicamente, as filas de mensagens (message queues) e as plataformas de streaming de eventos se desenvolveram como os dois principais middlewares para realizar a entrega assíncrona de eventos. Aqui, compararemos **RabbitMQ** e **Apache Kafka**, que são os principais representantes de cada um, e nos aprofundaremos nas diferenças em suas arquiteturas.

## 4.1 RabbitMQ: Fila de Mensagens Tradicional e Robusta

RabbitMQ é um message broker altamente comprovado projetado com base no AMQP (Advanced Message Queuing Protocol).

### 4.1.1 Flexibilidade de Roteamento (Exchange e Queue)
A maior característica do RabbitMQ é a sua função de roteamento de mensagens muito rica. Os publishers não enviam mensagens diretamente para a fila, mas para um componente chamado **Exchange**. O Exchange distribui as mensagens para a fila apropriada de acordo com regras predefinidas (bindings).

- **Direct Exchange**: Encaminha quando a chave de roteamento (routing key) da mensagem e a chave de ligação (binding key) da fila coincidem exatamente.
- **Topic Exchange**: Encaminha baseado em correspondência de padrões (pattern matching) flexível usando curingas.
- **Fanout Exchange**: Transmite (broadcast) incondicionalmente para todas as filas vinculadas.

### 4.1.2 Ciclo de Vida da Mensagem e Gerenciamento de Estado
O RabbitMQ oferece confirmações de entrega (ACK) e opções de nova tentativa, por exemplo, com o roteamento para uma Dead Letter Queue. Com confirmações manuais, o consumer envia um ACK após processar a mensagem, que então pode ser removida da fila. Se a conexão cair antes do ACK, a mensagem pode ser entregue novamente e processada mais de uma vez. A durabilidade também depende das configurações da fila e da mensagem e das confirmações do publisher.

## 4.2 Apache Kafka: Streaming de Eventos Distribuído

O desenvolvimento do Kafka começou no LinkedIn como uma plataforma distribuída de streaming de eventos. Seu modelo de arquitetura difere do RabbitMQ.

### 4.2.1 Estrutura Distribuída por Tópicos e Partições
No Kafka, as mensagens (eventos) são classificadas em categorias lógicas chamadas **tópicos** (topics). E para alcançar escalabilidade, um único tópico é fisicamente dividido em várias **partições** (partitions). Cada partição é persistida em disco como um arquivo de log de acréscimo ordenado e imutável (Commit Log).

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

### 4.2.2 Offset e "Dumb Broker, Smart Consumer"
O Kafka não exclui uma mensagem assim que um consumer a lê. Os registros permanecem disponíveis de acordo com a política de retenção configurada. O consumer gerencia o **offset**, que indica até onde leu uma partição; um consumer group pode confirmar offsets no Kafka. Quais registros continuam disponíveis depende da retenção por tempo ou tamanho e das configurações de compactação. Esse modelo reduz algumas tarefas de gerenciamento no broker, mas o throughput real depende do tamanho das mensagens, da configuração, do hardware, da replicação, dos requisitos de durabilidade e da carga de trabalho; não há um valor fixo aplicável a todos os sistemas.


## 4.3 Comparação e Casos de Uso de RabbitMQ e Kafka

- **Casos de Uso Apropriados para RabbitMQ**:
  Fila de trabalhos (job queue) que requer roteamento complexo, processamento confiável de cada mensagem e gerenciamento de ACK (ex: tarefas de envio de e-mail, processamento pesado de imagens, gerenciamento de tarefas no fluxo de pedidos, etc.).
- **Casos de Uso Apropriados para Kafka**:
  Sistemas que processam grandes volumes de dados e precisam reler eventos dentro do período de retenção, como agregação de logs, rastreamento do comportamento do usuário, processamento de streams e armazenamento de eventos para Event Sourcing. A retenção e a compactação devem ser configuradas de acordo com a necessidade de replay histórico.

# 5. Exemplo de Implementação: Código para RabbitMQ e Kafka

Vamos ver exemplos simples de código usando cada middleware.

## 5.1 Exemplo de Implementação com RabbitMQ (Node.js / amqplib)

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
    channel.prefetch(1); // Processa um por vez
    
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

## 5.2 Exemplo de Implementação com Kafka (Node.js / kafkajs)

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

# 6. Conclusão

A arquitetura orientada a eventos pode reduzir o acoplamento direto entre componentes, mas acrescenta trabalho no tratamento de falhas assíncronas, duplicatas e observabilidade. O RabbitMQ oferece roteamento flexível e confirmações por mensagem; o Kafka oferece um log distribuído de eventos que pode ser relido dentro das configurações de retenção. A escolha depende dos requisitos do sistema e das características dos [sistemas distribuídos](/pt/p/cap-theorem-distributed-systems-tradeoff/).

# 7. Padrões de Design Avançados e Operações na Arquitetura Orientada a Eventos

Ao introduzir a arquitetura orientada a eventos em sistemas empresariais do mundo real, surgem novos desafios. Estes incluem consistência de dados, tratamento de erros e a observabilidade do sistema. Aqui explicamos padrões avançados para resolver isso.

## 7.1 Padrão Saga para Transações Distribuídas

O commit de duas fases (2PC) e o padrão Saga têm compensações diferentes. Um 2PC síncrono entre serviços pode afetar a disponibilidade e o desempenho, dependendo do sistema; Saga é uma opção para coordenar fluxos de trabalho assíncronos.

No padrão Saga, um fluxo de trabalho distribuído é representado como uma série de transações locais. Cada serviço executa sua transação local e, após a conclusão, publica um evento para acionar a próxima etapa. Se alguma etapa falhar, uma ação compensatória pode neutralizar os efeitos das etapas anteriores; ela não necessariamente desfaz esses efeitos literalmente.

Existem dois tipos de Sagas: o tipo "orquestração" (Orchestration), onde um controlador central direciona as etapas, e o tipo "coreografia" (Choreography), onde cada serviço assina os eventos e opera autonomamente. Em uma EDA usando um event bus como o Kafka, Sagas do tipo coreografia podem ser implementadas de maneira muito natural.


## 7.2 Padrão Outbox e Idempotência

Quando um serviço atualiza seu banco de dados e também precisa publicar um evento no Kafka ou RabbitMQ, a gravação no banco e a publicação no broker normalmente são operações separadas. Uma transação local não torna as duas etapas atômicas, a menos que um protocolo de transação distribuída seja usado explicitamente. Uma falha entre as etapas pode causar inconsistência.

O **Padrão Transactional Outbox** ajuda a tratar esse problema. O serviço grava o evento em uma tabela Outbox dentro da mesma transação de banco de dados que a atualização principal dos dados. Depois, um processo em segundo plano separado (por exemplo, uma ferramenta CDC como o Debezium) lê o registro e tenta transferi-lo para o broker. A garantia de entrega depende de como novas tentativas, confirmações do publisher e duplicatas são tratadas.

Como resultado disso, é essencial projetar o lado do consumer que recebe os eventos com a propriedade de que o resultado não mude mesmo que o mesmo evento seja recebido várias vezes, ou seja, **Idempotência** (Idempotency).


## 7.3 Arquitetura Detalhada do Kafka: O Segredo da Performance

Vamos examinar alguns mecanismos que podem influenciar o throughput do Kafka.

### 7.3.1 Tecnologia Zero-Copy e Page Cache
Dependendo do sistema operacional e do caminho de transferência, o Kafka pode usar otimizações zero-copy, como a chamada `sendfile` do Linux. O page cache do sistema operacional também pode favorecer leituras sequenciais. As otimizações disponíveis e seus efeitos dependem da plataforma e da configuração.

### 7.3.2 Processamento em Lote (Batch) e Compressão de Mensagens
Os producers do Kafka podem agrupar mensagens em lotes e comprimi-los com algoritmos como LZ4 ou Snappy. Isso pode reduzir o uso de rede e armazenamento; o efeito depende do tamanho das mensagens, da configuração e da carga.

## 7.4 Fila de mensagens não processadas (DLQ)

Mensagens cujo processamento falha repetidamente podem ser encaminhadas a uma DLQ após a configuração do número de tentativas e dos intervalos. As condições dependem do broker e de sua configuração. Alertas, investigação e um procedimento seguro de reprocessamento continuam necessários.


## 7.5 Garantindo a Observabilidade (Observability)

Em sistemas com processamento assíncrono encadeado, pode ser difícil localizar atrasos e erros. O **rastreamento distribuído** (por exemplo, com OpenTelemetry) ajuda a conectar componentes por meio do contexto de trace. Um contexto pode abranger várias mensagens; por isso, o Trace ID não substitui o ID do evento de negócio. Combine o rastreamento com logs, métricas e alertas.

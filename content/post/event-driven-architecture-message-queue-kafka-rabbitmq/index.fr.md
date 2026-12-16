---
title: "Architecture orientée événements et files d'attente de messages (Kafka, RabbitMQ)"
description: "Conception orientée événements qui réduit le couplage entre les systèmes grâce à la communication asynchrone, et le rôle des courtiers de messages."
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

# 1. Invitation à l'architecture orientée événements

Les systèmes logiciels modernes ont une ampleur et une complexité sans précédent. L'[architecture microservices](/fr/p/microservices-architecture-bff-api-gateway/) devenant la norme, la manière de concevoir la communication entre les services est un élément crucial qui détermine les performances, la disponibilité et la maintenabilité de l'ensemble du système. Dans ce contexte, l'**architecture orientée événements** (Event-Driven Architecture : EDA) s'est solidement établie comme un paradigme puissant pour réduire le couplage entre les systèmes et atteindre une grande évolutivité.

# 2. Les défis de la communication synchrone (REST / gRPC)

L'approche la plus intuitive pour la communication inter-services dans un [système distribué](/fr/p/cap-theorem-distributed-systems-tradeoff/) est la **communication synchrone** via des API REST avec requêtes/réponses HTTP ou via gRPC comme autre option RPC. Cependant, la communication synchrone présente plusieurs défis inhérents.

## 2.1 Couplage fort et pannes en cascade
Dans la communication synchrone, l'appelant (client) et l'appelé (serveur) sont fortement couplés temporellement. Le client doit attendre que le serveur réponde. Si le serveur tombe en panne ou si la réponse est retardée sous une forte charge, l'impact se propage au client. Si cela se produit en chaîne, cela risque de provoquer des **pannes en cascade** qui font tomber l'ensemble du système.

## 2.2 Accumulation de latence
Dans les traitements transactionnels où plusieurs services sont appelés séquentiellement, la latence de chaque appel s'additionne. Par exemple, si le traitement d'une commande appelle de manière synchrone trois services : "vérification des stocks", "traitement du paiement" et "organisation de la livraison", la somme des temps de réponse de chaque service devient le temps d'attente de l'utilisateur.

## 2.3 Limites de l'évolutivité
Lorsqu'un pic de trafic temporaire (trafic en rafale) se produit, il est difficile de lisser le trafic avec une communication synchrone, et il est nécessaire d'augmenter rapidement les ressources du service qui reçoit directement les requêtes. Si l'écriture dans la base de données devient un goulot d'étranglement, l'évolutivité de l'ensemble du système est limitée.

# 3. Bases de l'architecture orientée événements (EDA)

Pour surmonter ces défis, l' **architecture orientée événements** a fait son apparition. Dans l'EDA, les changements d'état du système sont représentés comme des "événements" et échangés de manière asynchrone entre les composants.

## 3.1 Modèle Éditeur-Abonné (Pub/Sub)

Au cœur de l'EDA se trouve le **modèle Éditeur-Abonné** (Pub/Sub). Dans ce modèle, il y a un "courtier de messages" (message broker) qui agit comme intermédiaire entre celui qui génère les événements (l'éditeur/publisher) et celui qui les consomme (l'abonné/subscriber). L'éditeur n'a qu'à envoyer les événements au courtier, sans avoir besoin de savoir qui les recevra. De même, l'abonné n'a qu'à recevoir les événements qui l'intéressent du courtier, sans avoir besoin de savoir qui les a publiés.

```mermaid
flowchart LR
    P1["Éditeur A"] --> B["Courtier de messages"]
    P2["Éditeur B"] --> B
    B --> S1["Abonné X"]
    B --> S2["Abonné Y"]
    B --> S3["Abonné Z"]
```

Un broker ou une file peut mettre temporairement les messages en mémoire tampon pour absorber les pics de trafic, dans les limites de capacité et de contrôle de flux. La saturation de la file et les pannes en aval restent à gérer.

## 3.2 Modèle de l'Event Sourcing

Un modèle de conception important lié à l'EDA est l' **Event Sourcing**. Dans les applications traditionnelles basées sur le CRUD, seul "l'état actuel" des données est stocké dans la base de données. En revanche, avec l'Event Sourcing, toutes les opérations qui modifient l'état du système sont stockées sous forme d'une "séquence d'événements" immuable.

Si l'état actuel est nécessaire, il est reconstruit en rejouant les événements conservés dans l'ordre. Cela peut fournir un historique d'audit et permettre de reconstruire des états antérieurs tant que les événements nécessaires sont disponibles. Il faut planifier l'évolution du schéma, le coût du rejeu et la politique de rétention. Event Sourcing peut être associé à CQRS (Command Query Responsibility Segregation), qui sépare les modèles de lecture et d'écriture, mais ces deux modèles sont indépendants.

# 4. Files d'attente de messages et Streaming : RabbitMQ et Kafka

En tant que middleware pour réaliser la distribution asynchrone d'événements, deux types se sont historiquement développés : les files d'attente de messages et les plateformes de streaming d'événements. Ici, nous comparerons leurs représentants, **RabbitMQ** et **Apache Kafka**, et approfondirons leurs différences architecturales.

## 4.1 RabbitMQ : File d'attente de messages traditionnelle et robuste

RabbitMQ est un courtier de messages très éprouvé conçu sur la base d'AMQP (Advanced Message Queuing Protocol).

### 4.1.1 Flexibilité du routage (Exchange et Queue)
La plus grande caractéristique de RabbitMQ est que ses fonctionnalités de routage de messages sont très riches. L'éditeur n'envoie pas le message directement à la file d'attente, mais l'envoie à un composant appelé **Exchange**. L'Exchange distribue le message à la file d'attente appropriée selon des règles prédéfinies (bindings).

- **Direct Exchange** : Transfère lorsque la clé de routage du message correspond exactement à la clé de liaison de la file d'attente.
- **Topic Exchange** : Transfère basé sur une correspondance de motif flexible utilisant des caractères génériques.
- **Fanout Exchange** : Diffuse inconditionnellement à toutes les files d'attente liées.

### 4.1.2 Cycle de vie des messages et gestion d'état
RabbitMQ propose des accusés de réception (ACK) et des options de nouvelle tentative, par exemple le routage vers une Dead Letter Queue. Avec les accusés manuels, le consommateur envoie un ACK après le traitement et le message peut alors être supprimé de la file. Si la connexion est interrompue avant l'ACK, le message peut être livré de nouveau et traité plusieurs fois. La durabilité dépend aussi des réglages de la file, du message et des confirmations du producteur.

## 4.2 Apache Kafka : Streaming d'événements distribué

Le développement de Kafka a commencé chez LinkedIn comme plateforme distribuée de streaming d'événements. Son modèle architectural diffère de celui de RabbitMQ.

### 4.2.1 Structure distribuée via Topics et Partitions
Dans Kafka, les messages (événements) sont classés en catégories logiques appelées **Topics**. Et pour réaliser l'évolutivité, un topic est physiquement divisé en plusieurs **Partitions**. Chaque partition est conservée sur le disque sous la forme d'un fichier journal ordonné et immuable, en mode ajout uniquement (Commit Log).

```mermaid
flowchart TD
    subgraph "Cluster Kafka"
        subgraph "Topic : événements utilisateurs"
            P0["Partition 0"]
            P1["Partition 1"]
            P2["Partition 2"]
        end
    end
    
    subgraph "Groupe de consommateurs A"
        C1["Consommateur 1"]
        C2["Consommateur 2"]
    end
    
    P0 --> C1
    P1 --> C1
    P2 --> C2
```

### 4.2.2 Offset et "Dumb Broker, Smart Consumer"
Kafka ne supprime pas un message dès qu'un consommateur le lit. Les enregistrements restent disponibles selon la politique de rétention configurée. Le consommateur gère l'**offset**, qui indique jusqu'où il a lu une partition ; un groupe de consommateurs peut valider ses offsets dans Kafka. Les enregistrements conservés dépendent de la rétention par durée ou taille et de la compaction. Ce modèle réduit certaines tâches de gestion côté broker, mais le débit réel dépend de la taille des messages, de la configuration, du matériel, de la réplication, des exigences de durabilité et de la charge ; aucun chiffre fixe ne vaut pour tous les systèmes.


## 4.3 Comparaison et cas d'utilisation de RabbitMQ et Kafka

- **Cas d'utilisation appropriés pour RabbitMQ** :
  Lorsqu'un routage complexe est nécessaire, des files d'attente de travaux nécessitant un traitement fiable et une gestion des ACK par message (ex : tâches d'envoi d'e-mails, traitements d'images lourds, gestion des tâches dans les flux de commandes).
- **Cas d'utilisation appropriés pour Kafka** :
  Systèmes qui traitent de grandes quantités de données et doivent relire les événements dans la période de rétention, comme l'agrégation de journaux, le suivi du comportement des utilisateurs, le traitement de flux et les magasins d'événements pour Event Sourcing. La rétention et la compaction doivent être configurées selon le besoin de rejouer les événements historiques.

# 5. Exemples d'implémentation : Code pour RabbitMQ et Kafka

Examinons des implémentations de code simples utilisant chaque middleware.

## 5.1 Exemple d'implémentation de RabbitMQ (Node.js / amqplib)

### Éditeur (publisher.js)
```javascript
const amqp = require('amqplib');

async function send() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createConfirmChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    const msg = 'Bonjour RabbitMQ !';
    
    channel.sendToQueue(queue, Buffer.from(msg), { persistent: true });
    await channel.waitForConfirms();
    console.log(" [x] Envoyé '%s'", msg);
    
    await channel.close();
    await connection.close();
}
send();
```

### Consommateur (consumer.js) — RabbitMQ
```javascript
const amqp = require('amqplib');

async function receive() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    channel.prefetch(1); // Traiter un par un
    
    console.log(" [*] En attente de messages dans %s.", queue);
    channel.consume(queue, (msg) => {
        if (msg === null) return;
        console.log(" [x] Reçu '%s'", msg.content.toString());
        setTimeout(() => {
            console.log(" [x] Terminé");
            channel.ack(msg);
        }, 1000);
    }, { noAck: false });
}
receive();
```

## 5.2 Exemple d'implémentation de Kafka (Node.js / kafkajs)

### Producteur (producer.js)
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
      { value: 'Bonjour Kafka !' },
    ],
  });
  console.log("Message envoyé à Kafka");
  await producer.disconnect();
}
run();
```

### Consommateur (consumer.js)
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

Une architecture orientée événements peut réduire le couplage direct entre composants, mais ajoute des difficultés liées aux erreurs asynchrones, aux doublons et à l’observabilité. RabbitMQ propose un routage flexible et des accusés de réception par message ; Kafka propose un journal d’événements distribué qui peut être relu dans les limites de sa rétention. Le choix dépend des besoins du système et des compromis propres aux [systèmes distribués](/fr/p/cap-theorem-distributed-systems-tradeoff/).

# 7. Modèles de conception avancés et opérations dans l'architecture orientée événements

Lorsque l'architecture orientée événements est introduite dans les systèmes d'entreprise réels, de nouveaux défis émergent. Ceux-ci incluent la cohérence des données, la gestion des erreurs et l'observabilité du système. Ici, nous expliquerons des modèles avancés pour résoudre ces problèmes.

## 7.1 [Transaction](https://kenji.blog/fr/p/rdbms-transaction-acid-isolation-level-lock/)s distribuées avec le modèle Saga

La validation en deux phases (2PC) et Saga présentent des compromis différents. Un 2PC synchrone entre plusieurs services peut affecter la disponibilité et les performances selon le système ; Saga est une option pour coordonner des workflows asynchrones.

Dans le modèle Saga, un workflow distribué est représenté comme une séquence de transactions locales. Chaque service exécute une transaction locale et, une fois terminée, publie un événement pour déclencher l'étape suivante. Si une étape échoue, une action de compensation peut contrebalancer les effets des étapes précédentes ; elle ne les annule pas nécessairement au sens strict.

Les Sagas peuvent être de type "Orchestration", où un contrôleur central dicte les étapes, ou "Chorégraphie", où chaque service s'abonne de manière autonome aux événements et agit. Dans une EDA utilisant un bus d'événements comme Kafka, une saga chorégraphiée peut être implémentée très naturellement.


## 7.2 Modèle Outbox et Idempotence

Lorsqu'un service met à jour sa base de données et doit aussi publier un événement vers Kafka ou RabbitMQ, l'écriture en base et la publication vers le broker sont généralement deux opérations distinctes. Une transaction locale ne les rend pas atomiques, sauf si un protocole de transaction distribuée est explicitement utilisé. Un arrêt entre les deux opérations peut donc créer une incohérence.

Le **modèle Transactional Outbox** aide à traiter ce problème. Le service écrit l'événement dans une table Outbox au sein de la même transaction de base de données que la mise à jour principale. Un processus d'arrière-plan distinct (par exemple un outil CDC comme Debezium) lit ensuite l'enregistrement et tente de le transférer au broker. La garantie de livraison dépend du traitement des nouvelles tentatives, des confirmations du producteur et des doublons.

Par conséquent, il est essentiel de concevoir le côté consommateur qui reçoit l'événement de manière à ce qu'il ait la propriété d' **idempotence** (Idempotency), c'est-à-dire que le résultat reste le même même si le même événement est reçu plusieurs fois.


## 7.3 Architecture détaillée de Kafka : Le secret de ses performances

Voyons quelques mécanismes qui peuvent influer sur le débit de Kafka.

### 7.3.1 Technologie Zero-Copy et Cache de pages
Selon le système d'exploitation et le chemin de transfert, Kafka peut utiliser des optimisations zero-copy telles que l'appel système Linux `sendfile`. Le cache de pages du système peut aussi favoriser les lectures séquentielles. Les optimisations disponibles et leur effet dépendent de la plateforme et de la configuration.

### 7.3.2 Traitement par lots et compression des messages
Les producteurs Kafka peuvent regrouper les messages en lots et les compresser avec des algorithmes tels que LZ4 ou Snappy. Cela peut réduire l'usage du réseau et du stockage ; l'effet dépend de la taille des messages, de la configuration et de la charge.

## 7.4 File de messages en échec (DLQ)

Les messages dont le traitement échoue à répétition peuvent être dirigés vers une DLQ après un nombre de tentatives et des délais configurés. Les conditions dépendent du broker et de sa configuration. Des alertes, une enquête et une procédure de retraitement sûre restent nécessaires.


## 7.5 Assurer l'Observabilité (Observability)

Dans les systèmes où les traitements asynchrones s'enchaînent, il peut être difficile de localiser les retards et les erreurs. Le **traçage distribué** (par exemple avec OpenTelemetry) aide à relier les composants à l'aide du contexte de trace. Un contexte peut couvrir plusieurs messages ; l'identifiant de trace ne remplace donc pas l'identifiant métier d'un événement. Il convient de combiner le traçage avec les journaux, les métriques et les alertes.

---
title: "gRPC et Protocol Buffers : communiquer efficacement entre microservices"
description: "Le fonctionnement de gRPC avec Protocol Buffers et HTTP/2, ses avantages pratiques et ses limites."
slug: "grpc-and-protocol-buffers"
categories: ["technology", "software-development"]
tags: ["tech", "grpc", "protocol-buffers", "microservices", "network"]
date: 2026-09-27T13:47:26+09:00
image: "eyecatch.jpg"
---

Dans le développement de systèmes modernes, l'adoption de l'architecture des microservices est devenue un choix standard. Bien qu'il y ait de grands avantages à ce que chaque service puisse évoluer indépendamment et être développé avec différents langages ou piles technologiques, l'impact de la communication entre les services (communication inter-processus) sur les performances et la fiabilité du système n'a jamais été aussi important.

Les API REST sur HTTP/1.1 avec JSON restent courantes dans la communication entre microservices. **gRPC** avec **Protocol Buffers (Protobuf)** est une option pour les API entre services qui bénéficient de contrats définis par schéma et du streaming. Les performances et l'adéquation opérationnelle dépendent des données, de l'implémentation et de l'environnement.

Dans cet article, nous expliquerons en détail pourquoi gRPC et Protocol Buffers sont si puissants, leurs mécanismes et avantages, une comparaison avec JSON/REST, et les défis de leur adoption réelle.

## 1. Les limites de REST et JSON

Pour comprendre la supériorité de gRPC, il est d'abord nécessaire d'identifier les problèmes de l'approche traditionnelle REST + JSON.

### Coût d'analyse et taille des données de JSON
JSON (JavaScript Object Notation) est un format textuel qui présente le grand avantage d'être lisible par les humains. Cependant, il n'est pas nécessairement efficace pour les ordinateurs.

1. **Taille des données** : Comme JSON inclut les noms de champs sous forme de texte, il peut être plus volumineux que Protobuf pour de nombreux petits messages de même structure. La taille réelle dépend des données et de l'utilisation éventuelle d'une compression.
2. **Travail de sérialisation et de désérialisation** : Analyser JSON pour le convertir en valeurs applicatives utilise du temps CPU. Le coût et son effet sur la latence dépendent de la taille des messages, des bibliothèques, de la compression et du reste de l'application.

### Les goulots d'étranglement de HTTP/1.1
Les API REST traditionnelles fonctionnent principalement sur HTTP/1.1. HTTP/1.1 présente les limites structurelles suivantes :

- **Ordre des réponses sur une connexion** : Le pipelining HTTP/1.1 permet d'envoyer plusieurs requêtes, mais les réponses sur une même connexion doivent revenir dans l'ordre des requêtes. Une réponse antérieure lente peut donc retarder les suivantes sur cette connexion. Les clients peuvent ouvrir plusieurs connexions pour atténuer cet effet.
- **Compression des en-têtes** : La spécification de base HTTP/1.1 ne définit pas de compression des en-têtes comparable à HPACK dans HTTP/2. Les en-têtes répétés peuvent consommer de la bande passante, même si d'autres mécanismes de compression peuvent être utilisés dans un déploiement.
- **Streaming** : Les échanges HTTP ordinaires de requête et de réponse sont initiés par le client. La diffusion continue par le serveur ou le streaming bidirectionnel utilisent souvent d'autres mécanismes, tels que Server-Sent Events ou WebSocket.

## 2. Que sont les Protocol Buffers (Protobuf) ?

Développés par Google, les **Protocol Buffers** (abrégés en Protobuf) sont un mécanisme extensible et indépendant du langage et de la plateforme pour sérialiser des données structurées. Leur format binaire peut être plus compact que des formats textuels comme JSON, mais les écarts de taille et de vitesse dépendent des données, de l'implémentation, de la compression et de la charge.

### La puissance de la sérialisation binaire
Protobuf encode les données au format binaire. Au lieu d'envoyer les noms de champs sous forme de chaînes de caractères comme dans JSON, il utilise des entiers prédéfinis appelés « balises (numéros de champ) » pour identifier les données.

```protobuf
// user.proto
syntax = "proto3";

package user;

message UserRequest {
  int32 user_id = 1;
  string include_details = 2;
}

message UserResponse {
  int32 user_id = 1;
  string name = 2;
  bool is_active = 3;
}
```

Avec le schéma défini dans le fichier `.proto`, les données sont encodées dans un format binaire qui inclut les numéros de champ. Le runtime Protobuf récepteur analyse toujours ces données pour reconstruire les valeurs. Protobuf peut occuper moins d'espace et se sérialiser plus vite que JSON dans certains cas, mais l'écart dépend des données, du runtime, de la compression et de l'implémentation. Mesurez le workload réel au lieu de supposer un multiplicateur fixe.

### Développement piloté par les schémas
Avec Protobuf, les spécifications d'API sont définies dans des fichiers `.proto`, qui fournissent une description exploitable par les outils sans garantir à eux seuls l'accord entre documentation et implémentation.
À partir de ce fichier `.proto`, à l'aide du compilateur `protoc`, vous pouvez générer automatiquement des classes d'accès aux données pour différents langages tels que C++, Java, Python, Go, Ruby, C#, etc. Cela résout le problème éternel du développement d'API, à savoir la « divergence entre la documentation et l'implémentation ».

## 3. L'architecture de gRPC et HTTP/2

**gRPC** est un framework RPC (Remote Procedure Call) open source qui utilise Protocol Buffers par défaut comme langage de définition d'interface (IDL) et format de message. Les implémentations peuvent utiliser d'autres IDL ou formats de sérialisation si nécessaire.

```mermaid
graph TD
    A["Application Client (C++)"] -- "Stub gRPC" --> B["Transport HTTP/2"]
    B -- "Flux Binaire" --> C["Transport HTTP/2"]
    C -- "Serveur gRPC" --> D["Application Serveur (Go)"]
```

La plus grande caractéristique de gRPC est son adoption complète de **HTTP/2** comme protocole de communication.

### La révolution de la communication grâce à HTTP/2
HTTP/2 a été conçu pour résoudre bon nombre des problèmes rencontrés avec HTTP/1.1.

1. **Multiplexage** : Plusieurs flux HTTP/2 partagent une connexion TCP ; les trames de différents flux peuvent être entrelacées, tout en conservant l'ordre au sein de chaque flux. Cela réduit l'attente due à l'ordre des réponses en HTTP/1.1, mais ne supprime pas complètement le blocage en tête de ligne : la perte de paquets TCP peut retarder les flux de la même connexion.
2. **Cadrage binaire (Binary Framing)** : Contrairement au protocole textuel de HTTP/1.1, HTTP/2 divise et envoie toutes les données sous forme de trames binaires. Cela se marie très bien avec les données binaires de Protobuf.
3. **Compression des en-têtes (HPACK)** : Compresse efficacement les en-têtes HTTP redondants et économise la bande passante du réseau.

### Quatre modèles de communication
En tirant parti des capacités de streaming de HTTP/2, gRPC fournit quatre modèles de communication qui vont au-delà de la simple requête-réponse.

1. **RPC Unaire** : Le client envoie une seule requête et le serveur renvoie une seule réponse. C'est la forme la plus proche de l'API REST courante.
2. **RPC de Streaming Serveur** : Le client envoie une seule requête et le serveur renvoie un flux de données (plusieurs réponses). Utile pour renvoyer progressivement de grandes quantités de données.
3. **RPC de Streaming Client** : Le client envoie un flux de données et le serveur renvoie une seule réponse. Idéal pour les téléchargements de fichiers volumineux.
4. **RPC de streaming bidirectionnel** : Le client et le serveur utilisent chacun un flux indépendant pour envoyer et recevoir des données. Ce modèle peut convenir aux usages où les deux côtés envoient des données en continu, comme le chat. Tenez compte de la latence, de l'équilibrage de charge et de la complexité opérationnelle avant de le choisir.

## 4. Les avantages de gRPC dans un environnement de microservices

Les avantages spécifiques obtenus en adoptant gRPC dans une architecture de microservices sont les suivants :

### Des performances exceptionnelles
L'encodage binaire et le multiplexage HTTP/2 peuvent améliorer l'efficacité des données utiles et des connexions dans certaines conditions, mais gRPC n'offre pas toujours une latence plus faible. Comparez le workload réel, notamment la taille des messages, le traitement, la réutilisation des connexions, le nombre de flux simultanés et les appels entre services.

### Collaboration au-delà des barrières linguistiques
Dans les systèmes modernes, il n'est pas rare de trouver un environnement « polyglotte » (multilingue) où les composants de machine learning sont écrits en Python, la passerelle d'API à fort trafic en Go, et le backend existant en Java.
En utilisant gRPC et Protobuf, en partageant simplement les fichiers `.proto`, le code de communication optimisé pour chaque langage peut être généré automatiquement. Les développeurs n'ont plus besoin d'écrire des traitements réseau de bas niveau ou des traitements d'analyse JSON, et peuvent se concentrer sur l'implémentation de la logique métier.

### Sécurité de typage robuste et compatibilité ascendante
Les schémas Protobuf et le code généré peuvent détecter à la compilation certaines erreurs de type ou de nom de champ dans les langages à typage statique. Les API JSON peuvent aussi appliquer une validation de schéma, et les données reçues sont généralement validées à l'exécution.
Le format filaire Protobuf facilite certains changements compatibles, comme l'ajout de champs selon les règles documentées, mais tous les changements ne sont pas sûrs. Modifier les numéros ou les types de champs peut casser la compatibilité. Lorsqu'un champ inutilisé est supprimé, réservez son numéro et son nom et ne les réutilisez pas ; suivez les règles de compatibilité.

## 5. Défis et contre-mesures lors de l'adoption de gRPC

Bien que gRPC soit puissant, il existe certains obstacles à son adoption.

### Compatibilité avec les navigateurs
Les API des navigateurs n'exposent pas le comportement HTTP/2 et la gestion des trailers requis par gRPC standard de la même manière que les clients natifs. L'appel direct de gRPC standard depuis un navigateur est donc limité.
Les options courantes comprennent :
- **gRPC-Web** : Les clients de navigateur se connectent à un service gRPC via un proxy. L'implémentation officielle prend en charge les RPC unary et le streaming serveur, mais pas le streaming client ni bidirectionnel ; le streaming serveur nécessite le mode texte.
- **gRPC-Gateway** : Du code généré à partir des annotations HTTP dans les définitions `.proto` fournit un proxy inverse qui traduit les requêtes HTTP/JSON en gRPC et expose un accès de style REST à côté du service gRPC.

### Lisibilité pour les humains
Alors que le contenu JSON peut être facilement examiné avec une simple commande `curl`, Protobuf, étant binaire, ne peut pas être lu tel quel.
Pour le débogage pendant le développement, il est nécessaire d'utiliser des outils CLI dédiés comme `grpcurl` ou des clients d'API prenant en charge gRPC comme Postman. De plus, lors de la capture de paquets, il faut configurer Wireshark pour lire les fichiers `.proto` afin de les analyser.

## Conclusion

gRPC et Protocol Buffers sont des options utiles pour la communication entre services lorsque les contrats définis par schéma, le code généré ou le streaming répondent aux besoins. Les avantages en performances et en exploitation dépendent du workload et de l'implémentation.
JSON et REST restent utiles, notamment pour les API publiques et les clients de navigateur. Comparez les besoins, les clients pris en charge, l'observabilité, le débogage et les pratiques de compatibilité, puis mesurez les performances avant de choisir une architecture.

## Références

- [gRPC Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [Protocol Buffers: Proto Best Practices](https://protobuf.dev/best-practices/dos-donts/)
- [gRPC-Web README](https://github.com/grpc/grpc-web)
- [gRPC-Gateway: Introduction](https://grpc-ecosystem.github.io/grpc-gateway/docs/tutorials/introduction/)
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)

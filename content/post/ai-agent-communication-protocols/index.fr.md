---
title: "Histoire des protocoles de communication entre agents IA"
description: "De KQML et FIPA-ACL à A2A et MCP : histoire et normes actuelles de communication entre agents."
date: 2026-09-27T13:55:36+09:00
slug: ai-agent-communication-protocols
categories:
  - technology
  - software-development
tags:
  - tech
  - ai
  - agent
  - protocol
  - architecture
image: eyecatch.jpg
---

# Histoire des protocoles de communication entre agents IA

Les **systèmes multi-agents (SMA)**, dans lesquels des agents logiciels coopèrent pour résoudre des tâches, existaient avant les grands modèles de langage (LLM). Les LLM ont ajouté la génération en langage naturel et l’usage flexible d’outils à certains agents, sans remplacer les messages structurés, les API ni les communications fondées sur des événements. Les systèmes combinent ces mécanismes selon leurs besoins.

Cet article retrace la communication entre agents, de KQML et FIPA-ACL aux systèmes actuels fondés sur des LLM, et distingue les messages propres aux frameworks des protocoles ouverts A2A et MCP.

## 1. L'aube de la communication des agents : Partage des connaissances et transmission des intentions

Dans les années 1990, alors que l'ingénierie logicielle orientée agent était activement étudiée, des méthodes de communication standard pour permettre à plusieurs agents de partager mutuellement des connaissances et de mener des actions coordonnées ont été explorées.

### KQML (Knowledge Query and Manipulation Language)

KQML est un langage et un protocole d’échange d’informations entre logiciels à base de connaissances, élaboré dans le cadre du Knowledge Sharing Effort soutenu par la DARPA.
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** est un langage de communication entre agents normalisé par la FIPA. Ses actes de message s’appuient sur la théorie des actes de langage et rendent explicite l’acte de communication visé.

La structure d'un message FIPA-ACL est principalement composée des éléments suivants :

- **Performative** : L'intention de la communication telle que `inform`, `request`, `propose`, `cfp` (Call for Proposal).
- **Sender / Receiver** : Les identifiants de l'expéditeur et du destinataire.
- **Content** : Le contenu spécifique du message.
- **Language / Ontology** : Le langage utilisé pour décrire le Content (ex : KIF, SL) et l'ontologie référencée.
- **Protocol** : Le protocole d'interaction en cours (ex : Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

Ce qui précède est un exemple du célèbre **Contract Net Protocol (CNP)**. Le processus de coordination était clairement défini : un agent souhaitant déléguer une tâche (Initiator) demande des propositions à d'autres agents (Participants) via `cfp`, puis attribue la tâche à l'agent ayant fait la meilleure proposition (`accept-proposal`).

## 2. La transition vers l'ère moderne : Microservices et REST/gRPC

De la fin des années 2000 aux années 2010, avec l'évolution du Web, l'architecture logicielle est passée de la SOA (Architecture Orientée Services) à l'**architecture de microservices**.
Durant cette période, la communication entre agents a commencé à s'appuyer davantage sur des technologies Web standard (HTTP/REST, WebSockets, files d'attente de messages, puis gRPC) plutôt que sur des protocoles propriétaires (comme FIPA-ACL).

Les API fondées sur JSON se sont généralisées pour intégrer les services. Leurs contrats sont souvent définis par des schémas d’API ; des actes de langage ou des ontologies communs peuvent manquer, mais l’explicitation de l’intention et du sens dépend de chaque conception.
## 3. Agents LLM et communication entre frameworks

Les agents fondés sur des LLM peuvent dialoguer en langage naturel et utiliser des outils, mais la communication n’a pas évolué dans un seul sens, du JSON ou des API vers les prompts. Les systèmes combinent souvent des données de tâche structurées, l’état, les arguments d’outils et les événements avec du contenu en langage naturel.

### AutoGen : exemple historique et successeur

**AutoGen**, développé par Microsoft, a été l’un des frameworks utilisés pour des applications où plusieurs agents dialoguent. Son dépôt a été archivé en novembre 2026 et n’est plus maintenu. Microsoft recommande Microsoft Agent Framework pour les nouveaux projets et publie un guide de migration pour les utilisateurs d’AutoGen. Le diagramme ci-dessous illustre une ancienne boucle de dialogue ; ce n’est pas un protocole universel de communication entre agents.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "Consigne (langage naturel)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Proposition de code Python" --> UserProxy
    UserProxy -- "Résultat d’exécution / message d’erreur" --> Assistant
    Assistant -- "Code corrigé" --> UserProxy
```

Les types de messages et le comportement des conversations dépendent du framework et de l’application. Les rôles et les prompts peuvent guider un agent, mais ne définissent pas à eux seuls un protocole interopérable.

### CrewAI et orchestration des tâches

CrewAI permet d’organiser des agents autour de rôles et de tâches. L’application définit les descriptions des tâches et le format des résultats ; elle peut utiliser le langage naturel, des sorties structurées ou les deux. Il s’agit d’un modèle d’exécution propre au framework, et non d’un protocole commun à différents produits.

### LangGraph et flux avec état

LangGraph est un framework et un runtime d’orchestration de flux définis par un état partagé, des nœuds et des arêtes. Il peut combiner des étapes déterministes et des étapes pilotées par un modèle. L’état partagé dans un graphe ne constitue pas, à lui seul, une norme de communication entre agents issus de frameworks différents.

## 4. Enjeux de conception et interopérabilité

La communication entre agents doit concilier la souplesse du contenu et des données que les logiciels peuvent valider et acheminer.

1. **Interprétation et validation** : les messages en langage naturel et les sorties des modèles peuvent être ambigus. Selon le besoin, on peut combiner données typées, validation de schéma, contrôle des autorisations et revue humaine.
2. **Gestion de l’historique et du contexte** : conserver toute une conversation peut augmenter la taille des entrées et le coût. Les résumés et un état explicite sont utiles, mais il faut vérifier que les informations importantes ne sont pas perdues ou mal transmises.
3. **Interopérabilité** : les frameworks et services diffèrent par leurs formats de message et le cycle de vie des tâches. Le protocole ouvert A2A fournit un modèle commun pour la communication entre agents, mais le support et l’adoption varient ; la compatibilité doit être vérifiée.

## 5. A2A et MCP traitent des connexions différentes

Les systèmes actuels combinent des métadonnées structurées et du contenu en langage naturel. A2A et MCP normalisent des aspects différents de ces échanges.

### A2A : communication entre agents

Le protocole ouvert **Agent2Agent (A2A)** définit un modèle d’interaction commun entre agents indépendants, notamment la découverte de capacités et l’échange de tâches. L’existence d’une norme ne rend pas automatiquement compatibles les significations, les autorisations et les implémentations ; l’intégration et la validation restent nécessaires.

### MCP : applications d’IA et systèmes externes

**MCP (Model Context Protocol)** est une norme ouverte qui relie des applications d’IA à des systèmes externes. Les serveurs MCP peuvent exposer des outils, des ressources et des prompts que les clients découvrent et utilisent. MCP a un rôle différent d’A2A, consacré aux échanges entre agents ; les deux peuvent être employés ensemble.

### Sécurité entre organisations

Les échanges entre organisations exigent de définir clairement l’authentification, les autorisations, les limites de confiance, l’audit et la gestion des défaillances. Les signatures et la détection d’altération peuvent contribuer à la sécurité, mais ne prouvent pas à elles seules l’identité, les capacités ou le comportement sûr d’un agent.

## Conclusion

La communication entre agents a pris des formes différentes avec KQML et FIPA-ACL, les API Web et les systèmes fondés sur des LLM. Les messages structurés et le langage naturel coexistent toujours. A2A porte sur les interactions entre agents ; MCP relie les applications d’IA aux systèmes externes. Chaque conception doit préciser l’interopérabilité, l’authentification, les autorisations et la validation selon ses besoins.

## 6. Références

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)

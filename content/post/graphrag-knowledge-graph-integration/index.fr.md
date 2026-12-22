---
slug: graphrag-knowledge-graph-integration
title: "L'évolution du RAG : Intégration de GraphRAG et des graphes de connaissances"
description: "Une technologie qui dépasse les limites de la simple recherche vectorielle. Plongée approfondie dans les méthodes d'extraction de liens sémantiques utilisant des graphes de connaissances et l'architecture de GraphRAG."
categories: ["technology", "software-development"]
tags: ["tech", "ai", "rag", "knowledge-graph", "llm"]
image: eyecatch.jpg
date: 2026-09-27T13:47:00+09:00
---

# L'évolution du RAG : Intégration de GraphRAG et des graphes de connaissances

L'essor des grands modèles de langage (LLM) a permis des avancées spectaculaires dans le domaine du traitement du langage naturel. Cependant, les LLM seuls présentent certains défis, tels que "l'incapacité de s'adapter aux informations récentes non incluses dans les données d'entraînement" et "la possibilité de générer des hallucinations". Le **RAG (Retrieval-Augmented Generation : Génération Augmentée par la Recherche)** s'est largement imposé comme moyen de résoudre ces problèmes.

Le RAG traditionnel s'appuyait principalement sur la "recherche vectorielle", où les documents sont divisés en morceaux (chunks), vectorisés, et soumis à une recherche de similarité. Néanmoins, pour des contextes complexes ou le raisonnement d'informations réparties sur plusieurs documents, la simple recherche vectorielle atteint ses limites. C'est pourquoi le "**GraphRAG**", qui intègre les **graphes de connaissances (Knowledge Graphs)** au RAG, attire actuellement beaucoup d'attention.

Dans cet article, nous partirons des limites du RAG traditionnel basé sur la recherche vectorielle, pour explorer en profondeur et en détail les méthodes d'extraction de liens sémantiques à l'aide de graphes de connaissances, ainsi que l'architecture de GraphRAG et les meilleures pratiques pour son implémentation.

---

## 1. Les limites du RAG traditionnel basé sur la recherche vectorielle

### Le fonctionnement et les avantages de la recherche vectorielle

Le RAG traditionnel fonctionne principalement selon le flux suivant :

1. **Indexation des documents** : Les données non structurées de l'entreprise (fichiers PDF, fichiers texte, wiki interne, etc.) sont lues et divisées en morceaux (chunks) d'une taille définie.
2. **Génération d'embeddings** : Chaque morceau divisé est converti en un point dans un espace vectoriel multidimensionnel à l'aide d'un modèle d'embedding.
3. **Stockage dans une base de données vectorielle** : Les vecteurs générés sont sauvegardés, avec le texte original, dans une base de données vectorielle (Pinecone, Milvus, Qdrant, etc.).
4. **Recherche et génération** : Lorsqu'un utilisateur saisit une question, celle-ci est également vectorisée, et la similarité cosinus avec les vecteurs de la base de données est calculée pour récupérer les morceaux les plus similaires. Les morceaux récupérés sont intégrés comme contexte dans le prompt du LLM pour générer une réponse.

Cette méthode est simple et puissante, et excelle particulièrement à trouver des faits spécifiques ou des informations contenues dans un document unique.

### Défis rencontrés et limites

Cependant, dans un environnement de production, le RAG basé sur une simple recherche vectorielle commence à montrer quelques limites fondamentales.

#### 1. La difficulté du "raisonnement multi-sauts" (multi-hop) pour intégrer de multiples informations

Imaginons que la question de l'utilisateur soit complexe, comme : "Quelle est la population de la ville où se trouve l'université dont le PDG de l'entreprise A est diplômé ?" Pour répondre à cette question, les étapes suivantes sont nécessaires :
- Découvrir que le PDG de l'entreprise A est "Taro Yamada".
- Découvrir que l'université dont "Taro Yamada" est diplômé est "l'Université de Tokyo".
- Découvrir que la ville où se trouve "l'Université de Tokyo" est "Tokyo".
- Trouver la population de "Tokyo".

La recherche vectorielle peut trouver un fragment de texte sémantiquement proche de la chaîne "PDG de l'entreprise A", mais il lui est extrêmement difficile de suivre en chaîne des faits dispersés dans plusieurs documents comme ci-dessus (raisonnement multi-sauts). L'embedding ne représente que la "proximité de sens" globale du texte et ne conserve pas les relations logiques spécifiques entre les entités.

#### 2. Le manque de compréhension globale (Global Understanding)

Face à des questions larges sur un grand ensemble de documents, comme "Quels sont les principaux thèmes de cet ensemble de données ?", une recherche vectorielle simple de type top-k peut omettre des informations nécessaires. Elle récupère des passages localement similaires, à partir desquels il peut être difficile de reconstituer la vue d'ensemble. Cela ne signifie pas que toute recherche vectorielle est incapable de répondre aux questions globales. Microsoft GraphRAG Global Search utilise une autre approche qui agrège des résumés de communautés ([documentation Global Search](https://microsoft.github.io/graphrag/query/global_search/)).

#### 3. Le dilemme de la taille des morceaux et la fragmentation du contexte

Lors du découpage du texte, il faut choisir la taille des morceaux et leurs frontières. Des morceaux trop petits peuvent séparer le contexte nécessaire ; des morceaux trop grands peuvent ajouter des informations non pertinentes et rendre les résultats moins précis. Le chevauchement, les structures hiérarchiques et le découpage selon des frontières sémantiques peuvent réduire ces effets. La méthode adaptée dépend des documents et des questions.

---

## 2. Qu'est-ce qu'un graphe de connaissances (Knowledge Graph) ?

### Concepts fondamentaux des graphes de connaissances

Un graphe de connaissances est une représentation sous forme de réseau (graphe) des entités du monde réel (personnes, lieux, organisations, concepts, etc.) et des relations entre elles.

Un graphe de connaissances est fondamentalement composé de "nœuds" (sommets) et d'"arêtes" (liens).
- **Nœud (Node)** : Représente une entité. (Ex : "Steve Jobs", "Apple")
- **Arête (Edge)** : Représente la relation entre les entités. (Ex : "a fondé", "est le PDG de")

Ces éléments sont généralement exprimés sous la forme d'un triplet **Sujet-Prédicat-Objet (Subject-Predicate-Object)**.
(Ex : `Steve Jobs (Sujet) -- a fondé (Prédicat) --> Apple (Objet)`)

```mermaid
graph LR
    A["Steve Jobs"] -- "a fondé" --> B["Apple"]
    B -- "siège social situé à" --> C["Cupertino"]
    A -- "était le PDG de" --> B
```

### Pourquoi le RAG a-t-il besoin de graphes de connaissances ?

Alors que la recherche vectorielle mesure la "distance dans un espace sémantique", le graphe de connaissances modélise une "relation claire entre un fait et un autre". L'intégration d'un graphe de connaissances au RAG offre les avantages suivants :

1. **Utiliser des relations explicites** : Les relations extraites dans le graphe peuvent être fournies comme contexte de recherche et faciliter le suivi des éléments probants. Toutefois, l'extraction ou le graphe peuvent contenir des erreurs ; ni la justesse des réponses ni la réduction des hallucinations ne sont garanties.
2. **Récupération en plusieurs étapes** : Si le graphe contient les entités et relations nécessaires, il est possible de récupérer des informations en parcourant plusieurs nœuds. La justesse du raisonnement final et de la réponse doit être vérifiée séparément.
3. **Résumer des informations globales** : Microsoft GraphRAG Global Search peut combiner des résumés hiérarchiques de communautés créés à partir du graphe pour répondre à des questions sur les tendances d'un ensemble documentaire ([étude sur Microsoft GraphRAG](https://www.microsoft.com/en-us/research/publication/from-local-to-global-a-graph-rag-approach-to-query-focused-summarization/)).

---

## 3. Architecture et flux de traitement de GraphRAG

GraphRAG (Graph Retrieval-Augmented Generation) désigne des approches qui créent un index de graphe à partir de texte non structuré et l'utilisent pour la recherche et la génération. L'implémentation de Microsoft sert ici d'exemple ; les méthodes d'extraction et de recherche varient selon les implémentations ([présentation de GraphRAG](https://microsoft.github.io/graphrag/index/overview/)).

### Phase 1 : Construction de l'index (Indexing Phase)

La création d'un index de graphe à partir de texte non structuré peut être une phase coûteuse en calcul. L'effort et le coût dépendent notamment du volume de données et de la configuration.

#### 1.1 Découpage du texte en morceaux (Text Chunking)
Comme dans le RAG traditionnel, la première étape consiste à diviser le document d'entrée en morceaux de texte (chunks) d'une taille appropriée.

#### 1.2 Extraction des entités et des relations (Entity & Relationship Extraction)
C'est ici que se trouve le cœur de GraphRAG. Un LLM est utilisé pour extraire des entités (nœuds) et des relations (arêtes) de chaque morceau.
On fournit au LLM un prompt tel que :
"Extrayez toutes les personnes, organisations, lieux et concepts du texte suivant, identifiez les relations entre eux, et affichez-les au format (Nœud Source, Relation, Nœud Cible, Description)."

Ce processus transforme des informations du texte en données structurées. L'extraction peut comporter des erreurs ou des omissions et sa qualité doit être vérifiée selon l'usage prévu.

#### 1.3 Construction du graphe et résolution des entités (Graph Construction & Entity Resolution)
Les triplets extraits peuvent être réunis dans un graphe. La résolution des entités est importante : des noms comme "Apple Inc.", "Apple" et "l'entreprise" peuvent désigner la même entité, mais une fusion automatique n'est pas toujours correcte et peut nécessiter une vérification.

#### 1.4 Détection de communautés et résumé (Community Detection & Summarization)
Des algorithmes comme Leiden ou Louvain peuvent être appliqués au graphe pour détecter des groupes de nœuds (communautés). Ces groupes peuvent faire ressortir des thèmes ou des sujets dans les données, mais dépendent du graphe et de la configuration.
Un LLM peut générer des résumés de communautés. Dans l'implémentation de Microsoft, une organisation hiérarchique permet de produire des résumés de granularité différente. Ces résumés sont générés par un modèle et peuvent contenir des erreurs.

```mermaid
graph TD
    A["Documents Bruts"] --> B["Découpage en morceaux"]
    B --> C["Extraction LLM (Entités, Relations, Déclarations)"]
    C --> D["Construction du Graphe de Connaissances"]
    D --> E["Détection de Communautés (Hiérarchique)"]
    E --> F["Résumé de Communauté via LLM"]
    F --> G["Index de Graphe Prêt"]
```

### Phase 2 : Recherche et génération (Query Phase)

C'est la phase de génération de la réponse à la question de l'utilisateur après la construction de l'index. L'implémentation de Microsoft propose différentes stratégies (recherche locale / recherche globale) selon la question ; d'autres implémentations de GraphRAG peuvent différer.

#### 2.1 Recherche Locale (Local Search)
Adaptée aux questions détaillées concernant une entité spécifique ou un fait. (Ex : "Quel était le rôle de M. △△ dans l'incident 〇〇 ?")

1. **Identification des entités** : L'implémentation peut identifier des entités importantes dans la question de l'utilisateur.
2. **Récupération des nœuds** : Les nœuds liés à ces entités sont recherchés dans l'index de graphe.
3. **Collecte du contexte** : Selon l'implémentation, les relations, les morceaux de texte associés et les résumés de communautés pertinents sont récupérés.
4. **Génération de la réponse** : Le contexte récupéré peut être transmis au LLM pour générer une réponse. Celle-ci doit être vérifiée à l'aide des sources.

#### 2.2 Recherche Globale (Global Search)
Adaptée aux questions d'ensemble, résumant et couvrant l'intégralité du jeu de données. (Ex : "Résumez les thèmes principaux et les conflits de ce jeu de données")

1. **Traiter les résumés de communautés** : Dans Microsoft GraphRAG Global Search, un LLM évalue la pertinence des résumés de communautés ; le traitement peut être effectué en parallèle.
2. **Générer des réponses intermédiaires** : Des réponses intermédiaires sont produites à partir des résumés pertinents.
3. **Fusionner les réponses** : Les réponses intermédiaires sont réunies en une réponse finale. Le processus ressemble à MapReduce, mais ne garantit ni l'exhaustivité ni l'exactitude.

---

## 4. Techniques avancées et défis dans l'implémentation de GraphRAG

Pour réussir le déploiement de GraphRAG dans un environnement de production, plusieurs obstacles techniques doivent être surmontés.

### Amélioration de la précision de l'extraction et optimisation des coûts

L'extraction assistée par LLM durant l'indexation peut consommer beaucoup de tokens et entraîner des coûts d'API, selon le volume de données et la configuration.
- **Choisir un modèle** : Des modèles plus petits ou spécialisés peuvent réduire les coûts ou la durée d'exécution. Le choix et la qualité doivent être évalués selon les tâches, les langues et les conditions d'exploitation ; aucun modèle n'est toujours optimal.
- **Définir un schéma** : Des types d'entités et de relations prédéfinis peuvent uniformiser le format des résultats. Un schéma ne garantit pas à lui seul une extraction correcte.

### Approche Hybride (Vecteur + Graphe)

La recherche vectorielle et la recherche dans un graphe peuvent être combinées. L'intérêt d'une **recherche hybride** dépend du type de question, des données, du coût et des exigences de latence.

1. Pour la question de l'utilisateur, récupérer les morceaux pertinents via la recherche vectorielle traditionnelle.
2. Simultanément, récupérer les sous-structures de graphe pertinentes via la recherche locale de GraphRAG.
3. Intégrer les deux contextes et les présenter au LLM.

La recherche vectorielle peut trouver des textes sémantiquement pertinents ; la recherche dans un graphe peut parcourir les entités et relations représentées dans l'index. Leur combinaison peut compléter la recherche, mais la qualité dépend de l'index et de la configuration des deux méthodes.

### Choix de la base de données orientée graphe (Property Graph)

La base de données utilisée pour stocker et interroger un graphe de connaissances doit être choisie selon le modèle de données, le langage de requête, l'échelle, l'intégration de la recherche vectorielle et les exigences d'exploitation. Les options comprennent Neo4j, NebulaGraph, ArangoDB ou des configurations PostgreSQL avec Apache AGE ou pgvector. Il convient de vérifier les fonctionnalités et les versions compatibles avant l'adoption.

---

## 5. Conclusion et perspectives d'avenir

Le RAG traditionnel basé sur la recherche vectorielle peut rencontrer des difficultés pour rechercher dans plusieurs documents ou résumer un jeu de données entier. GraphRAG utilise des index de graphe ou des résumés de communautés et peut aider pour ce type de questions ; il ne garantit ni l'exactitude des réponses ni la réduction des hallucinations.

Les défis comprennent notamment le coût de l'indexation, la qualité de l'extraction des entités et la maintenance continue. L'intérêt de GraphRAG et sa diffusion dépendent du cas d'usage et des exigences d'exploitation ; il ne deviendra pas nécessairement l'architecture standard de tous les systèmes RAG.

D'une simple "recherche de texte" à une "exploration du réseau de connaissances". On attend beaucoup du nouveau potentiel du RAG que GraphRAG est en train d'ouvrir.

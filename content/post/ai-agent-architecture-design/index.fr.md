---
title: "Au cœur de la conception d'architectures d'agents IA : Des prompts aux systèmes multi-agents autonomes"
description: "Le guide complet pour créer des systèmes d'IA de nouvelle génération : évolution des agents IA, modèle ReAct, Plan-and-Solve, mécanismes de mémoire, réflexion et systèmes multi-agents"
date: 2026-09-25T23:13:32+09:00
slug: ai-agent-architecture-design
categories: ["technology", "software-development"]
tags: ["tech", "ai", "agent", "architecture", "design"]
image: eyecatch.jpg
---

# Au cœur de la conception d'architectures d'agents IA : Des prompts aux systèmes multi-agents autonomes

Les agents fondés sur les LLM constituent un domaine actif de recherche et de développement logiciel. Certains systèmes combinent outils, état, planification et évaluation, mais le degré d’autonomie dépend de la tâche et des permissions ; une validation humaine peut être prévue.

Cet article présente des motifs représentatifs de conception d’agents. Ce sont des options, pas une architecture adaptée à toutes les tâches.

## 1. Du prompt aux systèmes d’agents

Les premières applications des LLM utilisaient souvent des prompts zero-shot ou few-shot pour générer un texte à partir d’une seule entrée. Une configuration de base, sans outils ni état, ne poursuit pas seule un travail en plusieurs étapes.

*   **Oubli du contexte et absence de raisonnement à long terme** : Comme tout se terminait en une seule entrée/sortie, il était difficile de maintenir un raisonnement cohérent basé sur les étapes précédentes dans des tâches complexes à plusieurs étapes.
* **Vérification factuelle limitée** : Sans comparaison avec des informations externes, un modèle peut produire avec assurance un contenu erroné. La recherche, les outils, les validateurs et la vérification humaine réduisent ce risque sans éliminer toutes les erreurs.
*   **Absence de capacité d'action** : Ils n'avaient aucun moyen d'interagir activement avec le monde numérique (API, systèmes de fichiers, bases de données).

Le concept d'"agent" a émergé pour résoudre ces problèmes. Un agent traite le LLM non pas comme un simple "générateur de texte", mais comme le "cerveau du système (moteur de raisonnement)".

### Composants fondamentaux de l'architecture d'un agent

Un agent IA autonome typique est composé des éléments principaux suivants :

1.  **Profil / Persona** : Définit le rôle, l'objectif et les contraintes de l'agent.
2.  **Module de planification (Planning)** : Décompose la tâche en sous-tâches et formule les étapes d'exécution.
3.  **Système de mémoire** : Gère la mémoire à court terme (dans la fenêtre de contexte) et la mémoire à long terme (bases de données externes) pour accumuler de l'expérience.
4.  **Outils / Actions (Tools / Actions)** : Interfaces permettant d'agir sur l'environnement, telles que les appels d'API, l'exécution de code ou les recherches sur le Web.
5.  **Module de réflexion (Reflection)** : Un mécanisme d'auto-introspection qui évalue les résultats de l'exécution et modifie le plan si nécessaire.

La manière de coordonner ces composants est ce qui démontre le savoir-faire dans la conception de l'architecture.

## 2. Intégration du raisonnement et de l'action : Bases et pratique du modèle ReAct

L'un des paradigmes les plus importants formant la base des agents IA est le modèle "ReAct (Reasoning and Acting)". Proposée par des chercheurs de l'Université de Princeton et de Google Research, cette méthode permet aux agents de résoudre des tâches complexes en alternant "réflexion (Thought)" et "action (Action)".

### Mécanisme de fonctionnement de ReAct

La boucle ReAct se déroule généralement selon le cycle suivant :

1.  **Thought (Pensée)** : Le LLM analyse la situation actuelle et déduit ce qu'il faut faire ensuite en langage naturel.
2.  **Action** : En se basant sur le raisonnement, il sélectionne un outil disponible (ex : recherche Web, calculatrice, API) et l'exécute en spécifiant les arguments.
3.  **Observation** : Il reçoit le résultat de l'exécution de l'outil de la part du système.

```mermaid
graph TD
    A["Task Input"] --> B["Thought: Analyze situation"]
    B --> C["Action: Select Tool & Execute"]
    C --> D["Observation: Get Tool Result"]
    D --> E{"Is Task Complete?"}
    E -- "No" --> B
    E -- "Yes" --> F["Final Answer"]
```

### Avantages et limites de ReAct

**Avantages :**
*   **Examen de la trajectoire** : enregistrer Thought, Action et Observation facilite l’inspection d’une exécution, sans garantir que Thought explique fidèlement le raisonnement interne ni une transparence complète.
*   **Adaptabilité à l'environnement** : Comme la pensée suivante est basée sur le résultat de l'action (Observation), il peut réagir de manière flexible aux erreurs inattendues ou aux changements dynamiques de l'environnement.

**Limites :**
*   **Augmentation de la consommation de jetons** : À chaque itération de la boucle, l'historique passé (Thought, Action, Observation) doit être inclus dans le contexte, ce qui consomme rapidement la fenêtre de contexte.
*   **Boucle myope** : En se concentrant trop sur l'Action immédiate, il y a un risque de perdre de vue l'objectif global et de tomber dans une "boucle infinie" en répétant la même Action.

Pour résoudre cette "boucle myope", l'approche "Plan-and-Solve" expliquée dans la section suivante a été introduite.

## 3. Avoir une vision globale : L'approche Plan-and-Solve

ReAct choisit l’étape suivante à partir des résultats des actions, tandis que Plan-and-Solve planifie d’abord les sous-tâches. Cela peut aider pour des tâches dépendantes en plusieurs étapes, mais la planification a un coût et doit parfois être révisée.

### Processus de Plan-and-Solve

Cette architecture sépare largement le système en un "Planificateur (Planner)" et un "Exécuteur (Executor)".

1.  **Planning (Phase de planification)** :
    *   Le planificateur reçoit la requête de l'utilisateur et la décompose en plusieurs sous-tâches, indépendantes ou dépendantes.
    *   L'ordre d'exécution des tâches est parfois déterminé sous la forme d'un graphe orienté acyclique (DAG).
2.  **Solving/Executing (Phase d'exécution)** :
    *   L'exécuteur traite chaque sous-tâche de manière séquentielle (ou en parallèle).
    *   Il est courant que l'exécuteur lui-même fonctionne ici comme un petit agent ReAct.

```mermaid
graph TD
    A["User Request"] --> B["Planner Agent"]
    B --> C["Subtask 1"]
    B --> D["Subtask 2"]
    B --> E["Subtask 3"]
    C --> F["Executor Agent"]
    D --> F
    E --> F
    F --> G["Synthesizer Agent"]
    G --> H["Final Output"]
```

### L'importance de la modification dynamique du plan (Replanning)

Dans les tâches réelles, les choses se déroulent rarement comme prévu initialement. Par exemple, à la suite d'une recherche Web dans la sous-tâche 1, le traitement prévu dans la sous-tâche 2 peut ne plus être nécessaire, ou une approche complètement nouvelle peut être requise.

Par conséquent, les architectures Plan-and-Solve avancées intègrent **un mécanisme pour évaluer les résultats à la fin de chaque sous-tâche et modifier dynamiquement le plan restant (Replanning)**. Cela permet de garder l'objectif global en vue tout en maintenant une flexibilité d'action.

## 4. Transformer le passé en force : Intégration de la mémoire à court et long terme

La mémoire d’un agent sert à conserver des informations de conversation ou de tâche pour un usage ultérieur. Des informations pertinentes peuvent aider, mais des données périmées ou une récupération erronée peuvent nuire aux décisions ; il faut définir ce qui est enregistré, mis à jour, supprimé et attribué à une source.

Distinguer l’état de la conversation des informations conservées entre les conversations est un modèle possible. Les types et modes de stockage dépendent de l’application.

### Mémoire à court terme (Short-term Memory)

La mémoire à court terme correspond aux informations conservées **dans la fenêtre de contexte du LLM**. Cela inclut l'historique de conversation actuel, l'historique des boucles ReAct récentes et le contexte de la tâche en cours.

*   **Défi** : Les limites de la fenêtre de contexte varient selon le modèle. Les historiques longs et de nombreux résultats d’outils influent sur les limites d’entrée et le coût.
*   **Solution** : Des stratégies de gestion du contexte sont nécessaires, telles que conserver des résumés des anciennes informations (Summary Buffer Memory) ou supprimer les historiques de moindre importance.

### Mémoire à long terme (Long-term Memory) et bases de données vectorielles

La mémoire à long terme conserve des informations entre les conversations. La recherche vectorielle est une méthode pour retrouver des informations sémantiquement proches ; le stockage structuré, la recherche plein texte et le stockage clé-valeur sont d’autres options, combinables.

1.  **Sauvegarde de la mémoire** : Lorsqu'un agent termine une tâche, les connaissances acquises, les extraits de code réussis ou les préférences de l'utilisateur sont extraits sous forme de texte, convertis en vecteurs de haute dimension à l'aide d'un modèle de plongement (Embedding Model) et stockés dans la base de données vectorielle.
2.  **Recherche de mémoire (RAG : Retrieval-Augmented Generation)** : Lors de la prise en charge d'une nouvelle tâche, la situation actuelle ou la requête est vectorisée et une recherche de similarité est effectuée dans la base de données vectorielle.
3.  **Utilisation de la mémoire** : Les mémoires passées très pertinentes récupérées sont présentées au LLM comme contexte, ce qui encourage un raisonnement plus précis.

### Conception d'un routeur de mémoire

Dans les systèmes avancés, un "module de routeur de mémoire" est implémenté pour déterminer quelles informations doivent être enregistrées en tant que mémoire et quand elles doivent être recherchées. Il existe des architectures où l'agent appelle explicitement un "outil de recherche de connaissances", mais aussi d'autres où le système injecte implicitement des informations pertinentes dans le prompt.

## 5. Le chemin vers l'auto-évolution : Mécanismes de Reflection (Auto-réflexion et correction)

Il est difficile de réussir un prompt du premier coup, et les agents peuvent également échouer dans leurs actions initiales. Les agents véritablement autonomes sont dotés d'une capacité d'apprendre de leurs erreurs et de modifier leur approche, c'est-à-dire d'un mécanisme de "Reflection (Réflexion)".

### Modèles de base de la Reflection

La Reflection est réalisée en construisant une boucle "Action" -> "Évaluation" -> "Amélioration".

1.  **Acteur (Actor)** : Génère la solution initiale ou le code.
2.  **Évaluateur (Evaluator)** : Évalue la sortie de l'Acteur. Cela inclut des vérifications logiques via un autre prompt LLM, des vérifications de syntaxe par un compilateur, ou l'exécution de tests unitaires.
3.  **Critique** : Les problèmes et les points à améliorer découverts par l'Évaluateur sont renvoyés sous forme de "critique" en langage naturel.
4.  **Raffinement (Refinement)** : L'Acteur reçoit les instructions d'origine et la Critique, et génère une nouvelle solution améliorée.

```mermaid
graph TD
    A["Task"] --> B["Actor Agent"]
    B --> C["Output"]
    C --> D["Evaluator"]
    D --> E{"Passes Criteria?"}
    E -- "Yes" --> F["Final Result"]
    E -- "No" --> G["Critique / Error Log"]
    G --> B
```

### Self-Refine et Reflexion

Parmi les méthodes représentatives, on peut citer les deux suivantes :

*   **Self-Refine** : Un seul LLM joue à la fois le rôle de l'Acteur et de l'Évaluateur, effectuant une "auto-critique" sur sa propre sortie et itérant des améliorations.
*   **Reflexion** : Une architecture avancée où l'agent reçoit des commentaires de l'environnement (ex : score d'un jeu, message d'erreur d'une API), verbalise la leçon apprise sur "pourquoi cela a échoué" (Mémoire Épisodique - Episodic Memory) et l'applique à la tentative suivante.

La réflexion a amélioré les résultats sur certaines tâches et certains benchmarks, mais ne garantit pas généralement moins d’hallucinations ni un taux de réussite supérieur. Les critiques peuvent aussi être erronées : il faut les vérifier et limiter les tentatives et la durée.

## 6. La prochaine frontière : Configuration et pratique des systèmes multi-agents

Pour les tâches complexes, confier toutes les responsabilités à un seul agent peut être difficile. Répartir les rôles entre plusieurs agents est une option, mais augmente les coûts de coordination, de communication et de vérification ; ce n’est pas toujours meilleur qu’un agent unique ou un flux classique.

### Coopération par la division des rôles

Dans un système multi-agents, les rôles sont divisés, un peu comme dans une équipe de développement logiciel.

*   **Product Manager Agent** : Responsable de la définition des exigences et de la décomposition des tâches.
*   **Researcher Agent** : Responsable de la recherche et du résumé des informations nécessaires.
*   **Coder Agent** : Responsable de l'implémentation réelle du code.
*   **QA/Reviewer Agent** : Responsable du contrôle qualité du code et des tests.

Ainsi, chaque agent peut se concentrer sur son domaine d'expertise (prompts système et outils), ce qui améliore la qualité globale.

### Frameworks représentatifs : LangGraph et Microsoft Agent Framework

Les frameworks pour construire des systèmes multi-agents évoluent également rapidement.

**1. LangGraph (Écosystème LangChain)**
LangGraph est un moteur d’orchestration qui définit les flux par un état partagé, des nœuds et des arêtes, et combine étapes déterministes et étapes pilotées par un modèle. Il convient aux besoins de contrôle explicite de l’état et du flux ; le framework ne garantit pas à lui seul une qualité de production.

**2. Microsoft Agent Framework (successeur d’AutoGen)**
Microsoft Agent Framework est un SDK pour agents et flux de travail qui reprend l’expérience d’AutoGen et de Semantic Kernel. Le projet AutoGen est archivé et n’est plus maintenu. Les utilisateurs existants devraient consulter le guide de migration ; les nouveaux projets devraient vérifier la documentation et le support actuels.

### Topologies des architectures multi-agents

Choisissez une topologie selon les dépendances, l’impact des échecs, les communications, le coût et les points de validation humaine, puis comparez-la à un agent unique ou à un flux classique sur un petit jeu d’évaluation.

1.  **Séquentiel (Sequential)** : De type pipeline où les tâches sont transmises dans l'ordre A -> B -> C.
2.  **Hiérarchique (Hierarchical)** : Un agent manager supervise plusieurs agents workers, agrégeant les instructions et les résultats.
3.  **Débat (Debate/Group Chat)** : Plusieurs agents experts échangent librement des opinions pour parvenir à un consensus.

Le choix de la topologie optimale en fonction de la nature de la tâche ciblée est la clé de la conception de l'architecture.

## 7. Conclusion : Perspectives d'avenir pour les agents IA autonomes

La conception d’agents utilise des motifs pour les outils, la planification, l’état, l’évaluation et la collaboration. Ce ne sont ni des étapes inévitables ni des solutions universelles : choisissez-les et évaluez-les selon la tâche.

Pour l'avenir, on s'attend à ce que les domaines suivants se développent davantage :

*   **Agents multimodaux** : La démocratisation d'agents capables de comprendre non seulement le texte, mais aussi la vision et l'audio, et de manipuler directement les interfaces graphiques (ex : agents d'utilisation d'ordinateurs).
*   **Agents Edge AI** : Le développement d'agents légers qui peuvent effectuer des raisonnements et des actions localement sur l'appareil sans dépendre du cloud.
*   **Collaboration avec les humains (Human-in-the-Loop)** : Le perfectionnement de systèmes hybrides où l'agent n'est pas complètement autonome, mais demande de l'aide aux humains de manière transparente dans des prises de décisions importantes ou des situations incertaines.

La conception de l'architecture des agents IA va au-delà de la simple programmation ; c'est un défi extrêmement intellectuel et passionnant de "comment implémenter un modèle cognitif en tant que système". Nous espérons que les modèles et principes expliqués dans cet article vous aideront à construire vos systèmes de nouvelle génération.

## 8. Références

* [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
* [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)
* [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)
* [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
* [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
* [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
* [AutoGen archive and Microsoft Agent Framework migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen)

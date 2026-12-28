---
title: "Les 'compétences d'ingénieur spécifiques aux humains' requises à l'ère de la programmation par l'IA"
slug: "human-engineer-skills-ai-era"
date: "2026-09-12T12:00:00+09:00"
image: "img/eyecatch.jpg"
math: true
mermaid: true
categories: ["career", "ai", "software-engineering"]
tags: ["IA Générative", "DDD", "Architecture", "Avenir du travail"]
---

# Les "compétences d'ingénieur spécifiques aux humains" requises à l'ère de la programmation par l'IA

Ces dernières années, avec l'évolution fulgurante de l'IA générative (Generative AI) et des [grands modèles de langage](/fr/p/large-language-models-llm-transformer-prompt-engineering/) ([LLM](https://kenji.blog/fr/p/large-language-models-llm-transformer-prompt-engineering/)), le paysage de l'ingénierie logicielle a radicalement changé. GitHub Copilot et divers assistants de codage IA sont désormais utilisés au quotidien, et le phénomène selon lequel "l'IA génère instantanément du code si on lui donne des instructions en langage naturel" n'est plus de la science-fiction, mais la réalité d'aujourd'hui.

À une telle époque, il est naturel pour de nombreux ingénieurs de s'inquiéter que "leur travail soit volé par l'IA". Il est vrai que le "simple travail de codage (Typing Code)", comme la création de code boilerplate pour des applications CRUD typiques, l'implémentation d'algorithmes simples, ou l'appel d'API de bibliothèques bien connues, se transforme rapidement en commodité.

Cependant, l'essence de l'ingénierie logicielle n'est pas de "taper du code". Elle consiste à résoudre des problèmes métier grâce à la technologie et à construire des systèmes évolutifs et maintenables. Dans cet article, nous explorerons de manière extrêmement détaillée et technique les "compétences d'ingénieur spécifiques aux humains" dont la valeur augmente précisément à l'ère où l'IA écrit du code, du point de vue des limites techniques des LLM, de la conception pilotée par le domaine (DDD), de l'architecture système et du débogage de [systèmes distribués](/fr/p/cap-theorem-distributed-systems-tradeoff/).

---

## 1. Comprendre les limites structurelles des grands modèles de langage (LLM)

Pour évaluer correctement les capacités de l'IA et déterminer dans quels domaines les humains devraient apporter de la valeur, il faut d'abord comprendre les limites structurelles de l'IA (en particulier des LLM) d'un point de vue mathématique et architectural.

### 1.1 Limites de complexité de calcul et de contexte dans l'architecture [Transformer](https://kenji.blog/fr/p/large-language-models-llm-transformer-prompt-engineering/)

La plupart des LLM actuels sont basés sur l'architecture "Transformer" annoncée par Google en 2017. Le cœur du Transformer réside dans le "mécanisme d'auto-attention (Self-Attention Mechanism)". Ce mécanisme calcule dans quelle mesure chaque jeton (token) d'une séquence d'entrée est lié à tous les autres jetons.

La formule de calcul de cette attention est exprimée comme suit :

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

Ici, $Q$ (Query), $K$ (Key), $V$ (Value) sont des transformations linéaires de la séquence d'entrée, et $d_k$ est la dimension des clés.
Dans l’auto-attention dense standard, la multiplication $QK^T$ demande un nombre d’opérations de l’ordre de $O(N^2 \cdot d)$. La matérialisation de la matrice complète des scores d’attention $N \times N$ peut demander une mémoire de l’ordre de $O(N^2)$. L’usage mémoire dépend de l’implémentation ; certains algorithmes évitent de stocker cette matrice entière.

$$ \text{Complexity} = O(N^2 \cdot d) $$

[FlashAttention](https://arxiv.org/abs/2205.14135) réduit les transferts entre niveaux de mémoire du GPU grâce au tiling, tandis que le calcul de l’attention dense reste quadratique en longueur de séquence. Sparse Attention peut réduire le calcul en limitant les interactions. [Mamba](https://arxiv.org/abs/2312.00752) est une architecture distincte à espace d’état sélectif, dont le coût évolue linéairement avec la longueur de séquence dans l’implémentation étudiée dans l’article ; la comparaison dépend de la tâche et des ressources.

Certains tests de recherche d’information et de réponse aux questions dans de longs contextes montrent que les performances de certains modèles dépendent de la position de l’information : elles peuvent être meilleures lorsque l’information se trouve au début ou à la fin, et diminuer lorsqu’elle est au milieu ([étude Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)). Cela ne signifie pas que tous les modèles ignorent le milieu pour toutes les tâches.

### 1.2 Caractéristiques des modèles génératifs probabilistes et "Hallucinations"

Les grands modèles de langage autorégressifs estiment une distribution de probabilité sur le prochain jeton à partir du contexte précédent. La méthode de décodage détermine si le jeton le plus probable est choisi ou si un jeton est échantillonné ; le jeton le plus probable n’est donc pas toujours celui qui est produit.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Les modèles apprennent des motifs et des représentations à partir des données d’entraînement, mais cela ne garantit ni la véracité de chaque réponse ni son ancrage dans des informations fiables et à jour. Ils peuvent générer du texte ou du code plausible mais faux, phénomène souvent appelé hallucination. Ses causes ne se limitent pas à la cooccurrence des mots : les données, le contexte, le décodage et l’évaluation peuvent aussi intervenir.
Il peut s’agir d’appeler une fonction de bibliothèque inexistante ou d’utiliser des types incompatibles. Ces sorties doivent être vérifiées avec la documentation et des tests ; elles ne découlent pas inévitablement d’un mécanisme unique de génération.

### 1.3 Absence d'ancrage dans le monde réel (Grounding)

L’IA n’a pas automatiquement accès aux contraintes physiques ni aux informations propres à l’activité et à l’environnement. Par exemple, l’effet de la latence des paiements sur les conversions ou celui d’un traitement nocturne par lots d’une base de données ancienne sur les transactions ne peut pas être évalué de façon fiable sans mesures fiables et contexte opérationnel.

Compte tenu de ces limites techniques et structurelles, il est clair que l'IA est un outil extrêmement excellent pour "générer rapidement du code pour un périmètre restreint et clairement défini (fonctions, classes, modules)", mais que "concevoir un système entier à partir d'exigences ambiguës et l'aligner sur les contraintes du monde réel" est un domaine que seuls les humains peuvent accomplir.

---

## 2. Compétence humaine n°1 : Extraction du "vrai problème" à partir d'exigences ambiguës

Le plus grand défi dans le développement de logiciels n'est pas d'écrire le code lui-même.
Frederick Brooks, l'auteur du classique de l'ingénierie logicielle "Le Mythe du mois-homme", déclare :

> "The hardest single part of building a software system is deciding precisely what to build."
> (La partie la plus difficile dans la construction d'un système logiciel est de décider précisément quoi construire.)

Les parties prenantes non techniques (direction, département des ventes, clients) sont la plupart du temps incapables de verbaliser ce qu'elles veulent vraiment. Des demandes extrêmement ambiguës et contradictoires telles que "je veux que vous créiez un système utilisant l'IA pour augmenter les ventes" ou "je veux un écran où tout est automatisé en appuyant sur un seul bouton" fusent quotidiennement.

Même si vous entrez un prompt à l'IA lui demandant d' "écrire le code d'un système qui augmente les ventes", aucun système utilisable n'en ressortira. Ce qui est attendu d'un ingénieur, c'est le processus suivant :

1. **Exploration approfondie du domaine** : Extraire par le dialogue le "vrai problème métier" qui se cache derrière les mots des parties prenantes.
2. **Définition du périmètre des exigences** : Peser la faisabilité technique et le coût (ROI), et décider de "ce qu'il ne faut pas faire".
3. **Formalisation des spécifications** : Convertir les exigences ambiguës en contraintes logiques claires (prompts ou diagrammes d'architecture) que l'IA peut comprendre.

La communication avec les parties prenantes et la compréhension de leur contexte restent importantes. Les outils d’IA peuvent résumer des informations et proposer des questions, mais les besoins doivent être validés et les décisions prises avec les personnes responsables.

## 3. Compétence humaine n°2 : Conception pilotée par le domaine (DDD) et Modélisation

La conception pilotée par le domaine (DDD) est une approche de modélisation logicielle utile lorsque les règles métier ou les frontières entre équipes sont complexes. Des frontières claires peuvent organiser les besoins confiés aux outils d’IA, sans garantir que le code sera correct.

### 3.1 Élaboration d'un langage omniprésent (Ubiquitous Language)

Des différences de sens entre les parties prenantes peuvent produire des besoins contradictoires, qu’ils soient traités par une personne ou un outil d’IA. Par exemple, « utilisateur » peut désigner un prospect pour le marketing et un compte sous contrat pour le support.

En DDD, le langage ubiquitaire est défini en collaboration dans chaque contexte délimité. Un vocabulaire unique pour tout le système n’est pas toujours adapté lorsque les termes métier varient selon le contexte. Les termes sont documentés et employés de façon cohérente dans les modèles, le code et les consignes données aux outils d’IA.

### 3.2 Conception des contextes bornés (Bounded Context)

Représenter un grand système dans un seul modèle peut devenir difficile lorsque les règles métier diffèrent. DDD sépare les modèles en contextes délimités aux frontières explicites. Par exemple, « Produit » peut avoir des attributs et comportements différents dans le catalogue et dans la gestion des stocks.

Des frontières et des besoins clairs donnent à un outil d’IA un contexte plus restreint et pertinent, mais ne garantissent pas à eux seuls la correction du code généré. Les tests, la revue de conception et la validation des besoins métier restent nécessaires.

```mermaid
flowchart TD
    A["Exigences métier / Demandes des parties prenantes"] --> B["Conception pilotée par le domaine (Rôle humain)"]
    B --> C["Définition des contextes bornés"]
    B --> D["Élaboration du langage omniprésent"]
    C --> E["Saisie de prompt à l'IA / Génération de code"]
    D --> E
    E --> F["Revue de code / Validation de l'architecture"]
    F --> G["Déploiement du système et surveillance de l'exploitation"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

Limiter une tâche confiée à l’IA à un contexte délimité et à des besoins clairs peut être utile dans certains cas. Cette approche doit convenir au système et à l’équipe, et les résultats doivent être vérifiés ; ce n’est pas une règle universelle de développement logiciel.

---

La conception de systèmes distribués exige d’examiner les interactions entre pannes partielles, partitions, nouvelles tentatives et cohérence des données. Les outils d’IA peuvent aider à l’analyse et à l’implémentation, mais leurs résultats doivent être vérifiés au regard des exigences du système.

### 4.1 Théorème CAP et décisions de compromis

Le théorème CAP ne signifie pas qu’un système peut toujours choisir deux propriétés quelconques parmi trois. Dans la formalisation de Gilbert et Lynch, lors d’une partition réseau, un service ne peut pas garantir à la fois la cohérence linéarisable et la disponibilité. Ici, la disponibilité signifie que chaque requête adressée à un nœud non défaillant reçoit une réponse. La tolérance au partitionnement décrit le fonctionnement lorsque la communication entre groupes de nœuds est retardée ou perdue.

- **Consistency (cohérence)** : les lectures et écritures équivalent à une exécution séquentielle valide unique (linéarisabilité)
- **Availability (disponibilité)** : les requêtes adressées aux nœuds non défaillants reçoivent une réponse pendant la partition
- **Partition Tolerance (tolérance au partitionnement)** : le système a un comportement défini malgré une communication coupée, retardée ou perdue entre les nœuds

L’IA peut aider à comparer les options et à faire ressortir les risques, mais le choix des risques acceptables nécessite des critères métier explicites et une personne responsable. Les outils doivent appuyer cette décision, sans remplacer la revue ni la responsabilité.

### 4.2 Communication asynchrone et cohérence à terme ([Eventual Consistency](https://kenji.blog/fr/p/cap-theorem-distributed-systems-tradeoff/))

Les systèmes distribués peuvent utiliser des échanges synchrones de requête-réponse comme REST ou des événements asynchrones via une file de messages. La croissance d’un système n’impose pas à elle seule le passage à l’asynchrone ; le choix dépend de la latence, du comportement en cas de panne, des nouvelles tentatives, de l’ordre et du coût d’exploitation.
Les systèmes asynchrones peuvent nécessiter la gestion de la cohérence éventuelle entre services. Des modèles comme Saga et CQRS peuvent répondre à certains problèmes, mais ajoutent de la complexité ; il est préférable de les adopter lorsqu’un besoin clair le justifie.

```mermaid
flowchart LR
    Client["Client"] --> API["Passerelle API"]
    API --> Order["Service de commande (Contexte)"]
    Order -. Événement asynchrone (Kafka) .-> Inventory["Service d'inventaire"]
    Order -. Événement asynchrone (Kafka) .-> Payment["Service de paiement"]
    
    Inventory --> DB1["BD d'inventaire"]
    Payment --> DB2["BD de paiement"]
    Order --> DB3["BD de commande"]
```

Il s’agit d’un exemple simplifié de découpage événementiel. Les garanties de livraison, le traitement des doublons, l’ordre, la cohérence entre les écritures en base de données et la publication des événements, ainsi que les actions compensatoires doivent être conçus séparément.

---

## 5. Compétence humaine n°4 : Débogage de systèmes complexes et dépannage

Quand le volume de code généré par l’IA augmente, il peut devenir plus difficile de comprendre et de relire chaque changement, selon les processus de développement et la complexité du système. L’analyse et la résolution des incidents font partie du travail d’ingénierie : les ingénieurs contribuent à cerner les causes, évaluer l’impact et choisir une réponse.

### 5.1 Conception de l'observabilité (Observability)

Dans un environnement de microservices, une requête peut traverser plusieurs services ; des journaux isolés ne suffisent donc pas toujours à expliquer les délais ou les pannes. Les identifiants de corrélation et les traces distribuées aident à relier les événements entre services.
Les journaux, métriques et traces sont souvent présentés comme trois signaux courants d’observabilité, sans constituer une liste exhaustive. OpenTelemetry aide à générer, collecter et exporter la télémétrie ; d’autres outils assurent le stockage et la visualisation. L’instrumentation doit répondre aux besoins opérationnels tout en tenant compte de la confidentialité et du coût.

### 5.2 Bugs dépendants de l'environnement et ingénierie du chaos (Chaos Engineering)

L’analyse statique seule peut ne pas révéler ces problèmes à l’exécution ; la télémétrie opérationnelle et les tests reproductibles ou de charge sont également importants.

L’ingénierie du chaos définit des indicateurs mesurables du fonctionnement normal, introduit des perturbations contrôlées comme des pannes ou de la latence, puis compare le comportement observé à une hypothèse pour révéler les faiblesses. Les expériences doivent être surveillées et leur rayon d’impact limité ([principes](https://principlesofchaos.org/)).

Avec des outils adaptés et des autorisations limitées, un agent d’IA peut aider à analyser la télémétrie ou à effectuer des diagnostics restreints. L’accès à la production doit respecter le moindre privilège, être approuvé par une personne et être auditable.
Les connaissances de bas niveau et l’analyse guidée par des hypothèses peuvent être utiles pour certains incidents, mais l’expertise nécessaire dépend du système et du type de panne.

---

## 6. Fonction de valeur et allocation de temps de l'ingénieur à l'ère de l'IA

La valeur d’un ingénieur et la répartition de son temps à l’ère de l’IA ne peuvent pas être décrites par une formule universelle ni par des pourcentages fixes. Elles varient selon le rôle, les tâches, les outils et les pratiques de l’organisation. L’essentiel est d’associer connaissance du domaine, clarification des besoins, conception, implémentation et vérification, tout en assumant la responsabilité des résultats auxquels les outils d’IA contribuent.

Si les tâches de programmation répétitives prennent moins de temps, davantage de temps peut être consacré aux besoins, à la conception, aux revues de code, aux contrôles de sécurité et à l’exploitation. Il n’existe toutefois pas de proportions standard ; chaque organisation et chaque projet doit mesurer sa propre répartition.

## 7. Conclusion : Ne pas refuser l'évolution, mais surfer sur la vague

L’effet du code généré par l’IA varie selon le rôle, les outils et les pratiques de travail. Ces outils peuvent accélérer certaines tâches d’implémentation, mais ils ne suppriment pas le besoin de comprendre les problèmes, de clarifier les besoins, de concevoir les systèmes, de vérifier le code et d’exploiter les systèmes en sécurité. Il faut utiliser l’IA comme une aide et mesurer son impact dans chaque équipe et projet, plutôt que de supposer un gain de productivité fixe.

La connaissance du domaine, la conception, les tests, la revue et l’exploitation restent des compétences pratiques. Évoluer professionnellement consiste à les associer aux nouveaux outils, à vérifier leurs résultats et à en assumer la responsabilité.


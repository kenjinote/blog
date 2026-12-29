---
title: 'Analyse approfondie de ChatGPT dots (OpenAI dots) : La révolution des agents IA autonomes permanents'
description: 'Décryptage exhaustif d''OpenAI dots dévoilé lors du DevDay 2026. Modèle GPT-6 Astra, PC virtuels dédiés, navigateurs headless en sandbox, Proactive Research, intégration Slack/Teams et gouvernance d''entreprise.'
date: "2026-10-05T22:00:00+09:00"
image: "eyecatch.jpg"
categories: ["technology", "artificial-intelligence"]
tags: ["OpenAI", "ChatGPT", "ChatGPT dots", "AI Agent", "GPT-6", "Always-on Agent", "DevDay 2026", "Autonomous Agents"]
slug: "chatgpt-dots-openai-always-on-agents"
---

## Introduction : De l’IA conversationnelle au collègue numérique autonome

Le 29 septembre 2026, lors de l’OpenAI DevDay à San Francisco, OpenAI a présenté **ChatGPT dots (OpenAI dots)**. Depuis l’arrivée de ChatGPT, fin 2022, l’IA générative reposait surtout sur le dialogue : l’utilisateur formule une demande et le modèle répond. Cette approche a amélioré la productivité, mais elle maintient la personne devant l’écran ; fermer le navigateur interrompt le travail.

Selon l’article japonais, dots entend dépasser cette limite grâce à des agents autonomes disposant de leurs propres ordinateurs virtuels et navigateurs dans le cloud. Ils pourraient poursuivre des objectifs professionnels, effectuer des recherches et utiliser des outils 24 h/24, même lorsque l’utilisateur dort, voyage ou participe à une réunion. La présente révision porte sur la fidélité de la traduction ; elle ne vérifie pas indépendamment l’existence ni les caractéristiques du produit.

---

## 1. Rupture de paradigme : du chat à l’agent toujours actif

### 1.1 Trois limites structurelles de l’IA conversationnelle

L’article distingue trois limites des systèmes de chat classiques. **La passivité** : sans sollicitation humaine, le modèle reste inactif. **La perte de contexte entre les sessions** : les hypothèses et l’historique d’un projet peuvent disparaître à la fin d’une session ou être résumés lorsque la fenêtre de contexte est saturée. **La dépendance au temps humain** : une recherche longue exige que quelqu’un vérifie les résultats et formule de nouvelles instructions.

Pour illustrer cette contrainte, le texte évoque l’analyse des communiqués et rapports financiers de plus de 100 concurrents. Avec dots, l’interaction passerait des micro-prompts à la **délégation d’objectifs (Goal Delegation)** : la personne définit une mission, des limites et un circuit d’escalade ; l’agent planifie les étapes.

```mermaid
flowchart LR
  subgraph Chat["IA conversationnelle traditionnelle"]
    U1["Personne"] -->|"Prompt"| LLM["LLM"]
    LLM -->|"Réponse"| U1
    U1 -.->|"Présence requise"| LLM
  end
  subgraph Agent["Agent toujours actif"]
    U2["Personne"] -->|"Déléguer un objectif"| D["ChatGPT dot"]
    subgraph Cloud["Environnement dédié, 24/7"]
      D --> B["Navigateur headless"]
      D --> C["Ordinateur cloud"]
      D --> A["API d’applications"]
    end
    D -->|"Demande d’approbation / alerte"| U2
  end
```

### 1.2 Du chatbot au collègue personnel : l’architecture de délégation

L’article présente dots comme un **collègue personnel (Personal Coworker)** plutôt que comme un simple logiciel. Lorsqu’on délègue une tâche à une équipe, on précise le résultat attendu, les contraintes et les conditions d’escalade. De même, l’utilisateur pourrait demander à l’agent de suivre les mouvements d’un concurrent au cours du trimestre et d’en rendre compte chaque lundi, ou d’examiner régulièrement les tickets ouverts d’un dépôt et de préparer un brouillon de Pull Request. L’agent décomposerait l’objectif en sous-tâches, en planifierait l’ordre et les exécuterait.

### 1.3 Le fonctionnement continu comme parallèle historique

Le texte rapproche les agents actifs en permanence des machines hydrauliques et à vapeur de la première révolution industrielle. La transformation n’a pas seulement remplacé la force musculaire ; elle a aussi rendu possible un fonctionnement continu. Dans le travail intellectuel, les algorithmes pourraient parcourir, organiser et analyser l’information pendant l’absence des personnes. Il s’agit d’une analogie et d’une thèse prospective de l’article.

---

## 2. Les bases de ChatGPT dots et le changement de perspective

### 2.1 Que sont les dots ? Relier les points d’information

Le nom **dots** renvoie aux nombreux points isolés du travail quotidien : messages Slack non lus, tickets Jira, spécifications Notion, Pull Requests GitHub, feuilles Google et actualités du Web. L’agent personnel relierait ces informations et tâches pour produire une vue cohérente. Contrairement aux GPT personnalisés, qui seraient surtout des modèles de dialogue assortis d’instructions et de connaissances, chaque dot disposerait de ressources de calcul, d’un système de fichiers et d’une identité persistante.

### 2.2 Différences fondamentales avec ChatGPT Plus

| Critère | ChatGPT Plus / GPTs traditionnels | ChatGPT dots, selon l’article |
| :--- | :--- | :--- |
| Fonctionnement | Dialogue par session | Exécution autonome continue en arrière-plan |
| Unité de tâche | Prompt | Objectif ou mission |
| Environnement | Conteneur temporaire partagé | PC virtuel et navigateur indépendants pour chaque dot |
| Communication externe | API à la demande | Interrogations périodiques et événements webhook |
| Interface | Web et application ChatGPT | ChatGPT, Slack et Microsoft Teams |
| Mémoire | Historique limité par le contexte | Mémoire épisodique persistante et graphe de connaissances |
| Intervention humaine | À chaque étape | Surtout pour les exceptions et décisions importantes |

### 2.3 DevDay 2026 et l’écosystème d’agents décrit

L’article situe dots au sommet d’un écosystème OpenAI et cite quatre technologies associées : **GPT-6.1 Sol**, modèle rapide et peu coûteux pour les sous-tâches ; **ChatGPT Space**, espace où des personnes et plusieurs agents éditeraient ensemble documents, code et tableaux de projet ; **Agents API**, plateforme destinée à intégrer la commande d’ordinateur et des flux autonomes dans des systèmes externes ; et **Decisions API**, API légère de décision et de routage qui traiterait, selon la source, des milliers d’événements par seconde. Ce sont des affirmations du texte japonais, non vérifiées ici.

---

## 3. Architecture technique et composants

```mermaid
flowchart TD
  UI["ChatGPT / Slack / Teams"] <--> R["Decisions API et routeur"]
  R <--> S["Machine à états et scheduler"]
  S <--> G["Custom Rules"]
  G <--> A["GPT-6 Astra"]
  A <--> W["GPT-6.1 Sol"]
  A <--> M["Mémoire et index vectoriel"]
  A <--> VM["Cloud Computer"]
  VM <--> B["Navigateur"]
  VM <--> F["Système de fichiers"]
  VM <--> X["Intégrations et sécurité"]
```

### 3.1 GPT-6 Astra : planification à long terme et autocorrection

La source présente **GPT-6 Astra** comme modèle central et lui attribue trois capacités : maintenir un plan de dizaines ou centaines d’étapes sans perdre l’objectif initial ; analyser les erreurs — pages qui ne chargent pas, échecs d’API ou formats inattendus — puis essayer d’autres solutions ; et reconnaître visuellement les interfaces. En plus du DOM, le modèle interpréterait des captures d’écran rendues pour localiser des boutons et comprendre les fenêtres surgissantes. Ces capacités sont rapportées comme des affirmations de l’article.

### 3.2 Cloud Computer dédié et navigateur headless : un bac à sable indépendant

Chaque dot fonctionnerait dans un environnement Linux isolé, avec système de fichiers persistant, Python, Node.js, shell Bash et Chromium headless. Il pourrait y télécharger et transformer des données, exécuter des scripts, produire des PDF ou analyser des CSV. L’article mentionne aussi la conservation chiffrée des cookies et sessions de connexion pour travailler entre services SaaS nécessitant une authentification.

### 3.3 Le mécanisme de Proactive Research

**Proactive Research** désigne l’exploration continue sans attendre une nouvelle consigne. L’agent surveillerait périodiquement des flux RSS, des points d’accès API et des sites Web, tout en réagissant aux alertes Slack et aux webhooks. Decisions API filtrerait les écarts pertinents au sein de grands volumes de données afin de limiter le bruit, la consommation de contexte et les fausses alertes. La source mentionne plus de 4 000 intégrations d’applications.

### 3.4 Synchronisation entre Slack, Teams et ChatGPT

L’agent ne serait pas limité à l’interface ChatGPT : il pourrait être présent comme application ou bot dans Slack et Microsoft Teams, avec le même contexte et la même mémoire à long terme sur les différents canaux. L’article décrit un parcours où l’on donne une consigne dans Slack, consulte l’avancement sur l’application mobile et examine sur ordinateur le fichier produit.

---

## 4. Prix, offres et obstacles à l’adoption

### 4.1 Comparaison des offres selon la source japonaise

| Offre | Prix cité | Accès aux dots cité | Caractéristiques citées |
| :--- | :--- | :--- | :--- |
| Free | Gratuit | Non | Aucun dot |
| ChatGPT Plus | 20 $ par mois | Non | Chat et GPTs traditionnels |
| ChatGPT Pro | 100 à 500 $ par mois | Oui | Un dot inclus et Proactive Research |
| Business Premium | Prix contractuel | Oui | Dots d’équipe et console d’administration |
| Enterprise | Contrat personnalisé | Bêta | Instances dédiées, ZDR, SLA et journaux d’audit |

La source affirme aussi que les comptes Pro personnels n’auraient pas accès au lancement dans l’EEE, au Royaume-Uni et en Suisse. Ce tableau traduit le texte japonais ; il ne décrit pas des tarifs vérifiés et à jour.

### 4.2 Pourquoi l’article exclut l’offre Plus à 20 $ par mois

L’explication avancée est économique : des machines virtuelles dédiées doivent réserver en permanence mémoire, processeur et stockage ; la recherche autonome et les actions répétées dans le navigateur consommeraient en outre beaucoup de jetons. L’article estime qu’un abonnement fixe à 20 $ ne couvrirait pas ces coûts et que l’accès serait donc limité à Pro et aux offres professionnelles. Il s’agit de l’explication du texte source, non d’une analyse indépendante des coûts.

### 4.3 Promotion de lancement et éventuelle facturation à l’usage

Le texte mentionne un premier dot inclus pour certains clients Pro et Business Premium, une période de grâce de **30 jours** durant laquelle la consommation en arrière-plan ne compterait pas dans la limite habituelle, et d’éventuels frais ultérieurs pour plusieurs dots fonctionnant en parallèle. Les modèles envisagés seraient une facturation des jetons et du temps de calcul ou l’achat de places supplémentaires.

### 4.4 Restrictions dans l’EEE, au Royaume-Uni et en Suisse

L’article attribue le report d’accès pour les comptes Pro personnels à des questions de conformité au **EU AI Act** et au **RGPD**, notamment au traitement transfrontalier et au consentement lié à la collecte et au profilage. Il oppose cette situation à une bêta d’entreprise dotée de journaux d’audit. Cette explication juridique appartient à la source et doit être vérifiée séparément ; elle ne constitue ni un avis ni une validation juridique.

---

## 5. Cinq cas d’usage en entreprise

```mermaid
sequenceDiagram
  actor H as Personne
  participant D as dot
  participant J as Jira/Linear
  participant G as GitHub
  participant S as Slack
  H->>D: Déléguer le suivi du sprint
  loop Vérification continue
    D->>J: Vérifier tickets et échéances
    D->>G: Vérifier PR et échecs CI
  end
  D->>S: Signaler le blocage avec son contexte
  D-->>H: Fournir synthèse et actions proposées
```

### Cas d’usage 1 : Gestion de projet et suivi autonome

L’exemple demande à l’agent de surveiller Linear, GitHub et `#dev-sprint` dans Slack. Il doit détecter les tâches non commencées à moins de 48 heures de la fin du sprint, les PR dont l’intégration continue échoue à répétition et les tickets bloqués, puis envoyer à 09 h chaque jour une synthèse priorisée. La source cite le suivi de l’API GraphQL de Linear, les webhooks GitHub et les dépendances de revue dans Slack. Dans le rapport illustratif, la PR **#342** est bloquée depuis **18 heures** par une erreur mémoire et empêche le démarrage de la tâche **#104**. L’agent prépare une modification de `jest.config.js` sur la branche `fix/ci-memory-leak` et attend l’autorisation humaine avant la fusion.

### Cas d’usage 2 : Veille concurrentielle, marché et relations investisseurs

L’agent suivrait cinq concurrents mondiaux, leurs sites officiels, les brevets, les déclarations à la SEC (10-K/10-Q) et les médias technologiques internationaux. Il résumerait les nouvelles fonctionnalités, changements de dirigeants, révisions de prix ou dépôts de brevets liés à l’IA, puis en analyserait les effets sur l’activité. L’exemple propose de comparer les différences du DOM, d’écarter les changements cosmétiques et de confronter les annonces importantes à la feuille de route de l’entreprise.

### Cas d’usage 3 : Ingénierie logicielle, triage et brouillons de PR

Pour le dépôt `backend-core`, l’agent surveillerait les erreurs Sentry et les nouvelles issues GitHub. En cas d’erreur de gravité **High**, il analyserait la trace de pile, créerait un cas minimal de reproduction et un test en Python ou TypeScript, proposerait un correctif et préparerait une Pull Request. Toute publication externe nécessiterait une approbation humaine.

### Cas d’usage 4 : Voyages professionnels et logistique complexe

Pour une conférence à Las Vegas, l’agent vérifierait l’agenda et la politique de frais, suivrait les tarifs aériens et les disponibilités hôtelières, puis proposerait deux itinéraires. Il tiendrait compte des correspondances et du décalage horaire, pourrait créer une entrée provisoire dans le calendrier et demanderait une autorisation avant toute réservation ou paiement.

### Cas d’usage 5 : Voix du client et assistance

L’agent regrouperait les tickets Zendesk, les avis App Store et Google Play ainsi que les mentions du produit sur X. Il classerait les signalements de bugs, les demandes d’évolution et les questions d’utilisation, regrouperait les messages similaires et alerterait en cas de problème récurrent ou de forte baisse du sentiment. Une matrice de priorité des demandes d’amélioration serait produite chaque vendredi.

---

## 6. Human-in-the-Loop, sécurité et gouvernance

L’article présente les actions autonomes indésirables et les atteintes à la sécurité comme des préoccupations majeures des CIO et CISO.

```mermaid
flowchart TD
  T["Détection d’un événement"] --> R["Évaluation du risque"] --> C{{"Custom Rules"}}
  C -->|"Risque faible"| A["Allow"]
  C -->|"Approbation requise"| H["Requires Approval"]
  C -->|"Interdit"| B["Block et journal d’audit"]
  A --> X["Exécution en sandbox"]
  H --> U{{"Décision humaine"}}
  U -->|"Approuver"| X
  U -->|"Refuser / modifier"| P["Arrêter et replanifier"]
```

### 6.1 Trois niveaux d’autorisation avec Custom Rules

**Allow** couvrirait la lecture de pages, la recherche dans les documents internes, l’exécution de code de test dans l’environnement dédié et la rédaction de brouillons sans effet externe. **Requires Approval** s’appliquerait aux courriels externes, messages dans les canaux publics Slack, envois vers les branches principales GitHub, changements d’infrastructure et paiements. **Block** interdirait notamment l’affichage en clair de mots de passe ou clés API, l’envoi de données à des domaines non autorisés et la suppression de répertoires protégés. La source affirme que ces protections résisteraient à l’injection de prompt ; cette garantie n’a pas été vérifiée.

### 6.2 Défense contre les vulnérabilités avec Codex Security Cloud

L’article affirme que **Codex Security Cloud** examinerait le code et les correctifs générés pour détecter les injections SQL, XSS et dépendances non sûres, puis que l’agent pourrait remanier les problèmes avant de présenter sa proposition. Cette description est traduite comme une affirmation de la source, et non comme une fonctionnalité confirmée.

### 6.3 Confidentialité d’entreprise : Private Intelligence et ZDR

La source affirme que **Zero Data Retention (ZDR)** empêcherait contractuellement et techniquement, à 100 %, la réutilisation pour l’entraînement des documents internes, journaux de communication et données personnelles traités par dots. Elle évoque également **Private Inference** au sein d’un environnement **TEE (Trusted Execution Environment)** comme évolution future possible. Les conditions contractuelles et la disponibilité technique doivent être vérifiées séparément.

---

## 7. Comparaison avec les autres plateformes d’agents

### 7.1 Comparaison de quatre plateformes

| Critère | OpenAI dots selon la source | Anthropic Computer Use | Google Project Astra / Gemini | Microsoft Copilot Actions |
| :--- | :--- | :--- | :--- | :--- |
| Approche | Collègue personnel actif dans le cloud | Contrôle graphique du système local | Multimodalité mobile et spatiale | Automatisation avec Microsoft 365 et Windows |
| Environnement | PC Linux et navigateur dédiés | Ordinateur de l’utilisateur, par ex. Docker | Infrastructure Google Cloud | Cloud Microsoft 365 |
| Disponibilité continue | 24/365 selon l’article | Tant que l’ordinateur fonctionne | Exécution en arrière-plan | Règles et tâches périodiques avec IA |
| Interface | ChatGPT, Slack, Teams | API et poste développeur | Smartphone et lunettes connectées | Teams, Outlook, Word, Excel |
| Écosystème | Plus de 4 000 intégrations | Scripts personnalisés | Google Workspace | Microsoft Graph et Power Platform |
| Sécurité | Custom Rules et Private Intelligence | Sandbox de l’appareil | Gouvernance Workspace | Microsoft Purview pour entreprise |
| Public visé | Métiers du savoir, ingénieurs, chefs de projet | Développement et QA | Grand public et travailleurs de terrain | Grandes entreprises |

### 7.2 Différences attribuées à dots par l’article

Le texte met en avant deux différences. D’abord, l’indépendance vis-à-vis de l’ordinateur personnel : un agent dans une machine virtuelle cloud pourrait continuer à travailler même lorsque l’utilisateur ferme son appareil, contrairement à un agent qui contrôle l’interface locale. Ensuite, l’intégration dans Slack et Teams placerait l’agent dans les canaux de travail habituels, au lieu de l’enfermer dans une application distincte. Cette comparaison reflète la source et n’est pas une étude indépendante du marché.

---

## 8. Conclusion : des organisations où humains et agents collaborent

### 8.1 D’un agent par personne à une équipe personnelle

L’article prévoit que chaque professionnel pourrait coordonner plusieurs agents spécialisés dans la recherche, le développement et le suivi de projet, et diriger une équipe de travail équivalente à **cinq ou dix personnes**. Le rôle humain évoluerait de la collecte de données et du code routinier vers la définition des objectifs, l’évaluation des résultats et la responsabilité stratégique et éthique. Il s’agit d’une projection de l’article.

### 8.2 L’orchestration des agents comme compétence clé

La source appelle **Agent Orchestration** la capacité de transformer des objectifs métier vagues en sous-objectifs réalisables, de décider quelles tâches peuvent être autonomes et où une approbation est nécessaire, puis d’évaluer les résultats avant de décider. Dans un monde où les logiciels traitent continuellement de l’information, la question reste de savoir quelles responsabilités et décisions exigent le jugement humain.

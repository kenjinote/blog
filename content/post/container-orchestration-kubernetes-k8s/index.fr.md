---
title: "Le champion de l'orchestration de conteneurs : l'architecture de Kubernetes (K8s)"
description: "Pourquoi Docker seul n'était-il pas suffisant ? Nous expliquons en profondeur la philosophie de conception de Kubernetes, issue de Google Borg, la structure du Control Plane et du Worker Node, ainsi que l'importance des Pods."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## Introduction : Pourquoi les « conteneurs » seuls ne suffisent-ils pas ?

Les conteneurs regroupent une application et ses dépendances dans une image, ce qui peut faciliter la reproduction de l’environnement d’exécution. Ils ne suppriment pas les différences telles que le noyau de l’hôte ou les services externes et ne garantissent pas un comportement identique en développement et en production.

Cependant, à mesure que les systèmes se développent et que l'architecture des microservices est adoptée, il devient nécessaire d'exploiter et de gérer des centaines, voire des milliers de conteneurs. C'est là que l'on se heurte aux défis de gestion de cluster suivants :

- **Ordonnancement (Scheduling)** : Sur quel hôte (serveur) chaque conteneur doit-il être placé ? Comment appréhender la disponibilité des ressources (CPU, mémoire) ?
- **Auto-réparation (Self-healing)** : Lorsqu'un conteneur ou un hôte tombe en panne, le conteneur peut-il être redémarré automatiquement sur un autre hôte ?
- **Mise à l'échelle (Scaling)** : Est-il possible d'augmenter ou de diminuer instantanément le nombre de conteneurs en fonction des fluctuations du trafic ?
- **Découverte de services (Service Discovery) et répartition de charge (Load Balancing)** : Comment répartir correctement le trafic sur un groupe de conteneurs dont les adresses IP changent dynamiquement ?
- **Gestion des secrets et des configurations** : Comment transmettre de manière sécurisée et flexible des informations sensibles comme des mots de passe ou des clés API, ainsi que des fichiers de configuration spécifiques à chaque environnement, aux conteneurs ?

Avec Docker seul (ou docker-compose sur un hôte unique), il est difficile de répondre à ces exigences avancées réparties sur plusieurs hôtes. C'est alors qu'est apparu le concept d'« orchestration de conteneurs », dont **Kubernetes (K8s)** est devenu le standard de facto.

---

## Les origines de Kubernetes : Le système interne de Google, « Borg »

Kubernetes a été influencé par l’expérience acquise avec Borg, le gestionnaire de clusters interne de Google, puis publié comme projet open source en 2014. Ce n’est ni Borg rendu public ni une simple réimplémentation. Le chiffre souvent repris de « milliards de conteneurs par semaine » est omis, car son périmètre et sa méthode de comptage ne sont pas clairs.

L’expérience d’exploitation de Borg et d’Omega fait partie du contexte de Kubernetes. Dans Kubernetes, les utilisateurs déclarent l’état souhaité au moyen d’objets API, et les contrôleurs rapprochent continuellement l’état observé de cet objectif.

### La philosophie de conception de l'API déclarative (Desired State)

La gestion d'infrastructure traditionnelle (comme les scripts shell) adoptait une approche **impérative (Imperative)** : « Fais A, puis fais B, et enfin C ». En revanche, Kubernetes adopte une approche **déclarative (Declarative)**.

L'administrateur définit « l'état final souhaité (Desired State = l'état désiré) » sous la forme d'un fichier manifeste au format YAML, et le soumet à Kubernetes. Par exemple, il suffit de déclarer : « Je veux que 3 conteneurs de ce serveur Web soient toujours en cours d'exécution ».

En interne, Kubernetes surveille en permanence l'état actuel (Current State) et, s'il diffère de l'état souhaité (Desired State), il prend des mesures de manière autonome pour faire coïncider les deux. C'est ce qu'on appelle la « boucle de réconciliation ». Si un conteneur s'arrête en raison d'une panne de nœud, Kubernetes décide automatiquement : « Actuellement, il y en a 2, mais l'état souhaité est de 3. Donc, j'en démarre un nouveau ».

---

## Vue d'ensemble de l'architecture de Kubernetes

Kubernetes se compose principalement de deux parties : le **Control Plane (Plan de contrôle)** et le **Worker Node (Nœud de travail)**.

```mermaid
graph TD
    subgraph Control_Plane ["Control Plane"]
        API["kube-apiserver"]
        ETCD["etcd (API data store)"]
        SCHED["kube-scheduler"]
        CM["kube-controller-manager"]
        API -- "Read/Write API data" --> ETCD
        API -- "Watch" --> SCHED
        API -- "Watch" --> CM
    end

    subgraph Worker_Node_1 ["Worker Node 1"]
        KLET1["kubelet"]
        CRI1["CRI runtime"]
        PROXY1["kube-proxy or network equivalent"]
        POD1["Pod"]
        API -- "Pod spec / status" --> KLET1
        KLET1 -- "CRI" --> CRI1
        CRI1 --> POD1
        API -- "Service / EndpointSlice state" --> PROXY1
    end

    subgraph Worker_Node_2 ["Worker Node 2"]
        KLET2["kubelet"]
        CRI2["CRI runtime"]
        PROXY2["kube-proxy or network equivalent"]
        POD2["Pod"]
        API -- "Pod spec / status" --> KLET2
        KLET2 -- "CRI" --> CRI2
        CRI2 --> POD2
        API -- "Service / EndpointSlice state" --> PROXY2
    end
```

### Control Plane : Le cerveau du cluster

Le Control Plane regroupe les composants qui exposent et stockent l’état de l’API du cluster et coordonnent les charges de travail par des boucles de contrôle. Un cluster d’apprentissage ou de petite taille peut avoir un seul nœud de Control Plane ; une configuration à haute disponibilité peut répartir ces composants sur plusieurs nœuds.

#### 1. kube-apiserver
Ce composant expose l’API Kubernetes. kubectl et les composants du cluster utilisent des requêtes API pour lire et modifier les objets. L’API Server authentifie, autorise et valide les requêtes, puis enregistre les données API dans etcd.

#### 2. etcd
Un magasin clé-valeur cohérent et hautement disponible pour les données persistantes de l’API Kubernetes. Par défaut, les données des Secrets ne sont pas chiffrées dans etcd : activez le chiffrement au repos, appliquez le principe du moindre privilège avec RBAC et protégez les sauvegardes etcd.

#### 3. kube-scheduler
kube-scheduler surveille les Pods auxquels aucun nœud n’a encore été attribué. Il filtre les nœuds selon les ressources demandées et les contraintes de placement, évalue les candidats admissibles et en choisit un. Il ne garantit pas un nœud mathématiquement « optimal ».

#### 4. kube-controller-manager
kube-controller-manager exécute plusieurs contrôleurs, notamment Node Controller, ReplicaSet Controller et EndpointSlice Controller, qui maintient à jour les données de points de terminaison des Services et des Pods. Les contrôleurs passent par l’API Server pour rapprocher l’état observé de l’état souhaité.

### Worker Node : L'environnement d'exécution des charges de travail

Le Worker Node est le serveur où s'exécutent réellement les conteneurs (Pods) de l'application.

#### 1. kubelet
Agent présent sur chaque nœud, il rapproche la spécification des Pods des conteneurs réellement en cours d’exécution. Il utilise CRI pour communiquer avec le moteur d’exécution et signale l’état du nœud et des Pods à l’API Server. Il exécute aussi les probes : l’échec d’une probe liveness peut redémarrer un conteneur ; l’échec d’une probe readiness le retire du trafic du Service.

#### 2. kube-proxy
kube-proxy gère sur chaque nœud des règles qui dirigent le trafic destiné aux IP virtuelles des Services vers les points de terminaison appropriés ; il peut utiliser iptables ou nftables. Il n’est pas obligatoire dans tous les clusters : une solution réseau équivalente peut le remplacer. Le mode IPVS a été déclaré obsolète dans Kubernetes 1.35.

#### 3. Container Runtime
Le kubelet communique via la Container Runtime Interface (CRI) avec un moteur d’exécution comme containerd ou CRI-O pour lancer les conteneurs des Pods. Le dockershim intégré à Kubernetes a été supprimé en v1.24. Pour utiliser Docker Engine comme moteur d’exécution, l’adaptateur compatible CRI cri-dockerd est une option.

---

## L'unité minimale de Kubernetes : L'importance du « Pod »

Dans Kubernetes, on ne déploie jamais directement des conteneurs. À la place, on utilise le concept de **Pod**. Le Pod est la plus petite unité de déploiement dans Kubernetes.

Pourquoi avoir introduit le concept de Pod au lieu de manipuler directement les conteneurs ?
La réponse est : « pour exécuter plusieurs processus fortement couplés dans le même environnement ».

Un Pod peut contenir un ou plusieurs conteneurs. Les conteneurs au sein d'un même Pod partagent les éléments suivants :
- **Espace de noms réseau (Network Namespace)** : Même adresse IP et espace de ports (ils peuvent communiquer entre eux via localhost).
- **Volumes de stockage (Storage Volumes)** : les conteneurs d’un Pod peuvent partager des données si un volume est défini dans la spécification du Pod et monté dans chaque conteneur concerné. Les volumes ne sont pas montés automatiquement dans tous les conteneurs.

### Le modèle Sidecar (Sidecar Pattern)

Le plus grand avantage apporté par le concept de Pod est la réalisation de modèles de conception de conteneurs tels que le **modèle Sidecar**.
Sans avoir à modifier le conteneur principal de l'application, il est possible d'ajouter dans le même Pod un « conteneur sidecar » qui joue un rôle d'assistance (transfert de logs, chiffrement et proxy du trafic, synchronisation des données, etc.).

En mode sidecar d’un service mesh, un proxy tel qu’Envoy peut être ajouté aux Pods pour gérer le trafic ou fournir le TLS mutuel sans modifier le code applicatif. Les sidecars ne sont pas indispensables à tous les service meshes ; des architectures sans sidecar existent aussi.

---

## Documentation officielle

- [Architecture de Kubernetes](https://kubernetes.io/docs/concepts/architecture/)
- [Contrôleurs](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Moteurs d’exécution de conteneurs](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Bonnes pratiques pour les Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services et proxys](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg et Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Conclusion : L'abstraction de l'infrastructure et l'écosystème


Kubernetes est une plateforme de gestion déclarative des charges de travail conteneurisées. Son API commune peut faciliter le passage d’un environnement à un autre, mais elle n’efface pas les différences de stockage, de réseau, d’identité ou d’exploitation. La portabilité dépend aussi des fonctions propres aux fournisseurs et de la conception du système.
Des outils comme Helm, Argo CD ou Flux et Prometheus constituent un vaste écosystème. Kubernetes entraîne aussi des coûts d’apprentissage et d’exploitation : il faut donc vérifier qu’il correspond à l’échelle et aux besoins de la charge.

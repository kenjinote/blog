---
title: "L'évolution du CI/CD : de Jenkins à GitHub Actions et la trajectoire vers GitOps"
description: "La technologie qui fait de la livraison de logiciels une 'tâche ennuyeuse'. Démêler l'histoire et les pratiques, de la peur des déploiements manuels à GitOps."
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## Introduction : La « peur » et le labeur du déploiement

Autrefois, le déploiement de logiciels était synonyme de « peur ». Les ingénieurs se réunissaient la nuit ou les jours fériés pour manipuler manuellement les clients FTP et uploader les fichiers sur les serveurs. De longs fichiers Excel appelés « manuels de procédures » contenaient d'innombrables cases à cocher, et une seule erreur suffisait pour que le système devienne silencieux, ce qui impliquait de travailler toute la nuit (marche de la mort) pour effectuer un rollback.

Ces déploiements manuels étaient l'exemple parfait du « Toil » (le labeur : travail répétitif sans productivité). Le toil mine la motivation des ingénieurs et vole le temps consacré à l'innovation. Dans cet article, nous explorerons la trajectoire épique de l'évolution du CI/CD (Intégration Continue / Livraison Continue), de l'âge sombre des déploiements manuels à l'ère moderne de GitOps, et comment il a fondamentalement transformé le monde du développement logiciel.

## Chapitre 1 : Extreme Programming (XP) et la naissance de l'Intégration Continue

L'intégration continue (Continuous Integration, CI) consiste à intégrer fréquemment les changements et à les valider à chaque fois par des builds et des tests. L'Extreme Programming (XP), promu par Kent Beck et d'autres à la fin des années 1990, est un exemple marquant qui a contribué à faire connaître et à formaliser cette pratique pour les équipes. L'histoire de la CI ne se résume pas à XP.

À l'époque, la méthode appelée « Big Bang Integration » dominait. Chaque développeur écrivait du code de manière indépendante pendant des semaines, voire des mois, puis essayait d'intégrer l'ensemble du code à la toute fin. Cependant, ce moment déclenchait presque systématiquement une « tempête de conflits de fusion ». Beaucoup de temps était perdu simplement pour identifier la modification responsable de la panne du système.

XP a tenté de résoudre ce problème en « intégrant fréquemment ». Les développeurs fusionnaient leur code dans la branche principale plusieurs fois par jour, et des tests automatisés étaient exécutés à chaque fois. La philosophie était la suivante : « S'il est cassé, repérez-le et réparez-le immédiatement. » Cependant, pour mettre cela en pratique, il était essentiel d'automatiser les builds et les tests, et de disposer d'un système que tout le monde pouvait exécuter facilement.

## Chapitre 2 : La démocratisation de l'automatisation par Hudson (Jenkins)

Au milieu des années 2000, « Hudson », devenu ensuite « Jenkins », a été largement adopté comme outil d'automatisation de la CI.

Développé par Kohsuke Kawaguchi, Hudson a gagné une popularité explosive en tant que serveur CI open-source basé sur Java. Ce qui rendait Jenkins révolutionnaire, c'était son puissant écosystème de plugins. Il permettait une intégration transparente avec toutes sortes d'outils, qu'il s'agisse de systèmes de contrôle de version (Subversion ou Git), d'outils de construction (Ant, Maven, Gradle), de frameworks de tests, ou encore d'outils de notification (emails, Slack, etc.).

```mermaid
graph TD
    A["Développeur"] -- "Committer le code" --> B["Dépôt Git"]
    B -- "Webhook" --> C["Serveur Jenkins"]
    C -- "Exécution du build" --> D["Compilation"]
    D -- "Succès" --> E["Tests automatisés"]
    E -- "Succès" --> F["Préparation au déploiement"]
    E -- "Échec" --> G["Notification d'erreur"]
```

Jenkins a relié de nombreux outils grâce à ses plugins et a facilité l'adoption des builds et des tests automatisés par les équipes. Le partage des résultats de build a également aidé à repérer et corriger les échecs plus tôt.

Cependant, Jenkins avait aussi ses défis. Il nécessitait des opérations de maintenance du serveur et était susceptible de tomber dans « l'enfer des plugins », où les dépendances entre les plugins devenaient trop complexes. De plus, la configuration se faisait souvent via l'interface graphique (GUI), ce qui n'était pas adéquat du point de vue de l'Infrastructure as Code (l'infrastructure en tant que code).

## Chapitre 3 : La convergence avec la technologie des conteneurs (Docker)

En 2013, l'émergence de Docker a radicalement changé le paradigme du développement logiciel. La vieille excuse « Ça marche sur ma machine » est devenue obsolète grâce à la technologie des conteneurs.

L'association du CI/CD et des conteneurs peut faciliter l'harmonisation des environnements et améliorer la reproductibilité des livraisons. Le fait de regrouper une application, ses bibliothèques et ses runtimes dans une image ne supprime pas toutes les différences de noyau hôte, de matériel, de configuration ou de services externes. Les conteneurs seuls ne peuvent pas éliminer toutes les différences entre développement, test et production.

Les équipes qui utilisent des conteneurs peuvent créer des images comme artefacts de CI en plus des fichiers exécutables. Elles peuvent enregistrer ces images dans un registre et utiliser un processus de CD pour les distribuer et les déployer dans différents environnements. Les artefacts et les procédures varient selon les projets.

## Chapitre 4 : GitHub Actions et les runners CI/CD gérés

Les services CI/CD dans le cloud, comme Travis CI et CircleCI, se sont développés comme options pour réduire la gestion des serveurs Jenkins, puis GitHub a lancé GitHub Actions. Le choix dépend de la plateforme de développement existante, des exigences, des coûts et du mode d'exploitation de l'équipe.

GitHub Actions permet de définir des workflows déclenchés par les événements d'un dépôt GitHub. Ils sont généralement enregistrés sous forme de fichiers YAML dans `.github/workflows`. Les tâches peuvent s'exécuter sur des runners hébergés par GitHub ou autogérés ; les autorisations, l'accès réseau et la gestion de l'environnement dépendent de la configuration.

Les runners hébergés par GitHub réduisent le besoin pour les équipes de maintenir leurs propres hôtes de runner. Avec des runners autogérés, elles restent responsables des hôtes et de leur sécurité. Les Actions réutilisables peuvent être assemblées en pipelines, mais il faut aussi évaluer les autorisations et la fiabilité des Actions tierces.

```mermaid
graph LR
    A["Pull Request"] -- "Déclencheur" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["Vérification du statut"]
    C -- "Réussite" --> D["Autoriser la fusion"]
    D -- "Fusion" --> E["Build de l'image de production"]
```

## Chapitre 5 : GitOps — Gestion de l'état avec une approche pull

GitOps est une pratique d'exploitation qui déclare l'état souhaité des systèmes gérés, le récupère depuis une source versionnée au moyen d'agents et le réconcilie en continu avec l'état réel. OpenGitOps décrit ses principes comme déclaratifs, versionnés et immuables, automatiquement récupérés et continuellement réconciliés. Un dépôt Git peut être la source de l'état souhaité des ressources gérées ; cela ne signifie pas que chaque information ou secret du système doit se trouver dans un seul dépôt Git.

Les déploiements sans agent GitOps peuvent appliquer des changements à l'environnement cible depuis un pipeline CI/CD. Ce pipeline peut détenir des identifiants d'accès à cet environnement ; ses autorisations doivent donc être gérées. Quel que soit le modèle, des changements manuels en production peuvent créer un écart (drift) entre la configuration déclarée et l'état réel.

Des outils comme Argo CD et Flux peuvent mettre en œuvre une architecture pull dans laquelle des agents récupèrent et réconcilient l'état souhaité.

1. **Définition déclarative** : Déclarez l'état souhaité des infrastructures et applications gérées au moyen de manifestes Kubernetes, de charts Helm ou d'une configuration similaire.
2. **Récupération automatique** : Un agent GitOps récupère l'état souhaité depuis une source comme un dépôt Git. La fréquence de consultation et le mode de notification dépendent de la configuration de l'outil.
3. **Réconciliation continue** : Si l'état déclaré diffère de l'état réel, l'agent détecte l'écart et tente une synchronisation vers l'état souhaité selon la politique configurée. La synchronisation peut échouer ou nécessiter des approbations ou une configuration supplémentaires.

```mermaid
graph TD
    A["Code d'application dans Git"] -- "Pipeline CI" --> B["Registre de conteneurs"]
    B -- "Mise à jour de l'image" --> C["Dépôt Git des manifestes"]
    D["Développeur"] -- "Commit des changements de configuration" --> C
    C -- "Surveillance (Pull)" --> E["ArgoCD (dans le cluster Kubernetes)"]
    E -- "Application de l'état" --> F["Environnement de production"]
    E -- "Auto-réparation" --> F
```

Avec GitOps, les équipes peuvent réviser et enregistrer les changements de l'état souhaité dans Git, puis les déployer par réconciliation des agents. Pour annuler un changement, elles peuvent restaurer dans Git une configuration souhaitée antérieure et relancer la synchronisation. L'application n'est pas forcément immédiate ; les erreurs de synchronisation ou des changements de base de données peuvent aussi rendre une simple réversion Git insuffisante pour rétablir le système en toute sécurité.

## Conclusion : Pour rendre les livraisons « ennuyeuses »

Les pratiques matures de CI/CD et de GitOps visent à rendre les livraisons plus prévisibles grâce à des procédures vérifiables et reproductibles.

Des envois FTP manuels aux pratiques XP, en passant par les plugins Jenkins, la standardisation des environnements avec Docker, les runners gérés de GitHub Actions et la réconciliation continue des agents GitOps, ces évolutions participent à réduire le travail manuel et à aider les développeurs à se concentrer sur des tâches utiles.

La technologie et les pratiques d'exploitation continueront d'évoluer. Automatiser les tâches répétitives et livrer de la valeur tout en vérifiant la qualité restent des principes utiles pour concevoir le CI/CD.

## Références

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

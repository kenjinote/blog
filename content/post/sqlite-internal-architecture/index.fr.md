---
title: "L'architecture interne de SQLite : Comment protéger les transactions avec un seul fichier"
description: "Une explication pratique de la façon dont SQLite implémente les arbres B (B-tree), le WAL et les verrous dans un seul fichier pour garantir des transactions sécurisées."
date: 2026-09-25T16:11:50+09:00
slug: sqlite-internal-architecture
categories: ["technology", "engineering"]
tags: ["tech", "database", "sqlite", "architecture"]
image: eyecatch.jpg
---

## Introduction

Dans le développement logiciel moderne, les bases de données sont indispensables. Parmi elles, on peut affirmer sans exagérer que "SQLite" est l'un des moteurs de base de données les plus utilisés au monde, allant des applications pour smartphones aux systèmes embarqués, en passant par les navigateurs web et même les serveurs web à petite échelle.

SQLite est une bibliothèque qui s’exécute dans le processus de l’application, plutôt qu’un serveur de base de données géré séparément. La base principale est généralement stockée dans un seul fichier, mais des fichiers auxiliaires comme un journal de rollback ou un fichier WAL peuvent être utilisés pendant son ouverture. Ce modèle diffère des systèmes client-serveur tels que MySQL et PostgreSQL.

SQLite prend en charge les transactions ACID et coordonne les connexions simultanées lorsqu’il est utilisé avec des réglages compatibles et un système de fichiers local. La concurrence disponible et la durabilité après une coupure de courant dépendent du mode de journalisation, des réglages de synchronisation, du VFS et du système de fichiers.

Cet article explore comment ce mécanisme magique est réalisé, en examinant en profondeur l'architecture interne de SQLite (B-tree, WAL, mécanismes de verrouillage), avec des explications d'un point de vue pratique.

---

## 1. La magie du fichier unique : Pages et architecture B-tree

Du point de vue du système d'exploitation, le fichier de données SQLite n'est qu'un simple fichier binaire. Cependant, en interne, ce fichier est divisé et géré en blocs de taille fixe (généralement 4 Ko) appelés "pages".

### Structure des pages

L'ensemble du fichier est indexé par des numéros de page commençant à 1. La page 1 est spéciale et contient les informations d'en-tête de la base de données (version, taille de page, encodage, etc.) ainsi que le nœud racine d'une table spéciale (`sqlite_schema`) qui stocke les informations de schéma de la base de données.

Les pages remplissent différents rôles dans le fichier de base de données, notamment :
- **Pages B-tree** : stockent les clés et les enregistrements des tables ou des index.
- **Pages de débordement (overflow)** : stockent les parties des grands enregistrements ou clés qui ne tiennent pas sur une page B-tree.
- **Pages de liste libre (freelist)** : gèrent les pages réutilisables après une suppression.
- **Pages de carte de pointeurs** : suivent les références entre pages pour les fonctions liées à auto-vacuum.

### Gestion des données par B-tree

SQLite utilise des **arbres B** organisés en pages pour les tables et les index. Dans un arbre B de table, les données des lignes sont stockées dans les pages feuilles ; les pages internes contiennent des pointeurs vers les pages enfants et des clés entières qui guident la recherche. Dans un arbre B d’index, les clés figurent dans les pages feuilles et internes.

```mermaid
graph TD
    Root["Page racine (Page N)"] --> Internal1["Page interne (Page X)"]
    Root --> Internal2["Page interne (Page Y)"]
    Internal1 --> Leaf1["Page feuille (Données 1-10)"]
    Internal1 --> Leaf2["Page feuille (Données 11-20)"]
    Internal2 --> Leaf3["Page feuille (Données 21-30)"]
    Internal2 --> Leaf4["Page feuille (Données 31-40)"]
```

Comme la hauteur d’un arbre B croît de façon logarithmique avec le volume de données, les recherches dans de grandes tables peuvent se limiter à un nombre restreint de pages. Le nombre réel de lectures disque dépend de la hauteur de l’arbre, du cache, de la taille des pages et de la recherche effectuée.

---

## 2. Le mécanisme de protection des transactions : Du Rollback Journal au WAL

L'une des tâches les plus importantes pour une base de données est la "résistance aux pannes". Il faut s'assurer que les données ne se retrouvent pas dans un état incohérent en cas de panne de courant ou de blocage du système d'exploitation pendant l'écriture des données.

SQLite propose deux modes de journalisation : le journal de rollback et WAL. WAL a été ajouté dans SQLite 3.7.0 et améliore la concurrence entre lecteurs et écrivains, avec des contraintes et des compromis qui dépendent de l’environnement et de la charge de travail.

### Ancienne méthode : Rollback Journal

Dans la méthode du Rollback Journal, avant de modifier les données, l'"état antérieur" des pages à modifier est copié dans un autre fichier (le fichier journal).
Si la transaction échoue ou si une panne survient, ce fichier journal est utilisé au prochain démarrage pour "annuler (rollback)" les modifications et restaurer la cohérence.

Avec le journal de rollback, les autres connexions peuvent continuer à lire pendant qu’un écrivain détient un verrou RESERVED. Pour appliquer les changements au fichier principal, l’écrivain doit obtenir un verrou EXCLUSIVE, qui empêche temporairement tout autre accès. Si des pages sont écrites depuis le cache avant le commit, ce verrou peut être maintenu jusqu’à la fin de la transaction.

### Nouvelle méthode : WAL (Write-Ahead Logging)

Le mode WAL, introduit dans la version 3.7.0 de SQLite, a considérablement amélioré ce problème de concurrence.

En mode WAL, les pages modifiées ne sont pas écrites directement dans le fichier principal de la base de données, mais ajoutées à un fichier auxiliaire distinct dont le nom est généralement formé en ajoutant « -wal » au nom du fichier de base de données.

```mermaid
sequenceDiagram
    participant App as Application
    participant DB as Fichier db
    participant WAL as Fichier db-wal
    
    App->>WAL: Début de la transaction
    App->>WAL: Ajout de la page modifiée (Write)
    Note over WAL: Les données n'existent<br/>que dans le WAL
    App->>WAL: Commit
    App->>DB: Lecture (Read)
    Note over App, DB: Les données les plus récentes sont obtenues<br/>en consultant à la fois le WAL et la DB
```

**Avantages du WAL :**
1. **Amélioration de la concurrence** : les écritures sont ajoutées au fichier `-wal`, ce qui permet à un écrivain et à plusieurs lecteurs de travailler simultanément. WAL n’autorise toujours qu’un seul écrivain à la fois et exige généralement que les connexions soient sur le même hôte, car il utilise une mémoire partagée ; ne l’utilisez pas avec une base sur un système de fichiers réseau.
2. **Comportement d’écriture** : les écritures WAL sont principalement des ajouts séquentiels et peuvent être plus rapides qu’avec le journal de rollback selon la charge. Les performances de lecture dépendent aussi de la taille du WAL et des checkpoints.

Un « **checkpoint** » copie les changements accumulés dans WAL vers le fichier principal de la base. Les checkpoints automatiques ont généralement lieu lorsque WAL atteint 1 000 pages, mais la configuration ou les checkpoints explicites peuvent modifier ce moment. Les longues transactions de lecture peuvent empêcher un checkpoint d’avancer et maintenir WAL à une taille importante.

---

## 3. Contrôler les accès simultanés : Le mécanisme de verrouillage

Lorsque plusieurs processus (ou threads) accèdent simultanément à SQLite, qui est un fichier unique, un mécanisme de verrouillage est indispensable pour éviter les conflits de données.

### Les états de verrouillage de SQLite

En mode journal de rollback, les verrous de fichiers du système d’exploitation utilisent les cinq états suivants pour protéger le fichier principal de la base de données. Le mode WAL utilise un mécanisme de concurrence différent.

1. **UNLOCKED (Non verrouillé)** : La connexion n'accède pas à la base de données.
2. **SHARED (Verrou partagé)** : Verrou pour lire des données. Plusieurs connexions peuvent obtenir un verrou SHARED simultanément (lecture simultanée possible).
3. **RESERVED (Verrou réservé)** : Verrou déclarant l'intention d'écrire des données à l'avenir. Une seule connexion peut l'obtenir sur toute la base de données. Même dans cet état, les autres connexions peuvent continuer à obtenir des verrous SHARED.
4. **PENDING (Verrou en attente)** : État où la préparation à l'écriture est terminée, en attente de la libération des verrous SHARED actuellement actifs. L'obtention de nouveaux verrous SHARED est bloquée.
5. **EXCLUSIVE (Verrou exclusif)** : Verrou pour effectuer l'écriture réelle. Dans cet état, aucune autre connexion ne peut lire ni écrire.

### Escalade des verrous

Avec une transaction différée (DEFERRED), comportement par défaut, `BEGIN` n’acquiert aucun verrou à lui seul en mode journal de rollback. La première lecture acquiert SHARED et la première écriture RESERVED. SQLite peut avoir besoin de PENDING puis EXCLUSIVE lorsqu’il doit écrire des pages dans le fichier principal ou valider les changements. Si des pages sortent du cache, cela peut se produire avant le commit. Cette description des cinq états ne s’applique pas directement au mode WAL.

- La première instruction `SELECT` d’une transaction différée obtient un verrou **SHARED** en mode journal de rollback.
- La première instruction d’écriture d’une transaction différée obtient un verrou **RESERVED** en mode journal de rollback.
- Lorsque des pages doivent être écrites dans le fichier principal, SQLite tente d’obtenir **EXCLUSIVE** en passant par **PENDING**. Une éviction du cache peut déclencher cette étape avant le commit.

Si un autre processus maintient un verrou SHARED pendant une longue période, le processus d'écriture ne peut pas obtenir le verrou EXCLUSIVE, et une erreur `SQLITE_BUSY` (la base de données est verrouillée) se produit.

### Configuration du Busy Timeout

Dans le développement d'applications, la méthode la plus simple et la plus efficace pour gérer cette erreur `SQLITE_BUSY` consiste à définir un **délai d'attente (busy_timeout)**.

```sql
PRAGMA busy_timeout = 5000; -- Attendre 5000 millisecondes (5 secondes)
```

Pour les conflits de verrouillage pris en charge par le busy handler, SQLite attend et réessaie jusqu’à l’expiration du délai. Si le conflit persiste, `SQLITE_BUSY` est renvoyé ; le délai ne prévient pas toutes les erreurs de verrouillage. L’application doit déterminer quelles opérations peuvent être réessayées sans risque.

---

## 4. Bonnes pratiques pour maximiser les performances

Après avoir compris la structure interne de SQLite, voici quelques configurations pratiques (PRAGMA) pour maximiser les performances et la sécurité de votre application.

### 1. Activer le mode WAL
WAL peut être envisagé lorsque plusieurs connexions doivent lire et écrire en parallèle. Il comporte des contraintes, notamment l’utilisation sur un même hôte, et n’autorise pas plusieurs écrivains simultanés.
```sql
PRAGMA journal_mode = WAL;
```

### 2. Optimisation du mode de synchronisation
En mode WAL, `NORMAL` peut améliorer les performances d’écriture en évitant une synchronisation à chaque transaction. La cohérence de la base est préservée, mais des commits récents peuvent être perdus après un crash du système ou une coupure de courant (durabilité réduite). Comparez ce réglage à `FULL` selon les exigences de l’application.
```sql
PRAGMA synchronous = NORMAL;
```

### 3. Augmenter le cache en mémoire
Réglez la limite du cache de pages selon la charge de travail et la mémoire disponible. Une valeur par défaut suggérée courante est d’environ 2 000 000 octets (environ 2 Mo), et non un nombre fixe de 2 000 pages. Le réglage `cache_size` s’applique à la connexion courante.
```sql
-- Une valeur négative définit la limite en Kio. Exemple ci-dessous : environ 64 Mio.
PRAGMA cache_size = -65536; -- Limite approximative de 64 Mio pour cette connexion
```

### 4. Lecture rapide avec mmap
Les E/S mappées en mémoire (mmap) lisent la base via la mémoire virtuelle du système d’exploitation. Leur effet dépend de la plateforme et de la charge de travail ; elles n’accélèrent pas toujours la lecture. Les compilations et réglages d’exécution de SQLite imposent des limites : mesurez le bénéfice avant de les activer.
```sql
PRAGMA mmap_size = 268435456; -- Exemple : maximum de 256 Mio, sous réserve des limites d’exécution
```

---

## Conclusion

Derrière l'apparence extrêmement simple d'un "fichier unique", SQLite cache une structure de données sophistiquée basée sur le B-tree, une gestion avancée des transactions avec le WAL, et un mécanisme de verrouillage raffiné.

C'est une grande erreur de penser que "parce qu'il est léger, il ne peut pas être utilisé pour des applications sérieuses". En comprenant correctement son architecture interne et en appliquant les paramètres appropriés (comme l'activation du mode WAL et la configuration d'un délai d'attente), SQLite offre des performances et une stabilité remarquables.

La prochaine fois que vous choisirez une base de données pour votre projet, la "base de données la plus utilisée au monde" pourrait bien s'avérer être l'option la plus logique.

## Références

- [SQLite Database File Format](https://www.sqlite.org/fileformat.html)
- [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [File Locking And Concurrency](https://www.sqlite.org/lockingv3.html)
- [PRAGMA Statements](https://www.sqlite.org/pragma.html)
- [Memory-Mapped I/O](https://www.sqlite.org/mmap.html)

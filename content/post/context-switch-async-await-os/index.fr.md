---
title: "Le coût du changement de contexte et du traitement asynchrone (async/await)"
description: "La gestion des processus/threads par l'OS et la raison d'être de la boucle d'événements."
date: 2026-09-27T14:20:15+09:00
slug: context-switch-async-await-os
categories: ["computer-science", "algorithms"]
tags: ["tech", "os", "async", "concurrency", "performance"]
image: eyecatch.jpg
---

Dans le développement logiciel moderne, les performances et la scalabilité sont des thèmes importants et indissociables. En particulier, pour les serveurs Web à fort trafic et les systèmes gérant des communications en temps réel, « comment traiter efficacement les requêtes » fait la différence entre la vie et la mort du système.

Une manière de faire face à ce problème consiste à utiliser des syntaxes de traitement asynchrone telles que `async` / `await`, proposées par de nombreux langages modernes. Allouer un thread par connexion peut convenir dans certains cas ; toutefois, lorsque le nombre de connexions et les temps d'attente augmentent, les ressources nécessaires aux threads et à la mémoire peuvent poser problème, et d'autres modèles de concurrence deviennent utiles.

La réponse est profondément enracinée dans le mécanisme du « changement de contexte » au niveau du noyau de l'OS (système d'exploitation) et son coût, ainsi que dans les contraintes de l'architecture matérielle. Dans cet article, nous explorerons en profondeur, en commençant par les mécanismes de gestion des processus et des threads de l'OS, le coût matériel du changement de contexte, le problème C10K, l'architecture orientée événements (epoll/kqueue), jusqu'aux mécanismes des coroutines et de `async/await` dans l'espace utilisateur.

## 1. Bases de la gestion des processus et threads de l'OS

### 1.1 Qu'est-ce qu'un processus ?
Un processus est une unité du système d'exploitation qui gère un programme en cours d'exécution, ses ressources et son état d'exécution. De nombreux OS attribuent un espace d'adressage virtuel à chaque processus, mais ceux-ci peuvent également partager des régions grâce à des mécanismes tels que la mémoire partagée. Les structures internes et leur nom varient selon l'implémentation ; le PCB est un modèle conceptuel, et il n'est pas toujours exact de dire qu'un processus possède un ensemble unique de registres. Sous Linux, les processus et threads exécutables sont principalement représentés comme des tâches gérées par des structures telles que `task_struct`.

### 1.2 Apparition et allègement des threads
Les threads permettent d'organiser plusieurs flux d'exécution dans un processus. Certains systèmes d'exploitation utilisent `fork` pour créer des processus, mais la concurrence n'a pas toujours reposé exclusivement sur les processus. Le coût relatif de création et de basculement entre processus et threads dépend de l'OS, de l'implémentation et de la charge de travail.

Les threads d'un même processus partagent généralement l'espace d'adressage virtuel et des régions telles que le tas. Chaque thread possède sa propre pile et son état d'exécution, notamment la position de l'instruction et les registres. La manière dont un OS représente et gère les threads dépend de son implémentation ; TCB est un terme conceptuel, pas le nom universel d'une structure du noyau.

```mermaid
graph TD
    P[Processus] --> T1[Thread 1]
    P --> T2[Thread 2]
    P --> T3[Thread 3]
    
    T1 -.-> S1[Pile et registres spécifiques]
    T2 -.-> S2[Pile et registres spécifiques]
    T3 -.-> S3[Pile et registres spécifiques]
    
    P ==> M[Mémoire partagée : tas, code, données]
```

Bien que le partage de la mémoire ait considérablement réduit le coût de création et de communication des threads par rapport aux processus, le surcoût fondamental de « la planification et du basculement par le noyau » persiste.

## 2. Le véritable coût du changement de contexte

Dans un OS multitâche, pour donner l'illusion que plusieurs threads s'exécutent simultanément sur un nombre limité de cœurs de processeur, l'OS bascule rapidement les threads en exécution par un partage du temps (time-slicing). De plus, lorsqu'un thread attend l'achèvement d'une I/O disque ou d'une communication réseau (se bloque), l'OS effectue également un basculement pour céder le CPU à un autre thread. Cette opération de basculement est appelée **changement de contexte (Context Switch)**.

Un changement de contexte a un coût, mais son ampleur dépend du CPU, de l'OS et de la charge de travail. Outre la sauvegarde et la restauration de l'état, l'ordonnancement, la synchronisation et la localité du cache influencent également le coût mesuré.

### 2.1 Sauvegarde et restauration des registres et de l'état
Lors du basculement d'un thread, le noyau préserve l'état du processeur nécessaire pour reprendre l'exécution interrompue et restaure celui du thread suivant. Les détails et les états concernés varient selon le CPU, l'OS et le type de basculement ; on ne peut donc pas exprimer ce coût par un nombre fixe de cycles. L'entrée et la sortie du noyau, l'ordonnancement, la synchronisation et la localité du cache influencent aussi les mesures.

### 2.2 Gestion du TLB (Translation Lookaside Buffer)
Le TLB met en cache les traductions d'adresses virtuelles. Le basculement vers un autre espace d'adressage nécessite sa gestion, mais n'efface pas nécessairement toutes les entrées à chaque fois. Des fonctions matérielles telles que PCID et des optimisations de l'OS peuvent marquer les entrées pour les réutiliser ou invalider uniquement certaines plages. Un défaut du TLB peut nécessiter une consultation de la table des pages, mais toutes les traductions après un changement de processus ne l'exigent pas.

### 2.3 Cache CPU et localité des données
Le changement de thread n'invalide pas, à lui seul, le cache du CPU. Toutefois, si le thread suivant utilise des données différentes, la concurrence pour la capacité du cache ou une localité moins bonne peut augmenter les défauts de cache. L'effet dépend du CPU, du placement des threads, des jeux de données et de la charge de travail.

Les changements de contexte ont donc des coûts directs, comme la sauvegarde et la restauration de l'état, et peuvent aussi avoir des coûts indirects si la localité du cache ou du TLB se dégrade. Il faut mesurer l'environnement et la charge de travail visés pour savoir lesquels prédominent.

## 3. Le problème C10K et les limites du « Thread-per-connection »

Aux débuts de la popularisation d'Internet, les serveurs Web (par exemple le premier Apache) adoptaient le modèle **« un thread d'OS (ou processus) alloué à une connexion réseau »** (Thread-per-connection).

Ce modèle avait l'avantage de rendre le code très simple. En effet, lors de l'appel d'une fonction pour lire des données depuis le réseau, il suffisait que le thread se bloque (se mette en sommeil) en attendant que les données arrivent.

```c
// Pseudo-code du modèle Thread-per-connection
void handle_connection(int socket) {
    char buffer[1024];
    // Ce thread est bloqué (arrêté) par le noyau jusqu'à ce que les données arrivent
    int bytes = read(socket, buffer, 1024); 
    process_data(buffer, bytes);
    write(socket, response);
}
```

Lorsque le nombre de connexions augmente, allouer un thread de l'OS à chacune peut être limité par le coût des ressources comme l'espace d'adressage des piles, l'ordonnancement et la synchronisation. Le défi de conception consistant à gérer efficacement un grand nombre de connexions est connu sous le nom de **problème C10K**. Il n'existe pas de seuil universel à partir duquel 10 000 connexions échouent nécessairement ; le résultat dépend de l'OS, de sa configuration, de l'activité des connexions et de l'utilisation mémoire.

### Raison de la limite 1 : Épuisement de la mémoire
Les threads de l'OS nécessitent généralement un espace d'adressage virtuel pour leur pile ainsi que d'autres ressources de gestion. Les valeurs par défaut varient selon l'OS, le runtime et la configuration ; l'espace virtuel réservé ne consomme pas nécessairement la même quantité de mémoire physique résidente. On ne peut pas déduire que des dizaines de Go sont nécessaires à partir du seul nombre de connexions : il faut vérifier l'utilisation réelle des piles et la configuration.

### Raison de la limite 2 : La tempête de changements de contexte
Avec une charge où de nombreux threads deviennent souvent exécutables, l'ordonnancement, les basculements et la localité des données peuvent affecter les performances. Cependant, la présence de nombreux threads endormis en attente d'I/O ne signifie pas à elle seule que la majeure partie du temps CPU est consacrée aux basculements. Il faut mesurer la charge pour identifier le véritable goulot d'étranglement.

## 4. Architecture orientée événements et I/O non bloquantes

Pour résoudre le problème C10K, le modèle combinant l'**architecture orientée événements (Event-Driven Architecture)** et les **I/O non bloquantes** a fait son apparition. Nginx, Node.js, Redis, etc., ont adopté cette architecture pour atteindre des performances écrasantes.

### 4.1 I/O non bloquantes
Lorsque vous manipulez des sockets en mode non bloquant, même si les données ne sont pas encore arrivées, le noyau ne bloque pas le thread et renvoie immédiatement une erreur (`EAGAIN` ou `EWOULDBLOCK`). Grâce à cela, un seul thread ne reste pas inactif et peut continuer à exécuter d'autres tâches.

### 4.2 Mécanisme de notification d'événements au niveau du noyau (epoll / kqueue)
Cependant, il est extrêmement inefficace de demander sans cesse « les données sont-elles arrivées ? » (polling) tour à tour à des dizaines de milliers de sockets non bloquants.

Ainsi, le noyau de l'OS a fourni des appels système avancés pour le **multiplexage des I/O (I/O Multiplexing)**.
- Linux : **`epoll`**
- BSD/macOS : **`kqueue`**
- Windows : **IOCP (I/O Completion Ports)**

Avec `select` et `poll`, l'appelant fournit l'ensemble des descripteurs surveillés à chaque appel et examine les résultats ; cela peut représenter un travail important lorsque l'ensemble est grand. `epoll`, sous Linux, conserve une liste d'intérêt et une liste des descripteurs prêts dans le noyau et signale ceux qui sont prêts, ce qui convient à de grands ensembles surveillés. Il est inexact de décrire globalement `epoll` comme étant en O(1) : les coûts dépendent de l'opération, des inscriptions et du nombre d'événements traités.

### 4.3 Naissance de la boucle d'événements
La combinaison des notifications d'événements et des I/O non bloquantes peut permettre à un petit nombre de threads de gérer de nombreuses connexions. Une boucle d'événements attend les notifications puis exécute les tâches correspondantes. Le nombre approprié de threads et la capacité de connexions dépendent de la charge de travail et du runtime.

```mermaid
graph TD
    Start["Début de la boucle d'événements"] --> Wait["Attente d'événements via epoll_wait() etc. (Délégué à l'OS)"]
    Wait -- "Événement survenu (ex: réception socket)" --> Dispatch["Empiler des callbacks ou des tâches dans la file d'attente"]
    Dispatch --> Execute["Retirer de la file et exécuter le traitement"]
    Execute -- "Émettre des I/O non bloquantes" --> Start
```

Une boucle d'événements coopère avec les mécanismes de notification de l'OS pour traiter les événements. Cela peut éviter de dédier un thread à chaque connexion, mais n'élimine ni les appels système, ni l'ordonnancement, ni les changements de contexte de l'OS. L'objectif n'est pas non plus d'utiliser le CPU jusqu'à sa limite, mais de gérer les connexions inactives avec moins de ressources d'exécution.

## 5. Coroutines dans l'espace utilisateur et async/await

Bien que l'architecture orientée événements ait été une solution parfaite du point de vue des performances, elle a apporté de grandes souffrances aux programmeurs. Il s'agit de **l'enfer des callbacks (Callback Hell)**.

Il fallait enregistrer des fonctions de callback à chaque opération d'I/O, le flux d'exécution du code était fragmenté et la gestion des erreurs ainsi que la gestion d'états complexes devenaient difficiles.

### 5.1 Déplacement des coroutines et du changement de contexte vers l'espace utilisateur
Pour résoudre cette complexité tout en maintenant les performances, le concept de « **coroutine (Coroutine)** » ou « **green thread (Green Thread)** » s'est répandu. Les Goroutines du langage Go en sont représentatives.

Les goroutines de Go illustrent la manière dont un runtime peut répartir de nombreuses unités logiques d'exécution sur un plus petit nombre de threads de l'OS. Le traitement des I/O bloquantes dépend du runtime et de l'API : le runtime peut exécuter une autre unité, un thread de l'OS peut se bloquer ou une notification d'événement peut être utilisée. L'ordonnancement dans l'espace utilisateur peut éviter un basculement par le planificateur du noyau dans certains cas, mais n'évite pas toujours les appels système ou les changements de contexte de l'OS. Les coûts doivent être mesurés pour l'implémentation et l'environnement concernés plutôt que fixés à un nombre de nanosecondes.

### 5.2 async/await : Suspension et reprise du travail asynchrone
De plus, de nombreux langages modernes (C#, JavaScript/TypeScript, Python, Rust, etc.) ont introduit `async` et `await`, intégrant ce traitement asynchrone en tant que syntaxe du langage.

La syntaxe `async/await` facilite l'expression des points de suspension et de reprise dans le code asynchrone. Les transformations du compilateur, les modèles Future/Promise et l'ordonnancement du runtime varient selon l'implémentation. L'utilisation d'une fonction asynchrone ne garantit pas, à elle seule, une boucle d'événements particulière ni l'utilisation de `epoll`.

Si le Future ou la Promise attendu n'est pas encore prêt, la fonction asynchrone peut se suspendre et rendre le contrôle au planificateur de son runtime. La manière de stocker l'état et de signaler la fin de l'I/O varie selon le langage et le runtime. En Rust, si `poll` d'un Future renvoie `Pending`, l'executor organise un nouvel appel à `poll` plus tard. Si le Future est déjà prêt, `await` peut ne pas suspendre l'exécution.

```rust
// Exemple conceptuel d'async en Rust ; un code exécutable nécessite les types, traits et executor appropriés
async fn fetch_data() -> Result<Data, Error> {
    // Démarrer la connexion réseau de manière asynchrone
    let mut stream = TcpStream::connect("example.com").await?; 
    // Si le Future renvoie Pending, la fonction peut se suspendre ; l'executor le repollera plus tard.
    
    let mut buffer = Vec::new();
    // Cet exemple utilise une API de lecture asynchrone ; await seul ne garantit pas que toutes les API soient non bloquantes.
    stream.read_to_end(&mut buffer).await?;
    
    Ok(parse(buffer))
}
```

En Rust, une `async fn` renvoie un Future, et le compilateur génère un type anonyme qui conserve son état. Le coût réel dépend de l'endroit où le Future est stocké, des choix d'allocation, de l'executor et de l'implémentation des I/O ; l'allocation dynamique n'est pas toujours absente ni minimale.

## 6. Les défis du traitement asynchrone : « La couleur des fonctions (What Color is Your Function?) »

`async/await` est puissant, mais ce n'est pas une solution miracle. Le défi architectural le plus connu est le « problème de la coloration des fonctions ».

Dans certains langages, pour attendre une opération asynchrone, la fonction appelante doit elle aussi être asynchrone (problème de la coloration des fonctions) ; pour passer à une API synchrone, un pont explicite, comme le démarrage d'un executor, peut être nécessaire. Les règles et les solutions dépendent du langage et du runtime.

Dans un executor à ordonnancement coopératif, un travail intensif en CPU qui ne cède pas la main pendant longtemps peut retarder les autres tâches sur le même thread d'exécution. On peut déplacer ce travail vers un pool de threads séparé ou le découper en parties qui cèdent la main. Le traitement des I/O bloquantes dépend aussi de l'executor ; ce n'est pas une règle universelle pour tous les environnements asynchrones.

## 7. Conclusion

`async` / `await` est l'une des différentes façons d'organiser les travaux à forte latence. Les performances dépendent de l'OS, du langage, du runtime, de l'implémentation des I/O et de la charge de travail.

- Dans certains cas, pour réduire les ressources de pile et d'ordonnancement nécessaires lorsqu'un thread de l'OS est alloué à chaque connexion.
- Pour économiser les **ressources mémoire (pile de threads)** qui s'épuisent.
- Certains runtimes utilisent des mécanismes de notification de l'OS tels que **epoll/kqueue/IOCP**.
- Et pour **libérer les développeurs** de la complexité des callbacks asynchrones.

`async/await` est une conception qui combine les notifications d'I/O de l'OS, l'ordonnancement du runtime et les fonctionnalités du langage. Comprendre ses mécanismes et ses limites, puis mesurer la charge visée, aide à choisir un modèle de concurrence adapté.

## Références

- [Pages de manuel Linux : epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Documentation du noyau Linux : caches et TLB](https://www.kernel.org/doc/html/latest/core-api/cachetlb.html)
- [Documentation du noyau Linux : isolation des tables de pages et PCID](https://www.kernel.org/doc/html/v5.18/x86/pti.html)
- [Référence Rust : expressions await](https://doc.rust-lang.org/reference/expressions/await-expr.html)
- [Go : Effective Go, goroutines](https://go.dev/doc/effective_go)

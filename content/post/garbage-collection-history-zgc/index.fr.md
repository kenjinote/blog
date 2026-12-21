---
title: "Histoire de l'évolution du Garbage Collection (GC)"
description: "Du Mark & Sweep aux ZGC/Shenandoah modernes. Une explication approfondie, des difficultés de la gestion manuelle de la mémoire aux technologies récentes offrant des temps de pause de l'ordre de la milliseconde."
date: 2026-09-27T14:20:15+09:00
slug: garbage-collection-history-zgc
categories: ["computer-science", "algorithms"]
tags: ["tech", "garbage-collection", "memory-management", "java", "performance"]
image: eyecatch.jpg
---

# Histoire de l'évolution du Garbage Collection (GC) : De la gestion manuelle à ZGC

Dans le développement logiciel moderne, la possibilité de programmer sans se soucier de la gestion de la mémoire est entièrement due à l'évolution de la technologie de "Garbage Collection" (GC). La plupart des langages de programmation largement utilisés aujourd'hui, tels que Java, C#, Python, JavaScript et Go, intègrent une forme ou une autre de ramasse-miettes.

Cependant, le chemin pour y parvenir n'a pas été de tout repos. L'histoire a commencé à une époque où les programmeurs contrôlaient entièrement l'allocation et la libération de la mémoire, et ont lutté contre de nombreux bugs survenus avec la complexification des programmes, tout en automatisant progressivement la gestion de la mémoire.

Dans cet article, nous allons retracer l'histoire de la gestion de la mémoire en informatique, et explorer en profondeur le processus d'évolution, depuis les limites de la gestion manuelle jusqu'au comptage de références, au Mark & Sweep, au GC générationnel, au G1GC, et enfin aux incroyables technologies modernes que sont ZGC et Shenandoah, du point de vue des algorithmes et de l'architecture.

---

## 1. L'ère du chaos : La gestion manuelle de la mémoire et ses limites

Dans les environnements sans ramasse-miettes traçant, comme C et C++, les programmeurs gèrent explicitement l’allocation de mémoire et la durée de vie des objets. Rust adopte une autre approche : le compilateur vérifie les règles de propriété et d’emprunt.

### Le monde de `malloc` et `free`

En langage C, les fonctions de la famille `malloc` sont utilisées pour l'allocation dynamique de mémoire, et `free` pour la libération.

```c
#include <stdlib.h>
#include <stdio.h>

void process_data() {
    // Alloue de la mémoire sur le tas pour 100 entiers
    int* data = (int*)malloc(100 * sizeof(int));
    if (data == NULL) {
        // Gestion d'erreur en cas d'échec de l'allocation
        return;
    }

    // Traitement utilisant les données
    for (int i = 0; i < 100; i++) {
        data[i] = i * 2;
    }

    // Libération de la mémoire une fois le traitement terminé
    free(data);
}
```

Le plus grand avantage de cette approche réside dans sa "contrôlabilité" et ses "performances". Le programmeur décide explicitement quand la mémoire est allouée et libérée. Dans les premiers systèmes informatiques soumis à de fortes contraintes matérielles, ce contrôle explicite était essentiel.

### Les 3 péchés capitaux causés par la gestion manuelle

Cependant, à mesure que les logiciels ont grossi pour atteindre des dizaines de milliers, voire des millions de lignes de code, et que plusieurs threads se sont entremêlés de manière complexe, la gestion manuelle de la mémoire a dépassé les limites cognitives humaines. En conséquence, les bugs graves suivants sont devenus fréquents.

1. **Fuite de mémoire (Memory Leak)**
   C'est le problème de l'oubli de la libération de la mémoire allouée. Si une fuite de mémoire se produit dans une application serveur exécutée sur une longue période, la mémoire disponible diminue progressivement et, finalement, le processus est interrompu de force par l'OS (OOM : Out Of Memory).

2. **Pointeur sauvage (Dangling Pointer) et Use-After-Free**
   Il s'agit d'un bug où l'on continue d'utiliser un pointeur vers une zone mémoire bien que celle-ci ait été libérée avec `free`. Il est possible que d'autres données aient été nouvellement allouées à cette zone mémoire libérée, et y accéder ou y écrire détruira des données totalement indépendantes. Cela a été un terrain propice aux vulnérabilités de sécurité (comme l'exécution de code arbitraire).

3. **Double libération (Double Free)**
   C'est le problème de l'appel à `free` deux fois pour la même zone mémoire. Cela détruit la structure de données interne de l'allocateur de mémoire (comme la liste libre, Free List), provoquant des plantages ou des failles de sécurité fatales.

```c
// Exemple de Use-After-Free
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
// ... traitement complexe ...
*ptr = 100; // Danger ! Écriture dans une zone déjà libérée
```

Pour faire face à ces problèmes, des concepts tels que RAII (Resource Acquisition Is Initialization) et les pointeurs intelligents ont été introduits en C++, mais le Garbage Collection est né de l'idée : "Ne pourrions-nous pas retirer la gestion de la mémoire au programmeur et la confier au système ?"

---

## 2. Le premier pas vers l'automatisation : Le comptage de références (Reference Counting)

La première grande approche pour surmonter les limites de la gestion manuelle de la mémoire fut le "comptage de références". Il est encore largement utilisé aujourd'hui dans Python, PHP, Objective-C/Swift (ARC : Automatic Reference Counting), ou encore le `std::shared_ptr` du C++.

Les détails d’implémentation varient. CPython et PHP utilisent un collecteur de cycles en plus du comptage de références. ARC de Swift/Objective-C et `std::shared_ptr` de C++ ont d’autres mécanismes, et leurs modèles de propriété ne sont pas identiques.

### Principe fondamental du comptage de références

La description qui suit est un modèle simplifié. Ce sont les références fortes qui sont comptées, et non le nombre de variables. L’emplacement et la mise à jour du compteur dépendent de l’implémentation : il peut se trouver dans l’en-tête de l’objet ou dans un bloc de contrôle de propriété partagée.

- Lorsqu’un objet est créé et affecté à une variable, le compteur est fixé à `1`.
- Lorsqu’une autre variable commence à référencer cet objet, le compteur augmente de `+1`.
- Lorsqu’une variable sort de sa portée ou que la référence est supprimée, le compteur diminue de `-1`.
- Quand le nombre de références fortes atteint `0`, il ne reste plus de référence forte propriétaire et l’objet est normalement détruit. Le moment et la manière dont la mémoire est rendue au système d’exploitation dépendent de l’allocateur.

```mermaid
graph TD;
    Root1["Root Variable (Scope)"] -- "ref count: 2" --> ObjA["Object A"];
    Root2["Another Variable"] -- "ref count: 2" --> ObjA;
    ObjA -- "ref count: 1" --> ObjB["Object B"];
```

### Avantages et inconvénients du comptage de références

**Avantages :**
1. **Libération déterministe :** La mémoire étant libérée au moment précis où le nombre de références tombe à zéro, le cycle de vie des ressources est facile à prévoir.
2. **Effet sur le temps de pause (Pause Time) :** Le comptage de références ne nécessite généralement pas de phase STW parcourant tout le tas. Toutefois, les mises à jour du compteur et la destruction à zéro ont lieu pendant l’opération ; des libérations en cascade peuvent provoquer une longue pause.

**Inconvénients :**
1. **Surcoût de la mise à jour du compteur :** L’ajout ou la suppression d’une référence nécessite une mise à jour du compteur. Lorsqu’un objet est partagé entre plusieurs threads, des opérations atomiques ou une autre synchronisation peuvent être nécessaires, avec un coût pour les performances.
2. **Références circulaires :** Le comptage de références seul ne peut pas récupérer un cycle qui n’est plus accessible de l’extérieur. Il faut un collecteur de cycles ou concevoir la propriété de manière à rompre les cycles de références fortes.

CPython et PHP utilisent aussi un collecteur de cycles. Avec ARC de Swift/Objective-C et `std::shared_ptr` de C++, des références faibles, comme `std::weak_ptr`, peuvent être nécessaires pour rompre les cycles de références fortes.

---

## 3. Le défi de l'éradication : Mark & Sweep et GC traçant (Tracing GC)

Le "Garbage Collection traçant (Tracing GC)" a fondamentalement résolu le problème des références circulaires et réalisé une véritable gestion automatique de la mémoire, et son algorithme représentatif est le "Mark & Sweep" (Marquer et Balayer).

L’article de John McCarthy sur LISP, publié en 1960, décrit un système précurseur de gestion automatique de la mémoire. Mark & Sweep est l’un des algorithmes de GC par traçage : il marque les objets accessibles et récupère la mémoire non marquée. Les GC modernes utilisent des algorithmes variés ; Go utilise par exemple Mark & Sweep, tandis que le GC majeur de V8 utilise Mark-Compact.

### Le concept d'accessibilité (Reachability)

Contrairement au comptage de références, le Mark & Sweep ne suit pas "qui référence l'objet". Au lieu de cela, il décide du sort d'un objet en fonction de sa capacité à être "atteint en remontant depuis le point de départ du programme (la racine)".

Les points de départ, appelés **GC Roots**, incluent les éléments suivants :
- Les variables locales sur la pile d'appels (call stack) du thread actuellement en cours d'exécution
- Les variables globales, les variables statiques (static)
- Les registres du CPU

### Les 2 phases du Mark & Sweep

Comme son nom l'indique, l'algorithme se compose de deux phases.

1. **Phase de marquage (Mark Phase) :**
   En partant des GC Roots, il suit les pointeurs et place une marque "vivant (Live)" sur tous les objets accessibles. Dans de nombreux cas, cela est implémenté en activant 1 bit (le bit de marquage) dans l'en-tête de l'objet.

2. **Phase de balayage (Sweep Phase) :**
   Il parcourt (balaie) l'intégralité de la mémoire tas (heap) du début à la fin. Les objets qui ne sont pas marqués sont considérés comme des "déchets (Garbage) inaccessibles depuis le programme", et leurs zones mémoire sont récupérées et remises dans la liste libre (Free List). Les objets qui avaient été marqués voient leur marque effacée pour le prochain GC.

```mermaid
graph TD;
    Root["GC Root"] --> Obj1["Object 1 (Marked)"];
    Root --> Obj2["Object 2 (Marked)"];
    Obj1 --> Obj3["Object 3 (Marked)"];
    Obj4["Object 4 (Unmarked / Garbage)"] --> Obj5["Object 5 (Unmarked / Garbage)"];
    Obj5 --> Obj4;
```
*(Dans le schéma ci-dessus, Obj4 et Obj5 ont une référence circulaire, mais comme ils ne sont pas accessibles depuis le GC Root, ils sont récupérés ensemble en tant que Garbage.)*

### Stop-The-World (STW) et fragmentation

Le Mark & Sweep semblait être une méthode parfaite pour résoudre les références circulaires, mais il avait un prix élevé.

Le premier coût est le **Stop-The-World (STW)**. Si les threads de l’application (mutateurs) modifient les références entre objets pendant le marquage, le ramasse-miettes peut manquer des objets encore vivants. Les implémentations simples de type Stop-The-World suspendent donc les threads de l’application pendant le GC afin de préserver la cohérence. La durée de la pause dépend du collecteur, du tas et de l’application ; elle peut être importante avec de grands tas.

Le second coût est la **fragmentation de la mémoire**.
Les espaces récupérés lors de la phase de balayage sont éparpillés sur l'ensemble du tas comme un fromage à trous. Bien que la capacité totale disponible soit suffisante, il est impossible d'allouer de grands blocs de mémoire contigus, ce qui entraîne une erreur OutOfMemoryError.

Pour résoudre ce problème, la technique "Mark & Compact" (Marquer et Compacter) est apparue. En déplaçant les objets vivants vers un côté de la zone mémoire (compactage), on crée un grand espace libre contigu. Cependant, comme l'emplacement de placement de l'objet (l'adresse mémoire) change, il est nécessaire de réécrire tous les pointeurs qui pointent vers cet objet, ce qui entraînait un STW encore plus long.

---

## 4. Naissance du GC générationnel et introduction de l'heuristique

Pour surmonter l'inefficacité du Mark & Sweep consistant à "scanner le tas entier à chaque fois", le "Garbage Collection Générationnel (Generational GC)" a été conçu. On peut dire qu'il s'agit de l'une des heuristiques (optimisation basée sur l'expérience) les plus réussies de l'informatique.

### L'hypothèse générationnelle faible (Weak Generational Hypothesis)

Des chercheurs de sociétés telles qu'IBM ont effectué un profilage de la mémoire de diverses applications et ont découvert une règle empirique puissante :

**"La plupart des objets nouvellement alloués deviennent très vite inutiles (ils sont éphémères)."**
**"Les objets anciens ont tendance à survivre plus longtemps par la suite."**

Par exemple, des chaînes de caractères temporairement créées dans une boucle ou des objets DTO stockant les valeurs de retour d'une méthode deviennent des déchets après quelques millisecondes. En revanche, les données de cache ou les pools de connexions survivront jusqu'à la fin de l'application.

### Partitionnement du tas : Young et Old

Sur la base de cette hypothèse, le GC générationnel divise logiquement la mémoire tas.

1. **La jeune génération (Young Generation) :**
   C'est l'endroit où les objets nouvellement créés sont placés en premier. L'espace Young est subdivisé en un "espace Eden" et deux "espaces Survivor (From/To)".
   Les objets sont d'abord alloués dans Eden. Lorsque Eden est plein, un **Minor GC** se produit.
   Le Minor GC exécute un marquage et une copie uniquement dans l'espace Young. Les objets survivants sont déplacés vers l'espace Survivor, et seuls les objets qui survivent à plusieurs Minor GC (qui vieillissent) sont promus (Promotion) vers l'espace Old en tant qu'"objets à longue durée de vie".
   Comme la plupart des objets sont éphémères, très peu d'objets survivent dans l'espace Young, la copie est extrêmement rapide, et le temps de STW est maintenu très court.

2. **Ancienne génération (Old Generation / Tenured) :**
   C’est la zone où sont placés les objets à longue durée de vie. Dans les GC générationnels classiques, la collecte de l’ancienne génération ou de tout le tas dépend de son occupation, de l’espace disponible et des conditions propres au collecteur. La règle « l’ancienne génération est pleine, donc Full GC » est une simplification ; le sens et les déclencheurs de Major GC et Full GC varient selon le collecteur.
   Un Full GC peut prendre du temps. Le GC générationnel récupère les objets éphémères dans Young et vise à réduire la fréquence de collecte de Old, mais la fréquence réelle dépend de l’application et du comportement du collecteur.

```mermaid
graph TD;
    subgraph "Young Generation"
    Eden["Eden Space"]
    S0["Survivor 0 (From)"]
    S1["Survivor 1 (To)"]
    end
    subgraph "Old Generation"
    Old["Tenured Space"]
    end
    Eden -- "Minor GC (Survive)" --> S0;
    S0 -- "Minor GC (Survive)" --> S1;
    S1 -- "Age Threshold Reached" --> Old;
```

### Optimisation par la table de cartes (Card Table)

Pour réaliser le GC générationnel, il y avait un autre défi technique. "Si un objet de l'espace Old référence un objet de l'espace Young, comment exécuter en toute sécurité un GC uniquement sur l'espace Young (Minor GC) ?" Si l'on ne faisait que suivre depuis les GC Roots, il faudrait scanner l'ensemble de l'espace Old.

Pour résoudre ce problème, une structure appelée « Card Table » a été introduite. L’ancienne génération est divisée en petites cartes. Une Write Barrier marque une carte comme « Dirty » lors de l’écriture d’une référence de Old vers Young. Un Minor GC examine ces cartes en plus des GC Roots, ce qui évite de parcourir toute l’ancienne génération à chaque fois.

Avec l'apparition des GC générationnels (comme le CMS : Concurrent Mark Sweep), Java allait acquérir une part de marché écrasante dans le domaine des entreprises.

---

## 5. Prise en charge des tas de grande capacité : L'essor du G1GC (Garbage-First GC)

À mesure que les prix de la mémoire ont chuté et que la mémoire installée sur les serveurs est passée de quelques gigaoctets à des dizaines ou des centaines de gigaoctets, l'architecture traditionnelle du GC générationnel a été confrontée à un nouveau mur.
Lorsqu'un Full GC se produit sur un tas de plusieurs dizaines de gigaoctets, même avec un GC concurrent (parallèle) comme le CMS, un STW de plusieurs secondes se produit lors de la résolution de la fragmentation (le compactage).

Pour résoudre ce problème, **G1GC (Garbage-First GC)** a été adopté comme GC par défaut à partir de Java 9.

### Architecture basée sur les régions (Region)

La plus grande caractéristique de G1GC est qu'il a abandonné la division physique de l'immense mémoire continue en espaces "Young" et "Old".
Au lieu de cela, l'ensemble du tas est divisé en milliers de petites zones appelées "Régions (Regions)", de la même taille (généralement 1 Mo à 32 Mo), comme les cases d'un échiquier.

Chaque région assume dynamiquement l'un des rôles : Eden, Survivor ou Old.

### Signification de "Garbage-First" et modèle de prédiction

Le nom "Garbage-First" de G1GC (les déchets d'abord) vient de sa stratégie de collecte.
Grâce au marquage concurrent (le processus de marquage s'exécute en parallèle avec l'application), G1GC calcule en permanence "la quantité d'objets inutilisés (déchets) contenus dans chaque région (si le nombre d'objets vivants est faible)".

Lors du GC, G1GC ne compacte pas tout le tas en une seule fois, mais **"récupère en priorité les régions contenant le plus de déchets, où la récupération est la plus efficace (peu d'objets vivants)"**.

De plus, G1GC a une caractéristique de temps réel souple qui tente de respecter un "temps de pause cible" défini par l'utilisateur (par exemple, 200 millisecondes). Sur la base des données statistiques des GC passés, il utilise des heuristiques pour calculer "combien de régions peuvent être récupérées (copiées) cette fois-ci en moins de 200 millisecondes", et détermine dynamiquement le nombre de régions à récupérer (CSet : Collection Set).



G1GC permet de définir un objectif de pause, mais ne le garantit pas. La durée réelle varie notamment selon l’ensemble des racines, l’ensemble de collecte et l’état du tas.

---

## 6. L'aboutissement des GC modernes : ZGC et Shenandoah ouvrent la voie vers le monde des millisecondes

G1GC a amélioré la collecte sur les grands tas grâce à la sélection de régions et à un objectif de pause, mais il ne supprime pas les pauses et leur durée n’augmente pas simplement en proportion de la taille du tas. Les pauses dépendent du travail de collecte, de l’ensemble des racines et de la charge de l’application. ZGC et Shenandoah visent à exécuter davantage de travail en parallèle afin de les réduire.

ZGC et Shenandoah sont des GC à faible latence qui exécutent une grande partie de leur travail en parallèle de l’application. Le guide Oracle de JDK 24 indique que ZGC n’arrête pas les threads applicatifs pendant plus d’une milliseconde. Le guide OpenJDK de Shenandoah précise que les pauses dépendent surtout du parcours et de la mise à jour de l’ensemble des racines. Ce sont des caractéristiques de performance, pas des garanties d’échéance temps réel strict.

### Relocalisation concurrente (Concurrent Relocation)

Avec un GC compactant qui arrête l’application, le déplacement des objets exige de mettre à jour les références pour éviter que l’application utilise des adresses obsolètes. Les threads applicatifs sont suspendus pendant cette opération ; sinon, ils pourraient accéder à un objet à son ancienne adresse.

ZGC et Shenandoah effectuent une grande partie de la relocalisation des objets et de la mise à jour des références en parallèle de l’application. Cela réduit les pauses sans les supprimer : de brèves pauses peuvent rester nécessaires pour la préparation, le parcours et la mise à jour des racines, ainsi que la coordination des threads.

### La technologie de base de ZGC : Pointers colorés (Colored Pointers) et Barrières de lecture (Load Barriers)

ZGC, développé principalement par Oracle, utilise une technologie révolutionnaire appelée **pointeurs colorés (Colored Pointers)**, qui exploite au maximum les caractéristiques des architectures 64 bits. Depuis JDK 24, ZGC est générationnel ; son mode non générationnel a été supprimé (JEP 490).

Dans les configurations 64 bits prises en charge, le schéma des pointeurs colorés de ZGC utilise 44 bits pour les adresses et permet un espace allant jusqu’à 16 To. La plage utilisable dépend de la JVM et de la plateforme. Le schéma est simplifié.

```
[ Unused ] [ Marked0 ] [ Marked1 ] [ Remapped ] [ Finalizable ] [   Object Address (44 bits)   ]
   ...          1           0           0              0        1010101010101010...
```

Lors du chargement d’une référence d’objet, le code généré par le JIT ou le compilateur applique une barrière de lecture pour examiner les métadonnées du pointeur. Elle utilise des instructions machine ; il ne s’agit pas d’une petite instruction assembleur insérée dynamiquement à chaque lecture du code source.

**Fonctionnement de la barrière de lecture :**
1. Le thread de l'application lit un pointeur.
2. Il vérifie la "couleur (métadonnées)" du pointeur.
3. Si l'objet est "en cours de déplacement par le GC vers un autre endroit (ou déjà déplacé, mais ce pointeur pointe toujours vers l'ancienne adresse)", la barrière de lecture intervient.
4. Elle consulte la "table de transfert (Forwarding Table)" gérée par ZGC et obtient la nouvelle adresse correcte.
5. Le pointeur lui-même est réécrit avec la nouvelle adresse (auto-réparation / Self-Healing), et l'objet à la nouvelle adresse est renvoyé à l'application.

Grâce à ce mécanisme d’auto-réparation, les threads applicatifs peuvent accéder au bon objet pendant que les threads GC le déplacent. Selon le guide Oracle, les pauses de ZGC ne dépendent pas de la taille du tas ; cela ne signifie pas qu’elles sont identiques quelle que soit cette taille. Le traitement des racines et la charge ont aussi un effet. Le guide OpenJDK de Shenandoah indique également que le parcours et la mise à jour des racines déterminent largement ses pauses.

### La technologie de base de Shenandoah : Pointeur Brooks (Brooks Pointers)

Shenandoah GC, développé principalement par Red Hat, réalise également une relocalisation concurrente, mais avec une approche différente.

Shenandoah place un pointeur de transfert, appelé **pointeur Brooks (Brooks Pointer)**, devant la zone d'en-tête de tous les objets.
En temps normal, ce pointeur pointe vers "lui-même". Cependant, lorsque le GC commence à copier un objet vers une nouvelle zone, le pointeur Brooks de l'ancien objet est modifié atomiquement pour pointer vers "l'adresse du nouvel objet".

Lorsque l'application lit ou écrit un objet, elle passe toujours par ce pointeur Brooks (barrière de lecture / barrière d'écriture). Ainsi, même si l'objet est en cours de déplacement, l'accès est redirigé de manière transparente vers le nouvel objet.

---

## Conclusion : L'avenir de la gestion de la mémoire

Depuis l'ère du chaos avec `malloc/free` en langage C, la naissance du Mark & Sweep avec LISP, les GC générationnels qui ont soutenu les entreprises, G1GC pour maîtriser les tas géants, jusqu'aux ZGC et Shenandoah offrant une latence extrêmement faible.

L’histoire du ramasse-miettes reflète aussi les efforts pour maîtriser la complexité des logiciels. Les GC modernes s’appuient sur les progrès matériels et algorithmiques pour exécuter une grande partie du travail en parallèle et garder les pauses courtes. De brèves pauses peuvent encore être nécessaires pour traiter les racines et coordonner les threads ; parler d’un GC entièrement concurrent et sans pause serait donc inexact.

D'autres approches telles que la gestion statique de la mémoire par un "modèle de propriété à la compilation" (comme en Rust) gagnent également en importance. Cependant, pour les applications à grande échelle traitant des graphes d'objets dynamiques et complexes, le Garbage Collection continuera d'être une infrastructure indispensable.
Pourquoi ne pas prendre de temps en temps un moment pour penser aux algorithmes GC, qui gèrent silencieusement mais avec une incroyable virtuosité la mémoire en arrière-plan ?

---
*References: [McCarthy's 1960 Lisp paper](https://www-formal.stanford.edu/jmc/recursive/), [Go GC guide](https://go.dev/doc/gc-guide), [V8 GC article](https://v8.dev/blog/trash-talk), [Oracle JDK 24 ZGC guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [OpenJDK Shenandoah performance guidelines](https://wiki.openjdk.org/display/shenandoah/Main), [JEP 333](https://openjdk.org/jeps/333), [JEP 189](https://openjdk.org/jeps/189), [JEP 439](https://openjdk.org/jeps/439), and [JEP 490](https://openjdk.org/jeps/490).*

---
title: "Pourquoi les anciennes consoles peuvent être recréées par logiciel : Architecture des émulateurs — Interpréteurs, JIT Dynarec, Fastmem et précision au cycle"
description: "Une présentation de l’émulation de consoles, des interpréteurs et de la recompilation JIT à la cartographie mémoire et à la synchronisation des puces, en abordant les compromis entre précision, compatibilité et performances."
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-13"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informatique"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---

## 1. Du silicium aux mathématiques : machine de Turing universelle et modélisation par FSM

La NES (1983), la Super Nintendo (1990), la PlayStation 2 (2000) et la GameCube (2001) n'étaient pas des ordinateurs génériques, mais des <strong>assemblages de circuits intégrés sur mesure (ASIC / Custom LSI)</strong>. Aujourd’hui, des émulateurs permettent d’exécuter des logiciels de ces systèmes sur des PC ou des smartphones à processeur x86-64 ou ARM64, parfois avec des options telles qu’une résolution interne plus élevée. La compatibilité et les améliorations disponibles dépendent de l’émulateur et de sa configuration. Cette discipline logicielle est l’<strong>émulation matérielle</strong>.

### 1.1 Machine de Turing universelle

Comment un simple programme informatique peut-il imiter le comportement physique de millions de transistors et d'oscillateurs à quartz d'une architecture étrangère ? Ce miracle repose sur le théorème fondateur de l'informatique démontré par <strong>Alan Turing</strong> en 1936 dans son [article sur les nombres calculables et le problème de la décision](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf) : l’existence de la <strong>machine de Turing universelle (UTM)</strong> :

$$U(\langle M \rangle, x) = M(x)$$

Le résultat sur la machine universelle établit une possibilité théorique : une machine peut simuler une machine de Turing donnée à partir de sa description et de ses entrées. Il ne prouve pas qu’un émulateur particulier modélise correctement tous les comportements matériels pertinents ni qu’il respecte une échéance temps réel. Cela relève de l’ingénierie, des mesures et des tests.

### 1.2 Circuits numériques et machines à états finis

Du point de vue de l'électronique numérique, tout circuit logique synchrone cadencé par une horloge maîtresse (CPU, PPU graphique, APU sonore) se réduit mathématiquement à un <strong>automate fini déterministe (Finite State Machine, FSM)</strong>. Si $S_t \in \mathcal{S}$ représente le vecteur d'état global de toutes les bascules, registres, drapeaux, VRAM et WRAM à l'instant discret $t$, et $I_t \in \mathcal{I}$ le vecteur d'entrée externe, le réseau de portes logiques combinatoires calcule entre les cycles $t$ et $t+1$ deux fonctions mathématiques pures :

$$S_{t+1} = \delta(S_t, I_t), \qquad O_t = \lambda(S_t, I_t)$$

Dans un modèle numérique abstrait, les mêmes fonctions logiques peuvent être réalisées avec les opérations binaires du processeur hôte. Cela décrit le modèle discret et ne prouve pas qu’un émulateur reproduit les temporisations ou effets physiques du matériel.

### 1.3 Simulation, émulation et contraintes de temps réel

Le défi pratique n’est pas seulement la calculabilité : l’émulateur doit aussi avancer assez vite pour respecter les échéances de l’audio et de la vidéo. Pour une estimation simplifiée sur SNES NTSC, on peut prendre une horloge nominale de $21{,}477272\,\text{MHz}$ et $262$ lignes de $1364$ cycles maîtres :

$$f_{\text{frame}} \approx \frac{21\,477\,272\,\text{Hz}}{262 \times 1364} \approx 60{,}1\,\text{Hz}, \quad T_{\text{frame}} \approx 16{,}64\,\text{ms}$$

Ce calcul donne un ordre de grandeur, pas un minutage universel pour toutes les images ou consoles. Dans le matériel réel, plusieurs appareils agissent en parallèle ; l’émulateur doit faire progresser assez vite leur modèle pour maintenir une sortie fluide. La charge, la mise en tampon et l’ordonnancement de l’hôte interviennent aussi.

---

## 2. Fondamentaux de l’émulation CPU : interpréteurs et code threaded

### 2.1 L’interpréteur classique Fetch–Decode–Execute

Une méthode directe consiste à lire l’opcode invité, le décoder puis exécuter son traitement dans une boucle, souvent organisée autour d’un `switch(opcode)`. Cette méthode est simple à déboguer et peut convenir aux petits processeurs ou aux implémentations de référence. Le coût dépend de la fréquence de décodage, de l’accès à l’état invité, du compilateur et de l’hôte.

```c
while (cycles_remaining > 0) {
    uint8_t opcode = read_opcode();
    switch (opcode) {
    case LDA_IMMEDIATE:
        accumulator = read_byte();
        set_zero_and_negative_flags(accumulator);
        cycles_remaining -= 2;
        break;
    /* autres opcodes */
    }
}
```

### 2.2 Prédiction des branches indirectes

Sur un processeur superscalaire, le répartiteur de l’interpréteur peut contenir des branches indirectes dont la destination varie selon l’opcode. Une prédiction incorrecte interrompt le travail spéculatif et peut ralentir l’exécution. L’effet dépend de l’architecture hôte, du compilateur, du code généré et de la séquence d’opcodes ; il n’existe pas de pénalité fixe valable pour tous les processeurs.

### 2.3 Code threaded direct et appels terminaux

Le <strong>code threaded direct</strong> peut placer un point de dispatch à la fin de chaque gestionnaire d’opcode. GCC et Clang proposent notamment l’extension des labels comme valeurs (`&&label` et `goto *table[opcode]`) ; elle n’appartient pas au C portable standard.

```c
/* Schéma abrégé : &&label est une extension de GCC/Clang. */
static void *dispatch[256] = { [0xA9] = &&load_immediate };
#define DISPATCH() goto *dispatch[read_opcode()]
DISPATCH();
load_immediate:
    accumulator = read_byte();
    DISPATCH();
```

Des points de branchement distincts peuvent aider certains prédicteurs, mais le compilateur peut transformer ou regrouper le code et le bénéfice dépend de l’hôte et de la charge. Une autre variante utilise des fonctions par opcode et des appels terminaux ; elle dépend également du compilateur et n’est pas toujours plus rapide. Ces techniques réduisent parfois le coût de dispatch, mais l’interpréteur continue de décoder les instructions invitées à chaque exécution. Voir l’évaluation d’[Ertl et Gregg](https://jilp.org/vol5/v5paper12.pdf).

---

## 3. Traduction binaire dynamique (DBT / JIT Dynarec)

À la différence d’un interpréteur qui redécode chaque instruction à chaque passage, un JIT traduit des parties du code invité en code hôte, puis peut réutiliser les blocs traduits. Dolphin, PCSX2, RPCS3 et d’autres projets utilisent des formes de traduction dynamique ; leurs implémentations et leurs compromis diffèrent.

### 3.1 Pipeline de recompilation JIT

Un pipeline courant repère le code invité, le décode, le convertit éventuellement en représentation intermédiaire (IR), applique des optimisations, alloue les registres, puis émet le code hôte dans un cache. Le répartiteur choisit le bloc à exécuter. La réutilisation évite certains décodages répétés, mais l’analyse, l’émission et la maintenance du cache ont aussi un coût.

```mermaid
flowchart LR
    G["Instructions invitées"] --> D["Décodage et blocs de base"]
    D --> I["IR, par exemple SSA"]
    I --> O["Optimisations"]
    O --> R["Allocation des registres"]
    R --> N["Émission de code hôte"]
    N --> C["Cache et exécution des blocs traduits"]
```

### 3.2 Blocs de base et représentation SSA

Un bloc de base est une suite d’instructions qui possède une entrée et se termine par un transfert de contrôle. Le JIT peut convertir ces blocs en IR. Une forme SSA (Static Single Assignment) attribue une seule définition à chaque valeur, ce qui rend les dépendances explicites et facilite certaines optimisations. Le détail de l’IR varie selon le moteur.

### 3.3 Élimination différée des drapeaux

Certaines architectures invitées mettent à jour des drapeaux arithmétiques après les opérations. Si une instruction suivante remplace ces drapeaux sans les lire, le JIT peut parfois différer leur calcul ou omettre ce travail. Cette optimisation doit conserver exactement les valeurs lorsqu’elles sont observées ; son intérêt dépend du jeu d’instructions et du programme.

Un exemple schématique : si les premières opérations arithmétiques ne sont pas suivies d’une lecture de leurs drapeaux, le JIT peut éviter de calculer ces valeurs intermédiaires. Il doit toutefois produire le drapeau Z utilisé par le branchement final ; la stratégie exacte dépend des instructions invitées et du backend.

```c
r0 = r1 + 4;              /* drapeaux non observés : calcul différable */
r2 = r3 + r0;             /* idem */
r4 = r2 - 1;              /* le branchement suivant lit Z */
if (!zero_flag_for(r4)) goto loop;
```

### 3.4 Allocation des registres et chaînage des blocs

L’allocation des registres associe les valeurs invitées aux registres disponibles sur l’hôte et peut réduire les lectures et écritures dans la structure d’état de l’émulateur. Le chaînage peut relier directement des blocs JIT fréquemment consécutifs pour éviter un retour au répartiteur. Ces optimisations dépendent du backend et doivent préserver les points d’interruption et les autres états observables.

### 3.5 Code automodifiable et cohérence

Un jeu peut charger ou modifier des instructions en mémoire. Si le JIT continue d’exécuter un bloc traduit à partir d’anciennes instructions, le comportement diverge. L’émulateur doit détecter les écritures concernées et invalider ou reconstruire les blocs. Les méthodes comprennent le suivi logiciel des écritures, la protection de pages et des contrôles de validité ; chacune a des coûts et contraintes propres.

---

## 4. Systèmes mémoire et Fastmem

Les adresses d’une console peuvent désigner de la RAM, des miroirs de mémoire, de la ROM, des zones non mappées ou des registres matériels. L’émulateur doit reproduire ce que chaque lecture et écriture provoque. Un registre MMIO, par exemple, peut lancer un transfert DMA ou modifier un périphérique au lieu de stocker simplement une valeur en RAM.

### 4.1 Cartes mémoire et entrées-sorties mappées

Un répartiteur logiciel peut examiner l’adresse invitée et rediriger l’accès vers la région correspondante. Ce modèle facilite la représentation des effets du bus, mais ajoute du travail aux accès fréquents. La carte et les règles varient d’une console à l’autre ; un échec ou une zone non mappée peut aussi déclencher un comportement particulier.

```c
/* Esquisse conceptuelle : ces fonctions représentent le répartiteur du bus. */
switch (memory_region(address)) {
case RAM:  return ram_read(address);
case MMIO: return device_read(address);
case ROM:  return rom_read(address);
default:   return unmapped_read(address);
}
```

### 4.2 Du TLB logiciel à Fastmem

Un TLB logiciel ou une table de pages peut traduire des adresses invitées en adresses hôtes et distinguer les accès à la RAM de ceux aux périphériques. Certaines implémentations de <strong>Fastmem</strong> s’appuient sur la mémoire virtuelle et la MMU de l’hôte pour raccourcir le chemin courant de la RAM ; elles redirigent séparément les accès MMIO et les fautes pertinentes.

Un backend qui réserve une zone d’adresses hôtes compatible avec un mappage direct peut, dans certains cas, émettre un accès natif simple pour la RAM :

```nasm
; Schéma uniquement : base et adresse suivent le mappage choisi.
mov eax, dword ptr [rbx + rdi]
```

Cela ne décrit pas toutes les conceptions de Fastmem ; les accès périphériques et les régions protégées demandent un traitement adapté.

L’organisation exacte dépend du système d’exploitation, de l’architecture hôte et de l’émulateur. Réserver tout l’espace invité, employer des protections de pages ou traiter une faute pour un accès MMIO sont des choix d’implémentation, pas des propriétés universelles. Les miroirs, les permissions, les fautes et l’invalidation doivent être gérés et validés. Fastmem peut réduire le coût de certains accès sans supprimer le travail logiciel ni garantir un gain chiffré fixe.

---

## 5. Concurrence, minutage et précision au cycle : compromis entre fidélité et performances

La recompilation dynamique et Fastmem peuvent aider à réduire certains coûts de traitement sur des consoles 3D. Les consoles 8 et 16 bits posent aussi un autre problème : coordonner finement plusieurs puces et leurs événements.

Dans un [article de 2011 pour Ars Technica](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/), Near (anciennement byuu), développeur de bsnes, rapportait que sa version axée sur la précision demandait environ 2 à 3 GHz de puissance hôte selon le jeu. C’était une observation liée à une implémentation, à une charge et à une époque, pas un minimum universel pour l’émulation au cycle près. Le coût dépend des appareils modélisés, des points de synchronisation, de la cible de fidélité et de l’hôte.

### 5.1 Plusieurs appareils et domaines d’horloge

Une Super Nintendo comprend notamment le CPU principal, les contrôleurs DMA/HDMA, deux processeurs d’image, un sous-système audio et parfois un coprocesseur dans la cartouche. Le CPU et les PPU utilisent l’horloge principale NTSC, nominalement $21.477272\,\text{MHz}$ ; l’audio a un oscillateur distinct, nominalement $24.576\,\text{MHz}$. Ces domaines ne sont pas électriquement synchronisés : l’émulateur doit représenter les horloges et les échanges entre appareils ([notes de minutage SNESdev](https://snes.nesdev.org/wiki/Timing)).

1. Le CPU Ricoh 5A22 (cœur 65C816) utilise des durées de bus variables selon l’instruction et l’adresse : typiquement 6, 8 ou 12 cycles maîtres par cycle de bus.
2. Le DMA/HDMA peut prendre le bus et suspendre le CPU pendant un transfert ou des mises à jour de registres par ligne.
3. Les deux PPU (S-PPU1 et S-PPU2) utilisent une horloge de point à un quart de l’horloge principale, soit environ $5.37\,\text{MHz}$, pour lire les données graphiques et produire l’image.
4. Le SPC700 et le S-DSP du sous-système audio reposent sur un oscillateur distinct ; sa fréquence peut varier légèrement d’une console à l’autre et avec la température.
5. Certaines cartouches ajoutent des coprocesseurs, par exemple le Super FX ou le SA-1. Leur minutage et leurs interactions dépendent de la puce et de la cartouche.

### 5.2 Limites du traitement par ligne de balayage

Pour gagner du temps, des émulateurs anciens regroupaient le travail par ligne : dans un exemple simplifié, le CPU avance de $1364$ cycles maîtres puis le PPU dessine les 256 pixels à partir des valeurs de registres présentes à la fin de la ligne. Beaucoup de lignes NTSC ont cette longueur, mais certaines sont plus courtes et le DMA peut modifier le minutage. Ce traitement par lots réduit les synchronisations, mais peut manquer un changement de registre survenu au milieu d’une ligne.

Le jeu SNES [*Air Strike Patrol*](https://archive.ares-emu.net/near.sh/articles/emulation/state-of-emulation-iii.html) est un exemple documenté : des interruptions minutées modifient brièvement la luminosité pour dessiner l’ombre de l’avion. Un rendu effectué seulement à la fin de la ligne peut manquer ce changement transitoire. D’autres jeux modifient le défilement, la palette ou d’autres registres pendant le balayage ; un minutage inadéquat peut aussi décaler un événement ou un indicateur matériel.



```mermaid
flowchart TD
    subgraph ScanlineBased ["(A) Traitement par ligne : approximation par lots"]
        S1["Le CPU avance par lots, par exemple 1364 cycles maîtres"] --> S2["Le PPU dessine 256 pixels avec l'état final des registres"]
        S2 --> S3["Un changement survenu au milieu de la ligne peut être manqué"]
    end
    subgraph CycleAccurate ["(B) Synchronisation plus fine"]
        C1["Le CPU écrit dans un registre à un point donné"] --> C2["Le PPU rattrape son horloge et traite les pixels jusqu'à ce point"]
        C2 --> C3["Le changement s'applique à la suite de la ligne"]
    end
```

### 5.3 Synchronisation fine, événements et coroutines

Pour reproduire les interactions qui surviennent au milieu d’une ligne, l’émulateur peut coordonner plus finement le CPU, le PPU, le DMA et l’APU. La granularité nécessaire dépend du matériel et de la compatibilité visée ; un minutage fin ne corrige pas automatiquement un modèle erroné ou incomplet.

Une machine à états qui avance chaque appareil à chaque cycle exige de gérer explicitement les états intermédiaires. Des fils d’exécution séparés peuvent ajouter de la coordination sans garantir que chaque synchronisation provoque un basculement de contexte du système. Une autre approche, employée notamment dans bsnes, est le multitâche coopératif en espace utilisateur avec des coroutines ou fibres ; la bibliothèque C [`libco`](https://bsnes.org/articles/cooperative-threading) en est un exemple.

- Chaque appareil peut conserver son propre contexte et sa boucle de traitement.
- Lors d’un accès bus ou d’un événement, l’ordonnanceur compare les horloges locales et peut céder la main à l’appareil qui doit rattraper son retard.
- `co_switch()` change le contexte de coroutine ; les registres sauvegardés et le coût dépendent de l’architecture, de l’ABI, du compilateur et de l’implémentation.
- Une synchronisation par événements ou « rattrapage » peut éviter des basculements inutiles. Les appareils indépendants, comme le sous-système audio SNES, demandent aussi de représenter la relation entre leurs horloges.

Le tableau résume les compromis courants. Vitesse et fidélité dépendent dans chaque cas de l’implémentation, de la charge et de la validation.

| Sous-système | Technique | Principe | Vitesse et charge hôte | Fidélité et compatibilité | Exemples |
| --- | --- | --- | --- | --- | --- |
| CPU | Interpréteur Switch | Décode et exécute une instruction à la fois | Dépend du compilateur, de l’hôte et de la charge | Peut modéliser finement les instructions ; dépend de l’implémentation | Émulateurs 8/16 bits, débogueurs |
| CPU | Code threaded / appels terminaux | Chaque gestionnaire distribue l’opcode suivant | Peut accélérer ou ralentir selon l’hôte | Dépend de l’interpréteur | Certaines implémentations |
| CPU | JIT / Dynarec | Traduit des blocs invités en code hôte réutilisable | Peut réduire les décodages répétés | Demande de valider minutage, SMC et interruptions | Dolphin, PCSX2, RPCS3 |
| OS / coprocesseur | HLE | Remplace certains appels BIOS/OS ou DSP | Peut éviter du travail invité ciblé | Les différences de bas niveau peuvent affecter la compatibilité | PPSSPP, Dolphin, RPCS3 |
| Mémoire | Répartition logicielle / Soft-TLB | Redirige les accès invités vers la région correspondante | Dépend du schéma d’accès | Peut représenter les effets du bus | Émulateurs logiciels |
| Mémoire | Fastmem | Utilise la mémoire virtuelle de l’hôte pour certains accès | Peut raccourcir le chemin courant | Dépend du traitement MMIO, des fautes et invalidations | Dolphin, PCSX2, RPCS3 |
| Synchronisation | Lots par ligne | Regroupe le CPU et le PPU | Réduit les synchronisations | Peut manquer des changements intra-ligne | Certains anciens émulateurs |
| Synchronisation | Cycle fin / rattrapage | Avance les appareils selon des événements ou cycles choisis | Coût variable | Peut viser une grande fidélité, selon modèle et validation | bsnes, higan, Ares, Mesen |

---

## 6. Comportements flottants particuliers, Run-Ahead, FPGA et préservation numérique

L’émulation doit aussi tenir compte de comportements arithmétiques propres au matériel et peut proposer des réglages visant à réduire certaines latences d’entrée.

### 6.1 Comportement flottant de la PlayStation 2

Les processeurs modernes suivent généralement IEEE 754 pour les opérations flottantes courantes, mais le comportement dépend des instructions et du mode d’exécution. Les unités Emotion Engine (EE) et vectorielles VU0/VU1 de la PlayStation 2 diffèrent d’IEEE 754 : certains motifs d’exposant `0xFF`, qui représentent normalement Inf ou NaN, peuvent correspondre à des valeurs finies sur PS2. Les règles de dépassement, de nombres subnormaux et d’arrondi varient selon l’unité et l’instruction. Voir la [référence technique PS2](https://israpps.github.io/ps2tek/) et les [réglages et l’implémentation de PCSX2](https://github.com/PCSX2/pcsx2/blob/master/pcsx2/Config.h).

L’émulateur doit reproduire le comportement de l’instruction invitée plutôt que supposer que l’opération flottante de l’hôte donnera toujours le même résultat. PCSX2 comporte des réglages et des correctifs de compatibilité liés aux unités EE/VU ; leur fonctionnement varie selon les instructions et les chemins d’exécution.

### 6.2 Run-Ahead : réduire le délai interne du jeu

Certains jeux ne reflètent une entrée à l’écran qu’après une ou plusieurs images. Le contrôleur, le système d’exploitation, l’émulateur, la sortie vidéo et l’écran ajoutent aussi leur propre latence. Le délai total dépend du matériel et des réglages ; aucune comparaison fixe en nombre d’images ne vaut pour toutes les configurations.

Le <strong>Run-Ahead</strong>, disponible notamment dans RetroArch, repart d’un état sauvegardé et simule en avance un nombre configuré d’images afin de compenser une partie du délai interne du jeu. L’effet dépend du titre et du réglage ; cette simulation augmente la charge de calcul. Elle ne garantit pas une latence totale entre la manette et l’écran inférieure à celle du matériel d’origine ([guide Run-Ahead de Libretro](https://docs.libretro.com/guides/runahead/)).

Pour un jeu ayant deux images de délai interne ($k=2$), le principe simplifié consiste à restaurer un état antérieur, à injecter la nouvelle entrée, puis à simuler deux images en ignorant les sorties intermédiaires :

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

L’état final peut alors être envoyé à l’affichage. Le procédé peut réduire le temps entre une entrée et l’état de jeu correspondant quand le réglage compense bien le délai interne. Il ne supprime pas les latences du contrôleur, de l’hôte, de la chaîne vidéo ou de l’écran et peut ne pas convenir à un jeu dont l’état n’est pas déterministe lors des reprises.

### 6.3 FPGA et émulation logicielle

Les <strong>FPGA</strong> (Field-Programmable Gate Arrays), utilisés par des projets tels que <strong>MiSTer FPGA</strong> et par des appareils comme Analogue Pocket, offrent une autre manière de reproduire du matériel ancien. Des blocs logiques configurables peuvent exécuter en parallèle des circuits décrits en Verilog ou VHDL ; le résultat et sa fidélité dépendent du cœur conçu et de sa validation.

Un cœur FPGA n’est pas automatiquement identique au matériel d’origine. Les cœurs FPGA comme les émulateurs logiciels implémentent des modèles issus de l’analyse matérielle ; une fonction mal comprise ou omise peut entraîner des différences. Les mesures sur le matériel, l’analyse des circuits et la validation logicielle ou HDL peuvent se compléter.

### 6.4 Préservation numérique

Les ingénieurs et les chercheurs documentent les anciens processeurs et développent des émulateurs pour améliorer la compatibilité, faciliter l’étude et contribuer à la <strong>préservation numérique</strong>. Les composants et les supports peuvent se dégrader : pannes électroniques, rayures ou altérations chimiques des disques, rareté des lecteurs compatibles et des pièces de rechange. Les modes et délais de défaillance varient ; les mesures de préservation comprennent la documentation, des copies vérifiées, des contrôles périodiques et le maintien d’équipements compatibles.

Il n’est pas possible de prédire quand tous les exemplaires d’une console cesseront de fonctionner. L’émulation peut rendre des logiciels utilisables sur d’autres systèmes, mais l’accès à long terme dépend aussi de copies fiables des logiciels, de documentation, d’informations sur les droits et d’outils entretenus.

Comme les partitions aident à étudier et interpréter des œuvres anciennes, les spécifications matérielles et le code source des émulateurs aident à reconstruire et à étudier d’anciens systèmes. Aucun de ces éléments ne décrit à lui seul tous les aspects de l’expérience d’origine ; la préservation repose sur plusieurs ressources et pratiques.

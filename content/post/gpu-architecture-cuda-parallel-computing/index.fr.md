---
title: "Architecture massivement parallèle des GPU et CUDA : SIMT, warps et Tensor Cores"
description: "Comment les SM, l’ordonnancement des warps, les Tensor Cores et la mémoire partagée soutiennent le calcul parallèle sur GPU."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# Architecture massivement parallèle des GPU et CUDA : SIMT, warps et Tensor Cores

La technologie fondamentale qui soutient la science informatique avancée moderne, l'intelligence artificielle, l'apprentissage profond (deep learning) et l'infographie haute définition, c'est le GPU (Graphics Processing Unit). Dans cet article, nous allons examiner en profondeur les aspects physiques et matériels de l'architecture des GPU et de CUDA (Compute Unified Device Architecture), la plateforme de calcul parallèle qui s'exécute dessus. Plutôt que de s'attarder sur la simple grammaire de programmation, nous allons disséquer de manière exhaustive "pourquoi le matériel est conçu ainsi" et "comment il parvient à extraire un débit de calcul extrême", sous l'angle des Streaming Multiprocessors (SM), du modèle d'exécution SIMT, de l'ordonnancement des warps, des Tensor Cores et de la hiérarchie de la mémoire.

## Chapitre 1 : Le point de divergence entre les philosophies de conception du CPU et du GPU

### 1.1 Recherche d'une faible latence vs Recherche d'un débit élevé
Les CPU et les GPU sont souvent conçus avec des compromis différents entre latence et débit. Les CPU tendent à offrir de bonnes performances par thread pour les tâches généralistes, tandis que les GPU visent un débit élevé lorsque de nombreuses opérations peuvent s’exécuter en parallèle. Ce sont des tendances générales : la conception réelle dépend de l’architecture, du produit et de la charge de travail.

Un CPU peut utiliser la prédiction de branchement, l’exécution dans le désordre et des caches pour réduire les effets des dépendances et des attentes mémoire. La taille et la mise en œuvre de ces ressources varient selon les produits, et elles ne garantissent pas à elles seules de meilleures performances mono-thread pour chaque tâche.

Historiquement, les charges graphiques, notamment l’application d’opérations d’ombrage à de nombreux éléments, ont contribué au développement des GPU. Les GPU modernes possèdent aussi des caches et une logique de contrôle. Selon leurs objectifs de conception, ils équilibrent ces ressources avec celles dédiées à l’exécution parallèle ; ils ne se composent pas uniquement d’unités arithmétiques simples.
### 1.2 Répartition de la surface de puce entre le cache, les circuits de contrôle et l'ALU
La manière dont est répartie la surface limitée d'une puce de silicium (die) (le budget en transistors) détermine les différences d'architecture entre les deux.

- **Répartition de la surface du die du CPU** : La part consacrée aux caches et à la logique de contrôle varie selon le CPU. Rien ne permet d’affirmer de façon générale que ces éléments occupent plus de la moitié de tout die de CPU.
- **Répartition de la surface du die du GPU** : Les GPU consacrent une part importante de leur surface aux unités de calcul parallèle des SM, tout en intégrant aussi du cache et de la logique de contrôle. Les proportions varient selon le produit et la génération ; la majeure partie du die n’est donc pas toujours constituée de cœurs CUDA. NVIDIA décrit les GPU comme comprenant des SM, un cache L2 et une DRAM à haut débit ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

Les GPU ne masquent pas la latence mémoire en se passant des caches. Elles utilisent une hiérarchie mémoire qui en comprend et peuvent émettre des instructions d’autres warps prêts pendant qu’un warp attend. La latence masquée dépend des warps résidents disponibles et des dépendances entre instructions ; l’occupation seule ne détermine pas les performances. Voir le [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
## Chapitre 2 : L'essence du modèle d'exécution SIMT

### 2.1 La différence entre SIMD et SIMT
La taxonomie de Flynn (Flynn's taxonomy) sert de classification pour le traitement parallèle, mais le modèle d'exécution des GPU est souvent comparé au SIMD (Single Instruction, Multiple Data). Les instructions d'extension vectorielle des CPU (comme AVX) sont du pur SIMD, traitant simultanément plusieurs données avec une seule instruction (par exemple, 8 nombres à virgule flottante de 32 bits stockés dans un registre de 256 bits). En SIMD, il est très difficile d'effectuer des branchements différents (if-else) pour chaque élément de données. [guide de vectorisation Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

D'autre part, le modèle d'exécution de CUDA proposé par NVIDIA est appelé **SIMT (Single Instruction, Multiple Threads)**. En SIMT, plusieurs "threads" indépendants forment un groupe (appelé "warp", détaillé ci-dessous) et exécutent la même instruction en la partageant. Cependant, contrairement au SIMD, chaque thread en SIMT possède **un état de registre et un compteur d'adresse d'instruction indépendants (dans le modèle de programmation)**. Cela permet au programmeur d'écrire du code comme si chaque thread fonctionnait de manière indépendante. Cette description porte sur le modèle de programmation ; les détails de l’exécution physique peuvent varier selon l’architecture du GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 Le "Warp", l'unité de 32 threads
Le GPU organise l’exécution en warps de 32 threads. Le planificateur choisit un warp prêt et émet une instruction commune pour ses lanes actives. Chaque lane traite ses propres données ; la largeur physique d’exécution et le degré de simultanéité dépendent de l’architecture.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 La pénalité physique de la divergence de warp (Warp Divergence)

Dans le modèle SIMT de CUDA, une instruction commune est émise aux lanes actives d’un warp. Si les lanes d’un warp suivent des branches différentes, les instructions de chaque chemin requis s’exécutent avec les lanes concernées actives et les autres inactives. Le compilateur peut aussi transformer une branche conditionnelle en instructions prédicatives ; la séquence générée dépend donc du code et de l’architecture.

La divergence peut réduire l’utilisation des lanes ou augmenter le nombre d’instructions exécutées. Son impact dépend de la longueur des chemins, des threads participants et des instructions générées ; 32 chemins possibles ne rendent pas nécessairement tout le kernel 32 fois plus lent. Mesurez l’impact par profilage avant d’optimiser. Voir le [guide des bonnes pratiques CUDA de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Chapitre 3 : Anatomie matérielle du Streaming Multiprocessor (SM)

Le GPU est structuré comme un ensemble de nombreux **Streaming Multiprocessors (SM)**. Le SM est le véritable moteur de calcul du GPU. Dans les architectures récentes (ex. Hopper H100), une seule puce GPU intègre plus de 100 SM. Le livre blanc de NVIDIA sur l’architecture H100 indique 132 SM pour le H100 SXM5 et 114 SM pour le H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 La structure du pipeline à l'intérieur du SM
Le nombre et la structure des sous-partitions varient selon les architectures GPU. Les ordonnanceurs de warp et les unités de distribution transmettent les instructions aux unités de calcul.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp Scheduler (ordonnanceur de warp)** : Il sélectionne un warp dont la prochaine instruction est prête et émet cette instruction. Le contexte d’exécution d’un warp reste sur le SM pendant toute sa durée de vie ; le changement de warp ne nécessite donc pas de sauvegarde du contexte en mémoire. Un autre warp éligible peut aider à masquer l’attente, mais cela dépend des warps éligibles et des dépendances entre instructions et n’est pas garanti ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Dispatch Unit (Unité de Dispatch)** : Elle émet les instructions aux warps planifiés.
- **CUDA Cores (INT32 / FP32 / FP64 ALU)** : Les unités qui effectuent les opérations réelles sur les nombres entiers et à virgule flottante.
- **Load/Store Unit (Unité LD/ST)** : En charge de la lecture et de l'écriture en mémoire.
- **Special Function Unit (SFU)** : Matériel dédié au calcul rapide des fonctions transcendantes comme sin, cos, exp et l'inverse.

La structure du pipeline et la latence des instructions dépendent de l’architecture du GPU et du type d’instruction. NVIDIA publie le débit arithmétique par Compute Capability. Émettre des instructions d’autres warps prêts peut aider à masquer la latence, sans garantir que le pipeline soit toujours plein. Voir le [guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 L'immense fichier de registres et la pression sur les registres
Chaque SM possède un fichier de registres qui stocke les valeurs propres aux threads. Sa capacité varie selon l’architecture du GPU et constitue une ressource limitée partagée par les threads résidents sur le SM. Le compilateur détermine l’utilisation des registres par thread, ce qui influe sur le nombre de blocs et de warps pouvant résider simultanément.

Le contexte d’exécution d’un warp, notamment ses compteurs de programme et ses registres, reste sur le SM pendant toute sa durée de vie. Le changement de warp ne nécessite donc pas de sauvegarder puis de restaurer cet état en mémoire. Une consommation accrue de registres par thread peut réduire le nombre de warps résidents simultanément. Si la demande dépasse l’allocation disponible, le compilateur peut transférer des valeurs vers la mémoire locale ; ce trafic supplémentaire peut affecter les performances.
Ici, « locale » désigne la portée logique propre à chaque thread, et non un emplacement physique sur la puce du SM : la mémoire locale se trouve dans la mémoire du périphérique. Le coût d’accès dépend du motif d’accès et de la mise en cache. Voir le [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 La mémoire partagée (Shared Memory) et les conflits de banques
La mémoire partagée est une mémoire sur puce gérée par le programmeur, utilisée pour échanger et réutiliser des données au sein d’un bloc de threads (et, dans les configurations prises en charge, d’un cluster). Sur les GPU concernés, L1 et la mémoire partagée utilisent une ressource unifiée de cache de données ; la capacité disponible et sa répartition dépendent de l’architecture et des paramètres du kernel.

La structure physique de la mémoire partagée est divisée en plusieurs modules indépendants (généralement 32) appelés **banques de mémoire (Memory Banks)**. Les adresses consécutives de 32 bits sont entrelacées (attribuées) sur différentes banques.

Lorsque les accès d’un warp correspondent à des banques différentes, ils peuvent être servis sans sérialisation due à un conflit de banques. Cela ne signifie pas que l’instruction entière s’achève en un cycle ; le comportement dépend de la largeur d’accès, de la forme de la requête et de la génération du GPU.
Lorsque plusieurs threads accèdent à des adresses différentes d’une même banque, les accès sont sérialisés : il y a conflit de banques. L’effet dépend de la requête et du motif d’accès ; le degré de conflit ne correspond pas à un multiplicateur fixe du temps d’accès total. Le padding peut réduire les conflits pour certains motifs, comme la transposition de matrices, mais son utilité doit être vérifiée selon le motif réel et par profilage.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Chapitre 4 : Le pipeline d'opérations de multiplication et d'accumulation (MAC) des Tensor Cores

NVIDIA a introduit les Tensor Cores avec l’architecture Volta pour accélérer les multiplications de matrices prises en charge. Les générations de GPU suivantes ont élargi les types de données et les opérations pris en charge. Les Tensor Cores sont utilisés dans de nombreux workloads d’IA et d’apprentissage profond, mais tous ne les utilisent pas. Voir le [guide de réglage NVIDIA Turing](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 Implémentation matérielle de la multiplication matricielle (MMA)
La multiplication de matrices (GEMM) est une opération courante dans les réseaux neuronaux, notamment avec des matrices de poids et d’activations. Un produit matrice avec accumulation peut s’écrire $D = A \times B + C$, où A et B ont des dimensions compatibles, C est la matrice d’accumulation et D le résultat.

Les Tensor Cores sont des unités spécialisées dans l’accélération des opérations de multiplication-accumulation matricielle (MMA) avec les types et fragments pris en charge. Les formes et types admis dépendent de l’architecture et de l’API. Les dimensions d’un tile ne signifient pas qu’une opération 4×4 ou 16×16 s’achève en un cycle. Voir le [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Les Tensor Cores exécutent des opérations MMA avec du matériel parallèle spécialisé, mais le nombre de multiplicateurs et l’organisation des additionneurs varient selon le produit et la génération. Les accumulateurs MMA sont représentés par des fragments en registres ; il est donc inexact d’affirmer que les résultats intermédiaires ne sont jamais écrits dans les registres. Voir la [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 Le secret de la précision mixte (Mixed-Precision)
Les formats d’entrée, les opérations MMA et les accumulateurs pris en charge par Tensor Core dépendent de la génération du GPU et de l’instruction/API ; ils ne sont pas identiques sur tous les GPU.
FP16 et BF16 sont courants pour l’entraînement. BF16 a le même exposant de 8 bits que FP32 et une mantisse plus courte ; sa plage dynamique est donc plus large que celle de FP16, sans garantir d’éviter la disparition du gradient.
FP8, INT8 et INT4 sont disponibles sur certaines générations et avec certaines instructions. Une précision plus faible peut réduire le volume de données et augmenter le débit théorique, mais la précision obtenue et la vitesse réelle dépendent de la quantification/mise à l’échelle, du modèle et du kernel. Par exemple, les Tensor Cores Hopper acceptent des entrées FP8 avec accumulation FP16 ou FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Chapitre 5 : Hiérarchie de la mémoire CUDA et techniques d'optimisation

Un débit de calcul élevé exige aussi une alimentation efficace en données. La bande passante ou la latence mémoire peut limiter certaines charges, mais la cible d’optimisation dépend du cas. Le profilage permet de repérer le goulot d’étranglement ([guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Les formats d’entrée, les opérations MMA et les accumulateurs pris en charge par Tensor Core dépendent de la génération du GPU et de l’instruction/API ; ils ne sont pas identiques sur tous les GPU.
FP16 et BF16 sont courants pour l’entraînement. BF16 a le même exposant de 8 bits que FP32 et une mantisse plus courte ; sa plage dynamique est donc plus large que celle de FP16, sans garantir d’éviter la disparition du gradient.
FP8, INT8 et INT4 sont disponibles sur certaines générations et avec certaines instructions. Une précision plus faible peut réduire le volume de données et augmenter le débit théorique, mais la précision obtenue et la vitesse réelle dépendent de la quantification/mise à l’échelle, du modèle et du kernel. Par exemple, les Tensor Cores Hopper acceptent des entrées FP8 avec accumulation FP16 ou FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 Accès coalescé à la mémoire globale
La mémoire globale est une DRAM reliée au GPU, par exemple de la HBM ou de la GDDR. La capacité, la bande passante et la latence varient selon le produit et les conditions d’accès ; son accès peut coûter davantage que celui de la mémoire sur puce.

Lorsque plusieurs threads accèdent à des adresses proches, la coalescence est une optimisation importante qui peut réduire le nombre de transactions mémoire. Son applicabilité et son bénéfice dépendent du motif d’accès et du profilage.
La fusion des accès à la mémoire globale dépend de la génération du GPU et du motif d’accès. Le guide actuel de NVIDIA indique qu’à partir de Compute Capability 6.0, un warp lisant 32 valeurs contiguës de 32 bits dans un tableau aligné utilise quatre transactions de 32 octets. Un mauvais alignement ou des threads inactifs peuvent modifier ce nombre ; une transaction unique n’est pas garantie. Voir le [guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Lorsque les accès d’un warp ne peuvent pas être regroupés, davantage de transactions peuvent être nécessaires et le débit utile diminuer. L’effet dépend de l’alignement, du motif d’accès et de la génération du GPU ; il n’existe pas de baisse fixe.

### 5.2 Exemple de code CUDA C++ : Optimisation de la transposition de matrice et mémoire partagée

Voici un exemple de kernel de transposition avec mémoire partagée. Il suppose `TILE_DIM=32`, `BLOCK_ROWS=8`, des dimensions de bloc `(32,8)` et une grille de dimensions `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))` ; le code de lancement côté hôte est omis. Il illustre l’organisation des accès dans une tuile, sans garantir d’accélération. Mesurez-le pour les tailles de matrice et le GPU visés.

```cpp
// Kernel de transposition de matrice optimisé utilisant la mémoire partagée
// Configuration : TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Dans ce schéma de transposition de float 32 bits, la ligne est élargie d'un élément pour éviter les conflits de banques lors des lectures en colonne
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Index global sur la matrice d'entrée (pour la lecture)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Index global sur la matrice de sortie (pour l'écriture)
    // Inverser les coordonnées du bloc pour calculer les indices de sortie dans la tuile transposée.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Lecture de la mémoire globale vers la mémoire partagée (Accès coalescé)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Les threads lisent des adresses contiguës
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Synchronisation pour s'assurer que tous les threads du bloc ont fini de lire
    __syncthreads();

    // 2. Écriture de la mémoire partagée vers la mémoire globale (Accès coalescé)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Lecture depuis la mémoire partagée à partir de la position transposée.
            // Cela vaut pour cette forme de tuile et ce schéma d'accès ; cela ne garantit pas l'absence de conflits dans d'autres schémas.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Il y a 3 points clés dans ce code :
**Lectures d’entrée** : dans chaque ligne de tuile, les lanes adjacentes selon `threadIdx.x` lisent des valeurs float adjacentes. Des lanes peuvent être inactives dans les tuiles de bord ; le nombre de transactions dépend aussi de l’alignement et de la disposition.
**Écritures de sortie** : l’échange des coordonnées de bloc rend les positions de sortie adjacentes selon `threadIdx.x`. Certaines lanes peuvent être inactives aux bords, et le nombre réel de transactions dépend notamment de l’alignement.
**Padding de la mémoire partagée** : le pas de ligne `TILE_DIM+1` évite les conflits de banques pour ce motif de transposition de float 32 bits. Cela vaut pour cette forme de tuile et ce mappage des banques, sans garantir l’absence de conflits pour tout motif.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Hiérarchie de cache et mémoires spéciales
- **Politiques de cache L1/L2** : Les opérateurs de cache PTX sont des indications dont l’effet dépend de l’instruction. `.cg` contourne L1 et met en cache au niveau global (L2 et en dessous), tandis que `.cs` indique un traitement de type streaming ou une éviction prioritaire. Ils n’impliquent pas qu’une donnée utilisée une seule fois contourne L2. Voir les [opérateurs de cache PTX ISA de NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Mémoire texture/surface et mémoire constante** : Les lectures de texture et de surface utilisent le cache texture, optimisé pour la localité spatiale 2D. Un succès du cache réduit la demande de bande passante DRAM, mais ne réduit pas nécessairement la latence de lecture. La mémoire constante peut servir efficacement un warp lorsque ses threads lisent la même adresse ; les requêtes vers des adresses différentes sont séparées et peuvent réduire le débit. Voir le [guide de programmation CUDA de NVIDIA](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Chapitre 6 : L'avenir des GPU à l'ère du Deep Learning

La frontière actuelle de la science informatique ne réside pas seulement dans l'amélioration des performances d'un seul GPU, mais dans la mise à l'échelle (scaling) du système dans son ensemble.

### 6.1 Interconnexion ultra-rapide avec NVLink et NVSwitch
Les poids, les activations et le cache KV d’un grand LLM peuvent dépasser la mémoire d’un seul GPU, selon le modèle, la précision, la taille du lot et la longueur du contexte. Le parallélisme de modèle, par tenseurs ou par pipeline, est un moyen de répartir le travail sur plusieurs GPU. Le volume de communication et la bande passante nécessaire dépendent de la stratégie et de la charge ; toutes les configurations ne requièrent pas des téraoctets par seconde entre GPU.
Les systèmes NVIDIA utilisent NVLink et NVSwitch pour relier les GPU. Les systèmes HGX à huit GPU permettent une communication non bloquante ; le NVLink Switch System de génération H100 a été présenté pour des grappes allant jusqu’à 256 GPU H100. Il s’agit d’un réseau, pas d’un GPU unique. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine et l'écosystème FP8
Transformer Engine fournit des recettes de mise à l’échelle pour la quantification et le calcul FP8, et prend en charge les charges FP8 utilisant les Tensor Cores de Hopper. Les recettes comprennent des méthodes fondées sur les valeurs actuelles du tenseur et une mise à l’échelle différée fondée sur l’historique des valeurs absolues maximales (amax). Les formats pris en charge et les effets sur la précision et la vitesse dépendent de la recette, du modèle et du matériel ; la précision n’est donc pas garantie et les résultats doivent être évalués sur la charge réelle.

### 6.3 Lois d'échelle (Scaling Laws) des clusters GPU et perspectives d'avenir
Les lois d’échelle proposées par OpenAI décrivent des relations empiriques entre la perte des modèles de langage, leur taille, la quantité de données et le calcul d’entraînement. Elles ne garantissent pas qu’une hausse du nombre de paramètres ou du calcul, à elle seule, améliore les capacités sans limite. Les clusters relient de nombreux GPU distincts et les coordonnent au moyen de logiciels distribués ; un cluster ne devient pas littéralement un seul GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Les interconnexions optiques et les optiques intégrées au boîtier sont en cours de développement ; leur adoption et leur calendrier dépendent du produit et de la conception du système. La HBM est une DRAM reliée au GPU, tandis que les caches sur puce occupent un autre niveau de la hiérarchie mémoire. La conception varie selon la génération du produit et la charge de travail. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf) ; [optiques intégrées de NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## 【Réflexion additionnelle】Analyse mathématique de l'ordonnancement et de l'occupancy sur les GPU

La technologie fondamentale qui soutient la science informatique avancée moderne, l'intelligence artificielle, l'apprentissage profond (deep learning) et l'infographie haute définition, c'est le processeur de calcul graphique (Graphics Processing Unit). Dans cet article, nous allons examiner en profondeur les aspects physiques et matériels de l'architecture des processeurs de calcul graphique et de CUDA (Compute Unified Device Architecture), la plateforme de calcul parallèle qui s'exécute dessus. Plutôt que de s'attarder sur la simple grammaire de programmation, nous allons disséquer de manière exhaustive "pourquoi le matériel est conçu ainsi" et "comment il parvient à extraire un débit de calcul extrême", sous l'angle des Streaming Multiprocessors (SM), du modèle d'exécution SIMT, de l'ordonnancement des warps, des Tensor Cores et de la hiérarchie de la mémoire.

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

Le nombre de warps résidents est limité par des ressources comme les registres et la mémoire partagée, ainsi que par les limites de l’architecture. Une occupation plus élevée ne garantit pas de meilleures performances ; son aide à masquer la latence dépend de la charge. Évaluer par des mesures et le [CUDA Best Practices Guide de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy).
## Supplément du Chapitre 1 : Le point de divergence entre les philosophies de conception du processeur de calcul polyvalent et du processeur de calcul graphique

### 1.1 Recherche d'une faible latence vs Recherche d'un débit élevé
Les CPU et les GPU sont souvent conçus avec des compromis différents entre latence et débit. Les CPU tendent à offrir de bonnes performances par thread pour les tâches généralistes, tandis que les GPU visent un débit élevé lorsque de nombreuses opérations peuvent s’exécuter en parallèle. Ce sont des tendances générales : la conception réelle dépend de l’architecture, du produit et de la charge de travail.

Un CPU peut utiliser la prédiction de branchement, l’exécution dans le désordre et des caches pour réduire les effets des dépendances et des attentes mémoire. La taille et la mise en œuvre de ces ressources varient selon les produits, et elles ne garantissent pas à elles seules de meilleures performances mono-thread pour chaque tâche.

Historiquement, les charges graphiques, notamment l’application d’opérations d’ombrage à de nombreux éléments, ont contribué au développement des GPU. Les GPU modernes possèdent aussi des caches et une logique de contrôle. Selon leurs objectifs de conception, ils équilibrent ces ressources avec celles dédiées à l’exécution parallèle ; ils ne se composent pas uniquement d’unités arithmétiques simples.
### 1.2 Répartition de la surface de puce entre le cache, les circuits de contrôle et l'ALU
La manière dont est répartie la surface limitée d'une puce de silicium (die) (le budget en transistors) détermine les différences d'architecture entre les deux.

- **Répartition de la surface du die du CPU** : La part consacrée aux caches et à la logique de contrôle varie selon le CPU. Rien ne permet d’affirmer de façon générale que ces éléments occupent plus de la moitié de tout die de CPU.
- **Répartition de la surface du die du GPU** : Les GPU consacrent une part importante de leur surface aux unités de calcul parallèle des SM, tout en intégrant aussi du cache et de la logique de contrôle. Les proportions varient selon le produit et la génération ; la majeure partie du die n’est donc pas toujours constituée de cœurs CUDA. NVIDIA décrit les GPU comme comprenant des SM, un cache L2 et une DRAM à haut débit ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

Les GPU ne masquent pas la latence mémoire en se passant des caches. Elles utilisent une hiérarchie mémoire qui en comprend et peuvent émettre des instructions d’autres warps prêts pendant qu’un warp attend. La latence masquée dépend des warps résidents disponibles et des dépendances entre instructions ; l’occupation seule ne détermine pas les performances. Voir le [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
## Supplément du Chapitre 2 : L'essence du modèle d'exécution SIMT

### 2.1 La différence entre SIMD et SIMT
La taxonomie de Flynn (Flynn's taxonomy) sert de classification pour le traitement parallèle, mais le modèle d'exécution des GPU est souvent comparé au SIMD (Single Instruction, Multiple Data). Les instructions d'extension vectorielle des CPU (comme AVX) sont du pur SIMD, traitant simultanément plusieurs données avec une seule instruction (par exemple, 8 nombres à virgule flottante de 32 bits stockés dans un registre de 256 bits). En SIMD, il est très difficile d'effectuer des branchements différents (if-else) pour chaque élément de données. [guide de vectorisation Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

D'autre part, le modèle d'exécution de CUDA proposé par NVIDIA est appelé **SIMT (Single Instruction, Multiple Threads)**. En SIMT, plusieurs "threads" indépendants forment un groupe (appelé "warp", détaillé ci-dessous) et exécutent la même instruction en la partageant. Cependant, contrairement au SIMD, chaque thread en SIMT possède **un état de registre et un compteur d'adresse d'instruction indépendants (dans le modèle de programmation)**. Cela permet au programmeur d'écrire du code comme si chaque thread fonctionnait de manière indépendante. Cette description porte sur le modèle de programmation ; les détails de l’exécution physique peuvent varier selon l’architecture du GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 Le "Warp", l'unité de 32 threads
Le GPU organise l’exécution en warps de 32 threads. Le planificateur choisit un warp prêt et émet une instruction commune pour ses lanes actives. Chaque lane traite ses propres données ; la largeur physique d’exécution et le degré de simultanéité dépendent de l’architecture.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 La pénalité physique de la divergence de warp (Warp Divergence)

Dans le modèle SIMT de CUDA, une instruction commune est émise aux lanes actives d’un warp. Si les lanes d’un warp suivent des branches différentes, les instructions de chaque chemin requis s’exécutent avec les lanes concernées actives et les autres inactives. Le compilateur peut aussi transformer une branche conditionnelle en instructions prédicatives ; la séquence générée dépend donc du code et de l’architecture.

La divergence peut réduire l’utilisation des lanes ou augmenter le nombre d’instructions exécutées. Son impact dépend de la longueur des chemins, des threads participants et des instructions générées ; 32 chemins possibles ne rendent pas nécessairement tout le kernel 32 fois plus lent. Mesurez l’impact par profilage avant d’optimiser. Voir le [guide des bonnes pratiques CUDA de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Supplément du Chapitre 3 : Anatomie matérielle du Streaming Multiprocessor (SM)

Le processeur de calcul graphique est structuré comme un ensemble de nombreux **Streaming Multiprocessors (SM)**. Le SM est le véritable moteur de calcul du processeur de calcul graphique. Dans les architectures récentes (ex. Hopper H100), une seule puce (die) de processeur de calcul graphique intègre plus de 100 SM. Le livre blanc de NVIDIA sur l’architecture H100 indique 132 SM pour le H100 SXM5 et 114 SM pour le H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 La structure du pipeline à l'intérieur du SM
Le nombre et la structure des sous-partitions varient selon les architectures GPU. Les ordonnanceurs de warp et les unités de distribution transmettent les instructions aux unités de calcul.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp Scheduler (ordonnanceur de warp)** : Il sélectionne un warp dont la prochaine instruction est prête et émet cette instruction. Le contexte d’exécution d’un warp reste sur le SM pendant toute sa durée de vie ; le changement de warp ne nécessite donc pas de sauvegarde du contexte en mémoire. Un autre warp éligible peut aider à masquer l’attente, mais cela dépend des warps éligibles et des dépendances entre instructions et n’est pas garanti ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Dispatch Unit (Unité de Dispatch)** : Elle émet les instructions aux warps planifiés.
- **CUDA Cores (INT32 / FP32 / FP64 ALU)** : Les unités qui effectuent les opérations réelles sur les nombres entiers et à virgule flottante.
- **Load/Store Unit (Unité LD/ST)** : En charge de la lecture et de l'écriture en mémoire.
- **Special Function Unit (SFU)** : Matériel dédié au calcul rapide des fonctions transcendantes comme sin, cos, exp et l'inverse.

La structure du pipeline et la latence des instructions dépendent de l’architecture du GPU et du type d’instruction. NVIDIA publie le débit arithmétique par Compute Capability. Émettre des instructions d’autres warps prêts peut aider à masquer la latence, sans garantir que le pipeline soit toujours plein. Voir le [guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 L'immense fichier de registres et la pression sur les registres
Chaque SM possède un fichier de registres qui stocke les valeurs propres aux threads. Sa capacité varie selon l’architecture du GPU et constitue une ressource limitée partagée par les threads résidents sur le SM. Le compilateur détermine l’utilisation des registres par thread, ce qui influe sur le nombre de blocs et de warps pouvant résider simultanément.

Le contexte d’exécution d’un warp, notamment ses compteurs de programme et ses registres, reste sur le SM pendant toute sa durée de vie. Le changement de warp ne nécessite donc pas de sauvegarder puis de restaurer cet état en mémoire. Une consommation accrue de registres par thread peut réduire le nombre de warps résidents simultanément. Si la demande dépasse l’allocation disponible, le compilateur peut transférer des valeurs vers la mémoire locale ; ce trafic supplémentaire peut affecter les performances.
Ici, « locale » désigne la portée logique propre à chaque thread, et non un emplacement physique sur la puce du SM : la mémoire locale se trouve dans la mémoire du périphérique. Le coût d’accès dépend du motif d’accès et de la mise en cache. Voir le [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 La mémoire partagée (Shared Memory) et les conflits de banques
La mémoire partagée est une mémoire sur puce gérée par le programmeur, utilisée pour échanger et réutiliser des données au sein d’un bloc de threads (et, dans les configurations prises en charge, d’un cluster). Sur les GPU concernés, L1 et la mémoire partagée utilisent une ressource unifiée de cache de données ; la capacité disponible et sa répartition dépendent de l’architecture et des paramètres du kernel.

La structure physique de la mémoire partagée est divisée en plusieurs modules indépendants (généralement 32) appelés **banques de mémoire (Memory Banks)**. Les adresses consécutives de 32 bits sont entrelacées (attribuées) sur différentes banques.

Lorsque les accès d’un warp correspondent à des banques différentes, ils peuvent être servis sans sérialisation due à un conflit de banques. Cela ne signifie pas que l’instruction entière s’achève en un cycle ; le comportement dépend de la largeur d’accès, de la forme de la requête et de la génération du GPU.
Lorsque plusieurs threads accèdent à des adresses différentes d’une même banque, les accès sont sérialisés : il y a conflit de banques. L’effet dépend de la requête et du motif d’accès ; le degré de conflit ne correspond pas à un multiplicateur fixe du temps d’accès total. Le padding peut réduire les conflits pour certains motifs, comme la transposition de matrices, mais son utilité doit être vérifiée selon le motif réel et par profilage.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Supplément du Chapitre 4 : Le pipeline d'opérations de multiplication et d'accumulation (MAC) des Tensor Cores

NVIDIA a introduit les Tensor Cores avec l’architecture Volta pour accélérer les multiplications de matrices prises en charge. Les générations de GPU suivantes ont élargi les types de données et les opérations pris en charge. Les Tensor Cores sont utilisés dans de nombreux workloads d’IA et d’apprentissage profond, mais tous ne les utilisent pas. Voir le [guide de réglage NVIDIA Turing](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

fond, mais tous ne les utilisent pas. Voir le [guide de réglage NVIDIA Turing](https://docs.nvidia.com/cuda/turing-tuning-guide/).
### 4.1 Implémentation matérielle de la multiplication matricielle (MMA)
La multiplication de matrices (GEMM) est une opération courante dans les réseaux neuronaux, notamment avec des matrices de poids et d’activations. Un produit matrice avec accumulation peut s’écrire $D = A \times B + C$, où A et B ont des dimensions compatibles, C est la matrice d’accumulation et D le résultat.

Les Tensor Cores sont des unités spécialisées dans l’accélération des opérations de multiplication-accumulation matricielle (MMA) avec les types et fragments pris en charge. Les formes et types admis dépendent de l’architecture et de l’API. Les dimensions d’un tile ne signifient pas qu’une opération 4×4 ou 16×16 s’achève en un cycle. Voir le [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Les Tensor Cores exécutent des opérations MMA avec du matériel parallèle spécialisé, mais le nombre de multiplicateurs et l’organisation des additionneurs varient selon le produit et la génération. Les accumulateurs MMA sont représentés par des fragments en registres ; il est donc inexact d’affirmer que les résultats intermédiaires ne sont jamais écrits dans les registres. Voir la [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 Le secret de la précision mixte (Mixed-Precision)
Les formats d’entrée, les opérations MMA et les accumulateurs pris en charge par Tensor Core dépendent de la génération du GPU et de l’instruction/API ; ils ne sont pas identiques sur tous les GPU.
FP16 et BF16 sont courants pour l’entraînement. BF16 a le même exposant de 8 bits que FP32 et une mantisse plus courte ; sa plage dynamique est donc plus large que celle de FP16, sans garantir d’éviter la disparition du gradient.
FP8, INT8 et INT4 sont disponibles sur certaines générations et avec certaines instructions. Une précision plus faible peut réduire le volume de données et augmenter le débit théorique, mais la précision obtenue et la vitesse réelle dépendent de la quantification/mise à l’échelle, du modèle et du kernel. Par exemple, les Tensor Cores Hopper acceptent des entrées FP8 avec accumulation FP16 ou FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Supplément du Chapitre 5 : Hiérarchie de la mémoire CUDA et techniques d'optimisation

Un débit de calcul élevé exige aussi une alimentation efficace en données. La bande passante ou la latence mémoire peut limiter certaines charges, mais la cible d’optimisation dépend du cas. Le profilage permet de repérer le goulot d’étranglement ([guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 Accès coalescé à la mémoire globale
La mémoire globale est une DRAM reliée au GPU, par exemple de la HBM ou de la GDDR. La capacité, la bande passante et la latence varient selon le produit et les conditions d’accès ; son accès peut coûter davantage que celui de la mémoire sur puce.

Lorsque plusieurs threads accèdent à des adresses proches, la coalescence est une optimisation importante qui peut réduire le nombre de transactions mémoire. Son applicabilité et son bénéfice dépendent du motif d’accès et du profilage.
La fusion des accès à la mémoire globale dépend de la génération du GPU et du motif d’accès. Le guide actuel de NVIDIA indique qu’à partir de Compute Capability 6.0, un warp lisant 32 valeurs contiguës de 32 bits dans un tableau aligné utilise quatre transactions de 32 octets. Un mauvais alignement ou des threads inactifs peuvent modifier ce nombre ; une transaction unique n’est pas garantie. Voir le [guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Lorsque les accès d’un warp ne peuvent pas être regroupés, davantage de transactions peuvent être nécessaires et le débit utile diminuer. L’effet dépend de l’alignement, du motif d’accès et de la génération du GPU ; il n’existe pas de baisse fixe.

### 5.2 Exemple de code CUDA C++ : Optimisation de la transposition de matrice et mémoire partagée

Voici un exemple de kernel de transposition avec mémoire partagée. Il suppose `TILE_DIM=32`, `BLOCK_ROWS=8`, des dimensions de bloc `(32,8)` et une grille de dimensions `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))` ; le code de lancement côté hôte est omis. Il illustre l’organisation des accès dans une tuile, sans garantir d’accélération. Mesurez-le pour les tailles de matrice et le GPU visés.

```cpp
// Kernel de transposition de matrice optimisé utilisant la mémoire partagée
// Configuration : TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Dans ce schéma de transposition de float 32 bits, la ligne est élargie d'un élément pour éviter les conflits de banques lors des lectures en colonne
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Index global sur la matrice d'entrée (pour la lecture)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Index global sur la matrice de sortie (pour l'écriture)
    // Inverser les coordonnées du bloc pour calculer les indices de sortie dans la tuile transposée.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Lecture de la mémoire globale vers la mémoire partagée (Accès coalescé)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Les threads lisent des adresses contiguës
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Synchronisation pour s'assurer que tous les threads du bloc ont fini de lire
    __syncthreads();

    // 2. Écriture de la mémoire partagée vers la mémoire globale (Accès coalescé)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Lecture depuis la mémoire partagée à partir de la position transposée.
            // Cela vaut pour cette forme de tuile et ce schéma d'accès ; cela ne garantit pas l'absence de conflits dans d'autres schémas.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Il y a 3 points clés dans ce code :
**Lectures d’entrée** : dans chaque ligne de tuile, les lanes adjacentes selon `threadIdx.x` lisent des valeurs float adjacentes. Des lanes peuvent être inactives dans les tuiles de bord ; le nombre de transactions dépend aussi de l’alignement et de la disposition.
**Écritures de sortie** : l’échange des coordonnées de bloc rend les positions de sortie adjacentes selon `threadIdx.x`. Certaines lanes peuvent être inactives aux bords, et le nombre réel de transactions dépend notamment de l’alignement.
**Padding de la mémoire partagée** : le pas de ligne `TILE_DIM+1` évite les conflits de banques pour ce motif de transposition de float 32 bits. Cela vaut pour cette forme de tuile et ce mappage des banques, sans garantir l’absence de conflits pour tout motif.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Hiérarchie de cache et mémoires spéciales
- **Politiques de cache L1/L2** : Les opérateurs de cache PTX sont des indications dont l’effet dépend de l’instruction. `.cg` contourne L1 et met en cache au niveau global (L2 et en dessous), tandis que `.cs` indique un traitement de type streaming ou une éviction prioritaire. Ils n’impliquent pas qu’une donnée utilisée une seule fois contourne L2. Voir les [opérateurs de cache PTX ISA de NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Mémoire texture/surface et mémoire constante** : Les lectures de texture et de surface utilisent le cache texture, optimisé pour la localité spatiale 2D. Un succès du cache réduit la demande de bande passante DRAM, mais ne réduit pas nécessairement la latence de lecture. La mémoire constante peut servir efficacement un warp lorsque ses threads lisent la même adresse ; les requêtes vers des adresses différentes sont séparées et peuvent réduire le débit. Voir le [guide de programmation CUDA de NVIDIA](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Supplément du Chapitre 6 : L'avenir des processeurs de calcul graphiques à l'ère du Deep Learning

La frontière actuelle de la science informatique ne réside pas seulement dans l'amélioration des performances d'un seul processeur de calcul graphique, mais dans la mise à l'échelle (scaling) du système dans son ensemble.

### 6.1 Interconnexion ultra-rapide avec NVLink et NVSwitch
Les poids, les activations et le cache KV d’un grand LLM peuvent dépasser la mémoire d’un seul GPU, selon le modèle, la précision, la taille du lot et la longueur du contexte. Le parallélisme de modèle, par tenseurs ou par pipeline, est un moyen de répartir le travail sur plusieurs GPU. Le volume de communication et la bande passante nécessaire dépendent de la stratégie et de la charge ; toutes les configurations ne requièrent pas des téraoctets par seconde entre GPU.
Les systèmes NVIDIA utilisent NVLink et NVSwitch pour relier les GPU. Les systèmes HGX à huit GPU permettent une communication non bloquante ; le NVLink Switch System de génération H100 a été présenté pour des grappes allant jusqu’à 256 GPU H100. Il s’agit d’un réseau, pas d’un GPU unique. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine et l'écosystème FP8
Transformer Engine fournit des recettes de mise à l’échelle pour la quantification et le calcul FP8, et prend en charge les charges FP8 utilisant les Tensor Cores de Hopper. Les recettes comprennent des méthodes fondées sur les valeurs actuelles du tenseur et une mise à l’échelle différée fondée sur l’historique des valeurs absolues maximales (amax). Les formats pris en charge et les effets sur la précision et la vitesse dépendent de la recette, du modèle et du matériel ; la précision n’est donc pas garantie et les résultats doivent être évalués sur la charge réelle.

### 6.3 Lois d'échelle (Scaling Laws) des clusters de processeurs de calcul graphiques et perspectives d'avenir
Les lois d’échelle proposées par OpenAI décrivent des relations empiriques entre la perte des modèles de langage, leur taille, la quantité de données et le calcul d’entraînement. Elles ne garantissent pas qu’une hausse du nombre de paramètres ou du calcul, à elle seule, améliore les capacités sans limite. Les clusters relient de nombreux GPU distincts et les coordonnent au moyen de logiciels distribués ; un cluster ne devient pas littéralement un seul GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Les interconnexions optiques et les optiques intégrées au boîtier sont en cours de développement ; leur adoption et leur calendrier dépendent du produit et de la conception du système. La HBM est une DRAM reliée au GPU, tandis que les caches sur puce occupent un autre niveau de la hiérarchie mémoire. La conception varie selon la génération du produit et la charge de travail. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf) ; [optiques intégrées de NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Glossaire des termes techniques (Glossary)

- **SM (Streaming Multiprocessor)** : Unité d’exécution majeure du GPU. Elle planifie les warps et comprend des pipelines d’exécution ainsi que des ressources comme les registres et la mémoire partagée ; elle n’équivaut pas individuellement à un cœur CPU.
- **SIMT (Single Instruction, Multiple Threads)** : Modèle d'exécution spécifique au GPU où tous les threads d'un warp partagent la même instruction tout en effectuant des calculs sur des données indépendantes.
- **Warp** : Un ensemble de 32 threads. L'unité minimale d'ordonnancement matériel et d'émission d'instructions.
- **Warp Divergence (Divergence de warp)** : Phénomène où les conditions de branchement diffèrent entre les threads d'un warp, entraînant une sérialisation des chemins d'exécution et une baisse du débit.
- **Tensor Core (Cœur Tenseur)** : Unité d’exécution qui accélère les opérations de multiplication-accumulation matricielle (MMA) prises en charge. Les formats, formes de matrices et performances varient selon la génération du GPU et l’API.
- **Accès coalescé (Coalesced Access)** : Le matériel regroupe les requêtes proches en mémoire globale des threads d’un warp afin de réduire le nombre de transactions. Leur taille et leur nombre dépendent de la génération du GPU, du motif d’accès et de l’alignement ; il n’y a pas toujours une transaction unique ([guide CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (Mémoire partagée)** : Mémoire sur puce gérée par le programmeur pour échanger et réutiliser des données dans un bloc de threads (ou un cluster dans les configurations prises en charge). Le partage des ressources avec L1 dépend de l’architecture.
- **Bank Conflict (Conflit de banques)** : Pénalité dans la mémoire partagée où plusieurs threads accèdent simultanément à des adresses différentes de la même banque, entraînant une sérialisation de l'accès.
- **Occupancy (Taux d'occupation)** : Rapport entre le nombre de warps résidents sur un SM pendant un kernel et le maximum matériel. Une occupancy plus élevée peut aider à masquer la latence, mais ne détermine pas à elle seule les performances.
- **Register Spilling (Débordement de registres)** : Le compilateur place des valeurs propres aux threads dans la mémoire locale lorsque la demande de registres ou les limites de ressources l’exigent. Le trafic mémoire supplémentaire peut affecter les performances.

## Références et liste de lecture recommandée

1. **NVIDIA CUDA C++ Programming Guide**: Référence officielle sur l’exécution, la mémoire et les fonctionnalités de programmation CUDA ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Ressource officielle de NVIDIA sur les SM Hopper, Tensor Cores, FP8 et Transformer Engine. Ces détails sont propres à une génération et à un produit ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Rapport étudiant la microarchitecture Volta par microbenchmarks et analyse des instructions. Les résultats portent sur la configuration testée et ne s’appliquent pas directement aux générations ultérieures ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

Bien que certaines des connaissances architecturales expliquées dans cet article puissent devenir obsolètes avec l'évolution du matériel, le principe physique fondamental de "maximiser la bande passante, extraire le parallélisme et masquer la latence" continuera de perdurer comme une vérité universelle de l'informatique.

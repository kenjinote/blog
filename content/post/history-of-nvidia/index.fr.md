---
title: "Histoire de NVIDIA : de la 3D au cœur de l’IA"
description: "Comment un fabricant de puces graphiques est devenu un moteur de la révolution moderne de l’IA"
slug: "history-of-nvidia"
date: "2026-09-23T01:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "business"
tags:
    - "nvidia"
    - "gpu"
    - "ai"
    - "history"
    - "jensen-huang"
---

Il est difficile de passer une journée dans le secteur technologique sans entendre parler de NVIDIA. Ces dernières années, la diffusion rapide de l’IA générative, notamment ChatGPT, a fait de ses processeurs un élément essentiel de l’infrastructure informatique qui alimente l’IA. NVIDIA est devenue l’une des entreprises technologiques les mieux valorisées au monde.

NVIDIA n’a pas commencé comme une entreprise d’IA. À l’origine, elle concevait des puces capables d’afficher plus rapidement les graphismes 3D des jeux sur PC. Comment un fabricant de puces graphiques est-il devenu un fournisseur central de l’infrastructure mondiale de l’IA ? Cet article retrace son parcours mouvementé et innovant, de sa fondation en 1993 à aujourd’hui.

## 1. Les débuts chez Denny’s et l’aube de la 3D (1993–1999)

L’histoire de NVIDIA commence en 1993, dans une banquette du restaurant Denny’s à San José, en Californie. Jensen Huang, ingénieur chez LSI Logic né à Taïwan, et les ingénieurs de Sun Microsystems Chris Malachowsky et Curtis Priem étaient convaincus que les graphismes seraient au cœur de la prochaine génération informatique. Ils fondent l’entreprise autour de cette idée.

À l’époque, les PC passaient des interfaces en mode texte aux interfaces graphiques (GUI), et les jeux 3D restaient un marché de niche. Le premier produit de NVIDIA, la puce multimédia NV1, est un échec commercial. Elle repose sur une norme propriétaire incompatible avec DirectX, la norme défendue par Microsoft.

Menacée de faillite et contrainte de licencier du personnel, NVIDIA change de stratégie. La compatibilité avec DirectX devient prioritaire et l’entreprise adopte un cycle de développement particulièrement rapide : elle vise une nouvelle puce tous les six mois, soit environ deux fois plus vite que ses concurrents. Cette approche porte ses fruits : la RIVA 128, lancée en 1997, connaît un grand succès grâce à ses performances.

En 1999, NVIDIA lance la GeForce 256, qu’elle définit comme le premier « GPU » (processeur graphique) au monde. Cette puce prend en charge en matériel spécialisé des calculs graphiques complexes, comme la transformation et l’éclairage (T&L), auparavant réalisés par le CPU en logiciel. Elle contribue à transformer le jeu sur PC et propulse NVIDIA parmi les leaders du secteur.

## 2. Un pari majeur : CUDA et le calcul généraliste sur GPU (2006)

Au début des années 2000, NVIDIA progresse tout en affrontant ATI — rachetée plus tard par AMD — dans une vive concurrence sur le marché graphique. Mais Jensen Huang, son PDG, voit déjà au-delà des graphismes de jeu.

Un GPU peut faire fonctionner en parallèle des milliers de petits cœurs de calcul et traiter de grandes quantités de données. Huang et son équipe se demandent si cette architecture pourrait servir au calcul scientifique, aux simulations météorologiques, à la modélisation financière et à d’autres tâches qui ne consistent pas à dessiner des pixels. De cette idée naît CUDA (Compute Unified Device Architecture), une plateforme de développement pour le calcul généraliste sur GPU, ou GPGPU.

À l’annonce de CUDA en 2006, les analystes de Wall Street et les investisseurs critiquent fortement la décision. La prise en charge de CUDA exige des puces de plus grande surface, renchérit la fabrication et réduit les marges. Au départ, presque aucun développeur ne programme pour la plateforme. Pendant plusieurs années, le cours de NVIDIA reste faible et les critiques s’interrogent sur ces investissements dans un environnement logiciel presque inutilisé.

Huang reste pourtant convaincu que le calcul parallèle des GPU transformera un jour l’informatique. NVIDIA continue d’investir dans CUDA et dans la formation au sein des universités et d’autres établissements. Cet engagement patient devient l’un des paris les plus déterminants de l’histoire de l’entreprise.

## 3. La percée du deep learning : ImageNet et AlexNet (2012)

Le potentiel de CUDA apparaît au grand jour en 2012. Lors d’ImageNet, une compétition internationale qui mesure la précision de la reconnaissance d’images, AlexNet, un modèle d’IA conçu par une équipe dirigée par Geoffrey Hinton, professeur à l’université de Toronto, gagne avec une avance écrasante.

AlexNet se distingue non seulement par le recours au deep learning, une technique inspirée des réseaux neuronaux du cerveau humain, mais aussi par son entraînement. L’équipe utilise deux GPU de jeu NVIDIA GeForce GTX 580 et traite les nombreux paramètres du modèle pendant plusieurs jours.

L’entraînement du deep learning exige de répéter en parallèle d’immenses quantités d’opérations matricielles, des millions, voire des milliards de fois. Cette tâche convient mal aux CPU, performants dans les opérations séquentielles, mais parfaitement aux GPU, spécialisés dans le parallélisme. Le résultat démontre que les GPU commerciaux de NVIDIA peuvent entraîner des modèles d’IA beaucoup plus rapidement et à moindre coût que des mois de calcul sur des superordinateurs.

Après ce tournant, parfois appelé le « Big Bang de l’IA », des chercheurs du monde entier commencent à acheter des GPU NVIDIA. L’entreprise comprend rapidement le changement et réoriente investissements et ingénierie des graphismes vers le matériel et les logiciels d’IA.

## 4. Le cœur de l’IA : centres de données et écosystème défensif

La recherche en IA sort des laboratoires universitaires et devient une course entre les grandes entreprises technologiques. Google, Amazon, Microsoft, [Meta](/fr/p/history-of-meta-facebook/) (anciennement [Facebook](/fr/p/history-of-meta-facebook/)) et d’autres commencent à installer des dizaines de milliers de GPU NVIDIA dans leurs centres de données pour leurs services cloud et leurs développements internes en IA.

Les investissements de longue date dans CUDA deviennent un atout majeur. NVIDIA vend plus que des puces : elle fournit aussi gratuitement des bibliothèques optimisées pour le deep learning, comme cuDNN. CUDA devient le standard de facto du développement de l’IA.

Des frameworks majeurs comme TensorFlow et PyTorch sont conçus pour utiliser CUDA. Il se crée ainsi un puissant écosystème — et une forte barrière économique à l’entrée — autour des GPU NVIDIA et de CUDA. Pour de nombreuses équipes, développer une IA de pointe sans cette combinaison devient difficile.

NVIDIA lance aussi des architectures successives dotées de Tensor Cores spécialisés dans l’IA, notamment Volta, Ampere et Hopper. L’A100, annoncée en 2020, puis la H100, annoncée en 2022, deviennent des composants emblématiques de l’infrastructure d’IA des centres de données du monde entier.

## 5. ChatGPT et l’ascension vers la première capitalisation boursière mondiale (2022–aujourd’hui)

Quand OpenAI présente ChatGPT au public en novembre 2022, l’IA entre dans une nouvelle phase : celle de l’IA générative. Le système peut produire des textes naturels, écrire du code et effectuer des raisonnements logiques, ce qui bouleverse de nombreux secteurs.

Des GPU NVIDIA servent également à entraîner et à exécuter les immenses [grands modèles de langage](/fr/p/large-language-models-llm-transformer-prompt-engineering/) à l’origine de ChatGPT et d’autres systèmes. Le superordinateur que Microsoft a construit pour OpenAI comprend des dizaines de milliers de GPU NVIDIA. L’essor de l’IA générative transforme l’accès à ces puces en enjeu stratégique et concurrentiel pour les entreprises et les États. Elon Musk résume l’intensité de la ruée en disant qu’il est « plus difficile d’obtenir des GPU que des drogues ».

Les revenus et les bénéfices de l’activité centres de données de NVIDIA progressent alors à un rythme exceptionnel pour une entreprise de cette taille. Son chiffre d’affaires trimestriel est multiplié d’une année sur l’autre et sa capitalisation boursière dépasse 1 000 milliards de dollars en 2023. En 2024, NVIDIA dépasse Apple et Microsoft et devient temporairement l’entreprise cotée la plus valorisée au monde.

## 6. Au-delà du matériel : une entreprise de plateformes

Aujourd’hui, NVIDIA dépasse largement le cadre du fabricant de GPU. Elle conçoit les CPU serveur Grace, fournit la technologie réseau InfiniBand après le rachat de Mellanox et commercialise des systèmes complets comme DGX. Elle est devenue une entreprise de calcul à l’échelle des centres de données, qui intègre matériel et logiciel dans des systèmes entiers.

NVIDIA se développe aussi dans d’autres domaines : Omniverse, une plateforme de jumeaux numériques qui simule des environnements physiques dans des espaces virtuels ; NVIDIA DRIVE, la plateforme informatique adoptée par des constructeurs automobiles pour la conduite autonome ; et des systèmes d’IA spécialisés dans la découverte de médicaments et la modélisation climatique.

Lors de ses conférences, Jensen Huang décrit l’IA générative comme une nouvelle révolution industrielle et NVIDIA comme le fournisseur des « usines d’IA » qui l’alimentent. De même que l’électricité faisait fonctionner les usines, l’« intelligence » produite par les centres de données devient une nouvelle source d’activité économique.

## Conclusion : la récompense de la vision et de la conviction

NVIDIA commence par lutter pour survivre sur le marché de niche des graphismes 3D, dans une banquette de Denny’s. Son succès actuel n’est pas le fruit du hasard.

Jensen Huang croit plus tôt que beaucoup au potentiel du calcul parallèle et continue d’investir massivement dans CUDA malgré les critiques des actionnaires. Lorsque le deep learning décolle, NVIDIA en comprend l’importance et réoriente rapidement l’entreprise vers l’IA. La vision, la persévérance et la rapidité d’exécution de Huang transforment NVIDIA, fabricant discret de puces pour le jeu, en [cœur de l’IA](/fr/p/technology-deep-learning/).

Les transformations que l’IA apportera à la société et aux entreprises dépendront en partie de la puissance de calcul des GPU et de la plateforme logicielle construite par NVIDIA. Le monde observe la prochaine étape de ce leader technologique.

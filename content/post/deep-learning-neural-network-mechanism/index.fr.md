---
title: "Comment fonctionne l'apprentissage profond : apprentissage et représentations des réseaux neuronaux"
description: "Introduction à l’apprentissage des réseaux neuronaux, à leurs principales architectures et à leurs besoins en calcul, du perceptron aux Transformers."
date: 2026-10-02T02:39:59+09:00
lastmod: "2026-12-02T00:00:00+09:00"
slug: "deep-learning-neural-network-mechanism"
categories: ["technology", "ai"]
tags: ["tech", "deep-learning", "ai", "machine-learning"]
image: "eyecatch.jpg"
---

## Introduction : Interprétation mécaniste de l'intelligence

Le cerveau humain contiendrait environ 86 milliards de neurones. Si les réseaux de neurones artificiels empruntent à la biologie certains noms et certaines idées, ils ne simulent pas fidèlement les signaux électriques ni l’apprentissage du cerveau. L’apprentissage profond moderne optimise plutôt des fonctions paramétrées pour des tâches définies à partir de données et apprend des représentations utiles qui relient entrées et sorties.

Cet article explique comment les réseaux de neurones apprennent des représentations à partir de données, du perceptron aux modèles Transformer, et présente leur contexte historique, mathématique, technique et économique.

## Chapitre 1 : Contexte historique et aube des réseaux de neurones

### La naissance et les limites du Perceptron

L'histoire des réseaux de neurones artificiels remonte au « Perceptron » proposé par Frank Rosenblatt en 1957. Le Perceptron était un classificateur linéaire très simple qui pondérait plusieurs entrées et ne s'activait (sortie de 1) que lorsque leur somme dépassait un certain seuil. Il s'agissait du premier modèle mathématique imitant le comportement d'un neurone biologique, et à l'époque, on s'attendait même à ce qu'il « apprenne par lui-même, et un jour, marche, parle et se reproduise ».

Cependant, un perceptron monocouche ne peut pas représenter les problèmes non séparables linéairement, comme XOR (OU exclusif). Dans leur livre *Perceptrons* (1969), Minsky et Papert ont analysé mathématiquement ce type de limite. Attribuer à ce seul ouvrage la stagnation de la recherche sur les réseaux de neurones serait réducteur : le financement, les capacités de calcul et d’autres facteurs ont également joué un rôle.

### La rétropropagation et la percée du multicouche

La rétropropagation, qui utilise la règle de la chaîne pour calculer à rebours les gradients de l’erreur, a joué un rôle important dans l’entraînement des réseaux multicouches. Des idées apparentées existaient auparavant, mais Rumelhart, Hinton, Williams et d’autres en ont montré l’efficacité pour l’apprentissage et l’ont contribué à la populariser dans les années 1980. Les réseaux avec couches cachées peuvent représenter des fonctions non linéaires plus complexes que les modèles monocouches ; la pratique de l’apprentissage profond a aussi nécessité des progrès dans les données, le calcul, l’initialisation et l’optimisation.

Grâce à cela, les réseaux ont acquis une puissance d'expression non linéaire, rendant possible la reconnaissance de formes complexes. Cependant, en raison de la puissance de calcul des ordinateurs de l'époque et d'obstacles tels que le problème de la disparition du gradient (un phénomène où le signal d'apprentissage s'atténue lorsque les couches s'approfondissent), il a fallu attendre plusieurs décennies et l'évolution du matériel pour réaliser un véritable apprentissage « profond » (Deep).

## Chapitre 2 : Fondements mathématiques et physiques de l'apprentissage profond

### Fonctions d'activation et introduction de la non-linéarité

La non-linéarité est essentielle pour représenter des relations complexes avec un réseau neuronal. De nombreuses tâches portant sur des images, de l’audio ou du langage sont difficiles à classifier ou à prédire avec une seule transformation linéaire. Les fonctions d’activation placées entre les couches apportent au réseau une capacité de représentation non linéaire.

Dans le passé, les fonctions sigmoïde et tanh étaient dominantes, mais elles avaient l'inconvénient de provoquer facilement le problème de la disparition du gradient. Dans l'apprentissage profond moderne, la ReLU (Rectified Linear Unit) et ses variantes sont principalement utilisées.

$$ f(x) = \max(0, x) $$

La ReLU est simple à calculer et son gradient est conservé pour les entrées positives, ce qui peut faciliter l’optimisation des réseaux profonds par rapport aux fonctions sigmoïdes. Elle ne supprime ni la disparition du gradient ni les autres difficultés d’entraînement.

### Fonction de perte et descente de gradient : Exploration du paysage énergétique

L'entraînement d'un modèle est essentiellement un problème d'optimisation consistant à trouver les paramètres (poids et biais) qui minimisent la « Fonction de perte (Loss Function) ». D'un point de vue physique, cela peut être comparé au processus d'une balle dévalant vers la vallée la plus basse (solution optimale) dans un « Paysage énergétique (Energy Landscape) » vaste et multidimensionnel.

Les méthodes courantes comprennent la descente de gradient et ses variantes stochastiques ou par mini-lots. Des optimiseurs adaptatifs comme Adam et RMSprop sont également très utilisés. Le paysage énergétique est une image utile, mais l’entraînement réel n’est pas simplement une bille qui roule vers le bas et ne garantit généralement pas un optimum global.

### Représentations des données et hypothèse de la variété (Manifold Hypothesis)

L’hypothèse de la variété est l’une des explications possibles de la manière dont l’apprentissage profond traite des données de grande dimension, comme les images ou le langage. Elle propose que, pour certaines données réelles au moins, les observations ne soient pas réparties uniformément dans tout l’espace de grande dimension, mais concentrées près de structures de dimension plus faible. Ce n’est pas un théorème valable pour toutes les données ; sa pertinence dépend du domaine et du jeu de données.

En empilant des couches, un réseau neuronal transforme les représentations et peut apprendre des caractéristiques utiles à un classificateur ultérieur. L’image d’une variété progressivement « démêlée » est une intuition utile, mais elle ne garantit pas que chaque couche agisse ainsi ni que la représentation finale soit toujours linéairement séparable.

## Chapitre 3 : Évolution de l'architecture et méthodes de perception du monde

L'apprentissage profond a développé des architectures spécialisées en fonction de la nature des données traitées.

### CNN (Réseau de neurones convolutifs) : Reconnaissance spatiale

Les CNN ont révolutionné la reconnaissance d'images. Ce modèle, inspiré des champs récepteurs locaux du cortex visuel biologique, extrait des caractéristiques des images en répétant des « Couches de convolution (Convolutional Layer) » et des « Couches de regroupement (Pooling Layer) ».

```mermaid
graph TD
    A["Image d'entrée (pixels)"] -->|"Convolution"| B["Détection de bords/contours (caractéristiques de bas niveau)"]
    B -->|"Convolution + Regroupement"| C["Détection de textures/parties (caractéristiques de niveau intermédiaire)"]
    C -->|"Convolution + Regroupement"| D["Reconnaissance de l'objet entier (caractéristiques de haut niveau)"]
    D -->|"Couche entièrement connectée"| E["Classification (ex : Chat)"]
```

La convolution est équivariante par translation : décaler l’entrée décale aussi la carte de caractéristiques. Le pooling, les strides et l’augmentation des données peuvent améliorer la robustesse aux changements de position, mais un CNN ne garantit généralement pas de reconnaître un objet de façon identique où qu’il apparaisse. La forte baisse du taux d’erreur d’AlexNet au défi ImageNet Large Scale Visual Recognition de 2012 a contribué à attirer l’attention sur les CNN profonds.

### RNN et LSTM : Reconnaissance temporelle

Le RNN (réseau neuronal récurrent) a été conçu pour traiter des données séquentielles, comme l’audio ou le texte, où l’ordre importe. Il conserve les informations passées dans un état interne, mais il peut être difficile de préserver les gradients ou l’information sur de longues séquences. Le LSTM (Long Short-Term Memory) a été conçu pour atténuer ce problème. Son état de cellule et ses portes (oubli, entrée et sortie) régulent la conservation et la mise à jour de l’information. Il ne supprime pas entièrement les dépendances à long terme, mais s’est révélé utile en traduction automatique, en reconnaissance vocale et dans d’autres tâches.

### Transformer : Auto-attention (Self-Attention) et relations contextuelles

Et puis, en 2017, le monde a été bouleversé par l'article « Attention Is All You Need » publié par des chercheurs de Google. C'était l'apparition du modèle Transformer.

Le Transformer utilise l’auto-attention pour calculer directement les relations entre les positions d’une séquence. L’encodeur de l’article d’origine peut effectuer ces calculs en parallèle et représenter des dépendances à longue portée par des chemins courts. En revanche, un décodeur autorégressif masque les positions futures et génère les jetons séquentiellement. L’auto-attention standard exige aussi un calcul et une mémoire qui augmentent fortement avec la longueur de la séquence ; les longues entrées nécessitent donc des techniques supplémentaires. Cela ne signifie pas que le modèle « comprend parfaitement » le contexte comme un humain.

De nombreux grands modèles de langage, dont la série GPT, ainsi que certains systèmes de génération d’images utilisent des Transformers. Tous les systèmes d’IA de pointe ne reposent pas sur cette architecture ; d’autres structures sont également employées selon la tâche.

## Chapitre 4 : Les fondements économiques et physiques qui soutiennent l'apprentissage profond

### Lois de mise à l'échelle (Scaling Laws)

Les lois de mise à l’échelle décrivent des relations proches de lois de puissance observées, dans certaines conditions et sur les plages étudiées, entre la taille du modèle, les données, le calcul d’entraînement et la perte. Elles ne signifient pas que les performances progressent de façon exponentielle et restent soumises à des contraintes comme la qualité des données, les méthodes d’entraînement, le coût d’inférence et le calcul disponible. Des travaux ultérieurs ont également étudié la répartition d’un budget fixe de calcul entre la taille du modèle et les données d’entraînement. Le changement d’échelle est une piste importante, mais ne remplace pas les progrès algorithmiques ou ceux des données.

### Architecture informatique et physique de l'énergie électrique

L’apprentissage profond a bénéficié de matériels adaptés au calcul parallèle, notamment les GPU et les TPU, ainsi que des progrès de la mémoire, des réseaux et des formats numériques efficaces. L’entraînement et l’exécution de grands modèles peuvent demander beaucoup de calcul et d’électricité ; l’efficacité compte donc également. Les ordinateurs quantiques et les puces neuromorphiques sont des domaines de recherche, mais ne sont pas des remplaçants pratiques établis de l’apprentissage profond généraliste, et leur adoption n’est pas impérative.

## Conclusion : L'IA et notre avenir

Les réseaux neuronaux, partis du modèle mathématique simple du perceptron, ont évolué en systèmes qui traitent le langage et les images et sont utilisés dans de nombreux domaines, y compris la recherche scientifique. Cela ne démontre pas qu’ils comprennent ou créent au même sens que les humains. L’apprentissage profond est une base technique où se rencontrent les données, les mathématiques, les logiciels, le matériel informatique et les ressources économiques.

Comprendre comment un système d’IA traite ses entrées pour produire des prédictions ou des réponses aide à évaluer à la fois ses capacités et ses limites. C’est aussi un point de départ pour examiner avec prudence les ressemblances et les différences entre ces systèmes et l’intelligence humaine.

## Références

- Azevedo et al., [Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain](https://doi.org/10.1371/journal.pbio.1000047) (2009)
- Rumelhart, Hinton et Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0) (1986)
- Glorot, Bordes et Bengio, [Deep Sparse Rectifier Neural Networks](https://proceedings.mlr.press/v15/glorot11a.html) (2011)
- Bengio, Courville et Vincent, [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) (2013)
- Hochreiter et Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) (1997)
- Krizhevsky, Sutskever et Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html) (2012)
- Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)
- Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)

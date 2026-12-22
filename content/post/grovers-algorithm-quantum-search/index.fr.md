---
title: "L'Algorithme de Grover : Jusqu'où les ordinateurs quantiques peuvent-ils accélérer la recherche ?"
description: "Explication détaillée de l'algorithme de recherche quantique, fondements mathématiques, implémentation avec Qiskit et impact sur la cryptographie."
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. Introduction : recherche non structurée et calcul quantique

La recherche intervient dans de nombreuses tâches informatiques, par exemple trouver une entrée dans une base de données ou tester des clés cryptographiques candidates. Certains problèmes, comme la recherche d’un itinéraire optimal, possèdent une structure exploitable et ne doivent pas être automatiquement assimilés à une recherche non structurée.

Considérons ici $N$ candidats, avec pour seul test la vérification qu’un candidat est une solution. S’il existe une solution, la recherche classique par oracle nécessite jusqu’à $N$ requêtes dans le pire cas, ou environ $N/2$ en moyenne si la position de la solution est uniforme. Dans le modèle standard de complexité en requêtes, l’algorithme quantique de Grover réduit ce nombre à $O(\sqrt{N})$, soit un gain quadratique pour ce problème. Voir l’article original de Grover et la preuve ultérieure d’optimalité. ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043) ; [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Les bornes $O(N)$ et $O(\sqrt{N})$ comptent les requêtes à l’oracle. Elles n’incluent ni le coût d’implémentation de l’oracle, ni la préparation des données, l’accès à la mémoire, le temps d’exécution ou l’énergie totale. Ce résultat n’est donc pas une limite physique pour toute recherche ni un avantage général de temps d’exécution des ordinateurs quantiques.

Pour une recherche de clé comme AES-128, il existe $2^{128}$ clés possibles et une recherche idéale de Grover nécessite environ $(\pi/4)2^{64}$ requêtes à l’oracle. Ce nombre ne suffit pas à déterminer si une attaque cryptographique réelle est faisable ; les coûts pratiques sont abordés à la section 6.

## 2. Fondamentaux de la mécanique quantique : Superposition et Amplitude de probabilité

Pour comprendre l'algorithme de Grover, il faut d'abord comprendre comment l'information quantique est fondamentalement représentée. Alors que la plus petite unité d'information d'un ordinateur classique est le « bit », qui prend l'état « 0 » ou « 1 », l'unité minimale d'information d'un ordinateur quantique est appelée « bit quantique » (Qubit).

La caractéristique principale d'un qubit est sa propriété de « superposition » (Superposition), qui lui permet de prendre les états « 0 » et « 1 » simultanément. Mathématiquement, l'état $|\psi\rangle$ d'un qubit est représenté comme une combinaison linéaire des états de base $|0\rangle$ et $|1\rangle$ :

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

Ici, $\alpha$ et $\beta$ sont des nombres complexes appelés « amplitudes de probabilité » (Probability Amplitude). Lorsqu'on observe le qubit, la probabilité d'obtenir l'état $|0\rangle$ est de $|\alpha|^2$, et la probabilité d'obtenir l'état $|1\rangle$ est de $|\beta|^2$. La somme des probabilités devant être égale à 1, la condition de normalisation suivante doit être satisfaite :

$$ |\alpha|^2 + |\beta|^2 = 1 $$

Lorsqu'on aligne n qubits, la dimension de l'espace des états devient $2^n$. Par exemple, l'état de 3 qubits peut être représenté comme une superposition de $2^3 = 8$ états de base :

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

L'algorithme de Grover initialise ces $2^n$ états possibles (tous les candidats de la recherche) avec des amplitudes de probabilité égales, et utilise l'interférence quantique (Quantum Interference) pour amplifier uniquement l'amplitude de probabilité de l'état correspondant à la bonne réponse, offrant ainsi un mécanisme pour obtenir la bonne réponse avec une probabilité élevée lors de l'observation. Ce processus est appelé « Amplification d'Amplitude » (Amplitude Amplification).

## 3. Formulation du problème : Qu'est-ce qu'un Oracle ?

Dans l'algorithme de Grover, le problème de recherche est formulé mathématiquement de la manière suivante.

Soit l'index de la cible de recherche $x \in \{0, 1\}^n$. Le nombre total d'éléments est $N = 2^n$. Considérons une fonction $f(x)$ qui renvoie $1$ uniquement lorsque l'entrée $x$ est l'index de la bonne réponse (la cible), et $0$ sinon.

- Si c'est la cible : $f(x) = 1$
- Si ce n'est pas la cible : $f(x) = 0$

Notre objectif est de trouver le $x$ (que nous appellerons $w$) tel que $f(x) = 1$ en évaluant la fonction $f(x)$. Dans un algorithme classique, il n'y a pas d'autre choix que d'évaluer (interroger) $f(x)$ pour différents $x$ et de répéter l'opération jusqu'à ce que le résultat soit $1$.

En informatique quantique, l'opérateur de type boîte noire qui évalue cette fonction $f(x)$ est appelé un « Oracle Quantique » (Quantum Oracle). L'oracle $U_f$ applique la transformation unitaire suivante à un état quantique :

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

Ici, $|y\rangle$ est un qubit auxiliaire (ancilla bit), et $\oplus$ représente l'addition modulo 2 (XOR).

Dans l'algorithme de Grover, nous utilisons une technique (kickback de phase : Phase Kickback) consistant à initialiser le qubit auxiliaire $|y\rangle$ à l'état $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ avant de l'appliquer à l'oracle. Ainsi, l'action de l'oracle se simplifie de la manière suivante :

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

En d'autres termes, l'oracle $U_f$ effectue une opération qui inverse uniquement la phase (le signe) de l'état correct $|w\rangle$, et laisse la phase des autres états inchangée.

- Si correct : $U_f |w\rangle = -|w\rangle$
- Si incorrect : $U_f |x\rangle = |x\rangle \quad (x \neq w)$

Représenté sous forme de matrice, $U_f$ est une matrice diagonale dont seul l'élément diagonal correspondant à l'index correct est $-1$, et tous les autres sont $1$.

## 4. Le mécanisme de l'itération de Grover (Grover Iteration)

L'algorithme de Grover se compose des quatre étapes principales suivantes :

1. **Initialisation (Initialization)**
2. **Inversion de phase par l'oracle (Oracle Phase Flip)**
3. **Inversion autour de la moyenne (Inversion About the Mean / Diffusion Operator)**
4. **Mesure (Measurement)**

La combinaison de l'étape 2 et de l'étape 3 est appelée une « itération de Grover » (Grover Iteration). En répétant cela le nombre optimal de fois, l'amplitude de probabilité de l'état correct est maximisée.

```mermaid
flowchart TD
    A["État initial |0...0>"] --> B["Transformation d'Hadamard (H)"]
    B --> C["État de superposition uniforme |s>"]
    
    subgraph GroverIteration ["Itération de Grover (O(√N) fois)"]
        C --> D["Oracle U_f (Inversion de phase)"]
        D --> E["Opérateur de diffusion U_s (Inversion autour de la moyenne)"]
    end
    
    E --> F["Mesure (Obtention de la bonne réponse |w> avec une forte probabilité)"]
```

### 4.1 Initialisation

Tout d'abord, les n qubits sont tous initialisés à l'état $|0\rangle$. Ensuite, une porte de Hadamard (Hadamard Gate, $H$) est appliquée à chaque qubit, créant un état de superposition uniforme $|s\rangle$ où tous les états ont la même amplitude de probabilité.

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

Dans cet état, la probabilité d'observer n'importe quel état est égale à $1/N$. Toutes les amplitudes de probabilité sont $\frac{1}{\sqrt{N}}$.

### 4.2 Inversion de phase par l'oracle

L'oracle $U_f$ est appliqué à l'état de superposition uniforme $|s\rangle$. Comme mentionné précédemment, seul le signe (la phase) de l'amplitude de probabilité de l'état correct $|w\rangle$ est inversé.

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

Par cette opération, seule l'amplitude de la bonne réponse devient négative, mais la probabilité (le carré de la valeur absolue de l'amplitude) n'a pas changé. Par conséquent, lors d'une mesure à ce stade, la probabilité de trouver la bonne réponse reste de $1/N$. C'est pourquoi l'étape suivante est nécessaire.

### 4.3 Opérateur de diffusion (Inversion autour de la moyenne)

Ensuite, l'opérateur de diffusion (Diffusion Operator) $U_s$ est appliqué. Cet opérateur effectue une opération qui inverse l'amplitude de probabilité de chaque état par rapport à la « moyenne » des amplitudes de probabilité de tous les états.

Mathématiquement, $U_s$ est défini comme suit :

$$ U_s = 2|s\rangle\langle s| - I $$

Ici, $I$ est la matrice identité. Comprenons intuitivement ce qui se passe lorsqu'on applique cet opérateur :

1. Après l'application de l'oracle, l'amplitude de la bonne réponse devient négative, et les amplitudes des mauvaises réponses restent positives.
2. De ce fait, la « moyenne » de toutes les amplitudes devient légèrement inférieure à la valeur initiale $\frac{1}{\sqrt{N}}$.
3. Les amplitudes des mauvaises réponses (positives) étant plus grandes que cette nouvelle moyenne, si on les inverse par rapport à la moyenne, elles deviennent **plus petites** que leur valeur initiale.
4. En revanche, l'amplitude de la bonne réponse (négative) se situant bien en dessous de la moyenne (positive), son inversion par rapport à la moyenne la fait remonter et **dépasser largement dans la direction positive**.

En conséquence, l'amplitude de probabilité des mauvaises réponses diminue et celle de la bonne réponse est amplifiée. Cette paire constituée de l'oracle et de l'opérateur de diffusion ($U_s U_f$) définit une itération de Grover (Grover Operator, $G$).

$$ G = U_s U_f $$

### 4.4 Interprétation géométrique et déduction du nombre d'itérations

L'itération de Grover peut être représentée de manière très élégante et géométrique comme une rotation dans un plan bidimensionnel.

Considérons l'espace des états comme un plan bidimensionnel sous-tendu par deux vecteurs orthogonaux : l'état correct $|w\rangle$ et $|s'\rangle$, qui est la superposition uniforme de tous les états incorrects.

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

L'état initial $|s\rangle$ peut être représenté dans ce plan comme un vecteur incliné d'un angle $\theta$ par rapport à $|s'\rangle$ vers la direction de $|w\rangle$.

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

Ici, $\sin\theta = \frac{1}{\sqrt{N}}$. Lorsque $N$ est suffisamment grand, on peut approximer par $\theta \approx \frac{1}{\sqrt{N}}$.

Il est mathématiquement prouvé qu'appliquer une itération de Grover $G$ équivaut à faire tourner le vecteur d'état dans ce plan bidimensionnel d'un angle $2\theta$ en direction de $|w\rangle$.

Par conséquent, l'état $|\psi_k\rangle$ après $k$ itérations est le suivant :

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

Notre objectif est de rapprocher autant que possible le vecteur d'état de l'état correct $|w\rangle$, c'est-à-dire d'obtenir $\sin((2k+1)\theta) \approx 1$. Cela signifie que l'angle devient $\pi/2$ (90 degrés).

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

En substituant $\theta \approx \frac{1}{\sqrt{N}}$ et en résolvant pour $k$, on obtient :

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

C'est le fondement mathématique qui explique pourquoi la complexité de l'algorithme de Grover est de $O(\sqrt{N})$. Fait intéressant, si le nombre d'itérations est trop élevé, le vecteur dépassera $|w\rangle$ et la probabilité d'obtenir la bonne réponse diminuera. Il est donc crucial d'arrêter les itérations exactement au nombre optimal de fois.

## 5. Implémentation en Python avec Qiskit

Au-delà de la théorie, écrivons un circuit quantique réel pour vérifier le comportement de l'algorithme. Nous utiliserons « Qiskit », un framework de calcul quantique open source fourni par IBM.

Pour simplifier, nous considérerons le cas où $N=4$ ($n=2$ qubits). Nous définissons la bonne réponse comme $w = |11\rangle$ (index 3). Le nombre d'itérations nécessaire étant $\frac{\pi}{4}\sqrt{4} \approx 1.57$, une seule itération devrait suffire pour obtenir une probabilité très élevée.

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Nombre de qubits
n = 2

# Initialisation du circuit (2 qubits quantiques + 2 bits classiques pour la mesure)
qc = QuantumCircuit(n, n)

# 1. Initialisation : appliquer la porte Hadamard
qc.h([0, 1])
qc.barrier()

# 2. Oracle : inverser la phase de |11> (réalisable avec une porte CZ)
# Multiplier par -1 uniquement dans le cas de |11>
qc.cz(0, 1)
qc.barrier()

# 3. Opérateur de diffusion
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. Mesure
qc.measure([0, 1], [0, 1])

# Dessiner le circuit (visible dans le terminal ou Jupyter)
print(qc.draw())

# Exécution avec le simulateur
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\nRésultats de la mesure :", counts)
# On obtient la bonne réponse avec 100% de probabilité, par exemple {'11': 1000}
```

Dans cet exemple simple, nous avons construit l'oracle et l'opérateur de diffusion à l'aide de combinaisons de portes de base (H, X, CZ). Dans le cas où $N=4$, une seule itération permet d'obtenir la bonne réponse $|11\rangle$ avec une probabilité théorique de 100 %. Vous pouvez ressentir directement la puissance du « parallélisme » et de « l'interférence » du circuit quantique à travers ce code.

Au fur et à mesure que l'échelle augmente, la conception de l'oracle et l'implémentation de portes multi-contrôlées pour l'opérateur de diffusion (comme la porte de Toffoli multi-contrôlée) deviennent plus complexes, mais la structure de base reste la même, quel que soit le nombre de qubits.

## 6. Algorithme de Grover et cryptographie

### Effets sur la cryptographie symétrique

AES-128 possède $2^{128}$ clés possibles. Dans une recherche non structurée idéale d’une seule clé correcte, Grover nécessite environ $(\pi/4)2^{64}$ requêtes à un oracle quantique. Cela n’équivaut pas à effectuer $2^{64}$ essais AES classiques : l’oracle doit implémenter AES dans un circuit quantique réversible et vérifier les clés candidates.

Le coût réel comprend le nombre et la profondeur des portes quantiques, la correction d’erreurs, la durée d’exécution et la parallélisation. Les itérations de Grover sont sérielles ; la parallélisation ne conserve pas gratuitement le même gain quadratique. Le NIST explique que le coût du matériel quantique et cette contrainte sérielle pourraient laisser à Grover peu ou pas d’avantage pratique contre AES. Les recommandations actuelles du NIST permettent de continuer à utiliser AES-128, AES-192 et AES-256, en supposant qu’aucune nouvelle faiblesse cryptanalytique ne soit découverte. Il est donc inexact d’affirmer que les ordinateurs quantiques ont rendu AES-128 pratiquement vulnérable ou que le NIST impose partout le passage à AES-256. ([FAQ du NIST sur la cryptographie post-quantique](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

Pour AES-256, le nombre idéal de requêtes de Grover est d’environ $(\pi/4)2^{128}$. Un espace de clés plus grand apporte une marge supplémentaire, mais la complexité en requêtes ne suffit pas à établir la faisabilité d’une attaque.

### Fonctions de hachage et cryptographie à clé publique

Grover réduit quadratiquement le nombre de requêtes d’une recherche générique de préimage. La recherche de collisions de hachage est un problème distinct et ne doit pas recevoir la complexité de Grover pour les préimages. Les critères post-quantiques du NIST évaluent séparément la recherche de clés AES et les collisions de SHA-3. Cela ne justifie pas d’affirmer que Grover a déclenché une migration générale vers SHA-384 ou SHA-512. ([Critères d’évaluation du NIST](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

La cryptographie à clé publique fait face à une autre menace : un ordinateur quantique tolérant aux fautes et suffisamment grand pourrait menacer RSA et la cryptographie sur courbes elliptiques avec l’algorithme de Shor. Ce risque est distinct de la recherche de clés symétriques par Grover.

## 7. Applications et pistes de recherche

### Recherche dans les problèmes NP-complets

Pour un problème SAT à $n$ variables, une recherche exhaustive peut examiner jusqu’à $2^n$ affectations. Dans le modèle idéal de l’oracle, Grover réduit le nombre de requêtes à $O(2^{n/2})$ lorsqu’il existe une solution. Le gain est quadratique, mais reste exponentiel en $n$ ; il ne rend pas les problèmes NP-complets généralement faciles. Des méthodes hybrides associant heuristiques classiques et recherche quantique sont également étudiées.

### Apprentissage automatique quantique et marches quantiques

L’amplification et l’estimation d’amplitude sont étudiées comme composants de certains algorithmes quantiques d’apprentissage automatique et d’optimisation. Tout avantage dépend de la construction de l’oracle, du chargement des données, de la correction d’erreurs et du modèle de coût ; cela ne démontre pas une accélération générale de l’apprentissage.

Les marches quantiques constituent un autre cadre de recherche dans des espaces structurés comme les graphes. Certaines constructions sont liées à l’amplification d’amplitude de Grover, mais il serait inexact de décrire toutes les marches quantiques comme une simple généralisation de son algorithme. Les performances dépendent du graphe et du modèle de coût. ([Algorithmes de recherche](/fr/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. Conclusion : complexité des requêtes et coût d’exécution ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043) ; [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Le résultat de Grover est une réduction quadratique du nombre de requêtes pour une recherche non structurée dans un modèle idéal d’oracle. Avec $N$ candidats et une solution, la recherche classique nécessite $O(N)$ requêtes, contre $O(\sqrt{N})$ pour la recherche quantique. Ce résultat ne prouve pas à lui seul que le temps réel, l’énergie ou le coût total seront inférieurs à ceux du calcul classique.

Une comparaison pratique doit inclure l’implémentation et la vérification de l’oracle, la préparation des données, la correction des erreurs quantiques et l’exécution sérielle. Un avantage éventuel dépend de la structure du problème, de l’accès aux données et des performances du matériel quantique et des méthodes classiques. La recherche de Grover est un résultat fondamental des algorithmes quantiques, mais sa complexité en requêtes ne constitue pas un avantage général en temps d’exécution.

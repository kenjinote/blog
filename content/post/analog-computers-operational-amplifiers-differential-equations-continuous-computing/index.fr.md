---
title: "Calculer sans compter les chiffres : histoire, physique et renaissance des calculateurs analogiques"
description: "De la machine d'Anticythère, du prédicteur de marées de Lord Kelvin et de l'analyseur différentiel de Vannevar Bush aux intégrateurs à amplificateurs opérationnels (AOP), à la méthode bootstrap de Kelvin, aux limites du bruit thermique de Johnson-Nyquist et à la renaissance moderne du calcul analogique en mémoire (memristors) et photonique pour l'IA."
slug: "analog-computers-operational-amplifiers-differential-equations-continuous-computing"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informatique & Sciences"
tags:
  - "Analog Computing"
  - "Operational Amplifiers"
  - "Differential Equations"
  - "Computer Architecture"
  - "History of Computing"
math: true
draft: false
---

## 1. Introduction : « Calculer » signifie-t-il nécessairement compter des chiffres ?

Lorsque nous entendons le mot « ordinateur » aujourd'hui, nous imaginons presque exclusivement un <strong>calculateur numérique (Digital Computer)</strong>. Dans le paradigme numérique, chaque phénomène continu de l'univers physique — ondes sonores, turbulences fluides, orbites planétaires ou inférence neuronale — doit d'abord être discrétisé par échantillonnage et quantification en suites finies de chiffres binaires ($0$ et $1$). Des milliards de portes logiques commutent ensuite au rythme d'une horloge globale pour approximer les mathématiques continues par des milliards d'opérations arithmétiques élémentaires.

Pourtant, à l'échelle de l'histoire des sciences et de la physique, réduire tout calcul au dénombrement de chiffres discrets (du latin *digitus*, « doigt ») est un détour relativement récent. Les lois fondamentales de la nature — mécanique newtonienne, électrodynamique de Maxwell, équations de Navier-Stokes, équation de Schrödinger — s'expriment nativement dans le langage des <strong>variables réelles continues gouvernées par des équations différentielles</strong>.

Bien avant l'hégémonie du numérique au milieu du XXe siècle, les scientifiques et ingénieurs ont développé une philosophie computationnelle radicalement différente : le <strong>calculateur analogique (Analog Computer)</strong>.

Un calculateur analogique ne compte aucun chiffre. Il ne possède ni adresses mémoire, ni compteur ordinal, ni cycles d'horloge discrets, ni boucles d'intégration numérique itératives (telles que les méthodes d'Euler ou de Runge-Kutta). Au lieu de cela, il résout un problème en construisant un <strong>système physique — composé d'engrenages, d'intégrateurs mécaniques à disque, d'amplificateurs opérationnels (AOP), de condensateurs ou d'interféromètres optiques — dont les équations physiques gouvernantes sont mathématiquement isomorphes aux équations différentielles du problème étudié</strong>. Dès la mise sous tension, les lois de Kirchhoff et la conservation de la charge forcent les tensions continues $V(t)$ et les courants $I(t)$ du circuit à évoluer en temps réel selon la solution exacte de l'équation différentielle, sans erreur de troncature liée à la discrétisation et sans le goulot d'étranglement de von Neumann lié au transfert de données entre mémoire et processeur.

Cet article retrace l'épopée complète du calcul analogique : des intégrateurs mécaniques de James Thomson, Lord Kelvin et Vannevar Bush à l'invention de l'amplificateur opérationnel et de la méthode de bouclage (Bootstrap) de Kelvin, jusqu'aux limites thermodynamiques et théoriques (bruit thermique de Johnson-Nyquist) et à la spectaculaire <strong>renaissance du calcul analogique au XXIe siècle</strong> à travers le calcul en mémoire (memristors), la photonique sur silicium et l'ingénierie neuromorphique.

---

## 2. La lignée mécanique : exécuter le calcul infinitésimal avec des disques et des engrenages

### 2.1 De la machine d'Anticythère à la règle à calcul

Le plus ancien calculateur analogique complexe connu est la <strong>machine d'Anticythère</strong>, conçue en Grèce antique vers le IIe siècle av. J.-C. Grâce à plus de trente engrenages de bronze (dont un train épicycloïdal différentiel), elle calculait les positions écliptiques continues du Soleil, de la Lune et des planètes ainsi que les cycles d'éclipses de Saros. Vers 1622, à la suite de l'invention des logarithmes par John Napier, William Oughtred inventa la <strong>règle à calcul (Slide Rule)</strong> : en associant à tout réel positif $x$ une longueur physique proportionnelle à $\log_{10} x$, elle transforme la multiplication $x \cdot y$ en l'addition mécanique continue de deux déplacements linéaires $\log_{10} x + \log_{10} y = \log_{10}(xy)$.

### 2.2 James Thomson, Lord Kelvin et l'intégrateur à disque et galet

Le saut décisif permettant de résoudre mécaniquement des <strong>équations différentielles</strong> eut lieu en 1876 lorsque <strong>James Thomson</strong>, frère aîné de William Thomson (<strong>Lord Kelvin</strong>), inventa l'<strong>intégrateur à disque et galet (Wheel-and-Disk Integrator)</strong> :

1. Un <strong>disque horizontal</strong> tourne d'un angle infinitésimal $dx$ proportionnel à la variable indépendante $x$.
2. Un petit <strong>galet de friction vertical</strong> de rayon $a$ repose sur la surface du disque à une distance radiale $y(x)$ du centre (représentant la fonction à intégrer).
3. Lorsque le disque tourne de $dx$, l'arc parcouru sous le point de contact vaut $y(x)\,dx$. En supposant un roulement sans glissement, la rotation $dz$ du galet satisfait $a\,dz = y(x)\,dx$, de sorte que l'angle total $z(x)$ du galet évalue physiquement l'intégrale définie :

$$z(x) = \frac{1}{a} \int_{x_0}^{x} y(x')\,dx'$$

Lord Kelvin utilisa cet intégrateur pour construire son célèbre <strong>prédicteur de marées (Tide-Predicting Machine)</strong>, sommant les composantes harmoniques lunaires et solaires $\sum_k A_k \cos(\omega_k t + \phi_k)$ pour tracer en quatre heures les courbes de marées continues d'une année entière.

### 2.3 L'analyseur différentiel de Vannevar Bush et l'amplificateur de couple

Le couplage de plusieurs intégrateurs mécaniques resta longtemps bloqué par la <strong>faiblesse du couple de sortie</strong> du galet de friction, qui glissait dès qu'on lui imposait une charge mécanique. En 1931 au MIT, <strong>Vannevar Bush</strong> résolut ce problème grâce à l'<strong>amplificateur de couple mécanique (Torque Amplifier)</strong> fondé sur le principe du cabestan, amplifiant le couple des milliers de fois via un moteur externe sans charger le galet. En 1941, <strong>Claude Shannon</strong> démontra dans sa *Théorie mathématique de l'analyseur différentiel* que les fonctions générables par un nombre fini d'intégrateurs coïncident exactement avec les solutions des <strong>équations différentielles algébriques (ADE)</strong>.

```mermaid
flowchart TD
    subgraph Mechanical ["Calculateurs analogiques mécaniques (1876–1940 : Kelvin & Bush)"]
        M1["Grandeur physique : Angles de rotation d'arbre θ(t) & déplacements y(t)"]
        M2["Opérateur clé : Intégrateur à disque et galet (dz = (1/a) y dx)"]
        M3["Amplification : Amplificateur de couple mécanique à cabestan"]
        M4["Limites : Jeu d'engrenage, glissement, inertie mécanique (minutes par calcul)"]
        M1 --> M2 --> M3 --> M4
    end

    subgraph Electronic ["Calculateurs analogiques électroniques (1940–1970 : Bell Labs & AOP)"]
        E1["Grandeur physique : Tensions de nœud V(t) & courants de branche I(t)"]
        E2["Opérateur clé : Amplificateur opérationnel (AOP) + Résistances R + Condensateurs C"]
        E3["Circuits clés : Sommateur inverseur & Intégrateur de Miller (V_out = -(1/RC) ∫ V_in dt)"]
        E4["Avantages : Calcul en millisecondes/microsecondes & câblage sur panneau de brassage"]
        E1 --> E2 --> E3 --> E4
    end

    Mechanical ==>|"Invention de la contre-réaction & des AOP électroniques"| Electronic
```

---

## 3. Le cœur du calcul analogique électronique : l'amplificateur opérationnel (AOP)

Pendant la Seconde Guerre mondiale, <strong>Karl D. Swartzel Jr.</strong> (Bell Labs), <strong>Helmut Hoelzer</strong> (concepteur du calculateur analogique de guidage de la fusée V2) et <strong>John R. Ragazzini</strong> (Université Columbia) remplacèrent les arbres métalliques par des circuits électroniques à tubes. Le terme même d'<strong>« amplificateur opérationnel (Operational Amplifier, Op-Amp) »</strong> fut forgé par Ragazzini en 1947 pour désigner un amplificateur à courant continu à grand gain conçu pour exécuter des <strong>opérations mathématiques</strong> (addition, intégration, mise à l'échelle).

### 3.1 L'AOP idéal et la magie de la « masse virtuelle (Virtual Ground) »

Avec un gain en boucle ouverte $A_{\text{OL}} \sim 10^5 \text{–} 10^8$, la tension de sortie vaut $V_{\text{out}} = A_{\text{OL}}(V_+ - V_-)$. En reliant l'entrée non inverseuse à la masse ($V_+ = 0\,\text{V}$) et en appliquant une <strong>contre-réaction (Negative Feedback)</strong> vers l'entrée inverseuse $V_-$, la limite $A_{\text{OL}} \to \infty$ (et l'impédance d'entrée infinie $Z_{\text{in}} \to \infty$) impose :

$$V_+ - V_- = \frac{V_{\text{out}}}{A_{\text{OL}}} \to 0 \implies V_- = V_+ = 0\,\text{V}, \quad I_- = 0$$

Le nœud $V_-$ est maintenu à $0\,\text{V}$ sans être connecté physiquement à la terre : c'est la <strong>masse virtuelle (Virtual Ground)</strong>, qui rend la fonction de transfert indépendante des fluctuations internes de l'amplificateur.

### 3.2 Dérivation exacte du sommateur et de l'intégrateur de Miller

1. <strong>Sommateur inverseur pondéré (Summing Amplifier)</strong> :
   En appliquant la loi des nœuds de Kirchhoff (KCL) à la masse virtuelle ($V_- = 0$) pour $N$ tensions d'entrée $V_k(t)$ à travers les résistances $R_k$ et une résistance de contre-réaction $R_f$ :
   $$\sum_{k=1}^N \frac{V_k(t)}{R_k} + \frac{V_{\text{out}}(t)}{R_f} = 0 \implies V_{\text{out}}(t) = -\sum_{k=1}^N \left(\frac{R_f}{R_k}\right) V_k(t)$$
2. <strong>Intégrateur continu de Miller (Miller Integrator)</strong> :
   En remplaçant $R_f$ par un condensateur de capacité $C$, le courant de charge est $I_C(t) = C \frac{d V_{\text{out}}(t)}{dt}$, ce qui donne par KCL :
   $$\frac{V_{\text{in}}(t)}{R} + C \frac{d V_{\text{out}}(t)}{dt} = 0 \implies V_{\text{out}}(t) = -\frac{1}{RC} \int_0^t V_{\text{in}}(\tau)\,d\tau + V_{\text{out}}(0)$$
3. <strong>Pourquoi les calculateurs analogiques proscrivent les dérivateurs au profit exclusif des intégrateurs</strong> :
   En fréquence ($s = j\omega$), l'intégrateur possède un gain $|H_{\text{int}}(\omega)| = \frac{1}{\omega RC}$ qui agit comme un <strong>filtre passe-bas</strong> lissant le bruit thermique haute fréquence. À l'inverse, un dérivateur a un gain $|H_{\text{diff}}(\omega)| = \omega RC$ (<strong>filtre passe-haut</strong>) qui amplifie tout bruit haute fréquence $\varepsilon \sin(\omega_{\text{high}} t)$ d'un facteur $\omega_{\text{high}}$, saturant immédiatement l'AOP.

---

## 4. Résoudre les équations différentielles par câblage : la méthode Bootstrap de Kelvin

### 4.1 Synthèse complète de l'oscillateur harmonique amorti

Pour résoudre l'équation de l'oscillateur harmonique amorti $m \ddot{x} + c \dot{x} + k x = F(t)$ uniquement avec des intégrateurs, la <strong>méthode de bouclage (Bootstrap) de Kelvin</strong> procède en quatre étapes :

1. <strong>Isoler la dérivée d'ordre le plus élevé</strong> : $\ddot{x}(t) = -\frac{c}{m}\dot{x}(t) - \frac{k}{m}x(t) + \frac{1}{m}F(t)$.
2. <strong>Supposer que le fil portant la tension $\ddot{x}(t)$ est déjà disponible</strong>.
3. <strong>Intégrer en cascade</strong> : Un premier intégrateur inverseur (condition initiale $-v_0$) produit $-\dot{x}(t)$, et un second intégrateur inverseur (condition initiale $+x_0$) produit la position $+x(t)$.
4. <strong>Fermer la boucle de rétroaction</strong> : Combiner $-\dot{x}(t)$, $-x(t)$ et $F(t)$ via des potentiomètres et un sommateur pour former le membre de droite, puis <strong>relier la sortie de ce sommateur directement au nœud d'entrée $\ddot{x}(t)$ supposé à l'étape 2 !</strong>

```mermaid
flowchart LR
    F["Tension de force +F(t)"] -->|"Potentiomètre 1/m"| SUM["Sommateur inverseur (Σ)"]
    SUM -->|"Nœud Bootstrap : d²x/dt²"| INT1["Intégrateur 1 (-∫dt)<br/>Cond. initiale : -v₀"]
    INT1 -->|"Sortie : -dx/dt"| INT2["Intégrateur 2 (-∫dt)<br/>Cond. initiale : +x₀"]
    INT2 -->|"Solution : +x(t)"| OUT["Oscilloscope / Traceur"]
    INT1 -->|"Amortissement : -c/m"| SUM
    INT2 -->|"Raideur : +k/m"| INV["Inverseur (-1)"]
    INV -->|"- (k/m) x(t)"| SUM
```

---

### 4.2 Mise à l'échelle de l'amplitude et du temps, et opérations non linéaires

La mise à l'échelle de l'amplitude (par exemple, $\pm 10\,\text{V}$ par unité machine) et celle du temps adaptent la plage du signal et la vitesse de simulation. Un multiplicateur quarter-square fondé sur l'identité $XY=\frac{1}{4}[(X+Y)^2-(X-Y)^2]$, ainsi que des générateurs de fonctions à diodes, permettent d'approcher des opérations non linéaires et de résoudre des équations différentielles non linéaires en temps réel.

---


## 5. Physique de la précision et du bruit : pourquoi le numérique a détrôné l'analogique

Le calcul analogique résout des systèmes d'équations différentielles en parallèle et en temps réel $O(1)$, mais sa précision physique est limitée par le bruit et les tolérances des composants.

### 5.1 Bruit thermique, bruit de grenaille et dérive de l'intégrateur

À une température absolue $T>0\,\text{K}$, une résistance $R$ produit un bruit thermique de Johnson-Nyquist sur une bande passante $\Delta f$ :

$$v_{\text{rms}}=\sqrt{4k_BTR\Delta f}$$

S'y ajoutent le bruit de grenaille $i_{\text{rms}}=\sqrt{2eI_{\text{DC}}\Delta f}$, le bruit de scintillation $1/f$ à basse fréquence et la dérive de la tension de décalage continu $V_{\text{os}}$. Dans un intégrateur, un léger décalage s'accumule sous la forme $-\frac{V_{\text{os}}}{RC}t$ et peut saturer la sortie. L'amplificateur stabilisé par hacheur, introduit par Edwin Goldberg en 1949, réduit ce problème.

### 5.2 Le coût exponentiel de l'amélioration de la précision

Pour une tension pleine échelle $V_{\max}$ et un plancher de bruit $v_{\text{noise}}$, le nombre effectif de bits (ENOB) est :

$$b_{\text{analog}}=\log_2\left(\frac{V_{\max}}{v_{\text{noise}}}\right)=\frac{1}{2}\log_2(\text{SNR}_{\text{power}})$$

Quatre chiffres décimaux (erreur relative $10^{-4}$) correspondent à environ 13,3 bits ; dix chiffres demandent environ 34 bits. La double précision IEEE 754 possède une mantisse de 53 bits et atteint près de 16 chiffres décimaux. Pour représenter $b$ bits, le rapport signal/bruit en puissance doit atteindre $2^{2b}$ : chaque bit analogique supplémentaire exige de quadrupler la puissance du signal ou d'accroître les ressources physiques de réduction du bruit. Le coût de la précision analogique croît donc exponentiellement comme $O(2^{2b})$, tandis que le coût numérique augmente généralement linéairement ou polynomialement, en $O(b)$ à $O(b^2)$.

| Dimension | Calculateur analogique électronique | Ordinateur numérique (Von Neumann) |
| :--- | :--- | :--- |
| <strong>Représentation</strong> | Grandeurs physiques continues ($V(t), I(t)$) | Mots binaires discrets de $b$ bits |
| <strong>Intégration</strong> | Intégration physique continue de la charge du condensateur | Approximation numérique par pas discrets $\Delta t$ |
| <strong>Parallélisme et temps</strong> | Parallélisme spatial ; temps réel $O(1)$ par rapport à $N$ | Multiplexage temporel sur un nombre fini d'ALU ; $O(N\sim N^3)$ |
| <strong>Précision pratique</strong> | 3–4 chiffres décimaux (10–14 bits) | Extensible ; double précision 64 bits, environ 16 chiffres |
| <strong>Coût selon $b$</strong> | Exponentiel, $O(2^{2b})$ | Linéaire ou polynomial, $O(b\sim b^2)$ |
| <strong>Matériel selon $N$</strong> | Un circuit physique par variable | Réutilisation de la même ALU |
| <strong>Reprogrammation</strong> | Recâblage manuel du panneau | Modification du logiciel stocké |

---

## 6. L'âge d'or des calculateurs hybrides du programme Apollo

Dans les années 1960 et 1970, les simulations en temps réel de la dynamique de vol à six degrés de liberté (6-DoF), des actionneurs et des moteurs exigeaient le parallélisme des calculateurs analogiques. La navigation lunaire à longue portée nécessitait, elle, la précision numérique pour éviter l'accumulation des erreurs.

Les **calculateurs hybrides** reliaient les deux systèmes par des convertisseurs analogique-numérique (A/N) et numérique-analogique (N/A). La partie analogique simulait en temps réel le vol et la propulsion ; la partie numérique assurait la navigation lunaire précise, l'interpolation des tables, la logique de mission ainsi que le réglage et l'étalonnage automatiques des circuits analogiques. Des systèmes EAI installés dans les centres NASA Marshall et Houston formaient le cœur physique des simulateurs du module lunaire Apollo.

---

## 7. La renaissance du XXIe siècle : calcul analogique pour l'IA, la photonique et la physique quantique

La miniaturisation CMOS approche les limites atomiques, tandis que le transfert de données entre mémoire et processeur consomme une part croissante de l'énergie des modèles d'apprentissage profond et des grands modèles de langage.

### 7.1 Le goulot d'étranglement de von Neumann et l'énergie de l'IA

Plus de 99 % des opérations des réseaux neuronaux profonds sont des multiplications matrice-vecteur :

$$y_i=\sum_{j=1}^{N}W_{ij}x_j$$

Le transfert des poids depuis la DRAM peut consommer 100 à 1 000 fois plus d'énergie qu'une multiplication numérique. De nombreux modèles fonctionnent avec une précision de 4 à 8 bits (`INT4`/`INT8`), adaptée au calcul analogique.

### 7.2 Calcul analogique en mémoire et réseaux de memristors

Un réseau de memristors (ReRAM/PCM) peut stocker les poids sous forme de conductances $G_{ij}=1/R_{ij}$. En appliquant les tensions $V_j$ aux lignes, la loi d'Ohm produit le courant $I_{ij}=G_{ij}V_j$ à chaque croisement, puis la loi des nœuds de Kirchhoff additionne les courants des colonnes :

$$I_i=\sum_{j=1}^{N}G_{ij}V_j$$

```mermaid
flowchart TD
    subgraph Crossbar ["Réseau analogique crossbar (calcul en mémoire)"]
        V["Vecteur d'entrée : tensions V₁, V₂, ..., Vₙ sur les lignes"]
        G["Conductances Gᵢⱼ (= 1/Rᵢⱼ) stockant les poids Wᵢⱼ"]
        O["Courant de colonne Iᵢ = Σⱼ Gᵢⱼ Vⱼ (lois d'Ohm et de Kirchhoff)"]
        M["Multiplication matrice-vecteur dans la mémoire"]
        V --> G --> O --> M
    end
```

### 7.3 Processeurs photoniques, puces neuromorphiques et machines d'Ising

Les réseaux d'interféromètres de Mach-Zehnder (MZI) exploitent l'interférence lumineuse pour multiplier des matrices. Les puces neuromorphiques modélisent la dynamique des neurones dans la région sous le seuil des transistors. Les Neural ODE expriment les réseaux par des équations différentielles continues, et les machines d'Ising utilisent des systèmes physiques pour rechercher des solutions d'optimisation.

---

## 8. Conclusion : la synthèse du discret et du continu

L'idée du calculateur analogique — calculer sans compter de chiffres — n'est pas un vestige du passé. Le calcul est à la fois une manipulation abstraite de symboles et un processus physique de la nature. Au XXe siècle, l'humanité a choisi la logique numérique pour dépasser les limites du bruit et des tolérances des composants ; au XXIe siècle, le coût énergétique des transferts de données ramène l'attention vers le parallélisme des lois physiques.

Le numérique assure le contrôle logique précis et la correction d'erreurs ; l'analogique résout en parallèle, avec peu d'énergie, l'algèbre linéaire, les équations différentielles et les simulations physiques. Leur intégration sur silicium et en photonique pourrait ouvrir la voie à la prochaine génération d'ordinateurs.
---
title: "Pourquoi notre intuition s'effondre en grande dimension : les mystères de la distance, du volume et de la concentration de la mesure"
description: "De l'annulation du volume de la boule unité en grande dimension et du paradoxe des coins de l'hypercube jusqu'à la concentration de la mesure, l'orthogonalité des vecteurs aléatoires, la malédiction de la dimensionnalité et le lemme de Johnson-Lindenstrauss."
slug: "high-dimensional-geometry-curse-of-dimensionality-concentration-of-measure"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathématiques"
tags:
  - "High-Dimensional Geometry"
  - "Mathematics"
  - "Probability Theory"
  - "Machine Learning"
  - "Data Science"
math: true
draft: false
---

## 1. L'évanouissement du volume de la boule et le « paradoxe des pointes » de l'hypercube

Notre cerveau a évolué pour naviguer dans des espaces euclidiens à deux et trois dimensions ($d=2, 3$). Nous projetons spontanément nos intuitions tridimensionnelles — qu'une sphère inscrite occupe l'essentiel du volume d'un cube, qu'une loi normale se concentre autour de sa moyenne à l'origine, ou que deux directions tirées au hasard forment des angles variés — vers les espaces de données à cent, mille ou un million de dimensions ($\mathbb{R}^d, d \gg 100$). Or les mathématiques modernes démontrent qu'en grande dimension, notre intuition géométrique ne devient pas seulement approximative : elle <strong>s'inverse radicalement à $180^\circ$</strong> !

Considérons d'abord le volume de la boule euclidienne de rayon $R$ en dimension $d$ : $V_d(R) = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)}R^d$. La fonction Gamma au dénominateur croissant de manière super-exponentielle comme $(d/2e)^{d/2}$, le volume de la boule unité ($R=1$) atteint son <strong>maximum absolu en $d = 5$ ($V_5 \approx 5{,}2638$)</strong> puis décroît inexorablement : lorsque $d \to \infty$, <strong>le volume de la boule unité tend exactement vers zéro ($\lim_{d\to\infty} V_d(1) = 0$)</strong> ! Pendant ce temps, le volume de l'hypercube circonscrit $[-1, 1]^d$ explose en $2^d$ et la distance du centre aux $2^d$ sommets vaut $\sqrt{d}$. Pour un point $\mathbf{X}$ tiré uniformément dans le cube, $\mathbb{E}\|\mathbf{X}\|_2^2=d/3$ : sa distance typique au centre est donc proche de $\sqrt{d/3}$, tandis que les sommets sont à $\sqrt{d}$. La majeure partie du volume se trouve hors de la boule unité, sans être concentrée dans de minuscules voisinages des sommets ; dans le célèbre <strong>paradoxe de l'empilement de sphères</strong>, la sphère centrale tangente aux $2^d$ sphères de rayon $1/2$ placées dans les orthants de $[-1,1]^d$ possède un rayon $r_c = \frac{\sqrt{d}-1}{2}$ qui dépasse $1$ dès $d = 10$ : <strong>la sphère enfermée au cœur du cube déborde hors des parois de l'hypercube</strong> !

$$
V_d(R) = \frac{\pi^{d/2}}{\Gamma\!\left(\frac{d}{2} + 1\right)} R^d, \qquad \lim_{d \to \infty} V_d(1) = 0, \qquad \frac{V_d\big((1-\varepsilon)R\big)}{V_d(R)} = (1 - \varepsilon)^d \le e^{-\varepsilon d} \xrightarrow{d\to\infty} 0
$$


---

## 2. Concentration de la mesure : oranges creuses et vecteurs aléatoires orthogonaux

Où se répartit le volume à l'intérieur d'une boule de grande dimension ? Le rapport de volume entre une boule intérieure de rayon $(1-\varepsilon)R$ et la boule totale étant $(1-\varepsilon)^d \le e^{-\varepsilon d}$, en dimension $d = 1000$, même pour $\varepsilon = 0{,}01$, les $99\%$ intérieurs du rayon ne contiennent que $0{,}99^{1000} \approx 0{,}000043$ du volume total ! Autrement dit, <strong>en général, une couche contenant une fraction fixe $1-\delta$ du volume a une épaisseur $R(1-\delta^{1/d}) \sim -R\log(\delta)/d = O(R/d)$, où $R$ est le rayon de la boule. Pour $d=1000$, une couche épaisse de $1\%$ du rayon contient environ $99{,}9957\%$ du volume.</strong>

De même, l'aire sur l'hypersphère présente une spectaculaire <strong>concentration équatoriale</strong> : pour tout pôle Nord fixé $\mathbf{p}$, la quasi-totalité de la surface de $S^{d-1}$ se concentre dans une bande de largeur $\pm O(1/\sqrt{d})$ autour de l'équateur. Il en résulte que deux vecteurs unitaires indépendants tirés uniformément au hasard $\mathbf{u}, \mathbf{v} \in S^{d-1}$ ont un produit scalaire $\langle \mathbf{u}, \mathbf{v} \rangle$ de variance $1/d$ ($\mathbb{P}(|\langle \mathbf{u}, \mathbf{v} \rangle| \ge \varepsilon) \le 2e^{-d\varepsilon^2/2}$) : <strong>en grande dimension, deux vecteurs unitaires indépendants et uniformes sont presque sûrement quasi orthogonaux ($\theta \approx 90^\circ$)</strong> ! Même la loi normale standard $\mathbf{x} \sim \mathcal{N}(\mathbf{0}, I_d)$ a sa densité maximale à l'origine $\mathbf{0}$, mais pour tout rayon fixe $R>0$, $\Pr(\|\mathbf{x}\|_2 \le R) \to 0$ lorsque $d \to \infty$ ; sa masse se concentre sur une coquille sphérique de rayon $\sqrt{d} \pm O(1)$, conformément au <strong>théorème de l'anneau gaussien (Gaussian Annulus Theorem)</strong> :

$$
\mathbb{P}\!\left( \big| \langle \mathbf{u}, \mathbf{v} \rangle \big| \ge \varepsilon \right) \le 2 \exp\!\left(-\frac{d \varepsilon^2}{2}\right), \qquad \|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^d x_i^2} = \sqrt{d} \pm \mathcal{O}(1) \quad (\mathbf{x} \sim \mathcal{N}(\mathbf{0}, I_d))
$$


```mermaid
flowchart TD
    accTitle: Géométrie de grande dimension : concentration et lemme JL
    accDescr: Le schéma résume la concentration, la coquille gaussienne, la perte de contraste et la projection JL.
    A["Espace de grande dimension<br/>R^d, d ≫ 100"]
    B["Concentration<br/>de la mesure"]
    C["Coquille mince :<br/>volume près du bord"]
    D["Équateur :<br/>vecteurs presque orthogonaux"]
    E["Coquille gaussienne :<br/>rayon ≈ √d"]
    F["Le contraste des distances<br/>tend vers zéro"]
    G["Fléau dimensionnel :<br/>voisins moins nets"]
    H["Lemme JL :<br/>m=O(ε^-2 log N)<br/>distances préservées"]
    A --> B
    B --> C
    B --> D
    B --> E
    A --> F
    F --> G
    B --> H

```

---

## 3. La malédiction de la dimensionnalité et l'effondrement du contraste des distances

Formulée par Richard Bellman en 1957, la <strong>malédiction de la dimensionnalité (Curse of Dimensionality)</strong> traduit l'explosion exponentielle de l'échantillonnage : un maillage régulier de pas $\varepsilon = 0{,}1$ sur $[0,1]^d$ comporte environ $N = 10^d$ cellules ($10^{100}$ en dimension $100$). Plus grave encore, Beyer et al. (1999) ont démontré l'<strong>effondrement du contraste des distances</strong>, sous des hypothèses adaptées sur les distributions des données et des requêtes : lorsque $d \to \infty$, l'écart relatif entre le plus proche voisin $D_{\min}$ et le point le plus éloigné $D_{\max}$ tend vers zéro ($\frac{D_{\max}^{(d)} - D_{\min}^{(d)}}{D_{\min}^{(d)}} \xrightarrow{p} 0$). Pour une requête, les distances aux points de données deviennent presque égales, ce qui peut compliquer la recherche naïve des $k$ plus proches voisins ($k$-NN). La hubness est un phénomène lié mais distinct, qui peut apparaître selon les conditions des données.

---

## 4. Le salut : hypothèse de la variété et lemme de projection aléatoire de Johnson-Lindenstrauss

Pourquoi l’apprentissage profond, les grands modèles de langage et les bases vectorielles fonctionnent-ils dans certaines tâches de grande dimension ? L’<strong>hypothèse de la variété (Manifold Hypothesis)</strong> suppose que certaines données peuvent se concentrer près d’un ensemble de faible dimension ; ce n’est pas une loi universelle et cette hypothèse doit être vérifiée pour chaque jeu de données et chaque tâche. Indépendamment, le <strong>lemme de Johnson-Lindenstrauss (1984)</strong> garantit une conservation approximative des distances d’un ensemble fini de points après une projection de dimension adaptée.

Pour un ensemble fini de $N$ points de $\mathbb{R}^d$ et $0<\varepsilon<1$, la projection aléatoire $f(\mathbf{x}) = \frac{1}{\sqrt{m}}R\mathbf{x}$, où $R$ est une matrice à entrées gaussiennes standard indépendantes, envoie les points dans un espace de dimension $m = O(\varepsilon^{-2} \log N)$ et préserve <strong>avec une forte probabilité</strong> les carrés de toutes les distances euclidiennes par paires à un facteur $(1 \pm \varepsilon)$ près. Cette borne ne dépend <strong>pas de la dimension ambiante $d$</strong> !

| Propriété géométrique & probabiliste | Intuition en basse dimension ($d = 2, 3$) | Réalité mathématique en grande dimension ($d \gg 100$) |
| :--- | :--- | :--- |
| <strong>Répartition du volume dans la boule</strong> | Réparti entre le centre et la surface | <strong>Pour toute fraction fixe $1-\delta$ du volume, l’épaisseur de la couche vaut $R(1-\delta^{1/d}) \sim -R\log(\delta)/d = O(R/d)$, soit une épaisseur proportionnelle au rayon divisée par $d$.</strong> |
| <strong>Angle entre deux vecteurs aléatoires</strong> | Distribué largement de $0^\circ$ à $180^\circ$ | <strong>Pour deux vecteurs unitaires indépendants et uniformes sur la sphère, $0<\varepsilon<1,\quad \mathbb{P}(|\langle \mathbf{u}, \mathbf{v} \rangle| < \varepsilon) \ge 1 - 2e^{-d\varepsilon^2/2}$ (presque orthogonaux en grande dimension)</strong> |
| <strong>Loi normale standard $\mathcal{N}(\mathbf{0}, I_d)$</strong> | Concentrée autour de la moyenne $\mathbf{0}$ | <strong>Pour tout rayon fixe $R>0$, $\Pr(\|\mathbf{X}\|_2 \le R) \to 0$ lorsque $d \to \infty$ ; la masse se concentre près du rayon $\sqrt{d}$.</strong> |
| <strong>Contraste $(D_{\max}-D_{\min})/D_{\min}$</strong> | Voisin proche et lointain bien distincts | <strong>Sous des hypothèses adaptées, dont des coordonnées indépendantes et identiquement distribuées, des moments adaptés et une taille d’échantillon fixe : l’écart relatif entre le point de données le plus proche et le plus lointain d’une requête fixe tend vers $0$</strong> |

$$
(1 - \varepsilon) \|\mathbf{x}_i - \mathbf{x}_j\|_2^2 \le \|f(\mathbf{x}_i) - f(\mathbf{x}_j)\|_2^2 \le (1 + \varepsilon) \|\mathbf{x}_i - \mathbf{x}_j\|_2^2, \qquad m = \mathcal{O}\!\left(\frac{\log N}{\varepsilon^2}\right)
$$


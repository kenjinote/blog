---
title: "Théorie des enchères et théorie des jeux : Le mécanisme de Vickrey, les enchères de fréquences et l'économie publicitaire moderne"
slug: "auction-theory-game-theory-vickrey-mechanism-design-guide"
date: 2026-10-13T03:00:00+09:00
lastmod: 2026-10-13T03:00:00+09:00
author: "Kenji"
description: "Analyse économique et mathématique approfondie de la théorie des enchères et de la conception de mécanismes. Les quatre formats canoniques, la preuve de la stratégie dominante de vérité dans l'enchère au second prix de Vickrey, le théorème d'équivalence des revenus, la malédiction du vainqueur, les enchères spectrales de la FCC et les enchères au second prix généralisées (GSP) de Google."
categories:
  - "Économie"
  - "Mathématiques"
  - "Théorie des jeux"
  - "Informatique"
tags:
  - "Théorie des enchères"
  - "Théorie des jeux"
  - "Conception de mécanismes"
  - "Enchère de Vickrey"
  - "Enchères de fréquences"
  - "Équilibre de Nash"
math: true
image: "eyecatch.jpg"
draft: false
---

Dans les cent millisecondes qui séparent la saisie d'une requête sur Google de l'affichage des résultats, des milliers de serveurs exécutent des centaines de millions d'**enchères algorithmiques en temps réel (Real-Time Bidding, RTB)**. Les revenus colossaux de géants comme Alphabet ou Meta reposent entièrement sur les mathématiques de la théorie des jeux et la théorie des enchères.

De même, le déploiement mondial de la 4G et de la 5G a été rendu possible grâce aux **enchères ascendantes simultanées à tours multiples (SMRA)**, conçues pour allouer le spectre électromagnétique. Leurs créateurs, Paul Milgrom et Robert Wilson, ont reçu le prix Nobel d'économie en 2020.

L'analyse des enchères est la science de l'ingénierie des marchés : elle démontre comment des règles mathématiques rigoureuses peuvent canaliser la poursuite d'intérêts privés vers l'optimalité collective sous asymétrie d'information.

```mermaid
timeline
    title Évolution de la théorie des enchères
    1961 : William Vickrey formalise l'enchère sous pli scellé au second prix et l'incitation à la vérité
    Années 1970 : Robert Wilson modélise la valeur commune et la malédiction du vainqueur
    1981 : Roger Myerson formule le théorème d'équivalence des revenus (RET)
    1994 : La FCC américaine lance les enchères de fréquences radioélectriques conçues par Milgrom et Wilson
    1996 : Prix Nobel d'économie décerné à William Vickrey
    2002 : Google intègre l'enchère au second prix généralisée (GSP) dans AdWords
    2020 : Prix Nobel d'économie décerné à Paul Milgrom et Robert Wilson
```

---

## 1. Les quatre formats d'enchères et les structures d'information

Une enchère est un mécanisme de marché qui détermine une allocation et un paiement à partir des offres des participants.

```mermaid
flowchart TD
    subgraph Quatre formats canoniques
        A[Enchères ouvertes] --> A1[Anglaise: prix croissant]
        A --> A2[Hollandaise: prix décroissant]
        B[Offres sous pli scellé] --> B1[Premier prix: le gagnant paie son offre]
        B --> B2[Second prix / Vickrey: le gagnant paie la deuxième offre]
    end
```

### 1.1 Règles des quatre formats
1. **L'enchère anglaise (ascendante)** : Le prix monte jusqu'à ce qu'il ne reste qu'un seul enchérisseur.
2. **L'enchère hollandaise (descendante)** : L'horloge fait baisser le prix jusqu'à ce que le premier acheteur se manifeste.
3. **L'enchère sous pli scellé au premier prix (FPSB)** : Les offres sont secrètes ; le gagnant paie le montant exact de son offre.
4. **L'enchère sous pli scellé au second prix (SPSB / Vickrey)** : Le gagnant paie **le montant de la deuxième meilleure offre soumise**.

### 1.2 Équivalence stratégique
- **Enchère hollandaise et enchère au premier prix** : dans l'enchère hollandaise, le participant choisit le prix auquel arrêter l'horloge avant de connaître les offres rivales. Cette décision équivaut à choisir une offre unique dans une enchère au premier prix.
- **Enchère anglaise et enchère au second prix** : avec des valeurs privées, l'enchère anglaise se termine lorsque le participant ayant la deuxième valeur la plus élevée se retire. Le résultat est proche de celui d'une enchère de Vickrey.

### 1.3 Structure d'information : valeurs privées et valeur commune
- **Valeurs privées indépendantes (IPV)** : chaque enchérisseur connaît sa propre valeur subjective $v_i$ ; connaître les valeurs des autres ne change pas cette valeur.
- **Valeur commune** : la valeur objective $V$ est identique pour tous, mais inconnue. Chaque participant reçoit un signal bruité $s_i=V+\epsilon_i$ ; les informations sur les concurrents peuvent modifier son estimation.

---

## 2. Le génie de William Vickrey : Révélation de la vérité

William Vickrey a démontré en 1961 que déclarer sa vraie valeur ($b_i = v_i$) est une **stratégie faiblement dominante** dans l'enchère au second prix.

```mermaid
flowchart TD
    subgraph Preuve de l'enchère de Vickrey
        Truth[Stratégie sincère: b_i = v_i]
        Truth --> Over[Surévaluer b_i > v_i<br/>Ne réduit pas le prix à payer et crée un risque de perte nette si l'adversaire offre plus que v_i!]
        Truth --> Under[Sous-évaluer b_i < v_i<br/>Ne réduit pas le prix en cas de gain et fait perdre des opportunités rentables!]
        Truth --> Dominance[Résultat: Dire la vérité domine toute tentative de manipulation stratégique]
    end
```

### 2.1 Preuve mathématique de la stratégie faiblement dominante
Soit $v_i$ la vraie valeur de l'enchérisseur et $B_{-i}=\max_{j\ne i}b_j$ la meilleure offre rivale. Son gain est :
$$
\pi_i=\begin{cases}v_i-B_{-i}&\text{si }b_i>B_{-i}\\0&\text{si }b_i<B_{-i}\end{cases}
$$

#### Cas 1 : surestimer sa valeur ($b_i'>v_i$)
Si $B_{-i}<v_i$, l'offre sincère et l'offre trop élevée gagnent au même prix. Si $B_{-i}\ge b_i'$, elles perdent toutes deux. Mais si $v_i<B_{-i}<b_i'$, la surestimation seule fait gagner et produit un gain négatif $v_i-B_{-i}<0$.

#### Cas 2 : sous-estimer sa valeur ($b_i''<v_i$)
Si $B_{-i}<b_i''$, les deux offres gagnent au même prix ; si $B_{-i}\ge v_i$, elles perdent toutes deux. Si $b_i''<B_{-i}<v_i$, l'offre sincère aurait remporté un surplus positif, tandis que la sous-enchère fait perdre cette occasion.

#### Conclusion
La déclaration sincère ne donne jamais un gain inférieur et peut être strictement meilleure. La règle de départage des égalités doit être précisée séparément.

### 2.2 La révolution de la conception des mécanismes
Dans une enchère au premier prix, offrir sa valeur réelle donne un surplus nul en cas de victoire : $v_i-v_i=0$. Les enchérisseurs réduisent donc leur offre (bid shading) et tentent d'anticiper les offres rivales. La règle de Vickrey sépare le paiement de l'offre du gagnant et le lie aux offres des autres participants.

### 2.3 Extension à plusieurs biens : le mécanisme VCG
Edward Clarke (1971) et Theodore Groves (1973) ont étendu l'idée de Vickrey aux allocations de plusieurs biens et aux biens publics. Le **mécanisme Vickrey-Clarke-Groves (VCG)** choisit l'allocation maximisant le surplus total déclaré :

```mermaid
flowchart TD
    Allocation[Choisir l'allocation qui maximise le surplus déclaré] --> Payment[Calculer le paiement selon la règle pivot de Clarke]
    Payment --> Externality[Le participant paie l'externalité imposée aux autres]
```

#### Formule de la règle pivot de Clarke
Soient $N$ l'ensemble des participants, $X$ celui des allocations possibles et $v_i(x)$ la valeur de l'allocation $x$ pour le participant $i$. VCG choisit :
$$x^*=\arg\max_{x\in X}\sum_{j\in N}v_j(x)$$
Le paiement du participant $i$ est :
$$P_i=\max_{x\in X}\sum_{j\ne i}v_j(x)-\sum_{j\ne i}v_j(x^*)$$
Il correspond à la baisse du surplus des autres participants causée par la présence de $i$.

#### Pourquoi VCG n'est-il pas utilisé partout ?
En pratique, VCG est exposé à la collusion, ne garantit pas de recettes au vendeur et peut demander un calcul très difficile (parfois NP-difficile) lorsque de nombreux biens et combinaisons sont possibles.

Comme le prix payé est déconnecté de l'offre du vainqueur et dépend uniquement de celle du rival immédiat ($B_{-i}$), le participant est libéré de tout calcul spéculatif.

---

## 3. Le théorème d'équivalence des revenus (RET)

Le théorème d'équivalence des revenus (RET) compare les recettes attendues du vendeur sous des hypothèses précises.

### 3.1 Énoncé formel du théorème
Supposons que $n$ enchérisseurs soient neutres au risque et que leurs valeurs privées soient indépendantes, identiquement distribuées sur $[\underline v,\bar v]$. Les mécanismes qui attribuent toujours le bien à la valeur la plus élevée et donnent un surplus attendu nul au type de valeur minimale produisent le même revenu attendu au vendeur et le même surplus attendu pour chaque enchérisseur.

```mermaid
flowchart LR
    Assumptions[Neutralité au risque, valeurs i.i.d., allocation efficace] --> RET[Théorème d'équivalence des revenus]
    RET --> Result[Même revenu attendu sous ces hypothèses]
```

### 3.2 Intuition : la réduction stratégique des offres
Dans une enchère au second prix, le gagnant paie la deuxième offre la plus élevée. Dans une enchère au premier prix, il paie sa propre offre et la réduit pour conserver un surplus en cas de victoire. Sous les hypothèses du théorème, ces règles différentes donnent le même revenu attendu. L'aversion au risque ou l'asymétrie d'information peut modifier ce résultat.

### 3.3 Dérivation de l'équilibre symétrique au premier prix
#### Modèle
Supposons $n$ enchérisseurs dont les valeurs sont tirées indépendamment selon $U[0,1]$ et qui utilisent la même stratégie strictement croissante $b(v)$. Un enchérisseur de valeur $v$ qui se comporte comme s'il avait la valeur $r$ gagne avec probabilité $r^{n-1}$ ; son gain espéré est :
$$E[\pi(r;v)]=(v-b(r))r^{n-1}$$
À l'équilibre, $r=v$ maximise ce gain :
$$\left.\frac{\partial E[\pi(r;v)]}{\partial r}\right|_{r=v}=0$$
La dérivation donne :
$$(n-1)v\cdot v^{n-2}-b'(v)v^{n-1}-(n-1)b(v)v^{n-2}=0$$
donc
$$vb'(v)+(n-1)b(v)=(n-1)v$$
En multipliant par le facteur intégrant $v^{n-2}$ :
$$\frac{d}{dv}[v^{n-1}b(v)]=(n-1)v^{n-1}$$
L'intégration de $0$ à $v$, avec $b(0)=0$, donne :
$$v^{n-1}b(v)=\int_0^v(n-1)t^{n-1}dt=\frac{n-1}{n}v^n$$
Ainsi :
$$b(v)=\frac{n-1}{n}v$$
#### Interprétation économique
Avec deux enchérisseurs, $b(v)=v/2$. À mesure que le nombre d'enchérisseurs augmente, $(n-1)/n$ tend vers un : une concurrence plus forte réduit l'intérêt de sous-enchérir fortement.

## 4. Enchères à valeur commune et malédiction du vainqueur

### 4.1 Le gagnant a souvent le signal le plus optimiste
Dans une enchère à valeur commune, la valeur réelle $V$ est identique pour tous mais inconnue. Chaque participant reçoit un signal bruité $X_i=V+\epsilon_i$. Le gagnant a souvent le signal le plus élevé : c'est un effet de sélection conditionné par la victoire, et non la garantie d'une erreur positive dans chaque cas.
$$\max_jX_j=V+\max_j\epsilon_j$$

```mermaid
flowchart TD
    Value[Valeur réelle commune V, inconnue] --> Signals[Signaux bruités des enchérisseurs]
    Signals --> Winner[Le signal le plus élevé peut gagner]
    Winner --> Selection[La valeur attendue conditionnelle à la victoire peut être plus faible]
```

Un enchérisseur rationnel tient compte du fait que les signaux concurrents étaient probablement inférieurs au sien. Il évalue donc le bien conditionnellement à sa victoire :
$$b_i(x_i)\approx E[V\mid X_i=x_i,\ X_i\ge X_j\text{ pour tout }j\ne i]$$

### 4.2 Ajuster l'offre à partir des signaux
Dans une enchère anglaise, le retrait des concurrents apporte des informations supplémentaires et peut réduire l'incertitude ainsi que l'effet de la malédiction du vainqueur.

### 4.3 L'enchère néo-zélandaise de fréquences de 1990
L'enchère de fréquences néo-zélandaise de 1990 illustre l'importance de la conception. Un [rapport du Radio Spectrum Management de Nouvelle-Zélande](https://www.rsm.govt.nz/assets/Uploads/documents/8380f2d85e/spectrum-auction-design-in-new-zealand.pdf) cite une offre gagnante de 100 000 NZ$ face à une deuxième offre de seulement 6 NZ$ ; il évoque notamment un marché très peu fourni, le manque d'information sur la valeur et l'absence de prix de réserve dans certains cas. [John McMillan rapporte dans le Journal of Economic Perspectives de l'American Economic Association](https://www.aeaweb.org/articles?id=10.1257/jep.8.3.145) qu'un étudiant de l'Université d'Otago a offert 1 NZ$ pour une licence de télévision dans une petite ville et n'a rien payé faute d'autre offre. La règle du second prix ne suffit donc pas à garantir des recettes publiques.

---

## 5. Enchères de fréquences de la FCC et travaux de Milgrom et Wilson

Avant les années 1990, la Federal Communications Commission (FCC) attribuait des fréquences notamment par des procédures administratives et des loteries. En 1994, elle a lancé une nouvelle conception avec l'aide de Robert Wilson, Paul Milgrom et d'autres chercheurs.

```mermaid
flowchart TD
    Start[Proposer plusieurs licences simultanément] --> Round[Enchérir en plusieurs tours]
    Round --> Info[Les informations des tours donnent un retour]
    Info --> Package[Adapter les offres sur les licences complémentaires]
    Package --> Continue{Une nouvelle offre arrive-t-elle ?}
    Continue -- Oui --> Round
    Continue -- Non --> End[Fin de l'enchère]
```

### 5.1 Conception de l'enchère ascendante simultanée à tours multiples (SMRA)
La SMRA propose simultanément plusieurs licences régionales sur plusieurs tours. Des règles d'activité empêchent les participants d'attendre jusqu'à la fin. Les entreprises peuvent adapter leurs offres lorsque des licences sont complémentaires, ce qui réduit le risque de gagner une licence isolée sans obtenir le lot souhaité. Les tours apportent aussi des informations sur la demande des autres participants. Les enchères de la FCC ont contribué à une attribution plus efficace du spectre ; Milgrom et Wilson ont reçu le prix Nobel d'économie en 2020 pour leurs travaux sur la théorie des enchères.

## 6. Publicité numérique et enchères GSP

La publicité sur les moteurs de recherche est une application importante de la théorie des enchères. Le modèle Generalized Second Price (GSP) est influent, mais les règles concrètes varient selon les plateformes et les périodes.

```mermaid
flowchart TD
    Query[Recherche de l'utilisateur] --> Match[Sélection des annonces pertinentes]
    Match --> Rank[Calcul du classement selon l'offre et la qualité]
    Rank --> Slots[Attribution des emplacements]
    Slots --> Price[Prix nécessaire pour dépasser le rang suivant]
```

### 6.1 Qu'est-ce que l'enchère au second prix généralisée (GSP) ?
Pour plusieurs emplacements dont le taux de clic diminue, avec $\alpha_1>\alpha_2>\dots$, les annonces sont classées à l'aide d'un score. Dans une représentation simplifiée :
$$\text{Ad Rank}_i=b_iq_i$$
L'annonceur en position $k$ paie par clic environ le montant nécessaire pour dépasser le score du concurrent suivant :
$$\text{CPC}_k=\frac{\text{Ad Rank}_{k+1}}{q_k}+0{,}01\ \text{dollar}$$

### 6.2 Incitations et limites de GSP
En général, GSP n'a pas de stratégie dominante de déclaration sincère comme l'enchère de Vickrey ou le mécanisme VCG. Sous certaines hypothèses, elle peut présenter un équilibre local sans envie (Locally Envy-Free Equilibrium), mais ses propriétés stratégiques ne sont pas pour autant identiques à celles de VCG.

### 6.3 Header bidding et retour aux enchères au premier prix
Le header bidding permet aux éditeurs de solliciter simultanément plusieurs acheteurs de publicité, au lieu de les contacter l'un après l'autre selon une chaîne en cascade (waterfall). Cette évolution a favorisé l'usage des enchères au premier prix. Les modalités diffèrent selon les plateformes et les périodes.

```mermaid
flowchart TD
    Waterfall[Demandes successives] --> Limit[Tous les acheteurs ne sont pas en concurrence simultanée]
    Limit --> Header[Header bidding recueille des offres en parallèle]
    Header --> FirstPrice[Usage accru des enchères au premier prix]
```

## 7. Leçons actuelles et perspectives

La théorie des enchères montre qu'il est possible de concevoir des règles qui rapprochent les incitations des participants d'une allocation socialement utile. Aucun format n'est optimal dans tous les contextes : il faut considérer l'information, la concurrence, les risques, le coût de calcul et les objectifs publics.

| Concept | Application | Leçon de conception |
| :--- | :--- | :--- |
| Enchère de Vickrey | Paiement déterminé par les offres concurrentes | Séparer l'offre du paiement peut encourager une déclaration sincère. |
| Équivalence des revenus | Comparaison des achats et des enchères | Examiner les hypothèses et les incitations, pas seulement la règle visible. |
| Malédiction du vainqueur | Ressources et acquisitions d'entreprises | Tenir compte de l'information révélée par le fait même de gagner. |
| SMRA | Attribution de licences complémentaires | Les retours entre les tours aident à adapter les offres. |
| GSP | Publicité numérique | Comprendre ensemble le classement, la qualité et le prix. |

### Conclusion
Les enchères de Vickrey, l'équivalence des revenus, la malédiction du vainqueur, la SMRA et la publicité numérique montrent que les règles de marché sont une technologie économique à part entière. Une bonne conception associe les propriétés mathématiques du mécanisme à son contexte institutionnel et aux limites de sa mise en œuvre.

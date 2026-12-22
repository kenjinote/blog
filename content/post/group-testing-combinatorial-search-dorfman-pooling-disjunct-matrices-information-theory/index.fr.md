---
title: "Pourquoi mélanger les échantillons permet de détecter les positifs en moins de tests : Mathématiques du Group Testing et de la recherche combinatoire"
description: "Exploration mathématique approfondie du Group Testing et de la recherche combinatoire : du pooling à deux étapes de Robert Dorfman (1943) et de la borne inférieure de Shannon au problème des 12 pièces, aux matrices disjonctives de Kautz-Singleton, aux codes de Reed-Solomon et à l'acquisition comprimée (Compressed Sensing)."
slug: "group-testing-combinatorial-search-dorfman-pooling-disjunct-matrices-information-theory"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathématiques et Informatique"
tags:
  - "Combinatorics"
  - "Information Theory"
  - "Group Testing"
  - "Algorithms"
  - "Mathematics"
math: true
draft: false
---

Supposons qu'une seule personne infectée se cache au sein d'une population de $1\,000$ individus. Combien de tests faut-il effectuer pour identifier cette personne avec une certitude de $100\,\%$ ?

L'intuition suggère de tester les $1\,000$ personnes une par une, soit $1\,000$ tests. Pourtant, les mathématiques et la théorie de l'information donnent une réponse très différente. Si l'on peut mélanger des prélèvements de sorte qu'un test réponde à la question binaire *« Ce mélange contient-il au moins un échantillon positif ? »*, alors <strong>une recherche adaptative par dichotomie ne nécessite que $10$ tests</strong>. Plus étonnant encore : même si le plan de mélange est fixé à l'avance et que tous les tests sont effectués simultanément en une seule série non adaptative, quelques dizaines de tests suffisent à identifier l'individu positif.

Cette discipline, au carrefour des probabilités, de la combinatoire, de la théorie des codes et de la théorie de l'information, s'appelle le <strong>test de groupe (Group Testing)</strong> ou la <strong>recherche combinatoire (Combinatorial Search)</strong>. Nous en développons les mathématiques depuis l'article fondateur de Robert Dorfman en 1943 et les bornes de Shannon jusqu'au problème des 12 pièces, aux matrices $d$-disjonctives de Kautz-Singleton, aux codes de Reed-Solomon, au <strong>Compressed Sensing</strong> et au dépistage génomique P-BEST.

---

## 1. La percée de 1943 : le pooling à deux étapes de Robert Dorfman

### 1.1 La Seconde Guerre mondiale et le goulot d'étranglement du test de Wassermann

L'histoire mathématique du test de groupe débute en décembre 1943, lorsque le statisticien américain <strong>Robert Dorfman</strong> publie dans *The Annals of Mathematical Statistics* son article fondateur de six pages, *"The Detection of Defective Members of Large Populations"*.

Pendant la Seconde Guerre mondiale, l'armée américaine devait dépister la syphilis chez des millions de conscrits au moyen du test sanguin de Wassermann. Comme la prévalence $p$ était faible (environ $0{,}01$ à $0{,}001$), les tests individuels servaient dans plus de $99\,\%$ des cas à confirmer un résultat négatif.

Dorfman proposa de répartir les $N$ individus en groupes disjoints, ou pools, de taille $k$.

### 1.2 L'algorithme de Dorfman à deux étapes

Supposons que chaque personne soit positive indépendamment avec probabilité $p$ et négative avec $q=1-p$.

1. <strong>Étape 1 (test du pool)</strong> : mélanger les $k$ prélèvements et tester le mélange une fois.
   - Si le pool est négatif, les $k$ personnes sont confirmées négatives avec ce seul test.
   - Si le pool est positif, au moins une personne est positive et l'on passe à la deuxième étape.
2. <strong>Étape 2 (tests individuels)</strong> : tester séparément les $k$ prélèvements d'origine du pool positif. Le total pour ce pool est alors $1+k$ tests.

```mermaid
flowchart TD
    A["Répartir N échantillons en pools disjoints de taille k"] --> B["Étape 1 : tester le mélange des k échantillons"]
    B --> C{"Résultat du test de pool ?"}
    C -- "Négatif : probabilité (1 - p)^k" --> D["Les k personnes sont confirmées négatives<br/>(1 test au total)"]
    C -- "Positif : probabilité 1 - (1 - p)^k" --> E["Étape 2 : tester individuellement les k personnes<br/>(1 + k tests au total)"]
```

### 1.3 Nombre attendu de tests et taille optimale du pool $k^*$

La probabilité que les $k$ personnes soient toutes négatives vaut $(1-p)^k$. Le nombre attendu de tests pour un pool est donc :

$$\mathbb{E}[T_{\text{pool}}]=1\cdot(1-p)^k+(1+k)\left[1-(1-p)^k\right]=1+k\left[1-(1-p)^k\right]$$

En divisant par $k$, on obtient le nombre attendu de tests par personne :

$$f(k)=\frac{\mathbb{E}[T]}{N}=\frac{1}{k}+1-(1-p)^k$$

Lorsque $p\ll1$ et $kp\ll1$, le développement de Taylor donne $(1-p)^k\approx1-kp$, donc :

$$f(k)\approx\frac{1}{k}+kp$$

Le premier terme représente le coût du test initial par personne; le second estime le coût des tests individuels déclenchés par les pools positifs. En traitant $k$ comme une variable continue et en annulant la dérivée, on trouve :

$$\frac{d}{dk}\left(\frac{1}{k}+kp\right)=-\frac{1}{k^2}+p=0\implies k^*\approx\frac{1}{\sqrt{p}}$$

En substituant cette taille optimale, on obtient le coût minimal approximatif :

$$\frac{\mathbb{E}[T]_{\min}}{N}\approx2\sqrt{p}$$

> [!TIP]
> <strong>Loi de la racine carrée de Dorfman et précision de Finucan</strong> : En gardant le terme du second ordre $(1-p)^k\approx1-kp+\frac{k(k-1)}{2}p^2$, l'approximation de Finucan (1964) pour l'optimum entier devient $k^*\approx1/\sqrt{p}+1/2$.

### 1.4 Exemples numériques de réduction du nombre de tests

- Pour $p=0{,}01$ ($1\,\%$), la taille optimale approchée est $10$ et l'optimum entier est $11$. Le coût vaut environ $0{,}20$ test par personne (valeur exacte $0{,}1956$), soit $196$ tests pour $1\,000$ personnes au lieu de $1\,000$ : une réduction de $80{,}4\,\%$.
- Pour $p=0{,}0001$ ($0{,}01\,\%$), l'optimum approché est $100$ (l'optimum entier exact est $101$) et le coût est de $0{,}02$ test par personne, soit une réduction de $98\,\%$.

| Prévalence $p$ | Proportion positive | Optimum asymptotique $1/\sqrt{p}$ | Optimum entier $k^*$ | Tests attendus / personne | Tests pour $1\,000$ personnes | Réduction |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $0{,}10$ | $1$ sur $10$ | $3{,}16$ | $4$ | $0{,}5939$ | $594$ | $40{,}6\,\%$ |
| $0{,}05$ | $1$ sur $20$ | $4{,}47$ | $5$ | $0{,}4262$ | $426$ | $57{,}4\,\%$ |
| $0{,}01$ | $1$ sur $100$ | $10{,}0$ | $11$ | $0{,}1956$ | $196$ | <strong>$80{,}4\,\%$</strong> |
| $0{,}001$ | $1$ sur $1\,000$ | $31{,}6$ | $32$ | $0{,}0628$ | $63$ | <strong>$93{,}7\,\%$</strong> |
| $0{,}0001$ | $1$ sur $10\,000$ | $100{,}0$ | $101$ | $0{,}01995$ | $20$ | <strong>$98{,}0\,\%$</strong> |

En 1957, Andrew Sterrett améliora la deuxième étape : dans un pool positif, on teste les échantillons individuellement jusqu'au premier positif, puis on regroupe les échantillons restants en un mini-pool. Si celui-ci est négatif, un seul test supplémentaire suffit. À faible prévalence, le coût asymptotique passe d'environ $2\sqrt{p}$ à $\sqrt{2p}\approx1{,}414\sqrt{p}$ tests par personne.

---

## 2. Bornes inférieures de la théorie de l'information

Combien de tests faut-il au minimum, même avec des algorithmes à plusieurs étapes ou des mélanges sophistiqués ? La combinatoire et la théorie de l'information imposent des limites fondamentales.

### 2.1 Borne de comptage combinatoire

Supposons qu'il y ait exactement $d$ échantillons positifs parmi $N$ ($S\subset[N]$, $|S|=d$). Il existe $\binom{N}{d}$ ensembles possibles. Un test demande si un sous-ensemble $Q$ contient au moins un élément positif et ne renvoie qu'un bit. Pour distinguer tous les cas sans erreur, il faut donc :

$$2^T\ge\binom{N}{d}\implies T\ge\log_2\binom{N}{d}$$

S'il y a au plus $d$ positifs, il existe $\sum_{i=0}^{d}\binom{N}{i}$ états possibles. Pour $d\ll N$, la borne asymptotique est :

$$T\ge\log_2\binom{N}{d}=d\log_2\frac{N}{d}+O(d)$$

### 2.2 Borne d'entropie de Shannon dans le modèle probabiliste

Supposons que chaque personne soit positive indépendamment avec probabilité $p$. Le vecteur d'état $\mathbf{X}=(X_1,\ldots,X_N)$ est formé de variables de Bernoulli indépendantes; son entropie totale vaut :

$$H(\mathbf{X})=\sum_{i=1}^{N}H(X_i)=N H_2(p),\qquad H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$$

Un résultat binaire apporte au plus un bit. Une reconstruction sans erreur doit donc satisfaire :

$$\mathbb{E}[T]\ge N H_2(p)\implies\frac{\mathbb{E}[T]}{N}\ge H_2(p)$$

Pour $p\ll1$, le développement de l'entropie donne :

$$H_2(p)\approx p\log_2\frac{1}{p}+\frac{p}{\ln2}$$

En posant $d=Np$, le terme principal redevient $d\log_2(N/d)$. Si l'on accepte une faible probabilité d'erreur, l'inégalité de Fano fournit une borne proche.

> [!IMPORTANT]
> <strong>Écart entre Dorfman et la limite informationnelle</strong> : Pour $N=1\,000$ et un positif ($d=1$, $p=0{,}001$), les tests individuels en demandent $1\,000$. Le procédé de Dorfman en requiert environ $2\sqrt{Nd}\approx63$, alors que la borne de comptage n'en exige que $\lceil\log_2\binom{1000}{1}\rceil=10$. Des étapes adaptatives supplémentaires ou des plans non adaptatifs plus élaborés peuvent réduire cet écart.

---

## 3. Test de groupe adaptatif et conception non adaptative

### 3.1 Recherche dichotomique et division généralisée de Hwang

Dans le <strong>test de groupe adaptatif</strong>, chaque pool dépend des résultats précédents. Avec un seul positif parmi $N$ personnes, la dichotomie divise les candidats par deux à chaque test et en demande $\lceil\log_2N\rceil$; pour $N=1\,000$, cela en fait $10$.

Pour $d>1$, répéter une recherche séparée coûterait environ $d\log_2N$. L'algorithme de division généralisée de Frank K. Hwang (1972) choisit parmi les $n$ candidats non classés un pool de taille $2^\alpha$, avec $\alpha=\left\lfloor\log_2\frac{n-d+1}{d}\right\rfloor$. Cette taille est de l'ordre de $n/d$. Un pool négatif élimine ses éléments en un test; un pool positif est traité par dichotomie pour localiser un positif. Au total :

$$T\le d\log_2\frac{N}{d}+O(d)$$

Cette quantité atteint l'ordre de la borne combinatoire. Dans le modèle probabiliste, l'algorithme récursif de Sobel et Groll (1959), fondé sur la programmation dynamique, se rapproche aussi de la borne d'entropie $NH_2(p)$.

### 3.2 Le problème des 12 pièces : information ternaire

Parmi $12$ pièces d'apparence identique, une seule est fausse et peut être plus lourde ou plus légère. Il y a $24$ hypothèses. Une balance à deux plateaux a trois résultats : gauche plus lourd $(-1)$, équilibre $(0)$ ou droite plus lourde $(+1)$. Trois pesées distinguent au plus :

$$3^T=3^3=27\ge24$$

Peser $6$ pièces contre $6$ ne convient pas : l'équilibre est impossible et chaque autre résultat laisse $12$ hypothèses, alors que deux pesées ne distinguent que $3^2=9$ cas. On pèse plutôt $\{1,2,3,4\}$ contre $\{5,6,7,8\}$, en laissant $\{9,10,11,12\}$ de côté. Chaque résultat correspond alors à huit hypothèses.

1. **Première pesée : $\{1,2,3,4\}$ contre $\{5,6,7,8\}$.**
   - **Équilibre :** les pièces $1$ à $8$ sont authentiques; la fausse est parmi $9$ à $12$. À la deuxième pesée, comparer les vraies pièces $1,2,3$ à $9,10,11$. Si la balance est équilibrée, la pièce $12$ est fausse; la comparer à une vraie pièce lors de la troisième pesée détermine si elle est plus lourde ou plus légère. En cas de déséquilibre, son sens indique si l'une de $9,10,11$ est lourde ou légère; comparer $9$ à $10$ à la troisième pesée, et si elles sont égales, c'est $11$.
   - **La gauche descend :** les possibilités sont $1H,2H,3H,4H,5L,6L,7L,8L$; $H$ signifie lourde et $L$ légère. Les pièces $9$ à $12$ sont authentiques.
2. **Deuxième pesée après une inclinaison à gauche : $\{1,2,5\}$ contre $\{3,6,9\}$**, la pièce $9$ étant vraie et $4,7,8$ restant de côté.
   - **La gauche descend :** il reste $1H,2H,6L$. Comparer $1$ à $2$ lors de la troisième pesée : la plus lourde est fausse; si elles s'équilibrent, $6$ est la fausse, plus légère.
   - **La droite descend :** il reste $3H,5L$. Comparer $3$ à la vraie pièce $9$.
   - **Équilibre :** il reste $4H,7L,8L$. Comparer $7$ à $8$ : la plus légère est fausse; si elles s'équilibrent, $4$ est plus lourde.

Une inclinaison à droite lors de la première pesée se traite symétriquement.

> [!NOTE]
> La borne de comptage ne suffit pas à garantir la résolution de $13$ pièces en trois pesées, même si $2\cdot13=26\le27$. Sans pièce authentique de référence, la première pesée doit placer le même nombre $k$ de pièces de chaque côté. Pour qu'une inclinaison laisse au plus neuf hypothèses, il faut $2k\le9$, donc $k\le4$. Mais alors au moins $13-2k\ge5$ pièces restent à l'écart; si la balance s'équilibre, cela laisse au moins $2(13-2k)\ge10$ hypothèses, trop pour les deux pesées restantes.

### 3.3 Pourquoi l'adaptation est difficile dans les laboratoires de PCR

Une analyse RT-PCR dure environ deux à trois heures. Avec dix étapes adaptatives, chaque nouveau mélange doit attendre le résultat précédent et le diagnostic peut prendre une trentaine d'heures. Ouvrir et transférer les échantillons à répétition augmente aussi le travail et le risque de contamination. Les plans non adaptatifs fixent les pools à l'avance et exécutent tous les tests en parallèle en une seule série.

---

## 4. Test de groupe non adaptatif et matrices $d$-disjonctives

### 4.1 Matrice de pools $\mathbf{M}$ et superposition OU booléenne

William H. Kautz et Richard C. Singleton (1964) ont formalisé le test non adaptatif au moyen d'une matrice binaire $T\times N$. $M_{i,j}=1$ signifie que l'échantillon $j$ appartient au pool $i$; $x_j=1$ indique que l'échantillon est positif. Le résultat du pool $i$ est :

$$y_i=\bigvee_{j=1}^{N}(M_{i,j}\land x_j)=\bigvee_{j\in S}M_{i,j}\qquad(i=1,2,\ldots,T)$$

Sous forme vectorielle, le résultat est la superposition OU des colonnes du jeu positif $S$, avec $|S|\le d$ :

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

### 4.2 Matrices $d$-séparables et $d$-disjonctives

Le support d'une colonne est l'ensemble de ses lignes égales à $1$. Une matrice est <strong>$d$-séparable</strong> si les superpositions OU de deux ensembles distincts de colonnes, chacun de taille au plus $d$, sont différentes :

$$\bigcup_{j\in S_1}\operatorname{supp}(\mathbf{M}_{*,j})\ne\bigcup_{j\in S_2}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(S_1\ne S_2,\ |S_1|,|S_2|\le d)$$

Le jeu positif est alors unique, même si une recherche exhaustive peut coûter jusqu'à $O(N^d)$. Une matrice est <strong>$d$-disjonctive</strong> si le support de toute colonne négative $j_0\notin S$ n'est pas contenu dans l'union des supports de jusqu'à $d$ colonnes positives :

$$\operatorname{supp}(\mathbf{M}_{*,j_0})\not\subseteq\bigcup_{j\in S}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(|S|\le d,\ j_0\notin S)$$

Pour chaque échantillon négatif, il existe ainsi un <strong>test témoin</strong> (une ligne $i^*$) auquel il participe, mais auquel aucun positif ne participe : $M_{i^*,j_0}=1$ et $y_{i^*}=0$.

```mermaid
flowchart TD
    subgraph DisjunctFR["Structure géométrique d'une matrice d-disjonctive"]
        ColS["Superposition OU des d colonnes positives<br/>y = ⋁_{j ∈ S} M_{*, j}"]
        ColJ["Colonne d'un échantillon négatif j0 ∉ S<br/>M_{*, j0}"]
        Witness["Une ligne témoin i* existe :<br/>M_{i*, j0} = 1 ET y_{i*} = 0 (test négatif)"]
        ColS --> Witness
        ColJ --> Witness
        Witness --> Result["L'échantillon négatif n'est pas masqué par S :<br/>décodage COMP en O(TN), sans faux positifs"]
    end
```

### 4.3 Décodage COMP, DD et SCOMP

Avec une matrice $d$-disjonctive, <strong>COMP (Combinatorial Orthogonal Matching Pursuit)</strong> retrouve les positifs en temps $O(TN)$ : il élimine tous les échantillons présents dans au moins un test négatif. Les échantillons restants sont exactement les positifs, car chaque colonne négative possède un test témoin.

Pour des matrices probabilistes sans garantie de disjonction parfaite, on peut employer des variantes. <strong>DD (Definite Defectives)</strong> élimine d'abord les négatifs certains, puis marque comme positifs les candidats qui sont seuls parmi les candidats restants dans un test positif. <strong>SCOMP (Sequential COMP)</strong> ajoute de façon gloutonne des candidats pour expliquer les tests positifs qui ne sont pas encore couverts.

### 4.4 Exemple de matrice 1-disjonctive : 9 échantillons et 6 tests

Pour $N=9$ échantillons avec au plus un positif ($d=1$), considérons la matrice $6\times9$ suivante; chaque échantillon participe à deux tests :

$$\mathbf{M}=\begin{pmatrix}
1&1&1&0&0&0&0&0&0\\
0&0&0&1&1&1&0&0&0\\
0&0&0&0&0&0&1&1&1\\
1&0&0&1&0&0&1&0&0\\
0&1&0&0&1&0&0&1&0\\
0&0&1&0&0&1&0&0&1
\end{pmatrix}$$

Si seul l'échantillon $5$ est positif, le vecteur résultat est la cinquième colonne :

$$\mathbf{y}=\mathbf{M}_{*,5}=(0,1,0,0,1,0)^\top$$

Les pools $2$ et $5$ sont positifs. COMP élimine grâce aux pools négatifs $1,3,4,6$ tous les autres échantillons; seul le numéro $5$ reste.

---

## 5. Constructions de pools : de la grille 2D à Reed-Solomon

### 5.1 Grille 2D et positifs fantômes

Plaçons $N=100$ échantillons sur une grille $10\times10$ et testons les dix lignes et les dix colonnes, soit $T=20$ pools. Avec un seul positif, l'intersection de sa ligne et de sa colonne l'identifie. Avec deux positifs en $(2,4)$ et $(6,9)$, les lignes $R_2,R_6$ et les colonnes $C_4,C_9$ sont positives; les croisements $(2,9)$ et $(6,4)$ semblent aussi positifs alors qu'ils sont négatifs. La grille est 1-disjonctive, mais pas 2-disjonctive.

### 5.2 Polynômes de Kautz-Singleton sur des corps finis

Kautz et Singleton (1964) construisent des pools à partir d'évaluations de polynômes sur un corps fini $\mathbb{F}_q$, où $q$ est une puissance première. On attribue à chaque échantillon $j$ un polynôme différent de degré au plus $k-1$ :

$$P_j(x)=a_{j,0}+a_{j,1}x+\cdots+a_{j,k-1}x^{k-1}\in\mathbb{F}_q[x]$$

Il existe $q^k$ polynômes de ce type, donc jusqu'à $N=q^k$ échantillons. On choisit $w$ points d'évaluation $x_m$ et un pool pour chaque valeur $y\in\mathbb{F}_q$ à chaque point. Il y a ainsi $T=wq$ pools; l'échantillon $j$ appartient à $(x_m,y)$ exactement lorsque $y=P_j(x_m)$ :

$$N=q^k,\qquad T=wq,\qquad M_{(m,y),j}=1\iff y=P_j(x_m)$$

Deux polynômes différents de degré au plus $k-1$ coïncident en au plus $k-1$ points. Une colonne négative partage donc au plus $d(k-1)$ pools avec les colonnes positives. En choisissant assez de points d'évaluation, il reste au moins un pool témoin :

$$w\ge d(k-1)+1\qquad(w\le q)$$

Par exemple, $q=11$, $k=2$, $d=2$ et $w=3$ permettent de distinguer $121$ échantillons avec $33$ tests parallèles.

### 5.3 Nombre de tests et bornes des designs non adaptatifs

Des matrices binaires aléatoires où chaque échantillon est inclus dans un pool avec probabilité $1/(d+1)$ donnent, par la borne de l'union, des constructions $d$-disjonctives avec :

$$T=O(d^2\log N)$$

Les constructions explicites de Kautz-Singleton et de Porat-Rothschild atteignent le même ordre. Pour $d\ge2$, D’yachkov et Rykov (1982), Ruszinkó (1994) et Füredi (1996) ont démontré la borne inférieure asymptotique :

$$T=\Omega\left(\frac{d^2}{\log d}\log N\right)$$

Les garanties d'erreur nulle dans le pire cas non adaptatif demandent donc généralement plus de tests que les méthodes adaptatives. Les designs probabilistes qui tolèrent une faible probabilité d'erreur peuvent atteindre $O(d\log N)$.

| Méthode | Tests $T$ | Étapes | Décodage | Garantie d'erreur |
| :--- | :--- | :--- | :--- | :--- |
| Tests individuels | $N$ | $1$ | $O(N)$ | Erreur nulle |
| Dorfman (1943) | $\mathbb{E}[T]\approx2\sqrt{Nd}$ | $2$ | $O(N)$ | Erreur nulle |
| Division adaptative de Hwang | $d\log_2(N/d)+O(d)$ | $O(d\log(N/d))$ | $O(d\log N)$ | Erreur nulle |
| Matrice $d$-disjonctive non adaptative | $O(d^2\log N)$; borne inférieure $\Omega((d^2/\log d)\log N)$ | $1$ | $O(TN)$ | Erreur nulle pour $|S|\le d$ |
| NAGT probabiliste (DD/LP) | $O(d\log(N/d))$ | $1$ | $O(TN)$ ou $\mathrm{poly}(N)$ | Succès avec forte probabilité |

---

## 6. Bruit, Compressed Sensing et applications modernes

| Propriété | Test adaptatif (Hwang) | Test non adaptatif ($d$-disjonctif) | Compressed Sensing |
| :--- | :--- | :--- | :--- |
| <strong>Structure algébrique</strong> | Arbre de décision sur $\{0,1\}$ | Demi-anneau booléen $(\{0,1\},\lor,\land)$ | Corps réel $(\mathbb{R},+,\times)$ |
| <strong>Condition matricielle</strong> | Division adaptative | $d$-disjonction | RIP ou faible cohérence |
| <strong>Nombre de tests</strong> | $d\log_2(N/d)+O(d)$ | $O(d^2\log N)$ exact / $O(d\log N)$ probabiliste | $O(d\log(N/d))$ |
| <strong>Décodage</strong> | Dichotomie séquentielle | COMP / DD / SCOMP | OMP / Basis Pursuit ($\ell_1$) |

### 6.1 Dilution et tests de groupe bruités

Dans les grands pools, la dilution de l'ARN viral peut faire passer un résultat positif sous le seuil de détection et entraîner un faux négatif. En RT-PCR, une dilution par un facteur $k$ augmente approximativement le Ct de $\log_2k$. Si jusqu'à $e$ résultats peuvent être erronés, une matrice $(d,2e)$-disjonctive doit fournir au moins $2e+1$ tests témoins pour chaque échantillon négatif. NCOMP utilise le nombre de tests négatifs pour une classification robuste; la propagation de croyance et la programmation linéaire servent aussi avec des modèles d'erreur probabilistes.

### 6.2 Lien avec Compressed Sensing

Le test de groupe reconstruit un vecteur binaire parcimonieux à partir de mesures OR booléennes, tandis que Compressed Sensing reconstruit un vecteur réel parcimonieux à partir de mesures linéaires :

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x}+\mathbf{e}$$

Le test de groupe utilise notamment la $d$-disjonction; Compressed Sensing utilise la propriété RIP ou une faible cohérence. OMP et Basis Pursuit ou LASSO remplacent notamment l'optimisation $\ell_0$ par une optimisation $\ell_1$ (dans le cas sans bruit) :

$$\min_{\mathbf{x}\in\mathbb{R}^N}\|\mathbf{x}\|_1\quad\text{sous la contrainte}\quad\mathbf{\Phi}\mathbf{x}=\mathbf{y}$$

Si les mesures de PCR quantifient la concentration totale d'ARN des pools, le modèle peut devenir un canal additif, ou du Compressed Sensing non négatif, et nécessiter $O(d\log(N/d))$ mesures sous des hypothèses adaptées.

### 6.3 Canaux à accès multiple et surveillance des réseaux

En Wi-Fi, en téléphonie mobile et avec les balises RFID, de nombreux appareils partagent un canal alors que seuls quelques-uns transmettent à un instant donné. Si aucun appareil interrogé n'est actif, le canal reste silencieux; si au moins un l'est, on détecte un signal ou une collision. Cela revient à tester un groupe d'éléments actifs. Les arbres de résolution de collision divisent les candidats de façon adaptative; Count-Min Sketch aide aussi à repérer les flux lourds ou inhabituels.

### 6.4 Bibliothèques génomiques et P-BEST

Les plans de tests combinatoires servent à rechercher des séquences précises dans des bibliothèques d'ADN. Pendant la pandémie de COVID-19, P-BEST (Shental et al., *Science Advances*, 2020) a utilisé une matrice de pooling de type Reed-Solomon pour analyser $384$ échantillons au moyen de $48$ réactions PCR parallèles; chaque échantillon était réparti dans six pools. Le texte japonais indique que jusqu'à quatre ou cinq positifs pouvaient être identifiés en une série et que le débit était multiplié par huit. Ces chiffres n'ont pas été vérifiés ici indépendamment à partir de l'étude primaire.

---

## 7. Conclusion : superposer et séparer comme principe mathématique

1. Le pooling à deux étapes de Dorfman réduit à environ $2\sqrt{p}$ le nombre attendu de tests par personne lorsque la prévalence est faible.
2. La borne combinatoire et l'entropie de Shannon imposent au moins un ordre de $d\log_2(N/d)$ tests.
3. La division généralisée de Hwang s'approche de cette échelle avec des tests adaptatifs.
4. Les matrices $d$-disjonctives permettent les tests parallèles et le décodage COMP en $O(TN)$, au prix de davantage de tests pour garantir l'absence d'erreur dans le pire cas.
5. Les mêmes idées apparaissent dans Compressed Sensing, la résolution des collisions et le dépistage génomique à haut débit.

Le test de groupe superpose les prélèvements selon un motif calculé, puis sépare les éléments positifs à partir des résultats logiques. Il permet ainsi de tirer davantage d'information d'un nombre limité de mesures.

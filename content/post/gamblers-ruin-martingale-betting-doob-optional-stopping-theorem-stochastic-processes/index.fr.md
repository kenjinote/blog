---
title: "Pourquoi « doubler sa mise jusqu'à gagner » échoue toujours : la ruine du joueur et la mathématique des martingales"
description: "Analyse mathématique rigoureuse du piège de la martingale classique, du problème de la ruine du joueur de Huygens et Pascal par les équations aux différences finies, et de la théorie moderne des martingales et du théorème d'arrêt optionnel de Paul Lévy et Joseph Leo Doob."
slug: "gamblers-ruin-martingale-betting-doob-optional-stopping-theorem-stochastic-processes"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathématiques"
tags:
  - "Probability Theory"
  - "Stochastic Processes"
  - "Martingales"
  - "Mathematical Finance"
  - "Mathematics"
math: true
draft: false
---

## Introduction : Le mythe séduisant des casinos du XVIIIe siècle

En 1754, dans les *ridotti* de Venise, <strong>Giacomo Casanova</strong> tenta de dompter le jeu de *Pharaon* en jouant *à la martingale* — c'est-à-dire en doublant sa mise après chaque défaite. Après avoir mis en gage les diamants de sa maîtresse, il perdit 5 000 sequins en un seul après-midi face à une série noire. En 1891, <strong>Charles Wells</strong> (« l'homme qui fit sauter la banque à Monte-Carlo ») connut une gloire éphémère similaire à la roulette mais, après une série de défaites à son retour l'année suivante, il perdit toute sa fortune, fut ensuite emprisonné pour escroquerie et mourut sans le sou à Paris en 1922.

Pourquoi certains joueurs et spéculateurs sont-ils attirés par le doublement ? Une série de petits gains peut être prise à tort pour un avantage durable. Dans un jeu binaire à gain égal ($1:1$) avec probabilité de gain $p \in (0, 1)$ et de perte $q = 1 - p$, le joueur mise $\$1$ au tour $1$, puis double sa mise après chaque échec : $\$2, \$4, \dots, \$2^{k-1}$. Dès la toute première victoire au tour $k$, son profit net est :

$$\Delta W = 2^{k-1} - \sum_{j=0}^{k-2} 2^j = 2^{k-1} - (2^{k-1} - 1) = +\$1$$

Puisque la probabilité de perdre éternellement est nulle ($\lim_{k \to \infty} q^k = 0$), le joueur semble assuré de gagner $+\$1$ avec probabilité $1$ ($\mathbb{P}(\tau < \infty) = 1$). Où se cache la faille ?

---

## 1. Le piège du capital fini et le « rouleau compresseur » de Taleb

### 1.1 Capital nécessaire et limites de table

La promesse d’un gain de $1 avec probabilité 1 suppose implicitement un capital joueur illimité ($B=\infty$) et un casino prêt à accepter des mises sans limite ($b_k\to\infty$). En réalité, le capital est fini et certaines tables plafonnent les mises. Pour supporter jusqu’à $K$ défaites consécutives, le capital requis est :

$$B_K=\sum_{j=0}^{K-1}2^j=2^K-1$$

Le tableau montre la croissance de la mise et du capital requis, ainsi que la probabilité de $k$ défaites consécutives pour une pièce équitable et la roulette européenne ($q=19/37$).

| Défaites $k$ | Mise $b_k=2^{k-1}$ | Capital requis $B_k=2^k-1$ | Gain net si victoire | $q^k$ (pièce $q=0,5$) | $q^k$ (roulette $q=19/37$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $1$ | $\$1$ | $\$1$ | $+\$1$ | $50,000\%$ | $51,351\%$ |
| $3$ | $\$4$ | $\$7$ | $+\$1$ | $12,500\%$ | $13,541\%$ |
| $5$ | $\$16$ | $\$31$ | $+\$1$ | $3,125\%$ | $3,571\%$ |
| $10$ | $\$512$ | $\$1\,023$ | $+\$1$ | $0,0977\%$ | $0,1275\%$ (environ 1 sur 784) |
| $15$ | $\$16\,384$ | $\$32\,767$ | $+\$1$ | $0,00305\%$ | $0,004553\%$ (environ 1 sur 21\,965) |
| $20$ | $\$524\,288$ | $\$1\,048\,575$ | $+\$1$ | $0,000095\%$ | $0,000163\%$ (environ 1 sur 615\,124) |
| $30$ | $\$536\,870\,912$ | $\$1\,073\,741\,823$ | $+\$1$ | $9,31\times10^{-10}$ | $2,07\times10^{-9}$ |

À $k=10$, il faut $1\,023$ dollars pour placer la mise de $512$ dollars du dixième tour. La probabilité d’une série de dix défaites à la roulette européenne vaut $q^{10}\approx0,1275\%$. À 50 tours par heure, le temps d’attente moyen avant une première série de dix défaites est :

$$\mathbb{E}[T_{10}]=\frac{1-q^{10}}{(1-q)q^{10}}\approx1\,610\text{ tours}\approx32\text{ heures}$$

C’est une moyenne, non un intervalle régulier. Résister à vingt défaites expose plus d’un million de dollars pour gagner un dollar.

### 1.2 Espérance exacte d’un cycle avec un capital fini

Avec un capital $B=2^K-1$, un cycle a deux issues exclusives : gain net de $1$ avec probabilité $1-q^K$, ou perte de tout le capital avec probabilité $q^K$. Ainsi :

$$\mathbb{E}[\Delta W]=(1-q^K)-(2^K-1)q^K=1-(2q)^K\le0\quad(q\ge1/2)$$

Dans un jeu équitable, $2q=1$ et l’espérance est nulle, quelle que soit la valeur finie de $K$. Si $q>1/2$, elle devient négative et se dégrade lorsque $K$ augmente. En effet, le montant total moyen misé pendant un cycle est :

$$\mathbb{E}[S_K]=\sum_{j=0}^{K-1}(2q)^j=\frac{(2q)^K-1}{2q-1}$$

Chaque dollar misé porte un rendement espéré $p-q=-(2q-1)$ ; le produit redonne $\mathbb{E}[\Delta W]=1-(2q)^K$. À la roulette européenne, cette espérance vaut environ $-0,0270$, $-0,3056$ et $-0,7047$ dollar pour $K=1,10,20$.

```mermaid
flowchart TD
    Start["Début du cycle : mise b₁ = 1 dollar, capital B = 2^K - 1"] --> Round["Tour k : mise b_k = 2^(k-1)"]
    Round -->|"Victoire, probabilité p"| Win["Pertes antérieures récupérées, gain net +1 dollar"]
    Round -->|"Défaite, probabilité q"| Check{"k atteint K ?"}
    Check -->|"Non"| Double["Doubler : b_(k+1) = 2^k"]
    Double --> Round
    Check -->|"Oui"| Ruin["Perte totale : -(2^K - 1)"]
    Win --> Expect["Espérance du cycle : 1 - (2q)^K"]
    Ruin --> Expect
```

### 1.3 Capital espéré infini et risque de queue

Dans le modèle équitable sans limite, la probabilité que la première victoire arrive au tour $k$ est $2^{-k}$. La dernière mise nécessaire pour gagner un dollar a une espérance infinie :

$$\mathbb{E}[b_\tau]=\sum_{k=1}^{\infty}2^{k-1}\mathbb{P}(\tau=k)=\sum_{k=1}^{\infty}\frac12=+\infty$$

La stratégie ne crée pas de valeur espérée ; elle transforme le profil des gains en une distribution à forte asymétrie négative : beaucoup de petits gains, et un risque rare de perte catastrophique. Taleb décrit cette forme comme « ramasser des centimes devant un rouleau compresseur ».

Barings et LTCM illustrent une exposition à des pertes extrêmes avec levier, mais ne sont pas des systèmes de martingale de casino. L’enquête du gouvernement britannique décrit les positions non autorisées de Nick Leeson en contrats à terme et options, notamment une importante position longue sur les contrats Nikkei après le séisme de Kobe. Le groupe de travail du Président des États-Unis relie la quasi-faillite de LTCM à son levier excessif. L’analogie porte sur le risque de pertes extrêmes sous levier, pas sur l’identité de ces épisodes avec le modèle de pari étudié ici.

---

## 2. Le problème de la ruine du joueur de Huygens et Pascal (1657)

### 2.1 Origines et modèle de marche aléatoire absorbante

Si le joueur renonce au doublement et mise une unité fixe à chaque tour, peut-il atteindre son objectif sans faire faillite ? Le problème de la ruine du joueur est l’une des premières grandes questions de la théorie des probabilités. Les lettres échangées par Blaise Pascal et Pierre de Fermat en 1654 ont contribué à fonder cette théorie. En 1656, Pascal a transmis à Christiaan Huygens, par l’intermédiaire de son ami Carcavi, une question sur les probabilités de victoire de deux joueurs qui se disputent des points jusqu’à ce que l’un perde tout son capital. Huygens a inclus le problème parmi cinq questions ouvertes à la fin de son traité de 1657, *De ratiociniis in ludo aleae*. Jacob Bernoulli (*Ars Conjectandi*, 1713) et Abraham de Moivre (*The Doctrine of Chances*, 1711/1718) ont ensuite développé la solution générale.

Le joueur commence avec $X_0=k$ unités et le casino avec $N-k$ ; le capital total demeure $N$, avec $0<k<N$. À chaque tour, les gains sont indépendants et identiquement distribués :

$$X_t=X_{t-1}+\xi_t,\qquad \mathbb{P}(\xi_t=+1)=p,\quad\mathbb{P}(\xi_t=-1)=q=1-p$$

Le jeu s’arrête lorsque le capital atteint l’une des barrières absorbantes $0$ ou $N$ :

$$\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$$

On cherche la probabilité d’atteindre l’objectif avant la ruine ainsi que son complément :

$$P_k=\mathbb{P}(X_\tau=N\mid X_0=k),\qquad R_k=\mathbb{P}(X_\tau=0\mid X_0=k)=1-P_k$$

### 2.2 Équation aux différences et solution exacte

En conditionnant sur le premier tour et en utilisant la propriété de Markov, pour $1\le k\le N-1$ :

$$P_k=pP_{k+1}+qP_{k-1},\qquad P_0=0,\quad P_N=1$$

Comme $p+q=1$, on peut réécrire la récurrence sous forme de différences adjacentes :

$$p(P_{k+1}-P_k)=q(P_k-P_{k-1})$$

En posant $\Delta_k=P_{k+1}-P_k$, on obtient $\Delta_k=(q/p)\Delta_{k-1}$, donc :

$$P_{j+1}-P_j=(q/p)^jP_1$$

La somme télescopique de $j=0$ à $k-1$ donne :

$$P_k-P_0=P_1\sum_{j=0}^{k-1}(q/p)^j$$

Si $p=q=1/2$, le rapport vaut 1 et $P_k=kP_1$. La condition $P_N=1$ donne $P_1=1/N$, donc $P_k=k/N$ et $R_k=(N-k)/N$.

Si $p\ne q$, la somme géométrique puis la condition $P_N=1$ donnent :

$$P_k=\frac{1-(q/p)^k}{1-(q/p)^N},\qquad R_k=1-P_k$$

Quand $q/p\to1$, cette expression tend vers $k/N$, le résultat du jeu équitable.

## 3. Trois conséquences de la formule de la ruine du joueur

La formule exacte du chapitre précédent révèle des résultats contre-intuitifs lorsque la fortune de la maison augmente ou que l’on tient compte de l’avantage du casino.

### 3.1 Ruine presque sûre contre une maison infinie, même dans un jeu équitable

Pour un jeu équitable, $P_k=k/N$. Si le joueur possède une fortune finie $k$ et joue indéfiniment contre une maison sans borne supérieure, alors :

$$\lim_{N\to\infty}P_k=0,\qquad \lim_{N\to\infty}R_k=\lim_{N\to\infty}(1-k/N)=1$$

Une marche aléatoire simple et symétrique sur $\mathbb{Z}$ est récurrente (plus précisément, nulle récurrente) : elle fluctue sans borne dans les deux directions. Comme le joueur a une barrière absorbante en $0$, mais aucun objectif supérieur fini, il finira par toucher $0$ avec probabilité 1. Cette asymétrie entre capital individuel fini et capital de la maison sans borne suffit à rendre le jeu indéfiniment fatal, même sans avantage du casino.

Si le joueur possède au contraire un avantage réel, $p>1/2$ et $q/p<1$, la limite de la formule biaisée donne :

$$\lim_{N\to\infty}P_k=1-(q/p)^k,\qquad \lim_{N\to\infty}R_k=(q/p)^k<1$$

Un avantage positif laisse une probabilité non nulle de survivre, mais le risque de ruine $(q/p)^k$ ne disparaît pas lorsque le capital initial est faible relativement à l’unité de mise.

### 3.2 Le mur exponentiel de l’avantage du casino

Supposons que le joueur dispose de $100$ dollars et souhaite doubler son capital pour atteindre $N=200$ dollars. En jeu audacieux (*Bold Play*), une mise unique de $100$ dollars donne une probabilité de succès $p$ : $18/37\approx48,65\%$ à la roulette européenne et $18/38\approx47,37\%$ à l’américaine.

Avec des mises fixes de $1$ dollar, la formule biaisée se simplifie pour $k=100,N=200$ :

$$P_{100}=\frac{1-(q/p)^{100}}{1-(q/p)^{200}}=\frac{1}{1+(q/p)^{100}}$$

À la roulette européenne, $q/p=19/18$ et $(19/18)^{100}\approx222,900$ :

$$P_{100}=\frac{1}{1+222,900}\approx0,004466\quad(0,447\%\text{ de succès ; }99,553\%\text{ de ruine})$$

Avec des mises de $0,50$ dollar ($k=200,N=400$), la probabilité de ruine atteint environ $99,998\%$. À la roulette américaine, $q/p=10/9$ et $(10/9)^{100}\approx37\,648,62$ ; le succès ne vaut qu’environ $0,00266\%$, soit $99,9973\%$ de ruine.

| Jeu et stratégie | Probabilité de gain $p$ | Rapport $q/p$ | Capital initial $k$ / objectif $N$ | Succès $P_k$ | Ruine $R_k$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Pièce équitable</strong> (mises de 1 dollar) | $0,5000$ | $1,0000$ | $100/200$ | $50,000\%$ | $50,000\%$ |
| <strong>Roulette européenne, tout miser</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $1/2$ | $48,649\%$ | $51,351\%$ |
| <strong>Roulette européenne, mises de 5 dollars</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $20/40$ | $25,325\%$ | $74,675\%$ |
| <strong>Roulette européenne, mises de 1 dollar</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $100/200$ | $0,447\%$ | $99,553\%$ |
| <strong>Roulette européenne, mises de 0,50 dollar</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $200/400$ | $0,00201\%$ | $99,998\%$ |
| <strong>Roulette américaine, mises de 1 dollar</strong> | $18/38\approx0,4737$ | $10/9\approx1,1111$ | $100/200$ | $0,00266\%$ | $99,9973\%$ |

### 3.3 Quand le jeu audacieux est-il optimal ?

La comparaison vient directement de la formule de ruine du joueur ; la loi des grands nombres ne suffit pas à prouver l’optimalité d’une stratégie. Dans des mises indépendantes à gains égaux avec $p<1/2$, les petites mises exigent davantage de tours et le taux de succès observé se concentre autour de $p$ lorsque le nombre de tours augmente, sans que les fluctuations disparaissent. La probabilité exacte d’atteindre l’objectif avec des mises fixes est donnée par la formule du chapitre 2.

Dubins et Savage ont montré que, dans le modèle classique de jeu rouge-noir sous-équitable — tours indépendants, gains égaux, horizon illimité et sans limite imposée par la maison — miser à chaque tour $\min(X_t,N-X_t)$ maximise la probabilité d’atteindre l’objectif. Cette conclusion ne s’étend pas automatiquement aux modèles à horizon fini ou avec limite de table. Elle porte sur l’atteinte de la cible dans ce modèle idéalisé, et non sur les pratiques des casinos.

---

## 4. La théorie moderne des martingales de Paul Lévy et Joseph Doob

### 4.1 Du système de pari au processus stochastique

Après les mises doublées et les mises fixes, considérons une règle $H_t$ qui adapte les mises aux résultats passés : progression de Fibonacci, méthode Labouchère ou ajustement selon les derniers tours. La théorie des martingales donne un cadre général pour étudier ces stratégies. Sous les hypothèses d’intégrabilité appropriées, une stratégie prévisible bornée ne peut accroître l’espérance de richesse à une date fixe dans un jeu équitable ; dans un jeu défavorable, des mises non négatives ne peuvent pas l’améliorer.

L’histoire du terme est plus nuancée qu’une anecdote souvent répétée. Jean Ville a employé « martingale » pour des processus de capital de pari dans son ouvrage de 1939. Dans son article de 1940, Doob parlait d’une « propriété E » ; il a ensuite repris le terme de Ville en développant systématiquement la théorie. Il est donc inexact d’affirmer que Ville et Doob ont créé ce nom pour annoncer l’échec des systèmes de doublement. Ici, « système de martingale » désigne la stratégie de mise historique et « martingale » le processus stochastique.

### 4.2 Filtrations et classes de martingales

Soit $(\Omega,\mathcal{F},\mathbb{P})$ un espace probabilisé muni d’une filtration discrète :

$$\mathcal{F}_0\subseteq\mathcal{F}_1\subseteq\mathcal{F}_2\subseteq\cdots\subseteq\mathcal{F}$$

$\mathcal{F}_t$ décrit l’information observable jusqu’au temps $t$. Un processus $M_t$ est adapté si sa valeur est mesurable par rapport à $\mathcal{F}_t$. Pour un processus adapté intégrable, on distingue :

- une <strong>martingale</strong> si $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t$ presque sûrement ;
- une <strong>sous-martingale</strong> si $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]\ge M_t$ ;
- une <strong>surmartingale</strong> si $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]\le M_t$.

La propriété de la tour implique $\mathbb{E}[M_t\mid\mathcal{F}_s]=M_s$ pour $s<t$, puis :

$$\mathbb{E}[M_t]=\mathbb{E}[M_0]\qquad(\forall t\ge0)$$

### 4.3 Stratégies prévisibles et transformée de martingale

La mise $H_k$ du tour $k$ ne peut dépendre que des informations disponibles avant ce tour ; autrement dit, $H_k$ doit être mesurable par rapport à $\mathcal{F}_{k-1}$. Une telle suite est prévisible. La richesse, à partir de $W_0$, est :

$$W_n=W_0+(H\cdot M)_n=W_0+\sum_{k=1}^{n}H_k(M_k-M_{k-1})$$

Si $H_k$ est prévisible et borné, la transformée reste une martingale lorsque $M$ en est une, et $\mathbb{E}[W_n]=W_0$. Si $M$ est une surmartingale et que $H_k\ge0$, le processus transformé est une surmartingale sous les mêmes conditions d’intégrabilité, donc $\mathbb{E}[W_n]\le W_0$. Ces résultats portent sur une date fixe ; les mises non bornées et les temps d’arrêt arbitraires requièrent des conditions supplémentaires.

## 5. Le théorème d'arrêt optionnel de Doob

Dans le système de doublement idéal appliqué à un jeu équitable, $\mathbb{E}[W_n]=0$ pour chaque date fixe $n$. Pourtant, si $\tau=\inf\{n\ge1:W_n=1\}$ est le premier gain net de 1 dollar, alors $\tau<\infty$ presque sûrement et $W_\tau=1$. Il n’y a pas de contradiction : le passage à un temps d’arrêt nécessite des hypothèses supplémentaires.

### 5.1 Temps d’arrêt et conditions suffisantes

Un temps aléatoire $\tau$ est un temps d’arrêt si, pour tout $t$, l’événement $\{\tau\le t\}$ appartient à $\mathcal{F}_t$ ; on peut décider de s’arrêter à partir des seules informations disponibles jusque-là.

Soit $M_t$ une martingale et $\tau$ fini presque sûrement. Pour chaque $t$ fixe, $t\wedge\tau$ est borné et $\mathbb{E}[M_{t\wedge\tau}]=\mathbb{E}[M_0]$. L’intégrabilité uniforme (UI) de la famille arrêtée, avec convergence presque sûre vers $M_\tau$, donne la convergence dans $L^1$ et donc $\mathbb{E}[M_\tau]=\mathbb{E}[M_0]$. L’égalité des seules espérances ne suffit pas à conclure à l’UI. Les trois critères suivants sont des conditions suffisantes usuelles :

1. $\tau\le C$ presque sûrement pour une constante finie $C$ ;
2. $|M_{t\wedge\tau}|\le K$ presque sûrement pour une constante finie $K$ ;
3. $\mathbb{E}[\tau]<\infty$ et, pour tout $t$, une constante finie $c$ vérifie :

$$\mathbf{1}_{\{\tau>t\}}\,\mathbb{E}[|M_{t+1}-M_t|\mid\mathcal{F}_t]\le c\quad\text{p.s.}$$

Si aucun de ces critères suffisants n’est établi, cela ne prouve pas à lui seul que l’égalité des espérances échoue : il faut examiner l’UI ou un autre critère d’arrêt.

### 5.2 L’exemple du doublement sans limite

Dans la stratégie idéale, un nombre arbitrairement grand de défaites consécutives reste possible ; $\tau$ n’est donc pas borné. Après $t$ défaites, la dette vaut $W_t=-(2^t-1)$ et le processus n’est pas borné. Enfin, bien que $\mathbb{E}[\tau]=2$, la mise active suivante vaut $2^t$ : les accroissements ne sont pas bornés, donc le critère 3 ne s’applique pas.

À tout horizon tronqué $t$, le théorème donne :

$$\mathbb{E}[W_{t\wedge\tau}]=1-2^{-t}-1+2^{-t}=0$$

Mais $W_{t\wedge\tau}\to W_\tau=1$ presque sûrement. La probabilité $2^{-t}$ porte encore une dette de taille $2^t-1$, dont la contribution ne disparaît pas ; on ne peut donc pas échanger limite et espérance et la famille n’est pas UI. Un capital fini ou une limite de table modifie le modèle et rend le processus borné.

```mermaid
flowchart TD
    Start["Martingale M_t et temps d'arrêt fini τ"] --> Check{"Vérifier les conditions suffisantes d'arrêt"}
    Check -->|"Temps d'arrêt borné"| Yes["UI et conservation de l'espérance" ]
    Check -->|"Processus arrêté borné"| Yes
    Check -->|"E[τ] finie et accroissements actifs bornés"| Yes
    Check -->|"Aucune condition vérifiée"| Unknown["Cela ne décide pas l'égalité ; examiner l'UI ou un autre critère"]
    Check -->|"Calcul de la queue du doublement"| Example["Non-UI : espérance tronquée 0, espérance terminale 1"]
```

## 6. Ruine du joueur et durée espérée par les martingales et l'identité de Wald

Considérons la marche $X_t$ sur $\{0,1,\ldots,N\}$, avec $X_0=k$ et $\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$.

### 6.1 Probabilité de ruine dans le jeu équitable

Pour $p=q=1/2$, $X_t$ est une martingale et $0\le X_{t\wedge\tau}\le N$. Le théorème d'arrêt optionnel donne $\mathbb{E}[X_\tau]=k$. Comme $X_\tau$ vaut $N$ avec probabilité $P_k$ et 0 sinon :

$$NP_k=k\qquad\Longrightarrow\qquad P_k=\frac{k}{N}$$

### 6.2 Jeu biaisé et martingale exponentielle

Si $p\ne q$, $M_t=(q/p)^{X_t}$ est une martingale car :

$$\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t\left(p\frac qp+q\frac pq\right)=M_t$$

Le processus arrêté est borné pour $N$ fini. L’arrêt optionnel conduit à :

$$P_k(q/p)^N+(1-P_k)=(q/p)^k\qquad\Longrightarrow\qquad P_k=\frac{1-(q/p)^k}{1-(q/p)^N}$$

### 6.3 Durée espérée

Dans le jeu équitable, $M_t=X_t^2-t$ est une martingale. On applique le théorème d'arrêt au temps borné $t\wedge\tau$, puis la convergence dominée à la position arrêtée et la convergence monotone au temps d'arrêt :

$$\mathbb{E}[\tau]=\mathbb{E}[X_\tau^2]-k^2=N^2P_k-k^2=k(N-k)$$

Pour $k=100,N=200$, la durée moyenne est de 10 000 tours. Quand $N\to\infty$, la ruine est certaine dans le jeu équitable, mais son temps moyen est infini ; c’est pourquoi le critère 3 du théorème d’arrêt ne s’applique pas.

Pour $p\ne q$, le processus $X_t-(p-q)t$ est une martingale. Si $\mathbb{E}[\tau]<\infty$ et les accroissements sont bornés, l’identité de Wald donne :

$$\mathbb{E}[X_\tau]-k=(p-q)\mathbb{E}[\tau],\qquad \mathbb{E}[\tau]=\frac{NP_k-k}{p-q}=\frac{k-NP_k}{q-p}$$

Face à un casino infiniment riche avec $q>p$, la durée moyenne avant la ruine tend vers $k/(q-p)$.

## 7. Synthèse et prolongements vers la finance mathématique

| Stratégie et modèle | Dynamique | Probabilité d'atteindre la cible | Probabilité de ruine | Gain net espéré | Durée espérée | Conditions d'arrêt optionnel |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Doublement sans limite</strong> | $p=q=1/2$, mise $2^{t-1}$ | $1$ | $0$ | $+1$ (paradoxe apparent) | $2$ tours | Aucune des trois conditions suffisantes ; queue non UI |
| <strong>Doublement avec capital fini</strong> | au plus $K$ défaites | $1-q^K$ | $q^K$ | $1-(2q)^K\le0$ | $(1-q^K)/p$ | Conditions 1 et 2 satisfaites |
| <strong>Ruine équitable, mise fixe</strong> | $p=q=1/2$ | $k/N$ | $1-k/N$ | $0$ | $k(N-k)$ | Condition 2 pour $N$ fini ; à la limite $N\to\infty$, durée infinie et condition 3 non satisfaite |
| <strong>Ruine défavorable, mise fixe</strong> | $p<q$ | $\frac{1-(q/p)^k}{1-(q/p)^N}$ | $1-P_k$ | $(p-q)\mathbb{E}[\tau]<0$ | $\frac{k-NP_k}{q-p}$ | Conditions 2 et 3 pour $N$ fini ; à la limite, condition 2 cesse de s'appliquer mais 3 demeure valable |

### 7.1 Théorème fondamental de l'évaluation des actifs et critère de Kelly

Dans un marché standard de semi-martingales, avec des contraintes de négociation appropriées, le premier théorème fondamental de l'évaluation des actifs relie l'absence de « No Free Lunch with Vanishing Risk » (NFLVR) à l'existence d'une mesure $\mathbb{Q}$ équivalente à $\mathbb{P}$ sous laquelle les prix actualisés sont des martingales locales. Des conditions d'intégrabilité supplémentaires sont nécessaires pour en faire de vraies martingales. Les valorisations de type Black–Scholes utilisent des espérances risque-neutres dans les hypothèses du modèle ; un taux de réussite élevé ne prouve ni l'absence d'arbitrage ni un faible risque.

Dans un jeu indépendant à gains égaux où le joueur possède réellement un avantage $p>1/2$, le critère de Kelly recommande de miser une fraction $f^*=p-q$ du capital actuel $X_t$. Dans ce modèle idéal, la richesse évolue selon $X_t=X_0\prod_{i=1}^{t}(1+f^*\xi_i)$ et reste positive à chaque date finie. Cela ne garantit pas l'absence de ruine pratique en présence de coûts, limites ou mises minimales. Le taux de croissance logarithmique est :

$$g(f)=p\log(1+f)+q\log(1-f)$$

et il est maximisé en $f=f^*=p-q$. La répétition indéfinie de cycles indépendants ayant chacun une probabilité fixe positive de perte catastrophique conduit à une ruine certaine. Le résultat de Kelly ne vaut que sous les hypothèses idéalisées du modèle.

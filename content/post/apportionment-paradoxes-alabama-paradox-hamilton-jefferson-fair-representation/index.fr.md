---
title: "Gagner un siège au total mais en perdre un chez soi ? Les paradoxes mathématiques de la répartition équitable"
description: "Du premier veto présidentiel de George Washington en 1792 au théorème d'impossibilité de Balinski-Young (1982), en passant par les paradoxes de l'Alabama, de la population et des nouveaux États, ainsi que les méthodes de diviseurs (Jefferson/D'Hondt, Adams, Webster/Sainte-Laguë, Huntington-Hill)."
slug: "apportionment-paradoxes-alabama-paradox-hamilton-jefferson-fair-representation"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathématiques"
tags:
  - "Répartition des sièges"
  - "Théorie du choix social"
  - "Mathématiques discrètes"
  - "Paradoxe"
  - "Mathématiques"
math: true
draft: false
---

« Répartissez équitablement les sièges entiers d'une assemblée législative entre les États (ou les partis politiques) proportionnellement à leur population. »

Face à cette consigne, presque tout le monde applique la règle de trois et l'arrondi appris à l'école primaire : on divise la population totale du pays par le nombre total de sièges pour obtenir le « diviseur standard » (la population par siège), puis on divise la population de chaque État par ce diviseur. Comme on obtient des nombres décimaux tels que $7,73$ ou $1,36$ sièges, on attribue d'abord à chaque État sa partie entière ($7$ et $1$), puis on distribue les sièges restants un par un aux États ayant les plus forts restes décimaux ($,73$, $,36$, etc.). Quoi de plus naturel et de plus incontestablement juste ?

Pourtant, en 1880, Charles W. Seaton, greffier en chef du Bureau du recensement des États-Unis, découvrit un cauchemar mathématique en appliquant cette méthode (la <strong>méthode de Hamilton</strong> ou <strong>méthode au plus fort reste / Hare-Niemeyer</strong>) à la Chambre des représentants : lorsque la taille totale de la Chambre fut <strong>augmentée d'un seul siège</strong>, passant de $299$ à $300$ sièges — sans qu'un seul habitant ait déménagé —, l'État de l'<strong>Alabama vit son nombre de sièges chuter de $8$ à $7$ sièges</strong> !

Agrandir le gâteau global tout en réduisant la part d'un convive : ce <strong>paradoxe de l'Alabama</strong> fut suivi par la découverte du <strong>paradoxe de la population</strong> (un État en forte croissance démographique perd un siège au profit d'un État à croissance lente) et du <strong>paradoxe des nouveaux États</strong> (l'admission d'un nouvel État avec le nombre exact de sièges correspondant à sa population fait basculer un siège entre deux États existants). En 1982, <strong>Michel Balinski</strong> et <strong>H. Peyton Young</strong> démontrèrent le célèbre <strong>théorème d'impossibilité de Balinski-Young</strong> : <strong>il est mathématiquement impossible qu'une méthode de répartition respecte simultanément la règle des quotas et la monotonie démographique</strong>.

---

## 1. La crise constitutionnelle de 1792 : Hamilton contre Jefferson et le premier veto présidentiel

L'article I, section 2 de la Constitution américaine de 1787 exigeait que les représentants soient répartis entre les États « selon leurs populations respectives », sans dépasser un représentant pour $30\,000$ habitants. Après le premier recensement de 1790 ($P = 3\,615\,920$ habitants dans $15$ États), le Congrès vota une loi fixant la Chambre à $H = 120$ sièges (diviseur standard $D = P/H = 30\,132,67$).

Le secrétaire au Trésor <strong>Alexander Hamilton</strong> proposa la <strong>méthode au plus fort reste (méthode de Hamilton)</strong> : attribuer d'abord $\lfloor p_i / D \rfloor$ sièges ($112$ au total), puis donner les $R = 8$ sièges restants aux $8$ États ayant les plus grandes parties fractionnaires. Le secrétaire d'État <strong>Thomas Jefferson</strong> et le président <strong>George Washington</strong> (tous deux de Virginie) s'y opposèrent farouchement : non seulement la Virginie perdait au jeu des restes, mais les petits États arrondis à l'unité supérieure — comme le Delaware ($55\,540$ habitants, $2$ sièges) — obtenaient <strong>un député pour $27\,770$ habitants</strong>, violant le plafond constitutionnel de $30\,000$ !

Jefferson proposa la <strong>méthode de Jefferson (connue en Europe sous le nom de méthode D'Hondt)</strong> : choisir un diviseur commun $x$ (par exemple $x = 33\,000$) et tronquer systématiquement à l'entier inférieur ($a_i = \lfloor p_i / x \rfloor$) de sorte que la somme vaille $H$. Le <strong>5 avril 1792</strong>, George Washington opposa le <strong>tout premier veto présidentiel de l'histoire des États-Unis</strong> à la loi de Hamilton — un veto historique déclenché par un conflit d'<strong>algorithmes d'arrondi mathématique</strong> !

---

## 2. Formulation mathématique et la règle des quotas (Quota Rule)

Soient $s \ge 2$ États de populations $\mathbf{p} = (p_1, \dots, p_s)$, de population totale $P = \sum_{i=1}^s p_i$, et une assemblée de $H \in \mathbb{Z}_{>0}$ sièges. Le <strong>diviseur standard $D$</strong> et le <strong>quota exact $q_i$</strong> de l'État $i$ sont définis par :

$$D = \frac{P}{H}, \qquad q_i = \frac{p_i}{D} = H \cdot \frac{p_i}{P}, \qquad \sum_{i=1}^s q_i = H$$

Lorsqu'on arrondit le réel $q_i$ en un entier $a_i \in \mathbb{Z}_{\ge 0}$ ($\sum_{i=1}^s a_i = H$), l'axiome minimal d'équité stipule que chaque État doit recevoir soit son <strong>quota inférieur $\lfloor q_i \rfloor$</strong>, soit son <strong>quota supérieur $\lceil q_i \rceil$</strong>. C'est la <strong>règle des quotas (Quota Rule)</strong> :

$$\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil \quad (\forall i \in \{1, 2, \dots, s\})$$

La <strong>méthode de Hamilton (plus fort reste / Hare-Niemeyer)</strong> décompose $q_i = \lfloor q_i \rfloor + r_i$ avec $r_i \in [0, 1)$, attribue $\lfloor q_i \rfloor$ sièges, puis distribue les $R = H - \sum \lfloor q_i \rfloor = \sum r_i$ sièges restants aux $R$ États ayant les plus grands restes $r_i$ :

$$q_i = \lfloor q_i \rfloor + r_i \quad (0 \le r_i < 1), \qquad R = H - \sum_{i=1}^s \lfloor q_i \rfloor = \sum_{i=1}^s r_i \in \{0, 1, \dots, s-1\}$$

$$a_i = \begin{cases} \lfloor q_i \rfloor + 1 & (r_i \\text{ fait partie des } R \\text{ plus grands restes}) \\ \lfloor q_i \rfloor & (\\text{sinon}) \end{cases}$$

Par construction, la méthode de Hamilton <strong>satisfait la règle des quotas dans $100\%$ des cas</strong>.

---

## 3. Algorithme de Hamilton (plus fort reste / Hare-Niemeyer)

La méthode de Hamilton comporte trois étapes :

1. Calculer chaque quota exact $q_i=H(p_i/P)$ et le décomposer en partie entière et reste : $q_i=\lfloor q_i\rfloor+r_i$, avec $0\le r_i<1$.
2. Attribuer d'abord les quotas inférieurs, puis calculer le nombre de sièges restants :

$$R=H-\sum_{i=1}^s\lfloor q_i\rfloor=\sum_{i=1}^s r_i, \qquad 0\le R\le s-1$$

3. Sélectionner les $R$ plus grands restes et ajouter un siège à chaque État sélectionné :

$$a_i=\begin{cases}\lfloor q_i\rfloor+1 & (r_i \text{ figure parmi les } R \text{ plus grands restes})\\\lfloor q_i\rfloor & (\text{sinon})\end{cases}$$

Chaque État reçoit donc son quota inférieur ou une unité de plus. En 1850, le Congrès américain adopta officiellement cette méthode sous le nom de <strong>méthode de Vinton</strong>, en hommage au représentant Samuel Vinton. Elle respecte toujours la règle des quotas, mais les paradoxes révèlent ses limites.

---

## 4. Anatomie complète des trois grands paradoxes de répartition

Entre 1880 et 1907, les calculs officiels du recensement américain mirent au jour trois paradoxes dévastateurs :

```mermaid
flowchart TD
    H["Méthode de Hamilton (Plus fort reste / Hare-Niemeyer)<br/>Garantit à 100% la règle des quotas ⌊q_i⌋ ≤ a_i ≤ ⌈q_i⌉"]
    P1["1. Paradoxe de l'Alabama (1880)<br/>La taille totale H augmente, mais un État perd un siège<br/>(Violation de la monotonie de la Chambre)"]
    P2["2. Paradoxe de la population (1900)<br/>Un État à forte croissance perd un siège au profit d'un État à faible croissance<br/>(Violation de la monotonie démographique)"]
    P3["3. Paradoxe des nouveaux États (1907)<br/>L'ajout d'un nouvel État avec ses sièges légitimes inverse les sièges d'États existants<br/>(Violation de la cohérence / indépendance des alternatives non pertinentes)"]
    CAUSE["Cause mathématique : Le quota q_i = H·(p_i/P) croît à une vitesse proportionnelle<br/>au poids p_i/P de l'État, permettant aux restes r_i des grands États de dépasser ceux des petits"]

    H --> P1
    H --> P2
    H --> P3
    P1 --> CAUSE
    P2 --> CAUSE
    P3 --> CAUSE
```

### 4.1 Le paradoxe de l'Alabama (1880) et sa preuve numérique à 3 États ($H = 10 \to 11$)

En 1880, en passant de $H = 299$ à $H = 300$, le quota de l'Alabama n'augmenta que de $+0,025$ ($7,646 \to 7,671$), tandis que ceux du Texas ($9,640 \to 9,672$, $+0,032$) et de l'Illinois ($18,640 \to 18,702$, $+0,062$) progressèrent plus vite et dépassèrent simultanément le reste de l'Alabama. Après le recensement de 1880, Charles W. Seaton, chef de bureau au Census Bureau, calcula les répartitions pour des tailles de Chambre allant de $275$ à $350$. La comparaison de $H=299$ et $H=300$ révéla le paradoxe :

| État | Quota exact ($H=299$) | Sièges ($H=299$) | Quota exact ($H=300$) | Sièges ($H=300$) | Variation |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Alabama | $7,646$ (reste $0,646$) | $8$ | $7,671$ (reste $0,671$) | $7$ | $-1$ |
| Texas | $9,640$ (reste $0,640$) | $9$ | $9,672$ (reste $0,672$) | $10$ | $+1$ |
| Illinois | $18,640$ (reste $0,640$) | $18$ | $18,702$ (reste $0,702$) | $19$ | $+1$ |

Avec $H=299$, le reste de l'Alabama dépassait légèrement ceux du Texas et de l'Illinois et lui rapportait le siège restant. En ajoutant un siège, les quotas progressèrent à la vitesse des proportions de population ; les restes du Texas et de l'Illinois dépassèrent alors celui de l'Alabama.

Vérifions-le sur un modèle exact à $3$ États ($P = 1000$) :

| État | Population $p_i$ | Quota $q_i$ ($H=10$) | Partie entière & reste $r_i$ ($H=10$) | <strong>Sièges $a_i$ ($H=10$)</strong> | Quota $q_i'$ ($H=11$) | Partie entière & reste $r_i'$ ($H=11$) | <strong>Sièges $a_i'$ ($H=11$)</strong> |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong>État A</strong> | $433$ | $4,330$ | $4$ ($r_A = 0,330$ : 2e) | <strong>$4$ sièges</strong> | $4,763$ | $4$ ($r_A' = \mathbf{0,763}$ : 1er) | <strong>$5$ sièges</strong> ($+1$) |
| <strong>État B</strong> | $431$ | $4,310$ | $4$ ($r_B = 0,310$ : 3e) | <strong>$4$ sièges</strong> | $4,741$ | $4$ ($r_B' = \mathbf{0,741}$ : 2e) | <strong>$5$ sièges</strong> ($+1$) |
| <strong>État C</strong> | $136$ | $1,360$ | $1$ ($r_C = \mathbf{0,360}$ : 1er) | <strong>$2$ sièges</strong> | $1,496$ | $1$ ($r_C' = 0,496$ : 3e) | <strong>$1$ siège</strong> (<strong>$-1$</strong>) |
| <strong>Total</strong> | <strong>$1000$</strong> | <strong>$10,000$</strong> | Somme entiers $= 9$ ($R=1$) | <strong>$10$ sièges</strong> | <strong>$11,000$</strong> | Somme entiers $= 9$ ($R'=2$) | <strong>$11$ sièges</strong> |

Lorsque $H$ passe de $10$ à $11$, les grands États A et B gagnent $+0,433$ et $+0,431$ de quota contre seulement $+0,136$ pour le petit État C : leurs restes ($0,763$ et $0,741$) doublent celui de C ($0,496$), qui rétrograde de <strong>$2$ sièges à $1$ siège</strong> (violation de la <strong>monotonie de la Chambre</strong>).

### 4.2 Le paradoxe de la population (1900)

Entre 1890 et 1900, la population de la Virginie passa d'environ 1,656 à 1,854 million d'habitants ($+12,0\%$), contre 0,661 à 0,694 million dans le Maine ($+5,0\%$). Pourtant, pour une Chambre de $H=386$, la Virginie passa de $10$ à $9$ sièges et le Maine de $3$ à $4$.

Dans le modèle à trois États, avec $H=10$ et une population totale constante de $1000$ :

| État | Population initiale | Quota initial (reste) | Sièges initiaux | Croissance | Population finale | Quota final (reste) | Sièges finaux | Variation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $427$ | $4,270$ ($0,270$) | $4$ | $-9,84\%$ | $385$ | $3,850$ ($0,850$) | $4$ | $0$ |
| B | $435$ | $4,350$ ($0,350$) | $4$ | $+6,90\%$ | $465$ | $4,650$ ($0,650$) | $5$ | $+1$ |
| C | $138$ | $1,380$ ($0,380$) | $2$ | $+8,70\%$ | $150$ | $1,500$ ($0,500$) | $1$ | $-1$ |
| Total | $1000$ | $10,000$ (1 siège restant) | $10$ | — | $1000$ | $10,000$ (2 sièges restants) | $10$ | — |

Au départ, le reste de C est le plus grand et l'allocation est $(4,4,2)$. Ensuite, C croît plus vite que B, mais le quota de B augmente davantage en valeur absolue ; la baisse de A porte aussi son reste à $0,850$. L'allocation devient $(4,5,1)$ : l'État C, dont la croissance relative dépasse celle de B, perd un siège au profit de B.

### 4.3 Le paradoxe des nouveaux États (1907)

En 1907, l'Oklahoma entra dans l'Union avec cinq sièges, faisant passer la Chambre de $386$ à $391$. New York perdit alors un siège au profit du Maine, alors que la population des États déjà membres n'avait pas changé.

Dans un modèle réduit, deux États totalisent $P=1000$ habitants et $H=10$ sièges : $p_A=842$ et $p_B=158$, soit l'allocation $(8,2)$. Un nouvel État C de population $165$ entre avec deux sièges ; le nouveau total devient $P'=1165$ et $H'=12$ :

| État | Population | Quota initial | Sièges initiaux | Nouveau quota | Nouveau reste | Nouveaux sièges |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $842$ | $8,420$ | $8$ | $8,673$ | $0,673$ | $9$ |
| B | $158$ | $1,580$ | $2$ | $1,627$ | $0,627$ | $1$ |
| C (nouvel État) | $165$ | — | — | $1,700$ | $0,700$ | $2$ |
| Total | $1000 \to 1165$ | $10 \to 12$ | $10$ | $12,000$ | 2 sièges restants | $12$ |

Le diviseur standard diminue de $100$ à $1165/12 \approx 97,083$, ce qui multiplie les quotas anciens par environ $1,03004$. Le quota de A progresse de $0,253$, contre $0,047$ pour B ; son reste dépasse celui de B, qui perd un siège malgré l'absence de changement démographique entre les anciens États. Ce changement viole la cohérence de la répartition.
---

## 5. Théorie unifiée des méthodes de diviseurs (plus fortes moyennes) et fonctions jalons $d(n)$

### 5.1 Principe des jalons et arrondi généralisé

Les <strong>méthodes de diviseurs</strong> divisent chaque population $p_i$ par un diviseur modifiable $x > 0$ et arrondissent le quotient $q = p_i / x$ à l'aide d'une <strong>fonction jalon (Signpost Function) $d(n) \in [n, n+1]$</strong> :

$$[q]_d = n \iff d(n-1) < q < d(n), \qquad a_i = \left[\frac{p_i}{x}\right]_d, \qquad \sum_{i=1}^s a_i = H$$

On pose $d(-1)=0$. Si $q=d(n)$ est exactement sur une frontière, le siège dépend de la règle de départage retenue.

### 5.2 Équivalence avec la méthode de la plus forte moyenne

Si le quotient ne tombe pas sur un jalon, on a $d(a_i - 1) < p_i/x < d(a_i)$. En isolant $x$ :

$$\frac{p_i}{d(a_i)} < x < \frac{p_i}{d(a_i - 1)}$$

Pour $a_i=0$, la borne supérieure est interprétée comme $+\infty$. Aux frontières, le départage suit la règle adoptée. L'État $i$ obtient son siège $(n+1)$ selon la valeur de priorité :

$$\text{Priority}(i,n)=\frac{p_i}{d(n)}$$

Attribuer les $H$ sièges revient exactement à sélectionner les $H$ plus grandes <strong>valeurs de priorité $\text{Priority}(i, n) = \frac{p_i}{d(n)}$</strong>. Puisque le classement global ne change pas quand $H$ augmente et que le rapport de priorité entre deux États vérifie :

$$\frac{p_i'}{p_j'} \ge \frac{p_i}{p_j} \implies \frac{p_i' / d(n)}{p_j' / d(m)} = \frac{p_i'}{p_j'} \cdot \frac{d(m)}{d(n)} \ge \frac{p_i}{p_j} \cdot \frac{d(m)}{d(n)} = \frac{p_i / d(n)}{p_j / d(m)}$$

<strong>toutes les méthodes de diviseurs sont totalement immunisées contre les trois paradoxes !</strong>

### 5.3 Comparaison des cinq méthodes de diviseurs historiques

| Nom de la méthode (Alias électoral) | Auteurs & Année | Jalon $d(n)$ | Suite des diviseurs $d(0), d(1), d(2), \dots$ | Sièges min. | Biais de taille & Critère d'optimisation | Risque de violation des quotas |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>1. Méthode de Jefferson</strong> (<strong>D'Hondt</strong>) | Jefferson (1792)<br/>D'Hondt (1878) | $n + 1$ (Partie entière) | $1, 2, 3, 4, \dots$ | $0$ siège | <strong>Favorise fortement les grands États / partis</strong> | Viole le <strong>quota supérieur</strong> ($a_i > \lceil q_i \rceil$) |
| <strong>2. Méthode de Webster</strong> (<strong>Sainte-Laguë</strong>) | Webster (1832)<br/>Sainte-Laguë (1910) | $n + 0,5$ (Moy. arithmétique) | $0,5, \; 1,5, \; 2,5, \dots$ (ou $1, 3, 5, \dots$) | $0$ siège | <strong>Totalement neutre (sans biais de taille)</strong> | Peut violer (rarement) les quotas supérieur et inférieur |
| <strong>3. Huntington-Hill</strong> (<strong>Proportions égales</strong>) | Hill (1911)<br/>Huntington (1921) | $\sqrt{n(n+1)}$ (Moy. géométrique) | $0, \sqrt{2}, \sqrt{6}, \sqrt{12}, \dots$ | $1$ siège | Minimise l'inégalité relative $T_{ij}$ ; <strong>Chambre des représentants US depuis 1941</strong> | Peut violer les quotas supérieur et inférieur |
| <strong>4. Méthode de Dean</strong> (<strong>Moy. harmonique</strong>) | J. Dean (1832) | $\frac{2n(n+1)}{2n+1}$ (Moy. harmonique) | $0, \frac{4}{3}, \frac{12}{5}, \frac{24}{7}, \dots$ | $1$ siège | Minimise l'écart absolu de taille des circonscriptions $p_i/a_i$ | Peut violer les quotas supérieur et inférieur |
| <strong>5. Méthode d'Adams</strong> (<strong>Plus petits diviseurs</strong>) | J. Q. Adams (1832) | $n$ (Plafond $\lceil q \rceil$) | $0, 1, 2, 3, \dots$ | $1$ siège | <strong>Favorise fortement les petits États</strong> | Viole le <strong>quota inférieur</strong> ($a_i < \lfloor q_i \rfloor$) |

D'après l'inégalité classique des moyennes arithmétique, géométrique et harmonique (AM-GM-HM) :

$$T_{ij} = \frac{a_i / p_i}{a_j / p_j} - 1, \qquad d(n) = \sqrt{n(n+1)}$$

$$n < \underbrace{\frac{2n(n+1)}{2n+1}}_{\text{Dean (HM)}} < \underbrace{\sqrt{n(n+1)}}_{\text{Huntington-Hill (GM)}} < \underbrace{n + 0.5}_{\text{Webster (AM)}} < n + 1$$

---

## 6. Le théorème d'impossibilité de Balinski-Young (1982)

### 6.1 Exemples de violation des quotas par Webster

Même la <strong>méthode de Webster / Sainte-Laguë ($d(n) = n + 0,5$, arrondi à l'entier le plus proche)</strong> viole à la fois le quota inférieur et le quota supérieur :
1. <strong>Violation du quota inférieur ($H = 10, P = 1000$)</strong> : Soit un grand État A ($p_A = 832 \implies q_A = 8,320$, quota inférieur <strong>$8$ sièges</strong>) et trois petits États B, C, D ($p_i = 56 \implies q_i = 0,560$). Avec le diviseur $x = 111$, les trois petits États ont $56/111 \approx 0,5045 > 0,5$ et sont tous arrondis à $1$ siège ($3$ au total), tandis que le grand État A obtient $832/111 \approx 7,4955 < 7,5$, arrondi à <strong>$7$ sièges</strong> — violant son quota inférieur de $8$ sièges !
2. <strong>Violation du quota supérieur ($H = 10, P = 1000$)</strong> : Soit un grand État A ($p_A = 795 \implies q_A = 7,950$, quota supérieur <strong>$8$ sièges</strong>) et cinq petits États B–F ($p_i = 41 \implies q_i = 0,410$). Avec $x = 83$, les cinq petits États ont $41/83 \approx 0,4940 < 0,5$ ($0$ siège chacun), tandis que l'État A obtient $795/83 \approx 9,5783 > 9,5$, raflant les <strong>$10$ sièges</strong> — soit $2$ sièges au-dessus de son quota supérieur !

### 6.2 Énoncé et idée de la preuve

En 1982, Balinski et Young ont établi leur théorème définitif :
- <strong>Théorème 1 (Caractérisation des méthodes de diviseurs)</strong> : Toute méthode définie pour tous les problèmes de répartition, anonyme, homogène et cohérente vérifie la <strong>monotonie démographique</strong> si et seulement si c'est une <strong>méthode de diviseurs</strong> reposant sur une fonction jalon non décroissante.
- <strong>Théorème 2 (Théorème d'impossibilité de Balinski-Young, 1982)</strong> : Pour $s \ge 4$ États et $H \ge 7$ sièges, <strong>il n'existe aucune méthode de répartition qui satisfasse simultanément la monotonie démographique et la règle des quotas ($\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil$)</strong>.

En effet, modifier le diviseur commun $x$ multiplie tous les quotas exacts par le même facteur $\lambda = D/x$ ($p_i/x = \lambda q_i$). Le décalage absolu $\Delta q_A = |1 - \lambda| q_A$ d'un grand État étant proportionnel à sa taille $q_A$, il franchit inévitablement des frontières entières lorsque plusieurs petits États basculent simultanément autour d'un jalon $d(k)$.

```mermaid
flowchart TD
    GOAL["Exigences d'une répartition idéale"]
    MONO["Monotonie démographique : croître plus vite ne fait pas perdre de siège"]
    QUOTA["Règle des quotas : ⌊qᵢ⌋ ≤ aᵢ ≤ ⌈qᵢ⌉"]
    CHAR["Caractérisation : sous les hypothèses, une méthode monotone est une méthode de diviseurs"]
    LIMIT["Le diviseur commun peut faire sortir le quota d'un grand État de ses bornes"]
    IMPOSS["Pour s ≥ 4 et H ≥ 7, les deux exigences ne sont pas toujours compatibles"]
    GOAL --> MONO
    GOAL --> QUOTA
    MONO --> CHAR --> LIMIT
    QUOTA --> LIMIT --> IMPOSS
```

L'idée est la suivante : la monotonie démographique, avec les hypothèses du Théorème 1, restreint les méthodes aux méthodes de diviseurs. Plusieurs petits États proches d'un jalon peuvent imposer une hausse du diviseur commun $x$ au-dessus du diviseur standard $D=P/H$. Tous les quotas sont alors réduits dans la même proportion, mais la perte absolue est plus grande pour un grand État ; son quota peut passer sous la borne inférieure. Dans l'autre sens, une baisse du diviseur peut lui faire dépasser la borne supérieure.

En 1975, Balinski et Young avaient aussi construit une méthode des quotas qui respecte la règle des quotas et la monotonie de la Chambre, mais qui peut encore produire le paradoxe de la population. Éviter un paradoxe ne signifie pas éviter tous les autres.

---

## 7. Écho au théorème d'impossibilité d'Arrow

Le théorème de Balinski-Young (1982) est souvent rapproché du <strong>théorème d'impossibilité d'Arrow</strong> (1951), en théorie du choix social :

- <strong>Arrow, agrégation des préférences</strong> : avec au moins trois options, aucune règle collective ne satisfait simultanément des exigences telles que l'efficacité de Pareto, l'indépendance des options non pertinentes (IIA) et la non-dictature.
- <strong>Balinski-Young, répartition proportionnelle</strong> : dans les conditions du théorème, on ne peut garantir simultanément la règle des quotas et la monotonie démographique.

Ces résultats ne rendent pas la justice mathématique vaine. Ils montrent que plusieurs critères raisonnables peuvent entrer en conflit ; les institutions doivent donc expliciter les compromis qu'elles acceptent.

1. <strong>Privilégier les quotas (Hamilton / plus forts restes)</strong> : ce choix est utile lorsque le nombre total de sièges est fixé et que chaque État doit rester dans son intervalle de quota.
2. <strong>Privilégier la monotonie et l'absence des paradoxes discutés (méthodes de diviseurs)</strong> : ces méthodes conviennent lorsque les populations ou le nombre de sièges changent, mais elles ne garantissent pas toujours les quotas. Jefferson/D'Hondt favorise les grands États ou partis ; Webster/Sainte-Laguë vise la neutralité de taille ; Huntington-Hill minimise une mesure d'écart relatif et est utilisé à la Chambre des représentants des États-Unis ; Adams protège la représentation minimale des petits États.

Les mêmes choix apparaissent dans la répartition de ressources informatiques, d'effectifs entre services ou de droits de vote : dès que des proportions continues doivent devenir des unités entières dont le total est fixé, la question de l'équité et de ses compromis revient.

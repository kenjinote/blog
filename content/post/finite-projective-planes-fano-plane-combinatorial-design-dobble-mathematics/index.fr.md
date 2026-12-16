---
title: "Comment concevoir un jeu où deux cartes quelconques partagent toujours un unique symbole ? Le monde de la géométrie finie"
description: "Une exploration mathématique de Dobble et des plans projectifs finis : le plan de Fano, les corps finis, les designs combinatoires, l'inexistence démontrée aux ordres 6 et 10 et la question ouverte de l'ordre 12."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "Mathématiques"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

Si vous avez déjà ouvert la petite boîte ronde du célèbre jeu de société <strong>Dobble</strong> (vendu en Amérique du Nord sous le nom de <strong>Spot It!</strong>), vous connaissez sa règle d'une simplicité désarmante : chaque carte ronde comporte <strong>huit symboles différents</strong>. Dès que l'on retourne deux cartes sur la table, les joueurs s'affrontent pour nommer en premier le symbole identique.

Quiconque y joue quelques minutes est frappé par une propriété mathématique fascinante : <strong>quelles que soient les deux cartes choisies dans le paquet, elles possèdent toujours un symbole en commun — et jamais plus d'un seul !</strong>

Derrière ce jeu familial se cache un bel exemple de rencontre entre la <strong>géométrie projective finie</strong>, les <strong>corps finis ($\mathbb{F}_q$)</strong> et les <strong>designs combinatoires</strong>. La construction des plans complets mène au problème des 36 officiers d'Euler, au théorème de Bruck-Ryser-Chowla, à la preuve qu'aucun plan projectif d'ordre 10 n'existe et à la question encore ouverte de l'ordre 12.

---

## Chapitre 1 : Trois mystères mathématiques dans la boîte de Dobble

La construction complète du plan projectif d’ordre 7 présentée plus loin utilise 57 symboles. La règle de correspondance entre chaque paire de cartes, à elle seule, n’impose pas ce nombre. Le nombre de cartes candidates de 8 symboles formées à partir de ces 57 symboles est :

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1\,652\,411\,475$$

Il existe plus de <strong>1,65 milliard de cartes candidates</strong>. Choisir parmi elles une famille dont chaque paire partage un symbole est un problème combinatoire ; la construction algébrique donne directement toute la structure. Cela soulève trois mystères :
1. <strong>Le plan projectif complet d'ordre 7</strong> : il contient <strong>57 cartes et 57 symboles</strong>. Les sources consultées n'expliquent pas pourquoi la boîte commerciale contient 55 cartes.
2. <strong>L'algorithme algébrique</strong> : Comment générer d'un seul coup les 57 cartes sans aucun essai-erreur ?
3. <strong>L'existence des plans projectifs complets</strong> : pourquoi existe-t-il des plans d'ordres $2,3,4,5,7$, alors qu'il a été démontré qu'aucun plan projectif d'ordre $6$ ou $10$ n'existe ? Ces résultats concernent les plans projectifs complets, pas toute collection de cartes dont chaque paire partage exactement un symbole.

---

## Chapitre 2 : De la géométrie euclidienne à la géométrie projective — Points à l'infini et dualité

### 2.1 Supprimer l’exception des parallèles

Dans le plan euclidien classique ($\mathbb{R}^2$), deux points distincts déterminent une unique droite, mais deux droites distinctes se coupent en un unique point — <em>sauf si elles sont parallèles</em>. Aux XVIIe et XIXe siècles, les mathématiciens français <strong>Girard Desargues (1639)</strong> et <strong>Jean-Victor Poncelet (1822)</strong> ont éliminé cette exception en formalisant le point de fuite des peintres de la Renaissance :
1. À chaque faisceau de droites parallèles de pente $m$, on adjoint un <strong>point à l'infini $P_\infty(m)$</strong> par lequel passent toutes les droites de pente $m$.
2. Tous les points à l'infini $\{P_\infty(m)\}$ sont réunis sur une unique droite nouvelle, la <strong>droite à l'infini $\ell_\infty$</strong> (l'horizon).

### 2.2 Les trois axiomes et le principe de dualité

On obtient ainsi un <strong>plan projectif $(\mathcal{P}, \mathcal{L}, \mathcal{I})$</strong> régi par trois axiomes :
- <strong>Axiome P1</strong> : Par deux points distincts $P \neq Q$ passe <strong>une unique</strong> droite $\ell$.
- <strong>Axiome P2</strong> : Deux droites distinctes $\ell_1 \neq \ell_2$ se coupent en <strong>un unique</strong> point $P$.
- <strong>Axiome P3 (Non-dégénérescence)</strong> : Il existe au moins <strong>quatre points en position générale</strong> (aucun triplet n'étant aligné).

L'échange des mots « Point » et « Droite » laisse le système d'axiomes invariant : c'est le <strong>principe de dualité</strong>, qui fournit le dictionnaire exact du jeu Dobble :

| Concept de géométrie projective | Interprétation A (Dictionnaire standard) | Interprétation B (Dictionnaire dual) |
| :--- | :--- | :--- |
| <strong>Point $P \in \mathcal{P}$</strong> | <strong>Un symbole (icône)</strong> | <strong>Une carte</strong> |
| <strong>Droite $\ell \in \mathcal{L}$</strong> | <strong>Une carte (ensemble de symboles)</strong> | <strong>Un symbole (ensemble des cartes où il figure)</strong> |
| <strong>Incidence $(P, \ell) \in \mathcal{I}$</strong> | Le symbole $P$ est imprimé sur la carte $\ell$ | La carte $P$ affiche le symbole $\ell$ |
| <strong>Sens de l'axiome P1</strong> | Chaque paire de symboles figure sur une seule carte | <strong>Chaque paire de cartes partage un unique symbole</strong> |
| <strong>Sens de l'axiome P2</strong> | <strong>Deux cartes distinctes partagent un unique symbole</strong> | Deux symboles distincts figurent ensemble sur une unique carte |

```mermaid
flowchart TD
    subgraph Affine["1. Plan euclidien / affin classique"]
        A1["2 points distincts déterminent 1 unique droite"]
        A2["Les droites parallèles ne se coupent jamais (Exception)"]
    end
    subgraph Completion["2. Complétion projective (Desargues 1639 & Poncelet 1822)"]
        B1["Ajouter un point à l'infini P_inf(m) pour chaque pente m"]
        B2["Relier tous les points à l'infini en une droite à l'infini l_inf"]
    end
    subgraph Projective["3. Axiomes du plan projectif (P, L, I)"]
        C1["Axiome P1 : 2 points distincts appartiennent à 1 unique droite"]
        C2["Axiome P2 : 2 droites distinctes se coupent en 1 unique point"]
        C3["Axiome P3 : Il existe 4 points dont jamais 3 ne sont alignés"]
    end
    subgraph Dobble["4. Traduction duale vers le jeu Dobble (Spot It!)"]
        D1["Point P  <--->  Symbole"]
        D2["Droite l  <--->  Carte (sous-ensemble de symboles)"]
        D3["Toute paire de cartes se coupe en un unique symbole commun !"]
    end
    Affine --> Completion --> Projective --> Dobble
```

---

## Chapitre 3 : Le théorème de comptage d'ordre $n$ et le plan de Fano $PG(2, 2)$

### 3.1 Démonstration de la formule $N=n^2+n+1$

Dans un plan projectif fini, toutes les droites portent le même nombre de points et tous les points appartiennent au même nombre de droites. En fixant un point $P_0$, les $n+1$ droites qui le traversent partitionnent les autres points en groupes de $n$ ; on obtient $1+(n+1)n=n^2+n+1$. Par dualité, le même compte vaut pour les droites.

> <strong>Théorème 3.1 (Comptage d'un plan projectif fini d'ordre $n$)</strong> :
> Pour tout plan projectif fini $(\mathcal{P}, \mathcal{L}, \mathcal{I})$, il existe un entier $n \ge 2$ (l'<strong>ordre</strong> du plan) tel que chaque droite contient $k = n + 1$ points, chaque point appartient à $r = n + 1$ droites, et le nombre total de points et de droites vaut :
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>Démonstration</strong> : En fixant un point de référence $P_0$, tout autre point $Q \neq P_0$ appartient (par P1 et P2) à l'une et une seule des $n + 1$ droites passant par $P_0$. Comme chacune de ces $n + 1$ droites porte $n$ points distincts de $P_0$, on compte $|\mathcal{P}| = 1 + (n + 1)n = n^2 + n + 1$. Un plan projectif d'ordre 7 comporte donc 57 points et 57 droites. Ce décompte décrit le plan complet et ne fixe pas de maximum pour toute collection de cartes respectant seulement la règle de correspondance.

### 3.2 La plus petite géométrie finie : le plan de Fano $PG(2, 2)$ ($n = 2$)

Pour $n = 2$ ($k = 3$ symboles par carte, $N = 7$ cartes), le géomètre italien <strong>Gino Fano (1892)</strong> découvrit le <strong>plan de Fano $PG(2, 2)$</strong>. Ses 7 points correspondent aux 7 vecteurs binaires non nuls de $\mathbb{F}_2^3 \setminus \{\mathbf{0}\}$ (trois points formant une droite si et seulement si leur somme XOR vaut $u \oplus v \oplus w = \mathbf{0}$), ou aux translatés cycliques de l'<strong>ensemble à différences parfaites $\{1, 2, 4\} \pmod 7$</strong> :

#### Méthode A : vecteurs non nuls de $\mathbb{F}_2^3$

On prend les sept vecteurs binaires non nuls. Pour deux points distincts $u$ et $v$, le troisième point de leur droite est $w=u\oplus v$.

#### Méthode B : ensemble cyclique à différences $\{1,2,4\} \pmod 7$

Les différences entre ses éléments distincts donnent une fois chacun les six résidus non nuls modulo 7. Les décalages cycliques de cet ensemble forment les sept droites, et donc les sept cartes.

| Carte | Décalage cyclique $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | Les 3 symboles de la carte | Rôle géométrique dans le diagramme de Fano |
| :---: | :---: | :---: | :--- |
| <strong>Carte $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | Côté extérieur 1 du triangle équilatéral |
| <strong>Carte $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | Côté extérieur 2 du triangle équilatéral |
| <strong>Carte $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | Côté extérieur 3 du triangle équilatéral |
| <strong>Carte $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | Médiane 1 (sommet vers milieu opposé) |
| <strong>Carte $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | Médiane 2 (sommet vers milieu opposé) |
| <strong>Carte $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | Médiane 3 (sommet vers milieu opposé) |
| <strong>Carte $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>Le cercle inscrit passant par les 3 milieux !</strong> |

---

## Chapitre 4 : Coordonnées homogènes sur les corps de Galois $\mathbb{F}_q$ et anatomie du Dobble ($n = 7$)

### 4.1 Corps finis et puissances premières

Un <strong>corps fini (corps de Galois) $\mathbb{F}_q$</strong> à $q$ éléments existe <strong>si et seulement si $q = p^r$ est une puissance d'un nombre premier $p$</strong>.

### 4.2 Construction de $PG(2,q)$ par coordonnées homogènes

Si $q=p^r$ avec $r>1$, le corps fini n’est pas l’anneau des entiers modulo $q$ ; on peut le construire comme quotient par un polynôme irréductible.

Dans l'espace vectoriel $\mathbb{F}_q^3 \setminus \{\mathbf{0}\}$, les classes de proportionnalité $[x : y : z] \sim [\lambda x : \lambda y : \lambda z]$ ($\lambda \in \mathbb{F}_q^\times$) forment $\frac{q^3-1}{q-1} = q^2 + q + 1$ points projectifs, et les plans vectoriels d'équation $ax + by + cz = 0$ définissent les $q^2 + q + 1$ droites du <strong>plan desarguesien $PG(2, q)$</strong>. Deux sous-espaces distincts de dimension 2 de $\mathbb{F}_q^3$ se coupent en dimension 1 ; deux droites projectives distinctes partagent donc un point unique.

### 4.3 Construction complète d’ordre 7

Pour Dobble ($q = 7$, arithmétique modulo 7 dans $\mathbb{F}_7=\{0,\dots,6\}$), la construction se répartit en symboles et cartes :

#### Les 57 symboles

On obtient 49 points affines $P_{x,y}=[x:y:1]$ et huit points à l’infini $I_m=[1:m:0]$ ($m=0,\dots,6$) et $I_\infty=[0:1:0]$.

#### Les 57 cartes

Les cartes se répartissent en :

1. <strong>49 cartes de droites affines $L_{m,b}$</strong> : les 7 points $\{(x, mx+b \bmod 7)\}$ complétés par le point à l'infini $I_m$.
2. <strong>7 cartes verticales $V_c$</strong> : les 7 points $\{(c, y)\}$ complétés par le point à l'infini vertical $I_\infty$.
3. <strong>1 carte d'horizon $L_\infty$</strong> : les 8 points à l'infini $\{I_0, \dots, I_6, I_\infty\}$.

Par ailleurs, le <strong>théorème de Singer (1938)</strong> permet d’engendrer les 57 cartes par décalage cyclique $D+i \pmod{57}$ de l’ensemble à différences $D=\{0,1,3,13,32,36,43,52\} \pmod{57}$.

### 4.4 Pourquoi la boîte commerciale contient-elle 55 cartes ?

Le plan complet comporte 57 cartes. En retirer deux quelconques préserve le fait que chaque paire restante partage exactement un symbole, mais les paires de points portées par ces deux droites ne figurent plus ensemble et la fréquence des symboles n’est plus uniforme. Cela montre qu’on peut obtenir 55 cartes en partant du plan complet ; cela ne prouve pas que le produit commercial ait été fabriqué ainsi. Les sources consultées n’expliquent pas pourquoi la boîte contient 55 cartes.

---

## Chapitre 5 : Les 36 officiers d'Euler, Bruck-Ryser-Chowla et les frontières $n = 10$ et $n = 12$

Le chapitre traite de l’existence de plans projectifs complets, question différente de l’existence de n’importe quelle famille de cartes dont chaque paire partage un symbole.

### 5.1 BIBD et inégalité de Fisher

Un plan projectif d'ordre $n$ est un plan en blocs symétrique $(n^2+n+1, n+1, 1)$-BIBD (atteignant l'égalité $b = v$ de l'inégalité de Fisher) et, d'après le <strong>théorème de R. C. Bose (1938)</strong>, il existe si et seulement s'il existe <strong>$n - 1$ carrés latins mutuellement orthogonaux (MOLS) d'ordre $n$</strong>.

Pour un BIBD de paramètres $(v,b,r,k,\lambda)$, le double comptage donne $vr=bk$ et $r(k-1)=\lambda(v-1)$. Sa matrice d’incidence vérifie $MM^\top=(r-\lambda)I+\lambda J$. Dans un design non trivial, cette matrice est de rang $v$ ; comme elle a $v$ lignes et $b$ colonnes, $b\ge v$ (inégalité de Fisher). Un plan projectif atteint l’égalité : $v=b=n^2+n+1$, $r=k=n+1$ et $\lambda=1$.

### 5.2 Carrés latins et problème des 36 officiers


Un plan projectif d’ordre 6 exigerait cinq MOLS d’ordre 6. Le problème d’Euler demande s’il en existe au moins deux ; Gaston Tarry a démontré en 1900 que deux carrés latins d’ordre 6 ne peuvent pas être orthogonaux. Le plan projectif d’ordre 6 n’existe donc pas. Ce résultat n’exclut pas toute famille de 43 cartes à sept symboles.
### 5.3 Théorème de Bruck-Ryser-Chowla

- <strong>Théorème de Bruck-Ryser-Chowla (1949)</strong> : Si un plan projectif fini d'ordre $n$ existe avec $n \equiv 1 \text{ ou } 2 \pmod 4$, alors $n$ doit être la <strong>somme de deux carrés d'entiers</strong> :
  $$n = a^2 + b^2 \quad (a, b \in \mathbb{Z})$$
  Ce théorème foudroie instantanément $n = 6, 14, 21, 22, 30, \dots$ ! Par exemple, 6 et 14 sont congrus à 2 modulo 4 sans être somme de deux carrés, et 21 est congru à 1 modulo 4 sans l’être non plus. En revanche, $10=1^2+3^2$, si bien que le critère ne tranche pas le cas de l’ordre 10.
### 5.4 Ordre 10 : preuve de non-existence ; ordre 12 : question ouverte

- <strong>Ordre $n = 10$</strong> : Comme $10 = 1^2 + 3^2$, Bruck-Ryser-Chowla n'exclut pas ce cas. La recherche de Lam, Thiel et Swiercz publiée en 1989 concluait qu'aucun plan projectif d'ordre 10 n'existait. La partie informatique examinait les configurations de poids 19 du code binaire ; les poids antérieurs avaient été éliminés en 1973, 1983 et 1986. L’étude SAT de 2021 a fourni des certificats vérifiables par des tiers et signalé des divergences entre certains décomptes de la recherche de 1989 et de la vérification indépendante de 2011. Ses auteurs ont précisé que l’argument complet ne constituait pas une preuve entièrement formalisée, car certains résultats théoriques utilisés et certains scripts n’étaient pas formellement vérifiés. La preuve concerne les plans projectifs, pas tout jeu de 111 cartes.
- <strong>Ordre $n = 12$</strong> : Comme 12 n'est pas une puissance première, le corps $\mathbb{F}_{12}$ n'existe pas ; et comme $12 \equiv 0 \pmod 4$, la condition nécessaire de Bruck-Ryser-Chowla ne s'applique pas. L'existence d'un plan projectif d'ordre 12 reste une question ouverte. Cela ne démontre pas l'impossibilité de jeux arbitraires de 157 cartes et 13 symboles par carte.

### 5.5 État connu des plans projectifs d’ordre 2 à 14

```mermaid
flowchart TD
    Start["Question : Existe-t-il un plan projectif fini d'ordre n ?<br/>(k = n + 1 points par droite ; N = n^2 + n + 1 points et droites)"]
    CheckPP{"L'ordre n est-il une puissance d'un nombre premier ?<br/>n = p^r (p premier, r >= 1)"}
    ConstructGF["[EXISTE — OUI]<br/>Construire PG(2, q) par coordonnées homogènes sur le corps de Galois F_q !<br/>Exemples : n=2 (7 cartes), n=3 (13), n=4 (21), n=5 (31),<br/>n=7 (Dobble : 57 cartes), n=8 (73), n=9 (91)"]
    CheckBRC{"A-t-on n ≡ 1 ou 2 (mod 4) ?"}
    CheckSumSq{"n est-il somme de deux carrés ?<br/>n = a^2 + b^2"}
    RejectBRC["[PAS DE PLAN PROJECTIF]<br/>Exclu par Bruck-Ryser-Chowla.<br/>Exemples : n=6 (aussi par Tarry), n=14, 21, 22, 30..."]
    Case10{"A-t-on n = 10 ?<br/>(10 = 1^2 + 3^2)"}
    Reject10["[PAS DE PLAN PROJECTIF]<br/>Lam, Thiel et Swiercz (1989) ; certificat SAT publié en 2021.<br/>Cela ne concerne pas tout jeu de 111 cartes."]
    OpenProblem["[PROBLÈME OUVERT NON RÉSOLU]<br/>Frontière de la conjecture de la puissance première (PPC) !<br/>Plus petit ordre ouvert : n = 12 (13 symboles, 157 cartes),<br/>suivi de n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "Oui" --> ConstructGF
    CheckPP -- "Non (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "Oui" --> CheckSumSq
    CheckSumSq -- "Non" --> RejectBRC
    CheckSumSq -- "Oui (n = 10, 18, 26...)" --> Case10
    Case10 -- "Oui" --> Reject10
    Case10 -- "Non" --> OpenProblem
    CheckBRC -- "Non (n ≡ 0, 3 mod 4)" --> OpenProblem
```

| Ordre $n$ | Symboles par carte $k = n+1$ | Cartes & symboles $N = n^2+n+1$ | Existe-t-il ? | Construction mathématique ou preuve de non-existence |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>Oui (unique)</strong> | Premier $2$ : plus petit plan projectif <strong>plan de Fano $PG(2, 2)$</strong> |
| <strong>$n = 3, 4, 5$</strong> | $4, 5, 6$ | <strong>$13, 21, 31$</strong> | <strong>Oui (unique)</strong> | Puissances premières $3, 2^2, 5$ : $PG(2, q)$ sur $\mathbb{F}_q$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>Aucun plan</strong> | $6 \equiv 2 \pmod 4$, $6 \neq a^2+b^2$. <strong>36 officiers d'Euler / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>Oui (unique)</strong> | Premier $7$ : $PG(2, 7)$ sur $\mathbb{F}_7$. <strong>Jeu Dobble commercial (55 cartes dans la boîte)</strong> |
| <strong>$n = 8, 9$</strong> | $9, 10$ | <strong>$73, 91$</strong> | <strong>Oui ($1$ et $4$ types)</strong> | Puissances premières $2^3, 3^2$ : pour $n=9$, $PG(2,9)$ + trois plans non desarguesiens : Hall, son dual et Hughes |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>Aucun plan</strong> | $10 = 1^2+3^2$, mais cas exclu par Lam et al. (1989) ; des certificats SAT ont été publiés en 2021. |
| <strong>$n = 11, 13$</strong> | $12, 14$ | <strong>$133, 183$</strong> | <strong>Oui</strong> | Nombres premiers $11, 13$ : $PG(2, 11)$ et $PG(2, 13)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>[Problème ouvert]</strong> | $12 \equiv 0 \pmod 4$ : hors de portée de Bruck-Ryser-Chowla. <strong>Plus petit ordre non résolu !</strong> |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>Non (impossible)</strong> | $14 \equiv 2 \pmod 4$ et $14 \neq a^2+b^2$. <strong>Éliminé par Bruck-Ryser-Chowla</strong> |

Les résultats de non-existence ci-dessus concernent les plans projectifs complets, et non toutes les collections de cartes où chaque paire partage exactement un symbole.

## Conclusion : les mathématiques dans une boîte de jeu

La règle de Dobble relie un jeu familial à la géométrie projective finie et à la combinatoire. Le plan d’ordre 7 donne une structure complète de 57 cartes, tandis que la boîte commerciale en contient 55 ; sans documentation, il ne faut pas supposer qu’elle résulte simplement de la suppression de deux cartes du plan. Les formules de comptage, les constructions sur les corps finis et les théorèmes de non-existence montrent comment un jeu mène à des questions profondes des mathématiques discrètes.

## Références

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- C. W. H. Lam, L. Thiel et S. Swiercz, « The non-existence of finite projective planes of order 10 », *Canadian Journal of Mathematics* (1989), [DOI](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., « A SAT-Based Resolution of Lam’s Problem », *AAAI* (2021), [article](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf) et [certificat](https://zenodo.org/records/4310317).
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- Université de Chicago, [notes sur les plans projectifs finis](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).

---
title: "Comment partager un gâteau de manière 'juste' ? Les mathématiques du partage sans envie"
date: 2026-10-14T01:00:00+09:00
draft: false
slug: "fair-division-cake-cutting-envy-free-proportionality-mathematics"
tags:
  - Mathématiques
  - Théorie des jeux
  - Théorie de la décision
  - Algorithmes
  - Économie
categories:
  - Mathématiques
image: "eyecatch.jpg"
math: true
---

Partager un héritage, diviser les biens lors d'un divorce ou répartir les chambres et le loyer entre colocataires confronte l'être humain à la notion de <strong>justice (équité)</strong>.

La méthode intuitive ancestrale à deux personnes est : *« L'un coupe, l'autre choisit (Cut and Choose) »*. Celui qui coupe s'assure de faire deux parts d'égale valeur, et celui qui choisit prend sa part préférée.

Mais comment procéder avec <strong>trois participants ou plus</strong> ?
Et si le gâteau n'est pas homogène (chocolat d'un côté, fraises de l'autre) et que les goûts divergent ? Une découpe géométrique égale en volume frustrera inévitablement celui qui déteste les fraises.

Existe-t-il une règle mathématique garantissant que chacun estime avoir reçu une part équitable et que <strong>personne n'envie la part d'autrui</strong> ?

C'est l'objet de la <strong>théorie du partage équitable (Fair Division)</strong>, ou <strong>problème de découpe du gâteau (Cake-Cutting Problem)</strong>. Formalisé dans les années 1940 par Hugo Steinhaus, ce domaine allie théorie de la mesure, topologie (lemme de Sperner), théorie des jeux et algorithmique. En 2016, Haris Aziz et Simon Mackenzie ont résolu une énigme cinquantenaire en publiant le premier algorithme fini et borné pour un nombre arbitraire $n$ de personnes.

---

## 1. Modélisation mathématique par la théorie de la mesure

### 1.1 Le gâteau comme continuum
Dans le modèle classique, le gâteau est l’intervalle unité $X=[0,1]$. Plus généralement, $X$ peut être tout sous-ensemble compact et mesurable de l’espace euclidien de dimension $d$, $\mathbb{R}^d$. Chaque part est un sous-ensemble mesurable $A\in\mathcal{B}(X)$, où $\mathcal{B}(X)$ désigne la $\sigma$-algèbre borélienne relative à $X$.

### 1.2 Mesures de valeur subjectives
Chaque participant $i \in \{1, \dots, n\}$ possède une mesure de valeur privée non négative et non atomique $V_i: \mathcal{B}(X) \to [0, 1]$ :
1. <strong>Normalisation</strong> : $V_i(X) = 1, V_i(\emptyset) = 0$.
2. <strong>σ-additivité</strong> : pour toute suite dénombrable d’ensembles mesurables deux à deux disjoints, la mesure de leur réunion est la somme de leurs mesures :
   $$
   V_i\left(\bigcup_{k=1}^{\infty} A_k\right) = \sum_{k=1}^{\infty} V_i(A_k)
   $$
3. <strong>Absence d'atomes et divisibilité</strong> : pour toute part mesurable $A$ telle que $V_i(A)>0$ et tout $\alpha\in[0,1]$, il existe $B\subseteq A$ tel que $V_i(B)=\alpha V_i(A)$.

Si $V_i$ est absolument continue par rapport à la mesure de Lebesgue sur $X$, elle possède une densité intégrable non négative $v_i:X\to\mathbb{R}_{\ge0}$ telle que

$$
V_i(A)=\int_A v_i(x)\,dx,\qquad \int_X v_i(x)\,dx=1.
$$

---

## 2. Quatre critères de justice : Proportionnalité vs Absence d'envie

Pour une partition $(X_1, \dots, X_n)$ :

| Critère | Définition formelle | Signification | Repère |
| :---: | :---: | :---: | :---: |
| <strong>Proportionnalité (PROP)</strong> | $\forall i, \quad V_i(X_i) \ge \frac{1}{n}$ | Chacun reçoit au moins $1/n$ de la valeur totale selon son propre étalon | Les procédures classiques remontent aux travaux des années 1940 ([Steinhaus, 1948](https://www.jstor.org/stable/1914289)). |
| <strong>Absence d'envie (EF)</strong> | $\forall i, j, \quad V_i(X_i) \ge V_i(X_j)$ | Nul ne préfère la part d'un autre à la sienne | Construire un partage complet sans envie est un défi central et techniquement difficile de la théorie moderne. |
| <strong>Équité (EQ)</strong> | $\forall i, j, \quad V_i(X_i) = V_j(X_j)$ | Utilités subjectives strictement identiques | Suppose que les échelles d’utilité soient comparables entre les personnes. |
| <strong>Optimalité de Pareto (PE)</strong> | Aucune réallocation n'améliore le sort de l'un sans léser autrui | Toute amélioration réalisable pour une personne détériore la situation d’au moins une autre | Critère standard en économie et en optimisation. |

### Pourquoi l'absence d'envie est une condition plus forte
Pour $n=2$, proportionnalité et absence d'envie coïncident. Dès $n=3$, la proportionnalité n'exclut pas l'envie : si Alice reçoit $35\%$ ($> 33.3\%$), mais que Bob reçoit $50\%$ à ses yeux, Alice éprouvera une jalousie intense. L'absence d'envie (<strong>Envy-Freeness</strong>) est un critère exigeant de comparaison entre les parts.



### Hypothèses et liens entre les critères

On suppose que les parts mesurables couvrent tout le gâteau et que les évaluations sont normalisées par $V_i(X)=1$. Avec deux personnes ($n=2$), la proportionnalité exclut l'envie, car la valeur de la part de l'autre ne peut dépasser $1/2$. Réciproquement, l'absence d'envie implique la proportionnalité pour tout $n$ : si $V_i(X_i) \ge V_i(X_j)$ pour chaque $j$, alors $nV_i(X_i) \ge \sum_j V_i(X_j)=1$, donc $V_i(X_i) \ge 1/n$. La réciproque est généralement fausse à partir de trois personnes.

L'équité numérique (Equitability) compare les utilités subjectives chiffrées de personnes différentes et suppose donc que leurs échelles soient comparables. L'efficacité de Pareto signifie qu'aucune réallocation réalisable ne peut avantager une personne sans désavantager quelqu'un d'autre ; cela ne signifie pas simplement qu'aucune ressource ne reste inutilisée.

---
## 3. Partage à deux : « je coupe, tu choisis »

Ici, nous utilisons l’intervalle unidimensionnel classique $[0,1]$, un cas particulier du modèle de mesure plus général de la section 1.

La première personne coupe le gâteau en deux parts qu’elle juge de valeur égale. La seconde choisit celle qu’elle préfère; la première reçoit l’autre.

### 3.1 Pourquoi cette règle évite l’envie

La personne qui coupe juge les deux parts équivalentes et n’en préfère donc aucune. Celle qui choisit prend la part qu’elle estime la meilleure. Selon leurs propres évaluations, aucune ne préfère la part de l’autre à la sienne. La personne qui choisit reçoit au moins la moitié selon sa propre évaluation et, si les préférences diffèrent, peut attribuer à sa part une valeur supérieure à la moitié. Ces pourcentages reposent sur des échelles subjectives distinctes et ne s’additionnent pas en un surplus social commun.

---

## 4. Le protocole Selfridge-Conway pour 3 personnes

Découvert vers 1960 par Selfridge et Conway, ce protocole élégant requiert au plus 5 coupes :

1. <strong>Étape 1 (Tranchage et rognage)</strong> :
   - $P_1$ découpe le gâteau en 3 parts égales à ses yeux ($A, B, C$).
   - Si $P_2$ juge qu’une part est strictement la plus grande, il en retire une lamelle $T$ pour que le reste soit à égalité avec la deuxième plus grande part ($A'$). En cas d’égalité au premier rang, il ne rogne rien et la seconde étape est omise.
   - Ordre de choix : $P_3$ choisit en premier, puis $P_2$ (qui doit prendre $A'$ si $P_3$ ne l'a pas prise), puis $P_1$.
   - $P_1$ reçoit une part intacte valant $1/3$ et n'envie donc aucun autre joueur à cette étape.
2. <strong>Étape 2 (Partage des rognures $T$)</strong> :
   - Le joueur ayant reçu $A'$ est noté $T_{\text{in}}$, l'autre joueur parmi $\{P_2, P_3\}$ est noté $T_{\text{out}}$.
   - $T_{\text{out}}$ divise $T$ en 3 parts égales.
   - Choix dans l'ordre : $T_{\text{in}} \to P_1 \to T_{\text{out}}$.
   - <strong>Génie du mécanisme</strong> : même si $T_{\text{in}}$ recevait la totalité de $T$, la part $A' \cup T$ vaudrait exactement $1/3$ pour $P_1$. Donc $P_1$ n'envie jamais $T_{\text{in}}$ !

$$
V_1(A' \cup T) = V_1(A) = \frac{1}{3}
$$

### Vérification finale : des garanties par étape à l’attribution complète
À la première étape, ni $T_{\text{in}}$ ni $T_{\text{out}}$ n’envie la part principale d’un autre joueur. À la seconde, $T_{\text{in}}$ choisit le rognage qu’il préfère et $T_{\text{out}}$ reçoit l’une des trois parts égales selon sa propre évaluation ; aucun des deux n’envie donc le rognage d’autrui. Ils n’envient ainsi aucun lot complet. $P_1$ n’envie pas non plus $T_{\text{out}}$ : sa part principale vaut au moins autant que celle de $T_{\text{out}}$ à ses yeux, et il choisit un rognage avant lui. Pour $T_{\text{in}}$, l’équation ci-dessus borne à $1/3$, selon l’évaluation de $P_1$, la valeur de $A'$ avec le rognage reçu, tandis que $P_1$ possède déjà une part principale intacte valant $1/3$. $P_1$ n’envie donc pas non plus $T_{\text{in}}$ ; l’absence d’envie est établie pour les lots finaux.



Pour une présentation étape par étape, voir la [description de la Florida International University](https://faculty.fiu.edu/~rosentha/MGF1107/SelfCon.htm).

---

## 5. Généralisation à tout nombre de personnes : de l’avancée de 2016 aux bornes de requêtes de 2026

Au-delà de trois participants, la complexité des requêtes devient une question centrale : peut-on borner à l’avance, par une fonction de $n$ seulement, le nombre de requêtes Robertson-Webb nécessaires pour obtenir un partage sans envie ?

### 5.1 Le modèle de requêtes de Robertson-Webb

Dans le modèle de requêtes de Robertson-Webb ci-dessous, le gâteau classique est l’intervalle unidimensionnel $[0,1]$, un cas particulier du modèle de mesure de la section 1.

Dans le modèle de Robertson-Webb, l’algorithme peut poser deux types de questions aux participants :

1. La requête d’évaluation $\text{Eval}_i(x,y)$ demande à la personne $i$ la valeur qu’elle attribue à l’intervalle $[x,y]$.
2. La requête de coupe $\text{Cut}_i(x,\alpha)$ demande un point $y$ tel que la personne $i$ attribue la valeur $\alpha$ à l’intervalle $[x,y]$.

Le nombre de requêtes sert à mesurer le coût d’un protocole.

### 5.2 La procédure de Brams et Taylor

En 1995, Steven Brams et Alan Taylor ont présenté la première procédure garantissant un partage sans envie en un nombre fini d’étapes pour un nombre quelconque de participants. Toutefois, le nombre d’étapes n’est pas borné à l’avance par une fonction de $n$ seulement : il peut dépendre des évaluations précises des participants.

### 5.3 Le résultat d’Aziz et Mackenzie (2016) et les améliorations ultérieures

En 2016, Haris Aziz et Simon Mackenzie ont répondu à la question de savoir s’il existait une borne préalable sur le nombre de requêtes, dépendant uniquement de $n$. Ils ont démontré qu’un protocole borné existe pour tout nombre de participants. La borne qu’ils ont établie est immense :

$$
O\left(n^{n^{n^{n^{n^{n}}}}}\right)
$$

Cette borne n’est pas exploitable en pratique pour partager un gâteau. L’avancée théorique est d’avoir prouvé pour la première fois que le nombre de requêtes est borné par une fonction finie de $n$ ([article original](https://arxiv.org/abs/1604.03655)).


La version publiée le 1er décembre 2026 (v13) donne aussi des garanties partielles sans exécuter toute la procédure : en au plus $n^3(n^2)^n$ requêtes, elle trouve une allocation partielle proportionnelle et sans envie où chaque personne reçoit au moins $1/n$ de la valeur totale du gâteau. Avec la même borne de requêtes, elle trouve une allocation partielle sans envie composée de parts connexes, donnant à chaque personne au moins $1/(3n)$ de la valeur totale.


### 5.4 État en 2026 : une prépublication annonce $\Theta(n^3)$ requêtes déterministes

La borne en tour de 2016 a ensuite été améliorée à $n^{8n^2(1+o(1))}$ par Sokolov (2023), à $n^{O(1)}2^n$ par Ye et Bai (2026), puis à $O(n^6\log n)$ par Aziz (novembre 2026) ([Sokolov](https://arxiv.org/abs/2306.03854), [Ye–Bai](https://arxiv.org/abs/2609.05191v2), [Aziz](https://arxiv.org/abs/2611.30002v1)). Une prépublication collaborative mise en ligne en décembre 2026 annonce une borne supérieure $O(n^3)$ et une borne inférieure correspondante $\Omega(n^3)$ pour les requêtes déterministes de Robertson-Webb permettant une attribution complète et exactement sans envie, soit une complexité de requêtes déterministe $\Theta(n^3)$ ([prépublication](https://hexagonmath.org/pdf/2612.00180v2)).

Ce travail très récent est une prépublication, et non un article évalué par les pairs. Ses contributeurs indiquent que GPT-6.2 Astra a développé la majeure partie des preuves et que la vérification formelle complète de la borne supérieure est encore en cours. Ces bornes portent sur le nombre de requêtes, pas sur le temps d’exécution réel.


---

## 6. Lemme de Sperner et partage des loyers

En 1999, Francis Su a démontré le théorème de « Rental Harmony » à l’aide du <strong>lemme de Sperner</strong>. Un partage des chambres et des loyers sans envie existe sous des hypothèses modérées : chaque personne trouve une chambre acceptable pour toute répartition du loyer, chaque personne préfère une chambre gratuite (dont le loyer est nul) à toute chambre payante, et ses ensembles de préférences sont fermés. Le résultat ne garantit pas l’existence pour des préférences sans restriction ([article de Su](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf)).

Avec $n$ chambres et un loyer total $R$, l’ensemble des répartitions possibles forme le simplexe

$$
\Delta=\{(p_1,\ldots,p_n): p_i\ge0,\ p_1+\cdots+p_n=R\}.
$$

Dans une subdivision barycentrique suffisamment fine, on attribue un occupant comme propriétaire à chaque sommet, de sorte que chaque petit simplexe porte les étiquettes de tous les occupants. À chaque sommet, on demande à son propriétaire quelle chambre il choisit à ces prix et l’on étiquette le sommet par cette chambre. La condition sur les chambres gratuites contraint les étiquettes sur le bord.

Il ne s’agit pas du marquage ordinaire de Sperner utilisé dans l’exemple du partage de gâteau. Su applique un argument de Sperner dual, également appelé lemme de Scarf, qui donne un petit simplexe portant toutes les étiquettes de chambre. En affinant le maillage, la compacité fournit une sous-suite convergente; la fermeture des ensembles de préférences garantit qu’au vecteur de loyers limite, les occupants peuvent choisir des chambres distinctes.

Francis Su et Elisha Peterson ont développé Fair Division Calculator, un applet Java consacrée au partage sans envie de biens, de tâches ou de loyers. La page de projets de Su précise que L’applet d’origine ne fonctionne plus dans les navigateurs actuels; la page renvoie vers une version interactive ultérieure du New York Times et un article associé ([page de projets de Su](https://math.hmc.edu/su/projects/)).

---

## 7. Le partage des tâches indésirables

Tout ce qui se partage n’est pas désirable. Il faut aussi répartir des tâches pénibles, comme nettoyer un logement en désordre, assumer la charge liée à une décharge ou partager les dettes d’une entreprise commune. L’étude de la répartition équitable de ces contraintes s’appelle le « partage des corvées » (Chore Division). On peut la modéliser par un coût $C_i(A)\ge0$ ou par une utilité non positive $V_i(A)=-C_i(A)\le0$.

Si l’ensemble des corvées est réparti selon $X=\bigsqcup_{i=1}^n X_i$, la proportionnalité s’écrit $C_i(X_i)\le C_i(X)/n$ et l’absence d’envie $C_i(X_i)\le C_i(X_j)$ pour tous $i,j$.

### 7.1 « Je coupe, tu choisis » pour les corvées

Ces garanties supposent que le coût de chaque personne est additif pour des groupes de tâches disjoints et que la personne qui coupe peut former deux groupes représentant exactement la moitié de son coût total selon sa propre évaluation.

La première personne répartit les tâches en deux groupes qui lui semblent de coût égal. La seconde choisit le groupe le moins pénible et la première prend l’autre. La personne qui coupe supporte exactement la moitié du coût qu’elle estime; celle qui choisit en assume au plus la moitié selon sa propre évaluation. Si leurs préférences diffèrent, la seconde peut juger sa part bien inférieure à la moitié de la charge totale.

---


[article IJCAI sur le partage équitable des corvées](https://ijcai.org/proceedings/2018/9)

## 8. Biens indivisibles et questions actuelles

Les voitures, les maisons ou les œuvres d’art ne peuvent pas toujours être divisées en parts de même valeur. L’absence stricte d’envie est donc parfois impossible avec des biens indivisibles : s’il n’y a qu’une seule bague précieuse, la personne qui ne l’obtient pas peut envier le lot de l’autre.

### 8.1 EF1 et EFX

EF1 signifie que, pour toute paire de personnes $i,j$, on peut retirer au plus un objet du lot de $j$ afin que $i$ juge son propre lot au moins aussi avantageux que le reste. Pour EFX, cette condition doit être satisfaite après le retrait, considéré séparément, de chaque objet que $i$ valorise positivement. La définition standard d’EFX ne teste pas les objets de valeur nulle pour $i$; les inclure correspond à la variante plus forte EFX₀. Pour des évaluations additives non négatives, l’existence d’une allocation complète EFX reste une question ouverte dans le cas général à partir de quatre personnes. Elle est démontrée pour trois personnes ayant des évaluations additives ([Chaudhury et al.](https://arxiv.org/abs/2002.05119)).

Pour des évaluations additives, des algorithmes en temps pseudo-polynomial trouvent des allocations EF1 et Pareto-optimales; lorsque les valeurs sont bornées, des algorithmes polynomiaux existent aussi ([Barman et al.](https://arxiv.org/abs/1707.04731)).

Un préprint de 2026 établit l'existence d'une allocation complète EFX₀ (la variante forte, qui inclut aussi les biens de valeur nulle) pour quatre personnes ayant des évaluations additives non négatives et au plus neuf biens. Il s'agit d'un cas limité, qui ne résout pas le problème général ([article](https://arxiv.org/abs/2608.08590)).

Un préprint de novembre 2026 démontre que, pour des évaluations additives non négatives, une allocation complète α-EFX existe pour tout nombre fini d’agents et de biens, avec α≈0,647799, et fournit un algorithme en temps fortement polynomial. La définition α-EFX de l’article vérifie aussi le retrait des biens auxquels l’agent qui compare attribue une valeur nulle. Il s’agit d’une garantie approchée, qui ne prouve pas l’existence d’une allocation EFX exacte. L’article indique que le théorème d’existence a été vérifié formellement avec Lean 4.24 et que GPT-6.2 Astra a servi à élaborer la preuve ([prépublication](https://arxiv.org/abs/2611.41829)).

### 8.2 Bien-être de Nash maximal

Avec des évaluations additives non négatives, le bien-être de Nash maximal choisit une allocation qui maximise le produit des utilités :

$$
\arg\max_{(X_1,\ldots,X_n)} \prod_{i=1}^n V_i(X_i)
$$

Si aucune allocation ne peut donner une utilité positive à chaque personne, la définition usuelle du MNW maximise d’abord le nombre de personnes recevant une utilité positive, puis le produit de leurs utilités. La seule formule de maximisation du produit n’exprime pas cette règle pour le cas limite.

Caragiannis et ses coauteurs (2016) ont montré que toute allocation maximisant ce produit est EF1 et Pareto-optimale ([article original](https://eprints.gla.ac.uk/123283/)). Toutefois, la maximisation exacte avec des biens indivisibles est NP-difficile; des algorithmes d’approximation sont également étudiés ([étude de complexité](https://epubs.siam.org/doi/10.1137/15M1053682)).

---

## 9. Conclusion : ce que garantissent les théorèmes du partage équitable

Les théorèmes de partage équitable garantissent, sous des modèles d’évaluation et des hypothèses explicites, des allocations satisfaisant des critères définis, comme la proportionnalité ou l’absence d’envie. Ce ne sont pas des « algorithmes de paix » universels capables d’éliminer tout désaccord.

Lorsque les préférences diffèrent, une procédure explicite le modèle d’évaluation et l’objectif d’équité. La méthode disponible et ses garanties dépendent notamment du caractère divisible des biens, de l’additivité des évaluations et du nombre de participants.

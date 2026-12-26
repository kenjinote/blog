---
title: "Helmut Hasse : un théoricien des nombres qui reliait le local au global"
description: "Présentation de la vie et des contributions mathématiques de Helmut Hasse, notamment le principe de Hasse, les formes quadratiques et les courbes elliptiques."
slug: "hasse"
date: "2026-09-20T20:10:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Helmut Hasse"
  - "Théorie des nombres"
  - "Principe de Hasse"
  - "Courbes elliptiques"
  - "Histoire des mathématiques"
---

## 1. Introduction : Relier le local et le global

Dans le monde des mathématiques, en particulier dans la théorie des nombres, de nombreux lecteurs ont peut-être entendu parler du "principe local-global". Le mathématicien allemand **[Helmut Hasse](https://kenji.blog/fr/p/hasse/)** (1898–1979) a joué un rôle majeur dans l’établissement du principe local-global et dans le développement de la théorie algébrique des nombres au XXe siècle. Il a élevé la théorie des nombres p-adiques, initiée par son mentor [Kurt Hensel](https://kenji.blog/fr/p/hensel/), au rang d'outil puissant, construisant des cadres cruciaux dans les mathématiques modernes.

Cet article retrace la vie de Hasse et présente ses principaux travaux mathématiques. Le **principe de Hasse** reste un concept important en mathématiques modernes.

## 2. Contexte et jeunesse : de Kassel à la Marine

[Helmut Hasse](https://kenji.blog/fr/p/hasse/) est né le 25 août 1898 dans la ville de Kassel, dans l'Empire allemand. Son père était juge, et il a grandi dans un environnement strict et intellectuel. Bien que Hasse ait montré un talent extraordinaire pour les mathématiques dès son plus jeune âge, sa jeunesse a été profondément affectée par le déclenchement de la Première Guerre mondiale.

En 1915, alors qu'il n'était qu'un adolescent, Hasse s'est engagé dans la Marine impériale allemande et a servi à bord d'un navire de guerre. Malgré les difficultés de la vie militaire en temps de guerre, sa passion pour les mathématiques ne s'est jamais éteinte. On dit que lors de chaque permission, il lisait avidement des manuels de mathématiques et travaillait de manière indépendante sur des calculs, conservant une soif inépuisable d'apprentissage.

## 3. Göttingen et Marbourg : Rencontre avec [Kurt Hensel](https://kenji.blog/fr/p/hensel/)

Après la fin de la guerre en 1918, Hasse s'est officiellement inscrit à l'Université de Göttingen. À l'époque, Göttingen était l'un des principaux centres mathématiques du monde, où travaillaient des figures telles que [David Hilbert](https://kenji.blog/fr/p/hilbert/), Edmund Landau et [Emmy Noether](https://kenji.blog/fr/p/noether/). Hasse y a découvert les mathématiques de pointe et a continué à développer ses capacités.

Plus tard, Hasse est parti étudier à l'Université de Marbourg, où il a fait une rencontre fatidique avec **[Kurt Hensel](https://kenji.blog/fr/p/hensel/)**, qui allait devenir son mentor pour la vie. [Hensel](https://kenji.blog/fr/p/hensel/) était le découvreur d'un système de nombres entièrement nouveau : les nombres p-adiques. Alors que de nombreux mathématiciens de l'époque considéraient les nombres p-adiques comme de simples curiosités mathématiques, Hasse a immédiatement reconnu l'immense potentiel de ce nouveau concept et l'a raffiné en une arme puissante pour ses propres recherches.

## 4. Que sont les nombres p-adiques : Un nouveau système de nombres

Pour comprendre les travaux de Hasse, il faut connaître le concept des nombres p-adiques. Les nombres réels que nous utilisons quotidiennement sont obtenus en complétant les nombres rationnels (fractions) sur la base du concept de "taille (valeur absolue)" — un processus de prise de limites pour combler les lacunes.

Cependant, [Hensel](https://kenji.blog/fr/p/hensel/) a introduit un concept de "distance" complètement différent. En fixant un nombre premier $p$, deux nombres rationnels sont définis comme "proches" si leur différence peut être divisée par $p$ de nombreuses fois. Compléter les nombres rationnels sur la base de cette étrange distance donne le corps des nombres p-adiques $\mathbb{Q}_p$. Dans le monde des nombres p-adiques, des séries infinies qui divergeraient dans le monde réel peuvent converger, ce qui permet de traiter les problèmes de congruence à l'aide de méthodes analytiques.

## 5. Établissement du principe de Hasse (principe local-global)
Le principe local-global ne vaut pas pour toute équation. Un exemple central est le théorème de Hasse-Minkowski pour les formes quadratiques sur les rationnels. Il affirme qu’une forme quadratique $Q$ possède un zéro rationnel non trivial si et seulement si elle possède un zéro non trivial sur le corps réel $\mathbb{R}$ et sur chaque corps $p$-adique $\mathbb{Q}_p$. Pour une forme quadratique fixée, des critères arithmétiques propres aux corps locaux permettent en pratique de ramener les vérifications à un nombre fini de places.

## 6. Le théorème de Hasse-Minkowski : Application aux formes quadratiques

L'exemple le plus beau de ce principe local-global en action est le **théorème de Hasse-Minkowski** pour les formes quadratiques.

Supposons que nous voulions déterminer si une équation $Q(x_1, x_2, \dots, x_n) = 0$, définie par une forme quadratique $Q$ à coefficients rationnels, a une solution rationnelle non triviale (une solution où les variables ne sont pas toutes nulles). Dans ce cas, le théorème suivant s'applique :

$$
\text{L'équation } Q(x) = 0 \text{ a une solution non triviale sur } \mathbb{Q} \iff \text{Elle a des solutions sur } \mathbb{Q}_p \text{ pour tout premier } p \text{ et sur } \mathbb{R}
$$

Grâce à ce théorème, le problème de la détermination de l'existence de solutions rationnelles pour les formes quadratiques a été complètement résolu. Ce succès écrasant a fait résonner le nom de Hasse dans tout le monde mathématique dès son plus jeune âge.

## 7. Diagramme de Hasse : Visualiser les structures d'ordre et l'algèbre

Le nom de Hasse se retrouve également dans le **diagramme de Hasse**, fréquemment utilisé en algèbre abstraite et en mathématiques discrètes. C'est un graphe permettant de représenter visuellement des ensembles partiellement ordonnés. Bien que Hasse lui-même ne soit pas l'inventeur original de ce diagramme, son nom y a été attaché car il l'a utilisé de manière très efficace pour comprendre les structures algébriques.

Voici ci-dessous un exemple de diagramme de Hasse introduisant l'ordre de "divisibilité" dans l'ensemble des diviseurs de 30.

```mermaid
graph BT
    A["1"] --> B["2"]
    A --> C["3"]
    A --> D["5"]
    B --> E["6"]
    B --> F["10"]
    C --> E
    C --> G["15"]
    D --> F
    D --> G
    E --> H["30"]
    F --> H
    G --> H
```

De cette façon, Hasse était exceptionnellement doué pour saisir intuitivement et visuellement les concepts abstraits.

## 8. Théorème de Hasse-Weil : Points rationnels sur les courbes elliptiques

Une autre contribution extrêmement importante de Hasse est le **théorème de Hasse sur les courbes elliptiques** sur les corps finis. Ce fut un résultat marquant, considéré comme le premier pas vers un "analogue de l'hypothèse de [Riemann](https://kenji.blog/fr/p/riemann/)" pour les variétés algébriques sur les corps finis.

Soit $N$ le nombre de points rationnels sur une courbe elliptique $E$ définie sur un corps fini $\mathbb{F}_q$ (un corps avec $q$ éléments). Hasse a prouvé que le nombre de points rationnels $N$ est proche de $q + 1$ (le nombre de points sur la droite projective), et l'erreur est limitée comme suit :

$$
|N - (q + 1)| \le 2\sqrt{q}
$$

Plus généralement, la borne de Hasse-Weil pour une courbe $C$ lisse, projective et géométriquement connexe de genre $g$ sur $\mathbb{F}_q$ est $\left|\#C(\mathbb{F}_q)-(q+1)\right|\leq 2g\sqrt{q}$. Par ailleurs, Weil a formulé des conjectures sur les fonctions zêta des variétés sur les corps finis ; en 1974, Deligne a démontré la partie correspondant à l’hypothèse de Riemann.

## 9. Contribution à la théorie des corps de classes : théorie locale des corps de classes et loi de réciprocité d'Artin

Lorsqu'on discute des réalisations de Hasse, sa contribution importante à la **théorie des corps de classes** est essentielle. Cette théorie décrit les extensions abéliennes (extensions dont le groupe de [Galois](https://kenji.blog/fr/p/galois/) est abélien) d'un corps de nombres (une extension finie de $\mathbb{Q}$) à partir des propriétés arithmétiques du corps de base.

Dans la démonstration de la "loi de réciprocité" proposée par Emil Artin, Hasse a joué un rôle d'une importance vitale. Utilisant des méthodes analytiques et la théorie des nombres p-adiques, Hasse a offert des conseils cruciaux à Artin, contribuant grandement à l'achèvement de la preuve. Hasse a également joué un rôle central dans la construction de la théorie locale des corps de classes, reconstruisant la théorie globale des corps de classes du point de vue des corps locaux.

## 10. Interaction avec [Emmy Noether](https://kenji.blog/fr/p/noether/) et ses contemporains

Une figure particulièrement notable dans les interactions académiques de Hasse est **[Emmy Noether](https://kenji.blog/fr/p/noether/)**, souvent appelée la mère de l'algèbre abstraite. Hasse a été profondément influencé par l'approche abstraite et structurelle de Noether et a activement intégré son cadre d'algèbre non commutative à ses recherches en théorie des nombres.

À la suite de cette collaboration, le **théorème d'Albert-Brauer-Hasse-Noether**, prouvé par Hasse, Noether, Richard Brauer et A. A. Albert, se dresse comme une réalisation monumentale dans la théorie des algèbres. C'est également un bel exemple du principe local-global.

## 11. "Théorie des nombres", un ouvrage de référence, et l’enseignement

Hasse n'était pas seulement un chercheur exceptionnel, mais aussi un enseignant dévoué et compétent. Son manuel **"Théorie des nombres"** (Zahlentheorie) a longtemps été un ouvrage de référence pour les étudiants en théorie algébrique des nombres. Dans ce livre, il a soigneusement expliqué des concepts abstraits et difficiles en utilisant des exemples concrets et intuitifs. Son intérêt pour les méthodes de calcul explicites a profondément influencé nombre de ses étudiants.

## 12. Époques turbulentes : Seconde Guerre mondiale et reconstruction d'après-guerre
Les relations de Hasse avec le régime nazi ne se résument pas au fait qu’il aurait été contraint à des compromis politiques. Il avait de fortes convictions nationalistes allemandes et approuvait certaines politiques d’Hitler, tout en conservant des liens universitaires avec des mathématiciens juifs, dont son maître Kurt Hensel, et en s’opposant à certaines tentatives nazies de soumettre les mathématiques à une doctrine politique. Pendant la guerre, il travailla sur des problèmes militaires au sein d’une unité de recherche de la marine ([MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Hasse/), [Deutsche Biographie](https://www.deutsche-biographie.de/dbo063122.html)).

En septembre 1945, les autorités d’occupation britanniques le révoquèrent de son poste à Göttingen et lui retirèrent le droit d’enseigner. Il obtint ensuite un poste de recherche à Berlin, reprit l’enseignement dans cette ville en 1948, devint professeur à l’Université Humboldt en 1949, puis rejoignit l’Université de Hambourg en 1950.

## 13. Édition du Journal de Crelle et dernières années

Hasse a également consacré beaucoup d'énergie à la direction éditoriale de la revue mathématique **"Journal de Crelle"** (Journal für die reine und angewandte Mathematik), où il a occupé le poste de rédacteur en chef. Il a continuellement offert une plateforme pour présenter des talents au monde en publiant activement des articles prometteurs de jeunes mathématiciens. Même dans le chaos de l'après-guerre, ses efforts pour la reconstruction de la communauté mathématique allemande et la reprise des échanges internationaux ont été incommensurables.

## 14. Conclusion : Héritage pour les mathématiques modernes

[Helmut Hasse](https://kenji.blog/fr/p/hasse/) est décédé en 1979. Le fait qu'il ait toujours magistralement intégré les concepts opposés de "concret et abstrait" et de "local et global" est prouvé par les nombreux théorèmes qu'il a laissés derrière lui.

Ses travaux sur les nombres p-adiques et les principes local-global restent importants pour la géométrie arithmétique moderne, un domaine qui entretient des liens avec la cryptographie. La figure d'un savant qui a continué à poursuivre la vérité tout en survivant à une époque turbulente, et les belles théories mathématiques qu'il a tissées, resteront sûrement un fil conducteur pour ceux qui aspirent à étudier les mathématiques pendant longtemps encore.

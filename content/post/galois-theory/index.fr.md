---
title: "Théorie de Galois - Pourquoi les équations de degré 5 et plus n'ont pas de formule de résolution et la naissance de la théorie des groupes"
description: "Qu'est-ce que la théorie de Galois ? Pourquoi n'y a-t-il pas de formule de résolution pour les équations de degré 5 ou plus ? Une explication simple des fondements de la théorie des groupes laissée par Évariste Galois et de la beauté de la symétrie en mathématiques."
slug: "galois-theory"
date: "2026-09-14T13:04:13+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "algebra"]
tags:
  - "Théorie de Galois"
  - "Théorie des groupes"
  - "Symétrie"
  - "Histoire"
---

# 1. Introduction : Qu'est-ce que la théorie de [Galois](https://kenji.blog/fr/p/galois/) ?

L'une des théories les plus dramatiques et profondes de l'histoire des mathématiques est la **théorie de [Galois](https://kenji.blog/fr/p/galois/)** ([Galois Theory](https://kenji.blog/fr/p/galois-theory/)).
Cette théorie a été construite au début du 19ème siècle par le jeune mathématicien français [Évariste Galois](https://kenji.blog/fr/p/galois/).
La théorie de [Galois](https://kenji.blog/fr/p/galois/) a brillamment résolu un problème ancien : « Pourquoi n'y a-t-il pas de formule de résolution générale pour les équations de degré 5 ou plus ? » en utilisant un concept totalement nouveau appelé **groupe** (Group).

Dans cet article, nous expliquerons en profondeur et de manière compréhensible les idées de base de la théorie de [Galois](https://kenji.blog/fr/p/galois/), son contexte historique et son influence sur les mathématiques modernes. Ouvrons la porte de l'algèbre et découvrons la beauté de la symétrie.

## 1.1 Qu'est-ce qu'une formule de résolution d'équation ?

Pour les équations du second degré $ax^2 + bx + c = 0$ que nous apprenons au collège, il existe la formule de résolution suivante :

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

On suppose ici que $a \ne 0$. Cette formule exprime les solutions d'une équation du second degré à l'aide d'un nombre fini d'opérations arithmétiques et d'extractions de racines appliquées aux coefficients $a, b, c$.
Pour les équations du troisième et quatrième degré, bien que plus complexes, des formules de résolution similaires utilisant les opérations arithmétiques et les racines existent, comme l'ont découvert les mathématiciens italiens du 16ème siècle (Cardan, Tartaglia, Ferrari, etc.). Celles-ci représentaient des avancées majeures dans l'histoire des mathématiques.

L'équation générale du cinquième degré s'écrit $ax^5 + bx^4 + cx^3 + dx^2 + ex + f = 0$. L'énoncé concerne l'absence d'une formule par radicaux pour l'équation générale du cinquième degré à coefficients arbitraires ; certaines équations particulières de degré cinq sont néanmoins résolubles par radicaux. [Lagrange](https://kenji.blog/fr/p/lagrange/) a étudié les permutations des racines, et Ruffini a publié une première tentative de démonstration de l'impossibilité d'une solution générale, sans que sa preuve soit alors largement reconnue comme concluante. En 1824, [Abel](https://kenji.blog/fr/p/abel/) a démontré qu'il n'existe pas de formule par radicaux pour l'équation générale du cinquième degré. Ce résultat est connu sous le nom de théorème d'[Abel](https://kenji.blog/fr/p/abel/)-Ruffini. Il ne donnait pas encore de critère permettant de décider si une équation particulière est résoluble par radicaux. ([Ruffini](https://mathshistory.st-andrews.ac.uk/Biographies/Ruffini/); [[Abel](https://kenji.blog/fr/p/abel/)](https://mathshistory.st-andrews.ac.uk/Biographies/[Abel](https://kenji.blog/fr/p/abel/)/))

# 2. La symétrie et la naissance de la théorie des groupes

La plus grande réussite de [Galois](https://kenji.blog/fr/p/galois/) est de ne pas avoir considéré les solutions d'une équation comme de simples « nombres », mais de s'être concentré sur la **symétrie** (Symmetry) entre les solutions. Il a décrit la structure inhérente de l'équation à l'aide d'un nouveau concept appelé « groupe ».

## 2.1 Permutation des racines et groupe de [Galois](https://kenji.blog/fr/p/galois/)

Considérons l'opération d'échange (permutation) des solutions d'une équation.
Si, même en échangeant les solutions, les relations mathématiques entre elles (relations en tant que polynômes à coefficients rationnels) sont préservées, on dit que cette permutation « préserve la symétrie de l'équation ».
[Galois](https://kenji.blog/fr/p/galois/) a découvert que l'ensemble de ces permutations préservant la symétrie possède une structure mathématique appelée **groupe**. Ce groupe est appelé le **groupe de Galois** ([Galois](https://kenji.blog/fr/p/galois/) Group) de l'équation.

```mermaid
graph TD
    A["Équation"] -->|"Trouver les solutions"| B["Ensemble des solutions"]
    B -->|"Opération de permutation"| C["Ensemble des symétries"]
    C -->|"Structuration"| D["Groupe de Galois"]
    D -->|"Analyse des propriétés"| E["Déterminer la présence d'une formule"]
```

## 2.2 Bases de la théorie des groupes et groupes résolubles

Introduisons ici les concepts fondamentaux de la théorie des groupes.
Un groupe $G$ est un ensemble muni d'une opération binaire interne (par exemple la multiplication ou la composition) qui satisfait aux trois conditions suivantes :

1. **Associativité** : Pour tout $a, b, c \in G$, on a $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
2. **Existence de l'élément neutre** : Il existe un élément $e \in G$ tel que pour tout $a \in G$, on a $a \cdot e = e \cdot a = a$.
3. **Existence de l'élément inverse** : Pour tout $a \in G$, il existe $a^{-1} \in G$ tel que $a \cdot a^{-1} = a^{-1} \cdot a = e$.

Pour les polynômes sur un corps de caractéristique zéro, la résolubilité par radicaux équivaut à la résolubilité du groupe de Galois du corps de décomposition. Un groupe $G$ est résoluble s'il existe une suite sous-normale $\{e\}=G_0 \triangleleft G_1 \triangleleft \cdots \triangleleft G_m=G$, où chaque $G_i$ est normal dans $G_{i+1}$ et chaque quotient $G_{i+1}/G_i$ est abélien. Ces quotients ne sont pas nécessairement cycliques.

# 3. Pourquoi les équations de degré 5 ne peuvent-elles pas être résolues ?

En utilisant la théorie de [Galois](https://kenji.blog/fr/p/galois/), la raison pour laquelle les équations de degré 5 ou plus n'ont pas de formule de résolution devient étonnamment claire.

## 3.1 Extension de corps et correspondance de [Galois](https://kenji.blog/fr/p/galois/)

Pour étudier les racines d'un polynôme, on peut étendre un corps de base tel que celui des nombres rationnels $\mathbb{Q}$. Le plus petit corps contenant toutes les racines est appelé corps de décomposition. Pour une extension galoisienne finie $L/K$, il existe une correspondance inversant les inclusions (**correspondance de Galois**) entre les corps intermédiaires $K \subseteq M \subseteq L$ et les sous-groupes de $\mathrm{Gal}(L/K)$. Le corps $M$ correspond au sous-groupe $\mathrm{Gal}(L/M)$. Ce théorème exige que l'extension soit finie et galoisienne.

```mermaid
graph LR
    subgraph "Extension de corps"
        E["Corps d'extension E"]
        M["Corps intermédiaire M"]
        K["Corps de base K"]
        E --- M
        M --- K
    end
    subgraph "Groupe de Galois"
        I["Groupe trivial {e}"]
        H["Sous-groupe H"]
        G["Groupe de Galois G"]
        I --- H
        H --- G
    end
    E -.->|"Correspondance"| I
    M -.->|"Correspondance"| H
    K -.->|"Correspondance"| G
```

## 3.2 Non-résolubilité du groupe alterné de degré 5

Le polynôme général de degré $n$ à coefficients indépendants a pour groupe de Galois le groupe symétrique $S_n$, constitué de toutes les permutations de ses racines. Un polynôme particulier peut toutefois avoir un sous-groupe strict de $S_n$ pour groupe de Galois.
Pour $n=2, 3, 4$, on sait que le groupe symétrique $S_n$ est un groupe résoluble. Cela correspond à l'existence de formules de résolution pour les équations des 2ème, 3ème et 4ème degrés.

Cependant, lorsque $n \ge 5$, la structure du groupe symétrique $S_n$ change considérablement. Le **groupe alterné** $A_5$ (le groupe composé uniquement de permutations paires) inclus dans $S_5$ est un « groupe simple » qui n'a que des sous-groupes normaux triviaux, et il est non abélien (non commutatif).
Un tel groupe simple non commutatif n'est pas un groupe résoluble.
Par conséquent, le groupe de [Galois](https://kenji.blog/fr/p/galois/) $S_5$ d'une équation générale du cinquième degré n'est pas un groupe résoluble, ce qui prouve qu'« aucune formule de résolution par radicaux n'existe ».

$$
\text{Le groupe de [Galois](https://kenji.blog/fr/p/galois/) } S_5 \text{ d'une équation générale du 5ème degré n'est pas résoluble}
$$

Cela ne signifie pas simplement qu'« une formule n'a pas encore été trouvée », mais cela indique le fait déterminant qu'« une telle formule ne peut mathématiquement pas exister ».

# 4. La vie d'[Évariste Galois](https://kenji.blog/fr/p/galois/)

La beauté de la théorie de [Galois](https://kenji.blog/fr/p/galois/) brille de mille feux dans l'histoire des mathématiques, mais la vie dramatique de [Galois](https://kenji.blog/fr/p/galois/) lui-même continue également de fasciner de nombreuses personnes.

Galois est né près de Paris en 1811. Il a développé ses travaux sur les équations et soumis des mémoires à l'Académie des sciences en 1829. [Cauchy](https://kenji.blog/fr/p/cauchy/) lui a conseillé de remanier son travail et de le soumettre de nouveau. Un mémoire remanié, présenté au concours de l'Académie en 1830, n'a pas été retrouvé parmi les papiers de Fourier après la mort de celui-ci, alors qu'il devait s'en occuper. Pour un autre mémoire soumis en 1831, Poisson a estimé que l'exposé n'était pas assez clair ni développé pour juger la rigueur de la preuve, et a encouragé Galois à publier une version plus complète. Galois a aussi échoué deux fois au concours d'entrée de l'École polytechnique, mais on ne peut pas attribuer simplement ces échecs à des conflits avec les examinateurs. La [biographie de MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) résume ces soumissions.

De plus, il s'est plongé dans l'activisme politique en tant que républicain fervent. Ses propos radicaux contre la monarchie ont conduit à son expulsion de l'école et même à des peines de prison. Bien qu'il fût un génie des mathématiques, sa passion était toujours dirigée vers la révolution politique et sociale.

Le 29 mai 1832, Galois a écrit à son ami Auguste Chevalier une lettre résumant des résultats mathématiques. Elle contient bien une phrase signifiant « je n'ai pas le temps », mais il ne s'agit pas d'une note en marge annonçant sa mort : elle apparaît dans un passage consacré à un autre domaine de recherche, où Galois explique qu'il manque de temps et que ses idées ne sont pas encore mûres. On peut consulter [le texte de la lettre](https://fr.wikisource.org/wiki/%C5%92uvres_math%C3%A9matiques/6). Les récits sur les circonstances du duel divergent et les documents conservés ne permettent pas d'en établir précisément le motif.

Galois a été blessé à l'abdomen lors du duel du 30 mai et est mort le lendemain, 31 mai, à l'âge de 20 ans. Après sa mort, Joseph [Liouville](https://kenji.blog/fr/p/liouville/) a étudié et édité ses écrits, qu'il a publiés dans une revue de mathématiques en 1846. Les travaux de Galois ont ainsi été connus d'un plus grand nombre de mathématiciens. La [biographie de MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) retrace aussi cette publication.

# 5. L'impact de la théorie de [Galois](https://kenji.blog/fr/p/galois/) sur les mathématiques modernes

Les graines abstraites semées par [Galois](https://kenji.blog/fr/p/galois/), comme les concepts de « groupe » et d'« extension de corps », ont considérablement transformé les mathématiques par la suite.
La théorie de [Galois](https://kenji.blog/fr/p/galois/) a fortement contribué au développement de l'**algèbre abstraite** moderne, grâce à des notions comme les groupes et les extensions de corps. Le style de recherche consistant à trouver des structures dans toutes sortes de collections d'objets – non seulement des nombres, mais aussi des polynômes, des matrices, des fonctions, etc. – et à les étudier, s'est imposé.

De plus, l'idée d'appréhender la symétrie en tant que groupe joue un rôle fondamental non seulement en mathématiques, mais aussi dans un large éventail de domaines tels que la physique, la chimie et l'informatique.
Par exemple, le modèle standard de la physique des particules est construit sur la théorie des groupes continus appelés groupes de Lie, et la cryptographie qui assure la sécurité des communications de l'information, ainsi que la théorie du codage qui corrige les erreurs de transmission de données (par exemple, les codes Reed-Solomon utilisés dans les CD, DVD, codes QR, etc.) utilisent des opérations dans des corps finis. Elles sont liées à la théorie des corps finis, mais ne sont pas toutes des applications directes de la théorie de Galois elle-même. Pour en savoir plus sur la cryptographie, voir [cet article sur son histoire](https://kenji.blog/fr/p/history-of-cryptography-enigma-to-rsa/).

# 6. Conclusion et perspectives

La théorie de [Galois](https://kenji.blog/fr/p/galois/) nous apprend que derrière les équations, qui à première vue ne semblent être qu'une série de formules complexes, se cache une belle structure géométrique qu'est la symétrie.
C'est le plus grand paradoxe, voire un miracle, de l'histoire des sciences : une théorie née pour démontrer le résultat « négatif » que les équations du 5ème degré ne peuvent pas être résolues est finalement devenue une lumière immense illuminant l'ensemble des mathématiques modernes, ouvrant un tout nouveau monde mathématique.

Le voyage explorant la beauté de la symétrie cachée dans les équations a commencé avec [Galois](https://kenji.blog/fr/p/galois/) et se poursuit aujourd'hui vers les mathématiques de pointe (comme le programme de Langlands). L'étincelle de génie que [Galois](https://kenji.blog/fr/p/galois/) a laissée au cours de sa courte vie continue de nous fournir une inspiration infinie, même près de 200 ans plus tard.

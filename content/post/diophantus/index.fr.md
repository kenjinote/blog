---
title: "Diophante : Le Père de l'Algèbre et son Grand Héritage"
description: "Une explication détaillée de la vie du mathématicien grec antique Diophante, de son chef-d'œuvre 'Arithmetica', des équations diophantiennes, et du mystère caché dans son épitaphe."
slug: "diophantus"
date: 2026-09-20T18:40:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Diophante"
  - "Algèbre"
  - "Mathématiques Grecques"
  - "Histoire des Mathématiques"
---

## 1. Introduction

Diophante, parfois appelé le père de l’algèbre, était un mathématicien de l’Antiquité actif à Alexandrie. Son *Arithmetica* a influencé les mathématiques ultérieures du monde islamique et de l’Europe de la Renaissance. La célèbre note marginale de Fermat dans cet ouvrage concernait une proposition connue plus tard sous le nom de dernier théorème de Fermat.

Cet article présente le contexte de Diophante, l’*Arithmetica* et les équations nommées d’après lui. Il examine aussi un poème mathématique postérieur, souvent appelé son « épitaphe ». La résolution de son énigme donne 84, mais ce résultat ne constitue pas une preuve historique de l’âge réel de Diophante.

## 2. La Vie de [Diophante](https://kenji.blog/fr/p/diophantus/) et le Contexte Historique

### 2.1

Aucune source contemporaine ne permet d’établir les dates de naissance ou de mort de Diophante. On le situe généralement à Alexandrie au IIIe siècle de notre ère, mais la chronologie reste incertaine : « 200–284 » est une conjecture, pas une durée de vie documentée. Les références à Hypsiclès et à Théon ne fournissent que des repères approximatifs. [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/) résume ces incertitudes.

### 2.2 La Culture Hellénistique et Alexandrie

Alexandrie fut un important centre d’études aux périodes hellénistique et romaine. Toutefois, rien ne prouve que Diophante ait utilisé la Grande Bibliothèque, et l’on ne sait pas quels savants ou textes il a étudiés. Une influence babylonienne est une hypothèse débattue, et non un fait établi sur sa formation.

```mermaid
timeline
    title "Chronologie Historique Liée à Diophante"
    "3ème Siècle av. J.-C." : "Euclide écrit les 'Éléments'"
    "3ème Siècle apr. J.-C." : "Diophante est actif à Alexandrie" : "Écrit son œuvre majeure 'Arithmetica'"
    "Fin du 4ème Siècle apr. J.-C." : "Hypatie écrit un commentaire sur 'Arithmetica'"
    "7ème Siècle apr. J.-C." : "Conquête islamique d'Alexandrie"
    "9ème Siècle apr. J.-C." : "Les traductions en arabe progressent"
    "17ème Siècle apr. J.-C." : "Fermat lit la traduction latine d''Arithmetica'"
    "1993–1995" : "Wiles annonce, corrige et publie la démonstration avec Taylor"
```

## 3. L'Impact de Son Chef-d'œuvre *Arithmetica*

La plus grande réalisation de [Diophante](https://kenji.blog/fr/p/diophantus/) est son livre *Arithmetica*, qui aurait consisté en 13 volumes. Malheureusement, seuls six d'entre eux survivent en grec aujourd'hui, et quatre autres ont été découverts en traduction arabe.

### 3.1

Diophante employait des abréviations pour l’inconnue et ses puissances ; sa méthode est donc souvent décrite comme une algèbre syncopée. L’équation ci-dessous est seulement un exemple moderne de polynôme, et non une équation conservée de Diophante.

$$
3x^3 - 2x^2 + 5x - 1 = 0
$$


### 3.2

*Arithmetica* rassemble des problèmes d’équations déterminées et indéterminées. Le décompte varie selon le regroupement des textes ; environ 130 problèmes indéterminés est une estimation courante, et non le nombre total de problèmes de l’ouvrage. Diophante cherchait surtout des solutions rationnelles positives. Son traitement des réponses négatives, du zéro et des irrationnels doit être compris dans le contexte antique, sans le confondre avec les mathématiques modernes. Voir [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/).

À titre d’exemple moderne, l’équation $4x+20=4$ a pour solution $x=-4$. Rien n’indique que Diophante ait posé ce problème ; il illustre seulement qu’une réponse négative sort du cadre des solutions rationnelles positives qu’il recherchait principalement.

## 4. Les Équations Diophantiennes

Aujourd'hui, le terme « équation diophantienne » désigne une **équation polynomiale à coefficients entiers pour laquelle on ne cherche que des solutions entières**. Bien que [Diophante](https://kenji.blog/fr/p/diophantus/) lui-même ait également cherché des solutions rationnelles, cela s'est développé en une branche importante de la « théorie des nombres » dans les mathématiques ultérieures.

### 4.1 Équations Diophantiennes Linéaires

L'équation diophantienne la plus simple est une équation linéaire à deux variables (équation diophantienne linéaire).

$$
ax + by = c \quad (a, b, c \text{ sont des entiers})
$$

On suppose que $a$ et $b$ ne sont pas tous deux nuls. Une condition nécessaire et suffisante pour que cette équation ait une solution entière $(x, y)$ est que le plus grand commun diviseur de $a$ et $b$, $\gcd(a, b)$, divise $c$ (identité de Bézout).

**Exemple :**
Considérons l'équation $4x + 6y = 8$.
Puisque $\gcd(4, 6) = 2$, et que $2$ divise $8$, des solutions entières existent.
Une solution est $x = 2, y = 0$ ($4(2) + 6(0) = 8$).
De plus, la solution générale peut s'exprimer comme $x = 2 + 3k, y = -2k$ (où $k$ est un entier quelconque).

### 4.2 Triplés Pythagoriciens et Équations Diophantiennes Non Linéaires

L'équation familière du théorème de [Pythagore](/fr/p/pythagoras/) est également un type d'équation diophantienne.

$$
x^2 + y^2 = z^2
$$

Un ensemble d'entiers positifs $(x, y, z)$ qui satisfait à cette équation est appelé un **triplet pythagoricien**. Des exemples célèbres incluent $(3, 4, 5)$ et $(5, 12, 13)$. Dans le Livre II, Problème 8 d'*Arithmetica*, [Diophante](https://kenji.blog/fr/p/diophantus/) aborde le problème de diviser un nombre carré donné en la somme de deux carrés (par exemple, trouver des nombres rationnels $x, y$ tels que $16 = x^2 + y^2$).

Dans la marge à côté de ce problème, [Pierre de Fermat](https://kenji.blog/fr/p/fermat/), juge français du 17ème siècle et mathématicien amateur, a laissé la note suivante :

> « Il est impossible de séparer un cube en deux cubes, ou une puissance quatrième en deux puissances quatrièmes, ou en général, toute puissance supérieure à la seconde, en deux puissances semblables. J'en ai découvert une démonstration véritablement merveilleuse, que cette marge est trop étroite pour contenir. »

**[dernier théorème de Fermat](https://kenji.blog/fr/p/fermats-last-theorem/)** : pour $n>2$, l’équation $x^n+y^n=z^n$ n’a pas de solutions entières positives. Andrew Wiles a annoncé une démonstration en 1993 ; après la découverte d’une lacune, il l’a corrigée avec Richard Taylor. La version définitive a été publiée en 1995. Plus de 350 ans se sont écoulés entre la note de Fermat et la publication de la démonstration.

```mermaid
graph TD
    A["Équations Diophantiennes"] --> B["Équations Linéaires (ax + by = c)"]
    A --> C["Équations Non Linéaires"]
    C --> D["Triplets Pythagoriciens (x^2 + y^2 = z^2)"]
    C --> E["Équation de Pell-Fermat (x^2 - ny^2 = 1)"]
    D -.->|"Généralisation par Fermat"| F["Dernier Théorème de Fermat (x^n + y^n = z^n, n>=3)"]
    B --> G["Résolution via l'Algorithme d'Euclide"]
```

## 5.

La prétendue « épitaphe de Diophante » ne prouve ni l’emplacement de sa tombe ni la durée de sa vie. C’est un poème mathématique postérieur, conservé dans l’*Anthologie grecque* 14.126 et traditionnellement associé à Métrodore. La compilation principale de l’*Anthologie* est attribuée à Constantin Céphalas, vers 900. Le poème propose une énigme sur une vie ; ce n’est pas un témoignage autobiographique. [Une étude universitaire](https://www.cambridge.org/core/books/poetry-and-number-in-graecoroman-antiquity/arithmetical-poems-in-ap-14/7E6F138C7C2FA3AFCF9C61F2428F2D3B) l’étudie comme une œuvre poétique postérieure.

### 5.1 Le Contenu de l'Épitaphe

> Ci-gît [Diophante](https://kenji.blog/fr/p/diophantus/). Les nombres disent la longueur de sa vie.
> Pendant $\frac{1}{6}$ de sa vie, il fut un garçon.
> Après $\frac{1}{12}$ de plus, sa barbe commença à pousser.
> Après $\frac{1}{7}$ de plus, il se maria.
> Cinq ans après son mariage, son fils naquit.
> Mais hélas, le fils mourut à la moitié de l'âge de son père.
> Quatre ans après la mort de son fils, il rendit lui-même son dernier soupir dans le chagrin.

### 5.2 Solution par Équation

Dans le poème, soit $x$ l’âge total. Les étapes s’écrivent ainsi :

$$
\frac{x}{6}+\frac{x}{12}+\frac{x}{7}+5+\frac{x}{2}+4=x
$$

Le PPCM de 6, 12, 7 et 2 est 84. En multipliant par 84 puis en simplifiant :

$$
14x+7x+12x+420+42x+336=84x \\
75x+756=84x \\
756=9x \\
x=84
$$

Le poème donne donc 84 ans dans le cadre de son récit. Selon ses conditions, Diophante se marie à 33 ans, son fils naît cinq ans plus tard, vit 42 ans, puis Diophante meurt quatre ans après lui. Ce résultat ne constitue pas une preuve biographique sur le Diophante historique.

## 6.

Les œuvres de Diophante ont été préservées et étudiées dans les mondes byzantin et islamique. La *Souda*, source postérieure, associe Hypatie à un commentaire sur l’*Arithmetica*, mais cette attribution est discutée et le commentaire n’est pas conservé.

Quatre livres de l’*Arithmetica* (IV–VII) subsistent dans une traduction arabe médiévale attribuée à Qusta ibn Luqa. La transmission de cette traduction soulève des questions qui font encore l’objet de recherches. Voir cette [étude critique récente](https://api.pageplace.de/preview/DT0400.9781351694971_A43413058/preview-9781351694971_A43413058.pdf#page=27).

## 7. Conclusion

Diophante fut un mathématicien antique important dont les travaux sur les problèmes de nombres rationnels ont influencé l’histoire ultérieure de l’algèbre et de la théorie des nombres. La réponse « 84 » vient d’un poème postérieur et n’établit pas la durée de sa vie.

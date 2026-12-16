---
title: 'Qu''est-ce que le paradoxe des anniversaires ? Pourquoi la probabilité que deux personnes aient le même anniversaire dépasse 50 % avec 23 personnes'
slug: "バースデイParadoxeとは"
date: 2024-04-02T01:20:50+09:00
tags: ["Mathématiques", "Paradoxe"]
draft: false
math: true
image: "img.webp"
categories: ["math-cryptography-quantum"]
description: 'Saviez-vous qu''avec 23 personnes, la probabilité que deux d''entre elles partagent le même anniversaire est supérieure à 50 % !? Nous expliquons ce phénomène contre-intuitif et fascinant, le « paradoxe des anniversaires », en utilisant des raisons mathématiques et des formules simples. Découvrez la magie des probabilités.'
---

## Connaissez-vous le paradoxe des anniversaires ?

Je vais vous raconter une histoire un peu étrange.
À votre avis, combien de personnes faut-il réunir pour que "la probabilité d'avoir des personnes nées le même jour" soit élevée ?

Par exemple, il y a 365 jours dans une année, donc quand on vous dit que "si 23 personnes se réunissent, la probabilité que quelqu'un partage le même anniversaire est de plus de 50 %"... cela semble un peu contre-intuitif, n'est-ce pas ?

Mais c'est **réellement plus de 50 %.** 


Consultez la démonstration détaillée: [Paradoxe des anniversaires : explication complète](/fr/p/birthday-paradox/)
---

## Pourquoi cela se produit-il ?

Ce phénomène s'appelle le "paradoxe des anniversaires".
Le nom contient "paradoxe", mais il y a une raison mathématique tout à fait valable.

Lorsque le nombre de personnes est "n", **la probabilité que personne ne partage le même anniversaire** est calculée par la formule suivante :

Ce calcul suppose que les anniversaires sont indépendants et que chacun des 365 jours est équiprobable ; le jour bissextile est ignoré. Dans la réalité, les naissances ne sont pas réparties de façon parfaitement uniforme.

1 ≤ n ≤ 365:

```text
P(personne ne partage) = 365/365 × 364/365 × 363/365 × ... × (365 - n + 1)/365
```

Pour n > 365, la probabilité d’une coïncidence vaut 1.

En soustrayant cela de 1, on obtient "la probabilité de partager avec quelqu'un".

---

## En regardant les résultats...

| Nombre de personnes | Probabilité d'avoir la même date d'anniversaire |
| ------------------- | ----------------------------------------------- |
| 10 personnes        | Environ 11,7%                                   |
| 20 personnes        | Environ 41,1%                                   |
| 23 personnes        | **Environ 50,7% (C'est le point clé !)** |
| 30 personnes        | Environ 70,6%                                   |
| 70 personnes        | **Incroyable : environ 99,9% !** |

En d'autres termes, avec seulement **23 personnes** , il y a plus d'une chance sur deux que quelqu'un partage le même anniversaire.
Cela s'applique tout à fait à une salle de classe ou à une réunion de travail.

---

On cherche une coïncidence entre n’importe quelle paire du groupe, et non avec une personne déterminée. Avec 23 personnes, il existe 253 paires possibles. Au-delà de 365 personnes, une coïncidence est garantie par le principe des tiroirs.

## Résumé : Le décalage entre l'intuition et les mathématiques est fascinant

Le "paradoxe des anniversaires" est un exemple intéressant où notre intuition s'écarte de la probabilité mathématique réelle.
Connaître ce genre d'anecdote peut animer vos petites discussions et vos quiz !

---

## Liens de référence

- [Columbia University: The birthday problem (uniform 365-day model and 23-person calculation)](https://www.cs.columbia.edu/~gtchuang/discrete/lectures/Lecture17.pdf)
- [Wolfram MathWorld: Birthday Problem (general formula and assumptions)](https://mathworld.wolfram.com/BirthdayProblem.html)

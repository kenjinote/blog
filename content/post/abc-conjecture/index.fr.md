---
title: "La conjecture abc et IUT : une preuve revendiquée et un débat toujours ouvert"
date: "2026-09-14T13:00:00+09:00"
lastmod: 2026-12-28
slug: "abc-conjecture"
image: "eyecatch.jpg"
categories: ["mathematics", "science"]
tags: ["ABC Conjecture", "Number Theory", "IUT Theory", "Shinichi Mochizuki"]
draft: false
description: "Présentation de la conjecture abc, de la preuve que Shinichi Mochizuki affirme obtenir par IUT, de sa publication dans PRIMS et du débat mathématique non résolu."
---

## Énoncé de la conjecture abc

Soient $a,b,c$ des entiers positifs premiers entre eux deux à deux tels que $a+b=c$. Le **radical** d’un entier positif $n$ est le produit de ses diviseurs premiers distincts :

$$\operatorname{rad}(n)=\prod_{p\mid n}p$$

Par exemple, $\operatorname{rad}(2^3\cdot3^2)=6$. Le radical ignore les exposants des facteurs premiers et peut donc être bien inférieur à l’entier lui-même.

La conjecture abc affirme que, pour tout $\varepsilon>0$, il existe une constante $K_\varepsilon$ telle que tout triplet de ce type vérifie

$$c\le K_\varepsilon\operatorname{rad}(abc)^{1+\varepsilon}$$

La constante peut dépendre de $\varepsilon$. Joseph Oesterlé et David Masser ont formulé la conjecture en 1985. Elle exprime une forte contrainte entre l’addition et la décomposition en facteurs premiers ; ce n’est pas la règle simpliste selon laquelle les petits facteurs premiers de $a$ et de $b$ obligeraient $c$ à avoir un grand facteur premier.

## La preuve revendiquée par Mochizuki au moyen d’IUT

En 2012, Shinichi Mochizuki, de l’Université de Kyoto, a publié des travaux présentant la théorie de Teichmüller inter-universelle (IUT) comme un nouveau cadre pour des problèmes de géométrie diophantienne, dont la conjecture abc. IUT est une théorie très technique portant sur des objets arithmétiques tels que les courbes elliptiques sur des corps de nombres et reliant des idées de la théorie de Teichmüller, de la théorie de Hodge-Arakelov et de la géométrie anabélienne. Des notions comme les théâtres de Hodge et le réseau log-thêta servent à comparer des données arithmétiques entre structures. La résumer à une « séparation de l’addition et de la multiplication dans des univers distincts » serait trompeur.

Mochizuki affirme que la conjecture abc découle d’IUT. Les quatre articles ont fait l’objet d’un long processus d’évaluation et ont paru dans un numéro spécial de 2021 de *Publications of the Research Institute for Mathematical Sciences* (PRIMS). Cette publication est un fait important, mais elle ne suffit pas à établir un consensus mathématique ni à clore le débat.

## Ce qui reste controversé

Dans un rapport de 2018, Peter Scholze et Jakob Stix ont soutenu qu’une étape essentielle — le passage du théorème 3.11 au corollaire 3.12 d’IUT III, utilisé pour parvenir à l’inégalité abc — comportait une lacune. Mochizuki rejette cette critique, qu’il attribue à une mauvaise compréhension de la théorie, et a exposé à nouveau sa position dans un rapport d’octobre 2025. Ce paragraphe résume les positions déclarées des auteurs ; il ne vérifie pas indépendamment la preuve d’IUT.

Le débat sur l’IUT porte sur la preuve revendiquée par Mochizuki et les objections de Scholze et Stix. La formalisation d’abc publiée en décembre 2026 est une avancée distincte ; la section suivante précise l’étendue de ses vérifications et son rapport avec les fichiers d’origine.

## Une nouvelle annonce en décembre 2026

Les 41 fichiers Lean publiés le 7 décembre ne contenaient que des énoncés de théorèmes ; les preuves étaient remplacées par `sorry`. Luke Sernau a ensuite publié une version Lean lisible avec les preuves. Michael Rubinstein, de l’Université de Waterloo, indique avoir compilé et vérifié indépendamment les preuves des énoncés 1 à 6, dont abc sur les rationnels et les corps de nombres, avec Lean et six noyaux. Les énoncés de la version de Sernau sont proches de ceux du 7 décembre, sans leur être toujours identiques, et aucun théorème Lean ne relie les deux versions. La vérification formelle contrôle une preuve par rapport à l’énoncé et aux définitions codés ; les définitions écrites à la main doivent encore être rapprochées des conjectures classiques visées. C’est un progrès formel important, dont la portée et le lien avec les formulations usuelles doivent être précisés. [Version de Sernau](https://github.com/lsernau/abc-lean) · [Analyse de Rubinstein](https://math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

Le dépôt public fixe Lean 4.36.0. Le dernier commit répertorié se compile avec 4.36.0, mais son statut indique un échec avec 4.37.1 et 4.38.0-rc2. Il s’agit d’un état de compatibilité avec la chaîne d’outils, pas d’une preuve que la démonstration est mathématiquement fausse ([état de compilation](https://reservoir.lean-lang.org/@lsernau/Arithmetic)).

## Lien avec le dernier théorème de Fermat

Si elle est vraie, la conjecture abc impliquerait le dernier théorème de Fermat : l’équation $x^n+y^n=z^n$ n’a pas de solution en entiers positifs pour $n\ge3$. C’est une conséquence conditionnelle, et non l’affirmation que le théorème de Fermat n’a pas été démontré : Andrew Wiles et d’autres l’ont déjà prouvé.

Supposons qu’il existe une solution $x,y,z$ composée d’entiers positifs premiers entre eux deux à deux. Pour tout entier positif $k$, $(x^{nk},y^{nk},z^{nk})$ serait également un triplet d’entiers positifs premiers entre eux deux à deux, satisfaisant la même équation de somme. Son radical resterait fixe, $\operatorname{rad}(x^{nk}y^{nk}z^{nk})=\operatorname{rad}(xyz)$, tandis que $z^{nk}$ croîtrait sans borne. On obtiendrait ainsi une infinité de triplets qui violeraient la borne abc pour tout $\varepsilon>0$ fixé, ce qui est contradictoire.

[Archive des énoncés Lean (Levent Alpöge)](https://alpo.ge/statements_only.tar.gz); [Analyse indépendante (Michael O. Rubinstein, Université de Waterloo)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

## Références

- [Formulation classique d’abc (Jordan S. Ellenberg)](https://arxiv.org/abs/math/9909098)
- [Numéro spécial PRIMS consacré à IUT, 2021](https://ems.press/journals/prims/issues/1507)
- [Rapport de Scholze et Stix (2018)](https://www.math.uni-bonn.de/people/scholze/WhyABCisStillaConjecture.pdf)
- [Rapport IUT de Mochizuki (octobre 2025)](https://www.kurims.kyoto-u.ac.jp/~motizuki/IUT-report-2025-10.pdf)
- [Présentation panoramique d’IUT (Mochizuki, 2012)](https://www.kurims.kyoto-u.ac.jp/~motizuki/Panoramic%20Overview%20of%20Inter-universal%20Teichmuller%20Theory.pdf)

Cette brève introduction présente la conjecture et le débat public ; elle ne reconstitue ni n’évalue la preuve d’IUT.

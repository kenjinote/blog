---
title: "Gerd Faltings et la conjecture de Mordell"
description: "Un aperçu du parcours de Faltings, de sa démonstration de la conjecture de Mordell et de ses contributions à la géométrie arithmétique et à la théorie de Hodge p-adique."
slug: "faltings"
date: "2026-09-20T20:40:00+09:00"
image: "eyecatch-v2.png"
categories: ["mathematics", "biography"]
tags:
  - "Gerd Faltings"
  - "Théorie des nombres"
  - "Conjecture de Mordell"
  - "Médaille Fields"
  - "Géométrie algébrique"
  - "Théorie de Hodge p-adique"
---

## 1. Introduction

Gerd Faltings est l’un des mathématiciens de référence en géométrie arithmétique. Sa démonstration de la conjecture de Mordell en 1983 est aujourd’hui appelée théorème de Faltings. Cet article présente son parcours, les idées essentielles de cette démonstration et ses travaux en géométrie d’Arakelov et en théorie de Hodge p-adique.

## 2. Jeunesse et début de carrière

Faltings est né en 1954 à Gelsenkirchen, en Allemagne. À partir de 1972, il a étudié les mathématiques à l’université de Münster. Après une interruption due au service militaire obligatoire, il a obtenu en 1978 un doctorat en algèbre commutative sous la direction de Hans-Joachim Nastold. Il a ensuite effectué une année de recherche à Harvard, est retourné à Münster et a obtenu son habilitation en 1981. En 1982, il est devenu professeur titulaire à l’université de Wuppertal. Voir la [biographie officielle du prix Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 3. Démonstration de la conjecture de Mordell

En 1983, Faltings a démontré la conjecture de Mordell : une courbe algébrique lisse et projective de genre au moins 2 sur un corps de nombres ne possède qu’un nombre fini de points rationnels.

L'énoncé de la conjecture est le suivant :

> Une courbe algébrique lisse et projective définie sur un corps de nombres $K$ de genre $g \ge 2$ n'a qu'un nombre fini de points rationnels sur $K$.

Le problème est devenu central en géométrie arithmétique, car il relie la géométrie d’une courbe à l’arithmétique de ses points rationnels. Il est resté ouvert pendant 61 ans, jusqu’à sa résolution par Faltings en 1983.

La démonstration de Faltings s’appuyait sur des outils de géométrie algébrique tels que la théorie des schémas et la cohomologie étale, associés à Grothendieck et à d’autres mathématiciens. Elle utilisait aussi la géométrie d’Arakelov, développée auparavant par Suren Arakelov.

L’article de Faltings de 1983 établit plusieurs résultats de finitude pour les variétés abéliennes, dont le théorème des homomorphismes de Tate. Le passage à la conjecture de Mordell fait intervenir le théorème de finitude de Shafarevich et la réduction de Parshin. [article original de 1983](https://link.springer.com/article/10.1007/BF01388432)
```mermaid
graph TD
    A["Article de 1983"] --> B["Finitude de Shafarevich (variétés abéliennes)"]
    A --> D["Théorème des homomorphismes de Tate"]
    B --> C["Finitude des courbes (Torelli)"]
    C -->|"Réduction de Parshin"| E["Conjecture de Mordell"]
    F["Géométrie d’Arakelov"] --> B
```

En notation mathématique, si $C$ est une courbe projective lisse sur un corps de nombres $K$ et si $g(C) \ge 2$, alors $C(K)$ est fini.
$$ |C(K)| < \infty \quad \text{pour } g(C) \ge 2 $$

Faltings a reçu la médaille Fields lors du Congrès international des mathématiciens organisé à Berkeley en 1986.

En 2026, l’Académie norvégienne des sciences et des lettres a décerné à Faltings le prix Abel pour avoir introduit des outils puissants en géométrie arithmétique et résolu les conjectures diophantiennes de Mordell et de Lang, longtemps restées ouvertes. Voir l’[annonce officielle du prix Abel](https://abelprize.no/article/2026/gerd-faltings-awarded-2026-abel-prize).

## 4. Géométrie d'Arakelov et hauteur de Faltings

La géométrie d’Arakelov, introduite par Suren Arakelov dans les années 1970, intègre des données analytiques aux places infinies à la géométrie sur l’anneau des entiers d’un corps de nombres. Elle permet ainsi d’appliquer la théorie de l’intersection à des objets arithmétiques.

Faltings a appliqué cette géométrie aux variétés abéliennes et a utilisé, dans des arguments de finitude, l’invariant arithmétique aujourd’hui appelé hauteur de Faltings. Les résultats correspondants figurent dans son [article original de 1983](https://link.springer.com/article/10.1007/BF01388432).

## 5. Contributions à la théorie de Hodge p-adique

Dans le prolongement des travaux antérieurs de Fontaine et d’autres chercheurs, Faltings a développé des résultats de comparaison entre la cohomologie étale p-adique et la cohomologie de de Rham. Dans son article de 1988, il a utilisé les mathématiques « presque » pour démontrer un théorème de comparaison p-adique pour les variétés lisses et propres.

Pour une variété lisse et propre $X$ sur une extension finie $K/\mathbb{Q}_p$, l’isomorphisme de comparaison s’écrit

$$
H^i_{\mathrm{et}}(X_{\overline K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \cong H^i_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.
$$

Ici, $B_{\mathrm{dR}}$ est un anneau de périodes p-adique et l’isomorphisme est compatible avec l’action galoisienne. Les hypothèses et le théorème sont présentés dans l’[article de Faltings de 1988](https://doi.org/10.1090/S0894-0347-1988-0924705-1).

Ce cadre de comparaison et les idées des mathématiques « presque » ont influencé les développements ultérieurs de la géométrie arithmétique, notamment la théorie des espaces perfectoïdes de Scholze.

## 6. Parcours ultérieur et poursuite des recherches

Faltings est devenu professeur à l’université de Princeton en 1985, puis est rentré en Allemagne en 1994 pour rejoindre l’Institut Max-Planck de mathématiques de Bonn. Il en est devenu directeur en 1995. Nommé directeur émérite en 2023, il poursuit ses recherches en géométrie arithmétique. Voir la [biographie officielle du prix Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 7. Conclusion

Faltings a démontré la conjecture de Mordell et contribué au développement de la géométrie arithmétique et de la théorie de Hodge p-adique. Son résultat de 1983 est aujourd’hui appelé théorème de Faltings. Le prix Abel 2026 a récompensé ses contributions à la géométrie arithmétique et la résolution des conjectures de Mordell et de Lang.

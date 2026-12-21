---
title: "Peut-on croire pour de bonnes raisons et avoir raison par hasard sans 'savoir' ? : Le problème de Gettier et la définition de la connaissance"
slug: "gettier-problem-epistemology-justified-true-belief-epistemic-luck"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags: ["Philosophie", "Épistémologie", "Problème de Gettier", "Croyance vraie justifiée", "Chance épistémique", "Philosophie contemporaine", "Épistémologie de l'IA"]
categories: ["Philosophie"]
description: "Comment une croyance peut-elle être justifiée et vraie sans constituer un savoir ? En 1963, Edmund Gettier a contesté, dans un article de trois pages, la suffisance de l’analyse de la croyance vraie justifiée (JTB). Des granges factices de Goldman au suivi de la vérité de Nozick et aux hallucinations de l’IA."
---

## Introduction : Un article de trois pages remet en question une analyse de la connaissance

Dans notre quotidien, nous employons le verbe « savoir » avec une assurance absolue :
- « Je sais qu'il pleut dehors » (car je perçois les gouttes frapper les carreaux) ;
- « Je sais que la Terre tourne autour du Soleil » (car la science astronomique l'a rigoureusement prouvé) ;
- « Je sais que $2 + 3 = 5$ » (en vertu des axiomes élémentaires de l'arithmétique).

Cependant, sur le plan philosophique : <strong>que signifie exactement pour un être conscient le fait de « savoir » quelque chose ? Quels sont les critères nécessaires et suffisants de la connaissance ?</strong>

Dans le *Théétète*, Platon examine l’idée que le savoir soit un jugement vrai accompagné d’une explication (logos) ; le *Ménon* évoque la façon dont une explication peut stabiliser les opinions vraies en savoir. Ce sont des antécédents importants, mais pas la formule JTB moderne, adoptée comme doctrine pendant 2 300 ans. L’analyse JTB s’est précisée dans les débats du milieu du XXe siècle sur les conditions nécessaires et suffisantes du savoir ; en 1963, Gettier en a contesté la suffisance.
Selon cette conception tripartite, un sujet $S$ sait que $P$ si et seulement si trois conditions sont simultanément satisfaites :
1. <strong>La croyance</strong> : $S$ croit que $P$ ($B_S(P)$) ;
2. <strong>La vérité</strong> : $P$ est objectivement vraie ($P = \text{Vrai}$) ;
3. <strong>La justification</strong> : $S$ dispose de raisons rationnelles ou de preuves suffisantes pour croire que $P$ ($J_S(P)$).

```mermaid
flowchart TD
    subgraph JTB ["Définition classique de la connaissance (JTB)"]
        direction LR
        J["Justification (J)<br/>Preuves rationnelles adéquates"] --- T["Vérité (T)<br/>Conformité aux faits objectifs"]
        T --- B["Croyance (B)<br/>Assentiment de l'esprit"]
    end
    JTB ==>|Intersection des trois conditions| K["Connaissance (K)<br/>S sait que P"]
```

Pendant plus de deux mille ans, cette définition parut indestructible : deviner juste au hasard manque de justification (ce n'est qu'un coup de chance) ; se tromper sincèrement manque de vérité (c'est une erreur).

Puis, en <strong>juin 1963</strong>, un article de <strong>trois pages seulement</strong>, rédigé par un professeur inconnu de l'Université Wayne State, <strong>Edmund L. Gettier (1927–2021)</strong>, fit voler en éclats cet édifice millénaire : *« Is Justified True Belief Knowledge? »*. Gettier y exposa des situations où une croyance est parfaitement justifiée, incontestablement vraie, et sincèrement crue, mais où nul ne peut raisonnablement affirmer que le sujet « sait ».

---

## 1. Les contre-exemples originaux de Gettier

### Cas 1 : Smith, Jones et les dix pièces de monnaie
Smith et Jones postulent pour le même poste. Le président de l’entreprise assure à Smith que Jones sera finalement choisi. Dix minutes auparavant, Smith avait compté les dix pièces dans la poche de Jones. Smith déduit alors logiquement :
> *(e) L'homme qui obtiendra le travail a dix pièces dans sa poche.*

Mais, à l’insu de Smith, c’est lui qui obtient le poste, et non Jones. Il ignore aussi qu’il a lui-même <strong>exactement dix pièces</strong> dans sa poche.
La proposition *(e)* est vraie, crue par Smith, et pleinement justifiée par des déductions logiques valides. Mais Smith le savait-il ? <strong>Non !</strong> Ce n'est qu'une pure coïncidence fortuite.

---

### Cas 2 : La Ford et Brown à Barcelone

Smith dispose de solides raisons de croire la proposition $(f)$, selon laquelle Jones possède une Ford : autant que Smith s’en souvient, Jones a toujours eu une Ford et vient de lui proposer de le conduire dans une Ford. Smith ignore toutefois où se trouve son ami Brown. À partir de sa croyance justifiée en $(f)$, il déduit :
> <strong>$(h)$ Jones possède une Ford, ou Brown se trouve à Barcelone.</strong>

L’inférence de $(f)$ à $(h)$ est valide ; Smith est donc justifié à croire $(h)$. Pourtant, Jones ne possède pas la voiture qu’il conduit actuellement : c’est une voiture de location. Par pure coïncidence, Brown se trouve bien à Barcelone, à l’insu de Smith. La proposition $(h)$ est donc vraie, crue par Smith et justifiée. Mais Smith ne sait pas qu’elle est vraie : sa vérité dépend de l’endroit où se trouve Brown, que Smith ignore, et non de ses raisons concernant la propriété de la voiture par Jones.

---
## 2. Une interprétation influente : la chance épistémique (Epistemic Luck)

Le cas classique des dix pièces s’interprète souvent comme une combinaison de <strong>malchance et de chance</strong> :
1. <strong>Malchance initiale</strong> : la justification repose sur un fait erroné (Jones n'a pas le poste) ;
2. <strong>Bonne chance corrective</strong> : un fait indépendant et imprévu rend la conclusion vraie malgré tout (Smith a dix pièces).
Selon cette analyse, la vérité de la croyance dépend d’une coïncidence et se détache de son fondement justificatif. Selon certaines analyses, cette chance menace le savoir, mais les formes de chance incompatibles avec le savoir restent discutées.

---

## 3. La quête de la quatrième condition

- <strong>L'exclusion des lemmes faux (No False Lemmas)</strong> : Exiger qu'aucune prémisse fausse n'intervienne. Mise en difficulté par le cas de <strong>l'horloge arrêtée</strong> (une montre arrêtée depuis 24 heures à 8h20 que l'on consulte par hasard pile à 8h20).
- <strong>La théorie causale de Goldman</strong> : Exiger une relation causale appropriée entre le fait et la croyance. Mise en difficulté par l'expérience de pensée du <strong>pays des fausses granges (Fake Barn Country)</strong>, où Henry observe par hasard une vraie grange au milieu de nombreuses façades en carton-pâte.
- <strong>Le suivi de la vérité de Nozick (Truth-Tracking)</strong> : Exiger que la croyance soit sensible aux contrefactuels : « Si $P$ était fausse, $S$ ne croirait pas que $P$ ».

---

### 3.4 Internalisme et externalisme

L’<strong>internalisme</strong> et l’<strong>externalisme</strong> regroupent plusieurs conceptions de ce qui compte pour la justification et la connaissance ; ce ne sont pas deux doctrines uniques. Certaines versions internalistes exigent que les raisons ou les preuves pertinentes soient accessibles au sujet par la réflexion ou la raison. Certaines versions externalistes admettent que des facteurs tels que la fiabilité du processus de formation d’une croyance comptent, même si le sujet ne peut pas les reconnaître entièrement par réflexion.

Cette distinction ne découle pas du seul problème de Gettier, et chaque famille comprend plusieurs variantes. [Présentation des distinctions entre internalisme et externalisme](https://academic.oup.com/edited-volume/28233/chapter-abstract/213291819)

### 3.5 L’approche Knowledge First de Timothy Williamson

Dans *Knowledge and Its Limits* (2000), Timothy Williamson propose un autre point de départ explicatif : la connaissance n’est pas analysée comme une combinaison de croyance, de vérité et de justification ; elle est elle-même fondamentale en épistémologie. La connaissance est aussi factive : si une personne sait une proposition, celle-ci doit être vraie. La croyance et la justification sont comprises à partir de ce point de départ. Knowledge First est une alternative influente, pas une solution universellement admise au problème de Gettier. [La présentation de Knowledge First par Williamson](https://academic.oup.com/book/12538/chapter-abstract/162294855)

### 3.6 La proposition anti-chance de Duncan Pritchard

Duncan Pritchard défend une approche anti-chance selon laquelle la connaissance exige la <strong>sûreté (safety)</strong>. En gros, dans des situations possibles proches où une personne forme la même croyance de manière similaire, celle-ci ne serait pas facilement fausse. Cela diffère de la condition de <strong>sensibilité</strong> de Nozick, qui demande si la personne aurait cessé de croire $P$ dans le cas où $P$ serait fausse.

Pritchard défend la sûreté comme une condition <strong>nécessaire, mais non suffisante</strong> de la connaissance. Il ne la présente donc pas comme une définition complète, et la question de savoir quels mondes possibles sont proches reste débattue. Il s’agit d’une proposition théorique, pas d’une définition consensuelle. [La défense par Pritchard d’une approche anti-chance modeste](https://www.cambridge.org/core/books/abs/sensitivity-principle-in-epistemology/in-defence-of-modest-antiluck-epistemology/4BADF2C07E0A6B97E41C6C64F4952466)

## 4. Épistémologie des vertus et modèles d'IA

- <strong>Le modèle AAA d'Ernest Sosa</strong> : Dans le modèle de Sosa, le savoir est illustré par un tir à l’arc : *précis* (Accurate), *compétent* (Adroit), et surtout *approprié* (Apt) – le succès doit découler du talent du tireur et non d'une bourrasque de vent bienveillante. C’est une réponse de l’épistémologie des vertus, pas une solution universellement admise. Appliqué aux croyances, Accurate signifie que la croyance est vraie, Adroit qu’elle manifeste une compétence cognitive, et Apt qu’elle est vraie grâce à cette compétence. Sosa distingue la connaissance animale (croyance apte) de la connaissance réflexive, qui exige aussi de reconnaître et de défendre adéquatement cette aptitude. [Article de Sosa](https://media.philosophy.ox.ac.uk/assets/pdf_file/0018/909/A_VIRTUE_EPISTEMOLOGY.pdf)
- <strong>Les grands modèles de langage (LLM)</strong> : La comparaison avec Gettier est une analogie, et non un diagnostic général des modèles de langage : une réponse correcte ne prouve à elle seule ni que le système possède un savoir ni que son fondement est fiable.

### L’explication généalogique d’Edward Craig

Dans *Knowledge and the State of Nature* (1990), Edward Craig examine la fonction sociale que pourrait avoir le concept de connaissance, au lieu de commencer par rechercher des conditions nécessaires et suffisantes. Au moyen d’une expérience de pensée sur un état de nature hypothétique, il étudie la dépendance des personnes envers autrui pour obtenir des informations. Selon son hypothèse, le concept de « connaissance » aide à reconnaître et à recommander des <strong>informateurs fiables</strong>. Avoir raison par hasard ne garantit pas qu’une personne fournira des informations fiables dans d’autres cas. Il s’agit d’une explication philosophique d’une fonction possible du concept, et non d’une histoire attestée de son origine réelle. [Notice du livre chez OUP](https://academic.oup.com/book/2660)

## 5. Le problème de Gettier à l’ère de l’IA : les modèles de langage savent-ils ?

Comparer les réponses d’un modèle de langage aux cas de Gettier est une analogie, pas une conclusion établie sur la capacité des modèles à avoir des croyances, une justification ou une connaissance. Une réponse correcte ne prouve pas à elle seule que ses fondements sont fiables.

Des expériences montrent que les explications en chaîne de pensée peuvent omettre des facteurs qui ont influencé la réponse ou la rationaliser après coup ; leur fidélité varie selon les tâches et les conditions ([Turpin et al., 2023](https://arxiv.org/abs/2305.04388) ; [Lanham et al., 2023](https://arxiv.org/abs/2307.13702)). Il faut donc vérifier les sources et les preuves, tester les réponses en reformulant la question et, pour les usages à haut risque, prévoir une vérification indépendante et une supervision humaine. Ces résultats portent sur des tâches et des modèles précis et ne tranchent pas la question du savoir des machines.

## Conclusion

Les contre-exemples de Gettier montrent qu’une croyance vraie et justifiée ne suffit pas à constituer un savoir. Les conditions supplémentaires qu’une analyse du savoir devrait exiger restent débattues, sans solution unanimement admise.

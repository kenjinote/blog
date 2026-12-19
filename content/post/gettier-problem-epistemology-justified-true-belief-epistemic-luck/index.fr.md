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
Smith et Jones postulent pour le même poste. Le directeur de l'entreprise assure formellement à Smith que Jones sera embauché. Peu avant, Smith a vu Jones compter dix pièces de monnaie et les ranger dans sa poche. Smith déduit alors logiquement :
> *(e) L'homme qui obtiendra le travail a dix pièces dans sa poche.*

Coup de théâtre : la direction change d'avis et embauche <strong>Smith lui-même</strong> ! Or, sans s'en douter, Smith possède <strong>lui aussi exactement dix pièces</strong> dans sa propre poche.
La proposition *(e)* est vraie, crue par Smith, et pleinement justifiée par des déductions logiques valides. Mais Smith le savait-il ? <strong>Non !</strong> Ce n'est qu'une pure coïncidence fortuite.

---

## 2. Le cœur du problème : La chance épistémique (Epistemic Luck)

Le cas classique des dix pièces s’interprète souvent comme une combinaison de <strong>malchance et de chance</strong> :
1. <strong>Malchance initiale</strong> : la justification repose sur un fait erroné (Jones n'a pas le poste) ;
2. <strong>Bonne chance corrective</strong> : un fait indépendant et imprévu rend la conclusion vraie malgré tout (Smith a dix pièces).
Selon cette analyse, la vérité de la croyance dépend d’une coïncidence et se détache de son fondement justificatif. Beaucoup d’épistémologues estiment que cette chance menace le savoir, mais les formes de chance incompatibles avec le savoir restent discutées.

---

## 3. La quête de la quatrième condition

- <strong>L'exclusion des lemmes faux (No False Lemmas)</strong> : Exiger qu'aucune prémisse fausse n'intervienne. Mise en difficulté par le cas de <strong>l'horloge arrêtée</strong> (une montre arrêtée depuis 24 heures à 8h20 que l'on consulte par hasard pile à 8h20).
- <strong>La théorie causale de Goldman</strong> : Exiger une relation causale appropriée entre le fait et la croyance. Mise en difficulté par l'expérience de pensée du <strong>pays des fausses granges (Fake Barn Country)</strong>, où Henry observe par hasard une vraie grange au milieu de nombreuses façades en carton-pâte.
- <strong>Le suivi de la vérité de Nozick (Truth-Tracking)</strong> : Exiger que la croyance soit sensible aux contrefactuels : « Si $P$ était fausse, $S$ ne croirait pas que $P$ ».

---

## 4. Épistémologie des vertus et modèles d'IA

- <strong>Le modèle AAA d'Ernest Sosa</strong> : Dans le modèle de Sosa, le savoir est illustré par un tir à l’arc : *précis* (Accurate), *compétent* (Adroit), et surtout *approprié* (Apt) – le succès doit découler du talent du tireur et non d'une bourrasque de vent bienveillante. C’est une réponse de l’épistémologie des vertus, pas une solution universellement admise.
- <strong>Les grands modèles de langage (LLM)</strong> : Les IA modernes produisent régulièrement des conclusions médicales ou juridiques parfaitement exactes à partir de chaînes de raisonnement délirantes ou hallucinées. L'IA agit alors comme une formidable « machine de Gettier », privée de tout ancrage sémantique réel.

## Conclusion

Le problème de Gettier nous rappelle la fragilité de nos certitudes. Savoir ne consiste pas simplement à énoncer le vrai par accident, mais à ancrer notre esprit dans la réalité par un acte de rigueur intellectuelle libéré de l'illusion du hasard.

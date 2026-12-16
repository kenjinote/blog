---
title: "L’argument de la fin du monde : le rang de naissance peut-il éclairer l’avenir de l’humanité ?"
image: "eyecatch.jpg"
date: 2026-09-14T00:00:00+09:00
description: "Présentation de l’argument de la fin du monde comme débat probabiliste sur le rang de naissance et la sélection des observateurs, avec ses hypothèses et ses limites."
categories: ["paradoxes", "probability-theory"]
tags:
  - Doomsday Argument
  - Théorème de Bayes
  - Philosophie
slug: "doomsday-argument"
---
---
## 1. Introduction : vivons-nous à une époque « spéciale » ?

Quand l’humanité disparaîtra-t-elle ? Cette question apparaît depuis longtemps dans la religion, la philosophie et la science-fiction. L’**argument de la fin du monde** (Doomsday Argument) utilise un raisonnement probabiliste sur notre rang parmi les observateurs pour discuter du nombre de personnes susceptibles de naître à l’avenir.

L’argument est associé aux travaux de Brandon Carter et de John Leslie. Il s’est développé comme un débat sur la sélection des observateurs et le rang de naissance. Sa conclusion dépend de la façon dont les observateurs sont échantillonnés, de la classe de référence choisie et des probabilités a priori attribuées aux hypothèses. L’argument delta-t de J. Richard Gott est lié, mais distinct : il repose sur une hypothèse concernant la position temporelle d’une observation.

Cet article présente une analogie avec des urnes, un modèle bayésien fini, l’argument delta-t et quelques objections. Les nombres servent à illustrer les hypothèses ; ils ne constituent pas une prévision empirique de la date d’extinction humaine.

## 2. Contexte : principe copernicien et sélection des observateurs

Le **principe copernicien** fournit un élément de contexte : en cosmologie, on ne suppose pas que notre position soit privilégiée à des échelles suffisamment grandes. Le raisonnement fondé sur le rang de naissance ne découle toutefois pas automatiquement de ce principe. Il exige des hypothèses supplémentaires sur la manière de sélectionner et de regrouper les observateurs.

Le modèle héliocentrique a replacé la Terre parmi les planètes en orbite autour du Soleil. La cosmologie moderne ne suppose pas non plus qu’un lieu soit privilégié à très grande échelle. Ces idées invitent à la prudence lorsqu’on raisonne sur la position d’un observateur et les effets de sélection.

L’argument de la fin du monde associe ces intuitions à une hypothèse de sélection des observateurs dans le temps ou selon leur rang de naissance. En pratique, il traite la personne qui raisonne comme si elle avait été choisie au hasard dans une classe de référence définie. Cette hypothèse est controversée et ne se confond pas avec le principe copernicien.

Le Population Reference Bureau estime qu’environ 117 milliards de personnes de notre espèce étaient nées jusqu’en 2022, selon des hypothèses sur la population et les taux de natalité passés. Dans les calculs ci-dessous, nous arrondissons le rang à $n \approx 1.17\times10^{11}$ à titre illustratif. Il ne s’agit pas du rang exact d’une personne.

## 3. Une analogie d’urne pour expliquer le rang de naissance

Imaginons une urne opaque. Nous savons qu’il s’agit de l’une des deux urnes suivantes :

* **Hypothèse 1 (petite urne) :** 10 boules numérotées de 1 à 10.
* **Hypothèse 2 (grande urne) :** 1 000 boules numérotées de 1 à 1 000.

Nous tirons une boule au hasard et observons le numéro **7**. Si les probabilités a priori des deux urnes sont égales, la vraisemblance de cette observation est de $1/10$ pour la petite urne et de $1/1 000$ pour la grande. Dans ce modèle, la probabilité a posteriori favorise la petite urne. La conclusion dépend aussi des probabilités a priori et de la procédure de tirage.

L’analogie avec l’histoire humaine est la suivante :

* Numéro de la boule = rang de naissance (environ 117 milliards dans cet exemple).
* Petite urne = hypothèse où le nombre total de naissances humaines est relativement faible (par exemple 200 milliards).
* Grande urne = hypothèse où ce nombre total est beaucoup plus élevé (par exemple 20 000 milliards).

Dans cet exemple, avec des probabilités a priori égales et un tirage uniforme, le rang « 117 milliards » favorise l’hypothèse d’un nombre total de naissances plus faible.

```mermaid
graph TD
    subgraph "Analogie des urnes"
        A["Tirer une boule"] -->|"Le numéro est 7"| B{"Quelle urne ?"}
        B -->|"Probabilités a priori égales"| C["Hypothèse 1 : urne de 10 boules"]
        B -->|"Probabilités a priori égales"| D["Hypothèse 2 : urne de 1 000 boules"]
        C -.->|"P(E#124;H1) = 1/10"| E["Vraisemblance supérieure dans ce modèle"]
        D -.->|"P(E#124;H2) = 1/1 000"| E
    end
```

## 4. Formulation mathématique avec l’inférence bayésienne

Nous calculons ici un modèle fini simple avec l’**inférence bayésienne**, en explicitant ses hypothèses. Il ne mesure pas directement la probabilité réelle d’une extinction humaine. Le [théorème de Bayes](https://kenji.blog/fr/p/bayes-theorem/) décrit comment actualiser la probabilité d’une hypothèse à partir d’une nouvelle observation.

$$ P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)} $$

Les variables désignent :
* $H$ : l’hypothèse examinée
* $E$ : l’observation
* $P(H)$ : la probabilité a priori, avant l’observation
* $P(E|H)$ : la vraisemblance de l’observation sous l’hypothèse
* $P(H|E)$ : la probabilité a posteriori, après prise en compte de l’observation

Soit $N$ le nombre total de naissances humaines dans un scénario, et $n$ le rang de naissance observé. Pour simplifier, nous ne considérons que deux hypothèses concurrentes, auxquelles nous attribuons chacune un nombre total fixe de naissances :

* $H_{DOOM}$ : total $N_{DOOM}=2\times10^{11}$ (200 milliards de naissances).
* $H_{BOOM}$ : total $N_{BOOM}=2\times10^{13}$ (20 000 milliards de naissances).

L’observation illustrative est un rang $n$ proche de $1.17\times10^{11}$ (117 milliards). Pour cet exemple, nous attribuons des probabilités a priori égales ; ces valeurs ne sont pas établies empiriquement.

$$ P(H_{DOOM})=P(H_{BOOM})=0.5 $$

Nous calculons ensuite les vraisemblances. Selon une version de la **Self-Sampling Assumption (SSA)**, nous supposons qu’un observateur a la même probabilité d’être sélectionné parmi tous les individus de la classe de référence définie. Cette règle d’échantillonnage est une prémisse du modèle ; elle ne découle pas du seul principe copernicien.

$$ P(n|H_{DOOM})=\frac{1}{N_{DOOM}}=\frac{1}{2\times10^{11}} $$
$$ P(n|H_{BOOM})=\frac{1}{N_{BOOM}}=\frac{1}{2\times10^{13}} $$

Avec la formule des probabilités totales dans le dénominateur de Bayes :

$$ P(H_{DOOM}|n)=\frac{P(n|H_{DOOM})P(H_{DOOM})}{P(n|H_{DOOM})P(H_{DOOM})+P(n|H_{BOOM})P(H_{BOOM})} $$

En remplaçant par les valeurs :

$$ P(H_{DOOM}|n)=\frac{\frac{1}{2\times10^{11}}\times0.5}{\frac{1}{2\times10^{11}}\times0.5+\frac{1}{2\times10^{13}}\times0.5} $$

Après simplification du facteur $0.5$ :

$$ P(H_{DOOM}|n)=\frac{\frac{1}{2\times10^{11}}}{\frac{1}{2\times10^{11}}+\frac{1}{2\times10^{13}}} $$

En multipliant le numérateur et le dénominateur par $2\times10^{11}$ :

$$ P(H_{DOOM}|n)=\frac{1}{1+\frac{2\times10^{11}}{2\times10^{13}}}=\frac{1}{1+\frac{1}{100}}=\frac{1}{1.01}\approx0.9901 $$

Dans ce modèle fini, la probabilité a posteriori de $H_{DOOM}$ est d’environ 99 % après conditionnement sur le rang de naissance indiqué. Ce calcul dépend des deux hypothèses retenues, des probabilités a priori égales, de la classe de référence et de la règle d’échantillonnage uniforme. Il ne prouve pas empiriquement que l’extinction humaine ait 99 % de chances de se produire, ni qu’elle surviendra à une date donnée.

```mermaid
pie
    title Probabilités a priori (avant observation ; modèle illustratif)
    "H_DOOM (moins de naissances au total)" : 50
    "H_BOOM (plus de naissances au total)" : 50
```
```mermaid
pie
    title Probabilités a posteriori (conditionnées par n ; sous ces hypothèses)
    "H_DOOM (moins de naissances au total)" : 99
    "H_BOOM (plus de naissances au total)" : 1
```

## 5. L’argument delta-t de J. Richard Gott

J. Richard Gott a proposé un argument delta-t distinct du raisonnement par rang de naissance. Il suppose que le moment d’une observation occupe une position aléatoire dans la durée totale d’un objet. Son exemple du mur de Berlin porte sur une visite en 1969 et sur la durée de vie restante du mur.

Soit $t_{past}$ le temps écoulé jusqu’à l’observation et $t_{future}$ le temps restant. La durée totale est $t_{total}=t_{past}+t_{future}$. Si l’instant de la visite est uniforme sur toute cette durée, le fait de se trouver dans les 95 % centraux correspond à l’intervalle suivant. Celui-ci est conditionnel à ce modèle d’instant aléatoire, et non à une probabilité de 95 % indépendante de ses hypothèses.

$$ 0.025 \leq \frac{t_{past}}{t_{past}+t_{future}} \leq 0.975 $$

En isolant $t_{future}$ :

$$ \frac{1}{39}t_{past} \leq t_{future} \leq 39t_{past} $$

Pour le mur de Berlin, avec $t_{past}=8$ ans, le modèle donne un intervalle d’environ 0,2 à 312 ans pour la durée restante. Le mur est tombé en 1989, vingt ans plus tard. Cet exemple rétrospectif ne démontre pas la précision générale ni le calibrage de la méthode.

La Smithsonian indique que Homo sapiens existe depuis au moins environ 300 000 ans. En prenant $t_{past}\approx300{,}000$ ans, on obtient :

$$ \frac{300,000}{39} \leq t_{future} \leq 39\times300,000 $$
$$ 7,692\text{ ans (environ)} \leq t_{future} \leq 11,700,000\text{ ans} $$

Sous ces hypothèses, le résultat est un intervalle de 95 % dépendant du modèle pour la durée restante de Homo sapiens. Il ne faut pas l’interpréter comme une probabilité définitive que les humains disparaîtront réellement dans cet intervalle, ni comme une prédiction concernant toutes les formes possibles de vie intelligente future.

```mermaid
graph LR
    subgraph "Intervalle de 95 % sous l’hypothèse d’un instant uniforme"
        A["Début de la durée"] -. "Premiers 2,5 % exclus" .-> B["Borne inférieure de t_past"]
        B -->|"Intervalle central de 95 % des instants d’observation"| C["Borne supérieure de t_past"]
        C -. "Derniers 2,5 % exclus" .-> D["Fin de la durée"]
    end
```

## 6. Objections à l’argument de la fin du monde : SSA et SIA

Le débat philosophique porte notamment sur la façon de traiter comme preuve le fait que nous existons et sur la règle de sélection des observateurs à adopter.

### Self-Sampling Assumption (SSA)

En résumé, la SSA traite la personne qui raisonne comme si elle avait été choisie au hasard parmi les observateurs d’une classe de référence spécifiée. Cela permet de comparer des vraisemblances fondées sur le rang de naissance, mais la règle d’échantillonnage et le choix de la classe font eux-mêmes débat.

### Self-Indication Assumption (SIA)

La **SIA** est un principe de localisation de soi selon lequel, toutes choses égales par ailleurs, le fait d’exister favorise les hypothèses comprenant davantage d’observateurs. Il ne faut pas la réduire à l’affirmation selon laquelle on serait tiré d’un ensemble de tous les observateurs « possibles ».

Dans ce modèle fini, pondérer les probabilités a priori par $N$ et utiliser la même vraisemblance uniforme du rang fait disparaître le facteur lié au nombre de naissances ; le rang ne modifie donc plus les probabilités relatives. C’est le résultat de ce modèle. Le choix entre SSA et SIA ainsi que le traitement de classes de référence infinies restent débattus.

$$ P_{SIA}(H_{BOOM})\propto N_{BOOM}\times P(H_{BOOM}) $$
$$ P_{SIA}(H_{DOOM})\propto N_{DOOM}\times P(H_{DOOM}) $$

## 7. Le problème de la classe de référence

Il faut aussi définir la **classe de référence** : quels observateurs faut-il inclure dans la comparaison ?

* Faut-il compter des espèces proches aujourd’hui éteintes, comme les Néandertaliens ?
* Faut-il inclure d’éventuels post-humains issus, par exemple, du génie génétique ?
* Des formes de vie extraterrestres ou des intelligences artificielles conscientes feraient-elles partie de la même classe ?

Le rang de naissance et l’interprétation du modèle peuvent varier selon la classe retenue. La question de savoir si des post-humains ou des IA futures appartiennent à la même classe fait partie du débat ; ce choix ne détermine pas à lui seul s’il s’agira d’une extinction totale ou d’une transition vers une autre forme.

```mermaid
graph TD
    subgraph "Effet du choix de la classe de référence"
        A["Comment définissons-nous 'nous' ?"] -->|"Homo sapiens seulement"| B["n ≈ 117 milliards\n(Homo sapiens seulement)"]
        A -->|"Tous les êtres conscients"| C["N à l’échelle cosmique\n(conclusion potentiellement différente)"]
        A -->|"Humains actuels + post-humains"| D["N beaucoup plus élevé\n(autre classe de référence)"]
    end
```

## 8. Hypothèses, portée et sources

- La valeur d’environ 99 % ne découle que d’un modèle fini à deux hypothèses, avec probabilités a priori égales et échantillonnage uniforme du rang. D’autres probabilités a priori, classes de référence ou règles de sélection peuvent modifier le résultat. Ce n’est pas une mesure de la probabilité réelle d’extinction.
- L’argument delta-t de Gott est lié, mais distinct. Il suppose un instant d’observation uniforme au cours de la durée de l’objet ; l’intervalle de 95 % est conditionnel à ce modèle. Le mur de Berlin constitue un exemple rétrospectif dans l’intervalle, et non une preuve du calibrage de la méthode.
- L’estimation du Population Reference Bureau, environ 117 milliards de naissances jusqu’en 2022, dépend d’hypothèses. L’existence de Homo sapiens depuis au moins environ 300 000 ans est étayée par des fossiles. Les valeurs arrondies de rang et de durée dans cet article sont illustratives, et non des rangs exacts ou des prévisions.

[FAQ de Nick Bostrom sur l’argument de la fin du monde](https://anthropic-principle.com/faq/) · [J. Richard Gott, « Implications of the Copernican principle for our future prospects » (Nature, 1993)](https://doi.org/10.1038/363315a0) · [Population Reference Bureau : How Many People Have Ever Lived?](https://www.prb.org/news/how-many-people-have-ever-lived-on-earth/) · [Smithsonian : Homo sapiens](https://humanorigins.si.edu/evidence/human-fossils/species/homo-sapiens)

## 9. Conclusion : comment aborder l’argument de la fin du monde ?

L’argument de la fin du monde est un débat de philosophie et de probabilités sur la sélection des observateurs et la localisation de soi. Il n’établit pas de prévision d’extinction humaine ; son intérêt est d’examiner les hypothèses de l’inférence probabiliste qui inclut l’observateur lui-même. L’évaluation de risques concrets pour l’humanité exige des éléments et des analyses spécifiques.

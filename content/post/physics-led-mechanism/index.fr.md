---
title: "La merveille de la physique : comment fonctionnent les LED et le miracle de la LED bleue"
description: "Le mécanisme physique de l'émission lumineuse des LED et l'histoire de la mise au point de la LED bleue, récompensée par le prix Nobel."
slug: "physics-led-mechanism"
date: "2026-09-23T02:00:00+09:00"
image: eyecatch.jpg
categories:
    - "science"
    - "physics"
tags:
    - "physics"
    - "led"
    - "semiconductor"
    - "nobel-prize"
---

## Introduction

Les LED (diodes électroluminescentes) sont devenues indispensables à la vie moderne. Elles éclairent les feux de circulation et les luminaires, et sont présentes dans les écrans de smartphones et de téléviseurs. Il y a seulement quelques décennies, les ampoules à incandescence et les lampes fluorescentes dominaient l'éclairage. L'arrivée des LED a provoqué un changement radical. Comment une si petite puce semi-conductrice peut-elle produire une lumière aussi vive et efficace ?

Cet article explique le mécanisme d'émission lumineuse des LED du point de vue de la physique. Il retrace aussi le développement remarquable de la LED bleue, que l'on disait impossible à réaliser au XXe siècle, et le parcours des chercheurs japonais qui y ont contribué.

## 1. Qu'est-ce qu'une LED ? La différence essentielle avec les ampoules à incandescence et les lampes fluorescentes

Commençons par voir en quoi une LED (diode électroluminescente) diffère des dispositifs lumineux traditionnels.

### Le fonctionnement d'une ampoule à incandescence : le rayonnement thermique

L'ampoule à incandescence mise au point par Edison fait passer un courant dans un filament, par exemple en tungstène, qui est chauffé à environ 3 000 degrés par effet Joule. Le filament incandescent émet alors de la lumière par un phénomène appelé rayonnement thermique (rayonnement du corps noir). Sa lumière est chaleureuse, mais plus de 90 % de l'énergie électrique consommée est dissipée sous forme de chaleur, ce qui rend son rendement très faible.

### Le fonctionnement d'une lampe fluorescente : décharge et fluorescence

Une lampe fluorescente contient de la vapeur de mercure dans un tube de verre. Une haute tension appliquée entre les électrodes provoque une décharge électrique. Celle-ci excite les atomes de mercure, qui émettent des ultraviolets. Une substance fluorescente déposée à l'intérieur du tube absorbe ces ultraviolets et les convertit en lumière visible : le processus comporte donc deux étapes. Le rendement est meilleur que celui d'une ampoule à incandescence, mais ces lampes utilisent du mercure toxique, mettent parfois du temps à s'allumer et ont une durée de vie relativement courte.

### Le fonctionnement d'une LED : l'électroluminescence

Une LED repose sur un phénomène appelé électroluminescence (EL). Elle dégage très peu de chaleur et convertit directement l'énergie électrique en énergie lumineuse. Elle n'a pas de filament qui puisse griller et n'utilise pas de mercure. Les LED atteignent ainsi un rendement énergétique très élevé et une longue durée de vie, d'environ 40 000 heures en général.

## 2. Le cœur de la LED : la physique des semi-conducteurs

Pour comprendre le mécanisme d'émission lumineuse d'une LED, il faut connaître quelques notions sur les semi-conducteurs, étudiés en mécanique quantique et en physique du solide.

### Qu'est-ce qu'un semi-conducteur ?

Selon leur capacité à conduire l'électricité, les matériaux se répartissent entre conducteurs, comme les métaux, isolants, comme le verre et le caoutchouc, et semi-conducteurs, dont les propriétés se situent entre les deux. Le silicium (Si) et le germanium (Ge) sont des semi-conducteurs courants. À la température du zéro absolu (-273,15 °C), ils ne conduisent pas du tout l'électricité. À température ambiante ou lorsqu'ils sont éclairés, ils en conduisent une petite quantité.

### Théorie des bandes et bande interdite

Selon la théorie quantique des bandes, les états d'énergie accessibles aux électrons d'un cristal forment des « bandes d'énergie ». La bande remplie d'électrons est appelée bande de valence. Celle dans laquelle les électrons peuvent se déplacer librement et transporter le courant est la bande de conduction.

Dans un semi-conducteur, l'élément important est l'intervalle d'énergie entre ces deux bandes, appelé bande interdite ou gap. Aucun électron ne peut occuper cet intervalle. Pour passer de la bande de valence à la bande de conduction, un électron doit recevoir de l'extérieur une énergie au moins égale à celle de la bande interdite.

### Semi-conducteurs de type P et de type N

Les semi-conducteurs intrinsèques purs conduisent mal l'électricité. On peut modifier leurs propriétés électriques en y ajoutant une petite quantité d'impuretés : c'est le dopage.

- **Semi-conducteur de type N (négatif)** : lorsqu'on ajoute du phosphore ou de l'arsenic (groupe 15) au silicium (groupe 14), il reste un électron supplémentaire. Cet électron libre transporte une charge négative et sert de porteur de charge.
- **Semi-conducteur de type P (positif)** : lorsqu'on ajoute du bore ou du gallium (groupe 13) au silicium, il manque un électron. Cela crée un emplacement vide appelé « trou ». Le trou se comporte comme une particule de charge positive et sert de porteur de charge.

## 3. L'instant où la lumière apparaît : jonction PN et recombinaison

Une LED comporte une jonction PN, structure obtenue en réunissant un semi-conducteur de type P et un semi-conducteur de type N. C'est là que la lumière est produite.

### Que se passe-t-il lorsqu'un courant circule ? (polarisation directe)

On applique une tension positive au côté P et une tension négative au côté N : c'est la polarisation directe. Les électrons du semi-conducteur N sont repoussés par la borne négative et se dirigent vers la jonction, à la frontière entre les régions P et N. Les trous du semi-conducteur P sont repoussés par la borne positive et se dirigent eux aussi vers la jonction.

```mermaid
graph LR
    Electron["Électron (semi-conducteur N)"] --> Junction["Jonction PN (recombinaison)"]
    Hole["Trou (semi-conducteur P)"] --> Junction
    Junction --> Photon["Photon (émission de lumière)"]
```

### Recombinaison et libération d'énergie

À la jonction, un électron de haute énergie qui se déplace dans la bande de conduction rencontre un trou, un état vide de plus faible énergie dans la bande de valence. L'électron tombe dans ce trou. Ce phénomène s'appelle la recombinaison.

Lorsqu'il passe d'un état d'énergie élevé à un état plus bas, l'électron libère l'énergie excédentaire. La différence d'énergie est émise hors du matériau sous forme de lumière (un photon). C'est le mécanisme fondamental qui fait briller une LED.

### L'équation qui détermine la couleur de la lumière

La couleur (longueur d'onde) de la lumière émise par une LED dépend de l'énergie de la bande interdite du semi-conducteur ($E_g$). Elle est décrite par cette équation fondamentale, liée à l'hypothèse des quanta de lumière d'Einstein et à la loi de Planck :

$$
E = h \nu = \frac{hc}{\lambda}
$$

où :

- $E$ est l'énergie de la bande interdite, exprimée en eV ou en joules (J).
- $h$ est la constante de Planck ($6.626 \times 10^{-34} \text{ J}\cdot\text{s}$).
- $\nu$ est la fréquence de la lumière.
- $c$ est la vitesse de la lumière ($3 \times 10^8 \text{ m/s}$).
- $\lambda$ est la longueur d'onde de la lumière, qui détermine sa couleur.

On obtient ainsi $\lambda = \frac{hc}{E}$. Un semi-conducteur dont la bande interdite est grande (valeur de $E$ élevée) émet une lumière de longueur d'onde courte, comme le bleu ou le violet. Une bande interdite plus petite (valeur de $E$ faible) produit une longueur d'onde plus grande, comme le rouge ou l'infrarouge.

## 4. Le mur du XXe siècle : pourquoi la LED bleue était-elle si difficile à réaliser ?

L'histoire des LED est plus ancienne qu'on ne le pense : les LED rouges et vertes ont été inventées successivement dans les années 1960. Leur mise au point avec des matériaux comme le GaAsP (arséniure-phosphure de gallium) s'est déroulée relativement facilement.

Pour réunir les trois couleurs primaires (rouge, vert et bleu) et produire du blanc, ou pour fabriquer des écrans en couleur, il fallait absolument une LED bleue. Sa longueur d'onde est courte et son énergie élevée ; il fallait donc trouver un semi-conducteur à très grande bande interdite, d'environ 2,6 eV ou plus.

### Trois matériaux candidats

À l'époque, trois matériaux étaient envisagés pour produire une lumière bleue :

1. Le séléniure de zinc (ZnSe)
2. Le carbure de silicium (SiC)
3. **Le nitrure de gallium (GaN)**

De grandes entreprises et des instituts de recherche ont investi des sommes considérables dans le séléniure de zinc, dont la croissance cristalline semblait relativement facile. Le nitrure de gallium avait pourtant la bande interdite idéale de 3,4 eV, mais il était extrêmement difficile d'en obtenir de beaux cristaux. La tâche paraissait si désespérée que l'on disait impossible de développer une LED bleue au XXe siècle. Le GaN fond à une température très élevée et il n'existait aucun substrat adapté pour le faire croître : on n'obtenait que des cristaux médiocres, à la surface couverte de fissures.

## 5. La ténacité des chercheurs japonais et leurs percées

Des chercheurs japonais ont relevé le défi apparemment impossible de faire croître des cristaux de nitrure de gallium. Leur approche originale et leur persévérance ont changé l'histoire.

### Isamu Akasaki et Hiroshi Amano : la couche tampon à basse température

Le professeur Isamu Akasaki de l'université de Nagoya et Hiroshi Amano, alors étudiant en master, ont poursuivi leurs recherches difficiles sur le GaN. En 1986, ils ont imaginé une méthode décisive : au lieu de faire croître directement le GaN sur un substrat de saphir, ils ont intercalé une fine couche « coussin » de nitrure d'aluminium (AlN), appelée couche tampon à basse température. Elle a réduit les contraintes dues au désaccord de réseau cristallin et leur a permis de produire pour la première fois des cristaux de GaN de haute qualité.

En 1989, ils ont ajouté du magnésium au GaN puis l'ont irradié avec un faisceau d'électrons. Ils ont ainsi obtenu le premier GaN de type P au monde et achevé les bases d'une LED à jonction PN émettant une lumière bleue.

### Shuji Nakamura : la méthode MOCVD à deux flux et l'InGaN

Shuji Nakamura, chercheur chez Nichia Corporation, a également commencé ses propres travaux sur le GaN. En 1990, il a construit un appareil novateur de « MOCVD à deux flux » (dépôt chimique en phase vapeur aux organométalliques), qui dirigeait les gaz précurseurs vers le substrat par le haut et par le côté. Il a établi une méthode permettant de produire en grande quantité des cristaux de GaN de très haute qualité.

Nakamura a aussi mis au point une double hétérostructure utilisant de l'InGaN (nitrure de gallium-indium), dans laquelle de l'indium (In) est ajouté à la couche émettrice. En 1993, il a réussi à commercialiser une LED bleue de haute luminosité, d'une brillance remarquable pour un produit pratique, et a stupéfié le monde.

### Le prix Nobel de physique 2014

Isamu Akasaki, Hiroshi Amano et Shuji Nakamura ont reçu conjointement le prix Nobel de physique 2014 pour l'invention de diodes électroluminescentes bleues efficaces, qui ont rendu possible une lumière blanche vive et économe en énergie. La technologie japonaise, des recherches fondamentales à leur mise en pratique, a alors contribué à éclairer le monde.

## 6. L'avenir ouvert par les LED

Avec la LED bleue, les trois couleurs primaires de la lumière — rouge, vert et bleu — étaient enfin réunies. Leur combinaison a rendu possible la lumière blanche produite par LED et a donné à l'humanité une source lumineuse entièrement nouvelle, pour la première fois depuis des milliers d'années.

Aujourd'hui, on produit couramment de la lumière blanche en dirigeant une LED bleue vers un phosphore jaune. Cette méthode est largement utilisée, des plafonniers domestiques au rétroéclairage des smartphones. Les LED fournissent la même luminosité qu'une ampoule à incandescence avec environ un dixième de sa consommation électrique. Elles contribuent ainsi fortement à la réduction des émissions mondiales de dioxyde de carbone et à la résolution des problèmes énergétiques.

Les LED UV, qui émettent des ultraviolets, sont aussi utilisées pour la stérilisation et dans le domaine médical. Les LED infrarouges trouvent des applications, entre autres, dans les capteurs des véhicules autonomes (LiDAR).

## Conclusion

Une LED brille parce que les électrons et les trous se recombinent et libèrent la différence d'énergie sous forme de photons : c'est un phénomène particulièrement élégant de la mécanique quantique. La passion et les compétences techniques des chercheurs japonais qui ont maîtrisé ces lois physiques et réalisé la LED bleue, considérée comme impossible, sont dignes d'une véritable merveille moderne.

Derrière la lumière qui éclaire une pièce chaque soir lorsque nous actionnons un interrupteur se trouvent les lois de l'univers (la physique) et une longue histoire de recherche humaine. La prochaine fois que vous verrez la lumière vive d'une LED, pensez à la danse des électrons et des photons dans ce monde microscopique.

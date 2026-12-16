---
title: "Comment fonctionnent les trains électriques : Conversion de l'énergie électrique en force de propulsion"
description: "Les trains modernes propulsés par la technologie des moteurs et des onduleurs."
date: 2026-10-01T21:35:52+09:00
slug: electric-train-mechanism
categories: ["technology", "infrastructure"]
tags: ["tech", "train", "engineering", "transportation"]
image: eyecatch.jpg
---

Dans la société moderne, le train est un moyen de transport indispensable à notre vie quotidienne. Les chemins de fer transportent des millions de personnes chaque jour et agissent comme les artères des villes, mais derrière cela se cachent des réalisations extrêmement avancées en matière d'ingénierie et de physique. Tout le monde sait que "les trains fonctionnent à l'électricité", mais comment, concrètement, l'énergie obtenue à partir des lignes de transmission est-elle convertie en une "force de propulsion" capable de faire rouler une carrosserie de plusieurs centaines de tonnes à plus de 100 km/h ?

Dans cet article, nous plongerons techniquement dans les mécanismes de fonctionnement des trains électriques. Du voyage de l'électricité depuis le pantographe jusqu'au moteur, en passant par la dernière technologie de contrôle par onduleur VVVF, et les freins à récupération écologiques, nous expliquerons en détail les technologies fondamentales qui soutiennent les chemins de fer modernes.

## 1. Alimentation en électricité et captage de courant : Le rôle du pantographe

La source d'énergie permettant aux trains de rouler est l'électricité fournie de l'extérieur. Dans de nombreux cas, l'énergie est tirée des "caténaires (fil de contact)" tendues au-dessus des voies. Le dispositif important qui guide cette électricité vers le véhicule est le "pantographe".

### Contact entre la caténaire et le pantographe
Une tension continue ou alternative élevée (par exemple, 1500 V en courant continu, 20000 V en courant alternatif, etc.) circule dans la caténaire. Le pantographe est constamment pressé contre la caténaire avec une pression constante grâce à une pression pneumatique ou à la force de ressorts. Pendant le trajet, la partie du pantographe appelée "bande de frottement" frotte intensément contre la caténaire, mais des matériaux spéciaux à base de carbone ou de métal sont utilisés pour cette bande, évitant ainsi l'usure tout en maintenant un contact électrique fiable.

Pour les trains à grande vitesse comme le Shinkansen, un "phénomène ondulatoire" se produit où la caténaire ondule, nécessitant un suivi très avancé pour empêcher le pantographe de se séparer de la caténaire (perte de contact).

```mermaid
graph TD
    A["Sous-station"] -- "Courant haute tension" --> B["Caténaire (fil de contact)"]
    B -- "Contact" --> C["Pantographe (bande de frottement)"]
    C -- "Câblage interne" --> D["Dispositif de contrôle (onduleur, etc.)"]
    D -- "Électricité ajustée" --> E["Moteur (moteur de traction principal)"]
    E -- "Force de rotation" --> F["Roues"]
```

## 2. Le cœur de la propulsion : Le moteur à courant alternatif et le contrôle par onduleur VVVF

Les anciens trains (trains à moteur à courant continu) contrôlaient leur vitesse en ajustant la tension à l'aide de résistances, mais cela présentait des inconvénients tels qu'une "perte d'énergie (chaleur) importante" et un "entretien difficile des balais du moteur". Les trains modernes utilisent un "moteur asynchrone triphasé (ou moteur synchrone)", qui est plus efficace et ne nécessite aucun entretien.

Cependant, si l'électricité envoyée depuis la caténaire est du courant continu, elle ne peut pas faire tourner un moteur à courant alternatif telle quelle. C'est là qu'intervient "l'onduleur VVVF (Variable Voltage Variable Frequency Inverter)".

### Comment fonctionne l'onduleur VVVF
VVVF signifie "Tension Variable, Fréquence Variable". Un onduleur est un appareil qui convertit l'électricité continue en électricité alternative, mais l'onduleur VVVF ne se contente pas de convertir ; il peut **contrôler librement la tension et la fréquence**.

La vitesse de rotation d'un moteur à courant alternatif est proportionnelle à la "fréquence", et la force (couple) qu'il génère dépend du "rapport entre la tension et la fréquence". Au démarrage, il tourne lentement avec une grande force en utilisant une basse fréquence et une basse tension, et à mesure que la vitesse augmente, la fréquence et la tension augmentent, réalisant ainsi une accélération extrêmement douce et très efficace.

Les onduleurs les plus récents intègrent des semi-conducteurs de puissance de nouvelle génération tels que le SiC (carbure de silicium) et le GaN (nitrure de gallium), réduisant considérablement les pertes de puissance et contribuant à la miniaturisation et à l'allègement de l'équipement.

## 3. Du moteur aux roues : Mécanisme de transmission de puissance

Lorsque l'électricité correctement contrôlée par l'onduleur est envoyée au moteur, l'arbre de rotation du moteur commence à tourner à grande vitesse. Cependant, si la rotation du moteur était transmise directement aux roues, la force serait insuffisante et le train ne bougerait pas. C'est ici qu'intervient le mécanisme de réduction avec des "engrenages".

Un petit engrenage (pignon) est fixé à l'arbre de rotation du moteur, et un grand engrenage est fixé à l'essieu de la roue. En faisant tourner le grand engrenage avec le petit engrenage, la vitesse de rotation diminue, mais le "couple (force de rotation)" augmente d'autant. Grâce à ce mécanisme, la rotation à grande vitesse du moteur est convertie en une puissante force de propulsion pour déplacer la lourde carrosserie du train.

De plus, afin de ne pas transmettre directement les vibrations du moteur à l'essieu, des accouplements spéciaux (accouplements flexibles) tels que les "accouplements WN" ou les "accouplements TD" sont utilisés, améliorant ainsi le confort de conduite et réduisant le bruit.

## 4. La technologie pour s'arrêter : Freinage par récupération et freinage pneumatique

Pour un train, il est non seulement important de rouler, mais surtout de s'arrêter de manière sûre et fiable. Les trains modernes s'arrêtent principalement en coordonnant deux types de freins.

### Frein par récupération (frein électrique)

Au freinage, le moteur de traction fonctionne comme un générateur. Son couple électromagnétique s’oppose à la rotation et ralentit le train, en convertissant une partie de l’énergie cinétique en électricité. Celle-ci peut être renvoyée au réseau et utilisée si celui-ci peut l’absorber ; sinon, elle peut être dissipée dans des résistances ou complétée par le freinage par friction. Les économies dépendent du train et de son exploitation.

### Frein pneumatique (frein à friction)

Les freins par friction ralentissent le train en pressant des plaquettes ou des sabots contre les roues ou les disques. Certains trains utilisent des freins pneumatiques ou électropneumatiques, mais l’équipement varie selon le véhicule. La capacité du freinage électrique à basse vitesse et le maintien à l’arrêt varient également. Les freins par friction complètent le freinage électrique si nécessaire.

Certains trains coordonnent le freinage électrique et le freinage par friction selon la décélération demandée et la capacité de récupération disponible. La stratégie, la terminologie et la priorité donnée à la récupération dépendent du véhicule.

## Variations selon le système et l’exploitation

Les descriptions précédentes sont des exemples, pas des règles universelles. La tension de ligne et la captation du courant varient selon le pays et la ligne ; on trouve notamment 1,5 kV continu et 15 ou 25 kV alternatif. Sur une ligne alimentée en alternatif, des transformateurs et convertisseurs embarqués créent généralement un bus continu avant que l’onduleur de traction n’alimente le moteur. Le circuit exact dépend du train et de l’alimentation.

La vitesse synchrone du champ d’un moteur asynchrone dépend de la fréquence et du nombre de pôles ; le glissement influe aussi sur la vitesse du rotor et le couple. Le contrôle tension/fréquence est courant dans une plage de fonctionnement, mais ne décrit pas à lui seul la commande du couple. Certains trains utilisent des composants SiC ; leur adoption et les économies dépendent du véhicule et de son cycle d’exploitation. Les engrenages et accouplements varient aussi. Les architectures sans balais réduisent l’entretien des balais et collecteurs, mais ne rendent pas l’équipement de traction sans entretien. Le GaN ne doit pas être considéré comme un choix standard des onduleurs de traction ferroviaire.

La restitution et l’utilisation de l’énergie régénérée dépendent de la capacité du réseau à l’absorber, des charges proches, du stockage ou de sous-stations réversibles. Sans débouché, des résistances peuvent dissiper l’énergie en chaleur. Le freinage électrique à basse vitesse, son dosage avec les freins à friction et les équipements pneumatiques diffèrent selon les trains.

## Résumé

Les trains alimentés par ligne aérienne associent captage du courant, conversion de puissance, moteurs de traction, engrenages et freins électriques et par friction. Leur configuration varie selon le train et la ligne ; la quantité d’énergie de freinage récupérable dépend de l’alimentation et de l’exploitation.

Ces technologies continuent d'évoluer aujourd'hui, et le défi des ingénieurs se poursuit vers la réalisation d'un système de transport ultime, plus silencieux, plus confortable et plus respectueux de l'environnement.

## References

- [Federal Railroad Administration: Cost and Benefit Risk Framework for Modern Railway Electrification Options](https://railroads.dot.gov/sites/fra.dot.gov/files/2025-01/CB%20Framework%20Rail%20Electrification%20Options.pdf)
- [JRTR: Railway Electric Power Feeding Systems](https://www.ejrcf.or.jp/jrtr/jrtr16/f48_technology.html)
- [Control Strategies for Induction Motors in Railway Traction Applications](https://www.mdpi.com/1996-1073/13/3/700)
- [IEEJ: Analysis of Energy-Saving Effect for Applying a SiC Switching Device to Inverters for Railway Vehicles Drives](https://doi.org/10.1541/ieejjia.22008551)
- [UNECE: Innovation for Sustainable Inland Transport](https://unece.org/sites/default/files/2023-10/ECE-TRANS-SC.2-2023-10e%20%281%29.pdf)
- [Toyo Denki: Driving Gear Unit/Coupling](https://www.toyodenki.co.jp/english/product/railway/gear.html)

---
title: "Communication de nouvelle génération : Mécanisme et caractéristiques de la 5G - L'avenir façonné par 'Ultra haut débit, Ultra faible latence, Connexions multiples simultanées'"
description: "La 5G, système de communication mobile de 5ème génération, est attendue comme une infrastructure non seulement pour les smartphones, mais aussi pour la conduite autonome et la télémédecine. Cet article explique les technologies clés qui la rendent possible, telles que les ondes millimétriques, le beamforming et l'edge computing."
slug: "network-5g"
date: "2026-09-23T10:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "network"
    - "5g"
    - "mobile"
    - "infrastructure"
---

## 1. Trois scénarios d'utilisation représentatifs de l'IMT-2020

La **5G (communications mobiles de cinquième génération)** succède à la 4G/LTE. Au-delà d'un accès mobile à haut débit plus rapide, elle est conçue pour répondre à des exigences différentes selon les usages.

Les [exigences techniques de performance IMT-2020 de l'UIT-R](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2020/Documents/S01-1_Requirements%20for%20IMT-2020_Rev.pdf) comprennent ces scénarios représentatifs. Les chiffres sont des objectifs ou des exigences définis dans des conditions d'essai précises, et non des mesures garanties en permanence à chaque utilisateur.

1. **Haut débit mobile amélioré (eMBB)** : Une exigence de débit de pointe est de 20 Gbit/s en liaison descendante. Le débit réel dépend notamment de la bande de fréquences, de la largeur de bande, des conditions radio, du terminal et de la congestion.
2. **Communications ultra-fiables à faible latence (URLLC)** : Dans des conditions spécifiées, une exigence de fiabilité porte sur la transmission d'un paquet de couche 2 de 32 octets en 1 ms. Il s'agit d'un objectif pour l'interface radio, et non d'une garantie de temps aller-retour de 1 ms jusqu'à une application.
3. **Communications massives de type machine (mMTC)** : Un objectif de densité de connexion est d'un million d'appareils par km². Cela ne signifie pas que tous peuvent échanger simultanément de gros volumes de données et ne garantit pas l'absence de congestion dans un stade.

## 2. Les technologies clés qui rendent la 5G possible

Ces scénarios reposent sur une combinaison de spectre radio, de techniques d'antenne et d'architecture réseau.

### ① Bandes de hautes fréquences « ondes millimétriques » et « Sub6 »

Une largeur de bande disponible plus importante peut permettre des débits plus élevés. Selon les allocations locales, la 5G NR utilise des bandes inférieures à 6 GHz (Sub-6) et des bandes supérieures à 24 GHz, dont les ondes millimétriques. Celles-ci peuvent offrir une large bande passante, mais sont généralement davantage affectées par les pertes de propagation et les obstacles que les bandes Sub-6. La portée et la couverture à l'intérieur des bâtiments dépendent de la fréquence, des matériaux et du déploiement. La combinaison des bandes varie selon la région, l'opérateur et l'architecture du réseau.

### ② Beamforming et Massive MIMO

Le **beamforming** ajuste les signaux de plusieurs éléments d'antenne pour renforcer l'émission ou la réception dans certaines directions. Associé au Massive MIMO, il peut améliorer les liaisons radio et permettre le multiplexage spatial. Il ne supprime pas l'atténuation due à la distance ou aux obstacles.

```mermaid
graph LR
    Antenna["Antenne de station de base (Massive MIMO)"] -->|"Ciblage précis en concentrant les ondes radio"| Smartphone1["Smartphone A"]
    Antenna -->|"Ciblage précis en concentrant les ondes radio"| Smartphone2["Smartphone B"]
```

Les stations de base peuvent coordonner plusieurs antennes pour ajuster la direction des signaux émis ou reçus. Le beamforming adapté à la position du terminal et aux conditions radio peut améliorer la réception, mais son effet dépend du déploiement, de la fréquence, des obstacles et des interférences. Le Massive MIMO est également utilisé en 5G Sub-6 ; il n'est pas réservé aux ondes millimétriques.

### ③ Edge computing (MEC)

Le **Multi-Access Edge Computing (MEC)** peut rapprocher les applications ou les ressources informatiques des utilisateurs ou du réseau d'accès radio, et raccourcir certains trajets vers le cœur de réseau ou un cloud distant. Cela peut réduire la latence, sans garantir 1 ms de bout en bout : l'accès radio, le routage, le traitement et la congestion comptent aussi.

## 3. Les cas d'utilisation futurs transformés par la 5G

La 5G peut répondre à des usages industriels comme à ceux des smartphones ; sa pertinence dépend de chaque besoin et de la conception du réseau.

- **Véhicules connectés (V2X)** : Les échanges entre véhicules et infrastructures routières peuvent compléter les informations sur l'environnement. Un usage lié à la sécurité nécessite une infrastructure adaptée et des niveaux suffisants de fiabilité et de latence ; il ne remplace ni les capteurs du véhicule ni ses systèmes de sécurité.
- **Télémédecine** : Des liaisons stables à faible latence peuvent faciliter la télémédecine et le pilotage à distance. La chirurgie assistée par robot exige aussi une ingénierie de sécurité, de la redondance, une organisation opérationnelle et des autorisations réglementaires.
- **Usines intelligentes** : Un réseau 5G privé peut connecter des capteurs et équipements industriels. Sa capacité dépend de sa conception et des conditions radio ; l'optimisation par IA nécessite des systèmes distincts et n'est pas fournie par la 5G elle-même.

## 4. Conclusion

La 5G est une plateforme mobile conçue pour des scénarios comme eMBB, URLLC et mMTC. Les fonctions, bandes de fréquences et la couverture disponibles varient selon le pays, l'opérateur, le terminal et le déploiement. Les applications potentielles doivent aussi être évaluées selon la sécurité, le coût et les besoins opérationnels, et pas seulement selon les performances radio.

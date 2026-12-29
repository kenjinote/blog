---
title: "Techniques de Rendu pour la Réalité Augmentée (AR) et la Réalité Virtuelle (VR)"
description: "Des écrans et un suivi conçus pour tromper le cerveau humain."
slug: "augmented-reality-ar-virtual-reality-vr"
date: "2026-09-28T00:16:09+09:00"
categories: ["software-development", "graphics"]
tags: ["tech", "ar", "vr", "computer-graphics", "hardware"]
image: "eyecatch.jpg"
---

# L'avant-garde des Technologies de Rendu Soutenant les Expériences Immersives

Pour créer une sensation d’immersion convaincante, ces systèmes ont besoin d’un affichage adapté et d’un suivi spatial précis. La qualité de l’expérience varie toutefois selon l’appareil, le logiciel et les conditions d’utilisation.

Cet article présente les principales techniques de rendu et de suivi spatial utilisées en AR et en VR, ainsi que des méthodes pour réduire la charge de calcul. Les performances réelles dépendent du matériel et de la chaîne de rendu.

## Le Mécanisme de la Vision Stéréoscopique (Rendu Stéréo) en VR

L'un des facteurs principaux permettant aux humains de percevoir la tridimensionnalité est la « disparité binoculaire ». Puisque l'œil droit et l'œil gauche sont séparés de quelques centimètres, chacun perçoit le monde sous un angle légèrement différent. Les casques de réalité virtuelle créent artificiellement cette disparité binoculaire pour générer de la profondeur sur un écran plat.

### Le Pipeline de Rendu Stéréoscopique

Dans le rendu stéréoscopique, il est fondamentalement nécessaire de faire le rendu de la même scène deux fois : une fois pour l'œil gauche et une fois pour l'œil droit.

```mermaid
graph TD
    A["Préparation des données de la scène"] --> B["Configuration de la caméra pour l'œil gauche"]
    A --> C["Configuration de la caméra pour l'œil droit"]
    B --> D["Passe de rendu pour l'œil gauche"]
    C --> E["Passe de rendu pour l'œil droit"]
    D --> F["Correction de la distorsion de l'objectif (Post-traitement)"]
    E --> F
    F --> G["Sortie vers l'écran"]
```

Le rendu stéréoscopique demande du travail pour les deux yeux, mais le surcoût n’est pas toujours égal au double. Des techniques comme Single Pass Stereo et Multiview peuvent partager une partie de la préparation de la scène ou du traitement géométrique. La projection et le shading comprennent encore des opérations propres à chaque œil. Les gains dépendent de l’API graphique, du moteur et de la scène; les différences ne sont pas toujours calculées uniquement dans le pixel shader.

## L'importance de la Latence Motion-to-Photon et le Mal de la VR

L'un des indicateurs les plus critiques en matière de VR est la « latence Motion-to-Photon » (du mouvement au photon). Cela fait référence au temps de retard qui s'écoule entre le moment où l'utilisateur bouge la tête et le moment où l'image reflétant ce mouvement atteint ses yeux via l'écran (les photons).

### Le Mécanisme du Mal de la VR (Mal des Simulateurs)

Une latence plus élevée peut nuire à la stabilité et au confort, mais il n’existe pas de seuil unique valable pour toutes les personnes et toutes les situations. 20 millisecondes sont parfois citées comme objectif de conception approximatif; la perception dépend aussi du mouvement, de la fréquence de rafraîchissement, de la prédiction et de facteurs individuels.

Pour réduire cette latence, les technologies suivantes sont couramment utilisées :

- **Asynchronous Timewarp (ATW)** : cette technique reprojette une image déjà rendue à partir de la dernière estimation de la rotation de la tête. Elle peut réduire le décalage visuel lors d’une rotation, mais ne supprime pas toute la latence du système et peut produire des artefacts pendant les mouvements ou les changements de scène.
- **Asynchronous Spacewarp (ASW)** : certains systèmes utilisent des estimations de mouvement et des images précédentes pour synthétiser des images intermédiaires lorsque la fréquence d’images baisse. Cela peut lisser le mouvement, mais dépend de la qualité de l’estimation et peut créer des artefacts; la position de la tête n’est pas prédite avec certitude.

## SLAM et Cartographie de l'Environnement en AR

Alors que la VR restitue un monde virtuel entièrement artificiel, l'AR superpose des informations numériques sur le monde réel. Pour y parvenir, l'appareil doit déterminer avec précision « où il se trouve exactement dans le monde réel ». La technologie centrale rendant cela possible est le SLAM (Simultaneous Localization and Mapping, soit Localisation et Cartographie Simultanées).

### Les Principes Fondamentaux du SLAM

Le SLAM est une technologie qui réalise simultanément l'estimation de sa propre position (Localization) et la création d'une carte de l'environnement (Mapping) tout en se déplaçant dans un environnement inconnu.

```mermaid
graph LR
    A["Entrées des capteurs (Caméra, IMU, LiDAR)"] --> B["Extraction des points caractéristiques"]
    B --> C["Mise en correspondance et suivi des points caractéristiques"]
    C --> D["Estimation de la propre position (Pose Estimation)"]
    D --> E["Mise à jour de la carte de l'environnement"]
    E -- "Retour d'information (Feedback)" --> B
```

De nombreux systèmes combinent les images d’une caméra avec les mesures d’accélération et de vitesse angulaire d’une unité de mesure inertielle (IMU); cette méthode est appelée SLAM visuo-inertiel. La fusion des capteurs aide à estimer le mouvement sans garantir une précision constante dans tous les environnements. Le LiDAR peut fournir des mesures de profondeur supplémentaires, y compris dans certaines scènes peu texturées. Les performances dans l’obscurité ou sur des surfaces difficiles dépendent du capteur, de sa portée, des matériaux et du logiciel; une cartographie stable n’est pas automatique.

## Suivi Oculaire et Rendu Fovéal (Foveated Rendering)

Quand le nombre de pixels à rendre augmente, le travail de traitement des pixels peut aussi croître; la complexité de la scène et des shaders intervient également. Le rendu fovéal peut réduire le travail dans les zones moins sensibles aux détails, mais ne supprime pas de manière générale le coût des hautes résolutions.

### Optimisation Utilisant les Caractéristiques Visuelles Humaines

La rétine comprend une région centrale appelée fovéa, où l’acuité visuelle est généralement supérieure à celle de la périphérie. La perception des détails diminue à mesure qu’on s’éloigne du centre du regard, tandis que la vision périphérique reste importante pour le mouvement et le contexte. Les limites perceptives varient; un à deux degrés n’est qu’une approximation.

Le rendu fovéal exploite ces différences en attribuant davantage de qualité près du centre du regard et en la réduisant vers la périphérie. La transition peut être fixe ou dépendre du regard. Dans ce dernier cas, la précision et la latence du suivi oculaire influent sur la position de la zone de haute qualité.

1. **Suivi oculaire (Eye Tracking)** : certains casques utilisent des caméras, notamment infrarouges, pour estimer la direction du regard. La précision, la fréquence de mise à jour et le temps de réponse dépendent de l’appareil et de son calibrage.
2. **Ombrage à taux variable (Variable Rate Shading, VRS)** : sur le matériel compatible, le taux d’ombrage peut être ajusté selon les régions. Le rendu fovéal dépendant du regard peut utiliser les données de suivi oculaire pour guider ces régions; le VRS n’exige pas toujours un suivi oculaire. La manière de regrouper les calculs dépend du matériel.

Le rendu fovéal peut réduire le travail d’ombrage dans certaines scènes et sur certains appareils. Les économies varient selon le contenu, le matériel et le taux d’ombrage; une baisse de qualité imperceptible n’est pas garantie.

## Conclusion

Ensemble, le rendu stéréoscopique, la réduction de la latence, le SLAM et le rendu guidé par le regard peuvent contribuer à des expériences AR et VR plus cohérentes. L’immersion ressentie dépend aussi de l’écran, des mouvements, du contenu et du confort de l’utilisateur.

La recherche sur le rendu neuronal fondé sur l’IA et les écrans plus légers et économes en énergie pourrait élargir les usages de l’AR et de la VR. Leur adoption dépendra de la maturité technique, du coût, du confort, de la confidentialité et des cas d’usage.

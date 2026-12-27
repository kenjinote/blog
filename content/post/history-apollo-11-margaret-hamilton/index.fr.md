---
title: "Le code qui a mené l'humanité sur la Lune : Margaret Hamilton et le génie logiciel d'Apollo 11"
date: "2026-09-24T19:44:38+09:00"
description: "En 1969, Apollo 11 a réussi le premier alunissage de l'humanité. Derrière cela se trouvait un logiciel robuste développé par Margaret Hamilton et son équipe. Nous expliquons en détail ses réalisations qui ont jeté les bases du génie logiciel moderne et une vue d’ensemble du code source de l’Apollo Guidance Computer (AGC)."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. Introduction : Le défi sans précédent de l'alunissage

Le 20 juillet 1969, heure avancée de l’Est, le module lunaire d’Apollo 11 s’est posé dans la mer de la Tranquillité et le commandant Neil Armstrong a fait le premier pas sur la surface lunaire. Les [données de mission de la NASA](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html) documentent l’alunissage et la sortie extravéhiculaire.

L’Apollo Guidance Computer (AGC) guidait les modules lunaire et de commande et utilisait des circuits intégrés, alors relativement récents. Margaret Hamilton dirigeait le développement du logiciel de vol au laboratoire d’instrumentation du MIT ; ce travail était mené par une équipe comprenant Hamilton et ses collègues. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [Histoire informatique de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Cet article présente l’AGC, son logiciel de vol et le travail de Hamilton avec ses collègues. Hamilton a défendu la reconnaissance du développement logiciel comme travail d’ingénierie, tandis que l’équipe Apollo a élaboré des pratiques dans ce domaine. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. Qu'est-ce que l'Apollo Guidance Computer (AGC) ?

Le système de guidage, navigation et contrôle d’Apollo utilisait les données des capteurs et d’autres sources pour déterminer la position et la vitesse du vaisseau, puis envoyait si nécessaire des signaux de commande aux systèmes de propulsion. Les stations au sol transmettaient des commandes et des données par radio et recevaient la télémétrie du vaisseau. Pour le traitement en temps réel et le contrôle embarqué soumis à des délais stricts, un AGC se trouvait dans le module de commande comme dans le module lunaire. [Apollo News Reference de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### Contraintes matérielles et architecture unique

L'AGC est l'un des premiers ordinateurs à avoir adopté massivement les circuits intégrés (CI). Ses spécifications étaient incroyablement faibles par rapport aux normes modernes.

- **Fréquence d'horloge** : 1,024 MHz (oscillateur maître : 2,048 MHz)
- **RAM (Erasable Memory)** : 2 048 mots (chaque mot de 16 bits comprend 15 bits de données et 1 bit de parité impaire ; environ 4 Kio au total)
- **ROM (Fixed Memory)** : 36 864 mots (environ 72 kilo-octets)
- **Poids** : environ 32 kg
[caractéristiques de l’AGC et histoire informatique de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Avec ces ressources limitées, il devait effectuer simultanément des calculs de trajectoire en temps réel, le contrôle des propulseurs, le rendu de l'affichage et le traitement des entrées des astronautes.

### Mémoire à tores magnétiques tressés (Core Rope Memory) : Un code physiquement tissé

Des ouvriers qualifiés de Raytheon faisaient passer les fils à la main. Des participants au projet AGC ont rappelé que certains ingénieurs appelaient les ouvrières « Little Old Ladies ». [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

Le logiciel destiné à la mémoire fixe devait être livré plusieurs mois avant la mission afin de fabriquer et tester les cordes. Modifier un module scellé était difficile et exigeait de refaire le câblage, mais les erreurs détectées avant la fin de la fabrication pouvaient être corrigées en usine. Cette difficulté incitait donc les équipes à vérifier le logiciel tôt ; elle ne constituait pas une garantie littérale de perfection. [Historique NASA de l’informatique spatiale](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. Margaret Hamilton et le génie logiciel

Hamilton a étudié les mathématiques à Earlham College, où elle a obtenu sa licence en 1958. Elle a ensuite travaillé au MIT avec Edward Lorenz sur des logiciels de prévision météorologique, puis sur le système SAGE au Lincoln Laboratory à partir de 1961. Elle a rejoint le projet Apollo comme programmeuse en 1965, puis a dirigé l’équipe du logiciel de vol pour les missions habitées. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) et [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### Hamilton et la reconnaissance du génie logiciel

Au début du programme Apollo, le développement logiciel n’avait pas encore le même statut professionnel que l’ingénierie matérielle. Hamilton a expliqué par la suite que son équipe avait élaboré des méthodes et des outils pour les logiciels de vol en temps réel. Cette expérience a nourri sa défense de la reconnaissance du développement logiciel comme travail d’ingénierie. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Hamilton a défendu la reconnaissance du développement logiciel comme discipline d’ingénierie. Elle a expliqué avoir commencé à employer l’expression « software engineering » pour distinguer ce travail de l’ingénierie matérielle et en revendiquer la légitimité. Les méthodes et outils des logiciels de vol Apollo ont été élaborés par des équipes plus larges. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Une photographie connue montre Hamilton debout près d’une pile d’impressions du logiciel Apollo. Elle donne un aperçu de la documentation liée au développement du logiciel de vol.

***

## 4. Vue d'ensemble du code source d'Apollo 11

Les sources du programme Comanche 055 du module de commande et du programme Luminary 099 du module lunaire ont été numérisées par l’intermédiaire de Virtual AGC et du MIT Museum, puis publiées sur GitHub. Ces transcriptions donnent un aperçu des méthodes de travail et des solutions pratiques des ingénieurs. [Dépôt du code AGC d’Apollo 11](https://github.com/chrislgarry/Apollo-11).

### Assembleur AGC et Interpreter

En plus du langage assembleur, l’AGC utilisait un langage interprétatif de niveau supérieur développé au MIT. L’Interpreter exécutait ses instructions au moyen d’enchaînements de sous-programmes élémentaires, ce qui permettait de décrire de façon compacte des opérations comme les calculs vectoriels et matriciels. Cette approche économisait de la mémoire par rapport à une implémentation directe en langage machine, mais demandait davantage de temps d’exécution. [Histoire informatique de la NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Ordonnancement avec Executive et Waitlist

Dans l’AGC, Executive et Waitlist coordonnaient différents types de travail. Executive gérait jusqu’à sept travaux en attente selon des priorités définies à l’avance et exécutait le plus prioritaire. Waitlist gérait jusqu’à six tâches programmées à court terme ; à l’heure prévue, une tâche interrompait un travail moins urgent. [Note technique AGC sur Executive et Waitlist](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### Traitement des erreurs et mécanisme de redémarrage (Fonction BAILOUT)

En cas de surcharge, le mécanisme de redémarrage réinitialisait l’ordinateur puis relançait certains programmes à des points de reprise définis dans leur exécution. Les fonctions essentielles pouvaient ainsi continuer sans relancer les tâches à l’origine de la surcharge.

Source : [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Alarmes de programme d’Apollo 11 : 1202 et 1201

Pendant la descente finale, l’AGC a affiché l’alarme de programme 1202, puis la 1201. Toutes deux signalaient que l’Executive ne pouvait pas allouer la zone mémoire demandée.

### Cause des alarmes

Le mauvais réglage des sélecteurs de mode du radar de rendez-vous a conduit l’AGC à planifier à répétition des tâches portant sur des données radar qui n’étaient pas disponibles. Lorsqu’il n’est plus resté de core set libre, l’alarme 1202 s’est déclenchée. L’alarme 1201 est survenue plus tard, faute d’espace VAC pour une demande qui en nécessitait. Ces alarmes ne correspondaient pas à une mesure d’utilisation du processeur.

### Redémarrage et réaction de l’équipage

À chaque alarme, l’AGC a redémarré et s’est réinitialisé, puis a repris certains programmes à des points de reprise définis. Il n’a pas relancé les tâches radar à l’origine du problème. Jack Garman, qui avait préparé une liste de codes d’alarme, a reconnu le 1202 et conseillé de poursuivre la descente ; Steve Bales a donné le « Go ». [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "Radar de rendez-vous"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "Redémarrage"
    participant D as "Guidage et affichage de l’équipage"

    R->>A: "Le réglage répète des tâches de données radar"
    A->>E: "Les demandes occupent les core sets jusqu’à épuisement"
    E->>A: "Aucun core set libre : alarme 1202"
    E->>A: "Demande VAC ultérieure sans espace : alarme 1201"
    A->>S: "Redémarrer et réinitialiser l’AGC"
    S->>D: "Reprendre certains programmes, sans relancer les tâches radar en cause"
    D->>A: "Reprendre le guidage et l’affichage équipage"
```

## 6. L'impact sur le développement logiciel moderne

Le code d'Apollo 11 nous a laissé bien plus que le simple fait que nous sommes allés sur la Lune.

### Précurseur du traitement asynchrone et de la conception de sécurité intégrée (fail-safe)

Dans un communiqué de 2003, la NASA a présenté les logiciels asynchrones, l’ordonnancement par priorité, les tests de bout en bout et la participation humaine aux décisions mis en œuvre par l’équipe de Hamilton comme des bases de la conception moderne de logiciels fiables. Ces exemples illustrent la gestion du travail sous contrainte de ressources, sans établir de filiation directe avec tous les systèmes actuels. [Communiqué de la NASA](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### L'open source et la réaction de la communauté

Le code était déjà en ligne avant que le dépôt GitHub de Chris Garry attire davantage l’attention en 2016. Les fichiers comportent des noms et commentaires humoristiques, dont BURN_BABY_BURN et une citation de Shakespeare. [FAQ de Virtual AGC](https://www.ibiblio.org/apollo/faq.html) et [dépôt Apollo 11](https://github.com/chrislgarry/Apollo-11).

***

## 7. Conclusion : le travail et l’héritage de Hamilton

Hamilton a dirigé l’équipe qui a développé le logiciel de vol embarqué d’Apollo et a défendu la reconnaissance du développement logiciel comme travail d’ingénierie. De nombreux ingénieurs et chercheurs ont contribué aux méthodes d’Apollo et à l’évolution du génie logiciel. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

En 2016, le président Barack Obama lui a décerné la Médaille présidentielle de la Liberté, la plus haute distinction civile des États-Unis. [Annonce de la Maison-Blanche](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

L’AGC d’Apollo 11 disposait de 36 864 mots de mémoire fixe et de 2 048 mots de mémoire effaçable. L’histoire de la conception et des essais du logiciel de vol sous ces contraintes montre la collaboration de Hamilton, de ses collègues et de nombreuses autres personnes au service des opérations en temps réel. [Caractéristiques de l’AGC selon la NASA](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)

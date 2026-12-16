---
title: "Sécurité et fonctionnement des ascenseurs : traction, freinage, commande de groupe et grande vitesse"
description: "De la démonstration du dispositif de sécurité d’Otis en 1854 aux contrepoids, à la détection de survitesse, à la commande de groupe et aux défis des ascenseurs rapides."
date: 2026-10-12T00:00:00+09:00
image: "eyecatch.jpg"
slug: "elevator-safety-engineering-traction-control-skyscraper-guide"
categories:
  - "mechanical-engineering"
  - "urban-technology"
  - "control-systems"
tags:
  - "elevator"
  - "skyscraper"
  - "safety-engineering"
  - "traction-machine"
  - "control-engineering"
  - "fluid-dynamics"
math: true
---

## Introduction : comment les ascenseurs gèrent les risques

Les ascenseurs du quotidien associent des fonctions mécaniques, électriques et de commande à des inspections et à une maintenance régulières afin de gérer les risques. La construction de la cabine et sa ventilation varient selon l’équipement et l’installation.

Les moyens de suspension, les freins de la machine, la détection de survitesse, le parachute et la protection des extrémités de course remplissent des fonctions distinctes. Aucune machine ne peut garantir l’absence de défaillance : la sécurité dépend d’une conception, d’une installation, d’inspections et d’une maintenance adaptées, ainsi que des règles applicables.

Comparer les accidents d’ascenseur à ceux d’autres modes de transport exige des définitions, des périodes, des juridictions et des données d’exposition cohérentes. Cet article évite les classements et les probabilités sans fondement et présente le rôle et les limites des dispositifs de protection.

Les dispositifs de sécurité ont contribué à rendre les ascenseurs de passagers pratiques, mais le développement des immeubles élevés a également dépendu des progrès des structures, de l’alimentation, de la commande et de la protection incendie, ainsi que de l’évolution des règles. Les sections suivantes présentent les ascenseurs à traction, l’entraînement par adhérence, le freinage, la protection contre la survitesse, la commande de groupe et les défis associés aux grandes vitesses. Les valeurs et les configurations varient selon le produit, le bâtiment et la juridiction. Pour concevoir une installation ou prendre une décision de sécurité, consultez la documentation du fabricant et les exigences locales applicables.

```mermaid
flowchart TD
    subgraph ElevatorStructure["Architecture mécanique de base d’un ascenseur à traction"]
        direction TB
        MachineRoom["Local des machines ou tête de gaine<br/>Moteur synchrone à aimants permanents (PMSM) et frein"]
        TractionSheave["Poulie de traction"]
        Governor["Limiteur de vitesse (si présent)"]
        MachineRoom --> TractionSheave
        MachineRoom -.-> Governor
        TractionSheave -->|Moyens de suspension (configuration variable)| Car["Châssis et cabine passagers<br/>Opérateur de porte"]
        TractionSheave -->|Côté contrepoids| CWT["Châssis du contrepoids<br/>Masse de la cabine plus une fraction de la charge nominale selon la conception"]
        Governor -.->|Câble ou mécanisme du limiteur| SafetyGear["Parachute<br/>Freinage sur les rails de guidage"]
        SafetyGear -.-> Car
        GuideRail["Rails de guidage"]
        Car --- GuideRail
        CWT --- GuideRail
        Buffer["Amortisseurs en fond de fosse"]
        Car -.->|Marge de dépassement inférieure| Buffer
        CWT -.->|Marge de dépassement inférieure| Buffer
    end
```

---

## Chapitre 1 : le dispositif de sécurité d’Elisha Otis et l’histoire des ascenseurs

### 1.1 La démonstration de 1854 au Crystal Palace

Elisha Graves Otis conçut un dispositif destiné à arrêter une plateforme de levage sur ses rails de guidage en cas de défaillance du câble de levage. La Bibliothèque du Congrès des États-Unis et le Smithsonian situent la démonstration publique d’Otis à l’exposition du Crystal Palace de New York en 1854 ([Bibliothèque du Congrès](https://www.loc.gov/item/today-in-history/september-20/), [National Academies](https://www.nationalacademies.org/read/24906/chapter/19)). L’exposition ouvrit pour la première fois en 1853 ; cette date ne doit pas être confondue avec celle de la démonstration.

Les récits de la démonstration indiquent qu’Otis monta sur la plateforme et demanda que l’on coupe son câble de levage. Son premier dispositif utilisait la variation de la tension du câble pour déclencher le mécanisme. Sa conception et ses conditions de fonctionnement différaient de celles des limiteurs de vitesse et des parachutes modernes.

### 1.2 Fonctionnement du premier dispositif de sécurité

Selon National Academies, le dispositif initial d’Otis comprenait un ressort à lames maintenu fléchi par la tension du câble de levage. Lorsque le câble perdait sa tension, le ressort reprenait sa forme et des pièces à ses extrémités s’engageaient dans des encoches des rails de guidage. Ce mécanisme historique était conçu pour les plateformes de levage de son époque ; il ne décrit pas l’ensemble des systèmes de protection actuels.

Les ascenseurs modernes combinent des appareils aux rôles différents : freins de machine, détection de survitesse, circuits de sécurité, parachute et protection des extrémités de course. Leur configuration et leur interaction varient selon le produit et les règles applicables.

## Chapitre 2 : mécanique des ascenseurs à traction

La traction est largement utilisée dans les ascenseurs de passagers, en particulier dans les bâtiments élevés, même si les systèmes et les usages diffèrent. Dans un ascenseur à traction, le moteur déplace la cabine et le contrepoids au moyen des organes de suspension passant sur une poulie de traction. Le contrepoids réduit la différence de charge gravitationnelle, mais l’entraînement doit aussi gérer ce déséquilibre, l’accélération, les frottements et les autres charges du système.

### 2.1 Contrepoids et équilibre des charges

À titre d’analogie simplifiée, considérons deux masses suspendues de part et d’autre d’une poulie. Le contrepoids compense une partie de la charge de la cabine et réduit la différence gravitationnelle que l’entraînement doit gérer.

La masse du contrepoids $M_{\text{cwt}}$ n’est généralement pas égale à celle de la cabine vide $M_{\text{car}}$. La charge de passagers variant, certains fabricants donnent comme exemple un contrepoids égal à la masse de la cabine augmentée d’une fraction de la charge nominale (souvent autour de 40 à 50 %). Ce facteur d’équilibrage ($\alpha$) dépend du produit et n’est pas universel :

$$M_{\text{cwt}} = M_{\text{car}} + \alpha \cdot Q \quad (\alpha \approx 0.40 \sim 0.50)$$

```
[Exemple simplifié de répartition des charges]
1. Cabine vide : le contrepoids peut être plus lourd.
2. Charge d’équilibre de conception : les masses peuvent être égales dans cet exemple simplifié.
3. Cabine à pleine charge : la cabine peut être plus lourde.
```

La dimension du contrepoids dépend de la charge nominale et de la conception du produit. La plage ci-dessus est un exemple, pas une règle universelle. La charge réelle de l’entraînement dépend aussi de la charge de passagers, du sens de déplacement, de l’accélération, de la masse des câbles, des frottements et des équipements auxiliaires.

Le contrepoids réduit le déséquilibre gravitationnel entre lui-même et la cabine, mais ne supprime pas la charge du moteur. La puissance requise dépend des masses, de la vitesse, de l’accélération, du rendement et des frottements de l’installation.

Selon la charge et le sens de déplacement, l’entraînement peut fonctionner en mode régénératif. L’énergie récupérée peut être utilisée dans l’installation ou renvoyée par l’intermédiaire de l’équipement de conversion électrique. La présence et les effets de la régénération dépendent de l’équipement et de l’installation électrique du bâtiment.

### 2.2 Équation de frottement d’Euler et poulies de traction

Les câbles de suspension en acier ne sont pas boulonnés à la poulie motrice : ils reposent dans les gorges de son pourtour. Le frottement entre les câbles et la poulie transmet le mouvement sans glissement dans les conditions de fonctionnement prévues.

La relation qui décrit ce phénomène est l’**équation de frottement d’Euler**, également appelée équation du cabestan. Pour un câble enroulé sur une poulie selon un angle de contact $\theta$ (en radians), la limite idéalisée du rapport entre la tension du brin tendu ($T_1$) et celle du brin mou ($T_2$), avant le début du glissement, s’écrit :

$$\frac{T_1}{T_2} \le e^{\mu' \theta}$$

Ici, $e$ est la base du logarithme naturel (environ 2,718), $\theta$ est l’angle de contact et $\mu'$ le **coefficient de frottement apparent ou effectif**, qui tient compte de la géométrie de la gorge. Le frottement dépend des matériaux, de la lubrification, de l’état des surfaces et des conditions de contact ; il n’existe donc pas de coefficient unique pour tous les ascenseurs. Les gorges sont conçues en tenant compte à la fois de l’adhérence et de l’usure.

```
[Exemples de profils de gorge]
1. Gorge arrondie : le câble repose sur un profil courbe ; le contact et l’usure dépendent de la conception et des matériaux.
2. Gorge à fond évidé (undercut) : le fond est creusé afin que le câble porte sur les côtés.
3. Gorge en V : l’effet de coin dépend de la géométrie de contact et de la conception.
```

La géométrie des gorges influe sur l’adhérence, mais le coefficient effectif et le rapport limite des tensions dépendent de la gorge, du câble ou de la courroie, de l’usure, de la contamination, de l’angle d’enroulement et des conditions d’exploitation. Les valeurs admissibles doivent respecter la conception, la certification et les spécifications du fabricant. L’équation idéale ne suffit pas, à elle seule, à certifier l’absence de glissement lors d’un freinage d’urgence.

### 2.3 Organes de suspension et facteurs de sécurité

Les ascenseurs de passagers utilisent plusieurs câbles en acier ou d’autres organes de suspension homologués, choisis selon l’équipement, la charge, la vitesse, la disposition et les règles applicables. Le nombre de câbles n’est pas universel.

Le facteur de sécurité d’un câble de suspension est défini pour des conditions de charge spécifiées. Il ne signifie pas qu’un seul câble restant pourrait soutenir en toute sécurité une cabine à pleine charge. Le nombre et le diamètre minimaux, les facteurs de sécurité et les règles d’inspection diffèrent selon la juridiction et la conception. Les concepteurs et les responsables de maintenance doivent suivre les règles applicables et les instructions du fabricant.

Plusieurs organes de suspension apportent une redondance, mais ne rendent pas impossible une défaillance simultanée. Les dispositifs d’égalisation de tension et les procédures d’inspection varient également selon l’installation. D’autres dispositifs répondent à des situations telles que la survitesse, décrite dans le chapitre suivant.

---

## Chapitre 3 : dispositifs de protection des ascenseurs

Le mouvement de la cabine après une défaillance de la suspension dépend du type de défaut, de la conception du système et de l’état des dispositifs de protection. Aucun appareil ni aucune combinaison ne garantit une protection contre tous les scénarios de panne.

```mermaid
flowchart TD
    subgraph SafetyCascade["Fonctions de protection de l’ascenseur (configuration variable)"]
        Normal["Fonctionnement normal"] -->|Détection d’une anomalie| Abnormal["Détection d’une vitesse ou condition spécifiée"]
        Abnormal --> Monitor["Un dispositif de surveillance détecte le seuil défini"]
        Monitor --> Response["La commande ou le circuit de sécurité lance la réponse prévue"]
        Response --> Brake{"Le frein de machine a-t-il arrêté la cabine ?"}
        Brake -->|Décélération normale| Stop["Arrêt maîtrisé"]
        Brake -->|Une autre condition de protection est atteinte| Governor["Le limiteur ou un autre dispositif agit selon son réglage"]
        Governor --> Gear["Un câble ou un mécanisme déclenche le parachute (selon la conception)"]
        Gear --> Rail["Le parachute applique une force de freinage aux rails"]
        Rail --> Result["Le résultat dépend de la vitesse, de la charge et de l’équipement"]
    end
```

### 3.1 Frein de machine et comportement en cas de coupure électrique

Le frein mécanique de la machine contribue à arrêter et à maintenir la cabine. Dans de nombreuses conceptions, des ressorts appliquent l’effort de freinage et l’alimentation électrique libère le frein, mais la configuration, la commande et les conditions de fonctionnement dépendent du produit et des règles applicables.

Appliquer le frein lors d’une coupure d’alimentation est un exemple de conception qui tend vers un état sûr en cas de panne. Cela ne signifie pas que le frein seul puisse répondre à tout défaut, toute charge ou toute vitesse. La distance d’arrêt et la capacité de maintien dépendent de la conception de l’équipement, de la charge et de son état de maintenance.

### 3.2 Limiteur et détection de survitesse

Le limiteur surveille la vitesse de la cabine et déclenche un circuit de sécurité ou le parachute lorsque la condition de survitesse spécifiée est atteinte. Certains limiteurs mécaniques utilisent un câble ou un mécanisme indépendant relié à la cabine.

La méthode de détection, la vitesse de déclenchement et la séquence d’arrêt varient selon l’équipement et les règles applicables. Des mécanismes centrifuges peuvent être associés à une détection électrique de survitesse. Le limiteur n’empêche pas, à lui seul, tous les scénarios de chute ou de panne ; il fonctionne avec d’autres freins et dispositifs de protection.

### 3.3 Parachute

Lorsque le limiteur détecte la survitesse spécifiée, son câble ou son mécanisme peut déclencher le parachute de la cabine. Celui-ci applique une force de freinage aux rails de guidage pour ralentir puis arrêter la cabine.

Les parachutes présentent des caractéristiques de vitesse d’actionnement et de décélération différentes. Leur désignation, leurs limites de vitesse et les conditions d’essai varient selon les règles, la juridiction et le produit. Leur choix et leur inspection doivent respecter les spécifications des appareils certifiés et les exigences applicables.

Les performances d’arrêt sont évaluées au moyen d’essais de sécurité spécifiés, mais le dispositif ne garantit pas l’absence de blessures. La distance d’arrêt et les effets sur les passagers dépendent de la vitesse, de la charge, de l’équipement et de son entretien.

### 3.4 Amortisseurs en fond de fosse

Les amortisseurs en fond de fosse sont prévus pour certaines situations de dépassement de course lorsque la cabine ou le contrepoids atteint le bas de la gaine. Ce sont des dispositifs de protection en fin de course, et non des freins d’arrêt normal ni une garantie contre les blessures. Il existe notamment des amortisseurs à ressort et à huile ; leur choix dépend de l’équipement, de la vitesse nominale, de l’installation et des règles applicables.

Dans un bilan énergétique simplifié d’un amortisseur hydraulique, le travail absorbé sur une course $S$ peut s’écrire :

$$E_k = \frac{1}{2} M v^2 = \int_0^S F_{\text{hydraulic}}(x) \, dx$$

L’amortisseur absorbe de l’énergie sur une course spécifiée et dans des conditions d’essai définies. Sa présence ne garantit pas un arrêt sans blessure ; le résultat dépend de la vitesse et de la charge de la cabine, de l’équipement et de l’installation.

---

## Chapitre 4 : commande de groupe et saisie de la destination

Dans les bâtiments équipés de plusieurs ascenseurs, la commande de groupe répartit les appels entre les cabines. Les algorithmes et les méthodes d’optimisation varient selon le système.

```mermaid
flowchart LR
    subgraph ControlEvolution["Évolution générale des commandes de groupe"]
        Gen1["Premiers systèmes<br/>Opérateur et commandes en cabine"] --> Gen2["Logique à relais<br/>Certaines répartitions par zones"]
        Gen2 --> Gen3["Commande par microprocesseur"]
        Gen3 --> Gen4["Saisie de la destination"]
        Gen4 --> Gen5["Systèmes récents<br/>Commande de groupe propre au produit"]
    end
```

### 4.1 Exemple de fonction d’évaluation pour la commande de groupe

Dans un bâtiment comportant plusieurs cabines, il faut répartir les appels provenant de différents étages. Le choix approprié dépend de la position actuelle des cabines, du flux de passagers et des objectifs du système.

Une attribution simple à la cabine la plus proche peut, dans certaines configurations de trafic, concentrer plusieurs cabines dans la même zone. L’effet et les moyens de l’atténuer dépendent du bâtiment et du contrôleur.

La fonction de coût multiobjectif simplifiée ci-dessous illustre une façon de raisonner sur cette attribution :

$$J(k) = w_1 T_{\text{wait}}(k) + w_2 T_{\text{ride}}(k) + w_3 P_{\text{long}}(k) + w_4 E_{\text{energy}}(k), \qquad k^* = \arg\min_k J(k)$$

Où :
- $T_{\text{wait}}(k)$ : temps d’attente prévu si la cabine $k$ est attribuée
- $T_{\text{ride}}(k)$ : temps de trajet supplémentaire imposé aux passagers déjà présents dans la cabine $k$
- $P_{\text{long}}(k)$ : terme illustratif représentant le risque d’une attente prolongée
- $E_{\text{energy}}(k)$ : énergie associée au déplacement
- $w_1, w_2, w_3, w_4$ : coefficients de pondération susceptibles de refléter les objectifs et les conditions de trafic

Cette fonction est un exemple schématique qui prend en compte l’attente, le temps de trajet, le risque d’attente prolongée et l’énergie. Les fonctions objectif, les pondérations et les algorithmes d’optimisation réels varient selon le fabricant, l’installation et les conditions de trafic ; l’emploi d’une méthode d’IA particulière n’est pas systématique.

### 4.2 Systèmes de saisie de la destination

Certains bâtiments utilisent un système de saisie de la destination. Les passagers indiquent leur étage avant de monter et le contrôleur peut attribuer une même cabine aux personnes qui se rendent aux mêmes étages ou à des étages proches.

Le contrôleur reçoit ainsi les destinations plus tôt que dans une configuration classique où l’étage est sélectionné après la montée. Les effets sur l’attente, le temps de trajet et la capacité de transport dépendent de la hauteur du bâtiment, de la demande, du nombre de cabines, de la configuration du système et de la méthode de comparaison ; aucun pourcentage d’amélioration universel ne peut en être déduit.

```mermaid
flowchart TD
    Passenger["Le passager saisit sa destination"] --> Controller["Le contrôleur tient compte des appels et de l’état des cabines"]
    Controller --> Assignment["Le système attribue une cabine"]
    Assignment --> Board["Le passager monte dans la cabine attribuée"]
    Board --> Outcome["Arrêts et attente dépendent du système et du trafic"]
```

---

## Chapitre 5 : défis techniques des ascenseurs rapides

Les installations à grande vitesse doivent tenir compte de la vitesse, de la capacité de transport, du confort, de la configuration de l’équipement et des conditions d’exploitation.

| Bâtiment (ville) | Année d’achèvement | Vitesse nominale maximale | Vitesse (km/h) | Course verticale |
| :--- | :--- | :--- | :--- | :--- |
| **Sunshine 60 (Tokyo)** | 1978 | 600 m/min | 36,0 km/h | Environ 240 m |
| **Yokohama Landmark Tower (Yokohama)** | 1993 | 750 m/min | 45,0 km/h | Environ 290 m |
| **Taipei 101 (Taipei)** | 2004 | 1 010 m/min | 60,6 km/h | Environ 382 m |
| **Shanghai Tower (Shanghai)** | 2016 | 1 230 m/min | 73,8 km/h | Environ 578 m |
| **Guangzhou CTF Finance Centre (Guangzhou)** | 2019 | 1 260 m/min | 75,6 km/h | Environ 500 m |

Le tableau présente des exemples d’installations dans des bâtiments et des conditions différents. En 2019, Hitachi a indiqué qu’un ascenseur installé au Guangzhou CTF Finance Centre avait une vitesse nominale de 1 260 m/min (21 m/s, soit 75,6 km/h). Il s’agit de la valeur d’une installation particulière, pas d’une vitesse habituelle ni d’une affirmation sur le record mondial actuel ([Hitachi](https://www.hitachi.com/en/press/articles/2019/09/0927/)).

### 5.1 Effet piston et résistance aérodynamique

Lorsqu’une cabine se déplace rapidement dans une gaine, elle déplace l’air situé entre elle et les parois. Les variations de pression et la résistance aérodynamique qui en résultent dépendent de la géométrie de la cabine et de la gaine, de la ventilation et de la vitesse. Ce phénomène est aussi appelé **effet piston**.

Une expression simplifiée de la force de traînée aérodynamique est :

$$F_{\text{aero}} = \frac{1}{2} C_d \cdot \rho_{\text{air}} \cdot A_{\text{frontal}} \cdot v^2$$

Les ascenseurs rapides gèrent la résistance de l’air, le bruit et les vibrations par la conception de la cabine et de la gaine, la ventilation ou le contrôle de pression et les systèmes de guidage. Les solutions concrètes, notamment les carénages profilés, varient selon le produit ; tous les ascenseurs rapides n’ont pas la même configuration.

```mermaid
flowchart TD
    subgraph HighSpeed["Paramètres de conception des ascenseurs rapides (selon le produit)"]
        Aero["Aérodynamique et gestion de la pression"]
        Shape["Géométrie de la cabine et de la gaine"]
        Vent["Ventilation et circulation de l’air"]
        Pressure["Contrôle de pression (si présent)"]
        Vibration["Gestion des vibrations"]
        Guide["Guidage ou galets (selon la conception)"]
        Aero --- Shape
        Aero --- Vent
        Aero --- Pressure
        Vibration --- Guide
    end
```

### 5.2 Gestion des variations de pression pendant le trajet

Dans un bâtiment élevé, un déplacement vertical rapide peut créer une différence de pression entre la cabine et son environnement et contribuer à une gêne dans les oreilles. Cette différence dépend de l’altitude, du temps de trajet, de la ventilation de la cabine et de son étanchéité.

Certains ascenseurs rapides utilisent une cabine étanche ou un contrôle de pression pour réduire l’inconfort. La conception et la plage de régulation dépendent du produit et ne garantissent pas l’absence de symptômes. La sensibilité aux variations de pression diffère également d’une personne à l’autre.

### 5.3 Réduction des vibrations

À grande vitesse, l’état des rails, la circulation de l’air dans la gaine et la structure de la cabine peuvent influer sur le confort.

Certains ascenseurs rapides utilisent des systèmes actifs de guidage ou des galets pour réduire les vibrations. Les résultats dépendent de l’alignement des rails, de l’écoulement de l’air, de la structure de la cabine, de la vitesse et du réglage. Des anecdotes, comme celle d’une pièce de monnaie qui resterait sur la tranche, ne constituent pas une garantie générale de performance.

---

## Chapitre 6 : développements actuels et concepts d’avenir

Des systèmes sans câble comportant plusieurs cabines sont également à l’étude, en parallèle des ascenseurs classiques à câbles.

### 6.1 Ascenseurs sans local des machines (MRL)

Dans une installation sans local des machines (MRL), une partie des équipements d’entraînement et de commande est placée dans la gaine ou à proximité, plutôt que dans une salle séparée. La disposition, la capacité, la vitesse, la course et l’espace requis dépendent du produit et de l’installation. MRL ne signifie pas que tous les équipements de toiture disparaissent.

### 6.2 MULTI : concept de plusieurs cabines sans câble

Dans les systèmes classiques à câbles, l’exploitation est généralement organisée autour d’une cabine par gaine. MULTI est un concept de développement différent, conçu pour faire circuler plusieurs cabines sans câble.

TK Elevator a présenté MULTI comme un système sans câble utilisant des moteurs linéaires pour déplacer plusieurs cabines. Les documents publics décrivent des installations de développement et d’essai ; il faut distinguer ce concept d’un système largement installé dans les bâtiments courants.

```mermaid
flowchart LR
    subgraph MultiSystem["Concept d’ascenseur circulant sans câble MULTI"]
        direction TB
        Shaft1["Gaine verticale montante"] --> Top["Transfert supérieur"]
        Top --> Shaft2["Gaine verticale descendante"]
        Shaft2 --> Bottom["Transfert inférieur"]
        Bottom --> Shaft1
    end
```

TK Elevator a décrit MULTI comme un concept faisant circuler plusieurs cabines sans câble, avec des transferts horizontaux en plus du déplacement vertical. Les descriptions publiques et les installations d’essai ne prouvent pas un déploiement commercial généralisé ; le schéma illustre le concept annoncé.

### 6.3 Concept d’ascenseur spatial

Un ascenseur spatial terrestre reste un concept de recherche qui suppose un câble ou un ruban allant de la surface au-delà de l’orbite géostationnaire, des véhicules grimpeurs et la résolution de difficultés opérationnelles et environnementales. Les nanotubes de carbone et d’autres matériaux ont été étudiés comme candidats, mais aucun ruban présentant la résistance et la qualité requises n’a été fabriqué à une longueur et à une échelle pratiques. Les coûts de construction et le prix du transport de charge ne font pas l’objet d’estimations établies.

---

## Conclusion : ascenseurs, sécurité et environnement bâti

Les ascenseurs associent des systèmes mécaniques, électriques et de commande pour transporter des personnes et des marchandises dans les bâtiments. Leur développement s’appuie sur de nombreuses avancées, notamment en matière de suspension, de traction, de freinage et de commande automatique.

Les ascenseurs permettent l’usage de bâtiments élevés, mais la forme des villes dépend aussi des transports, de l’utilisation des sols, de la construction, de l’énergie et des politiques publiques. Une exploitation sûre exige une conception et une installation adaptées, des inspections, une maintenance et le respect des exigences applicables à chaque installation. Les dispositifs de protection réduisent les risques dans des conditions spécifiées ; ils ne rendent ni les défaillances ni les blessures impossibles.

## Références

- [Bibliothèque du Congrès : démonstration d’Otis au Crystal Palace en mai 1854](https://www.loc.gov/item/today-in-history/september-20/)
- [National Academies : histoire et mécanisme du dispositif de sécurité d’Otis](https://www.nationalacademies.org/read/24906/chapter/19)
- [Smithsonian : premiers ascenseurs et démonstration d’Otis en 1854](https://www.govinfo.gov/content/pkg/GOVPUB-SI-PURL-gpo20744/pdf/GOVPUB-SI-PURL-gpo20744.pdf)
- [Otis : systèmes de sécurité des ascenseurs de grande hauteur](https://www.otis.com/tools-resources/high-rise-safety-systems)
- [TK Elevator : contrepoids](https://www.tkelevator.com/us/tools/classroom-on-demand/counterweights.html)
- [ASME : code de sécurité A17.1 pour les ascenseurs et escaliers mécaniques](https://www.asme.org/codes-standards/find-codes-standards/safety-code-for-elevators-and-escalators/2022)
- [Hitachi : vitesse nominale de 1 260 m/min au Guangzhou CTF](https://www.hitachi.com/en/press/articles/2019/09/0927/)
- [Toshiba : régulation de pression dans les ascenseurs ultrarapides](https://www.toshiba-elevator.co.jp/elv/infoeng/technology/fastest/tec02.html)
- [TK Elevator : annonce du système MULTI](https://www.tkelevator.com/global-en/newsroom/press-releases/thyssenkrupp-makes-the-future-a-reality-inauguration-of-the-worlds-first-rope-less-horizontal-vertical-elevator-system-multi-119755.html)
- [NASA NTRS : technologies critiques pour les futurs systèmes d’ascenseur spatial](https://ntrs.nasa.gov/citations/20060000015)
- [J-STAGE : commande de groupe avec saisie anticipée de la destination](https://www.jstage.jst.go.jp/article/ieejeiss/124/7/124_7_1471/_article/-char/en)

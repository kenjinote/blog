---
title: "Histoire de Windows : de MS-DOS à l’architecture NT"
description: "L’évolution de Windows, de la ligne de commande à un système moderne fondé sur NT"
slug: "history-of-windows"
date: "2026-09-23T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "windows"
    - "microsoft"
    - "os"
    - "history"
---

Windows a profondément marqué l’informatique personnelle. Il est utilisé dans le monde entier pour les tâches de bureau, les jeux sur PC et le développement logiciel. Cet article retrace son évolution, de la ligne de commande aux interfaces graphiques et à l’architecture NT qui constitue le socle des versions modernes.

## 1. Les débuts : MS-DOS et la naissance de Windows

Pour comprendre Windows, il faut commencer par MS-DOS. Au début des années 1980, on utilisait généralement un ordinateur personnel en saisissant des commandes au clavier dans une interface en mode caractère (CUI). IBM a demandé à Microsoft de fournir un système d’exploitation pour l’IBM PC. Microsoft a obtenu une licence pour 86-DOS, développé par Seattle Computer Products, puis a travaillé avec IBM pour l’adapter en PC DOS 1.0. Microsoft a ensuite acquis les droits du système et l’a proposé sous le nom MS-DOS aux fabricants de PC compatibles IBM. Avec la diffusion de ces machines, MS-DOS est devenu un système d’exploitation largement utilisé sur PC.

L’Apple Lisa (1983) et le Macintosh (1984) ont montré le potentiel des interfaces graphiques à la souris sur les ordinateurs personnels. Microsoft avait déjà annoncé Windows en 1983 : la concurrence autour des interfaces graphiques a donc commencé avant l’arrivée du Macintosh sur le marché.

### Windows 1.0 (1985)

Lancé en 1985, Windows 1.0 était un environnement d’exploitation graphique fonctionnant sous MS-DOS. Les fenêtres ne pouvaient pas se chevaucher et étaient disposées côte à côte. Il proposait une interface pilotée à la souris et un multitâche limité pour les programmes MS-DOS existants, mais ses capacités restaient modestes par rapport aux versions ultérieures.

### Windows 2.0 (1987) et Windows 3.0 (1990)

Windows 2.0 a permis de superposer les fenêtres et a amélioré l’interface graphique. Excel pour Windows est apparu en 1987, puis Word pour Windows en 1989. Ces applications ont contribué à l’usage de Windows pour les tâches professionnelles.

Sorti en 1990, Windows 3.0 prenait en charge les graphismes VGA et proposait une interface plus aboutie. Le Computer History Museum le décrit comme la première version de Windows à connaître un succès commercial. Sa diffusion a contribué à faire de Windows un environnement graphique répandu sur PC.

### Windows 3.1 (1992)

Windows 3.1 a introduit la prise en charge des polices TrueType. Au Japon, l’arrivée de DOS/V et la diffusion de Windows ont accompagné une évolution plus large vers des plateformes communes. Le marché national, où la série PC-9800 de NEC reposait sur des spécifications propriétaires et occupait une place importante, a lui aussi commencé à changer.

## 2. Une révolution : Windows 95 et l’aube d’Internet

L’année 1995 reste l’une des plus marquantes de l’histoire de l’informatique. Windows 95 en a été l’un des grands symboles.

### Une interface entièrement nouvelle

Windows 95 a remplacé Program Manager et File Manager par des éléments encore familiers aujourd’hui : le bouton Démarrer, la barre des tâches et le bureau. Ils ont facilité le lancement d’applications et la gestion de fichiers, même pour les débutants.

### Plug and Play et transition vers le 32 bits

Windows 95 a étendu la prise en charge de Plug and Play (PnP), qui visait à détecter les appareils compatibles, à configurer leurs ressources et à charger automatiquement les pilotes disponibles. L’ajout de périphériques pris en charge s’en trouvait simplifié, mais dépendait de matériel compatible et de pilotes adaptés. Windows 95 a également renforcé la prise en charge du 32 bits et fourni le multitâche préemptif aux applications 32 bits. La compatibilité avec les applications 16 bits a été conservée : tous les programmes ne fonctionnaient donc pas selon le même modèle.

### Connexion à Internet

Internet Explorer 1 était fourni avec la première version OEM de Windows 95 ; Internet Explorer 2 a suivi avec OSR1. L’intégration du navigateur a contribué à élargir l’accès au Web sur PC.

```mermaid
graph TD
    DOS["MS-DOS"] --> W95["Windows 95 (noyau 9x)"]
    W95 --> W98["Windows 98"]
    W98 --> WME["Windows Me (dernière version 9x)"]
    VMS["Concepts du système VMS"] --> NT["Windows NT (noyau NT)"]
    NT --> W2K["Windows 2000"]
    W2K --> WXP["Windows XP (convergence sur NT)"]
```

## 3. Fin de la branche 9x et essor de NT

Après le succès de Windows 95, Microsoft a développé en parallèle deux familles : la branche 9x destinée au grand public et la branche NT destinée aux entreprises.

### Windows 98 (1998) et Windows Me (2000)

Windows 98 a étendu Windows 95 avec une meilleure prise en charge de l’USB et une intégration plus poussée d’Internet, notamment avec Active Desktop. Windows Me (Millennium Edition) a ajouté des fonctions pour le grand public, telles que la restauration du système et un lecteur multimédia amélioré.

La branche 9x a conservé la compatibilité avec les logiciels existants, notamment MS-DOS et le code Windows 16 bits. Windows 95 était plus stable que Windows 3.1, mais les applications 16 bits partageaient toujours le même espace d’adressage et utilisaient le multitâche coopératif ; les applications 32 bits disposaient, elles, d’espaces d’adressage distincts et d’un ordonnancement préemptif. Des erreurs d’application ou de pilote pouvaient affecter tout le système : la stabilité restait donc un défi.

### Évolution de Windows NT

Windows NT (New Technology), lancé en 1993, reposait sur une conception différente de celle de la branche 9x. Microsoft a recruté David Cutler, qui avait travaillé sur VMS chez DEC, pour diriger le développement d’un nouveau système d’exploitation portable. Ce travail a donné naissance à Windows NT.

NT a été conçu comme un système 32 bits doté de protection mémoire, de fonctions de sécurité et de la prise en charge du multiprocesseur, avec une conception portable entre différentes plateformes matérielles. Ses exigences matérielles initiales limitaient son usage sur les PC domestiques. Windows NT 4.0 a adopté une interface proche de celle de Windows 95. En février 2000, Microsoft a rendu Windows 2000 Professional, Server et Advanced Server disponibles dans le monde entier pour les PC professionnels et les serveurs.

## 4. Une convergence historique : Windows XP et le noyau NT

En 2001, Microsoft a lancé Windows XP, une étape majeure de l’histoire du PC.

Sa principale avancée a été d’abandonner le noyau 9x et d’unifier les éditions grand public et professionnelles autour du noyau NT. Windows XP a succédé à Windows Me comme produit grand public, mais sa base technique provenait de la famille NT, comme celle de Windows 2000 ; il n’a pas hérité du noyau de Me. Les PC domestiques ont ainsi bénéficié d’une plateforme fondée sur NT.

Windows XP proposait l’interface « Luna », des fonctions multimédias enrichies et la prise en charge des appareils photo numériques et des réseaux sans fil. Le support étendu de Microsoft pour Windows XP a pris fin le 8 avril 2014.

## 5. Sécurité et modernisation : de Vista à Windows 7

Pendant que Windows XP restait très utilisé, les menaces en ligne, comme les logiciels malveillants et espions, devenaient plus sophistiquées. L’architecture de sécurité initiale de XP répondait de plus en plus difficilement à ces risques.

### Windows Vista (2006–2007)

Windows Vista a été proposé aux entreprises via les licences en volume à partir du 30 novembre 2006 ; son lancement auprès du grand public a eu lieu le 30 janvier 2007.

Windows Vista a introduit des mesures de sécurité comme le contrôle de compte d’utilisateur (UAC) et adopté l’interface translucide Aero. Certains utilisateurs ont trouvé les demandes de confirmation de l’UAC trop intrusives ; les exigences matérielles ont aussi été critiquées lorsque Vista ralentissait certains PC de l’époque. Il serait toutefois trompeur de le qualifier simplement d’échec commercial : Microsoft a indiqué que plus de 140 millions de licences Vista avaient été installées un peu plus d’un an après son lancement.

### Windows 7 (2009)

Windows 7 a remanié la barre des tâches et certains aspects de l’utilisation. Microsoft a mis en avant l’accélération du démarrage, de la reprise et de l’arrêt, ainsi qu’une meilleure gestion de l’énergie. Selon Microsoft, les ventes de licences Windows 7 ont dépassé 175 millions en juillet 2010 ; en 2011, l’entreprise a également signalé une progression de son adoption en entreprise.

## 6. Exploration du tactile : de Windows 8 à Windows 10

Dans les années 2010, les tablettes comme l’iPad d’Apple et les smartphones ont fait du tactile une nouvelle tendance informatique.

### Windows 8 (2012) et Windows 8.1 (2013)

Windows 8 cherchait à rapprocher tablettes et PC. Le bouton Démarrer a été supprimé au profit d’une interface plein écran en tuiles, alors appelée Modern UI. Certains utilisateurs habitués aux PC traditionnels ont trouvé ce changement déroutant. Windows 8.1 a rétabli le bouton Démarrer et ajusté l’expérience, mais cette conception convergente demandait toujours aux utilisateurs d’adopter de nouvelles interactions.

### Windows 10 (2015)

Après les critiques de Windows 8, Microsoft a cherché à équilibrer le bureau traditionnel et les fonctions tactiles. Windows 10 a rétabli le menu Démarrer et ajouté des outils de productivité comme les bureaux virtuels.

Windows 10 a aussi introduit « Windows as a Service ». Au lieu de publier une version majeure tous les quelques ans, Microsoft a d’abord fourni gratuitement plusieurs mises à jour fonctionnelles par an. Le support de Windows 10 Home et Pro a pris fin le 14 octobre 2025 ; certaines éditions, notamment celles à maintenance à long terme, suivent un cycle différent.

Pour les développeurs, Windows Subsystem for Linux (WSL) permet d’exécuter directement un environnement Linux sous Windows. Cette possibilité a rendu Windows plus attrayant pour le développement Web et la science des données. Voir le [guide de configuration WSL](/fr/p/wsl2-ultimate-development-setup-guide/).

## 7. Aujourd’hui : Windows 11 et l’IA

Sorti en 2021, Windows 11 a conservé la base de Windows 10 tout en remaniant largement l’interface. Le bouton Démarrer a été recentré et les angles arrondis ainsi que d’autres changements lui ont donné un aspect plus moderne.

Microsoft ajoute également des fonctions d’IA à Windows. L’application Copilot est disponible sur Windows 11, tandis que les PC Copilot+ proposent des fonctions d’IA exécutées sur l’appareil. Les fonctions disponibles varient selon l’édition, l’appareil, la région et les mises à jour ; l’intégration de l’IA à Windows continue d’évoluer.

## Conclusion

Windows a commencé comme un environnement graphique fonctionnant sur MS-DOS et est devenu, en plus de trente ans, une vaste plateforme utilisée dans le monde entier.

Le passage à la base NT a largement amélioré les problèmes d’instabilité associés à la branche 9x et unifié les éditions grand public et professionnelles. Windows continue d’évoluer avec le cloud, l’IA et son intégration avec Linux.

L’histoire de Windows reflète l’évolution des usages du PC : le système a fait évoluer ses fonctions et sa conception tout en préservant la compatibilité. Des éléments du quotidien, comme le bouton Démarrer, témoignent aussi du travail des ingénieurs face aux besoins de leur époque.

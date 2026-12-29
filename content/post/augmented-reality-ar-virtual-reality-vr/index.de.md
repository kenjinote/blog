---
title: "Rendering-Technologien für AR (Augmented Reality) und VR (Virtual Reality)"
description: "Displays und Tracking-Systeme zur Täuschung des menschlichen Gehirns."
slug: "augmented-reality-ar-virtual-reality-vr"
date: "2026-09-28T00:16:09+09:00"
categories: ["software-development", "graphics"]
tags: ["tech", "ar", "vr", "computer-graphics", "hardware"]
image: "eyecatch.jpg"
---

# Die vorderste Front der Rendering-Technologien für immersive Erlebnisse

AR (Augmented Reality, erweiterte Realität) und VR (Virtual Reality, virtuelle Realität) sind längst keine reinen Science-Fiction-Konzepte mehr. Von der Industrie über die Medizin und Unterhaltungsbranche bis hin zu unserem alltäglichen Leben verändern sie unsere Welt von Grund auf. Für ein überzeugendes Gefühl der Immersion benötigen diese Systeme eine geeignete Bilddarstellung und genaue räumliche Verfolgung. Die Qualität hängt jedoch vom Gerät, der Software und der jeweiligen Situation ab.

In diesem Artikel werden wir tief in die Kerntechnologien eintauchen, die AR und VR stützen. Dazu gehören die genaue Funktionsweise des Renderings, Technologien zur räumlichen Wahrnehmung sowie die neuesten Ansätze zur Reduzierung des Rechenaufwands.

## Die Funktionsweise der binokularen Stereoskopie (Stereo-Rendering) in der VR

Einer der wichtigsten Faktoren, durch die der Mensch dreidimensionale Räume wahrnimmt, ist die „binokulare Disparität“ (Querdisparation). Da das rechte und das linke Auge einige Zentimeter voneinander entfernt sind, betrachten sie die Welt aus jeweils leicht unterschiedlichen Blickwinkeln. Ein VR-Headset erzeugt diese binokulare Disparität künstlich, um auf einem eigentlich flachen Display ein Gefühl von Tiefe zu erzeugen.

### Die Pipeline des Stereo-Renderings

Beim Stereo-Rendering muss im Grunde dieselbe Szene zweimal gerendert werden: einmal für das linke und einmal für das rechte Auge.

```mermaid
graph TD
    A["Vorbereitung der Szenendaten"] --> B["Einstellung der Kamera für das linke Auge"]
    A --> C["Einstellung der Kamera für das rechte Auge"]
    B --> D["Rendering-Pass für das linke Auge"]
    C --> E["Rendering-Pass für das rechte Auge"]
    D --> F["Korrektur der Linsenverzerrung (Post-Processing)"]
    E --> F
    F --> G["Display-Ausgabe"]
```

Stereo-Rendering erfordert Arbeit für beide Augen, doch der zusätzliche Aufwand ist nicht immer doppelt so hoch. Single Pass Stereo und Multiview können Teile der Szenenaufbereitung oder Geometrieverarbeitung gemeinsam nutzen. Projektion und Shading enthalten weiterhin augenspezifische Arbeit. Die Einsparung hängt von Grafik-API, Engine und Szene ab; die Unterschiede beschränken sich nicht immer auf den Pixel-Shader.

## Die Bedeutung der Motion-to-Photon-Latenz und VR-Übelkeit (Motion Sickness)

Eine der kritischsten Kennzahlen im Bereich der Virtual Reality ist die sogenannte „Motion-to-Photon-Latenz“. Diese Metrik beschreibt die Verzögerungszeit von dem Moment an, in dem der Benutzer seinen Kopf bewegt, bis zu dem Zeitpunkt, an dem das diese Bewegung widerspiegelnde Bild als Licht (Photonen) auf dem Display erscheint und das Auge erreicht.

### Die Mechanismen der VR-Übelkeit (Simulatorkrankheit)

Wenn eine Diskrepanz zwischen dem vestibulären System des Menschen (dem Gleichgewichtssinn im Innenohr) und den aufgenommenen visuellen Informationen entsteht, gerät das Gehirn in Verwirrung. Dies führt zu Symptomen wie Übelkeit oder Schwindel, die allgemein als „VR-Übelkeit“ bezeichnet werden. Eine höhere Verzögerung kann Stabilität und Komfort beeinträchtigen, doch es gibt keinen einzelnen Grenzwert für alle Personen und Situationen. 20 Millisekunden werden teils als grober Entwurfsrichtwert genannt; Wahrnehmung hängt auch von Bewegung, Bildwiederholrate, Vorhersage und individuellen Faktoren ab.

Um diese Latenz zu verringern, kommen unter anderem die folgenden Technologien zum Einsatz:

- **Asynchronous Timewarp (ATW)**: Die Technik projiziert ein bereits gerendertes Bild anhand der neuesten Schätzung der Kopfrotation erneut. Das kann den visuellen Versatz bei Drehungen verringern, beseitigt aber nicht die gesamte Verzögerung; bei Bewegung oder Szenenänderungen können Bildartefakte auftreten.
- **Asynchronous Spacewarp (ASW)**: Manche Systeme nutzen Bewegungsschätzungen und vorherige Bilder, um bei niedriger Bildrate Zwischenbilder zu erzeugen. Das kann Bewegungen glätten, hängt aber von der Genauigkeit der Schätzung ab und kann Artefakte verursachen. Eine korrekte Vorhersage der Kopfposition ist nicht garantiert.

## SLAM und Environment Mapping (Umgebungskartierung) in der AR

Während die VR eine vollständig künstliche, virtuelle Welt rendert, legt die AR digitale Informationen als Overlay über die reale Welt. Dafür ist es zwingend erforderlich, dass das Gerät exakt erkennt, wo in der realen Welt es sich gerade befindet. Die Kerntechnologie, die dies ermöglicht, heißt SLAM (Simultaneous Localization and Mapping).

### Grundprinzipien von SLAM

SLAM ist eine Technologie, die es einem System ermöglicht, sich durch eine unbekannte Umgebung zu bewegen und dabei gleichzeitig seine eigene Position zu schätzen (Localization) und eine Karte dieser Umgebung zu erstellen (Mapping).

```mermaid
graph LR
    A["Sensoreingabe (Kamera, IMU, LiDAR)"] --> B["Extraktion von Merkmalen (Feature Points)"]
    B --> C["Matching und Tracking von Merkmalen"]
    C --> D["Schätzung der Eigenposition (Pose Estimation)"]
    D --> E["Aktualisierung der Umgebungskarte"]
    E -- "Feedback" --> B
```

Viele Systeme kombinieren Kamerabilder mit Beschleunigungs- und Winkelgeschwindigkeitsdaten einer inertialen Messeinheit (IMU); dieses Verfahren wird als visuell-inertiales SLAM bezeichnet. Die Sensordatenfusion unterstützt die Bewegungsschätzung, garantiert aber keine gleichbleibende Genauigkeit in jeder Umgebung. LiDAR kann zusätzliche Tiefenmessungen liefern, auch in manchen strukturarmen Szenen. Die Leistung bei Dunkelheit und auf schwierigen Oberflächen hängt jedoch von Sensor, Reichweite, Material und Software ab; eine stabile Karte ist nicht automatisch gewährleistet.

## Eye-Tracking und Foveated Rendering

Mit der Zahl der zu rendernden Pixel kann auch der Aufwand für die Pixelverarbeitung steigen; außerdem spielen Szenen- und Shader-Komplexität eine Rolle. Foveated Rendering kann die Arbeit in Bereichen reduzieren, die voraussichtlich weniger empfindlich für Details sind, hebt den Aufwand hoher Auflösungen aber nicht allgemein auf.

### Optimierung durch die Nutzung menschlicher Seh-Eigenschaften

Auf der Netzhaut liegt die Fovea centralis, in der die Sehschärfe typischerweise höher ist als im peripheren Sichtfeld. Die Detailwahrnehmung nimmt außerhalb des Blickzentrums ab, während die Peripherie weiterhin wichtig für Bewegung und Kontext bleibt. Wahrnehmungsgrenzen unterscheiden sich; ein Bereich von ein bis zwei Grad ist nur ein Näherungswert.

Foveated Rendering nutzt diesen Unterschied, indem es nahe dem Blickzentrum mehr Qualität zuweist und sie zum Rand hin reduziert. Die Abstufung kann statisch oder blickabhängig sein. Bei blickabhängiger Darstellung beeinflussen Genauigkeit und Verzögerung der Augenverfolgung, wo der hochqualitative Bereich liegt.

1. **Eye-Tracking**: Manche Headsets verwenden Kameras, darunter Infrarotkameras, um die Blickrichtung zu schätzen. Genauigkeit, Aktualisierungsrate und Reaktionszeit hängen vom Gerät und der Kalibrierung ab.
2. **Variable Rate Shading (VRS)**: Auf unterstützter Hardware kann die Shading-Rate für verschiedene Bereiche angepasst werden. Blickabhängiges Foveated Rendering kann die Augenposition zur Steuerung dieser Bereiche verwenden; VRS selbst setzt Eye-Tracking nicht grundsätzlich voraus. Wie Pixelberechnungen zusammengefasst werden, hängt von der Hardware ab.

Foveated Rendering kann den Shading-Aufwand in bestimmten Szenen und auf bestimmter Hardware deutlich senken. Die Einsparung variiert jedoch mit Inhalt, Gerät und Shading-Rate; eine unsichtbare Qualitätsminderung ist nicht garantiert.

## Fazit

Die Rendering-Technologien für AR und VR entwickeln sich durch ein enges Zusammenspiel von Hardware-Fortschritten und Software-Optimierungen stetig weiter. Die Effizienzsteigerung beim Stereo-Rendering, die extreme Reduzierung der Latenz, das hochkomplexe räumliche Verständnis durch SLAM sowie die Einsparung von Rechenleistung mittels Eye-Tracking – diese Techniken können gemeinsam zu stimmigeren AR- und VR-Erlebnissen beitragen. Die wahrgenommene Immersion hängt zusätzlich von Display, Bewegung, Inhalten und Nutzerkomfort ab.

Forschung an KI-gestütztem Neural Rendering sowie leichtere und energieeffizientere Displays könnten die Einsatzmöglichkeiten von AR und VR erweitern. Die Verbreitung hängt von technischer Reife, Kosten, Komfort, Datenschutz und konkreten Anwendungsfällen ab.

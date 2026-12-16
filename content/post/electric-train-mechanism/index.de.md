---
title: "Wie elektrische Züge funktionieren: Umwandlung von Strom in Antriebskraft"
description: "Moderne Eisenbahnen, angetrieben von Motor- und Invertertechnik."
date: 2026-10-01T21:35:52+09:00
slug: electric-train-mechanism
categories: ["technology", "infrastructure"]
tags: ["tech", "train", "engineering", "transportation"]
image: eyecatch.jpg
---

In der modernen Gesellschaft sind Züge ein unverzichtbares Transportmittel in unserem Leben. Eisenbahnen befördern täglich Millionen von Menschen und fungieren als Adern der Städte, aber dahinter verbirgt sich eine Kristallisation von extrem fortschrittlicher Ingenieurskunst und Physik. Jeder weiß, dass "Züge mit Strom fahren", aber wie genau wird die aus den Übertragungsleitungen gewonnene Energie in einen "Antrieb" umgewandelt, der in der Lage ist, eine Karosserie von Hunderten von Tonnen mit Geschwindigkeiten von über 100 Stundenkilometern anzutreiben?

Dieser Artikel befasst sich eingehend mit den technischen Mechanismen der Funktionsweise von Zügen. Wir werden die Kerntechnologien, die moderne Eisenbahnen unterstützen, im Detail erklären, vom Weg des Stroms vom Stromabnehmer zum Motor über die neueste VVVF-Inverter-Steuerungstechnologie bis hin zum umweltfreundlichen regenerativen Bremsen.

## 1. Stromversorgung und Stromabnahme: Die Rolle des Stromabnehmers

Die Energiequelle für den Betrieb eines Zuges ist von außen zugeführter Strom. In vielen Fällen wird der Strom aus einer "Oberleitung (Fahrdraht)" entnommen, die über die Gleise gespannt ist. Die entscheidende Vorrichtung, die diesen Strom in das Fahrzeug leitet, ist der "Stromabnehmer" (Pantograph).

### Kontakt zwischen Oberleitung und Stromabnehmer
Durch die Oberleitung fließt Hochspannungs-Gleichstrom oder -Wechselstrom (z. B. 1500 V DC, 20000 V AC). Der Stromabnehmer wird durch pneumatischen Druck oder Federkraft ständig mit einem bestimmten Druck gegen die Oberleitung gedrückt. Während der Fahrt reibt das Teil des Stromabnehmers, das als "Schleifleiste" bezeichnet wird, stark an der Oberleitung, aber die Schleifleiste verwendet spezielle Materialien auf Kohlenstoff- oder Metallbasis, um einen zuverlässigen elektrischen Kontakt aufrechtzuerhalten und gleichzeitig Verschleiß zu vermeiden.

Bei Hochgeschwindigkeitszügen wie dem Shinkansen tritt ein "Wellenphänomen" auf, bei dem die Oberleitung wellenförmig verläuft. Daher ist eine hohe Nachführbarkeit erforderlich, um einen "Kontaktverlust" zu verhindern, bei dem sich der Stromabnehmer von der Oberleitung trennt.

```mermaid
graph TD
    A["Umspannwerk"] -- "Hochspannungsstrom" --> B["Oberleitung (Fahrdraht)"]
    B -- "Kontakt" --> C["Stromabnehmer (Schleifleiste)"]
    C -- "Fahrzeuginterne Verkabelung" --> D["Steuergerät (Inverter, etc.)"]
    D -- "Aufbereiteter Strom" --> E["Motor (Hauptfahrmotor)"]
    E -- "Rotationskraft" --> F["Räder"]
```

## 2. Das Herz des Antriebs: AC-Motor und VVVF-Invertersteuerung

Ältere Züge (Gleichstrom-Triebwagen) steuerten die Geschwindigkeit durch Einstellen der Spannung mithilfe von Widerständen, was jedoch Nachteile wie "großer Energieverlust (Wärme)" und "schwierige Wartung der Motorbürsten" mit sich brachte. Moderne Züge verwenden "Dreiphasen-Wechselstrom-Induktionsmotoren (oder Synchronmotoren)", die effizienter und wartungsfrei sind.

Wenn der von der Oberleitung gesendete Strom jedoch Gleichstrom ist, kann er einen Wechselstrommotor nicht ohne Weiteres drehen. Hier kommt der "VVVF-Inverter (Variable Voltage Variable Frequency Inverter)" ins Spiel.

### Wie der VVVF-Inverter funktioniert
VVVF steht für "Variable Voltage, Variable Frequency" (variable Spannung, variable Frequenz). Ein Inverter (Wechselrichter) ist ein Gerät, das Gleichstrom in Wechselstrom umwandelt, aber der VVVF-Inverter kann ihn nicht nur umwandeln, sondern auch **den Spannungspegel und die Frequenz frei steuern**.

Die Drehzahl eines Wechselstrommotors ist proportional zur "Frequenz", und die von ihm erzeugte Kraft (Drehmoment) hängt vom "Verhältnis von Spannung zu Frequenz" ab. Durch langsames Drehen mit großer Kraft bei niedriger Frequenz und niedriger Spannung beim Anfahren und anschließendes Erhöhen der Frequenz und Spannung mit zunehmender Geschwindigkeit wird eine extrem sanfte und hocheffiziente Beschleunigung erreicht.

Die neuesten Inverter verwenden Leistungshalbleiter der nächsten Generation wie SiC (Siliziumkarbid) und GaN (Galliumnitrid), die den Leistungsverlust erheblich reduzieren und dazu beitragen, die Ausrüstung kleiner und leichter zu machen.

## 3. Vom Motor zu den Rädern: Kraftübertragungsmechanismus

Wenn der vom Inverter richtig gesteuerte Strom an den Motor gesendet wird, beginnt sich die rotierende Welle des Motors mit hoher Geschwindigkeit zu drehen. Selbst wenn die Drehung des Motors jedoch direkt auf die Räder übertragen wird, reicht die Kraft nicht aus und der Zug bewegt sich nicht. Hier ist ein Verzögerungsmechanismus mit "Zahnrädern" erforderlich.

Ein kleines Zahnrad (Ritzel) ist an der rotierenden Welle des Motors befestigt, und ein großes Zahnrad (Großrad) ist an der Radachse befestigt. Durch Drehen des großen Zahnrads mit dem kleinen Zahnrad nimmt die Drehzahl ab, aber das "Drehmoment (Rotationskraft)" nimmt entsprechend zu. Durch diesen Mechanismus wird die Hochgeschwindigkeitsrotation des Motors in den massiven Antrieb umgewandelt, der benötigt wird, um den schweren Zugkörper zu bewegen.

Um zu verhindern, dass die Vibrationen des Motors direkt auf die Achse übertragen werden, werden außerdem spezielle Kupplungen (flexible Kupplungen) wie "WN-Kupplungen" und "TD-Kupplungen" verwendet, die den Fahrkomfort verbessern und Geräusche reduzieren.

## 4. Technologie zum Anhalten: Regeneratives Bremsen und Druckluftbremse

Für Züge ist es das Wichtigste, nicht nur zu fahren, sondern sicher und zuverlässig anzuhalten. Moderne Züge halten hauptsächlich an, indem sie zwei Arten von Bremsen koordinieren.

### Regeneratives Bremsen (Elektrische Bremse)

Beim Bremsen arbeitet der Fahrmotor als Generator. Sein elektromagnetisches Gegenmoment bremst den Zug und wandelt Bewegungsenergie in elektrische Energie um. Diese kann in das Netz zurückgespeist und genutzt werden, wenn das Netz sie aufnehmen kann; andernfalls wird sie möglicherweise in Widerständen in Wärme umgewandelt oder durch Reibungsbremsen ergänzt. Die Energieeinsparung hängt vom Zug und Betrieb ab.

### Druckluftbremse (Reibungsbremse)

Reibungsbremsen verzögern den Zug, indem Bremsbeläge oder -klötze gegen Räder oder Bremsscheiben gedrückt werden. Manche Züge verwenden pneumatische oder elektropneumatische Bremsen; die Ausrüstung ist jedoch fahrzeugspezifisch. Auch die elektrische Bremswirkung bei niedriger Geschwindigkeit und das Festhalten im Stillstand unterscheiden sich. Reibungsbremsen ergänzen die elektrische Bremse, wenn nötig.

Einige Züge koordinieren elektrisches und mechanisches Bremsen (Bremsmischung). Regelstrategie, Bezeichnung und Vorrang der Rekuperation sind fahrzeugspezifisch.

## Unterschiede je nach System und Betrieb

Die obigen Beschreibungen sind Beispiele und gelten nicht pauschal für alle Züge. Spannung und Stromabnahme unterscheiden sich je nach Land und Strecke; Beispiele sind 1,5 kV Gleichstrom sowie 15 oder 25 kV Wechselstrom. Bei Wechselstromversorgung erzeugen Transformator und Umrichter an Bord üblicherweise zunächst einen Gleichspannungszwischenkreis, bevor der Traktionsumrichter den Motor versorgt. Der genaue Stromrichteraufbau hängt von Zug und Versorgungssystem ab.

Die synchrone Drehzahl des Drehfelds eines Asynchronmotors hängt von Frequenz und Polzahl ab; der Schlupf beeinflusst die Rotordrehzahl ebenfalls. Eine Spannungs-Frequenz-Steuerung ist ein verbreitetes Verfahren für einen bestimmten Betriebsbereich, beschreibt aber die Drehmomentregelung nicht vollständig. Manche Züge verwenden SiC-Bauelemente; Verbreitung und Energieeinsparung hängen von Fahrzeug und Einsatzprofil ab. Getriebe und Kupplungen unterscheiden sich ebenfalls. Bürstenlose Bauarten verringern den Wartungsaufwand für Bürsten und Kommutatoren, machen die Antriebstechnik aber nicht wartungsfrei. GaN ist nicht pauschal als Standard für Bahn-Traktionsumrichter anzusehen.

Ob Bremsenergie in das Netz zurückgespeist und genutzt werden kann, hängt von dessen Aufnahmefähigkeit, nahen Verbrauchern, Speichern oder rückspeisefähigen Unterwerken ab. Ohne Abnehmer können Widerstände die Energie als Wärme abführen. Elektrisches Bremsen bei niedriger Geschwindigkeit, die Bremsmischung und pneumatische Bremsausrüstung sind fahrzeugspezifisch.

## Fazit

Züge mit Oberleitungsversorgung kombinieren Stromabnahme, Leistungsumwandlung, Fahrmotoren, Getriebe sowie elektrische und mechanische Bremsen. Die Auslegung unterscheidet sich je nach Zug und Strecke; wie viel Bremsenergie zurückgewonnen werden kann, hängt von Versorgungssystem und Betrieb ab.

Diese Technologien entwickeln sich heute weiter, und die Herausforderungen der Ingenieure gehen weiter in Richtung der Realisierung des ultimativen Transportsystems, das leiser ist, einen besseren Fahrkomfort bietet und die Umwelt weniger belastet.

## References

- [Federal Railroad Administration: Cost and Benefit Risk Framework for Modern Railway Electrification Options](https://railroads.dot.gov/sites/fra.dot.gov/files/2025-01/CB%20Framework%20Rail%20Electrification%20Options.pdf)
- [JRTR: Railway Electric Power Feeding Systems](https://www.ejrcf.or.jp/jrtr/jrtr16/f48_technology.html)
- [Control Strategies for Induction Motors in Railway Traction Applications](https://www.mdpi.com/1996-1073/13/3/700)
- [IEEJ: Analysis of Energy-Saving Effect for Applying a SiC Switching Device to Inverters for Railway Vehicles Drives](https://doi.org/10.1541/ieejjia.22008551)
- [UNECE: Innovation for Sustainable Inland Transport](https://unece.org/sites/default/files/2023-10/ECE-TRANS-SC.2-2023-10e%20%281%29.pdf)
- [Toyo Denki: Driving Gear Unit/Coupling](https://www.toyodenki.co.jp/english/product/railway/gear.html)

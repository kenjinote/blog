---
title: 'Kommunikation der nächsten Generation: Funktionsweise und Merkmale von 5G - Die durch "ultrahohe Geschwindigkeit, extrem niedrige Latenz und massive gleichzeitige Verbindungen" geschaffene Zukunft'
description: 'Das Mobilfunksystem der 5. Generation, "5G", das nicht nur für Smartphones, sondern auch als Infrastruktur für autonomes Fahren und Telemedizin erwartet wird. Wir erklären die zugrundeliegenden Technologien wie Millimeterwellen, Beamforming und Edge Computing.'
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

## 1. Drei repräsentative Nutzungsszenarien von IMT-2020

„**5G (Mobilfunk der fünften Generation)**“ folgt auf 4G/LTE. Neben schnellerem mobilen Breitband soll es unterschiedliche Leistungsanforderungen verschiedener Anwendungen unterstützen.

Die [technischen Leistungsanforderungen der ITU-R für IMT-2020](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2020/Documents/S01-1_Requirements%20for%20IMT-2020_Rev.pdf) umfassen diese repräsentativen Nutzungsszenarien. Die Zahlen sind Zielwerte oder Anforderungen unter festgelegten Testbedingungen und keine Messwerte, die jeder Nutzer dauerhaft erreicht.

1. **Erweitertes mobiles Breitband (eMBB)**: Eine Anforderung an die maximale Datenrate beträgt 20 Gbit/s im Downlink. Die reale Geschwindigkeit hängt unter anderem von Frequenzband, Bandbreite, Funkbedingungen, Endgerät und Auslastung ab.
2. **Hochzuverlässige Kommunikation mit niedriger Latenz (URLLC)**: Unter festgelegten Bedingungen gilt eine Zuverlässigkeitsanforderung für die Übertragung eines 32-Byte-Layer-2-Pakets innerhalb von 1 ms. Dies ist ein Ziel für die Funkschnittstelle, keine Garantie für eine Ende-zu-Ende-Laufzeit von 1 ms bis zur Anwendung.
3. **Massive Machine-Type Communication (mMTC)**: Ein Ziel für die Verbindungsdichte liegt bei 1 Million Geräten pro km². Das bedeutet weder, dass alle Geräte gleichzeitig große Datenmengen übertragen können, noch dass ein Stadion garantiert staufrei versorgt wird.

## 2. Kerntechnologien zur Realisierung von 5G

Diese Szenarien werden durch eine Kombination aus Funkspektrum, Antennentechnik und Netzwerkarchitektur unterstützt.

### ① Hochfrequenzbänder „Millimeterwellen“ und „Sub6“
Mehr verfügbare Bandbreite kann höhere Datenraten ermöglichen. Je nach örtlicher Frequenzzuteilung nutzt 5G NR Frequenzbänder unter 6 GHz (Sub-6) sowie höhere Bänder über 24 GHz, darunter Millimeterwellen. Diese bieten Zugang zu breiten Bandbreiten, sind aber im Allgemeinen stärker von Ausbreitungsverlusten und Abschattung betroffen als Sub-6-Bänder. Reichweite und Versorgung in Gebäuden hängen von Frequenz, Baumaterialien und Einsatzumgebung ab. Ob und wie Bänder kombiniert werden, unterscheidet sich nach Region, Anbieter und Netzausbau.

### ② Beamforming und Massive MIMO
„**Beamforming**“ stimmt Signale an mehreren Antennenelementen so ab, dass Senden oder Empfangen in bestimmte Richtungen verstärkt wird. Zusammen mit Massive MIMO kann es Funkverbindungen verbessern und räumliches Multiplexing unterstützen. Dämpfung durch Entfernung und Hindernisse wird dadurch nicht aufgehoben.

```mermaid
graph LR
    Antenna["Basisstationsantenne (Massive MIMO)"] -->|"Funkwellen bündeln und zielen"| Smartphone1["Smartphone A"]
    Antenna -->|"Funkwellen bündeln und zielen"| Smartphone2["Smartphone B"]
```

Basisstationen können mehrere Antennen koordinieren und die Richtung gesendeter oder empfangener Signale anpassen. Beamforming anhand von Endgerätposition und Funkbedingungen kann den Empfang verbessern; die Wirkung hängt von Aufbau, Frequenz, Abschattung und Störungen ab. Massive MIMO wird auch mit 5G im Sub-6-Bereich verwendet und ist nicht auf Millimeterwellen beschränkt.

### ③ Edge Computing (MEC)
**Multi-Access Edge Computing (MEC)** kann Anwendungen oder Rechenressourcen näher bei Nutzern oder beim Funkzugangsnetz platzieren und dadurch bestimmte Wege zum Kernnetz oder zu einer entfernten Cloud verkürzen. So lässt sich die Latenz möglicherweise senken. Eine Ende-zu-Ende-Latenz von 1 ms ist damit nicht garantiert; auch Funkzugang, Routing, Verarbeitungszeit und Auslastung spielen eine Rolle.

## 3. Zukünftige Anwendungsfälle, die durch 5G verändert werden

5G kann neben Smartphones auch industrielle Anwendungen unterstützen; die Eignung hängt vom Anwendungsfall und der Netzauslegung ab.

- **Vernetzte Fahrzeuge (V2X)**: Die Kommunikation zwischen Fahrzeugen und Straßeninfrastruktur kann den Austausch von Umgebungsinformationen ergänzen. Für sicherheitskritische Anwendungen braucht es geeignete Infrastruktur sowie ausreichende Zuverlässigkeit und geringe Latenz; sie ersetzt weder Fahrzeugsensoren noch Sicherheitssteuerungen.
- **Telemedizin**: Stabile Verbindungen mit geringer Latenz können Telemedizin und Fernsteuerung unterstützen. Robotergestützte Eingriffe erfordern zusätzlich Sicherheitskonzepte, Redundanz, geeignete Betriebsabläufe und behördliche Zulassung.
- **Smart Factory**: Private 5G-Netze sind eine Möglichkeit, Sensoren und Anlagen drahtlos zu verbinden. Kapazität und Qualität hängen von Auslegung und Funkumgebung ab; eine KI-Optimierung muss separat eingerichtet werden und ist keine 5G-Funktion an sich.

## 4. Fazit

5G ist eine Mobilfunkplattform für Szenarien wie eMBB, URLLC und mMTC. Verfügbare Funktionen, Frequenzbänder und Abdeckung unterscheiden sich je nach Land, Anbieter, Endgerät und Netzausbau. Mögliche Anwendungen sollten neben der Funkleistung auch anhand von Sicherheit, Kosten und Betriebsanforderungen bewertet werden.

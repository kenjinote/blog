---
title: "Der Code, der die Menschheit zum Mond führte: Margaret Hamilton und die Softwareentwicklung von Apollo 11"
date: "2026-09-24T19:44:38+09:00"
description: "Im Jahr 1969 führte Apollo 11 die erste erfolgreiche bemannte Mondlandung durch. Dahinter stand robuste Software, entwickelt von Margaret Hamilton und ihrem Team. Wir erklären ihre Errungenschaften, die den Grundstein für die moderne Softwareentwicklung legten, sowie einen Überblick über den Quellcode des Apollo Guidance Computer (AGC)."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. Einleitung: Die beispiellose Herausforderung der Mondlandung

Am 20. Juli 1969 (Eastern Daylight Time) landete die Mondfähre von Apollo 11 im Meer der Ruhe; Kommandant Neil Armstrong setzte den ersten Schritt auf die Mondoberfläche. Die [NASA-Missionsdaten](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html) dokumentieren Landung und Außeneinsatz.

Der Apollo Guidance Computer (AGC) war ein Bordcomputer zur Führung von Mond- und Kommandofähre und nutzte damals neue integrierte Schaltungen. Margaret Hamilton leitete am Instrumentation Laboratory des MIT die Entwicklung der Flugsoftware; umgesetzt wurde sie von einem Team, zu dem Hamilton und ihre Kolleginnen und Kollegen gehörten. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [NASA-Computergeschichte](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Dieser Artikel behandelt den Aufbau des AGC, seine Flugsoftware und die Arbeit Hamiltons und ihres Teams. Hamilton setzte sich dafür ein, Softwareentwicklung als Ingenieurarbeit anzuerkennen; das Apollo-Team entwickelte entsprechende Verfahren in der Praxis. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. Was ist der Apollo Guidance Computer (AGC)?

Das Apollo-System für Führung, Navigation und Steuerung ermittelte anhand von Sensordaten die Position und Geschwindigkeit des Raumschiffs und gab bei Bedarf Steuersignale an die Antriebe aus. Bodenstationen übermittelten per Funk Befehle und Daten und empfingen Telemetrie aus dem Raumschiff. Für die Echtzeitverarbeitung und zeitkritische Steuerung an Bord gab es je einen AGC in der Kommando- und in der Mondfähre. [NASA Apollo News Reference](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### Hardware-Einschränkungen und eine einzigartige Architektur

Der AGC war einer der ersten Computer, der im großen Stil integrierte Schaltkreise (ICs) einsetzte. Seine Spezifikationen waren nach heutigen Maßstäben erschreckend gering:

- **Taktfrequenz**: 1,024 MHz (Masteroszillator: 2,048 MHz)
- **RAM (Erasable Memory)**: 2.048 Wörter (je 16-Bit-Wort: 15 Datenbits und 1 Bit für ungerade Parität; insgesamt etwa 4 KiB)
- **ROM (Fixed Memory)**: 36.864 Wörter (ca. 72 Kilobyte)
- **Gewicht**: ca. 32 kg
[AGC-Daten und NASA-Computergeschichte](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Mit diesen begrenzten Ressourcen musste er gleichzeitig Echtzeit-Flugbahnberechnungen, Triebwerkssteuerung, das Rendern von Displays und die Verarbeitung von Eingaben der Astronauten bewältigen.

### Core Rope Memory: Physisch gewebter Code

Geschulte Beschäftigte bei Raytheon fädelten die Drähte von Hand ein. Beteiligte am AGC-Projekt erinnerten sich später, dass einige Ingenieure die Arbeiterinnen „Little Old Ladies“ nannten. [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

Die Software für den Festwertspeicher musste Monate vor einer Mission geliefert werden, damit die Seile hergestellt und getestet werden konnten. Eine Änderung an einem versiegelten Modul war schwierig und erforderte eine Neuverdrahtung; vor Abschluss der Fertigung entdeckte Fehler konnten jedoch im Werk behoben werden. Die schwierige Änderbarkeit erhöhte somit den Druck, früh gründlich zu prüfen, bedeutete aber keine wörtliche Garantie absoluter Fehlerfreiheit. [NASA-Geschichtsdarstellung](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. Margaret Hamilton und Software Engineering

Hamilton studierte Mathematik am Earlham College und erwarb dort 1958 ihren Bachelorabschluss. Danach entwickelte sie am MIT mit Edward Lorenz Wettervorhersage-Software und arbeitete ab 1961 im Lincoln Laboratory am SAGE-System. 1965 begann sie als Programmiererin im Apollo-Projekt; später leitete sie das Flugsoftwareteam für bemannte Missionen. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) und [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### Hamilton und die Anerkennung von Software Engineering

In den frühen Apollo-Jahren genoss die Softwareentwicklung noch nicht denselben beruflichen Stellenwert wie die Hardwaretechnik. Hamilton berichtete später, ihr Team habe Methoden und Werkzeuge für die Echtzeit-Flugsoftware entwickelt. Diese Erfahrung bestärkte ihre Forderung, Softwareentwicklung als Ingenieurarbeit anzuerkennen. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Hamilton setzte sich dafür ein, Softwareentwicklung als eigenständige Ingenieurdisziplin anzuerkennen. Sie sagte, sie habe den Ausdruck „Software Engineering“ verwendet, um diese Arbeit von der Hardwareentwicklung abzugrenzen und ihre Anerkennung einzufordern. Die Methoden und Werkzeuge für die Apollo-Flugsoftware entstanden durch die Arbeit größerer Teams. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Ein bekanntes Foto zeigt Hamilton neben einem Stapel Ausdrucke der Apollo-Software. Das Bild macht den Umfang der Dokumentation sichtbar, die mit der Entwicklung der Flugsoftware verbunden war.

***

## 4. Ein Überblick über den Apollo-11-Quellcode

Die Quelltexte der Kommandomodul-Software Comanche 055 und der Mondmodul-Software Luminary 099 wurden im Rahmen von Virtual AGC und MIT Museum digitalisiert und sind auf GitHub verfügbar. Sie geben Einblick in die Arbeitsweise und praktischen Lösungen der damaligen Entwickler. [Apollo-11-AGC-Quellcode](https://github.com/chrislgarry/Apollo-11).

### AGC-Assemblersprache und Interpreter

Neben Assemblersprache verwendete die AGC eine von MIT entwickelte interpretative höhere Sprache. Der Interpreter führte deren Anweisungen über Verknüpfungen grundlegender Unterprogramme aus. So ließen sich Vektor- und Matrixoperationen kompakt beschreiben. Gegenüber einer direkten Umsetzung in Maschinencode sparte das Speicher, benötigte aber mehr Ausführungszeit. [NASA-Geschichte der Computertechnik](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Ablaufplanung mit Executive und Waitlist

Executive und Waitlist koordinierten in der AGC unterschiedliche Arten von Arbeit. Executive verwaltete bis zu sieben wartende Jobs nach vorab festgelegten Prioritäten und führte jeweils den höchstpriorisierten Job aus. Waitlist verwaltete bis zu sechs zeitgesteuerte Tasks für die nahe Zukunft; zum vorgesehenen Zeitpunkt unterbrach ein Task einen weniger dringlichen Job. [Technisches AGC-Memo zu Executive und Waitlist](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### Fehlerbehandlung und Neustartmechanismus (BAILOUT-Funktion)

Bei einer Überlastung initialisierte die Neustartbehandlung den Computer neu und setzte ausgewählte Programme an festgelegten Wiederaufnahmepunkten ihres Ablaufs fort. So konnten wichtige Funktionen weiterlaufen, ohne die überlastungsauslösenden Jobs erneut zu starten.

Quelle: [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Apollo-11-Programmalarm 1202 und 1201

Während des Endanflugs zeigte der AGC zunächst Alarm 1202 und später 1201 an. Beide meldeten, dass Executive den benötigten Speicherbereich nicht zuweisen konnte.

### Ursache der Alarme

Wegen falsch eingestellter Modusschalter des Rendezvous-Radars plante der AGC wiederholt Jobs zur Verarbeitung von Radardaten ein, die tatsächlich nicht verfügbar waren. Als kein Core-Set mehr frei war, wurde Alarm 1202 ausgelöst. Später folgte 1201, weil für eine angeforderte VAC-Fläche kein Platz verfügbar war. Die Alarme waren keine Messwerte für eine CPU-Auslastung.

### Neustart und Reaktion der Besatzung

Bei jedem Alarm startete der AGC neu, initialisierte sich und nahm ausgewählte Programme an festgelegten Neustartpunkten wieder auf. Die problemverursachenden Radar-Jobs wurden nicht erneut gestartet. Jack Garman, der eine Alarmcodeliste vorbereitet hatte, erkannte 1202 und empfahl, den Landeanflug fortzusetzen; Steve Bales gab das „Go“. [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "Rendezvous-Radar"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "Neustart"
    participant D as "Flugführung und Crew-Anzeige"

    R->>A: "Falsche Schalterstellung wiederholt Radar-Daten-Jobs"
    A->>E: "Job-Anforderungen belegen Core-Sets, freie Sets gehen aus"
    E->>A: "Kein Core-Set verfügbar: Alarm 1202"
    E->>A: "Spätere VAC-Anforderung findet keinen Platz: Alarm 1201"
    A->>S: "AGC startet neu und initialisiert sich"
    S->>D: "Ausgewählte Programme an Neustartpunkten fortsetzen, Radar-Jobs auslassen"
    D->>A: "Flugführung und Crew-Anzeige fortsetzen"
```

## 6. Auswirkungen auf die moderne Softwareentwicklung

Der Code von Apollo 11 hat uns mehr hinterlassen als nur die Tatsache, dass wir zum Mond geflogen sind.

### Vorreiter der asynchronen Verarbeitung und ausfallsicheren Gestaltung

In einer NASA-Mitteilung von 2003 wurden asynchrone Software, Prioritätsplanung, End-to-End-Tests und menschliche Entscheidungsbeteiligung als Bausteine moderner zuverlässiger Softwaregestaltung beschrieben. Diese Beispiele zeigen Prinzipien für Systeme unter Ressourcenbeschränkungen, belegen aber keine direkte Abstammung jedes modernen Systems. [NASA-Mitteilung](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### Open Source und die Reaktion der Community

Der Code war bereits online, bevor Chris Garrys GitHub-Repository 2016 größere Aufmerksamkeit erhielt. Die Dateien enthalten humorvolle Namen und Kommentare, darunter BURN_BABY_BURN und ein Shakespeare-Zitat. [Virtual-AGC-FAQ](https://www.ibiblio.org/apollo/faq.html) und [Apollo-11-Repository](https://github.com/chrislgarry/Apollo-11).

***

## 7. Fazit: Hamiltons Arbeit und Vermächtnis

Hamilton leitete das Team, das die Apollo-Flugsoftware an Bord entwickelte, und setzte sich dafür ein, Softwareentwicklung als Ingenieurarbeit anzuerkennen. Viele Ingenieure und Forschende trugen zu den Apollo-Verfahren und zur Entwicklung der Softwaretechnik bei. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

2016 verlieh Präsident Barack Obama ihr die Presidential Medal of Freedom, die höchste zivile Auszeichnung der Vereinigten Staaten. [Mitteilung des Weißen Hauses](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

Der AGC von Apollo 11 verfügte über 36.864 Wörter Festwertspeicher und 2.048 Wörter löschbaren Speicher. Die Entwicklung und Prüfung der Flugsoftware unter diesen knappen Bedingungen zeigt, wie Hamilton, ihre Kolleginnen und Kollegen sowie viele weitere Beteiligte gemeinsam den Echtzeitbetrieb unterstützten. [NASA-Angaben zum AGC](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)

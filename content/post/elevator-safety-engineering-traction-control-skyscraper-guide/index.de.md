---
title: "Wie Aufzüge funktionieren: Antrieb, Bremsen, Gruppensteuerung und Hochgeschwindigkeitsfahrt"
description: "Grundlagen von Treibscheibenaufzügen, Schutzsystemen, Gruppensteuerung und Hochgeschwindigkeitsfahrt – mit den Grenzen der jeweiligen Ausführungen."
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

## Einleitung: Wie Aufzüge funktionieren und Risiken begrenzen

Aufzüge nutzen mehrere mechanische, elektrische und regelungstechnische Systeme. Prüfungen und Wartung tragen ebenfalls dazu bei, Risiken zu begrenzen. Kabinenaufbau, Lüftung und Schutzeinrichtungen unterscheiden sich je nach Produkt und Anlage.

Tragmittel, Maschinenbremse, Übergeschwindigkeitserkennung, Fangvorrichtung und Endhaltestellenschutz erfüllen unterschiedliche Aufgaben. Keine Maschine ist ausfallfrei; die Sicherheit hängt von geeigneter Planung, Montage, Prüfung, Wartung und den jeweils geltenden Anforderungen ab.

Ein statistischer Vergleich von Aufzugsunfällen mit anderen Verkehrsmitteln erfordert einheitliche Definitionen, Zeiträume, Gebiete und Bezugsgrößen. Deshalb nennen wir keine unbelegten Ranglisten oder Wahrscheinlichkeiten, sondern erläutern Aufgaben und Grenzen der Schutzeinrichtungen. Diese Einrichtungen haben zur Verbreitung von Personenaufzügen beigetragen; auch Bau-, Energie-, Steuerungs-, Brandschutz- und Regelungsentwicklungen waren dafür wichtig.

```mermaid
flowchart TD
    subgraph ElevatorStructure["Grundlegende mechanische Architektur eines Treibscheibenaufzugs"]
        direction TB
        MachineRoom["Maschinenraum oder Schachtkopf<br/>Antrieb und Maschinenbremse"]
        TractionSheave["Treibscheibe (Antriebsscheibe)"]
        Governor["Mechanischer Geschwindigkeitsbegrenzer (Governor)"]
        
        MachineRoom --> TractionSheave
        MachineRoom -.-> Governor
        
        TractionSheave -->|Tragseile (Mehrere hochfeste Stahldrahtseile)| Car["Fahrkorb (Kabine)<br/>Fahrkorbrahmen, Kabinenkörper, Türantrieb & Lastwiegeeinrichtung"]
        TractionSheave -->|Gegenseite der Tragseile| CWT["Gegengewicht (Counterweight)<br/>Leerkabinenmasse plus einen Anteil der Nennlast"]
        
        Governor -.->|Begrenzerseil| SafetyGear["Fangvorrichtung (Safety Gear)<br/>Keil-Klemmsystem an den Führungsschienen"]
        SafetyGear -.-> Car
        
        GuideRail["Vertikale Führungsschienen (T-Profil-Präzisionsstahl)"]
        Car --- GuideRail
        CWT --- GuideRail
        
        Buffer["Schachtgrubenpuffer (Hydraulische Ölpuffer)"]
        Car -.->|Endüberlaufschutz unten| Buffer
        CWT -.->|Endüberlaufschutz unten| Buffer
    end
    
    style MachineRoom fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style SafetyGear fill:#ffebee,stroke:#b71c1c,stroke-width:2px
    style CWT fill:#fff3e0,stroke:#e65100,stroke-width:2px
```

---

## Kapitel 1: Elisha Otis und die Geschichte der Aufzugsicherheit

### 1.1 Die Vorführung im Crystal Palace 1854

Der US-amerikanische Erfinder Elisha Graves Otis entwickelte eine Sicherheitsvorrichtung, die eine Hebeplattform bei nachlassender Zugseilspannung an den Führungsschienen stoppen sollte. Die Library of Congress und die Smithsonian Institution datieren seine öffentliche Vorführung im Crystal Palace in New York auf das Jahr 1854. Die Ausstellung wurde 1853 eröffnet; Eröffnungs- und Vorführungsjahr sind zu unterscheiden.

Berichte über die Vorführung beschreiben, dass Otis auf der Plattform stand und das Tragseil durchtrennen ließ. Seine frühe Vorrichtung nutzte die Änderung der Seilspannung, um einen Mechanismus auszulösen. Aufbau und Betriebsbedingungen unterschieden sich von modernen Geschwindigkeitsbegrenzern und Fangvorrichtungen.

```mermaid
flowchart TD
    subgraph OtisSafetySystem["Funktionsprinzip von Otis' früher Sicherheitsvorrichtung (1854)"]
        NormalState["Normalbetrieb<br/>Die Seilspannung hält die Feder gespannt"]
        RopeFault["Die Seilspannung fällt weg"]
        SpringAction["Die Feder kehrt in Richtung Ruhelage zurück"]
        PawlEngage["Sperrstücke greifen in die Führungsschienen"]
        Stop["Die Plattform wird entsprechend der Konstruktion abgebremst"]
        NormalState --> RopeFault --> SpringAction --> PawlEngage --> Stop
    end
```

### 1.2 Aufbau der frühen Sicherheitsvorrichtung

Die National Academies beschreiben eine Blattfeder, die im Normalbetrieb durch das Tragseil gespannt wurde. Bei nachlassender Seilspannung bewegte sie sich zurück; an ihren Enden befestigte Schuhe griffen in Aussparungen der Führungsschienen. Diese historische Vorrichtung war für die damaligen Hebeplattformen ausgelegt und beschreibt nicht alle modernen Aufzugsschutzsysteme.

Moderne Aufzüge verbinden Einrichtungen mit unterschiedlichen Aufgaben, etwa Maschinenbremsen, Übergeschwindigkeitserkennung, Sicherheitskreise, Fangvorrichtungen und Endhaltestellenschutz. Anordnung und Zusammenwirken unterscheiden sich nach Produkt und geltenden Vorschriften.

## Kapitel 2: Mechanik des Treibscheibenaufzugs

### 2.1 Das Gegengewicht

Bei einem Treibscheibenaufzug laufen die Tragmittel über die Treibscheibe und verbinden die Kabine mit einem Gegengewicht. Der Massenunterschied verändert sich mit der Fahrgastlast.

Ein Hersteller nennt als typischen Richtwert ein Gegengewicht aus der Leerkabinenmasse zuzüglich eines Anteils der Nennlast, häufig etwa 40–50 %. Das ist ein produktabhängiger Richtwert und keine allgemeingültige Vorgabe:

$$M_{\text{cwt}} = M_{\text{car}} + \alpha \cdot Q \quad (\alpha \approx 0.40 \sim 0.50)$$

```text
[Vereinfachtes Beispiel für die Massenverhältnisse]
1. Leere Kabine: In diesem Beispiel ist das Gegengewicht schwerer.
2. Am gewählten Ausgleichspunkt: Beide Massen können etwa gleich sein.
3. Bei höherer Fahrgastlast: Die Kabine wird schwerer.
```

Die Motorlast hängt weiterhin von Fahrgastmasse, Fahrtrichtung, Beschleunigung, Reibung und Antriebssystem ab. Gleiche Massen bedeuten daher nicht, dass im Betrieb keine Energie benötigt wird.

### 2.2 Eulersche Seilreibung und Treibscheibennuten

Tragseile oder Riemen liegen in Nuten der Treibscheibe. In einem idealisierten Reibungsmodell beschreibt die folgende Beziehung die Grenzbedingung vor dem Gleiten: $T_1$ ist die größere, $T_2$ die kleinere Seilkraft.

$$\frac{T_1}{T_2} \le e^{\mu' \theta}$$

Dabei bezeichnet $\theta$ den Umschlingungswinkel. Der scheinbare Reibungskoeffizient $\mu'$ kann von der Nutgeometrie beeinflusst werden. Die tatsächlichen Traktionseigenschaften hängen unter anderem von Seil oder Riemen, Nut, Verschleiß, Verunreinigung, Umschlingungswinkel und Betriebsbedingungen ab. Die ideale Beziehung allein weist weder die Eignung einer Anlage nach noch garantiert sie Gleitfreiheit.

Zu den in vereinfachten Darstellungen gezeigten Nutformen gehören Rundnuten, unterschnittene Nuten (Undercut) und V-Nuten. Die Form beeinflusst Kontakt und Verschleiß, verhindert aber nicht unter allen Bedingungen ein Gleiten.

### 2.3 Tragmittel und Sicherheitsfaktoren

Personenaufzüge verwenden mehrere Stahldrahtseile oder andere zugelassene Tragmittel. Auswahl und Zahl hängen von Last, Geschwindigkeit, Anlagenanordnung und geltenden Vorschriften ab; eine universelle Seilzahl gibt es nicht.

Ein Sicherheitsfaktor bezieht sich auf festgelegte Lasten und Bedingungen. Er bedeutet nicht, dass ein einziges verbleibendes Seil eine voll beladene Kabine garantiert sicher trägt. Mindestzahlen, Durchmesser, Sicherheitsfaktoren und Prüfregeln unterscheiden sich je nach Rechtsgebiet und Auslegung. Maßgeblich sind die geltenden Vorschriften und Herstellerangaben.

Mehrere Tragmittel sind Teil der Redundanz, machen einen gleichzeitigen Ausfall aber nicht unmöglich. Spannungsausgleich und Prüfverfahren unterscheiden sich ebenfalls. Weitere Schutzeinrichtungen decken Bedingungen wie Übergeschwindigkeit ab.

## Kapitel 3: Schutzeinrichtungen von Aufzügen

Die Reaktion eines Aufzugs auf eine Störung der Aufhängung hängt von der Art des Fehlers, der Systemauslegung und dem Zustand der Schutzeinrichtungen ab. Keine einzelne Einrichtung und keine Kombination garantiert Schutz vor jedem Fehlerszenario.

```mermaid
flowchart TD
    subgraph SafetySystem["Schutzfunktionen (Anordnung abhängig vom System)"]
        Fault["Ungewöhnlicher Betriebszustand"]
        Monitor["Überwachung von Geschwindigkeit und Betrieb"]
        Brake["Reaktion von Steuerung und Maschinenbremse"]
        Governor["Geschwindigkeitsbegrenzer kann bei seinem Auslösekriterium arbeiten"]
        Gear["Die Fangvorrichtung kann je nach Auslegung ausgelöst werden"]
        Rails["Die Fangvorrichtung wirkt auf die Führungsschienen"]
        Buffer["Puffer schützen bei festgelegten Endlagenbedingungen"]
        Fault --> Monitor --> Brake
        Monitor -.-> Governor --> Gear --> Rails
        Fault -.-> Buffer
    end
```

### 3.1 Maschinenbremse und Stromausfall

Die Maschinenbremse hilft, die Kabine anzuhalten und zu halten. Viele Ausführungen legen die Bremse mit Federn an und lösen sie elektrisch; Aufbau, Steuerung und Betriebsbedingungen unterscheiden sich jedoch nach Produkt und Vorschrift.

Eine bei Stromausfall einfallende Bremse ist ein mögliches Fail-safe-Auslegungsprinzip. Daraus folgt nicht, dass die Bremse allein jeden Fehler, jede Last und jede Geschwindigkeit beherrscht. Bremsweg und Haltevermögen hängen von Auslegung, Last und Wartungszustand ab.

### 3.2 Geschwindigkeitsbegrenzer und Übergeschwindigkeit

Ein Geschwindigkeitsbegrenzer überwacht die Kabinengeschwindigkeit und kann bei seiner festgelegten Übergeschwindigkeitsbedingung einen Sicherheitskreis oder die Fangvorrichtung auslösen. Manche mechanischen Begrenzer verwenden ein eigenes Seil oder einen mit der Kabine gekoppelten Mechanismus.

Erkennungsverfahren, Auslösegeschwindigkeit und Stoppablauf hängen von Anlage und Vorschriften ab. Mechanische Fliehkraftmechanismen können mit elektrischer Übergeschwindigkeitserkennung kombiniert werden. Ein Begrenzer allein verhindert nicht jedes Absturz- oder Fehlerszenario, sondern wirkt mit weiteren Bremsen und Schutzvorrichtungen zusammen.

### 3.3 Fangvorrichtung

Wenn die festgelegte Übergeschwindigkeitsbedingung erreicht ist, kann der Begrenzer über ein Seil oder einen Mechanismus die Fangvorrichtung an der Kabine aktivieren. Diese übt Bremskraft auf die Führungsschienen aus, um die Kabine zu verzögern und anzuhalten.

Fangvorrichtungen unterscheiden sich hinsichtlich Auslösegeschwindigkeit und Verzögerungsverhalten. Bezeichnungen, Geschwindigkeitsbereiche und Prüfbedingungen hängen von Produkt, Rechtsgebiet und Vorschrift ab. Auswahl und Prüfung müssen den Angaben für zugelassene Geräte und den geltenden Anforderungen entsprechen. Ein Stopp garantiert keine Verletzungsfreiheit; Weg und Folgen hängen von Geschwindigkeit, Last, Gerät und Wartungszustand ab.

### 3.4 Schachtgrubenpuffer

Puffer sind für festgelegte Überfahrbedingungen vorgesehen, wenn Kabine oder Gegengewicht einen Puffer am Schachtboden erreichen. Sie sind Schutzvorrichtungen für die Endlage, keine normalen Bremseinrichtungen und keine Garantie gegen Verletzungen. Es gibt unter anderem Feder- und Ölpuffer; die Auswahl richtet sich nach Anlage, Nenngeschwindigkeit, Einbau und Vorschriften.

In einer vereinfachten Energiebilanz lässt sich die über einen Hub $S$ aufgenommene Arbeit eines Hydraulikpuffers so darstellen:

$$E_k = \frac{1}{2} M v^2 = \int_0^S F_{\text{hydraulic}}(x) \, dx$$

## Kapitel 4: Gruppensteuerung und Zielruf

In Gebäuden mit mehreren Aufzügen verteilt eine Gruppensteuerung die Rufe auf die Kabinen. Algorithmen und Optimierungsverfahren unterscheiden sich je nach System.

```mermaid
flowchart LR
    subgraph ControlEvolution["Beispiele für Aufzugssteuerungen"]
        Gen1["Handsteuerung und Kabinenschalter"] --> Gen2["Relaissteuerung"]
        Gen2 --> Gen3["Mikroprozessorsteuerung"]
        Gen3 --> Gen4["Zielrufsysteme"]
        Gen4 --> Gen5["Produktspezifische Gruppensteuerung"]
    end
```

### 4.1 Vereinfachtes Beispiel einer Bewertungsfunktion

Ein hypothetisches System kann Wartezeit, Fahrzeit, das Risiko langen Wartens und Energieverbrauch gegeneinander abwägen. Eine vereinfachte Kostenfunktion veranschaulicht das:

$$J(k) = w_1 T_{\text{wait}}(k) + w_2 T_{\text{ride}}(k) + w_3 P_{\text{long}}(k) + w_4 E_{\text{energy}}(k), \qquad k^* = \arg\min_k J(k)$$

Dabei bezeichnet $k$ eine mögliche Kabine, $T_{\text{wait}}$ die erwartete Wartezeit, $T_{\text{ride}}$ den Einfluss auf die Fahrzeit, $P_{\text{long}}$ einen beispielhaften Term für das Risiko langen Wartens und $E_{\text{energy}}$ den Energieverbrauch. Die Gewichte $w_i$ bestimmen im Beispiel die Bedeutung der Faktoren. Die Funktion beschreibt kein bestimmtes Produkt; Zielfunktion, Gewichte und Algorithmen hängen von Hersteller, Anlage und Verkehrsaufkommen ab.

### 4.2 Zielrufsysteme

In manchen Gebäuden geben Fahrgäste ihr Zielstockwerk vor dem Einsteigen ein. Das System kann Fahrgäste mit ähnlichen Zielen derselben Kabine zuordnen.

```mermaid
flowchart TD
    Passenger["Fahrgast gibt das Zielstockwerk ein"] --> Controller["Steuerung berücksichtigt Rufe und Kabinenzustände"]
    Controller --> Assignment["Das System weist eine Kabine zu"]
    Assignment --> Board["Fahrgast steigt in die zugewiesene Kabine"]
    Board --> Outcome["Wartezeit und Halte hängen von Gebäude und Verkehr ab"]
```

So erhält die Steuerung die Zielinformation vor dem Einsteigen; bei anderen Systemen wählen Fahrgäste ihr Ziel erst in der Kabine. Auswirkungen auf Wartezeit, Fahrzeit und Förderleistung hängen von Gebäudehöhe, Nachfrage, Kabinenzahl, Einstellung und Vergleichsmethode ab. Eine allgemeingültige Verbesserungsquote lässt sich daraus nicht ableiten.

## Kapitel 5: Technische Herausforderungen bei Hochgeschwindigkeitsaufzügen

Bei Hochgeschwindigkeitsanlagen sind Geschwindigkeit, Förderleistung, Fahrkomfort, Anlagenkonfiguration und Betriebsbedingungen gemeinsam zu betrachten.

| Anlagenbeispiel | Veröffentlichungsjahr | Nenngeschwindigkeit | Umrechnung | Quelle |
| :--- | :--- | :--- | :--- | :--- |
| Guangzhou CTF Finance Centre | 2019 | 1.260 m/min | 75,6 km/h | [Hitachi](https://www.hitachi.com/en/press/articles/2019/09/0927/) |

Hitachi berichtete 2019 für einen Aufzug im Guangzhou CTF Finance Centre eine Nenngeschwindigkeit von 1.260 Metern pro Minute (21 m/s beziehungsweise 75,6 km/h). Dies ist ein Wert für eine bestimmte Anlage und keine typische Betriebsgeschwindigkeit.

### 5.1 Kolbeneffekt und Luftwiderstand

Bewegt sich eine Kabine schnell durch den Schacht, verdrängt sie die Luft zwischen Kabine und Schachtwand. Druckänderungen und Luftwiderstand hängen von Schacht- und Kabinenform, Lüftung und Geschwindigkeit ab. Dieser Effekt wird häufig als Kolbeneffekt bezeichnet.

Ein vereinfachtes Modell für den Luftwiderstand lautet:

$$F_{\text{aero}} = \frac{1}{2} C_d \cdot \rho_{\text{air}} \cdot A_{\text{frontal}} \cdot v^2$$

Bei Hochgeschwindigkeitsaufzügen werden Kabine, Schacht, Lüftung, Druckregelung und Führung entsprechend ausgelegt. Verkleidungen und andere Maßnahmen sind produktspezifisch und nicht bei jedem schnellen Aufzug vorhanden.

```mermaid
flowchart TD
    subgraph HighSpeed["Auslegungsbereiche bei schnellen Aufzügen"]
        Aero["Luftwiderstand und Druck<br/>Kabinenform, Schacht und Lüftung"]
        Pressure["Druckänderungen<br/>bei manchen Produkten"]
        Guide["Führung und Schwingungsminderung<br/>je nach Ausführung"]
        Ride["Fahrkomfort"]
        Aero --> Ride
        Pressure --> Ride
        Guide --> Ride
    end
```

### 5.2 Umgang mit Druckänderungen

Bei schneller vertikaler Fahrt können manche Fahrgäste Druckänderungen wahrnehmen. Diese hängen unter anderem von Höhenunterschied, Fahrzeit, Lüftung und Kabinenabdichtung ab.

Einige schnelle Aufzüge nutzen eine abgedichtete Kabine oder Druckregelung, um Beschwerden zu verringern. Ausführung und Regelbereich sind produktspezifisch; eine vollständige Vermeidung von Beschwerden ist nicht garantiert.

### 5.3 Schwingungsminderung

Schienenzustand, Luftströmung im Schacht und Kabinenbau beeinflussen den Fahrkomfort bei hohen Geschwindigkeiten. Manche Anlagen verwenden Rollenführungen oder aktive Systeme zur Schwingungsminderung. Die Wirkung hängt von Schienenausrichtung, Luftströmung, Kabinenstruktur, Geschwindigkeit und Einstellung ab. Anekdoten wie eine während der Fahrt aufrecht stehende Münze sind keine allgemeine Leistungszusage.

## Kapitel 6: Aktuelle Entwicklungen und Zukunftskonzepte

### 6.1 Maschinenraumlose Aufzüge

Bei maschinenraumlosen Aufzügen befinden sich Antriebs- und Steuerungskomponenten je nach Produkt im oder am Schacht statt in einem separaten Maschinenraum. Auslegung, Tragfähigkeit, Geschwindigkeit und benötigter Gebäuderaum unterscheiden sich; diese Bauart beseitigt nicht zwangsläufig alle Einrichtungen auf dem Dach.

### 6.2 MULTI: ein Konzept für seillose Mehrkabinenaufzüge

Herkömmliche Aufzüge verwenden üblicherweise Tragmittel. MULTI ist ein Entwicklungskonzept für mehrere seillose Kabinen. TK Elevator beschrieb Linearmotoren und vertikale sowie horizontale Fahrbewegungen. Unternehmensmaterial nennt Entwicklungs- und Testanlagen; das ist von einer breiten kommerziellen Nutzung in normalen Gebäuden zu unterscheiden.

```mermaid
flowchart LR
    subgraph MultiSystem["Konzept von MULTI für vertikale und horizontale Fahrten"]
        direction TB
        Up["Aufwärtsstrecke"] --> Top["Gedachter horizontaler Übergang"] --> Down["Abwärtsstrecke"] --> Bottom["Gedachter horizontaler Übergang"] --> Up
        Cars["Mehrere Kabinen und Linearmotoren im Konzept"] -.-> Up
    end
```

Die Grafik veranschaulicht das veröffentlichte Konzept, nicht einen in jedem Gebäude betriebenen oder allgemein kommerziell verbreiteten Aufzug.

### 6.3 Das Konzept eines Weltraumaufzugs

Ein Weltraumaufzug ist ein Forschungskonzept. Es setzt ein Seil von der Erdoberfläche bis über die geostationäre Umlaufbahn sowie Kletterfahrzeuge und Lösungen für Betriebs- und Umweltprobleme voraus. Kohlenstoffnanoröhren und andere Materialien wurden als Kandidaten untersucht; ein Seil mit erforderlicher Festigkeit und Qualität wurde jedoch nicht in praktisch nutzbarer Länge und Produktionsmenge hergestellt. Belastbare Bau- oder Transportkosten stehen ebenfalls nicht fest.

## Fazit: Aufzüge, Sicherheit und die gebaute Umwelt

Aufzüge verbinden mechanische, elektrische und regelungstechnische Systeme, um Personen und Güter in Gebäuden zu bewegen. Ihre Entwicklung beruhte unter anderem auf Fortschritten bei Tragmitteln, Antrieben, Bremsen und automatischer Steuerung.

Aufzüge unterstützen die Nutzung hoher Gebäude. Stadtentwicklung hängt zugleich von Verkehr, Flächennutzung, Bauwesen, Energie und Politik ab. Sicherer Betrieb erfordert eine geeignete Auslegung, Montage, Prüfung, Wartung und die Einhaltung der für die jeweilige Anlage geltenden Anforderungen. Schutzeinrichtungen senken Risiken unter festgelegten Bedingungen, schließen Fehler oder Verletzungen aber nicht aus.

## Quellen

- [Library of Congress: Otis' Vorführung im Crystal Palace 1854](https://www.loc.gov/item/today-in-history/september-20/)
- [National Academies: Geschichte und Funktionsweise von Otis' Sicherheitsvorrichtung](https://www.nationalacademies.org/read/24906/chapter/19)
- [Smithsonian: Frühe Aufzugsentwicklung und Otis' Vorführung 1854](https://www.govinfo.gov/content/pkg/GOVPUB-SI-PURL-gpo20744/pdf/GOVPUB-SI-PURL-gpo20744.pdf)
- [Otis: Sicherheitssysteme für Hochhausaufzüge](https://www.otis.com/tools-resources/high-rise-safety-systems)
- [TK Elevator: Gegengewichte](https://www.tkelevator.com/us/tools/classroom-on-demand/counterweights.html)
- [ASME: Sicherheitscode für Aufzüge und Fahrtreppen A17.1](https://www.asme.org/codes-standards/find-codes-standards/safety-code-for-elevators-and-escalators/2022)
- [Hitachi: Nenngeschwindigkeit des Aufzugs im Guangzhou CTF Finance Centre](https://www.hitachi.com/en/press/articles/2019/09/0927/)
- [Toshiba: Druckregelung bei Hochgeschwindigkeitsaufzügen](https://www.toshiba-elevator.co.jp/elv/infoeng/technology/fastest/tec02.html)
- [TK Elevator: Ankündigung des MULTI-Konzepts](https://www.tkelevator.com/global-en/newsroom/press-releases/thyssenkrupp-makes-the-future-a-reality-inauguration-of-the-worlds-first-rope-less-horizontal-vertical-elevator-system-multi-119755.html)
- [NASA NTRS: Schlüsseltechnologien für Weltraumaufzugssysteme](https://ntrs.nasa.gov/citations/20060000015)
- [J-STAGE: Gruppensteuerung mit Eingabe des Zielstocks](https://www.jstage.jst.go.jp/article/ieejeiss/124/7/124_7_1471/_article/-char/en)

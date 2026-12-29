---
title: "Antarktischer Eisschild, Wostoksee und Klimageschichte im Eis"
slug: "antarctica-ice-sheet-ecosystem-polar-exploration-climate-science"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
description: "Ein Überblick über Aufbau und Dynamik der antarktischen Eisschilde, MISI und MICI, mikrobielle Hinweise im Wostoksee, antarktisches Bodenwasser, die Expeditionen von Amundsen und Scott sowie 800.000 Jahre Klimadaten."
categories:
  - "Geowissenschaften"
  - "Klimaforschung"
  - "Extrembiologie"
tags:
  - "Antarktis"
  - "Glaziologie"
  - "Klimawandel"
  - "Wostoksee"
  - "Eisbohrkerne"
  - "Polarexpeditionen"
  - "Ozeanzirkulation"
math: true
draft: false
---
Die Antarktis ist etwa 14 Millionen Quadratkilometer groß. Ihr Eisschild ist im Mittel rund 2.160 Meter dick und erreicht örtlich mehr als 4.800 Meter. Er enthält ungefähr 90 Prozent des Eises und 70 Prozent des Süßwassers der Erde. Würde das Eis vollständig schmelzen, könnte der globale mittlere Meeresspiegel um etwa 58 Meter steigen.

Das antarktische Eis fließt unter der Wirkung der Schwerkraft sehr langsam. Unter mehreren Kilometern Eis liegen Seen; dichtes Wasser, das sich an den Küsten bildet, ist Teil der weltweiten Ozeanzirkulation. Der Beitrag behandelt die Dynamik der Eisschilde, subglaziale Lebensräume, die Geschichte der Polarexpeditionen und das in Eiskernen gespeicherte Klimaarchiv.

---

## 1. Geophysikalischer Aufbau: Unterschiede zwischen Ost- und Westantarktis

Das Transantarktische Gebirge trennt den Kontinent in Gebiete mit unterschiedlicher Geologie und unterschiedlichem Untergrund.

```mermaid
graph TD
    A["Aufbau des antarktischen Eisschilds"] --> B["Ostantarktischer Eisschild (EAIS)"]
    A --> C["Westantarktischer Eisschild (WAIS)"]
    A --> D["Eisschild der Antarktischen Halbinsel (APIS)"]
    B --> B1["Untergrund überwiegend über dem Meeresspiegel"]
    B --> B2["Meeresspiegeläquivalent: etwa 52 m"]
    B --> B3["Hoch gelegenes, kaltes Binnenplateau"]
    C --> C1["Untergrund größtenteils unter dem Meeresspiegel"]
    C --> C2["Meeresspiegeläquivalent: etwa 5,3 m"]
    C --> C3["Retrograder Untergrund: MISI-Risiko"]
    D --> D1["Gebirgsgletscher und Schelfeise"]
    D --> D2["Meeresspiegeläquivalent: etwa 0,2 m"]
```

### 1.1 Ostantarktischer Eisschild (EAIS): ein alter kontinentaler Schild

Der EAIS umfasst etwa 10 Millionen Quadratkilometer. Seine mittlere Höhe liegt über 3.000 Metern; er ruht größtenteils auf altem, präkambrischem und paläozoischem Festlandsgestein oberhalb des Meeresspiegels und ist damit ein terrestrischer Eisschild. Die Kuppeln A, C und Fuji erreichen etwa 4.093, 3.233 und 3.810 Meter. Im Inneren liegt die Jahresmitteltemperatur unter −50 °C; an der Station Wostok wurden −89,2 °C gemessen. Der Niederschlag entspricht nur wenigen Zentimetern Wasser pro Jahr. Der Eisvorrat des EAIS entspricht etwa 52 Metern globalem Meeresspiegelanstieg.

### 1.2 Westantarktischer Eisschild (WAIS): ein gefährdeter mariner Eisschild

Der WAIS bedeckt etwa 2 Millionen Quadratkilometer. Sein Felsuntergrund liegt größtenteils unter dem Meeresspiegel, stellenweise mehr als 2.000 Meter tief, etwa im Bentley-Unterseegraben. In mehreren Becken wird der Untergrund landeinwärts tiefer. Diese retrograde Neigung macht den Eisschild anfällig für die Instabilität mariner Eisschilde (MISI). Der Eisvorrat des WAIS entspricht etwa 5,3 Metern Meeresspiegelanstieg.

---

## 2. Eisfluss: nichtlineare Rheologie und mechanisches Gleichgewicht

### 2.1 Polykristallines Eis und Glensches Fließgesetz

Unter anhaltender Belastung verformt sich Eis durch Kriechen. Das Glensche Fließgesetz beschreibt den Zusammenhang zwischen dem Dehnraten- und dem Deviatorspannungstensor:

$$\dot{\varepsilon}_{ij}=A(T,P)\,\tau_e^{n-1}\,\tau_{ij}$$

Die effektive Scherspannung ist definiert als:

$$\tau_e=\sqrt{\frac{1}{2}\sum_{i,j}\tau_{ij}^{2}}$$

Der Erweichungsfaktor $A$ hängt von der Temperatur ab und lässt sich näherungsweise mit einer Arrhenius-Beziehung beschreiben:

$$A(T)=A_0\exp\left(-\frac{Q}{RT}\right)$$

Für natürliches Gletschereis liegt der Glen-Exponent meist bei $n\approx3$. Eine Verdoppelung der Spannung erhöht die Dehnrate daher etwa um den Faktor acht.

```mermaid
graph LR
    G["Gewicht des Eises"] --> S["Basale Scherspannung"]
    S --> C["Kriechen und Verformung des Eises"]
    C --> N["Nichtlineare Antwort: Rate proportional zur dritten Potenz der Spannung"]
    N --> A["Beschleunigter Fluss in Spannungskonzentrationen"]
```

### 2.2 Flacheisnäherung und Oberflächenprofil

Ist der Eisschild viel dünner als seine horizontale Ausdehnung, vereinfacht die Flacheisnäherung (SIA) die Fließgleichungen. Die Scherspannung in der Tiefe $z$ lässt sich schreiben als:

$$\tau_{xz}(z)=-\rho_i g(h-z)\frac{\partial h}{\partial x}$$

Bei vereinfachten Bedingungen mit ebenem Untergrund kann das Oberflächenprofil durch eine Parabel angenähert werden:

$$h(x)=\left(\frac{2\tau_0}{\rho_i g}\right)^{1/2}(L-x)^{1/2}$$

---

## 3. Instabilität mariner Eisschilde (MISI) und Stützwirkung der Schelfeise

Reibung zwischen schwimmenden Schelfeisen und Küstenwänden oder Untiefen bremst den landeinwärts gelegenen Eisfluss. Wenn ein Schelfeis dünner wird, kann diese Stützwirkung nachlassen.

```mermaid
graph TD
    subgraph MISI["Rückkopplung der marinen Instabilität"]
        W["Warmes Tiefenwasser unter dem Schelfeis"] --> M["Basales Schmelzen und Ausdünnung"]
        M --> B["Abnahme der Stützwirkung"]
        B --> A["Beschleunigter Eisfluss"]
        A --> R["Aufsetzlinie wandert landeinwärts"]
        R --> H["Dickeres Eis an der neuen Aufsetzlinie"]
        H --> Q["Zunahme des Eisflusses"]
        Q --> R
    end
```

### 3.1 Mechanische Stützwirkung der Schelfeise

Schelfeise sind schwimmende Fortsetzungen kontinentaler Gletscher. Ihr Schmelzen im schwimmenden Zustand hat nur einen geringen direkten Einfluss auf den Meeresspiegel. Die Reibung an Inseln, Küsten und Untiefen begrenzt jedoch den Zufluss von Landeis; dieser Effekt heißt *Buttressing*. Dünnt ein Schelfeis aus oder zerbricht es, können die Gletscher stromaufwärts schneller fließen.

### 3.2 Aufsetzlinie und Eisfluss

Die Aufsetzlinie ist der Übergang zwischen Eis, das auf dem Untergrund aufliegt, und schwimmendem Eis. Nach der Beziehung von Schoof hängt der Eisfluss $q$ je Breiteneinheit nichtlinear von der Eisdicke $H_g$ an dieser Linie ab:

$$q\propto H_g^{\frac{n+3}{n}}\xrightarrow{n=3}q\propto H_g^{2.0}\sim H_g^{2.5}$$

In einem Becken, dessen Untergrund landeinwärts tiefer wird, kann der Rückzug die Aufsetzlinie auf dickeres Eis verlagern. Dadurch steigt der Eisfluss und der Rückzug kann sich weiter verstärken.

---

## 4. Der subglaziale Wostoksee: Dunkelheit und hoher Druck

Unter der Antarktis wurden mehr als 400 subglaziale Seen nachgewiesen. Der Wostoksee unter der gleichnamigen russischen Station zählt zu den größten.

```mermaid
graph TD
    subgraph VOSTOK["Vertikalschnitt durch den Wostoksee"]
        ATM["Atmosphäre an der Oberfläche"] --> ICE["Etwa 3.750 m Eis"]
        ICE --> LAKE["See: über 1.000 m tief, Druck etwa 40 MPa"]
        LAKE --> SED["Seesedimente"]
        SED --> BASE["Gesteinsuntergrund"]
    end
```

### 4.1 Extreme Bedingungen im Wostoksee

Der See ist etwa 250 Kilometer lang und 50 Kilometer breit, hat eine Fläche von rund 12.500 km² und ist an seiner tiefsten Stelle mehr als 1.000 Meter tief. Unter etwa 3.750 Metern Eis herrschen rund 40 MPa oder etwa 400 Atmosphären Druck. Der See ist lichtlos und seit mindestens 15 Millionen Jahren von der Atmosphäre isoliert. Im Eis eingeschlossene Gashydrate können beim Schmelzen zudem hohe Konzentrationen gelösten Sauerstoffs freisetzen.

### 4.2 Mikrobielle Hinweise im Akkretionseis

Akkretionseis entsteht, wenn Seewasser an der Unterseite des Eisschilds wieder gefriert. Proben wurden metagenomisch und mit 16S-rRNA-Sequenzierung untersucht. Berichtet wurden Sequenzen, die mit chemolithoautotrophen, kälte- und druckliebenden Mikroorganismen verbunden sind, sowie DNA-Fragmente thermophiler Organismen. Diese könnten auf geothermische Aktivität am Seegrund hindeuten. Wegen der schwierigen Probenahme und möglicher Kontamination sind die Befunde vorsichtig zu interpretieren.

### 4.3 Bedeutung für die Astrobiologie

Europa, ein Mond des Jupiter, und Enceladus, ein Mond des Saturn, könnten unter ihrer Eiskruste flüssige Ozeane besitzen. Der Wostoksee ist ein irdisches Analogon, um mögliche Lebensbedingungen in dunklen, subglazialen Umgebungen zu untersuchen; er beweist nicht, dass es in außerirdischen Ozeanen Leben gibt.

---

## 5. Bildung des Antarktischen Bodenwassers (AABW) und globale thermohaline Zirkulation

Der Südliche Ozean ist Teil der globalen Tiefenzirkulation. Abkühlung und zunehmender Salzgehalt an der Küste begünstigen die Bildung dichten Wassers, das in die Tiefsee absinkt.

```mermaid
sequenceDiagram
    autonumber
    participant Wind as Katabatische Winde
    participant Pol as Küstenpolynja
    participant Ice as Meereisbildung
    participant Sh as Hochsalines Schelfwasser (HSSW)
    participant Abyss as Globaler Ozeanboden
    Wind->>Pol: Wind treibt Meereis vom Küstenrand weg
    Pol->>Ice: Freiliegendes Meerwasser gefriert wiederholt
    Ice->>Sh: Soleausstoß erhöht den Salzgehalt
    Sh->>Abyss: Dichtes Wasser sinkt den Kontinentalhang hinab
    Note over Abyss: Trägt zur Bildung des Antarktischen Bodenwassers bei
```

### 5.1 Polynjen und Soleausstoß

Das Weddellmeer, das Rossmeer und die Küste des Adélielands sind wichtige Bildungsgebiete. Katabatische Winde, die vom Hochplateau zur Küste absteigen, treiben Meereis hinaus und halten Küstenpolynjen offen. Beim Gefrieren werden Salze wie Na⁺ und Cl⁻ aus den Eiskristallen ausgeschlossen. Dieser Soleausstoß erzeugt hochsalines Schelfwasser (HSSW) mit etwa −1,9 °C und einem Salzgehalt über 34,7 PSU.

### 5.2 Absinken in die Tiefsee und Klimaeffekte

Das dichte HSSW sinkt den Kontinentalhang hinab und mischt sich mit Tiefenwasser. Das daraus hervorgehende AABW hat eine potenzielle Dichte von über 27,88 kg/m³ und strömt über Jahrhunderte bis mehr als ein Jahrtausend durch die tiefen Becken des Atlantiks, Indischen Ozeans und Pazifiks. Es transportiert Sauerstoff und Wärme und beteiligt sich an der Kohlenstoffspeicherung. Beobachtungen zeigen in einigen Gebieten einen Rückgang der Bildung; der japanische Ausgangstext nennt für einzelne Regionen mehr als 30 Prozent in den vergangenen Jahrzehnten und bringt dies mit sinkendem Salzgehalt durch Schmelzwasser in Verbindung.

---

## 6. Das heroische Zeitalter der Polarexpeditionen: Amundsen und Scott

Zwischen 1911 und 1912 konkurrierten der Norweger Roald Amundsen und der Brite Robert Falcon Scott um das Erreichen des Südpols. Ihre Entscheidungen zu Transport, Kleidung und Versorgung unterschieden sich.

| Vergleich | Amundsens Expedition | Scotts Expedition |
|---|---|---|
| Transport | 52 grönländische Hunde und Skier | Motorschlitten, Ponys, später menschliches Ziehen |
| Route | Walfischbucht und Axel-Heiberg-Gletscher | McMurdo und Beardmore-Gletscherroute |
| Kleidung und Versorgung | Pelzkleidung und geplante Rationen, darunter frisches Fleisch | Wolle und Gabardine; Probleme mit Transport und Rationen |
| Ankunft am Pol | 14. Dezember 1911; alle kehrten zurück | 17. Januar 1912, 34 Tage später; die Gruppe starb auf dem Rückweg |

```mermaid
graph TD
    A["Amundsen: Hunde und Skier"] --> V["Gleichmäßige Fortbewegung"]
    A --> P["Geplante Kleidung und Versorgung"]
    V --> WIN["Zuerst am Pol; Team kehrte zurück"]
    P --> WIN
    S["Scott: Motorschlitten und Ponys scheiterten"] --> H["Menschliches Ziehen der Schlitten"]
    H --> DEF["Hoher Energiebedarf und knappe Rationen"]
    DEF --> LOSS["Gruppe starb auf dem Rückweg"]
```

### 6.1 Logistik und Energiebedarf

Das Ziehen von Schlitten auf dem über 3.000 Meter hohen antarktischen Plateau kostet viel Energie. Der japanische Ausgangstext schätzt den täglichen Verbrauch von Scotts Mannschaft auf etwa 6.000–7.000 kcal gegenüber Rationen von rund 4.500 kcal. Daraus ergab sich ein erhebliches Energiedefizit. Amundsen nutzte stärker Skier und Hundeschlitten und plante Route, Kleidung und Versorgung zusammen.

### 6.2 Vermächtnis und Antarktisvertrag

Die von Scotts Team transportierten Glossopteris-Fossilien trugen zu den Belegen für die frühere Verbindung der Antarktis mit Gondwana bei. Nach dem Internationalen Geophysikalischen Jahr 1957–1958 unterzeichneten zwölf Staaten 1959 den Antarktisvertrag. Er verankert unter anderem die friedliche Nutzung, wissenschaftliche Zusammenarbeit und das Einfrieren territorialer Ansprüche.

---

## 7. Paläoklimatologie der Eiskerne: 800.000 Jahre Klimageschichte

Schnee verdichtet sich im Inneren der Antarktis allmählich zu Eis. Luftblasen bewahren Proben der damaligen Atmosphäre, während stabile Wasserisotope Hinweise auf die Temperatur geben.

```mermaid
flowchart LR
    SNOW["Schnee und Kondensation"] --> ISO["Stabile Isotope: Temperaturhinweise"]
    COMPACT["Verdichtung und eingeschlossene Luftblasen"] --> AIR["Zusammensetzung früherer Atmosphäre"]
    DUST["Staub und Vulkanasche"] --> DATE["Hinweise auf Umwelt und Datierung"]
```

### 7.1 Temperaturbestimmung mit stabilen Wasserisotopen

Sauerstoff (¹⁶O, ¹⁸O) und Wasserstoff (¹H, ²H oder Deuterium) besitzen stabile Isotope. Die Abweichung des Isotopenverhältnisses einer Probe vom Standard VSMOW wird in Promille angegeben:

$$\delta=\left(\frac{R_{\text{sample}}}{R_{\text{VSMOW}}}-1\right)\times1{,}000\quad[‰]$$

Beim Transport des Wasserdampfs zu den Polen führt die Rayleigh-Fraktionierung dazu, dass bei niedrigen Temperaturen weniger schwere Isotope im Niederschlag verbleiben. Für das antarktische Binnenland lässt sich die Temperaturänderung näherungsweise aus der Änderung des Deuteriumwerts ableiten:

$$\Delta T_{\text{surface}}\approx\alpha\,\Delta(\delta D)\quad(\alpha\approx0.12\sim0.16\,\text{K}/‰)$$

### 7.2 Orbitalzyklen und Treibhausgase

Der EPICA-Eiskern Dome C reicht bis 3.270 Meter und dokumentiert rund 800.000 Jahre. Der japanische Dome-Fuji-Kern erreicht 3.035 Meter und umfasst etwa 720.000 Jahre. Während der Eiszeit- und Warmzeitzyklen lag das atmosphärische CO₂ ungefähr zwischen 180 und 280 ppm. Seit der industriellen Revolution ist es auf über 420 ppm gestiegen. Die Klimaaufzeichnungen stehen mit Milanković-Zyklen in Verbindung: etwa 100.000 Jahre Exzentrizität, 41.000 Jahre Achsenneigung und rund 23.000 beziehungsweise 19.000 Jahre Präzession.

---

## 8. Klimawandel im 21. Jahrhundert und kritische Schwellen in der Antarktis

Die Erwärmung des Ozeans und der Verlust der Stützwirkung von Schelfeisen können die Stabilität der Eisschilde verändern.

### 8.1 Zirkumpolares Tiefenwasser (CDW) und basales Schmelzen

Zirkumpolares Tiefenwasser (CDW) mit etwa 1–2 °C kann auf den Schelf des Amundsenmeers gelangen und die Unterseiten der Schelfeise von Thwaites und Pine Island erreichen. Es liegt mehr als 3 °C über dem lokalen Gefrierpunkt. Der Ausgangstext beschreibt örtliche basale Schmelzraten von mehreren Dutzend Metern pro Jahr, wodurch die Stützwirkung für die Gletscher abnehmen kann.

### 8.2 Instabilität mariner Eisklippen (MICI)

Die MICI-Hypothese besagt, dass nach dem Zerfall eines Schelfeises eine etwa 1.000 Meter hohe freiliegende Eisklippe die im Ausgangstext genannte Materialfestigkeit von rund 1–2 MPa überschreiten und unter ihrem Eigengewicht kollabieren könnte. Der Ausgangstext erwähnt Szenarien mit mehr als einem Meter Meeresspiegelanstieg in diesem Jahrhundert. Mechanismus und Projektionen sind jedoch umstritten und keine sichere Vorhersage.

---

## 9. Fazit: Die Antarktis als Spiegel des Erdsystems

Eisfluss, subglaziale Lebensräume, die Bildung von AABW und die Eiskernarchive verbinden die Antarktis mit den Weltmeeren, dem Klima und dem Meeresspiegel. Die Beobachtung und das Verständnis des Kontinents helfen, langfristige Veränderungen des Erdsystems und mögliche Folgen für die menschliche Gesellschaft zu erforschen.

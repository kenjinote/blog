---
title: "Die Wissenschaft des Kaffees: Fermentation, Röstthermodynamik, Extraktionshydrodynamik und Aromenchemie"
slug: "coffee-science-chemistry-roasting-extraction-flavor-guide"
date: 2026-10-14T00:30:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags:
  - "Kaffeewissenschaft"
  - "Organische Chemie"
  - "Strömungsmechanik"
  - "Thermodynamik"
  - "Lebensmitteltechnik"
  - "Sensorik"
categories:
  - "Chemie & Physik"
  - "Lebensmittelwissenschaft"
description: "Ein umfassendes wissenschaftliches Kompendium: von der Morphologie der Kaffeekirsche über anaerobe Fermentation, Röstkinetik, Darcy-Strömung in porösen Medien bis zu TDS, SCA-Wasserchemie und retronasaler Wahrnehmung."
---

---
Eine Tasse Kaffee entsteht durch das Zusammenspiel von Pflanzenbiologie, Aufbereitung und Fermentation, Röstung, Mahlung, Extraktion, Wasserchemie und Sinneswahrnehmung. Die folgenden Modelle beschreiben einzelne Prozesse. Sie sind Vereinfachungen: Sorte, Reife, Verarbeitung, Röstprofil, Mühle und Brühmethode beeinflussen das Ergebnis gemeinsam.

```mermaid
flowchart TD
  A[Grüne Bohne und Vorläuferstoffe] --> B[Aufbereitung und Fermentation]
  B --> C[Röstung und chemische Reaktionen]
  C --> D[Mahlung und Porenströmung]
  D --> E[Extraktion und Wasserzusammensetzung]
  E --> F[Geruch, Geschmack und Mundgefühl]
```

---

### 1. Aufbau der Kaffeekirsche und Zusammensetzung der Bohne

#### 1.1 Gewebeschichten der Kaffeekirsche

Die Kaffeekirsche besitzt mehrere Gewebeschichten, die sich während Reifung und Verarbeitung verändern:

1. **Exokarp:** äußere Fruchthaut; Farbe und Beschaffenheit ändern sich mit Sorte und Reife.
2. **Mesokarp:** Fruchtfleisch mit Wasser, Zucker und organischen Säuren.
3. **Muzilage:** pektinreiche Schicht um die Samen, die bei der Nassaufbereitung teilweise entfernt wird.
4. **Endokarp (Pergamenthaut):** schützende Hülle um die Samen.
5. **Silberhäutchen:** dünne Samenschale, die sich beim Rösten teilweise löst.
6. **Endosperm:** der Samen, der nach Aufbereitung und Trocknung als Rohkaffeebohne gehandelt wird.

```mermaid
flowchart TD
  A[Exokarp] --> B[Mesokarp]
  B --> C[Pektinreiche Muzilage]
  C --> D[Endokarp: Pergamenthaut]
  D --> E[Silberhäutchen]
  E --> F[Endosperm: Kaffeebohne]
```

#### 1.2 Arabica und Canephora (Robusta) im Vergleich

*Coffea arabica* und *Coffea canephora* (im Handel meist Robusta genannt) unterscheiden sich im Mittel in Genetik und Zusammensetzung. Die folgende Tabelle fasst veröffentlichte Orientierungsbereiche für Rohkaffee zusammen. Die Werte variieren je nach Varietät, Anbauort, Ernte und Analyseverfahren; sie erlauben keine sichere Vorhersage des Geschmacks einer einzelnen Tasse.

| Bestandteil (ungefähr % der Trockenmasse) | Arabica | Canephora/Robusta |
| :--- | :---: | :---: |
| Chromosomensatz | 2n = 4x = 44 | 2n = 2x = 22 |
| Saccharose | etwa 6–9 | etwa 3–7 |
| Koffein | etwa 0,8–1,4 | etwa 1,7–4,0 |
| Chlorogensäuren | etwa 6,7–9,2 | etwa 7,1–12,1 |
| Trigonellin | etwa 0,6–1,2 | etwa 0,3–0,9 |

Im Allgemeinen enthält Canephora mehr Koffein und Chlorogensäuren, Arabica dagegen mehr Saccharose und Trigonellin. Diese Tendenzen haben Ausnahmen und bestimmen weder Qualität noch sensorische Vorliebe allein. [Übersicht zur Zusammensetzung grüner Kaffeebohnen](https://www.mdpi.com/2078-1547/7/2/19).

---

### 2. Aufbereitung und mikrobielle Fermentation

#### 2.1 Nassaufbereitung: Abbau von Pektin

Bei der Nassaufbereitung werden Fruchtfleisch und ein Teil der Muzilage entfernt. Enzyme wie Pektinmethylesterase (PME) und Polygalacturonase (PG) tragen zum Abbau pektinhaltiger Strukturen bei. Die Reaktionen sind schematisch dargestellt:

$$\text{Methylierter Pektinanteil}\xrightarrow{\text{PME}}\text{Pektinsäure}+\text{Methanol}$$

$$\text{Pektinsäure}\xrightarrow{\text{PG}}\text{kürzere Galacturonan-Ketten (besser löslich)}$$

Mikroorganismen und Prozessbedingungen unterscheiden sich von Anlage zu Anlage. Die Aufbereitungsmethode legt ein Geschmacksprofil nicht allein fest.

#### 2.2 Natural-Aufbereitung: Trocknung und Stofftransport

Bei der Natural-Aufbereitung trocknen die Kirschen mit Fruchtfleisch und Muzilage. Feuchte, Temperatur, Schichtdicke und Wenden beeinflussen die Trocknung. Stoffe können zwischen Fruchtgewebe und Samen übertreten; das Ausmaß hängt von Material und Prozess ab. Natural-Kaffee muss daher nicht zwangsläufig süßer oder fruchtiger schmecken.

#### 2.3 Kontrollierte anaerobe Fermentation

In geschlossenen Behältern wird der Sauerstoffaustausch begrenzt. Hefen und Bakterien können Zucker und andere Substrate umsetzen; die beteiligten Arten und Stoffwechselwege variieren. Eine vereinfachte Milchsäurebildung aus Glucose lässt sich so darstellen:

$$\text{C}_6\text{H}_{12}\text{O}_6\xrightarrow{\text{Glykolyse}}2\,\text{CH}_3\text{COCOO}^-+2\,\text{H}^+\xrightarrow{\text{LDH}}2\,\text{CH}_3\text{CH(OH)COO}^-\quad(\text{Lactat})$$

„Anaerob“ bezeichnet hier die kontrollierte Prozessumgebung, nicht ein einheitliches Rezept. Dauer, Temperatur, pH, Hygiene und Rohmaterial müssen gemeinsam betrachtet werden; bestimmte Aromen sind nicht garantiert.

```mermaid
flowchart LR
  A[Zucker und weitere Substrate] --> B[Mikrobielle Aktivität]
  B --> C[Organische Säuren und flüchtige Stoffe]
  B --> D[Wärme, pH- und Gasänderungen]
  C --> E[Trocknung und Bohnenentwicklung]
  D --> E
```

---

### 3. Wärmetechnik beim Rösten

#### 3.1 Wärmeübertragung in der Rösttrommel

Beim Rösten gelangt Wärme durch Kontakt, Konvektion und Strahlung an die Bohne. Eine vereinfachte Energiebilanz lautet:

$$\dot{Q}_{\text{gesamt}}=\dot{Q}_{\text{Leitung}}+\dot{Q}_{\text{Konvektion}}+\dot{Q}_{\text{Strahlung}}$$

$$\dot{Q}_{\text{Leitung}}=h_{\text{Kontakt}}A_{\text{Kontakt}}(T_{\text{Trommel}}-T_{\text{Bohne}})$$

$$\dot{Q}_{\text{Konvektion}}=h_{\text{Konvektion}}A_{\text{Bohne}}(T_{\text{Luft}}-T_{\text{Bohne}})$$

$$\dot{Q}_{\text{Strahlung}}=\sigma\epsilon_{\text{Bohne}}A_{\text{Bohne}}(T_{\text{Wand}}^4-T_{\text{Bohne}}^4)$$

Die tatsächlichen Anteile hängen unter anderem von Rösterbauart, Chargengröße, Luftstrom und Messposition ab.

#### 3.2 Wärmeleitung im Bohneninneren und erster Knack

Ein vereinfachtes kugelsymmetrisches Modell für die Temperatur im Bohneninneren ist:

$$\rho(t)c_p(T)\frac{\partial T}{\partial t}=\frac{1}{r^2}\frac{\partial}{\partial r}\left(k(T)r^2\frac{\partial T}{\partial r}\right)+\dot{q}_{\text{Reaktion}}(T)$$

Während der Röstung verliert die Bohne Wasser, bildet Gase und verändert ihre Porenstruktur. Die Erweichung der Zellwandbestandteile wird teils als glasiger Übergang beschrieben; eine einzelne Übergangstemperatur gilt jedoch nicht unabhängig von Feuchte, Zusammensetzung und Messmethode. Innendruck trägt zur Ausdehnung und Porenentwicklung bei. Der erste Knack besteht aus akustischen Ereignissen, die mit strukturellen Veränderungen zusammenhängen. Temperatur und Zeitpunkt sind keine universellen Konstanten. [Studie zur Porosität und zu thermophysikalischen Eigenschaften beim Rösten](https://doi.org/10.1016/j.jfoodeng.2024.112096).

#### 3.3 Röstverlauf: RoR und DTR

Die **Rate of Rise (RoR)** bezeichnet die zeitliche Änderung einer gemessenen Temperatur:

$$\text{RoR}=\frac{\mathrm{d}T_b}{\mathrm{d}t}\quad[^\circ\mathrm{C/min}]$$

Die **Development Time Ratio (DTR)** ist der Anteil der Entwicklungszeit nach dem ersten Knack an der Gesamtröstzeit:

$$\text{DTR}=\frac{t_{\text{gesamt}}-t_{\text{erster Knack}}}{t_{\text{gesamt}}}\times100\quad[\%]$$

Beide Kennzahlen helfen, Röstverläufe zu beschreiben und zu vergleichen. Für sich allein sagen sie die sensorische Qualität nicht voraus.

```mermaid
flowchart LR
  A[Trocknung und Wasserverlust] --> B[Chemische Reaktionen und Strukturänderung]
  B --> C[Erster Knack: akustische Ereignisse]
  C --> D[Entwicklungsphase bis zum Austrag]
  D --> E[Ergebnis hängt auch von Bohne und Röstprofil ab]
```

---

### 4. Reaktionskinetik während der Röstung

#### 4.1 Maillard-Reaktion und Strecker-Abbau

Bei der Maillard-Reaktion reagieren reduzierende Zucker mit Aminoverbindungen. Der Strecker-Abbau kann aus Aminosäuren unter anderem Aldehyde bilden. Die folgende Gleichung ist ein schematisches Beispiel und keine vollständige Reaktionsbilanz:

$$\text{R-CH(NH}_2\text{)COOH}+\text{R'-CO-CO-R''}\longrightarrow\text{R-CHO}+\text{CO}_2+\text{R-CH(NH}_2\text{)-CO-R''}$$

Die entstehenden Stoffe hängen von Vorläufern, Temperatur, Zeit und Wasseraktivität ab.

#### 4.2 Karamellisierung und thermischer Zuckerabbau

Bei hohen Temperaturen werden Zucker umgewandelt und abgebaut. Dabei entstehen zahlreiche flüchtige und nichtflüchtige Verbindungen. Karamell-, Nuss- oder Röstaromen lassen sich nicht jeweils einem einzelnen Reaktionsweg zuordnen.

#### 4.3 Chlorogensäuren und Bitterkeit

Chlorogensäuren verändern sich beim Rösten. Lactone und weitere Abbauprodukte tragen zum Geschmacksbild bei; Art und Menge richten sich nach Rohkaffee und Röstprofil. Bitterkeit und Adstringenz haben mehrere Ursachen und lassen sich nicht an einem Temperaturwert festmachen.

```mermaid
flowchart TD
  A[Zucker und Aminoverbindungen] --> B[Maillard- und Strecker-Reaktionen]
  C[Zucker] --> D[Karamellisierung und Abbau]
  E[Chlorogensäuren] --> F[Lactone und weitere Abbauprodukte]
  B --> G[Komplexes Aroma- und Geschmacksprofil]
  D --> G
  F --> G
```

---

### 5. Mahlung und Strömung im porösen Kaffeebett

#### 5.1 Partikelgrößenverteilung

Mühlen erzeugen Partikel unterschiedlicher Größe. Feine Partikel besitzen im Verhältnis zu ihrer Masse eine größere Oberfläche als grobe; tatsächliche Verteilungen hängen von Mühle, Mahlgrad, Bohne und Einstellung ab. Eine bimodale Verteilung ist möglich, aber nicht für jede Mühle und jeden Kaffee zwingend.

```mermaid
flowchart LR
  A[Kaffeebohne] --> B[Mahlung]
  B --> C[Grobe Partikel: längere Transportwege]
  B --> D[Feine Partikel: größere spezifische Oberfläche]
  C --> E[Gemeinsame Extraktion im Kaffeebett]
  D --> E
```

#### 5.2 Darcy-Gesetz und Kozeny-Carman-Beziehung

Unter vereinfachten Bedingungen beschreibt das Darcy-Gesetz die Strömung durch ein poröses Bett:

$$Q=\frac{-k_pA}{\mu}\frac{\Delta P}{L}$$

Eine idealisierte Beziehung für die Permeabilität lautet:

$$k_p=\frac{\epsilon^3}{K_{\text{CK}}S_v^2(1-\epsilon)^2}$$

Reale Kaffeebetten sind heterogen; die Gleichungen sind Modelle und keine genaue Vorhersage jeder Extraktion.

#### 5.3 Wasserkanäle und ungleichmäßige Extraktion

Risse, Verteilung des Kaffeemehls, Verdichtung und Durchfluss können zu lokal unterschiedlichen Kontaktzeiten führen. Solche Effekte werden häufig als Channeling bezeichnet. Sie können die Extraktion ungleichmäßiger machen, ihre sensorische Wirkung hängt aber vom gesamten Brühvorgang ab.

```mermaid
flowchart LR
  A[Ungleichmäßige Verteilung oder Riss] --> B[Lokale Unterschiede im Widerstand]
  B --> C[Unterschiedliche Fließwege]
  C --> D[Ungleichmäßiger Kontakt mit Wasser]
```

---

### 6. Extraktion und Stofftransport

#### 6.1 Innere Diffusion nach dem zweiten Fickschen Gesetz

Ein vereinfachtes Modell der radialen Diffusion in einem kugelförmigen Partikel ist:

$$\frac{\partial C}{\partial t}=D_{\text{eff}}\left(\frac{\partial^2C}{\partial r^2}+\frac{2}{r}\frac{\partial C}{\partial r}\right)$$

Der effektive Diffusionskoeffizient kann Porosität, Verengungen und Weglänge zusammenfassen:

$$D_{\text{eff}}=D_0\frac{\epsilon_pK_c}{\tau}$$

Für verdünnte Lösungen beschreibt die Stokes-Einstein-Gleichung einen Zusammenhang zwischen Diffusion, Temperatur und Viskosität:

$$D_0=\frac{k_BT}{6\pi\mu r_H}$$

Diese Modelle vereinfachen die komplexe Struktur des Kaffeepartikels und die wechselnde Zusammensetzung des Getränks.

#### 6.2 Reihenfolge der Extraktion

Löslichkeit, Molekülgröße, Temperatur und Strömung beeinflussen, wann einzelne Stoffe in die Flüssigkeit übergehen. Es gibt keine feste Phasenfolge, die unabhängig von Mahlgrad und Brühmethode für jede Tasse gilt.

```mermaid
flowchart LR
  A[Wasser benetzt Partikel] --> B[Benetzbare und leicht lösliche Stoffe gehen über]
  B --> C[Diffusion aus dem Partikelinneren]
  C --> D[Zeit, Temperatur und Durchfluss verändern das Profil]
```

---

### 7. Messung: TDS und Extraktionsausbeute

#### 7.1 Gelöste Stoffe und Refraktometrie

TDS bezeichnet den Anteil gelöster Stoffe im Getränk. Als Massenanteil lässt er sich vereinfacht ausdrücken:

$$\text{TDS}=\frac{M_{\text{gelöste Stoffe}}}{M_{\text{Getränk}}}\times100\quad[\%]$$

Refraktometer schätzen den Gehalt anhand des Brechungsverhaltens. Der Zusammenhang erfordert eine Kalibrierung für die jeweilige Anwendung:

$$n_{\text{Flüssigkeit}}=n_{\text{Prisma}}\sin\theta_c$$

#### 7.2 Definition der Extraktionsausbeute (EY)

Die Extraktionsausbeute schätzt, welcher Anteil der trockenen Kaffeemehl-Dosis im Getränk gelöst vorliegt:

$$\text{EY}=\frac{M_{\text{Getränk}}\times\text{TDS}}{M_{\text{Dosis}}}\quad[\%]$$

Referenzbereiche können beim Vergleichen von Rezepten nützlich sein, sind aber weder ein universelles Geschmacksoptimum noch eine Garantie für sensorische Vorliebe.

```mermaid
flowchart TD
  A[Dosis und Wasser] --> B[Getränk zubereiten und Probe mischen]
  B --> C[TDS mit kalibriertem Refraktometer messen]
  C --> D[EY aus Getränkemasse und Dosis berechnen]
  D --> E[Messwert im Kontext der Brühmethode verkosten]
```

---

### 8. Wasserchemie und Säure-Base-Gleichgewichte

#### 8.1 Calcium, Magnesium und Inhaltsstoffe

Gelöste Ionen beeinflussen Wechselwirkungen und Extraktion. Die Wirkung hängt von Konzentration und Gesamtzusammensetzung des Wassers ab. Vereinfachungen wie „Magnesium für Aroma, Calcium für Körper“ sind keine allgemeingültigen Regeln.

#### 8.2 Bicarbonat als Puffer

Bicarbonat kann mit Säuren reagieren und Änderungen des pH-Werts abpuffern. Eine vereinfachte Gleichung lautet:

$$\text{HCO}_3^-+\text{H}_3\text{O}^+\rightleftharpoons\text{H}_2\text{CO}_3+\text{H}_2\text{O}\rightleftharpoons2\,\text{H}_2\text{O}+\text{CO}_2\uparrow$$

Die wahrgenommene Säure hängt neben dem Wasser auch von Kaffee und Zubereitung ab.

#### 8.3 Historische Wasserempfehlungen der SCA

Veröffentlichte Empfehlungen sind zeitgebunden und nicht mit einem universellen chemischen Optimum gleichzusetzen. Eine historische Spezifikation der Specialty Coffee Association of America (SCAA) von 2009 nannte unter anderem einen TDS-Zielwert von 150 mg/L (zulässiger Bereich 75–250 mg/L), Calciumhärte mit Zielwert 68 mg/L (17–85 mg/L), eine Alkalinität nahe 40 mg/L als CaCO₃ sowie pH 7,0 (6,5–7,5). Für eine aktuelle formale Anwendung sollte die jeweils gültige Fassung direkt geprüft werden. [Historisches Wasserstandard-Dokument von 2009](https://static1.squarespace.com/static/587af1d4db29d69a1a226b95/t/62d5e2682f806f1ecf0501d4/1658184296410/SCAE%2Bwater-standards.pdf).

```mermaid
flowchart TD
  A[Brühwasser] --> B[Calcium und Magnesium: Wechselwirkungen]
  A --> C[Bicarbonat: Pufferkapazität]
  B --> D[Gesamtzusammensetzung]
  C --> D
  D --> E[Extraktion und Wahrnehmung hängen auch von Kaffee und Methode ab]
```

---

### 9. Aromastoffe und sensorische Wahrnehmung

#### 9.1 Flüchtige Stoffe und Geruchsschwellen

Geruchswirkung hängt von Stoffkonzentration, Geruchsschwelle und Messmatrix ab. Die folgende Auswahl nennt ungefähre in der Literatur berichtete Luftschwellen; Werte können je nach Messmethode und Quelle abweichen.

| Verbindung | Häufig beschriebener Geruch | Ungefähre Schwelle in Luft |
| :--- | :--- | :---: |
| 2-Furfurylthiol | röstkaffeeartig, schwefelig | 0,01–0,02 ng/L |
| 2-Ethyl-3,5-dimethylpyrazin | röstig, nussig | 0,007–0,014 ng/L |
| 3-Methylbutanal | malzig, fruchtig | 2–4 ng/L |
| 4-Vinylguaiacol | würzig, nelkenartig | 0,4–0,8 ng/L |

Die Werte allein beschreiben weder die Gesamtqualität noch die Frische eines Kaffees. [Übersicht zu flüchtigen Kaffeearomen und Geruchsschwellen](https://pmc.ncbi.nlm.nih.gov/articles/PMC8346979/). Eine Untersuchung verknüpft Veränderungen von 2-Furfurylthiol mit Reaktionen während der Lagerung; der Verlust dieses Stoffes erklärt den Frischeverlust nicht allein. [Studie zu Thiolen und Melanoidinen](https://pubmed.ncbi.nlm.nih.gov/11782201/).

#### 9.2 Orthonasale und retronasale Wahrnehmung

Beim Riechen an der Tasse gelangen flüchtige Stoffe orthonasal in die Nase. Beim Trinken können sie retronasal aus dem Mundraum zur Riechschleimhaut gelangen. Das Gehirn verbindet Geruch, Geschmack und Mundgefühl zu einem Gesamteindruck.

```mermaid
flowchart LR
  A[Kaffee in der Tasse] --> B[Orthonasales Riechen]
  A --> C[Geschmack und Mundgefühl]
  C --> D[Retronasales Riechen beim Trinken]
  B --> E[Sensorische Integration]
  D --> E
  C --> E
```

#### 9.3 Das WCR/SCA Coffee Taster's Flavor Wheel

Das 2016 gemeinsam mit World Coffee Research entwickelte Coffee Taster's Flavor Wheel bietet eine abgestufte gemeinsame Sprache für sensorische Beschreibungen. Es ist ein Hilfsmittel für die Verkostung, kein Messgerät und kein Beweis dafür, dass eine persönliche Assoziation eine eindeutige chemische Tatsache ist. [Offizielle Flavor-Wheel-Seite der SCA](https://sca.coffee/store/flavor-wheel).

```mermaid
flowchart LR
  A[Allgemeine sensorische Kategorie] --> B[Präzisere Beschreibung]
  B --> C[Individuelle Verkostungsnotiz]
  C --> D[Gemeinsame Sprache, keine automatische Messung]
```

---

### 10. Fazit: Das Zusammenspiel von Physik und Chemie

Die Eigenschaften einer Tasse entstehen entlang einer Kette von biologischen, mikrobiellen, thermischen, chemischen und sensorischen Prozessen. Gleichungen und Messwerte helfen, einzelne Zusammenhänge zu beschreiben. Sie ersetzen weder die Vielfalt des Rohkaffees noch die Verkostung und die Vorlieben der Menschen.

## Literatur und weiterführende Quellen

- [Übersicht zur Zusammensetzung grüner Kaffeebohnen](https://www.mdpi.com/2078-1547/7/2/19)
- [Übersicht zur Fermentation und zu Mikroorganismen im Kaffee](https://doi.org/10.1016/J.AFRES.2022.100253)
- [Abbau von Chlorogensäuren beim Rösten](https://pubs.acs.org/doi/10.1021/jf102110u)
- [Modell zur Kaffeeextraktion, University of California, Davis](https://escholarship.org/uc/item/8cd8n7j8)
- [Historisches Wasserstandard-Dokument von 2009](https://static1.squarespace.com/static/587af1d4db29d69a1a226b95/t/62d5e2682f806f1ecf0501d4/1658184296410/SCAE%2Bwater-standards.pdf)
- [SCA Coffee Taster's Flavor Wheel](https://sca.coffee/store/flavor-wheel)
- [Übersicht zu flüchtigen Kaffeearomen und Geruchsschwellen](https://pmc.ncbi.nlm.nih.gov/articles/PMC8346979/)
- [Studie zu Thiolen und Melanoidinen](https://pubmed.ncbi.nlm.nih.gov/11782201/)

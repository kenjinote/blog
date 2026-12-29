---
title: "Wie innere Uhren einen Tagesrhythmus erzeugen: Chronobiologie und molekulare Oszillatoren"
description: "Einführung in die Geschichte der circadianen Uhr, TTFL, mathematische Oszillatoren, KaiABC, Temperaturkompensation und Lichtsignale."
slug: "circadian-rhythms-molecular-clock-ttfl-kaiabc-cyanobacteria-temperature-compensation"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Wissenschaft"
tags:
  - "Chronobiologie"
  - "Molekularbiologie"
  - "Systembiologie"
  - "Nichtlineare Dynamik"
  - "Biologie"
math: true
draft: false
---

Verlieren Organismen in dauerhafter Dunkelheit ihr Gefühl für Tag und Nacht? Viele untersuchte Pflanzen, Tiere und Mikroorganismen zeigen auch dann innere Rhythmen nahe 24 Stunden, wenn gewohnte tägliche Zeitsignale fehlen. Diese Rhythmen heißen circadian. Das bedeutet weder, dass jede Funktion bei jeder Art derselben Uhr folgt, noch dass die Rhythmen unbeeinflusst von der Umwelt bleiben.

Die Chronobiologie stellt grundlegende Fragen: Wie entsteht ein Rhythmus, dessen Periode viel länger ist als die Reaktionszeiten einzelner chemischer Schritte? Wie bleibt er stabil? Und weshalb verändert sich die Periodendauer bei Temperaturänderungen oft weniger stark als die Geschwindigkeit einzelner Reaktionen? Dieser Beitrag stellt wichtige Modelle und Beispiele vor und unterscheidet experimentelle Befunde von Erklärungsmodellen.

---

## 1. Von der Mimose im Dunkeln zu Mutationen bei der Fruchtfliege

### 1.1 De Mairans Experiment und die Freilaufperiode $\tau$

Der französische Astronom Jean-Jacques d'Ortous de Mairan stellte 1729 eine Mimose (*Mimosa pudica*) ins Dunkle und beobachtete, dass ihre Blätter weiterhin einem täglichen Bewegungsmuster folgten. Das stützte die Annahme, dass Blattbewegungen nicht allein eine unmittelbare Reaktion auf Sonnenlicht sind. Die historische Beobachtung allein erklärt jedoch noch nicht den heutigen molekularen Mechanismus der Uhr.

Spätere Untersuchungen, unter anderem von Augustin Pyramus de Candolle, zeigten, dass die Periode der Blattbewegung unter konstanten Bedingungen von genau 24 Stunden abweichen kann. Die in Abwesenheit regelmäßiger äußerer Zeitsignale beobachtete Eigenperiode heißt Freilaufperiode und wird mit $\tau$ bezeichnet. Sie variiert je nach Art, Individuum und Versuchsbedingungen; Werte wie 23,5 oder 24,2 Stunden sind daher Näherungen und keine Konstanten für alle Menschen.

Licht, Temperatur und etwa auch der Zeitpunkt der Nahrungsaufnahme können als Zeitgeber die innere Uhr mit der Umwelt synchronisieren. Ein fortbestehender Rhythmus unter konstanten Bedingungen spricht für einen endogenen Oszillator. Franz Halberg prägte den Begriff „circadian“, abgeleitet von lateinisch *circa* und *dies* („ungefähr ein Tag“).

### 1.2 Mutationen im `period`-Gen der Fruchtfliege

1971 beschrieben Ronald Konopka und Seymour Benzer Mutationen im Gen `period` der Fruchtfliege (*Drosophila melanogaster*), die den Tagesrhythmus veränderten: Eine Mutation ließ den erkennbaren Rhythmus verschwinden, eine verkürzte die Periode und eine andere verlängerte sie. Die Befunde zeigten, dass ein Gen das Timing eines täglichen Verhaltens beeinflussen kann; sie bedeuteten nicht, dass die Uhr nur aus einem Gen besteht.

In den 1980er-Jahren wurde das Gen kloniert. Später wurden weitere Gene und Proteine entdeckt, die an molekularen Uhren beteiligt sind. Jeffrey Hall, Michael Rosbash und Michael Young erhielten 2017 den Nobelpreis für Physiologie oder Medizin für Entdeckungen zu den molekularen Mechanismen der circadianen Uhr, nicht für eine vollständige Erklärung aller heutigen Details.

---

## 2. Transkriptions-Translations-Rückkopplung (TTFL)

### 2.1 Kernschleife: CLOCK:BMAL1 und PER:CRY

In Säugetierzellen aktiviert CLOCK:BMAL1 als Transkriptionsfaktor unter anderem Gene wie `Per` und `Cry`, indem der Komplex an regulatorische DNA-Abschnitte wie E-Boxen bindet. Nach der Translation sammeln sich PER- und CRY-Proteine an, interagieren mit weiteren Proteinen und hemmen schließlich die Aktivität von CLOCK:BMAL1. Verzögerungen durch Transkription, Translation, chemische Modifikationen, Transport und Proteinabbau trennen Aktivierung und Hemmung zeitlich.

```mermaid
flowchart TD
 A["CLOCK:BMAL1 aktiviert Transkription"] --> B["Per- und Cry-mRNA"] --> C["Translation und Anreicherung von PER und CRY"] --> D["Modifikation und Transport der Proteine"] --> E["Hemmung von CLOCK:BMAL1"] --> F["Proteinabbau und Ende der Hemmung"] --> A
```

Kinasen wie CK1δ/ε regulieren Stabilität und zeitlichen Verlauf von PER; auch der Abbau durch das Proteasom spielt eine Rolle. Die Einzelheiten unterscheiden sich zwischen Geweben und Arten. Das Säugetiermodell ist kein einheitlicher Bauplan für alle Eukaryoten.

### 2.2 Familiäres Schlafphasen-Syndrom (FASPS)

Bei einigen Familien mit familiär vorverlagerter Schlafphase wurden Varianten von Uhrgenen gefunden, darunter Varianten in `PER2` oder `CK1δ`. Eine molekulare Veränderung kann das Timing eines Rhythmus beeinflussen. Der Zusammenhang hängt aber von Variante sowie genetischem und umweltbedingtem Kontext ab; einzelne Familienbefunde lassen sich nicht auf alle Menschen übertragen.

### 2.3 Hilfsschleifen und zeitliche Phasen der Genexpression

Die Signalwege REV-ERB und ROR regulieren über RORE-Elemente die Expression von `Bmal1`; Faktoren wie DBP und NFIL3 wirken über D-Box-Elemente auf weitere Gene. Zusammen mit der Kernschleife koordinieren diese Rückkopplungen die Genexpression. Der Anteil rhythmisch exprimierter Gene hängt von Organ, Messmethode und Definition eines Rhythmus ab; ein einzelner Prozentwert gilt nicht für jedes Gewebe.

---

## 3. Mathematische Biologie genetischer Oszillatoren

### 3.1 Warum eine einfache Zweivariablen-Rückkopplung nicht genügt

Ein vereinfachtes Modell mit mRNA $M$ und einem hemmenden Protein $P$ lautet:

$$\frac{dM}{dt} = f(P) - \gamma_M M \equiv F_1(M, P)$$

$$\frac{dP}{dt} = k_s M - \gamma_P P \equiv F_2(M, P)$$

Bei negativer Rückkopplung gilt $f'(P)<0$. Die Divergenz des Vektorfelds im Phasenraum ist daher:

$$\nabla \cdot \mathbf{F} = \frac{\partial F_1}{\partial M} + \frac{\partial F_2}{\partial P} = -\gamma_M - \gamma_P < 0$$

Unter den Voraussetzungen des Bendixson-Kriteriums gibt es in einem geeigneten einfach zusammenhängenden Gebiet eines solchen zweidimensionalen Modells keinen geschlossenen periodischen Orbit, wenn die Divergenz überall ungleich null ist und ihr Vorzeichen nicht wechselt. Für eine angenommene geschlossene Bahn wäre der Fluss durch die Bahn null, da das Vektorfeld tangential verläuft. Nach dem Satz von Green müsste dann gelten:

$$\iint_{\Omega} (\nabla \cdot \mathbf{F}) \, dM dP = \oint_{\Gamma} (\mathbf{F} \cdot \mathbf{n}) \, ds = 0$$

Das widerspricht einer überall negativen Divergenz. Dies ist eine Aussage über das Modell und seine Voraussetzungen, kein Beweis dafür, dass jede biologische Oszillation mit zwei Zustandsvariablen ausgeschlossen ist.

Am Gleichgewichtspunkt lautet die Jacobi-Matrix:

$$J = \begin{pmatrix} -\gamma_M & f'(P^*) \\ k_s & -\gamma_P \end{pmatrix}$$

Ihre Spur und Determinante sind:

$$\operatorname{Tr}(J) = -(\gamma_M + \gamma_P) < 0, \qquad \det(J) = \gamma_M \gamma_P - k_s f'(P^*) > 0$$

Das spricht für lokale Stabilität des Gleichgewichts im linearisierten Modell. In ausführlicheren Modellen hängt die Entstehung von Schwingungen von Netzwerkstruktur und Parametern ab; sie wird nicht allein durch einen Hill-Koeffizienten bestimmt.

### 3.2 Goodwin-Oszillator und Goldbeter-Modell

Zwischenstufen und Verzögerungen durch Modifikation, Transport und Abbau ermöglichen reichere Dynamik als eine Zweivariablen-Schleife. Brian Goodwin schlug ein frühes Modell eines genetischen Oszillators vor; Albert Goldbeter entwickelte Modelle der circadianen Uhr mit mRNA und Protein im Zytoplasma und Zellkern. Ein vereinfachtes Gleichungssystem lautet:

$$\frac{dM}{dt} = \frac{v_s K_I^n}{K_I^n + P_N^n} - v_m \frac{M}{K_m + M}, \qquad \frac{dP_C}{dt} = k_s M - v_d \frac{P_C}{K_d + P_C} - k_1 P_C + k_2 P_N, \qquad \frac{dP_N}{dt} = k_1 P_C - k_2 P_N$$

Dabei steht $M$ für mRNA, $P_C$ für zytoplasmatisches Protein und $P_N$ für Protein im Zellkern. Die Parameter beschreiben Transkription, Translation, Abbau und Transport. Diese Modellform ist eine Vereinfachung und keine vollständige Beschreibung der Säugetieruhr.

### 3.3 Schwingungsbedingungen und Grenzen des Goodwin-Modells

In bestimmten vereinfachten linearen Ketten mit drei Stufen kann ein ausreichender Rückkopplungsgewinn zusammen mit einer Verzögerung die Stabilität des Gleichgewichts aufheben. Für einen symmetrischen Modellfall kann die charakteristische Gleichung lauten:

$$(\lambda + k)^3 + g = 0$$

Die Phasenbedingung an der Hopf-Schwelle ergibt in diesem Beispiel:

$$\cos\left(\frac{\pi}{3}\right) = \frac{1}{2} \implies \frac{g}{k^3} \ge \sec^3\left(\frac{\pi}{3}\right) = 2^3 = 8$$

Eine Bedingung wie $n>8$ gilt nur für eine bestimmte Version des Goodwin-Modells mit Annahmen zu linearem Abbau und Verzögerung. Sie ist kein allgemeines Gesetz biologischer Uhren. Enzymsättigung, zusätzliche Rückkopplungen, gegenseitige Hemmung und stöchiometrische Sequestrierung können die Oszillationsbedingungen verändern. In einem Modell für die Bindung eines Aktivators an einen Inhibitor lässt sich die freie Aktivator-Konzentration näherungsweise so ausdrücken:

$$A_{\text{free}} = \frac{1}{2}\left[ (A_T - I_T - K_d) + \sqrt{(A_T - I_T - K_d)^2 + 4 A_T K_d} \right]$$

Starke Bindung nahe dem stöchiometrischen Äquivalenzpunkt kann eine steile Antwort erzeugen. Das bedeutet jedoch nicht, dass dieser Mechanismus allein jede circadiane Uhr erklärt.

---

## 4. Die KaiABC-Uhr bei Cyanobakterien

### 4.1 Entdeckung der `kaiABC`-Gene

Die Gene `kaiA`, `kaiB` und `kaiC` tragen bei einigen Cyanobakterien, darunter *Synechococcus elongatus*, zur circadianen Regulation bei. Die Proteine arbeiten in einem zellulären Netzwerk, das mit Genexpression und den Ausgaben der Uhr wechselwirkt.

### 4.2 Rekonstitution der Schwingung im Reagenzglas

2005 rekonstituierten Nakajima und Kollegen eine Oszillation der KaiC-Phosphorylierung in vitro, indem sie gereinigte Proteine KaiA, KaiB und KaiC mit ATP und den erforderlichen Reaktionsbestandteilen mischten. Für diese biochemische Oszillation im Reagenzglas waren weder DNA noch mRNA nötig. Die Ausgänge der Uhr in der Zelle umfassen jedoch weitere Prozesse.

### 4.3 Phosphorylierungszyklus und Synchronisierung

Das Phosphorylierungsmuster von KaiC verändert sich im Verlauf des Zyklus. Wechselwirkungen mit KaiA und KaiB beeinflussen den Übergang zwischen Phosphorylierungs- und Dephosphorylierungszuständen. Wechselwirkungen zwischen den Molekülen tragen zur Synchronisierung bei. Strukturelle Einzelheiten und Raten hängen vom Versuchsaufbau ab; KaiC sollte daher nicht ohne Einschränkung als „langsamste ATPase der Natur“ bezeichnet oder mit einem festen ATP-Verbrauch für alle Bedingungen beschrieben werden.

```mermaid
flowchart LR
 U["Unphosphoryliertes KaiC"] --> T["Phosphorylierung an Thr"] --> ST["Phosphorylierung an Thr und Ser"] --> S["Dephosphorylierung an Thr"] --> U
 A["KaiA"] -->|"fördert Phosphorylierung in Zyklusphasen"| U
 B["KaiB"] -->|"reguliert den Nachtkomplex mit"| ST
```

---

## 5. Temperaturkompensation und $Q_{10}$

### 5.1 Das Arrhenius-Paradoxon

Viele chemische Reaktionen werden bei steigender Temperatur schneller. Die Arrhenius-Gleichung beschreibt die Abhängigkeit der Geschwindigkeitskonstante $k$ von der absoluten Temperatur $T$:

$$k(T) = A \exp\left(-\frac{E_a}{R T}\right)$$

Der Temperaturkoeffizient für eine Erhöhung um zehn Grad wird näherungsweise so definiert:

$$Q_{10} = \left(\frac{k(T + 10)}{k(T)}\right) = \exp\left(\frac{10 E_a}{R T (T + 10)}\right)$$

Für eine einzelne Reaktion kann der Koeffizient bei typischen Beispielwerten etwa 2 oder 3 betragen. Er hängt jedoch von der Reaktion und dem Temperaturbereich ab; ein einziger Wert gilt nicht für alle Prozesse.

$$Q_{10} \approx \exp\left(\frac{10 \times 60,000}{8.314 \times 300 \times 310}\right) \approx e^{0.78} \approx 2.2 \quad (\text{häufig etwa } Q_{10} \approx 2.0\text{–}3.0)$$

Temperaturkompensation bedeutet, dass sich die Periode bestimmter circadianer Uhren innerhalb eines physiologischen Temperaturbereichs weniger stark ändert als die Geschwindigkeit einzelner Reaktionen. $Q_{10}$ ist nicht bei jeder Art oder Temperatur exakt 1,0.

$$Q_{10} = \frac{\tau(T)}{\tau(T + 10^\circ\text{C})} \approx 0.95 \text{–} 1.05 \quad (\text{nahe } 1.0)$$

### 5.2 Hypothese des gegensinnigen Ausgleichs

Peter Ruoff schlug vor, dass Prozesse mit gegensätzlichem Einfluss auf die Periodendauer ihre Temperatureffekte ausgleichen können. Mit dem Periodenkontrollkoeffizienten $C_i^\tau$ eines Reaktionsschritts gilt:

$$\frac{d \ln \tau}{d T} = \sum_{i=1}^{N} \left(\frac{\partial \ln \tau}{\partial \ln k_i}\right) \frac{d \ln k_i}{d T} = \frac{1}{R T^2} \sum_{i=1}^{N} C_i^{\tau} E_{a,i}$$

Der Kontrollkoeffizient ist definiert als:

$$C_i^{\tau} \equiv \frac{\partial \ln \tau}{\partial \ln k_i} = \frac{k_i}{\tau} \frac{\partial \tau}{\partial k_i}$$

Im betrachteten Modell gilt:

$$\sum_{i=1}^{N} C_i^{\tau} = -1$$

Beiträge, die den Zyklus beschleunigen oder verlangsamen, können sich näherungsweise aufheben:

$$\sum_{i=1}^{N} C_i^{\tau} E_{a,i} = \sum_{i \in \text{beschleunigende Prozesse}} |C_i^{\tau}| (-E_{a,i}) + \sum_{j \in \text{verlangsamende Prozesse}} C_j^{\tau} E_{a,j} \approx 0$$

Dies ist ein Erklärungsansatz auf Netzwerkebene, keine nachgewiesene Einzelerklärung für sämtliche Uhren.

### 5.3 Protein- und enzymbezogene Mechanismen

Studien an KaiC zeigen, dass dessen ATPase-Aktivität mit dem Timing der cyanobakteriellen Uhr zusammenhängt und unter bestimmten Versuchsbedingungen temperaturkompensiert sein kann. In Säugetierzellen wurde die CK1δ/ε-abhängige Phosphorylierung von PER2 als ein möglicher Beitrag zur Periodenbestimmung und Temperaturkompensation untersucht. Mechanismen unterscheiden sich je nach Art und Bedingungen; die Temperaturkompensation bleibt Gegenstand der Forschung.

---

## 6. Licht, suprachiasmatischer Nukleus und Chronomedizin

### 6.1 Licht und Phasenreaktionskurve

Lichtempfindliche Netzhautzellen, darunter melanopsinhaltige intrinsisch photosensitive retinale Ganglienzellen, übermitteln Lichtinformationen über den retinohypothalamischen Trakt an den suprachiasmatischen Nukleus (SCN). Licht kann die Phase der inneren Uhr verschieben. Richtung und Ausmaß hängen unter anderem von Zeitpunkt, Intensität und Spektrum ab und werden mit einer Phasenreaktionskurve (PRC) beschrieben.

### 6.2 Synchronisierung des SCN und Jetlag

Der SCN enthält ein Netzwerk rhythmischer Nervenzellen. Lokale Signale wie VIP und AVP tragen zur Koordination bei; periphere Uhren werden zusätzlich von Signalen wie Essenszeiten beeinflusst. Jetlag entsteht, wenn sich innere Uhren nicht alle gleich schnell an eine neue Zeitzone anpassen. Er lässt sich nicht allein als einfacher Unterschied zwischen SCN und Leber oder Darm erklären.

### 6.3 Chronomedizin und Therapiezeitpunkt

Die Chronomedizin untersucht, wie der Zeitpunkt einer Behandlung Wirksamkeit und Nebenwirkungen beeinflussen kann. Klinische Ergebnisse unterscheiden sich je nach Erkrankung, Arzneimittel und Studiendesign. Eine monozentrische Beobachtungsstudie berichtete beispielsweise einen Zusammenhang zwischen der Tageszeit bestimmter Immuncheckpoint-Infusionen und den Ergebnissen bei fortgeschrittenem Melanom. Sie belegt weder Kausalität noch eine Verdopplung des Überlebens und rechtfertigt keine Änderung der Behandlungszeiten ohne ärztliche Beratung. Ein optimaler Zeitpunkt muss in geeigneten klinischen Studien geprüft werden.

---

## 7. Schluss: ein innerer Rhythmus im Austausch mit der Umwelt

Circadiane Uhren zeigen, wie Netzwerke aus Genen und Proteinen anhaltende Rhythmen erzeugen und mit Licht und Umwelt synchronisieren können. TTFL und KaiABC veranschaulichen unterschiedliche Uhrenmechanismen. Temperaturkompensation kann aus dem Zusammenspiel mehrerer Prozesse entstehen. Einzelheiten hängen von Art, Gewebe und Bedingungen ab; Laborbefunde sind von klinischen Ergebnissen zu unterscheiden.

## Literaturhinweise

- [Rekonstitution der KaiC-Phosphorylierung in vitro, Science (2005)](https://pubmed.ncbi.nlm.nih.gov/15831759/)
- [KaiC-ATPase-Aktivität und cyanobakterielle Uhr (2007)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2042214/)
- [CK1ε/δ-abhängige Phosphorylierung und Periodenbestimmung (2009)](https://sys-pharm.m.u-tokyo.ac.jp/pdf/Isojima_2009.pdf)
- [Beobachtungsstudie zum Zeitpunkt der Immuntherapie bei Melanom (2021)](https://pubmed.ncbi.nlm.nih.gov/34780711/)

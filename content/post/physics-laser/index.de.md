---
title: "Physik: Funktionsweise des Lasers - Stimulierte Emission, Besetzungsinversion und optische Verstärkung"
description: "Erforschen Sie die Quantenphysik des Lasers: Einsteins Strahlungsprozesse, Besetzungsinversion, optische Resonatoren, Ratengleichungen und Ultrakurzpulslaser."
slug: "physics-laser"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["laser", "optics", "quantum"]
---

# Physik: Funktionsweise des Lasers - Stimulierte Emission, Besetzungsinversion und optische Verstärkung

Laser werden in vielen Bereichen eingesetzt, etwa in der Glasfaserkommunikation, beim Lesen von Barcodes, in der Medizin, in der Materialbearbeitung und bei LiDAR.

„LASER“ ist ein Akronym für „Light Amplification by Stimulated Emission of Radiation“ (Lichtverstärkung durch stimulierte Emission von Strahlung).

Dieser Artikel erklärt drei Grundlagen des Laserbetriebs: stimulierte Emission, Besetzungsinversion und optischer Resonator.

## 1. Licht und Atome: Absorption, spontane und stimulierte Emission

In einer Arbeit von 1917 behandelte Albert Einstein die Wechselwirkung von Strahlung und Materie und führte Koeffizienten für Absorption, spontane und stimulierte Emission ein ([Arbeit](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf)). Für das Verständnis von Lasern ist es wichtig, diese Vorgänge zu unterscheiden.

### Absorption
Befindet sich ein Atom im niedrigeren Energiezustand ($E_1$), kann es Licht absorbieren, dessen Energie der Übergangsdifferenz $h\nu=E_2-E_1$ entspricht, und in den höheren Zustand ($E_2$) übergehen. Dabei ist $h$ das Plancksche Wirkungsquantum und $\nu$ die Lichtfrequenz.

### Spontane Emission
Ein angeregtes Atom kann mit einer gewissen Wahrscheinlichkeit ohne Anregung durch ein äußeres Lichtfeld in einen niedrigeren Energiezustand übergehen und Licht mit der der Energiedifferenz entsprechenden Energie aussenden. Diese Emission ist nicht phasenstarr an ein einfallendes Feld gekoppelt; Winkel- und Polarisationsverteilungen hängen vom Übergang und der Umgebung ab. Spontane Emission spielt bei Fluoreszenz eine Rolle. Sonnenlicht ist jedoch Wärmestrahlung heißer Materie und lässt sich nicht einfach als spontane Emission isolierter Atome erklären.

### Stimulierte Emission
Stimulierte Emission ist zentral für den Laserbetrieb. Trifft Licht mit der Übergangsenergie $h\nu=E_2-E_1$ auf ein Atom im angeregten Zustand $E_2$, kann das Atom in den niedrigeren Zustand $E_1$ übergehen und Licht aussenden. In der quantenmechanischen Beschreibung kommt diese Emission zum selben optischen Modus wie das anregende Feld hinzu und erhöht dessen Photonenzahl. Phasenbeziehung, Ausbreitungsrichtung und Polarisation hängen vom Feldmodus und vom Übergang ab. Dieser Prozess ermöglicht die optische Verstärkung.

```mermaid
flowchart TD
    A["Atom im angeregten Zustand"] --> B["Einfallendes Licht in einem optischen Modus"]
    B --> C["Stimulierte Emission fügt Licht zum selben Modus hinzu"]
    C --> D["Dieser optische Modus wird verstärkt"]
```

## 2. Besetzungsinversion: Voraussetzung für optischen Nettogewinn

Damit ein Lasermedium optischen Nettogewinn liefert, muss die stimulierte Emission bei dem verwendeten Übergang die Absorption überwiegen. Im thermischen Gleichgewicht ist das niedrigere Energieniveau nach der Boltzmann-Verteilung meist stärker besetzt, sodass die Absorption überwiegt. In einem einfachen Zweiniveaumodell mit gleicher Entartung wird die Inversion durch eine größere Besetzung des oberen als des unteren Niveaus dargestellt: $N_2>N_1$. Bei realen Lasern spielen auch die Entartung der Niveaus und die Übergangsstärken eine Rolle; entscheidend ist der Nettogewinn am Laserübergang.

### Anregung (Pumpen)
Für eine Inversion muss dem Medium von außen Energie zugeführt werden, damit es aus dem thermischen Gleichgewicht gebracht wird. Dies nennt man Pumpen. Dazu zählen optisches Pumpen mit einer Lampe oder einem anderen Laser, elektrisches Pumpen durch Entladung oder Stromeinspeisung sowie chemisches Pumpen mit Energie aus einer chemischen Reaktion.

### Drei- und Vier-Niveau-Systeme
Der Rubinlaser ist ein typisches Beispiel für ein Drei-Niveau-System. Atome werden aus dem Grundzustand auf ein höheres Niveau gepumpt und relaxieren rasch auf ein metastabiles oberes Laserniveau. Der Laserübergang führt von dort zurück in den Grundzustand. Da der untere Laserzustand der Grundzustand ist, muss ein großer Anteil der Atome gepumpt werden, um eine Inversion zu erreichen.

Der Nd:YAG-Laser ist ein typisches Vier-Niveau-System. Gepumpte Atome relaxieren auf das obere Laserniveau; nach dem Laserübergang verlassen sie das untere Laserniveau rasch in Richtung Grundzustand. Da das untere Laserniveau nur schwach besetzt bleibt, lässt sich eine Inversion im Allgemeinen leichter als in einem Drei-Niveau-System erreichen. Auch der Helium-Neon-Laser ist ein Mehrniveau-System; dabei wird Energie durch Stöße von angeregtem Helium auf Neon übertragen. Er lässt sich daher nicht zutreffend als einfache direkte Anregung von Neon beschreiben.

Beispiele für Energieniveauschemata finden sich in den [Vorlesungsunterlagen zur Laseroptik der University of Arizona](https://wp.optics.arizona.edu/opti544/wp-content/uploads/sites/54/2021/03/OPTI-544-Lecture-Posted-03222021.pdf).

## 3. Der optische Resonator: Rückkopplung und Laseroszillation

Bei vorhandener Besetzungsinversion kann ein Verstärkungsmedium einen ausgewählten optischen Modus verstärken. Für eine anhaltende Oszillation ist eine Rückkopplung erforderlich, die Licht in das Medium zurückführt. Viele Laser verwenden einen optischen Resonator aus zwei Spiegeln um das Medium; es gibt jedoch auch andere Bauformen wie Ringresonatoren. Ein Spiegel reflektiert den größten Teil des Lichts, während der Auskoppelspiegel einen konstruktionsabhängigen Anteil durchlässt. Es gibt keine für alle Laser geltenden festen Reflexions- oder Transmissionswerte.

1. Das Pumpen erzeugt die Besetzungsinversion; spontane Emission und andere Quellen liefern anfängliches Licht in Resonatormoden.
2. Licht in den vom Resonator unterstützten Moden wird beim Durchgang durch das Verstärkungsmedium verstärkt.
3. Der Resonator führt einen Teil des Lichts durch das Medium zurück. Die Oszillation setzt ein, wenn der Gewinn pro Umlauf die Verluste ausgleichen kann; ein Teil des Lichts tritt dann am Auskoppelspiegel aus.
4. Reale Laser haben eine endliche Linienbreite und Kohärenz, die von Resonator, Verstärkungsmedium, Verlusten und Rauschen abhängen. Laser können kontinuierlich oder gepulst arbeiten.

### Laserschwelle und Ratengleichungen

Die Laserschwelle ist erreicht, wenn der Gewinn während eines Resonatorumlaufs die Verluste kompensiert. Die zeitliche Entwicklung der Besetzungen und des optischen Feldes wird üblicherweise mit gekoppelten Ratengleichungen beschrieben, die auch die Photonenzahl im Resonator enthalten. Als begrenztes Beispiel kann in einem einfachen Zweiniveaumodell mit gleicher Entartung folgende Gleichung für die Dichte des oberen Niveaus verwendet werden:

$$
\frac{dN_2}{dt}=R-\frac{N_2}{\tau}-B\rho(\nu)(N_2-N_1)
$$

Dabei sind $N_2,N_1$ die Teilchendichten der Niveaus, $R$ die Pumprate pro Volumen, $\tau$ die Lebensdauer der spontanen Emission, $B$ der Einstein-Koeffizient für stimulierte Übergänge und $\rho(\nu)$ die Strahlungsenergiedichte nahe der Frequenz $\nu$. Diese einzelne Gleichung beschreibt nur die Änderung der Besetzung des oberen Niveaus. Für Ausgangsleistung, Einschwingverhalten oder Relaxationsschwingungen ist ein gekoppeltes Modell mit unterem Niveau, Feld im Resonator und Resonatorverlusten erforderlich.

## 4. Häufige Eigenschaften von Laserlicht

Laseroszillation entsteht durch optische Verstärkung mittels stimulierter Emission und Rückkopplung im optischen Resonator. Die tatsächlichen Eigenschaften hängen vom Verstärkungsmedium, Resonator und Betriebsbedingungen ab. Die folgenden Punkte beschreiben häufige Tendenzen, keine idealen Eigenschaften, die jeder Laser perfekt erreicht.

1. **Schmale spektrale Breite**: Viele Laser haben ein schmaleres Spektrum als breitbandige Lichtquellen, weil der Resonator die verstärkten Frequenzen auswählt. Die tatsächliche Linienbreite hängt vom Lasertyp und den Betriebsbedingungen ab; Laserlicht ist nicht vollkommen monochromatisch.
2. **Richtwirkung**: Ein Resonator bevorzugt Licht, das sich in ausgewählten Richtungen ausbreitet. Daher ist der austretende Strahl meist relativ schmal. Er divergiert dennoch unter einem endlichen Winkel, der unter anderem von Aufbau und Wellenlänge abhängt.
3. **Kohärenz**: Bei der stimulierten Emission wird Licht in einem optischen Modus verstärkt, der eine Phasenbeziehung zum anregenden Feld beibehält. Die Phasenkorrelation eines realen Lasers ist zeitlich und räumlich begrenzt und wird von Linienbreite und Rauschen beeinflusst.
4. **Hohe Intensität**: Wird genügend optische Leistung auf einen kleinen Fleck fokussiert, kann eine hohe Intensität entstehen. Sie hängt von Ausgangsleistung, Fokusgröße, Pulsdauer und weiteren Betriebsbedingungen ab; nicht jeder Laser erreicht dieselbe Intensität.

Eine Einführung in Laseroszillation und Richtwirkung bieten [OpenStax](https://openstax.org/books/university-physics-volume-3/pages/8-6-lasers) und [Cambridge University Press](https://www.cambridge.org/core/books/abs/principles-of-photonics/laser-oscillation/EAE57C0DF25BCAC5FD21ECF4984F72C9).

## 5. Moderne Laserarchitekturen und Zukunftsperspektiven

Laser verwenden unterschiedliche Verstärkungsmedien und Bauformen.

- **Halbleiterlaser (Laserdioden)** sind kompakt und werden häufig in der optischen Kommunikation sowie in CD-, DVD- und Blu-ray-Geräten eingesetzt.
- **Festkörperlaser** wie Nd:YAG- und Titan-Saphir-Laser verwenden einen Kristall oder ein Glas als Verstärkungsmedium. Je nach Aufbau kommen sie in der Materialbearbeitung, Medizin und Forschung zum Einsatz.
- **Faserlaser** nutzen mit seltenen Erden dotierte optische Fasern als Verstärkungsmedium. Sie können eine hohe mittlere Leistung und gute Strahlqualität liefern und werden unter anderem in der industriellen Materialbearbeitung eingesetzt.

Bei der Modenkopplung werden die Phasen mehrerer longitudinaler Resonatormoden synchronisiert. Das Verfahren wird häufig zur Erzeugung ultrakurzer Pulse verwendet, besonders im Femtosekundenbereich ($10^{-15}$ s). Attosekundenpulse ($10^{-18}$ s) entstehen mit Verfahren wie der Erzeugung hoher Harmonischer, deren kohärente Anteile sich zu einem ultrakurzen Puls überlagern. Der Physik-Nobelpreis 2023 würdigte experimentelle Methoden zur Erzeugung von Attosekunden-Lichtpulsen, mit denen sich die Elektronendynamik in Materie untersuchen lässt ([Nobel Prize](https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2023-2.pdf)).

Beispiele beschreiben [Cambridge University Press zu Halbleiterlasern](https://www.cambridge.org/core/books/abs/lasers-and-electrooptics/semiconductor-lasers/EAA0554B0EF2F6C4607891E1A8FB8D95), das [Lasersicherheitshandbuch der Boston University](https://www.bu.edu/research/files/2017/03/BU-BMC-Laser-Safety-Manual-Rev3-V3-2016-10-13-reformat-FINAL1.pdf) und das [Lawrence Livermore National Laboratory zu Faserlasern](https://lmf.llnl.gov/science/expanding-photonics-frontiers/fiber-lasers).

## Fazit

Einsteins Quantentheorie der Strahlung behandelte 1917 die stimulierte Emission, einen Prozess, der später in Lasern genutzt wurde. Im Mai 1960 demonstrierten Theodore Maiman und seine Kollegen den ersten funktionsfähigen Laser mit Rubin als Verstärkungsmedium. Laser verbinden optischen Gewinn, Besetzungsinversion und Rückkopplung; ihre Eigenschaften hängen von der jeweiligen Bauart ab. Heute werden sie in Kommunikation, Messtechnik, Forschung, Fertigung und Medizin eingesetzt ([Einsteins Arbeit von 1917](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf); [HRL Laboratories zur Geschichte des ersten Lasers](https://www.hrl.com/lasers/lsr_laser.html)).

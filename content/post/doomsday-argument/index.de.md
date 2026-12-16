---
title: "Das Doomsday-Argument: Kann der Geburtsrang etwas über die Zukunft der Menschheit aussagen?"
image: "eyecatch.jpg"
date: 2026-09-14T00:00:51+09:00
description: "Das Doomsday-Argument als probabilistische Debatte über Geburtsrang und Beobachterauswahl, einschließlich seiner Annahmen und Grenzen."
categories: ["probability-theory", "thought-experiment", "philosophy"]
tags:
  - "Bayesian Inference"
  - "Doomsday Argument"
  - "Mathematics"
slug: "doomsday-argument"
---

## 1. Einleitung: Leben wir in einer „besonderen“ Ära?

Wann wird die Menschheit untergehen? Diese Frage wird seit langem in Religion, Philosophie und Science-Fiction thematisiert. Doch seit den 1980er Jahren begannen Forscher, sich dieser Frage durch einen mathematischen Ansatz mithilfe von **Wahrscheinlichkeitstheorie** und **Bayes'scher Inferenz** zu nähern. Dies ist das hier vorgestellte **Doomsday-Argument** (Endzeit-Argument).

Das Doomsday-Argument steht im Zusammenhang mit Arbeiten von Brandon Carter und John Leslie und entwickelte sich zu einer Debatte über Beobachterauswahl und Geburtsrang. Das Ergebnis hängt davon ab, wie Beobachter ausgewählt werden, welche Referenzklasse gilt und welche Priors angesetzt werden. Gotts Delta-t-Argument ist verwandt, aber eine eigene Überlegung zur zeitlichen Position einer Beobachtung.

In diesem Artikel werden wir die logische Struktur dieses **Doomsday-Arguments** erklären. Vom kopernikanischen Prinzip über die mathematische Formulierung der Bayes'schen Inferenz bis hin zu Gegenargumenten und der Bedeutung in der heutigen Zeit – alles wird ausführlich und mit Diagrammen veranschaulicht.

## 2. Hintergrund: Kopernikanisches Prinzip und Beobachterauswahl

Ein relevanter Hintergrund ist das **kopernikanische Prinzip**: In der Kosmologie wird auf ausreichend großen Skalen kein Ort als privilegiert angenommen. Das Argument aus dem Geburtsrang folgt jedoch nicht allein aus diesem Prinzip; es erfordert zusätzliche Annahmen darüber, wie Beobachter ausgewählt und gruppiert werden.

Das heliozentrische Weltbild ordnete die Erde als Planeten ein, der die Sonne umkreist. Die moderne Kosmologie nimmt auf sehr großen Skalen ebenfalls keinen privilegierten Ort an. Das motiviert dazu, die Position des Beobachters und Auswahlwirkungen sorgfältig zu behandeln.

Das Doomsday-Argument verbindet diese Intuition mit einer Annahme zur Auswahl von Beobachtern nach Zeit oder Geburtsrang. Dabei behandelt es einen selbst so, als wäre man zufällig aus einer festgelegten Referenzklasse gezogen worden. Diese Annahme ist umstritten und nicht mit dem kopernikanischen Prinzip gleichzusetzen.

Das Population Reference Bureau schätzte, dass bis 2022 etwa 117 Milliarden Menschen unserer Art geboren wurden; die Zahl beruht auf Annahmen über vergangene Bevölkerungen und Geburtenraten. Hier verwenden wir $n \approx 1.17 \times 10^{11}$ zur Veranschaulichung, nicht als exakten Geburtsrang einer Person.

## 3. Eine Urnenanalogie zur Erklärung des Geburtsrangs

Das folgende Urnenbeispiel ist eine schematische Analogie für den Likelihood-Vergleich anhand des Geburtsrangs; es wird hier keiner bestimmten Person zugeschrieben.

Vor Ihnen steht eine Urne, in die Sie nicht hineinsehen können. Sie wissen, dass diese Urne **eine der beiden folgenden** sein muss:

*   **Hypothese 1 (Kleine Urne):** Enthält 10 Kugeln, nummeriert von 1 bis 10.
*   **Hypothese 2 (Große Urne):** Enthält 1000 Kugeln, nummeriert von 1 bis 1000.

Sie ziehen nun zufällig eine Kugel aus der Urne. Die gezogene Nummer ist **„7“**.

Wenn die A-priori-Wahrscheinlichkeiten beider Urnen gleich sind, beträgt die Likelihood dieser Beobachtung $1/10$ für die kleine und $1/1000$ für die große Urne. In diesem Modell ist die A-posteriori-Wahrscheinlichkeit für die kleine Urne höher. Das Ergebnis hängt auch von den Priors und dem Ziehungsverfahren ab.

Übertragen wir dies nun auf die Geschichte der Menschheit:

*   Kugelnummer = Ihr Geburtsrang (in diesem Beispiel ungefähr 117 Milliarden)
*   Kleine Urne = Hypothese mit vergleichsweise wenigen menschlichen Geburten insgesamt (z. B. 200 Milliarden)
*   Große Urne = Hypothese mit wesentlich mehr menschlichen Geburten insgesamt (z. B. 20 Billionen)

Unter diesen Annahmen – gleiche Priors und gleichmäßige Ziehung – spricht der Rang „117 Milliarden“ für die Hypothese mit weniger Geburten insgesamt.

```mermaid
graph TD
    subgraph "Urnenanalogie zum Geburtsrang"
        A["Ziehe 1 Kugel"] -->|"Die Nummer war '7'"| B{"Was ist in der Urne?"}
        B -->|"Angenommen, Vorab-Wahrscheinlichkeiten sind gleich"| C["Hypothese 1: Urne mit 10 Kugeln"]
        B -->|"Angenommen, Vorab-Wahrscheinlichkeiten sind gleich"| D["Hypothese 2: Urne mit 1000 Kugeln"]
        C -.->|"P(E#124;H1) = 1/10"| E["Hypothese 1 hat eine viel höhere Wahrscheinlichkeit"]
        D -.->|"P(E#124;H2) = 1/1000"| E
    end
```

## 4. Mathematische Formulierung mit Bayes'scher Inferenz

Wir berechnen hier ein einfaches endliches Modell mit **Bayes'scher Inferenz** und legen seine Annahmen offen. Es misst nicht unmittelbar die reale Wahrscheinlichkeit eines menschlichen Aussterbens. Der [Satz von Bayes](https://kenji.blog/de/p/bayes-theorem/) beschreibt, wie die Wahrscheinlichkeit einer Hypothese (A-posteriori-Wahrscheinlichkeit) aktualisiert werden sollte, wenn ein neuer Beweis (Beobachtungsdaten) gefunden wird.

$$ P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)} $$

Dabei haben die Variablen folgende Bedeutung:
*   $H$ : Betrachtete Hypothese (Hypothesis)
*   $E$ : Beobachteter Beweis (Evidence)
*   $P(H)$ : A-priori-Wahrscheinlichkeit (Wahrscheinlichkeit der Hypothese vor dem Beweis)
*   $P(E|H)$ : Likelihood (Wie wahrscheinlich der Beweis ist, falls die Hypothese stimmt)
*   $P(H|E)$ : A-posteriori-Wahrscheinlichkeit (Wahrscheinlichkeit der Hypothese nach Einbeziehung des Beweises)

Sei $N$ die Gesamtzahl der Geburten im jeweiligen Szenario und $n$ der beobachtete Geburtsrang. Zur Veranschaulichung verwenden wir zwei konkurrierende Hypothesen und eine feste Geburtenzahl je Hypothese:

*   $H_{DOOM}$: Insgesamt $N_{DOOM}=2 \times 10^{11}$ (200 Milliarden Geburten).
*   $H_{BOOM}$: Insgesamt $N_{BOOM}=2 \times 10^{13}$ (20 Billionen Geburten).

Die illustrative Beobachtung ist ein Geburtsrang $n$ nahe $1.17 \times 10^{11}$ (117 Milliarden).

Nehmen wir an, wir gehen vor der Datenerhebung davon aus, dass beide Hypothesen gleich wahrscheinlich sind.
$$ P(H_{DOOM}) = P(H_{BOOM}) = 0.5 $$

Nun berechnen wir die Likelihoods. Im Sinne einer Version der **Self-Sampling Assumption (SSA)** nehmen wir an, dass ein Beobachter mit gleicher Wahrscheinlichkeit aus allen Personen der festgelegten Referenzklasse ausgewählt wird. Diese Auswahlregel ist eine Annahme des Modells und folgt nicht allein aus dem kopernikanischen Prinzip.

$$ P(n | H_{DOOM}) = \frac{1}{N_{DOOM}} = \frac{1}{2 \times 10^{11}} $$
$$ P(n | H_{BOOM}) = \frac{1}{N_{BOOM}} = \frac{1}{2 \times 10^{13}} $$

Mit diesen Werten berechnen wir die A-posteriori-Wahrscheinlichkeit für $H_{DOOM}$ unter Verwendung des Satzes der totalen Wahrscheinlichkeit im Nenner des Bayes-Theorems:

$$ P(H_{DOOM} | n) = \frac{P(n | H_{DOOM}) P(H_{DOOM})}{P(n | H_{DOOM}) P(H_{DOOM}) + P(n | H_{BOOM}) P(H_{BOOM})} $$

Durch Einsetzen:

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}} \times 0.5}{\frac{1}{2 \times 10^{11}} \times 0.5 + \frac{1}{2 \times 10^{13}} \times 0.5} $$

Wir können die 0.5 aus Zähler und Nenner kürzen:

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}}}{\frac{1}{2 \times 10^{11}} + \frac{1}{2 \times 10^{13}}} $$

Multipliziert man nun den Zähler und Nenner mit $2 \times 10^{11}$:

$$ P(H_{DOOM} | n) = \frac{1}{1 + \frac{2 \times 10^{11}}{2 \times 10^{13}}} = \frac{1}{1 + \frac{1}{100}} = \frac{1}{1.01} \approx 0.9901 $$

In diesem endlichen Modell beträgt die A-posteriori-Wahrscheinlichkeit für $H_{DOOM}$ nach Konditionierung auf den angegebenen Geburtsrang etwa 99 %. Das gilt nur für die zwei gewählten Hypothesen, gleiche A-priori-Wahrscheinlichkeiten, die festgelegte Referenzklasse und die gleichmäßige Auswahlregel. Es ist kein empirischer Beleg dafür, dass die reale Aussterbewahrscheinlichkeit 99 % beträgt oder ein bestimmtes Datum gilt.

```mermaid
pie
    title A-priori-Wahrscheinlichkeit (vor Beobachtung; Beispielmodell)
    "H_DOOM (Hypothese mit weniger Geburten)" : 50
    "H_BOOM (Hypothese mit mehr Geburten)" : 50
```
```mermaid
pie
    title A-posteriori-Wahrscheinlichkeit (bedingt auf n; unter diesen Annahmen)
    "H_DOOM (Hypothese mit weniger Geburten)" : 99
    "H_BOOM (Hypothese mit mehr Geburten)" : 1
```

## 5. Das Delta-t-Argument von J. Richard Gott

Der Physiker J. Richard Gott entwickelte ein vom Geburtsrangargument getrenntes Delta-t-Argument. Es setzt voraus, dass der Beobachtungszeitpunkt eine zufällige Position innerhalb der gesamten Dauer eines Objekts ist. Sein Berliner-Mauer-Beispiel bezieht sich auf einen Besuch im Jahr 1969.

Er nahm an, dass sein Besuch an der Mauer zu keinem „besonderen“ Zeitpunkt in der Geschichte der Mauer stattfand, sondern zu einem völlig zufälligen Zeitpunkt (gleichverteilt). Sei die bisher vergangene Existenzzeit der Mauer $t_{past}$ und die zukünftige verbleibende Zeit $t_{future}$. Die gesamte Lebensdauer der Mauer ist $t_{total} = t_{past} + t_{future}$.

Nimmt man an, dass der Besuchszeitpunkt gleichmäßig über die gesamte Dauer verteilt ist, entspricht die Lage im mittleren Bereich von 95 % der folgenden Spanne. Sie gilt nur unter diesem Zufallszeitmodell, nicht unabhängig von seinen Annahmen:

$$ 0.025 \leq \frac{t_{past}}{t_{past} + t_{future}} \leq 0.975 $$

Löst man dies nach $t_{future}$ auf, erhält man:

$$ \frac{1}{39} t_{past} \leq t_{future} \leq 39 \cdot t_{past} $$

Wenn der Besuchszeitpunkt gleichmäßig aus der gesamten Dauer der Mauer gewählt wird, ergibt das Modell bei $t_{past}=8$ Jahren ein Intervall von etwa 0,2 bis 312 Jahren für die verbleibende Dauer. Die Mauer fiel 20 Jahre später, 1989. Dieses rückblickende Einzelbeispiel belegt weder die allgemeine Genauigkeit noch die Kalibrierung der Methode.

Wenden wir dieses **Delta-t-Argument** auf die Existenzdauer der Menschheit an.
Die Smithsonian Institution gibt an, dass Homo sapiens seit mindestens etwa 300.000 Jahren existiert. Vereinfacht setzen wir $t_{past} \approx 300{,}000$ Jahre an; die Datierung beruht auf Fossilien.
Mit der obigen Formel ergibt sich:

$$ \frac{300,000}{39} \leq t_{future} \leq 39 \times 300,000 $$
$$ 7,692 \text{ Jahre} \leq t_{future} \leq 11,700,000 \text{ Jahre} $$

Unter diesen Annahmen ergibt sich ein modellabhängiges 95%-Intervall für die verbleibende Dauer von Homo sapiens. Es ist keine definitive Wahrscheinlichkeit, dass Menschen tatsächlich innerhalb dieses Zeitraums aussterben, und keine Vorhersage über alle möglichen Formen künftigen intelligenten Lebens.

```mermaid
graph LR
    subgraph "95%-Intervall unter Annahme einer gleichmäßigen Zeit"
        A["Beginn der Dauer"] -. "Erste 2,5 % ausgeschlossen" .-> B["Untere Grenze von t_past"]
        B -->|"Zentrale 95%-Spanne der Beobachtungszeitpunkte"| C["Obere Grenze von t_past"]
        C -. "Letzte 2,5 % ausgeschlossen" .-> D["Ende der Dauer"]
    end
```

## 6. Gegenargumente zum Doomsday-Argument: SSA vs. SIA

Trotz der Einfachheit und Stärke des Arguments gab es viele Kritiken und Gegenargumente von Wissenschaftlern. Die philosophischen Debatten drehen sich hauptsächlich um den Unterschied in den Annahmen darüber, wie „die Tatsache der eigenen Existenz als Beweis gewertet wird“.

Es gibt hauptsächlich zwei Standpunkte:

### SSA (Self-Sampling Assumption)
Kurz gesagt behandelt SSA einen selbst so, als wäre man zufällig aus einer festgelegten Referenzklasse von Beobachtern ausgewählt worden. Damit lassen sich Geburtsrang-Likelihoods vergleichen; sowohl die Auswahlregel als auch die Referenzklasse sind jedoch umstritten.

### SIA (Self-Indication Assumption)
SIA ist ein Prinzip der Selbstverortung: Die Tatsache der eigenen Existenz spricht, unter sonst gleichen Bedingungen, für Hypothesen mit mehr Beobachtern. Es lässt sich nicht auf die vereinfachte Behauptung reduzieren, man werde aus der Menge aller „möglichen“ Beobachter gezogen.

In mathematischen Begriffen ausgedrückt: Bei Verwendung von SIA muss die A-priori-Wahrscheinlichkeit proportional zur Gesamtpopulation $N$ jeder Hypothese gewichtet werden.

$$ P_{SIA}(H_{BOOM}) \propto N_{BOOM} \times P(H_{BOOM}) $$
$$ P_{SIA}(H_{DOOM}) \propto N_{DOOM} \times P(H_{DOOM}) $$

In diesem endlichen Modell führt eine Gewichtung der A-priori-Wahrscheinlichkeiten mit $N$ zusammen mit derselben gleichmäßigen Rang-Likelihood zur Aufhebung des Faktors der Bevölkerungsgröße. Dadurch verändert der Geburtsrang die relativen Wahrscheinlichkeiten nicht. Das ist ein Ergebnis dieses Modells; die Wahl zwischen SSA und SIA sowie der Umgang mit unendlichen Referenzklassen bleiben umstritten.

## 7. Das Referenzklassen-Problem (The Reference Class Problem)

Eine weitere schwerwiegende Kritik am Doomsday-Argument betrifft die Definition der **Referenzklasse** (Reference Class).

In der bisherigen Berechnung haben wir uns selbst als „einer von allen ‚Menschen‘, die bisher geboren wurden“ betrachtet. Doch wo zieht man die Grenze für diese Definition von „Menschen (Beobachtern)“?

*   Sollte man ausgestorbene Verwandte wie den Neandertaler einbeziehen?
*   Wenn sich die Menschheit in Zukunft durch genetische Manipulation oder Cyborgisierung zu „Posthumanen“ weiterentwickelt, sollten diese mitgezählt werden?
*   Zählen außerirdische Lebensformen oder hochentwickelte, bewusste Künstliche Intelligenz (KI) als „Beobachter“ zu dieser Referenzklasse?

Geburtsrang und Interpretation hängen von der Referenzklasse ab. Ob künftige Posthumane oder künstliche Intelligenzen derselben Klasse angehören, ist Teil der Debatte; die Wahl allein entscheidet nicht, ob das Ergebnis vollständiges Aussterben oder ein Übergang zu einer anderen Form ist.

```mermaid
graph TD
    subgraph "Unterschiede je nach Wahl der Referenzklasse"
        A["Was zählen wir als 'uns'?"] -->|"Nur Homo Sapiens"| B["Geburtsrang n ≈ 117 Mrd.\n(nur Homo sapiens)"]
        A -->|"Jedes bewusste Wesen"| C["Kosmisches N\n(andere Referenzklasse)"]
        A -->|"Aktuelle Menschen + Posthumane"| D["N = Gigantisch\n(Möglichkeit der Evolution)"]
    end
```

## 8. Annahmen, Geltungsbereich und Quellen

- Der Wert von rund 99 % ergibt sich nur in einem endlichen Modell mit zwei Hypothesen, gleichen A-priori-Wahrscheinlichkeiten und gleichmäßiger Auswahl des Geburtsrangs. Andere Priors, Referenzklassen oder Auswahlregeln können das Ergebnis ändern. Es ist keine Messung der realen Aussterbewahrscheinlichkeit.
- Gotts Delta-t-Argument ist verwandt, aber eigenständig. Es setzt einen gleichmäßig verteilten Beobachtungszeitpunkt innerhalb der Dauer voraus; das 95%-Intervall gilt nur unter diesem Modell. Das Beispiel der Berliner Mauer ist rückblickend und kein Kalibrierungsbeleg.
- Die PRB-Schätzung von etwa 117 Milliarden Geburten bis 2022 beruht auf Annahmen. Fossilien weisen auf Homo sapiens seit mindestens etwa 300.000 Jahren hin. Die gerundeten Werte hier sind Beispiele, keine exakten individuellen Ränge oder Prognosen.

[Nick Bostrom: FAQ zum Doomsday-Argument](https://anthropic-principle.com/faq/) · [J. Richard Gott, Nature (1993)](https://doi.org/10.1038/363315a0) · [Population Reference Bureau: How Many People Have Ever Lived?](https://www.prb.org/news/how-many-people-have-ever-lived-on-earth/) · [Smithsonian: Homo sapiens](https://humanorigins.si.edu/evidence/human-fossils/species/homo-sapiens)
## 9. Fazit: Wie sollen wir dem Doomsday-Argument begegnen?
Das Doomsday-Argument ist eine Debatte in Wahrscheinlichkeitstheorie und Philosophie über Beobachterauswahl und Selbstverortung. Es begründet keine Vorhersage des menschlichen Aussterbens. Sein Wert liegt darin, die Voraussetzungen probabilistischen Schließens unter Einbeziehung des Beobachters zu prüfen. Konkrete Risiken müssen separat und evidenzbasiert bewertet werden.

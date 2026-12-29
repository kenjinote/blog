---
title: "Auktionstheorie und Spieltheorie: Der Vickrey-Mechanismus, Frequenzauktionen und die Mathematik der modernen Werbeökonomie"
slug: "auction-theory-game-theory-vickrey-mechanism-design-guide"
date: 2026-10-13T03:00:00+09:00
lastmod: 2026-10-13T03:00:00+09:00
author: "Kenji"
description: "Fundierte ökonomische und spieltheoretische Analyse der modernen Auktionstheorie. Die vier kanonischen Auktionsformate, der mathematische Beweis der Anreizkompatibilität (Wahrheitsstrategie) bei Vickrey-Auktionen, das Erlös-Äquivalenz-Theorem, der Fluch des Gewinners, die FCC-Frequenzauktionen von Milgrom und Wilson sowie die Generalized Second Price (GSP) Auktionen bei Google AdWords."
categories:
  - "Wirtschaftswissenschaft"
  - "Mathematik"
  - "Spieltheorie"
  - "Informatik"
tags:
  - "Auktionstheorie"
  - "Spieltheorie"
  - "Mechanism Design"
  - "Vickrey-Auktion"
  - "Frequenzauktion"
  - "Nash-Gleichgewicht"
math: true
image: "eyecatch.jpg"
draft: false
---

In den winzigen 100 Millisekunden zwischen der Eingabe eines Suchbegriffs bei Google und dem Erscheinen der Ergebnisseiten führen tausende Server im Hintergrund hunderte Millionen simultane **Echtzeit-Auktionen (Real-Time Bidding, RTB)** durch. Nahezu die gesamten Werbeeinnahmen von Alphabet und Meta – hunderte Milliarden Dollar jährlich – basieren auf den Algorithmen der Spieltheorie und des Mechanismus-Designs.

Ebenso verdankt die moderne Mobilfunkwelt (4G und 5G) ihre Leistungsfähigkeit den **simultanen aufsteigenden Mehrrundenauktionen (SMRA)**, mit denen Regierungen knappe Funkfrequenzen an Telekommunikationsanbieter verteilen. Für diese bahnbrechenden Entwürfe erhielten die Stanford-Ökonomen Paul Milgrom und Robert Wilson 2020 den Nobelpreis für Wirtschaftswissenschaften.

Auktionen sind weit mehr als historische Kunstversteigerungen. Sie sind eine hochpräzise Ingenieurwissenschaft für Märkte, die unter Bedingungen asymmetrischer Information das eigennützige Verhalten strategischer Akteure in eine sozial optimale Güterallokation lenkt.

```mermaid
timeline
    title Meilensteine der Auktionstheorie und des Mechanismus-Designs
    1961 : William Vickrey formuliert die Zweitpreisauktion und das Konzept der Anreizkompatibilität
    1970er : Robert Wilson modelliert Common-Value-Auktionen und den Fluch des Gewinners
    1981 : Roger Myerson verallgemeinert das Erlös-Äquivalenz-Theorem (RET)
    1994 : Die US-amerikanische FCC startet die von Milgrom und Wilson konzipierten Frequenzauktionen
    1996 : Nobelpreis an William Vickrey für seine Pionierarbeiten
    2002 : Google führt die Generalized Second Price (GSP) Auktion für AdWords ein
    2020 : Nobelpreis an Paul Milgrom und Robert Wilson für neue Auktionsformate
```

---

## 1. Die vier Auktionsformate und Informationsstrukturen

In der Mikroökonomik ist eine Auktion eine dezentrale Marktinstitution mit expliziten Regeln, die auf der Grundlage von Geboten über die Güterzuteilung und die Preisfindung entscheidet.

```mermaid
flowchart TD
    subgraph Die vier kanonischen Grundformen
        Open[Offene Auktionen] --> English[Englische Auktion: Aufsteigende Gebote<br/>English Auction]
        Open --> Dutch[Holländische Auktion: Absteigende Uhrenauktion<br/>Dutch Auction]
        Sealed[Verdeckte Erstgebote] --> FPSB[Erstpreisauktion FPSB<br/>Gewinner zahlt sein eigenes Höchstgebot]
        Sealed --> SPSB[Zweitpreisauktion SPSB / Vickrey<br/>Gewinner zahlt das zweithöchste Gebot]
    end
```

### 1.1 Regeln der vier Grundformate
Für ein einzelnes Gut unterscheidet man vier klassische Formate:
- **Englische Auktion (offen, aufsteigend):** Der Auktionator erhöht den Preis, bis nur noch ein Bieter bleibt. Der Gewinner zahlt ungefähr den Preis, bei dem der vorletzte Bieter ausgestiegen ist.
- **Holländische Auktion (offen, absteigend):** Ein hoher Preis sinkt schrittweise; der erste Bieter, der annimmt, gewinnt zum aktuellen Preis.
- **Erstpreisauktion mit verdeckten Geboten (FPSB):** Alle geben gleichzeitig ein geheimes Gebot ab. Das höchste Gebot gewinnt und wird bezahlt.
- **Zweitpreisauktion mit verdeckten Geboten (SPSB/Vickrey):** Das höchste Gebot gewinnt, bezahlt wird jedoch nur das zweithöchste Gebot.

### 1.2 Strategische Äquivalenz
- **Holländische und Erstpreisauktion:** In der holländischen Auktion wählt man einen einzigen Preis, bei dem man die Uhr stoppt, bevor man die Gebote der Konkurrenz kennt. Strategisch entspricht dies der Wahl eines Gebots in der Erstpreisauktion.
- **Englische und Zweitpreisauktion:** Bei privaten Werten endet die englische Auktion, wenn der Bieter mit dem zweithöchsten Wert aussteigt. Ihr Ergebnis ähnelt daher dem einer Vickrey-Auktion.

### 1.3 Informationsstruktur: private und gemeinsame Werte
- **Private-Value-Modell**: Die Wertschätzung $v_i$ eines Bieters ist rein subjektiv (z. B. Kunstsammler). Das Wissen um die Gebote anderer ändert den eigenen Nutzen nicht.
- **Common-Value-Modell**: Das Gut besitzt einen objektiven, für alle gleichen, aber vorab unbekannten wahren Wert $V$ (z. B. Erdölvorkommen oder Mobilfunklizenzen). Jeder Bieter erhält lediglich ein mit Messfehlern behaftetes Signal $s_i = V + \epsilon_i$.

---

## 2. William Vickreys Meisterstreich: Wahre Bewertung als dominante Strategie

1961 bewies **William Vickrey**, dass in einer verdeckten Zweitpreisauktion das **wahrheitsgemäße Bieten des eigenen Reservationspreises ($b_i = v_i$) eine schwach dominante Strategie ist**.

```mermaid
flowchart TD
    subgraph Beweis der Anreizkompatibilität in der Vickrey-Auktion
        Truth[Strategie: Biete wahrheitsgemäß b_i = v_i]
        Truth --> Over[Überbieten b_i > v_i<br/>Senkt den Preis im Gewinnfall nicht, führt aber bei Rivalengebot zwischen v_i und b_i zu sicherem Nettoverlust!]
        Truth --> Under[Unterbieten b_i < v_i<br/>Zahlungspreis sinkt um keinen Cent, führt aber zum Verlust profitabler Gewinnchancen!]
        Truth --> Dominant[Mathematische Logik: Wahrheitsgemäßes Bieten b_i = v_i dominiert jede Täuschungsstrategie]
    end
```

### 2.1 Mathematischer Beweis der schwach dominanten Strategie
Sei $v_i$ der wahre Wert des Bieters und $B_{-i}=\max_{j\ne i}b_j$ das höchste Gebot der übrigen Teilnehmer. Der Nutzen lautet:
$$
\pi_i=\begin{cases}v_i-B_{-i}&\text{wenn }b_i>B_{-i}\\0&\text{wenn }b_i<B_{-i}\end{cases}
$$

#### Fall 1: Überbieten ($b_i'>v_i$)
Wenn $B_{-i}<v_i$ gewinnt der Bieter auch mit ehrlichem Gebot und erzielt denselben positiven Überschuss. Wenn $B_{-i}\ge b_i'$ verliert er mit beiden Geboten. Liegt dagegen $v_i<B_{-i}<b_i'$, führt nur das überhöhte Gebot zum Gewinn und damit zum negativen Nutzen $v_i-B_{-i}<0$.

#### Fall 2: Unterbieten ($b_i''<v_i$)
Wenn $B_{-i}<b_i''$ gewinnt der Bieter mit beiden Geboten zum selben Preis. Wenn $B_{-i}\ge v_i$ verliert er mit beiden. Liegt $b_i''<B_{-i}<v_i$, verschenkt das zu niedrige Gebot einen möglichen positiven Überschuss.

#### Schlussfolgerung
Ein ehrliches Gebot bringt in keinem Fall einen niedrigeren Nutzen und ist in manchen Fällen strikt besser. Regeln zur Auflösung eines Gleichstands müssen separat festgelegt werden.

### 2.2 Die Revolution des Mechanismus-Designs
In einer Erstpreisauktion führt ein Gebot in Höhe des eigenen Wertes bei einem Gewinn zu keinem Überschuss: $v_i-v_i=0$. Daher senken Bieter ihre Gebote und versuchen, die Konkurrenz einzuschätzen. Die Vickrey-Regel trennt die Zahlung vom eigenen Gebot und bindet sie an die Gebote der anderen.

### 2.3 Erweiterung auf mehrere Güter: der VCG-Mechanismus
Edward Clarke (1971) und Theodore Groves (1973) erweiterten Vickreys Idee auf mehrere Güter und öffentliche Güter. Der **Vickrey-Clarke-Groves-Mechanismus (VCG)** wählt die Zuteilung, die den gemeldeten Gesamtnutzen maximiert:
```mermaid
flowchart TD
    Allocation[Zuteilung mit maximalem gemeldetem Gesamtnutzen] --> Payment[Zahlung nach der Clarke-Pivot-Regel]
    Payment --> Externality[Teilnehmer zahlt die von ihm verursachte externe Wirkung]
```

#### Die Clarke-Pivot-Regel
Seien $N$ die Teilnehmer, $X$ die möglichen Zuteilungen und $v_i(x)$ der Wert für Teilnehmer $i$. Dann gilt:
$$x^*=\arg\max_{x\in X}\sum_{j\in N}v_j(x)$$
Die Zahlung von Teilnehmer $i$ lautet:
$$P_i=\max_{x\in X}\sum_{j\ne i}v_j(x)-\sum_{j\ne i}v_j(x^*)$$
Sie entspricht dem Verlust an Überschuss, den die übrigen Teilnehmer durch die Anwesenheit von $i$ erleiden.

#### Warum wird VCG nicht überall eingesetzt?
In der Praxis bestehen Risiken durch Kollusion; außerdem garantiert VCG dem Verkäufer keine Einnahmen. Bei vielen Gütern und möglichen Kombinationen kann die Suche nach der optimalen Zuteilung rechnerisch sehr schwierig oder NP-schwer sein.

Da der zu zahlende Preis durch das **zweithöchste Gebot der Konkurrenten ($B_{-i}$)** und nicht durch das eigene Gebot bestimmt wird, wird das Bieten von der Zahlungsverpflichtung entkoppelt. Taktisches Pokern oder Herunterrechnen von Geboten entfällt vollkommen: Der Bieter muss lediglich seinen wahren Wert nennen (**Incentive Compatibility**).

---

## 3. Das Erlös-Äquivalenz-Theorem (Revenue Equivalence Theorem)

Für Verkäufer stellt sich die intuitive Frage: „Verliere ich Geld, wenn ich nur das zweithöchste Gebot annehme?“
Das **Erlös-Äquivalenz-Theorem (RET)** beantwortet sie unter bestimmten Voraussetzungen.

### 3.1 Formale Aussage des Theorems
Sind $n$ Bieter risikoneutral und ihre privaten Werte unabhängig und identisch auf $[\underline v,\bar v]$ verteilt, erzielen Mechanismen denselben erwarteten Erlös, wenn sie stets dem Bieter mit dem höchsten Wert zuteilen und der Typ mit dem niedrigsten Wert keinen erwarteten Überschuss erhält.

```mermaid
flowchart LR
    Assumptions[Risikoneutralität, i.i.d.-Werte, effiziente Zuteilung] --> RET[Erlös-Äquivalenz-Theorem]
    RET --> Result[Gleicher erwarteter Erlös unter den Voraussetzungen]
```

### 3.2 Intuition: strategische Gebotssenkung
Bei einer Zweitpreisauktion zahlt der Gewinner das zweithöchste Gebot. Bei der Erstpreisauktion zahlt er sein eigenes Gebot und senkt es daher, um im Gewinnfall einen Überschuss zu behalten. Unter den Annahmen des Theorems gleichen sich diese unterschiedlichen Regeln im erwarteten Erlös aus. Risikoaversion oder asymmetrische Informationen können das Ergebnis verändern.

### 3.3 Herleitung des symmetrischen Gleichgewichts der Erstpreisauktion
#### Modell
Es gebe $n$ Bieter mit unabhängig gezogenen Werten aus $U[0,1]$, die alle dieselbe streng steigende Strategie $b(v)$ verwenden. Ein Bieter mit Wert $v$, der so bietet, als hätte er den Wert $r$, gewinnt mit Wahrscheinlichkeit $r^{n-1}$. Sein erwarteter Nutzen ist:
$$E[\pi(r;v)]=(v-b(r))r^{n-1}$$
Im Gleichgewicht maximiert $r=v$ diesen Nutzen:
$$\left.\frac{\partial E[\pi(r;v)]}{\partial r}\right|_{r=v}=0$$
Ableiten und Einsetzen von $r=v$ ergibt:
$$ (n-1)v\cdot v^{n-2}-b'(v)v^{n-1}-(n-1)b(v)v^{n-2}=0 $$
also
$$vb'(v)+(n-1)b(v)=(n-1)v$$
Multiplikation mit dem Integrationsfaktor $v^{n-2}$ führt zu:
$$\frac{d}{dv}[v^{n-1}b(v)]=(n-1)v^{n-1}$$
Mit $b(0)=0$ folgt durch Integration:
$$v^{n-1}b(v)=\int_0^v(n-1)t^{n-1}dt=\frac{n-1}{n}v^n$$
Daher lautet die Gleichgewichtsstrategie:
$$b(v)=\frac{n-1}{n}v$$
#### Ökonomische Interpretation
Bei zwei Bietern gilt $b(v)=v/2$. Mit wachsender Zahl von Bietern nähert sich $(n-1)/n$ dem Wert eins; stärkere Konkurrenz verringert den Anreiz, weit unter dem eigenen Wert zu bieten.

---

## 4. Common-Value-Auktionen und der Fluch des Gewinners

### 4.1 Der Gewinner hat oft das optimistischste Signal

Bei unvollständiger Information über den wahren Wert eines Gutes (z. B. Ölfelder) droht der **Fluch des Gewinners**:

```mermaid
flowchart TD
    RealVal[Wahrer Wert des Ölfeldes V = 100 Mio. $] --> Estimates[Geologische Schätzungen mit symmetrischen Messfehlern]
    Estimates --> E1[Firma A: 80 Mio. $ pessimistisch]
    Estimates --> E2[Firma B: 100 Mio. $ exakt]
    Estimates --> E3[Firma C: 135 Mio. $ extrem überoptimistisch!]
    E3 --> Win[Firma C gewinnt mit Gebot von 125 Mio. $!]
    Win --> Curse[Der Fluch schlägt zu: Das Feld liefert nur 100 Mio. $, Firma C verliert 25 Mio. $!]
```

Wer gewinnt, hat häufig das höchste Signal. Das ist ein Selektionseffekt der Gewinnbedingung und garantiert nicht, dass der Messfehler in jedem Fall positiv ist. Bei Signalen $X_i=V+\epsilon_i$ gilt:
$$\max_jX_j=V+\max_j\epsilon_j$$
Rationale Bieter berücksichtigen, dass der Gewinn selbst Information über die Signale der Konkurrenz enthält. Ihr Gebot orientiert sich daher am erwarteten Wert unter der Gewinnbedingung:
$$b_i(x_i)\approx E[V\mid X_i=x_i,\ X_i\ge X_j\text{ für alle }j\ne i]$$

### 4.2 Gebotsanpassung anhand von Signalen
Ein Bieter sollte nicht nur $E[V\mid X_i]$ betrachten, sondern auch die Information, die darin steckt, dass er gewonnen hat: Die Signale der Konkurrenten lagen wahrscheinlich darunter. In einer offenen englischen Auktion liefern die Ausstiege der Konkurrenten zusätzliche Informationen und können die Unsicherheit sowie den Fluch des Gewinners mindern.

### 4.3 Die neuseeländische Frequenzauktion von 1990
Die Auktion in Neuseeland wird häufig als Beispiel für die Bedeutung des Auktionsdesigns angeführt. Ein [Bericht der neuseeländischen Radio Spectrum Management](https://www.rsm.govt.nz/assets/Uploads/documents/8380f2d85e/spectrum-auction-design-in-new-zealand.pdf) nennt einen Fall, in dem das Höchstgebot 100.000 NZ-Dollar und das zweithöchste nur 6 NZ-Dollar betrug; als Gründe werden unter anderem ein dünner Markt, fehlende Wertinformationen und teilweise fehlende Mindestpreise genannt. [John McMillan berichtet im Journal of Economic Perspectives der American Economic Association](https://www.aeaweb.org/articles?id=10.1257/jep.8.3.145) außerdem von einem Studenten der University of Otago, der für eine TV-Lizenz in einer Kleinstadt 1 NZ-Dollar bot und wegen fehlender Konkurrenz nichts zahlte. Die Beispiele zeigen, dass die Zweitpreisregel allein keine Staatseinnahmen garantiert.

---

## 5. Frequenzauktionen der FCC und die Arbeit von Milgrom und Wilson

Vor den Auktionen der 1990er-Jahre teilte die US-amerikanische Federal Communications Commission (FCC) Frequenzen unter anderem durch Verwaltungsverfahren und Lotterien zu. 1994 führte sie mit Unterstützung von Robert Wilson, Paul Milgrom und weiteren Forschern eine neu entworfene Auktionsform ein.

```mermaid
flowchart TD
    Start[Mehrere Frequenzlizenzen gleichzeitig anbieten] --> Round[Gebote in mehreren Runden]
    Round --> Info[Rundeninformationen geben Rückmeldung]
    Info --> Package[Gebote für ergänzende Lizenzen anpassen]
    Package --> Continue{Gibt es ein neues Gebot?}
    Continue -- Ja --> Round
    Continue -- Nein --> End[Auktion endet]
```

### 5.1 Design der Simultaneous Multiple-Round Auction (SMRA)
Die SMRA bietet mehrere regionale Lizenzen gleichzeitig über mehrere Runden an. Aktivitätsregeln sollen verhindern, dass Bieter bis zum Ende abwarten. Bei komplementären Lizenzen können Unternehmen Gebote während der Runden anpassen; so wird das Risiko verringert, einzelne Lizenzen zu gewinnen, ohne das gewünschte Paket zu erhalten. Die Runden liefern außerdem Informationen über die Nachfrage anderer Teilnehmer. Die FCC-Auktionen halfen, Frequenzen effizienter zuzuteilen; Milgrom und Wilson erhielten 2020 den Nobelpreis für ihre Beiträge zur Auktionstheorie.

## 6. Digitale Werbung und die GSP-Auktion

Digitale Suchwerbung ist eine wichtige praktische Anwendung der Auktionstheorie. Die Generalized Second Price (GSP) ist ein bekanntes Modell; konkrete Plattformregeln ändern sich und sind nicht überall gleich.

```mermaid
flowchart TD
    Query[Nutzer sucht] --> Match[Passende Anzeigen auswählen]
    Match --> Rank[Rang aus Gebot und Qualität berechnen]
    Rank --> Slots[Anzeigenplätze zuweisen]
    Slots --> Price[Preis zum Übertreffen des nächsten Rangs bestimmen]
```

### 6.1 Was ist die Generalized Second Price Auction?
Bei mehreren Anzeigenplätzen mit sinkender Klickrate $\alpha_1>\alpha_2>\dots$ werden Anzeigen nach einem Rangwert sortiert. Vereinfacht kann dieser Wert Gebot und Qualitätsfaktor verbinden:
$$\text{Ad Rank}_i=b_iq_i$$
Der Werbekunde auf Platz $k$ zahlt pro Klick ungefähr den Betrag, der nötig ist, um den Rang des nächsten Wettbewerbers zu übertreffen:
$$\text{CPC}_k=\frac{\text{Ad Rank}_{k+1}}{q_k}+0{,}01\ \text{Dollar}$$

### 6.2 Anreize und Grenzen von GSP
GSP besitzt im Allgemeinen keine dominante wahrheitsgemäße Strategie wie die Vickrey-Auktion oder VCG. Unter bestimmten Annahmen kann ein lokal neidfreies Gleichgewicht (Locally Envy-Free Equilibrium) bestehen; dadurch werden die strategischen Eigenschaften von GSP jedoch nicht mit denen von VCG identisch.

### 6.3 Header Bidding und der Wechsel zur Erstpreisauktion
Header Bidding ermöglicht es Publishern, Gebote mehrerer Werbenachfrager parallel einzuholen, statt sie in einer Waterfall-Kette nacheinander anzufragen. Dadurch nahm die Nutzung von Erstpreisauktionen zu. Umsetzung und Regeln unterscheiden sich je nach Plattform und Zeitraum.

```mermaid
flowchart TD
    Waterfall[Anfragen nacheinander] --> Limit[Nicht alle Käufer konkurrieren gleichzeitig]
    Limit --> Header[Header Bidding sammelt parallele Gebote]
    Header --> FirstPrice[Erstpreisauktionen werden häufiger]
```

## 7. Lehren für die Gegenwart und künftige Entwicklungen

Die Auktionstheorie zeigt, dass Regeln so gestaltet werden können, dass die Anreize der Teilnehmer einer gesellschaftlich nützlichen Zuteilung näherkommen. Kein Format ist überall überlegen: Informationen, Wettbewerb, Risiken, Rechenkosten und politische Ziele müssen berücksichtigt werden.

| Konzept | Anwendung | Lehre für das Design |
| :--- | :--- | :--- |
| Vickrey-Auktion | Auktionen mit Zahlungen anhand konkurrierender Gebote | Die Trennung von Gebot und Zahlung kann ehrliche Angaben fördern. |
| Erlös-Äquivalenz | Vergleich von Beschaffungs- und Auktionsverfahren | Entscheidend sind Annahmen und Anreize, nicht nur die sichtbare Regel. |
| Fluch des Gewinners | Ressourcenauktionen und Übernahmen | Die Information berücksichtigen, die im eigenen Gewinn steckt. |
| SMRA | Zuteilung komplementärer Lizenzen | Rückmeldungen zwischen Runden helfen, Gebote anzupassen. |
| GSP | Digitale Werbung | Rang, Qualität und Preis gemeinsam betrachten. |

### Fazit
Vickrey-Auktionen, Erlös-Äquivalenz, der Fluch des Gewinners, SMRA und digitale Werbung zeigen, dass Marktregeln selbst eine wichtige ökonomische Technologie sind. Gutes Design verbindet mathematische Eigenschaften mit dem institutionellen Umfeld und den Grenzen der praktischen Umsetzung.

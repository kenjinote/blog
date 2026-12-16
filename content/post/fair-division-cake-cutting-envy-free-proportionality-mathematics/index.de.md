---
title: "Wie teilt man einen Kuchen 'gerecht'? Die Mathematik neidfreier Aufteilungen"
date: 2026-10-14T01:00:00+09:00
draft: false
slug: "fair-division-cake-cutting-envy-free-proportionality-mathematics"
tags:
  - Mathematik
  - Spieltheorie
  - Entscheidungstheorie
  - Algorithmen
  - Wirtschaftswissenschaften
categories:
  - Mathematik
image: "eyecatch.jpg"
math: true
---

Wenn Geschwister einen Geburtstagskuchen teilen, Erben einen Nachlass aufteilen oder Mitbewohner Zimmer und Miete verteilen, stoßen wir auf das fundamentale Problem der <strong>Gerechtigkeit (Fairness)</strong>.

Die älteste intuitive Lösung für zwei Personen lautet: *„Einer teilt, der andere wählt (Cut and Choose)“*. Der Teilende bemüht sich um exakte Gleichheit, um sich selbst abzusichern, während der Wählende das bevorzugte Stück nimmt.

Doch was geschieht bei <strong>drei oder mehr Personen</strong>?
Und was passiert, wenn der Kuchen ungleichmäßig belegt ist – links Schokolade, rechts Erdbeeren – und die Vorlieben der Teilnehmer stark asymmetrisch sind? Teilt man den Kuchen nach reinem geometrischem Volumen in drei gleiche Teile, fühlt sich der Erdbeer-Allergiker betrogen.

Gibt es ein mathematisches Verfahren, das garantiert, dass jeder Teilnehmer nach seinen ganz eigenen Maßstäben zufrieden ist und <strong>niemand das Stück eines anderen beneidet</strong>?

Dies ist das zentrale Forschungsgebiet der <strong>fairen Aufteilung (Fair Division)</strong>, bekannt als <strong>Kuchenteilungs-Problem (Cake-Cutting Problem)</strong>. Seit seiner mathematischen Formulierung durch Hugo Steinhaus in den 1940er Jahren hat es sich zu einer hochentwickelten Disziplin entwickelt, die Maßtheorie, Topologie (Fixpunktsätze und Sperners Lemma), Spieltheorie und Algorithmen vereint. 2016 gelang Haris Aziz und Simon Mackenzie ein historischer Durchbruch: der erste beschränkte, endliche neidfreie Algorithmus für beliebig viele Teilnehmer.

---

## 1. Mathematische Modellierung: Maßtheorie des Geschmacks

### 1.1 Der Kuchen als metrischer Raum
Im klassischen Modell ist der Kuchen das Einheitsintervall $X=[0,1]$. Allgemeiner kann $X$ jede kompakte, messbare Teilmenge des $d$-dimensionalen euklidischen Raums $\mathbb{R}^d$ sein. Ein Stück ist eine messbare Teilmenge $A\in\mathcal{B}(X)$, wobei $\mathcal{B}(X)$ die relative Borel-$\sigma$-Algebra auf $X$ bezeichnet.

### 1.2 Subjektive Wertmaße
Jeder Teilnehmer $i \in \{1, \dots, n\}$ besitzt ein privates Wertmaß $V_i: \mathcal{B}(X) \to [0, 1]$, das folgenden Axiomen genügt:
1. <strong>Normierung</strong>: $V_i(X) = 1, V_i(\emptyset) = 0$.
2. <strong>Nicht-Negativität</strong>: $V_i(A) \ge 0$.
3. <strong>Abzählbare Additivität</strong>: Für jede abzählbare Folge paarweise disjunkter messbarer Mengen ist der Wert ihrer Vereinigung die Summe ihrer Einzelwerte:
   $$
   V_i\left(\bigcup_{k=1}^{\infty} A_k\right) = \sum_{k=1}^{\infty} V_i(A_k)
   $$
4. <strong>Nicht-Atomarität (Teilbarkeit)</strong>: Zu jedem Stück $A$ und Skalar $\alpha \in [0, 1]$ existiert ein Teilstück $B \subseteq A$ mit $V_i(B) = \alpha V_i(A)$.

Wenn $V_i$ absolut stetig bezüglich des Lebesgue-Maßes auf $X$ ist, besitzt es eine integrierbare Dichtefunktion $v_i:X\to\mathbb{R}_{\ge0}$ mit

$$
V_i(A)=\int_A v_i(x)\,dx,\qquad \int_X v_i(x)\,dx=1.
$$

Das Modell erlaubt unterschiedliche Präferenzen: Jeder Teilnehmer bewertet den Kuchen nach seinem eigenen Wertmaß.

---

## 2. Vier Kriterien der Gerechtigkeit: Proportionalität vs. Neidfreiheit

Bei einer Partition $(X_1, \dots, X_n)$ unterscheidet die Mathematik vier Stufen der Fairness:

| Kriterium | Formale Definition | Bedeutung | Einordnung |
| :---: | :---: | :---: | :---: |
| <strong>Proportionalität (PROP)</strong> | $\forall i, \quad V_i(X_i) \ge \frac{1}{n}$ | Jeder erhält nach eigenem Maßstab mindestens $1/n$ des Gesamtwerts | Klassische Verfahren gehen auf Arbeiten aus den 1940er-Jahren zurück ([Steinhaus, 1948](https://www.jstor.org/stable/1914289)). |
| <strong>Neidfreiheit (EF)</strong> | $\forall i, j, \quad V_i(X_i) \ge V_i(X_j)$ | Niemand bevorzugt das Stück eines anderen gegenüber dem eigenen | Die Konstruktion einer vollständigen neidfreien Aufteilung ist eine zentrale, technisch anspruchsvolle Frage der modernen Theorie. |
| <strong>Gleichheit (Equitability)</strong> | $\forall i, j, \quad V_i(X_i) = V_j(X_j)$ | Alle verspüren denselben numerischen subjektiven Nutzen | Setzt zwischen Personen vergleichbare Nutzenskalen voraus. |
| <strong>Pareto-Effizienz (PE)</strong> | Keine Umverteilung nützt jemandem, ohne einem anderen zu schaden | Jede mögliche Verbesserung für eine Person verschlechtert mindestens eine andere | Ein Standardkriterium in Ökonomie und Optimierung. |

### Warum Neidfreiheit viel stärker ist als Proportionalität
Bei zwei Personen ($n=2$) fallen beide Kriterien zusammen. Bei drei Personen jedoch reicht Proportionalität nicht aus, um Neid zu verhindern!
Angenommen, Alice schätzt drei Stücke wie folgt ein:
- Eigenes Stück $X_1$: $0.35$ ($> 1/3$, proportional!)
- Bobs Stück $X_2$: $0.50$
- Charlies Stück $X_3$: $0.15$

Alice hat mehr als ihr zustehendes Drittel erhalten, doch sie empfindet brennenden Neid auf Bob, der in ihren Augen $50\%$ des Kuchens besitzt. <strong>Neidfreiheit (Envy-Freeness)</strong> ist ein strenges Kriterium für paarweise faire Zuteilungen.



### Voraussetzungen und Beziehungen zwischen den Kriterien

Wir nehmen an, dass die messbaren Stücke den gesamten Kuchen aufteilen und die Bewertungen auf $V_i(X)=1$ normiert sind. Bei zwei Personen ($n=2$) verhindert Proportionalität Neid, denn der Wert des anderen Stücks kann höchstens $1/2$ betragen. Umgekehrt folgt Proportionalität aus Neidfreiheit für jedes $n$: Aus $V_i(X_i) \ge V_i(X_j)$ für alle $j$ folgt $nV_i(X_i) \ge \sum_j V_i(X_j)=1$ und damit $V_i(X_i) \ge 1/n$. Die Umkehrung gilt bei drei oder mehr Personen im Allgemeinen nicht.

Equitability vergleicht numerische subjektive Nutzenwerte verschiedener Personen und setzt daher eine zwischen Personen vergleichbare Skala voraus. Pareto-Effizienz bedeutet, dass es keine mögliche Umverteilung gibt, die mindestens eine Person besserstellt, ohne eine andere schlechterzustellen; sie bedeutet nicht einfach, dass keine Ressource ungenutzt bleibt.

---
## 3. Das 2-Personen-Verfahren: "Cut and Choose"

Hier betrachten wir den klassischen eindimensionalen Kuchen als Intervall $[0,1]$, einen Sonderfall des allgemeineren Maßmodells aus Abschnitt 1.

```mermaid
sequenceDiagram
    autonumber
    actor A as Spieler 1 (Teiler)
    actor B as Spieler 2 (Wähler)
    Note over A: Teilt bei c, sodass beide Stücke für Spieler 1 den Wert 1/2 haben
    A->>B: Präsentiert Stücke X1 und X2
    Note over B: Bewertet beide Stücke unter V2
    alt V2(X1) >= V2(X2)
        B->>B: Wählt Stück X1
        A->>A: Erhält restliches Stück X2
    else V2(X2) > V2(X1)
        B->>B: Wählt Stück X2
        A->>A: Erhält restliches Stück X1
    end
    Note over A,B: Beide erhalten mindestens die Hälfte, also gibt es keinen Neid.
```

Der Teilende erhält nach der eigenen Bewertung genau die Hälfte des Kuchens. Der Wählende nimmt das nach der eigenen Bewertung wertvollere Stück und erhält daher mindestens die Hälfte; bei unterschiedlichen Präferenzen kann sein eigener Anteil höher liegen, etwa bei $80\%$ oder sogar $100\%$. Diese Prozentwerte beruhen auf den jeweiligen subjektiven Bewertungen und lassen sich nicht zu einem gemeinsamen gesellschaftlichen Überschuss addieren.

---

## 4. Das Selfridge-Conway-Verfahren für 3 Personen

Um 1960 entdeckten John Selfridge und John Horton Conway ein diskretes Protokoll mit maximal 5 Schnitten für 3 Personen:

1. <strong>Stufe 1 (Hauptkuchen und Trimmen)</strong>:
   - $P_1$ teilt den Kuchen in drei für ihn exakt gleichwertige Teile $A, B, C$.
   - $P_2$ begutachtet die Stücke. Wenn ein Stück (z. B. $A$) eindeutig das größte ist, schneidet $P_2$ einen Randstreifen (Abschnitt $T$) ab, sodass der Rest $A'$ mit dem zweitgrößten Stück gleichwertig ist. Sind mindestens zwei Stücke nach Einschätzung von $P_2$ gleichwertig und am größten, wird nichts abgeschnitten; nach der Wahlreihenfolge $P_3$, $P_2$, $P_1$ entfällt die zweite Stufe.
   - Auswahl: $P_3$ wählt zuerst. Dann wählt $P_2$ (muss $A'$ nehmen, falls $P_3$ es nicht nahm). Zuletzt nimmt $P_1$ das verbleibende Stück.
   - Da $P_1$ ein unversehrtes Stück mit Wert $1/3$ erhält, beneidet $P_1$ niemanden!
2. <strong>Stufe 2 (nur nach dem Trimmen: neidfreie Verteilung des Rests $T$)</strong>:
   - Sei $T_{\text{in}}$ der Spieler, der $A'$ erhalten hat, und $T_{\text{out}}$ der andere aus $\{P_2, P_3\}$.
   - $T_{\text{out}}$ teilt $T$ in drei gleiche Stücke.
   - Auswahlreihenfolge: $T_{\text{in}} \to P_1 \to T_{\text{out}}$.
   - <strong>Clou</strong>: $P_1$ beneidet $T_{\text{in}}$ niemals, denn selbst mit ganz $T$ erreicht $A'$ in den Augen von $P_1$ höchstens den Wert $1/3$, den $P_1$ bereits besitzt!

$$
V_1(A' \cup T) = V_1(A) = \frac{1}{3}
$$

### Schlussprüfung: von den Teilgarantien zur gesamten Zuteilung
In Stufe 1 beneiden weder $T_{\text{in}}$ noch $T_{\text{out}}$ jemanden um ein Hauptstück. In Stufe 2 wählt $T_{\text{in}}$ sein bevorzugtes Reststück, und $T_{\text{out}}$ erhält eines von drei Stücken, die nach seiner eigenen Bewertung gleichwertig sind. Daher beneiden diese beiden niemanden um das jeweilige Gesamtbündel. Auch $P_1$ beneidet $T_{\text{out}}$ nicht: Sein Hauptstück ist ihm mindestens so viel wert wie das Hauptstück von $T_{\text{out}}$, und beim Reststück wählt $P_1$ vor $T_{\text{out}}$. Für $T_{\text{in}}$ zeigt die obige Gleichung, dass $A'$ zusammen mit dem erhaltenen Reststück aus Sicht von $P_1$ höchstens $1/3$ wert ist. $P_1$ besitzt bereits ein unbeschnittenes Hauptstück im Wert von $1/3$. Damit beneidet auch $P_1$ $T_{\text{in}}$ nicht; die endgültige Zuteilung ist also neidfrei.



Eine Schritt-für-Schritt-Beschreibung bietet die [Darstellung der Florida International University](https://faculty.fiu.edu/~rosentha/MGF1107/SelfCon.htm).

---

## 5. Verallgemeinerung auf beliebig viele Personen: vom Durchbruch 2016 zu den Abfragegrenzen 2026

Bei mehr als drei Personen rückt die Abfragekomplexität in den Mittelpunkt: Lässt sich die Zahl der für eine neidfreie Zuteilung nötigen Robertson-Webb-Abfragen vorab durch eine Schranke begrenzen, die nur von $n$ abhängt?

### 5.1 Das Robertson-Webb-Abfragemodell

Für das folgende Robertson-Webb-Abfragemodell betrachten wir den klassischen eindimensionalen Kuchen als Intervall $[0,1]$; dies ist ein Sonderfall des Maßmodells aus Abschnitt 1.

Im Robertson-Webb-Modell darf ein Algorithmus zwei Arten von Fragen an die Teilnehmenden stellen:

1. Die Bewertungsabfrage $\text{Eval}_i(x,y)$ fragt Person $i$ nach dem Wert des Intervalls $[x,y]$.
2. Die Schnittabfrage $\text{Cut}_i(x,\alpha)$ fragt nach einem Punkt $y$, für den das Intervall $[x,y]$ für Person $i$ den Wert $\alpha$ hat.

Die Zahl dieser Abfragen dient als Maß für den Aufwand eines Verfahrens.

### 5.2 Das Verfahren von Brams und Taylor

1995 gaben Steven Brams und Alan Taylor das erste Verfahren an, das für eine beliebige Zahl von Personen eine neidfreie Aufteilung in endlich vielen Schritten garantiert. Seine Schrittzahl ist jedoch nicht vorab allein durch $n$ beschränkt: Sie kann von den konkreten Bewertungen abhängen.

### 5.3 Aziz und Mackenzie (2016) und spätere Verbesserungen

Haris Aziz und Simon Mackenzie beantworteten 2016 die Frage, ob eine solche Aufteilung mit einer nur von $n$ abhängigen, vorab festgelegten Abfragegrenze möglich ist. Sie bewiesen, dass ein beschränktes Verfahren für jede Personenzahl existiert. Die angegebene obere Schranke ist extrem groß:

$$
O\left(n^{n^{n^{n^{n^{n}}}}}\right)
$$

Diese Schranke ist für praktische Aufteilungen ungeeignet. Der theoretische Durchbruch besteht darin, dass die Abfragezahl erstmals durch eine endliche Funktion von $n$ beschränkt werden konnte ([Originalarbeit](https://arxiv.org/abs/1604.03655)).


Die am 1. Dezember 2026 veröffentlichte Version v13 zeigt außerdem Teilgarantien, ohne das vollständige Verfahren auszuführen: Mit höchstens $n^3(n^2)^n$ Abfragen findet sie eine proportionale und neidfreie Teilzuteilung, bei der jede Person mindestens $1/n$ des Gesamtwerts des Kuchens erhält. Mit derselben Abfragegrenze lässt sich auch eine neidfreie Teilzuteilung zusammenhängender Stücke finden, die jeder Person mindestens $1/(3n)$ des Gesamtwerts gibt.


### 5.4 Stand 2026: Ein Preprint berichtet $\Theta(n^3)$ deterministische Abfragen

Die Turmschranke von 2016 wurde später auf $n^{8n^2(1+o(1))}$ durch Sokolov (2023), auf $n^{O(1)}2^n$ durch Ye und Bai (2026) und auf $O(n^6\log n)$ durch Aziz (November 2026) verbessert ([Sokolov](https://arxiv.org/abs/2306.03854), [Ye–Bai](https://arxiv.org/abs/2609.05191v2), [Aziz](https://arxiv.org/abs/2611.30002v1)). Ein im Dezember 2026 veröffentlichter Gemeinschafts-Preprint berichtet für deterministische Robertson-Webb-Abfragen bei einer vollständigen, exakt neidfreien Zuteilung eine obere Schranke von $O(n^3)$ und eine passende untere Schranke von $\Omega(n^3)$, also $\Theta(n^3)$ ([Preprint](https://hexagonmath.org/pdf/2612.00180v2)).

Diese sehr neue Arbeit ist ein Preprint und keine begutachtete Veröffentlichung. Die Mitwirkenden legen offen, dass GPT-6.2 Astra den Großteil der Beweise entwickelt hat; die vollständige formale Verifikation des oberen Beweises läuft noch. Die Schranken beziehen sich auf die Zahl der Abfragen, nicht auf die tatsächliche Laufzeit.


---

## 6. Topologie und Mieten-Harmonie: Sperners Lemma

Francis Su bewies 1999 mit <strong>Sperners Lemma</strong> den Satz zur „Rental Harmony“. Eine neidfreie Aufteilung von Zimmern und Miete existiert unter milden Voraussetzungen: Bei jeder Mietaufteilung findet jede Person ein akzeptables Zimmer; jede Person bevorzugt ein kostenloses Zimmer (mit Nullmiete) gegenüber jedem nicht kostenlosen Zimmer; und jede Präferenzmenge ist abgeschlossen. Ohne solche Einschränkungen gilt die Garantie nicht für beliebige Präferenzen ([Sus Arbeit](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf)).

Bei $n$ Zimmern und einer Gesamtmiete $R$ bilden alle möglichen Mietaufteilungen das Simplex

$$
\Delta=\{(p_1,\ldots,p_n): p_i\ge0,\ p_1+\cdots+p_n=R\}.
$$

Bei einer hinreichend feinen baryzentrischen Unterteilung wird jedem Eckpunkt ein Bewohner als „Besitzer“ zugeordnet, sodass jedes kleine Simplex alle Bewohnerlabels enthält. An jedem Eckpunkt wird der Besitzer gefragt, welches Zimmer er bei diesen Preisen wählt; dieses Zimmer wird als Label eingetragen. Die Bedingung zu kostenlosen Zimmern schränkt die Labels am Rand ein.

Dies ist keine gewöhnliche Sperner-Beschriftung wie im Kuchenbeispiel. Mit dem dualen Sperner-Argument (Scarf-Lemma) erhält man ein kleines Simplex mit allen Zimmerlabels. Bei immer feineren Unterteilungen liefert Kompaktheit eine konvergente Teilfolge; die Abgeschlossenheit der Präferenzmengen ergibt im Grenzfall eine Mietaufteilung, bei der die Bewohner verschiedene Zimmer wählen.

Francis Su und Elisha Peterson entwickelten den „Fair Division Calculator“, ein Java-Applet zur neidfreien Aufteilung von Gütern, Aufgaben und Mieten. Sus Projektseite erklärt, dass das ursprüngliche Applet funktioniert in aktuellen Browsern nicht mehr; die Seite verweist auf eine spätere interaktive New-York-Times-Version und einen zugehörigen Artikel ([Sus Projektseite](https://math.hmc.edu/su/projects/)).

---

## 7. Die Aufteilung unerwünschter Aufgaben

Nicht alles ist begehrt. Zu verteilen sind auch lästige Aufgaben wie das Putzen einer unordentlichen Wohnung, Belastungen durch eine Abfalldeponie oder die Schulden eines gemeinsamen Unternehmens. Die faire Verteilung solcher Nachteile heißt „Chore Division“. Mathematisch lässt sie sich mit Kosten $C_i(A)\ge0$ oder mit nichtpositivem Nutzen $V_i(A)=-C_i(A)\le0$ beschreiben.

Für eine Aufteilung der Aufgabenmenge $X=\bigsqcup_{i=1}^n X_i$ bedeutet Proportionalität $C_i(X_i)\le C_i(X)/n$; Neidfreiheit bedeutet $C_i(X_i)\le C_i(X_j)$ für alle $i,j$.

### 7.1 „Teilen und wählen“ bei lästigen Aufgaben

Die folgenden Garantien setzen voraus, dass die Kosten jeder Person über disjunkte Aufgabenbündel additiv sind und die teilende Person die Aufgaben nach ihrer eigenen Bewertung genau halbieren kann.

Die erste Person teilt die Aufgaben nach ihrer eigenen Einschätzung in zwei gleich belastende Gruppen. Die zweite Person wählt die weniger belastende Gruppe; die erste übernimmt den Rest. Damit trägt die teilende Person genau die Hälfte der von ihr geschätzten Kosten, während die wählende Person höchstens die Hälfte ihrer eigenen geschätzten Gesamtkosten übernimmt. Wegen unterschiedlicher Vorlieben kann ihr Anteil aus ihrer Sicht sogar deutlich weniger als die Hälfte betragen.

---


[IJCAI-Arbeit zu fairer Aufteilung und Chore Division](https://ijcai.org/proceedings/2018/9)

## 8. Unteilbare Güter und aktuelle Fragen

Autos, Häuser oder Kunstwerke lassen sich nicht immer in gleichwertige Teile zerlegen. Deshalb ist strikte Neidfreiheit bei unteilbaren Gütern manchmal unmöglich: Gibt es nur einen wertvollen Ring, kann die Person ohne Ring das Bündel der anderen beneiden.

### 8.1 EF1 und EFX

EF1 bedeutet: Für jedes Personenpaar $i,j$ kann man höchstens einen Gegenstand aus dem Bündel von $j$ entfernen, sodass $i$ das eigene Bündel mindestens ebenso hoch bewertet wie das verbleibende. Bei EFX muss dies nach Entfernung jedes einzelnen Gegenstands gelten, den $i$ positiv bewertet. Gegenstände, die für $i$ den Wert null haben, werden bei der üblichen EFX-Definition nicht geprüft; werden auch sie einbezogen, spricht man von der stärkeren Variante EFX₀. Für nichtnegative additive Bewertungen ist die Existenz einer vollständigen EFX-Zuteilung im allgemeinen Fall ab vier Personen weiterhin offen. Für drei Personen mit additiven Bewertungen ist die Existenz einer vollständigen EFX-Zuteilung bewiesen ([Chaudhury et al.](https://arxiv.org/abs/2002.05119)).

Für additive Bewertungen gibt es pseudopolynomielle Algorithmen, die EF1- und Pareto-optimale Zuteilungen finden; bei beschränkten Bewertungswerten sind auch polynomielle Algorithmen bekannt ([Barman et al.](https://arxiv.org/abs/1707.04731)).

Ein Preprint aus dem Jahr 2026 beweist eine vollständige EFX₀ (die starke Variante, die auch Güter mit Wert null einschließt)-Zuteilung für vier Personen mit nichtnegativen additiven Bewertungen und höchstens neun Gütern. Das ist ein Sonderfall mit begrenzter Güterzahl und löst die allgemeine Frage für beliebig viele Güter nicht ([Studie](https://arxiv.org/abs/2608.08590)).

Ein Preprint vom November 2026 zeigt für nichtnegative additive Bewertungen eine vollständige α-EFX-Zuteilung für beliebig viele Personen und endlich viele Güter mit α≈0,647799 sowie einen stark polynomialen Algorithmus. Die Definition im Paper prüft α-EFX auch nach dem Entfernen von Gütern, die der vergleichende Agent mit null bewertet. Das ist eine approximative Garantie und kein Beweis für die Existenz einer exakten EFX-Zuteilung. Laut Paper wurde der Existenzsatz mit Lean 4.24 formal verifiziert; bei der Entwicklung des Beweises kam GPT-6.2 Astra zum Einsatz ([Preprint](https://arxiv.org/abs/2611.41829)).

### 8.2 Maximales Nash-Wohlfahrtsmaß

Bei nichtnegativen additiven Bewertungen wählt das maximale Nash-Wohlfahrtsmaß eine Zuteilung, die das Produkt der Nutzen maximiert:

$$
\arg\max_{(X_1,\ldots,X_n)} \prod_{i=1}^n V_i(X_i)
$$

Kann keine Zuteilung allen Personen einen positiven Nutzen geben, maximiert die übliche MNW-Definition zunächst die Zahl der Personen mit positivem Nutzen und danach das Nutzenprodukt für diese Gruppe. Die Produkt-argmax-Formel allein bildet diese Behandlung des Randfalls nicht ab.

Caragiannis et al. (2016) zeigten, dass jede solche Zuteilung EF1 und Pareto-optimal ist ([Originalarbeit](https://eprints.gla.ac.uk/123283/)). Die exakte Maximierung der Nash-Wohlfahrt bei unteilbaren Gütern ist jedoch NP-schwer; deshalb werden auch Approximationsalgorithmen untersucht ([Arbeit zur Komplexität](https://epubs.siam.org/doi/10.1137/15M1053682)).

---

## 9. Fazit: Was Theoreme zur fairen Aufteilung garantieren

Theoreme zur fairen Aufteilung garantieren unter ausdrücklich genannten Bewertungsmodellen und Voraussetzungen Zuteilungen, die festgelegte Kriterien wie Proportionalität oder Neidfreiheit erfüllen. Sie sind keine universellen „Friedensalgorithmen“, die jeden Konflikt beseitigen.

Bei unterschiedlichen Präferenzen macht ein Verfahren das Bewertungsmodell und das angestrebte Fairnesskriterium transparent. Welche Methode und Garantie möglich sind, hängt unter anderem davon ab, ob Güter teilbar sind, ob Bewertungen additiv sind und wie viele Personen teilnehmen.

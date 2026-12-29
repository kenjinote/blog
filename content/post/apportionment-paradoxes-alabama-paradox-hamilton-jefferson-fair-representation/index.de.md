---
title: "Mehr Sitze insgesamt, aber ein Sitz weniger für den eigenen Staat? Die mathematischen Paradoxa der fairen Sitzzuteilung"
description: "Vom ersten präsidentiellen Veto George Washingtons 1792 über das Alabama-Paradoxon, das Bevölkerungsparadoxon, das Neue-Staaten-Paradoxon und die Divisormethoden (Jefferson/D'Hondt, Adams, Webster/Sainte-Laguë, Huntington-Hill) bis zum Unmöglichkeitssatz von Balinski und Young."
slug: "apportionment-paradoxes-alabama-paradox-hamilton-jefferson-fair-representation"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathematik"
tags:
  - "Sitzzuteilung"
  - "Sozialwahltheorie"
  - "Diskrete Mathematik"
  - "Paradoxon"
  - "Mathematik"
math: true
draft: false
---

„Verteilen Sie die ganzzahligen Sitze eines Parlaments gerecht und proportional zur Bevölkerungszahl auf die einzelnen Bundesstaaten oder Parteien.“

Wer vor diese Aufgabe gestellt wird, denkt fast unweigerlich an die elementare Schulmathematik: Man teilt die Gesamtbevölkerung durch die Gesamtzahl der Parlamentssitze, erhält den „Standarddivisor“ (Einwohner pro Sitz) und dividiert die Bevölkerung jedes Staates durch diesen Wert. Da hierbei Dezimalzahlen wie $7{,}73$ oder $1{,}36$ Sitze entstehen, erhält jeder Staat zunächst seinen ganzzahligen Anteil (Abrundung), und die verbleibenden Restsitze werden der Reihe nach an die Staaten mit den größten Nachkommastellen vergeben. Könnte ein Verfahren natürlicher, transparenter und gerechter sein?

Doch im Jahr 1880 entdeckte Charles W. Seaton, leitender Beamter des US Census Office, bei der Berechnung der Sitzverteilung des US-Repräsentantenhauses nach genau diesem Verfahren (der <strong>Hamilton-Methode</strong> bzw. dem <strong>Hare-Niemeyer-Verfahren</strong>) ein erschütterndes Phänomen: Als die Gesamtzahl der Parlamentssitze von $299$ auf $300$ <strong>um einen einzigen Sitz erhöht wurde</strong>, fiel der Bundesstaat <strong>Alabama von $8$ Sitzen auf $7$ Sitze zurück</strong> – obwohl sich die Bevölkerungszahlen um keinen einzigen Menschen verändert hatten!

Dass ein Teilnehmer weniger erhält, wenn der gesamte Kuchen vergrößert wird, ging als <strong>Alabama-Paradoxon</strong> in die Mathematikgeschichte ein. Kurz darauf traten zwei weitere Pathologien zutage: Ein Staat mit starkem Bevölkerungswachstum kann einen Sitz an einen langsamer wachsenden Staat verlieren (das <strong>Bevölkerungsparadoxon</strong>), und der Beitritt eines neuen Staates mit exakt der ihm zustehenden Sitzzahl kann bestehende Sitze zwischen völlig unbeteiligten Altstaaten verschieben (das <strong>Neue-Staaten-Paradoxon</strong>). Im Jahr 1982 bewiesen <strong>Michel Balinski</strong> und <strong>H. Peyton Young</strong> schließlich ihren berühmten <strong>Unmöglichkeitssatz von Balinski und Young</strong>: Es ist mathematisch unmöglich, ein Sitzzuteilungsverfahren zu konstruieren, das gleichzeitig die <strong>Quotenbedingung (Quota Rule)</strong> und die <strong>Bevölkerungsmonotonie</strong> erfüllt.

---

## 1. Die Verfassungskrise von 1792: Hamilton gegen Jefferson und das erste Veto der US-Geschichte

Artikel I, Abschnitt 2 der US-Verfassung von 1787 schrieb vor, dass die Abgeordneten proportional zur Bevölkerung der Bundesstaaten verteilt werden müssen, wobei auf je $30.000$ Einwohner höchstens ein Abgeordneter entfallen darf. Nach der ersten Volkszählung von 1790 ($P = 3.615.920$ Einwohner in $15$ Staaten) verabschiedete der Kongress ein Gesetz mit $H = 120$ Sitzen (Standarddivisor $D = P/H = 30.132{,}67$ Einwohner pro Sitz).

Finanzminister <strong>Alexander Hamilton</strong> schlug das <strong>Verfahren des größten Restes (Hamilton-Methode)</strong> vor: Jeder Staat erhält zunächst $\lfloor p_i / D \rfloor$ Sitze (zusammen $112$ Sitze), und die restlichen $R = 8$ Sitze gehen an die $8$ Staaten mit den größten gebrochenen Resten. Außenminister <strong>Thomas Jefferson</strong> und Präsident <strong>George Washington</strong> (beide aus Virginia) protestierten scharf: Während das bevölkerungsreichste Virginia leer ausging, erhielten kleine Nordstaaten durch Aufrundung so viele Sitze, dass etwa in Delaware ($55.540$ Einwohner, $2$ Sitze) bereits auf <strong>$27.770$ Einwohner ein Sitz</strong> entfiel – ein Verstoß gegen die Verfassungsschranke von $30.000$!

Jefferson entwarf als Gegenmodell die <strong>Jefferson-Methode (in Europa als D'Hondt-Verfahren bekannt)</strong>: Man wählt einen gemeinsamen Divisor $x$ (z. B. $x = 33.000$) und rundet alle Quotienten konsequent ab ($a_i = \lfloor p_i / x \rfloor$), bis die Summe exakt $H$ ergibt. Am <strong>5. April 1792</strong> legte Präsident Washington das <strong>allererste präsidentielle Veto der amerikanischen Geschichte</strong> gegen Hamiltons Gesetz ein – ausgelöst durch einen Streit über <strong>diskrete Rundungsalgorithmen</strong>!

---

## 2. Mathematische Formulierung und die Quotenbedingung (Quota Rule)

Seien $s \ge 2$ Staaten mit dem Bevölkerungsvektor $\mathbf{p} = (p_1, \dots, p_s)$, der Gesamtbevölkerung $P = \sum_{i=1}^s p_i$ und der Hausgröße $H \in \mathbb{Z}_{>0}$ gegeben. Der <strong>Standarddivisor $D$</strong> und die <strong>exakte Quote $q_i$</strong> des Staates $i$ lauten:

$$D = \frac{P}{H}, \qquad q_i = \frac{p_i}{D} = H \cdot \frac{p_i}{P}, \qquad \sum_{i=1}^s q_i = H$$

Die elementarste Gerechtigkeitsforderung bei der Ganzzahlrundung $a_i \in \mathbb{Z}_{\ge 0}$ ($\sum_{i=1}^s a_i = H$) besagt, dass jeder Staat entweder seine <strong>untere Quote $\lfloor q_i \rfloor$</strong> oder seine <strong>obere Quote $\lceil q_i \rceil$</strong> erhalten muss. Dies ist die <strong>Quotenbedingung (Quota Rule)</strong>:

$$\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil \quad (\forall i \in \{1, 2, \dots, s\})$$

Die <strong>Hamilton-Methode (Hare-Niemeyer-Verfahren)</strong> zerlegt $q_i = \lfloor q_i \rfloor + r_i$ mit $r_i \in [0, 1)$, vergibt vorab $\lfloor q_i \rfloor$ Sitze und verteilt die verbleibenden $R = H - \sum \lfloor q_i \rfloor = \sum r_i$ Sitze an die Staaten mit den größten Resten $r_i$:

$$q_i = \lfloor q_i \rfloor + r_i \quad (0 \le r_i < 1), \qquad R = H - \sum_{i=1}^s \lfloor q_i \rfloor = \sum_{i=1}^s r_i \in \{0, 1, \dots, s-1\}$$

$$a_i = \begin{cases} \lfloor q_i \rfloor + 1 & (r_i \\text{ zu den } R \\text{ größten Resten gehört}) \\ \lfloor q_i \rfloor & (\\text{sonst}) \end{cases}$$

Nach Konstruktion erfüllt die Hamilton-Methode die Quotenbedingung <strong>immer zu $100\%$</strong>.

---

## 3. Algorithmus der Hamilton-Methode (größter Rest / Hare-Niemeyer)

Die Methode umfasst drei Schritte:

1. Für jeden Staat die exakte Quote $q_i=H(p_i/P)$ berechnen und in ganzzahligen Anteil und Rest zerlegen: $q_i=\lfloor q_i\rfloor+r_i$, wobei $0\le r_i<1$.
2. Zuerst die unteren Quoten vergeben und die verbleibenden Sitze bestimmen:

$$R=H-\sum_{i=1}^s\lfloor q_i\rfloor=\sum_{i=1}^s r_i, \qquad 0\le R\le s-1$$

3. Die $R$ größten Reste auswählen und jedem dieser Staaten einen Sitz hinzufügen:

$$a_i=\begin{cases}\lfloor q_i\rfloor+1 & (r_i \text{ zu den } R \text{ größten Resten gehört})\\\lfloor q_i\rfloor & (\text{sonst})\end{cases}$$

Damit erhält jeder Staat seine untere Quote oder einen Sitz mehr. 1850 führte der US-Kongress das Verfahren offiziell als <strong>Vinton-Methode</strong> ein, benannt nach dem Abgeordneten Samuel Vinton. Sie erfüllt stets die Quotenbedingung, doch die folgenden Paradoxa zeigen ihre Grenzen.

---

## 4. Vollständige Analyse der drei klassischen Zuteilungsparadoxa

Zwischen 1880 und 1907 offenbarten reale US-Volkszählungsdaten drei fundamentale Paradoxa der Hamilton-Methode:

```mermaid
flowchart TD
    H["Hamilton-Methode (Größter Rest / Hare-Niemeyer)<br/>Garantiert die Quotenbedingung ⌊q_i⌋ ≤ a_i ≤ ⌈q_i⌉ zu 100%"]
    P1["1. Alabama-Paradoxon (1880)<br/>Hausgröße H steigt, aber ein Staat verliert einen Sitz<br/>(Verletzung der Haus-Monotonie)"]
    P2["2. Bevölkerungsparadoxon (1900)<br/>Schneller wachsender Staat verliert Sitz an langsamer wachsenden Staat<br/>(Verletzung der Bevölkerungs-Monotonie)"]
    P3["3. Neue-Staaten-Paradoxon (1907)<br/>Beitritt eines neuen Staates mit fairen Sitzen kippt Sitze zwischen Altstaaten<br/>(Verletzung der Konsistenz)"]
    CAUSE["Mathematische Ursache: Da q_i = H·(p_i/P) proportional zur Staatsgröße p_i/P wächst,<br/>überholen die Reste r_i großer Staaten diejenigen kleiner Staaten nicht-monoton"]

    H --> P1
    H --> P2
    H --> P3
    P1 --> CAUSE
    P2 --> CAUSE
    P3 --> CAUSE
```

### 4.1 Das Alabama-Paradoxon (1880) im 3-Staaten-Modell ($H = 10 \to 11$)

Bei der Volkszählung 1880 wuchs beim Übergang von $H = 299$ auf $H = 300$ Alabamas Quote nur um $+0{,}025$ ($7{,}646 \to 7{,}671$), während die größeren Staaten Texas ($9{,}640 \to 9{,}672$, $+0{,}032$) und Illinois ($18{,}640 \to 18{,}702$, $+0{,}062$) ihre Nachkommastellen schneller steigerten und Alabama gleichzeitig überholten. Nach der Volkszählung von 1880 berechnete Charles W. Seaton, leitender Beamter des Census Office, die Verteilungen für Hausgrößen von $H=275$ bis $H=350$. Der Vergleich von $H=299$ und $H=300$ zeigte das Paradoxon:

| Staat | Exakte Quote ($H=299$) | Sitze ($H=299$) | Exakte Quote ($H=300$) | Sitze ($H=300$) | Änderung |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Alabama | $7{,}646$ (Rest $0{,}646$) | $8$ | $7{,}671$ (Rest $0{,}671$) | $7$ | $-1$ |
| Texas | $9{,}640$ (Rest $0{,}640$) | $9$ | $9{,}672$ (Rest $0{,}672$) | $10$ | $+1$ |
| Illinois | $18{,}640$ (Rest $0{,}640$) | $18$ | $18{,}702$ (Rest $0{,}702$) | $19$ | $+1$ |

Bei $H=299$ war Alabamas Rest knapp am größten und brachte ihm den letzten Sitz. Als $H$ um eins stieg, wuchsen die Quoten proportional zu den Bevölkerungsanteilen; Texas und Illinois überholten Alabama.

Unser exaktes 3-Staaten-Modell ($P = 1000$) zeigt den Mechanismus:

| Staat | Bevölkerung $p_i$ | Quote $q_i$ ($H=10$) | Basis $\lfloor q_i \rfloor$ & Rest $r_i$ ($H=10$) | <strong>Sitze $a_i$ ($H=10$)</strong> | Quote $q_i'$ ($H=11$) | Basis $\lfloor q_i' \rfloor$ & Rest $r_i'$ ($H=11$) | <strong>Sitze $a_i'$ ($H=11$)</strong> |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong>Staat A</strong> | $433$ | $4{,}330$ | $4$ ($r_A = 0{,}330$: Rang 2) | <strong>$4$ Sitze</strong> | $4{,}763$ | $4$ ($r_A' = \mathbf{0{,}763}$: Rang 1) | <strong>$5$ Sitze</strong> ($+1$) |
| <strong>Staat B</strong> | $431$ | $4{,}310$ | $4$ ($r_B = 0{,}310$: Rang 3) | <strong>$4$ Sitze</strong> | $4{,}741$ | $4$ ($r_B' = \mathbf{0{,}741}$: Rang 2) | <strong>$5$ Sitze</strong> ($+1$) |
| <strong>Staat C</strong> | $136$ | $1{,}360$ | $1$ ($r_C = \mathbf{0{,}360}$: Rang 1) | <strong>$2$ Sitze</strong> | $1{,}496$ | $1$ ($r_C' = 0{,}496$: Rang 3) | <strong>$1$ Sitz</strong> (<strong>$-1$</strong>) |
| <strong>Summe</strong> | <strong>$1000$</strong> | <strong>$10{,}000$</strong> | Basissumme $= 9$ ($R=1$) | <strong>$10$ Sitze</strong> | <strong>$11{,}000$</strong> | Basissumme $= 9$ ($R'=2$) | <strong>$11$ Sitze</strong> |

Da die Quoten der großen Staaten A und B mehr als dreimal so schnell wachsen wie die des kleinen Staates C, springen ihre Reste auf $0{,}763$ und $0{,}741$ an $r_C' = 0{,}496$ vorbei: Staat C fällt von <strong>$2$ Sitzen auf $1$ Sitz</strong> (Verletzung der <strong>Haus-Monotonie</strong>).

### 4.2 Das Bevölkerungsparadoxon (1900)

Zwischen 1890 und 1900 wuchs Virginias Bevölkerung von etwa 1,656 auf 1,854 Millionen ($+12{,}0\%$), während Maine von etwa 661.000 auf 694.000 Einwohner kam ($+5{,}0\%$). Dennoch sank Virginias Zuteilung bei $H=386$ von $10$ auf $9$ Sitze, während Maine von $3$ auf $4$ stieg.

Im Drei-Staaten-Modell mit $H=10$ und konstanter Gesamtbevölkerung $P=1000$ ergibt sich:

| Staat | Anfangsbevölkerung | Anfangsquote (Rest) | Anfangssitze | Wachstum | Endbevölkerung | Endquote (Rest) | Endsitze | Änderung |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $427$ | $4{,}270$ ($0{,}270$) | $4$ | $-9{,}84\%$ | $385$ | $3{,}850$ ($0{,}850$) | $4$ | $0$ |
| B | $435$ | $4{,}350$ ($0{,}350$) | $4$ | $+6{,}90\%$ | $465$ | $4{,}650$ ($0{,}650$) | $5$ | $+1$ |
| C | $138$ | $1{,}380$ ($0{,}380$) | $2$ | $+8{,}70\%$ | $150$ | $1{,}500$ ($0{,}500$) | $1$ | $-1$ |
| Gesamt | $1000$ | $10{,}000$ (1 Restsitz) | $10$ | — | $1000$ | $10{,}000$ (2 Restsitze) | $10$ | — |

Anfangs ist der Rest von C am größten; die Sitze verteilen sich als $(4,4,2)$. Später wächst C prozentual schneller als B, doch Bs Quote steigt absolut stärker. Zugleich hebt As sinkende Quote seinen Rest auf $0{,}850$. Die neue Verteilung lautet $(4,5,1)$: C verliert trotz des stärkeren relativen Wachstums einen Sitz an B.

### 4.3 Das Neue-Staaten-Paradoxon (1907)

Als Oklahoma 1907 mit fünf Sitzen in die Union aufgenommen wurde, stieg die Größe des Repräsentantenhauses von $386$ auf $391$. Danach verlor New York einen Sitz an Maine, obwohl sich die Bevölkerung der bisherigen Staaten nicht verändert hatte.

Im vereinfachten Modell haben zwei Staaten zusammen $P=1000$ Einwohner und $H=10$ Sitze: $p_A=842$, $p_B=158$, also eine Verteilung von $(8,2)$. Staat C mit $p_C=165$ tritt mit zwei Sitzen bei; nun gelten $P'=1165$ und $H'=12$:

| Staat | Bevölkerung | Anfangsquote | Anfangssitze | Neue Quote | Neuer Rest | Neue Sitze |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $842$ | $8{,}420$ | $8$ | $8{,}673$ | $0{,}673$ | $9$ |
| B | $158$ | $1{,}580$ | $2$ | $1{,}627$ | $0{,}627$ | $1$ |
| C (neu) | $165$ | — | — | $1{,}700$ | $0{,}700$ | $2$ |
| Gesamt | $1000 \to 1165$ | $10 \to 12$ | $10$ | $12{,}000$ | 2 Restsitze | $12$ |

Der Standarddivisor sinkt von $100$ auf $1165/12 \approx 97{,}083$. Dadurch steigen die alten Quoten um den Faktor $1{,}03004$: As Quote wächst um $0{,}253$, Bs nur um $0{,}047$. As Rest überholt Bs; B verliert einen Sitz, obwohl sich die Bevölkerung zwischen den alten Staaten nicht verändert hat. Das ist das Neue-Staaten-Paradoxon und eine Verletzung der Konsistenz.
---

## 5. Einheitliche Theorie der Divisormethoden (Höchstzahlverfahren) und Wegweiserfunktionen $d(n)$

### 5.1 Wegweiser und verallgemeinertes Runden

<strong>Divisormethoden</strong> teilen jede Bevölkerung $p_i$ durch einen anpassbaren gemeinsamen Divisor $x > 0$ und runden den Quotienten $q = p_i / x$ mithilfe einer streng monoton wachsenden <strong>Wegweiserfunktion (Signpost Function) $d(n) \in [n, n+1]$</strong>:

$$[q]_d = n \iff d(n-1) < q < d(n), \qquad a_i = \left[\frac{p_i}{x}\right]_d, \qquad \sum_{i=1}^s a_i = H$$

Dabei gilt $d(-1)=0$. Liegt $q=d(n)$ genau auf einer Grenze, entscheidet die verwendete Gleichstandsregel über $n$ oder $n+1$.

### 5.2 Äquivalenz zum Höchstzahlverfahren

Wenn der Quotient nicht genau auf einem Wegweiser liegt, gilt $d(a_i-1)<p_i/x<d(a_i)$. Nach $x$ aufgelöst ergibt sich:

$$\frac{p_i}{d(a_i)} < x < \frac{p_i}{d(a_i-1)}$$

Für $a_i=0$ wird die obere Grenze als $+\infty$ verstanden; an den Grenzen gilt die jeweilige Gleichstandsregel. Der Prioritätswert für den nächsten Sitz $(n+1)$ ist separat definiert als:

$$\text{Priority}(i,n)=\frac{p_i}{d(n)}$$

Man vergibt die $H$ Sitze einfach an die $H$ größten <strong>Prioritätswerte $\text{Priority}(i, n) = \frac{p_i}{d(n)}$</strong>. Da die globale Rangfolge bei $H \to H+1$ unverändert bleibt und das Verhältnis zweier Prioritätswerte monoton von $p_i / p_j$ abhängt:

$$\frac{p_i'}{p_j'} \ge \frac{p_i}{p_j} \implies \frac{p_i' / d(n)}{p_j' / d(m)} = \frac{p_i'}{p_j'} \cdot \frac{d(m)}{d(n)} \ge \frac{p_i}{p_j} \cdot \frac{d(m)}{d(n)} = \frac{p_i / d(n)}{p_j / d(m)}$$

sind <strong>alle Divisormethoden absolut immun gegen das Alabama-, Bevölkerungs- und Neue-Staaten-Paradoxon!</strong>

### 5.3 Vergleich der fünf historischen Divisormethoden

| Methodenname (Wahlrechtsname) | Urheber & Jahr | Wegweiser $d(n)$ | Divisorfolge $d(0), d(1), d(2), \dots$ | Mindestsitze | Größenvorteil & Optimierungskriterium | Verhalten bzgl. Quotenbedingung |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>1. Jefferson-Methode</strong> (<strong>D'Hondt</strong>) | Jefferson (1792)<br/>D'Hondt (1878) | $n + 1$ (Abrundung) | $1, 2, 3, 4, \dots$ | $0$ Sitze | <strong>Begünstigt große Staaten / Parteien stark</strong> | Verletzt die <strong>obere Quote</strong> ($a_i > \lceil q_i \rceil$) |
| <strong>2. Webster-Methode</strong> (<strong>Sainte-Laguë</strong>) | Webster (1832)<br/>Sainte-Laguë (1910) | $n + 0{,}5$ (Arithm. Mittel) | $0{,}5, 1{,}5, 2{,}5, \dots$ (oder $1, 3, 5, \dots$) | $0$ Sitze | <strong>Vollkommen größenneutral (Unbiased)</strong>; Bundestagswahl | Kann obere und untere Quote selten verletzen |
| <strong>3. Huntington-Hill</strong> (<strong>Equal Proportions</strong>) | Hill (1911)<br/>Huntington (1921) | $\sqrt{n(n+1)}$ (Geom. Mittel) | $0, \sqrt{2}, \sqrt{6}, \sqrt{12}, \dots$ | $1$ Sitz | Minimiert relative Ungleichheit $T_{ij}$; <strong>US-Repräsentantenhaus seit 1941</strong> | Kann obere und untere Quote verletzen |
| <strong>4. Dean-Methode</strong> (<strong>Harmonisches Mittel</strong>) | J. Dean (1832) | $\frac{2n(n+1)}{2n+1}$ (Harm. Mittel) | $0, \frac{4}{3}, \frac{12}{5}, \frac{24}{7}, \dots$ | $1$ Sitz | Minimiert absolute Differenz der Wahlkreisgrößen $p_i/a_i$ | Kann obere und untere Quote verletzen |
| <strong>5. Adams-Methode</strong> (<strong>Kleinste Divisoren</strong>) | J. Q. Adams (1832) | $n$ (Aufrundung) | $0, 1, 2, 3, \dots$ | $1$ Sitz | <strong>Begünstigt kleine Staaten stark</strong> | Verletzt die <strong>untere Quote</strong> ($a_i < \lfloor q_i \rfloor$) |

Für die Huntington-Hill-Methode gilt nach der klassischen Ungleichung vom arithmetischen, geometrischen und harmonischen Mittel (AM-GM-HM):

$$T_{ij} = \frac{a_i / p_i}{a_j / p_j} - 1, \qquad d(n) = \sqrt{n(n+1)}$$

$$n < \underbrace{\frac{2n(n+1)}{2n+1}}_{\text{Dean (HM)}} < \underbrace{\sqrt{n(n+1)}}_{\text{Huntington-Hill (GM)}} < \underbrace{n + 0.5}_{\text{Webster (AM)}} < n + 1$$

---

## 6. Der Unmöglichkeitssatz von Balinski und Young (1982)

### 6.1 Webster verletzt auch die Quotenbedingung

Selbst die völlig symmetrische <strong>Webster-Methode ($d(n) = n + 0{,}5$, kaufmännisches Runden)</strong> verletzt sowohl die untere als auch die obere Quote:
1. <strong>Verletzung der unteren Quote ($H = 10, P = 1000$)</strong>: Staat A habe $p_A = 832$ ($q_A = 8{,}320$, untere Quote <strong>$8$ Sitze</strong>) und drei kleine Staaten B, C, D je $p_i = 56$ ($q_i = 0{,}560$). Mit dem Divisor $x = 111$ erhalten B, C, D wegen $56/111 \approx 0{,}5045 > 0{,}5$ je $1$ Sitz (zusammen $3$ Sitze), während Staat A wegen $832/111 \approx 7{,}4955 < 7{,}5$ auf <strong>$7$ Sitze</strong> abgerundet wird – ein Verstoß gegen seine untere Quote von $8$ Sitzen!
2. <strong>Verletzung der oberen Quote ($H = 10, P = 1000$)</strong>: Staat A habe $p_A = 795$ ($q_A = 7{,}950$, obere Quote <strong>$8$ Sitze</strong>) und fünf kleine Staaten B–F je $p_i = 41$ ($q_i = 0{,}410$). Mit $x = 83$ werden alle fünf kleinen Staaten wegen $41/83 \approx 0{,}4940 < 0{,}5$ auf $0$ abgerundet, während Staat A wegen $795/83 \approx 9{,}5783 > 9{,}5$ alle <strong>$10$ Sitze</strong> erhält – zwei Sitze über seiner oberen Quote!

### 6.2 Theoreme und Beweisidee

1982 bewiesen Balinski und Young ihr fundamentales Theorem:
- <strong>Satz 1 (Charakterisierungssatz)</strong>: Eine für alle Zuteilungsprobleme definierte, anonyme, homogene und konsistente Methode ist genau dann <strong>bevölkerungsmonoton</strong>, wenn sie eine <strong>Divisormethode</strong> mit monoton wachsender Wegweiserfunktion ist.
- <strong>Satz 2 (Unmöglichkeitssatz von Balinski und Young, 1982)</strong>: Für $s \ge 4$ Staaten und $H \ge 7$ Sitze <strong>existiert kein Sitzzuteilungsverfahren, das gleichzeitig die Bevölkerungsmonotonie und die Quotenbedingung ($\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil$) erfüllt</strong>.

Denn bei jeder Divisormethode skaliert die Anpassung des Divisors $x$ alle exakten Quoten multiplikativ mit $\lambda = D/x$ ($p_i/x = \lambda q_i$). Dadurch verschiebt sich die Quote eines großen Staates absolut um $\Delta q_A = |1 - \lambda| q_A$, was bei asymmetrischer Größenverteilung unweigerlich Ganzzahlgrenzen überschreitet.

```mermaid
flowchart TD
    GOAL["Anforderungen an eine ideale Sitzverteilung"]
    MONO["Bevölkerungsmonotonie: stärkeres Wachstum kostet keine Sitze"]
    QUOTA["Quotenbedingung: ⌊qᵢ⌋ ≤ aᵢ ≤ ⌈qᵢ⌉"]
    CHAR["Charakterisierung: Unter den Voraussetzungen ist jede monotone Methode eine Divisormethode"]
    LIMIT["Der gemeinsame Divisor kann die Quote eines großen Staates über die Grenzen verschieben"]
    IMPOSS["Für s ≥ 4 und H ≥ 7 sind beide Anforderungen nicht immer vereinbar"]
    GOAL --> MONO
    GOAL --> QUOTA
    MONO --> CHAR --> LIMIT
    QUOTA --> LIMIT --> IMPOSS
```

Die Beweisidee verbindet beide Sätze: Bevölkerungsmonotonie beschränkt die möglichen Verfahren unter den Voraussetzungen des Satzes 1 auf Divisormethoden. Liegen mehrere kleine Staaten nahe an einer Rundungsgrenze, kann der gemeinsame Divisor $x$ über den Standarddivisor $D=P/H$ steigen müssen, damit die Gesamtzahl $H$ erhalten bleibt. Alle Quoten sinken im selben Verhältnis, aber der absolute Rückgang ist bei einem großen Staat stärker; seine Quote kann unter die untere Grenze fallen. Bei einer Senkung des Divisors kann entsprechend die obere Grenze überschritten werden.

1975 konstruierten Balinski und Young außerdem eine Quotenmethode, die die Quotenbedingung und Haus-Monotonie erfüllt, aber weiterhin das Bevölkerungsparadoxon zulassen kann. Ein Paradoxon zu vermeiden heißt nicht, alle Paradoxa auszuschließen.

---

## 7. Verbindung zum Unmöglichkeitssatz von Arrow

Der Satz von Balinski und Young (1982) wird häufig mit dem <strong>Unmöglichkeitssatz von Arrow</strong> (1951) aus der Social-Choice-Theorie verglichen:

- <strong>Arrow, Aggregation von Präferenzen</strong>: Bei mindestens drei Alternativen kann keine kollektive Rangordnung gleichzeitig etwa Pareto-Effizienz, Unabhängigkeit von irrelevanten Alternativen (IIA) und Nicht-Diktatur erfüllen.
- <strong>Balinski-Young, proportionale Zuteilung</strong>: Unter den Voraussetzungen des Satzes lassen sich Quotenbedingung und Bevölkerungsmonotonie nicht zugleich garantieren.

Diese Sätze bedeuten nicht, dass mathematische Fairness sinnlos ist. Sie zeigen, dass verschiedene nachvollziehbare Fairnesskriterien miteinander kollidieren können und dass Institutionen ihre Kompromisse offenlegen müssen.

1. <strong>Quotenbedingung priorisieren (Hamilton / größte Reste)</strong>: sinnvoll, wenn die Gesamtzahl der Sitze feststeht und jeder Staat innerhalb seiner unteren und oberen Quote bleiben soll.
2. <strong>Monotonie und Vermeidung der behandelten Paradoxa priorisieren (Divisormethoden)</strong>: sinnvoll, wenn Bevölkerungen oder die Sitzzahl wechseln; eine Garantie der Quotenbedingung gibt es dennoch nicht in allen Fällen. Jefferson/D'Hondt begünstigt große Staaten oder Parteien, Webster/Sainte-Laguë strebt Größenneutralität an, Huntington-Hill minimiert ein relatives Ungleichheitsmaß und wird im US-Repräsentantenhaus verwendet, Adams schützt die Mindestvertretung kleiner Staaten.

Dasselbe Problem stellt sich bei der Verteilung von Rechenressourcen, Personal oder Stimmrechten: Sobald stetige Anteile in eine feste Gesamtzahl ganzer Einheiten umgewandelt werden, muss entschieden werden, welche Fairnesskriterien Vorrang haben.

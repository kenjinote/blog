---
title: "Warum das Mischen von Proben Positive mit weniger Tests findet: Die Mathematik von Group Testing und kombinatorischer Suche"
description: "Eine fundierte mathematische Analyse von Group Testing und kombinatorischer Suche: von Robert Dorfmans zweistufigem Pooling (1943) und Shannons informationstheoretischer Schranke über das 12-Münzen-Waagenproblem bis hin zu disjunkten Matrizen nach Kautz-Singleton, Reed-Solomon-Designs und Compressed Sensing."
slug: "group-testing-combinatorial-search-dorfman-pooling-disjunct-matrices-information-theory"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathematik & Informatik"
tags:
  - "Combinatorics"
  - "Information Theory"
  - "Group Testing"
  - "Algorithms"
  - "Mathematics"
math: true
draft: false
---

Angenommen, in einer Population von $1.000$ Personen befindet sich genau eine infizierte (positive) Person. Wie viele diagnostische Tests sind erforderlich, um diese eine Person mit $100\%$-iger Sicherheit zu identifizieren?

Die intuitive Antwort lautet: Man testet alle $1.000$ Personen einzeln nacheinander – also $1.000$ Tests. Die Mathematik und die Informationstheorie liefern jedoch eine völlig andere Antwort. Wenn wir Proben mischen (poolen) können, sodass ein einziger Test die binäre Frage beantwortet: *„Ist in dieser Mischung mindestens eine positive Probe enthalten?“*, dann genügen bei <strong>schrittweiser adaptiver Eingrenzung (Adaptive Group Testing) lediglich $10$ Tests</strong>. Noch erstaunlicher ist: <strong>Selbst wenn das gesamte Mischschema vorab festgelegt wird und alle Tests gleichzeitig in einem einzigen parallelen Durchgang (Non-Adaptive Group Testing) ausgeführt werden, reichen wenige Dutzend Tests aus</strong>, um die positive Person eindeutig zu bestimmen.

Was wie Magie wirkt, ist ein klassisches Teilgebiet der diskreten Mathematik, Statistik, Codierungstheorie und Informationstheorie: <strong>Group Testing (Gruppentestverfahren / Pooling)</strong> und <strong>kombinatorische Suche (Combinatorial Search)</strong>. In diesem Artikel entwickeln wir die vollständige mathematische Theorie von Robert Dorfmans bahnbrechender Arbeit aus dem Jahr 1943 über Claude Shannons informationstheoretische untere Schranken, das berühmte 12-Münzen-Problem und Hwangs verallgemeinerte Binärsuche bis hin zu den <strong>$d$-disjunkten Matrizen (Superimposed Codes)</strong> von Kautz und Singleton, endlichen Körpern (Reed-Solomon-Pooling) sowie modernen Anwendungen in <strong>Compressed Sensing</strong> und der Hochdurchsatz-PCR-Diagnostik (P-BEST).

---

## 1. Der Durchbruch von 1943: Robert Dorfmans zweistufiges Pooling

### 1.1 Der Zweite Weltkrieg und das Wassermann-Engpassproblem

Die mathematische Geschichte des Group Testing begann im Dezember 1943, als der Statistiker <strong>Robert Dorfman</strong> in *The Annals of Mathematical Statistics* seinen sechsseitigen Klassiker *"The Detection of Defective Members of Large Populations"* veröffentlichte.

Während des Zweiten Weltkriegs musste die US-Armee Millionen von Rekruten mittels des Wassermann-Bluttests auf Syphilis untersuchen. Da die Prävalenz $p$ niedrig war (typischerweise $p \approx 0{,}01$ bis $p \approx 0{,}001$), dienten bei Einzeltests über $99\%$ aller Analysen lediglich dazu, gesunde Soldaten als negativ zu bestätigen.

Dorfman schlug ein <strong>zweistufiges Pooling-Verfahren (Two-Stage Pooling)</strong> vor: Die Gesamtpopulation von $N$ Personen wird in disjunkte Gruppen (Pools) der Größe $k$ aufgeteilt.

### 1.2 Dorfmans zweistufiger Algorithmus

1. <strong>Stufe 1 (Pool-Test)</strong>: Jeweils $k$ Blutproben werden zu einem Pool gemischt und mit $1$ Test geprüft.
   - <strong>Ist der Pool negativ</strong> (Wahrscheinlichkeit $(1 - p)^k$): Alle $k$ Personen sind mit einem einzigen Test als negativ bestätigt!
   - <strong>Ist der Pool positiv</strong> (Wahrscheinlichkeit $1 - (1 - p)^k$): Mindestens eine Person im Pool ist positiv; es folgt Stufe 2.
2. <strong>Stufe 2 (Einzelnachtestung)</strong>: Alle $k$ Einzelproben des positiven Pools werden individuell nachgetestet (insgesamt $1 + k$ Tests für diesen Pool).

```mermaid
flowchart TD
    A["Aufteilung von N Proben in disjunkte Pools der Größe k"] --> B["Stufe 1: 1 Test für die Mischung aus k Proben"]
    B --> C{"Ergebnis des Pool-Tests?"}
    C -- "Negativ: Wahrscheinlichkeit (1 - p)^k" --> D["Alle k Personen als negativ bestätigt!<br/>(Verbrauchte Tests insgesamt: 1)"]
    C -- "Positiv: Wahrscheinlichkeit 1 - (1 - p)^k" --> E["Stufe 2: Einzeltest aller k Personen im Pool<br/>(Verbrauchte Tests insgesamt: 1 + k)"]
```

### 1.3 Erwartete Testzahl und optimale Poolgröße $k^*$

Da die Personen unabhängig mit Wahrscheinlichkeit $p$ positiv sind, ist die Wahrscheinlichkeit, dass ein Pool der Größe $k$ vollständig negativ ist, $(1-p)^k$. Ein negativer Pool benötigt einen Test; ein positiver Pool benötigt zusätzlich $k$ Einzeltests. Damit gilt für die erwartete Testzahl eines Pools:

$$\mathbb{E}[T_{\text{pool}}] = 1 \cdot (1-p)^k + (1+k)\left[1-(1-p)^k\right] = 1+k\left[1-(1-p)^k\right]$$

Durch Division durch $k$ ergibt sich die <strong>erwartete Testzahl pro Person</strong> $f(k)$:

$$f(k)=\frac{\mathbb{E}[T]}{N}=\frac{1}{k}+1-(1-p)^k$$

Bei kleiner Prävalenz ($p\ll1$ und $kp\ll1$) gilt näherungsweise $(1-p)^k\approx1-kp$, also:

$$f(k)\approx\frac{1}{k}+kp$$

Der Term $1/k$ beschreibt den Aufwand für den ersten Pool-Test pro Person; $kp$ beschreibt näherungsweise den erwarteten Aufwand durch Nachtests. Behandeln wir $k$ als stetige Variable und setzen die Ableitung auf null, erhalten wir:

$$\frac{d}{dk}\left(\frac{1}{k}+kp\right)=-\frac{1}{k^2}+p=0 \implies k^*\approx\frac{1}{\sqrt{p}}$$

Einsetzen dieses Optimums ergibt die minimale erwartete Testzahl pro Person:

$$\frac{\mathbb{E}[T]_{\min}}{N}\approx2\sqrt{p}$$

> [!TIP]
> <strong>Dorfmans Quadratwurzelgesetz und Finucans Verfeinerung</strong>: Bei kleiner Prävalenz ist die optimale Poolgröße ungefähr $1/\sqrt{p}$. Unter Einbeziehung des Terms zweiter Ordnung $(1-p)^k\approx1-kp+\frac{k(k-1)}{2}p^2$ nähert Finucan (1964) das ganzzahlige Optimum durch $k^*\approx1/\sqrt{p}+1/2$ an.

### 1.4 Konkrete Zahlenbeispiele: deutliche Reduktion der Testzahl

Setzen wir konkrete Zahlen ein:
- <strong>Bei einer Prävalenz von $p = 0{,}01$ ($1\%$)</strong> liefert die Formel $k^* \approx \frac{1}{\sqrt{0{,}01}} = 10$ (exaktes diskretes Optimum: $k^* = 11$). Die erwartete Testanzahl pro Person sinkt auf $\frac{\mathbb{E}[T]}{N} \approx 2\sqrt{0{,}01} = 0{,}20$ (exakt $0{,}1956$). Für $1.000$ Personen werden statt $1.000$ Tests nur <strong>ca. $196$ Tests benötigt – eine Einsparung von $80{,}4\%$</strong>!
- <strong>Bei einer Prävalenz von $p = 0{,}0001$ ($0{,}01\%$)</strong> beträgt die asymptotische optimale Poolgröße ungefähr $k^* = 100$ (das exakte diskrete Optimum ist $101$), und der Aufwand sinkt auf $0{,}02$ Tests pro Person – <strong>eine Reduktion der Testanzahl um $98\%$</strong>!

| Prävalenz $p$ | Anteil Positiver | Asymptotisches $1/\sqrt{p}$ | Exaktes Optimum $k^*$ | Erwartete Tests / Person $\mathbb{E}[T]/N$ | Tests pro $1.000$ Personen | Einsparung |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $p = 0{,}10$ | $1$ von $10$ | $3{,}16$ | $4$ | $0{,}5939$ | $594$ Tests | $40{,}6\%$ |
| $p = 0{,}05$ | $1$ von $20$ | $4{,}47$ | $5$ | $0{,}4262$ | $426$ Tests | $57{,}4\%$ |
| $p = 0{,}01$ | $1$ von $100$ | $10{,}0$ | $11$ | $0{,}1956$ | $196$ Tests | <strong>$80{,}4\%$</strong> |
| $p = 0{,}001$ | $1$ von $1.000$ | $31{,}6$ | $32$ | $0{,}0628$ | $63$ Tests | <strong>$93{,}7\%$</strong> |
| $p = 0{,}0001$ | $1$ von $10.000$ | $100{,}0$ | $101$ | $0{,}01995$ | $20$ Tests | <strong>$98{,}0\%$</strong> |

1957 verbesserte Andrew Sterrett die zweite Stufe: In einem positiven Pool werden die Proben einzeln getestet, bis die erste positive gefunden wird. Anschließend werden die noch nicht getesteten Proben zu einem kleinen Pool zusammengefasst. Ist dieser negativ, genügt dafür ein weiterer Test. Bei kleiner Prävalenz sinkt der asymptotische Aufwand von $2\sqrt{p}$ auf ungefähr $\sqrt{2p}\approx1{,}414\sqrt{p}$ Tests pro Person.

---

## 2. Informationstheoretische untere Schranke (Counting Bound & Shannon-Entropie)

Wie viele Tests sind im absoluten Minimum notwendig, wenn beliebige mehrstufige oder kombinatorische Verfahren zugelassen werden?

### 2.1 Die kombinatorische Zählschranke

Angenommen, unter $N$ Elementen sind genau $d$ positiv ($S\subset[N]$, $|S|=d$); bei höchstens $d$ Positiven gibt es entsprechend $\sum_{i=0}^{d}\binom{N}{i}$ mögliche Zustände. Jeder Test fragt, ob eine Teilmenge $Q$ mindestens ein positives Element enthält, und liefert nur ein Bit. Damit eine adaptive oder nicht-adaptive Strategie alle möglichen Mengen fehlerfrei unterscheiden kann, muss gelten:

$$2^T\ge\binom{N}{d}\implies T\ge\log_2\binom{N}{d}$$

Für den dünn besetzten Bereich $d\ll N$ folgt mit den üblichen Schranken für Binomialkoeffizienten:

$$T\ge\log_2\binom{N}{d}=d\log_2\frac{N}{d}+O(d)$$

### 2.2 Shannons Entropieschranke im probabilistischen Modell

Ist jedes Element unabhängig mit Wahrscheinlichkeit $p$ positiv, so besteht der Zustandsvektor aus unabhängigen Bernoulli-Variablen $X_i\sim\text{Bernoulli}(p)$. Seine gesamte Unsicherheit beträgt:

$$H(\mathbf{X})=N H_2(p), \qquad H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$$

Ein binärer Test kann höchstens ein Bit Information liefern. Für eine fehlerfreie Rekonstruktion muss daher im Erwartungswert gelten:

$$\mathbb{E}[T]\ge N H_2(p) \implies \frac{\mathbb{E}[T]}{N}\ge H_2(p)$$

Für $p\ll1$ gilt $H_2(p)\approx p\log_2(1/p)+p/\ln2$. Setzen wir $d=Np$, erhalten wir wieder die Größenordnung $d\log_2(N/d)$. Bei kleiner Fehlerwahrscheinlichkeit ergibt Fanos Ungleichung eine entsprechende nahe Schranke.

$$H_2(p)\approx p\log_2\frac{1}{p}+\frac{p}{\ln2}$$

> [!IMPORTANT]
> <strong>Lücke zwischen Dorfman und dem informationstheoretischen Minimum</strong>: Bei $N=1.000$ und einem positiven Element ($d=1$, $p=0{,}001$) benötigt Einzeltestung $1.000$ Tests. Dorfmans zweistufiges Verfahren benötigt ungefähr $2\sqrt{Nd}\approx63$ Tests, während die Zählschranke nur $\lceil\log_2\binom{1000}{1}\rceil=10$ Tests fordert. Mehr adaptive Stufen oder aufwendigere nicht-adaptive Designs können diese Lücke verkleinern.

---

## 3. Adaptives Group Testing vs. Nicht-Adaptives Design

### 3.1 Binäre Suche und Hwangs verallgemeinertes Binary Splitting

Beim <strong>adaptiven Group Testing</strong> wird jeder nächste Pool anhand der bisherigen Testergebnisse ausgewählt. Gibt es unter $N$ Personen genau ein positives Element, halbiert Binary Splitting den Suchraum bei jedem Test und benötigt $\lceil\log_2N\rceil$ Tests – bei $N=1.000$ also $10$.

Für $d>1$ wären $d\log_2N$ Tests nötig, wenn man die Suche für jedes positive Element separat wiederholt. Hwangs 1972 vorgestellter Algorithmus wählt aus den noch nicht klassifizierten $n$ Elementen einen Pool der Größe $2^\alpha$, wobei

$$\alpha=\left\lfloor\log_2\frac{n-d+1}{d}\right\rfloor$$

und damit von der Größenordnung $n/d$ ist. Ist der Pool negativ, werden seine Elemente mit einem Test ausgeschlossen. Ist er positiv, wird darin per Binärsuche ein positives Element gefunden; anschließend wird mit den verbleibenden Elementen fortgefahren. Insgesamt genügen

$$T\le d\log_2\frac{N}{d}+O(d)$$

Tests, also die informationstheoretische Größenordnung.

### 3.2 Das 12-Münzen-Waagenproblem: ternäre Information

Unter $12$ äußerlich gleichen Münzen ist genau eine gefälscht und entweder schwerer oder leichter. Es gibt daher $24$ Hypothesen. Eine Balkenwaage hat drei mögliche Ergebnisse: linke Seite schwerer $(-1)$, Gleichgewicht $(0)$ oder rechte Seite schwerer $(+1)$. Drei Wägungen können höchstens $3^3=27$ Zustände unterscheiden.

$$3^T=3^3=27\ge24$$

Beim ersten Wiegen $6$ Münzen gegen $6$ zu legen ist ungeeignet, weil Gleichgewicht dann unmöglich ist. Jeder der beiden möglichen Ausschläge ließe $12$ Hypothesen übrig, aber zwei weitere Wägungen können höchstens $3^2=9$ Fälle unterscheiden. Stattdessen wiegt man $\{1,2,3,4\}$ gegen $\{5,6,7,8\}$ und lässt $\{9,10,11,12\}$ außen. Die $24$ Hypothesen verteilen sich so gleichmäßig auf die drei Ergebnisse mit je acht Fällen.

1. **Erste Wägung: $\{1,2,3,4\}$ gegen $\{5,6,7,8\}$.**
   - **Gleichgewicht:** Die Münzen $1$ bis $8$ sind echt; die Fälschung ist unter $9$ bis $12$. Wiege bei der zweiten Wägung die echten Münzen $1,2,3$ gegen $9,10,11$. Bei Gleichgewicht ist Münze $12$ falsch; vergleiche sie bei der dritten Wägung mit einer echten Münze, um festzustellen, ob sie schwerer oder leichter ist. Bei einem Ausschlag zeigt die Richtung, ob eine der Münzen $9,10,11$ schwerer oder leichter ist; vergleiche bei der dritten Wägung $9$ mit $10$. Ein Ausschlag identifiziert die Fälschung, bei Gleichgewicht ist es Münze $11$.
   - **Links schwerer:** Die verbleibenden Möglichkeiten sind $1H,2H,3H,4H,5L,6L,7L,8L$; $H$ bedeutet schwerer und $L$ leichter. Münzen $9$ bis $12$ sind nun als echt bekannt.

2. **Zweite Wägung nach einem linken Ausschlag: $\{1,2,5\}$ gegen $\{3,6,9\}$**, wobei Münze $9$ echt ist und $4,7,8$ außen bleiben.
   - **Links schwerer:** Es bleiben $1H,2H,6L$. Vergleiche bei der dritten Wägung $1$ mit $2$: Ein Ausschlag identifiziert die schwerere Münze; Gleichgewicht bedeutet, dass Münze $6$ leichter ist.
   - **Rechts schwerer:** Es bleiben $3H,5L$. Vergleiche bei der dritten Wägung Münze $3$ mit der echten Münze $9$.
   - **Gleichgewicht:** Es bleiben $4H,7L,8L$. Vergleiche bei der dritten Wägung $7$ mit $8$: Die leichtere ist falsch; bei Gleichgewicht ist Münze $4$ schwerer.

Ein rechter Ausschlag bei der ersten Wägung wird spiegelbildlich behandelt.

> [!NOTE]
> Die Zählschranke allein genügt nicht für $13$ Münzen in drei Wägungen, obwohl $2\cdot13=26\le27$. Ohne bekannte echte Referenzmünze müssen beim ersten Wiegen gleich viele Münzen auf beiden Seiten liegen. Für einen Ausschlag braucht man $2k\le9$, also $k\le4$; beim Gleichgewicht bleiben dann mindestens $2(13-2k)\ge10$ Hypothesen übrig, mehr als die verbleibenden zwei Wägungen unterscheiden können.

### 3.3 Warum adaptives Testen in PCR-Laboren schwierig ist

Ein RT-PCR-Lauf dauert etwa zwei bis drei Stunden. Bei zehn adaptiven Stufen kann die Diagnose deshalb rund $30$ Stunden dauern, weil jede nächste Poolbildung auf das vorherige Ergebnis warten muss. Wiederholtes Öffnen und Umfüllen der Proben erhöht außerdem Aufwand und Kontaminationsrisiko. Nicht-adaptive Designs legen die Pools vorher fest und führen alle Tests in einem Durchgang parallel aus.

---

## 4. Nicht-Adaptives Group Testing (NAGT) und $d$-disjunkte Matrizen

### 4.1 Die Pooling-Matrix $\mathbf{M}$ und Boolesche ODER-Überlagerung

<strong>William H. Kautz und Richard C. Singleton (1964)</strong> formulierten das nicht-adaptive Group Testing über eine binäre $T \times N$-Matrix $\mathbf{M} \in \{0, 1\}^{T \times N}$, wobei $M_{i, j} = 1$ bedeutet, dass Probe $j$ in Pool $i$ enthalten ist. Der Indikator $x_j$ ist $1$, wenn Probe $j$ positiv ist, und sonst $0$. Der Ergebnisvektor $\mathbf{y} \in \{0, 1\}^T$ ergibt sich als <strong>bitweise Boolesche ODER-Überlagerung (Superimposition)</strong> der Spalten der positiven Menge $S$ ($|S| \le d$):

$$y_i=\bigvee_{j=1}^{N}(M_{i,j}\land x_j)=\bigvee_{j\in S}M_{i,j}\qquad(i=1,2,\ldots,T)$$

$$\mathbf{y} = \mathbf{M} \odot \mathbf{x} = \bigvee_{j \in S} \mathbf{M}_{*, j}$$

### 4.2 $d$-separable und $d$-disjunkte Matrizen

Eine Matrix heißt $d$-separabel, wenn die bitweisen ODER-Ergebnisse jeder zwei verschiedenen Spaltenmengen mit höchstens $d$ Elementen verschieden sind. Damit ist die positive Menge eindeutig bestimmt, auch wenn eine direkte Suche durch alle möglichen Mengen bis zu $O(N^d)$ Aufwand erfordert.

$$\bigcup_{j\in S_1}\operatorname{supp}(\mathbf{M}_{*,j}) \ne \bigcup_{j\in S_2}\operatorname{supp}(\mathbf{M}_{*,j}) \qquad(S_1\ne S_2,\ |S_1|,|S_2|\le d)$$

Eine Matrix $\mathbf{M}$ heißt <strong>$d$-disjunkt ($d$-Disjunct Matrix)</strong>, wenn der Träger (Support) keiner Spalte $j_0 \notin S$ in der Vereinigung der Träger von $d$ beliebigen anderen Spalten $S$ enthalten ist:

$$\text{supp}(\mathbf{M}_{*, j_0}) \not\subseteq \bigcup_{j \in S} \text{supp}(\mathbf{M}_{*, j}) \qquad (\forall |S| \le d, \; \forall j_0 \notin S)$$

Das bedeutet: Für jede negative Probe $j_0 \notin S$ existiert mindestens ein <strong>„Zeugentest“ (Zeile $i^*$)</strong>, an dem $j_0$ teilnimmt ($M_{i^*, j_0} = 1$), aber keine einzige der $d$ positiven Proben ($y_{i^*} = 0$).

```mermaid
flowchart TD
    subgraph DisjunctDE["Geometrische Struktur einer d-disjunkten Matrix"]
        ColS["Boolesche ODER-Vereinigung der d positiven Spalten<br/>y = ⋁_{j ∈ S} M_{*, j}"]
        ColJ["Spaltenvektor einer beliebigen negativen Probe j0 ∉ S<br/>M_{*, j0}"]
        Witness["Garantierte Zeugenzeile i* existiert:<br/>M_{i*, j0} = 1 UND y_{i*} = 0 (Test i* ist Negativ!)"]
        ColS --> Witness
        ColJ --> Witness
        Witness --> Result["Negative Probe j0 wird nie durch S verdeckt:<br/>Lineare COMP-Decodierung in O(TN) ohne Falsch-Positive!"]
    end
```



### 4.3 COMP-Decodierung sowie DD und SCOMP

Dadurch gelingt die Decodierung mit dem <strong>COMP-Algorithmus (Combinatorial Orthogonal Matching Pursuit)</strong> in linearer Zeit $O(TN)$: Alle Proben, die in mindestens einem negativen Test vorkommen, werden als negativ gestrichen; die verbleibenden Proben sind exakt die positiven! Während die kombinatorische untere Schranke nach D'yachkov-Rykov, Ruszinkó und Füredi $T = \Omega\left(\frac{d^2}{\log d} \log N\right)$ Zeilen verlangt, erreichen explizite und zufällige Konstruktionen $T = O(d^2 \log N)$ Tests.

### 4.4 Konkrete $1$-disjunkte Matrix: 9 Proben und 6 Tests

Betrachten wir eine $6\times9$-Matrix für $N=9$ Proben und höchstens einen positiven Fall ($d=1$). Jede Probe nimmt an zwei Tests teil:

$$\mathbf{M}=\begin{pmatrix}
1&1&1&0&0&0&0&0&0\\
0&0&0&1&1&1&0&0&0\\
0&0&0&0&0&0&1&1&1\\
1&0&0&1&0&0&1&0&0\\
0&1&0&0&1&0&0&1&0\\
0&0&1&0&0&1&0&0&1\n\end{pmatrix}$$

Jede Spalte hat Gewicht $w=2$, und zwei Spalten überschneiden sich in höchstens einer Zeile. Ist nur Probe $5$ positiv, gilt:

$$\mathbf{y}=\mathbf{M}_{*,5}=(0,1,0,0,1,0)^\top$$

Die Pools $2$ und $5$ sind positiv. COMP streicht anhand der negativen Pools $1$, $3$, $4$ und $6$ alle anderen Proben; nur Probe $5$ bleibt übrig.

---

## 5. Konkrete Pooling-Konstruktionen: vom 2D-Gitter zu Reed-Solomon-Designs

### 5.1 2D-Gitter-Pooling und das Problem der Geister-Positiven

Ordnet man $N = 100$ Proben in einem $10 \times 10$-Gitter an und testet $10$ Zeilen-Pools sowie $10$ Spalten-Pools ($T = 20$), lässt sich $d = 1$ positive Probe sofort am Schnittpunkt ablesen ($1$-disjunkt). Bei $d = 2$ positiven Proben an den Positionen $(2, 4)$ und $(6, 9)$ schlagen jedoch die Zeilen $R_2, R_6$ und Spalten $C_4, C_9$ an, wodurch an $(2, 9)$ und $(6, 4)$ zwei falsche <strong>„Geister-Positive“ (Shadow Defectives)</strong> entstehen!

### 5.2 Kautz-Singleton-Polynome über endlichen Körpern

Kautz und Singleton lösten dieses Problem durch <strong>Polynomauswertung über endlichen Körpern $\mathbb{F}_q$ (Reed-Solomon-Codes)</strong>. Wir wählen eine Primzahlpotenz $q$ und weisen jeder Probe $j$ ein anderes Polynom $P_j(x)\in\mathbb{F}_q[x]$ vom Grad höchstens $k-1$ zu. Weil es $q^k$ solche Polynome gibt, sind bis zu $N=q^k$ Proben möglich. Für jeden von $w$ ausgewählten Auswertungspunkten $x_m$ wird je ein Pool für jeden Wert $y\in\mathbb{F}_q$ angelegt. Somit gibt es $T=wq$ Pools, und Probe $j$ kommt genau dann in Pool $(x_m,y)$ vor, wenn $y=P_j(x_m)$ gilt.

$$N=q^k,\qquad T=wq,\qquad M_{(m,y),j}=1\iff y=P_j(x_m)$$

Zwei verschiedene Polynome vom Grad höchstens $k-1$ stimmen an höchstens $k-1$ Auswertungspunkten überein. Eine negative Probe kann daher mit jeder der höchstens $d$ positiven Proben höchstens $k-1$ gemeinsame Pools haben. Wählen wir mehr Auswertungspunkte als diese Überschneidungen abdecken können, bleibt mindestens ein Zeugenpool übrig:

$$w\ge d(k-1)+1\qquad(w\le q)$$

Für $q=11$, $k=2$ und $d=2$ genügen beispielsweise $w=3$ Auswertungspunkte. Damit lassen sich $121$ Proben mit $33$ parallelen Tests unterscheiden.

---

### 5.3 Testzahl nicht-adaptiver Verfahren: $O(d^2 \log N)$ und die theoretische Grenze

Zufällige binäre Matrizen, in denen jede Probe mit Wahrscheinlichkeit $1/(d+1)$ einem Pool zugeordnet wird, liefern per Union Bound eine $d$-disjunkte Konstruktion mit $T=O(d^2\log N)$ Tests. Explizite Konstruktionen wie Kautz-Singleton und Porat-Rothschild erreichen dieselbe Größenordnung.

$$T=O(d^2\log N)$$

D’yachkov und Rykov (1982), Ruszinkó (1994) und Füredi (1996) bewiesen für $d$-disjunkte Matrizen im asymptotischen Bereich $d\ge2$ die untere Schranke:

$$T=\Omega\left(\frac{d^2}{\log d}\log N\right)$$

Für Nullfehlergarantien im nicht-adaptiven Worst Case kostet Parallelisierung daher mehr Tests; probabilistische Designs mit kleiner Fehlerwahrscheinlichkeit können $O(d\log N)$ erreichen.

| Verfahren | Tests $T$ | Stufen | Decodierung | Fehlergarantie |
| :--- | :--- | :--- | :--- | :--- |
| Einzeltestung | $N$ | $1$ | $O(N)$ | Nullfehler |
| Dorfman (1943) | $\mathbb{E}[T]\approx2\sqrt{Nd}$ | $2$ | $O(N)$ | Nullfehler |
| Adaptives Binary Splitting (Hwang) | $d\log_2(N/d)+O(d)$ | $O(d\log(N/d))$ | $O(d\log N)$ | Nullfehler |
| Nicht-adaptive $d$-disjunkte Matrix | $O(d^2\log N)$; untere Schranke $\Omega((d^2/\log d)\log N)$ | $1$ | $O(d^2N\log N)$ | Nullfehler für $|S|\le d$ |
| Probabilistisches NAGT (DD / LP) | $O(d\log(N/d))$ | $1$ | $O(TN)$ oder $\mathrm{poly}(N)$ | hohe Erfolgswahrscheinlichkeit |

---

## 6. Rauschen, Compressed Sensing und moderne Anwendungen

| Merkmal | Adaptives Group Testing (Hwang) | Nicht-Adaptives Group Testing ($d$-disjunkt) | Compressed Sensing (Candès-Tao-Donoho) |
| :--- | :--- | :--- | :--- |
| <strong>Algebraische Struktur</strong> | Entscheidungsbaum über $\{0, 1\}$ | Boolescher Halbring $(\{0, 1\}, \lor, \land)$ | Reeller Körper $(\mathbb{R}, +, \times)$, $\mathbf{y} = \mathbf{\Phi}\mathbf{x} + \mathbf{e}$ |
| <strong>Matrix-Bedingung</strong> | Dynamische Gleichverteilung ($1$ Bit/Test) | <strong>$d$-Disjunktheit</strong> | <strong>Restricted Isometry Property (RIP)</strong> |
| <strong>Testanzahl $T$</strong> | $d \log_2(N/d) + O(d)$ | $O(d^2 \log N)$ (exakt) / $O(d \log N)$ (probabilistisch) | $O(d \log(N/d))$ |
| <strong>Decodier-Algorithmus</strong> | Sequenzielle Binärsuche | <strong>COMP / DD / SCOMP / Belief Propagation</strong> | <strong>OMP / Basis Pursuit ($\ell_1$-Minimierung)</strong> |

### 6.1 Verdünnungseffekt und rauschbehaftetes Group Testing

Bei großen Pools kann die Verdünnung viraler RNA ein positives Ergebnis unter die Nachweisgrenze drücken und falsch-negative Befunde verursachen. Bei RT-PCR steigt der Ct-Wert näherungsweise um $\log_2 k$, wenn eine Probe um den Faktor $k$ verdünnt wird. Wenn bis zu $e$ Testergebnisse fehlerhaft sein können, verlangt eine $(d,2e)$-disjunkte Matrix für jede negative Probe mindestens $2e+1$ Zeugenzeilen. NCOMP nutzt die Zahl negativer Tests zur robusten Klassifikation; für probabilistische Fehlermodelle kommen Belief Propagation und lineare Programmierung zum Einsatz.

### 6.2 Verbindung zu Compressed Sensing

Group Testing rekonstruiert einen dünn besetzten binären Vektor aus Booleschen OR-Messungen; Compressed Sensing rekonstruiert einen reellwertigen dünn besetzten Vektor aus linearen Messungen:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x}+\mathbf{e}$$

Für Group Testing werden Bedingungen wie $d$-Disjunktheit verwendet, für Compressed Sensing etwa die Restricted Isometry Property (RIP) oder geringe Kohärenz. Zu den Decodern gehören OMP und Basis Pursuit beziehungsweise LASSO, bei denen die $\ell_0$-Optimierung durch eine $\ell_1$-Optimierung angenähert wird:

$$\min_{\mathbf{x}\in\mathbb{R}^N}\|\mathbf{x}\|_1 \quad \text{unter der Nebenbedingung} \quad \mathbf{\Phi}\mathbf{x}=\mathbf{y}$$

Quantitative PCR-Messungen können außerdem zu einem Addierkanal oder zu nicht-negativem Compressed Sensing führen; unter passenden Modellen sinkt die Zahl der Messungen auf $O(d\log(N/d))$.

### 6.3 Mehrfachzugriffskanäle und Netzwerküberwachung

In Wi-Fi, Mobilfunk und RFID teilen sich viele Geräte einen Kanal, während jeweils nur wenige aktiv senden. Ist keines der abgefragten Geräte aktiv, bleibt der Kanal still; senden mehrere, entsteht ein belegter Kanal oder eine Kollision. Das entspricht einem Gruppentest auf aktive Elemente. Baumverfahren zur Kollisionsauflösung teilen die Kandidatengruppe adaptiv; Verfahren wie Count-Min Sketch helfen, Heavy-Hitter-Verkehr und ungewöhnliche Datenströme zu erkennen.

### 6.4 Genomische Bibliotheken und P-BEST

Kombinatorische Testdesigns wurden bei der Suche nach bestimmten Sequenzen in DNA-Bibliotheken eingesetzt. Während der COVID-19-Pandemie nutzte P-BEST (Shental et al., *Science Advances*, 2020) eine Reed-Solomon-artige Pooling-Matrix, um $384$ Proben in $48$ parallelen PCR-Reaktionen zu untersuchen. Jede Probe wird dabei auf sechs Pools verteilt. Der japanische Ausgangstext berichtet, dass damit bis zu vier oder fünf positive Proben in einem Durchgang identifiziert und der Durchsatz verachtfacht werden konnten; diese Angaben wurden hier nicht unabhängig anhand der Primärstudie geprüft.

---

## 7. Fazit: Überlagerung und Trennung als mathematisches Prinzip

1. Dorfmans zweistufiges Pooling senkt bei kleiner Prävalenz die erwartete Testzahl pro Person auf ungefähr $2\sqrt{p}$.
2. Die kombinatorische Zählschranke und Shannons Entropie verlangen mindestens Tests der Größenordnung $d\log_2(N/d)$.
3. Adaptives Group Testing kann sich dieser Schranke mit Hwangs verallgemeinertem Binary Splitting annähern.
4. Nicht-adaptive $d$-disjunkte Matrizen erlauben parallele Tests und eine COMP-Decodierung in $O(TN)$ Zeit, benötigen für garantierte Nullfehler im Worst Case jedoch mehr Tests.
5. Dieselben Ideen tauchen in Compressed Sensing, Kollisionsauflösung und genomischer beziehungsweise klinischer Hochdurchsatzdiagnostik wieder auf.

Group Testing überlagert Proben in einem berechneten Muster und trennt aus den logischen Testergebnissen die einzelnen positiven Elemente. So lässt sich aus begrenzten Messressourcen mehr Information gewinnen.

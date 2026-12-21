---
title: "Warum das ewige Verdoppeln beim Glücksspiel scheitert: Das Ruinproblem des Spielers und die Mathematik der Martingale"
description: "Eine strenge mathematische Analyse des Martingal-Verdopplungssystems, des Ruinproblems des Spielers von Huygens und Pascal mittels absorbierender Markow-Ketten sowie der modernen Martingaltheorie und des Optional Stopping Theorems von Paul Lévy und Joseph Leo Doob."
slug: "gamblers-ruin-martingale-betting-doob-optional-stopping-theorem-stochastic-processes"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Mathematik"
tags:
  - "Probability Theory"
  - "Stochastic Processes"
  - "Martingales"
  - "Mathematical Finance"
  - "Mathematics"
math: true
draft: false
---

## Einleitung: Der verführerische Casino-Mythos des 18. Jahrhunderts

Im Jahr 1754 versuchte der berühmte Venezianer <strong>Giacomo Casanova</strong> in den Spielsalons von Venedig das Schicksal beim Kartenspiel *Pharao* durch ein vermeintlich unfehlbares mathematisches System zu bezwingen: Er verdoppelte nach jedem Verlust seinen Einsatz (<strong>Martingal-Strategie</strong>). Nachdem er die Diamanten seiner Geliebten verpfändet hatte, verlor er an einem einzigen Nachmittag durch eine Pechsträhne 5.000 Zechinen und stand vor dem Nichts. Auch <strong>Charles Wells</strong>, der 1891 die Bank von Monte Carlo sprengte, verlor bei seiner Rückkehr nach einer Verlustserie sein Vermögen; später wurde er wegen Betrugs inhaftiert und starb 1922 mittellos in Paris.

Warum fühlen sich manche Spieler und Spekulanten von der Martingal-Verdopplungsstrategie angezogen? Eine Folge kleiner Gewinne kann leicht als dauerhafter Vorteil missverstanden werden. Betrachten wir ein binäres Spiel mit einfacher Auszahlung ($1:1$), Gewinnwahrscheinlichkeit $p \in (0, 1)$ und Verlustwahrscheinlichkeit $q = 1 - p$. Der Spieler setzt in Runde $1$ genau $\$1$. Verliert er, setzt er in den folgenden Runden $\$2, \$4, \$8, \dots, \$2^{k-1}$. Sobald er in Runde $k$ zum allerersten Mal gewinnt, beträgt sein Nettogewinn:

$$\Delta W = 2^{k-1} - \sum_{j=0}^{k-2} 2^j = 2^{k-1} - (2^{k-1} - 1) = +\$1$$

Da die Wahrscheinlichkeit, für immer zu verlieren, gegen Null strebt ($\lim_{k \to \infty} q^k = 0$), scheint der Gewinn von $+\$1$ mit Wahrscheinlichkeit $1$ ($\mathbb{P}(\tau < \infty) = 1$) garantiert zu sein! Wo liegt der mathematische Trugschluss?

---

## 1. Die Falle des endlichen Kapitals und Talebs „Dampfwalze“

### 1.1 Kapitalbedarf und Tischlimits

Das Versprechen, mit Wahrscheinlichkeit 1 einen Dollar zu gewinnen, setzt unausgesprochen unbegrenztes Spielerkapital ($B=\infty$) und unbegrenzt hohe Einsätze voraus. In Wirklichkeit sind Kapital und häufig auch der Höchsteinsatz begrenzt. Für bis zu $K$ aufeinanderfolgende Verluste ist insgesamt nötig:

$$B_K=\sum_{j=0}^{K-1}2^j=2^K-1$$

| Verluste $k$ | Einsatz $b_k=2^{k-1}$ | Kapitalbedarf $B_k=2^k-1$ | Nettogewinn bei Sieg | $q^k$ (fair $q=0,5$) | $q^k$ (Roulette $q=19/37$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $1$ | $\$1$ | $\$1$ | $+\$1$ | $50,000\%$ | $51,351\%$ |
| $3$ | $\$4$ | $\$7$ | $+\$1$ | $12,500\%$ | $13,541\%$ |
| $5$ | $\$16$ | $\$31$ | $+\$1$ | $3,125\%$ | $3,571\%$ |
| $10$ | $\$512$ | $\$1.023$ | $+\$1$ | $0,0977\%$ | $0,1275\%$ (etwa 1 zu 784) |
| $15$ | $\$16.384$ | $\$32.767$ | $+\$1$ | $0,00305\%$ | $0,004553\%$ (etwa 1 zu 21.965) |
| $20$ | $\$524.288$ | $\$1.048.575$ | $+\$1$ | $0,000095\%$ | $0,000163\%$ (etwa 1 zu 615.124) |
| $30$ | $\$536.870.912$ | $\$1.073.741.823$ | $+\$1$ | $9,31\times10^{-10}$ | $2,07\times10^{-9}$ |

Für zehn Verluste in Folge beträgt die Wahrscheinlichkeit beim europäischen Roulette $q^{10}=(19/37)^{10}\approx0,1275\%$. Bei 50 Spielen pro Stunde liegt die erwartete Wartezeit bis zur ersten solchen Serie bei:

$$\mathbb{E}[T_{10}]=\frac{1-q^{10}}{(1-q)q^{10}}\approx1.610\text{ Spiele}\approx32\text{ Stunden}$$

Das ist ein Mittelwert, kein regelmäßiger Abstand. Um zwanzig Verluste auszuhalten, muss man über eine Million Dollar riskieren, um einen Dollar zu gewinnen.

### 1.2 Exakter Erwartungswert eines Zyklus mit begrenztem Kapital

Ein Zyklus hat zwei mögliche Ausgänge: Gewinn von einem Dollar mit Wahrscheinlichkeit $1-q^K$ oder Verlust des gesamten Kapitals mit Wahrscheinlichkeit $q^K$. Daher gilt:

$$\mathbb{E}[\Delta W]=(1-q^K)-(2^K-1)q^K=1-(2q)^K\le0\quad(q\ge1/2)$$

Im fairen Spiel ist der Erwartungswert für jedes endliche $K$ gleich null. Bei Hausvorteil ($q>1/2$) wird er negativ und verschlechtert sich mit wachsendem $K$. Denn der erwartete Gesamtumsatz eines Zyklus beträgt:

$$\mathbb{E}[S_K]=\sum_{j=0}^{K-1}(2q)^j=\frac{(2q)^K-1}{2q-1}$$

Der erwartete Ertrag je gesetztem Dollar ist $p-q=-(2q-1)$; damit ergibt sich wieder $\mathbb{E}[\Delta W]=1-(2q)^K$. Beim europäischen Roulette beträgt dieser Erwartungswert für $K=1,10,20$ ungefähr $-0,0270$, $-0,3056$ und $-0,7047$ Dollar.

```mermaid
flowchart TD
    Start["Start des Zyklus: Einsatz b₁ = 1 Dollar, Kapital B = 2^K - 1"] --> Round["Runde k: Einsatz b_k = 2^(k-1)"]
    Round -->|"Sieg mit Wahrscheinlichkeit p"| Win["Vorverluste ausgeglichen, Nettogewinn +1 Dollar"]
    Round -->|"Niederlage mit Wahrscheinlichkeit q"| Check{"k erreicht K?"}
    Check -->|"Nein"| Double["Einsatz verdoppeln: b_(k+1) = 2^k"]
    Double --> Round
    Check -->|"Ja"| Ruin["Totalverlust: -(2^K - 1)"]
    Win --> Expect["Exakter Erwartungswert des Zyklus: 1 - (2q)^K"]
    Ruin --> Expect
```

### 1.3 Unendlicher erwarteter Kapitaleinsatz und Tail-Risiko

Im unbegrenzten fairen Spiel beträgt die Wahrscheinlichkeit, erstmals in Runde $k$ zu gewinnen, $2^{-k}$. Der erwartete letzte Einsatz, der für den Gewinn von einem Dollar nötig ist, ist unendlich:

$$\mathbb{E}[b_\tau]=\sum_{k=1}^{\infty}2^{k-1}\mathbb{P}(\tau=k)=\sum_{k=1}^{\infty}\frac12=+\infty$$

Das System verbessert den Erwartungswert nicht, sondern formt die Ertragsverteilung stark linksschief: viele kleine Gewinne stehen einem seltenen katastrophalen Verlust gegenüber. Nassim Nicholas Taleb beschreibt dies als „Pennys vor einer Dampfwalze sammeln“.

Barings und LTCM veranschaulichen gehebelte Tail-Risiken, waren aber keine Casino-Martingal-Systeme. Der britische Untersuchungsbericht dokumentiert Nick Leesons nicht autorisierte Futures- und Optionspositionen, darunter eine große Long-Position in Nikkei-Futures nach dem Kobe-Erdbeben. Der Bericht der U.S. President’s Working Group bringt den Beinahe-Zusammenbruch von LTCM mit übermäßiger Verschuldung in Verbindung. Die Analogie betrifft gehebelte Extremverluste, nicht die Gleichsetzung mit dem hier untersuchten Wettsystem.

## 2. Das Ruinproblem des Spielers von Huygens und Pascal (1657)

### 2.1 Historischer Hintergrund und absorbierende Irrfahrt

Das Ruinproblem des Spielers zählt zu den frühen Grundproblemen der Wahrscheinlichkeitstheorie. Der Briefwechsel zwischen Blaise Pascal und Pierre de Fermat von 1654 trug zur Entstehung des Fachs bei. 1656 übermittelte Pascal über seinen Freund Carcavi dem niederländischen Physiker und Mathematiker Christiaan Huygens die Frage, wie sich die Gewinnchancen zweier Spieler berechnen lassen, die um Punkte spielen, bis einer sein Kapital verloren hat. Huygens nahm sie 1657 als eine von fünf offenen Fragen in sein Werk *De ratiociniis in ludo aleae* auf. Jacob Bernoulli (*Ars Conjectandi*, 1713) und Abraham de Moivre (*The Doctrine of Chances*, 1711/1718) entwickelten später allgemeine Lösungen.

Der Spieler startet mit $X_0=k$ Einheiten, die Bank mit $N-k$; das Gesamtkapital bleibt $N$. Bei unabhängigen, identisch verteilten Schritten gilt:

$$X_t=X_{t-1}+\xi_t,\qquad \mathbb{P}(\xi_t=+1)=p,\quad\mathbb{P}(\xi_t=-1)=q=1-p$$

Das Spiel endet an einer der absorbierenden Grenzen $0$ und $N$:

$$\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$$

Die Wahrscheinlichkeit, das Ziel vor dem Ruin zu erreichen, und ihre Ergänzung lauten:

$$P_k=\mathbb{P}(X_\tau=N\mid X_0=k),\qquad R_k=\mathbb{P}(X_\tau=0\mid X_0=k)=1-P_k$$

### 2.2 Differenzengleichung und exakte Lösung

Eine Fallunterscheidung nach dem ersten Schritt und die Markov-Eigenschaft ergeben für $1\le k\le N-1$:

$$P_k=pP_{k+1}+qP_{k-1},\qquad P_0=0,\quad P_N=1$$

Da $p+q=1$, gilt für die benachbarten Differenzen:

$$p(P_{k+1}-P_k)=q(P_k-P_{k-1})$$

Mit $\Delta_k=P_{k+1}-P_k$ folgt $\Delta_k=(q/p)\Delta_{k-1}$ und somit:

$$P_{j+1}-P_j=(q/p)^jP_1$$

Die Teleskopsumme von $j=0$ bis $k-1$ liefert:

$$P_k-P_0=P_1\sum_{j=0}^{k-1}(q/p)^j$$

Für $p=q=1/2$ ist das Verhältnis 1, also $P_k=kP_1$. Aus $P_N=1$ folgt $P_1=1/N$ und damit $P_k=k/N$, $R_k=(N-k)/N$.

Für $p\ne q$ ergibt die geometrische Summe zusammen mit $P_N=1$:

$$P_k=\frac{1-(q/p)^k}{1-(q/p)^N},\qquad R_k=1-P_k$$

Für $q/p\to1$ geht diese Formel stetig in $k/N$ über.

## 3. Drei Folgerungen aus der Ruinwahrscheinlichkeit

### 3.1 Sichere Ruinwahrscheinlichkeit bei einer unendlich reichen Bank

Im fairen Spiel ist $P_k=k/N$. Für endliches Spielerkapital $k$ und eine obere Grenze, die gegen unendlich geht, gilt:

$$\lim_{N\to\infty}P_k=0,\qquad \lim_{N\to\infty}R_k=1$$

Die symmetrische einfache Irrfahrt auf $\mathbb{Z}$ ist rekurrent (genauer: nullrekurrent) und schwankt unbeschränkt. Mit einer absorbierenden Grenze bei $0$, aber ohne endliche obere Grenze, erreicht der Spieler die Ruine irgendwann mit Wahrscheinlichkeit 1. Entscheidend ist die Asymmetrie zwischen endlichem persönlichem Kapital und unbegrenztem Kapital der Bank, nicht allein ein Hausvorteil.

Besitzt der Spieler dagegen einen echten Vorteil ($p>1/2$, also $q/p<1$), folgt im Grenzfall:

$$\lim_{N\to\infty}P_k=1-(q/p)^k,\qquad \lim_{N\to\infty}R_k=(q/p)^k<1$$

Eine positive Gewinnchance lässt das Ruinrisiko nicht verschwinden, insbesondere wenn das Anfangskapital klein ist.

### 3.2 Die exponentielle Mauer des Hausvorteils

Ein Spieler mit $100$ Dollar möchte $200$ Dollar erreichen. Bei *Bold Play* setzt er alles auf einen einzigen Dreh: Die Gewinnchance entspricht $p$, also $18/37\approx48,65\%$ beim europäischen und $18/38\approx47,37\%$ beim amerikanischen Roulette.

Bei Einsätzen von je einem Dollar und $k=100,N=200$ vereinfacht sich die Erfolgswahrscheinlichkeit zu:

$$P_{100}=\frac{1-(q/p)^{100}}{1-(q/p)^{200}}=\frac{1}{1+(q/p)^{100}}$$

Beim europäischen Roulette ist $q/p=19/18$ und $(19/18)^{100}\approx222,900$:

$$P_{100}=\frac{1}{1+222,900}\approx0,004466\quad(0,447\%\text{ Erfolg; }99,553\%\text{ Ruin})$$

Mit Einsätzen von $0,50$ Dollar ($k=200,N=400$) liegt das Ruinrisiko bei etwa $99,998\%$. Beim amerikanischen Roulette ist $q/p=10/9$ und $(10/9)^{100}\approx37.648,62$; die Gewinnchance beträgt nur etwa $0,00266\%$, die Ruinwahrscheinlichkeit etwa $99,9973\%$.

| Spiel und Strategie | Gewinnchance $p$ | Verhältnis $q/p$ | Start $k$ / Ziel $N$ | Zielchance $P_k$ | Ruin $R_k$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Faire Münze</strong> (1-Dollar-Einsatz) | $0,5000$ | $1,0000$ | $100/200$ | $50,000\%$ | $50,000\%$ |
| <strong>Europäisches Roulette, alles setzen</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $1/2$ | $48,649\%$ | $51,351\%$ |
| <strong>Europäisches Roulette, 5-Dollar-Einsatz</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $20/40$ | $25,325\%$ | $74,675\%$ |
| <strong>Europäisches Roulette, 1-Dollar-Einsatz</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $100/200$ | $0,447\%$ | $99,553\%$ |
| <strong>Europäisches Roulette, 0,50-Dollar-Einsatz</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $200/400$ | $0,00201\%$ | $99,998\%$ |
| <strong>Amerikanisches Roulette, 1-Dollar-Einsatz</strong> | $18/38\approx0,4737$ | $10/9\approx1,1111$ | $100/200$ | $0,00266\%$ | $99,9973\%$ |

### 3.3 Wann ist Bold Play optimal?

Die Ruinwahrscheinlichkeitsformel begründet den Vergleich; das Gesetz der großen Zahlen allein beweist keine optimale Strategie. Bei unabhängigen Einsätzen mit geradem Auszahlungsverhältnis und $p<1/2$ konzentriert sich die beobachtete Gewinnquote bei vielen Runden um $p$, ihre Schwankungen verschwinden jedoch nicht.

Dubins und Savage zeigten die Optimalität von *Bold Play* im klassischen Modell des unterfairen Rot-Schwarz-Spiels: unabhängige Runden, gleiche Auszahlung, unbegrenzter Zeithorizont und keine Einsatzbegrenzung durch die Bank. Dabei wird in jeder Runde $\min(X_t,N-X_t)$ gesetzt. Bei endlichem Horizont oder Tischlimit gilt der Satz nicht automatisch. Er vergleicht Zielwahrscheinlichkeiten im idealisierten Modell und beschreibt nicht die Praxis realer Casinos.

## 4. Die moderne Martingaltheorie von Paul Lévy und Joseph Doob

### 4.1 Vom Wettsystem zum stochastischen Prozess

Was gilt für dynamische Einsätze $H_t$, die von vergangenen Ergebnissen abhängen, etwa Fibonacci- oder Labouchère-Systeme? Die moderne Martingaltheorie bietet einen allgemeinen Rahmen. Unter passenden Integrabilitätsbedingungen erhöht eine beschränkte vorhersagbare Strategie den erwarteten Gewinn zu einem festen Zeitpunkt in einem fairen Spiel nicht; bei einem für den Spieler ungünstigen Spiel erhöhen nichtnegative Einsätze ihn ebenfalls nicht.

Die Begriffsgeschichte ist differenzierter als die verbreitete Anekdote: Jean Ville verwendete „Martingal“ 1939 für Wettkapitalprozesse. Doob bezeichnete eine verwandte Bedingung 1940 als „property E“ und übernahm später Villes Ausdruck, als er die Theorie systematisch entwickelte. Daher ist es ungenau zu behaupten, Ville und Doob hätten den Begriff erfunden, um die Unwirksamkeit von Verdopplungssystemen zu verkünden. Hier bezeichnet „Martingal-Wettsystem“ die historische Einsatzstrategie und „Martingal“ den stochastischen Prozess.

### 4.2 Filtration und Martingalbegriffe

Sei $(\Omega,\mathcal{F},\mathbb{P})$ ein Wahrscheinlichkeitsraum mit diskreter Filtration:

$$\mathcal{F}_0\subseteq\mathcal{F}_1\subseteq\mathcal{F}_2\subseteq\cdots\subseteq\mathcal{F}$$

$\mathcal{F}_t$ umfasst die bis zum Zeitpunkt $t$ beobachtbare Information. Ein Prozess $M_t$ heißt adaptiert, wenn $M_t$ bezüglich $\mathcal{F}_t$ messbar ist. Für einen adaptierten, integrierbaren Prozess gilt:

- <strong>Martingal</strong>: $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t$;
- <strong>Submartingal</strong>: $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]\ge M_t$;
- <strong>Supermartingal</strong>: $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]\le M_t$.

Die Turmeigenschaft liefert $\mathbb{E}[M_t\mid\mathcal{F}_s]=M_s$ für $s<t$ und damit:

$$\mathbb{E}[M_t]=\mathbb{E}[M_0]\qquad(\forall t\ge0)$$

### 4.3 Vorhersagbare Einsätze und Martingaltransformation

Der Einsatz $H_k$ muss vor Runde $k$ feststehen, also bezüglich $\mathcal{F}_{k-1}$ messbar sein. Eine solche Folge heißt vorhersagbar. Das Vermögen lautet:

$$W_n=W_0+(H\cdot M)_n=W_0+\sum_{k=1}^{n}H_k(M_k-M_{k-1})$$

Ist $H_k$ beschränkt und vorhersagbar, bleibt die transformierte Folge bei einem Martingal ein Martingal und $\mathbb{E}[W_n]=W_0$. Bei einem Supermartingal bleibt sie unter denselben Integrabilitätsannahmen für $H_k\ge0$ ein Supermartingal, also $\mathbb{E}[W_n]\le W_0$. Das gilt zu festen Zeitpunkten; unbeschränkte Einsätze und beliebige Stoppzeiten erfordern zusätzliche Voraussetzungen.

## 5. Doobs Optional-Stopping-Theorem

Beim idealisierten Verdoppeln gilt für jeden festen Zeitpunkt $n$: $\mathbb{E}[W_n]=0$. Stoppt man jedoch beim ersten Nettogewinn von einem Dollar, $\tau=\inf\{n\ge1:W_n=1\}$, dann ist $\tau$ fast sicher endlich und $W_\tau=1$. Das ist kein Widerspruch: Für einen zufälligen Stoppzeitpunkt sind zusätzliche Bedingungen nötig.

### 5.1 Stoppzeit und hinreichende Bedingungen

$\tau$ ist eine Stoppzeit, wenn $\{\tau\le t\}\in\mathcal{F}_t$ für jedes $t$ gilt; ob bis $t$ gestoppt wurde, lässt sich allein anhand der bis dahin verfügbaren Informationen entscheiden.

Sei $M_t$ ein Martingal und $\tau$ fast sicher endlich. Für jedes feste $t$ ist $t\wedge\tau$ beschränkt und $\mathbb{E}[M_{t\wedge\tau}]=\mathbb{E}[M_0]$. Gleichgradige Integrierbarkeit (UI) der gestoppten Folge und fast sichere Konvergenz zu $M_\tau$ ergeben $L^1$-Konvergenz und damit $\mathbb{E}[M_\tau]=\mathbb{E}[M_0]$. Gleiche Erwartungswerte allein beweisen keine UI. Übliche hinreichende Bedingungen sind:

1. $\tau\le C$ fast sicher für ein endliches $C$;
2. $|M_{t\wedge\tau}|\le K$ fast sicher für ein endliches $K$;
3. $\mathbb{E}[\tau]<\infty$ und für ein endliches $c$ gilt für jedes $t$:

$$\mathbf{1}_{\{\tau>t\}}\,\mathbb{E}[|M_{t+1}-M_t|\mid\mathcal{F}_t]\le c\quad\text{fast sicher}$$

Wird keine dieser hinreichenden Bedingungen nachgewiesen, folgt daraus allein noch nicht, dass die Erwartungen verschieden sind; UI oder ein anderes Kriterium muss geprüft werden.

### 5.2 Warum unbegrenztes Verdoppeln die Kriterien verfehlt

Eine beliebig lange Verlustserie bleibt möglich, also ist $\tau$ nicht beschränkt. Nach $t$ Verlusten beträgt die Schuld $W_t=-(2^t-1)$, womit auch das gestoppte Vermögen nicht beschränkt ist. Zwar gilt $\mathbb{E}[\tau]=2$, aber der aktive nächste Einsatz ist $2^t$ und daher nicht durch eine endliche Konstante begrenzt; Bedingung 3 greift nicht.

Für jeden festen Abschneidezeitpunkt gilt weiterhin:

$$\mathbb{E}[W_{t\wedge\tau}]=1-2^{-t}-1+2^{-t}=0$$

Doch $W_{t\wedge\tau}\to W_\tau=1$ fast sicher. Die Wahrscheinlichkeit $2^{-t}$ trägt weiterhin eine Schuld von ungefähr $2^t$; ihre Erwartungswirkung verschwindet nicht. Deshalb darf man Grenzwert und Erwartung nicht vertauschen, und die gestoppte Familie ist nicht UI. Endliches Kapital oder ein Tischlimit verändert das Modell.

```mermaid
flowchart TD
    Start["Martingal M_t und fast sicher endliche Stoppzeit τ"] --> Check{"Hinreichende Bedingungen prüfen"}
    Check -->|"Stoppzeit beschränkt"| Yes["UI und Erwartungserhaltung folgen"]
    Check -->|"Gestoppter Prozess beschränkt"| Yes
    Check -->|"E[τ] endlich und aktive Zuwächse beschränkt"| Yes
    Check -->|"Keine Bedingung nachgewiesen"| Unknown["Das entscheidet die Erwartungsgleichheit nicht; UI oder andere Kriterien prüfen"]
    Check -->|"Tail-Berechnung des Verdoppelns"| Example["Nicht UI: abgeschnittene Erwartung 0, Enderwartung 1"]
```

## 6. Ruinwahrscheinlichkeit und erwartete Dauer mit Martingalen und Walds Identität

Betrachte den Prozess $X_t$ auf $\{0,1,\ldots,N\}$ mit $X_0=k$ und $\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$.

### 6.1 Ruinwahrscheinlichkeit im fairen Spiel

Für $p=q=1/2$ ist $X_t$ ein Martingal und $0\le X_{t\wedge\tau}\le N$. Optional Stopping ergibt $\mathbb{E}[X_\tau]=k$. Da $X_\tau=N$ mit Wahrscheinlichkeit $P_k$ und sonst null ist:

$$NP_k=k\qquad\Longrightarrow\qquad P_k=\frac{k}{N}$$

### 6.2 Verzerrtes Spiel und exponentielles Martingal

Für $p\ne q$ ist $M_t=(q/p)^{X_t}$ ein Martingal, denn:

$$\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t\left(p\frac qp+q\frac pq\right)=M_t$$

Für endliches $N$ ist das gestoppte Martingal beschränkt. Daraus folgt:

$$P_k(q/p)^N+(1-P_k)=(q/p)^k\qquad\Longrightarrow\qquad P_k=\frac{1-(q/p)^k}{1-(q/p)^N}$$

### 6.3 Erwartete Spieldauer

Im fairen Spiel ist $M_t=X_t^2-t$ ein Martingal. Optional Stopping bei $t\wedge\tau$ sowie beschränkte und monotone Konvergenz ergeben:

$$\mathbb{E}[\tau]=\mathbb{E}[X_\tau^2]-k^2=N^2P_k-k^2=k(N-k)$$

Für $k=100,N=200$ dauert das Spiel durchschnittlich 10.000 Runden. Im Grenzfall $N\to\infty$ tritt Ruin sicher ein, die erwartete Zeit bis dahin ist im fairen Spiel jedoch unendlich; Bedingung 3 gilt daher nicht.

Für $p\ne q$ ist $X_t-(p-q)t$ ein Martingal. Bei endlicher erwarteter Stoppzeit und beschränkten Zuwächsen liefert Walds Identität:

$$\mathbb{E}[X_\tau]-k=(p-q)\mathbb{E}[\tau],\qquad \mathbb{E}[\tau]=\frac{NP_k-k}{p-q}=\frac{k-NP_k}{q-p}$$

Gegen eine unendlich reiche Bank mit $q>p$ konvergiert die erwartete Ruinzeit gegen $k/(q-p)$.

## 7. Zusammenfassung und Ausblick auf die Finanzmathematik

| Strategie und Spielmodell | Einzelschritt | Zielwahrscheinlichkeit | Ruinwahrscheinlichkeit | Erwarteter Nettogewinn | Erwartete Dauer | Optional-Stopping-Bedingungen |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Unbegrenztes Verdoppeln</strong> | $p=q=1/2$, Einsatz $2^{t-1}$ | $1$ | $0$ | $+1$ (scheinbares Paradox) | $2$ Runden | Keine der drei hinreichenden Bedingungen; Tail zeigt fehlende UI |
| <strong>Verdoppeln mit endlichem Kapital</strong> | höchstens $K$ Verluste | $1-q^K$ | $q^K$ | $1-(2q)^K\le0$ | $(1-q^K)/p$ | Bedingungen 1 und 2 erfüllt |
| <strong>Faires Spiel mit fester Einsatzhöhe</strong> | $p=q=1/2$ | $k/N$ | $1-k/N$ | $0$ | $k(N-k)$ | Bedingung 2 bei endlichem $N$; im Grenzfall unendliche Dauer und Bedingung 3 nicht erfüllt |
| <strong>Ungünstiges Spiel mit fester Einsatzhöhe</strong> | $p<q$ | $\frac{1-(q/p)^k}{1-(q/p)^N}$ | $1-P_k$ | $(p-q)\mathbb{E}[\tau]<0$ | $\frac{k-NP_k}{q-p}$ | Bedingungen 2 und 3 bei endlichem $N$; im Grenzfall gilt 2 nicht mehr, 3 bleibt erfüllt |

### 7.1 Fundamentaler Bewertungsansatz und Kelly-Kriterium

Unter Standardannahmen für einen Semimartingalmarkt und geeigneten Handelsbeschränkungen verknüpft der erste fundamentale Satz der Assetbewertung die Abwesenheit von „No Free Lunch with Vanishing Risk“ (NFLVR) mit einer zu $\mathbb{P}$ äquivalenten Wahrscheinlichkeit $\mathbb{Q}$, unter der diskontierte Preise lokale Martingale sind. Für echte Martingale sind zusätzliche Integrabilitätsbedingungen nötig. Black-Scholes-Bewertungen verwenden risikoneutrale Erwartungen innerhalb der Modellannahmen; eine hohe Gewinnquote beweist weder Arbitrage noch geringes Risiko.

Hat der Spieler in einem unabhängigen Spiel mit gleicher Auszahlung tatsächlich einen Vorteil ($p>1/2$), empfiehlt das Kelly-Kriterium, den Anteil $f^*=p-q$ des aktuellen Kapitals $X_t$ zu setzen. Im Idealmodell bleibt $X_t=X_0\prod_{i=1}^{t}(1+f^*\xi_i)$ zu jedem endlichen Zeitpunkt positiv. Das garantiert unter realen Gebühren, Limits oder Mindesteinsätzen keine Ruinfreiheit. Die logarithmische Wachstumsrate lautet:

$$g(f)=p\log(1+f)+q\log(1-f)$$

Sie wird bei $f=f^*=p-q$ maximiert. Werden unabhängige Zyklen mit einer festen positiven Wahrscheinlichkeit für einen katastrophalen Verlust unbegrenzt wiederholt, ist Ruin schließlich sicher. Das Kelly-Ergebnis gilt nur unter den idealisierten Modellannahmen.

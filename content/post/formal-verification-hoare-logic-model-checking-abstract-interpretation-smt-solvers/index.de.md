---
title: "Wie lässt sich zeigen, dass ein Programm festgelegte Eigenschaften erfüllt – ohne es auszuführen? Formale Verifikation und Model Checking"
description: "Von Dijkstras berühmtem Aphorismus und dem Satz von Rice über die Floyd-Hoare-Logik, Z3-SMT-Solver, temporale Logik und Model Checking (TLA+) bis zur Katastrophe der Ariane 5, abstrakter Interpretation (Galois-Verbindungen) und interaktiven Theorembeweisern (Coq, Lean 4, CompCert, seL4)."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informatik"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. Grenzen des Testens und Unentscheidbarkeit: Warum 1.000.000 bestandene Tests allein die Korrektheit nicht beweisen

### 1.1 Dijkstras unsterblicher Leitsatz und die Explosion des Eingaberaums

In seinen 1970 veröffentlichten *Notes on Structured Programming* schrieb der Turing-Preisträger <strong>Edsger W. Dijkstra</strong> seinen bekannten Satz über das Testen. [Originalquelle (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (Programmtests können dazu benutzt werden, die Anwesenheit von Fehlern zu zeigen, aber niemals deren Abwesenheit!)

Endliche Tests können eine Eigenschaft für einen endlichen Eingabebereich belegen, wenn alle Fälle geprüft werden. Eine bestandene, nicht vollständige Stichprobe beweist dagegen im Allgemeinen nicht die Korrektheit für alle Eingaben.

Selbst eine elementare Funktion `f(x, y)`, die lediglich zwei vorzeichenbehaftete 64-Bit-Ganzzahlen (`int64_t`) entgegennimmt, besitzt eine astronomische Anzahl möglicher Eingabepaare:

$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3{,}4028 \times 10^{38}$$

Würde ein Supercomputer <strong>eine Milliarde ($10^9$) Tests pro Sekunde</strong> ausführen, dauerte der vollständige Test aller Eingaben rund <strong>$1{,}08 \times 10^{22}$ Jahre</strong> – das 780-Milliarden-Fache des Alters unseres Universums! Kommen dynamischer Heap-Speicher, Netzwerkverzögerungen und nichtdeterministische Thread-Verschränkungen (Interleavings) hinzu, können die Ausführungsräume je nach Modell und Annahmen unbeschränkt oder unendlich sein.

Ein berühmtes reales Beispiel enthüllte <strong>Joshua Bloch</strong> im Jahr 2006: In der Java-Standardbibliothek (`java.util.Arrays.binarySearch`) schlummerte <strong>neun Jahre lang</strong> ein kritischer <strong>Integer-Overflow-Bug in der binären Suche</strong>:

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ FATALER OVERFLOW-BUG: negativ, wenn low + high >= 2^31!
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Sobald die Summe `low + high` bei großen Arrays das Maximum einer vorzeichenbehafteten 32-Bit-Ganzzahl ($2^{31} - 1 = 2.147.483.647$) überschreitet, läuft das Additionsergebnis in Java im Zweierkomplement in eine negative Zahl über; die Addition selbst löst keine Ausnahme aus. Der negative Wert von `mid` kann jedoch beim Zugriff `a[mid]` eine `ArrayIndexOutOfBoundsException` auslösen. [[Blochs Originalbericht von 2006]](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) ([Java Language Specification, §4.2.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2.2))

### 1.2 Das Halteproblem von Turing (1936) und der Satz von Rice (1953)

Warum kann ein allgemeines Analyseprogramm nicht für jedes Programm $P$ und jede Eingabe entscheiden, ob es anhält? Das Halteproblem schließt einen stets terminierenden, korrekten Entscheider für alle Programme und Eingaben aus. Der Satz von Rice verallgemeinert dies auf nichttriviale extensionale Eigenschaften der partiellen Funktionen, die Programme berechnen:

$$\text{Satz (Rice, 1953): Jede nichttriviale extensionale Eigenschaft } \mathcal{S} \text{ partiell berechenbarer Funktionen ist unentscheidbar.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

Der Satz von Rice betrifft nichttriviale extensionale Eigenschaften der partiellen Funktion, die ein Programm berechnet; Laufzeitereignisse wie Division durch null entscheidet er nicht unmittelbar. Für ein bestimmtes Ereignis ist eine eigene Formalisierung und Reduktion erforderlich. Ein allgemeiner Entscheider kann daher nicht alle Haltefragen und derartigen Eigenschaften für beliebige Turing-vollständige Programme entscheiden. Praktische Werkzeuge beschränken unterstützte Programme, Modelle oder Eigenschaften oder lassen Fälle offen.

### 1.3 Was formale Verifikation trotz Unentscheidbarkeit leisten kann

Formale Verifikation hebt die Unentscheidbarkeit nicht auf. Sie kann eine genau formulierte Eigenschaft innerhalb eines angegebenen Modells und seiner Annahmen beweisen. Bei einer sounden Analyse zeigt eine Überapproximation, die keine modellierten Fehlerzustände enthält, nur die Sicherheit bezüglich dieser Eigenschaft. Das Programm ist dadurch nicht allgemein fehlerfrei. Manche Verfahren benötigen Invarianten von Menschen; Analysewerkzeuge können auch Warnungen oder `unknown` liefern oder in einen Timeout laufen:

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

Dann kann die Analyse die modellierte Sicherheitseigenschaft unter ihren Annahmen bestätigen.

```mermaid
flowchart TD
    A["Allgemeine Erreichbarkeits- und Sicherheitsfragen für beliebige Programme (teils durch Reduktion vom Halteproblem unentscheidbar)"] --> B["Vier Säulen der Formalen Verifikation"]
    B --> C["Säule 1: Deduktive Verifikation (Floyd-Hoare-Logik & SMT)"]
    B --> D["Säule 2: Model Checking (Temporale Logik & TLA+)"]
    B --> E["Säule 3: Abstrakte Interpretation (Galois-Verbindung & Astrée)"]
    B --> F["Säule 4: Interaktive Theorembeweiser (Coq / Lean 4 / Isabelle)"]
    C --> C1["Schleifeninvariante I vorgeben; Z3 versucht, VCs in unterstützten Theorien automatisch zu beweisen"]
    D --> D1["Endliches Kripke-Modell M; symbolische Zustandssuche via BDDs/SAT/IC3"]
    E --> E1["Automatische Überapproximation R_exact ⊆ γ(a#) beweist γ(a#) ∩ Bad = ∅"]
    F --> F1["Curry-Howard-Isomorphismus: Vertrauenswürdige Kernel oder Inferenzregeln prüfen formale Beweise, je nach System"]
```

---

## 2. Säule 1: Deduktive Verifikation — Floyd-Hoare-Logik, Schwächste Vorbedingungen und SMT-Solver

### 2.1 Das Hoare-Tripel, Schleifeninvarianten und Ranking-Funktionen

1969 begründete <strong>C. A. R. Hoare</strong> aufbauend auf Robert W. Floyd die <strong>Floyd-Hoare-Logik</strong>. Ihr Grundbaustein ist das <strong>Hoare-Tripel</strong>:

$$\{P\}\; C \;\{Q\}$$

- <strong>Partielle Korrektheit</strong>: Gilt Vorbedingung $P$ vor der Ausführung von Befehl $C$ und <strong>terminiert</strong> $C$, so gilt danach Nachbedingung $Q$.
- <strong>Totale Korrektheit</strong>: Unter Vorbedingung $P$ <strong>terminiert $C$ garantiert</strong>, und im Endzustand gilt $Q$.

Die zentralen Schlussregeln lauten:
1. <strong>Zuweisungsaxiom (Assignment)</strong>: $\{\,Q[E/x]\,\}\; x := E \;\{\,Q\,\}$ (mit einer Substitution, die Variablenfang vermeidet; gebundene Variablen werden bei Bedarf umbenannt).
2. <strong>While-Schleifenregel mit Schleifeninvariante $I$ und Ranking-Funktion $V \in \mathbb{N}$</strong>:
   $$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

Mit Dijkstras <strong>Kalkül der schwächsten Vorbedingungen (Weakest Precondition, $\text{wp}(C, Q)$, 1975)</strong> wird die Programmverifikation vollständig auf die Gültigkeit mathematischer <strong>Verifikationsbedingungen (Verification Conditions, VCs)</strong> $P \implies \text{wp}(C, Q)$ zurückgeführt.

<strong>Die wp-Regeln im Überblick.</strong> [Originaltext EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) Die Berechnung arbeitet rückwärts vom gewünschten Nachzustand $Q$:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

Für Schleifen braucht man ein Invariant und Nachweise für Initialisierung, Erhaltung und die Bedingung beim Austritt; das zeigt nur partielle Korrektheit. Für totale Korrektheit muss zusätzlich ein Maß in einer wohlfundierten Ordnung bei jeder Iteration abnehmen. Im folgenden Dafny-Beispiel übernimmt `decreases high - low` diese Aufgabe. Daraus entstehen Beweispflichten, aber keine vollautomatische Verifikation beliebiger Programme.
### Berechnung der schwächsten Vorbedingung

Die Berechnung der schwächsten Vorbedingung (wp) bildet eine Nachbedingung $Q$ auf das schwächste Prädikat über Anfangszuständen ab, das garantiert, dass der Befehl $C$ terminiert und $Q$ erfüllt.

### 2.2 Beispiel: Binärsuche in Dafny spezifizieren und Beweispflichten untersuchen

Hinweis: Dafny `int` bezeichnet unbegrenzte mathematische Ganzzahlen. Das Beispiel beweist daher allein nicht, dass keine Überläufe fester Maschinenzahlen auftreten. Dafür müssen etwa `bv32` oder explizite Wertebereichsbedingungen modelliert werden. Der Beweis gilt nur für die angegebene Spezifikation und ihre Annahmen. Das Beispiel dient der Erläuterung; es wurde hier statisch geprüft, aber nicht mit Dafny ausgeführt.

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int sind mathematische Ganzzahlen; Maschinenüberlauf separat modellieren.
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### SMT-Solver und symbolische Ausführung

Ein SMT-Solver erweitert die boolesche SAT-Suche um unterstützte Hintergrundtheorien, etwa lineare Arithmetik, Gleichheit mit uninterpretierten Funktionen, Bitvektoren fester Breite und Arrays. Bei Architekturen wie DPLL(T)/CDCL(T) arbeitet der SAT-Kern mit Solvern für diese Theorien zusammen. Ist die Negation einer Verifikationsbedingung unerfüllbar (`unsat`), gilt die Bedingung innerhalb der kodierten Theorie und Annahmen; `sat` liefert ein Gegenmodell. Ein Solver kann auch `unknown` melden oder das Zeitlimit erreichen.

Bei der **symbolischen Ausführung** verwendet das Werkzeug symbolische Eingaben. An jedem Verzweigungspunkt ergänzt es die Pfadbedingung um die Bedingung oder deren Negation und fragt den SMT-Solver, ob der Pfad erfüllbar ist. Daraus lassen sich konkrete Testeingaben für untersuchte Pfade gewinnen. Die Zahl der Pfade kann jedoch stark anwachsen; eine vollständige Pfadabdeckung ist daher nicht garantiert. [Z3-Dokumentation](https://z3prover.github.io/papers/programmingz3), [KLEE-Übersicht](https://github.com/klee/klee/blob/master/docs/overview)

## 3. Säule 2: Model Checking und Temporale Logik — Erschöpfende Zustandssuche in verteilten Systemen

### 3.1 Kripke-Strukturen, LTL / CTL, Sicherheit (Safety) und Lebendigkeit (Liveness)

Die zeitliche Modellprüfung ging aus unabhängigen Arbeiten von Clarke und Emerson (1981) sowie Queille und Sifakis (1982) hervor. Clarke, Emerson und Sifakis erhielten 2007 den Turing Award für ihre Beiträge zur Entwicklung des Model Checking. Leslie Lamport entwickelte TLA+ und erhielt den Turing Award 2013 für seine Beiträge zu verteilten und nebenläufigen Systemen. Das System wird üblicherweise als endliches Zustandsmodell oder endliche Abstraktion dargestellt; Eigenschaften werden mit LTL oder CTL formuliert. Ergebnisse gelten für das kodierte Modell und seine Annahmen. ([Clarke and Lerda, 2007](https://www.cs.cmu.edu/~flerda/publications/clarke07model.pdf); [ACM award announcement](https://www.acm.org/binaries/content/assets/press_releases/turing-award-13b.pdf))

1. <strong>Sicherheit (Safety — „Nichts Schlimmes passiert jemals“)</strong>: Gegenseitiger Ausschluss (Mutual Exclusion):
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>Lebendigkeit (Liveness — „Etwas Gutes passiert schließlich garantiert“)</strong>: Freiheit von Aushungerung (Starvation Freedom):
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

Diese Formel beschreibt eine Fortschrittsanforderung, garantiert für sich allein aber keinen Fortschritt der Implementierung. Hängt der Fortschritt von der Planung ab, müssen die Fairnessannahmen für die betreffenden Aktionen angegeben werden; ohne sie kann das Modell einen dauerhaft ausführbaren Prozess unbegrenzt aufschieben.

Diese Liveness-Formel beschreibt eine Fortschrittsanforderung im Modell, garantiert aber nicht selbst, dass eine Implementierung Fortschritt macht. Hängt der Fortschritt von der Planung ab, müssen die relevanten Fairness-Annahmen im Modell festgelegt werden; andernfalls kann ein ausführbarer Prozess unbegrenzt aufgeschoben werden.

### 3.2 Büchi-Automaten, BDDs, IC3 und TLA+ bei [Amazon Web Services (AWS)](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf)

Ein automatenbasierter LTL-Model-Checker wie <a href="https://spinroot.com/spin/Man/ltl.html">SPIN</a> übersetzt die negierte Spezifikation $\neg \varphi$ in einen <strong>Büchi-Automaten</strong> $A_{\neg \varphi}$ und prüft, ob das synchrone Produkt leer ist:

$$\mathcal{L}(M \times A_{\neg \varphi}) = \emptyset$$

Symbolische Modellprüfung kann Zustandsmengen und Übergänge etwa mit BDDs darstellen und Erreichbarkeit berechnen, ohne jeden Zustand einzeln aufzuzählen. Die Größe dieser Darstellung hängt stark von der Modellstruktur und der Variablenreihenfolge ab: BDDs können kompakt sein, aber auch stark anwachsen. Eine allgemeine Zustandsgrenze oder Leistungsgarantie gibt es daher nicht.

Im AWS-Bericht zum TLA+-Modell des DynamoDB-Replikations- und Gruppenmitgliedschaftssystems werden drei gefundene Fehler genannt; einige Gegenbeispiele umfassten 35 Schritte. Das bezieht sich auf das untersuchte Modell und belegt weder, dass jede Produktionsausführung modelliert wurde, noch dass konventionelle Tests die Fehler nicht hätten finden können.

---

### Zustandsraumwachstum: BDDs, BMC, k-Induktion und IC3/PDR

Die Zahl möglicher Zustände kann mit der Zahl der Prozesse und Variablen rasch wachsen. **Binäre Entscheidungsdiagramme (BDDs)** stellen Zustandsmengen als boolesche Funktionen dar. Die Darstellung kann kompakt sein, ihre Größe hängt aber stark von der Modellstruktur und der Variablenreihenfolge ab und kann ebenfalls stark anwachsen.

**Bounded Model Checking (BMC)** entfaltet die Übergangsrelation bis zur Schranke $k$ und fragt SAT, ob innerhalb dieser Schranke ein Pfad einen Fehlerzustand erreicht. `sat` liefert einen Gegenbeispielpfad; `unsat` schließt nur die kodierten Pfade bis $k$ aus. Für einen unbeschränkten Sicherheitsbeweis braucht es eine Vollständigkeitsschranke oder einen zusätzlichen Beweis. **k-Induktion** kombiniert einen Basisfall für die ersten $k$ Schritte mit einem Induktionsschritt über beliebige Folgen von $k$ sicheren Zuständen; gegebenenfalls sind stärkere Invarianten nötig.

**IC3/PDR** ist auf Sicherheitsprüfungen ausgerichtet und lernt schrittweise mit SAT-Abfragen induktive Bedingungen. Das Ergebnis kann ein induktiver Invariant oder ein Gegenbeispielpfad sein. Die Verfahren ergänzen einander, beseitigen die Zustandsexplosion aber nicht allgemein. [BDD-Arbeit](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [BMC-Arbeit](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [SAT-Induktion](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. Säule 3: Abstrakte Interpretation und die Katastrophe der Ariane 5 (Flug 501)

### 4.1 4. Juni 1996: Der Fehlflug von Ariane 5 Flight 501

Laut Untersuchungsbericht gingen die Lenk- und Lageinformationen etwa 37 Sekunden nach Zündung des Haupttriebwerks (rund 30 Sekunden nach dem Abheben) verloren; bei H0+39 Sekunden zerbrach die Trägerrakete unter aerodynamischer Belastung. Die vier Cluster-Satelliten gingen ebenfalls verloren. Zuerst fiel das Bereitschafts-SRI bei H0+36,7 Sekunden aus, etwa 50 Millisekunden später das aktive SRI aus demselben Grund. Dessen Diagnoseinformationen auf dem Datenbus deutete der Bordcomputer als Flugdaten und gab daraufhin große Düsenkorrekturen aus.

Den genauen Ablauf und die technischen Schlussfolgerungen dokumentiert der <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">Originalbericht des Untersuchungsausschusses zur Ariane-501-Mission (PDF, Englisch)</a>. Dem Bericht zufolge lief ein von Ariane 4 übernommenes Ada-Ausrichtungsmodul aufgrund einer früheren Anforderung noch etwa 40 Sekunden nach dem Abheben. Bei der Umwandlung des mit der Horizontalgeschwindigkeit verbundenen Werts BH von einer 64-Bit-Gleitkommazahl in eine vorzeichenbehaftete 16-Bit-Ganzzahl wurde der darstellbare Wertebereich überschritten. Da diese Umwandlung nicht gegen einen Operand Error abgesichert war, löste der Fehler eine Software-Ausnahme aus, durch die das SRI abgeschaltet wurde.


### 4.2 Abstrakte Interpretation (1977) und ein dokumentiertes Astrée-Ergebnis am Airbus A340

Die von <strong>Patrick Cousot</strong> und <strong>Radhia Cousot</strong> 1977 begründete <strong>Abstrakte Interpretation</strong> verbindet den konkreten Zustandsverband $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ über eine <strong>Galois-Verbindung (Galois Connection)</strong> mit einem abstrakten Verband $(\mathcal{A}, \sqsubseteq^\#)$ (wie Intervallen $[a,b]$, Oktagonen $\pm x \pm y \le c$ oder konvexen Polyedern):

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{mit} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

Für die Erreichbarkeit sei $S_0$ die Menge der Anfangszustände und $\operatorname{Post}(S)$ die Menge der Nachfolger von $S$ in einem Schritt. Wir definieren $F(S)=S_0 \cup \operatorname{Post}(S)$; ihr kleinster Fixpunkt ist die Menge aller erreichbaren Zustände. Ist die abstrakte Übertragung sound und enthält $a^{\#}$ die Anfangszustände sowie $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$, dann umfasst $a^{\#}$ alle erreichbaren Zustände. Widening kann helfen, einen solchen sounden Post-Fixpunkt in endlich vielen Schritten zu berechnen. Das Ergebnis muss nicht der kleinste abstrakte Fixpunkt sein; seine Präzision hängt vom Bereich und den Analyse-Einstellungen ab.

Sei $\mathcal{B}$ die Menge der im Modell festgelegten fehlerhaften Zustände. Gilt $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, zeigt die Analyse, dass diese Zustände unter der Modellsemantik und den getroffenen Annahmen unerreichbar sind. Fehler außerhalb dieses Modells werden dadurch nicht ausgeschlossen.

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["Konkreter Bereich C = P(Σ)"]
        S["Konkrete Zustandsmenge S"] -->|"Ein-Schritt-Übergang Post"| FS["Nachfolger Post(S)"]
        LFP_C["Erreichbare Zustände R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["Abstrakter Bereich A (Intervalle / Oktagone / konvexe Polyeder)"]
        A_elem["Abstrakter Zustand a#"] -->|"Abstrakter Ein-Schritt-Übergang Post#"| FA["Abstrakter Folgezustand Post#(a#)"]
        LFP_A["Sounder abstrakter Post-Fixpunkt a# mit S₀ ⊆ γ(a#) (ggf. mit Widening ∇ berechnet)"]
    end
    S -->|"Abstraktion α(S)"| A_elem
    FA -->|"Konkretisierung γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"Sounde Überapproximation: R_exact ⊆ γ(a#)"| LFP_C
```

Der statische Analysator <strong>Astrée</strong> soll das Ausbleiben bestimmter Laufzeitfehler in unterstützten C-Programmen nachweisen. Laut Projektbericht analysierte Astrée im November 2003 automatisch das primäre Fly-by-Wire-Flugsteuerungsprogramm des Airbus A340 mit 132.000 Zeilen C und wies das Ausbleiben von Laufzeitfehlern nach. Die Analyse dauerte auf einem 2,8-GHz-32-Bit-PC mit 300 MB Speicher 1 Stunde und 20 Minuten. Dies war der erste dokumentierte Null-Fehlalarm-Nachweis für sicherheitskritische reaktive Software. Die Aussage gilt für die untersuchten Laufzeitfehler, das analysierte Programm und die Modellannahmen; sie bedeutet nicht, dass die Software keinerlei Fehler enthält. Ab 2004 wurde Astrée auch auf elektrische Flugsteuerungscodes der A380-Reihe ausgeweitet. [Astrée-Projektübersicht](https://www.astree.ens.fr/)

---

### 4.3 Numerische abstrakte Domänen: Intervalle, Oktagone und konvexe Polyeder

Numerische Domänen unterscheiden sich darin, welche Beziehungen zwischen Variablen sie erhalten. Die **Intervalldomäne** verfolgt die Unter- und Obergrenze jeder Variablen einzeln. Sie ist einfach, verliert aber Beziehungen wie $x=y$. Die **Oktagondomäne** speichert Bedingungen der Form $\pm x_i \pm x_j \le c$. Nach `y := x` kann sie daher $x=y$ bewahren und aus `z := x - y` $z=0$ ableiten. **Konvexe Polyeder** können allgemeine lineare Ungleichungen darstellen und damit reichere Beziehungen ausdrücken.

| Domäne | Form der Bedingungen | Zentrale Abwägung |
| :--- | :--- | :--- |
| Intervalle | $l_i \le x_i \le u_i$ | Geringer Aufwand; Beziehungen zwischen Variablen gehen verloren |
| Oktagone | $\pm x_i \pm x_j \le c$ | Erhalten Beziehungen zwischen Variablenpaaren; der standardisierte DBM-Abschluss kostet bei rationalen/reellen Nebenbedingungen $O(n^3)$; hochpräzise Ganzzahlbehandlung kann im schlechtesten Fall $O(n^4)$ erreichen |
| Konvexe Polyeder | Allgemeine lineare Ungleichungen | Ausdrucksstark; Aufwand kann im schlechtesten Fall abhängig von Dimension, Darstellung und Operation exponentiell wachsen |

Statische Analysen nähern erreichbare Zustände üblicherweise durch eine sichere Oberapproximation an und können deshalb Fehlalarme erzeugen. Eine Aussage gilt nur für die untersuchte Eigenschaft, das Modell und die getroffenen Annahmen. [Arbeit zur Oktagondomäne](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [zur Effizienz konvexer Polyeder](https://doi.org/10.1016/j.entcs.2018.03.004)

Bei Schleifenanalysen werden abstrakte Zustände iteriert, um einen Fixpunkt anzunähern. Der <strong>Widening-Operator (∇)</strong> beschleunigt die Konvergenz durch Extrapolation wachsender Folgen und führt nach endlich vielen Schritten zu einem sicheren Postfixpunkt. Narrowing kann die Präzision erhöhen; das Ergebnis hängt jedoch von den Operatoren und der Iterationsreihenfolge ab und ist im Allgemeinen nicht der kleinste abstrakte Fixpunkt. [Originalarbeit von Cousot und Cousot (1977)](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

Auch die Kosten unterscheiden sich: Die übliche DBM-Abschlussoperation für Oktagone benötigt bei rationalen/reellen Nebenbedingungen Zeit $O(n^3)$; eine hochpräzise Ganzzahlbehandlung kann im schlechtesten Fall $O(n^4)$ erreichen; Operationen auf konvexen Polyedern haben im schlechtesten Fall eine exponentielle Komplexität bezüglich der Dimension. Die tatsächlichen Kosten hängen von Darstellung und Operation ab.

## 5. Säule 4: Interaktive Theorembeweiser (Coq / Lean 4 / Isabelle) und Gesamtvergleich

Das Curry-Howard-Prinzip gilt unmittelbar für abhängige Typsysteme wie Coq/Rocq und Lean 4: Aussagen entsprechen Typen, Beweise Termen. Isabelle/HOL folgt dagegen einer LCF-artigen Inferenzarchitektur. Die folgenden CompCert- und seL4-Beispiele zeigen Eigenschaften, die innerhalb formalisierter Spezifikationen nachgewiesen wurden.

Coq/Rocq verwendet als Kernsprache den <strong>Calculus of Inductive Constructions (CIC)</strong>; der Lean-4-Kernel prüft eine Variante des <strong>Calculus of Constructions</strong> mit induktiven Typen. Beide beruhen auf abhängiger Typentheorie (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">Rocq-Referenz</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean-Kernel-Referenz</a>).
1. <strong>CompCert (Xavier Leroy, INRIA)</strong>: Ein in Coq verifizierter C-Compiler. Beim Csmith-Test (PLDI 2011) wurde im verifizierten Middle-End von CompCert kein Wrong-Code-Fehler gefunden; in GCC und LLVM wurden Fehler entdeckt. Das ist ein Testergebnis für den geprüften Compilerteil und kein allgemeiner Beweis für Fehlerfreiheit. Die Studie meldete den Entwicklern innerhalb von drei Jahren mehr als 325 zuvor unbekannte Compilerfehler. [Csmith-Studie (PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong>: Der ursprüngliche Beweis zeigte, dass die verifizierte C-Implementierung der abstrakten Spezifikation entspricht. Er umfasste damals etwa 7.500 Zeilen C und setzte die Korrektheit von Compiler, Assembler, Bootcode und Hardware voraus. Spätere Binär- und Sicherheitsbeweise gelten für bestimmte Konfigurationen und Plattformen, nicht pauschal für jeden seL4-Build. [CompCert-Dokumentation](https://compcert.org/doc/), [seL4-Arbeit von 2009](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [Verifikationsumfang](https://sel4.org/Verification/proofs.html), [Verifikationsstatistik](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| Verifikations-Paradigma | Mathematisches Fundament | Werkzeuge & Sprachen | Automatisierung | Industrielle Referenzprojekte | Kernstärke & Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Deduktive Verifikation</strong> | Floyd-Hoare-Logik, $\text{wp}$-Kalkül, SMT-Solver | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | Halbautomatisch (Invarianten + SMT) | Kryptobibliotheken, Flugsicherung, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (mit Dafny verifiziert)</a> und <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (Dafny-Modell bewiesen; Rust-Implementierung differentiell getestet) | Kann spezifizierte funktionale Eigenschaften relativ zu einer formalen Spezifikation nachweisen; das Ergebnis hängt von Spezifikation und Annahmen ab und erfordert oft Schleifeninvarianten. |
| <strong>2. Model Checking</strong> | Kripke-Strukturen, LTL/CTL, Büchi-Automaten, BDDs | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | Die Exploration erfolgt automatisch, sobald ein endliches Modell und die zu prüfende Eigenschaft angegeben sind (<a href="https://spinroot.com/spin/Man/Manual.html">SPIN-Handbuch</a>) | <strong>AWS S3 & DynamoDB</strong>, Paxos/Raft, CPU-Design | Kann konkrete Gegenbeispielspuren im analysierten Modell erzeugen; ihre Gültigkeit für eine Implementierung hängt von der Modellentsprechung ab, und die Zustandsexplosion bleibt eine Grenze. |
| <strong>3. Abstrakte Interpretation</strong> | Vollständige Verbände, Galois-Verbindungen, Fixpunktapproximation | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | Für unterstützte Eigenschaften automatisiert; Annahmen und Alarme prüfen | Astrée-Analyse der Flugsteuerung des Airbus A340; später auch Analysen für A380 | Analysiert große Programme auf ausgewählte Sicherheitseigenschaften; Approximationen können Fehlalarme erzeugen. |
| <strong>4. Interaktive Theorembeweise</strong> | Coq/Rocq und Lean 4: Curry-Howard / abhängige Typentheorie<br>Isabelle/HOL: höhere Logik (HOL) / LCF-artige Inferenz | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq und Lean prüfen Beweisterme mit kleinen Kerneln; Isabelle/HOL nutzt vertrauenswürdige LCF-Inferenzregeln | CompCert, verifizierte seL4-Eigenschaften und die <a href="https://project-everest.github.io/record/">TLS-1.3-Datensatzschicht (Project Everest)</a> | Garantie für eine spezifizierte Eigenschaft unter Annahmen; hoher Beweisaufwand. |

LLMs können Code, Invarianten und Beweisschritte vorschlagen, ihre Ergebnisse können jedoch falsch sein. Verifikationswerkzeuge prüfen nur die formalisierte Eigenschaft unter den angegebenen Annahmen; KI-Unterstützung ersetzt daher nicht die Prüfung von Spezifikation, Annahmen und Vertrauensbasis.

Die anfängliche Funktionskorrektheitsverifikation von seL4 erforderte rund 20 Personenjahre Beweisaufwand; für Entwurf, Dokumentation, Implementierung und Verifikation insgesamt berichtet das Projekt rund 25 Personenjahre. Diese Zahlen beschreiben dieses Projekt und sind keine allgemeine Aufwandsschätzung. [seL4-Verifikationsstatistik](https://trustworthy.systems/projects/OLD/l4.verified/numbers) [2009 seL4 proof paper](https://trustworthy.systems/publications/nicta_full_text/3783.pdf)

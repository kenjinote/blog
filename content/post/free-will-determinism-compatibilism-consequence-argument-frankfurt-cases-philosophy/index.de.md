---
title: "Wenn alles durch Naturgesetze bestimmt ist, haben Menschen dann einen 'freien Willen'? Determinismus, Kompatibilismus und moralische Verantwortung"
description: "Eine tiefgehende philosophische und formale Analyse des freien Willens und der moralischen Verantwortung: Der Laplacesche Dämon und kausaler Determinismus, Peter van Inwagens Konsequenzargument, Quantenindeterminismus und das Zufallsargument, Galen Strawsons Basisargument, David Hume und Harry Frankfurts Gegenbeispiele sowie hierarchische Volitionen, P.F. Strawsons reaktive Einstellungen und Benjamin Libets Bereitschaftspotential."
slug: "free-will-determinism-compatibilism-consequence-argument-frankfurt-cases-philosophy"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Philosophie"
tags:
  - "Free Will"
  - "Metaphysics"
  - "Ethics"
  - "Philosophy of Action"
  - "Philosophy"
math: true
draft: false
---

## 1. Einleitung: Das klassische Trilemma von Determinismus, Willensfreiheit und moralischer Verantwortung

Wenn Sie jetzt auf dieser Seite weiterscrollen oder nach Ihrer Kaffeetasse greifen, erleben Sie möglicherweise das <strong>Urheberschaftsgefühl (Sense of Agency)</strong>: den Eindruck, dass Ihre Handlung von Ihnen abhängt und Alternativen offenstehen. Dieses Erleben spielt in Debatten über Lob, Tadel und moralische Verantwortung eine Rolle und wird in manchen philosophischen Rechtfertigungen von Strafe herangezogen. Die Behauptung, jede Verurteilung setze eine metaphysische Möglichkeit voraus, anders zu handeln, ist jedoch eine philosophische Position und keine allgemeine Beschreibung jeder Rechtsordnung.

Betrachten wir den Menschen jedoch durch das Prisma der Naturwissenschaften, prallt dieses Selbstbild frontal auf die kausale Architektur des physikalischen Universums. Die Kontraktion Ihrer Muskelfasern wird durch Aktionspotentiale motorischer Neuronen ausgelöst, diese wiederum durch die Ausschüttung von Neurotransmittern an Synapsen im präfrontalen Kortex und in den Basalganglien – Prozesse, die streng den Differentialgleichungen der Elektrodynamik, Thermodynamik und Quantenmechanik gehorchen. Schon 1674 verglich <strong>Für das durchschnittliche menschliche Gehirn wird die Atomzahl auf etwa $10^{26}$ geschätzt ([Schätzung der Atomzahl eines durchschnittlichen menschlichen Gehirns](https://pmc.ncbi.nlm.nih.gov/articles/PMC8017709/)). Baruch de Spinoza</strong> (Brief 58) das menschliche Freiheitsgefühl mit einem <strong>fliegenden Stein</strong>, der nach einem äußeren Wurf plötzlich Bewusstsein erlangt: Da der Stein sich seiner eigenen Bewegung bewusst ist, aber die äußeren Ursachen seines Wurfs nicht kennt, hält er sich für vollkommen frei. (Primärtext: [Spinozas Brief 58 (englische Übersetzung)](https://www.earlymoderntexts.com/assets/pdfs/spinoza1661part3.pdf).)

### Der Laplacesche Dämon und die modale Formalisierung des Determinismus

1814 formulierte der französische Mathematiker und Astronom <strong>Pierre-Simon Laplace</strong> in seinem *Essai philosophique sur les probabilités* das klassische Gedankenexperiment des <strong>Laplaceschen Dämons</strong>: Eine Intelligenz, die zu einem gegebenen Zeitpunkt alle Kräfte der Natur und die Positionen aller Teilchen kennte, könnte mit einer einzigen Formel sowohl die Bewegungen der größten Himmelskörper als auch die des kleinsten Atoms berechnen; Zukunft und Vergangenheit lägen gleichermaßen offen vor ihren Augen.

In der modernen analytischen Metaphysik wird der <strong>kausale Determinismus</strong> mithilfe der Modallogik exakt definiert. Sei $P_0$ eine wahre Proposition, die den gesamten mikrophysikalischen Zustand des Universums zu einem Zeitpunkt $t_0$ in der fernen Vergangenheit (etwa vor einer Milliarde Jahren) vollständig beschreibt, sei $L$ die Konjunktion aller wahren fundamentalen Naturgesetze und sei $P$ eine wahre Proposition über eine menschliche Handlung zu einem späteren Zeitpunkt $t$ (z. B. *„Sie heben zum Zeitpunkt $t$ Ihre rechte Hand“*). Der Determinismus besagt dann:

$$\Box \bigl( (P_0 \land L) \to P \bigr)$$

wobei $\Box$ für metaphysische Notwendigkeit (*„in allen möglichen Welten wahr“*) steht. In jeder möglichen Welt, die dieselbe Vergangenheit $P_0$ und dieselben Naturgesetze $L$ teilt wie unsere Welt, tritt unausweichlich dieselbe Handlung $P$ ein. Zur üblichen Definition und ihrer Implikationsformulierung siehe den Eintrag der Stanford Encyclopedia of Philosophy zum [Kausaldeterminismus](https://plato.stanford.edu/entries/determinism-causal/).

### Hauptpositionen in der Debatte über Willensfreiheit

Diese Formulierung führt zum klassischen Trilemma des freien Willens: Die folgenden drei Thesen wirken jeweils plausibel, können aber nicht alle zugleich wahr sein.
1. <strong>These des kausalen Determinismus</strong>: Alle Ereignisse, einschließlich menschlicher Entscheidungen und Körperbewegungen, werden kausal durch den vergangenen Zustand $P_0$ und die Naturgesetze $L$ bestimmt.
2. <strong>Inkompatibilistische These</strong>: Wenn alle Ereignisse durch Vergangenheit und Naturgesetze festgelegt sind, können Menschen weder anders handeln noch letztlich Urheber ihrer Handlungen sein; daher besitzen sie keinen freien Willen.
3. <strong>These der moralischen Verantwortung</strong>: Menschen haben für zumindest einige Handlungen einen freien Willen und sind deshalb moralisch verantwortlich, also lobens- oder tadelnswert und gegebenenfalls strafwürdig.
Je nachdem, welche dieser Thesen man bejaht oder verwirft, unterscheidet die Debatte zwischen den beiden Lagern Inkompatibilismus und Kompatibilismus sowie mehreren wichtigen Positionen.

```mermaid
flowchart TD
    Q1["Frage 1: Sind kausaler Determinismus und freier Wille vereinbar?"]
    Q1 -->|"Nein (Inkompatibilismus)"| Q2["Frage 2: Existiert der freie Wille (ist der Determinismus falsch)?"]
    Q1 -->|"Ja (Kompatibilismus)"| COMP["Weicher Determinismus / Kompatibilismus<br/>Hobbes, Hume, Frankfurt, Strawson, Fischer, Dennett"]

    Q2 -->|"Ja, freier Wille existiert & Determinismus ist falsch"| LIB["Libertarismus (Libertarianism)<br/>Chisholm, Kane, O'Connor"]
    Q2 -->|"Nein, freier Wille & letzte Verantwortung sind unmöglich"| HARD["Harter Inkompatibilismus (bei wahrem Determinismus: harter Determinismus)<br/>Pereboom, Galen Strawson"]

    LIB --> LIB1["Ereigniskausaler Libertarismus<br/>(Robert Kane: Self-Forming Actions / SFAs)"]
    LIB --> LIB2["Akteurskausaler Libertarismus<br/>(Chisholm & O'Connor: Substanzkausalität durch das Selbst)"]

    COMP --> COMP1["Klassischer Kompatibilismus (Freiheit von äußerem Zwang)<br/>Hobbes, Locke, Hume"]
    COMP --> COMP2["Aktualsequenz- & Mesh-Kompatibilismus<br/>Frankfurt (Volitionen 2. Stufe) & Fischer (Gründe-Responsivität)"]
    COMP --> COMP3["Interpersonaler Kompatibilismus reaktiver Einstellungen<br/>P.F. Strawson (Dankbarkeit, Groll, moralische Gemeinschaft)"]
```

| Philosophische Position | Mit Determinismus vereinbar? | Existiert freier Wille? | Existiert letzte moralische Verantwortung? | Kernbedingung für Freiheit / Autonomie | Hauptvertreter |
| :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>Inkompatibilistischer Skeptizismus</strong><br/>(Hard Incompatibilism) | Nein | Nein | Nein (Vergeltungsstrafe ist ungerechtfertigt) | Indeterminismus allein reicht demnach nicht für die nötige Kontrolle; Selbstursprünglichkeit ist ein Argumentationsstrang, nicht die Definition der Position. | Baruch de Derk Pereboom, Galen Strawson |
| <strong>Libertarismus</strong><br/>(Libertarianism) | Nein | Ja | Ja | Indeterministisches Andershandelnkönnen & letzte Urheberschaft | Roderick Chisholm, Robert Kane, Timothy O'Connor |
| <strong>Klassischer Kompatibilismus</strong><br/>(Classical Compatibilism) | Ja | Ja | Ja | Abwesenheit äußeren physischen Zwangs; Handeln gemäß eigenen Wünschen | Thomas Hobbes, John Locke, David Hume |
| <strong>Zeitgenössischer Kompatibilismus</strong> | Ja | Ja | Ja (basiert auf der *aktualen Kausalsequenz*) | Einklang von Wünschen 1. Stufe und Volitionen 2. Stufe (Frankfurt); Gründe-Responsivität (Fischer) | Harry Frankfurt, P.F. Strawson, John Martin Fischer, Daniel Dennett |

Spinoza gilt als historischer Skeptiker des freien Willens und starker Necessitarist; seine Position ist jedoch eine wichtige Abweichung von der modernen Debatte. Deshalb wird er hier nicht als unmittelbarer Vertreter des zeitgenössischen harten Inkompatibilismus aufgeführt ([Stanford Encyclopedia of Philosophy, „Free Will“](https://plato.stanford.edu/entries/freewill/)).

Begrifflicher Hinweis: Fischers <strong>Semikompatibilismus</strong> ist die engere These, dass moralische Verantwortung mit Determinismus vereinbar sein kann. Sie setzt nicht voraus, dass auch die Fähigkeit, anders zu handeln – oder Willensfreiheit in diesem Sinn – mit Determinismus vereinbar ist. Daher entscheidet sie für sich genommen nicht die Tabellenfrage „Existiert freier Wille?“. Siehe den Eintrag der Stanford Encyclopedia of Philosophy zum <a href="https://plato.stanford.edu/entries/compatibilism/">Kompatibilismus</a>.

Harter Determinismus und harter Inkompatibilismus sind zu unterscheiden: Der harte Determinist bejaht den tatsächlichen Determinismus und hält ihn für unvereinbar mit Willensfreiheit. Der harte Inkompatibilist verneint die einschlägige Willensfreiheit bzw. letzte Verantwortung sowohl unter Determinismus als auch unter Indeterminismus. Die Positionen hängen zusammen und überschneiden sich, sind aber keine Synonyme. (Siehe die Einträge der [Stanford Encyclopedia zu Inkompatibilismus](https://plato.stanford.edu/entries/incompatibilism-arguments/) und [Kompatibilismus](https://plato.stanford.edu/entries/compatibilism/).)


---

## 2. Peter van Inwagens Meisterargument für den Inkompatibilismus: Das Konsequenzargument

In seinem Werk *An Essay on Free Will* (1983) formulierte <strong>Peter van Inwagen</strong> das <strong>Konsequenzargument (The Consequence Argument)</strong>, das den Inkompatibilismus ins Zentrum der analytischen Metaphysik zurückführte:

> *„Wenn der Determinismus wahr ist, dann sind unsere Handlungen die Konsequenzen der Naturgesetze und der Ereignisse in der fernen Vergangenheit. Aber es liegt nicht bei uns (not up to us), was vor unserer Geburt geschah, und es liegt ebenso wenig bei uns, wie die Naturgesetze lauten. Folglich liegen auch die Konsequenzen dieser Dinge (einschließlich unserer gegenwärtigen Handlungen) nicht bei uns.“*

### Der Modaloperator $\mathcal{N}$ und die Schlussregeln $\alpha$ und $\beta$

Van Inwagen führt den Operator $\mathcal{N} p$ ein:

$$\mathcal{N} p \iff \text{„Proposition } p \text{ ist wahr, und kein Mensch hat oder hatte jemals eine Wahl darüber, ob } p \text{ der Fall ist.“}$$

Für $\mathcal{N}$ gelten zwei fundamentale Schlussregeln:
1. <strong>Regel $\alpha$ (Von logischer Notwendigkeit zur Machtlosigkeit)</strong>: $\Box p \vdash \mathcal{N} p$. Niemand hat eine Wahl über logisch oder metaphysisch notwendige Wahrheiten.
2. <strong>Regel $\beta$ (Transfer der Machtlosigkeit / Transfer of Powerlessness)</strong>: $\mathcal{N} p,\; \mathcal{N}(p \to q) \vdash \mathcal{N} q$. Wenn niemand eine Wahl über $p$ hat und niemand eine Wahl darüber hat, dass $q$ aus $p$ folgt, dann hat auch niemand eine Wahl über $q$.

### Die 7-stufige formale Ableitung

$$\begin{aligned}
1.\quad &\Box \bigl( (P_0 \land L) \to P \bigr) &&\text{[Prämisse 1: Definition des kausalen Determinismus]} \\
2.\quad &\Box \bigl( P_0 \to (L \to P) \bigr) &&\text{[Aus (1) durch aussagenlogische Exportation]} \\
3.\quad &\mathcal{N} \bigl( P_0 \to (L \to P) \bigr) &&\text{[Aus (2) mittels Schlussregel } \alpha\text{]} \\
4.\quad &\mathcal{N} P_0 &&\text{[Prämisse 2: Prinzip der Unabänderlichkeit der Vergangenheit]} \\
5.\quad &\mathcal{N} (L \to P) &&\text{[Aus (3) und (4) mittels Schlussregel } \beta\text{]} \\
6.\quad &\mathcal{N} L &&\text{[Prämisse 3: Prinzip der Unabänderlichkeit der Naturgesetze]} \\
7.\quad &\mathcal{N} P &&\text{[Aus (5) und (6) mittels Schlussregel } \beta \text{ — Q.E.D.]}
\end{aligned}$$

### Kompatibilistische Einwände: David Lewis und das Gegenbeispiel zu Regel $\beta$

1. <strong>David Lewis (*„Are We Free to Break the Laws?“*, 1981)</strong>: Lewis zeigte, dass Prämisse 3 ($\mathcal{N} L$) doppeldeutig ist. Im <strong>starken Sinn</strong> kann kein Mensch durch seine Handlung ein Naturgesetz verletzen ($\mathcal{N}_{\text{strong}} L$). Doch im <strong>schwachen kontrafaktischen Sinn</strong> gilt: *Hätte* ich mich zum Zeitpunkt $t$ anders entschieden ($\neg P$), wäre in der nächstgelegenen möglichen Welt kurz vor meiner Entscheidung im Gehirn ein winziges <strong>lokales Divergenzwunder (Local divergence miracle)</strong> aufgetreten, sodass $L$ dort falsch gewesen wäre ($\neg \mathcal{N}_{\text{weak}} L$).
2. <strong>McKay und Johnson (1996) gegen Regel $\beta$</strong>: Regel $\alpha$ und $\beta$ implizieren logisch das Prinzip der <strong>Agglomeration</strong> ($\mathcal{N} p, \mathcal{N} q \vdash \mathcal{N}(p \land q)$). Wenn Sie sich frei entscheiden, eine faire Münze *nicht* zu werfen, dann gilt $\mathcal{N} p$ (*„Die Münze landet nicht auf Kopf“*, da Sie selbst durch Werfen Kopf nicht garantieren könnten) und $\mathcal{N} q$ (*„Die Münze landet nicht auf Zahl“*). Doch $\mathcal{N}(p \land q)$ (*„Die Münze landet weder auf Kopf noch auf Zahl“*) ist <strong>falsch</strong>, weil Sie durch bloßes Werfen der Münze das Gegenteil hätten garantieren können!


**Einordnung der Debatte:** In Standarddarstellungen gilt Regel $\alpha$ gewöhnlich als plausibel, wurde aber ebenfalls kritisiert. Regel $\beta$ ist der zentrale Streitpunkt. Das Gegenbeispiel von McKay und Johnson richtet sich gegen die ursprüngliche Kombination des Operators $\mathcal{N}$ mit Regel $\beta$; es widerlegt nicht jede Fassung des Konsequenzarguments. Van Inwagen schlug eine Reparatur mit $\mathcal{N}^*$ vor, Finch und Warfield eine andere Regel, $\beta_2$. Eine ausführliche Einordnung bietet der [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/incompatibilism-arguments/).
---

## 3. Rettet der Quantenindeterminismus den freien Willen? Das Zufallsargument und Galen Strawsons Basisargument

Können quantenmechanische Wahrscheinlichkeiten nach der <strong>Bornschen Regel</strong> ($|\psi\rangle = c_1 |A\rangle + c_2 |B\rangle$ mit $|c_1|^2 + |c_2|^2 = 1$) den freien Willen retten?

### Das Zufallsargument (The Luck / Mind Argument)

Der Einwand des Glücksarguments lautet: Wenn eine indeterministische Entscheidung allein durch Zufall zwischen zwei Optionen festgelegt wird, scheint die Kontrolle des Akteurs zu fehlen. Ein Gedankenexperiment mit wiederholten Durchläufen fragt, ob gleichartige vorherige Bedingungen bei unterschiedlichen Entscheidungen Kontrolle erklären können; gleiche Wahrscheinlichkeiten garantieren jedoch weder exakt 500 Ergebnisse je Option noch beweisen sie, dass der Unterschied „bloßes Glück“ ist. Libertarische Antworten und Einwände dagegen bleiben umstritten ([SEP](https://plato.stanford.edu/entries/incompatibilism-theories/)).

### Libertarische Modelle und Galen Strawsons Basisargument (1994)

Libertarier verweisen etwa auf Robert Kanes <strong>Self-Forming Actions (SFAs)</strong>: In manchen Konfliktsituationen soll eine unbestimmte Willensanstrengung an der Wahl mitwirken, ohne sie festzulegen. Kane änderte seine frühere Erklärung gleichzeitiger doppelter Anstrengungen 2024 zu zeitlich aufeinanderfolgenden Anstrengungen. Ob dies den Einwand des Zufalls entkräftet, bleibt umstritten ([SEP](https://plato.stanford.edu/entries/incompatibilism-theories/)). Andere vertreten die <strong>Akteurskausalität</strong> von Chisholm und O’Connor ($S \xrightarrow{\text{agent-causes}} A$).

Doch <strong>Galen Strawson</strong> argumentierte 1994 mit seinem <strong>Basisargument (The Basic Argument)</strong>, dass letztgültige moralische Verantwortung unabhängig von Determinismus oder Indeterminismus unmöglich sei, sofern seine umstrittenen Prämissen zutreffen. Das Argument wurde kritisiert und verteidigt:
1. Man tut, was man tut ($A$), aufgrund dessen, wie man geistig und charakterlich beschaffen ist ($M_1$).
2. Um für $A$ letztverantwortlich zu sein, müsste man für seine eigene Beschaffenheit $M_1$ letztverantwortlich sein.
3. Dazu hätte man $M_1$ in der Vergangenheit absichtlich wählen müssen – was bereits frühere Bewertungsprinzipien $M_0$ voraussetzt, für die man wiederum $M_{-1}$ gebraucht hätte (*infinitiver Regress*: $A \leftarrow M_1 \leftarrow M_0 \leftarrow M_{-1} \leftarrow \cdots$).
4. Strawson zufolge führt die Frage, wie wir geworden sind, zu Bedingungen, die wir nicht gewählt haben, etwa Vererbung und frühe Erfahrungen. Spätere selbstformende Handlungen können den Charakter ändern, setzen aber ebenfalls frühere Bedingungen voraus. Daraus folgt nicht ohne weitere Argumente, dass jede Form von Verantwortung entfällt. Nichts kann <strong>*Causa Sui</strong>* (Ursache seiner selbst) sein.

---


**Reichweite dieses Abschnitts:** Das quanten-neuronale Beispiel ist hypothetisch und keine etablierte Erklärung dafür, wie Entscheidungen im Gehirn entstehen. Das Zufallsargument stellt eine wichtige Frage nach der Kontrolle bei indeterministischen Entscheidungen; seine Schlussfolgerung ist umstritten, und es gibt libertarische Antworten. Strawsons Basisargument betrifft die „letztgültige“ moralische Verantwortung und entscheidet nicht jede Bedeutung von Verantwortung. Siehe die [SEP-Diskussion zu Willensfreiheit und Zufall](https://plato.stanford.edu/entries/freewill/) sowie [Kritik und Antworten zu Strawson](https://plato.stanford.edu/entries/skepticism-moral-responsibility/).
## 4. Die kompatibilistische Revolution: Von Hume zu Harry Frankfurts Gegenbeispielen

Hobbes und Hume unterscheiden Freiheit von äußerem Zwang; Hume zufolge schließen kausale Notwendigkeit und Handeln nach dem eigenen Willen einander nicht aus. Er verbindet die Zurechnung einer Handlung mit ihren regelmäßigen Beziehungen zu Motiven und Charakter. Wie seine Notwendigkeitslehre genau Verantwortung begründet, wird unterschiedlich interpretiert; sie ist keine allgemein anerkannte These, dass Determinismus allein für Verantwortung genügt. Siehe <a href="https://plato.stanford.edu/entries/hume-freewill/">SEP: Hume on Free Will</a>.

Die Positionen von Hobbes und Hume sind nicht identisch. Auch John Lockes Beispiel eines Mannes, der unwissentlich in einem verschlossenen Zimmer sitzt, wurde für die spätere Debatte über alternative Handlungsmöglichkeiten wichtig. In der ersten Hälfte des 20. Jahrhunderts diskutierten G. E. Moore und A. J. Ayer konditionale Analysen: Vereinfacht bedeutet die Aussage, ein Akteur $S$ hätte anders als $A$ handeln können, dass er die andere Handlung hätte ausführen können, wenn er sie gewählt hätte. Das ist keine allgemein anerkannte Einheitsdefinition.

Gegen solche Analysen wurden Einwände erhoben: Eine Person kann die Bedingung „Wenn sie anders gewählt hätte, hätte sie anders handeln können“ erfüllen und dennoch wegen eines Zwangs außerstande sein, diese Wahl überhaupt zu bilden. Die Beispiele von Austin und Lehrer zeigen, dass ein einfacher Konditionalsatz Fähigkeiten nicht immer erfasst. Auch das Fehlen äußerer Hindernisse erklärt möglicherweise nicht, wie innere Zwänge die Bildung und Kontrolle von Wünschen beeinflussen. Siehe <a href="https://plato.stanford.edu/entries/compatibilism/">SEP: Compatibilism</a>.

### Harry Frankfurts Herausforderung des Prinzips der alternativen Möglichkeiten (PAP, 1969)

Das <strong>Prinzip der alternativen Möglichkeiten (PAP)</strong> fand in der Philosophiegeschichte breite, aber keine universelle Zustimmung. In den Debatten über Willensfreiheit und Determinismus wurde es bis etwa zur Mitte des 20. Jahrhunderts häufig von beiden Seiten vorausgesetzt. Harry Frankfurt stellte das Prinzip 1969 in seinem Aufsatz *„Alternate Possibilities and Moral Responsibility“* infrage (<a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP: Geschichte und Debatte des PAP</a>):

Die folgende Darstellung ist eine schematische Variante zur Erläuterung des Arguments, keine wortgetreue Rekonstruktion von Frankfurts Originalfall. Der Neurochip und die neurologischen Anzeichen sind Annahmen dieses Gedankenexperiments.


$$\mathbf{PAP}: \quad \text{Ein Akteur } S \text{ ist für Handlung } A \text{ nur dann moralisch verantwortlich, wenn er auch anders hätte handeln können } (\Diamond \neg A).$$

1969 stellte <strong>Harry Frankfurt</strong> in seinem Aufsatz *„Alternate Possibilities and Moral Responsibility“* mit dem Gedankenexperiment von <strong>Black und Jones</strong> das PAP infrage:
* Der Neurochirurg <strong>Black</strong> möchte, dass <strong>Jones</strong> für Kandidat $X$ stimmt, und implantiert ihm heimlich einen Neuro-Chip.
* <strong>Kontrafaktisches Protokoll</strong>: Zeigt Jones das neurologische Vorzeichen $T$ für eine Entscheidung zugunsten von $Y$, aktiviert sich der Chip sofort und zwingt Jones elektronisch dazu, $X$ zu wählen. Zeigt Jones hingegen $\neg T$ und entscheidet sich aus freien Stücken selbst für $X$, bleibt der Chip <strong>vollkommen inaktiv (dormant)</strong>.
* <strong>Aktuale Sequenz</strong>: Jones wägt seine eigenen Gründe ab und wählt vollkommen freiwillig $X$; Blacks Chip greift zu keinem Zeitpunkt ein!

```mermaid
flowchart TD
    START["Jones überlegt in der Wahlkabine<br/>(Blacks inaktiver Neuro-Chip befindet sich in seinem Gehirn)"]
    START -->|"Aktuale Kausalsequenz (Actual Sequence):<br/>Jones zeigt freiwilliges Vorzeichen ¬T"| ACT["Blacks Chip bleibt zu 100 % inaktiv (Null Eingriff)"]
    START -.->|"Kontrafaktische Sequenz:<br/>Hätte Jones Vorzeichen T für Kandidat Y gezeigt"| CF["Chip aktiviert sich sofort und erzwingt Wahl von X"]

    ACT --> VOTE_ACT["Jones stimmt für Kandidat X aus eigenen Gründen und nach eigener Abwägung"]
    CF -.-> VOTE_CF["Jones wird vom Chip gezwungen, X zu wählen"]

    VOTE_ACT --> RESP["Frankfurts beabsichtigter Schluss: Verantwortung könnte trotz fehlender Alternativen bestehen.<br/>Ob das Beispiel PAP widerlegt, bleibt umstritten."]
```

Der Fall wirft zwei Fragen auf. <strong>Hätte Jones für jemand anderen als $X$ stimmen können?</strong> Der Annahme zufolge würde Black eingreifen und ihn zu einer Stimme für $X$ zwingen, falls Jones $Y$ wählen wollte; ob solche Fälle alle relevanten Alternativen ausschließen, bleibt umstritten. <strong>Ist Jones moralisch dafür verantwortlich, für $X$ gestimmt zu haben?</strong> Frankfurts vorgeschlagene Antwort lautet ja: Der Chip griff nicht ein, und Jones handelte aus eigenen Gründen nach eigener Abwägung. Sowohl diese Intuition als auch der Erfolg des Falls beim Ausschluss von Alternativen sind umstritten.

Frankfurt-Fälle lenken die Aufmerksamkeit darauf, wie eine Handlung tatsächlich zustande kam. Sie entscheiden jedoch weder allein die Debatte über Determinismus noch begründen sie eine allgemeine Verantwortungstheorie, die ausschließlich auf der aktualen Kausalsequenz beruht.

### Die Dilemma-Verteidigung und ihre Antworten

Die mit Robert Kane, David Widerker und Carl Ginet verbundene <strong>Dilemma-Verteidigung</strong> fragt, ob ein Frankfurt-Fall zugleich Jones’ Verantwortung und das Fehlen alternativer Handlungsmöglichkeiten sichern kann:

* Bestimmt das vorherige Anzeichen Jones’ Wahl kausal, können Inkompatibilisten seine Verantwortung bestreiten; sie vorauszusetzen würde die strittige Frage bereits entscheiden.
* Bestimmt das Anzeichen die Wahl nicht, scheint Jones eine echte Alternative zu behalten. Das ist der zweite Arm des Dilemmas; er hängt nicht von der Behauptung ab, der Apparat könne im letzten Moment nicht rechtzeitig eingreifen.

Die <strong>Blockierungsfälle</strong> von Mele und Robb sowie Hunts <strong>Pufferfälle</strong> versuchen, Alternativen ohne ein kausal hinreichendes Vorzeichen auszuschließen. Ein Einwand lautet, dass bereits die Blockierung die Wahl kausal festlegen und so den ersten Arm des Dilemmas wieder aufgreifen könnte.

Derk Perebooms <strong>Steuerhinterziehungsfall</strong> bietet eine Antwort vom Typ der Pufferfälle. Joe besitzt libertarische Freiheit und erwägt einen illegalen Steuerabzug. Ein starker moralischer Grund könnte ihn umstimmen; ob ein solcher Grund auftritt, ist jedoch nicht festgelegt, und sein Auftreten garantiert für sich genommen nicht, dass Joe die Steuer zahlt. Blacks Gerät soll eingreifen, wenn es einen moralischen Grund bestimmter Stärke erkennt. Im tatsächlichen Ablauf tritt kein solcher Grund auf, Joe hinterzieht Steuern und das Gerät bleibt inaktiv. Der Fall soll zeigen, dass Verantwortung bestehen könnte, obwohl das Gerät die Alternative verhindert hätte. Umstritten bleibt, ob er Alternativen ausschließt, ohne ihr Fehlen kausal festzulegen, und ob er das Verantwortungsurteil stützt.

Fischers <strong>Semikompatibilismus</strong> betrifft die Vereinbarkeit moralischer Verantwortung mit Determinismus, nicht die Vereinbarkeit jeder Freiheitsauffassung mit Determinismus. Er unterscheidet <strong>regulative Kontrolle</strong> (anders handeln zu können) von <strong>Steuerungskontrolle</strong> durch den für Gründe empfänglichen Mechanismus des Akteurs. Diese Unterscheidung richtet den Blick auf den tatsächlichen Handlungsprozess, löst aber nicht für sich alle Einwände gegen Frankfurt-Fälle. Siehe <a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP: alternative Möglichkeiten, Dilemma und Antworten</a>.


<strong>Einordnung:</strong> Frankfurt-Fälle wurden als Gegenbeispiele zum PAP vorgeschlagen. Ob sie alternative Handlungsmöglichkeiten tatsächlich ausschließen und ob unter diesen Bedingungen Verantwortung besteht, ist umstritten. Allein daraus folgt weder, dass das PAP widerlegt ist, noch dass Verantwortung nur von der tatsächlichen Kausalsequenz abhängt. Die <a href="https://plato.stanford.edu/entries/alternative-possibilities/">Stanford Encyclopedia of Philosophy</a> stellt Einwände und Antworten dar.

---

## 5. Hierarchische Volitionen, Gründe-Responsivität, reaktive Einstellungen und Neurowissenschaft

1. <strong>Frankfurts hierarchisches Willensmodell (1971)</strong>:
   Frankfurt unterscheidet Wünsche erster Ordnung von Volitionen zweiter Ordnung, mit denen eine Person möchte, dass ein bestimmter Wunsch ihr handlungswirksamer Wille wird. Ihre Übereinstimmung kann in seinem Modell Willensfreiheit erklären; sie entscheidet aber für sich genommen weder die Frage moralischer Verantwortung noch die nach alternativen Handlungsmöglichkeiten. Die Theorie bleibt umstritten.
2. <strong>Fischer und Ravizzas „moderate Gründe-Responsivität“ (1998)</strong>:
   Für ihre Theorie der Guidance Control muss der tatsächlich wirksame Mechanismus einem regelmäßigen Muster folgen, Gründe zu erkennen, und in zumindest einigen geeigneten Fällen auf einen hinreichenden Grund mit einer anderen Handlung reagieren können. Hinzu kommt eine historische Ownership-Bedingung. Das sind vorgeschlagene Bedingungen für Verantwortung; ihre genaue Auslegung und Hinlänglichkeit sind umstritten ([SEP: Moral Responsibility](https://plato.stanford.edu/entries/moral-responsibility/)).
3. <strong>P.F. Strawsons reaktive Einstellungen (*„Freedom and Resentment“*, 1962)</strong>:
   Strawson untersucht, wie unsere Praktiken des Tadels und Lobes mit reaktiven Einstellungen in zwischenmenschlichen Beziehungen zusammenhängen. Er betont ihre tiefe Einbettung in das soziale Leben; er beweist jedoch nicht einfach, dass ihr Verzicht psychologisch unmöglich wäre, und entscheidet damit auch nicht, ob der Determinismus wahr ist. Diese Beschreibung ist von der praktischen Frage zu unterscheiden, ob ein solcher Verzicht wünschenswert wäre.
4. <strong>Dennett über Determinismus und Fatalismus</strong>:
   Dennett argumentiert, dass Determinismus nicht bedeutet, Überlegen und Entscheiden könnten nichts bewirken: Beratung, Lernen und Voraussicht können kausale Bestandteile des Geschehens sein. Das ist ein kompatibilistisches Argument für eine bestimmte Vorstellung von Freiheit, kein unbestrittener Beweis dafür, dass Determinismus mit jedem Freiheits- oder Verantwortungsbegriff vereinbar ist ([SEP: Compatibilism](https://plato.stanford.edu/entries/compatibilism/)).
5. <strong>Libets Experiment und Schurgers Modell (2012)</strong>:
   In Libet (1985)](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/div-classtitleunconscious-cerebral-initiative-and-the-role-of-conscious-will-in-voluntary-actiondiv/D215D2A77F1140CD0D8DA6AB93DA5499)s gemittelten Versuchen begann das Bereitschaftspotential etwa 350 ms vor dem berichteten W-Zeitpunkt. W ist jedoch ein subjektiver Bericht, und untersucht wurde eine einfache Bewegung; daraus folgt nicht, dass eine konkrete Entscheidung schon vor dem Bewusstsein feststand. Eine fMRT-Studie von 2008 fand bei willkürlichen Links-rechts-Tastenwahlen schwache, nur knapp über dem Zufall liegende Vorhersageinformation, keinen Beleg für eine Sekunden zuvor festgelegte Einzelentscheidung ([Soon et al.](https://doi.org/10.1038/nn.2112)).
   Bei Maoz et al. (2019) war die RP-Amplitude in der kleinen Stichprobe bei überlegten Spendenentscheidungen statistisch nicht von null zu unterscheiden, während sie bei willkürlichen Entscheidungen auftrat. Das zeigt einen Aufgabenunterschied, nicht das Fehlen eines RP bei allen bedeutsamen Entscheidungen ([Studie](https://elifesciences.org/articles/39787)). Schurger et al. schlugen ein stochastisches Akkumulatormodell vor, nach dem bewegungssynchronisiertes Mitteln eine vorausgehende Welle sichtbar machen kann. Es ist eine einflussreiche Alternative, aber kein Beweis, dass das RP bloß Rauschen ist oder bewusste Absicht stets mit dem Schwellenübertritt zusammenfällt ([Schurger et al.](https://pubmed.ncbi.nlm.nih.gov/22869750/)).
---

## 6. Fazit: Strafjustiz und menschliche Autonomie

Was aus der Debatte über Willensfreiheit folgt, hängt davon ab, was mit Freiheit und Verantwortung gemeint ist. Das Konsequenzargument fragt, ob man bei wahrem Determinismus anders handeln kann; Glücksargumente problematisieren indeterministische Entscheidungsmodelle; Galen Strawsons Basic Argument richtet sich auf ultimative moralische Verantwortung. Es handelt sich um verschiedene, jeweils umstrittene Argumente. Sie entscheiden nicht die Unmöglichkeit jeder Auffassung von Freiheit oder Verantwortung ([SEP: Free Will](https://plato.stanford.edu/entries/freewill/); [SEP: Skepticism About Moral Responsibility](https://plato.stanford.edu/entries/skepticism-moral-responsibility/)).

Verantwortungsskeptiker wie Derk Pereboom und Gregg Caruso wenden ein, dass Vergeltungsstrafe nicht allein damit begründet werden kann, Täter verdienten es zu leiden. Carusos Public-Health-Quarantäne-Modell ist ein normativer Alternativvorschlag, der Schutzmaßnahmen, Rehabilitation und Veränderungen relevanter sozialer Bedingungen berücksichtigt. Die Quarantäne-Analogie dient der Diskussion schützender Eingriffe; sie setzt Menschen nicht mit Krankheitserregern gleich. Reichweite und Sicherungen des Modells bleiben umstritten ([Caruso, *Rejecting Retributivism*, Kap. 6](https://www.cambridge.org/core/books/rejecting-retributivism/public-healthquarantine-model-i/0A8BD1B267B9B5A8616D21ED33418600); [SEP: Moralische Verantwortung](https://plato.stanford.edu/entries/moral-responsibility/)).

Kompatibilisten vertreten unterschiedliche Erklärungen dafür, wie Freiheit und Verantwortung auch bei wahrem Determinismus möglich sein könnten. Frankfurts, Fischers und Ravizzas sowie Strawsons Ansätze sind verschiedene Vorschläge; keiner hat die Debatte entschieden. Überlegen kann Teil der Kausalkette einer Handlung sein. Ob das die erforderlichen Bedingungen für Freiheit oder Verantwortung erfüllt, ist weiterhin offen. Die Erklärung menschlichen Handelns innerhalb der physikalischen Ordnung und die normative Frage, wie Menschen behandelt werden und wie die Gesellschaft reagieren sollte, hängen zusammen, sind aber zu unterscheiden.

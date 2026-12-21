---
title: "Galois-Theorie (Galois Theory) - Warum es ab dem 5. Grad keine Lösungsformel gibt und die Geburt der Gruppentheorie"
description: "Was ist die Galois-Theorie? Warum gibt es keine Lösungsformel für Gleichungen 5. und höheren Grades? Wir erklären leicht verständlich die Grundlagen der Gruppentheorie, die Évariste Galois hinterlassen hat, und die Schönheit der Symmetrie in der Mathematik."
slug: "galois-theory"
date: "2026-09-14T13:04:13+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "algebra"]
tags:
  - "Galois-Theorie"
  - "Gruppentheorie"
  - "Symmetrie"
  - "Geschichte"
---

# 1. Einleitung: Was ist die [Galois](https://kenji.blog/de/p/galois/)-Theorie?

In der Geschichte der Mathematik ist eine der dramatischsten und zugleich tiefgründigsten Theorien die **[Galois](https://kenji.blog/de/p/galois/)-Theorie** ([Galois Theory](https://kenji.blog/de/p/galois-theory/)).
Diese Theorie wurde zu Beginn des 19. Jahrhunderts von dem jungen französischen Mathematiker [Évariste Galois](https://kenji.blog/de/p/galois/) entwickelt.
Die [Galois](https://kenji.blog/de/p/galois/)-Theorie löste das alte und schwierige Problem "Warum gibt es keine allgemeine Lösungsformel für Gleichungen fünften oder höheren Grades?" brillant, indem sie das völlig neue Konzept der **Gruppe** (Group) nutzte.

In diesem Artikel werden wir die grundlegenden Ideen der [Galois](https://kenji.blog/de/p/galois/)-Theorie, ihren historischen Hintergrund und ihren Einfluss auf die moderne Mathematik so tief und verständlich wie möglich erklären. Öffnen wir die Tür zur Algebra und lassen wir uns von der Schönheit der Symmetrie berühren.

## 1.1 Was ist eine Lösungsformel für Gleichungen?

Für die quadratische Gleichung $ax^2 + bx + c = 0$, die wir in der Mittelschule lernen, gibt es die folgende Lösungsformel:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

Hier gelte $a \ne 0$. Die Formel zeigt, dass sich die Lösungen einer quadratischen Gleichung durch endlich viele Grundrechenarten und Wurzeloperationen auf den Koeffizienten $a, b, c$ ausdrücken lassen.
Für Gleichungen dritten und vierten Grades fanden italienische Mathematiker im 16. Jahrhundert (Cardano, Tartaglia, Ferrari usw.) heraus, dass es, wenn auch komplexer, ebenfalls Lösungsformeln unter Verwendung von Grundrechenarten und Wurzeln gibt. Dies waren große Durchbrüche in der Geschichte der Mathematik.

Die allgemeine Gleichung fünften Grades hat die Form $ax^5 + bx^4 + cx^3 + dx^2 + ex + f = 0$. Gemeint ist, dass es keine Formel mit Radikalen für die allgemeine Gleichung fünften Grades mit beliebigen Koeffizienten gibt; einzelne Gleichungen fünften Grades können durchaus durch Radikale lösbar sein. [Lagrange](https://kenji.blog/de/p/lagrange/) untersuchte Permutationen der Wurzeln, und Ruffini veröffentlichte einen frühen Beweisversuch für die Unmöglichkeit einer allgemeinen Lösung, der jedoch nicht allgemein als abschließend anerkannt wurde. 1824 bewies [Abel](https://kenji.blog/de/p/abel/), dass es für die allgemeine Gleichung fünften Grades keine Formel mit Radikalen gibt. Dieses Ergebnis ist als [Abel](https://kenji.blog/de/p/abel/)-Ruffini-Theorem bekannt. Ein Kriterium dafür, ob eine einzelne Gleichung durch Radikale lösbar ist, lieferte es noch nicht. ([Ruffini](https://mathshistory.st-andrews.ac.uk/Biographies/Ruffini/); [[Abel](https://kenji.blog/de/p/abel/)](https://mathshistory.st-andrews.ac.uk/Biographies/[Abel](https://kenji.blog/de/p/abel/)/))

# 2. Symmetrie und die Geburt der Gruppentheorie

Das größte Verdienst von [Galois](https://kenji.blog/de/p/galois/) war es, die Lösungen von Gleichungen nicht einfach als "Zahlen" zu betrachten, sondern sich auf die **Symmetrie** (Symmetry) zwischen den Lösungen zu konzentrieren. Er beschrieb die inhärente Struktur einer Gleichung mit einem neuen Konzept namens "Gruppe".

## 2.1 Permutation von Lösungen und die [Galois](https://kenji.blog/de/p/galois/)gruppe

Betrachten wir die Operation des Vertauschens (Permutation) der Lösungen einer Gleichung.
Wenn die Beziehungen (als Polynome mit rationalen Koeffizienten), die zwischen den Lösungen bestehen, auch nach dem Vertauschen der Lösungen erhalten bleiben, sagt man, dass diese Permutation "die Symmetrie der Gleichung erhält".
[Galois](https://kenji.blog/de/p/galois/) entdeckte, dass die Menge der Permutationen, die diese Symmetrie erhalten, eine mathematische Struktur namens **Gruppe** bildet. Diese Gruppe wird als die **Galoisgruppe** ([Galois](https://kenji.blog/de/p/galois/) Group) der Gleichung bezeichnet.

```mermaid
graph TD
    A["Gleichung"] -->|"Lösungen suchen"| B["Lösungsmenge"]
    B -->|"Permutationsoperation"| C["Sammlung von Symmetrien"]
    C -->|"Strukturierung"| D["Galoisgruppe"]
    D -->|"Analyse der Eigenschaften"| E["Bestimmung der Existenz einer Lösungsformel"]
```

## 2.2 Grundlagen der Gruppentheorie und auflösbare Gruppen

Lassen Sie uns hier die grundlegenden Konzepte der Gruppentheorie vorstellen.
Eine Gruppe $G$ ist eine Menge mit einer abgeschlossenen zweistelligen Verknüpfung (z.B. Multiplikation oder Komposition), die die folgenden drei Bedingungen erfüllt:

1. **Assoziativgesetz**: Für beliebige $a, b, c \in G$ gilt $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
2. **Existenz des neutralen Elements**: Es existiert ein Element $e \in G$, sodass für jedes $a \in G$ gilt: $a \cdot e = e \cdot a = a$.
3. **Existenz des inversen Elements**: Für jedes $a \in G$ existiert ein $a^{-1} \in G$, sodass $a \cdot a^{-1} = a^{-1} \cdot a = e$ gilt.

Für Polynome über einem Körper der Charakteristik 0 ist Lösbarkeit durch Radikale äquivalent dazu, dass die Galoisgruppe des Zerfällungskörpers auflösbar ist. Eine Gruppe $G$ heißt auflösbar, wenn es eine subnormale Reihe $\{e\}=G_0 \triangleleft G_1 \triangleleft \cdots \triangleleft G_m=G$ gibt, in der jedes $G_i$ ein Normalteiler von $G_{i+1}$ ist und die Faktorgruppen $G_{i+1}/G_i$ abelsch sind. Diese Faktorgruppen müssen nicht zyklisch sein.

# 3. Warum sind Gleichungen 5. Grades unlösbar?

Mithilfe der [Galois](https://kenji.blog/de/p/galois/)-Theorie wird erstaunlich klar, warum es für Gleichungen ab dem 5. Grad keine Lösungsformel gibt.

## 3.1 Körpererweiterung und [Galois](https://kenji.blog/de/p/galois/)korrespondenz

Zur Untersuchung der Wurzeln erweitert man einen Grundkörper wie den Körper der rationalen Zahlen $\mathbb{Q}$. Der kleinste Körper, der alle Wurzeln eines Polynoms enthält, heißt Zerfällungskörper. Für eine endliche Galoiserweiterung $L/K$ besteht eine inklusionsumkehrende Korrespondenz zwischen den Zwischenkörpern $K \subseteq M \subseteq L$ und den Untergruppen von $\mathrm{Gal}(L/K)$ (**Galoiskorrespondenz**). Dem Zwischenkörper $M$ entspricht die Untergruppe $\mathrm{Gal}(L/M)$. Voraussetzung für diesen Satz ist, dass die Erweiterung endlich und galoissch ist.

```mermaid
graph LR
    subgraph "Körpererweiterung"
        E["Erweiterungskörper E"]
        M["Zwischenkörper M"]
        K["Grundkörper K"]
        E --- M
        M --- K
    end
    subgraph "Galoisgruppe"
        I["Triviale Gruppe {e}"]
        H["Untergruppe H"]
        G["Galoisgruppe G"]
        I --- H
        H --- G
    end
    E -.->|"Korrespondenz"| I
    M -.->|"Korrespondenz"| H
    K -.->|"Korrespondenz"| G
```

## 3.2 Die Unauflösbarkeit der alternierenden Gruppe vom Grad 5

Das allgemeine Polynom vom Grad $n$ mit unabhängigen Koeffizienten hat die symmetrische Gruppe $S_n$ als Galoisgruppe; sie besteht aus allen Permutationen seiner Wurzeln. Ein konkretes Polynom kann jedoch eine echte Untergruppe von $S_n$ als Galoisgruppe haben.
Für $n=2, 3, 4$ ist bekannt, dass die symmetrische Gruppe $S_n$ eine auflösbare Gruppe ist. Dies entspricht der Tatsache, dass es Lösungsformeln für Gleichungen 2., 3. und 4. Grades gibt.

Für $n \ge 5$ ändert sich die Struktur der symmetrischen Gruppe $S_n$ jedoch dramatisch. Die in $S_5$ enthaltene **alternierende Gruppe** $A_5$ (die Gruppe, die nur aus geraden Permutationen besteht) ist eine "einfache Gruppe", die nur triviale Normalteiler hat, und sie ist nicht-abelsch (nicht-kommutativ).
Solche einfachen, nicht-kommutativen Gruppen sind keine auflösbaren Gruppen.
Folglich ist die [Galois](https://kenji.blog/de/p/galois/)gruppe $S_5$ einer allgemeinen Gleichung 5. Grades keine auflösbare Gruppe, womit bewiesen ist, dass "keine Lösungsformel durch Radikale existiert".

$$
\text{Die [Galois](https://kenji.blog/de/p/galois/)gruppe einer allgemeinen Gleichung 5. Grades } S_5 \text{ ist keine auflösbare Gruppe}
$$

Dies bedeutet nicht einfach, dass "noch keine Formel gefunden wurde", sondern stellt die definitive Tatsache dar, dass "eine solche Formel mathematisch nicht existieren kann".

# 4. Das Leben von [Évariste Galois](https://kenji.blog/de/p/galois/)

Während die Schönheit der [Galois](https://kenji.blog/de/p/galois/)-Theorie in der Geschichte der Mathematik strahlt, zieht auch das dramatische Leben von [Galois](https://kenji.blog/de/p/galois/) selbst weiterhin viele Menschen in seinen Bann.

[Galois](https://kenji.blog/de/p/galois/) wurde 1811 nahe Paris geboren. Er arbeitete zur Gleichungstheorie und reichte 1829 Abhandlungen bei der französischen Akademie der Wissenschaften ein. [Cauchy](https://kenji.blog/de/p/cauchy/) riet ihm, seine Arbeit zu überarbeiten und erneut einzureichen. Eine überarbeitete Abhandlung, die 1830 für den Akademiepreis eingereicht wurde, fand sich nach dem Tod Fouriers, der sie bearbeiten sollte, nicht unter dessen Papieren. Zu einer anderen, 1831 eingereichten Abhandlung erklärte Poisson, die Darstellung sei nicht klar oder ausgearbeitet genug, um die Strenge des Beweises beurteilen zu können; er regte eine ausführlichere Veröffentlichung an. Galois scheiterte auch zweimal an der Aufnahmeprüfung der École Polytechnique; die Misserfolge lassen sich nicht einfach auf Auseinandersetzungen mit Prüfern zurückführen. Die [MacTutor-Biografie](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) fasst diese Vorgänge zusammen.

Außerdem stürzte er sich als leidenschaftlicher Republikaner in politische Aktivitäten. Wegen seiner radikalen Äußerungen gegen die Monarchie wurde er von der Schule verwiesen und sogar ins Gefängnis geworfen. Obwohl er ein mathematisches Genie war, richtete sich seine Leidenschaft immer auch auf politische und gesellschaftliche Revolution.

Am 29. Mai 1832 schrieb [Galois](https://kenji.blog/de/p/galois/) seinem Freund Auguste Chevalier einen Brief, in dem er mathematische Ergebnisse zusammenfasste. Der Brief enthält zwar eine Wendung im Sinne von „Ich habe keine Zeit“, doch ist sie keine Randnotiz über eine Todesahnung: Sie steht in einem Abschnitt über ein anderes Forschungsgebiet, in dem Galois erklärt, ihm fehle die Zeit und seine Gedanken seien noch nicht ausgereift. Der [Brieftext](https://fr.wikisource.org/wiki/%C5%92uvres_math%C3%A9matiques/6) ist hier einsehbar. Die Berichte über den Anlass des Duells gehen auseinander; aus den erhaltenen Quellen lässt sich kein eindeutiges Motiv ableiten.

[Galois](https://kenji.blog/de/p/galois/) wurde im Duell am 30. Mai in den Bauch geschossen und starb am folgenden Tag, dem 31. Mai, im Alter von 20 Jahren. Nach seinem Tod sichtete und bearbeitete Joseph [Liouville](https://kenji.blog/de/p/liouville/) seine Schriften und veröffentlichte sie 1846 in einer mathematischen Fachzeitschrift. Dadurch wurde Galois' Arbeit einem größeren Kreis von Mathematikern bekannt. Auch die [MacTutor-Biografie](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) dokumentiert diese Veröffentlichungsgeschichte.

# 5. Der Einfluss der [Galois](https://kenji.blog/de/p/galois/)-Theorie auf die moderne Mathematik

Die abstrakten Samen wie "Gruppe" und "Körpererweiterung", die [Galois](https://kenji.blog/de/p/galois/) gesät hat, veränderten die spätere Mathematik grundlegend.
Es ist keine Übertreibung zu sagen, dass sich die moderne **abstrakte Algebra** mit der [Galois](https://kenji.blog/de/p/galois/)-Theorie als Ausgangspunkt entwickelt hat. Der Ansatz, Strukturen in Ansammlungen von beliebigen Objekten (nicht nur Zahlen, sondern auch Polynome, Matrizen, Funktionen usw.) zu finden und zu studieren, etablierte sich.

Darüber hinaus spielt der Gedanke, Symmetrie als Gruppe zu begreifen, eine grundlegende Rolle nicht nur in der Mathematik, sondern in einer Vielzahl von Bereichen wie Physik, Chemie und Informatik.
Zum Beispiel ist das Standardmodell der Teilchenphysik auf der Theorie der kontinuierlichen Gruppen, den sogenannten Lie-Gruppen, aufgebaut. Auch die Kryptographie, die die Sicherheit der Informationskommunikation gewährleistet, und die Kodierungstheorie zur Korrektur von Fehlern in der Datenkommunikation (wie der Reed-Solomon-Code, der für CDs, DVDs und QR-Codes verwendet wird) verwenden Rechnungen in endlichen Körpern. Sie stehen mit der Theorie endlicher Körper in Verbindung, sind aber nicht alle direkte Anwendungen der Galoistheorie selbst.

# 6. Zusammenfassung und Ausblick

Die [Galois](https://kenji.blog/de/p/galois/)-Theorie lehrt uns, dass sich hinter den Gleichungen, die auf den ersten Blick wie eine komplizierte Aneinanderreihung von mathematischen Formeln aussehen, wunderschöne geometrische Strukturen der Symmetrie verbergen.
Dass eine Theorie, die geboren wurde, um das "negative" Ergebnis zu zeigen, dass Gleichungen 5. Grades unlösbar sind, letztendlich zu einem riesigen Licht wurde, das die gesamte moderne Mathematik beleuchtet und eine völlig neue mathematische Welt eröffnet hat, ist das größte Paradoxon und ein Wunder in der Geschichte der Wissenschaft.

Die Reise zur Erforschung der Schönheit der in Gleichungen verborgenen Symmetrie begann mit [Galois](https://kenji.blog/de/p/galois/) und setzt sich heute in der Spitzenmathematik (wie dem Langlands-Programm) fort. Der Blitz der Inspiration, den [Galois](https://kenji.blog/de/p/galois/) in seinem kurzen Leben hinterlassen hat, inspiriert uns auch fast 200 Jahre später noch grenzenlos.

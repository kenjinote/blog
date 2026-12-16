---
title: "Diophantus: Der Vater der Algebra und sein großes Vermächtnis"
description: "Eine detaillierte Erklärung des Lebens des antiken griechischen Mathematikers Diophantus, seines Meisterwerks 'Arithmetica', diophantischer Gleichungen und des in seinem Epitaph verborgenen Geheimnisses."
slug: "diophantus"
date: 2026-09-20T18:40:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Diophantus"
  - "Algebra"
  - "Griechische Mathematik"
  - "Geschichte der Mathematik"
---

## 1. Einleitung

Diophantos, gelegentlich „Vater der Algebra“ genannt, war ein Mathematiker der Antike, der in Alexandria wirkte. Sein Werk *Arithmetica* beeinflusste die spätere Mathematik in der islamischen Welt und im Europa der Renaissance. Fermats berühmte Randnotiz in diesem Werk bezog sich auf eine Aussage, die später als Fermats letzter Satz bekannt wurde.

Dieser Artikel behandelt Diophantos’ historischen Kontext, die *Arithmetica* und die nach ihm benannten Gleichungen. Außerdem geht es um ein späteres mathematisches Gedicht, das als sein „Epitaph“ bekannt ist. Das Rätsel ergibt 84; dies ist jedoch kein historischer Beleg für Diophantos’ tatsächliche Lebensdauer.

## 2. [Diophantus](https://kenji.blog/de/p/diophantus/)' Leben und historischer Hintergrund

### 2.1 Ein von Geheimnissen umhülltes Leben

Lebensdaten des Diophantos sind durch zeitgenössische Quellen kaum belegt. Er wird meist Alexandria im 3. Jahrhundert n. Chr. zugeordnet; „200–284“ ist eine umstrittene Schätzung, kein gesicherter Zeitraum. Hinweise auf Hypsikles und Theon ermöglichen nur eine grobe Einordnung. [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/) erläutert die Unsicherheit.

### 2.2 Hellenistische Kultur und Alexandria

Alexandria war ein bedeutendes antikes Gelehrtenzentrum. Es gibt jedoch keinen Beleg, dass Diophantos die Große Bibliothek nutzte oder welche Werke er studierte. Ein babylonischer Einfluss bleibt eine diskutierte Hypothese.

```mermaid
timeline
    title "Historische Zeitleiste zu Diophantus"
    "3. Jahrhundert v. Chr." : "Euklid schreibt die 'Elemente'"
    "3. Jahrhundert n. Chr." : "Diophantus wirkt in Alexandria" : "Schreibt sein Hauptwerk 'Arithmetica'"
    "Spätes 4. Jahrhundert n. Chr." : "Spätere Quelle schreibt Hypatia einen Kommentar zu; Zuschreibung umstritten"
    "7. Jahrhundert n. Chr." : "Islamische Eroberung von Alexandria"
    "9. Jahrhundert n. Chr." : "Übersetzungen ins Arabische schreiten voran"
    "17. Jahrhundert n. Chr." : "Fermat liest die lateinische Übersetzung der 'Arithmetica'"
    "1993–1995" : "Wiles kündigt Beweis an, korrigiert ihn und veröffentlicht ihn mit Taylor"
```

## 3. Die Bedeutung seines Meisterwerks *Arithmetica*

Die größte Leistung von [Diophantus](https://kenji.blog/de/p/diophantus/) ist sein Buch *Arithmetica*, das aus 13 Bänden bestanden haben soll. Leider sind heute nur noch sechs davon auf Griechisch erhalten, und vier weitere wurden in arabischer Übersetzung entdeckt.

### 3.1 Die Anfänge der symbolischen Algebra

Diophantos verwendete in der *Arithmetica* Kurzzeichen für die Unbekannte, ihre Potenzen und Rechenoperationen. Das Zeichen erfüllte eine ähnliche Funktion wie das heutige $x$, war aber weder der Buchstabe $x$ noch eine moderne Symbolsprache; die Notation heißt synkopierte Algebra.

Modernes Beispiel, keine historische Gleichung von Diophantos:

$$
3x^3 - 2x^2 + 5x - 1 = 0
$$

### 3.2 Behandelte Probleme und rationale Lösungen

Die *Arithmetica* enthält bestimmte und unbestimmte Gleichungsprobleme. Die Anzahl hängt von Zählung und Gruppierung ab; etwa 130 unbestimmte Probleme ist eine häufig genannte Schätzung ([MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/)). Diophantos suchte überwiegend positive rationale Lösungen. Negative Antworten ließ er dabei nicht gelten; der antike Umgang mit Null und irrationalen Zahlen entspricht aber nicht dem modernen Zahlensystem.

Als modernes Beispiel hat $4x+20=4$ die Lösung $x=-4$. Diese Gleichung ist nicht als Problem des Diophantos belegt.

## 4. Diophantische Gleichungen

Heute bezieht sich der Begriff "diophantische Gleichung" auf eine **Polynomgleichung mit ganzzahligen Koeffizienten, für die nur ganzzahlige Lösungen gesucht werden**. Obwohl [Diophantus](https://kenji.blog/de/p/diophantus/) selbst auch rationale Lösungen suchte, entwickelte sich dies in der späteren Mathematik zu einem wichtigen Zweig der "Zahlentheorie".

### 4.1 Lineare diophantische Gleichungen

Die einfachste diophantische Gleichung ist eine lineare Gleichung mit zwei Variablen (lineare diophantische Gleichung).

$$
ax + by = c \quad (a, b, c \text{ sind ganze Zahlen})
$$

Dabei wird vorausgesetzt, dass $a$ und $b$ nicht beide null sind. Eine notwendige und hinreichende Bedingung dafür, dass diese Gleichung eine ganzzahlige Lösung $(x, y)$ hat, ist, dass der größte gemeinsame Teiler von $a$ und $b$, $\gcd(a, b)$, ein Teiler von $c$ ist (Lemma von Bézout).

**Beispiel:**
Betrachten wir die Gleichung $4x + 6y = 8$.
Da $\gcd(4, 6) = 2$, und $2$ ein Teiler von $8$ ist, existieren ganzzahlige Lösungen.
Eine Lösung ist $x = 2, y = 0$ ($4(2) + 6(0) = 8$).
Auch die allgemeine Lösung kann als $x = 2 + 3k, y = -2k$ (wobei $k$ eine beliebige ganze Zahl ist) ausgedrückt werden.

### 4.2 Pythagoreische Tripel und nichtlineare diophantische Gleichungen

Die bekannte Gleichung aus dem Satz des [Pythagoras](https://kenji.blog/de/p/pythagoras/) ist ebenfalls eine Art diophantische Gleichung.

$$
x^2 + y^2 = z^2
$$

Eine Menge positiver ganzer Zahlen $(x, y, z)$, die diese Gleichung erfüllt, wird als **pythagoreisches Tripel** bezeichnet. Berühmte Beispiele sind $(3, 4, 5)$ und $(5, 12, 13)$. Im Buch II, Problem 8 der *Arithmetica* behandelt [Diophantus](https://kenji.blog/de/p/diophantus/) das Problem, eine gegebene Quadratzahl in die Summe zweier Quadrate zu zerlegen (z. B. das Finden rationaler Zahlen $x, y$, so dass $16 = x^2 + y^2$).

Am Rand neben diesem Problem hinterließ [Pierre de Fermat](https://kenji.blog/de/p/fermat/), ein französischer Richter und Amateurmathematiker des 17. Jahrhunderts, folgende Notiz:

> "Es ist unmöglich, einen Kubus in zwei Kuben, oder ein Biquadrat in zwei Biquadrate, oder allgemein jede höhere Potenz als das Quadrat in zwei Potenzen gleichen Grades zu zerlegen. Ich habe hierfür einen wahrhaft wunderbaren Beweis gefunden, für den dieser Rand jedoch zu schmal ist."

Dies ist der **[Große Fermatsche Satz](/de/p/fermats-last-theorem/)**: Für $n>2$ hat $x^n+y^n=z^n$ keine positiven ganzzahligen Lösungen. Wiles kündigte 1993 einen Beweis an; nach einer entdeckten Lücke korrigierten Wiles und Richard Taylor ihn. Die endgültige Fassung erschien 1995.

```mermaid
graph TD
    A["Diophantische Gleichungen"] --> B["Lineare Gleichungen (ax + by = c)"]
    A --> C["Nichtlineare Gleichungen"]
    C --> D["Pythagoreische Tripel (x^2 + y^2 = z^2)"]
    C --> E["Pellsche Gleichung (x^2 - ny^2 = 1)"]
    D -.->|"Verallgemeinerung durch Fermat"| F["Fermats letzter Satz (x^n + y^n = z^n, n>=3)"]
    B --> G["Lösung mittels euklidischem Algorithmus"]
```

## 5. Das Epitaph des [Diophantus](https://kenji.blog/de/p/diophantus/)

Das sogenannte „Epitaph des Diophantos“ ist kein verlässlicher Beleg für sein tatsächliches Grab oder Lebensalter. Es ist ein späteres mathematisches Gedicht (Griechische Anthologie 14.126), traditionell mit Metrodoros verbunden. Die Hauptsammlung stellte Konstantinos Kephalas um 900 zusammen. [Eine Fachstudie](https://www.cambridge.org/core/books/poetry-and-number-in-graecoroman-antiquity/arithmetical-poems-in-ap-14/7E6F138C7C2FA3AFCF9C61F2428F2D3B) behandelt es als spätere Dichtung, nicht als Werk des Diophantos.

### 5.1 Der Inhalt des Epitaphs

> Hier ruht [Diophantus](https://kenji.blog/de/p/diophantus/). Die Zahlen erzählen die Länge seines Lebens.
> Für $\frac{1}{6}$ seines Lebens war er ein Knabe.
> Nach weiteren $\frac{1}{12}$ begann ihm ein Bart zu wachsen.
> Nach weiteren $\frac{1}{7}$ heiratete er.
> Fünf Jahre nach seiner Heirat wurde ihm ein Sohn geboren.
> Aber ach, der Sohn starb im halben Alter seines Vaters.
> Vier Jahre nach dem Tod seines Sohnes atmete auch er in Trauer sein letztes Mal.

### 5.2 Lösung mittels Gleichung

Wenn wir $x$ als die Lebensspanne von [Diophantus](https://kenji.blog/de/p/diophantus/) (gelebte Jahre) setzen, kann der obige Text als folgende Gleichung ausgedrückt werden:

$$
\frac{x}{6} + \frac{x}{12} + \frac{x}{7} + 5 + \frac{x}{2} + 4 = x
$$

Lassen Sie uns diese Gleichung lösen.

Finden Sie zuerst das kleinste gemeinsame Vielfache der Nenner der Brüche. Das kleinste gemeinsame Vielfache von 6, 12, 7 und 2 ist 84.
Multiplizieren Sie beide Seiten mit 84.

$$
14x + 7x + 12x + 420 + 42x + 336 = 84x
$$

Fassen Sie die $x$-Terme zusammen.

$$
(14 + 7 + 12 + 42)x + (420 + 336) = 84x \\
75x + 756 = 84x
$$

Sammeln Sie $x$ auf der rechten Seite.

$$
756 = 84x - 75x \\
756 = 9x
$$

Teilen Sie beide Seiten durch 9.

$$
x = 84
$$

Im Rahmen des Gedichts ergibt sich ein Alter von **84 Jahren**. Das ist die Lösung des Rätsels und kein historischer Beleg für Diophantos’ tatsächliche Lebensdauer. Die im Gedicht beschriebenen Lebensabschnitte sind:

- Knabenalter: $84 \times \frac{1}{6} = 14$ Jahre (Alter 0-14)
- Jugend: $84 \times \frac{1}{12} = 7$ Jahre (Alter 14-21)
- Bis zur Heirat: $84 \times \frac{1}{7} = 12$ Jahre (Alter 21-33)
- Geburt des Sohnes: 5 Jahre nach der Heirat (33 + 5 = 38 Jahre alt)
- Lebensspanne des Sohnes: $84 \times \frac{1}{2} = 42$ Jahre
- Tod des Sohnes: als [Diophantus](https://kenji.blog/de/p/diophantus/) 80 war (38 + 42 = 80 Jahre alt)
- Tod von [Diophantus](https://kenji.blog/de/p/diophantus/): 4 Jahre nach dem Tod des Sohnes (80 + 4 = 84 Jahre alt)

## 6. Einfluss auf spätere Generationen und Vermächtnis


Die Werke des Diophantos wurden in byzantinischer und islamischer Welt bewahrt. Die spätere *Suda* bringt Hypatia mit einem Kommentar zur *Arithmetica* in Verbindung; die Zuschreibung ist umstritten, ein solcher Kommentar ist nicht erhalten.

Vier Bücher (IV–VII) der *Arithmetica* sind in einer mittelalterlichen arabischen Übersetzung erhalten, die Qusṭā ibn Lūqā zugeschrieben wird. Details der Überlieferung sind Gegenstand der Forschung. Siehe diese [kritische Studie](https://api.pageplace.de/preview/DT0400.9781351694971_A43413058/preview-9781351694971_A43413058.pdf#page=27).

Im 16. Jahrhundert, als griechische Klassiker im Europa der Renaissance wiederentdeckt wurden, wurde die *Arithmetica* ins Lateinische übersetzt. Eine zweisprachige griechische und lateinische Ausgabe, die 1621 von [Claude Gaspard Bachet](https://kenji.blog/de/p/bachet/) de Méziriac herausgegeben wurde, fand große Verbreitung. Es war diese Bachet-Ausgabe der *Arithmetica*, die [Fermat](https://kenji.blog/de/p/fermat/) sorgfältig studierte, was die Öffnung einer neuen Tür in der Mathematik auslöste.

Die Theorie der diophantischen Gleichungen wurde in der Folge von Giganten wie [Leonhard Euler](https://kenji.blog/de/p/euler/), [Joseph-Louis Lagrange](/de/p/lagrange/) und [Carl Friedrich Gauß](/de/p/gauss/) tiefgreifend untersucht. Ihre Forschung wuchs zu den riesigen mathematischen Gebieten der modernen "algebraischen Zahlentheorie" und "algebraischen Geometrie" heran. Das 10. der 23 Hilbertschen Probleme war "die Angabe eines Verfahrens, nach welchem sich mittels einer endlichen Anzahl von Operationen entscheiden lässt, ob die Gleichung in rationalen ganzen Zahlen lösbar ist", und 1970 bewies Juri Matijassewitsch, dass "ein solches Verfahren nicht existiert". Der Name [Diophantus](https://kenji.blog/de/p/diophantus/) ist tief in die Spitzenforschung der modernen Mathematik eingraviert.

## 7. Fazit

Diophantos war ein wichtiger antiker Wegbereiter beim Lösen von Gleichungen mit Kurzzeichen für Unbekannte und Operationen. Die *Arithmetica* beeinflusste die spätere Zahlentheorie und Algebra.

Die Antwort „84“ folgt aus einem späteren Gedicht; sie belegt nicht, dass Diophantos tatsächlich 84 Jahre alt wurde.

---
title: "Die Evolutionsgeschichte der Garbage Collection (GC)"
description: "Der Weg von Mark & Sweep zu modernen ZGC/Shenandoah. Eine ausführliche Erklärung der Qualen manueller Speicherverwaltung bis hin zu den neuesten Technologien, die Pausenzeiten im Millisekundenbereich ermöglichen."
date: 2026-09-27T14:20:15+09:00
slug: garbage-collection-history-zgc
categories: ["computer-science", "algorithms"]
tags: ["tech", "garbage-collection", "memory-management", "java", "performance"]
image: eyecatch.jpg
---

# Die Evolutionsgeschichte der Garbage Collection (GC): Der Weg von der manuellen Verwaltung zu ZGC

Dass wir in der modernen Softwareentwicklung programmieren können, ohne uns um die Speicherverwaltung kümmern zu müssen, ist allein der Evolution der „Garbage Collection (GC)“ zu verdanken. Viele der heute weit verbreiteten Programmiersprachen wie Java, C#, Python, JavaScript und Go haben die Garbage Collection in irgendeiner Form integriert.

Der Weg bis hierhin war jedoch keineswegs einfach. Die Geschichte begann in einer Zeit, als die Programmierer selbst die vollständige Kontrolle über die Zuweisung und Freigabe von Speicher hatten. Während sie mit zahlreichen Bugs kämpften, die mit der zunehmenden Komplexität von Programmen entstanden, wurde die Speicherverwaltung nach und nach automatisiert.

In diesem Artikel beleuchten wir die Geschichte der Speicherverwaltung in der Informatik. Von den Grenzen der manuellen Speicherverwaltung über Reference Counting, Mark & Sweep, Generationen-GC, G1GC bis hin zu den unglaublichen modernen Technologien wie ZGC und Shenandoah, werden wir den Evolutionsprozess aus der Perspektive von Algorithmen und Architektur tiefgehend analysieren.

---

## 1. Die Ära des Chaos: Manuelle Speicherverwaltung und ihre Grenzen

In Umgebungen ohne Trace-Garbage-Collection, etwa C und C++, verwalten Programmierer Speicherzuweisungen und Objektlebenszeiten ausdrücklich. Rust verwendet einen anderen Ansatz: Der Compiler prüft Regeln zu Besitz und Ausleihen.

### Die Welt von `malloc` und `free`

In C werden für die dynamische Speicherzuweisung Funktionen der `malloc`-Familie und für die Freigabe `free` verwendet.

```c
#include <stdlib.h>
#include <stdio.h>

void process_data() {
    // 100 Integer-Werte auf dem Heap reservieren
    int* data = (int*)malloc(100 * sizeof(int));
    if (data == NULL) {
        // Fehlerbehandlung bei fehlgeschlagener Speicherzuweisung
        return;
    }

    // Daten verwenden
    for (int i = 0; i < 100; i++) {
        data[i] = i * 2;
    }

    // Speicher freigeben, wenn die Verarbeitung abgeschlossen ist
    free(data);
}
```

Der größte Vorteil dieses Ansatzes ist die „Kontrolle“ und die „Leistung“. Programmierer legen explizit fest, wann Speicher angefordert und freigegeben wird. In frühen Computersystemen mit strengen Hardwarebeschränkungen war diese explizite Kontrolle besonders wichtig.

### Die 3 großen Sünden der manuellen Verwaltung

Als jedoch die Software auf Zehntausende oder Millionen von Zeilen anwuchs und mehrere Threads komplex miteinander verwoben wurden, überstieg die manuelle Speicherverwaltung die kognitiven Fähigkeiten des Menschen. Infolgedessen traten die folgenden schwerwiegenden Fehler häufig auf:

1. **Speicherleck (Memory Leak)**
   Das Problem des Vergessens der Freigabe zugewiesenen Speichers. Wenn bei langfristig laufenden Serveranwendungen ein Speicherleck auftritt, nimmt der verfügbare Speicher allmählich ab, bis das Betriebssystem den Prozess schließlich zwangsweise beendet (OOM: Out Of Memory).

2. **Dangling Pointers und Use-After-Free**
   Ein Fehler, bei dem weiterhin ein Zeiger auf einen Speicherbereich verwendet wird, obwohl der Speicher mit `free` freigegeben wurde. Es besteht die Möglichkeit, dass dem freigegebenen Speicherbereich neue Daten zugewiesen wurden. Wenn darauf zugegriffen oder geschrieben wird, werden völlig irrelevante Daten zerstört. Dies wurde zu einer Brutstätte für Sicherheitslücken (wie z. B. Ausführung beliebigen Codes).

3. **Doppelte Freigabe (Double Free)**
   Das Problem, dass `free` für denselben Speicherbereich zweimal aufgerufen wird. Dies zerstört die internen Datenstrukturen des Speicherallokators (wie die Freispeicherliste) und verursacht Abstürze oder fatale Sicherheitslücken.

```c
// Beispiel für Use-After-Free
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
// ... komplexe Verarbeitung ...
*ptr = 100; // Gefahr! Schreiben in einen bereits freigegebenen Bereich
```

Um diesen Problemen zu begegnen, wurden in C++ Konzepte wie RAII (Resource Acquisition Is Initialization) und Smart Pointer eingeführt, aber die Garbage Collection entstand aus der Idee: "Können wir dem Programmierer die Speicherverwaltung nicht abnehmen und dem System überlassen?"

---

## 2. Der erste Schritt zur Automatisierung: Reference Counting (Referenzzählung)

Der erste große Ansatz zur Überwindung der Grenzen manueller Speicherverwaltung war die "Referenzzählung". Auch heute noch wird es weithin in Python, PHP, Objective-C/Swift (ARC: Automatic Reference Counting) und im `std::shared_ptr` von C++ eingesetzt.

Die Implementierungsdetails unterscheiden sich. CPython und PHP verwenden zusätzlich zur Referenzzählung einen Zyklensammler. Swift-/Objective-C-ARC und C++-`std::shared_ptr` funktionieren anders; auch ihre Eigentumsmodelle sind nicht identisch.

### Grundprinzip der Referenzzählung

Das Folgende ist ein vereinfachtes Modell. Gezählt werden starke Referenzen, nicht die Anzahl der Variablen. Speicherort und Aktualisierung des Zählers hängen von der Implementierung ab; er kann etwa im Objekt-Header oder in einem Kontrollblock für gemeinsames Eigentum liegen.

- Wenn ein Objekt neu erstellt und einer Variablen zugewiesen wird, wird der Zähler auf `1` gesetzt.
- Wenn eine andere Variable anfängt, dieses Objekt zu referenzieren, wird der Zähler um `+1` erhöht.
- Wenn eine Variable ihren Gültigkeitsbereich verlässt (Scope) oder die Referenz entfernt wird, wird der Zähler um `-1` verringert.
- Erreicht die Zahl der starken Referenzen `0`, gibt es keine besitzende Referenz mehr; normalerweise beginnt dann die Zerstörung des Objekts. Wann und wie Speicher an das Betriebssystem zurückgegeben wird, hängt vom Allocator ab.

```mermaid
graph TD;
    Root1["Root Variable (Scope)"] -- "ref count: 2" --> ObjA["Object A"];
    Root2["Another Variable"] -- "ref count: 2" --> ObjA;
    ObjA -- "ref count: 1" --> ObjB["Object B"];
```

### Vor- und Nachteile der Referenzzählung

**Vorteile:**
1. **Deterministische Freigabe:** Da der Speicher in dem Moment freigegeben wird, in dem die Referenz null erreicht, ist der Lebenszyklus von Ressourcen leicht vorhersehbar.
2. **Auswirkung auf Pausen (Pause Time):** Referenzzählung benötigt normalerweise keine STW-Phase, die den gesamten Heap durchsucht. Zähleraktualisierungen und die Zerstörung bei null laufen jedoch im jeweiligen Verarbeitungsschritt; kaskadierende Freigaben können eine längere Pause verursachen.

**Nachteile:**
1. **Overhead der Zähleraktualisierung:** Das Hinzufügen oder Entfernen einer Referenz erfordert Zählerverwaltung. Wenn ein Objekt von mehreren Threads gemeinsam genutzt wird, können atomare Operationen oder andere Synchronisierung nötig sein; dieser Aufwand kann die Leistung beeinflussen.
2. **Zyklische Referenzen (Circular Reference):** Referenzzählung allein kann einen von außen unerreichbaren Zyklus nicht einsammeln. Dafür braucht es einen Zyklensammler oder ein Eigentumsdesign, das den Zyklus starker Referenzen unterbricht.

CPython und PHP verwenden zusätzlich einen Zyklensammler. Bei Swift-/Objective-C-ARC und C++-`std::shared_ptr` muss man bei Bedarf schwache Referenzen wie `std::weak_ptr` verwenden, um Zyklen starker Referenzen zu unterbrechen.

---

## 3. Die Herausforderung der Ausrottung: Mark & Sweep und Tracing GC

"Tracing Garbage Collection" war der Ansatz, der das Problem der zirkulären Referenzen grundlegend löste und eine echte automatische Speicherverwaltung realisierte. Sein repräsentativster Algorithmus ist "Mark & Sweep".

John McCarthys LISP-Arbeit von 1960 beschreibt ein frühes System zur automatischen Speicherverwaltung. Mark & Sweep ist ein Algorithmus für Tracing-GCs: Er markiert erreichbare Objekte und gibt nicht markierten Speicher frei. Moderne GCs verwenden unterschiedliche Algorithmen; Go nutzt beispielsweise Mark & Sweep, während der Major GC von V8 Mark-Compact verwendet.

### Das Konzept der Erreichbarkeit (Reachability)

Mark & Sweep verfolgt nicht wie die Referenzzählung, "von wem ein Objekt referenziert wird". Stattdessen fällt es die Entscheidung über Leben und Tod basierend darauf, ob "es erreichbar ist, wenn man von den Startpunkten des Programms (Roots) aus folgt" (Reachability).

Zu den Startpunkten, die **GC Roots** genannt werden, gehören:
- Lokale Variablen auf dem Call-Stack der aktuell ausgeführten Threads
- Globale Variablen, statische (static) Variablen
- CPU-Register

### Die 2 Phasen von Mark & Sweep

Wie der Name schon sagt, besteht der Algorithmus aus zwei Phasen.

1. **Mark Phase (Markierungsphase):**
   Ausgehend von den GC Roots werden den Zeigern folgend alle erreichbaren Objekte mit der Markierung "lebend (Live)" versehen. Dies wird oft implementiert, indem ein Bit (Mark Bit) im Objektheader gesetzt wird.

2. **Sweep Phase (Räumphase):**
   Der gesamte Heap-Speicher wird von Anfang bis Ende durchsucht (Sweep). Objekte ohne Markierung werden als "Müll (Garbage), der vom Programm nicht mehr erreichbar ist" betrachtet, und ihr Speicherbereich wird gesammelt und an die Freispeicherliste (Free List) zurückgegeben. Die Markierungen der markierten Objekte werden für die nächste GC gelöscht.

```mermaid
graph TD;
    Root["GC Root"] --> Obj1["Object 1 (Marked)"];
    Root --> Obj2["Object 2 (Marked)"];
    Obj1 --> Obj3["Object 3 (Marked)"];
    Obj4["Object 4 (Unmarked / Garbage)"] --> Obj5["Object 5 (Unmarked / Garbage)"];
    Obj5 --> Obj4;
```
*(Im obigen Diagramm haben Obj4 und Obj5 eine zirkuläre Referenz, sind aber vom GC Root aus nicht erreichbar, sodass sie zusammen als Garbage gesammelt werden.)*

### Stop-The-World (STW) und Fragmentierung

Mark & Sweep schien die perfekte Methode zur Lösung zirkulärer Referenzen zu sein, kam aber mit einem hohen Preis.

Der erste Nachteil ist **Stop-The-World (STW)**. Wenn Anwendungsthreads (Mutatoren) während des Markierens Objektverweise ändern, kann ein Garbage Collector lebende Objekte übersehen. Einfache Stop-The-World-Implementierungen halten deshalb während der GC die Anwendungsthreads an, um die Konsistenz zu wahren. Die Pausendauer hängt vom Collector, vom Heap und von der Anwendung ab; bei großen Heaps kann sie erheblich sein.

Der zweite Preis ist **Speicherfragmentierung**.
Die Orte, an denen Müll in der Sweep-Phase gesammelt wurde, verbleiben als Löcher im Heap, ähnlich wie bei Schweizer Käse. Obwohl insgesamt genügend freier Speicherplatz vorhanden ist, kann kein kontinuierlicher, großer Speicherblock zugewiesen werden, was zu einem OutOfMemoryError führt.

Um dies zu beheben, wurde eine Technik namens "Mark & Compact" eingeführt. Indem lebende Objekte auf eine Seite des Speicherbereichs verschoben (kompaktiert) werden, entsteht ein riesiger zusammenhängender freier Bereich. Da sich jedoch der Speicherort (die Speicheradresse) von Objekten ändert, müssen alle Zeiger, die auf dieses Objekt zeigen, umgeschrieben werden, was wiederum ein noch längeres STW verursacht.

---

## 4. Die Geburt der Generationen-GC und die Einführung von Heuristiken

Um die Ineffizienz des "jedes Mal den gesamten Heap scannens" von Mark & Sweep zu überwinden, wurde die "Generational Garbage Collection" (Generationen-GC) erfunden. Dies ist wohl eine der erfolgreichsten Heuristiken (Optimierung basierend auf Erfahrungswerten) in der Informatik.

### Die Schwache Generationenhypothese (Weak Generational Hypothesis)

Forscher von IBM und anderen Organisationen führten Speicher-Profilings verschiedener Anwendungen und entdeckten eine sehr starke Regel.

**"Die meisten neu zugewiesenen Objekte werden sehr schnell nicht mehr benötigt (sind kurzlebig)."**
**"Alte Objekte neigen dazu, auch in Zukunft lange zu überleben."**

Beispielsweise werden temporäre Zeichenketten, die innerhalb einer Schleife erstellt werden, oder DTO-Objekte, die den Rückgabewert einer Methode speichern, innerhalb weniger Millisekunden zu Müll. Andererseits überleben zwischengespeicherte Daten oder Verbindungspools, bis die Anwendung beendet wird.

### Teilung des Heaps: Young und Old

Basierend auf dieser Hypothese teilt die Generationen-GC den Heap-Speicher logisch in zwei Bereiche.

1. **Junge Generation (Young Generation):**
   Dies ist der Ort, an dem neu erstellte Objekte zuerst platziert werden. Der Young-Bereich ist weiter unterteilt in einen "Eden-Bereich" und zwei "Survivor-Bereiche" (From/To).
   Objekte werden zuerst in Eden allokiert. Wenn Eden voll ist, wird ein **Minor GC** ausgelöst.
   Der Minor GC führt Mark & Copy nur innerhalb der Young-Region durch. Überlebende Objekte werden in den Survivor-Bereich verschoben, und nur Objekte, die mehrere Minor GCs überlebt haben (ein bestimmtes Alter erreicht haben), werden als "langlebige Objekte" in die Old-Region "befördert" (Promotion).
   Da es so viele kurzlebige Objekte gibt, ist die Anzahl der überlebenden Objekte im Young-Bereich sehr gering. Der Kopiervorgang ist sehr schnell abgeschlossen, und die STW-Zeit kann extrem kurz gehalten werden.

2. **Alte Generation (Old Generation / Tenured):**
   Hier liegen langlebige Objekte. In klassischen Generations-GCs hängt es von Belegung, freiem Speicher und den Bedingungen des jeweiligen Collectors ab, ob die Old Generation oder der gesamte Heap gesammelt wird. Die Regel „Old ist voll, dann Full GC“ ist eine Vereinfachung; Bedeutung und Auslöser von Major GC und Full GC unterscheiden sich je nach Collector.
   Ein Full GC kann lange dauern. Generations-GC sammelt kurzlebige Objekte in Young ein und soll so die Häufigkeit von Sammlungen in Old verringern. Die tatsächliche Häufigkeit hängt jedoch von der Anwendung und dem Collector ab.

```mermaid
graph TD;
    subgraph "Young Generation"
    Eden["Eden Space"]
    S0["Survivor 0 (From)"]
    S1["Survivor 1 (To)"]
    end
    subgraph "Old Generation"
    Old["Tenured Space"]
    end
    Eden -- "Minor GC (Survive)" --> S0;
    S0 -- "Minor GC (Survive)" --> S1;
    S1 -- "Age Threshold Reached" --> Old;
```

### Optimierung durch die Card Table

Um die Generationen-GC zu realisieren, gab es noch eine weitere technische Herausforderung: "Wie kann man sicher einen GC nur für den Young-Bereich (Minor GC) ausführen, wenn Objekte der Old-Region auf Objekte der Young-Region verweisen?" Würde man nur den GC-Roots folgen, müsste man die gesamte Old-Region scannen.

Zur Lösung wurde eine Datenstruktur namens „Card Table“ eingeführt. Die Old Generation wird in kleine Cards unterteilt. Eine Write Barrier markiert eine Card als „Dirty“, wenn eine Referenz von Old nach Young geschrieben wird. Bei einem Minor GC werden neben den GC Roots diese Dirty Cards untersucht; dadurch muss die gesamte Old Generation nicht jedes Mal gescannt werden.

Mit dem Aufkommen von Generationen-GC (z. B. CMS: Concurrent Mark Sweep) errang Java im Unternehmenssektor (Enterprise) einen überwältigenden Marktanteil.

---

## 5. Umgang mit riesigen Heaps: Der Aufstieg des G1GC (Garbage-First GC)

Als die Speicherpreise sanken und der Speicher von Servern von einigen GB auf Dutzende oder Hunderte von GB anwuchs, stieß die traditionelle Architektur der Generationen-GC auf eine neue Barriere.
Wenn ein Full GC auf einem Heap von mehreren Dutzend GB auftrat, verursachte die Beseitigung der Fragmentierung (Kompaktierung) selbst bei Verwendung eines nebenläufigen (concurrent) GC wie CMS eine STW von mehreren Sekunden.

Um dieses Problem zu lösen, wurde ab Java 9 der **G1GC (Garbage-First GC)** als Standard-GC eingeführt.

### Region-basierte Architektur

Das Hauptmerkmal von G1GC ist, dass er die physische Aufteilung des riesigen zusammenhängenden Speichers in eine traditionelle "Young"- und "Old"-Region aufgab.
Stattdessen wird der gesamte Heap in Tausende von kleinen Bereichen gleicher Größe (typischerweise 1MB bis 32MB) namens "Regionen" unterteilt, ähnlich wie die Felder eines Schachbretts.

Jede Region übernimmt dynamisch die Rolle von Eden, Survivor oder Old.

### Die Bedeutung von "Garbage-First" und das Vorhersagemodell

Der Name "Garbage-First" (Müll zuerst) von G1GC leitet sich von seiner Sammelstrategie ab.
Durch Concurrent Marking (die Markierungsphase läuft parallel zur Anwendungsausführung) berechnet G1GC kontinuierlich, "wie viele Müllobjekte jede Region enthält (oder wie wenige überlebende Objekte sie hat)".

Während eines GC kompaktiert G1GC nicht den gesamten Heap auf einmal. Stattdessen wählt er primär jene Regionen zur Sammlung aus, die "den meisten Müll enthalten und am effizientesten zu sammeln sind (wenige überlebende Objekte)".

Darüber hinaus verfügt G1GC über eine "Soft Real-Time"-Eigenschaft, die versucht, eine vom Benutzer spezifizierte "Ziel-Pausenzeit" (z. B. 200 Millisekunden) einzuhalten. Basierend auf statistischen Daten vergangener GCs berechnet G1GC heuristisch, "wie viele Regionen dieses Mal innerhalb von 200 Millisekunden gesammelt (kopiert) werden können", und bestimmt dynamisch die Anzahl der zu sammelnden Regionen (CSet: Collection Set).



G1GC ermöglicht ein Pausenziel, garantiert es aber nicht. Die tatsächliche Dauer hängt unter anderem von Root Set, Collection Set und Heap-Zustand ab.

---

## 6. Der Gipfel der modernen GC: ZGC und Shenandoah ebnen den Weg in die Millisekunden-Welt

G1GC verbesserte die Arbeit mit großen Heaps durch regionale Sammelbereiche und ein anpassbares Pausenziel. Es beseitigt Pausen jedoch nicht, und ihre Dauer wächst nicht einfach proportional zur Heap-Größe. Sie hängt von der Sammelarbeit, der Menge der Roots und der Anwendungslast ab. ZGC und Shenandoah führen mehr dieser Arbeiten nebenläufig aus, um Pausen kurz zu halten.

ZGC und Shenandoah sind Low-Latency-GCs, die einen großen Teil ihrer Arbeit parallel zur Anwendung ausführen. Laut dem Oracle-Leitfaden für JDK 24 stoppt ZGC die Anwendungsthreads nicht länger als eine Millisekunde. Der OpenJDK-Leitfaden zu Shenandoah erklärt, dass Pausen vor allem von der Erfassung und Aktualisierung der Root-Menge abhängen. Das sind Leistungsmerkmale, keine Garantie für harte Echtzeitfristen.

### Nebenläufige Objektverschiebung (Concurrent Relocation)

Bei einem kompaktierenden GC, der die Anwendung anhält, müssen nach dem Verschieben von Objekten die Referenzen aktualisiert werden, damit die Anwendung nicht auf veraltete Adressen zugreift. Während dieser Arbeit sind die Anwendungsthreads angehalten; andernfalls könnten sie ein Objekt an seiner alten Adresse verwenden.

ZGC und Shenandoah führen einen großen Teil der Objektverschiebung und Referenzaktualisierung parallel zur Anwendung aus. Das hält Pausen kurz, beseitigt sie aber nicht: Für Vorbereitung, Erfassung und Aktualisierung der Roots sowie die Abstimmung zwischen Threads können weiterhin kurze Pausen nötig sein.

### Die Kerntechnologie von ZGC: Colored Pointers (Farbige Zeiger) und Load Barriers

Der von Oracle entwickelte ZGC nutzt in hohem Maße eine bahnbrechende Technologie namens **Colored Pointers**, die die Eigenschaften der 64-Bit-Architektur maximal ausnutzt. Ab JDK 24 ist ZGC ein Generational GC; der nicht-generationale Modus wurde entfernt (JEP 490).

In unterstützten 64-Bit-Konfigurationen verwendet ZGCs Colored-Pointer-Verfahren 44 Bit für Adressen und ermöglicht so bis zu 16 TB Adressraum. Der nutzbare Bereich hängt von JVM und Plattform ab. Die Abbildung ist vereinfacht.

```
[ Unused ] [ Marked0 ] [ Marked1 ] [ Remapped ] [ Finalizable ] [   Object Address (44 bits)   ]
   ...          1           0           0              0        1010101010101010...
```

Beim Laden einer Objektreferenz prüft eine vom JIT/Compiler erzeugte Load Barrier die Zeigermetadaten. Sie wird mit Maschinenbefehlen umgesetzt, aber nicht als kleine Assembly-Anweisung dynamisch an jeder Quellcode-Lesestelle eingefügt.

**Wie die Load Barrier funktioniert:**
1. Ein Anwendungsthread liest einen Zeiger.
2. Er prüft die "Farbe" (Metadaten) des Zeigers.
3. Wenn das Objekt "aktuell vom GC an einen anderen Ort verschoben wird (oder verschoben wurde, aber dieser Zeiger noch auf die alte Adresse verweist)", greift die Load Barrier ein.
4. Sie fragt die von ZGC verwaltete "Forwarding Table" ab, um die neue, korrekte Adresse zu erhalten.
5. Der Zeiger selbst wird auf die neue Adresse aktualisiert (Self-Healing / Selbstreparatur), und dem Anwendungsthread wird das Objekt an der neuen Adresse zurückgegeben.

Dank dieses Selbstheilungsmechanismus können Anwendungsthreads während der Objektverschiebung durch GC-Threads auf das richtige Objekt zugreifen. Laut Oracle-Leitfaden sind die Pausenzeiten von ZGC unabhängig von der Heap-Größe; das bedeutet jedoch nicht, dass sie bei jeder Heap-Größe gleich sind. Root-Verarbeitung und Arbeitslast beeinflussen sie weiterhin. Auch der OpenJDK-Leitfaden zu Shenandoah hebt hervor, dass Erfassung und Aktualisierung der Root-Menge die Pausen maßgeblich bestimmen.

### Die Kerntechnologie von Shenandoah: Brooks Pointers

Der hauptsächlich von Red Hat entwickelte Shenandoah GC realisiert ebenfalls eine Concurrent Relocation, wählt jedoch einen anderen Ansatz.

Shenandoah platziert vor dem Header jedes Objekts einen Weiterleitungszeiger, den sogenannten **Brooks Pointer**.
Im Normalfall zeigt dieser Zeiger auf "sich selbst". Wenn der GC jedoch beginnt, das Objekt in eine neue Region zu kopieren, ändert er den Brooks-Pointer des alten Objekts atomar auf "die Adresse des neuen Objekts".

Wenn die Anwendung das Objekt liest oder schreibt, wird der Zugriff stets über diesen Brooks-Pointer geleitet (Read Barrier / Write Barrier), was transparent zur neuen Adresse umleitet, selbst wenn sich das Objekt in Bewegung befindet.

---

## Fazit: Die Zukunft der Speicherverwaltung

Die Geschichte begann in der chaotischen Ära von `malloc/free` in C, führte über Mark & Sweep, das für LISP geboren wurde, zur Generationen-GC, die die Enterprise-Welt prägte, weiter zu G1GC zur Bändigung riesiger Heaps und gipfelt schließlich in ZGC und Shenandoah, die extrem niedrige Latenzzeiten erzielen.

Die Geschichte der Garbage Collection ist auch eine Geschichte des Umgangs mit der Komplexität von Software. Moderne GCs nutzen Fortschritte bei Hardware und Algorithmen, um einen großen Teil ihrer Arbeit parallel auszuführen und Pausen kurz zu halten. Für die Verarbeitung der Roots und die Abstimmung können weiterhin kurze Pausen nötig sein; eine vollständig nebenläufige, pausenfreie Garbage Collection ist daher keine zutreffende Beschreibung.

Obwohl ein anderer Ansatz der statischen Speicherverwaltung basierend auf einem "Ownership-Modell zur Kompilierzeit", wie man es in Rust sieht, an Bedeutung gewinnt, wird die Garbage Collection für hochskalierte Anwendungen, die dynamische und komplexe Objektgraphen handhaben, weiterhin eine unverzichtbare Infrastruktur bleiben.
Wie wäre es, ab und zu über die Algorithmen jener GC nachzudenken, die im Hintergrund stillschweigend, aber mit unübertroffener Meisterschaft unseren Speicher verwaltet?

---
*References: [McCarthy's 1960 Lisp paper](https://www-formal.stanford.edu/jmc/recursive/), [Go GC guide](https://go.dev/doc/gc-guide), [V8 GC article](https://v8.dev/blog/trash-talk), [Oracle JDK 24 ZGC guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [OpenJDK Shenandoah performance guidelines](https://wiki.openjdk.org/display/shenandoah/Main), [JEP 333](https://openjdk.org/jeps/333), [JEP 189](https://openjdk.org/jeps/189), [JEP 439](https://openjdk.org/jeps/439), and [JEP 490](https://openjdk.org/jeps/490).*

---
title: "Der Preis des Kontextwechsels und asynchrone Verarbeitung (async/await)"
description: "Die Prozess- und Thread-Verwaltung des OS und die Daseinsberechtigung von Event-Loops."
date: 2026-09-27T14:20:15+09:00
slug: context-switch-async-await-os
categories: ["computer-science", "algorithms"]
tags: ["tech", "os", "async", "concurrency", "performance"]
image: eyecatch.jpg
---

In der modernen Softwareentwicklung sind Leistung und Skalierbarkeit zwei untrennbare, wichtige Themen. Insbesondere bei Systemen mit hohem Web-Traffic oder Echtzeitkommunikation entscheidet die Frage „Wie effizient können Anfragen verarbeitet werden?“ über Leben und Tod des Systems.

Eine Möglichkeit, diesem Problem zu begegnen, ist die Verwendung von Konstrukten für asynchrone Verarbeitung wie `async` / `await`, die viele moderne Sprachen anbieten. Ein Thread pro Verbindung kann in manchen Fällen sinnvoll sein. Mit zunehmender Zahl von Verbindungen und Wartezeiten können die Ressourcen für Threads und Speicher jedoch zum Problem werden; dann sind andere Nebenläufigkeitsmodelle nützlich.

Die Antwort liegt tief in der Funktionsweise und den Kosten des „Kontextwechsels“ auf Kernel-Ebene des OS (Betriebssystems) sowie in den Einschränkungen der Hardware-Architektur verwurzelt. In diesem Artikel tauchen wir tief in die Mechanismen der Prozess- und Thread-Verwaltung des Betriebssystems ein, über die Hardwarekosten von Kontextwechseln, das C10K-Problem, ereignisgesteuerte Architekturen (epoll/kqueue) bis hin zu Coroutinen im User-Space und der Funktionsweise von `async/await`.

## 1. Grundlagen der Prozess- und Thread-Verwaltung des Betriebssystems

### 1.1 Was ist ein Prozess?
Ein Prozess ist eine Einheit des Betriebssystems zur Verwaltung eines laufenden Programms, seiner Ressourcen und seines Ausführungszustands. Viele Betriebssysteme weisen jedem Prozess einen virtuellen Adressraum zu; über Mechanismen wie Shared Memory können Prozesse dennoch Bereiche gemeinsam nutzen. Interne Strukturen und Bezeichnungen sind implementierungsabhängig. Der PCB ist ein konzeptionelles Modell; es ist nicht immer korrekt, einem Prozess einen einzigen Satz von Registerzuständen zuzuschreiben. Unter Linux werden ausführbare Prozesse und Threads hauptsächlich als Tasks verwaltet, beispielsweise mithilfe von `task_struct`.

### 1.2 Die Einführung und Gewichtsreduzierung von Threads
Threads ermöglichen mehrere Ausführungsabläufe innerhalb eines Prozesses. Manche Betriebssysteme verwenden `fork`, um Prozesse zu erzeugen, doch Nebenläufigkeit war nicht immer ausschließlich auf Prozesse angewiesen. Die relativen Kosten für Erzeugung und Wechsel zwischen Prozessen und Threads hängen vom Betriebssystem, der Implementierung und der Arbeitslast ab.

Threads desselben Prozesses teilen normalerweise den virtuellen Adressraum und Bereiche wie den Heap. Jeder Thread hat einen eigenen Stack und Ausführungszustand, einschließlich Instruktionsposition und Registern. Wie ein Betriebssystem Threads darstellt und verwaltet, hängt von der Implementierung ab; TCB ist ein konzeptioneller Begriff und nicht der universelle Name einer Kernelstruktur.

```mermaid
graph TD
    P[Prozess] --> T1[Thread 1]
    P --> T2[Thread 2]
    P --> T3[Thread 3]
    
    T1 -.-> S1[Eigener Stack & Register]
    T2 -.-> S2[Eigener Stack & Register]
    T3 -.-> S3[Eigener Stack & Register]
    
    P ==> M[Gemeinsamer Speicher: Heap, Code, Daten]
```

Durch die gemeinsame Nutzung des Speichers wurden die Kosten für die Thread-Erzeugung und -Kommunikation im Vergleich zu Prozessen erheblich gesenkt. Dennoch bleibt der grundlegende Overhead der „Planung (Scheduling) und des Umschaltens durch den Kernel“ bestehen.

## 2. Der wahre Preis des Kontextwechsels

In Multitasking-Betriebssystemen werden die auszuführenden Threads im Zeitmultiplexverfahren (Time Slicing) extrem schnell gewechselt, um den Anschein zu erwecken, dass mehrere Threads auf einer begrenzten Anzahl von CPU-Kernen gleichzeitig ausgeführt werden. Darüber hinaus führt das Betriebssystem auch dann einen Wechsel durch und überlässt die CPU einem anderen Thread, wenn ein Thread darauf wartet (blockiert), dass Festplatten-I/O-Operationen oder Netzwerkkommunikationen abgeschlossen werden. Dieser Umschaltvorgang wird als **Kontextwechsel (Context Switch)** bezeichnet.

Kontextwechsel verursachen Kosten, deren Höhe von CPU, Betriebssystem und Arbeitslast abhängt. Neben dem Sichern und Wiederherstellen des Zustands beeinflussen auch Scheduling, Synchronisierung und Cache-Lokalität die gemessenen Kosten.

### 2.1 Sichern und Wiederherstellen von Registern und Zuständen
Beim Wechsel eines Threads bewahrt der Kernel den für die Fortsetzung der unterbrochenen Ausführung nötigen Prozessorzustand und stellt den Zustand des nächsten Threads wieder her. Welche Zustände wie gespeichert werden, hängt von CPU, Betriebssystem und Wechselart ab; die Kosten lassen sich daher nicht mit einer festen Zahl von Taktzyklen angeben. Auch Kernel-Ein- und -Austritt, Scheduling, Synchronisierung und Cache-Lokalität beeinflussen die Messwerte.

### 2.2 Verwaltung des TLB (Translation Lookaside Buffer)
Der TLB speichert Übersetzungen virtueller Adressen zwischen. Beim Wechsel in einen anderen Adressraum muss der TLB verwaltet werden, aber nicht unbedingt werden jedes Mal alle Einträge gelöscht. Hardwarefunktionen wie PCID und Optimierungen des Betriebssystems können Einträge zur Wiederverwendung markieren oder nur ausgewählte Bereiche invalidieren. Bei einem TLB-Miss kann ein Seitentabellenlauf nötig sein; nach einem Prozesswechsel benötigt jedoch nicht jede Adressübersetzung einen solchen Lauf.

### 2.3 CPU-Cache und Datenlokalität
Ein Threadwechsel invalidiert den CPU-Cache nicht automatisch. Verwendet der nächste Thread andere Daten, können jedoch Konkurrenz um die Cache-Kapazität oder schlechtere Lokalität zu mehr Cache-Misses führen. Die Auswirkungen hängen von CPU, Thread-Platzierung, Datensätzen und Arbeitslast ab.

Kontextwechsel haben somit direkte Kosten, etwa für das Sichern und Wiederherstellen des Zustands, und können indirekte Kosten verursachen, wenn sich die Lokalität des Caches oder TLBs verschlechtert. Welche Kosten überwiegen, muss für die Zielumgebung und Arbeitslast gemessen werden.

## 3. Das C10K-Problem und die Grenzen von „Thread-per-Connection“

In der Anfangszeit der Verbreitung des Internets verwendeten Webserver (wie z. B. der frühe Apache) ein Modell namens **Thread-per-Connection**, bei dem **„für jede Netzwerkverbindung ein OS-Thread (oder Prozess) zugewiesen wurde“**.

Dieses Modell hatte den Vorteil, dass der Code sehr einfach war. Wenn eine Funktion aufgerufen wurde, um Daten aus dem Netzwerk zu lesen, blockierte (schlief) der Thread einfach so lange, bis die Daten eintrafen.

```c
// Pseudocode des Thread-per-Connection-Modells
void handle_connection(int socket) {
    char buffer[1024];
    // Dieser Thread wird vom Kernel blockiert (angehalten), bis Daten eintreffen
    int bytes = read(socket, buffer, 1024); 
    process_data(buffer, bytes);
    write(socket, response);
}
```

Mit steigender Zahl von Verbindungen kann ein OS-Thread pro Verbindung durch die Ressourcen für Stack-Adressraum, Scheduling und Synchronisierung begrenzt werden. Diese Entwurfsaufgabe, viele Verbindungen effizient zu verwalten, ist als **C10K-Problem** bekannt. Es gibt jedoch keine universelle Grenze, an der 10.000 Verbindungen zwangsläufig scheitern; das Ergebnis hängt von Betriebssystem, Konfiguration, Aktivität der Verbindungen und Speicherbedarf ab.

### Grund für die Grenze 1: Speichererschöpfung
OS-Threads benötigen üblicherweise virtuellen Adressraum für ihre Stacks und weitere Verwaltungsressourcen. Standardwerte hängen von Betriebssystem, Runtime und Konfiguration ab; reservierter virtueller Adressraum belegt nicht zwingend dauerhaft ebenso viel physisch residenten Speicher. Allein aus der Zahl der Verbindungen lässt sich kein Bedarf von zig GB ableiten: Der tatsächliche Stackverbrauch und die Konfiguration müssen geprüft werden.

### Grund für die Grenze 2: Ein Sturm von Kontextwechseln
Bei einer Arbeitslast, unter der viele Threads häufig ausführbar werden, können Scheduling, Wechsel und Datenlokalität die Leistung beeinflussen. Viele schlafende Threads, die auf I/O warten, bedeuten jedoch nicht automatisch, dass der größte Teil der CPU-Zeit für Wechsel verbraucht wird. Die tatsächlichen Engpässe sollten gemessen werden.

## 4. Ereignisgesteuerte Architektur und nicht-blockierendes I/O

Um das C10K-Problem zu lösen, tauchte ein Modell auf, das **ereignisgesteuerte Architektur (Event-Driven Architecture)** mit **nicht-blockierendem I/O** kombinierte. Nginx, Node.js, Redis und andere haben durch die Einführung dieser Architektur eine überragende Performance erzielt.

### 4.1 Nicht-blockierendes I/O
Wenn ein Socket im nicht-blockierenden Modus betrieben wird und die Daten noch nicht angekommen sind, blockiert der Kernel den Thread nicht, sondern gibt sofort einen Fehler (`EAGAIN` oder `EWOULDBLOCK`) zurück. Dadurch verbleibt der Thread nicht in einem Wartezustand und kann mit anderen Verarbeitungen fortfahren.

### 4.2 Ereignisbenachrichtigungsmechanismen auf Kernel-Ebene (epoll / kqueue)
Bei Zehntausenden von nicht-blockierenden Sockets der Reihe nach immer wieder zu fragen „Sind Daten angekommen?“ (Polling), ist jedoch äußerst ineffizient.

Daher stellten OS-Kernel fortschrittliche Systemaufrufe für das **I/O-Multiplexing** zur Verfügung.
- Linux: **`epoll`**
- BSD/macOS: **`kqueue`**
- Windows: **IOCP (I/O Completion Ports)**

Bei `select` und `poll` übergibt der Aufrufer bei jedem Aufruf die überwachte Menge von Deskriptoren und prüft die Ergebnisse; bei großen Mengen kann diese wiederholte Arbeit aufwendig sein. Linux-`epoll` verwaltet im Kernel eine Interessensliste und eine Liste bereiter Deskriptoren und meldet die bereiten FDs; dadurch eignet es sich für große überwachte Mengen. `epoll` pauschal als O(1) zu bezeichnen, ist ungenau: Die Kosten hängen von Operation, Registrierungen und Zahl der verarbeiteten Ereignisse ab.

### 4.3 Die Geburt der Event-Loop
Die Kombination aus Ereignisbenachrichtigungen und nicht-blockierendem I/O kann es ermöglichen, mit wenigen Threads viele Verbindungen zu verwalten. Eine Event-Loop wartet auf Benachrichtigungen und führt die entsprechenden Tasks aus. Die geeignete Threadzahl und Verbindungskapazität hängen von Arbeitslast und Runtime ab.

```mermaid
graph TD
    Start["Event-Loop starten"] --> Wait["Auf Ereignisse warten (z.B. mit epoll_wait(), an OS delegiert)"]
    Wait -- "Ereignis tritt auf (z.B. Socket-Empfang)" --> Dispatch["In Warteschlange für Callbacks oder Tasks einreihen"]
    Dispatch --> Execute["Aus der Warteschlange entnehmen und ausführen"]
    Execute -- "Nicht-blockierendes I/O auslösen" --> Start
```

Eine Event-Loop arbeitet mit den Benachrichtigungsmechanismen des Betriebssystems zusammen, um Ereignisse zu verarbeiten. Dadurch kann es unnötig werden, jeder Verbindung einen eigenen Thread zu widmen; Systemaufrufe, Scheduling und Kontextwechsel des Betriebssystems entfallen dadurch aber nicht. Ziel ist auch nicht, die CPU bis ans Limit auszulasten, sondern wartende Verbindungen mit weniger Ausführungsressourcen zu verwalten.

## 5. User-Space Coroutinen und async/await

Obwohl die ereignisgesteuerte Architektur in Bezug auf Performance die perfekte Lösung war, brachte sie den Programmierern großes Leid. Das ist die sogenannte **Callback Hell (Callback-Hölle)**.

Für jede I/O-Operation musste eine Callback-Funktion registriert werden, was den Ausführungsfluss des Codes zersplitterte und die Fehlerbehandlung sowie das komplexe Zustandsmanagement erheblich erschwerte.

### 5.1 Coroutinen und die Verlagerung des Kontextwechsels in den User-Space
Um diese Komplexität zu lösen und gleichzeitig die Leistung zu erhalten, verbreitete sich das Konzept der „**Coroutinen (Coroutines)**“ oder „**Green Threads**“. Goroutines in der Programmiersprache Go sind ein prominentes Beispiel dafür.

Diese sind „leichtgewichtige, im Userland (Programmseite) verwaltete Threads“, die auf den Kernel-Threads des Betriebssystems laufen.
Wenn eine Coroutine in einen I/O-Wartezustand gerät, gibt sie die Kontrolle nicht an den Kernel zurück (blockiert nicht), sondern der **Scheduler im User-Space (die Runtime)** sichert den Ausführungszustand dieser Coroutine und wechselt zu einer anderen Coroutine.

Go-Goroutines sind ein Beispiel dafür, wie eine Runtime viele logische Ausführungseinheiten auf eine kleinere Zahl von OS-Threads verteilen kann. Wie blockierendes I/O behandelt wird, hängt von Runtime und I/O-API ab: Die Runtime kann eine andere Einheit ausführen, ein OS-Thread kann blockieren oder Ereignisbenachrichtigung kann zum Einsatz kommen. Scheduling im User-Space kann in manchen Fällen einen Wechsel durch den Kernel-Scheduler vermeiden, aber nicht immer Systemaufrufe oder Kontextwechsel des OS. Die Kosten sollten für die konkrete Implementierung und Umgebung gemessen und nicht als feste Nanosekundenwerte angegeben werden.

### 5.2 async/await: Asynchrone Arbeit unterbrechen und fortsetzen
Zusätzlich haben viele moderne Sprachen (wie C#, JavaScript/TypeScript, Python, Rust usw.) `async` und `await` eingeführt, die diese asynchrone Verarbeitung als Sprachkonstrukte integrieren.

Die Syntax `async/await` erleichtert es, Unterbrechungs- und Fortsetzungspunkte im asynchronen Code auszudrücken. Compilertransformationen, Future-/Promise-Modelle und Runtime-Scheduling unterscheiden sich je nach Implementierung. Die Verwendung einer asynchronen Funktion garantiert für sich genommen weder eine bestimmte Event-Loop noch den Einsatz von `epoll`.

Ist das erwartete Future oder Promise noch nicht bereit, kann die asynchrone Funktion ausgesetzt werden und die Kontrolle an den Scheduler ihrer Runtime zurückgeben. Wie der Zustand gespeichert und der Abschluss von I/O gemeldet wird, hängt von Sprache und Runtime ab. In Rust plant der Executor bei einem `Pending`-Ergebnis von `poll` ein späteres erneutes Polling des Tasks ein. Ist das Future bereits bereit, muss `await` die Ausführung nicht unterbrechen.

```rust
// Konzeptuelles Rust-Async-Beispiel; ausführbarer Code benötigt passende Typen, Traits und einen Executor
async fn fetch_data() -> Result<Data, Error> {
    // Asynchrones Starten der Netzwerkverbindung
    let mut stream = TcpStream::connect("example.com").await?; 
    // Bei Pending kann die Funktion ausgesetzt werden; der Executor pollt sie später erneut.
    
    let mut buffer = Vec::new();
    // Dieses Beispiel nutzt eine asynchrone Lese-API; await allein garantiert nicht, dass jede API nicht-blockierend ist.
    stream.read_to_end(&mut buffer).await?;
    
    Ok(parse(buffer))
}
```

In Rust gibt eine `async fn` ein Future zurück; der Compiler erzeugt einen anonymen Typ, der dessen Zustand speichert. Die tatsächlichen Kosten hängen davon ab, wo das Future gespeichert wird, von Allokationsentscheidungen, dem Executor und der I/O-Implementierung. Dynamische Speicherallokation ist nicht immer ausgeschlossen oder minimal.

## 6. Herausforderungen asynchroner Verarbeitung: „Welche Farbe hat deine Funktion?“ (What Color is Your Function?)

`async/await` ist mächtig, aber kein Wundermittel. Das bekannteste architektonische Problem ist das sogenannte Problem der "eingefärbten Funktionen" (Function Coloring Problem).

In manchen Sprachen muss zum Warten auf eine asynchrone Operation auch die aufrufende Funktion asynchron sein (das Problem der Function Coloring); für den Übergang zu einer synchronen API kann eine ausdrückliche Brücke nötig sein, etwa das Starten eines Executors. Die konkreten Regeln und Lösungen hängen von Sprache und Runtime ab.

Bei einem kooperativ arbeitenden Executor kann CPU-intensive Arbeit, die lange nicht nachgibt, andere Tasks auf demselben Ausführungsthread verzögern. Man kann solche Arbeit in einen separaten Thread-Pool verschieben oder in Teile aufteilen, die regelmäßig nachgeben. Auch die Behandlung blockierenden I/O hängt vom Executor ab; dies ist keine universelle Regel für alle asynchronen Umgebungen.

## 7. Fazit

`async` / `await` ist eine von mehreren Möglichkeiten, Arbeit mit hoher Latenz zu strukturieren. Die Leistung hängt von Betriebssystem, Sprache, Runtime, I/O-Implementierung und Arbeitslast ab.

- In manchen Fällen, um Stack- und Scheduling-Ressourcen zu verringern, die bei einem OS-Thread pro Verbindung anfallen.
- Um schwindende **Speicherressourcen (Thread-Stacks)** zu schonen.
- Manche Runtimes nutzen Benachrichtigungsmechanismen des Betriebssystems wie **epoll/kqueue/IOCP**.
- Und um **Entwickler von der Komplexität** asynchroner Callbacks zu befreien.

`async/await` ist ein Entwurf, der I/O-Benachrichtigungen des Betriebssystems, Runtime-Scheduling und Sprachfunktionen kombiniert. Wer seine Mechanismen und Grenzen versteht und die Zielarbeitslast misst, kann ein passendes Nebenläufigkeitsmodell wählen.

## Referenzen

- [Linux-Manpages: epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Linux-Kernel-Dokumentation: Cache und TLB](https://www.kernel.org/doc/html/latest/core-api/cachetlb.html)
- [Linux-Kernel-Dokumentation: Page-Table-Isolation und PCID](https://www.kernel.org/doc/html/v5.18/x86/pti.html)
- [Rust-Referenz: await-Ausdrücke](https://doc.rust-lang.org/reference/expressions/await-expr.html)
- [Go: Effective Go, Goroutines](https://go.dev/doc/effective_go)

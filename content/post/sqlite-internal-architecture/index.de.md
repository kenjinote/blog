---
title: "Die interne Architektur von SQLite: Wie eine einzige Datei Transaktionen schützt"
description: "Eine praktische Erklärung, wie SQLite B-Tree, WAL und Sperren in einer einzigen Datei implementiert, um sichere Transaktionen zu realisieren."
date: 2026-09-25T16:11:50+09:00
slug: sqlite-internal-architecture
categories: ["technology", "engineering"]
tags: ["tech", "database", "sqlite", "architecture"]
image: eyecatch.jpg
---

## Einführung

In der modernen Softwareentwicklung sind Datenbanken unverzichtbar. Unter ihnen ist "SQLite" zweifellos eine der weltweit am häufigsten verwendeten Datenbank-Engines, die von Smartphone-Apps über eingebettete Systeme und Webbrowser bis hin zu kleinen Webservern reicht.

SQLite ist eine Bibliothek, die im Anwendungsprozess statt als separat verwalteter Datenbankserver läuft. Die Hauptdatenbank wird normalerweise in einer Datei gespeichert; während die Datenbank geöffnet ist, können jedoch Hilfsdateien wie ein Rollback-Journal oder eine WAL-Datei hinzukommen. Dieses Betriebsmodell unterscheidet sich von Client-Server-Systemen wie MySQL und PostgreSQL.

SQLite unterstützt ACID-Transaktionen und koordiniert gleichzeitige Verbindungen mit geeigneten Einstellungen und lokalen Dateisystemen. Die verfügbare Nebenläufigkeit und die Dauerhaftigkeit nach einem Stromausfall hängen vom Journalmodus, den Synchronisierungseinstellungen, dem VFS und dem Dateisystem ab.

In diesem Artikel werden wir tief in die interne Architektur von SQLite (B-Tree, WAL, Sperrmechanismen) eintauchen und aus einer praktischen Perspektive erklären, wie diese magische Funktionalität erreicht wird.

---

## 1. Die Magie der einzelnen Datei: Seiten und B-Tree-Architektur

Aus Sicht des Betriebssystems ist die Datendatei von SQLite nur eine einfache Binärdatei. Intern wird diese Datei jedoch von SQLite verwaltet, indem sie in Blöcke fester Größe (normalerweise 4 KB) unterteilt wird, die als "Seiten (Pages)" bezeichnet werden.

### Struktur der Seiten

Die gesamte Datei ist mit Seitennummern indiziert, die bei 1 beginnen. Seite 1 ist eine spezielle Seite und enthält die Datenbank-Header-Informationen (Version, Seitengröße, Kodierung usw.) sowie den Wurzelknoten der speziellen Tabelle (`sqlite_schema`), die die Schema-Informationen der Datenbank speichert.

Seiten erfüllen in der Datenbankdatei unterschiedliche Aufgaben, darunter:
- **B-Tree-Seiten**: Speichern Schlüssel und Datensätze von Tabellen oder Indizes.
- **Overflow-Seiten**: Speichern Teile großer Datensätze oder Schlüssel, die nicht auf eine B-Tree-Seite passen.
- **Freelist-Seiten**: Verwalten Seiten, die nach dem Löschen wiederverwendet werden können.
- **Pointer-Map-Seiten**: Verfolgen Seitenreferenzen für Funktionen rund um Auto-Vacuum.

### Datenmanagement mit B-Tree

SQLite verwendet seitenorientierte **B-Bäume** für Tabellen und Indizes. Bei einem Tabellen-B-Baum liegen Zeilendaten auf Blattseiten; innere Seiten enthalten Zeiger auf Kindseiten und ganzzahlige Schlüssel, die die Suche lenken. Bei einem Index-B-Baum liegen Schlüssel sowohl auf Blatt- als auch auf inneren Seiten.

```mermaid
graph TD
    Root["Wurzelseite (Page N)"] --> Internal1["Interne Seite (Page X)"]
    Root --> Internal2["Interne Seite (Page Y)"]
    Internal1 --> Leaf1["Blattseite (Daten 1-10)"]
    Internal1 --> Leaf2["Blattseite (Daten 11-20)"]
    Internal2 --> Leaf3["Blattseite (Daten 21-30)"]
    Internal2 --> Leaf4["Blattseite (Daten 31-40)"]
```

Da die Höhe eines B-Baums logarithmisch mit der Datenmenge wächst, kann die Suche auch bei großen Tabellen mit wenigen Seiten auskommen. Die tatsächliche Zahl der Festplattenzugriffe hängt von Baumhöhe, Cache, Seitengröße und Suchvorgang ab.

---

## 2. Der Mechanismus zum Schutz von Transaktionen: Vom Rollback-Journal zum WAL

Eine der wichtigsten Aufgaben einer Datenbank ist die "Ausfallsicherheit (Crash-Resilienz)". Es muss sichergestellt werden, dass die Daten nicht in einen inkonsistenten Zustand geraten, selbst wenn während des Schreibens von Daten ein Stromausfall oder ein Einfrieren des Betriebssystems auftritt.

SQLite bietet zwei Journalmodi: Rollback-Journaling und WAL. WAL wurde mit SQLite 3.7.0 eingeführt und verbessert die Nebenläufigkeit zwischen Lesern und Schreibern. Je nach Umgebung und Arbeitslast gelten dafür Einschränkungen und Abwägungen.

### Alte Methode: Rollback-Journal

Bei der Rollback-Journal-Methode wird vor dem Ändern von Daten der "Zustand vor der Änderung" der zu ändernden Seiten in eine separate Datei (Journaldatei) kopiert.
Wenn eine Transaktion fehlschlägt oder abstürzt, wird diese Journaldatei beim nächsten Start verwendet, um die Änderungen "rückgängig zu machen (Rollback)" und die Konsistenz wiederherzustellen.

Beim Rollback-Journaling können andere Verbindungen weiterlesen, während ein Schreiber eine RESERVED-Sperre hält. Um Änderungen in die Hauptdatei zu übernehmen, braucht der Schreiber eine EXCLUSIVE-Sperre, die den Zugriff anderer Verbindungen vorübergehend verhindert. Werden Seiten vor dem Commit aus dem Cache geschrieben, kann diese Sperre bis zum Commit bestehen bleiben.

### Neue Methode: WAL (Write-Ahead Logging)

Der mit SQLite 3.7.0 eingeführte WAL-Modus verbesserte die Nebenläufigkeit zwischen Lese- und Schreibvorgängen.

Im WAL-Modus werden geänderte Seiten nicht direkt in die ursprüngliche Datenbankdatei geschrieben, sondern an eine separate Hilfsdatei angehängt, deren Name normalerweise durch den Zusatz „-wal“ zum Datenbankdateinamen gebildet wird.

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant DB as db-Datei
    participant WAL as db-wal-Datei
    
    App->>WAL: Transaktion starten
    App->>WAL: Geänderte Seite anhängen (Write)
    Note over WAL: Daten existieren<br/>nur in WAL
    App->>WAL: Commit
    App->>DB: Lesen (Read)
    Note over App, DB: Neueste Daten werden<br/>aus WAL und DB abgerufen
```

**Vorteile von WAL:**
1. **Verbesserte Nebenläufigkeit**: Schreibvorgänge werden an die `-wal`-Datei angehängt, sodass ein Schreiber und mehrere Leser gleichzeitig arbeiten können. WAL erlaubt weiterhin nur einen Schreiber zur selben Zeit und erfordert normalerweise, dass sich alle Verbindungen auf demselben Host befinden, da gemeinsamer Speicher genutzt wird. Datenbanken auf Netzwerkdateisystemen sollten daher nicht im WAL-Modus betrieben werden.
2. **Schreibverhalten**: WAL-Schreibvorgänge sind überwiegend sequenzielle Anhänge und können bei manchen Arbeitslasten schneller sein als Rollback-Journaling. Die Leseleistung hängt ebenfalls von der WAL-Größe und den Checkpoints ab.

Ein „**Checkpoint**“ überträgt angesammelte WAL-Änderungen in die Hauptdatenbankdatei. Automatische Checkpoints laufen normalerweise, wenn die WAL 1.000 Seiten erreicht; Einstellungen oder explizite Checkpoints können den Zeitpunkt ändern. Lange Lesetransaktionen können einen Checkpoint aufhalten und dazu führen, dass die WAL groß bleibt.

---

## 3. Gleichzeitige Zugriffe steuern: Sperrmechanismen

Wenn mehrere Prozesse (oder Threads) gleichzeitig auf SQLite zugreifen, das aus einer einzigen Datei besteht, ist ein Sperrmechanismus (Locking) unerlässlich, um Datenkonflikte zu vermeiden.

### SQLite-Sperrzustände

Im Rollback-Journal-Modus verwendet die Betriebssystemsperre für die Hauptdatenbankdatei die folgenden fünf Zustände. Im WAL-Modus funktioniert die Nebenläufigkeitskontrolle anders.

1. **UNLOCKED (Nicht gesperrt)**: Der Zustand, in dem die Verbindung nicht auf die Datenbank zugreift.
2. **SHARED (Gemeinsame Sperre)**: Eine Sperre zum Lesen von Daten. Mehrere Verbindungen können gleichzeitig eine SHARED-Sperre erhalten (gleichzeitiges Lesen ist möglich).
3. **RESERVED (Reservierte Sperre)**: Eine Sperre, die erklärt, dass in Zukunft Daten geschrieben werden sollen. Es kann nur eine Verbindung in der gesamten Datenbank diese erhalten. In diesem Zustand können andere Verbindungen weiterhin SHARED-Sperren erhalten.
4. **PENDING (Ausstehende Sperre)**: Der Zustand, in dem Vorbereitungen für das Schreiben getroffen wurden und darauf gewartet wird, dass aktuell aktive SHARED-Sperren freigegeben werden. Der Erwerb neuer SHARED-Sperren wird blockiert.
5. **EXCLUSIVE (Exklusive Sperre)**: Die Sperre zur Durchführung des eigentlichen Schreibvorgangs. In diesem Zustand kann keine andere Verbindung lesen oder schreiben.

### Sperr-Eskalation

Bei einer standardmäßigen verzögerten Transaktion (DEFERRED) im Rollback-Journal-Modus erwirbt `BEGIN` allein noch keine Sperre. Der erste Lesezugriff erwirbt SHARED, der erste Schreibzugriff RESERVED. Wenn Seiten in die Hauptdatenbank geschrieben oder Änderungen festgeschrieben werden müssen, kann SQLite über PENDING eine EXCLUSIVE-Sperre benötigen. Bei einem Cache-Spill kann dies schon vor dem Commit geschehen. Diese fünf Zustände lassen sich nicht direkt auf den WAL-Modus übertragen.

- Die erste `SELECT`-Anweisung einer verzögerten Transaktion erwirbt im Rollback-Journal-Modus eine **SHARED**-Sperre.
- Die erste Schreibanweisung einer verzögerten Transaktion erwirbt im Rollback-Journal-Modus eine **RESERVED**-Sperre.
- Wenn Seiten in die Hauptdatenbankdatei geschrieben werden müssen, versucht SQLite über **PENDING** eine **EXCLUSIVE**-Sperre zu erwerben. Ein Cache-Spill kann dies vor dem Commit auslösen.

Wenn ein anderer Prozess eine SHARED-Sperre für lange Zeit hält, kann der Schreibprozess keine EXCLUSIVE-Sperre erhalten, und es tritt ein Fehler namens `SQLITE_BUSY` (Datenbank ist gesperrt) auf.

### Einstellung des Busy Timeout

In der Anwendungsentwicklung ist die einfachste und effektivste Methode zur Behandlung dieses `SQLITE_BUSY`-Fehlers die Einstellung eines **Timeouts (busy_timeout)**.

```sql
PRAGMA busy_timeout = 5000; -- 5000 Millisekunden (5 Sekunden) warten
```

Bei Sperrkonflikten, die vom Busy-Handler behandelt werden, wartet SQLite bis zum Ablauf des Timeouts und versucht es erneut. Bleibt der Konflikt bestehen, wird `SQLITE_BUSY` zurückgegeben; ein Timeout verhindert nicht alle Sperrfehler. Die Anwendung sollte festlegen, welche Vorgänge sicher wiederholt werden können.

---

## 4. Best Practices zur Maximierung der Leistung

Nachdem wir die interne Architektur von SQLite verstanden haben, stellen wir einige praktische Einstellungen (PRAGMA) vor, um die Leistung und Sicherheit der Anwendung zu maximieren.

### 1. Aktivierung des WAL-Modus
WAL kommt infrage, wenn mehrere Verbindungen gleichzeitig lesen und schreiben müssen. Es gelten Einschränkungen, darunter der Zugriff vom selben Host, und mehrere Schreiber können damit nicht gleichzeitig arbeiten.
```sql
PRAGMA journal_mode = WAL;
```

### 2. Optimierung des Synchronisationsmodus
Im WAL-Modus kann `NORMAL` die Schreibleistung verbessern, da nicht jede Transaktion synchronisiert wird. Die Datenbank bleibt konsistent, doch nach einem Betriebssystemabsturz oder Stromausfall können aktuelle Commits verloren gehen (geringere Dauerhaftigkeit). Vergleichen Sie dies mit `FULL` anhand der Anforderungen der Anwendung.
```sql
PRAGMA synchronous = NORMAL;
```

### 3. Erhöhung des Speicher-Caches
Begrenzen Sie den Seiten-Cache passend zur Arbeitslast und zum Speicherbudget. Ein verbreiteter vorgeschlagener Standardwert liegt bei etwa 2.000.000 Byte (ungefähr 2 MB), nicht bei einer festen Zahl von 2.000 Seiten. Eine `cache_size`-Einstellung gilt für die aktuelle Verbindung.
```sql
-- Ein negativer Wert gibt das Limit in KiB an. Das folgende Beispiel entspricht ungefähr 64 MiB.
PRAGMA cache_size = -65536; -- Ungefähres Limit für diese Verbindung
```

### 4. Schnelles Lesen durch mmap
Memory-mapped I/O (mmap) liest die Datenbank über den virtuellen Speicher des Betriebssystems. Die Wirkung hängt von Plattform und Arbeitslast ab und beschleunigt Lesezugriffe nicht immer. SQLite-Builds und Laufzeiteinstellungen begrenzen den möglichen Wert; messen Sie den Nutzen, bevor Sie mmap aktivieren.
```sql
PRAGMA mmap_size = 268435456; -- Beispiel: maximal 256 MiB, vorbehaltlich der Laufzeitgrenzen
```

---

## Fazit

Hinter dem äußerst einfachen Erscheinungsbild der "einzigen Datei" verbirgt SQLite eine ausgefeilte Datenstruktur mit B-Trees, ein fortschrittliches Transaktionsmanagement mit WAL und einen raffinierten Sperrmechanismus.

Die Aussage "Es ist zu leichtgewichtig, um für ernsthafte Zwecke verwendet zu werden" ist ein großes Missverständnis. Durch das richtige Verständnis seiner internen Architektur und die Anwendung geeigneter Einstellungen (wie die Aktivierung des WAL-Modus und die Einstellung von Timeouts) bietet SQLite eine erstaunliche Leistung und Stabilität.

Wenn Sie das nächste Mal eine Datenbank auswählen, kann SQLite für Anwendungen auf einem einzelnen Host oder für eingebettete Systeme eine sinnvolle Wahl sein.

## Referenzen

- [SQLite Database File Format](https://www.sqlite.org/fileformat.html)
- [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [File Locking And Concurrency](https://www.sqlite.org/lockingv3.html)
- [PRAGMA Statements](https://www.sqlite.org/pragma.html)
- [Memory-Mapped I/O](https://www.sqlite.org/mmap.html)

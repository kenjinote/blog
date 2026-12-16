---
title: "Warum alte Spielkonsolen in Software wiederauferstehen: Emulator-Architektur — Interpreter, JIT-Rekombilierung, Fastmem und Zyklusgenauigkeit"
description: "Ein Überblick über Konsolenemulation: von Interpretern und JIT-Rekompilierung bis zu Speicherabbildung und Chip-Synchronisation sowie den Zielkonflikten zwischen Genauigkeit, Kompatibilität und Leistung."
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-13"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informatik"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---

## 1. Vom Silizium zur Mathematik: universelle Turingmaschine und endliche Zustandsmodelle

Konsolen wie NES, SNES, PlayStation 2 und GameCube verbinden Prozessoren, Speicher und spezialisierte Geräte. Ein Emulator kann einen Teil ihres beobachtbaren Verhaltens auf einem anderen System nachbilden und dafür entwickelte Software ausführen. Kompatibilität, Timing und Genauigkeit hängen von Implementierung und Einstellungen ab.

### 1.1 Universelle Turingmaschine und Berechenbarkeit

Eine universelle Turingmaschine kann die Berechnung einer anderen Turingmaschine anhand ihrer Beschreibung und Eingabe simulieren. Alan Turing behandelte dieses Modell in seiner Arbeit [„On Computable Numbers, with an Application to the Entscheidungsproblem“](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf). Die Beziehung lässt sich schematisch so schreiben:

$$U(\langle M \rangle, x) = M(x)$$

Das ist eine theoretische Möglichkeit, kein Beweis dafür, dass ein konkreter Emulator alle relevanten Hardwareeigenschaften korrekt modelliert oder eine Echtzeitfrist einhält. Das muss durch Analyse, Messungen und Tests überprüft werden.

### 1.2 Digitale Schaltungen als endliche Zustandsmaschinen

Auf einer abstrakten Ebene lassen sich Register und synchrone Logik als diskrete Zustände, Eingaben sowie Übergangs- und Ausgaberegeln beschreiben. Sei $S_t$ der Systemzustand zum Zeitpunkt $t$ und $I_t$ die Eingabe. Dann kann man den Zustandsübergang und die Ausgabe so ausdrücken:

$$S_{t+1} = \delta(S_t, I_t)$$
$$O_t = \lambda(S_t, I_t)$$

Dieses Modell beschreibt logische Abläufe. Es bedeutet nicht, dass ein Emulator elektrische Effekte, Verzögerungen oder jedes physische Verhalten der Hardware reproduziert.

### 1.3 Emulation und Echtzeitfristen

Als grobe Größenordnung: Der NTSC-Mastertakt des SNES beträgt nominal etwa $21{,}477272\,\text{MHz}$. Eine vereinfachte Rechnung mit 262 Zeilen und 1364 Mastertakten pro Zeile ergibt ungefähr 60,1 Bilder pro Sekunde oder 16,64 ms pro Bild. Zeilenlänge, Bildmodus, DMA und unabhängige Gerätetakte führen zu Abweichungen; die Rechnung gilt nicht exakt für jedes Bild. Damit Audio und Video flüssig bleiben, muss der Emulator seinen Zustand rechtzeitig aktualisieren. Pufferung, Planung und Hostleistung spielen ebenfalls eine Rolle.

---

## 2. Grundlagen der CPU-Emulation: Switch-Interpreter und Threaded Code

### 2.1 Klassischer Fetch-Decode-Execute-Interpreter

Ein Interpreter kann eine Gastinstruktion abrufen, ihren Opcode dekodieren und den passenden Handler in einer `while`-Schleife mit `switch` ausführen. Das folgende Beispiel ist verkürzt; es lässt die meisten Instruktionen, Ausnahmen und detaillierte Bustaktung weg.

```c
void cpu_run_timeslice(CPUState *cpu) {
    while (cpu->cycles_remaining > 0) {
        uint8_t opcode = bus_read8(cpu, cpu->pc++);
        switch (opcode) {
        case 0xA9: /* LDA #imm: Sofortwert laden */
            cpu->a = bus_read8(cpu, cpu->pc++);
            cpu->flag_z = (cpu->a == 0);
            cpu->flag_n = (cpu->a & 0x80) != 0;
            cpu->cycles_remaining -= 2;
            break;
        case 0x4C: /* JMP abs: absoluter Sprung */
            cpu->pc = bus_read16(cpu, cpu->pc);
            cpu->cycles_remaining -= 3;
            break;
        default:
            cpu_raise_illegal_opcode(cpu, opcode);
            return;
        }
    }
}
```

Ein Switch-Interpreter ist meist einfach zu implementieren und zu debuggen. Ein Compiler kann ein dichtes `switch` als Sprungtabelle mit indirektem Sprung übersetzen; der erzeugte Code hängt jedoch von Compiler, Optionen und Fällen ab. Die Kosten eines Fehlers in der Sprungvorhersage hängen vom Hostprozessor und dem Gastprogramm ab. Eine feste Strafzahl pro Instruktion gibt es nicht.

### 2.2 Vorhersage indirekter Sprünge

Ein indirekter Sprung kann zu verschiedenen Instruktions-Handlern führen. Wie gut der Prozessor das Ziel vorhersagt, hängt von seiner Architektur, dem erzeugten Code und dem ausgeführten Programm ab. Eine Fehlvorhersage vergeudet einen Teil spekulativer Arbeit; Häufigkeit und Kosten müssen für die jeweilige Kombination gemessen werden.

### 2.3 Direct Threaded Code und Tail-Call-Interpreter

GCC und Clang bieten Erweiterungen wie „Labels as Values“ (`&&label` und `goto *expr`). Damit kann ein Handler direkt zum nächsten Handler springen, statt zum Anfang einer `switch`-Schleife zurückzukehren. Der Effekt hängt davon ab, ob der Compiler getrennte Dispatch-Stellen beibehält oder zusammenführt. Das folgende Beispiel ist schematisch und lässt die vollständige Opcode-Tabelle und Fehlerbehandlung aus.

```c
/* Schematisches Beispiel für GCC/Clang; nicht alle Handler sind enthalten. */
void cpu_run_threaded(CPUState *cpu) {
    static const void *dispatch[256] = {
        [0xA9] = &&op_lda, [0x4C] = &&op_jmp
    };
#define DISPATCH() do { \
    if (cpu->cycles_remaining <= 0) return; \
    uint8_t op = bus_read8(cpu, cpu->pc++); \
    goto *dispatch[op]; \
} while (0)
    DISPATCH();
op_lda:
    cpu->a = bus_read8(cpu, cpu->pc++);
    cpu->cycles_remaining -= 2;
    DISPATCH();
op_jmp:
    cpu->pc = bus_read16(cpu, cpu->pc);
    cpu->cycles_remaining -= 3;
    DISPATCH();
}
```

Auch ein Threaded Interpreter ruft jede Gastinstruktion ab und dekodiert sie. Ein JIT kann übersetzte Blöcke wiederverwenden, bringt aber Kosten für Übersetzung, Code-Cache und Invalidierung mit sich. Eine Tail-Call-Variante ist ebenfalls möglich; sie hängt von Compiler und Funktionssignaturen ab und garantiert keine höhere Leistung. Messungen zu Interpreter und Sprungvorhersage finden sich bei [Ertl und Gregg](https://jilp.org/vol5/v5paper12.pdf).

---

## 3. Dynamische Binärübersetzung (DBT / JIT Dynarec)

Emulatoren und Übersetzungssysteme nutzen dynamische Binärübersetzung, um Gastcode auf einem Host mit anderer Instruktionsarchitektur auszuführen. Die Verfahren werden auch dynamische Rekompilierung, Dynarec oder Just-in-Time-Kompilierung genannt. Projekte können JIT und Interpretation kombinieren.

### 3.1 Ablauf einer JIT-Rekompilierung

Erreicht der Gastprogrammzähler einen noch nicht übersetzten Block, kann ein JIT ihn übersetzen und den erzeugten Hostcode im Cache ablegen. Solange der Block gültig bleibt, lässt er sich erneut verwenden. Das folgende Diagramm zeigt einen verbreiteten, vereinfachten Ablauf.

```mermaid
flowchart TD
    A["Gastprogrammzähler"] --> B{"Gültiger Block im JIT-Cache?"}
    B -- "Ja" --> C["Übersetzten Hostcode ausführen"]
    B -- "Nein" --> D["Gastinstruktionen dekodieren und Block bilden"]
    D --> E["Operationen in eine Zwischenrepräsentation überführen"]
    E --> F["Unter Beachtung der Gastsemantik optimieren"]
    F --> G["Hostinstruktionen auswählen und Register zuweisen"]
    G --> H["Übersetzten Code erzeugen und speichern"]
    H --> C
    C --> I["Zyklen, Ereignisse und Interrupts aktualisieren"]
```

### 3.2 Basisblöcke und SSA-Zwischenrepräsentation

Ein JIT kann Gastinstruktionen zunächst in eine Zwischenrepräsentation überführen, bevor es Hostcode erzeugt. Die statische Einzelzuweisung (SSA) erleichtert Abhängigkeitsanalysen und bestimmte Optimierungen. Implizite Gastprozessor-Effekte wie Flags und Speicherzugriffe müssen erhalten bleiben, wenn sie beobachtbar sind.

### 3.3 Eliminierung nicht mehr benötigter Flags

Wenn eine Instruktion Flags setzt, die vor dem nächsten Lesen überschrieben werden, kann ein JIT Teile der Berechnung weglassen. Wie viel sich entfernen lässt, hängt von Instruktionsfolge und Implementierung ab; einen allgemeinen Prozentwert gibt es nicht. In diesem schematischen Beispiel sind die Flags der ersten beiden Operationen ungenutzt, und der Sprung prüft nur, ob das letzte Ergebnis null ist.

```nasm
; Schematische Folge von Gastinstruktionen
ADDS r0, r1, #4      ; Flags werden vor dem Lesen überschrieben
ADDS r2, r3, r0      ; Auch diese Flags werden überschrieben
SUBS r4, r2, #1      ; Der folgende Sprung prüft nur Z
BNE  loop_target
```

```c
/* Pseudocode: vor und nach einer Liveness-Analyse */
r0 = add_with_flags(r1, 4, &flags);  /* Flags in diesem Beispiel nicht benötigt */
r2 = add_with_flags(r3, r0, &flags);
r4 = sub_with_flags(r2, 1, &flags);
if (!flags.z) goto loop_target;

/* Mögliche vereinfachte Form; der echte Code hängt vom Backend ab. */
r0 = r1 + 4;
r2 = r3 + r0;
r4 = r2 - 1;
if (r4 != 0) goto loop_target;
```

### 3.4 Registerzuweisung und Block-Chaining

Ein JIT-Backend kann häufig verwendete Gastwerte während eines übersetzten Blocks in Hostregistern halten. Wenn die Register nicht ausreichen oder Werte außerhalb des Blocks gebraucht werden, können Werte in den Speicher ausgelagert werden. Registerzuweisung, Aufrufkonvention und Blockverknüpfung hängen von Gast- und Hostarchitektur sowie vom JIT ab.

Manche JITs verknüpfen übersetzte Blöcke, damit ein bekannter Nachfolger ohne Rückkehr zu einem zentralen Dispatcher erreicht werden kann. Dynamische Sprungziele können weiterhin eine Suche benötigen. Verknüpfungen müssen mit Codeänderungen, Ereignissen und Interrupts abgestimmt werden.

### 3.5 Selbstmodifizierender Code und Cache-Kohärenz

Ändert Gastsoftware bereits übersetzte Instruktionen, muss der Emulator betroffene Blöcke erkennen und invalidieren oder aktualisieren. Dafür kommen beobachtete Schreibzugriffe, Gastbefehle zur Cacheverwaltung, Speicherschutz oder Prüfungen des übersetzten Codes infrage. Ein Projekt kann mehrere Ansätze kombinieren; der passende Mechanismus hängt von den Gast-Cache-Regeln, dem Hostsystem und dem JIT-Design ab.

---

## 4. Speichersysteme und Fastmem

### 4.1 Speicherkarten und Memory-Mapped I/O

Der Adressraum einer Konsole kann RAM, Spiegelbereiche, ROM und Memory-Mapped-I/O-Register (MMIO) enthalten. Ein Schreibzugriff auf ein MMIO-Register kann beispielsweise DMA starten oder ein Gerät umkonfigurieren, statt ein Byte im RAM abzulegen. Das folgende Beispiel zeigt eine vereinfachte Verteilung; konkrete Adressbereiche und Fehlerregeln unterscheiden sich je nach System.

```c
void bus_write32(System *sys, uint32_t addr, uint32_t value) {
    if (addr < RAM_END) {
        ram_write32(sys, addr, value);
    } else if (is_mmio(addr)) {
        mmio_dispatch_write(sys, addr, value);
    } else if (is_read_only_rom(addr)) {
        return; /* Beispielhafte ROM-Regel */
    } else {
        cpu_raise_bus_error(sys->cpu, addr);
    }
}
```

Softwareprüfungen können zusätzliche Arbeit verursachen. Die Kosten hängen von Adresskarte, Zugriffsmuster, Host und Implementierung ab; nicht jede Leistungsoptimierung betrifft nur arithmetische Operationen.

### 4.2 Fastmem

Einige Emulatoren nutzen den virtuellen Speicher des Hosts, um bestimmte RAM-Zugriffe zu verkürzen. Fastmem hat keine einheitliche Implementierung und setzt nicht immer einen zusammenhängenden 4-GB-Bereich voraus. Größe und Anordnung der Bereiche sowie Aliase, Schutzmechanismen und MMIO-Behandlung unterscheiden sich je nach Projekt und Plattform.

Ein vereinfachter JIT-Zugriff auf abgebildetes RAM könnte so aussehen; dies ist kein universelles Verfahren:

```nasm
; Basis und Gastadresse hängen von der jeweiligen Abbildung ab
mov eax, dword ptr [rbx + rdi]   ; schematischer schneller RAM-Pfad
```

Fastmem kann einige Softwareprüfungen reduzieren. Speicherzugriffe und Sonderfälle wie MMIO, nicht abgebildete Bereiche und Schutzverletzungen benötigen weiterhin passende Behandlung.

---

## 5. Nebenläufigkeit, Timing und Zyklusgenauigkeit

In einem [Ars-Technica-Beitrag von 2011](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/) berichtete Near, der Entwickler von bsnes, dass seine damals auf Genauigkeit ausgelegte Version je nach Spiel etwa 2–3 GHz Hostleistung benötigte. Das ist eine Beobachtung zu einer bestimmten Implementierung, Arbeitslast und Zeit, kein allgemeiner Mindestwert.

### 5.1 Geräte und Taktbereiche des SNES

Das SNES besitzt mehrere Geräte und Taktbereiche. Der NTSC-Mastertakt liegt nominal bei etwa $21{,}477272\,\text{MHz}$. Ricoh-5A22-CPU, DMA/HDMA-Controller und zwei PPUs beeinflussen Bus- und Bildausgabe. Das Audiosystem SPC700/S-DSP verwendet eine unabhängige Taktquelle; manche Module enthalten Zusatzchips wie SA-1 oder Super FX. Eine einzelne CPU-Frequenz beschreibt daher nicht das gesamte Timing. Siehe die [Timing-Notizen von SNESdev](https://snes.nesdev.org/wiki/Timing).

### 5.2 Rastereffekte und Scanline-Rendering

Viele NTSC-SNES-Zeilen umfassen 1364 Mastertakte, aber es gibt Ausnahmen. Ein Scanline-Renderer kann die CPU über eine Zeile ausführen und die Zeile anschließend in einem Schritt zeichnen. Ändert sich ein Register zwischenzeitlich und kehrt vor dem Rendern zu seinem alten Wert zurück, kann der Zwischeneffekt verloren gehen.

Ein dokumentiertes Beispiel ist [Air Strike Patrol](https://archive.ares-emu.net/near.sh/articles/emulation/state-of-emulation-iii.html): Zeitlich abgestimmte Interrupts ändern über mehrere Zeilen kurzzeitig das Helligkeitsregister, um den Schatten des Flugzeugs darzustellen. Zeichnet ein Emulator nur einmal am Zeilenende, kann er diese Änderung übersehen. Die folgende Grafik ist schematisch und legt keine exakten Takte oder Pixel fest.

```mermaid
flowchart TD
    subgraph Coarse["Scanline-Batching: Näherung"]
        A["CPU läuft, während sich die Helligkeit kurz ändert"] --> B["PPU zeichnet am Ende mit dem sichtbaren Zustand"]
        B --> C["Zwischeneffekt kann fehlen"]
    end
    subgraph Fine["Feinere Gerätesynchronisierung"]
        D["CPU schreibt in ein Bildschirmregister"] --> E["Emulator synchronisiert ausstehende PPU-Arbeit"]
        E --> F["Emulation wird mit dem neuen Wert fortgesetzt"]
    end
```

### 5.3 Synchronisierung mit Ereignissen und Coroutinen

CPU-, PPU-, DMA- und Audiomodelle lassen sich etwa mit Ereignisplanung oder kooperativen Coroutinen wie [libco](https://bsnes.org/articles/cooperative-threading) koordinieren. Der Scheduler kann ein Gerät dann weiterlaufen lassen, wenn es mit einem anderen synchronisiert werden muss. Granularität, Wechselkosten und erreichbare Genauigkeit hängen von der Implementierung ab. Unabhängige Taktbereiche, etwa beim SNES-Audio, benötigen ebenfalls ein Modell ihrer Taktverhältnisse und Synchronisierungspunkte.

Die folgenden Ansätze unterscheiden sich in ihren typischen Eigenschaften; weder Leistung noch Genauigkeit folgen allein aus dem Namen einer Technik:

| Bereich | Technik | Grundidee | Zu beachten |
| :--- | :--- | :--- | :--- |
| CPU-Ausführung | Switch-Interpreter | Instruktionen in einer Schleife abrufen, dekodieren und ausführen | Einfacher Aufbau; Timing hängt vom Modell ab |
| CPU-Ausführung | Threaded Code / Tail Call | Vom Opcode-Handler zum nächsten Handler dispatchen | Effekt hängt von Compiler, Host und Arbeitslast ab |
| CPU-Ausführung | JIT / Dynarec | Gastblöcke übersetzen und Hostcode wiederverwenden | Backend, Cache, Invalidierung und Ereignisse nötig |
| CPU / Betriebssystem | HLE | Teile von BIOS-, OS- oder DSP-Aufgaben durch Hostcode ersetzen | Kann vom Verhalten auf niedriger Ebene abweichen |
| Speicher | Software-Bus-Dispatch | Zugriffe an RAM, ROM oder MMIO weiterleiten | Kosten und Genauigkeit hängen von Karte und Implementierung ab |
| Speicher | Fastmem | Host-Virtualspeicher für bestimmte Zugriffspfade nutzen | MMIO, Schutz und Ausnahmen benötigen Sonderbehandlung |
| Gerätesynchronisierung | Scanline-Batching | CPU- und PPU-Arbeit in Abschnitten bündeln | Änderungen innerhalb einer Zeile können verloren gehen |
| Gerätesynchronisierung | Ereignis- / feingranulare Synchronisierung | Geräte an gewählten Takten oder Ereignissen fortschalten | Kann feinere Interaktionen abbilden; Kosten und Genauigkeit hängen vom Modell ab |

---

## 6. Gleitkomma, Run-Ahead, FPGA und digitale Bewahrung

### 6.1 Abweichendes Gleitkomma-Verhalten der PlayStation 2

Emotion Engine und Vektoreinheiten VU0/VU1 verhalten sich bei Gleitkommaformaten und Instruktionen nicht in allen Punkten wie IEEE 754. Bitmuster, die IEEE 754 für `Inf` und `NaN` verwendet, können in PS2-Einheiten anders interpretiert werden. Überlauf, nicht normalisierte Werte und Rundung hängen von Einheit und Instruktion ab. Siehe die [PS2-Technikreferenz](https://israpps.github.io/ps2tek/) und die [Implementierung und Einstellungen von PCSX2](https://github.com/PCSX2/pcsx2/blob/master/pcsx2/Config.h).

Ein Emulator muss das Verhalten der Gastinstruktion berücksichtigen, wenn er sie auf Hostoperationen abbildet. Dieselbe Eingabe kann auf dem Host ein anderes Ergebnis liefern. PCSX2 bietet Einstellungen und spielbezogene Kompatibilitätskorrekturen; daraus folgt nicht, dass jede Operation denselben Ausführungspfad nutzt.

### 6.2 Run-Ahead und interne Eingabeverzögerung

Manche Spiele zeigen eine Eingabe erst ein oder mehrere Bilder nach dem Einlesen an. Run-Ahead verwendet gespeicherte Zustände und eine konfigurierbare Vorwärtssimulation, um einen Teil dieser spielinternen Verzögerung auszugleichen. Dabei steigt die Hostlast; die Wirkung hängt vom Spiel und der Einstellung ab. Eine geringere Verzögerung vom Controller bis zum Bildschirm als auf der Originalkonsole ist nicht garantiert. Siehe die [Run-Ahead-Dokumentation von Libretro](https://docs.libretro.com/guides/runahead/).

Ein vereinfachtes Beispiel mit zwei Bildern interner Verzögerung lässt sich so ausdrücken:

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

Zwischenbilder werden bei diesem Schema verworfen. Wie Zustände und Ausgabe tatsächlich behandelt werden, hängt von der Implementierung ab.

### 6.3 FPGA und Software-Emulation

Ein FPGA enthält konfigurierbare Logikblöcke und Verbindungen; ein Kern kann in Verilog oder VHDL beschrieben werden. Die FPGA-Implementierung stimmt nicht automatisch mit dem Original überein. Sowohl FPGA-Designs als auch Softwareemulatoren hängen von den zugrunde liegenden Modellen, Messungen und Validierungen ab.

### 6.4 Digitale Bewahrung

Hardwaredokumentation, geprüfte Softwareabbilder, Rechteinformationen und nutzbare Lesegeräte helfen, digitales Kulturerbe zu erhalten. Speichermedien und elektronische Bauteile können auf unterschiedliche Weise ausfallen. Ein Emulator kann manche Programme auf anderen Systemen nutzbar machen; Quellcode allein bewahrt jedoch nicht jedes Verhalten der Hardware.

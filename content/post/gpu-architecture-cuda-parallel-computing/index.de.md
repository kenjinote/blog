---
title: "Massiv parallele GPU-Architektur und CUDA: SIMT, Warps und Tensor Cores"
description: "Wie SMs, Warp-Scheduling, Tensor Cores und Shared Memory parallele Berechnungen auf GPUs unterstützen."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# Massiv parallele GPU-Architektur und CUDA: SIMT, Warps und Tensor Cores

Die grundlegende Technologie, die die moderne fortgeschrittene Computerwissenschaft, künstliche Intelligenz, Deep Learning und hochauflösende Computergrafik unterstützt, ist die GPU (Graphics Processing Unit). In diesem Artikel werden wir tief in die physikalischen und Hardware-Aspekte der GPU-Architektur und der darauf basierenden parallelen Berechnungsplattform CUDA (Compute Unified Device Architecture) eintauchen. Anstatt nur Programmiersyntax zu behandeln, werden wir gründlich analysieren, "warum die Hardware so entworfen ist" und "wie sie extremen Berechnungsdurchsatz erreicht", und zwar aus der Perspektive von Streaming Multiprocessors (SM), dem SIMT-Ausführungsmodell, Warp-Scheduling, Tensor-Cores und der Speicherhierarchie.

## Kapitel 1: Der Wendepunkt in der Designphilosophie von CPUs und GPUs

### 1.1 Streben nach niedriger Latenz vs. Streben nach hohem Durchsatz
CPUs und GPUs werden häufig mit unterschiedlichen Schwerpunkten zwischen Latenz und Durchsatz entwickelt. CPUs bieten oft eine starke Leistung pro Thread bei allgemeinen Aufgaben, während GPUs auf hohen Durchsatz zielen, wenn sich viele Operationen parallel ausführen lassen. Das sind allgemeine Tendenzen; die konkrete Auslegung hängt von Architektur, Produkt und Arbeitslast ab.

CPUs können Sprungvorhersage, Out-of-Order-Ausführung und Caches einsetzen, um Auswirkungen von Abhängigkeiten und Speicherwartezeiten zu verringern. Größe und Umsetzung dieser Ressourcen unterscheiden sich jedoch je nach Produkt und garantieren nicht für jede Aufgabe eine höhere Leistung pro Thread.

Grafikverarbeitung, darunter das Anwenden von Shading-Operationen auf viele Elemente, hat die Entwicklung von GPUs historisch mit vorangetrieben. Moderne GPUs verfügen ebenfalls über Caches und Steuerschaltungen. Je nach Auslegungsziel balancieren sie diese Ressourcen mit Ressourcen für parallele Ausführung; sie bestehen nicht nur aus einfachen Recheneinheiten.
### 1.2 Verteilungsverhältnis von Cache, Steuerschaltungen und ALUs auf der Chipfläche
Wie die begrenzte Fläche (das Transistorbudget) des Silizium-Dies (Halbleiterchips) verteilt wird, bestimmt den Unterschied in der Architektur der beiden.

- **CPU-Die-Flächenaufteilung**: Der Flächenanteil von Cache und Steuerlogik unterscheidet sich je nach CPU. Die pauschale Aussage, diese Strukturen belegten bei jeder CPU mehr als die Hälfte des Dies, ist nicht belegt.
- **GPU-Die-Flächenaufteilung**: GPUs widmen den parallelen Recheneinheiten in ihren SMs viel Fläche, enthalten aber auch Cache und Steuerlogik. Die Anteile variieren nach Produkt und Generation; der größte Teil des Dies besteht daher nicht allgemein aus CUDA-Kernen. NVIDIA beschreibt GPUs als Aufbau aus SMs, L2-Cache und Speicher mit hoher Bandbreite ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPUs verbergen Speicherlatenz nicht dadurch, dass sie auf Caches verzichten. Sie nutzen eine Speicherhierarchie mit Caches und können während des Wartens eines Warps Befehle anderer ausführbarer Warps ausgeben. Wie viel Latenz verborgen wird, hängt von residenten ausführbaren Warps und Befehlsabhängigkeiten ab; die Occupancy allein bestimmt die Leistung nicht. Siehe den [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Kapitel 2: Die Essenz des SIMT-Ausführungsmodells

### 2.1 Der Unterschied zwischen SIMD und SIMT
Als Klassifizierung für Parallelverarbeitung gibt es die Flynn'sche Taxonomie (Flynn's taxonomy), aber das GPU-Ausführungsmodell wird oft mit SIMD (Single Instruction, Multiple Data) verglichen. Vektorerweiterungsbefehle von CPUs (wie AVX) sind reines SIMD und verarbeiten mehrere Daten (z. B. acht 32-Bit-Fließkommazahlen, die in einem 256-Bit-breiten Register gespeichert sind) gleichzeitig mit einer einzigen Anweisung. Bei SIMD ist es sehr schwierig, unterschiedliche Verzweigungen (if-else) für jedes Datenelement durchzuführen. [Intel-Vektorisierungsleitfaden](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Andererseits wird das von NVIDIA vorgeschlagene CUDA-Ausführungsmodell als **SIMT (Single Instruction, Multiple Threads)** bezeichnet. Bei SIMT bilden mehrere unabhängige "Threads" eine Gruppe (einen "Warp", der später beschrieben wird) und teilen sich dieselbe Anweisung, um sie auszuführen. Im Gegensatz zu SIMD hat jedoch jeder Thread in SIMT **einen unabhängigen Registerstatus und einen Anweisungsadresszähler (im Programmiermodell)**. Dies ermöglicht es Programmierern, Code so zu schreiben, als ob jeder Thread unabhängig arbeiten würde. Dies beschreibt das Programmiermodell; Details der physischen Ausführung können je nach GPU-Architektur variieren. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 Der "Warp" in 32-Thread-Einheiten
Eine GPU organisiert die Ausführung in Warps mit 32 Threads. Der Warp-Scheduler wählt einen ausführbaren Warp aus und gibt eine gemeinsame Anweisung an dessen aktive Lanes aus. Jede Lane verarbeitet eigene Daten; die physische Ausführungsbreite und Parallelität hängen jedoch von der Architektur ab.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Die physische Strafe von Warp-Divergenz

Im CUDA-SIMT-Modell wird eine gemeinsame Instruktion an die aktiven Lanes eines Warps ausgegeben. Wenn Lanes eines Warps unterschiedliche Verzweigungspfade nehmen, werden die Instruktionen jedes erforderlichen Pfads mit den zugehörigen aktiven Lanes ausgeführt; die übrigen Lanes sind inaktiv. Ein Compiler kann eine bedingte Verzweigung auch in prädizierte Instruktionen umwandeln. Die erzeugte Instruktionsfolge hängt daher vom Code und von der Architektur ab.

Divergenz kann die Lane-Auslastung senken oder die Zahl ausgeführter Instruktionen erhöhen. Die Auswirkung hängt von Pfadlänge, teilnehmenden Threads und den erzeugten Instruktionen ab; 32 mögliche Pfade machen nicht zwangsläufig den gesamten Kernel 32-mal langsamer. Prüfen Sie die Auswirkung durch Profiling, bevor Sie optimieren. Siehe den [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Kapitel 3: Hardware-Anatomie des Streaming Multiprocessors (SM)

Die GPU ist als Ansammlung zahlreicher **Streaming Multiprocessors (SM)** aufgebaut. Der SM ist die wahre Berechnungsmaschine der GPU. In der neuesten Architektur (z.B. Hopper H100) sind über 100 SMs auf einem einzigen GPU-Die untergebracht. Das NVIDIA-H100-Architektur-Whitepaper nennt 132 SMs für H100 SXM5 und 114 SMs für H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Die Pipeline-Struktur im Inneren des SM
Zahl und Aufbau der SM-Unterpartitionen unterscheiden sich je nach GPU-Architektur. Warp-Scheduler und Dispatch-Einheiten geben Warp-Befehle an die Ausführungseinheiten weiter.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp-Scheduler (Warp Scheduler)**: Wählt einen Warp aus, dessen nächste Instruktion ausführbar ist, und gibt diese Instruktion aus. Der Ausführungskontext eines Warps bleibt während seiner Lebensdauer auf dem SM; beim Wechsel zwischen Warps ist daher kein Sichern des Kontexts im Speicher nötig. Ein anderer ausführbarer Warp kann helfen, Wartezeiten zu verbergen; ob das gelingt, hängt jedoch von ausführbaren Warps und Instruktionsabhängigkeiten ab ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Dispatch-Einheit (Dispatch Unit)**: Gibt Befehle an den geplanten Warp aus.
- **CUDA-Core (INT32 / FP32 / FP64 ALU)**: Die Einheit, die tatsächliche Ganzzahl- oder Fließkommaberechnungen durchführt.
- **Load/Store-Einheit (LD/ST Unit)**: Zuständig für das Lesen und Schreiben in den Speicher.
- **Special Function Unit (SFU)**: Spezielle Hardware zur schnellen Berechnung transzendenter Funktionen wie Sinus, Kosinus, Exponentialfunktionen und Kehrwerten.

Pipelineaufbau und Befehlslatenz hängen von GPU-Architektur und Befehlstyp ab. NVIDIA veröffentlicht den Rechendurchsatz nach Compute Capability. Befehle anderer ausführbarer Warps können helfen, Latenz zu überdecken, garantieren aber keine stets volle Pipeline. Siehe den [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 Riesige Registerdatei und Registerdruck
Jedes SM verfügt über eine Registerdatei für threadlokale Werte. Ihre Kapazität variiert je nach GPU-Architektur und ist eine endliche Ressource, die sich die auf dem SM residenten Threads teilen. Der Compiler legt den Registerbedarf pro Thread fest; dieser beeinflusst, wie viele Blöcke und Warps gleichzeitig resident sein können.

Der Ausführungskontext eines Warps, einschließlich Programmzählern und Registern, bleibt während seiner Lebensdauer auf dem SM. Beim Wechsel zwischen Warps muss dieser Zustand daher nicht in den Speicher gesichert und von dort wiederhergestellt werden. Ein höherer Registerbedarf pro Thread kann die Zahl gleichzeitig residenter Warps verringern. Übersteigt der Bedarf die verfügbare Zuteilung, kann der Compiler Werte in den lokalen Speicher auslagern. Der zusätzliche Speicherverkehr kann die Leistung beeinträchtigen.
„Lokal“ bezeichnet hier den logischen Gültigkeitsbereich pro Thread, nicht einen physischen Speicherplatz im SM: Der lokale Speicher liegt physisch im Gerätespeicher. Die Zugriffskosten hängen vom Zugriffsmuster und vom Caching ab. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)
### 3.3 Gemeinsam genutzter Speicher (Shared Memory) und Bankkonflikte
Shared Memory ist vom Programm verwalteter On-Chip-Speicher zum Austausch und zur Wiederverwendung von Daten innerhalb eines Thread-Blocks (und in unterstützten Konfigurationen innerhalb eines Clusters). Bei unterstützten GPUs greifen L1 und Shared Memory auf eine gemeinsame Unified-Data-Cache-Ressource zu; Zuteilung und Aufteilung hängen von Architektur und Kernel-Einstellungen ab.

Die physische Struktur des Shared Memory ist in mehrere unabhängige Module (normalerweise 32) unterteilt, die **Speicherbanken (Memory Banks)** genannt werden. Aufeinanderfolgende 32-Bit-Adressen werden verschachtelt (interleaved) auf verschiedene Banken verteilt.

Wenn Warp-Zugriffe auf verschiedene Speicherbänke abgebildet werden, können sie ohne Serialisierung durch Bankkonflikte bedient werden. Das bedeutet nicht, dass die gesamte Anweisung in einem Takt abgeschlossen wird; das Verhalten hängt von Zugriffsbreite, Anforderungsform und GPU-Generation ab.
Wenn mehrere Threads auf verschiedene Adressen derselben Bank zugreifen, werden die Zugriffe serialisiert; es entsteht ein Bankkonflikt. Die Auswirkung hängt von der Anforderung und dem Zugriffsmuster ab. Der Konfliktgrad ist kein fester Multiplikator für die gesamte Zugriffszeit. Padding kann Konflikte bei bestimmten Mustern wie einer Matrixtransposition verringern; ob es hilft, sollte anhand des tatsächlichen Zugriffsmusters und eines Profilings geprüft werden.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Kapitel 4: Die Multiply-Accumulate-Pipeline des Tensor-Cores

NVIDIA führte Tensor Cores mit der Volta-Architektur ein, um unterstützte Matrixmultiplikationen zu beschleunigen. Spätere GPU-Generationen erweiterten die unterstützten Datentypen und Operationen. Tensor Cores werden in vielen KI- und Deep-Learning-Workloads eingesetzt, aber nicht jeder Workload verwendet sie. Siehe den [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 Hardware-Implementierung von Matrix-Multiply-Accumulate (MMA)
Matrixmultiplikation (GEMM) ist ein häufiger Baustein in neuronalen Netzen, etwa bei Operationen mit Gewichts- und Aktivierungsmatrizen. Eine Matrix-Multiply-Accumulate-Operation lässt sich als $D = A \times B + C$ schreiben: A und B haben kompatible Dimensionen, C ist die Akkumulatormatrix und D das Ergebnis.

Tensor-Cores sind spezialisierte Hardware zur Beschleunigung von Matrix-Multiply-Accumulate-Operationen (MMA) mit unterstützten Datentypen und Matrixfragmenten. Unterstützte Formen und Datentypen hängen von Architektur und API ab. Aus Kacheldimensionen folgt nicht, dass eine 4×4- oder 16×16-Operation in einem Takt abgeschlossen wird. Siehe den [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor-Cores führen MMA-Operationen mit spezialisierter paralleler Hardware aus; Zahl der Multiplikatoren und Aufbau der Addierer hängen jedoch von Produkt und Generation ab. MMA-Akkumulatoren werden als Registerfragmente dargestellt. Daher ist die pauschale Aussage falsch, Zwischenergebnisse würden nie in Register geschrieben. Details stehen in der [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 Die Geheimnisse der Mixed-Precision
Welche Eingabeformate, MMA-Operationen und Akkumulatoren ein Tensor-Core unterstützt, hängt von GPU-Generation und Befehl/API ab; die Kombinationen sind nicht auf allen GPUs gleich.
FP16 und BF16 sind gängige Trainingsformate. BF16 hat wie FP32 einen 8-Bit-Exponent und eine kürzere Mantisse. Dadurch ist sein Dynamikbereich größer als der von FP16; verschwindende Gradienten werden dadurch jedoch nicht verhindert.
FP8, INT8 und INT4 stehen auf bestimmten Generationen und über bestimmte Befehle zur Verfügung. Niedrigere Präzision kann Datenmenge verringern und theoretischen Durchsatz erhöhen; Genauigkeit und reale Geschwindigkeit hängen von Quantisierung/Skalierung, Modell und Kernel ab. Hopper-Tensor-Cores unterstützen beispielsweise FP8-Eingaben mit FP16- oder FP32-Akkumulation ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Kapitel 5: CUDA-Speicherhierarchie und Optimierungstechniken

Hohe Rechenleistung setzt auch eine effiziente Datenversorgung voraus. Speicherbandbreite oder Latenz können manche Workloads begrenzen; das Optimierungsziel hängt jedoch vom Workload ab. Profiling zeigt den Engpass ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Welche Eingabeformate, MMA-Operationen und Akkumulatoren ein Tensor-Core unterstützt, hängt von GPU-Generation und Befehl/API ab; die Kombinationen sind nicht auf allen GPUs gleich.
FP16 und BF16 sind gängige Trainingsformate. BF16 hat wie FP32 einen 8-Bit-Exponent und eine kürzere Mantisse. Dadurch ist sein Dynamikbereich größer als der von FP16; verschwindende Gradienten werden dadurch jedoch nicht verhindert.
FP8, INT8 und INT4 stehen auf bestimmten Generationen und über bestimmte Befehle zur Verfügung. Niedrigere Präzision kann Datenmenge verringern und theoretischen Durchsatz erhöhen; Genauigkeit und reale Geschwindigkeit hängen von Quantisierung/Skalierung, Modell und Kernel ab. Hopper-Tensor-Cores unterstützen beispielsweise FP8-Eingaben mit FP16- oder FP32-Akkumulation ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 Coalesced Access zum globalen Speicher
Global Memory ist direkt an die GPU angeschlossener DRAM, etwa HBM oder GDDR. Kapazität, Bandbreite und Latenz variieren je nach Produkt und Zugriff; Zugriffe können teurer sein als auf On-Chip-Speicher.

Wenn Threads auf nahe beieinanderliegende Adressen zugreifen, ist Coalescing eine wichtige Optimierung zur Verringerung der Speichertransaktionen. Ob es anwendbar ist und wie stark es hilft, hängt vom Zugriffsmuster und Profiling ab.
Die Zusammenfassung globaler Speicherzugriffe hängt von GPU-Generation und Zugriffsmuster ab. NVIDIAs aktueller Leitfaden zeigt für Compute Capability 6.0 oder höher: Liest ein Warp 32 benachbarte 32-Bit-Werte aus einem ausgerichteten Array, sind dafür vier 32-Byte-Transaktionen nötig. Fehlende Ausrichtung oder inaktive Threads können die Anzahl ändern; eine Transaktion ist nicht garantiert. Siehe den [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Lassen sich Warp-Zugriffe nicht bündeln, können mehr Speichertransaktionen nötig sein und die nutzbare Bandbreite sinken. Die Auswirkung hängt von Ausrichtung, Zugriffsmuster und GPU-Generation ab; ein fester Verlustwert gilt nicht.

### 5.2 CUDA C++ Codebeispiel: Matrixtranspositionsoptimierung und Shared Memory

Dies ist ein Beispiel für einen Transpose-Kernel mit Shared Memory. Es setzt `TILE_DIM=32`, `BLOCK_ROWS=8`, Blockdimensionen `(32,8)` und Griddimensionen `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))` voraus; der Host-Startcode ist ausgelassen. Das Beispiel ordnet Zugriffe innerhalb eines Tiles, garantiert aber keine Beschleunigung. Messen Sie für die Zielmatrixgrößen und GPU.

```cpp
// Optimierter Matrixtranspositionskernel mit Shared Memory
// Eingestellt auf TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Für dieses 32-Bit-Float-Transpositionsmuster wird die Zeilenbreite um ein Element erhöht, um Bankkonflikte beim Spaltenlesen zu vermeiden
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Globaler Index auf der Eingabematrix (zum Lesen)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Globaler Index auf der Ausgabematrix (zum Schreiben)
    // Blockkoordinaten tauschen, um Ausgabeindizes im transponierten Tile zu berechnen.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Vom globalen Speicher in den Shared Memory lesen (Coalesced Access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Threads lesen zusammenhängende Adressen
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Synchronisation, um sicherzustellen, dass alle Threads im Block das Lesen abgeschlossen haben
    __syncthreads();

    // 2. Vom Shared Memory in den globalen Speicher schreiben (Coalesced Access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Vom Shared Memory an der transponierten Position lesen.
            // Diese Aussage gilt für diese Kachelform und dieses Zugriffsmuster; sie garantiert keine konfliktfreien anderen Muster.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Es gibt 3 Hauptpunkte in diesem Code:
**Eingabeladevorgänge**: Innerhalb einer Tile-Zeile lesen benachbarte `threadIdx.x`-Lanes benachbarte Float-Werte. Bei Rand-Tiles können Lanes inaktiv sein; die Transaktionszahl hängt außerdem von Ausrichtung und Layout ab.
**Ausgabeschreibvorgänge**: Durch Vertauschen der Blockkoordinaten liegen die Ausgabepositionen entlang `threadIdx.x` nebeneinander. An Tile-Rändern können Lanes inaktiv sein; die tatsächliche Transaktionszahl hängt unter anderem von der Ausrichtung ab.
**Padding im Shared Memory**: Der Zeilenabstand `TILE_DIM+1` vermeidet Bankkonflikte für dieses Transpose-Zugriffsmuster mit 32-Bit-Floats. Das gilt für diese Tile-Form und Bankzuordnung und garantiert keine konfliktfreien beliebigen Zugriffsmuster.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Cache-Hierarchie und spezieller Speicher
- **L1/L2-Cache-Richtlinien**: PTX-Cacheoperatoren sind Hinweise; ihre Wirkung hängt von der Anweisung ab. `.cg` umgeht L1 und cached auf globaler Ebene (L2 und darunter), während `.cs` Streaming- beziehungsweise Evict-first-Behandlung signalisiert. Daraus folgt nicht allgemein, dass einmal verwendete Daten L2 umgehen. Siehe NVIDIAs [PTX-ISA-Cacheoperatoren](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Texture-/Surface-Memory und Constant Memory**: Texture- und Surface-Lesezugriffe verwenden den Texture Cache, der für 2D-räumliche Lokalität optimiert ist. Ein Cache-Treffer senkt den DRAM-Bandbreitenbedarf, verkürzt aber nicht zwangsläufig die Abruflatenz. Constant Memory kann einen Warp effizient bedienen, wenn dessen Threads dieselbe Adresse lesen; Anforderungen an verschiedene Adressen werden aufgeteilt und können den Durchsatz verringern. Siehe den [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Kapitel 6: Die Zukunft von GPUs im Zeitalter des Deep Learning

Die aktuelle Grenze der Computerwissenschaft ist nicht nur die Leistungssteigerung einzelner GPUs, sondern die Skalierung des gesamten Systems.

### 6.1 Ultraschnelle Verbindung mit NVLink und NVSwitch
Gewichte, Aktivierungen und KV-Cache eines großen LLM können den Speicher einer einzelnen GPU überschreiten, abhängig von Modell, Präzision, Batchgröße und Kontextlänge. Modellparallelität, etwa Tensor- oder Pipeline-Parallelität, ist eine Möglichkeit, die Arbeit auf mehrere GPUs zu verteilen. Kommunikationsvolumen und Bandbreitenbedarf hängen von Strategie und Workload ab; nicht jede Konfiguration benötigt Terabytes pro Sekunde zwischen GPUs.
NVIDIA-Systeme nutzen NVLink und NVSwitch für die Kommunikation zwischen GPUs. HGX-Systeme mit acht GPUs ermöglichen dabei nicht blockierende Kommunikation; das NVLink Switch System der H100-Generation wurde für Cluster mit bis zu 256 H100-GPUs beschrieben. Das ist ein Verbindungsnetz, keine einzelne GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine und das FP8-Ökosystem
Transformer Engine bietet Skalierungsrezepte für FP8-Quantisierung und -Berechnung und unterstützt FP8-Workloads mit Hopper-Tensor-Cores. Zu den Rezepten gehören Verfahren auf Basis der aktuellen Tensorwerte sowie verzögertes Scaling anhand des Verlaufs der maximalen Absolutwerte (amax). Unterstützte Formate und Auswirkungen auf Genauigkeit und Geschwindigkeit hängen von Rezept, Modell und Hardware ab. Die Genauigkeit ist daher nicht garantiert; die Ergebnisse sollten mit dem tatsächlichen Workload bewertet werden.

### 6.3 Skalierungsgesetze für GPU-Cluster und Zukunftsaussichten
Die von OpenAI vorgeschlagenen Skalierungsgesetze beschreiben empirische Beziehungen zwischen dem Verlust von Sprachmodellen, Modellgröße, Datensatzgröße und Trainingsaufwand. Sie garantieren nicht, dass eine höhere Parameterzahl oder mehr Rechenaufwand allein die Fähigkeiten unbegrenzt steigert. GPU-Cluster verbinden viele getrennte GPUs und koordinieren sie mit verteilter Software; ein Cluster wird dadurch nicht buchstäblich zu einer GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Optische Verbindungen und Co-Packaged Optics werden weiterentwickelt; Einführung und Zeitplan hängen von Produkt und Systemdesign ab. HBM ist GPU-angebundenes DRAM, während On-Chip-Caches eine andere Ebene der Speicherhierarchie bilden. Die konkrete Auslegung variiert je nach Produktgeneration und Workload. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA Co-Packaged Optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## [Zusätzliche Abhandlung] Mathematische Analyse von Scheduling und Occupancy in GPUs

Die grundlegende Technologie, die die moderne fortgeschrittene Computerwissenschaft, künstliche Intelligenz, Deep Learning und hochauflösende Computergrafik unterstützt, ist der Grafikprozessor (Graphics Processing Unit). In diesem Artikel werden wir tief in die physikalischen und Hardware-Aspekte der Architektur von Grafikprozessoren und der darauf basierenden parallelen Berechnungsplattform CUDA (Compute Unified Device Architecture) eintauchen. Anstatt nur Programmiersyntax zu behandeln, werden wir gründlich analysieren, "warum die Hardware so entworfen ist" und "wie sie extremen Berechnungsdurchsatz erreicht", und zwar aus der Perspektive von Streaming Multiprocessors (SM), dem SIMT-Ausführungsmodell, Warp-Scheduling, Tensor-Cores und der Speicherhierarchie.

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

Die Zahl residenter Warps wird durch Ressourcen wie Register und Shared Memory sowie durch Architekturgrenzen beschränkt. Höhere Occupancy garantiert keine höhere Leistung; ob sie Latenzen besser verbirgt, hängt vom Workload ab. Bewertung anhand von Messungen und dem [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy).
## Ergänzung zu Kapitel 1: Der Wendepunkt in der Designphilosophie von Allzweckprozessoren und Grafikprozessoren

### 1.1 Streben nach niedriger Latenz vs. Streben nach hohem Durchsatz
CPUs und GPUs werden häufig mit unterschiedlichen Schwerpunkten zwischen Latenz und Durchsatz entwickelt. CPUs bieten oft eine starke Leistung pro Thread bei allgemeinen Aufgaben, während GPUs auf hohen Durchsatz zielen, wenn sich viele Operationen parallel ausführen lassen. Das sind allgemeine Tendenzen; die konkrete Auslegung hängt von Architektur, Produkt und Arbeitslast ab.

CPUs können Sprungvorhersage, Out-of-Order-Ausführung und Caches einsetzen, um Auswirkungen von Abhängigkeiten und Speicherwartezeiten zu verringern. Größe und Umsetzung dieser Ressourcen unterscheiden sich jedoch je nach Produkt und garantieren nicht für jede Aufgabe eine höhere Leistung pro Thread.

Grafikverarbeitung, darunter das Anwenden von Shading-Operationen auf viele Elemente, hat die Entwicklung von GPUs historisch mit vorangetrieben. Moderne GPUs verfügen ebenfalls über Caches und Steuerschaltungen. Je nach Auslegungsziel balancieren sie diese Ressourcen mit Ressourcen für parallele Ausführung; sie bestehen nicht nur aus einfachen Recheneinheiten.
### 1.2 Verteilungsverhältnis von Cache, Steuerschaltungen und ALUs auf der Chipfläche
Wie die begrenzte Fläche (das Transistorbudget) des Silizium-Dies (Halbleiterchips) verteilt wird, bestimmt den Unterschied in der Architektur der beiden.

- **CPU-Die-Flächenaufteilung**: Der Flächenanteil von Cache und Steuerlogik unterscheidet sich je nach CPU. Die pauschale Aussage, diese Strukturen belegten bei jeder CPU mehr als die Hälfte des Dies, ist nicht belegt.
- **GPU-Die-Flächenaufteilung**: GPUs widmen den parallelen Recheneinheiten in ihren SMs viel Fläche, enthalten aber auch Cache und Steuerlogik. Die Anteile variieren nach Produkt und Generation; der größte Teil des Dies besteht daher nicht allgemein aus CUDA-Kernen. NVIDIA beschreibt GPUs als Aufbau aus SMs, L2-Cache und Speicher mit hoher Bandbreite ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPUs verbergen Speicherlatenz nicht dadurch, dass sie auf Caches verzichten. Sie nutzen eine Speicherhierarchie mit Caches und können während des Wartens eines Warps Befehle anderer ausführbarer Warps ausgeben. Wie viel Latenz verborgen wird, hängt von residenten ausführbaren Warps und Befehlsabhängigkeiten ab; die Occupancy allein bestimmt die Leistung nicht. Siehe den [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Ergänzung zu Kapitel 2: Die Essenz des SIMT-Ausführungsmodells

### 2.1 Der Unterschied zwischen SIMD und SIMT
Als Klassifizierung für Parallelverarbeitung gibt es die Flynn'sche Taxonomie (Flynn's taxonomy), aber das GPU-Ausführungsmodell wird oft mit SIMD (Single Instruction, Multiple Data) verglichen. Vektorerweiterungsbefehle von CPUs (wie AVX) sind reines SIMD und verarbeiten mehrere Daten (z. B. acht 32-Bit-Fließkommazahlen, die in einem 256-Bit-breiten Register gespeichert sind) gleichzeitig mit einer einzigen Anweisung. Bei SIMD ist es sehr schwierig, unterschiedliche Verzweigungen (if-else) für jedes Datenelement durchzuführen. [Intel-Vektorisierungsleitfaden](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Andererseits wird das von NVIDIA vorgeschlagene CUDA-Ausführungsmodell als **SIMT (Single Instruction, Multiple Threads)** bezeichnet. Bei SIMT bilden mehrere unabhängige "Threads" eine Gruppe (einen "Warp", der später beschrieben wird) und teilen sich dieselbe Anweisung, um sie auszuführen. Im Gegensatz zu SIMD hat jedoch jeder Thread in SIMT **einen unabhängigen Registerstatus und einen Anweisungsadresszähler (im Programmiermodell)**. Dies ermöglicht es Programmierern, Code so zu schreiben, als ob jeder Thread unabhängig arbeiten würde. Dies beschreibt das Programmiermodell; Details der physischen Ausführung können je nach GPU-Architektur variieren. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 Der "Warp" in 32-Thread-Einheiten
Eine GPU organisiert die Ausführung in Warps mit 32 Threads. Der Warp-Scheduler wählt einen ausführbaren Warp aus und gibt eine gemeinsame Anweisung an dessen aktive Lanes aus. Jede Lane verarbeitet eigene Daten; die physische Ausführungsbreite und Parallelität hängen jedoch von der Architektur ab.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Die physische Strafe von Warp-Divergenz

Im CUDA-SIMT-Modell wird eine gemeinsame Instruktion an die aktiven Lanes eines Warps ausgegeben. Wenn Lanes eines Warps unterschiedliche Verzweigungspfade nehmen, werden die Instruktionen jedes erforderlichen Pfads mit den zugehörigen aktiven Lanes ausgeführt; die übrigen Lanes sind inaktiv. Ein Compiler kann eine bedingte Verzweigung auch in prädizierte Instruktionen umwandeln. Die erzeugte Instruktionsfolge hängt daher vom Code und von der Architektur ab.

Divergenz kann die Lane-Auslastung senken oder die Zahl ausgeführter Instruktionen erhöhen. Die Auswirkung hängt von Pfadlänge, teilnehmenden Threads und den erzeugten Instruktionen ab; 32 mögliche Pfade machen nicht zwangsläufig den gesamten Kernel 32-mal langsamer. Prüfen Sie die Auswirkung durch Profiling, bevor Sie optimieren. Siehe den [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Ergänzung zu Kapitel 3: Hardware-Anatomie des Streaming Multiprocessors (SM)

Ein Grafikprozessor ist als Ansammlung zahlreicher **Streaming Multiprocessors (SM)** aufgebaut. Der SM ist die wahre Berechnungsmaschine des Grafikprozessors. In der neuesten Architektur (z.B. Hopper H100) sind über 100 SMs auf einem einzigen Grafikprozessor-Die untergebracht. Das NVIDIA-H100-Architektur-Whitepaper nennt 132 SMs für H100 SXM5 und 114 SMs für H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Die Pipeline-Struktur im Inneren des SM
Zahl und Aufbau der SM-Unterpartitionen unterscheiden sich je nach GPU-Architektur. Warp-Scheduler und Dispatch-Einheiten geben Warp-Befehle an die Ausführungseinheiten weiter.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp-Scheduler (Warp Scheduler)**: Wählt einen Warp aus, dessen nächste Instruktion ausführbar ist, und gibt diese Instruktion aus. Der Ausführungskontext eines Warps bleibt während seiner Lebensdauer auf dem SM; beim Wechsel zwischen Warps ist daher kein Sichern des Kontexts im Speicher nötig. Ein anderer ausführbarer Warp kann helfen, Wartezeiten zu verbergen; ob das gelingt, hängt jedoch von ausführbaren Warps und Instruktionsabhängigkeiten ab ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Dispatch-Einheit (Dispatch Unit)**: Gibt Befehle an den geplanten Warp aus.
- **CUDA-Core (INT32 / FP32 / FP64 ALU)**: Die Einheit, die tatsächliche Ganzzahl- oder Fließkommaberechnungen durchführt.
- **Load/Store-Einheit (LD/ST Unit)**: Zuständig für das Lesen und Schreiben in den Speicher.
- **Special Function Unit (SFU)**: Spezielle Hardware zur schnellen Berechnung transzendenter Funktionen wie Sinus, Kosinus, Exponentialfunktionen und Kehrwerten.

Pipelineaufbau und Befehlslatenz hängen von GPU-Architektur und Befehlstyp ab. NVIDIA veröffentlicht den Rechendurchsatz nach Compute Capability. Befehle anderer ausführbarer Warps können helfen, Latenz zu überdecken, garantieren aber keine stets volle Pipeline. Siehe den [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 Riesige Registerdatei und Registerdruck
Jedes SM verfügt über eine Registerdatei für threadlokale Werte. Ihre Kapazität variiert je nach GPU-Architektur und ist eine endliche Ressource, die sich die auf dem SM residenten Threads teilen. Der Compiler legt den Registerbedarf pro Thread fest; dieser beeinflusst, wie viele Blöcke und Warps gleichzeitig resident sein können.

Der Ausführungskontext eines Warps, einschließlich Programmzählern und Registern, bleibt während seiner Lebensdauer auf dem SM. Beim Wechsel zwischen Warps muss dieser Zustand daher nicht in den Speicher gesichert und von dort wiederhergestellt werden. Ein höherer Registerbedarf pro Thread kann die Zahl gleichzeitig residenter Warps verringern. Übersteigt der Bedarf die verfügbare Zuteilung, kann der Compiler Werte in den lokalen Speicher auslagern. Der zusätzliche Speicherverkehr kann die Leistung beeinträchtigen.
„Lokal“ bezeichnet hier den logischen Gültigkeitsbereich pro Thread, nicht einen physischen Speicherplatz im SM: Der lokale Speicher liegt physisch im Gerätespeicher. Die Zugriffskosten hängen vom Zugriffsmuster und vom Caching ab. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)
### 3.3 Gemeinsam genutzter Speicher (Shared Memory) und Bankkonflikte
Shared Memory ist vom Programm verwalteter On-Chip-Speicher zum Austausch und zur Wiederverwendung von Daten innerhalb eines Thread-Blocks (und in unterstützten Konfigurationen innerhalb eines Clusters). Bei unterstützten GPUs greifen L1 und Shared Memory auf eine gemeinsame Unified-Data-Cache-Ressource zu; Zuteilung und Aufteilung hängen von Architektur und Kernel-Einstellungen ab.

Die physische Struktur des Shared Memory ist in mehrere unabhängige Module (normalerweise 32) unterteilt, die **Speicherbanken (Memory Banks)** genannt werden. Aufeinanderfolgende 32-Bit-Adressen werden verschachtelt (interleaved) auf verschiedene Banken verteilt.

Wenn Warp-Zugriffe auf verschiedene Speicherbänke abgebildet werden, können sie ohne Serialisierung durch Bankkonflikte bedient werden. Das bedeutet nicht, dass die gesamte Anweisung in einem Takt abgeschlossen wird; das Verhalten hängt von Zugriffsbreite, Anforderungsform und GPU-Generation ab.
Wenn mehrere Threads auf verschiedene Adressen derselben Bank zugreifen, werden die Zugriffe serialisiert; es entsteht ein Bankkonflikt. Die Auswirkung hängt von der Anforderung und dem Zugriffsmuster ab. Der Konfliktgrad ist kein fester Multiplikator für die gesamte Zugriffszeit. Padding kann Konflikte bei bestimmten Mustern wie einer Matrixtransposition verringern; ob es hilft, sollte anhand des tatsächlichen Zugriffsmusters und eines Profilings geprüft werden.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Ergänzung zu Kapitel 4: Die Multiply-Accumulate-Pipeline des Tensor-Cores

NVIDIA führte Tensor Cores mit der Volta-Architektur ein, um unterstützte Matrixmultiplikationen zu beschleunigen. Spätere GPU-Generationen erweiterten die unterstützten Datentypen und Operationen. Tensor Cores werden in vielen KI- und Deep-Learning-Workloads eingesetzt, aber nicht jeder Workload verwendet sie. Siehe den [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

ber nicht jeder Workload verwendet sie. Siehe den [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
### 4.1 Hardware-Implementierung von Matrix-Multiply-Accumulate (MMA)
Matrixmultiplikation (GEMM) ist ein häufiger Baustein in neuronalen Netzen, etwa bei Operationen mit Gewichts- und Aktivierungsmatrizen. Eine Matrix-Multiply-Accumulate-Operation lässt sich als $D = A \times B + C$ schreiben: A und B haben kompatible Dimensionen, C ist die Akkumulatormatrix und D das Ergebnis.

Tensor-Cores sind spezialisierte Hardware zur Beschleunigung von Matrix-Multiply-Accumulate-Operationen (MMA) mit unterstützten Datentypen und Matrixfragmenten. Unterstützte Formen und Datentypen hängen von Architektur und API ab. Aus Kacheldimensionen folgt nicht, dass eine 4×4- oder 16×16-Operation in einem Takt abgeschlossen wird. Siehe den [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor-Cores führen MMA-Operationen mit spezialisierter paralleler Hardware aus; Zahl der Multiplikatoren und Aufbau der Addierer hängen jedoch von Produkt und Generation ab. MMA-Akkumulatoren werden als Registerfragmente dargestellt. Daher ist die pauschale Aussage falsch, Zwischenergebnisse würden nie in Register geschrieben. Details stehen in der [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 Die Geheimnisse der Mixed-Precision
Welche Eingabeformate, MMA-Operationen und Akkumulatoren ein Tensor-Core unterstützt, hängt von GPU-Generation und Befehl/API ab; die Kombinationen sind nicht auf allen GPUs gleich.
FP16 und BF16 sind gängige Trainingsformate. BF16 hat wie FP32 einen 8-Bit-Exponent und eine kürzere Mantisse. Dadurch ist sein Dynamikbereich größer als der von FP16; verschwindende Gradienten werden dadurch jedoch nicht verhindert.
FP8, INT8 und INT4 stehen auf bestimmten Generationen und über bestimmte Befehle zur Verfügung. Niedrigere Präzision kann Datenmenge verringern und theoretischen Durchsatz erhöhen; Genauigkeit und reale Geschwindigkeit hängen von Quantisierung/Skalierung, Modell und Kernel ab. Hopper-Tensor-Cores unterstützen beispielsweise FP8-Eingaben mit FP16- oder FP32-Akkumulation ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Ergänzung zu Kapitel 5: CUDA-Speicherhierarchie und Optimierungstechniken

Hohe Rechenleistung setzt auch eine effiziente Datenversorgung voraus. Speicherbandbreite oder Latenz können manche Workloads begrenzen; das Optimierungsziel hängt jedoch vom Workload ab. Profiling zeigt den Engpass ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 Coalesced Access zum globalen Speicher
Global Memory ist direkt an die GPU angeschlossener DRAM, etwa HBM oder GDDR. Kapazität, Bandbreite und Latenz variieren je nach Produkt und Zugriff; Zugriffe können teurer sein als auf On-Chip-Speicher.

Wenn Threads auf nahe beieinanderliegende Adressen zugreifen, ist Coalescing eine wichtige Optimierung zur Verringerung der Speichertransaktionen. Ob es anwendbar ist und wie stark es hilft, hängt vom Zugriffsmuster und Profiling ab.
Die Zusammenfassung globaler Speicherzugriffe hängt von GPU-Generation und Zugriffsmuster ab. NVIDIAs aktueller Leitfaden zeigt für Compute Capability 6.0 oder höher: Liest ein Warp 32 benachbarte 32-Bit-Werte aus einem ausgerichteten Array, sind dafür vier 32-Byte-Transaktionen nötig. Fehlende Ausrichtung oder inaktive Threads können die Anzahl ändern; eine Transaktion ist nicht garantiert. Siehe den [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Lassen sich Warp-Zugriffe nicht bündeln, können mehr Speichertransaktionen nötig sein und die nutzbare Bandbreite sinken. Die Auswirkung hängt von Ausrichtung, Zugriffsmuster und GPU-Generation ab; ein fester Verlustwert gilt nicht.

### 5.2 CUDA C++ Codebeispiel: Matrixtranspositionsoptimierung und Shared Memory

Dies ist ein Beispiel für einen Transpose-Kernel mit Shared Memory. Es setzt `TILE_DIM=32`, `BLOCK_ROWS=8`, Blockdimensionen `(32,8)` und Griddimensionen `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))` voraus; der Host-Startcode ist ausgelassen. Das Beispiel ordnet Zugriffe innerhalb eines Tiles, garantiert aber keine Beschleunigung. Messen Sie für die Zielmatrixgrößen und GPU.

```cpp
// Optimierter Matrixtranspositionskernel mit Shared Memory
// Eingestellt auf TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Für dieses 32-Bit-Float-Transpositionsmuster wird die Zeilenbreite um ein Element erhöht, um Bankkonflikte beim Spaltenlesen zu vermeiden
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Globaler Index auf der Eingabematrix (zum Lesen)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Globaler Index auf der Ausgabematrix (zum Schreiben)
    // Blockkoordinaten tauschen, um Ausgabeindizes im transponierten Tile zu berechnen.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Vom globalen Speicher in den Shared Memory lesen (Coalesced Access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Threads lesen zusammenhängende Adressen
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Synchronisation, um sicherzustellen, dass alle Threads im Block das Lesen abgeschlossen haben
    __syncthreads();

    // 2. Vom Shared Memory in den globalen Speicher schreiben (Coalesced Access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Vom Shared Memory an der transponierten Position lesen.
            // Diese Aussage gilt für diese Kachelform und dieses Zugriffsmuster; sie garantiert keine konfliktfreien anderen Muster.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Es gibt 3 Hauptpunkte in diesem Code:
**Eingabeladevorgänge**: Innerhalb einer Tile-Zeile lesen benachbarte `threadIdx.x`-Lanes benachbarte Float-Werte. Bei Rand-Tiles können Lanes inaktiv sein; die Transaktionszahl hängt außerdem von Ausrichtung und Layout ab.
**Ausgabeschreibvorgänge**: Durch Vertauschen der Blockkoordinaten liegen die Ausgabepositionen entlang `threadIdx.x` nebeneinander. An Tile-Rändern können Lanes inaktiv sein; die tatsächliche Transaktionszahl hängt unter anderem von der Ausrichtung ab.
**Padding im Shared Memory**: Der Zeilenabstand `TILE_DIM+1` vermeidet Bankkonflikte für dieses Transpose-Zugriffsmuster mit 32-Bit-Floats. Das gilt für diese Tile-Form und Bankzuordnung und garantiert keine konfliktfreien beliebigen Zugriffsmuster.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Cache-Hierarchie und spezieller Speicher
- **L1/L2-Cache-Richtlinien**: PTX-Cacheoperatoren sind Hinweise; ihre Wirkung hängt von der Anweisung ab. `.cg` umgeht L1 und cached auf globaler Ebene (L2 und darunter), während `.cs` Streaming- beziehungsweise Evict-first-Behandlung signalisiert. Daraus folgt nicht allgemein, dass einmal verwendete Daten L2 umgehen. Siehe NVIDIAs [PTX-ISA-Cacheoperatoren](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Texture-/Surface-Memory und Constant Memory**: Texture- und Surface-Lesezugriffe verwenden den Texture Cache, der für 2D-räumliche Lokalität optimiert ist. Ein Cache-Treffer senkt den DRAM-Bandbreitenbedarf, verkürzt aber nicht zwangsläufig die Abruflatenz. Constant Memory kann einen Warp effizient bedienen, wenn dessen Threads dieselbe Adresse lesen; Anforderungen an verschiedene Adressen werden aufgeteilt und können den Durchsatz verringern. Siehe den [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Ergänzung zu Kapitel 6: Die Zukunft von Grafikprozessoren im Zeitalter des Deep Learning

Die aktuelle Grenze der Computerwissenschaft ist nicht nur die Leistungssteigerung einzelner Grafikprozessoren, sondern die Skalierung des gesamten Systems.

### 6.1 Ultraschnelle Verbindung mit NVLink und NVSwitch
Gewichte, Aktivierungen und KV-Cache eines großen LLM können den Speicher einer einzelnen GPU überschreiten, abhängig von Modell, Präzision, Batchgröße und Kontextlänge. Modellparallelität, etwa Tensor- oder Pipeline-Parallelität, ist eine Möglichkeit, die Arbeit auf mehrere GPUs zu verteilen. Kommunikationsvolumen und Bandbreitenbedarf hängen von Strategie und Workload ab; nicht jede Konfiguration benötigt Terabytes pro Sekunde zwischen GPUs.
NVIDIA-Systeme nutzen NVLink und NVSwitch für die Kommunikation zwischen GPUs. HGX-Systeme mit acht GPUs ermöglichen dabei nicht blockierende Kommunikation; das NVLink Switch System der H100-Generation wurde für Cluster mit bis zu 256 H100-GPUs beschrieben. Das ist ein Verbindungsnetz, keine einzelne GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine und das FP8-Ökosystem
Transformer Engine bietet Skalierungsrezepte für FP8-Quantisierung und -Berechnung und unterstützt FP8-Workloads mit Hopper-Tensor-Cores. Zu den Rezepten gehören Verfahren auf Basis der aktuellen Tensorwerte sowie verzögertes Scaling anhand des Verlaufs der maximalen Absolutwerte (amax). Unterstützte Formate und Auswirkungen auf Genauigkeit und Geschwindigkeit hängen von Rezept, Modell und Hardware ab. Die Genauigkeit ist daher nicht garantiert; die Ergebnisse sollten mit dem tatsächlichen Workload bewertet werden.

### 6.3 Skalierungsgesetze für Grafikprozessor-Cluster und Zukunftsaussichten
Die von OpenAI vorgeschlagenen Skalierungsgesetze beschreiben empirische Beziehungen zwischen dem Verlust von Sprachmodellen, Modellgröße, Datensatzgröße und Trainingsaufwand. Sie garantieren nicht, dass eine höhere Parameterzahl oder mehr Rechenaufwand allein die Fähigkeiten unbegrenzt steigert. GPU-Cluster verbinden viele getrennte GPUs und koordinieren sie mit verteilter Software; ein Cluster wird dadurch nicht buchstäblich zu einer GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Optische Verbindungen und Co-Packaged Optics werden weiterentwickelt; Einführung und Zeitplan hängen von Produkt und Systemdesign ab. HBM ist GPU-angebundenes DRAM, während On-Chip-Caches eine andere Ebene der Speicherhierarchie bilden. Die konkrete Auslegung variiert je nach Produktgeneration und Workload. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA Co-Packaged Optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Glossar (Fachbegriffe)

- **SM (Streaming Multiprocessor)**: Eine zentrale Ausführungseinheit innerhalb einer GPU. Sie plant Warps und stellt Ausführungspipelines sowie Ressourcen wie Register und Shared Memory bereit; sie entspricht nicht eins zu eins einem CPU-Kern.
- **SIMT (Single Instruction, Multiple Threads)**: Ein GPU-spezifisches Ausführungsmodell, bei dem alle Threads in einem Warp dieselbe Anweisung teilen und dabei Berechnungen auf unabhängigen Daten durchführen.
- **Warp**: Eine Ansammlung von 32 Threads. Die kleinste Einheit für Hardware-Scheduling und Befehlsausgabe.
- **Warp Divergence (Warp-Divergenz)**: Ein Phänomen, bei dem sich Verzweigungsbedingungen unter den Threads in einem Warp unterscheiden und die Ausführungspfade serialisiert werden, was den Durchsatz verringert.
- **Tensor Core (Tensor-Kern)**: Eine Ausführungseinheit zur Beschleunigung unterstützter Matrix-Multiply-Accumulate-Operationen (MMA). Unterstützte Datentypen, Matrixformen und Leistung variieren je nach GPU-Generation und API.
- **Coalesced Access**: Die Hardware bündelt nahe globale Speicherzugriffe von Threads eines Warps, um die Zahl der Speichertransaktionen zu verringern. Größe und Anzahl hängen von GPU-Generation, Zugriffsmuster und Ausrichtung ab; es ist nicht immer eine Transaktion ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (Gemeinsamer Speicher)**: Vom Programmierer verwalteter On-Chip-Speicher zum Austausch und zur Wiederverwendung von Daten innerhalb eines Thread-Blocks (oder in unterstützten Konfigurationen eines Clusters). Die Aufteilung mit L1 hängt von der Architektur ab.
- **Bank Conflict (Bankkonflikt)**: Eine Strafe, die auftritt, wenn mehrere Threads im Shared Memory gleichzeitig auf verschiedene Adressen in derselben Speicherbank zugreifen, was zu einer Serialisierung der Zugriffe führt.
- **Occupancy (Auslastung)**: Anteil der während eines Kernels auf einem SM residenten Warps an der hardwareseitigen Höchstzahl. Eine höhere Occupancy kann helfen, Latenz zu verbergen, bestimmt die Leistung aber nicht allein.
- **Register Spilling (Registerauslagerung)**: Der Compiler legt Thread-lokale Werte bei hohem Registerbedarf oder Ressourcengrenzen im lokalen Speicher ab. Der zusätzliche Speicherverkehr kann die Leistung beeinflussen.

## Referenzen und empfohlene Leseliste

1. **NVIDIA CUDA C++ Programming Guide**: Offizielle Referenz zum CUDA-Ausführungsmodell, Speicher und zu Programmierfunktionen ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Offizielle NVIDIA-Darstellung der Hopper-SMs, Tensor Cores, FP8 und Transformer Engine. Die Details gelten für bestimmte Generationen und Produkte ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Forschungsbericht zur Volta-Mikroarchitektur auf Basis von Mikrobenchmarks und Befehlsanalyse. Die Ergebnisse beziehen sich auf die getestete Volta-Konfiguration und lassen sich nicht direkt auf spätere Generationen übertragen ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

Das in diesem Artikel erläuterte Architekturwissen kann teilweise mit der Weiterentwicklung der Hardware obsolet werden, aber die grundlegenden physikalischen Prinzipien – "Bandbreite maximieren, Parallelität nutzen und Latenz verbergen" – werden als universelle Wahrheiten der Computerwissenschaft erhalten bleiben.

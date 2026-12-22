---
title: "Grovers Algorithmus: Wie viel schneller macht ein Quantencomputer die Suche?"
description: "Eine detaillierte Erklärung des Quantensuchalgorithmus, des mathematischen Hintergrunds, der Implementierung mit Qiskit und der Auswirkungen auf die Kryptographie."
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. Einleitung: unstrukturierte Suche und Quantencomputing

Suche kommt in vielen Rechenaufgaben vor, etwa beim Finden eines Datenbankeintrags oder beim Prüfen möglicher kryptografischer Schlüssel. Manche Probleme, zum Beispiel die Suche nach einer optimalen Route, besitzen nutzbare Struktur und sollten nicht automatisch als unstrukturierte Suche behandelt werden.

Betrachtet wird hier eine Suche unter $N$ Kandidaten, bei der nur geprüft werden kann, ob ein Kandidat eine Lösung ist. Bei einer Lösung benötigt die klassische Orakelsuche im schlechtesten Fall $N$ Abfragen; ist die Lösungsposition gleichverteilt, sind es im Mittel etwa $N/2$. Im üblichen Abfragekomplexitätsmodell reduziert Grovers Quantenalgorithmus die Zahl auf $O(\sqrt{N})$ und erzielt für dieses Problem eine quadratische Verbesserung. Siehe Grovers Originalarbeit und den späteren Optimalitätsbeweis. ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Die Schranken $O(N)$ und $O(\sqrt{N})$ zählen Orakelabfragen. Sie enthalten weder die Kosten der Orakelimplementierung noch Datenvorbereitung, Speicherzugriff oder Gesamtaufwand an Laufzeit und Energie. Das Ergebnis ist daher keine physikalische Grenze für jedes Suchproblem und kein allgemeiner Laufzeitvorteil von Quantencomputern.

Bei einer Schlüsselsuche wie AES-128 gibt es $2^{128}$ mögliche Schlüssel; eine ideale Grover-Suche benötigt etwa $(\pi/4)2^{64}$ Orakelabfragen. Diese Zahl allein entscheidet nicht, ob ein realer kryptografischer Angriff praktikabel ist. Die praktischen Kosten werden in Abschnitt 6 behandelt.

## 2. Grundlagen der Quantenmechanik: Superposition und Wahrscheinlichkeitsamplitude

Um Grovers Algorithmus zu verstehen, muss man zunächst die grundlegenden Methoden der Darstellung von Quanteninformation verstehen. Während die kleinste Informationseinheit in einem klassischen Computer ein "Bit" ist, das entweder den Zustand "0" oder "1" annehmen kann, wird die kleinste Informationseinheit in einem Quantencomputer als "Qubit" (Quantenbit) bezeichnet.

Das wichtigste Merkmal eines Qubits ist die Eigenschaft der "Superposition", bei der es die Zustände "0" und "1" gleichzeitig annehmen kann. Mathematisch wird der Zustand $|\psi\rangle$ eines Qubits als Linearkombination der Basiszustände $|0\rangle$ und $|1\rangle$ wie folgt ausgedrückt:

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

Hier sind $\alpha$ und $\beta$ komplexe Zahlen und werden "Wahrscheinlichkeitsamplituden" (Probability Amplitudes) genannt. Wenn ein Qubit gemessen wird, ist die Wahrscheinlichkeit, den Zustand $|0\rangle$ zu erhalten, $|\alpha|^2$, und die Wahrscheinlichkeit, den Zustand $|1\rangle$ zu erhalten, ist $|\beta|^2$. Da sich die Wahrscheinlichkeiten zu 1 addieren müssen, muss die folgende Normierungsbedingung erfüllt sein:

$$ |\alpha|^2 + |\beta|^2 = 1 $$

Wenn n Qubits nebeneinander liegen, beträgt die Dimension des Zustandsraums $2^n$. Zum Beispiel kann ein 3-Qubit-Zustand als Superposition von $2^3 = 8$ Basiszuständen dargestellt werden.

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

Grovers Algorithmus hat den Mechanismus, alle $2^n$ möglichen Zustände (alle Kandidaten der Suche) mit gleicher Wahrscheinlichkeitsamplitude zu initialisieren und Quanteninterferenz (Quantum Interference) zu nutzen, um nur die Wahrscheinlichkeitsamplitude des korrekten Zustands zu verstärken, so dass man bei der Messung mit hoher Wahrscheinlichkeit die richtige Antwort erhält. Dieser Prozess wird als "Amplitudenverstärkung" (Amplitude Amplification) bezeichnet.

## 3. Formulierung des Problems: Was ist ein Orakel (Oracle)?

In Grovers Algorithmus wird das Suchproblem mathematisch wie folgt formuliert.

Sei der Index des Suchziels $x \in \{0, 1\}^n$. Die Gesamtzahl der Elemente ist $N = 2^n$. Betrachten wir eine Funktion $f(x)$, die nur dann $1$ zurückgibt, wenn die Eingabe $x$ der Index der richtigen Antwort (das Ziel) ist, andernfalls gibt sie $0$ zurück.

- Bei einem Ziel: $f(x) = 1$
- Wenn nicht das Ziel: $f(x) = 0$

Unser Ziel ist es, durch Auswertung der Funktion $f(x)$ ein $x$ (nennen wir es $w$) zu finden, für das $f(x) = 1$ gilt. Bei klassischen Algorithmen bleibt nichts anderes übrig, als $f(x)$ für verschiedene $x$ auszuwerten (Abfragen) und dies zu wiederholen, bis das Ergebnis $1$ ist.

Im Quantencomputing wird ein Black-Box-Operator, der diese Funktion $f(x)$ auswertet, als "Quanten-Orakel" (Quantum Oracle) bezeichnet. Das Orakel $U_f$ führt die folgende unitäre Transformation auf dem Quantenzustand aus:

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

Hier ist $|y\rangle$ das Hilfs-Qubit (Ancilla-Bit), und $\oplus$ steht für die Modulo-2-Addition (XOR).

Grovers Algorithmus verwendet eine Technik namens "Phase Kickback" (Phasenrückstoß), bei der das Hilfs-Qubit $|y\rangle$ auf den Zustand $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ initialisiert und auf das Orakel angewendet wird. Dies vereinfacht die Wirkung des Orakels wie folgt:

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

Mit anderen Worten führt das Orakel $U_f$ die Operation durch, nur die Phase (das Vorzeichen) des korrekten Zustands $|w\rangle$ umzukehren und die Phasen der anderen Zustände unverändert zu lassen.

- Bei der richtigen Antwort: $U_f |w\rangle = -|w\rangle$
- Bei der falschen Antwort: $U_f |x\rangle = |x\rangle \quad (x \neq w)$

Als Matrix ausgedrückt, wird $U_f$ zu einer Diagonalmatrix, bei der nur die Diagonalkomponenten, die dem Index der richtigen Antwort entsprechen, $-1$ sind, und alle anderen $1$ sind.

## 4. Mechanismus der Grover-Iteration (Grover Iteration)

Grovers Algorithmus besteht aus den folgenden vier Hauptschritten:

1. **Initialisierung (Initialization)**
2. **Phasenumkehr durch das Orakel (Oracle Phase Flip)**
3. **Inversion um den Mittelwert (Inversion About the Mean / Diffusion Operator)**
4. **Messung (Measurement)**

Die Kombination der Schritte 2 und 3 wird "Grover-Iteration" genannt. Durch die Wiederholung in der optimalen Anzahl maximiert sie die Wahrscheinlichkeitsamplitude des korrekten Zustands.

```mermaid
flowchart TD
    A["Anfangszustand |0...0>"] --> B["Hadamard-Transformation (H)"]
    B --> C["Gleichmäßige Superposition |s>"]
    
    subgraph GroverIteration ["Grover-Iteration (O(√N) mal)"]
        C --> D["Orakel U_f (Phasenumkehr)"]
        D --> E["Diffusionsoperator U_s (Inversion um den Mittelwert)"]
    end
    
    E --> F["Messung (findet mit hoher Wahrscheinlichkeit |w>)"]
```

### 4.1 Initialisierung

Zuerst werden alle n Qubits im Zustand $|0\rangle$ initialisiert. Als nächstes wird ein Hadamard-Gatter (Hadamard Gate, $H$) auf jedes Qubit angewendet, um einen gleichmäßigen Superpositionszustand $|s\rangle$ zu erzeugen, bei dem alle Zustände die gleiche Wahrscheinlichkeitsamplitude haben.

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

In diesem Zustand ist die Wahrscheinlichkeit, einen beliebigen Zustand zu beobachten, mit $1/N$ gleich. Alle Wahrscheinlichkeitsamplituden sind $\frac{1}{\sqrt{N}}$.

### 4.2 Phasenumkehr durch das Orakel

Das Orakel $U_f$ wird auf den gleichmäßigen Superpositionszustand $|s\rangle$ angewendet. Wie bereits erwähnt, wird nur das Vorzeichen (die Phase) der Wahrscheinlichkeitsamplitude des korrekten Zustands $|w\rangle$ umgekehrt.

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

Durch diese Operation wird nur die Amplitude der richtigen Antwort negativ, aber die Wahrscheinlichkeit (das Quadrat des Betrags der Amplitude) ändert sich nicht. Daher ist die Wahrscheinlichkeit, die richtige Antwort zu diesem Zeitpunkt durch eine Messung zu finden, immer noch $1/N$. Hier ist der nächste Schritt erforderlich.

### 4.3 Diffusionsoperator (Inversion um den Mittelwert)

Als nächstes wird der Diffusionsoperator (Diffusion Operator) $U_s$ angewendet. Dieser Operator führt eine Operation aus, um die Wahrscheinlichkeitsamplitude jedes Zustands basierend auf dem "Mittelwert" der Wahrscheinlichkeitsamplituden aller Zustände zu invertieren.

Mathematisch ist $U_s$ wie folgt definiert:

$$ U_s = 2|s\rangle\langle s| - I $$

Hier ist $I$ die Einheitsmatrix. Versuchen wir intuitiv zu verstehen, was passiert, wenn dieser Operator angewendet wird.

1. Nach Anwendung des Orakels wird die Amplitude der richtigen Antwort negativ, während die Amplituden der falschen Antworten positiv bleiben.
2. Dadurch wird der "Mittelwert" aller Amplituden etwas kleiner als das ursprüngliche $\frac{1}{\sqrt{N}}$.
3. Die Amplituden der falschen Antworten (positiv) sind größer als dieser neue Mittelwert, also werden sie, wenn sie um den Mittelwert invertiert werden, **kleiner** als ihr ursprünglicher Wert.
4. Andererseits liegt die Amplitude der richtigen Antwort (negativ) weit unter dem Mittelwert (positiv), so dass sie, wenn sie um den Mittelwert invertiert wird, **deutlich ins Positive durchschlägt**, größer als ihr ursprünglicher Wert.

Infolgedessen verringert sich die Wahrscheinlichkeitsamplitude für die falschen Antworten, und die Wahrscheinlichkeitsamplitude für die richtige Antwort wird verstärkt. Dieses Paar aus Orakel und Diffusionsoperator ($U_s U_f$) wird als eine Grover-Iteration (Grover Operator, $G$) definiert.

$$ G = U_s U_f $$

### 4.4 Geometrische Interpretation und Ableitung der Anzahl der Iterationen

Die Grover-Iteration kann sehr schön geometrisch als Rotationsbewegung auf einer 2D-Ebene dargestellt werden.

Betrachten wir den Zustandsraum als eine 2D-Ebene, die von zwei orthogonalen Vektoren aufgespannt wird: dem korrekten Zustand $|w\rangle$ und $|s'\rangle$, der gleichmäßigen Superposition aller falschen Zustände.

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

Der Anfangszustand $|s\rangle$ kann als Vektor auf dieser Ebene dargestellt werden, der um den Winkel $\theta$ von $|s'\rangle$ in Richtung $|w\rangle$ geneigt ist.

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

Hier ist $\sin\theta = \frac{1}{\sqrt{N}}$. Wenn $N$ ausreichend groß ist, kann dies als $\theta \approx \frac{1}{\sqrt{N}}$ genähert werden.

Es ist mathematisch bewiesen, dass eine einmalige Anwendung der Grover-Iteration $G$ einer Rotation des Zustandsvektors auf dieser 2D-Ebene um einen Winkel $2\theta$ in Richtung $|w\rangle$ entspricht.

Daher sieht der Zustand $|\psi_k\rangle$ nach $k$ Iterationen wie folgt aus:

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

Unser Ziel ist es, den Zustandsvektor so nah wie möglich an den korrekten Zustand $|w\rangle$ zu bringen, d.h. $\sin((2k+1)\theta) \approx 1$. Dies bedeutet, dass der Winkel $\pi/2$ (90 Grad) beträgt.

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

Wenn man $\theta \approx \frac{1}{\sqrt{N}}$ einsetzt und nach $k$ auflöst, erhält man:

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

Dies ist die mathematische Grundlage dafür, dass die Rechenkomplexität von Grovers Algorithmus $O(\sqrt{N})$ ist. Interessanterweise dreht sich der Vektor, wenn man die Anzahl der Iterationen zu stark erhöht, an $|w\rangle$ vorbei, und die Wahrscheinlichkeit, die richtige Antwort zu erhalten, sinkt wieder. Daher müssen die Iterationen genau nach der optimalen Anzahl gestoppt werden.

## 5. Implementierung in Python mit Qiskit

Lassen Sie uns nicht nur die Theorie betrachten, sondern tatsächlich eine Quantenschaltung schreiben, um das Verhalten des Algorithmus zu sehen. Wir verwenden "Qiskit", ein Open-Source-Framework für Quantencomputer von IBM.

Der Einfachheit halber betrachten wir den Fall $N=4$ ($n=2$ Qubits). Wir setzen die richtige Antwort auf $w = |11\rangle$ (Index 3). Die erforderliche Anzahl von Iterationen ist $\frac{\pi}{4}\sqrt{4} \approx 1.57$, also sollte 1 Iteration ausreichen, um eine ausreichend hohe Wahrscheinlichkeit zu erhalten.

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Anzahl der Qubits
n = 2

# Initialisierung der Schaltung (2 Qubits + 2 klassische Bits für die Messung)
qc = QuantumCircuit(n, n)

# 1. Initialisierung: Anwendung von Hadamard-Gattern
qc.h([0, 1])
qc.barrier()

# 2. Orakel: Phase von |11> umkehren (erreichbar mit CZ-Gatter)
# Multipliziere mit -1 nur für |11>
qc.cz(0, 1)
qc.barrier()

# 3. Diffusionsoperator
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. Messung
qc.measure([0, 1], [0, 1])

# Darstellung der Schaltung (im Terminal oder in Jupyter möglich)
print(qc.draw())

# Ausführung auf dem Simulator
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\nMessresultat:", counts)
# Wie bei {'11': 1000}, erhält man mit 100% Wahrscheinlichkeit die richtige Antwort
```

In diesem einfachen Beispiel haben wir das Orakel und den Diffusionsoperator mit Kombinationen von Basisgattern (H, X, CZ) aufgebaut. Bei $N=4$ wird die richtige Antwort $|11\rangle$ nach nur einer Iteration theoretisch mit 100%iger Wahrscheinlichkeit erhalten. Man kann die Kraft der "Parallelität" und "Interferenz", die Quantenschaltungen besitzen, direkt aus dem Code spüren.

Mit zunehmender Skalierung wird das Design des Orakels und die Implementierung von multikontrollierten Gattern für den Diffusionsoperator (wie Multi-Controlled Toffoli) komplexer, aber die grundlegende Struktur bleibt dieselbe, unabhängig davon, wie viele Qubits hinzugefügt werden.

## 6. Grovers Algorithmus und Kryptografie

### Auswirkungen auf symmetrische Verschlüsselung

AES-128 hat $2^{128}$ mögliche Schlüssel. Bei einer idealen unstrukturierten Suche nach einem einzigen richtigen Schlüssel benötigt Grovers Algorithmus ungefähr $(\pi/4)2^{64}$ Quantenorakel-Aufrufe. Das entspricht nicht $2^{64}$ klassischen AES-Versuchen: Das Orakel muss AES als reversiblen Quantenschaltkreis implementieren und Kandidatenschlüssel prüfen.

Zu den realen Angriffskosten gehören Gatterzahl und Schaltkreistiefe, Fehlerkorrektur, Laufzeit und Parallelisierung. Grover-Iterationen müssen seriell ausgeführt werden; Parallelisierung erhält den quadratischen Vorteil nicht kostenlos. NIST erklärt, dass Quantenhardwarekosten und die serielle Ausführung dazu führen können, dass Grover gegen AES praktisch wenig oder gar keinen Vorteil bietet. Die aktuellen NIST-Hinweise erlauben die weitere Nutzung von AES-128, AES-192 und AES-256, sofern keine neue kryptanalytische Schwäche gefunden wird. Daher ist es unzutreffend, AES-128 wegen Quantencomputern als praktisch unsicher oder einen allgemeinen NIST-Zwang zum Wechsel auf AES-256 zu bezeichnen. ([NIST-FAQ zu Post-Quanten-Kryptografie](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

Für AES-256 liegt die ideale Zahl der Grover-Abfragen bei etwa $(\pi/4)2^{128}$. Ein größerer Schlüsselraum bietet zusätzliche Reserve; aus der Abfragekomplexität allein folgt jedoch keine praktische Angriffsmöglichkeit.

### Hashfunktionen und Public-Key-Kryptografie

Grover reduziert die Zahl der Abfragen für eine generische Urbildsuche quadratisch. Die Suche nach Hash-Kollisionen ist ein anderes Problem und darf nicht mit Grovers Urbildkomplexität gleichgesetzt werden. NIST bewertet AES-Schlüsselsuche und SHA-3-Kollisionssuche in seinen Post-Quanten-Kriterien als getrennte Referenzangriffe. Daraus folgt keine allgemeine, durch Grover ausgelöste Umstellung auf SHA-384 oder SHA-512. ([NIST-Evaluationskriterien](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

Für Public-Key-Kryptografie besteht eine andere Gefahr: Ein ausreichend großer fehlertoleranter Quantencomputer könnte mit Shors Algorithmus RSA und elliptische-Kurven-Kryptografie bedrohen. Das ist von Grovers Suche nach symmetrischen Schlüsseln zu unterscheiden.

## 7. Anwendungen und Forschungsrichtungen

### Suche bei NP-vollständigen Problemen

Bei einem SAT-Problem mit $n$ Variablen kann eine vollständige Suche bis zu $2^n$ Belegungen prüfen. Im idealen Orakelmodell senkt Grovers Suche die Zahl der Abfragen bei einer Lösung auf $O(2^{n/2})$. Das ist eine quadratische Verbesserung, bleibt aber exponentiell in $n$ und macht NP-vollständige Probleme nicht allgemein einfach. Hybride Verfahren aus klassischen Heuristiken und Quantensuche werden ebenfalls untersucht.

### Quanten-Maschinelles Lernen und Quanten-Walks

Amplitudenverstärkung und Amplitudenschätzung werden als Bausteine mancher quantenmaschineller Lern- und Optimierungsalgorithmen erforscht. Ein möglicher Vorteil hängt von Orakelkonstruktion, Datenladen, Fehlerkorrektur und Kostenmodell ab; ein allgemeiner Lernvorteil ist damit nicht belegt.

Quanten-Walks bilden einen weiteren Rahmen für die Suche in strukturierten Räumen wie Graphen. Manche Konstruktionen stehen mit Grover-artiger Amplitudenverstärkung in Beziehung. Es wäre jedoch ungenau, alle Quanten-Walks als einfache Verallgemeinerung von Grovers Algorithmus zu bezeichnen. Die Leistung hängt vom Graphen und Kostenmodell ab. ([Suchalgorithmen](/de/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. Fazit: Abfragekomplexität und Ausführungskosten ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Grovers Ergebnis ist eine quadratische Verringerung der Abfragen für unstrukturierte Suche im idealen Orakelmodell. Bei $N$ Kandidaten und einer Lösung benötigt die klassische Suche $O(N)$ Abfragen, die Quantensuche $O(\sqrt{N})$. Daraus folgt allein nicht, dass Laufzeit, Energieverbrauch oder Gesamtkosten geringer als bei klassischer Berechnung sind.

Ein praktischer Vergleich muss die Implementierung und Prüfung des Orakels, Datenvorbereitung, Quantenfehlerkorrektur und serielle Ausführung berücksichtigen. Ob ein Vorteil erreichbar ist, hängt von Problemstruktur, Datenzugriff und der Leistung von Quantenhardware und klassischen Verfahren ab. Grover-Suche ist ein grundlegendes Ergebnis der Quantenalgorithmen; ihre Abfragekomplexität ist aber kein allgemeiner Laufzeitvorteil.

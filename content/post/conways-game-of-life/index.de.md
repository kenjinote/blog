---
title: "Conways Spiel des Lebens: Ein zellulärer Automat, bei dem aus einfachen Regeln lebensähnliche Komplexität entsteht"
description: "„Conways Spiel des Lebens“ ist ein unglaublicher zellulärer Automat, der aus nur vier einfachen Regeln lebensähnliche komplexe Verhaltensweisen hervorbringt. Dieser Artikel untersucht tiefgehend seinen mathematischen Hintergrund, detaillierte Regeln, berühmte Muster und Implementierungsbeispiele."
slug: "conways-game-of-life"
date: 2026-09-15T10:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "computer-science"]
tags:
  - "Conways Spiel des Lebens"
  - "Zellulärer Automat"
  - "Simulation"
  - "Emergenz"
  - "Python"
---

## 1. Was ist Conways Spiel des Lebens?

Conways Spiel des Lebens ist ein zellulärer Automat, den der britische Mathematiker John Horton Conway entwickelte. Martin Gardner stellte ihn in der Oktober-Ausgabe 1970 von *Scientific American* einem breiten Publikum vor. Nach Festlegung des Anfangszustands schreiten die Generationen ohne Spielereingaben nach den Regeln fort.

Der größte Reiz dieses Systems liegt in der Tatsache, dass **aus extrem einfachen deterministischen Regeln unvorhersehbare und komplexe lebensähnliche Verhaltensweisen (Emergenz) generiert werden**.

## 2. Regeln des Spiels des Lebens

Das Spiel des Lebens läuft auf einem unbegrenzten zweidimensionalen Gitter ab. Jede Position im Gitter ist eine Zelle mit einem von zwei Zuständen: lebend oder tot.
Der Zustand jeder Zelle in der nächsten Generation hängt von den Zuständen ihrer acht Nachbarzellen ab (Moore-Nachbarschaft).

Es gibt nur vier Regeln:

1. **Geburt** (Reproduction):
   Jede tote Zelle mit genau drei lebenden Nachbarn wird in der nächsten Generation zu einer lebenden Zelle.
2. **Überleben** (Survival):
   Jede lebende Zelle mit zwei oder drei lebenden Nachbarn überlebt in die nächste Generation.
3. **Unterbevölkerung** (Underpopulation):
   Jede lebende Zelle mit weniger als zwei lebenden Nachbarn stirbt in der nächsten Generation, als ob sie durch Unterbevölkerung verursacht würde.
4. **Überbevölkerung** (Overpopulation):
   Jede lebende Zelle mit mehr als drei lebenden Nachbarn stirbt in der nächsten Generation, wie durch Überbevölkerung.

Wenn wir dies mathematisch ausdrücken, sei der Zustand einer Zelle $(x, y)$ zum Zeitpunkt $t$ $S_{t}(x, y) \in \{0, 1\}$, und die Anzahl der lebenden Nachbarn $N$.

Alle Zellen werden gleichzeitig aktualisiert und verwenden ausschließlich den Zustand der vorherigen Generation.

$$
N = \sum_{i=-1}^{1} \sum_{j=-1}^{1} S_{t}(x+i, y+j) - S_{t}(x, y)
$$

Die Zustandsübergangsfunktion $f$ ist wie folgt definiert:

$$
S_{t+1}(x, y) = 
\begin{cases} 
1 & \text{if } S_{t}(x, y) = 0 \text{ and } N = 3 \\
1 & \text{if } S_{t}(x, y) = 1 \text{ and } (N = 2 \text{ or } N = 3) \\
0 & \text{otherwise}
\end{cases}
$$

Das Flussdiagramm für diese Regeln sieht wie folgt aus:

```mermaid
flowchart TD
    A["Lebende Zelle"] -->|"2 bis 3 lebende Nachbarn"| B["Überleben (Lebend)"]
    A -->|"1 oder weniger, oder 4 oder mehr lebende Nachbarn"| C["Stirbt durch Unterbevölkerung oder Überbevölkerung (Tot)"]
    D["Tote Zelle"] -->|"Genau 3 lebende Nachbarn"| E["Geburt (Lebend)"]
    D -->|"Andernfalls"| F["Bleibt tot (Tot)"]
```

## 3. Berühmte Muster

Trotz der einfachen Regeln gibt es im Spiel des Lebens eine Vielzahl von Mustern. Sie werden hauptsächlich in die folgenden Kategorien eingeteilt.

### 3.1 Statische Objekte (Still Lifes)
Muster, deren Zustand sich im Laufe der Generationen überhaupt nicht ändert.
- **Block**: 2x2 lebende Zellen.
- **Bienenstock** (Beehive): Ein Sechseck aus 6 Zellen.

### 3.2 Oszillatoren (Oscillators)
Muster, die in einer bestimmten Periode in ihren ursprünglichen Zustand zurückkehren.
- **Blinker**: 3 lebende Zellen, die in einer geraden Linie angeordnet sind und vertikal und horizontal mit einer Periode von 2 wechseln.
- **Pulsar**: Ein großes Muster, das sich mit einer Periode von 3 ändert.

### 3.3 Raumschiffe (Spaceships)
Muster, die sich durch den Raum bewegen, während sie ihre Form beibehalten.
- **Gleiter** (Glider): Besteht aus 5 Zellen, bewegt sich diagonal und ist das berühmteste Raumschiff. Es ist auch als Symbol der Hacker-Kultur bekannt.

## 4. Bedeutung in der Informatik: Turing-Vollständigkeit

Das Standardmodell des Spiels des Lebens auf einem unbegrenzten Gitter ist Turing-vollständig: Geeignete Muster können universelle Berechnungen simulieren. Ein festes endliches Spielfeld hat nur endlich viele Zustände und ist für sich genommen nicht universell.

Es wurde mathematisch bewiesen, dass logische Operationen durchgeführt werden können, indem Gleiter als Signale verwendet und statische Objekte als logische Schaltungen (AND-Gatter, OR-Gatter, NOT-Gatter usw.) platziert werden.

## 5. Implementierungsbeispiel in Python

Das Spiel des Lebens ist auch als Programmierübung sehr beliebt. Hier ist ein einfaches Implementierungsbeispiel mit Python und NumPy.

Die Theorie oben setzt ein unbegrenztes Gitter voraus. Das folgende Beispiel verwendet ein endliches Spielfeld von 50 × 50 Zellen mit toroidalen Randbedingungen: oben und unten sowie links und rechts sind jeweils verbunden. Zellen über den Rand hinweg gelten daher als Nachbarn; die Simulation unterscheidet sich vom unbegrenzten Modell.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

def update(frameNum, img, grid, N):
    """Funktion zur Berechnung und Aktualisierung des Gitters für die nächste Generation"""
    newGrid = grid.copy()
    for i in range(N):
        for j in range(N):
            # Berechnen der Summe benachbarter Zellen mit ringförmigen Randbedingungen
            total = int((grid[i, (j-1)%N] + grid[i, (j+1)%N] +
                         grid[(i-1)%N, j] + grid[(i+1)%N, j] +
                         grid[(i-1)%N, (j-1)%N] + grid[(i-1)%N, (j+1)%N] +
                         grid[(i+1)%N, (j-1)%N] + grid[(i+1)%N, (j+1)%N]))
            
            # Anwenden von Conways Regeln
            if grid[i, j] == 1:
                if (total < 2) or (total > 3):
                    newGrid[i, j] = 0
            else:
                if total == 3:
                    newGrid[i, j] = 1
                    
    # Aktualisieren von Daten
    img.set_data(newGrid)
    grid[:] = newGrid[:]
    return img,

# Gittergröße
N = 50
# Generieren eines zufälligen Anfangszustands (20% Wahrscheinlichkeit, lebendig zu sein)
grid = np.random.choice([0, 1], N*N, p=[0.8, 0.2]).reshape(N, N)

fig, ax = plt.subplots()
img = ax.imshow(grid, interpolation='nearest', cmap='gray_r')
ani = animation.FuncAnimation(fig, update, fargs=(img, grid, N),
                              frames=10, interval=200, save_count=50)
plt.show()
```

## Referenzen

- [Martin Gardners Einführung von 1970 in Scientific American](https://www.ibiblio.org/lifepatterns/october1970.html)
- [Formal verifizierte Logikschaltungen im Spiel des Lebens](https://arxiv.org/abs/2504.00263)
- [NumPy-Referenz zu `random.choice`](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html)
- [Matplotlib-Referenz zu `FuncAnimation`](https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html)

## 6. Fazit

Conways Spiel des Lebens ist eines der schönsten und intuitivsten Beispiele für **Emergenz**, bei dem Komplexität aus einfachen Regeln entsteht. Angesiedelt an den Grenzen von Mathematik, Informatik, Physik und Biologie, bietet dieses Modell weiterhin eine kraftvolle Metapher für unser Verständnis der Konzepte von "Leben" und "Berechnung".

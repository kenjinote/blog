---
title: "Der euklidische Algorithmus: effiziente Berechnung des größten gemeinsamen Teilers"
description: "Ein umfassender Leitfaden zum euklidischen Algorithmus zur Berechnung des größten gemeinsamen Teilers (ggT), der seine Funktionsweise, Implementierung, Komplexität, den Satz von Lamé, den erweiterten euklidischen Algorithmus und seine Anwendungen in der RSA-Kryptographie abdeckt."
slug: "euclidean-algorithm"
date: 2026-09-20T15:00:00+09:00
lastmod: 2026-12-13T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["algorithm", "math", "python", "cpp", "gcd", "cryptography"]
---

# Was ist der euklidische Algorithmus?

Der euklidische Algorithmus ist ein iteratives Verfahren, um den größten gemeinsamen Teiler (ggT) zweier nichtnegativer ganzer Zahlen zu bestimmen; das Paar (0, 0) ist hier ausgeschlossen. Buch VII, Sätze 1–2 der *Elemente* beschreibt wiederholte Verfahren zum Finden eines gemeinsamen Maßes. Die moderne Form mit Quotient und Rest drückt denselben Grundgedanken aus; der genaue Ursprung des Verfahrens und eine Erfindung durch Euklid sind jedoch nicht gesichert. Siehe [Buch VII, Satz 2](https://www.claymath.org/library/historical/euclid/files/elem.7.2.html).

Das Verfahren braucht keine Primfaktorzerlegung, sondern wiederholte Divisionen mit Rest. Es berechnet ggT auch für große ganze Zahlen effizient. Die logarithmische Schranke bezieht sich auf die Anzahl der Divisionsschritte, nicht auf die Kosten jeder Division mit beliebig großen Zahlen.

## Grundlegender Satz und Mechanik

Sei $\gcd(a, b)$ der größte gemeinsame Teiler zweier natürlicher Zahlen $a$ und $b$ (wobei $a \ge b$).
Der euklidische Algorithmus basiert auf folgendem einfachen Satz:

$$
a = bq + r \implies \gcd(a, b) = \gcd(b, r)
$$

Mit anderen Worten nutzt er die Eigenschaft: „Wenn $a$ durch $b$ dividiert wird, mit dem Quotienten $q$ und dem Rest $r$ , ist der ggT von $a$ und $b$ gleich dem ggT von $b$ und $r$ .“

In dieser Formel gilt $a\ge b>0$; $q$ ist der Quotient und der Rest $r$ erfüllt $0\le r<b$. Bei $b=0$ endet das Verfahren und gibt $a$ zurück.

### Beweis des Satzes

Warum gilt $\gcd(a, b) = \gcd(b, r)$ ? Lassen Sie uns das kurz beweisen.

1. Sei $d$ ein beliebiger gemeinsamer Teiler von $a$ und $b$ . Dann können wir $a = md$ und $b = nd$ ausdrücken ($m, n$ sind ganze Zahlen).
2. Aus $a = bq + r$ erhalten wir $r = a - bq$ .
3. Durch Einsetzen der Ausdrücke ergibt sich $r = md - (nd)q = d(m - nq)$ .
4. Da $m - nq$ eine ganze Zahl ist, ist $d$ auch ein Teiler von $r$ . Daher ist jeder gemeinsame Teiler $d$ von $a$ und $b$ auch ein gemeinsamer Teiler von $b$ und $r$ .
5. Umgekehrt sei $e$ ein gemeinsamer Teiler von $b$ und $r$ , der als $b = k e$ und $r = l e$ geschrieben werden kann.
6. $a = bq + r = (k e)q + l e = e(kq + l)$ , wodurch $e$ ein Teiler von $a$ wird. Folglich ist jeder gemeinsame Teiler $e$ von $b$ und $r$ auch ein gemeinsamer Teiler von $a$ und $b$ .
7. Daher stimmt die Menge der gemeinsamen Teiler von $\{a, b\}$ perfekt mit der Menge der gemeinsamen Teiler von $\{b, r\}$ überein, und ihre Maximalwerte (die größten gemeinsamen Teiler) sind ebenfalls gleich. $\blacksquare$

## Algorithmus-Flussdiagramm

Unter Ausnutzung dieser Eigenschaft führt der euklidische Algorithmus wiederholt Divisionen durch, bis der Rest $0$ erreicht.

```mermaid
flowchart TD
    Start["Start: a, b eingeben"] --> Check{"b == 0 ?"}
    Check -- "Yes" --> End["GCD ist a"]
    Check -- "No" --> Calc["r = a % b"]
    Calc --> Update["a = b, b = r"]
    Update --> Check
```

## Schritt-für-Schritt-Berechnungsbeispiel

Lassen Sie uns als Beispiel den größten gemeinsamen Teiler von $a = 1071$ und $b = 1029$ finden.

1. $1071 \div 1029 = 1 \cdots 42$ (aktualisieren auf $a=1029, b=42$)
2. $1029 \div 42 = 24 \cdots 21$ (aktualisieren auf $a=42, b=21$)
3. $42 \div 21 = 2 \cdots 0$ (beenden, da Rest $0$ ist)

Der letzte verbleibende Teiler, $21$ , ist der größte gemeinsame Teiler von $1071$ und $1029$ .

## Programmatische Implementierung

### Implementierung in Python

In Python gibt es Methoden mit rekursiven Funktionen und Methoden mit `while` -Schleifen. Die Schleifenmethode ist schneller, da sie nicht den Overhead von Funktionsaufrufen aufweist.

Die rekursive Version ist zum Lernen nützlich, aber Python begrenzt die Rekursionstiefe; für sehr große Eingaben sollte die Schleifenvariante verwendet werden.

```python
def gcd_loop(a: int, b: int) -> int:
    """
    Implementierung des euklidischen Algorithmus mit einer Schleife
    """
    while b != 0:
        a, b = b, a % b
    return a

def gcd_recursive(a: int, b: int) -> int:
    """
    Implementierung des euklidischen Algorithmus mittels Rekursion
    """
    if b == 0:
        return a
    return gcd_recursive(b, a % b)

print(gcd_loop(1071, 1029))  # Ausgabe: 21
```

### Implementierung in C++

In C++17 und später ist `std::gcd` im `<numeric>` -Header standardisiert, aber wenn Sie es selbst implementieren würden, sähe es so aus: [cppreference](https://en.cppreference.com/w/cpp/numeric/gcd).

```cpp
#include <iostream>

// Funktion zur Berechnung des größten gemeinsamen Teilers (rekursive Version)
int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}

int main() {
    std::cout << "GCD: " << gcd(1071, 1029) << std::endl; // Ausgabe: 21
    return 0;
}
```

## Zeitkomplexität und Satz von [Lamé](https://kenji.blog/de/p/lame/)

Wie schnell ist der euklidische Algorithmus? Bezüglich seiner rechnerischen Komplexität ist der **Satz von [Lamé](https://kenji.blog/de/p/lame/)** (Lamé's theorem), der 1844 vom französischen Mathematiker [Gabriel Lamé](https://kenji.blog/de/p/lame/) bewiesen wurde, weithin bekannt.

> **Satz von [Lamé](https://kenji.blog/de/p/lame/)**
> Die Anzahl der Divisionsschritte, die erforderlich sind, um den euklidischen Algorithmus auf zwei natürliche Zahlen $a, b$ ($a > b$) anzuwenden, beträgt höchstens das $5$ -fache der Anzahl der Ziffern in der Dezimaldarstellung von $b$ . [MathWorld](https://mathworld.wolfram.com/LamesTheorem.html).

Infolgedessen beträgt die Zeitkomplexität des Algorithmus [$O(\log(\min(a, b)))$](https://kenji.blog/de/p/time-space-complexity-big-o-notation-examples/) .

Diese logarithmische Schranke setzt positive Eingaben voraus. Ist eine Eingabe null, endet die Schleife nach höchstens einer Iteration.

Dies ist eine Schranke für die Anzahl der Divisionen; bei Ganzzahlen beliebiger Genauigkeit steigt auch der Aufwand jeder einzelnen Division mit der Eingabelänge.

Das Worst-Case-Szenario (bei dem die Anzahl der Divisionen maximiert wird) tritt auf, wenn zwei aufeinanderfolgende Zahlen der [Fibonacci](https://kenji.blog/de/p/fibonacci/)-Folge angegeben werden. Beispielsweise ist bei der Berechnung des ggT von $F_{n+2}$ und $F_{n+1}$ der Quotient immer $1$ und geht kontinuierlich in kleinere [Fibonacci](https://kenji.blog/de/p/fibonacci/)-Zahlen über.

## Erweiterter euklidischer Algorithmus

Eine Erweiterung des Algorithmus, um ganze Zahlen $x, y$ zu finden, die die folgende Identität von Bézout (Bézout's identity) erfüllen, zusätzlich zur Findung des größten gemeinsamen Teilers, wird **erweiterter euklidischer Algorithmus** (Extended Euclidean algorithm) genannt.

$$
ax + by = \gcd(a, b)
$$

### Implementierung des erweiterten euklidischen Algorithmus

Während der Rückkehr von rekursiven Aufrufen rechnen wir zurück, um die Koeffizienten $x$ und $y$ zu berechnen.

```python
def ext_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    Funktion, die (gcd, x, y) zurückgibt, das ax + by = gcd(a, b) erfüllt
    """
    if b == 0:
        return a, 1, 0
    
    g, x1, y1 = ext_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    
    return g, x, y

g, x, y = ext_gcd(111, 30)
print(f"gcd: {g}, x: {x}, y: {y}")
# Ausgabe: gcd: 3, x: 3, y: -11
# Überprüfen: 111 * 3 + 30 * (-11) = 333 - 330 = 3
```

## Anwendungen in der modernen Gesellschaft ([RSA](https://kenji.blog/de/p/modern-cryptography-public-key-hash-signature/)-Kryptographie usw.)

Der erweiterte euklidische Algorithmus ist nicht nur ein mathematisches Rätsel, sondern eine wesentliche Technologie, die die moderne Internetgesellschaft unterstützt.
Ein Paradebeispiel ist die **RSA-Kryptographie** . Beim Schlüsselerzeugungsprozess der RSA-Verschlüsselung ist es notwendig, einen privaten Schlüssel $d$ (modulares Inverses) zu finden, der $e d \equiv 1 \pmod{\phi(N)}$ für eine gegebene Zahl $e$ und die [Eulersche Phi-Funktion](https://kenji.blog/de/p/euler/) $\phi(N)$ erfüllt.

Bei der RSA-Schlüsselerzeugung wird $e$ so gewählt, dass $\gcd(e, \phi(N))=1$ gilt; dadurch ist das modulare Inverse $d$ gewährleistet.
Da dies in die Form $ed + k\phi(N) = 1$ umgestellt werden kann, können wir den erweiterten euklidischen Algorithmus verwenden, um $d$ extrem schnell zu berechnen.

## Fazit

Buch VII der *Elemente* überliefert ein antikes Verfahren zum Finden eines gemeinsamen Maßes, das mit dieser Methode verwandt ist. Heute ist der Algorithmus weiterhin ein praktisches Mittel zur ggT-Berechnung; seine erweiterte Form hilft, in RSA verwendete modulare Inverse zu finden.

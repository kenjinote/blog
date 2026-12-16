---
title: "Design-Muster neu überdacht: Ist GoF veraltet? Moderne Best Practices"
description: "GoF-Design-Muster wurden 1994 eingeführt. Sind sie in modernen Programmiersprachen noch gültig? Wir betrachten moderne Best Practices im Design unter Einbeziehung funktionaler Programmierung und neuer Paradigmen."
slug: "design-patterns-modern-practices"
date: "2026-09-21T02:58:36+09:00"
image: "eyecatch.jpg"
categories:
  - "architecture"
  - "programming"
tags:
  - "design-patterns"
  - "gof"
  - "functional-programming"
  - "modern-languages"
---

## 1. Einführung: Der Fluch und die Befreiung von GoF

Im Jahr 1994 wurde das monumentale Buch in der Geschichte der Softwareentwicklung, "Design Patterns: Elements of Reusable [Object-Oriented](https://kenji.blog/de/p/oop-vs-fp-vs-dop/) Software" (allgemein bekannt als **GoF**-Buch), veröffentlicht. Dieses Buch katalogisierte Best Practices für objektorientiertes Design unter Verwendung damaliger Sprachen wie C++ und Smalltalk in 23 Muster und bot Entwicklern weltweit ein gemeinsames Vokabular.

Heutzutage hört man jedoch zunehmend die Behauptung, **"GoF-Muster sind veraltet"**. Die Gründe dafür liegen in der Evolution der Programmiersprachen, der Verbreitung des funktionalen Programmierparadigmas (FP) und dem Aufstieg cloud-nativer verteilter Systeme.

In diesem Artikel werden wir anhand von Codebeispielen und Diagrammen tiefgreifend untersuchen, wo GoF-Muster in der modernen Softwareentwicklung stehen und was die heutigen Best Practices sind.

## 2. Was sind Design-Muster? Warum sind sie entstanden?

Design-Muster sind **"allgemeine Lösungen für häufig auftretende Probleme in einem bestimmten Kontext"**. Viele der Probleme, die GoF zu lösen versuchte, waren in Wirklichkeit Workarounds für "fehlende Sprachfunktionen" der damaligen Zeit.

Bei First-Class-Funktionen lässt sich eine einfache Strategy oft als Funktion übergeben. Ein Command kann ein Objekt bleiben, wenn es Zustand speichern, in eine Warteschlange gestellt oder serialisiert werden oder Rückgängig-Funktionen unterstützen soll. Der Boilerplate-Aufwand hängt von Sprache und Anforderungen ab; eine allgemeine Komplexitätsformel wie O(C × I) für GoF-Muster gibt es nicht.

## 3. Moderne Neubewertung von GoF-Mustern und Alternativen

Hier werden wir typische GoF-Muster betrachten und sehen, wie sie in modernen Sprachen (TypeScript, Kotlin, [Rust](https://kenji.blog/de/p/webassembly-wasm-current-future/) usw.) ersetzt werden.

### 3.1. Strategy-Muster: Mit First-Class-Funktionen oft einfacher

Das `Strategy`-Muster definiert eine Familie von Algorithmen, kapselt jeden einzelnen und macht sie austauschbar.

**Der traditionelle GoF-Ansatz ([Java](https://kenji.blog/de/p/programming-languages-history-paradigm-evolution/)-Stil)**

```java
// Definition der Schnittstelle
interface DiscountStrategy {
    double applyDiscount(double price);
}

// Implementierung der konkreten Strategie
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// Kontext
class ShoppingCart {
    private DiscountStrategy strategy;

    public ShoppingCart(DiscountStrategy strategy) {
        this.strategy = strategy;
    }

    public double calculateTotal(double price) {
        return strategy.applyDiscount(price);
    }
}
```

**Der moderne Ansatz (TypeScript / Funktional)**

Für eine einfache Strategy genügt oft die Übergabe einer Funktion. Klassen und Schnittstellen bleiben sinnvoll, wenn eine Strategy Zustand, mehrere Operationen oder einen expliziten Typ benötigt.

```typescript
// Ein Typ-Alias ist ausreichend
type DiscountStrategy = (price: number) => number;

// Die Strategie ist nur eine Funktion
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// Auch der Kontext ist eine einfache Funktion oder Klasse
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// Anwendungsbeispiel
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Observer-Muster: Aufstieg zum Reactive Programming

Das `Observer`-Muster, das abhängige Objekte über [Zustand](https://kenji.blog/de/p/state-management-history-redux-context-recoil-zustand/)sänderungen benachrichtigt, ist in der modernen GUI-Entwicklung und asynchronen Verarbeitung unerlässlich, aber seine Implementierungsmethode hat sich erheblich weiterentwickelt. Bibliotheken und Frameworks wie Rx (Reactive Extensions), Kotlin Flow und Swift Combine übernehmen nun diese Rolle.

```mermaid
sequenceDiagram
    participant Subject as "Datenquelle (Flow/Observable)"
    participant Observer1 as "UI-Komponente"
    participant Observer2 as "Logging-System"
    
    Subject->>Observer1: "Zustandsaktualisierung (State A)"
    Subject->>Observer2: "Zustandsaktualisierung (State A)"
    Note over Observer1: "Automatisches Neurendern"
```

**Im traditionellen GoF-Ansatz** war eine umständliche Implementierung erforderlich, um einen Observer beim Subject zu registrieren und in einer Schleife die `update()`-Methode aufzurufen.

**Der moderne Ansatz (Kotlin Flow)**

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

class WeatherStation {
    private val _temperature = MutableStateFlow(0.0)
    val temperature: StateFlow<Double> = _temperature.asStateFlow()

    fun updateTemperature(newTemp: Double) {
        _temperature.value = newTemp
    }
}

fun main() = runBlocking {
    val weatherStation = WeatherStation()
    val observer = launch {
        weatherStation.temperature.collect { temp ->
            println("Temperature updated: $temp")
        }
    }
    weatherStation.updateTemperature(20.0)
    observer.cancelAndJoin()
}
```

Bibliotheken wie Kotlin Flow und plattformspezifische Stream-APIs können Benachrichtigungsmechanismen bereitstellen. Anwendungen müssen diese daher oft nicht selbst implementieren. Die Unterstützung hängt von Sprache und Bibliotheken ab.

### 3.3. Visitor-Muster: Wann ADT und Pattern Matching passen

Das `Visitor`-Muster wurde entwickelt, um die Datenstruktur von der Verarbeitung zu trennen. Das Problem war jedoch, dass die Implementierung sehr komplex und kontraintuitiv ist (da sie Double Dispatch erfordert).

Algebraische Datentypen und Pattern Matching können Visitor bei einer abgeschlossenen Menge von Varianten ersetzen. Beim Hinzufügen einer Operation lässt sich damit leichter jede Variante prüfen; mit Visitor lassen sich oft leichter Operationen ergänzen, ohne die Datentypen zu ändern. Entscheidend ist, welcher Teil des Designs wachsen soll.

**Der moderne Ansatz ([Rust](https://kenji.blog/de/p/programming-languages-history-paradigm-evolution/) Enums und Pattern Matching)**

```rust
// Algebraischer Datentyp (Enum mit Varianten)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Verwendung von Pattern Matching anstelle einer Visitor-Klasse
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

Bei einer abgeschlossenen Variantenmenge kann Pattern Matching die `accept`-/`visit`-Kette mit Double Dispatch vermeiden. Exhaustiveness-Prüfungen helfen, wenn der Compiler alle Varianten aufzählen kann.

### 3.4. Klassenbasierte Singletons und DI-Container-Scope

Ein klassenbasierter Singleton mit globalem Zugriffspunkt wie `getInstance()` kann Abhängigkeiten verbergen und Tests erschweren. Eine gemeinsam genutzte Instanz ist nicht automatisch ein Anti-Pattern; das Risiko hängt von Zugriff und Lebensdauer ab.

In modernen Best Practices wird die **Dependency Injection (DI)** zur Verwaltung des Lebenszyklus verwendet.

```mermaid
graph TD
    A["DI Container"] -->|"Injiziert als Singleton"| B("Datenbankverbindung")
    A -->|"Injiziert als Singleton"| C("Logger")
    D["Dienst A"] -->|"Hängt ab von"| B
    E["Dienst B"] -->|"Hängt ab von"| B
```

DI-Container wie Spring, NestJS und Dagger/Hilt können eine gemeinsam genutzte Instanz mit Singleton-Scope verwalten. Das unterscheidet sich davon, wenn eine Klasse selbst einen globalen Singleton-Zugriffspunkt bereitstellt. Bei parallelen Zugriffen ist auch die Thread-Sicherheit gemeinsamer Objekte zu beachten.

## 4. Design-Muster in der funktionalen Programmierung

Auch die funktionale Programmierung kennt wiederverwendbare Entwurfsabstraktionen. Einige, etwa Monaden, haben Grundlagen in der Kategorientheorie; nicht jedes funktionale Muster stammt jedoch daher. Hier geht es darum, wie diese Abstraktionen Berechnungen in Programmen zusammensetzen.

### 4.1. Kontrolle von Nebenwirkungen durch Monaden

`Maybe`/`Option` kann das Fehlen eines Werts darstellen, `Either`/`Result` einen Erfolg oder Fehler. Mit `bind` lassen sich Berechnungen verketten, die einen solchen Kontext mitführen. Das ersetzt Null Object oder Ausnahmebehandlung nicht eins zu eins; auch lassen sich nicht alle Nebenwirkungen allein durch Typen einschließen.

`Maybe` (oder `Option`) stellt etwa einen fehlenden Wert dar, `Either` (oder `Result`) eines von zwei Ergebnissen, oft einen Wert oder Fehler. Als Monaden ermöglichen sie das Verketten von Berechnungen, die Abwesenheit oder Fehler berücksichtigen.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**Der Result-Typ in [Rust](https://kenji.blog/de/p/webassembly-wasm-current-future/) (Anwendung der Either-Monade)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Cannot divide by zero".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// Komposition der Fehlerbehandlung (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. GoF-Muster, die heute noch existieren oder sich weiterentwickelt haben

Nicht alle GoF-Muster sind ausgestorben. Muster, die an den Grenzen von Architekturen operieren, sind nach wie vor äußerst wichtig.

1. **Facade (Fassade)**: Das Konzept, eine einfache Schnittstelle zu einem komplexen Subsystem bereitzustellen, wurde als API-Gateway ([BFF](https://kenji.blog/de/p/microservices-architecture-bff-api-gateway/): Backend for Frontend) in [Microservice](https://kenji.blog/de/p/microservices-architecture-bff-api-gateway/)-Architekturen skaliert.
2. **Adapter**: Als Grundlage für die Integration externer Systeme oder als "Ports und Adapter" in einer sauberen oder hexagonalen Architektur ist es der Schlüssel zur losen Kopplung von Systemen.
3. **Decorator**: Der GoF-Decorator umhüllt ein Objekt, um Verhalten hinzuzufügen. Python-Decoratoren und TypeScript-Decoratoren mit `@` sind Sprachfunktionen, die Funktionen oder Klassen umhüllen oder verändern. Die Idee ist ähnlich, die Mechanismen sind jedoch nicht identisch.

## 6. Zusammenfassung: Den Paradigmenwechsel akzeptieren

Die Antwort auf die Frage **"Sind GoF-Muster veraltet?"** lautet: "JA für Dinge, die in Sprachfunktionen absorbiert wurden, aber NEIN als abstraktes Konzept des Designs."

Ein Design, das früher Dutzende Zeilen von Klassenhierarchien erforderte, kann jetzt in modernen Sprachen mit ein paar Zeilen von Funktionen oder Aufzählungstypen ausgedrückt werden. Wir Software-Ingenieure sollten uns nicht an die Form von GoF (Klassendiagramme und Implementierungsmethoden) klammern, sondern uns auf das Wesentliche konzentrieren, nämlich darauf, **"was sie zu lösen versuchten"**.

Die heutigen Best Practices sind wie folgt:

- **Komposition vor Vererbung**, wenn dadurch Verantwortlichkeiten lose gekoppelt bleiben
- **Funktionen statt Strategy-Klassen mit nur einer Operation**, sofern weder Zustand noch mehrere Operationen nötig sind
- **ADT und Pattern Matching für abgeschlossene Datenvarianten**; Visitor eignet sich für stabile Typen mit wechselnden Operationen
- **Lebenszyklusverwaltung durch DI statt selbstverwalteter globaler Singleton-Klassen**
- **Unveränderlichkeit (Immutability) und reine Funktionen statt [Zustand](https://kenji.blog/de/p/state-management-history-redux-context-recoil-zustand/)smutationen**

Design-Muster sind nicht tot. Sie haben mit der Evolution der Programmiersprachen lediglich eine verfeinertere Form angenommen.

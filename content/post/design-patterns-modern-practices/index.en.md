---
title: "Design Patterns Reconsidered: Is GoF Outdated? Modern Best Practices"
description: "The GoF design patterns introduced in 1994. Are they still relevant in today's modern programming languages? We dive deep into modern design best practices, incorporating the impact of functional programming and new paradigms."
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

## 1. Introduction: The Spell and Release of GoF

In 1994, a monumental book in the history of software engineering, "Design Patterns: Elements of Reusable [Object-Oriented](https://kenji.blog/en/p/oop-vs-fp-vs-dop/) Software" (commonly known as the **GoF** book), was published. This book cataloged the best practices of object-oriented design using languages of the time like C++ and Smalltalk into 23 patterns, providing a common vocabulary for developers worldwide.

However, nowadays, we increasingly hear the argument that **"GoF patterns are outdated."** Behind this lies the evolution of programming languages, the spread of the functional programming (FP) paradigm, and the rise of cloud-native distributed systems.

In this article, we will dig deep into where GoF patterns stand in modern software development and what the modern best practices are, with code examples and illustrations.

## 2. What Are Design Patterns? Why Were They Created?

Design patterns are **"general solutions to commonly occurring problems within a given context."** Many of the problems GoF tried to solve were actually workarounds (suboptimal solutions) to compensate for the "lack of language features at the time."

With first-class functions, a simple Strategy can often be passed as a function. A Command may still be an object when it must carry state, be queued or serialized, or support undo. Boilerplate depends on language and requirements; there is no general complexity formula such as O(C × I) for GoF patterns.

## 3. Modern Re-evaluation and Alternatives of GoF Patterns

Here, we take a look at some of the most representative GoF patterns and see how they are being replaced in modern languages (TypeScript, Kotlin, [Rust](https://kenji.blog/en/p/webassembly-wasm-current-future/), etc.).

### 3.1. Strategy Pattern: Often Simplified by First-Class Functions

The `Strategy` pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable.

**Traditional GoF Approach ([Java](https://kenji.blog/en/p/programming-languages-history-paradigm-evolution/)-style)**

```java
// Definition of the interface
interface DiscountStrategy {
    double applyDiscount(double price);
}

// Implementation of the concrete strategy
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// Context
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

**Modern Approach (TypeScript / Functional)**

For a simple Strategy, passing a function is often enough. Classes and interfaces remain useful when a strategy needs state, multiple operations, or an explicit type.

```typescript
// A type alias is sufficient
type DiscountStrategy = (price: number) => number;

// The strategy is just a function
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// The context is also a simple function or class
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// Example usage
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Observer Pattern: Sublimation into Reactive Programming

The `Observer` pattern, which notifies dependent objects of state changes, is essential in modern GUI development and asynchronous processing, but the implementation method has evolved significantly. Libraries and frameworks like Rx (Reactive Extensions), Kotlin Flow, and Swift Combine now take on this role.

```mermaid
sequenceDiagram
    participant Subject as "Data Source (Flow/Observable)"
    participant Observer1 as "UI Component"
    participant Observer2 as "Logging System"
    
    Subject->>Observer1: "State update (State A)"
    Subject->>Observer2: "State update (State A)"
    Note over Observer1: "Automatically re-render"
```

In the **Traditional GoF Approach**, it required a clunky implementation of registering Observers to the Subject and looping through to call the `update()` method.

**Modern Approach (Kotlin Flow)**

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

Libraries such as Kotlin Flow and platform stream APIs can provide notification mechanisms, so applications often do not need to implement them from scratch. Support varies by language and library.

### 3.3. Visitor Pattern: When ADTs and Pattern Matching Fit

The `Visitor` pattern is for separating data structures from the operations performed on them, but it had the issue of being highly complex and counter-intuitive to implement (requiring double dispatch).

Algebraic data types and pattern matching can replace Visitor for a closed set of data variants. They make it easier to check every variant when adding an operation; Visitor can make it easier to add operations without changing data types. Choose based on which side of the design is expected to grow.

**Modern Approach ([Rust](https://kenji.blog/en/p/programming-languages-history-paradigm-evolution/) Enums and Pattern Matching)**

```rust
// Algebraic Data Type (Enum with variants)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Using pattern matching instead of a Visitor class
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

With a closed set of variants, pattern matching can avoid the `accept`/`visit` double-dispatch chain. Exhaustiveness checks help only when the compiler can enumerate all variants.

### 3.4. Class-Based Singletons and DI Container Scopes

A class-based Singleton with a global access point such as `getInstance()` can hide dependencies and make testing harder. A shared instance is not automatically an anti-pattern; risks depend on how access and lifetime are managed.

In modern best practices, lifecycle management is handled using **Dependency Injection (DI)**.

```mermaid
graph TD
    A["DI Container"] -->|"Injects as Singleton"| B("Database Connection")
    A -->|"Injects as Singleton"| C("Logger")
    D["Service A"] -->|"Depends on"| B
    E["Service B"] -->|"Depends on"| B
```

DI containers such as Spring, NestJS, and Dagger/Hilt can manage a shared instance with a Singleton scope. This differs from a class providing its own global Singleton access point. Consider thread safety for shared objects when concurrent access is possible.

## 4. Design Patterns in [Functional Programming](https://kenji.blog/en/p/oop-vs-fp-vs-dop/)

Functional programming also has reusable design abstractions. Some, such as monads, have foundations in category theory, but not every functional pattern comes from category theory. Here we focus on how these abstractions compose computations in programs.

### 4.1. Controlling Side Effects with Monads

`Maybe`/`Option` can represent absence, while `Either`/`Result` can represent success or failure. A monadic `bind` composes computations that carry such a context. This is not a one-to-one replacement for Null Object or exception handling, and types alone do not contain every side effect.

For example, `Maybe` (or `Option`) represents a missing value, while `Either` (or `Result`) represents one of two outcomes, often a value or an error. Used as monads, they let us chain computations that account for absence or failure.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**Result Type in [Rust](https://kenji.blog/en/p/webassembly-wasm-current-future/) (Application of the Either [Monad](https://kenji.blog/en/p/functional-programming-concepts-pure-functions-monads/))**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Cannot divide by zero".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// Composition of error handling (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. GoF Patterns That Survived or Evolved Today

Not all GoF patterns have died out. Patterns active at architectural boundaries remain extremely important today.

1. **Facade**: The concept of providing a simple interface to a complex subsystem has scaled up as an [API Gateway](https://kenji.blog/en/p/microservices-architecture-bff-api-gateway/) (BFF: [Backend for Frontend](https://kenji.blog/en/p/microservices-architecture-bff-api-gateway/)) in microservices architecture.
2. **Adapter**: It is the keystone for keeping the system loosely coupled, acting as an integration with external systems or as "ports and adapters" in clean and hexagonal architectures.
3. **Decorator**: The GoF Decorator wraps an object to add behavior. Python decorators and TypeScript `@` decorators are language features that wrap or transform functions or classes. They share an idea, but are not the same implementation pattern.

## 6. Conclusion: Embracing the Paradigm Shift

The answer to the question, **"Is GoF outdated?"** is "YES for those absorbed as language features, NO as abstract design concepts."

Designs that once required dozens of lines of class hierarchies can now be expressed in a few lines of functions or enums in modern languages. We software engineers shouldn't cling to the forms of GoF (class diagrams and implementation methods), but rather focus on the essence of **"what they were trying to solve."**

Modern best practices are as follows:

- **Composition over inheritance (a universal truth from GoF)**
- **Functions over classes (utilization of first-class functions)**
- **Pattern matching and ADTs over the Visitor pattern**
- **DI containers over Singletons**
- **Immutability and pure functions over state mutation**

Design patterns aren't dead. They have just transformed into a more refined form along with the evolution of programming languages.

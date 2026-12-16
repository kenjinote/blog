---
title: "重新思考设计模式：GoF 过时了吗？现代的最佳实践"
description: "1994 年提出的 GoF 设计模式，在现代编程语言中是否仍然有效？结合函数式编程的影响和新范式，深入探讨现代设计的最佳实践。"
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

## 1. 引言：GoF 的束缚与解放

1994 年，软件工程历史上具有里程碑意义的书籍《设计模式：可复用面向对象软件的基础》（俗称： **GoF** 本）出版了。这本书将当时使用 C++ 和 Smalltalk 等语言进行面向对象设计的最佳实践归纳为 23 种模式，为全世界的开发者提供了共通的词汇。

然而，如今我们越来越常听到 **“GoF 模式已经过时了”** 这种主张。其背景在于编程语言的进化、函数式编程（FP）范式的普及，以及云原生分布式系统的崛起。

本文将结合代码示例和图解，深入探讨在现代软件开发中 GoF 模式处于怎样的地位，以及现代的最佳实践究竟是什么。

## 2. 什么是设计模式？为什么会产生？

设计模式是 **“针对在特定上下文中频繁出现的问题，提供的一种通用解决方案”** 。GoF 试图解决的许多问题，实际上也是为了弥补“当时语言功能不足”而采取的变通方案（次优解）。

有了一等函数，简单的 Strategy 可以作为函数传递。如果 Command 需要保存状态、排队或序列化，或支持撤销，它仍可作为对象。样板代码多少取决于语言和需求；GoF 模式不存在诸如 O(C × I) 这样的通用复杂度公式。

## 3. GoF 模式的现代重新评估与替代方案

在这里，我们将列举一些具代表性的 GoF 模式，并看看在现代语言（TypeScript, Kotlin, [Rust](https://kenji.blog/zh-cn/p/webassembly-wasm-current-future/) 等）中它们是如何被替代的。

### 3.1. Strategy 模式：被头等函数驱逐

`Strategy` 模式定义了一系列算法，并将每个算法封装起来，使它们可以相互替换。

简单的 Strategy 通常只需传递一个函数。若策略需要状态、多个操作或显式类型，类和接口仍然有用。

```java
// 接口定义
interface DiscountStrategy {
    double applyDiscount(double price);
}

// 具体策略的实现
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// 上下文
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

**现代方法（TypeScript / 函数式）**

在现代语言中，只需将函数本身作为参数传递（高阶函数）即可解决问题。不需要接口或类的层级结构。

```typescript
// 类型别名就足够了
type DiscountStrategy = (price: number) => number;

// 策略只是一个简单的函数
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// 上下文也是简单的函数或类
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// 使用示例
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Observer 模式：升华为 Reactive Programming

在状态发生变化时通知依赖对象的 `Observer` 模式，在现代 GUI 开发和异步处理中是不可或缺的，但其实现方式已经发生了巨大的演变。Rx (Reactive Extensions) 、Kotlin Flow 以及 Swift Combine 等库和框架承担了这一角色。

```mermaid
sequenceDiagram
    participant Subject as "数据源 (Flow/Observable)"
    participant Observer1 as "UI 组件"
    participant Observer2 as "日志系统"
    
    Subject->>Observer1: "状态更新(State A)"
    Subject->>Observer2: "状态更新(State A)"
    Note over Observer1: "自动重新渲染"
```

**传统的 GoF 方法** 中，需要将 Observer 注册到 Subject 中，并通过循环调用 `update()` 方法，这是一种比较繁琐的实现。

Kotlin Flow 等库和平台流 API 可以提供通知机制，因此应用通常无需从头自行实现。具体支持取决于语言和库。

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

由于语言级别支持异步流，因此不需要自己去实现通知机制。

### 3.3. Visitor 模式：模式匹配与代数数据类型 (ADT)

`Visitor` 模式是为了将数据结构与其上的操作分离而设计的模式，但它存在实现非常复杂且违反直觉（需要双重分派）的问题。

当变体集合是封闭的，代数数据类型和模式匹配可以替代 Visitor。新增变体时，它们便于检查是否覆盖所有情况；Visitor 通常便于在不改数据类型的前提下增加操作。选择取决于设计中哪一部分会扩展。

对封闭的变体集合，模式匹配可以避免 `accept`/`visit` 双重分派链。若编译器能枚举所有变体，穷尽性检查会很有帮助。

```rust
// 代数数据类型（带有变体的 Enum）
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// 使用模式匹配代替 Visitor 类
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

这样一来，就完全不需要链式的 `accept` 或 `visit` 方法，代码的意图变得更加清晰。编译器会检查穷尽性（是否处理了所有情况），因此安全性也得到了飞跃性的提升。

### 3.4. Singleton 模式：最糟糕的反模式？

带有 `getInstance()` 这类全局访问点的类式 Singleton 可能隐藏依赖并增加测试难度。共享实例本身并不必然是反模式；风险取决于访问方式和生命周期。

在现代的最佳实践中，我们使用 **依赖注入 (Dependency Injection: DI)** 来管理生命周期。

```mermaid
graph TD
    A["DI 容器"] -->|"作为单例注入"| B("数据库连接")
    A -->|"作为单例注入"| C("日志记录器")
    D["服务 A"] -->|"依赖于"| B
    E["服务 B"] -->|"依赖于"| B
```

Spring、NestJS、Dagger/Hilt 等 DI 容器可以管理 Singleton 作用域的共享实例。这与类自行提供全局 Singleton 访问点不同。还应根据需求考虑并发访问安全。

## 4. 函数式编程中的设计模式

函数式编程也有可复用的设计抽象。有些概念（如 Monad）源自范畴论，但并非所有函数式模式都由此而来。这里关注这些抽象如何组合程序中的计算。

### 4.1. 使用 [Monad](https://kenji.blog/zh-cn/p/functional-programming-concepts-pure-functions-monads/)（单子）控制副作用

`Maybe`/`Option` 可表示值缺失，`Either`/`Result` 可表示成功或失败。`bind` 用于连接携带此类上下文的计算。这并非对 Null Object 或异常处理的一对一替代，也不能把所有副作用都封装进类型。

`Maybe`（或 `Option`）表示值缺失；`Either`（或 `Result`）表示两种结果之一，常见的是值或错误。作为 Monad，它们可连接会考虑缺失或失败的计算。

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**[Rust](https://kenji.blog/zh-cn/p/webassembly-wasm-current-future/) 中的 Result 类型 (Either 单子的应用)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Cannot divide by zero".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// 错误处理的组合（flatMap / and_then）
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. 在现代依然存活，或者说已经进化的 GoF 模式

并非所有的 GoF 模式都已经消亡。在架构边界处活跃的模式，如今依然极其重要。

1. **Facade（外观）**: 为复杂的子系统提供简单接口的概念，在微服务架构中扩展为了 [API Gateway](https://kenji.blog/zh-cn/p/microservices-architecture-bff-api-gateway/)（BFF: [Backend for Frontend](https://kenji.blog/zh-cn/p/microservices-architecture-bff-api-gateway/)）。
2. **Adapter（适配器）**: 在与外部系统集成，或在整洁架构与六边形架构的“端口和适配器”中，作为保持系统松耦合的关键发挥着作用。
3. **Decorator**：GoF Decorator 包装对象以增加行为。Python 和 TypeScript 的 `@` 装饰器是语言功能，可包装或转换函数和类。两者思路相近，但机制并不相同。

## 6. 总结：拥抱范式转移

对于 **“GoF 是否已经过时了？”** 这个问题，答案是：“对于被吸收为语言特性的部分，答案是 YES；但作为设计的抽象概念，答案是 NO。”

曾经需要几十行类层次结构的设计，在现代语言中可以用几行函数或枚举类型来表达。我们软件工程师不应固执于 GoF 的形式（类图或实现方法），而应该关注他们 **“试图解决什么问题”** 的本质。

现代的最佳实践如下所示：

- **优先组合而非继承**，前提是它能降低职责间的耦合
- **简单单操作 Strategy 类可用函数替代**，无需状态或多个操作时
- **封闭数据变体使用 ADT 与模式匹配**；类型稳定而操作常变时可考虑 Visitor
- **通过 DI 管理生命周期，而非由全局 Singleton 类自行管理**
- **不可变性（Immutability）和纯函数优于状态的突变**

设计模式并没有消亡。它只是随着编程语言的进化，改变为了更加精炼的形态。

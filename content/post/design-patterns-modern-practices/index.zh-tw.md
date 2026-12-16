---
title: "重新思考設計模式：GoF 過時了嗎？現代最佳實踐"
description: "1994 年提出的 GoF 設計模式，在現代程式語言中仍然有效嗎？結合函數式編程的影響與新典範，深入探討現代設計的最佳實踐。"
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

## 1. 前言：GoF 的束縛與解放

1994 年，軟體工程歷史上具紀念碑意義的書籍《設計模式：可復用物件導向軟體的基礎》（通稱： **GoF** 書籍）出版了。這本書將當時使用 C++ 與 Smalltalk 等語言進行物件導向設計的最佳實踐彙整成 23 種模式，為全世界的開發者提供了共通的詞彙。

然而，現在越來越常聽到 **「GoF 模式已經過時了」** 這種主張。其背景在於程式語言的進化、函數式編程（FP）典範的普及，以及雲端原生分散式系統的崛起。

本文將結合程式碼範例與圖解，深入探討 GoF 模式在現代軟體開發中的定位，以及現代的最佳實踐究竟為何。

## 2. 設計模式是什麼？為什麼會誕生？

設計模式是 **「針對在特定情境下頻繁發生的問題，所提出的通用解決方案」** 。GoF 試圖解決的許多問題，其實也是為了彌補「當時語言功能不足」而採取的變通方案（Workaround）。

有了一級函式，簡單的 Strategy 可以作為函式傳遞。如果 Command 需要保存狀態、排入佇列或序列化，或支援復原，它仍可作為物件。樣板程式碼多少取決於語言與需求；GoF 模式沒有諸如 O(C × I) 的通用複雜度公式。

## 3. GoF 模式的現代重新評估與替代方案

在這裡，我們將探討具代表性的 GoF 模式，並觀察它們在現代語言（如 TypeScript、Kotlin、[Rust](https://kenji.blog/zh-tw/p/webassembly-wasm-current-future/) 等）中是如何被取代的。

### 3.1. Strategy 模式：被一級函式驅逐

`Strategy` 模式定義了演算法家族，將它們分別封裝起來，並使它們可以互相替換。

簡單的 Strategy 通常只需傳遞函式。若策略需要狀態、多個操作或明確型別，類別和介面仍有用。

```java
// 定義介面
interface DiscountStrategy {
    double applyDiscount(double price);
}

// 具體策略的實作
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// 文本（Context）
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

**現代的作法（TypeScript / 函數式）**

在現代語言中，只需將函式本身作為參數傳遞（高階函式）即可解決，不需要介面或類別的階層結構。

```typescript
// 型別別名就足夠了
type DiscountStrategy = (price: number) => number;

// 策略只是一個簡單的函式
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// 文本也是簡單的函式或類別
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// 使用範例
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Observer 模式：昇華為響應式編程（Reactive Programming）

將狀態的變化通知給依賴物件的 `Observer` 模式，在現代的 GUI 開發與非同步處理中是不可或缺的，但其實作方式已經有了大幅的進化。Rx (Reactive Extensions)、Kotlin Flow、Swift Combine 等函式庫與框架擔當了這個角色。

```mermaid
sequenceDiagram
    participant Subject as "資料來源 (Flow/Observable)"
    participant Observer1 as "UI 元件"
    participant Observer2 as "日誌系統"
    
    Subject->>Observer1: "狀態更新 (State A)"
    Subject->>Observer2: "狀態更新 (State A)"
    Note over Observer1: "自動重新渲染"
```

**傳統的 GoF 作法** 中，必須將 Observer 註冊到 Subject，並透過迴圈呼叫 `update()` 方法，這種實作非常繁瑣。

Kotlin Flow 等函式庫和平台串流 API 可以提供通知機制，因此應用程式通常無須從頭自行實作。實際支援取決於語言和函式庫。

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

由於語言層級支援非同步串流，因此不需要自行建立通知機制。

### 3.3. Visitor 模式：模式匹配（Pattern Matching）與代數資料型別（ADT）

`Visitor` 模式是為了將資料結構與其對應的處理分離而存在的模式，但它有一個問題：實作非常複雜且違反直覺（需要雙重分派 Double Dispatch）。

當變體集合封閉時，代數資料型別和模式比對可以取代 Visitor。新增變體時，它們便於檢查是否涵蓋所有情況；Visitor 通常便於在不修改資料型別的前提下新增操作。選擇取決於設計中哪一部分會擴充。

對封閉的變體集合，模式比對可以避免 `accept`/`visit` 雙重派送鏈。若編譯器能列舉所有變體，窮盡性檢查會很有幫助。

```rust
// 代數資料型別（帶有變體的 Enum）
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// 使用模式匹配取代 Visitor 類別
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

如此一來， `accept` 或 `visit` 方法的連鎖呼叫就完全不需要了，程式碼的意圖變得非常明確。編譯器會檢查網羅性（Exhaustiveness，是否處理了所有情況），因此安全性也獲得了飛躍性的提升。

### 3.4. Singleton 模式：最糟糕的反模式（Anti-pattern）？

帶有 `getInstance()` 這類全域存取點的類別式 Singleton 可能隱藏相依性並增加測試難度。共用實體本身不必然是反模式；風險取決於存取方式和生命週期。

在現代的最佳實踐中，我們使用 **依賴注入 (Dependency Injection: DI)** 來管理生命週期。

```mermaid
graph TD
    A["DI 容器"] -->|"以 Singleton 注入"| B("資料庫連線")
    A -->|"以 Singleton 注入"| C("日誌記錄器")
    D["服務 A"] -->|"依賴於"| B
    E["服務 B"] -->|"依賴於"| B
```

Spring、NestJS、Dagger/Hilt 等 DI 容器可以管理 Singleton 範圍的共用實體。這與類別自行提供全域 Singleton 存取點不同。也應依需求考量並行存取安全。

## 4. 函數式編程中的設計模式

函式式程式設計也有可重複使用的設計抽象。有些概念（例如 Monad）源自範疇論，但並非所有函式式模式都由此而來。此處著重這些抽象如何組合程式中的計算。

### 4.1. 透過 [Monad](https://kenji.blog/zh-tw/p/functional-programming-concepts-pure-functions-monads/)（單子）控制副作用

`Maybe`/`Option` 可表示值不存在，`Either`/`Result` 可表示成功或失敗。`bind` 用來串接帶有這類情境的計算。這不是對 Null Object 或例外處理的一對一替代，也無法把所有副作用都封裝進型別。

`Maybe`（或 `Option`）表示值不存在；`Either`（或 `Result`）表示兩種結果之一，常見的是值或錯誤。作為 Monad，它們可串接會考量不存在或失敗的計算。

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**[Rust](https://kenji.blog/zh-tw/p/webassembly-wasm-current-future/) 中的 Result 型別 (Either [Monad](https://kenji.blog/zh-tw/p/functional-programming-concepts-pure-functions-monads/) 的應用)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("無法除以零".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// 錯誤處理的組合（flatMap / and_then）
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. 至今仍存活或已進化的 GoF 模式

並非所有的 GoF 模式都已消亡。在架構邊界發揮作用的模式，至今依然極為重要。

1. **Facade（外觀）** : 為複雜的子系統提供簡單介面的概念，已擴展為微服務架構中的 [API Gateway](https://kenji.blog/zh-tw/p/microservices-architecture-bff-api-gateway/)（BFF: [Backend for Frontend](https://kenji.blog/zh-tw/p/microservices-architecture-bff-api-gateway/)）。
2. **Adapter（轉接器）** : 作為與外部系統整合，或在整潔架構（Clean Architecture）、六角架構中的「埠與轉接器（Ports and Adapters）」，是保持系統鬆散耦合的關鍵。
3. **Decorator**：GoF Decorator 包裝物件以新增行為。Python 和 TypeScript 的 `@` 裝飾器是語言功能，可包裝或轉換函式與類別。概念相近，但機制並不相同。

## 6. 總結：擁抱典範轉移

對於 **「GoF 過時了嗎？」** 這個問題的答案是：「對於已被吸收為語言功能的部分，答案是 YES；但作為設計的抽象概念，答案是 NO」。

過去需要數十行類別階層結構的設計，在現代語言中只需幾行函式或列舉即可表達。我們軟體工程師不應固執於 GoF 的形式（類別圖或實作方法），而應該關注他們 **「試圖解決什麼問題」** 的本質。

現代的最佳實踐如下：

- **優先組合而非繼承**，前提是能降低責任間的耦合
- **簡單單一操作的 Strategy 類別可用函式取代**，若不需要狀態或多個操作
- **封閉資料變體使用 ADT 與模式比對**；型別穩定而操作常變時可考慮 Visitor
- **透過 DI 管理生命週期，而非由全域 Singleton 類別自行管理**
- **不可變性（Immutability）與純函式優於狀態的變異**

設計模式並沒有死。它只是隨著程式語言的進化，轉變為更精煉的樣貌而已。

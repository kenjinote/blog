---
title: "디자인 패턴 재고: GoF는 구식인가? 현대의 베스트 프랙티스"
description: "1994년에 제창된 GoF 디자인 패턴. 현대의 모던 프로그래밍 언어에서 그것들은 아직 유효한가? 함수형 프로그래밍의 영향이나 새로운 패러다임을 교차하여 현대 설계의 베스트 프랙티스를 깊게 고찰합니다."
slug: "design-patterns-modern-practices"
date: "2026-09-21T02:58:36+09:00"
image: "eyecatch.jpg"
categories: ["architecture", "programming"]
tags:
  - "디자인 패턴"
  - "gof"
  - "함수형 프로그래밍"
  - "모던 언어"
---

## 1. 시작하며: GoF의 주술과 해방

1994년, 소프트웨어 공학의 역사에 있어서 기념비적인 서적 『객체지향에서의 재사용을 위한 디자인 패턴』(통칭: **GoF** 책)이 출판되었습니다. 이 책은 당시의 C++나 Smalltalk와 같은 언어를 사용한 객체지향 설계의 베스트 프랙티스를 23개의 패턴으로 카탈로그화하여, 전 세계의 개발자들에게 공통의 어휘를 제공했습니다.

하지만, 현재는 **"GoF 패턴은 구식이다"** 라는 주장을 듣는 경우가 늘어나고 있습니다. 그 배경에는 프로그래밍 언어의 진화, 함수형 프로그래밍(FP) 패러다임의 보급, 그리고 클라우드 네이티브한 분산 시스템의 대두가 있습니다.

본 기사에서는 현대의 소프트웨어 개발에서 GoF 패턴이 어떤 위치에 있는지, 그리고 현대의 베스트 프랙티스는 무엇인지를 코드 예제와 도해를 섞어가며 깊게 파고들어 보겠습니다.

## 2. 디자인 패턴이란 무엇인가? 왜 태어났는가?

디자인 패턴이란 **"특정 문맥에서 빈번하게 발생하는 문제에 대한 범용적인 해결책"** 입니다. GoF가 해결하고자 했던 문제의 대부분은 사실 '당시 언어 기능의 부족'을 보완하기 위한 워크어라운드(차선책)이기도 했습니다.

일급 함수가 있으면 간단한 Strategy는 함수로 전달할 수 있습니다. 상태를 보관하거나 큐에 넣거나 직렬화하거나 실행 취소를 지원해야 한다면 Command는 객체로 남을 수 있습니다. 보일러플레이트의 양은 언어와 요구사항에 따라 다르며, GoF 패턴 전체에 적용되는 O(C × I) 같은 일반 복잡도 공식은 없습니다.

## 3. GoF 패턴의 현대적 재평가와 대안

여기서는 대표적인 GoF 패턴을 살펴보고, 그것들이 현대의 모던 언어(TypeScript, Kotlin, [Rust](https://kenji.blog/ko/p/webassembly-wasm-current-future/) 등)에서 어떻게 대체되고 있는지를 보겠습니다.

### 3.1. Strategy 패턴: 일급 함수에 의한 구축

`Strategy` 패턴은 알고리즘군을 정의하고, 각각을 캡슐화하여 교환 가능하게 만드는 패턴입니다.

단순한 Strategy에는 함수를 전달하는 것만으로 충분한 경우가 많습니다. 상태, 여러 작업 또는 명시적인 타입이 필요하면 클래스와 인터페이스도 여전히 유용합니다.

```java
// 인터페이스 정의
interface DiscountStrategy {
    double applyDiscount(double price);
}

// 구체적인 전략 구현
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// 컨텍스트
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

**현대의 접근 방식 (TypeScript / 함수형)**

현대의 언어에서는 함수 자체를 인수로 전달하는(고차 함수) 것만으로 해결됩니다. 인터페이스나 클래스 계층은 필요하지 않습니다.

```typescript
// 타입 별칭으로 충분
type DiscountStrategy = (price: number) => number;

// 전략은 단순한 함수
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// 컨텍스트도 단순한 함수나 클래스
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// 사용 예
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Observer 패턴: Reactive Programming으로의 승화

상태의 변화를 의존하는 객체에 통지하는 `Observer` 패턴은 현대의 GUI 개발이나 비동기 처리에서 필수적이지만, 구현 방법은 크게 진화했습니다. Rx(Reactive Extensions)나 Kotlin Flow, Swift Combine과 같은 라이브러리/프레임워크가 그 역할을 담당하고 있습니다.

```mermaid
sequenceDiagram
    participant Subject as "데이터 소스 (Flow/Observable)"
    participant Observer1 as "UI 컴포넌트"
    participant Observer2 as "로깅 시스템"
    
    Subject->>Observer1: "상태 갱신 (State A)"
    Subject->>Observer2: "상태 갱신 (State A)"
    Note over Observer1: "자동으로 리렌더링"
```

**기존의 GoF적 접근 방식** 에서는 Subject에 Observer를 등록하고 루프를 돌며 `update()` 메서드를 호출하는 촌스러운 구현이 필요했습니다.

Kotlin Flow 같은 라이브러리와 플랫폼별 스트림 API가 알림 메커니즘을 제공하므로 애플리케이션이 이를 처음부터 직접 구현할 필요가 없는 경우가 많습니다. 지원 범위는 언어와 라이브러리에 따라 다릅니다.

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

언어 수준에서 비동기 스트림이 지원되기 때문에, 자체적으로 통지 메커니즘을 만들 필요는 없습니다.

### 3.3. Visitor 패턴: 패턴 매칭과 대수적 데이터 타입 (ADT)

`Visitor` 패턴은 데이터 구조와 그에 대한 처리를 분리하기 위한 패턴이지만, 구현이 매우 복잡하고 직관에 반하는(더블 디스패치를 필요로 하는) 문제가 있었습니다.

변형의 집합이 닫혀 있다면 대수적 데이터 타입과 패턴 매칭으로 Visitor를 대체할 수 있습니다. 새 변형을 추가할 때 모든 경우를 확인하기 쉽고, Visitor는 데이터 타입을 바꾸지 않고 작업을 추가하기 쉽습니다. 어느 쪽을 택할지는 설계에서 확장될 부분에 달려 있습니다.

닫힌 변형 집합에서는 패턴 매칭으로 `accept`/`visit` 이중 디스패치 체인을 피할 수 있습니다. 컴파일러가 모든 변형을 열거할 수 있으면 완전성 검사가 도움이 됩니다.

```rust
// 대수적 데이터 타입 (배리언트를 가지는 Enum)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Visitor 클래스 대신 패턴 매칭을 사용
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

이처럼, `accept` 나 `visit` 메서드의 연쇄는 완전히 불필요해지며, 코드의 의도가 명확해집니다. 컴파일러가 망라성(모든 케이스가 처리되었는지)을 체크해주기 때문에, 안전성도 비약적으로 향상됩니다.

### 3.4. Singleton 패턴: 최악의 안티 패턴인가?

`getInstance()` 같은 전역 접근점을 가진 클래스 기반 Singleton은 의존성을 숨기고 테스트를 어렵게 할 수 있습니다. 인스턴스 공유 자체가 항상 안티패턴인 것은 아니며, 위험은 접근 방식과 수명에 달려 있습니다.

현대의 베스트 프랙티스에서는 **의존성 주입 (Dependency Injection: DI)** 을 사용하여 라이프사이클을 관리합니다.

```mermaid
graph TD
    A["DI 컨테이너"] -->|"싱글톤으로 주입"| B("데이터베이스 연결")
    A -->|"싱글톤으로 주입"| C("로거")
    D["서비스 A"] -->|"의존"| B
    E["서비스 B"] -->|"의존"| B
```

Spring, NestJS, Dagger/Hilt 같은 DI 컨테이너는 Singleton 범위의 공유 인스턴스를 관리할 수 있습니다. 이는 클래스가 자체 전역 Singleton 접근점을 제공하는 것과 다릅니다. 동시 접근의 안전성도 요구사항에 따라 고려해야 합니다.

## 4. 함수형 프로그래밍에서의 디자인 패턴

함수형 프로그래밍에도 재사용 가능한 설계 추상화가 있습니다. Monad처럼 범주론에 뿌리를 둔 개념도 있지만, 모든 함수형 패턴이 범주론에서 나온 것은 아닙니다. 여기서는 프로그램에서 계산을 합성하는 방법에 초점을 둡니다.

### 4.1. [Monad](https://kenji.blog/ko/p/functional-programming-concepts-pure-functions-monads/)(모나드)에 의한 부수 효과의 제어

`Maybe`/`Option`은 값의 부재를, `Either`/`Result`는 성공 또는 실패를 나타낼 수 있습니다. `bind`는 이런 문맥을 가진 계산을 연결합니다. 이는 Null Object나 예외 처리를 일대일로 대체하지 않으며, 모든 부작용을 타입에 가두지도 않습니다.

`Maybe`(또는 `Option`)는 값의 부재를, `Either`(또는 `Result`)는 두 결과 중 하나, 흔히 값 또는 오류를 나타냅니다. Monad로서 부재나 실패를 고려하는 계산을 연결합니다.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**[Rust](https://kenji.blog/ko/p/webassembly-wasm-current-future/)에서의 Result 타입 (Either 모나드의 응용)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("0으로 나눌 수 없습니다".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// 에러 핸들링의 합성 (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. 현대에도 살아남았거나, 혹은 진화한 GoF 패턴

모든 GoF 패턴이 사멸한 것은 아닙니다. 아키텍처의 경계에서 활약하는 패턴은 지금도 지극히 중요합니다.

1. **Facade(파사드)**: 복잡한 서브시스템에 대한 심플한 인터페이스를 제공하는 개념은 마이크로서비스 아키텍처에서 [API Gateway](https://kenji.blog/ko/p/microservices-architecture-bff-api-gateway/)(BFF: [Backend for Frontend](https://kenji.blog/ko/p/microservices-architecture-bff-api-gateway/))로서 스케일 업하고 있습니다.
2. **Adapter(어댑터)**: 외부 시스템과의 통합이나, 클린 아키텍처/헥사고날 아키텍처에서의 '포트와 어댑터'로서 시스템을 느슨하게 결합 상태로 유지하기 위한 핵심이 되고 있습니다.
3. **Decorator**: GoF Decorator는 객체를 감싸 동작을 추가합니다. Python 및 TypeScript의 `@` 데코레이터는 함수나 클래스를 감싸거나 변환하는 언어 기능입니다. 발상은 비슷하지만 메커니즘은 동일하지 않습니다.

## 6. 요약: 패러다임 시프트를 수용하기

**"GoF는 구식인가?"** 라는 질문에 대한 대답은 "언어의 기능으로서 흡수된 것들에 대해서는 YES, 설계의 추상적인 개념으로서는 NO"입니다.

과거 수십 줄의 클래스 계층을 필요로 했던 설계는 현대의 언어에서 몇 줄의 함수나 열거형으로 표현할 수 있게 되었습니다. 우리 소프트웨어 엔지니어는 GoF의 형태(클래스 다이어그램이나 구현 방법)에 집착할 것이 아니라, 그들이 **"무엇을 해결하려고 했는가"** 라는 본질에 눈을 돌려야 합니다.

현대의 베스트 프랙티스는 다음과 같습니다.

- **상속보다 컴포지션**, 책임 간 결합을 줄이는 경우
- **단일 작업 Strategy 클래스보다 함수**, 상태나 여러 작업이 필요하지 않은 경우
- **닫힌 데이터 변형에는 ADT와 패턴 매칭**; 작업이 변하고 타입이 안정적이면 Visitor도 적합
- **직접 관리하는 전역 Singleton 클래스보다 DI를 통한 생명주기 관리**
- **상태의 뮤테이션보다는 불변성 (Immutability)과 순수 함수**

디자인 패턴은 죽지 않았습니다. 그것은 프로그래밍 언어의 진화와 함께, 더 세련된 모습으로 형태를 바꾸었을 뿐입니다.

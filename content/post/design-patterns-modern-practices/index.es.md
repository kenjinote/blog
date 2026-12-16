---
title: "Reconsiderando los Patrones de Diseño: ¿GoF está obsoleto? Mejores prácticas modernas"
description: "Patrones de diseño GoF propuestos en 1994. ¿Siguen siendo válidos en los lenguajes de programación modernos de hoy en día? Exploramos en profundidad las mejores prácticas del diseño moderno, incluyendo el impacto de la programación funcional y nuevos paradigmas."
slug: "design-patterns-modern-practices"
date: "2026-09-21T02:58:36+09:00"
image: "eyecatch.jpg"
categories: ["architecture", "programming"]
tags:
  - "patrones-de-diseno"
  - "gof"
  - "programacion-funcional"
  - "lenguajes-modernos"
---

## 1. Introducción: La maldición de GoF y su liberación

En 1994, se publicó un libro monumental en la historia de la ingeniería de software: "Patrones de Diseño: Elementos de Software Orientado a Objetos Reutilizable" (comúnmente conocido como el libro **GoF**). Este libro catalogó las mejores prácticas de diseño orientado a objetos utilizando lenguajes de la época como C++ y Smalltalk en 23 patrones, proporcionando un vocabulario común a los desarrolladores de todo el mundo.

Sin embargo, hoy en día se escucha cada vez más la afirmación de que **"los patrones GoF están obsoletos"**. Detrás de esto está la evolución de los lenguajes de programación, la popularización del paradigma de la programación funcional (FP) y el surgimiento de sistemas distribuidos nativos de la nube.

En este artículo, profundizaremos en la posición de los patrones GoF en el desarrollo de software moderno y cuáles son las mejores prácticas actuales, utilizando ejemplos de código e ilustraciones.

## 2. ¿Qué son los patrones de diseño? ¿Por qué surgieron?

Un patrón de diseño es **"una solución general a un problema que ocurre con frecuencia en un contexto específico"**. Muchos de los problemas que GoF intentó resolver eran, de hecho, soluciones alternativas (workarounds) para compensar la "falta de características de los lenguajes en ese momento".

Con funciones de primera clase, una Strategy sencilla puede pasarse como función. Un Command puede seguir siendo un objeto si debe conservar estado, ponerse en cola o serializarse, o permitir deshacer operaciones. El código repetitivo depende del lenguaje y los requisitos; no existe una fórmula general de complejidad como O(C × I) para los patrones GoF.

## 3. Reevaluación moderna de los patrones GoF y alternativas

Aquí tomaremos algunos patrones GoF representativos y veremos cómo han sido reemplazados en lenguajes modernos (TypeScript, Kotlin, [Rust](https://kenji.blog/es/p/webassembly-wasm-current-future/), etc.).

### 3.1. Patrón Strategy: Desplazado por las funciones de primera clase

El patrón `Strategy` define una familia de algoritmos, los encapsula individualmente y los hace intercambiables.

Para una Strategy sencilla, a menudo basta con pasar una función. Las clases y las interfaces siguen siendo útiles si la estrategia necesita estado, varias operaciones o un tipo explícito.

```java
// Definición de la interfaz
interface DiscountStrategy {
    double applyDiscount(double price);
}

// Implementación concreta de la estrategia
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// Contexto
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

**Enfoque moderno (TypeScript / Funcional)**

En los lenguajes modernos, simplemente se resuelve pasando la función en sí como argumento (funciones de orden superior). No se necesitan jerarquías de interfaces o clases.

```typescript
// Un alias de tipo es suficiente
type DiscountStrategy = (price: number) => number;

// La estrategia es solo una función
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// El contexto también es una clase o función simple
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// Ejemplo de uso
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Patrón Observer: Sublimación a la Programación Reactiva

El patrón `Observer`, que notifica los cambios de estado a los objetos dependientes, es esencial en el desarrollo de GUI moderno y el procesamiento asíncrono, pero su método de implementación ha evolucionado enormemente. Bibliotecas y marcos como Rx (Reactive Extensions), Kotlin Flow y Swift Combine han asumido este papel.

```mermaid
sequenceDiagram
    participant Subject as "Fuente de Datos (Flow/Observable)"
    participant Observer1 as "Componente UI"
    participant Observer2 as "Sistema de Logging"
    
    Subject->>Observer1: "Actualización de estado (State A)"
    Subject->>Observer2: "Actualización de estado (State A)"
    Note over Observer1: "Re-renderizado automático"
```

En el **enfoque tradicional estilo GoF**, se requería una implementación engorrosa de registrar el Observer en el Subject y ejecutar un bucle para llamar al método `update()`.

Bibliotecas como Kotlin Flow y las API de flujos de cada plataforma pueden proporcionar mecanismos de notificación, por lo que muchas aplicaciones no necesitan implementarlos desde cero. El soporte depende del lenguaje y sus bibliotecas.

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

Dado que los flujos (streams) asíncronos son compatibles a nivel del lenguaje, no hay necesidad de crear un mecanismo de notificación propio.

### 3.3. Patrón Visitor: Pattern Matching y Tipos de Datos Algebraicos (ADT)

El patrón `Visitor` es un patrón para separar una estructura de datos del procesamiento que se realiza en ella, pero tenía el problema de que su implementación era extremadamente compleja y contraintuitiva (requería despacho doble).

Los tipos algebraicos y la coincidencia de patrones pueden sustituir a Visitor cuando el conjunto de variantes está cerrado. Facilitan comprobar que se contemplan todas las variantes al añadir una; Visitor suele facilitar añadir operaciones sin cambiar los tipos. La elección depende de qué parte del diseño vaya a crecer.

Con un conjunto cerrado de variantes, la coincidencia de patrones puede evitar la cadena de doble despacho `accept`/`visit`. Las comprobaciones de exhaustividad ayudan cuando el compilador puede enumerar todas las variantes.

```rust
// Tipos de datos algebraicos (Enum con variantes)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Usar pattern matching en lugar de la clase Visitor
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

De esta manera, el encadenamiento de métodos `accept` y `visit` es completamente innecesario y la intención del código se vuelve clara. La seguridad también mejora drásticamente ya que el compilador comprueba la exhaustividad (si se manejan todos los casos).

### 3.4. Patrón Singleton: ¿El peor antipatrón?

Un Singleton basado en una clase con un punto de acceso global como `getInstance()` puede ocultar dependencias y dificultar las pruebas. Compartir una instancia no es automáticamente un antipatrón; el riesgo depende del acceso y del ciclo de vida.

En las mejores prácticas modernas, el ciclo de vida se gestiona utilizando **Inyección de Dependencias (Dependency Injection: DI)**.

```mermaid
graph TD
    A["Contenedor DI"] -->|"Inyecta como Singleton"| B("Conexión a Base de Datos")
    A -->|"Inyecta como Singleton"| C("Logger")
    D["Servicio A"] -->|"Depende de"| B
    E["Servicio B"] -->|"Depende de"| B
```

Los contenedores de DI como Spring, NestJS y Dagger/Hilt pueden gestionar una instancia compartida con alcance Singleton. Esto difiere de una clase que ofrece su propio punto de acceso global. La seguridad ante accesos concurrentes también depende de los requisitos.

## 4. Patrones de Diseño en la Programación Funcional

La programación funcional también cuenta con abstracciones de diseño reutilizables. Algunas, como las mónadas, tienen raíces en la teoría de categorías, pero no todos los patrones funcionales derivan de ella. Aquí nos centramos en cómo componer cálculos en programas.

### 4.1. Control de efectos secundarios mediante [Monad](https://kenji.blog/es/p/functional-programming-concepts-pure-functions-monads/) (Mónada)

`Maybe`/`Option` puede representar la ausencia de un valor y `Either`/`Result`, un resultado correcto o erróneo. `bind` permite encadenar cálculos que llevan ese contexto. No sustituye uno a uno al patrón Null Object ni al manejo de excepciones, ni encapsula todos los efectos secundarios en los tipos.

`Maybe` (u `Option`) representa un valor ausente; `Either` (o `Result`), uno de dos resultados, a menudo un valor o un error. Como mónadas, permiten encadenar cálculos que tienen en cuenta la ausencia o el fallo.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**El tipo Result en [Rust](https://kenji.blog/es/p/webassembly-wasm-current-future/) (Aplicación de la mónada Either)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Cannot divide by zero".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// Composición del manejo de errores (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. Patrones GoF que sobreviven o han evolucionado hoy en día

No todos los patrones de GoF han muerto. Los patrones que desempeñan un papel en los límites de la arquitectura siguen siendo extremadamente importantes en la actualidad.

1. **Facade (Fachada)**: El concepto de proporcionar una interfaz simple para un subsistema complejo se ha ampliado como [API Gateway](https://kenji.blog/es/p/microservices-architecture-bff-api-gateway/) (BFF: [Backend for Frontend](https://kenji.blog/es/p/microservices-architecture-bff-api-gateway/)) en la arquitectura de microservicios.
2. **Adapter (Adaptador)**: Sirve como eje para mantener sistemas débilmente acoplados, en la integración con sistemas externos y como "puertos y adaptadores" en la Arquitectura Limpia (Clean Architecture) o Arquitectura Hexagonal.
3. **Decorator**: El Decorator de GoF envuelve un objeto para añadir comportamiento. Los decoradores `@` de Python y TypeScript son funciones del lenguaje que envuelven o transforman funciones y clases. La idea es similar, pero los mecanismos no son idénticos.

## 6. Conclusión: Aceptando el cambio de paradigma

La respuesta a la pregunta **"¿Están obsoletos los patrones GoF?"** es "SÍ, para los que han sido absorbidos como características del lenguaje, pero NO como conceptos abstractos de diseño".

Los diseños que antes requerían docenas de líneas de jerarquía de clases ahora se pueden expresar en unas pocas líneas de funciones o enumeraciones en los lenguajes modernos. Nosotros, como ingenieros de software, no deberíamos aferrarnos a la forma de GoF (diagramas de clases y métodos de implementación), sino centrarnos en la esencia de **"lo que intentaban resolver"**.

Las mejores prácticas modernas son las siguientes:

- **Composición en lugar de herencia**, cuando reduce el acoplamiento entre responsabilidades
- **Funciones en lugar de clases Strategy de una sola operación**, si no hacen falta estado ni varias operaciones
- **ADT y coincidencia de patrones para variantes cerradas**; Visitor encaja con tipos estables y operaciones cambiantes
- **Gestión del ciclo de vida mediante DI en lugar de clases Singleton globales autogestionadas**
- **Inmutabilidad (Immutability) y funciones puras en lugar de la mutación del estado**

Los patrones de diseño no están muertos. Simplemente se han transformado en una forma más refinada con la evolución de los lenguajes de programación.

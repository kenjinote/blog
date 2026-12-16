---
title: "Revisão dos Padrões de Projeto: o GoF está obsoleto? Melhores práticas modernas"
description: "Padrões de projeto GoF propostos em 1994. Eles ainda são válidos nas linguagens de programação modernas de hoje? Exploramos as melhores práticas do design moderno, incorporando o impacto da programação funcional e novos paradigmas."
slug: "design-patterns-modern-practices"
date: "2026-09-21T02:58:36+09:00"
image: "eyecatch.jpg"
categories: ["architecture", "programming"]
tags:
  - "padroes-de-projeto"
  - "gof"
  - "programacao-funcional"
  - "linguagens-modernas"
---

## 1. Introdução: O feitiço e a libertação do GoF

Em 1994, foi publicado o livro monumental na história da engenharia de software, "Design Patterns: Elements of Reusable [Object-Oriented](https://kenji.blog/pt/p/oop-vs-fp-vs-dop/) Software" (comumente conhecido como o livro **GoF**). Este livro catalogou as melhores práticas de design orientado a objetos usando linguagens da época como C++ e Smalltalk em 23 padrões, fornecendo um vocabulário comum para desenvolvedores em todo o mundo.

No entanto, hoje em dia, ouvimos cada vez mais a afirmação de que **"os padrões GoF estão obsoletos"**. Por trás disso está a evolução das linguagens de programação, a popularização do paradigma da programação funcional (FP) e a ascensão de sistemas distribuídos nativos da nuvem.

Neste artigo, aprofundaremos a posição dos padrões GoF no desenvolvimento de software moderno e quais são as melhores práticas atuais, com exemplos de código e ilustrações.

## 2. O que são Padrões de Projeto? Por que eles nasceram?

Padrões de projeto são **"soluções gerais para problemas que ocorrem frequentemente em contextos específicos"**. Muitos dos problemas que o GoF tentou resolver eram, na verdade, soluções alternativas (workarounds) para compensar a "falta de recursos das linguagens da época".

Com funções de primeira classe, uma Strategy simples pode ser passada como função. Um Command ainda pode ser um objeto se precisar guardar estado, entrar em fila ou ser serializado, ou oferecer desfazer. A quantidade de código repetitivo depende da linguagem e dos requisitos; não há uma fórmula geral de complexidade como O(C × I) para os padrões GoF.

## 3. Reavaliação moderna e alternativas dos padrões GoF

Aqui, abordaremos alguns padrões GoF representativos e veremos como eles estão sendo substituídos em linguagens modernas (TypeScript, Kotlin, [Rust](https://kenji.blog/pt/p/webassembly-wasm-current-future/), etc.).

### 3.1. Padrão Strategy: Eliminação por funções de primeira classe

O padrão `Strategy` define uma família de algoritmos, encapsula cada um deles e os torna intercambiáveis.

Para uma Strategy simples, muitas vezes basta passar uma função. Classes e interfaces continuam úteis quando a estratégia precisa de estado, várias operações ou um tipo explícito.

```java
// Definição da interface
interface DiscountStrategy {
    double applyDiscount(double price);
}

// Implementação da estratégia concreta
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

**Abordagem moderna (TypeScript / Funcional)**

Em linguagens modernas, isso é resolvido apenas passando a própria função como argumento (funções de ordem superior). Hierarquias de interfaces e classes são desnecessárias.

```typescript
// Um alias de tipo é suficiente
type DiscountStrategy = (price: number) => number;

// A estratégia é apenas uma função
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// O contexto também é uma função ou classe simples
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// Exemplo de uso
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Padrão Observer: Elevação para Programação Reativa

O padrão `Observer`, que notifica objetos dependentes sobre mudanças de estado, é essencial no desenvolvimento de GUIs modernas e no processamento assíncrono, mas sua implementação evoluiu muito. Bibliotecas e frameworks como Rx (Reactive Extensions), Kotlin Flow e Swift Combine assumiram esse papel.

```mermaid
sequenceDiagram
    participant Subject as "Fonte de dados (Flow/Observable)"
    participant Observer1 as "Componente UI"
    participant Observer2 as "Sistema de logging"
    
    Subject->>Observer1: "Atualização de estado (State A)"
    Subject->>Observer2: "Atualização de estado (State A)"
    Note over Observer1: "Renderização automática"
```

**Na abordagem tradicional do GoF**, era necessária uma implementação deselegante onde o Observer era registrado no Subject, e iterava-se um loop para chamar o método `update()`.

Bibliotecas como Kotlin Flow e APIs de fluxo da plataforma podem fornecer mecanismos de notificação; assim, muitas vezes a aplicação não precisa implementá-los do zero. O suporte varia conforme a linguagem e as bibliotecas.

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

Como fluxos assíncronos são suportados no nível da linguagem, não há necessidade de criar seu próprio mecanismo de notificação.

### 3.3. Padrão Visitor: Correspondência de padrões e Tipos de Dados Algébricos (ADT)

O padrão `Visitor` separa a estrutura de dados das operações sobre ela, mas tinha o problema de sua implementação ser extremamente complexa e contra-intuitiva (exigindo double dispatch).

Tipos algébricos e pattern matching podem substituir Visitor quando o conjunto de variantes é fechado. Eles facilitam verificar todas as variantes ao adicionar uma; Visitor costuma facilitar adicionar operações sem mudar os tipos. A escolha depende de qual parte do projeto deve evoluir.

Com um conjunto fechado de variantes, o pattern matching pode evitar a cadeia de double dispatch `accept`/`visit`. Verificações de exaustividade ajudam quando o compilador consegue enumerar todas as variantes.

```rust
// Tipo de dados algébrico (Enum com variantes)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Uso de pattern match em vez da classe Visitor
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

Dessa forma, a cadeia de chamadas aos métodos `accept` e `visit` torna-se completamente desnecessária, e a intenção do código fica clara. A segurança também melhora drasticamente, pois o compilador verifica a exaustividade (se todos os casos foram tratados).

### 3.4. Padrão Singleton: O pior antipadrão?

Um Singleton baseado em classe com um ponto de acesso global como `getInstance()` pode ocultar dependências e dificultar testes. Compartilhar uma instância não é automaticamente um antipadrão; o risco depende do acesso e do ciclo de vida.

Nas melhores práticas modernas, a **Injeção de Dependência (Dependency Injection: DI)** é usada para gerenciar o ciclo de vida.

```mermaid
graph TD
    A["DI Container"] -->|"Injeta como Singleton"| B("Conexão com Banco de Dados")
    A -->|"Injeta como Singleton"| C("Logger")
    D["Serviço A"] -->|"Depende de"| B
    E["Serviço B"] -->|"Depende de"| B
```

Contêineres DI como Spring, NestJS e Dagger/Hilt podem gerenciar uma instância compartilhada com escopo Singleton. Isso difere de uma classe que fornece seu próprio ponto global de acesso. A segurança em acessos concorrentes também depende dos requisitos.

## 4. Padrões de projeto na Programação Funcional

A programação funcional também possui abstrações de projeto reutilizáveis. Algumas, como monads, têm raízes na teoria das categorias, mas nem todo padrão funcional deriva dela. Aqui o foco é como compor computações em programas.

### 4.1. Controle de efeitos colaterais com [Monad](https://kenji.blog/pt/p/functional-programming-concepts-pure-functions-monads/)

`Maybe`/`Option` pode representar a ausência de um valor, e `Either`/`Result`, sucesso ou falha. `bind` encadeia computações que carregam esse contexto. Isso não substitui Null Object ou tratamento de exceções de forma direta, nem confina todos os efeitos colaterais aos tipos.

`Maybe` (ou `Option`) representa um valor ausente; `Either` (ou `Result`), um de dois resultados, geralmente um valor ou erro. Como monads, permitem encadear computações que consideram ausência ou falha.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**Tipo Result em [Rust](https://kenji.blog/pt/p/webassembly-wasm-current-future/) (Aplicação da mônada Either)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Cannot divide by zero".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// Composição do tratamento de erros (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. Padrões GoF que sobrevivem ou evoluíram até hoje

Nem todos os padrões GoF morreram. Padrões que operam nas fronteiras da arquitetura continuam sendo de extrema importância.

1. **Facade**: O conceito de fornecer uma interface simples para um subsistema complexo escalou como um [API Gateway](https://kenji.blog/pt/p/microservices-architecture-bff-api-gateway/) (BFF: [Backend for Frontend](https://kenji.blog/pt/p/microservices-architecture-bff-api-gateway/)) em arquiteturas de microsserviços.
2. **Adapter**: É a chave para manter o baixo acoplamento do sistema, integrando sistemas externos e atuando como "portas e adaptadores" na arquitetura limpa e hexagonal.
3. **Decorator**: O Decorator GoF envolve um objeto para acrescentar comportamento. Decorators `@` do Python e TypeScript são recursos da linguagem que envolvem ou transformam funções e classes. A ideia é semelhante, mas os mecanismos não são idênticos.

## 6. Conclusão: Aceitando a mudança de paradigma

A resposta à pergunta **"O GoF está obsoleto?"** é "SIM, para os recursos absorvidos pelas linguagens, e NÃO, como conceitos abstratos de design".

Os designs que antes exigiam dezenas de linhas de hierarquia de classes podem agora ser expressos com algumas linhas de funções ou enums nas linguagens modernas. Como engenheiros de software, não devemos nos apegar às formas do GoF (diagramas de classes ou métodos de implementação), mas sim focar na essência do que eles **"tentavam resolver"**.

As melhores práticas modernas são as seguintes:

- **Composição em vez de herança**, quando reduz o acoplamento entre responsabilidades
- **Funções em vez de classes Strategy de uma única operação**, quando estado ou várias operações não são necessários
- **ADT e pattern matching para variantes fechadas**; Visitor é adequado a tipos estáveis com operações variáveis
- **Gerenciamento do ciclo de vida por DI em vez de classes Singleton globais autogeridas**
- **Imutabilidade e funções puras sobre a mutação de estado**

Os padrões de projeto não estão mortos. Eles apenas se transformaram em formas mais refinadas, acompanhando a evolução das linguagens de programação.

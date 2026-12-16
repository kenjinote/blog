---
title: "Repenser les Patrons de Conception : Le GoF est-il Obsolète ? Meilleures Pratiques Modernes"
description: "Les patrons de conception GoF introduits en 1994. Sont-ils toujours valides dans les langages de programmation modernes d'aujourd'hui ? Nous examinerons en profondeur les meilleures pratiques de conception modernes, en intégrant l'impact de la programmation fonctionnelle et des nouveaux paradigmes."
slug: "design-patterns-modern-practices"
date: "2026-09-21T02:58:36+09:00"
image: "eyecatch.jpg"
categories: ["architecture", "programming"]
tags:
  - "patrons-de-conception"
  - "gof"
  - "programmation-fonctionnelle"
  - "langages-modernes"
---

## 1. Introduction : La malédiction et la libération du GoF

En 1994, un livre monumental dans l'histoire du génie logiciel, « Design Patterns: Elements of Reusable [Object-Oriented](https://kenji.blog/fr/p/oop-vs-fp-vs-dop/) Software » (communément appelé le livre **GoF**), a été publié. Ce livre cataloguait les meilleures pratiques de la conception orientée objet utilisant des langages de l'époque tels que C++ et Smalltalk en 23 patrons, fournissant un vocabulaire commun aux développeurs du monde entier.

Cependant, aujourd'hui, on entend de plus en plus l'argument selon lequel **« les patrons GoF sont obsolètes »**. En arrière-plan se trouvent l'évolution des langages de programmation, la propagation du paradigme de la programmation fonctionnelle (PF) et l'essor des systèmes distribués cloud-native.

Dans cet article, nous explorerons en profondeur la position des patrons GoF dans le développement de logiciels contemporain et quelles sont les meilleures pratiques modernes, à l'aide d'exemples de code et de diagrammes.

## 2. Que sont les patrons de conception ? Pourquoi sont-ils nés ?

Les patrons de conception sont **« des solutions générales à des problèmes qui surviennent fréquemment dans un contexte donné »**. La plupart des problèmes que le GoF tentait de résoudre étaient en fait des solutions de contournement (workarounds) pour compenser le « manque de fonctionnalités des langages de l'époque ».

Avec des fonctions de première classe, une Strategy simple peut souvent être passée comme fonction. Une Command peut rester un objet si elle doit conserver un état, être mise en file ou sérialisée, ou permettre une annulation. Le code répétitif dépend du langage et des besoins ; il n’existe pas de formule générale telle que O(C × I) pour les patrons GoF.

## 3. Réévaluation moderne des patrons GoF et alternatives

Ici, nous examinerons certains patrons GoF représentatifs et comment ils ont été remplacés dans les langages modernes (TypeScript, Kotlin, [Rust](https://kenji.blog/fr/p/webassembly-wasm-current-future/), etc.).

### 3.1. Patron Strategy : souvent simplifié par les fonctions de première classe

Le patron `Strategy` définit une famille d'algorithmes, encapsule chacun d'eux et les rend interchangeables.

**L'approche GoF traditionnelle (style [Java](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/))**

```java
// Définition de l'interface
interface DiscountStrategy {
    double applyDiscount(double price);
}

// Implémentation de la stratégie concrète
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// Contexte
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

**L'approche moderne (TypeScript / Fonctionnelle)**

Pour une Strategy simple, passer une fonction suffit souvent. Classes et interfaces restent utiles si une stratégie a besoin d’un état, de plusieurs opérations ou d’un type explicite.

```typescript
// Un alias de type suffit
type DiscountStrategy = (price: number) => number;

// La stratégie est une simple fonction
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// Le contexte est aussi une fonction ou une classe simple
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// Exemple d'utilisation
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Le patron Observer : Sublimation vers la Programmation Réactive

Le patron `Observer`, qui notifie les objets dépendants des changements d'état, est essentiel dans le développement d'interfaces utilisateur (GUI) modernes et le traitement asynchrone, mais la méthode d'implémentation a considérablement évolué. Des bibliothèques et frameworks tels que Rx (Reactive Extensions), Kotlin Flow et Swift Combine assument désormais ce rôle.

```mermaid
sequenceDiagram
    participant Subject as "Source de données (Flow/Observable)"
    participant Observer1 as "Composant UI"
    participant Observer2 as "Système de journalisation"
    
    Subject->>Observer1: "Mise à jour de l'état (State A)"
    Subject->>Observer2: "Mise à jour de l'état (State A)"
    Note over Observer1: "Re-rendu automatique"
```

Dans **l'approche GoF traditionnelle**, une implémentation lourde était nécessaire pour enregistrer l'Observer auprès du Subject et utiliser une boucle pour appeler la méthode `update()`.

**L'approche moderne (Kotlin Flow)**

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

Des bibliothèques comme Kotlin Flow et les API de flux des plateformes peuvent fournir des mécanismes de notification ; les applications n’ont donc souvent pas à les réimplémenter. Les possibilités varient selon le langage et les bibliothèques.

### 3.3. Patron Visitor : quand les ADT et le pattern matching conviennent

Le patron `Visitor` est un patron pour séparer les structures de données du traitement qui leur est appliqué, mais il présentait le problème d'avoir une implémentation très complexe et contre-intuitive (nécessitant un double dispatch).

Les ADT et le pattern matching peuvent remplacer Visitor lorsque l’ensemble des variantes est fermé. Ils facilitent la vérification de chaque variante lors de l’ajout d’une opération ; Visitor facilite souvent l’ajout d’opérations sans modifier les types de données. Le choix dépend de la partie du modèle susceptible d’évoluer.

**L'approche moderne (Énumérations et Pattern Match de [Rust](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/))**

```rust
// Type de données algébrique (Enum avec variantes)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Utilisation du pattern match au lieu de la classe Visitor
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

Avec un ensemble fermé de variantes, le pattern matching peut éviter la chaîne `accept`/`visit` et le double dispatch. La vérification d’exhaustivité n’aide que si le compilateur peut énumérer les variantes.

### 3.4. Singletons définis dans les classes et scopes des conteneurs DI

Un Singleton défini dans une classe avec un point d’accès global comme `getInstance()` peut masquer les dépendances et compliquer les tests. Une instance partagée n’est pas automatiquement un anti-patron ; les risques dépendent de la gestion de l’accès et de sa durée de vie.

Dans les meilleures pratiques modernes, l'**injection de dépendances (Dependency Injection : DI)** est utilisée pour gérer le cycle de vie.

```mermaid
graph TD
    A["Conteneur DI"] -->|"Injecte comme Singleton"| B("Connexion à la Base de Données")
    A -->|"Injecte comme Singleton"| C("Enregistreur de journaux (Logger)")
    D["Service A"] -->|"Dépend de"| B
    E["Service B"] -->|"Dépend de"| B
```

Les conteneurs DI comme Spring, NestJS et Dagger/Hilt peuvent gérer une instance partagée avec un scope Singleton. C’est différent d’une classe qui fournit elle-même un point d’accès global. Pour les objets partagés, la sécurité des accès concurrents reste à considérer.

## 4. Les patrons de conception dans la programmation fonctionnelle

La programmation fonctionnelle possède aussi des abstractions réutilisables. Certaines, comme les monades, s’appuient sur la théorie des catégories, mais tous les patrons fonctionnels n’en découlent pas. Nous nous concentrons ici sur la composition de calculs dans les programmes.

### 4.1. Contrôle des effets secondaires avec les Monades

`Maybe`/`Option` peut représenter une absence, tandis que `Either`/`Result` représente un succès ou un échec. `bind` compose des calculs porteurs d’un tel contexte. Ce n’est pas un remplacement terme à terme de Null Object ou de la gestion des exceptions, et les types ne contiennent pas à eux seuls tous les effets de bord.

`Maybe` (ou `Option`) représente une valeur absente ; `Either` (ou `Result`) représente l’un de deux résultats, souvent une valeur ou une erreur. Comme monades, ils enchaînent des calculs qui tiennent compte de l’absence ou de l’échec.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**Le type Result en [Rust](https://kenji.blog/fr/p/webassembly-wasm-current-future/) (Application de la monade Either)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Impossible de diviser par zéro".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// Composition de la gestion des erreurs (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. Les patrons GoF qui survivent ou ont évolué aujourd'hui

Tous les patrons GoF ne sont pas morts. Les patrons qui opèrent aux limites architecturales sont toujours extrêmement importants aujourd'hui.

1. **Facade (Façade)** : Le concept de fournir une interface simple à un sous-système complexe a été mis à l'échelle sous forme d'[API Gateway](https://kenji.blog/fr/p/microservices-architecture-bff-api-gateway/) (BFF : [Backend for Frontend](https://kenji.blog/fr/p/microservices-architecture-bff-api-gateway/)) dans l'architecture de microservices.
2. **Adapter (Adaptateur)** : Il sert de pierre angulaire pour l'intégration avec des systèmes externes et pour maintenir le système faiblement couplé, comme les « ports et adaptateurs » dans l'architecture propre (Clean Architecture) ou l'architecture hexagonale.
3. **Decorator** : Le Decorator GoF enveloppe un objet pour lui ajouter un comportement. Les décorateurs Python et TypeScript `@` sont des fonctionnalités du langage qui enveloppent ou transforment fonctions et classes. L’idée est proche, mais les mécanismes diffèrent.

## 6. Conclusion : Accepter le changement de paradigme

La réponse à la question **« Le GoF est-il obsolète ? »** est : « OUI pour ce qui a été absorbé en tant que fonctionnalités du langage, mais NON en tant que concept abstrait de conception ».

Des conceptions qui nécessitaient autrefois des dizaines de lignes de hiérarchies de classes peuvent désormais être exprimées en quelques lignes de fonctions ou d'énumérations dans les langages modernes. En tant qu'ingénieurs logiciels, nous ne devrions pas nous accrocher à la forme du GoF (diagrammes de classes et méthodes d'implémentation), mais plutôt regarder l'essence de **« ce qu'ils essayaient de résoudre »**.

Les meilleures pratiques modernes sont les suivantes :

- **La composition plutôt que l’héritage**, lorsqu’elle réduit le couplage des responsabilités
- **Des fonctions plutôt que des classes Strategy à opération unique**, quand état et opérations multiples ne sont pas nécessaires
- **ADT et pattern matching pour les variantes fermées** ; Visitor convient aux types stables avec des opérations évolutives
- **La gestion du cycle de vie par DI plutôt que des classes Singleton globales autogérées**
- **L'immuabilité (Immutability) et les fonctions pures plutôt que la mutation d'état**

Les patrons de conception ne sont pas morts. Ils ont simplement pris une forme plus raffinée avec l'évolution des langages de programmation.

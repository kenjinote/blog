---
title: "إعادة التفكير في أنماط التصميم: هل عفا الزمن على GoF؟ أفضل الممارسات الحديثة"
description: "أنماط تصميم GoF التي طُرحت في عام 1994. هل ما زالت صالحة في لغات البرمجة الحديثة اليوم؟ نتعمق في أفضل ممارسات التصميم الحديثة، متضمنة تأثير البرمجة الوظيفية والنماذج الجديدة."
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

## 1. مقدمة: لعنة GoF والتحرر منها

في عام 1994، نُشر كتاب يعتبر علامة فارقة في تاريخ هندسة البرمجيات بعنوان "أنماط التصميم: عناصر البرمجيات كائنية التوجه القابلة لإعادة الاستخدام" (المعروف باسم كتاب **GoF**). قام هذا الكتاب بفهرسة أفضل ممارسات التصميم كائني التوجه باستخدام لغات ذلك الوقت مثل C++ و Smalltalk في 23 نمطاً، وقدم مفردات مشتركة للمطورين حول العالم.

ومع ذلك، أصبحنا نسمع اليوم بشكل متزايد الادعاء بأن **"أنماط GoF قد عفا عليها الزمن"**. وتعود أسباب ذلك إلى تطور لغات البرمجة، وانتشار نموذج البرمجة الوظيفية (FP)، وظهور الأنظمة الموزعة السحابية الأصلية.

في هذا المقال، سنتعمق في استكشاف مكانة أنماط GoF في تطوير البرمجيات الحديثة، وما هي أفضل الممارسات المعاصرة، مع الاستعانة بأمثلة برمجية ورسوم توضيحية.

## 2. ما هي أنماط التصميم؟ ولماذا ظهرت؟

أنماط التصميم هي **"حلول عامة للمشاكل التي تتكرر بشكل متكرر في سياق معين"**. في الواقع، كانت العديد من المشاكل التي حاولت GoF حلها عبارة عن حلول بديلة (Workarounds) لتعويض "نقص ميزات اللغة في ذلك الوقت".

مع الدوال من الدرجة الأولى، يمكن تمرير Strategy بسيطة كدالة. وقد يظل Command كائنًا إذا احتاج إلى حفظ الحالة أو وضعه في طابور أو تسلسله أو دعم التراجع. يعتمد مقدار الشيفرة التمهيدية على اللغة والمتطلبات؛ ولا توجد صيغة تعقيد عامة مثل O(C × I) لأنماط GoF.

## 3. إعادة التقييم الحديثة لأنماط GoF والبدائل

هنا، سنتناول أبرز أنماط GoF، ونرى كيف تم استبدالها في اللغات الحديثة المعاصرة (مثل TypeScript، و Kotlin، و [Rust](https://kenji.blog/ar/p/webassembly-wasm-current-future/)، إلخ).

### 3.1. نمط Strategy: الإقصاء بواسطة دوال الدرجة الأولى

نمط `Strategy` هو نمط يحدد عائلة من الخوارزميات، ويغلف كل منها لجعلها قابلة للتبديل.

غالبًا ما يكفي تمرير دالة لاستراتيجية بسيطة. وتظل الأصناف والواجهات مفيدة عندما تحتاج الاستراتيجية إلى حالة أو عمليات متعددة أو نوع صريح.

```java
// تعريف الواجهة
interface DiscountStrategy {
    double applyDiscount(double price);
}

// تنفيذ الاستراتيجية الملموسة
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// السياق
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

**النهج الحديث (TypeScript / وظيفي)**

في اللغات الحديثة، يكفي تمرير الدالة نفسها كعامل (دوال عليا) لحل المشكلة. ليست هناك حاجة لتسلسل هرمي من الواجهات أو الفئات.

```typescript
// الأسماء المستعارة للأنواع كافية
type DiscountStrategy = (price: number) => number;

// الاستراتيجية هي مجرد دالة
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// السياق هو أيضا دالة بسيطة أو فئة
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// مثال على الاستخدام
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. نمط Observer: الارتقاء إلى البرمجة التفاعلية (Reactive Programming)

نمط `Observer`، الذي يُخطر الكائنات التابعة بتغيرات الحالة، يعتبر أمراً لا غنى عنه في تطوير واجهات المستخدم الرسومية (GUI) الحديثة والمعالجة غير المتزامنة، ولكن طريقة تنفيذه تطورت بشكل كبير. تقوم مكتبات وأطر عمل مثل Rx (Reactive Extensions) و Kotlin Flow و Swift Combine بهذا الدور.

```mermaid
sequenceDiagram
    participant Subject as "مصدر البيانات (Flow/Observable)"
    participant Observer1 as "مكون واجهة المستخدم (UI)"
    participant Observer2 as "نظام التسجيل (Logging)"
    
    Subject->>Observer1: "تحديث الحالة (State A)"
    Subject->>Observer2: "تحديث الحالة (State A)"
    Note over Observer1: "إعادة التصيير (Rendering) تلقائياً"
```

في **نهج GoF التقليدي**، كان يتطلب الأمر تنفيذاً فوضوياً لتسجيل Observer في Subject، واستخدام حلقة لاستدعاء طريقة `update()`.

توفر مكتبات مثل Kotlin Flow وواجهات التدفق الخاصة بالمنصات آليات للإشعار، لذلك لا تحتاج التطبيقات غالبًا إلى تنفيذها من الصفر. ويعتمد الدعم على اللغة ومكتباتها.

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

نظراً لأن التدفقات غير المتزامنة مدعومة على مستوى اللغة، فلا توجد حاجة لبناء آلية إشعارات خاصة بك.

### 3.3. نمط Visitor: مطابقة الأنماط (Pattern Matching) وأنواع البيانات الجبرية (ADT)

نمط `Visitor` هو نمط لفصل هياكل البيانات عن المعالجة التي تتم عليها، ولكنه كان يعاني من مشكلة أن التنفيذ معقد للغاية ويتعارض مع الحدس (يتطلب إرسالاً مزدوجاً Double Dispatch).

يمكن لأنواع البيانات الجبرية ومطابقة الأنماط أن تحل محل Visitor عندما تكون مجموعة الحالات مغلقة. فهي تسهّل التحقق من معالجة كل حالة عند إضافة نوع؛ بينما يسهل Visitor غالبًا إضافة عمليات دون تغيير أنواع البيانات. يعتمد الاختيار على الجزء المتوقع توسعه.

في مجموعة حالات مغلقة، يمكن لمطابقة الأنماط تجنب سلسلة `accept` و`visit` ذات الإرسال المزدوج. ويساعد فحص الشمول عندما يستطيع المترجم تعداد الحالات.

```rust
// أنواع البيانات الجبرية (Enum مع متغيرات)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// استخدام مطابقة الأنماط بدلاً من فئة Visitor
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

بهذه الطريقة، تصبح سلسلة استدعاءات طريقتي `accept` أو `visit` غير ضرورية تماماً، ويصبح الغرض من الكود واضحاً. ونظراً لأن المترجم يتحقق من الشمولية (ما إذا تمت معالجة جميع الحالات)، فإن الأمان يتحسن بشكل كبير.

### 3.4. نمط Singleton: هل هو أسوأ نمط مضاد (Anti-pattern)؟

يمكن لنمط Singleton المعتمد على صنف، مع نقطة وصول عامة مثل `getInstance()`، أن يخفي الاعتماديات ويصعّب الاختبار. أما مشاركة مثيل فليست مضادًا للنمط تلقائيًا؛ فالمخاطر تعتمد على أسلوب الوصول ومدة الحياة.

في أفضل الممارسات الحديثة، تُستخدم **حقن التبعية (Dependency Injection: DI)** لإدارة دورة الحياة.

```mermaid
graph TD
    A["حاوية DI"] -->|"حقن ككائن وحيد (Singleton)"| B("اتصال قاعدة البيانات")
    A["حاوية DI"] -->|"حقن ككائن وحيد (Singleton)"| C("المُسجّل (Logger)")
    D["الخدمة A"] -->|"تعتمد على"| B
    E["الخدمة B"] -->|"تعتمد على"| B
```

يمكن لحاويات DI مثل Spring وNestJS وDagger/Hilt إدارة مثيل مشترك بنطاق Singleton. وهذا يختلف عن تقديم الصنف نفسه نقطة وصول عامة إلى Singleton. وينبغي مراعاة سلامة الوصول المتزامن بحسب الحاجة.

## 4. أنماط التصميم في البرمجة الوظيفية

توجد في البرمجة الوظيفية تجريدات تصميمية قابلة لإعادة الاستخدام. لبعضها، مثل monad، جذور في نظرية الفئات، لكن ليس كل نمط وظيفي مشتقًا منها. نركّز هنا على تركيب هذه التجريدات للحسابات في البرامج.

### 4.1. التحكم في الآثار الجانبية باستخدام [Monad](https://kenji.blog/ar/p/functional-programming-concepts-pure-functions-monads/) (الموناد)

يمكن لـ `Maybe`/`Option` تمثيل غياب قيمة، ولـ `Either`/`Result` تمثيل النجاح أو الخطأ. وتتيح `bind` وصل الحسابات التي تحمل مثل هذا السياق. وهذا لا يستبدل Null Object أو معالجة الاستثناءات واحدًا بواحد، كما لا يحصر كل الآثار الجانبية في الأنواع.

يمثل `Maybe` (أو `Option`) غياب قيمة، ويمثل `Either` (أو `Result`) إحدى نتيجتين، غالبًا قيمة أو خطأ. وباعتبارهما monad، يتيحان وصل حسابات تراعي الغياب أو الإخفاق.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**نوع Result في [Rust](https://kenji.blog/ar/p/webassembly-wasm-current-future/) (تطبيق على الموناد Either)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("لا يمكن القسمة على صفر".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// تكوين معالجة الأخطاء (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. أنماط GoF التي نجت أو تطورت في العصر الحديث

لم تمت جميع أنماط GoF. لا تزال الأنماط التي تعمل في حدود البنية المعمارية مهمة للغاية حتى اليوم.

1. **Facade (الواجهة)**: تطور مفهوم توفير واجهة بسيطة لأنظمة فرعية معقدة ليتوسع كبوابة API (أو [BFF](https://kenji.blog/ar/p/microservices-architecture-bff-api-gateway/): [Backend for Frontend](https://kenji.blog/ar/p/microservices-architecture-bff-api-gateway/)) في بنية الخدمات المصغرة.
2. **Adapter (المحول)**: أصبح حجر الزاوية في الحفاظ على اقتران النظام بشكل فضفاض (Loosely coupled)، كعمليات التكامل مع الأنظمة الخارجية أو كـ "منافذ ومحولات (Ports and Adapters)" في البنية النظيفة والبنية السداسية.
3. **Decorator**: يغلّف Decorator في GoF كائنًا لإضافة سلوك. أما Decorators في Python وTypeScript ذات الرمز `@` فهي ميزات لغوية تغلّف الدوال أو الأصناف أو تحولها. الفكرة متقاربة لكن الآليات ليست متطابقة.

## 6. الخلاصة: تقبل التحول النموذجي (Paradigm Shift)

الإجابة على السؤال **"هل عفا الزمن على GoF؟"** هي: "نعم، بالنسبة لما تم استيعابه كميزات في اللغة، ولكن لا، كمفاهيم تجريدية للتصميم".

التصميم الذي كان يتطلب في الماضي العشرات من أسطر التسلسل الهرمي للفئات، أصبح يمكن التعبير عنه الآن في بضعة أسطر من الدوال أو أنواع التعداد في اللغات الحديثة. نحن كمهندسي برمجيات يجب ألا نتمسك بشكل GoF (مخططات الفئات أو طرق التنفيذ)، بل يجب أن نوجه أنظارنا إلى الجوهر: **"ما الذي كانوا يحاولون حله؟"**.

أفضل الممارسات الحديثة هي كما يلي:

- **التركيب بدل الوراثة** عندما يقلل اقتران المسؤوليات
- **الدوال بدل أصناف Strategy ذات العملية الواحدة** عند عدم الحاجة إلى حالة أو عمليات متعددة
- **ADT ومطابقة الأنماط للأنواع ذات الحالات المغلقة**؛ ويناسب Visitor الأنواع المستقرة مع عمليات متغيرة
- **إدارة دورة الحياة عبر DI بدل أصناف Singleton عامة تدير نفسها**
- **الثبات (Immutability) والدوال النقية بدلاً من تغيير الحالة (Mutation)**

أنماط التصميم لم تمت. إنها ببساطة تغيرت إلى شكل أكثر دقة وتهذيباً مع تطور لغات البرمجة.

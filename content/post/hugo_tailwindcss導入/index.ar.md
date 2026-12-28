---
Hugo مولّد مواقع ثابتة بلغة Go، وTailwind CSS إطار لتركيب الأنماط باستخدام فئات مساعدة. يمكنهما توليد الأنماط أثناء البناء؛ ويعتمد وقت البناء على الصفحات والقوالب والصور والتبعيات والبيئة.
slug: 'hugo-tailwind-css-customization-guide'
date: '2026-09-13T03:00:00+09:00'
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["web", "design", "hugo"]
tags: ["Hugo", "Tailwind CSS", "CSS", "Frontend"]
---

# مقدمة: التآزر القوي بين مولد المواقع الثابتة Hugo و Tailwind CSS

Hugo مولّد مواقع ثابتة بلغة Go، وTailwind CSS إطار لتركيب الأنماط باستخدام فئات مساعدة. يمكنهما توليد الأنماط أثناء البناء؛ ويعتمد وقت البناء على الصفحات والقوالب والصور والتبعيات والبيئة.

كُتب Hugo بلغة [Go](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/)، ويمكنه بناء المواقع الكبيرة بسرعة. لكن زمن البناء الفعلي يتغير بحسب بنية الموقع وبيئة التشغيل، لذلك لا يمكن الجزم بزمن محدد بالثواني أو أجزاء الثانية اعتمادًا على عدد الصفحات وحده. ويتيح Tailwind CSS كتابة فئات المساعدة (`flex`, `text-center`, `mt-4` مثلًا) مباشرة في HTML، ما يقلل التنقل بين ملفات CSS وHTML ويسهّل تكرار التصميم.

في هذا المقال، سنشرح بالتفصيل الدقيق ومن وجهة نظر شاملة - بدءًا من أساسيات البنية المعمارية وصولاً إلى منظور التحسين الرياضي للأداء - خطوات إدراج Tailwind CSS في سمة Hugo، وبناء مسار موارد متقدم (Hugo Pipes) باستخدام PostCSS.

---
## 1. فئات الخدمات لـ CSS وتطور التوجه القائم على المكونات

قبل الدخول في خطوات إدراج Tailwind CSS، من المفيد جداً أن نفهم بعمق تاريخ وتطور فلسفة تصميم CSS التي تكمن وراء سبب وجوب استخدامنا لـ Tailwind CSS.

### حدود تصميم CSS التقليدي (BEM و OOCSS)
في تطوير الويب سابقاً، كان من أفضل الممارسات إعطاء أسماء فئات ذات دلالات (Semantic). على سبيل المثال، عند إنشاء مكون بطاقة (Card)، كنا نفصل بين HTML و CSS كالتالي:

```html
<div class="card">
  <img class="card__image" src="image.jpg" alt="thumbnail">
  <div class="card__content">
    <h2 class="card__title">العنوان</h2>
    <p class="card__description">النص التوضيحي يكتب هنا.</p>
  </div>
</div>
```

```css
.card {
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  background-color: #ffffff;
  overflow: hidden;
}
.card__title {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333333;
}
/* تستمر الأنماط التفصيلية لاحقاً */
```

مثل هذا التصميم القائم على BEM (Block Element Modifier) يعمل جيداً عندما يكون حجم المشروع صغيراً، ولكنه يميل إلى التسبب في المشاكل التالية:

1. **استنفاد وإرهاق في التسمية**: في كل مرة تنشئ فيها مكوناً مشابهاً، عليك التفكير في أسماء فئات جديدة (مثل: `card-news`، `card-featured`).
2. **تضخم CSS**: مع إضافة كل ميزة جديدة، يزداد عدد أسطر CSS. وبمجرد كتابة CSS، نادراً ما يتم حذفه بسبب الخوف من "عدم معرفة أين يتم استخدامه"، مما يؤدي إلى تراكم الأكواد الميتة.
3. **التبديل بين الملفات**: قد يتطلب فصل HTML عن CSS التنقل بين الملفات أثناء التحرير. ويعتمد أثر ذلك على حجم المشروع وسير العمل.
### التحول النموذجي بواسطة Tailwind CSS
يمكن لـTailwind CSS التخفيف من بعض هذه التحديات عبر تركيب فئات المساعدة. ويمكن كتابة مكون البطاقة أعلاه باستخدام Tailwind CSS كما يلي:

```html
<div class="rounded-lg shadow-md bg-white overflow-hidden">
  <img class="w-full h-48 object-cover" src="image.jpg" alt="thumbnail">
  <div class="p-6">
    <h2 class="text-2xl font-bold text-gray-800">العنوان</h2>
    <p class="mt-2 text-gray-600">النص التوضيحي يكتب هنا.</p>
  </div>
</div>
```

يفحص Tailwind v4 المصادر المسجلة ويولّد CSS للفئات المكتشفة. قد لا يكتشف الفئات المركبة ديناميكياً من أجزاء نصية.

---

## 2. بنية Hugo Pipes و PostCSS

يمكن لـ Hugo Pipes تشغيل إضافات PostCSS باستخدام `resources.PostCSS` وإدماج النتيجة في خط معالجة الأصول. في Tailwind CSS v4 توجد إضافة PostCSS في الحزمة المنفصلة `@tailwindcss/postcss`. يكتشف Tailwind أسماء الفئات المرشحة في المصادر المسجلة ويولّد قواعد CSS المقابلة. كما يعالج الإصدار 4 الاستيراد والبادئات تلقائياً.

```mermaid
flowchart TD
    A["CSS source"] --> B["PostCSS parser"]
    B --> C["@tailwindcss/postcss v4"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Import handling and vendor prefixes"]
    F --> G["Compiled CSS"]
```

## 3. إعداد البيئة والمتطلبات الأساسية

### المتطلبات الأساسية

تكفي لهذه السلسلة إصدار Hugo القياسي الحالي وNode.js (يوصى بإصدار LTS) وnpm. لا يتطلب PostCSS إصدار Hugo Extended. إذا استخدمت Sass/SCSS فتحقق من متطلبات إصدار Hugo لديك.

### حزم npm

من جذر المشروع بجوار `hugo.toml`، ابدأ npm وثبّت إضافة PostCSS الخاصة بـ Tailwind v4 وأداة CLI التي يستدعيها Hugo كتبعيات تطوير.

يستخدم Tailwind CSS v4 ميزات CSS حديثة. تحقق من نطاق المتصفحات المدعومة قبل اعتماده。

```bash
hugo version
node -v
npm -v
npm init -y
npm install -D tailwindcss @tailwindcss/postcss postcss postcss-cli
```

## 4. بناء ملفات التكوين (PostCSS و Tailwind CSS)

### إعداد PostCSS وCSS

لا يحمّل Tailwind v4 ملف `tailwind.config.js` تلقائياً. يسجّل هذا المثال ملفات Markdown والتخطيطات وقوالب سمة Hugo بتوجيهات CSS من نوع `@source`. المسارات نسبية إلى ملف CSS. قد لا تُكتشف الفئات المركبة ديناميكياً من أجزاء نصية؛ استخدم أسماء فئات كاملة أو سجّل مصدرها صراحةً.

**File: `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

**File: `postcss.config.js`**

```javascript
module.exports = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

## 5. بناء مسار موارد CSS في Hugo

بعد إتمام الإعدادات، سنقوم بدمج Tailwind CSS في جانب سمة Hugo.

### 5-1. إنشاء ملف CSS كنقطة إدخال

في الدليل `assets/css/` (قم بإنشائه إن لم يكن موجوداً)، قم بإنشاء ملف CSS ليكون نقطة الإدخال. هنا سنسميه `main.css`.

**مسار الملف: `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

### 5-2. تعديل ملف التخطيط (head.html)

بعد ذلك، ستقوم بقراءة ملف CSS أعلاه من قوالب Hugo، وكتابة المسار لمعالجته بواسطة PostCSS. عادةً يتم تعديل القالب الجزئي الذي يُعرّف داخل الوسم `<head>` (مثل: `layouts/partials/head.html`).

**مسار الملف: `layouts/partials/head.html`**

```go-html-template
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ .Title }} | {{ .Site.Title }}</title>

  <!-- جلب assets/css/main.css -->
  {{ $css := resources.Get "css/main.css" }}

  <!-- Process CSS with PostCSS -->
  {{ $css = $css | resources.PostCSS }}

  <!-- مسار تحسين الموارد لبيئة الإنتاج (Production) -->
  {{ if hugo.IsProduction }}
    <!-- 1. الضغط (Minify) -->
    {{ $css = $css | minify }}
    <!-- 2. البصمة (إضافة تجزئة لكسر ذاكرة التخزين المؤقت - Fingerprint) -->
    {{ $css = $css | fingerprint "sha512" }}
    <!-- 3. إخراج الوسم مع تكامل الموارد الفرعية (SRI) -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}" integrity="{{ $css.Data.Integrity }}" crossorigin="anonymous">
  {{ else }}
    <!-- في بيئة التطوير (Development)، أخرجه كما هو بدون ضغط (لأولوية سرعة البناء) -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}">
  {{ end }}
</head>
```

#### شرح المسار ورسمه التوضيحي باستخدام Mermaid

يوضح الرسم التالي كيف يقوم كود قوالب [Go](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/) المذكور أعلاه بمعالجة ملف CSS في سلسلة من عمليات المسار.

```mermaid
flowchart TD
    A["assets/css/main.css"] --> B["Hugo resources.PostCSS"]
    B --> C["Tailwind CSS v4 plugin"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Minify and fingerprint in production"]
```

1. **`resources.Get`**: يبحث عن الملف المحدد داخل دليل `assets`، ويقوم بتحميله ككائن موارد في الذاكرة.
2. **`resources.PostCSS`**: يقرأ Hugo إعداد PostCSS للمشروع ويستخدم `@tailwindcss/postcss` لفحص المصادر وتوليد CSS. يتضمن Tailwind v4 معالجة الاستيراد والبادئات، لذلك لا حاجة إلى Autoprefixer منفصل.
3. **`minify`**: عند بناء نسخة بيئة الإنتاج (مثلاً عبر `hugo --environment production`)، يتم حذف المسافات والتعليقات غير الضرورية، وتقليل حجم الملف إلى أدنى حد ممكن.
4. **`fingerprint`**: يقوم بحساب تجزئة SHA بناءً على محتوى الملف ويضيفها إلى اسم الملف (مثل: `main.ab12cd...css`). هذا يحقق "كسر ذاكرة التخزين المؤقت" حيث يتم التأكد من أن المتصفح يحمل ملفاً جديداً عند تحديث CSS، مع الاستفادة من ميزة التخزين المؤقت القوية للمتصفح.
5. **`integrity`**: يستخدم قيمة التجزئة المحسوبة عبر البصمة لإخراج خاصية SRI لمنع التلاعب من قبل شبكات توصيل المحتوى (CDN) وغيرها.

---
## 6. التحليل الرياضي للأداء في تحسين CSS

ينشئ Tailwind ملفات CSS من أسماء الفئات المكتشفة، لكن لا توجد نسبة تقليل أو قيمة حجم عامة. تختلف النتيجة حسب القالب وCSS المخصص والإضافات والمصادر المفحوصة والفئات المستخدمة.

كنموذج مبسط، يمكن التعبير عن حجم النقل بعد الضغط كما يلي. قِس نسبة الضغط باستخدام CSS وإعدادات الخادم الفعلية.

$$ S_{wire} \approx S_{css} \times (1 - R_{compress}) $$

يعتمد First Contentful Paint (FCP) على المسار الحرج: وصول HTML وCSS الذي يمنع العرض وتحليل CSS والرسم. كما تؤثر HTTP/2 أو HTTP/3 وإعادة استخدام الاتصال والتخزين المؤقت وتحميل ملفات الأنماط والأجهزة؛ لذلك فإن جمع قيم RTT ببساطة ليس نموذجاً عاماً دقيقاً. قد يساعد تقليل CSS في FCP إذا كان نقل CSS عنق زجاجة فعلياً. قِس حجم CSS ومؤشرات Core Web Vitals في الموقع المنشور.

## 7. تشغيل خادم التطوير والتحقق من التحديث التلقائي (Hot Reload)

بعد اكتمال جميع الإعدادات، قم بتشغيل خادم التطوير الخاص بـ Hugo وتأكد من أن Tailwind CSS يعمل بشكل صحيح.

```bash
hugo server -D
```

انتقل إلى `http://localhost:1313/` عبر المتصفح وتحقق من عرض الموقع.
افتح ملف محتوى Markdown أو أحد قوالب Hugo (الملفات الموجودة تحت `layouts/`)، وحاول إضافة فئات جديدة.

```html
<!-- مثال تطبيقي لفئات Tailwind بغرض الاختبار -->
<div class="bg-gradient-to-r from-blue-500 to-purple-600 text-white p-8 rounded-xl shadow-2xl text-center transform transition duration-500 hover:scale-105">
  <h1 class="text-4xl font-extrabold tracking-tight">Tailwind CSS + Hugo is Awesome!</h1>
  <p class="mt-4 text-lg font-medium">يرجى التأكد من أن التحديث التلقائي ينعكس في لمح البصر.</p>
</div>
```

بعد الحفظ، يمكن لـ Hugo وPostCSS اكتشاف التغييرات وإعادة إنشاء CSS، ثم إخطار المتصفح عبر خادم التطوير. يعتمد الوقت على الملفات المراقبة والإضافات والبيئة؛ ولا يُضمن التحديث الفوري أو في غضون ميلي ثانية.

### استكشاف الأخطاء وإصلاحها: ماذا لو لم تنعكس الأنماط؟

إذا لم تنعكس التغييرات، فتحقق من النقاط التالية:

1. **اكتشاف مصادر Tailwind v4**: تحقق من مسارات `@source` النسبية إلى `assets/css/main.css` ومسار القالب ووجود أسماء فئات كاملة في الملفات المفحوصة.
2. **أخطاء PostCSS**: تحقق من تثبيت `postcss-cli` و`@tailwindcss/postcss` ومن صلاحية `postcss.config.js` في جذر المشروع.
3. **مسح ذاكرة التخزين المؤقت لـ Hugo**
   في حالات نادرة، قد يتسبب التخزين المؤقت في Hugo في الإبقاء على كود CSS القديم. أوقف الخادم وابدأه باستخدام الأمر `hugo server --ignoreCache`، أو حاول حذف الدليل المؤقت في نظام التشغيل (مثل `/tmp/hugo_cache/`).

---

## 8. البناء لبيئة الإنتاج ومزيد من التحسينات

لبناء CSS للإنتاج، نفّذ `hugo --minify --environment production`. لا يحتاج Hugo إلى `NODE_ENV` لاختيار بيئة الإنتاج.

### تنسيق Markdown باستخدام إضافة Typography

يمكن لإضافة Typography تطبيق أنماط افتراضية على العناوين والفقرات وعناصر HTML الأخرى الناتجة من Markdown. في Tailwind v4 تُحمّل الإضافة بتوجيه CSS من نوع `@plugin`.

1. التثبيت
   ```bash
   npm install -D @tailwindcss/typography
   ```
2. أضفها إلى `assets/css/main.css`
   ```css
   @plugin "@tailwindcss/typography";
   ```
3. تطبيقها في القالب
   ```go-html-template
   <article class="prose prose-lg prose-blue mx-auto mt-10">
     {{ .Content }}
   </article>
   ```

تنسّق الفئة `prose` عناصر HTML الناتجة من Markdown. عدّل النتيجة وفق الإضافة والقالب المستخدمين.

## 9. الخلاصة: اكتمال نظام واجهة أمامية عالي القابلية للصيانة

يمكن لـ Tailwind CSS v4 توليد CSS للمواقع الثابتة عبر Hugo Pipes وPostCSS. اضبط إضافة PostCSS واكتشاف المصادر وخط موارد Hugo معاً. يختلف حجم CSS ومؤشرات Core Web Vitals ووقت إعادة البناء أثناء التطوير حسب المشروع والبيئة. تحقق من اكتشاف الفئات وعرضها ثم قِس الموقع المنشور.

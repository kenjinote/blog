---
title: 'إعداد مسار CI/CD لمشاريع C++ باستخدام GitHub Actions'
slug: 'github-actions-cpp-cicd-pipeline'
date: '2026-09-12T18:00:00+09:00'
image: "eyecatch.jpg"
math: true
mermaid: true
categories: ["programming", "devops"]
tags: ['GitHub Actions', 'CI/CD', 'C++', 'CMake']
---

# إعداد مسار [CI/CD](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) لمشاريع C++ باستخدام [GitHub Actions](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/): الدليل الشامل

في نموذج تطوير البرمجيات الحديث، يعتبر التكامل المستمر (Continuous Integration: CI) والتسليم/النشر المستمر (Continuous Delivery/Deployment: CD) عنصرين أساسيين للحفاظ على عملية تطوير رشيقة وبرمجيات عالية الجودة. مع وجود العديد من لغات البرمجة، فإن إعداد مسار CI/CD في C++ يأتي مع صعوبات وتعقيدات فريدة مقارنة باللغات الأخرى (مثل Python، JavaScript، [Go](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/)، إلخ).

في هذه المقالة، سنشرح بتفصيل شديد كيفية بناء مسار CI/CD قوي وعملي لمشاريع C++ من الصفر باستخدام GitHub Actions. سنغطي جميع التقنيات العملية، بدءًا من البناء المصفوفي (Matrix Build) عبر المنصات المتعددة (Windows، Linux، macOS)، دمج نظام البناء باستخدام CMake، الاختبار الآلي باستخدام CTest، أتمتة التحليل الثابت والديناميكي، قياس تغطية الكود، وحتى التسليم التلقائي للثنائيات المجمّعة عبر إصدارات جيتهاب (GitHub Releases).

## 1. أهمية CI/CD في مشاريع C++ والتحديات الخاصة بها

في تطوير تطبيقات الويب أو باستخدام لغات السكربت، غالباً ما يكون الاختبار والبناء على حاوية [Docker](https://kenji.blog/ar/p/docker-container-namespace-cgroups-layers/) واحدة كافياً. ومع ذلك، فإن C++ هي لغة تُترجم محليًا (natively compiled) وتعتمد بشكل كبير على معمارية الأجهزة ونظام التشغيل في بيئة التنفيذ.

عند تقديم CI/CD إلى مشاريع C++، فإن التحديات الرئيسية التي نواجهها هي كالتالي:

1. **تنوع المنصات**: تختلف واجهات برمجة التطبيقات (مثل [Windows API](/ar/p/modern-cpp-win32-api-safe-handling/)، POSIX، إلخ) باختلاف أنظمة التشغيل مثل Windows وLinux وmacOS. من الشائع جدًا أن يعمل الكود في بيئة التطوير المحلية للمطور (مثل macOS) ولكنه يواجه أخطاء ترجمة (Compile Errors) على Linux أو Windows.
2. **اختلافات المترجمات (Compilers)**: المترجمات الرئيسية مثل Microsoft Visual C++ (MSVC) وGNU Compiler Collection (GCC) وClang تختلف في درجة تنفيذها وتفسيرها لمعايير C++ (C++17، C++20، C++23) وصرامة تحذيراتها.
3. **وقت البناء**: في مشاريع C++ الكبيرة، ليس من النادر أن يستغرق البناء من عشرات الدقائق إلى عدة ساعات. تتطلب بيئة CI استراتيجيات تخزين مؤقت (Caching) وتوازي (Parallelization) للبناء بكفاءة باستخدام موارد حوسبة محدودة.
4. **إدارة التبعيات**: لا تمتلك C++ مدير حزم قياسي مطلق مثل npm أو pip. من الضروري حل المكتبات بشكل صحيح في كل مرة على بيئة CI باستخدام أدوات مثل vcpkg، Conan، أو `FetchContent` في CMake.
5. **إدارة الذاكرة والسلوك غير المحدد**: نظرًا لوجود عمليات المؤشرات وإدارة الذاكرة اليدوية، فمن الضروري أتمتة الكشف عن تسرب الذاكرة والسلوك غير المحدد (Undefined Behavior) بالإضافة إلى اختبار المنطق العادي.

لحل هذه التحديات، تُعد [GitHub Actions](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) الحل الأمثل حيث يمكنها توفير أجهزة افتراضية لأنظمة تشغيل مختلفة عند الطلب، وتحديد مسارات العمل المعقدة من خلال الكود (Configuration as Code).

## 2. نظرة عامة على بنية مسار [CI/CD](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/)

دعونا نتصور الصورة الكاملة لمسار CI/CD الذي سنقوم ببنائه. يوضح مخطط تسلسل Mermaid أدناه سير العمل من دفع الكود (Push) إلى الإصدار (Release).

```mermaid
sequenceDiagram
    participant Dev as "المطور"
    participant Repo as "مستودع GitHub"
    participant Action as "GitHub Actions CI/CD"
    participant Rel as "إصدارات GitHub"

    Dev->>Repo: "دفع الفرع / فتح PR"
    Repo->>Action: "بدء تشغيل مسار CI"
    
    activate Action
    Action->>Action: "فحص الكود والتحليل الثابت (Clang-Tidy)"
    
    rect rgb(200, 220, 240)
    note right of Action: "بناء مصفوفي متعدد المنصات"
    Action->>Action: "البناء على Ubuntu (GCC/Clang)"
    Action->>Action: "البناء على Windows (MSVC)"
    Action->>Action: "البناء على macOS (Apple Clang)"
    end
    
    Action->>Action: "تشغيل CTest (مع ASAN/UBSAN)"
    Action->>Action: "إنشاء تقرير التغطية (PR/main only)"
    
    alt "إذا تم دفع علامة (مثال، v1.0.0)"
        Action->>Action: "تغليف الثنائيات مع CPack"
        Action->>Rel: "رفع ZIP/Tarball إلى الإصدار"
    end
    deactivate Action
    
    Repo-->>Dev: "الإبلاغ عن حالة CI (نجاح/فشل)"
```

في هذه البنية، نوفر ملاحظات سريعة (التحليل الثابت والبناء والاختبار) في مرحلة طلب السحب (Pull Request)، ونقوم بتغليف وتوزيع المخرجات عند إضافة علامة الإصدار (Version Tag).

## 3. إعداد المشروع باستخدام Modern CMake

أساس أي مسار CI ممتاز هو نظام بناء قوي. سنستخدم CMake، والذي يعد المعيار الفعلي (De facto standard) في C++. هنا، نعتمد نهجًا موجهًا نحو الأهداف (Target-oriented) يُعرف باسم "Modern CMake".

نفترض أن هيكل دليل المشروع هو كالتالي:

```text
my_cpp_project/
├── CMakeLists.txt
├── src/
│   ├── main.cpp
│   ├── calculator.cpp
│   └── calculator.h
└── tests/
    ├── CMakeLists.txt
    └── test_calculator.cpp
```

مثال على إعدادات `CMakeLists.txt` في الجذر:

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyCppProject VERSION 1.0.0 LANGUAGES CXX)

# إعداد معيار C++
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF) # تعطيل الامتدادات الخاصة بالمترجم لزيادة قابلية النقل

# صرامة تحذيرات المترجم
function(set_project_warnings target_name)
    if(MSVC)
        target_compile_options(${target_name} PRIVATE /W4 /WX)
    else()
        target_compile_options(${target_name} PRIVATE -Wall -Wextra -Wpedantic -Werror)
    endif()
endfunction()

# إنشاء هدف المكتبة
add_library(CalculatorLib src/calculator.cpp)
target_include_directories(CalculatorLib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
set_project_warnings(CalculatorLib)

# إنشاء هدف الملف التنفيذي
add_executable(MyApplication src/main.cpp)
target_link_libraries(MyApplication PRIVATE CalculatorLib)
set_project_warnings(MyApplication)

# تفعيل الاختبارات
enable_testing()
add_subdirectory(tests)

# تعريف قواعد التثبيت (لـ CPack)
include(GNUInstallDirs)
install(TARGETS MyApplication CalculatorLib
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

# إعدادات التغليف باستخدام CPack
set(CPACK_PACKAGE_NAME ${PROJECT_NAME})
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_GENERATOR "ZIP;TGZ")
if(WIN32)
    set(CPACK_GENERATOR "ZIP")
endif()
include(CPack)
```

**النقاط المهمة:**
- `CMAKE_CXX_EXTENSIONS OFF`: يمنع الاعتماد على ميزات غير قياسية مثل امتدادات GNU، مما يضمن التوافق عبر المنصات.
- **صرامة التحذيرات (`-Werror` / `/WX`)**: من خلال التعامل مع تحذيرات المترجم كأخطاء في بيئة CI، فإننا نفرض جودة كود عالية بشكل صارم.
- **GNUInstallDirs**: يعرّف أدلة تثبيت فرعية قياسية نسبية مثل `bin` و`lib`. بادئة التثبيت إعداد منفصل؛ والقيمة الافتراضية في CMake هي `/usr/local` على Unix و`C:/Program Files/${PROJECT_NAME}` على Windows.

## 4. أساسيات [GitHub Actions](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) واستراتيجية المصفوفة

تتكون GitHub Actions من ملفات YAML موجودة في دليل `.github/workflows/`.
أقوى ميزة لمشاريع C++ هي "استراتيجية المصفوفة" (Matrix Strategy). تتيح لك هذه الميزة إنشاء مجموعات ديناميكية من أنظمة التشغيل والمترجمات وتشغيلها بالتوازي.

```mermaid
graph TD
    A["بدء مسار العمل"] --> B["تقييم مهمة المصفوفة"]
    B --> C["Ubuntu (GCC)"]
    B --> D["Ubuntu (Clang)"]
    B --> E["Windows (MSVC)"]
    B --> F["macOS (Apple Clang)"]
```

فيما يلي تعريف وظيفة YAML الأساسي لبناء مصفوفة.

```yaml
jobs:
  build:
    name: "Build & Test [${{ matrix.os }} - ${{ matrix.compiler }}]"
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false # الاستمرار في بناء أنظمة التشغيل الأخرى حتى في حالة فشل إحدى الوظائف
      matrix:
        include:
          - os: ubuntu-latest
            compiler: gcc
            c_compiler: gcc
            cpp_compiler: g++
          - os: ubuntu-latest
            compiler: clang
            c_compiler: clang
            cpp_compiler: clang++
          - os: windows-latest
            compiler: msvc
            c_compiler: cl
            cpp_compiler: cl
          - os: macos-latest
            compiler: apple-clang
            c_compiler: clang
            cpp_compiler: clang++
```

الخيار `fail-fast: false` مهم جداً. على سبيل المثال، إذا تم استخدام واجهة برمجة تطبيقات (API) خاصة بنظام Linux بالخطأ، فسيفشل البناء على Ubuntu، ولكننا نريد أيضًا معرفة ما إذا كان البناء على Windows سينجح في نفس الوقت.

## 5. تكاليف البناء وتحسين المعالجة المتوازية باستخدام قانون أمدال

يعد [CI/CD](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) في البيئات السحابية معركة مع الوقت، حيث يرتبط وقت البناء مباشرة بوقت انتظار المطورين وتكاليف التشغيل.
هنا، دعونا نتناول التحسين في أوقات البناء رياضيًا باستخدام "قانون أمدال" (Amdahl's Law) في علوم الكمبيوتر.

قانون أمدال يُعرّف الحد الأقصى النظري لنسبة تحسين السرعة $S(N)$ عند استخدام $N$ معالجات، حيث $P$ هي نسبة الجزء القابل للتوازي من البرنامج، على النحو التالي:

$$ S(N) = \frac{1}{(1 - P) + \frac{P}{N}} $$

يمكن عادةً ترجمة وحدات الترجمة (ملفات `.cpp`) بالتوازي إذا سمحت الاعتماديات وعمليات التوليد بذلك. يسبق إعداد CMake البناء عادةً؛ ويكون ربط الهدف الواحد غالبًا متسلسلًا، بينما يمكن بناء الأهداف المستقلة وربطها بالتوازي.

بافتراض أن 80٪ من وقت البناء الإجمالي للمشروع هو مرحلة الترجمة ($P = 0.8$) و 20٪ هو المرحلة التسلسلية ($1 - P = 0.2$).
يختلف عدد وحدات CPU في runners المستضافة من GitHub حسب علنية المستودع والخطة وتسميّة runner. يستخدم الحساب التالي $N = 2$ كمثال؛ راجع [المواصفات الرسمية للـ runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) لمعرفة مواصفات runner الذي تختاره.

$$ S(2) = \frac{1}{0.2 + \frac{0.8}{2}} = \frac{1}{0.2 + 0.4} = \frac{1}{0.6} \approx 1.67 $$

في هذا النموذج، تمثل $S(2) \approx 1.67$ قيمة نظرية مثالية. يعتمد التسارع الفعلي على الإدخال والإخراج والذاكرة والاعتماديات وكفاءة التوازي. اضبط عدد المهام في خيار `--parallel` الخاص بـ CMake وفق الموارد المتاحة في runner المختار.

```yaml
    - name: "Build Project"
      run: cmake --build build --config Release --parallel 2
```

علاوة على ذلك، نأخذ في الاعتبار حساب التكلفة. تكلفة الاستخدام الإجمالية $C_{total}$ لـ [GitHub Actions](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) هي مجموع حاصل ضرب وقت تنفيذ الوظيفة $T_i$ في سعر الوحدة للمشغل $R_i$.

$$ C_{total} = \sum_{i=1}^{M} \left( T_i \times R_i \right) $$

هذا تقدير مبسط وليس فاتورة دقيقة، ويمثل $M$ عدد المهام. تُقرَّب مدة الفوترة لكل مهمة إلى الدقيقة التالية، وتختلف الأسعار والرصيد المشمول حسب نوع runner والخطة. راجع [جدول الأسعار الرسمي](https://docs.github.com/en/billing/reference/actions-runner-pricing) للشروط الحالية.

لا يؤدي تقليل وقت البناء إلى تسريع حلقة الملاحظات فحسب، بل يؤدي أيضًا بشكل مباشر إلى تقليل تكاليف تشغيل المشروع (خاصة بالنسبة للمستودعات الخاصة). إذا كانت هناك حاجة إلى سرعات أعلى، فإن تطبيق `ccache` للتخزين المؤقت لنتائج الترجمة يُعد طريقة فعالة. لإعادة استخدام نتائج `ccache` بين تشغيلات CI، احفظ دليل التخزين المؤقت واستعده باستخدام ذاكرة التخزين المؤقت في GitHub Actions أو آلية مماثلة.

## 6. الاختبار الآلي ودمج المطهرات (Sanitizers)

لمنع الأخطاء بشكل استباقي في C++، يوصى بشدة بتقديم "المطهرات" (Sanitizers) التي تكتشف تسرب الذاكرة والسلوكيات غير المحددة أثناء وقت التشغيل (Runtime)، بالإضافة إلى اختبار الوحدة (Unit Testing). سنستخدم AddressSanitizer (ASAN) و UndefinedBehaviorSanitizer (UBSAN)، وهما مدعومان ضمن سلاسل أدوات المترجم مثل Clang وGCC.

نضيف خيارًا في CMake لتفعيل المطهرات.

```cmake
option(ENABLE_SANITIZERS "Enable ASAN and UBSAN" OFF)
if(ENABLE_SANITIZERS AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address,undefined)
endif()
```

نقوم بتفعيل هذا الخيار في وظيفة Ubuntu الخاصة بمسار CI ونقوم بتشغيل الاختبارات.

```yaml
    - name: "Configure CMake"
      env:
        CC: ${{ matrix.c_compiler }}
        CXX: ${{ matrix.cpp_compiler }}
      run: >
        cmake -B build
        -DCMAKE_BUILD_TYPE=Release
        -DENABLE_SANITIZERS=${{ matrix.os == 'ubuntu-latest' && 'ON' || 'OFF' }}

    - name: "Run CTest"
      working-directory: build
      env:
        ASAN_OPTIONS: "detect_leaks=1:symbolize=1"
        UBSAN_OPTIONS: "print_stacktrace=1"
      run: ctest --build-config Release --output-on-failure --parallel 2
```

نستخدم أمر `ctest` لتشغيل الاختبارات. من خلال تحديد `--output-on-failure`، سيتم عرض السجلات التفصيلية للاختبارات الفاشلة فقط في مخرجات CI، مما يمنع تضخم السجلات.

## 7. قياس التغطية (Code Coverage)

يعد تصور مقدار الكود الذي تغطيه الاختبارات أمرًا مهمًا لضمان الجودة. باستخدام بيئة Linux (GCC)، نقيس التغطية بواسطة `gcov` و `lcov`.

أولاً، نقوم بتعيين أعلام الترجمة (Compile Flags) في CMake لقياس التغطية.

```cmake
option(ENABLE_COVERAGE "Enable coverage reporting" OFF)
if(ENABLE_COVERAGE AND CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    add_compile_options(--coverage -O0 -g)
    add_link_options(--coverage)
endif()
```

نحدد وظيفة مستقلة لقياس التغطية في [GitHub Actions](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/).

```yaml
  coverage:
    name: "Test Coverage Analysis"
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v7
    
    - name: "Install lcov"
      run: sudo apt-get update && sudo apt-get install -y lcov
      
    - name: "Configure CMake for Coverage"
      run: cmake -B build -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON
      
    - name: "Build & Test"
      run: |
        cmake --build build --parallel 2
        cd build && ctest --output-on-failure
      
    - name: "Generate lcov Report"
      working-directory: build
      run: |
        lcov --capture --directory . --output-file coverage.info
        lcov --remove coverage.info '/usr/*' '*_deps/*' '*tests/*' --output-file coverage.info
        
    - name: "Upload Coverage to Codecov"
      uses: codecov/codecov-action@v7
      with:
        files: build/coverage.info
```
باستخدام أمر `lcov --remove`، يتم استبعاد رؤوس النظام (System Headers) والمكتبات الخارجية (Third-party Libraries) ورمز الاختبار نفسه من قياس التغطية. يتيح لنا هذا الحصول على التغطية الخالصة للكود المصدري الخاص بالمشروع.

## 8. التسليم التلقائي للثنائيات عبر GitHub Releases (CD)

الآن سنبني جزء "CD" من [CI/CD](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/). عندما يقوم المطور بإضافة علامة إصدار في Git (مثل: `v1.2.0`) ويدفعها (Push)، سيتم تلقائيًا تجميع الثنائيات القابلة للتنفيذ لكل نظام تشغيل، وتغليفها في ملفات ZIP أو Tarball، ثم رفعها إلى GitHub Releases.

في هذه الخطوة، نستخدم أداة التغليف `CPack` المرفقة مع CMake.

```yaml
    - name: "Package Application (CPack)"
      if: startsWith(github.ref, 'refs/tags/v')
      working-directory: build
      run: cpack -C Release -V

    - name: "Upload Release Assets"
      if: startsWith(github.ref, 'refs/tags/v')
      uses: softprops/action-gh-release@v3
      with:
        files: |
          build/*.tar.gz
          build/*.zip
          build/*.sh
          build/*.exe
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

في هذا التصميم، يجمع دفع tag عناصر البناء في مهمة إصدار مخصصة ثم ينشرها على صفحة الإصدارات. يتطلب إنشاء الإصدار صلاحية `contents: write`. في الإنتاج، امنح هذه الصلاحية لمهمة الإصدار وحدها، وقيّد مهام البناء والاختبار بصلاحية `contents: read`.

## 9. ملف [Workflow](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) YAML الكامل

يظهر أدناه الكود الكامل والقوي والعملي لملف `.github/workflows/main.yml` الذي يجمع كل العناصر التي شرحناها حتى الآن.

```yaml
name: "C++ CI/CD Pipeline"

on:
  push:
    branches: [ "main", "develop" ]
    tags: [ "v*.*.*" ]
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read

env:
  BUILD_TYPE: Release

jobs:
  static-analysis:
    name: "Static Analysis (Clang-Tidy)"
    runs-on: ubuntu-latest
    steps:
    - name: "Checkout Repository"
      uses: actions/checkout@v7

    - name: "Install clang-tidy"
      run: sudo apt-get update && sudo apt-get install -y clang-tidy

    - name: "Configure CMake for clang-tidy"
      run: cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_CXX_COMPILER=clang++

    - name: "Run clang-tidy"
      run: find src tests -name '*.cpp' -print0 | xargs -0 clang-tidy -p build

  build-and-test:
    name: "Build [${{ matrix.os }} | ${{ matrix.compiler }}]"
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        include:
          - os: ubuntu-latest
            compiler: gcc
            c_compiler: gcc
            cpp_compiler: g++
          - os: ubuntu-latest
            compiler: clang
            c_compiler: clang
            cpp_compiler: clang++
          - os: windows-latest
            compiler: msvc
            c_compiler: cl
            cpp_compiler: cl
          - os: macos-latest
            compiler: apple-clang
            c_compiler: clang
            cpp_compiler: clang++

    steps:
    - name: "Checkout Repository"
      uses: actions/checkout@v7

    - name: "Configure CMake"
      env:
        CC: ${{ matrix.c_compiler }}
        CXX: ${{ matrix.cpp_compiler }}
      run: >
        cmake -B build
        -DCMAKE_BUILD_TYPE=${{ env.BUILD_TYPE }}
        -DCPACK_PACKAGE_FILE_NAME=MyCppProject-${{ matrix.os }}-${{ matrix.compiler }}-${{ env.BUILD_TYPE }}
        -DENABLE_SANITIZERS=${{ matrix.os == 'ubuntu-latest' && 'ON' || 'OFF' }}

    - name: "Build Project"
      run: cmake --build build --config ${{ env.BUILD_TYPE }} --parallel 2

    - name: "Run Unit Tests (CTest)"
      working-directory: build
      env:
        ASAN_OPTIONS: "detect_leaks=1:symbolize=1"
        UBSAN_OPTIONS: "print_stacktrace=1"
      run: ctest --build-config ${{ env.BUILD_TYPE }} --output-on-failure --parallel 2

    - name: "Package with CPack"
      if: startsWith(github.ref, 'refs/tags/v')
      working-directory: build
      run: cpack -C ${{ env.BUILD_TYPE }}

    - name: "Upload Release Packages"
      if: startsWith(github.ref, 'refs/tags/v')
      uses: actions/upload-artifact@v7
      with:
        name: release-${{ matrix.os }}-${{ matrix.compiler }}
        path: |
          build/*.tar.gz
          build/*.zip
        if-no-files-found: error

  release:
    name: "Create GitHub Release"
    runs-on: ubuntu-latest
    needs: [build-and-test, static-analysis]
    if: startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: write
    steps:
    - name: "Download Release Packages"
      uses: actions/download-artifact@v8
      with:
        pattern: release-*
        path: release-assets

    - name: "Create Release and Upload Assets"
      uses: softprops/action-gh-release@v3
      with:
        files: |
          release-assets/**/*.tar.gz
          release-assets/**/*.zip
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  coverage:
    name: "Code Coverage Analysis"
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request' || github.ref == 'refs/heads/main'
    steps:
    - name: "Checkout Repository"
      uses: actions/checkout@v7

    - name: "Install lcov"
      run: sudo apt-get update && sudo apt-get install -y lcov

    - name: "Configure CMake for Coverage"
      run: cmake -B build -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON

    - name: "Build Project"
      run: cmake --build build --parallel 2

    - name: "Run Tests"
      working-directory: build
      run: ctest --output-on-failure

    - name: "Generate lcov Report"
      working-directory: build
      run: |
        lcov --capture --directory . --output-file coverage.info
        lcov --remove coverage.info '/usr/*' '*_deps/*' '*tests/*' --output-file coverage.info

    - name: "Upload Coverage to Codecov"
      uses: codecov/codecov-action@v7
      with:
        files: build/coverage.info
        fail_ci_if_error: false
```

## 10. نحو [CI/CD](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) أكثر تقدمًا (التحليل الثابت والتنسيق)

على الرغم من حذف الشرح التفصيلي هنا، يوصى بدمج أدوات إضافية لضمان الجودة في مسار العمل أثناء التشغيل الفعلي.

1. **فرض Clang-Format**: لتقليل عبء مراجعات الكود (Code Review)، قم بدمج فحص نمط الكود (Code Style) باستخدام `clang-format` في CI، واجعل مسار العمل يفشل إذا كان ينتهك قواعد التنسيق.
2. **التحليل الثابت (Clang-Tidy)**: لاكتشاف الأخطاء الكامنة التي لا يمكن منعها بتحذيرات المترجم وحدها، أو الكود غير الفعال (مثل النسخ غير الضروري)، قم بدمج `clang-tidy` في CMake وتشغيله على CI.
3. **استخدام التخزين المؤقت لـ vcpkg / Conan**: في حال استخدام العديد من مكتبات الطرف الثالث، يستغرق بناء التبعيات وقتًا طويلاً. يمكنك تقليل وقت البناء بشكل كبير عن طريق استخدام `actions/cache` من [GitHub Actions](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) للاحتفاظ بالدليل المثبت لـ vcpkg أو التخزين المؤقت لـ Conan.

## الخاتمة

قد يبدو إعداد مسار [CI/CD](https://kenji.blog/ar/p/cicd-pipeline-github-actions-best-practices/) في مشاريع C++ للوهلة الأولى كعقبة كبيرة بسبب الاعتماد على المنصة وتعقيد أدوات البناء. ولكن، من خلال الدمج الصحيح لبيئة GitHub Actions، و Modern CMake، ونظام CTest/CPack، يمكنك الحصول على تدفق تطوير مؤتمت وقوي للغاية.

إن التحقق متعدد المنصات (Cross-platform Verification) باستخدام استراتيجية المصفوفة، واكتشاف الأخطاء أثناء وقت التشغيل عبر المطهرات (Sanitizers)، وقياس التغطية، والنشر التلقائي في GitHub Releases الذي تم شرحه في هذه المقالة هي أفضل الممارسات المعتمدة على نطاق واسع حتى في مشاريع مفتوحة المصدر على المستوى التجاري.

يقلل مسار CI/CD المؤتمت من الوقت الذي يقضيه المطورون في "البحث عن الأخطاء" و"عمليات البناء والإصدار اليدوية" إلى الحد الأدنى، ويصبح أقوى سلاح للتركيز على نشاط البرمجة الإبداعي الأصلي. تأكد من إضافته إلى مشروع C++ الخاص بك لتستمتع بحياة تطوير رشيقة ومريحة.


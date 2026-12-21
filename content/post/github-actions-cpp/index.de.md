---
title: 'Aufbau einer CI/CD-Pipeline für ein C++-Projekt mit GitHub Actions'
slug: 'github-actions-cpp-cicd-pipeline'
date: '2026-09-12T18:00:00+09:00'
image: "eyecatch.jpg"
math: true
mermaid: true
categories: ["programming", "devops"]
tags: ['GitHub Actions', 'CI/CD', 'C++', 'CMake']
---

# Aufbau einer [CI/CD](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/)-Pipeline für C++-Projekte mit [GitHub Actions](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/): Ein vollständiger Leitfaden

Im modernen Softwareentwicklungs-Paradigma sind Continuous Integration (CI) und Continuous Delivery/Deployment (CD) unverzichtbare Elemente für agile Entwicklungsprozesse und die Aufrechterhaltung hochwertiger Software. Unter den zahlreichen Programmiersprachen bringt der Aufbau einer CI/CD-Pipeline für C++ im Vergleich zu anderen Sprachen (wie Python, JavaScript oder [Go](https://kenji.blog/de/p/programming-languages-history-paradigm-evolution/)) einzigartige Schwierigkeiten und Komplexitäten mit sich.

In diesem Artikel wird äußerst detailliert erklärt, wie Sie mit GitHub Actions eine robuste und praktische CI/CD-Pipeline für C++-Projekte von Grund auf neu aufbauen. Wir behandeln alle praktischen Techniken, einschließlich Matrix-Builds auf verschiedenen Plattformen (Windows, Linux, macOS), der Integration des Build-Systems mit CMake, automatisierter Tests mit CTest, der Automatisierung statischer und dynamischer Analysen, der Messung der Testabdeckung und der automatischen Auslieferung kompilierter Binärdateien über GitHub Releases.

## 1. Die Bedeutung von CI/CD in C++-Projekten und spezifische Herausforderungen

Bei der Entwicklung von Webanwendungen oder mit Skriptsprachen reicht es oft aus, Tests und Builds in einem einzelnen [Docker](https://kenji.blog/de/p/docker-container-namespace-cgroups-layers/)-[Container](https://kenji.blog/de/p/docker-container-namespace-cgroups-layers/) durchzuführen. C++ ist jedoch eine nativ kompilierte Sprache und hängt stark von der Hardwarearchitektur und dem Betriebssystem der Ausführungsumgebung ab.

Bei der Einführung von CI/CD in einem C++-Projekt treten hauptsächlich folgende Herausforderungen auf:

1. **Plattformvielfalt**: Verschiedene Betriebssysteme wie Windows, Linux und macOS haben unterschiedliche APIs ([Windows API](/de/p/modern-cpp-win32-api-safe-handling/), POSIX usw.). Es ist an der Tagesordnung, dass Code, der in der lokalen Umgebung eines Entwicklers (z. B. macOS) funktioniert, unter Linux oder Windows zu Kompilierungsfehlern führt.
2. **Unterschiede bei den Compilern**: Wichtige Compiler wie Microsoft Visual C++ (MSVC), die GNU Compiler Collection (GCC) und Clang unterscheiden sich in ihrem Implementierungsgrad der C++-Standards (C++17, C++20, C++23), deren Interpretation und der Strenge der Warnungen.
3. **Build-Zeiten**: Bei großen C++-Projekten ist es nicht ungewöhnlich, dass Builds von einigen zehn Minuten bis zu mehreren Stunden dauern. CI-Umgebungen erfordern Caching-Strategien und Parallelisierung, um effizient mit begrenzten Rechenressourcen zu bauen.
4. **Verwaltung von Abhängigkeiten**: In C++ gibt es keinen absoluten Standard-Paketmanager wie npm oder pip. Es ist notwendig, Bibliotheken in der CI-Umgebung jedes Mal korrekt aufzulösen, z. B. durch die Verwendung von vcpkg, Conan oder CMakes `FetchContent`.
5. **Speicherverwaltung und undefiniertes Verhalten**: Da Zeigeroperationen und manuelle Speicherverwaltung involviert sind, muss nicht nur die reine Logik getestet, sondern auch die Erkennung von Speicherlecks und undefiniertem Verhalten (Undefined Behavior) automatisiert werden.

Um diese Herausforderungen zu meistern, [GitHub Actions](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) ist die optimale Lösung, da es verschiedene OS-VMs on-demand bereitstellen und komplexe [Workflow](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/)s als Code (Configuration as Code) definieren kann.

## 2. Architekturübersicht der [CI/CD](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/)-[Pipeline](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/)

Lassen Sie uns das Gesamtbild der CI/CD-Pipeline, die wir erstellen werden, visualisieren. Das folgende Mermaid-Sequenzdiagramm zeigt den Workflow vom Push des Codes bis zum Release.

```mermaid
sequenceDiagram
    participant Dev as "Entwickler"
    participant Repo as "GitHub Repository"
    participant Action as "GitHub Actions CI/CD"
    participant Rel as "GitHub Releases"

    Dev->>Repo: "Branch pushen / PR öffnen"
    Repo->>Action: "CI-Workflow auslösen"
    
    activate Action
    Action->>Action: "Lint & statische Analyse (Clang-Tidy)"
    
    rect rgb(200, 220, 240)
    note right of Action: "Plattformübergreifender Matrix-Build"
    Action->>Action: "Build auf Ubuntu (GCC/Clang)"
    Action->>Action: "Build auf Windows (MSVC)"
    Action->>Action: "Build auf macOS (Apple Clang)"
    end
    
    Action->>Action: "CTest ausführen (mit ASAN/UBSAN)"
    Action->>Action: "Coverage-Bericht generieren (PR/main only)"
    
    alt "Wenn ein Tag gepusht wird (z.B. v1.0.0)"
        Action->>Action: "Binärdateien mit CPack paketieren"
        Action->>Rel: "ZIP/Tarball zum Release hochladen"
    end
    deactivate Action
    
    Repo-->>Dev: "CI-Status melden (Erfolgreich/Fehlgeschlagen)"
```

In dieser Architektur wird in der Pull-Request-Phase schnelles Feedback (statische Analyse, Build und Test) geliefert, und die Paketierung sowie Verteilung der Artefakte erfolgt zu dem Zeitpunkt, an dem ein Versions-Tag hinzugefügt wird.

## 3. Projekteinrichtung mit modernem CMake

Die Grundlage einer hervorragenden CI-[Pipeline](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) ist ein robustes Build-System. Wir verwenden CMake, den De-facto-Standard in C++. Hierbei verfolgen wir den zielorientierten Ansatz, der als "modernes CMake" bezeichnet wird.

Wir gehen von folgender Verzeichnisstruktur des Projekts aus:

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

Ein Beispiel für die Konfiguration der `CMakeLists.txt` im Stammverzeichnis:

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyCppProject VERSION 1.0.0 LANGUAGES CXX)

# Einstellung des C++-Standards
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF) # Deaktiviert compilerspezifische Erweiterungen für bessere Portabilität

# Striktes Warnungs-Handling
function(set_project_warnings target_name)
    if(MSVC)
        target_compile_options(${target_name} PRIVATE /W4 /WX)
    else()
        target_compile_options(${target_name} PRIVATE -Wall -Wextra -Wpedantic -Werror)
    endif()
endfunction()

# Erstellen des Bibliotheks-Targets
add_library(CalculatorLib src/calculator.cpp)
target_include_directories(CalculatorLib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
set_project_warnings(CalculatorLib)

# Erstellen des ausführbaren Targets
add_executable(MyApplication src/main.cpp)
target_link_libraries(MyApplication PRIVATE CalculatorLib)
set_project_warnings(MyApplication)

# Aktivieren der Tests
enable_testing()
add_subdirectory(tests)

# Definieren der Installationsregeln (für CPack)
include(GNUInstallDirs)
install(TARGETS MyApplication CalculatorLib
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

# Paketierungskonfiguration mit CPack
set(CPACK_PACKAGE_NAME ${PROJECT_NAME})
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_GENERATOR "ZIP;TGZ")
if(WIN32)
    set(CPACK_GENERATOR "ZIP")
endif()
include(CPack)
```

**Wichtige Punkte:**
- `CMAKE_CXX_EXTENSIONS OFF`: Verhindert die Abhängigkeit von nicht-standardkonformen Funktionen wie GNU-Erweiterungen und gewährleistet plattformübergreifende Kompatibilität.
- **Striktes Warnungs-Handling (`-Werror` / `/WX`)**: Indem Compiler-Warnungen in der CI-Umgebung als Fehler behandelt werden, wird eine hohe Codequalität erzwungen.
- **GNUInstallDirs**: Definiert standardmäßige relative Installationsunterverzeichnisse wie `bin` und `lib`. Das Installationspräfix ist separat; CMake verwendet standardmäßig `/usr/local` unter Unix und `C:/Program Files/${PROJECT_NAME}` unter Windows.

## 4. Grundlagen von [GitHub Actions](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) und die Matrix-Strategie

GitHub Actions wird durch YAML-Dateien im Verzeichnis `.github/workflows/` konfiguriert.
Die leistungsstärkste Funktion für C++-Projekte ist die "Matrix-Strategie" (Matrix Strategy). Dadurch können Kombinationen aus Betriebssystemen und Compilern dynamisch generiert und parallel ausgeführt werden.

```mermaid
graph TD
    A["Workflow auslösen"] --> B["Matrix-Job-Evaluierung"]
    B --> C["Ubuntu (GCC)"]
    B --> D["Ubuntu (Clang)"]
    B --> E["Windows (MSVC)"]
    B --> F["macOS (Apple Clang)"]
```

Im Folgenden ist die grundlegende Job-Definition in YAML für einen Matrix-Build dargestellt:

```yaml
jobs:
  build:
    name: "Build & Test [${{ matrix.os }} - ${{ matrix.compiler }}]"
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false # Setzt die Builds für andere Betriebssysteme fort, auch wenn ein Job fehlschlägt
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

`fail-fast: false` ist sehr wichtig. Wenn man beispielsweise versehentlich eine Linux-spezifische API verwendet, schlägt der Ubuntu-Build fehl, aber man möchte gleichzeitig wissen, ob der Windows-Build erfolgreich gewesen wäre.

## 5. Build-Kosten und Optimierung der Parallelverarbeitung mit dem Amdahlschen Gesetz

[CI/CD](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) in Cloud-Umgebungen ist ein Kampf gegen die Zeit, und Build-Zeiten wirken sich direkt auf Wartezeiten der Entwickler sowie auf laufende Kosten aus.
Lassen Sie uns hier die Optimierung der Build-Zeiten mathematisch anhand des "Amdahlschen Gesetzes" (Amdahl's Law) aus der Informatik betrachten.

Das Amdahlsche Gesetz definiert die theoretische maximale Geschwindigkeitssteigerung $S(N)$ bei Verwendung von $N$ Prozessoren, wenn $P$ der Anteil des Programms ist, der parallelisiert werden kann, wie folgt:

$$ S(N) = \frac{1}{(1 - P) + \frac{P}{N}} $$

Einzelne Übersetzungseinheiten (`.cpp`-Dateien) lassen sich parallel kompilieren, sofern Abhängigkeiten und generierte Dateien dies zulassen. Die CMake-Konfiguration erfolgt normalerweise vor dem Build; einzelne Targets werden meist seriell gelinkt, unabhängige Targets können jedoch parallel gebaut und gelinkt werden.

Angenommen, 80 % der gesamten Build-Zeit des Projekts entfallen auf die Kompilierungsphase ($P = 0.8$) und 20 % auf die sequenzielle Phase ($1 - P = 0.2$).
Die CPU-Anzahl von GitHub-hosted Runnern hängt von Repository-Sichtbarkeit, Tarif und Runner-Label ab. Die folgende Rechnung verwendet $N = 2$ als Beispiel. Prüfe die [offiziellen Runner-Spezifikationen](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) für den gewählten Runner.

$$ S(2) = \frac{1}{0.2 + \frac{0.8}{2}} = \frac{1}{0.2 + 0.4} = \frac{1}{0.6} \approx 1.67 $$

In diesem Modell ist $S(2) \approx 1{,}67$ ein idealisierter theoretischer Wert. Die tatsächliche Beschleunigung hängt von I/O, Arbeitsspeicher, Abhängigkeiten und Parallelisierungseffizienz ab. Passe die Job-Anzahl für CMake `--parallel` an die Ressourcen des gewählten Runners an.

```yaml
    - name: "Projekt bauen"
      run: cmake --build build --config Release --parallel 2
```

Darüber hinaus berücksichtigen wir die Kostenberechnung. Die Gesamtkosten $C_{total}$ für die Nutzung von [GitHub Actions](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) sind die Summe der Produkte aus der Ausführungszeit $T_i$ des Jobs und dem Stückpreis $R_i$ des Runners.

$$ C_{total} = \sum_{i=1}^{M} \left( T_i \times R_i \right) $$

Dies ist eine vereinfachte Schätzung, keine genaue Rechnung; $M$ ist die Jobanzahl. Abrechenbare Zeit wird pro Job auf die nächste Minute aufgerundet, Preise und enthaltenes Guthaben hängen von Runner-Typ und Tarif ab. Aktuelle Bedingungen finden Sie in der [offiziellen Preisliste](https://docs.github.com/en/billing/reference/actions-runner-pricing).

Die Reduzierung der Build-Zeit beschleunigt nicht nur die Feedback-Schleife, sondern führt auch direkt zu einer Senkung der Betriebskosten des Projekts (insbesondere bei privaten Repositories). Wenn noch mehr Geschwindigkeit gefordert ist, ist die Einführung von `ccache` zum Cachen der Kompilierungsergebnisse eine effektive Methode. Um `ccache`-Ergebnisse zwischen CI-Läufen wiederzuverwenden, speichern und laden Sie das Cache-Verzeichnis über den GitHub-Actions-Cache oder einen vergleichbaren Speicher.

## 6. Automatisierte Tests und Integration von Sanitizers

Um Fehler in C++ präventiv zu vermeiden, wird dringend empfohlen, neben Unit-Tests sogenannte "Sanitizer" einzuführen, die Speicherlecks und undefiniertes Verhalten zur Laufzeit erkennen. Wir verwenden AddressSanitizer (ASAN) und UndefinedBehaviorSanitizer (UBSAN), die von Compiler-Toolchains wie Clang und GCC unterstützt werden.

Fügen Sie eine Option in CMake hinzu, um die Sanitizer zu aktivieren.

```cmake
option(ENABLE_SANITIZERS "Enable ASAN and UBSAN" OFF)
if(ENABLE_SANITIZERS AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address,undefined)
endif()
```

Aktivieren Sie diese Option für den Ubuntu-Job in der CI-[Pipeline](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) und führen Sie die Tests aus.

```yaml
    - name: "CMake konfigurieren"
      env:
        CC: ${{ matrix.c_compiler }}
        CXX: ${{ matrix.cpp_compiler }}
      run: >
        cmake -B build
        -DCMAKE_BUILD_TYPE=Release
        -DENABLE_SANITIZERS=${{ matrix.os == 'ubuntu-latest' && 'ON' || 'OFF' }}

    - name: "CTest ausführen"
      working-directory: build
      env:
        ASAN_OPTIONS: "detect_leaks=1:symbolize=1"
        UBSAN_OPTIONS: "print_stacktrace=1"
      run: ctest --build-config Release --output-on-failure --parallel 2
```

Zur Testausführung wird der Befehl `ctest` verwendet. Durch die Angabe von `--output-on-failure` werden nur die detaillierten Protokolle der fehlgeschlagenen Tests in der CI-Ausgabe angezeigt, was verhindert, dass das Protokoll zu groß wird.

## 7. Messung der Testabdeckung (Code Coverage)

Die Visualisierung, wie viel Code durch Tests abgedeckt ist, ist für die Qualitätssicherung wichtig. Unter Verwendung der Linux-Umgebung (GCC) messen wir die Abdeckung mit `gcov` und `lcov`.

Zuerst legen wir die Kompilierungsflags für die Coverage-Messung in CMake fest.

```cmake
option(ENABLE_COVERAGE "Enable coverage reporting" OFF)
if(ENABLE_COVERAGE AND CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    add_compile_options(--coverage -O0 -g)
    add_link_options(--coverage)
endif()
```

Wir definieren einen separaten Job in [GitHub Actions](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) für die Coverage-Messung.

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
Durch die Verwendung des Befehls `lcov --remove` werden Systemheader, Bibliotheken von Drittanbietern und der Testcode selbst von der Coverage-Messung ausgeschlossen. Dadurch erhalten wir eine reine Abdeckung des projektspezifischen Quellcodes.

## 8. Automatische Auslieferung von Binärdateien über GitHub Releases (CD)

Wir bauen nun den "CD"-Teil von [CI/CD](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) auf. Wenn ein Entwickler einen Versions-Tag in Git (z. B. `v1.2.0`) zuweist und pusht, werden die ausführbaren Binärdateien für jedes Betriebssystem automatisch kompiliert, in ZIP- oder Tarball-Archiven paketiert und in GitHub Releases hochgeladen.

In diesem Schritt verwenden wir `CPack`, ein mit CMake mitgeliefertes Paketierungstool.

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

Bei diesem Aufbau werden die Build-Artefakte nach dem Push eines Tags in einem eigenen Release-Job gesammelt und auf der Release-Seite veröffentlicht. Zum Erstellen eines Releases ist die Berechtigung `contents: write` erforderlich. Vergib sie in der Praxis nur an den Release-Job und beschränke Build- und Test-Jobs auf `contents: read`.

## 9. Die vollständige [Workflow](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/)-YAML-Datei

Im Folgenden finden Sie den vollständigen Code einer robusten und praktischen `.github/workflows/main.yml`, die alle bisher besprochenen Elemente integriert.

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

## 10. Auf dem Weg zu fortgeschrittenerem [CI/CD](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) (Statische Analyse und Formatierung)

Obwohl wir hier auf eine detaillierte Erklärung verzichten, wird in der Praxis dringend empfohlen, weitere Qualitätssicherungs-Tools in die [Pipeline](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) zu integrieren.

1. **Erzwingung von Clang-Format**: Um den Aufwand für Code-Reviews zu verringern, integrieren Sie die Überprüfung des Code-Stils mit `clang-format` in die CI und lassen Sie die [Pipeline](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) fehlschlagen, wenn Formatierungsregeln verletzt werden.
2. **Statische Analyse (Clang-Tidy)**: Um potenzielle Fehler, die durch Compiler-Warnungen allein nicht verhindert werden können, oder ineffizienten Code (z. B. unnötige Kopien) zu erkennen, integrieren Sie `clang-tidy` in CMake und führen Sie es in der CI aus.
3. **Nutzung von vcpkg / Conan-Caches**: Wenn Sie viele Drittanbieter-Bibliotheken verwenden, kostet das Erstellen der Abhängigkeiten viel Zeit. Durch die Verwendung von `actions/cache` in [GitHub Actions](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) zur Speicherung des vcpkg-Installationsverzeichnisses oder des Conan-Caches können Sie die Build-Zeit drastisch reduzieren.

## Fazit

Der Aufbau einer [CI/CD](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/)-Pipeline in C++-Projekten mag aufgrund der Plattformabhängigkeiten und der Komplexität der Build-Tools auf den ersten Blick als hohe Hürde erscheinen. Durch die richtige Kombination des Ökosystems von GitHub Actions, modernem CMake und CTest/CPack können Sie jedoch einen äußerst leistungsstarken und automatisierten Entwicklungs-[Workflow](https://kenji.blog/de/p/cicd-pipeline-github-actions-best-practices/) erhalten.

Die in diesem Artikel erläuterte plattformübergreifende Validierung mithilfe der Matrix-Strategie, die Erkennung von Laufzeitfehlern mithilfe von Sanitizers, die Coverage-Messung und das automatische Deployment in GitHub Releases sind Best Practices, die auch in kommerziellen Open-Source-Projekten weit verbreitet sind.

Eine automatisierte CI/CD-Pipeline minimiert die Zeit, die Entwickler mit der "Fehlersuche" und "manuellen Build- und Release-Aufgaben" verbringen, und wird zur stärksten Waffe, um sich auf die eigentliche kreative Programmierarbeit zu konzentrieren. Bitte führen Sie sie auch in Ihrem C++-Projekt ein, um ein agiles und sicheres Entwicklerleben zu realisieren.


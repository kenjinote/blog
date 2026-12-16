---
title: "Por qué las consolas antiguas pueden recrearse por software: Arquitectura de emuladores — Intérpretes, JIT Dynarec, Fastmem y precisión de ciclo"
description: "Un repaso de la emulación de consolas, desde los intérpretes y la recompilación JIT hasta el mapeo de memoria y la sincronización de chips, con atención al equilibrio entre precisión, compatibilidad y rendimiento."
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-13"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciencias de la Computación"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---
## 1. Del silicio a las matemáticas: máquina de Turing universal y máquinas de estados finitos

Las consolas NES, SNES, PlayStation 2 y GameCube combinan procesadores, memoria y dispositivos especializados. Un emulador puede reproducir algunos de sus comportamientos en otro sistema y ejecutar software creado para la consola; la compatibilidad, la temporización y la fidelidad dependen de la implementación y la configuración.

### 1.1 Máquina de Turing universal y computabilidad

Una máquina de Turing universal puede simular el cálculo de otra máquina a partir de su descripción y sus datos de entrada. Turing presentó este modelo en [«On Computable Numbers, with an Application to the Entscheidungsproblem»](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf). La relación se expresa de forma esquemática así:

$$U(\langle M \rangle, x) = M(x)$$

Es una posibilidad teórica, no una prueba de que un emulador concreto modele todo el comportamiento relevante del hardware ni de que cumpla plazos de tiempo real.

### 1.2 Circuitos digitales como máquinas de estados finitos

En un modelo digital abstracto, los registros y la lógica síncrona de un dispositivo pueden describirse mediante estados discretos, entradas y reglas de transición y salida. Si $S_t$ representa el estado en el instante $t$ e $I_t$ la entrada, una forma de expresarlas es:

$$S_{t+1} = \delta(S_t, I_t)$$
$$O_t = \lambda(S_t, I_t)$$

El modelo ayuda a razonar sobre el comportamiento lógico; no demuestra que un emulador reproduzca la temporización, las señales eléctricas o todos los efectos físicos del hardware.

### 1.3 Emulación y plazos de tiempo real

Para dar una escala aproximada, el SNES NTSC tiene una frecuencia maestra nominal cercana a 21,477272 MHz. Una estimación simplificada con 262 líneas y 1364 ciclos maestros por línea da unos 60,1 fotogramas por segundo, o 16,64 ms por fotograma. Hay excepciones de temporización y dispositivos con relojes independientes, por lo que estos valores no describen cada fotograma exactamente. El emulador debe actualizar su modelo a tiempo para mantener una salida fluida; el almacenamiento en búfer, la planificación y el rendimiento del anfitrión también influyen.

---

## 2. Fundamentos de la emulación de CPU: intérpretes Switch y código threaded

### 2.1 Intérprete clásico de búsqueda, decodificación y ejecución

Un intérprete puede buscar una instrucción invitada, decodificar su opcode y ejecutar el manejador correspondiente dentro de un bucle con una sentencia switch. El ejemplo siguiente es reducido: omite la mayoría de las instrucciones, las excepciones y la temporización detallada del bus.

```c
void cpu_run_timeslice(CPUState *cpu) {
    while (cpu->cycles_remaining > 0) {
        uint8_t opcode = bus_read8(cpu, cpu->pc++);
        switch (opcode) {
        case 0xA9: /* LDA #imm: carga inmediata */
            cpu->a = bus_read8(cpu, cpu->pc++);
            cpu->flag_z = (cpu->a == 0);
            cpu->flag_n = (cpu->a & 0x80) != 0;
            cpu->cycles_remaining -= 2;
            break;
        case 0x4C: /* JMP abs: salto absoluto */
            cpu->pc = bus_read16(cpu, cpu->pc);
            cpu->cycles_remaining -= 3;
            break;
        default:
            cpu_raise_illegal_opcode(cpu, opcode);
            return;
        }
    }
}
```

Un intérprete Switch suele ser sencillo de implementar y depurar. El compilador puede traducir un switch denso en una tabla de saltos con una rama indirecta, pero el código generado depende del compilador, sus opciones y los casos. El coste de una predicción fallida depende del procesador anfitrión y del flujo de instrucciones invitadas; no existe una penalización fija por instrucción.

### 2.2 Predicción de ramas indirectas

Una rama indirecta puede elegir entre varios manejadores. La eficacia del predictor depende del diseño del procesador, de la salida del compilador y del programa ejecutado. Los fallos desperdician parte del trabajo especulativo, pero su frecuencia y coste se deben medir: no se puede afirmar que el predictor falle siempre.

### 2.3 Código threaded directo e intérpretes de llamadas terminales

La extensión de etiquetas como valores de GCC y Clang permite colocar puntos de despacho en los manejadores de opcode. Si el compilador conserva esas ramas separadas, algunos programas pueden beneficiarse; también puede combinarlas. El resultado depende del compilador, del anfitrión y de la carga de trabajo. Véase la evaluación de [Ertl y Gregg](https://jilp.org/vol5/v5paper12.pdf). Un intérprete de llamadas terminales es otra opción, con restricciones del compilador y de las firmas de función; una llamada terminal no garantiza mejor rendimiento.

```c
/* Fragmento ilustrativo para GCC/Clang; faltan entradas y manejo de errores. */
void cpu_run_threaded(CPUState *cpu) {
    static const void *dispatch[256] = {
        [0xA9] = &&op_lda, [0x4C] = &&op_jmp
    };
#define DISPATCH() do { \
    if (cpu->cycles_remaining <= 0) return; \
    uint8_t op = bus_read8(cpu, cpu->pc++); \
    goto *dispatch[op]; \
} while (0)
    DISPATCH();
op_lda:
    cpu->a = bus_read8(cpu, cpu->pc++);
    cpu->cycles_remaining -= 2;
    DISPATCH();
op_jmp:
    cpu->pc = bus_read16(cpu, cpu->pc);
    cpu->cycles_remaining -= 3;
    DISPATCH();
}
```

Un intérprete threaded todavía busca y decodifica cada instrucción. Un JIT puede reutilizar bloques traducidos, aunque añade costes de compilación, caché e invalidación.

---

## 3. Traducción binaria dinámica (DBT / JIT Dynarec)

Muchos emuladores y sistemas de traducción usan traducción binaria dinámica para ejecutar código invitado. También se conoce como recompilación dinámica o compilación just-in-time. Hay implementaciones que combinan JIT e interpretación; sus estructuras y resultados varían.

### 3.1 Flujo de recompilación JIT

Cuando el contador de programa invitado llega a un bloque aún no traducido, un JIT puede traducirlo y guardar el código anfitrión en una caché. La traducción se puede reutilizar mientras el bloque siga siendo válido. Este es un esquema común, no una descripción idéntica de todos los proyectos.

```mermaid
flowchart TD
    A["Contador de programa invitado"] --> B{"¿Hay un bloque válido en la caché JIT?"}
    B -- "Sí" --> C["Ejecutar el código anfitrión traducido"]
    B -- "No" --> D["Decodificar instrucciones invitadas y formar un bloque"]
    D --> E["Elevar operaciones a una representación intermedia"]
    E --> F["Optimizar según la semántica invitada"]
    F --> G["Seleccionar instrucciones anfitrionas y asignar registros"]
    G --> H["Emitir y almacenar el código traducido"]
    H --> C
    C --> I["Actualizar ciclos, eventos e interrupciones"]
```

### 3.2 Bloques básicos y representación intermedia SSA

Algunos JIT elevan las instrucciones invitadas a una representación intermedia antes de generar código anfitrión. SSA (asignación única estática) facilita el análisis de dependencias y ciertas optimizaciones. Las operaciones implícitas del procesador invitado, como las banderas o los efectos de memoria, deben conservarse cuando sean observables.

### 3.3 Eliminación de banderas muertas

Si una instrucción actualiza banderas que se sobrescriben antes de ser leídas, el compilador puede omitir parte de ese cálculo. La cantidad eliminable depende del flujo de instrucciones y de la implementación; no hay un porcentaje universal. En el ejemplo, las dos primeras operaciones no necesitan guardar banderas y la rama solo consulta si el último resultado es cero.

```nasm
; Ejemplo esquemático de banderas invitadas
ADDS r0, r1, #4      ; sus banderas se sobrescriben antes de leerse
ADDS r2, r3, r0       ; sus banderas también se sobrescriben
SUBS r4, r2, #1       ; la rama siguiente solo consulta Z
BNE  loop_target
```

```c
/* Pseudocódigo: antes y después de un análisis de vivacidad. */
r0 = add_with_flags(r1, 4, &flags);  /* banderas muertas en este ejemplo */
r2 = add_with_flags(r3, r0, &flags);
r4 = sub_with_flags(r2, 1, &flags);
if (!flags.z) goto loop_target;

/* Forma simplificada posible; la salida real depende del backend. */
r0 = r1 + 4;
r2 = r3 + r0;
r4 = r2 - 1;
if (r4 != 0) goto loop_target;
```

### 3.4 Asignación de registros y encadenamiento de bloques

Un backend puede mantener algunos valores invitados en registros anfitriones y enlazar bloques traducidos que sigan siendo válidos para reducir despachos. La asignación, los derrames a memoria y la forma de los enlaces dependen de la arquitectura y del compilador JIT.

### 3.5 Código automodificable y coherencia de la caché

Cuando el programa invitado modifica instrucciones ya traducidas, el emulador debe invalidar o actualizar los bloques afectados. Los proyectos pueden usar operaciones explícitas de caché, seguimiento de escrituras, protección de páginas u otros mecanismos. La técnica depende de la arquitectura invitada y de la plataforma anfitriona.

La tabla resume diferencias generales, no cifras de rendimiento:

| Aspecto | Intérprete Switch | Intérprete threaded | JIT / Dynarec |
| :--- | :--- | :--- | :--- |
| Mecanismo | Busca, decodifica y despacha cada instrucción | Despacha desde los manejadores de opcode | Traduce y puede reutilizar bloques anfitriones |
| Rendimiento | Depende del compilador, anfitrión y carga | Puede mejorar ciertos patrones de despacho; hay que medir | Reduce trabajo repetido en algunos programas, con costes de compilación y caché |
| Optimización | Menor contexto entre instrucciones | Sigue siendo interpretación por instrucción | Puede usar análisis intermedios y asignación de registros |
| Complejidad | Relativamente directo; aún debe modelar el hardware | Usa extensiones en algunos compiladores | Requiere backend, código generado e invalidación |
| Temporización | Puede actualizar ciclos por instrucción; el bus requiere modelado adicional | Similar, según el diseño | Debe gestionar eventos, ciclos e interrupciones dentro y entre bloques |

---

## 4. Memoria y Fastmem

### 4.1 Mapas de memoria y E/S mapeada en memoria

El espacio de direcciones de una consola puede incluir RAM, espejos, ROM y registros de E/S mapeada en memoria (MMIO). Una escritura a un registro MMIO puede iniciar DMA o cambiar un dispositivo, en vez de guardar un byte en RAM. El siguiente pseudocódigo muestra una estrategia de despacho simplificada; los rangos y las reglas de error varían según el sistema.

```c
void bus_write32(System *sys, uint32_t addr, uint32_t value) {
    if (addr < RAM_END) {
        ram_write32(sys, addr, value);
    } else if (is_mmio(addr)) {
        mmio_dispatch_write(sys, addr, value);
    } else if (is_read_only_rom(addr)) {
        return; /* política ilustrativa para esta ROM */
    } else {
        cpu_raise_bus_error(sys->cpu, addr);
    }
}
```

Las comprobaciones de software pueden añadir trabajo en las rutas de memoria. Su coste depende del mapa, el patrón de acceso, el anfitrión y la implementación; optimizar las operaciones aritméticas no siempre es suficiente.

### 4.2 Fastmem

Algunos emuladores usan memoria virtual del anfitrión para acortar ciertas rutas de RAM. Fastmem no tiene una única implementación ni exige siempre reservar una región contigua de 4 GB. El tamaño de las regiones, los alias, las trampas y el tratamiento de MMIO dependen del proyecto y de la plataforma. Cuando una dirección corresponde a RAM, una ruta JIT simplificada podría parecerse a esta, pero no es una representación universal:

```nasm
; Base y dirección invitada según la convención de una implementación
mov eax, dword ptr [rbx + rdi]   ; acceso rápido ilustrativo a RAM
```

Fastmem puede reducir algunas comprobaciones por software. No elimina el coste del acceso a memoria ni el tratamiento especial de MMIO, regiones sin asignar y fallos.

---

## 5. Concurrencia, temporización y precisión de ciclo

Las consolas contienen dispositivos que funcionan en paralelo. El emulador debe reproducir las interacciones y los tiempos relevantes para la compatibilidad buscada. Un informe de [Ars Technica de 2011](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/) recoge que una versión de bsnes centrada en la precisión necesitaba alrededor de 2–3 GHz según el juego. Es una observación de una época, implementación y carga concretas, no un requisito general.

### 5.1 Dispositivos y dominios de reloj del SNES

El SNES tiene varios dispositivos y dominios de reloj. El reloj maestro NTSC es de aproximadamente 21,477272 MHz. La CPU Ricoh 5A22, el controlador DMA/HDMA y las dos PPU participan en el funcionamiento del bus y la pantalla; el subsistema de audio SPC700/S-DSP usa un reloj independiente. Algunos cartuchos incorporan chips como SA-1 o Super FX. Los detalles deben comprobarse con la documentación del dispositivo y la implementación; una sola cifra de CPU no describe toda la temporización. Véanse las [notas de temporización de SNESdev](https://snes.nesdev.org/wiki/Timing).

### 5.2 Efectos raster y renderizado por líneas

Muchas líneas NTSC tienen 1364 ciclos maestros, aunque existen excepciones. Un renderizador por líneas puede ejecutar la CPU durante una línea y dibujarla en un solo lote; si un registro cambia y vuelve a su valor antes del renderizado, el lote puede perder un efecto intermedio. [Air Strike Patrol](https://archive.ares-emu.net/near.sh/articles/emulation/state-of-emulation-iii.html) es un ejemplo documentado: interrupciones temporizadas cambian brevemente el registro de brillo durante varias líneas para dibujar la sombra del avión. La descripción siguiente es esquemática, no fija ciclos ni píxeles exactos.

```mermaid
flowchart TD
    subgraph Coarse["Lote por línea: aproximación"]
        A["La CPU avanza mientras el brillo cambia brevemente"] --> B["La PPU dibuja al final con el estado que observa"]
        B --> C["El efecto intermedio podría perderse"]
    end
    subgraph Fine["Coordinación más fina entre dispositivos"]
        D["La CPU escribe un registro de pantalla"] --> E["El emulador sincroniza el trabajo pendiente de la PPU"]
        E --> F["Continúa la emulación con el nuevo valor"]
    end
```

### 5.3 Sincronización con eventos y corrutinas

Una opción es coordinar los modelos de CPU, PPU, DMA y audio mediante eventos o corrutinas cooperativas, como [libco](https://bsnes.org/articles/cooperative-threading). El planificador puede avanzar un dispositivo cuando sea necesario sincronizarlo con otro. La granularidad, el coste de cambio y la fidelidad alcanzable dependen de la implementación. Los dominios de reloj independientes, incluido el de audio del SNES, también requieren modelar sus relaciones y puntos de sincronización.

En general, la elección de una técnica implica distintos costes y compromisos; no determina por sí sola la precisión ni el rendimiento:

| Área | Técnica | Idea principal | Consideraciones |
| :--- | :--- | :--- | :--- |
| Ejecución de CPU | Intérprete Switch | Busca, decodifica y ejecuta cada instrucción en un bucle | Directo de implementar; la temporización depende del modelo |
| Ejecución de CPU | Threaded code / tail call | Despacha desde los manejadores de opcode | El efecto depende del compilador, el anfitrión y la carga |
| Ejecución de CPU | JIT / Dynarec | Traduce bloques invitados a código anfitrión reutilizable | Añade backend, caché, invalidación y gestión de eventos |
| Ejecución de CPU / SO | HLE | Sustituye algunas llamadas de BIOS, SO o DSP por rutinas del anfitrión | Puede diferir del comportamiento de bajo nivel |
| Memoria | Despacho de bus por software | Enruta las operaciones a RAM, ROM o MMIO | El coste y la fidelidad dependen del mapa y la implementación |
| Memoria | Fastmem | Usa memoria virtual del anfitrión para algunas rutas | MMIO, protección y fallos requieren tratamiento especial |
| Sincronización | Por línea de barrido | Agrupa el avance de CPU y PPU por intervalos | Puede perder cambios de registro dentro de una línea |
| Sincronización | Por ciclos / eventos | Avanza dispositivos con una granularidad elegida | Puede modelar interacciones finas; el coste depende del diseño |

---

## 6. Comportamientos de coma flotante, Run-Ahead, FPGA y preservación

### 6.1 Comportamiento de coma flotante de PS2

La Emotion Engine y las unidades vectoriales VU0/VU1 de PlayStation 2 no coinciden en todos los detalles con IEEE 754. Por ejemplo, algunos patrones de bits que IEEE 754 reserva para Inf y NaN pueden tener otra interpretación en las unidades de PS2. El desbordamiento, los valores no normalizados y el redondeo dependen de la unidad y de la instrucción; véase la [referencia técnica de PS2](https://israpps.github.io/ps2tek/). PCSX2 incluye opciones de desbordamiento y correcciones específicas, pero no se debe asumir una única ruta de implementación para todas las operaciones ([configuración de PCSX2](https://github.com/PCSX2/pcsx2/blob/master/pcsx2/Config.h)).

### 6.2 Run-Ahead y latencia interna del juego

Algunos juegos tardan uno o más fotogramas desde que leen una entrada hasta que esta aparece en pantalla. Run-Ahead utiliza estados guardados y simulación adelantada para compensar una cantidad configurable de latencia interna del juego. En un ejemplo simplificado con dos fotogramas de latencia, el estado adelantado puede representarse así:

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

La salida intermedia suele descartarse en este tipo de esquema; el manejo concreto del estado y de la salida depende de la implementación. Run-Ahead puede aumentar la carga del anfitrión y no garantiza reducir toda la latencia entre el mando y la pantalla ni superar siempre a la consola original. Consulta la [documentación de Libretro](https://docs.libretro.com/guides/runahead/).

### 6.3 FPGA y emulación por software

Una FPGA configura bloques lógicos y sus interconexiones; un núcleo puede describirse en Verilog o VHDL. Una implementación FPGA no coincide automáticamente con el comportamiento original: tanto el diseño lógico como la emulación por software dependen de los modelos, las mediciones y la validación disponibles.

### 6.4 Preservación digital

La documentación de hardware, las imágenes de software verificadas, la información de derechos y los dispositivos de lectura utilizables ayudan a conservar el patrimonio digital. Los medios y los componentes electrónicos pueden fallar de distintas maneras. Un emulador permite ejecutar ciertos programas en otros sistemas, pero el código fuente por sí solo no conserva todos los comportamientos del hardware.

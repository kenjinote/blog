---
title: "Arquitectura masivamente paralela de las GPU y CUDA: SIMT, warps y Tensor Cores"
description: "Cómo contribuyen los SM, la planificación de warps, los Tensor Cores y la memoria compartida al cálculo paralelo en GPU."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# Arquitectura masivamente paralela de las GPU y CUDA: SIMT, warps y Tensor Cores

La tecnología fundamental que respalda la ciencia computacional avanzada moderna, la inteligencia artificial, el aprendizaje profundo (Deep Learning) y los gráficos por computadora de alta definición es la GPU (Graphics Processing Unit). En este artículo, analizaremos profundamente la arquitectura de la GPU y los aspectos físicos y de hardware de CUDA (Compute Unified Device Architecture), la plataforma de computación paralela que opera sobre ella. En lugar de una simple sintaxis de programación, desglosaremos a fondo "por qué el hardware está diseñado de esta manera" y "cómo logra un rendimiento de cálculo extremo" desde la perspectiva de los multiprocesadores de transmisión (SM), el modelo de ejecución SIMT, la programación de warps, los Tensor Cores y la jerarquía de memoria.

## Capítulo 1: El punto de divergencia en la filosofía de diseño entre CPU y GPU

### 1.1 Búsqueda de baja latencia vs Búsqueda de alto rendimiento (throughput)
Las CPU y las GPU suelen diseñarse con distintos equilibrios entre latencia y throughput. Las CPU tienden a ofrecer un buen rendimiento por hilo en tareas de propósito general, mientras que las GPU buscan un throughput alto cuando muchas operaciones pueden ejecutarse en paralelo. Son tendencias generales: el diseño concreto depende de la arquitectura, el producto y la carga de trabajo.

Una CPU puede usar predicción de saltos, ejecución fuera de orden y cachés para reducir el efecto de las dependencias y las esperas de memoria. El tamaño y la implementación de estos recursos varían entre productos, y por sí solos no garantizan un mayor rendimiento monohilo para todas las tareas.

Históricamente, las cargas gráficas, como aplicar operaciones de sombreado a muchos elementos, contribuyeron al desarrollo de las GPU. Las GPU modernas también incorporan cachés y lógica de control. Según sus objetivos de diseño, equilibran esos recursos con los destinados a la ejecución paralela; no se componen únicamente de unidades aritméticas simples.
### 1.2 Distribución del área del chip entre caché, circuitos de control y ALU
La manera en que se distribuye el área limitada (presupuesto de transistores) del chip de silicio (die) determina las diferencias en la arquitectura de ambos.

- **Distribución del área del chip de la CPU**: La proporción dedicada a caché y control varía según la CPU. No hay base para afirmar en general que estas estructuras ocupen más de la mitad de cualquier chip de CPU.
- **Distribución del área del chip de la GPU**: Las GPU dedican una parte importante del chip a unidades de ejecución paralela dentro de los SM, pero también incluyen caché y lógica de control. Las proporciones varían según el producto y la generación; no puede afirmarse en general que la mayor parte del chip sean núcleos CUDA. NVIDIA describe la GPU como una estructura con SM, caché L2 y DRAM de gran ancho de banda ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

Las GPU no ocultan la latencia de memoria prescindiendo de las cachés. Usan una jerarquía de memoria que las incluye y pueden emitir instrucciones de otros warps listos mientras uno espera. Cuánta latencia se oculta depende de los warps residentes que estén listos y de las dependencias entre instrucciones; la ocupación por sí sola no determina el rendimiento. Véase la [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Capítulo 2: La esencia del modelo de ejecución SIMT

### 2.1 Diferencias entre SIMD y SIMT
Como clasificación del procesamiento paralelo existe la taxonomía de Flynn, y el modelo de ejecución de la GPU a menudo se compara con SIMD (Single Instruction, Multiple Data). Las instrucciones de extensión vectorial de la CPU (como AVX) son puramente SIMD, procesando múltiples datos con una sola instrucción (por ejemplo, ocho números de coma flotante de 32 bits almacenados en un registro de 256 bits). En SIMD, es extremadamente difícil ejecutar diferentes bifurcaciones (if-else) para cada elemento de los datos. [guía de vectorización de Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Por otro lado, el modelo de ejecución de CUDA propuesto por NVIDIA se denomina **SIMT (Single Instruction, Multiple Threads)**. En SIMT, varios "hilos" independientes forman grupos (llamados "warps", de los que hablaremos más adelante) y comparten y ejecutan la misma instrucción. Sin embargo, a diferencia de SIMD, cada hilo en SIMT tiene su **estado de registro independiente y un contador de dirección de instrucción (en el modelo de programación)**. Esto permite a los programadores escribir código como si cada hilo funcionara de manera independiente. Esto describe el modelo de programación; los detalles de la ejecución física pueden variar según la arquitectura de la GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 El "Warp" como unidad de 32 hilos
La GPU organiza la ejecución en warps de 32 hilos. El planificador selecciona un warp listo y emite una instrucción común para sus lanes activas. Cada lane procesa sus propios datos, mientras que el ancho físico de ejecución y el grado de simultaneidad dependen de la arquitectura.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 La penalización física de la divergencia de warp (Warp Divergence)

En el modelo SIMT de CUDA, se emite una instrucción común a las lanes activas de un warp. Si las lanes de un warp siguen ramas distintas, se ejecutan las instrucciones de cada ruta necesaria con activas las lanes que la toman e inactivas las demás. El compilador también puede transformar una rama condicional en instrucciones predicadas, por lo que la secuencia de instrucciones generada depende del código y de la arquitectura.

La divergencia puede reducir la utilización de las lanes o aumentar las instrucciones ejecutadas. Su efecto depende de la longitud de las rutas, los hilos participantes y las instrucciones generadas; 32 rutas posibles no implican que todo el kernel sea necesariamente 32 veces más lento. Mida el efecto mediante profiling antes de optimizar. Consulte la [guía de buenas prácticas de NVIDIA CUDA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Capítulo 3: Anatomía del hardware del Multiprocesador de Transmisión (SM)

La GPU está compuesta por un conjunto de numerosos **Multiprocesadores de Transmisión (SM: Streaming Multiprocessor)**. El SM es el verdadero motor de cálculo de la GPU. En arquitecturas modernas (ej: Hopper H100), hay más de 100 SM integrados en un solo chip de GPU. El documento de arquitectura H100 de NVIDIA indica 132 SM para H100 SXM5 y 114 SM para H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Estructura del pipeline dentro del SM
El número y la organización de las subparticiones del SM varían según la arquitectura de la GPU. Los planificadores de warps y las unidades de despacho emiten instrucciones de warp hacia las unidades de ejecución.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Programador de warps (Warp Scheduler)**: Selecciona un warp cuya siguiente instrucción está lista y la emite. El contexto de ejecución del warp permanece en el SM durante toda su vida, por lo que el cambio de warp no requiere guardar el contexto en memoria. Elegir otro warp apto puede ayudar a ocultar la espera, pero depende de los warps aptos y de las dependencias entre instrucciones, así que no está garantizado ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Unidad de Despacho (Dispatch Unit)**: Emite instrucciones a los warps programados.
- **Núcleo CUDA (CUDA Core - INT32 / FP32 / FP64 ALU)**: La unidad que realiza las operaciones matemáticas de enteros y de punto flotante reales.
- **Unidad de Carga/Almacenamiento (LD/ST Unit)**: Se encarga de leer y escribir en la memoria.
- **Unidad de Funciones Especiales (SFU)**: Hardware dedicado a calcular rápidamente funciones trascendentales como seno, coseno, exponencial y recíprocos.

La estructura de la canalización y la latencia de las instrucciones dependen de la arquitectura de la GPU y del tipo de instrucción. NVIDIA publica el rendimiento aritmético por Compute Capability. Emitir instrucciones de otros warps listos puede ayudar a ocultar la latencia, pero no garantiza que la canalización esté siempre llena. Véase la [guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 El archivo de registros masivo y la presión de registros
Cada SM tiene un archivo de registros que almacena valores locales de los hilos. Su capacidad varía según la arquitectura de GPU y es un recurso finito compartido por los hilos residentes en el SM. El compilador determina el uso de registros por hilo, lo que influye en cuántos bloques y warps pueden residir simultáneamente.

El contexto de ejecución de un warp, incluidos los contadores de programa y los registros, permanece en el SM durante la vida del warp; por eso, cambiar de warp no requiere guardar y restaurar ese estado en memoria. Un mayor uso de registros por hilo puede reducir el número de warps residentes a la vez. Si la demanda supera la asignación disponible, el compilador puede trasladar valores a la memoria local; ese tráfico adicional puede afectar al rendimiento.
Aquí, «local» describe el ámbito por hilo, no una ubicación física dentro del SM: la memoria local reside en la memoria del dispositivo. El coste de acceso depende del patrón de acceso y de la caché. Consulta la [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Memoria Compartida (Shared Memory) y conflictos de banco
La memoria compartida es un almacenamiento en chip administrado por el programador para intercambiar y reutilizar datos dentro de un bloque de hilos (y, en configuraciones compatibles, dentro de un clúster). En las GPU compatibles, L1 y la memoria compartida utilizan un recurso unificado de caché de datos; la capacidad asignable y su reparto dependen de la arquitectura y de la configuración del kernel.

La estructura física de la memoria compartida se divide en múltiples módulos independientes (generalmente 32) llamados **bancos de memoria (Memory Banks)**. Las direcciones consecutivas de 32 bits se intercalan (asignan) en diferentes bancos.

Cuando los accesos de un warp se asignan a bancos distintos, pueden atenderse sin serialización por conflictos de banco. Esto no significa que la instrucción completa termine en un ciclo; el comportamiento depende del ancho de acceso, la forma de la solicitud y la generación de GPU.
Cuando varios hilos acceden a direcciones distintas del mismo banco, los accesos se serializan y se produce un conflicto de banco. El efecto depende de la solicitud y del patrón de acceso; el grado del conflicto no debe interpretarse como un multiplicador fijo del tiempo total de acceso. El padding puede reducir conflictos en algunos patrones, como la transposición de matrices, pero conviene comprobar su utilidad con el patrón real y mediante perfilado.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Capítulo 4: El pipeline de operaciones de multiplicación y suma de los Tensor Cores

NVIDIA introdujo los Tensor Cores con la arquitectura Volta para acelerar las multiplicaciones de matrices compatibles. Las generaciones posteriores de GPU ampliaron los tipos de datos y las operaciones admitidos. Los Tensor Cores se usan en muchas cargas de trabajo de IA y aprendizaje profundo, pero no todas los utilizan. Consulte la [guía de ajuste de NVIDIA Turing](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 Implementación en hardware de la multiplicación y suma de matrices (MMA)
La multiplicación de matrices (GEMM) es un componente habitual de las cargas de trabajo de redes neuronales, incluidas las operaciones con matrices de pesos y activaciones. Una operación de multiplicación y acumulación de matrices puede escribirse como $D = A \times B + C$, donde A y B tienen dimensiones compatibles, C es la matriz acumuladora y D es el resultado.

Los Tensor Cores son hardware especializado para acelerar operaciones de multiplicación y acumulación de matrices (MMA) con tipos de datos y fragmentos compatibles. Las formas y los tipos admitidos dependen de la arquitectura y la API. Las dimensiones de los tiles no significan que una operación 4×4 o 16×16 termine en un ciclo. Véase la [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Los Tensor Cores ejecutan operaciones MMA mediante hardware paralelo especializado, pero el número de multiplicadores y la organización de los sumadores varían por producto y generación. Los acumuladores MMA se representan como fragmentos en registros, por lo que no es correcto afirmar que nunca se escriben resultados intermedios en registros. Véase la [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 El secreto de la precisión mixta (Mixed-Precision)
Los formatos de entrada, las operaciones MMA y los acumuladores disponibles en Tensor Core dependen de la generación de GPU y de la instrucción/API; no son iguales en todas las GPU.
FP16 y BF16 son formatos habituales en entrenamiento. BF16 tiene el mismo exponente de 8 bits que FP32 y una mantisa más corta, por lo que ofrece más rango dinámico que FP16, pero no garantiza evitar la desaparición del gradiente.
FP8, INT8 e INT4 están disponibles en determinadas generaciones e instrucciones. La menor precisión puede reducir el volumen de datos y aumentar el rendimiento teórico, pero la exactitud y velocidad real dependen de la cuantización/escalado, el modelo y el kernel. Por ejemplo, los Tensor Cores de Hopper admiten entradas FP8 con acumulación FP16 o FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Capítulo 5: Jerarquía de memoria en CUDA y técnicas de optimización

El alto rendimiento de cálculo también requiere suministrar datos de forma eficiente. El ancho de banda o la latencia de memoria pueden limitar algunas cargas, pero el objetivo de optimización depende de cada caso. El perfilado permite detectar el cuello de botella ([guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Los formatos de entrada, las operaciones MMA y los acumuladores disponibles en Tensor Core dependen de la generación de GPU y de la instrucción/API; no son iguales en todas las GPU.
FP16 y BF16 son formatos habituales en entrenamiento. BF16 tiene el mismo exponente de 8 bits que FP32 y una mantisa más corta, por lo que ofrece más rango dinámico que FP16, pero no garantiza evitar la desaparición del gradiente.
FP8, INT8 e INT4 están disponibles en determinadas generaciones e instrucciones. La menor precisión puede reducir el volumen de datos y aumentar el rendimiento teórico, pero la exactitud y velocidad real dependen de la cuantización/escalado, el modelo y el kernel. Por ejemplo, los Tensor Cores de Hopper admiten entradas FP8 con acumulación FP16 o FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 Acceso coalescente en la memoria global
La memoria global es DRAM conectado a la GPU, como HBM o GDDR. La capacidad, el ancho de banda y la latencia varían según el producto y las condiciones de acceso; acceder a ella puede tener más coste que usar memoria en el chip.

Cuando varios hilos acceden a direcciones cercanas, la coalescencia es una optimización importante que puede reducir las transacciones de memoria. Su aplicabilidad y beneficio dependen del patrón de acceso y del perfilado.
La combinación de accesos a memoria global depende de la generación de GPU y del patrón. La guía actual de NVIDIA muestra que, en Compute Capability 6.0 o superior, un warp que lee 32 valores contiguos de 32 bits desde un array alineado usa cuatro transacciones de 32 bytes. La desalineación o los hilos inactivos pueden cambiar el número; no siempre se usa una sola transacción. Véase la [guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Si los accesos de un warp no pueden agruparse, pueden requerirse más transacciones y disminuir el ancho de banda útil. El impacto depende de la alineación, el patrón de acceso y la generación de GPU; no existe una reducción fija.

### 5.2 Ejemplo de código en CUDA C++: Optimización de la transposición de matrices y memoria compartida

Este es un ejemplo de kernel de transposición con memoria compartida. Supone `TILE_DIM=32`, `BLOCK_ROWS=8`, dimensiones de bloque `(32,8)` y dimensiones de grid `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; se omite el código de lanzamiento en el host. Muestra cómo organizar los accesos dentro de un tile, pero no garantiza una mejora. Mídalo con las matrices y la GPU de destino.

```cpp
// Kernel de transposición de matrices optimizado utilizando memoria compartida
// Configurado con TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // En este patrón de transposición de float de 32 bits, se amplía la fila un elemento para evitar conflictos de banco al leer columnas
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Índices globales en la matriz de entrada (para lectura)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Índices globales en la matriz de salida (para escritura)
    // Intercambiar coordenadas del bloque para calcular índices de salida en el tile transpuesto.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Lectura desde la memoria global a la memoria compartida (acceso coalescente)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Los hilos leen direcciones continuas
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Sincronizar para asegurar que todos los hilos del bloque han terminado de leer
    __syncthreads();

    // 2. Escritura desde la memoria compartida a la memoria global (acceso coalescente)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Se lee desde la memoria compartida en la posición transpuesta.
            // Esto se aplica a esta forma de bloque y patrón de acceso; no garantiza que otros patrones estén libres de conflictos.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Los 3 puntos clave de este código son:
**Lecturas de entrada**: Dentro de cada fila del tile, las lanes contiguas de `threadIdx.x` leen valores float contiguos. En los tiles de borde puede haber lanes inactivas; el número de transacciones también depende de la alineación y la disposición.
**Escrituras de salida**: Al intercambiar las coordenadas del bloque, las posiciones de salida quedan contiguas a lo largo de `threadIdx.x`. En los bordes puede haber lanes inactivas y el número real de transacciones depende, entre otros factores, de la alineación.
**Padding de memoria compartida**: El paso de fila `TILE_DIM+1` evita conflictos de banco en este patrón de transposición de float de 32 bits. Esto se limita a esta forma de tile y asignación de bancos; no garantiza accesos sin conflictos para cualquier patrón.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Jerarquía de cachés y memorias especiales
- **Política de caché L1/L2**: Los operadores de caché de PTX son indicaciones cuyo efecto depende de la instrucción. `.cg` omite L1 y almacena en caché en el nivel global (L2 e inferiores), mientras que `.cs` indica tratamiento de streaming o expulsión preferente. No implican que los datos usados una sola vez omitan L2. Véanse los [operadores de caché de PTX ISA de NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Memoria de textura/superficie y memoria constante**: Las lecturas de textura y superficie usan la caché de textura, optimizada para la localidad espacial 2D. Un acierto de caché reduce la demanda de ancho de banda de DRAM, pero no necesariamente la latencia de lectura. La memoria constante puede atender eficientemente a un warp cuando sus hilos leen la misma dirección; las solicitudes a direcciones distintas se dividen y pueden reducir el rendimiento. Consulte la [guía de programación CUDA de NVIDIA](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Capítulo 6: El futuro de la GPU en la era del aprendizaje profundo

La frontera actual de la ciencia computacional no es solo el aumento de rendimiento de una única GPU, sino la escalabilidad de todo el sistema en su conjunto.

### 6.1 Interconexión ultrarrápida con NVLink y NVSwitch
Los pesos, las activaciones y la caché KV de un LLM grande pueden superar la memoria de una sola GPU, según el modelo, la precisión, el tamaño del lote y la longitud del contexto. El paralelismo de modelos, como el tensorial o el de canalización, es una forma de distribuir el trabajo entre varias GPU. El volumen de comunicación y el ancho de banda necesario dependen de la estrategia y la carga; no todas las configuraciones requieren terabytes por segundo entre GPU.
Los sistemas NVIDIA usan NVLink y NVSwitch para comunicar GPU. Los sistemas HGX de ocho GPU permiten comunicación sin bloqueo; el NVLink Switch System de la generación H100 se describió para clústeres de hasta 256 GPU H100. Es una red de interconexión, no una sola GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine y el ecosistema FP8
Transformer Engine ofrece recetas de escalado para la cuantización y el cálculo FP8, y admite cargas FP8 que utilizan los Tensor Cores de Hopper. Las recetas incluyen métodos basados en los valores actuales del tensor y escalado diferido a partir del historial de valores absolutos máximos (amax). Los formatos admitidos y el efecto sobre la precisión y la velocidad dependen de la receta, el modelo y el hardware; por tanto, la precisión no está garantizada y los resultados deben evaluarse con la carga real.

### 6.3 Leyes de escala de los clústeres de GPU y perspectivas futuras
Las leyes de escalado propuestas por OpenAI describen relaciones empíricas entre la pérdida de los modelos de lenguaje, el tamaño del modelo, los datos y el cómputo de entrenamiento. No garantizan que aumentar por sí solo los parámetros o el cómputo mejore las capacidades sin límite. Los clústeres conectan muchas GPU independientes y las coordinan mediante software distribuido; el clúster no se convierte literalmente en una sola GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Las interconexiones ópticas y la óptica integrada en el encapsulado siguen en desarrollo; su adopción y calendario dependen del producto y del diseño del sistema. HBM es DRAM conectada a la GPU, mientras que las cachés dentro del chip ocupan otro nivel de la jerarquía de memoria. El diseño concreto varía según la generación del producto y la carga de trabajo. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [óptica integrada de NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## 【Análisis Adicional】 Análisis matemático de la programación y la ocupación en la GPU

La tecnología fundamental que respalda la ciencia computacional avanzada moderna, la inteligencia artificial, el aprendizaje profundo (Deep Learning) y los gráficos por computadora de alta definición es el procesador de cálculo gráfico (Graphics Processing Unit). En este artículo, analizaremos profundamente la arquitectura de los procesadores de cálculo gráfico y los aspectos físicos y de hardware de CUDA (Compute Unified Device Architecture), la plataforma de computación paralela que opera sobre ella. En lugar de una simple sintaxis de programación, desglosaremos a fondo "por qué el hardware está diseñado de esta manera" y "cómo logra un rendimiento de cálculo extremo" desde la perspectiva de los multiprocesadores de transmisión (SM), el modelo de ejecución SIMT, la programación de warps, los Tensor Cores y la jerarquía de memoria.

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

La cantidad de warps residentes está limitada por recursos como los registros y la memoria compartida, además de los límites de la arquitectura. Una mayor ocupación no garantiza más rendimiento; que ayude a ocultar la latencia depende de la carga. Evalúala con mediciones y la [CUDA Best Practices Guide de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy).
## Suplemento al Capítulo 1: El punto de divergencia en la filosofía de diseño entre procesadores de propósito general y procesadores de cálculo gráfico

### 1.1 Búsqueda de baja latencia vs Búsqueda de alto rendimiento (throughput)
Las CPU y las GPU suelen diseñarse con distintos equilibrios entre latencia y throughput. Las CPU tienden a ofrecer un buen rendimiento por hilo en tareas de propósito general, mientras que las GPU buscan un throughput alto cuando muchas operaciones pueden ejecutarse en paralelo. Son tendencias generales: el diseño concreto depende de la arquitectura, el producto y la carga de trabajo.

Una CPU puede usar predicción de saltos, ejecución fuera de orden y cachés para reducir el efecto de las dependencias y las esperas de memoria. El tamaño y la implementación de estos recursos varían entre productos, y por sí solos no garantizan un mayor rendimiento monohilo para todas las tareas.

Históricamente, las cargas gráficas, como aplicar operaciones de sombreado a muchos elementos, contribuyeron al desarrollo de las GPU. Las GPU modernas también incorporan cachés y lógica de control. Según sus objetivos de diseño, equilibran esos recursos con los destinados a la ejecución paralela; no se componen únicamente de unidades aritméticas simples.
### 1.2 Distribución del área del chip entre caché, circuitos de control y ALU
La manera en que se distribuye el área limitada (presupuesto de transistores) del chip de silicio (die) determina las diferencias en la arquitectura de ambos.

- **Distribución del área del chip de la CPU**: La proporción dedicada a caché y control varía según la CPU. No hay base para afirmar en general que estas estructuras ocupen más de la mitad de cualquier chip de CPU.
- **Distribución del área del chip de la GPU**: Las GPU dedican una parte importante del chip a unidades de ejecución paralela dentro de los SM, pero también incluyen caché y lógica de control. Las proporciones varían según el producto y la generación; no puede afirmarse en general que la mayor parte del chip sean núcleos CUDA. NVIDIA describe la GPU como una estructura con SM, caché L2 y DRAM de gran ancho de banda ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

Las GPU no ocultan la latencia de memoria prescindiendo de las cachés. Usan una jerarquía de memoria que las incluye y pueden emitir instrucciones de otros warps listos mientras uno espera. Cuánta latencia se oculta depende de los warps residentes que estén listos y de las dependencias entre instrucciones; la ocupación por sí sola no determina el rendimiento. Véase la [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Suplemento al Capítulo 2: La esencia del modelo de ejecución SIMT

### 2.1 Diferencias entre SIMD y SIMT
Como clasificación del procesamiento paralelo existe la taxonomía de Flynn, y el modelo de ejecución de la GPU a menudo se compara con SIMD (Single Instruction, Multiple Data). Las instrucciones de extensión vectorial de la CPU (como AVX) son puramente SIMD, procesando múltiples datos con una sola instrucción (por ejemplo, ocho números de coma flotante de 32 bits almacenados en un registro de 256 bits). En SIMD, es extremadamente difícil ejecutar diferentes bifurcaciones (if-else) para cada elemento de los datos. [guía de vectorización de Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Por otro lado, el modelo de ejecución de CUDA propuesto por NVIDIA se denomina **SIMT (Single Instruction, Multiple Threads)**. En SIMT, varios "hilos" independientes forman grupos (llamados "warps", de los que hablaremos más adelante) y comparten y ejecutan la misma instrucción. Sin embargo, a diferencia de SIMD, cada hilo en SIMT tiene su **estado de registro independiente y un contador de dirección de instrucción (en el modelo de programación)**. Esto permite a los programadores escribir código como si cada hilo funcionara de manera independiente. Esto describe el modelo de programación; los detalles de la ejecución física pueden variar según la arquitectura de la GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 El "Warp" como unidad de 32 hilos
La GPU organiza la ejecución en warps de 32 hilos. El planificador selecciona un warp listo y emite una instrucción común para sus lanes activas. Cada lane procesa sus propios datos, mientras que el ancho físico de ejecución y el grado de simultaneidad dependen de la arquitectura.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 La penalización física de la divergencia de warp (Warp Divergence)

En el modelo SIMT de CUDA, se emite una instrucción común a las lanes activas de un warp. Si las lanes de un warp siguen ramas distintas, se ejecutan las instrucciones de cada ruta necesaria con activas las lanes que la toman e inactivas las demás. El compilador también puede transformar una rama condicional en instrucciones predicadas, por lo que la secuencia de instrucciones generada depende del código y de la arquitectura.

La divergencia puede reducir la utilización de las lanes o aumentar las instrucciones ejecutadas. Su efecto depende de la longitud de las rutas, los hilos participantes y las instrucciones generadas; 32 rutas posibles no implican que todo el kernel sea necesariamente 32 veces más lento. Mida el efecto mediante profiling antes de optimizar. Consulte la [guía de buenas prácticas de NVIDIA CUDA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Suplemento al Capítulo 3: Anatomía del hardware del Multiprocesador de Transmisión (SM)

El procesador de cálculo gráfico está compuesto por un conjunto de numerosos **Multiprocesadores de Transmisión (SM: Streaming Multiprocessor)**. El SM es el verdadero motor de cálculo del procesador de cálculo gráfico. En arquitecturas modernas (ej: Hopper H100), hay más de 100 SM integrados en un solo chip de procesador de cálculo gráfico. El documento de arquitectura H100 de NVIDIA indica 132 SM para H100 SXM5 y 114 SM para H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Estructura del pipeline dentro del SM
El número y la organización de las subparticiones del SM varían según la arquitectura de la GPU. Los planificadores de warps y las unidades de despacho emiten instrucciones de warp hacia las unidades de ejecución.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Programador de warps (Warp Scheduler)**: Selecciona un warp cuya siguiente instrucción está lista y la emite. El contexto de ejecución del warp permanece en el SM durante toda su vida, por lo que el cambio de warp no requiere guardar el contexto en memoria. Elegir otro warp apto puede ayudar a ocultar la espera, pero depende de los warps aptos y de las dependencias entre instrucciones, así que no está garantizado ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Unidad de Despacho (Dispatch Unit)**: Emite instrucciones a los warps programados.
- **Núcleo CUDA (CUDA Core - INT32 / FP32 / FP64 ALU)**: La unidad que realiza las operaciones matemáticas de enteros y de punto flotante reales.
- **Unidad de Carga/Almacenamiento (LD/ST Unit)**: Se encarga de leer y escribir en la memoria.
- **Unidad de Funciones Especiales (SFU)**: Hardware dedicado a calcular rápidamente funciones trascendentales como seno, coseno, exponencial y recíprocos.

La estructura de la canalización y la latencia de las instrucciones dependen de la arquitectura de la GPU y del tipo de instrucción. NVIDIA publica el rendimiento aritmético por Compute Capability. Emitir instrucciones de otros warps listos puede ayudar a ocultar la latencia, pero no garantiza que la canalización esté siempre llena. Véase la [guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 El archivo de registros masivo y la presión de registros
Cada SM tiene un archivo de registros que almacena valores locales de los hilos. Su capacidad varía según la arquitectura de GPU y es un recurso finito compartido por los hilos residentes en el SM. El compilador determina el uso de registros por hilo, lo que influye en cuántos bloques y warps pueden residir simultáneamente.

El contexto de ejecución de un warp, incluidos los contadores de programa y los registros, permanece en el SM durante la vida del warp; por eso, cambiar de warp no requiere guardar y restaurar ese estado en memoria. Un mayor uso de registros por hilo puede reducir el número de warps residentes a la vez. Si la demanda supera la asignación disponible, el compilador puede trasladar valores a la memoria local; ese tráfico adicional puede afectar al rendimiento.
Aquí, «local» describe el ámbito por hilo, no una ubicación física dentro del SM: la memoria local reside en la memoria del dispositivo. El coste de acceso depende del patrón de acceso y de la caché. Consulta la [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Memoria Compartida (Shared Memory) y conflictos de banco
La memoria compartida es un almacenamiento en chip administrado por el programador para intercambiar y reutilizar datos dentro de un bloque de hilos (y, en configuraciones compatibles, dentro de un clúster). En las GPU compatibles, L1 y la memoria compartida utilizan un recurso unificado de caché de datos; la capacidad asignable y su reparto dependen de la arquitectura y de la configuración del kernel.

La estructura física de la memoria compartida se divide en múltiples módulos independientes (generalmente 32) llamados **bancos de memoria (Memory Banks)**. Las direcciones consecutivas de 32 bits se intercalan (asignan) en diferentes bancos.

Cuando los accesos de un warp se asignan a bancos distintos, pueden atenderse sin serialización por conflictos de banco. Esto no significa que la instrucción completa termine en un ciclo; el comportamiento depende del ancho de acceso, la forma de la solicitud y la generación de GPU.
Cuando varios hilos acceden a direcciones distintas del mismo banco, los accesos se serializan y se produce un conflicto de banco. El efecto depende de la solicitud y del patrón de acceso; el grado del conflicto no debe interpretarse como un multiplicador fijo del tiempo total de acceso. El padding puede reducir conflictos en algunos patrones, como la transposición de matrices, pero conviene comprobar su utilidad con el patrón real y mediante perfilado.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Suplemento al Capítulo 4: El pipeline de operaciones de multiplicación y suma de los Tensor Cores

NVIDIA introdujo los Tensor Cores con la arquitectura Volta para acelerar las multiplicaciones de matrices compatibles. Las generaciones posteriores de GPU ampliaron los tipos de datos y las operaciones admitidos. Los Tensor Cores se usan en muchas cargas de trabajo de IA y aprendizaje profundo, pero no todas los utilizan. Consulte la [guía de ajuste de NVIDIA Turing](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

ndo, pero no todas los utilizan. Consulte la [guía de ajuste de NVIDIA Turing](https://docs.nvidia.com/cuda/turing-tuning-guide/).
### 4.1 Implementación en hardware de la multiplicación y suma de matrices (MMA)
La multiplicación de matrices (GEMM) es un componente habitual de las cargas de trabajo de redes neuronales, incluidas las operaciones con matrices de pesos y activaciones. Una operación de multiplicación y acumulación de matrices puede escribirse como $D = A \times B + C$, donde A y B tienen dimensiones compatibles, C es la matriz acumuladora y D es el resultado.

Los Tensor Cores son hardware especializado para acelerar operaciones de multiplicación y acumulación de matrices (MMA) con tipos de datos y fragmentos compatibles. Las formas y los tipos admitidos dependen de la arquitectura y la API. Las dimensiones de los tiles no significan que una operación 4×4 o 16×16 termine en un ciclo. Véase la [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Los Tensor Cores ejecutan operaciones MMA mediante hardware paralelo especializado, pero el número de multiplicadores y la organización de los sumadores varían por producto y generación. Los acumuladores MMA se representan como fragmentos en registros, por lo que no es correcto afirmar que nunca se escriben resultados intermedios en registros. Véase la [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 El secreto de la precisión mixta (Mixed-Precision)
Los formatos de entrada, las operaciones MMA y los acumuladores disponibles en Tensor Core dependen de la generación de GPU y de la instrucción/API; no son iguales en todas las GPU.
FP16 y BF16 son formatos habituales en entrenamiento. BF16 tiene el mismo exponente de 8 bits que FP32 y una mantisa más corta, por lo que ofrece más rango dinámico que FP16, pero no garantiza evitar la desaparición del gradiente.
FP8, INT8 e INT4 están disponibles en determinadas generaciones e instrucciones. La menor precisión puede reducir el volumen de datos y aumentar el rendimiento teórico, pero la exactitud y velocidad real dependen de la cuantización/escalado, el modelo y el kernel. Por ejemplo, los Tensor Cores de Hopper admiten entradas FP8 con acumulación FP16 o FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Suplemento al Capítulo 5: Jerarquía de memoria en CUDA y técnicas de optimización

El alto rendimiento de cálculo también requiere suministrar datos de forma eficiente. El ancho de banda o la latencia de memoria pueden limitar algunas cargas, pero el objetivo de optimización depende de cada caso. El perfilado permite detectar el cuello de botella ([guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 Acceso coalescente en la memoria global
La memoria global es DRAM conectado a la GPU, como HBM o GDDR. La capacidad, el ancho de banda y la latencia varían según el producto y las condiciones de acceso; acceder a ella puede tener más coste que usar memoria en el chip.

Cuando varios hilos acceden a direcciones cercanas, la coalescencia es una optimización importante que puede reducir las transacciones de memoria. Su aplicabilidad y beneficio dependen del patrón de acceso y del perfilado.
La combinación de accesos a memoria global depende de la generación de GPU y del patrón. La guía actual de NVIDIA muestra que, en Compute Capability 6.0 o superior, un warp que lee 32 valores contiguos de 32 bits desde un array alineado usa cuatro transacciones de 32 bytes. La desalineación o los hilos inactivos pueden cambiar el número; no siempre se usa una sola transacción. Véase la [guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Si los accesos de un warp no pueden agruparse, pueden requerirse más transacciones y disminuir el ancho de banda útil. El impacto depende de la alineación, el patrón de acceso y la generación de GPU; no existe una reducción fija.

### 5.2 Ejemplo de código en CUDA C++: Optimización de la transposición de matrices y memoria compartida

Este es un ejemplo de kernel de transposición con memoria compartida. Supone `TILE_DIM=32`, `BLOCK_ROWS=8`, dimensiones de bloque `(32,8)` y dimensiones de grid `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; se omite el código de lanzamiento en el host. Muestra cómo organizar los accesos dentro de un tile, pero no garantiza una mejora. Mídalo con las matrices y la GPU de destino.

```cpp
// Kernel de transposición de matrices optimizado utilizando memoria compartida
// Configurado con TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // En este patrón de transposición de float de 32 bits, se amplía la fila un elemento para evitar conflictos de banco al leer columnas
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Índices globales en la matriz de entrada (para lectura)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Índices globales en la matriz de salida (para escritura)
    // Intercambiar coordenadas del bloque para calcular índices de salida en el tile transpuesto.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Lectura desde la memoria global a la memoria compartida (acceso coalescente)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Los hilos leen direcciones continuas
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Sincronizar para asegurar que todos los hilos del bloque han terminado de leer
    __syncthreads();

    // 2. Escritura desde la memoria compartida a la memoria global (acceso coalescente)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Se lee desde la memoria compartida en la posición transpuesta.
            // Esto se aplica a esta forma de bloque y patrón de acceso; no garantiza que otros patrones estén libres de conflictos.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

Los 3 puntos clave de este código son:
**Lecturas de entrada**: Dentro de cada fila del tile, las lanes contiguas de `threadIdx.x` leen valores float contiguos. En los tiles de borde puede haber lanes inactivas; el número de transacciones también depende de la alineación y la disposición.
**Escrituras de salida**: Al intercambiar las coordenadas del bloque, las posiciones de salida quedan contiguas a lo largo de `threadIdx.x`. En los bordes puede haber lanes inactivas y el número real de transacciones depende, entre otros factores, de la alineación.
**Padding de memoria compartida**: El paso de fila `TILE_DIM+1` evita conflictos de banco en este patrón de transposición de float de 32 bits. Esto se limita a esta forma de tile y asignación de bancos; no garantiza accesos sin conflictos para cualquier patrón.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Jerarquía de cachés y memorias especiales
- **Política de caché L1/L2**: Los operadores de caché de PTX son indicaciones cuyo efecto depende de la instrucción. `.cg` omite L1 y almacena en caché en el nivel global (L2 e inferiores), mientras que `.cs` indica tratamiento de streaming o expulsión preferente. No implican que los datos usados una sola vez omitan L2. Véanse los [operadores de caché de PTX ISA de NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Memoria de textura/superficie y memoria constante**: Las lecturas de textura y superficie usan la caché de textura, optimizada para la localidad espacial 2D. Un acierto de caché reduce la demanda de ancho de banda de DRAM, pero no necesariamente la latencia de lectura. La memoria constante puede atender eficientemente a un warp cuando sus hilos leen la misma dirección; las solicitudes a direcciones distintas se dividen y pueden reducir el rendimiento. Consulte la [guía de programación CUDA de NVIDIA](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Suplemento al Capítulo 6: El futuro de los procesadores de cálculo gráfico en la era del aprendizaje profundo

La frontera actual de la ciencia computacional no es solo el aumento de rendimiento de un único procesador de cálculo gráfico, sino la escalabilidad de todo el sistema en su conjunto.

### 6.1 Interconexión ultrarrápida con NVLink y NVSwitch
Los pesos, las activaciones y la caché KV de un LLM grande pueden superar la memoria de una sola GPU, según el modelo, la precisión, el tamaño del lote y la longitud del contexto. El paralelismo de modelos, como el tensorial o el de canalización, es una forma de distribuir el trabajo entre varias GPU. El volumen de comunicación y el ancho de banda necesario dependen de la estrategia y la carga; no todas las configuraciones requieren terabytes por segundo entre GPU.
Los sistemas NVIDIA usan NVLink y NVSwitch para comunicar GPU. Los sistemas HGX de ocho GPU permiten comunicación sin bloqueo; el NVLink Switch System de la generación H100 se describió para clústeres de hasta 256 GPU H100. Es una red de interconexión, no una sola GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine y el ecosistema FP8
Transformer Engine ofrece recetas de escalado para la cuantización y el cálculo FP8, y admite cargas FP8 que utilizan los Tensor Cores de Hopper. Las recetas incluyen métodos basados en los valores actuales del tensor y escalado diferido a partir del historial de valores absolutos máximos (amax). Los formatos admitidos y el efecto sobre la precisión y la velocidad dependen de la receta, el modelo y el hardware; por tanto, la precisión no está garantizada y los resultados deben evaluarse con la carga real.

### 6.3 Leyes de escala de los clústeres de procesadores de cálculo gráfico y perspectivas futuras
Las leyes de escalado propuestas por OpenAI describen relaciones empíricas entre la pérdida de los modelos de lenguaje, el tamaño del modelo, los datos y el cómputo de entrenamiento. No garantizan que aumentar por sí solo los parámetros o el cómputo mejore las capacidades sin límite. Los clústeres conectan muchas GPU independientes y las coordinan mediante software distribuido; el clúster no se convierte literalmente en una sola GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Las interconexiones ópticas y la óptica integrada en el encapsulado siguen en desarrollo; su adopción y calendario dependen del producto y del diseño del sistema. HBM es DRAM conectada a la GPU, mientras que las cachés dentro del chip ocupan otro nivel de la jerarquía de memoria. El diseño concreto varía según la generación del producto y la carga de trabajo. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [óptica integrada de NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Glosario (Glossary)

- **SM (Streaming Multiprocessor)**: Unidad de ejecución principal dentro de una GPU. Planifica warps y contiene canalizaciones de ejecución y recursos como registros y memoria compartida; no equivale uno a uno a un núcleo de CPU.
- **SIMT (Single Instruction, Multiple Threads)**: Modelo de ejecución específico de la GPU donde todos los hilos dentro de un warp comparten la misma instrucción mientras operan sobre datos independientes.
- **Warp**: Conjunto de 32 hilos. Unidad mínima de programación y emisión de instrucciones por hardware.
- **Warp Divergence (Divergencia de Warp)**: Fenómeno en el que las condiciones de bifurcación difieren entre los hilos dentro de un warp, causando que las rutas de ejecución se serialicen y el rendimiento disminuya.
- **Tensor Core**: Unidad de ejecución que acelera operaciones de multiplicación y acumulación de matrices (MMA) compatibles. Los formatos, las formas de matriz y el rendimiento admitidos varían según la generación de GPU y la API.
- **Acceso coalescente (Coalesced Access)**: El hardware agrupa solicitudes próximas de memoria global de los hilos de un warp para reducir el número de transacciones. El tamaño y la cantidad dependen de la generación de GPU, el patrón de acceso y la alineación; no siempre se usa una sola transacción ([guía CUDA Best Practices de NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (Memoria compartida)**: Memoria en el chip administrada por el programador para intercambiar y reutilizar datos dentro de un bloque de hilos (o un clúster en configuraciones compatibles). Su reparto de recursos con L1 varía según la arquitectura.
- **Bank Conflict (Conflicto de banco)**: Penalización en la memoria compartida donde múltiples hilos acceden simultáneamente a diferentes direcciones del mismo banco, lo que causa la serialización de los accesos.
- **Occupancy (Ocupación)**: Proporción entre los warps residentes en un SM durante un kernel y el máximo que admite el hardware. Una ocupación mayor puede ayudar a ocultar latencia, pero no determina por sí sola el rendimiento.
- **Register Spilling (Derrame de registros)**: El compilador coloca valores locales de los hilos en memoria local cuando la demanda de registros o las restricciones de recursos lo requieren. El tráfico adicional puede afectar al rendimiento.

## Referencias y lista de lectura recomendada

1. **NVIDIA CUDA C++ Programming Guide**: Referencia oficial sobre la ejecución, la memoria y las funciones de programación de CUDA ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Recurso oficial de NVIDIA sobre los SM, Tensor Cores, FP8 y Transformer Engine de Hopper. Los detalles son específicos de la generación y el producto ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Informe de investigación sobre la microarquitectura Volta mediante microbenchmarks y análisis de instrucciones. Sus resultados corresponden a la configuración Volta probada y no deben generalizarse a generaciones posteriores ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

El conocimiento de arquitectura explicado en este artículo puede volverse obsoleto en parte con la evolución del hardware, pero el principio físico fundamental de "maximizar el ancho de banda, extraer paralelismo y ocultar la latencia" seguirá perdurando como una verdad universal en la ciencia computacional.

---
title: "El Algoritmo de Grover: Hasta qué punto aceleran las búsquedas los ordenadores cuánticos"
description: "Una explicación detallada del algoritmo de búsqueda cuántica, sus fundamentos matemáticos, implementación con Qiskit e impacto en la criptografía."
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. Introducción: búsqueda no estructurada y computación cuántica

La búsqueda aparece en muchas tareas computacionales, desde localizar un registro en una base de datos hasta probar claves criptográficas candidatas. Algunos problemas, como hallar una ruta óptima, tienen estructura aprovechable y no deben tratarse automáticamente como búsquedas no estructuradas.

Aquí consideramos $N$ candidatos y suponemos que la única prueba disponible indica si uno es solución. Si hay una solución, la búsqueda clásica con oráculo necesita hasta $N$ consultas en el peor caso, o unas $N/2$ en promedio si la posición de la solución es uniforme. En el modelo estándar de complejidad de consultas, el algoritmo cuántico de Grover reduce el número a $O(\sqrt{N})$, una mejora cuadrática para este problema. Véanse el artículo original de Grover y la prueba posterior de optimalidad. ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Los límites $O(N)$ y $O(\sqrt{N})$ cuentan consultas al oráculo. No incluyen el coste de implementar el oráculo, preparar los datos, acceder a la memoria ni el tiempo y la energía totales. Por tanto, el resultado no es un límite físico para toda búsqueda ni una ventaja general de tiempo de ejecución para los ordenadores cuánticos.

En una búsqueda de claves como AES-128 hay $2^{128}$ claves posibles y una búsqueda ideal de Grover requiere aproximadamente $(\pi/4)2^{64}$ consultas al oráculo. Esa cifra por sí sola no determina si un ataque criptográfico real es viable; los costes prácticos se tratan en la sección 6.

## 2. Fundamentos de la Mecánica Cuántica: Superposición y Amplitud de Probabilidad

Para entender el algoritmo de Grover, primero debemos comprender cómo se representa la información cuántica de forma básica. Mientras que la unidad mínima de información de un ordenador clásico es el "Bit", que toma el estado de "0" o "1", la unidad mínima de información de un ordenador cuántico se llama "Qubit" (Qubit).

La mayor característica de un qubit es su propiedad de "Superposición" (Superposition), que le permite tomar simultáneamente los estados "0" y "1". Matemáticamente, el estado de un qubit $|\psi\rangle$ se expresa como una combinación lineal de los estados base $|0\rangle$ y $|1\rangle$:

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

Aquí, $\alpha$ y $\beta$ son números complejos y se denominan "Amplitudes de Probabilidad" (Probability Amplitude). Cuando se observa el qubit, la probabilidad de obtener el estado $|0\rangle$ es $|\alpha|^2$, y la probabilidad de obtener el estado $|1\rangle$ es $|\beta|^2$. Dado que la suma de las probabilidades debe ser 1, se debe cumplir la siguiente condición de normalización:

$$ |\alpha|^2 + |\beta|^2 = 1 $$

Si alineamos n qubits, la dimensión del espacio de estados se convierte en $2^n$. Por ejemplo, el estado de 3 qubits se puede expresar como una superposición de $2^3 = 8$ estados base.

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

El algoritmo de Grover tiene un mecanismo que inicializa todos estos $2^n$ estados posibles (todos los candidatos objetivo de búsqueda) con amplitudes de probabilidad iguales, y utiliza la interferencia cuántica (Quantum Interference) para amplificar solo la amplitud de probabilidad del estado correcto, obteniendo así la respuesta correcta con alta probabilidad al medir. A este proceso se le llama "Amplificación de Amplitud" (Amplitude Amplification).

## 3. Formulación del Problema: ¿Qué es un Oráculo (Oracle)?

En el algoritmo de Grover, el problema de búsqueda se formula matemáticamente de la siguiente manera.

Supongamos que el índice del objetivo de búsqueda es $x \in \{0, 1\}^n$. El número total de elementos es $N = 2^n$. Consideremos una función $f(x)$, la cual devuelve $1$ solo cuando la entrada $x$ es el índice correcto (el objetivo), y devuelve $0$ en caso contrario.

- En caso de ser el objetivo: $f(x) = 1$
- En cualquier otro caso: $f(x) = 0$

Nuestro propósito es evaluar la función $f(x)$ para encontrar el $x$ tal que $f(x) = 1$ (llamémoslo $w$). En los algoritmos clásicos, no tenemos más remedio que evaluar (consultar) $f(x)$ para varios $x$ y repetir la prueba hasta que el resultado sea $1$.

En computación cuántica, el operador de caja negra que evalúa esta función $f(x)$ se llama "Oráculo Cuántico" (Quantum Oracle). El oráculo $U_f$ realiza la siguiente transformación unitaria sobre el estado cuántico:

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

Aquí, $|y\rangle$ es un qubit auxiliar (ancilla bit), y $\oplus$ representa la adición módulo 2 (XOR).

En el algoritmo de Grover, se utiliza una técnica donde el qubit auxiliar $|y\rangle$ se inicializa en el estado $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ antes de aplicarlo al oráculo (retroceso de fase: Phase Kickback). Con esto, la acción del oráculo se simplifica de la siguiente manera:

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

Es decir, el oráculo $U_f$ invierte la fase (signo) solo del estado correcto $|w\rangle$, y deja intacta la fase del resto de los estados.

- Caso correcto: $U_f |w\rangle = -|w\rangle$
- Caso incorrecto: $U_f |x\rangle = |x\rangle \quad (x \neq w)$

Expresado como matriz, $U_f$ es una matriz diagonal donde solo el componente diagonal correspondiente al índice correcto es $-1$, y todos los demás son $1$.

## 4. El Mecanismo de la Iteración de Grover (Grover Iteration)

El algoritmo de Grover se compone de los siguientes 4 pasos principales.

1. **Inicialización (Initialization)**
2. **Inversión de Fase por el Oráculo (Oracle Phase Flip)**
3. **Inversión sobre la Media (Inversion About the Mean / Diffusion Operator)**
4. **Medición (Measurement)**

La combinación de los pasos 2 y 3 se denomina "Iteración de Grover" (Grover Iteration), y repitiendo esto el número óptimo de veces, se maximiza la amplitud de probabilidad del estado correcto.

```mermaid
flowchart TD
    A["Estado inicial |0...0>"] --> B["Transformada de Hadamard (H)"]
    B --> C["Estado de superposición uniforme |s>"]
    
    subgraph GroverIteration ["Iteración de Grover (O(√N) veces)"]
        C --> D["Oráculo U_f (Inversión de fase)"]
        D --> E["Operador de difusión U_s (Inversión sobre la media)"]
    end
    
    E --> F["Medición (Obtener la respuesta correcta |w> con alta probabilidad)"]
```

### 4.1 Inicialización

Primero, inicializamos todos los n qubits en el estado $|0\rangle$. A continuación, aplicamos una puerta de Hadamard (Hadamard Gate, $H$) a cada qubit, creando un estado de superposición uniforme $|s\rangle$ donde todos los estados tienen amplitudes de probabilidad iguales.

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

En este estado, la probabilidad de observar todos los estados es igual, $1/N$. Todas las amplitudes de probabilidad son $\frac{1}{\sqrt{N}}$.

### 4.2 Inversión de Fase por el Oráculo

Aplicamos el oráculo $U_f$ al estado de superposición uniforme $|s\rangle$. Como se mencionó antes, solo se invierte el signo (fase) de la amplitud de probabilidad del estado correcto $|w\rangle$.

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

Mediante esta operación, solo la amplitud correcta se vuelve negativa, pero la probabilidad (el cuadrado del valor absoluto de la amplitud) no cambia. Por tanto, en este punto la probabilidad de encontrar la respuesta correcta al medir sigue siendo $1/N$. Por eso es necesario el siguiente paso.

### 4.3 Operador de Difusión (Inversión sobre la Media)

A continuación, aplicamos el operador de difusión (Diffusion Operator) $U_s$. Este operador invierte la amplitud de probabilidad de cada estado tomando como referencia el "valor medio" de las amplitudes de todos los estados.

Matemáticamente, $U_s$ se define de la siguiente manera:

$$ U_s = 2|s\rangle\langle s| - I $$

Aquí, $I$ es la matriz identidad. Intentemos entender intuitivamente qué sucede al aplicar este operador:

1. Tras aplicar el oráculo, la amplitud correcta es negativa y las amplitudes incorrectas siguen siendo positivas.
2. Como resultado, el "valor medio" de todas las amplitudes se vuelve ligeramente menor que el original $\frac{1}{\sqrt{N}}$.
3. Dado que las amplitudes incorrectas (positivas) son mayores que este nuevo valor medio, al invertirse respecto a la media se vuelven **más pequeñas** que su valor original.
4. Por otro lado, la amplitud correcta (negativa) está muy por debajo de la media (positiva), así que al invertirse respecto a la media se vuelve mucho más grande y **se dispara fuertemente en dirección positiva**.

En consecuencia, la amplitud de probabilidad de los estados incorrectos disminuye, y la amplitud de probabilidad del estado correcto se amplifica. Definimos este par del oráculo y el operador de difusión ($U_s U_f$) como una Iteración de Grover (Grover Operator, $G$).

$$ G = U_s U_f $$

### 4.4 Interpretación Geométrica y Deducción del Número de Iteraciones

La iteración de Grover se puede expresar geométrica y hermosamente como una rotación en un plano bidimensional.

Podemos considerar el espacio de estados como un plano bidimensional generado por dos vectores ortogonales: el estado correcto $|w\rangle$ y el estado $|s'\rangle$, que es la superposición uniforme de todos los estados incorrectos.

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

El estado inicial $|s\rangle$ se puede representar como un vector en este plano inclinado hacia $|w\rangle$ desde $|s'\rangle$ un ángulo $\theta$.

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

Aquí, $\sin\theta = \frac{1}{\sqrt{N}}$. Si $N$ es suficientemente grande, podemos aproximar $\theta \approx \frac{1}{\sqrt{N}}$.

Se ha demostrado matemáticamente que aplicar una iteración de Grover $G$ una vez es equivalente a rotar el vector de estado en este plano bidimensional un ángulo $2\theta$ en dirección a $|w\rangle$.

Por lo tanto, el estado $|\psi_k\rangle$ tras realizar $k$ iteraciones será el siguiente:

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

Nuestro objetivo es acercar el vector de estado lo más posible al estado correcto $|w\rangle$, es decir, hacer que $\sin((2k+1)\theta) \approx 1$. Esto significa que el ángulo será $\pi/2$ (90 grados).

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

Sustituyendo $\theta \approx \frac{1}{\sqrt{N}}$ y resolviendo para $k$, obtenemos:

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

Esta es la base matemática por la cual la complejidad del algoritmo de Grover es $O(\sqrt{N})$. Curiosamente, si aumentamos demasiado el número de iteraciones, el vector sobrepasará $|w\rangle$, y la probabilidad de obtener la respuesta correcta en cambio disminuirá. Por lo tanto, debemos detener las iteraciones exactamente en el número óptimo.

## 5. Implementación en Python usando Qiskit

Además de la teoría, escribamos un circuito cuántico y verifiquemos el comportamiento del algoritmo en la práctica. Utilizaremos "Qiskit", el marco de computación cuántica de código abierto proporcionado por IBM.

Aquí, para simplificar, consideraremos el caso de $N=4$ (qubits $n=2$). Establecemos la respuesta correcta como $w = |11\rangle$ (índice 3). El número necesario de iteraciones es $\frac{\pi}{4}\sqrt{4} \approx 1.57$, por lo que una iteración debería darnos una probabilidad suficientemente alta.

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Número de qubits
n = 2

# Inicialización del circuito (2 qubits + 2 bits clásicos para medición)
qc = QuantumCircuit(n, n)

# 1. Inicialización: Aplicar puerta Hadamard
qc.h([0, 1])
qc.barrier()

# 2. Oráculo: Invertir la fase de |11> (Se puede lograr con una puerta CZ)
# Multiplicar por -1 solo en el caso de |11>
qc.cz(0, 1)
qc.barrier()

# 3. Operador de difusión
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. Medición
qc.measure([0, 1], [0, 1])

# Dibujar el circuito (se puede ver en la terminal o en Jupyter)
print(qc.draw())

# Ejecución en el simulador
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\nResultados de medición:", counts)
# Se obtiene la respuesta correcta con 100% de probabilidad, como {'11': 1000}
```

En este simple ejemplo, construimos el oráculo y el operador de difusión mediante una combinación de puertas básicas (H, X, CZ). En el caso de $N=4$, teóricamente se obtiene la respuesta correcta $|11\rangle$ con un 100% de probabilidad en una sola iteración. Se puede sentir directamente desde el código el poder del "paralelismo" y la "interferencia" que poseen los circuitos cuánticos.

A medida que aumenta la escala, el diseño del oráculo y la implementación de las puertas multicontrol (como Multi-Controlled Toffoli) para el operador de difusión se vuelven más complejos, pero la estructura básica es la misma sin importar cuántos qubits se añadan.

## 6. El algoritmo de Grover y la criptografía

### Efectos sobre la criptografía simétrica

AES-128 tiene $2^{128}$ claves posibles. En una búsqueda no estructurada ideal de una única clave correcta, Grover requiere unas $(\pi/4)2^{64}$ consultas a un oráculo cuántico. Esto no equivale a probar AES $2^{64}$ veces en un ordenador clásico: el oráculo debe implementar AES mediante un circuito cuántico reversible y verificar las claves candidatas.

El coste real incluye el número y la profundidad de las puertas cuánticas, la corrección de errores, el tiempo de ejecución y la paralelización. Las iteraciones de Grover son secuenciales, y paralelizarlas no conserva gratis la misma aceleración cuadrática. NIST explica que el coste del hardware cuántico y esa serialidad pueden dejar a Grover con poca o ninguna ventaja práctica contra AES. La orientación actual de NIST permite seguir usando AES-128, AES-192 y AES-256, suponiendo que no aparezca una nueva debilidad criptográfica. Por ello, no es correcto afirmar que los ordenadores cuánticos hayan vuelto AES-128 inseguro en la práctica o que NIST exija universalmente migrar a AES-256. ([Preguntas frecuentes de NIST sobre criptografía poscuántica](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

Para AES-256, el número ideal de consultas de Grover es aproximadamente $(\pi/4)2^{128}$. Un espacio de claves mayor aporta margen adicional, pero la complejidad de consultas por sí sola no demuestra que un ataque sea práctico.

### Funciones hash y criptografía de clave pública

Grover reduce cuadráticamente las consultas necesarias para una búsqueda genérica de preimagen. La búsqueda de colisiones hash es un problema distinto y no debe recibir la complejidad de Grover para preimágenes. Los criterios poscuánticos de NIST evalúan por separado la búsqueda de claves AES y las colisiones de SHA-3. Esto no justifica afirmar que Grover haya provocado una migración general a SHA-384 o SHA-512. ([Criterios de evaluación de NIST](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

La criptografía de clave pública afronta otra amenaza: un ordenador cuántico tolerante a fallos y suficientemente grande podría amenazar RSA y la criptografía de curva elíptica mediante el algoritmo de Shor. Es distinto de la búsqueda de claves simétricas de Grover.

## 7. Aplicaciones y líneas de investigación

### Búsqueda en problemas NP-completos

En un problema SAT con $n$ variables, una búsqueda exhaustiva puede examinar hasta $2^n$ asignaciones. En el modelo ideal de oráculo, Grover reduce las consultas a $O(2^{n/2})$ cuando hay una solución. Es una mejora cuadrática, pero sigue siendo exponencial en $n$; no hace que los problemas NP-completos sean fáciles en general. También se estudian métodos híbridos que combinan heurísticas clásicas y búsqueda cuántica.

### Aprendizaje automático cuántico y caminatas cuánticas

La amplificación y la estimación de amplitud se estudian como componentes de algunos algoritmos cuánticos de aprendizaje automático y optimización. Cualquier ventaja depende de la construcción del oráculo, la carga de datos, la corrección de errores y el modelo de costes; no demuestra una aceleración general del aprendizaje.

Las caminatas cuánticas son otro marco para buscar en espacios estructurados, como los grafos. Algunas construcciones se relacionan con la amplificación de amplitud de Grover, pero no es preciso describir todas las caminatas cuánticas como una generalización simple de su algoritmo. El rendimiento depende del grafo y del modelo de costes. ([Algoritmos de búsqueda](/es/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. Conclusión: complejidad de consultas y coste de ejecución ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

El resultado de Grover es una reducción cuadrática del número de consultas para búsquedas no estructuradas en un modelo ideal de oráculo. Con $N$ candidatos y una solución, la búsqueda clásica requiere $O(N)$ consultas y la cuántica, $O(\sqrt{N})$. Esto por sí solo no demuestra que el tiempo real, el consumo energético o el coste total sean menores que con computación clásica.

Una comparación práctica debe incluir la implementación y comprobación del oráculo, la preparación de datos, la corrección de errores cuánticos y la ejecución secuencial. La posibilidad de obtener una ventaja depende de la estructura del problema, el acceso a los datos y el rendimiento del hardware cuántico y de los métodos clásicos. La búsqueda de Grover es un resultado fundamental, pero su complejidad de consultas no equivale a una ventaja general en tiempo de ejecución.

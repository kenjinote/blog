---
title: '【PQC】La amenaza de los ordenadores cuánticos y el panorama completo de la criptografía postcuántica de próxima generación'
date: "2026-09-24T19:44:38+09:00"
slug: "post-quantum-cryptography"
tags: ["Criptografía", "PQC", "Seguridad", "Tecnología de próxima generación"]
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'La criptografía de clave pública enfrenta el riesgo de ser descifrada en el futuro debido a la aplicación práctica de los ordenadores cuánticos. Este artículo detalla el funcionamiento y la importancia de la ''Criptografía Postcuántica (PQC)'', una tecnología de seguridad de próxima generación que se está desarrollando para contrarrestar esta amenaza (el problema Y2Q).'
---

## Introducción: La "amenaza" de las computadoras cuánticas a la criptografía

En HTTPS y en algunos sistemas de pagos y mensajería en línea, la criptografía de clave pública ayuda a autenticar a la otra parte o a establecer una clave compartida. Después se derivan claves de sesión y, por lo general, los datos se protegen con criptografía simétrica, más eficiente. Los sistemas de clave pública como RSA y la [criptografía de curva elíptica (ECC)](/es/p/elliptic-curve-cryptography-math-cpp/) siguen siendo componentes importantes del mundo digital.

Estos sistemas criptográficos basan su seguridad en problemas matemáticos difíciles, como la "factorización de enteros gigantes" y el "problema del logaritmo discreto", cuya resolución tomaría un tiempo astronómico para las computadoras clásicas actuales (incluyendo las supercomputadoras). Sin embargo, cuando se materialice el rápido progreso reciente y las **"computadoras cuánticas"** se vuelvan prácticas, esta premisa se verá alterada desde sus cimientos.

En 1994, Peter Shor mostró que [su algoritmo](/es/p/quantum-computing-shors-algorithm/) puede resolver eficientemente la factorización de enteros y los logaritmos discretos con un ordenador cuántico suficientemente grande y tolerante a fallos. Esto amenaza los sistemas de cifrado de clave pública y de firma como RSA y ECC, cuya seguridad depende de la dificultad de esos problemas. No significa que todo el cifrado de Internet vaya a romperse del mismo modo: la criptografía simétrica y las funciones hash se ven afectadas de otra manera, y se estudian medidas como ampliar las claves.

Aún más grave es la existencia de una técnica de ataque llamada "Cosechar ahora, descifrar después" (Harvest Now, Decrypt Later), en la cual los datos se roban y almacenan hoy para descifrarlos en el futuro cuando la tecnología lo permita. Los datos que requieren mantenerse confidenciales durante décadas, como la información clasificada del estado, la propiedad intelectual corporativa y la información biométrica personal, ya podrían ser objeto de robo con la premisa de ser descifrados en el futuro.

Para hacer frente a esta crisis sin precedentes, criptógrafos e institutos de investigación de todo el mundo están aunando esfuerzos para desarrollar una tecnología criptográfica de próxima generación que pueda mantener la seguridad incluso contra ataques de computadoras cuánticas: la **Criptografía Post-Cuántica (PQC: Post-Quantum Cryptography)**. En este artículo, explicaremos en detalle desde los fundamentos de la PQC hasta cómo funcionan sus principales algoritmos, así como las últimas tendencias de estandarización global impulsadas por el Instituto Nacional de Estándares y Tecnología de los Estados Unidos (NIST).

---

## ¿Qué es la Criptografía Post-Cuántica (PQC)?

La Criptografía Post-Cuántica (PQC) es un término general para los algoritmos criptográficos diseñados para funcionar en las computadoras clásicas existentes y, al mismo tiempo, ser resistentes a ataques de las computadoras cuánticas a gran escala que surgirán en el futuro (como el algoritmo de Shor).

La distribución cuántica de claves (QKD) utiliza estados cuánticos para ayudar a dos partes a establecer una clave compartida. Bajo los supuestos del protocolo, la interferencia con las señales cuánticas puede revelar algunos intentos de escucha. Sin embargo, la QKD no hace que la escucha sea físicamente imposible en todos los casos reales: los defectos de los dispositivos y los ataques por canales laterales pueden eludir la detección, y el canal clásico debe autenticarse. También requiere equipos especializados y, a menudo, fibra dedicada, con límites de coste y distancia. Véase la [introducción de NIST](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).

La PQC, en cambio, reúne algoritmos criptográficos diseñados para ejecutarse en ordenadores clásicos. Pueden implementarse en software, en hardware o en ambos; la ruta de migración depende del producto y del entorno. Para incorporar PQC a la infraestructura, los servidores, los teléfonos y los navegadores existentes, además de actualizar software, hay que comprobar la compatibilidad de protocolos, bibliotecas y módulos criptográficos. La migración de funciones de clave pública basadas en RSA o ECC se realiza según cada caso de uso.

---

## Los 4 enfoques matemáticos principales que sustentan la PQC

Los esquemas de PQC se diseñan a partir de familias de problemas para las que actualmente no se conocen algoritmos eficientes, ni clásicos ni cuánticos. Esto no demuestra que sean seguros frente a la computación cuántica, y la NP-dificultad de un problema general no garantiza por sí sola la seguridad de un esquema concreto. La evaluación depende de la formulación específica, los parámetros y el análisis criptográfico. A continuación se presentan cuatro familias principales.



### Enfoques principales de la Criptografía Post-Cuántica (PQC)

```mermaid
graph LR
    PQC["Criptografía Post-Cuántica PQC"] --> L["Criptografía basada en retículos Lattice-based"]
    PQC --> H["Criptografía basada en hash Hash-based"]
    PQC --> M["Criptografía multivariante Multivariate"]
    PQC --> C["Criptografía basada en códigos Code-based"]
    
    L --> L1("FIPS 203: ML-KEM")
    L --> L2("FIPS 204: ML-DSA")
    
    H --> H1("FIPS 205: SLH-DSA")
    
    style PQC fill:#f9f,stroke:#333,stroke-width:2px
```

### 1. Criptografía basada en retículos (Lattice-based Cryptography)

Una retícula se define mediante vectores de base; encontrar cualquier punto no es el problema difícil. Son relevantes hallar el vector más corto o más cercano y sus variantes de aproximación. No se conocen algoritmos clásicos ni cuánticos eficientes para las instancias de alta dimensión pertinentes. LWE añade pequeños errores a relaciones lineales sobre un cuerpo finito, lo que dificulta recuperar el secreto o distinguir muestras con ruido.

**Resumen del funcionamiento:** 
Imagine innumerables puntos dispuestos como una cuadrícula (retículo) en un espacio de altísima dimensión (cientos a miles de dimensiones). Encontrar un punto de retículo específico es fácil en 2 o 3 dimensiones, pero a cientos de dimensiones, no se ha descubierto un algoritmo eficiente para encontrarlo, ni para computadoras clásicas ni cuánticas. El problema LWE, en particular, aprovecha la propiedad de que "si se agrega intencionalmente un pequeño 'ruido (error)' a un sistema de ecuaciones lineales, se vuelve drásticamente más difícil adivinar las variables originales".

**Ventajas:** 
- Aplicable tanto a la encapsulación de claves (KEM) como a firmas digitales.
- Velocidad de procesamiento extremadamente rápida (a veces más rápida que [RSA](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/) y [ECC](/es/p/elliptic-curve-cryptography-math-cpp/)).
- Buen equilibrio entre el tamaño de la clave y el tamaño del texto cifrado.

Muchos de los algoritmos actualmente estandarizados por el NIST (como ML-KEM y ML-DSA) utilizan esta criptografía basada en retículos.

### 2. Criptografía basada en hash (Hash-based Cryptography)

La criptografía basada en hash es un algoritmo PQC especializado en firmas digitales. La base de su seguridad depende únicamente de la resistencia a colisiones y la unidireccionalidad de "funciones hash criptográficas" seguras como SHA-2 y SHA-3.

**Resumen del funcionamiento:** 
Comienza con un esquema de firma de un solo uso llamado "Firma de Lamport". Al agrupar estas firmas utilizando una estructura de datos en forma de árbol llamada "Árbol de Merkle", se permiten múltiples firmas con un solo par de claves.

**Ventajas:** 
- La base de seguridad es extremadamente robusta; hay una fuerte prueba de que "es seguro mientras la función hash sea segura".
- Al depender poco de una estructura matemática, el riesgo de que se descubra un método de descifrado imprevisto es bajo.

**Desventajas:** 
- Solo se puede usar para firmas digitales, no para el establecimiento de claves (KEM).
- El tamaño de la firma tiende a ser grande.
- Existen variantes "con estado" (stateful) y "sin estado" (stateless). Las variantes con estado (como XMSS) requieren una gestión estricta del número de usos de la clave, lo que dificulta su implementación.

NIST ha estandarizado "SLH-DSA (anteriormente SPHINCS+)" como una firma basada en hash sin estado.

### 3. Criptografía multivariante (Multivariate Cryptography)

El problema MQ general —resolver sistemas de ecuaciones cuadráticas multivariantes— es NP-difícil bajo ciertas formulaciones. Sin embargo, se trata de un resultado de complejidad en el peor caso y no demuestra por sí solo la seguridad de un criptosistema concreto. La seguridad práctica depende de cómo se generan las instancias y las claves públicas, de los parámetros y de los ataques conocidos. Propuestas anteriores como Rainbow fueron quebradas mediante ataques clásicos.

**Resumen del funcionamiento:** 
El remitente crea un texto cifrado (firma) sustituyendo el texto sin formato (o el valor hash) en una compleja ecuación con múltiples variables proporcionada como clave pública. El destinatario legítimo posee "información oculta (una puerta trasera) que transforma la estructura de la ecuación en una forma fácil de resolver" como su clave privada, y la utiliza para descifrar (o verificar la firma).

**Ventajas:** 
- El tamaño de la firma es muy pequeño.
- La velocidad de verificación de la firma es extremadamente rápida. Adecuado para dispositivos IoT con recursos limitados.

**Desventajas:** 
- El tamaño de la clave pública es muy grande (puede ser de decenas a cientos de kilobytes).
- En el pasado, algoritmos prominentes (como Rainbow) han sido quebrados por ataques clásicos, lo que dificulta establecer la confianza en su seguridad en comparación con otros métodos.

### 4. Criptografía basada en códigos (Code-based Cryptography)

La criptografía basada en códigos aplica a la criptografía la teoría de los "códigos de corrección de errores" utilizados para corregir errores en las rutas de comunicación. El "criptosistema McEliece", propuesto en 1978, es el más famoso y uno de los más antiguos de la PQC.

**Resumen del funcionamiento:** 
La decodificación general de síndromes es NP-difícil según las formulaciones habituales, pero ese es un resultado para el peor caso. La seguridad criptográfica también depende de la resistencia frente a ataques contra las distribuciones concretas utilizadas, como códigos generados aleatoriamente. Las variantes de McEliece se evalúan según sus códigos, parámetros y ataques clásicos y cuánticos conocidos.

**Ventajas:** 
- Las variantes de McEliece se estudian desde su propuesta en 1978, pero ello no constituye una garantía de seguridad. Actualmente no se conoce un ataque práctico que rompa variantes con parámetros adecuados; el análisis continúa y nuevos resultados podrían cambiar la evaluación.
- Procesamiento de cifrado y descifrado rápido.

**Desventajas:** 
- El tamaño de la clave pública es gigantesco (puede ser de varios megabytes). Por lo tanto, es difícil de utilizar en entornos con ancho de banda de comunicación o memoria limitados (como en el handshake de TLS).

---

## Últimas tendencias en la estandarización de PQC por parte del NIST

El Instituto Nacional de Estándares y Tecnología de los Estados Unidos (NIST) comenzó en 2016 a solicitar algoritmos criptográficos post-cuánticos de próxima generación en todo el mundo, llevando a cabo evaluaciones rigurosas y múltiples rondas durante varios años.

En 2024, el NIST anunció finalmente los siguientes tres algoritmos como Estándares Federales de Procesamiento de Información (FIPS) oficiales. Esto proporciona una base sólida para que las organizaciones de todo el mundo comiencen a implementarlos en entornos de producción.

### Estándares FIPS Promulgados (2024)

1. **FIPS 203: ML-KEM (anteriormente CRYSTALS-Kyber)** 
   - **Uso:** Mecanismo de encapsulación de claves (KEM) / Establecimiento de un secreto compartido
   - **Tecnología base:** Criptografía de retículos (Module-LWE)
   - **Características:** FIPS 203 estandariza un KEM para establecer un secreto compartido. El protocolo de comunicación deriva claves simétricas de ese secreto para cifrar los datos. Es una opción normalizada para incorporar PQC a protocolos como TLS y la mensajería segura.

2. **FIPS 204: ML-DSA (anteriormente CRYSTALS-Dilithium)** 
   - **Uso:** Firma digital
   - **Tecnología base:** Criptografía de retículos (Module-LWE)
   - **Características:** El estándar principal para firmas digitales. Permite un procesamiento eficiente y se convertirá en el nuevo estándar para todos los propósitos de firmas electrónicas, como la firma de software y la autenticación de documentos.

3. **FIPS 205: SLH-DSA (anteriormente SPHINCS+)** 
   - **Uso:** Firma digital
   - **Tecnología base:** Criptografía basada en hash (sin estado)
   - **Características:** Juega un papel crucial al actuar como respaldo en caso de que se descubran vulnerabilidades en la criptografía de retículos en el futuro. Aunque el tamaño de la firma es mayor, es adecuado para aplicaciones que requieren confiabilidad a largo plazo.

### En busca de una mayor diversidad

En marzo de 2025, NIST seleccionó HQC como KEM adicional para complementar ML-KEM, basado en retículas; el estándar FIPS de HQC sigue en desarrollo. FALCON también se está desarrollando como FIPS 206. En octubre de 2026, NIST publicó IR 8547, una hoja de ruta que prevé retirar gradualmente de sus estándares los algoritmos vulnerables a la computación cuántica antes de 2035, con una migración más temprana para los sistemas de alto riesgo. Véanse el [estado de PQC de NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) y el [resumen de IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).
---

## Escenarios y desafíos en la transición a PQC: La importancia de la "Agilidad Criptográfica"

Con el lanzamiento de las normas oficiales por parte del NIST, agencias gubernamentales, instituciones financieras y empresas tecnológicas de todo el mundo intensificarán su transición (migración) del [RSA](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/)/[ECC](/es/p/elliptic-curve-cryptography-math-cpp/) existente a PQC. Las pautas de la NSA (Agencia de Seguridad Nacional de EE. UU.) y otros también recomiendan completar esta transición de manera temprana.

### Adopción de un enfoque híbrido

Como los algoritmos PQC son nuevos, no han superado la "prueba del tiempo" en comparación con la criptografía clásica. Considerando el riesgo de posibles errores de implementación o el descubrimiento de nuevos métodos de ataque, se recomienda un **"enfoque híbrido"** durante el período de transición. Esto implica combinar criptografía existente probada (por ejemplo, ECDHE) con la nueva PQC (por ejemplo, ML-KEM) para el intercambio de claves. Actualmente, los principales navegadores y servicios en la nube están avanzando rápidamente en implementaciones de prueba de este método.

### Lograr la Agilidad Criptográfica (Crypto-Agility)

Lo que las empresas y los desarrolladores de sistemas deben tener más presente en el futuro es asegurar la **"Agilidad Criptográfica" (Crypto-Agility)**. Es indispensable diseñar una arquitectura flexible que permita reemplazar y actualizar rápidamente los algoritmos criptográficos sin detener el sistema, en caso de que se descubran fallos en los algoritmos en el futuro o surjan nuevos estándares.

El primer y crucial paso para la transición a PQC es la creación de un Inventario Criptográfico (CBOM: Cryptography Bill of Materials), que permita saber exactamente "dónde", "qué criptografía" y "con qué propósito" se está utilizando dentro de los sistemas de la empresa.

---

## Conclusión: Preparándose para el "Día Q" (Q-Day)

Si bien la evolución de las computadoras cuánticas traerá enormes beneficios a la humanidad, también representa la mayor amenaza para la seguridad criptográfica, que es la columna vertebral de nuestra sociedad digital actual. La Criptografía Post-Cuántica (PQC) ya no es un "tema de investigación en un futuro lejano". Con el hito de la publicación de los estándares FIPS por parte del NIST, la PQC ha entrado en una fase de "implementación y transición" a gran escala.

Para prepararse frente a «robar ahora y descifrar después», las organizaciones que gestionan datos que deben seguir siendo confidenciales durante años deberían empezar por inventariar el uso de criptografía, identificar dependencias y planificar la migración. Las prioridades y los plazos deben tener en cuenta la vida útil de la confidencialidad, el riesgo del sistema y las limitaciones de migración; no son iguales para todos. IR 8547 de NIST describe una transición hasta 2035 y una actuación más temprana para sistemas de alto riesgo.


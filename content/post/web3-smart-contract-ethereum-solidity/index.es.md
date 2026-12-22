---
title: "La Estructura de los Contratos Inteligentes y la EVM (Ethereum Virtual Machine)"
description: "Cómo funciona el ordenador descentralizado donde 'el código es la ley'."
date: 2026-09-27T23:49:43+09:00
slug: "web3-smart-contract-ethereum-solidity"
categories: ["software-development", "blockchain"]
tags: ["tech", "blockchain", "ethereum", "smart-contract", "web3"]
image: "eyecatch.jpg"
---

# La Estructura de los Contratos Inteligentes y la EVM (Ethereum Virtual Machine): Cómo funciona el ordenador descentralizado donde 'el código es la ley'

Al desentrañar la historia de la tecnología blockchain, mientras Bitcoin estableció el concepto de "moneda digital descentralizada", Ethereum abrió el camino como un "ordenador descentralizado". En el núcleo de esta revolución se encuentran los "contratos inteligentes" (smart contracts) y la base para ejecutarlos, la "EVM (Ethereum Virtual Machine: Máquina Virtual de Ethereum)".

En este artículo, profundizaremos desde una perspectiva técnica en cómo funcionan los contratos inteligentes, qué arquitectura tiene la EVM y por qué fue diseñada de esa manera.

## 1. ¿Por qué era necesario Ethereum?: Los límites del Script de Bitcoin

El concepto de contratos inteligentes en sí fue propuesto en la década de 1990 por el criptógrafo Nick Szabo, pero fue la tecnología blockchain la que lo puso en práctica. Bitcoin también cuenta con un lenguaje de scripting (Bitcoin Script) para verificar la validez de las transacciones. Sin embargo, el script de Bitcoin está diseñado intencionadamente para ser "Turing incompleto" (Turing Incomplete).


La incompletitud de Turing significa que Bitcoin Script no admite bucles generales ni saltos del tipo `goto`, lo que hace más predecible su ejecución. Sí cuenta con opcodes condicionales como `OP_IF`. Esto ayuda a mantener acotada la ejecución cuando los nodos validan transacciones y reduce el riesgo de denegación de servicio por bucles infinitos. Estas limitaciones también dificultan crear contratos financieros complejos y aplicaciones descentralizadas, lo que impulsó plataformas más programables como Ethereum ([Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/transactions.html)).

## 2. ¿Qué es la EVM (Ethereum Virtual Machine)?

La EVM es el corazón de la red Ethereum y se describe como un "ordenador global descentralizado". Miles de nodos dispersos por todo el mundo comparten exactamente el mismo estado (state) y ejecutan el mismo código.

La EVM es una "máquina virtual" que no depende de un hardware o sistema operativo específico. Es similar a la JVM (Java Virtual Machine) en Java, pero se diferencia en que la EVM opera sincronizada en nodos de todo el mundo. Los desarrolladores escriben contratos inteligentes en lenguajes de alto nivel como Solidity o Vyper, y el "bytecode" generado al compilar estos se ejecuta sobre la EVM.

### El modelo de ejecución de la máquina de pila (Stack Machine)

La mayor característica de la arquitectura de la EVM es que es una "máquina de pila" (Stack Machine). A diferencia de las máquinas de registros (arquitecturas de CPU comunes como x86 o ARM), la EVM realiza operaciones utilizando una estructura de datos llamada "pila" (stack, operando bajo LIFO: el último en entrar es el primero en salir).

Por ejemplo, al realizar el cálculo "2 + 3", el código ensamblador (opcode) de la EVM sería el siguiente:

1. `PUSH1 0x02` (Apila un 2 en el stack)
2. `PUSH1 0x03` (Apila un 3 en el stack)
3. `ADD` (Extrae dos valores del stack, los suma y apila el resultado de 5 en el stack)

La ventaja de una máquina de pila es que los opcodes son simples, lo que facilita mantener la implementación de la máquina virtual ligera y segura. Dado que se requiere que los nodos de Ethereum funcionen incluso en hardware de bajas especificaciones, esta ligereza es sumamente importante. La profundidad de la pila está limitada a un máximo de 1024, y el tamaño de los datos que maneja se basa fundamentalmente en palabras (words) de 256 bits (32 bytes). Este diseño está optimizado para realizar eficientemente cálculos de hashes criptográficos (Keccak-256) y firmas (secp256k1).

## 3. Gas: limitar la ejecución de transacciones con un presupuesto finito

Gas limita el cálculo de cada transacción mediante un presupuesto finito. La ejecución, incluso con un bucle infinito, se detiene al agotarse ese presupuesto; esto no resuelve el problema teórico de la parada.

El Gas es el "combustible" que se consume al ejecutar cálculos o guardar datos en la EVM. Cuando un usuario ejecuta un contrato inteligente (emite una transacción), debe pagar ETH (Ether) como tarifa por la ejecución de esa transacción.

- El coste de Gas de un opcode depende de la operación y del cambio de estado. `ADD` cuesta 3 Gas; el coste de `SSTORE` varía según los valores de la ranura y las reglas del protocolo, y no siempre es 20.000 Gas ([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)).
- En las transacciones EIP-1559, el remitente define `Gas Limit`, `maxFeePerGas` y `maxPriorityFeePerGas`. Las transacciones antiguas usan `gasPrice` ([EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)).
- La EVM consume Gas al ejecutar instrucciones y las tarifas se calculan según el Gas realmente usado. El límite no utilizado no se cobra.
- Si se agota el Gas, la ejecución se detiene y se revierten los cambios de estado de la transacción, pero se pagan las tarifas del Gas consumido. En EIP-1559, la tarifa base se quema y la prioridad se paga al validador. El Gas Limit acota cada transacción, pero no resuelve el problema teórico de la parada.

Así, una transacción con un bucle infinito termina al agotar su presupuesto finito de Gas. El Gas limita los recursos de cada transacción; no resuelve el problema de la parada.

## 4. El Modelo del Estado Mundial: Gestión del Estado con Patricia Trie

Mientras que Bitcoin adopta el modelo UTXO (Unspent Transaction Output: Salidas de Transacciones No Gastadas), Ethereum utiliza un "modelo de estado basado en cuentas" (Account-based State Model).

En el mundo de Ethereum existen dos tipos de cuentas:
1. **EOA (Externally Owned Account)**: Cuentas generales controladas por humanos a través de claves privadas.
2. **Contract Account**: Cuentas donde se almacenan el código y los datos de los contratos inteligentes. No tienen clave privada y se controlan únicamente por el código.

El estado de toda la red Ethereum (los saldos de todas las cuentas y los datos de los contratos inteligentes) se gestiona como el "Estado Mundial" (World State). Para gestionar de manera eficiente y segura esta gigantesca estructura de datos, haciéndola inmutable, Ethereum adopta una estructura de datos llamada "Modified Merkle Patricia Trie".

```mermaid
graph TD
    A["World State (Estado Global)"] -- "Root Hash" --> B["State Root (Registrado en el encabezado del bloque)"]
    A -- "Información de la cuenta" --> C["Account A (EOA)"]
    A -- "Información de la cuenta" --> D["Account B (Contract)"]
    D -- "Estado del contrato" --> E["Storage Trie"]
    E -- "Variable 1" --> F["Value X"]
    E -- "Variable 2" --> G["Value Y"]
```

La ventaja de esta estructura es la facilidad para crear "pruebas criptográficas" para un estado específico. Si se altera incluso una mínima fracción del estado (por ejemplo, una variable de un contrato), el Root Hash cambiará en cadena, permitiendo que la red entera detecte instantáneamente cualquier inconsistencia o manipulación. Esto permite a los nodos sincronizar y verificar enormes cantidades de datos de forma eficiente.

## 5. El Ciclo de Vida del Código Solidity: Del Despliegue a la Ejecución

Por último, veamos el ciclo de vida de cómo el código escrito en Solidity por un desarrollador funciona como "ley" en Ethereum.

### 1. Compilación
El código fuente de Solidity escrito por el desarrollador es convertido por el compilador (`solc`) en "bytecode" comprensible para la EVM, y en una "ABI (Application Binary Interface)" que define la interfaz del contrato.

### 2. Despliegue (Creation Transaction)
El bytecode se envía en una transacción de creación sin destinatario (`to`). El código desplegado suele ser inmutable, aunque un proxy puede dirigir las llamadas a una implementación actualizable. Desde Dencun, `SELFDESTRUCT` transfiere ETH, pero normalmente no elimina el código ni el almacenamiento, salvo si el contrato se creó en esa misma transacción ([EIP-6780](https://eips.ethereum.org/EIPS/eip-6780)).

### 3. Ejecución (Message Call)
Un usuario (EOA) u otro contrato inteligente envía una transacción que incluye los datos de la llamada a la función (el selector de función y los argumentos), lo que hace que el contrato se ejecute. La EVM lee el bytecode del contrato desde el Estado Mundial, opera la máquina de pila usando los datos especificados como entrada, y actualiza el estado.

### El Verdadero Significado de "El Código es la Ley" (Code is Law)

El contrato se ejecuta según las reglas de la EVM, pero los proxies o permisos de administración pueden permitir actualizaciones o pausas. Por ello, no se puede garantizar que la censura, las interrupciones o la intervención de terceros sean imposibles. En DeFi y DAO hay que revisar esos permisos y riesgos operativos.

Sin embargo, esto también significa enfrentarse a la dura realidad de que "los errores también se vuelven ley" (los bugs también son la ley). Si hay una vulnerabilidad en el código, los fondos pueden drenarse (el incidente de The DAO es un ejemplo típico). Por consiguiente, el desarrollo de contratos inteligentes exige auditorías de seguridad a un nivel completamente diferente al del desarrollo web tradicional y diseños a prueba de fallos (fail-safe).

## Conclusión

La aparición de Ethereum y la EVM aportó "programabilidad" a la blockchain, que era simplemente una red de pagos, y abrió el camino a un nuevo paradigma llamado Web3.
Al superar las limitaciones del script Turing incompleto de Bitcoin, y combinar los incentivos económicos del Gas con la robusta gestión de estado mediante Patricia Trie, y una máquina de pila (EVM) simple y sólida, Ethereum ha hecho realidad la grandiosa visión de un ordenador descentralizado.

Comprender en profundidad la arquitectura de los contratos inteligentes es el primer paso para conocer las posibilidades y los límites de los sistemas descentralizados en la era Web3, y para construir DApps más seguras e innovadoras.

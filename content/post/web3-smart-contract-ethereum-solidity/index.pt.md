---
title: "A Estrutura dos Smart Contracts e da EVM (Ethereum Virtual Machine)"
description: "Como funciona o computador descentralizado onde 'o código é a lei'."
date: 2026-09-27T23:49:43+09:00
slug: "web3-smart-contract-ethereum-solidity"
categories: ["software-development", "blockchain"]
tags: ["tech", "blockchain", "ethereum", "smart-contract", "web3"]
image: "eyecatch.jpg"
---

# A Estrutura dos Smart Contracts e da EVM (Ethereum Virtual Machine): Como funciona o computador descentralizado onde "o código é a lei"

Ao analisar a história da tecnologia blockchain, enquanto o Bitcoin estabeleceu o conceito de "moeda digital descentralizada", a Ethereum abriu caminho como um "computador descentralizado". No centro dessa revolução estão os "smart contracts" (contratos inteligentes) e a "EVM (Ethereum Virtual Machine)", a infraestrutura responsável por executá-los.

Neste artigo, vamos explorar profundamente, do ponto de vista técnico, como funcionam os smart contracts, qual é a arquitetura da EVM e por que ela foi projetada dessa maneira.

## 1. Por que a Ethereum era necessária: Os limites do Bitcoin Script

O conceito de smart contracts foi proposto na década de 1990 pelo criptógrafo Nick Szabo, mas foi a tecnologia blockchain que o tornou prático. O Bitcoin também possui uma linguagem de script (Bitcoin Script) para verificar a validade das transações. No entanto, os scripts do Bitcoin foram intencionalmente projetados para serem "Turing Incomplete" (Turing incompletos).


A incompletude de Turing significa que o Bitcoin Script não oferece loops gerais nem saltos do tipo `goto`, o que torna a execução mais previsível. Ainda há opcodes condicionais, como `OP_IF`. Isso ajuda a limitar a execução quando os nós validam transações e reduz o risco de negação de serviço causado por loops infinitos. Essas limitações também dificultam contratos financeiros complexos e aplicações descentralizadas, motivando plataformas mais programáveis como Ethereum ([Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/transactions.html)).

## 2. O que é a EVM (Ethereum Virtual Machine)?

A EVM é o coração da rede Ethereum, frequentemente descrita como um "computador global descentralizado". Milhares de nós espalhados pelo mundo compartilham exatamente o mesmo estado (state) e executam o mesmo código.

A EVM é uma "máquina virtual" que não depende de um hardware ou sistema operacional específico. É semelhante à JVM (Java Virtual Machine) no Java, mas a EVM difere por operar de forma síncrona em nós de todo o mundo. Os desenvolvedores escrevem smart contracts em linguagens de alto nível como Solidity e Vyper; o código é compilado e o "bytecode" gerado é executado na EVM.

### Modelo de execução de Máquina de Pilha (Stack Machine)

A principal característica da arquitetura da EVM é ser uma "Stack Machine" (máquina de pilha). Diferente de uma máquina de registradores (como arquiteturas de CPU comuns, x86 ou ARM), a EVM realiza operações usando uma estrutura de dados chamada "pilha" (LIFO: Last-In, First-Out).

Por exemplo, ao calcular "2 + 3", o código assembly (opcode) da EVM seria o seguinte:

1. `PUSH1 0x02` (Empilha o valor 2)
2. `PUSH1 0x03` (Empilha o valor 3)
3. `ADD` (Remove os dois valores da pilha, soma-os e empilha o resultado, 5)

A vantagem de uma máquina de pilha é que os opcodes são simples, o que facilita manter a implementação da máquina virtual leve e segura. Como os nós da Ethereum precisam ser capazes de rodar em hardwares de baixas especificações, essa leveza é fundamental. A profundidade máxima da pilha é limitada a 1024, e o tamanho dos dados manipulados baseia-se num comprimento de palavra de 256 bits (32 bytes). Este é um design para calcular hashes criptográficos (Keccak-256) e assinaturas (secp256k1) de forma eficiente.

## 3. Gas: limitar a execução de transações com um orçamento finito

O Gas limita a computação de cada transação a um orçamento finito. A execução, mesmo com um loop infinito, para quando o orçamento acaba; isso não resolve o problema teórico da parada.

O Gas é o "combustível" consumido ao executar cálculos ou armazenar dados na EVM. Quando um usuário executa um smart contract (emite uma transação), ele deve pagar ETH (Ether) como taxa de execução dessa transação.

- O custo de Gas de um opcode depende da operação e da mudança de estado. `ADD` custa 3 Gas; o custo de `SSTORE` varia conforme os valores do slot e as regras do protocolo, não sendo sempre 20.000 Gas ([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)).
- Em transações EIP-1559, o remetente define `Gas Limit`, `maxFeePerGas` e `maxPriorityFeePerGas`. Transações antigas usam `gasPrice` ([EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)).
- A EVM consome Gas ao executar instruções, e as taxas são calculadas pelo Gas realmente usado. O limite não utilizado não é cobrado.
- Quando o Gas acaba, a execução para e as mudanças de estado da transação são revertidas, mas as taxas do Gas consumido continuam devidas. No EIP-1559, a taxa base é queimada e a taxa de prioridade vai para o validador. O Gas Limit limita cada transação, mas não resolve teoricamente o problema da parada.

Assim, uma transação com loop infinito termina quando seu orçamento finito de Gas se esgota. O Gas limita recursos por transação; não resolve o problema da parada.

## 4. O modelo de estado global: Gerenciamento de estado via Patricia Trie

Enquanto o Bitcoin adota o modelo UTXO (Unspent Transaction Output - Saída de Transação Não Gasta), a Ethereum adota um "modelo de estado baseado em contas" (Account-based state model).

Existem dois tipos de contas no mundo da Ethereum:
1. **EOA (Externally Owned Account)**: Contas comuns controladas por humanos por meio de chaves privadas.
2. **Contract Account**: Contas onde o código e os dados do smart contract estão armazenados. Não possuem chave privada e são controladas apenas pelo código.

O estado completo da rede Ethereum (saldos de todas as contas e dados dos smart contracts) é gerenciado como o "World State" (Estado Global). Para gerenciar de forma eficiente e segura essa enorme estrutura de dados e torná-la à prova de violações, a Ethereum adota uma estrutura chamada "Modified Merkle Patricia Trie".

```mermaid
graph TD
    A["World State (Estado Global)"] -- "Root Hash" --> B["State Root (Gravado no cabeçalho do bloco)"]
    A -- "Informações da Conta" --> C["Account A (EOA)"]
    A -- "Informações da Conta" --> D["Account B (Contract)"]
    D -- "Estado do Contrato" --> E["Storage Trie"]
    E -- "Variável 1" --> F["Value X"]
    E -- "Variável 2" --> G["Value Y"]
```

A vantagem dessa estrutura é que é fácil criar "provas criptográficas" para estados específicos. Se apenas uma pequena parte do estado (por exemplo, uma única variável de um contrato) for alterada, o Root Hash muda em cadeia, permitindo que discrepâncias ou manipulações de estado sejam detectadas imediatamente por toda a rede. Isso permite que os nós sincronizem e verifiquem uma enorme quantidade de dados de forma eficiente.

## 5. O ciclo de vida do código Solidity: Da implantação à execução

Por fim, vamos observar o ciclo de vida de como o código escrito em Solidity pelos desenvolvedores funciona como "lei" na Ethereum.

### 1. Compilação
O código-fonte Solidity escrito pelos desenvolvedores é convertido pelo compilador (`solc`) em "bytecode" compreensível pela EVM e em uma "ABI (Application Binary Interface)" que define a interface do contrato.

### 2. Implantação (Creation Transaction)
O bytecode é enviado numa transação de criação sem destino (`to`). O código implantado costuma ser imutável, mas um proxy pode encaminhar chamadas para uma implementação atualizável. Desde Dencun, `SELFDESTRUCT` transfere ETH, mas normalmente não apaga código ou armazenamento, exceto quando o contrato foi criado na mesma transação ([EIP-6780](https://eips.ethereum.org/EIPS/eip-6780)).

### 3. Execução (Message Call)
Um usuário (EOA) ou outro smart contract envia uma transação contendo os dados da chamada da função (seletor de função e argumentos), fazendo o contrato ser executado. A EVM lê o bytecode do contrato a partir do World State, opera a máquina de pilha usando os dados fornecidos como entrada, e atualiza o estado.

### O verdadeiro significado de "O código é a lei" (Code is Law)

O contrato é executado conforme as regras da EVM, mas proxies ou permissões administrativas podem permitir atualizações ou pausas. Portanto, não se pode garantir que censura, interrupções ou intervenção de terceiros sejam impossíveis. DeFi e DAOs devem avaliar permissões e riscos operacionais.

No entanto, isso também significa a dura realidade de que "os bugs também se tornam lei". Se o código tiver uma vulnerabilidade, os fundos podem ser drenados (o incidente "The DAO" é um exemplo clássico). Portanto, o desenvolvimento de smart contracts requer um nível de auditoria de segurança e de design de segurança (fail-safe) que se encontra em uma dimensão totalmente diferente do desenvolvimento Web tradicional.

## Resumo

A chegada da Ethereum e da EVM trouxe "programabilidade" à blockchain, que era apenas uma rede de pagamentos, e abriu o novo paradigma da Web3.
Enquanto superava as limitações do Bitcoin Script Turing incompleto, ao combinar incentivos econômicos via Gas, gerenciamento de estado robusto via Patricia Trie, e uma máquina de pilha simples e sólida (EVM), materializou a grandiosa visão de um computador descentralizado.

Compreender profundamente a arquitetura dos smart contracts é o primeiro passo para conhecer as possibilidades e os limites dos sistemas descentralizados na era da Web3, permitindo construir DApps mais seguros e inovadores.

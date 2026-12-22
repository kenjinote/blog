---
title: "智能合约与 EVM（以太坊虚拟机）的结构"
description: "'代码即法律'的去中心化计算机机制。"
date: 2026-09-27T23:49:43+09:00
slug: "web3-smart-contract-ethereum-solidity"
categories: ["software-development", "blockchain"]
tags: ["tech", "blockchain", "ethereum", "smart-contract", "web3"]
image: "eyecatch.jpg"
---

# 智能合约与 EVM（以太坊虚拟机）的结构：“代码即法律”的去中心化计算机机制

回顾区块链技术的历史，比特币确立了“去中心化数字货币”的概念，而以太坊（Ethereum）则开辟了作为“去中心化计算机”的道路。这场革命的核心便是“智能合约（Smart Contract）”及其运行的基础——“EVM（以太坊虚拟机，Ethereum Virtual Machine）”。

本文将从技术角度深入探讨智能合约是如何运作的，EVM 拥有怎样的架构，以及它为何如此设计。

## 1. 为什么需要以太坊：比特币脚本的局限性

智能合约的概念本身由密码学家尼克·萨博（Nick Szabo）在 20 世纪 90 年代提出，但真正将其付诸实用的则是区块链技术。比特币也搭载了用于验证交易合法性的脚本语言（Bitcoin Script）。然而，比特币的脚本被有意设计为“图灵不完备（Turing Incomplete）”。


图灵不完备意味着 Bitcoin Script 不支持通用循环或类似 `goto` 的跳转，因此执行过程更容易预测。它仍包含 `OP_IF` 等条件操作码。这有助于节点验证交易时限制执行范围，并降低无限循环造成拒绝服务的风险。这些限制也使复杂金融合约和去中心化应用更难构建，推动了 Ethereum 等更具可编程性的平台出现（[Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/transactions.html)）。

## 2. 什么是 EVM（以太坊虚拟机）？

EVM 是以太坊网络的心脏，常被称为“全球去中心化计算机”。散布在世界各地的成千上万个节点共享着完全相同的状态（State），并执行相同的代码。

EVM 是一种不依赖于特定硬件或操作系统的“虚拟机”。它类似于 Java 中的 JVM（Java Virtual Machine），但不同之处在于 EVM 在全球的节点上同步运行。开发者使用 Solidity 或 Vyper 等高级语言编写智能合约，这些合约被编译后生成的“字节码（Bytecode）”便在 EVM 上运行。

### 栈机器（Stack Machine）的执行模型

EVM 架构最大的特点在于它是一个“栈机器（Stack Machine）”。与寄存器机器（如 x86 或 ARM 等常见的 CPU 架构）不同，EVM 使用称为“栈（Stack）”的数据结构（LIFO：后进先出）来进行运算。

例如，在进行“2 + 3”的计算时，EVM 的汇编代码（操作码，Opcode）如下所示：

1. `PUSH1 0x02` （将 2 压入栈）
2. `PUSH1 0x03` （将 3 压入栈）
3. `ADD` （从栈中取出两个值，相加后将结果 5 压回栈）

栈机器的优势在于操作码非常简单，容易保持虚拟机实现的轻量化与安全性。因为以太坊节点被要求即使在低配置的硬件上也能运行，所以这种轻量性至关重要。栈的深度被限制为最大 1024，处理的数据大小以 256 位（32 字节）的字长为基础。这是为了高效进行密码学哈希（Keccak-256）或签名（secp256k1）计算而做出的设计。

## 3. Gas：用有限预算限制交易执行

Gas 将每笔交易的计算限制在有限预算内。包括无限循环在内的执行会在预算耗尽时停止；这并未解决理论上的停机问题。

Gas 是在 EVM 上执行计算或存储数据时消耗的“燃料”。当用户执行智能合约（发起交易）时，必须为该交易支付 ETH（以太坊）作为执行手续费。

- 操作码的 Gas 成本取决于操作和状态变化。`ADD` 消耗 3 Gas；`SSTORE` 的成本会根据存储槽前后数值和协议规则变化，并非始终为 20,000 Gas（[EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)）。
- 在 EIP-1559 格式的交易中，发送方指定 `Gas Limit`、`maxFeePerGas` 和 `maxPriorityFeePerGas`。旧格式交易使用 `gasPrice`（[EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)）。
- EVM 执行指令时消耗 Gas，手续费按实际使用量计算；未使用的额度不收费。
- Gas 耗尽时，执行会停止，该交易中的状态更改会回滚，但已消耗 Gas 的手续费仍需支付。EIP-1559 的基础费会被销毁，优先费支付给验证者。Gas Limit 限制单笔交易的资源，不会从理论上解决停机问题。

因此，即使交易包含无限循环，也会在有限 Gas 预算耗尽时停止。Gas 限制每笔交易的资源，并不解决停机问题。

## 4. 世界状态模型：通过 Patricia Trie 进行状态管理

与比特币采用 UTXO（Unspent Transaction Output：未花费的交易输出）模型不同，以太坊采用了“基于账户的状态模型（Account-based State Model）”。

在以太坊的世界中存在两种账户：
1. **EOA (Externally Owned Account，外部拥有账户)**: 由人类通过私钥管理的普通账户。
2. **Contract Account (合约账户)**: 存储智能合约代码和数据的账户。没有私钥，仅由代码控制。

整个以太坊网络的状态（所有账户的余额及智能合约的数据）作为“世界状态（World State）”进行管理。为了高效、安全地管理这个庞大的数据结构并使其不可篡改，以太坊采用了“修改过的默克尔-帕特里夏树（Modified Merkle Patricia Trie）”数据结构。

```mermaid
graph TD
    A["World State (世界状态)"] -- "Root Hash" --> B["State Root (记录在区块头中)"]
    A -- "账户信息" --> C["Account A (EOA)"]
    A -- "账户信息" --> D["Account B (Contract)"]
    D -- "合约状态" --> E["Storage Trie"]
    E -- "变量1" --> F["Value X"]
    E -- "变量2" --> G["Value Y"]
```

这种结构的优点在于可以轻松为特定状态创建“密码学证明”。只要状态的极小一部分（例如某个合约中的一个变量）发生改变，Root Hash 就会产生连锁反应发生变化，从而使整个网络能够立即检测到状态的不一致或篡改。这使得节点能够高效地同步和验证海量数据。

## 5. Solidity 代码的生命周期：从部署到执行

最后，让我们看看开发者用 Solidity 编写的代码，是如何在以太坊上作为“法律”发挥作用的，它的生命周期是怎样的。

### 1. 编译
开发者编写的 Solidity 源代码被编译器（`solc`）转换成 EVM 可以理解的“字节码（Bytecode）”，以及定义了合约接口的“ABI（Application Binary Interface，应用程序二进制接口）”。

### 2. 部署（Creation Transaction）
编译后的字节码通过没有目标地址（`to`）的创建交易发送。已部署地址中的代码通常不可更改，但代理可以将调用转发到可升级的实现合约。Dencun 升级后，`SELFDESTRUCT` 会转移 ETH，但通常不会删除代码或存储；若合约在同一笔交易中创建则例外（[EIP-6780](https://eips.ethereum.org/EIPS/eip-6780)）。

### 3. 执行（Message Call）
用户（EOA）或其他智能合约通过发送包含函数调用数据（函数选择器和参数）的交易来执行合约。EVM 从世界状态中读取合约的字节码，以指定的数据作为输入运行栈机器，并更新状态。

### “代码即法律（Code is Law）”的真正含义

合约按照 EVM 规则执行，但代理或管理员权限可能允许升级或暂停。因此不能保证审查、停机或第三方介入绝不可能。DeFi 和 DAO 应检查这些权限及运营风险。

然而，这也同时意味着“Bug 也是法律”的严酷现实。如果代码中存在漏洞，资金就可能被盗走（The DAO 事件就是典型的例子）。因此，在智能合约开发中，需要进行与传统 Web 开发完全不同维度的安全审计与故障保护（Fail-safe）设计。

## 总结

以太坊和 EVM 的出现，为原本只是支付网络的区块链带来了“可编程性”，并开辟了 Web3 这一全新范式。
在突破了图灵不完备的比特币脚本局限性的同时，通过将 Gas 的经济激励、Patricia Trie 的坚固状态管理，以及简单稳健的栈机器（EVM）相结合，实现了去中心化计算机这一宏伟愿景。

深入理解智能合约的架构，是认识 Web3 时代去中心化系统的潜力与极限，并构建更安全、创新的 DApps 的第一步。

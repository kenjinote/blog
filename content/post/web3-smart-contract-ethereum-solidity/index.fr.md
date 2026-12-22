---
title: "Structure des Smart Contracts et de l'EVM (Ethereum Virtual Machine)"
description: "Le fonctionnement de l'ordinateur décentralisé où 'le code fait loi'."
date: 2026-09-27T23:49:43+09:00
slug: "web3-smart-contract-ethereum-solidity"
categories: ["software-development", "blockchain"]
tags: ["tech", "blockchain", "ethereum", "smart-contract", "web3"]
image: "eyecatch.jpg"
---

# Structure des Smart Contracts et de l'EVM (Ethereum Virtual Machine) : Le fonctionnement de l'ordinateur décentralisé où "le code fait loi"

En parcourant l'histoire de la technologie blockchain, on constate que si Bitcoin a établi le concept de "monnaie numérique décentralisée", Ethereum a ouvert la voie en tant qu'"ordinateur décentralisé". Au cœur de cette révolution se trouvent les "smart contracts" et leur plateforme d'exécution, l'"EVM (Ethereum Virtual Machine)".

Dans cet article, nous explorerons en profondeur, d'un point de vue technique, le fonctionnement des smart contracts, l'architecture de l'EVM et les raisons de sa conception spécifique.

## 1. Pourquoi Ethereum était-il nécessaire ? Les limites des scripts Bitcoin

Bien que le concept de smart contract ait été proposé dans les années 1990 par le cryptographe Nick Szabo, c'est la technologie blockchain qui l'a rendu pratique. Bitcoin intègre également un langage de script (Bitcoin Script) pour vérifier la validité des transactions. Cependant, le script de Bitcoin a été intentionnellement conçu pour être "Turing incomplet" (Turing Incomplete).


L’incomplétude de Turing signifie que Bitcoin Script ne prend pas en charge les boucles générales ni les sauts de type `goto`, ce qui rend son exécution plus prévisible. Il comporte toutefois des opcodes conditionnels comme `OP_IF`. Cela aide à borner l’exécution lorsque les nœuds valident des transactions et réduit le risque de déni de service dû aux boucles infinies. Ces limites compliquent aussi la création de contrats financiers complexes et d’applications décentralisées, ce qui a motivé des plateformes plus programmables comme Ethereum ([Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/transactions.html)).

## 2. Qu'est-ce que l'EVM (Ethereum Virtual Machine) ?

L'EVM est le cœur du réseau Ethereum, souvent décrit comme un "ordinateur décentralisé mondial". Des milliers de nœuds dispersés dans le monde entier partagent exactement le même état (state) et exécutent le même code.

L'EVM est une "machine virtuelle" qui ne dépend d'aucun matériel ni système d'exploitation spécifique. Elle est similaire à la JVM (Java Virtual Machine) pour Java, mais l'EVM diffère en ce qu'elle fonctionne de manière synchrone sur les nœuds du monde entier. Les développeurs écrivent des smart contracts dans des langages de haut niveau tels que Solidity ou Vyper, qui sont ensuite compilés en "bytecode" exécuté sur l'EVM.

### Le modèle d'exécution de la Stack Machine

La caractéristique principale de l'architecture de l'EVM est qu'elle est une "Stack Machine" (machine à pile). Contrairement aux machines à registres (architectures CPU courantes comme x86 ou ARM), l'EVM effectue des opérations en utilisant une structure de données appelée "pile" ou "stack" (LIFO : Last In, First Out).

Par exemple, pour calculer "2 + 3", le code assembleur de l'EVM (opcodes) ressemblerait à ceci :

1. `PUSH1 0x02` (Empile 2 sur la pile)
2. `PUSH1 0x03` (Empile 3 sur la pile)
3. `ADD` (Extrait deux valeurs de la pile, les additionne et empile le résultat, 5)

L'avantage d'une Stack Machine est que ses opcodes sont simples, ce qui permet de maintenir l'implémentation de la machine virtuelle légère et sécurisée. La légèreté est cruciale car les nœuds Ethereum doivent pouvoir fonctionner sur du matériel aux spécifications modestes. La profondeur de la pile est limitée à 1024, et la taille des données traitées est basée sur des mots de 256 bits (32 octets). Cette conception est optimisée pour effectuer efficacement des calculs cryptographiques comme les hachages (Keccak-256) ou les signatures (secp256k1).

## 3. Gas : borner l’exécution des transactions par un budget fini

Gas borne le calcul de chaque transaction par un budget fini. L’exécution, même avec une boucle infinie, s’arrête lorsque ce budget est épuisé ; cela ne résout pas le problème théorique de l’arrêt.

Le Gas est le "carburant" consommé lors de l'exécution de calculs ou du stockage de données sur l'EVM. Lorsqu'un utilisateur exécute un smart contract (émet une transaction), il doit payer des ETH (Ether) en tant que frais d'exécution de cette transaction.

- Le coût en Gas d’un opcode dépend de l’opération et du changement d’état. `ADD` coûte 3 Gas ; le coût de `SSTORE` varie selon les valeurs de l’emplacement et les règles du protocole, et n’est pas toujours de 20 000 Gas ([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)).
- Dans les transactions EIP-1559, l’expéditeur définit `Gas Limit`, `maxFeePerGas` et `maxPriorityFeePerGas`. Les anciennes transactions utilisent `gasPrice` ([EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)).
- L’EVM consomme du Gas lors de l’exécution et les frais sont calculés sur la quantité réellement utilisée. Le Gas non utilisé n’est pas facturé.
- En cas de manque de Gas, l’exécution s’arrête et les changements d’état de la transaction sont annulés, mais les frais du Gas consommé restent dus. Avec EIP-1559, les frais de base sont brûlés et les frais prioritaires reviennent au validateur. Le Gas Limit borne chaque transaction, sans résoudre théoriquement le problème de l’arrêt.

Ainsi, une transaction contenant une boucle infinie s’arrête lorsque son budget fini de Gas est épuisé. Le Gas limite les ressources par transaction ; il ne résout pas le problème de l’arrêt.

## 4. Modèle d'État Global : Gestion de l'état par Patricia Trie

Alors que Bitcoin utilise le modèle UTXO (Unspent Transaction Output), Ethereum adopte un "modèle d'état basé sur les comptes".

Il existe deux types de comptes dans le monde d'Ethereum :
1. **EOA (Externally Owned Account)** : Un compte standard géré par un humain à l'aide d'une clé privée.
2. **Contract Account** : Un compte qui stocke le code et les données d'un smart contract. Il n'a pas de clé privée et est contrôlé uniquement par son code.

L'état de l'ensemble du réseau Ethereum (les soldes de tous les comptes et les données des smart contracts) est géré en tant qu'"État Global" (World State). Pour gérer cette structure de données massive de manière efficace, sécurisée et inviolable, Ethereum utilise une structure de données appelée "Modified Merkle Patricia Trie".

```mermaid
graph TD
    A["World State (État global)"] -- "Root Hash" --> B["State Root (Enregistré dans l'en-tête du bloc)"]
    A -- "Informations du compte" --> C["Account A (EOA)"]
    A -- "Informations du compte" --> D["Account B (Contract)"]
    D -- "État du contrat" --> E["Storage Trie"]
    E -- "Variable 1" --> F["Value X"]
    E -- "Variable 2" --> G["Value Y"]
```

L'avantage de cette structure est qu'elle permet de générer facilement des "preuves cryptographiques" pour un état spécifique. Si même une infime partie de l'état change (par exemple, une variable d'un contrat), le Root Hash change en chaîne, ce qui permet à l'ensemble du réseau de détecter immédiatement les incohérences ou les falsifications d'état. Cela permet aux nœuds de synchroniser et de vérifier d'énormes quantités de données de manière très efficace.

## 5. Le cycle de vie du code Solidity : Du déploiement à l'exécution

Enfin, examinons le cycle de vie du code écrit par les développeurs en Solidity et comment il fonctionne en tant que "loi" sur Ethereum.

### 1. Compilation
Le code source Solidity écrit par le développeur est converti par le compilateur (`solc`) en un "bytecode" compréhensible par l'EVM, et en une "ABI" (Application Binary Interface) qui définit l'interface du contrat.

### 2. Déploiement (Creation Transaction)
Le bytecode est envoyé dans une transaction de création sans destination (`to`). Le code déployé est généralement immuable, mais un proxy peut diriger les appels vers une implémentation modifiable. Depuis Dencun, `SELFDESTRUCT` transfère des ETH, mais ne supprime généralement ni le code ni le stockage, sauf si le contrat a été créé dans la même transaction ([EIP-6780](https://eips.ethereum.org/EIPS/eip-6780)).

### 3. Exécution (Message Call)
Lorsqu'un utilisateur (EOA) ou un autre smart contract envoie une transaction contenant les données d'un appel de fonction (sélecteur de fonction et arguments), le contrat est exécuté. L'EVM charge le bytecode du contrat depuis l'État Global, exécute la Stack Machine avec les données spécifiées comme entrées, et met à jour l'état.

### La véritable signification de "Le code fait loi" (Code is Law)

Le contrat s’exécute selon les règles de l’EVM, mais des proxies ou des droits d’administration peuvent autoriser des mises à niveau ou une pause. On ne peut donc pas garantir l’impossibilité de la censure, d’une interruption ou d’une intervention tierce. Dans la DeFi et les DAO, il faut examiner ces droits et les risques opérationnels.

Cependant, cela signifie aussi la dure réalité que "les bugs deviennent également loi". Si le code contient une vulnérabilité, des fonds peuvent être siphonnés (l'incident de The DAO en est l'exemple typique). Par conséquent, le développement de smart contracts nécessite un niveau d'audit de sécurité et une conception de sécurité intégrée (fail-safe) qui sont d'une tout autre dimension par rapport au développement Web traditionnel.

## Conclusion

L'avènement d'Ethereum et de l'EVM a apporté la "programmabilité" à la blockchain, qui n'était auparavant qu'un réseau de paiement, et a ouvert un nouveau paradigme appelé Web3.
Tout en dépassant les limites des scripts Bitcoin Turing incomplets, Ethereum a réalisé la vision grandiose d'un ordinateur décentralisé en combinant les incitations économiques du Gas, la gestion d'état robuste du Patricia Trie, et la simplicité et la robustesse de la Stack Machine (EVM).

Une compréhension approfondie de l'architecture des smart contracts constituera votre première étape pour saisir le potentiel et les limites des systèmes décentralisés à l'ère du Web3, et pour construire des DApps plus sûres et plus innovantes.

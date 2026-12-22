---
title: "Die Struktur von Smart Contracts und der EVM (Ethereum Virtual Machine)"
description: "Wie der dezentrale Computer funktioniert, bei dem 'Code is Law' gilt."
date: 2026-09-27T23:49:43+09:00
slug: "web3-smart-contract-ethereum-solidity"
categories: ["software-development", "blockchain"]
tags: ["tech", "blockchain", "ethereum", "smart-contract", "web3"]
image: "eyecatch.jpg"
---

# Die Struktur von Smart Contracts und der EVM (Ethereum Virtual Machine): Wie der dezentrale Computer funktioniert, bei dem "Code is Law" gilt

Wenn wir die Geschichte der Blockchain-Technologie betrachten, so etablierte Bitcoin das Konzept einer "dezentralen digitalen Währung", während Ethereum den Weg als "dezentraler Computer" ebnete. Im Zentrum dieser Revolution stehen "Smart Contracts" und die "EVM (Ethereum Virtual Machine)", die als Grundlage für ihre Ausführung dient.

In diesem Artikel werden wir aus einer technischen Perspektive tiefgehend analysieren, wie Smart Contracts funktionieren, welche Architektur die EVM besitzt und warum sie so entworfen wurde.

## 1. Warum wurde Ethereum benötigt: Die Grenzen von Bitcoin-Skripten

Das Konzept der Smart Contracts selbst wurde in den 1990er Jahren vom Kryptographen Nick Szabo vorgeschlagen, aber erst die Blockchain-Technologie machte es praxistauglich. Auch Bitcoin verfügt über eine Skriptsprache (Bitcoin Script), um die Gültigkeit von Transaktionen zu überprüfen. Das Bitcoin-Skript ist jedoch absichtlich "Turing-unvollständig" (Turing Incomplete) konzipiert.


Turing-Unvollständigkeit bedeutet, dass Bitcoin Script keine allgemeinen Schleifen oder Sprünge wie `goto` unterstützt und die Ausführung dadurch besser vorhersehbar ist. Bedingte Opcodes wie `OP_IF` gibt es dennoch. Das hilft, die Ausführung bei der Transaktionsprüfung durch Knoten zu begrenzen und das DoS-Risiko durch Endlosschleifen zu verringern. Diese Einschränkungen erschweren komplexe Finanzverträge und dezentrale Anwendungen und waren ein Grund für programmierbarere Plattformen wie Ethereum ([Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/transactions.html)).

## 2. Was ist die EVM (Ethereum Virtual Machine)?

Die EVM ist das Herzstück des Ethereum-Netzwerks und wird oft als "globaler dezentraler Computer" bezeichnet. Tausende von Knoten, die über die ganze Welt verteilt sind, teilen sich exakt denselben Zustand (State) und führen denselben Code aus.

Die EVM ist eine "virtuelle Maschine", die unabhängig von bestimmter Hardware oder Betriebssystemen ist. Sie ähnelt der JVM (Java Virtual Machine) in Java, unterscheidet sich jedoch dahingehend, dass die EVM synchron auf Knoten weltweit ausgeführt wird. Entwickler schreiben Smart Contracts in Hochsprachen wie Solidity oder Vyper, und der daraus kompilierte "Bytecode" wird auf der EVM ausgeführt.

### Das Ausführungsmodell der Stack-Maschine

Das wichtigste Merkmal der EVM-Architektur ist, dass sie eine "Stack-Maschine" (Stack Machine) ist. Im Gegensatz zu Registermaschinen (allgemeine CPU-Architekturen wie x86 oder ARM) führt die EVM Berechnungen mithilfe einer Datenstruktur namens "Stack" (LIFO: Last In, First Out) durch.

Wenn Sie beispielsweise die Berechnung "2 + 3" durchführen möchten, sieht der Assemblercode (Opcode) der EVM folgendermaßen aus:

1. `PUSH1 0x02` (Legt 2 auf den Stack)
2. `PUSH1 0x03` (Legt 3 auf den Stack)
3. `ADD` (Nimmt zwei Werte vom Stack, addiert sie und legt das Ergebnis 5 auf den Stack)

Der Vorteil einer Stack-Maschine besteht darin, dass die Opcodes einfach sind, was es einfacher macht, die Implementierung der virtuellen Maschine leichtgewichtig und sicher zu halten. Da Ethereum-Knoten auch auf Hardware mit niedrigen Spezifikationen laufen müssen, ist diese Leichtgewichtigkeit sehr wichtig. Die Tiefe des Stacks ist auf ein Maximum von 1024 begrenzt, und die verarbeitete Datengröße basiert auf einer Wortlänge von 256 Bit (32 Byte). Dies ist ein Design, um kryptographische Hashes (Keccak-256) und Signaturen (secp256k1) effizient zu berechnen.

## 3. Gas: Transaktionsausführung durch ein endliches Budget begrenzen

Gas begrenzt die Berechnung jeder Transaktion durch ein endliches Budget. Auch eine Endlosschleife endet, wenn dieses Budget aufgebraucht ist; das löst jedoch nicht das theoretische Halteproblem.

Gas ist der "Treibstoff", der verbraucht wird, wenn Berechnungen auf der EVM ausgeführt oder Daten gespeichert werden. Wenn ein Benutzer einen Smart Contract ausführt (eine Transaktion sendet), muss er für diese Transaktion ETH (Ether) als Ausführungsgebühr bezahlen.

- Die Gas-Kosten eines Opcodes hängen von Operation und Zustandsänderung ab. `ADD` kostet 3 Gas; die Kosten von `SSTORE` variieren je nach vorherigem und neuem Wert des Speicherplatzes sowie den Protokollregeln und betragen nicht immer 20.000 Gas ([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)).
- Bei Transaktionen im EIP-1559-Format legt der Absender `Gas Limit`, `maxFeePerGas` und `maxPriorityFeePerGas` fest. Ältere Transaktionen verwenden `gasPrice` ([EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)).
- Die EVM verbraucht Gas bei der Ausführung; berechnet wird das tatsächlich verbrauchte Gas. Nicht genutztes Gas wird nicht berechnet.
- Bei Out of Gas wird die Ausführung abgebrochen und Zustandsänderungen der Transaktion werden zurückgesetzt. Die Kosten des verbrauchten Gases bleiben fällig. Bei EIP-1559 wird die Grundgebühr verbrannt und die Prioritätsgebühr an den Validator gezahlt. Das Gas Limit begrenzt eine Transaktion, löst aber nicht das theoretische Halteproblem.

So endet auch eine Transaktion mit Endlosschleife, sobald ihr begrenztes Gasbudget aufgebraucht ist. Gas begrenzt Ressourcen pro Transaktion, löst aber nicht das Halteproblem.

## 4. Das World State-Modell: Zustandsverwaltung durch die Patricia Trie

Während Bitcoin das UTXO-Modell (Unspent Transaction Output) verwendet, nutzt Ethereum ein "kontobasiertes Zustandsmodell".

Es gibt zwei Arten von Konten (Accounts) in der Ethereum-Welt:
1. **EOA (Externally Owned Account)**: Allgemeine Konten, die von Menschen mithilfe privater Schlüssel verwaltet werden.
2. **Contract Account**: Konten, die den Code und die Daten von Smart Contracts enthalten. Sie haben keine privaten Schlüssel und werden nur durch Code gesteuert.

Der Zustand des gesamten Ethereum-Netzwerks (die Salden aller Konten und die Daten von Smart Contracts) wird als "World State" (Gesamtzustand) verwaltet. Um diese riesige Datenstruktur effizient und sicher zu verwalten und sie manipulationssicher zu machen, verwendet Ethereum eine Datenstruktur namens "Modified Merkle Patricia Trie".

```mermaid
graph TD
    A["World State (Gesamtzustand)"] -- "Root Hash" --> B["State Root (Im Block-Header aufgezeichnet)"]
    A -- "Account-Informationen" --> C["Account A (EOA)"]
    A -- "Account-Informationen" --> D["Account B (Contract)"]
    D -- "Contract-Zustand" --> E["Storage Trie"]
    E -- "Variable 1" --> F["Value X"]
    E -- "Variable 2" --> G["Value Y"]
```

Der Vorteil dieser Struktur besteht darin, dass leicht "kryptographische Beweise" für einen bestimmten Zustand erstellt werden können. Wenn auch nur ein kleiner Teil des Zustands (beispielsweise eine einzelne Variable in einem bestimmten Contract) geändert wird, ändert sich der Root Hash kaskadierend, sodass Inkonsistenzen oder Manipulationen des Zustands sofort im gesamten Netzwerk erkannt werden können. Dies ermöglicht es den Knoten, riesige Datenmengen effizient zu synchronisieren und zu überprüfen.

## 5. Der Lebenszyklus von Solidity-Code: Vom Deployment bis zur Ausführung

Lassen Sie uns abschließend betrachten, wie der von Entwicklern in Solidity geschriebene Code als "Gesetz" auf Ethereum fungiert und wie sein Lebenszyklus aussieht.

### 1. Kompilierung
Der vom Entwickler geschriebene Solidity-Quellcode wird vom Compiler (`solc`) in einen von der EVM verständlichen "Bytecode" und eine "ABI (Application Binary Interface)", die die Schnittstelle des Contracts definiert, umgewandelt.

### 2. Deployment (Creation Transaction)
Der Bytecode wird als Erstellungs-Transaktion ohne Ziel (`to`) gesendet. Der Code an einer bereitgestellten Adresse ist normalerweise unveränderlich; ein Proxy kann jedoch auf eine aktualisierbare Implementierung verweisen. Seit Dencun überträgt `SELFDESTRUCT` ETH, löscht aber Code und Speicher normalerweise nicht, außer wenn der Vertrag in derselben Transaktion erstellt wurde ([EIP-6780](https://eips.ethereum.org/EIPS/eip-6780)).

### 3. Ausführung (Message Call)
Der Contract wird ausgeführt, wenn ein Benutzer (EOA) oder ein anderer Smart Contract eine Transaktion sendet, die Daten für den Funktionsaufruf (Funktionsselektor und Argumente) enthält. Die EVM liest den Contract-Bytecode aus dem World State, führt die Stack-Maschine mit den angegebenen Daten als Eingabe aus und aktualisiert den Zustand.

### Die wahre Bedeutung von "Code is Law"

Ein Vertrag wird nach den EVM-Regeln ausgeführt. Proxys oder Adminrechte können jedoch Upgrades oder Pausen erlauben. Zensur, Ausfälle oder Eingriffe Dritter sind daher nicht grundsätzlich ausgeschlossen. DeFi- und DAO-Nutzer sollten Verwaltungsrechte und Betriebsrisiken prüfen.

Gleichzeitig bedeutet dies jedoch auch die harte Realität, dass "Bugs ebenfalls zum Gesetz werden". Wenn der Code eine Schwachstelle aufweist, können Gelder abfließen (der DAO-Hack ist ein typisches Beispiel dafür). Aus diesem Grund erfordert die Entwicklung von Smart Contracts ein Maß an Sicherheitsüberprüfungen (Audits) und Fail-Safe-Design, das in einer ganz anderen Liga spielt als bei der herkömmlichen Webentwicklung.

## Fazit

Das Aufkommen von Ethereum und der EVM brachte "Programmierbarkeit" in die Blockchain, die zuvor nur ein Zahlungsnetzwerk war, und eröffnete das neue Paradigma von Web3.
Während es die Grenzen des Turing-unvollständigen Bitcoin-Skripts überwindet, verwirklicht es die große Vision eines dezentralen Computers, indem es wirtschaftliche Anreize durch Gas, eine robuste Zustandsverwaltung durch die Patricia Trie und eine einfache, belastbare Stack-Maschine (EVM) kombiniert.

Ein tiefes Verständnis der Architektur von Smart Contracts ist der erste Schritt, um das Potenzial und die Grenzen dezentraler Systeme im Web3-Zeitalter zu erkennen und sicherere sowie innovativere DApps zu entwickeln.

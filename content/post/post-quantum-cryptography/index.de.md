---
title: '【PQC】Die Bedrohung durch Quantencomputer und das Gesamtbild der Post-Quanten-Kryptographie der nächsten Generation'
date: "2026-09-24T19:44:38+09:00"
slug: "post-quantum-cryptography"
tags: ["Kryptographie", "PQC", "Sicherheit", "Technologie der nächsten Generation"]
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Public-Key-Kryptographie birgt das Risiko, in Zukunft durch die praktische Anwendung von Quantencomputern entschlüsselt zu werden. Dieser Artikel erklärt detailliert die Mechanismen und die Bedeutung der „Post-Quanten-Kryptographie (PQC)“, einer Sicherheitstechnologie der nächsten Generation, die entwickelt wird, um dieser Bedrohung (Y2Q-Problem) entgegenzuwirken.'
---

## Einführung: Die "Bedrohung" der Kryptographie durch Quantencomputer

Bei HTTPS sowie einigen Online-Zahlungs- und Nachrichtendiensten dient Public-Key-Kryptografie zur Authentifizierung der Gegenstelle oder zum Aufbau eines gemeinsamen Schlüssels. Aus diesem Schlüssel werden Sitzungsschlüssel abgeleitet; die eigentlichen Daten werden üblicherweise effizient mit symmetrischer Kryptografie geschützt. Public-Key-Verfahren wie RSA und [Elliptic Curve Cryptography (ECC)](/de/p/elliptic-curve-cryptography-math-cpp/) sind wichtige Bausteine der digitalen Gesellschaft.

Diese Verschlüsselungsmethoden basieren auf der Sicherheit mathematischer Probleme, wie der "Faktorisierung riesiger Zahlen" und dem "diskreten Logarithmusproblem", für deren Lösung heutige klassische Computer (einschließlich Supercomputer) astronomisch lange brauchen würden. Wenn jedoch der in den letzten Jahren rasant voranschreitende **Quantencomputer** in die Praxis umgesetzt wird, wird diese Prämisse grundlegend auf den Kopf gestellt.

Peter Shor zeigte 1994, dass [sein Algorithmus](/de/p/quantum-computing-shors-algorithm/) Faktorisierung und diskrete Logarithmen mit einem ausreichend großen, fehlertoleranten Quantencomputer effizient lösen kann. Dadurch werden Public-Key- und Signaturverfahren wie RSA und ECC bedroht, deren Sicherheit auf der Schwierigkeit dieser Probleme beruht. Das bedeutet jedoch nicht, dass jede Internetverschlüsselung auf dieselbe Weise gebrochen wird: Symmetrische Kryptografie und Hashfunktionen sind anders betroffen; mögliche Gegenmaßnahmen umfassen unter anderem längere Schlüssel.

Noch gravierender ist die Existenz einer Angriffsmethode namens "Harvest Now, Decrypt Later" (Jetzt Daten stehlen und speichern, später entschlüsseln, wenn die Kryptographie gebrochen werden kann). Daten, die über Jahrzehnte hinweg vertraulich bleiben müssen, wie nationale Geheimnisse, geistiges Eigentum von Unternehmen und persönliche biometrische Informationen, könnten bereits jetzt gestohlen werden mit der Prämisse einer künftigen Entschlüsselung.

Um auf diese beispiellose Krise zu reagieren, bündeln Kryptographen und Forschungseinrichtungen auf der ganzen Welt ihre Anstrengungen, um eine kryptographische Technologie der nächsten Generation zu entwickeln, die auch gegen Angriffe durch Quantencomputer sicher bleibt: die **Post-Quanten-Kryptographie (PQC)** . In diesem Artikel erklären wir die Grundlagen der PQC, die Mechanismen wichtiger Algorithmen und die neuesten Trends in der globalen Standardisierung, die vom US-amerikanischen National Institute of Standards and Technology (NIST) vorangetrieben werden.

---

## Was ist Post-Quanten-Kryptographie (PQC)?

Post-Quanten-Kryptographie (Post-Quantum Cryptography, PQC) ist ein Sammelbegriff für kryptographische Algorithmen, die so konzipiert sind, dass sie auf bestehenden klassischen Computern laufen und gleichzeitig resistent gegen Angriffe durch zukünftige große Quantencomputer (wie den [Shor-Algorithmus](https://kenji.blog/de/p/quantum-computing-shors-algorithm/)) sind.

Die Quanten-Schlüsselverteilung (QKD) nutzt Quantenzustände, damit zwei Parteien einen gemeinsamen Schlüssel erzeugen können. Unter den Annahmen des jeweiligen Protokolls kann eine Störung der Quantensignale Hinweise auf Abhörversuche liefern. QKD macht Abhören in der Praxis jedoch nicht grundsätzlich physikalisch unmöglich: Gerätefehler und Seitenkanalangriffe können die Erkennung umgehen, und der klassische Kommunikationskanal muss authentifiziert werden. QKD benötigt Spezialgeräte und häufig eigene Glasfaserstrecken; Kosten und Reichweite sind weitere Grenzen. Siehe die [NIST-Einführung](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).

PQC bezeichnet dagegen kryptografische Algorithmen, die für den Betrieb auf klassischen Computern ausgelegt sind. Sie können als Software oder in Hardware umgesetzt werden; der Migrationsweg hängt vom jeweiligen Produkt und Einsatz ab. Für bestehende Infrastruktur, Server, Smartphones und Browser müssen neben Softwareupdates auch Protokolle, Bibliotheken und Kryptomodule auf Kompatibilität geprüft werden. Die Umstellung von RSA- oder ECC-basierten Public-Key-Funktionen auf PQC erfolgt je nach Anwendungsfall.

---

## Die 4 wichtigsten mathematischen Ansätze der PQC

PQC-Verfahren beruhen auf Problemfamilien, für die weder auf klassischen noch auf Quantencomputern effiziente Algorithmen bekannt sind. Das beweist jedoch keine quantensichere Sicherheit; auch folgt die Sicherheit eines konkreten Verfahrens nicht allein daraus, dass ein allgemeines Problem NP-schwer ist. Bewertet werden die konkrete Problemformulierung, die Parameter und die kryptanalytische Forschung. Im Folgenden werden vier wichtige Konstruktionsfamilien vorgestellt.



### Hauptansätze der Post-Quanten-Kryptographie (PQC)

```mermaid
graph LR
    PQC["Post-Quanten-Kryptographie PQC"] --> L["Gitterbasierte Kryptographie Lattice-based"]
    PQC --> H["Hash-basierte Kryptographie Hash-based"]
    PQC --> M["Multivariate Kryptographie Multivariate"]
    PQC --> C["Codebasierte Kryptographie Code-based"]
    
    L --> L1("FIPS 203: ML-KEM")
    L --> L2("FIPS 204: ML-DSA")
    
    H --> H1("FIPS 205: SLH-DSA")
    
    style PQC fill:#f9f,stroke:#333,stroke-width:2px
```

### 1. Gitterbasierte Kryptographie (Lattice-based Cryptography)

Ein Gitter wird durch Basisvektoren definiert; irgendeinen Gitterpunkt zu finden ist nicht das schwierige Problem. Kryptografisch relevant sind etwa das Problem des kürzesten oder nächsten Vektors und Näherungsvarianten. Für einschlägige hochdimensionale Fälle sind keine effizienten klassischen oder Quantenalgorithmen bekannt. Bei LWE werden kleinen linearen Beziehungen über einem endlichen Körper Fehler hinzugefügt, sodass Geheimniswiedergewinnung und das Erkennen verrauschter Stichproben schwierig werden.

**Überblick über die Funktionsweise:** 
Stellen Sie sich unzählige Punkte vor, die in einem gitterartigen Muster in einem Raum mit extrem hoher Dimension (Hunderte bis Tausende von Dimensionen) angeordnet sind. Einen bestimmten Gitterpunkt in zwei oder drei Dimensionen zu finden, ist einfach, aber in Hunderten von Dimensionen wurde noch kein Algorithmus entdeckt, um ihn effizient zu finden, weder mit einem klassischen noch mit einem Quantencomputer. Insbesondere das LWE-Problem nutzt die Eigenschaft, dass "wenn man absichtlich ein kleines 'Rauschen (Fehler)' zu einem System linearer Gleichungen hinzufügt, es drastisch schwieriger wird, die ursprünglichen Variablen zu erraten".

**Vorteile:** 
- Anwendbar sowohl für Schlüsselaustausch (KEM) als auch für digitale Signaturen.
- Sehr schnelle Verarbeitungsgeschwindigkeit (in einigen Fällen schneller als [RSA](https://kenji.blog/de/p/modern-cryptography-public-key-hash-signature/) und [ECC](/de/p/elliptic-curve-cryptography-math-cpp/)).
- Gute Balance mit relativ kleinen Schlüssel- und Chiffretextgrößen.

Viele der derzeit vom NIST standardisierten Algorithmen (wie ML-KEM und ML-DSA) verwenden diese gitterbasierte Kryptographie.

### 2. Hash-basierte Kryptographie (Hash-based Cryptography)

Hashbasierte Verfahren werden vor allem für digitale Signaturen eingesetzt und stützen sich auf Sicherheitseigenschaften kryptografischer Hashfunktionen. Das ist jedoch kein bedingungsloser Sicherheitsbeweis; die Sicherheit hängt von der verwendeten Hashfunktion, der konkreten Konstruktion, den Parametern und der Implementierung ab.

**Überblick über die Funktionsweise:** 
Der Ausgangspunkt ist ein Einweg-Signaturschema (One-Time-Signatur), das nur einmal verwendet werden kann, genannt "Lamport-Signatur". Durch die Bündelung dieser mit einer baumartigen Datenstruktur, dem sogenannten "Merkle-Baum", wird es möglich, mehrere Signaturen mit einem einzigen Schlüsselpaar zu erstellen.

**Vorteile:** 
- Bei manchen Konstruktionen lassen sich Sicherheitsargumente auf Eigenschaften der Hashfunktion zurückführen; sie müssen dennoch für konkrete Sicherheitsgrenzen und Implementierungen bewertet werden.
- Sie bieten andere Sicherheitsannahmen als Gitterverfahren, schließen Risiken bei Hashfunktionen oder Signaturkonstruktionen aber nicht aus.

**Nachteile:** 
- Kann nicht für den Schlüsselaustausch (KEM) verwendet werden, nur für digitale Signaturen.
- Die Signaturgrößen neigen dazu, groß zu sein.
- Es gibt "[Zustand](https://kenji.blog/de/p/state-management-history-redux-context-recoil-zustand/)sbehaftete (Stateful)" und "Zustandslose (Stateless)" Versionen, wobei stateful (wie XMSS) bei der Implementierung schwierig sind, da die Anzahl der Schlüsselverwendungen streng verwaltet werden muss.

NIST standardisiert "SLH-DSA (ehemals SPHINCS+)" als zustandslose hashbasierte Signatur.

### 3. Multivariate Kryptographie (Multivariate Cryptography)

Das allgemeine MQ-Problem, also das Lösen multivariater quadratischer Gleichungssysteme, ist je nach Formulierung NP-schwer. Diese Aussage betrifft jedoch den Worst Case und belegt nicht unmittelbar die Sicherheit eines konkreten Kryptosystems. Die praktische Bewertung hängt von der Erzeugung der Instanzen und öffentlichen Schlüssel, den Parametern und bekannten Angriffen ab. Frühere Vorschläge wie Rainbow wurden durch klassische Angriffe gebrochen.

**Überblick über die Funktionsweise:** 
Viele multivariate Verfahren sind Signaturverfahren. Bei einer typischen Konstruktion ermöglicht eine geheime Trapdoor das Lösen eines quadratischen Gleichungssystems zur Signaturerzeugung; die Gleichungen im öffentlichen Schlüssel dienen der Verifikation. Die Konstruktionen unterscheiden sich, daher dürfen Signaturerzeugung und Verschlüsselung von Klartext nicht gleichgesetzt werden.

**Vorteile:** 
- Einige Konstruktionen ermöglichen kleine Signaturen; das gilt jedoch nicht für alle Verfahren.
- Auch die Verifikationsgeschwindigkeit hängt von Verfahren und Implementierung ab; die Eignung für IoT muss Schlüssel- und Signaturgrößen sowie Rechenaufwand berücksichtigen.

**Nachteile:** 
- Die Größe des öffentlichen Schlüssels ist sehr groß (oft von mehreren Dutzend bis Hunderten von Kilobyte).
- Es gibt Fälle in der Vergangenheit, in denen vielversprechende Algorithmen (wie Rainbow) durch klassische Angriffe gebrochen wurden, was es schwieriger macht, Vertrauen in ihre Sicherheit aufzubauen als bei anderen Methoden.

### 4. Codebasierte Kryptographie (Code-based Cryptography)

Die codebasierte Kryptographie wendet die Theorie der "Fehlerkorrekturcodes", die zur Korrektur von Fehlern auf Kommunikationswegen verwendet werden, auf die Kryptographie an. Das 1978 vorgeschlagene "McEliece-Kryptosystem" ist das bekannteste und eines der ältesten in der PQC.

**Überblick über die Funktionsweise:** 
Das allgemeine Syndrom-Dekodierungsproblem ist je nach Formulierung NP-schwer. Dieses Ergebnis betrifft jedoch den Worst Case; für Kryptosysteme ist entscheidend, wie widerstandsfähig konkrete Verteilungen, etwa zufällig erzeugte Codes, gegen Angriffe sind. McEliece-Varianten werden anhand ihrer konkreten Codes, Parameter und bekannten klassischen sowie quantenbasierten Angriffe bewertet.

**Vorteile:** 
- McEliece-Varianten werden seit dem Vorschlag von 1978 seit Jahrzehnten untersucht; das ist jedoch keine Sicherheitsgarantie. Derzeit ist kein praktischer Angriff bekannt, der geeignet parametrisierte Varianten bricht. Die Analyse wird fortgesetzt, und neue Ergebnisse können die Bewertung ändern.
- Schnelle Verarbeitungsgeschwindigkeiten für Verschlüsselung und Entschlüsselung.

**Nachteile:** 
- Die Größe des öffentlichen Schlüssels ist enorm (kann mehrere Megabyte betragen). Daher ist es schwierig, es in Umgebungen mit begrenzter Kommunikationsbandbreite oder Speicherkapazität (wie bei TLS-Handshakes) zu verwenden.

---

## Neueste Entwicklungen der PQC-Standardisierung durch NIST

Das US-amerikanische National Institute of Standards and Technology (NIST) rief 2016 weltweit zur Einreichung von Vorschlägen für Post-Quanten-Kryptographie-Algorithmen der nächsten Generation auf und hat über mehrere Jahre hinweg strenge Evaluierungen und Runden durchgeführt.

Im Jahr 2024 veröffentlichte NIST schließlich die folgenden drei Algorithmen als offizielle Federal Information Processing Standards (FIPS). Damit wurde ein solides Fundament für Organisationen auf der ganzen Welt geschaffen, um mit der Implementierung in Produktionsumgebungen zu beginnen.

### Festgelegte FIPS-Standards (2024)

1. **FIPS 203: ML-KEM (früher: CRYSTALS-Kyber)** 
   - **Verwendung:** Key Encapsulation Mechanism (KEM) / Etablierung eines gemeinsamen Geheimnisses
   - **Basistechnologie:** Gitterbasierte Kryptographie (Module-LWE)
   - **Eigenschaften:** FIPS 203 standardisiert ein KEM zur Etablierung eines gemeinsamen Geheimnisses. Das Kommunikationsprotokoll leitet daraus symmetrische Schlüssel zur Datenverschlüsselung ab. Der Standard kann die PQC-Einführung etwa in TLS und sicherem Messaging unterstützen. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

2. **FIPS 204: ML-DSA (früher: CRYSTALS-Dilithium)** 
   - **Verwendung:** Digitale Signatur
   - **Basistechnologie:** Modulgitterbasierte digitale Signatur. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
   - **Eigenschaften:** FIPS 204 spezifiziert ML-DSA zum Erzeugen und Prüfen digitaler Signaturen. Der Einsatz etwa für Software- oder Dokumentensignaturen richtet sich nach Protokoll- und Produktunterstützung sowie den jeweiligen Anforderungen. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

3. **FIPS 205: SLH-DSA (früher: SPHINCS+)** 
   - **Verwendung:** Digitale Signatur
   - **Basistechnologie:** Hash-basierte Kryptographie (zustandslos)
   - **Eigenschaften:** FIPS 205 spezifiziert die zustandslose, hashbasierte Signatur SLH-DSA und bietet neben ML-DSA eine anders aufgebaute Option. Sie wird entsprechend Signaturgröße, Leistung und Anwendungsanforderungen ausgewählt und ist kein pauschal garantierter Ersatz bei jeder Schwäche von Gitterverfahren. [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

### Das Streben nach weiterer Diversität

Im März 2025 wählte NIST HQC als zusätzliches KEM zur Ergänzung von ML-KEM aus; der FIPS-Standard für HQC ist noch in Arbeit. Auch FN-DSA auf Basis von FALCON wird als FIPS 206 entwickelt. NIST IR 8547 vom Oktober 2026 sieht vor, quantenverwundbare Algorithmen bis 2035 schrittweise aus NIST-Standards zu entfernen und Hochrisikosysteme früher umzustellen. Siehe den [PQC-Status bei NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) und die [Zusammenfassung zu IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).

## Übergangsszenarien zur PQC und Herausforderungen: Die Bedeutung der "Crypto-Agility"

Nach Veröffentlichung der NIST-Standards planen Organisationen die PQC-Migration entsprechend Einsatz und Risiko. Für die US-Nationalen Sicherheitssysteme (NSS) hat die NSA einen stufenweisen Wechsel zu CNSA 2.0 festgelegt und im Dezember 2026 dazu aufgerufen, Inventarisierung kryptografischer Abhängigkeiten und Modernisierungspläne zu beschleunigen. Diese Vorgaben gelten für NSS; andere Organisationen richten sich nach den für sie geltenden Regeln, Standards und Risiken. Siehe den [CNSA-2.0-Plan der NSA](https://www.nsa.gov/Resources/CNSA-Suite/) und die [NSA-Empfehlung zur Migration](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

### Annahme eines hybriden Ansatzes

Ein hybrides Verfahren kombiniert für dieselbe Funktion klassische Kryptografie und PQC. Unterstützt das Protokoll es, kann beispielsweise ECDHE mit ML-KEM zur Schlüsselvereinbarung kombiniert werden. Eine sorgfältig konstruierte Kombination kann Sicherheit bewahren, falls eines der Verfahren gebrochen wird; sie erhöht jedoch die Komplexität von Aushandlung, Implementierung und Interoperabilität sowie das Fehlerrisiko. Die NSA verlangt von NSS nicht pauschal hybrid zertifizierte Produkte; die Entscheidung richtet sich nach Standards und Interoperabilitätsanforderungen. [NSA-FAQ zu CNSA 2.0](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf)

### Erreichen von Crypto-Agility (Kryptographische Agilität)

Was Unternehmen und Systementwickler in Zukunft am meisten im Auge behalten sollten, ist die Gewährleistung der **"Crypto-Agility"** . Eine flexible Architektur, die es ermöglicht, kryptographische Algorithmen schnell auszutauschen und zu aktualisieren, ohne das System anzuhalten, wenn in Zukunft Schwachstellen in einem Algorithmus entdeckt werden oder neue Standards aufkommen, ist unerlässlich.

Die Erstellung eines Kryptographie-Inventars (CBOM: Cryptography Bill of Materials), um genau zu verstehen, "wo", "welche Kryptographie" und "zu welchem Zweck" in den eigenen Systemen verwendet wird, ist ein wichtiger erster Schritt in Richtung PQC-Migration.

---

## Fazit: Vorbereitung auf den kommenden "Q-Day"

Während die Entwicklung von Quantencomputern der Menschheit enorme Vorteile bringen wird, stellt sie gleichzeitig die größte Bedrohung für die kryptographische Sicherheit dar, die die Grundlage unserer derzeitigen digitalen Gesellschaft bildet. Die Post-Quanten-Kryptographie (PQC) ist kein "Forschungsthema der fernen Zukunft" mehr. Durch den Meilenstein der Veröffentlichung von FIPS-Standards durch das NIST ist die PQC in eine vollwertige Phase der "Implementierung und Migration" eingetreten.

Zum Schutz vor „Harvest Now, Decrypt Later“ sollten Organisationen mit langfristig vertraulichen Daten frühzeitig ihre Kryptoverwendung inventarisieren, Abhängigkeiten erfassen und einen Migrationsplan erstellen. Prioritäten und Termine richten sich nach der erforderlichen Vertraulichkeitsdauer, dem Systemrisiko und den Migrationshindernissen; sie sind nicht für alle Systeme gleich. NIST IR 8547 skizziert den Übergang bis 2035 und sieht für Hochrisikosysteme einen früheren Wechsel vor.


---
title: '[PQC] The Threat of Quantum Computers and the Full Picture of Next-Generation Post-Quantum Cryptography'
date: "2026-09-24T19:44:38+09:00"
slug: "post-quantum-cryptography"
tags: ["Cryptography", "PQC", "Security", "Next-Gen Tech"]
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'Public key cryptography faces the risk of being decrypted in the future due to the practical application of quantum computers. This article explains in detail the mechanism and importance of ''Post-Quantum Cryptography (PQC)'', a next-generation security technology being developed to counter this threat (the Y2Q problem).'
---

## Introduction: The "Threat" Quantum Computers Pose to Cryptography

In HTTPS and some online payment and messaging systems, public-key cryptography helps authenticate the other party or establish a shared key. Session keys are then derived, and the data itself is usually protected with efficient symmetric cryptography. Public-key schemes such as RSA and [elliptic-curve cryptography (ECC)](/en/p/elliptic-curve-cryptography-math-cpp/) remain important building blocks of the digital world.

These cryptographic methods rely on mathematical hard problems, such as "prime factorization of large numbers" and the "discrete logarithm problem," which would take astronomical amounts of time for current classical computers (including supercomputers) to solve. However, when **"quantum computers,"** which have been making remarkable progress in recent years, become practically viable, this premise will be fundamentally overturned.

In 1994, Peter Shor showed that [his algorithm](/en/p/quantum-computing-shors-algorithm/) can efficiently solve integer factorization and discrete logarithms on a sufficiently large, fault-tolerant quantum computer. This threatens public-key encryption and signature schemes such as RSA and ECC, whose security relies on the difficulty of those problems. It does not mean that all internet encryption would be broken in the same way: symmetric cryptography and hash functions are affected differently, and measures such as larger key sizes are being considered.

Even more serious is the existence of the "Harvest Now, Decrypt Later" attack method (stealing and storing data now to decrypt it in the future when cryptography can be broken). Data that needs to remain confidential for decades, such as state secrets, corporate intellectual property, and personal biometric information, may already be the target of theft with the premise of future decryption.

To respond to this unprecedented crisis, cryptographers and research institutions around the world are working together to develop **Post-Quantum Cryptography (PQC)**, a next-generation cryptographic technology designed to maintain security against attacks by quantum computers. This article will explain the basics of PQC, the mechanisms of its major algorithms, and the latest trends in global standardization driven by the National Institute of Standards and Technology (NIST).

---

## What is Post-Quantum Cryptography (PQC)?

Post-Quantum Cryptography (PQC) is a general term for cryptographic algorithms designed to run on existing classical computers while also being resistant to attacks by large-scale quantum computers expected in the future (such as Shor's algorithm).

Quantum key distribution (QKD) uses quantum states to help two parties establish a shared key. Under a protocol’s assumptions, interference with quantum signals can reveal some eavesdropping attempts. QKD does not make eavesdropping categorically physically impossible in practice: device flaws and side-channel attacks can evade detection, and the classical channel must be authenticated. QKD also requires specialized equipment and often dedicated fiber, with cost and distance constraints. See [NIST’s overview](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).

PQC, by contrast, refers to cryptographic algorithms designed to run on classical computers. They can be implemented in software, hardware, or both, and migration paths vary by product and environment. Supporting PQC in existing infrastructure, servers, phones, and browsers requires compatibility work across protocols, libraries, and cryptographic modules, alongside software updates where appropriate. Organizations are migrating RSA- or ECC-based public-key functions to PQC according to their use cases.

---

## The 4 Major Mathematical Approaches Supporting PQC

PQC schemes are designed around problem families for which no efficient classical or quantum algorithms are currently known. This does not prove post-quantum security, and the NP-hardness of a general problem alone does not establish the security of a specific scheme. Security assessments depend on the concrete problem formulation, parameters, and cryptanalysis. Four major construction families are introduced below.



### Major Approaches to Post-Quantum Cryptography (PQC)

```mermaid
graph LR
    PQC["Post-Quantum Cryptography PQC"] --> L["Lattice-based Cryptography"]
    PQC --> H["Hash-based Cryptography"]
    PQC --> M["Multivariate Cryptography"]
    PQC --> C["Code-based Cryptography"]
    
    L --> L1("FIPS 203: ML-KEM")
    L --> L2("FIPS 204: ML-DSA")
    
    H --> H1("FIPS 205: SLH-DSA")
    
    style PQC fill:#f9f,stroke:#333,stroke-width:2px
```

### 1. Lattice-based Cryptography

A lattice is defined by basis vectors; finding an arbitrary lattice point is not the hard problem. Cryptographically relevant problems include finding a shortest or nearest vector and their approximation variants. No efficient classical or quantum algorithms are known for the relevant high-dimensional instances. LWE adds small errors to linear relations over a finite field, making it difficult to recover the secret or distinguish noisy samples.

**Mechanism Overview:** 
Imagine countless points arranged in a grid within a very high-dimensional (hundreds to thousands of dimensions) space. Finding a specific lattice point is easy in 2 or 3 dimensions, but in hundreds of dimensions, no efficient algorithm has been found for either classical or quantum computers. The LWE problem, in particular, exploits the property that "if small 'noise (errors)' is intentionally added to a system of linear equations, deducing the original variables becomes drastically harder."

**Pros:** 
- Applicable to both Key Encapsulation Mechanisms (KEM) and digital signatures.
- Extremely fast processing speeds (sometimes faster than [RSA](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/) and [ECC](/en/p/elliptic-curve-cryptography-math-cpp/)).
- Well-balanced with relatively small key and ciphertext sizes.

Many of the algorithms currently being standardized by NIST (such as ML-KEM and ML-DSA) adopt this lattice-based cryptography.

### 2. Hash-based Cryptography

Hash-based schemes are used mainly for digital signatures and rely on security properties of cryptographic hash functions. This is not an unconditional security proof; security depends on the chosen hash function, construction, parameters, and implementation.

**Mechanism Overview:** 
It starts with a one-time signature scheme called "Lamport Signature." By bundling this in a tree-structured data format called a "Merkle [Tree](https://kenji.blog/en/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/)," it allows for multiple signatures using a single key pair.

**Pros:** 
- For some constructions, security arguments reduce to properties of the underlying hash function, but they still depend on concrete bounds and implementation assumptions.
- They provide assumptions different from lattice schemes, but do not eliminate risks in hash functions or signature constructions.

**Cons:** 
- Cannot be used for Key Encapsulation (KEM); only applicable to digital signatures.
- Tends to have larger signature sizes.
- There are "stateful" and "stateless" variants. The stateful ones (like XMSS) require strict management of the number of key uses, making implementation difficult.

NIST has standardized "SLH-DSA (formerly SPHINCS+)" as a stateless hash-based signature.

### 3. Multivariate Cryptography

The general MQ problem, solving systems of multivariate quadratic equations, is NP-hard under certain formulations. That is a worst-case complexity result and does not by itself establish the security of a particular cryptosystem. Practical security depends on how instances and public keys are generated, the parameters, and known attacks. Earlier proposals such as Rainbow have been broken by classical attacks.

**Mechanism Overview:** 
Many multivariate schemes are signature schemes. In a typical construction, a secret trapdoor makes it feasible to solve a quadratic system to create a signature; the public-key equations are used to verify it. Constructions differ, so signature generation should not be described as encrypting plaintext with a public key.

**Pros:** 
- Some constructions can offer small signatures, but this is not true of every scheme.
- Verification speed also varies by scheme and implementation; IoT suitability depends on key and signature sizes as well as computation cost.

**Cons:** 
- Public key sizes are very large (ranging from tens to hundreds of kilobytes).
- There have been cases where prominent algorithms (like Rainbow) were broken by classical attacks in the past, making it somewhat more challenging to establish trust in its security compared to other methods.

### 4. Code-based Cryptography

Code-based cryptography applies the theory of "error-correcting codes," which are used to correct errors over communication channels, to cryptography. The "McEliece Cryptosystem," proposed in 1978, is the most famous and one of the oldest in PQC.

**Mechanism Overview:** 
General syndrome decoding is NP-hard under standard formulations, but that is a worst-case result. Cryptographic security also depends on resistance to attacks against the specific distributions used, such as randomly generated codes. McEliece variants are assessed using their concrete codes, parameters, and known classical and quantum attacks.

**Pros:** 
- McEliece variants have been studied for decades since the 1978 proposal, but this is not a security guarantee. No practical attack is currently known to break appropriately parameterized variants; cryptanalysis continues, and new results could change the assessment.
- Fast encryption and decryption processing.

**Cons:** 
- Public key sizes are massive (sometimes reaching several megabytes). Therefore, it is difficult to use in environments with limited communication bandwidth or memory (such as TLS handshakes).

---

## Latest Trends in NIST's PQC Standardization

The US National Institute of Standards and Technology (NIST) began soliciting next-generation post-quantum cryptography algorithms globally in 2016, and has undergone several years of rigorous evaluation rounds.

In 2024, NIST finally published the following three algorithms as official Federal Information Processing Standards (FIPS). This has laid a solid foundation for organizations worldwide to begin implementing them in production environments.

### Established FIPS Standards (2024)

1. **FIPS 203: ML-KEM (Formerly: CRYSTALS-Kyber)** 
   - **Use Case:** Key Encapsulation Mechanism (KEM) / Establishment of a shared secret
   - **Underlying Tech:** Lattice-based Cryptography (Module-LWE)
   - **Features:** FIPS 203 standardizes a KEM for establishing a shared secret. The surrounding protocol derives symmetric keys from that secret to encrypt data. It is a standardized option for introducing PQC into protocols such as TLS and secure messaging. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

2. **FIPS 204: ML-DSA (Formerly: CRYSTALS-Dilithium)** 
   - **Use Case:** [Digital Signature](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/)s
   - **Underlying Tech:** Module-lattice-based digital signature. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
   - **Features:** FIPS 204 specifies ML-DSA for generating and verifying digital signatures. Use for software or document signing depends on protocol and product support and the requirements of each application. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

3. **FIPS 205: SLH-DSA (Formerly: SPHINCS+)** 
   - **Use Case:** [Digital Signature](https://kenji.blog/en/p/modern-cryptography-public-key-hash-signature/)s
   - **Underlying Tech:** Hash-based Cryptography (Stateless)
   - **Features:** FIPS 205 specifies the stateless hash-based signature SLH-DSA, offering a construction distinct from ML-DSA. Its signature-size and performance characteristics should be weighed against application needs; it is not a guaranteed universal fallback for every weakness in lattice schemes. [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

### The Pursuit of Further Diversity

In March 2025, NIST selected HQC as an additional KEM to complement ML-KEM; its FIPS standard is still in development. FN-DSA, based on FALCON, is also being developed as FIPS 206. NIST IR 8547, published in October 2026, calls for phasing quantum-vulnerable algorithms out of NIST standards by 2035, with earlier migration for high-risk systems. See [NIST’s PQC status](https://csrc.nist.gov/projects/post-quantum-cryptography) and the [IR 8547 summary](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).

## PQC Migration Scenarios and Challenges: The Importance of "Crypto-Agility"

After publication of the NIST standards, organizations are planning PQC migration according to their use cases and risks. For U.S. National Security Systems (NSS), the NSA set a phased transition to CNSA 2.0 and in December 2026 called for faster inventories of cryptographic dependencies and modernization plans. That guidance is specific to NSS; other organizations should follow applicable rules, standards, and their own risk assessments. See the [NSA CNSA 2.0 plan](https://www.nsa.gov/Resources/CNSA-Suite/) and its [migration advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

### Adopting a Hybrid Approach

A hybrid approach combines classical and PQC algorithms for the same function. Where a protocol supports it, for example, ECDHE and ML-KEM can be combined for key establishment. A carefully designed combiner can preserve security if one algorithm is broken, but hybrid deployments add negotiation, implementation, and interoperability complexity and can increase implementation risk. The NSA does not universally require hybrid-certified products for NSS; adoption depends on standards and interoperability needs. See the [NSA CNSA 2.0 FAQ](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf).

### Achieving Crypto-Agility

What companies and system developers must focus on most moving forward is ensuring **"Crypto-Agility."** When flaws are found in algorithms or new standards emerge, it is essential to have a flexible architectural design that allows cryptographic algorithms to be swapped or updated quickly without stopping the system.

Creating a Cryptography Bill of Materials (CBOM) to accurately grasp "where," "what cryptography," and "for what purpose" it is being used within a company's systems is a critical first step toward PQC migration.

---

## Conclusion: Preparing for the Coming "Q-Day"

The evolution of quantum computers will bring tremendous benefits to humanity, while simultaneously posing the greatest threat to the cryptographic security that forms the foundation of our modern digital society. Post-Quantum Cryptography (PQC) is no longer a "research topic of the distant future." Following the milestone of NIST's publication of the FIPS standards, PQC has fully entered the phase of "implementation and migration."

To prepare for “Harvest Now, Decrypt Later,” organizations handling data that must remain confidential for many years should begin by inventorying cryptographic use, mapping dependencies, and planning migration. Priorities and timelines should reflect the data’s confidentiality lifetime, system risk, and migration constraints; they are not identical for every system. NIST IR 8547 outlines a transition through 2035, with earlier action for high-risk systems.


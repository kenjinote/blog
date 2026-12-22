---
title: "Grover's Algorithm: How Fast Can Quantum Computers Search?"
description: "A detailed explanation of the quantum search algorithm, its mathematical background, implementation using Qiskit, and its impact on cryptography."
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. Introduction: unstructured search and quantum computing

Search appears in many computational tasks, from finding a database entry to checking candidate cryptographic keys. Some problems, such as finding an optimal route, have exploitable structure and should not automatically be treated as unstructured search.

Here, consider a search over $N$ candidates where the only available test is whether a candidate is a solution. With one solution, classical oracle search needs up to $N$ queries in the worst case, or about $N/2$ on average if the solution position is uniform. In the standard query-complexity model, Grover's quantum algorithm reduces the number of queries to $O(\sqrt{N})$, a quadratic improvement for this problem. See Grover's original paper and the later optimality proof. ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

The bounds $O(N)$ and $O(\sqrt{N})$ count oracle queries. They do not include the cost of implementing the oracle, preparing data, accessing memory, or the total runtime and energy. The result is therefore not a physical limit for every search problem or a general runtime advantage for quantum computers.

For a key search such as AES-128, there are $2^{128}$ possible keys, and an ideal Grover search uses about $(\pi/4)2^{64}$ oracle queries. That number alone does not determine whether a real cryptographic attack is feasible; practical costs are discussed in Section 6.

## 2. Fundamentals of quantum mechanics: superposition and probability amplitudes

A classical bit takes the value 0 or 1. A qubit is described by a superposition of basis states and, in general, has the form

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

Here, $\alpha$ and $\beta$ are complex probability amplitudes. A measurement returns one outcome, either 0 or 1, with probabilities $|\alpha|^2$ and $|\beta|^2$, respectively. Superposition does not mean that both classical values can be read out at once. The state must satisfy the normalization condition

$$ |\alpha|^2 + |\beta|^2 = 1 $$

The state space of $n$ qubits has dimension $2^n$. A general pure state is described by amplitudes over the computational basis, whose squared magnitudes sum to 1. For example, a three-qubit state is a superposition of eight basis states:

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

In Grover search, Hadamard gates or equivalent operations first prepare a uniform superposition over the candidates. Repeated oracle and diffusion operations create interference and raise the measurement probability of solution states. This does not read all candidates out at once, and a Grover iteration does not change only the target amplitude. After a suitable number of iterations, measurement returns a solution with high probability. This idea is called amplitude amplification.

## 3. Problem formulation: what is an oracle?

For this explanation, consider the case with one solution among candidate indices $x \in \{0,1\}^n$. There are $N=2^n$ candidates. Define a Boolean test $f(x)$ so that $f(w)=1$ for the solution index $w$, and $f(x)=0$ otherwise. If there are multiple solutions, $f$ can mark each of them.

Classical search queries $f(x)$ on candidates until it finds a solution. In quantum computing, an oracle is an abstract reversible unitary that implements this test:

$$ U_f |x\rangle|y\rangle = |x\rangle|y \oplus f(x)\rangle $$

Here $|y\rangle$ is an auxiliary qubit and $\oplus$ is addition modulo 2 (XOR). Prepare the auxiliary qubit in $| - \rangle = (|0\rangle-|1\rangle)/\sqrt{2}$. Phase kickback gives

$$ U_f(|x\rangle| - \rangle) = (-1)^{f(x)}|x\rangle| - \rangle $$

The equivalent phase oracle on the input register alone, with the auxiliary register omitted, is

$$ O_f|x\rangle = (-1)^{f(x)}|x\rangle $$

Thus, when only one solution $w$ is marked, $O_f$ flips the phase of $|w\rangle$ and leaves the other basis-state phases unchanged.

## 4. The Mechanism of Grover Iteration

Grover's algorithm consists of the following 4 main steps:

1. **Initialization**
2. **Oracle Phase Flip**
3. **Inversion About the Mean / Diffusion Operator**
4. **Measurement**

The combination of Step 2 and Step 3 is called the "Grover Iteration", and by repeating this the optimal number of times, the probability amplitude of the correct state is maximized.

```mermaid
flowchart TD
    A["Initial state |0...0>"] --> B["Hadamard transform (H)"]
    B --> C["Uniform superposition state |s>"]
    
    subgraph GroverIteration ["Grover Iteration (O(√N) times)"]
        C --> D["Oracle O_f (Phase flip)"]
        D --> E["Diffusion Operator U_s (Inversion about mean)"]
    end
    
    E --> F["Measurement (Obtain correct answer |w> with high probability)"]
```

### 4.1 Initialization

First, initialize all n qubits to the $|0\rangle$ state. Next, apply a Hadamard Gate ($H$) to each qubit to create a uniform superposition state $|s\rangle$ where all states have equal probability amplitudes.

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

In this state, the probability of observing any state is equal at $1/N$. The probability amplitudes are all $\frac{1}{\sqrt{N}}$.

### 4.2 Oracle Phase Flip

Apply the oracle $O_f$ to the uniform superposition state $|s\rangle$. As mentioned earlier, only the sign (phase) of the probability amplitude of the correct state $|w\rangle$ is inverted.

$$ O_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

By this operation, only the amplitude of the correct answer becomes negative, but the probability (the square of the absolute value of the amplitude) has not changed. Therefore, a measurement at this point still yields a $1/N$ probability of finding the correct answer. Here is where the next step is required.

### 4.3 Diffusion Operator (Inversion About the Mean)

Next, apply the Diffusion Operator $U_s$. This operator performs an operation that inverts the probability amplitude of each state with respect to the "mean value" of the probability amplitudes of all states.

Mathematically, $U_s$ is defined as follows:

$$ U_s = 2|s\rangle\langle s| - I $$

Here, $I$ is the identity matrix. Let's intuitively understand what happens when this operator is applied.

1. After the oracle is applied, the amplitude of the correct answer is negative, and the amplitudes of incorrect answers remain positive.
2. Because of this, the "mean value" of all amplitudes becomes slightly smaller than the original $\frac{1}{\sqrt{N}}$.
3. The amplitudes of incorrect answers (positive) are larger than this new mean value, so when inverted across the mean, they become **smaller** than their original values.
4. On the other hand, the amplitude of the correct answer (negative) is far below the mean value (positive), so when inverted across the mean, it swings much higher and **breaks through in the positive direction**.

As a result, the probability amplitudes of the incorrect answers decrease, and the probability amplitude of the correct answer is amplified. This pair of the oracle and diffusion operator ($U_s O_f$) is defined as 1 Grover Iteration (Grover Operator, $G$).

$$ G = U_s O_f $$

### 4.4 Geometric Interpretation and Derivation of Iteration Count

Grover's iteration can be very beautifully and geometrically represented as a rotational motion on a 2D plane.

Consider the state space as a 2D plane spanned by two orthogonal vectors: the correct state $|w\rangle$, and $|s'\rangle$, which is a uniform superposition of all incorrect states.

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

The initial state $|s\rangle$ can be represented on this plane as a vector tilted from $|s'\rangle$ towards $|w\rangle$ by an angle $\theta$.

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

Here, $\sin\theta = \frac{1}{\sqrt{N}}$. If $N$ is sufficiently large, we can approximate $\theta \approx \frac{1}{\sqrt{N}}$.

It has been mathematically proven that applying the Grover iteration $G$ once is equivalent to rotating the state vector on this 2D plane towards $|w\rangle$ by an angle of $2\theta$.

Therefore, the state $|\psi_k\rangle$ after $k$ iterations is as follows:

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

Our goal is to bring the state vector as close to the correct state $|w\rangle$ as possible, that is, to make $\sin((2k+1)\theta) \approx 1$. This means the angle becomes $\pi/2$ (90 degrees).

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

Substituting $\theta \approx \frac{1}{\sqrt{N}}$ and solving for $k$:

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

This is the mathematical basis for why the computational complexity of Grover's algorithm is $O(\sqrt{N})$. Interestingly, if you increase the number of iterations too much, the vector will pass $|w\rangle$, and the probability of getting the correct answer will actually decrease. Therefore, you need to stop iterating at exactly the optimal number of times.

## 5. Implementation in Python Using Qiskit

Let's not just stick to theory, but actually write a quantum circuit and see how the algorithm works. We will use "Qiskit", an open-source quantum computing framework provided by IBM.

Here, for simplicity, we consider the case where $N=4$ ($n=2$ qubits). We set the correct answer to $w = |11\rangle$ (index 3). The required number of iterations is $\frac{\pi}{4}\sqrt{4} \approx 1.57$, so one iteration should yield a sufficiently high probability.

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Number of qubits
n = 2

# Circuit initialization (2 qubits + 2 classical bits for measurement)
qc = QuantumCircuit(n, n)

# 1. Initialization: Apply Hadamard gates
qc.h([0, 1])
qc.barrier()

# 2. Oracle: Invert the phase of |11> (Can be realized with a CZ gate)
# Multiply by -1 only in the case of |11>
qc.cz(0, 1)
qc.barrier()

# 3. Diffusion operator
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. Measurement
qc.measure([0, 1], [0, 1])

# Draw the circuit (can be viewed in terminal or Jupyter)
print(qc.draw())

# Execution on simulator
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\nMeasurement results:", counts)
# A correct answer is obtained with 100% probability, e.g., {'11': 1000}
```

In this simple example, we constructed the oracle and diffusion operator with a combination of basic gates (H, X, CZ). For $N=4$, theoretically, a single iteration yields the correct $|11\rangle$ with 100% probability. You can directly feel the power of "parallelism" and "interference" possessed by quantum circuits from the code.

As the scale grows, designing the oracle and implementing the diffusion operator's multi-controlled gates (like Multi-Controlled Toffoli) becomes more complex, but the basic structure remains the same no matter how much the number of qubits increases.

## 6. Grover's algorithm and cryptography

### Effects on symmetric-key cryptography

AES-128 has $2^{128}$ possible keys. In an ideal unstructured search for one correct key, Grover's algorithm needs about $(\pi/4)2^{64}$ quantum-oracle queries. This is not equivalent to performing $2^{64}$ classical AES trials. The oracle must implement AES as a reversible quantum circuit and verify candidate keys.

Real attack costs include the quantum circuit's gate count and depth, error correction, runtime, and parallelization. Grover iterations are serial, and parallelization does not preserve the same quadratic speedup at no cost. NIST explains that quantum hardware costs and this serial requirement may leave Grover with little or no practical advantage against AES. NIST's current guidance allows continued use of AES-128, AES-192, and AES-256, assuming no new cryptanalytic weakness is found. It is therefore inaccurate to say that quantum computers have made AES-128 practically unsafe or that NIST universally requires migration to AES-256. ([NIST PQC FAQ](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

For AES-256, the ideal Grover query count is about $(\pi/4)2^{128}$. A larger key space gives additional margin, but query complexity alone does not establish the practicality of an attack.

### Hash functions and public-key cryptography

Grover's algorithm quadratically reduces the query count for generic preimage search. Hash-collision search is a different problem and should not be assigned Grover's preimage complexity. NIST's post-quantum evaluation criteria treat AES key search and SHA-3 collision search as separate reference attacks. There is no basis here for claiming that Grover has triggered a general migration to SHA-384 or SHA-512. ([NIST evaluation criteria](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

Public-key cryptography faces a different threat: a sufficiently large fault-tolerant quantum computer running Shor's algorithm could threaten RSA and elliptic-curve cryptography. That is distinct from Grover's key search against symmetric cryptography.

## 7. Applications and research directions

### Searching NP-complete problems

For a SAT problem with $n$ variables, a brute-force search considers up to $2^n$ assignments. In the ideal oracle model, Grover search reduces the number of queries to $O(2^{n/2})$ when there is one solution. This is a quadratic improvement, but it remains exponential in $n$; it does not make NP-complete problems generally easy. Hybrid approaches that combine classical heuristics with quantum search are also studied.

### Quantum machine learning and quantum walks

Amplitude amplification and amplitude estimation are studied as components of some quantum machine-learning and optimization algorithms. Any benefit depends on oracle construction, data loading, error correction, and the cost model; they do not establish a general speedup for learning.

Quantum walks are another framework for searching structured spaces such as graphs. Some constructions are related to Grover-style amplitude amplification, but it is not accurate to describe all quantum walks as a simple generalization of Grover's algorithm. Performance depends on the graph and cost model. ([Search algorithms](/en/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. Conclusion: query complexity and execution cost ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Grover's result is a quadratic reduction in the number of queries for unstructured search in an ideal oracle model. With $N$ candidates and one solution, classical search takes $O(N)$ queries, while quantum search takes $O(\sqrt{N})$. This result alone does not show that wall-clock time, energy use, or total cost will be lower than for classical computing.

A practical comparison must include implementing and checking the oracle, preparing data, quantum error correction, and serial execution. Whether an advantage is achievable depends on the problem structure, data access, and the relative performance of quantum hardware and classical methods. Grover search is a foundational quantum-algorithm result, but its query complexity should not be read as a general runtime advantage.

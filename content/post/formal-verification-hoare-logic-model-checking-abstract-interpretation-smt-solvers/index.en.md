---
title: "How Can We Verify a Program’s Specified Properties Without Running It? Formal Verification and Model Checking"
description: "From Dijkstra's maxim and Rice's undecidability theorem to Floyd-Hoare logic, Z3 SMT solvers, temporal logic model checking (TLA+), the Ariane 5 disaster, abstract interpretation via Galois connections, and interactive theorem proving (Coq, Lean 4, CompCert, seL4)."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Computer Science"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. The Limits of Testing and Undecidability: Why 1,000,000 Passing Tests Alone Do Not Prove Correctness

### 1.1 Dijkstra's Immortal Maxim and the Combinatorial Explosion of Input Spaces

In his 1970 work *Notes on Structured Programming*, Turing Award laureate and structured programming pioneer <strong>Edsger W. Dijkstra</strong> wrote this maxim. [Original source (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>

Modern software development uses unit tests, integration tests, property-based testing (such as QuickCheck), and coverage-guided fuzzing. Passing a finite set of tests does not generally prove a program correct. There are exceptions, such as a finite input domain that has been exhaustively tested, but the input and state spaces of practical programs are often too large to cover.

Consider an elementary example: a pure function `f(x, y)` that takes two 64-bit signed integers (`int64_t`) and performs an arithmetic computation. The total number of distinct input pairs $(x, y)$ is:

$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3.4028 \times 10^{38}$$

Suppose we harness a supercomputer capable of executing <strong>one billion ($10^9$) test cases per second</strong> without pause. The time $T$ required to exhaustively test every possible input pair for this single two-argument function is:

$$T = \frac{3.4028 \times 10^{38}}{10^9 \times 3.1536 \times 10^7 \text{ seconds/year}} \approx 1.079 \times 10^{22} \text{ years}$$

That is roughly <strong>780 billion times the age of the universe</strong> ($\approx 1.38 \times 10^{10}$ years). This illustrates why exhaustive input testing is impractical for many programs. Adding internal state, heap-allocated data structures, network packet arrivals, and concurrent execution can also produce execution spaces that are unbounded or infinite.

One example is the binary-search integer overflow that Google's <strong>Joshua Bloch</strong> reported in 2006. The implementation described in Jon Bentley's *Programming Pearls* and the version Bloch wrote for the JDK had the same bug. Bloch reported that the JDK bug went unnoticed for about <strong>nine years</strong>, until it broke a program and was reported. [Bloch's report](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

```java
// An example of the binary search implementation reported in 2006
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // <-- FATAL INTEGER OVERFLOW BUG HERE!
        int midVal = a[mid];
        if (midVal < key)
            low = mid + 1;
        else if (midVal > key)
            high = mid - 1;
        else
            return mid; // key found
    }
    return -(low + 1);  // key not found
}
```

When the array is large enough for `low + high` to exceed the maximum value of a 32-bit signed integer ($2^{31} - 1 = 2,147,483,647$), Java wraps the sum into a <strong>negative number</strong> via two's-complement overflow; the addition itself does not throw. The resulting negative `mid` can make `a[mid]` throw an `ArrayIndexOutOfBoundsException`. This illustrates how a test suite that does not exercise arrays and search ranges at the relevant boundary can miss the bug ([Java Language Specification, §4.2.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2.2)).

### 1.2 Turing's Halting Problem (1936) and Rice's Theorem (1953)

If dynamic testing cannot cover all inputs, a natural question arises: *"Why not write a static analyzer program that reads the source code of any program $P$ and automatically decides, without running $P$, whether $P$ can ever crash or violate its specification?"*

Standing directly in the path of this ambition are two foundational impossibility theorems of theoretical computer science: <strong>Alan Turing's Halting Problem (1936)</strong> and its sweeping generalization, <strong>Henry Gordon Rice's Theorem (1953)</strong>.

Rice's theorem concerns <strong>extensional properties</strong>: properties determined only by the partial function computed, not by program syntax or execution trace. A property $\mathcal{S}$ is non-trivial when some partial computable functions have it and some do not. Examples include being defined on every input (being total) and computing the same partial function as the constant-zero function.

$$\text{Theorem (Rice, 1953): Every non-trivial extensional property } \mathcal{S} \text{ of partial computable functions is undecidable.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

Runtime events such as division by zero are not suitable examples of Rice properties when they cannot be determined from input-output behavior alone. The following is a separate reduction from the Halting Problem, in a program semantics where a division-by-zero event is observable. Suppose a fully automatic, always-terminating algorithm $\text{CheckZeroDiv}(P,x)$ could decide with 100% accuracy whether program $P$ divides by zero while running on input $x$. Given a Turing machine $M$ and input $w$, construct a program that simulates $M$ safely one transition at a time as data and divides by zero only if the simulated machine halts:

```python
# Schematic Python-like pseudocode; helper definitions are omitted.
# M and w are fixed at construction time; dummy_input is arbitrary.
def P_M_w(dummy_input):
    config = initial_configuration(M, w)
    while not halted(config):
        config = one_tm_step(config)  # Safely simulate one TM step as data
    return 1 / 0  # Reached only if M halts
```

Assume the simulator processes TM transitions as data and cannot itself divide by zero. Then the only such event in $P_{M,w}$ is its final instruction, so $\text{CheckZeroDiv}(P_{M,w},dummy\_input)$ would decide whether $M$ halts on $w$, a contradiction. This is a many-one reduction from the Halting Problem, not a diagonal argument.

Rice’s theorem rules out a total decision procedure for any particular non-trivial extensional property of partial computable functions. The reduction above separately proves that the stated zero-division event is undecidable under the execution semantics used here. Consequently, no general verifier can always terminate and correctly decide every such property and runtime event for arbitrary Turing-complete programs. Here, <strong>soundness</strong> means that a `SAFE` result is valid under the model and assumptions, and any reported counterexample is a behavior allowed by that model. <strong>Completeness</strong> means every instance receives a definitive `SAFE` result or a valid counterexample, rather than `unknown` or a timeout. Practical tools avoid this limit by restricting the supported programs or properties, or by leaving some cases unresolved.

### 1.3 What Formal Verification Can Prove Despite Undecidability

How can <strong>formal verification</strong> prove that a specified program model cannot reach a modeled run-time error, without executing it on every input?

Undecidability does not make every useful proof impossible. Formal verification does not decide every property of every program; it states a model and a property, then constructs a proof within that scope. Some methods need people to supply invariants or lemmas. An analyzer may return an alarm, `unknown`, or a timeout instead of a proof. When a sound method establishes safety, its conclusion is limited to the formalized property, model, and assumptions.

```mermaid
flowchart TD
    A["General reachability and safety questions for arbitrary programs (some are undecidable by reductions from Halting)"] --> B["Formal Verification Strategy"]
    B --> C["Pillar 1: Deductive Verification (Floyd-Hoare Logic & SMT)"]
    B --> D["Pillar 2: Model Checking (Temporal Logic & TLA+)"]
    B --> E["Pillar 3: Abstract Interpretation (Galois Connections & Astrée)"]
    B --> F["Pillar 4: Interactive Theorem Proving (Coq / Lean 4 / Isabelle)"]
    C --> C1["Provide loop invariant I; Z3 attempts to prove generated VCs automatically within supported theories"]
    D --> D1["Model system as finite Kripke Structure M; exhaustively/symbolically search state space S via BDDs/SAT"]
    E --> E1["Find abstract state a# and prove R_exact ⊆ γ(a#) and γ(a#) ∩ Bad = ∅"]
    F --> F1["Check formal proofs using trusted kernels or inference rules, depending on the system"]
```

Let $\mathcal{R}_{\text{exact}}$ denote the runtime states reachable in a specified model of program $P$, and let $\mathcal{B}$ denote a selected set of modeled bad states (for example, arithmetic overflow, division by zero, out-of-bounds access, or assertion violation). Proving the modeled safety property means showing:

$$\mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

For arbitrary Turing-complete programs, general reachability and safety questions have undecidable instances, as reductions from the Halting Problem show. Practical analyzers restrict the program semantics or property and may compute a sound <strong>over-approximating superset</strong> $\mathcal{R}_{\text{approx}}$ such that:

$$\mathcal{R}_{\text{exact}} \subseteq \mathcal{R}_{\text{approx}}$$

If the verifier proves that even this larger bounding envelope $\mathcal{R}_{\text{approx}}$ never intersects the forbidden region $\mathcal{B}$:

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

then, under the analyzer's soundness assumptions, the analyzed program is guaranteed not to reach a state in the modeled bad-state set. If $\mathcal{R}_{\text{approx}} \cap \mathcal{B} \neq \emptyset$, the overlap might represent either a genuine bug or a <strong>false alarm</strong> caused by an overly coarse approximation. A sound analysis must not certify the modeled property as safe when a counterexample exists in the analyzed semantics. This conclusion concerns only the properties, program model, environment assumptions, and implementation semantics actually covered by the analysis; it is not a proof that the program has no bugs of any kind.

In the sections that follow, we examine the three foundational pillars of automated and semi-automated formal verification—<strong>Deductive Verification (Floyd-Hoare Logic & SMT Solvers)</strong>, <strong>Model Checking & Temporal Logic</strong>, and <strong>Abstract Interpretation</strong>—followed by <strong>Interactive Theorem Proving</strong>.

---

## 2. Pillar 1: Deductive Verification — Floyd-Hoare Logic, Weakest Preconditions, and SMT Solvers

### 2.1 The Hoare Triple: Partial Correctness vs. Total Correctness

Building upon Robert W. Floyd's 1967 work on assigning mathematical meanings to flowcharts, <strong>C. A. R. Hoare</strong> published his landmark 1969 paper *"An Axiomatic Basis for Computer Programming"*, introducing a formal deductive system for reasoning about imperative programs strictly through symbolic logic: <strong>Floyd-Hoare Logic</strong>.

The fundamental judgment of Hoare logic is the <strong>Hoare Triple</strong>:

$$\{P\}\; C \;\{Q\}$$

where:
- $C$ is a program command (a statement, loop, or entire function body),
- $P$ is the <strong>Precondition</strong>: a logical predicate over program variables describing the state *before* $C$ executes, and
- $Q$ is the <strong>Postcondition</strong>: a logical predicate describing the state guaranteed to hold *after* $C$ executes.

Hoare logic distinguishes critically between two levels of correctness depending on whether program termination is guaranteed:

1. <strong>Partial Correctness</strong> ($\models_{\text{partial}} \{P\}\; C \;\{Q\}$):
   *"For every initial state $\sigma$ satisfying precondition $P$, <strong>if</strong> the execution of command $C$ from $\sigma$ terminates in some final state $\sigma'$, then $\sigma'$ is guaranteed to satisfy postcondition $Q$."*
   (Note that if $C$ diverges into an infinite loop, partial correctness holds vacuously!)
2. <strong>Total Correctness</strong> ($\models_{\text{total}} [P]\; C \;[Q]$):
   *"For every initial state $\sigma$ satisfying precondition $P$, the execution of command $C$ is <strong>guaranteed to terminate in a finite number of steps</strong>, and the resulting final state $\sigma'$ satisfies postcondition $Q$."*

$$\text{Total Correctness} = \text{Partial Correctness} + \text{Termination}$$

### 2.2 The Inference Rules of Hoare Logic (and Why Assignment Works Backward)

Floyd-Hoare logic provides syntax-directed <strong>inference rules</strong> that decompose any structured program into pure mathematical proof obligations.

#### 1. The Axiom of Assignment

At first glance, Hoare's axiom for an assignment statement $x := E$ looks counterintuitive because it operates *backward* from the postcondition $Q$:

$$\frac{}{\{Q[E/x]\}\; x := E \;\{Q\}} \quad (\text{Assignment})$$

Here, $Q[E/x]$ denotes the predicate obtained by substituting the expression $E$ for every free occurrence of variable $x$ inside $Q$, using capture-avoiding substitution (renaming bound variables when needed).

Why does the rule work backward rather than forward? Consider the statement `x := x + 1` and suppose we want the postcondition $Q \equiv (x > 5)$ to hold *after* the assignment. What must be true of $x$ *before* the assignment executes? The new value of $x$ will be $x_{\text{old}} + 1$, so we require $x_{\text{old}} + 1 > 5$, which simplifies to $x_{\text{old}} > 4$. Substituting $E = (x+1)$ for $x$ in $Q = (x > 5)$ yields:

$$Q[x+1 / x] \equiv (x + 1 > 5) \iff (x > 4)$$

This equivalence assumes unbounded mathematical integers. With fixed-width integers, overflow behavior must be part of the program model; in a wraparound model, the precondition $x > 4$ alone does not guarantee the postcondition.

Thus $\{\,x > 4\,\}\; x := x + 1 \;\{\,x > 5\,\}$ is exact and loses zero information under mathematical integer arithmetic.

#### 2. Sequential Composition and Conditional Branching

Sequential execution $C_1 ; C_2$ chains states via an intermediate assertion $R$, while `if B then C1 else C2` splits the proof into the branch where guard $B$ holds and the branch where $\neg B$ holds:

$$\frac{\{P\}\; C_1 \;\{R\} \qquad \{R\}\; C_2 \;\{Q\}}{\{P\}\; C_1 ; C_2 \;\{Q\}} \quad (\text{Composition})$$

$$\frac{\{P \land B\}\; C_1 \;\{Q\} \qquad \{P \land \neg B\}\; C_2 \;\{Q\}}{\{P\}\; \text{if } B \text{ then } C_1 \text{ else } C_2 \;\{Q\}} \quad (\text{Conditional})$$

#### 3. The Rule of Consequence

The Rule of Consequence bridges program deductions with pure mathematical implication ($\implies$), allowing us to strengthen a precondition ($P' \implies P$) or weaken a postcondition ($Q \implies Q'$):

$$\frac{P' \implies P \qquad \{P\}\; C \;\{Q\} \qquad Q \implies Q'}{\{P'\}\; C \;\{Q'\}} \quad (\text{Consequence})$$

#### 4. The While Loop Rule: Loop Invariants and Ranking Functions

How can a finite mathematical proof reason about a `while B do S` loop that might execute ten times, ten billion times, or an arbitrary number of times depending on runtime inputs? We cannot unroll the loop infinitely. Instead, Hoare logic tames unbounded iteration using mathematical induction via a <strong>Loop Invariant</strong> $I$—a predicate that holds before the loop begins and is preserved by every single execution of the loop body $S$:

$$\frac{\{I \land B\}\; S \;\{I\}}{\{I\}\; \text{while } B \text{ do } S \;\{I \land \neg B\}} \quad (\text{While — Partial Correctness})$$

Observe the inductive elegance of this rule:
1. Before the loop starts, the invariant $I$ holds (Base Case).
2. Whenever the loop guard $B$ is true alongside $I$, executing the body $S$ once re-establishes $I$ (Inductive Step: $\{I \land B\}\; S \;\{I\}$).
3. Therefore, no matter how many millions of iterations occur, $I$ remains unbroken. When the loop finally terminates, the guard $B$ must have evaluated to false; hence at loop exit we are guaranteed <strong>$I \land \neg B$</strong>!

To elevate partial correctness to <strong>Total Correctness</strong> (proving that the loop cannot run forever), we equip the loop with a <strong>Loop Variant (Ranking Function)</strong> $V(\sigma) \in \mathbb{N}$ mapping the program state to a natural number (or any well-founded set):

$$\frac{[I \land B \land V = v_0]\; S \;[I \land V < v_0] \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]} \quad (\text{While — Total Correctness})$$

Because $V$ is bounded below by $0$ whenever the loop continues ($I \land B \implies V \ge 0$) and strictly decreases by at least $1$ on every iteration ($V < v_0$), the well-foundedness of the natural numbers $\mathbb{N}$ guarantees that $V$ cannot decrease infinitely many times. The loop is <strong>mathematically forced to terminate</strong>.

### 2.3 Dijkstra's Weakest Precondition Calculus (1975)

In his 1975 paper *"Guarded Commands, Nondeterminacy and Formal Derivation of Programs"*, Edsger Dijkstra defined the <strong>weakest-precondition predicate transformer</strong> $\text{wp}(C, Q)$. Given a command $C$ and desired postcondition $Q$, it computes the weakest (most general) predicate over initial states that guarantees $C$ terminates in a state satisfying $Q$ ([original EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)):

$$\begin{aligned}
\text{wp}(\text{skip}, Q) &= Q \\
\text{wp}(x := E, Q) &= Q[E/x] \\
\text{wp}(C_1 ; C_2, Q) &= \text{wp}(C_1, \text{wp}(C_2, Q)) \\
\text{wp}(\text{if } B \text{ then } C_1 \text{ else } C_2, Q) &= (B \implies \text{wp}(C_1, Q)) \land (\neg B \implies \text{wp}(C_2, Q))
\end{aligned}$$

For a loop with guard $B$, body $S$, invariant $I$, precondition $P$, and postcondition $Q$, the invariant yields verification conditions for initialization, preservation, and exit. These establish partial correctness: if each body execution terminates, it preserves the invariant, and if the loop terminates, the postcondition holds. Total correctness also requires each body execution to terminate and a measure that strictly decreases in a well-founded order. In the Dafny example below, `decreases high - low` supplies that obligation. These conditions make the proof obligations explicit; they do not make arbitrary program verification fully automatic.

1. <strong>Entry (Initialization)</strong>: $P \implies I$
2. <strong>Preservation (Inductiveness)</strong>: $\{I \land B\}\; S \;\{I\}$
3. <strong>Exit (Postcondition)</strong>: $(I \land \neg B) \implies Q$
4. <strong>Termination (for total correctness)</strong>: under $I \land B$, a well-founded measure decreases on every execution of $S$.

For a command $C$ with precondition $P$ and desired postcondition $Q$, the verification condition is $P \implies \text{wp}(C, Q)$. Loop invariants and termination measures generate additional obligations; an SMT solver can help check them but does not make arbitrary verification automatic.

$$\text{VC} : \quad P \implies \text{wp}(C, Q)$$

### 2.4 Walkthrough: Specifying Binary Search and Its Proof Obligations in Dafny

Let us apply Floyd-Hoare logic and weakest preconditions to Joshua Bloch's binary search bug from Section 1.1. Tools such as <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong>SPARK</strong>, and <strong>Verus</strong> can generate and check proof obligations, but the arithmetic model, supported solver theories, annotations, and degree of automation depend on the tool and configuration. The example below is an explicit signed 32-bit safety model, not a claim that every tool inserts or automatically discharges this obligation.

For the buggy statement `mid := (low + high) / 2`, suppose we require the signed 32-bit addition to preserve the corresponding mathematical sum, where $\text{MAX\_INT} = 2^{31} - 1$. Under the inclusive-loop bounds shown in Section 1.1, one resulting no-overflow obligation is:

$$\text{VC}_{\text{overflow}} : \quad (0 \le \text{low} \le \text{high} < \text{len} \le \text{MAX\_INT}) \implies (\text{low} + \text{high} \le \text{MAX\_INT})$$

To test whether $\text{VC}_{\text{overflow}}$ is universally valid, a verifier can query an SMT solver for the satisfiability of its <strong>negation</strong> ($\neg \text{VC}_{\text{overflow}}$). For this illustrative model, the following values satisfy the negation and form a concrete <strong>counterexample</strong>; no solver run is claimed here:

$$\text{Counterexample}: \quad \text{len} = 1,600,000,000, \quad \text{low} = 1,200,000,000, \quad \text{high} = 1,200,000,001$$

This is a loop state satisfying $0 \le low < high < len$, with $\text{low} + \text{high} = 2,400,000,001 > 2,147,483,647$, so the mathematical sum cannot be represented as a signed 32-bit value. In Java, integer overflow wraps to a value represented by the low-order bits; the addition itself does not throw. Here the wrapped midpoint can become negative, and the subsequent array access can throw `ArrayIndexOutOfBoundsException` ([Java Language Specification, §4.2.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2.2)).

For binary search, computing the midpoint as `low + (high - low) / 2` avoids the `low + high` overflow under the usual range invariants. The following Dafny example gives the search specification and loop invariants. Dafny's `int` is an unbounded mathematical integer, so this example does not model Java's 32-bit arithmetic. To verify machine-integer overflow, use a bit-vector type such as `bv32` or explicit range constraints. This snippet was reviewed statically and was not run through Dafny here:

```dafny
// Dafny binary-search specification example (Dafny int is mathematical)
method BinarySearch(a: array<int>, key: int) returns (index: int)
  // Precondition P: The array 'a' is sorted in non-decreasing order
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  // Postcondition Q1: If a non-negative index is returned, it points to 'key'
  ensures 0 <= index ==> index < a.Length && a[index] == key
  // Postcondition Q2: If a negative index is returned, 'key' does not exist anywhere in 'a'
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;

  while low < high
    // Loop Invariant I1: Search bounds always remain within valid array indices
    invariant 0 <= low <= high <= a.Length
    // Loop Invariant I2: 'key' is guaranteed not to exist outside the active interval [low, high)
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    // Ranking Function V (Termination Proof): The interval width strictly decreases every iteration
    decreases high - low
  {
    // Dafny int uses mathematical integer arithmetic.
    // Model machine overflow separately with bv32 or explicit bounds.
    var mid := low + (high - low) / 2;

    if a[mid] < key {
      low := mid + 1;
    } else if key < a[mid] {
      high := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```

The example illustrates proof obligations for the stated specification and Dafny’s mathematical-integer model; it was reviewed statically but not run through Dafny. The proof depends on the stated sortedness precondition and the implementation shown. The loop invariant is the conjunction:

$$I(\text{low}, \text{high}) \equiv (0 \le \text{low} \le \text{high} \le N) \land \left(\forall k \in [0, N),\; k \notin [\text{low}, \text{high}) \implies a[k] \neq \text{key}\right)$$

We can organize the obligations as follows:
1. <strong>Initialization</strong>: Before the loop, $\text{low}=0$ and $\text{high}=N$. The bounds invariant holds. The interval outside $[0,N)$ contains no array indices, so the exclusion invariant holds vacuously.
2. <strong>Search bounds and array safety</strong>: Inside the loop body, $I_1 \land (\text{low} < \text{high})$ holds. Because Dafny `int` is mathematical, fixed-width overflow does not arise in this example. Integer division gives $0 \le \lfloor(\text{high} - \text{low})/2\rfloor < \text{high} - \text{low}$, which implies:
     $$0 \le \text{low} \le \underbrace{\text{low} + \left\lfloor\frac{\text{high} - \text{low}}{2}\right\rfloor}_{\text{mid}} < \text{high} \le a.\text{Length}$$
     Thus the array access `a[mid]` satisfies $0 \le \text{mid} < a.\text{Length}$ in this model. Fixed-width behavior must be checked separately.
3. <strong>Invariant Preservation</strong>: When `a[mid] < key`, sorted order gives $a[k] < key$ for every $k \le \text{mid}$, so excluding those indices preserves the invariant. When `key < a[mid]`, sorted order gives $a[k] > key$ for every $k \ge \text{mid}$, so setting $high := mid$ and excluding that side also preserves it.
4. <strong>Guaranteed Termination</strong>: The ranking function $V = \text{high} - \text{low}$ is positive on loop entry ($\text{low} < \text{high} \implies V \ge 1$). Since $\text{low} \le \text{mid} < \text{high}$, the first branch sets $\text{low}' = \text{mid} + 1 > \text{low}$ (decreasing $V$ to $\text{high} - \text{mid} - 1 < V$), and the second branch sets $\text{high}' = \text{mid} < \text{high}$ (decreasing $V$ to $\text{mid} - \text{low} < V$). Thus the loop must terminate.
5. <strong>Postcondition at Exit</strong>: If the loop exits normally and returns `-1`, we have $I_1 \land I_2 \land \neg(\text{low} < \text{high})$. Combining $\text{low} \le \text{high}$ with $\text{low} \ge \text{high}$ forces $\text{low} = \text{high}$. The half-open interval $[\text{low}, \text{high})$ collapses to the empty set $\emptyset$! Substituting $[\text{low}, \text{high}) = \emptyset$ into $I_2$ yields $\forall i \in [0, N),\; a[i] \neq \text{key}$, which proves Postcondition $Q_2$.

### 2.5 Inside SMT Solvers (Z3, cvc5) and Symbolic Execution

Many program verifiers and symbolic-execution tools rely on <strong>SMT (Satisfiability Modulo Theories) solvers</strong>. For example, Dafny verifies programs through Boogie and Z3; KLEE has a solver chain that can be configured to use STP or Z3. <strong>Z3</strong> and <strong>cvc5</strong> are separate SMT solvers with their own supported theories and solving strategies ([Dafny verification documentation](https://dafny.org/dafny/VerificationOptimization/VerificationOptimization.html), [KLEE solver-chain documentation](https://klee-se.org/docs/solver-chain/), [Programming Z3](https://z3prover.github.io/papers/programmingz3), [cvc5 documentation](https://cvc5.github.io/docs/latest/)).

Whereas a Boolean SAT solver handles propositional formulas over variables $p_i \in \{\text{True}, \text{False}\}$, an SMT solver checks satisfiability for supported first-order <strong>background theories</strong>. Many practical solvers combine Boolean search with theory-specific reasoning in architectures described as <strong>DPLL(T)</strong> or <strong>CDCL(T)</strong>; the details vary by solver. Not every theory or formula is decidable by a practical solver, and a query may return `unknown` or time out:

- <strong>Theory of Equality with Uninterpreted Functions ($\mathcal{T}_{\text{EUF}}$)</strong>: Enforces congruence $x = y \implies f(x) = f(y)$ via the Congruence Closure graph algorithm.
- <strong>Theory of Linear Integer and Real Arithmetic ($\mathcal{T}_{\text{LIA}}, \mathcal{T}_{\text{LRA}}$)</strong>: Represents linear constraints over mathematical integers or real numbers; the solving procedures and supported fragments vary by solver.
- <strong>Theory of Fixed-Size Bit-Vectors ($\mathcal{T}_{\text{BV}}$)</strong>: Represents fixed-width operations such as 32-bit or 64-bit addition, shifts, XOR, and modular wrap-around. This can model machine-word behavior when the program's operations and width are encoded with matching bit-vector semantics.
- <strong>Theory of Arrays ($\mathcal{T}_{\text{A}}$)</strong>: Reasons about memory heaps and arrays using McCarthy's Read-over-Write axioms:
  $$\begin{aligned}
  i = j &\implies \text{select}(\text{store}(a, i, v), j) = v \\
  i \neq j &\implies \text{select}(\text{store}(a, i, v), j) = \text{select}(a, j)
  \end{aligned}$$

In <strong>symbolic execution</strong>, described by James C. King in 1976, an engine runs a program with symbolic values such as $\alpha, \beta$ instead of choosing one concrete input ([King, “Symbolic Execution and Program Testing”](https://doi.org/10.1145/360248.360252)). At a branch `if (cond)`, an engine can explore states constrained by `cond` and by $\neg\text{cond}$, adding each condition to that state's <strong>path condition ($\text{PC}$)</strong>. It may query a configured constraint solver to discard infeasible paths; a satisfying model can provide a concrete test input for an explored path. KLEE, for instance, supports a configurable solver backend rather than requiring Z3 for every query ([KLEE overview](https://github.com/klee/klee/blob/master/docs/overview)). Path growth and resource limits mean symbolic execution does not guarantee that every path will be explored.

---

## 3. Pillar 2: Model Checking and Temporal Logic — Exhaustive Exploration of Concurrent and Distributed Systems

### 3.1 Reactive Systems and Kripke Structures

Floyd-Hoare logic is commonly used to specify how a computation transforms an initial state and what must hold when it terminates. Many operating-system protocols, cache-coherency protocols, and distributed services are instead <strong>concurrent, nondeterministic, reactive systems</strong>: they interact over time, and their correctness depends on possible state-transition sequences and thread or message interleavings.

Temporal model checking grew from independent work by <strong>Edmund M. Clarke</strong> and <strong>E. Allen Emerson</strong> in 1981, and by <strong>Jean-Pierre Queille</strong> and <strong>Joseph Sifakis</strong> in 1982. Clarke, Emerson, and Sifakis shared the 2007 Turing Award for their roles in developing model checking. <strong>Leslie Lamport</strong> developed the <strong>Temporal Logic of Actions (TLA+)</strong>; the 2013 Turing Award recognized his contributions to distributed and concurrent systems ([Clarke and Lerda, 2007](https://www.cs.cmu.edu/~flerda/publications/clarke07model.pdf), [ACM award announcement](https://www.acm.org/binaries/content/assets/press_releases/turing-award-13b.pdf)).

In finite-state model checking, a concurrent hardware or software design is represented by a finite <strong>Kripke structure</strong> $M$ (or by a finite abstraction of the design). A result applies to the encoded states, transitions, and assumptions; it does not establish properties of behavior omitted from that model:

$$M = (S, S_0, R, L)$$

where:
- $S$ is a (typically finite) set of all possible system states,
- $S_0 \subseteq S$ is the set of initial states,
- $R \subseteq S \times S$ is a <strong>total transition relation</strong> ($\forall s \in S,\, \exists s' \in S \text{ such that } (s, s') \in R$; under the infinite-path convention used here; a deadlocked or halting state can be completed with a self-loop $(s, s) \in R$), and
- $L : S \to 2^{AP}$ is a labeling function mapping each state $s$ to the set of <strong>Atomic Propositions ($AP$)</strong> that hold true in $s$.

An infinite execution path (trace) starting from $s_0 \in S_0$ is an infinite sequence of states $\pi = s_0, s_1, s_2, \dots$ such that $(s_i, s_{i+1}) \in R$ for all $i \ge 0$.

### 3.2 Temporal Logic (LTL and CTL): Specifying Safety and Liveness

In 1977, <strong>Amir Pnueli</strong> (1996 Turing Award) proposed using <strong>Temporal Logic</strong> to specify properties of reactive systems over time without explicitly introducing clock variables ([“The Temporal Logic of Programs”](https://doi.org/10.1109/SFCS.1977.32)). Two major temporal logics used in formal verification are <strong>Linear Temporal Logic (LTL)</strong>, which reasons over individual linear execution paths $\pi$, and <strong>Computation Tree Logic (CTL)</strong>, which reasons over the branching tree of possible futures starting from a state.

Both logics employ four fundamental <strong>Temporal Operators</strong>:
- <strong>$\mathbf{X}\, \varphi$ (Next)</strong>: $\varphi$ holds in the very next state $s_1$ of the path.
- <strong>$\mathbf{G}\, \varphi$ or $\square\, \varphi$ (Globally / Always)</strong>: $\varphi$ holds in *every* state $s_i$ ($i \ge 0$) along the path forever.
- <strong>$\mathbf{F}\, \varphi$ or $\lozenge\, \varphi$ (Finally / Eventually)</strong>: $\varphi$ holds in *at least one* future state $s_i$ ($i \ge 0$) along the path. Note the duality: $\mathbf{F}\,\varphi \equiv \neg \mathbf{G}\,\neg \varphi$.
- <strong>$\varphi \,\mathbf{U}\, \psi$ (Until)</strong>: $\psi$ eventually holds at some state $s_k$ ($k \ge 0$), and $\varphi$ holds at every preceding state $s_0, s_1, \dots, s_{k-1}$.

In <strong>CTL</strong>, every temporal operator is immediately preceded by a <strong>Path Quantifier</strong>: either <strong>$\mathbf{A}$ (For All paths)</strong> or <strong>$\mathbf{E}$ (There Exists a path)</strong> branching from the current state (producing operators like $\mathbf{AG}, \mathbf{EG}, \mathbf{AF}, \mathbf{EF}, \mathbf{AU}, \mathbf{EU}$).

A classic result by [Bowen Alpern and Fred B. Schneider](https://www.cs.cornell.edu/fbs/publications/DefLiveness.pdf) shows that every property over infinite execution sequences can be expressed as the intersection of a safety property and a liveness property:

#### 1. Safety Properties ("Nothing bad ever happens")

For a mutual exclusion protocol between two processes $P_1$ and $P_2$, the requirement that both processes never occupy their critical sections ($\text{crit}_1$ and $\text{crit}_2$) simultaneously is a safety property:

$$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$

Any violation of a safety property occurs at a specific point in time and is therefore witnessed by a <strong>finite counterexample prefix</strong> $s_0 \to s_1 \to \dots \to s_k$.

#### 2. Liveness Properties ("Something good eventually happens")

A trivial system that permanently blocks all processes from ever entering the critical section satisfies safety ($\mathbf{G}\,\neg(\text{crit}_1 \land \text{crit}_2)$), yet is completely useless! We must also specify <strong>Liveness</strong> (such as Starvation Freedom): whenever process 1 requests access ($\text{req}_1$), it will *eventually* be granted access to its critical section ($\text{crit}_1$):

$$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

This formula states a progress requirement; it does not by itself guarantee that an implementation makes progress. If progress depends on scheduling, state the fairness assumptions for the relevant actions. Without them, the model may allow an enabled process to be postponed forever.

Furthermore, CTL can express branching-time resettable properties that LTL cannot express, such as *"From every reachable state in the system, there always exists at least one viable recovery path back to the `reset` state"*:

$$\text{CTL}: \quad \mathbf{AG}\, (\mathbf{EF}\, \text{reset})$$

### 3.3 Automata-Theoretic Model Checking via Büchi Automata

How does an automata-theoretic LTL model checker such as Gerard Holzmann's <strong>SPIN</strong> algorithmically decide whether a Kripke structure $M$ satisfies an LTL formula $\varphi$ ($M \models \varphi$)?

In this automata-theoretic approach, illustrated by <strong><a href="https://spinroot.com/spin/Man/ltl.html">SPIN</a></strong>, the verifier translates the logical verification problem into a graph-theoretic emptiness check over <strong>Büchi automata</strong>—finite-state automata over infinite words ($\omega$-automata). A Büchi automaton accepts an input trace exactly when it has a run on that trace that visits its accepting-state set $F$ <strong>infinitely often</strong>:

1. Negate the specification $\varphi$ to obtain $\neg \varphi$ (describing all *bad* infinite executions that violate the specification).
2. Construct a Büchi automaton $A_{\neg \varphi}$ that accepts precisely the infinite traces satisfying $\neg \varphi$.
3. Construct the <strong>synchronous product automaton</strong> $M \times A_{\neg \varphi}$, whose infinite paths correspond to executions of the system $M$ that simultaneously violate $\varphi$.
4. Check whether the language of the product automaton is empty:

$$\mathcal{L}(M) \subseteq \mathcal{L}(\varphi) \iff \mathcal{L}(M) \cap \mathcal{L}(\neg \varphi) = \emptyset \iff \mathcal{L}(M \times A_{\neg \varphi}) = \emptyset$$

In a finite graph, an accepting run exists exactly when the product has a reachable cycle that can visit an accepting state $f \in F$ infinitely often. This gives a <strong>lasso-shaped path</strong>: a finite stem from an initial product state to the cycle, followed by the cycle repeated indefinitely. Using algorithms such as Tarjan's Strongly Connected Components (SCC) algorithm or Nested Depth-First Search (NDFS), a model checker can search the product in time linear in its size, which is exponential in $|\varphi|$ for the standard LTL-to-Büchi construction. If such a lasso exists, the checker reports a counterexample trace in the model; whether that trace can be reproduced in an implementation depends on how faithfully the model represents it.

### 3.4 Taming the State Explosion Problem: BDDs, BMC, and IC3 / PDR

Model checking faces a formidable adversary: the <strong>State Explosion Problem</strong>. If a concurrent system comprises $n$ threads, each with $k$ local control states, plus $m$ 32-bit variables, an upper bound on the number of global configurations, if those choices are independent and unconstrained, is:

$$|S| = k^n \times 2^{32m}$$

The number of possible states in a circuit or protocol can grow rapidly as components and their interactions are combined. Explicit-state enumeration then becomes limited by memory and run time.

Several complementary techniques can mitigate state-space growth, although none removes the problem in general:

1. <strong>Symbolic Model Checking with Binary Decision Diagrams (BDDs)</strong>:
<a href="https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf">Bryant’s 1986 paper</a> describes graph-based representations and algorithms for Boolean functions that underpin widely used ordered BDDs. Symbolic model checking can represent a set of states $X \subseteq \{0, 1\}^n$ with its characteristic Boolean function $\chi_X(\vec{v})$ and the transition relation $R$ with $\chi_R(\vec{v}, \vec{v}')$, rather than storing each state individually. BDD operations can then compute reachability fixpoints over represented sets without visiting each state separately. How compact that representation is depends strongly on the model and variable ordering; BDDs can also grow very large, so there is no general state-count limit or performance guarantee.
2. <strong><a href="https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf">Bounded Model Checking (BMC — Biere, Cimatti, Clarke, Fujita, and Zhu 1999)</a></strong>:
   BMC unrolls the transition relation $R$ for a chosen bound $k$ and encodes whether a path of that length reaches a bad state as a SAT/SMT formula (the displayed formula checks the bad predicate at step $k$):
   $$\text{BMC}_k \equiv I(s_0) \land \bigwedge_{i=0}^{k-1} R(s_i, s_{i+1}) \land \text{Bad}(s_k)$$
   A satisfying assignment gives a counterexample path of length $k$. An unsatisfiable result rules out only the encoded traces; it proves the unbounded safety property only when a completeness bound or another proof argument is established. The useful bound and solver performance depend on the model and encoding.
3. <strong><a href="https://theory.stanford.edu/~arbrad/papers/IC3.pdf">IC3 / Property Directed Reachability (PDR)</a></strong> (Bradley 2011):
   For safety checking, IC3 incrementally builds over-approximating frames $F_0, F_1, \dots, F_k$ and uses SAT queries to learn inductive clauses. It returns a counterexample trace or an inductive strengthening that proves the modeled safety property. It is one of several approaches; effectiveness depends on the model and property.

### 3.5 A 35-Step Counterexample in DynamoDB Model Checking

The AWS authors’ manuscript is dated September 29, 2014. Their article, *"How Amazon Web Services Uses Formal Methods,"* appeared in the April 2015 issue of *Communications of the ACM*, according to [Amazon Science’s publication record](https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods).

The AWS authors describe using Leslie Lamport's <strong>TLA+ (and PlusCal)</strong> with the <strong>TLC model checker</strong> during the design of distributed systems, including work related to <strong>Amazon S3</strong>, <strong>DynamoDB</strong>, <strong>EBS</strong>, and internal distributed lock managers. They report using these models before implementing the corresponding production code.

For the DynamoDB replication and fault-tolerance algorithm, the [AWS paper](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) reports a bug that could lead to data loss; the shortest counterexample trace had 35 high-level steps. This is a trace in the model, under its assumptions, and does not imply that all production behavior was modeled or that testing could not find the bug.

---

## 4. Pillar 3: Abstract Interpretation and the Lesson of the Ariane 5 Rocket Disaster

### 4.1 June 4, 1996: What Happened on Ariane 5 Flight 501

How can static analysis check selected run-time safety properties in large C or Ada programs without enumerating every execution? Abstract interpretation is one approach: when the program model and analysis are adequate and the analysis is sound, it can establish the properties it supports; it does not by itself guarantee the absence of every possible crash.

A well-known software-related launch failure occurred on <strong>June 4, 1996</strong>, during the maiden flight (<strong>Flight 501</strong>) of the European Space Agency's <strong>Ariane 5</strong> expendable launch system from Kourou, French Guiana.

According to the inquiry board, guidance and attitude information was lost about 37 seconds after main-engine ignition (around 30 seconds after lift-off), and the launcher disintegrated at H0+39 seconds under aerodynamic forces. Its four Cluster satellites were also lost.

The inquiry report describes the following chain of technical events:

1. The Ariane 5's dual <strong>Inertial Reference Systems (SRI 1 and SRI 2)</strong> reused a legacy Ada software module directly from its predecessor, the <strong>Ariane 4</strong>.
2. In the horizontal alignment routine, Ada code converted a 64-bit floating-point value named `BH` (*Horizontal Bias*), related to the horizontal velocity sensed by the platform, into a <strong>16-bit signed integer</strong> (range $-32,768$ to $+32,767$).
3. The inquiry report says this conversion was not protected against an operand error, unlike several comparable conversions. The values this variable could take while the alignment routine remained active after lift-off had not been adequately analyzed.
4. Ariane 5's early trajectory differed from Ariane 4's and produced higher horizontal velocity values. The internal `BH` value therefore exceeded the representable range of the 16-bit signed integer.
5. The conversion raised an <strong>Operand Error</strong>; because this conversion was not protected against that error, the resulting software exception caused the SRI computer to declare a failure and shut down.
6. The inquiry board reports that the standby SRI failed at H0+36.7 seconds and the active SRI, running identical software, failed for the same reason about 50 milliseconds later.
7. The active SRI then transmitted diagnostic information on the bus. The On-Board Computer (OBC) misinterpreted it as flight data and used it to calculate a correction for an attitude deviation that had not occurred. It commanded large nozzle movements, and the resulting rapid attitude change led to the launcher's breakup.

The alignment function that triggered the overflow was no longer needed after lift-off. An inherited Ariane 4 requirement kept it active for 50 seconds after the SRIs entered Flight Mode; on Ariane 5, that meant it continued running for about 40 seconds after lift-off.

The event sequence and technical findings are documented in the <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">original Ariane 501 Inquiry Board report (English PDF)</a>.

### 4.2 Patrick & Radhia Cousot's Abstract Interpretation (1977) and Galois Connections

The theory of <strong>Abstract Interpretation</strong>, introduced by French computer scientists <strong>Patrick Cousot</strong> and <strong>Radhia Cousot</strong> in a 1977 POPL paper, predates the Ariane 5 accident. It provides a mathematical basis for static analyses that soundly over-approximate program behavior and can establish selected run-time safety properties when the program model and assumptions are adequate. The theory alone does not show that a particular analyzer would have found the Ariane 5 failure.

Instead of tracking each concrete program state, an analyzer works over an <strong>Abstract Domain</strong> such as intervals, octagons, or convex polyhedra. Its result must include every state reachable in the modeled program, though it may also include unreachable states.

A <strong>Galois Connection</strong> relates the concrete state-set domain to an abstract domain:

$$((\mathcal{P}(\Sigma), \subseteq), (\mathcal{A}, \sqsubseteq^{\#}), \alpha, \gamma)$$

Here, $\Sigma$ is the set of concrete program states; $\mathcal{P}(\Sigma)$ is ordered by set inclusion; $\alpha$ maps a set of concrete states to its most precise representation in $\mathcal{A}$; and $\gamma$ maps an abstract element back to the concrete states it represents. The connection is characterized by:

$$\forall S \subseteq \Sigma,\; \forall a^{\#} \in \mathcal{A}: \qquad \alpha(S) \sqsubseteq^{\#} a^{\#} \iff S \subseteq \gamma(a^{\#})$$

Taking $a^{\#} = \alpha(S)$ gives the basic over-approximation property:

$$S \subseteq \gamma(\alpha(S))$$

The abstraction may lose precision by including extra states, but it cannot discard any state in $S$.

To describe reachability, let $S_0$ be the initial states and let $\operatorname{Post}(S)$ be the states reachable in one transition from a set $S$. Define the monotone concrete transformer $F(S) = S_0 \cup \operatorname{Post}(S)$. Its least fixpoint is the set of all reachable states, $\mathcal{R}_{\mathrm{exact}} = \operatorname{lfp} F$. An abstract transformer $F^{\#} : \mathcal{A} \to \mathcal{A}$ is sound when each concrete step is included in its abstract result:

$$\forall a^{\#} \in \mathcal{A}: \qquad F(\gamma(a^{\#})) \subseteq \gamma(F^{\#}(a^{\#}))$$

If an abstract result $a^{\#}$ contains the initial states and is a post-fixpoint, then it contains every reachable state:

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\mathrm{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

Widening can help an analyzer find such a sound post-fixpoint in finite time. The result need not be the least abstract fixpoint, and its precision depends on the domain, widening strategy, and analysis configuration. [Cousot and Cousot's overview of abstract interpretation](https://www.di.ens.fr/~cousot/publications.www/CousotCousotMauborgne-JACM-59-6-32p-2012.pdf)

If $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, where $\mathcal{B}$ is the set of modeled bad states, the analysis establishes that no such state is reachable under the modeled semantics and assumptions. This does not rule out errors outside that model.

```mermaid
flowchart TD
    subgraph Concrete["Concrete state sets P(Σ)"]
        Init["Initial states S₀"] --> Reach["Reachable states R = lfp F"]
        Reach --> Bad["Check R ∩ Bad = ∅"]
    end
    subgraph Abstract["Abstract domain A"]
        A["Abstract result a#"]
        Sound["Sound post-fixpoint: F#(a#) ⊑# a#"]
        A --> Sound
    end
    Init -. "S₀ ⊆ γ(a#)" .-> A
    Sound -. "R ⊆ γ(a#)" .-> Reach
```

### 4.3 Numerical Abstract Domains (Intervals, Octagons, Polyhedra) and Widening ($\nabla$)

The choice of abstract domain $\mathcal{A}$ governs the balance between <strong>precision</strong> (how much it can reduce false alarms) and <strong>analysis cost</strong>, which varies with the program, implementation, and configuration.

#### 1. The Interval Domain (Cousot & Cousot, 1976)

The interval domain tracks each variable $x_i$ independently as a closed interval $[l_i, u_i]$, where $l_i, u_i \in \mathbb{Z} \cup \{-\infty, +\infty\}$. For the concrete set $S = \{1, 5, 6, 10\}$, its most precise interval abstraction fills the gaps:

$$\alpha(S) = [1, 10], \qquad \gamma([1, 10]) = \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$$

The abstract arithmetic operations on intervals include:

$$\begin{aligned}
[a, b] +^\# [c, d] &= [a + c,\; b + d] \\
[a, b] -^\# [c, d] &= [a - d,\; b - c] \\
[a, b] \times^\# [c, d] &= [\min(ac, ad, bc, bd),\; \max(ac, ad, bc, bd)]
\end{aligned}$$

For multiplication, finite endpoints use ordinary multiplication; infinite endpoints follow sign rules, with $0 \times (+\infty) = 0 \times (-\infty) = 0$ ([Miné's interval-arithmetic lecture notes](https://www.di.ens.fr/~rival/semverif-2014/sem-10-ia.pdf)).

Interval analysis tracks bounds for each variable and can report when a computed range exceeds the safe range of a machine integer type. Establishing bounds for a specific Ariane 5 input requires an analysis configured with the implementation, input range, and numerical model. No measured Ariane 5 analysis result or run time is claimed here.

#### 2. Widening ($\nabla$) for Finite Convergence

Consider a loop that increments an integer from 0 to 1,000,000:

```c
int main(void) {
    int x = 0;
    while (x < 1000000) {
        x = x + 1;
    }
    return 0;
}
```

Naive interval iteration gives $I_0 = [0, 0]$, then $I_1 = [0, 0] \sqcup^\# [1, 1] = [0, 1]$, followed by $I_2 = [0, 2]$, and continues to grow. Reaching a stable interval by iteration alone can take many steps. The widening operator extrapolates growing bounds directly to $\pm\infty$ so an analysis can reach a sound post-fixpoint in finitely many steps:

$$[a, b] \nabla [c, d] = \Big[\text{if } c < a \text{ then } -\infty \text{ else } a, \quad \text{if } d > b \text{ then } +\infty \text{ else } b\Big]$$

A narrowing strategy may recover a tighter interval for this example. The result and number of iterations depend on the transfer functions, widening/narrowing choices, and iteration schedule; exactness or a fixed iteration count is not guaranteed in general.

#### 3. Relational Domains: Octagons and Convex Polyhedra

The interval domain is <em>non-relational</em>: it cannot retain relationships between variables. If $x \in [0, 10]$ and we execute `y := x; z := x - y;`, interval analysis records $x \in [0, 10]$ and $y \in [0, 10]$, then computes:

$$z \in [0, 10] -^\# [0, 10] = [-10, 10]$$

The analysis has lost the fact that $x = y$ and therefore that $z = 0$. Relational domains retain constraints between variables.

The <strong>Octagon domain</strong>, introduced by Antoine Miné, tracks two-variable constraints of the form:

$$\pm x_i \pm x_j \le c$$

These constraints can be stored in Difference Bound Matrices (DBMs). A standard closure operation uses the Floyd-Warshall shortest-path algorithm in $O(n^3)$ time for rational or real constraints; a high-precision integer treatment can have an $O(n^4)$ worst case. In the example above, the octagon domain retains $x = y$, so the transfer for `z := x - y` yields $z = 0$ ([Miné, *The Octagon Abstract Domain*](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf)).

The <strong>convex polyhedra domain</strong> (Cousot & Halbwachs, 1978) represents arbitrary linear inequalities over $n$ variables, such as $\sum_{i=1}^n a_i x_i \le c$. It can express rich linear relationships, but its worst-case cost can grow exponentially with dimension; the exact cost depends on the representation and operation ([Cousot & Halbwachs, 1978](https://doi.org/10.1016/j.entcs.2018.03.004)).

| Abstract Domain | Mathematical Constraint Form | Relational? | Illustrative operation cost ($n$ vars) | Primary Strength & Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| <strong>Sign Domain</strong> | $x > 0,\; x = 0,\; x < 0$ | Non-relational | $O(n)$ | Ultra-fast, very coarse precision |
| <strong>Interval Domain</strong> | $l_i \le x_i \le u_i$ | Non-relational | $O(n)$ | Fast range & overflow checking |
| <strong>Zone Domain (DBM)</strong> | $x_i - x_j \le c$ | 2-var difference | $O(n^3)$ | Timed automata & real-time clocks |
| <strong>Octagon Domain</strong> | $\pm x_i \pm x_j \le c$ | 2-var sum/diff | $O(n^3)$ closure for rational/real constraints; high-precision integer treatment can be $O(n^4)$ in the worst case | Pairwise relational bounds; between intervals and polyhedra |
| <strong>Convex Polyhedra</strong> | $\sum_{i=1}^n a_i x_i \le c$ | $n$-var linear | Worst case may grow exponentially | Rich linear relations; high cost |

### 4.4 Astrée in Avionics: A Documented Result on the Airbus A340

The Astrée static analyzer, developed by a team at ENS, is designed to prove the absence of specified C run-time errors in supported programs. In November 2003, Astrée automatically analyzed the 132,000-line primary fly-by-wire flight-control program of the Airbus A340 and proved the absence of run-time errors. The project reports an analysis time of 1 hour 20 minutes on a 2.8 GHz 32-bit PC with 300 MB of memory. This was also the first reported zero-false-alarm result for the tool on safety-critical reactive software. These claims concern run-time errors in the analyzed program and its modeling assumptions; they do not prove that the aircraft software has no defects of any kind. Astrée was extended to analyze flight-control code for the A380 series from 2004 onward. [Astrée project overview](https://www.astree.ens.fr/)

---

## 5. Interactive Theorem Proving: Coq / Rocq, Lean 4, Isabelle/HOL, and Verified Systems

### 5.1 The Curry-Howard Isomorphism: Propositions as Types, Proofs as Programs

To construct machine-checked proofs of formalized system properties—for example, that a compiler preserves behavior under a specified semantics or that an OS kernel enforces a stated isolation policy—developers use <strong>Interactive Theorem Provers (Proof Assistants)</strong> such as <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, and <strong>Isabelle/HOL</strong>.

Coq/Rocq's core language is the <strong>Calculus of Inductive Constructions (CIC)</strong>, while Lean 4's kernel checks a version of the <strong>Calculus of Constructions with inductive types</strong>. Both use dependent type theory, where the Curry-Howard correspondence represents propositions as types and proofs as terms (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">Rocq's CIC specification</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean 4's kernel specification</a>).

| Mathematical Logic Concept | Type Theory / Programming Concept |
| :--- | :--- |
| <strong>Proposition</strong> $P$ | <strong>Type</strong> $T$ |
| <strong>Proof</strong> $p$ of Proposition $P$ | <strong>Program / Term</strong> $t$ of Type $T$ ($t : T$) |
| Implication $P \implies Q$ | Function Type $P \to Q$ |
| Conjunction $P \land Q$ | Product / Pair Type $P \times Q$ |
| Universal Quantification $\forall x : A,\; P(x)$ | Dependent Function Type ($\Pi$-type) $\prod_{x:A} P(x)$ |
| Existential Quantification $\exists x : A,\; P(x)$ | Dependent Pair Type ($\Sigma$-type) $\sum_{x:A} P(x)$ |
| <strong>Checking that a mathematical proof is valid</strong> | <strong>Type-checking that program $t$ has type $P$</strong> |

<a href="https://rocq-prover.org/">Coq/Rocq</a> and <a href="https://lean-lang.org/doc/reference/latest/">Lean</a> use small trusted kernels to type-check proof terms produced by tactics and other tools. <a href="https://isabelle.in.tum.de/">Isabelle/HOL</a> follows an LCF-style architecture in which theorem values are constructed through trusted inference rules. These designs limit what must be trusted, but assurance still depends on the kernel or inference rules, logic, axioms, definitions, and admitted assumptions; checking a proof establishes only the formal statement.

### 5.2 CompCert and seL4: Verified Properties in Production-Scale Systems

Two well-known projects demonstrate that formal verification has been applied to substantial software systems:

1. <strong>CompCert — A C Compiler with a Machine-Checked Semantic-Preservation Proof (Xavier Leroy et al., INRIA)</strong>:
   Even if you verify your C source code, a bug in `gcc` or `clang` can silently miscompile your code into buggy machine assembly. <strong>Xavier Leroy</strong> and collaborators developed <strong>CompCert</strong> in Coq/Rocq, an optimizing compiler for a large, formally defined subset of C that targets several architectures. Its machine-checked <strong>semantic-preservation theorem</strong> states, at a high level, that when compilation succeeds, generated-code behaviors are included among the behaviors allowed by the formal source semantics. The result is scoped to CompCert C, the modeled source and target semantics, and the verified compiler implementation; it does not certify the entire toolchain or execution environment. [CompCert development](https://compcert.org/doc/), [user manual](https://compcert.org/man/manual001.html):
   $$\forall S, C.\; \text{Compile}(S) = \text{OK}(C) \implies \text{Behaviors}(C) \subseteq \text{Behaviors}(S)$$
   The 2011 Csmith study reported more than 325 previously unknown compiler bugs over a three-year testing effort. Among the compilers tested, the authors reported that Csmith could not find wrong-code errors in the then-current verified middle-end of CompCert. This is a result for the versions and components tested, not a general guarantee about every compiler component or build. [PLDI 2011 paper and materials](https://www.flux.utah.edu/paper/yang-pldi11/).
2. <strong>seL4 — A Verified OS Microkernel (Gerwin Klein et al., NICTA / UNSW, 2009)</strong>:
   The original <strong>Isabelle/HOL</strong> proof showed that the verified C implementation of seL4 conforms to its abstract specification. The kernel then comprised about 8,700 lines of C and 600 lines of assembly; the project reports that 7,500 lines of C were covered by that proof, with assembly and boot code outside its scope. The proof assumed the correctness of the compiler, assembly, boot code, and hardware. Later work added binary-correctness and security proofs for particular configurations and platforms; these results should not be generalized to every seL4 build. [seL4 proof statistics](https://trustworthy.systems/projects/OLD/l4.verified/numbers), [seL4 verification scope](https://sel4.org/Verification/proofs.html)

---

## 6. Comprehensive Comparison of the Four Pillars and the AI × Verification Frontier

| Verification Paradigm | Mathematical Foundation | Representative Tools | Automation Level | Flagship Industrial Applications | Core Strengths & Trade-offs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Deductive Verification</strong> | Floyd-Hoare Logic, Weakest Preconditions ($\text{wp}$), SMT Solvers | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong>, <strong>CVC5</strong> | Semi-automatic (users provide invariants; SMT proves verification conditions) | Cryptographic libraries, air traffic control (SPARK), <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (verified in Dafny)</a> and <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (proved Dafny model; differentially tested Rust implementation) | Can prove specified functional properties relative to a formal specification; the result depends on that specification and its assumptions, and often requires loop invariants. |
| <strong>2. Model Checking</strong> | Kripke Structures, Temporal Logic (LTL/CTL), Büchi Automata, BDDs, IC3 | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV / nuXmv</strong>, <strong>CBMC</strong>, <strong>Alloy</strong> | Automated exploration once a finite-state model and the property to check are specified (<a href="https://spinroot.com/spin/Man/Manual.html">SPIN manual</a>) | <strong>AWS S3 & DynamoDB</strong>, Paxos/Raft distributed protocols, CPU cache coherency | Can produce concrete counterexample traces in the analyzed model; whether they occur in an implementation depends on model correspondence, and state explosion remains a limit. |
| <strong>3. Abstract Interpretation</strong> | Complete Lattices, Galois Connections $(\alpha,\gamma)$, Widening $\nabla$ | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> (Meta), <strong>ikos</strong> (NASA) | Automated for supported analyses; alarms and assumptions still need review | <strong>Astrée on Airbus A340</strong> flight-control C; later A380 analysis; automotive and mobile software | Can analyze large programs for specified properties; sound over-approximation may produce alarms, and claims are limited to the modeled properties. |
| <strong>4. Interactive Theorem Proving</strong> | Coq/Rocq and Lean 4: Curry–Howard / dependent type theory<br>Isabelle/HOL: higher-order logic (HOL) / LCF-style inference | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Interactive (human proof construction with tactic automation) | <strong>CompCert</strong> C compiler, <strong>seL4</strong> OS microkernel, <a href="https://project-everest.github.io/record/">Project Everest TLS 1.3 record layer</a> | Can express broad classes of properties. Coq/Rocq and Lean use small trusted kernels to check proof terms; Isabelle/HOL follows an LCF-style architecture with trusted inference rules. Assurance is scoped to the formalized statement and assumptions; proof effort can be high. |

### Conclusion: The Era of AI-Assisted Formal Verification ("Vericoding")

Applying formal verification to large systems requires work to specify properties, construct proofs, and maintain them as software changes. AI tools can help propose candidate code or proofs, but their usefulness depends on the task and verification workflow.

The initial seL4 functional-correctness verification took about 20 person-years of proof effort, including research and reusable frameworks, tools, and libraries. The project reports about 25 person-years for the kernel’s design, documentation, implementation, and verification overall. These figures describe that project and are not a direct estimate for other software. [seL4 proof statistics](https://trustworthy.systems/projects/OLD/l4.verified/numbers), [original verification paper](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf). [2009 seL4 proof paper](https://trustworthy.systems/publications/nicta_full_text/3783.pdf)

LLMs can propose code, loop invariants, and proof tactics, but their output needs checking. Coq/Rocq and Lean use small trusted kernels to check proof terms; Isabelle/HOL follows an LCF-style architecture in which theorem values are constructed through trusted inference rules. Assurance depends on these trusted components, the logic, axioms, definitions, and formalized assumptions. SMT solvers and static analyzers may also return unknown results, time out, or report alarms; a successful result establishes only the encoded property under the stated assumptions. Combining AI assistance with these tools can reduce some proof-writing effort, but it does not remove the need to review specifications, assumptions, and the trusted computing base.

---

## References

1. <strong>Dijkstra, E. W.</strong> (1970). *Notes on Structured Programming*. T.H. Report 70-WSK-03, Technological University Eindhoven.
2. <strong>Dijkstra, E. W.</strong> (1975). "Guarded commands, nondeterminacy and formal derivation of programs". *Communications of the ACM*, 18(8), 453–457.
3. <strong>Floyd, R. W.</strong> (1967). "Assigning meanings to programs". *Proceedings of Symposia in Applied Mathematics*, Vol. 19, 19–32.
4. <strong>Hoare, C. A. R.</strong> (1969). "An axiomatic basis for computer programming". *Communications of the ACM*, 12(10), 576–580.
5. <strong>Clarke, E. M., Emerson, E. A., & Sistla, A. P.</strong> (1986). "Automatic verification of finite-state concurrent systems using temporal logic specifications". *ACM Transactions on Programming Languages and Systems (TOPLAS)*, 8(2), 244–263.
6. <strong>Cousot, P., & Cousot, R.</strong> (1977). "Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints". *Proceedings of the 4th ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages (POPL)*, 238–252.
7. <strong>Newcombe, C., Rath, T., Zhang, F., Munteanu, B., Brooker, M., & Deardeuff, M.</strong> (2015). "How Amazon Web Services uses formal methods". *Communications of the ACM*, 58(4), 66–73.
8. <strong>Leroy, X.</strong> (2009). "Formal verification of a realistic compiler". *Communications of the ACM*, 52(7), 107–115.
9. <strong>Klein, G., Elphinstone, K., Heiser, G., Andronick, J., Cock, D., Derrin, P., ... & Winwood, S.</strong> (2009). "seL4: formal verification of an OS kernel". *Proceedings of the ACM SIGOPS 22nd Symposium on Operating Systems Principles (SOSP)*, 207–220.
10. <strong>Yang, X., Chen, Y., Eide, E., & Regehr, J.</strong> (2011). "Finding and understanding bugs in C compilers". *Proceedings of the 32nd ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI)*, 283–294. doi:10.1145/1993498.1993532; [publication and paper](https://www.flux.utah.edu/paper/yang-pldi11/).
11. <strong>De Moura, L., & Bjørner, N.</strong> (2008). "Z3: An efficient SMT solver". *Tools and Algorithms for the Construction and Analysis of Systems (TACAS)*, Lecture Notes in Computer Science 4963, 337–340. [doi:10.1007/978-3-540-78800-3_24](https://doi.org/10.1007/978-3-540-78800-3_24).

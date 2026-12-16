---
title: "What Does It Truly Mean to Cut a Cake 'Fairly'? The Mathematics of Fair Division and Envy-Free Mechanisms"
date: 2026-10-14T01:00:00+09:00
draft: false
slug: "fair-division-cake-cutting-envy-free-proportionality-mathematics"
tags:
  - Mathematics
  - Game Theory
  - Decision Theory
  - Algorithms
  - Economics
categories:
  - Mathematics
image: "eyecatch.jpg"
math: true
---

Whenever siblings attempt to divide a birthday cake, heirs negotiate the liquidation of an estate, divorcing couples untangle communal property, or roommates allocate bedrooms and rent, human beings collide directly with the elusive concept of <strong>fairness</strong>.

From early childhood, the universal folklore solution passed down through generations is the venerable <strong>"Cut and Choose"</strong> (or "I cut, you choose") protocol. One person slices the cake into two pieces, striving with surgical precision to make them equal in value, and the second person gets first pick. Under this elegant rule, neither party can rationally complain: the cutter gets a piece they deem to be at least half, and the chooser picks the piece they prefer.

Yet, what happens when there are <strong>three or more participants</strong>?

What happens if the cake is heterogeneous—featuring chocolate frosting on one side, fresh strawberries in the middle, and matcha cream on the other—and the participants harbor wildly divergent, asymmetric tastes? If one person is allergic to strawberries while another craves chocolate above all else, slicing the cake into three equal geometric slabs by volume is practically guaranteed to cause outrage.

Is it mathematically possible to divide a heterogeneous resource among $n$ individuals with completely arbitrary, subjective preferences such that <strong>every single person believes they received a fair share, and not a single soul envies the portion assigned to anyone else</strong>?

This fascinating question lies at the core of <strong>Fair Division Theory</strong>, widely celebrated in mathematics and theoretical computer science as the <strong>"Cake-Cutting Problem"</strong>.

Formulated rigorously in the 1940s by Polish mathematician Hugo Steinhaus and his colleagues in Lwów, fair division has blossomed into a profound discipline uniting measure theory, topology (fixed-point theorems and Sperner's lemma), algorithmic game theory, and mechanism design. In 2016, computer scientists Haris Aziz and Simon Mackenzie achieved a historic breakthrough by inventing the first bounded, finite algorithm to achieve envy-free division for any arbitrary number of players—solving a problem that had baffled the mathematical community for over half a century.

This comprehensive treatise explores the formal measure-theoretic architecture of fairness, dissects why envy-freeness is vastly more demanding than proportionality, unpacks the brilliant Selfridge-Conway discrete protocol for three players, examines the topological mechanics of room and rent division via Sperner's lemma, navigates the challenge of chore division (allocating burdens rather than benefits), and surveys the cutting-edge frontier of indivisible goods and Nash social welfare.

---

## 1. The Measure-Theoretic Foundation of the Cake

To study fairness mathematically, we must first abstract both the physical object being divided and the internal, subjective psychology of the agents doing the dividing.

### 1.1 The Cake as a Continuous Metric Space

In the classical formulation, the cake is modeled as the unit interval:

$$
X = [0, 1]
$$

More generally, $X$ can represent any bounded, compact Borel-measurable subset of $d$-dimensional Euclidean space $\mathbb{R}^d$. A "slice" or "piece" of cake is a measurable subset $A \in \mathcal{B}(X)$, where $\mathcal{B}(X)$ denotes the Borel $\sigma$-algebra on $X$.

### 1.2 Valuation Measures: Quantifying Subjective Desirability

Suppose there are $n$ distinct agents, indexed by $i \in \{1, 2, \dots, n\}$.
Each agent $i$ possesses a private, subjective <strong>valuation measure</strong> $V_i: \mathcal{B}(X) \to [0, 1]$.

In standard fair division theory, each $V_i$ is assumed to satisfy four core measure-theoretic axioms:

1. <strong>Normalization</strong>:
   The value of the entire cake to agent $i$ is standardized to $1$, while the empty set holds zero value:
   $$
   V_i(X) = 1, \quad V_i(\emptyset) = 0
   $$
2. <strong>Non-Negativity</strong>:
   For any piece $A \subseteq X$, $V_i(A) \ge 0$. (The cake consists of desirable goods; burdens or chores carry negative valuations).
3. <strong>Countable Additivity</strong>:
   For any countable collection of pairwise disjoint pieces $\{A_k\}_{k=1}^\infty$ ($A_j \cap A_k = \emptyset$ for $j \neq k$):
   $$
   V_i\left(\bigcup_{k=1}^\infty A_k\right) = \sum_{k=1}^\infty V_i(A_k)
   $$
4. <strong>Non-Atomicity (Divisibility)</strong>:
   There are no indivisible "point masses" of value. For any piece $A$ with $V_i(A) > 0$ and any real scalar $\alpha \in [0, 1]$, there exists a sub-piece $B \subseteq A$ such that:
   $$
   V_i(B) = \alpha V_i(A)
   $$
   In the abstract model, this means a measurable subpiece exists for any target fraction of a piece. In the classical one-dimensional interval model, a nonatomic valuation has a continuous cumulative value, so a suitable cut point can achieve the target fraction.

### 1.3 Value Density Functions

Under the Radon-Nikodym theorem, if $V_i$ is absolutely continuous with respect to Lebesgue measure on $X$, there exists an integrable <strong>value density function</strong> $v_i: X \to \mathbb{R}_{\ge 0}$ such that:

$$
V_i(A) = \int_A v_i(x) \, dx, \quad \text{with} \quad \int_X v_i(x) \, dx = 1
$$

The key point is that <strong>agents need not agree on their valuations</strong>. Agent 1 may place $90\%$ of their valuation on the interval $[0, 0.2]$ (the chocolate topping) and virtually zero on the rest, while Agent 2 distributes their value uniformly across $[0.5, 1.0]$. Fairness tests use each agent's own valuation of the bundles and do not require utility levels to be compared across agents.

---

## 2. Four Notions of Fairness: Defining the Objective

An <strong>allocation</strong> is a partition of the cake $X$ into $n$ pairwise disjoint measurable pieces $(X_1, X_2, \dots, X_n)$ such that:

$$
\bigcup_{i=1}^n X_i = X \quad \text{and} \quad X_i \cap X_j = \emptyset \quad (\forall i \neq j)
$$

where piece $X_i$ is allocated to agent $i$. 

When is such an allocation "fair"? Mathematical literature formalizes four distinct, non-equivalent concepts of fairness:

| Fairness Criterion | Formal Definition | Intuitive Meaning | Context |
| :---: | :---: | :---: | :---: |
| <strong>Proportionality (PROP)</strong> | $\forall i, \quad V_i(X_i) \ge \frac{1}{n}$ | Every agent receives at least $1/n$ of the total value according to their own valuation | Classical procedures date to the 1940s ([Steinhaus, 1948](https://www.jstor.org/stable/1914289)). |
| <strong>Envy-Freeness (EF)</strong> | $\forall i, j, \quad V_i(X_i) \ge V_i(X_j)$ | No agent prefers another agent's assigned portion to their own | Constructing a complete envy-free allocation is a central, technically challenging topic in modern theory. |
| <strong>Equitability (EQ)</strong> | $\forall i, j, \quad V_i(X_i) = V_j(X_j)$ | All agents experience the exact same numerical subjective utility | Requires utility scales that can be compared across agents. |
| <strong>Pareto Efficiency (PE)</strong> | $\nexists X': [\forall i,\ V_i(X'_i) \ge V_i(X_i)] \land [\exists k,\ V_k(X'_k) > V_k(X_k)]$ | No feasible reallocation makes everyone at least as well off and someone strictly better off | A standard criterion in economics and optimization. |

### 2.1 Proportionality (Steinhaus, 1948)

The most foundational benchmark is proportionality: in a room of $n$ people, each individual is entitled to at least a $1/n$ share of the total pie according to their own subjective evaluation:

$$
V_i(X_i) \ge \frac{1}{n} \quad (\forall i \in \{1, \dots, n\})
$$

When $n = 2$, proportionality dictates $V_i(X_i) \ge 1/2$. Because the total valuation is $V_i(X_1) + V_i(X_2) = 1$, if $V_1(X_1) \ge 1/2$, it automatically follows that $V_1(X_2) \le 1/2$, which implies $V_1(X_1) \ge V_1(X_2)$. Thus, <strong>for two players, proportionality and envy-freeness are mathematically identical</strong>.

### 2.2 Envy-Freeness: The Gold Standard

For $n \ge 3$, proportionality and envy-freeness diverge sharply.

Consider an allocation among three agents—Alice ($A$), Bob ($B$), and Charlie ($C$). Suppose Alice evaluates the three assigned pieces as follows:
- Her own slice $X_A$: $V_A(X_A) = 0.35$
- Bob's slice $X_B$: $V_A(X_B) = 0.50$
- Charlie's slice $X_C$: $V_A(X_C) = 0.15$

Notice that $V_A(X_A) = 0.35 > 1/3 \approx 0.333$. <strong>The allocation is strictly proportional for Alice!</strong> She received more than her fair one-third share.

Yet Alice looks across the table at Bob's plate and sees a slice she values at $0.50$. She experiences bitter <strong>envy</strong>. She would gladly surrender her own piece to seize Bob's.

An allocation is defined as <strong>Envy-Free (EF)</strong> if and only if:

$$
\forall i, j \in \{1, \dots, n\}, \quad V_i(X_i) \ge V_i(X_j)
$$

Every envy-free allocation is automatically proportional. Summing over all $j$:

$$
n V_i(X_i) \ge \sum_{j=1}^n V_i(X_j) = V_i(X) = 1 \implies V_i(X_i) \ge \frac{1}{n}
$$

However, the converse is emphatically false. Envy-freeness is an inherently relational, pairwise constraint requiring $\binom{n}{2}$ simultaneous inequalities to hold across heterogeneous perspectives.

---
## 3. Two-Player Division: The Timeless "Cut and Choose"

Here we use the classical one-dimensional cake interval $[0,1]$, a special case of the more general measure model in Section 1.

For $n = 2$, the Cut and Choose protocol solves the problem in two elementary steps:

```mermaid
sequenceDiagram
    autonumber
    actor A as Player 1 (Cutter)
    actor B as Player 2 (Chooser)
    Note over A: Cuts at c so each piece is worth 1/2 to Player 1
    A->>B: Presents pieces X1 and X2
    Note over B: Evaluates both pieces under V2
    alt V2(X1) >= V2(X2)
        B->>B: Takes piece X1
        A->>A: Receives remaining piece X2
    else V2(X2) > V2(X1)
        B->>B: Takes piece X2
        A->>A: Receives remaining piece X1
    end
    Note over A,B: Both players receive at least one half, so envy is zero.
```

### 3.1 Step-by-Step Mechanics
1. <strong>The Cut</strong>: Player 1 (the Cutter) identifies a coordinate $c \in [0, 1]$ such that:
   $$
   V_1([0, c]) = V_1((c, 1]) = \frac{1}{2}
   $$
   By the Intermediate Value Theorem and non-atomicity of $V_1$, such a coordinate $c$ always exists.
2. <strong>The Choice</strong>: Player 2 (the Chooser) selects whichever piece has greater value under $V_2$:
   $$
   \text{Chooser picks } \arg\max_{k \in \{1, 2\}} V_2(X_k)
   $$
   Player 1 receives the unchosen piece.

### 3.2 The Chooser's Share Under Different Preferences

An equal-value cut gives the Cutter exactly $1/2$ of the total according to the Cutter's own measure. The Chooser selects the piece with greater value under the Chooser's measure and therefore receives at least $1/2$ by that measure; if preferences differ, the Chooser may receive more.

For example, if the Cutter values chocolate and vanilla halves equally while the Chooser values chocolate at $100%$ and vanilla at $0%$, the Chooser selects the chocolate half. The percentages are measured on different subjective scales, so this example does not define a combined or social surplus.

---

## 4. The Three-Player Breakthrough: The Selfridge-Conway Protocol

The three-player case requires more than a proportionality guarantee: it needs a protocol that also rules out envy.

Around 1960, mathematicians <strong>John Selfridge</strong> and <strong>John Horton Conway</strong> independently discovered an astonishing discrete protocol that guarantees envy-freeness for three players using at most five cuts.

```mermaid
flowchart TD
    Start([Three-player cake division]) --> Stage1Cut[P1 cuts A, B, C equally<br/>by V1]
    Stage1Cut --> Stage1Eval[P2 ranks the pieces by V2]
    Stage1Eval --> TrimDecision{Does P2 see a unique<br/>largest piece?}
    TrimDecision -- No (tie) --> DirectChoice[No trim:<br/>P3, P2, then P1 choose]
    TrimDecision -- Yes --> TrimCut[P2 trims the largest piece<br/>to tie for second;<br/>sets T aside]
    TrimCut --> MainAlloc[P3, P2, then P1 pick<br/>P2 takes A' if P3 passes]
    MainAlloc --> TrimmingsAlloc[Tout divides T into 3 equal parts<br/>Tin, P1, then Tout choose]
    DirectChoice --> End([Envy-free allocation])
    TrimmingsAlloc --> End
```

### 4.1 Stage 1: Main Cake Division and Trimming
Let the players be $P_1, P_2, P_3$.

1. <strong>Division by $P_1$</strong>: $P_1$ cuts the cake into three slices $A, B, C$ that are strictly equal under $V_1$:
   $$
   V_1(A) = V_1(B) = V_1(C) = \frac{1}{3}
   $$
2. <strong>Trimming by $P_2$</strong>: $P_2$ evaluates $A, B, C$ under $V_2$.
   - If two or three pieces tie for maximum value under $V_2$, no trimming is performed.
   - If one piece (say $A$) is strictly larger than the second largest, $P_2$ trims a slice $T$ off $A$ so that the remaining slice $A'$ ties with the second largest piece under $V_2$:
     $$
     V_2(A') = V_2(\text{second largest})
     $$
   The trimmings $T$ are set aside on a plate for Stage 2.
3. <strong>Allocation of the Main Pieces ($A', B, C$ after trimming; $A, B, C$ otherwise)</strong>:
   - <strong>$P_3$ chooses first</strong>, taking their favorite piece.
   - <strong>$P_2$ chooses second</strong>, with one mandatory rule: *If $P_3$ did not pick the trimmed slice $A'$, $P_2$ must take $A'$*.
   - <strong>$P_1$ receives the remaining slice</strong>.

#### Envy Audit for Stage 1:
- <strong>$P_3$</strong> chooses first, so no remaining main piece is preferable to their own.
- If $P_2$ initially sees at least two pieces tied for the maximum, at least one maximum piece remains after $P_3$ chooses, and $P_2$ can take it. If there was a unique maximum, trimming makes $A'$ tie with the second-largest piece; at least one of these tied pieces remains after $P_3$ chooses. Thus $P_2$ envies no one in either branch.
- <strong>$P_1$</strong> values the untrimmed pieces $B$ and $C$ at exactly $1/3$. When trimming occurs, $A'$ is worth at most $1/3$ to $P_1$ and is taken by $P_2$ or $P_3$, leaving $P_1$ an untrimmed piece. When no trimming occurs, all three pieces are worth exactly $1/3$ to $P_1$. Thus $P_1$ envies no one in either branch.

At the conclusion of Stage 1, the main cake is allocated with zero envy among all three players.

### 4.2 Stage 2: Dividing the Trimmings $T$
When trimming occurs, the residual trimmings $T$ must be allocated without destroying the envy-free main-piece allocation from Stage 1. If no trimming occurs, this second stage is skipped.

Identify the player who received the trimmed piece $A'$ in Stage 1 as <strong>$T_{\text{in}}$</strong> (this is either $P_2$ or $P_3$). Identify the other player among $\{P_2, P_3\}$ as <strong>$T_{\text{out}}$</strong>.

1. <strong>Division of $T$</strong>: $T_{\text{out}}$ cuts the trimmings $T$ into three equal pieces $T_1, T_2, T_3$ under their own valuation $V_{T_{\text{out}}}$.
2. <strong>Selection of $T$</strong>:
   - <strong>$T_{\text{in}}$ picks first</strong>.
   - <strong>$P_1$ picks second</strong>.
   - <strong>$T_{\text{out}}$ receives the remaining piece</strong>.

#### Why Does Stage 2 Produce Absolutely Zero Envy?
- <strong>$T_{\text{in}}$</strong> picked first from $T$, so they envy no one regarding the trimmings.
- <strong>$T_{\text{out}}$</strong> cut $T$ into three equal pieces and received one, so they envy no one regarding the trimmings.
- <strong>$P_1$</strong> chose before $T_{\text{out}}$, so $P_1$ does not envy $T_{\text{out}}$.
- <strong>Does $P_1$ envy $T_{\text{in}}$?</strong> This is the masterstroke of Conway and Selfridge!
  Recall that $T_{\text{in}}$ received the trimmed slice $A'$ in Stage 1. To $P_1$, the entire original slice $A$ (which consists of $A' \cup T$) was worth exactly $1/3$, identical to $P_1$'s own slice:
  $$
  V_1(A' \cup T) = V_1(A) = \frac{1}{3} = V_1(\text{P1's slice})
  $$
  Even if $T_{\text{in}}$ had been awarded the <strong>entirety</strong> of the trimmings $T$, $T_{\text{in}}$'s combined holdings would only equal $1/3$ in $P_1$'s eyes. Since $T_{\text{in}}$ received only a sub-fraction of $T$, $P_1$'s total valuation of $T_{\text{in}}$'s holdings is strictly less than or equal to $1/3$. Therefore, <strong>it is physically impossible for $P_1$ to envy $T_{\text{in}}$!</strong>

The Selfridge-Conway protocol stands as one of the most sublime algorithmic achievements in 20th-century discrete mathematics.

### Final check: from stage-wise guarantees to the complete allocation
In Stage 1, neither $T_{\text{in}}$ nor $T_{\text{out}}$ envies anyone’s main piece. In Stage 2, $T_{\text{in}}$ chooses a favorite trimming and $T_{\text{out}}$ receives one of three pieces equal under their own valuation, so neither envies another player’s trimming. Thus neither envies anyone’s combined bundle. $P_1$ does not envy $T_{\text{out}}$ in either stage: $P_1$’s main piece is at least as valuable as $T_{\text{out}}$’s to $P_1$, and $P_1$ chooses a trimming before $T_{\text{out}}$. For $T_{\text{in}}$, the equation above bounds the value of $A'$ plus the trimming received by $T_{\text{in}}$ by $1/3$ in $P_1$’s valuation, while $P_1$ already has an untrimmed main piece worth $1/3$. Therefore $P_1$ does not envy $T_{\text{in}}$ either, completing the envy-freeness check for the final bundles.



For a step-by-step description, see the [Florida International University procedure notes](https://faculty.fiu.edu/~rosentha/MGF1107/SelfCon.htm).

---

## 5. Arbitrary $n$: From the 2016 Breakthrough to 2026 Query Bounds

For more than three agents, query complexity becomes a central question: can the number of Robertson–Webb queries needed for an envy-free allocation be bounded in advance by a function of $n$ alone?

### 5.1 The Robertson-Webb Query Model

For the Robertson-Webb query model below, we use the classical one-dimensional cake interval $[0,1]$, a special case of the measurable valuation model in Section 1.

In computational complexity, cake-cutting algorithms are evaluated within the <strong>Robertson-Webb query model</strong>. Rather than possessing omniscient knowledge of continuous functions $V_i$, the protocol communicates with agents through two standard oracle queries:

1. <strong>$\text{Eval}_i(x, y)$</strong>: The protocol asks agent $i$: *"What is your valuation $V_i([x, y])$ for the interval between coordinate $x$ and coordinate $y$?"*
2. <strong>$\text{Cut}_i(x, \alpha)$</strong>: The protocol asks agent $i$: *"Starting at coordinate $x$, at what coordinate $y > x$ does the interval $[x, y]$ achieve value exactly $\alpha$ (i.e., $V_i([x, y]) = \alpha$)?"*

The complexity of an algorithm is measured by the total number of $\text{Cut}$ and $\text{Eval}$ queries executed.

### 5.2 The Brams-Taylor Protocol (1995)
In 1995, Steven Brams and Alan Taylor published the first finite envy-free cake-cutting protocol for arbitrary $n$.

Although it terminates on every valuation profile, for $n \ge 4$ its number of Robertson–Webb queries has no uniform worst-case bound as a function of $n$ alone; the query count can grow arbitrarily with the valuation profile.

### 5.3 Aziz–Mackenzie (2016) and Subsequent Improvements
A central open question was whether an envy-free protocol for arbitrary $n$ could have a worst-case query bound depending only on $n$.

In 2016, <strong>Haris Aziz</strong> and <strong>Simon Mackenzie</strong> stunned the international mathematical community by proving that the answer is <strong>YES</strong>.

They developed an algorithm that tracks intricate networks of "dominating players" across recursive trimming subroutines. Their upper bound on query complexity for $n$ players is:

$$
O\left(n^{n^{n^{n^{n^{n}}}}}\right)
$$

Although this six-level tower is astronomically large, it is a finite upper bound on the number of Robertson–Webb queries that depends on $n$ alone, not on the valuation profile. This is a query-complexity bound, not a running-time bound.


The version posted on December 1, 2026 (v13) also gives partial guarantees without running the full protocol: within at most $n^3(n^2)^n$ queries, it finds a proportional and envy-free partial allocation in which each agent receives at least $1/n$ of the total value of the cake. With the same query bound, it can find an envy-free partial allocation of connected pieces giving each agent at least $1/(3n)$ of the total value.


### 5.4 The 2026 frontier: a preprint reports $\Theta(n^3)$ deterministic queries

The 2016 tower bound was later improved to $n^{8n^2(1+o(1))}$ by Sokolov (2023), $n^{O(1)}2^n$ by Ye and Bai (2026), and $O(n^6\log n)$ by Aziz (November 2026) ([Sokolov](https://arxiv.org/abs/2306.03854), [Ye–Bai](https://arxiv.org/abs/2609.05191v2), [Aziz](https://arxiv.org/abs/2611.30002v1)). A collaborative preprint posted in December 2026 reports an $O(n^3)$ upper bound and a matching $\Omega(n^3)$ lower bound for deterministic Robertson–Webb queries for a complete, exactly envy-free allocation, giving $\Theta(n^3)$ deterministic query complexity ([preprint](https://hexagonmath.org/pdf/2612.00180v2)).

This very recent work is a preprint, not a peer-reviewed publication. Its contributors disclose that GPT-6.2 Astra developed most of the proofs; end-to-end formal verification of the upper bound is still in progress. These are query-complexity bounds, not bounds on actual running time.


---

See the original Aziz and Mackenzie (2016) paper: [paper](https://arxiv.org/abs/1604.03655).

## 6. Topological Fair Division: Sperner's Lemma and Rental Harmony

Fair division is not confined to cutting food. One practical application is <strong>Rental Harmony</strong>: dividing rooms and allocating rent among roommates so that no one envies another person's room-and-rent combination.

### 6.1 The Roommate Problem
Three friends share an apartment with total rent $\\$3{,}000$ and three bedrooms:
- Room 1: Master bedroom with private balcony and bath.
- Room 2: Medium room with decent window.
- Room 3: Small windowless box.

Roommates have different budgets and preferences: Alice wants luxury at any price; Bob is a frugal student who wants the lowest rent possible; Charlie is in between.

Can we set prices $(p_1, p_2, p_3)$ summing to $\\$3{,}000$ such that when each person chooses their favorite room at those prices, <strong>each person chooses a different room</strong>?

### 6.2 Francis Su's Theorem (1999)

Mathematician Francis Edward Su proved that such an envy-free price vector exists under mild assumptions: each tenant has an acceptable room at every rent division, each tenant prefers a free room (one with zero rent) to every non-free room, and each preference set is closed under limits. These are conditions of the <strong>Rental Harmony Theorem</strong>, proved using <strong>Sperner's Lemma</strong> ([Su's paper](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf)). The result does not hold for completely unrestricted preferences.

```mermaid
flowchart TD
    Simplex["Rent simplex Δ<br/>p1 + p2 + p3 = R"] --> Triangulation["Subdivide into<br/>small triangles"]
    Triangulation --> Owners["Assign tenants as owners<br/>to triangulation vertices"]
    Owners --> Coloring["Ask each owner and label<br/>the vertex by the chosen room"]
    Coloring --> Boundary["Free-room assumption<br/>constrains boundary labels"]
    Boundary --> Scarf["Dual Sperner (Scarf) lemma<br/>gives a fully labelled simplex"]
    Scarf --> Convergence["Refine the mesh; use compactness<br/>and closed preferences"]
    Convergence --> EnvyFreePrices["At the limit, tenants can choose<br/>different rooms at one rent vector"]
```

### 6.3 The Logic of Sperner's Lemma
Consider the simplex $\Delta = \{(p_1, p_2, p_3) \mid p_1 + p_2 + p_3 = 3000, p_k \ge 0\}$.
For each sufficiently fine barycentric subdivision, assign tenants as owners to the vertices so every small simplex has all tenant labels. At each vertex, ask its owner which room they choose at those rents, and label the vertex with that room. The free-room assumption constrains labels on the boundary.

This is not the ordinary Sperner labeling used in the earlier cake-cutting example. Su applies a dual Sperner argument, also called the Scarf lemma, to obtain a small simplex carrying all room labels.

As the mesh tends to zero, compactness gives a convergent subsequence of these simplices. Closed preference sets then imply that at the limiting rent vector the tenants can choose different rooms. This yields an envy-free room-and-rent allocation.

Francis Su and Elisha Peterson developed the Fair Division Calculator, a Java applet for envy-free divisions of goods, burdens, or rent. Su’s project page explains that The original applet no longer works in current browsers; the page links to a later New York Times interactive version and a related article ([Su’s project page](https://math.hmc.edu/su/projects/)).

---

## 7. Chore Division: Allocating the Burdens

What if the resource to be divided is undesirable?
- Splitting house cleaning tasks
- Allocating national debt among breakaway states
- Siting municipal landfills or hazardous waste repositories

This is the domain of <strong>Chore Division</strong>.

Mathematically, valuations are non-positive: $V_i(A) \le 0$, or expressed as a cost function $C_i(A) = -V_i(A) \ge 0$.

In chore division:
- <strong>Proportionality</strong> means $C_i(X_i) \le \frac{1}{n} C_i(X)$.
- <strong>Envy-Freeness</strong> means $C_i(X_i) \le C_i(X_j)$ (no agent believes another agent has an easier job).

These guarantees assume that each person's cost is additive across disjoint bundles and that the cutter can split the chores into two bundles they value at exactly half of their total cost.

In two-player Cut and Choose for chores:
1. Cutter divides the chore list into two bundles they consider equal in burden ($50:50$).
2. Chooser picks the <strong>smaller (easier) burden</strong>.
3. Cutter is stuck with the remaining bundle.

By additivity, the Cutter bears exactly half of the total cost according to the Cutter’s measure, while the Chooser’s selected bundle costs at most half according to the Chooser’s own measure. Each therefore meets the proportional cost bound, and neither envies the other’s bundle. The Chooser may assess their own burden as much less than half, but that percentage is on a different subjective cost scale from the Cutter’s half. These fairness guarantees do not imply strategy-proofness; the cited IJCAI paper notes that Cut-and-Choose can be manipulated through valuation reports.

---


[IJCAI paper discussing fair chore division](https://ijcai.org/proceedings/2018/9)

## 8. Indivisible Goods and the Modern Frontier

When assets cannot be cut continuously without destroying their utility (e.g., houses, automobiles, jewelry, family heirlooms), strict envy-freeness can be impossible in some cases. If two heirs both value a single heirloom ring, the one who does not receive it will envy the one who does.

To solve this, theoretical computer science created relaxed fairness concepts:

### 8.1 EF1 and EFX
1. <strong>EF1 (Envy-Free up to One Good)</strong>:
   For every pair of agents $i,j$, there is <strong>at most one item</strong> whose removal from $j$'s bundle makes $i$ value their own bundle at least as much as the remainder. The item need not be the one $i$ values most:
   $$
   \forall i,j,\ \exists S \subseteq X_j,\ |S|\le 1 \quad \text{such that} \quad V_i(X_i) \ge V_i(X_j \setminus S)
   $$
   EF1 allocations exist under broad monotone valuation models and can be found using an envy-graph procedure. The 2004 result of Lipton et al. concerns approximate fairness and an algorithm for EF1; it does not establish that a general EF1-and-Pareto-optimal allocation can always be computed in polynomial time. For additive valuations, later work gives a pseudo-polynomial algorithm and a polynomial-time algorithm when values are bounded ([Barman et al.](https://arxiv.org/abs/1707.04731)).
2. <strong>EFX (Envy-Free up to Any Good)</strong>:
   For every good $g$ in $j$'s bundle that agent $i$ values positively, removing $g$ must eliminate $i$'s envy: $V_i(X_i) \ge V_i(X_j \setminus \{g\})$. Goods worth zero to $i$ are not tested in standard EFX; testing those too is the stronger EFX₀ variant. For nonnegative additive valuations, existence of a complete EFX allocation remains open in general for four or more agents. A complete EFX allocation is known to exist for three agents with additive valuations ([Chaudhury et al.](https://arxiv.org/abs/2002.05119)).

A 2026 preprint proves that a complete EFX₀ (the strong version that also tests removal of goods valued at zero) allocation exists for four agents with nonnegative additive valuations and at most nine goods. This is a bounded-size special case; it does not resolve the general problem for an arbitrary number of goods ([paper](https://arxiv.org/abs/2608.08590)).

A November 2026 preprint proves that, for nonnegative additive valuations, a complete α-EFX allocation exists for any finite number of agents and goods, with α≈0.647799, and gives a strongly polynomial-time algorithm. Its α-EFX definition also checks removal of goods that the comparing agent values at zero. This is an approximate guarantee; it does not prove that an exact EFX allocation exists. The paper reports that the existence theorem was formally verified in Lean 4.24 and that GPT-6.2 Astra was used to develop the proof ([preprint](https://arxiv.org/abs/2611.41829)).

### 8.2 Maximum Nash Welfare (MNW)
For nonnegative additive valuations, <strong>Maximum Nash Welfare</strong> selects an allocation maximizing the product of agents' utilities:

$$
\arg\max_{(X_1, \dots, X_n)} \prod_{i=1}^n V_i(X_i)
$$

If no allocation can give every agent positive utility, the standard MNW definition first maximizes the number of agents receiving positive utility, then maximizes the product for that group. The product argmax formula alone does not express this edge-case rule.

In their 2016 paper, Caragiannis, Kurokawa, Moulin, Procaccia, Shah, and Wang proved that <strong>every maximum-Nash-welfare allocation is both EF1 and Pareto optimal</strong> for additive valuations ([paper](https://eprints.gla.ac.uk/123283/)). This is an existence and fairness result, not a claim that exact maximization is computationally easy: maximizing Nash welfare for indivisible goods is NP-hard ([Cole and Gkatzelis](https://epubs.siam.org/doi/10.1137/15M1053682)), and approximation algorithms are studied.


## 9. Conclusion: What Fair-Division Theorems Guarantee

Fair-division theorems guarantee allocations that satisfy defined criteria, such as proportionality or envy-freeness, under stated valuation models and assumptions. They are not universal “algorithms of peace” that eliminate every disagreement.

When preferences differ, a protocol makes the valuation model and fairness objective explicit. The available method and its guarantees depend on conditions such as whether goods are divisible, whether valuations are additive, and how many agents participate.

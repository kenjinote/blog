---
title: "Dynamic Programming and the Bellman Equation"
slug: dynamic-programming-bellman-equation
description: "An introduction to subproblems in dynamic programming, the 0–1 knapsack recurrence, and Bellman equations. It makes capacity and stochastic-transition conditions explicit and distinguishes value iteration from Q-learning."
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## The idea of dynamic programming

Dynamic programming (DP) is a design method that represents a problem with states and subproblems, stores solved values, and reuses them. It can outperform brute force, but it is not automatically efficient for every problem. Runtime depends on the number of states, transitions per state, and the magnitudes of input values.

Optimal substructure and overlapping subproblems are common signs that DP may help. They are best treated as useful diagnostic properties, not as a universal, strict checklist for every DP formulation. Naive recursion for Fibonacci takes exponential time; memoization or iteration computes it in $O(n)$ time.

## History and the name

Richard Bellman studied multistage decision problems and developed dynamic programming in the early 1950s. In his later autobiography, he recalled choosing the name “dynamic programming” amid an environment hostile to mathematical research. This is an anecdote based on his recollection, not a claim that every detail has been independently established. Here “programming” means planning or optimization, not writing code.

## Memoization and tabulation

Top-down memoization starts from the requested state, recursively visits its dependencies, and caches each result. It may avoid computing unreachable states, but recursion depth and cache size matter.

Bottom-up tabulation fills a table in an order that computes dependencies first. It avoids recursive calls and makes the required states explicit. Memory can sometimes be reduced when each step needs only a small window of earlier values, but reconstructing a path or choices may require keeping the table.

## Example: 0–1 knapsack

Given items with weights $w_i$ and values $v_i$, maximize total value without exceeding capacity $W$. Each item can be selected at most once. Assume integer capacities, and let $D_i(c)$ be the best value using the first $i$ items with capacity at most $c$. The base case is $D_0(c)=0$.

If item $i$ does not fit, it cannot be selected. Otherwise, compare leaving it out with taking it:

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

The condition prevents an invalid negative-capacity lookup and ensures an item is not reused. Filling the full table takes $O(nW)$ time and $O(nW)$ space. Since runtime depends on the numeric value of $W$, not just its bit length, this is pseudo-polynomial time rather than polynomial in input length.

## Bellman equations

A Bellman equation splits optimal value into an immediate reward and the optimal value of the next state. For a discounted infinite-horizon problem with deterministic transition $f(s,a)$, under suitable boundedness assumptions, one form is:

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

Here $A(s)$ is the set of actions available in state $s$, $r$ is the immediate reward, and $\gamma$ discounts future rewards. Finite-horizon and terminal-state problems also need explicit boundary values and, often, a time index.

In a Markov decision process (MDP) with stochastic transitions, take an expectation over next states:

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

The Bellman expectation equation for a fixed policy $\pi$ uses an expectation over actions according to $\pi(a\mid s)$ instead of maximizing. The two equations answer different questions.

## Value iteration and Q-learning

For a finite discounted MDP with a known model, value iteration repeatedly applies the Bellman optimality operator. Q-learning is a model-free method that updates action values from sampled transitions $(s,a,r,s')$, without explicitly knowing the transition model. A common update is:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

Both connect to Bellman optimality, but they are not the same computation. Convergence depends on conditions such as adequate exploration and learning-rate schedules; large practical problems may also need function approximation and other techniques.

## Takeaway

DP defines states, specifies correct base cases and transitions, and reuses needed subproblems. Bellman equations express sequential decisions recursively through a value function. A correct equation must state its action set, transition model, horizon, rewards, and discounting assumptions.

## References

- [Bellman, Dynamic Programming (1952), and its history](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [University of Maryland: Dynamic Programming and the 0-1 Knapsack Problem](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [MIT OpenCourseWare: Dynamic Programming and Stochastic Control](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)

---
title: "Board Games and AI: Othello Rules, Strategy, and the 2023 Weak Solution"
description: "An overview of Othello rules, strategic ideas, and the 2023 proof that perfect play from the initial position results in a draw."
slug: "ai-othello"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Othello", "Reversi", "Artificial Intelligence"]
---

# Board Games and AI: Othello Rules, Strategy, and the 2023 Weak Solution

Othello, also known as Reversi, is a two-player board game played with black and white discs on an 8 × 8 board. When a move brackets the opponent's discs, the bracketed discs are flipped. The rules are simple, but choosing legal moves and calculating the endgame require strategy.

This article introduces the rules, estimates of the game's size, search-based Othello AI, and several strategic concepts. It concludes with the weak solution reported in a 2023 paper by Hiroki Takizawa: from the initial position, the game-theoretic value under perfect play by both sides is a draw.

## 1. Othello rules and game-tree complexity

Black moves first, followed by White, and the players alternate. A move must place a disc so that one or more opponent discs lie in a straight line between the new disc and another disc of the current player's color, with no empty squares between them. The bracketed opponent discs are flipped. A player cannot move where no discs would be flipped. If a player has no legal move, they pass. The game ends when the board is full or neither player has a legal move. The player with more discs at the end wins.

```mermaid
flowchart LR
    Start["Black turn"] --> Move["Place a disc"]
    Move --> Flip["Flip bracketed discs"]
    Flip --> Check{Legal move available?}
    Check -- Yes --> Next["Opponent's turn"]
    Check -- No --> Pass["Pass"]
    Pass --> Next
```

Estimates of the number of board arrangements and game continuations are used to describe a game's scale. They are not necessarily exact counts of reachable positions or actual game records.

In his 1994 doctoral thesis, L. V. Allis estimated Othello's state-space complexity at about $10^{28}$ and its game-tree complexity at about $10^{58}$.

$$
\text{Game-tree complexity} \approx 10^{58}
$$

Enumerating every possible branch at this scale is impractical. Practical programs use search pruning and position evaluation. These complexity estimates alone do not measure the performance of any particular search method.

## 2. Othello AI and its technical development

Research on Othello-playing programs dates back to the 1970s. Early programs relied mainly on the **minimax algorithm** and **alpha-beta pruning**, part of the broader family of [search algorithms](/p/search-algorithms-linear-binary-hash-table-principles/).

### Minimax and alpha-beta pruning

Minimax searches several moves ahead, assuming that each side chooses moves that maximize its own outcome. Alpha-beta pruning skips branches that cannot affect the final decision, reducing the amount of search required.

### The development of evaluation functions

An **evaluation function** assigns a numerical score to a position to estimate which side is better. Early programs used heuristics such as disc counts and the value of particular squares, including corners.

In the 1990s, machine-learning methods were used to adjust evaluation parameters automatically. Logistello, a program developed by Michael Buro, defeated then world champion Takeshi Murakami 6–0 in a six-game match in 1997. The result showed that leading Othello programs had surpassed human players in match play.

## 3. Strategic patterns in Othello

Othello strategy involves more than the number of discs. The value of corners, legal-move options, and the layout of empty squares depends on the position and the stage of the game.

### 1. Corners and stable discs

A disc placed in a corner cannot be flipped later. Such a disc is called a **stable disc**. Gaining a corner is often valuable, but the sequence required to take it and the rest of the position also matter.

### 2. Mobility

**Mobility** is the number of legal moves available in a position. Keeping one's own options open and reducing the opponent's options is a common midgame idea. Move count alone does not determine which side is better; endgame calculation and disc stability also matter.

### 3. Risky squares: X-squares and C-squares

The square diagonally adjacent to a corner is an **X-square**; a square next to a corner along an edge is a **C-square**. Moving there can give the opponent a chance to take the corner, so these moves need careful evaluation. Their risk depends on the surrounding position; they are not always forbidden.

### 4. Parity

In the endgame, **parity** refers to considering the odd or even number of empty squares in separate regions, along with whose turn it is. Having the last move in a region can be useful, but parity alone does not guarantee a final move or a win. Legal moves, connections between regions, and disc flips must also be calculated.

## 4. The 2023 result: a weak solution of Othello

For many years, researchers asked whether perfect play from the initial position would lead to a win for Black, a win for White, or a draw.

In 2023, Hiroki Takizawa's paper reported a **weak solution** of 8 × 8 Othello. It established that the game-theoretic value of the initial position is a draw under perfect play. The paper presents an optimal game record and a strategy that secures at least a draw when the opponent deviates. It states the result as a draw; it does not claim a specific final disc count of 32–32.

### How the proof was computed

The proof did not enumerate all $10^{58}$ possible records. The author improved an alpha-beta search configuration, used the Edax program to solve positions with 36 empty squares, and combined those results to prove the value of the initial position. The computation used a computer cluster. The paper attributes the smaller-than-previously-estimated number of positions needed for the proof to its search configuration.

### Categories of solved games

Game solving is often described using these categories:
- **Ultra-weak solution**: the game-theoretic value of the initial position is known, but no strategy to achieve it has been shown.
- **Weak solution**: strategies are shown for both players to achieve the game-theoretic value from the initial position.
- **Strong solution**: the value and optimal moves are known for every reachable position.

The paper reports a weak solution, not a strong solution of every reachable position. The author does not claim that the program always turns an opponent's mistake into a win. The paper places this result among major game-solving challenges following the weak solution of checkers in 2007.

## 5. AI and the future of board games

Knowing that perfect play from the initial Othello position leads to a draw does not remove the game's appeal. Human and computer players still make mistakes, so actual games and competitions remain meaningful.

The result shows how search algorithms and computing resources can be combined to prove an initial position's value and construct a strategy. [Search algorithms](/p/search-algorithms-linear-binary-hash-table-principles/) also have uses outside games, but techniques from solving Othello do not automatically transfer to drug discovery, logistics, or quantum computing. Each problem needs its own model and validation.

Mobility and parity are useful ways to reason about positions, but they do not by themselves explain a perfect line of play. The weak solution required explicit search and proof.

## 6. References

- [Hiroki Takizawa, “Othello is Solved” (2023)](https://arxiv.org/abs/2310.19387)
- [L. V. Allis, “Searching for Solutions in Games and Artificial Intelligence” (1994)](https://doi.org/10.26481/dis.19940923la)
- [Michael Buro, “The Othello Match of the Year: Takeshi Murakami vs. Logistello” (1997)](https://doi.org/10.3233/ICG-1997-20311)

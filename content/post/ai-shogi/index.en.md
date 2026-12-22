---
title: "Board Games and AI: Shogi Rules, Strategic Patterns, and the Evolution of Artificial Intelligence"
date: "2026-09-24T19:44:38+09:00"
lastmod: 2026-12-22T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Shogi", "Board Games", "Artificial Intelligence"]
slug: "ai-shogi"
---

# Board Games and AI: Shogi Rules, Strategic Patterns, and the Evolution of Artificial Intelligence

Shogi is a traditional Japanese board game whose depth and complexity have fascinated many people for centuries. It has also been an important benchmark in computer science, especially in artificial intelligence (AI), for many years. After chess was conquered by AI, shogi became the next major challenge.

This article explains the basic rules and strategic patterns of shogi, how shogi AI has evolved, and how it now influences the play of professional and amateur players.

## 1. Core Rules and Inherent Complexity: Why Shogi Defies Brute Force

Shogi is a finite, deterministic, zero-sum game of perfect information played by two players on a 9-by-9 board. The goal is to checkmate the opponent’s king (ōshō or gyokushō).

One feature that distinguishes shogi from chess-like games such as chess and xiangqi is the rule for captured pieces. A player can drop a captured piece back onto the board as one of their own. This rule causes the number of available choices to grow rapidly as the game progresses.

Two measures used to describe game complexity are state-space complexity and game-tree complexity. Estimates for shogi are:

$$
\text{State-Space Complexity} \approx 10^{71}
$$
$$
\text{Game-Tree Complexity} \approx 10^{226}
$$

For comparison, chess is estimated at about $10^{47}$ for state-space complexity and $10^{123}$ for game-tree complexity. The drop rule keeps the set of available choices large even late in a game, so positions do not narrow down as readily as they do in games where captured pieces leave play.

```mermaid
flowchart TD
    A["Initial State (9x9 Grid, 40 Pieces)"] --> B["Opening (Castle Building & Strategy)"]
    B --> C["Middle Game (Clashing Pieces & Sabaki)"]
    C --> D["Endgame (Speed Calculation & Mate)"]
    D --> E["Checkmate (Tsumi)"]
    C -. "Repetition / Sennichite (Draw)" .-> A
```

## 2. Match Progression and Strategic Paradigms

A competitive shogi game unfolds across three well-defined phases: the Opening (*Joban*), the Middle Game (*Chuban*), and the Endgame (*Shuban*). Each phase demands a distinct cognitive toolkit and strategic mindset.

### 1. Opening: Formations, Castling, and Static vs. Ranging Rook
In the opening, players move pieces from their starting positions, build a defensive castle around their king, and form an attacking position. Opening styles are broadly divided into Static Rook and Ranging Rook:

- **Static Rook**: The rook stays on the right side of the board, near its starting position. Examples include Yagura, Bishop Exchange, and Double Wing Attack.
- **Ranging Rook**: The rook moves to the left side or center of the board. Examples include Fourth-file Rook, Third-file Rook, and Central Rook.

Castles such as Mino and Anaguma are also important. Building a defense suited to the opponent’s opening style is a key part of the opening.

### 2. Middle Game: Tactical Maneuvers and Whole-Board Vision
In the middle game, the pieces clash based on the formations both players have built. Players need whole-board judgment and the ability to read variations:

- **Tesuji**: A tactical move that works well in a particular position. Examples include striking with a pawn and the cross-rook tactic; many patterns are possible.
- **Material and piece activity**: The position depends not only on which player has more valuable pieces, but also on how effectively the pieces on the board are working and whether any are inactive.

Players must judge when to start a fight and how to respond to the opponent’s attack.

### 3. Endgame: Speed Calculation, Tsumi, and Brinkmate
The endgame is a contest to capture the opponent’s king while keeping one’s own king safe. The idea of relative speed is central.

- **Speed calculation**: Compare how many moves it will take for one’s own king to be checkmated or escape with how many moves it will take to checkmate the opponent, then find a line that wins by even one move.
- **Tsumi and hisshi**: *Tsumi* is a position in which the king is checkmated. *Hisshi* is a position in which no defense can avert eventual checkmate. Accurate reading is needed to identify these positions.

## 3. The Technological Evolution of Shogi AI

The history of shogi AI reflects progress in computer science. After the chess program Deep Blue defeated the human world champion in 1997, many researchers focused on shogi AI.

### The Early Era: Hand-Crafted Heuristics and Alpha-Beta Search
Early shogi programs used an evaluation function to assign a value to a position and a [search algorithm](/p/search-algorithms-linear-binary-hash-table-principles/) to examine future positions. Common methods included minimax and alpha-beta pruning.

Developers and professional players adjusted the evaluation-function parameters by hand, but this made it difficult to evaluate the game’s complex positions accurately.

### The Bonanza Breakthrough: Automated Machine Learning (2005)
The game-changing development was **Bonanza**, released in 2005. It used many professional game records and machine learning to automatically optimize evaluation-function weights, an approach known as the Bonanza Method.

This greatly improved the program’s whole-board judgment. It could find natural moves like a human, and eventually moves stronger than those of humans. This approach became standard in later shogi software and greatly increased its playing strength.

### Denou-sen and AI Victories
By the 2010s, AI was approaching the strength of top professional players. In the official Denou-sen matches between professionals and computer programs, AI programs defeated professionals in a series of games. In 2017, then-Meijin Amahiko Sato lost to the shogi program Ponanza, confirming that AI had surpassed human players in playing strength.

### AlphaZero and Deep Neural Networks
Another innovation was [**AlphaZero**](https://doi.org/10.1126/science.aar6404), developed by Google DeepMind. Unlike earlier shogi AI that learned from human game records, AlphaZero was given the rules and repeatedly played against itself using reinforcement learning. In a few hours, it grew strong enough to defeat *elmo*, a leading shogi program.

Today, programs such as **Suisho** and **dlshogi** use deep-learning evaluation functions and are developed as open-source software. They can provide analysis far stronger than past Meijin titleholders on ordinary home computers.

## 4. The Paradigm Shift in the Human Shogi World

Now that AI is stronger than people, professional players’ role has shifted from trying to beat AI to evolving alongside it. Shogi AI has brought a major change to the shogi world.

### 1. Radical Revision of Opening Theory
AI evaluations have revealed that moves once considered disadvantageous or outside established theory can be effective. AI often favors keeping the king less fortified, maintaining balance, and looking for counterattacks rather than simply completing a castle. Older styles have been reassessed, and new AI-originated openings have become popular in human games.

### 2. Pervasive Research Ecosystems
From young players in the Shoreikai, the professional training institution, to top titleholders, shogi players now routinely use AI in their daily study. After a game, they analyze mistakes and overlooked good moves with AI and prepare for the next opponent. Whether a player can find moves that agree with AI evaluations has also become one measure of strength.

### 3. Re-discovering the Beauty of Human Play
Paradoxically, the arrival of AI that seeks perfect moves has renewed appreciation for the appeal of human play. Time pressure, psychological contests in difficult moments, and intuitive moves that AI might not find create drama in games between people. With AI offering a proposed best move, viewers can pay more attention to how a person thinks and decides.

## 5. Conclusion: AI and the Future of Combinatorial Intelligence

The relationship between shogi and AI is both a history of technical challenges and a model of people and machines coexisting. AI is a powerful tool for exploring the game, but it has not taken away shogi’s appeal. With AI as a new teacher and partner, the shogi world is evolving faster than ever.

The progress of shogi AI may also inform work on complex real-world problems in medicine, finance, and autonomous driving. Intelligence developed in the limited world of a board may one day help improve society as a whole.

Computational progress in shogi brings together a traditional Japanese game and modern AI.

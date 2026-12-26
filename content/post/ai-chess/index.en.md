---
title: "Board Games and AI: Chess Rules, Strategy, and AI from Deep Blue to Today"
description: "A source-based overview of chess rules and complexity, Deep Blue, AlphaZero, and Stockfish, with qualifications for reported figures and comparisons."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
---

# Board Games and AI: Chess Rules, Strategy, and AI from Deep Blue to Today

Board games have long been used in AI research to study search and decision-making. Chess is a two-player, zero-sum game of perfect information and has been an important subject in the history of AI. This article outlines its basic rules and strategic phases, then compares the different designs of Deep Blue, AlphaZero, and Stockfish using primary sources.

## 1. Chess rules and game structure

Chess is a finite, deterministic, two-player, zero-sum game of perfect information played on an 8 × 8 board. Each player starts with 16 pieces, and White moves first. The goal is to checkmate the opposing king: put it under attack with no legal move that removes the threat.

### Piece types and movement
Chess has six kinds of pieces, each with its own movement rules:
- **King**: Moves one square in any direction, but cannot move to a square attacked by an opponent's piece.
- **Queen**: Moves any number of squares vertically, horizontally, or diagonally, provided the path is clear.
- **Rook**: Moves any number of squares vertically or horizontally along a clear path.
- **Bishop**: Moves any number of squares diagonally along a clear path.
- **Knight**: Moves two squares horizontally or vertically, then one square at a right angle. It can jump over other pieces.
- **Pawn**: Moves forward one square, or two from its starting square when allowed, and captures one square diagonally forward. Special rules include en passant and promotion on reaching the last rank, to a queen, rook, bishop, or knight.

### The three phases of a game

```mermaid
flowchart TD
    Opening["Opening (Phase 1)\nDevelop pieces, contest the center, and safeguard the king"] --> Middlegame["Middlegame (Phase 2)\nTactical play, positional plans, and pawn breaks"]
    Middlegame --> Endgame["Endgame (Phase 3)\nPromotions, active kings, and precise calculation"]
```

1. **Opening**: Players develop their pieces, contest central squares such as d4, e4, d5, and e5, and often castle to improve king safety. Centuries of play have produced extensive opening theory.
2. **Middlegame**: The developed armies interact. Players combine positional plans involving pawn structure, outposts, and weak squares with tactics such as combinations and sacrifices.
3. **Endgame**: Many pieces have been exchanged. Pawns and active kings become especially important, and promotion can decide the game.

### Game-tree complexity: Shannon's estimate

In a 1950 paper, Claude Shannon used an estimate of the average branching factor to approximate the number of variations in the game tree from the initial position at about $10^{120}$. This is an estimate, not a count of actual game scores. The paper also gives a simplified estimate of about $10^{43}$ possible piece arrangements. A complete chess position also records information such as whose turn it is, castling rights, and en passant rights.

These estimates illustrate why exhaustive search is impractical. They do not mathematically prove that chess cannot be solved.

## 2. Strategic patterns and human judgment

How do human players navigate a large number of possible moves? Pattern recognition and experience help them identify relevant plans and candidate moves without examining every legal continuation.

Chess strategy combines two related dimensions:
- **Tactics**: Short, forcing sequences that can win material or lead to checkmate. Common motifs include pins, forks, skewers, discovered attacks, and deflections.
- **Positional play**: Longer-term planning around pawn structure, outposts, open files, bishop pairs, and king safety.

For much of the history of chess AI, researchers tried to combine search with an evaluation of positional features.

## 3. Deep Blue: search and specialized hardware

Early chess programs used the **minimax algorithm** and **alpha-beta pruning**—an optimization that skips branches that cannot affect the result—together with an **evaluation function** that scores positions. These ideas are part of the broader family of [search algorithms](/p/search-algorithms-linear-binary-hash-table-principles/).

### Deep Blue's design

In 1997, IBM's Deep Blue beat reigning world champion Garry Kasparov by 3.5–2.5 in a six-game match. It was the first computer to defeat a reigning world champion in a match under standard tournament conditions.

Deep Blue combined a parallel computer with custom chess chips and searched about 200 million positions per second on average. It also used a human-designed evaluation function, an opening database, and endgame databases. Its design combined large-scale search with specialized evaluation and stored chess knowledge.

### What the result showed—and did not show

The match demonstrated the strength of a computer system in a specific game domain. Deep Blue did not learn its policy through self-play; it combined search, human-designed evaluation, and specialized hardware. A chess victory should not be equated with general intelligence.

## 4. AlphaZero's different approach

After Deep Blue, research continued on combining neural networks and reinforcement learning with search. AlphaZero is one example.

The 2017 AlphaZero paper reported 28 wins, 72 draws, and no losses for AlphaZero in a 100-game evaluation against Stockfish. Each program had one minute per move. AlphaZero ran on one machine with four TPUs; Stockfish used 64 threads and a 1 GB hash table. This was a comparison under the paper's particular experimental conditions, and should not be generalized unchanged to different hardware or time controls.

### How AlphaZero worked

AlphaZero was given the rules rather than chess-specific human knowledge, and learned a policy and value estimate through self-play reinforcement learning.

1. **Learning through self-play**: It learned from many games against itself and updated its policy and value estimates using game outcomes.
2. **Neural networks and search**: Its neural network estimated a position's value and the policy for promising moves, guiding search. Under the conditions reported in the paper, AlphaZero searched about 80,000 positions per second while Stockfish searched about 70 million. These are experimental search rates; they do not mean the system reasons in the same way a person does.
3. **Monte Carlo tree search (MCTS)**: The search combines policy and value estimates and prioritizes promising branches. Results depend on factors such as the network, hardware, and search time.

AlphaZero's games included moves that emphasized piece activity and positional factors. Such play attracted attention from researchers and chess players. Individual moves should be understood as products of learning and search, rather than proof of human-like intuition or a universal strategic rule.

## 5. Modern engines and Stockfish

AlphaZero's results did not make search-based engines obsolete. Stockfish continues to combine alpha-beta search with neural-network evaluation.

Stockfish 12 introduced NNUE evaluation in 2020 and combined it with alpha-beta search. In September 2026, Stockfish 19 announced the SFNNv16 network and updates to its training methods. Stockfish remains among the strongest engines, though rankings depend on event conditions and hardware. It is also not valid to claim that NNUE always outperforms purely deep-learning approaches.

## 6. Conclusion: people and chess engines

Chess AI has developed through distinct approaches, from search with human-designed evaluation functions to systems that combine self-play learning, neural networks, and search.

Engines are used to analyze games and study openings. Their analysis can support research, but it does not automatically replace human skill or understanding. Candidate moves need to be interpreted in light of the engine's time limit and settings, as well as its evaluation.

Search, reinforcement learning, and neural networks developed in game AI have applications elsewhere. Results in chess do not transfer directly to drug discovery or weather forecasting; each field requires its own data, goals, and validation methods.

## 7. References

- [FIDE Laws of Chess](https://handbook.fide.com/chapter/E012023)
- [Claude Shannon, “Programming a Computer for Playing Chess” (1950)](https://people.math.harvard.edu/~knill/various/queengambit/shannon_chess.pdf)
- [IBM: Deep Blue](https://www.ibm.com/history/deep-blue)
- [Silver et al., “Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm”](https://arxiv.org/abs/1712.01815)
- [Stockfish 12: NNUE introduction](https://stockfishchess.org/blog/2020/stockfish-12/)
- [Stockfish 19 release](https://stockfishchess.org/blog/2026/stockfish-19/)

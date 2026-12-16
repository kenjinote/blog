---
title: "Conway's Game of Life: A Cellular Automaton Where Life-Like Complexity Emerges from Simple Rules"
description: "\"Conway's Game of Life\" is an incredible cellular automaton that produces life-like complex behaviors from just four simple rules. This article deeply explores its mathematical background, detailed rules, famous patterns, and implementation examples."
slug: "conways-game-of-life"
date: 2026-09-15T10:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "computer-science"]
tags:
  - "Conway's Game of Life"
  - "Cellular Automata"
  - "Simulation"
  - "Emergence"
  - "Python"
---

## 1. What is Conway's Game of Life?

Conway’s Game of Life is a cellular automaton devised by British mathematician John Horton Conway. Martin Gardner introduced it to a wide audience in the October 1970 issue of *Scientific American*. Despite the name, once an initial state is set, generations advance by rules without player input.

The greatest appeal of this system lies in the fact that **unpredictable and complex life-like behaviors (emergence) are generated from extremely simple deterministic rules**.

## 2. Rules of the Game of Life

The Game of Life takes place on an unbounded two-dimensional grid. Each position on the grid is a cell, and every cell is either alive or dead.
Each cell’s state in the next generation depends on the states of its eight neighboring cells (the Moore neighborhood).

There are only four rules:

1. **Reproduction**:
   Any dead cell with exactly three live neighbors becomes a live cell in the next generation.
2. **Survival**:
   Any live cell with two or three live neighbors survives on to the next generation.
3. **Underpopulation**:
   Any live cell with fewer than two live neighbors dies in the next generation, as if caused by underpopulation.
4. **Overpopulation**:
   Any live cell with more than three live neighbors dies in the next generation, as if by overpopulation.

Expressing this mathematically, let the state of a cell $(x, y)$ at time $t$ be $S_{t}(x, y) \in \{0, 1\}$, and the number of living neighbors be $N$.

All cells update simultaneously using only the previous generation’s state.

$$
N = \sum_{i=-1}^{1} \sum_{j=-1}^{1} S_{t}(x+i, y+j) - S_{t}(x, y)
$$

The state transition function $f$ is defined as follows:

$$
S_{t+1}(x, y) = 
\begin{cases} 
1 & \text{if } S_{t}(x, y) = 0 \text{ and } N = 3 \\
1 & \text{if } S_{t}(x, y) = 1 \text{ and } (N = 2 \text{ or } N = 3) \\
0 & \text{otherwise}
\end{cases}
$$

The flowchart for these rules is as follows:

```mermaid
flowchart TD
    A["Live Cell"] -->|"2 to 3 live neighbors"| B["Survival (Alive)"]
    A -->|"1 or fewer, or 4 or more live neighbors"| C["Dies by underpopulation or overpopulation (Dead)"]
    D["Dead Cell"] -->|"Exactly 3 live neighbors"| E["Reproduction (Alive)"]
    D -->|"Otherwise"| F["Remains dead (Dead)"]
```

## 3. Famous Patterns

Despite the simple rules, a variety of patterns exist in the Game of Life. They are primarily classified into the following categories.

### 3.1 Still Lifes
Patterns whose state does not change at all as generations progress.
- **Block**: 2x2 live cells.
- **Beehive**: A hexagon composed of 6 cells.

### 3.2 Oscillators
Patterns that return to their original state in a fixed period.
- **Blinker**: 3 live cells arranged in a straight line, switching vertically and horizontally with a period of 2.
- **Pulsar**: A large pattern that changes with a period of 3.

### 3.3 Spaceships
Patterns that move through space while maintaining their shape.
- **Glider**: Composed of 5 cells, moving diagonally, it is the most famous spaceship. It is also known as a symbol of hacker culture.

## 4. Significance in Computer Science: Turing Completeness

The standard Game of Life on an unbounded grid is Turing-complete: suitable patterns can simulate universal computation. A fixed finite board has only finitely many states and is not universal by itself.

It has been mathematically proven that logical operations can be performed by using gliders as signals and placing still lifes as logic circuits (AND gates, OR gates, NOT gates, etc.).

## 5. Implementation Example in Python

The Game of Life is also very popular as a programming exercise. Here is a simple implementation example using Python and NumPy.

The theory above assumes an unbounded grid. The example below uses a finite 50 × 50 board with toroidal boundaries: top and bottom connect, as do left and right. Cells across an edge count as neighbors, so this simulation differs from the unbounded-plane model.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

def update(frameNum, img, grid, N):
    """Function to compute and update the grid for the next generation"""
    newGrid = grid.copy()
    for i in range(N):
        for j in range(N):
            # Calculate the sum of neighboring cells with toroidal boundary conditions
            total = int((grid[i, (j-1)%N] + grid[i, (j+1)%N] +
                         grid[(i-1)%N, j] + grid[(i+1)%N, j] +
                         grid[(i-1)%N, (j-1)%N] + grid[(i-1)%N, (j+1)%N] +
                         grid[(i+1)%N, (j-1)%N] + grid[(i+1)%N, (j+1)%N]))
            
            # Apply Conway's rules
            if grid[i, j] == 1:
                if (total < 2) or (total > 3):
                    newGrid[i, j] = 0
            else:
                if total == 3:
                    newGrid[i, j] = 1
                    
    # Update data
    img.set_data(newGrid)
    grid[:] = newGrid[:]
    return img,

# Grid size
N = 50
# Generate random initial state (20% probability of being alive)
grid = np.random.choice([0, 1], N*N, p=[0.8, 0.2]).reshape(N, N)

fig, ax = plt.subplots()
img = ax.imshow(grid, interpolation='nearest', cmap='gray_r')
ani = animation.FuncAnimation(fig, update, fargs=(img, grid, N),
                              frames=10, interval=200, save_count=50)
plt.show()
```

## References

- [Martin Gardner’s 1970 introduction in Scientific American](https://www.ibiblio.org/lifepatterns/october1970.html)
- [Formally verified logic circuits in the Game of Life](https://arxiv.org/abs/2504.00263)
- [NumPy `random.choice` reference](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html)
- [Matplotlib `FuncAnimation` reference](https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html)

## 6. Conclusion

Conway's Game of Life is one of the most beautiful and intuitive examples of **emergence**, where complexity is generated from simple rules. Situated at the boundaries of mathematics, computer science, physics, and biology, this model continues to provide a powerful metaphor for our understanding of the concepts of "life" and "computation".

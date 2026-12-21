<h1 align="center">🐍🪜 Snakes & Ladders — Minimum Moves Solver</h1>

<p align="center">
  <strong>Find the fewest dice rolls needed to win any Snakes & Ladders board</strong><br />
  Model the board as a graph · Solve it with Breadth-First Search
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Algorithm-BFS-059669" alt="Breadth-first search" />
  <img src="https://img.shields.io/badge/Time-O(n²)-DC2626" alt="Time O(n^2)" />
  <img src="https://img.shields.io/badge/Single_file-main.cpp-6B7280" alt="Single file" />
</p>

---

If you could choose every dice roll, how quickly could you finish a game of Snakes & Ladders? This program answers that for **any** `n × n` board with **any** snakes and ladders you enter. Each square is a node in a graph, each dice roll (1–6) is an edge, and **Breadth-First Search** finds the shortest path from square 1 to the last square — the minimum number of moves.

## Table of Contents

1. [Demo](#demo)
2. [How it works](#how-it-works)
3. [Complexity](#complexity)
4. [Build & run](#build--run)
5. [Input format](#input-format)
6. [Code overview](#code-overview)
7. [Ideas to extend](#ideas-to-extend)

## Demo

A 5 × 5 board (squares 1–25) with 2 snakes and 3 ladders:

```text
Enter board size (n for an n x n board): 5
Enter number of snakes: 2
Enter snake start and end positions (start > end):
17 4
22 12
Enter number of ladders: 3
Enter ladder start and end positions (start < end):
3 15
10 23
14 21
Minimum moves to win: 3
```

Optimal path: **1 → roll 2 → 3 🪜 15 → roll 6 → 21 → roll 4 → 25** 🏁

On a plain 10 × 10 board with no snakes or ladders, the answer is **17** (⌈99 / 6⌉).

## How it works

```mermaid
flowchart TD
    A(["Start at square 1<br/>moves = 0"]) --> B["Push 1 into queue<br/>mark visited"]
    B --> C{"Queue empty?"}
    C -- yes --> X(["Return −1<br/>cannot win"])
    C -- no --> D["Process every square<br/>in the current level"]
    D --> E{"Square = n²?"}
    E -- yes --> W(["Return moves 🏁"])
    E -- no --> F["For each roll 1–6:<br/>next = square + roll"]
    F --> G["Follow snake or ladder<br/>if next has one"]
    G --> H{"Visited?"}
    H -- no --> I["Mark visited, enqueue"]
    H -- yes --> F
    I --> J["moves++ after the level"]
    J --> C
```

**Why BFS?** Every dice roll costs exactly one move, so the graph is **unweighted**. BFS explores all squares reachable in 1 move, then 2 moves, and so on — the first time it reaches the final square is guaranteed to be the **shortest** route.

**Board representation:** a single array `board[1 … n²]`, where `board[i] = -1` for a normal square or the destination square if `i` is the start of a snake or ladder. Snakes and ladders are treated identically: they simply teleport you.

## Complexity

| | Cost | Why |
| --- | --- | --- |
| **Time** | O(n²) | Each of the n² squares is visited at most once, with 6 edges each |
| **Space** | O(n²) | Board array, visited array and queue |

## Build & run

**Requirements:** a C++17 compiler (structured bindings are used) — g++ 7+, clang++ 5+ or MSVC 2017+.

```bash
git clone https://github.com/lakshay1009/Snake-Ladder-Game.git
cd Snake-Ladder-Game

g++ -std=c++17 -O2 -o snake_ladder main.cpp
./snake_ladder          # Windows: snake_ladder.exe
```

Run the demo in one line:

```bash
printf "5\n2\n17 4\n22 12\n3\n3 15\n10 23\n14 21\n" | ./snake_ladder
```

> `main.cpp` includes `<bits/stdc++.h>`, which is specific to GCC. On clang / MSVC, replace it with `<iostream>`, `<vector>`, `<queue>` and `<algorithm>`.

## Input format

| Prompt | Example | Notes |
| --- | --- | --- |
| Board size `n` | `5` | Board has squares `1 … n²` |
| Number of snakes | `2` | |
| Each snake: `start end` | `17 4` | `start > end` |
| Number of ladders | `3` | |
| Each ladder: `start end` | `3 15` | `start < end` |

Output is the minimum number of moves, or `It is not possible to win the game.` if the last square cannot be reached.

## Code overview

| Part | Role |
| --- | --- |
| `class SnakesAndLadders` | Holds the board size and the jump table |
| Constructor | Builds `board` from the snake and ladder lists |
| `minMovesToWin()` | Level-by-level BFS from square 1; returns the move count or `-1` |
| `main()` | Reads the board from the console and prints the result |

## Ideas to extend

- Print the **actual optimal path**, not just its length (store a parent for each square)
- **Validate input** — reject jumps outside the board or a snake/ladder starting on square 1 or n²
- Add a **playable mode** with random dice rolls and multiple players
- Use the **expected number of moves** with a fair die (Markov chain) instead of the best case
- Render the board in the terminal with snakes and ladders marked

## Author

**Lakshay** — [github.com/lakshay1009](https://github.com/lakshay1009)

# Recursive Pathfinding — RPG Towers (C++)

Solves a pathfinding problem on a grid of RPG towers using recursion. Finds valid paths from a start position to a goal while navigating obstacles and tower constraints.

## Tech Stack

- **Language:** C++17
- **Concepts:** Recursion, backtracking, 2D grid traversal

## Key Concepts

- Grid represented as a 2D array where cells represent tower types, obstacles, or open paths
- **Recursive DFS pathfinding**: explores all possible moves from the current cell, backtracks when stuck
- **Backtracking**: marks visited cells to avoid cycles, unmarks on retreat
- Move set: up, down, left, right (and optionally diagonals)
- Path reconstruction from recursion call stack

## Project Structure

```
cpp-recursive-pathfinding-rpg-towers/
├── pathfinding.cpp    # Pathfinding implementation
└── main.cpp    # Entry point and grid setup
```

## How to Build & Run

```bash
g++ -std=c++17 -o rpg_pathfind pathfinding.cpp main.cpp
./rpg_pathfind
```

## Recursion Pattern

```cpp
bool findPath(grid, row, col, visited):
    if (row, col) == goal: return true
    mark (row, col) as visited
    for each valid neighbour (nr, nc):
        if findPath(grid, nr, nc, visited): return true
    unmark (row, col)   // backtrack
    return false
```

## Building

Requires a C++17-compatible compiler (GCC 9+ or Clang 10+).

```bash
# Compile
g++ -std=c++17 -O2 -Wall -o main main.cpp

# Or with CMake (if CMakeLists.txt is present)
cmake -B build && cmake --build build
```

No external libraries required — standard library only.

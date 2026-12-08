# ShortestWalk – Campus Route Finder

ShortestWalk is a C++ based campus navigation project designed to find the shortest walking routes between different locations on a university campus.

The project uses graph-based algorithms to calculate efficient routes and provides multi-stop tour planning for visiting multiple campus locations.

## Features

- Dijkstra’s Algorithm:** Finds the shortest path between two locations.
- A* Search Algorithm:** Uses a heuristic to improve route searching.
- Bellman-Ford Algorithm:** Verifies shortest-path results.
- Multi-Stop Tour Planning:** Plans routes through multiple locations.
- Held-Karp Algorithm:** Finds an optimal multi-stop tour.
- Nearest Neighbour + 2-opt:** Provides a faster approximate tour.
- Brute Force Algorithm:** Checks optimal tour results for smaller inputs.
- Performance Experiments:** Compares algorithm execution times.
- SVG Graph Visualization:** Generates experiment charts.

## Technologies Used

- C++
- Graph Data Structure
- STL
- File Handling
- Graph Algorithms
- Algorithm Analysis

## How to Run

Compile the project using a C++17 compatible compiler:

```bash
g++ -std=c++17 -O2 main.cpp -o main
```

Run the program:

```bash
./main
```

On Windows:

```bash
.\main.exe
```

## Main Menu

1. Find a Route
2. Plan a Multi-Stop Tour
3. Run Experiments
4. Quit

## Project Purpose

The main goal of this project is to apply Data Structures and Algorithms concepts to a practical campus navigation problem.

It demonstrates how graph algorithms can be used to solve real-world shortest-path and route optimization problems.

---

**Project:** ShortestWalk – Campus Route Finder  
**Language:** C++  
**Course Area:** Algorithms

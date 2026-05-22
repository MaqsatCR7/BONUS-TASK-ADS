<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d7347ac3-2be1-4d73-a662-ed14cc27fc40" />

# Bonus Task: Dijkstra's Shortest Path Algorithm

## Project Description
This repository contains the implementation of the **Dijkstra's Shortest Path Algorithm** as a bonus task for the Algorithms and Data Structures (ADS-2) course. 

The goal of this task is to extend the existing Graph data structure to support weighted edges and compute the shortest distance from a given starting vertex to all other vertices in the graph.

---

## Requirements & Functionality

According to the task assignment, the implementation satisfies the following criteria:
1. **Weighted Edges:** Modified the `Edge` class to include a `weight` field.
2. **Graph Structure:** Updated the graph representation to store weighted edges using an Adjacency List.
3. **Algorithm:** Implemented the `public void dijkstra(int start)` method.
4. **Data Structures:** Used standard arrays for tracking distances and visited nodes.
5. **Optimization:** Implemented using simple iteration loops **without** relying on a Priority Queue, as permitted by the instructions.

---

## Code Structure

The project is structured within a single execution file `bonus_task.java` under the `BONUS` package for clean isolation:
* **`Edge`**: A static nested class representing a directed edge with a destination vertex and an integer weight.
* **`Graph`**: Handles graph construction (`addEdge`) and executes the shortest path logic (`dijkstra`).
* **`bonus_task`**: The main class housing the `main` method to build the sample graph and trigger the algorithm.

---

## Execution & Test Graph

The algorithm was tested using a directed graph with 5 vertices (numbered 0 to 4) and the following weighted edges:
* 0 ➔ 1 (weight: 4), 0 ➔ 2 (weight: 2)
* 1 ➔ 2 (weight: 3), 1 ➔ 3 (weight: 2), 1 ➔ 4 (weight: 3)
* 2 ➔ 1 (weight: 1), 2 ➔ 3 (weight: 4), 2 ➔ 4 (weight: 5)
* 3 ➔ 4 (weight: 1)

### Expected Console Output (Starting from Vertex 0):
```text
Dijkstra Algorithm Results (Start Vertex: 0)
Vertex 0: Shortest Distance = 0
Vertex 1: Shortest Distance = 3
Vertex 2: Shortest Distance = 2
Vertex 3: Shortest Distance = 5
Vertex 4: Shortest Distance = 6

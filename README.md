# BFS and DFS Graph Traversal Algorithms

## 1. Introduction

This project implements two graph traversal algorithms in C++:

- **Breadth-First Search (BFS)**
- **Depth-First Search (DFS)**

These algorithms are used to traverse and explore vertices in a graph.

## 2. Technologies Used

- Programming Language: C++
- Data Structure: Graph
- Graph Representation: Adjacency Matrix
- BFS Data Structure: Queue
- DFS Data Structure: Recursion (Stack)

## 3. Algorithm Description

### Breadth-First Search (BFS)

BFS visits graph vertices level by level, exploring all neighbouring vertices before moving to the next level.

It uses a Queue, following the FIFO (First In, First Out) principle.

### Depth-First Search (DFS)

DFS explores one path as deeply as possible before backtracking to explore other paths.

It uses recursion, which relies on the call stack.

## 4. Program Features

- Accepts the number of graph vertices.
- Accepts an adjacency matrix.
- Allows the user to select a starting vertex.
- Performs BFS traversal.
- Performs DFS traversal.
- Displays the traversal results.

## 5. Sample Input

Number of vertices: 5

Adjacency Matrix:

```text
0 1 1 0 0
1 0 0 1 1
1 0 0 0 1
0 1 0 0 0
0 1 1 0 0
```

Starting vertex: 0

## 6. Sample Output

```text
BFS Traversal: 0 1 2 3 4

DFS Traversal: 0 1 3 4 2
```

## 7. Time Complexity

Both algorithms have a time complexity of O(V + E) when implemented using an adjacency list.

For this project's adjacency matrix implementation, the traversal time complexity is O(V²).

Where:
- V = Number of vertices.
- E = Number of edges.

## 8. How to Compile and Run

Using GCC:

```bash
g++ bfs_dfs.cpp -o bfs_dfs
./bfs_dfs
```

## 9. Applications

- Network routing
- Social network analysis
- Path finding
- Web crawling
- Graph connectivity analysis

## 10. Conclusion

This project demonstrates the implementation of BFS and DFS graph traversal algorithms using C++. It illustrates how queues and recursion can be used to explore graph structures.

---

**Project:** BFS and DFS Implementation  
**Language:** C++  
**Subject:** Data Structures and Algorithms (DSA)

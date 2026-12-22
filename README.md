**Assignment 4**


**Student Name:** Awais Abbasi
**Roll Number:** F24-0621
**Department:** Information Technology
**University:** The University of Haripur
**Programming Language:** C++

---

 Project Description

This project is a University/City Information and Navigation System developed in C++.

The purpose of this assignment is to understand and implement different data structures and algorithms, including Hashing, Binary Search Tree, Graph Traversal, Dijkstra's Shortest Path Algorithm and Topological Sorting.

All required data structures and algorithms are implemented manually without using pre-built STL containers for DSA operations.

 Personalized Parameters

- RR = 21
- T = 2
- U = 1
- Hash Table Size = 11 + (21 % 5) = 12
- Hash Function = (ASCII Sum of Key + 21) % 12
- BST Keys = 21, 34, 47, 60, 73, 86, 99, 12, 25, 38
- Graph Start Vertex = 21 % 7 = 0
- Graph Destination Vertex = (21 + 3) % 7 = 3

 Implemented Tasks

Task 1: Hashing
- Hash Table using Chaining.
- Hash Table using Linear Probing.
- Insertion, searching and deletion.
- Collision handling and load factor.

Task 2: Binary Search Tree (BST)
- Insertion and searching.
- Deletion of root node.
- Inorder, Preorder and Postorder traversal.
- Minimum and maximum value.
- Height calculation.

 Task 3: Graph Traversal
- Seven-location weighted undirected graph.
- Adjacency List.
- Breadth First Search (BFS).
- Depth First Search (DFS).

 Task 4: Dijkstra's Algorithm
- Manual Binary Min-Heap implementation.
- Insert and Extract-Min operations.
- Shortest distance calculation.
- Shortest path reconstruction.

Task 5: Topological Sorting
- Directed dependency graph.
- Kahn's Algorithm.
- Indegree calculation.
- Array-based queue.
- Cycle detection.

 Program Identification

Every program displays:
- Student Name: Awais Abbasi
- Roll Number: F24-0621
- Assignment Number: ASSIGNMENT 4
- Automatically generated system date and time.

 How to Compile and Run

Make sure a C++ compiler such as GCC is installed.

Compile a program:

```bash
g++ Task1_Hashing.cpp -o Task1
```

Run the program:

```bash
./Task1
```

For Windows:

```bash
Task1.exe
```

Repeat the same process for the remaining task files.

 Repository Structure

```text
DSA-Assignment-4-F24-0621/
│
├── README.md
│
├── Source_Code/
│   ├── Task1_Hashing.cpp
│   ├── Task2_BST.cpp
│   ├── Task3_Graph.cpp
│   ├── Task4_Dijkstra.cpp
│   └── Task5_Topological.cpp
│
├── Screenshots/
│   ├── Task1_Hashing/
│   ├── Task2_BST/
│   ├── Task3_Graph/
│   ├── Task4_Dijkstra/
│   └── Task5_Topological/
│
└── Report/
    └── Assignment4_Report.pdf

# EE441 – Data Structures

C++ programming assignments and chapter exercises from the EE441 Data Structures course at METU Electrical and Electronics Engineering (Fall 2022).

## Assignments

| # | Project | Topics |
|---|---------|--------|
| 1 | [Matrix class and recursion](assignments/pa1-matrix-and-recursion) | Class templates, recursive determinant, Tower of Hanoi, benchmarking, big-O |
| 2 | [Maze solver and XOR linked list](assignments/pa2-maze-solver-and-xor-list) | Stack/queue, left-hand-rule maze solving, memory-efficient doubly linked list |
| 3 | [Determinant with memoization](assignments/pa3-determinant-memoization) | Binary search tree, hash table with linear probing, time/memory comparison |

Each assignment folder contains the assignment text (`assignment.pdf`), the source code of every part, and the files as they were submitted (`submission-*.zip`). Assignments 1 and 3 also have a `report.pdf`.

## Chapter examples

Small programs that follow the lecture chapters are in [chapter-examples](chapter-examples): classes and inheritance, pointers and arrays, searching, templates, stacks and queues, and dynamic memory.

## Repository layout

```
assignments/
  pa1-matrix-and-recursion/
  pa2-maze-solver-and-xor-list/
  pa3-determinant-memoization/
chapter-examples/
  chapter1-classes/ ... chapter5-dynamic-memory/
```

## Building

The projects have Code::Blocks project files (`.cbp`) that can be opened directly. With a command line compiler, go to the project folder first, because the programs read their input files from the current directory:

```bash
cd assignments/pa2-maze-solver-and-xor-list/part1-maze-solver
g++ -o maze main.cpp
./maze
```

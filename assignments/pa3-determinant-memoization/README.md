# Assignment 3 – Determinant with Memoization

Assignment text: [assignment.pdf](assignment.pdf) · Report: [report.pdf](report.pdf)

The cofactor method recalculates the same sub-determinants many times. For sparse matrices, storing the results that were already calculated avoids most of this work. The assignment implements this idea with two different storage structures and compares them.

## Folders

| Folder | Content |
|--------|---------|
| [part1-binary-search-tree](part1-binary-search-tree) | Results stored in a binary search tree (`BST.hpp`), ordered with matrix comparison operators |
| [part2-hash-table](part2-hash-table) | Results stored in a hash table with 65536 slots and linear probing (`HT.hpp`) |
| [part3-comparison](part3-comparison) | Time and memory plots, and the MATLAB script (`comp.m`) that draws them |
| [part1-binary-search-tree-early-version](part1-binary-search-tree-early-version) | First version of Part 1, kept for reference |

`matrices/<N>/<index>.txt` inside each project holds the test matrices for N = 11 to 15. The `part1_*.png` and `part2_*.png` files are screenshots of the program output. `submission-part1.zip` and `submission-part2.zip` are the files as submitted.

## Results

| | Binary search tree | Hash table |
|---|---|---|
| Execution time | ![Execution time with BST](part3-comparison/plots/time-bst.png) | ![Execution time with hash table](part3-comparison/plots/time-hash-table.png) |
| Memory | ![Memory with BST](part3-comparison/plots/memory-bst.png) | ![Memory with hash table](part3-comparison/plots/memory-hash-table.png) |

In these measurements the memory use of the two structures is close, but the hash table is much faster: for N = 15 it takes about 1.6 s, while the binary search tree takes about 13 s. Plots of a second run are in `part3-comparison/plots/other-run`.

## Build and run

```bash
cd part2-hash-table
g++ -o determinant main.cpp
./determinant
```

The matrix size and the input files are set at the beginning of `main()`.

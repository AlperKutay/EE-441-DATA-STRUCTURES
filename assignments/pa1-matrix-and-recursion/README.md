# Assignment 1 – Matrix Class and Recursion

Assignment text: [assignment.pdf](assignment.pdf) · Report with outputs and complexity analysis: [report.pdf](report.pdf)

## Part 1 – Templated matrix class

[part1-matrix-class/main.cpp](part1-matrix-class/main.cpp) implements an `N x N` matrix as a class template:

- the constructor creates an identity matrix
- getter and setter with index checks
- addition, subtraction and multiplication
- recursive determinant with the cofactor method

## Part 2 – Recursion and algorithmic complexity

[part2-recursion-benchmark](part2-recursion-benchmark) contains three algorithms in `source.hpp`, and `benchmark.cpp` measures how their running time grows with the input size:

- **Tower of Hanoi** – recursive solution
- **print_backwards** – prints a string in reverse order recursively
- **nth_prime** – returns the n-th prime number

`source.cpp` is a separate version with a different Hanoi solution and its own `main()`. It is not part of the Code::Blocks project.

## Other files

- [early-hanoi-version](early-hanoi-version) – first attempt at the Hanoi solver, kept for reference
- `submission-part1.zip`, `submission-part2.zip` – files as submitted

## Build

```bash
g++ -o matrix part1-matrix-class/main.cpp
g++ -o benchmark part2-recursion-benchmark/benchmark.cpp
```

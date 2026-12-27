# Assignment 2 – Maze Solver and XOR Linked List

Assignment text: [assignment.pdf](assignment.pdf)

A text-based maze is read from a file and solved with the two-pass **left-hand rule**. In the first pass the moves are stored in a stack and dead ends are simplified (for example `L B L` becomes `F`). In the second pass the same storage is used as a queue to walk the shortened path.

```
################
#E.............#
#####.#######.##
#......#...#...#
#.##.#.#..##.#.#
#..#.#.#.....#.#
####.#########.#
#.....T#.......#
################
```

`#` wall, `.` empty cell, `T` target, `N/E/S/W` the agent and its direction.

## Folders

| Folder | Content |
|--------|---------|
| [part1-maze-solver](part1-maze-solver) | `Maze` class and solver, with the array-based `StackQueue` template |
| [part2-xor-linked-list](part2-xor-linked-list) | Doubly linked list that stores a single XOR-ed address per node, with a small test program |
| [part2-maze-with-wrapper](part2-maze-with-wrapper) | The maze solver together with the linked list wrapped in the `StackQueue` interface |

Both maze projects include the two storage classes: `StackQueue` in `stack_queues.hpp` and `Wrapper_Func` in `LL_wrapper.hpp`. The one in use is selected by the type of the `sq` member in the `Maze` class. In the current files, `part1-maze-solver` uses `Wrapper_Func` and `part2-maze-with-wrapper` uses `StackQueue`.

The input file name (`input_maze.txt`, `input_maze1.txt` or `input_maze2.txt`) is set in the `Maze` constructor.

`submission-part1.zip` and `submission-part2.zip` are the files as submitted.

## Build and run

```bash
cd part1-maze-solver
g++ -o maze main.cpp
./maze
```

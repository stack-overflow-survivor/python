# Python Exercises

Collects 180 numbered Python exercises covering algorithms data structures and classic coding problems.

**Status:** Practice collection | **Stack:** Python | **Run:** `python 01_hello_world.py`

[What It Does](#what-it-does) · [Coverage](#coverage) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

Each file is a small standalone exercise with a number and a topic in its name. The set starts with printing, arithmetic, loops, and string handling, then moves into sorting, searching, linked lists, trees, graphs, recurrence based optimization, and classic interview style problems.

There is no package, test suite, or shared runner. A reader picks a file, reads the implementation, and runs it directly.

## What It Does

* **Numbered progression**: Files run from `01_hello_world.py` through `180_hit_counter.py` in a single flat folder.
* **Standalone scripts**: Each exercise can be opened and run on its own without imports from sibling files.
* **Classic problems**: Includes two sum, valid parentheses, merge intervals, word break, coin change, and similar exercises.
* **Data structures**: Covers stacks, queues, linked lists, binary trees, binary search trees, heaps, tries, hash tables, and union find.
* **Algorithms**: Covers sorting, binary search, graph traversal, Dijkstra, Kruskal, Prim, Floyd Warshall, and recurrence based optimization.

## Coverage

### Foundations

Early files cover arithmetic, factorials, Fibonacci numbers, primes, greatest common divisor, string reversal, vowel counting, word frequency, and anagram checks. Sorting and searching files follow, including bubble sort, merge sort, quick sort, linear search, and binary search.

### Structures and algorithms

Middle files build linked lists, stacks, queues, trees, graphs, and hash tables from scratch. Later files apply those ideas to sliding windows, two pointers, memoization, knapsack, longest common subsequence, islands, sudoku, and cache design.

### Problem sets

The final stretch works through linked list operations, tree traversals and validation, stack and queue designs, calculator parsing, and a hit counter. File names state the problem, so the folder listing works as the index.

## Quickstart

Run any exercise directly with Python 3:

```bash
python 24_two_sum.py
python 54_dijkstra.py
python 180_hit_counter.py
```

Output depends on the demo code inside each file. Some files define a class or function with a small example, while others print a worked result.

## Project Structure

```text
01_hello_world.py to 09_gcd.py        Basics and number problems
10_lcm.py to 35_matrix_addition.py    Strings, sorting, searching, matrices
36_linked_list.py to 59_two_pointer.py Structures, graphs, windows
60_fibonacci_memo.py to 99_kth_smallest_bst.py Dynamic programming and hard problems
100_subarray_sum_equals_k.py to 180_hit_counter.py Linked lists, trees, design problems
```

## Limits And Next Steps

* **No tests**: Correctness rests on the demo code in each file rather than an automated test suite.
* **No shared style guide**: Files were added as practice, so naming and structure vary by exercise.
* **Next step**: Add a small test file per topic folder if the set is promoted from practice notes to a teaching resource.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.

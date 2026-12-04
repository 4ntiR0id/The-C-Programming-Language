<h3 align="center">
بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ<br><br>
( قَالُواْ سُبۡحَٰنَكَ لَا عِلۡمَ لَنَآ إِلَّا مَا عَلَّمۡتَنَآۖ إِنَّكَ أَنتَ ٱلۡعَلِيمُ ٱلۡحَكِيمُ )<br>
(البقرة : 32)<br><br>
صَدَقَ اللَّهُ العَظِيمُ
</h3>

<p align="center">
  <img src="C.png" alt="Project Image" width="150"/>
</p>

<div align="center">
  <img src="https://img.shields.io/badge/BEGINNER-659ad2?logo=C">
  <img src="https://img.shields.io/badge/INTERMEDIATE-00599c?logo=C">
  <img src="https://img.shields.io/badge/ADVANCED-004482?logo=C">
</div>

<h1 align="center">> The C Programming Language Documentation <</h1>

<h5 align="center">C is God of Programming Languages</h5>

### About The C Programming Language :
- **C** was created by Dennis M. Ritchie in 1972 at Bell Laboratories to develop the UNIX operating system. It combines **low-level memory control** with **high-level programming features**, making it ideal for systems programming and portable across hardware. C laid the foundation for many modern languages like **C++**, **Java**, and **C#**.

- This documentation is structured as a **learning roadmap**, progressing from beginner fundamentals to advanced C, dedicated Data Structures and Algorithms tracks, systems programming, and professional software engineering practices. Completing the topics is a learning milestone, not a formal certification; practical projects, testing, debugging, and code review are essential.

---

# Chapter : 1. Introduction

### 1.1 Getting Started :
- The first C program
- Program structure
- Compilation and execution

### 1.2 Variables and Arithmetic Expressions :
- Variables
- Arithmetic operators
- Comments
- The `while` loop

### 1.3 The `for` Statement :
- Structure of the `for` loop
- Comparison between `for` and `while`

### 1.4 Symbolic Constants :
- Defining constants using `#define`

### 1.5 Character Input and Output :
- `getchar`
- `putchar`

### 1.6 Arrays :
- Array declaration
- Frequency counting examples

### 1.7 Functions :
- Function definitions
- Return values

### 1.8 Arguments - Call by Value :
- C passes function arguments by value
- Passing pointer values to allow indirect modification
- Difference between copying a value and accessing an object through a pointer

### 1.9 Character Arrays :
- Strings
- Null-terminated character arrays

### 1.10 External Variables and Scope :
- External variables
- Scope rules
- Storage duration

# Chapter : 2. Types, Operators, and Expressions

### 2.1 Variable Names :
- Naming rules and conventions

### 2.2 Data Types and Sizes :
- `char`
- `int`
- `float`
- `double`
- `short` and `long`

### 2.3 Constants :
- Integer constants
- Floating-point constants
- Character constants

### 2.4 Declarations :
- Variable declarations
- Initialization

### 2.5 Arithmetic Operators :
- `+ - * / %`

### 2.6 Relational and Logical Operators :
- `< > <= >= == !=`
- `&& || !`

### 2.7 Type Conversions :
- Implicit conversions
- Explicit casting

### 2.8 Increment and Decrement Operators :
- `++` and `--`

### 2.9 Bitwise Operators :
- `& | ^ ~ << >>`

### 2.10 Assignment Operators and Expressions :
- Assignment operator `=`
- Compound assignments (`+=`, `-=`, `*=`, `/=`)

### 2.11 Conditional Expressions :
- The ternary operator `?:`

### 2.12 Precedence and Order of Evaluation :
- Operator precedence
- Order of evaluation

# Chapter : 3. Control Flow

### 3.1 Statements and Blocks :
- Compound statements
- Braces `{}`

### 3.2 If-Else :
- Conditional execution

### 3.3 Else-If :
- Multi-way decision chains

### 3.4 Switch :
- `switch` statement
- `case` labels
- `default` case

### 3.5 Loops - While and For :
- `while`
- `for`

### 3.6 Do-While :
- Differences from `while`

### 3.7 Break and Continue :
- Loop control statements

### 3.8 Goto and Labels :
- Unconditional branching
- Restricted use cases

# Chapter : 4. Functions and Program Structure

### 4.1 Basics of Functions :
- Function definition
- Return values

### 4.2 Functions Returning Non-integers :
- Functions returning `float` and `double`

### 4.3 External Variables :
- Shared global variables

### 4.4 Scope Rules :
- Local vs. global scope

### 4.5 Header Files :
- Organization of declarations

### 4.6 Static Variables :
- Static local variables
- Static global variables

### 4.7 Register Storage-Class Specifier :
- Historical purpose and language constraints
- Why modern compilers usually manage CPU registers automatically

### 4.8 Block Structure :
- Variables inside blocks

### 4.9 Initialization :
- Variable initialization rules

### 4.10 Recursion :
- Recursive function calls

# Chapter : 5. Pointers and Arrays

### 5.1 Pointers and Addresses :
- Address concept
- `&` and `*` operators

### 5.2 Pointers and Function Arguments :
- Passing pointer values to functions for indirect access (C remains pass-by-value)

### 5.3 Pointers and Arrays :
- Fundamental relationship

### 5.4 Address Arithmetic :
- Pointer arithmetic

### 5.5 Character Pointers and Functions :
- String handling

### 5.6 Pointer Arrays; Pointers to Pointers :
- Arrays of pointers
- Double pointers

### 5.7 Multi-dimensional Arrays :
- Two-dimensional and higher arrays

### 5.8 Initialization of Pointer Arrays :
- String tables

### 5.9 Pointers vs. Multi-dimensional Arrays :
- Conceptual and practical differences

### 5.10 Command-line Arguments :
- `argc`
- `argv`

### 5.11 Pointers to Functions :
- Function pointers
- Callback mechanisms

# Chapter : 6. Structures

### 6.1 Basics of Structures :
- `struct` definition
- Member access

### 6.2 Structures and Functions :
- Passing structures to functions

### 6.3 Arrays of Structures :
- Structured data collections

### 6.4 Pointers to Structures :
- The `->` operator

### 6.5 Self-referential Structures :
- Linked lists

### 6.6 Table Lookup :
- Practical examples

### 6.7 Typedef :
- Type aliasing

### 6.8 Unions :
- Memory sharing

### 6.9 Bit-fields :
- Bit-level data representation

# Chapter : 7. Input and Output

### 7.1 Standard Input and Output :
- `stdin`
- `stdout`

### 7.2 Formatted Output - `printf` :
- Format control

### 7.3 Variable-length Argument Lists :
- Internal mechanics of `printf`

### 7.4 Formatted Input - `scanf` :
- Data input

### 7.5 File Access :
- `fopen`
- `fclose`

### 7.6 Error Handling :
- Error detection and reporting

### 7.7 Line Input and Output :
- `fgets`
- `fputs`

### 7.8 Miscellaneous Functions :
- Supporting I/O utilities

# Chapter : 8. The UNIX System Interface

> Note: This chapter covers operating-system interfaces (such as POSIX/UNIX APIs). These APIs are not part of the ISO C standard library and are platform-specific.

### 8.1 File Descriptors :
- `open`
- `close`

### 8.2 Low-level I/O - Read and Write :
- `read`
- `write`

### 8.3 Create, Close, and Unlink :
- File manipulation system calls

### 8.4 Random Access :
- `lseek`

### 8.5 Example - An Implementation of `fseek` :
- Low-level implementation example

# Chapter : 9. Dynamic Memory Management

### 9.1 Memory Layout and Object Lifetime :
- Typical process memory layout: text, data, BSS, heap, and stack
- Automatic, static, allocated, and thread storage durations
- Object lifetime, scope, and storage duration
- Stack and heap concepts (implementation-dependent details)

### 9.2 Dynamic Allocation Functions :
- `malloc`
- `calloc`
- `realloc`
- `free`
- Correct allocation-size calculations and multiplication overflow checks

### 9.3 Safe Allocation Patterns :
- Checking allocation failures
- Avoiding memory leaks and double-free errors
- Avoiding use-after-free and dangling pointers
- Ownership, borrowing conventions, and cleanup paths
- Setting pointers to `NULL` after release where appropriate

### 9.4 Alignment and Object Representation :
- `_Alignof` / `alignof` and `_Alignas` / `alignas`
- `max_align_t`
- Padding and alignment requirements
- Object representation and byte-wise inspection

### 9.5 Advanced Memory Concepts :
- Flexible array members
- Effective type and strict aliasing
- Pointer validity and lifetime rules
- Memory fragmentation and allocation strategies

# Chapter : 10. Preprocessor and Modular Programming

### 10.1 Preprocessor Directives :
- `#include`, `#define`, and `#undef`
- `#if`, `#ifdef`, `#ifndef`, `#elif`, and `#endif`
- `#error` and `#pragma`

### 10.2 Macros :
- Object-like and function-like macros
- Macro arguments, precedence, and side effects
- Stringification (`#`) and token pasting (`##`)
- Variadic macros
- Prefer functions, `const`, and `enum` where they are safer

### 10.3 Header File Design :
- Header guards and `#pragma once` portability considerations
- Public declarations vs. private implementation details
- Include dependencies and self-contained headers
- Forward declarations and incomplete types

### 10.4 Translation Units and Linkage :
- Source files and separate compilation
- External linkage and internal linkage
- `static` at file scope
- `extern` declarations and organizing one external definition per object or function
- Avoiding multiple-definition and unresolved-symbol errors

### 10.5 API and Module Design :
- Designing clear public interfaces
- Opaque pointers and encapsulation in C
- Initialization and destruction functions
- Error-return conventions and API documentation

# Chapter : 11. The C Standard Library

### 11.1 Common Utility Headers :
- `<stddef.h>`, `<stdint.h>`, and `<inttypes.h>`
- `<stdbool.h>` (and Boolean types in C23)
- `<limits.h>` and `<float.h>`
- `<errno.h>`, `<assert.h>`, and `<stddef.h>`

### 11.2 String and Memory Utilities :
- `strlen`, `strcmp`, `strncmp`, and `strchr`
- `memcpy`, `memmove`, `memset`, and `memcmp`
- Safe buffer sizing and null-termination
- Why `strncpy` is not a universal safe replacement for `strcpy`

### 11.3 Numeric Conversion and Formatting :
- `strtol`, `strtoul`, `strtod`, and related functions
- `snprintf` and formatted-output bounds
- Checking conversion errors and range limits
- Integer parsing and validation

### 11.4 Searching, Sorting, and Utilities :
- `qsort` and `bsearch`
- `rand` / `srand` limitations
- `exit`, `atexit`, and `abort`
- `getenv` and environment variables

### 11.5 Other Standard Library Areas :
- Mathematical functions in `<math.h>`
- Time and date functions in `<time.h>`
- Character classification in `<ctype.h>`
- Locale handling in `<locale.h>`
- Wide-character support

# Chapter : 12. Advanced C Language Features and Semantics

### 12.1 Qualifiers and Type Control :
- `const` and pointer-to-const vs. const pointer
- `volatile` and its legitimate use cases
- `restrict` and aliasing promises
- `signed`, `unsigned`, and integer conversion rules

### 12.2 Advanced Declarations and Types :
- `enum` and enumerator values
- `typedef` design practices
- Compound literals and designated initializers
- Flexible array members
- Variable Length Arrays (VLAs) and implementation support

### 12.3 Type-System and Generic Facilities :
- `_Generic` selection
- `_Static_assert` / `static_assert`
- `_Alignof` / `alignof` and `_Alignas` / `alignas`
- `_Atomic` and `_Thread_local` concepts
- C23 language additions and compatibility considerations

### 12.4 Expressions and Evaluation Rules :
- Integer promotions and usual arithmetic conversions
- Signed overflow and unsigned arithmetic
- Sequence points and unsequenced side effects
- Unspecified, implementation-defined, and undefined behavior
- Strict aliasing and effective type

### 12.5 Portability and Conformance :
- Hosted vs. freestanding implementations
- Compiler extensions vs. ISO C
- Feature-test macros and conditional compilation
- Writing code for C17 and C23 targets
- Checking compiler and library support before using newer features

# Chapter : 13. Data Structures - From Zero to Master

> Goal: Understand how data is organized, stored, accessed, modified, and managed in memory. Implement each structure in C, analyze its complexity, test its invariants, and know when to use it.

### 13.1 Introduction to Data Structures :
- What a data structure is and why data organization matters
- Abstract Data Types (ADTs) vs. concrete data structures
- Data structure interfaces, operations, and invariants
- Choosing a structure based on workload and constraints
- Time complexity, space complexity, and operation trade-offs
- Built-in C arrays and standard-library facilities vs. user-implemented containers

### 13.2 Memory and Representation Foundations :
- Contiguous vs. non-contiguous memory layouts
- Static storage, automatic storage, and dynamically allocated storage
- Stack and heap concepts and their implementation-dependent details
- Array indexing, pointer arithmetic, and object lifetime
- Ownership, borrowing conventions, and element lifetime in C APIs
- Alignment, padding, cache locality, and memory overhead
- Safe size calculations and allocation-failure handling

### 13.3 Arrays and Dynamic Arrays :
- One-dimensional and multidimensional arrays
- Fixed-size arrays and bounds management
- Dynamic arrays / vectors using `malloc`, `realloc`, and `free`
- Capacity vs. length and geometric growth strategies
- Insert, delete, append, resize, and access operations
- Amortized complexity of dynamic-array operations
- Sparse matrices and compressed representations
- Array-of-Structures (AoS) vs. Structure-of-Arrays (SoA)

### 13.4 Strings and Text Buffers :
- C strings and null termination
- Fixed-size character arrays vs. dynamically sized strings
- String builders and growable buffers
- Safe concatenation, slicing, searching, and comparison
- Text encoding basics: ASCII, UTF-8, and byte-oriented processing
- Buffer ownership, capacity, and overflow prevention

### 13.5 Linked Lists :
- Singly linked lists
- Doubly linked lists
- Circular linked lists
- Sentinel / dummy-node techniques
- Insert, delete, search, traversal, and reversal
- Head and tail management
- Intrusive linked lists and their trade-offs
- Skip lists as a probabilistic ordered structure
- Pointer ownership, node lifetime, and cycle-related bugs

### 13.6 Stacks :
- Last-In, First-Out (LIFO) principle
- Array-based and linked-list-based implementations
- Push, pop, peek, and is-empty operations
- Stack overflow and underflow handling
- Applications: expression evaluation, parsing, undo operations, and call-stack simulation

### 13.7 Queues, Deques, and Circular Buffers :
- First-In, First-Out (FIFO) principle
- Array-based and linked-list-based queues
- Circular queues and ring buffers
- Deques (double-ended queues)
- Enqueue, dequeue, front, rear, and capacity management
- Blocking vs. non-blocking queue concepts
- Producer-consumer use cases and thread-safety considerations

### 13.8 Hash Tables and Hash Maps :
- Key-value storage and hash functions
- Hash function properties and distribution
- Load factor, capacity, and resizing / rehashing
- Collision handling by separate chaining
- Open addressing: linear probing, quadratic probing, and double hashing
- Deletion markers (tombstones) and cluster management
- String and integer key hashing
- Hash-flooding risks and defensive design considerations
- Expected vs. worst-case complexity

### 13.9 Tree Fundamentals and Binary Trees :
- Tree terminology: root, parent, child, leaf, depth, and height
- Binary trees and common representations
- Preorder, inorder, postorder, and level-order traversal
- Recursive and iterative traversal implementations
- Binary Search Trees (BSTs)
- Search, insertion, deletion, minimum, and maximum
- Degenerate trees and worst-case behavior
- Tree invariants and validation

### 13.10 Balanced Search Trees :
- Why balancing is necessary
- AVL trees and height balancing
- Red-Black trees and color properties
- Rotations and rebalancing after updates
- Treaps and randomized balancing
- B-Trees and B+ Trees for storage and database indexes
- Comparing implementation complexity and operational guarantees

### 13.11 Heaps and Priority Queues :
- Complete binary tree representation in arrays
- Min-heaps and max-heaps
- Heapify, sift-up, and sift-down operations
- Insert, extract-min / extract-max, and peek
- Build-heap complexity
- Priority queue implementations and use cases
- Indexed heaps and decrease-key operations

### 13.12 Tries and Prefix Structures :
- Trie fundamentals and prefix search
- Insert, search, and delete operations
- Compressed / radix tries
- Ternary search trees (overview)
- Autocomplete, dictionaries, and routing-table use cases
- Memory-usage trade-offs and compact representations

### 13.13 Graph Data Structures :
- Vertices, edges, directed and undirected graphs
- Weighted and unweighted graphs
- Adjacency matrix representation
- Adjacency list representation
- Edge-list representation
- Compressed Sparse Row (CSR) representation
- Graph memory and performance trade-offs
- Handling disconnected graphs, self-loops, and parallel edges

### 13.14 Disjoint Set Union (Union-Find) :
- Set representatives and parent arrays
- Make-set, find, and union operations
- Path compression
- Union by rank and union by size
- Amortized complexity intuition
- Connected-component and spanning-tree applications

### 13.15 Advanced Range-Query Structures :
- Prefix sums as a foundational range-query technique
- Fenwick Tree (Binary Indexed Tree)
- Segment Trees
- Lazy propagation
- Sparse Tables for static range queries
- Interval trees and range-search concepts
- Coordinate compression as a supporting technique

### 13.16 Advanced and Specialized Data Structures :
- Monotonic stacks and monotonic queues as algorithmic structures
- Suffix arrays and suffix trees (conceptual and implementation overview)
- Bloom filters and false-positive trade-offs
- Count-Min Sketch and approximate frequency counting
- HyperLogLog and approximate cardinality estimation
- Persistent / immutable data structure concepts
- External-memory structures and disk-oriented indexing
- Choosing specialized structures only when workload justifies them

### 13.17 Generic and Reusable Data Structures in C :
- Designing an Abstract Data Type with a public header and private implementation
- Opaque structures and encapsulation using incomplete types
- Generic storage with `void *`
- Element-size-based containers and byte-wise storage
- Comparator, copy, and destructor callbacks using function pointers
- Ownership contracts: borrowed, transferred, copied, and owned elements
- Error codes, allocation failures, and cleanup APIs
- Iterator design and invalidation rules
- Type-safe wrappers and macro-based alternatives
- Documenting operation complexity and API guarantees

### 13.18 Data Structure Testing and Correctness :
- Defining and checking structural invariants
- Unit tests for every public operation
- Empty, singleton, duplicate, and boundary cases
- Randomized operation sequences and differential testing
- Memory checking with AddressSanitizer and Valgrind where supported
- Fuzzing parsers and complex container operations
- Testing allocation failures and partial initialization
- Measuring performance with representative workloads

### 13.19 Data-Oriented Design and Memory Efficiency :
- Cache lines, spatial locality, and temporal locality
- Pointer chasing vs. contiguous storage
- Pool allocators, arenas, and object reuse
- Memory fragmentation and allocation overhead
- AoS vs. SoA layouts
- False sharing considerations in concurrent structures
- Benchmark-driven selection rather than assuming one structure is always faster

### 13.20 Data Structures Projects - Beginner to Advanced :
- Beginner: fixed-size stack, queue, and dynamic array
- Beginner: singly linked list with complete CRUD operations
- Intermediate: doubly linked list, deque, and circular buffer library
- Intermediate: generic hash table with string keys
- Intermediate: binary search tree with iterative and recursive traversals
- Advanced: AVL tree or Red-Black tree implementation
- Advanced: binary heap and reusable priority queue
- Advanced: graph library supporting multiple graph representations
- Advanced: Union-Find, Fenwick Tree, and Segment Tree libraries
- Master-level: implement a reusable C containers library with tests, benchmarks, documentation, and clear ownership rules

### 13.21 Data Structures Mastery Checkpoint :
- [ ] Explain the difference between an ADT and its implementation
- [ ] Select an appropriate structure for a stated workload and justify the choice
- [ ] Implement arrays, dynamic arrays, linked lists, stacks, queues, and deques from scratch
- [ ] Implement and test a hash table with collision handling and resizing
- [ ] Implement binary trees, BSTs, heaps, and at least one balanced search tree
- [ ] Represent graphs using adjacency lists and matrices
- [ ] Implement Union-Find and range-query structures
- [ ] Design generic reusable containers using C interfaces and callbacks
- [ ] Explain time, space, memory-locality, and ownership trade-offs
- [ ] Test invariants, edge cases, failure paths, and memory safety
- [ ] Publish a documented container library with automated tests and benchmarks

# Chapter : 14. Algorithms - From Zero to Master

> Goal: Learn to design correct algorithms, prove why they work, analyze their cost, implement them safely in C, and select the right approach for unfamiliar problems.

### 14.1 Algorithmic Thinking and Problem Solving :
- What an algorithm is and how it differs from a program
- Translating a problem statement into precise inputs, outputs, and constraints
- Identifying assumptions, edge cases, and invalid inputs
- Decomposition, abstraction, and step-by-step solution design
- Pseudocode, flowcharts, and tracing by hand
- Correctness, termination, and loop invariants
- Brute-force solutions as a baseline before optimization

### 14.2 Complexity Analysis Fundamentals :
- Input size and counting primitive operations
- Time complexity and auxiliary space complexity
- Big-O, Big-Omega, and Big-Theta notation
- Best-case, average-case, and worst-case analysis
- Constant, logarithmic, linear, linearithmic, quadratic, and exponential growth
- Analyzing loops, nested loops, and conditionals
- Analyzing recursive algorithms
- Time-space trade-offs
- Complexity of common data structure operations

### 14.3 Mathematical Foundations for Algorithms :
- Logarithms, powers, and exponent rules
- Summations and common series
- Mathematical induction and proof by contradiction
- Counting principles and permutations / combinations
- Basic probability and expected value
- Recurrence relations
- Recursion trees and substitution method
- Master Theorem for common divide-and-conquer recurrences

### 14.4 Essential Problem-Solving Patterns :
- Frequency counting and hash-based lookup
- Two pointers and fast/slow pointers
- Sliding window
- Prefix sums and difference arrays
- Binary search on sorted data and on an answer space
- Sweep-line thinking
- Monotonic stack and monotonic queue patterns
- Interval merging and event sorting
- Coordinate compression
- Recognizing when a problem maps to a known pattern

### 14.5 Searching and Selection Algorithms :
- Linear search
- Binary search and boundary-focused variants
- Lower bound and upper bound concepts
- Search in rotated and partially ordered arrays
- Ternary search for suitable unimodal functions
- Hash-based search and indexed lookup
- Quickselect and selection of the k-th smallest / largest item
- Median and order-statistic concepts
- Correct handling of empty ranges and integer overflow in indices

### 14.6 Sorting Algorithms :
- Stability, in-place behavior, adaptiveness, and comparison sorting
- Bubble, selection, and insertion sort
- Shell sort overview
- Merge sort
- Quicksort and pivot selection strategies
- Heapsort
- Introsort and hybrid sorting concepts
- Counting sort, radix sort, and bucket sort
- External sorting for data larger than memory
- Lower bound for comparison-based sorting
- Choosing a sorting method based on input distribution and constraints
- Implementing comparators correctly in C and avoiding integer-overflow comparison bugs

### 14.7 Recursion and Divide-and-Conquer :
- Base cases and recursive state
- Recursion trees and stack-depth analysis
- Divide, solve, and combine strategy
- Merge sort and quicksort as examples
- Binary search as a divide-and-conquer method
- Closest-pair and other classic divide-and-conquer examples
- Recursion-to-iteration transformations
- Tail recursion concepts and why C does not guarantee tail-call optimization

### 14.8 Backtracking and Constraint Search :
- State-space trees and choices
- Choose, explore, and undo pattern
- Pruning impossible or redundant branches
- Permutations and combinations generation
- Subset sum and combination search
- N-Queens and Sudoku-style constraint problems
- Branch-and-bound concepts
- Avoiding excessive recursion depth and unnecessary copying in C

### 14.9 Greedy Algorithms :
- Greedy-choice property and optimal substructure
- Proving a greedy choice is safe
- Activity / interval scheduling
- Fractional knapsack
- Huffman coding
- Minimum spanning tree algorithms
- Deadline and resource scheduling examples
- Recognizing cases where a greedy strategy fails

### 14.10 Dynamic Programming :
- Overlapping subproblems and optimal substructure
- Memoization (top-down) and tabulation (bottom-up)
- Defining states, transitions, base cases, and evaluation order
- One-dimensional and two-dimensional DP
- Fibonacci and grid-path examples
- 0/1 knapsack and unbounded knapsack
- Longest Common Subsequence (LCS)
- Longest Increasing Subsequence (LIS)
- Edit distance
- Coin change and subset-sum problems
- Interval DP and tree DP
- Bitmask DP and digit DP (advanced)
- Space optimization and reconstructing an optimal solution
- Proving state correctness and analyzing transition cost

### 14.11 Graph Algorithms - Core :
- Graph modeling and choosing a representation
- Breadth-First Search (BFS)
- Depth-First Search (DFS)
- Connected components and reachability
- Cycle detection in directed and undirected graphs
- Topological sorting
- Bipartite graph checking
- Shortest paths in unweighted graphs
- Complexity analysis using vertices and edges

### 14.12 Graph Algorithms - Advanced :
- Dijkstra's shortest-path algorithm
- Bellman-Ford algorithm
- Floyd-Warshall all-pairs shortest paths
- Minimum Spanning Trees: Kruskal and Prim
- Strongly Connected Components: Kosaraju and Tarjan
- Bridges and articulation points
- Disjoint Set Union in graph algorithms
- Directed Acyclic Graph (DAG) shortest paths
- Maximum flow and minimum cut concepts
- Network flow algorithms such as Edmonds-Karp and Dinic
- Matching in bipartite graphs (advanced overview)

### 14.13 String and Pattern-Matching Algorithms :
- Naive pattern matching
- Prefix function and Knuth-Morris-Pratt (KMP)
- Z algorithm
- Rabin-Karp and rolling hash
- Trie-based dictionary and prefix search
- Longest common prefix and substring concepts
- Suffix arrays and longest common prefix arrays
- Aho-Corasick multi-pattern matching (advanced)
- String hashing limitations and collision considerations

### 14.14 Number-Theoretic Algorithms :
- Greatest Common Divisor (Euclidean algorithm)
- Least Common Multiple and overflow-safe calculations
- Sieve of Eratosthenes
- Prime testing and factorization fundamentals
- Fast exponentiation / binary exponentiation
- Modular arithmetic and modular inverse concepts
- Extended Euclidean algorithm
- Combinatorics under a modulus
- Bit manipulation techniques and subset enumeration

### 14.15 Randomized, Amortized, and Online Algorithms :
- Randomized algorithm concepts and expected complexity
- Randomized quicksort and randomized selection
- Reservoir sampling
- Hashing-based randomized techniques
- Amortized analysis: aggregate, accounting, and potential methods
- Dynamic-array growth as an amortized example
- Online algorithms and competitive-analysis intuition
- Deterministic vs. randomized guarantees

### 14.16 Advanced Algorithm Design Topics :
- Approximation algorithms and approximation ratios
- Heuristics vs. algorithms with correctness guarantees
- Local search and metaheuristic concepts
- Parameterized algorithms and fixed-parameter tractability
- Meet-in-the-middle techniques
- Bitset optimization
- Sparse vs. dense problem strategies
- Offline query processing and Mo's algorithm (advanced)
- Computational geometry fundamentals: orientation, segment intersection, and convex hull
- Parallel algorithm concepts and work / span analysis

### 14.17 Algorithm Correctness and Proof Techniques :
- Preconditions, postconditions, and loop invariants
- Induction-based correctness proofs
- Exchange arguments for greedy algorithms
- Optimal-substructure proofs for dynamic programming
- Proving graph traversal and shortest-path properties
- Counterexamples and adversarial inputs
- Distinguishing empirical testing from a correctness proof

### 14.18 Implementing Algorithms Safely in C :
- Choosing suitable integer types and checking arithmetic overflow
- Safe array indexing and bounds validation
- Allocation-size overflow checks
- Avoiding signed-overflow undefined behavior
- Managing recursion depth and stack consumption
- Designing reusable comparator and callback interfaces
- Separating algorithm logic from input/output code
- Returning explicit error statuses and handling allocation failures
- Documenting complexity and input constraints

### 14.19 Algorithm Testing and Benchmarking :
- Unit tests and known-answer test cases
- Boundary, duplicate, sorted, reverse-sorted, and random inputs
- Adversarial inputs and worst-case testing
- Differential testing against a simple reference implementation
- Randomized testing with reproducible seeds
- Benchmark methodology and input-size scaling
- Profiling before optimization
- Verifying both output correctness and resource usage

### 14.20 Algorithms Projects - Beginner to Master :
- Beginner: implement linear search, binary search, and elementary sorting algorithms
- Beginner: build frequency counters, prefix sums, and two-pointer solutions
- Intermediate: implement merge sort, quicksort, heapsort, and quickselect
- Intermediate: solve recursion, backtracking, and greedy scheduling problems
- Intermediate: implement classic dynamic programming problems with memoization and tabulation
- Advanced: build a graph algorithms library with BFS, DFS, shortest paths, and MST algorithms
- Advanced: implement KMP, Z algorithm, and rolling-hash pattern matching
- Advanced: solve range-query problems using Fenwick Trees and Segment Trees
- Master-level: create a tested algorithm library with complexity documentation, benchmarks, and reference implementations
- Master-level: complete a capstone combining graphs, dynamic programming, memory-efficient data structures, and robust C engineering

### 14.21 Algorithms Mastery Checkpoint :
- [ ] Convert an unfamiliar problem into precise constraints and an algorithmic model
- [ ] Analyze time and space complexity of iterative and recursive solutions
- [ ] Use recurrence relations and basic proof techniques
- [ ] Recognize two pointers, sliding window, prefix sums, and binary-search patterns
- [ ] Implement and compare searching and sorting algorithms
- [ ] Design solutions using divide-and-conquer, backtracking, and greedy methods
- [ ] Define valid states and transitions for dynamic programming problems
- [ ] Implement core and advanced graph algorithms and justify their complexity
- [ ] Implement string and number-theoretic algorithms
- [ ] Explain randomized, amortized, approximation, and online algorithm concepts
- [ ] Prove correctness for non-trivial algorithms, not only test sample inputs
- [ ] Implement algorithms safely in C and benchmark them on representative workloads
- [ ] Maintain a portfolio of progressively harder, independently solved problems

# Chapter : 15. Compilation, Linking, and Executable Files

### 15.1 The Build Pipeline :
- Preprocessing
- Compilation to assembly
- Assembling to object files
- Linking object files and libraries
- Inspecting intermediate build artifacts

### 15.2 Compiler Fundamentals :
- GCC and Clang
- Compiler versions and target platforms
- Selecting the language standard with `-std=`
- Compiler diagnostics and warning levels

### 15.3 Linking :
- Static and dynamic libraries
- Symbol resolution and name mangling distinction
- Shared-library loading and runtime paths
- Link order and unresolved symbols

### 15.4 Binary and Object-File Basics :
- Executable formats such as ELF and PE/COFF
- Sections, symbols, and relocation concepts
- Inspecting binaries with `file`, `nm`, `objdump`, and `readelf` where available

### 15.5 Cross-Compilation :
- Host vs. target architecture
- Target triples and sysroots
- Cross-compilers and target libraries
- Build configuration for another operating system or processor

# Chapter : 16. Build Systems and Project Organization

### 16.1 Professional Project Layout :
- `src/`, `include/`, `tests/`, `docs/`, and `examples/`
- Separating interface from implementation
- Configuration files and generated build directories
- Naming conventions and consistent formatting

### 16.2 Make and Makefiles :
- Targets, prerequisites, and recipes
- Variables, pattern rules, and automatic variables
- Header dependencies and incremental builds
- Debug and release build configurations

### 16.3 CMake :
- `CMakeLists.txt` and project configuration
- Targets, include directories, and linked libraries
- Generator-based builds
- Debug/Release configurations and installation rules
- Testing integration with CTest

### 16.4 Dependencies and Packaging :
- Static vs. shared library dependencies
- Package discovery and `pkg-config`
- Reproducible builds and dependency versions
- Installation, distribution, and release artifacts

# Chapter : 17. Debugging, Testing, and Code Quality

### 17.1 Debugging with GDB :
- Breakpoints and watchpoints
- Stepping through code
- Inspecting variables, pointers, and memory
- Call stack and backtrace analysis
- Core dumps and crash investigation

### 17.2 Compiler Diagnostics :
- `-Wall`, `-Wextra`, and `-Wpedantic`
- Conversion, shadowing, and prototype warnings
- Treating warnings as issues and understanding false positives
- Debug information with `-g`

### 17.3 Runtime Analysis :
- AddressSanitizer (ASan)
- UndefinedBehaviorSanitizer (UBSan)
- LeakSanitizer where supported
- Valgrind Memcheck where supported
- ThreadSanitizer for data-race detection where supported

### 17.4 Testing Strategies :
- Unit, integration, and end-to-end testing
- Test cases, fixtures, and assertions
- Boundary, invalid-input, and failure-path testing
- Regression testing and test coverage
- Test-driven development fundamentals

### 17.5 Static Analysis and Fuzzing :
- Static analyzers and compiler analysis
- clang-tidy applicability and C-focused alternatives
- Fuzz testing and sanitizers
- Reproducing, minimizing, and documenting bugs

# Chapter : 18. Linux and POSIX Systems Programming

### 18.1 Processes and Programs :
- Process IDs and process lifecycle
- `fork`, `exec`, and `wait` / `waitpid`
- Exit status and process termination
- Environment and command-line arguments

### 18.2 Files and Directories :
- File descriptors and file offsets
- `open`, `read`, `write`, and `close`
- `stat`, permissions, and directory traversal
- Partial reads/writes and interrupted system calls

### 18.3 Signals and Inter-Process Communication :
- Signal concepts and safe signal handling
- Pipes and named pipes (FIFOs)
- Shared memory and memory-mapped files
- Message queues and other IPC mechanisms

### 18.4 Memory and System Interfaces :
- `mmap` and `munmap`
- Resource limits and process resource usage
- Error reporting with `errno` and return values
- System calls vs. standard library functions

### 18.5 POSIX Portability :
- POSIX APIs vs. ISO C APIs
- Feature-test macros
- Man pages and API contracts
- Platform-specific alternatives and conditional compilation

# Chapter : 19. Multithreading and Concurrency

### 19.1 Concurrency Fundamentals :
- Processes vs. threads
- Shared and thread-local data
- Race conditions and data races
- Thread safety and reentrancy

### 19.2 POSIX Threads (Pthreads) :
- Creating and joining threads
- Passing arguments and returning results
- Thread attributes and detached threads
- Thread cancellation considerations

### 19.3 Synchronization :
- Mutexes and condition variables
- Read-write locks and semaphores
- Deadlocks, livelocks, and starvation
- Lock ordering and critical sections

### 19.4 C11/C17/C23 Concurrency Facilities :
- `<threads.h>` availability and portability
- Atomic types and `<stdatomic.h>`
- Memory ordering concepts
- Acquire/release and sequential consistency
- Choosing synchronization over unsafe shared-state access

# Chapter : 20. Network Programming

### 20.1 Networking Fundamentals :
- Client-server architecture
- IP addresses, ports, DNS, and network byte order
- TCP vs. UDP
- Basic protocol framing and serialization

### 20.2 Socket Programming :
- `socket`, `bind`, `listen`, and `accept`
- `connect`, `send`, and `recv`
- Closing sockets and handling errors
- Partial sends/receives and connection lifecycle

### 20.3 Robust Network Applications :
- Timeouts and non-blocking I/O
- `select`, `poll`, and platform-specific event APIs
- Handling multiple clients
- Message boundaries and input validation
- Basic TLS concepts and using established TLS libraries

### 20.4 Network Project Design :
- Protocol specification
- Client/server separation
- Logging and diagnostics
- Graceful shutdown and resource cleanup

# Chapter : 21. Secure and Reliable C Programming

### 21.1 Input and Buffer Safety :
- Bounds checking and buffer sizing
- Input validation and parsing
- Format-string vulnerabilities
- Avoiding unsafe assumptions about strings and arrays

### 21.2 Integer and Pointer Safety :
- Integer overflow and underflow
- Signed/unsigned conversion hazards
- Pointer lifetime and bounds
- Null, invalid, and misaligned pointer handling

### 21.3 Undefined Behavior and Defensive Coding :
- Common sources of undefined behavior
- Initialization and error-path discipline
- Avoiding uninitialized reads
- Defensive checks without hiding programming defects

### 21.4 Secure Development Practices :
- Least privilege and secure defaults
- Handling secrets and sensitive buffers
- Secure random-number generation through suitable platform APIs
- Dependency review and vulnerability response
- Applying SEI CERT C rules and recommendations

### 21.5 Reliability Engineering :
- Fault handling and graceful degradation
- Logging, diagnostics, and observability
- Resource limits and cleanup guarantees
- Defensive API contracts and failure testing

# Chapter : 22. Performance Engineering and Optimization

### 22.1 Performance Fundamentals :
- Algorithmic complexity vs. measured performance
- CPU, memory, I/O, and latency bottlenecks
- Cache locality and data layout
- Branching and allocation overhead

### 22.2 Profiling and Benchmarking :
- Establishing repeatable benchmarks
- Profilers such as `perf` where available
- Sampling vs. instrumentation
- Flame graphs and hotspot identification
- Avoiding misleading microbenchmarks

### 22.3 Optimization Techniques :
- Choosing suitable algorithms and data structures
- Reducing unnecessary allocations and copies
- Cache-friendly data structures
- Compiler optimization levels and their trade-offs
- Link-time optimization and profile-guided optimization concepts

### 22.4 Correctness While Optimizing :
- Preserve behavior and test coverage
- Measure before and after changes
- Understand aliasing and compiler assumptions
- Avoid premature optimization

# Chapter : 23. Embedded C and Hardware-Oriented Programming

### 23.1 Embedded Systems Fundamentals :
- Microcontrollers, memory maps, and peripheral registers
- Bare-metal vs. RTOS-based applications
- Cross-compilation and target toolchains
- Startup code and linker scripts

### 23.2 Hardware Interfaces :
- GPIO and timers
- UART, SPI, and I2C
- ADC and PWM
- Interrupts and interrupt-service routines
- DMA concepts

### 23.3 Hardware-Specific C :
- `volatile` for appropriate memory-mapped I/O cases
- Bit masks and register manipulation
- Alignment, endianness, and fixed-width integer types
- Critical sections and interrupt-safe code

### 23.4 RTOS and Embedded Quality :
- Tasks, scheduling, and priorities
- Queues, semaphores, and mutexes
- Stack sizing and timing constraints
- Watchdogs and fault recovery
- MISRA C concepts and static analysis

# Chapter : 24. Software Engineering Practices for C Developers

### 24.1 Version Control with Git :
- Repositories, commits, branches, and merges
- Pull requests and code review
- Tags, releases, and change history
- `.gitignore` and clean repository structure

### 24.2 Code Design and Maintainability :
- Modular architecture and separation of concerns
- Naming, formatting, and coding conventions
- Documentation and API contracts
- Refactoring and technical debt

### 24.3 Team Development :
- Code reviews and collaborative workflows
- Issue tracking and task breakdown
- Design discussions and technical documentation
- Giving and responding to review feedback

### 24.4 Continuous Integration :
- Automated builds and tests
- Multi-compiler and multi-standard checks
- Static analysis and sanitizer jobs
- Release automation and build artifacts

### 24.5 Professional Delivery :
- Semantic versioning concepts
- Changelogs and release notes
- Licensing and third-party notices
- Reproducible builds and deployment documentation

# Chapter : 25. Specialization Tracks

### 25.1 Systems Software Developer :
- Linux/POSIX programming
- Processes, threads, signals, and IPC
- Filesystems and system utilities
- Performance, debugging, and binary formats

### 25.2 Embedded Systems Engineer :
- Microcontrollers and peripheral drivers
- Bare-metal C and RTOS
- Interrupts, DMA, and hardware communication
- Real-time constraints and safety standards

### 25.3 Networking and Infrastructure Developer :
- TCP/UDP socket programming
- Concurrent servers and protocol design
- Reliability, timeouts, and observability
- Secure network communication

### 25.4 Libraries and Developer Tools Engineer :
- Reusable C libraries and stable APIs
- Cross-platform builds and ABI compatibility
- Parsers, compilers, and command-line tools
- Packaging, documentation, and testing

### 25.5 Performance-Critical Software Developer :
- Profiling and cache-aware design
- Low-latency and high-throughput applications
- Memory allocators and data-oriented design
- Benchmarking and platform optimization

# Chapter : 26. Practical Projects and Engineering Portfolio

### 26.1 Beginner Projects :
- Command-line calculator
- Unit converter and text analyzer
- Student or inventory management system
- File-based contact book

### 26.2 Intermediate Projects :
- Dynamic array and string library
- Linked-list, stack, and queue library
- Hash table and binary search tree
- CSV/INI parser and log-file analyzer
- Binary file reader and writer

### 26.3 Advanced Projects :
- File compression/decompression utility
- Custom memory allocator
- Multithreaded file search/indexing tool
- Mini command-line shell
- TCP client/server chat application

### 26.4 Specialization Capstone Projects :
- Linux system monitoring utility
- Multi-client network server
- Reusable cross-platform C library
- Embedded sensor and control application
- RTOS-based task-monitoring project

### 26.5 Professional Project Requirements :
- Clear requirements and documented design
- Modular source code and public headers
- Build instructions using Make or CMake
- Automated tests and sample test data
- Compiler warnings and static/runtime analysis
- Error handling and memory-cleanup strategy
- README, license, changelog, and usage examples
- Git history that demonstrates incremental development

# Chapter : 27. Learning Roadmap and Competency Checkpoints

### 27.1 Stage One - Language Foundations :
- Complete Chapters 1-8
- Solve exercises without copying solutions
- Explain pointers, arrays, functions, structures, and file I/O
- Build small command-line applications

### 27.2 Stage Two - Advanced C :
- Complete Chapters 9-12
- Implement dynamic data structures
- Explain object lifetime, undefined behavior, and linkage
- Use the standard library confidently

### 27.3 Stage Three - Core Computer Science :
- Complete Chapters 13-14
- Implement and compare common data structures and algorithms
- Analyze time and space complexity
- Test edge cases and invalid inputs

### 27.4 Stage Four - Professional Toolchain :
- Complete Chapters 15-17
- Build multi-file projects with Make or CMake
- Debug a crash with GDB
- Run sanitizers and automated tests

### 27.5 Stage Five - Systems and Specialization :
- Study the relevant parts of Chapters 18-25
- Complete at least two substantial projects
- Demonstrate portability, reliability, and maintainability

### 27.6 Stage Six - Portfolio and Continuous Learning :
- Complete a documented capstone project
- Publish source code and build instructions
- Review and improve code based on feedback
- Read technical documentation and standards regularly

### 27.7 Professional Readiness Checklist :
- [ ] Write and organize multi-file C applications
- [ ] Explain pointers, lifetime, alignment, and memory ownership
- [ ] Use dynamic allocation without leaks or invalid access
- [ ] Design and implement common data structures
- [ ] Compile and link projects with GCC or Clang
- [ ] Use Make or CMake for repeatable builds
- [ ] Debug with GDB and analyze memory errors
- [ ] Write automated tests and handle failures
- [ ] Use Git and participate in code reviews
- [ ] Understand the boundary between ISO C and platform APIs
- [ ] Complete at least one specialization capstone project

# Appendices

### Appendix A - Reference Manual :
- Lexical structure
- Syntax
- Semantics
- Types, declarations, expressions, and statements
- Standard-version differences and implementation limits

### Appendix B - Standard Library :
- Standard I/O library
- String handling functions
- Mathematical functions
- Utility routines
- Memory allocation and conversion functions
- Integer, time, diagnostics, and assertion facilities

### Appendix C - Compiler and Build Command Reference :

#### C.1 Strict C17 Build Example :
```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow \
    -Wstrict-prototypes -Wmissing-prototypes -g -O0 \
    src/*.c -Iinclude -o app
```

#### C.2 C23 Build Example :
```bash
gcc -std=c23 -Wall -Wextra -Wpedantic -g src/*.c -Iinclude -o app
```

#### C.3 Address and Undefined-Behavior Sanitizers :
```bash
gcc -std=c17 -g -O1 -fno-omit-frame-pointer \
    -fsanitize=address,undefined src/*.c -Iinclude -o app
```

#### C.4 POSIX Threads Build Example :
```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -pthread src/*.c -o app
```

> Compiler options and sanitizer availability vary by compiler, operating system, and version. These examples use POSIX-style shell line continuations; on Windows PowerShell, run each command on one line or use PowerShell backtick continuations. Start with warnings and debug builds; enable optimization and platform-specific tools deliberately.

### Appendix D - Recommended Development Tools :

#### D.1 Compilers and Build Tools :
- GCC: https://gcc.gnu.org/
- Clang/LLVM: https://clang.llvm.org/
- Make: https://www.gnu.org/software/make/
- CMake: https://cmake.org/

#### D.2 Debugging and Analysis :
- GDB: https://www.gnu.org/software/gdb/
- AddressSanitizer: https://clang.llvm.org/docs/AddressSanitizer.html
- UndefinedBehaviorSanitizer: https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html
- Valgrind: https://valgrind.org/
- Linux perf: https://perf.wiki.kernel.org/

#### D.3 Version Control and Collaboration :
- Git: https://git-scm.com/doc
- GitHub Docs: https://docs.github.com/

#### D.4 System and API Documentation :
- Linux man-pages: https://www.kernel.org/doc/man-pages/
- The Open Group Base Specifications: https://pubs.opengroup.org/onlinepubs/9699919799/
- POSIX programmer's reference via system manual pages

### Appendix E - Standards and Learning References :

#### E.1 C Language Standards :
- ISO/IEC 9899:2024 (C23): https://www.iso.org/standard/82075.html
- ISO C Working Group WG14: https://www.open-std.org/jtc1/sc22/wg14/
- GCC C language status: https://gcc.gnu.org/projects/c-status.html

#### E.2 Language Reference and Library :
- cppreference - C language: https://en.cppreference.com/w/c
- GNU C documentation: https://gcc.gnu.org/onlinedocs/gcc/
- Clang documentation: https://clang.llvm.org/docs/

#### E.3 Secure Coding :
- SEI CERT C Coding Standard: https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/

#### E.4 How to Use These References :
- Use the ISO standard and WG14 documents for normative language details.
- Use compiler documentation to verify implementation and version support.
- Use platform manuals for POSIX, Linux, and embedded APIs.
- Treat examples from older books as learning material and verify them against the C version you target.

### Appendix F - Important Notes About the C Language :

#### F.1 ISO C vs. Platform APIs :
- ISO C defines the language and standard library.
- POSIX, Linux, Windows, and microcontroller SDKs provide additional platform APIs.
- Do not assume that a UNIX system call is available on every C implementation.

#### F.2 C Standard Versions :
- C90/C95: foundational standardized C versions
- C99: widely used modern language features
- C11: atomics, threads support, and additional language facilities
- C17: defect-correcting revision of C11
- C23: the current published ISO C edition, ISO/IEC 9899:2024
- C2y: work toward a future revision; do not treat draft features as portable C23

#### F.3 Learning Advice :
- Learn one concept at a time and write code from memory.
- Compile with warnings enabled and understand every warning.
- Prefer small, testable functions and explicit ownership rules.
- Read compiler and API documentation instead of relying only on tutorials.
- Do not claim professional proficiency based only on finishing a book; demonstrate it through tested projects and code reviews.

---


---

<h3 align="center">> The END <</h3>

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

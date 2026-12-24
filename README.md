# ALMA Coursework

My work for the MSc in **Algorithms, Logic and Discrete Mathematics (ALMA)**, a joint programme of the National and Kapodistrian University of Athens (NKUA) and the National Technical University of Athens (NTUA).

## Courses

Select a course to open its repository or an assignment number to read the PDF. The course repositories contain the latest versions of the work collected here.

| Course | Selected topics | Assignments (PDF) |
| :--- | :--- | :--- |
| [Algorithms and Complexity](https://github.com/maria-zaza/algorithms-and-complexity) | Data structures, greedy algorithms and network flows | [1](https://github.com/maria-zaza/algorithms-and-complexity/blob/main/theoretical-assignments/Algorithms_1.pdf) · [2](https://github.com/maria-zaza/algorithms-and-complexity/blob/main/theoretical-assignments/Algorithms_2.pdf) |
| [Approximation Algorithms](https://github.com/maria-zaza/approximation-algorithms) | LP relaxations, primal–dual methods and randomized rounding | [1](https://github.com/maria-zaza/approximation-algorithms/blob/main/theoretical-assignments/Assignment-1.pdf) · [2](https://github.com/maria-zaza/approximation-algorithms/blob/main/theoretical-assignments/Assignment-2.pdf) · [3](https://github.com/maria-zaza/approximation-algorithms/blob/main/theoretical-assignments/Assignment-3.pdf) |
| [Blockchain Foundations](https://github.com/maria-zaza/blockchain-foundations-theory) | Merkle trees, Byzantine consensus and the [Marabu project](https://github.com/maria-zaza/blockchain-foundations) | [1](https://github.com/maria-zaza/blockchain-foundations-theory/blob/main/theoretical-assignments/Assignment-1.pdf) · [2](https://github.com/maria-zaza/blockchain-foundations-theory/blob/main/theoretical-assignments/Assignment-2.pdf) · [3](https://github.com/maria-zaza/blockchain-foundations-theory/blob/main/theoretical-assignments/Assignment-3.pdf) · [4](https://github.com/maria-zaza/blockchain-foundations-theory/blob/main/theoretical-assignments/Assignment-4.pdf) |
| [Computational Geometry](https://github.com/maria-zaza/computational-geometry) | Convex hulls, geometric predicates and polytope volume | [1](https://github.com/maria-zaza/computational-geometry/blob/main/theoretical-assignments/Assignment-1.pdf) · [2](https://github.com/maria-zaza/computational-geometry/blob/main/theoretical-assignments/Assignment-2.pdf) · [3](https://github.com/maria-zaza/computational-geometry/blob/main/theoretical-assignments/Assignment-3.pdf) |
| [Graph Theory](https://github.com/maria-zaza/graph-theory) | Connectivity, graph minors, matchings and planarity | [1](https://github.com/maria-zaza/graph-theory/blob/main/theoretical-assignments/Assignment-1.pdf) · [2](https://github.com/maria-zaza/graph-theory/blob/main/theoretical-assignments/Assignment-2.pdf) · [3](https://github.com/maria-zaza/graph-theory/blob/main/theoretical-assignments/Assignment-3.pdf) |
| [Recursion Theory](https://github.com/maria-zaza/recursion-theory) | Turing machines, decidability and recursively enumerable languages | [1](https://github.com/maria-zaza/recursion-theory/blob/main/theoretical-assignments/Assignment-1.pdf) |
| [Stochastic Processes](https://github.com/maria-zaza/stochastic-processes) | Gaussian processes, Markov chains, stopping times and martingales | [1](https://github.com/maria-zaza/stochastic-processes/blob/main/theoretical-assignments/Assignment-1.pdf) · [2](https://github.com/maria-zaza/stochastic-processes/blob/main/theoretical-assignments/Assignment-2.pdf) · [3](https://github.com/maria-zaza/stochastic-processes/blob/main/theoretical-assignments/Assignment-3.pdf) · [4](https://github.com/maria-zaza/stochastic-processes/blob/main/theoretical-assignments/Assignment-4.pdf) |

## Selected implementations

- **[Electric Scooter](https://github.com/maria-zaza/algorithms-and-complexity/blob/main/programming-assignments/assignment-1/electric-scooter/main.cpp)** and **[Christmas Bonus](https://github.com/maria-zaza/algorithms-and-complexity/blob/main/programming-assignments/assignment-1/christmas-bonus/main.cpp)** · C++  
  The first solution combines prefix sums with a sparse table for constant-time range minimum queries. The second uses two passes of the longest increasing subsequence algorithm.
- **[Geometric predicates and convex hulls](https://github.com/maria-zaza/computational-geometry/blob/main/programming-assignments/assignment-2/assignment2.cpp)** · C++ and CGAL  
  I compare how arithmetic precision affects orientation tests and benchmark three convex hull algorithms on different point distributions.
- **[Polytope volume](https://github.com/maria-zaza/computational-geometry/tree/main/programming-assignments/assignment-2/assignment-3)** · C++, CGAL and volesti  
  I compare the accuracy and running time of triangulation, deterministic approximation and randomized volume estimation in dimensions 3 to 20.
- **[Marabu node and miner](https://github.com/maria-zaza/blockchain-foundations)** · TypeScript and C++20  
  Our team built a peer-to-peer node that validates transactions and blocks, tracks unspent outputs and works with a multithreaded miner.

## Research presentations

### [Steiner Tree Approximation via Iterative Randomized Rounding](https://github.com/maria-zaza/approximation-algorithms/blob/main/presentations/Steiner-Tree-Iterative-Randomized-Rounding.pdf)

**Approximation Algorithms** · PDF

How can we connect a set of terminals at low cost when the tree may also use intermediate vertices? These slides explain the linear programming relaxation and rounding algorithm of Byrka, Grandoni, Rothvoss and Sanità.

### [Randomized Geometric Tools for Anomaly Detection in Stock Markets](https://github.com/maria-zaza/computational-geometry/blob/main/presentations/Randomized-Geometric-Tools-for-Anomaly-Detection-in-Stock-Markets.pdf)

**Computational Geometry** · PDF

How can we measure the low-volatility anomaly across a space of portfolios? These slides explore the geometric model and randomized sampling methods of Bachelard, Chalkis, Fisikopoulos and Tsigaridas.

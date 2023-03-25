## L01 - Asymptotic Analysis

Formal Definitions
- O-notation [Upper Bound]
  - $f(n) = O(g(n)) \iff c, n_0 > 0$ such that $0 \leq f(n) \leq cg(n)$ for all $n \geq n_0$
- $\Omega$-notation [Lower Bound]
  - $f(n) = \Omega(g(n)) \iff c,n_0 > 0$ such that $0 \leq cg(n) \leq f(n)$ for all $n \geq n_0$
- $\Theta$-notation [Tight Bounds]
  - $f(n) = \Theta(g(n)) \iff c_1,c_2, n_0 > 0$ such that $0 \leq c_1g(n) \leq f(n) \leq c_2g(n)$ for all $n \geq n_0$
- $o$-notation and $\omega$-notation
  - Replace $\leq$ and $\geq$ with $<$ and $>$ between the two functions
- $\Theta(g(n)) = O(g(n)) \cap \Omega(g(n))$ [Proof: Tutorial 1]

Limits
- Refer to Math Cheatsheet Limits Section

Properties (where $X \in \lbrace O, \Theta, \Omega, o, \omega \rbrace$)
- Transitivity
  - $f(n) = \Theta(g(n)) \; \And \; g(n) = \Theta(h(n)) \implies f(n) = \Theta(h(n))$
  - In general: $f(n) = X(g(n)) \And g(n) = X(h(n)) \implies f(n) = X(h(n))$
- Reflexivity
  - In general: $f(n) = X(f(n))$
- Symmetry
  - In general: $f(n) = \Theta(g(n)) \iff g(n) = \Theta(f(n))$
- Complementarity
  - $f(n) = O(g(n)) \iff g(n) = \Omega(f(n))$
  - $f(n) = o(g(n)) \iff g(n) = \omega(f(n))$

## L02 - Recurrences & Master Theorem

Analysis & Forming Recurrences
- Merge Sort Example:

| Runtime     | Step        |
| ----------- | ----------- |
| $T(n)$      | Merge-Sort$A[1\ldotp\ldotp n]$|
| $\Theta(1)$ | 1. If $n =1$, done |
| $2T(n/2)$   | 2. Recursively sort $A[1\ldotp\ldotp \lceil n/2 \rceil$ and $A[\lceil n/2 \rceil + 1 \ldotp\ldotp n]$|
| $\Theta(n)$ | 3. <em>"Merge"</em> the $2$ sorted lists |

$$\therefore T(n) = \begin{cases}
    \Theta(1) & \text{if} \;n = 1 \\
    2T(\frac{n}{2}) + \Theta(n) & \text{if} \; n > 1
\end{cases}$$

Telescoping Method
- For any sequence $a_0, a_1, \dotsc, a_n, \sum\limits_{k = 0}^{n - 1}(a_k - a_{k+1}) = a_0 - a_n$
- Example 1: $\sum\limits_{k=1}^{n-1} \frac{1}{k(k+1)} = \sum\limits_{k=1}^{n-1} (\frac{1}{k} - \frac{1}{k+1}) = 1 - \frac{1}{n}$
- Example 2:
$$T(n) = 2T(n/2) + n$$

$$log(n) \begin{cases} \implies \frac{T(n)}{n} = \cancel{\frac{T(n/2)}{n/2}} + 1 \\
\implies \cancel{\frac{T(n/2)}{n/2}} = \cancel{\frac{T(n/4)}{n/4}} + 1 \\
\implies \cancel{\frac{T(n/4)}{n/4}} = \cancel{\frac{T(n/8)}{n/8}} + 1 \\
\implies \cdots \\
\implies \cancel{\frac{T(2)}{2}} = \frac{T(1)}{1} + 1
\end{cases}$$

$$\therefore \frac{T(n)}{n} = \frac{T(1)}{1} + log(n)$$

$$\therefore T(n) = O(nlog(n))$$
- In general, we wish to express:<br>
$T(n) = a^k\cdot T(\frac{n}{a}) + f(n)$ as $\frac{T(n)}{n^k} = \frac{T(\frac{n}{a})}{(\frac{n}{a})^k} + \frac{f(n)}{n^k}$

Recursion Tree
- Expand the tree, take $(\sum{leaves}) \times height$

Master Theorem
- Given $T(n) = aT(n/b) + f(n)$
- Case 1: $
\\ f(n) = O(n^{log_ba-\epsilon}), \; \epsilon > 0
\\ T(n) = \Theta(n^{log_ba})
$
- Case 2: $
\\ f(n) = \Theta(n^{log_ba}log^kn), \; k \geq 0
\\ T(n) = \Theta(n^{log_ba}log^{k+1}n)
$
- Case 3: $
\\ f(n) = \Omega(n^{log_ba+\epsilon}), \; \epsilon > 0
\\ \text{Reg Cond: } af(n/b) \leq cf(n), \; c < 1
\\ T(n) = \Theta(f(n))
$

Substitution Method (Optional?)
- Guess the form of the solution
- Verify by induction

## L03 - Proof of Correctness and Divide-and-Conquer

Correctness of Iterative Algorithm
- Find a loop invariant
  - True at the beginning of an iteration
  - Remains true at the beginning of next iteration
- Proving using invariant
  - Initialization: The invariant is true before the first iteration of the loop
  - Maintenance: If the invariant is true before an iteration, it remains true before the next iteration
  - Termination: When the algorithm terminates, the invariant provides a useful property for showing correctness

Correctness of Recursive Algorithm
- Use Mathematical Induction
- Base Case:
  - Given case xyz,
  - Algorithm correctly returns {expected result}
- Inductive Step
  - By strong induction, we assume Algorithm returns correct value for all {conditions}
  - Explain algorithm and how it returns {expected results}

Divide and Conquer
- Given $T(n) = aT(n/b) + f(n)$
  - $a$: Num sub-problems [Divide]
  - $n/b$: Sub-problem size [Conquer]
  - $f(n)$: Time to divide and combine [Combine]

## L04 Divide-and-Conquer and Sorting

Strassen's Algorithm
- TO BE ADDED

Time Complexity of Comparison Sort
- TO BE ADDED
- $\Omega(nlogn)$ is the lower bound for comparison sort

Counting Sort
- TO BE ADDED
- If $k = O(n)$, then counting sort runs in $\Theta(n)$ time

Radix Sort
- Sort on least-significant digit first
- Use auxiliary stable sort
- Counting sort takes $\Theta(n+k)$ to sort $n$ elements from $1$ to $k$
- If each $b$-bit word is broken into $r$-bit pieces, each pass of counting sort takes $\Theta(n + 2^r)$ time ($2^r$ is num of possible numbers in $r$ bits (i.e. $k$))
- There are $b/r$ passes
- Therefore: $T(n, b) = \Theta(\frac{b}{r}(n + 2^r))$
- Choose $r$ to minimize $T(n,b)$
- Increasing $r$ means fewer passes, but as $r > log n$, time grows exponentially in $r$
- Choosing $r = logn$ implies $T(n, b) = \Theta(bn/logn)$
- For num in range: $[0, n^d-1]$, we have $b = dlogn \implies$ radix sort runs in $\Theta(dn)$ time

## L05 - Sorting and Randomized Algorithms

Analysis of Quicksort
???

## L06 - Randomized Algorithms and Order Statistics

Randomized Algorithms
- Las Vegas
  - Output is always correct
  - Running time is a random variable
- Monte Carlo
  - Output may be incorrect with some small probability
  - Running time is deterministic
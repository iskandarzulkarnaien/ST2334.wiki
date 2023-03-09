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
- Example 2: $T(n) = 2T(n/2) + n$<br>
$$log(n)\begin{cases} \implies \frac{T(n)}{n} = \cancel{\frac{T(n/2)}{n/2}} + 1 \\
\implies \cancel{\frac{T(n/2)}{n/2}} = \cancel{\frac{T(n/4)}{n/4}} + 1 \\
\implies \cancel{\frac{T(n/4)}{n/4}} = \cancel{\frac{T(n/8)}{n/8}} + 1 \\
\implies \cdots \\
\implies \cancel{\frac{T(2)}{2}} = \frac{T(1)}{1} + 1 \\
\end{cases}$$


$$\therefore \frac{T(n)}{n} = \frac{T(1)}{1} + log(n) \\
\therefore T(n) = O(nlog(n))$$
- asdwa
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
  - $f(n) = \Theta(g(n)) \And g(n) = \Theta(h(n)) \implies f(n) = \Theta(h(n))$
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

| Runtime      | Step |
| ----------- | ----------- |
| $T(n)$      | `x = 4`{:.language-python .highlight}|
| Paragraph   | Text        |
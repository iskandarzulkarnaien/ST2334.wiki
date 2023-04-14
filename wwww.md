## Question 1

I will be referring to this problem as the 5-SPAN problem in the below answer.

Q:a) Show that 5-SPAN is in NP

A:a)

To prove 5-SPAN is in NP, there must be an efficient certifier running in polynomial time.

In this case, the certifier is the spanning tree itself.

We can use a modified depth first search to verify the certificate. We start from the root and during traversal we must ensure 3 conditions are satisfied:

1. The node we visit has not been visited before. This ensures that the graph is indeed a tree as it implies the node has only one parent.

2. Each node has at most 5 children. This ensures that degree of each node is at most five.

3. All nodes are reachable from the root. This ensures that the graph is a tree and has no unconnected "islands".

This DFS runs in polynomial time of $O(V + E)$ where $V$ is the number of vertices and $E$ is the number of edges in the spanning tree.

Since there is an efficient certifier, 5-SPAN is in NP.

Q:b) Prove that 5-SPAN is NP-hard

A:b) 

Reduction of $\text{Hamliltonian Cycle} \leq_{P} \text{Hamiltonian Path}$

Given a hamiltonian cycle instance $(V, E)$, we can construct a hamiltonian path instance $(V', E')$ as follows:

- Set $(V', E') = (V, E)$
- Remove any edge $(u, v) from (V', E')$
- This results in a transformation of hamiltonian cycle to hamiltonian path as the removal of any edge breaks the cycle and results in a path.

The following properties can be observed to be true:
1. A "YES" instance of $(V, E) \implies (V', E')$. This is due to the property as described above of removing an edge from a hamiltonian cycle.
2. A "YES" instance of $(V', E') \implies (V, E)$. This is due to the fact that we broke the cycle in the transformation by removing an edge. If added back, the cycle would re-emerge.
3. The transformation from hamiltonian cycle to hamiltonian path runs in polytime as it simply runs in $O(V + E)$ time.

Thus, $\text{Hamliltonian Cycle} \leq_{P} \text{Hamiltonian Path}$

Reduction of $\text{Hamliltonian Path} \leq_{P} \text{5-SPAN}$

Given a hamiltonian path instance $(V, E)$, we can trivially construct a 5-SPAN instance $(V', E')$ as follows:

- Set $(V', E') = (V, E)$

This is due to the following properties:
1. A hamiltonian path visits each vertex exactly once.
2. A hamiltonian path has degree at most 2 (except the start and end nodes, of degree 1).
3. All paths are trees.

Therefore, $(V', E') = (V, E)$ trivially fulfills the requirements for a 5-SPAN tree.

The following properties can be observed to be true:
1. A "YES" instance of $(V, E) \implies (V', E')$. This is due to the three properties as described above.
2. A "YES" instance of $(V', E') \implies (V, E)$. This is due to the three properties as described above.
3. The transformation from hamiltonian cycle to hamiltonian path runs in polytime as it simply runs in $O(V + E)$ time (copying the hamiltonian path).

Thus, $\text{Hamiltonian Path} \leq_{P} \text{5-SPAN}$

Since $\text{Hamliltonian Cycle} \leq_{P} \text{Hamliltonian Path} \leq_{P} \text{5-SPAN}$, 5-SPAN is NP-hard.

## Question 2

I will be referring to this problem as the R-DATA problem in the below answer.

Q:a) Prove that R-DATA is in NP

A:a)

To prove R-DATA is in NP, there must be an efficient certifier running in polynomial time.

In this case, the certifier is $\bar{M}$.

We can use the following algorithm to verify the certificate.

1. For each row in $\bar{M}$ except the last row (i.e $\bar{M}_{last}$)
    1. Initialize $\text{count}$ to 0.
    2. For every element $\bar{M}[i][j]$
        1. If $\bar{M}[i][j] \neq M[i][j]$, return instance is "NO" instance.
        2. If $\bar{M}[i][j] \neq \bar{M}_{last}[j]$, increment $\text{count}$ by 1.
        3. If $count > r$, return instance is "NO" instance.
2. Return instance is "YES" instance. 

This algorithm performs at most $O(m \times n)$ comparisons and thus runs in polynomial time.

Since there is an efficient certifier, R-DATA is in NP.

Q:b) Prove that R-DATA is NP-hard

Reduction from $\text{3-SAT} \leq_{P} \text{R-DATA}$

Given a 3-SAT instance $\Phi$ with $n$ variables and $m$ clauses, we can construct an R-DATA instance $\Phi'$ as follows:

1. Construct a matrix $\Phi'$ by creating a column for each variable and a row for each clause in $\Phi$.
2. For each $i, j$ in $\Phi$

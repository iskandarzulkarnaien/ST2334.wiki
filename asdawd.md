## Task 1 - Min Partition

a) $\text{MIN-PARTITION} \leq_p \text{MAX-KNAPSACK}$

b) $\text{MIN-PARTITION}$ can be reduced to a $\text{MAX-KNAPSACK}$ problem.

#### Reduction Runs in Polynomial Time:
- All elements of $nums$ is visited once in order to compute $sum(S)$. This results in runtime of $O(n)$

#### If $\alpha$ is a YES-instance of $A$, $\beta$ is a YES-instance of $B$:

For $\text{MAX-KNAPSACK}$:

Inputs: $[(w_1, v_1), (w_2, v2), \cdots], W

Output:

For ??? TODO

- If $\beta$ is a YES-instance of $B$, $\alpha$ is a YES-instance of $A$:
- Same reasoning as above

c) Dynamic Programming (DP) Algorithm

d) $O(nk), \text{where } k = sum(\text{all elements in n})$. Yes, polynomial

e) Randomized Algorithm

## Task 2 - Recombination

a) None of the above. $N - LCS(F, O)$. We simply have to "shift" the elements not in the LCS to form the correct sequence.

b) DP Algorithm

c) $O(TC \times M \times N^2)$. This cannot pass B2.

d) Yes we can.

e) No Time :<

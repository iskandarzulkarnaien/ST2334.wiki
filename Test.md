## Student Particulars
- Name: Iskandar Zulkarnaien Bin Suhaini
- Student Number: A0183358W
- Tutorial Group: 05

## Task 1 - Mastering Matrix Multiplication

### Section 1

Q:a) Do you need to implement $\Theta(n^{2.8073})$ Strassen's algorithm to solve A1? Explain your answer!

Note: I am using the phrasing from PA1 answer scheme to be in line with the formal language used in this course. Please no mark me for plagiarism 😭.

Assume the web server can perform $10^8$ operations in $1s$. Given up to $TC = 77$ and $n$ up to $77$, if $c = 1$ (a very low constant), we need approximately:

$TC \times c \times n^{k} = 77 \times 1 \times 77^{2.8073} \approx 15220753$, or about $\approx 0.15s$ runtime on this judging server for any $\Theta(n^{2.8073})$ algorithm.

This is assuming worst case of square matrices, with $n$ being the max possible value of row and columns (i.e. $77$ for A1).

Thus, Strassen's $\Theta(n^{2.8073})$ algorithm can indeed be used for A1 if we keep constant $c$ small.

---

Q:b) Do you need to implement $\Theta(n^{2.8073})$ Strassen's algorithm to solve A2? Explain your answer!

Referencing the answer in a), and substituting worst-case of $n = 500$:

$TC \times c \times n^{k} = 77 \times 1 \times 500^{2.8073} \approx 2906091059$, or about $\approx 29.06s$ runtime on this judging server for any $\Theta(n^{2.8073})$ algorithm.

Thus, Strassen's $\Theta(n^{2.8073})$ algorithm <strong>cannot</strong> be used for A2.

---

Q:c) Do you need to implement $\Theta(n^{2.37188})$ by Duan, Wu, Zhou to solve A2? Explain your answer!

Referencing the answer in b), and substituting $k = 2.37188$:

$TC \times c \times n^{k} = 77 \times 1 \times 500^{2.37188} \approx 194143877$, or about $\approx 1.94s$ runtime on this judging server for a $\Theta(n^{2.8073})$ algorithm.

Thus, the $\Theta(n^{2.37188})$ algorithm by Duan, Wu, Zhou can indeed be used for A2 if we keep constant $c$ small.

### Section 2

Q:a) Is Freivald's algorithm of type Monte Carlo or Las Vegas?

Monte Carlo. Its output may be incorrect with a probability of $1/2^k$. Its runtime is deterministic at $O(kn^2)$.

---

Q:b) 

Assuming that you have ensured that "inner matrix dimensions agree", then we have:

1. Test cases where $A \cdot B = C$ (you should output "AC")
2. Test cases where $A \cdot B \neq C$ (you should output "WA")

---

Q:b-1) Which test cases that Freivald's algorithm runs a bit faster vs its worst-case time complexity?

Since Freivalds is checking whether a condition fails it returns early when <strong>any</strong> of the $k$ runs returns $false$ . 

For case 1, the condition never fails, so the algorithm must execute all $k$ runs due to no early return. Thus it is always worst-case time complexity.

For case 2, we may encounter a case where one of the runs is $false$ and thus the algorithm can terminate early so it may execute faster than case 1.

---

Q:b-2) Which test cases that Freivald's algorithm is always correct vs may be wrong?

Case 1: Always correct since for all randomly generated $\vec r$, $A \times (B\vec r) - C\vec r$ is always $= (0, 0, ..., 0)^T$. Therefore any run of Freivalds will always correctly conclude $A \times B = C$.

Case 2: There exists some randomly generated $\vec r$, $A \times (B\vec r) - C\vec r$ that is $= (0, 0, ..., 0)^T$ but $A \times B \neq C$. Therefore these runs of Freivalds falsely concludes that $A \times B = C$.

---

Q:c) The standard Freivald's algorithm has an error rate of $1/2^k$. What is your chosen $k$ so that you can solve A2?

For my submission: $k = 7$.

---

Q:d) How many submission(s), if you setup Freivald's algorithm as answered earlier, until you can solve A2 <ins>for the first time</ins>, in <ins>theoretical</ins> expectation?

Assume all TC are case 2 (i.e. possible that Freivalds fails to give the correct answer).

Probability of passing 1 test case: $P = (1 - \frac{1}{2^k})$

Probability of passing 77 test cases consecutively $P = (1 - \frac{1}{2^k})^{77}$

Therefore, expectation: $E(X) = \frac{1}{P} = (\frac{2^k}{2^k - 1})^{77}$

For $k = 7 \rightarrow (\frac{2^7}{2^7 - 1})^{77} \approx 1.829 \approx 2$ tries

## Task 2 - Linear-time Select

Q:a) Are you able to use C++ `std::sort` / Java `Collections.sort` / Python `list.sort()` (all comparison-based sorts) that runs in $O(nlogn)$ per sort to solve B? Explain your answer!

Given up to $TC = 30$ and $n$ up to $10^6$, if $c = 1$ (a very low constant), we need approximately:

$TC \times c \times nlog(n) = 30 \times 1 \times 10^6log(10^6) \approx 597947057$, or about $\approx 5.98s$ runtime on this judging server for any $O(nlogn)$ algorithm.

Thus we are unable to use any $O(nlogn)$ algorithm as they will definitely exceed the time limit of $2.0s$.

---

Q:b) Can you explain the meaning of the new way unsorted sequence U is generated this time?

In PA1, the the range of values for items in U is $[0, C)$ except for $U[0] = A$ where it is possible that $A \geq C$. In PA2, the range of values is $[0, A \cdot (C-1)]$.

---

Q:c) Are you able to use your PA1-B2/radix sort (or PA1-B1/counting sort) code runs that is supposed to run in linear time to solve B? Explain your answer!

No. As explained in my PA1's answer, my counting sort runs in $O(n+k)$ time. Substituting $n = 10^6$ and $k = max(A \cdot (C-1)) \approx 10^{18}$, 

$TC \times (n + k) = 30 \times (10^6 + 10^{18}) \approx 3^{19}$, or about $\approx 3^{11}s$ runtime on this judging server for my counting sort.

---

Q:d) Do you use worst-case linear time select as discussed at the very end of Lecture 06 or the expected linear time QuickSelect as discussed on Week 07 tutorial?

I used QuickSelect.

---

Q:efg-2) If you used expected linear time QuickSelect, elaborate a bit of your implementation details.

My quick select simply uses the C++ standard library function `nth_element`.

How I utilized the function is elaborated further in part g), where I elaborate about odd vs even $n$.

As implementation of `nth_element` may vary across different C++ Standard Libraries, I will instead explain my understanding of the basic QuickSelect algorithm.

1. We choose a random element to be the pivot
2. We partition the search space about the pivot, shifting the pivot to its correct sorted location
   1. `left` denotes the items less than the pivot
   2. `right` denotes the items greater than the pivot
3. After Step 2, the pivot element is in its final sorted position 
   1. From this, we know that the pivot element is the $i$-th element of the array, where $i$ is the index of the pivot element
4. If $i < n$, our desired element is in `right`. Else, it is in `left`. Reduce the search space to the chosen partition.
5. Repeat the above steps until $i = n$
6. We have found the $n$-th element of the array

As seen above, we require a helper `partition` function. To ensure QuickSelect runs in $O(n)$ time, our `partition` function must also run in linear time.

---

Q:e) Does it actually pass the time limit of B?

$TC \times c \times nlog(n) = 30 \times c \times 10^6 \approx 3000000 \cdot c$, or about $\approx c \cdot 0.03s$ runtime on this judging server for any $O(n)$ algorithm.

Assuming we are able to keep $c$ relatively small, QuickSelect can indeed pass the time limit of B.

---

Q:f) Is it Monte Carlo or Las Vegas algorithm?

Las Vegas. The output is always correct.

---

Q:g) So what should you do if you get Time Limit Exceeded?

I got time limit exceeded many times before my answer was accepted, despite using `std::nth_element`.

There are a few possible issues.

1. Inefficiency in generating unsorted array $U$.
   1. I am unsure if there are some mathematical tricks to generate each $U[i]$ with fewer steps or more efficiently, but that is one possible route to take.
   2. I did not specify the initial capacity of `vector<long long>U`. While the amortized cost of appends is `O(1)`, there may be additional overheads in searching for new contiguous memory locations to fit each expanded `U`.
2. Double-work when `N` is even.
   1. Initially, i ran `nth_element` twice to find the two medians when `N` is even. However, I realized that `nth_element` effectively partitions the elements on its left side to always be $\leq$ those on the right, I could simply run `nth_element` for the right median (i.e. N/2 + 1), then run the second `nth_element` on a reduced search space of the left side elements.
3. Luck
   1. Since the `nth_element` function uses randomized partitioning, it is also a matter of luck to some degree whether a fast or slow pass occurs.
   2. The solution, after ensuring other inefficiencies are dealt with, is to simply resubmit again as the first few tries may have landed on the longer time taken of the distribution curve.

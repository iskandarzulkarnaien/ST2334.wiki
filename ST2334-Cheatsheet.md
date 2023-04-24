Chapter 1

Event Operations:
1) Union: $A \cup B = \lbrace x:x \in A \;or\; x \in B\rbrace$
2) Intersection: TODO
3) Complement: TODO

Event Relationships
1) Contained: $A \subset B$ or $B \supset A$ i.e. $A$ subset $B$ or $B$ superset $A$
2) Equivalent: $A \subset B$ and $B \subset A \rightarrow A=B$.
3) Mutually Exclusive (AKA: Disjoint): $A \cap B = \emptyset$ i.e. $A$ and $B$ share no common elements.

De Morgan's Law
1) $A_1 \cup A_2 \cup \cdots \cup A_n = A_1' \cap A_2' \cap \cdots \cap A_n'$
   1) Special Case: $(A \cup B)' = A' \cap B'$
2) $A_1 \cap A_2 \cap \cdots \cap A_n = A_1' \cup A_2' \cup \cdots \cup A_n'$
   1) Special Case: $(A \cap B)' = A' \cup B'$

Counting Methods
1) Multiplication Principle
   1) Perform $r$ experiments sequentially.
   2) $E_x$ produces $n_x$ possible outcomes.
   3) for $r$ experiments $n_{total} = n_1 \times n_2 \times \cdots \times n_r$.
   4) e.g. Number of outcomes for $1d6$ and coin thrown together:
   5) $E_1 = 6$, $E_2 = 2 \rightarrow n_{total} = 6 \times 2 = 12$.
2) Addition Principle
   1) Suppose we can do $E$ using $k$ different procedures.
   2) Procedure $P_x$ has $n_x$ possible choices.
   3) Suppose the "choices" do not overlap, we can perform $E$ in $\sum\limits_{x=1}^{k} n_x$ ways.

Permutations & Combinations

1) $P_r^n = \frac{n!}{(n-r)!} = n(n-1)(n-2)\cdots(n-(r-1))$
    1) Special case: $r = n$, $P_n^n = n!$ i.e. num ways to arrange $n$ objects in order.
2) $C_r^n = {n \choose r} = \frac{n!}{r!(n-r!)} = {n \choose n-r}$

Probability

- Probability: Chance that a certain event may occur.
- Let $A$ be an event, $P(A)$ denotes probability that $A$ will occur.
- Probability is related to relative frequency
- $f_A = \frac{n_A}{n} f_A \rightarrow P(A)$ as $n \rightarrow \infty$

---

- If $A$ and $B$ are mutually exclusive, then $P(A \cup B)  = P(A) + P(B)$
- Proposition 2: $P(\emptyset) = 0$
- Proposition 3: $P(A_1 \cup A_2 \cup \cdots \cup A_n) = P(A_1) + P(A_2) + \cdots + P(A_n)$ if all events are mutually exclusive
- Proposition 4: $P(A') = 1 - P(A)$
- Proposition 5: $P(A) = P(A \cap B) + P(A \cap B')$
- Proposition 6: $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
- Proposition 7: If $A \subset B$ then $P(A) \leq P(B)$
- Conditional Probability: $P(A|B) = \frac{P(A \cap B)}{P(B)}$
- Multiplication Rule:
  - $P(A \cap B) = P(A) P(B|A)$, if $P(A) \neq 0$
  - $P(A \cap B) = P(B) P(A|B)$, if $P(B) \neq 0$
- Inverse Probability Formula:
  - $P(A|B) = \frac{P(A)P(B|A)}{P(B)}$

Independence
- $A$ and $B$ are independent if and only if
- $P(A \cap B) = P(A) P(B)$
- $A \perp B$ denotes independence, $A \not\perp B$ denotes dependence
- If $P(A) \neq 0, A \perp B$ iff $P(B|A) = P(B)$
- $P(A \cap B) \neq P(A) P(B) \implies$ <b>dependent</b>
- If $A \perp B$, then $A \perp B'$, $A' \perp B$ and $A' \perp B'$
- Suppose $P(A) > 0, P(B) >0$. $A \perp B \implies$ Mutually Exclusive
- Suppose $P(A) > 0, P(B) >0$. Mutually Exclusive $\implies A \not\perp B$

Law of Total Probability
- Partition: Given mutually exclusive $A_1,\cdots, A_n$ and $\bigcup\limits_{i=1}^n Ai = S$, we call $A_1,\cdots, A_n$ a partition of $S$
- For a partition $A_1, \cdots, A_n$ of $S$ and an event $B \implies$
  -  $P(B) = \sum\limits_{i = 1}^n P(B \cap A_i) = \sum\limits_{i = 1}^n P(A_i)P(B|A_i)$
- Special Case: $P(B) = P(A)P(B|A) + P(A')P(B|A')$

Bayes Theorem
- Let $A_1, \cdots, A_n$ be a partition of $S$. For any $B$ and $k = 1, \cdots, n$:
- $P(A_k | B) = \frac{P(A_k \cap B)}{P(B)} = \frac{P(A_k)P(B|A_k)}{\sum\limits_{i=1}^n P(B \cap A_i)} = \frac{P(A_k)P(B|A_k)}{\sum\limits_{i=1}^n P(A_i)P(B|A_k)}$
- Special Case: $n =2 \rightarrow P(A|B) = \frac{P(A)P(B|A)}{P(A)P(B|A) + P(A')P(B|A')}$

Chapter 2

Random Variable
- Function X, which maps every $s \in S$ to a real number. i.e. $X:S \mapsto \mathbb{R}$
- Range Space: e.g. $R_x = \lbrace 0,1,2\rbrace$ for roll $2d2$, $X = n_{heads}$

Probability Distribution
- Discrete: $R_x$ is finite or countable, e.g. $R_x = \lbrace x_1, x_2, x_3, \cdots \rbrace$
- Continuous: $R_x$ is an interval or collection of intervals

Probability Mass Function (pmf) [Discrete]

$$f(x) = \begin{cases}
    P(X = x), & for\; x \in R_x \\
    0, & for\; x \not\in R_x
    \end{cases}$$
- In Tabular Form, for roll $2d2$, $X = n_{heads}$

| x | 0 | 1 | 2 |
| --- | --- | --- | --- |
| f(x) | 1/4 | 1/2 | 1/4 |

Probability Density Function (pdf) [Continuous]
- Example of pdf:

$$f(x) = \begin{cases}
    2x, & for\; 0 \leq x < 1 \\
    0, & otherwise
    \end{cases}$$
- for any $f(x)$ representing a probability density function
- $\int_{-\infty}^{\infty} f(x) dx = 1$ i.e. sum of probabilities is $1$
- $P(a \leq X \leq b) = \int_{a}^{b} f(x) dx$ i.e. probability of $X$, where $X$ is an interval, is the integral of $f(x)$ in that interval
- Two conditions for validity of pdf:
    1) $f(x) \geq 0, \forall x \in R_x; f(x) = 0, \forall x \not\in R_x$
    2) $\int_{R_x} f(x) dx = 1$

Cumulative Distribution Function (cdf) [Discrete / Continuous]
- $F(x) = P(X \leq x)$
- For Discrete:
- $P(a \leq X \leq b) = P(X \leq b) - P(X < a) = F(b) - F(a-)$
- $a-$ represents largest value in $R_x$ that is smaller than $a$
- For Continuous:
- $F(x) = \int_{-\infty}^x f(t) dt$
- $f(x) = \frac{d}{dx}F(x)$
- $P(a \leq X \leq b) = P(a < X < b) = F(b) - F(a)$

Probability Distribution General Remarks
1) $F(x)$ is non decreasing. i.e. $\forall x_1 < x_2, F(x_1) \leq F(x_2)$
2) Every <em>pmf/pdf</em> uniquely maps to **one** <em>cdf</em> and vice versa
3) Ranges of $F(x)$ and $f(x)$ satisfy:
   - $0 \leq F(x) \leq 1$
   - Discrete: $0 \leq f(x) \leq 1$
   - Continuous $f(x) \geq 0$, but not necessarily $f(x) \leq 1$

Expectation (aka: Mean) and Variance
- Expectation/Mean: $\rightarrow E(X) = \mu_X$
- For Discrete: $E(X) = \sum\limits_{x_i \in R_X}x_i f(x_i)$ 
- Continuous: $\mu_X = \int_{-\infty}^{\infty} xf(x)dx$

Properties of Expectation
1. $E(aX + b) = aE(x) + b$
2. $E(X + Y) = E(X) + E(Y)$
3. Let $g(\cdot)$ be an arbitrary function
   1. For discrete: $E[g(X)] = \sum\limits_{x \in R_X} g(x)f(x)$
   2. For continuous: $E[g(X)] = \int_{R_X} g(x)f(x)dx$

Variance
- Let $g(x) = (x - \mu_X)^2$ then $E[(g(X))]$ is **variance** for $X$
- i.e. $\sigma_X^2 = V(X) = E(X - \mu_X)^2$
- For discrete: $V(X) = \sum\limits_{x\in R_X}(x - \mu_X)^2 f(x)$
- For continuous: $V(X) = \int_{R_X}(x - \mu_X)^2 f(x) dx$
- $V(X) \geq 0\; \forall X \iff P(X = E(X)) = 1$ i.e. $X$ is a constant
- For $a, b \in \mathbb{R}, V(aX+B) = a^2V(X)$
- Alternative formula: $V(X) = E(X^2) - [E(X)]^2$
- Standard Deviation: $\sigma_X = \sqrt{V(X)}$

Chapter 3

Joint Distributions
- Any $(X, Y) \mapsto s \in S$ is a 2D vector or **2D random variable**
- Range Space: $R_{X,Y} = \lbrace (x,y) | x = X(s), y = Y(s), s \in S \rbrace$
- Similarly, any $(X_1, \cdots, X_n) \mapsto s \in S$ is an n-dimensional random variable

Discrete 2D Random Variables
- $(x_i, y_i), i = 1,2,3,\cdots; j = 1,2,3,\cdots$
- PMF: $f_{X,Y}(x,y) = P(X = x, Y = y) for (x,y) \in R_{X,Y}$
- Properties
    1. $f_{X, Y}(x, y) \geq 0$ for any $(x,y) \in R_{X,Y}$
    2. $f_{X,Y}(x,y) = 0$ for any $(x,y) \not\in R_{X, Y}$
    3. $\sum\limits_{i=1}^\infty \sum\limits_{j=1}^\infty f_{X,Y}(x_i, y_j) = \sum\limits_{i=1}^\infty \sum\limits_{j=1}^\infty P(X = x_i, Y = y_i) = 1$
    4. Let $A \subset R_{X,Y}$, then $P((X, Y) \in A) = \sum\sum_{(x,y) \in A}f_{X,Y}(x, y)$

Continuous 2D Random Variables
- $(X(s), Y(s)) \in \mathbb{R}^2$
- PDF: $P((X, Y) \in D) = \int\int_{(x,y) \in D}f_{X,Y}(x,y)dydx$ for any $D \subset \mathbb{R}^2$
- Specifically: $P(a \leq X \leq b, c \leq Y \leq d) = \int_a^b\int_c^df_{X,Y}(x,y)dydx$
- Properties
    1. $f_{X,Y}(x,y) \geq 0 \forall (x,y) \in R_{X,Y}$
    2. $f_{X,Y}(x,y) = 0 \forall (x,y) \not\in R_{X,Y}$
    3. $\int_{\infty}^{\infty}\int_{\infty}^{\infty}f_{X,Y}(x,y)dxdy = 1$

Marginal and Conditional Distributions
- Marginal distribution of $X$ is the individual distribution of $X$, ignoring the value of $Y$
- If $Y$ is Discrete: $f_X(x) = \sum\limits_{y}f_{X,Y}(x,y)$
- If $Y$ is Continuous: $f_X(x) = \int_{\infty}^{\infty}f_{X,Y}(x,y)dy$

Conditional Distribution
- $f_{Y|X}(y|x) = \frac{f_{X,Y}(x,y)}{f_X(x)}$
- $f_{Y|X}(y|x)$ is defined only for $x \ni f_X(x) > 0$ and vice versa
- Intuitive meaning: the distribution of $Y$ given that $X$ is observed to take the value $x$
- $f_X(x) > 0, f_{X,Y}(x,y) = f_X(x)f_{Y|X}(y|x)$
- $f_Y(y) > 0, f_{X,Y}(x,y) = f_Y(y)f_{X|Y}(x|y)$
- $P(Y \leq y | X = x) = \int_{-\infty}^y f_{Y|X}(y|x)dy$
- $E(Y|X = x) = \int_{-\infty}^{\infty}yf_{Y|X}(y|x)dy$

Independent Random Variables
- Variables $X,Y$ are independent iff $f_{X,Y}(x,y) = f_X(x)f_Y(y) \forall x,y$
- i.e. $X \perp Y \iff f_{X,Y}(x,y) = f_X(x)f_Y(y) > 0$
- $\therefore R_{X,Y} = \lbrace (x,y) | x \in R_X; y \in R_Y \rbrace = R_X \times R_Y$
- Properties
    1. For $A \subset \mathbb{R}, B \subset \mathbb{R}$ and $X \in A, Y \in B$ and $A \perp B$
        - $P(X \in A; Y \in B) = P(X \in A)P(Y \in B)$
        - Additionally, $\forall x,y \in \mathbb{R}$, $P(X \leq x; Y \leq y) = P(X \leq x)P(Y \leq y)$
    2. For arbitrary functions $g_1$, $g_2$: $g_1(X) \perp g_2(Y)$
        - e.g.: $X^2 \perp Y, sin(X) \perp cos(Y), e^X \perp log(Y)$
    3. If $X \perp Y$:
        - If $f_X(x) > 0,$ then $f_{Y|X}(y|x) = f_Y(y)$
        - If $f_Y(y) > 0,$ then $f_{X|Y}(x|y) = f_X(x)$

Checking Independence (Both must be true)
1. $R_{X,Y}$ is a product space
2. $\forall (x,y) \in R_{X,Y}$, $f_{X,Y}(x,y) = C \times g_1(x) \times g_2(y)$ where $C$ is a constant independent of $x,y$ and $g_1$ depends on $x$ only, $g_2$ depends on $y$ only.

Expectation and Covariance

Expectation
- For Discrete: $E(g(X,Y)) = \sum\limits_x\sum\limits_y g(x,y) f_{X,Y}(x, y)$
- For Continuous: $E(g(X,Y)) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} g(x,y) f_{X,Y}(x, y)dydx$

Covariance
- If we let $g(X,Y) = (X - E(X))(Y-E(Y)) = (X - \mu_x)(Y - \mu_y)$, $E[g(X,Y)]$ is the **covariance** of $X,Y$
- i.e. $cov(X,Y) = E[(X - E(X))(Y - E(Y))$
- For Discrete: $cov(X,Y) = \sum\limits_x\sum\limits_y(x - \mu_x)(y -\mu_y)f_{X,Y}(x,y)$
- For Continuous: $cov(X,Y) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}(x-\mu_x)(y-\mu_y)f_{X,Y}(x, y)dydx$
- Properties
    1. $cov(X,Y) = E(XY) - E(X)E(Y)$
    2. $X \perp Y \implies cov(X,Y) = 0$. However $cov(X,Y) = 0 \not\implies X \perp Y$
        - Note that for $X \perp Y$, $E(XY) = E(X)E(Y)$\
    3. $cov(aX + b, cY + d) = ac \cdot cov(X,Y)$
        1. $cov(X,Y) = cov(Y,X)$
        2. $cov(X + b, Y) = cov(X, Y)$
        3. $cov(aX, Y) = a\cdot cov(X,Y)$
    4. $V(aX + bY) = a^2V(X) + b^2V(Y) +2ab\cdot cov(X,Y)$
        1. $V(aX) = a^2V(X)$
        2. $V(X+Y) = V(X) + V(Y) + 2cov(X,Y)$

Properties of Variance and Covariance
1. $X \perp Y \implies V(X \pm Y) = V(X) + V(Y)$
2. $V(X_1 + \cdots + X_n) = V(X_1) + \cdots + V(X_n) + 2 \sum_{j>i}cov(X_i,X_j)$
3. For $X_1,\cdots,X_n$ that are independent, $V(X_1 \pm \cdots \pm X_n) = V(X_1) + \cdots + V(X_n)$
    
Chapter 4

Discrete Distributions
- Discrete Uniform Distribution (all outcomes are equally probably)
    - $\mu_x = E(X) = \sum\limits_{i = 1}^k x_i f_X(x_i) = \frac{1}{k}\sum\limits_{i =1}^k x_i$
    - $\sigma_X^2 = V(X) = E(X^2) - (E(X))^2 = \frac{1}{k}\sum\limits_{i = 1}^k x_i^2 - \mu_x^2$

Bernoulli Trial, Bernouli Random Variable, Bernouli Process
- Bernouli Trail: Outcomes are ${X, \bar X}$ i.e. {"success", "failure"}
- PMF: $f_X(x) = P(X = x) = \lbrace p, x=1; 1-p, x=0$
- i.e.: $f_X(x) = p^x(1-p)^{1-x}$, for $x = 0,1$
- We can also denote $f_X(1) = p, f_X(0) = q$
- Therefore: $f_X(x) = p^xq^{1-x}$
- $\mu_X = E(X) = p$
- $\sigma_X^2 = V(X) = pq$

Miscellaneous:
- Standard 52-card deck: 
  - 13 ranks - {A, 2, 3, 4, 5, 6, 7, 8, 9, 10, J, Q, K}
  - 4 suits - {:clubs:, :diamonds:, :hearts:, :spades:}
Exponentials
- $e^x \geq 1 + x$
- Any exponential of base $a > 1$ grows faster than any polynomial

Logarithms
- $a = b^{log_ba}$
- $log_c(ab) = log_ca + log_cb$
- $log_ba = \frac{log_ca}{log_cb}$
- $log_b(\frac{1}{a}) = -log_ba$
- $log_ba = \frac{1}{loga_b}$
- $a^{log_bc} = c^{log_ba}$
- Base of logarithm does not matter in asymptotics
- Exponentials of different bases differ by an exponential factor
- e.g. $4^n = 2^n \cdot 2^n$

Stirling's Approximation
- $n! = \sqrt{2\pi n}(\frac{n}{e})^n \cdot (1 + \Theta(\frac{1}{n}))$
- $log(n!) = \Theta(nlgn)$

Summations
- Arithmetic Series
- $\sum\limits_{k=1}^{n}k = 1 + 2 + 3 + \cdots + n$<br>
$= \frac{1}{2}n(n+1) = \Theta(n^2)$
- Geometric Series
- $\sum\limits_{k=0}^{n}x^k = 1 + x + x^2 + \cdots + x^n$<br>
$= \frac{x^{n+1}-1}{x-1}$
- $\sum\limits_{k=0}^{\infty}x^k = \frac{1}{1-x}$ when $|x| < 1$
- Harmonic Series
- $H_n = 1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n}$<br>
$=\sum\limits_{k=1}^n \frac{1}{k}$<br>
$= \ln n + O(1)$
- Sum of Inverse Squares (Basel Problem)
- $\sum\limits_{n=1}^{\infty}\frac{1}{n^2} = \frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \cdots$<br>
$\approx \frac{\pi^2}{6} = \Theta(1)$

Limits
- Assume $f(n), g(n) > 0$
- $\lim\limits_{n\rightarrow\infty}(\frac{f(n)}{g(n)}) = 0 \rightarrow f(n) = o(g(n))$
- $\lim\limits_{n\rightarrow\infty}(\frac{f(n)}{g(n)}) < \infty \rightarrow f(n) = O(g(n))$
- $0 < \lim\limits_{n\rightarrow\infty}(\frac{f(n)}{g(n)}) < \infty \rightarrow f(n) = \Theta(g(n))$
- $\lim\limits_{n\rightarrow\infty}(\frac{f(n)}{g(n)}) > 0 \rightarrow f(n) = \Omega(g(n))$
- $\lim\limits_{n\rightarrow\infty}(\frac{f(n)}{g(n)}) = \infty \rightarrow f(n) = \omega(g(n))$

L'Hopital's Rule
- $\lim\limits_{x \rightarrow \infty}\frac{f(x)}{g(x)} = \lim\limits_{x \rightarrow \infty}\frac{f'(x)}{g'(x)}$

Probability

Bernoulli Trial
- Probability $p$ of success and $q = 1 - p$ of failure
- Let $X$ be number of trials needed to obtain success for the first time
- Then, $X$ follows a geometric distribution
- $Pr[X = k] = q^{k-1}p$<br>
$E[X] = \frac{1}{p}$
- Let $X$ be the number of successes in n Bernoulli trials
- Then $X$ follows a binomial distribution
- $Pr{X = k} = \binom{n}{k}p^k q^{n-k}$<br>
$E[X] = np$
- where $\binom{n}{k} = \frac{n!}{k!(n-k)!}$
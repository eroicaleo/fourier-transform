# Chapter 2. BASIC PROPERTIES OF FOURIER SERIES

## 2.1 Examples and formulation of the problem

### 2.1.1 Main definitions and some examples

$$ 
\hat{f}(n) = \frac{1}{L} \int_{a}^{b} f(x) e^{-2 \pi in x} d x, \qquad n \in \mathbb{Z}
$$

#### Example 2.

Define $f(\theta) = (\pi - \theta)^2 / 4$ for
$0 \leq \theta \leq 2 \pi$.
Then successive
integration by parts similar to that performed in the 
previous example yield

$$ 
f(b) g(b) - f(a) g(a)
= \int_{a}^{b} f'(x) g(x) dx +
\int_{a}^{b} f(x) g'(x) dx
$$

We first omit the coeffcients $\frac{1}{2 \pi}$.
Note

$$ 
f'(\theta) = \frac{\theta - \pi}{2} \\
f''(\theta) = \frac{1}{2}
$$

$$ 
\begin{align*}
\int_{0}^{2\pi} f(\theta) e^{-in \theta} d \theta
&= \left[ \frac{f(\theta) e^{-in \theta}}{-in} \right]^{2 \pi}_0
 + \frac{1}{in} \int_{0}^{2\pi} f'(\theta) e^{-in \theta} d \theta
 \\
&= \frac{1}{in} \int_{0}^{2\pi} f'(\theta) e^{-in \theta} d \theta \\
\end{align*}
$$

With the similar procedure, we have

$$ 
\begin{align*}
\int_{0}^{2\pi} f'(\theta) e^{-in \theta} d \theta
&=
\left[ 
\frac{f'(\theta)e^{-inθ}}{-in}
\right]^{2 \pi}_0 + \frac{1}{in} \int_{0}^{2\pi} f''(\theta) e^{-inθ} d \theta\\
&= \frac{\pi}{-in}
\end{align*} 
$$

So $\hat{f}(n) = \frac{1}{2 n^2}, n \neq 0$.

When $n = 0$

$$ 
\int_{0}^{2\pi} f(\theta) e^{-inθ} d \theta
= \int_{0}^{2\pi} f(\theta) d \theta \\
= \left[ -\frac{(\pi - \theta)^3}{12} \right]_{0}^{2 \pi} \\
= \frac{\pi^3}{6}
$$

So $\hat{f}(0) = \frac{\pi^2}{12}$.

$\square$

#### Example 5.

The function $P_r(\theta)$, called the Poisson kernel, is defined
for $\theta \in [-\pi, \pi]$ and $0 \leq r < 1$ by the absolutely and uniformly convergent series

$$ 
P_r(\theta) =
\sum_{n = -\infty }^{\infty} r^{|n|} e^{in\theta}
$$

Note that in calculating the Fourier coeffcients of $P_r(\theta)$ we 
can interchange the order of integration and summation since the sum 
converges uniformly in $\theta$ for
each fixed $r$.

We want to prove this lemma: if $a_n(x)$ is defined on
$[a, b]$ and they are integrable on $[a, b]$ and
let $b_n = \int_{a}^{b}a_n(x) dx$ .
Assume $\sum_{}^{} a_n(x)$ converges uniformly to $a(x)$, then
$a(x)$ is integrable. Furthurmore, let $b = \int_{a}^{b} a(x) dx$,
then $b = \sum_{}^{} b_n$.

**Proof**: We first prove $a(x)$ is integrable.
Given any $\epsilon$, we want find a partition $P$ such that
$U(f,P) - L(f,P) < \epsilon$.

Since $\sum_{}^{} a_n(x)$ converges uniformly to $a(x)$, we can find
$N$ such that $|a(x) - S_N(x)| < \frac{\epsilon }{3(b-a)}$, where
$S_N(x) = \sum_{n = 1}^{N}a_n(x)$.

Since $a_n(x)$ are all integrable, so is $S_N(x)$, then we can find
a parition $P$ of $S_N$, $a = x_1 < x_2 < \cdots < x_n = b$  such 
that $U(S_N, P) - L(S_N, P) < \epsilon / 3$.

Let $m_k, M_k$ be the infimum and supremum of $a(x)$ on partition 
$K$, i.e. $[x_k, x_{k+1}]$. Similerly, let $p_k, P_k$ be those of
$S_N(x)$.

Since
$S_N(x) - \frac{\epsilon }{3(b-a)} < a(x) < S_N(x) + \frac{\epsilon }
{3(b-a)}$, then

$$ 
p_k - \frac{\epsilon }{3(b-a)} \leq m_k \leq M_k
\leq P_k + \frac{\epsilon }{3(b-a)}
$$

i.e.

$$ 
M_k - m_k \leq P_k - p_k + \frac{2 \epsilon }
{3(b-a)}
$$

Then we have

$$ 
U(f,P) - L(f,P) \leq (U(S_N, P) - L(S_N, P)) + \frac{2\epsilon }
{3(b-a)} (b-a)
< \frac{\epsilon }{3} + \frac{2 \epsilon }{3} = \epsilon 
$$

Therefore, $a(x)$ is integrable.

For any given $n$,

$$ 
\begin{align*}
\sum_{i = 1}^{n} b_i
&= \sum_{i = 1}^{n} \int_{a}^{b} a_i(x) dx \\
&= \int_{a}^{b} \left( \sum_{i = 1}^{n} a_i(x) \right) dx \\
&= \int_{a}^{b} S_n(x) dx
\end{align*}
$$

Also

$$ 
\begin{align*}
\left| 
\int_{a}^{b} a(x) dx - \int_{a}^{b} S_n(x) dx
 \right| \leq \int_{a}^{b}
 \left| 
    a(x) - S_n(x)
  \right| dx
\end{align*} 
$$

Since $S_n(x)$ converges to $a(x)$ uniformly, for any $\epsilon$,
we can find $N$, if $n > N$,
$|S_n(x) - a(x)| < \frac{\epsilon }{b-a}, \forall x \in [a,b]$ 

then

$$ 
\int_{a}^{b} |a(x) - S_n(x)| dx \leq \frac{\epsilon }{b-a} (b-a)
= \epsilon
$$

So we have

$$ 
\lim_{n \to \infty} \int_{a}^{b} |a(x) - S_n(x)| dx = 0
$$

That means

$$ 
\lim_{n \to \infty} \int_{a}^{b} S_n(x) dx = \int_{a}^{b} a(x) dx
$$

So

$$
\begin{align*}
\int_{a}^{b} a(x) dx
&= \lim_{n \to \infty} \int_{a}^{b} S_n(x) dx \\
&= \lim_{n \to \infty} \sum_{i = 1}^{n} b_i \\
&= b
\end{align*} 
$$

That means the
summation and integral are interchangeable.

$\square$

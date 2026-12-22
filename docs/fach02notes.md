# Chapter 2. BASIC PROPERTIES OF FOURIER SERIES

## 2.1 Examples and formulation of the problem

### 2.1.1 Main definitions and some examples

$$ 
\hat{f}(n) = \frac{1}{L} \int_{a}^{b} f(x) e^{-2 \pi in x} d x, \qquad n \in \mathbb{Z}
$$

#### The $N$ th partial sum

The $N$ th partial sum of the Fourier series of $f$, for $N$ a positive
integer, is a particular example of a trigonometric polynomial. It is
given by

$$ 
S_N(f)(x) = \sum_{n = -N}^{N} \hat{f}(n) e^{2πinx/L}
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

## 2.2 Uniqueness of Fourier series

#### Theorem 2.1

Suppose that $f$ is an integrable function on the circle with
$\hat{f}(n) = 0$. for all $n \in \mathbb{Z}$. Then
$f(\theta_0) = 0$ whenever $f$ is continuous at the
point $\theta_0$.

**Proof**:

We suppose first that $f$ is real-valued, and argue by
contradiction. Assume, without loss of generality,
that $f$ is defined on $[-\pi, \pi]$, that $\theta_0 = 0$, and
$f(0) > 0$.

Since $f$ is continuous at $0$, then we can find a small $\delta$,
e.g. $0 < \delta < \pi/4$,
if $|\theta| \leq \delta$, then $f(\theta) > f(0)/2$.

Based on this $\delta$, we can find $\epsilon$, such that

$$ 
|\epsilon + \cos \theta| \leq 1 - \epsilon / 2
$$

for $\delta \leq |\theta| \leq \pi$, in fact, we just need
set $\epsilon = \frac{2}{3} (1 - \cos \delta )$.

$\cos \theta$ is monotonically
decreasing in $[\delta, \pi]$, so when
$\theta \in [\delta, \pi]$ 

$$
\begin{align*}
-(1 - \epsilon / 2) \leq 
-1 + \epsilon \leq \epsilon + \cos \theta
\leq \epsilon + \cos \delta
= 1 - \epsilon / 2
\end{align*} 
$$

So

$$
\begin{align*}
|\epsilon + \cos \theta|
&\leq 1 - \epsilon / 2
\end{align*} 
$$

Also $\cos \theta$ is an even function, so

$$ 
|\epsilon + \cos \theta| \leq 1 - \epsilon / 2
$$

for $\delta \leq |\theta| \leq \pi$.

Let $p(\theta) = \epsilon + \cos \theta$, and
$p_k(\theta) = (\epsilon + \cos \theta)^k$.

Note $p(0) = 1 + \epsilon$, so we can find
a $0 < \eta < \delta$, such that for
$0 \leq |\theta| \leq \eta$,
$p(\theta) \geq 1 + \epsilon / 2$.

Now we can consider

$$ 
A_k = \int_{-\pi}^{\pi}
f(\theta) p_k(\theta) d \theta
$$

On one hand, $p_k(\theta)$ is a
trigonometric polynomial, because

$$ 
p_k(\theta) = (\epsilon + \frac{e^{iθ}+ e^{-iθ}}{2})^k
$$

Since $\hat{f}(n) = \frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{-in \theta} d \theta = 0$ for all $n$, we have $A_k = 0$ for all $k$.

On the other hand,

$$ 
A_k = \int_{|\theta| \leq \eta} f(\theta) p_k(\theta) d \theta
+ \int_{\eta \leq |\theta| \leq \delta}^{} f(\theta) p_k(\theta) d \theta
+ \int_{\delta \leq |\theta| \leq \pi}^{} f(\theta) p_k(\theta) d \theta \\
= B_k + C_k + D_k
$$

When $0 \leq |\theta| \leq \eta$

$$ 
\begin{align*}
f(\theta) &\geq \frac{f(0)}{2} \\
p(\theta) &\geq 1 + \epsilon / 2 \\
&\Rightarrow \\
p_k(\theta) & \geq (1 + \epsilon / 2)^k \\
&\Rightarrow \\
B_k & \geq \frac{f(0)}{2} (1 + \epsilon / 2) ^k (2 \eta) \\
&= f(0) \eta (1 + \epsilon / 2) ^k
\end{align*} 
$$

So $B_k \rightarrow +\infty$ as $k \rightarrow +\infty$.

When $\eta \leq |\theta| \leq \delta$ 

$$ 
\begin{align*}
f(\theta) &\geq \frac{f(0)}{2} > 0 \\
\epsilon + \cos \theta &\geq \epsilon + \cos \delta > 0 \\
& \Rightarrow f(\theta) p_k(\theta) > 0 \\
& \Rightarrow C_k \geq 0 \\
\end{align*} 
$$

When $\delta \leq |\theta| \leq \pi$,

Since $f(\theta)$ is integrable on $[-\pi, \pi]$, so $f(\theta)$ is
bounded, i.e. $|f(\theta)| \leq B$.

Also

$$ 
\begin{align*}
|p(\theta)| &\leq (1 - \epsilon / 2) \\
&\Rightarrow \\
|p(\theta)|^k &\leq (1 - \epsilon / 2)^k \\
&\Rightarrow \\
|D_k| &\leq \int_{\delta \leq |\theta| \leq \pi}
|f(\theta) p_k(\theta)| d \theta \\
&\leq B(1- \epsilon / 2)^k \cdot 2(\pi - \delta)
\end{align*} 
$$

So $|D_k| \rightarrow 0$ as $k \rightarrow +\infty$.

Together we have $A_k = B_k + C_k + D_k \rightarrow +\infty$
as $k \rightarrow +\infty$. 

So we reach a contradiction. Which means $f(0) = 0$.

Next, if $f(\theta)$ is a complex valued 
function, such that
$f(\theta) = g(\theta) + i h(\theta)$, where
$g, h$ are real valued function. 

First note

$$
\begin{align*}
\hat{\overline{f}}(n)
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} \overline{f}(\theta) e^{-in \theta} d \theta \\
&= \overline{
\frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{in \theta} d \theta
} \\
&= \overline{\hat{f}(-n)} \\
&= 0
\end{align*} 
$$

Then

$$
\begin{align*}
\hat{g}(n) 
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} g(\theta) e^{-in \theta} d \theta \\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} \frac{f(\theta) + \overline{f(\theta)}}{2} e^{-in \theta} d \theta \\
&= \frac{1}{2} (\hat{f}(n) + \hat{\overline{f}}(n)) \\
&= 0
\end{align*} 
$$

Similerly, $\hat{h}(n) = 0$.

If $f(0) \neq 0$, then either
$g(0) \neq 0$ or $h(0) \neq 0$.
Then we can reuse the case when $f$ is
a real valued function.

This concludes the proof.

$\square$

### Corollary 2.2

If $f$ is continuous on the circle and $\hat{f}(n) = 0$ for all
$n \in \mathbb{Z}$ , then $f = 0$.

$\square$

### Corollary 2.3

Suppose that $f$ is a continuous function on the circle and
that the Fourier series of $f$ is absolutely convergent, 

$$ 
\sum_{n = -\infty}^{\infty} | \hat{f}(n) | < \infty
$$

Then, the Fourier series converges uniformly to $f$, that is,

$$ 
\lim_{N \to \infty} S_N(f)(\theta) = f(\theta) \quad \text{uniformly in } \theta
$$

**Proof**:

The $N$ th partial sum is defined as

$$ 
S_N(f)(\theta) = \sum_{n = -N}^{N} \hat{f}(n) e^{in\theta}
$$

Since $\sum_{n = -\infty}^{\infty} | \hat{f}(n) | < \infty$ we know
$S_N(f)(\theta)$ converges uniformly to a function $g(\theta)$. Furthurmore,
each $S_N(\theta)$ is continuous function, then $g(\theta)$ is continuous.

Given any $k$, we want to show $\hat{g}(k) = \hat{f}(k)$.

First note as long as $N > |k|$, $\widehat{S_N(f)}(k) = \hat{f}(k)$.

Also note $S_N(f)(\theta) e^{-ikθ}$ converges uniformly to $g(\theta) e^{-ikθ}$.

For understanding analysis 2nd ed. theorem 7.4.4 (Integrable Limit Theorem).

We know

$$ 
\lim_{N \to \infty} \frac{1}{2 \pi}\int_{0}^{2\pi} S_N(f)(\theta) e^{-ikθ} =
\frac{1}{2 \pi}\int_{0}^{2\pi} g(\theta) e^{-ikθ} d \theta
$$

The left side of the equation is

$$ 
\lim_{N \to \infty} \frac{1}{2 \pi}\int_{0}^{2\pi} S_N(f)(\theta) e^{-ikθ} d \theta =
\lim_{N \to \infty} \widehat{S_N(f)}(k) =
\lim_{N \to \infty} \hat{f}(k) = \hat{f}(k)
$$

The right side of the equation is

$$ 
\frac{1}{2 \pi}\int_{0}^{2\pi} g(\theta) e^{-ikθ} d \theta = \hat{g}(k)
$$

Therefore we have $\hat{g}(k) = \hat{f}(k)$.
So $\widehat{(f-g)}(n) = 0$.

Then apply Corollary 2.2, we know, $f = g$.

This concludes the proof.

$\square$

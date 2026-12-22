# Chapter 0. Useful Equations

* Integral by parts

$$ 
f(b) g(b) - f(a) g(a)
= \int_{a}^{b} f'(x) g(x) dx +
\int_{a}^{b} f(x) g'(x) dx
$$

* Change of variables

* $f$ is a real function defined on $[a,b] \subset \mathbb{R}$, if
$f$ riemann integrable, then $f$ is bounded.

**Proof**:

We prove by contraposition.
We want to prove if $f$ is not bounded,
then $f$ is not integrable.

Assume $P$ is a partition of $[a,b]$, $a = x_1 < x_2 < \cdots < x_n = b$.
then we can find at least a $i$ such that $f$ is not bounded
in $[x_i, x_{i+1}]$, otherwise $f$ is bounded on $[a,b]$.
Then on $[x_i, x_{i+1}]$, either the supremum of $f$
is $+ \infty$ or the infimum of $f$ is $- \infty$.
Then either $U(f, P) = +\infty$ or $L(f,P) = -\infty$.

Then $f$ is not integrable.

$\square$

## Useful Theorems from Understanding Analsis 2nd Ed

#### Theorem 7.4.4 (Integrable Limit Theorem).
  
Assume that $f_n → f$ uniformly on $[a,b]$ and that each $f_n$ is integrable.
Then, $f$ is integrable and

$$ 
\lim_{n \to \infty} \int_{a}^{b} f_n = \int_{a}^{b} f
$$


# Chapter 2. BASIC PROPERTIES OF FOURIER SERIES

## 2.1 Examples and formulation of the problem

## 2.3 Convolutions

Here is one small step for proving Proposition 3.1 (vi):

If $f(x,y)$ defined in $[a,b] \times [c,d] \subset \mathbb{R}^2$, and
it's a continuous function. Then the order of integration can be changed.

$$ 
\int_{a}^{b}
\left( \int_{c}^{d} f(x,y) dy \right) dx
=
\int_{c}^{d}
\left( \int_{a}^{b} f(x,y) dx \right) dy
$$

ChatGPT gives this results:

Define

$$ 
F(x,y)=\int_a^x\int_c^y f(s,t)\,dt\,ds.
$$

$$
\frac{\partial^2 F}{\partial y\,\partial x}(x,y)=f(x,y).
$$

I would like to prove this. Let 

$$ 
g(s, y) = \int_c^y f(s,t)\,dt
$$

Given any fixed $y_0$, since $f(s,t)$ is continuous on the close set $[a,b] \times [c,d]$,
it's uniformly continuous on $[a,b] \times [c,d]$.

Then given any $\epsilon$, we can find $\delta$, as long as $|s'-s| < \delta$,
$|f(s,y_0) - f(s',y_0)| < \frac{\epsilon }{y_0 - c}$.

So

$$
\begin{align*}
|g(s,y_0) - g(s',y_0)|
&= |\int_{c}^{y_0}f(s,t) dt - \int_{c}^{y_0}f(s',t) dt| \\
& \leq
\int_{c}^{y_0} |f(s,t) - f(s',t)| dt \\
&< \frac{\epsilon }{y_0 - c} (y_0 - c) \\
&= \epsilon
\end{align*} 
$$

So $g(s, y_0)$ is continuous, thus integrable. Then

$$ 
F(x,y) = \int_{a}^{x} g(s,y) ds
$$

From the fundamental theorem of calculus,

$$
\frac{\partial F}{\partial x} (x, y) = g(x,y) = \int_{c}^{y} f(x,t) dt
$$

Then use the the fundamental theorem of calculus again

$$ 
\begin{align*}
\frac{\partial^2 F}{\partial y\,\partial x}(x,y)
&= \frac{\partial g}{\partial y} (x, y) \\
&= f(x,y)
\end{align*} 
$$

Next we want to prove

$$ 
\frac{\partial F}{\partial y}(x,y)
=
\int_a^x f(s,y)\,ds,
$$

On the left side

$$
\begin{align*}
\frac{F(x, y+h) - F(x, y)}{h}
&=
\frac{1}{h}
\left( 
    \int_{a}^{x} g(s,y+h) ds -
    \int_{a}^{x} g(s,y) ds
 \right) 
\end{align*} 
$$

And note $g(s, y) = \int_c^y f(s,t)\,dt$.

So

$$ 
\begin{align*}
\frac{1}{h}
\left( 
    \int_{a}^{x} g(s,y+h) ds -
    \int_{a}^{x} g(s,y) ds
 \right)
 &=
\int_{a}^{x}
\frac{1}{h}
\left( \int_y^{y+h} f(s,t)\,dt \right) ds
\end{align*} 
$$

Then consider

$$ 
\begin{align*}
\int_{a}^{x}
\frac{1}{h}
\left( \int_y^{y+h} f(s,t)\,dt \right) ds
-
\int_{a}^{x} f(s, y) ds
&=
\int_{a}^{x}
\left( 
\frac{1}{h} \int_{y}^{y+h} f(s,t) dt - f(s,y)
\right) ds \\
&=
\int_{a}^{x}
\left( 
\frac{1}{h} \int_{y}^{y+h} (f(s,t) - f(s,y))dt 
\right) ds
\end{align*} 
$$

Since $f(x,y)$ is continuous, then it's uniformly continuous.
Then for any $s$ we can find $h$, if $t \in [y,y+h]$,
$|f(s,t) - f(s,y)| < \frac{\epsilon}{|x-a|}$.

So

$$ 
\begin{align*}
\left| 
\int_{a}^{x}
\left( 
\frac{1}{h} \int_{y}^{y+h} (f(s,t) - f(s,y))dt 
\right) ds
 \right| 
& \leq 
\int_{a}^{x}
\left| 
\left( 
\frac{1}{h} \int_{y}^{y+h} (f(s,t) - f(s,y))dt 
\right)
 \right| ds \\
& \leq 
\int_{a}^{x}
\left( 
\frac{1}{h}
\int_{y}^{y+h}
\left| 
f(s,t) - f(s,y)
 \right| dt
 \right) ds
 \\
& <
\int_{a}^{x}
\left( 
\frac{1}{h}
\int_{y}^{y+h}
\frac{\epsilon}{|x-a|} dt \right) ds \\
&=
\int_{a}^{x}
\frac{\epsilon}{|x-a|} ds \\
&= \epsilon
\end{align*} 
$$

So

$$ 
\begin{align*}

\frac{\partial F}{\partial y}(x,y)
&=
\lim_{h \to 0}
\frac{F(x, y+h) - F(x, y)}{h} \\
&=
\lim_{h \to 0}
\frac{1}{h}
\left( 
    \int_{a}^{x} g(s,y+h) ds -
    \int_{a}^{x} g(s,y) ds
 \right) \\
&=
\int_a^x f(s,y)\,ds
\end{align*} 
$$
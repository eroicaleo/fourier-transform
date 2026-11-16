# Chapter 2. BASIC PROPERTIES OF FOURIER SERIES

## 2.2

In this exercise we show how the symmetries of a function imply 
certain properties of its Fourier coeffcients. Let $f$ be a 
2 $\pi$-periodic Riemann integrable function defined on $\mathbb{R}$.

(c) Prove that if $f$ is odd, then
$\hat{f}(n) = -\hat{f}(-n)$ 
and we get a sine series.

**Proof**:

We will compute the Fourier coeffcients for odd $n$:
Let $\theta = -\eta$,

$$
\begin{align*}
\hat{f}(n)
&=
\frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{-in \theta} d \theta \\
&=
-\frac{1}{2 \pi} \int_{\pi}^{-\pi} f(-\eta) e^{in \eta} d \eta \\
&=
\frac{1}{2 \pi} \int_{\pi}^{-\pi} f(\eta) e^{in \eta} d \eta \\
&=
-\frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\eta) e^{in \eta} d \eta \\
&= - \hat{f}(-n) \\
\end{align*}
$$

$\square$

(d) Suppose that $f(\theta+\pi) = f(\theta)$ for all
$\theta \in \mathbb{R}$. Show that $\hat{f}(n) = 0$
for all odd $n$.

**Proof**:

We will compute the Fourier coeffcients for odd $n$:

$$ 
\frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{-in \theta} d \theta
= \frac{1}{2 \pi} \int_{-\pi}^{0} f(\theta) e^{-in \theta} d \theta
+ \frac{1}{2 \pi} \int_{0}^{\pi} f(\theta) e^{-in \theta} d \theta
$$

Let $\theta = \eta + \pi$

Then

$$
\begin{align*}
\frac{1}{2 \pi} \int_{0}^{\pi} f(\theta) e^{-in \theta} d \theta
&= 
\frac{1}{2 \pi} \int_{-\pi}^{0} f(\eta + \pi) e^{-in (\eta + \pi)} d \eta \\
&= \frac{e^{-in \pi}}{2 \pi} \int_{-\pi}^{0} f(\eta) e^{-in \eta} d \eta
\\
&= \frac{e^{i \pi}}{2 \pi} \int_{-\pi}^{0} f(\eta) e^{-in \eta} d \eta
& n \text{ is odd} \\
&= -\frac{1}{2 \pi} \int_{-\pi}^{0} f(\eta) e^{-in \eta} d \eta
& \text{euler's identity}
\end{align*}
$$

So for odd $n$, $\hat{f}(n) = 0$.

$\square$

(e) Show that $f$ is real-valued if and only if $\overline{\hat{f}(n)} = \hat{f}(-n)$ for all $n$

**Proof**:

$\Rightarrow$

$$
\begin{align*}
\overline{\hat{f}(n)}
&=
\overline{\frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{-in \theta} d \theta} 
\\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} \overline{f(\theta) e^{-in \theta}} d 
\theta \\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) 
\overline{e^{-in \theta}} d \theta & \qquad f \text{ is real} \\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{in \theta} d \theta \\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{-i (-n) \theta} d \theta \\
&= \hat{f}(-n)
\end{align*} 
$$

$\Leftrightarrow$

With $f$ is just a integrable function, this side is not true. Let

$$ 
f(\theta) =
\begin{cases}
    i &\text{if } \theta = 2n \pi \\
    1 &\text{elsewhere}\\
\end{cases} 
$$

Then

$$ 
\hat{f}(n) =
\begin{cases}
    1 &\text{if } n = 0 \\
    0 &\text{if } n \neq 0 \\
\end{cases} 
$$

This is a counter example.

So we assume $f$ is continuous. Let $f(\theta) = g(\theta) + i h(\theta)$
where, $g, h$ are all continuous real function.

$$
\begin{align*}
\hat{f}(n) &=
\frac{1}{2 \pi} \int_{-\pi}^{\pi} f(\theta) e^{-in \theta} d \theta \\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} (g(\theta) + i h(\theta)) e^{-in \theta} d \theta \\
&= \frac{1}{2 \pi} \int_{-\pi}^{\pi} g(\theta) e^{-in \theta} d \theta
+
\frac{i}{2 \pi} \int_{-\pi}^{\pi} h(\theta) e^{-in \theta} d \theta \\
&=
\hat{g}(n) + i \hat{h}(n)
\end{align*} 
$$

We use the $\Rightarrow$ direction, so we have

$$ 
\overline{\hat{g}(n)} = \hat{g}(-n) \\
\overline{\hat{h}(n)} = \hat{h}(-n) \\
$$

Furthermore, since

$$
\begin{align*}
\overline{\hat{f}(n)} 
&= \overline{\hat{g}(n) + i \hat{h}(n)} \\
&= \overline{\hat{g}(n)} + \overline{i\hat{h}(n)} \\
&= \hat{g}(-n) - i \hat{h}(-n)
\end{align*} 
$$

On the other hand

$$ 
\begin{align*}
\overline{\hat{f}(n)}
&= \hat{f}(-n) \\
&= \hat{g}(-n) + i \hat{h}(-n)
\end{align*}
$$

That means $\hat{h}(n) = 0$ for all $n$.

Then we need to apply "Theorem 2.1", and we can see $h(\theta) = 0$.
So $f(\theta) = g(\theta)$, so it's a real function.

$\square$

(a) Show that the Fourier series of the function $f$ can be written 
as

$$ 

$$

See below



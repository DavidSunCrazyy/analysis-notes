**命题 3.1 (Hölder 不等式).** 设 $p \in [1, \infty]$, $f \in L^p(\mu; \mathbb{C})$, $g \in L^q(\mu; \mathbb{C})$, $\frac{1}{p} + \frac{1}{q} = 1$, 则 $fg \in L^1$ 并且

$$
\|fg\|_{L^1} \le \|f\|_{L^p} \|g\|_{L^q}. \tag{1.2}
$$

**证明:** 可取代表元，从而不妨认为 $f \in \mathcal{L}^p$, $g \in \mathcal{L}^q$. 对 $p=1$ 或 $p=\infty$, 不等式显然。另外，如果 $\|f\|_p$ 或者 $\|g\|_q$ 为零（从而 $f$ 或 $g$ 几乎处处为零）则不等式也自然成立。因此我们假设 $\|f\|_p > 0$, $\|g\|_q > 0$. 此时若定义

$$
\tilde{f} = \frac{f}{\|f\|_p}, \quad \tilde{g} = \frac{g}{\|g\|_q},
$$

则 $\|\tilde{f}\|_p = 1 = \|\tilde{g}\|_q$. 并且 $\|\tilde{f}\tilde{g}\|_1 \le 1$ 意味着 $\|fg\|_1 \le \|f\|_p \|g\|_q$（利用“范数”的正齐次性）。因此我们只需对 $\|f\|_p = 1$ 且 $\|g\|_q = 1$ 的情形证明。

我们注意到前面的关于正数的 Young 不等式，有

$$
|f(x)g(x)| \le \frac{1}{p}|f(x)|^p + \frac{1}{q}|g(x)|^q, \quad \mu\text{-a.e.}
$$

两端积分得到

$$
\|fg\|_{L^1} \le \frac{1}{p}\|f\|_p^p + \frac{1}{q}\|g\|_q^q = 1.
$$

命题得证。
$\square$
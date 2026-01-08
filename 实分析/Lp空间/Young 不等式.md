接下来我们验证，$p \in [1, \infty]$ 时，$(L^p, \|\cdot\|_p)$ 是 $\mathbb{C}$-Banach 空间，也就是说 $\|\cdot\|_p$ 是 $L^p(X, \mu; \mathbb{C})$ 上的范数，并且 $L^p$ 在该范数下是完备的。对于第一个结论，我们只需要证明 $\|f + g\|_p \le \|f\|_p + \|g\|_p$ 对所有的 $f, g \in \mathcal{L}^p$ 成立（确实，对 $L^p$ 中各元素 $[f], [g]$，仅需分别取等价类中代表元验证）。这即为 $L^p$ 上的 Minkowski 不等式。为了证明它，我们需要简单而非常有用的 Hölder 不等式。

为此我们先引入 Hölder 共轭指标对 $(p, p')$，满足

$$
\frac{1}{p} + \frac{1}{p'} = 1. \tag{1.1}
$$

也就是，对于 $p \in (1, \infty)$，$p' = \frac{p}{p-1}$（注意此时 $p'$ 仍属于 $(1, \infty)$）；而 $1$ 和 $\infty$ 互为 Hölder 共轭。另外我们回忆一个事实：对任意的 $a, b \ge 0$，和 $p \in (1, \infty)$，有

$$
ab \le \frac{1}{p} a^p + \frac{1}{q} b^q,
$$

其中 $q = p' = \frac{p}{p-1}$。确实，对 $a, b > 0$，上式可由 $x \mapsto \log x$ 在 $(0, \infty)$ 的凹性验证。此不等式常被称为 Young 不等式。
#### 3.4.1 $L^q$ 范数的等价刻画

我们先来给 $L^q$ 范数一个等价刻画，它也给出了使 $\Phi: g \mapsto \phi_g$ 为单射的充分条件。

---

**定理 3.16.** 在一般测度空间 $(X, \mathscr{F}, \mu)$ 下，对 $1 \le q < \infty$，对所有 $g \in L^q(\mu)$，有

$$
\|g\|_q = \|\phi_g\|_{\mathcal{L}} = \sup \left\{ \left| \int_X fg \, d\mu \right| : \|f\|_p = 1 \right\}.
$$

如果 $\mu$ 还是 $\sigma$-有限的，则上式对 $q = \infty$ 也成立。

**证明：** 首先，如果 $g = 0$，欲证等式 $\|g\|_q = \|\phi_g\|_{\mathcal{L}}$ 对所有 $1 \le q \le \infty$ 都成立。因此以下假设 $\|g\|_q > 0$。并且，我们已看到 $\|\phi_g\|_{\mathcal{L}} \le \|g\|_q$ 总成立，以下只需证明 $\|g\|_q \le \|\phi_g\|_{\mathcal{L}}$。

**$1 \le q < \infty$ 的情形。** 先看 $1 < q < \infty$。此时我们令

$$
f(x) = \frac{|g(x)|^{q-1} \overline{\mathrm{sgn}(g(x))}}{\|g\|_q^{q-1}}
$$

这里 $\mathrm{sgn}(z) = \frac{z}{|z|} \in \{|\zeta|=1\} \subset \mathbb{C}$ 是符号函数 ($\mathrm{sgn}(0)$ 定义为 $0$); 总有 $z\mathrm{sgn}(z) = |z|$。我们计算验证 ($p(q-1)=q$)

$$
\int_X |f(x)|^p = \frac{1}{\|g\|_q^q} \int_X |g(x)|^{q-1} p \, d\mu = \frac{1}{\|g\|_q^q} \int |g|^q = 1.
$$

并且，

$$
\int_X fg \, d\mu = \frac{1}{\|g\|_q^{q-1}} \int_X |g|^{q-1} |g| = \|g\|_q.
$$

由于 $f \in L^p$ 且 $\|f\|_p = 1$，这就验证了 $\|g\|_q \le \|\phi_g\|_{\mathcal{L}}$ 从而完成了 $q \in (1,\infty)$ 时的证明。

$q=1$, $p=\infty$ 时，上面的构造仍然可行，此时 $f(x) = \overline{\mathrm{sgn}(g(x))}$，由于 $\|g\|_1 > 0$，知 $\{|g|>0\}$ 为正测度集，从而 $f \in L^\infty$ 并且 $\|f\|_\infty = 1$。又有

$$
\int_X fg \, d\mu = \int_X |g(x)| \, d\mu = \|g\|_1,
$$

得到 $\|g\|_1 \le \|\phi_g\|_{\mathcal{L}}$。

**$q = \infty$ 的情形：** 此时回忆 $\|g\|_\infty > 0$ 并不是积分定义的！对任意的 $\varepsilon > 0$，根据 $L^\infty$ 范数的定义，$E = \{|g(x)| > \|g\|_\infty - \varepsilon\}$ 的测度为正，如果 $0 < \mu(E) < \infty$，我们就可以考虑

$$
f(x) = \frac{\overline{\mathrm{sgn}(g(x))}}{\mu(E)}.
$$

显然有 $\|f\|_1 = 1$ (因为在 $E$ 上 $|\mathrm{sgn}(g(x))| = 1$)，并且

$$
\int_X fg \, d\mu = \fint_E |g(x)| \, d\mu \ge \|g\|_\infty - \varepsilon.
$$

这里 $\fint_E$ 是积分平均。这就说明了 $\|g\|_\infty \le \varepsilon + \|\phi_g\|_{\mathcal{L}}$ 成立。由 $\varepsilon$ 任意性知 $\|g\|_\infty \le \|\phi_g\|_{\mathcal{L}}$ 完成证明。但是，一般测度空间下，对 $g \in L^\infty$，我们不能保证 $\{|g|>0\}$ 的测度有限，从而上面构造的 $f$ (为零) 失效。但是，如果 $\mu$ 为 $\sigma$-有限，我们总可以找到 $E$ 的可测子集 $\tilde{E} \subset E$ 使得 $0 < \mu(\tilde{E}) < \infty$；确实，如果 $\{X_n\}$ 是一列测度有限的集合并且 $X_n$ 递增到 $X$，则 $E \cap X_n$ 单调递增并且测度递增到无穷，不妨设 $0 < \mu(X_n) < \infty$，则令 $\tilde{E} = E \cap X_n$ 即可。将上面构造中的 $E$ 替换为 $\tilde{E}$，仍可得到结论。这就完成了 $q = \infty$ 时的证明！

---

**注记.** 从证明过程看，对 $q = \infty$ 的情形，我们得到 $\|g\|_\infty = \|\phi_g\|_{\mathcal{L}}$ 的关键是用到集合 $\{|g|>0\}$ 如果测度无限，它必须有测度为正实数的子集。因此，我们可以将定理叙述中 $\mu$ 是 $\sigma$-有限测度放弱为“$\mu$ 是半有限测度”，意思是，如果 $\mu(E) = \infty$，则存在可测子集 $F \subset E$ 使得 $0 < \mu(F) < \infty$。

我们注意到，定理 **3.16** 说明：对所有 $1 \le q < \infty$，$\Phi: L^q \to (L^p)^*$ 是单射，确实如果 $\Phi(g) = \phi_g$ 是零值泛函，则 $\|g\|_q \le \|\phi_g\| = 0$。从而 $g = 0$。在 $\mu$ 是 $\sigma$-有限（实际只需要半有限）的情形下，$L^\infty$ 嵌入 $(L^1)^*$ 也成立（是单射）。

定理 **3.16** 给出的 $L^q$ 范数的等价刻画很有用，我们用它再次证明 Minkowski 不等式：假设 $f,g \in L^p$, $1 \le p \le \infty$，则 $\|f+g\|_p \le \|f\|_p + \|g\|_p$。

为此，已知 $f+g \in L^p = (L^q)^*$。任取 $h \in L^q$, $\|h\|_q = 1$，计算验证

$$
\left| \int (f+g)h \, d\mu \right| = |\phi_f(h) + \phi_g(h)| \le \|\phi_f\|_{\mathcal{L}} + \|\phi_g\|_{\mathcal{L}},
$$

由此知 $\|f+g\|_p \le \|f\|_p + \|g\|_p$。

同样的方法，我们来证明关于卷积的 Young 不等式。

---

**命题 3.17 (Young 不等式).** 假设 $p,q,r \in [1,\infty]$ 使得 $\frac{1}{p} + \frac{1}{q} = 1 + \frac{1}{r}$。假设 $f \in L^p(\mathbb{R}^d)$, $g \in L^q(\mathbb{R}^d)$，则 $f*g \in L^r(\mathbb{R}^d)$，并且

$$
\|f * g\|_r \le \|f\|_p \|g\|_q.
$$

**n.b.** 这里的测度空间是 $\mathbb{R}^d$ 上的 Lebesgue 测度空间，为的是 $f*g$ 有定义，此外证明还需要 $m_{\mathbb{R}^d}$ 以及 $m_{\mathbb{R}^{2d}}$ 的平移不变性等。卷积运算可以推广到 LCH 拓扑群上，Young 不等式仍然成立，但这需要在此拓扑群上有群作用下不变的测度——Haar 测度。

**证明：** 记 $p', q', r'$ 分别是 $p, q, r$ 的 Hölder 共轭指标。利用卷积运算的双线性，以及命题 **3.16** 对 $L^r$ 范数的刻画，我们只需证明对任意的 $f \in L^p$, $g \in L^q$ 和 $h \in L^{r'}$，满足它们各自的范数都是 1，则有

$$
\left| \int (f*g) h \, dx \right| \le \int_{\mathbb{R}^{2d}} |f(x-y)| |g(y)| |h(x)| \, dx dy \le 1.
$$

为此，我们选取待定的系数 $\alpha, \beta$ 和 $\theta$ 均属于 $[0,1]$，将上式最后一个积分中的积分项视为如下三个 $\mathbb{R}^{2d}$ 上函数的乘积，

$$
|f(x-y)|^\alpha |h(x)|^{1-\theta}, \; |h(x)|^\theta |g(y)|^{1-\beta}, \; |g(y)|^\beta |f(x-y)|^{1-\alpha};
$$

注意到条件推出

$$
\frac{1}{q} = \frac{1}{p'} + \frac{1}{r'}, \quad \frac{1}{p} = \frac{1}{q'} + \frac{1}{r'}, \quad \frac{1}{p'} + \frac{1}{q'} + \frac{1}{r} = 1.
$$

特别的，$r \ge \max\{p,q\}$, $p' \ge q$, $q' \ge p$。因此我们可以取 $\alpha = \frac{p}{q'}$, $\beta = \frac{q}{r}$, $\theta = \frac{r'}{p'}$。并且可以验证

$$
\begin{cases}
\alpha q' = p, & (1-\theta) q' = r'; \\
\theta p' = r', & (1-\beta) p' = q; \\
\beta r = q, & (1-\alpha) r = p.
\end{cases}
$$

将前面提到的三组函数都视为 $\mathbb{R}^{2d}$（配有 Lebesgue 测度结构），对指标 $q', p', r'$ 根据 $\frac{1}{q'} + \frac{1}{p'} + \frac{1}{r} = 1$ 用 Hölder 不等式（多个指标的版本）。注意到

$$
\||f(x-y)|^\alpha |h(x)|^{1-\theta}\|_{L^{q'}(\mathbb{R}^{2d})}^{q'} = \int_{\mathbb{R}^{2d}} |f(x-y)|^p |h(x)|^{r'} \, dx dy = \|f\|_{L^p(\mathbb{R}^d)}^p \|h\|_{L^{r'}(\mathbb{R}^d)}^{r'} = 1,
$$

得到第一组函数的 $L^{q'}(\mathbb{R}^{2d})$ 范数不大于 1。类似的，可以得到第二组和第三组的 $L^{p'}$ 和 $L^r$ 范数也都不大于 1。因此

$$
\int_{\mathbb{R}^{2d}} |f(x-y)| |h(x)| |g(y)| \, dx dy \le 1, \quad \forall f \in L^p, g \in L^q, h \in L^{r'}, \text{且 } \|f\|_p = \|g\|_q = \|h\|_{r'} = 1.
$$

由此得到（卷积的）Young 不等式。（值的指出，Young 不等式 $\|f*g\|_r \le C \|f\|_p \|g\|_q$ 的最佳常数 $C$ 实际小于 1！参见 Lieb-Loss 的分析学专著。）

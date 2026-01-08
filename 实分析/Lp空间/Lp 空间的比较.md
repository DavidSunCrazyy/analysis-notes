### 3.2.2 $L^p$ 空间的比较

前面我们看到，在测度空间 $(X, \mathcal{F}, \mu)$ 上，对 $p \in [1, \infty)$, $L^p(\mu; \mathbb{C})$ 配上范数 $\|\cdot\|_p$ 构成了一个 $\mathbb{C}$-Banach 空间。特别的，$L^2(\mu; \mathbb{C})$ 是 Hilbert 空间。

对 $p \in (0,1)$, $\|\cdot\|_p$ 不再是 $L^p(\mu; \mathbb{C})$ 的范数, 但是 $\rho_p(f,g) := \|f-g\|_p^p$ 给出了 $L^p(\mu; \mathbb{C})$ 上的一个距离，使之成为一个度量空间（当然又是拓扑空间），并且是完备的。

**问题**: 对于不同的指标 $0 < p < q \leq \infty$, 空间 $L^p(\mu)$ 和 $L^q(\mu)$ 是否有包含关系？

> **对有限测度空间**, 有结论：指标越大对应的函数空间越小。

**命题 3.11.** 假设 $(X, \mathcal{F}, \mu)$ 为有限测度空间，则如果 $0 < p < r \leq \infty$, 则 $L^r(\mu; \mathbb{C}) \subset L^p(\mu; \mathbb{C})$, 并且有
$$
\|f\|_{L^p} \leq \|f\|_{L^r} (\mu(X))^{\frac{1}{p} - \frac{1}{r}}.
\quad (2.3)
$$

注意，这里可以不要求 $p,r \geq 1$. 我们有如下观察：由于 $\mu(X) < \infty$, 恒为 1 的常值函数 $\mathbf{1}$ 属于所有 $L^q$, $0 < q \leq \infty$, 并且当 $q < \infty$ 时 $\|\mathbf{1}\|_{L^q} = (\mu(X))^{\frac{1}{q}}$.

**证明**: 我们对 $f$ 和 $\mathbf{1}$ 使用 Hölder 不等式：
$$
\|f\|_p = \|f\mathbf{1}\|_p \leq \|f\|_r \|\mathbf{1}\|_s,
$$
这里 $\frac{1}{p} = \frac{1}{p} + \frac{1}{s}$. 前面已经计算 $\|\mathbf{1}\|_s = (\mu(X))^{\frac{1}{s}}$, 从而完成证明。
$\square$

在证明中我们使用了 Hölder 不等式的推广形式：对 $0 < p,q,r \leq \infty$, 满足 $\frac{1}{r} = \frac{1}{p} + \frac{1}{q}$, 有：如果 $f \in L^p$, $g \in L^q$, 则 $fg \in L^r$, 且
$$
\|fg\|_r \leq \|f\|_p \|g\|_q.
\quad (2.4)
$$

**证明**: 条件意味着 $r \leq \min\{p,q\}$, 以及 $1 = \frac{r}{p/r} + \frac{r}{q/r}$. 因此 $\frac{p}{r}, \frac{q}{r}$ 是一对 Hölder 共轭指标. 另外 $f \in L^p$, $g \in L^q$ 意味着 $|f|^r \in L^{p/r}$, $|g|^r \in L^{q/r}$. 因此我们对 $|f|^r$ 和 $|g|^r$ 关于这对 Hölder 共轭指标使用通常的 Hölder 定理得到
$$
\|fg\|_r^r = \int_X |f|^r |g|^r d\mu = \||f|^r |g|^r\|_1 \leq \||f|^r\|_{\frac{p}{r}} \||g|^r\|_{\frac{q}{r}}.
$$
直接计算验证 $\||f|^r\|_{\frac{p}{r}} = \|f\|_p^r$, $\||g|^r\|_{\frac{q}{r}} = \|f\|_q^r$. 代入上式并求 $r$ 次根得到(2.4).
$\square$

当然，不难举例验证对于有界测度空间，$p < r$ 时，一般没有 $L^p \subset L^r$.

**练习 3.6.** 假设 $N \in \mathbb{N}^*$, $p_1,p_2,\dots,p_N,r \in (0,\infty]$ 满足 $\frac{1}{r} = \sum_{j=1}^N \frac{1}{p_j}$, 则如果 $f_1,\dots,f_N$ 为可测函数满足 $f_j \in L^{p_j}(\mu)$, 则有 $\prod_{j}^N f_j \in L^r$, 并且
$$
\|\prod_{j}^N f_j\|_r \leq \prod_{j}^N \|f_j\|_{p_j}.
$$

---

另一个可以比较的情形是 $(X, \mathcal{F}, \mu)$ 取 $(\mathbb{N}, \mathcal{P}(\mathbb{N}), \#)$ 时. 此时, 常记 $L^p(\mathbb{N}, \#; \mathbb{C})$ 为 $\ell^p(\mathbb{N}; \mathbb{C})$. 不难验证, 对 $0 < p < \infty$,
$$
\ell^p(\mathbb{N}; \mathbb{C}) = \{ \{a_k\}_{k=1}^\infty \subset \mathbb{C} : \sum_{k=0}^\infty |a_k|^p < \infty \}.
$$
也就是说 $\ell^p$ 中元素是满足模的 $p$ 次方可和的数列 $\{a_k\}$. 此时记 $\|\{a_k\}\|_{\ell^p} = (\sum_{k=0}^\infty |a_k|^p)^{\frac{1}{p}}$.

另外,
$$
\ell^\infty(\mathbb{N}; \mathbb{C}) = \{ \{a_k\}_{k=1}^\infty \subset \mathbb{C} : \sup_{k \in \mathbb{N}} |a_k| < \infty \}.
$$
也就是说 $\ell^\infty$ 中元素是其项一致有界的数列 $\{a_k\}$. 此时记 $\|\{a_k\}\|_{\ell^\infty} = \sup_{k \in \mathbb{N}} |a_k|$.

**命题 3.12.** 如果 $0 < p < r \leq \infty$, 则 $\ell^p(\mathbb{N}) \subset \ell^r(\mathbb{N})$. 特别的, 对所有 $0 < p < \infty$, $\ell^p \subset \ell^\infty$. 并且对前面的 $p,r$, 有
$$
\|\{a_k\}\|_{\ell^r} \leq \|\{a_k\}\|_{\ell^p}^{p/r} \|\{a_k\}\|_{\ell^\infty}^{1-p/r}.
\quad (2.5)
$$

**证明**: 当 $r = \infty$ 时, 验证 $\ell^p \subset \ell^\infty$. 确实, 如果 $\sum_{k=1}^\infty |a_k|^p < \infty$, 则 $|a_k| \to 0$ 当 $k \to \infty$ 时成立. 从而存在 $N \in \mathbb{N}^*$ 使得 $|a_n| \leq 1$ 对所有 $n \geq N$ 成立, 从而 $\|\{a_k\}\|_{\ell^\infty} \leq \max\{1, |a_0|, |a_1|, \dots, |a_{N-1}|\}$.

当 $r < \infty$ 时, 如果 $\sum_{k=1}^\infty |a_k|^p < \infty$, 首先上面已经验证存在 $M < \infty$ 使得 $|a_k| \leq M$ 对所有 $k$ 成立. 从而得到
$$
\sum_{k=0}^\infty |a_k|^r = \sum_{k=0}^\infty |a_k|^p |a_k|^{r-p} \leq \sum_{k=0}^\infty |a_k|^p M^{r-p} = M^{r-p} \|\{a_k\}\|_p^p.
$$
显然 $M$ 可取 $\|\{a_k\}\|_\infty$, 从而得到 $\|\{a_k\}\|_r \leq \|\{a_k\}\|_p^{p/r} \|\{a_k\}\|_\infty^{1-p/r}$. 命题得证.
$\square$

注意, 对一般的测度空间（非有限, 也不对应于数列）, $L^p$ 和 $L^q$ 可以没有互相包含的关系. 例如, 在 $(\mathbb{R}^d, \mathcal{M}, m)$ 上, 不难验证:

- 函数 $f(x) = \frac{1}{|x|^\alpha} \mathbf{1}_{B_1(0)}(x)$ 属于 $L^p(\mathbb{R}^d)$ 当且仅当 $\alpha p < d$.
- 函数 $f(x) = \frac{1}{|x|^\alpha} \mathbf{1}_{\mathbb{R}^d \setminus B_1(0)}(x)$ 属于 $L^p(\mathbb{R}^d)$ 当且仅当 $\alpha p > d$.

由此直接得到:

- 对 $p < q$, 令 $\theta = \frac{d}{p} - \frac{d}{q}$, 则函数 $f(x) = \frac{1}{|x|^\alpha} \mathbf{1}_{B_1(0)}(x)$ 属于 $L^p(\mathbb{R}^d)$, 其中 $\alpha = \frac{d}{p} - \theta$, 但它不属于 $L^q(\mathbb{R}^d)$!
- 对 $p < q$, 令 $\theta = \frac{d}{p} - \frac{d}{q}$, 则函数 $f(x) = \frac{1}{|x|^\alpha} \mathbf{1}_{\mathbb{R}^d \setminus B_1(0)}(x)$ 属于 $L^q(\mathbb{R}^d)$, 其中 $\alpha = \frac{d}{q} + \theta$, 但它不属于 $L^p(\mathbb{R}^d)$!
- 函数 $f(x) = \frac{1}{|x|^\alpha}$ 不属于任何 $L^p(\mathbb{R}^d)$!

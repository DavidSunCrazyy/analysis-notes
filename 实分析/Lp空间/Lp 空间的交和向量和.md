### 3.2.3 $L^p$ 空间的交和向量和

接下来引入一个简单的插值公式，它说如果 $f \in L^p \cap L^r$, $0 < p < r \leq \infty$, 则 $f \in L^q$ 对所有 $q \in [p, r]$ 成立。事实上，有：

**命题 3.13.** 假设 $f \in L^p \cap L^r$, $0 < p < r$. 则对所有的 $q \in [p, r]$,

$$
\|f\|_q \leq \|f\|_p^\lambda \|f\|_r^{1-\lambda}, \quad \text{其中} \quad \frac{1}{q} = \frac{\lambda}{p} + \frac{1-\lambda}{r}. \tag{2.6}
$$

**n.b.** $\lambda, q, p, r$ 满足的条件 $\frac{1}{q} = \frac{\lambda}{p} + \frac{1-\lambda}{r}$ 可以由 $(\mathbb{R}^n, \mathscr{B}, m)$ 情形下考虑 $f$ 换成 $kf$ 以及将 $f$ 换成 $S_\delta f$ 时不等式的 scaling 获得。注意到跟 Hölder 不等式中的关系类似，往往需要关于指标的倒数的关系成立。

**证明:** 我们只需注意到指标关系给出 $\frac{1}{q} = \frac{1}{p/\lambda} + \frac{1}{r/(1-\lambda)}$, 也就是 $p/\lambda, r/(1-\lambda)$ 和 $q$ 这三个正数满足推广的 Hölder 不等式(2.4)中的条件。我们将 $|f|$ 分解:

$$
|f| = |f|^\lambda |f|^{1-\lambda},
$$

并注意到 $|f|^\lambda \in L^{p/\lambda}$ 且 $\||f|^\lambda\|_{L^{p/\lambda}} = \|f\|_p^\lambda$; 类似的, $|f|^{1-\lambda} \in L^{r/(1-\lambda)}$ 且 $\||f|^{1-\lambda}\|_{L^{r/(1-\lambda)}} = \|f\|_r^\lambda$. 应用(2.4)即完成验证。
$\square$

上面的插值公式告诉我们，对 $q \in [p, r]$, $L^p \cap L^r \subset L^p \cap L^r$. 而插值不等式给出 $L^p \cap L^r$ 到 $L^q$ 的嵌入变换 $\iota: f \mapsto f$ 的连续性。严格叙述为：

**定理 3.7.** 假设 $1 \leq p < r \leq \infty$, 则 $L^p \cap L^r$ 配上范数

$$
\|f\|_{L^p \cap L^r} = \|f\|_{L^p} + \|f\|_{L^r} \tag{2.7}
$$

是一个 Banach 空间；并且，对所有 $q \in [p, r]$, $L^p \cap L^r$ **连续嵌入** $L^q$, 确切的，

$$
\|\iota\|_{\mathcal{L}(L^p \cap L^r, L^q)} \leq 1. \quad \text{等价的，对所有的 } f \in L^p \cap L^r, \text{ 有 } \|f\|_{L^q} \leq \|f\|_{L^p \cap L^r}.
$$

注意，这里加上 $p \geq 1$ 的条件为的是得到 Banach 空间。另外，我们显然有 Chebyshev 不等式：如果 $f \in L^p(\mu)$, 则对任意的 $\alpha > 0$, $\mu\{|f| > \alpha\} \leq \frac{\|f\|_p^p}{\alpha^p}$.

**证明:** 首先 $L^p \cap L^r$ 是线性空间，我们验证(2.7)给出了其上一个范数并且在该范数诱导的距离下空间是完备的。$\|\cdot\|_{L^p \cap L^r}$ 满足范数公理比较显然，我们只验证完备性。注意到：$\|\cdot\|_{L^p \cap L^r}$ 范数大于等于 $\|\cdot\|_p$ 范数和 $\|\cdot\|_r$ 范数，因此如果 $\{f_n\}_{n=1}^\infty$ 关于范数 $\|\cdot\|_{L^p \cap L^r}$ 是 Cauchy 列，则它关于 $\|\cdot\|_p$ 范数和 $\|\cdot\|_r$ 范数分别也都是 Cauchy 列。由 $(L^p, \|\cdot\|_p)$ 和 $(L^r, \|\cdot\|_r)$ 的完备性，存在 $g \in L^p$, $h \in L^r$, 使得

$$
\|f_n - g\|_{L^p} \to 0, \quad \|f_n - h\|_{L^r} \to 0.
$$

根据 Chebyshev 不等式上式还意味着 $f_n$ 依测度收敛至 $g$, 也依测度收敛至 $h$. 根据依测度收敛极限的唯一性，$g = h$(几乎处处)，因此 $g = h \in L^p \cap L^r$. 上式也说明 $f_n$ 依 $L^p \cap L^r$ 范数收敛至 $g$, 得到完备性。

---

在(2.6)中已得到 $\|f\|_q \leq \|f\|_p^\lambda \|f\|_r^{1-\lambda}$. 利用 Young 不等式 ($ab \leq \frac{1}{1/\lambda} a^{1/\lambda} + \frac{1}{1/(1-\lambda)} b^{\frac{1}{1-\lambda}}$; 这里 $1/\lambda$ 和 $1/(1-\lambda)$ 是大于等于 1 的一对 Hölder 共轭指标)，得到

$$
\|f\|_q \leq \lambda \|f\|_p + (1-\lambda) \|f\|_r \leq \|f\|_p + \|f\|_r = \|f\|_{L^p \cap L^r}.
$$

命题得证。
$\square$

**n.b.** 实际上，证明过程显示，对所有 $0 < p < r \leq 1$, $L^p \cap L^r$ 配上距离 $d(f, g) = \|f-g\|_p^p + \|f-g\|_r^r$ 是完备的度量空间。因为 Chebyshev 不等式 $\mu\{|f| > \alpha\} \leq \frac{\|f\|_p^p}{\alpha^p}$ 对 $p \in (0, 1)$ 也成立。

我们还引入 $L^p(\mu)$ 和 $L^r(\mu)$ 的（向量）和，即

$$
(L^p + L^r)(\mu) = \{f = g + h : \text{其中} g \in \mathcal{L}^p(\mu; \mathbb{C}), h \in \mathcal{L}^r(\mu; \mathbb{C})\}/\mathcal{N}. \tag{2.8}
$$

也就是说，其中元素是一个 $\mathcal{L}^p$ 函数与一个 $\mathcal{L}^r$ 函数的和（对应的等价类）。不难验证这仍然是一个线性空间。

**命题 3.14.** 假设 $1 \leq p < r \leq \infty$, $q \in [p, r]$. 则如果 $f \in L^q$, 那么 $f \in L^p + L^r$. 事实上，对任意的 $t > 0$, 令

$$
g = f \mathbf{1}_{\{|f| \geq t\}}, \quad h = f \mathbf{1}_{\{|f| < t\}}.
$$

则有

$$
f = g + h, \; \|g\|_p \leq t^{1 - \frac{q}{p}} \|f\|_q^{\frac{q}{p}}, \; \|h\|_r \leq t^{1 - \frac{q}{r}} \|f\|_q^{\frac{q}{r}}. \tag{2.9}
$$

**证明:** 我们只需验证，对给定的 $t$, 命题中给出的分解 $f = g + h$ 满足(2.9). 为此，对 $h$, 有

$$
\|h\|_r^r = \int_{\{|f| < t\}} |f|^q |f|^{r-q} d\mu \leq t^{r-q} \int_X |f|^q d\mu = t^{r-q} \|f\|_q^q.
$$

同理，对 $g$, 有

$$
\|g\|_p^p = \int_{\{|f| \geq t\}} |f|^q |f|^{p-q} d\mu \leq t^{p-q} \int_X |f|^q d\mu = t^{p-q} \|f\|_q^q.
$$

命题得证。
$\square$

实际上, $L^p + L^r$ 也可以配上适当的范数构成 Banach 空间，上面的结论推出：

**定理 3.8.** 假设 $1 \leq p < r \leq \infty$, 则 $L^p + L^r$ 配上范数

$$
\|f\|_{L^p + L^r} = \inf\{\|g\|_p + \|h\|_r : f = g + h, g \in L^p, h \in L^r\} \tag{2.10}
$$

是一个 Banach 空间；并且，对所有 $q \in [p, r]$, $L^q$ **连续嵌入** $L^p + L^r$, 确切的，

$$
\|\iota\|_{\mathcal{L}(L^q, L^p + L^r)} \leq C. \quad \text{等价的，对所有的 } f \in L^q, \text{ 有 } \|f\|_{L^p + L^r} \leq C \|f\|_{L^q}.
$$


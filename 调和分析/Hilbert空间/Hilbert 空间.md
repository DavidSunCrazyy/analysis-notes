**定义 3.3.** 我们称把一个完备的内积空间称作是一个 **Hilbert 空间**。

另外，根据内积的 Cauchy-Schwarz 不等式，我们可以定义 $X$ 中向量之间的夹角。特别的，称 $x$ 与 $y$ **正交**，如果 $\langle x, y \rangle = 0$，记为 $x \perp y$。进而可以定义点与集合正交，两个集合正交等概念。容易验证重要的**勾股定理**：

$$
\|x + y\|^2 = \|x\|^2 + \|y\|^2, \quad \text{如果 } x \perp y
$$

---

**练习 3.2 (内积的连续性).** 设 $(\mathcal{H}, \langle \cdot, \cdot \rangle)$ 是一个内积空间，则

- $\langle \cdot, \cdot \rangle$ 是从 $\mathcal{H} \times \mathcal{H}$ 到 $\mathbb{C}$ 的连续映射；
- $\|\cdot\|$ 是从 $\mathcal{H}$ 到 $[0, \infty)$ 的连续映射。

*证明：* 这是内积的定义，以及 Cauchy-Schwarz 不等式的直接推论。$\square$

---

我们来看一些基本例子。

*   **向量空间 $\mathbb{K}^n$:** 这里 $\mathbb{K} = \mathbb{R}$ 或者 $\mathbb{C}$, 配上标准内积

    $$
    \langle x, y \rangle := \sum_{i=1}^{n} x_i \bar{y}_i, \quad x = (x_1, \dots, x_n), \, y = (y_1, \dots, y_n) \in \mathbb{F}^n.
    $$

    这是 $\mathbb{K}$ 上的 $n$ 维内积空间，也是 Hilbert 空间。

*   **$L^2$ 空间.** 考虑一般的测度空间 $(X, \mathcal{F}, \mu)$. 则其上的 $L^2(X, \mathcal{F}, \mu)$ 可以配上标准的内积成为 Hilbert 空间。

    考虑 $(X, \mathcal{F}, \mu)$ 上的 $L^2(X)$ 空间。我们来验证这是一个内积空间，并且该内积诱导的范数是如上定义的 $\|\cdot\|_{L^2}$. 具体的，给定两个 $[f], [g] \in L^2(X, \mathcal{F}, \mu)$ 是 $\mathcal{L}^2$ 函数的等价类，$f$ 和 $g$ 分别是这两个等价类中的代表元, 定义

    $$
    \langle [f], [g] \rangle_{L^2(X, \mathcal{A}, \mu)} = \langle f, g \rangle_{L^2} = \int_X f(x)\overline{g(x)} d\mu.
    $$

    不难验证，这个定义是不依赖于等价类中的代表元的选取的并且定义了一个内积（逐条验证定义即可，注意 $g$ 被取共轭）。显然，$\langle f, f \rangle = \|f\|_{L^2}^2$，诱导了前面的 $L^2$ 范数。

    作为特例，$\ell^2(\mathbb{N})$ 配上

    $$
    \langle \{a_n\}, \{b_n\} \rangle_{\ell^2} = \sum_{n=1}^{\infty} a_n \bar{b}_n
    $$

    是一个内积空间。

---

**定理 3.3 (Riesz-Fischer 定理).** 在测度空间 $(X, \mathcal{F}, \mu)$ 上，对 $1 \leq p \leq \infty$, $(L^p(X), \|\cdot\|_{L^p})$ 是 Banach 空间。当 $p = 2$ 时，$(L^2(X), \langle \cdot, \cdot \rangle_{L^2})$ 是一个 Hilbert 空间。

*证明：* 只有完备性需要证明。在第十四次课我们证明了 $p = 1$ 时的情形。仔细看那里的证明发现，它同样适用于 $L^p, 1 < p < \infty$. 证明过程几乎完全相同。对 $p = \infty$, 证明更为直接。假设 $\{f_n\}$ 是 $\mathcal{L}^\infty$ 中的 Cauchy 列，对每个 $j \in \mathbb{N}^*$, 存在 $n_j$ 使得，对所有的 $n, m \geq n_j$ 都有

$$
\|f_n - f_m\|_{L^\infty} < 2^{-j}.
$$

这意味着存在零测集 $E_j$, 使得

$$
\sup_{x \in E_j^c} |f_n(x) - f_m(x)| < 2^{-j}, \quad \forall m, n \geq n_j.
$$

令 $N = \cup_j E_j$, 则 $N$ 仍为零测集。在 $X \setminus N$ 上，上式仍然成立，对每个 $j$. 它表明对每个 $x \in X \setminus N$, $\{f_n(x)\}_{n \in \mathbb{N}}$ 是 $\mathbb{C}$ 中的 Cauchy 列，从而 $f(x) = \lim_{n \to \infty} f_n(x)$ 逐点定义了一个函数（在 $N$ 上定义为零）；作为可测函数的极限 $f$ 仍然可测。实际上，由上式还可得到 $f_n \rightrightarrows f$ 在 $X \setminus N$ 上成立。从而，$f \in L^\infty$ 并且 $f_n \to f$ 在 $L^\infty$ 下成立。(于品讲义中有关于赋范线性空间完备性的进一步讨论，留做阅读). $\square$

---

**注记.** （**重要**: 在不同的意义下收敛）给定一个函数列 $\{f_i\}_{i \geq 1}$，在我们谈论它收敛到某个函数 $f$ 时，一定要事先界定用的哪个范数。在无穷维空间中，不同的范数可能给出不同的结论（作为对比：如果 $X$ 是有限维赋范线性空间，$X$ 上任意范数定义出的收敛性都是等价的）。我们前面已经引入过不少收敛模式。


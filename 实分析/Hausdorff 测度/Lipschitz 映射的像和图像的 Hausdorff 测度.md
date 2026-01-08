### 4.3.2 Lipschitz 映射的像和图像的 Hausdorff 测度

作为命题 4.7 的直接推论，有如下结论。

**推论 4.8.**

(1) 假设 $f \in C^{0,1}(X,Y)$，则对所有的 $A \subset X$, $s \in [0,\infty)$，有

$$
\mathcal{H}^s(f(A)) \le [f]_{\text{Lip}}^s \mathcal{H}^s(A).
\tag{4.6}
$$

(2) 假设 $1 \le k < n$，$k,n$ 是正整数，$P: \mathbb{R}^n \to \mathbb{R}^k$ 是投影映射 $P(x,x') = x$. 对所有的 $s \in [0,\infty)$，

$$
\mathcal{H}^s(P(A)) \le \mathcal{H}^s(A), \quad \forall A \subset \mathbb{R}^n.
\tag{4.7}
$$

(3) 如果 $f: X \to Y$ 是等距映射，即，

$$
d_Y(f(x), f(x')) = d_X(x, x'), \quad \forall x, x' \in X,
$$

则对所有的 $s \in [0,\infty)$，$\mathcal{H}^s(f(A)) = \mathcal{H}^s(A)$，$\forall A \subset X$.

**证明：** (1) 的证明同命题 4.7 的证明（取其中 $\gamma=1$）。(2) 是 (1) 的直接推论。对于 (3)，一方面由 (1) 以及 $[f]_{\text{Lip}} = 1$ 得到 $\mathcal{H}^s(f(A)) \le \mathcal{H}^s(A)$. 另一方面，$f^{-1}: f(X) \to X$ 也是良好定义的，并且是等距变换，从而 $\mathcal{H}^s(A) = \mathcal{H}^s(f^{-1}(f(A))) \le \mathcal{H}^s(f(A))$. $\square$

我们再引入一个相关的命题，后面会用到：

**命题 4.9.** 对于度量空间 $(X,d_X)$ 和 $(Y,d_Y)$，假设映射 $f,g: X \to Y$ 满足

$$
d_Y(f(x), f(x')) \le M d_Y(g(x), g(x')), \quad \forall x, x' \in X,
$$

其中 $M$ 是一个正常数。则对任意的 $s \in [0,\infty)$，有

$$
\mathcal{H}^s(f(A)) \le M^s \mathcal{H}^s(g(A)), \quad \forall A \subset X.
\tag{4.8}
$$

**n.b.** 由于命题的第一部分对 $f,g$ 没有任何限制，即便 $A$ 是 Borel 集，$f(A),g(A)$ 不一定是 Borel 集。因此命题作为 Hausdorff 外测度成立。

**证明：** 对于 $s=0$ 的情形，条件 (4.8) 说明 $f(A)$ 中元素个数不多于 $g(A)$，故欲证不等式成立。以下设 $s>0$，假设 $\{C_j\}_{j=1}^\infty$ 是覆盖 $g(A)$ 的一列集合，满足 $\text{diam } C_j \le \delta$，总可以假设 $C_j \subset g(A)$ 从而形如 $g(\tilde{C}_j)$，则 $\{\tilde{C}_j\}_{j=1}^\infty$ 覆盖 $A$ 从而 $\{f(\tilde{C}_j)\}$ 覆盖了 $f(A)$. 注意到 $f$ 满足的假设推出

$$
\text{diam } f(\tilde{C}_j) \le M \text{diam } g(\tilde{C}_j) = M \text{diam } C_j, \quad \forall j.
$$

由此得到

$$
\mathcal{H}^s_{M\delta}(f(A)) \le M^s \sum_{j=1}^\infty \left(\frac{\text{diam } C_j}{2}\right)^s.
$$

关于 $\{C_j\}$ 取下确界得到 $\mathcal{H}^s_{M\delta}(f(A)) \le M^s \mathcal{H}^s_\delta(g(A))$. 令 $\delta \to 0$ 得到结论. $\square$

---

考虑函数 $f: A \to \mathbb{R}^m$，其中 $A \subset \mathbb{R}^n$，我们记 $f$ 的函数图像为

$$
\Gamma(f;A) := \{(x, f(x)) : x \in A\} \subset \mathbb{R}^n \times \mathbb{R}^m.
$$

我们通过 Fubini 定理验证过如果 $A$ 可测 ($\mathbb{R}^n$ 中的 Lebesgue 可测集)，$f$ 是可测函数，那么 $\Gamma(f;A)$ 是 $\mathbb{R}^{n+m}$ 中的零测集（特别的是可测集）。关于它的 Hausdorff 测度，有如下结论。

**命题 4.10.** 假设 $f: A \subset \mathbb{R}^n \to \mathbb{R}^m$ 是 $A$ 上的函数。

(1) 如果 $\mathcal{H}^n(A) > 0$ (若 $A$ 可测，即 Lebesgue 测度为正)，则 $\dim_H(\Gamma(f;A)) \ge n$.

(2) 如果 $\mathcal{H}^n(A) > 0$ 且 $f$ 是 Lipschitz 函数，则 $\dim_H(\Gamma(f;A)) = n$.

**证明：** 考虑 $\mathbb{R}^n \times \mathbb{R}^m$ 到 $\mathbb{R}^n$ 的标准投影映射 $P$，知 $P\Gamma(f;A) = A$. 故 (1) 中的结论是推论 4.8 中第二个命题的直接推论。

在 $f$ 是 Lipschitz 映射的假设下，我们来证明 $\dim_H\Gamma(f,A) = n$. 为此，由于 $\mathbb{R}^n = \bigcup_{k=1}^\infty Q_k$，$Q_k = [-k,k]^n$，由下面一个练习，我们只需证明 $\Gamma(f, A \cap Q_k)$ 的 Hausdorff 维数为 $n$ 即可，只考虑 $k=1$（由证明可见对所有 $k$ 成立）。

对每个正整数 $N$，我们将 $Q_1$ 分成 $(2N)^n$ 个边长是 $1/N$ 的正方体。标记它们为 $C_j$, $j=1,\dots,(2N)^n$. 对 $\ell=1,\dots,m$，记

$$
a_j^\ell = \inf_{x \in A \cap C_j} f^\ell(x), \quad b_j^\ell = \sup_{x \in A \cap C_j} f^\ell(x).
$$

不难验证 $\{\tilde{C}_j\}$，其中 $\tilde{C}_j = A_j \times [a_j^1, b_j^1] \times \cdots \times [a_j^m, b_j^m]$, $A_j = A \cap Q_1$，覆盖了 $\Gamma(f, A \cap Q_1)$. 注意到

$$
0 \le b_j^\ell - a_j^\ell \le [f^\ell]_{\text{Lip}} \text{diam}(A_j) = \frac{\sqrt{n} [f^\ell]_{\text{Lip}}}{N}, \quad \forall j,\ell.
$$

由此可知 $\text{diam } \tilde{C}_j \le c N^{-1}$，其中 $c$ 仅与维数 $n$ 和 $f$ 的 Lipschitz 常数有关。由此得到，

$$
\mathcal{H}^n_{cN^{-1}}(\Gamma(f, A \cap Q_1)) \le (2N)^n \alpha(n) (c N^{-1}/2)^n =: c_n.
$$

上式右端不依赖 $N$，令 $N \to \infty$ 得到 $\mathcal{H}^n(\Gamma(f, A \cap Q_1)) \le c_n < \infty$，从而 $\dim_H(\Gamma(f, A \cap Q_1)) \le n$. 结合 (1) 得到 $\dim_H(\Gamma(f, A \cap Q_1)) = n$. 不难看出以上论证对所有 $A \cap Q_k$ 成立，从而 $\dim_H(\Gamma(f, A)) = n$. $\square$

---

**练习 4.4.** 假设 $\{A_m\}$ 是度量空间 $X$ 上的一列集合，令 $A = \bigcup_m A_m$. 记 $p_m = \dim_H A_m$，则 $\dim_H A = \sup\{p_m\}$.

**证明：** 记 $p = \sup\{p_m\}$. 如果 $p = \infty$，则对任意的 $N \in \mathbb{N}^*$，存在 $p_m > N$. 这意味着 $\mathcal{H}^N(A_m) = \infty$ (对某 $s \in (N,p_m)$ 必有 $\mathcal{H}^s(A_m)$ 大于零). 从而 $\mathcal{H}^N(A) \ge \mathcal{H}^N(A_m) = \infty > 0$，从而 $\dim_H(A) \ge N$.

因此假设 $p < \infty$ 从而所有 $p_m \le p < \infty$. 同上我们知道 $\dim_H A \ge p_m$ 对所有 $m$ 成立从而 $\dim_H A \ge p$. 对所有的 $s > p$，有 $s > p_m$ 对所有 $m$ 成立，从而 $\mathcal{H}^s(A_m) = 0$. 从而 $\mathcal{H}^s(A) = 0$，故 $\dim_H(A) \le s$. 进而 $\dim_H(A) \le p$.
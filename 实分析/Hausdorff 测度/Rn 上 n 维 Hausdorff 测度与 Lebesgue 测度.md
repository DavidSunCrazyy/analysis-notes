### 4.2 $\mathbb{R}^n$ 上 $n$ 维 Hausdorff 测度与 Lebesgue 测度

我们证明一个重要而基本的定理: $\mathbb{R}^n$ 上的 $n$ 维 Hausdorff 测度 $\mathcal{H}^n$ 实际上就是 Lebesgue 测度!

**定理 4.4.** 在 $(\mathbb{R}^n, \mathscr{B})$ 上, $\mathcal{H}^n = m_n$, 其中 $m_n$ 是 Lebesgue 测度.

我们来证明这个重要的定理。主要用到如下几个重要事实:

1.  **Lebesgue 测度的一个唯一性刻画**: 如果 $\mu$ 是 $(\mathbb{R}^n, \mathscr{B})$ 上的一个 Radon 测度, 满足平移不变形 (即对任意的 $p \in \mathbb{R}^n$, $\mu(p+A) = \mu(A)$, $\forall A \in \mathscr{B}$), 并且存在 Borel 集 $B$ 使得 $0 < \mu(B) < \infty$, 则一定存在 $0 < c < \infty$ 使得 $\mu = c m_n$. (证明留作练习.)
2.  **Vitali 覆盖定理**: 如果 $E \subset \mathbb{R}^n$ 是一个 Lebesgue 外测度有限的集合, i.e., $0 < m_n^*(E) < \infty$, $\mathscr{B}$ 是 $E$ 的一个 Vitali 覆盖, 则存在 $\mathscr{B}$ 中的一列球 $\{B_j\}$ 使得 $m_n^*(E \setminus \cup_{j=1}^\infty B_j) = 0$. (见讲义第 13 讲, 定理 2.26 及其证明.)
3.  **等直径不等式**: 对于任意的 $E \in \mathscr{B}(\mathbb{R}^n)$, 假设 $\text{diam} E \in (0, \infty)$, 有 $m_n(E) \le \alpha(n)(\frac{\text{diam} E}{2})^n$.

**定理 4.4 的证明.** 首先, 我们在前面已经证明了 $\mathcal{H}^n$ 是 $\mathbb{R}^n$ 上的 $\sigma$-有限的 Borel 测度, 是平移不变的, 并且 $0 < \mathcal{H}^n([-1,1]^n) < \infty$. 我们再来验证 $\mathcal{H}^n$ 是 $\mathbb{R}^n$ 上的 Radon 测度. 首先根据伸缩性质, $\mathcal{H}^n([-L,L]^n)$ 总是有限的, 而一个紧集总包含在这样的正方体中因此其 $\mathcal{H}^n$-测度也有限. 注意到 $\mathbb{R}^n$(配上标准拓扑) 满足任何所有开集都是 $\sigma$-紧的, 因此使用命题 3.37 得到 $\mathcal{H}^n$ 在 $\mathbb{R}^n$ 上是 Radon 测度! 因此, 存在常数 $0 < c < \infty$ 使得 $\mathcal{H}^n = c m_n$ 在 $\mathscr{B}$ 上成立 (实际上作为外测度成立). 我们来证明 $c = 1$. 以下简记 $m_n$ 为 $m$.

**先证明对任意的 Borel 集 $E$, $m(E) \le \mathcal{H}^n(E)$ (这说明 $c \ge 1$).** 不妨设 $\mathcal{H}^n(E) < \infty$. 固定 $\delta > 0$, 任取 $E$ 的满足直径限制的可数覆盖 $\{C_j\}_{j=1}^\infty$, 不妨假设 $C_j$ 为闭集 (因为对其中非空集 $C_j$, 有 $\text{diam} C_j = \text{diam} \overline{C}_j \le \delta$). 对其中非空的 $C_j$, 是闭集从而 Lebesgue 可测, 应用等直径不等式得到
$$
m(C_j) \le \alpha(n)\left(\frac{\text{diam} C_j}{2}\right)^n.
$$
因此我们得到
$$
m(E) \le \sum_{j=1}^\infty m(C_j) \mathbf{1}_{C_j \ne \varnothing} \le \sum_{j=1}^\infty \alpha(n)\left(\frac{\text{diam} C_j}{2}\right)^n \mathbf{1}_{C_j \ne \varnothing}.
$$
在上式中对覆盖 $\{C_j\}$ 取极小值得到 $m(E) \le \mathcal{H}_\delta^n(E)$, 令 $\delta \to 0$ 即可. (实际上我们只需对一个固定的 $E$ 验证, 例如取 $E$ 为单位球.)

**再证明 $c \le 1$.** 为此只需对取定的开集 $U_0$ 证明 $\mathcal{H}^n(U_0) \le m(U_0)$ 即可. 为此, 考虑 $U_0$ 的 Vitali 覆盖 $\mathscr{B}_0 = \{B(x,r) : x \in U_0, r \le \frac{1}{2}, B(x,r) \subset U_0\}$(很容易验证这确实是一个 Vitali 覆盖). 利用 Vitali 覆盖定理, 我们可以找到 $\mathscr{B}_0$ 中的一列两两不交的球 $\{B_j^{(0)}\}_{j=1}^\infty \subset \mathscr{B}_0$ 使得 $m(U_0 \setminus \cup_j B_j^{(0)}) = 0$. 记这列球的并为 $U_1$. 则 $U_1 \subset U_0$, $m(U_1) = m(U_0)$, 并且
$$
\mathcal{H}_{1/2}^n(U_1) \le \sum_{j=1}^\infty \alpha(n) \left(\frac{\text{diam} B_j^{(0)}}{2}\right)^n = \sum_{j=1}^\infty m(B_j^{(0)}) = m(U_1) = m(U_0).
$$
这里第二个等号是可数可加性.

对 $U_1$ 做同样的事情, 取它的 Vitali 覆盖 $\mathscr{B}_1 = \{B(x,r) : x \in U_1, r \le \frac{1}{4}, B(x,r) \subset U_1\}$, 如法炮制后可以取开集 $U_2 \subset U_1$, 使得
$$
\mathcal{H}_{1/4}^n(U_2) \le m(U_2) = m(U_0).
$$
递归可得开集列 $\{U_k\}_{k=1}^\infty$, 满足
$$
U_{k+1} \subset U_k \subset U_0, \quad m(U_k) = m(U_0), \quad \mathcal{H}_{1/2^k}^n(U_k) \le m(U_0).
$$
令 $V = \cap_{k=1}^\infty U_k$, 则 $V \in \mathscr{B}$, $V \subset U_0$ 且 $m(V) = m(U_0)$. 根据外测度 $\mathcal{H}_\delta^n$ 的单调性, 有
$$
\mathcal{H}_{1/2^k}^n(V) \le \mathcal{H}_{1/2^k}^n(U_k) \le m(U_0), \quad \forall k.
$$
在上式中令 $k \to \infty$ 得到 $\mathcal{H}^n(V) \le m(U_0)$. 注意到 $m(U_0 \setminus V) = 0$, 从而由 $\mathcal{H}^n = c m$ 得到 $\mathcal{H}^n(U_0 \setminus V) = 0$. 故
$$
\mathcal{H}^n(U_0) = \mathcal{H}^n(V) + \mathcal{H}^n(U_0 \setminus V) = \mathcal{H}^n(V) \le m(U_0).
$$
证明完毕! $\square$

**n.b.** 后面我们还会看到, $\mathbb{R}^n$ 中 $\mathcal{H}^n$ 限制在 $k$ 维微分子流形 $M \subset \mathbb{R}^n$ 上正是 $M$ 上的子流形测度. 另外, 对 $s < n$, 我们看到 $\mathcal{H}^s$ 在任何非空开集 $G \subset \mathbb{R}^n$ 上都不是 $\sigma$-有限的, 当然也不是 Radon 测度 (因为这些开集都是 $\sigma$-紧的, 它不可能在所有紧集上都有限).

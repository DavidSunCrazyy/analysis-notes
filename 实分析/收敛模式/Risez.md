定理 1.57 (Riesz). 考虑 $(X, \mathscr{F})$ 一列可测函数 $\{f_n\} \subset \mathcal{L}^0(X)$。若 $f_n$ 依测度收敛到 $f \in \mathcal{L}^0(X)$，则存在子列 $\{f_{n_k}\}_{k \in \mathbb{N}^*}$，使得 $f_{n_k}$ 在 $k \to \infty$ 时近一致收敛到 $f$；特别的，此子列几乎处处收敛到 $f$。（最后一句话是因为近一致收敛推出几乎处处收敛。）

**证明**: 对每个 $k \in \mathbb{N}^*$，令集合 $E_{n,k} := \{|f_n - f| > 1/k\}$。根据 $f_n$ 依测度收敛到 $f$ 知，存在 $N_k$ 使得对所有的 $n \geq N_k$，$\mu(E_{n,k}) < 2^{-k}$。总可以使 $N_k$ 随 $k$ 严格单调递增，从而获得函数子列 $\{f_{N_k}\}$。我们来验证 $f_{N_k}$ 在 $k \to \infty$ 时近一致收敛至 $f$。为此，任取 $\varepsilon > 0$，取 $K \in \mathbb{N}^*$ 使得 $\sum_{k=K}^{\infty} 2^{-k} < \varepsilon$。

考虑集合 $E = \bigcup_{k=K}^{\infty} E_{N_k,k}$，则有 $\mu(E) \leq \sum_{k=K}^{\infty} \mu(E_{N_k,k}) < \varepsilon$。对所有的 $x \notin E$，$x \notin E_{N_k,k}$ 对所有 $k \geq K$ 成立。因此

$$
\sup_{x \in X \setminus E} |f_{N_k}(x) - f(x)| \leq \frac{1}{k}, \quad \forall k \geq K.
$$

进而

$$
\lim_{k \to \infty} \sup_{x \in X \setminus E} |f_{N_k}(x) - f(x)| = 0.
$$

也就是 $f_{N_k} \xrightarrow{\text{a.u.}} f$。命题得证。
$\square$


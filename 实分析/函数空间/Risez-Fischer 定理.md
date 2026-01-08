### $L^1$ 的完备性

$(L^1(X),\Vert\cdot\Vert_{L^1})$ 是 Banach 空间。换句话说，它是完备的。也即是：若$\{f_n\}_{n\in \mathbb{N}}\subset L^1(X)$ 是 Cauchy 列，则$f\in L^1$ 使得 $f_n\xrightarrow{L^1} f$.

推论：若$f_n\xrightarrow{L^1} f$，则存在子列 $\{f_{n_k}\}$ 使得 $f_{n_k}\rightarrow f$ 几乎处处成立

**n.b.** 定理的核心是对 $\mathcal{L}^1(X)$（这里是逐点定义的函数，不是函数的等价类）来叙述其 $L^1$ 收敛的极限的。考虑代表元和它们所在的函数等价类，定理说的也就是 Cauchy 列 $\{f_n\}$ 有极限 $[f]$。

我们需要证明的是：如果 $\{f_n\}_{n \in \mathbb{N}} \subset \mathcal{L}^1(X)$，满足：$\forall \varepsilon > 0$，存在 $M \in \mathbb{N}$，使得 $n, m \ge M$ 推出

$$
\|f_n - f_m\|_{L^1} < \varepsilon,
$$

那么存在 $f \in \mathcal{L}(X)$，使得 $f_n \xrightarrow{L^1} f$。

**证明：** （证明的难点（在证明距离空间完备性时都如此）在于找到 $f$。前面的例子告诉我们，不能期待 $f_n$ 有个逐点收敛的极限，也就是说逐点极限 $\lim f_n$ 一般是不存在的。）

第一步，找到一个快速收敛的子列。注意，这里指 $L^1$ 收敛。为此，利用 Cauchy 准则，对每个 $j \in \mathbb{N}^*$，存在 $n_j \in \mathbb{N}^*$ 使得

$$
\|f_n - f_m\|_{L^1} < 2^{-j}, \qquad \forall n, m \ge n_j.
$$

总可以假设 $n_j < n_{j+1}, \forall j \in \mathbb{N}^*$。

第二步，通过望远镜级数给出一个候选函数，是上面子列的 $L^1$ 极限。考察函数列 $\{f_{n_j}\}_{j \in \mathbb{N}^*}$

$$
f(x) = f_{n_1}(x) + \sum_{k=1}^\infty (f_{n_{k+1}} - f_{n_k})(x),
$$
$$
g(x) = |f_{n_1}(x)| + \sum_{k=1}^\infty |f_{n_{k+1}}(x) - f_{n_k}(x)|.
$$

注意，我们暂时不知道 $f(x)$ 是良好定义的，但 $g(x)$ 总是（取值可能是 $\infty$）。实际上，

$$
g(x) = \lim_{N \to \infty} g_N(x), \qquad g_N(x) := |f_{n_1}(x)| + \sum_{k=1}^N |f_{n_{k+1}}(x) - f_{n_k}(x)|
$$

由级数形式的 MCT 得到 $g \in \mathcal{L}_+(X; \overline{\mathbb{R}})$ 并且

$$
\int g = \|f_{n_1}\|_{L^1} + \sum_{k=1}^\infty \|f_{n_{k+1}} - f_{n_k}\|_{L^1} < \infty.
$$

这说明 $g \in \mathcal{L}^1$ 从而 $|g(x)| < \infty$, $\mu$-a.e. 在 $\{g < \infty\}$ 上，由“级数绝对收敛推出收敛”，知 $f(x)$ 有限<sup>19</sup>，从而我们几乎处处地定义了一个 $f$，从而存在它的版本仍记为 $f$，满足 $f \in \mathcal{L}^1(X; \mathbb{R})$。

注意到望远镜级数的部分和序列恰为 $\{f_{n_k}\}$，

$$
f_{n_1} + \sum_{\ell=1}^k (f_{n_{\ell+1}} - f_{n_\ell}) = f_{n_k},
$$

从而得到，$k \to \infty$ 时，

$$
f_{n_k} \to f, \mu\text{-a.e.}.
$$

另一方面 $|f_{n_k}| \le g(x)$, $\mu$-a.e., 对所有的 $k \in \mathbb{N}^*$ 成立。根据 DCT，得到 $f_{n_k} \to \mathcal{L}^1$ 并且 $f_{n_k} \xrightarrow{L^1} f$（这是 DCT 的结论！）。

第三步，利用一般 Cauchy 列的一个性质：如果 Cauchy 列存在收敛子列，则这个 Cauchy 列本身收敛。确实，如果 $d(f_{n_k}, f) \to 0$，则对任意的 $m \in \mathbb{N}$，有

$$
d(f_m, f) \le d(f_m, f_{n_m}) + d(f_{n_m}, f).
$$

注意到 $\{n_k\}$ 是子列从而 $m \le n_m$。根据 Cauchy 列的定义，任意的 $\varepsilon > 0$，存在 $N_1 \in \mathbb{N}^*$ 使得 $\ell, k \ge N_1$ 推出 $d(f_\ell, f_k) < \varepsilon/2$。根据子列 $\{f_{n_k}\}$ 收敛到 $f$ 知存在 $N_2 \in \mathbb{N}^*$ 使得 $k \ge N_2$ 推出 $d(f_{n_k}, f) < \varepsilon/2$。令 $N = \max\{N_1, N_2\}$，则 $m \ge N$ 推出 $m, n_m \ge N_1$ 以及 $m \ge N_2$，从而上式右端两项均小于 $\varepsilon/2$。从而 $d(f_m, f) < \varepsilon$。

综上，我们得到 $f_n \xrightarrow{L^1} f$。
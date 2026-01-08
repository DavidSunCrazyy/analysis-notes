### 3.1 $L^p$ 空间

在测度空间 $(X, \mathscr{F}, \mu)$ 上，我们已经引入过 $\mathcal{L}^1$ 和 $\mathcal{L}^\infty$ 空间（见第九次课）。更一般的，我们引入 $\mathcal{L}^p$，另外我们可以考虑取**复数值**函数。

首先，对 $X$ 上的复值可测函数 $f$，对 $0 < p < \infty$ 我们定义

$$
\|f\|_p = \|f\|_{L^p(X)} := \left( \int_X |f(x)|^p \, d\mu \right)^{\frac{1}{p}}.
$$

对 $p = \infty$，我们仍然定义 (注意 $\inf \varnothing = \infty$)

$$
\|f\|_\infty = \|f\|_{L^\infty(X)} := \inf\{ M \in [0, \infty) : \mu(\{|f| \ge M\}) = 0 \}.
$$

我们定义，对 $0 < p \le \infty$，

$$
\mathcal{L}^p = \{ f \in \mathcal{L}(X, \mu; \mathbb{C}) : \|f\|_p < \infty \}.
$$

也就是说，$\mathcal{L}^p(X, \mu; \mathbb{C})$ 是 $\|f\|_p$ 有限的的复值可测函数。对 $p \in (0, \infty)$，这是 $|f|^p$ 可积的函数（$p$-次可积），对 $p = \infty$，这是本质（本性）有界函数。我们不难验证 $\mathcal{L}^p(\mu; \mathbb{C})$ 是 $\mathbb{C}$-线性空间（如果限制为 $\mathbb{R}$ 值函数，则为 $\mathbb{R}$-线性空间）。对 $p = \infty$，我们有

$$
|f(x) + g(x)| \le |f(x)| + |g(x)| \le \|f\|_\infty + \|g\|_\infty, \quad \forall \mu\text{-a.e. } x \in X.
$$

因此 $\|f + g\|_\infty \le \|f\|_\infty + \|g\|_\infty$.

对 $0 \le p < \infty$，我们验证

$$
|f(x) + g(x)|^p \le (|f(x)| + |g(x)|)^p \le 2^p(|f(x)|^p + |g(x)|^p).
$$

这里最后一个不等式是由于对所有的 $a, b \ge 0$，有

$$
a + b \le 2 \max\{a, b\}, \quad (\max\{a, b\})^p \le a^p + b^p.
$$

积分得到 $\|f + g\|_p \le 2(\|f\|_p^p + \|g\|_p^p)^{\frac{1}{p}} \le 2^{1+\frac{1}{p}}(\|f\|_p + \|g\|_p)$.

另外显然有 $\|kf\|_p = |k|\|f\|_p$, $\forall k \in \mathbb{C}$. 结合前面关于 $f + g \in \mathcal{L}^p$ 的验证，我们发现 $\mathcal{L}^p$, $p \in (0, \infty]$, 都是 $\mathbb{C}$-线性空间。

跟之前（第 9 次课）关于 $L^1$ 和 $L^\infty$ 的讨论类似，我们无法期待 $\|\cdot\|_p$ 作为 $\mathcal{L}^p$ 这个线性空间上的范数，因为无论是积分还是本性上界的定义都不被零测集影响。因此我们必须考虑等价类

$$
L^p(X, A, \mu) = \mathcal{L}^p(X, A, \mu)/\mathcal{N},
$$

其中

$$
\mathcal{N} = \{ f: X \to \mathbb{C} : f \text{ 是可测并且 } f = 0, \, \mu\text{-a.e.} \}
$$

是由几乎处处为零的可测函数组成的线性空间。和第九节的讨论类似，我们可以通过定义

$$
[f] + [g] := [f + g], \quad k[f] := k[f], \quad \|[f]\|_p = \|f\|_p,
$$

验证这些运算和数值不依赖于 $[f]$ 中代表元的选取，从而验证 $L^p$ 仍然是 $\mathbb{C}$-线性空间。

### 3.1.2 $L^p$ 空间的一些性质

我们已经看到，对 $p \in [1, \infty]$, $(L^p(\mu; \mathbb{C}), \|\cdot\|_p)$ 是赋范线性空间。实际上，它们还都是 Banach 空间。为此只需验证：

**定理 3.1 (Riesz-Fischer).** 对 $p \in [1, \infty]$, 如果 $\{f_n\}_{n=1}^\infty$ 是 $L^p(\mu; \mathbb{C})$ 中一列函数，且是度量 $d_{L^p}(f, g) := \|f - g\|_p$ 下的 Cauchy 列，则存在 $f \in L^p(\mu; \mathbb{C})$ 使得 $\|f_n - f\|_p \to 0$.

**证明:** 对 $p \in [1, \infty)$, 证明完全与 $p=1$ 时的证明类似（见讲义第 9 讲定理 2.1 的证明）。对 $p=\infty$, 根据假设，我们可以找到子列 $f_{n_k}$, $k=1, 2, \dots$, 满足

$$
\|f_{n_k} - f_{n_k+\ell}\|_\infty \le \frac{1}{2^k}, \quad \forall \ell \in \mathbb{N}.
$$

这意味着，存在一列零测集 $\{A_k\}$ 使得

$$
\sup_{x \in A_k^{\complement}} |f_{n_k}(x) - f_{n_k+\ell}(x)| \le \frac{1}{2^k}, \quad \forall \ell \in \mathbb{N}.
$$

令 $A = \cup_k A_k$, 则 $A$ 仍是零测集，而上式表明 $\{f_{n_k}\}$ 限制在 $A^{\complement}$ 上是关于一致收敛的 Cauchy 列，还注意到这是一列有界函数，从而利用 $(\mathbf{B}(X \setminus A), \|\cdot\|_{\sup})$ 的完备性（这是 $X \setminus A$ 上的有界复值函数空间，其中 $\|\cdot\|_{\sup}$ 是极大模范数），知道存在 $X \setminus A$ 上的复值函数 $f$ 有界，$\sup_{X \setminus A} |f_{n_k}(x) - f(x)| \to 0$. 对 $f$ 进行零延拓得到 $f \in \mathcal{L}^\infty(X)$, 且有

$$
\|f_{n_k} - f\|_{L^\infty(X)} \to 0.
$$

再利用 $\{f_n\}$ 整列是 $\mathcal{L}^\infty$ 中的 Cauchy 列，即得到欲证结论。
$\square$

直接推论是：

**定理 3.2.** 对 $p \in [1, \infty]$, $(L^p(\mu; \mathbb{C}), \|\cdot\|_p)$ 是 $\mathbb{C}$-Banach 空间。

**注记.** 当 $p \in (0, 1)$ 时，$L^p$ 是线性空间，$\|\cdot\|_p$ 满足：
- $\|f\|_p \ge 0$ 并且等号成立当且仅当 $f=0$ ($L^p$ 中零点是几乎处处为零函数形成的等价类);
- $\|kf\|_p = |k| \|f\|_p$, $\forall k \in \mathbb{C}$;
- $\|f + g\|_p^p \le \|f\|_p^p + \|g\|_p^p$.

注意，**第三条并不给出 $\|\cdot\|_p$ 满足三角不等式！** 事实上我们有反例，以及对取正值的 $f, g$ 总有关于 $\|\cdot\|_p$ 的反向三角不等式。然而以上第一条和第三条性质结合对称性又告诉我们

$$
\rho(f, g) = \|f - g\|_p^p = \int_X |f - g|^p \, d\mu
$$

定义了 $L^p$ 上的一个度量 ($p \in (0, 1)$)，使得 $(L^p, \rho)$ 是一个度量空间。不难重复 Riesz-Fisher 定理的证明验证这是一个完备的度量线性空间（从而也是拓扑线性空间），但是值得指出的是，$\rho$ 这个度量（拓扑）不是由任何范数诱导的。

当背景测度空间为 Lebesgue 空间 $(\mathbb{R}^d, \mathscr{M}, m)$ 时（或者限制在有限可测集 $E$ 上）时，我们对 $L^1$ 和 $L^\infty$ 还得到了许多重要性质，例如：对 $p=1$ 或者 $p=\infty$
- $\mathscr{S}\mathscr{P} \cap L^p$ 在 $L^p$ 中稠密。
- $\mathscr{S}\mathscr{T}$ (阶梯函数空间) 在 $L^1$ 中稠密，但在 $L^\infty$ 中则不然。
- $C_c(\mathbb{R}^n)$ (以及 $C_c^\infty$) 在 $L^1$ 中稠密，但在 $L^\infty$ 中则不然。
- 平移算子 $\tau_h: f(\cdot) \mapsto f(\cdot + h)$ 是 $L^1(\mathbb{R}^d)$ 上的等距线性同构，并且 $\tau_h f$ 在 $h \to 0$ 时依 $L^1$ 收敛至 $f$. 平移算子 $\tau_h$ 也是 $L^\infty(\mathbb{R}^d)$ 上的等距线性同构，但 $\tau_h f$ 在 $h \to 0$ **未必依 $L^\infty$ 收敛至 $f$**!

- 尺度算子 $S_\delta: f(\cdot) \mapsto f(\delta \cdot)$ 是 $L^1(\mathbb{R}^d)$ 上的线性同构，$\|S_\delta f\|_1 = \delta^{-d} \|f\|_1$，并且 $S_\delta f$ 在 $\delta \to 1$ 时依 $L^1$ 收敛至 $f$. $S_\delta$ 是 $L^\infty(\mathbb{R}^d)$ 上的等距线性同构，但 $S_\delta f$ 在 $\delta \to 1$ 时**未必依 $L^\infty$ 收敛至 $f$**!

对于 $p \in (1, \infty)$, 上面关于 $L^1$ 的结论对 $L^p$ 也都成立，只改动 $\|S_\delta f\|_p = \delta^{-d/p} \|f\|_p$. 请自行验证!
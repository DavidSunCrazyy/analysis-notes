**定理 3.21 (M.Riesz-Thorin 插值 (interpolation) 定理).**
假设 $(X, \mathscr{F}, \mu)$ 和 $(Y, \mathscr{M}, \nu)$ 是测度空间。$p_0, p_1, q_0, q_1 \in [1, \infty]$，对 $q_0 = q_1 = \infty$ 的情形我们还额外假设 $\mu$ 是半有限的测度。假设 $T$ 既是 $L^{p_0}(X, \mu) \to L^{q_0}(Y, \nu)$ 的有界线性算子，又是 $L^{p_1}(X, \mu) \to L^{q_1}(Y, \nu)$ 的有界线性算子，记

$$
M_0 = \|T\|_{L^{p_0} \to L^{q_0}}, \quad M_1 = \|T\|_{L^{p_1} \to L^{q_1}}.
$$

在这些假设下，对所有的 $0 \le t \le 1$，令

$$
\frac{1}{p_t} = \frac{1-t}{p_0} + \frac{t}{p_1}, \quad \frac{1}{q_t} = \frac{1-t}{q_0} + \frac{t}{q_1}.
$$

则有 $T$ 是 $L^{p_t} \to L^{q_t}$ 的线性算子，并且 $\|T\|_{L^{p_t} \to L^{q_t}} \le M_0^{1-t} M_1^t$.

**n.b.** 定理中条件还说明 $Tf$ 可对 $f \in L^{p_0} + L^{p_1}$ 定义，并且这样定义的 $T$ 还是从 $L^{p_0} + L^{p_1}$ 到 $L^{q_0} + L^{q+1}$ 的连续线性映射。确实，对 $f \in L^{p_0} + L^{p_1}$，它形如 $f = g + h$, $g \in L^{p_0}(\mu)$, $h \in L^{p_1}(\mu)$，从而自然地期待定义

$$
Tf = Tg + Th
$$

而 $Tg \in L^{q_0}$, $Th \in L^{q_1}$，从而 $Tf \in L^{q_0} + L^{q_1}$。这貌似自然，但实际上还需要说明 $Tf$ 的定义不依赖 $f$ 的分解的选取。如果 $f = g' + h'$ 是另一个分解，$g' \in L^{p_0}(\mu)$, $h' \in L^{p_1}(\mu)$。由于所有函数都是取复数值的，我们还有

$$
g - g' = h' - h
$$

从而两端都是 $L^{p_0} \cap L^{p_1}$ 中的元素。从而 $T(g - g') \in L^{q_0} \cap L^{q_1}(\nu)$, $T(h' - h) \in L^{q_0} \cap L^{q_1}(\nu)$，并且它们相等，即

$$
Tg - Tg' = Th' - Th, \quad \text{从而} \quad Tg + Th = Tg' + Th'.
$$

因此定理的条件确实可以保证 $T$ 实际上定义了 $L^{p_0} + L^{p_1}$ 到 $L^{q_0} + L^{q_1}$ 的映射；它当然是线性映射，并且有界，因为

$$
\|Tf\|_{L^{q_0} + L^{q_1}} \le \|Tg\|_{q_0} + \|Th\|_{q_1} \le M_0 \|g\|_{p_0} + M_1 \|h\|_{p_1} \le \max\{M_0, M_1\} \|f\|_{L^{p_0} + L^{p_1}}.
$$

由于 $L^{p_t}$ 连续嵌入 $L^{p_0} + L^{p_1}$，我们也知道 $Tf$ 对 $f \in L^{p_t}$ 也是良好定义，即将 $f$ 作为 $L^{p_0} + L^{p_1}$ 中元素作用 $Tf$。

我们证明 Riesz-Thorin 定理的方法是通过如下的三线引理。

---

**引理 3.22 (三线引理).**

考虑条形区域 $S = \{z \in \mathbb{C} : \operatorname{Re} z \in [0,1]\}$，假设 $\phi: S \to \mathbb{C}$ 是闭区域 $S \subset \mathbb{C}$ 上的连续有界函数，并且 $\phi$ 在 $S$ 的内部（即 $\{\operatorname{Re} z \in (0,1)\}$）上是全纯函数，并且

$$
|\phi(is)| \le M_0 < \infty, \quad |\phi(1 + is)| \le M_1 < \infty, \quad \forall s \in \mathbb{R}.
$$

则对所有的 $0 \le t \le 1$，有

$$
|\phi(t + is)| \le M_0^{1-t} M_1^t, \quad \forall s \in \mathbb{R}.
$$

引理的名字是形象的，对条形区域 $S$ 上满足条件的复变函数 $\phi$，我们通过 $\phi$ 在左边界这条线和右边界这条线上的界控制了区域内任意一条平行于虚轴的线上函数的模。另外，通过定理的证明看到，实际上我们可以将 $\phi$ 在 $S$ 上有界放弱为 $\max_{t \in [0,1]} |\phi(t + is)|$ 在 $|s| \to \infty$ 的增长弱于 $\exp(\varepsilon s^2)$，对所有 $\varepsilon > 0$ 成立。

**三线引理的证明.**

我们设 $M_0, M_1 > 0$。我们希望用全纯函数的极大模原理（如果 $D$ 是一个紧区域，$f \in C(D) \cap \mathcal{H}(\operatorname{int} D)$，即连续且在内部全纯的复变函数，则 $|f|$ 在 $D$ 上的最大值在 $\partial D$ 上取得（自行证明）。任取 $\varepsilon > 0$，我们注意到

$$
\exp(\varepsilon z(z - 1)) = e^{\varepsilon(t^2 - s^2 - t)} e^{\mathrm{i}\varepsilon(2ts - s)}, \quad z = t + is.
$$

令 $\phi_\varepsilon(z) = \phi(z) M_0^{z-1} M_1^{-z} \exp(\varepsilon z(z - 1))$。注意到 $M_0^{z-1} = \exp((z - 1) \log M_0)$ 是 $\mathbb{C}$ 上的全纯函数，$M_1^{-z}$ 也是，$\exp(\varepsilon z(z - 1))$ 也是，因此 $\phi_\varepsilon$ 仍然是 $S$ 上的全纯函数。并且

$$
|\phi_\varepsilon(z)| = |\phi(z)| M_0^{t-1} M_1^{-t} \exp(\varepsilon(t^2 - t - s^2)), \quad z = t + is \in S.
$$

容易验证 $|\phi_\varepsilon(z)|$ 在左边界 $\{t = 0\}$ 不大于 1，在右边界 $\{t = 1\}$ 不大于 1。另外由于 $|\phi(z)|$ 有界（只需次二阶指数增长）不难得到，记 $S_N = \{z = t + is : t \in [0,1], s \in [-N, N]\}$，则 $|\phi_\varepsilon(z)|$ 在 $S_N$ 的上下边界 $\{s = \pm N\}$ 处的值一致衰减到 0。因此

$$
\max_{z \in \partial S_N} |\phi_\varepsilon(z)| \le 1.
$$

根据极大模原理，$\max_{z \in S_N} |\phi_\varepsilon(z)| \le 1$。由于这个控制对所有 $N$ 足够大成立，得到 $|\phi_\varepsilon(z)| \le 1$，$\forall z \in S$。也就是

$$
|\phi(z)| \le \exp(\varepsilon(s^2 + t - t^2)) M_0^{1-t} M_1^t, \quad \forall z = t + is.
$$

对于每个 $z = t + is$，在上式中令 $\varepsilon \to 0$，得到欲证的不等式。

最后，对 $M_0$ 或 $M_1$ 是 0 的情形，只需给 $\phi$ 加上 $\varepsilon$ 再取一次极限。三线引理得证。 $\square$

**Riesz-Thorin 定理的证明.**

不妨设 $M_0, M_1 > 0$。我们先指出一些**平凡情形**: $t = 0$，或 $t = 1$，或 $p_0 = p_1$。前两种分别归于已知的对 $\|T\|_{L^{p_0} \to L^{q_0}}$ 和 $\|T\|_{L^{p_1} \to L^{q_1}}$ 的估计。而 $p_0 = p_1$ 时，对所有的 $t \in (0,1)$，$p_t = p_0$，对任意的 $f \in L^{p_t}$，若 $\|f\|_{p_t} = 1$，已知 $\|Tf\|_{q_0} \le M_0$ 且 $\|Tf\|_{q_1} \le M_1$，根据简单的插值公式 (3.9)，得到

$$
\|Tf\|_{q_t} \le \|Tf\|_{q_0}^{1-t} \|Tf\|_{q_1}^t \le M_0^{1-t} M_1^t.
$$

**一般情形:** 因此我们假设 $1 \le p_0 < p_1 \le \infty$，$t \in (0,1)$。此时 $1 < p_t < \infty$。记 $\mathscr{G}_X$ 是 $(X, \mathscr{F}, \mu)$ 上支集测度有限的简单函数的全体，类似的 $\mathscr{G}_Y$ 是 $(Y, \mathscr{M}, \nu)$ 上支集有限的简单函数的全体（注意我们本章讨论简单函数时都是取值在 $\mathbb{C}$ 中的简单函数；甚至不做特别说明是所有函数也都是在 $\mathbb{C}$ 中取值的。特别的，$\mathscr{G}_X \subset L^s(X, \mu; \mathbb{C})$ 对所有 $s \in [1, \infty]$ 成立）。我们先证明：

**断言:** 如果 $f \in \mathscr{G}_X$ 且 $\|f\|_{p_t} = 1$，则 $\|Tf\|_{q_t} \le M_0^{1-t} M_1^t$。

我们使用引理 3.19，证明断言中 $Tf \in L^{q_t}(\nu)$ 以及断言中的不等式，只需证明：

$$
\left| \int_Y (Tf)(y) h(y) \, d\nu(y) \right| \le M_0^{1-t} M_1^t, \quad \forall f \in \mathscr{G}_X, h \in \mathscr{G}_Y, \|f\|_{p_t} = 1, \|h\|_{q_t'} = 1, \tag{3.21}
$$

这里 $q_t'$ 是 $q_t$ 的共轭指标。

确实，$f \in \mathscr{G}_X$ 从而属于 $L^1 \cap L^\infty(\mu) \subset L^{p_0} \cap L^{p_1}$，特别的 $Tf \in L^{q_0} \cap L^{q_1}$，从而是可测函数。另外 $h \in \mathscr{G}_Y(\nu; \mathbb{C})$ 也在 $L^1 \cap L^\infty(\nu)$ 中，从而利用 Hölder 知 $(Tf)h$ 属于 $L^1(\mu)$ 也总成立。对 $q_t < \infty$，$\{|Tf| > 0\}$ 根据 Chebyshev 不等式是 $\sigma$-有限的，对 $q_t = \infty$（这当且仅当 $q_0 = q_1 = \infty$），我们有 $\nu$ 为半有限这个额外假设，因此我们在使用引理 3.19 时确实只需要验证 (3.21)。

为了验证 (3.21)，我们对给定的如上的 $f \in \mathscr{G}_X$, $h \in \mathscr{G}_Y$，我们设法构造合适的复变函数 $\phi$ 并利用三线引理来证明断言。假设

$$
f(x) = \sum_{j=1}^J a_j \mathbf{1}_{E_j}(x), \quad h(y) = \sum_{k=1}^K b_k \mathbf{1}_{F_k}(y),
$$

其中 $J,K$ 为正整数，$\{a_j\}_{j=1}^J, \{b_k\}_{k=1}^K$ 为非零复数，$\{E_j\}_{j=1}^J \subset \mathscr{F}$ 两两不交且 $\mu$-测度都有限，$\{F_k\}_{k=1}^K \subset \mathscr{M}$ 两两不交且 $\nu$-测度都有限。我们注意到，利用 $T$ 的线性，

$$
\int (Tf)h \, d\nu = \sum_{j=1}^J \sum_{k=1}^K a_j b_k A_{j,k}, \quad A_{j,k} := \int_Y [T(\mathbf{1}_{E_i})](y) \mathbf{1}_{F_k}(y) \, d\nu.
$$

对 $z \in S$（如三线引理中的带状区域），令

$$
\frac{1}{p(z)} = \frac{1-z}{p_0} + \frac{z}{p_1}, \quad \frac{1}{q(z)} = \frac{1-z}{q_0} + \frac{z}{q_1}.
$$

注意到 $p(t + 0\mathrm{i}) = p_t$, $q(t + 0\mathrm{i}) = q_t$。对于每个 $p(z)$，我们定义 $p'(z)$ 使之满足

$$
1 = \frac{1}{p(z)} + \frac{1}{p'(z)}, \quad \text{i.e.,} \quad p'(z) = \frac{p(z)}{p(z) - 1}.
$$

形式上这是 $p(z)$ 的 Hölder 共轭。这是良好定义的 ($p(z) \ne 1$)，因为

$$
\frac{1}{p(z)} = \left( \frac{1-r}{p_0} + \frac{r}{p_1} \right) + \mathrm{i} \left( \frac{-s}{p_0} + \frac{s}{p_1} \right) \ne 1, \quad \forall z = r + \mathrm{i}s \in S.
$$

对 $q(z)$，如果 $q_0$ 和 $q_1$ 不相同，则同上根据定义验证 $q(z) \ne 1$，可定义 $q'(z)$ 是形式上的 Hölder 共轭指标。也就是

$$
\frac{1}{q'(z)} = \frac{1-z}{q_0'} + \frac{z}{q_1'} = \frac{1}{q_0'} + z \left( \frac{1}{q_0} - \frac{1}{q_1} \right)
$$

特别的，$q_t'$ 是 $q_t$ 的共轭指标。（注意：对 $q_0 = q_1$, $q_t = q_0$，我们留到后面处理。）

对每个 $z \in S$，令

$$
f_z(x) = \sum_{j=1}^J |a_j|^{\frac{p_t}{p(z)}} \operatorname{sgn}(a_j) \mathbf{1}_{E_i}(x), \quad h_z(y) = \sum_{k=1}^K |b_k|^{\frac{q_t'}{q'(z)}} \operatorname{sgn}(b_k) \mathbf{1}_{F_k}(y).
$$

注意到：
- 对 $z = t = t + 0\mathrm{i}$，则 $f_t = f$, $h_t = h$。

定义复变函数

$$
\phi(z) = \int_Y (Tf_z) h_z \, d\mu = \sum_{j=1}^J \sum_{k=1}^K |a_j|^{\frac{p_t}{p(z)}} |b_k|^{\frac{q_t'}{q'(z)}} \operatorname{sgn}(a_j) \operatorname{sgn}(b_k) A_{j,k}.
$$

显然，$\phi$ 关于 $z$ 是全纯函数。并且 $z = t$ 时，$\phi(t) = \int_Y (Tf)h \, d\nu$。又由于 $J,K$ 是正整数，而且在 $z \in S$ 上，$1/p(z)$ 的实部有界，$1/q'(z)$ 的实部有界，$|\phi(z)|$ 有界。

在 $S$ 的左边界上，$z = \mathrm{i}s$，我们验证

$$
|f_{\mathrm{i}s}(x)| = \sum_{j=1}^J (|a_j|^{p_t})^{\frac{1}{p_0}} \mathbf{1}_{E_j}(x), \quad \text{进而，} \quad \|f_{\mathrm{i}s}\|_{p_0}^{p_0} = \sum_{j=1}^J |a_j|^{p_t} \mu(E_j) = \|f\|_{p_t}^{p_t} = 1.
$$

（化简用到对所有 $a > 0, b \in \mathbb{R}$, $a^{\mathrm{i}b}$ 模为 1）。类似的，

$$
|h_{\mathrm{i}s}(y)| = \sum_{k=1}^K (|b_k|^{q_t'})^{\frac{1}{q_0'}} \mathbf{1}_{F_k}(y), \quad \text{进而，} \quad \|h_{\mathrm{i}s}\|_{q_0'}^{q_0'} = \sum_{k=1}^K |b_k|^{q_t'} \nu(F_k) = \|h\|_{q_t'}^{q_t'} = 1.
$$

进一步的，

$$
|\phi(\mathrm{i}s)| = \left| \int_Y (Tf_{\mathrm{i}s}) h_{\mathrm{i}s} \, d\nu \right| \le \|Tf_{\mathrm{i}s}\|_{q_0} \|h_{\mathrm{i}s}\|_{q_0'} \le M_0 \|f_{\mathrm{i}s}\|_{p_0} \|h_{\mathrm{i}s}\|_{q_0'} = M_0.
$$

这就得到 $|\phi(z)|$ 在 $S$ 的左边界不大于 $M_0$。

同理，在 $S$ 的右边界上，$z = 1 + \mathrm{i}s$，我们可以验证（自行计算验证）$|\phi(z)| \le M_1$。利用三线引理，我们得到对所有 $0 < r < 1$，$|\phi(r + \mathrm{i}s)| \le M_0^{1-r} M_1^r$。特别的，取 $r = t$, $s = 0$，得到断言。（对 $q_0 = q_1$ 的情形，我们只需稍作修改。我们无需对 $h$ 进行改造，令 $h_z = h$。固定 $f,h$ 如断言后，仅如前构造 $f_z$，令

$$
\phi(z) = \int_Y Tf_z h \, d\mu = \sum_{j=1}^J |a_j|^{\frac{p_t}{p(z)}} \operatorname{sgn}(a_j) A_j, \quad A_j = \int_Y T(\mathbf{1}_{E_j}) h \, d\nu.
$$

自行验证前面的论证仍然可行，得到相应断言的结论。）

我们将断言中的结论推广到 $f \in L^{p_t}(\mu), \|f\|_{p_t} = 1$。注意到 $p_t \in (1, \infty)$, $\mathscr{G}_X \subset L^{p_t}(\mu)$ 且是稠密子空间，因此取 $f_n \in \mathscr{G}_X$ 使得 $\|f_n - f\|_{p_t} \to 0$。

我们回忆，$L^{p_t} \subset L^{p_0} + L^{p_1}$, $L^{q_t} \subset L^{q_0} + L^{q_1}$。另外我们还在之前说明了在定理的条件下有 $T: (L^{p_0} + L^{p_1})(\mu) \to (L^{q_0} + L^{q_1})(\nu)$ 且是有界线性算子。

一方面，由于 $L^{p_t}$ 连续嵌入 $L^{p_0} + L^{p_1}$，从而 $f_n$ 在 $L^{p_0} + L^{p_1}$ 中收敛到 $f$。从而，当 $n \to \infty$ 时，

$$
Tf_n \xrightarrow{L^{q_0} + L^{q_1}} Tf.
$$

另一方面，断言也意味着如果 $f_n \in \mathscr{G}_X$，则 $\|Tf_n\|_{L^{q_t}} \le M_0^{1-t} M_1^t \|f_n\|_{L^{p_t}}$。确实，如果 $f_n = 0$ 这自然成立；如果 $\|f_n\|_{p_t} > 0$，根据线性对 $\tilde{f}_n = f_n / \|f_n\|_{p_t}$ 使用断言即可。因此，由于 $\{f_n\}$ 是 $\mathscr{G}_X$ 中在 $\|\cdot\|_{p_t}$ 范数下的 Cauchy 列，利用断言得到

$$
\|Tf_n - Tf_m\|_{q_t} \le M_0^{1-t} M_1^t \|f_n - f_m\|_{p_t},
$$

也就是说 $\{Tf_n\}$ 在 $L^{q_t}$ 中为 Cauchy 列。而 $L^{q_t}$ 完备，因此存在 $g \in L^{q_t}$ 使得 $Tf_n \xrightarrow{L^{q_t}} g$。再次利用 $L^{q_t}$ 连续嵌入 $L^{q_0} + L^{q_1}$，我们知 $g$ 也是 $Tf_n$ 在 $L^{q_0} + L^{q_1}$ 中的极限，从而必有 $g = Tf_n$。从而 $Tf_n$ 在 $L^{q_t}$ 中收敛到 $Tf$。特别的，

$$
\|Tf\|_{q_t} = \|g\|_{q_t} = \lim_{n \to \infty} \|Tf_n\|_{q_t} \le \lim_{n \to \infty} M_0^{1-t} M_1^t \|f_n\|_{p_t} = M_0^{1-t} M_1^t.
$$

这就完成了 Riesz-Thorin 插值定理的证明。 $\square$

**练习 3.10.** 我们利用 Riesz-Thorin 插值定理再来证明关于卷积的 Young 不等式：

$$
\|f * g\|_r \le \|f\|_p \|g\|_r, \quad \frac{1}{p} + \frac{1}{q} = 1 + \frac{1}{r}, \quad p, q, r \in [1, \infty].
$$

**证明:**

首先考虑 $p = 1$ 的情形：此时固定 $f$，考虑线性算子 $T = T_f$，定义是 $Tg = f * g$。直接利用卷积的定义和基本的不等式有 $T: L^1 \to L^1$，并且 $\|T\|_{L^1 \to L^1} \le \|f\|_1$。仍是基本的不等式给出 $T: L^\infty \to L^\infty$，并且 $\|T\|_{L^\infty \to L^\infty} \le \|f\|_1$。利用 Riesz-Thorin 插值定理得到：

$$
\|f * g\|_q \le \|f\|_1 \|g\|_q, \quad \forall q \in [1, \infty].
$$

这证明了 Young 不等式中 $p = 1$（此时 $q = r$）的情形，当然 $q = 1$（此时 $p = r$）的情形也成立。如果 $p = \infty$，则必有 $q = 1$ 而 $r = \infty$，这仍是刚才的情形。

因此剩余情形只有 $p, q \in (1, \infty)$，$1/p + 1/q = 1 + 1/r$。不妨固定 $f \in L^P$，仍考虑算子 $T = T_f$, $Tg = f * g$。注意到 $q$ 的范围是 $[1, p']$。注意到，$q = 1$ 时 $r = p$, $q = p'$ 时 $r = \infty$，并且

$$
\|f * g\|_p \le \|f\|_p \|g\|_1, \quad \forall g \in L^1,
$$

以及

$$
\|f * g\|_\infty \le \|f\|_p \|g\|_{p'}, \quad \forall g \in L^1,
$$

因此，根据 Riesz-Thorin 插值定理，对所有的 $q \in [1, p']$，都有 $T: L^q \to L^r$ 是有界的且算子范数不超过 $\|f\|_p$。这里

$$
\frac{1}{r} = \frac{1 - \lambda}{p} + \frac{\lambda}{\infty}, \quad \frac{1}{q} = \frac{1 - \lambda}{1} + \frac{\lambda}{p'},
$$

也就是 $1/p + 1/q = 1 + 1/r$。证明结束。 $\square$

---

我们再利用 Riesz-Thorin 插值证明如下的 Young 不等式。

**定理 3.10 (Young 不等式).**

假设 $(X, \mathscr{F}, \mu)$ 和 $(Y, \mathscr{M}, \nu)$ 是 $\sigma$-有限的测度空间。$K(x, y)$ 是 $X \times Y$ 上的可测函数，满足：存在 $M < \infty$ 使得

$$
\int_X |K(x, y)| \, d\mu(x) \le M, \quad \int_Y |K(x, y)| \, d\nu(y) \le M
$$

分别对 $\nu$-a.e. 的 $y$ 和 $\mu$-a.e. 的 $x$ 成立。则：对所有 $p \in [1, \infty]$

$$
Tf(x) := \int_Y K(x, y) f(y) \, d\nu(y) \tag{3.22}
$$

对 $f \in L^p$ 良定义，并且 $Tf \in L^p$，且 $\|Tf\|_p \le C \|f\|_p$.

**证明:**

对 $p = 1$，根据 Tonelli 定理，

$$
\int_{X \times Y} |K(x, y)| |f(y)| \, d\mu \otimes \nu = \int_Y |f(y)| \left( \int_X |K(x, y)| \, d\mu(x) \right) d\nu(y) \le M \|f\|_1.
$$

这说明 $Tf(x)$ 几乎处处有定义（其定义中的被积函数对几乎处处的 $x$ 都是 $L^1(\nu)$ 的），并且 $\|Tf\|_p$ 由上式控制。（注意得到这些结论只用关于 $K$ 的第一个条件。）

对 $p = \infty$，由 $\|f\|_\infty < \infty$，并结合 $K$ 满足的第二个条件即得到

$$
|Tf(x)| \le \|f\|_\infty \int_Y |K(x, y)| \, d\nu(y) \le M \|f\|_\infty,
$$

对几乎处处的 $x$ 右端积分有限。上式也给出 $\|Tf\|_\infty \le M \|f\|_\infty$。

对 $p \in (1, \infty)$，首先 $L^p \subset L^1 + L^\infty$，从而 $Tf$ 对 $L^p$ 可以定义，且是线性映射。根据 Riesz-Thorin 定理，还是 $L^p \to L^p$ 连续的。由于此时 $M_0 = M_1 = M$，得到 $\|Tf\|_p \le M \|f\|_p$. $\square$
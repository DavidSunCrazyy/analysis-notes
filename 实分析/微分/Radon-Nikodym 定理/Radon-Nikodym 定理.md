给定一个测度空间 $(X, \mathscr{F}, \mu)$ 和其中可测空间上的一个符号测度，我们来研究 $\nu$ 关于 $\mu$ 的 [[Radon-Nikodym 导数]]（存在性和唯一性等）。

**定理 2.37 (Radon-Nikodym 定理).** 假设 $(X, \mathscr{F}, \mu)$ 是一个 $\sigma$-有限的测度空间，$\nu$ 是其上的一个符号测度，并且 $\nu \ll \mu$，则存在在扩充意义下 $\mu$-可积的函数 $f$（意思是 $f$ 可测且关于 $\mu$ 的积分存在）使得

$$
\nu(E) = \int_E f \, d\mu, \quad \forall E \in \mathscr{F}.
$$

换句话说，存在 $f = \frac{d\nu}{d\mu}$（即，$\nu$ 关于 $\mu$ 的 Radon-Nikodym 导数存在）。并且，这样的 $f$ 在几乎处处相等的意义下是唯一的。如果 $\nu$ 还是 $\sigma$-有限的，则 $|f|$ 几乎处处有限。

下面的例子说明，$\mu$ 的 $\sigma$-有限性是必要的。

**例子.** 考虑 $\mathbb{R}$ 配上可数余可数（可数理解为至多可数）$\sigma$-代数 $\mathscr{F}$，以及计数测度 $\mu = \#$。这里 $E \in \mathscr{F}$ 当且仅当 $|E| \le |\mathbb{N}|$ 或者 $|\mathbb{R} \setminus E| \le |\mathbb{N}|$。再考虑测度 $\nu: \mathscr{F} \to \{0,1\}$，$\nu(A) = 1$ 当且仅当 $A \in \mathscr{F}$ 且不可数。则 $\nu \ll \mu$，因为只有空集是 $\mu$-零测集。另一方面，$d\nu/d\#$ 不存在：由于单点集属于 $\mathscr{F}$ 且是 $\nu$-零测集，因此对所有的 $x \in \mathbb{R}$，

$$
\nu(\{x\}) = 0 = \int_{\{x\}} f \, d\# = \int_{\mathbb{R}} f(x)\mathbf{1}_{\{x\}}(y) \, d\# = f(x).
$$

但这显然与 $\nu(A) = 1$ 矛盾，如果取 $A$ 余可数。

---

关于 Radon-Nikodym 定理的证明，总假设 $\nu \ll \mu$，分如下情形依次证明：

(1) $\mu, \nu$ 均为有限测度时，$\frac{d\nu}{d\mu}$ 非负 $\mu$-可积可积；

(2) $\mu$ 为有限测度而 $\nu$ 为有限符号测度时，$\frac{d\nu}{d\mu}$ 是 $\mu$-可积的；

(3) $\mu$ 为 $\sigma$-有限测度而 $\nu$ 为 $\sigma$-有限符号测度时，$\frac{d\nu}{d\mu}$ 在扩充意义下 $\mu$-可积，并且几乎处处有限。

(4) $\mu$ 为有限测度而 $\nu$ 为一般符号测度时，$\frac{d\nu}{d\mu}$ 在扩充意义下 $\mu$-可积；

(5) $\mu$ 为 $\sigma$-有限测度而 $\nu$ 为一般符号测度时，$\frac{d\nu}{d\mu}$ 在扩充意义下 $\mu$-可积。

我们只证明 (1)(2)(3)，这涵盖了 $\nu$ 为 $\sigma$-有限符号测度的情形，这是性质比较好也比较重要的情形。特别的，情形 (1) 是基础的。此时下面的引理比较有用。

**引理 2.38.** 对于 $(X, \mathscr{F})$ 上的测度 $\mu, \nu$，并且 $\mu$ 有限。则如下两种情形其一（且仅其一）成立。

- $\nu \perp \mu$；
- 存在 $\varepsilon > 0$ 和 $E \in \mathscr{F}$ 使得 $\mu(E) > 0$，并且 $E$ 是符号测度 $\nu - \varepsilon\mu$ 的一个全非负集（对 $E$ 的所有可测子集 $A$, $\nu(A) \ge \varepsilon\mu(A)$）。

**证明：**
- 假设 $\nu \perp \mu$，则存在可测集 $A$ 使得 $\nu(A) = 0$ 而 $\mu(A^{\complement}) = 0$。此时如果还存在 $\varepsilon > 0$ 和 $E \in \mathscr{F}$ 使得 $\mu(E) > 0$ 且 $\nu - \varepsilon\mu$ 在 $E$ 上为测度，则：一方面由 $\mu(E \setminus A) = 0$ 得到
  $$
  \mu(E \cap A) = \mu(E) - \mu(E \setminus A) = \mu(E) > 0.
  $$
  另一方面 $E \cap A$ 作为 $E$ 的子集，有
  $$
  \nu(E \cap A) \ge \varepsilon\mu(E \cap A) > 0,
  $$
  但这与 $\nu(A) = 0$ 矛盾！

- 假设 $\nu \perp \mu$ 不成立。对每个 $n \in \mathbb{N}^*$，考虑有限符号测度 $\nu - \frac{1}{n}\mu$ 的 Hahn 分解，得到 $X = X_n \sqcup X_n^{\complement}$，使得 $\nu - \frac{1}{n}\mu$ 在 $X_n$ 上是测度，$-(\nu - \frac{1}{n}\mu)$ 在 $X_n^{\complement}$ 上为测度。令 $P = \cup_n X_n$, $P^{\complement} = \cap_n X_n^{\complement}$。注意到 $P^{\complement} \subset X_n^{\complement}$ 对所有的 $n$ 成立，
  $$
  0 \le \nu(P^{\complement}) \le \frac{1}{n}\mu(P^{\complement}), \quad \forall n.
  $$
  从而 $\nu(P^{\complement}) = 0$（用到 $\mu$ 为有限测度）。如果 $\mu(P) = 0$，则 $\mu \perp \nu$，与假设矛盾。因此 $\mu(P) > 0$。这意味着存在 $n \in \mathbb{N}^*$ 使得 $\mu(X_n) > 0$，令 $E = X_n, \varepsilon = \frac{1}{n}$，则 $\mu(E) > 0$ 并且 $\nu - \varepsilon\mu$ 在 $E$ 上是测度，即 $E$ 是 $\nu - \varepsilon\mu$ 的全非负集。命题得证。 $\square$

**Radon-Nikodym 定理的证明：** $\sigma$-有限符号测度的情形。我们考虑情形 (1)(2)(3)。

**情形 (1) 的证明：** 考虑函数类
$$
\mathcal{S} := \left\{ f \in \mathcal{L}(X, \mathscr{F}, \mu; [0, \infty]) : \forall E \in \mathscr{F}, \int_E f \, d\mu \le \nu(E) \right\}.
$$
我们注意到：
- 零值函数属于 $\mathcal{S}$，从而 $\mathcal{S}$ 非空；
- 如果 $f, g \in \mathcal{S}$，则 $f \vee g$，即 $x \mapsto \max\{f(x), g(x)\}$，仍然属于 $\mathcal{S}$。验证：确实，集合 $\{f > g\}$ 可测，从而
  $$
  \begin{aligned}
  \int_E f \vee g \, d\mu &= \int_{E \cap \{f > g\}} f \vee g \, d\mu + \int_{E \cap \{f \le g\}} f \vee g \, d\mu \\
  &= \int_{E \cap \{f > g\}} f \, d\mu + \int_{E \cap \{f \le g\}} g \, d\mu \\
  &\le \nu(E \cap \{f > g\}) + \nu(E \cap \{f \le g\}) = \nu(E)
  \end{aligned}
  $$
  对所有的 $E \in \mathscr{F}$ 成立！

我们接下来证明：存在 $f \in \mathcal{L}_+ \cap \mathcal{L}^1(X, \mu)$ 使得
$$
\int_X f \, d\mu = \alpha := \sup\left\{ \int_X g \, d\mu : g \in \mathcal{S} \right\},
$$
并且 $f = \frac{d\nu}{d\mu}$，i.e., $\nu(E) = \int_E f \, d\mu$。

为此，我们先验证 $\alpha \in [0, \infty)$。确实，对所有的 $g \in \mathcal{S}$, $0 \le \int_X g \, d\mu \le \nu(X) < \infty$. $\mathcal{S}$ 非空，故 $\alpha \in [0, \nu(X)]$. 特别的，存在 $g_n \in \mathcal{S}$，使得 $\int_X g_n \, d\mu \to \alpha$. 我们再构造一个满足 $\int_X f \, d\mu = \alpha$ 的非负可测（显然必有几乎处处有限，从而也可以取做处处有限）函数 $f$. 令
$$
\begin{aligned}
f_1 &= g_1, \\
f_n &= g_1 \vee g_2 \vee \cdots \vee g_n, \quad n \ge 2.
\end{aligned}
$$
则由前面的观察 $f_n \in \mathcal{S}$ 对所有的 $n$ 成立，并且函数列 $f_n$ 单调递增（指 $f_n \le f_{n+1}$），并且 $\int_X f_n \, d\mu \to \alpha$（因为 $\alpha \ge \int_X f_n \ge \int_X g_n$）. 令
$$
f(x) = \lim_{n \to \infty} f_n(x),
$$
则 $f$ 良好定义，非负可测。根据 MCT, 有 $\int_X f \, d\mu = \alpha$.

我们再验证 $f = \frac{d\nu}{d\mu}$. 为此，考虑测度 $\phi(E) = \nu(E) - \int_E f \, d\mu$，这显然是一个有限的符号测度。实际上，对所有的 $E \in \mathscr{F}$，再次利用 MCT 以及 $f_n \in \mathcal{S}$，得到
$$
\phi(E) = \nu(E) - \lim_{n \to \infty} \int_E f_n \, d\mu \ge 0.
$$
也就是说 $\phi$ 是 $(X, \mathscr{F})$ 上的有限测度。为了证明 $f = \frac{d\nu}{d\mu}$，只需证明 $\phi \equiv 0$. 由于 $\phi \ll \mu$（为什么？），只需证明 $\phi \perp \mu$.

我们利用前面的引理。假设存在 $E \in \mathscr{F}$ 使得 $\mu(E) > 0$ 和 $\varepsilon > 0$ 使得 $\phi - \varepsilon\mu$ 在 $E$ 上是测度（$E$ 是 $\phi - \varepsilon\mu$ 的全非负集），即
$$
\nu(A) - \int_A f \, d\mu - \varepsilon\mu(A) \ge 0, \quad \forall \mathscr{F} \ni A \subset E.
$$

这意味着 $f + \varepsilon\mathbf{1}_A \in \mathcal{S}$. 确实，
$$
\nu(E) - \int_E (f + \varepsilon\mathbf{1}_A) \, d\mu = \phi(E) - \varepsilon\mu(E \cap A) \ge \phi(E \cap A) - \varepsilon\mu(E \cap A) \ge 0.
$$
从而得到
$$
\infty > \alpha \ge \int_X (f + \varepsilon\mathbf{1}_A) \, d\mu = \alpha + \varepsilon\mu(A) > \alpha \ge 0.
$$
这是一个矛盾！因此必有 $\phi \perp \mu$，结合 $\phi \ll \mu$，得到 $\phi \equiv 0$. 这就证明了 $f = \frac{d\nu}{d\mu}$.

最后证明 $\frac{d\nu}{d\mu}$ 的唯一性。在情形 (1) 下，如果 $f_1, f_2$ 都是非负可测的 $\mu$-可积函数使得
$$
\nu(E) = \int_E f_1 \, d\mu = \int_E f_2 \, d\mu, \quad \forall E \in \mathscr{F}.
$$
则得到 $\int_E (f_1 - f_2) \, d\mu = 0$ 对所有的 $E \in \mathscr{F}$ 成立。由此容易推出 $f_1 - f_2 = 0$, $\mu$-a.e.（练习）。

**情形 (2) 的证明.** 假设 $\mu$ 为有限测度，而 $\nu$ 为有限的符号测度，取 $\nu$ 的 Jordan 分解 $\nu = \nu^+ - \nu^-$，其中 $\nu^+, \nu^-$ 分别是 $\nu$ 的正负全变差，分别是 $X^+$ 和 $X^- = (X^+)^{\complement}$ 上的测度，其中 $(X^+, X^-)$ 是 $X$ 关于 $\nu$ 的 Hahn 分解。根据情形 (1)，存在非负可测且 $\mu$-可积的 $g$ 和 $h$，使得
$$
\nu^+(E) = \int_E g \, d\mu, \quad \nu^-(E) = \int_E h \, d\mu, \quad \forall E \in \mathscr{F}.
$$
实际上，不难验证 $g|_{X^-} = 0$（因为 $\nu^+|_{X^-} \equiv 0$），$h|_{X^+} = 0$. 令 $f = g - h$，则有 $f \in \mathcal{L}^1(X, \mu)$，使得
$$
\nu(E) = \int_E f \, d\mu, \quad \forall E \in \mathscr{F}.
$$
也就是 $f = \frac{d\nu}{d\mu}$.

情形 (2) 下 R-N 导数的唯一性：如果另有 $\tilde{f}$ 也满足上式，则首先有 $\tilde{f} \in \mathcal{L}^1(\mu)$. 确实，由 $\nu$ 有限知
$$
\int_X |\tilde{f}| \, d\mu = \int_{\{\tilde{f} \ge 0\}} \tilde{f} \, d\mu + \int_{\{\tilde{f} < 0\}} (-\tilde{f}) \, d\mu = \nu(\{\tilde{f} \ge 0\}) - \nu(\{\tilde{f} < 0\}) < \infty.
$$
从而 $f - \tilde{f} \in \mathcal{L}^1(X, \mu)$，满足
$$
\int_E f - \tilde{f} \, d\mu = 0, \quad \forall E \in \mathscr{F}.
$$
由此易得 $f = \tilde{f}$, $\mu$-a.e.，唯一性得证。

**情形 (3) -1 的证明.** 假设 $\mu$ 为 $\sigma$-有限测度，而 $\nu$ 为 $\sigma$-有限测度。首先可取（必要时取细分）两两不交的 $\{X_n\}_{n=1}^\infty \subset \mathscr{F}$ 使得 $X = \sqcup_{n=1}^\infty X_n$，并且对每个 $n$，$\mu$ 和 $\nu$ 在 $X_n$ 上都是有限测度。根据情形 (1)，存在 $f_n \in \mathcal{L}_+ \cap \mathcal{L}^1(X_n, \mathscr{F}|_{X_n}, \mu|_{X_n})$ 使得
$$
\nu(E \cap X_n) = \int_{E \cap X_n} f_n \, d\mu, \; \forall E \in \mathscr{F}; \quad \text{i.e.,} \quad \frac{d\nu|_{X_n}}{d\mu|_{X_n}} = f_n.
$$

令 $f = \sum_{n=1}^\infty f_n \mathbf{1}_{X_n}$，容易验证 $f$ 非负可测，并且
$$
\begin{aligned}
\nu(E) &= \sum_{n=1}^\infty \nu(E \cap X_n) \\
&= \sum_{n=1}^\infty \int_{E \cap X_n} f_n \, d\mu = \sum_{n=1}^\infty \int_{E \cap X_n} f \, d\mu = \int_E f \, d\mu.
\end{aligned}
$$
这里最后一个等号是非负可测函数的积分的可加性（MCT）。这就证明了 $f = \frac{d\nu}{d\mu}$.

唯一性：假设 $\tilde{f}$ 也满足 R-N 导数的条件。在每个 $X_n$ 上，
$$
\int_{X_n} \tilde{f} \, d\mu = \nu(X_n) < \infty,
$$
这说明 $\tilde{f}$ 限制在每个 $X_n$ 上属于 $\mathcal{L}^1(X_n, \mu)$. 进而 $f - \tilde{f}$ 在每个 $X_n$ 上可积，并且都是 $\frac{d\nu|_{X_n}}{d\mu|_{X_n}}$，由情形 (1) 的唯一性得到 $f = \tilde{f}$ 在每个 $X_n$ 上 $\mu$-几乎处处相等。从而 $f = \tilde{f}$ 在 $X$ 上 $\mu$-几乎处处相等。

**情形 (3) -2 的证明.** 假设 $\mu$ 为 $\sigma$-有限测度，而 $\nu$ 为 $\sigma$-有限的符号测度，并假设 $\nu$ 不取 $-\infty$. 考虑 $\nu$ 的 Jordan 分解 $\nu = \nu^+ - \nu^-$，则 $\nu^+$ 是 $\sigma$-有限的测度，$\nu^-$ 是有限的测度（由于 $\nu$ 不取 $-\infty$）。另外，$\nu^+$ 支在 $X^+$ 上，$\nu^-$ 支在 $X^- = X \setminus X^+$ 上。根据情形 (3)-1，存在 $g, h \in \mathcal{L}_+(X, \mu)$，使得
$$
\nu^+(E) = \int_E g \, d\mu, \quad \nu^-(E) = \int_E h \, d\mu, \quad \forall E \in \mathscr{F}.
$$
由于 $\nu^+$ 在 $X^-$ 上恒为 0，故 $g$ 支在 $X^+$ 上；同理，$h$ 支在 $X^-$ 上，并且 $h \in \mathcal{L}_+ \cap \mathcal{L}^1(X)$. 令 $f = g - h$，则 $f$ 的 $\mu$-积分（扩充意义下 $\mu$-可积），并且
$$
\nu(E) = \nu^+(E) - \nu^-(E) = \int_E g \, d\mu - \int_E h \, d\mu = \int_E f \, d\mu.
$$
这就证明了 $f = \frac{d\nu}{d\mu}$.

唯一性：假设 $\tilde{f}$ 也满足 R-N 导数的条件。考虑类似情形 (3)-1 中的分解 $X = \sqcup_n X_n$ 使得 $\mu$ 和 $\nu$ 在每个 $X_n$ 上分别是有限测度和有限符号测度。则对所有的 $E \in \mathscr{F}$ 且 $E \subset X_n$，
$$
\begin{aligned}
\nu|_{X_n}(E) &= \nu(E \cap X_n) = \int_{E \cap X_n} \tilde{f} \, d\mu \\
&= \int_E \tilde{f}|_{X_n} \, d\mu = \int_E \tilde{f}|_{X_n} \, d\mu|_{X_n}.
\end{aligned}
$$
这说明 $X_n$ 上的可测函数 $\tilde{f}|_{X_n}$ 恰是 $\frac{d\nu|_{X_n}}{d\mu|_{X_n}}$，由情形 (2) 中的唯一性得到 $\tilde{f} = f$ 在 $X_n$ 上 $\mu$-几乎处处相等，从而它们在 $X$ 上 $\mu$-几乎处处相等。 $\square$


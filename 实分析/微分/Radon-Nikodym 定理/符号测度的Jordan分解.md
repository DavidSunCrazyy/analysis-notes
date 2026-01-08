### 2.6.2 符号测度的 Jordan 分解

我们说明，一个符号测度总可以写成两个测度的差。为此，先引入符号测度的**全变差**(total variation) 的概念。

**定义 2.10.** 假设 $\nu$ 是可测空间 $(X, \mathscr{F})$ 上的一个符号测度，定义 $\|\nu\| : \mathscr{F} \to [0, \infty]$ 为集函数：对 $E \in \mathscr{F}$，

$$
\|\nu\|(E) = \sup\{\sum_{j=1}^{\infty} |\nu(E_j)| : E = \sqcup_{j=1}^{\infty} E_j, E_j \in \mathscr{F} \text{ 两两不交}\}.
$$

**n.b.** $\nu$ 的全变差可类比于 $\mathbb{R}$ 上函数的全变差。我们称定义中的 $E = \sqcup_j E_j$ 为 $E$ 的一个分解。

**命题 2.32.** 假设 $\nu$ 是可测空间 $(X, \mathscr{F})$ 上的一个符号测度，则 $\|\nu\|$ 是 $(X, \mathscr{F})$ 上的一个测度，并且 $|\nu(E)| \leq \|\nu\|(E)$ 对所有的 $E \in \mathscr{F}$ 成立。

**证明：** 不等式以及 $\|\nu\|(\varnothing) = 0$ 根据全变差的定义是显然的，我们只需证明 $\|\nu\|$ 满足可数可加性。假设 $E = \sqcup_{n=1}^{\infty} E_j, E_j \in \mathscr{F}$ 且两两不交。

验证 $\|\nu\|(E) \leq \sum_{j=1}^{\infty} \|\nu\|(E_j)$。任取 $E$ 的一个分解 $\sqcup_{\ell=1}^{\infty} F_\ell$，则容易验证 $\{F_\ell \cap E_j\}$ (由 $(j,\ell)$ 标记)，并且对每个 $\ell$, $F_\ell = \sqcup_{j=1}^{\infty} F_\ell \cap E_j$ 是 $F_\ell$ 的分解；对每个 $j$, $E_j = \sqcup_{\ell=1}^{\infty} F_\ell \cap E_j$ 是 $E_j$ 的分解。

$$
\begin{aligned}
\sum_{\ell=1}^{\infty} |\nu(F_\ell)| &= \sum_{\ell=1}^{\infty} \left| \sum_{j=1}^{\infty} \nu(E_j \cap F_\ell) \right| \\
&\leq \sum_{j=1}^{\infty} \sum_{\ell=1}^{\infty} |\nu(E_j \cap F_\ell)| \\
&\leq \sum_{j=1}^{\infty} \|\nu\|(E_j).
\end{aligned}
$$

这里第一个等号是 $\nu$ 的可数可加性，第二个不等号用到 $\|\nu\|(E_j)$ 的定义。由于 $E$ 的分割的任意性，得到欲证不等式。

验证 $\sum_{j=1}^{\infty} \|\nu\|(E_j) \leq \|\nu\|(E)$。不妨假设 $\|\nu(E)\| < \infty$，从而对所有的 $E_j$ 也必有 $\|\nu\|(E_j) < \infty$ (全变差有关于包含关系有单调性)。对任意的 $\varepsilon > 0$，对每个 $j$，存在分解 $E_j = \sqcup_{k=1}^{\infty} E_{j,k}$ 使得

$$
\|\nu\|(E_j) \leq \frac{\varepsilon}{2^{j+1}} + \sum_{k=1}^{\infty} |\nu(E_{j,k})|.
$$

相加得到

$$
\sum_{j=1}^{\infty} \|\nu\|(E_j) \leq \varepsilon + \sum_{j=1}^{\infty} \sum_{k=1}^{\infty} |\nu(E_{j,k})|.
$$

注意到 $\{E_{j,k}\}_{(j,k)}$ 两两不交且构成 $E$ 的分割，从而上式最右端不大于 $\|\nu\|(E)$。完成证明。 $\square$

类似于有界变差函数的 Jordan 分解，我们对符号测度也有 Jordan 分解。

**定理 2.33 (符号测度的 Jordan 分解).** 对可测空间 $(X, \mathscr{F})$ 上的符号测度 $\nu$，存在 $(X, \mathscr{F})$ 上的测度 $\mu^+$ 和 $\mu^-$ 使得 $\nu = \mu^+ - \mu^-$. (*这里隐含了不出现 $\infty-\infty$ 的情形*)

类似于有界变差函数的分解，我们可以考虑

$$
\nu^+ = \frac{1}{2}(\|\nu\| + \nu), \quad \nu^- = \frac{1}{2}(\|\nu\| - \nu).
$$

当 $\nu$ 是有限符号测度时，这是可行的，可以验证它们分别都是测度。但是对 $\nu(E) = \infty$ 的情形，$\nu^-(E)$ 不是良好定义的，并且 Stein 中的尝试并不可行（见下例）。

**例子.** 考虑函数 $f(x) = \begin{cases} -2^{-m}, & x \in [m-1, m], m=2k+1, k \in \mathbb{N} \\ 1, & \text{其他} \end{cases}$. 令 $\nu_f(E) = \int_E f \, dx$. 不难验证 $\nu_f$ 是符号测度，$\|\nu_f\| = \nu_{|f|}$. 但是注意到

$$
\kappa(E) := \begin{cases} \frac{1}{2}(\|\nu_f\|(E) - \nu_f(E)), & \nu_f(E) < \infty, \\ 0, & \nu_f(E) = \infty. \end{cases}
$$

不满足可数可加性！例如令 $E = [0, \infty) = \cup_{m=1}^{\infty} [m-1, m)$, $E_m = [m-1, m)$, $\nu_f(E) = \infty$, $\kappa(E) = 0$, 但 $\kappa(E_m) = 0$ 对 $m$ 是偶数成立，$\kappa(E_m) = 2^{-m}$ 对 $m$ 是奇数成立！

---

一个更正确的尝试应当是定义**正、负变差**，类似于我们对有界变差函数的讨论，定义

$$
\nu^{\pm}(E) = \sup\{\sum_{j=1}^{\infty} (\nu(E_j))_{\pm} : E = \sqcup_j E_j, E_j \in \mathscr{F} \text{ 两两不交}\}.
$$

利用 $\nu$ 的可数可加性这其实也等价于定义

$$
\nu^{\pm}(E) = \sup\{\pm \nu(A) : A \subset E, A \in \mathscr{F}\}.
$$

这样的正、负变差真正搜索了 $E$ 中 $\nu$ 为正和为负的部分，从而是对 $\nu$ 的更合理的分解。但是由此定义说明 $\nu = \nu^+ - \nu^-$ 和 $\|\nu\| = \nu^+ + \nu^-$ 并不容易。我们需借助对空间的 Hahn 分解。

### 符号测度的 Jordan 分解

类似于 $\mathbb{R}$ 上有界变差函数的 Jordan 分解，我们有如下关于符号测度的分解定理。

**定理 2.35 (符号测度的 Jordan 分解).** (这是定理 2.33 的复述) 假设 $\nu$ 是可测空间 $(X, \mathscr{F})$ 上的符号测度，则存在其上的测度 $\mu^+$ 和 $\mu^-$，使得 $\nu = \mu^+ - \mu^-$. 实际上，前面定义的正、负全变差 $\nu^+, \nu^-$，即

$$
\nu^{\pm}(E) = \sup\{\pm \nu(A) : A \subset E\}
$$

就满足要求。另外，$\|\nu\| = \nu^+ + \nu^-$.

**证明：** 先给出一个 Jordan 分解。我们取 $X$ 关于 $\nu$ 的 Hahn 分解 $X = X^+ \sqcup X^-$. 令

$$
\mu^+(E) = \nu(E \cap X^+), \quad \mu^-(E) = -\nu(E \cap X^-).
$$

则显然 $\mu^{\pm}$ 都是测度（可数可加性由 $\nu$ 的给出），并且 $\nu(E) = \mu^+(E) - \mu^-(E)$ （这由 $E = (E \cap X^+) \sqcup (E \cap X^-)$ 和可加性给出）。

接着证明上面给出的 $\mu^{\pm}$ 实际上就是正、负全变差 $\nu^{\pm}$. 我们仅证明 $\mu^+ = \nu^+$ ($\mu^- = \nu^-$ 的证明完全类似). 任取 $E$, 由于 $E \cap X^+ \subset E$, 因此

$$
\mu^+(E) = \nu(E \cap X^+) \leq \nu^+(E) = \sup\{\nu(A) : A \subset E\}.
$$

反过来，对任意的 $A \subset E$, 有分解 $A = (A \cap X^+) \sqcup (A \cap X^-)$. 从而

$$
\nu(A) = \mu^+(A) - \mu^-(A) \leq \mu^+(A) \leq \mu^+(E).
$$

这里第一个不等式是由于 $\mu^-(A) \geq 0$，第二个不等式是由于 $\mu^+$ 为测度有单调性。由 $A \subset E$ 的任意性得到 $\nu^+(E) \leq \mu^+(E)$. 故 $\mu^+ = \nu^+$.

最后证明 $\|\nu\| = \nu^+ + \nu^-$. 对于 $E \in \mathscr{F}$, $E = (E \cap X^+) \sqcup (E \cap X^-)$ 是 $E$ 的一个分割，从而

$$
\nu^+(E) + \nu^-(E) = |\nu(E \cap X^+)| + |\nu(E \cap X^-)| \leq \|\nu\|(E).
$$

反过来，对 $E$ 的任意分割 $E = \sqcup_{n=1}^{\infty} E_n$, 对其中每个 $E_n$ 有

$$
|\nu(E_n)| = |\nu^+(E_n) - \nu^-(E_n)| \leq \nu^+(E_n) + \nu^-(E_n).
$$

相加并用测度 $\nu^{\pm}$ 的可数可加性得到

$$
\sum_{n=1}^{\infty} |\nu(E_n)| \leq \nu^+(E) + \nu^-(E).
$$

从而由分割的任意性和全变差的定义得到 $\|\nu\|(E) \leq \nu^+(E) + \nu^-(E)$. $\square$

---

**注记.** 我们注意到：

- 符号测度 $\nu$ 是有限的，当且仅当测度 $\|\nu\|$ 是有限的；
- 符号测度 $\nu$ 是 $\sigma$-有限的，当且仅当测度 $\|\nu\|$ 是 $\sigma$-有限的。

确实，如果 $\|\nu\|(X) < \infty$, 则对任意的 $E \in \mathscr{F}$,

$$
|\nu(E)| \leq \|\nu\|(E) \leq \|\nu\|(X) < \infty.
$$

反过来，如果 $\nu$ 有限，则 $\nu(X^+) \in (0, \infty)$, $|\nu(X^-)| = -\nu(X^-) \in (0, \infty)$. 也就是 $\nu^+(X^+) < \infty$, $\nu^-(X^-) < \infty$. 注意到 $\nu^+(X^-) = \nu(X^- \cap X^+) = 0$, 类似的 $\nu^-(X^+) = 0$. 从而，$\nu^+(X) < \infty$, $\nu^-(X) < \infty$. 因此，

$$
\|\nu\|(X) = \nu^+(X) + \nu^-(X) < \infty.
$$

这验证了第一条等价性。第二条等价性是直接的推论，如果注意到，对所有的 $E \in \mathscr{F}$, $\|\nu|_E\| = \|\nu\||_E$; 这又归结于 $(\nu|_E)^+ = \nu^+|_E$ 和 $(\nu|_E)^- = \nu^-|_E$. 留作练习。

因此，对符号测度 $\nu$ 提有限性和 $\sigma$-有限性时，理解为对测度 $\|\nu\|$ 或者说同时对 $\nu^{\pm}$ 提相应的有限性。

---

### 关于符号测度的积分

对可测函数 $f$, 我们定义它关于符号测度的积分为

$$
\int_X f \, d\nu = \int_X f \, d\nu^+ - \int_X f \, d\nu^-.
$$

这对 $f \in L^1(d\nu^+) \cap L^1(d\nu^-)$ 总是可行的。注意，当取 $f = \mathbf{1}_E$ 时，上式右端恰好是

$$
\nu^+(E) - \nu^-(E) = \nu(E),
$$

从而形式上仍有 $\nu(E) = \int_X \mathbf{1}_E \, d\nu$. 也有

$$
\nu(E) = \int_X (\mathbf{1}_{E \cap X^+} - \mathbf{1}_{E \cap X^-}) \, d\|\nu\|.
$$

其中 $(X^+, X^-)$ 是 Hahn 分解. 更一般的，

$$
\int_X f \, d\nu = \int_X f(\mathbf{1}_{X^+} - \mathbf{1}_{X^-}) \, d\|\nu\|.
$$
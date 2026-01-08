### 3.4 $L^p$ 空间的 Riesz 表示定理

在一般的测度空间 $(X, \mathscr{F}, \mu)$ 上，任给 $1 \le q \le \infty$ 和 $g \in L^q(\mu)$。若 $\frac{1}{p} + \frac{1}{q} = 1$，即 $p$ 为 $q$ 的 Hölder 共轭指标，则

$$
\phi_g(f) := \int_X fg \, d\mu, \qquad f \in L^p(\mu)
$$

定义了 $L^p(\mu)$ 上的一个线性泛函。确实，根据 Hölder 不等式，$\phi_g(f) \in \mathbb{C}$ 并且

$$
|\phi_g(f)| \le \|g\|_q \|f\|_p, \quad \forall f \in L^p(\mu).
$$

显然 $\phi_g: L^p \to \mathbb{C}$ 还是线性映射。因此 $\phi_g \in (L^p)^*$ 并且 $\|\phi\|_{\mathcal{L}} \le \|g\|_q$。注意，本章用 $\|\cdot\|_{\mathcal{L}}$ 表示线性算子的算子范数。

让 $g$ 变动起来，则我们得到了如下映射：

$$
\begin{aligned}
\Phi : L^q(\mu) &\to (L^p(\mu))^* \\
g &\mapsto \phi_g.
\end{aligned}
$$

不难验证 $\Phi: L^q \to (L^p)^*$ 是线性映射，并且前面证明了这个映射的连续性 $\|\phi_g\|_{\mathcal{L}} = \|\Phi(g)\|_{(L^p)^*} \le \|g\|_q$。一个自然的问题是：

- $\Phi$ 是否是单射？即，如果 $\phi_g(f) = 0$ 对所有的 $f \in L^p$ 成立，是否有 $g = 0$ 在 $L^q$ 中成立？
- $\Phi$ 是否为满射？即，如果 $\phi \in (L^p(\mu))^*$，是否总存在 $g \in L^q(\mu)$ 使得 $\phi = \phi_g$？

我们前面看到，$p=2$ 和 $q=2$ 是最简单的情形，因此此时 $L^2$ 是 Hilbert 空间，从而可以使用泛函分析中重要而简单的 Riesz 表示定理得到 $g \mapsto \phi_g$ 是从 $L^2$ 到 $(L^2)^*$ 的线性同构，并且是等距同构。

对一般的指标对 $(p,q)$，没有 Hilbert 空间的结构，我们仍然有 Riesz 表示定理，对 $1 < q < \infty$ 在一般测度空间下，它对上面两个问题都给出正面的回答。$g \mapsto \phi_g$ 是 $L^q$ 到 $(L^p)^*$ 的线性等距同构！因此 $1 < p < \infty$（从而 $1 < q < \infty$）时 $L^p$ 空间的结构仍然是很好的。

对 $p=1$ 而 $q=\infty$，以及 $p=\infty$ 而 $q=1$，$L^p$ 的对偶空间理论要复杂一些，从而在某种意义上 $L^1$ 和 $L^\infty$ 有些病态。我们将看到，在一般测度空间中，$\Phi: L^1 \to (L^\infty)^*$ 总是单射（嵌入），但几乎从来不是满射。在一般测度空间中，$\Phi: L^\infty \to (L^1)^*$ 可以不是单射，但是在 $\mu$ 为 $\sigma$-有限测度时 $\Phi: g \mapsto \phi_g$ 是 $L^\infty$ 到 $(L^1)^*$ 的线性等距同构（是单射也是满射）。

---

### 3.4.2 Riesz 表示定理

接着考虑 $g \mapsto \phi_g$ 是否是 $L^q$ 到 $(L^p)^*$ 的满射这个问题，我们有如下重要的定理。

---

**定理 3.18 (Riesz 表示定理).** 在一般测度空间 $(X, \mathscr{F}, \mu)$ 中，对 $1 < q < \infty$（共轭指标 $p$ 也属于 $(1,\infty)$），对所有的 $\phi \in (L^p(\mu))^*$，存在（根据定理 **3.16** 也是唯一的）$g \in L^q(\mu)$ 使得 $\phi = \phi_g$，即，

$$
\phi(f) = \int_X fg \, d\mu, \quad \forall f \in L^p(\mu).
$$

如果 $\mu$ 是 $\sigma$-有限测度空间，则结论对 $q = \infty$ ($p=1$) 也成立。

首先注意到，Riesz 表示定理结合定理 **3.16** 说明了，对所有的 $1 < q < \infty$（从而共轭指标 $1 < p < \infty$），$g \mapsto \phi_g$ 是从 $L^q$ 到 $(L^p)^*$ 的连续线性双射，从而是线性同构，并且是等距同构。

为了证明 Riesz 表示定理，我们需要对给定的 $\phi \in (L^p)^*$ 构造满足 $\phi = \phi_g$ 的函数 $g \in L^q(\mu)$。我们的思路是首先构造一个可测函数 $g$，使得

$$
\phi(f) = \int fg \, d\mu = \phi_g(f) \tag{4.1}
$$

对比较好的简单函数 $f$ 成立，再利用积分收敛定理（以及较好的简单函数的稠密性）证明 $\phi = \phi_g$ 对所有 $f \in L^p$ 成立。我们需要完成如下任务：

- 构造函数 $g$ 使得 (4.1) 对比较好的简单函数成立；进而说明该式对所有 $f \in L^p$ 成立。
- 说明 (4.1) 对比较好的简单函数成立的话可以得到 $g \in L^q$。

我们先来完成第二个任务，可以认为给出了 $g \in L^q$ 的一个技术性的判定，它是证明 Riesz 表示定理的关键引理。

---

**引理 3.19.** 假设 $(X, \mathscr{F}, \mu)$ 是一个 $\sigma$-有限的测度空间。令

$$
\mathscr{G} = \{f \in \mathcal{SP}(X, \mathscr{F}; \mathbb{C}) : \mathrm{supp}\, f \text{ 的 } \mu\text{-测度有限}\}
$$

假设 $g$ 是可测函数，$1 \le q \le \infty$，使得 $fg \in \mathcal{L}^1(\mu)$ 对所有的 $f \in \mathscr{G}$ 成立，并且

$$
M_q(g) := \sup \left\{ \left| \int_X fg \, d\mu \right| : f \in \mathscr{G}, \|f\|_p = 1 \right\} < \infty. \tag{4.2}
$$

则 $g \in L^q$。并且 $\|g\|_q = M_q(g)$。

**证明：** 首先，我们注意到只需证明：$\|g\|_q \le M_q(g)$ 即可（这说明 $g \in L^q$；Hölder 给出另一个方向的不等式）。

**关键观察：** 给定满足引理中条件的 $g$ 和 $q \in [1,\infty]$，如果 $f \in L^\infty \cap L^p(\mu)$（这里 $p$ 是 $q$ 的共轭指标），支集 $\{|f|>0\}$ 的 $\mu$-测度有限，且 $\|f\|_p = 1$，则 $fg \in L^1(\mu)$ 并且

$$
\left| \int_X fg \, d\mu \right| \le M_q(g).
$$

确实，令 $E = \{|f| > 0\}$, $\mu(E) < \infty$. 根据命题 **1.34** 存在简单函数 $\{f_n\} \subset \mathcal{SP}(X)$, 使得 $|f_n|$ 单调递增到 $|f|$, $f_n$ 逐点收敛到 $f$. 则序列 $f_n \mathbf{1}_E \in \mathscr{G}$, 并且 $f_n \mathbf{1}_E$ 逐点收敛到 $f$. 注意到 $\mathbf{1}_E g \in \mathcal{L}^1$ 而 $f \in \mathcal{L}^\infty(\mu)$, 从而 $fg = f \mathbf{1}_E g \in \mathcal{L}^1(\mu)$, 以及

$$
|f_n \mathbf{1}_E g| \le |fg| \in \mathcal{L}^1, \quad f_n \mathbf{1}_E g \text{ 几乎处处收敛到 } fg,
$$

因此根据 DCT 得到

$$
\left| \int fg \right| = \left| \lim_{n \to \infty} \int f_n \mathbf{1}_E g \right| \le M_q(g).
$$

最后的不等式成立因为 $f_n \mathbf{1}_E \in \mathscr{G}$, 并且 $\|f_n \mathbf{1}_E\|_p \le \|f\|_p = 1$ (以及积分的线性).

**$q = \infty$ 的情形：** 根据 $L^\infty$ 范数的定义，$\|g\|_\infty = \inf\{\alpha > 0 : \mu\{|g| > \alpha\} = 0\}$. 为了证明 $\|g\|_\infty \le M_\infty(g)$ (以下简记为 $M_\infty$), 只需证明对任意的 $\varepsilon > 0$, $\{|g(x)| \ge M_\infty + \varepsilon\}$ 是零测集. 反证法: 若 $\varepsilon_* > 0$ 使得 $E = \{|g| > M_\infty + \varepsilon\}$ 的测度为正, 在 $\mu$ 半有限的假设下 ($\sigma$-有限这个假设更强) 存在可测子集 $\tilde{E} \subset E$ 使得 $0 < \mu(\tilde{E}) < \infty$. 令 $f = \overline{\mathrm{sgn}(g)} \mathbf{1}_{\tilde{E}} \frac{1}{\mu(\tilde{E})}$, 则 $\|f\|_1 = 1$, 并且 $f \in L^1 \cap L^\infty(\mu)$, 并且 $f$ 的支集的测度有限, 得到

$$
M_\infty \ge \int fg = \fint_{\tilde{E}} |g(x)| \, d\mu \ge M_\infty + \varepsilon.
$$

这里第一个不等号是关键观察以及 $fg = |g| \ge 0$, 最后一个不等号是因为 $\tilde{E} \subset E$. 上式是一个矛盾! 我们就证明了 $\|g\|_\infty \le M_\infty(g)$.

**$1 \le q < \infty$ 的情形：** 类似的，我们需要将定理 **3.16** 中的证明稍作修改使得可以用 (4.2) 以及关键观察. 令 $E = \{|g(x)| > 0\}$, 我们总可设 $\mu(E) > 0$ (否则 $g = 0$, 是平凡情形), 根据 $\mu$ 的 $\sigma$-有限性 (实际上只需要半有限; 见后面练习) 存在一列可测集 $E_n$, $E_n \subset E_{n+1}$, $E = \cup_{n=1}^\infty E_n$, $\mu(E_n) \in (0, \infty)$. 令 $\{g_n\}_{n=1}^\infty$ 是一列简单函数, $|g_n|$ 单调递增逐点收敛到 $|g|$, $g_n$ 逐点收敛到 $g$. 我们令

$$
f_n(x) = \frac{|g_n \mathbf{1}_{E_n}|^{q-1} \overline{\mathrm{sgn}(g(x))}}{\|g_n \mathbf{1}_{E_n}\|_q^{q-1}}.
$$

我们有如下小的观察：

- $g_n \mathbf{1}_{E_n} \in \mathscr{G} \subset L^1 \cap L^\infty(\mu)$, $g_n \mathbf{1}_{E_n}$ 逐点收敛到 $g$, $|g_n \mathbf{1}_{E_n}|$ 随 $n$ 单调递增逐点收敛到 $|g|$; 因此根据 MCT 有

$$
\int_X |g(x)|^q = \lim_{n \to \infty} \int_X |g_n(x) \mathbf{1}_{E_n}|^q.
$$

左端大于零，从而不妨设 $\|g_n \mathbf{1}_{E_n}\|_q > 0$.

- 对每个 $n$, 由上一条知 $f_n$ 良定义. 注意 $f_n$ 不是简单函数, 但是 $f_n \in \mathcal{L}^1 \cap \mathcal{L}^\infty$ (因为 $g_n \mathbf{1}_{E_n} \in \mathscr{G}$, 而 $|\mathrm{sgn}(g)| = 1$ 在 $E_n$ 上成立), 也属于 $L^p$. 并且 $f_n$ 的支集包含在 $E_n$ 中测度有限. 因此可用关键观察得到

$$
\left| \int f_n g \right| \le M_q \|f_n\|_p.
$$

- 计算得到 (在 $E_n$ 上 $|\mathrm{sgn}(g)| = 1$)

$$
f_n(x) g(x) = \frac{|g(x)| \mathbf{1}_{E_n} |g_n(x)|^{q-1}}{\|g_n \mathbf{1}_{E_n}\|_q^{q-1}} \ge 0, \quad \|f_n\|_p = \frac{1}{\|g_n \mathbf{1}_{E_n}\|_q^{q-1}} \left( \int_{E_n} |g_n|^q \right)^{\frac{q-1}{q}} = 1.
$$

从而上一条的不等式可写成 $\int |f_n g| \le M_q(g)$.

- 类似的, 对每个 $n$, $f_n g_n = f_n g_n \mathbf{1}_{E_n} \in \mathcal{L}^1 \cap \mathcal{L}^\infty(\mu)$, 并且计算得到 $\int |f_n g_n| = \|g_n \mathbf{1}_{E_n}\|_q$.

综上，我们得到

$$
\|g\|_q = \lim_{n \to \infty} \|g_n \mathbf{1}_{E_n}\|_q = \lim_{n \to \infty} \int_X |f_n(x) g_n(x)| \, d\mu \le \liminf_{n \to \infty} \int_X |f_n(x) g(x)| \, d\mu \le M_q.
$$

这里第一个等式是第一个小观察 (即 MCT), 第二个等式是第四点观察中的计算, 第一个不等式是由于 $|g_n| \le |g|$, 最后一个不等号是前面的第三点观察. 这就完成了证明！

---

**练习 3.9.** 假设 $\mu$ 是半有限的, $q = \infty$ 时引理结论仍然成立 (定理证明中已做; 对 $1 \le q < \infty$, 假设可测函数 $g$ 满足引理中的条件, 即 (4.2) 中 $M_q(g) < \infty$, 在 $\mu$ 半有限的情况下, 证明: 对每个 $n \in \mathbb{N}^*$, $E_n\{|g| \ge 1/n\}$ 是有限集. 从而上面引理中 $q \in [1,\infty)$ 时的证明完全可行. **结论: 引理对 $\mu$ 是半有限测度即成立!**

接下来我们证明 Riesz 表示定理, 需要完成前面 (4.1) 下方提到的第一个任务: 即对 $\phi \in (L^p)^*$, 找到 $g$ 可测使得 (4.1) 对 $f \in \mathscr{G}$ (即支集测度有限的简单函数) 成立. 我们的想法是设法用 Radon-Nikodym 定理.

---

**Riesz 表示定理的证明.** 我们分步骤仔细论证.

*   **基本情形：** $\mu$ 为有限测度, $1 < q \le \infty$ (注意, $q$ 的 Hölder 共轭指标 $p \in [1,\infty)$). 考虑 $\mathscr{F}$ 上的函数

    $$
    \nu(E) = \phi(\mathbf{1}_E), \quad E \in \mathscr{F}.
    $$

    这是良定义的, 因为 $\mu$ 有限, 从而 $\mathcal{SP} \subset L^1 \cap L^\infty(\mu) \subset L^p(\mu)$.

    **断言:** $\nu$ 是 $\mathscr{F}$ 上的一个有限符号测度, 并且 $\nu \ll \mu$.

    由于对所有的 $\mu$-零测集 $N$, 都有 $\mathbf{1}_N = 0$, $\mu$-几乎处处成立, 因此 $\nu(N) = 0$. 特别的 $\nu(\varnothing) = 0$. 一旦验证了 $\nu$ 是符号测度, 我们也有 $\nu \ll \mu$. 另外,

    $$
    |\nu(A)| = |\phi(\mathbf{1}_A)| \le \|\phi\|_{\mathcal{L}} \|\mathbf{1}_A\|_p \le \|\phi\|_{\mathcal{L}} (\mu(X))^{\frac{1}{p}}.
    $$

    从而还得到 $\|\nu\|$ 有限, 从而 $\nu$ 是有限测度.

    因此只需验证 $\nu$ 有可数可加性. 为此, 假设 $E = \sqcup_{n=1}^\infty E_n$, $E, E_n \in \mathscr{F}$, 我们需要验证 $\nu(E) = \sum_{n=1}^\infty \nu(E_n)$, i.e.,

    $$
    \phi(\mathbf{1}_E) = \sum_{n=1}^\infty \phi(\mathbf{1}_{E_n}).
    $$

    注意到 $\mathcal{SP} \subset L^p$, 根据 $\phi$ 的线性性质, 对所有的 $N \in \mathbb{N}^*$, 令 $F_N = \sqcup_{n=1}^N E_n$, 有

    $$
    \sum_{n=1}^N \phi(\mathbf{1}_{E_n}) = \phi(\mathbf{1}_{F_N}).
    $$

    注意到

    $$
    \|\mathbf{1}_E - \mathbf{1}_{F_N}\|_p = \|\mathbf{1}_{\sqcup_{n=N+1}^\infty E_n}\|_p = \left( \mu(\sqcup_{n=N+1}^\infty E_n) \right)^{\frac{1}{p}} = \left( \sum_{n=N+1}^\infty \mu(E_n) \right)^{\frac{1}{p}}.
    $$

    由于 $F_N$ 递增到 $E$, $\mu$ 有限, 知 $\sum_{n=N+1}^\infty \mu(E_n)$ 在 $N \to \infty$ 时收敛到 $0$. 由于 $p < \infty$, $1/p > 0$, 上式的极限为 $0$. 也就是 $\mathbf{1}_{F_N} \overset{L^p}{\longrightarrow} \mathbf{1}_E$. 因此由 $\phi$ 的连续性得到

    $$
    \phi(\mathbf{1}_E) = \lim_{N \to \infty} \phi(\mathbf{1}_{F_N}) = \sum_{n=1}^\infty \phi(\mathbf{1}_{E_n}).
    $$

    可数可加性得证; 断言得证.

    利用 Radon-Nikodym 定理, 知存在 $g \in \mathcal{L}^1(\mu)$, 使得

    $$
    \nu(E) = \phi(\mathbf{1}_E) = \int \mathbf{1}_E g \, d\mu, \quad \forall E \in \mathscr{F}.
    $$

    注意到, 由于 $\mu$ 有限, $\mathscr{G} = \mathcal{SP}(X)$. 利用积分的线性以及 $\phi$ 的线性, 我们知 (4.1) 对 $\mathscr{G}$ 成立. 并且, 只要 $f \in \mathscr{G}$ 且 $\|f\|_p = 1$, 就有

    $$
    \left| \int_X fg \, d\mu \right| = |\phi(f)| \le \|\phi\|_{\mathcal{L}}.
    $$

    利用引理 **3.19**, 知 $g \in L^q(\mu)$ (注意对所有 $1 < q \le \infty$ 都可用因为 $\mu$ 有限).

    注意到 $\mu$ 有限, 从而 $\mathcal{SP} \subset L^p(\mu)$ 且为稠密子空间. 确实, 对任意的 $f \in L^p(\mu)$, 令 $f_n$ 为命题 **1.34** 给出的简单函数序列, 满足 $f_n \to f$ 逐点收敛, 并且 $|f_n|$ 单调递增收敛到 $|f|$. 利用 MCT 或者 DCT 得到 $f_n \overset{L^p}{\longrightarrow} f$. 由于 $\phi$ 和 $\phi_g$ 都属于 $(L^p)^*$, 利用它们的连续性得到

    $$
    \phi(f) = \lim_{n \to \infty} \phi(f_n) = \lim_{n \to \infty} \phi_g(f_n) = \phi_g(f).
    $$

    这里第二个等式是由于前面已经证明 (4.1) 对 $f \in \mathcal{SP}$ 成立. 这就证明了 $\phi = \phi_g$, 从而完成了 $\mu$ 有限情形下的证明. 注意: 根据定理 **3.16**, 满足条件的 $g \in L^q$ 还是唯一的!

*   **$\mu$ 为 $\sigma$-有限的情形, $1 < q \le \infty$** (共轭指标 $1 \le p < \infty$). 此时, 我们可以取一列可测集 $\{X_n\}$, $X_n \subset X_{n+1}$, $X = \cup_{n=1}^\infty X_n$, 并且每个 $\mu(X_n) < \infty$. 我们注意到可以将 $L^p(X_n)$ 等同于

    $$
    \{f \in L^p(X) : \mathrm{supp}\, f \subset X_n\}.
    $$

    确实对与 $f \in L^p(X_n)$ 在 $X_n$ 外进行零延拓得到 $\tilde{f}$ 属于上面的集合; 反过来任给 $f$ 属于上面的集合, $f$ 限制在 $X_n$ 上属于 $L^p(X_n)$. 并且, 这两个操作分别是 $L^p(X_n) \to L^p(X)$ 以及 $L^p(X) \to L^p(X_n)$ 的线性映射, 互为逆映射, 并且等距. 因此我们将它们等同起来.

    容易观察到: 任给 $\phi \in (L^p)^*$, 则 $\phi$ 限制在 $L^p(X_n)$ 上属于 $(L^p(X_n))^*$.

    确实, $\phi$ 限制在 $L^p(X_n)$ 是线性泛函, 并且 $\|\phi|_{L^p(X_n)}\|_{\mathcal{L}} \le \|\phi\|_{\mathcal{L}}$. 因此根据基本情形, 知存在 $g_n \in L^q(X_n)$ (通过零延拓, 视 $g_n \in L^q(X)$), 使得

    $$
    \phi(f) = \phi|_{L^p(X_n)}(f) = \phi_{g_n}(f), \quad \forall f \in L^p(X_n). \tag{4.3}
    $$

    另外, $\|g_n\|_q \le \|\phi\|_{\mathcal{L}}$ 对所有 $n$ 成立.

    接着观察到: 只要 $m \ge n$, 就有 $g_m = g_n$ 在 $X_n$ 上相等.

    这是因为 $X_n \subset X_m$, 从而 $L^p(X_n) \subset L^p(X_m)$, 从而 $\phi_{g_n}(f) = \phi_{g_m}(f)$ 对所有 $f \in L^p(X_n)$ 成立, 从而 $g_n = g_m$ 作为 $L^q(X_n)$ 中的等式成立.

    因此我们可以定义可测函数 $g$, 使得 $g|_{X_n} = g_n$. 注意到: $g_n$ 的支集有限, $g_n$ 在 $n \to \infty$ 时几乎处处收敛到 $g$, 并且 $|g_n| \le |g_{n+1}|$ 几乎处处成立. 根据 MCT, 得到

    $$
    \|g\|_q = \lim_{n \to \infty} \|g_n\|_q \le \|\phi\|_{\mathcal{L}}.
    $$

    这就证明了 $g \in L^q(\mu)$. 从而 $\phi_g \in (L^p)^*$.

    注意到 $\phi_g$ 限制在 $L^p(X_n)$ 上是 $\phi_{g_n}$. 因此由 (4.3) 得到

    $$
    \phi(f) = \phi_g(f), \quad \forall f \in L^p(X_n). \tag{4.4}
    $$

    任取 $f \in L^p(X)$, 我们注意到 $f \mathbf{1}_{X_n} \in L^p(X_n)$, 并且 $f \mathbf{1}_{X_n}$ 在 $L^p$ 中收敛到 $f$ (只需利用 MCT 或 DCT), 利用 $\phi$ 和 $\phi_g$ 的连续性得到 $\phi_g = \phi$, 从而完成 $\mu$ 是 $\sigma$-有限测度时定理的证明. (另外, 满足条件的 $g \in L^q$ 是唯一的; 根据定理 **3.16** 这对 $q = \infty$ 也可用!)
*   **$\mu$ 为一般测度的情形, $1 < q < \infty$** (共轭指标 $1 < p < \infty$): 令

    $$
    \mathscr{E} = \{E \in \mathscr{F} : E \text{ 关于 } \mu \text{ 是 } \sigma\text{-有限的}\}.
    $$

    注意, $\varnothing \in \mathscr{E}$. 对每个 $E \in \mathscr{E}$, $(E, \mathscr{F}|_E, \mu|_E)$ 是 $\sigma$-有限的测度空间. 同前将 $L^p(E)$ 等同于支集在 $E$ 上的 $L^p(X)$ 函数组成的空间. 由于 $\phi$ 限制在 $L^p(E)$ 上仍然是有界线性泛函, 并且 $\|\phi|_{L^p(E)}\|_{\mathcal{L}} \le \|\phi\|_{\mathcal{L}}$, 因此利用前一种情形得到 $g_E \in L^q(E)$, 使得

    $$
    \phi(f) = \phi_{g_E}(f), \quad \forall f \in L^p(E).
    $$

    通过零延拓, 我们视 $g_E$ 是支在 $E$ 上的 $L^p(X, \mu)$ 函数.

    我们有如下简单观察:

    - 如果 $E, F \in \mathscr{E}$, 并且 $E \subset F$, 则 $g_F = g_E$ 在 $E$ 上几乎处处成立, i.e., 在 $L^q(E)$ 中相等. 进而 $\|g_F\|_q \ge \|g_E\|_q$.
    - 对所有 $E \in \mathscr{E}$, $\|g_E\|_q \le \|\phi\|_{\mathcal{L}}$.

    因此令

    $$
    \alpha = \sup\{\|g_E\|_q : E \in \mathscr{E}\}.
    $$

    则 $0 \le \alpha \le \|\phi\|_{\mathcal{L}}$. 我们可以取序列 $\{E_n\} \subset \mathscr{E}$ 单调递增, 令 $F = \cup_{n=1}^\infty E_n$. 显然, $F \in \mathscr{E}$ 仍成立. 并且 $\|g_F\|_q = \alpha$.

    我们证明: 如果 $A \in \mathscr{E}$ 并且 $F \subset A$, 仍有 $g_A = g_F$, $\mu$-a.e. 为此, 首先因为 $A \in \mathscr{E}$ 仍有 $\|g_A\|_q \le \alpha$. 从而,

    $$
    \alpha^q \ge \int |g_A|^q = \int_F |g_A|^q + \int_{A \setminus F} |g_A|^q = \int |g_F|^q + \int_{A \setminus F} |g_A|^q.
    $$

    由于 $\|g_F\|_q = \alpha$, 得到 $g_A = 0$ 在 $A \setminus F$ 上几乎处处成立, 从而 $g_A = g_F$ 几乎处处成立. (注意, 这里用到了 $q < \infty$!)

    令 $g = g_F \in L^q(\mu)$, 由上得到

    $$
    \phi(f) = \phi_g(f), \quad \forall f \in L^p(E), \quad \forall E \in \mathscr{E}. \tag{4.5}
    $$

    确实对任意的 $E \in \mathscr{E}$, 令 $A = (E \cup F) \in \mathscr{E}$, 从而对 $f \in L^p(E)$, 有

    $$
    \phi(f) = \phi_{g_E}(f) = \phi_{g_A}(f) = \phi_g(f).
    $$

    最后, 对 $f \in L^p(X)$, 令 $E = \{|f| > 0\}$. 根据 Chebyshev 不等式得到 $E$ 是 $\sigma$-有限的, 从而

    $$
    \phi(f) = \phi(f \mathbf{1}_A) = \phi_g(f \mathbf{1}_A) = \phi_g(f).
    $$

    这里第一个和最后一个等式是由于 $f$ 支在 $A$ 上, 中间一个等号是上面证明的结论。Riesz 表示定理证明结束。

---

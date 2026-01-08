
### 3.7.2 $C_0(X)$ 的对偶空间是 $\mathcal{M}(X)$

我们在本节的任务是刻画 $C_0(X)$ 的对偶空间，有如下 Riesz 表示定理。

**定理 3.38 (Riesz-Kakutani-Markov 表示定理).** 在 $LCH$ 空间 $X$ 上，考虑映射 $\Phi: \mathcal{M}(X) \to (C_0(X))^*$:
$$
\nu \mapsto I_\nu, \quad I_\nu(f) := \int_X f \, d\nu = \int_X f \, d\nu^+ - \int_X f \, d\nu^-.
$$
则 $\Phi$ 是从 $(\mathcal{M}(X), \|\cdot\|_{\mathrm{TV}})$ 到 $((C_0(X))^*, \|\cdot\|_{\mathcal{L}})$ 的等距线性同构。**注意：** 对于紧 Hausdorff 空间，这意味着 $(C(X))^*$ 等距同构于 $\mathcal{M}(X)$。

为了证明定理，我们需要处理 $C_0(X)$ 上一般的有界线性泛函，对它进行 Jordan 分解。

**引理 3.39.** 设 $X$ 是 $LCH$ 空间，$\phi \in (C_0(X))^*$. 则存在正线性泛函 $\phi^+, \phi^- \in (C_0(X))^*$，使得 $\phi = \phi^+ - \phi^-$.

**证明:** 给定 $\phi \in (C_0(X))^*$, 我们先构造 $C_0(X; [0, \infty))$ 上的泛函
$$
\phi^+(f) := \sup\{\phi(g): g \in C_0(X), 0 \le g \le f\}, \quad f \in C_0(X; [0, \infty)). \tag{3.27}
$$

(1) 我们验证 $0 \le \phi^+(f) \le \|\phi\|_{\mathcal{L}} \|f\|_{\mathrm{u}}$ 在 $C_0(X; [0, \infty))$ 上成立。

第一个等式是由于 $g \equiv 0$ 满足测试条件，并且 $\phi(0) = 0$. 第二个不等式是由于对所有满足测试条件的 $g$, $\|g\|_{\mathrm{u}} \le \|f\|_{\mathrm{u}}$, 从而 $|\phi(g)| \le \|\phi\|_{\mathcal{L}} \|g\|_{\mathrm{u}} \le \|\phi\|_{\mathcal{L}} \|f\|_{\mathrm{u}}$.

(2) 我们断言：$\phi^+$ 可以延拓为 $C_0(X)$ 上的线性泛函，从而是正线性泛函，使得(3.27)是后者在 $C_0(X; [0, \infty))$ 上的限制。

我们将 $\phi^+$ 进行延拓的方法与将关于测度 $\mu$ 的积分从非负可测函数延拓到一般（积分可定义的）可测函数的方法相同。注意到：

- 对任意的 $f, h \in C_0(X; [0, \infty))$ 和 $c \ge 0$, 有 $\phi^+(cf) = c\phi^+(f)$, $\phi^+(f + h) = \phi^+(f) + \phi^+(h)$.

  **证明:** 第一个等式是直接的, 对 $c > 0$, 因为 $0 \le g \le cf$ 当且仅当 $0 \le \frac{1}{c}g \le f$. 为了证明第二个等式, 任取 $g_1, g_2 \in C_0(X)$, $0 \le g_1 \le f$, $0 \le g_2 \le h$, 则 $0 \le g_1 + g_2 \le f + h$, 从而
  $$
  \phi(g_1) + \phi(g_2) = \phi(g_1 + g_2) \le \phi^+(f + h).
  $$
  在上式两端依次在它们的取值范围内取关于 $g_1$ 和 $g_2$ 的上确界, 得到 $\phi^+(f) + \phi^+(h) \le \phi^+(f + h)$. 反过来, 对于任意的 $g \in C_0(X)$ 且满足 $0 \le g \le f + h$, 令 $g_1(x) = \min\{g(x), f(x)\}$, $g_2 = g - g_1$. 则 $g_1, g_2 \in C_0(X; [0, \infty))$. 显然有 $g_1 \le f_1$. 注意到若 $g_1(x) = f(x)$, 则 $g_2(x) = g(x) - f(x) \le h(x)$; 若 $g_1(x) = g(x)$, 则 $g_2(x) = 0 \le h(x)$. 即总有 $g_2 \le h$. 因此
  $$
  \phi(g) = \phi(g_1) + \phi(g_2) \le \phi^+(f) + \phi^+(h).
  $$
  由 $g$ 任意性得到 $\phi^+(f + h) \le \phi^+(f) + \phi^+(h)$.

- 对一般的 $f \in C_0(X; \mathbb{R})$, 令 $f_+ = f \vee 0$ 为其正部, 令 $f_- = -(f \wedge 0)$ 为其负部, 令 $\phi^+(f) := \phi^+(f_+) - \phi^+(f_-)$. 显然(3.27)是延拓后的泛函 $\phi^+$ 在 $C_0(X; \mathbb{R})$ 上的推广. 我们验证$\phi^+$ 是 $C_0(X)^*$ 上的线性泛函, 这也推出$\phi^+$ 是 $C_0(X)$ 上的正线性泛函, 并且有界, 即 $\phi^+ \in (C_0(X))^*$.

  验证 $\phi^+$ 的线性: 这与一般可测函数积分的线性证明思路相同. 对 $f \in C_0(X; \mathbb{R})$, $c \in \mathbb{R}$, 有
  $$
  \phi^+(cf) =
  \begin{cases}
  \phi^+(cf_+) - \phi^+(cf_-), & \text{若 } c > 0 \\
  0, & \text{若 } c = 0 \\
  \phi^+(|c|f_-) - \phi^+(|c|f_+), & \text{若 } c < 0
  \end{cases}
  = c \left[ \phi^+(f_+) - \phi^+(f_-) \right] = c\phi^+(f).
  $$
  对 $f, g \in C_0(X)$, 我们注意到
  $$
  f + g = (f + g)_+ - (f + g)_- = (f_+ - f_-) + (g_+ - g_-),
  $$
  逐点成立, 移项后有
  $$
  (f + g)_+ + f_- + g_- = (f + g)_- + f_+ + g_+.
  $$

两端作用 $\phi^+$ 后得到
$$
\phi^+((f + g)_+) + \phi^+(f_-) + \phi^+(g_-) = \phi^+((f + g)_-) + \phi^+(f_+) + \phi^+(g_+).
$$
再移项组合即可得到 $\phi^+(f + g) = \phi^+(f) + \phi^-(g)$.

验证 $\phi^+$ 是有界泛函: 由前面验证的性质 (1) 知, 对所有的 $f \in C_0(X)$, 及其正、负部 $f_+, f_-$, 有 $\|f_\pm\|_{\mathrm{u}} \le \|f\|_{\mathrm{u}}$, 从而
$$
|\phi^+(f)| = |\phi^+(f_+) - \phi^+(f_-)| \le |\phi^+(f_+)| + |\phi^+(f_-)| \le 2\|\phi\|_{\mathcal{L}} \|f\|_{\mathrm{u}}.
$$
因此 $\phi^+ \in (C_0(X))^*$.

(3) 令 $\phi^- = \phi^+ - \phi$. 显然 $\phi^-$ 是 $C_0(X; \mathbb{R})$ 上的线性泛函, 并且有 $\phi = \phi^+ - \phi^-$. 我们验证$\phi^-$也是正线性泛函, 并且 $\phi^+, \phi^- \in (C_0(X))^*$.

**证明:** 任取非负的 $f \in C_0(X; [0, \infty))$, 则 $f \le f$ 成立, 因此 $\phi^+(f) \ge \phi(f)$, 也就是 $\phi^-(f) \ge 0$, 故 $\phi^-$ 是 $C_0(X)$ 上的正线性泛函. 前面 (2) 中已验证 $\phi^+ \in (C_0(X))^*$, 故 $\phi^- = \phi^+ - \phi \in (C_0(X))^*$.

命题得证！ $\square$

**定理 3.38 的证明.** 首先验证, 对于每个 $\nu \in \mathcal{M}$, $I_\mu \in (C_0(X))^*$, 确实 $f \mapsto I_\mu(f)$ 是线性映射, 并且
$$
|I_\mu(f)| \le \left| \int_X |f| \, d\nu^+ \right| + \left| \int_X |f| \, d\nu^- \right| \le \|f\|_{\mathrm{u}} (\nu^+(X) + \nu^-(X)) = \|\nu\|_{\mathrm{TV}} \|f\|_{\mathrm{u}}.
$$
这就验证了 $\|I_\mu\|_{\mathcal{L}} \le \|\nu\|_{\mathrm{TV}}$.

$\Phi: \mathcal{M}(X) \to (C_0(X))^*$ 确实是线性映射, 因为任取 $\nu_1, \nu_2 \in \mathcal{M}(X)$, 已知 $\nu_1 + \nu_2$ 和 $c\nu_1$ 都属于 $\mathcal{M}(X)$, 并且
$$
I_{c\nu_1}(f) = c I_{\nu_1}(f), \quad I_{\nu_1 + \nu_2}(f) = I_{\nu_1}(f) + I_{\nu_2}(f), \quad \forall f \in C_0(X).
$$
当 $f = \mathbf{1}_A$ 是指示函数时, 上面两式可以直接验证 (化成有限有号测度的等式). 注意到 $C_0(X)$ 可以视为 $L^1(\|c\nu_1\|)$ 或 $L^1(\|\nu_1 + \nu_2\|)$ 的子空间, 利用典型方法可得上式对所有 $f \in C_0(X)$ 成立.

由 $\|I_\nu\|_{\mathcal{L}} \le \|\nu\|_{\mathrm{TV}}$ 知 $\Phi$ 连续. 我们再证明 $\Phi$ 是满射, 任取 $\phi \in (C_0(X))^*$, 根据引理存在分解 $\phi = \phi^+ - \phi^-$, 而 $\phi^\pm$ 都是 $C_0(X)$ 上的有界正线性泛函. 利用定理 3.35 和本节一开始的讨论, 存在 Radon 测度 $\mu_1$ 和 $\mu_2$, 使得
$$
\phi^+ = I_{\mu_1}, \quad \phi^- = I_{\mu_2}, \quad \text{从而} \quad \phi = I_{\mu_1} - I_{\mu_2} = I_{\mu_1 - \mu_2}.
$$
令 $\nu = \mu_1 - \mu_2$, 根据命题 3.37, $\nu \in \mathcal{M}(X)$, 从而 $\phi = I_\nu$, 证明了 $\Phi$ 是双射, 从而是线性同构.

我们最后再证明 $\|I_\nu\|_{\mathrm{TV}} \ge \|\nu\|_{\mathrm{TV}}$, 对所有的 $\nu \in \mathcal{M}(X)$ 成立. 结合第一步就证明 $\Phi$ 是等距同构, 特别的是双射.

任取 $\nu \in \mathcal{M}(X)$, 令 $\rho = \|\nu\|$, 则 $\nu \ll \rho$. 令 $h = \frac{d\nu}{d\rho}$, 则 $h \in L^1(\rho)$, 并且 $|h| = 1$, $\rho$-a.e. 这是因为, 如果 $\mu$ 是有限测度使得 $\rho \ll \mu$ 从而 $\nu \ll \mu$, 则如果 $f = \frac{d\nu}{d\mu}$, 必有 $|f| = \frac{d\|\nu\|}{d\mu}$. 令 $X^+ \sqcup X^-$ 是 $X$ 关于 $\nu$ 的 Hahn 分解, $\nu^+$ 和 $\nu^-$ 分别是 $\nu$ 的正、负变差. 任取可测集 $E$, 有
$$
\nu^+(E) = \int_{X^+} \mathbf{1}_E f \, d\mu, \quad \nu^-(E) = -\int_{X^-} \mathbf{1}_E f \, d\mu.
$$
从而必有 $f|_{X_+} \ge 0$, $\mu$-a.e., $f|_{X_-} \le 0$, $\mu$-a.e. 从而, 记 $f_\pm$ 分别是 $f$ 的正、负部, 有
$$
\nu^+(E) = \int_X \mathbf{1}_E f_+ \, d\mu, \quad \nu^-(E) = -\int_X \mathbf{1}_E f_- \, d\mu, \quad \forall E \text{ 可测}.
$$
也就是说 $f_+ = \frac{d\nu^+}{d\mu}$, $f_- = \frac{d\nu^-}{d\mu}$, $\mu$-a.e., 以及 $\frac{d\|\nu\|}{d\mu} = |f|$, $\mu$-a.e. 在这些讨论中取 $\mu = \|\nu\|$, 由 $d\rho/d\rho = 1$, $\rho$-a.e., 得到 $|h| = 1$, $\rho$-a.e. 得到
$$
\|\mu\|_{\mathrm{TV}} = \int |h| \, d\rho = \int h \mathrm{sgn}(h) \, d\rho = \int \mathrm{sgn}(h) \, d\nu.
$$
注意到 $\rho$ 是有限 Radon 测度, 从而 $g = \mathrm{sgn}(h)$ 属于 $L^1$, 利用 Lusin 定理, 存在 $f \in C_c(X)$, $\|f\|_{\mathrm{u}} \le 1$(从而 $\|f\|_{\mathrm{u}} = 1$, 由于 $|h| = 1$ 几乎处处成立), $\rho(\{f \ne \mathrm{sgn}(h)\}) < \varepsilon$. 由此得到
$$
|I_\nu(f) - \|\mu\|_{\mathrm{TV}}| = \left| \int f - \mathrm{sgn}(h) \, d\nu \right| \le 2\rho(\{f \ne \mathrm{sgn}(h)\}) < 2\varepsilon.
$$
由此得到 $\|I_\nu\|_{\mathcal{L}} \ge \|\mu\|_{\mathrm{TV}} - 2\varepsilon$, 从而 $\|I_\nu\|_{\mathcal{L}} \ge \|\mu\|_{\mathrm{TV}}$, 完成证明! $\square$

**注记.** 我们将定理 3.35 以及定理 3.38 都称为 *Riesz 表示定理*, 但实际上这是许多著名学者的贡献. *Riesz* 主要对 $\mathbb{R}$ 上紧区间 $[a,b]$ 刻画了 $C([a,b])$ 的对偶空间, 并且他是用 *Riemann-Stieltjes* 积分来刻画的不用到 *Radon* 测度甚至不用到测度论. *Radon* 将这样的表示推广到 $\mathbb{R}^d$ 中紧集 $K$ 上 $C(K)$ 对偶的刻画; *Banach* 将表示定理推广到紧度量空间上; *Kakutani* 将结果推广到紧 Hausdorff 空间上. 注意, 对于紧 Hausdorff 空间, $C(X) = C_c(X)$. 因此定理 3.38 给出了紧 Hausdorff 空间上, $(C(X))^* \simeq \mathcal{M}(X)$.

对于非紧空间, $C(X)$ 中的函数可以无界, 因此我们只能对 Banach 空间 $(C_b(X), \|\cdot\|_{\mathrm{u}})$, 其子 Banach 空间 $(C_0(X), \|\cdot\|_{\mathrm{u}})$, 以及非完备子空间 $C_c(X)$ 进行讨论. *Markov* 最先给出了 $C_b$ 上正线性泛函的刻画, 是通过关于满足一些正则性的有限容度 (容度区别于测度, 只满足有限可加性) 的积分来刻画的. 这与 $L^\infty(X)$ 的对偶的刻画类似; 更一般的, $C_b(X)$ 的对偶空间则由关于正则有号容度的积分刻画. 见 Folland 第七章末尾给出的一些参考文献.


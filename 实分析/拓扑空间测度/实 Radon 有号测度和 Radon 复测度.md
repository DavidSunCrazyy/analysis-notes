### 3.7.1 实 Radon 符号（有号）测度和 Radon 复测度

先考虑取实值的有号测度，也就是满足 $\nu(\varnothing) = 0$ 以及[[可数可加性]]的 $\nu(\mathscr{B}) \subset \mathbb{R}$ 的 $(X,\mathscr{B})$ 上的集函数。由我们前面的定义，我们称 $\nu$ 是一个 **Radon 有号测度** 如果其全变差 $\|\nu\|$ 是一个 [[Radon 测度]]。注意到，由于 $\nu(\mathscr{B}) \subset \mathbb{R}$, $\|\nu\|$ 是一个有限测度，i.e., $\|\nu\|(X) < \infty$. 确实，考虑 $X$ 关于 $\nu$ 的 Hahn 分解 $X = X^+ \sqcup X^-$, 如果 $\|\nu\|(X) = \infty$, 则 $\nu(X^+) = \infty$ 或 $\nu^-(X^-) = \infty$, 与 $\nu(\mathscr{B}) \in \mathbb{R}$ 矛盾！

我们记 $\mathcal{M}(X)$ (或为了强调取实值，记为 $\mathcal{M}(X;\mathbb{R})$) 为 $X$ 上实 Radon 有号测度的全体。我们给它一些刻画。

**命题 3.37 (实 Radon 有号测度)**. 关于 $\mathcal{M}(X)$, 如下性质成立：

(1) 一个 Radon 测度 $\mu$ 属于 $\mathcal{M}(X)$ 当且仅当 $\mu(X) < \infty$.

(2) 如果 $\mu_1, \mu_2$ 是有限 Radon 测度 (即 $\mu_1, \mu_2 \in \mathcal{M}(X)$), 则 $\mu_1 + \mu_2$ 以及 $\mu_1 - \mu_2$ 都属于 $\mathcal{M}(X)$.

(3) 一个有号测度 $\nu$ 是 Radon 有号测度，当且仅当 $\nu$ 是两个有限 Radon 测度之差。

(4) $\mathcal{M}(X)$ 是一个实线性空间，并且 $\|\nu\|_{\mathrm{TV}} := \|\nu\|(X)$ 是 $\mathcal{M}(X)$ 上的一个范数。称为 **全变分 (total variation) 范数**

**证明**: (1) 是显然的，因为 $\|\mu\| = \mu$.

(2) 的证明: 记 $\nu = \mu_1 - \mu_2$, $\rho = \mu_1 + \mu_2$. 则 $\nu$ 是一个有号测度, $\rho$ 是一个有限测度, 显然有 $\|\nu\| \le \rho$. 我们先来说明 $\rho$ 是一个正则 Radon 测度。注意到：**有限 Borel 测度 $\rho$ 为正则 Radon 测度的等价刻画是对任意的 $E \in \mathscr{B}$, 对任意的 $\varepsilon > 0$, 存在开集 $G$ 和紧集 $K$ 使得 $K \subset E \subset G$ 并且 $\rho(G \setminus K) < \varepsilon$**. 由于 $\mu_1, \mu_2$ 均为正则 Radon 测度 (在 $\mathscr{B}$ 上内正则是因为 $\mu_i$ 有限)，因此存在 $G_i$ 开, $K_i$ 紧, $i=1,2$, 使得 $K_i \subset E \subset G_i$ 且 $\mu_i(G_i \setminus K_i) < \varepsilon/2$. 令 $K = K_1 \cup K_2$, $G = G_1 \cap G_2$, 则仍有 $K$ 紧 $G$ 开, $K \subset E \subset G$, 并且

$$
\rho(G \setminus K) = \mu_1(G \setminus K) + \mu_2(G \setminus K) \le \mu_1(G_1 \setminus K_1) + \mu_2(G_2 \setminus K_2) < \varepsilon.
$$

这就验证了 $\rho$ 是正则有限的 Radon 测度。对 $\nu$, 其全变差 $\|\nu\|$ 是有限 Borel 测度，其正则性由 $\|\nu\| \le \rho$ 直接得到！

(3) 的证明: 充分性已在 (2) 中证明。验证必要性，对 $\nu$ 进行 Jordan 分解 $\nu = \nu^+ - \nu^-$. 已知 $\|\nu\| = \nu^+ + \nu^-$ 是正则 Radon 测度，而 $\nu^+$ 是 Borel 测度且 $\nu^+ \le \|\nu\|$, 由 (2) 中证明知 $\nu^+$ 是有限且正则的 Radon 测度，同理 $\nu^-$ 也是有限且正则的 Radon 测度。

(4) 的证明: 为验证 $\mathcal{M}(X)$ 是一个实线性空间，只需验证对任意的 $\nu_1, \nu_2 \in \mathcal{M}(X)$, 和任意的 $c \in \mathbb{R}$, $c\nu_1 \in \mathcal{M}(X)$, $\nu_1 + \nu_2 \in \mathcal{M}(X)$. 对第一点，我们验证过 $c\nu_1$ 仍为实有号测度，并且 $\|c\nu_1\| = |c|\|\nu_1\|$, 从而 $c\nu_1$ 的全变差为有限 Radon 测度，故 $c\nu_1 \in \mathcal{M}(X)$. 对第二点，

$$
\nu_1 + \nu_2 = (\nu_1^+ + \nu_2^+) - (\nu_1^- + \nu_2^-).
$$

其中，$\nu_i^+$ 和 $\nu_i^-$ 分别是 $\nu_i$ 的正、负变差。由 (2) 和 (3) 知 $\nu_1 + \nu_2 \in \mathcal{M}(X)$.

**验证 $\|\cdot\|_{\mathrm{TV}}$ 是范数**. 对 $\nu \in \mathcal{M}(X)$, 显然 $\|\nu\|_{\mathrm{TV}} \ge 0$, 并且若 $\|\nu\|_{\mathrm{TV}} = 0$, 即 $\|\nu\|(X) = 0$, 则 $\nu^\pm$ 都是恒零测度，从而 $\nu$ 是恒零测度，也就是 $\mathcal{M}(X)$ 中的零元素。对任意的 $c \in \mathbb{R}$, 我们有 $\|c\nu\| = |c|\|\nu\|$, 从而 $\|c\nu\|_{\mathrm{TV}} = |c|\|\nu\|_{\mathrm{TV}}$, 正齐次性成立。最后，如果 $\nu_1, \nu_2 \in \mathcal{M}(X)$, 我们验证过，作为关于测度的不等式，有

$$
\|\nu_1 + \nu_2\| \le \|\nu_1\| + \|\nu_2\|.
$$

由此即得 $\|\nu_1 + \nu_2\|_{\mathrm{TV}} \le \|\nu_1\|_{\mathrm{TV}} + \|\nu_2\|_{\mathrm{TV}}$. $\square$

一个自然的问题是，$(\mathcal{M}(X), \|\cdot\|_{\mathrm{TV}})$ 是不是一个 Banach 空间？答案是肯定的。直接证明留作练习，我们接下来对 $C_0(X)^*$ 的刻画将给出一个间接的证明。

**注记**. 我们还可以考虑复 Radon 有号测度，也就是满足 $\nu(\varnothing) = 0$ 以及可数可加性的 $\nu(\mathscr{B}) \subset \mathbb{C}$ 的 $(X,\mathscr{B})$ 上的集函数。此时，$\nu$ 形如 $\nu_{\mathrm{r}} + \sqrt{-1}\nu_{\mathrm{i}}$, 其中 $\sqrt{-1}$ 是虚数单位, $\nu_{\mathrm{r}}, \nu_{\mathrm{i}}$ 是实 Radon 有号测度。此时需要先说明清楚复测度的全变差，这一般由复测度 $\nu$ 关于一个测度 $\mu$ 的 [[Radon-Nikodym 导数]]来刻画：总可取 $\mu = \|\nu_{\mathrm{r}}\| + \|\nu_{\mathrm{i}}\|$, 并注意到这是一个有限测度，且 $\nu \ll \mu$(仍是 $\mu(E) = 0$ 推出 $|\nu|(E) = 0$ 也就是 $|\nu_{\mathrm{r}}|(E) = |\nu_{\mathrm{i}}|(E) = 0$.)，从而

$$
f = \frac{d\nu}{d\mu} = \frac{d\nu_{\mathrm{r}}}{d\mu} + \sqrt{-1}\frac{d\nu_{\mathrm{i}}}{d\mu} \in L^1(\mu).
$$

可以将 $\nu$ 的全变差 $\|\nu\|$ 定义为测度 $\|\nu\|(A) = \int_A |f| d\mu$. 值的注意的是，这样的定义实际上不依赖 $\mu$ 的选取，也就是说对其他满足 $\nu \ll \mu'$ 的有限测度 $\mu'$, 以及 $R$-$N$ 导数 $f' = \frac{d\nu}{d\mu'}$, 可以验证 $\int_A |f'| d\mu' = \int_A |f| d\mu$. 具体参见 Folland 第 3.3 节。
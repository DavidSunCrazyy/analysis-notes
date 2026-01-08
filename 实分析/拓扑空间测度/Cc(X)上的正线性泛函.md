### 3.6.2 $C_c(X)$ 上的正线性泛函

$C_c(X)$ 指 LCH 空间 $X$ 上的连续紧支函数的全体，它是 $C_b(X)$ 的子空间（一般不是完备的，它在 $(C_b(X), \|\cdot\|_u)$ 下的闭包记为 $C_0(X)$）。我们称 $C_c(X)$ 上的一个线性泛函 $\phi$ 为一个**正线性泛函** (positive linear functional)，如果 $\phi(f) \ge 0$ 对所有非负 ($f \ge 0$) 的 $f \in C_c(X)$ 成立。另外，我们在本节只考虑取实值的函数以及取实值的线性泛函。

一个值得注意的事情上，虽然正线性泛函的定义没有直接提出对 $\phi$ 的连续性的要求，一个正线性泛函有如下“连续性”。

**命题 3.34.** 如果 $\phi$ 是 $C_c(X)$ 上的正线性泛函，则：对任意的紧集 $K \subset X$，存在常数 $C_K < \infty$ 使得
$$
|\phi(f)| \le C_K \|f\|_u, \quad \forall f \in C_c(X) \text{ 并且 } \mathrm{supp} f \subset K.
$$

**证明:** 证明是直接的：

- 正线性泛函有单调性。如果 $f, g \in C_c(X)$ 并且 $f \le g$，则 $g - f \in C_c(X)$ 并且是非负函数，从而 $\phi(g - f) \ge 0$，即 $\phi(g) \ge \phi(f)$。
- 固定紧集 $K \subset X$，如果 $f \in C_c(X)$ 且直接包在 $K$ 中，则 $-\|f\|_u \le f \le \|f\|_u$ 在 $K$ 上成立，构造 Urysohn 函数 $h \in C_c(X; [0,1])$ 使得 $h = 1$ 在 $K$ 上成立，则 $-\|f\|_u h \le f \le \|f\|_u h$，从而
  $$
  -\phi(h)\|f\|_u \le \phi(f) \le \phi(h)\|f\|_u.
  $$
  从而 $C_K = \phi(h)$ 满足条件。$\square$

对于 LCH 空间 $X$ 上的 Borel 测度 $\mu$，考虑关于 $\mu$ 的积分定义的算子：
$$
I_\mu(f) := \int_X f \, d\mu.
$$
显然这是一个从 $L^1(\mu; \mathbb{R})$ 到 $\mathbb{R}$ 的线性泛函。$C_c(X)$ 可以视为 $L^1(\mu)$ 的子空间，从而 $I_\mu$ 也是 $C_c(X)$ 上的线性泛函，并且显然是一个正线性泛函。

我们在本节的任务是证明：$C_c(X)$ 上的正线性泛函总是形如 $I_\mu$ 这样的算子，并且如果我们还要求 $\mu$ 是 Radon 测度（也就是加上一些正则性的要求），则 $\mu$ 是可以唯一确定的。这就是关于 $C_c(X)$ 上的正线性泛函的 Riesz 表示定理。在叙述中我们引入如下记号：对 $X$ 中的开集 $G$，和函数 $f \in C_c(X)$，我们用 $f \prec G$ 代表 $0 \le f \le 1$ 并且 $\mathrm{supp} f \subset G$。注意这比 $0 \le f \le \mathbf{1}_G$ 的要求更高！后者只给出 $\mathrm{supp} f \subset \overline{G}$。

---

**定理 3.35 ($C_c(X)$ 上正线性泛函的 Riesz 表示定理).** 假设 $\phi$ 是 $C_c(X)$ 上的一个正线性泛函，则存在唯一的 Radon 测度 $\mu$，使得
$$
\phi(f) = I_\mu(f) = \int_X f \, d\mu, \quad \forall f \in C_c(X).
$$
并且，$\mu$ 满足：

对所有的开集 $G$，
$$
\mu(G) = \sup\{\phi(f) : f \in C_c(X), \text{ 且 } f \prec G\} \tag{3.23}
$$
以及

对所有的紧集 $K$，
$$
\mu(K) = \inf\{\phi(f) : f \in C_c(X), \text{ 且 } f \ge \mathbf{1}_K\}. \tag{3.24}
$$

---

### 3.6.3 定理 3.35 的证明

我们将证明分成若干步骤进行。在开始前先来看满足条件的 Radon 测度的唯一性。假设 $\phi(f) = I_\mu(f)$ 并且 $\mu$ 是 Radon 测度。为此，我们验证 (3.23)。任取开集 $G$，令 $\alpha := \sup\{\phi(f) : C_c(X) \ni f \prec G\}$。如果 $f \in C_c(X)$ 满足 $f \prec G$，则 $\phi(f) = I_\mu(f) \le I_\mu(\mathbf{1}_G) = \mu(G)$，从而 $\mu(G) \ge \alpha$。反过来，已知 $\mu$ 是 Radon 测度，从而开集 $G$ 是内正则的。对任意的 $\gamma < \mu(G)$，存在 $K$ 紧且 $K \subset G$，使得 $\mu(K) > \gamma$。构造 Urysohn 函数 $h \in C_c(X, [0,1])$，$h|_K \equiv 1$ 且 $h$ 支在 $G$ 中，则 $h \prec G$。我们验证 $\phi(h) = I_\mu(h) \ge I_\mu(\mathbf{1}_K) = \mu(K)$，从而 $\phi(h) > \gamma$。因此 $\alpha = \mu(G)$。

这就证明了 (3.23)，从而给出了 $\mu$ 在所有开集上的值。而 Radon 测度要求所有 Borel 集都有外正则性，从而 $\mu$ 在所有 Borel 集上都确定了。这就证明了满足 $\phi = I_\mu$ 的 Radon 测度 $\mu$ 的唯一性。

上面唯一性的证明也告诉我们，(3.23) 给出了 $\mu$ 在开集上的构造。因此，给定 $C_c(X)$ 上的正线性泛函，我们依据 (3.23) 对所有开集 $U$ 定义 $\mu(U)$。对所有 $E \subset X$，定义
$$
\mu^*(E) = \inf\{\mu(U) : U \text{ 开，且 } E \subset U\}. \tag{3.25}
$$
(注意，这里 $\mu^*$ 只是一个记号，但我们马上证明 $\mu^*$ 确实是一个外测度。) 我们的思路是：

- 先证明 $\mu^*$ 是 $X$ 上的外测度，从而利用 Carathéodory 准则可选出一个完备的测度空间 $(X, \mathcal{F}_{\mu^*}, \mu^*|_{\mathcal{F}_{\mu^*}})$，其中
  $$
  \mathcal{F}_{\mu^*} = \{D \subset X : \forall E \subset X, \mu^*(E) = \mu^*(E \cap D) + \mu^*(E \setminus D)\}.
  $$

- 证明拓扑集合系 $\mathcal{O}$ 包含在 $\mathcal{F}$ 中。从而 $(X, \mathcal{B}, \mu^*|_{\mathcal{B}})$ 是一个 Borel 测度空间。$\mu$ 的外正则性由 (3.25) 自然成立。

- 验证 (3.24) 以及 $\mu := \mu^*|_{\mathcal{B}}$ 在开集上的内正则性。并 $\phi = I_\mu$，从而完成证明。

**第一步，我们先证明 $\mu^*$ 是外测度，并且 $\mu = \mu^*$ 对开集成立。**

先证明 $\mu(G) = \mu^*(G)$ 对所有的开集成立。根据 $\mu^*$ 定义，首先由于 $G \subset G$，有 $\mu^*(G) \le \mu(G)$。根据开集上 $\mu$ 的定义 (3.23)，$\mu$ 在开集上也有单调性（因为如果 $f \prec U$ 而 $U \subset V$，则 $f \prec V$），从而对任意包含 $G$ 的开集 $U$，有 $\mu(G) \le \mu(U)$，从而根据定义 (3.25) 得到 $\mu^*(G) \ge \mu(G)$。特别的，对于空集 $\varnothing$，$f \prec \varnothing$ 意味着 $f=0$，从而 $\mu(\varnothing)=0$，进而 $\mu^*(\varnothing)=0$。

为完成 $\mu^*$ 是外测度的证明，注意到定义 (3.25) 显然给出 $\mu^*$ 的单调性：$E \subset F$，则 $\mu^*(E) \le \mu^*(F)$，我们仅还需验证它的[[可数次可加性]]。为此，先验证
$$
\mu^*\left(\bigcup_{j=1}^\infty V_j\right) \le \sum_{j=1}^\infty \mu^*(V_j), \quad \forall \{V_j\}_{j=1}^\infty \subset \mathcal{O}.
$$
由于 $\mu = \mu^*$ 在 $\mathcal{O}$ 上成立，上式中的 $\mu^*$ 可换成 $\mu$。记 $V = \bigcup_{j=1}^\infty V_j$，它仍为开集。任取 $h \in C_c(X)$ 并且 $h \prec V$，记 $K = \mathrm{supp}\, h$，$K$ 是开集且 $K \subset V$，从而 $\{V_j\}_{j=1}^\infty$ 是 $K$ 的一个开覆盖，根据 $K$ 的紧性可取有限子覆盖，重排并滥用记号仍记有限子覆盖是 $\{V_j\}_{j=1}^N$，$N \in \mathbb{N}^*$。利用[[单位分解]]，我们可以构造 $f_j \in C_c(X; [0,1])$，$j = 1, \dots, N$，使得 $\mathrm{supp}\, f_j \subset V_j$，并且 $\sum_j f_j = 1$ 在 $K$ 上成立。令 $g_j(x) = h(x)f_j(x)$，则 $g_j \prec V_j$。并且 $g := \sum_{j=1}^N g_j \in C_c(X)$，$g \ge h$。故：
$$
\phi(h) \le \phi(g) = \sum_{j=1}^N \phi(g_j) \le \sum_{j=1}^N \mu(V_j) \le \sum_{j=1}^\infty \mu(V_j).
$$
根据定义 (3.23)，$\mu(V) \le \sum_{j=1}^\infty \mu(V_j)$。更一般的，对于 $E \in \mathcal{B}$，而 $E \subset \bigcup_{j=1}^\infty E_j$，$E_j \in \mathcal{B}$。为验证[[可数次可加性]]，先假设 $\sum_{j=1}^\infty \mu^*(E_j) < \infty$，从而对任意的 $\varepsilon > 0$，对每个 $j$，可先取开集 $V_j$ 使得 $E_j \subset V_j$，且 $\mu(V_j) \le \mu^*(E_j) + \varepsilon 2^{-j-2}$。显然 $E \subset \bigcup_j V_j$，从而
$$
\mu^*(E) \le \mu\left(\bigcup_j V_j\right) \le \sum_{j=1}^\infty \mu(V_j) \le \sum_{j=1}^\infty \left(\varepsilon 2^{-j-2} + \mu^*(E_j)\right) \le \varepsilon + \sum_{j=1}^\infty \mu^*(E_j).
$$
由于 $\varepsilon > 0$ 任意，[[可数次可加性]]得证。

**第二步，利用 Carathéodory 准则构造 Borel 测度，并验证[[正则性]]。**

由于 (3.25) 定义的 $\mu^*$ 是 $X$ 上的外测度，利用 Carathéodory 准则，我们令 $\mathcal{F}$ 是满足
$$
\mu^*(E) \ge \mu^*(E \cap D) + \mu^*(E \setminus D), \quad \forall E \in \mathcal{P}(X) \text{ 且 } \mu^*(E) < \infty \tag{3.26}
$$
的集合 $D$ 所构成的集合系。根据定理 1.3，$(X, \mathcal{F}, \mu^*|_{\mathcal{F}})$ 是一个完备的测度空间。

我们证明 $\mathcal{O} \subset \mathcal{F}$。注意，这又直接推出 $\mathcal{B} \subset \mathcal{F}$，从而 $(X, \mathcal{B}, \mu^*|_{\mathcal{B}})$ 是一个 Borel 测度空间。进而由 (3.25) 知 $\mu^*$ 还是外正则的。为此任取开集 $D$，我们只需证明 (3.26) 中的不等式对满足 $\mu(G) < \infty$ 的开集 $G$ 成立。确实，对一般的满足 $\mu^*(E)$，对任意的 $\varepsilon > 0$，取 $G$ 为包含 $E$ 的开集，并且 $\mu(G) \le \mu^*(E) + \varepsilon$，则
$$
\mu^*(E) \ge \mu(G) - \varepsilon \ge \mu(G \cap D) + \mu^*(G \setminus D) - \varepsilon \ge \mu(E \cap D) + \mu^*(E \setminus D) - \varepsilon.
$$
令 $\varepsilon \to 0$ 即可。

固定如上的开集 $D$ 和开集 $G$，且 $\mu(G) < \infty$。则 $G \cap D$ 仍为开集。对任意连续紧支函数 $f \prec G \cap D$，则 $K = \mathrm{supp}\, f$ 是 $G \cap D$ 中的紧集，$G \setminus K$ 是包含 $G \setminus D$ 的开集。对任意连续紧支函数 $g \prec G \setminus K$，有
$$
\mathrm{supp}\, f \cap \mathrm{supp}\, g = \varnothing, \text{ 从而 } f + g \in C_c(X), f + g \prec G.
$$

由此得到
$$
\mu(G) \ge \phi(f + g) = \phi(f) + \phi(g).
$$
固定 $f$，从而固定了 $K$ 后，先在上式中在 $\{g : g \prec G \setminus K\}$ 取 $\sup$，得到
$$
\mu(G) \ge \phi(f) + \mu(G \setminus K) \ge \phi(f) + \mu^*(G \setminus D).
$$
这里第二个不等号是由于 $G \setminus K$ 包含 $G \setminus D$。再对上式在 $\{f : f \prec G \cap D\}$ 中取 $\sup$，得到
$$
\mu(G) \ge \mu(G \cap D) + \mu^*(G \setminus D).
$$
这就证明了 $\mathcal{O} \subset \mathcal{F}$。

**第三步，证明 (3.24) 以及 $\mu$ 在开集上的内正则性。** 以下记 $\mu^*|_{\mathcal{B}}$ 仍为 $\mu$。我们已经验证 $\mu$ 是 Borel 测度，有外正则性。此步完成后，$\mu$ 在紧集上有界，在所有 Borel 集上外正则，在开集上内正则，从而我们就验证了 $\mu$ 是一个 Radon 测度。任取紧集 $K$，记 $\beta = \inf\{\phi(f) : f \in C_c, f \ge \mathbf{1}_K\}$。一方面，任取包含 $K$ 的开集 $G$，则可构造 Urysohn 函数 $h \in C_c(X; [0,1])$，$h = 1$ 在 $K$ 上成立，$h \prec G$。则 $\beta \le \phi(h) \le \mu(G)$。从而 $\beta \le \mu(K)$。根据定义 (3.25)，$\mu(K) = \inf\{\mu(G) : G \text{ 开，且 } K \subset G\}$。故 $\beta \le \mu(K)$。反过来，任取 $f \in C_c(X)$ 并且 $f \ge \mathbf{1}_K$。对任意的 $\varepsilon > 0$，考虑开集 $V_\varepsilon = \{f > 1 - \varepsilon\}$ ($V_\varepsilon$ 开，因为 $f$ 连续)。有 $K \subset V_\varepsilon$。对任意的 $g \in C_c(X)$ 且 $g \prec V_\varepsilon$，有 $(1 - \varepsilon)^{-1} f \ge g$。从而 $\phi(f) \ge (1 - \varepsilon)\phi(g)$。取该式关于 $g$ 的上确界得到 $\phi(f) \ge (1 - \varepsilon)\mu(V_\varepsilon) \ge (1 - \varepsilon)\mu(K)$。令 $\varepsilon \to 0$ 得到 $\mu(K) \le \phi(f)$，由 $f$ 的任意性得到 $\mu(K) \le \beta$。这就证明了 (3.24)。

为了证明任意开集 $G$ 关于 $\mu$ 都是内正则的，任取 $\gamma < \mu(G)$，则存在 $f \in C_c(X)$，$f \prec G$，使得 $\phi(f) > \gamma$。令 $K = \mathrm{supp}\, f$。对任意的 $g \in C_c(X)$ 且 $g \ge \mathbf{1}_K$，有 $g \ge f$。从而 $\phi(g) \ge \phi(f) > \gamma$。因此根据 (3.24) 得到 $\mu(K) > \gamma$。由此得到 $\sup\{\mu(K) : K \text{ 紧，且 } K \subset G\} \ge \mu(G)$，从而等式成立。

**第四步，证明 $\phi = I_\mu$，其中 $I_\mu(f) = \int f \, d\mu$，从而完成证明。** 为此，我们只需对 $f \in C_c(X, [0,1])$ 验证 $\phi(f) = I_\mu(f)$。对更一般的 $f$，不妨假设 $\|f\|_u > 0$，我们将 $f$ 写成 $f = f_+ - f_-$，则 $\|f\|_u^{-1} f_\pm \in C_c(X, [0,1])$，从而有
$$
\|f\|_u^{-1} \phi(f_\pm) = \|f\|_u^{-1} I_\mu(f_\pm).
$$
利用 $I_\mu$ 和 $\phi$ 的线性得到 $\phi(f) = I_\mu(f)$。

取定 $N \in \mathbb{N}^*$，我们对 $f$ 进行水平方向的划分。对每个 $j = 1, \dots, N$。令 $K_j = \{x \in X : f(x) \le \frac{j}{N}\}$，令 $K_0 = \mathrm{supp}\, f$。则 $K_0, K_j$ 都是紧集。对每个 $j = 1, \dots, N$，令
$$
f_j(x) = \min\left\{ \max\left\{0, f(x) - \frac{j-1}{N}\right\}, \frac{1}{N} \right\}.
$$
也就是说，对每个 $j = 1, \dots, N$，定义
$$
f_j(x) =
\begin{cases}
0, & x \notin X_{j-1}, \\
f(x) - \frac{j-1}{N}, & x \in X_{j-1} \setminus X_j, \\
\frac{1}{N}, & x \in \frac{1}{N}.
\end{cases}
$$
则每个 $f_j$ 满足 $f_j \in C_c(X)$，并且 $N^{-1} \mathbf{1}_{K_j} \le f_j \le N^{-1} \mathbf{1}_{K_{j-1}}$。利用 $I_\mu$ 的单调性得到 (并注意到 $I_\mu$ 可作用在任何 $g \in L^1(\mu)$ 上)
$$
\frac{1}{N} \mu(K_j) \le \int_X f_j \, d\mu \le \frac{1}{N} \mu(K_{j-1}).
$$
另外，对任意的包含 $K_{j-1}$ 的开集 $V$，$f_j$ 的支集包在 $K_{j-1}$ 中，从而 $N f_j \prec V$。故 $\phi(f_j) \le N^{-1} \mu(V)$。根据外正则性（第二个不等式成立）和 (3.24)（注意到如果 $C_c(X) \ni h \ge \mathbf{1}_{K_j}$ 则 $\phi(h) \ge \mu(K_j)$）
$$
\frac{1}{N} \mu(K_j) \le \phi(f) \le \frac{1}{N} \mu(K_{j-1}).
$$
注意到 $f = \sum_{j=1}^N f_j$，在前面得到关于 $\int_X f_j \, d\mu$ 和 $\phi(f)$ 的估计中对 $j$ 求和，得到
$$
\frac{1}{N} \sum_{\ell=1}^N \mu(K_\ell) \le \int_X f \, d\mu \le \frac{1}{N} \sum_{\ell=0}^{N-1} \mu(K_\ell)
$$
以及
$$
\frac{1}{N} \sum_{\ell=1}^N \mu(K_\ell) \le \phi(f) \le \frac{1}{N} \sum_{\ell=0}^{N-1} \mu(K_\ell).
$$
两式相减得到
$$
|\phi(f) - I_\mu(f)| \le \frac{\mu(K_0) - \mu(K_N)}{N} \le \frac{\mu(\mathrm{supp}\, f)}{N}.
$$
令 $N \to \infty$ 得到 $\phi(f) = I_\mu(f)$，完成证明。$\square$

**注记.** 我们在证明过程中，对 $C_c(X)$ 上的正线性泛函 $\phi$，我们实际上确立了一个完备的测度空间 $(X, \mathcal{F}, \mu^*)$，它比 $(X, \mathcal{B}, \mu)$ 大，并且实际上是后者的完备化（测度空间的完备化）。确实，我们可以验证前面定义的 $\mu^*$ 实际上是 $(\mathcal{B}, \mu)$（作为半环上测度）诱导的外测度。也即是验证
$$
\mu^*(E) = \inf\left\{ \sum_{j=1}^\infty \mu(E_j) : E \subset \bigcup_j E_j, E_j \in \mathcal{B} \right\}.
$$
留作练习。

**命题 3.36.** 假设 $X$ 是 LCH 空间，并且 $X$ 上所有开集都是 $\sigma$-紧的（一个特例是：$X$ 是第二可数的）。如果 $\mu$ 是 $X$ 上的一个 Borel 测度并且每个紧集的测度都有限，那么 $\mu$ 是 $X$ 上的一个正则的 Radon 测度。

**证明:** 给定满足条件的 $\mu$，由于 $\mu(K) < \infty$ 对所有紧集 $K$ 成立，$I_\mu(f) := \int_X f \, d\mu$ 定义了 $C_c(X)$ 上的一个线性泛函（确实 $|I_\mu(f)| \le \mu(\mathrm{supp}\, f) \|f\|_u$。并且显然是正线性泛函。利用 Riesz 表示定理，存在 $X$ 上的 Radon 测度 $\nu$ 使得 $I_\mu(f) = I_\nu(f)$ 对所有 $f \in C_c(X)$ 成立，并且 $\nu$ 满足 (3.24) 和 (3.23)。

对于任何开集 $U$，它是 $\sigma$-紧的，从而存在紧集序列 $K_j$ 单调递增且 $U = \bigcup_{j=1}^\infty K_j$。对每个 $j$，构造 Urysohn 函数 $f_j \prec U$ 并且 $f_j = 1$ 在 $K_j$ 上成立。则可验证 $f_j(x) \to \mathbf{1}_U(x)$ 逐点成立。确实，

如果 $x \notin U$，则 $f_j(x) = 0$ 对所有 $j$ 成立；如果 $x \in U$，则存在 $N \in \mathbb{N}^*$, $\ell \ge N$ 推出 $x \in K_\ell$ (由 $U = \cup_j K_j$ 以及 $K_j$ 递增)，从而 $f_\ell(x) = 1$。对每个 $j$，有
$$
\int_X f_j \, d\mu = \int_X f_j \, d\nu.
$$
如果 $\nu(U) < \infty$，则由 DCT 得到右端在 $j \to \infty$ 时的极限为 $\nu(U)$。由 Fatou 引理得到 $\mu(U) \le \liminf_{j\to\infty} \int_X f_j \, d\mu = \nu(U) < \infty$。从而再由 DCT 得到
$$
\mu(U) = \lim_{j\to\infty} \int_X f_j \, d\mu = \lim_{j\to\infty} \int_X f_j \, d\nu = \nu(U).
$$
如果 $\nu(U) = \infty$，则 $\nu(K_j) \to \infty$，由于 $f_j \ge \mathbf{1}_{K_j}$，得到
$$
\mu(U) \ge \mu(\mathrm{supp}\, f_j) \ge \int_X f_j \, d\mu = \int_X f_j \, d\nu \ge \nu(K_j), \quad \forall j.
$$
从而 $\mu(U) = \infty$。这就验证了 $\mu$ 和 $\nu$ 在拓扑集合系 $\mathcal{O}$ 上相等。

根据命题 3.30 ($X$ 是 $\sigma$-紧的，从而 $\nu$ 是 $\sigma$-有限的)，$\nu$ 是正则 Radon 测度。因此，对任意的 $E \in \mathcal{B}_X$，对任意的 $\varepsilon > 0$，存在开集 $G$ 和闭集 $F$ 使得 $F \subset E \subset G$，且 $\nu(G \setminus F) < \varepsilon$。由于 $G \setminus F$ 是开集，得到 $\mu(G \setminus F) < \varepsilon$。这自然就验证了 $\mu$ 的外正则性。由于 $X$ 是 $\sigma$-紧的，存在单调递增的紧集序列 $\{X_n\}$ 使得 $X = \cup_n X_n$。故 $F = \cup_n (F \cap X_n)$，而每个 $F \cap X_n$ 是紧集（紧集的闭子集），也就是说 $F$ 是 $\sigma$-紧的。因此 $\mu(F \cap X_n) \to \mu(F)$，从而对任意的 $\gamma < \mu(E)$，取 $n$ 足够大，我们找到了紧集 $F \cap X_n \subset E$，使得 $\mu(F \cap X_n) > \gamma$。这就验证了 $\mu$ 的内正则性。命题得证。$\square$
在本节中, 我们主要考虑 $(X, \mathcal{O})$ 是一个局部紧的 Hausdorff (LCH) 拓扑空间的情形。但是, 在引入概念和命题时, 我们不特意强调背景空间是 LCH 时, 概念和命题的适用范围更广. 我们记拓扑 $\mathcal{O}$ 作为集合系诱导的 $\sigma$-代数为 $X$ 上的 **Borel $\sigma$-代数**, 记为 $\mathscr{B}_X$ 或者在上下文清晰的情况下记为 $\mathscr{B}$. 称 $E \in \mathscr{B}$ 为一个 Borel 集. 从而 $(X, \mathscr{B})$ 是一个可测空间 (我们省略标出背景中的拓扑 $\mathcal{O}$), 其上的一个测度 $\mu$ 称为一个 **Borel 测度**. 显然, 所有连续函数 $f \in C(X)$ 都是 $(X, \mathscr{B})$-可测函数 (陪域中仍然是 $\mathbb{R}$ 上的 Borel 可测结构)! 注意, 由于我们总考虑 $(X, \mathcal{O})$ 上的 Borel 测度, 因此我们常忽略 $\sigma$-代数 $\mathscr{B}_X$.

**定义 3.11 (正则性).** 假设 $\mu$ 是拓扑空间 $X$ 上的一个 Borel 测度.

(1) 我们称 $E \in \mathscr{B}$ 是**外正则**的 (outer regular), 如果

$$
\mu(E) = \inf\{\mu(G) : G \text{ 为开集且 } E \subset G\}.
$$

我们称 $\mu$ 是外正则的, 如果所有 $E \in \mathscr{B}$ 都是外正则的.

(2) 我们称 $E \in \mathscr{B}$ 是**内正则**的 (inner regular), 如果

$$
\mu(E) = \sup\{\mu(K) : K \text{ 为紧集且 } E \supset K\}.
$$

我们称 $\mu$ 是内正则的, 如果所有 $E \in \mathscr{B}$ 都是内正则的.

我们称 Borel 测度 $\mu$ 是**正则**的, 如果它同时是内、外正则的.

对于 Lebesgue 测度空间 $(\mathbb{R}^d, \mathscr{B}(\mathbb{R}^d), m)$, 我们在第一章证明了, Lebesgue 测度 $m$ 是正则的 Borel 测度. 并且 $m$ 在所有紧集上都有限。一般来说, 正则性的要求过高, 我们退而求其次引入一个概念。

**定义 3.12.** 我们称拓扑空间 $X$ 上的一个 Borel 测度 $\mu$ 是 $X$ 上的一个 **Radon 测度** (Radon measure), 如果 $\mu$ 在所有紧集上有限, 使得所有 Borel 集都外正则而且所有开集都内正则.

**n.b.** 值得强调, 不同参考书中, Radon 测度的定义甚至是正则性的定义都不尽相同, 注意分辨. 我们这里采用 Folland 书中的标准.

类似的, 我们可以定义拓扑空间 $X$ 上的 Borel 符号测度 (有号测度, 即去掉取值非负的限制; 甚至考虑复测度), 以及 Radon 符号测度. 此时, Radon 符号测度指一个 Borel 符号测度 $\nu$ 满足其全变差 $\|\nu\|$ 是 Radon 测度 (确实我们需要通过 $\|\nu\|$ 来判断正则性, 因为此时 $\nu$ 作为符号测度没有单调性, 从而上面关于正则性的判定无法对 $\nu$ 进行).

我们先来研究一些 Radon 测度的性质.

---

**命题 3.28.** 对于拓扑空间 $X$ 上的 Radon 测度 $\mu$, 所有 $\sigma$-有限的 Borel 集都是内正则的.

*证明:* 先考虑测度有限的 Borel 集. 设 $\mu(E) < \infty$, 由于 $E$ 外正则, 对任意的 $\varepsilon > 0$, 存在开集 $G$, $E \subset G$, $\mu(G \setminus E) < \frac{\varepsilon}{4}$, 即

$$
\mu(E) \le \mu(G) < \mu(E) + \frac{\varepsilon}{4}.
$$

由于 $G$ 内正则, 存在 $K$ 为紧集, 使得

$$
K \subset G, \mu(K) \le \mu(G) < \mu(K) + \frac{\varepsilon}{4}.
$$

由于 $G \setminus E$ 仍然是 Borel 集, 从而外正则, 存在开集 $G \setminus E \subset V$ 使得 $\mu(V) \le \mu(G \setminus E) + \frac{\varepsilon}{4}$. 令 $F = K \setminus V$, 则 $F$ 是紧集 (在一般拓扑空间中, 紧集的闭子集仍为紧集) 并且

$$
F \subset K \setminus (G \setminus E) = K \cap E \subset E,
$$
$$
\mu(F) = \mu(K) - \mu(V) \ge \mu(G) - \frac{\varepsilon}{4} - \mu(V) \ge \mu(E) - \frac{\varepsilon}{2}.
$$

这就证明了 $E$ 的内正则性.

再考虑 $\mu(E) = \infty$ 且 $\sigma$-有限. 令 $E_n$ 单调递增, 可测, $\mu(E_n) < \infty$, $E = \cup_{n=1}^\infty E_n$. 则对任意的 $M > 0$, 由于 $\lim_{n \to \infty} \mu(E_n) = \mu(E) = \infty$. 存在 $E_n$ 使得 $\mu(E_n) > M + 2$. 根据第一步, 取 $K$ 为紧集使得 $K \subset E_n$, $\mu(K) > \mu(E_n) - 1$. 则有

$$
K \subset E, \mu(K) > M.
$$

因此, 有 $\mu(E) = \infty = \sup\{\mu(K) : K \text{ 紧且 } K \subset E\}$. $E$ 的内正则性得证.
$\square$

**推论 3.29.** 如果 $\mu$ 是拓扑空间 $X$ 上的一个 Radon 测度, 并且 $\mu$ 还是 $\sigma$-有限的, 那么 $\mu$ 是正则的 Radon 测度。特别的, 如果 $X$ 是 $\sigma$-紧的拓扑空间, 则 $X$ 上的 Radon 测度都是正则 Radon 测度.

与 $\mathbb{R}^d$ 上 Lebesgue 测度类似, 我们还有如下结论。

**命题 3.30.** 假设 $\mu$ 是拓扑空间 $X$ 上的 $\sigma$-有限的 Radon 测度 (例如, $\sigma$-紧的拓扑空间 $X$ 上的 Radon 测度), 则以下成立:

(i) 对任意的 Borel 集 $E$, 对任意的 $\varepsilon > 0$, 存在开集 $G$ 和闭集 $F$ 使得 $F \subset E \subset G$ 并且 $\mu(G \setminus F) < \varepsilon$. (前面还证明了, 对于测度有限的 $E \in \mathscr{B}$, 可以取 $K$ 为紧集.)

(ii) 对任意的 Borel 集 $E$, 存在 $G_\delta$ 集 $A$ 和 $F_\sigma$ 集 $B$ 使得 $B \subset E \subset A$ 并且 $\mu(A \setminus B) = 0$, 特别的 $\mu(A) = \mu(B) = \mu(E)$.

*证明:*

$(i)$ 的证明: 对于一般的 $E \in \mathscr{B}$, 由于 $E$ 关于 $\mu$ 是 $\sigma$-有限的, 令 $E = \sqcup_{j=1}^\infty E_j$ 是一个不交分解, 每个 $E_j \in \mathscr{B}, \mu(E_j) < \infty$. 对每个 $\varepsilon > 0$, 存在 $G_j$ 为开集使得

$$
E_j \subset G_j, \mu(G_j \setminus E_j) < \varepsilon 2^{-j-2}.
$$

令 $G = \cup_j G_j$, 则 $G$ 是开集, $E \subset G$, 并且

$$
\mu(G \setminus E) \le \sum_{j=1}^\infty \mu(G_j \setminus E) \le \sum_{j=1}^\varepsilon \mu(G_j \setminus E_j) < \frac{\varepsilon}{2}.
$$

同理, 对 $E^\complement$, 可以找到开集 $V$, 使得 $E^\complement \subset V$, $\mu(V \setminus E^\complement) = \mu(V \cap E) < \frac{\varepsilon}{2}$. 令 $F = V^\complement$, 则 $F$ 是闭集, $F \subset E$, 并且

$$
\mu(E \setminus F) = \mu(E \cap F^\complement) = \mu(E \cap V) < \frac{\varepsilon}{2}.
$$

进而 $\mu(G \setminus F) = \mu(G \setminus E) + \mu(E \setminus F) < \varepsilon$. 结论 (i) 得证.

$(ii)$ 的证明: 对每个 $n \in \mathbb{N}^*$, 取开集 $G_n$ 和闭集 $F_n$ 使得 $F_n \subset E \subset G_n$, 并且 $\mu(G_n \setminus F_n) < \frac{1}{n}$. 则令 $A = \cap_{n=1}^\infty G_n$, $B = \cup_{n=1}^\infty F_n$, 则 $A \in G_\delta$, $B \in F_\sigma$, $B \subset E \subset A$, 并且 $\mu(B \setminus A) \le \mu(G_n \setminus F_n) < \frac{1}{n}$ 总成立, 从而 $\mu(B \setminus A) = 0$.
$\square$

**n.b.** 在上面的命题中, 对于 $\mu(E) < \infty$, 前面一个命题中已经证明了存在开集 $G$ 和紧集 $K$ 使得 $K \subset E \subset G$ 并且 $\mu(G \setminus K) < \varepsilon$. Hausdorff 空间中的紧集总是闭集. 即便不假设 $X$ 为 Hausdorff 空间, 不难发现 (i) 中的证明同样适用于 $\mu(E) < \infty$ 的情形.

我们再来给一些 Radon 测度的例子。对于紧度量空间, 我们可以验证所有有限的 Borel 测度都是正则的 Radon 测度.

**定理 3.31.** 如果 $X$ 是紧度量空间, $X$ 上任何一个有限 Borel 测度 $\mu$ 都是有限且正则的 Radon 测度.

*证明:* 只需证明 $X$ 上的有限 Borel 测度是 Radon 测度, 正则性是前面的直接结论. 我们的目标是证明, 对任意的 $E \in \mathscr{B}_X$, 对任意的 $\varepsilon > 0$, 都存在开集 $G$ 和紧集 $K$ 使得 $K \subset E \subset G$ 并且 $\mu(G \setminus K) < \varepsilon$. 确实, 这直接推出 $E$ 的内、外正则性.

我们采用测度论中的**典型方法**. 记 $E$ 满足蓝色文字定义的条件为“$E$ 满足条件 R”

$$
\mathscr{F} = \{E \in \mathscr{B}_X : E \text{ 满足条件 R}\}.
$$

我们的目标是证明 $\mathscr{F}$ 是一个 $\sigma$-代数, 并且包含所有开集. 从而 $\mathscr{F} \supset \sigma(\mathcal{O}) = \mathscr{B}_X$ 完成证明。为此我们只需完成以下几个性质的证明。

**性质 1:** 所有开集 $U$ 都属于 $\mathscr{F}$. 注意到 $X$ 是紧集, 从而所有闭集都是紧集. 给定开集 $U$, 则 $U^\complement$ 是闭集, 考虑集合 $F_n := \{d(x, U^\complement) \ge \frac{1}{n}\}, n \in \mathbb{N}^*$, 则 $F_n$ 都是闭集 (也是紧集), $F_n$ 单调递增, $\cup_{n=1}^\infty F_n = U$. 从而 $\mu(U) = \lim_{n \to \infty} \mu(F_n)$. 由于 $\mu(U) < \infty$, 对任意的 $\varepsilon > 0$, 存在 $n \in \mathbb{N}^*$, 使得 $\mu(F_n) > \mu(U) - \varepsilon$. 令 $K = F_n, G = U$, 我们验证了 $U \in \mathscr{F}$.

**性质 2:** 如果 $A \in \mathscr{F}$, 则 $A^\complement \in \mathscr{F}$. 这由开集的补集为闭集, 闭集的补集为开集, 即得。

**性质 3:** 如果序列 $\{A_n\} \subset \mathscr{F}$, 则 $A := \cup_n A_n \in \mathscr{F}$. 我们使用惯用的技巧. 固定 $\varepsilon > 0$, 对每个 $n \in \mathbb{N}^*$, 存在 $G_n$ 为开集, $F_n$ 为紧集 (闭集), 满足

$$
F_n \subset A_n \subset G_n, \quad \mu(G_n \setminus F_n) < \varepsilon 2^{-n-2}.
$$

令 $G = \cup_{n=1}^\infty G_n$, 令 $F = \cup_{n=1}^\infty F_n$, 则 $F \subset A \subset G$, 并且 $\mu(G \setminus A) \le \sum_{j=1}^\infty \mu(G_j \setminus F_j) < \varepsilon$. 注意到 $G$ 是开集, 但 $F$ 不一定是闭集! 但是, 对每个 $N$, $K_N = \cup_{n=1}^N F_n$ 是闭集 (紧集), 并且 $G \setminus K_N$ 单调递减到 $G \setminus F$. 由于 $\mu(G) < \infty$, 由测度的上连续性知当 $N$ 足够大时, 也有 $\mu(G \setminus F_N) < \varepsilon$. 令 $K = F_N$, 我们验证了 $A \in \mathscr{F}$.

命题得证!
$\square$

在 Lebesgue 测度空间 $(\mathbb{R}^d, \mathcal{M}, m)$ 中, 我们有 Littlewood 第三原则, 即 Lusin 定理。对 Radon 测度空间, 我们有类似的结论。

**引理 3.32.** 假设 $X$ 是一个 LCH 空间, 如果 $\mu$ 是其上的一个 Radon 测度, 则: 对所有的 $1 \le p < \infty$, $C_c(X)$ 在 $L^p(\mu)$ 中稠密.

*证明:* 我们知道 $\mathcal{SP} \cap L^p(\mu)$ 在 $L^p(\mu)$ 中稠密, 因此对任意的 $f \in L^p(\mu)$, 对任意的 $\varepsilon > 0$, 存在支集有限的简单函数 $\phi = \sum_{j=1}^N a_j \mathbf{1}_{E_j}$, 其中 $N \in \mathbb{N}^*, |a_j| > 0, \{E_j\} \subset \mathscr{B}$ 两两不交并且 $\mu(E_j) < \infty$. 由于有限集都有内正则性, 对每个 $E_j$, 我们取紧集 $K_j$ 和开集 $U_j$, 使得 $K_j \subset E_j \subset U_j$, 并且 $\mu(U_j \setminus K_j) < \varepsilon 2^{-j-2}(1 + \|\phi\|_\infty)^{-1}$. 根据 Urysohn 引理, 存在 $\psi_j \in C_c(X, [0,1])$ 使得 $\varphi_j = 1$ 在 $K_j$ 上成立而 $\varphi_j = 0$ 在 $U_j$ 内部的一个紧集外成立. 令 $\psi = \sum_{j=1}^N a_j \psi_j$. 则 $\psi \in C_c(X)$, 并且

$$
\phi - \psi = \sum_{j=1}^N a_j (\mathbf{1}_{E_j} - \varphi_j).
$$

每个 $\mathbf{1}_{E_j} - \varphi_j$ 非零的点包含在 $U_j \setminus K_j$ 中, 因此:

$$
\|\phi - \psi\|_p^p \le \sum_{j=1}^N |a_j|^p \mu(U_j \setminus K_j) \le \varepsilon.
$$

这就证明了 $C_c(X)$ 在 $L^p(\mu)$ 中稠密.
$\square$

**定理 3.33 (Lusin 定理).** 假设 $X$ 是 LCH 空间, $\mu$ 是一个 Radon 测度, $f$ 是 Borel 可测函数, 并且 $f$ 的支集 $E := \{|f| > 0\}$ 的测度有限。则对任意的 $\varepsilon > 0$, 存在紧集 $K$ 和 $\phi \in C_c(X)$, 使得 $K \subset E$, $\phi = f$ 在 $K$ 上成立, 并且 $\mu(\{f \ne \phi\}) < \varepsilon$. 如果 $f$ 是有界函数 ($\|f\|_u < \infty$), 还可保证 $\|\phi\|_u \le \|f\|_u$.

*证明:* 先对支集有限的有界可测函数, 构造满足条件的紧支连续函数.注意 $f$ 理解为逐点定义的函数! 由于 $\|f\|_u < \infty$ 并且支集有限, 因此 $f \in L^1(\mu)$, 由上面一个引理知存在序列 $h_j \in C_c(X)$ 使得 $h_j \xrightarrow{L^1} f$. 该序列的一个子列几乎处处收敛到 $f$. 不妨仍然记该子列为 $\{h_j\}$. 又根据 Egoroff 定理 (将序列和 $f$ 都视为子测度空间 $E$ 上的函数), 对任意的 $\varepsilon > 0$, 存在可测集 $A \subset E$, $\mu(E \setminus A) < \varepsilon/3$, 使得 $h_j$ 在 $A$ 上一致收敛到 $f$. 由于有限集都是内正则的, 存在紧集 $K \subset A$, $\mu(A \setminus K) < \varepsilon/3$; 由于 $E$ 是外正则的, 存在开集 $G$ 包含 $E$ 且 $\mu(G \setminus E) < \varepsilon/3$. 则序列 $h_j|_K \in C(K)$ 且在紧集 $K$ 上一致收敛到 $f|_K$, 从而 $f|_K \in C(K)$. 根据 Tietze 延拓定理, 存在 $f|_K$ 的延拓, 记为 $h$, 使得 $h \in C_c(X)$ 且在 $h = f$ 在 $K$ 上成立; 如需可通过 Urysohn 函数进行截断, 还可假设 $h$ 紧支在 $G$ 上。从而, $\{h \ne f\} \subset G \setminus K$, 而此集合的测度小于 $\varepsilon$.

还需在目前情形下使改造 $h$ 使的有最大模范数控制. 为此, (注意默认我们考虑复数值函数), 令

$$
\phi(x) = \zeta \circ h(x), \quad \text{其中 } \zeta(z) := \begin{cases}
z, & |z| \le \|f\|_u, \\
\|f\|_u \text{sgn}(z), & |z| > \|f\|_u.
\end{cases}
$$

注意到 $\zeta \in C(\mathbb{C})$, 从而 $\phi \in C(X)$, 并且与 $h$ 有相同的支集, 并且 $\|\phi\|_u \le \|f\|_u$. 注意到仍有 $\phi \in C_c(X)$, $\phi = f$ 在 $K$ 上成立, 并且 $\mu(\{\phi \ne f\}) < \varepsilon$.

考虑 $f$ 可测且支集测度有限但 $|f|$ 无界的情形. 对每个 $n$, 令 $A_n = \{0 < |f| \le n\}$, 则 $A_n$ 为单调递增的 Borel 集, 且 $A_n \nearrow E = \{|f| > 0\}$. 由于 $\mu(A_n) \nearrow \mu(E) < \infty$. 对任意的 $\varepsilon > 0$, 先取 $n$ 足够大使得 $\mu(E \setminus A_n) < \varepsilon/3$; 另有开集 $G \supset E$, $\mu(G \setminus E) < \varepsilon/3$. 对 $f|_{A_n}$ 这个可测有界支集有限的函数, 用前面两步的结果找到 $\phi \in C_c(X)$, 紧集 $K \subset A_n \subset E$, 使得 $\varphi = f$ 在 $K$ 上成立, 并且 $\phi$ 紧支在 $G$ 中. 则 $\{f \ne \phi\} \subset G \setminus K$, 测度小于 $\varepsilon$.
$\square$

**n.b.** 在 Lusin 定理中, 如果 $X$ 还关于 Radon 测度 $\mu$ 是 $\sigma$-有限的, 则对 Borel 可测函数 $f$, 即便支集 $E = \{|f| > 0\}$ 的测度无限, 仍然有: 对任意的 $\varepsilon > 0$, 存在 $F \subset E$ 为闭集, 和连续函数 $\phi \in C(X)$, $\mu(E \setminus F) < \varepsilon$, 使得 $f = \phi$ 在 $F$ 成立. 为此, 可先取一列单调递增且测度有限的 $X_n$ 使得 $X = \cup_{n=1}^\infty X_n$. 对可测函数 $f_n = f \mathbf{1}_{X_n}$ (其支集包在 $E \cap X_n$ 中), 找到 $X$ 中的紧集 $K_n$, $K_n \subset (E \cap X_n)$ 使得 $f|_{K_n} \in C(K_n)$ 且 $\mu(E \cap X_n \setminus K_n) < \varepsilon 2^{-n-2}$. 注意到我们还总可以假设 $K_n$ 单调递增, 因为对于每个找到的 $K_n$ 和 $K_{n+1}$, 考虑 $\widetilde{K}_{n+1} = K_n \cup K_{n+1}$ 则 $\widetilde{K}_{n+1}$ 仍是紧集, $f$ 限制在 $\widetilde{K}_{n+1}$ 上仍然连续 (这是因为在一般拓扑空间中, 两个闭集上的连续函数在闭集的并上仍然连续). 令 $A = \cup_{n=1}^\infty K_n$, 可以验证 (自行验证!) $\mu(E \setminus A) < \varepsilon/2$ 且 $f|_A$ 在 $A$ 上连续 (这里需要 $K_n$ 单调递增, 否则可以存在 $f$ 在一列闭集上都连续, 但是在这个可数并上不连续...). 由 $\sigma$-有限性和前面一个命题, 可再取 $A$ 中闭集 $F$, $\mu(A \setminus F) < \varepsilon$. 可见 $f|_F \in C(F)$, $\mu(E \setminus F) < \varepsilon$. 将 $f|_F$ 延拓为 $X$ 上连续函数即可.
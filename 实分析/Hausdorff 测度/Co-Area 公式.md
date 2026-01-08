### 4.6 Co-Area 公式

考虑 Lipschitz 函数 $f \in \text{Lip}(\mathbb{R}^n, \mathbb{R}^d)$, $d \le n$, 也就是从高维欧氏空间到低维空间的 Lipschitz 连续映射，此时我们有 Co-Area 公式（余面积公式）。我们在后面看到，它可以理解为“曲线坐标系”下的 Fubini 定理。

**定理 4.20 (CoArea 公式/余面积公式).** 假设 $f \in \text{Lip}(\mathbb{R}^n, \mathbb{R}^d)$, $n \ge d$. 则对所有 Lebesgue 可测集 $A \subset \mathbb{R}^n$, 有：

$(i)$ 对 $m_d$-a.e. 的 $y \in \mathbb{R}^d$, $A \cap f^{-1}\{y\}$ 是 $\mathcal{H}^{n-d}$-可测的;

$(ii)$ 函数 $y \mapsto \mathcal{H}^{n-d}(A \cap f^{-1}\{y\})$ 是 $\mathbb{R}^d$ 上的 Lebesgue 可测函数;

$(iii)$ 余面积公式成立[^44]:

$$
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy = \int_A J(Df(x)^*) \, dx.
\quad \text{(4.23)}
$$

这里 $Df(x)^*$ 是 Jacobi 矩阵的转置矩阵，$J(Df(x)^*) = \sqrt{\det Df(x)Df(x)^*}$.

**n.b.** 当 $d=n$ 时，余面积公式和面积公式重合。

先考虑线性映射的情形.

**引理 4.21.** 假设 $T \in \mathcal{L}(\mathbb{R}^n, \mathbb{R}^d)$, $n \ge d$, 则对任意的 Lebesgue 可测集 $E \subset \mathbb{R}^n$, 有

$$
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(E \cap T^{-1}(y)) \, dy = J(T^*)\mathcal{H}^n(E).
\quad \text{(4.24)}
$$

注意到函数 $x \mapsto \mathcal{H}^{n-d}(E \cap T^{-1}(x))$ 的支集（这里指不取零值的点）在 $T(E)$ 中, 因此左端的积分区域可以写成 $T(E)$. 另外, 集合 $E \cap T^{-1}\{y\}$ 的可测性以及函数 $y \mapsto \mathcal{H}^{n-d}(E \cap T^{-1}\{y\})$ 的可测性是 Fubini 定理的直接推论, 验证留作练习. 注意到上式正式 CoArea 公式在线性映射时的公式, 证明过程看到这实际是 Fubini 定理.

---

[^44]: 比较面积公式时所用的 $J(Df(x))$. 一般的, 对于一个矩阵 $n \times m$ 矩阵 $T$, 可以更内蕴的定义 $J_k(T)$, $k \in \mathbb{N}^*$, 定义为 $\sup\{\mathcal{H}^k(T(Q))/\mathcal{H}^k(Q)\}$, 其中 $Q$ 取遍所有的 $2k$-多面体, 即 $k$ 个独立向量张成的 $2k$-多面体. 并且不难验证, 其值是 $T$ 的从大到小前 $k$ 个奇异值的乘积. 特别的, $J_k(T)$ 只有当 $k \le \text{rank}(T)$ 时非零. 当 $n \times d$ 或者 $d \times n$ 矩阵 $T$ 满秩时, 总有 $J_d(T)$ 是正奇异值之积, 与我们（根据矮胖、瘦高）分别定义的 $J(T)$ 相同.

---

**证明:** 如果 $\text{ran}(T) \ne \mathbb{R}^d$, i.e., $\dim \text{ran}(T) < d$ (这里是线性空间的维数), $J(T^*) = 0$. 我们来证明等式(4.24)左端也是零。这是因为 $\text{ran}(T)$ 的是 $\mathbb{R}^d$ 中的低维子空间, 从而是 $m_d$-零测集. 因此左端对所有 $E$ 总取零值.

以下假设 $\text{ran}(T) = \mathbb{R}^d$. 先考察 $T$ 是标注投影 $P: \mathbb{R}^n \to \mathbb{R}^d \times \{0\}$ 的情形。也就是

$$
T = P = \begin{bmatrix} \mathbf{I}_d & \mathbf{0} \end{bmatrix}.
$$

此时 $J(T^*) = J(P^*) = 1$. 根据 Fubini 定理

$$
m_n(E) = \int_{\mathbb{R}^n} \mathbf{1}_E(x,y) \, d\mathcal{H}^n(x,y) = \int_{\mathbb{R}^d} \left( \int_{\mathbb{R}^{n-d}} \mathbf{1}_E(x,y) \, dm_{n-d}(y) \right) dx.
$$

注意到, 对固定的 $x \in \mathbb{R}^d$, 集合 $E$ 的截口是 $E_x = \{y \in \mathbb{R}^{n-d} : (x,y) \in E\}$, 而 $E \cap P^{-1}(x)$ 正是 $\{x\} \times E_x$. 一方面, $\mathbf{1}_E$ 的函数截口 $\mathbf{1}_E(x,\cdot)$ 正是 $E_x$ 的指示函数, 其积分（也就是上式右端内部的积分）正是 $m_{n-d}(E_x)$. 另一方面, 由于 $E_x \ni y \to (x,y)$ 是 $E_x$ 到 $\{x\} \times E_x$(即 $E \cap P^{-1}(x)$) 的等距映射, 根据命题4.5有 $\mathcal{H}^{n-d}(E_x) = \mathcal{H}^{n-d}(E \cap P^{-1}(x))$. 因此, 上式写成

$$
m_n(E) = \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(E \cap P^{-1}(x)) \, dx,
$$

也就是余面积公式(4.24).

考虑一般的满射 $T \in \mathcal{L}(\mathbb{R}^n, \mathbb{R}^d)$. 此时存在 $d \times d$ 正交矩阵 $U$ 和 $n \times n$ 正交矩阵 $V$, 以及正数 $\sigma_1 \ge \sigma_2 \ge \cdots \ge \sigma_d > 0$ 使得

$$
T = U \begin{bmatrix} D & \mathbf{0} \end{bmatrix} V^* = UDPV^*.
$$

其中 $D$ 是 $d \times d$ 对角矩阵 $\text{diag}(\sigma_1, \sigma_2, \ldots, \sigma_d)$, $\mathbf{0}$ 是 $d \times (n - d)$ 的零矩阵, $P$ 仍然是 $\mathbb{R}^n = \mathbb{R}^d \times \mathbb{R}^{n-d} \to \mathbb{R}^d$ 的标准投影. 我们注意到

$$
\det D = J(T^*), \quad T^{-1}\{y\} = VP^{-1}\{D^{-1}U^*y\}, \quad \forall y \in \mathbb{R}^d.
$$

这里, 取定 $y \in \mathbb{R}^d$, $z = D^{-1}U^*y$ 是 $\mathbb{R}^d$ 中一点, $P^{-1}\{z\}$ 是 $z$ 点的逆像, 是 $\mathbb{R}^n$ 中的点集, $VP^{-1}\{z\}$ 是用这些点将 $V$ 的列向量进行组合得到的向量. (不难看到只有 $V$ 的前 $d$ 列有用.) 根据前面的结论, 得到

$$
\begin{aligned}
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap T^{-1}\{y\}) \, dy &= \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap VP^{-1}\{D^{-1}U^*y\}) \, dy \\
&= \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(V^*A \cap P^{-1}\{D^{-1}U^*y\}) \, dy \\
&= \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(V^*A \cap P^{-1}\{z\}) \det(D) \, dz = \det(D)m_n(V^*A) \\
&= \det(D)m_n(A) = J(T^*)m_n(A).
\end{aligned}
$$

这里第二个等号用到 Hausdorff 测度的旋转不变性, 得到第三行使用了换元 $z = D^{-1}U^*y$, 并利用了前面一种情形; 最后一行用到 $J(T^*) = \det(D)$ 以及 $m_n$ 的旋转不变性. $\square$

接下来的引理处理余面积公式定理中的可测性部分，并给公式(4.23)一个估计。

**引理 4.22.** 假设 $f \in \text{Lip}(\mathbb{R}^n, \mathbb{R}^d)$, $n \ge d$. 则对所有 Lebesgue 可测集 $A \subset \mathbb{R}^n$, 有：

$(i)$ 对 $m_d$-a.e. 的 $y \in \mathbb{R}^d$, $A \cap f^{-1}\{y\}$ 是 $\mathcal{H}^{n-d}$-可测的;

$(ii)$ 函数 $y \mapsto \mathcal{H}^{n-d}(A \cap f^{-1}\{y\})$ 是 $\mathbb{R}^d$ 上的 Lebesgue 可测函数;

$(iii)$ 并且有:

$$
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy \le \frac{\alpha(n-d)\alpha(d)}{\alpha(n)} [f]_{\text{Lip}}^d m_n(A).
\quad \text{(4.25)}
$$

**证明:** 首先我们不妨设 $A$ 可测且 $m_n(A) < \infty$ (只用限制在每个闭方体上讨论). 从而对每个 $k \in \mathbb{N}^*$, 存在一列闭球 $\{\overline{B}_j\}$, 满足 $\text{diam} \, B_j \le \frac{1}{k}$, 使得

$$
A \subset \cup_{j=1}^\infty B_j, \quad \sum_{j=1}^\infty m(B_j) \le m_n(A) + \frac{1}{k}.
$$

确实, 我们可取开集 $G$ 覆盖 $A$ 且 $m(G) < m(A) + 1/k$. 可以验证我们可以找到 $\mathbb{R}^n$ 的一族可数的开球成为其拓扑基且其中所有开球的直径不超过 $1/k$, 从而可以将 $G$ 写成可数多这样的开球的并.

对任意的 $y \in \mathbb{R}^d$, 我们有

$$
A \cap f^{-1}\{y\} \subset \cup_{j=1}^\infty \overline{B}_j \cap f^{-1}(y) \subset \cup_{j: y \in f(\overline{B}_j)} \overline{B}_j.
$$

因此我们得到

$$
\mathcal{H}^{n-d}_{1/k}(A \cap f^{-1}\{y\}) \le g_k(y) := \text{sum}_{j=1}^\infty \mathbf{1}_{f(\overline{B}_j)}(y) \alpha(n-d) \left(\frac{1}{2} \text{diam} \, B_j\right)^{n-d} := \sum_{j=1}^\infty g_k^j(y),
$$

其中 $g_k^j(y) := \mathbf{1}_{f(\overline{B}_j)}(y) \alpha(n-d) \left(\frac{1}{2} \text{diam} \, B_j\right)^{n-d}$.

显然, 每个 $g_k^j$ 和 $g_k$ 都是非负 Borel 可测函数 (因为 $f(\overline{B}_j)$ 是紧集). 令 $k \to \infty$ 得到

$$
\mathcal{H}^{n-d}(y) \le \liminf_{k \to \infty} \sum_{j=1}^\infty g_k^j(y).
$$

回忆上积分的定义

$$
\int_{\mathbb{R}^d}^* h(y) \, dy = \overline{\int}_{\mathbb{R}^d} h(y) \, dy = \sup\left\{ \int_{\mathbb{R}^d} \phi(y) \, dy : \phi \in \text{SP}(\mathbb{R}^d, [0,\infty)), \phi \ge h \right\}.
$$

由上积分的单调性得到

$$
\int_{\mathbb{R}^d}^* \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy \le \int_{\mathbb{R}^d} \liminf_{k \to \infty} \sum_{j=1}^\infty g_k^j(y) \, dy.
$$

利用 Fatou's 引理和等直径不等式继续得到

$$
\begin{aligned}
\int_{\mathbb{R}^d}^* \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy &\le \liminf_{k \to \infty} \int_{\mathbb{R}^d} \sum_{j=1}^\infty g_k^j(y) \, dy \\
&= \liminf_{k \to \infty} \sum_{j=1}^\infty \int_{\mathbb{R}^d} g_k^j(y) \, dy = \liminf_{k \to \infty} \sum_{j=1}^\infty \int_{\mathbb{R}^d} g_k^j(y) \, dy \\
&= \liminf_{k \to \infty} \sum_{j=1}^\infty \alpha(n-d) \left(\frac{1}{2} \text{diam} B_j\right)^{n-d} m_d(f(\overline{B}_j)) \\
&\le \liminf_{k \to \infty} \sum_{j=1}^\infty \alpha(n-d) \left(\frac{1}{2} \text{diam} B_j\right)^{n-d} m_d(B(0, \text{diam} f(\overline{B}_j))).
\end{aligned}
$$

这里最后一个不等号用到了等直径不等式 $m_d(E) \le m_d(B(0, \text{diam} E))$. 由 $f$ 的 Lipschitz 性质知 $\text{diam} f(B_j) \le [f]_{\text{Lip}} \text{diam} B_j$. 接着计算得到

$$
\begin{aligned}
\int_{\mathbb{R}^d}^* \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy &\le \liminf_{k \to \infty} \sum_{j=1}^\infty \alpha(n-d) \left(\frac{1}{2} \text{diam} B_j\right)^{n-d} [f]_{\text{Lip}}^d \alpha(d) \left(\frac{1}{2} \text{diam} B_j\right)^d \\
&= \liminf_{k \to \infty} \sum_{j=1}^\infty \alpha(n-d) \left(\frac{1}{2} \text{diam} B_j\right)^n [f]_{\text{Lip}}^d \alpha(d) \\
&= \liminf_{k \to \infty} \frac{\alpha(n-d)\alpha(d)[f]_{\text{Lip}}^d}{\alpha(n)} \sum_{j=1}^\infty m_n(B_j) \\
&\le \liminf_{k \to \infty} \frac{\alpha(n-d)\alpha(d)[f]_{\text{Lip}}^d}{\alpha(n)} \left(m_n(A) + \frac{1}{k}\right).
\end{aligned}
$$

右端的极限正是不等式(4.25)的右端，从而我们证明了

$$
\int_{\mathbb{R}^d}^* \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy \le \frac{\alpha(n-d)\alpha(d)[f]_{\text{Lip}}^d}{\alpha(n)} m_n(A).
\quad \text{(4.26)}
$$

一旦证明了 $(ii)$ 我们也就证明了 $(iii)$, 即上式左端确实是非负可测函数的积分.

接下来证明可测性。先考虑 $A$ 为紧集的情形. 此时 $A \cap f^{-1}\{y\}$ 仍是紧集, 特别的是 Borel 集, 我们来证明函数 $y \mapsto \mathcal{H}^{n-d}(A \cap f^{-1}\{y\})$ 是 Borel-可测的. 我们断言:

**断言:** 对任意的 $t \ge 0$, 有

$$
\{y \in \mathbb{R}^d : \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \le t\} = \cap_{i=1}^\infty U_i,
\quad \text{(4.27)}
$$

其中对每个 $i \in \mathbb{N}^*$, $U_i$ 是满足如下条件的 $y \in \mathbb{R}^d$ 组成的集合, 且 $U_i$ 是开集。条件是:

$$
\begin{cases}
A \cap f^{-1}\{y\} \subset \cup_{j=1}^\infty S_j, \quad \text{其中 } S_j \text{是开集, 且满足:} \\
\text{diam} S_j \le \frac{1}{i} \sum_{\ell=1}^\infty \alpha(n-d) \left(\frac{1}{2} \text{diam} S_j\right)^{n-d} \le t + \frac{1}{i}.
\end{cases}
\quad \text{(4.28)}
$$

首先验证对每个 $t \ge 0$ 和 $i \in \mathbb{N}^*$, $U_i$ 是开集. 为此假设 $y \in U_i$, 从而 $A \cap f^{-1}\{y\}$ 被满足上面条件的开集列 $\{S_j\}$ 覆盖。我们来验证证明: 存在 $r > 0$, 使得对任意的 $z \in B(y,r)$, 有 $A \cap f^{-1}\{z\}$ 仍然被这列 $\{S_j\}$ 覆盖 (从而 $z \in U_i$). 如果不存在这样的 $r > 0$, 则我们可以找到一列 $\{z_n\} \subset \mathbb{R}^d$, $z_n \to y$, 但 $A \cap f^{-1}\{z_n\}$ 不被 $\{S_j\}$ 覆盖。也就是说存在 $x_n \in A \cap f^{-1}\{z_n\}$, 使得 $x_n \in F := (\cup_j S_j)^\complement$. 由于 $\{x_n\} \subset F \cap A$ 而 $F \cap A$ 是紧集, 存在子列 (仍记为 $x_n$) 使得 $x_n \to x_* \in F \cap A$, 但是 $f(x_*) = \lim_{n \to \infty} f(x_n) = \lim_{n \to \infty} z_n = y$. 也就是说 $x_* \in A \cap f^{-1}\{y\} \subset F^\complement$, 这与 $x_* \in A \cap F$ 矛盾!

再验证(4.27). 如果 $y$ 属于右端集合, 则根据(4.28), 对每个 $i \in \mathbb{N}^*$, 得到

$$
\mathcal{H}^{n-d}_{\frac{1}{i}}(A \cap f^{-1}\{y\}) \le t + \frac{1}{i}.
$$

令 $i \to \infty$, 得到 $\mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \le t$. 因此等式(4.28)的右端包含在左端中. 反过来, 如果 $y$ 属于左端集合, 则对任意的 $i \in \mathbb{N}^*$, 取 $\delta \in (0, 1/i)$, 则 $\mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \le t$, 从而存在一列闭集 $\{C_j\}_{j=1}^\infty$, $\text{diam} C_j \le \delta$, 覆盖 $A \cap f^{-1}\{y\}$, 并且 $\sum_j \alpha(n-d) (\frac{1}{2} \text{diam} C_j) < t + \frac{1}{2i}$. 我们可以适当地放大 $C_j$ 为开集 $S_j$, 仍然保持 $\text{diam} S_j \le 1/i$, 并且 $\sum_j \alpha(n-d) (\frac{1}{2} \text{diam} S_j) < t + \frac{1}{i}$. 这就验证了 $y \in U_i$. 进而 $y \in \cap_i U_i$. 因此断言成立, $\cap_i U_i$ 是 $G_\delta$ 集, 知 $y \mapsto \mathcal{H}^{n-1}(A \cap f^{-1}\{y\})$ 在 $A$ 是紧集时为 Borel-可测函数.

对于一般的 Lebesgue 可测的集合 $A$, 已经假设 $m(A) < \infty$, 由 Lebesgue 测度的内正则性, 存在一列单调递增的紧集 $K_j$, $K_j \subset A$, 并且 $m(A \setminus E) = 0$, 其中 $E = \cup_j K_j$. 注意到, 对所有的 $y$, 由 Hausdorff 外测度的可数次可加性,

$$
\mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \le \mathcal{H}^{n-d}(E \cap f^{-1}\{y\}) + \mathcal{H}^{n-d}((A \setminus E) \cap f^{-1}\{y\})
$$

得到

$$
\begin{aligned}
\int_{\mathbb{R}^d}^* \left| \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) - \mathcal{H}^{n-d}(E \cap f^{-1}\{y\}) \right| &= \int_{\mathbb{R}^d}^* \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) - \mathcal{H}^{n-d}(E \cap f^{-1}\{y\}) \, dy \\
&\le \int_{\mathbb{R}^d}^* \mathcal{H}^{n-d}((A \setminus E) \cap f^{-1}\{y\}) \, dy.
\end{aligned}
$$

利用(4.25)和 $m(A \setminus E) = 0$, 知上式右端为零。进而知

$$
\mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) - \mathcal{H}^{n-d}(E \cap f^{-1}\{y\}) = 0, \quad \forall m_d\text{-a.e. } y.
$$

注意到

$$
\mathcal{H}^{n-d}(E \cap f^{-1}\{y\}) = \lim_{j \to \infty} \mathcal{H}^{n-d}(K_j \cap f^{-1}\{y\}).
$$

右端是一列 Borel 可测函数 (根据 $K_j$ 为紧集的结论) 的极限, 从而左端是 Borel 可测函数。再由前面的几乎处处相等到 $\mathcal{H}^{n-d}(A \cap f^{-1}\{y\})$ 是关于 $y$ 的 Lebesgue 可测函数. 另外有 (根据其积分为零)

$$
\mathcal{H}^{n-d}((A \cap f^{-1}\{y\}) \setminus (E \cap f^{-1}\{y\})) = 0, \quad \forall m_d\text{-a.e. } y.
$$

因此 $A \cap f^{-1}\{y\}$ 对几乎处处的 $y$ 是 $\mathcal{H}^{n-d}$-可测的.

这就证明了 $(i)(ii)$, 从而(4.26)左端是积分, 也证明了 $(iii)$. $\square$

接下来一个引理允许我们将区域分片，在每片上用 affine 函数近似 $f$, 这类比于面积公式中的引理4.17.

**引理 4.23.** 假设 $f \in \text{Lip}(\mathbb{R}^n, \mathbb{R}^d)$, $n \ge d$. 记

$$
\mathcal{D} := \{x \in \mathbb{R}^n : f \text{ 在 } x \text{ 处可微}\}, \quad \mathcal{D}_+ = \{x \in \mathcal{D} : J(Df(x)^*) > 0\}.
$$

(根据 Rademacher 定理, $\mathcal{D}^\complement$ 为零测集, $\mathcal{D}$, $\mathcal{D}_+$ 为 Borel 可测集.) 则: 对任意的 $\varepsilon > 0$, 存在一列两两不交的 Borel 集 $\{B_j\} \subset \mathcal{D}_+$ 和一列 $\{T_j\} \subset \mathcal{L}(\mathbb{R}^d, \mathbb{R}^k)$, 使得

$(i)$ $\mathcal{D}_+ = \sqcup_{j=1}^\infty B_j$;

$(ii)$ 对每个 $x \in B_j$, $\|Df(x) - T_j\|_\mathcal{L} \le \varepsilon$;

$(iii)$ 对所有 $x,y \in B_j$,

$$
|f(y) - f(x) - Df(x)(y - x)| \le \varepsilon |y - x|.
$$

**证明:** 取 $\mathcal{L}(\mathbb{R}^n, \mathbb{R}^d)$ 的一个可数稠密子集 M, 固定 $\varepsilon > 0$(不妨设小于 1) 后, 对每个 $T \in \text{M}$ 和 $m \in \mathbb{N}^*$, 定义集合

$$
E(T,m) := \{x \in \mathcal{D}_+ : Df(x) \text{满足下面的条件}(4.29)\}
$$

考虑条件

$$
\begin{aligned}
&\|Df(x) - T\|_\mathcal{L} \le \varepsilon, \text{i.e., } |Df(x)z - Tz| \le \varepsilon, \forall z \in \mathbf{S}^{n-1}; \\
&|f(y) - f(x) - Df(x)(y - x)| \le \varepsilon |x - y|, \, \forall y \in \mathbb{R}^d, |y - x| \le \frac{1}{m}.
\end{aligned}
\quad \text{(4.29)}
$$

利用 $Df(x)$ 和 $T$ 作为 $\mathbb{R}^d$ 上的线性映射的连续性, 上式第一个条件可以替换为对 $\mathbf{S}^{n-1}$ 中的一个可数稠密子集中的点 $z$ 成立; 类似的, 第二个条件可以替换为对 $\mathbb{Q}^n$ 中的点 $y$ 成立. 又, 固定一对这样的 $z,y$ 后, 由于 $x \mapsto Df$ 和 $f$ 都是 Borel 映射, 满足条件的 $x$ 构成 Borel 集. $E(T,m)$ 是这些 Borel 集的测度论操作, 仍然是 Borel 集. 并且, 总可以写成一个可数不交并且保证直径不超过 $1/m$(例如分割到平铺 $\mathbb{R}^n$ 的小方体上) 从而在其中每一个上 (iii) 也成立. 因此, 我们只需验证 $\mathcal{D}_+$ 必然被 $\{E(T,m) : T \in \text{M}, m \in \mathbb{N}^*\}$ 覆盖.

任取 $x \in F$, 总存在 $T \in \text{M}$ 使得 $\|T - Df(x)\|_\mathcal{L} \le \varepsilon$. 又因为 $f$ 在 $x$ 处可微, 取 $m$ 足够大, 则(4.29)中第二式也成立, 从而对这对 $T,m$, 有 $x \in E(T,m)$. $\square$

---

**练习 4.5.** 在允许损失一些测度的情况下, 我们可以用 [[Lusin 定理]]和 [[Egorov 定理]]验证: 对任意的 $\varepsilon > 0$, 存在一列两两不交的 Borel 集 $\{B_j\} \subset \mathcal{D}_+$ 和一列 $\{T_j\} \subset \mathcal{L}(\mathbb{R}^d, \mathbb{R}^k)$, 使得

$(i)$ $m(\mathcal{D}_+ \setminus \sqcup_{j=1}^\infty B_j) \le \varepsilon$;

$(ii)$ 对每个 $x \in B_j$, $\|Df(x) - T_j\|_\mathcal{L} \le \varepsilon$;

$(iii)$ 对所有 $x,y \in B_j$,

$$
|f(y) - f(x) - Df(x)(y - x)| \le \varepsilon |y - x|.
$$

试按此方法完成证明: 先取 $\mathcal{D}_+$ 中的闭集 $F_1$ 和连续映射 $G \in C(\mathbb{R}^n, \mathcal{L}(\mathbb{R}^n, \mathbb{R}^d))$ 使得

$$
m(\mathcal{D}_+ \setminus F_1) < \varepsilon, \quad G(x) = Df(x), \, \forall x \in F_1.
$$

再利用 [[Egorov 定理]] (可在限制在每个方块上进行) 进一步限制使得可微条件中的收敛在 $F \subset F_1$ 上是一致的。最后只要将 $F$ 分割到很小的方体上即可。

---

**练习 4.6.** 我们做一组线性代数练习. 假设 $d \le n$, $P_d$ 为投影矩阵 $\begin{bmatrix} \mathbf{I}_d & \mathbf{0} \end{bmatrix}$. 假设 $T \in \mathcal{L}(\mathbb{R}^n, \mathbb{R}^d)$ 满足 $\|T - P_d\|_\mathcal{L} \le \varepsilon$, 则存在常数 $c = c_{n,d}$ 仅依赖维数 $n,d$ 使得对充分小的 $\varepsilon > 0$(例如 $\varepsilon < 1/C_{n,d}$, 其中 $C_{n,d}$ 也是一个仅与维数有关的常数[^45]), 有

$$
1 - c\varepsilon \le J(T^*) \le 1 + c\varepsilon.
$$

**验证.** 由条件知 $T$ 形如

$$
T = \begin{bmatrix} \mathbf{I}_d + \varepsilon T_1 & \varepsilon T_2 \end{bmatrix}.
$$

其中 $T_1,T_2$ 的各项绝对值都不超过 1. 计算得到

$$
TT^* = \mathbf{I}_d + \varepsilon(T_1 + T_1^*) + \varepsilon^2(T_1T_1^* + T_2T_2^*).
$$

不难验证右端含 $\varepsilon$ 的部分的特征值的绝对值可以被 $C\varepsilon$ 控制, 其中 $C$ 仅依赖 $n,d$. 由此易得结论. $\square$

[^45]: 试做线性代数练习找到显示的一个 $C$.

---

**练习 4.7.** 在前面一个练习中将 $P$ 换成各行标准正交的 $d \times n$ 矩阵 $U^*$(也就是说 $U^*U = \mathbf{I}_d$), 结论仍然成立.

**证明:** 将 $U$ 的列补足成 $\mathbb{R}^n$ 的一组标准正交基, 即找到 $n \times n$ 矩阵 $V = \begin{bmatrix} U & V_{n-d} \end{bmatrix}$ 使得 $V^*V = \mathbf{I}_n$. 则显然有 $U^* = PV^*$. 令 $\tilde{T} = TV$, 则 $\tilde{T} - P = (T - U^*)V$. 不难验证 $\|\tilde{T} - P\|_\mathcal{L} = \|T - U^*\|_\mathcal{L}$. 因此上一个练习的结论对 $\tilde{T}$ 成立. 又容易验证 $J(\tilde{T}^*) = J(T)$, 从而结论对 $T$ 仍然成立. $\square$

---

**练习 4.8 (极式分解/polar decomposition).** 假设 $T$ 是 $n \times d$ 实矩阵, $d \le n$, $\text{rank}(T) = d$, 则 $d \times d$ 可逆对称正定矩阵 $S$ 和 $n \times d$ 的各列正交的矩阵 $V_d$ 使得 $T = SV_d^*$. 这称为 $T$ 的极式分解/*polar decomposition*.

**验证.** 考虑 $T$ 的奇异值分解, 存在 $d \times d$ 正交矩阵 $U$, $n \times n$ 正交矩阵 $V$, 和对角矩阵 $D = \text{diag}(\sigma_1,\ldots,\sigma_d)$, 其中对角元是 $d$ 个递减的正数, 使得 $T = U \begin{bmatrix} D & \mathbf{0} \end{bmatrix} V^*$, 也就是

$$
T = UDPV^*, \quad P = \begin{bmatrix} \mathbf{I}_d & \mathbf{0}_{d \times (n-d)} \end{bmatrix}.
$$

令 $S = UDU^*$, $V_d = VP^*U^*$, 则 $T = SV_d^*$, 并且显然有

$$
S^* = S, \, \det S = \det D > 0, \quad V_d^*V_d = \mathbf{I}_d.
$$

这就验证了 $T$ 的极式分解. $\square$

---

我们再证明一个引理, 在证明余面积公式中用到.

**引理 4.24.** 假设 $A \subset \mathbb{R}^n$ 是 Lebesgue 可测集, $g \in \text{Lip}(A, \mathbb{R}^d)$, $d < n$. 记 $P_d = \begin{bmatrix} \mathbf{I}_d & \mathbf{0} \end{bmatrix}$ 是 $\mathbb{R}^n \to \mathbb{R}^d$ 的标准投影. 假设 $g$ 在所有 $x \in A$ 处可微, $\varepsilon > 0$ 充分小 (小于一个仅与维数有关的常数 $\varepsilon_0(n,d)$), 并且:

$(i)$ 对所有的 $x \in A$, $\|Dg(x) - P_d\|_\mathcal{L} \le \varepsilon$;

$(ii)$ 对所有的 $x,y \in A$, $|g(y) - g(x) - Dg(x)(y - x)| \le \varepsilon |y - x|$.

则存在仅依赖 $n,d$ 的常数 $c$ 使得

$$
\frac{(1 - 2\varepsilon)^{n-d}}{1 + c\varepsilon} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}) \, dy \le \int_A J(Dg(x)^*) \, dx
\le \frac{1}{1 - c\varepsilon} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}) \, dy.
\quad \text{(4.30)}
$$

最后, 将上面的 $P_d$ 换成 $d \times n$ 的正交矩阵 $V_d^*$($V_d^*V_d = \mathbf{I}_d$), 结论仍然成立.

**证明:** 记 $P'_{n-d}$ 为 $(n-d) \times n$ 矩阵 $\begin{bmatrix} \mathbf{0}_{(n-d) \times d} & \mathbf{I}_{n-d} \end{bmatrix}$, 也就是投影 $(x_1,\ldots,x_n) \mapsto (x_{d+1},\ldots,x_d)$. 这里上标中的 $'$ 用来区别是投影到后面 $n-d$ 个分量. 考虑映射 $G: A \to \mathbb{R}^n$ 定义为

$$
G(x) = \begin{pmatrix} g(x) \\ P'_{n-d}x \end{pmatrix}.
$$

显然 $G$ 是 Lipschitz 映射. 注意 $g(x) = P_dG(x)$! 我们计算并验证

$$
DG(x) = \begin{bmatrix} Dg(x) \\ P_{n-d} \end{bmatrix} = \begin{bmatrix} \mathbf{I}_d + \varepsilon T_1 & \varepsilon T_2 \\ & \mathbf{I}_{n-d} \end{bmatrix}.
$$

这里用到 $\|Dg(x) - P\| \le \varepsilon$, 从而 $Dg(x)$ 有如上形式的分解, 其中 $T_1$ 和 $T_2$ 分别是 $d \times d$ 和 $d \times (n-d)$ 矩阵且各元绝对值都不超过 1. 因此由 $DG$ 是方阵知

$$
J(DG(x)) = J(DG(x)^*) = \det(DG(x)) = \det(\mathbf{I}_d + \varepsilon T_1).
$$

存在仅依赖维数的常数 $c_1$ 使得

$$
1 - c_1\varepsilon \le \det(DG(x)) \le 1 + c_1\varepsilon
$$

对充分小的 $\varepsilon$ 成立. 结合练习4.7我们进一步可以找到仅依赖维数的常数 $c$ 使得

$$
(1 - c\varepsilon)J(Dg(x)^*) \le J(DG(x)) \le (1 + c\varepsilon)J(Dg(x)^*), \quad \forall x \in A.
\quad \text{(4.31)}
$$

我们来验证对 $\varepsilon$ 充分小时, $G$ 在 $A$ 上是单射. 假设 $x,\tilde{x} \in A$ 使得 $G(x) = G(\tilde{x})$, 也就是

$$
g(x) = g(\tilde{x}), \quad P'_{n-d}(x - \tilde{x}) = 0.
$$

注意到第一式意味着

$$
0 = g(x) - g(\tilde{x}) = g(x) - g(\tilde{x}) - Dg(\tilde{x})(x - \tilde{x}) + [Dg(\tilde{x}) - P_d](x - \tilde{x}) + P_d(x - \tilde{x}).
$$

因此得到

$$
|P_d(x - \tilde{x})| \le |g(x) - g(\tilde{x}) - Dg(\tilde{x})(x - \tilde{x})| + \|Dg(\tilde{x}) - P_d\|_\mathcal{L}|x - \tilde{x}| \le 2\varepsilon|x - \tilde{x}|.
$$

因此

$$
|x - \tilde{x}|^2 = |P_d(x - \tilde{x})|^2 + |P_{n-d}(x - \tilde{x})|^2 \le 2\varepsilon|x - \tilde{x}|.
$$

只要 $\varepsilon < 1/2$, 就有 $x = \tilde{x}$. 因此在假设下 $G$ 在 $A$ 上是单射.

对 $G(A)$ 利用面积公式. 由于 $G$ 在 $A$ 上是单射, 得到:

$$
m_n(G(A)) = \int_{\mathbb{R}^n} J(DG(x)) \, dx.
\quad \text{(4.32)}
$$

再由 Fubini 定理计算左端 (也可以认为在用投影 $P_d$ 下的余面积公式),

$$
m_n(G(A)) = \int_{\mathbb{R}^d} m_{n-d}(G(A))_y \, dy = \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(G(A) \cap P_d^{-1}\{y\}) \, dy.
$$

我们验证

$$
G(A) \cap P_d^{-1}\{y\} = G(A \cap g^{-1}\{y\}), \quad \forall y \in P_dG(A) \subset \mathbb{R}^d.
$$

确实, 右端集合中的点形如 $p = G(x)$, $x \in A \cap g^{-1}\{y\}$, 故 $G(x) \in G(A)$. 根据 $g = P_dG$ 还有 $P_d(p) = P_d(G(x)) = g(x) = y$, 因此 $p \in G(A) \cap P_d^{-1}\{y\}$. 左端集合中的点 $p$ 形如 $p = (y,z)$ 且 $p = G(x)$, $x \in A$. 注意到 $G(x) = (g(x), P'_{n-d}x)$, 故 $y = g(x)$, $x \in g^{-1}\{y\} \cap A$, 故 $p \in G(A \cap g^{-1}\{y\})$. 代入前面的公式得到

$$
m_n(G(A)) = \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(G(A \cap g^{-1}\{y\})) \, dy.
\quad \text{(4.33)}
$$

对于固定的 $y \in P_dG(A)$(其他 $y$ 对上式右端的积分没有贡献), 我们验证

$$
(1 - 2\varepsilon)^{n-d} \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}) \le \mathcal{H}^{n-d}(G(A \cap g^{-1}\{y\})) \le \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}).
\quad \text{(4.34)}
$$

利用命题4.9, 只需比较 $|G(x) - G(x')|$ 与 $|x - x'|$ 在 $A \cap g^{-1}\{y\}$ 上的关系. 一方面, 如果 $x,x' \in A \cap g^{-1}\{y\}$, 则

$$
G(x) - G(x') = \begin{bmatrix} \mathbf{0} \\ P'_{n-d}(x - x') \end{bmatrix}.
$$

因此 $|G(x) - G(x')| \le |x - x'|$(投影只可能缩小长度!) 另一方面, 在 $g(x) = g(x')$ 时我们前面已经验证了

$$
|P_d(x - x')| \le 2\varepsilon|x - x'|.
$$

从而

$$
|G(x) - G(x')|^2 = |P'_{n-d}(x - x')|^2 = |x - x'|^2 - |P_d(x - x')|^2 \ge (1 - 4\varepsilon^2)|x - x'|^2.
$$

故 $|G(x) - G(x')| \ge (1 - 2\varepsilon)|x - x'|$. 利用命题4.9得到(4.34). 结合(4.32)(4.33)得到

$$
(1 - 2\varepsilon)^{n-d} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}) \, dy \le \int_{\mathbb{R}^n} J(DG(x)) \, dx \le \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}) \, dy.
$$

再结合(4.31)得到(4.30).

最后考虑将 $P_d$ 换成 $V_d^*$, $V_d^*V_d = \mathbf{I}_d$. 此时我们注意到 $V_d$ 的列向量标准正交, 先将这组列向量补足成 $\mathbb{R}^n$ 上的一组标准正交基, 即 $V = \begin{bmatrix} V_d & V_{n-d} \end{bmatrix}$ 使得 $V^*V = \mathbf{I}_n$. 则 $V_d^* = P_dV^*$. 注意到 $x \mapsto V^*x$ 是 $\mathbb{R}^n$ 上的等距线性同构. 因此可以考虑映射 $\tilde{g}: V^*A \mapsto \mathbb{R}^d$ 定义为 $\tilde{g}(z) = g(Vz)$, 则显然有

- $V^*A$ 是 Lebesgue 可测集, $\tilde{g} \in \text{Lip}(V^*A, \mathbb{R}^d)$. $D\tilde{g}(z) = Dg(Vz)V$.
- $D\tilde{g}(z) - P_d = Dg(Vz)V - V_d^*V$, 从而 $\|D\tilde{g}(z) - P_d\|_\mathcal{L} \le \varepsilon$ 对所有 $z \in V^*A$ 成立.
- 类似的, $|\tilde{g}(z') - \tilde{g}(z) - D\tilde{g}(z)(z' - z)| \le C\varepsilon|z - z'|$ 对所有 $z,z' \in V^*A$ 成立.

因此将(4.30)中的 $g$ 替换成 $\tilde{g}$, $A$ 替换成 $V^*A$ 后等式仍然成立. 注意到用坐标变换 $x = Vz$ 得到

$$
\int_{V^*A} J(D\tilde{g}(z)^*) \, dz = \int_A J(Dg(x)^*) \, dx,
$$

利用 Hausdorff 测度的旋转不变性得到

$$
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(V^*A \cap \tilde{g}^{-1}\{y\}) \, dy = \int_{\mathbb{R}^d} \mathcal{H}^{n-d}((V^*A) \cap (V^*g^{-1}\{y\})) \, dy = \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap g^{-1}\{y\}) \, dy.
$$

因此(4.30)仍然成立! $\square$

我们可以开始证明余面积公式。

**余面积公式定理4.20的证明.** 我们总可以将 $A$ 分解到 $\mathcal{D}_+$, $\mathcal{D} \setminus \mathcal{D}_+$ 和 $\mathcal{D}^\complement$ 这三个不交的集合上, 因此只用分情况讨论.

**情形一: $A \subset \mathcal{D}_+$.** 此时, 由于我们总可以将 $\mathbb{R}^n$ 写成一列闭方体的并, 进而只需将 $A$ 限制在其中每一个上验证余面积公式, 因此可假设 $m_n(A) < \infty$. 我们又可以将 $\{J(Df(x)^*) > 0\}$ 写成可数并 $\{J(Df(x)^*) \ge 1/k\}_{k=1}^\infty$, 我们不妨假设 $f$ 在 $A$ 中各点处可微, 并且 $J(Df(x)^*) > \gamma$ 对某个固定的 $\gamma > 0$ 成立.

取定 $\varepsilon > 0$ 充分小 (阈值仅依赖维数和 $\gamma$). 利用引理4.23我们得到 $\mathcal{D}_+$ 的可数分割 $\{B_j\}$ 和一列矩阵 $\{T_j\}$ 使得引理中的结论成立。令 $F_j = A \cap B_j$. 则 $A = \sqcup_j F_j$, 使得: 对每个 $j$,

$$
\begin{aligned}
&\forall x \in F_j, \, \|Df(x) - T_j\|_\mathcal{L} \le \varepsilon, \\
&\forall x,y \in F_j, \, |f(y) - f(x) - Df(x)(y - x)| \le \varepsilon|x - y|.
\end{aligned}
\quad \text{(4.35)}
$$

注意, 我们取 $\varepsilon$ 充分小, 从而每个 $T_j$ 都是行满秩的, $\text{rank}(T_j) = d$. 我们取 $T_j$ 的极式分解 $T_j = S_jV_j^*$ 其中 $S_j$ 是 $d \times d$ 可逆正定矩阵, $V_j$ 是各列标准正交的矩阵, 即 $V_d^*V_d = \mathbf{I}_d$. 并且有 $J(T_j^*) = \det S_j$. 在每个 $F_j$ 上, 令 $g_j(x) = S_j^{-1}f(x)$(以下仍记为 $g$). 则有:

$$
Dg(x) = S_j^{-1}Df(x), \, J(Dg(x)^*) = (\det S_j)^{-1} J(Df(x)^*), \quad \forall x \in F_j.
$$

注意到 $g$ 和正交矩阵 $V^*$ 满足:

$$
\|Dg(x) - V^*\|_\mathcal{L} \le \|S_j^{-1}\|_\mathcal{L} \varepsilon.
$$

而 $\|S_j^{-1}\|_\mathcal{L} = (\sigma_d(T_j))^{-1}$, 其中 $\sigma_d(T_j)$ 是 $T_j$ 的最小特征值, 对充分小的 $\varepsilon$, 它有仅依赖 $n,d,\gamma$ 的下界 ($\|S_j^{-1}\|$ 有上界). 同理,

$$
|g(y) - g(x) - Dg(x)(y - x)| \le \|S_j^{-1}\|_\mathcal{L} \varepsilon |y - x|, \quad \forall x,y \in F_j.
$$

因此对充分小的 $\varepsilon > 0$, 我们可以利用引理(4.24)得到

$$
\frac{(1 - 2\tilde{\varepsilon})^{n-d}}{1 + c\tilde{\varepsilon}} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap g^{-1}\{y\}) \, dy \le \int_{F_j} J(Dg(x)^*) \, dx
\le \frac{1}{1 - c\tilde{\varepsilon}} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap g^{-1}\{y\}) \, dy.
\quad \text{(4.36)}
$$

其中 $\tilde{\varepsilon} = C\varepsilon$, 其中 $C$ 仅依赖 $n,d,\gamma$.

注意到

$$
\int_{F_j} J(Dg(x)^*) \, dx = (\det S_j)^{-1} \int_{F_j} J(Df(x)^*) \, dx
$$

以及换元法验证 (注意 $g^{-1}\{y\} = f^{-1}\{S_jy\}$)

$$
\begin{aligned}
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap g^{-1}\{y\}) \, dy &= \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap f^{-1}\{S_jy\}) \, dy \\
&= (\det S_j)^{-1} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap f^{-1}\{z\}) \, dz,
\end{aligned}
$$

我们可以将(4.36)中的 $g$ 替换成 $f$ 得到

$$
\frac{(1 - 2\tilde{\varepsilon})^{n-d}}{1 + c\tilde{\varepsilon}} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap f^{-1}\{y\}) \, dy \le \int_{F_j} J(Df(x)^*) \, dx
\le \frac{1}{1 - c\tilde{\varepsilon}} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(F_j \cap f^{-1}\{y\}) \, dy.
\quad \text{(4.37)}
$$

对 $j$ 求和得到

$$
\frac{(1 - 2\tilde{\varepsilon})^{n-d}}{1 + c\tilde{\varepsilon}} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy \le \int_A J(Df(x)^*) \, dx
\le \frac{1}{1 - c\tilde{\varepsilon}} \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy.
$$

最后令 $\varepsilon \to 0$ 得到余面积公式(4.23).

**情形二: $A \subset \mathcal{D} \setminus \mathcal{D}_+$.** 此时 $J(Df(x)^*) = 0$ 在 $A$ 上成立, 余面积公式的右端为零. 分解到方块上我们仍然证明 $m(A) < \infty$. 与面积公式时的证明类似我们构造辅助函数在高维空间中应用情形一。对每个 $\varepsilon > 0$, 考虑函数

$$
F: \mathbb{R}^{n+d} \to \mathbb{R}^d, \quad F(x,z) = f(x) + \varepsilon z.
$$

注意到 $F \in \text{Lip}(\mathbb{R}^{n+d}, \mathbb{R}^d)$, $[F]_{\text{Lip}} \le C([f]_{\text{Lip}} + \varepsilon)$. 我们计算

$$
DF(x,z) = \begin{bmatrix} Df(x) & \varepsilon \mathbf{I}_d \end{bmatrix}, \quad x \in A, z \in \mathbb{R}^d.
$$

从而

$$
DF(x,z)DF(x,z)^* = Df(x)Df(x)^* + \varepsilon^2 \mathbf{I}_d, \quad \forall x \in A, z \in \mathbb{R}^d.
$$

由此可得

$$
\varepsilon^{2d} \le \det DF(x,z)DF(x,z)^* \le C\varepsilon^2, \quad \forall x \in A, z \in \mathbb{R}^d.
$$

其中 $C$ 仅依赖维数, 特别的, $J(DF(x,z)) > 0$ 在 $A \times [-1,1]^d$ 上成立, 并且 $J(DF(x,z)) \le C\varepsilon$. 因此对 $F$, $A \times [-1,1]^d \subset \mathbb{R}^{n+d}$ 满足情形一, 可以利用该（该情形下已然成立的）余面积公式得到

$$
\int_{A \times [-1,1]^d} J(DF(x,z)) \, dxdz = \int_{\mathbb{R}^d} \mathcal{H}^{n+d-d}((A \times [-1,1]^d) \cap F^{-1}\{y\}) \, dy.
\quad \text{(4.38)}
$$

注意: 仿照引理4.23中第一步的证明, 可以证明对 $E \subset \mathbb{R}^{n+d}$, 有

$$
\int_{\mathbb{R}^d} \mathcal{H}^{n-d}(E \cap \Pi^{-1}\{p\}) \, dp \le C(n,d)\mathcal{H}^n(E),
$$

其中 $\Pi: \mathbb{R}^n \times \mathbb{R}^d \to \mathbb{R}^d$ 是到第二部分坐标的投影, $C(n,d)$ 是仅依赖 $n,d$ 的常数. 请自行验证!

因此对每个 $y \in F(A \times [-1,1]^d)$, 我们有

$$
C(n,d)\mathcal{H}^n((A \times [-1,1]^d) \cap F^{-1}\{y\}) \ge \int_{\mathbb{R}^d} \mathcal{H}^{n-d}((A \times [-1,1]^d) \cap F^{-1}\{y\} \cap \Pi^{-1}\{p\}) \, dp.
\quad \text{(4.39)}
$$

注意右端的积分实际上是在 $[-1,1]^d$ 上. 我们注意到, 对每个 $y \in \mathbb{R}^d$,

$$
\begin{aligned}
(A \times [-1,1]^d) \cap F^{-1}\{y\} &= \{(x,z) \in A \times [-1,1]^d : f(x) = y - \varepsilon z\} \\
&= \{(x,z) \in A \times [-1,1]^d : x \in f^{-1}\{y - \varepsilon z\}\}.
\end{aligned}
$$

因此对每个 $p \in \mathbb{R}^d$, 和 $y \in F(A \times [-1,1]^d)$, 有

$$
(A \times [-1,1]^d) \cap F^{-1}\{y\} \cap \Pi^{-1}\{p\} = A \cap f^{-1}\{y - \varepsilon p\},
$$

结合(4.38)(4.39)和 $J(DF^*) \le C\varepsilon$ 得到 (注意下式左端的 $C$ 已经改变, 但仅依赖 $n,d$)

$$
\begin{aligned}
C\varepsilon m(A) &\ge \int_{\mathbb{R}^d} \left( \int_{[-1,1]^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y - \varepsilon p\}) \, dp \right) dy \\
&= \int_{[-1,1]^d} \left( \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y - \varepsilon p\}) \, dy \right) dp \\
&= 2^d \int_{\mathbb{R}^d} \mathcal{H}^{n-d}(A \cap f^{-1}\{y\}) \, dy.
\end{aligned}
$$

这里第二行交换了积分顺序, 第三行是对 $y$ 的积分时进行了换元 $\tilde{y} = y - \varepsilon p$. 令 $\varepsilon \to 0$ 就证明了余面积公式两端均为零从而成立.

**情形三: $A \subset \mathcal{D}^\complement$.** 根据 Rademacher 定理, $A$ 为零测集从而余面积公式左端为零. 利用引理4.23, 余面积公式右端也为零, 从而公式成立. $\square$
# 4.4 $\mathbb{R}^n$ 中的 $C^1$ 微分子流形的 Hausdorff 维数和测度

我们在分析二中介绍了 $\mathbb{R}^n$ 中的微分子流形的概念，称 $M \subset \mathbb{R}^n$ 是一个 $k$ 维 $C^1$ 子流形，其中 $0 \le k \le n$ 是非负整数，如果对任意的 $p \in M$，存在 $p$ 的开邻域 $U \subset \mathbb{R}^n$ 和 $C^1$ 微分同胚 $\Phi: U \to \Phi(U)$，使得 $\Phi(M) = \mathbb{R}^k \times \{0\}$。一个等价的刻画是通过局部坐标卡。特别的，对每个 $p$ 存在坐标卡 $(V, f)$，$V \subset \mathbb{R}^k$ 是开集，$f: V \to \mathbb{R}^n$ 是一个 $C^1$ 嵌入 ($f \in C^1$，并且 $df$ 处处满秩)。另外，利用隐函数定理我们还知道，局部的，$U \cap M$ 可以视作一个 $\phi: A \subset \mathbb{R}^k \to \mathbb{R}^{n-k}$ 的 $C^1$ 函数的图像。由于子流形可以写成至多可数个这样的局部的并，根据上一节最后的结论，我们知$\mathbb{R}^n$ 中的 $k$ 维子流形的 *Hausdorff* 维数正是 $k$。

我们再来考察 $k$ 维子流形 $M \subset \mathbb{R}^n$ 的*Hausdorff* 测度，我们来验证它正是我们在分析二中通过（局部）参数化引入的子流形测度。

首先我们说明在 $\mathbb{R}^n$ 上，我们定义了 $s$ 维 Hausdorff（外）测度 $\mathcal{H}^s$, $s \in [0, \infty)$。将它限制在 $M \subset \mathbb{R}^n$ 上，我们就得到 $M$ 上的所有 $s$ 维外测度。具体的，如果我们记 $\mathcal{H}^s|_M$ 是

$$
\mathcal{H}^s|_M(E) = \mathcal{H}^s(E \cap M), \quad E \subset \mathbb{R}^n.
$$

定义 $\mathcal{H}^s_M$ 为子度量空间 $(M, d|_M)$ 上的 $s$ 维 Hausdorff 外测度：

$$
\begin{aligned}
\mathcal{H}^s_M(A) &= \lim_{\delta \to 0} \mathcal{H}^s_{M,\delta}(A) = \sup_{\delta > 0} \mathcal{H}^s_{M,\delta}(A), \\
\mathcal{H}^s_{M,\delta}(A) &= \inf\{\sum_{j=1}^\infty \alpha(s)(\frac{1}{2}\text{diam} C_j)^s \mathbf{1}_{C_j \neq \varnothing} : \{C_j\} \subset M \text{ 覆盖 } A \text{ 且非空的 } C_j \text{ 满足} \text{diam}_M C_j \le \delta\}.
\end{aligned}
$$

不难验证，作为外测度，

$$
\mathcal{H}^s|_M(A) = \mathcal{H}^s_M(A) = \mathcal{H}^s(A), \quad \forall A \subset M.
$$

因此为了记号的方便，我们不区分 $\mathcal{H}^s$ 和 $\mathcal{H}^s_M$，并且上式告诉我们这是合理的。由于 $M$ 本身是 $\mathbb{R}^n$ 中的 Borel 集（为什么？），因此 $(M, \mathscr{B}_M, \mathcal{H}^s)$ 又是 $M$ 上的一个 Borel 测度。我们来证明：

$(M, \mathscr{B}_M, \mathcal{H}^k)$ 正是 $k$ 维子流形 $M$ 上的子流形测度。

**注记**。注意到 $\mathcal{H}^k$ 作为 $k$ 维子流形 $M$ 上的测度的定义是更加“内蕴”的，不依赖于 $M$ 的参数化。分析二中引入的子流形测度是通过参数化定义的，但是我们证明了它又不依赖于参数化（不同的参数化给出同样的测度与积分）。我们接下来的讨论实际上重建了分析二中的定义以及证明了它的不变性。

$\mathbb{R}^n$ 中最简单的 $k$ 维子流形是其中的 $k$ 维子空间，即 $M = \text{ran} T$, $T \in \mathcal{L}(\mathbb{R}^k, \mathbb{R}^n)$ 是满秩矩阵。我们在分析二中正是分析出如果将 $\text{ran} T$ 视为 $\mathbb{R}^k$(通过一个等距线性同构)，则 $\text{ran} T$ 中的集合 $T(A)$, $A \subset \mathbb{R}^k$, 应被赋予测度

$$
J(T) m_{\mathbb{R}^k}(A).
$$

其中 $J(T) = \sqrt{\det T^*T}$, 这里 $T^*$ 是 $T$ 的转置（我们将 $T$ 等价于一个 $n \times k$ 矩阵）。

接下来一个引理说明在这个简单情形下，Hausdorff 测度即为如上期待的测度。

---

## 引理 4.11

假设 $T \in \mathcal{L}(\mathbb{R}^k, \mathbb{R}^n)$, $1 \le k \le n$ 是正整数，则对任意的 Borel 集 $E \subset \mathbb{R}^k$, 有

$$
\mathcal{H}^k(T(E)) = J(T)\mathcal{H}^k(E). \tag{4.9}
$$

**n.b.** 注意，即便 $T$ 不满秩，等式也成立，并且有意义：对于 $k > \text{rank} T$, $\mathcal{H}^k(T(\mathbb{R}^k)) = 0$.

**证明**: 当 $k=n$ 时，欲证等式即是 $m_{\mathbb{R}^n}(T(E)) = |\det T| m_{\mathbb{R}^n}(E)$。这是我们前面证过的结论（定理 1.74）。

当 $1 \le k < n$ 时，我们可以取正交矩阵 $R \in O_n(\mathbb{R})$, 使得 $S = R^*T$ 将 $\mathbb{R}^k$ 映到 $\mathbb{R}^k \times \{0_{\mathbb{R}^{n-k}}\}$. 例如取 $R$ 的前 $\text{rank}(T)$ 列是 $\text{ran} T$ 的一组标准正交基，并将它们补足为 $\mathbb{R}^n$ 的一组标准正交基作为 $R$ 的列。注意到

$$
J(S) = J(T), \quad T(E) = RS(E), \quad \mathcal{H}^k(T(E)) = \mathcal{H}^k(RS(E)) = \mathcal{H}^k(S(E)).
$$

我们将 $\mathbb{R}^k \times \{0_{\mathbb{R}^{n-k}}\}$ 等同于 $\mathbb{R}^k$. 较真地，取标准投影 $P: \mathbb{R}^n \to \mathbb{R}^k$, 则 $P$ 是 $\mathbb{R}^k \times \{0\}$ 到 $\mathbb{R}^k$ 的等距同构，从而(4.8)告诉我们 $\mathcal{H}^k(PA) = \mathcal{H}^k(A)$ 对 $A \subset \mathbb{R}^k \times \{0\}$ 成立。从而，

$$
\mathcal{H}^k(S(E)) = \mathcal{H}^k(PS(E)), \quad PS \in \mathcal{L}(\mathbb{R}^k, \mathbb{R}^k).
$$

这给出

$$
\mathcal{H}^k(S(E)) = J(PS)\mathcal{H}^k(E), \quad \text{而} \quad J(PS) = \sqrt{\det (S^*P^*PS)} = J(S) = J(T).
$$

证明完毕。
$\square$

由于我们可以将流形分成可数多局部的并，以下我们仅考虑其中的一个，也就是假设 $M = f(V)$, $V \subset \mathbb{R}^k$ 是 $\mathbb{R}^k$ 中的一个（非空）开集，$f: V \to \mathbb{R}^n$ 是一个 $C^1$ 映射，并且 $df$ 处处满秩。我们证明如下重要的定理。

---

## 定理 4.12 (Hausdorff 测度作为子流形测度)

假设 $V \subset \mathbb{R}^k$, $M \subset \mathbb{R}^n$ 和 $f: V \to M$ 如上 (特别的，$f$ 是 $C^1$-单射，$Df$ 处处满秩)，则有：

(i) $f(\mathscr{B}_V) = \mathscr{B}_M$. 特别的，对任意的 Borel 集 $A \subset V$, $f(A)$ 是 $\mathbb{R}^n$ 中的 Borel 集（从而也是 $M$ 中的 Borel 集。

(ii) 对任意的 Borel 集 $A \subset V$,

$$
\mathcal{H}^k(f(A)) = \int_A J(Df)(x) d\mathcal{H}^k \tag{4.10}
$$

(iii) 对任意的非负或者 $\mathcal{H}^k$ 可积的 Borel 可测的函数 $g: M \to \mathbb{R}$, 有

$$
\int_{f(V)} g(p) \, d\mathcal{H}^k(p) = \int_V (g \circ f)(x) J(Df)(x) d\mathcal{H}^k(x). \tag{4.11}
$$

这里 $Df(x)$ 是 $f$ 的 Jacobi 矩阵，$J(Df(x)) = \sqrt{\det Df(x)^* Df(x)}$. 对矩阵 $T$, $T^*$ 表示其转置。

**n.b.** 注意，等式右端的 $\mathcal{H}^k$ 就是 $\mathbb{R}^k$ 上的 Lebesgue 测度。因此，命题 (ii) 的等式(4.10)正是说明了 $M$ 上的 Hausdorff 测度正是分析二中的子流形测度。等式 (iii) 中左端的 $\mathcal{H}^k$ 是 $M$ 上的测度。

定理的证明用到如下事实：

---

## 引理 4.13

假设 $V \subset \mathbb{R}^k$, $M \subset \mathbb{R}^n$ 和 $f: V \to M$ 如上, $k = \dim M$. 则对任意的 $\alpha > 1$, 存在 $V$ 中的一列两两不交的 Borel 集 $\{B_j\}_{j=1}^\infty$, 一列线性映射 $\{T_j\}_{j=1}^\infty \subset \mathcal{L}(\mathbb{R}^k, \mathbb{R}^n)$, 使得

(0) $V = \sqcup_{j=1}^\infty B_j$;

(1)

$$
\frac{1}{\alpha}|T_j z| \le |Df(x)z| \le \alpha|T_j z|, \quad \forall z \in \mathbb{R}^k, \forall x \in B_j \tag{4.12}
$$

(2)

$$
\frac{1}{\alpha}|T_j(y - x)| \le |f(x) - f(y)| \le \alpha|T_j(y - x)|, \quad \forall x,y \in B_j. \tag{4.13}
$$

我们先利用引理来证明定理。

---

### 定理 4.12 的证明

先证明参数化映射 $f$ 将 $V$ 中的 Borel 集映到 $\mathbb{R}^n$(或者说 $M$) 中的 Borel 集。注意到由于 $f$ 连续，从而 $f^{-1}(B) \in \mathscr{B}_V$ 对所有 Borel 集 $B \subset M$ 成立，从而 $\mathscr{B}_M \subset f(\mathscr{B}_V)$。因此只需证明，对所有 Borel 集 $A \subset V$, $f(A)$ 是 $M$ 中的 Borel 集。为此，令

$$
\mathscr{E} = \{E \subset V : f(E) \in \mathscr{B}_M\}.
$$

也就是说 $\mathscr{E} = f^{-1}(\mathscr{B}_M)$. 则 $\mathscr{E}$ 是 $V$ 上的一个 $\sigma$-代数。

我们知道开集 $V$ 是 $\sigma$-紧的（它可以写成闭方体的可数并），从而对任意的 $V$ 中闭集 $A$, $A$ 也是 $\sigma$-紧的。由于 $f$ 连续，紧集在 $f$ 下的像仍为紧集，从而 $f(A)$ 也是 $\sigma$-紧的，从而 $f(A)$ 是 Borel 集（是 $F_\sigma$ 集）。这证明了 $A \in \mathscr{E}$. 因此 $\mathscr{B}_V = \sigma(A) \subset \sigma(\mathscr{E}) = \mathscr{E}$. 这就证明了所有 Borel 集在 $f$ 下的像仍为 $M$ 中 Borel 集，从而证明了 (i)。

再证明 Hausdorff 测度公式(4.10)。对任意的 $\alpha > 1$, 取引理中的 $\{B_j\}, \{T_j\}$. 令 $A_j = A \cap B_j$. 则 $A = \sqcup_j A_j$, 由于 $f$ 是单射 $f(A) = \sqcup_j f(A_j)$.

对每个 $j$, 和 $x \in A_j$, 根据(4.12)有

$$
\alpha^{-1}|T_j z| \le |Df(x)z| \le \alpha|T_j z|, \quad z \in \mathbb{R}^k.
$$

因此有

$$
\alpha^{-1}|T_j(y - z)| \le |Df(x)(y - z)| \le |\alpha T_j(y - z)|, \quad \forall y,z \in E, \forall E \subset V.
$$

因此根据命题4.9以及 Hausdorff 测度的伸缩性质有

$$
\alpha^{-k} \mathcal{H}^k(T_j(E)) \le \mathcal{H}^k(Df(x)(E)) \le \alpha^k \mathcal{H}^k(T_j(E)), \quad \forall E \subset V.
$$

取 $E \subset V$ 正 Lebesgue 可测集, 注意到 $T_j$ 和 $Df(x)$ 都是 $\mathbb{R}^k \to \mathbb{R}^n$ 的线性映射，并利用(4.9)由上式得到

$$
\alpha^{-k} J(T_j) \le J(Df(x)) \le \alpha^k J(T_j), \quad \forall x \in A_j.
$$

又由(4.13)知

$$
\alpha^{-1}|T_j z - T_j z'| \le |f(z) - f(z')| \le \alpha|T_j z - T_j z'|, \quad \forall z,z' \in A_j.
$$

因此利用命题4.9得到

$$
\alpha^{-k} \mathcal{H}^k(T_j(A_j)) \le \mathcal{H}^k(f(A_j)) \le \alpha^k \mathcal{H}^k(T_j(A_j)), \quad \forall j.
$$

再利用(4.9)将 $\mathcal{H}^k(T_j(A_j))$ 写成 $J(T_j)\mathcal{H}^k(A_j)$, 得到

$$
\alpha^{-k} J(T_j)\mathcal{H}^k(A_j) \le \mathcal{H}^k(f(A_j)) \le \alpha^k J(T_j)\mathcal{H}^k(A_j), \quad \forall j.
$$

综上得到

$$
\begin{aligned}
\frac{1}{\alpha^{2k}} \mathcal{H}^k(f(A_j)) &\le \frac{1}{\alpha^k} J(T_j)\mathcal{H}^k(A_j) = \int_{A_j} \frac{1}{\alpha^k} J(T_j) \, d\mathcal{H}^k \\
&\le \int_{A_j} J(Df(x)) \, d\mathcal{H}^k \le \int_{A_j} \alpha^k J(T_j) \, d\mathcal{H}^k \\
&= \alpha^k J(T_j)\mathcal{H}^k(A_j) \le \alpha^{2k} \mathcal{H}^k(f(A_j)).
\end{aligned}
$$

对 $j$ 求和得到

$$
\alpha^{-2k} \mathcal{H}^k(f(A)) \le \int_A J(Df(x)) \, d\mathcal{H}^k(x) \le \alpha^{2k} \mathcal{H}^k(f(A)).
$$

令 $\alpha \to 1$ 得到 (ii).

最后证明 (iii) 中的结论。只需应用典型方法: (ii) 和 (i) 意味着(4.11)对 $g = \mathbf{1}_E$, $E \in \mathscr{B}_M$, 成立。确实 $E = \mathbf{1}_{f(f^{-1}E)}$ 而 $f^{-1}E \in \mathscr{B}_V$. 利用 MCT 知(4.11)对非负可测函数成立，利用 DCT 知它对可积函数成立。
$\square$

最后我们来证明引理。

---

### 引理 4.13 的证明

我们取 $\mathcal{L}(\mathbb{R}^k, \mathbb{R}^n)$ 的一个可数稠密子集 $\mathbb{M}$, 例如取其所有元素都是有理数的 $n \times k$ 矩阵的全体；取开集 $V$ 中的一个可数稠密子集 $\mathbb{V}$. 给定 $\alpha > 1$, 先取 $\beta \in (1, \alpha)$, 再取 $\varepsilon > 0$ 使得 (为了取得一些 $\varepsilon$-空间)

$$
\frac{1}{\alpha} + \varepsilon < \frac{1}{\beta} < 1 < \beta < \alpha - \varepsilon.
$$

对每个 $T \in \mathbb{M}$ 和 $m \in \mathbb{N}^*$, 考虑条件

$$
\beta^{-1}|Tz| \le |Df(x)z| \le \beta|Tz|, \quad \forall z \in \mathbb{R}^k \tag{4.14}
$$

和

$$
\alpha^{-1}|Tx - Ty| \le |f(x) - f(y)| \le \alpha|Tx - Ty|, \quad \forall y \in V \text{ 且} |x - y| \le \frac{1}{m}. \tag{4.15}
$$

定义集合

$$
E(T,m) := \{x \in V : \text{(4.14)和(4.15)对 } x,T,m \text{ 成立}\}
$$

注意到，由于 $Df$, $f$ 和 $T$ 都是连续映射，我们可以将条件降低为等价条件

$$
\beta^{-1}|Tz| \le |Df(x)z| \le \beta|Tz|, \quad \forall z \in \mathbb{Q}^k \tag{4.16}
$$

和

$$
\alpha^{-1}|Tx - Ty| \le |f(x) - f(y)| \le \alpha|Tx - Ty|, \quad \forall y \in \mathbb{V} \text{ 且} |x - y| \le \frac{1}{m}. \tag{4.17}
$$

又因为 $Df,f,T$ 连续，我们知 $E(T,m)$ 是 Borel 可测集。确实，对于每个固定的 $z \in \mathbb{Q}^k$ 和 $y \in \mathbb{V}$, 满足这些条件的 $x$ 组成的集合是 Borel 集，而 $E(T,m)$ 是这些集合的一些可数操作。并且，对固定的 $E(T,m)$, 我们还可以将 $E(T,m)$ 分解为至多可数个直径不超过 $1/m$ 的两两不交的 Borel 集的并 $\cup_i E(T,m,i)$. (细节留作练习) 因此，我们只需证明 $\{E(T,m) : T \in \mathbb{M}, m \in \mathbb{N}^*\}$ 覆盖了 $V$, 则 $V = \sqcup \{E(T,m,i)\}$ 是一列 Borel 集的不交并，对每个 $j \sim (T,m,i)$, 令 $B_j = E(T,m,i)$ 令 $T_j$ 为其中的 $T$ 即可。(4.12)自然成立，(4.13)也成立因为 $x,y \in B_j$ 满足 $|x-y| \le 1/m$.

我们证明 $\{E(T,m) : T \in \mathbb{M}, m \in \mathbb{N}^*\}$ 覆盖 $V$. 任取 $x \in V$, $Df(x)$ 满秩，从而 $\delta_0 = \inf\{|Df(x)\hat{z}| : |\hat{z}| = 1\}$ 严格大于 0. 取 $0 < \delta < (\beta - 1)\delta_0$ 并且 $\delta < (1 - \beta^{-1})\delta_0$. 取 $T \in \mathbb{M}$ 使得 $\|T - Df(x)\|_{\mathcal{L}(\mathbb{R}^k, \mathbb{R}^n)} < \delta$. 我们得到, 对所有的 $z \in \mathbb{R}^k$,

$$
\begin{aligned}
|Tz| &\le |Tz - Df(x)z| + |Df(x)z| \le \delta|z| + |Df(x)z| \\
&\le (\beta - 1)\delta_0|z| + |Df(x)z| \le (\beta - 1)|Df(x)z| + |Df(x)z| = \beta|Df(x)z|.
\end{aligned}
$$

这里第四个不等号用到 $\delta_0|z| \le |Df(x)z|$ 对所有 $z$ 成立。类似的，注意到 $-\delta > -\delta_0(1 - \beta^{-1})$ 和 $-\delta_0|z| \ge -|Df(x)z|$,

$$
\begin{aligned}
|Tz| &\ge -|Tz - Df(x)z| + |Df(x)z| \ge -\delta|z| + |Df(x)z| \\
&\ge -(1 - \beta^{-1})\delta_0|z| + |Df(x)z| \ge -(1 - \beta^{-1})|Df(x)z| + |Df(x)z| = \beta^{-1}|Df(x)z|.
\end{aligned}
$$

因此条件(4.14)对 $x,T$ 成立。注意到该条件又给出 $T$ 满秩.

取定 $T$ 如上, $T$ 满秩, 令 $\eta = \inf\{|T\hat{z}| : |\hat{z}| = 1\}$ 则 $\eta > 0$. 由于 $f$ 在 $x$ 处可微, 存在 $m \in \mathbb{N}^*$ 足够大使得 $|y - x| \le 1/m$ 时

$$
|f(y) - f(x) - Df(x)(y - x)| \le \eta\varepsilon|y - x|.
$$

从而对任意的 $y \in V$ 且 $|x - y| \le 1/m$, 有

$$
\begin{aligned}
|f(x) - f(y)| &\le |Df(x)(y - x)| + \eta\varepsilon|y - x| \le \beta|T(y - x)| + \eta\varepsilon|y - x| \\
&\le \beta|T(y - x)| + \varepsilon|T(y - x)| \le \alpha|T(y - x)|.
\end{aligned}
$$
这里用到 $\eta|z| \le |Tz|$ 对所有 $z$ 成立。类似的，

$$
\begin{aligned}
|f(x) - f(y)| &\ge |Df(x)(y - x)| - \eta\varepsilon|y - x| \ge \beta^{-1}|T(y - x)| - \eta\varepsilon|y - x| \\
&\ge \beta^{-1}|T(y - x)| - \varepsilon|T(y - x)| \ge \alpha^{-1}|T(y - x)|.
\end{aligned}
$$

这就验证了 $x, T, m$ 满足条件(4.15)。从而对如上所选的 $T \in \mathbb{M}$ 和 $m \in \mathbb{N}^*$, 得到 $x \in E(T, m)$. 这就完成了证明。
$\square$

下次课我们将定理中的结论推广到 $f$ 是 $\mathbb{R}^k$ 中子集到 $\mathbb{R}^n$ 上的 Lipschitz 映射的情形，推广后的公式称为 Area 公式 (Area formula)。我们需要处理的难点是：Lipschitz 函数与可微函数之间的联系，以及处理 $f$ 不是单射的情形。
# 4.5 Area 公式

我们将 $\mathbb{R}^n$ 中 $C^1$ 子流形上的测度的参数化表示公式推广到更一般的情形，考虑映射 $f: A \subset \mathbb{R}^d \to \mathbb{R}^n$，其中 $d \le n$，$f$ 是 Lipschitz 函数。我们证明如下重要的**面积公式**(Area formula)。

**定理 4.14 (Area formula).** 假设 $f : \mathbb{R}^d \to \mathbb{R}^n$ 是一个局部 $Lipschitz$ 函数，$1 \le d \le n$，记 $M = f(\mathbb{R}^d)$，则对任意的 $Lebesgue$ 可测集 $A \subset \mathbb{R}^d$，有：

(i) $f(A) \subset \mathbb{R}^n$ 是 $\mathcal{H}^d$-可测集（即 $\mathbb{R}^n$ 或 $M$ 上的外测度 $\mathcal{H}^d$ 确立的 $\sigma$-代数中的元素）。特别的，$M$ 是 $\mathcal{H}^d$-可测的。

(ii) $p \mapsto \mathcal{H}^0(A \cap f^{-1}(\{p\}))$ 是 $\mathcal{H}^d(M)$-可测函数。

(iii) **面积公式**成立：
$$
\int_M \mathcal{H}^0(f^{-1}(\{p\}) \cap A) \, d\mathcal{H}^d(p) = \int_A J(Df(x)) \, d\mathcal{H}^d(x).
\quad (4.18)
$$

**n.b.** 在面积公式定理的叙述中隐含了：$f \in \mathrm{Lip}(\mathbb{R}^d, \mathbb{R}^n)$, $d \le n$, 则 $Df$ 对几乎处处的 $x \in \mathbb{R}^d$ 有定义，从而 $J(Df(x)) := \sqrt{\det(Df(x))^* Df(x)} \ge 0$ 与子流形测度时的定义相同。我们需要证明这一点。

另外，我们不要求 $f$ 为单射，因此对 $p \in M = f(\mathbb{R}^d)$, $f^{-1}(\{p\})$ 不一定是单点集。为了记号方便，我们将 $\{p\}$ 的逆像记为 $f^{-1}(p)$。当 $f$ 为单射时，这与 $f^{-1}$ 在 $p$ 点的值相同。

由于 $\mathcal{H}^d$ 在 $\mathbb{R}^d$ 上就是 Lebesgue 测度 $m = m_d$，而 $\mathcal{H}^0$ 是计数测度，因此面积公式又可以写成
$$
\int_{\mathbb{R}^n} \mathrm{card}(f^{-1}(\{p\}) \cap A) \, d\mathcal{H}^d(p) = \int_A J(Df(x)) \, dx.
$$
注意左端的积分中被积函数是支在 $f(A) \subset M$ 上的，因此上式中左端积分区域写成 $\mathbb{R}^n$, $M$ 或者 $f(A)$ 没有影响。另外注意，(i)(ii) 中的结论不需要 $d \le n$，见下面的引理[4.17]。

## 4.5.1 Radmacher 定理

首先我们总可以假设 Lipschitz 函数 $f$ 是定义在开集甚至是全空间上的。这是因为我们有如下的延拓定理。

**命题 4.15 (Lipschitz 函数的延拓).** 假设 $A \subset \mathbb{R}^d$, $f : A \to \mathbb{R}^n$ 是一个 $Lipschitz$ 函数，则存在 $g \in \mathrm{Lip}(\mathbb{R}^d, \mathbb{R}^n)$ 使得 $g = f$ 在 $A$ 上成立，并且 $\|g\|_{\mathrm{Lip}} \le \sqrt{n}\|f\|_{\mathrm{Lip}}$。

**证明:** 先考虑 $n=1$。我们定义函数
$$
g(x) = \inf_{y \in A} \left\{ f(y) + [f]_{\mathrm{Lip}} |y - x| \right\}, \qquad x \in \mathbb{R}^d.
$$
我们验证：

(i) $g = f$ 在 $A$ 上成立。

(ii) $g \in \mathrm{Lip}(\mathbb{R}^d, \mathbb{R}^n)$ 并且 $[g]_{\mathrm{Lip}} \le \sqrt{n}[f]_{\mathrm{Lip}}$.

首先，对 $x \in A$, 取 $y=x$ 得到 $g(x) \le f(x)$。另一方面，对任意的 $y \in A$, 有
$$
f(y) + [f]_{\mathrm{Lip}} |y - x| = f(x) + (f(y) - f(x) + [f]_{\mathrm{Lip}} |y - x|) \ge f(x).
$$
对 $y \in A$ 取下确界得到 $g(x) \ge f(x)$。因此 $f = g$ 对 $x \in A$ 成立。

我们再验证 $g$ 是 Lipschitz 函数：由定义，对任意的 $x,y \in \mathbb{R}^k$
$$
\begin{aligned}
g(x) &= \inf_{z \in A} \{ f(z) + [f]_{\mathrm{Lip}} |z - x| \} \le \inf_{z \in A} \{ f(z) + [f]_{\mathrm{Lip}} |z - y| + [f]_{\mathrm{Lip}} |x - y| \} \\
&\le [f]_{\mathrm{Lip}} |x - y| + \inf_{z \in A} \{ f(z) + [f]_{\mathrm{Lip}} |z - y| \} = g(y) + [f]_{\mathrm{Lip}} |x - y|.
\end{aligned}
$$
由于 $x,y$ 角色对称，上式就证明了 $[g]_{\mathrm{Lip}} \le [f]_{\mathrm{Lip}}$.

对于一般的 $n$, 我们对 $f = (f^1, \dots, f^n)$ 的每个分量做如上验证拓即可，因子 $\sqrt{n}$ 也来源于此。

注意，如上构造中只保证了延拓后的 $g$ 满足 $[g]_{\mathrm{Lip}}$ 得到了控制，$\|g\|_\infty$ 未必。实际上如果对所有的 $x \in \mathbb{R}^d$, $\mathrm{dist}(x, A)$ 一致有界，则显然有 $\|g\|_u$ 有界。更一般的情形，只需远离 $A$ 的部分再做一下截断即可，细节留作练习。
$\square$

注意到 $\mathbb{R}^d$ 上 Lipschitz 函数的定义中并不直接涉及到函数的可微性。Rademacher 定理告诉我们：Lipschitz 函数实际上几乎处处可微。回忆，$f : V \to \mathbb{R}^n$ 在 $x \in V$ 处可微的定义是存在线性映射 $L \in \mathcal{L}(\mathbb{R}^d, \mathbb{R}^n)$，使得
$$
|f(y) - f(x) - L(y - x)|_{\mathbb{R}^n} = o(|y - x|_{\mathbb{R}^d}).
$$
根据定义，可微性是一个局部概念；一般我们对 $V$ 是开集的情形定义，但不做此要求时也可以理解，只要 $x$ 是 $V$ 的一个极限点。

实际上，我们已经熟悉了 $d=1$ 时的情形：回忆，$\mathbb{R}$ 上的 Lipschitz 函数是绝对连续的，i.e., $\mathrm{Lip}(\mathbb{R}) \subset \mathrm{AC}(\mathbb{R})$，从而 $f \in \mathrm{Lip}(\mathbb{R})$ 是 $m_1$-几乎处处可微的。接下来我们将此结论推广到 $\mathbb{R}^d$ 上的函数的情形。

**定理 4.16 (Rademacher 定理).** 假设 $f : \mathbb{R}^d \to \mathbb{R}^n$ 是一个局部 $Lipschitz$ 连续函数，则 $f$ 几乎处处可微。具体的，对 $m_d$-几乎处处的 $x$, $f$ 在 $x$ 处可微。

**n.b.** 由前面的延拓定理，Rademacher 定理中的结论对所有局部 Lipschitz 的 $f: A \subset \mathbb{R}^d \to \mathbb{R}^n$ 成立；当然此时的可微性定义稍作调整。

**证明:** 由于我们只需局部地去验证可微性，因此总可以假设 $f$ 是全局 Lipschitz 连续的（例如用在 $B(0, R+1)$ 上为 1 支在 $B(0, R+2)$ 上的 $C^1$ 截断函数来验证 $f$ 在 $B(0, R)$ 上的可微性）。另外，我们不妨假设 $n=1$，因为向量值函数可微当且仅当每个分量函数可微。

**第一步，证明对任意的 $v \in \mathbf{S}^{d-1}$, 方向导数 $D_v f(x)$ 在几乎处处的 $x \in \mathbb{R}^d$ 处存在。**

任取 $v \in \mathbf{S}^{d-1}$。根据定义 $D_v f(x)$ 存在当且仅当
$$
\overline{D_v}f(x) := \limsup_{t \to 0} \frac{f(x + tv) - f(x)}{t}, \quad \underline{D_v}f(x) := \liminf_{t \to 0} \frac{f(x + tv) - f(x)}{t}
$$
满足 $\overline{D_v}f(x) = \underline{D_v}f(x)$; 也就是，
$$
\lim_{t \to 0} \frac{f(x + tv) - f(x)}{t} \quad \text{存在}.
$$
作业一中我们知道由于 $f$ 连续，$\overline{D_v}f$ 和 $\underline{D_v}f$ 都是 Borel 可测函数。

**断言:** $\mathcal{S}_v := \{x \in \mathbb{R}^d : D_v f(x) \text{不存在}, i.e., \overline{D_v}f(x) > \underline{D_v}f(x)\}$ 是 Borel 零测集。

**验证:** 化为一维函数情形。任取 $x \in \mathbb{R}^d$, 考察函数 $\phi(t) = f(x + tv)$. 则 $\phi$ 仍为 Lipschitz 函数，从而是AC函数，从而几乎处处可导，具体的，
$$
\mathcal{H}^1(\mathcal{S}_v \cap (x + \mathbb{R}v)) = 0.
$$
根据 Fubini 定理（采用适当的坐标系后）得到
$$
m_d(\mathcal{S}_v) = \int_{P_v} \mathcal{H}^1(\mathcal{S} \cap (x' + \mathbb{R}v)) \, d_{\mathbb{R}^{d-1}}x' = 0.
$$
这里 $P_v$ 是垂直于 $v$ 的超平面。

**有用结论:** 由此知 $f$ 的 Jacobi 矩阵可以几乎处处定义，在一个 Borel 零测集上赋零值后我们定义了一个**Borel 可测的函数**（取值为矩阵/线性映射）
$$
Df(x) = (\partial_{x_1}f, \partial_{x_2}f, \dots, \partial_{x_d}f)(x) = (\overline{D_{e_1}}f, \dots, \overline{D_{e_d}}f)(x) \mathbf{1}_{\mathcal{D}_{e_1} \cup \cdots \cup \mathcal{D}_{e_d}}(x).
$$
这里 $\mathcal{D}_v = \mathcal{S}_v^\complement$.

**第二步，对每个 $v \in \mathbf{S}^{d-1}$, 证明：$\nabla_v f(x) = v \cdot Df(x)$ 对几乎处处的 $x \in \mathbb{R}^d$ 成立。**

取 Borel 零测集 $E$ 使得对所有 $x \in \mathbb{R}^d \setminus E$, 等式两端对 $x$ 都良好定义。从而等式两端可视为 Borel 可测函数。考虑差商函数
$$
D_v^t f(x) = \frac{f(x + tv) - f(x)}{t}
$$
对于 $x \notin E$, 当 $t \to 0$ 时有 $D_v^t f(x) \to D_v f(x)$. 在 $E$ 外给 $D_v f$ 赋零值从而 $D_v^t f$ 在 $t \to 0$ 时几乎处处收敛到 $D_v f$. 由 Lipschitz 条件还知 $D_v f$ 是一致有界的。

任取函数 $\zeta \in C_c(\mathbb{R}^d)$, 我们注意到
$$
\int_{\mathbb{R}^d} D_v^t f(x) \zeta(x) \, dx = - \int_{\mathbb{R}^d} f(x) D_v^{-t} \zeta(x) \, dx.
$$
当 $t \to 0$ 时 $D_v^{-t} \zeta(x)$ 对所有 $x \in \mathbb{R}^d$ 收敛到 $D_v \zeta(x) = v \cdot D\zeta(x)$. 因此在上式两端取极限 (并用 DCT) 得到
$$
\int_{\mathbb{R}^d} D_v f(x) \zeta(x) \, dx = - \int_{\mathbb{R}^d} f(x) v \cdot D\zeta(x) \, dx.
$$
利用 Fubini 得到
$$
\begin{aligned}
\text{右端} &= - \sum_{j=1}^d \int_{\mathbb{R}^d} f(x_1, \dots, x_d) v^j \frac{\partial}{\partial x_j} \zeta(x) \, dx_1 \dots dx_d \\
&= - \sum_{j=1}^d v^j \int_{\mathbb{R}^{d-1}} \left( \int_{\mathbb{R}} f(\dots, t, \dots) \frac{d}{dt} \zeta(\cdot, t, \dots) \, dt \right) dx' \\
&= \sum_{j=1}^d v^j \int_{\mathbb{R}^{d-1}} \left( \int_{\mathbb{R}} \frac{d}{dt} f(\dots, t, \dots) \zeta(\cdot, t, \dots) \, dt \right) dx' \\
&= \int_{\mathbb{R}^d} v \cdot Df(x) \zeta(x) \, dx.
\end{aligned}
$$
这里我们在第二行将 $\partial_{x_j} \zeta$ 视为对一元函数 $t \mapsto \zeta(\dots, t, \dots)$ 的导数，其中 $\zeta$ 的第 $j$ 个变元 $t$ 在 $\mathbb{R}$ 上变动，其他位置固定。第三行应用了分部积分，这是合法的，由于 $f$ 固定其他变元后是关于 $t$ 的绝对连续函数，从而可分部分积分（见第 13 讲）。

最后，由于 $D_v f$ 和 $v \cdot Df$ 都是有界函数，上式告诉我们 $D_v f = v \cdot Df$ 应当几乎处处成立（为什么？请自行写清楚细节。这是分析中常用的一个技巧。）.

**第三步，证明 $f$ 几乎处处可微。**

取 $\mathbf{S}^{d-1}$ 的一个可数稠密子集 $\mathcal{S}$. 利用前面的结论，$D_v f(x) = v \cdot Df(x)$ 在一个零测集 $E$ 外处成立。任取 $x \in \mathbb{R}^d \setminus E$, 考察映射
$$
Q(t,v) := \frac{f(x + tv) - f(x)}{t} - v \cdot Df(x), \qquad t \in (-1,1), v \in \mathbf{S}^{d-1}.
$$
我们有
$$
Q(t,v) - Q(t,v') = \frac{f(x + tv) - f(x + tv')}{t} + (v' - v) \cdot Df(x).
$$
利用 Lipschitz 条件有 $\|Df\|_{\mathcal{L}} \le \sqrt{d} [f]_{\mathrm{Lip}}$
$$
|Q(t,v) - Q(t,v')| \le C [f]_{\mathrm{Lip}} |v - v'|, \qquad \forall t \in (-1,1), v, v' \in \mathbf{S}^{d-1}.
$$
任取 $\varepsilon > 0$, 首先可取 $\mathcal{S}$ 的一个**有限**子集 $\{v_j\}_{j=1}^N \subset \mathcal{S}$ 使得
$$
\forall v \in \mathbf{S}^{n-1}, \exists j \in \{1, \dots, N\} \text{ 使得 } |v - v_j| < \frac{\varepsilon}{2C[f]_{\mathrm{Lip}}}.
$$
由于 $N$ 有限，并且 $Q(t, v_j) \to 0$ 在 $t \to 0$ 时成立，对此前的 $\varepsilon > 0$, 存在 $\delta > 0$, 使得
$$
|Q(t, v_j)| \le \frac{\varepsilon}{4}, \forall j = 1, \dots, N.
$$
因此，对任意的 $y \in \mathbb{R}^d$, $0 < |x-y| < \delta$, 记 $v = (y-x)/|y-x|$, 记 $t = |y-x|$, 则存在 $j \in \{1, \dots, N\}$ 使得
$$
\left| \frac{f(y) - f(x) - Df(x) \cdot (y - x)}{|y - x|} \right| = |Q(t,v)| \le |Q(t, v_j)| + C[f]_{\mathrm{Lip}} |v - v'| < \varepsilon.
$$
这就完成了证明。
$\square$

接下来我们证明面积公式。先将其中的可测性质归为一个引理。

**引理 4.17.** 假设 $f : \mathbb{R}^d \to \mathbb{R}^n$ 是一个 $Lipschitz$ 函数。记 $M = f(\mathbb{R}^d)$. 对任意的 $Lebesgue$ 可测集 $A \subset \mathbb{R}^d$, 有：

(i) $f(A)$ 是 $\mathcal{H}^d$-可测的;

(ii) 函数 $p \mapsto \mathcal{H}^0(A \cap f^{-1}(p))$ 是 $\mathcal{H}^d(M)$-可测的;

(iii)
$$
\int_M \mathcal{H}^0(A \cap f^{-1}(p)) \, d\mathcal{H}^d(p) \le ([f]_{\mathrm{Lip}})^d m_d(A).
$$

**n.b.** 注意引理中没有要求 $d \le n$.

**注记.** 引理中结论 (iii) 告诉我们，对 $\mathcal{H}^d_M$-几乎处处的 $p \in M = f(\mathbb{R}^d)$, 其逆像 $f^{-1}(p)$ 是至多可数的。这并不显然。

**证明:** 先证明 $f(A)$ 是 $\mathcal{H}^d$-可测的。注意这在 $d \le n$ 时不是完全显然的。不妨设 $A$ 有界。根据正则性，存在 $A$ 中的一列紧集 $\{K_i\}$, $K_i \subset A$, 使得
$$
m(K_i) \ge m(A) - \frac{1}{i}, \quad i = 1,2,\dots.
$$
注意到 $F := \cup_{i=1}^\infty K_i \subset A$, $f(\cup_{i=1}^\infty K_i) \subset f(A)$, 以及 $f(\cup_{i=1}^\infty K_i) = \cup_{i=1}^\infty f(K_i)$. 由于 $f$ 连续，$f(K_i)$ 仍是紧集从而 $f(F)$ 是 Borel 可测集。故：
$$
f(F) \subset f(A), \quad f(A) \setminus f(F) \subset f(A \setminus F), \quad m_d(A \setminus F) = 0.
$$
利用(4.6)得到
$$
\mathcal{H}^d(f(A) \setminus f(F)) \le \mathcal{H}^d(f(A \setminus F)) \le ([f]_{\mathrm{Lip}})^d \mathcal{H}^d(A \setminus F) = 0.
$$
由于 $f(F)$ 是 $\mathcal{H}^d$-可测的，并且 $f(A)$ 与 $f(F)$ 的真差测度为零，知 $f(A)$ 是 $\mathcal{H}^d$-可测的。

再证明重数函数 $p \mapsto \mathcal{H}^0(A \cap f^{-1}(p))$ 是 $\mathcal{H}^d$-可测的。
回顾二进方体的概念。对 $k=1$, 整数格点将 $\mathbb{R}^d$ 分成内部不交的单位闭方体的并，我们考虑下开上闭的方体从而这是不交并。对 $k=2$, 我们将上一层的方体进行等分，仍取下开上闭方体，从而得到 $\mathcal{Q}_2$. 一般的，在 $k \in \mathbb{N}^*$ 层，我们有 $\mathcal{Q}_k$ 是二进下开上闭方体的全体，其不交并为 $\mathbb{R}^d$.

对每个 $k$, 令 $\mathcal{Q}_k$ 如上，并将其中的不交二进方体列为 $\{Q_j\}$ (省略记号 $k$). 考虑函数：
$$
g_k(p) = \sum_{j=1}^\infty \mathbf{1}_{f(A \cap Q_j)}(p).
$$
则 $g_k(p)$ 是 $\mathcal{Q}_k$ 中与 $p$ 的逆像 $f^{-1}(p)$ 和 $A$ 的交集相交的二进方体的个数。可以验证 $k \to \infty$ 时
$$
g_k(p) \to \mathcal{H}^0(A \cap f^{-1}(p)) =: g(p).
$$
由于 $g_k$ 是 $\mathcal{H}^d$-可测的（由 (i)）知 $g$ 是 $\mathcal{H}^d$-可测的。这完成了 (ii) 的证明；另外注意到 $g_k$ 随 $k$ 是单调递增的。

**最后估计重数函数的积分。**

由于 $g_k$ 非负单调递增到重数函数 $g(p) = \mathcal{H}^0(A \cap f^{-1}(p))$, 由 MCT 我们有
$$
\int_{\mathbb{R}^n} g(p) \, d\mathcal{H}^d(p) = \lim_{k \to \infty} \int_{\mathbb{R}^n} g_k(p) \, d\mathcal{H}^d.
$$
根据 $g_k$ 的定义（以及又是 MCT）知
$$
\int g_k(p) \, d\mathcal{H}^d(p) = \sum_{j=1}^\infty \mathcal{H}^d(f(Q_j \cap A)) \le \sum_{j=1}^\infty ([f]_{\mathrm{Lip}})^d \mathcal{H}^d(Q_j \cap A) = ([f]_{\mathrm{Lip}})^d \mathcal{H}^d(A).
$$
这里第一个不等号用到(4.6)。在 $\mathbb{R}^d$ 上 $\mathcal{H}^d = m_d$; 证明完毕。
$\square$

接下来的引理是之前证明 $C^1$-微分子流形的面积公式时引理[4.13]的推广。证明实际一模一样。

**引理 4.18.** 假设 $f : \mathbb{R}^d \to \mathbb{R}^n$ 是 $Lipschitz$ 函数，$d \le n$, 考虑 $f$ 的可微点集 $\mathcal{D}$ 和它的子集 $\mathcal{D}_+$:
$$
\mathcal{D} := \{x \in \mathbb{R}^d : f \text{ 在 } x \text{ 处可微}\}, \qquad \mathcal{D}_+ := \{x \in \mathcal{D} : J(Df(x)) > 0\}.
$$
(注意 $Df$ 是 $Borel$-可测函数从而 $\mathcal{D}$ 和 $\mathcal{D}_+$ 本身也都是 $Borel$ 集。) 则对任意的 $\alpha > 1$, 存在 $V$ 中的一列两两不交的 $Borel$ 集 $\{B_j\}_{j=1}^\infty$, 一列线性映射 $\{T_j\}_{j=1}^\infty \subset \mathcal{L}(\mathbb{R}^k, \mathbb{R}^n)$, 使得

(0) $\mathcal{D}_+ = \sqcup_{j=1}^\infty B_j$;

(1)
$$
\frac{1}{\alpha} |T_j z| \le |Df(x) z| \le \alpha |T_j z|, \quad \forall z \in \mathbb{R}^k, \, \forall x \in B_j \tag{4.19}
$$
(这意味着 $T_j$ 满秩)

(2)
$$
\frac{1}{\alpha} |T_j(y - x)| \le |f(x) - f(y)| \le \alpha |T_j(y - x)|, \quad \forall x,y \in B_j. \tag{4.20}
$$
(这意味着 $f$ 在 $B_j$ 上是单射)

**证明:** 引理的证明与引理[4.13]的证明几乎完全相同。唯一不同的地方在于不能利用 $Df$ 的连续性，但这没有任何影响。关键是注意到 $Df$ 仍然是 Borel 可测函数，并且 $Df$ 处处满秩（在 $\mathcal{D}$ 上成立）。因此那里 $E(T, m)$ 的定义中，利用 $T$ 作为线性算子的连续性，可以将条件(4.14)简化为(4.16)对离散的 $z_j$ 成立，并且由于 $Df$ 是 Borel-可测的，该条件确立的集合是 Borel 集。将(4.15)化成(4.17)仍可用 $f$ 和 $T$ 的连续性。
$\square$

我们来证明面积公式。

**面积公式暨定理 4.14 的证明。** 命题中的结论 (i) 和 (ii) 已经在引理[4.17]中证明，我们只需证明面积公式(4.18)本身。

由于我们可以将集合 $A$ 分成不交并 $A_1, A_2, A_3$, 其中
$$
\begin{aligned}
A_1 &= \{x \in A : x \in \mathcal{D}_+\}, \\
A_2 &= \{x \in A : x \in \mathcal{D} \setminus \mathcal{D}_+\}; \\
A_3 &= \{x \in A : f \text{ 在 } x \text{ 处不可微}\}.
\end{aligned}
$$
我们只需分三类情形分别进行证明。

**情形一：$A \subset \mathcal{D}_+$.** 此时的证明与定理[4.12]的证明类似；唯一额外的任务是处理多重函数 $g(p) = \mathcal{H}^0(A \cap f^{-1}(p))$.

任取 $\alpha > 1$, 利用引理[4.17]首先得到 $\mathcal{D}_+$ 的分割 $\{B_j\}_{j=1}^\infty$, 一列满秩线性映射 $\{T_j\} \subset \mathcal{L}(\mathbb{R}^d, \mathbb{R}^n)$, 使得(4.19)和(4.20)成立。

对每个 $k \in \mathbb{N}^*$, 用 $Q_\ell = Q_\ell^{(k)}$, $\ell = 1,2,\dots$, 是 $k$ 层二进方体 $\mathcal{Q}_k$ 中方体的罗列，记 $F_{j,\ell} = A \cap Q_\ell \cap B_j$. 定义
$$
g_k(p) = \sum_{j=1}^\infty \sum_{\ell=1}^\infty \mathbf{1}_{f(F_{j,\ell})}(p).
$$
则 $g_k$ 是 $\{F_{j,\ell}\}$ 中与 $f^{-1}(p) \cap A$ 相交的集合的个数，可以验证 $g_k$ 是 Lebesgue 可测函数，单调递增逐点收敛到重数函数 $g(p)$. 从而由 MCT 得到
$$
\text{面积公式(4.18)左端} = \lim_{k \to \infty} \int_M g_k(p) \, d\mathcal{H}^d(p) = \sum_{j,\ell} \mathcal{H}^d(f(F_{j,\ell})).
$$
接下来对 $\mathcal{H}^d(f(F_{j,\ell}))$ 的控制与定理[4.12]中的证明完全相同。利用那里的证明有
$$
\alpha^{-d} J(T_j) \le J(Df(x)) \le \alpha^d J(T_j), \quad \forall x \in B_j,
$$
以及
$$
\alpha^{-d} J(T_j) \mathcal{H}^d(C) \le \mathcal{H}^d(f(C)) \le \alpha^d J(T_j) \mathcal{H}^d(C), \quad \forall C \subset B_j.
$$

由于 $F_{j,\ell} \subset B_j$ 对所有 $\ell$ 成立，我们有
$$
\begin{aligned}
\alpha^{-2d} \mathcal{H}^d(f(F_{j,\ell})) &\le \alpha^{-d} J(T_j) \mathcal{H}^d(F_{j,\ell}) \le \int_{F_{j,\ell}} J(Df(x)) \, d\mathcal{H}^d \\
&\le \int_{F_{j,\ell}} \alpha^d J(T_j) \, d\mathcal{H}^d = \alpha^d J(T_j) \mathcal{H}^d(F_{j,\ell}) \le \alpha^{2d} \mathcal{H}^d(f(F_{j,\ell})).
\end{aligned}
$$
注意到 $\{F_{j,\ell}\}$ 的不交并正是 $A$. 在上式中对 $j,\ell$ 求和得到
$$
\alpha^{-2d} \int g_k \, d\mathcal{H}^d = \sum_{j,\ell} \alpha^{-2d} \mathcal{H}^d(f(F_{j,\ell})) \le \int_A J(Df(x)) \, dx \le \sum_{j,\ell} \alpha^{2d} \mathcal{H}^d(f(F_{j,\ell})) = \alpha^{-2d} \int g_k \, d\mathcal{H}^d.
$$
在上式中令 $k \to \infty$, 然后再令 $\alpha \to 1$ 得到(4.18).

**情形二：$A \subset \mathcal{D} \setminus \mathcal{D}_+$.** 此时 $f$ 在 $A$ 上处处可微但 $Df(x)$ 不满秩。面积公式右端为 0，我们的目标是证明左端也为 0，必要时对 $A$ 进行限制总可以假设 $A$ 有界从而 $m_d(A) < \infty$.

我们构造辅助函数将 $f$ 进行提升。对任意 $\varepsilon > 0$, 考虑函数
$$
h : \mathbb{R}^d \to \mathbb{R}^n \times \mathbb{R}^d, \quad h(x) = (f(x), \varepsilon x).
$$
显然，$h \in \mathrm{Lip}(\mathbb{R}^d, \mathbb{R}^{n+d})$, $[h]_{\mathrm{Lip}} \le c([f]_{\mathrm{Lip}} + \varepsilon)$. 并且 $h$ 在 $\mathcal{D}$ 上处处可微，且处处满秩
$$
Dh(x) = \begin{bmatrix} Df(x) \\ \varepsilon \mathbf{I}_d \end{bmatrix}.
$$

**观察：** $J(Dh(x)) > 0$ 且存在 $C < \infty$ 使得 $J(Dh(x)) \le C\varepsilon$ 对所有 $x \in \mathcal{D}$ 成立。

**验证:** 确实，注意到
$$
(Dh(x))^* Dh(x) = (Df(x))^* Df(x) + \varepsilon^2 \mathbf{I}_d.
$$
记 $(Df(x))^* Df(x)$ 的特征值为 $\sigma_1^2, \dots, \sigma_d^2$ (都非负，且其中必有零，因为 $J(Df(x)) = 0$). 我们知
$$
\det(Dh(x)^* Dh(x)) = (\sigma_1^2 + \varepsilon^2)(\sigma_2^2 + \varepsilon^2) \times \cdots \times (\sigma_d^2 + \varepsilon^2).
$$
由于 $\sigma_j$ 中必有零，不难验证上式展开后每项都含有 $\varepsilon^2$. 再根据 $\sigma_j^2$ 关于 $x$ 一致有界（Lipschitz 条件给出）知观察成立。

令 $P : \mathbb{R}^{n+d} \to \mathbb{R}^n$ 为标准的投影，注意到 $f(x) = Ph(x)$. 利用(4.7)得到 $\mathcal{H}^d(f(A)) \le \mathcal{H}^d(h(A))$. 注意到 $h : A \to g(A) \subset \mathbb{R}^{n+d}$ 是单射，从而
$$
\int_{\mathbb{R}^{n+d}} \mathcal{H}^0(A \cap h^{-1}(y, z)) \, d\mathcal{H}^d(y, z) = \mathcal{H}^d(h(A)) = \int_A J(Dh(x)) \, dx \le C\varepsilon m_d(A).
$$
这里第二个等号是对 $h$ 用情形一，最后一个等式用到了(4.6)和对 $J(Dh)$ 的控制。令 $\varepsilon \to 0$ 得到 $\mathcal{H}^d(f(A)) = 0$, 因此(4.18)式左端为 0，右端也为零，从而等式成立.

**情形三：$A \subset \mathcal{D}^\complement$.** 此时 Rademacher 定理告诉我们 $A$ 是零测集，公式(4.18)右端为零。引理[4.17]中结论 (iii) 告诉我们左端也为零。从而等式成立。
$\square$

一个重要的推论是如下的积分换元公式。

**定理 4.19 (Lipschitz 映射下的积分换元公式).** 假设 $f \in \mathrm{Lip}(\mathbb{R}^d, \mathbb{R}^n)$, $d \le n$, 则对 $g \in \mathcal{L}_+(\mathbb{R}^d)$ 或者 $g \in \mathcal{L}^1(\mathbb{R}^d, m_d)$, 有
$$
\int_{\mathbb{R}^n} \sum_{x \in f^{-1}(p)} g(x) \, d\mathcal{H}^d(p) = \int_{\mathbb{R}^d} g(x) J(Df(x)) \, dx. \tag{4.21}
$$
对于 $\mathbb{R}^n$ 上非负实值函数 $\phi$ 或者 $\phi \in \mathcal{L}^1(\mathbb{R}^n)$
$$
\int_{\mathbb{R}^n} \phi(p) \mathrm{card}(f^{-1}(p)) \, d\mathcal{H}^d(p) = \int_{\mathbb{R}^d} \phi(f(x)) J(Df(x)) \, dx. \tag{4.22}
$$
**证明:** 只需用典型方法，$g = \mathbf{1}_A$, $A \in \mathcal{M}(\mathbb{R}^d)$ 时的情形就是面积公式。请自行补全细节。另一个公式也类似。
$\square$

注意，如果 $f$ 是 $\mathbb{R}^n$ 到 $\mathbb{R}^n$ 的 Lipschitz 连续的双射，则得到积分换元公式
$$
\int_{\mathbb{R}^n} \phi(f(x)) J(Df(x)) \, dx = \int_{\mathbb{R}^n} \phi(y) \, dy.
$$
这是对微分同胚下积分换元公式（定理[1.73]）的推广。

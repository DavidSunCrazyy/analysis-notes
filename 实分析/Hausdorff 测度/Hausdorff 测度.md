本章介绍一些关于 Hausdorff 测度以及几何测度论中的一些基本的知识。

## 4.1 Hausdorff（外）测度的定义和基本性质

我们在分析二中学习向量微积分（场论）时已经意识到在 $\mathbb{R}^n$ 中引入低维子流形上（例如 $\mathbb{R}^n$ 上一个 $\dim M \in \{1,2,\dots,n-1\}$ 的微分子流形 $M$）测度与积分的必要性。另外，这里还涉及 $M \subset \mathbb{R}^n$ 的维数的概念。对于微分子流形的情形，这个维数和测度都可以比较清晰的刻画。对于更粗糙的集合 $A \subset \mathbb{R}^n$，即不是拓扑流形的情形，例如 $\mathbb{R}$ 中的 Cantor 集，我们需要采用新的想法来定义能够精确捕捉 $A$ 的几何特征的“维数”以及“测度”的概念。Hausdorff 测度与维数是对此比较成功的数学思想。

### 4.1.1 度量空间上的 Hausdorff 外测度

回忆 $\mathbb{R}^n$ 中的 Lebesgue 测度的构造，我们可以先从外测度

$$
m_n^*(E) = \inf\{\sum_{j=1}^{\infty} |Q_j| : E \subset \cup_{j=1}^{\infty} Q_j, Q_j \text{为开长方体}\}
$$

这里开长方体 $Q$ 指各边平行于坐标轴的长方体，$|Q|$ 是其标准体积——各边长的乘积。我们在第一章验证了 $m_n^*$ 是一个外测度，并且根据 Carathéodory 准则可确立 Lebesgue 测度空间。等价的，我们可以用开/闭球来代替长方体，从而

$$
m_n^*(E) = \inf\{\sum_{j=1}^{\infty} \alpha(n) (\text{diam} B_j / 2)^n : E \subset \cup_{j=1}^{\infty} B_j, B_j \text{为球}\}.
$$

这里 $\alpha(n)$ 是 $\mathbb{R}^n$ 中单位球 $B(0,1)$ 的体积（测度），也就是 $\alpha(n) = \frac{\pi^{n/2}}{\Gamma(\frac{n}{2}+1)}$ (见第 7 次课讲义中的计算)，$\text{diam}(B)$ 是球 $B$ 的直径。注意到上式中确实只是将前一个 $m_n^*$ 的等价定义中的长方体换成了球，而 $\alpha(n)(\frac{\text{diam} B}{2})^n$ 是 $B$ 的体积 $|B|$。

我们试图模仿 Lebesgue 测度的构造过程来构造一个识别一般维数 $s \in [0,\infty)$ 的外测度。一个尝试是定义

$$
\mu^{s,*}(E) = \inf\{\sum_{j=1}^{\infty} \alpha(s) (\text{diam} B_j / 2)^s : E \subset \cup_{j=1}^{\infty} B_j, B_j \text{为球}\}.
$$

也就是将 $m_n^*$ 中的维数 $n$ 换成更一般的 $s$。这里

$$
\alpha(s) = \frac{\pi^{\frac{s}{2}}}{\Gamma(\frac{s}{2} + 1)}.
$$

由于 $\alpha(s)$ 只跟 $s$ 有关，是否将它含在 $\mu^{s,*}$ 的定义中没有太大的差别。根据第 2 次课讲义中的定理 1.2，$\mu^{s,*}$ 是 $\mathbb{R}^n$ 上的外测度（自行验证）。但是我们可以发现对它应用 Carathéodory 准则选出的 $\mu^{s,*}$-可测集将不是开球的扩张。例如，考虑 $\mathbb{R}^1$ 中的 $\mu^{1/2,*}$。我们不难验证任意开区间 $(a,b)$（或相应的闭区间）都满足

$$
\mu^{1/2,*}((a,b)) = \alpha(1/2)\sqrt{\frac{b-a}{2}}.
$$

但是这意味着所有的开区间都不是 $\mu^{1/2,*}$-可测的。为了保证我们开始的集合系上的“原始测度”可以扩张到 Borel 集合系上，我们需要更小心。

**定义 4.1 (欧氏空间上的 Hausdorff 外测度).** 对每个 $s \in [0,\infty)$ 和 $\delta > 0$，我们定义 $\mathbb{R}^n$ 上的集函数

$$
\mathcal{H}_{\delta}^s(E) := \inf\left\{ \sum_{j=1}^{\infty} \alpha(s) \left( \frac{\text{diam} C_j}{2} \right)^s \mathbf{1}_{C_j \neq \varnothing} : E \subset \cup_{j=1}^{\infty} C_j, \quad \forall j, \text{ 若 } C_j \neq \varnothing \text{ 则 } \text{diam}(C_j) \le \delta \right\}.
$$

可以验证 $\mathcal{H}_{\delta}^s$ 关于 $\delta$ 是递减的，从而还可定义集函数

$$
\mathcal{H}^s(E) = \lim_{\delta \to 0} \mathcal{H}_{\delta}^s(E) = \sup_{\delta > 0} \mathcal{H}_{\delta}^s(E).
$$

我们验证 $\mathcal{H}_{\delta}^s$ 是 $\mathbb{R}^n$ 上的外测度，$\mathcal{H}^s$ 是 $\mathbb{R}^n$ 上的度量外测度。称 $\mathcal{H}^s$ 为 $\mathbb{R}^n$ 上的 **Hausdorff 外测度**。

我们先做一些说明，由于我们希望允许可数覆盖 $\{C_j\}$ 中包含某个 $C_\ell = \varnothing$ 的情形，而又不希望定义 $\text{diam} \varnothing$，因此我们在外测度定义中求和部分只考虑非空的 $C_j$ 的贡献。对于 $s > 0$，利用将 $\varepsilon$ 分成一个可数多 $\varepsilon 2^{-j}$ 的技巧，我们总可以假设覆盖 $\{C_j\}$ 中不含空集。但是对 $s = 0$，我们最好允许 $\{C_j\}$ 中有空集，并且不计算空集的贡献。

**n.b.** 还注意到，对于度量空间中的非空有界集合 $C$，$\text{diam} C = \text{diam} \overline{C}$。因此我们还可以假设 Hausdorff 外测度定义中总使用闭集覆盖。

为了说明上面的 Hausdorff 外测度是良好定义的，我们验证如下命题。

> 对每个 $\delta > 0$ 和 $s \in [0,\infty)$，$\mathcal{H}_{\delta}^s$ 是 $\mathbb{R}^n$ 上的外测度。这是显然的，我们取集合系 $\mathscr{E} = \{C \subset \mathbb{R}^n : C = \varnothing \text{ 或 } C \neq \varnothing \text{ 且 } \text{diam} C \le \delta\}$，和集函数
>
> $$
> \nu(C) = \mathbf{1}_{C \neq \varnothing} \alpha(s) \left( \frac{\text{diam} C}{2} \right)^s.
> $$
>
> 又定理 1.2 知 $\mathcal{H}_{\delta}^s$ 是 $\mathbb{R}^n$ 上的外测度。

> 对每个 $s \in [0,\infty)$，对每个 $E \subset \mathbb{R}^n$，$\mathcal{H}_{\delta}^s(E)$ 关于 $\delta > 0$ 单调递减。这是显然的，因为用可数多直径不超过 $\delta$ 的非空集合构成的 $E$ 的覆盖也是满足 $\mathcal{H}_{\delta}^s(E)$ 定义中的条件。特别的，这推出 $\mathcal{H}^s$ 是 $\mathbb{R}^n$ 上良好定义的集函数。

对每个 $s \in [0,\infty)$，$\mathcal{H}^s$ 是 $\mathbb{R}^n$ 上的度量外测度。这里度量外测度是指：如果 $E, F \subset \mathbb{R}^n$ 满足

$$
d(E,F) = \inf\{d(x,y) : x \in E, y \in F\} > 0
$$

则有

$$
\mathcal{H}^s(E \cup F) = \mathcal{H}^s(E) + \mathcal{H}^s(F). \tag{4.1}
$$

首先，由于对任意的 $\delta > 0$，$\mathcal{H}_{\delta}^s(\varnothing) = 0$，并且 $\mathcal{H}_{\delta}^s$ 是单调递增的集函数（若 $A \subset B$，则满足直径限制的 $B$ 的覆盖也是满足限制的 $A$ 的覆盖）。因此令 $\delta \to 0$ 得到 $\mathcal{H}^s(\varnothing) = 0$，以及 $\mathcal{H}^s$ 是单调的集函数。再验证**可数次可加性**：如果 $E = \cup_{j=1}^{\infty} E_j$，则对每个 $\delta > 0$，

$$
\mathcal{H}_{\delta}^s(E) \le \sum_{j=1}^{\infty} \mathcal{H}_{\delta}^s(E_j) \le \sum_{j=1}^{\infty} \mathcal{H}^s(E_j).
$$

这里第一个不等号是由于 $\mathcal{H}_{\delta}^s$ 是外测度，第二个不等号是由于 $\mathcal{H}_{\delta}^s \le \mathcal{H}^s$。上式即给出 $\mathcal{H}^s$ 的可数次可加性。

最后验证**距离外测度条件 (4.1)**。对 $E$ 或 $F$ 为空集的情形，欲证等式自然成立。故假设 $E, F$ 非空，$r = d(E,F) \in (0,\infty)$。注意到对所有的 $0 < \delta < \frac{1}{4}r$，如果 $\{C_j\}$ 是 $E \sqcup F$ 的可数覆盖，则如果与 $E \cap C_j \neq \varnothing$ 且 $C_\ell \cap F \neq \varnothing$，则 $C_j \cap C_\ell = \varnothing$。确实，若不然存在 $x \in C_j \cap E$, $y \in C_\ell \cap F$, $z \in C_j \cap C_\ell$，则

$$
r = d(E,F) \le d(x,y) \le d(x,z) + d(z,y) \le \text{diam} C_j + \text{diam} C_\ell \le 2\delta \le \frac{r}{2}
$$

与假设矛盾！因此，我们

$$
\begin{aligned}
\alpha(s) \sum_{j: C_j \neq \varnothing} \left( \frac{1}{2} \text{diam} C_j \right)^s &= \alpha(s) \sum_{j: C_j \cap E \neq \varnothing} \left( \frac{1}{2} \text{diam} C_j \right)^s + \alpha(s) \sum_{\ell: C_\ell \cap F \neq \varnothing} \left( \frac{1}{2} \text{diam} C_\ell \right)^s \\
&\ge \mathcal{H}_{\delta}^s(E) + \mathcal{H}_{\delta}^s(F).
\end{aligned}
$$

最后的不等号成立，因为根据前面的分析 $\{C_j\}$ 中与 $E$ 相交的那些 $C_j$ 们形成了 $E$ 的覆盖，与 $F$ 相交的那些 $C_\ell$ 们形成了 $F$ 的覆盖。由覆盖 $\{C_j\}$ 的任意性得到

$$
\mathcal{H}_{\delta}^s(E \cup F) \ge \mathcal{H}_{\delta}^s(E) + \mathcal{H}_{\delta}^s(F).
$$

令 $\delta \to 0$ 得到 $\mathcal{H}^s(E \cup F) \ge \mathcal{H}^s(E) + \mathcal{H}^s(F)$。这与 (4.1) 等价，因为另一个方向的不等式由 $\mathcal{H}^s$ 为外测度得到。

这样我们就得到如下结论：

> **命题 4.1.** 在 $\mathbb{R}^n$ 上，对 $s \in [0,\infty)$，$s$ 维 Hausdorff 外测度 $\mathcal{H}^s$ 是度量外测度，从而根据命题 1.22 由 Carathéodory 准则确立的可测 $\sigma$-代数包含 Borel $\sigma$-代数 $\mathscr{B}$。滥用记号后我们仍记 $\mathcal{H}^s|_{\mathscr{B}}$ 为 $\mathcal{H}^s$，称之为 $\mathbb{R}^n$ 上的 $s$-维 Hausdorff 测度。

---

**练习 4.1.** $\mathbb{R}^n$ 上的 Hausdorff 外测度 $\mathcal{H}^s$ 有如下正则性：对任意的 $E \subset \mathbb{R}^n$，存在 $A \in \mathscr{B}$，使得 $E \subset A$ 并且 $\mathcal{H}^s(E) = \mathcal{H}^s(A)$。提示：若 $\mathcal{H}^s(E) = \infty$ 可取 $A = X$；若 $\mathcal{H}^s(E) < \infty$，对任意的 $k \in \mathbb{N}^*$，可取

虽然我们主要关心欧氏空间 $\mathbb{R}^n$ 上的 Hausdorff 测度，但不难看出上面的 Hausdorff 测度的定义以及性质实际上可在度量空间中进行。具体的，假设 $(X,d)$ 是一个度量空间，对任意 $s \in [0,\infty)$ 和 $\delta > 0$，我们定义外测度

$$
\mathcal{H}_{\delta}^s(E) = \inf\left\{ \sum_{j=1}^{\infty} \left( \frac{\text{diam} C_j}{2} \right)^s \mathbf{1}_{C_j \neq \varnothing} : E \subset \cup_{j=1}^{\infty} C_j, \text{ 若 } C_j \neq \varnothing \text{ 则 } \text{diam} C_j \le \delta \right\}.
$$

或者等价的，

$$
\mathcal{H}_{\delta}^s(E) = \inf\left\{ \sum_{j=1}^{N} \left( \frac{\text{diam} C_j}{2} \right)^s : E \subset \cup_{j=1}^{N} C_j, N \in \mathbb{N} \cup \{\infty\}, \text{diam} C_j \le \delta \right\}.
$$

上式求和中若 $N = 0$ 则和规定为 0。另外注意到，我们不需要一个常数 $\alpha(s)$。在 $\mathbb{R}^n$ 中我们使用 $\alpha(s)$ 为的是令 $s=n$ 时有 $\mathcal{H}^n = m_n$ (下次课证明)；一般度量空间中未必有类似的标准值。并定义

$$
\mathcal{H}^s(E) = \lim_{\delta \to 0} \mathcal{H}_{\delta}^s(E) = \sup_{\delta > 0} \mathcal{H}_{\delta}^s(E).
$$

与前面的讨论完全类似，$\mathcal{H}^s$ 是 $X$ 上的度量外测度，从而确立了一个 Borel 测度空间 $(X, \mathscr{B}, \mathcal{H}^s)$。关于度量测度空间中 Hausdorff 测度的一些基本性质，留作练习。


### 4.1.2 $\mathbb{R}^n$ 上 Hausdorff 测度的一些基本性质

$\mathbb{R}^n$ 上的 Hausdorff 测度有如下基本性质.

**命题 4.2.** 考虑 $\mathbb{R}^n$ 上的 Hausdorff 测度 $\mathcal{H}^s$, 有:

(1) $s = 0$ 时, $\mathcal{H}^0$ 为计数测度.

(2) $n = s = 1$ 时, $\mathbb{R}$ 上的 1 维 Hausdorff 测度 $\mathcal{H}^1$ 为 $\mathbb{R}$ 上的 Lebesgue 测度.

(3) $s > n$ 时, $\mathbb{R}^n$ 上的 $s$ 维 Hausdorff 测度 $\mathcal{H}^s$ 恒为零.

(4) 对所有的 $\lambda > 0$, 所有的 $E \in \mathscr{B}$, $\mathcal{H}^s(\lambda E) = \lambda^s \mathcal{H}^s(E)$.

(5) 对所有的 $p \in \mathbb{R}^n$ 和所有的 $Q \in O_n(\mathbb{R})$(作为 $\mathbb{R}^n$ 上的等距自同构的表示矩阵), $\mathcal{H}^s(p + E) = \mathcal{H}^s(E)$ 和 $\mathcal{H}^s(QE) = \mathcal{H}^s(E)$ 对所有的 $E \in \mathscr{B}$ 成立.

**n.b.** 从证明看, 实际上命题可以作为 Hausdorff 外测度的性质. 特别的 (3)(4)(5) 中将 $E \in \mathscr{B}$ 换成 $E \subset \mathbb{R}^n$ 也成立 (此时 $\mathcal{H}^s$ 理解为外测度).

---

**证明:**

**(1) 的证明 (对任意度量空间 $X$ 上的 $\mathcal{H}^0$ 也成立!)**: $s=0$ 时, 注意到 $\mathcal{H}^0(\varnothing) = 0$. 对任意的 $x \in X$, 我们验证 $\mathcal{H}^0(\{x\}) = 1$. 确实, 对每个 $\delta > 0$, 覆盖住 $\{x\}$ 的满足直径限制的 $\{C_j\}$ 不能全空, 从而得到 $\mathcal{H}^0_\delta(\{x\}) \ge 1$. 另一方面, 取 $C_1 = \{x\}, C_j = \varnothing, j \ge 2$, 得到 $\mathcal{H}^0_\delta(\{x\}) \le 1$. (对 $X = \mathbb{R}^n$, 注意到 $\alpha(0) = 1$, 以上论证仍成立.) 由此知 $\mathcal{H}^0(\{x\}) = 1$ 对所有 $x \in X$ 成立. 由此不难验证 $\mathcal{H}^0$ 为计数测度 (并且所有集合都是 $\mathcal{H}^0$-可测的).

**(2) 的证明 (实际上上有相应的外测度相等)**: 注意到 $\alpha(1) = 2$. 先验证 $m_1^*(E) \le \mathcal{H}^1(E)$ 对所有 $E \subset \mathbb{R}$ 成立. 此时不访假设 $E$ 非空且 $\mathcal{H}^1(E) < \infty$. 从而对任意的 $\delta > 0$, $\mathcal{H}^1_\delta(E) < \infty$. 任取 $\{C_j\}$ 覆盖 $E$ 且 $\text{diam} C_j \le \delta$. 注意到 $\text{diam} C_j = m_1(I_j) = |I_j|$ 其中 $I_j = [\inf C_j, \sup C_j]$. 注意到 $\{I_j\}$ 也覆盖了 $E$. 从而有

$$
m_1^*(E) \le \sum_{j=1}^\infty |I_j| = \sum_{j=1}^\infty \alpha(1) \frac{\text{diam} C_j}{2}.
$$

这里第一个不等号是 $m_1^*$ 的定义. 在上式中对 $\{C_j\}$ 取 $\inf$, 得到 $m_1^*(E) \le \mathcal{H}^1_\delta(E)$, 再令 $\delta \to 0$ 即可.

再验证 $\mathcal{H}^1(E) \le m_1^*(E)$. 不妨假设 $E$ 非空且 $m_1^*(E) < \infty$. 固定 $\delta > 0$ 后, 对任意的 $E$ 的开区间覆盖 $\{I_j\}$, 我们总可以将每个 $I_j$ 细分成有限个直径不超过 $\delta$ 的更小的区间, 从而可积假设 $\text{diam} I_j = |I_j| \le \delta$ 都成立. 从而 (注意到 $\alpha(1)/2 = 1$)

$$
\mathcal{H}^1_\delta(E) \le \sum_{j=1}^\infty \alpha(1) \frac{\text{diam} I_j}{2} = \sum_{j=1}^\infty |I_j|.
$$

这里第一个不等号是由 $\mathcal{H}^s_\delta$ 的定义得到. 在上式求关于覆盖 $\{I_j\}$ 的 $\inf$, 得到 $\mathcal{H}^1_\delta(E) \le m_1^*(E)$. 再令 $\delta \to 0$ 即可.

**(3) 的证明 (实际上作为外测度成立, 从而所有集合可测且 $\mathcal{H}^s$ 测度为零)**: 由外测度的单调性只需证明 $\mathcal{H}^s(\mathbb{R}^n) = 0$ 对所有 $s > n$ 成立. 由于事先知 $\mathbb{R}^n$ 是可测的, 并且它可以写成单位闭方体的并, 只需证明 $\mathcal{H}^s(Q) = 0$, 其中 $Q = [-1, 1]^n$. 对每个 $m \in \mathbb{N}^*$, 我们可以将 $Q$ 分解成 $(2m)^n$ 个边长是 $1/m$ 的小正方体的并, 从而这 $(2m)^n$ 个正方体覆盖了 $Q$. 因此, 注意到每个小正方体的直径是 $\sqrt{n}/m$

$$
\mathcal{H}^s_{1/m}(Q) \le \sum_{j=1}^{(2m)^n} \alpha(s) \left( \frac{\sqrt{n}}{m} \right)^s = \alpha(s) 2^n n^{\frac{s}{2}} m^{n-s}.
$$

在两端令 $m \to \infty$, 由于 $n - s < 0$, 得到 $\mathcal{H}^s(Q) = 0$. 证明完毕.

**(4) 是显然的**: 对 $s = 0$ 由 (1) 直接得到; 对 $s > 0$, 由定义直接得到.

**(5) 也比较显然**: 这是由于对 $E$ 的覆盖 $\{C_j\}$, 对 $E, C_j$ 做相同的平移或者正交变换后得到 $\tilde{E}, \tilde{C}_j$, 则 $\{\tilde{C}_j\}$ 覆盖 $\tilde{E}$, 而 $\text{diam} \tilde{C}_j = \text{diam} C_j$. 由定义即得结论. $\square$

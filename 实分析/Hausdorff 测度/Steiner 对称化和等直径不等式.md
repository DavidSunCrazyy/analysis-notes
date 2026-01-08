### 4.2.1 Steiner 对称化和等直径不等式

我们还需要证明等直径不等式定理.

**定理 4.5 (等直径不等式/isodiametric inequality)**. 在 $\mathbb{R}^n$ 中, 对任何非空有界的 Borel 集 $E$, 有 $m(E) \le \alpha(n)(\frac{1}{2}\text{diam } E)^n$, 即 $m(E) \le m(B(0, \frac{1}{2}\text{diam } E))$. 换句话说, **直径相等的集合中球的体积最大**.

---

证明等直径不等式的一个标准证明是用到 Steiner 对称化, 这个对称化方法还可以用来证明等周不等式和其他一些类似的几何问题. 任给一个单位向量 $\omega \in \mathbf{S}^{n-1}$, 我们用 $P_\omega$ 表示过原点垂直于 $\omega$ 的平面, i.e.,

$$
P_\omega = \{x \in \mathbb{R}^n : x \cdot \omega = 0\}.
$$

任给单位向量 $\alpha$ 和点 $z \in \mathbb{R}^n$, 我们用 $L(z,\alpha)$ 表示过 $z$ 点以 $\alpha$ 为方向的直线, i.e.,

$$
L(z,\alpha) = z + \mathbb{R}\alpha = \{z + t\alpha : t \in \mathbb{R}\}.
$$

首先我们注意到命题4.2(2) 的一个变形: 在 $\mathbb{R}^n$ 中, $\mathcal{H}^1$ 限制在 $L(z,\alpha)$ 上是 $L(z,\alpha)$ 上的 Lebesgue 测度. 这里 $L(z,\alpha)$ 上的 Lebesgue 测度理解为将 $L(z,\alpha)$ 通过等距双射 $t \mapsto z + t\alpha$ 等同于 $\mathbb{R}$, 从而配有 Lebesgue 测度. 或者, 更确切的, 是 $\mathbb{R}$ 上的 Lebesgue 测度在映射 $f(t) = z + t\alpha$ 的前推. 实际上这是 $L(z,\alpha)$ 作为 1 维子流形其上的子流形测度. (因此, 对直线我们证明了子流形测度与 $\mathcal{H}^1$ 的等价.)

**定义 4.2 (Steiner 对称化)**. 对 $\mathbb{R}^n$ 中的 Borel 集合 $E \in \mathscr{B}$, 对 $\omega \in \mathbf{S}^{n-1}$, 我们定义 $E$ 关于 $\omega$ 的 **Steiner 对称化** 为集合

$$
S_\omega(E) := \left\{z + \frac{1}{2}[-\ell_z, \ell_z] : z \in \Pi_\omega E, \ell_z = m_{L(z,\omega)}(E \cap L(z,\omega))\right\}.
$$

这里 $\Pi_\omega E = \{z \in P_\omega : L(z,\omega) \cap E \neq \varnothing\}$. 注意到, 对 $z \in \Pi_\omega E$, $\ell_z = m_1(\{t \in \mathbb{R} : z + t\omega \in E\})$.

![Steiner 对称化示意图](image.png)

*图示：一个集合 $\Omega$ 关于一条直线 $L$ 进行 Steiner 对称化，得到对称后的集合 $S_L(\Omega)$。*

对 $\mathbb{R}^n$ 中的 Borel 集 $E \in \mathscr{B}$, 不难说明 $S_\omega(E)$ 是一个 Lebesgue 可测集: 确实, 我们不妨假设 $\omega = e_n$, 从而记 $\mathbb{R}^n \ni x = (x', x_n)$, 则

$$
S_\omega(E) = \{(x', t) : x' \in \mathbb{R}^{n-1}, L(x', \omega) \cap E \neq \varnothing, |t| \le \frac{1}{2}m_1(E_{x'})\}
$$

这里 $E_{x'}$ 是 $E$ 的 $x'$-截口, 也就是 $\{x_n \in \mathbb{R} : (x', x_n) \in E\}$. 根据 Tonelli-Fubini 定理, 由于 $E$ 是 Borel 可测集, $g: x' \mapsto m_1(E_{x'})$ 是 $\mathbb{R}^{n-1}$ 上的 Borel 可测函数, 从而

$$
S_\omega(E) = \{(x', t) : x' \in \mathbb{R}^{n-1}, -\frac{1}{2}g(x') \le t \le \frac{1}{2}g(x')\} \setminus \{x = (x', 0) : (x', 0) \notin \Pi_{e_n} E\}.
$$

注意到上式右端是夹在 Borel 函数 $\pm\frac{1}{2}g(x')$ 的图像之间的集合（是一个 Borel 集）去掉一个零测集, 从而是一个可测集. (从证明过程看, 实际上对 Lebesgue 可测的 $E \subset \mathbb{R}^n$, 在 $S_\omega(E)$ 的定义中使用 $m_1^*(E_{x'})$(更确切的是 $\mathcal{H}^1(E \cap L(x', \omega))$) 代替 $m_1(E_{x'})$, 仍然有 $S_\omega(E)$ 是 Lebesgue 可测的.)

**引理 4.6**. 假设 $E \subset \mathbb{R}^n$ 是有界的 Lebesgue 可测集, $\omega \in \mathbf{S}^{n-1}$, $S_\omega(E)$ 是 $E$ 关于 $P_\omega$ 的 Steiner 对称化, 则 $S_\omega(E)$ 是 Lebesgue 可测的集合, 并且:

(i) $m(S_\omega(E)) = m(E)$;

(ii) $\text{diam } S_\omega(E) \le \text{diam } E$.

**证明**: 前面已经证明了 $S_\omega(E)$ 是 Lebesgue 可测集. 接下来证明 **Steiner 对称化保持 Lebesgue 测度**. 通过旋转（以及利用 Lebesgue 测度的旋转不变性）不妨假设 $\omega = e_n$, $P_\omega = \mathbb{R}^{n-1} \times \{0\}$. 由 Tonelli-Fubini 定理,

$$
m(S_\omega(E)) = \int_{\mathbb{R}^{n-1}} m_1(S_\omega(E))_{x'} dx' = \int_{\mathbb{R}^{n-1}} \ell_{x'} dx'.
$$

同理, 有

$$
m(E) = \int_{\mathbb{R}^{n-1}} m_1(E_{x'}) dx'.
$$

注意到根据 Steiner 对称化的定义, 对所有的 $x' \in \mathbb{R}^{n-1}$(等价的, 对所有的 $(x', 0) \in P_\omega$),

$$
E_{x'} =
\begin{cases}
\varnothing, & \text{若} L(x', e_n) \cap E = \varnothing, \\
\{t \in \mathbb{R} : (x', t) \in E\}, & \text{否则},
\end{cases}
$$

$$
(S_\omega(E))_{x'} =
\begin{cases}
\varnothing, & \text{若} L(x', e_n) \cap E = \varnothing, \\
\frac{1}{2}[-\ell_{x'}, \ell_{x'}], & \text{否则}. (\text{其中 } \ell_x = m_1(\{t \in \mathbb{R} : (x', t) \in E\})).
\end{cases}
$$

由此即得到 $m(S_\omega(E)) = m(E)$.

再来证明 $\text{diam } S_\omega(E) \le \text{diam } E$. 不妨仍设 $\omega = e_n$, $P_\omega$ 是 $(n-1)$ 维超平面 $\mathbb{R}^{(n-1)} \times \{0\}$. 首先注意到, 对任意的 $x = (x', x_n)$ 和 $y = (y', y_n)$ 都有

$$
\|x - y\|_{\mathbb{R}^n}^2 = \|x' - y'\|_{\mathbb{R}^{n-1}}^2 + |x_n - y_n|_{\mathbb{R}}^2.
$$

如果 $x, y$ 还属于 $S_\omega(E)$, 则 $(x', 0), (y', 0)$ 属于 $\Pi_\omega E$. 因此存在截口 $E_{x'}$ 和 $E_{y'}$ 都非空. 由上式知只需验证

$$
|x_n - y_n| \le \sup\{|t - s| : t \in E_{x'}, s \in E_{y'}\}.
$$

注意到 $x_n \in \frac{1}{2}[-\ell_x, \ell_x]$, $y_n \in \frac{1}{2}[-\ell_y, \ell_y]$, 其中 $\ell_x = m_1(E_{x'})$, $\ell_y = m_1(E_{y'})$. 显然 $\ell_x \le \sup(E_{x'}) - \inf(E_{x'})$, $\ell_y \le \sup(E_{y'}) - \inf(E_{y'})$. 因此

$$
\begin{aligned}
|x_n - y_n| &\le \frac{1}{2}(\ell_{x'} + \ell_{y'}) \\
&= \frac{1}{2}\left(\sup E_{x'} - \inf E_{x'} + \sup E_{y'} - \inf E_{y'}\right) \\
&\le \frac{1}{2}\left(|\sup E_{x'} - \inf E_{y'}| + |\sup E_{y'} - \inf E_{x'}|\right) \\
&\le \max\left(|\sup E_{x'} - \inf E_{y'}|, |\sup E_{y'} - \inf E_{x'}|\right) = \sup\{|t - s| : t \in E_{x'}, s \in E_{y'}\}.
\end{aligned}
$$

证明完毕. $\square$

---

最后我们来证明等直径不等式.

**定理 4.5 的证明**. 我们只需对任意有界的 $E \subset \mathbb{R}^n$ 证明 $m^*(E) \le m(B(0, \frac{1}{2}\text{diam } E))$. 注意到 $m^*(E) \le m(\overline{E})$ 以及 $\text{diam} E = \text{diam} \overline{E}$, 以下我们不妨假设 $E$ 是有界闭集.

取标准正交系 $\{e_1, e_2, \ldots, e_n\}$. 我们对 $E$ 进行 $n$ 次 Steiner 对称化. 令 $E_1 = S_{e_1}(E)$, $E_2 = S_{e_2}(E_1)$, 依此类推, 最后 $E_n = S_{e_n}(E_{n-1})$.

**断言 1**: $E_n$ 是中心对称的, i.e., $-E_n = E_n$.

根据定义 $S_{e_2}(E_1)$ 总是关于 $P_{e_2}$ 对称的. 我们证明**如果集合 $A$ 关于 $P_{e_1}$ 对称, 则 $S_{e_2}(A)$ 仍然关于 $P_{e_1}$ 对称**. 为此, 记 $R_1$ 是线性映射将 $x = (x_1, x_2, x'')$ 映到 $(-x_1, x_2, x'')$. 也就是表示矩阵是 $\text{diag}(-1, 1, \ldots, 1)$ 的线性映射. 我们来证明 $R_1 S_{e_2}(A) = S_{e_2} A$. 对于任意的 $p = (x_1, 0, x'') \in \Pi_{e_2} A$, 存在 $t \in \mathbb{R}$ 使得 $p + te_2 \in A$, 从而由 $R_1 A = A$ 得到 $R_1(p + te_2) \in A$, 即 $R_1 p + te_2 \in A$. 故 $R_1 p \in \Pi_{e_2} A$; 反之亦然. 也就是

$$
p \in \Pi_{e_2} A \text{ 当且仅当 } R_1 p \in \Pi_{e_2} A.
$$

并且, 对每个 $p \in \Pi_{e_2} A$,

$$
\mathcal{H}^1(A \cap L(p, e_2)) = \mathcal{H}^1(R_1(A \cap L(p, e_2))) = \mathcal{H}^1(A \cap L(R_1 p, e_2)).
$$

这里第二个等号用到 $R_1 A = A$, $R_1 e_2 = e_2$(这里用到 $e_1 \perp e_2$). 按前面的记号又有 $\ell_p = \ell_{R_1 p}$. 因此这就证明了 $R_1 S_{e_2} A = S_{e_2} A$.

归纳可知, 在以上的一系列对称化中, 对每个 $k \in \{1, \ldots, n\}$, $E_k$ 关于 $P_{e_1}, \ldots, P_{e_k}$ 对称. 特别的 $E_n$ 中心对称.

**断言 2**: $E_n \subset B(0, \frac{1}{2}\text{diam } E)$.

**证明**: 确实, 任取 $x \in E_n$, 则 $-x \in E_n$, 从而

$$
2\|x\| \le \text{diam}(E_n) \le \text{diam} E.
$$

这就证明了断言.

由断言 2, 得到 $m(E_n) \le m(B(0, \frac{1}{2}\text{diam } E))$. 由引理 4.6 知 $m(E_n) = m(E)$ 完成等直径不等式的证明. $\square$
### 4.3 Hölder 和 Lipschitz 映射下的 Hausdorff 测度

回忆，对于度量空间 $(X, d_X)$ 和 $(Y, d_Y)$ 之间的映射 $f: X \to Y$，我们称 $f$ 是 $\gamma$-Hölder 连续的，其中 $\gamma \in (0,1]$，如果存在 $C < \infty$ 使得

$$
d_Y(f(x), f(x')) \le C [d_X(x, x')]^\gamma, \quad \forall x, x' \in X.
\tag{4.2}
$$

并且此时，我们可以定义

$$
[f]_{C^{0,\gamma}} := \sup_{x \neq x'} \frac{d_Y(f(x), f(x'))}{(d_X(x, x'))^\gamma},
\tag{4.3}
$$

称为 $f$ 的 $\gamma$-Holder 半范数，也就是使得 (4.2) 成立的最小的常数 $C$。

注意，当 $\gamma = 1$ 时，我们更经常称 $f \in C^{0,1}$ 为一个 Lipschitz 连续映射。记

$$
\text{Lip}(f) = \|f\|_u + [f]_{\text{Lip}}, \quad [f]_{\text{Lip}} = \sup_{x \neq x'} \frac{d_Y(f(x), f(x'))}{d_X(x, x')}.
$$

**练习 4.3.** 记 $C^{0,\gamma}(X,Y)$ 是 $X$ 到 $Y$ 的 $\gamma$-Hölder 连续映射空间的全体，可以验证

$$
\|f\|_{C^{0,\gamma}} = \|f\|_u + [f]_{C^{0,\gamma}}
\tag{4.4}
$$

是 $C^{0,\gamma}$ 上的范数，$[\cdot]_{C^{0,\gamma}}$ 是半范数，并且 $C^{0,\gamma}(X,Y)$ 配上这个范数是一个 Banach 空间。类似的，$(C^{0,1}(X,y), \|\cdot\|_{\text{Lip}})$ 也是一个 Banach 空间。

在 Hölder 映射下，s-维 Hausdorff（外）测度有如下关系：

**命题 4.7.** 假设 $f$ 是从 $(X, d_X)$ 到 $(Y, d_Y)$ 的 $\gamma$-Hölder 连续映射，则：

(1) 对任意的 Borel 集 $A \subset X$，对任意的 $0 \le s < \infty$，存在一个仅依赖 $s$ 的常数 $c_s > 0$，

$$
\mathcal{H}^{\frac{s}{\gamma}}(f(A)) \le c_s \left([f]_{C^{0,\gamma}}\right)^{\frac{s}{\gamma}} \mathcal{H}^s(A).
\tag{4.5}
$$

(2) 对 (1) 中的 $A, s$，有

$$
\dim_H A \ge \gamma \dim_H f(A).
$$

**证明：** (1) 的证明：结论对 $s=0$ 显然成立 ($f(A)$ 中元素个数不大于 $A$ 中元素个数)。以下假设 $s>0$ 从而只用考虑非空覆盖。根据假设，对非空集合 $C \subset X$，有

$$
\text{diam } f(C) \le [f]_{C^{0,\gamma}} (\text{diam } C)^\gamma.
$$

由此易得对任意的 $A$ 的满足 $\text{diam } C_j \le \delta$ 的覆盖 $\{C_j\}_{j=1}^\infty$，有

$$
\sum_{j=1}^\infty \left(\frac{\text{diam } f(C_j)}{2}\right)^{\frac{s}{\gamma}} \le 2^{2(1-\frac{1}{\gamma})} [f]_{C^{0,\gamma}}^{\frac{s}{\gamma}} \left(\frac{\text{diam } C_j}{2}\right)^s.
$$

由此可得，

$$
\mathcal{H}^{\frac{s}{\gamma}}_{[f]_{C^{0,\gamma}} \delta^\gamma}(f(A)) \le 2^{2(1-\frac{1}{\gamma})} [f]_{C^{0,\gamma}}^{\frac{s}{\gamma}} \mathcal{H}^s(A).
$$

令 $\delta \to 0$，得到 (4.5)。

(2) 的证明：由 (1) 得到

$$
\{s : \mathcal{H}^s(A) = 0\} \subset \{s : \mathcal{H}^{\frac{s}{\gamma}}(f(A)) = 0\} = \gamma \{p : \mathcal{H}^p(f(A)) = 0\}.
$$

两端取下确界得到 $\dim_H(A) \ge \gamma \dim_H(f(A))$. $\square$

---

### 4.3.1 应用：Cantor 集的 Hausdorff 维数

我们来确定 Cantor 集 $\mathcal{C}$ 的 Hausdorff 维数。我们利用注释 23 中的结论。

**证明 $\dim_H(\mathcal{C}) \le \frac{\log 2}{\log 3}$.** 回忆 $\mathcal{C}$ 是一列闭集的交 $\mathcal{C} = \bigcap_{j=1}^\infty F_j$，每个 $F_j$ 是 $2^j$ 个长度是 $3^{-j}$ 的闭区间的不交并。因此，对每个 $\delta = 3^{-j}$，$F_j$ 中的这 $2^j$ 个闭区间构成了 $\mathcal{C}$ 的一个覆盖，从而 (取 $s_0 = \frac{\log 2}{\log 3}$)

$$
\mathcal{H}^{s_0}_{3^{-j}}(\mathcal{C}) \le c 2^j (3^{-j})^{s_0} = c < \infty,
$$

其中 $c$ 是一个不依赖 $j$ 的常数。根据注释 23，得到 $\dim_H(\mathcal{C}) \le s_0 = \frac{\log 2}{\log 3}$.

**证明 $\dim_H(\mathcal{C}) \ge s_0 = \frac{\log 2}{\log 3}$.** 一般说来这会是更困难的方向，我们需要给 $\mathcal{H}^{s_0}(\mathcal{C})$ 一个正的下界。我们考虑 Cantor-Lebesgue 函数 $F: [0,1] \to [0,1]$，其函数图像是魔鬼阶梯，对 Cantor 集中的点定义为

$$
F(x) = \sum_{k=1}^\infty \frac{a_k}{2^k}, \quad x \in \mathcal{C}, \, x = \sum_{k=1}^\infty \frac{2a_k}{3^k}, \, a_k \in \{0,1\}.
$$

对 $y \in [0,1] \setminus \mathcal{C}$ 可以定义为 $F \sup_{x \in \mathcal{C}: x < y} F(x)$. 另一种等价的定义是 $F(x) = \lim_{n \to \infty} F_n(x)$，其中

$$
F_0(x) = x, \quad F_{n+1}(x) =
\begin{cases}
\frac{1}{2} F_n(3x), & x \in [0,1/3], \\
\frac{1}{2}, & x \in [1/3,2/3], \\
\frac{1}{2} + \frac{1}{2} F_n(3(x - 2/3)), & x \in [2/3,1].
\end{cases}
$$

可以验证（留作练习）

$$
|F(x) - F(x')| \le 7 |x - x'|^{s_0}, \quad x, x' \in [0,1].
$$

实际上，$s_0$ 是临界指标，不难验证对任意的 $s > s_0$，$F$ 都不是 $s$-Hölder 连续的。又注意到 $f(\mathcal{C}) = [0,1]$. 从而 $\dim_H f(\mathcal{C}) = 1$. 利用命题 4.7，得到 $\dim_H(\mathcal{C}) \ge s_0 \dim_H([0,1]) = s_0$.

**注记.** 还可以证明 $\mathcal{H}^{\frac{\log 2}{\log 3}}(\mathcal{C}) = 1$. 证明留作思考。
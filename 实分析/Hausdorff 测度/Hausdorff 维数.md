### 4.1.3 Hausdorff 维数

注意到目前度量空间 $X$ 上配有一族 Borel 测度 $\mathcal{H}^s$, $s \in [0, \infty)$, 其中维数 $s$ 只用来标记使用哪个 Hausdorff 测度. 一个重要的性质是:

**命题 4.3.** 对任意的 $0 \le s < s' < \infty$ 和 $E \in \mathscr{B}_X$, 记 $\mathcal{H}^s$ 和 $\mathcal{H}^{s'}$ 分别是 $X$ 上的 $s$ 和 $s'$ 维 *Hausdorff* 测度, 则:

- $(i)$ 如果 $0 \le \mathcal{H}^s(E) < \infty$, 则 $\mathcal{H}^{s'}(E) = 0$. (*如果低维 Hausdorff 测度有限, 则更高维 Hausdorff 测度必为零.*)
- $(ii)$ 如果 $0 < \mathcal{H}^{s'}(E) \le \infty$, 则 $\mathcal{H}^s(E) = \infty$. (*如果高维 Hausdorff 测度严格大于零, 则更低维 Hausdorff 测度必爆表.*)

**证明:** 只需考虑非空 $E$, 注意到: 对 $0 \le s < s'$ 和 $\delta > 0$, 对每个满足 $\text{diam} C \le \delta$ 的 (非空) 集合 $C$, 有
$$
(\text{diam} C)^{s'} \le \delta^{s'-s} (\text{diam} C)^s.
$$
因此对 $E$ 的任意一个满足 $\text{diam} C_j \le \delta$(若 $C_j$ 非空) 的覆盖 $\{C_j\}_{j=1}^\infty$, 有
$$
\mathcal{H}_\delta^{s'}(E) \le \sum_{j=1}^\infty (\frac{1}{2}\text{diam} C_j)^{s'} \mathbf{1}_{C_j \ne \varnothing} \le (\frac{\delta}{2})^{s'-s} \sum_{j=1}^\infty (\frac{1}{2}\text{diam} C_j)^s \mathbf{1}_{C_j \ne \varnothing}.
$$
对覆盖取最小值后得到
$$
\mathcal{H}_\delta^{s'}(E) \le (\frac{\delta}{2})^{s'-s} \mathcal{H}_\delta^s(E).
$$
(在 $\mathbb{R}^n$ 上也成立, 只需给右端乘上正常数 $\alpha(s')/\alpha(s)$). 在上式中令 $\delta \to 0$. 注意到 $\delta^{s'-s} \to 0$, 因此如果 $\mathcal{H}^s(E)$ 有限, 则右端极限为零, 从而 (1) 得证. 同样的, 如果左端极限为正, 则 $\delta^{s'-s} \to 0$ 这个事实迫使 $\lim_{\delta \to 0} \mathcal{H}_\delta^s(E) = \infty$, (2) 得证. $\square$

---

实际上上面命题对 $E \subset X$ 都成立 (此时 $\mathcal{H}^s$ 和 $\mathcal{H}^{s'}$ 理解为外测度). 上面这个重要的命题告诉我们对每个 $E \in \mathscr{B}$(甚至是每个 $E \subset X$), 我们可以唯一地确定一个临界的 $s_* = s_*(E)$ 使得用比它更高维的 Hausdorff 测度测量 $E$ 都得到零; 用比它更高维的 Hausdorff 测度测量 $E$ 都得到 $\infty$. 确实, 令
$$
s_*(E) = \inf\{s \in [0, \infty) : \mathcal{H}^s(E) = 0\}.
$$
注意如果右端中集合为空, 用惯例 $\inf \varnothing = \infty$. 自行验证该定义式与上方的文字描述吻合. 我们称如上定义的 $s_*(E)$ 为 $E$ 的 **Hausdorff 维数**(Hausdorff dimension), 也记成 $\dim_H E$.

**注记.** *Hausdorff* 维数一般不是整数, 其刻画确实满足我们的预期: 找到适合集合 $E$ 的几何特点的维数, 使得相应的“测度”有特点. 但是注意, 即便对 $s_* = \dim_H E$, 不一定有 $0 < \mathcal{H}^{s_*}(E) < \infty$(也就是说用该维数的 *Hausdorff* 测度测量该集合, 测度仍然可能是褪化情形. 也就是说 $s = \dim_H A$ 且 $\mathcal{H}^s(A) = 0$ 是可以发生的), 但无论如何 $\dim_H E$ 作为唯一的临界维数是确定的.

在欧氏空间 $\mathbb{R}^n$ 中, 前面的命题告诉我们 $E \subset \mathbb{R}^n$ 的 *Hausdorff* 维数必然不超过 $n$. 但是在更一般的度量空间 $X$ 中, $\dim_H X$ 或者是其中的集合的 *Hausdorff* 维数可以是无穷.

**注意:** 即便 $E \subset \mathbb{R}^n$ 满足 $\dim_H E = k \in \{1, \dots, n-1\}$ 是整数, 并且 $0 < \mathcal{H}^k(E) < \infty$, $E$ 也不一定是 $\mathbb{R}^n$ 中的 $k$ 维子流形!

从定义看, 计算一个集合的 *Hausdorff* 维数就不是一件特别容易的事情. 我们以 $\mathbb{R}^n$ 中的开集为例来计算一下. 显然, 我们期待 $\dim_H G = n$ 对所有非空的开集 $G$ 成立.

**例子 ($\mathbb{R}^n$ 中开集的 Hausdorff 维数是 $n$).** 任取非空开集 $G$. 有前面命题已知 $\dim_H G \le n$. 我们再来证明 $\dim_H G \ge n$. 为此只需证明 $\mathcal{H}^n(G) > 0$. 固定 $\delta > 0$, 假设 $\{C_j\}_{j=1}^\infty$ 是 $G$ 的一个 cover 并且每个 $\text{diam} C_j \le \delta$, 显然我们可以构造半径是 $\text{diam} C_j$ 的闭球 $\overline{B}_j$ 使得 $C_j \subset \overline{B}_j$(任取 $C_j$ 中一点为中心, 取半径为 $\text{diam} C_j$ 即可), 则显然有
$$
\sum_{j=1}^\infty \alpha(n) \left(\frac{1}{2}\text{diam} C_j\right)^n = \frac{1}{2^n} \sum_{j=1}^\infty m_n(B_j) \ge 2^{-n} m_n(G) > 0.
$$
对覆盖球极小值得到 $\mathcal{H}_\delta^s(G) \ge 2^{-n} m_n(G)$. 再令 $\delta \to 0$ 得到 $\mathcal{H}^s(G) \ge 2^{-n} m_n(G) > 0$. 因此 $\dim_H G \ge n$ 从而 $\dim_H G = n$.

利用例子中的结论不难验证:
- 对于 $\mathbb{R}^n$ 中的非空开集 $G$, 对 $s < n$, 有 $\mathcal{H}^s(G) = \infty$.
- 对于 $\mathbb{R}^n$ 中的非空开集 $G$, 对 $s < n$, $\mathcal{H}^s$ 限制在 $G$ 上不是 $\sigma$-有限的 (留作练习), 从而也不是 Radon 测度.
- 对于 $\mathbb{R}^n$ 上的 $\mathcal{H}^n$, 由于 $\mathcal{H}^n([-1,1]^n) < \infty$(这从命题4.2(3)的证明过程易见), 因此 $\mathcal{H}^n$ 是 $\mathbb{R}^n$ 上的 $\sigma$-有限的测度(实际上, 我们马上看到它就是 Lebesgue 测度!).

---

**练习 4.2.** 在 $\mathbb{R}$ 上考虑集合 $\mathbb{Q}$. 验证 $\dim_H \mathbb{Q} = 0$, $\mathcal{H}^s(\mathbb{Q}) = 0$ 对所有的 $s > 0$ 成立, 并且 $\mathcal{H}^0(\mathbb{Q}) = \infty$. 由此又得到 $\dim_H \mathbb{Q}^c = 1$ 因为 $\mathbb{Q}$ 和 $\mathbb{Q}^c$ 都是 Borel 集从而有 $\mathcal{H}^s(\mathbb{Q}^c) = \infty$ 对所有的 $s \in [0, 1]$ 成立.

**注记. 有用!** 根据 *Hausdorff* 维数的定义, 有如下实用的事实:
- 如果 $\mathcal{H}^s(A) < \infty$, 则 $\dim_H A \le s$.
- 如果 $\mathcal{H}^s(A) > 0$, 则 $\dim_H A \ge s$.

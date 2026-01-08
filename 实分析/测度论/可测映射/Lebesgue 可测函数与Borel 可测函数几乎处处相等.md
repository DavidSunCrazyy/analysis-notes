
引理 1.69. 对任意的 $f \in \mathcal{L}(\mathbb{R}^n, \mathcal{M}(\mathbb{R}^n), m; \overline{\mathbb{R}})$, 存在 $\tilde{f} \in \mathcal{L}(\mathbb{R}^n, \mathcal{B}(\mathbb{R}^n), m; \overline{\mathbb{R}})$ 使得 $f = \tilde{f}$, $m$-a.e. 也就是说, 每个 Lebesgue 可测函数都与一个 Borel 可测函数几乎处处相等, 并且只差一个 Borel-零测集。确切的说, 存在 Borel-零测集 $N$, 和 Borel-可测函数 $\tilde{f}$, 使得 $f = \tilde{f}$ 在 $N^\complement$ 上成立 (因此, $\{f \neq \tilde{f}\}$ 是 Lebesgue-零测集)。

证明一. 我们用典型方法。

- 对 $f = \mathbf{1}_E, E \in \mathcal{M}(\mathbb{R}^n)$, 利用命题 1.21, 存在 $G_\delta$ 集 $G$(特别的, $G \in \mathcal{B}(\mathbb{R}^n)$) 使得 $E \subset G$ 并且 $m(G \setminus E) = 0$; 由于 Lebesgue-可测结构是 Borel-可测结构的完备化 (前面我们有两种方式证明该结论: 一是内、外-正则性; 二是对半环结构上 $\sigma$-有限预测度扩张出的测度空间的性质) 存在 $N$ 为 Borel-零测集使得 $G \setminus E \subset N$. 令 $\tilde{f} = \mathbf{1}_{N^\complement}$, 则 $\{f \neq \tilde{f}\} = G \setminus E \in \mathcal{M}(\mathbb{R}^n)$ 是零测集, $f = \tilde{f}$ 在 Borel-零测集 $N$ 外成立。从而命题对指示函数成立。

- 对非负实值简单函数 $f \in \mathcal{SP}_+(\mathbb{R}^n, \mathcal{M}(\mathbb{R}^n), m; \mathbb{R})$, $f$ 是有限多个指示函数的 (非负系数的) 线性组合, 对每个指示函数利用第一步的结论得到相应的 Borel-可测的指示函数, 按相同的系数组合即可。注意到该线性组合仍是 Borel-可测函数, 并且它与 $f$ 不同的点集为一个 Lebesgue-零测集, 它与 $f$ 在一个 Borel-零测集外相同; 故命题对实值非负简单函数成立。

- 对一般的非负 Lebesgue 可测函数 $f \in \mathcal{L}_+(\mathbb{R}^n, \mathcal{M}(\mathbb{R}^n); \overline{\mathbb{R}})$, 令 $f_n$ 为一列取实值的非负简单函数, 单调递增逐点收敛至 $f$. 对每个 $f_j$, 应用第二步得到的 Borel-可测的函数 $\tilde{f}_j$, 并且 $E_n := \{\tilde{f}_j \neq f_j\}$ 为 Lebesgue-零测集。则 $N = \cap_{j \in \mathbb{N}^*} E_j$ 仍是 Borel-零测集, 且在它的补集上 $\tilde{f}_n = f_n$ 对所有的 $n \in \mathbb{N}$ 成立。从而 $\tilde{f} := \lim_{n \to \infty} (\tilde{f}_n) \mathbf{1}_{N^\complement}$ 是 Borel-可测的函数, 并且 $\tilde{f} = f$, 对 $x \in N^\complement$ 成立, 自然有 $\{\tilde{f} \neq f\}$ 为 Lebesgue-零测集. 故命题对非负 Lebesgue 可测函数成立。

- 对 $f \in \mathcal{L}^1(\mathbb{R}^n, \mathcal{M}(\mathbb{R}^n); \overline{\mathbb{R}})$, 有 $f_+, f_-$ 均属于 $\mathcal{L}_+ \cap \mathcal{L}^1(\mathbb{R}^n, \mathcal{M}(\mathbb{R}^n); \overline{\mathbb{R}})$. 根据上一步的结论, 存在 Borel-函数 $\tilde{f}_1 \in \mathcal{L}_+^1(\mathbb{R}^n, \mathcal{B}(\mathbb{R}^n))$ and $\tilde{f}_2 \in \mathcal{L}_+^1(\mathbb{R}^n, \mathcal{B}(\mathbb{R}^n))$, 以及相应的 Borel-零测集 $N_1$, $N_2$ 使得

  $$
  \tilde{f}_1 = f_1 \text{ 在 } N_1 \text{ 外成立}; \; \tilde{f}_2 = f_2 \text{ 在 } N_2 \text{ 外成立}.
  $$

  由于 $f_1, f_2$ 几乎处处有限, $\tilde{f}_1, \tilde{f}_2$ 也是如此。从而 $N := N_1 \cup N_2 \cup \{\tilde{f}_1 = \infty\} \cup \{\tilde{f}_2 = \infty\}$ 仍然是一个 Borel-零测集, 令

  $$
  \tilde{f} = \mathbf{1}_{N^\complement}(\tilde{f}_1 - \tilde{f}_2)
  $$

  则 $\tilde{f}$ 是 Borel-可测函数, 并且 $\tilde{f} = f$ 在 $N^\complement$ 上成立.

引理得证。$\square$

证明二. 我们用 Lusin 定理. 对任意的 $k \in \mathbb{N}^*$, 存在闭集 $F_k$, 使得 $m(\mathbb{R}^n \setminus F_k) < 1/k$, 并且 $f \in C(F_k)$ (或者说存在 $g_k \in C(\mathbb{R}^n)$ 使得 $f = g$ 在 $F_k$ 上成立). 令 $F = \cup_k F_k$, 则 $F \in \mathrm{F}_\sigma$ 是 Borel 集, $\mu(\mathbb{R}^n \setminus F) = 0$.

对每个 $k$, 令 $f_k = f \mathbf{1}_{F_k} = g_k \mathbf{1}_{F_k}$, 则 $f_k$ 是 Borel-可测的函数 ($g_k$ 连续, $\mathbf{1}_{F_k}$ 是闭集的指示函数). 容易验证 $f_k \to f \mathbf{1}_F$ 在 $F$ 上逐点收敛 (不妨假设 $F_k$ 为递增的闭集列). 因此 $\tilde{f} := f \mathbf{1}_F$ 仍然是 Borel-可测的函数并且满足引理的要求. $\square$

注记. 一点说明. 证明一的证明仅用到抽象测度空间中的公理框架, 可以进行推广 (当然, 定理二在 Radon 测度空间的框架下也可以推广).

- 引理中的结论可以推广为: 如果 $(\Omega, \overline{\mathcal{F}}, \overline{\nu})$ 是 $(\Omega, \mathcal{F}, \nu)$ 的完备化。则: 如果 $f$ 是 $\overline{\mathcal{F}}$-可测的, 则存在 $\mathcal{F}$-可测的函数 $g$, 使得 $f = g, \overline{\nu}$-a.s..
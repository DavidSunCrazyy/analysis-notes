 如果$E \in \mathcal{M}\left(\mathbb{R}^n\right), \mu(E)<\infty, f \in \mathcal{L}^0(E)$, 则: 对任意的 $\varepsilon>0$, 存在闭集 $F_{\varepsilon} \subset E$, 使得 $m\left(E \backslash F_{\varepsilon}\right)<\varepsilon$, 并且 $\left.f\right|_{F_{\varepsilon}}: F_{\varepsilon} \rightarrow \mathbb{R}$ 连续。
注意定理的结论不是 $f: E \rightarrow \mathbb{R}$ 在 $x \in F_{\varepsilon}$ 处连续!

证明：我们仅对 $m(E) < \infty$ 的情形给出证明，$m(E)$ 无限的情形留作思考。利用定理 1.35 中我们可以构造阶梯函数序列 $\{f_n\}$，使得 $f_n \to f$, $m$-a.e. 由于每个 $f_n$ 是阶梯函数，可以取 $A_n \subset E$, $m(A_n) < 2^{-n}$, 使得 $f_n$ 在 $E \setminus A_n$ 上连续。具体的，$f_n$ 是阶梯函数，支在一些内部不交的长方体上，取 $A_n$ 是这些长方体的边界的一个小邻域即可。

给定 $\varepsilon > 0$，取 $N \in \mathbb{N}^*$ 充分大使得 $\sum_{n \ge N} 2^{-n} < \varepsilon/3$。另一方面，由 Egorov 定理，存在闭集 $K_\varepsilon \subset E$ 使得 $\mu(E \setminus K_\varepsilon) < \varepsilon/3$，并且 $f_n \Rightarrow f$ 在 $K_\varepsilon$ 上成立。令

$$
\widetilde{F}_\varepsilon = K_\varepsilon \setminus \left( \cup_{n \ge N} A_n \right).
$$

则 $f_n|_{\widetilde{F}_\varepsilon}$ 是 $\widetilde{F}_\varepsilon$ 上一致收敛的一列连续函数，故其极限 $f|_{\widetilde{F}_\varepsilon}$ 连续。同时，易见 $m(E \setminus \widetilde{F}_\varepsilon) \le 2\varepsilon/3$。只需再找 $\widetilde{F}_\varepsilon$ 的一个闭子集 $F_\varepsilon$，使得 $m(\widetilde{F}_\varepsilon \setminus F_\varepsilon) < \varepsilon/3$ 即可。
$\square$

推论 1.40. 假设 $f \in \mathcal{L}^0(E)$, $E \in \mathcal{M}(\mathbb{R}^n)$. 任给 $\varepsilon > 0$, 存在 $g \in C(\mathbb{R}^n)$ 使得 $m(\{x \in E : f(x) \ne g(x)\}) < \varepsilon$. 特别的, 如果 $m(E) < \infty$, 还可取 $g$ 有紧支集.

我们只需应用 Tietze 延拓定理. 证明参见 Armstrong, “Basic Topology” 第 2.4 节. 定理叙述还可以再稍作推广到正规拓扑空间.

定理 1.41. 假设 $(X,d)$ 是度量空间, $F$ 是闭集, $f \in C(F;\mathbb{R})$. 则存在 $g \in C(X;\mathbb{R})$ 使得 $f = g|_F$.

**推论 1.40 的证明.** 首先取闭集 $F$ 使得 $f|_F$ 是取实值的连续函数, 再利用 Tietze 延拓定理得到 $g \in C(\mathbb{R}^n)$ 使得 $g|_F = f$. 从而 $\{f \ne g\} \cap E$ 的测度小于 $m(E \setminus F)$, 小于 $\varepsilon$.

如果 $m(E) < \infty$, 则取 $L > 0$ 足够大使得 $m(E \setminus \overline{B}(0,L)) < \varepsilon/3$, 取 $g_1 \in C(\mathbb{R}^n)$ 同上使得 $m(\{f \ne g\} \cap E) < \varepsilon/3$. 再构造截断函数 $\rho \in C(\mathbb{R}^n;[0,1])$ 使得 $\rho(x) = 1$ 在 $\overline{B}(0,L)$ 上成立, $\rho = 0$ 在 $B(0,L+1)$ 外成立. 从而 $g = \rho \cdot g_1$ 是有紧支集的连续函数, 并且

$$
\{f \ne g\} \cap E \subset (E \setminus B(0,L)) \cup (B(0,L) \cap E \cap \{f \ne g\})
$$

其测度不超过 $\varepsilon$. $\square$

注：**定理（Tietze extension theorem）**  
设 $X$ 是一个**正规**拓扑空间（特别地，度量空间是正规的），$F \subset X$ 是闭子集，  
$f : F \to \mathbb{R}$ 是连续函数（可取广义实数，但通常考虑有界情形，不过无界也可延拓）。  
那么存在连续函数 $g : X \to \mathbb{R}$ 使得  
$$
g|_F = f.
$$
如果 $f$ 有界，即 $|f(x)| \le M$ 对所有 $x \in F$，那么可以要求 $|g(x)| \le M$ 对所有 $x \in X$。
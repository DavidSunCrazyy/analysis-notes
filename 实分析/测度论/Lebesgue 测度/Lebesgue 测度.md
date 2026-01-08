## Lebesgue-Stieltjes 测度的构造
$\mathbb{R}$上的Lebesgue测度由[[准分布函数]]$F(x)=x$生成。
对高维情形，一种直接的方法是将区间换成高维方体。
半环$\mathscr{Q}_{\mathbb{R}^n}=\left\{(a, b]: a, b \in \mathbb{R}^n\right\}$
**利用 [[Carathéodory-Hahn-Kolmogorov测度扩张定理]] 进行构造**
我们称由 $\mathbb{R}^n$ 上的半环 $\mathscr{Q}_{\mathbb{R}^n}$ 上的[[预测度]] $\nu$ 定义的[[外测度]] $\nu^*$ 经 [[Carathéodory条件]]确定的[[完备的]][[测度空间]] $\left(\mathbb{R}^n, \mathscr{F}_{\nu^*},\left.\nu^*\right|_{\mathscr{F}_{\nu^*}}\right)$ 为 $\mathbb{R}^n$ 上的**Lebesgue 测度空间**，专门记为 $\left(\mathbb{R}^n, \mathcal{M}\left(\mathbb{R}^n\right), m\right)$. 称在 $\mathcal{M}\left(\mathbb{R}^n\right)$ 中的集合 $A \subset \mathbb{R}^n$ 为 **Lebesgue 可测集**(Lebesgue measurable set), 称 $m$ 为 $\mathbb{R}^n$ 上的**Lebesgue 测度** (Lebesgue measure)。

## 正则性相关的构造
称$E\subset \mathbb{R}^n$是Lebesgue可测的，如果对任意$\epsilon>0$，存在$G$开集，使得
$$E\subset G,m^*(G\backslash E)<\epsilon$$
这样选取的Lebesgue可测集构成一个[[σ-代数]]。

**定理 $\mathbb{R}^n$ 上的 Lebesgue 测度满足：**
(1) 对所有的 $E \subset \mathbb{R}^n$, $m^*(E) = \inf\{m(G) : E \subset G, G \text{ 为开集}\}$.
(2) 对所有的 $E \in \mathcal{M}(\mathbb{R}^n)$, $m(E) = \sup\{m(K) : K \subset E, K \text{ 为紧集}\}$.

**推论** 如果 $E \subset \mathbb{R}^n$ 满足 $E \in \mathcal{M}(\mathbb{R}^n)$, 则存在 $G_\delta$ 集 $A$ 和 $F_\sigma$ 集 $B$, 使得 $F \subset E \subset A$, 并且 $m(A \setminus E) = 0$, $m(E \setminus F) = 0$.

**定理 (Lebesgue 可测空间的等价刻画).** 记
$$
\mathscr{A} = \{E \subset \mathbb{R}^n : \forall \varepsilon > 0, \exists \text{开集 } G, \text{ s.t., } E \subset G, \text{ 并且 } m^*(G \setminus E) < \varepsilon\}.
$$
则 $\mathscr{A} = \mathcal{M}(\mathbb{R}^n)$.
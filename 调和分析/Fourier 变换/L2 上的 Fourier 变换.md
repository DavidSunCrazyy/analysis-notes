
 $L^2$ 上的 Fourier 变换

现在我们可以定义 $L^2(\mathbb{R})$ 上的 Fourier 变换。我们利用稠密子空间上的线性映射的延拓. 一般的, 如果 $X$ 和 $Y$ 是 Banach 空间, $V$ 是 $X$ 的稠密子空间, $L: V \rightarrow Y$ 是一个连续的线性映射, i.e., $L$ 是线性的并且存在 $C \in(0, \infty)$ 使得
$$
\|L(x)\|_Y \leq C\|x\|_X, \quad \forall x \in V
$$
则存在唯一的线性映射 $\widetilde{L}: X \rightarrow Y$ 满足, $\widetilde{L}$ 是连续的, 并且 $\left.\widetilde{L}\right|_V=L$. 事实上, 对任意的 $x \in X$,
$$
\widetilde{L}(x)=\lim _{n \rightarrow \infty} L\left(x_n\right),
$$
其中 $\left\{x_n\right\} \subset V,\left\|x_n-x\right\|_X \rightarrow 0$. 确实, 根据 $L$ 的连续性得到 $\left\{L\left(x_n\right)\right\}$ 是 $Y$ 中的 Cauchy 列, 从而收玫。这样定义的 $\widetilde{L}$ 是线性映射, 有连续性, 并且不依赖 Cauchy 列 $x_n \rightarrow x$ 的选取。
现在取 $X=\left(L^2(\mathbb{R}),\|\cdot\|_{L^2}\right), V=\mathscr{S}, L=\left.\mathscr{F}\right|_{\mathscr{S}}$. 应用连续线性算子的延拓得到
$$
\mathscr{F}_{L^2} \quad: \quad L^2(\mathbb{R}) \rightarrow L^2(\mathbb{R}),
$$
仍记 $\hat{f}=\mathscr{F}_{L^2}(f)$. 我们称 $\mathscr{F}_{L^2}$ 为 $L^2(\mathbb{R})$ 上的 Fourier 变换。
根据构造有:
命题：$\mathscr{F}_{L^2}:L^2\to L^2$是线性同构，并且有Plancherel 等式成立：
$\|\hat{f}\|_{L^2}=\sqrt{2\pi}\|f\|_{L^2}$

$L^\infty$也就是 $X$ 上的[[本质有界函数空间]]。

### 2.1.6 $L^\infty$ 空间及其若干性质

类似的，我们可以考虑 $L^\infty(X, \mathscr{F}, \mu)$ 空间，也就是 $X$ 上的本质有界函数组成的空间。前面已有定义；在限制 $\mathbb{R}$ 中取值的规定下，有

$$
L^\infty = \mathcal{L}^\infty(X, \mathscr{F}, \mu; \mathbb{R}) / {=}, m\text{-a.e.} = \mathcal{L}^\infty(X) / \mathcal{N}. \tag{1.2}
$$

这里，

$$
\begin{aligned}
\mathcal{L}^\infty(X, \mathscr{F}, \mu; \mathbb{R}) &= \{ f \in \mathcal{L}(X; \mathbb{R}) : \|f\|_{L^\infty} < \infty \}, \\
\|f\|_{L^\infty} &= \mathrm{esssup}_{\omega \in X} |f(\omega)| := \inf\{ \alpha \in [0, \infty] : |f| \leq \alpha, \mu\text{-a.e.} \}
\end{aligned}
$$

为了验证(1.2)中的第二个等号，只需验证 $\mathcal{N}$ 是 $\mathcal{L}^\infty$ 的线性子空间，以及对 $f, g \in \mathcal{L}^\infty$，有 $f - g \in \mathcal{N}$ 当且仅当 $f = g$, $\mu$-a.e., 这些都是显然的。

类比对 $L^1(X, \mathscr{F}, \mu)$ 的研究，可以证明：

- $(L^\infty(X, \mathscr{F}, \mu), \|\cdot\|_{L^\infty})$ 是一个 Banach 空间，这里 $\|[f]\|_{L^\infty} := \|f\|_{L^\infty}$ 且该定义不依赖于代表元的选取。
- $\mathcal{SP}(X, \mathscr{F}, \mu; \mathbb{R}) \subset \mathcal{L}^\infty(X)$, 且视之为 $L^\infty(X)$ 的子空间，有 $\mathcal{SP}(X)$ 在 $L^\infty(X)$ 中稠密。

---

考虑 $(X, \mathscr{F}, \mu) = (\mathbb{R}^n, \mathscr{M}, m)$ 的情形，也有

- $L^\infty(\mathbb{R}^n)$ 有平移不变性，伸缩不变性。平移变换和伸缩变换都是等距同构。但是平移变换 $\tau_h$ 和伸缩变换 $S_\delta$（分别在 $h = 0_{\mathbb{R}^n}$ 和 $\delta = 1$ 处）没有连续性。
- $\mathcal{ST}(\mathbb{R}^n), C_c(\mathbb{R}^n), C_c^\infty(\mathbb{R}^n)$ 都在 $L^\infty(\mathbb{R}^n)$ 中（含义如前）但是这些都不是稠密子空间。例如，$f(x) \equiv 1 = \mathbf{1}_{\mathbb{R}^n}$ 不可能被有紧支集的函数在 $L^\infty$ 中逼近，而前面这个几个函数空间中的函数都有紧支集。
- 实际上，$C_c(\mathbb{R}^n)$ 在 $L^\infty$ 中的闭包是 $C_0(\mathbb{R}^n) := \{ f \in C(\mathbb{R}^n) : \lim_{|x| \to \infty} f(x) = 0 \}$。注意，$C(\mathbb{R}^n)$ 自身不是 $L^\infty$ 的子空间。
- 考虑函数空间 $C_b(\mathbb{R}^n) := C(\mathbb{R}^n) \cap L^\infty(\mathbb{R}^n)$。不难看出 $C_b(\mathbb{R}^n)$ 在 $L^\infty$ 范数（度量）下的收敛即第一学期所说的一致收敛。因此即便 $C_b(\mathbb{R}^n)$ (其中函数未必有紧支集) 也不在 $L^\infty(\mathbb{R}^n)$ 中稠密。
- **可分性**。我们称一个度量空间是可分的，如果它有一个可数的稠密子集。不难验证 $L^1(\mathbb{R}^n)$ 是可分的，(例如考虑二进闭方体的指示函数的有理线性组合)；但是 $L^\infty(\mathbb{R}^n)$ 不是可分的。
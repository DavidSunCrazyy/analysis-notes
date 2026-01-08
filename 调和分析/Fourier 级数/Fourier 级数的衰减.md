
调和函数的平均值等式和最大值原理在高维也都成立。此外， $\mathbb{R}^n$ 中单位球上的调和函数也有表示公式
$$
u(\mathbf{x})=\frac{1}{\operatorname{Area}\left(\mathbf{S}^{n-1}\right)} \int_{\mathbf{S}^{n-1}} \frac{1-|\mathbf{x}|^2}{|\mathbf{x}-\mathbf{y}|} f(\mathbf{y}) d \sigma(\mathbf{y})
$$
Fourier 系数的衰减
我们先从一个上个学期就已经（隐含地）证明过的结论开始：
对任意的连续函数 $f \in C(\mathbb{T})$, 如果它对应的 Fourier 级数
$$
\sum_{k \in \mathbb{Z}} \widehat{f}(k) e^{i k x}
$$
是绝对收敛的，即
$$
\sum_{k \in \mathbb{Z}}|\widehat{f}(k)|<\infty, \quad \text { (注意，这只是对 Fourier 系数的要求) }
$$
即 $\{\hat{f}(n)\} \in \ell^1(\mathbb{Z})$. 那么 Fourier 级数部分和 $S_N(f)(x)=\sum_{-N \leqslant k \leqslant N} \widehat{f}(k) e^{i k x}$ 定义的函数序列 $\left\{S_N(f)\right\}$ 是一致收敛的：对任意的 $x \in \mathbb{T}, \lim _{n \rightarrow \infty} S_N(x)=f(x)$ 并且
$$
\lim _{N \rightarrow \infty}\left\|S_N(f)-f\right\|_{L^{\infty}}=0 .
$$
证明：我们在 $\left(C(\mathbb{T}),\|\cdot\|_{L^{\infty}}\right)$ 上考虑这个问题。我们注意到：
$$
\sum_{k \in \mathbb{Z}}|\widehat{f}(k)|=\sum_{k \in \mathbb{Z}}\left\|\widehat{f}(k) e^{i k x}\right\|_{L^{\infty}}
$$

所以, 这个函数级数在 $\left(C(\mathbb{T}),\|\cdot\|_{L^{\infty}}\right)$ 中绝对收敛, 从而
$$
g(x)=\lim _{N \rightarrow \infty} S_N(x)=\lim _{N \rightarrow \infty} \sum_{-N \leqslant k \leqslant N} \widehat{f}(k) e^{i k x}
$$
是良好定义的并且是 $\mathbb{T}$ 上连续函数（或者 $\mathbb{R}$ 上的连续周期函数)。以下只要证明 $f=g$ 即可。
由于 $f$ 和 $g$ 都是连续函数 (所以是 $L^2$ 的), 根据 $L^2$ 的理论, 只要验证它们具有相同的 Fourier 系数是即可。为此, 首先利用控制收玫定理和 $S_N \rightrightarrows g$ 推出 $S_N(f) \xrightarrow{L^2} g$. 当然依 $L^1$ 收玫也成立。因此, 利用求 Fourier 系数这个算子的连续性, 得到
$$
\hat{g}(n)=\lim _{N \rightarrow \infty}\left\langle S_N(f), e^{i n \theta}\right\rangle=\hat{f}(n), \quad \forall n \in \mathbb{Z} .
$$

由 Fourier 系数决定函数知, $g=f$ 在 $L^1$ 意义下成立。又已知 $f \in C(\mathbb{T})$, 故 $g=f$ 在 $C(\mathbb{T})$ 意义下成立。从而 $S_N(f)$ 一致收敛到 $f$.



由Riemann-Lebesgue定理得到
### 函数Fourier系数的衰减速度 $\iff$ 函数的光滑性


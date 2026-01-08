顾名思义, $\mathscr{S}$ 中的元素是 $\mathbb{R}$ 上的满足如下条件的光滑函数 $\varphi$ : 对任意的 $k, \ell \in \mathbb{N}$, 存在 $C_{k, \ell} \in(0, \infty)$使得
$$
\left|\varphi^{(\ell)}(x)\right| \leq \frac{C_{k, \ell}}{(1+|x|)^k}, \quad \forall x \in \mathbb{R} .
$$

也就是说 $\varphi$ 的任意阶导数都有任意阶多项式倒数衰减。我们将 $\mathscr{S}$ 称为 $\mathbb{R}$ 上的Schwartz 空间 （Schwartz space），或者说（光滑）速降函数空间。

. $\mathscr{S}$ 的如下性质是重要的:
- $\mathscr{S}$ 是一个线性空间。
- $C_c^{\infty} \subsetneq \mathscr{S} \subsetneq L^p$, 对所有 $p \in[1, \infty]$ 成立。(例如, $e^{-x^2} \in \mathscr{S} \backslash C_c^{\infty}$.)
- $f, g \in \mathscr{S}$, 则 $f g \in \mathscr{S}, f * g \in \mathscr{S}$. (验证速降时总是对任意固定的 $k, \ell$, 得到衰减即可。)
- $f \in \mathscr{S}$, 则 $f^{\prime} \in \mathscr{S}, x f \in \mathscr{S}$, 进而 $x^k f^{(\ell)} \in \mathscr{S}$ 对所有的 $k, \ell \in \mathbb{N}$ 成立。
- $f \in \mathscr{S}$, 则平移 $\tau_h f \in \mathscr{S}$, 伸缩 $S_\delta f \in \mathscr{S}$ (回忆 $S_\delta(f)(x)=f(\delta x)$ ), 对所有的 $h \in \mathbb{R}$ 和 $\delta>0$成立。
更重要的是, Fourier 变换在 $\mathscr{S}$ (作为 $L^1$ 的子空间, Fourier 变换在其上有定义) 上有很好的性质：

对任意的 $f, g \in \mathscr{S}, h \in \mathbb{R}$ 和 $\delta>0$, 有:
(i) $\mathscr{F}\left(\partial_x f\right)(\xi)=i \xi \mathscr{F}(f)(\xi)$, 记为 $\mathscr{F} \circ \partial_x=M_{i \xi} \mathscr{F}$. (此处和下面, $M_g$ 指乘积算子 $M_g f=g f$.)
(ii) $\mathscr{F}(x f(x))=\left(i \partial_{\xi}\right) \hat{f}(\xi)$, 记为 $\mathscr{F} \circ M_x=\left(i \partial_{\xi}\right) \circ \mathscr{F}$,
(iii) $\mathscr{F}\left(\tau_h f\right)(\xi)=e^{i h \xi} \hat{f}(\xi)$, i.e., $\mathscr{F} \circ \tau_h=M_{e^{i h \xi}} \circ \mathscr{F}$.
(iv) $\mathscr{F}\left(e^{i h x} f(x)\right)(\xi)=\hat{f}(x-h)$, i.e., $\mathscr{F} \circ M_{e^{i h \xi}}=\tau_{-h} \circ \mathscr{F}$.
(v) $\mathscr{F}\left(S_\delta(x)\right)(\xi)=\frac{1}{\delta} \hat{f}\left(\frac{\xi}{\delta}\right)$, i.e., $\mathscr{F} \circ S_\delta=M_{\frac{1}{\delta}} \circ S_{\frac{1}{\delta}} \circ \mathscr{F}$.
(vi) $\mathscr{F}(f g)=\frac{1}{2 \pi} \hat{f} * \hat{g}$.
(vii) $\mathscr{F}(f * g)=\hat{f} \hat{g}$.

定理：
1. $\mathscr{F}$限制在$\mathscr{S}$上是$\mathscr{S}$到$\mathscr{S}$的双射，$\mathscr{F}^{-1}(g)= \check{g}$
2. (Plancherel 等式) 对任意$\varphi\in \mathscr{S}$，$\|\mathscr{F}(\varphi)\|^2_{L^2(\mathbb{R}_\xi)}= 2\pi \|\varphi\|^2_{L^2(\mathbb{R}_x)}$

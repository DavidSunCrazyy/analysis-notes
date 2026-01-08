## mollification


假设$\rho$是一个[[磨光子]]，对任意的$\varepsilon>0$，我们定义
$$\rho_\varepsilon(x) := \frac{1}{\varepsilon^n}\rho(\frac{x}{n})$$
则$\rho_\varepsilon \in C_c^\infty (\mathbb{R}^n)$，支集为$\varepsilon \operatorname{supp} \rho$.

如果$f\in \mathcal{L}_{loc}^1(\mathbb{R}^n)$,i.e. $f$ 限制在任何一个紧集上是可积的，我们可以定义
$$f^\varepsilon(x):=f*\chi_\varepsilon=\int_{\mathbb{R}^n}f(x-y)\chi_\varepsilon(y)dy $$

确实, $f^{\varepsilon}$ 是良定义的, 因为对每个 $\varepsilon>0, \chi_{\varepsilon}$ 有紧支集 $K$, 从而对每个固定的 $x$, 考察第二个积分, 它可以写成
$$
\int_{\mathbb{R}^n} f(y) \chi_{\varepsilon}(x-y) \mathbf{1}_{x+\tilde{K}}(y) d y
$$

其中 $\tilde{K}=-K$. 被积函数中 $\chi_{\varepsilon}$ 有界, 而 $f 1_{x+\tilde{K}}$ 可积（因为这个集合是紧集)。从而 $f^{\varepsilon}$ 逐点有定义。实际上, $f^{\varepsilon}$ 是光滑的。

命题：设 $\chi$ 是一个磨光子, 对每个 $\varepsilon>0, \chi_{\varepsilon}$ 的定义如上。则:
(i) 对任意的 $f \in C\left(\mathbb{R}^n\right)$, 当 $\varepsilon \rightarrow 0$ 时, $\int \chi_{\varepsilon} f \rightarrow f(0), f^{\varepsilon}(x) \rightarrow f(x)$ 在 $\mathbb{R}^n$ 的任何紧集上一致收敛。
(ii) 对任意的 $f \in L_{\mathrm{loc}}^1\left(\mathbb{R}^n\right), f^{\varepsilon} \in C^{\infty}\left(\mathbb{R}^n\right)$, 并且 $\partial^\alpha f^{\varepsilon}=\left(\partial^\alpha \chi_{\varepsilon}\right) * f$. 实际上, 对任意的 $g \in$ $C_c\left(\mathbb{R}^n\right)$, 有 $f * g \in C\left(\mathbb{R}^n\right)$ 。
(iii) 在 (ii) 的条件下, $f^{\varepsilon} \rightarrow f$ 在 $L_{\mathrm{loc}}^1$ 意义下收敛, i.e., 对任意的紧集 $K, f^{\varepsilon} \mathbf{1}_K \rightarrow f \mathbf{1}_K$ 在 $L^1\left(\mathbb{R}^n\right)$ 下收敛。

证明: (i) 的证明: 观察到 $\int_{\mathbb{R}^n} \chi_{\varepsilon}(x) d x=1$ （积分换元公式, 或者说是 Lebesgue 积分在伸缩变换下的性质)。因此,
$$
f^{\varepsilon}(x)-f(x)=\int[f(x-y)-f(x)] \chi_{\varepsilon}(y) d y .
$$

利用积分换元公式, 考虑换元 $z=\frac{y}{\varepsilon}$, 得到
$$
\mid \text { 上式右端 }|=| \int[f(x-\varepsilon z)-f(x)] \chi(z) d z\left|\leq \int\right| f(x-\varepsilon z)-f(x) \mid \mathbf{1}_{|z|<2} \chi(z) d z .
$$

考虑 $\mathbb{R}^n$ 中的任意紧集, 不妨设为 $K=[-R, R]^n$, 则由于 $|z| \leq 2$, 对所有 $\varepsilon \leq 1, x-\varepsilon z$ 和 $x$ 都被限制在 $K+\bar{B}_2$ 这个紧集中, 而 $f$ 在其上是一致连续的。因此, 对任意的 $\delta>0$, 只要 $\varepsilon$ 足够小,总有
$$
|f(x-\varepsilon z)-f(x)| \leq \delta, \quad \forall x \in K, \forall z \in \bar{B}_2 .
$$

从而上面的积分小于 $\delta \int \chi=\delta$. 这就说明了在 $\varepsilon \rightarrow 0$ 是, $f^{\varepsilon}$ 在 $K$ 上一致收玫到 $f$. 特别的, 注意到
$$
\int \chi_{\varepsilon}(x) f(x) d x=\tilde{\chi}_{\varepsilon} * f(0),
$$

其中 $\tilde{\chi}(\bullet)=\chi(-\bullet)$ 仍然是一个磨光子, (i) 中的第一个结论也成立。
(ii) 的证明: 我们已经说明了对 $f \in \mathcal{L}_{\text {loc }}^1$ 和 $g \in C_c\left(\mathbb{R}^n\right), f * g$ 是有定义的。任取 $x, x^{\prime} \in \mathbb{R}^n$, 有
$$
\begin{aligned}
\left|f * g(x)-f * g\left(x^{\prime}\right)\right| & =\left|\int\left[g(x-y)-g\left(x^{\prime}-y\right)\right] f(y)\right| \\
& \leq \int\left|g(x-y)-g\left(x^{\prime}-y\right)\right||f(y)| \mathbf{1}_{(x+\tilde{K}) \cup\left(x^{\prime}+\tilde{K}\right)}(y) d y .
\end{aligned}
$$


## 性质

1. $\varepsilon\to 0$时，$\int \chi_\varepsilon f \to f(0)$， $f^\varepsilon (x)\to f(x)$ 在任何紧集上一致收敛。
2. $f^\varepsilon \in C^\infty (\mathbb{R}^n)$


## 引理
设$\Omega$是$\mathbb{R}^n$上的开集，而$K\subset \Omega$是紧集，则存在截断函数$\chi$使得$\chi\in C^\infty (\Omega,\mathbb{R})$，$\chi(x) \in [0,1],\forall x\in \Omega$，并且$\operatorname \chi \subset \Omega$，而$\chi$ 在$K$的一个开邻域上恒为$1$.
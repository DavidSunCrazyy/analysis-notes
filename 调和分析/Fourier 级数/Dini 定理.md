假设$f\in L^1(\mathbb{T}),\theta\in\mathbb{T},L\in\mathbb{C}$，满足存在$\delta>0$使得
$$\int_0^\delta \frac{|f(\theta+\delta)+f(\theta-\delta)-2L|}{\xi}d \xi<\infty$$
则有$$\lim_{N\to \infty} S_N(f)(\theta) = L$$
[[Dini 定理]]的推论

### Dirichlet

 假设函数$f$是$\mathbb{T}$上的分段$C^1$函数，即存在$0<x_1<x_2<\cdots<x_{l-1}<x_l=2\pi=x_1$，使得$f$限制在每个区间$[x_k,x_{k+1}]$上都是$C^1$的（而函数 $f$ 本身在 $x_k$ 处可能不连续）。那么，对任意的$x_0\in \mathbb{T}$，$\{S_N(f)(x)\}_{N\ge 0}$ 在 $x=x_0$ 处收敛并且
$$\lim_{N\to \infty} S_N (f)(x_0) = \frac{f_{-}(x_0)+f_+(x_0)}{2}$$

假设$f\in C^\alpha(\mathbb{T})$，其中$0<\alpha<1$（注意，$Lip(\mathbb{T}\subset C^{0,\alpha} (\mathbb{T})$)。那么，对任意的$\theta\in \mathbb{T}$
$$\lim_{N\to \infty} S_N (f)(\theta) = f(\theta)$$

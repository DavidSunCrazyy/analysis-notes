假设 $\Omega_j \subset \mathbb{R}^{m_j}$ 是开集，其中 $j=1,2,3$，$f\colon\Omega_1\rightarrow \Omega_2$，$g\colon\Omega_2\rightarrow \Omega_3$是映射。
假设 $f$ 在点 $x_1\in \Omega_1$ 处[[可微]]，$g$ 在点 $x_2=f(x_1)\in \Omega_2$ 处[[可微]]，那么复合映射 $g \circ f$ 在 $x_1$ 处[[可微]]，并且
$$\bigl(d (g\circ f) \bigr)(x_1)=(dg)(f(x_1))\circ df(x_1).$$

**推论** 逆映射的微分
给定区域 $\Omega_1\subset \mathbb{R}^{n_1}$ 和 $\Omega_2\subset \mathbb{R}^{n_2}$ 和可微映射 $f\colon \Omega_1 \rightarrow \Omega_2$。
假设 $f$ 是双射并且其逆映射 $f^{-1}\colon\Omega_2\rightarrow \Omega_1$ 是可微的，那么
- $n_1=n_2$；
- $\mathrm{d}f(x)$是可逆的（等价于 ${\rm Jac}(f)(x)$ 的行列式是非零的）。
此时，对于任意的 $y\in \Omega_2$，我们有
$$df^{-1}(y)=\Bigl(df\big |_{x=f^{-1}(y)}\Bigr)^{-1}$$

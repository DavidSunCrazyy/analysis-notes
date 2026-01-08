[[Fourier 系数]]
定义 $f$ 的 Fourier 级数为形式级数
$$f(x)\sim \sum_{n\in \mathbb{Z}} \hat{f}(n)e^{in\theta}$$

考虑测度空间 $(\mathbb{Z},\mathscr{P}(\mathbb{Z}),\#)$
- $\mathscr{l}^1(\mathbb{Z}) = \{\{a_n\}:\sum |a_n|<\infty\}$
- $\mathscr{l}^2(\mathbb{Z}) = \{\{a_n\}:\sum |a_n|^2<\infty\}$
- $\mathscr{l}^\infty(\mathbb{Z}) = \{\{a_n\}:\sup |a_n|<\infty\}$

> 考虑的问题：这个形式级数什么时候收敛到$f(x)$。

对$f\in C(\mathbb{T})$，若$\{\hat{f}(n)\}\in l^1(\mathbb{Z})$。则$\lim_{n\to \infty} S_N(x) = f(x)$ 并且 $\lim_{N\to \infty} \| S_N-f\|_{L^\infty} = 0$

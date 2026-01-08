假设 $\Sigma$ 是 $\mathbb{R}^3$ 中的一个紧的 $C^2$ 可定向带边曲面（2 维子流形), 其边界 $\partial \Sigma$ (如果非空) 是若千条闭曲线的并。设 $\Sigma$ 的定向用单位法向量场 $\boldsymbol{\nu}$ 表示, 我们按如下要求给 $\partial \Sigma$ (如果非空) 定向：记 $\tau$ 是 $\partial \Sigma$ 上给出定向的单位切向量场，我们要求在每个 $p \in \partial \Sigma$ 处, $\boldsymbol{\nu} \times \boldsymbol{\tau}$ 指向 $\Sigma$. 则：对于任意的 $\Sigma$ 的邻域上的 $C^1$ 向量场 $X=(P, Q, R)$, 有
$$
\iint_{\Sigma}(\operatorname{curl} X) \cdot d \overrightarrow{\boldsymbol{\sigma}}=\oint_{\partial \Sigma} X \cdot d \vec{s}
$$

这也常写为
$$
\iint_{\Sigma}\left(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\right) d y \wedge d z+\left(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\right) d z \wedge d x+\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right) d x \wedge d y=\oint_{\partial \Sigma} P d x+Q d y+R d z
$$
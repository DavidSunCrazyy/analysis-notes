定理 2.12 ($\mathbb{R}^d$ 上的 Lebesgue 微分定理). 对 $f \in L^1(\mathbb{R}^d)$, 对几乎处处的 $x \in \mathbb{R}^d$, 有

$$
\lim_{|B|\to 0: x\in B} ⨍_B f(y)\,dy = f(x).
\tag{3.1}
$$

我们证明这个定理的思路与一维的情形完全相同，结论显然对连续函数处处成立，因此对任意的 $\varepsilon > 0$, 先取 $g \in C_c(\mathbb{R}^d)$ 使得 $\|g - f\|_{L^1} < \varepsilon$. 对每个 $x$ 和包含 $x$ 的开球 $B$,

$$
⨍_B f(y)\,dy - f(x) = ⨍_B (f - g)(y)\,dy + ⨍_B [g(y) - g(x)]\,dy + (g(x) - f(x)).
$$

当 $|B| \to 0$ 时右端第二项极限为 0, 因此

$$
\limsup_{|B|\to 0: x\in B} \left| ⨍_B f(y)\,dy - f(x) \right| \leq \mathcal{M}(f - g)(x) + |g(x) - f(x)|.
$$

这里 $\mathcal{M}(f - g)$ 是 $f - g \in \mathcal{L}^1$ 的极大函数. 如果我们对它有弱型不等式, 即可完成定理的证明。

定理 2.12 的证明. 根据前面的铺垫, 对任意的 $\varepsilon > 0$, 我们取 $g \in C_c(\mathbb{R}^d)$ 使得

$$
\limsup_{|B|\to 0: x\in B} \left| ⨍_{B(x,\delta)} f(y)\,dy - f(x) \right| \leq \mathcal{M}(f - g)(x) + |f(x) - g(x)|.
$$

因此对任意的 $\alpha > 0$,

$$
m\left( \left\{ \limsup_{|B|\to 0: x\in B} \left| ⨍_B f(y)\,dy - f(x) \right| > 2\alpha \right\} \right) \leq m(\{\mathcal{M}(f - g) > \alpha\}) + m(\{|f - g| > \alpha\})
$$

对极大函数 $\mathcal{M}(f - g)$ 应用弱型不等式, 对 $f - g$ 应用 Chebyshev 不等式, 上式右端被

$$
\left( \frac{3^d}{\alpha} + \frac{1}{\alpha} \right) \|f - g\|_{L^1} \leq \left( \frac{3^d}{\alpha} + \frac{1}{\alpha} \right) \varepsilon
$$

控制. 由于 $\varepsilon > 0$ 任意, 我们知对所有的 $\alpha > 0$,

$$
m\left( \left\{ \limsup_{|B|\to 0: x\in B} \left| ⨍_B f(y)\,dy - f(x) \right| > 2\alpha \right\} \right) = 0.
$$

进而

$$
m\left( \left\{ \limsup_{|B|\to 0: x\in B} \left| ⨍_B f(y)\,dy - f(x) \right| > 0 \right\} \right) = 0.
$$

也就是说 (3.2) 几乎处处成立.
$\square$

不难看出, 判断

$$
\limsup_{|B|\to 0: x\in B} ⨍_B f(y)\,dy = f(x)
$$

对一点是否成立以及是否对几乎处处的 $x$ 成立, 只需要 $f \in \mathcal{L}^1_{\text{loc}}(\mathbb{R}^d)$ (即**局部可积**, 指 $f\mathbf{1}_K$ 可积对所有的紧集 $K$ 成立). 确实, 对于固定的点 $x$, 由于看的是极限, 该积分是否收敛只与 $f$ 在局部的积分相关. 另一方面, 对于固定的 $x$, 该积分是否存在以及其极限都与 $L^1_{\text{loc}}$ ($\mathcal{L}^1_{\text{loc}}$ 关于几乎处处相等的等价类) 的代表元的选取无关 (自行验证)! 进一步的, 判断 (3.2) 是否几乎处处成立也只要求 $f \in L^1_{\text{loc}}$, 也与代表元的选取无关.

因此, 定理 2.12 可以推广到:

**定理 2.15 ($\mathbb{R}^d$ 上的 Lebesgue 微分定理).** 对 $f \in L^1_{\text{loc}}(\mathbb{R}^d)$, 对几乎处处的 $x \in \mathbb{R}^d$, 有

$$
\lim_{|B|\to 0: x\in B} ⨍_B f(y)\,dy = f(x).
\tag{3.2}
$$

**练习 2.4.** 证明上述定理. 例如, 只需对空间或者对函数进行适当的截断、拼接 (分段研究) 等.

**注记.** 在 Lebesgue 微分定理的陈述中, 对每个点 $x$, 我们选取 $\{B : x \in B\}$ 这样的球进行积分平均. 实际上我们也可以选取其他类型的收缩至 $x$ 点的集合族. 不难验证, 如果一族可测集合 $\{U_\alpha\}_{\alpha \in A}$ 满足: 存在 $c > 0$, 使得对任意的 $\alpha \in A$, 都存在包含 $x$ 的球 $B$ 且

$$
U_\alpha \subset B, \quad m(U_\alpha) \geq c m(B),
$$

则如果 Lebesgue 微分定理中的等式 (3.2) 对 $x$ 成立, 则:

$$
\lim_{m(U_\alpha)\to 0} ⨍_{U_\alpha} f(y)\,dy = f(x)
$$

仍然成立. 我们称这样的一族 $\{U_\alpha\}$ 是**正则地收缩至 $x$** (*regularly shrinking to $x$*) 的一族集合. 不难验证, $\{B(x,\delta)\}_{\delta>0}$, $\{Q(x,r)\}_{r>0}$ ($\infty$-范数下的半径为 $r$ 中心为 $x$ 的开球) 等都是正则收缩至 $x$ 的; 换成闭球也是如此. 另外, $\{x + [0,r]^d\}_{r>0}$, 也就是以 $x$ 为一个顶点的正方体族也是 (自行证明; 这类比与我们在一维中进行单边的积分平均). 注意, 正则收缩至 $x$ 的 $\{U_\alpha\}$ 允许 $x \notin U_\alpha$ 对所有 $\alpha$ 成立.

对 Hardy-Littlewood 极大函数, 我们也有类似的分析.

**练习 2.5.** 假设 $\{U_\alpha\}$ 是一族正则收缩至 0 的可测集, 证明如下的 Lebesgue 微分定理: $f \in \mathcal{L}^1_{\text{loc}}(\mathbb{R}^d)$, 则

$$
\lim_{|U_\alpha|\to 0} ⨍_{x+U_\alpha} f(y)\,dy = f(x), \quad \forall x, \, m\text{-a.e.}
$$

接下来我们看一些应用.
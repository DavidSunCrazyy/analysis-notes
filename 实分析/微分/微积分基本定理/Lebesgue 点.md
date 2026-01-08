**定义 2.2.** 设 $f \in \mathcal{L}^1_{\text{loc}}(\mathbb{R}^d)$, 我们称 $x \in \mathbb{R}^d$ 是 $f$ 的一个 **Lebesgue 点**, 如果

$$
\lim_{m(B)\to 0:\, x\in B} ⨍_B |f(y) - f(x)| \, dy = 0.
$$

我们称 $f$ 的 *Lebesgue* 点形成的集合为 $f$ 的 **Lebesgue 集**. (*对 $f$ 的一个 Lebesgue 点 $x$, 总有 $f(x) = \lim_{m(B)\to 0:\, x\in B} ⨍_B f(y) \, dy$*)

**n.b.** Lebesgue 点的定义中的 $f$ 指的是逐点定义的函数，不是等价类，因为这与 $f$ 在每点的具体取值有关，虽然右端的极限不依赖于代表元选取！也就是说，对于几乎处处相等的 $f,g \in \mathcal{L}^1$, 它们各自的 Lebesgue 集可以不同；当然，其对称差仍为零测集。

Lebesgue 微分定理告诉我们：对 $f \in \mathcal{L}^1(\mathbb{R}^d)$, 几乎所有的 $x \in \mathbb{R}^d$ 都是 $f$ 的 Lebesgue 点.

---

**定义 2.3.** 对 Lebesgue 可测集 $E \subset \mathbb{R}^d$, $\mathbf{1}_E$, 我们称 $x \in \mathbb{R}^d$ 是 $E$ 的一个 **Lebesgue 密度点** (*a point of Lebesgue density*), 如果

$$
\lim_{m(B)\to 0:\, x\in B} \frac{m(E \cap B)}{m(B)} = 1.
$$

注意，$E$ 的 Lebesgue 密度点未必在 $E$ 中 (例如，$\mathbb{Q}$ 中的点之于 $\mathbb{R} \setminus \mathbb{Q}$)；反过来，$E$ 中的点不一定都是密度点 (例如，闭球的边界). Lebesgue 微分定理告诉我们：

**命题 2.16 (Lebesgue 密度定理).** 对可测集 $E \subset \mathbb{R}^d$,

(i) 几乎所有的 $x \in E$ 都是 $E$ 的 Lebesgue 密度点;

(ii) 几乎所有的 $x \notin E$ 都不是 $E$ 的 Lebesgue 密度点.

---

证明是一句话：仅需对 $\mathbf{1}_E$ 这个 $\mathcal{L}^1_{\text{loc}}$ 函数应用微分定理. 事实上，(ii) 可以说得更强：对几乎所有的 $x \notin E$,

$$
\lim_{m(B)\to 0:\, x\in B} \frac{m(E \cap B)}{m(B)} = 0.
$$

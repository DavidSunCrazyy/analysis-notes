**定理 2.7（一维 Lebesgue 微分定理）.** 对区间 $I = (a,b)$, 如果 $f \in \mathcal{L}^1([a,b])$, 不定积分定义的函数

$$
F(x) = \int_a^x f(t)\,dm, \quad x \in [a,b]
$$

是连续函数，几乎处处可微，并且对几乎处处的 $x \in [a,b]$, $F'(x) = f(x)$.

**n.b.** 由于在零测集上改变 $f$ 不会改变 $F$, 因此对 $f \in \mathcal{L}^1$, 我们只能期待如上的几乎处处的正面的回答. 另外，考虑具体的例子，$f = \mathbf{1}_{[0,1]\setminus\mathbb{Q}}$, 则 $F(x) = x$, $F' = f$ 仅在零测集 $[0,1] \cap \mathbb{Q}$ 外成立.

**n.b.** 在高维空间 $\mathbb{R}^n$ 中，我们可以对问题一和如上的正面回答进行推广，一个思路是将 $F'(x)$ 的存在性和 $F'(x) = f(x)$ 这个问题视为，对 $x$, $f$ 在该点附近的一种积分平均

$$
\lim_{h \to 0} \int_{[x,x+h]} f(t)\,dt
$$

现在我们开始证明定理 2.7。将 $f \in \mathcal{L}^1([a, b])$ 写成 $f = f_+ - f_-$，则 $f_\pm$ 都属于 $\mathcal{L}_+ \cap \mathcal{L}^1([a, b])$，从而 $F = F_+ - F_-$，

$$
F_+(x) = \int_a^x f_+ \, dm, \quad F_-(x) = \int_a^x f_- \, dm.
$$

则 $F_\pm$ 都是单调递增的连续函数，故它们几乎处处可微，从而 $F$ 几乎处处可微。因此，我们只需证明

$$
F'(x) = \lim_{h \to 0} ⨍_{[x, x+h]} f(y) \, dm = f(x).
$$

几乎处处成立。这是说 $f$ 在几乎处处的 $x$ 的右端区间的积分平均值在区间长度趋于 0 时收敛到 $f(x)$。显然，对 $f \in C([a, b])$，这总是成立的。实际上，只要 $x$ 是 $f$ 的连续点，这个极限是成立的。

注意：这里只需考虑 $h \searrow 0$。

---

定理 2.7 的证明。根据前面的观察，我们先用连续函数逼近。任给 $\varepsilon > 0$，先取 $g \in C_c(\mathbb{R})$ 使得 $\|f - g\|_{L^1} < \varepsilon$。对所有的 $h > 0$ 和 $x \in \mathbb{R}$，

$$
⨍_{[x, x+h]} f(y) \, dy - f(x) = ⨍_{[x, x+h]} (f - g)(y) \, dy + ⨍_{[x, x+h]} [g(y) - g(x)] \, dy + (g(x) - f(x)).
$$

对右端第二项我们知 $h \to 0$ 时此积分平均收敛到 0。故

$$
e(x) := \limsup_{h \searrow 0} \left| ⨍_{[x, x+h]} f(y) \, dy - f(x) \right|
\leq \limsup_{h \searrow 0} ⨍_{[x, x+h]} |(f - g)(y)| \, dy + |g(x) - f(x)|
\leq (f - g)_+^*(x) + |g(x) - f(x)|.
$$

由此得到，对所有的 $\alpha > 0$，

$$
\{ e > \alpha \} \subset \left\{ (f - g)_+^* > \frac{\alpha}{2} \right\} + \left\{ |g - f| > \frac{\alpha}{2} \right\}.
$$

从而

$$
m(\{ e > \alpha \}) \leq m\left( \left\{ (f - g)_+^* > \frac{\alpha}{2} \right\} \right) + m\left( \left\{ |g - f| > \frac{\alpha}{2} \right\} \right)
\leq \frac{4}{\alpha} \|f - g\|_{L^1} \leq \frac{4\varepsilon}{\alpha}.
$$

由于 $\varepsilon > 0$ 任意，得到 $m(\{ e > \alpha \}) = 0$，这说明 $e(x) = 0$，$m$-a.e.，也就是 $F' = f$ 几乎处处成立。
$\square$
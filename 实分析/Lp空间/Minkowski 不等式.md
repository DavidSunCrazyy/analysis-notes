利用 Hölder 不等式可以得到 Minkowski 不等式。

**命题 3.2 (Minkowski 不等式).** 设 $p \in [1, \infty]$, $f, g \in L^p(\mu; \mathbb{C})$, 则 $f + g \in L^p$ 并且

$$
\|f + g\|_{L^p} \le \|f\|_{L^p} + \|g\|_{L^p}. \tag{1.3}
$$

**证明:** 可取代表元，从而不妨认为 $f, g \in \mathcal{L}^p$. 注意，我们已经验证过 $f + g \in \mathcal{L}^p$, 命题的证明只剩下验证不等式本身。对 $p=1$ 或 $p=\infty$, 不等式显然。对 $p \in (1, \infty)$, $p' = \frac{p}{p-1}$. 注意到

$$
|f(x) + g(x)|^p \le (|f(x) + g(x)|)^{p-1}(|f(x)| + |g(x)|).
$$

右端拆成两项，分别计算积分。对第一项，我们注意到 $|f + g|^{p-1}$ 属于 $\mathcal{L}^{p'}$, 因为这个函数的 $p'$ 次方恰为 $|f(x) + g(x)|^p$ 而后者可积。对 $|f + g|^{p-1}$ 和 $f$ 利用 Hölder 不等式得到

$$
\int_X |f(x) + g(x)|^{p-1}|f(x)| \, d\mu \le \left( \int_X (|f(x) + g(x)|^{p-1})^{p'} \right)^{\frac{1}{p'}} \|f\|_p = \|f + g\|_p^{\frac{p}{p'}} \|f\|_p.
$$

对另一项同样处理，得到

$$
\|f + g\|_p^p \le \|f + g\|_p^{\frac{p}{p'}} (\|f\|_p + \|g\|_p).
$$

由于总可以假设 $\|f + g\|_p > 0$, 两端约去一项得到

$$
\|f + g\|_p^{p(1 - \frac{1}{p'})} = \|f + g\|_p \le \|f\|_p + \|g\|_p.
$$

命题得证。
$\square$

**阅读.** 当 $p \in (0, 1)$ 时，Minkowski 不等式一般不成立。确实，此时对 $a, b > 0$,

$$
(a + b)^p < a^p + b^p.
$$

确实，利用中值定理 $(a + b)^p - a^p = pc^{p-1}b \le b^p$（假设 $a \le b$, 而这里 $c \in (a, b)$, $p < 1$）。因此取测度为正数的不交的两个集合 $E, F$. 令 $f = \mathbf{1}_E$, $g = \mathbf{1}_F$, 则它们都在 $\mathcal{L}^p$ 中，$f + g = \mathbf{1}_{E \cup F}$ 也是，并且

$$
(\|f\|_p + \|g\|_p)^p = (\mu(E)^{\frac{1}{p}} + \mu(F)^{\frac{1}{p}})^p < \mu(E) + \mu(F) = \|f + g\|_p^p.
$$

这里最后一个不等号由前面关于正数的不等式给出。从而我们构造了 $f, g \in \mathcal{L}^p$, 但是与 Minkowski 不等式反向的严格不等式成立。

事实上，对于 $p \in (0, 1)$, 形式上 $q = p' = \frac{p}{p-1} < 0$. 此时，对于几乎处处不为 0 的可测函数 $g$, 仍然可以定义

$$
\|g\|_q = \left( \int_X |g(x)|^q \, d\mu \right)^{\frac{1}{q}} = \left( \int_X \frac{1}{|g(x)|^{|q|}} \right)^{-|q|}.
$$

我们有如下的反向 **Hölder 不等式**: 设 $p \in (0, 1)$, $f \in \mathcal{L}^p$, $g \in \mathcal{L}^q$, $q = p' = \frac{p}{p-1}$, （注意这要求 $g$ 几乎处处非零！并且 $\|g\|_q$ 有限），则

$$
\int_X |f(x)g(x)| \, d\mu \ge \|f\|_p \|g\|_q.
$$

注意我们并没有说 $fg \in \mathcal{L}^1$, 但验证不等式时只需对 $fg \in \mathcal{L}^1$ 时验证。

**证明:** $g \in \mathcal{L}^q$ 意味着 $|g| > 0$ 几乎处处成立，并且 $\frac{1}{g} \in L^{|q|}$. 我们有

$$
|f(x)|^p = |f(x)g(x)|^p \left| \frac{1}{g} \right|^p.
$$

根据 $fg \in \mathcal{L}^1$ 和 $1/g \in \mathcal{L}^{|q|}$ 的假设，我们有

$$
|fg|^p \in \mathcal{L}^{1/p}, \quad \frac{1}{|g|^p} \in \mathcal{L}^{\frac{1}{1-p}}.
$$

注意到 $1/p$ 和 $1/(1-p)$ 都是大于 1 的正数且互为 Hölder 共轭，从而利用 Hölder 不等式得到

$$
\int_X |f(x)|^p \, d\mu \le \| |fg|^p \|_{L^{1/p}} \| 1/|g|^p \|_{L^{1/(1-p)}}.
$$

注意到

$$
\| |fg|^p \|_{L^{1/p}} = \left( \int_X |f(x)g(x)| \, d\mu \right)^p = \|fg\|_1^p,
$$

$$
\| 1/|g|^p \|_{L^{1/(1-p)}} = \left( \int_X \frac{1}{|g|^{|q|}} \right)^{1-p} = \|g\|_q^{-p}.
$$

前面的不等式整理为 $\|f\|_p^p \|g\|_q^p \le \|fg\|_1^p$, 给出欲证不等式。
$\square$

另外，利用上述反向 Hölder 不等式可以证明：对 $p \in (0, 1)$, 如果 $f, g \in \mathcal{L}^p$, 则有

$$
\||f| + |g|\|_{L^p} \ge \|f\|_{L^p} + \|g\|_{L^p}.
$$
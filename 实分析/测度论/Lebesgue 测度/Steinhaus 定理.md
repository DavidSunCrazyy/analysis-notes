
**引理 1.24.** 假设 $E \subset \mathcal{M}(\mathbb{R}^n)$ 是一个正测度集。对任意的 $\lambda \in (0,1)$，存在 $\mathbb{R}^n$ 中的长方体 $I$ 使得

$$
\lambda |I| < m(I \cap E).
$$

引理中 $\lambda$ 事先给定但可以很接近 1，其结论也就是说，正测度集的一部分从测度上看一定可以占据某个长方体的绝大部分。结论中将长方体换成方体、球等也成立。但是注意，不一定存在 $I$ 使得 $m(I \cap E) = m(I)$（见下面一个练习）。

**证明：** 不妨假设 $m(E) < \infty$。则知对待定的 $\varepsilon > 0$，根据定义，存在 $E$ 的可数长方体覆盖 $\{I_j\}_{j=1}^\infty$，$m(E) \le \sum_{j=1}^\infty |I_j| < (1+\varepsilon)m(E)$。我们断言可以适当地取 $\varepsilon$，使得该 $\{I_j\}$ 中必有满足引理要求的长方体。否则，如果对所有的 $j$，都有

$$
m(I_j \cap E) \le \lambda |I_j|,
$$

进而

$$
m(E) \le \sum_{j=1}^\infty m(E \cap I_j) \le \lambda \sum_{j=1}^\infty |I_j| \le \lambda(1 + \varepsilon)m(E).
$$

只要取 $\varepsilon < \lambda^{-1} - 1$ 即可得到矛盾！命题得证。$\square$



在 $\mathbb{R}^n$ 上，对集合 $A, B$，我们定义集合的向量和以及数乘（对 $k \in \mathbb{R}$）：

$$
A + B = \{p + q : p \in A, q \in B\}, \quad kA = \{kp : p \in A\}.
$$

称 $A - B := A + (-B) = \{p - q : p \in A, q \in B\}$ 为 $A$ 与 $B$ 的向量差集。

---

**定理 (Steinhaus 定理).** 假设 $E \subset \mathcal{M}(\mathbb{R}^n)$ 是一个正测度集。则存在 $r > 0$ 使得 $B(0,r) \subset E - E$。

命题的结论是说，存在 $r > 0$，使得所有长度不超过它的向量都可以实现为 $E$ 中两点的差向量。

**n.b.** $E - E$ 是否可测？

---

**证明：** 令 $\lambda = 1 - 2^{-n}/2 \in (0,1)$，并利用引理取开长方体 $I$ 使得 $m(E \cap I) > \lambda |I|$。令 $\delta > 0$ 为 $I$ 的最小边长。考虑以原点为中心、以 $\delta$ 为边长的开方体 $Q = (-\delta/2, \delta/2)^n$。我们只需证明 $Q \subset E - E$。

为此，任取 $x_0 \in Q$，我们只需证明 $E \cap I$ 与 $E \cap I + \{x_0\}$ 的交集非空。确实，假设 $y \in E \cap I$ 并且 $y \in E \cap I + \{x_0\}$。令 $z = y - x_0$，则 $y, z \in E \cap I$ 并且 $y - z = x_0$。

注意到 $I + x_0$ 是长方体 $I$ 的平移，而 $|x_0| < \delta/2$ 小于 $I$ 的最小边长的一半，由此可知

$$
m(I \cap (I + x_0)) \geq \frac{1}{2^n}|I|.
$$

从而得到

$$
m(I \cup (I + x_0)) = 2m(I) - m(I \cap (I + x_0)) \leq (2 - 2^{-n})|I| = 2\lambda |I|.
$$

假设 $E \cap I$ 和 $E \cap I + x_0$ 不交，注意到它们都属于 $I \cap (I + x_0)$，可得

$$
m(I \cup (I + x_0)) \geq m((E \cap I) \cup (x_0 + E \cap I)) = 2m(E \cap I) > 2\lambda |I|.
$$

上面两式矛盾！因此 $E \cap I$ 与 $(E \cap I) + x_0$ 必然相交，从而命题得证。$\square$

---

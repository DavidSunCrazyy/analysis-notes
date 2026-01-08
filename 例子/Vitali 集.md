虽然外测度 $m^*$ 对所有 $\mathbb{R}$ 的子集都有定义，但我们将看到 $(\mathbb{R}, \mathcal{P}(\mathbb{R}), m^*)$ 不可能是一个测度空间。事实上，在承认 ZFC 公理体系的情况下，在 $\mathcal{P}(\mathbb{R})$ 上不可能存在满足与区间长度相容且平移不变的测度 $m$。

假设有这样的 $m$，Vitali 按如下方法构造了一个集合来得到矛盾（注意，这个构造需要选择公理）！特别的，外测度 $m^*$ 一定不满足可数可加性。

- 在 $[0,1]$ 上定义等价关系 $\sim := \{(x,y) \in [0,1]^2 : x - y \in \mathbb{Q}\}$，换句话说 $x \sim y$，如果它们差一个有理数。不难验证，这确实是 $[0,1]$ 上的一个等价关系。

- 这个等价关系给出了 $[0,1]$ 的等价类分解，

$$
[0,1] = \coprod_{\alpha} E_{\alpha},
$$

这里 $\alpha$ 取遍 $\mathfrak{C} = [0,1]/\sim$ 中的等价类，而 $E_{\alpha}$ 是对应于 $\alpha$ 的等价类中的点的集合。根据选择公理，我们可以从每个 $E_{\alpha}$ 中取一个代表元 $x_{\alpha}$，而 $\{x_{\alpha}\}_{\alpha \in \mathfrak{C}}$ 是一个集合，我们记其为 $N$，有 $N \subset [0,1]$.

- 集合 $\mathbb{Q} \cap [-1,1]$ 是一个可数集，记为 $\{r_k\}_{k=1}^{\infty}$。我们注意到 $\{r_k + N\}_{k=1}^{\infty}$ 是一组两两不交的集合。确实如果 $k \neq \ell$，而 $x \in (r_k + N) \cap (r_\ell + N)$，则存在 $\alpha_1, \alpha_2 \in \mathfrak{C}$ 使得

$$
x_{\alpha_1} + r_k = x_{\alpha_2} + r_\ell.
$$

由于 $r_k \neq r_\ell$，故 $\alpha_1 \neq \alpha_2$，从而 $x_{\alpha_1}$ 和 $x_{\alpha_2}$ 属于不同的等价类，但上式告诉我们它们等价，这是个矛盾！注意到

$$
[0,1] \subset \coprod_{k=1}^{\infty} (r_k + N) \subset [-1,2].
$$

第一个包含关系是由于对任意的 $x \in [0,1]$，它都等价于某个 $x_{\alpha}$，从而形如 $x_{\alpha} + q$，其中 $q$ 是一个属于 $[-1,1]$ 的有理数。

- 考察集合 $E = \cup_{k=1}^{\infty} (r_k + N)$，这是一个不交并。如果 $(\mathbb{R}, \mathcal{P}(\mathbb{R}), m)$ 是一个测度空间，则上面的集合之间的包含关系，结合测度的单调性和可数可加性，给出：

$$
1 = m([0,1]) \le \sum_{k=1}^{\infty} m(r_k + N) \le m([-1,2]) = 3.
$$

另一方面，假设 $m$ 有平移不变性，则 $m(r_k + N) = m(N), \, \forall k$. 从而无论 $m(N) = 0$ 或 $> 0$，上式都不可能成立。因此，$(\mathbb{R}, \mathcal{P}(\mathbb{R}), m)$ 不可能是一个测度空间！

我们称上面构造的集合 $N$ 为 **Vitali 集**；显然在高维空间也有类似的构造。
接下来, 我们主要考虑 LCH 空间 (局部紧 Hausdorff 空间)。一个典型的例子就是 $\mathbb{R}^d$ 配上标准度量。我们需要如下在 LCH 空间中成立的一些重要结论, 它们的证明对 $\mathbb{R}^d$ 来说是容易的, 对一般的 LCH 空间, 留作自行复习, 可参考 Folland 的第 4 章。

**引理 3.25 (Urysohn 引理).** 在 LCH 空间 $X$ 中, 如果 $K$ 为紧集, $U$ 为开集, 且 $K \subset U \subset X$, 则存在 $f \in C(X; [0,1])$ 使得 $f = 1$ 在 $K$ 上成立, 并且 $\text{supp } f$ 是包含在 $U$ 中的紧集.

一个推论是: LCH 空间总是 *completely regular* 的, 意思是如果 $A$ 为闭集, $x \in X$ 且 $x \notin A$, 则存在函数 $f \in C(X; [0,1])$ 使得 $f(x) = 1$ 并且 $f|_A \equiv 0$. 确实, 考虑紧集 $\{x\}$ 和开集 $A^c$ 即可.

---

**定理 3.26 (Tietze 延拓定理).** 在 LCH 空间 $X$ 中, 假设 $K \subset X$ 为紧集, $f \in C(K)$, 则存在 $F \in C_c(X)$ 使得 $F|_K = f$.

以上性质说明, 在 LCH 上, $C_c(X)$ 比较丰富包含了很多可以规定性质的函数. 前面说到, 在一般拓扑空间中, $(C_b, \|\cdot\|_u)$ 是 Banach 空间. 显然, $C_c(X)$ 是 $C_b(X)$ 中的子空间, 但一般不是完备的. 我们定义 $C_0(X)$ 为

$$
C_0(X) = \{f \in C(X) : \forall \varepsilon > 0, \exists K \text{ 紧}, \text{ 使得}, \sup_{x \in K^c} |f(x)| < \varepsilon\}.
$$

形象的, 我们可以将 $C_0(X)$ 中对函数的限制条件理解为: $f$ 在“无穷远衰减到 0”. 最后这句话在 $\mathbb{R}^d$ 和在 LC 度量空间中都意义明确. 对 LCH 空间, 可以验证 $C_c(X)$ 在 $C_b$ 中的闭包恰为 $C_0(X)$.

**定理 3.27 (单位分解定理 (partition of unity)).** 在 LCH 空间 $X$ 中, 假设 $K \subset X$ 为紧集, $\{U_j\}_{j=1}^N$ 是 $K$ 的一个开覆盖, 则存在函数 $\{\varphi_j\}_{j=1}^N \subset C_c(X)$ 满足:

(i) 对每个 $j$, $\varphi_j$ 紧支在 $U_j$ 上;

(ii) $\sum_{j=1}^N \varphi_j(x) = 1$ 对所有的 $x \in K$ 成立.

我们称 $\{\varphi_j\}$ 为从属于 (subordinate to) 开覆盖 $\{U_j\}$ 的一组 $K$ 的单位分解.
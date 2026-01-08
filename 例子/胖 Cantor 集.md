(B5) 胖 Cantor 集的性质证明 (基于 Stein 习题 1.6.4)

定义：设 $\widetilde{\mathcal{C}} = \bigcap_{n=1}^{\infty} F_n$，其中 $F_n$ 是通过以下迭代过程构造的闭集：
- **第 1 步**：从 $[0,1]$ 中挖去以中点为中心、长度为 $\frac{1}{4}$ 的开区间，得到 $F_1$，它由 $2^1$ 个长度为 $\frac{3}{8}$ 的闭区间组成。
- **第 k 步**：对 $F_{k-1}$ 的每个构成区间，挖去其中点为中心、长度为 $4^{-k}$ 的开区间，得到 $F_k$，它由 $2^k$ 个长度为 $\frac{3^k}{4^k}$ 的闭区间组成。

下面证明 $\widetilde{\mathcal{C}}$ 的五个性质：

---

**(1) 可测性与正测度**

*   **可测性**：由于每个 $F_n$ 都是有限个闭区间的并（故为闭集），而闭集在 $\mathbb{R}$ 上是勒贝格可测的。$\widetilde{\mathcal{C}}$ 是可测集的可数交，因此 $\widetilde{\mathcal{C}}$ 可测。
*   **测度计算**：第 $k$ 步移除的总长度为 $2^{k-1} \cdot 4^{-k} = \frac{1}{2} \cdot \left(\frac{1}{2}\right)^{k-1}$。因此，被移除的总长度为：
    $$
    \sum_{k=1}^{\infty} \frac{1}{2} \cdot \left(\frac{1}{2}\right)^{k-1} = \frac{1}{2} \cdot \sum_{j=0}^{\infty} \left(\frac{1}{2}\right)^j = \frac{1}{2} \cdot 2 = 1.
    $$
    *修正*：此计算有误。正确计算应为：
    第 $k$ 步移除的总长度为 $2^{k-1} \cdot 4^{-k} = \frac{1}{2} \cdot \left(\frac{1}{4}\right)^{k-1}$。因此，被移除的总长度为：
    $$
    \sum_{k=1}^{\infty} 2^{k-1} \cdot 4^{-k} = \sum_{k=1}^{\infty} \frac{1}{2} \cdot \left(\frac{1}{2}\right)^{2(k-1)} = \frac{1}{2} \sum_{m=0}^{\infty} \left(\frac{1}{4}\right)^m = \frac{1}{2} \cdot \frac{1}{1 - \frac{1}{4}} = \frac{1}{2} \cdot \frac{4}{3} = \frac{2}{3}.
    $$
    故 $\widetilde{\mathcal{C}}$ 的测度为：
    $$
    m(\widetilde{\mathcal{C}}) = m([0,1]) - \text{移除总长度} = 1 - \frac{2}{3} = \frac{1}{3} > 0.
    $$

---

**(2) 极限点性质**

对任意 $x \in \widetilde{\mathcal{C}}$，由于 $x \in F_n$ 对所有 $n$ 成立，且 $F_n$ 由 $2^n$ 个闭区间构成，记包含 $x$ 的第 $n$ 步区间为 $J_n$。则 $J_n$ 的端点属于 $F_n$，但可能不属于 $\widetilde{\mathcal{C}}$。实际上，$x$ 必定是某个被挖去的开区间 $I_n$ 的端点（或极限点）。更严谨地，考虑 $[0,1] \setminus \widetilde{\mathcal{C}}$ 中的所有开区间 $I_n$。由于 $\widetilde{\mathcal{C}}$ 无内点（见性质4），$x$ 是这些开区间的边界点。因此，存在序列 $\{x_n\} \subset [0,1] \setminus \widetilde{\mathcal{C}}$，其中每个 $x_n$ 属于某个 $I_n$，且 $x_n \to x$。同时，因为第 $n$ 步挖去的区间长度为 $4^{-n} \to 0$，所以可以选取 $I_n$ 使得 $m(I_n) \to 0$。

---

**(3) 完全集 (Perfect Set)**

*   **闭集**：$\widetilde{\mathcal{C}} = \bigcap_{n=1}^{\infty} F_n$，每个 $F_n$ 是闭集，闭集的任意交仍是闭集。
*   **无孤立点**：对任意 $x \in \widetilde{\mathcal{C}}$ 和任意 $\epsilon > 0$，存在足够大的 $n$ 使得第 $n$ 步区间 $J_n$ 包含 $x$ 且长度小于 $\epsilon$。由于 $J_n$ 是闭区间且其内部不完全属于 $\widetilde{\mathcal{C}}$（因后续步骤会继续挖去），故 $J_n$ 内必存在其他点 $y \neq x$ 也属于 $\widetilde{\mathcal{C}}$（例如，$J_n$ 的端点或后续构造中的点）。因此，$x$ 是 $\widetilde{\mathcal{C}}$ 的极限点。

综上，$\widetilde{\mathcal{C}}$ 是完全集。

---

**(4) 无处稠密**

假设存在一个开区间 $(a,b) \subset \widetilde{\mathcal{C}}$。由于 $(a,b)$ 有正长度，存在足够大的 $n$ 使得 $4^{-n} < b-a$。但在第 $n$ 步，我们挖去了长度为 $4^{-n}$ 的开区间，这些开区间稠密分布于 $[0,1]$ 中。因此，任何长度大于 $4^{-n}$ 的开区间必然包含某个被挖去的开区间的一部分，从而不可能完全包含于 $\widetilde{\mathcal{C}}$ 中。矛盾。故 $\widetilde{\mathcal{C}}$ 无处稠密。

---

**(5) 不可数性**

由于 $\widetilde{\mathcal{C}}$ 是非空的完全集（性质3），根据实分析中的标准定理（如Cantor-Bendixson定理或直接构造），任何非空的完全集都是不可数的。或者，可通过构造与二进制展开的双射来证明：每个点 $x \in \widetilde{\mathcal{C}}$ 对应一个无限序列 $(s_1, s_2, \dots)$，其中 $s_k \in \{0,1\}$ 表示在第 $k$ 步选择左或右子区间。这给出了从 $\{0,1\}^{\mathbb{N}}$ 到 $\widetilde{\mathcal{C}}$ 的单射，而 $\{0,1\}^{\mathbb{N}}$ 不可数，故 $\widetilde{\mathcal{C}}$ 不可数。
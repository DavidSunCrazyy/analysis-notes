### 1.2.4 Lebesgue 测度的不变性

我们构造的 $\mathbb{R}^n$ 上的 Lebesgue 测度满足了我们的大部分预期，我们再来说明它还满足在刚体运动和反射下的不变性。注意，我们目前所用到的长方体都是平行于 Descartes 坐标系的坐标轴的长方体。

- 由于长方体 $R$ 的平移 $R + x, x \in \mathbb{R}^n$, 保持体积；从外测度的定义看外测度具有平移不变性，$m^*(E + x) = m^*(E), \forall E \in \mathcal{P}(\mathbb{R}^n)$. 注意到

$$
G \cap (E + x) = ((G - x) \cap E) + x, \quad G \cap (E + x)^\complement = ((G - x) \cap E^\complement) + x,
$$

结合 $m^*$ 的平移不变性，得到 $E + x \in \mathcal{M}$（满足 Carathéodory 条件），从而 $m$ 有**平移不变性**。当然，这从 Lebesgue 可测的另外一个定义看更直接。

- 类似的，$m$ 有关于坐标轴的反射不变性。

- 刚体运动还包括 $x \mapsto Ax$, 其中 $A \in O(n)$ 是一个正交矩阵。但是由于一般的旋转虽然直观上保持长方体的形状，但是一般不再平行于坐标轴，我们不能容易的说明在这样的变换下 $m$ 的不变性。

- 我们将在后面证明更一般的结论：若 $E \in \mathcal{M}, T \in \text{Hom}(\mathbb{R}^n, \mathbb{R}^n)$, 则 $T(E) \in \mathcal{M}$, 并且

$$
m(T(E)) = |\det T| m(E).
$$

- 几个特殊的情形现在可以直接验证。

    *   如果 $L$（在标准基下的表示矩阵）是对角矩阵 $\text{diag}(a_1, a_2, \dots, a_n)$, $a_1 \dots a_n \neq 0$, 是沿坐标轴拉伸，可以类似于平移不变性的证明验证上述结论。
    *   如果 $\det L = 0$, 此时 $L(\mathbb{R}^n)$ 是 $\mathbb{R}^n$ 的余维数大于等于 1 的线性子空间，可以设法验证 $L(\mathbb{R}^n)$（及其子集）是零测集，特别的上面的结论成立。事实上，任何余维数大于等于 1 的微分子流形都是 $\mathbb{R}^n$ 中的零测集。

---

**注记.** 如果 $X \subset \mathbb{R}^n$ 是一个 Lebesgue 可测集，我们已经知道 $(X, \mathcal{M}(\mathbb{R}^n)|_X, m|_X)$ 也是一个测度空间，我们称之为 $X$ 上的 Lebesgue 测度空间，也常仍记 $m|_X$ 为 $m$. 类似的，$(X, \mathcal{B}(\mathbb{R}^n)|_X, m)$ 也是测度空间，实际上 $\mathcal{B}(\mathbb{R}^n)|_X$ 就是 $X$（配上子空间拓扑）上的 Borel 可测空间；另外，$(X, \mathcal{M}|_X, m)$ 是 $(X, \mathcal{B}|_X, m)$ 的完备化。这些的验证都不难，留作练习。
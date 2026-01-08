
### 空间关于符号测度的 Hahn 分解

**定理 2.34 (Hahn 分解定理).** 给定 $(X, \mathscr{F})$ 上的一个符号测度 $\nu$，存在不交的集合 $X^+, X^- \in \mathscr{F}$ 使得 $X = X^+ \sqcup X^-$，并且对所有的 $E \in \mathscr{F}$

$$
\nu(X^+ \cap E) \geq 0 \geq \nu(X^- \cap E).
$$

并且这样的分解在如下意义下是唯一的：如果 $\tilde{X}^+$ 和 $\tilde{X}^-$ 也满足条件，则 $X^+ \triangle \tilde{X}^+$ 和 $X^- \triangle \tilde{X}^-$ 关于测度 $\|\nu\|$ 都是零测集。(*注意，由于 $\nu$ 不是测度，$\nu(E) = 0$ 不足够特殊.*)

Hahn 分解中的 $X^+$ 满足，对所有的 $E \subset X^+$，都有 $\nu(E) \geq 0$. 我们称这样的一个可测集为符号测度 $\nu$ 的**全非负集 (positive set)**；类似的，如果可测集 $A \in \mathscr{F}$ 满足对所有的 $\mathscr{F} \ni E \subset A$ 都有 $\nu(E) \leq 0$，就称 $A$ 为一个**全非正集 (negative set)**。注意：$A$ 是一个全非负集不是只要求满足 $\nu(A) \geq 0$！

不难验证：对符号测度 $(X, \mathscr{F}, \nu)$，

- 一个全非负（正）集的可测子集也是全非负（正）集；
- 一列全非负（正）集的并仍然是全非负（正）集。
- 如果 $A$ 既是全非负集，又是全非正集，则 $\|\nu\|(A) = 0$。我们称它是一个**全零集 (null set)** （等价的，$A$ 的所有可测子集的符号测度为 0！）

确实，如果 $A$ 为非负集，而 $E \in \mathscr{F}$ 且 $E \subset A$。则对所有的 $F \in \mathscr{F}, F \subset E$，总有 $F \subset A$，从而 $\nu(F) \geq 0$。这说明 $E$ 是非负集。

又假设 $\{A_n\}_{n=1}^{\infty}$ (由于 $\varnothing$ 是全非负集，因此结论对有限并也成立) 是一列全非负集。首先令 $B_1 = A_1$, $B_n = A_n \setminus (B_1 \cup \cdots \cup B_n)$，则 $\{B_n\}$ 两两不交，并且 $\cup_{n=1}^{\infty} A_n = \sqcup_{n=1}^{\infty} B_n$. 根据前一条 $B_n$ 都是全非负集. 现在假设 $E \subset A$，其中 $A = \cup_n A_n = \sqcup_n B_n$，我们需要说明 $\nu(E) \geq 0$. 注意到 $E = \sqcup_{n=1}^{\infty} (E \cap B_n)$ 是 $E$ 的一个不交分解，根据可数可加性

$$
\nu(E) = \sum_{n=1}^{\infty} \nu(E \cap B_n).
$$
由于 $B_n$ 全非负，$\nu(E \cap B_n) \geq 0$，从而 $\nu(E) \geq 0$。这就说明了 $\cup_n A_n$ 仍然全非负。

最后，如果 $A$ 既是全非负集，又是全非正集，则对所有的 $E \in \mathscr{F}$ 且 $E \subset A$，必有 $\nu(E) = 0$，从而根据全变差的定义 $\|\nu\|(A) = 0$。注意，这比 $\nu(A) = 0$ 强多了。

我们注意到符号测度的“下连续性”：

> 如果 $\{E_n\}_{n=1}^{\infty} \subset \mathscr{F}$ 且单调递增，则 $\nu(\cup_{n=1}^{\infty} E_n) = \lim_{n \to \infty} \nu(E_n)$.

证明与测度的情形一模一样，只用到可数可加性！类似的，符号测度也有‘上连续性’（单调递减序列的符号测度有极限关系，当然是在 $\nu(E_1)$ 有限的情况下）。证明留作练习。

直观上，在 Hahn 分解中我们期待找到‘最大’的全非负集作为 $X^+$，而 $X^-$ 是‘最大’的全非正集。以下用 $\mathscr{F}_+$ 表示 $\nu$ 的全非负集的全体，用 $\mathscr{F}_-$ 表示 $\nu$ 的全非正集的全体。注意到 $\varnothing \in \mathscr{F}_- \cap \mathscr{F}_+$ 是一个全零集。

---

### Hahn 分解定理的证明

我们先说明唯一性。假设 $(X^+, X^-)$ 和 $(\tilde{X}^+, \tilde{X}^-)$ 都满足要求。记 $A = X^+ \setminus \tilde{X}^+$，则 $A = X^+ \cap \tilde{X}^-$. 一方面 $A \subset X^+$ 从而 $A$ 是全非负集；另一方面 $A \subset \tilde{X}^-$ 从而是全非正集。因此必有 $\|\nu\|(A) = 0$. 类似的，$X^+ \triangle \tilde{X}^+$ 和 $X^- \triangle \tilde{X}^-$ 都是全零集。

接下来构造一对 $(X^+, X^-)$. 不妨设 $\nu$ 的值域不包含 $-\infty$. 令 $\beta = \inf\{\nu(E) : E \in \mathscr{F}_-\}$. 由于 $\varnothing \in \mathscr{F}_-$，故 $\beta \leq 0$. 我们可以取一列 $A_n \in \mathscr{F}_-$，使得 $\nu(A_n) \to m$. 令 $A = \cup_{n=1}^{\infty} A_n$，则根据前面的结论 $A \in \mathscr{F}_-$. 注意到 $A \setminus A_n$ 作为子集也全非正，从而利用可加性

$$
\nu(A) = \nu(A_n) + \nu(A \setminus A_n) \leq \nu(A_n).
$$

从而 $\nu(A) \leq \lim_{n \to \infty} \nu(A_n) = m$. 又由于 $A \in \mathscr{F}_-$, $m(A) = m$. 由于 $\nu$ 不取到 $-\infty$，我们还证明了 $\beta > -\infty$，即，$\beta \in (-\infty, 0]$.

我们令 $X^- = A$，令 $X^+ = X \setminus X^-$，来证明 $X^+$ 是一个全非负集，从而完成证明。

**观察一：** 首先注意到如果 $X^+$ 有一个全非正的子集 $N$，则 $N$ 必是全零的。确实任取 $N$ 的可测子集 $E$，则 $E$ 全非正，从而 $E \cup X^-$ 全非正，$E \cap X^- = \varnothing$，从而

$$
\nu(E \sqcup X^-) = \nu(E) + \nu(X^-) = \nu(E) + m
$$

而此值不能小于 $m$，故 $\nu(E) \geq 0$ 从而 $\nu(E) = 0$. (*这里需要 $\beta > -\infty$!*)

**观察二：** 我们还注意到，如果 $X^+$ 有子集 $B$ (以下所有子集都指可测子集) 使得 $\nu(B) < 0$，则 $B$ 一定又有子集 $C$ 使得 $\nu(C) < \nu(B)$. 确实 $B$ 不能是全非正的，从而存在 $D \subset B$ 使得 $\nu(D) > 0$，令 $C = B \setminus D$，则

$$
\nu(C) = \nu(B) - \nu(D) < \nu(B).
$$

(*注意，观察二需要观察一！*)

接下来用**反证法**证明 $X^+$ 全非负：若不然，则 $X^+$ 有符号测度为负的子集，从而可以取

$$
n_1 = \min\{n \in \mathbb{N}^* : \text{存在子集 } E \subset X^+, \nu(E) < -\frac{1}{n}\},
$$

并取 $B_1$ 是满足 $B_1 \subset X^+$ 且 $\nu(B_1) < -\frac{1}{n_1}$ 的集合。根据观察二，$B_1$ 又有子集的符号测度更小，我们取

$$
n_2 = \min\{n \in \mathbb{N}^* : \text{存在子集 } E \subset B_1, \nu(E) < \nu(B_1) - \frac{1}{n}\}.
$$

($1/n_2$ 是 $B_1$ 的子集中符号测度能比 $B_1$ 的符号测度小的幅度的最大值 (只在 $\{1/k\}_{k \in \mathbb{N}^*}$ 中考虑)) 递归则我们可以得到一列单调递减的序列 $\{B_k\} \subset X^+$ 和数列 $\{n_k\}$，满足

$$
\nu(B_1) < -\frac{1}{n_1}, \quad \nu(B_k) < \nu(B_{k-1}) - \frac{1}{n_k}, \quad k \geq 2.
$$

令 $B = \cap_{k=1}^{\infty} B_k$. 则由于 $\nu(B_1)$ 有界 (是负数且不是 $-\infty$)，$\nu(B) = \lim_{k \to \infty} \nu(B_k)$. 注意到

$$
\nu(B_k) < \nu(B_{k-1}) - \frac{1}{n_k} < \cdots < \nu(B_1) - \sum_{j=1}^{k} \frac{1}{n_j},
$$

从而

$$
-\infty < \nu(B) \leq \nu(B_1) - \sum_{j=1}^{\infty} \frac{1}{n_j}.
$$

因此 $\sum_j \frac{1}{n_j}$ 收敛，特别的，当 $j \to \infty$ 时 $n_j \to \infty$. 注意到 $B \subset X^+$, $\nu(B) < 0$，从而根据观察二又有 $C \subset B$，使得 $\nu(C) < \nu(B)$，从而 $\nu(C) < \nu(B) - \frac{1}{K}$ 对某个 $K \in \mathbb{N}^*$ 成立. 但是对 $j$ 充分大，$K < n_j$，从而对充分大的 $j$，我们找到了 $B_j$ 的子集 $C$，其符号测度小于 $\nu(B_j)$ 的幅度超过了 $1/n_j$，这与 $n_j$ 的选取矛盾！

因此 $X^+$ 是全非负集，从而 $X = X^- \sqcup X^+$ 是一个满足条件的 Hahn 分解。定理证明完毕。 $\square$
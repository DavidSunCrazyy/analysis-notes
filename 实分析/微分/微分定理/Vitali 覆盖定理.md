对 $E \subset \mathbb{R}^d$，我们称一族球 $\mathcal{B}$ 是 $E$ 的一个 **Vitali 覆盖**，如果对所有的 $x \in E$ 和所有的 $\eta > 0$，都存在 $B \in \mathcal{B}$ 使得 $x \in B$ 并且 $r(B) < \eta$。注意，一个 Vitali 覆盖相当精细，因为对 $x \in E$，无论在多小的尺度上，都有该尺度的盖住 $x$ 的球。

---

**定理 2.25 (Vitali 覆盖定理).** 假设 $E \subset \mathbb{R}^d$ 满足 $m^*(E) < \infty$，$\mathcal{B}$ 是 $E$ 的一个 Vitali 覆盖。则对任意的 $\delta > 0$，存在**有限个两两不交**的 $B_1, B_2, \dots, B_M \in \mathcal{B}$, $M \in \mathbb{N}^*$，使得
$$
m^* \left( E \setminus \sqcup_{i=1}^M B_i \right) < \delta.
$$

直观上，给一个 $E$ 的 Vitali 覆盖，我们可以用有限多两两不交的球盖住 $E$ 的绝大部分。

**证明:** 首先取开集 $G$ 使得 $E \subset G$ 并且 $m(G) < m^*(E) + \frac{\delta}{2}$。不妨假设 $\mathcal{B}$ 中的球都包在 $G$ 中，且半径都不超过 $1$。否则可将不符合条件的球先去除（并验证剩下的球族仍然构成一个 Vitali 覆盖）。对 $\mathcal{B}$（或去除后余下的子族），按照无限 Vitali 覆盖引理，即引理 2.20，中的方法（即先取 $B_1$ 是一个半径大于 $\mathcal{B}$ 中球半径上确界的一半的球，然后在取好 $B_1, \dots, B_{k-1}$ 后，去除所有与 $B_{k-1}$ 相交的球，再取半径大于剩下的球的半径上确界的一半的球为 $B_k$），取得 $\mathcal{B}$ 中的一列两两不交的 $\{B_j\}_{j=1}^N$, $N \in \mathbb{N}^* \cup \{\infty\}$，满足
$$
m^*(E) \leq 5^d \sum_{j=1}^N m(B_j).
$$

如果 $N$ 有限，我们验证 $E \subset \cup_{j=1}^N \overline{B}_j$。若不然，存在 $x \in E \setminus \cup_{j=1}^N \overline{B}_j$。则存在 $r > 0$，使得 $B(x,r) \subset G$，但是 $B(x,r)$ 与闭集 $\cup_{j=1}^N \overline{B}_j$ 的距离大于零。进而可以找到 $B \in \mathcal{B}$ 使得 $x \in B$ 且 $B \subset B(x,r)$ 从而也与 $\cup_{j=1}^N \overline{B}_j$ 分离。这与 $\{B_j\}_{j=1}^N$ 的选取矛盾（因为这个球 $B$ 在这 $N$ 步中不可能被去除，过程不应当停止）。取 $M = N$ 即完成定理的要求。

如果 $N$ 无穷，此时必有 $\sum_{j=1}^\infty m(B_j) < \infty$ 因为 $m(G) < \infty$。从而根据无限 Vitali 覆盖引理中的证明，所有 $\mathcal{B} \setminus \{B_j\}_{j=1}^\infty$ 中的球都在构造过程中的某一步被舍去。我们先取 $N_1 \in \mathbb{N}^*$ 使得
$$
\sum_{j=N_1+1}^\infty m(B_j) < 5^{-d} \delta.
$$

如果 $x \in E \setminus \cup_{j=1}^{N_1} B_j$，则首先有球 $B \in \mathcal{B}$ 与 $\{B_j\}_{j=1}^{N_1}$ 不交，且 $x \in B$。一定有 $k > N_1$ 使得 $B$ 在该步被选出或者被舍弃，无论如何，它将被该步所选的 $B_k$ 的同心 $5$ 倍增大，即 $B_k^*$，覆盖。因此，
$$
E \setminus \cup_{j=1}^{N_1} B_j \subset \cup_{j=N_1+1}^\infty B_j^*.
$$

进而
$$
\begin{aligned}
m^* \left( E \setminus \cup_{j=1}^{N_1} B_j \right) &\leq m \left( \cup_{j=N_1+1}^\infty B_j^* \right) \\
&\leq \sum_{j=N_1+1}^\infty m(B_j^*) = 5^d \sum_{j=N_1+1}^\infty m(B_j) < \delta.
\end{aligned}
$$

这样就完成了证明。
$\square$

---

证明过程也给出如下结论：

**推论 2.26.** 假设 $E \subset \mathbb{R}^d$ 满足 $m^*(E) < \infty$，$\mathcal{B}$ 是 $E$ 的一个 Vitali 覆盖。则对任意的 $\delta > 0$，存在**有限个两两不交**的至多可数个 $\{B_j\}_{j=1}^N$ 使得
$$
m^* \left( E \setminus \sqcup_{i=1}^N B_i \right) = 0, \quad \sum_{i=1}^N m(B_i) < (1 + \delta) m^*(E).
$$

**证明:** 首先取开集 $G \subset \mathbb{R}^n$，使得 $E \subset G$，$m(G) < (1 + \delta) m^*(E)$。再按前面 Vitali 覆盖定理证明中的方法取包在 $G$ 中的子集 $\{B_j\}_{j=1}^N$，由无限 Vitali 覆盖引理中的方法给出。对 $N$ 有限的情形，我们已经证明 $E \subset \cup_{j=1}^N \overline{B}_j$，从而
$$
m^*(E \setminus \cup_{j=1}^N B_j) \leq m^*(\cup_{j=1}^N \partial B_j) = 0.
$$

对 $N = \infty$ 的情形，我们已经证明，对任意的 $\varepsilon > 0$，可取 $K \in \mathbb{N}^*$ 使得 $\sum_{k=K+1}^\infty m(B_k) \leq 5^{-d} \varepsilon$，进而
$$
m^*(E \setminus \cup_{j=1}^K B_j) \leq m \left( \cup_{k=K+1}^\infty B_k^* \right) < \varepsilon.
$$

由此知 $\{B_j\}_{j=1}^\infty$ 满足要求。
$\square$
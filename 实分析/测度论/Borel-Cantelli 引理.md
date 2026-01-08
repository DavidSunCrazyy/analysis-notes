**引理 1.36 (Borel-Cantelli 引理).** 设 $(X, \mathcal{F}, \mu)$ 是一个测度空间，$\{E_k\}_{k=1}^\infty$ 是其上一列可测集。记

$$
\limsup_{k \to \infty} E_k = \bigcap_{k=1}^\infty \bigcup_{n \ge k} E_n, \quad
\liminf_{k \to \infty} E_k = \bigcup_{k=1}^\infty \bigcap_{n \ge k} E_n.
$$

则 $\limsup_{k \to \infty} E_k$ 和 $\liminf_{k \to \infty} E_k$ 都是可测集。如果 $\sum_{k=1}^\infty \mu(E_k) < \infty$，则

$$
\mu\left( \liminf_{k \to \infty} E_k \right) = \mu\left( \limsup_{k \to \infty} E_k \right) = 0.
$$

**证明：** $\limsup_{k \to \infty} E_k$ 和 $\liminf_{k \to \infty} E_k$ 根据定义都是可测集的可数并和可数交运算，故可测。显然有

$$
\liminf_{k \to \infty} E_k \subset \limsup_{k \to \infty} E_k,
$$

因此在 $\sum_k \mu(E_k)$ 收敛的假设下证明 $\mu(\limsup_{k \to \infty} E_k) = 0$。这是显然的，令 $A_k = \cup_{n \ge k} E_n$，显然 $\{A_k\}$ 单调递减收敛到 $\limsup_{k \to \infty} E_k$。一方面，由测度的可数可加性

$$
\mu(A_1) \le \sum_{n=1}^\infty \mu(E_n) < \infty;
$$

另一方面上面级数的收敛又给出

$$
\mu(A_k) \le \sum_{n=k}^\infty \mu(E_n) \to 0, \quad k \to \infty.
$$

测度的上连续性给出 $\mu(\limsup_{k \to \infty} E_k) = \lim_{k \to \infty} \mu(A_k) = 0$。
$\square$
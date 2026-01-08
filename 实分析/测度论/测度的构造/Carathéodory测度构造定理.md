设$X$为非空集合，$\tau$是其上的一个外测度。定义
$$\mathscr{F}_\tau := \{A\subset X: \tau(D)= \tau(D\cap A)+\tau(D\cap A^c), \forall D\subset X \text{ and } \tau(D)<\infty\} $$
那么$\mathscr{F}_\tau$是[[σ-代数]]。并且$(X,\mathscr{F}_\tau,\tau)$是测度空间，并且这个空间是完备的。

证明：$\mathscr{F}_{\tau}$ 包含全集并且对集合的补封闭：观察条件(1.7)，这很显然。

$\mathscr{F}_{\tau}$ 对集合的并封闭（因此是一个代数）：设 $A, B \in \mathscr{F}_{\tau}$，我们证明 $A \cup B \in \mathscr{F}_{\tau}$。任取 $D \in \mathcal{P}(X)$，观察到

$$
D \cap (A \cup B) = (D \cap A \cap B) \cup (D \cap A \cap B^{\complement}) \cup (D \cap A^{\complement} \cap B).
$$

分别利用可数次可加性，以及 $A, B \in \mathscr{F}_{\tau}$，得到

$$
\begin{aligned}
\tau(D \cap (A \cup B)) + \tau(D \cap (A \cup B)^{\complement}) &\le \tau(D \cap A \cap B) + \tau(D \cap A \cap B^{\complement}) + \tau(D \cap A^{\complement} \cap B) \\
&\quad + \tau(D \cap A^{\complement} \cap B^{\complement}) \\
&= \tau(D \cap A) + \tau(D \cap A^{\complement}) = \tau(D).
\end{aligned}
$$

因此 $A \cup B \in \mathscr{F}_{\tau}$。根据数学归纳法，$\mathscr{F}_{\tau}$ 对有限并封闭。

**一个有用的等式**：假设 $\{E_i\}_{i=1}^{n} \subset \mathscr{F}_{\tau}, \, n \in \mathbb{N}$，是 $\mathscr{F}_{\tau}$ 中有限个两两不交的集合。对任意的 $D \in \mathcal{P}(X)$ 且 $\tau(D) < \infty$，有

$$
\begin{aligned}
\tau(D \cap (\cup_{i=1}^{n} E_i)) &= \tau(D \cap (\cup_{i=1}^{n} E_i) \cap E_n) + \tau(D \cap (\cup_{i=1}^{n} E_i) \cap E_n^{\complement}) \\
&= \tau(D \cap E_n) + \tau(D \cap (\cup_{i=1}^{n-1} E_i)) \\
&= \dots \text{反复利用上式} \\
&= \sum_{i=1}^{n} \tau(D \cap E_i).
\end{aligned}
$$

$\mathscr{F}_{\tau}$ 对可数并封闭：我们需要证明，如果 $\{A_n\}_{n \in \mathbb{N}} \subset \mathscr{F}_{\tau}$，则 $A := \cup_{n \in \mathbb{N}} A_n \in \mathscr{F}_{\tau}$。首先，利用练习1.2的方法，以及 $\mathscr{F}_{\tau}$ 对有限并以及对集合的补的封闭性，我们不妨假设 $\{A_n\}_{n \in \mathbb{N}}$ 还是一个两两不交的序列。

任取 $D \subset X$, $\tau(D) < \infty$，首先计算验证，对任意的 $n \in \mathbb{N}$，利用上一步的等式以及外测度的单调性，得到

$$
\tau(D) = \tau(D \cap (\cup_{i=1}^{n} A_i)) + \tau(D \cap (\cup_{i=1}^{n} A_i)^{\complement}) \ge \sum_{i=1}^{n} \tau(D \cap A_i) + \tau(D \cap A^{\complement}).
$$

令 $n \to \infty$，利用等式 $D \cap A = \cup_{i=1}^{\infty} (D \cap A_i)$ 以及外测度的可数次可加性，得到

$$
\tau(D) \ge \sum_{i=1}^{\infty} \tau(D \cap A_i) + \tau(D \cap A^{\complement}) \ge \tau(D \cap A) + \tau(D \cap A^{\complement}).
$$

从而我们证明了 $\mathscr{F}_{\tau}$ 是一个 $\sigma$-代数。

**$\tau$ 限制在 $\mathscr{F}_{\tau}$ 上是一个测度**：只需证明 $\tau$ 在 $\mathscr{F}_{\tau}$ 上满足可数可加性，也就是说，对任意的两两不交的序列 $\{E_n\}_{n \in \mathbb{N}} \subset \mathscr{F}_{\tau}$，令 $E = \cup_{i=1}^{\infty} E_i$，总有

$$
\tau(E) = \sum_{i=1}^{\infty} \tau(E_i).
\tag{1.8}
$$

由于 $\tau$ 满足可数次可加性，只需验证 $\ge$ 成立，并且不防假设 $\tau(E) < \infty$。利用单调性知，$\tau(\cup_{i=1}^{n} E_i) < \infty, \, \forall n \in \mathbb{N}$。利用第三步中的等式以及单调性，得到

$$
\tau(E) \ge \tau(\cup_{i=1}^{n} E_i) = \sum_{i=1}^{n} \tau(E_i).
$$

令 $n \to \infty$，得到

$$
\tau(E) \ge \sum_{i=1}^{\infty} \tau(E_i).
$$

因此，等式(1.8)成立，$(X, \mathscr{F}_{\tau}, \tau)$ 是一个测度空间。

**(X, $\mathscr{F}_{\tau}, \tau$) 的完备性**：设 $A \in \mathscr{F}_{\tau}$, $\tau(A) = 0$ 并且 $B \subset A$，则根据外测度的单调性知 $\tau(B) = 0$。我们需要证明 $B \in \mathscr{F}_{\tau}$。任取 $D \subset X$, $\tau(D) < \infty$，我们利用外测度的单调性验证

$$
\tau(D \cap B) + \tau(D \cap B^{\complement}) \le \tau(B) + \tau(D) = 0 + \tau(D).
$$

因此 $B$ 满足 Carathéodory 条件，故 $B \in \mathscr{F}_{\tau}$，故 $\tau$ 限制在 $\mathscr{F}_{\tau}$ 有完备性。
$\square$

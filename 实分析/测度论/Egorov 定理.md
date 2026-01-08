 如果 $E \in \mathcal{M}\left(\mathbb{R}^n\right), \mu(E)<\infty,\left\{f_n\right\} \subset \mathcal{L}^0(E)$ (这里的测度空间指 Lebesgue 测度空间在 $E$ 上的限制) 满足 $f_n \rightarrow f \in \mathcal{L}^0(E)$, m-a.e., 则：对任意的 $\varepsilon>0$, 存在闭集 $F_{\varepsilon} \subset E$, 使得 $m\left(E \backslash F_{\varepsilon}\right)<\varepsilon$, 并且 $f_n$ 在 $F_{\varepsilon}$ 上一致收敛到 $f$.
更一般的, 如果 $(X, \mathscr{F}, \mu)$ 是有限测度空间, $\left\{f_n\right\} \subset \mathcal{L}^0(X)$ 几乎处处收敛到 $f \in \mathcal{L}^0(X)$, 则 $f_n \xrightarrow{a . u .} f$.

证明：我们仅需证明一般的结论，因为对 $E$ 中的 Lebesgue 可测集 $A$，对任意的 $\varepsilon > 0$，总存在闭子集 $F$ 使得 $\mu(A \setminus F) < \varepsilon$。

对每个 $k \in \mathbb{N}^*$，考察集合

$$
A_n(k) = \bigcup_{m=n}^\infty \left\{ \omega \in X : |f_m(\omega) - f(\omega)| \ge \frac{1}{k} \right\}.
$$

我们注意到对固定的 $k$，$A_n(k)$ 随 $n$ 递减。我们注意到

$$
x \in \{f_n \not\to f\} \iff x \in \cup_{k=1}^\infty \cap_{n=1}^\infty \cup_{m \ge n} \left\{ |f_n - f| \ge \frac{1}{k} \right\}.
$$

也就是说 $\{f_n \not\to f\} = \cup_k \cap_n A_n(k)$。由于 $f_n \xrightarrow{\text{a.s.}} f$，因此对所有的 $k \in \mathbb{N}^*$，$\mu(\cap_{n=1}^\infty A_n(k)) = 0$。我们注意到对固定的 $k$，$A_n(k)$ 随 $n$ 递减。由于 $\mu(X) < \infty$，根据 $\mu$ 的上连续性，我们知 $\lim_{n\to\infty} \mu(A_n(k)) = 0$。从而对每个 $k \in \mathbb{N}^*$，存在 $n_k$ 使得 $\mu(A_{n_k}(k)) < 2^{-k}$。

任取 $\varepsilon > 0$，取 $K \in \mathbb{N}^*$ 使得 $\sum_{k \ge K} 2^{-k} < \varepsilon$。令 $A_\varepsilon = \cup_{k \ge K} A_{n_k}(k)$，令 $F_\varepsilon = X \setminus A_\varepsilon$。则 $\mu(A_\varepsilon) < \varepsilon$。对任意的 $\delta > 0$，令 $M \ge K$ 且 $1/M < \delta$，我们来验证，对所有的 $m \ge n_M$，

$$
\sup_{x \in F_\varepsilon} |f_m(x) - f(x)| < \delta.
$$

确实 $x \in F_\varepsilon$，特别的 $x \notin A_{n_M}(M)$，从而 $|f_m(x) - f(x)| < 1/M < \delta$ 对 $m \ge n_M$ 成立。这就证明了 $f_m \rightrightarrows f$ 在 $F_\varepsilon$ 上成立。
$\square$

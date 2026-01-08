
定义 2.1 (Hardy-Littlewood 极大函数). 对 $f \in L^1(\mathbb{R}^d)$, 定义

$$
\mathcal{M}(f)(x) = \sup_{B: x \in B} \frac{1}{m(B)} \int_B |f(y)|\,dy.
$$

称为 $f$ 的 *Hardy-Littlewood 极大函数 (maximal function)*. 也常记为 $\mathcal{M}f$, $f^*$ 等.

极大函数 $\mathcal{M}f$ 显然是 $\mathbb{R}^d$ 上在 $[0, \infty]$ 中取值的函数。它是调和分析中的极为重要工具，由 Hardy 和 Littlewood 最早引入。它由如下好的性质。

**命题 2.13.** 对 $f \in L^1(\mathbb{R}^d)$, 如下命题成立：

(1) **Borel-可测**. 对所有的 $\alpha \in \mathbb{R}$, $\{\mathcal{M}f > \alpha\}$ 是开集.

(2) **几乎处处有限**. 对 $m$-a.e. 的 $x \in \mathbb{R}^d$, $\infty > \mathcal{M}f(x) \geq |f(x)|$.

(3) **弱型不等式**. 对所有的 $\alpha > 0$,

$$
m(\{\mathcal{M}f > \alpha\}) \leq \frac{3^d}{\alpha} \|f\|_{L^1}.
$$

不难发现在一维 Lebesgue 微分定理的证明中，我们正是对单边极大函数证明并应用了这些性质。显然 (2) 中几乎处处有限是 (3) 的推论, 因为 $\{f^* = \infty\} = \cap_{\alpha>0} \{f^* > \alpha\}$. (2) 中 $f^* \geq |f(x)|$ 是定理 2.12 的推论, 确实对 $|f|$ 应用定理意味着, 对使得 (3.2) 成立的 $x$,

$$
\mathcal{M}f(x) = \sup_{B: x \in B} ⨍_B |f| \geq \lim_{|B|\to 0: x\in B} ⨍_B |f| = f(x).
$$

**证明**: (1) 的证明. 不妨只考虑 $\alpha > 0$, 且设 $E_\alpha = \{f^* > \alpha\}$ 非空. 如果 $x \in E_\alpha$, 则存在开球 $B$ 使得 $x \in B$ 且 $⨍_B |f| > \alpha$. 由于 $B$ 是开球, 只要 $\delta > 0$ 足够小, 对所有 $y \in B(x,\delta)$, 仍有 $y \in B$, 从而 $y \in E_\alpha$. 这说明 $E_\alpha$ 是开集.

(3) 的证明. 记 $E_\alpha = \{f^* > \alpha\}$ (在处理一维的单边极大函数时, 我们应用日出引理找到了 $E_\alpha$ 的一个覆盖, 并且控制了所用开区间的总长度. 高维仍然是覆盖这个想法.) 对每个 $x \in E_\alpha$, 存在开球 $B_x$ 使得 $x \in B_x$, 并且

$$
\int_{B_x} |f| > \alpha |B_x|.
$$

显然 $\{B_x\}$ 覆盖了 $E_\alpha$, 从而 $m(E_\alpha) \leq m(\cup_x B_x)$. 我们该如何利用上式控制右端呢? 下面的 Vitali 覆盖引理为我们提供帮助.

根据 Lebesgue 可测集的内正则性, $m(E_\alpha) = \sup\{m(K): K\text{紧且}K \subset E_\alpha\}$, 我们只需对 $m(K)$ 有一致的控制。任取这样的紧集 $K$, 由于前面的 $\{B_x\}$ 覆盖了 $K$, 我们可以找到有限多 $x_1, \dots, x_N$, 不妨记对应的球是 $B_1, B_2, \dots, B_N$, 使得 $K \subset \cup_{n=1}^N B_n$. Vitali 有限覆盖引理（引理 2.14）告诉我们, 可以取一个子集, 不妨重新编号记为 $B_1, \dots, B_k$, $k \leq N$, 使得这些球两两不交, 并且

$$
m(\cup_{n=1}^N B_n) \leq 3^d \sum_{\ell=1}^k m(B_\ell).
$$

由此得到

$$
\begin{aligned}
m(K) &\leq m(\cup_{n=1}^N B_n) \leq 3^d \sum_{\ell=1}^k m(B_\ell) \leq \frac{3^d}{\alpha} \sum_{\ell=1}^k \int_{B_\ell} |f| \\
&= \frac{3^d}{\alpha} \int_{\sqcup_\ell B_\ell} |f| \leq \frac{3^d}{\alpha} \|f\|_{L^1}.
\end{aligned}
$$

这里第三个不等号是前面得到的控制, 等号成立用到了所选子集是不交的球. 由于右端关于 $K \subset\subset E_\alpha$ 是一致的, 这就完成了证明.
$\square$

**引理 2.14 (有限覆盖引理).** 设 $N \in \mathbb{N}^*$, $\mathcal{B} = \{B_1, B_2, \dots, B_N\}$ 是 $\mathbb{R}^d$ 上一族有限多个球. 则存在两两不交的子族 $B_{j_1}, \dots, B_{j_k}$ 使得

$$
m\left(\cup_{n=1}^N B_n\right) \leq 3^d \sum_{\ell=1}^k m(B_{j_\ell}).
$$

**证明**: 先取 $\mathcal{B}$ 中半径最大的一个球记为 $B_{j_1}$ (用到这是有限覆盖), 并舍去所有 $\mathcal{B}$ 中与 $B_1$ 相交的球. 记舍弃后剩余的 $\mathcal{B}$ 中的球的全体为 $\mathcal{B}_1$, 并对该族球重复第一步的操作, 即取出 $\mathcal{B}_1$ 中半径最大的球 $B_{j_2}$, 舍弃 $\mathcal{B}_1$ 中与 $B_{j_2}$ 相交的球. 重复该过程, 可见该过程经过 $k \geq N$ 步后必然终止 (有限覆盖), 得到子族 $B_{j_1}, \dots, B_{j_k}$. 显然这些球两两不交.

我们用 $B^*$ 来标记与球 $B$ 同心但半径是后者的三倍的球, 我们验证 $\{B_{j_1}^*, \dots, B_{j_k}^*\}$ 覆盖了所有 $\mathcal{B}$ 中的球, 从而覆盖了 $\cup_n B_n$. 确实, 如果一个球 $B \in \mathcal{B}$ 不在最终的 $\{B_{j_1}, \dots, B_{j_k}\}$ 中的话, 则存在唯一的 $\ell \leq k$ 使得它在第 $\ell$ 步被舍弃, 故它与 $B_{j_\ell}$ 相交, 并且它的半径不大于 $B_{j_\ell}$ 的半径 (否则 $B_{j_\ell}$ 不应该被选出!) 由此知 $B$ 必然被 $B_{j_\ell}^*$ 覆盖.

利用测度的可加性和次可加性得到

$$
m\left(\cup_{n=1}^N B_n\right) \leq m\left(\cup_{\ell=1}^k 3B_{j_\ell}\right) \leq \sum_{\ell=1}^k 3^d m(B_{j_\ell}).
$$

证明完毕.
$\square$

**注记.** 上面的有限覆盖引理, 以及后面将会引入的无限覆盖引理和 Vitali 覆盖定理都用到了一个基本事实, 对一个球和它的同心半径增大一倍的球 $B^*$, 有 $m(B^*) \leq c_d m(B)$, 其中 $c_d$ 仅依赖维数而不依赖具体的球。对 $\mathbb{R}^d$ 上更一般的 Radon 测度, 这样的一致控制半径增大后的球的测度的常数可能不存在 (如果存在, 不难看出本章的覆盖定理可以直接推广), 此时可用另一类覆盖定理, 叫做 *Besicovitch 覆盖定理*, 作为代替. 感兴趣的同学可以自学相关理论。

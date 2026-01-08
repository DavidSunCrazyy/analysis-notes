
**Dini 导数**. 对 $[a,b]$ 上的函数，回顾导数的定义，引入差商

$$
D^h(F)(x) := \frac{F(x + h) - F(x)}{h},
$$

对每个 $x \in (a,b)$, $D^h(F)(x)$ 对 $|h|$ 充分小有定义；对端点 $a,b$, 差商对单边的 $h$ 有定义。我们引入四个 **Dini 导数**:

$$
\begin{aligned}
D^+(F)(x) &:= \limsup_{h \searrow 0} D^h(F)(x), & D_+(F)(x) &:= \liminf_{h \searrow 0} D^h(F)(x), \\
D^-(F)(x) &:= \limsup_{h \nearrow 0} D^h(F)(x), & D_-(F)(x) &:= \liminf_{h \nearrow 0} D^h(F)(x).
\end{aligned}
$$

这里的记号这样理解：$+$ 表示从 $x \in [a,b)$ 右面计算导数，$-$ 表示从 $x \in (a,b]$ 左面计算导数。$\pm$ 在 $D$ 的上面表示取上极限 ($\limsup$)，在 $D$ 下方表示取下极限 ($\liminf$)。显然有

$$
D_-(F)(x) \le D^-(F)(x), \qquad D_+(F)(x) \le D^+(F)(x).
$$

对 $x \in [a,b]$, 单边导数存在当且仅当上面相应的不等号换成等号。对 $x \in (a,b)$, 易见 $F'(x)$ 存在当且仅当四个 Dini 导数都相等。

注意到 $\limsup_{h \searrow 0}$, $\liminf_{h \nearrow 0}$ 等并不是序列的极限，四个 Dini 导数的可测性需要进行说明。对于单调函数，利用单调性可以将这些上、下极限化为序列的极限，从而可测性成立。事实上，只要 $F$ 是 Lebesgue 可测的，Dini 导数也都是；这由 Banach 证明，细节留作自学（可参考 Kannan-Krueger, *Advanced Analysis on the real line*）。

---

**引理 2.10**. 如果 $F$ 是 $[a,b]$ 上的递增函数，则 $D^+F$, $D_+F$, $D^-F$, $D_-F$ 都是可测函数。

**证明**: 取 $\{1/n\}_{n=1}^\infty$ 是收敛到 0 的序列，对 $h \in \left(\frac{1}{n+1}, 1/n\right)$, 根据 $F$ 单调递增，我们有

$$
D^h F(x) \le \frac{F\left(x + \frac{1}{n}\right) - F(x)}{nh \cdot \frac{1}{n}} \le \frac{n+1}{n} D^{\frac{1}{n}} F(x),
$$

类似的有

$$
D^h F(x) \ge \frac{F\left(x + \frac{1}{n+1}\right) - F(x)}{(n+1)h \cdot \frac{1}{n+1}} \le \frac{n}{n+1} D^{\frac{1}{n+1}} F(x).
$$

由此可得到

$$
D^+ F(x) = \limsup_{n \to \infty} D^{\frac{1}{n}} F(x), \qquad D_+ F(x) = \liminf_{n \to \infty} D^{\frac{1}{n}} F(x).
$$

显然每个 $D^h F$ 都是可测的，因此得到 $D^+ F$ 和 $D_+ F$ 可测；同理，$D^- F$ 和 $D_- F$ 可测。 $\square$

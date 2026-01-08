
我们用 Steinhaus 定理再来构造 $\mathbb{R}^n$ 上的不可测集。在 $\mathbb{R}^n$ 上考虑等价关系 $x \sim y :\Leftrightarrow x - y \in \mathbb{Q}^n$。则该等价关系将 $\mathbb{R}^n$ 分成等价类的不交并。利用选择公理选出每个等价类 $\alpha$ 的代表元 $x_\alpha$，形成集合 $W = \{x_\alpha\}$，我们来说明 $W$ 不是 Lebesgue 可测集。

假设 $W$ 可测。一方面，$\mathbb{R}^n \subset \bigcup_{q \in \mathbb{Q}^n}(W + q)$，由于 $m(W + q) = m(W)$，因此必须有 $m(W) > 0$。根据 Steinhaus 定理，存在 $r > 0$ 使得 $B(0,r) \subset W - W$。存在非零的 $p \in B(0,r) \cap \mathbb{Q}^n$，则我们应有不同的 $x_\alpha, x_\beta \in W$ 使得 $x_\alpha - x_\beta = p$，这与它们属于不同的等价类矛盾！

实际上，将一开始的 $\mathbb{R}^n$ 换成任何一个测度为正的可测集 $E \subset \mathbb{R}^n$，则上述构造给出 $E$ 中的非 Lebesgue 可测集。请记住结论：对任意的测度为正的可测集 $E \subset \mathbb{R}^n$，存在 $N \subset E$ 不是 Lebesgue 可测集。
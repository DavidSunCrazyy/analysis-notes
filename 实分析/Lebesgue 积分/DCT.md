### 控制收敛定理 Dominated Convergence Theorem

设 $\left\{f_n\right\}_{n \in \mathbb{N}} \subset \mathcal{L}^1(X ; \overline{\mathbb{R}}), g \in$ $\mathcal{L}^1(X ;[0, \infty])$, 满足: $\forall n \in \mathbb{N},\left|f_n\right| \leq g$, $\mu$-a.e., 并且 $f_n \rightarrow f$, $\mu$-a.e., 其中 $f \in \mathcal{L}(X ; \overline{\mathbb{R}})$. 则:
$$
\lim _{n \rightarrow \infty} \int_X f_n d \mu=\int_X f d \mu .
$$
(也就是说, 在 $\left\{\left|f_n\right|\right\}$ 被一个可积函数一致地控制的情况下，可以交换积分与极限。)并且,
$$
\lim _{n \rightarrow \infty} \int_X\left|f_n-f\right| d \mu=0
$$
证明：
首先根据可积的控制判定，$f_n,f\in\mathcal{L}^1(X),\forall n$。考虑集合
$$N=\{|g|=\infty\}\cup \{f_n\nrightarrow f\}\cup\bigcup_{n\in \mathbb{N}}\{|f_n|>g\}$$
$N$是零测集，所以不妨假设$f_n\rightarrow f,|f_n|\le g,|g|<\infty$逐点成立
$$\int f+\int g=\int (f+g)=\int \lim (f_n+g)\le \liminf \int (f_n+g)=\liminf \int f + \int g $$
所以$\int f\le \liminf \int f$，同理$\int -f \le \liminf \int -f$


**控制收敛定理的一个变形**

(i) 假设 $\{f_n\}_{n=1}^{\infty} \subset \mathcal{L}(X)$, $\{g_n\}_{n=1}^{\infty} \subset \mathcal{L}^1(X)$, 并且对每个 $n$, $|f_n| \le g_n$ 几乎处处成立. 假设 $f_n \xrightarrow{\text{a.e.}} f$, $g_n \xrightarrow{\text{a.e.}} g$, 并且 $\|g_n\|_{L^1} \to \|g\|_{L^1}$. 证明: $\int f_n \to \int f$.

(ii) 假设 $\{f_n\}_{n=1}^{\infty} \subset \mathcal{L}^1(X)$, $f_n \xrightarrow{\text{a.e.}} f$, $f \in \mathcal{L}^1(X)$. 证明: $f_n \xrightarrow{L^1} f$ 当且仅当 $\|f_n\|_{L^1} \to \|f\|_{L^1}$. ==(记住结论!)==
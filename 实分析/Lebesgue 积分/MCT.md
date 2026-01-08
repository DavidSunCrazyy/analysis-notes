### MCT, Monetone Convergence Theorem
### Beppo Levi's 单调收敛定理
设 $\left\{f_n\right\} \subset \mathcal{L}_{+}\left(X ; \overline{\mathbb{R}}_{+}\right)$, $f \in \mathcal{L}_{+}\left(X ; \overline{\mathbb{R}}_{+}\right)$, 满足
$$
f_n \leq f_{n+1}, \quad \forall n \in \mathbb{N}, \quad \text { 并且 } \lim _{n \rightarrow \infty} f_n=f \text { p.w. }
$$
那么,
$$
\lim _{n \rightarrow \infty} \int f_n d \mu=\int f d \mu .
$$
换句话说，对于单调递增的非负可测函数的积分，我们可以交换 $\lim$ 和 $\int$.

### 级数形式
设 $\left\{f_n\right\}_{n \in \mathbb{N}} \subset \mathcal{L}_{+}(X)$, 则函数项级数 $\sum_{n=0}^{\infty} f_n$ 属于 $\mathcal{L}_{+}(X)$, 并且
$$
\int \sum_{n=0}^{\infty} f_n d \mu=\sum_{n=0}^{\infty} \int f_n d \mu .
$$
$\mathrm{MCT}$ 中函数列单调递增是必要条件。例如, 考察 $X=\mathbb{R}, f_n=\mathbf{1}_{[n, \infty)}$, 则 $f_n \rightarrow f \equiv 0$ p.w., 但是 $\int f_n=\infty \not \rightarrow 0=\int f$. 再例如, $X=(0,1], f_n=n \mathbf{1}_{\left(0, \frac{1}{n}\right]}$, 则 $f_n \rightarrow f \equiv 0$ p.w., 而 $\int f_n=1 \nrightarrow 0=\int f$. 这两个例子中, 函数列并非递增的, 质量在无穷远或者在边界处跑掉了。





### 性质
1. 若 $f \in \mathcal{L}(X)$ 并且 $f=0, \mu$-a.e., 则 $f \in \mathcal{L}^1(X)$, 并且 $\int_X f=\int_X|f|=0$.
2. 若 $f \in \mathcal{L}^1(X)$, 则 $f \in \mathcal{L}^0(X)$, i.e., $\mu\{|f|=\infty\}=0$.
3. (Chebyshev 不等式) 若 $f \in \mathcal{L}^1(X) \cap \mathcal{L}_{+}(X)$, 则对任意的 $\alpha \in(0, \infty], \mu\{f \geq \alpha\} \leq \frac{1}{\alpha} \int_X f$.
4. $\mathcal{L}^1(X ; \mathbb{R})$ 是一个 $\mathbb{R}$-线性空间，并且
$$
\int_X \quad: \quad \mathcal{L}^1(X ; \mathbb{R}) \ni f \mapsto \int_X f d \mu
$$

是一个 $\mathbb{R}$-线性映射 (泛函)。
5. 假设 $f, g \in \mathcal{L}(X ; \overline{\mathbb{R}})$ 并且 $f=g$, $\mu$-a.e., 则如果 $f$ 的积分存在, 那么 $g$ 的积分也存在, 且它们的积分相同。特别的, 如果 $f \in \mathcal{L}^1(X ; \overline{\mathbb{R}})$, 则 $g \in \mathcal{L}^1(X ; \overline{\mathbb{R}})$ 并且 $\int f=\int g$.
6. 如果 $f, g \in \mathcal{L}^1(X ; \overline{\mathbb{R}})$ 并且 $f \leq g$, $\mu$-a.e., 则 $\int_X f \leq \int_X g$.
7. (三角不等式) 如果 $f \in \mathcal{L}^1(X)$, 则 $\left|\int_X f\right| \leq \int_X|f|$.
假设 $Ω ⊂ R_n$ 是开集，$f : Ω → \mathbb{R}$ 在 $Ω$ 上 $k$ 阶[[连续可微]], i.e., $f ∈ C_k (Ω)$. 那么，对任意的 $\mathbf{p} ∈ Ω$, 对任意的 $\mathbf{v} ∈ \mathbb{R}^n$ 使得 $[\mathbf{p}, \mathbf{p} + \mathbf{v}]$ 包含在 $Ω$ 中，使得
$$f(\mathbf{p}+\mathbf{v})=\sum_{l=0}^k \frac{1}{l!}\mathrm{d}^l f(\mathbf{p})\underbrace{[\mathbf{v},
\ldots,\mathbf{v}]}_{\textit{l times}}+R_k(f;\mathbf{p},\mathbf{v})$$
- Peano 余项
$$R_k(f;\mathbf{p},\mathbf{v})=o(\Vert v\Vert^k),\Vert v\Vert\rightarrow 0$$
- Lagrange 余项
$$R_k(f;\mathbf{p},\mathbf{v})=\frac{1}{(k+1)!}\mathrm{d}^{k+1}(\mathbf{p}+\theta \mathbf{v})[\underbrace{\mathbf{v},
\ldots,\mathbf{v}}_{\textit{(k+1) times}}]$$
- 积分余项
$$R_k(f;\mathbf{p},\mathbf{v})=\int_{0}^{1}\frac{1}{k!}(1-t)^k\mathrm{d}^{k+1}f(\mathbf{p}+t\mathbf{v})[\underbrace{\mathbf{v},\ldots,\mathbf{v}}_{\textit{(k+1) times}}]\mathrm{d}t$$



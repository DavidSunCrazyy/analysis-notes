如果 $f: \Omega \subset \mathbb{R}^n \rightarrow \mathbb{R}^m$ 在 $p \in \Omega$ 处可微, 当且仅当对所有的 $j=1, \ldots, m$, $f_j: \Omega \rightarrow \mathbb{R}$ 在 $p$ 处可微。此时, $d f(p): \mathbb{R}^n \rightarrow \mathbb{R}^m$ 在标准基 (在定义域 $\mathbb{R}^n$ 和取值空间 $\mathbb{R}^m$ 中分别取标准基）下的矩阵表示为一个 $m \times n$ 矩阵
$$
\mathbf{J}(f)(p)=\frac{\partial f}{\partial x}(p)=\left(\frac{\partial f_i}{\partial x_j}(p)\right)_{\substack{i=1, \ldots, m \\ j=1, \ldots, n}}
$$
我们将这个矩阵称作是 $f$ 在 $p$ 处的 Jacobi 矩阵; 记作 $\operatorname{Jac}(f)(p)$ 或者 $\mathbf{J}(f)(p)$ （或者 $\frac{\partial f}{\partial x}(p)$, 或者 $\left.\left(D_x f\right)(p)\right)$ 
$$
\left[\begin{matrix}
\frac{\partial f_1}{\partial x_1} & \frac{\partial f_1}{\partial x_2}  \\
\frac{\partial f_2}{\partial x_1} & \frac{\partial f_2}{\partial x_2}
\end{matrix}\right]
$$

$$
\left[\begin{matrix}
\frac{\partial f_1}{\partial x_1} & \frac{\partial f_1}{\partial x_2}  \\
\frac{\partial f_2}{\partial x_1} & \frac{\partial f_2}{\partial x_2}
\end{matrix}\right]
$$
### Taylor
假设 $Ω ⊂ R_n$ 是开集，$f : Ω → \mathbb{R}$ 在 $Ω$ 上 $k$ 阶[[连续可微]], i.e., $f ∈ C_k (Ω)$. 那么，对任意的 $\mathbf{p} ∈ Ω$, 对任意的 $\mathbf{v} ∈ \mathbb{R}^n$ 使得 $[\mathbf{p}, \mathbf{p} + \mathbf{v}]$ 包含在 $Ω$ 中，使得
$$f(\mathbf{p}+\mathbf{v})=\sum_{l=0}^k \frac{1}{l!}\mathrm{d}^l f(\mathbf{p})\underbrace{[\mathbf{v},
\ldots,\mathbf{v}]}_{\textit{l times}}+R_k(f;\mathbf{p},\mathbf{v})$$
- Peano 余项$R_k(f;\mathbf{p},\mathbf{v})=o(\Vert v\Vert^k),\Vert v\Vert\rightarrow 0$
- Lagrange 余项$R_k(f;\mathbf{p},\mathbf{v})=\frac{1}{(k+1)!}\mathrm{d}^{k+1}(\mathbf{p}+\theta \mathbf{v})[\underbrace{\mathbf{v},\ldots,\mathbf{v}}_{\textit{(k+1) times}}]$
- 积分余项$R_k(f;\mathbf{p},\mathbf{v})=\int_{0}^{1}\frac{1}{k!}(1-t)^k\mathrm{d}^{k+1}f(\mathbf{p}+t\mathbf{v})[\underbrace{\mathbf{v},\ldots,\mathbf{v}}_{\textit{(k+1) times}}]\mathrm{d}t$
### 子流形
假设 $M\subset \mathbb{R}^n$ 是非空子集。对任意的 $x\in M$，
- 存在$x$的开邻域 $U\subset \mathbb{R}^n$，$x\in U$ 
- 开集$V\subset\mathbb{R}^n$ 
- 整数 $d\geqslant 0$，微分同胚$\Phi\colon U \rightarrow V$
使得$\Phi(U\cap M) = V \cap (\mathbb{R}^d \times \{0\})$
我们就称 $M$ 是 $\mathbb{R}^n$ 的一个 $d$-维的（微分）子流形。其中，$d$ 称作是 $M$ 的**维数**，记作 ${\rm dim}M$。
###  反函数定理
$\Omega \subset \mathbb{R}^n$ 是开集，$f\colon \Omega\rightarrow \mathbb{R}^n$ 是 $C^1$ 的。如果对于点 $x_0\in \Omega$，$f$ 在此点的微分 $\mathrm{d}f(x_0)$ 是可逆的，那么 $f$ 在 $x_0$ 的局部上是 $C^1$ 的微分同胚，即存在开集 $U\subset \Omega$，$x_0\in U$ 和开集 $V\subset \mathbb{R}^n$，使得 $f$ 在 $U$ 上的限制给出的 $f\colon U\rightarrow V$ 双射并且 $f$ 与 $f^{-1}$ 均为 $C^1$。
推论：假设 $k\geqslant 2$ 是整数。在反函数定理的假设中，如果我们进一步要求 $f\in C^k(\Omega)$，那么得到的逆映射 $f^{-1}\in C^k(V)$。
### 反函数定理-流形
假设 $M ⊂ R^m$ 和 $N ⊂ R^n$ 是两个 $d$ 维子流形，$f : M → N$ 是光滑映射，$p ∈ M，f(p) = q$。假设$$df(p) : T_pM → T_{f(p)}N$$是可逆的，那么存在 $\mathbb{R}^m$ 中包含 $p$ 的开邻域 $U ⊂ M$ 和 $R^n$ 中包含 $q$ 的开邻域 $V ⊂ M$，使得$$f |_{U∩M} : U ∩ M → V ∩ N$$是微分同胚。
### 隐函数定理
给定正整数 $n$ 和 $p$ 和非空开集 $\Omega \subset \mathbb{R}^n\times\mathbb{R}^p$，映射 $f\colon \Omega\rightarrow \mathbb{R}^p$ 是连续可微的（$C^1$ 的）。
假设 $(x^*,y^*)\in \Omega$，使得 $f(x^*,y^*)=0$，其中 $x^*\in \mathbb{R}^n$，$y^*\in \mathbb{R}^p$，$0\in \mathbb{R}^p$。如果 $\bigl(d_y f\bigr)(x^*,y^*)$ 是可逆的，即Jacobi矩阵 $\Bigl(\dfrac{\partial f_i}{\partial{y_j}}\Bigr)_{1\leqslant i,j\leqslant p}$ 在 $(x^*,y^*)$ 点是可逆的。那么，存在开集 $U\subset \mathbb{R}^n$，$x^*\in U$，存在开集 $V\subset \mathbb{R}^p$，$y^*\in V$，存在连续可微的映射 $\phi\colon U\rightarrow V$，使得对任意的点 $(x,y)\in \Omega$，如下两条是等价的：
1. $(x,y)\in U\times V$ 并且 $f(x,y)=0$；
2. $x\in U$ 并且 $y=\phi(x)$。
进一步还有 $d\phi(x)=-(d_yf(x,y))^{-1}\circ d_xf(x,y)$。（其中 $y=\phi(x)$）
### 隐函数定理-流形
给定正整数 $n'$ 和 $p$（$n=n'+p$）和非空开集 $\Omega \subset \mathbb{R}^{n'+p}=\mathbb{R}^n$，映射 $f\colon \Omega\rightarrow \mathbb{R}^p$ 是光滑的。令
$$M=\bigl\{(x,y)\in \mathbb{R}^{n} \times \mathbb{R}^p\,\bigm|\,f(x,y)=0\bigr\}.$$
假设 $(x^*,y^*)\in M$ 使得Jacobi矩阵 $\Bigl(\dfrac{\partial f_i}{\partial{y_j}}\Bigr)_{1\leqslant i,j\leqslant p}$ 在 $(x^*,y^*)$ 点是可逆的。那么，存在开集 $U\subset \mathbb{R}^{n}$ 使得 $U\cap M$ 是 $\mathbb{R}^n$ 中的 $n'$ 维子流形。
### 子流形的全局参数化判定 嵌入定理
设$\Omega\subset\mathbb{R}^d$是一个区域，$f:\Omega\rightarrow\mathbb{R}^n$为[[嵌入]]，则$f(\Omega)$是$\mathbb{R}^n$中的[[子流形]]。
即
设$\Omega\subset\mathbb{R}^d$是一个区域，$f:\Omega\rightarrow\mathbb{R}^n$是一个$C^1$映射，并且满足：
1. $f$是单射
2. $f$是$\Omega$到$f(\Omega)$的拓扑同胚，即$f^{-1}$连续
3. $\forall q\in\Omega,d f(q):\mathbb{R}^d\rightarrow\mathbb{R}^n$是单射（矩阵满秩）。
则$f(\Omega)$是$\mathbb{R}^n$中的微分[[子流形]]。
### 子流形的全局判定 正则值定理
设$\Omega\subset\mathbb{R}^n$是一个区域，$f:\Omega\rightarrow\mathbb{R}^{n-d},0\le d\le n$是一个$C^1$映射。如果$c\in f(\Omega)$是[[正则值]]，则纤维$M=f^{-1}(c)$是$\mathbb{R}^n$中的$d$维微分[[子流形]]。
### 切空间的表示
#### 参数化表示
假设 $M = f(Ω)$, 其中 $Ω ⊂ \mathbb{R}^d$ 是一个区域（开集就够了），$f : Ω → \mathbb{R}^n$ 是一个光滑[[嵌入]](也就是说，$f : Ω → M$ 是一个拓扑同胚，$df(q)$ 满秩是单射，对所有的 $q ∈ Ω$ 成立。)，则: 对 $p = f(q) ∈ M$, $T_pM = df(q)(\mathbb{R}^d)$
#### 方程表示
假设 $M = F^{−1} (0)$, 其中 $F : U ⊂ R^n → R^{n−d}$ 是一个光滑映射，$0 ∈ F(U)$ 是一个正则值 (即，对任意的 $x ∈ F^{−1} (0)$, $dF(x)$ 满秩，为满射)。则对任意的 $p ∈ M$, $T_pM = \ker dF(p)$
$$(Xf)(p):= df(p)[X(p)]=\nabla_{X(p)}f(p),p\in M$$
### Carathéodory-Hahn-Kolmogorov测度扩张定理
假设$\mathscr{Q}$是非空集合$X$上的一个半环，$\nu$是$\mathscr{Q}$上的一个[[预测度]]，$\nu^*$是由$\nu$生成的$X$上的[[外测度]]，$\mathscr{F}_{\nu^*}$是由Caratheodory条件确定的$\sigma$-代数。记$\mathscr{F}:=\mathscr{F}_{\nu^*},\mu:=\nu^*|_{\mathscr{F}}$。则
1. $\sigma(\mathscr{Q})\subset \mathscr{F}$,$(X,\sigma(\mathscr{Q}),\mu|_{\sigma(\mathscr{Q})})$和$(X,\mathscr{F},\mu)$都是测度空间，后者是[[完备的]]，并且$\mu|_{\sigma(\mathscr{Q})}$和$\mu$分别是$\nu$在$\sigma(\mathscr{Q})$和$\mathscr{F}$上的扩张。
2. 如果$\rho$是$\sigma(\mathscr{Q})$上的测度，且是$\nu$的扩张，则$\rho(A)\le \mu(A), \forall A\in \sigma(\mathscr{Q})$并且若$\nu(A)<\infty$，则$\rho(A)=\mu(A)$
3. 如果$\rho$是$\sigma(\mathscr{Q})$上的测度，且是$\nu$的扩张，并且存在序列$\{E_n\}_{n\in\mathbb{N}}\subset \mathscr{Q}$，使得$X=\cup_{n\in \mathbb{N}} E_n$并且$\nu(E_n)<\infty,\forall n\in\mathbb{N}$，则$\rho=\mu|_{\sigma(\mathscr{Q})}$
### Littlewood 三原则
#### 1. 每个 (有界）可测集都接近基础集，即一些区间（长方体）的并；
第一原则是说：(有界）Lebesgue 可测集跟我们熟悉集合差不多。下文中的基础集理解为 $\mathscr{Q}_{\mathbb{R}^n}$ 中的元素的有限不交并, 也就是该半环生成的环 $r\left(\mathscr{Q}_{\mathbb{R}^n}\right)$ 中的元素，一般的它也值其他类型的长方体的有限不交并 (或内部不交的有限不交并; 各种理解都不影响结论）。
**Littlewood 第一原则**. 如果 $E \subset \mathbb{R}^n$ 满足 $E \in \mathcal{M}\left(\mathbb{R}^n\right)$ 和 $m(E)<\infty$, 则对任意的 $\varepsilon>0$, 存在基础集 $A$ 使得 $m(A \triangle E)<\varepsilon$.
#### 2. 每个[[可测函数]]都接近一个连续函数；
[[Lusin 定理]] 如果$E \in \mathcal{M}\left(\mathbb{R}^n\right), \mu(E)<\infty, f \in \mathcal{L}^0(E)$, 则: 对任意的 $\varepsilon>0$, 存在闭集 $F_{\varepsilon} \subset E$, 使得 $m\left(E \backslash F_{\varepsilon}\right)<\varepsilon$, 并且 $\left.f\right|_{F_{\varepsilon}}: F_{\varepsilon} \rightarrow \mathbb{R}$ 连续。
注意定理的结论不是 $f: E \rightarrow \mathbb{R}$ 在 $x \in F_{\varepsilon}$ 处连续!
#### 3. 每个（逐点）收敛的可测函数序列都接近一致收敛。
[[Egorov 定理]] 如果 $E \in \mathcal{M}\left(\mathbb{R}^n\right), \mu(E)<\infty,\left\{f_n\right\} \subset \mathcal{L}^0(E)$ (这里的测度空间指 Lebesgue 测度空间在 $E$ 上的限制) 满足 $f_n \rightarrow f \in \mathcal{L}^0(E)$, m-a.e., 则：对任意的 $\varepsilon>0$, 存在闭集 $F_{\varepsilon} \subset E$, 使得 $m\left(E \backslash F_{\varepsilon}\right)<\varepsilon$, 并且 $f_n$ 在 $F_{\varepsilon}$ 上一致收敛到 $f$.
更一般的, 如果 $(X, \mathscr{F}, \mu)$ 是有限测度空间, $\left\{f_n\right\} \subset \mathcal{L}^0(X)$ 几乎处处收敛到 $f \in \mathcal{L}^0(X)$, 则 $f_n \xrightarrow{a . u .} f$.

### Beppo Levi's 单调收敛定理 MCT
设 $\left\{f_n\right\} \subset \mathcal{L}_{+}\left(X ; \overline{\mathbb{R}}_{+}\right)$, $f \in \mathcal{L}_{+}\left(X ; \overline{\mathbb{R}}_{+}\right)$, 满足$f_n \leq f_{n+1}, \quad \forall n \in \mathbb{N}, \quad \text { 并且 } \lim _{n \rightarrow \infty} f_n=f \text { p.w. }$
那么,$\lim _{n \rightarrow \infty} \int f_n d \mu=\int f d \mu .$
### Fatou 引理
如果 $\left\{f_n\right\}_{n \in \mathbb{N}} \subset \mathcal{L}_{+}(X)$, 则$\int \liminf _{n \rightarrow \infty} f_n d \mu \leq \liminf _{n \rightarrow \infty} \int f_n d \mu .$
### 控制收敛定理 Dominated Convergence Theorem DCT
设 $\left\{f_n\right\}_{n \in \mathbb{N}} \subset \mathcal{L}^1(X ; \overline{\mathbb{R}}), g \in$ $\mathcal{L}^1(X ;[0, \infty])$, 满足: $\forall n \in \mathbb{N},\left|f_n\right| \leq g$, $\mu$-a.e., 并且 $f_n \rightarrow f$, $\mu$-a.e., 其中 $f \in \mathcal{L}(X ; \overline{\mathbb{R}})$. 则:
$$
\lim _{n \rightarrow \infty} \int_X f_n d \mu=\int_X f d \mu .
$$
(也就是说, 在 $\left\{\left|f_n\right|\right\}$ 被一个可积函数一致地控制的情况下，可以交换积分与极限。)并且,
$$
\lim _{n \rightarrow \infty} \int_X\left|f_n-f\right| d \mu=0
$$
### 有界控制定理 Bounded Convergence Theorem 
设 $\left\{f_n\right\}_{n \in \mathbb{N}} \subset \mathcal{L}(X, \mathscr{F}, \mu)$ 满足, 存在 $M \in(0, \infty)$ 使得 $\left|f_n\right| \leq M$, $\mu$-a.e., $\forall n \in \mathbb{N}$. 设 $\liminf _{n \rightarrow \infty} f_n=f$, $\mu$-a.e., 其中 $f \in \mathcal{L}(X)$, 并假设 $\mu(X)<\infty$. 则 $\lim _{n \rightarrow \infty} \int_X\left|f_n-f\right| d \mu=0, \quad \int f_n \rightarrow \int f$
#### 含参Lebesgue积分的连续性
设 $(X, \mathscr{F}, \mu)$ 是测度空间, $I$ 是一个度量空间, $f: X \times I \rightarrow \mathbb{R}$ 是一个函数, 满足
1. 对任意的 $t \in I, \omega \mapsto f(\omega, t) \in \mathcal{L}^1(X)$;
2. 函数 $t \mapsto f(\omega, t)$ 是 $I$ 上的连续函数, $\forall \omega, \mu$-a.e.;
3. 存在 $g \in \mathcal{L}^1(X ;[0, \infty))$, 使得 $|f(\omega, t)| \leq g(\omega), \forall \omega$, $\mu$-a.e., $\forall t \in I$.
令$F(t):=\int_X f(\omega, t) d \mu$，则 $F: I \rightarrow \mathbb{R}$ 是良好定义的函数, 并且 $F \in C(I ; \mathbb{R})$.
#### 方向导数
设 $\Omega \subset \mathbb{R}^n$ 是开集, $(X, \mathscr{F}, \mu)$ 是完备的测度空间, $f: X \times \Omega \rightarrow \mathbb{R}$ 是一个函数, $v \in \mathbb{R}^n \backslash\{0\}$, 满足:
1. 对任意的 $x \in \Omega, \omega \mapsto f(\omega, x) \in \mathcal{L}^1(X)$;
2. $\forall \omega, \mu$-a.e., 函数 $x \mapsto f(\omega, x)$ 是 $\Omega$ 上的连续函数, 并且它在 $\Omega$ 上处处有关于 $v$ 方向的偏导数, 记为 $\left(\nabla_v f\right)(\omega, x)$;
3. 存在 $g \in \mathcal{L}^1(X ;[0, \infty))$, 使得 $\left|\nabla_v f(\omega, x)\right| \leq g(\omega), \forall \omega$, $\mu$-a.e., $\forall x \in \Omega$.
令 $F: \Omega \rightarrow \mathbb{R}$ 定义如前一个定理, 则 $\nabla_v F$ 在 $\Omega$ 上有定义并且$\nabla_v F(x)=\int \nabla_v f(\omega, x) d \mu$、

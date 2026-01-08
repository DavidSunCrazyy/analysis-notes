A **real $n$-manifold** is a topological space $M$ which is Hausdorff, 2nd countable, locally homeomorphic to $\mathbb{R}^n$.
If $S$ is a topological space, let $\Delta_S = \{(x,x)\in S\times S, \forall x\in S\}$ Then $S$ is Hausdorff iff $\Delta_S$ is closed in $S\times S$.
Let $f:X\to Y$ be an injective, continuous map from a compact space to a Hausdorff space $Y$. Then $f$ is an embedding.
If we write $U_{ij} = U_{ji} = U_i \cap U_j$, then the **gluing homeomorphism** is $\varphi_j \circ \varphi_i^{-1}|_{\varphi_i(U_{ij})}: \varphi_i(U_{ij}) \to \varphi_j (U_{ij})$.
Smooth gluing maps define an equivalence relation on an atlas. We say two charts $(U_1, \varphi_1)$, $(U_2, \varphi_2)$ are smooth compatible, if $\varphi_2 \circ \varphi_1^{-1} | _{\varphi_1(U_1\cap U_2)}$ is diffeomorphism.
**Grassmannian**
Let $E$ be a $k$-subspace in $\mathbb{R}^n$. We can write $E = \{\vec{y} + A\cdot \vec{y} | \vec{y} \in \mathbb{R}^I\},$ $I\subset \{1,2,\cdots, n\}, |I| = k, I^c = \{1,2,\cdots, n\}\setminus I,$ $\mathbb{R}^I = \{(x_1,\cdots,x_n) \in \mathbb{R}^n | x_i = 0, i\in I^C\}.$
$A: \mathbb{R}^I \to \mathbb{R}^{I^C}.$
In other words, $E\in G(k,n) \leftrightarrow A\in \hom (\mathbb{R}^I, \mathbb{R}^{I^C})$
This correspondence is 1-1 as long as no $\vec{v} \in E, \vec{v} \in \mathbb{R}^I$ (i.e. $E\cap \mathbb{R}^I = \emptyset$) for fixed $I$.
Let $U_I = \{ E \in G(k,n) | E\cap R^{I^C} = \emptyset\}$.
Then $\varphi_I: U_I \to \hom (\mathbb{R}^I, \mathbb{R}^{I^C}), E\mapsto A$ defines a local chart.

$(U,\varphi)$ and $(V,\psi)$ are smooth oriented-compatible, if $\psi \circ \varphi^{-1}$ is orientation preserving.
A smooth atlas $\mathcal{A}$ is oriented if all charts are oriented-compatible.

A ==POU== subordinate to an open cover $\{U_\alpha\}$ of $M$ is a collection of smooth functions $X_\alpha \in C^\infty (M)$, $0\le X_\alpha \le 1$, $\mathrm{supp} X_\alpha \subset U_\alpha$, $\sum_\alpha X_\alpha = 1$. In particular, $\{X_\alpha\}$ is locally finite.
(Criterion for Hausdorff condition) Suppose $M$ is possibly non-Hausdorff smooth manifold. Then $M$ is Hausdorff iff $\forall p \ne q$, $\exists$ smooth function $f:M \to \mathbb{R}$, s.t. $f(p) \ne f(q)$.
If $\exists$ smooth $f:M\to \mathbb{R}^N$ for some $N >0$, s.t. $f$ is injective, then $M$ is Hausdorff.

A subset $S\subset M^m$ is called a submanifold of $\dim k (\le m)$, if for every $p\in S$, $\exists$ chart $(U,\varphi)$ of $M$ around $p$ s.t. $\varphi(U\cap S) = \varphi(U) \cap \mathbb{R}^k$. Here $(U,\varphi)$ is called a submanifold chart for $S$.
Let $f\in C^\infty(M,N)$, $\dim M = \dim N = m$. If for some $p\in M$, $rank_p F = m$, then $\exists$ neighborhood $U$ of $p$ s.t. $f|_U$ is a diffeomorphism.
==Constant Rank Theorem==
Let $f:M^m \to N^n$ be smooth. If $Df$ has $rank k$ in a neighborhood of $p$, then exists charts $(U,\varphi)$ of $p$ and $(V,\psi)$ of $f(p)$ s.t.       $\psi \circ f \circ \varphi^{-1} (x_1, \cdots,x_m) = (x_1, \cdots, x_k, 0, \cdots, 0)$.
$f:M\to N$ smooth. If $Df(p)$ has constant rank $k$ on $\forall p\in M$, then $\forall q \in f(M)$, $f^{-1}(q) \subset M$ is a submanifold of codim $k$.
$Df(p)$ surjective at $p$ $\implies$  let $q = f(p)$, $U\cap f^{-1} (q)$ is submanifold, where $U$ be a neighborhood of $p$.
$Df(p)$ injective at $p$ $\implies$ $f(U)$ is a submanifold of $N$, $U$ neighborhood of $p$.
$Df(p)$ is surjective $\forall p\in M$, we call $f$ a **submersion**.
$Df(p)$ is injective $\forall p\in M$, we call $f$ a **immersion**.
$f:M\to N$ embedding. Then $f(M)$ is a submanifold of $N$ of $\dim m$.
==Tangent Space==
Let $M$ be a smooth manifold. $p\in M$. We define the tangent space $T_p M$ at $p$ to be the set of linear functionals $v: C^\infty(M) \to \mathbb{R}$ s.t.
    $\left\{\vec{v} :C^\infty(M) \to \mathbb{R} : \vec{v} (f) = \frac{d}{dt} \bigg|_{t=0} f(\gamma(t)), \text{ for some } \gamma : I\to M \text{ s.t. } \gamma(0) = p \right\}.$
$T_p M$ is a finite dimensional vector space, $\dim T_p M = \dim M$.
    $\vec{v} \in T_p M$, $f \in C^\infty(M)$, $(U,\varphi)$, $(V,\psi)$ charts as above, then
$\vec{v} (f) = \sum_i a_i \frac{\partial}{\partial x_i} \tilde{f} |_{\varphi(p)}, \tilde{f} = f\circ \varphi^{-1}$
$= \sum_j b_j \frac{\partial}{\partial y_i} \hat{f} |_{\psi(p)}, \hat{f} = f\circ \psi^{-1}$
where $b_j = \sum_{i=1}^n \frac{\partial y_j}{\partial x_i} a_i$.
Given $\vec{v}: C^\infty(M) \to \mathbb{R}$ linear. Then $\vec{v} \in T_p M \iff \vec{v}$ satisfies the product rule $\vec{v} (f\cdot g) = \vec{v} (f) \cdot g(p) + f(p) \cdot \vec{v} (g)$.
==Hadamard==
Let $\tilde{U} \subset \mathbb{R}^n$ be an open ball centered at o. $\forall h\in C^\infty(\tilde{U})$, there are $h_i \in C^\infty(M)$, s.t. $h(x)=h(0)+\sum_{i=1}^{n} x_i h_i(x)$ where $x = (x_1,x_2,\cdots,x_n)$ and $h_i(0) = \frac{\partial h}{\partial x_i}(0)$.
$\vec{v}$ is represented by a curve $\gamma$, $\vec{v}(f) = \frac{d}{dt} \bigg|_{t=0} f(\gamma(t))$.
$\vec{v}$ is viewed as partial derivatives in local charts $\vec{v}(f) = \sum_i a_i \frac{\partial}{\partial x_i} f\bigg|_{\varphi(p)} = \nabla f \cdot \vec{a}$.
==Tangent bundle==
Indeed, take $TM = \sqcup_{p\in M} T_p M$, and let $\pi:TM\to M$, $v\mapsto p$ if $v\in T_p M$.
Consider $(U,\varphi)$ a chart of $M$, $\Phi: \pi^{-1}(U) \xrightarrow{F} U \times \mathbb{R}^n \to \varphi(U) \times \mathbb{R}^n$, $v\in T_p M \mapsto (p,\vec{a}) \mapsto (\varphi(p), \vec{a})$, where $\vec{a}$ is the vector in (2).
Then $(\pi^{-1}(U), \Phi)$ defines a local chart (and topology) on $TM$.
$D f_{i\alpha} (\frac{\partial}{\partial x_k}) = \sum_l \frac{\partial y_l}{\partial x_k} \frac{\partial}{\partial y_l}$. This is called the local expression of $Df$. $(TF)$.
Note that on each fiber $\pi^{-1}(p)$, $Df(p):T_p(M) \to T_{f(p)}(N)$, we also write $T_p f = D f(p)$.
==Thm== If $\vec{v} \in T_p(M)$, $\vec{v} :C^\infty (M) \to \R$ (with product rule), then $T_p f(\vec{v}): C^\infty (N) \to \R$ and $\forall g \in C^\infty(N), T_p f(\vec{v})(g) = \vec{v}(g\circ f)$.
$f:M\to N$ smooth. $q\in N$ is called a **regular value**, if $T_p f$ is surjective for any $p\in f^{-1}(q)$
otherwise, $q$ is called a **critical value** or **singular value**.
$p\in M$ is called a **critical point** if $T_p f$ is not of maximal rank.
otherwise, $p$ is called a **regular point**.
==Calculate== Let $F:M^m \to N^n$ be smooth, $q\in N$ regular value ($m\ge 1$), $S = F^{-1}(q)$ is submanifold of $M$ (of $codim n$) Then $\forall p\in S$, $T_p S = \ker T_p F$. ($\subseteq T_p M$)
==Fibre bundle==
Let $F$ and $B$ be topological spaces. A fibre bundle with fibre $F$ and base $B$ is a triple $(E,p,B)$, where $p:E\to B$ is continuous and surjective.
For each $x\in B$, $\exists$ some neighborhood $U$ of $x$ and a homeomorphism $\Phi: p^{-1} (U) \to U \times F$ s.t. $\pi \circ \Phi = p$, where $\pi: U \times F \to U$ is the projection.
$D_A F(X) = \frac{d}{dt} \bigg|_{t=0} F(A + tX) = \frac{d}{dt} \bigg|_{t=0} \det(A + tX) = \frac{d}{dt} \bigg|_{t=0} \det(I + tA^{-1}X) = \operatorname{tr}(A^{-1}X).$
The derivative of $F$ at $p \in U$ is the linear map
$$
D_p F : \mathbb{R}^m \to \mathbb{R}^n, \quad \mathbf{v} \mapsto \frac{d}{dt} \bigg|_{t=0} F(p + t\mathbf{v}),
$$
==Lie group==
A Lie group is a group with a smooth structure s.t. $m:G\times G \to G$ (multiplication) and $i:G\to G$ (inverse) are smooth maps.
The tangent space of $G$ at $I$, denoted by $\mathfrak{g} := T_I G$, is called the Lie algebra.
==Defs==
**Definition 5.17.** Let $F \in C^\infty(M, N)$.
- The **rank of $F$ at $p \in M$**, denoted $\text{rank}_p(F)$, is the rank of the linear map $T_pF$.
- $F$ has **maximal rank at $p$** if $\text{rank}_p(F) = \min(\dim M, \dim N)$.
- $F$ is a **submersion** if $T_pF$ is surjective for all $p \in M$.
- $F$ is an **immersion** if $T_pF$ is injective for all $p \in M$.
- $F$ is a **local diffeomorphism** if $T_pF$ is an isomorphism for all $p \in M$.
- $p \in M$ is a **critical point of $F$** if $T_pF$ does not have maximal rank at $p$.
- $q \in N$ is a **regular value** of $F$ if $T_pF$ is surjective for all $p \in F^{-1}(q)$ (in particular, if $q \notin F(M)$).
- $q \in N$ is a **singular value** (sometimes called a critical value) if it is not a regular value.
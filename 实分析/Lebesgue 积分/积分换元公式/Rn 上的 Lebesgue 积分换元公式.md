### 1.8.2 $\mathbb{R}^n$ 上的 Lebesgue 积分换元公式

我们现在正式进入 $\mathbb{R}^n$ 上的积分换元公式（对 Lebesgue 测度而言）。首先，我们引入必要的记号。

假定 $\Omega_1$ 和 $\Omega_2$ 是 $\mathbb{R}^n$ 中的两个开集，映射

$$
\Phi: \Omega_1 \to \Omega_2
$$

是微分同胚（只要要求是 $C^1$-同胚即可，即 $\Phi$ 与 $\Phi^{-1}$ 都是 $C^1$ 的）。如果用坐标来写，我们把 $\Phi$ 的坐标函数写成

$$
\Phi: \Omega_1 \to \Omega_2, \quad (x_1, \cdots, x_n) \mapsto \left( \Phi_1(x_1, \cdots, x_n), \cdots, \Phi_n(x_1, \cdots, x_n) \right)
$$

映射 $\Phi$ 的微分可以用它的 Jacobi 行列式来写，为了后面方便起见，我们把它简记为：

$$
\mathbf{J}_\Phi(x_1, \cdots, x_n) = \left| \mathrm{Jac}(\Phi)(x_1, \cdots, x_n) \right| = \det \left( \frac{\partial \Phi_i}{\partial x_j} \right) \bigg|_{x=(x_1, \cdots, x_n)}.
$$

**定理 1.73 (积分换元公式).** 假定 $\Omega_1$ 和 $\Omega_2$ 是 $\mathbb{R}^n$ 中的两个开集，映射

$$
\Phi: \Omega_1 \to \Omega_2
$$

是微分同胚。我们用 $dx$ 和 $dy$ 分别表示开集 $\Omega_1$ 和 $\Omega_2$ 上的 Lebesgue 测度。

对于 $\Omega_2$ 上的 Lebesgue 可测函数

$$
f: \Omega_2 \to \mathbb{C},
$$

有 $\Phi^* f$ 是 $\Omega_1$ 上的 Lebesgue 可测函数。并且，$f$ 在 $\Omega_2$ 上对测度 $dy$ 是可积的当且仅当 $f \circ \Phi$ 在 $\Omega_1$ 对带密度的测度 $|\mathbf{J}_\Phi(x)| dx$ 是可积的。此时，我们进一步有

$$
\Phi_* (|\mathbf{J}_\Phi(x)| dx) = dy, \quad \text{或者说}, \quad \Psi_*(dy) = |\mathbf{J}_\Phi(x)| dx.
$$

其中 $\Psi = \Phi^{-1}$ 是 $\Phi$ 的逆。用积分的语言表达：对任意的 $\Omega_2$ 上对 $dy$ 可积的函数 $f$，我们有

$$
\int_{\Omega_2} f(y) dy = \int_{\Omega_1} (f \circ \Phi)(x) |\mathbf{J}_\Phi(x)| dx. \tag{8.1}
$$


**注记.** 记住（不是证明）上面的公式可以用如下的窍门：将 $y = \Phi(x)$ 直接代入左边，$f(y)$ 就变成了 $(f \circ \Phi)(x)$；另外，对于微分而言，我们有 $dy = d\Phi \circ dx$，我们然后将 $d\Phi$ 替换成它的行列式的绝对值 $|\mathbf{J}_\Phi(x)|$ 即可。

**注记.** 我们可以将 $\Omega_2$ 理解为坐标变换中的新坐标（或者说参数），在计算 $\int_{\Omega_2} f$ 时采用新参数（坐标）$x$，关系是 $y = \Phi(x)$，将这个积分换成参数空间 $\Omega_1$ 上的积分：被积函数是 $f$ 的拉回 $\Phi^* f = f \circ \Phi(x)$，参数空间上应使用的测度是 $\Psi_*(dy) = |\mathbf{J}_\Phi| dx$.

---

积分换元公式是分析二课程中最困难的证明之一，我们要分若干步骤来完成。在考察一般的微分同胚之前，我们先研究比较特殊的一种微分同胚：仿射变换。

#### 仿射变换下的积分换元

我们的目标是证明 $\mathbb{R}^n$ 上的积分换元公式。对一般的开集（不妨设为区域）间的微分同胚 $\Phi: \Omega_1 \to \Omega_2$，我们知道在每一个固定的 $x_0 \in \Omega_1$ 附近，$\Phi$ 近似地是 $x \mapsto \Phi(x_0) + d\Phi(x_0)(x - x_0)$，后者是一个仿射变换。因此，我们先来看仿射变换 $x \mapsto \Phi(x) = Ax + x_0$ 下积分的换元公式，其中 $A \in \mathrm{Hom}(\mathbb{R}^n) = \mathrm{Hom}(\mathbb{R}^n, \mathbb{R}^n)$ 是线性映射，$x_0 \in \mathbb{R}^n$ 是固定的一点。显然，这与仿射变换下 Lebesgue 测度的变换有本质联系。

我们之前已经考虑过平移变换 $\tau_h: x \mapsto x + h$，它实际上也是一个仿射变换 $\Phi(x) = \mathbf{I}_n x + h$，其中 $\mathbf{I}_n$ 是单位矩阵（或者说恒同映射）。这里以及之后，我们总在不引起歧义的情况下不区分一个 $n$ 阶方阵 $A \in \mathbb{M}_n$ 与它所确定的线性映射 $x \mapsto Ax$。换句话说将 $\mathbb{M}_n$ 与 $\mathrm{Hom}(\mathbb{R}^n)$ 等同起来（这个矩阵实际是这个变换在标准基下的表示矩阵）。类似的，我们将可逆矩阵的全体 $GL_n = GL_n(\mathbb{R})$ 与 $\mathbb{R}^n$ 上的线性同构等同起来。

对于平移变换 $\tau_h$，即 $\Phi(x) = \mathbf{I}_n x + h$，我们根据 Lebesgue 测度的定义验证了它的平移不变性，有

$$
(\tau_{x_0})_* m = m.
$$

注意，$\tau_h: \mathbb{R}^n \to \mathbb{R}^n$，利用抽象版本的积分换元公式就有

$$
\int_{\mathbb{R}^n} f(x + h) dx = \int_{\mathbb{R}^n} f \circ \Phi \, dx = \int_{\mathbb{R}^n} f(y) \, d(\tau_h)_* m = \int_{\mathbb{R}^n} f(y) \, dy.
$$

注意到此时有 $|\mathbf{J}_\Phi| = 1$，因此上式是 $\mathbb{R}^n$ 上的积分换元公式的特例。实际上，上式也可以利用 Fubini 定理得到（自行验证）。总结：$f$ 复合上任何一个平移都不会改变其积分。

上面的结论告诉我们，研究仿射变换下 Lebesgue 积分的变化时，我们只需假设 $x_0 = 0$，也就是考虑 $\Phi$ 为线性映射的情形。我们有如下结论。

**定理 1.74.** 假设 $\Phi: \mathbb{R}^n \to \mathbb{R}^n$ 是线性同构，从而 $\Phi(x) = Ax$，其中 $A \in \mathbb{M}_n(\mathbb{R})$ 并且 $A \in GL_n(\mathbb{R})$。则：

(i) $\Phi$ 是 $\mathscr{B}(\mathbb{R}^n)$-$\mathscr{B}(\mathbb{R}^n)$ 可测的，也是 $\mathscr{M}(\mathbb{R}^n)$-$\mathscr{M}(\mathbb{R}^n)$ 可测。特别的，$\Phi(E) \in \mathscr{B}$ 当且仅当 $E \in \mathscr{B}$; $\Phi(E) \in \mathscr{M}$ 当且仅当 $E \in \mathscr{M}$。（这说明 $\mathscr{B}$ 和 $\mathscr{M}$ 在线性同构下都有不变性。）

(ii) $f \in \mathcal{L}(\mathbb{R}^n, \mathscr{M})$ 可积当且仅当 $f \circ \Phi$ 可积，并且此时积分换元公式

$$
\int_{\mathbb{R}^n} f(y) \, dy = \int_{\mathbb{R}^n} f(Ax) \, |\det A| \, dx
$$

成立。换句话说，$(\Phi^{-1})_* dy = |\det A| dx$ 是给 Lebesgue 测度 $m$ 乘上密度 $|\det A|$（注意这个密度函数在 $\mathbb{R}^n$ 上为常值）得到的。（当然，$f \in \mathcal{L}_+$ 时也有相应的结论。）

(iii) 对任意的 $E \in \mathscr{M}$，$m(\Phi(E)) = |\det A| m(E)$.

如果我们去掉 $A \in GL_n$ 这个条件，此时仅有 $\Phi \in \mathrm{Hom}(\mathbb{R}^n)$，则 (iii) 中的结论仍然成立。

---

**注记.** 当 $\det A = 0$ 时，通过复合同构，我们不妨假设 $\Phi: x = (x', x'') \mapsto (x', 0)$ 是投影映射 $\pi$（注意这与之前的坐标投影 $(x', x'') \mapsto x'$ 不同）。我们有：

- $\pi$ 作为连续映射是 $\mathscr{B}$-$\mathscr{B}$ 可测的；注意这只是说：$B \in \mathscr{B}$ 推出 $\pi^{-1}(B)$ 为 Borel 集。但是，即使 $B \in \mathscr{B}$，未必有 $\pi(B) \in \mathscr{B}$（这不简单，留做思考）。
- $\pi$ 将整个 $\mathbb{R}^n$ 映到了其中的零测集 $\mathbb{R}^{n'}_{x'}$，特别的，将任何集合都送到 Lebesgue 可测集（利用 Lebesgue 测度的完备性）。但是，$\pi$ **不是一个** $\mathscr{M}$-$\mathscr{M}$ 可测的映射。也就是说，即使 $E \in \mathscr{M}$，未必有 $\pi^{-1}(E) \in \mathscr{M}$。论证：任取 $A \in \mathscr{P}(\mathbb{R}) \setminus \mathscr{M}(\mathbb{R})$，则 $A \times \{0\}$ 是 $\mathbb{R}^2$ 中的零测集。但是 $A \times \{0\}$ 的逆像是 $A \times \mathbb{R}$，这不是 $\mathbb{R}^2$ 中的 Lebesgue 可测集。因为对所有的 $x'' \in \mathbb{R}$，它的截口都是 $A$ 都不是 $\mathscr{M}(\mathbb{R})$ 中的元素，这与 Fubini 定理的推论矛盾了。

证明过程中我们将用到线性代数中的一些概念。我们引入三类（$n$ 阶）初等矩阵，分别记为

$$
T_{i\to j}(\alpha), \, (\text{其中 } \alpha \in \mathbb{R}), \qquad T_{i\leftrightarrow j}, \qquad T_i(\lambda), \, (\text{其中 } \lambda \in \mathbb{R} \setminus \{0\}) \text{ 且 } i \ne j, \qquad i,j = 1,\dots,n.
$$

其中第一类初等矩阵 $T_{i\to j}(\alpha)$ 是线性同构（初等变换）

$$
(x_1, \dots, x_i, \dots, x_j, \dots, x_n) \quad \mapsto \quad (x_1, \dots, x_i, \dots, x_j + \alpha x_i, \dots)
$$

的表示矩阵；注意 $i \ne j$ 是必要的但 $\alpha$ 可以是零。显然，$T_{i\to j}(\alpha)$ 的行列式是 1，它的逆是 $T_{i,j}(-\alpha)$。

类似的，第二类初等矩阵 $T_{i\leftrightarrow j}$ 是交换 $\mathbf{I}_n$ 的第 $i$ 行和第 $j$ 行得到的（不妨只考虑 $i < j$），它是线性同构

$$
x = (x_1, \dots, x_i, \dots, x_j, \dots, x_n) \quad \mapsto \quad (x_1, \dots, x_j, \dots, x_i, \dots)
$$

（在标准基下）的表示矩阵（我们向量写成列，用矩阵乘列向量得到映射的结果）。注意，$T_{i,j}$ 的逆是自己，它也是一个置换矩阵，它的行列式是 $-1$。第三类初等矩阵 $T_i(\lambda)$ 是线性同构

$$
(x_1, \dots, x_i, \dots, x_j, \dots, x_n) \quad \mapsto \quad (x_1, \dots, \lambda x_i, \dots, x_j, \dots)
$$

的表示矩阵；注意 $\lambda \ne 0$ 是必要的。显然，$T_i(\lambda)$ 的逆是 $T_i(\lambda^{-1})$，行列式是 $\lambda$.

线性代数中的一个基本事实是：如果 $A \in GL_n(\mathbb{R})$，则它是有限多个初等矩阵的乘积。具体的，存在第一类矩阵 $\{T_\ell^{(1)}\}_{\ell=1}^q$，第二类矩阵 $\{T_k^{(2)}\}_{k=1}^p$ 和第三类矩阵 $\{T_s^{(3)}(\lambda_s)\}_{s=1}^r$（其中 $\lambda_s$ 是矩阵中的乘积因子）使得

$$
T_r^{(3)} \dots T_1^{(3)}(\lambda_1) T_p^{(2)} \dots T_1^{(2)} T_q^{(1)} \dots T_1^{(1)} A = \mathbf{I}_n \tag{8.2}
$$

特别的，我们有

$$
\det A = (-1)^p (\lambda_1 \dots \lambda_s)^{-1}.
$$

这实际就是 Gauss 消元过程，虽然这些初等矩阵的选择不唯一，但是上式总成立。我们也可以把这个分解叙述为，$x \mapsto Ax$ 这个线性同构可以写成一系列这三类初等变化的复合。或者说

$$
\Phi_r^{(3)}(\lambda_r) \circ \dots \circ \Phi_1^{(3)}(\lambda_1) \circ \Phi_p^{(2)} \circ \dots \circ \Phi_1^{(2)} \circ \Phi_q^{(1)}(\alpha_q) \circ \dots \circ \Phi_1^{(1)}(\alpha_1) \circ \Phi = \mathrm{id}_{\mathbb{R}^n}
$$

或者说，

$$
\Phi = \Phi_1^{(1)}(-\alpha_1) \circ \dots \circ \Phi_q^{(1)}(-\alpha_q) \circ \Phi_1^{(2)} \circ \dots \circ \Phi_p^{(2)} \circ \Phi_1^{(3)}(\lambda_1^{-1}) \circ \dots \circ \Phi_r^{(3)}(\lambda_r^{-1}). \tag{8.3}
$$

**证明：** 首先我们考虑 $A \in GL_n$，也就是说 $\Phi$ 为线性同构的情形。

此时，(i) 中我们只需说明 $\Phi$ 是 $\mathscr{M}$-$\mathscr{M}$ 可测的。任取 $E \in \mathscr{M}$，则 $E = B \sqcup N$（不交并），其中 $B$ 是 Borel 集，$N$ 是零测集，则 $\Phi^{-1}(E) = \Phi^{-1}(B) \sqcup \Phi^{-1}(N)$。以此我们只需说明 $\Phi^{-1}(N)$ 是零测集。我们的计划是：

- **第一步**，先证明 (ii) 中的积分换元公式对 $f \in \mathcal{L}_+(\mathbb{R}^n, \mathscr{B})$ 成立，即对 Borel-可测函数成立。为此，先证明它对 $\Phi$ 取三类初等变换时成立，再通过它们的复合对一般的同构成立。
- **第二步**，作为推论，我们利用 Lebesgue 测度的正则性完成对 (i) 的证明，再利用 Lebesgue 函数与 Borel 函数相差无几完成 (ii) 的证明。

先来看**第一步**，任意固定 $f \in \mathcal{L}_+(\mathbb{R}^n, \mathscr{B})$，此时积分换元公式两端均有定义。

- $\star$ $A = T_{i\leftrightarrow j}(\lambda)$ 是第二类初等矩阵，$i < j$, $\lambda \in \mathbb{R}$ 时: 注意 $|\det A| = 1$. 只需考虑 $i$ 与 $j$ 相邻的情形，此时

$$
\Phi^* f(x) = f(Ax) = f(\dots, x_j, x_i, \dots)
$$

比较 $\Phi^* f(\cdot)$ 与 $f(\cdot)$，容易看到：对任意固定的 $a$ 和 $b$，两个截口函数

$$
\Phi^* f(\cdot, b, a, \cdot) = f(\cdot, a, b, \cdot)
$$

相等。对两个函数的积分分别应用 Tonelli 定理，先计算这个截口函数在 $\mathbb{R}^{n-2}$ 上的积分，在对 $x_i$ 和 $x_j$ 变量积分，上面的截口的相等意味着我们只需考虑 $n=2$ 的情形，对 $f \in \mathcal{L}_+(\mathbb{R}^2, \mathscr{B})$ 来证明

$$
\int f(x_2, x_1) dm = \int \Phi^* f(x_1, x_2) dm = \int f(x_1, x_2) dm.
$$

为此，仍然注意到 $(\Phi^* f)(a, \cdot) = f(\cdot, a)$。利用 Fubini，对上式左端的积分先积 $x_2$ 再积 $x_1$；对上式左端的积分先积第一个变量再积第二个变量，即验证上式成立。

对于 $i$ 和 $j$ 不相邻的情形，$\Phi$ 可以写成有限多个满足 $j' = i' + 1$ 的第二类初等变换 $T_{i'\leftrightarrow j'}$ 的复合，利用前面的结论即可验证换元公式成立。类似的，对置换变换 $\Phi$，$\int \Phi^* f = \int f$.

- $\star$ $A = T_{i\to j}(\alpha)$ 是第一类初等矩阵，$i \ne j$, $\alpha \in \mathbb{R}$, 时：利用对置换变换的结论，我们总可以假设 $n=2$, $A = T_{1\to 2}(\alpha)$，也就是证明：

$$
\int_{\mathbb{R}^2} f(x_1, x_2 + \alpha x_1) dm = \int_{\mathbb{R}^2} f(x_1, x_2) dm.
$$

对左端的积分应用 Tonelli，先对第二个变量积分，并应用 $\mathbb{R}$ 上 $m_1$ 的平移不变性，得到

$$
\begin{aligned}
\text{上式左端} &= \int_{\mathbb{R}} \left( \int_{\mathbb{R}} f(x_1, x_2 + \lambda x_1) dx_2 \right) dx_1 = \int_{\mathbb{R}} \left( \int_{\mathbb{R}} \tau_{\alpha x_1}(f(x_1, \cdot)) dm_1 \right) dx_1 \\
&= \int_{\mathbb{R}} \left( \int_{\mathbb{R}} f(x_1, \cdot) dm_1 \right) dx_1 = \text{上式右端}.
\end{aligned}
$$

- $\star$ $A = T_i(\lambda)$ 是第三类初等矩阵，$\lambda \in \mathbb{R} \setminus \{0\}$，时：有 $\det A = \lambda$. 注意到

$$
\Phi^* f(x) = f(\dots, \lambda x_i, \dots),
$$

这里 $\lambda x_i$ 在第 $i$ 个位置上。因此，对于固定的 $x_1, \dots, x_{i-1}, x_{i+1}, \dots, x_n$，截口

$$
g(\bullet) := \Phi^* f(x_1, \dots, x_{i-1}, \bullet, x_{i+1}, ; x_n) \quad \text{和} \quad h(\bullet) := f(x_1, \dots, x_{i-1}, \bullet, x_{i+1}, ; x_n)
$$

满足 $g(s) = h(\lambda s)$. 计算 $\Phi^* f$ 的积分，利用 Tonelli 先对第 $i$ 个变量积分，

$$
\begin{aligned}
\int \Phi^* f &= \int_{\mathbb{R}^{n-1}(x_1, \dots, x_{i-1}, x_{i+1}, \dots, x_n)} \left( \int_{\mathbb{R}} g(s) ds \right) dm_{n-1} \\
&= \int_{\mathbb{R}^{n-1}(x_1, \dots, x_{i-1}, x_{i+1}, \dots, x_n)} \left( \int_{\mathbb{R}} h(\lambda s) ds \right) dm_{n-1} \\
&= \int_{\mathbb{R}^{n-1}(x_1, \dots, x_{i-1}, x_{i+1}, \dots, x_n)} |\lambda|^{-1} \left( \int_{\mathbb{R}} h(s) ds \right) dm_{n-1} = |\lambda|^{-1} \int f.
\end{aligned}
$$

这里第三个等号用到了 $\mathbb{R}$ 上的 Lebesgue 测度在伸缩变换下的性质：$(S_\lambda)_* m_1 = |\lambda|^{-1} m_1$ ($(S_\lambda)_* m_1([a,b]) = m_1(S_\lambda^{-1}[a,b]) = m_1(\lambda^{-1}[a,b]) = |\lambda|^{-1} m([a,b])$) 以及积分换元公式

$$
\int_{\mathbb{R}} h(\lambda s) ds = \int_{\mathbb{R}} S_\lambda^* h ds = \int_{\mathbb{R}} h(t) d(S_\lambda)_* m_1 = \frac{1}{|\lambda|} \int_{\mathbb{R}} h(t) dt
$$

这就说明了积分换元公式对第三类初等变换成立。

- $\star$ 一般的，$\Phi: x \to Ax$ 是有限多个初等变换的复合。对 $A$ 做分解(8.2)，也就是，应用上面的结论得到

$$
\int f \circ \Phi(x) dx = \left( \frac{1}{|\lambda_1|} \times \cdots \times \frac{1}{|\lambda_r|} \right) \int f = \frac{1}{|\det A|} \int f.
$$

也就是我们要证明的积分换元公式。

**第二步：** 首先，令 $f = \mathbf{1}_B$, $B \in \mathscr{B}$, 以及线性同构 $\Phi$, 得到（注意，$\Phi$ 可逆且是同胚，故 $\Phi(B) \in \mathscr{B}$）

$$
m(\Phi(B)) = \int \mathbf{1}_{\Phi(B)} = \int \mathbf{1}_{\Phi(B)}(\Phi(x)) |\det A| dx = \int \mathbf{1}_B(x) |\det A| dx = |\det A| m(B).
$$

特别的，如果 $B$ 是 Borel 可测的零测集，则 $m(\Phi(B)) = 0$. **我们可以证明 (i) 了**: 因为如果 $N$ 是 Lebesgue 零测集，则存在 $B \in \mathscr{B}$ 使得 $m(B) = 0$ 且 $N \subset B$. 当然有 $\Phi(N) \subset \Phi(B)$, 因此 $\Phi(N)$ 仍是零测集。根据之前的说明，这就完成了 (i) 的证明。

我们再来看 (ii) 中的一般情形，只需对正、负部分分解便知对 Borel 函数可测的 $f \in \mathcal{L}(\mathbb{R}^n, \mathscr{B})$, $\Phi^* f$ 可积当且仅当 $f$ 可积，并且积分换元公式成立。对一般的 Lebesgue 可测的函数，我们只需应用命题1.69, 并注意到如果 $\tilde{f}$ 是 Borel 可测的并且 $f = \tilde{f}$, $m$-a.e., 则由于 $\Phi$ 是 $\mathscr{B}$-$\mathscr{B}$ 可测的, $\Phi^* \tilde{f} = \tilde{f} \circ \Phi$ 也是 Borel 可测的，并且$m(\Phi(N)) = 0$ 当且仅当 $m(N) = 0$(这是关键！), 因此 $\Phi^* f = \Phi^*(\tilde{f})$, $m$-a.e. 由此即可完成 (ii) 的证明。

---

对于 (iii), 当 $\Phi$ 是同构映射时，对 $E \in \mathscr{M}$, 存在 Borel 集 $B$ 使得 $E = B \sqcup N$ 其中 $N$ 是 Lebesgue 零测集。则 $\Phi(E)$ 也是 $\Phi(B)$ 和 $\Phi(N)$ 的不交并。由于 $\Phi(N)$ 仍是零测集，这由 $m(\Phi(B)) = |\det A| m(B)$ 得到。

最后，在 (iii) 中如果 $\Phi(x) = Ax$ 而 $\det A = 0$. 则存在可逆矩阵 $P$ 使得

$$
PA = \mathrm{diag}(1, \dots, 1, 0, \dots, 0),
$$

其中 1 的个数为 $r = \mathrm{rank}(A)$，不妨假设它严格大于 1（否则平凡）严格小于 $n$. 换句话说，存在同构映射 $\Phi_1$ 使得 $\Phi_1 \circ \Phi = \pi_r$, 而 $\pi_r$ 是投影映射 $(x_r, x_{n-r}) \mapsto (x_r, 0)$. 注意到

$$
\pi_r(\mathbb{R}^n) = \mathbb{R}^r \times \{0\}, \qquad m_{\mathbb{R}^n}(\mathbb{R}^r \times \{0\}) = 0,
$$

我们就证明了 $\Phi(\mathbb{R}^n)$ 是零测集，从而对所有的 $E \in \mathscr{M}$,

$$
m(\Phi(E)) = m(\Phi_1^{-1} \circ \pi_r(E)) = m(\pi_r(E)) = 0 = |\det A| m(E).
$$

命题得证。

---

**注记.** 注意 $\Phi: x \to Ax$ 褪化，即 $\det A = 0$ 时，$\Phi$ 不是 $\mathscr{M}$-$\mathscr{M}$ 的，即便 $f$ 是 Lebesgue 可测的函数，$\Phi^* f$ 未必是!“积分换元”公式当然不成立，因为这根本不是真正的“换元”。

**注记.** 作为推论，我们知 $\mathscr{M}$ 以及 $\mathscr{B}$ 分别在可逆仿射变换下不变; $m$ 对于刚体运动（平移、旋转）以及反射有不变性。

我们现在正式开始积分换元公式的证明。对任意 $x = (x_1, \cdots, x_n) \in \mathbb{R}^n$ 和 $n \times n$ 的矩阵 $A = (A_{ij})$，我们在证明中会用到 $\infty$-范数和相应的算子范数：

$$
\|x\|_\infty := \max_{i\leqslant n} |x_i|, \quad \|A\|_\infty := \max_{i\leqslant n} \Big( \sum_{j=1}^n |A_{ij}| \Big) = \max_{\|x\|_\infty=1} \|Ax\|_\infty.
$$

由于 $\mathbb{R}^n$ 和 $\mathbb{M}_n$ 都是有限维线性空间，范数的选取并不重要，但是对方体 $Q$ 来说，$\|\cdot\|_\infty$ 是自然的，因为它是 $\infty$-范数下的球。作为对比，$\|\cdot\|$ 默认是 2-范数以及（对矩阵来说）对应的算子范数。

积分换元公式的证明. 我们分成五个步骤来完成这一任务[15]：

**第一步，闭方体的体积在 $\Phi$ 下变换的控制[16]**：假定 $Q \subset \Omega_1$ 是一个边长为 $h > 0$ 的闭方体，$d\Phi$ 在此闭方体上连续，我们证明

$$
m(\Phi(Q)) \leqslant \big( \sup_{x\in Q} \|\mathrm{Jac}(\Phi)(x)\|_\infty \big)^n m(Q).
$$

我们对 $\Phi$ 的每个分量用 Lagrange 中值定理。假设 $x^*$ 为 $Q$ 的中心，$x$ 为 $Q$ 中任意一点，那么，对于指标 $i \leqslant n$，我们有

$$
\Phi_i(x) - \Phi_i(x^*) = \sum_{j=1}^n \frac{\partial \Phi_i}{\partial x_j}(\xi_i)(x_j - x_j^*),
$$

其中 $\xi_i$ 为线段 $\overline{xx^*}$ 上的一点（从而，$\xi_i \in Q$）。这样，我们得到

$$
\begin{aligned}
|\Phi_i(x) - \Phi_i(x^*)| &\leqslant \sum_{j\leqslant n} \left| \frac{\partial \Phi_i}{\partial x_j}(\xi_i) \right| |(x_j - x_j^*)| \\
&\leqslant \|x - x^*\|_\infty \max_{\ell\leqslant n} \sum_{j\leqslant n} \left| \frac{\partial \Phi_\ell}{\partial x_j}(\xi_i) \right| \\
&\leqslant \frac{h}{2} \sup_{\xi\in Q} \|\mathrm{Jac}(\Phi)(\xi)\|_\infty.
\end{aligned}
$$

最后一步，我们还用到了 $\|x - x^*\|_\infty \leqslant h/2$。从而，

$$
\|\Phi(x) - \Phi(x^*)\|_\infty = \max_{i\leqslant n} |\Phi_i(x) - \Phi_i(x^*)| \leqslant \frac{h}{2} \sup_{\xi\in Q} \|\mathrm{Jac}(\Phi)(\xi)\|_\infty.
$$

从而，$\Phi(Q)$ 落在以 $\Phi(x^*)$ 为中心以 $\sup_{x\in Q} \|\mathrm{Jac}(\Phi)(x)\|_\infty h$ 为边长的正方体里面，这个方块的体积正是 $\big( \sup_{x\in Q} \|\mathrm{Jac}(\Phi)(x)\|_\infty \big)^n m(Q)$。

**重要结论：** 如果 $N \in \mathscr{B}$ 是零测集, $N \subset Q$, $Q \subset \mathbb{R}^n$ 是闭方体, $d\Phi$ 在 $Q$ 上连续, 则 $\Phi(B)$ 仍是零测集; 特别的, 如果 $\Phi: \Omega_1 \to \Omega_2$ 是开集到开集的 $C^1$-微分同胚, 则 $\Phi$ 是 $\mathscr{M}$-$\mathscr{M}$ 可测的映射.

**证明 $\Phi(N)$ 仍然是零测集.** 由于 $\Phi$ 在闭方体上 $C^1$, $\|\mathrm{Jac}(\Phi)(x)\|_\infty$ 在 $Q$ 上有界, 令 $M = \max_{x\in Q} \|\mathrm{Jac}(\Phi)(x)\|_\infty < \infty$. 对任意的 $\varepsilon > 0$, 由于 $N$ 是零测集, 存在可数多的方体 $\{C_k\}_{k\in\mathbb{N}^*}$ 使得 $N \subset \cup_k C_k$ 并且 $\sum_{k=1}^\infty m(C_k) < M^{-1/n} \varepsilon$. 显然我们可以假设 $C_k \subset Q$ 对所有的 $k$ 成立。注意到 $\Phi(N) \subset \cup_k \Phi(C_k)$, 并且对每个 $k$ 利用第一步的结论, 得到

$$
m(\Phi(C_k)) \leqslant (\max_{x\in Q} \|\mathrm{Jac}(\Phi)(x)\|_\infty)^n m(C_k) = M m(C_k).
$$

对 $k$ 求和得到

$$
m(\Phi(N)) \leqslant \sum_{k=1}^\infty m(\Phi(C_k)) \leqslant M \sum_{k=1}^\infty m(C_k) \leqslant \varepsilon.
$$

令 $\varepsilon \to 0$ 得到 $\Phi(N)$ 是零测集, 作为 $N$ 在微分同胚 $\Phi^{-1}$ 下的逆像, 当然它还是 Borel 集。

**$\Phi$ 的 $\mathscr{M}$-$\mathscr{M}$ 可测性:** 任取 $E \in \mathscr{M}$, 有 $E = B \sqcup N$ 其中 $B \in \mathscr{B}$, $N$ 为 Lebesgue 零测集, 从而 $N \subset N_1$, $N_1$ 为 Borel-零测集。则 $\Phi^{-1}(E) = \Phi^{-1}(B) \sqcup \Phi^{-1}(N)$. 由于 $\Phi$ 连续, $\Phi^{-1}(B) \in \mathscr{B}$, 只需说明 $\Phi^{-1}(N)$ 是零测集, 这又只需说明 $\Phi^{-1}(N_1)$ 是零测集, 而这是上面论证的结论 (对 $\Phi^{-1}$ 使用; 由于开集总可以写成可数多闭方体的并, 因此上面的论证足够)。

**第二步**, 假定 $Q \subset \Omega_1$ 是**闭方体**, 我们来证明如下不等式:

$$
m(\Phi(Q)) \leqslant \int_Q |\mathbf{J}_\Phi(x)| dx
$$

由于 $\Phi$ 是 $C^1$ 的, 以及范数 $\|\cdot\|_\infty$ 作为 $\mathbb{M}_n(\mathbb{R})$ 上的函数是连续的, 所以映射

$$
Q \to \mathbb{R}, \quad x \mapsto \|\mathrm{Jac}(\Phi)(x)\|_\infty
$$

是连续的。根据连续映射在紧集上的一致连续性, 以及 $\mathrm{Jac}(\Phi)$ 的可逆性 ($\Phi$ 是微分同胚), 我们知 $\|\mathrm{Jac}(\Phi)(\cdot)\|_\infty$ 在 $Q$ 上有正的下界, 并且, 对任意给定的 $\varepsilon > 0$, 我们将 $Q$ 分解为有限个足够小的闭的正方体 $Q_i$ 的并集, 其中 $i \leqslant N$, 我们要求 $Q_i$ 的内部两两不交并且对任意的 $i$ 和 $x, x' \in Q_i$, 我们都有

$$
\| \big( \mathrm{Jac}_\Phi(x') \big)^{-1} \cdot \mathrm{Jac}_\Phi(x) \| < (1 + \varepsilon)^{\frac{1}{n}}.
$$

对任意选定的一个小正方体 $Q_i$, 对其中任意的一点 $q_0 \in Q_i$, 映射 $x \mapsto (\mathrm{Jac}_\Phi(q_0))^{-1} \circ \Phi(x)$ 仍然是微分同胚（是一个线性同构与微分同胚的复合），应用第一步的结论：

$$
\begin{aligned}
m \Big( (\mathrm{Jac}_\Phi(q_0))^{-1} (\Phi(Q_i)) \Big) &= m \Big( (\mathrm{Jac}_\Phi(q_0))^{-1} \circ \Phi(Q_i) \Big) \\
&\leqslant \left( \sup_{x\in Q_i} \| \big( (\mathrm{Jac}_\Phi(q_0))^{-1} \circ \mathrm{Jac}_\Phi(x) \big) \| \right)^n m(Q_i) \\
&\leqslant (1 + \varepsilon) m(Q_i).
\end{aligned}
$$

利用仿射变换的积分换元公式, 我们有

$$
\begin{aligned}
m(\Phi(Q_i)) &= m \Big( (\mathrm{Jac}_\Phi(q_0)) \circ (\mathrm{Jac}_\Phi(q_0))^{-1} \circ \Phi(Q_i) \Big) \\
&= |\mathbf{J}_\Phi(q_0)| m \Big( (\mathrm{Jac}_\Phi(q_0))^{-1} \circ \Phi(Q_i) \Big) \\
&\leqslant (1 + \varepsilon) |\mathbf{J}_\Phi(q_0)| m(Q_i).
\end{aligned}
$$

现在允许 $q_0$ 变化, 对上式两边在 $Q_i$ 上对 $q_0$ 积分, 我们得到

$$
m(\Phi(Q_i)) m(Q_i) \leqslant (1 + \varepsilon) m(Q_i) \int_{Q_i} |\mathbf{J}_\Phi(x)| dx,
$$

从而（约掉共同的因子）

$$
m(\Phi(Q_i)) \leqslant (1 + \varepsilon) \int_{Q_i} |\mathbf{J}_\Phi(x)| dx.
$$

另外，这些小正方体 $Q_i$ 内部两两不相交，从而 $\Phi(Q_i)$ 内部两两不相交，并且对任意的 $i$ 和 $j$，$Q_i \cap Q_j$ 和 $\Phi(Q_i \cap Q_j)$ 都是零测集（零测的 Borel 集在 $\mathbb{R}^n$ 到 $\mathbb{R}^n$ 的微分同胚下的像是零测的 Borel 集；实际上这由第一步不难得到，注意利用 $\sigma$-有限性。）下面我们对 $Q_i$ 的指标求和来得到 $Q$ 上的积分：

$$
\begin{aligned}
m(\Phi(Q)) &= \sum_i m(\Phi(Q_i)) \\
&\leqslant \sum_i (1 + \varepsilon) \int_{Q_i} |\mathbf{J}_\Phi(x)| dx \\
&= (1 + \varepsilon) \int_{\bigcup_i Q_i} |\mathbf{J}_\Phi(x)| dx \\
&= (1 + \varepsilon) \int_Q |\mathbf{J}_\Phi(x)| dx.
\end{aligned}
$$

令 $\varepsilon \to 0$，这完成了第二步的证明[17]。

---

**第三步**, $U \subset \Omega_1$ 是开集, 我们证明不等式

$$
m(\Phi(U)) \leqslant \int_U |\mathbf{J}_\Phi(x)| dx.
$$

我们已经证明过每个开集 $U$ 都可以表示成可数个正方体块 $Q_i$ 的并集 $U = \bigcup_{i=1}^\infty Q_i$ 并且这些 $Q_i$ 的内部两两不交（即二进方体分解，见命题1.16）。根据第二步的结论，我们有

$$
\begin{aligned}
m(\Phi(U)) &= \lim_{N\to\infty} m\big( \bigcup_{i\leqslant N} \Phi(Q_i) \big) \\
&\leqslant \lim_{N\to\infty} \sum_{i\leqslant N} m(\Phi(Q_i)) \\
&\leqslant \sum_{i=1}^\infty \int_{Q_i} |\mathbf{J}_\Phi(x)| dx \\
&= \int_U |\mathbf{J}_\Phi(x)| dx.
\end{aligned}
$$

---

**第四步**, $B \subset \Omega_1$ 是 Borel 集, 我们有不等式

$$
m(\Phi(B)) \leqslant \int_B |\mathbf{J}_\Phi(x)| dx.
$$

我们假设 $\int_B |\mathbf{J}_\Phi(x)| dx < \infty$ （否则没有什么可以证明的）。

- 我们先考虑如下情形：

$$
B \subset U \subset \overline{U} \subset \Omega, \; U \text{ 为有界开集}, \; B \text{ 为 } G_\delta \text{ 集}.
$$

特别的，$B = \bigcap_{j=1}^\infty U_j$ 是一列单调递减的开集的极限（即它们的交）。不妨设 $U_1 = U$，从而所有 $\overline{U_j} \subset \overline{U}$ 为紧集。由于 $\mathbf{J}_\Phi(x)$ 在紧集 $\overline{U}$ 内连续（该集合包在 $\Omega_1$ 内），因此有界 $M < \infty$，从而

$$
\int_{\overline{U}} |\mathbf{J}_\Phi(x)| dx = \int_{\Omega_1} \mathbf{1}_{\overline{U}}(x) |\mathbf{J}_\Phi(x)| dx \leqslant M m(\overline{U}) < \infty.
$$

注意到 $U_j \searrow B$（从而 $\Phi(U_j) \searrow \Phi(B)$），利用控制收敛定理（取控制函数为 $\mathbf{1}_{\overline{U}}|\mathbf{J}_\Phi(x)|$，上式说明它属于 $\mathcal{L}^1(\Omega)$）以及 Lebesgue 测度的上连续性，得到

$$
m(\Phi(B)) = \lim_{j\to\infty} m(\Phi(U_j)) \leqslant \limsup_{j\to\infty} \int_{U_j} |\mathbf{J}_\Phi(x)| dx = \lim_{j\to\infty} \int_\Omega \mathbf{1}_{U_j}(x) |\mathbf{J}_\Phi(x)| dx = \int_B |\mathbf{J}_\Phi(x)| dx.
$$

- 接下来考虑 $B$ 为 $\Omega_1$ 中的 $G_\delta$ 集的情形。对每个 $k \in \mathbb{N}^*$，令

$$
\Omega_{(k)} = (-k, k)^n \cap \{ x \in \Omega : d(x, \Omega_1^\complement) > 1/k \}.
$$

注意到 $\Omega_{(k)}$ 是开集，$\Omega_{(k)} \subset \Omega_1$，随 $k$ 单调递增，并且 $\Omega_{(k)} \nearrow \Omega_1$. 则对每个 $k$, $B \cap \Omega_{(k)}$ 是 $\Omega_1$ 中的 Borel-可测集，并且包含在 $\Omega_{(k)}$ 这个有界开集中，且 $\Omega_{(k)}$ 的闭包包在 $\Omega_1$ 中。因此前一种情形成立，从而

$$
m(\Phi(B \cap \Omega_{(k)})) \leqslant \int_{B \cap \Omega_{(k)}} |\mathbf{J}_\Phi(x)| dx.
$$

令 $k \to \infty$，注意到 $\Phi(B \cap \Omega_k) \nearrow \Phi(B)$, $B \cap \Omega_k \nearrow B$，利用 MCT 得到

$$
m(\Phi(B)) \leqslant \int_B |\mathbf{J}_\Phi(x)| dx.
$$

- 对一般的 Borel-可测的 $B \subset \Omega$，存在它的等测包 $B'$ 为 $G_\delta$ 集，满足 $B \subset B'$, $E := B' \setminus B$ 为 (Borel-) 零测集。则一方面由测度的可加性得到

$$
m(\Phi(B')) = m(\Phi(B)) + m(\Phi(E)) = m(\Phi(B)).
$$

另一方面对 $B'$ 有

$$
m(\Phi(B')) = \int_{B \cup E} |\mathbf{J}_\Phi(x)| dx = \int_B |\mathbf{J}_\Phi(x)| dx
$$

完成该步证明（“零测集上的积分被忽略”）。

---

**第五步**, 对 $\Omega_2$ 上定义的非负的 **Borel**-可测函数 $f$ 或者 Borel-可测的可积函数 $f$，我们证明

$$
\int_{\Omega_2} f(y) dy = \int_{\Omega_1} (f \circ \Phi)(x) |\mathbf{J}_\Phi(x)| dx.
$$

我们首先来证明不等式：

$$
\int_{\Omega_2} f(y) dy \leqslant \int_{\Omega_1} (f \circ \Phi)(x) |\mathbf{J}_\Phi(x)| dx.
$$

又是**典型方法**（注意，该步中定义域中的 $\mathbb{R}^n$ 上的开集均配备 Borel 可测结构）：根据第四步，上面的不等式对示性函数 $f = \mathbf{1}_B$ 成立，其中 $B$ 是 Borel-集。所以，根据积分的线性，上述不等式对正的简单函数也成立。另外，我们可以取单调上升的非负简单函数序列 $\{f_i\}_{i\geqslant 1}$ 使得该函数列逐点地收敛到 $f$，从而，利用 Beppo Levi 定理，我们就有

$$
\begin{aligned}
\int_{\Omega_2} f(y) dy &= \lim_{i\to\infty} \int_{\Omega_2} f_i(y) dy \\
&\leqslant \lim_{i\to\infty} \int_{\Omega_1} (f_i \circ \Phi)(x) |\mathbf{J}_\Phi(x)| dx \\
&= \int_{\Omega_1} (f \circ \Phi)(x) |\mathbf{J}_\Phi(x)| dx.
\end{aligned}
$$

我们现在说明上面的不等号实际上是等号。此时，要用到 $\Phi$ 有逆：对 $\Psi = \Phi^{-1}$ 同样成立上述不等式。所以，

$$
\begin{aligned}
\int_{\Omega_1} (f \circ \Phi)(x) |\mathbf{J}_\Phi(x)| dx &\leqslant \int_{\Omega_2} (f \circ \Phi \circ \Psi)(y) |\mathbf{J}_\Phi(\Psi(y))| |\mathbf{J}_\Psi(y)| dy \\
&= \int_{\Omega_2} f(y) dy.
\end{aligned}
$$

这里得到最后一步的等式时我们用到了 $|\mathbf{J}_\Phi(\Psi(y))| |\mathbf{J}_\Psi(y)| = 1$，根据链式法则，这是明显的。

最后，对于一般 Borel-可测的可积函数积分换元公式也成立。我们只需要把函数拆为正、负部，以及（对取复数值的函数）实、虚部的和，利用线性即可。

---

**第六步**, 我们证明结论对 Lebesgue 可测的非负函数 $f$，或者 Lebesgue 可测的可积函数 $f$，也成立。

注意，$f \circ \Phi$ 的 Lebesgue 可测性在第二步已经说明过（主要用到 $\Phi$ 是 $\mathscr{M}$-$\mathscr{M}$ 可测的，而这主要是因为第一步的结论）。证明的方法与引理中的操作完全相同，只需利用引理1.69，找到一个与 $f$ 几乎处处相同的 Borel 可测的函数 $\tilde{f}$，然后利用上面的结论即可。具体的，对 $f \in \mathcal{L}^1(\mathscr{M})$，存在 Borel 可测的 $\mathcal{L}^1$ 函数，和 Borel 零测集 $N \subset \Omega_2$ 使得 $f = \tilde{f}$ 在 $N^\complement$ 上成立。注意到 $\tilde{N} = \Phi^{-1}(N)$ 仍是零测集，而对 $x \not\in \tilde{N}$, $\Phi(x) \not\in N$，从而

$$
\tilde{f}(\Phi(x)) |\mathbf{J}_\Phi(x)| = f(\Phi(x)) |\mathbf{J}_\Phi(x)|,
$$

也就是说 $\tilde{f} \circ \Phi |\mathbf{J}_\Phi| = f \circ \Phi |\mathbf{J}_\Phi|$ 在 $\Omega_1$ 上几乎处处成立，从而

$$
\int_{\Omega_2} f(y) dy = \int_{\Omega_2} \tilde{f} dy = \int_{\Omega_1} \tilde{f} \circ \Phi |\mathbf{J}_\Phi| dx = \int_{\Omega_1} f \circ \Phi |\mathbf{J}_\Phi(x)| dx.
$$

积分换元公式得证。

---

**注记.** 我们将积分换元公式(8.1)与一元 Riemann 积分情形的换元公式做一下比较。后者叙述是：
如果 $\varphi: I = [a,b] \to J$ 是 $C^1$ 微分同胚，则对 $f \in \mathcal{R}(J)$，有

$$
\int_a^b f \circ \varphi(x) \varphi'(x) dx = \int_{\varphi(a)}^{\varphi(b)} f(y) dy.
$$

看起来，这与(8.1)似乎差了一些。但实际上完全相同，因为 $J$ 这个区间依赖 $\varphi$ 的单调性：

$$
J =
\begin{cases}
[\varphi(a), \varphi(b)], & \text{如果 } \varphi'>0, \\
[\varphi(b), \varphi(a)], & \text{如果 } \varphi'<0.
\end{cases}
$$

对第二种情形，一元 Riemann 积分的惯例是 $\int_d^c$ 理解为 $-\int_c^d$，如果 $c < d$. 因此 1 维换元公式实际仍然是

$$
\int_I f \circ \varphi(x) |\varphi'(x)| dx = \int_J f(y) dy.
$$

* 实际上，我们在第一学期解释过，1 维 Riemann 积分中的记号 $\int_{[a,b]}$ 和 $\int_a^b$ 也可以被认为是两个有不同含义的积分。前者自然是 Riemann 积分值本身，它在高维的推广就是我们所讲的积分。后者可以认为强调了 $I = [a,b]$ 这个集合对象的“参数化”，$t \mapsto t$，从而规定了**方向**。当调换 $a$ 与 $b$ 的位置时，取向相反，积分的数值相反。我们在接下来要讲的**多元微积分**[18]中将体会到这个概念在高维的推广。
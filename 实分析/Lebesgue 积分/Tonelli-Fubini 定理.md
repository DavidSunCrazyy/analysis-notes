**定理 1.65 (Fubini-Tonelli 定理).** 设 $(\Omega_i, \mathscr{F}_i, \mu_i)$, $i = 1,2$, 是两个 $\sigma$-有限的测度空间，则乘积测度空间 $(\Omega, \mathscr{F}, \mu) := (\Omega_1 \times \Omega_2, \mathscr{F}_1 \otimes \mathscr{F}_2, \mu_1 \otimes \mu_2)$ 也是 $\sigma$-有限的，并且：

**(Tonelli)** 如果 $f \in \mathcal{L}_+(\Omega) = \mathcal{L}(\Omega; [0, \infty])$, 则

$(a)$ 对任意的 $x \in \Omega_1$, 截口 $f(x,\cdot) \in \mathcal{L}_+(\Omega_2)$, 函数 $g(x) := \int f(x,\cdot) d\mu_2$ 属于 $\mathcal{L}_+(\Omega_1)$ (特别的，它们分别都是相应的可测函数);

$(b)$ 类似的，对任意的 $y \in \Omega_2$, 截口 $f(\cdot,y) \in \mathcal{L}_+(\Omega_1)$, 函数 $h(y) := \int f(\cdot,y) d\mu_1$ 属于 $\mathcal{L}_+(\Omega_2)$;

$(c)$ 并且

$$
\int_{\Omega} f d\mu = \int_{\Omega_1} g(x) d\mu_1 = \int_{\Omega_2} h(y) d\mu_2
$$
$$
= \int_{\Omega_1} \left( \int f(x,\cdot) d\mu_2 \right) d\mu_1 = \int_{\Omega_2} \left( \int f(\cdot,y) d\mu_1 \right) d\mu_2. \tag{7.1}
$$

(注意，第二行仅是第一行的复述。)

**(Fubini)** 如果 $f \in \mathcal{L}^1(\Omega)$, 则：

$(a)$ 对任意的 $x \in \Omega_1$, 截口 $f(x,\cdot) \in \mathcal{L}(\Omega_2; \overline{\mathbb{R}})$; 对 $\mu_1$-a.e. 的 $x \in \Omega_1$, $f(x,\cdot) \in \mathcal{L}^1(\Omega_2, \mu_2)$, 因此函数 $g(x) := \int f(x,\cdot) d\mu_2$ 几乎处处有定义，并且（在一个零测集上赋值后，例如赋值 $0$）$g \in L^1(\Omega_1, \mu_1)$. (我们用 $L^1$ 强调 $g$ 之定义右端的积分仅对几乎处处的 $x$ 有意义.)

$(b)$ 类似的，对所有的 $y \in \Omega_2$, 截口 $f(\cdot,y) \in \mathcal{L}(\Omega_1; \overline{\mathbb{R}})$, 对 $\mu_2$-a.e. 的 $y$, $f(\cdot,y) \in \mathcal{L}^1(\Omega_1, \mu_1)$, 并且几乎处处定义的 $h(y) := \int f(\cdot,y) d\mu_1$ 属于 $L^1(\Omega_2, \mu_2)$.

$(c)$ 最重要的，(7.1) 成立。

**注记.** 在熟悉了定理的内容后，为了避免写大括号，我们可以把等式(7.1)写成

$$
\int_{\Omega} f(x,y) d(\mu_1 \otimes \mu_2) = \int_{\Omega_1} \int_{\Omega_2} f(x,y) d\mu_2(y) d\mu_1(x) = \int_{\Omega_2} \int_{\Omega_1} f(x,y) d\mu_1(x) d\mu_2(y).
$$

或者把 $d\mu_i$ 紧挨着写在相应的积分号内；另外，这里 $d\mu_i$ 后的括号以及变量是为了强调这个测度对应哪个变量所在的空间。

*Fubini-Tonelli* 所说的事情相当于，对乘积测度空间上的非负可测函数，以及其上的可积函数，在计算积分时我们可以依次对每个分量（即对函数在其他分量的截口函数）积分，从而将乘积空间上的积分化为累次积分；并且可以交换积分的顺序。有时候，特定的顺序会大大简化积分的运算。值得强调的还有：

- 分量空间上的测度的 $\sigma$-有限性是必要的。
- $f$ 的非负或可积性也是必要的；否则，(7.1)中两个累次积分可能都有意义，但是两个累次积分的计算结果和 $f$ 的积分可以不相等。
- 在使用 *Fubini-Tonelli* 时，经常是这样的顺序：给定一个并不是非负的可测函数 $f$，我们想判断 $f$ 是否可积（从而使用 *Fubini*）。为此，**先考虑 $|f|$**，并计算 $\int_{\Omega} |f|$，这时总可以直接使用 *Tonelli*，利用方便的积分顺序计算 $\|f\|_{L^1}$。**如果结果有限从而 $f \in L^1$**，则可以使用 *Fubini*，并选用合适的积分顺序计算 $\int_{\Omega} f$。

我们将用证明关于 $f$ 的积分的典型方法来证明 Fubini-Tonelli 定理。第一步就需要考虑当 $f$ 取简单函数的情形，而这又归结为 $f$ 是 $\mathscr{F}_1 \otimes \mathscr{F}_2$ 上的指示函数的情形。此时，Tonelli 所说的事情叙述为:

**引理 1.66.** 假设 $(\Omega_i, \mathscr{F}_i, \mu_i)$, $i = 1,2$, 是 $\sigma$-有限的测度空间，则对任意的 $E \in \mathscr{F}_1 \otimes \mathscr{F}_2$, 都有

$(a)$ $x \mapsto \mu_2(E_x) \in \mathcal{L}_+(\Omega_1)$;

$(b)$ $y \mapsto \mu_1(E^y) \in \mathcal{L}_+(\Omega_2)$;

$(c)$ $E, E_x$ 和 $E^y$ 的测度满足

$$
\mu_1 \otimes \mu_2(E) = \int_{\Omega_1} \mu_2(E_x) d\mu_1(x) = \int_{\Omega_2} \mu_1(E^y) d\mu_2(y). \tag{7.2}
$$

---

**注记.** 引理中的(7.2)只是定理中的(7.1)的一个特例，其实是说，Tonelli 定理对 $f = \mathbf{1}_E$，其中 $E \in \mathscr{F}_1 \otimes \mathscr{F}_2$ 成立。确实，利用前面关于 $\mathscr{F}_1 \otimes \mathscr{F}_2$ 上可测集的截口可测，以及可测函数的截口可测，我们得到：$E_x \in \mathscr{F}_2$ 对所有 $x$ 成立，$E^y \in \mathscr{F}_1$ 对所有 $y$ 成立。并且

$$
f(x,\cdot) = \mathbf{1}_E(x,\cdot) = \mathbf{1}_{E_x}(\cdot), \quad f(\cdot,y) = \mathbf{1}_E(\cdot,y) = \mathbf{1}_{E^y}(\cdot), \quad \forall x \in \Omega_1, \forall y \in \Omega_2.
$$

(上式中等号的验证，以第一个为例：固定 $x \in \Omega_1$, $\mathbf{1}_E(x,y) = 1$ 当且仅当 $(x,y) \in E$, 当且仅当 $y \in E_x$, 当且仅当 $\mathbf{1}_{E_x}(y) = 1$.)

因此，$(a)$ 就是说：$x \mapsto \int_{\Omega_2} f(x,\cdot) d\mu_2$ 属于 $\mathcal{L}_+(\Omega_1; \overline{\mathbb{R}})$ (注意，$f(x,\cdot) \in \mathcal{L}_+(\Omega_2, \mathscr{F}_2)$ 等价于 $E_x \in \mathscr{F}_2$ 是前面已经证明的结论；因此 $(a)$ 确实是 $f = \mathbf{1}_E$ 时 Tonelli 中的 $(a)$)；类似的 $(b)$ 是说：$y \mapsto \int_{\Omega_1} f(\cdot,y) d\mu_1$ 属于 $\mathcal{L}_+(\Omega_2; \overline{\mathbb{R}})$。最后，$(c)$ 是说

$$
\int_{\Omega_1 \times \Omega_2} \mathbf{1}_E = \int_{\Omega_1} \int_{\Omega_2} \mathbf{1}_{E_x}(y) d\mu_2(y) d\mu_1(x) = \int_{\Omega_2} \int_{\Omega_1} \mathbf{1}_{E^y}(x) d\mu_1(x) d\mu_2(y), \tag{7.3}
$$

换句话说，引理即：*Tonelli 对指示函数 $\mathbf{1}_E, E \in \mathscr{F}_1 \otimes \mathscr{F}_2$ 成立。*

---

**引理 1.66 的证明.** 首先，在 $\mu_1, \mu_2$ 都是有限测度空间的假设下证明结论。

我们采用**典型方法**，定义

$$
\mathscr{G} = \{ E \in \mathscr{F}_1 \otimes \mathscr{F}_2 : (a)(b)(c) \text{ 对 } E \text{ 成立} \}.
$$

我们只需验证：(1)$\mathscr{G}$ 包含可测矩形集合系 $\mathscr{E}$ (后者生成 $\mathscr{F}_1 \otimes \mathscr{F}_2$); (2)$\mathscr{G}$ 包含 $\mathscr{E}$ 生成的环 $r(\mathscr{E})$ (容易验证，这个环实际上还是一个代数); (3)$\mathscr{G}$ 是一个单调类。有了这些结论之后，由于 $r(\mathscr{E})$ 是一个代数，$\mathscr{G}$ 是一个单调类，利用命题 1.63，得到

$$
\mathscr{F}_1 \otimes \mathscr{F}_2 = \sigma(\mathscr{E}) \subset \mathscr{G}.
$$

因此 $\mathscr{G} = \mathscr{F}_1 \otimes \mathscr{F}_2$. 从而，性质(7.1)对所有 $E \in \mathscr{F}_1 \otimes \mathscr{F}_2$ 成立。

- $\mathscr{G}$ 包含可测矩形集合系 $\mathscr{E}$. 这很简单，因为当 $E = A \times B$ 为可测矩形时，直接验证

$$
(\mathbf{1}_E)_x(y) = \mathbf{1}_{E_x}(y) =
\begin{cases}
\mathbf{1}_B(y), & \text{若 } x \in A, \\
0, & \text{若 } x \notin A;
\end{cases}
$$

由此得到，$x \mapsto \mu_2(E_x) = \mathbf{1}_A(x) \mu_2(B)$, 这是一个 $\Omega_1$ 上的简单函数，特别的属于 $\mathcal{L}_+(\Omega_1)$, 故 (a) 成立。类似的，(b) 成立。最后

$$
\int_{\Omega_1} \mu_2(E_x) d\mu_1 = \mu_2(B) \int_{\Omega_1} \mathbf{1}_A d\mu_1, \quad \int_{\Omega_2} \mu_1(E^y) d\mu_2 = \mu_1(A) \int_{\Omega_1} \mathbf{1}_B d\mu_2,
$$

两个计算结果都是 $\mu_1(A)\mu_2(B)$, 也就是 $\int_{\Omega_1 \times \Omega_2} \mathbf{1}_E$. 因此(7.2)中所有等号成立，也就是 (c) 成立。这就验证了 $\mathscr{E} \subset \mathscr{G}$. (注意没有用到 $\mu_i$ 的有限性。)

- 我们证明 $\mathscr{G} \supset r(\mathscr{E})$. 由上一步以及半环生成的环的性质，我们只需验证$\mathscr{G}$ 对有限多的不交并封闭。利用集合和函数截口的性质（见前面相关的几个练习），以及等价刻画(7.3)，这实际上只是 $\mathcal{SP}_+(\Omega_1 \times \Omega_2; \overline{\mathbb{R}})$ 关于非负线性组合的封闭性，以及其上的积分的（关于非负系数组合）的线性性质。具体的，设 $E = \sqcup_{j=1}^{M} E_j \in r(\mathscr{E})$ (半环生成的环中的元素是半环中元素的有限不交并)，其中 $E_j = F_j \times G_j \in \mathscr{E}$. 则容易验证（由于是不交并）

$$
f = \mathbf{1}_E = \sum_{j=1}^{M} \mathbf{1}_{E_j} = \sum_{j=1}^{M} \mathbf{1}_{F_j \times G_j},
$$

满足

$$
f(x,\cdot) = \sum_{j=1}^{M} (\mathbf{1}_{E_j})(x,\cdot) = \sum_{j=1}^{M} \mathbf{1}_{F_j}(x) \mathbf{1}_{G_j}(y),
$$

$$
\int_{\Omega_2} f(x,\cdot) \, d\mu_2 = \sum_{j=1}^{M} \int_{\Omega_2} (\mathbf{1}_{E_j})(x,\cdot) \, d\mu_2 = \sum_{j=1}^{M} \mu_2(E_j)
$$

因此 (a) 对 $E$ 成立；类似的，(b) 对 $E$ 成立；(c) 的验证也很容易。从而 $r(\mathscr{E}) \subset \mathscr{G}$.

注意，对可测矩形半环 $\mathscr{E}$, 它生成的环 $r(\mathscr{E})$ 还是一个代数（这主要是因为 $\Omega_1 \times \Omega_2 \in \mathscr{E}$）。(这里仍未用到测度的有限性。)

- 我们证明 $\mathscr{G}$ 是一个单调类. 这又分为两部分。

    * $\mathscr{G}$ 对单调递增序列的极限封闭。如果 $\{E_n\}_n \subset \mathscr{G}$ 单调递增到 $E \in \mathscr{F}_1 \otimes \mathscr{F}_2$, 容易得到 $\{(E_n)_x\}_n \subset \mathscr{F}_2$ 单调递增到 $E_x$, 对所有的 $x \in \Omega_1$ 成立。类似的，对所有的 $y \in \Omega_2$, 有 $\{(E_n)^y\}_n \subset \mathscr{F}_1$ 单调递增到 $E^y$. 令 $g_n(x) := \mu_2((E_n)_x)$, $h_n(y) := \mu_1((E_n)^y)$. 根据 $\{E_n\}_n \subset \mathscr{G}$ 得到

    $$
    g_n \in \mathcal{L}_+(\Omega_1; \overline{\mathbb{R}}), \, h_n \in \mathcal{L}_+(\Omega_2; \overline{\mathbb{R}}), \, \mu_1 \otimes \mu_2(E_n) = \int_{\Omega_1} g_n \, d\mu_1 = \int_{\Omega_2} h_n \, d\mu_2. \tag{7.4}
    $$

    根据 $\mu_2$ 的下连续性，得到 $g_n(x) \uparrow g(x) = \mu_2(E_x)$ 对所有的 $x \in \Omega_1$ 成立；类似的，$h_n(y) \uparrow \mu_1(E^y)$ 对所有的 $y \in \Omega_2$ 成立。利用可测函数极限的可测性得到 (a)(b) 对 $E$ 成立，利用 MCT （注意到 $0 \le g_n \le g_{n+1}$）以及 $\mu_1 \otimes \mu_2$ 的下连续性得到

    $$
    \mu_1 \otimes \mu_2(E) = \int_{\Omega_1} \mu_2(E_x) d\mu_1 = \int_{\Omega_2} \mu_1(E^y) d\mu_2.
    $$

    也就是 (c) 对 $E$ 成立。完成该部分验证。（注意仍然没有用到测度的有限性。）

    * $\mathscr{G}$ 对单调递减序列的极限封闭。对相应的单调递减列 $\{E_n\} \subset \mathscr{G}$，仍然采用上面对的记号定义 $(E_n)_x, (E_n)^y, g_n, h_n$, 仍然得到(7.4). 仍然有 $(E_n)_x$ 递减到 $E_x$ 和 $(E_n)^y$ 递减到 $E^y$ 对所有的 $x \in \Omega_1$ 和 $y \in \Omega_2$ 成立。由于 $\mu_1, \mu_2$ 有限，利用 $\mu_2$ 的上连续性，得到 $g_n(x) \downarrow g(x) = \mu_2(E_x)$ 对所有的 $x \in \Omega_1$ 成立；类似的，$h_n(y) \downarrow \mu_1(E^y)$ 对所有的 $y \in \Omega_2$ 成立。利用可测函数极限的可测性得到 (a)(b) 对 $E$ 成立，利用 DCT (注意到 $g_{n+1} \le g_n$ 以及 $|g_n| \le \mu(\Omega_2)$，而右端属于 $\mathcal{L}^1(\Omega_1)$) 以及 $\mu_1 \otimes \mu_2$ 的上连续性得到

    $$
    \mu_1 \otimes \mu_2(E) = \int_{\Omega_1} \mu_2(E_x) d\mu_1 = \int_{\Omega_2} \mu_1(E^y) d\mu_2.
    $$

    也就是 (c) 对 $E$ 成立。完成该部分验证。（注意此处用到了测度的有限性。）

最后，在 $\mu_i$ 都是 $\sigma$-有限的假设下完成证明。

此时，我们可以找到（递增序列）$\{F_n = A_n \times B_n\}_n$ 均为有限的可测矩形，使得 $\Omega_1 \times \Omega_2 = \cup_n F_n$. 不难看出，对于任意的 $E \in \mathscr{F}_1 \otimes \mathscr{F}_2$, 有: $\forall x \in \Omega_1$ 和 $y \in \Omega_2$, 利用关于截口的练习，得到

$$
E \cap F_n \nearrow E, \, (E \cap F_n)_x = (A_n)_x \cap (E_x \cap B_n) \nearrow E_x, \, (E \cap F_n)^y = (B_n)^y \cap (E^y \cap A_n) \nearrow E^y.
$$

用指示函数写出来是

$$
(\mathbf{1}_{E \cap F_n})_x(y) = \mathbf{1}_{A_n}(x) \mathbf{1}_{E_x \cap B_n}(y) \nearrow \mathbf{1}_{E_x}(y), \quad (\mathbf{1}_{E \cap F_n})^y(x) = \mathbf{1}_{B_n}(y) \mathbf{1}_{E^y \cap A_n}(x) \nearrow \mathbf{1}_{E^y}(x)
$$

不难验证，将乘积测度空间 $\Omega_1 \times \Omega_2$ 限制在 $F_n$ 上，实际上是 $\Omega_1$ 限制在 $A_n$ 上和 $\Omega_2$ 限制在 $B_n$ 上得到的测度空间的乘积空间，特别的这是两个有限测度空间的乘积。对其上的可测集 $E \cap F_n$ 利用前面的结论，得到

$$
g_n: x \mapsto \mu_2[(E \cap F_n)_x] = \mathbf{1}_{A_n}(x) \mu_2(E_x \cap B_n), \quad h_n: y \mapsto \mu_1[(E \cap F_n)^y] = \mathbf{1}_{B_n}(y) \mu_1(E^y \cap A_n),
$$

$g_n$ 和 $h_n$ 分别是 $\mathscr{F}_1$- 和 $\mathscr{F}_2$-可测的，并且

$$
\mu_1 \otimes \mu_2(E \cap F_n) = \int_{\Omega_2} \mathbf{1}_{A_n}(x) \mu_2(E_x \cap B_n) \, d\mu_1 = \int_{\Omega_1} \mathbf{1}_{B_n}(x) \mu_1(E^y \cap A_n) \, d\mu_2.
$$

令 $n \to \infty$，得到 $g(x) := \lim_{n \to \infty} g_n(x) = \mu_2(E_x)$ 和 $h(y) := \lim_{n \to \infty} h_n(y) = \mu_1(E^y)$ 分别是可测的；利用 MCT 和 $\mu_1 \otimes \mu_2$ 的下连续性，还有

$$
\mu_1 \otimes \mu_2(E) = \int_{\Omega_1} \mu_2(E_x) \, d\mu_1 = \int_{\Omega_2} \mu_1(E^y) \, d\mu_2.
$$

这就证明了 $E$ 有性质 (a)(b)(c)，从而这些性质对任意的 $E \in \mathscr{F}_1 \otimes \mathscr{F}_2$ 成立。$\square$

**定理 1.65(i)**，即 Tonelli 定理，的证明. 我们使用关于函数类的**典型方法**。

- 引理说明 Tonelli 在当 $f$ 为指示函数 $\mathbf{1}_E$ 时，$E \in \mathscr{F}_1 \otimes \mathscr{F}_2$, 成立。
- 利用非负可测函数的非负线性组合可测，以及非负可测函数的非负线性组合的积分的线性，容易得到 Tonelli 对非负简单函数成立（我们甚至可以只考虑取非负实值的简单函数）。
- 对于一般的非负可测函数，它总可以写成取实值的单调递增的简单函数列的逐点极限 $f = \lim_{n \to \infty} f_n$. 利用逐点收敛的函数序列的截口的性质（见前面练习），对每个 $x \in \Omega_1$, $f_x(y) = \lim_{n \to \infty} (f_n)_x(y)$ 成立，对每个 $y \in \Omega_2$, $f_y = \lim_{n \to \infty} (f_n)_y$. 根据上一步，

$$
g_n(x) := \int_{\Omega_2} (f_n)_x(\cdot) \, d\mu_2 \in \mathcal{L}_+(\Omega_1), \quad h_n(y) := \int_{\Omega_1} (f_n)^y(\cdot) \, d\mu_1 \in \mathcal{L}_+(\Omega_2),
$$

$$
\int_{\Omega_1 \times \Omega_2} f_n \, d\mu_1 \otimes \mu_2 = \int_{\Omega_1} g_n \, d\mu_1 = \int_{\Omega_2} h_n \, d\mu_2.
$$

令 $n \to \infty$, 利用可测函数的极限可测以及 MCT, 得到

$$
\lim_{n \to \infty} g_n(x) = \int_{\Omega_2} f_x(\cdot) \, d\mu_2 =: g(x) \in \mathcal{L}_+(\Omega_1),
$$

$$
\lim_{n \to \infty} h_n(y) = \int_{\Omega_1} f^y(\cdot) \, d\mu_1 =: h(y) \in \mathcal{L}_+(\Omega_2),
$$

$$
\int_{\Omega_1 \times \Omega_2} f \, d\mu_1 \otimes \mu_2 = \int_{\Omega_1} g \, d\mu_1 = \int_{\Omega_2} h \, d\mu_2.
$$

换句话说，Tonelli 对非负可测函数成立。

综上，Tonelli 定理成立。$\square$

---

**定理 1.65-(ii)**，即 Fubini 定理，的证明. 设 $f \in \mathcal{L}^1(\Omega, \mathscr{F}_1 \otimes \mathscr{F}_2; \overline{\mathbb{R}})$, 则其正、负部 $f_+, f_-$ 分别是非负可测函数，并且

$$
\int f_\pm d\mu_1 \otimes \mu_2 < \infty.
$$

对 $f_+$ 和 $f_-$ 分别应用 Tonelli 定理得到, 对所有的 $x \in \Omega_1$, $g_+(x) := \int_{\Omega_2} (f_+)_x(\cdot) \, d\mu_2$ 是非负可测函数，以及 $g_-(x) := \int_{\Omega_2} (f_-)_x(\cdot) \, d\mu_2$ 是非负可测函数; 同理, $h_+(y) := \int_{\Omega_1} (f_+)^y(\cdot) \, d\mu_1$ 属于 $\mathcal{L}_+(\Omega_2)$, $h_-(y) := \int_{\Omega_1} (f_-)^y(\cdot) \, d\mu_1$ 属于 $\mathcal{L}_+(\Omega_2)$. 并且

$$
\int_{\Omega_1 \times \Omega_2} f_\pm(x,y) \, d\mu_1 \otimes \mu_2 = \int_{\Omega_1} g_\pm(x) \, d\mu_1 = \int_{\Omega_2} h_\pm(y) \, d\mu_2. \tag{7.5}
$$

由此得到 $g_\pm \in \mathcal{L}^1(\Omega_1)$, 以及 $h_\pm \in \mathcal{L}^1(\Omega_2)$. 因此 $g_\pm(x) < \infty$ 对 $\mu_1$-a.s. 的 $x \in \Omega_1$ 成立; 类似的, $h_\pm(y) < \infty$ 对 $\mu_2$-a.s. 的 $y \in \Omega_2$ 成立。考虑集合

$$
N_1 := \{g_+ = \infty\} \cup \{g_- = \infty\}; \quad N_2 := \{h_+ = \infty\} \cup \{h_- = \infty\}.
$$

则 $N_1$ 和 $N_2$ 分别是 $\mathscr{F}_1$ 和 $\mathscr{F}_2$ 中的零测集。在 $N_1^c = \Omega_1 \setminus N_1$ 上，我们来说明

$$
g(x) := \int_{\Omega_2} f_x(\cdot) \, d\mu_2 = \int_{\Omega_2} (f_+)_x(y) - (f_-)_x(y) \, d\mu_2 = g_+(x) - g_-(x), \quad \forall x \in N_1^c.
$$

这是因为对所有的 $x \in \Omega_1$，总有 $f_x(\cdot) = (f_+)_x(\cdot) - (f_-)_x(\cdot)$ (这是因为正部和负部不为零的部分不交，作为 $\overline{\mathbb{R}}$ 中的等式此式总成立)。故上式意味着

$$
g(x) = \int_{\Omega_2} f_x(\cdot) \, d\mu_2,
$$

对 $x \in N_1^c$ 是良好定义的, 并且在 $\mathbb{R}$ 中取值。注意在 $\{g_+ = \infty\} \cap \{g_- = \infty\} \subset N_1$ 上，这不是良好定义的函数（因为这是 $\infty - \infty$）。我们可以认为 $g(x) = \int_{\Omega_2} f(x,\cdot) \, d\mu_2$ 定义了 $L^1(\Omega_1, \mathscr{F}_1; \overline{\mathbb{R}})$ 中的一个“函数”（很容易给出它的一个在 $\mathcal{L}^1(\Omega_1, \mathscr{F}_1; \mathbb{R})$ 中的代表元，例如在 $N_1$ 上为其赋零值。），且“等于”$g_+ - g_-$. 类似的，$h: y \mapsto \int_{\Omega_1} f(\cdot,y) \, d\mu_2$ 属于 $L^1(\Omega_2)$，且“等于”$h_+ - h_-$. 由(7.5)得到

$$
\int_{\Omega_1 \times \Omega_2} f = \int_{\Omega_1} g = \int_{\Omega_2} h.
$$

Fubini 定理得证。$\square$

---

一个值得强调的事情是：即便 $(\Omega_i, \mathscr{F}_i, \mu_i)$ 都是完备的测度空间，$i = 1,2$, 乘积空间 $(\Omega_1 \times \Omega_2, \mathscr{F}_1 \otimes \mathscr{F}_2, \mu_1 \otimes \mu_2)$ 一般不是完备的。例如下面的例子。

**例子.** 对 $i = 1,2$, 令 $\Omega_i = \mathbb{R}$, $\mathscr{F}_i$ 为 Lebesgue $\sigma$-代数 $\mathscr{M}(\mathbb{R})$, $\mu_i$ 为 Lebesgue 测度 $m_{\mathbb{R}}$。它们都是完备的测度空间。我们知道，$\mathscr{M}(\mathbb{R})$ 是 $\mathscr{P}(\mathbb{R})$ 的真子集，特别的，对任意的正测度集 $B$, 存在 Lebesgue-不可测集 $F \in \mathscr{P}(\mathbb{R}) \setminus \mathscr{F}_2$, 且 $F \subset B$. 任取非空的零测集 $A \in \mathscr{F}_1$, 考察集合 $E = A \times F$. 则 $E \notin \mathscr{F}_1 \otimes \mathscr{F}_2$. 这是因为，如果 $E$ 在乘积可测空间中，任取 $x \in A$, $E_x = F \in \mathscr{F}_2$ 成立，与选取矛盾。另一方面，显然有 $E \subset A \times B$, 而 $\mu_1 \otimes \mu_2(A \times B) = 0 \cdot m_{\mathbb{R}}(B) = 0$. 因此，我们找到了一个 $\mathbb{R}^2$ 中的 $m_{\mathbb{R}} \otimes m_{\mathbb{R}}$-可略但非 $\mathscr{M}(\mathbb{R}) \otimes \mathscr{M}(\mathbb{R})$-可测的集合。这说明乘积测度空间 $(\mathbb{R}^2, \mathscr{M}(\mathbb{R}) \otimes \mathscr{M}(\mathbb{R}), m_{\mathbb{R}} \otimes m_{\mathbb{R}})$ 不是完备的。特别的，这也说明了这个测度空间不是 $(\mathbb{R}^2, \mathscr{M}(\mathbb{R}^2), m_{\mathbb{R}^2})$. 实际上，前者是后者的子空间。

上面的例子说明，目前的 Fubini-Tonelli 定理对 $\mathbb{R}^2$ 上的 Lebesgue 积分都不适用，这显然很不令人满意。我们在后面马上处理这个问题。由于 $\mathscr{B}(\mathbb{R}^2) = \mathscr{B}(\mathbb{R}) \otimes \mathscr{B}(\mathbb{R})$, 对于 Borel-可测的可积函数我们可以使用目前版本的 Fubini-Tonelli, 特别的，这对 $\mathbb{R}^n$ 中的开集上的连续函数的积分总是适用的。


### Lebesgue 测度空间上的 Fubini 定理
设 $n_{1}, n_{2} \in \mathbb{N}^{*}, n=n_{1}+n_{2}$. 我们记 $\mathbb{R}^{n}$ 中的点为 $(x, y), x \in \mathbb{R}^{n_{1}}, y \in \mathbb{R}^{n_{2}}$. 我们记 $d m_{\mathbb{R}_{x}^{n_{1}}}$ 为 $d x, d m_{\mathbb{R}_{y}^{n_{2}}}$ 为 $d y$. 则:

1. (Tonelli) 如果 $f \in \mathcal{L}_{+}\left(\mathbb{R}^{n}, \mathscr{M}\left(\mathbb{R}^{n}\right) ; \overline{\mathbb{R}}\right)$, 则对几乎处处的 $x \in \mathbb{R}^{n_{1}}$, 函数 $y \mapsto f(x, y)$ 与一个非负 Borel 可测函数几乎处处相等, 从而它属于 $L_{+}\left(\mathbb{R}^{n_{2}}, \mathscr{B}\left(\mathbb{R}^{n_{2}}\right)\right)$, 从而 $g(x):=\int f_{(x,)} d y$ 几乎处处有定义, 属于 $L_{+}\left(\mathbb{R}^{n_{1}}\right)$. 类似的, $h(y):=\int f_{(\cdot, y)} d x$ 几乎处处有定义, 属于 $L_{+}\left(\mathbb{R}^{n_{2}}\right)$,并且

$$
\begin{align*}
\int_{\mathbb{R}^{n}} f d m & =\int_{\mathbb{R}^{n_{1}}} g(x) d x=\int_{\mathbb{R}^{n_{2}}} h(y) d y \\
& =\int_{\mathbb{R}^{n_{1}}}\left(\int_{\mathbb{R}^{n_{2}}} f(x, y) d y\right) d x=\int_{\mathbb{R}^{n_{2}}}\left(\int_{\mathbb{R}^{n_{1}}} f(x, y) d x\right) d y 
\end{align*} \tag{*}
$$

2. (Fubini) 如果 $f \in \mathcal{L}^{1}\left(\mathbb{R}^{n}, \mathscr{M}\left(\mathbb{R}^{n}\right)\right)$, 则对几乎处处的 $x \in \mathbb{R}^{n_{1}}, f(x, \cdot)$ 定义了 $L^{1}\left(\mathbb{R}^{n_{2}}, \mathscr{B}\left(\mathbb{R}^{n}\right)\right)$中的函数, 从而函数 $g(x):=\int f_{(x, \cdot)} d y$ 几乎处处有定义，属于 $L^{1}\left(\mathbb{R}^{n_{1}}\right)$. 类似的，对几乎处处的 $y \in \mathbb{R}^{n_{2}}$, 截口 $f_{(\cdot, y)}$ 定义了 $L^{1}\left(\mathbb{R}^{n_{1}}, \mathscr{B}\left(\mathbb{R}^{n_{1}}\right)\right.$ 中的“函数”，从而 $h(y):=\int_{\mathbb{R}^{n_{1}}} f(\cdot, y) d x$ 几乎处处有定义, 属于 $L^{1}\left(\mathbb{R}^{n_{2}}\right)$ 。$(*)$成立



引理：对任意的 $f \in \mathcal{L}\left(\mathbb{R}^{n}, \mathscr{M}\left(\mathbb{R}^{n}\right), m ; \overline{\mathbb{R}}\right)$, 存在 $\tilde{f} \in \mathcal{L}\left(\mathbb{R}^{n}, \mathscr{B}\left(\mathbb{R}^{n}\right), m ; \overline{\mathbb{R}}\right)$ 使得 $f=\tilde{f}$, m-a.e.也就是说，每个 Lebesgue 可测函数都与一个 Borel 可测函数几乎处处相等。
[[Lebesgue 可测函数与Borel 可测函数几乎处处相等]]

### 一般乘积测度空间及其完备化
设 $\left(\Omega_{i}, \mathscr{F}_{i}, \mu_{i}\right), i=1,2$, 是完备的 $\sigma$-有限的测度空间, 记 $(\Omega, \mathscr{F}, \mu)$ 为它们的乘积测度空间的完备化，即 $\left(\Omega_{1} \times \Omega_{2}, \overline{\mathscr{F}_{1} \otimes \mathscr{F}_{2}}, \overline{\mu_{1} \otimes \mu_{2}}\right)$. 则:

(i) 如果 $f \in \mathcal{L}_{+}(\Omega, \mathscr{F}, \mu)$, 则 $f_{(x,)} \in L_{+}\left(\Omega_{2}, \mathscr{F}_{2}\right)$ 对 $\mu_{1}$-a.e. 的 $x \in \Omega_{1}$ 成立, $f_{(\cdot, y)} \in L_{+}\left(\Omega_{1}, \mathscr{F}_{1}\right)$对 $\mu_{2}$-a.e. 的 $y \in \Omega_{2}$ 成立, 几乎处处定义的函数 $x \mapsto \int f_{(x,)} d \mu_{2}$ 和 $y \mapsto \int f_{(, y)} d \mu_{1}$ 分别属于 $L_{+}\left(\Omega_{1}, \mu_{1}\right)$ 和 $L_{+}\left(\Omega_{2}, \mu_{2}\right)$, 并且

$$
\begin{equation*}
\int_{\Omega} f d \mu=\int_{\Omega_{1}} \int_{\Omega_{2}} f_{(x, \cdot)} d \mu_{2}(y) d \mu_{1}(x)=\int_{\Omega_{2}} \int_{\Omega_{1}} f_{(\cdot, y)} d \mu_{1}(x) d \mu_{2}(y) \tag{**}
\end{equation*}
$$

(ii) 如果 $f \in \mathcal{L}^{1}(\Omega, \mathscr{F}, \mu)$, 则 $f_{(x,)} \in L^{1}\left(\Omega_{2}, \mathscr{F}_{2}\right)$ 对 $\mu_{1}$-a.e. 的 $x \in \Omega_{1}$ 成立, $f_{(\cdot, y)} \in L^{1}\left(\Omega_{1}, \mathscr{F}_{1}\right)$对 $\mu_{2}$-a.e. 的 $y \in \Omega_{2}$ 成立, 几乎处处定义的函数 $x \mapsto \int f_{(x, \cdot)} d \mu_{2}$ 和 $y \mapsto \int f_{(\cdot, y)} d \mu_{1}$ 分别属于 $L^{1}\left(\Omega_{1}, \mu_{1}\right)$ 和 $L^{1}\left(\Omega_{2}, \mu_{2}\right)$, 并且 $(**)$ 成立。

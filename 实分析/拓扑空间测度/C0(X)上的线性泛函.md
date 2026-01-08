# 22 $C_0(X)$ 的对偶空间, 有限 Radon 符号测度, 全变分范数

## 3.7 $C_0(X)$ 上的线性泛函及其 Riesz 表示定理

回忆 $C_0(X)$ 是 $C_c(X)$ 在 $(C_b, \|\cdot\|_u)$ 中的闭包。给定 $X$ 上的一个 Radon 测度 $\mu$, $I_\mu(f) := \int_X f d\mu$ 是 $C_c(X)$ 上的正线性泛函。我们可以将它延拓成 $C_0(X)$ 上的连续线性泛函，如果 $I_\mu$ 在 $C_c(X)$ 上连续，i.e., 如果

$$
\left| \int_X f d\mu \right| \le C \|f\|_u, \quad \forall f \in C_c(X).
$$

我们验证，这当且仅当 $\mu$ 是有限测度，i.e., $\mu(X) < \infty$. 并且此时有 $\|I_\mu\|_{\mathcal{L}} = \mu(X)$.

- 如果 $\mu(X) < \infty$, 则 $|I_\mu(f)| \le \int \|f\|_u d\mu = \mu(X)\|f\|_u$, 从而 $I_\mu$ 在 $C_c(X)$ 上连续。

- 反过来，$\mu(X) = \sup\{I_\mu(f) : f \prec X\}$. 如果 $I_\mu$ 在 $C_c(X)$ 上有界，则对任意的紧集 $K \subset X$, 构造 $h \in C_c(X), h \prec X$ 并且 $h=1$ 在 $K$ 上成立，则 $\mu(K) \le I_\mu(h) \le \|\phi\|_{\mathcal{L}}$(因为 $\|h\|_u = 1$). 由于 $X$ 是内正则的，得到 $\mu(X) \le \|\phi\|_{\mathcal{L}}$.

这样我们就刻画了 $C_0(X)$ 上的有界正线性泛函：它都形如 $I_\mu$, $\mu$ 为 $X$ 上的有限 Radon 测度。具体地说：

(i) 对任意的有限 Radon 测度 $\mu$, $I_\mu \in (C_0(X))^*$ 且是一个正线性泛函。

(ii) 对任意的 **正线性泛函** $\phi \in (C_0(X))^*$, 从而 $\phi$ 限制在 $C_c(X)$ 上也是一个正线性泛函，根据 Riesz 表示定理，存在 Radon 测度 $\mu$ 使得 $\phi = I_\mu$. 由于 $\phi$ 连续，还知 $\mu(X) < \infty$.

我们在本节的任务是刻画 $C_0(X)$ 的对偶空间，特别的，处理 $C_0(X)$ 上一般的有界线性泛函。为此，我们需要对这样的线性泛函进行类似于 Jordan 分解的分解，以及引入有限有号 Radon 测度的概念。

我们先来看一个标准的例子。前面看到 $X$ 上的 Radon 测度 $\mu$ 诱导的线性映射 $I_\mu(f) := \int_X f d\mu$ 如果形成 $C_0(X)$ 中的泛函，则必有 $\mu(X) < \infty$, 也就是说 $\mu$ 是一个有限 Radon 测度，从而是一个正则且有限的 Radon 测度（推论 3.29）。注意到 $I_\mu$ 还是一个正线性泛函。一般的，如果我们考虑 **有号测度 (signed measure)**, $I_\nu(f) := \int_X f d\nu$ 对 $f \in L^1(\|\nu\|)$ （也记为 $L^1(\nu)$, 等价于 $L^1(\nu^+) \cap L^1(\nu^-)$, 其中 $\nu^+, \nu^-$ 和 $\|\nu\|$, 分别是 $\nu$ 的正、负变差和全变差，都是测度。）也可定义，并且也是一个线性泛函。根据定义，我们有 $I_\nu = I_{\nu^+} - I_{\nu^-}$, 并且 $I_{\nu^+}$ 和 $I_{\nu^-}$ 分别都是 $C_c(X)$ 上的正线性泛函，若 $\|\nu\|(X) < \infty$ 它们也都是 $C_0(X)$ 上的正线性泛函。另外，我们前面将 **有号 Radon 测度** 定义为满足 $\|\nu\|$ 为 Radon 测度的有号测度。我们对此再做一些进一步地说明。

[[实 Radon 有号测度和 Radon 复测度]]
[[Riesz-Kakutani-Markov 表示定理]]

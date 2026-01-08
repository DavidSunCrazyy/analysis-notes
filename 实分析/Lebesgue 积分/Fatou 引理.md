### Fatou's lemma
如果 $\left\{f_n\right\}_{n \in \mathbb{N}} \subset \mathcal{L}_{+}(X)$, 则
$$
\int \liminf _{n \rightarrow \infty} f_n d \mu \leq \liminf _{n \rightarrow \infty} \int f_n d \mu .
$$
证明：
令$g_m=\inf_{n\ge m} f_n$，则$g_m\in \mathcal{L}_+(X)$递增。
$$\int g_n\le \int f_n,\forall n\in\mathbb{N}$$
两边取$\liminf_{n\rightarrow \infty}$得到
$$\liminf_{n\rightarrow\infty}\int g_n\le\liminf_{n\rightarrow\infty}\int f_n$$
又由[[MCT]]知
$$\int\liminf_{n\rightarrow \infty}f_n =\int \lim_{n\rightarrow \infty}g_n=\lim_{n\rightarrow \infty}\int g_n  $$


From 陈天权
#### Fatou 引理的 Lieb 形式
设$\{f_n\}$是一串可积函数，$f$是一个可积函数，且$f=\lim_{n\rightarrow \infty} f_n$，a.e. 则
$$\lim_{n\rightarrow \infty} \left|\int \right|$$
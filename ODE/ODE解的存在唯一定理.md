**Cauchy-Lipschitz-Picard-Lindelof (global)**

设$(V,\Vert\cdot\Vert)$为Banach空间，$I\subset\mathbb{R}$为开区间，假设$f\in C(I;V)$，$f$一致有界 $(\Vert f \Vert_{C(I\times V)<\infty})$，满足：
$\exists L\in (0,+\infty)$, s.t. $\Vert f(t,x)-f(t,y) \Vert \le L \Vert x-y \Vert$, $\forall (t,x), (t,y) \in I\times V$
则$\forall x_0 \in V$， $\exists ! u \in C^1(I;V)$， s.t. u 为 $(IVP)_{(t_0,x_0)}$的解。

**Cauchy-Lipschitz-Picard-Lindelof (local)**

设$(V,\Vert\cdot\Vert)$为Banach空间，$I\subset\mathbb{R}$为开区间，$D\subset V$为开集。满足：
 $\exists L\in (0,+\infty)$, s.t. $\Vert f(t,x)-f(t,y) \Vert \le L \Vert x-y \Vert$, $\forall (t,x), (t,y) \in I\times D$
则$\forall x_0 \in D$，$\exists \delta > 0$，在$J = [t_0-\delta, t_0+\delta]$上 ，$\exists ! u \in C^1(I;D)$, s.t. u 为 $(IVP)_{(t_0,x_0)}$的解。

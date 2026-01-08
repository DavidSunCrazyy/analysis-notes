对非负可测函数 $f \in \mathcal{L}_{+}(X)$, 我们定义
$$
\int f d \mu:=\sup \left\{\int \phi d \mu: \phi \in \mathcal{S P}_{+}(X), \phi \leq f\right\}
$$

对于$f\in \mathcal{L}(X,\mathscr{F},\mu;\overline{\mathbb{R}})$，总有$f_+,f_-\in\mathcal{L}(X,\mathscr{F},\mu;\overline{\mathbb{R}})$。 我们称$f$在$X$上积分存在，若$\int f_+$和$\int f_-$至少有一个有限，并且在此时定义
$$\int f d\mu := \int f_+ d\mu -\int f_- d\mu$$
我们称$f$在$X$上(Lebesgue)可积，记为$f\in \mathcal{L}^1(X,\mathscr{F},\mu;\overline{\mathbb{R}})$，若$\int |f| <\infty$ .

### Lebesgue 可积的控制判别法
假设$f\in \mathcal{L}(X),h\in \mathcal{L}^1(X)\cap \mathcal{L}_+$，并且$|f|\le h,\mu$ a.e.，则$f\in \mathcal{L}^1(X)$

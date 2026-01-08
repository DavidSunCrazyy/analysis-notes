我们称区间$I$上的实值函数$f:I\rightarrow \mathbb{R}$为**Lipschitz连续**的，如果存在$L>0$使得对任意$x,y\in I$，都有$$|f(x)-f(y)|\le L|x-y|$$
等价于定义$\omega_f(\delta)\le L\delta$，其中$\omega_f$为$f$的[[连续模]]。
并且我们记$I$上所有Lipschitz函数组成的集合为$Lip(I)$


Lipschitz[[范数]]
$$\Vert f\Vert_{Lip(I)}=\sup_{x\in I} |f(x)|+ \sup_{x,y\in I,x\ne y}\frac{|f(x)-f(y)|}{|x-y|}$$

$I$是有界闭区间，则$Lip(I)$是[[Banach空间]]。

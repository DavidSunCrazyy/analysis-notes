## Fourier Transform
对$f\in L^1(\mathbb{R})$，我们定义其Fourier变换 (Fourier Transform) 为$$\mathscr{F}(f)(\xi):= \int_\mathbb{R} f(x) e^{- i x \xi} d x$$
简单记为$\hat{f} : = \mathscr{F}(f)$
类似的，对$g\in L^1(\mathbb{R}^n)$，我们定义 Fourier 逆变换为
$$\check{g}(x):= \frac{1}{2\pi} \int_\mathbb{R} g(\xi) e^{i x \xi} d \xi$$
### 例子
(a) $f(x)=1_{[a,b]}$ $\hat{f}(\xi)= \frac{i(e^{-ib\xi}-e^{-ia\xi})}{\xi}$ (b) $f(x)=e^{-c|x|}$ $\hat{f}(\xi) = \frac{2c}{c^2+\xi^2}$ (c) $f(x) = \frac{1}{x^2+1}$ (d) $f(x)=e^{-x^2}$ $\hat{f}=\sqrt{\pi}e^{-\frac{1}{4}\xi^2}$



## $L^2$上的Fourier变换

利用稠密子空间上的线性映射的延拓。


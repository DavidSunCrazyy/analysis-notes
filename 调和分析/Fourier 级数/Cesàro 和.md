$$\sigma_N(f)(\theta) : = \frac{1}{N} \sum_{k=0}^{N-1} S_k(f) (\theta) = \frac{1}{N} \sum_{k=0}^{N-1} \sum_{n=-k}^{n=k} \hat{f} (n) e^{in\theta} = f\ast F_N(\theta)$$

$\sigma_N(f) = f\ast F_N$
$$F_N(\theta)=\frac{1}{N} \frac{\sin^2 (\frac{N}{2}\theta)}{\sin^2(\frac{1}{2}\theta)}, \theta \in[-\pi,\pi]$$
并可以延拓为$\mathbb{R}$上的周期函数，我们称$F_N(\theta)$为Fejér核 (Fejér kernel)


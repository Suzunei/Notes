# 重要性采样中的数学推导

## （1）Lambert漫反射的重要性采样

Lambert漫反射的BRDF为：
$$
f_r = \frac{\rho}{\pi}
$$
我们需要估计的积分为：
$$
I = \int_{\Omega} \frac{\rho}{\pi}L_i(\omega_i)cos\theta_id\omega_i
$$
因此我们令我们的目标函数为：$g(\omega_i)=\frac{\rho}{\pi}L_i(\omega_i)cos\theta$。我们想让$p^{*}(\omega_i)\propto g(\omega_i)$ ，因为BRDF项是个常数，所以我们可以直接忽略掉BRDF项，只正比于后面的$L_i(\omega_i)cos\theta_i$项。

又因为我们在对材质（BRDF）做重要性采样时可以先不那么关心$L_i(w_i)$，于是我们假设一种理想情况：$L_i(w_i)$同样是个常数。那我们只需要构造一个正比于$\cos\theta_i$的分布即可

于是我们构造一个$p(\omega_i)$，并希望$p(\omega_i)\propto cos\theta_i$，同时因为我们是在上半球面积分，$\theta_i$的范围为：$0<\theta_i<\frac{\pi}{2}$ ，$cos\theta_i$（入射光线和法线的点乘）一定是非负的。

因此得出我们需要去求的$p(\omega_i)$需要满足的两个条件：

（1）$p(\omega_i)$需要具备PDF都具备的归一化，绝对非负的特性

（2）$p(w)\propto cos\theta_i$

因此我们令$p(\omega_i)=\frac{cos\theta_i}{C}$，此时我们只需要满足：
$$
\int_{\Omega}p(\omega)d\omega = 1
$$
即可，因此我们需要计算以下积分：
$$
\int_{\Omega^+}\frac{cos\theta_i}{C}d\omega
$$
首先我们需要换元，将$p(w_i)$换成$p(\theta,\phi)$，然后再对这个换元后的函数做二重积分：

首先是积分区间，对于$\theta$ 上半球要求$z \geqslant 0$ 因此有$cos\theta \geqslant 0$ ，可以得到 $ 0\leqslant \theta \leqslant \frac{\pi}{2} $ ;

而对于$\phi$ ，因为所有的$\phi$ 都满足要求，所以$\phi$ 的范围为：$0\leqslant \phi \leqslant 2\pi$ 

确定范围之后实际的换元我们通过雅可比矩阵来换，关于雅可比矩阵的相关推导见：[雅可比矩阵的相关推导](../Mathematic/jaccob.md)

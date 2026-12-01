# 雅可比矩阵

#### 雅可比矩阵的定义：

> 雅可比矩阵是多远向量函数的一阶偏导组成的矩阵，描述输入的微小变化如何因此输出变化

设函数有n个输入、m个输出：
$$
y = F(x),\qquad F:\mathbb{R}^n \rightarrow \mathbb{R}^m
$$
它的雅可比矩阵定义为：
$$
J_{f(x)}=\left[\frac{\partial F_i}{\partial x_j}\right]_{m \times n}
=
\begin{pmatrix}
\frac{\partial F_1}{\partial x_1}&\cdots&\frac{\partial F_1}{\partial x_n}\\
\vdots&\ddots&\vdots\\
\frac{\partial F_m}{\partial x_1}&\cdots&\frac{\partial F_m}{\partial x_n}
\end{pmatrix}
$$
其中每一行对应一个输出分量，每一列对应一个输入变量。因此，两个输出、三个输出对应$3 \times 2$矩阵，三个输入，两个输出对应$2 \times 3$矩阵

在函数可微的点，雅可比给出局部线性近似：
$$
F(\mathbf x+\Delta \mathbf x) \approx F(\mathbf x) + J_F(x) \Delta \mathbf x
$$
其中$J_F(\mathbf x)$表示函数$F$的雅可比矩阵，在输入点$\mathbf x$处的取值。

用微分表示，就是：
$$
d\mathbf y =J_F(\mathbf x)d\mathbf x
$$

### 雅可比行列式的具体形式：

#### 1.方阵：用于表示从N维输入到N维输出的映射，面积乘$\lvert\det J\rvert$

这里用2维极坐标为例：用两个参数($r,\phi$)描述($x,y$)：

首先有：
$$
x = r\cos\phi,\qquad y=r\sin\phi
$$
则雅可比矩阵可以写成：
$$
J=
\frac{\partial (x,y)}{\partial (r,\phi)} = 
\begin{pmatrix}
\frac{\partial x}{\partial r}&\frac{\partial x}{\partial \phi}\\
\frac{\partial y}{\partial r}&\frac{\partial y}{\partial \phi}
\end{pmatrix}
=
\begin{pmatrix}
cos\phi&-rsin\phi\\
sin\phi&rcos\phi
\end{pmatrix}
$$
雅可比行列式为:
$$
\det J = rcos^2\phi + rsin^2\phi = r。
$$
因此：
$$
dx\,dy=\lvert\det J\rvert dr\,d\phi = r\, dr \,d\phi
$$
三维以及N维极坐标同理可证也可以得到$\det J = r$

#### 2.非方阵：用低维参数描述高维空间中的曲面

这里用两个参数描述三维空间中的曲面为例：用两个角度($\theta,\phi$)描述三维方向（单位向量）$\omega=$($x,y,z$)，其中因为在单位球坐标上，$x,y,z$ 满足$x^2 + y^2 +z^2 =1$

则有：
$$
J=\frac{\partial(x,y,z)}{\partial(\theta,\phi)}=
\begin{pmatrix}
\frac{\partial x}{\partial \theta}&\frac{\partial x}{\partial \phi}\\
\frac{\partial y}{\partial \theta}&\frac{\partial y}{\partial \phi}\\
\frac{\partial z}{\partial \theta}&\frac{\partial z}{\partial \phi}
\end{pmatrix}
$$
可以看出这个矩阵是没有行列式的，因为不是方阵。但是它的两列正好告诉了我们：**参数平面上面积为$d\theta \,d\phi$ 的小矩形，映射到球面后，边长的变化**

记$J$的第一列和第二列分别为
$$
\mathbf a=\frac{\partial \omega}{\partial \theta},\qquad \mathbf b=\frac{\partial \omega}{\partial \phi}
$$
固定$\,\phi$,让 $\theta$ 增加 $d\theta$，球面上的点沿着 $\mathbf a$ 方向移动，一阶近似下位移为 $\mathbf a d\theta$ ，同理沿着 $\mathbf b$ 方向上的位移为 $\mathbf b d\phi$  ，则两条边张成的平行四边形面积等于两条边的叉积长度，所以：
$$
dS=\lvert \lvert(\mathbf a d\theta) \cross(\mathbf b d\phi)\rvert\rvert = 
\lvert \lvert
\mathbf a \cross \mathbf b
\rvert \rvert
d\theta d\phi
$$
到这里我们已经得出了每个面积微元的缩放因子$|| \mathbf a \cross \mathbf b ||$了，不过我们可以将它推广到和雅可比行列式相关的形式：

设两条切向量的夹角为$\alpha$，则面积缩放因子的平方为
$$
\begin{aligned}
||\mathbf a \cross \mathbf b||^2 
&=||\mathbf a||^2||\mathbf b||^2\sin^2\alpha\\
&=||a||^2||\mathbf b||^2-(\mathbf a \cdot \mathbf b)^2
\end{aligned}
$$
又因为$J = [\mathbf a \,\mathbf b]$，所以有：
$$
J^{\top}J=
\begin{pmatrix}
\mathbf a \cdot \mathbf a & \mathbf a \cdot \mathbf b \\
\mathbf b \cdot \mathbf a & \mathbf b \cdot \mathbf b
\end{pmatrix}
$$
这个是一个$2 \cross 2$方阵。其行列式等于主对角线乘积减去副对角线乘积，恰好得到：
$$
\det(J^\top J)=||\mathbf a||^2 ||\mathbf b|| ^2 - (\mathbf a \cdot \mathbf b)^2
$$

#### 3.向任意维度输入输出的映射推广


# RSA

## Wiener Attack

该章节示例代码见wiener.py

### 定理

该解法来自于Wiener, Michael J的[Cryptanalysis of Short RSA Secret Exponents](https://www.cits.ruhr-uni-bochum.de/imperia/md/content/may/krypto2ss08/shortsecretexponents.pdf)。

**摘要：**

该论文主要给出了一种利用[连分数](https://en.wikipedia.org/wiki/Continued_fraction)求解低解密指数（d）的攻击方式。在一个典型的情况下，满足
$$
e<n, \quad GCD(p-1,q-1) 较小,\quad p和q位数相近
$$
时，论文提出的方法可以找出潜在的d，这些潜在d的位数最高可达到n的位数的四分之一。因此若为求快速解密而选择较小的d值，则可能通过e和n的值找到真正的d值。

这里给出wiki上的一个wiener 's theorem:
$$
N=pq,\quad 满足q<p<2q,\quad 若d<\frac{1}{3}N^{\frac{1}{4}},\quad则在已知N和e的情况下，可以在多项式时间内求得d
$$

#### 简单推导

在满足上述条件的情况下，
$$
由ed-k\varphi=1，进一步得到 \frac{e}{\varphi}-\frac{k}{d}=\frac{1}{d\varphi}\\
推理可验证\left|\frac{e}{n}-\frac{k}{d}\right|<\frac{1}{2d^{2}}\\
因此\frac{k}{d}必为\frac{e}{n}的某一阶连分数\\
$$
从每一阶连分数中提取$k$和$d$的值，带入$ed-k\varphi=1$中求解$\varphi$值后，可得到：
$$
p*q=n\\
p+q=n-\varphi+1
$$
可以进一步利用韦达定理求解$p$和$q$​的值。

#### 利用

​	wiener 's theorem中给出的是充分条件而非必要，是基于Legendre’s theorem推理出来的一个较小范围，实际应用的时候并不严格受该条件限制，因此该条件并不能成为是否可以应用wiener attack的标准。在较为简单的直接利用的题目中，一般会具有明显特征：p和q很接近，e很大。

#### 推荐阅读：

[wiki](https://en.wikipedia.org/w/index.php?title=Wiener%27s_attack&oldid=1020703748#Wiener's_theorem)    [较为完整的推理过程](https://zhuanlan.zhihu.com/p/400818185)

### continued fractions

连分数也可以脱离wiener attack，直接应用于题目中，主要依据为Legendre’s theorem，下面给出这个理论的描述：
$$
a,b互质，若|\alpha-\frac{a}{b}|<\frac{1}{2b^{2}},则\frac{a}{b}必为\alpha的某一阶连分数
$$
此时应用条件比较灵活，需根据题目应用。

同样，理论虽然给出了条件限制，但是实际应用的时候并不一定能准确推导出满足条件的不等式，因此，应分析题目是否可以利用已知参数逼近未知参数，若有满足条件的可能性，则可进行连分数尝试。

#### 例题

2021年湖湘杯signin

题目和解题代码见signin.py文件
$$
n_1=p_1^{4}q_1,\quad n_2=p_2^{4}q_2,\quad限制了p_2与p_1之间的距离范围
$$
考虑$\frac{n_1}{n_2}-\frac{p_1}{p_2}$的值足够小（可自行证明，满足Legendre’s theorem），因此求解$\frac{n_1}{n_2}$​的各级连分数解题。


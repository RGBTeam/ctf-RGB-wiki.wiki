# 常用python库

## python3

python3在进行除法的时候返回float，python中整数没有位数限制，但是float不是任意长的，所以容易报OverflowError错误；考虑使用`//`代替`/`，返回向下取整的整数值。



## gmpy2（2.0.8）

| base(3.8.8) | 是   | py2(2.7.18) | 是   |
| ----------- | ---- | ----------- | ---- |

该库用Cython编写，直接利用了C中现有的接口体和函数，另一方面是提高计算效率；

部分源码可见https://github.com/BrianGladman/gmpy2 ；

经过gmpy2计算的数据，都以mpz类型返回；

注意mpz是一个函数，mpz()则返回一个以0初始化的mpz类型实例，因此与int这种自带类型有所区别（int是一个class int）；

```
d = gmpy2.invert(e, phi)

d = gmpy2.powmod(e,-1,phi)	#幂取模

还可以用于RSA加解密

C =  gmpy2.powmod(M,e,n)	#普通的pow(M,e,n)也可以

gmpy2.mpz(x)	#初始化一个大整数

gmpy2.mpfr(x)	#初始化一个高精度浮点数

gmpy2.is_prime(n)	#判断是不是素数

gmpy2.next_prime(p)    #获取p的下一个素数

gmpy2.gcd(a,b)	#欧几里得算法求最大公约数

gmpy2.gcdext(a,b)	#扩展欧几里得算法

gmpy2.iroot(x,n)	#x开n次方
```

## libnum

| base(3.8.8) | 是（1.7.1） | py2(2.7.18) | 是（1.6.1） |
| ----------- | ----------- | ----------- | ----------- |

由于python3下的n2s无法处理mpz类型的数据，因此对该函数做了改动，会判断isinstance(n,type(mpz()))，如果是mpz则调用int()执行强制类型转换，且n2s()返回的是bytes类型；



```
m = libnum.s2n(flag)
```



## Crypto

| base(3.8.8) | 是   | py2(2.7.18) | 是   |
| ----------- | ---- | ----------- | ---- |

from Crypto.Util.number import *

p=getPrime(1024)





# 常用工具

## yafu

`yafu-x64.exe "factor()" -one`	#得到第一个质因子之后就返回
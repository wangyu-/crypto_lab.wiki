# 密码学第二次实验

## 实验结果
### x0、x1和所求的整数x
```
x0= 357984   x1= 787046   x= 375374217830
```

## 原理
本次实验的目的是求x使：
``` 
h=g^x  (mod p)
```
其中x的范围为0~2^40。x是一个比较大的数，枚举找到一个大的数比较困难。可以尝试把x表示成2个较小的数：
```
x=x0^20*B+x1
```
其中`B=2^20`, `x0`、`x1`是0~2^20的数。把`x=x0^20*B+x1`带入原式，然后两边除以`g^x1`后得到：
```
h/g^x1=(g^B)^x0
```
这样就可以用中间相遇攻击来枚举了，方法如下：

* 1.枚举x1的值，把`h/g^x1`保存到hash表里。 其中除法用乘法逆元来实现`h/g^x1`等于`h`乘以`g^x1`的乘法逆元。
* 2.枚举x0的值，看`(g^B)^x0`是否在hash表里存在。 如果存在则由`x=x0^20*B+x1`计算出x，输出`x0`、`x1`、`x`，程序终止。

##### 一点小优化
`(g^B)^x0`在枚举`x0`时不需要完整计算，只需要在上次的值基础上乘以`g^B`。
同理`h/g^x1`在枚举`x1`时也不需要完整计算，只需要在上次的值基础上乘以`g的乘法逆元`。

## 关键代码

### 基于幂乘加速方法的模p乘方计算函数
```
def power(a,n,p):
	if n==0:
		return 1;
	elif n&1==0:
		tmp=power(a,n/2,p)%p;
		return (tmp*tmp)%p;
	else:
		tmp=power(a,n/2,p)%p
		return (((tmp*tmp)%p)*a)%p
```
### 求乘法逆元
```
def inv(a,p):
	return power(a,p-2,p)
```
根据费马小定理, a^(p-2) mod p就是a的乘法逆元。

### 枚举x1创建hash表
```
dic={}
g_inv=inv(g,p)
def make_dic():
	h_div_gx1=h;
	for i in range(b):
		if i%1024==0:
			print i
		dic[h_div_gx1]=i
		h_div_gx1=(h_div_gx1*g_inv)%p
make_dic()
```
### 枚举x0并在hash表里找到中间相遇的x1的值，找到则输出最终结果
```
gb=power(g,b,p);
gbx0=1;
for i in range(b):
	if i%1024==0:
		print i
	tmp=gbx0
	#tmp=power(gb,i,p)
	if dic.has_key(tmp):
	    print "x0=",i,"  x1=",dic[tmp],"  x=",i*b+dic[tmp]
	    break
	gbx0=(gbx0*gb)%p
```
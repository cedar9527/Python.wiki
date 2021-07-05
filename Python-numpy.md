
# Python numpy 模块

* Python <code>numpy</code> 模块 多维数组的运算

### numpy 的创建
* 使用`np.array()`创建
* 使用`plt`创建
* 使用`np.routines`函数创建
---
- 使用array()创建一个一维数组

> in
<pre>
import numpy as np
arr = np.array([1,2,3])
arr
</pre>

> out 输出结果
<pre>
array([1, 2, 3])
</pre>
---
- 使用array（）创建一个多维数组
> in
<pre>
arr = np.array([[1,2,3],[4,5,6]])
arr
</pre>

> out 输出结果
<pre>
array([[1, 2, 3],
       [4, 5, 6]])
</pre>

- 数组存储的元素类必须统一
  * 优先级 字符串>浮点>整数
---
-把图片读取到numpy数组中的方法

> in
<pre>
import matplotlib.pyplot as plt
img_arr = plt.imread('./1.jpg')
plt.imshow(img_arr)
</pre>
> out 输出结果
<pre>
载入了刚才的1.jpg,由于WIKI不能运算就做显示了
</pre>
---
- numpy 参数
  - ones()使用

   `np.ones(shape = (2,3))`
   <pre>
   array([[1., 1., 1.],
          [1., 1., 1.]])
   </pre>
  - zero()使用
   `np.zero()`
   <pre>
   array([[1., 1., 1.],
          [1., 1., 1.]])
   </pre>
  - linspace()使用 #等差数列

   `np.linspace（0,100，num=20）`
   <pre>
   array([  0.        ,   5.26315789,  10.52631579,  15.78947368,
        21.05263158,  26.31578947,  31.57894737,  36.84210526,
        42.10526316,  47.36842105,  52.63157895,  57.89473684,
        63.15789474,  68.42105263,  73.68421053,  78.94736842,
        84.21052632,  89.47368421,  94.73684211, 100.        ])
   </pre>
  - arange()使用 #等差数列

   `np.arange(2,50, step= 4)`
   <pre>
   array([ 2,  6, 10, 14, 18, 22, 26, 30, 34, 38, 42, 46])
   </pre>

  - random系列 #例子是5行3列的一个随机数

   `np.random.randint(0,50,size=(5,3))`
   <pre>
   array([[16, 42, 37],
       [33,  9, 43],
       [19, 42, 17],
       [ 4,  7, 17],
       [ 0,  8, 48]])
   </pre>

***

### numpy 常用属性
- shape #返回的是数字的形状，5行6列

arr.shape

(5,6)
- ndim #数组的维度

arr.ndim

2

- size #返回数字元素的个数

arr.size

30

- dtype #返回的是数组元素的类型

arr.dtype

dtpye(int'64')


***

## numpy 索引切片



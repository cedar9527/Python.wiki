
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
https://github.com/cedar9527/Python/blob/main/1.jpg
</pre>

# NumPy使用指南

NumPy (Numerical Python) 是Python科学计算的核心库，提供了强大的N维数组对象和各种数学函数。本文档将详细介绍NumPy的常见使用方法和相应的代码示例。

## 目录

1. [数组的创建](#1-数组的创建)
2. [数组的基本属性](#2-数组的基本属性)
3. [数组的索引和切片](#3-数组的索引和切片)
4. [数组的形状操作](#4-数组的形状操作)
5. [元素级运算](#5-元素级运算)
6. [聚合函数](#6-聚合函数)
7. [广播机制](#7-广播机制)
8. [线性代数操作](#8-线性代数操作)
9. [随机数生成](#9-随机数生成)
10. [文件的保存与加载](#10-文件的保存与加载)

---

## 1. 数组的创建

NumPy提供了多种创建数组的方法，可以从Python列表创建，也可以使用内置函数生成特殊数组。

### 1.1 从列表或元组创建数组 - `np.array()`

```python
import numpy as np

# 从列表创建一维数组
arr1d = np.array([1, 2, 3, 4, 5])
print("一维数组:", arr1d)
# 输出: 一维数组: [1 2 3 4 5]

# 从嵌套列表创建二维数组
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print("二维数组:")
print(arr2d)
# 输出: 
# [[1 2 3]
#  [4 5 6]]

# 指定数据类型
arr_float = np.array([1, 2, 3], dtype=float)
print("浮点数组:", arr_float)
# 输出: 浮点数组: [1. 2. 3.]
```

### 1.2 创建零数组 - `np.zeros()`

```python
# 创建全零一维数组
zeros_1d = np.zeros(5)
print("一维零数组:", zeros_1d)
# 输出: 一维零数组: [0. 0. 0. 0. 0.]

# 创建全零二维数组
zeros_2d = np.zeros((3, 4))
print("二维零数组:")
print(zeros_2d)
# 输出:
# [[0. 0. 0. 0.]
#  [0. 0. 0. 0.]
#  [0. 0. 0. 0.]]

# 指定数据类型
zeros_int = np.zeros((2, 3), dtype=int)
print("整数零数组:")
print(zeros_int)
# 输出:
# [[0 0 0]
#  [0 0 0]]
```

### 1.3 创建全一数组 - `np.ones()`

```python
# 创建全一一维数组
ones_1d = np.ones(4)
print("一维全一数组:", ones_1d)
# 输出: 一维全一数组: [1. 1. 1. 1.]

# 创建全一二维数组
ones_2d = np.ones((2, 3))
print("二维全一数组:")
print(ones_2d)
# 输出:
# [[1. 1. 1.]
#  [1. 1. 1.]]

# 创建指定值的数组
full_array = np.full((2, 3), 7)
print("指定值数组:")
print(full_array)
# 输出:
# [[7 7 7]
#  [7 7 7]]
```

### 1.4 创建等差数列 - `np.arange()`

```python
# 创建0到10的整数序列（不包括10）
arange1 = np.arange(10)
print("0到9的序列:", arange1)
# 输出: 0到9的序列: [0 1 2 3 4 5 6 7 8 9]

# 指定起始值、结束值和步长
arange2 = np.arange(2, 10, 2)
print("2到8，步长为2:", arange2)
# 输出: 2到8，步长为2: [2 4 6 8]

# 使用浮点数步长
arange3 = np.arange(0, 1, 0.2)
print("0到1，步长0.2:", arange3)
# 输出: 0到1，步长0.2: [0.  0.2 0.4 0.6 0.8]
```

### 1.5 创建等间隔数列 - `np.linspace()`

```python
# 在0到10之间创建5个等间隔的数
linspace1 = np.linspace(0, 10, 5)
print("0到10的5个等间隔数:", linspace1)
# 输出: 0到10的5个等间隔数: [ 0.   2.5  5.   7.5 10. ]

# 不包括端点
linspace2 = np.linspace(0, 10, 5, endpoint=False)
print("不包括端点:", linspace2)
# 输出: 不包括端点: [0. 2. 4. 6. 8.]

# 返回步长信息
linspace3, step = np.linspace(0, 1, 11, retstep=True)
print("数组:", linspace3)
print("步长:", step)
# 输出: 数组: [0.  0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1. ]
# 输出: 步长: 0.1
```

### 1.6 其他常用创建函数

```python
# 创建单位矩阵
identity = np.eye(3)
print("3x3单位矩阵:")
print(identity)
# 输出:
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]

# 创建空数组（未初始化，值是随机的）
empty_array = np.empty((2, 3))
print("空数组形状:", empty_array.shape)
# 输出: 空数组形状: (2, 3)
```

---

## 2. 数组的基本属性

NumPy数组具有多个重要属性，帮助我们了解数组的结构和特征。

### 2.1 形状属性 - `shape`

```python
# 创建测试数组
arr1d = np.array([1, 2, 3, 4, 5])
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])

print("一维数组形状:", arr1d.shape)
# 输出: 一维数组形状: (5,)

print("二维数组形状:", arr2d.shape)
# 输出: 二维数组形状: (2, 3)

print("三维数组形状:", arr3d.shape)
# 输出: 三维数组形状: (2, 2, 2)
```

### 2.2 维度数量 - `ndim`

```python
print("一维数组维度:", arr1d.ndim)
# 输出: 一维数组维度: 1

print("二维数组维度:", arr2d.ndim)
# 输出: 二维数组维度: 2

print("三维数组维度:", arr3d.ndim)
# 输出: 三维数组维度: 3
```

### 2.3 元素总数 - `size`

```python
print("一维数组元素总数:", arr1d.size)
# 输出: 一维数组元素总数: 5

print("二维数组元素总数:", arr2d.size)
# 输出: 二维数组元素总数: 6

print("三维数组元素总数:", arr3d.size)
# 输出: 三维数组元素总数: 8
```

### 2.4 数据类型 - `dtype`

```python
# 不同数据类型的数组
int_arr = np.array([1, 2, 3])
float_arr = np.array([1.0, 2.0, 3.0])
bool_arr = np.array([True, False, True])
str_arr = np.array(['a', 'b', 'c'])

print("整数数组类型:", int_arr.dtype)
# 输出: 整数数组类型: int32 (或 int64，取决于系统)

print("浮点数组类型:", float_arr.dtype)
# 输出: 浮点数组类型: float64

print("布尔数组类型:", bool_arr.dtype)
# 输出: 布尔数组类型: bool

print("字符串数组类型:", str_arr.dtype)
# 输出: 字符串数组类型: <U1
```

### 2.5 其他重要属性

```python
arr = np.array([[1, 2, 3, 4], [5, 6, 7, 8]])

print("数组的字节大小:", arr.itemsize)
# 输出: 数组的字节大小: 4 (或 8，取决于系统)

print("数组占用的总字节数:", arr.nbytes)
# 输出: 数组占用的总字节数: 32

print("数组的内存布局:", arr.flags.c_contiguous)
# 输出: 数组的内存布局: True
```

---

## 3. 数组的索引和切片

NumPy数组支持多种索引和切片方式，包括基本索引、高级索引和布尔索引。

### 3.1 基本索引

```python
# 一维数组索引
arr1d = np.array([10, 20, 30, 40, 50])

print("第一个元素:", arr1d[0])
# 输出: 第一个元素: 10

print("最后一个元素:", arr1d[-1])
# 输出: 最后一个元素: 50

print("前三个元素:", arr1d[:3])
# 输出: 前三个元素: [10 20 30]

print("从第二个到最后:", arr1d[1:])
# 输出: 从第二个到最后: [20 30 40 50]

print("步长为2:", arr1d[::2])
# 输出: 步长为2: [10 30 50]
```

### 3.2 二维数组索引

```python
# 二维数组索引
arr2d = np.array([[1, 2, 3, 4], 
                  [5, 6, 7, 8], 
                  [9, 10, 11, 12]])

print("第一行第二列:", arr2d[0, 1])
# 输出: 第一行第二列: 2

print("第一行:", arr2d[0])
# 输出: 第一行: [1 2 3 4]

print("第二列:", arr2d[:, 1])
# 输出: 第二列: [ 2  6 10]

print("前两行，前三列:")
print(arr2d[:2, :3])
# 输出:
# [[1 2 3]
#  [5 6 7]]
```

### 3.3 高级索引

```python
# 整数数组索引
arr = np.array([10, 20, 30, 40, 50])
indices = np.array([0, 2, 4])
print("选择指定位置的元素:", arr[indices])
# 输出: 选择指定位置的元素: [10 30 50]

# 二维数组的高级索引
arr2d = np.array([[1, 2], [3, 4], [5, 6]])
print("选择特定元素:", arr2d[[0, 2], [1, 0]])
# 输出: 选择特定元素: [2 5]  # arr2d[0,1] 和 arr2d[2,0]
```

### 3.4 布尔索引

```python
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# 创建布尔掩码
mask = arr > 5
print("大于5的布尔掩码:", mask)
# 输出: 大于5的布尔掩码: [False False False False False  True  True  True  True  True]

print("大于5的元素:", arr[mask])
# 输出: 大于5的元素: [ 6  7  8  9 10]

# 直接使用条件
print("偶数元素:", arr[arr % 2 == 0])
# 输出: 偶数元素: [ 2  4  6  8 10]

# 多个条件组合
print("大于3且小于8的元素:", arr[(arr > 3) & (arr < 8)])
# 输出: 大于3且小于8的元素: [4 5 6 7]
```

### 3.5 花式索引示例

```python
# 创建二维数组
data = np.array([[1, 2, 3, 4],
                 [5, 6, 7, 8],
                 [9, 10, 11, 12],
                 [13, 14, 15, 16]])

# 选择特定行
rows = [0, 2]
print("选择第0行和第2行:")
print(data[rows])
# 输出:
# [[ 1  2  3  4]
#  [ 9 10 11 12]]

# 选择特定行和列的组合
print("选择(0,1), (2,3)位置的元素:", data[[0, 2], [1, 3]])
# 输出: 选择(0,1), (2,3)位置的元素: [ 2 12]
```

---

## 4. 数组的形状操作

NumPy提供了多种方法来改变数组的形状和结构。

### 4.1 改变数组形状 - `reshape()`

```python
# 创建一维数组
arr1d = np.arange(12)
print("原始一维数组:", arr1d)
# 输出: 原始一维数组: [ 0  1  2  3  4  5  6  7  8  9 10 11]

# 重塑为二维数组
arr2d = arr1d.reshape(3, 4)
print("重塑为3x4数组:")
print(arr2d)
# 输出:
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]

# 重塑为三维数组
arr3d = arr1d.reshape(2, 2, 3)
print("重塑为2x2x3数组:")
print(arr3d)
# 输出:
# [[[ 0  1  2]
#   [ 3  4  5]]
#  [[ 6  7  8]
#   [ 9 10 11]]]

# 使用-1自动计算维度
auto_reshape = arr1d.reshape(4, -1)
print("自动计算列数:")
print(auto_reshape)
# 输出:
# [[ 0  1  2]
#  [ 3  4  5]
#  [ 6  7  8]
#  [ 9 10 11]]
```

### 4.2 展平数组 - `flatten()` 和 `ravel()`

```python
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print("原始二维数组:")
print(arr2d)
# 输出:
# [[1 2 3]
#  [4 5 6]]

# flatten() 返回副本
flattened = arr2d.flatten()
print("flatten()结果:", flattened)
# 输出: flatten()结果: [1 2 3 4 5 6]

# ravel() 尽可能返回视图
raveled = arr2d.ravel()
print("ravel()结果:", raveled)
# 输出: ravel()结果: [1 2 3 4 5 6]

# 修改ravel结果会影响原数组
raveled[0] = 99
print("修改ravel后原数组:")
print(arr2d)
# 输出:
# [[99  2  3]
#  [ 4  5  6]]
```

### 4.3 转置操作 - `transpose()` 和 `.T`

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
print("原始数组 (2x3):")
print(arr)
# 输出:
# [[1 2 3]
#  [4 5 6]]

# 使用.T属性转置
transposed1 = arr.T
print("转置后 (3x2):")
print(transposed1)
# 输出:
# [[1 4]
#  [2 5]
#  [3 6]]

# 使用transpose()方法
transposed2 = arr.transpose()
print("transpose()方法结果:")
print(transposed2)
# 输出:
# [[1 4]
#  [2 5]
#  [3 6]]

# 三维数组的转置，指定轴的顺序
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print("三维数组形状:", arr3d.shape)
# 输出: 三维数组形状: (2, 2, 2)

transposed3d = arr3d.transpose(2, 1, 0)
print("转置后形状:", transposed3d.shape)
# 输出: 转置后形状: (2, 2, 2)
```

### 4.4 增加和减少维度

```python
# 增加维度
arr1d = np.array([1, 2, 3, 4])
print("原始一维数组形状:", arr1d.shape)
# 输出: 原始一维数组形状: (4,)

# 使用np.newaxis增加维度
arr_col = arr1d[:, np.newaxis]
print("列向量形状:", arr_col.shape)
print(arr_col)
# 输出: 列向量形状: (4, 1)
# [[1]
#  [2]
#  [3]
#  [4]]

arr_row = arr1d[np.newaxis, :]
print("行向量形状:", arr_row.shape)
print(arr_row)
# 输出: 行向量形状: (1, 4)
# [[1 2 3 4]]

# 使用squeeze()移除长度为1的维度
squeezed = np.squeeze(arr_col)
print("压缩后形状:", squeezed.shape)
# 输出: 压缩后形状: (4,)
```

### 4.5 数组的拼接和分割

```python
# 数组拼接
arr1 = np.array([[1, 2], [3, 4]])
arr2 = np.array([[5, 6], [7, 8]])

# 垂直拼接（按行）
vstack_result = np.vstack((arr1, arr2))
print("垂直拼接:")
print(vstack_result)
# 输出:
# [[1 2]
#  [3 4]
#  [5 6]
#  [7 8]]

# 水平拼接（按列）
hstack_result = np.hstack((arr1, arr2))
print("水平拼接:")
print(hstack_result)
# 输出:
# [[1 2 5 6]
#  [3 4 7 8]]

# 数组分割
arr_to_split = np.arange(12).reshape(4, 3)
print("要分割的数组:")
print(arr_to_split)
# 输出:
# [[ 0  1  2]
#  [ 3  4  5]
#  [ 6  7  8]
#  [ 9 10 11]]

# 垂直分割
vsplit_result = np.vsplit(arr_to_split, 2)
print("垂直分割结果:")
for i, part in enumerate(vsplit_result):
    print(f"第{i+1}部分:")
    print(part)
# 输出:
# 第1部分:
# [[0 1 2]
#  [3 4 5]]
# 第2部分:
# [[ 6  7  8]
#  [ 9 10 11]]
```

---

## 5. 元素级运算

NumPy支持向量化的元素级运算，这些运算比Python循环快得多。

### 5.1 基本算术运算

```python
# 创建测试数组
arr1 = np.array([1, 2, 3, 4])
arr2 = np.array([10, 20, 30, 40])
scalar = 5

print("数组1:", arr1)
print("数组2:", arr2)

# 加法
print("数组相加:", arr1 + arr2)
# 输出: 数组相加: [11 22 33 44]

print("标量加法:", arr1 + scalar)
# 输出: 标量加法: [6 7 8 9]

# 减法
print("数组相减:", arr2 - arr1)
# 输出: 数组相减: [ 9 18 27 36]

# 乘法
print("数组相乘:", arr1 * arr2)
# 输出: 数组相乘: [ 10  40  90 160]

print("标量乘法:", arr1 * scalar)
# 输出: 标量乘法: [ 5 10 15 20]

# 除法
print("数组相除:", arr2 / arr1)
# 输出: 数组相除: [10. 10. 10. 10.]

# 整除
print("整除:", arr2 // arr1)
# 输出: 整除: [10 10 10 10]

# 取余
print("取余:", arr2 % arr1)
# 输出: 取余: [0 0 0 0]

# 幂运算
print("幂运算:", arr1 ** 2)
# 输出: 幂运算: [ 1  4  9 16]
```

### 5.2 比较运算

```python
arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.array([1, 3, 2, 4, 6])

print("相等比较:", arr1 == arr2)
# 输出: 相等比较: [ True False False  True False]

print("大于比较:", arr1 > arr2)
# 输出: 大于比较: [False False  True False False]

print("小于等于比较:", arr1 <= 3)
# 输出: 小于等于比较: [ True  True  True False False]

# 使用比较结果作为索引
print("大于3的元素:", arr1[arr1 > 3])
# 输出: 大于3的元素: [4 5]
```

### 5.3 数学函数

```python
import numpy as np

# 三角函数
angles = np.array([0, np.pi/6, np.pi/4, np.pi/3, np.pi/2])
print("角度:", angles)
print("正弦值:", np.sin(angles))
# 输出: 正弦值: [0.         0.5        0.70710678 0.8660254  1.        ]

print("余弦值:", np.cos(angles))
# 输出: 余弦值: [1.         0.8660254  0.70710678 0.5        0.        ]

# 指数和对数函数
numbers = np.array([1, 2, 3, 4, 5])
print("指数函数:", np.exp(numbers))
# 输出: 指数函数: [  2.71828183   7.3890561   20.08553692  54.59815003 148.4131591 ]

print("自然对数:", np.log(numbers))
# 输出: 自然对数: [0.         0.69314718 1.09861229 1.38629436 1.60943791]

print("以10为底的对数:", np.log10(numbers))
# 输出: 以10为底的对数: [0.         0.30103    0.47712125 0.60205999 0.69897   ]

# 平方根
print("平方根:", np.sqrt(numbers))
# 输出: 平方根: [1.         1.41421356 1.73205081 2.         2.23606798]

# 绝对值
negative_nums = np.array([-3, -2, -1, 0, 1, 2, 3])
print("绝对值:", np.abs(negative_nums))
# 输出: 绝对值: [3 2 1 0 1 2 3]
```

### 5.4 取整函数

```python
float_arr = np.array([-2.7, -1.3, -0.5, 0.5, 1.3, 2.7])
print("原始数组:", float_arr)

print("向下取整:", np.floor(float_arr))
# 输出: 向下取整: [-3. -2. -1.  0.  1.  2.]

print("向上取整:", np.ceil(float_arr))
# 输出: 向上取整: [-2. -1. -0.  1.  2.  3.]

print("四舍五入:", np.round(float_arr))
# 输出: 四舍五入: [-3. -1. -0.  0.  1.  3.]

print("截断取整:", np.trunc(float_arr))
# 输出: 截断取整: [-2. -1. -0.  0.  1.  2.]
```

### 5.5 条件函数

```python
arr = np.array([-2, -1, 0, 1, 2])

# where函数：条件选择
result = np.where(arr > 0, arr, 0)  # 正数保持不变，负数和零变为0
print("条件替换:", result)
# 输出: 条件替换: [0 0 0 1 2]

# 复杂条件
result2 = np.where(arr > 0, 'positive', np.where(arr < 0, 'negative', 'zero'))
print("分类标签:", result2)
# 输出: 分类标签: ['negative' 'negative' 'zero' 'positive' 'positive']

# clip函数：限制数值范围
clipped = np.clip(arr, -1, 1)
print("限制在[-1,1]范围:", clipped)
# 输出: 限制在[-1,1]范围: [-1 -1  0  1  1]
```

---

## 6. 聚合函数

聚合函数用于对数组进行统计计算，可以沿着指定轴进行操作。

### 6.1 基本统计函数

```python
# 创建二维测试数组
arr = np.array([[1, 2, 3, 4],
                [5, 6, 7, 8],
                [9, 10, 11, 12]])
print("测试数组:")
print(arr)
# 输出:
# [[ 1  2  3  4]
#  [ 5  6  7  8]
#  [ 9 10 11 12]]

# 求和
print("所有元素求和:", np.sum(arr))
# 输出: 所有元素求和: 78

print("沿axis=0求和（列求和）:", np.sum(arr, axis=0))
# 输出: 沿axis=0求和（列求和）: [15 18 21 24]

print("沿axis=1求和（行求和）:", np.sum(arr, axis=1))
# 输出: 沿axis=1求和（行求和）: [10 26 42]

# 最大值和最小值
print("最大值:", np.max(arr))
# 输出: 最大值: 12

print("最小值:", np.min(arr))
# 输出: 最小值: 1

print("每列最大值:", np.max(arr, axis=0))
# 输出: 每列最大值: [ 9 10 11 12]

print("每行最小值:", np.min(arr, axis=1))
# 输出: 每行最小值: [1 5 9]
```

### 6.2 位置相关函数

```python
arr = np.array([3, 1, 4, 1, 5, 9, 2, 6])
print("数组

:", arr)
# 输出: 数组: [3 1 4 1 5 9 2 6]

# 找到最大值和最小值的索引
print("最大值索引:", np.argmax(arr))
# 输出: 最大值索引: 5

print("最小值索引:", np.argmin(arr))
# 输出: 最小值索引: 1

# 二维数组中的位置索引
arr2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("二维数组:")
print(arr2d)

print("每列最大值索引:", np.argmax(arr2d, axis=0))
# 输出: 每列最大值索引: [2 2 2]

print("每行最大值索引:", np.argmax(arr2d, axis=1))
# 输出: 每行最大值索引: [2 2 2]
```

### 6.3 平均值和标准差

```python
data = np.array([[1, 2, 3, 4],
                 [5, 6, 7, 8],
                 [9, 10, 11, 12]])

# 平均值
print("整体平均值:", np.mean(data))
# 输出: 整体平均值: 6.5

print("每列平均值:", np.mean(data, axis=0))
# 输出: 每列平均值: [5. 6. 7. 8.]

print("每行平均值:", np.mean(data, axis=1))
# 输出: 每行平均值: [ 2.5  6.5 10.5]

# 中位数
print("中位数:", np.median(data))
# 输出: 中位数: 6.5

# 标准差
print("标准差:", np.std(data))
# 输出: 标准差: 3.452052529534663

# 方差
print("方差:", np.var(data))
# 输出: 方差: 11.916666666666666

# 分位数
print("25%分位数:", np.percentile(data, 25))
# 输出: 25%分位数: 3.75

print("75%分位数:", np.percentile(data, 75))
# 输出: 75%分位数: 9.25
```

### 6.4 累积函数

```python
arr = np.array([1, 2, 3, 4, 5])
print("原始数组:", arr)

# 累积和
print("累积和:", np.cumsum(arr))
# 输出: 累积和: [ 1  3  6 10 15]

# 累积积
print("累积积:", np.cumprod(arr))
# 输出: 累积积: [  1   2   6  24 120]

# 二维数组的累积操作
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print("二维数组累积和（axis=0）:")
print(np.cumsum(arr2d, axis=0))
# 输出:
# [[1 2 3]
#  [5 7 9]]

print("二维数组累积和（axis=1）:")
print(np.cumsum(arr2d, axis=1))
# 输出:
# [[ 1  3  6]
#  [ 4  9 15]]
```

### 6.5 逻辑运算

```python
# 布尔数组
bool_arr = np.array([True, False, True, False, True])
print("布尔数组:", bool_arr)

# 逻辑运算
print("any (至少一个True):", np.any(bool_arr))
# 输出: any (至少一个True): True

print("all (所有都是True):", np.all(bool_arr))
# 输出: all (所有都是True): False

# 数值条件的逻辑运算
numbers = np.array([1, 2, 3, 4, 5])
print("是否有大于3的数:", np.any(numbers > 3))
# 输出: 是否有大于3的数: True

print("是否所有数都大于0:", np.all(numbers > 0))
# 输出: 是否所有数都大于0: True

print("满足条件的元素个数:", np.sum(numbers > 3))
# 输出: 满足条件的元素个数: 2
```

---

## 7. 广播机制

NumPy的广播机制允许不同形状的数组进行算术运算，这是NumPy的强大特性之一。

### 7.1 广播的基本原理

```python
# 标量与数组的广播
arr = np.array([1, 2, 3, 4])
scalar = 10

result = arr + scalar
print("数组:", arr)
print("标量:", scalar)
print("广播结果:", result)
# 输出: 广播结果: [11 12 13 14]

# 一维数组与二维数组的广播
arr1d = np.array([1, 2, 3])
arr2d = np.array([[10], [20], [30]])

print("一维数组形状:", arr1d.shape)  # (3,)
print("二维数组形状:", arr2d.shape)  # (3, 1)

result = arr1d + arr2d
print("广播结果:")
print(result)
# 输出:
# [[11 12 13]
#  [21 22 23]
#  [31 32 33]]
print("结果形状:", result.shape)  # (3, 3)
```

### 7.2 广播规则详解

```python
# 规则1：从右侧开始比较维度
print("=== 广播规则演示 ===")

# 示例1：兼容的形状
a = np.ones((3, 4))      # 形状: (3, 4)
b = np.ones((4,))        # 形状: (4,)
print("数组a形状:", a.shape)
print("数组b形状:", b.shape)
print("广播后结果形状:", (a + b).shape)
# 输出: 广播后结果形状: (3, 4)

# 示例2：添加新轴
a = np.ones((3, 1))      # 形状: (3, 1)
b = np.ones((1, 4))      # 形状: (1, 4)
print("数组a形状:", a.shape)
print("数组b形状:", b.shape)
print("广播后结果形状:", (a + b).shape)
# 输出: 广播后结果形状: (3, 4)

# 示例3：复杂的广播
a = np.ones((2, 3, 4))   # 形状: (2, 3, 4)
b = np.ones((3, 1))      # 形状: (3, 1)
print("数组a形状:", a.shape)
print("数组b形状:", b.shape)
print("广播后结果形状:", (a + b).shape)
# 输出: 广播后结果形状: (2, 3, 4)
```

### 7.3 广播的实际应用

```python
# 应用1：图像处理中的操作
# 模拟一个RGB图像 (高度, 宽度, 颜色通道)
image = np.random.randint(0, 256, (100, 100, 3), dtype=np.uint8)
print("图像形状:", image.shape)

# 调整亮度（广播标量）
brighter_image = np.clip(image + 50, 0, 255)
print("调整亮度后形状:", brighter_image.shape)

# 调整颜色通道（广播一维数组）
color_adjustment = np.array([1.2, 1.0, 0.8])  # R, G, B调整系数
adjusted_image = np.clip(image * color_adjustment, 0, 255)
print("颜色调整后形状:", adjusted_image.shape)

# 应用2：数据标准化
data = np.random.randn(100, 5)  # 100个样本，5个特征
print("原始数据形状:", data.shape)

# 计算每个特征的均值和标准差
mean = np.mean(data, axis=0)    # 形状: (5,)
std = np.std(data, axis=0)      # 形状: (5,)

# 标准化（广播）
standardized_data = (data - mean) / std
print("标准化后形状:", standardized_data.shape)
print("标准化后每列均值:", np.mean(standardized_data, axis=0))
print("标准化后每列标准差:", np.std(standardized_data, axis=0))
```

### 7.4 广播的注意事项

```python
# 不兼容的形状会导致错误
try:
    a = np.ones((3, 4))
    b = np.ones((2, 3))
    result = a + b  # 这会引发错误
except ValueError as e:
    print("广播错误:", e)

# 使用reshape解决形状不兼容问题
a = np.ones((3, 4))
b = np.ones((3,))

# 方法1：增加维度
b_reshaped = b[:, np.newaxis]  # 变为 (3, 1)
result1 = a + b_reshaped
print("方法1结果形状:", result1.shape)

# 方法2：使用reshape
b_reshaped2 = b.reshape(-1, 1)  # 变为 (3, 1)
result2 = a + b_reshaped2
print("方法2结果形状:", result2.shape)

# 显示广播过程
print("=== 广播过程可视化 ===")
a = np.array([[1], [2], [3]])       # (3, 1)
b = np.array([10, 20, 30, 40])      # (4,)
print("数组a:")
print(a)
print("数组b:")
print(b)
print("广播结果:")
print(a + b)
# 输出:
# [[11 21 31 41]
#  [12 22 32 42]
#  [13 23 33 43]]
```

---

## 8. 线性代数操作

NumPy提供了丰富的线性代数功能，包括矩阵运算、特征值计算等。

### 8.1 矩阵乘法

```python
# 创建测试矩阵
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
vector = np.array([1, 2])

print("矩阵A:")
print(A)
print("矩阵B:")
print(B)
print("向量:", vector)

# 矩阵乘法：使用np.dot()
dot_result = np.dot(A, B)
print("np.dot(A, B):")
print(dot_result)
# 输出:
# [[19 22]
#  [43 50]]

# 矩阵乘法：使用@运算符（Python 3.5+）
at_result = A @ B
print("A @ B:")
print(at_result)
# 输出:
# [[19 22]
#  [43 50]]

# 矩阵与向量相乘
matrix_vector = A @ vector
print("矩阵与向量相乘:", matrix_vector)
# 输出: 矩阵与向量相乘: [ 5 11]

# 元素级乘法（不是矩阵乘法）
element_wise = A * B
print("元素级乘法:")
print(element_wise)
# 输出:
# [[ 5 12]
#  [21 32]]
```

### 8.2 矩阵的基本属性和操作

```python
# 创建测试矩阵
matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("原始矩阵:")
print(matrix)

# 矩阵转置
transpose = matrix.T
print("转置矩阵:")
print(transpose)

# 矩阵的迹（对角线元素之和）
trace = np.trace(matrix)
print("矩阵的迹:", trace)
# 输出: 矩阵的迹: 15

# 矩阵的行列式
det = np.linalg.det(matrix)
print("行列式:", det)
# 输出: 行列式: 6.661338147750939e-16 (接近0，说明矩阵奇异)

# 创建可逆矩阵
invertible_matrix = np.array([[1, 2], [3, 5]])
print("可逆矩阵:")
print(invertible_matrix)

det_inv = np.linalg.det(invertible_matrix)
print("可逆矩阵的行列式:", det_inv)
# 输出: 可逆矩阵的行列式: -1.0

# 矩阵求逆
inverse = np.linalg.inv(invertible_matrix)
print("逆矩阵:")
print(inverse)
# 输出:
# [[-5.  2.]
#  [ 3. -1.]]

# 验证逆矩阵
identity = invertible_matrix @ inverse
print("验证：A @ A^(-1) =")
print(identity)
# 输出:
# [[1. 0.]
#  [0. 1.]]
```

### 8.3 线性方程组求解

```python
# 求解线性方程组 Ax = b
# 例如：x + 2y = 5
#      3x + 5y = 13

A = np.array([[1, 2], [3, 5]])
b = np.array([5, 13])

print("系数矩阵A:")
print(A)
print("常数向量b:", b)

# 求解方程组
x = np.linalg.solve(A, b)
print("解向量x:", x)
# 输出: 解向量x: [1. 2.]

# 验证解
verification = A @ x
print("验证 A @ x =", verification)
print("应该等于 b =", b)

# 超定或欠定系统的最小二乘解
A_overdetermined = np.array([[1, 1], [1, 2], [1, 3]])
b_overdetermined = np.array([2, 3, 4])

print("超定系统矩阵A:")
print(A_overdetermined)
print("超定系统向量b:", b_overdetermined)

# 最小二乘解
x_lstsq, residuals, rank, s = np.linalg.lstsq(A_overdetermined, b_overdetermined, rcond=None)
print("最小二乘解:", x_lstsq)
print("残差:", residuals)
```

### 8.4 特征值和特征向量

```python
# 创建对称矩阵（保证特征值为实数）
symmetric_matrix = np.array([[4, 2], [2, 3]])
print("对称矩阵:")
print(symmetric_matrix)

# 计算特征值和特征向量
eigenvalues, eigenvectors = np.linalg.eig(symmetric_matrix)
print("特征值:", eigenvalues)
print("特征向量:")
print(eigenvectors)

# 验证特征值和特征向量
print("=== 验证特征值和特征向量 ===")
for i in range(len(eigenvalues)):
    eigenval = eigenvalues[i]
    eigenvec = eigenvectors[:, i]
    
    print(f"特征值 {eigenval:.4f}, 特征向量 {eigenvec}")
    
    # A * v = λ * v
    left_side = symmetric_matrix @ eigenvec
    right_side = eigenval * eigenvec
    
    print(f"A @ v = {left_side}")
    print(f"λ @ v = {right_side}")
    print(f"误差: {np.allclose(left_side, right_side)}")
    print()
```

### 8.5 奇异值分解(SVD)

```python
# 创建测试矩阵
matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]])
print("原始矩阵 (4x3):")
print(matrix)

# 奇异值分解
U, s, Vt = np.linalg.svd(matrix)

print("U 矩阵形状:", U.shape)
print("奇异值 s:", s)
print("V^T 矩阵形状:", Vt.shape)

# 重构矩阵
# 由于矩阵不是方阵，需要调整S的形状
S = np.zeros(matrix.shape)
S[:min(matrix.shape), :min(matrix.shape)] = np.diag(s)

reconstructed = U @ S @ Vt
print("重构矩阵:")
print(reconstructed)

# 验证重构精度
print("重构误差:", np.allclose(matrix, reconstructed))

# 低秩近似
k = 2  # 保留前k个奇异值
matrix_lowrank = U[:, :k] @ np.diag(s[:k]) @ Vt[:k, :]
print(f"保留前{k}个奇异值的低秩近似:")
print(matrix_lowrank)
```

### 8.6 矩阵范数和条件数

```python
# 创建测试矩阵
A = np.array([[3, 4], [0, 5]])
print("矩阵A:")
print(A)

# 各种范数
print("Frobenius范数:", np.linalg.norm(A))
print("1-范数:", np.linalg.norm(A, ord=1))
print("无穷范数:", np.linalg.norm(A, ord=np.inf))
print("2-范数:", np.linalg.norm(A, ord=2))

# 条件数
cond_number = np.linalg.cond(A)
print("条件数:", cond_number)

# 矩阵的秩
rank = np.linalg.matrix_rank(A)
print("矩阵的秩:", rank)

# 病态矩阵示例
ill_conditioned = np.array([[1, 1], [1, 1.0001]])
print("病态矩阵:")
print(ill_conditioned)
print("病态矩阵的条件数:", np.linalg.cond(ill_conditioned))
```

---

## 9. 随机数生成

NumPy提供了强大的随机数生成功能，用于模拟、采样和随机化操作。

### 9.1 基本随机数生成

```python
# 设置随机种子以获得可重复的结果
np.random.seed(42)

# 生成0-1之间的均匀分布随机数
uniform_random = np.random.rand(3, 4)
print("均匀分布随机数 (3x4):")
print(uniform_random)

# 生成指定范围内的随机整数
random_integers = np.random.randint(1, 10, size=(2, 5))
print("1-9之间的随机整数 (2x5):")
print(random_integers)

# 标准正态分布随机数
normal_random = np.random.randn(3, 3)
print("标准正态分布随机数 (3x3):")
print(normal_random)

# 指定均值和标准差的正态分布
normal_custom = np.random.normal(loc=100, scale=15, size=(2, 4))
print("正态分布随机数 (均值=100, 标准差=15):")
print(normal_custom)
```

### 9.2 各种概率分布

```python
# 设置随机种子
np.random.seed(123)

# 二项分布
binomial = np.random.binomial(n=10, p=0.3, size=8)
print("二项分布 (n=10, p=0.3):", binomial)

# 泊松分布
poisson = np.random.poisson(lam=2.0, size=10)
print("泊松分布 (λ=2.0):", poisson)

# 指数分布
exponential = np.random.exponential(scale=2.0, size=6)
print("指数分布 (scale=2.0):", exponential)

# 均匀分布（指定范围）
uniform = np.random.uniform(low=5, high=15, size=8)
print("均匀分布 (5-15):", uniform)

# Gamma分布
gamma = np.random.gamma(shape=2, scale=2, size=6)
print("Gamma分布 (shape=2, scale=2):", gamma)

# Beta分布
beta = np.random.beta(a=2, b=5, size=6)
print("Beta分布 (a=2, b=5):", beta)
```

### 9.3 数组的随机操作

```python
# 创建测试数组
original_array = np.arange(10)
print("原始数组:", original_array)

# 随机打乱数组
shuffled = original_array.copy()
np.random.shuffle(shuffled)
print("打乱后:", shuffled)

# 随机选择元素（有放回）
choices = np.random.choice(original_array, size=8, replace=True)
print("有放回随机选择:", choices)

# 随机选择元素（无放回）
choices_no_replace = np.random.choice(original_array, size=5, replace=False)
print("无放回随机选择:", choices_no_replace)

# 带权重的随机选择
weights = [0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1]  # 均等权重
weighted_choices = np.random.choice(original_array, size=8, p=weights)
print("带权重随机选择:", weighted_choices)

# 随机排列
permutation = np.random.permutation(original_array)
print("随机排列:", permutation)

# 对2D数组进行行的随机排列
matrix_2d = np.arange(12).reshape(3, 4)
print("原始2D数组:")
print(matrix_2d)

shuffled_rows = np.random.permutation(matrix_2d)
print("行随机排列后:")
print(shuffled_rows)
```

### 9.4 随机采样应用

```python
# 蒙特卡罗方法估算π
def estimate_pi(n_samples=10000):
    # 在单位正方形内生成随机点
    x = np.random.uniform(-1, 1, n_samples)
    y = np.random.uniform(-1, 1, n_samples)
    
    # 计算点到原点的距离
    distances = np.sqrt(x**2 + y**2)
    
    # 计算落在单位圆内的点的数量
    inside_circle = np.sum(distances <= 1)
    
    # 估算π
    pi_estimate = 4 * inside_circle / n_samples
    return pi_estimate

pi_est = estimate_pi(100000)
print(f"蒙特卡罗方法估算的π值: {pi_est:.4f}")
print(f"真实π值: {np.pi:.4f}")
print(f"误差: {abs(pi_est - np.pi):.4f}")

# 随机游走模拟
def random_walk(steps=1000):
    # 随机步长：-1 或 1
    steps_array = np.random.choice([-1, 1], size=steps)
    # 累积求和得到位置
    position = np.cumsum(steps_array)
    return position

walk = random_walk(1000)
print(f"随机游走1000步后的位置: {walk[-1]}")
print(f"游走过程中的最大位置: {np.max(walk)}")
print(f"游走过程中的最小位置: {np.min(walk)}")
```

### 9.5 新版随机数生成器

```python
# NumPy 1.17+ 推荐使用的新API
from numpy.random import default_rng

# 创建随机数生成器
rng = default_rng(seed=42)

print("=== 新版随机数生成器 ===")

# 生成随机数
new_random = rng.random((2, 3))
print("新版random()方法:")
print(new_random)

# 生成随机整数
new_integers = rng.integers(1, 10, size=(2, 4))
print("新版integers()方法:")
print(new_integers)

# 正态分布
new_normal = rng.normal(0, 1, size=(2, 3))
print("新版normal()方法:")
print(new_normal)

# 随机选择
choices_new = rng.choice([1, 2, 3, 4, 5], size=8, replace=True)
print("新版choice()方法:", choices_new)

# 打乱数组
arr_to_shuffle = np.arange(10)
rng.shuffle(arr_to_shuffle)
print("新版shuffle()后:", arr_to_shuffle)
```

---

## 10. 文件的保存与加载

NumPy提供了多种保存和加载数组数据的方法，适用于不同的使用场景。

### 10.1 二进制格式保存和加载

```python
# 创建测试数据
data_array = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("原始数据:")
print(data_array)

# 保存单个数组到.npy文件
np.save('test_data.npy', data_array)
print("数据已保存到 test_data.npy")

# 从.npy文件加载数组
loaded_data = np.load('test_data.npy')
print("从文件加载的数据:")
print(loaded_data)
print("数据是否相等:", np.array_equal(data_array, loaded_data))

# 保存多个数组到.npz文件
array1 = np.array([1, 2, 3, 4, 5])
array2 = np.array([[10, 20], [30, 40]])
array3 = np.linspace(0, 1, 10)

# 保存多个数组（未压缩）
np.savez('multiple_arrays.npz', 
         first=array1, 
         second=array2, 
         third=array3)
print("多个数组已保存到 multiple_arrays.npz")

# 加载多个数组
loaded_multiple = np.load('multiple_arrays.npz')
print("加载的数组名称:", loaded_multiple.files)
print("第一个数组:", loaded_multiple['first'])
print("第二个数组:")
print(loaded_multiple['second'])
print("第三个数组:", loaded_multiple['third'])

# 保存多个数组（压缩）
np.savez_compressed('compressed_arrays.npz', 
                   first=array1, 
                   second=array2, 
                   third=array3)
print("压缩的多个数组已保存到 compressed_arrays.npz")
```

### 10.2 文本格式保存和加载

```python
# 创建测试数据
data_2d = np.array([[1.1, 2.2, 3.3],
                    [4.4, 5.5, 6.6],
                    [7.7, 8.8, 9.9]])

print("要保存的2D数据:")
print(data_2d)

# 保存为文本文件
np.savetxt('data.txt', data_2d, fmt='%.2f', delimiter=',')
print("数据已保存到 data.txt (CSV格式)")

# 保存时添加头信息
np.savetxt('data_with_header.txt', data_2d, 
           fmt='%.2f', delimiter=',',
           header='Column1,Column2,Column3',
           comments='# ')
print("带头信息的数据已保存到 data_with_header.txt")

# 从文本文件加载数据
loaded_from_txt = np.loadtxt('data.txt', delimiter=',')
print("从文本文件加载的数据:")
print(loaded_from_txt)
print("数据是否相等:", np.allclose(data_2d, loaded_from_txt))

# 加载时跳过行和选择列
print("=== 高级文本加载选项 ===")

# 创建更复杂的测试文件
complex_data = np.array([[1, 2, 3, 4, 5],
                         [6, 7, 8, 9, 10],
                         [11, 12, 13, 14, 15]])

np.savetxt('complex_data.txt', complex_data, 
           fmt='%d', delimiter=' ',
           header='Col1

 Col2 Col3 Col4 Col5',
           comments='# ')

# 加载时跳过前几行
partial_data = np.loadtxt('complex_data.txt', skiprows=1)
print("跳过头行加载的数据:")
print(partial_data)

# 只加载指定列
selected_columns = np.loadtxt('complex_data.txt', skiprows=1, usecols=(0, 2, 4))
print("只加载第1, 3, 5列:")
print(selected_columns)

# 处理不同数据类型的文件
mixed_data = np.array([['Alice', 25, 1.75],
                       ['Bob', 30, 1.80],
                       ['Charlie', 35, 1.65]], dtype=object)

# 保存混合数据
np.savetxt('mixed_data.txt', mixed_data, fmt='%s', delimiter=',')
print("混合数据已保存")

# 使用genfromtxt加载混合数据（更强大的加载函数）
loaded_mixed = np.genfromtxt('mixed_data.txt', delimiter=',', dtype=None, 
                            names=True, encoding='utf-8')
print("使用genfromtxt加载的结构化数据:", type(loaded_mixed))
```

### 10.3 处理缺失值

```python
# 创建包含缺失值的数据
data_with_nan = np.array([[1.0, 2.0, np.nan],
                          [4.0, np.nan, 6.0],
                          [7.0, 8.0, 9.0]])

print("包含NaN的数据:")
print(data_with_nan)

# 保存包含NaN的数据
np.save('data_with_nan.npy', data_with_nan)

# 加载并处理NaN
loaded_nan_data = np.load('data_with_nan.npy')
print("加载的包含NaN的数据:")
print(loaded_nan_data)

# 检查NaN值
print("NaN位置:")
print(np.isnan(loaded_nan_data))

# 填充NaN值
filled_data = np.nan_to_num(loaded_nan_data, nan=0.0)
print("NaN填充为0后:")
print(filled_data)

# 使用genfromtxt处理缺失值文本文件
# 创建包含缺失值的文本文件内容
text_with_missing = """1.0,2.0,3.0
4.0,,6.0
7.0,8.0,
10.0,11.0,12.0"""

with open('missing_data.csv', 'w') as f:
    f.write(text_with_missing)

# 使用genfromtxt加载，自动处理缺失值
loaded_missing = np.genfromtxt('missing_data.csv', delimiter=',', filling_values=0)
print("自动处理缺失值后的数据:")
print(loaded_missing)
```

### 10.4 性能比较和最佳实践

```python
import time

# 创建大型测试数据
large_data = np.random.randn(1000, 1000)

print("=== 保存/加载性能比较 ===")

# 测试.npy格式（二进制）
start_time = time.time()
np.save('large_data.npy', large_data)
npy_save_time = time.time() - start_time

start_time = time.time()
loaded_npy = np.load('large_data.npy')
npy_load_time = time.time() - start_time

print(f".npy格式 - 保存时间: {npy_save_time:.4f}秒, 加载时间: {npy_load_time:.4f}秒")

# 测试.txt格式（文本）
start_time = time.time()
np.savetxt('large_data.txt', large_data)
txt_save_time = time.time() - start_time

start_time = time.time()
loaded_txt = np.loadtxt('large_data.txt')
txt_load_time = time.time() - start_time

print(f".txt格式 - 保存时间: {txt_save_time:.4f}秒, 加载时间: {txt_load_time:.4f}秒")

# 测试压缩格式
start_time = time.time()
np.savez_compressed('large_data_compressed.npz', data=large_data)
compressed_save_time = time.time() - start_time

start_time = time.time()
loaded_compressed = np.load('large_data_compressed.npz')['data']
compressed_load_time = time.time() - start_time

print(f"压缩.npz格式 - 保存时间: {compressed_save_time:.4f}秒, 加载时间: {compressed_load_time:.4f}秒")

# 文件大小比较
import os
npy_size = os.path.getsize('large_data.npy') / (1024*1024)  # MB
txt_size = os.path.getsize('large_data.txt') / (1024*1024)  # MB
compressed_size = os.path.getsize('large_data_compressed.npz') / (1024*1024)  # MB

print(f"文件大小比较:")
print(f".npy文件: {npy_size:.2f} MB")
print(f".txt文件: {txt_size:.2f} MB") 
print(f"压缩.npz文件: {compressed_size:.2f} MB")

# 清理临时文件
import os
temp_files = ['test_data.npy', 'multiple_arrays.npz', 'compressed_arrays.npz',
              'data.txt', 'data_with_header.txt', 'complex_data.txt',
              'mixed_data.txt', 'data_with_nan.npy', 'missing_data.csv',
              'large_data.npy', 'large_data.txt', 'large_data_compressed.npz']

for file in temp_files:
    try:
        os.remove(file)
        print(f"已删除临时文件: {file}")
    except FileNotFoundError:
        pass
```

---

## 总结

本文档详细介绍了NumPy库的主要功能和使用方法，包括：

### 核心概念
- **数组创建**：从基本的`np.array()`到专用函数如`np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`
- **数组属性**：理解`shape`, `ndim`, `size`, `dtype`等重要属性
- **索引和切片**：掌握基本索引、高级索引和布尔索引的使用

### 数据操作
- **形状操作**：使用`reshape()`, `flatten()`, `transpose()`等改变数组结构
- **元素级运算**：向量化的数学运算，比Python循环快得多
- **聚合函数**：统计计算如`sum()`, `mean()`, `std()`等

### 高级功能
- **广播机制**：NumPy的强大特性，允许不同形状数组间的运算
- **线性代数**：矩阵运算、求解线性方程组、特征值分解等
- **随机数生成**：各种概率分布的随机数生成和随机采样

### 数据持久化
- **文件I/O**：二进制格式(.npy, .npz)和文本格式的保存与加载
- **性能考虑**：不同格式的速度和存储空间比较

### 最佳实践建议

1. **选择合适的数据类型**：使用`dtype`参数优化内存使用
2. **利用向量化运算**：避免Python循环，使用NumPy的向量化操作
3. **理解广播机制**：合理利用广播避免不必要的内存复制
4. **选择合适的文件格式**：
   - 临时存储和高性能需求：使用`.npy`
   - 长期存储和跨平台：使用`.npz`压缩格式
   - 人类可读和调试：使用文本格式
5. **内存管理**：对于大型数组，注意视图(view)和副本(copy)的区别

NumPy是Python科学计算生态系统的基础，掌握这些核心功能将为后续学习pandas、scikit-learn、matplotlib等库打下坚实基础。建议通过实际项目练习来加深理解和掌握这些概念。

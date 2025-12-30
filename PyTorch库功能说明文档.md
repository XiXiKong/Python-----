# PyTorch库功能说明文档

## 目录
1. [简介](#1-简介)
2. [安装](#2-安装)
3. [核心概念](#3-核心概念)
4. [张量操作基础](#4-张量操作基础)
5. [自动微分机制](#5-自动微分机制)
6. [计算图](#6-计算图)
7. [神经网络模块](#7-神经网络模块)
8. [数据加载和处理](#8-数据加载和处理)
9. [优化器和损失函数](#9-优化器和损失函数)
10. [模型训练和评估](#10-模型训练和评估)
11. [常用代码示例](#11-常用代码示例)
12. [常见问题](#12-常见问题)
13. [数据类型说明](#13-数据类型说明)

---

## 1. 简介

PyTorch是一个开源的机器学习库，广泛用于深度学习研究和生产环境。它由Facebook AI Research团队开发，提供了强大的张量计算功能（类似于NumPy），以及深度神经网络的构建和训练工具。

PyTorch以其动态计算图和"define-by-run"的特性而闻名，这意味着神经网络的结构可以在运行时定义和修改，这使得调试和实验变得更加直观和灵活。

### 主要特点
- **动态计算图**: PyTorch使用动态计算图（也称为即时执行），使得模型构建和调试更加灵活。与静态图框架不同，PyTorch在代码执行时构建计算图，这使得调试更加直观。
- **Python优先**: 设计理念以Python为核心，易于学习和使用。PyTorch的API设计尽可能接近Python的使用习惯，使得研究人员和开发者能够快速上手。
- **强大的GPU支持**: 提供高效的GPU加速计算，支持CUDA和cuDNN，能够显著加速模型训练和推理过程。
- **丰富的生态系统**: 包含计算机视觉（torchvision）、自然语言处理（torchtext）、音频处理（torchaudio）等多个子库，满足不同领域的需求。
- **分布式训练**: 支持多GPU和多节点训练，能够处理大规模数据集和复杂模型。
- **生产就绪**: 提供了TorchServe等工具，便于将模型部署到生产环境。

### 应用领域
- **计算机视觉**: 图像分类、目标检测、语义分割等任务
- **自然语言处理**: 文本分类、机器翻译、问答系统等任务
- **强化学习**: 策略梯度方法、深度Q网络等算法实现
- **生成对抗网络**: 图像生成、风格迁移等创造性任务
- **科学计算**: 物理模拟、数值优化等计算密集型任务

---

## 2. 安装

### CPU版本安装
```bash
pip install torch torchvision torchaudio
```

### GPU版本安装（CUDA）
```bash
# 对于CUDA 11.8
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# 对于CUDA 12.1
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

### 验证安装
```python
import torch
print(torch.__version__)
print(torch.cuda.is_available())  # 检查CUDA是否可用
```

---

## 3. 核心概念

### 3.1 张量（Tensor）
张量是PyTorch中的基本数据结构，类似于NumPy数组，但支持GPU加速。张量可以表示标量（0维张量）、向量（1维张量）、矩阵（2维张量）或更高维度的数组。PyTorch中的张量具有以下特点：
- 可以存储在CPU或GPU内存中
- 支持自动微分（需要设置requires_grad=True）
- 具有数据类型（dtype）和设备（device）属性
- 支持广播操作

### 3.2 自动微分（Autograd）
PyTorch的自动微分系统能够自动计算梯度，是训练神经网络的基础。Autograd通过跟踪所有在张量上的操作来构建计算图，然后使用反向传播算法计算梯度。关键特性包括：
- **计算图**: 动态构建，每次前向传播时重新创建
- **叶子节点**: 用户直接创建的张量，其grad_fn为None
- **梯度计算**: 通过调用.backward()方法计算梯度

### 3.3 神经网络模块（nn.Module）
PyTorch提供了灵活的神经网络构建模块，可以轻松定义和训练各种神经网络。nn.Module是所有神经网络模块的基类，具有以下功能：
- 自动管理模型参数（parameters和buffers）
- 提供模型的训练（train）和评估（eval）模式
- 支持将模型移至GPU（.cuda()或.to('cuda')）
- 提供模型保存和加载功能

### 3.4 优化器（Optimizer）
优化器用于更新神经网络的参数，以最小化损失函数。PyTorch提供了多种优化算法，如SGD、Adam、RMSprop等。优化器的主要功能包括：
- 管理模型参数的更新
- 实现不同的优化算法
- 支持学习率调度
- 提供梯度清零功能（zero_grad()）

---

## 4. 张量操作基础

### 4.1 创建张量
PyTorch提供了多种创建张量的方法，以满足不同的需求。

```python
import torch
import numpy as np

# 从Python列表创建
tensor1 = torch.tensor([1, 2, 3])
print("从列表创建:", tensor1)

# 指定数据类型
float_tensor = torch.tensor([1, 2, 3], dtype=torch.float32)
print("指定数据类型:", float_tensor)

# 创建全零张量
zeros = torch.zeros(2, 3)
print("全零张量:", zeros)

# 创建全零张量并指定数据类型
zeros_float = torch.zeros(2, 3, dtype=torch.float32)
print("全零张量(float):", zeros_float)

# 创建全一张量
ones = torch.ones(2, 3)
print("全一张量:", ones)

# 创建随机张量（0-1均匀分布）
random_tensor = torch.rand(2, 3)
print("随机张量:", random_tensor)

# 创建正态分布随机张量
normal_tensor = torch.randn(2, 3)  # 均值0，标准差1
print("正态分布随机张量:", normal_tensor)

# 创建指定范围的张量
range_tensor = torch.arange(0, 10, 2)  # 从0到10（不包括10），步长为2
print("范围张量:", range_tensor)

# 创建等差数列张量
linspace_tensor = torch.linspace(0, 10, 5)  # 从0到10，均匀分成5个点
print("等差数列张量:", linspace_tensor)

# 从NumPy数组创建
np_array = np.array([1, 2, 3])
tensor_from_numpy = torch.from_numpy(np_array)
print("从NumPy创建:", tensor_from_numpy)

# 创建与现有张量形状相同的全零张量
existing_tensor = torch.tensor([[1, 2], [3, 4]])
zeros_like = torch.zeros_like(existing_tensor)
print("与现有张量形状相同的全零张量:", zeros_like)

# 随机生成浮点数张量（0-1均匀分布）
random_float_tensor = torch.rand(2, 3)
print("随机浮点数张量:", random_float_tensor)

# 随机生成浮点数张量（标准正态分布）
random_normal_tensor = torch.randn(2, 3)  # 均值0，标准差1
print("标准正态分布随机张量:", random_normal_tensor)

# 随机生成整数张量
random_int_tensor = torch.randint(low=0, high=10, size=(2, 3))  # 生成0-9之间的随机整数
print("随机整数张量:", random_int_tensor)

# 指定数据类型生成随机张量
random_float64_tensor = torch.rand(2, 3, dtype=torch.float64)
print("随机float64张量:", random_float64_tensor, "数据类型:", random_float64_tensor.dtype)

random_int32_tensor = torch.randint(low=0, high=100, size=(2, 3), dtype=torch.int32)
print("随机int32张量:", random_int32_tensor, "数据类型:", random_int32_tensor.dtype)
```

### 4.2 张量基本操作
张量支持丰富的操作，包括形状变换、索引、切片和各种数学运算。

```python
# 张量形状和数据类型
x = torch.tensor([[1, 2, 3], [4, 5, 6]])
print("张量形状:", x.shape)
print("数据类型:", x.dtype)
print("张量维度:", x.ndim)
print("张量大小:", x.size())

# 张量索引和切片
print("第一个元素:", x[0, 0])
print("第一行:", x[0, :])
print("第一列:", x[:, 0])

# 修改张量元素
x[0, 0] = 10
print("修改后的张量:", x)

# 张量视图（view）和重塑（reshape）
x = torch.arange(12)  # 创建0到11的一维张量
print("原始张量:", x)

# 重塑为3x4矩阵
reshaped = x.view(3, 4)
print("重塑为3x4:", reshaped)

# 重塑为2x2x3张量
reshaped3d = x.view(2, 2, 3)
print("重塑为2x2x3:", reshaped3d)

# 转置
transposed = x.view(3, 4).t()
print("转置:", transposed)

# 张量运算
a = torch.tensor([1, 2, 3])
b = torch.tensor([4, 5, 6])

# 加法
print("加法:", a + b)
print("加法(torch.add):", torch.add(a, b))

# 减法
print("减法:", a - b)
print("减法(torch.sub):", torch.sub(a, b))

# 乘法
print("元素级乘法:", a * b)
print("元素级乘法(torch.mul):", torch.mul(a, b))

# 除法
print("除法:", b / a)
print("除法(torch.div):", torch.div(b, a))

# 幂运算
print("平方:", torch.pow(a, 2))

# 点积
print("点积:", torch.dot(a, b))

# 矩阵乘法
A = torch.tensor([[1, 2], [3, 4]])
B = torch.tensor([[5, 6], [7, 8]])
print("矩阵乘法:", torch.mm(A, B))
print("矩阵乘法(@):", A @ B)

# 拼接张量
C = torch.tensor([[1, 2]])
D = torch.tensor([[3, 4]])
concatenated = torch.cat([C, D], dim=0)
print("垂直拼接:", concatenated)

concatenated_horizontal = torch.cat([C, D], dim=1)
print("水平拼接:", concatenated_horizontal)
```

### 4.3 张量与GPU
PyTorch支持在CPU和GPU之间移动张量，以利用GPU的并行计算能力。

```python
# 检查GPU是否可用
if torch.cuda.is_available():
    print(f"GPU数量: {torch.cuda.device_count()}")
    print(f"当前GPU: {torch.cuda.get_device_name(0)}")
    
    # 创建GPU张量
    gpu_tensor = torch.tensor([1, 2, 3]).cuda()
    # 或者
    gpu_tensor = torch.tensor([1, 2, 3]).to('cuda')
    
    print("GPU张量:", gpu_tensor)
    print("设备:", gpu_tensor.device)
    
    # 将张量移回CPU
    cpu_tensor = gpu_tensor.cpu()
    print("CPU张量:", cpu_tensor)
    
    # 创建张量时直接指定设备
    direct_gpu_tensor = torch.tensor([1, 2, 3], device='cuda')
    print("直接创建的GPU张量:", direct_gpu_tensor)
    
    # 在GPU上创建张量
    gpu_zeros = torch.zeros(2, 3, device='cuda')
    print("GPU上的全零张量:", gpu_zeros)
else:
    print("CUDA不可用，使用CPU")
    
    # 创建CPU张量
    cpu_tensor = torch.tensor([1, 2, 3])
    print("CPU张量:", cpu_tensor)
    print("设备:", cpu_tensor.device)
```

### 4.4 张量的高级操作
PyTorch提供了许多高级操作来处理张量。

```python
# 张量的统计操作
x = torch.tensor([[1, 2, 3], [4, 5, 6]], dtype=torch.float32)
print("张量:", x)

# 求和
print("所有元素求和:", torch.sum(x))
print("按行求和:", torch.sum(x, dim=1))
print("按列求和:", torch.sum(x, dim=0))

# 求平均值
print("平均值:", torch.mean(x))
print("按行平均值:", torch.mean(x, dim=1))
print("按列平均值:", torch.mean(x, dim=0))

# 求最大值和最小值
print("最大值:", torch.max(x))
print("按列最大值:", torch.max(x, dim=0)[0])
print("按行最大值:", torch.max(x, dim=1)[0])

# 求最大值的索引
print("按列最大值索引:", torch.max(x, dim=0)[1])

# 比较操作
a = torch.tensor([1, 2, 3])
b = torch.tensor([3, 2, 1])
print("大于比较:", a > b)
print("等于比较:", a == b)

# 逻辑操作
print("逻辑与:", torch.logical_and(a > 1, b < 3))
print("逻辑或:", torch.logical_or(a > 2, b < 2))

# 条件选择
condition = torch.tensor([True, False, True])
choices = torch.tensor([10, 20, 30])
print("条件选择:", torch.where(condition, choices, torch.tensor(0)))
```

## 5. 自动微分机制

### 5.1 基本概念
PyTorch的自动微分系统通过`torch.autograd`模块实现，能够自动计算梯度。这是训练神经网络的核心机制，它使得反向传播算法的实现变得简单而高效。

自动微分的关键概念：
- **计算图**: PyTorch在执行操作时动态构建计算图，记录所有操作以便后续计算梯度
- **叶子节点**: 用户直接创建的张量，其`grad_fn`属性为`None`
- **requires_grad**: 控制是否需要计算梯度的标志
- **反向传播**: 通过调用`.backward()`方法计算梯度

### 5.2 计算梯度
PyTorch通过跟踪张量上的操作来自动计算梯度。

```python
# 创建需要计算梯度的张量
x = torch.tensor(2.0, requires_grad=True)
print("x:", x)
print("x.requires_grad:", x.requires_grad)

# 定义计算过程
y = x ** 2 + 3 * x + 1
print("y:", y)

# 计算y关于x的梯度
y.backward()
print("dy/dx:", x.grad)  # 输出: tensor(7.)

# 更复杂的例子
x = torch.tensor([2.0, 3.0], requires_grad=True)
y = x ** 2
z = y.sum()

# 计算z关于x的梯度
z.backward()
print("dz/dx:", x.grad)  # 输出: tensor([4., 6.])

# 验证梯度计算
# 对于 y = x^2，dy/dx = 2x
# 当x=2时，dy/dx=4；当x=3时，dy/dx=6
# z = sum(y) = y1 + y2，所以dz/dx = dy1/dx + dy2/dx = [4, 6]

# 多变量函数的梯度计算
x = torch.tensor(2.0, requires_grad=True)
y = torch.tensor(3.0, requires_grad=True)
z = x ** 2 + y ** 3 + x * y

z.backward()
print("dz/dx:", x.grad)  # 2*x + y = 2*2 + 3 = 7
print("dz/dy:", y.grad)  # 3*y^2 + x = 3*9 + 2 = 29

# 清除梯度
x.grad.data.zero_()
y.grad.data.zero_()
print("清除梯度后x.grad:", x.grad)
print("清除梯度后y.grad:", y.grad)
```

### 5.3 禁用梯度计算
在不需要计算梯度的场景下，可以禁用梯度计算以提高性能。

```python
# 方法1: 使用torch.no_grad()上下文管理器
with torch.no_grad():
    x = torch.tensor([1, 2, 3], dtype=torch.float32)
    y = x * 2
    print("y:", y)
    print("requires_grad:", y.requires_grad)

# 方法2: 使用detach()创建不跟踪梯度的副本
x = torch.tensor([1, 2, 3], dtype=torch.float32, requires_grad=True)
y = x * 2
z = y.detach()  # 创建不跟踪梯度的副本
print("z.requires_grad:", z.requires_grad)

# 方法3: 使用data属性（不推荐，因为不会创建新对象）
x = torch.tensor([1, 2, 3], dtype=torch.float32, requires_grad=True)
y = x * 2
z = y.data  # 获取数据但不跟踪梯度
print("z.requires_grad:", z.requires_grad)

# 在神经网络推理时禁用梯度计算
import torch.nn as nn

model = nn.Linear(3, 2)
input_data = torch.randn(5, 3)

# 推理模式（不计算梯度）
with torch.no_grad():
    output = model(input_data)
    print("推理输出形状:", output.shape)
    print("推理输出是否需要梯度:", output.requires_grad)

# 比较计算梯度和不计算梯度的性能
import time

x = torch.randn(1000, 1000, requires_grad=True)

# 计算梯度
start_time = time.time()
with torch.enable_grad():
    y = torch.sum(x ** 2)
    y.backward()
end_time = time.time()
print(f"计算梯度耗时: {end_time - start_time:.6f}秒")

# 不计算梯度
x = torch.randn(1000, 1000)
start_time = time.time()
with torch.no_grad():
    y = torch.sum(x ** 2)
end_time = time.time()
print(f"不计算梯度耗时: {end_time - start_time:.6f}秒")
```

### 5.4 高级自动微分功能
PyTorch提供了更多高级的自动微分功能。

```python
# Jacobian向量积（JVP）和向量Jacobian积（VJP）
# PyTorch主要使用VJP（反向模式自动微分）

# 计算特定梯度（而非默认的单位梯度）
x = torch.tensor([2., 3.], requires_grad=True)
y = x ** 2
v = torch.tensor([1., 1.])  # 梯度方向向量

# 计算v^T * J，其中J是y对x的Jacobian矩阵
grad = torch.autograd.grad(y, x, grad_outputs=v)
print("Jacobian向量积:", grad)

# 复杂函数的梯度计算
def rosenbrock(x, y):
    return (1 - x) ** 2 + 100 * (y - x ** 2) ** 2

x = torch.tensor(1.0, requires_grad=True)
y = torch.tensor(1.0, requires_grad=True)
z = rosenbrock(x, y)

z.backward()
print("Rosenbrock函数在(1,1)处的梯度:")
print("dz/dx:", x.grad)
print("dz/dy:", y.grad)

# 验证梯度计算
# 对于Rosenbrock函数:
# dz/dx = -2(1-x) - 400x(y-x^2) = -2(1-1) - 400*1(1-1) = 0
# dz/dy = 200(y-x^2) = 200(1-1) = 0
# 在(1,1)处梯度为(0, 0)，这是一个极小值点

# 处理不可微函数
x = torch.tensor(0.0, requires_grad=True)
y = torch.abs(x)  # 绝对值函数在x=0处不可微
y.backward()
print("绝对值函数在x=0处的梯度:", x.grad)  # 输出: tensor(0.)，PyTorch返回子梯度

# 使用clamp函数处理边界
x = torch.tensor(2.0, requires_grad=True)
y = torch.clamp(x, min=0, max=1)  # 将x限制在[0,1]范围内
y.backward()
print("clamp函数的梯度:", x.grad)  # 当x在范围内时梯度为1，否则为0
```

## 6. 计算图

### 6.1 计算图的基本概念

计算图（Computational Graph）是PyTorch中用于表示计算过程的数据结构，它由节点（Node）和边（Edge）组成。在PyTorch中，计算图是动态构建的，这意味着它会在代码执行时实时创建，这也是PyTorch被称为"动态图框架"的原因。

计算图的主要组成部分：
- **节点（Nodes）**：表示张量或操作
- **边（Edges）**：表示数据流或依赖关系
- **叶子节点（Leaf Nodes）**：用户直接创建的张量，其`grad_fn`为`None`
- **根节点（Root Nodes）**：计算结果，通常用于计算梯度

PyTorch的计算图是有向无环图（DAG），数据从叶子节点流向根节点，而梯度则从根节点反向传播回叶子节点。

### 6.2 计算图的构建过程

当对设置了`requires_grad=True`的张量进行操作时，PyTorch会自动构建计算图。每个操作都会创建一个新的节点，并记录操作的函数（`grad_fn`），这样就可以在反向传播时计算梯度。

```python
import torch

# 创建叶子节点
x = torch.tensor(2.0, requires_grad=True)
y = torch.tensor(3.0, requires_grad=True)

# 执行操作，构建计算图
z = x * y  # 创建乘法节点
w = z + x  # 创建加法节点

# 查看计算图结构
print("x的grad_fn:", x.grad_fn)  # None，因为x是叶子节点
print("z的grad_fn:", z.grad_fn)  # <MulBackward0 object>
print("w的grad_fn:", w.grad_fn)  # <AddBackward0 object>

# 查看叶子节点
print("x是否是叶子节点:", x.is_leaf)  # True
print("z是否是叶子节点:", z.is_leaf)   # False
print("w是否是叶子节点:", w.is_leaf)   # False
```

### 6.3 计算图的可视化

为了更好地理解计算图，我们可以使用`torchviz`库来可视化计算图：

```python
# 安装torchviz（如果尚未安装）
# pip install torchviz

from torchviz import make_dot

# 创建计算图
x = torch.tensor(2.0, requires_grad=True)
y = torch.tensor(3.0, requires_grad=True)
z = x * y
w = z + x

# 可视化计算图
dot = make_dot(w, params={'x': x, 'y': y})
dot.render("computation_graph", format="png")  # 保存为PNG文件
```

计算图的可视化示例：

![计算图示例](https://miro.medium.com/v2/resize:fit:1400/1*7G16X5dPjPzrYD1lV0w2Lw.png)

在上图中：
- 蓝色节点表示叶子节点（输入张量）
- 灰色节点表示中间操作结果
- 绿色节点表示最终输出
- 箭头表示数据流方向

### 6.4 计算图的销毁

PyTorch的计算图是动态的，会在以下情况下被销毁：

#### 6.4.1 自动销毁

计算图在以下情况会自动销毁：
- 当计算完成且不再需要时（垃圾回收）
- 当调用`.backward()`后，默认情况下计算图会被释放

```python
# 创建计算图
x = torch.tensor(2.0, requires_grad=True)
y = x * 2
z = y + 1

# 反向传播后，默认情况下计算图会被释放
z.backward()
print("反向传播后y的grad_fn:", y.grad_fn)  # 仍然存在，但会被垃圾回收
```

#### 6.4.2 手动销毁

可以通过以下方式手动销毁计算图：
- 使用`del`删除张量引用
- 调用`torch.cuda.empty_cache()`（针对GPU）
- 使用`with torch.no_grad()`上下文管理器

```python
# 创建计算图
x = torch.tensor(2.0, requires_grad=True)
y = x * 2
z = y + 1

# 手动删除引用
del z
del y
# 此时，与这些张量相关的计算图部分会被垃圾回收
```

### 6.5 保持计算图的操作

有些操作会保持计算图，而有些会破坏它。了解这些操作对于控制内存使用和梯度计算非常重要。

#### 6.5.1 保持计算图的操作

以下操作会保持计算图：

```python
x = torch.tensor(2.0, requires_grad=True)
y = x * 2

# 1. 使用retain_graph()保持计算图
z = y + 1
z.backward(retain_graph=True)  # 保持计算图，可以再次调用backward
print("第一次反向传播后x.grad:", x.grad)  # tensor(2.)

# 再次反向传播
z.backward()
print("第二次反向传播后x.grad:", x.grad)  # tensor(4.)，梯度累加

# 2. 使用create_graph=True创建高阶导数
x.grad.zero_()  # 清零梯度
y = x * 2
z = y + 1

# 计算一阶导数并创建计算图
dz_dx = torch.autograd.grad(z, x, create_graph=True)[0]
print("一阶导数:", dz_dx)  # tensor(2., grad_fn=<MulBackward0>)

# 计算二阶导数
d2z_dx2 = torch.autograd.grad(dz_dx, x)[0]
print("二阶导数:", d2z_dx2)  # tensor(0.)

# 3. 使用clone()保持计算图
x = torch.tensor(2.0, requires_grad=True)
y = x * 2
z = y.clone()  # 克隆操作保持计算图
w = z + 1
w.backward()
print("使用clone()后x.grad:", x.grad)  # tensor(2.)
```

#### 6.5.2 破坏计算图的操作

以下操作会破坏计算图：

```python
x = torch.tensor(2.0, requires_grad=True)
y = x * 2

# 1. 使用detach()破坏计算图
z = y.detach()  # 分离张量，破坏计算图
w = z + 1
w.backward()  # 错误！w没有grad_fn，无法反向传播

# 2. 使用.data属性破坏计算图（不推荐）
z = y.data  # 获取数据但不跟踪梯度
w = z + 1
w.backward()  # 错误！同样无法反向传播

# 3. 使用torch.no_grad()上下文管理器
with torch.no_grad():
    z = y * 3  # 在此上下文中的操作不会构建计算图
w = z + 1
w.backward()  # 错误！z没有grad_fn

# 4. 使用numpy()转换
z = y.numpy()  # 转换为numpy数组，破坏计算图
# z是一个numpy数组，不能用于反向传播

# 5. 使用item()或tolist()
z = y.item()  # 转换为Python标量，破坏计算图
# z是一个Python浮点数，不能用于反向传播
```

### 6.6 计算图与内存管理

计算图会占用内存，特别是在训练大型神经网络时。合理管理计算图对于优化内存使用非常重要。

```python
import torch

# 检查GPU内存使用情况
if torch.cuda.is_available():
    print(f"初始GPU内存使用: {torch.cuda.memory_allocated() / 1024**2:.2f} MB")

# 创建大型计算图
x = torch.randn(1000, 1000, requires_grad=True, device='cuda' if torch.cuda.is_available() else 'cpu')
y = torch.randn(1000, 1000, requires_grad=True, device='cuda' if torch.cuda.is_available() else 'cpu')
z = torch.mm(x, y)
w = z.sum()

if torch.cuda.is_available():
    print(f"创建计算图后GPU内存使用: {torch.cuda.memory_allocated() / 1024**2:.2f} MB")

# 反向传播
w.backward()

if torch.cuda.is_available():
    print(f"反向传播后GPU内存使用: {torch.cuda.memory_allocated() / 1024**2:.2f} MB")

# 清理内存
del x, y, z, w
if torch.cuda.is_available():
    torch.cuda.empty_cache()
    print(f"清理后GPU内存使用: {torch.cuda.memory_allocated() / 1024**2:.2f} MB")
```

### 6.7 高级计算图操作

PyTorch提供了一些高级操作来更精细地控制计算图：

```python
# 1. 梯度检查点（Gradient Checkpointing）
# 通过牺牲计算时间来减少内存使用
from torch.utils.checkpoint import checkpoint

class CheckpointedNet(torch.nn.Module):
    def __init__(self):
        super(CheckpointedNet, self).__init__()
        self.fc1 = torch.nn.Linear(1000, 1000)
        self.fc2 = torch.nn.Linear(1000, 1000)
        self.fc3 = torch.nn.Linear(1000, 10)
        
    def forward(self, x):
        # 使用checkpointing
        x = checkpoint(self.fc1, x)
        x = checkpoint(self.fc2, x)
        return self.fc3(x)

# 2. 自定义函数（自定义前向和反向传播）
class MyFunction(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x):
        ctx.save_for_backward(x)  # 保存反向传播需要的信息
        return x * 2
    
    @staticmethod
    def backward(ctx, grad_output):
        x, = ctx.saved_tensors
        return grad_output * 2 * x

# 使用自定义函数
x = torch.tensor(2.0, requires_grad=True)
y = MyFunction.apply(x)
y.backward()
print("自定义函数的梯度:", x.grad)  # tensor(8.)

# 3. 钩子函数（Hook）
# 在前向或反向传播过程中插入自定义操作
x = torch.tensor(2.0, requires_grad=True)
y = x * 2

# 注册前向钩子
def forward_hook(module, input, output):
    print(f"前向钩子: 输入 {input}, 输出 {output}")

# 注册反向钩子
def backward_hook(module, grad_input, grad_output):
    print(f"反向钩子: 梯度输入 {grad_input}, 梯度输出 {grad_output}")

# 为张量注册钩子
y.register_hook(lambda grad: print(f"y的梯度: {grad}"))

z = y + 1
z.backward()
# 输出: y的梯度: tensor(1.)
```

### 6.8 计算图的最佳实践

在使用PyTorch计算图时，遵循以下最佳实践可以帮助提高效率和避免常见问题：

1. **评估时禁用梯度计算**：
   ```python
   model.eval()
   with torch.no_grad():
       outputs = model(inputs)
   ```

2. **及时释放不需要的中间结果**：
   ```python
   # 中间结果不再需要时，使用del删除
   intermediate = x * y
   result = intermediate + z
   del intermediate  # 及时释放内存
   ```

3. **使用`retain_graph`时要谨慎**：
   ```python
   # 只有在需要多次反向传播时才使用retain_graph
   loss.backward(retain_graph=True)
   ```

4. **考虑使用梯度检查点处理大模型**：
   ```python
   # 对于大型模型，使用checkpointing减少内存使用
   from torch.utils.checkpoint import checkpoint
   output = checkpoint(block, input)
   ```

5. **了解哪些操作会破坏计算图**：
   ```python
   # 使用.detach()而不是.data
   detached_tensor = tensor.detach()  # 推荐
   # 不推荐: detached_tensor = tensor.data
   ```

通过理解PyTorch计算图的工作原理和管理方法，可以更有效地使用PyTorch进行深度学习研究和开发，同时避免常见的内存和梯度计算问题。

## 7. 神经网络模块

### 7.1 基本神经网络构建
PyTorch通过继承`nn.Module`类来定义神经网络，这使得构建和管理复杂的网络结构变得简单。

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

# 定义一个简单的全连接网络
class SimpleNet(nn.Module):
    def __init__(self, input_size=784, hidden_size1=128, hidden_size2=64, num_classes=10):
        super(SimpleNet, self).__init__()
        self.fc1 = nn.Linear(input_size, hidden_size1)  # 输入层到隐藏层
        self.fc2 = nn.Linear(hidden_size1, hidden_size2)   # 隐藏层到隐藏层
        self.fc3 = nn.Linear(hidden_size2, num_classes)    # 隐藏层到输出层
        self.relu = nn.ReLU()           # 激活函数
    
    def forward(self, x):
        x = self.relu(self.fc1(x))
        x = self.relu(self.fc2(x))
        x = self.fc3(x)
        return x

# 创建网络实例
model = SimpleNet()
print("模型结构:")
print(model)

# 查看模型参数
print("\n模型参数:")
for name, param in model.named_parameters():
    print(f"{name}: {param.shape}")

# 使用模型进行前向传播
input_data = torch.randn(32, 784)  # 32个样本，每个样本784个特征
output = model(input_data)
print(f"\n输入形状: {input_data.shape}")
print(f"输出形状: {output.shape}")
```

### 7.2 常用层类型
PyTorch提供了丰富的层类型，用于构建各种神经网络。

```python
# 卷积层
conv_layer = nn.Conv2d(in_channels=3, out_channels=32, kernel_size=3, padding=1)
print("卷积层:", conv_layer)

# 池化层
max_pool_layer = nn.MaxPool2d(kernel_size=2, stride=2)
avg_pool_layer = nn.AvgPool2d(kernel_size=2, stride=2)
print("最大池化层:", max_pool_layer)
print("平均池化层:", avg_pool_layer)

# 循环层
lstm_layer = nn.LSTM(input_size=100, hidden_size=128, num_layers=2, batch_first=True)
gru_layer = nn.GRU(input_size=100, hidden_size=128, num_layers=2, batch_first=True)
print("LSTM层:", lstm_layer)
print("GRU层:", gru_layer)

# 批归一化
bn1d_layer = nn.BatchNorm1d(128)
bn2d_layer = nn.BatchNorm2d(32)
print("一维批归一化:", bn1d_layer)
print("二维批归一化:", bn2d_layer)

# Dropout层
dropout_layer = nn.Dropout(0.5)
print("Dropout层:", dropout_layer)

# 激活函数层
relu_layer = nn.ReLU()
sigmoid_layer = nn.Sigmoid()
tanh_layer = nn.Tanh()
softmax_layer = nn.Softmax(dim=1)
print("ReLU层:", relu_layer)
print("Sigmoid层:", sigmoid_layer)
print("Tanh层:", tanh_layer)
print("Softmax层:", softmax_layer)

# 嵌入层（用于处理离散数据，如词索引）
embedding_layer = nn.Embedding(num_embeddings=1000, embedding_dim=128)
print("嵌入层:", embedding_layer)
```

### 7.3 模型参数和设备管理
PyTorch提供了方便的方法来管理模型参数和设备。

```python
# 查看模型参数详情
model = SimpleNet()
print("模型参数详情:")
total_params = 0
for name, param in model.named_parameters():
    num_params = param.numel()
    total_params += num_params
    print(f"{name}: {param.shape} = {num_params} 参数")
print(f"总参数数量: {total_params}")

# 查看模型缓冲区（如BatchNorm的运行均值和方差）
print("\n模型缓冲区:")
for name, buffer in model.named_buffers():
    print(f"{name}: {buffer.shape}")

# 将模型移至GPU
if torch.cuda.is_available():
    device = torch.device('cuda')
    model = model.to(device)
    print(f"模型已移至: {device}")
    
    # 创建GPU张量
    input_data = torch.randn(32, 784).to(device)
    output = model(input_data)
    print(f"GPU上输出形状: {output.shape}")
else:
    print("CUDA不可用，使用CPU")
    device = torch.device('cpu')

# 保存和加载模型
# 方法1: 保存整个模型（包含结构和参数）
torch.save(model, 'full_model.pth')
loaded_model = torch.load('full_model.pth')
print("完整模型加载成功")

# 方法2: 只保存模型参数（推荐）
torch.save(model.state_dict(), 'model_params.pth')
new_model = SimpleNet()
new_model.load_state_dict(torch.load('model_params.pth'))
new_model.to(device)
print("模型参数加载成功")

# 方法3: 保存检查点（包含模型、优化器状态等）
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
checkpoint = {
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'epoch': 10,
    'loss': 0.5
}
torch.save(checkpoint, 'checkpoint.pth')
print("检查点保存成功")

# 加载检查点
loaded_checkpoint = torch.load('checkpoint.pth')
new_model.load_state_dict(loaded_checkpoint['model_state_dict'])
optimizer.load_state_dict(loaded_checkpoint['optimizer_state_dict'])
epoch = loaded_checkpoint['epoch']
loss = loaded_checkpoint['loss']
print(f"检查点加载成功，训练轮数: {epoch}, 损失: {loss}")
```

### 7.4 查看模型参数总量和内存占用

在训练和部署模型时，了解模型的参数总量和内存占用是非常重要的。这有助于评估模型的复杂度和资源需求。

```python
# 创建一个示例模型
model = SimpleNet()

# 计算模型参数总量
def count_parameters(model):
    return sum(p.numel() for p in model.parameters() if p.requires_grad)

total_params = count_parameters(model)
print(f"模型总参数数量: {total_params}")

# 查看各层参数详情
print("\n各层参数详情:")
for name, param in model.named_parameters():
    print(f"{name}: {param.shape} = {param.numel()} 参数")

# 计算模型在不同数据类型下的内存占用
def get_model_size(model, dtype=torch.float32):
    param_size = 0
    for param in model.parameters():
        param_size += param.nelement() * param.element_size()
    
    buffer_size = 0
    for buffer in model.buffers():
        buffer_size += buffer.nelement() * buffer.element_size()
    
    total_size = param_size + buffer_size
    return total_size

# 不同数据类型的内存占用
print("\n模型在不同数据类型下的内存占用:")
for dtype, dtype_name in [(torch.float32, "float32"), (torch.float16, "float16"), (torch.float64, "float64")]:
    # 创建指定数据类型的模型副本
    model_copy = SimpleNet().to(dtype)
    size_bytes = get_model_size(model_copy, dtype)
    size_mb = size_bytes / (1024 * 1024)
    print(f"{dtype_name}类型: {size_bytes} 字节 ({size_mb:.2f} MB)")

# 对于整数类型（如torch.long用于嵌入层）
# 注意：这里我们只计算参数和缓冲区的内存，不包括模型结构本身的内存
print(f"\nint64类型(如用于嵌入层): {total_params * torch.tensor(1, dtype=torch.long).element_size()} 字节")

# 实际内存使用可能还包括优化器状态、梯度等
print("\n注意：实际训练时的内存使用会更多，包括:")
print("- 优化器状态（如Adam优化器会存储动量和平方梯度）")
print("- 梯度张量")
print("- 中间激活值")
print("- 其他临时变量")
```

### 7.5 高级神经网络构建
PyTorch支持更复杂的网络结构构建。

```python
# 使用nn.Sequential构建网络
sequential_model = nn.Sequential(
    nn.Linear(784, 128),
    nn.ReLU(),
    nn.Dropout(0.2),
    nn.Linear(128, 64),
    nn.ReLU(),
    nn.Dropout(0.2),
    nn.Linear(64, 10)
)
print("Sequential模型:")
print(sequential_model)

# 条件网络结构
class ConditionalNet(nn.Module):
    def __init__(self, use_dropout=True):
        super(ConditionalNet, self).__init__()
        self.use_dropout = use_dropout
        self.fc1 = nn.Linear(784, 128)
        self.relu = nn.ReLU()
        if use_dropout:
            self.dropout = nn.Dropout(0.2)
        self.fc2 = nn.Linear(128, 10)
    
    def forward(self, x):
        x = self.relu(self.fc1(x))
        if self.use_dropout:
            x = self.dropout(x)
        x = self.fc2(x)
        return x

# 构建带残差连接的网络
class ResidualBlock(nn.Module):
    def __init__(self, in_channels, out_channels):
        super(ResidualBlock, self).__init__()
        self.conv1 = nn.Conv2d(in_channels, out_channels, kernel_size=3, padding=1)
        self.bn1 = nn.BatchNorm2d(out_channels)
        self.conv2 = nn.Conv2d(out_channels, out_channels, kernel_size=3, padding=1)
        self.bn2 = nn.BatchNorm2d(out_channels)
        self.relu = nn.ReLU()
        
        # 如果输入和输出通道数不同，需要调整维度
        if in_channels != out_channels:
            self.shortcut = nn.Conv2d(in_channels, out_channels, kernel_size=1)
        else:
            self.shortcut = nn.Identity()
    
    def forward(self, x):
        residual = self.shortcut(x)
        out = self.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        out += residual  # 残差连接
        out = self.relu(out)
        return out

res_block = ResidualBlock(3, 64)
print("残差块:")
print(res_block)
```


## 8. 数据加载和处理

### 8.1 数据集类
PyTorch通过`Dataset`类来表示数据集，通过`DataLoader`类来加载数据。用户可以继承`Dataset`类来自定义数据集。

```python
import torch
from torch.utils.data import Dataset, DataLoader
import numpy as np
from PIL import Image
import os

# 自定义数据集 - 简单示例
class CustomDataset(Dataset):
    def __init__(self, data, labels):
        self.data = data
        self.labels = labels
    
    def __len__(self):
        return len(self.data)
    
    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]

# 创建数据集实例
data = torch.randn(100, 10)
labels = torch.randint(0, 2, (100,))
dataset = CustomDataset(data, labels)

print(f"数据集大小: {len(dataset)}")
print(f"第一个样本: {dataset[0]}")

# 自定义数据集 - 图像分类示例
class ImageDataset(Dataset):
    def __init__(self, image_paths, labels, transform=None):
        self.image_paths = image_paths
        self.labels = labels
        self.transform = transform
    
    def __len__(self):
        return len(self.image_paths)
    
    def __getitem__(self, idx):
        # 加载图像
        image = Image.open(self.image_paths[idx]).convert('RGB')
        label = self.labels[idx]
        
        # 应用变换
        if self.transform:
            image = self.transform(image)
        
        return image, label

# 创建图像数据集实例（假设有图像文件）
# image_paths = ['image1.jpg', 'image2.jpg', ...]
# labels = [0, 1, ...]
# dataset = ImageDataset(image_paths, labels, transform=transforms.ToTensor())
```

### 8.2 数据加载器
`DataLoader`类提供了批量加载数据、打乱数据顺序、并行加载数据等功能。

```python
# 创建数据加载器
dataloader = DataLoader(dataset, batch_size=32, shuffle=True, num_workers=2)

# 遍历数据
for batch_idx, (batch_data, batch_labels) in enumerate(dataloader):
    print(f"批次 {batch_idx}:")
    print("  批次数据形状:", batch_data.shape)
    print("  批次标签形状:", batch_labels.shape)
    if batch_idx == 2:  # 只显示前3个批次
        break

# 不同的DataLoader配置
# 1. 不打乱数据（用于测试集）
test_dataloader = DataLoader(dataset, batch_size=32, shuffle=False)

# 2. 不使用并行加载（用于调试或小数据集）
simple_dataloader = DataLoader(dataset, batch_size=32, shuffle=True, num_workers=0)

# 3. 使用采样器
from torch.utils.data import RandomSampler, SequentialSampler
random_sampler = RandomSampler(dataset)
sampler_dataloader = DataLoader(dataset, batch_size=32, sampler=random_sampler)

# 4. 使用加权采样器（处理类别不平衡问题）
from torch.utils.data import WeightedRandomSampler
# 假设我们有一些权重
weights = torch.ones(len(dataset))
weighted_sampler = WeightedRandomSampler(weights, num_samples=len(dataset), replacement=True)
weighted_dataloader = DataLoader(dataset, batch_size=32, sampler=weighted_sampler)
```

### 8.3 使用内置数据集
PyTorch和torchvision提供了许多常用的内置数据集。

```python
import torchvision.transforms as transforms
import torchvision.datasets as datasets
from torch.utils.data import ConcatDataset

# 数据预处理
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))  # 对于RGB图像
])

# 加载MNIST数据集
train_dataset = datasets.MNIST(
    root='./data',
    train=True,
    download=True,
    transform=transform
)

test_dataset = datasets.MNIST(
    root='./data',
    train=False,
    download=True,
    transform=transform
)

print(f"训练集大小: {len(train_dataset)}")
print(f"测试集大小: {len(test_dataset)}")

# 创建数据加载器
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True, num_workers=2)
test_loader = DataLoader(test_dataset, batch_size=64, shuffle=False, num_workers=2)

# 加载CIFAR-10数据集
cifar10_train = datasets.CIFAR10(
    root='./data',
    train=True,
    download=True,
    transform=transform
)

cifar10_test = datasets.CIFAR10(
    root='./data',
    train=False,
    download=True,
    transform=transform
)

print(f"CIFAR-10训练集大小: {len(cifar10_train)}")
print(f"CIFAR-10测试集大小: {len(cifar10_test)}")

# CIFAR-10类别
classes = ('plane', 'car', 'bird', 'cat', 'deer', 'dog', 'frog', 'horse', 'ship', 'truck')
print(f"CIFAR-10类别: {classes}")

# 合并多个数据集
combined_dataset = ConcatDataset([train_dataset, cifar10_train])
print(f"合并数据集大小: {len(combined_dataset)}")
```

### 8.4 数据预处理和增强
PyTorch提供了丰富的数据预处理和增强功能。

```python
# 常用的数据预处理和增强
train_transform = transforms.Compose([
    transforms.RandomCrop(32, padding=4),  # 随机裁剪
    transforms.RandomHorizontalFlip(),     # 随机水平翻转
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))
])

test_transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))
])

# 自定义变换
class AddGaussianNoise(object):
    def __init__(self, mean=0., std=1.):
        self.mean = mean
        self.std = std
    
    def __call__(self, tensor):
        return tensor + torch.randn(tensor.size()) * self.std + self.mean
    
    def __repr__(self):
        return self.__class__.__name__ + f'(mean={self.mean}, std={self.std})'

# 使用自定义变换
noisy_transform = transforms.Compose([
    transforms.ToTensor(),
    AddGaussianNoise(mean=0., std=0.1),
    transforms.Normalize((0.5,), (0.5,))
])

# 更多数据增强技术
advanced_transform = transforms.Compose([
    transforms.RandomRotation(15),         # 随机旋转
    transforms.RandomAffine(0, shear=10, scale=(0.8, 1.2)),  # 仿射变换
    transforms.ColorJitter(brightness=0.2, contrast=0.2, saturation=0.2),  # 颜色抖动
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))
])
```

---

## 9. 优化器和损失函数

### 9.1 常用优化器
PyTorch提供了多种优化算法，每种算法都有其特点和适用场景。

```python
import torch
import torch.nn as nn
import torch.optim as optim

# 创建模型实例
model = nn.Linear(10, 1)

# 1. SGD (随机梯度下降)
sgd_optimizer = optim.SGD(model.parameters(), lr=0.01)
print("SGD优化器:", sgd_optimizer)

# 带动量的SGD
sgd_momentum_optimizer = optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
print("带动量的SGD优化器:", sgd_momentum_optimizer)

# 带Nesterov动量的SGD
sgd_nesterov_optimizer = optim.SGD(model.parameters(), lr=0.01, momentum=0.9, nesterov=True)
print("带Nesterov动量的SGD优化器:", sgd_nesterov_optimizer)

# 2. Adam (自适应矩估计)
adam_optimizer = optim.Adam(model.parameters(), lr=0.001)
print("Adam优化器:", adam_optimizer)

# Adam with weight decay
adamw_optimizer = optim.AdamW(model.parameters(), lr=0.001, weight_decay=1e-4)
print("AdamW优化器:", adamw_optimizer)

# 3. RMSprop
rmsprop_optimizer = optim.RMSprop(model.parameters(), lr=0.001, alpha=0.99)
print("RMSprop优化器:", rmsprop_optimizer)

# 4. Adagrad
adagrad_optimizer = optim.Adagrad(model.parameters(), lr=0.01)
print("Adagrad优化器:", adagrad_optimizer)

# 5. Adadelta
adadelta_optimizer = optim.Adadelta(model.parameters(), lr=1.0)
print("Adadelta优化器:", adadelta_optimizer)

# 查看和修改优化器参数
print("SGD优化器参数:")
for param_group in sgd_optimizer.param_groups:
    print(f"学习率: {param_group['lr']}")
    print(f"动量: {param_group['momentum']}")

# 修改学习率
for param_group in sgd_optimizer.param_groups:
    param_group['lr'] = 0.001
print("修改后的学习率:", sgd_optimizer.param_groups[0]['lr'])
```

### 9.2 学习率调度器
PyTorch提供了多种学习率调度策略，用于在训练过程中动态调整学习率。

```python
# 创建优化器
optimizer = optim.SGD(model.parameters(), lr=0.1)

# 1. StepLR: 每隔一定步数将学习率乘以gamma
step_scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.1)

# 2. MultiStepLR: 在指定的步数将学习率乘以gamma
multistep_scheduler = optim.lr_scheduler.MultiStepLR(optimizer, milestones=[30, 80], gamma=0.1)

# 3. ExponentialLR: 每个epoch将学习率乘以gamma
exp_scheduler = optim.lr_scheduler.ExponentialLR(optimizer, gamma=0.95)

# 4. CosineAnnealingLR: 余弦退火
cosine_scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=100)

# 5. ReduceLROnPlateau: 当指标停止改善时降低学习率
plateau_scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='min', factor=0.1, patience=10)

# 使用学习率调度器
for epoch in range(100):
    # 训练代码...
    train_loss = 0.0  # 假设这是训练损失
    
    # 方法1: StepLR, MultiStepLR, ExponentialLR, CosineAnnealingLR
    # step_scheduler.step()
    
    # 方法2: ReduceLROnPlateau
    plateau_scheduler.step(train_loss)
    
    # 查看当前学习率
    current_lr = optimizer.param_groups[0]['lr']
    print(f"Epoch {epoch}, 学习率: {current_lr}")

# 组合多个调度器
from torch.optim.lr_scheduler import ChainedScheduler
scheduler1 = optim.lr_scheduler.StepLR(optimizer, step_size=30, gamma=0.1)
scheduler2 = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=100)
chained_scheduler = ChainedScheduler([scheduler1, scheduler2])
```

### 9.3 常用损失函数
PyTorch提供了丰富的损失函数，适用于不同的任务。

```python
# 1. 均方误差损失（用于回归）
mse_loss = nn.MSELoss()
print("MSE损失函数:", mse_loss)

# 示例
predictions = torch.randn(32, 1)  # 模型预测
targets = torch.randn(32, 1)      # 真实值
mse = mse_loss(predictions, targets)
print("MSE损失值:", mse.item())

# 2. 平均绝对误差损失
l1_loss = nn.L1Loss()
l1 = l1_loss(predictions, targets)
print("L1损失值:", l1.item())

# 3. 交叉熵损失（用于多分类）
cross_entropy_loss = nn.CrossEntropyLoss()
print("交叉熵损失函数:", cross_entropy_loss)

# 示例
outputs = torch.randn(32, 10)     # 模型输出 (batch_size, num_classes)
targets = torch.randint(0, 10, (32,))  # 真实标签 (batch_size)
ce_loss = cross_entropy_loss(outputs, targets)
print("交叉熵损失值:", ce_loss.item())

# 4. 二元交叉熵损失（用于二分类）
bce_loss = nn.BCELoss()
print("二元交叉熵损失函数:", bce_loss)

# 示例
sigmoid_outputs = torch.sigmoid(torch.randn(32, 1))  # 经过sigmoid的输出
binary_targets = torch.randint(0, 2, (32, 1)).float()  # 二元标签
bce = bce_loss(sigmoid_outputs, binary_targets)
print("二元交叉熵损失值:", bce.item())

# 5. 带logits的二元交叉熵损失（数值更稳定）
bce_with_logits_loss = nn.BCEWithLogitsLoss()
logits = torch.randn(32, 1)  # 未经过sigmoid的输出
bce_with_logits = bce_with_logits_loss(logits, binary_targets)
print("带logits的二元交叉熵损失值:", bce_with_logits.item())

# 6. 负对数似然损失（通常与log_softmax一起使用）
nll_loss = nn.NLLLoss()
log_softmax_outputs = torch.log_softmax(torch.randn(32, 10), dim=1)
nll = nll_loss(log_softmax_outputs, targets)
print("NLL损失值:", nll.item())

# 7. KL散度损失
kl_loss = nn.KLDivLoss(reduction='batchmean')
log_probs = torch.log_softmax(torch.randn(32, 10), dim=1)
target_probs = torch.softmax(torch.randn(32, 10), dim=1)
kl = kl_loss(log_probs, target_probs)
print("KL散度损失值:", kl.item())

# 8. 自定义损失函数
class CustomLoss(nn.Module):
    def __init__(self):
        super(CustomLoss, self).__init__()
    
    def forward(self, predictions, targets):
        # 自定义损失计算
        diff = predictions - targets
        loss = torch.mean(torch.abs(diff) + 0.1 * torch.square(diff))
        return loss

custom_loss = CustomLoss()
custom = custom_loss(predictions, targets)
print("自定义损失值:", custom.item())
```

---

## 10. 模型训练和评估

### 10.1 训练循环
PyTorch提供了灵活的训练循环构建方式，允许用户根据需要自定义训练过程。

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
import time

# 完整的训练函数
def train_model(model, train_loader, criterion, optimizer, num_epochs=5, device='cpu'):
    """
    训练模型的完整函数
    
    Args:
        model: 神经网络模型
        train_loader: 训练数据加载器
        criterion: 损失函数
        optimizer: 优化器
        num_epochs: 训练轮数
        device: 计算设备 ('cpu' 或 'cuda')
    """
    model.train()  # 设置模型为训练模式
    model.to(device)  # 将模型移至指定设备
    
    # 记录训练历史
    train_losses = []
    train_accuracies = []
    
    for epoch in range(num_epochs):
        start_time = time.time()
        running_loss = 0.0
        correct = 0
        total = 0
        
        for batch_idx, (data, target) in enumerate(train_loader):
            # 将数据移至指定设备
            data, target = data.to(device), target.to(device)
            
            # 清零梯度
            optimizer.zero_grad()
            
            # 前向传播
            output = model(data)
            loss = criterion(output, target)
            
            # 反向传播
            loss.backward()
            
            # 更新参数
            optimizer.step()
            
            # 统计损失和准确率
            running_loss += loss.item()
            _, predicted = output.max(1)
            total += target.size(0)
            correct += predicted.eq(target).sum().item()
            
            # 打印批次信息
            if batch_idx % 100 == 0:
                batch_loss = loss.item()
                batch_acc = 100. * correct / total
                print(f'Epoch {epoch+1}/{num_epochs}, Batch {batch_idx}, '
                      f'Loss: {batch_loss:.6f}, Acc: {batch_acc:.2f}%')
        
        # 计算epoch级别的统计信息
        epoch_loss = running_loss / len(train_loader)
        epoch_acc = 100. * correct / total
        epoch_time = time.time() - start_time
        
        train_losses.append(epoch_loss)
        train_accuracies.append(epoch_acc)
        
        print(f'Epoch {epoch+1}/{num_epochs} completed in {epoch_time:.2f}s, '
              f'Loss: {epoch_loss:.6f}, Acc: {epoch_acc:.2f}%')
        
        # 如果使用了学习率调度器，这里需要调用step()
        # scheduler.step()
    
    return train_losses, train_accuracies

# 使用示例
# model = SimpleNet()
# criterion = nn.CrossEntropyLoss()
# optimizer = optim.Adam(model.parameters(), lr=0.001)
# train_losses, train_accuracies = train_model(model, train_loader, criterion, optimizer, num_epochs=10)
```

### 10.2 评估模型
模型评估是在验证集或测试集上评估模型性能的过程，需要禁用梯度计算以提高效率。

```python
# 完整的评估函数
def evaluate_model(model, test_loader, criterion, device='cpu'):
    """
    评估模型性能
    
    Args:
        model: 神经网络模型
        test_loader: 测试数据加载器
        criterion: 损失函数
        device: 计算设备 ('cpu' 或 'cuda')
    
    Returns:
        test_loss: 测试损失
        test_acc: 测试准确率
    """
    model.eval()  # 设置模型为评估模式
    model.to(device)  # 将模型移至指定设备
    
    test_loss = 0.0
    correct = 0
    total = 0
    
    # 禁用梯度计算
    with torch.no_grad():
        for data, target in test_loader:
            # 将数据移至指定设备
            data, target = data.to(device), target.to(device)
            
            # 前向传播
            output = model(data)
            loss = criterion(output, target)
            
            # 统计损失
            test_loss += loss.item()
            
            # 计算准确率
            _, predicted = output.max(1)
            total += target.size(0)
            correct += predicted.eq(target).sum().item()
    
    # 计算平均损失和准确率
    test_loss /= len(test_loader)
    test_acc = 100. * correct / total
    
    print(f'Test Loss: {test_loss:.6f}, Test Acc: {test_acc:.2f}%')
    
    return test_loss, test_acc

# 使用示例
# test_loss, test_acc = evaluate_model(model, test_loader, criterion)
```

### 10.3 完整的训练和评估流程
结合训练和评估，构建完整的机器学习流程。

```python
# 完整的训练和评估流程
def train_and_evaluate(model, train_loader, test_loader, criterion, optimizer,
                       num_epochs=10, device='cpu', scheduler=None):
    """
    完整的训练和评估流程
    
    Args:
        model: 神经网络模型
        train_loader: 训练数据加载器
        test_loader: 测试数据加载器
        criterion: 损失函数
        optimizer: 优化器
        num_epochs: 训练轮数
        device: 计算设备
        scheduler: 学习率调度器（可选）
    """
    # 记录训练历史
    history = {
        'train_losses': [],
        'train_accuracies': [],
        'test_losses': [],
        'test_accuracies': []
    }
    
    model.to(device)
    
    for epoch in range(num_epochs):
        print(f'\nEpoch {epoch+1}/{num_epochs}')
        print('-' * 30)
        
        # 训练阶段
        train_losses, train_accuracies = train_model(
            model, train_loader, criterion, optimizer, num_epochs=1, device=device
        )
        
        # 评估阶段
        test_loss, test_acc = evaluate_model(model, test_loader, criterion, device)
        
        # 更新历史记录
        history['train_losses'].extend(train_losses)
        history['train_accuracies'].extend(train_accuracies)
        history['test_losses'].append(test_loss)
        history['test_accuracies'].append(test_acc)
        
        # 更新学习率调度器
        if scheduler is not None:
            if isinstance(scheduler, optim.lr_scheduler.ReduceLROnPlateau):
                scheduler.step(test_loss)
            else:
                scheduler.step()
        
        # 打印当前学习率
        current_lr = optimizer.param_groups[0]['lr']
        print(f'Current Learning Rate: {current_lr:.6f}')
    
    return history

# 早停机制
class EarlyStopping:
    def __init__(self, patience=7, min_delta=0):
        self.patience = patience
        self.min_delta = min_delta
        self.counter = 0
        self.best_loss = None
        self.early_stop = False
    
    def __call__(self, val_loss):
        if self.best_loss is None:
            self.best_loss = val_loss
        elif val_loss < self.best_loss - self.min_delta:
            self.best_loss = val_loss
            self.counter = 0
        else:
            self.counter += 1
            if self.counter >= self.patience:
                self.early_stop = True
        
        return self.early_stop

# 带早停的训练函数
def train_with_early_stopping(model, train_loader, test_loader, criterion, optimizer,
                              num_epochs=100, device='cpu', patience=7):
    """
    带早停机制的训练函数
    """
    early_stopping = EarlyStopping(patience=patience)
    model.to(device)
    
    for epoch in range(num_epochs):
        print(f'\nEpoch {epoch+1}/{num_epochs}')
        
        # 训练一个epoch
        train_model(model, train_loader, criterion, optimizer, num_epochs=1, device=device)
        
        # 评估
        test_loss, _ = evaluate_model(model, test_loader, criterion, device)
        
        # 检查早停条件
        if early_stopping(test_loss):
            print(f"Early stopping at epoch {epoch+1}")
            break
    
    print("Training completed")

# 模型保存最佳检查点
def save_checkpoint(model, optimizer, epoch, loss, filepath):
    """
    保存模型检查点
    """
    checkpoint = {
        'epoch': epoch,
        'model_state_dict': model.state_dict(),
        'optimizer_state_dict': optimizer.state_dict(),
        'loss': loss,
    }
    torch.save(checkpoint, filepath)
    print(f"Checkpoint saved to {filepath}")

def load_checkpoint(model, optimizer, filepath):
    """
    加载模型检查点
    """
    checkpoint = torch.load(filepath)
    model.load_state_dict(checkpoint['model_state_dict'])
    optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
    epoch = checkpoint['epoch']
    loss = checkpoint['loss']
    print(f"Checkpoint loaded from {filepath}, epoch: {epoch}, loss: {loss}")
    return epoch, loss

---

## 11. 常用代码示例

### 11.1 线性回归示例
线性回归是机器学习中最基础的算法之一，用于预测连续值。

```python
import torch
import torch.nn as nn
import numpy as np
import matplotlib.pyplot as plt

# 设置随机种子以确保结果可重现
torch.manual_seed(42)
np.random.seed(42)

# 生成示例数据
X = np.linspace(0, 10, 100)
y = 2 * X + 1 + np.random.normal(0, 1, 100)  # y = 2x + 1 + 噪声

# 转换为PyTorch张量
X_tensor = torch.FloatTensor(X).reshape(-1, 1)
y_tensor = torch.FloatTensor(y).reshape(-1, 1)

# 定义线性回归模型
class LinearRegression(nn.Module):
    def __init__(self):
        super(LinearRegression, self).__init__()
        self.linear = nn.Linear(1, 1)  # 输入维度1，输出维度1
    
    def forward(self, x):
        return self.linear(x)

# 创建模型实例
model = LinearRegression()

# 定义损失函数和优化器
criterion = nn.MSELoss()  # 均方误差损失
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)  # 随机梯度下降

# 训练模型
num_epochs = 1000
losses = []

for epoch in range(num_epochs):
    # 前向传播
    outputs = model(X_tensor)
    loss = criterion(outputs, y_tensor)
    
    # 记录损失
    losses.append(loss.item())
    
    # 反向传播和优化
    optimizer.zero_grad()  # 清零梯度
    loss.backward()        # 计算梯度
    optimizer.step()       # 更新参数
    
    if (epoch+1) % 100 == 0:
        print(f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')

# 获取学习到的参数
[w, b] = model.parameters()
print(f'学习到的权重: {w.item():.4f}')
print(f'学习到的偏置: {b.item():.4f}')
print(f'真实权重: 2.0, 真实偏置: 1.0')

# 可视化结果
plt.figure(figsize=(12, 4))

# 绘制数据和拟合直线
plt.subplot(1, 2, 1)
predicted = model(X_tensor).detach().numpy()
plt.scatter(X, y, alpha=0.5, label='原始数据')
plt.plot(X, predicted, 'r-', label='拟合直线')
plt.xlabel('X')
plt.ylabel('y')
plt.legend()
plt.title('线性回归拟合结果')

# 绘制损失曲线
plt.subplot(1, 2, 2)
plt.plot(losses)
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.title('训练损失曲线')
plt.yscale('log')

plt.tight_layout()
plt.show()
```

### 11.2 图像分类示例

图像分类是计算机视觉中的经典任务，使用卷积神经网络（CNN）可以有效处理图像数据。

```python
import torch
import torch.nn as nn
import torch.optim as optim
import torchvision
import torchvision.transforms as transforms
import matplotlib.pyplot as plt

# 检查GPU是否可用
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(f'使用设备: {device}')

# 数据预处理
transform_train = transforms.Compose([
    transforms.RandomCrop(32, padding=4),      # 随机裁剪
    transforms.RandomHorizontalFlip(),         # 随机水平翻转
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010))  # CIFAR-10的均值和标准差
])

transform_test = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010))
])

# 加载CIFAR-10数据集
trainset = torchvision.datasets.CIFAR10(
    root='./data',
    train=True,
    download=True,
    transform=transform_train
)

trainloader = torch.utils.data.DataLoader(
    trainset,
    batch_size=128,
    shuffle=True,
    num_workers=2
)

testset = torchvision.datasets.CIFAR10(
    root='./data',
    train=False,
    download=True,
    transform=transform_test
)

testloader = torch.utils.data.DataLoader(
    testset,
    batch_size=128,
    shuffle=False,
    num_workers=2
)

# CIFAR-10类别
classes = ('plane', 'car', 'bird', 'cat', 'deer', 'dog', 'frog', 'horse', 'ship', 'truck')

# 可视化一些训练图像
def imshow(img):
    img = img / 2 + 0.5  # 反标准化
    npimg = img.numpy()
    plt.figure(figsize=(10, 2))
    plt.imshow(np.transpose(npimg, (1, 2, 0)))
    plt.show()

# 获取一批随机训练图像
dataiter = iter(trainloader)
images, labels = next(dataiter)

# 显示图像
imshow(torchvision.utils.make_grid(images[:8]))
# 打印标签
print(' '.join(f'{classes[labels[j]]}' for j in range(8)))

# 定义卷积神经网络
class Net(nn.Module):
    def __init__(self):
        super(Net, self).__init__()
        self.conv1 = nn.Conv2d(3, 32, 3, padding=1)
        self.conv2 = nn.Conv2d(32, 64, 3, padding=1)
        self.pool = nn.MaxPool2d(2, 2)
        self.fc1 = nn.Linear(64 * 8 * 8, 512)
        self.fc2 = nn.Linear(512, 10)
        self.relu = nn.ReLU()
        self.dropout = nn.Dropout(0.5)
    
    def forward(self, x):
        x = self.pool(self.relu(self.conv1(x)))
        x = self.pool(self.relu(self.conv2(x)))
        x = x.view(-1, 64 * 8 * 8)
        x = self.relu(self.fc1(x))
        x = self.dropout(x)
        x = self.fc2(x)
        return x

# 创建网络实例并移至设备
net = Net().to(device)

# 定义损失函数和优化器
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(net.parameters(), lr=0.001)
scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=20, gamma=0.1)

# 训练函数
def train(epoch):
    net.train()
    train_loss = 0
    correct = 0
    total = 0
    
    for batch_idx, (inputs, targets) in enumerate(trainloader):
        inputs, targets = inputs.to(device), targets.to(device)
        optimizer.zero_grad()
        outputs = net(inputs)
        loss = criterion(outputs, targets)
        loss.backward()
        optimizer.step()
        
        train_loss += loss.item()
        _, predicted = outputs.max(1)
        total += targets.size(0)
        correct += predicted.eq(targets).sum().item()
        
        if batch_idx % 100 == 0:
            print(f'Epoch: {epoch} | Batch: {batch_idx} | Loss: {loss.item():.3f} | Acc: {100.*correct/total:.3f}%')
    
    return train_loss/len(trainloader), 100.*correct/total

# 测试函数
def test():
    net.eval()
    test_loss = 0
    correct = 0
    total = 0
    
    with torch.no_grad():
        for inputs, targets in testloader:
            inputs, targets = inputs.to(device), targets.to(device)
            outputs = net(inputs)
            loss = criterion(outputs, targets)
            
            test_loss += loss.item()
            _, predicted = outputs.max(1)
            total += targets.size(0)
            correct += predicted.eq(targets).sum().item()
    
    acc = 100.*correct/total
    print(f'Test Loss: {test_loss/len(testloader):.3f} | Test Acc: {acc:.3f}%')
    return test_loss/len(testloader), acc

# 训练网络
train_losses = []
train_accuracies = []
test_losses = []
test_accuracies = []

for epoch in range(30):
    train_loss, train_acc = train(epoch)
    test_loss, test_acc = test()
    
    train_losses.append(train_loss)
    train_accuracies.append(train_acc)
    test_losses.append(test_loss)
    test_accuracies.append(test_acc)
    
    scheduler.step()

print('训练完成')

# 绘制训练和测试曲线
plt.figure(figsize=(12, 4))

plt.subplot(1, 2, 1)
plt.plot(train_losses, label='Train Loss')
plt.plot(test_losses, label='Test Loss')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()
plt.title('损失曲线')

plt.subplot(1, 2, 2)
plt.plot(train_accuracies, label='Train Acc')
plt.plot(test_accuracies, label='Test Acc')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()
plt.title('准确率曲线')

plt.tight_layout()
plt.show()
```

### 11.3 循环神经网络示例

循环神经网络（RNN）适用于处理序列数据，如文本、时间序列等。

```python
import torch
import torch.nn as nn
import numpy as np
import matplotlib.pyplot as plt

# 设置设备
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(f'使用设备: {device}')

# 生成正弦波数据用于时间序列预测
def generate_sine_data(seq_length=50, num_samples=1000):
    X = []
    y = []
    
    for i in range(num_samples):
        start = np.random.uniform(0, 2*np.pi)
        seq = np.sin(np.linspace(start, start+2*np.pi, seq_length+1))
        X.append(seq[:-1])  # 前seq_length个点作为输入
        y.append(seq[-1])   # 最后一个点作为预测目标
    
    return torch.FloatTensor(X).unsqueeze(-1), torch.FloatTensor(y)

# 生成训练和测试数据
seq_length = 50
X_train, y_train = generate_sine_data(seq_length, 800)
X_test, y_test = generate_sine_data(seq_length, 200)

print(f"训练数据形状: {X_train.shape}, {y_train.shape}")
print(f"测试数据形状: {X_test.shape}, {y_test.shape}")

# 定义RNN模型
class RNNModel(nn.Module):
    def __init__(self, input_size, hidden_size, num_layers, output_size):
        super(RNNModel, self).__init__()
        self.hidden_size = hidden_size
        self.num_layers = num_layers
        
        # LSTM层
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True)
        
        # 全连接层
        self.fc = nn.Linear(hidden_size, output_size)
    
    def forward(self, x):
        # 初始化隐藏状态和细胞状态
        h0 = torch.zeros(self.num_layers, x.size(0), self.hidden_size).to(device)
        c0 = torch.zeros(self.num_layers, x.size(0), self.hidden_size).to(device)
        
        # 前向传播LSTM
        out, _ = self.lstm(x, (h0, c0))
        
        # 取最后一个时间步的输出
        out = self.fc(out[:, -1, :])
        return out

# 创建模型
input_size = 1
hidden_size = 64
num_layers = 2
output_size = 1

model = RNNModel(input_size, hidden_size, num_layers, output_size).to(device)

# 定义损失函数和优化器
criterion = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# 训练模型
num_epochs = 100
batch_size = 32

train_losses = []

for epoch in range(num_epochs):
    model.train()
    total_loss = 0
    
    # 批量训练
    for i in range(0, len(X_train), batch_size):
        # 获取批次数据
        batch_X = X_train[i:i+batch_size].to(device)
        batch_y = y_train[i:i+batch_size].to(device)
        
        # 前向传播
        outputs = model(batch_X)
        loss = criterion(outputs.squeeze(), batch_y)
        
        # 反向传播和优化
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        
        total_loss += loss.item()
    
    avg_loss = total_loss / (len(X_train) // batch_size)
    train_losses.append(avg_loss)
    
    if (epoch+1) % 20 == 0:
        print(f'Epoch [{epoch+1}/{num_epochs}], Loss: {avg_loss:.4f}')

# 测试模型
model.eval()
with torch.no_grad():
    X_test_gpu = X_test.to(device)
    y_test_gpu = y_test.to(device)
    
    predictions = model(X_test_gpu)
    test_loss = criterion(predictions.squeeze(), y_test_gpu)
    
    print(f'测试损失: {test_loss.item():.4f}')

# 可视化结果
plt.figure(figsize=(12, 8))

# 绘制损失曲线
plt.subplot(2, 2, 1)
plt.plot(train_losses)
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.title('训练损失曲线')

# 绘制预测结果
plt.subplot(2, 2, 2)
# 选择几个测试样本进行可视化
sample_indices = np.random.choice(len(X_test), 5)
for idx in sample_indices:
    seq = X_test[idx].numpy().flatten()
    true_val = y_test[idx].item()
    pred_val = model(X_test[idx:idx+1].to(device)).item()
    
    plt.plot(range(seq_length), seq, 'b-', alpha=0.7)
    plt.scatter(seq_length, true_val, c='g', marker='o', label='真实值' if idx == sample_indices[0] else "")
    plt.scatter(seq_length, pred_val, c='r', marker='x', label='预测值' if idx == sample_indices[0] else "")

plt.xlabel('时间步')
plt.ylabel('值')
plt.title('时间序列预测结果')
plt.legend()

# 绘制所有测试样本的预测vs真实值
plt.subplot(2, 2, 3)
with torch.no_grad():
    all_predictions = model(X_test.to(device)).cpu().numpy().flatten()
    plt.scatter(y_test.numpy(), all_predictions, alpha=0.5)
    plt.plot([y_test.min(), y_test.max()], [y_test.min(), y_test.max()], 'r--', lw=2)
    plt.xlabel('真实值')
    plt.ylabel('预测值')
    plt.title('预测值 vs 真实值')

# 绘制预测误差分布
plt.subplot(2, 2, 4)
errors = all_predictions - y_test.numpy()
plt.hist(errors, bins=30, alpha=0.7)
plt.xlabel('预测误差')
plt.ylabel('频次')
plt.title('预测误差分布')

plt.tight_layout()
plt.show()

```

## 12. 常见问题

### 12.1 GPU相关问题
**Q: 如何检查CUDA是否可用？**
```python
import torch

# 检查CUDA是否可用
cuda_available = torch.cuda.is_available()
print(f"CUDA是否可用: {cuda_available}")

if cuda_available:
    # 获取GPU数量
    gpu_count = torch.cuda.device_count()
    print(f"GPU数量: {gpu_count}")
    
    # 获取当前GPU名称
    gpu_name = torch.cuda.get_device_name(0)
    print(f"当前GPU: {gpu_name}")
    
    # 获取CUDA版本
    cuda_version = torch.version.cuda
    print(f"CUDA版本: {cuda_version}")
else:
    print("CUDA不可用，将使用CPU")
```

**Q: 如何将张量或模型移至GPU？**
```python
# 方法1: 使用.cuda()
tensor = torch.tensor([1, 2, 3])
if torch.cuda.is_available():
    gpu_tensor = tensor.cuda()
    print(f"GPU张量: {gpu_tensor}")
    print(f"设备: {gpu_tensor.device}")

# 方法2: 使用.to()
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
gpu_tensor = tensor.to(device)
print(f"使用.to()的张量: {gpu_tensor}")
print(f"设备: {gpu_tensor.device}")

# 将模型移至GPU
import torch.nn as nn

class SimpleNet(nn.Module):
    def __init__(self):
        super(SimpleNet, self).__init__()
        self.fc = nn.Linear(10, 1)
    
    def forward(self, x):
        return self.fc(x)

model = SimpleNet()
if torch.cuda.is_available():
    gpu_model = model.cuda()
    print(f"GPU模型: {next(gpu_model.parameters()).device}")
    
    # 或者使用.to()
    gpu_model = model.to(device)
    print(f"使用.to()的GPU模型: {next(gpu_model.parameters()).device}")
```

**Q: 如何在多GPU环境下训练模型？**
```python
# 检查是否有多个GPU
if torch.cuda.device_count() > 1:
    print(f"使用 {torch.cuda.device_count()} 个 GPUs")
    # 使用DataParallel包装模型
    model = nn.DataParallel(model)

# 将模型移至GPU
model.to(device)
```

### 12.2 内存管理

**Q: 如何释放GPU内存？**
```python
# 1. 删除张量和模型
del tensor
del model

# 2. 清空CUDA缓存
torch.cuda.empty_cache()

# 3. 强制垃圾回收
import gc
gc.collect()

# 4. 检查GPU内存使用情况
if torch.cuda.is_available():
    print(f"已分配GPU内存: {torch.cuda.memory_allocated(0) / 1024**3:.2f} GB")
    print(f"缓存GPU内存: {torch.cuda.memory_reserved(0) / 1024**3:.2f} GB")

# 5. 重置GPU内存统计信息
torch.cuda.reset_peak_memory_stats()
```

**Q: 如何避免GPU内存不足（OOM）错误？**
```python
# 1. 减小批量大小
batch_size = 32  # 从64减小到32

# 2. 使用梯度累积
accumulation_steps = 4
for i, (inputs, labels) in enumerate(dataloader):
    outputs = model(inputs)
    loss = criterion(outputs, labels) / accumulation_steps
    loss.backward()
    
    if (i + 1) % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad()

# 3. 在不需要梯度时禁用梯度计算
with torch.no_grad():
    outputs = model(inputs)

# 4. 及时删除不需要的变量
del outputs, loss

# 5. 使用torch.cuda.empty_cache()定期清理缓存
```

### 12.3 梯度相关问题
**Q: 如何冻结模型的部分参数？**
```python
# 冻结模型的所有参数
for param in model.parameters():
    param.requires_grad = False

# 冻结特定层
for param in model.conv1.parameters():
    param.requires_grad = False

# 冻结特定层的另一种方法
model.conv1.requires_grad_(False)

# 查看哪些参数需要梯度
for name, param in model.named_parameters():
    print(f"{name}: requires_grad = {param.requires_grad}")
```

**Q: 如何检查梯度是否正确计算？**
```python
# 检查是否有梯度
for name, param in model.named_parameters():
    if param.grad is not None:
        print(f"{name}的梯度均值: {param.grad.mean()}")
        print(f"{name}的梯度标准差: {param.grad.std()}")
    else:
        print(f"{name}没有梯度")

# 检查梯度是否为NaN或inf
for name, param in model.named_parameters():
    if param.grad is not None:
        if torch.isnan(param.grad).any():
            print(f"{name}的梯度包含NaN")
        if torch.isinf(param.grad).any():
            print(f"{name}的梯度包含inf")

# 梯度裁剪（防止梯度爆炸）
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

**Q: 如何实现梯度裁剪？**
```python
# 梯度裁剪防止梯度爆炸
def train_with_gradient_clipping(model, dataloader, criterion, optimizer, max_norm=1.0):
    model.train()
    for inputs, targets in dataloader:
        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, targets)
        loss.backward()
        
        # 梯度裁剪
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)
        
        optimizer.step()
```

### 12.4 模型保存和加载
**Q: 如何保存和加载整个模型？**
```python
# 保存整个模型（包含结构和参数）
torch.save(model, 'full_model.pth')

# 加载整个模型
# 注意：需要确保模型类在加载时是可访问的
loaded_model = torch.load('full_model.pth')
loaded_model.eval()  # 设置为评估模式
```

**Q: 如何只保存和加载模型参数？**
```python
# 保存模型参数（推荐方法）
torch.save(model.state_dict(), 'model_params.pth')

# 加载模型参数
model = SimpleNet()  # 需要先创建模型实例
model.load_state_dict(torch.load('model_params.pth'))
model.eval()  # 设置为评估模式
```

**Q: 如何保存和加载训练检查点？**
```python
# 保存检查点
def save_checkpoint(model, optimizer, epoch, loss, filename):
    checkpoint = {
        'epoch': epoch,
        'model_state_dict': model.state_dict(),
        'optimizer_state_dict': optimizer.state_dict(),
        'loss': loss,
    }
    torch.save(checkpoint, filename)

# 加载检查点
def load_checkpoint(model, optimizer, filename):
    checkpoint = torch.load(filename)
    model.load_state_dict(checkpoint['model_state_dict'])
    optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
    epoch = checkpoint['epoch']
    loss = checkpoint['loss']
    return epoch, loss

# 使用示例
# 保存
# save_checkpoint(model, optimizer, epoch, loss, 'checkpoint.pth')

# 加载
# epoch, loss = load_checkpoint(model, optimizer, 'checkpoint.pth')
```

### 12.5 性能优化
**Q: 如何提高训练速度？**
```python
# 1. 使用GPU
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

# 2. 增加num_workers
dataloader = DataLoader(dataset, batch_size=32, shuffle=True, num_workers=4)

# 3. 使用混合精度训练
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()
for inputs, targets in dataloader:
    inputs, targets = inputs.to(device), targets.to(device)
    
    optimizer.zero_grad()
    
    # 前向传播（自动混合精度）
    with autocast():
        outputs = model(inputs)
        loss = criterion(outputs, targets)
    
    # 反向传播
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()

# 4. 禁用调试API
torch.autograd.set_detect_anomaly(False)

# 5. 使用torch.jit优化模型
traced_model = torch.jit.trace(model, example_inputs)
```

**Q: 如何确保实验的可重现性？**
```python
import torch
import numpy as np
import random

def set_seed(seed=42):
    """设置随机种子以确保可重现性"""
    torch.manual_seed(seed)
    torch.cuda.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)  # 如果使用多个GPU
    np.random.seed(seed)
    random.seed(seed)
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False

# 在训练前调用
set_seed(42)
```

---

## 总结

PyTorch是一个功能强大且灵活的深度学习框架，通过本文档的学习，您应该能够：

1. **理解核心概念**: 掌握张量、自动微分、计算图、神经网络模块等基本概念，理解PyTorch的动态计算图机制和"define-by-run"特性。

2. **基本使用**: 能够创建张量、进行基本运算、使用GPU加速，掌握张量的各种操作和变换方法。

3. **理解计算图**: 深入理解PyTorch计算图的构建、销毁和管理，掌握保持和破坏计算图的操作，以及如何优化计算图以节省内存。

4. **构建神经网络**: 使用torch.nn模块构建各种类型的神经网络，包括全连接网络、卷积网络、循环网络等，理解如何自定义网络层和模块。

5. **数据处理**: 使用DataLoader和Dataset处理各种类型的数据，掌握数据预处理、增强和批处理技术。

6. **训练模型**: 实现完整的训练和评估循环，掌握优化器、损失函数、学习率调度器的使用，了解如何保存和加载模型。

7. **解决常见问题**: 处理GPU、内存、梯度等常见问题，掌握性能优化技巧和调试方法。

### 进一步学习建议

1. **实践项目**: 选择一个具体问题，用PyTorch实现解决方案。可以从简单的图像分类、文本分类开始，逐步尝试更复杂的任务如目标检测、语义分割、机器翻译等。

2. **深入学习**: 学习更高级的PyTorch功能，如：
   - 分布式训练：使用torch.nn.parallel.DistributedDataParallel进行多机多卡训练
   - 混合精度训练：使用torch.cuda.amp提高训练速度和减少内存使用
   - 模型量化：使用torch.quantization减小模型大小和提高推理速度
   - 模型部署：学习TorchScript和ONNX转换

3. **社区参与**: 关注PyTorch的GitHub仓库和论坛，参与开源项目，了解最新的功能和最佳实践。

4. **扩展学习**: 探索PyTorch生态系统中的其他库，如：
   - **torchvision**: 计算机视觉工具和预训练模型
   - **torchtext**: 自然语言处理工具
   - **torchaudio**: 音频处理工具
   - **torchrec**: 推荐系统工具
   - **PyTorch Lightning**: 高级训练框架
   - **Hugging Face Transformers**: 预训练模型库

5. **研究前沿**: 关注深度学习领域的最新研究，学习新的网络架构、训练技巧和优化方法。

### 参考资源

- [PyTorch官方文档](https://pytorch.org/docs/stable/index.html): 最权威的PyTorch文档，包含API参考和使用指南
- [PyTorch官方教程](https://pytorch.org/tutorials/): 官方提供的各种教程，从基础到高级
- [PyTorch GitHub仓库](https://github.com/pytorch/pytorch): PyTorch源代码和问题跟踪
- [PyTorch讨论区](https://discuss.pytorch.org/): 社区讨论和问题解答
- [PyTorch官方博客](https://pytorch.org/blog/): 最新功能发布和最佳实践分享
- [PyTorch Hub](https://pytorch.org/hub/): 预训练模型库
- [PyTorch Examples](https://github.com/pytorch/examples): 官方示例代码集合

### 最佳实践

1. **代码组织**: 使用面向对象的方式组织代码，将模型定义、数据处理、训练循环等分别放在不同的模块中。

2. **设备管理**: 始终检查CUDA可用性，并将张量和模型移动到正确的设备上。

3. **内存管理**: 及时删除不需要的张量和变量，定期调用torch.cuda.empty_cache()释放GPU内存。

4. **可重现性**: 设置随机种子以确保实验的可重现性。

5. **日志记录**: 使用tensorboard或其他工具记录训练过程中的损失、准确率等指标。

6. **模型检查点**: 定期保存模型检查点，以便在训练中断时能够恢复。

7. **超参数调优**: 使用工具如Optuna或Ray Tune进行超参数优化。

8. **测试驱动开发**: 编写单元测试验证模型和数据处理代码的正确性。

通过系统学习和实践，您将能够熟练使用PyTorch进行深度学习研究和开发，构建各种复杂的机器学习模型。

---

## 13. 数据类型说明

PyTorch支持多种数据类型，以满足不同的计算需求和内存优化要求。理解这些数据类型的特点和使用场景对于高效地使用PyTorch非常重要。

### 13.1 整数类型

PyTorch提供了多种整数类型，包括有符号和无符号整数：

- **torch.int8**: 8位有符号整数，范围[-128, 127]
- **torch.uint8**: 8位无符号整数，范围[0, 255]
- **torch.int16**: 16位有符号整数，范围[-32768, 32767]
- **torch.int32**: 32位有符号整数，范围[-2,147,483,648, 2,147,483,647]
- **torch.int64** (默认整数类型): 64位有符号整数，范围[-9,223,372,036,854,775,808, 9,223,372,036,854,775,807]
- **torch.long**: torch.int64的别名
- **torch.short**: torch.int16的别名
- **torch.byte**: torch.uint8的别名

```python
import torch

# 创建不同整数类型的张量
int8_tensor = torch.tensor([1, 2, 3], dtype=torch.int8)
uint8_tensor = torch.tensor([1, 2, 3], dtype=torch.uint8)
int16_tensor = torch.tensor([1, 2, 3], dtype=torch.int16)
int32_tensor = torch.tensor([1, 2, 3], dtype=torch.int32)
int64_tensor = torch.tensor([1, 2, 3], dtype=torch.int64)
long_tensor = torch.tensor([1, 2, 3], dtype=torch.long)

print("int8张量:", int8_tensor, "数据类型:", int8_tensor.dtype)
print("uint8张量:", uint8_tensor, "数据类型:", uint8_tensor.dtype)
print("int16张量:", int16_tensor, "数据类型:", int16_tensor.dtype)
print("int32张量:", int32_tensor, "数据类型:", int32_tensor.dtype)
print("int64张量:", int64_tensor, "数据类型:", int64_tensor.dtype)
print("long张量:", long_tensor, "数据类型:", long_tensor.dtype)
```

### 13.2 浮点类型

PyTorch提供了多种浮点类型，以平衡精度和内存使用：

- **torch.float16** (或 **torch.half**): 16位半精度浮点数，适合内存受限场景
- **torch.float32** (默认浮点类型): 32位单精度浮点数，大多数情况下的标准选择
- **torch.float64** (或 **torch.double**): 64位双精度浮点数，需要高精度计算时使用
- **torch.bfloat16**: 16位脑浮点数，Google开发的特殊浮点格式，在某些硬件上性能更好

```python
# 创建不同浮点类型的张量
float16_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float16)
float32_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float32)
float64_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float64)
half_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.half)
double_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.double)

print("float16张量:", float16_tensor, "数据类型:", float16_tensor.dtype)
print("float32张量:", float32_tensor, "数据类型:", float32_tensor.dtype)
print("float64张量:", float64_tensor, "数据类型:", float64_tensor.dtype)
print("half张量:", half_tensor, "数据类型:", half_tensor.dtype)
print("double张量:", double_tensor, "数据类型:", double_tensor.dtype)
```

### 13.3 布尔类型

PyTorch还支持布尔类型：

- **torch.bool**: 布尔类型，值为True或False

```python
# 创建布尔类型张量
bool_tensor = torch.tensor([True, False, True], dtype=torch.bool)
print("bool张量:", bool_tensor, "数据类型:", bool_tensor.dtype)
```

### 13.4 复数类型

对于复数运算，PyTorch提供了：

- **torch.complex64**: 32位复数类型（实部和虚部各32位）
- **torch.complex128**: 64位复数类型（实部和虚部各64位）

```python
# 创建复数类型张量
complex64_tensor = torch.tensor([1+2j, 3+4j], dtype=torch.complex64)
complex128_tensor = torch.tensor([1+2j, 3+4j], dtype=torch.complex128)

print("complex64张量:", complex64_tensor, "数据类型:", complex64_tensor.dtype)
print("complex128张量:", complex128_tensor, "数据类型:", complex128_tensor.dtype)
```
### 13.5 不同数据类型的转换
```python
# 原始 Tensor (float32)
tensor_float32 = torch.randn(3, 4, dtype=torch.float32)
print(f"Original Tensor (float32): {tensor_float32.dtype}")

# 转换为 float16
tensor_float16 = tensor_float32.to(torch.float16)
print(f"To float16: {tensor_float16.dtype}")

# 转换为 float64
tensor_float64 = tensor_float32.to(torch.float64)
print(f"To float64: {tensor_float64.dtype}")

# 转换为 int32
tensor_int32 = tensor_float32.to(torch.int32)
print(f"To int32: {tensor_int32.dtype}") # 浮点数会向零截断

# 同时转换数据类型和设备 (假设有CUDA设备)
if torch.cuda.is_available():
    tensor_gpu_float16 = tensor_float32.to("cuda", torch.float16)
    print(f"To CUDA float16: {tensor_gpu_float16.dtype}, {tensor_gpu_float16.device}")

```


### 13.6 数据类型选择建议

选择合适的数据类型对于平衡计算精度和内存使用非常重要：

1. **一般情况下**：使用默认的torch.float32和torch.int64
2. **内存受限时**：考虑使用torch.float16或torch.bfloat16
3. **高精度计算**：使用torch.float64
4. **整数运算**：根据数值范围选择合适的整数类型
5. **布尔运算**：使用torch.bool

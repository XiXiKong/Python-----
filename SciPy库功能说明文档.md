# SciPy使用指南

SciPy (Scientific Python) 是基于NumPy构建的Python科学计算库，提供了许多高级数学函数和算法。本文档将详细介绍SciPy的常见使用方法和相应的代码示例。

## 目录

1. [SciPy简介](#1-scipy简介)
2. [线性代数模块 (linalg)](#2-线性代数模块-linalg)
3. [优化模块 (optimize)](#3-优化模块-optimize)
4. [统计模块 (stats)](#4-统计模块-stats)
5. [插值模块 (interpolate)](#5-插值模块-interpolate)
6. [信号处理模块 (signal)](#6-信号处理模块-signal)
7. [傅里叶变换模块 (fftpack)](#7-傅里叶变换模块-fftpack)
8. [积分模块 (integrate)](#8-积分模块-integrate)
9. [特殊函数模块 (special)](#9-特殊函数模块-special)
10. [空间数据结构和算法模块 (spatial)](#10-空间数据结构和算法模块-spatial)
11. [图像处理模块 (ndimage)](#11-图像处理模块-ndimage)
12. [稀疏矩阵模块 (sparse)](#12-稀疏矩阵模块-sparse)

---

## 1. SciPy简介

SciPy是Python科学计算生态系统的重要组成部分，它扩展了NumPy的功能，提供了许多用于科学和工程计算的高级算法和工具。

### 1.1 安装和导入

```python
# 安装SciPy
# pip install scipy

# 导入SciPy及其子模块
import numpy as np
import scipy
from scipy import linalg, optimize, stats, interpolate, signal
from scipy import fftpack, integrate, special, spatial, ndimage, sparse

# 检查SciPy版本
print("SciPy版本:", scipy.__version__)
```

### 1.2 SciPy的主要子模块

```python
# SciPy的主要子模块及其功能
modules_info = {
    'linalg': '线性代数运算',
    'optimize': '优化和求根算法',
    'stats': '统计分布和函数',
    'interpolate': '插值和样条函数',
    'signal': '信号处理',
    'fftpack': '快速傅里叶变换',
    'integrate': '数值积分和常微分方程求解',
    'special': '特殊数学函数',
    'spatial': '空间数据结构和算法',
    'ndimage': '多维图像处理',
    'sparse': '稀疏矩阵及其相关算法'
}

print("SciPy主要子模块:")
for module, description in modules_info.items():
    print(f"- {module}: {description}")
```

---

## 2. 线性代数模块 (linalg)

SciPy的线性代数模块扩展了NumPy的线性代数功能，提供了更多高级的线性代数运算。

### 2.1 矩阵分解

```python
import numpy as np
from scipy import linalg

# 创建测试矩阵
A = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]], dtype=float)
B = np.array([[1, 2], [3, 4]], dtype=float)

print("矩阵A:")
print(A)
print("矩阵B:")
print(B)

# LU分解
P, L, U = linalg.lu(A)
print("\nLU分解:")
print("P (置换矩阵):")
print(P)
print("L (下三角矩阵):")
print(L)
print("U (上三角矩阵):")
print(U)

# 验证LU分解: P @ A = L @ U
reconstructed = P @ A
lu_product = L @ U
print("\n验证LU分解 (P @ A ≈ L @ U):")
print("P @ A:")
print(reconstructed)
print("L @ U:")
print(lu_product)
print("误差:", np.allclose(reconstructed, lu_product))

# QR分解
Q, R = linalg.qr(B)
print("\nQR分解:")
print("Q (正交矩阵):")
print(Q)
print("R (上三角矩阵):")
print(R)

# 验证QR分解: B = Q @ R
qr_product = Q @ R
print("\n验证QR分解 (B = Q @ R):")
print("Q @ R:")
print(qr_product)
print("误差:", np.allclose(B, qr_product))
```

### 2.2 特征值和奇异值分解

```python
# 创建对称矩阵
symmetric_matrix = np.array([[4, 2, 1], [2, 3, 0.5], [1, 0.5, 2]])
print("对称矩阵:")
print(symmetric_matrix)

# 计算特征值和特征向量
eigenvalues, eigenvectors = linalg.eig(symmetric_matrix)
print("\n特征值:", eigenvalues)
print("特征向量:")
print(eigenvectors)

# 验证特征值和特征向量: A @ v = λ @ v
for i in range(len(eigenvalues)):
    eigenval = eigenvalues[i]
    eigenvec = eigenvectors[:, i]
    left_side = symmetric_matrix @ eigenvec
    right_side = eigenval * eigenvec
    print(f"\n特征值 {eigenval:.4f} 的验证:")
    print(f"A @ v = {left_side}")
    print(f"λ @ v = {right_side}")
    print(f"误差: {np.allclose(left_side, right_side)}")

# 奇异值分解 (SVD)
C = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]], dtype=float)
print("\n奇异值分解 (SVD) 矩阵C:")
print(C)

U, s, Vt = linalg.svd(C)
print("U 矩阵形状:", U.shape)
print("奇异值 s:", s)
print("Vt 矩阵形状:", Vt.shape)

# 重构矩阵
S = np.zeros(C.shape)
S[:min(C.shape), :min(C.shape)] = np.diag(s)
reconstructed_C = U @ S @ Vt
print("\n重构矩阵:")
print(reconstructed_C)
print("重构误差:", np.allclose(C, reconstructed_C))
```

### 2.3 线性方程组求解

```python
# 求解线性方程组 Ax = b
A = np.array([[3, 2, 0], [1, -1, 0], [0, 5, 1]])
b = np.array([2, 4, -1])

print("系数矩阵A:")
print(A)
print("常数向量b:", b)

# 使用linalg.solve求解
x = linalg.solve(A, b)
print("\n解向量x:", x)

# 验证解
verification = A @ x
print("验证 A @ x =", verification)
print("应该等于 b =", b)
print("解是否正确:", np.allclose(verification, b))

# 对于大型稀疏矩阵，可以使用迭代方法
# 创建一个大型稀疏矩阵
n = 100
# 创建一个三对角矩阵（常见于差分方程）
diagonal = np.ones(n) * 4
upper = np.ones(n-1) * -1
lower = np.ones(n-1) * -1

# 使用scipy.sparse创建稀疏矩阵
from scipy import sparse
sparse_A = sparse.diags([lower, diagonal, upper], [-1, 0, 1])
b_sparse = np.ones(n)

# 使用共轭梯度法求解
x_cg, info = linalg.cg(sparse_A, b_sparse)
print(f"\n使用共轭梯度法求解大型稀疏系统:")
print(f"迭代信息: {info}")
print(f"解的前5个元素: {x_cg[:5]}")
```

### 2.4 矩阵函数和范数

```python
# 创建测试矩阵
A = np.array([[1, 2], [3, 4]], dtype=float)
print("矩阵A:")
print(A)

# 矩阵指数
exp_A = linalg.expm(A)
print("\n矩阵指数 exp(A):")
print(exp_A)

# 矩阵对数
log_A = linalg.logm(exp_A)
print("\n矩阵对数 log(exp(A)):")
print(log_A)
print("恢复原始矩阵:", np.allclose(A, log_A))

# 矩阵平方根
sqrt_A = linalg.sqrtm(A)
print("\n矩阵平方根 sqrt(A):")
print(sqrt_A)
print("验证 sqrt(A) @ sqrt(A):")
print(sqrt_A @ sqrt_A)

# 矩阵范数
print("\n矩阵范数:")
print("Frobenius范数:", linalg.norm(A))
print("1-范数:", linalg.norm(A, ord=1))
print("无穷范数:", linalg.norm(A, ord=np.inf))
print("2-范数:", linalg.norm(A, ord=2))

# 条件数
cond_A = linalg.cond(A)
print("\n矩阵条件数:", cond_A)

# 矩阵的秩
rank_A = linalg.matrix_rank(A)
print("矩阵的秩:", rank_A)

# 行列式
det_A = linalg.det(A)
print("行列式:", det_A)

# 逆矩阵
inv_A = linalg.inv(A)
print("\n逆矩阵:")
print(inv_A)
print("验证 A @ inv(A):")
print(A @ inv_A)
```

---

## 3. 优化模块 (optimize)

SciPy的优化模块提供了多种优化算法，包括最小化函数、求根、拟合等。

### 3.1 无约束函数最小化

```python
import numpy as np
from scipy import optimize
import matplotlib.pyplot as plt

# 定义一个简单的二次函数
def f(x):
    return x**2 + 10*np.sin(x)

# 定义函数的导数
def f_prime(x):
    return 2*x + 10*np.cos(x)

# 生成函数图像
x = np.linspace(-10, 10, 400)
y = f(x)

# 使用不同方法寻找函数最小值
print("寻找函数最小值:")

# 方法1: Nelder-Mead (无需导数)
result_nm = optimize.minimize(f, x0=0, method='Nelder-Mead')
print("Nelder-Mead方法:")
print(f"最小值位置: {result_nm.x[0]:.4f}")
print(f"最小值: {result_nm.fun:.4f}")
print(f"成功: {result_nm.success}")

# 方法2: BFGS (使用导数)
result_bfgs = optimize.minimize(f, x0=0, method='BFGS', jac=f_prime)
print("\nBFGS方法:")
print(f"最小值位置: {result_bfgs.x[0]:.4f}")
print(f"最小值: {result_bfgs.fun:.4f}")
print(f"成功: {result_bfgs.success}")

# 方法3: 使用全局优化
result_global = optimize.basinhopping(f, x0=0)
print("\n全局优化 (basinhopping):")
print(f"最小值位置: {result_global.x[0]:.4f}")
print(f"最小值: {result_global.fun:.4f}")

# 寻找多个局部最小值
print("\n寻找多个局部最小值:")
initial_points = [-10, -5, 0, 5, 10]
for x0 in initial_points:
    result = optimize.minimize(f, x0=x0, method='BFGS')
    print(f"初始点 {x0:3d}: 最小值位置 {result.x[0]:.4f}, 函数值 {result.fun:.4f}")
```

### 3.2 约束优化

```python
# 定义目标函数
def objective(x):
    return x[0]**2 + x[1]**2

# 定义约束条件
# 约束1: x[0] + x[1] = 1
def constraint1(x):
    return x[0] + x[1] - 1

# 约束2: x[0] - x[1] >= 0
def constraint2(x):
    return x[0] - x[1]

# 定义约束字典
cons = [
    {'type': 'eq', 'fun': constraint1},  # 等式约束
    {'type': 'ineq', 'fun': constraint2}  # 不等式约束
]

# 定义变量边界
bnds = ((0, None), (0, None))  # x[0] >= 0, x[1] >= 0

# 初始猜测
x0 = np.array([0.5, 0.5])

# 求解约束优化问题
solution = optimize.minimize(objective, x0, method='SLSQP', bounds=bnds, constraints=cons)

print("约束优化问题:")
print(f"目标函数: x[0]^2 + x[1]^2")
print(f"约束条件: x[0] + x[1] = 1, x[0] - x[1] >= 0, x[0],x[1] >= 0")
print(f"\n最优解: x[0] = {solution.x[0]:.4f}, x[1] = {solution.x[1]:.4f}")
print(f"最优值: {solution.fun:.4f}")
print(f"约束条件验证:")
print(f"x[0] + x[1] = {solution.x[0] + solution.x[1]:.4f} (应为1)")
print(f"x[0] - x[1] = {solution.x[0] - solution.x[1]:.4f} (应>=0)")
print(f"成功: {solution.success}")
```

### 3.3 方程求根

```python
# 定义方程
def f1(x):
    return x**3 - 2*x - 5

# 定义方程的导数
def f1_prime(x):
    return 3*x**2 - 2

# 寻找函数根
print("单变量方程求根:")

# 方法1: brentq (需要知道根所在的区间)
root_brentq = optimize.brentq(f1, 0, 3)
print(f"brentq方法求得的根: {root_brentq:.6f}")
print(f"验证: f({root_brentq:.6f}) = {f1(root_brentq):.10f}")

# 方法2: newton (需要导数)
root_newton = optimize.newton(f1, 2, fprime=f1_prime)
print(f"Newton方法求得的根: {root_newton:.6f}")
print(f"验证: f({root_newton:.6f}) = {f1(root_newton):.10f}")

# 方法3: bisect (二分法，简单但较慢)
root_bisect = optimize.bisect(f1, 0, 3)
print(f"二分法求得的根: {root_bisect:.6f}")
print(f"验证: f({root_bisect:.6f}) = {f1(root_bisect):.10f}")

# 多变量方程组求解
print("\n多变量方程组求解:")

# 定义方程组
def equations(x):
    return [
        x[0] + x[1] - 3,
        x[0]**2 + x[1]**2 - 9
    ]

# 定义雅可比矩阵
def jacobian(x):
    return [
        [1, 1],
        [2*x[0], 2*x[1]]
    ]

# 初始猜测
x0 = [1, 1]

# 求解方程组
solution = optimize.root(equations, x0, method='hybr')  # 不使用雅可比矩阵
print("不用雅可比矩阵的解:", solution.x)
print("验证方程1:", solution.x[0] + solution.x[1])
print("验证方程2:", solution.x[0]**2 + solution.x[1]**2)

# 使用雅可比矩阵
solution_jac = optimize.root(equations, x0, jac=jacobian, method='hybr')
print("\n使用雅可比矩阵的解:", solution_jac.x)
print("验证方程1:", solution_jac.x[0] + solution_jac.x[1])
print("验证方程2:", solution_jac.x[0]**2 + solution_jac.x[1]**2)
```

### 3.4 曲线拟合

```python
import numpy as np
from scipy import optimize
import matplotlib.pyplot as plt

# 生成模拟数据
np.random.seed(42)
x_data = np.linspace(0, 10, 50)
y_true = 2.5 * np.exp(-0.5 * x_data) + 1.2 * np.sin(2 * x_data)
y_data = y_true + 0.2 * np.random.normal(size=len(x_data))

# 定义拟合函数
def fit_function(x, a, b, c, d):
    return a * np.exp(-b * x) + c * np.sin(d * x)

# 使用curve_fit进行拟合
print("曲线拟合:")
params, params_covariance = optimize.curve_fit(fit_function, x_data, y_data, p0=[2, 0.5, 1, 2])

print("拟合参数:")
print(f"a = {params[0]:.4f} (真实值: 2.5)")
print(f"b = {params[1]:.4f} (真实值: 0.5)")
print(f"c = {params[2]:.4f} (真实值: 1.2)")
print(f"d = {params[3]:.4f} (真实值: 2.0)")

# 计算拟合优度
y_fit = fit_function(x_data, *params)
residuals = y_data - y_fit
ss_res = np.sum(residuals**2)
ss_tot = np.sum((y_data - np.mean(y_data))**2)
r_squared = 1 - (ss_res / ss_tot)

print(f"拟合优度 R^2: {r_squared:.4f}")

# 最小二乘法拟合示例
print("\n最小二乘法拟合:")

# 定义线性模型 y = a*x + b
def linear_model(params, x, y):
    a, b = params
    return y - (a * x + b)

# 初始猜测
initial_guess = [1, 0]

# 使用least_squares进行拟合
result = optimize.least_squares(linear_model, initial_guess, args=(x_data, y_data))
a_fit, b_fit = result.x

print(f"线性拟合参数: a = {a_fit:.4f}, b = {b_fit:.4f}")

# 计算线性拟合的R²
y_linear_fit = a_fit * x_data + b_fit
ss_res_linear = np.sum((y_data - y_linear_fit)**2)
r_squared_linear = 1 - (ss_res_linear / ss_tot)

print(f"线性拟合优度 R^2: {r_squared_linear:.4f}")
```

---

## 4. 统计模块 (stats)

SciPy的统计模块提供了大量的概率分布、统计检验和描述性统计函数。

### 4.1 概率分布

```python
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt

# 正态分布
print("正态分布:")

# 创建正态分布对象
norm_dist = stats.norm(loc=0, scale=1)  # 均值为0，标准差为1

# 计算概率密度函数(PDF)在特定点的值
x = 0
pdf_value = norm_dist.pdf(x)
print(f"标准正态分布在x={x}处的PDF值: {pdf_value:.4f}")

# 计算累积分布函数(CDF)在特定点的值
cdf_value = norm_dist.cdf(x)
print(f"标准正态分布在x={x}处的CDF值: {cdf_value:.4f}")

# 计算分位数
percentile = 0.975
quantile = norm_dist.ppf(percentile)
print(f"标准正态分布的{percentile*100}%分位数: {quantile:.4f}")

# 生成随机样本
samples = norm_dist.rvs(size=1000)
print(f"生成1000个随机样本的均值: {np.mean(samples):.4f} (理论值: 0)")
print(f"生成1000个随机样本的标准差: {np.std(samples):.4f} (理论值: 1)")

# 二项分布
print("\n二项分布:")

# 创建二项分布对象
n, p = 10, 0.3
binom_dist = stats.binom(n=n, p=p)

# 计算概率质量函数(PMF)
k = 5
pmf_value = binom_dist.pmf(k)
print(f"二项分布B({n},{p})在k={k}处的PMF值: {pmf_value:.4f}")

# 计算期望和方差
mean = binom_dist.expect()
variance = binom_dist.var()
print(f"二项分布B({n},{p})的期望: {mean:.4f} (理论值: {n*p})")
print(f"二项分布B({n},{p})的方差: {variance:.4f} (理论值: {n*p*(1-p)})")

# 泊松分布
print("\n泊松分布:")

# 创建泊松分布对象
lam = 3
poisson_dist = stats.poisson(mu=lam)

# 计算PMF
k = 2
pmf_value = poisson_dist.pmf(k)
print(f"泊松分布Poisson({lam})在k={k}处的PMF值: {pmf_value:.4f}")

# 计算多个k值的PMF
k_values = np.arange(0, 11)
pmf_values = poisson_dist.pmf(k_values)
print("泊松分布的PMF值:")
for k_val, pmf_val in zip(k_values, pmf_values):
    print(f"P(X={k_val}) = {pmf_val:.4f}")
```

### 4.2 统计检验

```python
# 生成两组样本数据
np.random.seed(42)
group1 = np.random.normal(loc=5, scale=2, size=100)
group2 = np.random.normal(loc=5.5, scale=2, size=100)

print("两组样本的基本统计量:")
print(f"组1: 均值={np.mean(group1):.4f}, 标准差={np.std(group1):.4f}")
print(f"组2: 均值={np.mean(group2):.4f}, 标准差={np.std(group2):.4f}")

# t检验 (检验两组均值是否相等)
t_stat, p_value = stats.ttest_ind(group1, group2)
print("\n独立样本t检验:")
print(f"t统计量: {t_stat:.4f}")
print(f"p值: {p_value:.4f}")
print(f"显著性水平α=0.05下，两组均值是否显著不同: {'是' if p_value < 0.05 else '否'}")

# 配对样本t检验示例
before = np.random.normal(loc=10, scale=2, size=50)
after = before + np.random.normal(loc=1.5, scale=1, size=50)  # 假设处理后平均提高1.5

print("\n配对样本t检验:")
print(f"处理前: 均值={np.mean(before):.4f}")
print(f"处理后: 均值={np.mean(after):.4f}")

t_stat_paired, p_value_paired = stats.ttest_rel(before, after)
print(f"t统计量: {t_stat_paired:.4f}")
print(f"p值: {p_value_paired:.4f}")
print(f"显著性水平α=0.05下，处理效果是否显著: {'是' if p_value_paired < 0.05 else '否'}")

# 卡方检验 (检验分类变量的独立性)
# 创建一个2x2的列联表
observed = np.array([[10, 20], [30, 40]])
print("\n列联表:")
print(observed)

chi2_stat, p_value, dof, expected = stats.chi2_contingency(observed)
print(f"卡方统计量: {chi2_stat:.4f}")
print(f"p值: {p_value:.4f}")
print(f"自由度: {dof}")
print("期望频数:")
print(expected)
print(f"显著性水平α=0.05下，变量是否独立: {'是' if p_value > 0.05 else '否'}")

# 正态性检验 (Shapiro-Wilk检验)
print("\n正态性检验:")
normal_data = np.random.normal(size=100)
non_normal_data = np.random.exponential(size=100)

shapiro_normal = stats.shapiro(normal_data)
shapiro_non_normal = stats.shapiro(non_normal_data)

print(f"正态数据: W统计量={shapiro_normal[0]:.4f}, p值={shapiro_normal[1]:.4f}")
print(f"非正态数据: W统计量={shapiro_non_normal[0]:.4f}, p值={shapiro_non_normal[1]:.4f}")
print(f"正态数据是否服从正态分布(α=0.05): {'是' if shapiro_normal[1] > 0.05 else '否'}")
print(f"非正态数据是否服从正态分布(α=0.05): {'是' if shapiro_non_normal[1] > 0.05 else '否'}")
```

### 4.3 描述性统计

```python
# 生成示例数据
np.random.seed(42)
data = np.random.normal(loc=10, scale=3, size=1000)

print("描述性统计:")

# 基本统计量
print(f"样本数量: {len(data)}")
print(f"均值: {np.mean(data):.4f}")
print(f"中位数: {np.median(data):.4f}")
print(f"标准差: {np.std(data):.4f}")
print(f"方差: {np.var(data):.4f}")
print(f"最小值: {np.min(data):.4f}")
print(f"最大值: {np.max(data):.4f}")
print(f"范围: {np.ptp(data):.4f}")  # 最大值-最小值

# 分位数
print(f"25%分位数: {np.percentile(data, 25):.4f}")
print(f"50%分位数(中位数): {np.percentile(data, 50):.4f}")
print(f"75%分位数: {np.percentile(data, 75):.4f}")

# 偏度和峰度
skewness = stats.skew(data)
kurtosis = stats.kurtosis(data)
print(f"偏度: {skewness:.4f}")
print(f"峰度: {kurtosis:.4f}")

# 使用describe函数获取描述性统计
desc = stats.describe(data)
print("\n使用stats.describe()的结果:")
print(f"样本数量: {desc.nobs}")
print(f"最小值: {desc.minmax[0]:.4f}")
print(f"最大值: {desc.minmax[1]:.4f}")
print(f"均值: {desc.mean:.4f}")
print(f"方差: {desc.variance:.4f}")
print(f"偏度: {desc.skewness:.4f}")
print(f"峰度: {desc.kurtosis:.4f}")

# 自相关函数
print("\n自相关函数分析:")
time_series = np.sin(np.linspace(0, 10, 100)) + np.random.normal(scale=0.1, size=100)
autocorr = [1] + [np.corrcoef(time_series[:-i], time_series[i:])[0,1] for i in range(1, 20)]
print("前10个时间点的自相关系数:")
for i, ac in enumerate(autocorr[:10]):
    print(f"lag {i}: {ac:.4f}")
```

### 4.4 概率分布拟合

```python
# 生成样本数据
np.random.seed(42)
data = np.random.gamma(shape=2, scale=1.5, size=1000)

# 使用最大似然估计拟合伽马分布
shape, loc, scale = stats.gamma.fit(data)
print("伽马分布拟合:")
print(f"估计的形状参数: {shape:.4f} (真实值: 2)")
print(f"估计的位置参数: {loc:.4f} (真实值: 0)")
print(f"估计的尺度参数: {scale:.4f} (真实值: 1.5)")

# Kolmogorov-Smirnov检验拟合优度
ks_stat, ks_p = stats.kstest(data, 'gamma', args=(shape, loc, scale))
print(f"KS统计量: {ks_stat:.4f}")
print(f"KS检验p值: {ks_p:.4f}")
print(f"拟合是否良好(α=0.05): {'是' if ks_p > 0.05 else '否'}")

# 尝试拟合多种分布并比较AIC
distributions = [
    ('正态分布', stats.norm),
    ('伽马分布', stats.gamma),
    ('指数分布', stats.expon),
    ('韦伯分布', stats.weibull_min)
]

print("\n多种分布拟合比较:")
results = []

for name, dist in distributions:
    try:
        if name == '正态分布':
            params = dist.fit(data)
        elif name == '伽马分布':
            params = dist.fit(data)
        elif name == '指数分布':
            params = dist.fit(data, floc=0)  # 固定位置参数为0
        elif name == '韦伯分布':
            params = dist.fit(data, floc=0)  # 固定位置参数为0
        
        # 计算对数似然
        log_likelihood = np.sum(dist.logpdf(data, *params))
        
        # 计算AIC (Akaike信息准则)
        aic = -2 * log_likelihood + 2 * len(params)
        
        results.append((name, aic, params))
        print(f"{name}: AIC = {aic:.2f}, 参数 = {[f'{p:.4f}' for p in params]}")
    except Exception as e:
        print(f"{name}: 拟合失败 - {str(e)}")

# 找出AIC最小的分布
if results:
    best_fit = min(results, key=lambda x: x[1])
    print(f"\n最佳拟合分布: {best_fit[0]} (AIC: {best_fit[1]:.2f})")
```

---

## 5. 插值模块 (interpolate)

SciPy的插值模块提供了多种插值方法，用于在已知数据点之间估计值。

### 5.1 一维插值

```python
import numpy as np
from scipy import interpolate
import matplotlib.pyplot as plt

# 创建示例数据
np.random.seed(42)
x_known = np.linspace(0, 10, 10)
y_known = np.sin(x_known) + 0.1 * np.random.normal(size=len(x_known))

# 创建插值点
x_new = np.linspace(0, 10, 100)

print("一维插值方法比较:")

# 线性插值
f_linear = interpolate.interp1d(x_known, y_known, kind='linear')
y_linear = f_linear(x_new)

# 三次样条插值
f_cubic = interpolate.interp1d(x_known, y_known, kind='cubic')
y_cubic = f_cubic(x_new)

# 三次样条插值 (使用CubicSpline类)
f_cubic_spline = interpolate.CubicSpline(x_known, y_known)
y_cubic_spline = f_cubic_spline(x_new)

# PCHIP插值 (保形三次插值)
f_pchip = interpolate.PchipInterpolator(x_known, y_known)
y_pchip = f_pchip(x_new)

# 计算真实函数值（用于比较）
y_true = np.sin(x_new)

# 计算各种插值方法的均方误差
mse_linear = np.mean((y_linear - y_true)**2)
mse_cubic = np.mean((y_cubic - y_true)**2)
mse_cubic_spline = np.mean((y_cubic_spline - y_true)**2)
mse_pchip = np.mean((y_pchip - y_true)**2)

print(f"线性插值的均方误差: {mse_linear:.6f}")
print(f"三次插值的均方误差: {mse_cubic:.6f}")
print(f"三次样条插值的均方误差: {mse_cubic_spline:.6f}")
print(f"PCHIP插值的均方误差: {mse_pchip:.6f}")

# 在特定点进行插值
x_query = 5.5
print(f"\n在x={x_query}处的插值结果:")
print(f"线性插值: {f_linear(x_query):.4f}")
print(f"三次插值: {f_cubic(x_query):.4f}")
print(f"三次样条插值: {f_cubic_spline(x_query):.4f}")
print(f"PCHIP插值: {f_pchip(x_query):.4f}")
print(f"真实值: {np.sin(x_query):.4f}")

# 导数计算
print(f"\n在x={x_query}处的导数:")
print(f"三次样条插值导数: {f_cubic_spline(x_query, 1):.4f}")
print(f"真实导数: {np.cos(x_query):.4f}")
```

### 5.2 二维插值

```python
# 创建二维网格数据
x = np.linspace(0, 4, 5)
y = np.linspace(0, 4, 5)
xx, yy = np.meshgrid(x, y)
zz = np.sin(xx**2 + yy**2) / (xx**2 + yy**2)

# 创建插值点
x_new = np.linspace(0, 4, 50)
y_new = np.linspace(0, 4, 50)
xx_new, yy_new = np.meshgrid(x_new, y_new)

print("二维插值:")

# 双线性插值
f_bilinear = interpolate.interp2d(x, y, zz, kind='linear')
zz_bilinear = f_bilinear(x_new, y_new)

# 双三次插值
f_bicubic = interpolate.interp2d(x, y, zz, kind='cubic')
zz_bicubic = f_bicubic(x_new, y_new)

# 使用RegularGridInterpolator进行插值
points = (x, y)
values = zz
interp = interpolate.RegularGridInterpolator(points, values, method='linear')
points_new = np.array([xx_new.ravel(), yy_new.ravel()]).T
zz_grid_interp = interp(points_new).reshape(xx_new.shape)

# 计算真实函数值（用于比较）
zz_true = np.sin(xx_new**2 + yy_new**2) / (xx_new**2 + yy_new**2)

# 计算均方误差
mse_bilinear = np.mean((zz_bilinear - zz_true)**2)
mse_bicubic = np.mean((zz_bicubic - zz_true)**2)
mse_grid_interp = np.mean((zz_grid_interp - zz_true)**2)

print(f"双线性插值的均方误差: {mse_bilinear:.6f}")
print(f"双三次插值的均方误差: {mse_bicubic:.6f}")
print(f"RegularGridInterpolator的均方误差: {mse_grid_interp:.6f}")

# 在特定点进行插值
x_query, y_query = 2.5, 1.5
print(f"\n在点({x_query}, {y_query})处的插值结果:")
print(f"双线性插值: {f_bilinear(x_query, y_query)[0]:.4f}")
print(f"双三次插值: {f_bicubic(x_query, y_query)[0]:.4f}")
print(f"RegularGridInterpolator: {interp([x_query, y_query])[0]:.4f}")
print(f"真实值: {np.sin(x_query**2 + y_query**2) / (x_query**2 + y_query**2):.4f}")
```

### 5.3 径向基函数插值

```python
# 创建不规则分布的数据点
np.random.seed(42)
points = np.random.rand(30, 2) * 5  # 30个随机点在[0,5]×[0,5]区域
values = np.sin(points[:, 0]) * np.cos(points[:, 1])  # 函数值

# 创建规则网格用于评估
x = np.linspace(0, 5, 100)
y = np.linspace(0, 5, 100)
xx, yy = np.meshgrid(x, y)
grid_points = np.column_stack((xx.ravel(), yy.ravel()))

print("径向基函数插值:")

# 多二次径向基函数
rbf_multiquadric = interpolate.Rbf(points[:, 0], points[:, 1], values, 
                                   function='multiquadric')
z_multiquadric = rbf_multiquadric(xx, yy)

# 高斯径向基函数
rbf_gaussian = interpolate.Rbf(points[:, 0], points[:, 1], values, 
                              function='gaussian')
z_gaussian = rbf_gaussian(xx, yy)

# 薄板样条径向基函数
rbf_thin_plate = interpolate.Rbf(points[:, 0], points[:, 1], values, 
                                function='thin_plate')
z_thin_plate = rbf_thin_plate(xx, yy)

# 计算真实函数值（用于比较）
z_true = np.sin(xx) * np.cos(yy)

# 计算均方误差
mse_multiquadric = np.mean((z_multiquadric - z_true)**2)
mse_gaussian = np.mean((z_gaussian - z_true)**2)
mse_thin_plate = np.mean((z_thin_plate - z_true)**2)

print(f"多二次径向基函数的均方误差: {mse_multiquadric:.6f}")
print(f"高斯径向基函数的均方误差: {mse_gaussian:.6f}")
print(f"薄板样条径向基函数的均方误差: {mse_thin_plate:.6f}")

# 在特定点进行插值
x_query, y_query = 2.5, 2.5
print(f"\n在点({x_query}, {y_query})处的插值结果:")
print(f"多二次径向基函数: {rbf_multiquadric(x_query, y_query):.4f}")
print(f"高斯径向基函数: {rbf_gaussian(x_query, y_query):.4f}")
print(f"薄板样条径向基函数: {rbf_thin_plate(x_query, y_query):.4f}")
print(f"真实值: {np.sin(x_query) * np.cos(y_query):.4f}")
```

### 5.4 样条插值

```python
# 创建示例数据
x = np.linspace(0, 10, 20)
y = np.sin(x) + 0.1 * np.random.normal(size=len(x))

print("样条插值:")

# 非周期性样条插值
tck = interpolate.splrep(x, y, s=0.5)  # s是平滑因子
y_spline = interpolate.splev(np.linspace(0, 10, 200), tck)

# 周期性样条插值
x_periodic = np.linspace(0, 2*np.pi, 20)
y_periodic = np.sin(x_periodic) + 0.1 * np.random.normal(size=len(x_periodic))
tck_periodic = interpolate.splrep(x_periodic, y_periodic, s=0.1, per=True)
y_periodic_spline = interpolate.splev(np.linspace(0, 2*np.pi, 200), tck_periodic)

# 计算导数
x_eval = np.pi/2
y_eval = interpolate.splev(x_eval, tck)
y_prime = interpolate.splev(x_eval, tck, der=1)  # 一阶导数
y_double_prime = interpolate.splev(x_eval, tck, der=2)  # 二阶导数

print(f"在x={x_eval:.4f}处的插值:")
print(f"函数值: {y_eval:.4f} (真实值: {np.sin(x_eval):.4f})")
print(f"一阶导数: {y_prime:.4f} (真实值: {np.cos(x_eval):.4f})")
print(f"二阶导数: {y_double_prime:.4f} (真实值: {-np.sin(x_eval):.4f})")

# 计算样条曲线的积分
integral = interpolate.splint(0, np.pi, tck)
true_integral = 2  # sin(x)从0到π的积分是2
print(f"\n样条曲线在[0, π]上的积分: {integral:.4f} (真实值: {true_integral:.4f})")

# 计算样条曲线的根
roots = interpolate.sproot(tck)
print(f"样条曲线的根: {roots}")
print(f"sin(x)在[0, 10]上的根: {[0, np.pi, 2*np.pi, 3*np.pi]}")
```

---

## 6. 信号处理模块 (signal)

SciPy的信号处理模块提供了滤波、频谱分析、卷积等信号处理功能。

### 6.1 滤波器设计

```python
import numpy as np
from scipy import signal
import matplotlib.pyplot as plt

# 设计低通巴特沃斯滤波器
print("巴特沃斯低通滤波器设计:")

# 滤波器参数
fs = 1000  # 采样频率 (Hz)
cutoff = 100  # 截止频率 (Hz)
order = 5  # 滤波器阶数

# 设计滤波器
b, a = signal.butter(order, cutoff/(fs/2), btype='low')

# 计算频率响应
w, h = signal.freqz(b, a, worN=8000)
frequencies = w * fs / (2 * np.pi)

# 找到-3dB点
magnitude = 20 * np.log10(abs(h) + 1e-10)  # 加小值避免log(0)
cutoff_idx = np.where(magnitude <= -3)[0]
if len(cutoff_idx) > 0:
    actual_cutoff = frequencies[cutoff_idx[0]]
    print(f"设计截止频率: {cutoff} Hz")
    print(f"实际-3dB截止频率: {actual_cutoff:.2f} Hz")

# 设计高通滤波器
print("\n巴特沃斯高通滤波器设计:")
cutoff_high = 200  # 高通截止频率 (Hz)
b_high, a_high = signal.butter(order, cutoff_high/(fs/2), btype='high')

# 设计带通滤波器
print("\n巴特沃斯带通滤波器设计:")
low_cutoff = 100  # 低截止频率 (Hz)
high_cutoff = 200  # 高截止频率 (Hz)
b_band, a_band = signal.butter(order, [low_cutoff/(fs/2), high_cutoff/(fs/2)], btype='band')

# 设计带阻滤波器
print("\n巴特沃斯带阻滤波器设计:")
b_stop, a_stop = signal.butter(order, [low_cutoff/(fs/2), high_cutoff/(fs/2)], btype='bandstop')

# 设计FIR滤波器
print("\nFIR滤波器设计:")
numtaps = 51  # 滤波器系数数量
cutoff_fir = 150  # 截止频率 (Hz)
b_fir = signal.firwin(numtaps, cutoff_fir/(fs/2), window='hamming')

print(f"FIR滤波器系数数量: {numtaps}")
print(f"FIR滤波器截止频率: {cutoff_fir} Hz")
```

### 6.2 信号滤波

```python
# 创建测试信号
fs = 1000  # 采样频率 (Hz)
t = np.arange(0, 1.0, 1/fs)  # 时间向量 (1秒)

# 创建复合信号：低频成分 + 高频噪声
low_freq = 5  # 低频成分 (Hz)
high_freq = 100  # 高频噪声 (Hz)
signal_clean = np.sin(2 * np.pi * low_freq * t)
noise = 0.5 * np.sin(2 * np.pi * high_freq * t)
signal_noisy = signal_clean + noise

print("信号滤波应用:")

# 使用低通滤波器滤波
signal_filtered = signal.filtfilt(b, a, signal_noisy)

# 计算滤波前后的信噪比
snr_before = 10 * np.log10(np.var(signal_clean) / np.var(signal_noisy - signal_clean))
snr_after = 10 * np.log10(np.var(signal_clean) / np.var(signal_filtered - signal_clean))

print(f"滤波前信噪比: {snr_before:.2f} dB")
print(f"滤波后信噪比: {snr_after:.2f} dB")
print(f"信噪比改善: {snr_after - snr_before:.2f} dB")

# 使用FIR滤波器滤波
signal_fir_filtered = signal.filtfilt(b_fir, [1.0], signal_noisy)

# 计算FIR滤波后的信噪比
snr_fir = 10 * np.log10(np.var(signal_clean) / np.var(signal_fir_filtered - signal_clean))
print(f"FIR滤波后信噪比: {snr_fir:.2f} dB")

# 使用中值滤波去除脉冲噪声
signal_impulse_noise = signal_clean.copy()
impulse_indices = np.random.choice(len(signal_clean), size=20, replace=False)
signal_impulse_noise[impulse_indices] += 2.0  # 添加脉冲噪声

# 中值滤波
signal_median_filtered = signal.medfilt(signal_impulse_noise, kernel_size=5)

# 计算中值滤波前后的均方误差
mse_before = np.mean((signal_impulse_noise - signal_clean)**2)
mse_after = np.mean((signal_median_filtered - signal_clean)**2)

print(f"\n脉冲噪声处理:")
print(f"中值滤波前均方误差: {mse_before:.4f}")
print(f"中值滤波后均方误差: {mse_after:.4f}")
print(f"误差减少: {((mse_before - mse_after) / mse_before * 100):.2f}%")
```

### 6.3 频谱分析

```python
# 创建测试信号
fs = 1000  # 采样频率 (Hz)
t = np.arange(0, 2.0, 1/fs)  # 时间向量 (2秒)

# 创建包含多个频率成分的信号
f1, f2, f3 = 50, 120, 300  # 频率成分 (Hz)
signal_multi_freq = (np.sin(2 * np.pi * f1 * t) + 
                    0.5 * np.sin(2 * np.pi * f2 * t) + 
                    0.25 * np.sin(2 * np.pi * f3 * t))

# 添加噪声
np.random.seed(42)
noise = 0.2 * np.random.normal(size=len(t))
signal_noisy = signal_multi_freq + noise

print("频谱分析:")

# 计算功率谱密度
frequencies, psd = signal.welch(signal_noisy, fs, nperseg=1024)

# 找到主要频率峰值
peaks, _ = signal.find_peaks(psd, height=0.01)
peak_frequencies = frequencies[peaks]
peak_heights = psd[peaks]

print("检测到的主要频率峰值:")
for freq, height in zip(peak_frequencies, peak_heights):
    print(f"频率: {freq:.2f} Hz, 功率: {height:.4f}")

# 短时傅里叶变换 (STFT)
f, t_stft, Zxx = signal.stft(signal_noisy, fs, nperseg=256)

# 计算频谱图
spectrogram = np.abs(Zxx)**2

print(f"\n短时傅里叶变换 (STFT):")
print(f"时间分辨率: {t_stft[1] - t_stft[0]:.4f} 秒")
print(f"频率分辨率: {f[1] - f[0]:.2f} Hz")

# 设计并应用窗函数
window = signal.windows.hann(512)
print(f"\n汉宁窗函数:")
print(f"窗长度: {len(window)}")
print(f"第一个和最后五个值: {window[:5]} ... {window[-5:]}")

# 计算加窗后的频谱
windowed_signal = signal_noisy[:512] * window
freq_windowed = np.fft.rfftfreq(len(windowed_signal), 1/fs)
fft_windowed = np.fft.rfft(windowed_signal)
magnitude_windowed = np.abs(fft_windowed)
```

### 6.4 卷积和相关

```python
# 创建测试信号
x = np.random.randn(100)  # 随机信号
h = np.array([0.2, 0.5, 0.2])  # 简单的3点平均滤波器

print("卷积和相关操作:")

# 线性卷积
conv_linear = signal.convolve(x, h, mode='full')
print(f"线性卷积结果长度: {len(conv_linear)}")
print(f"理论长度: {len(x) + len(h) - 1}")

# 使用FFT进行快速卷积
conv_fft = signal.fftconvolve(x, h, mode='full')
print(f"FFT卷积结果长度: {len(conv_fft)}")
print(f"与线性卷积的误差: {np.max(np.abs(conv_linear - conv_fft)):.10f}")

# 相关操作
# 自相关
autocorr = signal.correlate(x, x, mode='full')
autocorr_normalized = autocorr / autocorr[len(x)-1]  # 归一化

print(f"\n自相关结果:")
print(f"中心点索引: {len(x)-1}")
print(f"中心点值: {autocorr[len(x)-1]:.4f}")
print(f"第一个值: {autocorr[0]:.4f}")
print(f"归一化后中心点值: {autocorr_normalized[len(x)-1]:.4f}")

# 互相关
y = np.roll(x, 10)  # 将x信号延迟10个样本
crosscorr = signal.correlate(x, y, mode='full')
peak_idx = np.argmax(crosscorr)
delay = peak_idx - (len(x) - 1)

print(f"\n互相关分析:")
print(f"实际延迟: 10 个样本")
print(f"通过互相关检测到的延迟: {delay} 个样本")

# 设计匹配滤波器
template = np.sin(2 * np.pi * 5 * np.arange(0, 1, 0.01))  # 5Hz正弦波模板
signal_with_template = np.zeros(200)
signal_with_template[50:50+len(template)] = template
signal_with_template += 0.2 * np.random.normal(size=len(signal_with_template))

# 匹配滤波
matched_filter_output = signal.correlate(signal_with_template, template, mode='valid')
peak_idx = np.argmax(matched_filter_output)
print(f"\n匹配滤波:")
print(f"模板起始位置: 50")
print(f"检测到的位置: {peak_idx}")
```

---

## 7. 傅里叶变换模块 (fftpack)

SciPy的傅里叶变换模块提供了快速傅里叶变换(FFT)及其相关功能。

### 7.1 一维FFT

```python
import numpy as np
from scipy import fftpack
import matplotlib.pyplot as plt

# 创建测试信号
fs = 1000  # 采样频率 (Hz)
t = np.arange(0, 1.0, 1/fs)  # 时间向量 (1秒)

# 创建包含多个频率成分的信号
f1, f2 = 50, 120  # 频率成分 (Hz)
signal_data = np.sin(2 * np.pi * f1 * t) + 0.5 * np.sin(2 * np.pi * f2 * t)

print("一维快速傅里叶变换:")

# 计算FFT
fft_result = fftpack.fft(signal_data)

# 计算频率轴
freqs = fftpack.fftfreq(len(signal_data), 1/fs)

# 计算幅值谱
magnitude = np.abs(fft_result)

# 找到主要频率分量
positive_freq_indices = np.where(freqs > 0)[0]
peak_indices = signal.find_peaks(magnitude[positive_freq_indices], height=10)[0]
peak_freqs = freqs[positive_freq_indices[peak_indices]]
peak_magnitudes = magnitude[positive_freq_indices[peak_indices]]

print("检测到的主要频率分量:")
for freq, mag in zip(peak_freqs, peak_magnitudes):
    print(f"频率: {freq:.2f} Hz, 幅值: {mag:.2f}")

# 逆FFT恢复信号
signal_reconstructed = fftpack.ifft(fft_result)

# 计算重构误差
reconstruction_error = np.mean(np.abs(signal_data - signal_reconstructed.real)**2)
print(f"\n重构均方误差: {reconstruction_error:.10f}")

# 实际信号的FFT示例
print("\n实际信号的FFT分析:")

# 创建一个更复杂的信号
t_extended = np.arange(0, 2.0, 1/fs)
complex_signal = (np.sin(2 * np.pi * 10 * t_extended) + 
                 0.8 * np.sin(2 * np.pi * 25 * t_extended) + 
                 0.5 * np.sin(2 * np.pi * 50 * t_extended) +
                 0.3 * np.random.normal(size=len(t_extended)))

# 计算FFT
complex_fft = fftpack.fft(complex_signal)
complex_freqs = fftpack.fftfreq(len(complex_signal), 1/fs)
complex_magnitude = np.abs(complex_fft)

# 分析频率成分
positive_freqs = complex_freqs[:len(complex_freqs)//2]
positive_magnitude = complex_magnitude[:len(complex_magnitude)//2]

# 找到前5个最强的频率分量
top_indices = np.argsort(positive_magnitude)[-5:][::-1]
print("前5个最强的频率分量:")
for i in top_indices:
    if positive_freqs[i] > 0:  # 忽略直流分量
        print(f"频率: {positive_freqs[i]:.2f} Hz, 幅值: {positive_magnitude[i]:.2f}")
```

### 7.2 二维FFT

```python
# 创建一个二维测试图像
x = np.linspace(-5, 5, 256)
y = np.linspace(-5, 5, 256)
xx, yy = np.meshgrid(x, y)

# 创建一个包含不同频率成分的图像
image = (np.sin(xx) * np.cos(yy) + 
         0.5 * np.sin(3*xx) * np.cos(3*yy) +
         0.25 * np.sin(5*xx) * np.cos(5*yy))

print("二维快速傅里叶变换:")

# 计算二维FFT
fft2d = fftpack.fft2(image)

# 将零频率移到中心
fft2d_shifted = fftpack.fftshift(fft2d)

# 计算幅值谱
magnitude_2d = np.abs(fft2d_shifted)

# 计算相位谱
phase_2d = np.angle(fft2d_shifted)

print(f"原始图像尺寸: {image.shape}")
print(f"二维FFT结果尺寸: {fft2d.shape}")
print(f"幅值谱最大值: {np.max(magnitude_2d):.2f}")
print(f"相位谱范围: [{np.min(phase_2d):.2f}, {np.max(phase_2d):.2f}]")

# 逆二维FFT恢复图像
image_reconstructed = fftpack.ifft2(fft2d).real

# 计算重构误差
reconstruction_error = np.mean((image - image_reconstructed)**2)
print(f"重构均方误差: {reconstruction_error:.10f}")

# 二维FFT的应用：低通滤波
print("\n二维FFT应用：低通滤波:")

# 创建低通滤波器
rows, cols = image.shape
crow, ccol = rows//2, cols//2  # 中心点
radius = 30  # 滤波器半径

# 创建圆形掩码
mask = np.zeros((rows, cols))
y, x = np.ogrid[:rows, :cols]
mask_area = (x - ccol)**2 + (y - crow)**2 <= radius**2
mask[mask_area] = 1

# 应用滤波器
filtered_fft = fft2d_shifted * mask
filtered_image = fftpack.ifft2(fftpack.ifftshift(filtered_fft)).real

# 计算滤波前后的差异
difference = image - filtered_image
filtering_energy = np.sum(difference**2)
total_energy = np.sum(image**2)
energy_ratio = filtering_energy / total_energy

print(f"滤波后保留的能量比例: {(1-energy_ratio)*100:.2f}%")
print(f"滤除的能量比例: {energy_ratio*100:.2f}%")
```

### 7.3 离散余弦变换(DCT)

```python
# 创建测试信号
x = np.linspace(0, 1, 128)
signal_data = np.sin(2 * np.pi * 5 * x) + 0.5 * np.sin(2 * np.pi * 12 * x)

print("离散余弦变换(DCT):")

# 计算DCT
dct_result = fftpack.dct(signal_data, type=2)

# 计算逆DCT
signal_reconstructed = fftpack.idct(dct_result, type=2) / (2 * len(signal_data))

# 计算重构误差
reconstruction_error = np.mean((signal_data - signal_reconstructed)**2)
print(f"DCT重构均方误差: {reconstruction_error:.10f}")

# DCT用于压缩
print("\nDCT用于信号压缩:")

# 保留前N个系数
compression_ratios = [0.9, 0.5, 0.2, 0.1]  # 保留系数的比例

for ratio in compression_ratios:
    num_coeffs = int(len(dct_result) * ratio)
    
    # 创建压缩后的DCT系数（保留前N个，其余置零）
    compressed_dct = np.zeros_like(dct_result)
    compressed_dct[:num_coeffs] = dct_result[:num_coeffs]
    
    # 逆DCT重构信号
    compressed_signal = fftpack.idct(compressed_dct, type=2) / (2 * len(signal_data))
    
    # 计算压缩误差
    compression_error = np.mean((signal_data - compressed_signal)**2)
    
    print(f"保留 {ratio*100:.0f}% 系数，均方误差: {compression_error:.6f}")

# 二维DCT用于图像压缩
print("\n二维DCT用于图像压缩:")

# 创建一个简单的测试图像
image_size = 64
x = np.linspace(0, 4*np.pi, image_size)
y = np.linspace(0, 4*np.pi, image_size)
xx, yy = np.meshgrid(x, y)
test_image = np.sin(xx) * np.cos(yy) + 0.5 * np.sin(2*xx) * np.cos(2*yy)

# 计算二维DCT
dct2d = fftpack.dct(fftpack.dct(test_image.T, type=2, norm='ortho').T, type=2, norm='ortho')

# 保留一定比例的系数
keep_ratio = 0.2
threshold = np.sort(np.abs(dct2d).flatten())[-int(len(dct2d.flatten()) * keep_ratio)]

# 创建压缩后的DCT系数
compressed_dct2d = dct2d * (np.abs(dct2d) > threshold)

# 逆二维DCT重构图像
compressed_image = fftpack.idct(fftpack.idct(compressed_dct2d.T, type=2, norm='ortho').T, type=2, norm='ortho')

# 计算压缩误差
compression_error = np.mean((test_image - compressed_image)**2)
print(f"保留 {keep_ratio*100:.0f}% 系数，图像压缩均方误差: {compression_error:.6f}")
```

### 7.4 实际信号处理应用

```python
# 模拟音频信号
fs = 44100  # 采样频率 (Hz)
duration = 2  # 持续时间 (秒)
t = np.arange(0, duration, 1/fs)  # 时间向量

# 创建一个包含多个频率成分的"音频"信号
audio_signal = (np.sin(2 * np.pi * 440 * t) +  # A4音符
               0.5 * np.sin(2 * np.pi * 880 * t) +  # A5音符
               0.3 * np.sin(2 * np.pi * 1320 * t) +  # E6音符
               0.1 * np.random.normal(size=len(t)))  # 噪声

print("音频信号分析:")

# 计算FFT
audio_fft = fftpack.fft(audio_signal)
audio_freqs = fftpack.fftfreq(len(audio_signal), 1/fs)
audio_magnitude = np.abs(audio_fft)

# 只分析正频率部分
positive_freq_indices = np.where(audio_freqs > 0)[0]
positive_freqs = audio_freqs[positive_freq_indices]
positive_magnitude = audio_magnitude[positive_freq_indices]

# 找到主要频率分量
peak_indices = signal.find_peaks(positive_magnitude, height=1000)[0]
peak_freqs = positive_freqs[peak_indices]
peak_magnitudes = positive_magnitude[peak_indices]

print("检测到的主要频率分量:")
for freq, mag in zip(peak_freqs[:5], peak_magnitudes[:5]):  # 只显示前5个
    print(f"频率: {freq:.2f} Hz, 幅值: {mag:.2f}")

# 短时傅里叶变换 (STFT) - 使用SciPy实现
print("\n短时傅里叶变换 (STFT):")

# STFT参数
window_size = 1024
hop_size = 512
window = signal.windows.hann(window_size)

# 计算STFT
num_frames = (len(audio_signal) - window_size) // hop_size + 1
stft_result = np.zeros((window_size//2 + 1, num_frames), dtype=complex)

for i in range(num_frames):
    start = i * hop_size
    end = start + window_size
    windowed_signal = audio_signal[start:end] * window
    fft_result = fftpack.fft(windowed_signal)
    stft_result[:, i] = fft_result[:window_size//2 + 1]

# 计算频谱图
spectrogram = np.abs(stft_result)**2

print(f"STFT帧数: {num_frames}")
print(f"频率分辨率: {fs/(2*(window_size//2 + 1)):.2f} Hz")
print(f"时间分辨率: {hop_size/fs*1000:.2f} ms")

# 检测特定频率随时间的变化
target_freq = 440  # A4音符
freq_bin = int(target_freq / (fs/2) * (window_size//2 + 1))
freq_evolution = spectrogram[freq_bin, :]

# 找到该频率最活跃的时间段
peak_time_indices = signal.find_peaks(freq_evolution, height=np.max(freq_evolution)*0.5)[0]
peak_times = peak_time_indices * hop_size / fs

print(f"\n频率 {target_freq} Hz 最活跃的时间点:")
for time_point in peak_times[:3]:  # 只显示前3个
    print(f"时间: {time_point:.2f} 秒")
```

---

## 8. 积分模块 (integrate)

SciPy的积分模块提供了数值积分和常微分方程求解的功能。

### 8.1 数值积分

```python
import numpy as np
from scipy import integrate
import matplotlib.pyplot as plt

# 定义一些测试函数
def f1(x):
    """简单函数: x^2"""
    return x**2

def f2(x):
    """三角函数: sin(x)"""
    return np.sin(x)

def f3(x):
    """指数函数: exp(-x^2)"""
    return np.exp(-x**2)

def f4(x):
    """有奇点的函数: 1/sqrt(x)"""
    return 1/np.sqrt(x)

print("数值积分示例:")

# 单重积分
result_f1, error_f1 = integrate.quad(f1, 0, 1)
true_f1 = 1/3  # ∫x^2 dx from 0 to 1 = 1/3
print(f"∫x^2 dx from 0 to 1: {result_f1:.6f} (真实值: {true_f1:.6f}, 误差: {abs(result_f1-true_f1):.10f})")

result_f2, error_f2 = integrate.quad(f2, 0, np.pi)
true_f2 = 2  # ∫sin(x) dx from 0 to π = 2
print(f"∫sin(x) dx from 0 to π: {result_f2:.6f} (真实值: {true_f2:.6f}, 误差: {abs(result_f2-true_f2):.10f})")

result_f3, error_f3 = integrate.quad(f3, -np.inf, np.inf)
true_f3 = np.sqrt(np.pi)  # ∫exp(-x^2) dx from -∞ to ∞ = √π
print(f"∫exp(-x^2) dx from -∞ to ∞: {result_f3:.6f} (真实值: {true_f3:.6f}, 误差: {abs(result_f3-true_f3):.10f})")

# 处理有奇点的函数
result_f4, error_f4 = integrate.quad(f4, 0, 1)
true_f4 = 2  # ∫1/√x dx from 0 to 1 = 2
print(f"∫1/√x dx from 0 to 1: {result_f4:.6f} (真实值: {true_f4:.6f}, 误差: {abs(result_f4-true_f4):.10f})")

# 双重积分
def f5(x, y):
    """二元函数: x^2 + y^2"""
    return x**2 + y**2

# 计算双重积分: ∫∫(x^2 + y^2) dx dy from x=0 to 1, y=0 to 1
result_double, error_double = integrate.dblquad(lambda y, x: f5(x, y), 0, 1, 0, 1)
true_double = 2/3  # 计算结果
print(f"\n双重积分 ∫∫(x^2 + y^2) dx dy from [0,1]×[0,1]: {result_double:.6f} (真实值: {true_double:.6f}, 误差: {abs(result_double-true_double):.10f})")

# 三重积分
def f6(x, y, z):
    """三元函数: x + y + z"""
    return x + y + z

# 计算三重积分: ∫∫∫(x + y + z) dx dy dz from [0,1]×[0,1]×[0,1]
result_triple, error_triple = integrate.tplquad(
    lambda z, y, x: f6(x, y, z), 0, 1, 
    lambda x: 0, lambda x: 1, 
    lambda x, y: 0, lambda x, y: 1
)
true_triple = 3/2  # 计算结果
print(f"三重积分 ∫∫∫(x + y + z) dx dy dz from [0,1]³: {result_triple:.6f} (真实值: {true_triple:.6f}, 误差: {abs(result_triple-true_triple):.10f})")
```

### 8.2 常微分方程(ODE)求解

```python
# 定义一些ODE系统

# 示例1: 简单的一阶ODE dy/dt = -y
def ode1(t, y):
    return -y

# 初始条件
y0_1 = [5]  # y(0) = 5

# 时间点
t_span = (0, 5)  # 从t=0到t=5
t_eval = np.linspace(0, 5, 100)  # 求解的时间点

print("常微分方程求解:")

# 求解ODE1
solution1 = integrate.solve_ivp(ode1, t_span, y0_1, t_eval=t_eval, method='RK45')

# 解析解: y(t) = 5*exp(-t)
analytical_solution1 = 5 * np.exp(-t_eval)

# 计算误差
error1 = np.mean((solution1.y[0] - analytical_solution1)**2)
print(f"ODE1 dy/dt = -y, y(0)=5:")
print(f"数值解在t=5时: {solution1.y[0][-1]:.6f}")
print(f"解析解在t=5时: {analytical_solution1[-1]:.6f}")
print(f"均方误差: {error1:.10f}")

# 示例2: 二阶ODE (阻尼振动)
# d²x/dt² + 2ζω₀(dx/dt) + ω₀²x = 0
# 转换为一阶系统:
# dx/dt = v
# dv/dt = -2ζω₀v - ω₀²x

def damped_oscillator(t, y):
    """阻尼振动系统"""
    x, v = y
    omega0 = 2 * np.pi  # 固有频率
    zeta = 0.1  # 阻尼比
    dxdt = v
    dvdt = -2 * zeta * omega0 * v - omega0**2 * x
    return [dxdt, dvdt]

# 初始条件
y0_2 = [1, 0]  # x(0)=1, v(0)=0

# 求解ODE2
solution2 = integrate.solve_ivp(damped_oscillator, t_span, y0_2, t_eval=t_eval, method='RK45')

print(f"\n阻尼振动系统:")
print(f"位置x(t)的极值点数量: {len(signal.find_peaks(solution2.y[0])[0])}")
print(f"速度v(t)的极值点数量: {len(signal.find_peaks(solution2.y[1])[0])}")

# 示例3: 洛伦兹系统 (混沌系统)
def lorenz(t, y):
    """洛伦兹系统"""
    sigma, rho, beta = 10, 28, 8/3
    x, y, z = y
    dxdt = sigma * (y - x)
    dydt = x * (rho - z) - y
    dzdt = x * y - beta * z
    return [dxdt, dydt, dzdt]

# 初始条件
y0_3 = [1, 1, 1]  # x(0)=1, y(0)=1, z(0)=1

# 时间范围
t_span_lorenz = (0, 50)
t_eval_lorenz = np.linspace(0, 50, 5000)

# 求解洛伦兹系统
solution_lorenz = integrate.solve_ivp(lorenz, t_span_lorenz, y0_3, t_eval=t_eval_lorenz, method='RK45')

print(f"\n洛伦兹系统:")
print(f"求解时间范围: {t_span_lorenz[0]} 到 {t_span_lorenz[1]}")
print(f"最终状态: x={solution_lorenz.y[0][-1]:.4f}, y={solution_lorenz.y[1][-1]:.4f}, z={solution_lorenz.y[2][-1]:.4f}")

# 示例4: 刚性ODE系统 (范德波尔振荡器)
def van_der_pol(t, y, mu=1000):
    """范德波尔振荡器 - 刚性ODE系统"""
    x, v = y
    dxdt = v
    dvdt = mu * (1 - x**2) * v - x
    return [dxdt, dvdt]

# 初始条件
y0_4 = [2, 0]  # x(0)=2, v(0)=0

# 时间范围
t_span_vdp = (0, 300)
t_eval_vdp = np.linspace(0, 300, 1000)

# 使用适合刚性系统的求解器
solution_vdp = integrate.solve_ivp(
    van_der_pol, t_span_vdp, y0_4, t_eval=t_eval_vdp, 
    method='Radau', args=(1000,)  # Radau方法适合刚性系统
)

print(f"\n范德波尔振荡器 (刚性ODE系统):")
print(f"求解时间范围: {t_span_vdp[0]} 到 {t_span_vdp[1]}")
print(f"位置x(t)的振荡次数: {len(signal.find_peaks(solution_vdp.y[0])[0])}")
```

### 8.3 边界值问题(BVP)求解

```python
# 边界值问题示例: y'' + λy = 0, y(0)=0, y(π)=0
# 这是特征值问题，特征值为λ = n², n=1,2,3,...

def bvp_ode(x, y, p):
    """边界值问题的ODE"""
    # p是参数，这里p[0]是λ
    lam = p[0]
    return np.vstack((y[1], -lam * y[0]))

def bvp_bc(ya, yb, p):
    """边界条件"""
    # ya是x=0处的值，yb是x=π处的值
    return np.array([ya[0], yb[0]])  # y(0)=0, y(π)=0

# 初始网格
x = np.linspace(0, np.pi, 20)

# 初始猜测解
y_guess = np.zeros((2, x.size))
y_guess[0] = np.sin(x)  # 初始猜测y = sin(x)

# 初始猜测特征值λ
p_guess = [1.0]  # 初始猜测λ=1

print("边界值问题求解:")

# 求解边界值问题
solution_bvp = integrate.solve_bvp(bvp_ode, bvp_bc, x, y_guess, p_guess)

print(f"计算得到的特征值λ: {solution_bvp.p[0]:.6f}")
print(f"理论值(第一个特征值): {1.0:.6f}")  # 第一个特征值应该是1

# 计算相对误差
error = abs(solution_bvp.p[0] - 1.0) / 1.0 * 100
print(f"相对误差: {error:.4f}%")

# 另一个边界值问题: y'' = -y^2, y(0)=0, y(1)=1
def nonlinear_bvp_ode(x, y):
    """非线性边界值问题的ODE"""
    return np.vstack((y[1], -y[0]**2))

def nonlinear_bvp_bc(ya, yb):
    """非线性边界条件"""
    return np.array([ya[0], yb[0] - 1])  # y(0)=0, y(1)=1

# 初始网格
x_nl = np.linspace(0, 1, 20)

# 初始猜测解
y_guess_nl = np.zeros((2, x_nl.size))
y_guess_nl[0] = x_nl  # 初始猜测y = x

print(f"\n非线性边界值问题 y'' = -y^2, y(0)=0, y(1)=1:")

# 求解非线性边界值问题
solution_nl = integrate.solve_bvp(nonlinear_bvp_ode, nonlinear_bvp_bc, x_nl, y_guess_nl)

# 计算导数在边界处的值
print(f"y'(0) = {solution_nl.y[1][0]:.6f}")
print(f"y'(1) = {solution_nl.y[1][-1]:.6f}")

# 计算y''的平均值
y_second_derivative = -solution_nl.y[0]**2
avg_y_second_derivative = np.mean(y_second_derivative)
print(f"y''的平均值: {avg_y_second_derivative:.6f}")
```

### 8.4 数值积分的应用

```python
# 应用1: 计算不规则形状的面积
def polygon_area(x_coords, y_coords):
    """使用格林定理计算多边形面积"""
    def integrand(t):
        # 参数化边界
        idx = int(t) % len(x_coords)
        next_idx = (idx + 1) % len(x_coords)
        local_t = t - int(t)
        
        x = x_coords[idx] * (1 - local_t) + x_coords[next_idx] * local_t
        y = y_coords[idx] * (1 - local_t) + y_coords[next_idx] * local_t
        
        dx = (x_coords[next_idx] - x_coords[idx])
        dy = (y_coords[next_idx] - y_coords[idx])
        
        return x * dy
    
    # 沿边界积分
    perimeter = np.sum(np.sqrt(np.diff(np.append(x_coords, x_coords[0]))**2 + 
                              np.diff(np.append(y_coords, y_coords[0]))**2))
    integral, _ = integrate.quad(integrand, 0, len(x_coords))
    return 0.5 * integral

# 定义一个不规则多边形
x_poly = [0, 2, 3, 1.5, 0, -1, -2, -1]
y_poly = [0, 1, 3, 4, 5, 4, 2, 1]

area = polygon_area(x_poly, y_poly)
print(f"不规则多边形的面积: {area:.4f}")

# 应用2: 计算函数曲线下的面积
def curve_area(func, a, b, num_points=100):
    """计算函数曲线下的面积"""
    x = np.linspace(a, b, num_points)
    y = func(x)
    return integrate.trapz(y, x)

# 计算sin(x)在[0, π]下的面积
area_sin = curve_area(np.sin, 0, np.pi)
print(f"sin(x)在[0, π]下的面积: {area_sin:.6f} (理论值: 2.0)")

# 应用3: 计算概率分布的累积分布函数(CDF)
def normal_cdf(x, mu=0, sigma=1):
    """正态分布的累积分布函数"""
    def integrand(t):
        return 1/(sigma * np.sqrt(2 * np.pi)) * np.exp(-0.5 * ((t - mu) / sigma)**2)
    
    # 从-∞到x积分
    if x < -10:  # 对于很小的x，近似为0
        return 0
    elif x > 10:  # 对于很大的x，近似为1
        return 1
    else:
        result, _ = integrate.quad(integrand, -10, x)
        return result

# 计算一些标准正态分布的分位数
probabilities = [0.025, 0.5, 0.975]
print(f"\n标准正态分布的分位数:")
for p in probabilities:
    # 使用二分法找到对应的分位数
    left, right = -10, 10
    for _ in range(50):  # 50次迭代通常足够精确
        mid = (left + right) / 2
        if normal_cdf(mid) < p:
            left = mid
        else:
            right = mid
    
    quantile = (left + right) / 2
    print(f"P(Z ≤ {quantile:.4f}) = {p:.3f}")

# 应用4: 计算函数的平均值
def function_average(func, a, b):
    """计算函数在区间[a,b]上的平均值"""
    integral, _ = integrate.quad(func, a, b)
    return integral / (b - a)

# 计算sin(x)在[0, π]上的平均值
avg_sin = function_average(np.sin, 0, np.pi)
print(f"\nsin(x)在[0, π]上的平均值: {avg_sin:.6f} (理论值: {2/np.pi:.6f})")

# 计算x^2在[0, 1]上的平均值
avg_x2 = function_average(lambda x: x**2, 0, 1)
print(f"x^2在[0, 1]上的平均值: {avg_x2:.6f} (理论值: 1/3 ≈ {1/3:.6f})")
```

---

## 9. 特殊函数模块 (special)

SciPy的特殊函数模块提供了大量的特殊数学函数，包括贝塞尔函数、伽马函数、误差函数等。

### 9.1 贝塞尔函数

```python
import numpy as np
from scipy import special
import matplotlib.pyplot as plt

print("贝塞尔函数:")

# 第一类贝塞尔函数
x = np.linspace(0, 20, 500)
j0 = special.j0(x)  # 零阶第一类贝塞尔函数
j1 = special.j1(x)  # 一阶第一类贝塞尔函数
j2 = special.jv(2, x)  # 二阶第一类贝塞尔函数

print("第一类贝塞尔函数在特定点的值:")
for val in [0, 1, 5, 10]:
    print(f"J0({val}) = {special.j0(val):.6f}")
    print(f"J1({val}) = {special.j1(val):.6f}")
    print(f"J2({val}) = {special.jv(2, val):.6f}")
    print()

# 第二类贝塞尔函数 (诺伊曼函数)
y0 = special.y0(x)  # 零阶第二类贝塞尔函数
y1 = special.y1(x)  # 一阶第二类贝塞尔函数

print("第二类贝塞尔函数在特定点的值:")
for val in [1, 5, 10]:
    print(f"Y0({val}) = {special.y0(val):.6f}")
    print(f"Y1({val}) = {special.y1(val):.6f}")
    print()

# 修正贝塞尔函数
i0 = special.i0(x)  # 零阶第一类修正贝塞尔函数
k0 = special.k0(x)  # 零阶第二类修正贝塞尔函数

print("修正贝塞尔函数在特定点的值:")
for val in [0, 1, 5, 10]:
    print(f"I0({val}) = {special.i0(val):.6f}")
    print(f"K0({val}) = {special.k0(val):.6f}")
    print()

# 贝塞尔函数的零点
print("贝塞尔函数的零点:")
# J0的前5个零点
j0_zeros = special.jn_zeros(0, 5)
print(f"J0的前5个零点: {j0_zeros}")

# J1的前5个零点
j1_zeros = special.jn_zeros(1, 5)
print(f"J1的前5个零点: {j1_zeros}")

# 贝塞尔函数的应用：圆形膜的振动模式
print("\n圆形膜振动模式:")
# 计算不同模式的频率比
for n in range(1, 4):  # 径向模式数
    for m in range(1, 3):  # 角向模式数
        zero = special.jn_zeros(m, n)[-1]  # 第n个零点
        print(f"模式({m},{n})的频率比: {zero:.4f}")
```

### 9.2 伽马函数和相关函数

```python
print("伽马函数和相关函数:")

# 伽马函数 Γ(x)
def gamma_values(x):
    return special.gamma(x)

# 阶乘函数 n! = Γ(n+1)
def factorial_values(n):
    return special.gamma(n + 1)

print("伽马函数值:")
for val in [0.5, 1, 1.5, 2, 3, 4, 5]:
    print(f"Γ({val}) = {special.gamma(val):.6f}")

print("\n阶乘值:")
for n in range(1, 6):
    print(f"{n}! = Γ({n}+1) = {factorial_values(n):.1f}")

# 贝塔函数 B(x,y) = Γ(x)Γ(y)/Γ(x+y)
print("\n贝塔函数:")
for x, y in [(1, 1), (1, 2), (2, 2), (0.5, 0.5)]:
    beta_val = special.beta(x, y)
    gamma_product = special.gamma(x) * special.gamma(y) / special.gamma(x + y)
    print(f"B({x}, {y}) = {beta_val:.6f}")
    print(f"Γ({x})Γ({y})/Γ({x}+{y}) = {gamma_product:.6f}")
    print(f"误差: {abs(beta_val - gamma_product):.10f}")

# 对数伽马函数 log(Γ(x))
print("\n对数伽马函数:")
for val in [5, 10, 50, 100]:
    log_gamma = special.gammaln(val)
    direct_log = np.log(special.gamma(val))
    print(f"log(Γ({val})) = {log_gamma:.6f}")
    print(f"log(Γ({val})) 直接计算 = {direct_log:.6f}")
    print(f"误差: {abs(log_gamma - direct_log):.10f}")

# 不完全伽马函数
print("\n不完全伽马函数:")
for a, x in [(2, 1), (2, 5), (5, 3)]:
    lower = special.gammainc(a, x)  # 下不完全伽马函数 γ(a,x)
    upper = special.gammaincc(a, x)  # 上不完全伽马函数 Γ(a,x)
    total = lower + upper
    print(f"γ({a}, {x}) = {lower:.6f}")
    print(f"Γ({a}, {x}) = {upper:.6f}")
    print(f"总和 = {total:.6f} (应为Γ({a}) = {special.gamma(a):.6f})")
```

### 9.3 误差函数和相关函数

```python
print("误差函数和相关函数:")

# 误差函数 erf(x)
print("误差函数 erf(x):")
for val in [0, 0.5, 1, 2]:
    erf_val = special.erf(val)
    print(f"erf({val}) = {erf_val:.6f}")

# 互补误差函数 erfc(x) = 1 - erf(x)
print("\n互补误差函数 erfc(x):")
for val in [0, 0.5, 1, 2]:
    erfc_val = special.erfc(val)
    print(f"erfc({val}) = {erfc_val:.6f}")
    print(f"1 - erf({val}) = {1 - special.erf(val):.6f}")
    print(f"误差: {abs(erfc_val - (1 - special.erf(val))):.10f}")

# 逆误差函数
print("\n逆误差函数 erf^(-1)(x):")
for val in [0.1, 0.5, 0.9]:
    inv_erf = special.erfinv(val)
    print(f"erf^(-1)({val}) = {inv_erf:.6f}")
    print(f"验证: erf({inv_erf:.6f}) = {special.erf(inv_erf):.6f}")

# 正态分布相关的特殊函数
print("\n正态分布相关函数:")
# 标准正态分布的CDF
def standard_normal_cdf(x):
    return 0.5 * (1 + special.erf(x / np.sqrt(2)))

# 标准正态分布的逆CDF
def standard_normal_ppf(p):
    return np.sqrt(2) * special.erfinv(2 * p - 1)

for x in [-2, -1, 0, 1, 2]:
    cdf_val = standard_normal_cdf(x)
    ppf_val = standard_normal_ppf(cdf_val)
    print(f"Φ({x}) = {cdf_val:.6f}")
    print(f"Φ^(-1)({cdf_val:.6f}) = {ppf_val:.6f}")
    print(f"误差: {abs(ppf_val - x):.10f}")
```

### 9.4 椭圆积分和超几何函数

```python
print("椭圆积分和超几何函数:")

# 完全椭圆积分
print("完全椭圆积分:")
for k in [0, 0.5, 0.9]:
    K = special.ellipk(k**2)  # 第一类完全椭圆积分
    E = special.ellipe(k**2)  # 第二类完全椭圆积分
    print(f"k = {k}: K = {K:.6f}, E = {E:.6f}")

# 不完全椭圆积分
print("\n不完全椭圆积分:")
for phi, k in [(np.pi/4, 0.5), (np.pi/2, 0.8), (np.pi/3, 0.9)]:
    F = special.ellipkinc(k**2, phi)  # 第一类不完全椭圆积分
    E = special.ellipeinc(k**2, phi)  # 第二类不完全椭圆积分
    print(f"φ = {phi:.3f}, k = {k}: F = {F:.6f}, E = {E:.6f}")

# 超几何函数
print("\n超几何函数:")
# 高斯超几何函数 ₂F₁(a,b;c;x)
for a, b, c, x in [(1, 1, 2, 0.5), (0.5, 1, 1.5, 0.8), (1, 2, 3, 0.3)]:
    hyp_val = special.hyp2f1(a, b, c, x)
    print(f"₂F₁({a}, {b}; {c}; {x}) = {hyp_val:.6f}")

# 合流超几何函数 ₁F₁(a;b;x)
for a, b, x in [(1, 2, 0.5), (0.5, 1, 1.0), (2, 3, 2.0)]:
    confluent_val = special.hyp1f1(a, b, x)
    print(f"₁F₁({a}; {b}; {x}) = {confluent_val:.6f}")

# 勒让德函数
print("\n勒让德函数:")
for l in range(5):
    # 计算勒让德多项式P_l(x)在x=0.5处的值
    legendre_val = special.lpmv(0, l, 0.5)
    print(f"P_{l}(0.5) = {legendre_val:.6f}")

# 球谐函数 (简化示例)
print("\n球谐函数:")
for l in range(3):
    for m in range(l+1):
        # 计算θ=π/4, φ=π/3处的球谐函数Y_l^m
        theta, phi = np.pi/4, np.pi/3
        ylm_val = special.sph_harm(m, l, phi, theta)
        print(f"Y_{l}^{m}(π/3, π/4) = {ylm_val:.6f}")
```

### 9.5 特殊函数的应用

```python
print("特殊函数的应用:")

# 应用1: 使用误差函数计算正态分布的置信区间
def normal_confidence_interval(confidence_level):
    """计算标准正态分布的置信区间"""
    alpha = 1 - confidence_level
    z_score = np.sqrt(2) * special.erfinv(1 - alpha/2)
    return (-z_score, z_score)

for conf in [0.9, 0.95, 0.99]:
    interval = normal_confidence_interval(conf)
    print(f"{conf*100:.0f}%置信区间: {interval[0]:.4f} 到 {interval[1]:.4f}")

# 应用2: 使用伽马函数计算卡方分布的CDF
def chi2_cdf(x, k):
    """计算自由度为k的卡方分布在x处的CDF"""
    return special.gammainc(k/2, x/2) / special.gamma(k/2)

for k in [2, 5, 10]:
    for x in [1, 5, 10]:
        cdf_val = chi2_cdf(x, k)
        print(f"χ²({k})分布在x={x}处的CDF: {cdf_val:.6f}")

# 应用3: 使用贝塞尔函数模拟圆形波的干涉
def circular_wave_interference(r, t, k=2*np.pi, omega=2*np.pi):
    """模拟圆形波的干涉"""
    # J0(kr) * cos(ωt)
    return special.j0(k * r) * np.cos(omega * t)

# 计算不同位置和时间的波幅
print("\n圆形波干涉模拟:")
for r in [0, 0.5, 1.0, 1.5, 2.0]:
    for t in [0, 0.25, 0.5, 0.75]:
        amplitude = circular_wave_interference(r, t)
        print(f"r={r:.1f}, t={t:.2f}: 振幅 = {amplitude:.4f}")

# 应用4: 使用椭圆积分计算钟摆的周期
def pendulum_period(amplitude, length=1.0, g=9.81):
    """计算大角度钟摆的周期"""
    # T = 4 * sqrt(L/g) * K(sin²(θ/2))
    k_squared = np.sin(amplitude/2)**2
    K = special.ellipk(k_squared)
    return 4 * np.sqrt(length/g) * K

for angle in [np.pi/12, np.pi/6, np.pi/4, np.pi/3]:  # 15°, 30°, 45°, 60°
    period = pendulum_period(angle)
    small_angle_period = 2 * np.pi  # 小角度近似
    print(f"摆幅 {angle*180/np.pi:.1f}° 的周期: {period:.6f} 秒")
    print(f"小角度近似周期: {small_angle_period:.6f} 秒")
    print(f"相对误差: {(period - small_angle_period)/small_angle_period * 100:.2f}%")
```

---

## 10. 空间数据结构和算法模块 (spatial)

SciPy的空间模块提供了空间数据结构、距离计算和空间算法的功能。

### 10.1 距离计算

```python
import numpy as np
from scipy import spatial
import matplotlib.pyplot as plt

# 创建一些点集
points1 = np.array([[0, 0], [1, 1], [2, 2], [3, 3]])
points2 = np.array([[0, 1], [1, 0], [2, 1], [1, 2]])

print("距离计算:")

# 欧几里得距离
euclidean_dist = spatial.distance.cdist(points1, points2, 'euclidean')
print("欧几里得距离矩阵:")
print(euclidean_dist)

# 曼哈顿距离
manhattan_dist = spatial.distance.cdist(points1, points2, 'cityblock')
print("\n曼哈顿距离矩阵:")
print(manhattan_dist)

# 切比雪夫距离
chebyshev_dist = spatial.distance.cdist(points1, points2, 'chebyshev')
print("\n切比雪夫距离矩阵:")
print(chebyshev_dist)

# 余弦距离
cosine_dist = spatial.distance.cdist(points1, points2, 'cosine')
print("\n余弦距离矩阵:")
print(cosine_dist)

# 计算单个点对之间的距离
print("\n点对之间的距离:")
p1 = np.array([1, 2, 3])
p2 = np.array([4, 5, 6])

print(f"点1: {p1}")
print(f"点2: {p2}")
print(f"欧几里得距离: {spatial.distance.euclidean(p1, p2):.4f}")
print(f"曼哈顿距离: {spatial.distance.cityblock(p1, p2):.4f}")
print(f"切比雪夫距离: {spatial.distance.chebyshev(p1, p2):.4f}")
print(f"余弦距离: {spatial.distance.cosine(p1, p2):.4f}")

# 计算点集的质心
centroid = np.mean(points1, axis=0)
print(f"\n点集的质心: {centroid}")
```

### 10.2 凸包和三角剖分

```python
# 创建随机点集
np.random.seed(42)
points = np.random.rand(30, 2)  # 30个随机点在[0,1]×[0,1]区域

print("凸包和三角剖分:")

# 计算凸包
hull = spatial.ConvexHull(points)
print(f"凸包顶点数量: {len(hull.vertices)}")
print(f"凸包顶点索引: {hull.vertices}")
print(f"凸包面积: {hull.area:.6f}")
print(f"凸包体积(二维中为面积): {hull.volume:.6f}")

# Delaunay三角剖分
tri = spatial.Delaunay(points)
print(f"\nDelaunay三角剖分:")
print(f"三角形数量: {len(tri.simplices)}")
print(f"前5个三角形顶点索引:")
for i in range(min(5, len(tri.simplices))):
    print(f"三角形 {i}: {tri.simplices[i]}")

# 检查点是否在三角剖分中
test_points = np.array([[0.5, 0.5], [0.1, 0.1], [0.9, 0.9]])
simplex_indices = tri.find_simplex(test_points)
print(f"\n测试点所在的三角形索引: {simplex_indices}")

# Voronoi图
vor = spatial.Voronoi(points)
print(f"\nVoronoi图:")
print(f"Voronoi区域数量: {len(vor.regions)}")
print(f"有限区域数量: {sum(1 for region in vor.regions if region and -1 not in region)}")
print(f"顶点数量: {len(vor.vertices)}")

# 查找每个点的最近邻
print("\n最近邻查询:")
kdtree = spatial.KDTree(points)
# 查找每个点的最近邻(除了自己)
distances, indices = kdtree.query(points, k=2)  # k=2因为第一个是自己
print("每个点的最近邻距离(前10个点):")
for i in range(min(10, len(points))):
    print(f"点 {i}: 最近邻距离 = {distances[i][1]:.4f}, 索引 = {indices[i][1]}")
```

### 10.3 KD树和最近邻搜索

```python
# 创建更大的点集用于测试
np.random.seed(42)
large_points = np.random.rand(1000, 3)  # 1000个三维点

print("KD树和最近邻搜索:")

# 构建KD树
kdtree = spatial.KDTree(large_points)

# 查询点
query_point = np.array([0.5, 0.5, 0.5])

# 查找最近邻
dist, idx = kdtree.query(query_point)
print(f"查询点: {query_point}")
print(f"最近邻点: {large_points[idx]}")
print(f"距离: {dist:.6f}")

# 查找k个最近邻
k = 5
distances, indices = kdtree.query(query_point, k=k)
print(f"\n查询点的{k}个最近邻:")
for i in range(k):
    print(f"第{i+1}近邻: 点 {indices[i]}, 距离 {distances[i]:.6f}")

# 查找距离小于某个阈值的所有点
radius = 0.1
indices_in_radius = kdtree.query_ball_point(query_point, r=radius)
print(f"\n距离小于{radius}的点数量: {len(indices_in_radius)}")

# 查询多个点
query_points = np.array([[0.2, 0.2, 0.2], [0.8, 0.8, 0.8], [0.5, 0.5, 0.5]])
distances, indices = kdtree.query(query_points, k=3)
print(f"\n多个查询点的3个最近邻:")
for i, point in enumerate(query_points):
    print(f"查询点 {i}: {point}")
    for j in range(3):
        print(f"  第{j+1}近邻: 点 {indices[i][j]}, 距离 {distances[i][j]:.6f}")

# 使用cKDTree (更快的C实现)
ckdtree = spatial.cKDTree(large_points)
dist_ckd, idx_ckd = ckdtree.query(query_point)
print(f"\ncKDTree查询结果:")
print(f"最近邻点: {large_points[idx_ckd]}")
print(f"距离: {dist_ckd:.6f}")
print(f"与KDTree结果是否一致: {np.allclose(dist, dist_ckd) and idx == idx_ckd}")
```

### 10.4 空间变换和旋转

```python
# 创建一些点
points = np.array([[1, 0], [0, 1], [-1, 0], [0, -1]])

print("空间变换和旋转:")

# 定义旋转矩阵
def rotation_matrix_2d(angle):
    """2D旋转矩阵"""
    return np.array([
        [np.cos(angle), -np.sin(angle)],
        [np.sin(angle), np.cos(angle)]
    ])

# 应用旋转
angle = np.pi/4  # 45度
rot_matrix = rotation_matrix_2d(angle)
rotated_points = points @ rot_matrix.T

print(f"原始点:")
for i, p in enumerate(points):
    print(f"  点{i}: {p}")

print(f"\n旋转{angle*180/np.pi:.1f}度后的点:")
for i, p in enumerate(rotated_points):
    print(f"  点{i}: [{p[0]:.4f}, {p[1]:.4f}]")

# 计算旋转矩阵的行列式(应该为1)
det = np.linalg.det(rot_matrix)
print(f"\n旋转矩阵的行列式: {det:.6f} (应为1)")

# 计算点集的质心
centroid = np.mean(points, axis=0)
rotated_centroid = np.mean(rotated_points, axis=0)
print(f"\n原始点集的质心: {centroid}")
print(f"旋转后点集的质心: {rotated_centroid}")
print(f"质心是否也旋转了: {np.allclose(rot_matrix @ centroid, rotated_centroid)}")

# 使用scipy.spatial.transform进行3D旋转
from scipy.spatial.transform import Rotation

# 创建3D点
points_3d = np.array([[1, 0, 0], [0, 1, 0], [0, 0, 1]])

# 定义旋转(使用欧拉角)
r = Rotation.from_euler('xyz', [30, 45, 60], degrees=True)
rotated_points_3d = r.apply(points_3d)

print(f"\n3D旋转示例:")
print(f"原始3D点:")
for i, p in enumerate(points_3d):
    print(f"  点{i}: {p}")

print(f"\n旋转后的3D点:")
for i, p in enumerate(rotated_points_3d):
    print(f"  点{i}: [{p[0]:.4f}, {p[1]:.4f}, {p[2]:.4f}]")

# 旋转矩阵
rot_matrix_3d = r.as_matrix()
print(f"\n3D旋转矩阵:")
print(rot_matrix_3d)

# 四元数表示
quaternion = r.as_quat()
print(f"\n四元数表示 (x, y, z, w): {quaternion}")

# 使用罗德里格斯向量表示
rodrigues = r.as_rotvec()
print(f"\n罗德里格斯向量表示: {rodrigues}")
```

---

## 11. 图像处理模块 (ndimage)

SciPy的ndimage模块提供了多维图像处理的功能。

### 11.1 基本图像操作

```python
import numpy as np
from scipy import ndimage
import matplotlib.pyplot as plt

# 创建一个简单的测试图像
x = np.linspace(-5, 5, 500)
y = np.linspace(-5, 5, 500)
xx, yy = np.meshgrid(x, y)

# 创建一个包含圆形和矩形的图像
image = np.zeros((500, 500))

# 添加圆形
circle_mask = (xx**2 + yy**2) < 4  # 半径为2的圆
image[circle_mask] = 1

# 添加矩形
rect_mask = (np.abs(xx - 2) < 1) & (np.abs(yy - 2) < 1.5)
image[rect_mask] = 0.5

print("基本图像操作:")

# 图像平移
shifted_image = ndimage.shift(image, shift=[50, 30])
print(f"图像平移 [50, 30] 像素")

# 图像旋转
rotated_image = ndimage.rotate(image, angle=45, reshape=False)
print(f"图像旋转 45 度")

# 图像缩放
zoomed_image = ndimage.zoom(image, zoom=1.5)
print(f"图像放大 1.5 倍")

# 图像翻转
flipped_lr = np.fliplr(image)  # 左右翻转
flipped_ud = np.flipud(image)  # 上下翻转
print(f"图像翻转")

# 计算图像的基本统计量
print(f"\n图像统计信息:")
print(f"最小值: {np.min(image):.4f}")
print(f"最大值: {np.max(image):.4f}")
print(f"平均值: {np.mean(image):.4f}")
print(f"标准差: {np.std(image):.4f}")
print(f"非零像素数量: {np.count_nonzero(image)}")

# 计算图像的中心矩
print(f"\n图像矩:")
moments = ndimage.moments(image)
print(f"零阶矩 (质量): {moments[0, 0]:.2f}")
print(f"一阶矩 (质心x): {moments[1, 0] / moments[0, 0]:.2f}")
print(f"一阶矩 (质心y): {moments[0, 1] / moments[0, 0]:.2f}")
print(f"二阶矩 (惯性): {moments[2, 0] + moments[0, 2]:.2f}")
```

### 11.2 滤波和卷积

```python
print("图像滤波和卷积:")

# 添加噪声
np.random.seed(42)
noisy_image = image + 0.1 * np.random.normal(size=image.shape)

# 高斯滤波
gaussian_filtered = ndimage.gaussian_filter(noisy_image, sigma=2)
print(f"高斯滤波 (sigma=2)")

# 中值滤波
median_filtered = ndimage.median_filter(noisy_image, size=5)
print(f"中值滤波 (size=5)")

# 最大值滤波
maximum_filtered = ndimage.maximum_filter(noisy_image, size=5)
print(f"最大值滤波 (size=5)")

# 最小值滤波
minimum_filtered = ndimage.minimum_filter(noisy_image, size=5)
print(f"最小值滤波 (size=5)")

# 自定义卷积核
kernel = np.array([[0, -1, 0], [-1, 5, -1], [0, -1, 0]])  # 锐化核
convolved_image = ndimage.convolve(noisy_image, kernel)
print(f"自定义卷积核滤波")

# 计算滤波前后的信噪比
def calculate_snr(original, noisy):
    """计算信噪比"""
    signal = np.var(original)
    noise = np.var(noisy - original)
    return 10 * np.log10(signal / noise) if noise > 0 else float('inf')

snr_noisy = calculate_snr(image, noisy_image)
snr_gaussian = calculate_snr(image, gaussian_filtered)
snr_median = calculate_snr(image, median_filtered)

print(f"\n信噪比比较:")
print(f"噪声图像信噪比: {snr_noisy:.2f} dB")
print(f"高斯滤波后信噪比: {snr_gaussian:.2f} dB")
print(f"中值滤波后信噪比: {snr_median:.2f} dB")

# 边缘检测
sobel_h = ndimage.sobel(image, axis=0)  # 水平边缘
sobel_v = ndimage.sobel(image, axis=1)  # 垂直边缘
sobel_magnitude = np.sqrt(sobel_h**2 + sobel_v**2)  # 边缘强度
print(f"\n边缘检测完成")
print(f"边缘图像的最大强度: {np.max(sobel_magnitude):.4f}")
```

### 11.3 形态学操作

```python
print("形态学操作:")

# 创建一个二值图像
binary_image = image > 0.5

# 膨胀操作
dilated_image = ndimage.binary_dilation(binary_image, iterations=2)
print(f"膨胀操作 (2次迭代)")

# 腐蚀操作
eroded_image = ndimage.binary_erosion(binary_image, iterations=2)
print(f"腐蚀操作 (2次迭代)")

# 开运算 (先腐蚀后膨胀)
opened_image = ndimage.binary_opening(binary_image, iterations=2)
print(f"开运算 (2次迭代)")

# 闭运算 (先膨胀后腐蚀)
closed_image = ndimage.binary_closing(binary_image, iterations=2)
print(f"闭运算 (2次迭代)")

# 计算形态学操作前后的像素变化
print(f"\n形态学操作像素变化:")
print(f"原始二值图像非零像素数: {np.count_nonzero(binary_image)}")
print(f"膨胀后非零像素数: {np.count_nonzero(dilated_image)}")
print(f"腐蚀后非零像素数: {np.count_nonzero(eroded_image)}")
print(f"开运算后非零像素数: {np.count_nonzero(opened_image)}")
print(f"闭运算后非零像素数: {np.count_nonzero(closed_image)}")

# 标记连通区域
labeled_image, num_features = ndimage.label(binary_image)
print(f"\n连通区域分析:")
print(f"连通区域数量: {num_features}")

# 计算每个区域的属性
regions = []
for i in range(1, num_features + 1):
    region_mask = labeled_image == i
    area = np.sum(region_mask)
    center_of_mass = ndimage.center_of_mass(region_mask)
    regions.append((i, area, center_of_mass))

print("前5个区域的属性:")
for i, area, center in regions[:5]:
    print(f"区域 {i}: 面积={area}, 质心=({center[0]:.2f}, {center[1]:.2f})")
```

### 11.4 图像测量和分析

```python
print("图像测量和分析:")

# 创建一个包含多个对象的测试图像
test_image = np.zeros((200, 200))

# 添加几个不同形状和大小的对象
objects = [
    (50, 50, 20),  # 圆形 (中心x, 中心y, 半径)
    (150, 50, 15),
    (100, 100, 25),
    (50, 150, 10),
    (150, 150, 30)
]

for center_x, center_y, radius in objects:
    y, x = np.ogrid[:200, :200]
    mask = (x - center_x)**2 + (y - center_y)**2 <= radius**2
    test_image[mask] = 1

# 标记连通区域
labeled_objects, num_objects = ndimage.label(test_image)
print(f"检测到的对象数量: {num_objects}")

# 计算每个对象的属性
object_properties = []
for i in range(1, num_objects + 1):
    object_mask = labeled_objects == i
    
    # 基本属性
    area = np.sum(object_mask)
    center_of_mass = ndimage.center_of_mass(object_mask)
    
    # 计算对象的方向和长轴短轴
    coords = np.column_stack(np.where(object_mask))
    if len(coords) > 1:
        cov_matrix = np.cov(coords.T)
        eigenvalues, eigenvectors = np.linalg.eig(cov_matrix)
        # 按特征值排序
        idx = eigenvalues.argsort()[::-1]
        eigenvalues = eigenvalues[idx]
        eigenvectors = eigenvectors[:, idx]
        
        # 长轴和短轴长度
        major_axis = 4 * np.sqrt(eigenvalues[0])
        minor_axis = 4 * np.sqrt(eigenvalues[1])
        
        # 方向角（度）
        orientation = np.arctan2(eigenvectors[1, 0], eigenvectors[0, 0]) * 180 / np.pi
    else:
        major_axis = minor_axis = orientation = 0
    
    object_properties.append({
        'id': i,
        'area': area,
        'center': center_of_mass,
        'major_axis': major_axis,
        'minor_axis': minor_axis,
        'orientation': orientation
    })

print("\n对象属性:")
for props in object_properties:
    print(f"对象 {props['id']}:")
    print(f"  面积: {props['area']:.1f} 像素")
    print(f"  质心: ({props['center'][0]:.1f}, {props['center'][1]:.1f})")
    print(f"  长轴: {props['major_axis']:.1f} 像素")
    print(f"  短轴: {props['minor_axis']:.1f} 像素")
    print(f"  方向: {props['orientation']:.1f} 度")

# 计算图像的直方图
hist, bins = np.histogram(test_image, bins=10, range=(0, 1))
print(f"\n图像直方图:")
for i in range(len(hist)):
    print(f"区间 [{bins[i]:.2f}, {bins[i+1]:.2f}): {hist[i]} 像素")

# 计算图像的梯度
grad_x = ndimage.sobel(test_image, axis=0)  # x方向梯度
grad_y = ndimage.sobel(test_image, axis=1)  # y方向梯度
grad_magnitude = np.sqrt(grad_x**2 + grad_y**2)  # 梯度幅值

print(f"\n图像梯度信息:")
print(f"最大梯度幅值: {np.max(grad_magnitude):.4f}")
print(f"平均梯度幅值: {np.mean(grad_magnitude):.4f}")
```

---

## 12. 稀疏矩阵模块 (sparse)

SciPy的稀疏矩阵模块提供了多种稀疏矩阵格式和相应的运算。

### 12.1 稀疏矩阵格式

```python
import numpy as np
from scipy import sparse
import matplotlib.pyplot as plt

print("稀疏矩阵格式:")

# 创建一个密集矩阵并转换为稀疏矩阵
dense_matrix = np.array([
    [1, 0, 0, 2, 0],
    [0, 0, 3, 0, 0],
    [0, 0, 0, 0, 0],
    [4, 0, 0, 5, 0],
    [0, 6, 0, 0, 7]
])

print("原始密集矩阵:")
print(dense_matrix)

# 转换为不同格式的稀疏矩阵
# COO (Coordinate) 格式
coo_matrix = sparse.coo_matrix(dense_matrix)
print(f"\nCOO格式:")
print(f"数据: {coo_matrix.data}")
print(f"行索引: {coo_matrix.row}")
print(f"列索引: {coo_matrix.col}")
print(f"形状: {coo_matrix.shape}")

# CSR (Compressed Sparse Row) 格式
csr_matrix = sparse.csr_matrix(dense_matrix)
print(f"\nCSR格式:")
print(f"数据: {csr_matrix.data}")
print(f"索引指针: {csr_matrix.indptr}")
print(f"列索引: {csr_matrix.indices}")
print(f"形状: {csr_matrix.shape}")

# CSC (Compressed Sparse Column) 格式
csc_matrix = sparse.csc_matrix(dense_matrix)
print(f"\nCSC格式:")
print(f"数据: {csc_matrix.data}")
print(f"索引指针: {csc_matrix.indptr}")
print(f"行索引: {csc_matrix.indices}")
print(f"形状: {csc_matrix.shape}")

# DIA (Diagonal) 格式 - 适用于对角矩阵
diag_matrix = sparse.dia_matrix(dense_matrix)
print(f"\nDIA格式:")
print(f"数据: {diag_matrix.data}")
print(f"偏移量: {diag_matrix.offsets}")
print(f"形状: {diag_matrix.shape}")

# LIL (List of Lists) 格式 - 适用于增量构建
lil_matrix = sparse.lil_matrix(dense_matrix.shape)
lil_matrix[0, [0, 3]] = [1, 2]
lil_matrix[1, 2] = 3
lil_matrix[3, [0, 3]] = [4, 5]
lil_matrix[4, [1, 4]] = [6, 7]
print(f"\nLIL格式:")
print(f"数据: {lil_matrix.data}")
print(f"行: {lil_matrix.rows}")
print(f"形状: {lil_matrix.shape}")

# 比较不同格式的内存使用
print(f"\n内存使用比较:")
print(f"密集矩阵元素数量: {dense_matrix.size}")
print(f"非零元素数量: {sparse.csr_matrix(dense_matrix).nnz}")
print(f"稀疏度: {1 - sparse.csr_matrix(dense_matrix).nnz / dense_matrix.size:.2%}")
```

### 12.2 稀疏矩阵运算

```python
print("稀疏矩阵运算:")

# 创建稀疏矩阵
A = sparse.csr_matrix([
    [1, 0, 0, 2],
    [0, 0, 3, 0],
    [0, 0, 0, 0],
    [4, 0, 0, 5]
])

B = sparse.csr_matrix([
    [0, 1, 0, 0],
    [0, 0, 2, 0],
    [3, 0, 0, 0],
    [0, 0, 0, 4]
])

print("矩阵A:")
print(A.toarray())
print("\n矩阵B:")
print(B.toarray())

# 矩阵加法
C = A + B
print("\n矩阵加法 A + B:")
print(C.toarray())

# 矩阵乘法
D = A.dot(B)
print("\n矩阵乘法 A @ B:")
print(D.toarray())

# 元素级乘法
E = A.multiply(B)
print("\n元素级乘法 A.multiply(B):")
print(E.toarray())

# 矩阵转置
A_transpose = A.T
print("\n矩阵A的转置:")
print(A_transpose.toarray())

# 稀疏矩阵与密集向量的乘法
v = np.array([1, 2, 3, 4])
Av = A.dot(v)
print(f"\n矩阵A与向量v的乘法:")
print(f"v = {v}")
print(f"A @ v = {Av}")

# 计算稀疏矩阵的范数
frobenius_norm = sparse.linalg.norm(A, 'fro')
print(f"\n矩阵A的Frobenius范数: {frobenius_norm:.4f}")

# 计算稀疏矩阵的行列式 (对于小型矩阵)
if A.shape[0] == A.shape[1] and A.shape[0] <= 10:
    det_A = sparse.linalg.det(A.todense())
    print(f"矩阵A的行列式: {det_A:.4f}")

# 稀疏矩阵的逆 (对于小型矩阵)
if A.shape[0] == A.shape[1] and A.shape[0] <= 10:
    try:
        inv_A = sparse.linalg.inv(A.todense())
        print(f"矩阵A的逆:")
        print(inv_A)
    except:
        print("矩阵A不可逆")
```

### 12.3 稀疏矩阵求解线性系统

```python
print("稀疏矩阵求解线性系统:")

# 创建一个大型稀疏矩阵系统
n = 100
# 创建一个三对角矩阵 (常见于微分方程离散化)
diagonal = np.ones(n) * 4
upper = np.ones(n-1) * -1
lower = np.ones(n-1) * -1

# 使用稀疏矩阵格式
A_sparse = sparse.diags([lower, diagonal, upper], [-1, 0, 1], format='csr')
print(f"稀疏矩阵A的形状: {A_sparse.shape}")
print(f"非零元素数量: {A_sparse.nnz}")
print(f"稀疏度: {1 - A_sparse.nnz / (A_sparse.shape[0] * A_sparse.shape[1]):.2%}")

# 创建右侧向量
b = np.ones(n)

# 使用直接求解器
x_direct = sparse.linalg.spsolve(A_sparse, b)
print(f"\n直接求解完成")
print(f"解的前5个元素: {x_direct[:5]}")

# 验证解
residual = A_sparse.dot(x_direct) - b
residual_norm = np.linalg.norm(residual)
print(f"残差的2-范数: {residual_norm:.10f}")

# 使用迭代求解器 - 共轭梯度法
x_cg, info = sparse.linalg.cg(A_sparse, b)
print(f"\n共轭梯度法求解完成")
print(f"迭代信息: {info}")
print(f"解的前5个元素: {x_cg[:5]}")

# 验证解
residual_cg = A_sparse.dot(x_cg) - b
residual_norm_cg = np.linalg.norm(residual_cg)
print(f"残差的2-范数: {residual_norm_cg:.10f}")

# 使用迭代求解器 - 广义最小残差法
x_gmres, info = sparse.linalg.gmres(A_sparse, b)
print(f"\n广义最小残差法求解完成")
print(f"迭代信息: {info}")
print(f"解的前5个元素: {x_gmres[:5]}")

# 验证解
residual_gmres = A_sparse.dot(x_gmres) - b
residual_norm_gmres = np.linalg.norm(residual_gmres)
print(f"残差的2-范数: {residual_norm_gmres:.10f}")

# 比较不同求解器的时间
import time

methods = [
    ("直接求解", lambda: sparse.linalg.spsolve(A_sparse, b)),
    ("共轭梯度法", lambda: sparse.linalg.cg(A_sparse, b)[0]),
    ("广义最小残差法", lambda: sparse.linalg.gmres(A_sparse, b)[0])
]

print(f"\n求解器性能比较:")
for name, solver in methods:
    start_time = time.time()
    x = solver()
    end_time = time.time()
    residual = A_sparse.dot(x) - b
    residual_norm = np.linalg.norm(residual)
    print(f"{name}: 时间={end_time-start_time:.4f}秒, 残差={residual_norm:.10f}")
```

### 12.4 稀疏矩阵的特征值问题

```python
print("稀疏矩阵特征值问题:")

# 创建一个较大的稀疏矩阵
n = 100
np.random.seed(42)
# 创建一个随机稀疏矩阵
A_random = sparse.random(n, n, density=0.1, format='csr')
# 使其对称以保证实数特征值
A_random = A_random + A_random.T

# 使用ARPACK求解几个最大的特征值
print("计算6个最大的特征值:")
eigenvalues_large, eigenvectors_large = sparse.linalg.eigsh(A_random, k=6, which='LM')
print("最大的6个特征值:")
for i, val in enumerate(eigenvalues_large):
    print(f"  λ_{i+1} = {val:.6f}")

# 验证特征值和特征向量
print("\n验证特征值和特征向量:")
for i in range(min(3, len(eigenvalues_large))):
    eigenval = eigenvalues_large[i]
    eigenvec = eigenvectors_large[:, i]
    
    # 验证 A @ v = λ @ v
    left_side = A_random.dot(eigenvec)
    right_side = eigenval * eigenvec
    
    error = np.linalg.norm(left_side - right_side)
    print(f"特征值 {eigenval:.6f} 的验证误差: {error:.10f}")

# 使用ARPACK求解几个最小的特征值
print("\n计算6个最小的特征值:")
eigenvalues_small, eigenvectors_small = sparse.linalg.eigsh(A_random, k=6, which='SM')
print("最小的6个特征值:")
for i, val in enumerate(eigenvalues_small):
    print(f"  λ_{i+1} = {val:.6f}")

# 计算谱条件数
max_eigenval = np.max(eigenvalues_large)
min_eigenval = np.min(eigenvalues_small)
condition_number = max_eigenval / min_eigenval if min_eigenval > 0 else float('inf')
print(f"\n谱条件数: {condition_number:.6f}")

# 使用LOBPCG求解特征值 (需要提供初始猜测)
print("\n使用LOBPCG求解特征值:")
# 创建初始猜测
X0 = np.random.rand(n, 6)

# 使用LOBPCG求解
eigenvalues_lobpcg, eigenvectors_lobpcg = sparse.linalg.lobpcg(A_random, X0)
print("LOBPCG计算的6个特征值:")
for i, val in enumerate(eigenvalues_lobpcg):
    print(f"  λ_{i+1} = {val:.6f}")

# 奇异值分解
print("\n稀疏矩阵的奇异值分解:")
# 创建一个非方阵的稀疏矩阵
m, n = 100, 50
A_rect = sparse.random(m, n, density=0.1, format='csr')

# 计算几个最大的奇异值
k = 5
u, s, vt = sparse.linalg.svds(A_rect, k=k)
print(f"最大的{k}个奇异值:")
for i, val in enumerate(s):
    print(f"  σ_{i+1} = {val:.6f}")
```

---

## 总结

本文档详细介绍了SciPy库的主要功能和使用方法，包括：

### 核心模块
- **线性代数 (linalg)**：矩阵分解、特征值计算、线性方程组求解
- **优化 (optimize)**：函数最小化、约束优化、方程求根、曲线拟合
- **统计 (stats)**：概率分布、统计检验、描述性统计
- **插值 (interpolate)**：一维和二维插值、样条插值、径向基函数插值

### 信号处理与分析
- **信号处理 (signal)**：滤波器设计、信号滤波、频谱分析、卷积
- **傅里叶变换 (fftpack)**：一维和二维FFT、DCT变换、实际信号处理应用

### 数学计算
- **积分 (integrate)**：数值积分、常微分方程求解、边界值问题
- **特殊函数 (special)**：贝塞尔函数、伽马函数、误差函数、椭圆积分

### 空间与图像处理
- **空间算法 (spatial)**：距离计算、凸包、三角剖分、KD树、空间变换
- **图像处理 (ndimage)**：基本图像操作、滤波、形态学操作、图像测量

### 高级数据结构
- **稀疏矩阵 (sparse)**：多种稀疏矩阵格式、稀疏矩阵运算、线性系统求解、特征值问题

### 最佳实践建议

1. **选择合适的模块**：
   - 线性代数运算优先使用`scipy.linalg`而非`numpy.linalg`
   - 大规模数据考虑使用稀疏矩阵格式
   - 信号处理任务使用`scipy.signal`模块

2. **性能优化**：
   - 对于大型矩阵运算，优先使用稀疏矩阵格式
   - 迭代求解器可能比直接求解器更适合大型系统
   - 考虑使用`scipy.sparse.csr_matrix`进行行操作，`scipy.sparse.csc_matrix`进行列操作

3. **数值稳定性**：
   - 注意处理病态矩阵和奇异性问题
   - 对于数值微分和积分，选择合适的方法和步长
   - 使用适当的误差容差和迭代终止条件

4. **实际应用**：
   - SciPy与NumPy、Matplotlib、Pandas等库无缝集成
   - 可以构建复杂的科学计算工作流
   - 适用于科学研究、工程分析和数据科学任务

SciPy是Python科学计算生态系统的核心组件，提供了丰富的算法和工具来处理各种科学计算问题。通过掌握这些功能，用户可以高效地解决从基础数学运算到复杂科学建模的各种挑战。

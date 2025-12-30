w# Python编程教程文档

## 目录
1. [Python基础语法](#1-python基础语法)
2. [控制结构](#2-控制结构)
3. [函数与模块](#3-函数与模块)
4. [数据结构](#4-数据结构)
5. [文件操作与异常处理](#5-文件操作与异常处理)
6. [面向对象编程](#6-面向对象编程)
7. [常用内置函数和方法](#7-常用内置函数和方法)
8. [常用标准库](#8-常用标准库)
9. [实际应用示例](#9-实际应用示例)

---

## 1. Python基础语法

### 1.1 变量和数据类型

```python
# 基本数据类型
# 整数 (int)
age = 25
year = 2024

# 浮点数 (float)
height = 175.5
pi = 3.14159

# 字符串 (str)
name = "张三"
message = '欢迎学习Python!'
multiline = """这是一个
多行字符串"""

# 布尔值 (bool)
is_student = True
is_working = False

# 空值 (NoneType)
data = None

# 查看变量类型
print(type(age))        # <class 'int'>
print(type(height))     # <class 'float'>
print(type(name))       # <class 'str'>
print(type(is_student)) # <class 'bool'>
```

### 1.2 运算符

```python
# 算术运算符
a, b = 10, 3
print(a + b)    # 加法：13
print(a - b)    # 减法：7
print(a * b)    # 乘法：30
print(a / b)    # 除法：3.333...
print(a // b)   # 整除：3
print(a % b)    # 取余：1
print(a ** b)   # 幂运算：1000

# 比较运算符
print(a == b)   # 等于：False
print(a != b)   # 不等于：True
print(a > b)    # 大于：True
print(a < b)    # 小于：False
print(a >= b)   # 大于等于：True
print(a <= b)   # 小于等于：False

# 逻辑运算符
x, y = True, False
print(x and y)  # 与：False
print(x or y)   # 或：True
print(not x)    # 非：False

# 赋值运算符
num = 10
num += 5    # num = num + 5，结果：15
num -= 3    # num = num - 3，结果：12
num *= 2    # num = num * 2，结果：24
num /= 4    # num = num / 4，结果：6.0
```

### 1.3 字符串操作

```python
text = "Python编程很有趣"

# 字符串长度
print(len(text))    # 10

# 字符串切片
print(text[0])      # P (第一个字符)
print(text[-1])     # 趣 (最后一个字符)
print(text[0:6])    # Python (前6个字符)
print(text[6:])     # 编程很有趣 (从第7个字符到末尾)
print(text[::-1])   # 趣有很程编nohtyP (反转字符串)

# 字符串方法
name = "  Hello World  "
print(name.strip())         # 去除首尾空格：Hello World
print(name.lower())         # 转小写：  hello world  
print(name.upper())         # 转大写：  HELLO WORLD  
print(name.replace("World", "Python"))  # 替换：  Hello Python  

# 字符串格式化
name = "小明"
age = 20
# 方法1：f-string (推荐)
message = f"我叫{name}，今年{age}岁"
print(message)

# 方法2：format方法
message = "我叫{}，今年{}岁".format(name, age)
print(message)

# 方法3：% 格式化
message = "我叫%s，今年%d岁" % (name, age)
print(message)
```

---

## 2. 控制结构

### 2.1 条件语句

```python
# if-elif-else 语句
score = 85

if score >= 90:
    grade = "优秀"
elif score >= 80:
    grade = "良好"
elif score >= 70:
    grade = "中等"
elif score >= 60:
    grade = "及格"
else:
    grade = "不及格"

print(f"成绩：{score}，等级：{grade}")

# 三元运算符（条件表达式）
result = "成年" if age >= 18 else "未成年"

# 多条件判断
temperature = 25
weather = "晴天"

if temperature > 30 and weather == "晴天":
    print("天气炎热，注意防晒")
elif temperature < 10 or weather == "雨天":
    print("天气寒冷或下雨，注意保暖")
else:
    print("天气适宜")
```

### 2.2 循环语句

```python
# for 循环
# 遍历数字范围
for i in range(5):
    print(f"第{i+1}次循环")

# 遍历列表
fruits = ["苹果", "香蕉", "橙子"]
for fruit in fruits:
    print(f"我喜欢吃{fruit}")

# 遍历字符串
for char in "Python":
    print(char)

# enumerate() 获取索引和值
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# while 循环
count = 0
while count < 5:
    print(f"计数：{count}")
    count += 1

# 循环控制语句
for i in range(10):
    if i == 3:
        continue    # 跳过当前循环
    if i == 7:
        break       # 跳出循环
    print(i)

# 嵌套循环
for i in range(3):
    for j in range(3):
        print(f"({i}, {j})")
```

---

## 3. 函数与模块

### 3.1 函数定义和调用

```python
# 基本函数定义
def greet(name):
    """问候函数"""
    return f"你好，{name}！"

# 调用函数
message = greet("小红")
print(message)

# 带默认参数的函数
def introduce(name, age=18, city="北京"):
    return f"我叫{name}，今年{age}岁，来自{city}"

print(introduce("小李"))
print(introduce("小王", 25))
print(introduce("小张", 30, "上海"))

# 可变参数
def sum_numbers(*args):
    """计算多个数字的和"""
    total = 0
    for num in args:
        total += num
    return total

print(sum_numbers(1, 2, 3, 4, 5))  # 15

# 关键字参数
def create_profile(**kwargs):
    """创建用户档案"""
    profile = {}
    for key, value in kwargs.items():
        profile[key] = value
    return profile

user = create_profile(name="小明", age=25, job="程序员", city="深圳")
print(user)

# 返回多个值
def get_name_age():
    return "小明", 25

name, age = get_name_age()
print(f"姓名：{name}，年龄：{age}")

# Lambda 函数（匿名函数）
square = lambda x: x ** 2
print(square(5))  # 25

# 常用的高阶函数
numbers = [1, 2, 3, 4, 5]
# map() 对每个元素应用函数
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter() 过滤元素
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(even_numbers)  # [2, 4]

# 装饰器简介
def my_decorator(func):
    def wrapper():
        print("函数执行前")
        func()
        print("函数执行后")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()

# 解包技巧：* 和 ** 的用法
def demo_function(a, b, c, d=10):
    return f"a={a}, b={b}, c={c}, d={d}"

# * 用于序列解包（元组、列表等）
numbers = [1, 2, 3]
result = demo_function(*numbers)  # 等同于 demo_function(1, 2, 3)
print(result)  # a=1, b=2, c=3, d=10

# ** 用于字典解包
params = {"a": 100, "b": 200, "c": 300, "d": 400}
result = demo_function(**params)  # 等同于 demo_function(a=100, b=200, c=300, d=400)
print(result)  # a=100, b=200, c=300, d=400

# 混合使用 * 和 **
args = [1, 2]
kwargs = {"c": 3, "d": 4}
result = demo_function(*args, **kwargs)  # 等同于 demo_function(1, 2, c=3, d=4)
print(result)  # a=1, b=2, c=3, d=4
```

#### 3.1.3 Python解包技巧详解

解包（Unpacking）是Python中一个非常强大的特性，使用`*`和`**`操作符可以将序列和字典"解开"，在函数调用、赋值等场景中非常有用。

##### 序列解包（*操作符）

```python
# === 基本序列解包 ===

# 1. 函数调用中的解包
def calculate(a, b, c):
    return a + b * c

numbers = [2, 3, 4]
result = calculate(*numbers)  # 等同于 calculate(2, 3, 4)
print(f"结果：{result}")  # 结果：14

# 元组解包
coordinates = (10, 20)
def move_to(x, y):
    return f"移动到坐标 ({x}, {y})"

print(move_to(*coordinates))  # 移动到坐标 (10, 20)

# 字符串解包（每个字符作为单独参数）
def spell_word(*letters):
    return "-".join(letters)

word = "PYTHON"
print(spell_word(*word))  # P-Y-T-H-O-N

# 2. 变量赋值中的解包
data = [1, 2, 3, 4, 5]

# 基本解包
a, b, c, d, e = data
print(f"a={a}, b={b}, c={c}, d={d}, e={e}")

# 使用*收集剩余元素
first, *middle, last = data
print(f"第一个：{first}")     # 第一个：1
print(f"中间的：{middle}")    # 中间的：[2, 3, 4]
print(f"最后一个：{last}")    # 最后一个：5

# 忽略某些元素
first, _, _, _, last = data  # 使用_表示不关心的值
print(f"首尾：{first} 和 {last}")

# 嵌套解包
nested_data = [(1, 2), (3, 4), (5, 6)]
for x, y in nested_data:
    print(f"x={x}, y={y}")

# 3. 列表和元组合并
list1 = [1, 2, 3]
list2 = [4, 5, 6]
list3 = [7, 8, 9]

# 使用*解包合并多个列表
combined = [*list1, *list2, *list3]
print(f"合并结果：{combined}")  # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# 在列表中插入元素
new_list = [0, *list1, 10, *list2]
print(f"插入结果：{new_list}")  # [0, 1, 2, 3, 10, 4, 5, 6]

# 4. 函数定义中收集多余参数
def flexible_sum(*numbers):
    """接受任意数量的数字参数"""
    return sum(numbers)

print(flexible_sum(1, 2, 3))           # 6
print(flexible_sum(1, 2, 3, 4, 5))     # 15
print(flexible_sum(*[10, 20, 30]))     # 60

def mixed_args(required, *optional, **keywords):
    """混合参数类型"""
    print(f"必需参数：{required}")
    print(f"可选参数：{optional}")
    print(f"关键字参数：{keywords}")

mixed_args(1, 2, 3, 4, name="张三", age=25)
```

##### 字典解包（**操作符）

```python
# === 字典解包 ===

# 1. 函数调用中的字典解包
def create_user(name, age, city, email):
    return f"用户：{name}，{age}岁，来自{city}，邮箱：{email}"

user_data = {
    "name": "张三",
    "age": 25,
    "city": "北京",
    "email": "zhang@example.com"
}

user_info = create_user(**user_data)
print(user_info)

# 2. 字典合并
base_config = {"host": "localhost", "port": 8000}
user_config = {"port": 9000, "debug": True}  # port会覆盖base_config中的值
ssl_config = {"ssl": True, "ssl_port": 443}

# 使用**解包合并字典
merged_config = {**base_config, **user_config, **ssl_config}
print(f"合并配置：{merged_config}")
# 输出：{'host': 'localhost', 'port': 9000, 'debug': True, 'ssl': True, 'ssl_port': 443}

# 3. 创建字典副本并修改
original = {"a": 1, "b": 2, "c": 3}
modified = {**original, "b": 20, "d": 4}  # 修改b的值，添加d
print(f"原始字典：{original}")
print(f"修改后：{modified}")

# 4. 函数参数的灵活处理
def api_request(url, method="GET", **options):
    """模拟API请求，接受任意额外选项"""
    print(f"请求 {method} {url}")
    for key, value in options.items():
        print(f"  {key}: {value}")

# 使用字典传递参数
request_options = {
    "timeout": 30,
    "headers": {"User-Agent": "MyApp/1.0"},
    "verify_ssl": True
}

api_request("https://api.example.com/users", "POST", **request_options)

# 5. 动态构建函数调用
def process_data(data, operation="sum", **processing_options):
    """数据处理函数"""
    print(f"处理数据：{data}")
    print(f"操作：{operation}")
    print(f"选项：{processing_options}")

# 动态配置
operations = {
    "operation": "average",
    "ignore_zeros": True,
    "round_digits": 2
}

process_data([1, 2, 3, 4, 5], **operations)
```

##### 高级解包技巧

```python
# === 高级解包应用 ===

# 1. 解包在推导式中的应用
def flatten_list(nested_list):
    """展平嵌套列表"""
    return [item for sublist in nested_list for item in sublist]

# 使用解包更简洁地展平
nested = [[1, 2], [3, 4], [5, 6]]
flattened = [*nested[0], *nested[1], *nested[2]]  # 如果知道具体层数
print(f"展平结果：{flattened}")

# 更通用的展平方法
def flatten_with_unpacking(*lists):
    result = []
    for lst in lists:
        result.extend(lst)
    return result

flattened = flatten_with_unpacking(*nested)
print(f"通用展平：{flattened}")

# 2. 交换变量（Python特色）
a, b = 10, 20
print(f"交换前：a={a}, b={b}")

a, b = b, a  # 使用元组解包交换
print(f"交换后：a={a}, b={b}")

# 多变量循环交换
values = [1, 2, 3, 4, 5]
for i in range(len(values) - 1):
    values[i], values[i + 1] = values[i + 1], values[i]
print(f"循环交换：{values}")

# 3. 解包在返回多值时的应用
def get_name_parts(full_name):
    """解析姓名"""
    parts = full_name.split()
    if len(parts) == 2:
        return parts[0], parts[1], None  # 姓，名，中间名
    elif len(parts) == 3:
        return parts[0], parts[2], parts[1]  # 姓，名，中间名
    else:
        return parts[0], None, None

# 使用解包接收返回值
first_name, last_name, middle_name = get_name_parts("张 小 明")
print(f"姓：{first_name}, 名：{last_name}, 中间名：{middle_name}")

# 4. 解包在类定义中的应用
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __repr__(self):
        return f"Point({self.x}, {self.y})"

# 使用解包创建点对象
coordinates = [(0, 0), (1, 2), (3, 4)]
points = [Point(*coord) for coord in coordinates]
print(f"点列表：{points}")

# 5. 解包在装饰器中的应用
def log_calls(func):
    """记录函数调用的装饰器"""
    def wrapper(*args, **kwargs):
        print(f"调用函数 {func.__name__}")
        print(f"  位置参数：{args}")
        print(f"  关键字参数：{kwargs}")
        result = func(*args, **kwargs)
        print(f"  返回值：{result}")
        return result
    return wrapper

@log_calls
def calculate_total(price, tax_rate=0.1, discount=0):
    return price * (1 + tax_rate) - discount

# 使用解包传递参数
purchase = {"price": 100, "tax_rate": 0.08, "discount": 10}
total = calculate_total(**purchase)

# 6. 解包在配置管理中的应用
class DatabaseConfig:
    def __init__(self, **config):
        # 设置默认值
        defaults = {
            'host': 'localhost',
            'port': 5432,
            'database': 'mydb',
            'username': 'user',
            'password': '',
            'timeout': 30
        }
        
        # 合并默认配置和用户配置
        self.config = {**defaults, **config}
    
    def connect_string(self):
        return f"postgresql://{self.config['username']}:{self.config['password']}@{self.config['host']}:{self.config['port']}/{self.config['database']}"

# 使用字典解包初始化配置
db_config = DatabaseConfig(
    **{
        'host': 'db.example.com',
        'database': 'production',
        'username': 'admin',
        'password': 'secret123'
    }
)

print(f"连接字符串：{db_config.connect_string()}")
```

##### 解包的常见误区和最佳实践

```python
# === 常见误区和最佳实践 ===

# 1. 避免过度解包
# 不好的做法
def bad_example():
    data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    a, b, c, d, e, f, g, h, i, j = data  # 太多变量，难以维护

# 更好的做法
def good_example():
    data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    first_three = data[:3]
    last_three = data[-3:]
    middle = data[3:-3]
    return first_three, middle, last_three

# 2. 解包时注意元素数量匹配
def safe_unpack(data):
    """安全的解包示例"""
    try:
        if len(data) >= 2:
            first, *rest, last = data
            return first, rest, last
        elif len(data) == 1:
            return data[0], [], None
        else:
            return None, [], None
    except (TypeError, ValueError) as e:
        print(f"解包错误：{e}")
        return None, [], None

# 测试安全解包
print(safe_unpack([1, 2, 3, 4, 5]))  # (1, [2, 3, 4], 5)
print(safe_unpack([1]))              # (1, [], None)
print(safe_unpack([]))               # (None, [], None)

# 3. 在循环中使用解包
students = [
    ("张三", 85, "计算机"),
    ("李四", 92, "数学"),
    ("王五", 78, "物理")
]

# 清晰的解包
for name, score, major in students:
    print(f"{name}（{major}专业）：{score}分")

# 4. 解包在异常处理中的应用
def divide_numbers(*numbers):
    """除法运算，支持多个数字"""
    if not numbers:
        raise ValueError("至少需要一个数字")
    
    result = numbers[0]
    for num in numbers[1:]:
        if num == 0:
            raise ZeroDivisionError("不能除以零")
        result /= num
    return result

# 使用解包传递参数
try:
    numbers_list = [100, 2, 5]
    result = divide_numbers(*numbers_list)
    print(f"计算结果：{result}")
except (ValueError, ZeroDivisionError) as e:
    print(f"计算错误：{e}")

print("\n=== 解包技巧总结 ===")
print("1. * 用于序列解包（列表、元组、字符串等）")
print("2. ** 用于字典解包")
print("3. 解包可以用于函数调用、赋值、数据合并等场景")
print("4. 注意解包时的元素数量匹配")
print("5. 合理使用解包可以让代码更简洁和Pythonic")
```

### 3.2 模块使用

```python
# 导入整个模块
import math
print(math.pi)      # 3.141592653589793
print(math.sqrt(16)) # 4.0

# 导入特定函数
from math import sin, cos, pi
print(sin(pi/2))    # 1.0

# 给模块起别名
import datetime as dt
now = dt.datetime.now()
print(now)

# 导入自定义模块示例
# 假设有一个名为 utils.py 的文件
# from utils import helper_function

# 查看模块中的所有函数和变量
import math
print(dir(math))
```

---

## 4. 数据结构

### 4.1 列表 (List)

```python
# 创建列表
fruits = ["苹果", "香蕉", "橙子"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]

# 访问元素
print(fruits[0])    # 苹果 (第一个元素)
print(fruits[-1])   # 橙子 (最后一个元素)

# 列表切片
print(numbers[1:4])     # [2, 3, 4]
print(numbers[:3])      # [1, 2, 3]
print(numbers[2:])      # [3, 4, 5]

# 列表方法
fruits.append("葡萄")           # 添加元素到末尾
fruits.insert(1, "草莓")        # 在指定位置插入元素
fruits.remove("香蕉")           # 删除指定元素
popped = fruits.pop()           # 删除并返回最后一个元素
print(fruits)

# 列表操作
list1 = [1, 2, 3]
list2 = [4, 5, 6]
combined = list1 + list2        # 合并列表：[1, 2, 3, 4, 5, 6]
repeated = list1 * 3            # 重复列表：[1, 2, 3, 1, 2, 3, 1, 2, 3]

# 列表推导式
squares = [x**2 for x in range(10)]
even_squares = [x**2 for x in range(10) if x % 2 == 0]
print(squares)      # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
print(even_squares) # [0, 4, 16, 36, 64]

# 常用列表函数
numbers = [3, 1, 4, 1, 5, 9, 2, 6]
print(len(numbers))     # 长度：8
print(max(numbers))     # 最大值：9
print(min(numbers))     # 最小值：1
print(sum(numbers))     # 求和：31
numbers.sort()          # 排序
print(numbers)          # [1, 1, 2, 3, 4, 5, 6, 9]
```

### 4.2 元组 (Tuple)

```python
# 创建元组
coordinates = (3, 5)
colors = ("红", "绿", "蓝")
single_item = (42,)     # 单元素元组需要逗号

# 元组是不可变的
# coordinates[0] = 10   # 这会报错

# 元组解包
x, y = coordinates
print(f"x坐标：{x}，y坐标：{y}")

# 元组作为函数返回值
def get_coordinates():
    return 10, 20

x, y = get_coordinates()

# 命名元组
from collections import namedtuple
Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)
print(p.x, p.y)     # 1 2
```

### 4.3 字典 (Dictionary)

```python
# 创建字典
student = {
    "姓名": "小明",
    "年龄": 20,
    "专业": "计算机科学"
}

# 访问和修改
print(student["姓名"])           # 小明
student["年龄"] = 21            # 修改值
student["学号"] = "2024001"     # 添加新键值对

# 安全访问
print(student.get("电话", "未提供"))    # 如果键不存在，返回默认值

# 字典方法
keys = student.keys()           # 获取所有键
values = student.values()       # 获取所有值
items = student.items()         # 获取所有键值对

# 遍历字典
for key, value in student.items():
    print(f"{key}: {value}")

# 字典推导式
squares_dict = {x: x**2 for x in range(5)}
print(squares_dict)     # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# 嵌套字典
students = {
    "student1": {"姓名": "小明", "成绩": 85},
    "student2": {"姓名": "小红", "成绩": 92}
}
print(students["student1"]["姓名"])  # 小明
```

### 4.4 集合 (Set)

```python
# 创建集合
fruits = {"苹果", "香蕉", "橙子"}
numbers = set([1, 2, 3, 4, 5])

# 集合会自动去重
unique_numbers = set([1, 2, 2, 3, 3, 3])
print(unique_numbers)   # {1, 2, 3}

# 集合操作
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1 & set2)      # 交集：{3, 4}
print(set1 | set2)      # 并集：{1, 2, 3, 4, 5, 6}
print(set1 - set2)      # 差集：{1, 2}
print(set1 ^ set2)      # 对称差集：{1, 2, 5, 6}

# 集合方法
fruits.add("葡萄")          # 添加元素
fruits.remove("香蕉")       # 删除元素
fruits.discard("不存在")    # 安全删除（不会报错）

# 集合推导式
even_squares = {x**2 for x in range(10) if x % 2 == 0}
print(even_squares)     # {0, 4, 16, 36, 64}
```

---

## 5. 文件操作与异常处理

### 5.1 文件操作

```python
# 写入文件
with open("example.txt", "w", encoding="utf-8") as file:
    file.write("这是第一行\n")
    file.write("这是第二行\n")

# 读取文件
with open("example.txt", "r", encoding="utf-8") as file:
    content = file.read()
    print(content)

# 逐行读取
with open("example.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())

# 追加内容
with open("example.txt", "a", encoding="utf-8") as file:
    file.write("这是追加的内容\n")

# 处理CSV文件
import csv

# 写入CSV
data = [
    ["姓名", "年龄", "城市"],
    ["小明", 25, "北京"],
    ["小红", 30, "上海"]
]

with open("students.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerows(data)

# 读取CSV
with open("students.csv", "r", encoding="utf-8") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)

# 处理JSON文件
import json

# 写入JSON
data = {
    "学生": [
        {"姓名": "小明", "年龄": 25},
        {"姓名": "小红", "年龄": 30}
    ]
}

with open("data.json", "w", encoding="utf-8") as file:
    json.dump(data, file, ensure_ascii=False, indent=2)

# 读取JSON
with open("data.json", "r", encoding="utf-8") as file:
    loaded_data = json.load(file)
    print(loaded_data)
```

### 5.2 异常处理

```python
# 基本异常处理
try:
    number = int(input("请输入一个数字："))
    result = 10 / number
    print(f"结果：{result}")
except ValueError:
    print("输入的不是有效数字！")
except ZeroDivisionError:
    print("不能除以零！")
except Exception as e:
    print(f"发生了未知错误：{e}")
finally:
    print("无论是否出错都会执行这里")

# 抛出异常
def check_age(age):
    if age < 0:
        raise ValueError("年龄不能为负数")
    if age > 150:
        raise ValueError("年龄不能超过150岁")
    return age

try:
    age = check_age(-5)
except ValueError as e:
    print(f"年龄验证失败：{e}")

# 自定义异常
class CustomError(Exception):
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)

def validate_score(score):
    if not 0 <= score <= 100:
        raise CustomError("成绩必须在0-100之间")
    return score

try:
    score = validate_score(120)
except CustomError as e:
    print(f"自定义错误：{e}")
```

---

## 6. 面向对象编程

### 6.1 类的定义和使用

面向对象编程（OOP）是一种编程范式，它使用"对象"来设计软件。对象是类的实例，类是对象的模板或蓝图。

#### 6.1.1 基本类定义

```python
# 基本类定义
class Person:
    # 类变量 - 所有实例共享的变量
    species = "人类"
    population = 0  # 统计人口数量
    
    def __init__(self, name, age):
        """
        构造方法：创建对象时自动调用
        用于初始化对象的属性
        """
        # 实例变量 - 每个对象独有的变量
        self.name = name
        self.age = age
        Person.population += 1  # 每创建一个Person对象，人口数量加1
    
    # 实例方法 - 需要通过对象调用，可以访问实例变量和类变量
    def introduce(self):
        """自我介绍方法"""
        return f"我叫{self.name}，今年{self.age}岁"
    
    def have_birthday(self):
        """过生日方法 - 修改实例状态"""
        self.age += 1
        print(f"{self.name}过生日了，现在{self.age}岁")
    
    # 类方法 - 通过类或对象调用，主要操作类变量
    @classmethod
    def get_species(cls):
        """
        类方法的作用：
        1. 访问或修改类变量
        2. 创建类的替代构造器
        3. 不需要创建实例就能调用
        """
        return cls.species
    
    @classmethod
    def get_population(cls):
        """获取当前人口数量"""
        return f"当前人口数量：{cls.population}"
    
    @classmethod
    def create_baby(cls, name):
        """替代构造器 - 创建0岁的婴儿"""
        return cls(name, 0)
    
    # 静态方法 - 不需要访问类或实例变量的独立功能
    @staticmethod
    def is_adult(age):
        """
        静态方法的作用：
        1. 与类相关但不需要访问类或实例数据的功能
        2. 可以通过类或对象调用
        3. 本质上是普通函数，放在类中是为了逻辑组织
        """
        return age >= 18
    
    @staticmethod
    def calculate_age_difference(person1_age, person2_age):
        """计算两个人的年龄差"""
        return abs(person1_age - person2_age)

# 创建对象
person1 = Person("小明", 25)
person2 = Person("小红", 17)

# 调用实例方法
print(person1.introduce())
person1.have_birthday()

# 调用类方法
print(Person.get_species())  # 通过类调用
print(person1.get_species()) # 通过实例调用
print(Person.get_population())

# 使用替代构造器
baby = Person.create_baby("小宝")
print(baby.introduce())

# 调用静态方法
print(Person.is_adult(person2.age))  # 通过类调用
print(person1.is_adult(20))          # 通过实例调用
print(Person.calculate_age_difference(25, 17))

# 展示类变量与实例变量的区别
print(f"person1的species: {person1.species}")
print(f"person2的species: {person2.species}")
Person.species = "智人"  # 修改类变量
print(f"修改后person1的species: {person1.species}")
print(f"修改后person2的species: {person2.species}")
```

#### 6.1.2 方法类型详解

**实例方法（Instance Methods）**
- **作用**：操作对象的实例变量，实现对象的行为
- **使用场景**：需要访问或修改对象状态时
- **特点**：第一个参数是`self`，指向当前对象

**类方法（Class Methods）**
- **作用**：操作类变量，提供替代的构造方式
- **使用场景**：
  - 需要访问或修改类变量时
  - 创建对象的替代构造器
  - 不需要实例就能调用的类级别操作
- **特点**：使用`@classmethod`装饰器，第一个参数是`cls`，指向类本身

**静态方法（Static Methods）**
- **作用**：提供与类相关但不需要访问类或实例数据的功能
- **使用场景**：
  - 逻辑上属于类，但不需要访问类或实例变量
  - 工具函数，放在类中便于组织
- **特点**：使用`@staticmethod`装饰器，不需要特殊的第一个参数

### 6.2 继承

继承是面向对象编程的核心概念之一，允许一个类（子类）获得另一个类（父类）的属性和方法。

#### 6.2.1 继承的作用和优势

**继承的主要作用：**
1. **代码重用**：子类自动获得父类的所有方法和属性
2. **扩展功能**：在父类基础上添加新功能
3. **多态性**：同一接口可以有不同的实现
4. **层次结构**：建立类之间的层次关系

**使用场景：**
- 当多个类有共同特征时，可以提取公共部分作为父类
- 需要在现有类基础上扩展功能时
- 实现"是一个"（is-a）关系时

```python
# 父类（基类）
class Animal:
    """动物基类 - 定义所有动物的共同特征"""
    
    def __init__(self, name, species, age=0):
        self.name = name
        self.species = species
        self.age = age
        self.is_alive = True
    
    def make_sound(self):
        """所有动物都会发声，但具体声音由子类实现"""
        return "某种动物的叫声"
    
    def eat(self):
        """共同行为：吃东西"""
        return f"{self.name}正在吃东西"
    
    def sleep(self):
        """共同行为：睡觉"""
        return f"{self.name}正在睡觉"
    
    def info(self):
        """获取动物信息"""
        return f"这是一只{self.age}岁的{self.species}，名字叫{self.name}"
    
    def grow_up(self):
        """年龄增长"""
        self.age += 1
        return f"{self.name}长大了一岁，现在{self.age}岁"

# 子类继承 - 狗类
class Dog(Animal):
    """狗类 - 继承自Animal类"""
    
    def __init__(self, name, breed, owner=None):
        # 调用父类构造函数，初始化父类属性
        super().__init__(name, "狗")
        # 添加子类特有属性
        self.breed = breed  # 品种
        self.owner = owner  # 主人
        self.loyalty = 100  # 忠诚度
    
    def make_sound(self):
        """重写父类方法 - 方法重写（Override）"""
        return "汪汪！"
    
    def fetch(self):
        """子类特有方法"""
        return f"{self.name}正在捡球"
    
    def wag_tail(self):
        """摇尾巴 - 狗的特有行为"""
        return f"{self.name}开心地摇着尾巴"
    
    def guard(self):
        """看门 - 狗的职责"""
        return f"{self.breed}{self.name}正在看门"

# 子类继承 - 猫类
class Cat(Animal):
    """猫类 - 继承自Animal类"""
    
    def __init__(self, name, color, is_indoor=True):
        super().__init__(name, "猫")
        self.color = color
        self.is_indoor = is_indoor  # 是否室内猫
        self.independence = 80  # 独立性
    
    def make_sound(self):
        """重写父类方法"""
        return "喵喵！"
    
    def climb_tree(self):
        """爬树 - 猫的特有行为"""
        if self.is_indoor:
            return f"{self.name}想爬树，但它是室内猫"
        return f"{self.name}敏捷地爬上了树"
    
    def purr(self):
        """呼噜声 - 猫的特有行为"""
        return f"{self.name}满足地发出呼噜声"
    
    def hunt(self):
        """狩猎本能"""
        return f"{self.color}色的{self.name}展现出狩猎本能"

# 更复杂的继承示例 - 工作犬类
class WorkingDog(Dog):
    """工作犬类 - 继承自Dog类（多层继承）"""
    
    def __init__(self, name, breed, job_type):
        super().__init__(name, breed)
        self.job_type = job_type  # 工作类型
        self.training_level = 0   # 训练等级
    
    def work(self):
        """工作方法"""
        return f"{self.job_type}犬{self.name}正在执行任务"
    
    def train(self):
        """训练方法"""
        self.training_level += 1
        return f"{self.name}完成了训练，等级提升到{self.training_level}"

# 使用继承示例
print("=== 继承示例 ===")

# 创建动物对象
dog = Dog("旺财", "金毛", "小明")
cat = Cat("咪咪", "橘色", True)
police_dog = WorkingDog("阿福", "德国牧羊犬", "警犬")

# 展示继承的方法
print("继承的方法：")
print(dog.info())           # 继承自Animal的方法
print(dog.eat())            # 继承自Animal的方法
print(dog.sleep())          # 继承自Animal的方法

print("\n重写的方法：")
print(dog.make_sound())     # 重写的方法
print(cat.make_sound())     # 重写的方法

print("\n子类特有方法：")
print(dog.fetch())          # Dog类特有方法
print(dog.wag_tail())       # Dog类特有方法
print(cat.climb_tree())     # Cat类特有方法
print(cat.purr())           # Cat类特有方法

print("\n多层继承：")
print(police_dog.info())    # 继承自Animal的方法
print(police_dog.guard())   # 继承自Dog的方法
print(police_dog.work())    # WorkingDog特有方法
print(police_dog.train())   # WorkingDog特有方法

# 多态性演示
print("\n=== 多态性演示 ===")
animals = [dog, cat, police_dog]

for animal in animals:
    print(f"{animal.name}: {animal.make_sound()}")  # 同一方法，不同实现

# isinstance() 检查对象类型
print(f"\ndog是Dog的实例: {isinstance(dog, Dog)}")
print(f"dog是Animal的实例: {isinstance(dog, Animal)}")
print(f"police_dog是Dog的实例: {isinstance(police_dog, Dog)}")
print(f"police_dog是WorkingDog的实例: {isinstance(police_dog, WorkingDog)}")
```

#### 6.2.2 继承的关键概念

**方法重写（Override）**
- **作用**：子类重新定义父类的方法，提供不同的实现
- **使用场景**：当子类需要改变父类方法的行为时

**super()函数**
- **作用**：调用父类的方法，避免重复代码
- **使用场景**：在子类的`__init__`方法中初始化父类属性

**多层继承**
- **作用**：类可以继承自另一个子类，形成继承链
- **注意事项**：继承层次不宜过深，保持代码清晰

**多态性**
- **作用**：同一接口可以有不同的实现，提高代码的灵活性
- **体现**：不同子类重写同一方法，但表现不同行为

### 6.3 特殊方法（魔法方法）

特殊方法（也称为魔法方法或双下方法）是Python中以双下划线开头和结尾的方法，它们为类提供了特殊的功能，让自定义对象可以像内置类型一样使用。

#### 6.3.1 特殊方法的作用和分类

**特殊方法的主要作用：**
1. **对象表示**：控制对象如何显示和表示
2. **运算符重载**：让自定义对象支持+、-、==等运算符
3. **容器行为**：让对象表现得像列表、字典等容器
4. **上下文管理**：支持with语句
5. **迭代器协议**：让对象可以被遍历

**使用场景：**
- 需要让自定义类的对象更像Python内置类型
- 希望对象支持某些运算符操作
- 想要实现特定的协议（如迭代器、上下文管理器）

```python
class Book:
    """书籍类 - 演示各种特殊方法"""
    
    def __init__(self, title, author, pages, price=0):
        """构造方法 - 创建对象时调用"""
        self.title = title
        self.author = author
        self.pages = pages
        self.price = price
        self.current_page = 0
    
    # === 对象表示方法 ===
    def __str__(self):
        """
        字符串表示 - 给用户看的友好格式
        使用场景：print()、str()函数
        """
        return f"《{self.title}》 - {self.author}"
    
    def __repr__(self):
        """
        开发者表示 - 给开发者看的详细格式
        使用场景：调试、交互式环境直接输入对象名
        原则：应该能够通过eval(repr(obj))重新创建对象
        """
        return f"Book('{self.title}', '{self.author}', {self.pages}, {self.price})"
    
    # === 数值和比较方法 ===
    def __len__(self):
        """
        长度方法 - 让对象支持len()函数
        使用场景：当对象有"长度"概念时
        """
        return self.pages
    
    def __eq__(self, other):
        """
        等于比较 - 让对象支持 == 运算符
        使用场景：需要比较两个对象是否相等时
        """
        if isinstance(other, Book):
            return self.title == other.title and self.author == other.author
        return False
    
    def __lt__(self, other):
        """
        小于比较 - 让对象支持 < 运算符
        Python会自动根据__lt__推导其他比较运算符
        """
        if isinstance(other, Book):
            return self.pages < other.pages
        return NotImplemented
    
    def __hash__(self):
        """
        哈希方法 - 让对象可以作为字典键或集合元素
        使用场景：需要将对象放入set或作为dict的key
        注意：如果实现了__eq__，通常也要实现__hash__
        """
        return hash((self.title, self.author))
    
    # === 算术运算方法 ===
    def __add__(self, other):
        """
        加法运算 - 让对象支持 + 运算符
        使用场景：两个对象相加有意义时
        """
        if isinstance(other, Book):
            # 合并两本书，创建一个新的"合集"
            combined_title = f"{self.title}与{other.title}合集"
            combined_pages = self.pages + other.pages
            return Book(combined_title, f"{self.author}&{other.author}", combined_pages)
        return NotImplemented
    
    def __mul__(self, number):
        """
        乘法运算 - 让对象支持 * 运算符
        使用场景：对象与数字相乘有意义时
        """
        if isinstance(number, int) and number > 0:
            # 模拟多本相同的书
            new_title = f"{self.title}（{number}册）"
            return Book(new_title, self.author, self.pages * number, self.price * number)
        return NotImplemented
    
    # === 容器方法 ===
    def __getitem__(self, page_num):
        """
        索引访问 - 让对象支持 obj[key] 操作
        使用场景：对象可以被索引访问时
        """
        if 0 <= page_num < self.pages:
            return f"第{page_num + 1}页的内容"
        raise IndexError("页码超出范围")
    
    def __setitem__(self, page_num, content):
        """
        索引赋值 - 让对象支持 obj[key] = value 操作
        """
        if 0 <= page_num < self.pages:
            print(f"在第{page_num + 1}页写入：{content}")
        else:
            raise IndexError("页码超出范围")
    
    def __contains__(self, text):
        """
        成员测试 - 让对象支持 in 运算符
        使用场景：检查某个元素是否在对象中
        """
        # 简化示例：检查文本是否在标题中
        return text in self.title
    
    # === 迭代器方法 ===
    def __iter__(self):
        """
        迭代器协议 - 让对象可以被for循环遍历
        使用场景：对象的内容可以被逐一访问时
        """
        self.current_page = 0
        return self
    
    def __next__(self):
        """
        迭代器协议 - 返回下一个元素
        """
        if self.current_page < self.pages:
            self.current_page += 1
            return f"第{self.current_page}页"
        raise StopIteration
    
    # === 上下文管理方法 ===
    def __enter__(self):
        """
        上下文管理器协议 - 进入with语句时调用
        使用场景：需要资源管理时（如文件操作、数据库连接）
        """
        print(f"开始阅读《{self.title}》")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """
        上下文管理器协议 - 退出with语句时调用
        参数说明：
        - exc_type: 异常类型
        - exc_val: 异常值
        - exc_tb: 异常跟踪信息
        """
        print(f"结束阅读《{self.title}》")
        return False  # 不抑制异常
    
    # === 调用方法 ===
    def __call__(self, page_num):
        """
        调用方法 - 让对象可以像函数一样被调用
        使用场景：对象具有主要的操作时
        """
        return self.__getitem__(page_num)

# === 特殊方法使用示例 ===
print("=== 特殊方法演示 ===")

# 创建书籍对象
book1 = Book("Python编程", "张三", 300, 50)
book2 = Book("数据结构", "李四", 250, 45)
book3 = Book("Python编程", "张三", 350, 55)  # 同名但页数不同

# 对象表示
print("对象表示：")
print(f"str(book1): {str(book1)}")
print(f"repr(book1): {repr(book1)}")

# 长度和比较
print(f"\nlen(book1): {len(book1)}")
print(f"book1 == book3: {book1 == book3}")  # True（标题和作者相同）
print(f"book1 < book2: {book1 < book2}")   # False（300 > 250）
print(f"book2 < book1: {book2 < book1}")   # True（250 < 300）

# 算术运算
combined_book = book1 + book2
print(f"\n合并后的书: {combined_book}")
print(f"合并后页数: {len(combined_book)}")

multiple_books = book1 * 3
print(f"3倍书籍: {multiple_books}")

# 容器操作
print(f"\nbook1[0]: {book1[0]}")
book1[0] = "新的内容"
print(f"'Python' in book1: {'Python' in book1}")

# 哈希和集合
book_set = {book1, book2, book3}
print(f"\n书籍集合大小: {len(book_set)}")  # book1和book3相等，所以只有2本

# 迭代器
print("\n迭代前3页：")
page_count = 0
for page in book1:
    print(page)
    page_count += 1
    if page_count >= 3:  # 只显示前3页
        break

# 上下文管理器
print("\n使用with语句：")
with book1 as b:
    print(f"正在阅读: {b[0]}")

# 对象调用
print(f"\n直接调用book1(1): {book1(1)}")
```

#### 6.3.2 常用特殊方法总结

**对象表示类：**
- `__str__()`: 用户友好的字符串表示
- `__repr__()`: 开发者友好的详细表示
- `__format__()`: 自定义格式化

**数值运算类：**
- `__add__()`, `__sub__()`, `__mul__()`, `__div__()`: 算术运算
- `__eq__()`, `__lt__()`, `__gt__()`: 比较运算
- `__hash__()`: 哈希值计算

**容器类：**
- `__len__()`: 长度
- `__getitem__()`, `__setitem__()`: 索引访问
- `__contains__()`: 成员测试（in运算符）
- `__iter__()`, `__next__()`: 迭代器协议

**特殊用途：**
- `__call__()`: 让对象可调用
- `__enter__()`, `__exit__()`: 上下文管理器
- `__new__()`: 控制对象创建过程

**使用建议：**
1. 根据类的语义选择合适的特殊方法
2. 实现了`__eq__`通常也要实现`__hash__`
3. 比较方法中建议使用`isinstance`检查类型
4. 特殊方法应该返回适当的类型或`NotImplemented`

#### 6.3.3 下划线方法的含义和用途

在Python中，以下划线开头的方法和属性具有特殊的含义，它们遵循一定的命名约定。这些约定不仅帮助开发者理解代码的意图，还具有实际的功能意义。

**单下划线前缀 `_xxx`：**
- **含义**：表示这是一个受保护的成员（protected），不应该在类外部直接访问
- **用途**：向其他开发者表明该成员是内部实现细节，不建议直接使用
- **注意**：这只是约定，Python解释器不会阻止外部访问

**双下划线前缀 `__xxx`：**
- **含义**：表示这是一个私有成员（private），会触发名称改写（name mangling）
- **用途**：防止子类意外覆盖父类的属性或方法
- **名称改写规则**：`__xxx` 会被改写为 `_类名__xxx`

**双下划线前后缀 `__xxx__`：**
- **含义**：特殊方法（魔法方法），由Python解释器调用
- **用途**：实现对象的特殊行为，如运算符重载、对象表示等
- **注意**：通常不需要手动调用，而是在特定情况下由解释器自动调用

```python
class Example:
    def __init__(self):
        self.public = "公共属性"           # 公共属性
        self._protected = "受保护属性"     # 受保护属性
        self.__private = "私有属性"       # 私有属性
    
    def public_method(self):
        """公共方法"""
        return "这是公共方法"
    
    def _protected_method(self):
        """受保护方法"""
        return "这是受保护方法"
    
    def __private_method(self):
        """私有方法"""
        return "这是私有方法"
    
    def __special__(self):
        """特殊方法"""
        return "这是特殊方法"

# 使用示例
obj = Example()

# 公共属性和方法可以直接访问
print(obj.public)              # 公共属性
print(obj.public_method())     # 这是公共方法

# 受保护属性和方法（约定上不建议直接访问，但可以访问）
print(obj._protected)          # 受保护属性
print(obj._protected_method()) # 这是受保护方法

# 私有属性和方法（名称改写）
# print(obj.__private)  # 这会报错：AttributeError
# print(obj.__private_method())  # 这也会报错：AttributeError

# 但可以通过名称改写访问
print(obj._Example__private)           # 私有属性
print(obj._Example__private_method())  # 这是私有方法

# 特殊方法通常由解释器调用
print(obj.__special__())       # 这是特殊方法
```

**常见的下划线方法示例：**

```python
class Vector:
    """向量类 - 演示多种下划线方法的使用"""
    
    def __init__(self, x, y):
        """构造方法"""
        self.x = x
        self.y = y
        self._name = f"Vector({x}, {y})"  # 受保护属性
        self.__id = id(self)              # 私有属性
    
    def __str__(self):
        """字符串表示，用于print()等"""
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self):
        """开发者表示，用于调试"""
        return f"Vector(x={self.x}, y={self.y})"
    
    def __add__(self, other):
        """加法运算符重载"""
        if isinstance(other, Vector):
            return Vector(self.x + other.x, self.y + other.y)
        return NotImplemented
    
    def __eq__(self, other):
        """等于运算符重载"""
        if isinstance(other, Vector):
            return self.x == other.x and self.y == other.y
        return False
    
    def __len__(self):
        """长度方法，支持len()函数"""
        return 2  # 向量有两个分量
    
    def __getitem__(self, index):
        """索引访问，支持obj[key]操作"""
        if index == 0:
            return self.x
        elif index == 1:
            return self.y
        else:
            raise IndexError("向量只有两个分量")
    
    def __setitem__(self, index, value):
        """索引赋值，支持obj[key] = value操作"""
        if index == 0:
            self.x = value
        elif index == 1:
            self.y = value
        else:
            raise IndexError("向量只有两个分量")
    
    def _get_name(self):
        """受保护方法 - 获取向量名称"""
        return self._name
    
    def __get_id(self):
        """私有方法 - 获取对象ID"""
        return self.__id
    
    def get_info(self):
        """公共方法 - 获取向量信息"""
        # 在类内部可以访问私有方法
        return f"名称: {self._name}, ID: {self.__get_id()}"

# 使用示例
v1 = Vector(3, 4)
v2 = Vector(1, 2)

# 对象表示
print(str(v1))    # Vector(3, 4)
print(repr(v1))   # Vector(x=3, y=4)

# 运算符重载
v3 = v1 + v2
print(v3)         # Vector(4, 6)

print(v1 == v2)   # False
print(v1 == Vector(3, 4))  # True

# 长度和索引
print(len(v1))    # 2
print(v1[0])      # 3
print(v1[1])      # 4

# 索引赋值
v1[0] = 10
print(v1)         # Vector(10, 4)

# 访问受保护和私有成员
print(v1._get_name())  # Vector(10, 4)
print(v1.get_info())   # 名称: Vector(10, 4), ID: [对象ID]

# 通过名称改写访问私有成员
print(v1._Vector__id)  # [对象ID]
```

**使用建议：**
1. **合理使用命名约定**：使用单下划线表示受保护成员，双下划线表示私有成员
2. **避免过度使用双下划线**：除非确实需要防止名称冲突，否则优先使用单下划线
3. **正确实现特殊方法**：特殊方法应该遵循Python的约定，返回适当的类型
4. **不要手动调用特殊方法**：应该使用对应的内置函数或语法（如`len(obj)`而不是`obj.__len__()`）
5. **理解名称改写机制**：双下划线前缀会触发名称改写，但这不是绝对的私有机制
### 6.4 属性装饰器

属性装饰器（Property）是Python提供的一种机制，允许我们将方法调用转换为属性访问，让类的使用更加直观和安全。

#### 6.4.1 属性装饰器的作用和优势

**属性装饰器的主要作用：**
1. **数据封装**：隐藏内部实现细节，提供受控的属性访问
2. **数据验证**：在设置属性值时进行有效性检查
3. **计算属性**：动态计算属性值，无需存储
4. **向后兼容**：可以将简单属性升级为复杂属性而不改变接口
5. **只读属性**：创建只读的计算属性

**使用场景：**
- 需要在属性访问时进行验证或计算
- 需要将复杂的计算封装成简单的属性访问
- 需要控制属性的读取和修改权限
- 需要在属性变化时执行额外操作

```python
import math
from datetime import datetime

class Circle:
    """圆形类 - 演示属性装饰器的各种用法"""
    
    def __init__(self, radius):
        # 使用属性设置器进行初始化，确保数据有效性
        self.radius = radius
        self._creation_time = datetime.now()
    
    @property
    def radius(self):
        """
        半径属性的getter方法
        作用：控制如何读取半径值
        """
        return self._radius
    
    @radius.setter
    def radius(self, value):
        """
        半径属性的setter方法
        作用：在设置半径时进行数据验证
        使用场景：确保半径为正数，防止无效数据
        """
        if not isinstance(value, (int, float)):
            raise TypeError("半径必须是数字")
        if value <= 0:
            raise ValueError("半径必须大于0")
        
        self._radius = float(value)
        print(f"半径已设置为: {self._radius}")
    
    @radius.deleter
    def radius(self):
        """
        半径属性的deleter方法
        作用：控制属性删除行为
        使用场景：清理资源或记录删除操作
        """
        print(f"正在删除半径值: {self._radius}")
        del self._radius
    
    @property
    def area(self):
        """
        面积属性 - 只读计算属性
        作用：根据半径动态计算面积，无需存储
        优势：总是返回最新的计算结果，节省内存
        """
        return math.pi * self._radius ** 2
    
    @property
    def circumference(self):
        """周长属性 - 只读计算属性"""
        return 2 * math.pi * self._radius
    
    @property
    def diameter(self):
        """直径属性 - 只读计算属性"""
        return 2 * self._radius
    
    @property
    def creation_time(self):
        """
        创建时间属性 - 只读属性
        作用：提供对象创建时间，但不允许修改
        """
        return self._creation_time
    
    @property
    def age_seconds(self):
        """对象存在时长（秒）- 动态计算属性"""
        return (datetime.now() - self._creation_time).total_seconds()


class Temperature:
    """温度类 - 演示更复杂的属性装饰器用法"""
    
    def __init__(self, celsius=0):
        self.celsius = celsius
    
    @property
    def celsius(self):
        """摄氏温度"""
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        """设置摄氏温度，同时验证范围"""
        if not isinstance(value, (int, float)):
            raise TypeError("温度必须是数字")
        if value < -273.15:
            raise ValueError("温度不能低于绝对零度(-273.15°C)")
        
        self._celsius = float(value)
    
    @property
    def fahrenheit(self):
        """
        华氏温度 - 双向转换属性
        作用：可以通过华氏温度来读取和设置摄氏温度
        """
        return self._celsius * 9/5 + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        """通过华氏温度设置摄氏温度"""
        if not isinstance(value, (int, float)):
            raise TypeError("温度必须是数字")
        
        celsius_value = (value - 32) * 5/9
        if celsius_value < -273.15:
            raise ValueError("温度不能低于绝对零度")
        
        self._celsius = celsius_value
    
    @property
    def kelvin(self):
        """开尔文温度"""
        return self._celsius + 273.15
    
    @kelvin.setter
    def kelvin(self, value):
        """通过开尔文温度设置摄氏温度"""
        if not isinstance(value, (int, float)):
            raise TypeError("温度必须是数字")
        if value < 0:
            raise ValueError("开尔文温度不能为负数")
        
        self._celsius = value - 273.15
    
    @property
    def state(self):
        """
        水的状态 - 基于温度的只读属性
        作用：根据当前温度判断水的物理状态
        """
        if self._celsius < 0:
            return "固态（冰）"
        elif self._celsius < 100:
            return "液态（水）"
        else:
            return "气态（水蒸气）"


class BankAccount:
    """银行账户类 - 演示属性装饰器在实际业务中的应用"""
    
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance
        self._transaction_history = []
    
    @property
    def balance(self):
        """账户余额"""
        return self._balance
    
    @balance.setter
    def balance(self, amount):
        """
        设置账户余额
        作用：确保余额不为负数，记录变化
        """
        if not isinstance(amount, (int, float)):
            raise TypeError("余额必须是数字")
        if amount < 0:
            raise ValueError("余额不能为负数")
        
        old_balance = getattr(self, '_balance', 0)
        self._balance = float(amount)
        
        # 记录交易历史
        if old_balance != amount:
            change = amount - old_balance
            self._transaction_history.append({
                'time': datetime.now(),
                'change': change,
                'new_balance': amount
            })
    
    @property
    def transaction_count(self):
        """交易次数 - 只读属性"""
        return len(self._transaction_history)
    
    @property
    def last_transaction(self):
        """最后一次交易 - 只读属性"""
        if self._transaction_history:
            return self._transaction_history[-1]
        return None
    
    @property
    def account_status(self):
        """账户状态 - 基于余额的计算属性"""
        if self._balance == 0:
            return "零余额"
        elif self._balance < 1000:
            return "低余额"
        elif self._balance < 10000:
            return "正常"
        else:
            return "高余额"


# === 属性装饰器使用示例 ===
print("=== 属性装饰器演示 ===")

# Circle类示例
print("1. Circle类示例：")
circle = Circle(5)
print(f"半径：{circle.radius}")
print(f"面积：{circle.area:.2f}")
print(f"周长：{circle.circumference:.2f}")
print(f"直径：{circle.diameter}")

# 修改半径，观察计算属性的变化
circle.radius = 10
print(f"新面积：{circle.area:.2f}")

# 尝试设置无效值
try:
    circle.radius = -5
except ValueError as e:
    print(f"错误：{e}")

print()

# Temperature类示例
print("2. Temperature类示例：")
temp = Temperature(25)
print(f"摄氏温度：{temp.celsius}°C")
print(f"华氏温度：{temp.fahrenheit:.1f}°F")
print(f"开尔文温度：{temp.kelvin:.1f}K")
print(f"水的状态：{temp.state}")

# 通过华氏温度设置
temp.fahrenheit = 100
print(f"设置华氏温度100°F后，摄氏温度：{temp.celsius:.1f}°C")

# 通过开尔文温度设置
temp.kelvin = 273.15
print(f"设置开尔文温度273.15K后，摄氏温度：{temp.celsius}°C")
print(f"当前水的状态：{temp.state}")

print()

# BankAccount类示例
print("3. BankAccount类示例：")
account = BankAccount("12345", 1000)
print(f"初始余额：{account.balance}")
print(f"账户状态：{account.account_status}")

account.balance = 500
print(f"余额变更后：{account.balance}")
print(f"交易次数：{account.transaction_count}")
print(f"最后交易：{account.last_transaction}")
print(f"账户状态：{account.account_status}")
```

#### 6.4.2 属性装饰器的关键概念

**@property装饰器**
- **作用**：将方法转换为属性，提供getter功能
- **使用场景**：创建只读属性或计算属性

**@attribute.setter装饰器**
- **作用**：为属性提供setter功能，控制属性设置
- **使用场景**：需要验证数据或在属性变化时执行操作

**@attribute.deleter装饰器**
- **作用**：为属性提供deleter功能，控制属性删除
- **使用场景**：需要在属性删除时清理资源

**只读属性**
- **实现**：只定义getter，不定义setter
- **用途**：提供计算属性或不可修改的属性

**双向转换属性**
- **实现**：同时定义getter和setter，在setter中转换值
- **用途**：提供不同单位或格式的属性访问

**使用建议：**
1. 优先使用简单属性，只在需要时使用属性装饰器
2. 属性名应该使用下划线前缀（如`_radius`）来表示私有
3. 在setter中进行充分的数据验证
4. 计算属性应该是无副作用的
5. 属性操作应该相对快速，避免耗时操作

---

## 7. 常用内置函数和方法

### 7.1 数学和数值函数

```python
import math

# 基本数学函数
print(abs(-10))         # 绝对值：10
print(round(3.14159, 2)) # 四舍五入：3.14
print(pow(2, 3))        # 幂运算：8
print(divmod(17, 5))    # 除法和取余：(3, 2)

# math模块函数
print(math.ceil(4.2))   # 向上取整：5
print(math.floor(4.8))  # 向下取整：4
print(math.sqrt(16))    # 平方根：4.0
print(math.factorial(5)) # 阶乘：120

# 三角函数
print(math.sin(math.pi/2))  # 正弦：1.0
print(math.cos(0))          # 余弦：1.0
print(math.tan(math.pi/4))  # 正切：1.0

# 对数函数
print(math.log(10))         # 自然对数
print(math.log10(100))      # 以10为底的对数：2.0
print(math.log2(8))         # 以2为底的对数：3.0
```

### 7.2 序列操作函数

```python
# 创建序列
numbers = list(range(1, 11))        # [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
letters = list("abcdef")            # ['a', 'b', 'c', 'd', 'e', 'f']

# 聚合函数
print(len(numbers))     # 长度：10
print(sum(numbers))     # 求和：55
print(max(numbers))     # 最大值：10
print(min(numbers))     # 最小值：1

# 检查函数
print(any([True, False, False]))    # 任一为真：True
print(all([True, True, False]))     # 全部为真：False

# 排序函数
data = [3, 1, 4, 1, 5, 9, 2, 6]
print(sorted(data))                 # 返回新的排序列表
print(sorted(data, reverse=True))   # 降序排列

# 字符串排序
words = ["banana", "apple", "cherry"]
print(sorted(words))                # 按字母顺序
print(sorted(words, key=len))       # 按长度排序

# enumerate 和 zip
fruits = ["苹果", "香蕉", "橙子"]
prices = [3.5, 2.0, 4.0]

for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

for fruit, price in zip(fruits, prices):
    print(f"{fruit}: {price}元")

# 过滤和映射
numbers = range(10)
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
squared_numbers = list(map(lambda x: x**2, numbers))

print(even_numbers)     # [0, 2, 4, 6, 8]
print(squared_numbers)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

### 7.3 字符串处理函数

```python
text = "Python编程很有趣"

# 字符串检查方法
print(text.startswith("Python"))   # True
print(text.endswith("趣"))          # True
print("编程" in text)               # True

# 字符串查找
print(text.find("编程"))            # 返回位置：6
print(text.count("很"))             # 计算出现次数：1

# 字符串分割和连接
sentence = "apple,banana,orange"
fruits = sentence.split(",")        # ['apple', 'banana', 'orange']
joined = " | ".join(fruits)         # "apple | banana | orange"

# 字符串格式化
name = "小明"
age = 25
score = 95.678

# 不同格式化方法
print(f"姓名：{name}，年龄：{age}，成绩：{score:.2f}")
print("姓名：{}，年龄：{}，成绩：{:.2f}".format(name, age, score))
print("姓名：%s，年龄：%d，成绩：%.2f" % (name, age, score))

# 字符串转换
text = "Hello World"
print(text.upper())         # HELLO WORLD
print(text.lower())         # hello world
print(text.title())         # Hello World
print(text.swapcase())      # hELLO wORLD
```

---

## 8. 常用标准库

### 8.1 时间和日期处理

```python
import datetime
import time

# 获取当前时间
now = datetime.datetime.now()
today = datetime.date.today()

print(f"当前日期时间：{now}")
print(f"今天日期：{today}")

# 时间格式化
formatted_time = now.strftime("%Y年%m月%d日 %H:%M:%S")
print(f"格式化时间：{formatted_time}")

# 时间计算
future_date = today + datetime.timedelta(days=30)
print(f"30天后：{future_date}")

past_time = now - datetime.timedelta(hours=2, minutes=30)
print(f"2.5小时前：{past_time}")

# 时间戳
timestamp = time.time()
print(f"当前时间戳：{timestamp}")

# 程序执行时间测量
start_time = time.time()
time.sleep(1)  # 模拟耗时操作
end_time = time.time()
print(f"执行时间：{end_time - start_time:.2f}秒")
```

### 8.2 随机数生成

```python
import random

# 基本随机数
print(random.random())          # 0-1之间的随机浮点数
print(random.randint(1, 10))    # 1-10之间的随机整数
print(random.uniform(1.0, 10.0)) # 1.0-10.0之间的随机浮点数

# 从序列中随机选择
colors = ["红", "绿", "蓝", "黄", "紫"]
print(random.choice(colors))            # 随机选择一个
print(random.sample(colors, 3))         # 随机选择3个（不重复）

# 打乱列表
numbers = list(range(1, 11))
random.shuffle(numbers)
print(f"打乱后的列表：{numbers}")

# 设置随机种子（确保可重现的结果）
random.seed(42)
print(random.randint(1, 100))   # 总是返回相同的值

# 生成随机密码
import string

def generate_password(length=8):
    characters = string.ascii_letters + string.digits + "!@#$%^&*"
    return ''.join(random.choice(characters) for _ in range(length))

print(f"随机密码：{generate_password(12)}")
```

### 8.3 正则表达式

```python
import re

# 基本匹配
text = "我的电话号码是138-1234-5678，邮箱是example@email.com"

# 查找手机号
phone_pattern = r'\d{3}-\d{4}-\d{4}'
phone_match = re.search(phone_pattern, text)
if phone_match:
    print(f"找到手机号：{phone_match.group()}")

# 查找邮箱
email_pattern = r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
email_match = re.search(email_pattern, text)
if email_match:
    print(f"找到邮箱：{email_match.group()}")

# 替换文本
cleaned_text = re.sub(r'\d{3}-\d{4}-\d{4}', '[手机号已隐藏]', text)
print(f"清理后：{cleaned_text}")

# 分割字符串
data = "苹果,香蕉;橙子 葡萄"
fruits = re.split(r'[,;\s]+', data)
print(f"分割结果：{fruits}")

# 验证函数
def validate_email(email):
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return bool(re.match(pattern, email))

def validate_phone(phone):
    pattern = r'^\d{3}-\d{4}-\d{4}$'
    return bool(re.match(pattern, phone))

print(validate_email("test@example.com"))   # True
print(validate_phone("138-1234-5678"))     # True
```

### 8.4 操作系统接口

```python
import os
import shutil
from pathlib import Path

# 文件和目录操作
print(f"当前工作目录：{os.getcwd()}")
print(f"用户主目录：{os.path.expanduser('~')}")

# 路径操作
file_path = "data/example.txt"
print(f"目录名：{os.path.dirname(file_path)}")
print(f"文件名：{os.path.basename(file_path)}")
print(f"文件扩展名：{os.path.splitext(file_path)[1]}")

# 检查文件/目录是否存在
if os.path.exists("example.txt"):
    print("文件存在")
    print(f"文件大小：{os.path.getsize('example.txt')} 字节")

# 列出目录内容
for item in os.listdir("."):
    if os.path.isfile(item):
        print(f"文件：{item}")
    elif os.path.isdir(item):
        print(f"目录：{item}")

# 使用pathlib（推荐的现代方法）
current_dir = Path(".")
for item in current_dir.iterdir():
    if item.is_file():
        print(f"文件：{item.name}，大小：{item.stat().st_size}")
    elif item.is_dir():
        print(f"目录：{item.name}")

# 环境变量
print(f"PATH环境变量：{os.environ.get('PATH', '未设置')}")

# 执行系统命令（谨慎使用）
# result = os.system("echo Hello World")
```

### 8.5 网络请求

```python
# 注意：requests库需要单独安装：pip install requests
# 这里展示urllib的用法（标准库）

import urllib.request
import urllib.parse
import json

# GET请求示例
def fetch_data(url):
    try:
        with urllib.request.urlopen(url) as response:
            data = response.read().decode('utf-8')
            return data
    except Exception as e:
        print(f"请求失败：{e}")
        return None

# 如果有可用的API，可以这样使用：
# data = fetch_data("https://api.example.com/data")

# URL编码
params = urllib.parse.urlencode({'查询': 'Python编程', '页面': 1})
print(f"编码后的参数：{params}")

# 解析URL
from urllib.parse import urlparse
url = "https://www.example.com/path?param=value"
parsed = urlparse(url)
print(f"协议：{parsed.scheme}")
print(f"域名：{parsed.netloc}")
print(f"路径：{parsed.path}")
print(f"参数：{parsed.query}")
```

---

## 9. 实际应用示例

### 9.1 文件管理工具

```python
import os
import shutil
from pathlib import Path
from datetime import datetime

class FileManager:
    def __init__(self, base_path="."):
        self.base_path = Path(base_path)
    
    def list_files(self, extension=None):
        """列出指定扩展名的文件"""
        files = []
        for file in self.base_path.rglob("*"):
            if file.is_file():
                if extension is None or file.suffix.lower() == extension.lower():
                    files.append(file)
        return files
    
    def organize_by_extension(self, target_dir="organized"):
        """按文件扩展名组织文件"""
        target_path = self.base_path / target_dir
        target_path.mkdir(exist_ok=True)
        
        for file in self.base_path.iterdir():
            if file.is_file():
                ext = file.suffix[1:] if file.suffix else "no_extension"
                ext_dir = target_path / ext
                ext_dir.mkdir(exist_ok=True)
                
                new_path = ext_dir / file.name
                if not new_path.exists():
                    shutil.move(str(file), str(new_path))
                    print(f"移动文件：{file.name} -> {ext}/{file.name}")
    
    def find_duplicates(self):
        """查找重复文件"""
        import hashlib
        
        file_hashes = {}
        duplicates = []
        
        for file in self.list_files():
            try:
                with open(file, 'rb') as f:
                    file_hash = hashlib.md5(f.read()).hexdigest()
                
                if file_hash in file_hashes:
                    duplicates.append((file, file_hashes[file_hash]))
                else:
                    file_hashes[file_hash] = file
            except Exception as e:
                print(f"无法读取文件 {file}: {e}")
        
        return duplicates
    
    def clean_empty_dirs(self):
        """删除空目录"""
        for dir_path in sorted(self.base_path.rglob("*"), reverse=True):
            if dir_path.is_dir() and not any(dir_path.iterdir()):
                dir_path.rmdir()
                print(f"删除空目录：{dir_path}")

# 使用示例
# fm = FileManager()
# print("Python文件：", fm.list_files(".py"))
# duplicates = fm.find_duplicates()
# if duplicates:
#     print("发现重复文件：")
#     for dup in duplicates:
#         print(f"  {dup[0]} 和 {dup[1]}")
```

### 9.2 数据分析工具

```python
import json
import csv
from collections import Counter, defaultdict
from datetime import datetime

class DataAnalyzer:
    def __init__(self):
        self.data = []
    
    def load_from_csv(self, filename):
        """从CSV文件加载数据"""
        with open(filename, 'r', encoding='utf-8') as file:
            reader = csv.DictReader(file)
            self.data = list(reader)
        print(f"已加载 {len(self.data)} 条记录")
    
    def load_from_json(self, filename):
        """从JSON文件加载数据"""
        with open(filename, 'r', encoding='utf-8') as file:
            self.data = json.load(file)
        print(f"已加载 {len(self.data)} 条记录")
    
    def basic_stats(self, column):
        """计算数值列的基本统计信息"""
        values = []
        for row in self.data:
            try:
                values.append(float(row[column]))
            except (ValueError, KeyError):
                continue
        
        if not values:
            return None
        
        values.sort()
        n = len(values)
        
        stats = {
            '计数': n,
            '最小值': min(values),
            '最大值': max(values),
            '平均值': sum(values) / n,
            '中位数': values[n//2] if n % 2 == 1 else (values[n//2-1] + values[n//2]) / 2
        }
        
        return stats
    
    def frequency_analysis(self, column):
        """频率分析"""
        counter = Counter()
        for row in self.data:
            if column in row:
                counter[row[column]] += 1
        
        return counter.most_common()
    
    def group_by(self, group_column, value_column=None):
        """分组统计"""
        groups = defaultdict(list)
        
        for row in self.data:
            if group_column in row:
                key = row[group_column]
                if value_column and value_column in row:
                    try:
                        groups[key].append(float(row[value_column]))
                    except ValueError:
                        continue
                else:
                    groups[key].append(row)
        
        # 如果提供了值列，计算每组的统计信息
        if value_column:
            result = {}
            for key, values in groups.items():
                if values:
                    result[key] = {
                        '计数': len(values),
                        '总和': sum(values),
                        '平均值': sum(values) / len(values),
                        '最小值': min(values),
                        '最大值': max(values)
                    }
            return result
        
        return dict(groups)
    
    def filter_data(self, conditions):
        """过滤数据"""
        filtered = []
        for row in self.data:
            match = True
            for column, condition in conditions.items():
                if column not in row:
                    match = False
                    break
                
                value = row[column]
                if callable(condition):
                    if not condition(value):
                        match = False
                        break
                elif value != condition:
                    match = False
                    break
            
            if match:
                filtered.append(row)
        
        return filtered
    
    def export_to_csv(self, filename, data=None):
        """导出到CSV文件"""
        if data is None:
            data = self.data
        
        if not data:
            print("没有数据可导出")
            return
        
        with open(filename, 'w', newline='', encoding='utf-8') as file:
            fieldnames = data[0].keys()
            writer = csv.DictWriter(file, fieldnames=fieldnames)
            writer.writeheader()
            writer.writerows(data)
        
        print(f"数据已导出到 {filename}")

# 使用示例
# analyzer = DataAnalyzer()

# 示例数据
sample_data = [
    {"姓名": "张三", "年龄": "25", "城市": "北京", "薪资": "8000"},
    {"姓名": "李四", "年龄": "30", "城市": "上海", "薪资": "12000"},
    {"姓名": "王五", "年龄": "28", "城市": "北京", "薪资": "10000"},
    {"姓名": "赵六", "年龄": "32", "城市": "深圳", "薪资": "15000"},
]

analyzer = DataAnalyzer()
analyzer.data = sample_data

print("年龄统计：", analyzer.basic_stats("年龄"))
print("城市分布：", analyzer.frequency_analysis("城市"))
print("城市薪资统计：", analyzer.group_by("城市", "薪资"))
```

### 9.3 简单的Web爬虫

```python
import urllib.request
import urllib.parse
from html.parser import HTMLParser
import time
import re

class SimpleWebScraper(HTMLParser):
    def __init__(self):
        super().__init__()
        self.links = []
        self.texts = []
        self.current_tag = None
    
    def handle_starttag(self, tag, attrs):
        self.current_tag = tag
        if tag == 'a':
            for attr_name, attr_value in attrs:
                if attr_name == 'href':
                    self.links.append(attr_value)
    
    def handle_data(self, data):
        if self.current_tag in ['title', 'h1', 'h2', 'h3', 'p']:
            cleaned_data = data.strip()
            if cleaned_data:
                self.texts.append(cleaned_data)
    
    def get_page_content(self, url):
        """获取网页内容"""
        try:
            headers = {
                'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
            }
            req = urllib.request.Request(url, headers=headers)
            
            with urllib.request.urlopen(req, timeout=10) as response:
                content = response.read().decode('utf-8', errors='ignore')
                return content
        except Exception as e:
            print(f"获取网页失败：{e}")
            return None
    
    def extract_emails(self, text):
        """提取邮箱地址"""
        email_pattern = r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b'
        return re.findall(email_pattern, text)
    
    def extract_phone_numbers(self, text):
        """提取电话号码"""
        phone_patterns = [
            r'\d{3}-\d{4}-\d{4}',  # 138-1234-5678
            r'\d{3}\s\d{4}\s\d{4}',  # 138 1234 5678
            r'\(\d{3}\)\s\d{4}-\d{4}',  # (138) 1234-5678
        ]
        
        phones = []
        for pattern in phone_patterns:
            phones.extend(re.findall(pattern, text))
        return phones
    
    def scrape_page(self, url):
        """爬取单个页面"""
        print(f"正在爬取：{url}")
        
        content = self.get_page_content(url)
        if not content:
            return None
        
        # 重置解析器状态
        self.links = []
        self.texts = []
        
        # 解析HTML
        self.feed(content)
        
        # 提取信息
        emails = self.extract_emails(content)
        phones = self.extract_phone_numbers(content)
        
        result = {
            'url': url,
            'title': self.texts[0] if self.texts else 'No Title',
            'links': self.links[:10],  # 限制链接数量
            'texts': self.texts[:5],   # 限制文本数量
            'emails': emails,
            'phones': phones,
            'timestamp': time.strftime('%Y-%m-%d %H:%M:%S')
        }
        
        return result
    
    def save_results(self, results, filename='scrape_results.json'):
        """保存爬取结果"""
        import json
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump(results, f, ensure_ascii=False, indent=2)
        print(f"结果已保存到 {filename}")

# 使用示例（注意：实际使用时请遵守网站的robots.txt和使用条款）
# scraper = SimpleWebScraper()
# result = scraper.scrape_page("https://example.com")
# if result:
#     print("页面标题：", result['title'])
#     print("找到的邮箱：", result['emails'])
#     print("找到的电话：", result['phones'])
```

### 9.4 密码生成器和管理工具

```python
import random
import string
import hashlib
import getpass
from datetime import datetime

class PasswordManager:
    def __init__(self):
        self.passwords = {}
    
    def generate_password(self, length=12, include_symbols=True, exclude_ambiguous=True):
        """生成随机密码"""
        # 基本字符集
        lowercase = string.ascii_lowercase
        uppercase = string.ascii_uppercase
        digits = string.digits
        symbols = "!@#$%^&*()_+-=[]{}|;:,.<>?"
        
        # 排除容易混淆的字符
        if exclude_ambiguous:
            ambiguous = "0O1lI"
            lowercase = ''.join(c for c in lowercase if c not in ambiguous)
            uppercase = ''.join(c for c in uppercase if c not in ambiguous)
            digits = ''.join(c for c in digits if c not in ambiguous)
        
        # 构建字符集
        charset = lowercase + uppercase + digits
        if include_symbols:
            charset += symbols
        
        # 确保密码包含各种类型的字符
        password = []
        password.append(random.choice(lowercase))
        password.append(random.choice(uppercase))
        password.append(random.choice(digits))
        if include_symbols:
            password.append(random.choice(symbols))
        
        # 填充剩余长度
        for _ in range(length - len(password)):
            password.append(random.choice(charset))
        
        # 打乱顺序
        random.shuffle(password)
        return ''.join(password)
    
    def check_password_strength(self, password):
        """检查密码强度"""
        score = 0
        feedback = []
        
        # 长度检查
        if len(password) >= 8:
            score += 1
        else:
            feedback.append("密码至少需要8个字符")
        
        if len(password) >= 12:
            score += 1
        
        # 字符类型检查
        has_lower = any(c.islower() for c in password)
        has_upper = any(c.isupper() for c in password)
        has_digit = any(c.isdigit() for c in password)
        has_symbol = any(c in "!@#$%^&*()_+-=[]{}|;:,.<>?" for c in password)
        
        if has_lower:
            score += 1
        else:
            feedback.append("需要包含小写字母")
        
        if has_upper:
            score += 1
        else:
            feedback.append("需要包含大写字母")
        
        if has_digit:
            score += 1
        else:
            feedback.append("需要包含数字")
        
        if has_symbol:
            score += 1
        else:
            feedback.append("建议包含特殊符号")
        
        # 重复字符检查
        if len(set(password)) < len(password) * 0.7:
            feedback.append("避免使用过多重复字符")
        else:
            score += 1
        
        # 强度评级
        if score >= 6:
            strength = "强"
        elif score >= 4:
            strength = "中等"
        else:
            strength = "弱"
        
        return {
            'strength': strength,
            'score': score,
            'max_score': 7,
            'feedback': feedback
        }
    
    def hash_password(self, password, salt=None):
        """密码哈希"""
        if salt is None:
            salt = hashlib.sha256(str(random.random()).encode()).hexdigest()[:16]
        
        # 使用PBKDF2进行多次哈希
        hashed = hashlib.pbkdf2_hmac('sha256', 
                                   password.encode('utf-8'), 
                                   salt.encode('utf-8'), 
                                   100000)
        
        return salt + hashed.hex()
    
    def verify_password(self, password, hashed_password):
        """验证密码"""
        salt = hashed_password[:16]
        stored_hash = hashed_password[16:]
        
        new_hash = hashlib.pbkdf2_hmac('sha256',
                                     password.encode('utf-8'),
                                     salt.encode('utf-8'),
                                     100000).hex()
        
        return new_hash == stored_hash
    
    def add_password(self, service, username, password=None):
        """添加密码记录"""
        if password is None:
            password = self.generate_password()
        
        self.passwords[service] = {
            'username': username,
            'password': self.hash_password(password),
            'created': datetime.now().isoformat(),
            'raw_password': password  # 仅用于演示，实际应用中不应存储明文
        }
        
        return password
    
    def get_password(self, service):
        """获取密码"""
        if service in self.passwords:
            return self.passwords[service]['raw_password']
        return None
    
    def list_services(self):
        """列出所有服务"""
        return list(self.passwords.keys())
    
    def export_passwords(self, filename='passwords.json'):
        """导出密码（仅用于演示）"""
        import json
        export_data = {}
        
        for service, data in self.passwords.items():
            export_data[service] = {
                'username': data['username'],
                'created': data['created']
                # 注意：实际应用中不应导出密码
            }
        
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump(export_data, f, ensure_ascii=False, indent=2)
        
        print(f"密码信息已导出到 {filename}")

# 使用示例
pm = PasswordManager()

# 生成密码
strong_password = pm.generate_password(16, True, True)
print(f"生成的强密码：{strong_password}")

# 检查密码强度
strength_info = pm.check_password_strength(strong_password)
print(f"密码强度：{strength_info['strength']} ({strength_info['score']}/{strength_info['max_score']})")
if strength_info['feedback']:
    print("改进建议：", '; '.join(strength_info['feedback']))

# 添加密码记录
pm.add_password("Gmail", "user@gmail.com")
pm.add_password("GitHub", "developer123", "MyCustomPassword123!")

# 列出服务
print("已保存的服务：", pm.list_services())

# 获取密码
gmail_password = pm.get_password("Gmail")
print(f"Gmail密码：{gmail_password}")
```

---

## 总结

这个Python教程涵盖了Python编程的主要方面：

### 核心概念
- **基础语法**：变量、数据类型、运算符、字符串操作
- **控制结构**：条件语句、循环语句、循环控制
- **函数与模块**：函数定义、参数传递、模块导入、装饰器
- **数据结构**：列表、元组、字典、集合及其操作方法

### 高级特性
- **文件操作**：文本文件、CSV、JSON文件的读写
- **异常处理**：try-except语句、自定义异常
- **面向对象编程**：类的定义、继承、特殊方法、属性装饰器

### 实用工具
- **常用内置函数**：数学函数、序列操作、字符串处理
- **标准库**：时间处理、随机数、正则表达式、系统操作、网络请求

### 实际应用
- **文件管理**：文件组织、重复文件检测、目录清理
- **数据分析**：数据加载、统计分析、分组操作、数据过滤
- **网络爬虫**：HTML解析、信息提取、结果保存
- **密码管理**：密码生成、强度检测、安全存储

### 学习建议
1. **循序渐进**：从基础语法开始，逐步掌握高级特性
2. **多练习**：通过编写小程序来巩固知识
3. **阅读文档**：熟悉Python官方文档和标准库
4. **实际项目**：将所学知识应用到实际项目中
5. **代码规范**：遵循PEP 8编码规范，编写可读性强的代码

Python是一门功能强大且易于学习的编程语言，掌握这些基础知识后，你就可以开始构建自己的Python应用程序了！

# Gymnasium库功能说明文档

## 目录
- [1. 简介](#1-简介)
- [2. 安装](#2-安装)
- [3. 核心概念](#3-核心概念)
- [4. 标准空间类型](#4-标准空间类型)
- [5. 基本使用流程](#5-基本使用流程)
- [6. 常用内置环境](#6-常用内置环境)
- [7. 代码示例](#7-代码示例)
- [8. 自定义环境](#8-自定义环境)
- [9. 高级功能](#9-高级功能)
- [10. 最佳实践](#10-最佳实践)
- [11. 常见问题](#11-常见问题)

## 1. 简介

Gymnasium（原OpenAI Gym）是一个用于开发和比较强化学习算法的工具包。它提供了统一的接口来定义强化学习环境，让研究人员能够专注于算法开发而不是环境实现的细节。

### 主要特点
- **标准化接口**: 提供统一的环境API
- **丰富的环境库**: 包含经典控制、Atari游戏、机器人控制等多种环境
- **易于扩展**: 可以轻松创建自定义环境
- **社区支持**: 活跃的开源社区和丰富的文档

### Gymnasium vs Gym
Gymnasium是OpenAI Gym的维护分支，由Farama Foundation维护。相比原版Gym，Gymnasium提供了：
- 更好的维护和bug修复
- 改进的API设计
- 更稳定的版本管理
- 更好的文档

## 2. 安装

### 基础安装
```bash
pip install gymnasium
```

### 安装特定环境依赖
```bash
# 安装经典控制环境
pip install gymnasium[classic_control]

# 安装所有环境
pip install gymnasium[all]

# 安装Atari环境
pip install gymnasium[atari]

# 安装Box2D环境（如LunarLander）
pip install gymnasium[box2d]

# 安装MuJoCo环境
pip install gymnasium[mujoco]
```

### 验证安装
```python
import gymnasium as gym
print(gym.__version__)
```

## 3. 核心概念

### 3.1 环境 (Environment)
环境是智能体与之交互的系统，定义了问题的状态空间、动作空间和奖励函数。

### 3.2 智能体 (Agent)
智能体是学习和决策的实体，通过观察环境状态来选择动作。

### 3.3 状态/观察 (State/Observation)
- **状态**: 环境的完整描述
- **观察**: 智能体能够感知到的环境信息（可能是部分状态）

### 3.4 动作 (Action)
智能体可以在环境中执行的操作。动作空间可以是：
- **离散动作空间**: 有限的动作选择
- **连续动作空间**: 连续值范围内的动作

### 3.5 奖励 (Reward)
环境对智能体动作的反馈信号，用于指导学习过程。

### 3.6 完成状态 (Done/Terminated/Truncated)
- **Terminated**: 环境自然结束（如游戏结束）
- **Truncated**: 环境被人为截断（如时间限制）

## 4. 标准空间类型

在Gymnasium中，空间（Spaces）用于定义环境观察和动作的有效范围。理解不同的空间类型对于创建和使用强化学习环境至关重要。

### 4.1 Box 空间

Box空间表示n维连续空间，常用于表示连续的观察或动作。它由上下界定义。

```python
import gymnasium as gym
from gymnasium import spaces
import numpy as np

# 创建一个2维连续空间，每个维度范围在-1到1之间
box_space = spaces.Box(low=-1, high=1, shape=(2,))
print(f"Box空间: {box_space}")
print(f"样本: {box_space.sample()}")

# 创建不规则边界的空间
# 定义特征数量
num_features = 3
# 定义每个特征的最低值
low_values = np.array([-1.0, 0.0, -5.0]) # 特征0范围[-1, ...], 特征1范围[0, ...], 特征2范围[-5, ...]
# 定义每个特征的最高值
high_values = np.array([1.0, 10.0, 5.0]) # 特征0范围[..., 1], 特征1范围[..., 10], 特征2范围[..., 5]
# 构建 Box 空间
# data_type 参数是可选的，默认为 np.float32
observation_space = gym.spaces.Box(low=low_values, high=high_values, shape=(num_features,), dtype=np.float32)

print("状态空间:", observation_space)
print("最低值:", observation_space.low)
print("最高值:", observation_space.high)
print("形状:", observation_space.shape)
```

### 4.2 Discrete 空间

Discrete空间表示离散的有限空间，常用于表示离散动作。

```python
# 创建一个包含5个离散值的空间 {0, 1, 2, 3, 4}
discrete_space = spaces.Discrete(5)
print(f"Discrete空间: {discrete_space}")
print(f"样本: {discrete_space.sample()}")

# 检查值是否在空间内
print(f"3是否在空间内: {discrete_space.contains(3)}")
print(f"5是否在空间内: {discrete_space.contains(5)}")
```

### 4.3 MultiDiscrete 空间

MultiDiscrete空间表示多个离散子空间的组合，每个子空间可以有不同的大小。

```python
import gymnasium as gym
import numpy as np

# nvec = [4, 3] 表示：
# 第一个维度有 4 种选择 (0, 1, 2, 3)
# 第二个维度有 3 种选择 (0, 1, 2)
action_space = gym.spaces.MultiDiscrete([4, 3])

print("Action Space:", action_space)
print("Shape:", action_space.shape) # (2,) - 表示这是一个包含2个元素的向量
print("nvec:", action_space.nvec) # [4 3]

# 采样一个动作
sampled_action = action_space.sample()
print("Sampled Action:", sampled_action) # 示例输出: [2 1] (或类似)
print("Sampled Action type:", type(sampled_action)) # <class 'numpy.ndarray'>
print("Sampled Action dtype:", sampled_action.dtype) # int64

# 验证采样值是否在范围内
print(f"First element in range [0, {action_space.nvec[0]-1}]:", 0 <= sampled_action[0] < action_space.nvec[0])
print(f"Second element in range [0, {action_space.nvec[1]-1}]:", 0 <= sampled_action[1] < action_space.nvec[1])

```

### 4.4 MultiBinary 空间

MultiBinary空间表示n维二进制空间，每个维度只能是0或1。

```python
# 创建一个5维二进制空间
multibinary_space = spaces.MultiBinary(5)
print(f"MultiBinary空间: {multibinary_space}")
print(f"样本: {multibinary_space.sample()}")

# 创建不同维度的MultiBinary空间
multibinary_space_2d = spaces.MultiBinary([2, 3])
print(f"2D MultiBinary空间: {multibinary_space_2d}")
print(f"样本: {multibinary_space_2d.sample()}")
```

### 4.5 Dict 空间

Dict空间表示字典类型的空间，可以组合不同类型的空间。

```python
# 创建一个包含多种类型空间的字典空间
dict_space = spaces.Dict({
    "position": spaces.Box(low=-1, high=1, shape=(2,)),
    "velocity": spaces.Box(low=-0.1, high=0.1, shape=(2,)),
    "type": spaces.Discrete(3),
    "status": spaces.MultiBinary(2)
})

print(f"Dict空间: {dict_space}")
sample = dict_space.sample()
print(f"样本: {sample}")

# 访问字典中的元素
print(f"位置: {sample['position']}")
print(f"类型: {sample['type']}")
```

### 4.6 Tuple 空间

Tuple空间表示元组类型的空间，按顺序组合不同类型的空间。

```python
# 创建一个包含多种类型空间的元组空间
tuple_space = spaces.Tuple((
    spaces.Box(low=-1, high=1, shape=(2,)),
    spaces.Discrete(3),
    spaces.MultiBinary(2)
))

print(f"Tuple空间: {tuple_space}")
sample = tuple_space.sample()
print(f"样本: {sample}")

# 访问元组中的元素
print(f"第一个元素: {sample[0]}")
print(f"第二个元素: {sample[1]}")
```

### 4.7 空间方法和属性

所有空间类型都有一些通用的方法和属性：

```python
# 使用Box空间演示通用方法
space = spaces.Box(low=-1, high=1, shape=(2,))

# 采样
sample = space.sample()
print(f"采样: {sample}")

# 检查是否包含某个值
print(f"是否包含[0.5, -0.5]: {space.contains(np.array([0.5, -0.5]))}")
print(f"是否包含[2, 0]: {space.contains(np.array([2, 0]))}")

# 获取空间信息
print(f"空间形状: {space.shape}")
print(f"空间边界: low={space.low}, high={space.high}")
```

### 4.8 在自定义环境中使用空间

在自定义环境中正确使用空间类型非常重要：

```python
import gymnasium as gym
from gymnasium import spaces
import numpy as np

class CustomEnv(gym.Env):
    def __init__(self):
        # 定义观察空间
        self.observation_space = spaces.Dict({
            "position": spaces.Box(low=-10, high=10, shape=(2,)),
            "velocity": spaces.Box(low=-1, high=1, shape=(2,)),
            "type": spaces.Discrete(3)
        })
        
        # 定义动作空间
        self.action_space = spaces.Discrete(4)  # 上下左右移动
        
        self.state = None
        
    def reset(self, seed=None, options=None):
        super().reset(seed=seed)
        # 初始化状态
        self.state = {
            "position": np.array([0.0, 0.0]),
            "velocity": np.array([0.0, 0.0]),
            "type": 0
        }
        return self.state, {}
        
    def step(self, action):
        # 执行动作逻辑
        # 这里只是一个示例，实际环境会有更复杂的逻辑
        reward = 0
        terminated = False
        truncated = False
        
        return self.state, reward, terminated, truncated, {}

# 使用自定义环境
env = CustomEnv()
obs, info = env.reset()
print(f"初始观察: {obs}")

action = env.action_space.sample()
obs, reward, terminated, truncated, info = env.step(action)
print(f"执行动作后的观察: {obs}")
```

### 4.9 空间类型选择指南

选择合适的空间类型对于环境设计至关重要：

1. **连续值**：使用Box空间
2. **离散选项**：使用Discrete空间
3. **多个独立的离散选项**：使用MultiDiscrete空间
4. **二进制状态**：使用MultiBinary空间
5. **复合观察/动作**：使用Dict或Tuple空间

合理选择空间类型可以提高环境的效率和可理解性。

## 5. 基本使用流程

### 5.1 创建环境
```python
import gymnasium as gym

# 创建环境实例
env = gym.make('CartPole-v1')
```

### 5.2 重置环境
```python
# 重置环境到初始状态
observation, info = env.reset()
print(f"初始观察: {observation}")
print(f"信息: {info}")
```

### 5.3 执行动作
```python
# 选择一个动作（随机或基于策略）
action = env.action_space.sample()  # 随机动作

# 执行动作
observation, reward, terminated, truncated, info = env.step(action)

print(f"观察: {observation}")
print(f"奖励: {reward}")
print(f"是否终止: {terminated}")
print(f"是否截断: {truncated}")
print(f"信息: {info}")
```

### 5.4 完整的交互循环
```python
import gymnasium as gym

env = gym.make('CartPole-v1')
observation, info = env.reset()

for step in range(1000):
    # 选择动作
    action = env.action_space.sample()
    
    # 执行动作
    observation, reward, terminated, truncated, info = env.step(action)
    
    # 检查是否结束
    if terminated or truncated:
        print(f"回合结束于步骤 {step}")
        observation, info = env.reset()

env.close()
```

## 6. 常用内置环境

### 6.1 经典控制环境

#### CartPole-v1
- **描述**: 平衡杆问题，控制小车移动以保持杆子竖直
- **观察空间**: 4维连续空间（小车位置、速度、杆子角度、角速度）
- **动作空间**: 2个离散动作（向左、向右）
- **目标**: 保持杆子竖直尽可能长的时间

```python
env = gym.make('CartPole-v1')
print(f"观察空间: {env.observation_space}")
print(f"动作空间: {env.action_space}")
```

#### MountainCar-v0
- **描述**: 小车需要在山谷中获得足够动量到达山顶
- **观察空间**: 2维连续空间（位置、速度）
- **动作空间**: 3个离散动作（向左、不动、向右）

#### Acrobot-v1
- **描述**: 双连杆摆，控制第二个关节使末端到达目标高度
- **观察空间**: 6维连续空间
- **动作空间**: 3个离散动作

### 6.2 Box2D环境

#### LunarLander-v2
- **描述**: 控制登月舱安全着陆
- **观察空间**: 8维连续空间
- **动作空间**: 4个离散动作（不动、左引擎、主引擎、右引擎）

```python
# 需要安装: pip install gymnasium[box2d]
env = gym.make('LunarLander-v2')
```

### 6.3 Atari环境

#### Breakout-v4
- **描述**: 经典的打砖块游戏
- **观察空间**: RGB图像（210×160×3）
- **动作空间**: 4个离散动作

```python
# 需要安装: pip install gymnasium[atari]
env = gym.make('ALE/Breakout-v4')
```

## 7. 代码示例

### 7.1 基础示例：随机智能体
```python
import gymnasium as gym
import numpy as np

def random_agent_demo(env_name, episodes=5):
    """随机智能体演示"""
    env = gym.make(env_name)
    
    for episode in range(episodes):
        observation, info = env.reset()
        total_reward = 0
        steps = 0
        
        print(f"\n--- 回合 {episode + 1} ---")
        
        while True:
            # 随机选择动作
            action = env.action_space.sample()
            
            # 执行动作
            observation, reward, terminated, truncated, info = env.step(action)
            total_reward += reward
            steps += 1
            
            if terminated or truncated:
                break
        
        print(f"总奖励: {total_reward:.2f}, 步数: {steps}")
    
    env.close()

# 运行示例
random_agent_demo('CartPole-v1')
```

### 7.2 简单策略智能体
```python
import gymnasium as gym

def simple_policy_agent():
    """基于简单策略的智能体"""
    env = gym.make('CartPole-v1')
    
    for episode in range(10):
        observation, info = env.reset()
        total_reward = 0
        
        while True:
            # 简单策略：根据杆子角度选择动作
            pole_angle = observation[2]  # 杆子角度
            
            if pole_angle > 0:
                action = 1  # 向右
            else:
                action = 0  # 向左
            
            observation, reward, terminated, truncated, info = env.step(action)
            total_reward += reward
            
            if terminated or truncated:
                break
        
        print(f"回合 {episode + 1}: 总奖励 = {total_reward}")
    
    env.close()

simple_policy_agent()
```

### 7.3 环境信息探索
```python
import gymnasium as gym

def explore_environment(env_name):
    """探索环境的详细信息"""
    env = gym.make(env_name)
    
    print(f"环境名称: {env_name}")
    print(f"观察空间: {env.observation_space}")
    print(f"动作空间: {env.action_space}")
    
    # 观察空间详细信息
    if hasattr(env.observation_space, 'low'):
        print(f"观察下界: {env.observation_space.low}")
        print(f"观察上界: {env.observation_space.high}")
    
    # 动作空间详细信息
    if hasattr(env.action_space, 'n'):
        print(f"离散动作数量: {env.action_space.n}")
    elif hasattr(env.action_space, 'low'):
        print(f"动作下界: {env.action_space.low}")
        print(f"动作上界: {env.action_space.high}")
    
    # 获取样本观察和动作
    observation, info = env.reset()
    action = env.action_space.sample()
    
    print(f"样本观察: {observation}")
    print(f"样本动作: {action}")
    
    env.close()

# 探索不同环境
explore_environment('CartPole-v1')
explore_environment('MountainCar-v0')
```

### 7.4 渲染环境
```python
import gymnasium as gym

def render_environment():
    """渲染环境可视化"""
    env = gym.make('CartPole-v1', render_mode='human')
    
    observation, info = env.reset()
    
    for step in range(200):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        
        # 环境会自动渲染（因为设置了render_mode='human'）
        
        if terminated or truncated:
            observation, info = env.reset()
    
    env.close()

# 注意：这需要图形界面支持
# render_environment()
```

### 7.5 Env.render()函数详解

[`env.render()`](Gymnasium库功能说明文档.md:325)函数是Gymnasium环境可视化的核心方法，用于显示环境的当前状态。

#### 7.5.1 render()函数基本用法

```python
import gymnasium as gym

# 方法1：在创建环境时指定渲染模式
env = gym.make('CartPole-v1', render_mode='human')
observation, info = env.reset()

for _ in range(100):
    action = env.action_space.sample()
    observation, reward, terminated, truncated, info = env.step(action)
    # 环境会自动渲染（因为设置了render_mode='human'）
    
    if terminated or truncated:
        break

env.close()
```

#### 7.5.2 不同的渲染模式

```python
import gymnasium as gym
import matplotlib.pyplot as plt

def demonstrate_render_modes():
    """演示不同的渲染模式"""
    
    # 1. 'human' 模式 - 实时可视化显示
    print("=== Human 模式 ===")
    env = gym.make('CartPole-v1', render_mode='human')
    observation, info = env.reset()
    
    for _ in range(50):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            break
    env.close()
    
    # 2. 'rgb_array' 模式 - 返回RGB图像数组
    print("=== RGB Array 模式 ===")
    env = gym.make('CartPole-v1', render_mode='rgb_array')
    observation, info = env.reset()
    
    # 获取当前帧的RGB图像
    frame = env.render()
    print(f"图像形状: {frame.shape}")  # 例如: (400, 600, 3)
    print(f"图像类型: {type(frame)}")  # <class 'numpy.ndarray'>
    
    # 可以保存或显示图像
    plt.figure(figsize=(10, 6))
    plt.imshow(frame)
    plt.title('CartPole Environment Frame')
    plt.axis('off')
    plt.savefig('cartpole_frame.png')
    plt.show()
    
    env.close()
    
    # 3. 'ansi' 模式 - 文本表示（适用于某些环境）
    print("=== ANSI 模式（文本环境）===")
    env = gym.make('FrozenLake-v1', render_mode='ansi')
    observation, info = env.reset()
    
    # 渲染环境的文本表示
    text_output = env.render()
    print("环境的文本表示:")
    print(text_output)
    
    env.close()

# 运行演示（需要图形界面支持）
# demonstrate_render_modes()
```

#### 7.5.3 动态切换渲染模式

```python
import gymnasium as gym

def dynamic_render_modes():
    """动态切换渲染模式"""
    
    # 不带渲染模式创建环境
    env = gym.make('CartPole-v1')
    observation, info = env.reset()
    
    # 运行几步不渲染
    for i in range(10):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        print(f"步骤 {i}: 奖励 = {reward}")
        
        if terminated or truncated:
            observation, info = env.reset()
    
    # 现在切换到可视化模式
    env.close()
    env = gym.make('CartPole-v1', render_mode='human')
    observation, info = env.reset()
    
    print("开始可视化...")
    for i in range(50):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        
        if terminated or truncated:
            observation, info = env.reset()
    
    env.close()

# dynamic_render_modes()
```

#### 7.5.4 录制环境视频

```python
import gymnasium as gym
import numpy as np
from PIL import Image
import imageio

def record_environment_video(env_name, filename='environment.mp4', num_steps=200):
    """录制环境交互视频"""
    
    env = gym.make(env_name, render_mode='rgb_array')
    observation, info = env.reset()
    
    frames = []
    
    print(f"开始录制 {env_name} 环境...")
    
    for step in range(num_steps):
        # 获取当前帧
        frame = env.render()
        frames.append(frame)
        
        # 执行动作
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        
        if terminated or truncated:
            observation, info = env.reset()
        
        if step % 50 == 0:
            print(f"已录制 {step} 帧")
    
    env.close()
    
    # 保存为视频文件
    print(f"保存视频到 {filename}...")
    imageio.mimsave(filename, frames, fps=30)
    print("录制完成！")

# 使用示例
# record_environment_video('CartPole-v1', 'cartpole_demo.mp4')
# record_environment_video('LunarLander-v2', 'lunarlander_demo.mp4')
```

#### 7.5.5 自定义渲染

```python
import gymnasium as gym
from gymnasium import spaces
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as patches

class CustomRenderEnv(gym.Env):
    """带自定义渲染的环境示例"""
    
    def __init__(self, render_mode=None):
        super().__init__()
        
        self.size = 5
        self.observation_space = spaces.Box(low=0, high=self.size-1, shape=(2,), dtype=np.int32)
        self.action_space = spaces.Discrete(4)
        
        self.render_mode = render_mode
        self.fig = None
        self.ax = None
        
        self._agent_location = np.array([0, 0])
        self._target_location = np.array([4, 4])
    
    def reset(self, seed=None, options=None):
        super().reset(seed=seed)
        self._agent_location = np.array([0, 0])
        return self._agent_location, {}
    
    def step(self, action):
        # 移动逻辑
        direction_map = {0: [0, 1], 1: [1, 0], 2: [0, -1], 3: [-1, 0]}
        direction = np.array(direction_map[action])
        self._agent_location = np.clip(
            self._agent_location + direction, 0, self.size-1
        )
        
        terminated = np.array_equal(self._agent_location, self._target_location)
        reward = 1 if terminated else -0.01
        
        return self._agent_location, reward, terminated, False, {}
    
    def render(self):
        if self.render_mode == 'human':
            return self._render_human()
        elif self.render_mode == 'rgb_array':
            return self._render_rgb_array()
        elif self.render_mode == 'ansi':
            return self._render_ansi()
    
    def _render_human(self):
        """实时可视化渲染"""
        if self.fig is None:
            self.fig, self.ax = plt.subplots(figsize=(6, 6))
            plt.ion()  # 开启交互模式
        
        self.ax.clear()
        self.ax.set_xlim(-0.5, self.size-0.5)
        self.ax.set_ylim(-0.5, self.size-0.5)
        self.ax.set_aspect('equal')
        self.ax.grid(True)
        
        # 绘制网格
        for i in range(self.size):
            for j in range(self.size):
                rect = patches.Rectangle((j-0.5, i-0.5), 1, 1,
                                       linewidth=1, edgecolor='gray',
                                       facecolor='white')
                self.ax.add_patch(rect)
        
        # 绘制智能体
        agent_circle = patches.Circle(self._agent_location[::-1], 0.3,
                                    color='blue', label='Agent')
        self.ax.add_patch(agent_circle)
        
        # 绘制目标
        target_circle = patches.Circle(self._target_location[::-1], 0.3,
                                     color='red', label='Target')
        self.ax.add_patch(target_circle)
        
        self.ax.set_title('Custom Grid World')
        self.ax.legend()
        plt.pause(0.1)
        plt.draw()
    
    def _render_rgb_array(self):
        """返回RGB图像数组"""
        if self.fig is None:
            self.fig, self.ax = plt.subplots(figsize=(6, 6))
        
        self._render_human()
        
        # 将图像转换为RGB数组
        self.fig.canvas.draw()
        buf = np.frombuffer(self.fig.canvas.tostring_rgb(), dtype=np.uint8)
        buf = buf.reshape(self.fig.canvas.get_width_height()[::-1] + (3,))
        return buf
    
    def _render_ansi(self):
        """返回ASCII文本表示"""
        grid = [['.' for _ in range(self.size)] for _ in range(self.size)]
        
        # 放置智能体和目标
        agent_row, agent_col = self._agent_location
        target_row, target_col = self._target_location
        
        grid[agent_row][agent_col] = 'A'  # Agent
        if not np.array_equal(self._agent_location, self._target_location):
            grid[target_row][target_col] = 'T'  # Target
        else:
            grid[agent_row][agent_col] = 'X'  # Agent at target
        
        # 转换为字符串
        result = '\n'.join([''.join(row) for row in grid])
        return result
    
    def close(self):
        if self.fig is not None:
            plt.close(self.fig)
            self.fig = None

# 使用自定义渲染环境
def test_custom_render():
    """测试自定义渲染环境"""
    
    # 测试不同渲染模式
    modes = ['human', 'rgb_array', 'ansi']
    
    for mode in modes:
        print(f"\n=== 测试 {mode} 模式 ===")
        env = CustomRenderEnv(render_mode=mode)
        observation, info = env.reset()
        
        for step in range(10):
            action = env.action_space.sample()
            observation, reward, terminated, truncated, info = env.step(action)
            
            if mode == 'ansi':
                output = env.render()
                print(f"步骤 {step}:")
                print(output)
                print()
            elif mode == 'rgb_array':
                frame = env.render()
                print(f"步骤 {step}: 图像形状 = {frame.shape}")
            else:  # human mode
                env.render()
            
            if terminated:
                print("到达目标！")
                break
        
        env.close()

# test_custom_render()
```

## 8. 自定义环境

### 8.1 基础自定义环境
```python
import gymnasium as gym
from gymnasium import spaces
import numpy as np

class SimpleGridWorld(gym.Env):
    """简单的网格世界环境"""
    
    def __init__(self, size=5):
        super().__init__()
        
        self.size = size
        self.observation_space = spaces.Box(
            low=0, high=size-1, shape=(2,), dtype=np.int32
        )
        self.action_space = spaces.Discrete(4)  # 上下左右
        
        # 动作映射
        self._action_to_direction = {
            0: np.array([1, 0]),   # 下
            1: np.array([0, 1]),   # 右  
            2: np.array([-1, 0]),  # 上
            3: np.array([0, -1]),  # 左
        }
        
        self.reset()
    
    def reset(self, seed=None, options=None):
        super().reset(seed=seed)
        
        # 智能体从左上角开始
        self._agent_location = np.array([0, 0])
        # 目标在右下角
        self._target_location = np.array([self.size - 1, self.size - 1])
        
        observation = self._get_obs()
        info = self._get_info()
        
        return observation, info
    
    def step(self, action):
        # 移动智能体
        direction = self._action_to_direction[action]
        self._agent_location = np.clip(
            self._agent_location + direction, 0, self.size - 1
        )
        
        # 检查是否到达目标
        terminated = np.array_equal(self._agent_location, self._target_location)
        
        # 计算奖励
        reward = 1 if terminated else -0.01  # 到达目标+1，每步-0.01
        
        observation = self._get_obs()
        info = self._get_info()
        
        return observation, reward, terminated, False, info
    
    def _get_obs(self):
        return self._agent_location
    
    def _get_info(self):
        return {
            "distance": np.linalg.norm(
                self._agent_location - self._target_location, ord=1
            )
        }

# 使用自定义环境
env = SimpleGridWorld()
observation, info = env.reset()

print(f"初始位置: {observation}")
print(f"到目标距离: {info['distance']}")

# 简单测试
for _ in range(10):
    action = env.action_space.sample()
    observation, reward, terminated, truncated, info = env.step(action)
    print(f"位置: {observation}, 奖励: {reward:.3f}, 距离: {info['distance']:.1f}")
    
    if terminated:
        print("到达目标！")
        break
```

### 8.2 注册自定义环境
```python
from gymnasium.envs.registration import register

# 注册自定义环境
register(
    id='SimpleGridWorld-v0',
    entry_point='__main__:SimpleGridWorld',
    max_episode_steps=200,
)

# 使用注册的环境
env = gym.make('SimpleGridWorld-v0')
```

## 9. 高级功能

### 9.1 环境包装器 (Wrappers)

环境包装器是Gymnasium中一个强大的功能，它允许您修改或扩展环境的行为而不需要修改环境本身的代码。包装器采用装饰器模式，可以层层叠加。

#### 9.1.1 包装器的作用和优势

**主要作用：**
- **修改观察**: 改变观察空间的格式、范围或内容
- **修改动作**: 改变动作空间或动作的处理方式
- **修改奖励**: 调整奖励函数或添加额外奖励
- **添加功能**: 增加监控、录制、时间限制等功能
- **环境预处理**: 标准化、裁剪、堆叠帧等

**优势：**
- **模块化**: 功能独立，可以灵活组合
- **可复用**: 一次编写，多个环境使用
- **非侵入性**: 不修改原环境代码
- **可组合**: 多个包装器可以链式组合

#### 9.1.2 内置包装器示例

```python
import gymnasium as gym
from gymnasium.wrappers import (
    TimeLimit, RecordVideo, RecordEpisodeStatistics,
    ClipAction, NormalizeObservation, NormalizeReward,
    FrameStack, GrayScaleObservation, ResizeObservation
)
import numpy as np

def demonstrate_builtin_wrappers():
    """演示内置包装器的使用"""
    
    # 1. TimeLimit - 限制回合最大步数
    print("=== TimeLimit 包装器 ===")
    env = gym.make('CartPole-v1')
    env = TimeLimit(env, max_episode_steps=100)  # 限制100步
    
    observation, info = env.reset()
    steps = 0
    while True:
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        steps += 1
        if terminated or truncated:
            print(f"回合结束，步数: {steps}, 截断: {truncated}")
            break
    env.close()
    
    # 2. RecordEpisodeStatistics - 记录回合统计信息
    print("\n=== RecordEpisodeStatistics 包装器 ===")
    env = gym.make('CartPole-v1')
    env = RecordEpisodeStatistics(env)
    
    for episode in range(3):
        observation, info = env.reset()
        while True:
            action = env.action_space.sample()
            observation, reward, terminated, truncated, info = env.step(action)
            if terminated or truncated:
                print(f"回合 {episode + 1}:")
                print(f"  长度: {info['episode']['l']}")
                print(f"  总奖励: {info['episode']['r']:.2f}")
                print(f"  时间: {info['episode']['t']:.2f}秒")
                break
    env.close()
    
    # 3. ClipAction - 裁剪动作到有效范围
    print("\n=== ClipAction 包装器 ===")
    env = gym.make('Pendulum-v1')
    env = ClipAction(env)
    
    observation, info = env.reset()
    # 即使提供超出范围的动作，也会被自动裁剪
    large_action = np.array([10.0])  # 远超过[-2.0, 2.0]范围
    observation, reward, terminated, truncated, info = env.step(large_action)
    print(f"大动作被自动裁剪，环境正常运行")
    env.close()
    
    # 4. 图像处理包装器（适用于Atari等环境）
    print("\n=== 图像处理包装器 ===")
    try:
        env = gym.make('ALE/Breakout-v4')
        print(f"原始观察形状: {env.observation_space.shape}")
        
        # 灰度化
        env = GrayScaleObservation(env)
        print(f"灰度化后: {env.observation_space.shape}")
        
        # 调整大小
        env = ResizeObservation(env, (84, 84))
        print(f"调整大小后: {env.observation_space.shape}")
        
        # 帧堆叠
        env = FrameStack(env, num_stack=4)
        print(f"帧堆叠后: {env.observation_space.shape}")
        
        env.close()
    except:
        print("Atari环境未安装，跳过图像处理示例")

# demonstrate_builtin_wrappers()
```

#### 9.1.3 自定义包装器示例

```python
import gymnasium as gym
from gymnasium import Wrapper, ObservationWrapper, ActionWrapper, RewardWrapper
import numpy as np

# 1. 基础包装器 - 修改多个方面
class LoggingWrapper(Wrapper):
    """记录环境交互的包装器"""
    
    def __init__(self, env):
        super().__init__(env)
        self.step_count = 0
        self.episode_count = 0
        self.total_reward = 0
    
    def reset(self, **kwargs):
        if self.step_count > 0:  # 不是第一次重置
            print(f"回合 {self.episode_count} 结束:")
            print(f"  步数: {self.step_count}")
            print(f"  总奖励: {self.total_reward:.3f}")
            print(f"  平均奖励: {self.total_reward/self.step_count:.3f}")
        
        self.step_count = 0
        self.episode_count += 1
        self.total_reward = 0
        print(f"\n开始回合 {self.episode_count}")
        
        return self.env.reset(**kwargs)
    
    def step(self, action):
        observation, reward, terminated, truncated, info = self.env.step(action)
        self.step_count += 1
        self.total_reward += reward
        
        # 记录关键步骤
        if self.step_count % 50 == 0:
            print(f"  步骤 {self.step_count}: 累积奖励 = {self.total_reward:.3f}")
        
        return observation, reward, terminated, truncated, info

# 2. 奖励包装器 - 修改奖励函数
class RewardShapingWrapper(RewardWrapper):
    """奖励塑形包装器"""
    
    def __init__(self, env):
        super().__init__(env)
        self.prev_observation = None
    
    def reward(self, reward):
        """添加额外的奖励信号"""
        shaped_reward = reward
        
        # 为CartPole添加位置奖励
        if hasattr(self.env.unwrapped, 'state'):
            cart_position = self.env.unwrapped.state[0]
            pole_angle = self.env.unwrapped.state[2]
            
            # 奖励杆子保持直立
            angle_reward = 1.0 - abs(pole_angle) / 0.2095  # 0.2095是最大角度
            
            # 奖励小车保持中央位置
            position_reward = 1.0 - abs(cart_position) / 2.4  # 2.4是位置边界
            
            shaped_reward = reward + 0.1 * angle_reward + 0.05 * position_reward
        
        return shaped_reward

def demonstrate_custom_wrappers():
    """演示自定义包装器的使用"""
    
    print("=== 自定义包装器演示 ===")
    
    # 创建环境并应用多个包装器
    env = gym.make('CartPole-v1')
    
    # 应用包装器（注意顺序很重要）
    env = LoggingWrapper(env)  # 记录日志
    env = RewardShapingWrapper(env)  # 奖励塑形
    env = TimeLimit(env, max_episode_steps=200)  # 时间限制
    
    # 运行几个回合
    for episode in range(2):
        observation, info = env.reset()
        
        while True:
            # 使用简单策略而不是随机动作
            pole_angle = observation[2]
            action = 1 if pole_angle > 0 else 0
            
            observation, reward, terminated, truncated, info = env.step(action)
            
            if terminated or truncated:
                break
    
    env.close()

# demonstrate_custom_wrappers()
```


#### 9.1.4 包装器组合策略

包装器的一个强大特性是可以层层组合，但包装器的应用顺序对最终效果有重要影响。

```python
import gymnasium as gym
from gymnasium.wrappers import (
    TimeLimit, RecordEpisodeStatistics, ClipAction,
    NormalizeObservation, NormalizeReward, FrameStack
)
import numpy as np

class AdvancedWrapper(gym.Wrapper):
    """展示包装器组合的高级示例"""
    
    def __init__(self, env):
        super().__init__(env)
        self.episode_count = 0
        self.step_count = 0
    
    def reset(self, **kwargs):
        self.episode_count += 1
        self.step_count = 0
        return super().reset(**kwargs)
    
    def step(self, action):
        self.step_count += 1
        return super().step(action)

def demonstrate_wrapper_composition():
    """演示包装器组合的最佳实践"""
    
    # 1. 基础包装器组合 - 正确的顺序很重要
    print("=== 基础包装器组合 ===")
    env = gym.make('CartPole-v1')
    
    # 推荐的包装器应用顺序：
    # 1. 首先应用环境修改类包装器
    # 2. 然后应用观察/动作修改包装器  
    # 3. 最后应用记录/监控包装器
    
    env = TimeLimit(env, max_episode_steps=200)          # 1. 环境控制
    env = AdvancedWrapper(env)                           # 2. 自定义逻辑
    env = RecordEpisodeStatistics(env)                   # 3. 统计记录
    
    # 测试组合效果
    observation, info = env.reset()
    total_reward = 0
    
    for step in range(100):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        total_reward += reward
        
        if terminated or truncated:
            print(f"回合结束:")
            print(f"  回合编号: {env.unwrapped.episode_count}")
            print(f"  步数: {info['episode']['l']}")
            print(f"  总奖励: {info['episode']['r']:.2f}")
            break
    
    env.close()
    
    # 2. 复杂包装器链 - 用于图像环境
    print("\n=== 图像环境包装器链 ===")
    try:
        env = gym.make('ALE/Breakout-v4')
        
        # 构建完整的Atari预处理链
        from gymnasium.wrappers import (
            GrayScaleObservation, ResizeObservation, 
            FrameStack, NoopResetWrapper, MaxAndSkipEnv
        )
        
        print(f"原始环境: {env.observation_space.shape}")
        
        # Atari标准预处理链
        env = NoopResetWrapper(env, noop_max=30)         # 随机开始动作
        env = MaxAndSkipEnv(env, skip=4)                 # 跳帧
        env = GrayScaleObservation(env)                  # 灰度化
        env = ResizeObservation(env, (84, 84))           # 调整大小
        env = FrameStack(env, num_stack=4)               # 帧堆叠
        env = RecordEpisodeStatistics(env)               # 统计记录
        
        print(f"预处理后: {env.observation_space.shape}")
        
        # 测试预处理链
        observation, info = env.reset()
        print(f"观察形状: {observation.shape}")
        print(f"观察范围: [{observation.min():.2f}, {observation.max():.2f}]")
        
        env.close()
        
    except Exception as e:
        print(f"Atari环境不可用: {e}")

# demonstrate_wrapper_composition()
```

#### 9.1.5 高级自定义包装器

以下是一些高级自定义包装器的实现，展示了更复杂的功能。

```python
import gymnasium as gym
from gymnasium import spaces, Wrapper, ObservationWrapper, ActionWrapper, RewardWrapper
import numpy as np
from collections import deque
import cv2

class ActionRepeatWrapper(Wrapper):
    """动作重复包装器 - 将单个动作重复执行多次"""
    
    def __init__(self, env, repeat=4):
        super().__init__(env)
        self.repeat = repeat
    
    def step(self, action):
        total_reward = 0
        for _ in range(self.repeat):
            obs, reward, terminated, truncated, info = self.env.step(action)
            total_reward += reward
            if terminated or truncated:
                break
        return obs, total_reward, terminated, truncated, info

class EpisodeLifeWrapper(Wrapper):
    """生命周期包装器 - 将失去一条生命视为回合结束"""
    
    def __init__(self, env):
        super().__init__(env)
        self.lives = 0
        self.was_real_done = True
    
    def step(self, action):
        obs, reward, terminated, truncated, info = self.env.step(action)
        self.was_real_done = terminated or truncated
        
        # 检查生命数
        lives = self.env.unwrapped.ale.lives()
        if 0 < lives < self.lives:
            terminated = True  # 失去生命，标记为终止
        self.lives = lives
        
        return obs, reward, terminated, truncated, info
    
    def reset(self, **kwargs):
        if self.was_real_done:
            obs, info = self.env.reset(**kwargs)
        else:
            # 不是真正结束，只是失去生命
            obs, _, _, _, info = self.env.step(0)  # NOOP
        
        self.lives = self.env.unwrapped.ale.lives()
        return obs, info

class DifferenceObservationWrapper(ObservationWrapper):
    """观察差分包装器 - 返回连续帧的差值"""
    
    def __init__(self, env):
        super().__init__(env)
        self.prev_obs = None
        
        # 修改观察空间 - 添加一个通道用于差值
        if len(env.observation_space.shape) == 3:  # HWC格式
            h, w, c = env.observation_space.shape
            self.observation_space = spaces.Box(
                low=-255, high=255, shape=(h, w, c + 1), dtype=np.int16
            )
        else:
            raise ValueError("仅支持3D观察空间")
    
    def observation(self, observation):
        if self.prev_obs is None:
            diff = np.zeros_like(observation, dtype=np.int16)
        else:
            diff = observation.astype(np.int16) - self.prev_obs.astype(np.int16)
        
        self.prev_obs = observation
        # 连接原始观察和差分观察
        return np.concatenate([observation, diff[..., :1]], axis=-1)
    
    def reset(self, **kwargs):
        self.prev_obs = None
        return super().reset(**kwargs)

class AdaptiveRewardWrapper(RewardWrapper):
    """自适应奖励包装器 - 根据表现动态调整奖励"""
    
    def __init__(self, env, window_size=100):
        super().__init__(env)
        self.window_size = window_size
        self.reward_history = deque(maxlen=window_size)
        self.baseline_reward = 0
    
    def reward(self, reward):
        self.reward_history.append(reward)
        
        # 计算基线奖励（移动平均）
        if len(self.reward_history) >= self.window_size // 2:
            self.baseline_reward = np.mean(self.reward_history)
        
        # 自适应调整：如果表现低于平均水平，给予额外鼓励
        if reward < self.baseline_reward and self.baseline_reward > 0:
            bonus = 0.1 * (self.baseline_reward - reward)
            return reward + bonus
        
        return reward

class StateStackWrapper(ObservationWrapper):
    """状态堆叠包装器 - 堆叠最近的N个状态"""
    
    def __init__(self, env, num_stack=4):
        super().__init__(env)
        self.num_stack = num_stack
        self.states = deque(maxlen=num_stack)
        
        # 修改观察空间
        low = np.repeat(env.observation_space.low, num_stack, axis=-1)
        high = np.repeat(env.observation_space.high, num_stack, axis=-1)
        self.observation_space = spaces.Box(low=low, high=high, dtype=env.observation_space.dtype)
    
    def observation(self, observation):
        self.states.append(observation)
        # 如果状态不足，用零填充
        while len(self.states) < self.num_stack:
            self.states.append(np.zeros_like(observation))
        
        return np.concatenate(list(self.states), axis=-1)
    
    def reset(self, **kwargs):
        self.states.clear()
        return super().reset(**kwargs)

def demonstrate_advanced_wrappers():
    """演示高级自定义包装器"""
    
    print("=== 高级自定义包装器演示 ===")
    
    # 1. 动作重复包装器
    print("1. 动作重复包装器")
    env = gym.make('CartPole-v1')
    env = ActionRepeatWrapper(env, repeat=2)
    env = RecordEpisodeStatistics(env)
    
    observation, info = env.reset()
    for step in range(50):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            print(f"  动作重复环境 - 步数: {info['episode']['l']}, 奖励: {info['episode']['r']:.1f}")
            break
    env.close()
    
    # 2. 自适应奖励包装器
    print("\n2. 自适应奖励包装器")
    env = gym.make('CartPole-v1')
    env = AdaptiveRewardWrapper(env, window_size=50)
    
    observation, info = env.reset()
    rewards = []
    
    for step in range(200):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        rewards.append(reward)
        
        if terminated or truncated:
            avg_reward = np.mean(rewards)
            print(f"  自适应奖励 - 平均奖励: {avg_reward:.3f}")
            observation, info = env.reset()
            rewards = []
            
        if step > 0 and step % 100 == 0:
            break
    
    env.close()
    
    # 3. 状态堆叠包装器
    print("\n3. 状态堆叠包装器")
    env = gym.make('CartPole-v1')
    print(f"  原始观察形状: {env.observation_space.shape}")
    
    env = StateStackWrapper(env, num_stack=3)
    print(f"  堆叠后观察形状: {env.observation_space.shape}")
    
    observation, info = env.reset()
    print(f"  实际观察形状: {observation.shape}")
    
    env.close()

# demonstrate_advanced_wrappers()
```

#### 9.1.6 包装器性能优化

在使用包装器时，性能是一个重要考虑因素。以下是一些优化策略。

```python
import gymnasium as gym
from gymnasium import Wrapper
import numpy as np
import time
from functools import wraps

class ProfileWrapper(Wrapper):
    """性能分析包装器 - 测量各操作的执行时间"""
    
    def __init__(self, env):
        super().__init__(env)
        self.reset_times = []
        self.step_times = []
        
    def reset(self, **kwargs):
        start_time = time.time()
        result = super().reset(**kwargs)
        self.reset_times.append(time.time() - start_time)
        return result
    
    def step(self, action):
        start_time = time.time()
        result = super().step(action)
        self.step_times.append(time.time() - start_time)
        return result
    
    def get_stats(self):
        """获取性能统计信息"""
        return {
            'reset_time': {
                'mean': np.mean(self.reset_times) if self.reset_times else 0,
                'std': np.std(self.reset_times) if self.reset_times else 0,
                'count': len(self.reset_times)
            },
            'step_time': {
                'mean': np.mean(self.step_times) if self.step_times else 0,
                'std': np.std(self.step_times) if self.step_times else 0,
                'count': len(self.step_times)
            }
        }

class EfficientFrameStackWrapper(Wrapper):
    """高效的帧堆叠包装器 - 使用循环缓冲区优化内存"""
    
    def __init__(self, env, num_stack=4):
        super().__init__(env)
        self.num_stack = num_stack
        
        # 预分配内存
        obs_shape = env.observation_space.shape
        self.frames = np.zeros((num_stack,) + obs_shape, dtype=env.observation_space.dtype)
        
        # 修改观察空间
        new_shape = (obs_shape[0], obs_shape[1], obs_shape[2] * num_stack)
        self.observation_space = spaces.Box(
            low=0, high=255, shape=new_shape, dtype=env.observation_space.dtype
        )
    
    def reset(self, **kwargs):
        obs, info = super().reset(**kwargs)
        # 用当前观察填充所有帧
        for i in range(self.num_stack):
            self.frames[i] = obs
        return self._get_observation(), info
    
    def step(self, action):
        obs, reward, terminated, truncated, info = super().step(action)
        # 循环移位，添加新帧
        self.frames[:-1] = self.frames[1:]
        self.frames[-1] = obs
        return self._get_observation(), reward, terminated, truncated, info
    
    def _get_observation(self):
        """高效的帧连接"""
        return np.concatenate(self.frames, axis=2)

class LazyWrapper(Wrapper):
    """延迟计算包装器 - 只在需要时计算昂贵的操作"""
    
    def __init__(self, env):
        super().__init__(env)
        self._cached_obs = None
        self._obs_dirty = True
    
    def reset(self, **kwargs):
        result = super().reset(**kwargs)
        self._obs_dirty = True
        self._cached_obs = None
        return result
    
    def step(self, action):
        result = super().step(action)
        self._obs_dirty = True
        self._cached_obs = None
        return result
    
    def expensive_computation(self):
        """模拟昂贵的计算操作"""
        if self._obs_dirty or self._cached_obs is None:
            # 执行昂贵的计算
            time.sleep(0.001)  # 模拟计算时间
            self._cached_obs = "expensive_result"
            self._obs_dirty = False
        return self._cached_obs

def performance_comparison():
    """包装器性能对比"""
    
    print("=== 包装器性能对比 ===")
    
    # 1. 基础性能测试
    print("1. 基础环境性能")
    env = gym.make('CartPole-v1')
    env = ProfileWrapper(env)
    
    # 预热
    env.reset()
    for _ in range(100):
        action = env.action_space.sample()
        env.step(action)
    
    # 性能测试
    start_time = time.time()
    for _ in range(1000):
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            env.reset()
    
    def __init__(self, env):
        super().__init__(env)
        self._validate_spaces()
    
    def _validate_spaces(self):
        """验证环境空间的有效性"""
        # 检查观察空间
        try:
            sample_obs = self.observation_space.sample()
            assert self.observation_space.contains(sample_obs), "观察空间采样不在有效范围内"
        except Exception as e:
            print(f"观察空间验证失败: {e}")
        
        # 检查动作空间
        try:
            sample_action = self.action_space.sample()
            assert self.action_space.contains(sample_action), "动作空间采样不在有效范围内"
        except Exception as e:
            print(f"动作空间验证失败: {e}")
    
    def step(self, action):
        # 验证动作有效性
        if not self.action_space.contains(action):
            raise ValueError(f"无效动作: {action}, 不在空间 {self.action_space} 内")
        
        obs, reward, terminated, truncated, info = super().step(action)
        
        # 验证返回值
        if not self.observation_space.contains(obs):
            print(f"警告: 观察值 {obs} 不在观察空间内")
        
        if not isinstance(reward, (int, float)):
            print(f"警告: 奖励不是数值类型: {type(reward)}")
        
        if not isinstance(terminated, bool):
            print(f"警告: terminated不是布尔类型: {type(terminated)}")
        
        if not isinstance(truncated, bool):
            print(f"警告: truncated不是布尔类型: {type(truncated)}")
        
        if not isinstance(info, dict):
            print(f"警告: info不是字典类型: {type(info)}")
        
        return obs, reward, terminated, truncated, info

class SpaceInspectorWrapper(Wrapper):
    """空间检查器包装器 - 详细分析环境的空间属性"""
    
    def __init__(self, env):
        super().__init__(env)
        self.print_space_info()
    
    def print_space_info(self):
        """打印详细的空间信息"""
        print("=== 环境空间信息 ===")
        
        # 观察空间信息
        obs_space = self.observation_space
        print(f"观察空间类型: {type(obs_space).__name__}")
        
        if hasattr(obs_space, 'shape'):
            print(f"观察形状: {obs_space.shape}")
        
        if hasattr(obs_space, 'low') and hasattr(obs_space, 'high'):
            print(f"观察范围: [{obs_space.low.min():.3f}, {obs_space.high.max():.3f}]")
        
        if hasattr(obs_space, 'n'):
            print(f"观察空间大小: {obs_space.n}")
        
        # 动作空间信息
        action_space = self.action_space
        print(f"动作空间类型: {type(action_space).__name__}")
        
        if hasattr(action_space, 'shape'):
            print(f"动作形状: {action_space.shape}")
        
        if hasattr(action_space, 'low') and hasattr(action_space, 'high'):
            print(f"动作范围: [{action_space.low.min():.3f}, {action_space.high.max():.3f}]")
        
        if hasattr(action_space, 'n'):
            print(f"动作空间大小: {action_space.n}")
        
        # 采样测试
        print("\n=== 采样测试 ===")
        try:
            sample_obs = obs_space.sample()
            print(f"观察采样成功: {sample_obs.shape if hasattr(sample_obs, 'shape') else type(sample_obs)}")
        except Exception as e:
            print(f"观察采样失败: {e}")
        
        try:
            sample_action = action_space.sample()
            print(f"动作采样成功: {sample_action.shape if hasattr(sample_action, 'shape') else type(sample_action)}")
        except Exception as e:
            print(f"动作采样失败: {e}")

def common_wrapper_issues():
    """常见包装器问题和解决方案"""
    
    print("=== 常见包装器问题诊断 ===")
    
    # 1. 空间不匹配问题
    print("1. 空间不匹配问题")
    
    class ProblematicWrapper(gym.ObservationWrapper):
        """有问题的观察包装器示例"""
        
        def __init__(self, env):
            super().__init__(env)
            # 错误：没有正确更新观察空间
            # self.observation_space = spaces.Box(...)  # 应该这样做
        
        def observation(self, observation):
            # 修改观察但没有更新观察空间
            return observation * 2  # 这可能导致观察超出原始空间范围
    
    try:
        env = gym.make('CartPole-v1')
        env = ProblematicWrapper(env)
        env = ValidationWrapper(env)  # 这会捕获问题
        
        obs, info = env.reset()
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        
        env.close()
    except Exception as e:
        print(f"  检测到问题: {e}")
    
    # 2. 性能问题
    print("\n2. 性能问题诊断")
    
    class InefficiencientWrapper(Wrapper):
        """低效包装器示例"""
        
        def step(self, action):
            # 错误：每步都进行昂贵的计算
            expensive_computation = np.linalg.inv(np.random.rand(100, 100))  # 昂贵操作
            result = super().step(action)
            return result
    
    # 性能测试
    import time
    
    # 测试基础环境
    env = gym.make('CartPole-v1')
    start_time = time.time()
    obs, info = env.reset()
    for _ in range(1000):
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            obs, info = env.reset()
    base_time = time.time() - start_time
    env.close()
    
    # 测试低效包装器
    env = gym.make('CartPole-v1')
    env = InefficiencientWrapper(env)
    start_time = time.time()
    obs, info = env.reset()
    for _ in range(100):  # 减少测试次数因为太慢
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            obs, info = env.reset()
    wrapped_time = time.time() - start_time
    env.close()
    
    print(f"  基础环境(1000步): {base_time:.3f}秒")
    print(f"  低效包装器(100步): {wrapped_time:.3f}秒")
    print(f"  预估性能影响: {(wrapped_time*10)/base_time:.1f}x 慢")

def wrapper_testing_utilities():
    """包装器测试工具"""
    
    def test_wrapper_compatibility(wrapper_class, env_names=None):
        """测试包装器与多个环境的兼容性"""
        if env_names is None:
            env_names = ['CartPole-v1', 'MountainCar-v0', 'Acrobot-v1']
        
        print(f"=== 测试包装器 {wrapper_class.__name__} ===")
        
        for env_name in env_names:
            try:
                env = gym.make(env_name)
                env = wrapper_class(env)
                
                # 基本功能测试
                obs, info = env.reset()
                action = env.action_space.sample()
                obs, reward, terminated, truncated, info = env.step(action)
                
                print(f"  ✓ {env_name}: 兼容")
                env.close()
                
            except Exception as e:
                print(f"  ✗ {env_name}: 不兼容 - {e}")
    
    def stress_test_wrapper(wrapper_class, env_name='CartPole-v1', num_episodes=100):
        """包装器压力测试"""
        print(f"=== 压力测试包装器 {wrapper_class.__name__} ===")
        
        env = gym.make(env_name)
        env = wrapper_class(env)
        
        successful_episodes = 0
        errors = []
        
        for episode in range(num_episodes):
            try:
                obs, info = env.reset()
                while True:
                    action = env.action_space.sample()
                    obs, reward, terminated, truncated, info = env.step(action)
                    if terminated or truncated:
                        break
                successful_episodes += 1
            except Exception as e:
                errors.append(str(e))
        
        env.close()
        
        print(f"  成功回合: {successful_episodes}/{num_episodes}")
        print(f"  成功率: {successful_episodes/num_episodes*100:.1f}%")
        
        if errors:
            print(f"  常见错误:")
            for error in set(errors[:5]):  # 显示前5个不同的错误
                print(f"    - {error}")
    
    # 运行测试
    test_wrapper_compatibility(DebugWrapper)
    stress_test_wrapper(ValidationWrapper, num_episodes=50)

def debugging_best_practices():
    """包装器调试最佳实践"""
    
    print("=== 包装器调试最佳实践 ===")
    
    practices = [
        "1. 逐步添加包装器 - 一次只添加一个包装器，确保每个都工作正常",
        "2. 使用调试包装器 - 在开发过程中添加DebugWrapper来追踪问题",
        "3. 验证空间一致性 - 确保包装器正确更新了观察和动作空间",
        "4. 测试边界情况 - 测试环境的开始、结束和异常情况",
        "5. 性能监控 - 使用ProfileWrapper监控包装器的性能影响",
        "6. 文档化包装器 - 清晰地文档化每个包装器的作用和副作用",
        "7. 单元测试 - 为自定义包装器编写单元测试",
        "8. 兼容性测试 - 确保包装器与不同环境兼容",
        "9. 内存泄漏检查 - 长时间运行测试以检查内存泄漏",
        "10. 错误处理 - 实现适当的错误处理和恢复机制"
    ]
    
    for practice in practices:
        print(f"  {practice}")
    
    print("\n=== 调试检查清单 ===")
    checklist = [
        "□ 包装器是否正确继承了基类？",
        "□ 观察空间和动作空间是否正确更新？",
        "□ reset() 和 step() 方法是否返回正确的格式？",
        "□ 包装器是否处理了terminated和truncated状态？",
        "□ 是否有内存泄漏或性能问题？",
        "□ 包装器是否与其他包装器兼容？",
        "□ 错误处理是否充分？",
        "□ 是否进行了充分的测试？"
    ]
    
    for item in checklist:
        print(f"  {item}")

# 演示调试功能
def demonstrate_debugging_features():
    """演示包装器调试功能"""
    
    print("=== 包装器调试演示 ===")
    
    # 1. 基本调试
    print("1. 基本调试功能")
    env = gym.make('CartPole-v1')
    env = DebugWrapper(env, verbose=True)
    env = ValidationWrapper(env)
    
    obs, info = env.reset()
    for i in range(5):
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            break
    
    env.close()
    
    # 2. 空间检查
    print("\n2. 空间检查功能")
    env = gym.make('CartPole-v1')
    env = SpaceInspectorWrapper(env)
    env.close()
    
    # 3. 常见问题诊断
    common_wrapper_issues()
    
    # 4. 最佳实践
    debugging_best_practices()

# demonstrate_debugging_features()
```

现在让我更新TODO列表来反映已完成的进度：

<update_todo_list>
<todos>
[x] 分析现有的9.1节内容结构
[x] 扩展内置包装器的详细用法示例
[x] 添加包装器组合策略和最佳实践
[x] 创建高级自定义包装器示例
[x] 添加包装器性能优化建议
[x] 增加实际项目应用案例
[x] 添加包装器调试和故障排除技巧
[-] 完善章节结构和导航
</todos>
</update_todo_list>
    base_time = time.time() - start_time
    stats = env.get_stats()
    
    print(f"  基础环境时间: {base_time:.3f}秒")
    print(f"  平均step时间: {stats['step_time']['mean']*1000:.3f}ms")
    
    env.close()
    
    # 2. 多包装器性能测试
    print("\n2. 多包装器环境性能")
    env = gym.make('CartPole-v1')
    env = EfficientFrameStackWrapper(env, num_stack=4)
    env = ProfileWrapper(env)
    
    # 预热
    env.reset()
    for _ in range(100):
        action = env.action_space.sample()
        env.step(action)
    
    # 性能测试
    start_time = time.time()
    for _ in range(1000):
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        if terminated or truncated:
            env.reset()
    
    wrapped_time = time.time() - start_time
    stats = env.get_stats()
    
    print(f"  包装器环境时间: {wrapped_time:.3f}秒")
    print(f"  平均step时间: {stats['step_time']['mean']*1000:.3f}ms")
    print(f"  性能影响: {wrapped_time/base_time:.2f}x")
    
    env.close()

# performance_comparison()
```

#### 9.1.7 实际项目应用案例

以下是在实际强化学习项目中常用的包装器组合。

```python
import gymnasium as gym
from gymnasium.wrappers import *
import numpy as np

def create_atari_environment(env_name, **kwargs):
    """创建标准化的Atari环境"""
    env = gym.make(env_name)
    
    # Atari标准预处理流水线
    env = NoopResetWrapper(env, noop_max=30)
    env = MaxAndSkipEnv(env, skip=4)
    env = EpisodicLifeWrapper(env)
    
    if 'FIRE' in env.unwrapped.get_action_meanings():
        env = FireResetWrapper(env)
    
    env = GrayScaleObservation(env, keep_dim=True)
    env = ResizeObservation(env, (84, 84))
    env = FrameStack(env, 4)
    env = RecordEpisodeStatistics(env)
    
    return env

def create_continuous_control_environment(env_name, **kwargs):
    """创建连续控制环境的标准配置"""
    env = gym.make(env_name)
    
    # 连续控制标准预处理
    env = ClipAction(env)
    env = NormalizeObservation(env)
    env = TransformObservation(env, lambda obs: np.clip(obs, -10, 10))
    env = NormalizeReward(env, gamma=0.99)
    env = TransformReward(env, lambda reward: np.clip(reward, -10, 10))
    env = RecordEpisodeStatistics(env)
    
    return env

class DQNWrapper(Wrapper):
    """DQN算法专用的环境包装器组合"""
    
    def __init__(self, env, buffer_size=10000):
        super().__init__(env)
        self.buffer_size = buffer_size
        self.replay_buffer = []
        self.epsilon = 1.0
        self.epsilon_decay = 0.995
        self.epsilon_min = 0.01
        
    def step(self, action):
        obs, reward, terminated, truncated, info = super().step(action)
        
        # 存储经验
        if len(self.replay_buffer) >= self.buffer_size:
            self.replay_buffer.pop(0)
        
        self.replay_buffer.append({
            'observation': obs,
            'action': action,
            'reward': reward,
            'terminated': terminated
        })
        
        # 更新epsilon
        if terminated or truncated:
            self.epsilon = max(self.epsilon_min, self.epsilon * self.epsilon_decay)
            info['epsilon'] = self.epsilon
        
        return obs, reward, terminated, truncated, info
    
    def sample_batch(self, batch_size=32):
        """从经验缓冲区采样"""
        if len(self.replay_buffer) < batch_size:
            return None
        
        indices = np.random.choice(len(self.replay_buffer), batch_size, replace=False)
        batch = [self.replay_buffer[i] for i in indices]
        return batch

class PPOWrapper(Wrapper):
    """PPO算法专用的环境包装器"""
    
    def __init__(self, env, horizon=2048):
        super().__init__(env)
        self.horizon = horizon
        self.step_count = 0
        self.trajectory = []
        
    def step(self, action):
        obs, reward, terminated, truncated, info = super().step(action)
        self.step_count += 1
        
        # 存储轨迹数据
        self.trajectory.append({
            'observation': obs,
            'action': action,
            'reward': reward,
            'terminated': terminated,
            'truncated': truncated
        })
        
        # 检查是否需要截断轨迹
        if self.step_count >= self.horizon:
            truncated = True
            info['timeout'] = True
        
        if terminated or truncated:
            info['trajectory_length'] = len(self.trajectory)
            self.trajectory = []
            self.step_count = 0
        
        return obs, reward, terminated, truncated, info

def demonstrate_project_applications():
    """演示实际项目中的包装器应用"""
    
    print("=== 实际项目应用案例 ===")
    
    # 1. Atari游戏的DQN配置
    print("1. Atari DQN环境配置")
    try:
        env = create_atari_environment('ALE/Breakout-v4')
        env = DQNWrapper(env)
        
        print(f"  观察空间: {env.observation_space.shape}")
        print(f"  动作空间: {env.action_space.n}")
        
        # 简短测试
        obs, info = env.reset()
        for _ in range(100):
            action = env.action_space.sample()
            obs, reward, terminated, truncated, info = env.step(action)
            if terminated or truncated:
                print(f"  Epsilon: {info.get('epsilon', 'N/A')}")
                break
        
        # 采样经验
        batch = env.sample_batch(32)
        if batch:
            print(f"  成功采样批次大小: {len(batch)}")
        
        env.close()
        
    except Exception as e:
        print(f"  Atari环境不可用: {e}")
    
    # 2. 连续控制的PPO配置
    print("\n2. 连续控制PPO环境配置")
    env = create_continuous_control_environment('Pendulum-v1')
    env = PPOWrapper(env, horizon=200)
    
    print(f"  观察空间: {env.observation_space.shape}")
    print(f"  动作空间: {env.action_space.shape}")
    
    # 测试轨迹收集
    obs, info = env.reset()
    for step in range(250):  # 超过horizon
        action = env.action_space.sample()
        obs, reward, terminated, truncated, info = env.step(action)
        
        if terminated or truncated:
            print(f"  轨迹长度: {info.get('trajectory_length', 'N/A')}")
            print(f"  超时截断: {info.get('timeout', False)}")
            break
    
    env.close()
    
    # 3. 自定义训练流水线
    print("\n3. 自定义训练流水线")
    
    class TrainingPipeline:
        """完整的训练流水线包装器"""
        
        def __init__(self, env_name, algorithm='DQN'):
            if algorithm == 'DQN':
                self.env = create_atari_environment(env_name) if 'ALE' in env_name else gym.make(env_name)
                self.env = DQNWrapper(self.env)
            elif algorithm == 'PPO':
                self.env = create_continuous_control_environment(env_name)
                self.env = PPOWrapper(self.env)
            else:
                raise ValueError(f"不支持的算法: {algorithm}")
        
        def train_step(self, num_steps=1000):
            """执行训练步骤"""
            obs, info = self.env.reset()
            total_reward = 0
            steps = 0
            
            for _ in range(num_steps):
                action = self.env.action_space.sample()  # 使用随机策略作为示例
                obs, reward, terminated, truncated, info = self.env.step(action)
                total_reward += reward
                steps += 1
                
                if terminated or truncated:
                    obs, info = self.env.reset()
                    break
            
            return {
                'total_reward': total_reward,
                'steps': steps,
                'info': info
            }
        
        def close(self):
            self.env.close()
    
    # 测试训练流水线
    pipeline = TrainingPipeline('CartPole-v1', algorithm='DQN')
    result = pipeline.train_step(500)
    print(f"  训练结果 - 奖励: {result['total_reward']:.2f}, 步数: {result['steps']}")
    pipeline.close()

# demonstrate_project_applications()
```

#### 9.1.8 包装器调试和故障排除

在开发和使用包装器时，调试是一个重要环节。以下是一些实用的调试技巧。

```python
import gymnasium as gym
from gymnasium import Wrapper
import numpy as np
import traceback

class DebugWrapper(Wrapper):
    """调试包装器 - 帮助诊断包装器问题"""
    
    def __init__(self, env, verbose=True):
        super().__init__(env)
        self.verbose = verbose
        self.step_count = 0
        
    def _log(self, message):
        if self.verbose:
            print(f"[DEBUG] {message}")
    
    def reset(self, **kwargs):
        self._log("调用 reset()")
        try:
            result = super().reset(**kwargs)
            obs, info = result
            self._log(f"reset() 成功 - obs shape: {getattr(obs, 'shape', 'N/A')}, info keys: {info.keys()}")
            self.step_count = 0
            return result
        except Exception as e:
            self._log(f"reset() 失败: {e}")
            traceback.print_exc()
            raise
    
    def step(self, action):
        self.step_count += 1
        self._log(f"调用 step({action}) - 第 {self.step_count} 步")
        
        try:
            result = super().step(action)
            obs, reward, terminated, truncated, info = result
            self._log(f"step() 成功 - reward: {reward}, terminated: {terminated}, truncated: {truncated}")
            return result
        except Exception as e:
            self._log(f"step() 失败: {e}")
            traceback.print_exc()
            raise
    
    def render(self):
        self._log("调用 render()")
        try:
            return super().render()
        except Exception as e:
            self._log(f"render() 失败: {e}")
            raise

class ValidationWrapper(Wrapper):
    """验证包装器 - 检查环境接口的正确性"""
    
    def __init
```

### 9.2 向量化环境 (Vectorized Environments)

向量化环境允许您并行运行多个环境实例，这对于提高数据收集效率和训练速度非常有用。

#### 9.2.1 向量化环境的作用和优势

**主要作用：**
- **并行数据收集**: 同时从多个环境收集经验
- **提高训练效率**: 减少环境交互的开销
- **批量处理**: 支持批量动作和观察处理
- **稳定性**: 多个环境的统计更加稳定

**优势：**
- **性能提升**: 显著提高样本收集速度
- **内存效率**: 共享环境代码和资源
- **简化代码**: 统一的批量接口
- **算法适配**: 便于集成各种RL算法

#### 9.2.2 基本向量化环境使用

```python
import gymnasium as gym
from gymnasium.vector import make as vector_make, AsyncVectorEnv, SyncVectorEnv
import numpy as np

def basic_vectorized_demo():
    """基本向量化环境演示"""
    
    # 1. 使用 vector_make 创建向量化环境
    print("=== 基本向量化环境 ===")
    envs = vector_make('CartPole-v1', num_envs=4)
    
    print(f"环境数量: {envs.num_envs}")
    print(f"单个观察空间: {envs.single_observation_space}")
    print(f"单个动作空间: {envs.single_action_space}")
    print(f"批量观察空间: {envs.observation_space}")
    print(f"批量动作空间: {envs.action_space}")
    
    # 重置所有环境
    observations, infos = envs.reset()
    print(f"观察形状: {observations.shape}")
    print(f"信息数量: {len(infos)}")
    
    # 执行批量动作
    actions = np.array([envs.single_action_space.sample() for _ in range(4)])
    observations, rewards, terminated, truncated, infos = envs.step(actions)
    
    print(f"奖励: {rewards}")
    print(f"终止状态: {terminated}")
    print(f"截断状态: {truncated}")
    
    envs.close()

# basic_vectorized_demo()
```

#### 9.2.3 同步 vs 异步向量化环境

```python
import gymnasium as gym
from gymnasium.vector import SyncVectorEnv, AsyncVectorEnv
import time

def sync_vs_async_demo():
    """同步与异步向量化环境对比"""
    
    def make_env():
        return gym.make('CartPole-v1')
    
    num_envs = 4
    num_steps = 1000
    
    # 1. 同步向量化环境
    print("=== 同步向量化环境 ===")
    env_fns = [make_env for _ in range(num_envs)]
    sync_envs = SyncVectorEnv(env_fns)
    
    start_time = time.time()
    observations, infos = sync_envs.reset()
    
    for step in range(num_steps):
        actions = np.array([sync_envs.single_action_space.sample() for _ in range(num_envs)])
        observations, rewards, terminated, truncated, infos = sync_envs.step(actions)
    
    sync_time = time.time() - start_time
    sync_envs.close()
    
    # 2. 异步向量化环境
    print("=== 异步向量化环境 ===")
    async_envs = AsyncVectorEnv(env_fns)
    
    start_time = time.time()
    observations, infos = async_envs.reset()
    
    for step in range(num_steps):
        actions = np.array([async_envs.single_action_space.sample() for _ in range(num_envs)])
        observations, rewards, terminated, truncated, infos = async_envs.step(actions)
    
    async_time = time.time() - start_time
    async_envs.close()
    
    print(f"同步环境时间: {sync_time:.2f}秒")
    print(f"异步环境时间: {async_time:.2f}秒")
    print(f"性能提升: {sync_time/async_time:.2f}x")

# sync_vs_async_demo()
```

#### 9.2.4 向量化环境的实际应用

```python
import gymnasium as gym
from gymnasium.vector import make as vector_make
import numpy as np

def vectorized_training_example():
    """向量化环境在训练中的应用示例"""
    
    # 创建多个环境用于数据收集
    num_envs = 8
    envs = vector_make('CartPole-v1', num_envs=num_envs)
    
    # 简单的策略网络参数（线性策略）
    np.random.seed(42)
    policy_weights = np.random.randn(4, 2) * 0.1  # 4个输入，2个输出
    
    def simple_policy(observations):
        """简单的线性策略"""
        logits = np.dot(observations, policy_weights)
        # Softmax
        exp_logits = np.exp(logits - np.max(logits, axis=1, keepdims=True))
        probs = exp_logits / np.sum(exp_logits, axis=1, keepdims=True)
        # 采样动作
        actions = np.array([np.random.choice(2, p=prob) for prob in probs])
        return actions, probs
    
    # 收集训练数据
    all_rewards = []
    observations, infos = envs.reset()
    
    for step in range(2000):
        # 使用策略选择动作
        actions, action_probs = simple_policy(observations)
        
        # 执行动作
        observations, rewards, terminated, truncated, infos = envs.step(actions)
        all_rewards.extend(rewards)
        
        if step % 500 == 0:
            recent_rewards = all_rewards[-num_envs*100:]  # 最近的奖励
            avg_reward = np.mean(recent_rewards) if recent_rewards else 0
            print(f"步骤 {step}, 平均奖励: {avg_reward:.3f}")
    
    envs.close()
    
    print(f"总共收集了 {len(all_rewards)} 个奖励")
    print(f"平均奖励: {np.mean(all_rewards):.3f}")

# vectorized_training_example()
```

### 9.3 环境监控
```python
import gymnasium as gym
from gymnasium.wrappers import RecordEpisodeStatistics

env = gym.make('CartPole-v1')
env = RecordEpisodeStatistics(env)

for episode in range(10):
    observation, info = env.reset()
    
    while True:
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        
        if terminated or truncated:
            print(f"回合长度: {info['episode']['l']}")
            print(f"回合奖励: {info['episode']['r']}")
            print(f"回合时间: {info['episode']['t']:.2f}秒")
            break

env.close()
```

## 10. 最佳实践

### 10.1 环境管理
```python
import gymnasium as gym

# 使用上下文管理器
def safe_environment_usage():
    with gym.make('CartPole-v1') as env:
        observation, info = env.reset()
        
        for _ in range(1000):
            action = env.action_space.sample()
            observation, reward, terminated, truncated, info = env.step(action)
            
            if terminated or truncated:
                observation, info = env.reset()
    # 环境会自动关闭
```

### 10.2 设置随机种子
```python
import gymnasium as gym
import random
import numpy as np

def set_seeds(seed=42):
    """设置所有随机种子以确保可重现性"""
    random.seed(seed)
    np.random.seed(seed)
    
def reproducible_experiment():
    set_seeds(42)
    
    env = gym.make('CartPole-v1')
    observation, info = env.reset(seed=42)
    
    # 现在实验是可重现的
    for _ in range(100):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        
        if terminated or truncated:
            observation, info = env.reset(seed=42)
    
    env.close()
```

### 10.3 性能监控
```python
import time
import gymnasium as gym

def benchmark_environment(env_name, num_steps=10000):
    """环境性能基准测试"""
    env = gym.make(env_name)
    
    start_time = time.time()
    observation, info = env.reset()
    
    for step in range(num_steps):
        action = env.action_space.sample()
        observation, reward, terminated, truncated, info = env.step(action)
        
        if terminated or truncated:
            observation, info = env.reset()
    
    end_time = time.time()
    
    fps = num_steps / (end_time - start_time)
    print(f"环境: {env_name}")
    print(f"FPS: {fps:.2f}")
    print(f"总时间: {end_time - start_time:.2f}秒")
    
    env.close()

benchmark_environment('CartPole-v1')
```

## 11. 常见问题

### 11.1 安装问题

**Q: 如何解决"No module named 'gymnasium'"错误？**
```bash
# 确保在正确的Python环境中安装
pip install gymnasium

# 或者使用conda
conda install -c conda-forge gymnasium
```

**Q: 如何解决Atari环境安装问题？**
```bash
# 安装Atari依赖
pip install gymnasium[atari]
pip install ale-py[roms]

# 如果仍有问题，可能需要单独安装ROM文件
```

### 11.2 环境使用问题

**Q: 为什么环境运行很慢？**
- 检查是否启用了渲染（render_mode='human'）
- 考虑使用向量化环境提高并行性
- 优化观察和动作的处理

**Q: 如何处理连续动作空间？**
```python
import gymnasium as gym
import numpy as np

env = gym.make('Pendulum-v1')
observation, info = env.reset()

# 连续动作空间需要提供具体的动作值
action = np.array([0.5])  # 在[-2.0, 2.0]范围内
observation, reward, terminated, truncated, info = env.step(action)
```

### 11.3 API变化

**Q: 新版本API有什么变化？**
- `done` 被分解为 `terminated` 和 `truncated`
- `reset()` 现在返回 `(observation, info)`
- `step()` 返回 `(observation, reward, terminated, truncated, info)`

**Q: 如何从旧版本Gym迁移？**
```python
# 旧版本风格
# observation = env.reset()
# observation, reward, done, info = env.step(action)

# 新版本风格
observation, info = env.reset()
observation, reward, terminated, truncated, info = env.step(action)
done = terminated or truncated  # 如果需要旧的done逻辑
```

### 11.4 调试技巧

```python
import gymnasium as gym

def debug_environment(env_name):
    """环境调试辅助函数"""
    env = gym.make(env_name)
    
    print("=== 环境调试信息 ===")
    print(f"环境ID: {env.spec.id}")
    print(f"观察空间: {env.observation_space}")
    print(f"动作空间: {env.action_space}")
    
    # 检查空间类型
    print(f"观察空间类型: {type(env.observation_space)}")
    print(f"动作空间类型: {type(env.action_space)}")
    
    # 测试重置
    try:
        observation, info = env.reset()
        print(f"重置成功: {observation.shape if hasattr(observation, 'shape') else type(observation)}")
    except Exception as e:
        print(f"重置失败: {e}")
    
    # 测试步骤
    try:
        action = env.action_space.sample()
        result = env.step(action)
        print(f"步骤成功: 返回{len(result)}个值")
    except Exception as e:
        print(f"步骤失败: {e}")
    
    env.close()

# 调试示例
debug_environment('CartPole-v1')
```

## 总结

Gymnasium是强化学习研究和开发的强大工具。通过本文档，您应该能够：

1. **理解核心概念**: 掌握环境、智能体、状态、动作、奖励等基本概念
2. **基本使用**: 能够创建环境、执行动作、处理观察和奖励
3. **探索内置环境**: 了解常用环境的特点和使用方法
4. **创建自定义环境**: 根据需要实现自己的强化学习环境
5. **应用高级功能**: 使用包装器、向量化等高级特性
6. **遵循最佳实践**: 编写可维护、可重现的代码
7. **解决常见问题**: 处理安装、使用中遇到的问题

### 进一步学习建议

1. **实践项目**: 选择一个具体问题，用Gymnasium实现解决方案
2. **算法整合**: 结合Stable-Baselines3等RL库进行算法训练
3. **社区参与**: 关注Gymnasium的GitHub仓库和论坛
4. **扩展学习**: 探索更多高级环境和自定义实现

### 参考资源

- [Gymnasium官方文档](https://gymnasium.farama.org/)
- [Gymnasium GitHub仓库](https://github.com/Farama-Foundation/Gymnasium)
- [强化学习教程和示例](https://stable-baselines3.readthedocs.io/)

通过系统学习和实践，您将能够熟练使用Gymnasium进行强化学习研究和开发。

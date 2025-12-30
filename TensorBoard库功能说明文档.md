# TensorBoard库功能说明文档

## 1. TensorBoard简介

TensorBoard是TensorFlow的可视化工具包，用于理解、调试和优化深度学习模型。它提供了丰富的可视化功能，包括损失函数和指标的可视化、模型图结构、权重分布、嵌入向量等。

### 主要特点：
- **实时监控**：训练过程中实时查看损失、准确率等指标
- **模型结构可视化**：查看神经网络的图结构
- **权重分布**：观察模型参数的分布情况
- **图像和音频**：可视化图像、音频数据
- **超参数调优**：比较不同超参数组合的效果

## 2. 安装

```bash
# 使用pip安装
pip install tensorboard

# 或者如果已安装tensorflow，TensorBoard会自动包含
pip install tensorflow
```

## 3. 基本概念

### 3.1 Summary（摘要）
- **Scalar**：标量数据（如损失值、准确率）
- **Histogram**：直方图（如权重分布）
- **Image**：图像数据
- **Audio**：音频数据
- **Text**：文本数据

### 3.2 Log目录
TensorBoard通过读取日志文件来显示数据，所有数据都保存在指定的日志目录中。

## 4. 基本使用方法

### 4.1 创建SummaryWriter

```python
import torch
from torch.utils.tensorboard import SummaryWriter

# 创建SummaryWriter实例
writer = SummaryWriter('runs/experiment_1')

# 使用完后关闭
writer.close()

# 或使用with语句自动关闭
with SummaryWriter('runs/experiment_1') as writer:
    # 记录数据
    pass
```

### 4.2 记录标量数据

```python
import torch
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter('runs/scalar_example')

# 模拟训练过程
for epoch in range(100):
    loss = torch.randn(1)
    accuracy = torch.rand(1)
    
    # 记录损失和准确率
    writer.add_scalar('Loss/Train', loss, epoch)
    writer.add_scalar('Accuracy/Train', accuracy, epoch)

writer.close()
```

### 4.3 启动TensorBoard

```bash
# 在命令行中启动TensorBoard
tensorboard --logdir=runs

# 指定端口
tensorboard --logdir=runs --port=6007

# 启动后在浏览器中访问 http://localhost:6006
```

## 5. 常用功能详解

### 5.1 标量可视化（Scalars）

```python
from torch.utils.tensorboard import SummaryWriter
import numpy as np

writer = SummaryWriter('runs/scalars_demo')

# 记录多个相关指标
for i in range(1000):
    # 模拟训练和验证损失
    train_loss = np.random.random()
    val_loss = train_loss + np.random.random() * 0.1
    
    writer.add_scalar('Loss/Train', train_loss, i)
    writer.add_scalar('Loss/Validation', val_loss, i)
    
    # 使用同一个tag记录多个值
    writer.add_scalars('Loss', {
        'Train': train_loss,
        'Validation': val_loss
    }, i)

writer.close()
```

### 5.2 直方图可视化（Histograms）

```python
import torch
import torch.nn as nn
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter('runs/histogram_demo')

# 创建一个简单的神经网络
model = nn.Sequential(
    nn.Linear(784, 256),
    nn.ReLU(),
    nn.Linear(256, 10)
)

# 记录模型参数分布
for epoch in range(10):
    for name, param in model.named_parameters():
        writer.add_histogram(name, param, epoch)
        if param.grad is not None:
            writer.add_histogram(f'{name}_grad', param.grad, epoch)

writer.close()
```

### 5.3 图像可视化（Images）

```python
import torch
import torchvision
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter('runs/image_demo')

# 记录单张图像
fake_img = torch.randn(3, 224, 224)  # CHW格式
writer.add_image('single_image', fake_img, 0)

# 记录多张图像
fake_imgs = torch.randn(16, 3, 224, 224)  # NCHW格式
img_grid = torchvision.utils.make_grid(fake_imgs)
writer.add_image('image_grid', img_grid, 0)

writer.close()
```

### 5.4 模型结构可视化（Graphs）

```python
import torch
import torch.nn as nn
from torch.utils.tensorboard import SummaryWriter

class SimpleNet(nn.Module):
    def __init__(self):
        super(SimpleNet, self).__init__()
        self.conv1 = nn.Conv2d(1, 6, 5)
        self.pool = nn.MaxPool2d(2, 2)
        self.conv2 = nn.Conv2d(6, 16, 5)
        self.fc1 = nn.Linear(16 * 4 * 4, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, 10)
    
    def forward(self, x):
        x = self.pool(torch.relu(self.conv1(x)))
        x = self.pool(torch.relu(self.conv2(x)))
        x = x.view(-1, 16 * 4 * 4)
        x = torch.relu(self.fc1(x))
        x = torch.relu(self.fc2(x))
        x = self.fc3(x)
        return x

model = SimpleNet()
writer = SummaryWriter('runs/graph_demo')

# 创建一个示例输入
dummy_input = torch.randn(1, 1, 28, 28)

# 记录模型图
writer.add_graph(model, dummy_input)
writer.close()
```

### 5.5 嵌入向量可视化（Embeddings）

```python
import torch
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter('runs/embedding_demo')

# 创建一些嵌入向量
embeddings = torch.randn(100, 50)  # 100个50维向量

# 创建对应的标签
metadata = [f'label_{i}' for i in range(100)]

writer.add_embedding(
    embeddings,
    metadata=metadata,
    tag='word_embeddings'
)

writer.close()
```

## 6. 实际训练示例

### 6.1 完整的训练监控示例

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.tensorboard import SummaryWriter
from torch.utils.data import DataLoader, TensorDataset

# 创建模型
class SimpleClassifier(nn.Module):
    def __init__(self):
        super(SimpleClassifier, self).__init__()
        self.fc1 = nn.Linear(784, 256)
        self.fc2 = nn.Linear(256, 128)
        self.fc3 = nn.Linear(128, 10)
        self.dropout = nn.Dropout(0.2)
    
    def forward(self, x):
        x = x.view(-1, 784)
        x = torch.relu(self.fc1(x))
        x = self.dropout(x)
        x = torch.relu(self.fc2(x))
        x = self.dropout(x)
        x = self.fc3(x)
        return x

def train_with_tensorboard():
    # 设置设备
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
    
    # 创建模型和优化器
    model = SimpleClassifier().to(device)
    optimizer = optim.Adam(model.parameters(), lr=0.001)
    criterion = nn.CrossEntropyLoss()
    
    # 创建TensorBoard writer
    writer = SummaryWriter('runs/training_demo')
    
    # 模拟数据
    X = torch.randn(1000, 784)
    y = torch.randint(0, 10, (1000,))
    dataset = TensorDataset(X, y)
    dataloader = DataLoader(dataset, batch_size=32, shuffle=True)
    
    # 训练循环
    global_step = 0
    for epoch in range(10):
        model.train()
        epoch_loss = 0
        correct = 0
        total = 0
        
        for batch_idx, (data, target) in enumerate(dataloader):
            data, target = data.to(device), target.to(device)
            
            optimizer.zero_grad()
            output = model(data)
            loss = criterion(output, target)
            loss.backward()
            optimizer.step()
            
            # 计算准确率
            pred = output.argmax(dim=1, keepdim=True)
            correct += pred.eq(target.view_as(pred)).sum().item()
            total += target.size(0)
            epoch_loss += loss.item()
            
            # 记录每个batch的损失
            writer.add_scalar('Loss/Batch', loss.item(), global_step)
            global_step += 1
        
        # 记录每个epoch的指标
        avg_loss = epoch_loss / len(dataloader)
        accuracy = 100. * correct / total
        
        writer.add_scalar('Loss/Epoch', avg_loss, epoch)
        writer.add_scalar('Accuracy/Epoch', accuracy, epoch)
        
        # 记录学习率
        writer.add_scalar('Learning_Rate', optimizer.param_groups[0]['lr'], epoch)
        
        # 记录模型参数分布
        for name, param in model.named_parameters():
            writer.add_histogram(f'Parameters/{name}', param, epoch)
            if param.grad is not None:
                writer.add_histogram(f'Gradients/{name}', param.grad, epoch)
        
        print(f'Epoch {epoch}: Loss={avg_loss:.4f}, Accuracy={accuracy:.2f}%')
    
    writer.close()

# 运行训练
train_with_tensorboard()
```

### 6.2 超参数对比

```python
import torch
import torch.nn as nn
from torch.utils.tensorboard import SummaryWriter

def train_with_hyperparams(lr, batch_size, run_name):
    writer = SummaryWriter(f'runs/{run_name}')
    
    # 记录超参数
    hparams = {
        'lr': lr,
        'batch_size': batch_size,
    }
    
    # 模拟训练过程
    final_accuracy = 0
    for epoch in range(50):
        # 模拟损失下降
        loss = 1.0 * (0.95 ** epoch) + torch.randn(1) * 0.01
        accuracy = min(95, epoch * 2 + torch.randn(1) * 5)
        final_accuracy = accuracy
        
        writer.add_scalar('Loss', loss, epoch)
        writer.add_scalar('Accuracy', accuracy, epoch)
    
    # 记录最终结果
    writer.add_hparams(
        hparams,
        {'final_accuracy': final_accuracy, 'final_loss': loss}
    )
    
    writer.close()

# 测试不同超参数组合
hyperparams = [
    (0.001, 32, 'lr_0.001_bs_32'),
    (0.01, 32, 'lr_0.01_bs_32'),
    (0.001, 64, 'lr_0.001_bs_64'),
    (0.01, 64, 'lr_0.01_bs_64'),
]

for lr, bs, name in hyperparams:
    train_with_hyperparams(lr, bs, name)
```

## 7. 高级功能

### 7.1 自定义Scalars面板

```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter('runs/custom_layout')

# 记录数据
for i in range(100):
    writer.add_scalar('Loss/train', torch.randn(1), i)
    writer.add_scalar('Loss/val', torch.randn(1), i)
    writer.add_scalar('Accuracy/train', torch.rand(1), i)
    writer.add_scalar('Accuracy/val', torch.rand(1), i)

# 创建自定义布局
layout = {
    "Training Overview": {
        "Loss": ["Multiline", ["Loss/train", "Loss/val"]],
        "Accuracy": ["Multiline", ["Accuracy/train", "Accuracy/val"]],
    },
}

writer.add_custom_scalars(layout)
writer.close()
```

### 7.2 Profile性能分析

```python
import torch
import torch.nn as nn
from torch.utils.tensorboard import SummaryWriter
import torch.profiler

model = nn.Sequential(
    nn.Linear(1000, 500),
    nn.ReLU(),
    nn.Linear(500, 10)
)

writer = SummaryWriter('runs/profiler_demo')

# 使用profiler
with torch.profiler.profile(
    activities=[
        torch.profiler.ProfilerActivity.CPU,
        torch.profiler.ProfilerActivity.CUDA,
    ],
    schedule=torch.profiler.schedule(wait=1, warmup=1, active=3, repeat=2),
    on_trace_ready=torch.profiler.tensorboard_trace_handler('runs/profiler_demo'),
    record_shapes=True,
    profile_memory=True,
    with_stack=True
) as prof:
    for step in range(10):
        inputs = torch.randn(100, 1000)
        outputs = model(inputs)
        loss = outputs.sum()
        loss.backward()
        prof.step()

writer.close()
```

## 8. 最佳实践

### 8.1 组织日志结构

```python
# 好的做法：使用层次化的tag名称
writer.add_scalar('Loss/Train', train_loss, step)
writer.add_scalar('Loss/Validation', val_loss, step)
writer.add_scalar('Metrics/Accuracy', accuracy, step)
writer.add_scalar('Metrics/F1Score', f1_score, step)

# 使用时间戳区分实验
import datetime
timestamp = datetime.datetime.now().strftime('%Y%m%d_%H%M%S')
writer = SummaryWriter(f'runs/experiment_{timestamp}')
```

### 8.2 内存管理

```python
# 定期flush数据
writer = SummaryWriter('runs/memory_demo')

for i in range(1000):
    writer.add_scalar('metric', i, i)
    
    # 每100步flush一次
    if i % 100 == 0:
        writer.flush()

writer.close()
```

### 8.3 条件记录

```python
# 只在特定条件下记录，避免日志文件过大
log_interval = 10

for step in range(1000):
    # 训练代码...
    
    # 只每隔log_interval步记录一次
    if step % log_interval == 0:
        writer.add_scalar('Loss', loss, step)
```

## 9. 常见问题和解决方案

### 9.1 端口占用问题

```bash
# 查看端口占用情况
netstat -ano | findstr :6006

# 使用不同端口启动
tensorboard --logdir=runs --port=6007
```

### 9.2 日志文件过大

```python
# 定期清理旧日志
import os
import shutil

def clean_old_logs(log_dir, keep_recent=5):
    """保留最近的几个实验日志"""
    subdirs = [d for d in os.listdir(log_dir) if os.path.isdir(os.path.join(log_dir, d))]
    subdirs.sort(key=lambda x: os.path.getctime(os.path.join(log_dir, x)), reverse=True)
    
    for subdir in subdirs[keep_recent:]:
        shutil.rmtree(os.path.join(log_dir, subdir))
```

### 9.3 图像显示问题

```python
# 确保图像数据格式正确
import torchvision.transforms as transforms

# 如果图像值不在[0,1]范围内，需要归一化
transform = transforms.Compose([
    transforms.ToTensor(),  # 转换为tensor并归一化到[0,1]
])

# 或手动归一化
img = (img - img.min()) / (img.max() - img.min())
writer.add_image('normalized_image', img, step)
```

## 10. 总结

TensorBoard是深度学习中不可或缺的可视化工具，主要用途包括：

1. **训练监控**：实时观察损失函数和评估指标的变化
2. **模型理解**：可视化网络结构和参数分布
3. **调试诊断**：发现训练过程中的问题
4. **实验对比**：比较不同模型或超参数的效果
5. **结果展示**：生成专业的训练报告和图表

### 学习建议：
- 从简单的标量记录开始，逐步掌握其他功能
- 在每个项目中都使用TensorBoard来监控训练过程
- 学会合理组织日志结构，便于后续分析
- 利用超参数对比功能来优化模型性能

通过系统学习和实践这些功能，您将能够充分利用TensorBoard来提高深度学习项目的效率和效果。

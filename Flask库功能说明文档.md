
# Flask使用指南

Flask是一个轻量级的Python Web框架，被称为"微框架"，因为它保持核心简单但易于扩展。本文档将详细介绍Flask的常见使用方法和相应的代码示例。

## 目录

1. [快速入门](#1-快速入门)
2. [路由配置](#2-路由配置)
3. [HTTP请求处理](#3-http请求处理)
4. [模板渲染](#4-模板渲染)
5. [静态文件管理](#5-静态文件管理)
6. [请求与响应](#6-请求与响应)
7. [会话管理](#7-会话管理)
8. [错误处理](#8-错误处理)
9. [中间件与钩子](#9-中间件与钩子)
10. [数据库集成](#10-数据库集成)

---

## 1. 快速入门

Flask的安装和基本应用创建非常简单。下面介绍如何开始使用Flask。

### 1.1 安装Flask

```bash
# 使用pip安装Flask
pip install flask

# 验证安装
python -c "import flask; print(flask.__version__)"
```

### 1.2 最简单的Flask应用

```python
from flask import Flask

# 创建Flask应用实例
app = Flask(__name__)

# 定义路由和视图函数
@app.route('/')
def hello_world():
    """返回简单的问候语"""
    return 'Hello, World! 你好，世界！'

# 运行应用
if __name__ == '__main__':
    app.run(debug=True)  # debug=True启用调试模式，代码修改会自动重启
```

### 1.3 应用配置

```python
from flask import Flask

app = Flask(__name__)

# 方式1：直接设置配置
app.config['DEBUG'] = True
app.config['SECRET_KEY'] = 'your-secret-key-here'
app.config['SESSION_COOKIE_NAME'] = 'session'

# 方式2：从配置对象加载
class Config:
    """应用配置类"""
    DEBUG = True
    SECRET_KEY = 'dev-secret-key-12345'
    JSON_AS_ASCII = False  # JSON响应中支持中文

app.config.from_object(Config)

# 方式3：从配置文件加载
# app.config.from_pyfile('config.py')

# 方式4：从环境变量加载
# app.config.from_envvar('FLASK_CONFIG')

@app.route('/config')
def show_config():
    """查看当前配置"""
    return {
        'debug': app.config.get('DEBUG'),
        'secret_key': app.config.get('SECRET_KEY')
    }
```

### 1.4 应用工厂模式

```python
from flask import Flask

def create_app(config_name='development'):
    """创建并配置Flask应用"""
    app = Flask(__name__)

    # 根据配置名称加载不同配置
    if config_name == 'production':
        app.config.update(DEBUG=False, TESTING=False)
    else:
        app.config.update(DEBUG=True, TESTING=True)

    # 注册路由
    @app.route('/')
    def index():
        return f'当前环境: {config_name}'

    return app

# 使用工厂模式创建应用
app = create_app('development')

if __name__ == '__main__':
    app.run()
```

---

## 2. 路由配置

路由是URL到Python函数的映射，Flask提供了灵活的路由配置方式。

### 2.1 基本路由

```python
from flask import Flask

app = Flask(__name__)

# 简单路由
@app.route('/')
def index():
    """首页路由"""
    return '欢迎来到首页'

# 路径参数
@app.route('/user/<username>')
def show_user_profile(username):
    """显示用户资料，username是路径参数"""
    return f'用户: {username}'

# 指定类型的路径参数
@app.route('/post/<int:post_id>')
def show_post(post_id):
    """显示文章，post_id必须是整数"""
    return f'文章ID: {post_id}'

# 浮点数参数
@app.route('/price/<float:price>')
def show_price(price):
    """显示价格，price必须是浮点数"""
    return f'价格: ￥{price:.2f}'

# 多个路径参数
@app.route('/user/<username>/post/<int:post_id>')
def show_user_post(username, post_id):
    """显示用户的特定文章"""
    return f'用户 {username} 的文章 {post_id}'
```

### 2.2 HTTP方法限制

```python
from flask import Flask, request

app = Flask(__name__)

# 限制HTTP方法
@app.route('/login', methods=['GET', 'POST'])
def login():
    """登录页面，支持GET和POST方法"""
    if request.method == 'POST':
        # 处理登录逻辑
        return '处理登录请求'
    else:
        # 显示登录表单
        return '显示登录表单'

# 只允许POST方法
@app.route('/api/data', methods=['POST'])
def process_data():
    """只接受POST请求的数据处理接口"""
    return '数据处理成功'

# RESTful风格的路由
@app.route('/api/users', methods=['GET'])
def get_users():
    """获取用户列表"""
    return {'users': ['Alice', 'Bob']}

@app.route('/api/users', methods=['POST'])
def create_user():
    """创建新用户"""
    return {'message': '用户创建成功'}, 201

@app.route('/api/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    """获取特定用户"""
    return {'user_id': user_id, 'name': 'Alice'}

@app.route('/api/users/<int:user_id>', methods=['PUT'])
def update_user(user_id):
    """更新用户信息"""
    return {'message': f'用户 {user_id} 更新成功'}

@app.route('/api/users/<int:user_id>', methods=['DELETE'])
def delete_user(user_id):
    """删除用户"""
    return {'message': f'用户 {user_id} 删除成功'}
```

### 2.3 路由构建器

```python
from flask import Flask

app = Flask(__name__)

# 使用add_url_rule方法添加路由
def about():
    """关于页面"""
    return '关于我们'

app.add_url_rule('/about', 'about', about)

# 动态添加路由
def dynamic_page(page_name):
    return f'页面: {page_name}'

# 批量添加路由
for page in ['contact', 'help', 'terms']:
    app.add_url_rule(f'/{page}', page, lambda p=page: dynamic_page(p))
```

### 2.4 URL反向构建

```python
from flask import Flask, url_for

app = Flask(__name__)

@app.route('/')
def index():
    """首页"""
    return '首页'

@app.route('/user/<username>')
def profile(username):
    """用户资料页面"""
    return f'用户: {username}'

@app.route('/post/<int:post_id>')
def post(post_id):
    """文章页面"""
    return f'文章ID: {post_id}'

# 在视图函数中使用url_for生成URL
@app.route('/test')
def test_urls():
    """测试URL生成"""
    # 生成相对URL
    home_url = url_for('index')  # -> '/'
    user_url = url_for('profile', username='Alice')  # -> '/user/Alice'
    post_url = url_for('post', post_id=123)  # -> '/post/123'

    # 生成包含外部参数的URL
    search_url = url_for('profile', username='Bob', page=2)  # -> '/user/Bob?page=2'

    return {
        'home': home_url,
        'user': user_url,
        'post': post_url,
        'search': search_url
    }
```

---

## 3. HTTP请求处理

Flask提供了丰富的API来处理HTTP请求的各种信息。

### 3.1 获取请求信息

```python
from flask import Flask, request

app = Flask(__name__)

@app.route('/request-info')
def request_info():
    """获取请求的详细信息"""
    # 获取请求方法
    method = request.method

    # 获取请求URL
    url = request.url
    base_url = request.base_url
    path = request.path

    # 获取请求头
    user_agent = request.headers.get('User-Agent')
    content_type = request.headers.get('Content-Type')

    # 获取客户端信息
    remote_addr = request.remote_addr
    remote_host = request.remote_host

    return {
        'method': method,
        'url': url,
        'base_url': base_url,
        'path': path,
        'user_agent': user_agent,
        'content_type': content_type,
        'remote_addr': remote_addr,
        'remote_host': remote_host
    }
```

### 3.2 处理查询参数

```python
from flask import Flask, request

app = Flask(__name__)

@app.route('/search')
def search():
    """处理查询参数"""
    # 获取单个查询参数
    keyword = request.args.get('keyword', '')  # 默认值为空字符串
    page = request.args.get('page', 1, type=int)  # 指定类型为整数

    # 获取多个同名参数
    tags = request.args.getlist('tags')  # tags=a&tags=b&tags=c

    # 获取所有查询参数
    all_args = request.args.to_dict()

    return {
        'keyword': keyword,
        'page': page,
        'tags': tags,
        'all_args': all_args
    }

# 示例请求：/search?keyword=python&page=2&tags=web&tags=flask
```

### 3.3 处理表单数据

```python
from flask import Flask, request, render_template_string

app = Flask(__name__)

# HTML表单模板
FORM_TEMPLATE = """
<form method="POST" action="/submit">
    <label>用户名: <input type="text" name="username"></label><br><br>
    <label>邮箱: <input type="email" name="email"></label><br><br>
    <label>密码: <input type="password" name="password"></label><br><br>
    <label>
        爱好:
        <input type="checkbox" name="hobbies" value="reading"> 阅读
        <input type="checkbox" name="hobbies" value="gaming"> 游戏
        <input type="checkbox" name="hobbies" value="coding"> 编程
    </label><br><br>
    <button type="submit">提交</button>
</form>
"""

@app.route('/form', methods=['GET', 'POST'])
def handle_form():
    """处理表单数据"""
    if request.method == 'POST':
        # 获取表单字段
        username = request.form.get('username', '')
        email = request.form.get('email', '')
        password = request.form.get('password', '')

        # 获取多选框数据
        hobbies = request.form.getlist('hobbies')

        # 获取所有表单数据
        form_data = request.form.to_dict()

        return {
            'username': username,
            'email': email,
            'hobbies': hobbies,
            'all_data': form_data
        }
    else:
        # GET请求显示表单
        return FORM_TEMPLATE

@app.route('/submit', methods=['POST'])
def submit_form():
    """专门处理表单提交"""
    data = request.form
    return {'status': 'success', 'received_data': data.to_dict()}
```

### 3.4 处理JSON数据

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/api/user', methods=['POST'])
def create_user():
    """处理JSON格式的用户数据"""
    # 检查Content-Type是否为application/json
    if not request.is_json:
        return {'error': '请求必须是JSON格式'}, 400

    # 获取JSON数据
    data = request.get_json()

    # 提取字段
    username = data.get('username')
    email = data.get('email')
    age = data.get('age', 0)

    # 数据验证
    if not username or not email:
        return {'error': '用户名和邮箱不能为空'}, 400

    # 返回创建的用户信息
    return {
        'status': 'success',
        'user': {
            'username': username,
            'email': email,
            'age': age
        }
    }, 201

@app.route('/api/batch', methods=['POST'])
def batch_process():
    """批量处理JSON数组数据"""
    data = request.get_json()

    # 处理JSON数组
    if isinstance(data, list):
        results = []
        for item in data:
            # 处理每个项目
            processed = {
                'original': item,
                'processed': True
            }
            results.append(processed)

        return {
            'status': 'success',
            'count': len(results),
            'results': results
        }

    return {'error': '期望接收JSON数组'}, 400
```

### 3.5 文件上传

```python
from flask import Flask, request, jsonify
from werkzeug.utils import secure_filename
import os

app = Flask(__name__)
app.config['UPLOAD_FOLDER'] = 'uploads'  # 上传文件保存目录
app.config['MAX_CONTENT_LENGTH'] = 16 * 1024 * 1024  # 限制上传文件大小为16MB

# 允许的文件扩展名
ALLOWED_EXTENSIONS = {'txt', 'pdf', 'png', 'jpg', 'jpeg', 'gif', 'doc', 'docx'}

def allowed_file(filename):
    """检查文件扩展名是否允许"""
    return '.' in filename and filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

@app.route('/upload', methods=['POST'])
def upload_file():
    """处理单个文件上传"""
    # 检查请求中是否包含文件
    if 'file' not in request.files:
        return {'error': '没有文件部分'}, 400

    file = request.files['file']

    # 检查是否选择了文件
    if file.filename == '':
        return {'error': '未选择文件'}, 400

    # 验证文件类型
    if file and allowed_file(file.filename):
        # 安全处理文件名
        filename = secure_filename(file.filename)

        # 确保上传目录存在
        os.makedirs(app.config['UPLOAD_FOLDER'], exist_ok=True)

        # 保存文件
        filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
        file.save(filepath)

        return {
            'status': 'success',
            'filename': filename,
            'filepath': filepath
        }, 201

    return {'error': '不允许的文件类型'}, 400

@app.route('/upload/multiple', methods=['POST'])
def upload_multiple_files():
    """处理多个文件上传"""
    if 'files' not in request.files:
        return {'error': '没有文件部分'}, 400

    files = request.files.getlist('files')
    uploaded_files = []

    os.makedirs(app.config['UPLOAD_FOLDER'], exist_ok=True)

    for file in files:
        if file and allowed_file(file.filename):
            filename = secure_filename(file.filename)
            filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
            file.save(filepath)
            uploaded_files.append(filename)

    return {
        'status': 'success',
        'uploaded_count': len(uploaded_files),
        'files': uploaded_files
    }
```

---

## 4. 模板渲染

Flask使用Jinja2模板引擎，可以动态生成HTML页面。

### 4.1 基本模板渲染

```python
from flask import Flask, render_template

app = Flask(__name__)

# 假设templates目录下有index.html文件
@app.route('/')
def index():
    """渲染主页模板"""
    # 传递数据到模板
    return render_template('index.html', title='首页', content='欢迎访问')

# 传递变量到模板
@app.route('/user/<name>')
def user_profile(name):
    """渲染用户资料页面"""
    user = {
        'name': name,
        'age': 25,
        'email': f'{name}@example.com',
        'bio': '这是一段个人简介'
    }
    return render_template('user.html', user=user)

# 传递列表到模板
@app.route('/posts')
def post_list():
    """渲染文章列表页面"""
    posts = [
        {'id': 1, 'title': '第一篇文章', 'author': '张三'},
        {'id': 2, 'title': '第二篇文章', 'author': '李四'},
        {'id': 3, 'title': '第三篇文章', 'author': '王五'}
    ]
    return render_template('posts.html', posts=posts, count=len(posts))
```

### 4.2 模板继承

```python
from flask import Flask, render_template

app = Flask(__name__)

# 基础模板 (base.html)
"""
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}默认标题{% endblock %}</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .header { background: #f0f0f0; padding: 10px; }
        .footer { background: #eee; padding: 10px; margin-top: 20px; }
    </style>
    {% block extra_css %}{% endblock %}
</head>
<body>
    <div class="header">
        <h1>我的网站</h1>
        <nav>
            <a href="/">首页</a>
            <a href="/about">关于</a>
            <a href="/contact">联系</a>
        </nav>
    </div>

    <div class="content">
        {% block content %}{% endblock %}
    </div>

    <div class="footer">
        <p>&copy; 2024 我的网站. {% block footer %}{% endblock %}</p>
    </div>

    {% block extra_js %}{% endblock %}
</body>
</html>
"""

# 继承基础模板的页面 (home.html)
"""
{% extends "base.html" %}

{% block title %}首页 - 我的网站{% endblock %}

{% block content %}
    <h2>欢迎来到首页</h2>
    <p>这是一个使用Flask和Jinja2模板构建的网站。</p>
{% endblock %}
"""

@app.route('/')
def home():
    """首页，使用继承模板"""
    return render_template('home.html')

@app.route('/about')
def about():
    """关于页面"""
    return render_template('about.html')
```

### 4.3 模板过滤器

```python
from flask import Flask, render_template

app = Flask(__name__)

# 自定义模板过滤器
@app.template_filter('reverse')
def reverse_filter(s):
    """反转字符串"""
    return s[::-1]

@app.template_filter('format_date')
def format_date_filter(date, format='%Y-%m-%d'):
    """格式化日期"""
    return date.strftime(format)

@app.template_filter('truncate_chinese')
def truncate_chinese_filter(text, length=10):
    """截断中文字符串"""
    if len(text) <= length:
        return text
    return text[:length] + '...'

# 在模板中使用过滤器
@app.route('/filter-demo')
def filter_demo():
    """演示各种模板过滤器"""
    data = {
        'text': 'Hello Flask 模板',
        'number': 1234.5678,
        'html': '<strong>粗体文字</strong>',
        'items': ['苹果', '香蕉', '橙子'],
        'price': 99.99
    }

    return render_template('filter_demo.html', **data)

# filter_demo.html 示例
"""
{{ text|upper }}              {# 转大写: HELLO FLASK 模板 #}
{{ text|reverse }}            {# 自定义过滤器: 板式模kcalF olleH #}
{{ number|round(2) }}         {# 四舍五入: 1234.57 #}
{{ number|round|int }}        {# 取整: 1235 #}
{{ html|safe }}               {# 渲染HTML (不转义) #}
{{ html|escape }}             {# HTML转义 #}
{{ items|first }}             {# 第一个元素: 苹果 #}
{{ items|last }}              {# 最后一个元素: 橙子 #}
{{ items|length }}            {# 长度: 3 #}
{{ items|join(', ') }}        {# 连接: 苹果, 香蕉, 橙子 #}
{{ price|format_price }}      {# 自定义价格格式 #}
{{ text|truncate_chinese(5) }} {# 截断: Hello F... #}
"""
```

### 4.4 模板中的循环和条件

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/users')
def user_list():
    """用户列表页面，演示模板循环"""
    users = [
        {'name': '张三', 'age': 25, 'role': 'admin'},
        {'name': '李四', 'age': 30, 'role': 'user'},
        {'name': '王五', 'age': 28, 'role': 'user'},
        {'name': '赵六', 'age': 35, 'role': 'moderator'}
    ]
    return render_template('users.html', users=users)

# users.html 示例
"""
<h1>用户列表</h1>

<table>
    <thead>
        <tr>
            <th>序号</th>
            <th>姓名</th>
            <th>年龄</th>
            <th>角色</th>
            <th>操作</th>
        </tr>
    </thead>
    <tbody>
        {% for user in users %}
        <tr class="{% if loop.index % 2 == 0 %}even{% else %}odd{% endif %}">
            <td>{{ loop.index }}</td>
            <td>{{ user.name }}</td>
            <td>{{ user.age }}</td>
            <td>
                {% if user.role == 'admin' %}
                    <span style="color: red;">管理员</span>
                {% elif user.role == 'moderator' %}
                    <span style="color: orange;">版主</span>
                {% else %}
                    普通用户
                {% endif %}
            </td>
            <td>
                <a href="/user/{{ loop.index }}">查看</a>
            </td>
        </tr>
        {% endfor %}
    </tbody>
</table>

<p>总用户数: {{ users|length }}</p>
"""

# 嵌套循环示例
@app.route('/products')
def product_list():
    """产品列表，演示嵌套循环"""
    categories = [
        {
            'name': '电子产品',
            'products': [
                {'name': '手机', 'price': 2999},
                {'name': '电脑', 'price': 5999}
            ]
        },
        {
            'name': '服装',
            'products': [
                {'name': 'T恤', 'price': 99},
                {'name': '裤子', 'price': 199}
            ]
        }
    ]
    return render_template('products.html', categories=categories)
```

---

## 5. 静态文件管理

Flask可以方便地管理和提供静态文件（如CSS、JavaScript、图片等）。

### 5.1 静态文件基本配置

```python
from flask import Flask, send_from_directory

app = Flask(__name__)

# 默认静态文件目录为 static
# 访问方式: http://localhost:5000/static/style.css

# 自定义静态文件目录
app = Flask(__name__, static_folder='assets', static_url_path='/static')

# 自定义静态文件视图函数
@app.route('/media/<path:filename>')
def custom_static(filename):
    """自定义静态文件路由"""
    return send_from_directory('custom_static', filename)

# 多个静态文件目录
@app.route('/uploads/<path:filename>')
def uploaded_files(filename):
    """提供上传的文件"""
    return send_from_directory('uploads', filename)

@app.route('/avatars/<path:filename>')
def avatar_files(filename):
    """提供头像文件"""
    return send_from_directory('static/avatars', filename)
```

### 5.2 在模板中引用静态文件

```python
from flask import Flask, render_template, url_for

app = Flask(__name__)

@app.route('/')
def index():
    """首页，引用静态文件"""
    return render_template('index_with_static.html')

# index_with_static.html 示例
"""
<!DOCTYPE html>
<html>
<head>
    <title>静态文件示例</title>
    {# 使用url_for生成静态文件URL #}
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
    <script src="{{ url_for('static', filename='js/main.js') }}"></script>
</head>
<body>
    <h1>静态文件示例</h1>
    <img src="{{ url_for('static', filename='images/logo.png') }}" alt="Logo">

    {# 也可以使用简写形式 #}
    <link rel="stylesheet" href="{{ '/static/css/style.css' }}">
</body>
</html>
"""
```

### 5.3 文件下载

```python
from flask import Flask, send_file, after_this_request
import os

app = Flask(__name__)

@app.route('/download/<filename>')
def download_file(filename):
    """下载文件"""
    file_path = os.path.join('files', filename)

    # 删除临时文件的钩子
    @after_this_request
    def remove_file(response):
        try:
            os.remove(file_path)
        except Exception as e:
            print(f"删除文件失败: {e}")
        return response

    return send_file(file_path, as_attachment=True)

@app.route('/download/pdf')
def download_pdf():
    """下载生成的PDF文件"""
    # 这里可以动态生成PDF
    pdf_content = b"PDF content here..."

    return send_file(
        io.BytesIO(pdf_content),
        mimetype='application/pdf',
        as_attachment=True,
        download_name='report.pdf'
    )

# 流式下载大文件
@app.route('/download/large')
def download_large():
    """流式下载大文件，避免内存占用过大"""
    def generate():
        with open('large_file.zip', 'rb') as f:
            while True:
                data = f.read(4096)
                if not data:
                    break
                yield data

    return app.response_class(
        generate(),
        mimetype='application/zip',
        headers={'Content-Disposition': 'attachment;filename=large_file.zip'}
    )
```

---

## 6. 请求与响应

Flask提供了灵活的方式来处理请求和构建响应。

### 6.1 响应对象

```python
from flask import Flask, make_response, render_template

app = Flask(__name__)

@app.route('/text')
def text_response():
    """返回纯文本响应"""
    return '这是纯文本响应', 200, {'Content-Type': 'text/plain; charset=utf-8'}

@app.route('/html')
def html_response():
    """返回HTML响应"""
    html = """
    <!DOCTYPE html>
    <html>
    <head><title>HTML响应</title></head>
    <body><h1>这是HTML响应</h1></body>
    </html>
    """
    return html

@app.route('/json')
def json_response():
    """返回JSON响应"""
    data = {
        'status': 'success',
        'message': '操作成功',
        'data': {'id': 1, 'name': '测试数据'}
    }
    return data, 200  # Flask会自动转换为JSON

# 使用make_response创建响应对象
@app.route('/custom')
def custom_response():
    """创建自定义响应"""
    resp = make_response('自定义响应内容')
    resp.status_code = 200
    resp.headers['X-Custom-Header'] = 'Custom Value'
    resp.set_cookie('visited', 'yes')
    return resp

# 使用jsonify返回JSON
from flask import jsonify

@app.route('/api/data')
def api_data():
    """使用jsonify返回JSON"""
    data = {'key': 'value', 'number': 123}
    return jsonify(data), 200

# 设置响应头
@app.route('/with-headers')
def with_headers():
    """设置自定义响应头"""
    response = make_response('带有自定义头的响应')
    response.headers['X-Content-Type-Options'] = 'nosniff'
    response.headers['X-Frame-Options'] = 'DENY'
    response.headers['Access-Control-Allow-Origin'] = '*'
    return response
```

### 6.2 Cookie操作

```python
from flask import Flask, request, make_response

app = Flask(__name__)

# 设置Cookie
@app.route('/set-cookie')
def set_cookie():
    """设置Cookie"""
    resp = make_response('Cookie已设置')
    resp.set_cookie('username', '张三', max_age=3600)  # 1小时后过期
    resp.set_cookie('preferences', 'dark_mode=true', max_age=3600 * 24 * 30)  # 30天
    return resp

# 读取Cookie
@app.route('/get-cookie')
def get_cookie():
    """读取Cookie"""
    username = request.cookies.get('username', '访客')
    preferences = request.cookies.get('preferences', '')

    return {
        'username': username,
        'preferences': preferences
    }

# 删除Cookie
@app.route('/delete-cookie')
def delete_cookie():
    """删除Cookie"""
    resp = make_response('Cookie已删除')
    resp.delete_cookie('username')
    resp.delete_cookie('preferences')
    return resp

# 安全Cookie（需要设置SECRET_KEY）
app.config['SECRET_KEY'] = 'your-secret-key'

@app.route('/set-secure')
def set_secure():
    """设置安全Cookie（使用session）"""
    from flask import session
    session['user_id'] = 123
    session['username'] = '张三'
    return '安全Cookie已设置'

@app.route('/get-secure')
def get_secure():
    """读取安全Cookie"""
    from flask import session
    return {
        'user_id': session.get('user_id'),
        'username': session.get('username')
    }
```

### 6.3 重定向

```python
from flask import Flask, redirect, url_for, request

app = Flask(__name__)

# 基本重定向
@app.route('/old-url')
def old_url():
    """重定向到新URL"""
    return redirect('/new-url')

@app.route('/new-url')
def new_url():
    """新URL"""
    return '这是新的URL'

# 使用url_for进行重定向
@app.route('/redirect-home')
def redirect_home():
    """重定向到首页"""
    return redirect(url_for('home'))

@app.route('/')
def home():
    """首页"""
    return '欢迎来到首页'

# 带参数的重定向
@app.route('/user/<int:user_id>/profile')
def user_profile(user_id):
    """用户资料页"""
    return f'用户 {user_id} 的资料'

@app.route('/redirect-user')
def redirect_user():
    """重定向到用户资料页"""
    return redirect(url_for('user_profile', user_id=123))

# 临时重定向(302) vs 永久重定向(301)
@app.route('/old-page')
def old_page():
    """永久重定向（301）"""
    return redirect(url_for('new_page'), code=301)

@app.route('/new-page')
def new_page():
    """新页面"""
    return '这是新页面'
```

### 6.4 响应状态码

```python
from flask import Flask, jsonify, abort

app = Flask(__name__)

# 成功响应
@app.route('/success')
def success():
    """成功响应"""
    return jsonify({'status': 'success'}), 200

# 创建响应
@app.route('/created')
def created():
    """资源创建成功（201）"""
    return jsonify({'status': 'created', 'id': 123}), 201

# 无内容
@app.route('/no-content')
def no_content():
    """无内容（204）"""
    return '', 204

# 客户端错误
@app.route('/bad-request')
def bad_request():
    """错误请求（400）"""
    return jsonify({'error': '错误请求'}), 400

@app.route('/unauthorized')
def unauthorized():
    """未授权（401）"""
    return jsonify({'error': '未授权'}), 401

@app.route('/forbidden')
def forbidden():
    """禁止访问（403）"""
    return jsonify({'error': '禁止访问'}), 403

@app.route('/not-found')
def not_found():
    """未找到（404）"""
    return jsonify({'error': '资源未找到'}), 404

# 使用abort函数
@app.route('/item/<int:item_id>')
def get_item(item_id):
    """获取项目，不存在时返回404"""
    items = {1: '项目1', 2: '项目2'}

    if item_id not in items:
        abort(404, description=f'项目 {item_id} 不存在')

    return {'id': item_id, 'name': items[item_id]}

# 服务器错误
@app.route('/server-error')
def server_error():
    """服务器错误（500）"""
    return jsonify({'error': '服务器内部错误'}), 500
```

---

## 7. 会话管理

会话（Session）用于在多次请求之间存储用户信息。

### 7.1 基本会话使用

```python
from flask import Flask, session, redirect, url_for, request

app = Flask(__name__)
app.secret_key = 'your-secret-key-change-in-production'  # 必须设置密钥

# 设置会话数据
@app.route('/login')
def login():
    """用户登录，设置会话"""
    session['user_id'] = 123
    session['username'] = '张三'
    session['role'] = 'admin'
    session['logged_in'] = True
    return '登录成功，会话已创建'

# 读取会话数据
@app.route('/profile')
def profile():
    """用户资料页，需要登录"""
    if 'logged_in' not in session:
        return redirect(url_for('login'))

    return {
        'user_id': session.get('user_id'),
        'username': session.get('username'),
        'role': session.get('role')
    }

# 删除会话数据
@app.route('/logout')
def logout():
    """用户登出，清除会话"""
    # 删除特定会话数据
    session.pop('username', None)
    session.pop('user_id', None)

    # 或者清除所有会话数据
    session.clear()

    return '已登出，会话已清除'

# 检查会话是否存在
@app.route('/check')
def check_session():
    """检查会话状态"""
    if 'logged_in' in session:
        return f'已登录，用户: {session.get("username")}'
    else:
        return '未登录'
```

### 7.2 会话配置

```python
from flask import Flask, session
from datetime import timedelta

app = Flask(__name__)

# 会话配置
app.config['SECRET_KEY'] = 'very-secret-key-12345'
app.config['SESSION_COOKIE_NAME'] = 'my_session'  # Cookie名称
app.config['SESSION_COOKIE_HTTPONLY'] = True      # 只能通过HTTP访问
app.config['SESSION_COOKIE_SECURE'] = True        # 仅HTTPS（生产环境）
app.config['SESSION_COOKIE_SAMESITE'] = 'Lax'     # SameSite策略
app.config['PERMANENT_SESSION_LIFETIME'] = timedelta(days=7)  # 永久会话有效期

@app.route('/set-permanent')
def set_permanent():
    """设置永久会话"""
    session.permanent = True  # 使会话永久保存（直到过期）
    session['user'] = '张三'
    return '永久会话已设置'

@app.route('/session-info')
def session_info():
    """显示会话信息"""
    return {
        'permanent': session.permanent,
        'user': session.get('user'),
        'cookie_name': app.config['SESSION_COOKIE_NAME']
    }
```

### 7.3 Flash消息

```python
from flask import Flask, flash, redirect, url_for, render_template_string, get_flashed_messages

app = Flask(__name__)
app.secret_key = 'flash-secret-key'

# 设置Flash消息
@app.route('/success-operation')
def success_operation():
    """操作成功，显示成功消息"""
    flash('操作成功完成！', 'success')
    flash('数据已保存到数据库。', 'success')
    return redirect(url_for('show_messages'))

@app.route('/error-operation')
def error_operation():
    """操作失败，显示错误消息"""
    flash('操作失败，请重试。', 'error')
    flash('数据库连接超时。', 'error')
    return redirect(url_for('show_messages'))

@app.route('/messages')
def show_messages():
    """显示Flash消息"""
    success_messages = get_flashed_messages(category_filter=['success'])
    error_messages = get_flashed_messages(category_filter=['error'])

    html = '<h1>消息列表</h1>'

    if success_messages:
        html += '<h2>成功消息</h2><ul>'
        for msg in success_messages:
            html += f'<li style="color: green;">{msg}</li>'
        html += '</ul>'

    if error_messages:
        html += '<h2>错误消息</h2><ul>'
        for msg in error_messages:
            html += f'<li style="color: red;">{msg}</li>'
        html += '</ul>'

    return html

# 在模板中使用Flash消息
FLASH_TEMPLATE = """
{% with messages = get_flashed_messages(with_categories=true) %}
  {% if messages %}
    {% for category, message in messages %}
      <div class="alert alert-{{ category }}">
        {{ message }}
      </div>
    {% endfor %}
  {% endif %}
{% endwith %}
"""

@app.route('/template-flash')
def template_flash():
    """在模板中显示Flash消息"""
    return render_template_string(FLASH_TEMPLATE)
```

### 7.4 会话接口示例

```python
from flask import Flask, session, render_template_string, redirect, url_for, request

app = Flask(__name__)
app.secret_key = 'auth-demo-secret'

# 简单的用户数据库
users_db = {
    'zhangsan': {'password': '123456', 'name': '张三'},
    'lisi': {'password': 'abcdef', 'name': '李四'}
}

LOGIN_FORM = """
<form method="POST">
    <label>用户名: <input type="text" name="username"></label><br>
    <label>密码: <input type="password" name="password"></label><br>
    <button type="submit">登录</button>
</form>
"""

@app.route('/login', methods=['GET', 'POST'])
def login():
    """登录处理"""
    if request.method == 'POST':
        username = request.form.get('username')
        password = request.form.get('password')

        # 验证用户
        if username in users_db and users_db[username]['password'] == password:
            session['username'] = username
            session['name'] = users_db[username]['name']
            flash(f'欢迎回来，{users_db[username]["name"]}！', 'success')
            return redirect(url_for('dashboard'))
        else:
            flash('用户名或密码错误！', 'error')

    return render_template_string(LOGIN_FORM)

@app.route('/dashboard')
def dashboard():
    """仪表板页面（需要登录）"""
    if 'username' not in session:
        flash('请先登录！', 'warning')
        return redirect(url_for('login'))

    return f"""
    <h1>欢迎，{session['name']}！</h1>
    <p>这是您的仪表板</p>
    <a href="/logout">登出</a>
    """

@app.route('/logout')
def logout():
    """登出"""
    username = session.get('name', '用户')
    session.clear()
    flash(f'{username}，您已成功登出！', 'info')
    return redirect(url_for('login'))
```

---

## 8. 错误处理

Flask提供了强大的错误处理机制，可以自定义错误页面和处理逻辑。

### 8.1 基本错误处理

```python
from flask import Flask, render_template_string

app = Flask(__name__)

# 自定义404错误页面
@app.errorhandler(404)
def page_not_found(error):
    """处理404错误"""
    return render_template_string('''
    <h1>404 - 页面未找到</h1>
    <p>抱歉，您访问的页面不存在。</p>
    <a href="/">返回首页</a>
    '''), 404

# 自定义500错误页面
@app.errorhandler(500)
def internal_server_error(error):
    """处理500错误"""
    return render_template_string('''
    <h1>500 - 服务器内部错误</h1>
    <p>服务器出现了一些问题，请稍后再试。</p>
    '''), 500

# 自定义403错误页面
@app.errorhandler(403)
def forbidden(error):
    """处理403错误"""
    return render_template_string('''
    <h1>403 - 禁止访问</h1>
    <p>您没有权限访问此页面。</p>
    '''), 403

# 自定义400错误页面
@app.errorhandler(400)
def bad_request(error):
    """处理400错误"""
    return {'error': '错误请求', 'message': str(error)}, 400

# 测试路由
@app.route('/test-404')
def test_404():
    """触发404错误"""
    from flask import abort
    abort(404)

@app.route('/test-500')
def test_500():
    """触发500错误"""
    1 / 0  # 这会引发ZeroDivisionError，导致500错误
```

### 8.2 异常处理

```python
from flask import Flask, jsonify
import logging

app = Flask(__name__)

# 配置日志
logging.basicConfig(level=logging.ERROR)
logger = logging.getLogger(__name__)

# 自定义异常类
class ValidationError(Exception):
    """数据验证错误"""
    pass

class NotFoundError(Exception):
    """资源未找到错误"""
    pass

# 处理自定义异常
@app.errorhandler(ValidationError)
def handle_validation_error(error):
    """处理验证错误"""
    return jsonify({
        'error': '验证失败',
        'message': str(error)
    }), 400

@app.errorhandler(NotFoundError)
def handle_not_found_error(error):
    """处理未找到错误"""
    return jsonify({
        'error': '资源未找到',
        'message': str(error)
    }), 404

# 处理通用异常
@app.errorhandler(Exception)
def handle_exception(error):
    """处理所有未捕获的异常"""
    logger.error(f"未处理的异常: {error}", exc_info=True)

    return jsonify({
        'error': '服务器内部错误',
        'message': '发生了意外错误'
    }), 500

# 使用自定义异常的路由
@app.route('/user/<int:user_id>')
def get_user(user_id):
    """获取用户信息"""
    users = {1: '张三', 2: '李四'}

    if user_id < 1:
        raise ValidationError('用户ID必须大于0')

    if user_id not in users:
        raise NotFoundError(f'用户 {user_id} 不存在')

    return {'id': user_id, 'name': users[user_id]}
```

### 8.3 JSON API错误响应

```python
from flask import Flask, jsonify, request
from werkzeug.exceptions import HTTPException

app = Flask(__name__)

# 统一的错误响应格式
def make_error_response(status_code, message, details=None):
    """创建统一的错误响应"""
    response = {
        'status': 'error',
        'status_code': status_code,
        'message': message
    }

    if details:
        response['details'] = details

    return jsonify(response), status_code

# 全局错误处理器
@app.errorhandler(HTTPException)
def handle_http_exception(e):
    """处理HTTP异常"""
    return make_error_response(e.code, e.name)

@app.errorhandler(Exception)
def handle_generic_exception(e):
    """处理通用异常"""
    if app.debug:
        # 调试模式下返回详细错误信息
        return make_error_response(500, str(e), {
            'type': type(e).__name__
        })
    else:
        # 生产模式下返回通用错误信息
        return make_error_response(500, '服务器内部错误')

# API路由示例
@app.route('/api/user', methods=['POST'])
def create_user():
    """创建用户API"""
    data = request.get_json()

    if not data:
        return make_error_response(400, '请求体不能为空')

    username = data.get('username')
    if not username:
        return make_error_response(400, '用户名不能为空', {
            'field': 'username'
        })

    if len(username) < 3:
        return make_error_response(400, '用户名至少需要3个字符', {
            'field': 'username',
            'min_length': 3,
            'actual_length': len(username)
        })

    return {
        'status': 'success',
        'message': '用户创建成功',
        'user': {'id': 1, 'username': username}
    }, 201
```

### 8.4 调试模式

```python
from flask import Flask

app = Flask(__name__)

# 调试模式配置
app.config['DEBUG'] = True
# 或者在运行时设置: app.run(debug=True)

# 调试模式下的功能
# 1. 交互式调试器：出错时显示堆栈跟踪
# 2. 自动重载：代码修改后自动重启服务器
# 3. 详细错误信息：显示完整的错误堆栈

# 生产环境配置
class ProductionConfig:
    """生产环境配置"""
    DEBUG = False
    TESTING = False
    # 不要在生产环境使用DEBUG=True

# 开发环境配置
class DevelopmentConfig:
    """开发环境配置"""
    DEBUG = True
    TESTING = False

# 使用配置
app.config.from_object(DevelopmentConfig)

if __name__ == '__main__':
    # 开发环境使用debug=True
    app.run(debug=True)

    # 生产环境应该使用WSGI服务器
    # 如 Gunicorn、uWSGI 等
```

---

## 9. 中间件与钩子

Flask提供了请求前后的钩子函数，可以在请求的不同阶段执行代码。

### 9.1 请求钩子

```python
from flask import Flask, request, g, session
import time
import logging

app = Flask(__name__)
app.secret_key = 'hooks-secret'

# before_first_request: 第一个请求之前执行（仅执行一次）
@app.before_first_request
def before_first_request():
    """在第一个请求之前执行"""
    print('这是第一个请求，初始化应用...')
    # 可以在这里进行初始化操作，如创建数据库表等

# before_request: 每个请求之前执行
@app.before_request
def before_request():
    """在每个请求之前执行"""
    # 记录请求开始时间
    g.start_time = time.time()

    # 打印请求信息
    print(f'请求: {request.method} {request.path}')

    # 身份验证检查
    if request.path not in ['/login', '/register'] and 'user_id' not in session:
        # 某些页面需要登录
        pass

# after_request: 每个请求之后执行（如果没有异常）
@app.after_request
def after_request(response):
    """在每个请求之后执行"""
    # 计算请求处理时间
    if hasattr(g, 'start_time'):
        duration = time.time() - g.start_time
        response.headers['X-Response-Time'] = f'{duration:.3f}s'
        print(f'请求处理时间: {duration:.3f}秒')

    # 添加自定义响应头
    response.headers['X-App-Version'] = '1.0.0'

    return response

# teardown_request: 每个请求之后执行（即使有异常）
@app.teardown_request
def teardown_request(exception=None):
    """请求清理工作"""
    if exception:
        print(f'请求异常: {exception}')

    # 关闭数据库连接等清理工作
    print('请求清理完成')

# teardown_appcontext: 应用上下文 teardown
@app.teardown_appcontext
def teardown_db(exception=None):
    """清理数据库连接"""
    # 获取存储在g中的数据库连接并关闭
    db = g.pop('db', None)
    if db is not None:
        db.close()

@app.route('/')
def index():
    """首页"""
    return '首页'

@app.route('/api/data')
def api_data():
    """API接口"""
    return {'data': 'some data'}
```

### 9.2 自定义装饰器

```python
from flask import Flask, session, redirect, url_for, request, jsonify
from functools import wraps
import time

app = Flask(__name__)
app.secret_key = 'decorator-secret'

# 登录验证装饰器
def login_required(f):
    """验证用户是否登录的装饰器"""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if 'user_id' not in session:
            return redirect(url_for('login', next=request.url))
        return f(*args, **kwargs)
    return decorated_function

# 角色验证装饰器
def role_required(role):
    """验证用户角色的装饰器"""
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            if 'role' not in session or session['role'] != role:
                return '权限不足', 403
            return f(*args, **kwargs)
        return decorated_function
    return decorator

# API认证装饰器
def api_auth_required(f):
    """API认证装饰器"""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        # 从请求头获取token
        token = request.headers.get('Authorization')

        if not token or not token.startswith('Bearer '):
            return jsonify({'error': '未授权'}), 401

        # 验证token
        token_value = token.split(' ')[1]
        if token_value != 'valid-token':
            return jsonify({'error': '无效的token'}), 401

        return f(*args, **kwargs)
    return decorated_function

# 性能监控装饰器
def monitor_performance(f):
    """监控函数执行时间的装饰器"""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        start_time = time.time()
        result = f(*args, **kwargs)
        end_time = time.time()
        print(f'{f.__name__} 执行时间: {end_time - start_time:.4f}秒')
        return result
    return decorated_function

# 使用装饰器的路由示例
@app.route('/')
def index():
    """首页，无需登录"""
    return '首页'

@app.route('/login')
def login():
    """登录页面"""
    session['user_id'] = 123
    session['role'] = 'admin'
    return '登录成功'

@app.route('/dashboard')
@login_required
def dashboard():
    """仪表板，需要登录"""
    return '仪表板页面'

@app.route('/admin')
@login_required
@role_required('admin')
def admin():
    """管理员页面，需要管理员角色"""
    return '管理员页面'

@app.route('/api/data')
@api_auth_required
@monitor_performance
def api_data():
    """API接口，需要认证"""
    return {'data': 'sensitive data', 'timestamp': time.time()}
```

### 9.3 请求上下文

```python
from flask import Flask, g, request
import sqlite3

app = Flask(__name__)

# 数据库连接配置
DATABASE = 'database.db'

def get_db():
    """获取数据库连接"""
    if 'db' not in g:
        g.db = sqlite3.connect(DATABASE)
        g.db.row_factory = sqlite3.Row
    return g.db

@app.teardown_appcontext
def close_db(error):
    """关闭数据库连接"""
    db = g.pop('db', None)
    if db is not None:
        db.close()

# 使用g对象存储请求数据
@app.before_request
def load_user_data():
    """加载用户数据到g对象"""
    # 假设从session获取用户ID
    user_id = 1  # 实际应从session获取

    # 将用户数据存储到g对象
    g.user_id = user_id
    g.user_name = '张三'
    g.user_role = 'admin'

@app.route('/')
def index():
    """访问g对象中的数据"""
    return {
        'user_id': g.user_id,
        'user_name': g.user_name,
        'user_role': g.user_role
    }

# 在模板中使用g对象
@app.route('/profile')
def profile():
    """使用g对象的模板"""
    return f"""
    <h1>用户资料</h1>
    <p>用户名: {{ g.user_name }}</p>
    <p>角色: {{ g.user_role }}</p>
    """
```

---

## 10. 数据库集成

Flask可以与多种数据库集成，最常用的是使用Flask-SQLAlchemy扩展。

### 10.1 使用Flask-SQLAlchemy

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)

# 数据库配置
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///site.db'  # SQLite数据库
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False  # 关闭事件通知系统

# 创建数据库实例
db = SQLAlchemy(app)

# 定义模型
class User(db.Model):
    """用户模型"""
    __tablename__ = 'users'

    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password = db.Column(db.String(120), nullable=False)
    created_at = db.Column(db.DateTime, default=db.func.current_timestamp())

    # 关系
    posts = db.relationship('Post', backref='author', lazy=True)

    def __repr__(self):
        return f'<User {self.username}>'

class Post(db.Model):
    """文章模型"""
    __tablename__ = 'posts'

    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(120), nullable=False)
    content = db.Column(db.Text, nullable=False)
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False)
    created_at = db.Column(db.DateTime, default=db.func.current_timestamp())

    def __repr__(self):
        return f'<Post {self.title}>'

# 创建数据库表
with app.app_context():
    db.create_all()

# 路由示例
@app.route('/create-user')
def create_user():
    """创建用户"""
    new_user = User(
        username='张三',
        email='zhangsan@example.com',
        password='hashed_password'
    )
    db.session.add(new_user)
    db.session.commit()

    return f'用户创建成功: {new_user.username}'

@app.route('/users')
def get_users():
    """获取所有用户"""
    users = User.query.all()
    users_list = [{'id': u.id, 'username': u.username, 'email': u.email} for u in users]
    return {'users': users_list}

@app.route('/user/<int:user_id>')
def get_user(user_id):
    """获取单个用户"""
    user = User.query.get_or_404(user_id)
    return {
        'id': user.id,
        'username': user.username,
        'email': user.email
    }
```

### 10.2 数据库查询操作

```python
from flask import Flask, jsonify
from flask_sqlalchemy import SQLAlchemy
from sqlalchemy import or_, and_

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///site.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

# 假设已有User模型
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), nullable=False)
    email = db.Column(db.String(120), nullable=False)
    age = db.Column(db.Integer)

# 基本查询
@app.route('/query/basic')
def basic_query():
    """基本查询示例"""
    # 获取所有记录
    all_users = User.query.all()

    # 获取第一条记录
    first_user = User.query.first()

    # 通过ID获取
    user = User.query.get(1)

    # 统计记录数
    count = User.query.count()

    return {
        'all_users': len(all_users),
        'first_user': first_user.username if first_user else None,
        'count': count
    }

# 条件查询
@app.route('/query/filter')
def filter_query():
    """条件查询示例"""
    # 等于
    users = User.query.filter_by(username='张三').all()

    # 多条件
    users = User.query.filter_by(username='张三', age=25).all()

    # 使用filter
    users = User.query.filter(User.age > 20).all()

    # 多个条件
    users = User.query.filter(User.age > 20, User.username.like('张%')).all()

    # 使用or
    users = User.query.filter(or_(User.username == '张三', User.username == '李四')).all()

    # 使用and
    users = User.query.filter(and_(User.age > 20, User.age < 30)).all()

    return {'count': len(users)}

# 排序和分页
@app.route('/query/sort')
def sort_query():
    """排序和分页示例"""
    # 升序排序
    users = User.query.order_by(User.age).all()

    # 降序排序
    users = User.query.order_by(User.age.desc()).all()

    # 多字段排序
    users = User.query.order_by(User.age.desc(), User.username).all()

    # 限制数量
    users = User.query.limit(10).all()

    # 偏移
    users = User.query.offset(10).limit(10).all()  # 分页

    # 分页辅助
    page = 1
    per_page = 10
    pagination = User.query.paginate(page=page, per_page=per_page)
    users = pagination.items

    return {
        'users': [{'username': u.username} for u in users],
        'total': pagination.total,
        'pages': pagination.pages
    }

# 聚合查询
@app.route('/query/aggregate')
def aggregate_query():
    """聚合查询示例"""
    # 统计
    count = db.session.query(db.func.count(User.id)).scalar()

    # 平均值
    avg_age = db.session.query(db.func.avg(User.age)).scalar()

    # 最大值和最小值
    max_age = db.session.query(db.func.max(User.age)).scalar()
    min_age = db.session.query(db.func.min(User.age)).scalar()

    # 求和
    total_age = db.session.query(db.func.sum(User.age)).scalar()

    return {
        'count': count,
        'avg_age': round(avg_age, 2) if avg_age else 0,
        'max_age': max_age,
        'min_age': min_age,
        'total_age': total_age
    }
```

### 10.3 数据库更新和删除

```python
from flask import Flask, jsonify
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///site.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), nullable=False)
    email = db.Column(db.String(120), nullable=False)

# 更新数据
@app.route('/update/<int:user_id>')
def update_user(user_id):
    """更新用户"""
    user = User.query.get_or_404(user_id)

    # 方式1：修改属性后提交
    user.username = '新用户名'
    user.email = 'newemail@example.com'
    db.session.commit()

    # 方式2：批量更新
    User.query.filter_by(id=user_id).update({
        'username': '更新的用户名',
        'email': 'updated@example.com'
    })
    db.session.commit()

    return {'message': '用户更新成功'}

# 删除数据
@app.route('/delete/<int:user_id>')
def delete_user(user_id):
    """删除用户"""
    user = User.query.get_or_404(user_id)

    # 方式1：删除对象
    db.session.delete(user)
    db.session.commit()

    # 方式2：批量删除
    User.query.filter_by(id=user_id).delete()
    db.session.commit()

    return {'message': '用户删除成功'}

# 批量操作
@app.route('/batch')
def batch_operations():
    """批量操作示例"""
    # 批量插入
    users = [
        User(username='user1', email='user1@example.com'),
        User(username='user2', email='user2@example.com'),
        User(username='user3', email='user3@example.com')
    ]
    db.session.bulk_save_objects(users)
    db.session.commit()

    # 批量更新
    User.query.filter(User.username.like('user%')).update(
        {'email': 'newemail@example.com'},
        synchronize_session=False
    )
    db.session.commit()

    # 批量删除
    User.query.filter(User.username.like('user%')).delete(
        synchronize_session=False
    )
    db.session.commit()

    return {'message': '批量操作完成'}
```

### 10.4 事务处理

```python
from flask import Flask, jsonify
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///site.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)

class Account(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), nullable=False)
    balance = db.Column(db.Float, default=0.0)

# 事务示例：转账操作
@app.route('/transfer/<int:from_id>/<int:to_id>/<float:amount>')
def transfer_money(from_id, to_id, amount):
    """转账操作（使用事务）"""
    try:
        # 开启事务
        # 查询账户
        from_account = Account.query.get_or_404(from_id)
        to_account = Account.query.get_or_404(to_id)

        # 检查余额
        if from_account.balance < amount:
            return {'error': '余额不足'}, 400

        # 执行转账
        from_account.balance -= amount
        to_account.balance += amount

        # 提交事务
        db.session.commit()

        return {
            'message': '转账成功',
            'from_balance': from_account.balance,
            'to_balance': to_account.balance
        }

    except Exception as e:
        # 发生错误时回滚
        db.session.rollback()
        return {'error': f'转账失败: {str(e)}'}, 500

# 使用上下文管理器的事务
@app.route('/safe-transfer/<int:from_id>/<int:to_id>/<float:amount>')
def safe_transfer(from_id, to_id, amount):
    """使用上下文管理器的安全转账"""
    # 嵌套事务示例
    try:
        # 外层事务
        with db.session.begin_nested():
            from_account = Account.query.get_or_404(from_id)
            to_account = Account.query.get_or_404(to_id)

            if from_account.balance < amount:
                raise ValueError('余额不足')

            from_account.balance -= amount
            to_account.balance += amount

            # 如果一切正常，自动提交
            db.session.commit()

        return {'message': '转账成功'}

    except Exception as e:
        # 自动回滚
        db.session.rollback()
        return {'error': str(e)}, 500
```

---

## 总结

本文档详细介绍了Flask框架的主要功能和使用方法：

### 核心概念
- **快速入门**：Flask的安装、配置和基本应用创建
- **路由配置**：灵活的路由定义和HTTP方法控制
- **请求处理**：获取请求数据、表单处理、JSON数据和文件上传

### 模板与响应
- **模板渲染**：使用Jinja2模板引擎动态生成HTML
- **静态文件**：管理和提供CSS、JavaScript、图片等静态资源
- **响应处理**：构建各种类型的响应，包括JSON、重定向和文件下载

### 高级功能
- **会话管理**：使用Session和Flash消息管理用户状态
- **错误处理**：自定义错误页面和异常处理机制
- **中间件钩子**：请求前后的钩子函数和自定义装饰器
- **数据库集成**：使用Flask-SQLAlchemy进行数据库操作

### 最佳实践建议

1. **配置管理**：使用配置类或配置文件，不要硬编码配置
2. **安全性**：设置安全的SECRET_KEY，使用HTTPS，验证用户输入
3. **错误处理**：提供友好的错误页面，记录错误日志
4. **数据库**：使用ORM避免SQL注入，正确使用事务
5. **项目结构**：对于大型项目，使用蓝图(Blueprint)组织代码
6. **部署**：生产环境使用专业的WSGI服务器（如Gunicorn、uWSGI）

Flask的微框架特性使其轻量灵活，同时通过扩展可以实现强大功能。建议从简单的项目开始，逐步掌握Flask的核心概念和最佳实践。

Python 后端开发需要准备的**核心知识、工具和技能**可以拆解为以下几个层次，从基础到进阶，帮你系统化准备：

### **二、Web 框架与 API 开发**

1. **至少精通一个主流框架**： **Django**：适合快速构建全功能应用，自带 ORM、Admin 后台、用户认证等，学习其 MTV 模式。 **Flask/FastAPI**：轻量级/高性能，更适合微服务、API 开发，需要自己组装组件，对理解 HTTP 和 RESTful 设计更深入。
2. **核心能力**： **路由、视图、中间件**。 **请求/响应处理、表单验证、序列化**。 **RESTful API 设计与开发**，了解 OpenAPI/Swagger 规范。 认证与授权：Session/Cookie、JWT、OAuth2.0。

------

### **三、数据存储与处理**

1. **数据库**： **关系型数据库**：**MySQL** 或 **PostgreSQL**。必须懂 SQL 语言、索引优化、事务、锁机制。 **ORM 工具**：Django ORM、SQLAlchemy。会写原生 SQL，也要会用 ORM 高效操作。 **NoSQL**：根据场景了解 **Redis**（缓存/消息队列）、**MongoDB**（文档存储）。
2. **数据缓存**：Redis 的常用数据结构、持久化、主从复制、集群模式。

------

### **四、系统设计与架构**

1. **代码与项目结构**：模块化设计，理解 MVC/MVT/分层架构。
2. **API 设计**：RESTful 原则、版本管理、限流、降级、文档化。
3. **常用设计模式**：工厂、单例、观察者、策略等，并在 Python 中实现。
4. **微服务基础概念**：服务拆分、通信（RPC/gRPC、消息队列）、服务发现、配置中心。

------

### **五、网络、并发与性能**

1. **网络基础**：HTTP/HTTPS、TCP/IP、WebSocket 协议，了解状态码、Header、Cookie/Session。
2. **并发编程**：多线程、多进程、协程。掌握 `asyncio`在 I/O 密集型场景的应用。
3. **性能优化**：数据库查询优化、缓存应用、代码性能分析、异步任务。

------

### **六、常用组件与工具**

1. **消息队列**：RabbitMQ、Kafka 的基本使用，解耦和削峰填谷。
2. **搜索引擎**：Elasticsearch 基础。
3. **容器化**：Docker 的基本使用，能编写 Dockerfile，docker-compose 编排多服务。
4. **测试**：单元测试、集成测试。框架：`pytest`、`unittest`。Mock 技术。
5. **代码管理**：Git 的熟练使用。

------

### **七、部署与运维**

1. **Linux 基础**：常用命令、进程管理、文件权限、shell 脚本。
2. **Web 服务器**：Nginx 配置（反向代理、负载均衡、静态文件）。
3. **WSGI/ASGI 服务器**：Gunicorn、Uvicorn。
4. **部署**：传统部署、Docker 部署。
5. **监控与日志**：ELK/EFK 栈、Prometheus、Sentry 等基础概念。

------

### **八、开发流程与软技能**

1. **开发流程**：Git 分支模型、Code Review、CI/CD 概念。
2. **文档编写**：API 文档、技术方案设计文档。
3. **问题排查**：熟练使用日志、调试工具定位问题。

------

### **学习路径建议**

1. **第一阶段**：Python 核心 → HTTP 协议与网络基础 → Flask/Django 入门，做一个简单的博客系统（含 CRUD）。
2. **第二阶段**：数据库（SQL + ORM）→ 缓存 Redis → 异步任务（Celery）。
3. **第三阶段**：Linux 与 Nginx → Docker → 项目部署上线。
4. **第四阶段**：消息队列 → 微服务概念 → 系统设计、性能优化、高并发处理。

### **项目实践**

理论结合实践，**做项目是关键**。例如：

- 个人博客系统
- RESTful API 服务（如电商商品/订单 API）
- 爬虫 + 数据展示平台
- 实时聊天应用（WebSocket）

### **求职准备**

- 刷题：LeetCode 掌握常见数据结构和算法。
- 深入理解 1-2 个做过的项目，能清晰阐述技术选型、难点和解决方案。
- 了解目标公司的技术栈，针对性准备。

**保持持续学习**，关注 Python 社区和新技术趋势。祝你顺利！





------

# **一、编程基础与核心语言（Python 精通）**

1. **Python 语言本身**： 语法基础：数据类型、控制流、函数、类与对象、模块与包。 核心特性：装饰器、生成器、迭代器、上下文管理器、`*args`/`**kwargs`。 高级主题：元类、描述符、`asyncio`协程。
2. **Python 标准库**： 熟练掌握：`os`/`sys`、`json`/`pickle`、`collections`、`itertools`、`datetime`、`re`等。



## 可变对象和不可变对象

在 Python 中，**可变对象 (mutable)** 和 **不可变对象 (immutable)** 是两类核心的数据类型，它们的区别主要体现在**对象的值是否可以在原地被修改**。这个区别会直接影响到赋值、参数传递、内存管理等行为。

核心区别

| 特性         | 不可变对象 (Immutable)                                       | 可变对象 (Mutable)                                           |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **定义**     | 对象创建后，其值（或内部状态）**无法被改变**。               | 对象创建后，其值（或内部状态）**可以被改变**。               |
| **常见类型** | `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`, `bool` | `list`, `dict`, `set`, `bytearray`, 用户自定义的类（通常）   |
| **赋值行为** | 变量名存储的是**对象的引用**。修改变量（如重新赋值）实际上是让变量指向一个新对象。 | 变量名存储的是**对象的引用**。可以通过方法（如`.append()`）修改对象内容，而不改变引用本身。 |
| **参数传递** | Python 参数传递是“**对象引用传递**”。 对于不可变对象，函数内部对形参的修改（如重新赋值）**不会影响**外部实参指向的对象。 | Python 参数传递是“**对象引用传递**”。 对于可变对象，函数内部可以通过方法（如 `.append()`）修改形参所指向的对象内容，**会影响**外部实参。 |
| **哈希性**   | 可哈希，可作为字典的**键**或集合的**元素**。                 | 不可哈希，**不能**作为字典的键或集合的元素。                 |

- **快速记忆**：常见的“基本数据类型”通常是不可变的，而“容器数据类型”通常是可变的（除了 `tuple`和 `frozenset`这两个特殊的不可变容器）。

使用注意与技巧

1. **性能与内存**：不可变对象通常更安全，可以被缓存和重用（如小整数池）。可变对象在频繁修改时效率更高。
2. **字典键**：只有不可变对象才能作为字典的键。如果你想用“列表”作为键，可以将其转换为元组 `tuple(list_obj)`。
3. **默认参数陷阱**： `def bad_append(item, my_list=[]):  # 默认参数是可变对象，在函数定义时就被创建    my_list.append(item)    return my_list print(bad_append(1))  # [1] print(bad_append(2))  # [1, 2] ！！！而不是期望的 [2]，因为两次调用共享了同一个默认列表 # 正确做法：使用不可变对象 None 作为默认值 def good_append(item, my_list=None):    if my_list is None:        my_list = []    my_list.append(item)    return my_list`

**总结**：理解可变与不可变，关键在于理解 **“变量是标签，对象是盒子”** 的隐喻。不可变对象是“上锁的盒子”，内容一旦固定就不能变，想“改变”它就只能换个新盒子。可变对象是“没上锁的盒子”，可以随意改变里面的内容，而贴在上面的标签（变量名）可以一直不变。







## 深浅拷贝

默认创建的**浅拷贝**

1.列表的切片

2.列表、字典、集合、copy模块的 `.copy()`

3.内置的 `list()`, `dict()`, `set()`构造函数

4.推导式

```Python
a = [{'x': 1}, {'y': 2}]
b = [item for item in a]  # 浅拷贝，b[0]和a[0]是同一个字典
b[0]['x'] = 99
print(a[0]['x'])  # 输出：99
```

在Python中，**几乎所有内置的复制操作默认都是浅拷贝**。只有当你**显式**使用`copy.deepcopy()`时，才会进行深拷贝。这是因为深拷贝可能很昂贵（性能、内存），且可能因循环引用导致无限递归，所以不是默认行为。



### 浅拷贝和赋值操作的区别

=是“引用绑定”（不拷贝），

 浅拷贝是“创建一个新的对象，但内部元素仍是引用“



## map

map对象是 Python 中的一个惰性求值迭代器

**核心特性**

1. 惰性计算 内存占用小
1. 使用时计算
1. 一次性消耗



## 生成器表达式 vs 列表推导式

```python
# 列表推导式 - 立即计算，占用内存
squares_list = [x**2 for x in range(1000000)]  # 立即生成100万个元素

# 生成器表达式 - 惰性计算，节省内存
squares_gen = (x**2 for x in range(1000000))  # 不立即生成，使用时生成

# 使用
for square in squares_gen:
    if square > 100:
        break
```



## list 扩容机制

new_allocated = newsize + (newsize >> 3) + 6  右移一位相当于除以2取整

**解释：**

1. **newsize**: 实际需要的空间
2. **newsize/8**: 12.5% 的额外空间，用于减少未来扩容次数
3. **+6**: 固定额外空间，确保小列表也有足够空间



## Python如何查找模块？

Python按以下顺序搜索：

1. 当前目录
2. PYTHONPATH环境变量指定的目录
3. Python安装的标准库目录
4. 第三方包安装目录（site-packages）



## 装饰器

类装饰器，普通装饰器

类装饰器一般用于保存状态，比如记录调用次数等，普通装饰器用于不需要记录状态时，如鉴权，日志打印

flask中的app.route是返回一个装饰器函数，这样使用是为了便于传递参数



## 生成器

yield 用于生成器的关键字，返回值，下次调用时继续执行，每次调用next时从上一个停止的位置继续执行

按需生成  （x*x for x in range(5)）,

也可通过send方法动态的将值传递回生成器



## 元组

元组有序，允许重复，不可变，支持下标（1，2）。包含可变元素的值不能做字典，因为hash值会变

set 无序，不允许重复，可变，不支持下标



## 继承MRO

顺序子类优先于父类，书写顺序决定优先级

打印 B.mro()

super()调用的不是父类，二十MRO中的下一个类



## 性能分析工具

cProfile  ncalls：函数调用次数，tottime函数**自身**耗时（不含子函数）  cumtime 函数**累计耗时（含子函数）**

```
2000004 function calls in 0.421 seconds

   Ordered by: cumulative time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.000    0.000    0.421    0.421 main.py:1(<module>)
  1000000    0.234    0.000    0.234    0.000 main.py:3(fib)
```



线上环境 py-spy 

精确到函数哪行用line_profiler

内存分析 memory_profiler  Mem usage执行到行的内存，Increment 对比上一行增加的， Occurrences 执行次数

```
Filename: main.py

Line #    Mem usage    Increment  Occurrences   Line Contents
============================================================
     4     15.6 MiB     15.6 MiB           1   @profile
     5                                         def test():
     6     53.2 MiB     37.6 MiB           1       a = [i for i in range(10_000_000)]
     7     83.4 MiB     30.2 MiB           1       b = [i * 2 for i in range(5_000_000)]
     8     83.4 MiB      0.0 MiB           1       return a, b
```



timeit 微基准测试

可视化工具snakeviz





## 多线程

直接给threading.Thread 传一个 target 函数，或者继承Thread 类重写run方法

Thread1 = threading.Thread (target = 方法名)

Thread1.start()



由于GIL锁的存在，同一时刻只能有一个线程执行，CPU密集型任务反而增大了切换开销，IO密集型如爬虫，读写文件，调用接口可以使用

使用**multiprocessing**, 每个进程有自己独立的解释器，互不干扰

```python
form multiprocessing import Process

def func1
	...

def func2
	...

process1 = Process(target = func1)
...

prcoess1.start()
...
```



### threading —— 最基础的多线程库

#### Semaphore / Lock / Event / Condition 对比（面试核心）

**lock** 

共享资源互斥访问，防止并发写冲突

```python
lock = asyncio.Lock()

async with lock:
    # 临界区
```

**Semaphore（信号量)**

限制同时运行的协程数量

接口并发限流

数据库连接池

下游服务保护

```python
sem = asyncio.Semaphore(5)

async with sem:
    await fetch()
```

**Event（事件）**

一个协程通知多个协程“某件事发生了”.启动信号/停止信号/状态广播

set(),clear(), wait(), is_set()

```python
import asyncio

event = asyncio.Event()

async def waiter():
    print("等待开始")
    await event.wait()
    print("收到信号，开始执行")

async def main():
    asyncio.create_task(waiter())
    await asyncio.sleep(1)
    event.set()

asyncio.run(main())

```

**Condition（条件变量）**

更复杂的“等待 / 通知”逻辑.生产者 / 消费者，批量任务触发，精细化控制

acquire(), release(), wait(), notify()

```python
import asyncio

cond = asyncio.Condition()
queue = []

async def producer():
    async with cond:
        queue.append(1)
        cond.notify_all()

async def consumer():
    async with cond:
        await cond.wait_for(lambda: queue)
        print(queue.pop())

async def main():
    await asyncio.gather(consumer(), producer())

asyncio.run(main())
```





### concurrent.futures —— 高级并发接口（强烈推荐）

#### 线程池

```python
from concurrent.futures import ThreadPoolExecutor
import time

def print_numbers():
    for i in range(5):
        print(f'Number: {i}')
        time.sleep(1)

def print_letters():
    for letter in 'abcde':
        print(f'Letter: {letter}')
        time.sleep(1)

with ThreadPoolExecutor(max_workers=2) as executor:
    executor.submit(print_numbers)
    executor.submit(print_letters)

print('Done.')

```

线程复用，不用每次都新建销毁，适合短任务场景，max_workers设置CPU核心数2-4倍 

threading 的Lock, Relock, Semaphroem, Condition 同步源于



**as_completed（谁先完成先拿谁）**

```python
from concurrent.futures import as_completed

with ThreadPoolExecutor(max_workers=3) as executor:
    futures = [executor.submit(task, i) for i in range(5)]
    for f in as_completed(futures):
        print(f.result())
```



```python
from concurrent.futures import ThreadPoolExecutor

executor = ThreadPoolExecutor(max_workers=5)

@app.get("/")
async def root():
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(executor, task)
    return {"result": result}
```



semaphere控制最大连接数，最多只能有多少线程执行，不管理线程的生命周期，只控制访问。

使用线程池控制线程创建和销毁的资源损耗，使用semaphere控制连接数据库的最大数量。比如有10个大小的线程池，但只有三个能访问数据库。



ThreadPoolExecutor（I/O 密集型）

ProcessPoolExecutor（CPU 密集型）

**面试**：

submit()vs map()

Future 对象

线程池 vs 进程池选择



### multiprocessing —— 真正的并行（多进程）

**核心组件：**

- `Process`
- `Queue`
- `Pipe`
- `Lock`
- `Manager`

📌 **面试常问：**

- 多进程 vs 多线程
- 进程间通信方式



 #### 进程线程间通信

##### **进程间通信（IPC）**

匿名管道pipe, 只能用于父子进程，单向不能同时双向发

命名管道，任意两个进程通信，单向，不适用大量数据

消息队列，适合非大量数据，消息命令通信；有消息便捷，内核管理消息队列，稳定可靠；队列大小有限制，不适合大量数据

共享内存，最快IPC，适合大量数据交换，性能要求高场景，数据直接在同一块内存共享。必须使用同步机制

信号量（semget/semop），避免多个进程同时冯文共享资源，只能做同步，不传数据。

信号（signal，进程间发送异步事件）只能传简单事件，不适合传数据

套接字（socket）, unix域套接字，本地客户端-服务端， nginx, docker,mysql常用；TCP/IP套接字，支持跨机器通信

mmap文件映射，文件共享数据，多进厂共享内存但使用文件作为底层没接，适合大量数据，需要文件系统支持，不适合频繁的同步操作



##### **线程间通信（同步与共享数据）**

共享变量，需要使用锁保护机制，容易产生数据竞争

互斥锁，读写锁，信号量，条件变量



### asyncio —— 协程并发（现代 Python 核心）

高并发 I/O、网络服务、爬虫 / API 调用

**核心组件：**

async/ await

Task

EventLoop

gather()



异步单线程，靠事件循环调度携程，没有线程切换开销

```python
import asyncio

async def func1:
    ...
  
async def func2:
    ...

#等待多个任务完成
async def main1():
    await asyncio.gather(func1(), func2())
asyncio.run(main1())

    
async def task():
    await asyncio.sleep(1)
    print("done")

async def main2():
    asyncio.create_task(task())
    asyncio.create_task(task()) 
asyncio.run(main2())


# wait_for超时控制
try:
    await asyncio.wait_for(task(), timeout=2)
except asyncio.TimeoutError:
    
# Wait精细控制
done, pending = await asyncio.wait(
    [task1(), task2()],
    timeout=3,
    return_when=asyncio.FIRST_COMPLETED
)

# 异步sleep
await asyncio.sleep(1)

#获取当前任务
task = asyncio.current_task()


# 取消任务
task.cancel()
try:
    await task
except asyncio.CancelledError:
    print("任务被取消")
  

# 异步队列
queue = asyncio.Queue()

await queue.put(1)
item = await queue.get()

#  Semaphore（限流）
sem = asyncio.Semaphore(5)

async with sem:
    await fetch()
    
# FastAPI 中最常用的 asyncio 组合
@app.get("/")
async def root():
    async with asyncio.TaskGroup() as tg:
        tg.create_task(task1())
        tg.create_task(task2())
    return {"msg": "ok"}

```



### queue —— 线程安全队列

线程池 / 进程池内部通信

生产者-消费者模型，多线程解耦

单机并发控制

简单限流 / 缓冲

常与 `threading`/ `ThreadPoolExecutor`搭配使用





## I/O 处理相关库

###  os / io —— 系统级 I/O

文件、目录、管道、缓冲流



### pathlib现代文件路径处理

### mmap 内存映射文件

大文件高效读写、进程间共享内存

### select / selectors —— I/O 多路复用

高并发网络 I/O、事件驱动

**面试：**

epoll / kqueue / select

非阻塞 I/O







## 网络通信（重点）

### socket —— 最底层网络库

📌 **面试常问：**

- TCP 三次握手
- socket 阻塞 / 非阻塞
- bind / listen / accept



### asyncio + aiohttp —— 高性能异步网络

高并发 HTTP、微服务调用



### requests —— 同步 HTTP（最常用）

普通 API 调用、爬虫

阻塞型、不适合高并发

### http.server / socketserver —— 简易服务器

学习 HTTP 原理、临时服务

### grpc / protobuf —— RPC 通信

微服务、高性能内部通信

### websockets —— WebSocket 通信

实时通信、聊天 / 推送

| **场景**      | **推荐组合**         |
| :------------ | :------------------- |
| 高并发爬虫    | `asyncio + aiohttp`  |
| CPU 密集      | `multiprocessing`    |
| I/O 密集      | `ThreadPoolExecutor` |
| 网络服务器    | `asyncio / socket`   |
| 微服务        | `grpc + protobuf`    |
| 生产者-消费者 | `threading + Queue`  |









# 后端



## flask框架

![image-20260508114937186](C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260508114937186.png)

### **Django和Flask有什么区别？**

　Flask:

　　轻量级web框架,默认依赖两个外部库：jinja2和Werkzeug WSGI工具
　　适用于做小型网站以及web服务的API,开发大型网站无压力,但架构需要自己设计
　　与关系型数据库的结合不弱于Django,而与非关系型数据库的结合远远优于Django

　　Django:

　　重量级web框架,功能齐全,提供一站式解决的思路,能让开发者不用在选择上花费大量时间.
　　自带ORM(Object-Relational Mapping 对象关系映射)和模板引擎,支持jinja等非官方模板引擎.
　　自带ORM使Django和关系型数据库耦合度高,如果要使用非关系型数据库,需要使用第三方库
　　自带数据库管理app
　　成熟,稳定,开发效率高,相对于Flask,Django的整体封闭性比较好,适合做企业级网站的开发.
　　python web框架的先驱,第三方库丰富



### Flask是一个MVC模型

![image-20260508120817549](C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260508120817549.png)

### *什么是wsgi?*

　WSGI（Web Server Gateway Interface,Web 服务器网关接口）则是Python语言中所定义的Web服务器和Web应用程序之间或框架之间的通用接口标准.
　WSGI就是一座桥梁,桥梁的一端称为服务端或网关端,另一端称为应用端或者框架端,WSGI的作用就是在协议之间进行转化.

　WSGI将Web组件分成了三类：Web 服务器（WSGI Server）、Web中间件（WSGI Middleware）与Web应用程序（WSGI Application）.
　Web Server接收HTTP请求,封装一系列环境变量,按照WSGI接口标准调用注册的WSGI Application,最后将响应返回给客户端.



### 使用

传递URL参数:可以在路由中使用尖括号`< >`来捕获URL参数。

```python
@app.route('/user/<username>')
def show_user_profile(username):
    return f'User {username}'
```

```python
@app.route('/login', methods=['POST'])
def login():
    username = request.form['username']
    password = request.form['password']
    # 处理登录逻辑
    return 'Logged in successfully'
```

### *添加和配置其他功能*

- **用户认证** ：使用`Flask-Login`实现用户登录和会话管理。\

  ```python
  from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user
  
  app = Flask(__name__)
  login_manager = LoginManager()
  login_manager.init_app(app)
  
  class User(UserMixin):
      # 假设我们有一个用户模型
  
  @login_manager.user_loader
  def load_user(user_id):
      # 通过用户ID加载用户
      return User.get(user_id)
  
  @app.route('/login', methods=['GET', 'POST'])
  def login():
      if request.method == 'POST':
          # 处理登录逻辑
          user = User.get(request.form['username'])
          if user and user.check_password(request.form['password']):
              login_user(user)
              return 'Logged in successfully'
      return render_template('login.html')
  
  @app.route('/protected')
  @login_required
  def protected():
      return 'Protected area'
  
  @app.route('/logout')
  @login_required
  def logout():
      logout_user()
      return 'Logged out'
  ```

  

- **表单处理** ：使用`Flask-WTF`处理表单验证和CSRF保护。

  ​	Flask-WTF是一个用于Flask的集成表单库，基于WTForms。它提供了表单处理和验证的简便方法。使用Flask-WTF，可以定义表单类，并在视图中进行表单的验证和处理。

  ```python
  from flask_wtf import FlaskForm
  from wtforms import StringField, SubmitField
  from wtforms.validators import DataRequired
  
  class MyForm(FlaskForm):
      name = StringField('Name', validators=[DataRequired()])
      submit = SubmitField('Submit')
  ```

  

- **API** ：使用`Flask-RESTful`创建REST API。



### *Flask中的上下文（Context）是什么？*

Flask有两种主要的上下文：应用上下文（Application Context）和请求上下文（Request Context）。

- **应用上下文** ：提供了访问应用级别的全局变量的方式，例如`current_app`和`g`。
- **请求上下文** ：提供了访问请求相关信息的方式，例如`request`和`session`。

上下文是通过栈（stack）来管理的，这确保了在处理请求时，相关的变量可以被安全地访问。



### 如何在Flask中处理错误

可以使用`@app.errorhandler`装饰器来处理特定的HTTP错误。

```python
@app.errorhandler(404)
def page_not_found(e):
    return render_template('404.html'), 404
```



###  Flask中的会话（Session）是如何工作的？

Flask会话使用签名的cookie来存储数据。会话数据被加密，以确保数据的安全性。可以通过`session`对象来存取会话数据。例如：

```python
from flask import session

@app.route('/set_session')
def set_session():
    session['username'] = 'John'
    return 'Session set'

@app.route('/get_session')
def get_session():
    username = session.get('username')
    return f'Username is {username}'
```



###  如何在Flask中实现文件上传

可以使用`request.files`来获取上传的文件，并使用`save()`方法保存文件

```python
from flask import request

@app.route('/upload', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        file = request.files['file']
        if file:
            file.save('uploads/' + file.filename)
            return 'File uploaded successfully'
    return '''
    <form method="post" enctype="multipart/form-data">
        <input type="file" name="file">
        <input type="submit" value="Upload">
    </form>
    '''
```



### *单元测试*（用法）

可以使用Python内置的`unittest`模块或第三方库`pytest`来进行单元测试。以下是一个使用`unittest`的例子：

```python
import unittest
from app import app

class FlaskTestCase(unittest.TestCase):
    def setUp(self):
        self.app = app.test_client()
        self.app.testing = True

    def test_home(self):
        response = self.app.get('/')
        self.assertEqual(response.status_code, 200)
        self.assertIn(b'Hello, Flask!', response.data)

if __name__ == '__main__':
    unittest.main()
```

### Flask-SQLAlchemy

```python
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///test.db'
db = SQLAlchemy(app)

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)

@app.route('/add_user')
def add_user():
    user = User(username='John')
    db.session.add(user)
    db.session.commit()
    return 'User added'

if __name__ == '__main__':
    app.run(debug=True)
```



### 实战项目





## 网络

### nginx

高性能的HTTP服务器和反向代理服务器，在单台服务器处理10000个并发连接问题，还可以作为负载均衡器、邮件代理服务器和通用TCP/UDP代理服务器

web服务器处理客户端请求

#### 反向代理：

代理服务器接受网络请求，将请求转发给内部网络上的服务器，并将获得的结果返回给网络请求的客户端

1.隐藏后端服务器：后端 IP/端口不直接暴露，减少被扫描、直连攻击的风险

2.统一入口 + 路由

一个域名，按路径/域名转发不同服务

例：

- `/api/`→ 服务A
- `/admin/`→ 服务B

3.负载均衡

4.SSL 终结（HTTPS 集中处理）

- 证书、加解密放在反向代理
- 后端可用简单的 HTTP，降低复杂度

限流、黑白名单、鉴权、运维友好（按比例转发流量到不同版本后端等）



#### *负载均衡*：

可以将流量分发到多个后端服务器，提高系统的性能和可靠性

Flask 自带的 `app.run()` 是开发服务器，用的是单线程单进程 WSGI 服务器（Werkzeug），不支持多 worker、无连接池、无请求队列缓冲。它默认禁用多线程/多进程（`threaded=False`, `processes=1`），连基础并发都靠不住 - 没有优雅重启、健康检查、请求超时控制等生产必需能力 - 一旦某个请求卡住（比如数据库慢查询、外部 API 延迟），整个进程就阻塞，后续所有请求排队

Flask 多数是 I/O 密集（DB、HTTP 调用），建议从 `4` 开始调，配合 `worker-class=gevent` 或 `eventlet` 更合适 - 必须设 `timeout=30` 和 `keepalive=5`：前者防长连接拖死 worker，后者减少 TCP 握手开销 - `preload=True` 要打开：避免每个 worker 单独 import 应用导致内存重复加载和启动延迟 - 日志别只看 access log：`error-logfile` 和 `capture-output` 打开才能捕获未处理异常和 print 输出

并发上不去？先查这三个地方 压测结果不如预期，90% 不是框架问题，而是链路中某处成了瓶颈。 - 查 Gunicorn 的 `accesslog` 和 `errorlog`：有没有大量 `Worker timeout` 或 `Connection reset by peer`，说明 worker 不够或 timeout 太短 - 查 Nginx 的 `error.log`：出现 `upstream timed out` 是 Nginx 等不到后端响应，得同步调大 `proxy_read_timeout` 和 Gunicorn 的 `timeout` - 查数据库连接池：Flask-SQLAlchemy 默认 `pool_size=5`，Gunicorn 启 4 个 worker 就可能抢光连接，`pool_size` 至少设为 `workers × 2`，并确认 `pool_pre_ping=True`



### 参数配置





### *Http请求中常见的请求头*

User-Agent：浏览器类型,如果Servlet返回的内容与浏览器类型有关,则该值非常有用.
Cookie：这是最重要的请求头信息之一
Content-Type:请求类型



### *实战Java和Python环境的nginx配置*





## 数据库

### Redis

内存 + 单线程 + IO 多路复用 + 高效数据结构

100 ns内存访问速度，单线程没有锁竞争，上下文切换，没有死锁

命令执行单线程，网络IO是多线程的

IO 多路复用 ：一个线程监听成千上万个连接，只有“就绪”的连接才处理

高效数据结构：

| SDS         | O(1) 长度     |
| ----------- | ------------- |
| Hash        | 渐进式 rehash |
| ZSet        | 跳表          |
| HyperLogLog | 极低内存      |



**常见数据结构**：

String ：最大 512MB可存字符串 / 数字 / 二进制     **场景**：缓存,计数器,分布式锁

List: 有序,可重复,双向链表 **场景**：消息队列，最新列表。排行榜

hash: Key → Field → Value, 适合存对象 **场景**：用户信息，商品信息，配置项

Set: 无序,不重复,支持集合运算 **场景**：标签，共同好友，去重

ZSet（有序集合）:  有序,不重复,按 score 排序 **场景**：排行榜，延迟队列，优先级队列

**三大高级数据类型**:

Bitmap:  按位存储,极省内存 **场景**：签到，活跃用户，布隆过滤器

HyperLogLog:  基数统计,极小内存,有误差 **场景**：UV 统计，去重计数

GeoSpatial:  地理位置,附近的人 **场景**： 附近店铺，打车，LBS

**Redis 5.0+ 新增类型:**

Stream（消息流）: 消息持久化,消费组,ACK **场景**：消息队列，事件溯源，日志系统



**主从复制**：

1.建立连接全量同步，发送PSYNC命令，主节点执行一次全量复制，生成RDB快照，从节点拿到快照后清空旧数据，加载快照

2.全量同步完成后建立长链接，主节点接受命令，异步发送给从节点，互发心跳包确认对方还存在

3.断线重连，增量同步



**集群实现**

多个redis实例存储不同数据分片

分片：

Gossip协议：每个节点定期随机选取几个邻居，交换彼此信息，负责哪些槽，是否还存活，段短时间知道整个集群的拓扑结构。push, pull, push+pull模式，主动推送和主动访问

去中心化：



16384个hash槽（心跳数据包大小限制在2kB，节省带宽），存数据时对key算CRC16值，存到对应槽里

客户端连接任意节点，不存在时返回让其访问其他节点，一个节点下有多个槽

**数据一致性**：使用异步复制，主节点刚写完就挂，从节点还没收到数据就被选为新主，数据就会丢失



redis + 数据库幂等设计：

Redis 防重+ 数据库兜底（唯一约束）



**redis 幂等问题三层原因：**

主从异步复制， 内存 + 易失， 无原子事务





### MySql

#### 用正则表达式进行搜索



#### 使用数据处理函数



#### 使用视图



#### 使用存储过程



#### 使用游标



#### 使用触发器



#### 管理事务处理



#### 索引分类

InnoDB 

​	主键索引：索引值不能为空

​	单值索引： 普通索引

​	唯一索引：索引值必须唯一，允许有空值，但只能有一个行

​	复合索引：一个索引包含多个列。

​	全文（full text） 索引，在定义索引列上支持全文查找，允许在索引列中插入重复值和空值。可以在char， varchar, text类型列上创建。



#### 索引基本操作

show index from table_name 

创建：

create index **index_name** on **table_name**(**l_name**)

普通索引 ： create table **table_name** (id varchar(20)) primary key, **name** varchar(20), key(**name**) 

唯一索引 ： create table **table_name** (id varchar(20)) primary key, **name** varchar(20), unique(**name**) 

复合索引： create table **table_name** (id varchar(20)) primary key, **name** varchar(20), age int , key(**name, age**) 

创建基于 A, B, C 创建 如果查询时， 最左前缀原则 

从左到右的顺序可以查，如果是第一个第三个，会部分生效，缩小查询范围。mysql8.0+三个打乱会自动调整顺序，最左列缺失会失效。



1.范围查询会截断索引，> ，< ，between, like  ,  WHERE A = '张' AND B > '三' AND C = 25

A, B 会使用索引，但C由于B进行了范围查询会失效

尽量把 `=`条件列放在索引前列，将 `>`、`<`等范围列放在最后，以避免“截断”效应。



2.跳过中间列会导致后续列失效

索引 `(A, B, C)`，查询 `WHERE A = 1 AND C = 3`。

数据库只能利用 `A`来缩小数据范围，对于 `C`的过滤，需要在回表后（或 Using where）进行，无法利用索引的有序性直接定位。

将最常用作查询条件的列放在联合索引的最左侧。



避免冗余索引如果已有 `(A, B)`，通常不需要再单独建 `(A)`索引

**覆盖索引是终极优化**：如果查询的字段全部包含在联合索引中（即 `SELECT`的列都在索引里），数据库可以直接从索引中取数据而无需回表（Using index），此时最左前缀原则的限制会大大降低。    





#### 索引的底层原理（数据结构）



#### 分页

```
在所有的查询结果中，从第5行开始，返回5行记录。 SELECT prod_name FROM products LIMIT 5,5;
```

优化limit分页，在前面的条数很大时

尽可能地使用索引覆盖扫描，而不是查询所有的列，根据需要做一次关联操作再返回所需的列



## 消息队列celery

消息中间件broker （redis 或者rabbitMQ）， 执行单元 workers， 任务结果存储

redis 高性能，低延迟，适合高并发场景。阻塞队列，原子操作；支持发布，订阅，实时推送，一对多，广播

支持持久化、确认机制ACK



At Least Once

同一条消息，最少会被成功处理一次，但可能被处理多次。

Exactly Once

同一条消息，只会且必须被成功处理一次。

### **幂等（Idempotent） **  

通过请求标识判断是否已执行，是则直接返回结果，不是则执行业务并记录

同一个请求执行一次和执行多次，结果是一样的。

1.唯一 ID order_id = uuid  最常用

2.数据库唯一约束 UNIQUE(order_id) 最稳妥

3.Redis 去重 SET order_id done NX（only if not exists） EX(过期时间) 60 高性能

​	原子性加锁， 成功 → 第一次， 失败 → 重复请求



在使用RabbitMQ的场景下，数据库选择MySQL或PostgreSQL差异

一致性

MySQL：InnoDB 支持 ACID，早期 MyISAM 不支持事务（历史坑）

PostgreSQL：原生支持完整事务，更强的一致性保证



SQL标准支持

MySQL：自定义语法多；某些标准 SQL 不支持

PostgreSQL：高度符合 SQL 标准，支持窗口函数、CTE、递归



数据类型

Mysql： INT, VARCHAR, TEXT, JSON

PostgreSQL： **JSONB**, ARRAY, HSTORE, UUID, ENUM



## PostgreSQL

### **JSONB用法：**

JSONB 是 PostgreSQL 提供的二进制 JSON 类型，支持索引和高效查询，适合存储半结构化数据。

JSON 以文本形式存储，写入快但查询慢；JSONB 以二进制存储，查询快且支持索引，生产环境推荐使用 JSONB。

```sql
INSERT INTO orders (info)
VALUES ('{"user": "tom", "amount": 100}');

SELECT info->>'user' FROM orders;

SELECT * FROM orders
WHERE info->>'user' = 'tom';

#数值比较
SELECT * FROM orders
WHERE (info->>'amount')::INT > 50;

# 包含判断
SELECT * FROM orders
WHERE info @> '{"user":"tom"}';

#索引构建
CREATE INDEX idx_gin ON orders USING GIN (info);

#表达式索引
CREATE INDEX idx_user ON orders ((info->>'user'));

#修改
UPDATE orders
SET info = jsonb_set(info, '{amount}', '200')
WHERE id = 1;

#删除
UPDATE orders
SET info = info - 'user';
```

## SQLAlchemy

映射：python类映射数据库表，实现对象和关系之间的转换

查询：强大灵活的查询语言，支持复杂过滤、排序、聚合等操作

事务支持：事务管理机制、可以保证数据库操作的原子性和一致性

支持多种数据库后端：Mysql, PostgreSQL

object relation map ORM 对象关系映射，将数据库表映射成类，使用面向对象的语法来进行数据库操作，对象关系转换，



**映射**

**概念**：Engine（连接池，执行sql语句，事务操作），session（CRUD, session.begin, session.commit, session commit, session.rollback）， base

**定义模型**：

**数据库操作**：

**查询语言**：过滤，排序，聚合，连接查询等操作

**事务管理**：

**高级功能**：模型继承，查询优化、事件监听，自定义类型

数据库迁移



# agent

## 1.Prompt工程(高级Prompts)、LLM接口与参数调优

## 2.框架:LangChain/SemanticKernel深度使用

### Langchain RAG的实现

![image-20260325190326787](C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260325190326787.png)

1.社交媒体获取文本

2.数据源load加载到系统中

​	CSV \ file \ html \json \markdown \pdf loader 加载各种格式数据

3.格式转化，文本切片

​	**文档切割器和按字符分割**

​        	将文档分成小的、有意义的块(句子)；将小的块组合成一个更大的块，直到达到一定的大小。一旦达到一定的大小，接着开始创建与下一个块重叠的部分。

​	代码文档分割器

​	按token文档分割

​        	普通文档 → `RecursiveCharacterTextSplitter`

​		向量检索 → `SentenceTransformersTokenTextSplitter`

​		结构化文档 → `MarkdownHeaderTextSplitter`

​		严格控制 token → `TokenTextSplitter`

​	文档总结、精炼、翻译

​		doctrans的作用，总结、精炼、去噪，做成QA格式

4.向量化

​	缓存机制可以避免充分调用API

5.存储到向量数据库，速度快，检索能力强

​	chroma量级小，但支持自动存储相关信息，支持CURD操作，

​	faiss量及更大，只做搜索引擎，提升搜索效率

6.检索数据

​	精确度提升

​	多重查询 MultiQueryRetriever

​	上下文压缩

​	<img src="C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260326195142522.png" alt="image-20260326195142522" style="zoom: 50%;" />

​	使用相似性MMR和相似性打分检索



## 3.智能体架构设计(Plan，Memory, Action, Thought)核心功能实现:Function Calling,RAG(外部知识检索)



### 检索方式与文本向量化数学原理：

关键词搜索

语义搜索原理：

![image-20260325181558561](C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260325181558561.png)

（1）文本向量化（Embedding）

**通过Embedding model转化成浮点型数组**

![image-20260325182139446](C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260325182139446.png)



 通过预训练语言模型（如BERT、Sentence-BERT），将文本映射到一个多维空间中。

语义相近的词或句子，在空间中的距离更近（**余弦相似度**高）。

<img src="C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260325184144696.png" alt="image-20260325184144696" style="zoom:50%;" />



（2）向量存储与索引（Vector Indexing）

为了在高维空间中快速找到最相似的向量，不能直接暴力计算（O(N)复杂度），需要使用近似最近邻（ANN）算法：

- **HNSW (Hierarchical Navigable Small World)**：目前工业界最常用的算法，速度快、精度高，类似跳表结构。
- **IVF-Flat / IVF-PQ**：Facebook Faiss主打的算法，通过聚类减少搜索范围，适合超大规模数据。

（3）混合搜索（Hybrid Search）

纯粹的语义搜索有时会因为“语义漂移”（Semantic Drift）导致召回不精准（例如搜专有名词）。因此，现代语义搜索通常采用**混合检索**：

- **方式**：同时执行关键词搜索（BM25）和向量搜索（Dense Vector），然后对两部分结果进行加权融合（RRF - Reciprocal Rank Fusion

（4）重排序（Reranking）

初步召回（Recall）的结果通常是百条级别，为了进一步提升准确率，会使用一个更精细的交叉编码器（Cross-Encoder）对这Top-K结果进行重新打分和排序。



### RAG技术的步骤

<img src="C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20260325190118982.png" alt="image-20260325190118982" style="zoom: 80%;" />

1.检索

2.嵌入prompt

3.生成回答

使回答更精准，有上下文，减少幻觉







## 4.测试与评估:AgentEvaluators,Benchmarking

## 5.部署:Docker化，云端服务

## 6.实践:开发独立的Agent复杂项目



# AI编程工具

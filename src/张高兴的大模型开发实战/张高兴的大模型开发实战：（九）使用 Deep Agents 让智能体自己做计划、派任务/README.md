[TOC]

在之前的博客中，介绍过使用 LangGraph 构建多智能体应用。使用 LangGraph 时，需要开发者自己定义节点与边，智能体的执行流程是预先设计好的。然而，有些任务在开始之前并不能确定执行步骤，往往要根据上一步的检查结果决定下一步做什么。Deep Agents 是 LangChain 团队推出的智能体框架，能够让模型自己规划任务，并将任务分配给子智能体完成。下面通过一个“电脑体检”的示例来展示如何使用 Deep Agents 构建智能体应用。

## 基础概念

### 什么是 Deep Agents

[Deep Agents](https://github.com/langchain-ai/deepagents) 是一个开源的智能体**框架**（agent harness），其目的是简化复杂、多步骤任务的智能体开发。它构建在 LangChain 的 `create_agent()` 与 LangGraph 之上，内置了开发复杂智能体时常用的能力。

![](1.png)

1. 任务规划：通过 `write_todos` 工具维护任务清单，记录每一项任务的执行状态。
2. 虚拟文件系统：智能体可以读写文件，较长的内容可以保存在文件中，不必一直放在对话里。
3. 子智能体：通过 `task` 工具将部分工作分配给子智能体，子智能体在独立的上下文中执行，完成后只返回结果。
4. 上下文管理：对话内容过长时自动进行摘要。

需要注意的是，从 0.7 版本开始，`create_deep_agent()` 默认不再包含 `write_todos` 工具，需要手动添加 `TodoListMiddleware`。官方给出的理由是，在他们的评测中该工具没有带来明显的性能提升。

|  | Deep Agents | LangGraph |
| :-: | :-: | :-: |
| 执行流程 | 由模型决定 | 开发者定义节点与边 |
| 任务规划 | 内置工具，添加 Middleware 启用 | 需自行实现 |
| 子智能体 | 内置 `task` 工具 | 需自行编排 |
| 适用场景 | 步骤不确定的复杂任务 | 流程固定、需要精细控制的任务 |

## 环境搭建与配置

### 安装 Ollama

访问 https://ollama.com/download 下载并安装 Ollama。Deep Agents 依赖模型的工具调用能力，需要选择支持 `tools` 的模型。这里使用 `qwen3.5:9b`，模型大小约 6.6GB。在命令行中执行以下命令下载模型：

```shell
ollama pull qwen3.5:9b
```

如果显存或内存不足，可以换用 `qwen3.5:4b`，并修改后续代码中的模型名称。模型越小，漏调工具、不按步骤执行的情况会越多。

如果电脑无法运行本地模型，也可以使用兼容 OpenAI 接口的云端模型。执行 `pip install langchain-openai` 安装依赖，设置环境变量 `LLM_API_KEY`，然后将后续代码中的 `model` 替换为以下内容。需要注意，使用云端模型时，进程名、文件名等检查结果会发送给服务商。

```python
import os
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="模型名称", base_url="接口地址", api_key=os.environ["LLM_API_KEY"])
```

### 安装 Deep Agents

创建 Python 虚拟环境（需要 Python 3.11 及以上版本）：

```shell
# 创建文件夹
mkdir -p ~/deepagents-demo
cd ~/deepagents-demo
# 创建虚拟环境
python -m venv .venv
source .venv/bin/activate
```

执行以下命令安装需要的包，其中 `psutil` 用于读取电脑的运行信息：

```shell
pip install "deepagents>=0.7,<0.8" langchain-ollama psutil
```

项目结构如下：

```shell
.
├── workspace       # 智能体的工作目录
├── hello.py        # 第一个 Deep Agent
├── tools.py        # 检查电脑用的工具
└── main.py         # 主程序
```

## 创建第一个智能体

在开始之前，先创建一个最简单的智能体，验证环境是否配置正确。新建 `hello.py`：

```python
from deepagents import create_deep_agent
from deepagents.backends import FilesystemBackend
from langchain_ollama import ChatOllama

model = ChatOllama(model="qwen3.5:9b", temperature=0, num_ctx=16384, reasoning=False)

agent = create_deep_agent(
    model=model,
    backend=FilesystemBackend(root_dir="workspace", virtual_mode=True),
)

result = agent.invoke({"messages": [{"role": "user", "content": "写一首关于程序员的四行小诗，保存到 /poem.md"}]})

for message in result["messages"]:
    message.pretty_print()
```

代码中的几个参数说明如下：

* `num_ctx`：上下文长度。显存小于 24GB 时，Ollama 默认的上下文长度只有 4k，而 Deep Agents 的工具描述比较长，很容易超出限制，这里设置为 16k。
* `reasoning`：是否开启思考模式，这里关闭以加快响应速度。
* `backend`：文件的存储方式。默认的 `StateBackend` 只将文件保存在图的状态中，`FilesystemBackend` 则将文件写入本地磁盘。
* `virtual_mode`：设置为 `True` 时，智能体中的 `/` 对应 `workspace` 目录，并阻止通过 `..` 访问目录之外的文件。需要注意它并不是沙箱，不要将 `root_dir` 指向存有重要文件的目录。

执行以下命令运行程序：

```shell
python hello.py
```

可以在输出中看到模型调用了 `write_file` 工具，`workspace` 目录下生成了 `poem.md` 文件。代码中并没有定义任何工具，读写文件的能力是 `create_deep_agent()` 内置的。

![](4.png)

## 任务规划

下面为智能体添加任务规划能力，只需将 `TodoListMiddleware` 传入 `middleware` 参数。将 `hello.py` 中创建智能体之后的代码替换为以下内容：

```python
from langchain.agents.middleware import TodoListMiddleware

agent = create_deep_agent(
    model=model,
    middleware=[TodoListMiddleware()],
    backend=FilesystemBackend(root_dir="workspace", virtual_mode=True),
)

result = agent.invoke({"messages": [{"role": "user", "content": "我要安排一次三天的旅行，请先列出任务清单，再逐项给出要点。"}]})

for todo in result.get("todos", []):
    print(todo["status"], todo["content"])
```

智能体调用 `write_todos` 后，任务清单保存在状态的 `todos` 字段中。每一项任务包含 `content` 和 `status` 两个属性，其中 `status` 的取值为 `pending`（待处理）、`in_progress`（进行中）或 `completed`（已完成）。

![](5.png)

是否列出任务清单由模型判断，如果任务过于简单，模型可能直接回答，此时 `todos` 为空。

## 构建电脑体检应用

下面构建电脑体检应用。体检分为两部分：系统运行状态（CPU、内存、进程）和磁盘空间（分区、大文件），分别由一个子智能体完成，最后再由一个子智能体生成体检报告。执行流程如下图所示。

![](2.png)

### 定义工具

模型无法直接获取电脑的运行状态，需要通过工具提供。新建 `tools.py`：

```python
import os
import platform
import time
from pathlib import Path

import psutil

ALLOWED_FOLDERS = ("Downloads", "Documents", "Desktop", "Videos")


def _size(size: int) -> str:
    if size >= 1024 ** 3:
        return f"{size / 1024 ** 3:.1f} GB"
    return f"{size / 1024 ** 2:.1f} MB"


def get_system_info() -> str:
    """获取操作系统、开机时长、CPU 占用率和内存使用情况。"""
    memory = psutil.virtual_memory()
    hours = (time.time() - psutil.boot_time()) / 3600
    return "\n".join([
        f"操作系统：{platform.system()} {platform.release()}",
        f"已开机：{hours:.1f} 小时",
        f"CPU：{psutil.cpu_count()} 个逻辑核心，当前占用 {psutil.cpu_percent(interval=1)}%",
        f"内存：共 {_size(memory.total)}，可用 {_size(memory.available)}，占用 {memory.percent}%",
    ])


def get_top_processes() -> str:
    """列出占用内存最多的 10 个程序，同名进程合并计算。"""
    usage = {}
    for process in psutil.process_iter(["name", "memory_info"]):
        memory_info = process.info["memory_info"]
        if memory_info:    # 没有权限访问的进程，这里是 None
            name = process.info["name"] or "未知"
            usage[name] = usage.get(name, 0) + memory_info.rss
    top = sorted(usage.items(), key=lambda item: item[1], reverse=True)[:10]
    return "\n".join(f"{name}：{_size(size)}" for name, size in top)


def get_disk_usage() -> str:
    """获取各个磁盘分区的总容量、剩余空间和使用率。"""
    result = []
    for partition in psutil.disk_partitions():
        if partition.fstype == "squashfs":    # Ubuntu 的 snap 挂载点，使用率永远是 100%
            continue
        try:
            usage = psutil.disk_usage(partition.mountpoint)
        except OSError:    # 没有放光盘的光驱等
            continue
        result.append(f"{partition.mountpoint}：共 {_size(usage.total)}，剩余 {_size(usage.free)}，已用 {usage.percent}%")
    return "\n".join(result)


def find_large_files(folder: str) -> str:
    """查找用户目录下某个文件夹中最大的 10 个文件。

    Args:
        folder: 文件夹名称，只能是 Downloads、Documents、Desktop、Videos 之一。
    """
    if folder not in ALLOWED_FOLDERS:
        return f"只允许查看：{', '.join(ALLOWED_FOLDERS)}"
    root = Path.home() / folder
    if not root.is_dir():
        return f"目录不存在：{root}"
    files = []
    for directory, _, names in os.walk(root):
        for name in names:
            path = os.path.join(directory, name)
            try:
                files.append((os.lstat(path).st_size, path))
            except OSError:
                continue
    result = [f"{folder} 共 {len(files)} 个文件，合计 {_size(sum(size for size, _ in files))}"]
    result += [f"{_size(size)}  {os.path.relpath(path, root)}" for size, path in sorted(files, reverse=True)[:10]]
    return "\n".join(result)
```

工具即普通的 Python 函数，函数名、类型注解和文档字符串会被转换为工具描述提供给模型，因此注释要描述清楚。这里的工具只读取信息，不会删除或修改任何文件。`find_large_files()` 还限制了只能查看几个指定的文件夹，避免模型访问整个硬盘。

执行以下命令单独测试一下工具，正常情况下会打印出本机的内存和磁盘信息。

```shell
python -c "from tools import *; print(get_system_info()); print(get_disk_usage())"
```

![](6.png)

### 记录工具调用

为了观察智能体的执行过程，这里编写一个记录工具调用的 Middleware。`@wrap_tool_call` 装饰的方法会在每一次工具调用时执行。新建 `main.py`：

```python
from pathlib import Path

from deepagents import create_deep_agent
from deepagents.backends import FilesystemBackend
from langchain.agents.middleware import TodoListMiddleware, wrap_tool_call
from langchain_ollama import ChatOllama

from tools import find_large_files, get_disk_usage, get_system_info, get_top_processes

model = ChatOllama(model="qwen3.5:9b", temperature=0, num_ctx=16384, reasoning=False)


def tool_logger(agent_name: str):
    """打印某个智能体的每一次工具调用。"""
    @wrap_tool_call
    def log_tool_call(request, handler):
        name, args = request.tool_call["name"], request.tool_call["args"]
        if name == "write_todos" and isinstance(args.get("todos"), list):
            print(f"[{agent_name}] 更新任务清单")
            for todo in args["todos"]:
                print(f"    {todo.get('status', ''):<12}{todo.get('content', '')}")
        elif name == "task":
            print(f"[{agent_name}] 派发任务给 {args.get('subagent_type')}：{str(args.get('description'))[:60]}")
        else:
            print(f"[{agent_name}] {name} {str(args)[:80]}")
        return handler(request)
    return log_tool_call
```

### 定义子智能体

子智能体使用字典定义，常用的字段如下：

| 字段 | 说明 |
| :-: | :-: |
| `name` | 子智能体名称，主智能体通过名称分配任务 |
| `description` | 功能描述，主智能体据此判断是否分配任务 |
| `system_prompt` | 子智能体的提示词 |
| `tools` | 子智能体可用的工具，不设置时继承主智能体的工具 |
| `middleware` | 子智能体的 Middleware，不继承主智能体 |

这里定义三个子智能体：`system-inspector` 检查系统运行状态，`disk-inspector` 检查磁盘空间，`report-writer` 生成体检报告。在 `main.py` 中添加以下代码：

```python
system_inspector = {
    "name": "system-inspector",
    "description": "检查电脑的运行状态：系统信息、CPU、内存以及占用内存最多的程序。",
    "system_prompt": (
        "你是系统检查员。调用 get_system_info 和 get_top_processes 工具，"
        "判断内存占用是否偏高（超过 85% 算偏高），并指出占用内存最多的 3 个程序。"
        "只回复结论，不超过 6 行。所有数值必须来自工具返回的结果，禁止编造。"
    ),
    "tools": [get_system_info, get_top_processes],
    "middleware": [tool_logger("system-inspector")],
}

disk_inspector = {
    "name": "disk-inspector",
    "description": "检查磁盘空间，并查找 Downloads 文件夹中的大文件。",
    "system_prompt": (
        "你是磁盘检查员。先调用 get_disk_usage，判断哪些分区空间紧张（已用超过 90% 算紧张），"
        "再调用 find_large_files 查看 Downloads 文件夹，列出最大的 5 个文件。"
        "只回复结论。所有数值和文件名必须来自工具返回的结果，禁止编造。"
    ),
    "tools": [get_disk_usage, find_large_files],
    "middleware": [tool_logger("disk-inspector")],
}

report_writer = {
    "name": "report-writer",
    "description": "根据已有的检查结论撰写体检报告并保存到文件。任务描述中必须包含全部检查结论。",
    "system_prompt": (
        "你是报告撰写员。根据任务中给出的检查结论，写一份 Markdown 格式的电脑体检报告，"
        "包含总体结论、运行状态、磁盘空间、处理建议四部分，使用 write_file 保存到 /report.md。"
        "只使用任务中给出的数据。不要建议删除系统文件，清理文件的建议要提醒用户先自行确认。"
    ),
    "tools": [],
    "middleware": [tool_logger("report-writer")],
}
```

`report-writer` 的 `tools` 虽然是空列表，但仍然可以调用 `write_file`，因为文件工具是内置的。此外，Deep Agents 还会自动添加一个名为 `general-purpose` 的通用子智能体，它继承主智能体的工具。

使用子智能体的主要目的是**隔离上下文**。子智能体看不到主智能体的对话历史，只能看到分配给它的任务描述；子智能体执行过程中的工具调用与返回结果，主智能体同样看不到，只能拿到最后一条回复。进程列表、文件列表这类内容又长又杂，主智能体只需要结论即可。

![](3.png)

### 创建主智能体

主智能体没有配置任何查询工具，如果它自己能够查询数据，小模型往往会直接执行，而不是分配给子智能体。在 `main.py` 中继续添加以下代码：

```python
agent = create_deep_agent(
    model=model,
    system_prompt=(
        "你是电脑体检的负责人，自己不查数据，也不写报告。按以下步骤完成工作：\n"
        "1. 先用 write_todos 制定计划；\n"
        "2. 分别给 system-inspector 和 disk-inspector 派发检查任务；\n"
        "3. 把两份检查结论完整地交给 report-writer 生成报告；\n"
        "4. 每完成一步就更新任务清单，最后用三句话向用户总结。"
    ),
    middleware=[TodoListMiddleware(), tool_logger("main")],
    subagents=[system_inspector, disk_inspector, report_writer],
    backend=FilesystemBackend(root_dir="workspace", virtual_mode=True),
)

if __name__ == "__main__":
    Path("workspace/report.md").unlink(missing_ok=True)    # 避免上一次的报告干扰

    result = agent.invoke(
        {"messages": [{"role": "user", "content": "帮我给电脑做个体检。"}]},
        config={"recursion_limit": 100},
    )

    print("\n===== 最终回复 =====")
    print(result["messages"][-1].content)
```

其中 `recursion_limit` 用于限制图的最大执行步数，避免模型陷入反复调用工具的循环。

## 运行程序

在项目根目录下执行以下命令：

```shell
python main.py
```

从日志中可以看到，主智能体首先写入任务清单，接着向两个检查员分配任务（可能同时分配，也可能依次分配），最后由 `report-writer` 生成报告。

![](7.png)

打开 `workspace/report.md` 查看生成的体检报告。

```markdown
# 电脑体检报告

## 总体结论
系统整体运行状态良好，内存占用正常。主要问题在于 `/usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2` 分区空间已完全耗尽（100%），需尽快清理或扩容该分区。Downloads 文件夹不存在，不影响正常使用。

## 运行状态
- **内存占用**：5.3%（正常）
- **占用内存最多的程序**：
  - python：105.5 MB
  - unattended-upgr：32.0 MB
  - systemd-journald：30.3 MB

## 磁盘空间
| 分区路径 | 已用空间 | 状态 |
|---------|---------|------|
| /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2 | 100.0% | ⚠️ 空间紧张（超过 90%） |
| / | 1.5% | ✅ 充足 |
| /mnt/wslg/distro | 1.5% | ✅ 充足 |

## 处理建议
1. **紧急处理**：清理 `/usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2` 分区中的大文件，或考虑扩容该分区。
2. **谨慎操作**：在清理任何文件前，请先自行确认文件用途，避免误删重要数据。
3. **定期检查**：建议设置磁盘空间监控，当某分区使用率超过 80% 时及时清理。
```

模型生成的报告不一定准确，建议与任务管理器中的内存占用、磁盘剩余空间进行对比，并确认报告中提到的大文件是否真实存在。如果使用的是本地模型，内存占用排行中很可能会出现 `ollama`。另外，同名进程的内存是直接相加的，共享内存会被重复计算，浏览器这类多进程程序的数值会偏大。

## 总结

Deep Agents 不需要定义节点与边，只需要描述有哪些子智能体、各自能做什么，写起来很方便，代价是执行过程不完全可控。像一些工作流任务，步骤其实是固定的，使用 LangGraph 甚至一个普通脚本也能完成。后续不妨尝试添加一个检查网络的子智能体，或者清理临时文件的工具。涉及删除文件这类操作时，记得配合 `interrupt_on` 参数，在执行前进行人工确认。

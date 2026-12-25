[TOC]

智能体通过调用工具，可以完成查询数据、读写文件等各种操作。在实际使用中，工具和模型的调用并不总是成功的，网络抖动、服务重启都会导致程序异常退出。另外，像删除文件、发送邮件这类操作一旦执行就无法撤销，完全交给模型决定存在一定的风险。LangChain 提供了 Middleware 机制，可以在不修改工具代码的情况下，为智能体添加重试、模型切换和人工审批等功能。本文将通过一个“清理下载文件夹”的示例，展示如何使用 Middleware 实现这些功能。

## 基础概念

### 什么是 Middleware

在之前的博客中，使用过 `create_agent()` 与 `create_deep_agent()` 创建智能体。智能体的执行过程是一个循环：调用模型，执行模型指定的工具，再将结果返回给模型，直到模型不再调用工具为止。[Middleware](https://docs.langchain.com/oss/python/langchain/middleware/overview) 是这个循环中的**钩子**，可以在模型调用和工具调用的前后执行自定义的逻辑。

![](1.png)

常用的钩子如下：

| 钩子 | 执行时机 |
| :-: | :-: |
| `before_agent` / `after_agent` | 智能体开始、结束时，各执行一次 |
| `before_model` / `after_model` | 每次模型调用之前、之后 |
| `wrap_model_call` | 包裹模型调用，可以决定调用几次、调用哪个模型 |
| `wrap_tool_call` | 包裹工具调用，可以决定是否执行、执行几次 |

上一篇博客中记录工具调用的 `tool_logger()` 方法，使用的就是 `wrap_tool_call`。对于一些常见的功能，LangChain 已经内置了实现，例如：

| Middleware | 作用 |
| :-: | :-: |
| `ToolRetryMiddleware` | 工具调用失败时重试 |
| `ModelRetryMiddleware` | 模型调用失败时重试 |
| `ModelFallbackMiddleware` | 模型调用失败时切换到备用模型 |
| `HumanInTheLoopMiddleware` | 执行工具前暂停，等待人工确认 |

### 什么是 Human-in-the-Loop

Human-in-the-Loop（人在环）是指在程序自动执行的过程中加入**人工干预**的环节。对于智能体来说，就是在执行某些工具之前先暂停，由人决定同意、修改还是拒绝，然后再继续执行。

## 环境搭建与配置

### 下载模型

这里仍然使用 Ollama 运行本地模型，安装方法可以参考之前的博客。本文需要两个支持 `tools` 的模型，`qwen3.5:9b` 作为主模型，`qwen3.5:4b` 作为备用模型。在命令行中执行以下命令下载模型：

```shell
ollama pull qwen3.5:9b
ollama pull qwen3.5:4b
```

### 安装 LangChain

创建 Python 虚拟环境（需要 Python 3.11 及以上版本）：

```shell
# 创建文件夹
mkdir -p ~/middleware-demo
cd ~/middleware-demo
# 创建虚拟环境
python -m venv .venv
source .venv/bin/activate
```

执行以下命令安装需要的包：

```shell
pip install "langchain>=1.7,<2" langchain-ollama
```

项目结构如下：

```shell
.
├── demo
│   ├── downloads   # 待清理的下载文件夹
│   └── backup      # 备份目录
├── tools.py        # 清理文件用的工具
└── main.py         # 主程序
```

## 定义工具

清理文件需要三个工具：列出文件、备份文件和删除文件。由于程序会真的删除文件，这里使用代码生成一个演示目录，不要直接指向自己的下载文件夹。新建 `tools.py`：

```python
import os
import shutil
import time
from pathlib import Path

DEMO = Path(__file__).parent / "demo"
DOWNLOADS = DEMO / "downloads"
BACKUP = DEMO / "backup"

_backup_attempts = 0


def make_demo_files():
    """重新生成演示文件。"""
    shutil.rmtree(DEMO, ignore_errors=True)
    DOWNLOADS.mkdir(parents=True)
    BACKUP.mkdir()
    # 文件名和距今天数
    for name, days in [("setup_v1.0.exe", 90), ("video_cache.tmp", 45), ("毕业论文_最终版.docx", 60), ("会议纪要.txt", 2)]:
        path = DOWNLOADS / name
        path.write_text("demo", encoding="utf-8")
        modified = time.time() - days * 86400
        os.utime(path, (modified, modified))


def _find(filename: str) -> Path | None:
    """只接受下载文件夹中的文件名，不接受路径。"""
    path = DOWNLOADS / filename
    return path if Path(filename).name == filename and path.is_file() else None


def list_files() -> str:
    """列出下载文件夹中的所有文件，以及每个文件距上次修改的天数。"""
    files = [f"{path.name}：{(time.time() - path.stat().st_mtime) / 86400:.0f} 天前修改"
             for path in DOWNLOADS.iterdir() if path.is_file()]
    return "\n".join(files) or "文件夹是空的"


def backup_file(filename: str) -> str:
    """将下载文件夹中的一个文件备份到云盘。

    Args:
        filename: 文件名，不包含路径。
    """
    global _backup_attempts
    _backup_attempts += 1
    print(f"    备份 {filename}，累计第 {_backup_attempts} 次请求")
    if _backup_attempts <= 2:    # 模拟网络抖动，前两次请求失败
        raise ConnectionError("连接云盘超时")

    path = _find(filename)
    if path is None:
        return f"文件不存在：{filename}"
    shutil.copy2(path, BACKUP / path.name)
    return f"{filename} 备份成功"


def delete_file(filename: str) -> str:
    """删除下载文件夹中的一个文件，删除前必须先备份。

    Args:
        filename: 文件名，不包含路径。
    """
    path = _find(filename)
    if path is None:
        return f"文件不存在：{filename}"
    if not (BACKUP / path.name).is_file():
        return f"{filename} 尚未备份，拒绝删除"
    path.unlink()
    return f"{filename} 已删除"
```

这里使用本地的 `backup` 目录来代替云盘，并让前两次备份请求抛出 `ConnectionError`，用于模拟网络不稳定的情况。`delete_file()` 在删除之前会检查备份是否存在，虽然在提示词中也可以要求模型“先备份再删除”，但模型不一定每次都遵守，必须执行的规则最好写在代码里。

## 创建智能体

在开始之前，先创建一个不带 Middleware 的智能体。这里只提供列出和备份两个工具，删除工具等添加了人工审批后再提供。新建 `main.py`：

```python
from langchain.agents import create_agent
from langchain_ollama import ChatOllama

from tools import backup_file, list_files, make_demo_files

model = ChatOllama(model="qwen3.5:9b", temperature=0, reasoning=False)

agent = create_agent(
    model=model,
    tools=[list_files, backup_file],
    system_prompt="你是文件清理助手。先调用 list_files 查看文件，再调用 backup_file 逐个备份超过 30 天未修改的文件。",
)

make_demo_files()
result = agent.invoke({"messages": [{"role": "user", "content": "帮我备份下载文件夹中的旧文件。"}]})

for message in result["messages"]:
    message.pretty_print()
```

执行以下命令运行程序：

```shell
python main.py
```

可以看到程序在调用 `backup_file` 时抛出 `ConnectionError: 连接云盘超时` 并退出。`create_agent()` 默认只会将工具的参数错误返回给模型，工具内部抛出的其它异常会直接向外抛出。

![](4.png)

## 添加工具重试

网络超时这类错误，稍后重试一般就能成功。`ToolRetryMiddleware` 可以在工具抛出异常时自动重试，将其传入 `middleware` 参数即可。

```python
from langchain.agents.middleware import ToolRetryMiddleware

tool_retry = ToolRetryMiddleware(
    max_retries=2,                                  # 最多重试 2 次，加上第一次共执行 3 次
    tools=["backup_file"],                          # 只对备份工具生效
    retry_on=(ConnectionError, TimeoutError),       # 只重试网络类错误
    initial_delay=1.0,                              # 第一次重试前等待 1 秒
    backoff_factor=2.0,                             # 之后每次等待时间翻倍
    on_failure=lambda e: f"备份失败：{e}。不要再次尝试，请告知用户。",
)

agent = create_agent(
    model=model,
    tools=[list_files, backup_file],
    system_prompt="你是文件清理助手。先调用 list_files 查看文件，再调用 backup_file 逐个备份超过 30 天未修改的文件。",
    middleware=[tool_retry],
)
```

再次运行程序，可以看到备份请求失败两次后重试成功，程序正常结束。重试是在工具调用内部完成的，模型并不知道中间失败过，也就不会消耗额外的 token。

![](5.png)

其中几个参数的说明如下：

* `tools`：默认对所有工具生效。建议只对重复执行没有副作用的工具开启重试，例如查询数据。像发送邮件这类操作，请求超时并不代表没有执行成功，重试可能会导致重复发送。
* `retry_on`：默认会重试几乎所有异常。文件不存在、没有权限这类错误重试也无法解决，建议指定异常类型。
* `on_failure`：重试次数用完后的处理方式。默认值 `"continue"` 将错误信息作为工具结果返回给模型，`"error"` 直接抛出异常，也可以传入一个方法自定义返回的内容。默认的错误信息以 `Please try again.` 结尾，模型可能会继续调用该工具，因此这里替换成了自定义的提示。

## 添加模型重试与切换

模型调用同样可能失败，例如接口限流、服务重启、显存不足等。`ModelRetryMiddleware` 用于重试模型调用，`ModelFallbackMiddleware` 用于在主模型不可用时切换到备用模型。

这里模拟一个场景：主模型部署在远程服务器上，本机运行一个小模型作为备用。将主模型的地址指向一个没有服务监听的端口 `9999`，表示服务器宕机。为了观察请求发给了哪个模型，再使用 `@wrap_model_call` 编写一个打印日志的 Middleware。在 `main.py` 中使用以下代码替换原来的 `model`：

```python
import httpx
from langchain.agents.middleware import ModelFallbackMiddleware, ModelRetryMiddleware, wrap_model_call

# 主模型：用一个不存在的地址模拟远程服务器宕机
model = ChatOllama(model="qwen3.5:9b", base_url="http://localhost:9999", temperature=0, reasoning=False, client_kwargs={"timeout": httpx.Timeout(connect=1.0,read=3.0,write=1.0,pool=1.0,)})
# 备用模型：本机的小模型
backup_model = ChatOllama(model="qwen3.5:4b", base_url="http://localhost:11434", temperature=0, reasoning=False)


@wrap_model_call
def log_model_call(request, handler):
    """打印每一次模型请求"""
    print(f"[模型] {request.model.model}  {request.model.base_url}")
    return handler(request)


model_fallback = ModelFallbackMiddleware(backup_model)
model_retry = ModelRetryMiddleware(max_retries=2, initial_delay=1.0, on_failure="error")
```

然后修改 `create_agent()` 的 `middleware` 参数：

```python
middleware=[model_fallback, model_retry, log_model_call, tool_retry],
```

运行程序，可以看到每次调用模型时，先向 `qwen3.5:9b` 请求 3 次，全部失败后切换至 `qwen3.5:4b`。

![](6.png)

需要注意 `middleware` 列表的顺序，靠前的 Middleware 在外层，靠后的在内层。这里 `model_fallback` 在 `model_retry` 的外层，表示每个模型都会先进行重试，重试失败后再切换模型。`log_model_call` 放在最内层，每一次请求都能打印出来。

![](2.png)

还需要注意 `on_failure` 参数。`ModelRetryMiddleware` 的默认值是 `"continue"`，重试失败后会返回一条包含错误信息的 `AIMessage`，外层的 `ModelFallbackMiddleware` 没有捕获到异常，也就不会切换模型。因此配合模型切换使用时，需要设置为 `"error"`。可以尝试去掉这个参数，对比一下运行结果。

另外，`ModelFallbackMiddleware` 在下一次调用时仍然会先请求主模型，如果主模型长时间不可用，每次调用都要等待重试结束，这种情况可以适当减少重试次数。使用云端模型时，还可以通过 `retry_on` 和 `fallback_on` 参数指定异常类型，例如 API Key 错误应当直接报错，而不是切换到备用模型。

## 添加人工审批

下面将删除工具提供给智能体。`HumanInTheLoopMiddleware` 能够在执行指定的工具之前暂停程序，等待人工处理。执行流程如下图所示。

![](3.png)

暂停和恢复使用的是 LangGraph 的 `interrupt` 机制，暂停时需要保存当前的状态，因此必须设置 `checkpointer`。这一点和之前介绍的对话历史记录是一样的。添加以下代码：

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver


def describe_delete(tool_call, state, runtime):
    """生成展示给审批人的说明"""
    filename = tool_call["args"].get("filename", "")
    status = "已备份" if (BACKUP / filename).is_file() else "未备份"
    return f"申请删除文件：{filename}（{status}）"


human_approval = HumanInTheLoopMiddleware(
    interrupt_on={
        "delete_file": {
            "allowed_decisions": ["approve", "edit", "reject"],
            "description": describe_delete,
        }
    }
)
```

`interrupt_on` 用于指定哪些工具需要审批，没有列出的工具会直接执行。`allowed_decisions` 限定了审批人可以做出的决定：

| 类型 | 说明 |
| :-: | :-: |
| `approve` | 同意，按原参数执行工具 |
| `edit` | 修改参数后执行 |
| `reject` | 拒绝执行，可以附带理由告诉模型 |
| `respond` | 不执行工具，将人的回复直接作为工具结果 |

其中 `respond` 适用于“向用户提问”这类工具，本文没有用到。

调用智能体时指定 `version="v2"`，程序暂停后可以从返回结果的 `interrupts` 属性中获取待审批的操作。处理完成后，使用 `Command(resume=...)` 将审批结果传回，智能体从暂停的位置继续执行。模型可能一次申请删除多个文件，审批结果的数量和顺序需要与申请一一对应。下面的 `ask_human()` 方法用于在命令行中处理审批请求：

```python
def ask_human(action):
    """在命令行中处理一个审批请求"""
    print(f"\n{action['description']}")
    while True:
        choice = input("同意(y) / 拒绝(n) / 修改文件名(e)：").strip().lower()
        if choice == "y":
            return {"type": "approve"}
        if choice == "n":
            reason = input("拒绝理由：").strip()
            return {"type": "reject", "message": reason or "用户要保留这个文件"}
        if choice == "e":
            filename = input("新的文件名：").strip()
            return {"type": "edit", "edited_action": {"name": action["name"], "args": {"filename": filename}}}
```

## 完整程序

最后将前面的内容组合起来，`main.py` 完整的代码如下：

```python
import httpx
from langchain.agents import create_agent
from langchain.agents.middleware import (
    HumanInTheLoopMiddleware,
    ModelFallbackMiddleware,
    ModelRetryMiddleware,
    ToolRetryMiddleware,
    wrap_model_call,
)
from langchain_ollama import ChatOllama
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

from tools import BACKUP, backup_file, delete_file, list_files, make_demo_files

# 主模型：用一个不存在的地址模拟远程服务器宕机
model = ChatOllama(model="qwen3.5:9b", base_url="http://localhost:9999", temperature=0, reasoning=False, client_kwargs={"timeout": httpx.Timeout(connect=1.0,read=3.0,write=1.0,pool=1.0,)})
# 备用模型：本机的小模型
backup_model = ChatOllama(model="qwen3.5:4b", base_url="http://localhost:11434", temperature=0, reasoning=False)


@wrap_model_call
def log_model_call(request, handler):
    """打印每一次模型请求"""
    print(f"[模型] {request.model.model}  {request.model.base_url}")
    return handler(request)


def describe_delete(tool_call, state, runtime):
    """生成展示给审批人的说明"""
    filename = tool_call["args"].get("filename", "")
    status = "已备份" if (BACKUP / filename).is_file() else "未备份"
    return f"申请删除文件：{filename}（{status}）"


def ask_human(action):
    """在命令行中处理一个审批请求"""
    print(f"\n{action['description']}")
    while True:
        choice = input("同意(y) / 拒绝(n) / 修改文件名(e)：").strip().lower()
        if choice == "y":
            return {"type": "approve"}
        if choice == "n":
            reason = input("拒绝理由：").strip()
            return {"type": "reject", "message": reason or "用户要保留这个文件"}
        if choice == "e":
            filename = input("新的文件名：").strip()
            return {"type": "edit", "edited_action": {"name": action["name"], "args": {"filename": filename}}}


model_fallback = ModelFallbackMiddleware(backup_model)
model_retry = ModelRetryMiddleware(max_retries=2, initial_delay=1.0, on_failure="error")
tool_retry = ToolRetryMiddleware(
    max_retries=2,
    tools=["backup_file"],
    retry_on=(ConnectionError, TimeoutError),
    initial_delay=1.0,
    backoff_factor=2.0,
    on_failure=lambda e: f"备份失败：{e}。不要再次尝试，请告知用户。",
)
human_approval = HumanInTheLoopMiddleware(
    interrupt_on={
        "delete_file": {
            "allowed_decisions": ["approve", "edit", "reject"],
            "description": describe_delete,
        }
    }
)

agent = create_agent(
    model=model,
    tools=[list_files, backup_file, delete_file],
    system_prompt=(
        "你是文件清理助手。超过 30 天未修改的文件都需要清理。"
        "不要向用户提问或征求同意，直接按以下步骤执行：\n"
        "1. 调用 list_files 查看文件；\n"
        "2. 对需要清理的文件调用 backup_file 备份；\n"
        "3. 备份成功后调用 delete_file 删除，系统会自动向用户确认是否放行；\n"
        "4. 用户拒绝的文件不要再次尝试，最后汇总结果。\n"
        "注意：删除前的确认由系统机制处理，你无需在对话中询问用户。"
    ),
    middleware=[model_fallback, model_retry, log_model_call, human_approval, tool_retry],
    checkpointer=InMemorySaver(),
)

if __name__ == "__main__":
    make_demo_files()
    config = {"configurable": {"thread_id": "cleanup-1"}}
    result = agent.invoke(
        {"messages": [{"role": "user", "content": "帮我清理下载文件夹。"}]},
        config,
        version="v2",
    )

    while result.interrupts:    # 只要还有待审批的操作就继续处理
        actions = result.interrupts[0].value["action_requests"]
        decisions = [ask_human(action) for action in actions]
        result = agent.invoke(Command(resume={"decisions": decisions}), config, version="v2")

    print("\n===== 最终回复 =====")
    print(result.value["messages"][-1].content)
```

代码中的 `thread_id` 用于标识会话，恢复执行时需要与暂停时一致。`InMemorySaver` 将状态保存在内存中，程序退出后就会丢失。如果审批需要等待较长时间，可以换成之前介绍过的 `PostgresSaver` 进行持久化。

执行以下命令运行程序：

```shell
python main.py
```

程序执行到删除操作时会暂停并等待输入。

![](7.png)

毕业论文超过 30 天没有修改，符合清理的规则，但显然不应该删除，这类情况很难事先用规则描述清楚，通过人工审批可以避免误删。本地小模型可能会出现漏掉文件、没有备份就申请删除的情况。对于后者，审批信息中会显示“未备份”，即使同意了，`delete_file()` 也会拒绝执行。还可以再运行一次，在审批时输入 `e` 修改文件名。修改后的工具结果前会附加一段说明，告诉模型这次调用被人工修改过，避免模型重新申请原来的操作。

除了本文用到的几个，LangChain 还内置了限制调用次数的 `ModelCallLimitMiddleware`、处理敏感信息的 `PIIMiddleware`、压缩对话历史的 `SummarizationMiddleware` 等。`create_deep_agent()` 同样支持 `middleware` 参数，后续不妨给上一篇的电脑体检应用添加一个清理临时文件的工具，再配合人工审批使用。

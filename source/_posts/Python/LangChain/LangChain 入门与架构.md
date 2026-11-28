---
title: LangChain 入门与架构
tags:
  - LangChain
  - 大模型
  - create_agent
  - tool
categories:
  - Python
  - LangChain
date: 2026-11-14 20:00:00
---

# 一、LangChain 是什么

LangChain 是当前最主流的 **LLM（大语言模型）应用开发框架**，目标是让你用统一、简洁的方式把大模型集成到自己的程序里，并快速搭建 Agent、RAG 等高级应用。

它的价值概括为三点：

1. **统一 API**：不同模型厂商（OpenAI、DeepSeek、Ollama、阿里云 DashScope 等）的接口各不相同，LangChain 提供统一的模型、消息、工具抽象，切换模型几乎不用改代码。
2. **工具箱**：把社区沉淀的常见模式（工具调用、会话记忆、Agent、RAG、结构化输出等）提炼成即用组件，不用从零造轮子。
3. **生态整合**：通过一个个独立的集成包，对接向量库（Milvus）、嵌入模型（Ollama/DashScope）、MCP 服务器、文档加载器等第三方能力。

> 一句话：LangChain 不是「又一个模型 SDK」，而是站在模型 SDK 之上的一层**抽象与编排框架**。

### 1.1 1.x 统一 API vs 0.x 旧 API（重要，必看）

LangChain 在 2025 年底发布了 **1.0 版本**，对 API 做了大幅重构，新旧写法差异很大。**网上大量教程仍停留在 0.x 时代**，看教程时务必分清版本，否则代码根本跑不起来。

| 能力 | 0.x 旧写法（已过时） | 1.x 新写法（本笔记采用） |
| ---- | -------------------- | ------------------------ |
| 初始化模型 | `ChatOpenAI(model="gpt-4")` | `init_chat_model("deepseek-v4-flash")` |
| 创建 Agent | `create_openai_functions_agent` + `AgentExecutor` | `create_agent(model=..., tools=...)` |
| 工具 | `@tool` + `StructuredTool` | `@tool`（`langchain.tools`） |
| 消息 | `langchain.schema` 下的消息类 | `langchain.messages` 下的消息类 |
| 提示词 | `PromptTemplate` + `LLMChain`（已废弃） | 直接用消息列表 / `system_prompt` |

本笔记全部基于 **LangChain 1.x** 新 API。你练习代码里 `langchain` 包的版本是 1.5.x、`langchain-core` 是 1.8.x，属于 1.x 生态。

### 1.2 分层架构

LangChain 1.x 把包拆成了几个层次，理解这个结构对排查依赖问题很有帮助：

| 包 | 作用 |
| ---- | ---- |
| `langchain-core` | 核心抽象：消息、模型基类、工具、文档、向量存储接口等（所有包的地基） |
| `langchain` | 高层 API：`init_chat_model`、`create_agent`、`langchain.tools` 等，日常直接用这个 |
| `langchain-openai` / `langchain-deepseek` / `langchain-ollama` 等 | 各模型厂商的集成包 |
| `langchain-text-splitters` | 文档切分器 |
| `langchain-milvus` | Milvus 向量库集成 |
| `langchain-mcp-adapters` | MCP 协议适配器 |

> 注意：`langchain-community` 正在被逐步废弃（`sunset`），新代码优先使用独立的集成包（如 `langchain-ollama`），不要再用 `langchain_community`。

---

# 二、环境准备

### 2.1 依赖安装

你项目 `hm-insurance/agent-service` 里的核心依赖（`pyproject.toml`）：

```toml
dependencies = [
    "langchain>=1.3.14",
    "langchain-deepseek>=1.1.0",      # DeepSeek 模型
    "langchain-openai",                # OpenAI 兼容接口（伪装 OpenAI）
    "langchain-ollama>=1.1.0",         # 本地 Ollama 模型
    "langchain-text-splitters>=1.1.2", # 文档切分
    "langchain-milvus>=0.4.0",         # Milvus 向量库
    "langchain-mcp-adapters>=0.3.0",   # MCP 集成
]
```

用 `uv` 或 `pip` 安装：

```bash
pip install langchain langchain-deepseek langchain-openai langchain-ollama
```

### 2.2 API Key 与 .env

模型调用需要 API Key。标准做法是把密钥放在项目根目录的 `.env` 文件，用 `python-dotenv` 加载，**不要把密钥写死在代码里**：

```python
# .env 文件内容（示例）
DEEPSEEK_API_KEY=sk-xxxx
DASHSCOPE_API_KEY=sk-yyyy

# Python 里加载
from dotenv import load_dotenv
load_dotenv()          # 读取 .env，注入系统环境变量
```

之后用 `os.getenv("DEEPSEEK_API_KEY")` 即可读取。

---

# 三、快速入门（完整示例）

用 LangChain 搭建一个「会查天气、会算平方根」的 Agent，只需四步（摘自练习代码 `day05/02.LangChain快速入门.ipynb`）：

```python
from langchain.agents import create_agent
from langchain.tools import tool
from dotenv import load_dotenv

load_dotenv()   # 1. 加载环境变量

# 2. 定义工具：就是给普通函数加 @tool 装饰器
@tool
def get_weather(location: str):
    """查询指定 location 的天气"""
    return f"Current weather in {location} is sunny"

@tool
def square_root(x: float) -> float:
    """求 x 的平方根"""
    return x ** 0.5

# 3. 创建 Agent：绑定模型和工具
agent = create_agent(
    model="deepseek-v4-flash",          # 直接传模型名字即可
    tools=[get_weather, square_root]
)

# 4. 调用 Agent：invoke 传入含 messages 的字典
response = agent.invoke({
    "messages": [{"role": "user", "content": "杭州天气如何？"}]
})

print(response["messages"][-1].content)
# 杭州目前天气晴朗（sunny）☀️
```

这段代码浓缩了 LangChain 的核心使用范式：

- **`@tool`**：把一个普通 Python 函数包装成「工具」，LLM 就能识别并调用它。
- **`create_agent`**：一个函数创建完整的 Agent，内部封装了「调用模型 → 判断是否要调工具 → 执行工具 → 再调模型」的循环。
- **`invoke`**：统一的调用入口，传入 `{"messages": [...]}`，返回 `{"messages": [...]}`。

---

# 四、工具调用的底层原理（理解 Agent 的关键）

`create_agent` 之所以能「自动调用工具」，底层是模型的 **Function Calling / Tool Calling** 能力。为了真正理解 Agent，先看**手动实现工具调用**的完整流程（摘自练习代码 `day05/01.toolcalling测试.ipynb`，用 OpenAI SDK 直连 DeepSeek）：

### 4.1 定义工具描述

LLM 本身不会执行函数，它只会「决定调用哪个工具、传什么参数」。所以我们要把工具的描述（JSON Schema）告诉模型：

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get weather of a location, the user should supply a location first.",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {"type": "string",
                                 "description": "The city and state, e.g. San Francisco, CA"}
                },
                "required": ["location"]
            }
        }
    }
]
```

### 4.2 调用模型，得到 tool_calls

```python
response = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=messages,
    tools=tools,                                    # 告诉模型有哪些工具
)
message = response.choices[0].message
# message.tool_calls 里是模型决定要调用的工具名和参数
```

关键点：**模型返回的不是最终答案，而是一个 `tool_calls`**（要调哪个工具、参数是什么）。这就是「函数调用」的本质。

### 4.3 执行工具，把结果传回模型

```python
def execute_tool(message, messages):
    tool_call = message.tool_calls[0]
    tool_name = tool_call.function.name
    tool_args = json.loads(tool_call.function.arguments)

    result = tools_by_name[tool_name](**tool_args)   # 真正执行 Python 函数

    messages.append(message)                          # 把 AI 的 tool_calls 消息加进去
    messages.append({                                 # 把工具结果加进去
        "role": "tool",
        "tool_call_id": tool_call.id,
        "content": result
    })
    return messages
```

### 4.4 再次调用模型得到最终答案

```python
message = send_messages(messages)   # 模型根据工具结果生成最终回复
print(f"AI> {message.content}")
```

整个流程是一个**循环**：

```
用户提问 → LLM 返回 tool_calls → 执行工具 → 把结果反馈给 LLM → LLM 生成最终答案
```

`create_agent` 帮我们自动完成了这个循环，而手动实现能让你看清 Agent 的内部机制——这也是第 3 篇《Agent 与工具》要深入讲的内容。

---

# 五、消息格式：dict 与消息类

从上面的例子可以看到，LangChain 里消息有两种等价写法（第 2 篇会展开）：

```python
# 写法一：dict（简单直观）
{"role": "user", "content": "你好"}

# 写法二：消息类（更规范，带类型）
from langchain.messages import HumanMessage
HumanMessage("你好")
```

`role` 的取值：`"system"`（系统指令）、`"user"`（用户）、`"assistant"`（AI 回复）、`"tool"`（工具结果）。模型调用时，这四种消息构成完整的多轮对话上下文。

---

# 小结

本篇是 LangChain 的地基，需要记住：

1. **LangChain 是 LLM 应用的抽象与编排框架**，核心价值是统一 API + 工具箱 + 生态。
2. **1.x 新 API 与 0.x 旧 API 差异巨大**：`init_chat_model` / `create_agent` 是新写法，`ChatOpenAI` / `LLMChain` 是旧写法，看教程先辨版本。
3. **分层包结构**：`langchain-core`（地基）→ `langchain`（高层）→ 各集成包；`langchain-community` 正被废弃。
4. **工具调用本质**：模型不执行函数，只返回 `tool_calls`，由代码执行工具后把结果传回模型，如此循环。
5. **统一范式**：`@tool` 定义工具 → `create_agent` 组装 → `invoke({"messages": [...]})` 调用。

> 本篇示例摘自练习代码 `hm-insurance/agent-service/notebooks/day05/01.toolcalling测试.ipynb`、`02.LangChain快速入门.ipynb`。

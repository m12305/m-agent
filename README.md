# 🤖 Agent-demo — 通用 AI Agent 框架

一个**模块化、可扩展**的 AI Agent 开发框架，基于 LangChain / LangGraph 构建。适合作为 Agent 项目的**起点模板**。

---

## 📁 项目结构

```
Agent-demo/
├── main.py                      # 🚀 入口 — 交互式对话
│
├── config/settings.py           # ⚙️ 全局配置 (模型、记忆、日志)
├── models/llm.py                # 📡 模型接入 — 多 Provider 工厂
│                                #    OpenAI / DeepSeek / Anthropic
├── tools/
│   ├── base.py                  # 🔧 工具定义 — @tool 装饰器 + 内置工具
│   └── registry.py              # 📦 ToolRegistry 工具注册中心
├── memory/
│   ├── buffer.py                # 💾 对话缓冲 + 滑动窗口
│   ├── summary.py               # 📝 LLM 摘要压缩
│   └── manager.py               # 🧠 MemoryManager 统一接口
├── agents/
│   ├── base.py                  # 📋 BaseAgent 抽象基类
│   └── chat_agent.py            # 🤖 ChatAgent — LangGraph ReAct 封装
└── utils/logger.py              # 📊 统一日志
```

---

## 🚀 快速开始

### 1. 安装依赖

```bash
cd Agent-demo
pip install -r requirements.txt
```

### 2. 配置 API Key

```bash
cp .env.example .env
# 编辑 .env，至少填一个 API Key (推荐 DeepSeek，便宜好用)
```

### 3. 启动对话

```bash
python main.py
```

**启动选项**:
```bash
python main.py --provider openai         # 指定模型
python main.py --strategy buffer         # 记忆策略
python main.py --no-stream               # 禁用流式输出
python main.py --no-tools                # 不加载内置工具
```

---

## 📖 核心模块

### 模型接入 (`models/llm.py`)

```python
from models import get_model, CAN_RUN

model = get_model()                    # 自动检测 (DeepSeek > OpenAI)
model = get_model(provider="openai")   # 指定 Provider
model = get_model(temperature=0.0)     # 确定性输出
```

### 工具定义 (`tools/`)

```python
from langchain_core.tools import tool
from tools import ToolRegistry

# 自定义工具
@tool
def my_tool(param: str) -> str:
    """工具描述"""
    return f"结果: {param}"

# 注册
registry = ToolRegistry()
registry.register(my_tool, category="custom", tags=["示例"])
```

### 记忆管理 (`memory/`)

```python
from memory import MemoryManager

memory = MemoryManager(strategy="window", max_turns=10)
memory.add_user_message("你好")
memory.add_assistant_message("你好！")
context = memory.get_context()  # → [SystemMessage, HumanMessage, AIMessage]
```

### ChatAgent (`agents/`)

```python
from agents import ChatAgent

# 创建 Agent
agent = ChatAgent(
    provider="deepseek",
    temperature=0.3,
    memory_strategy="window",
    system_prompt="你是一个幽默的助手",
)

# 对话
response = agent.chat("现在几点了？")

# 流式输出
for chunk in agent.chat_stream("讲个笑话"):
    print(chunk, end="", flush=True)

# 重置对话
agent.reset()
```

---

## 🎯 设计原则

| 原则 | 说明 |
|------|------|
| **模块化** | 每个模块独立，可单独使用或替换 |
| **可扩展** | 继承 `BaseAgent` 创建自定义 Agent |
| **渐进式** | 从简单对话开始，逐步添加工具和记忆 |
| **中文优先** | 所有注释和提示词都是中文 |

---

## 🛠️ 扩展指南

### 添加自定义工具

```python
# 1. 定义工具
@tool
def search_web(query: str) -> str:
    """搜索互联网获取信息"""
    return f"搜索结果: ..."

# 2. 创建 Agent 时注入
agent = ChatAgent(custom_tools=[search_web])
```

### 创建新的 Agent 类型

```python
from agents import BaseAgent

class MyAgent(BaseAgent):
    def _setup(self, **kwargs):
        self.model = get_model()
        # ... 自定义初始化

    def _execute(self, user_input: str) -> str:
        # ... 自定义执行逻辑
        return "响应"
```

### 切换记忆策略

```python
agent.memory.switch_strategy("summary")  # 切换到摘要压缩
agent.memory.switch_strategy("buffer")   # 切换到全量保存
```

---

## 📋 内置命令

在交互模式中可用:

| 命令 | 功能 |
|------|------|
| `/help` | 显示帮助 |
| `/reset` | 重置对话历史 |
| `/tools` | 显示可用工具 |
| `/memory` | 显示记忆状态 |
| `/stream` | 切换流式输出 |
| `/exit` | 退出程序 |

---

## 📄 License

MIT

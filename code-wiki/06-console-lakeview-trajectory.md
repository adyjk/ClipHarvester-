# 06 控制台、Lakeview 与轨迹记录

对应文件：

- `trae_agent/utils/cli/cli_console.py`
- `trae_agent/utils/cli/simple_console.py`
- `trae_agent/utils/cli/rich_console.py`
- `trae_agent/utils/cli/console_factory.py`
- `trae_agent/utils/lake_view.py`
- `trae_agent/utils/trajectory_recorder.py`

这三部分都属于“可观测性”能力：不改变 Agent 决策，但决定了用户如何看到执行过程、如何复盘、如何做研究分析。

## 1. 控制台体系

### 1.1 枚举与基类

源码：[cli_console.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/cli/cli_console.py)

```python
class ConsoleMode(Enum):
    RUN = "run"                  # 单任务，执行完退出
    INTERACTIVE = "interactive"  # 多任务，保持会话

class ConsoleType(Enum):
    SIMPLE = "simple"
    RICH = "rich"
```

`CLIConsole` 抽象方法：

| 方法 | 作用 |
| --- | --- |
| `start()` | 启动控制台主循环 |
| `update_status(step, execution)` | 接收 Agent 状态更新 |
| `print_task_details(details)` | 打印任务配置 |
| `print(message, color, bold)` | 通用输出 |
| `get_task_input()` | 交互模式读取任务 |
| `get_working_dir_input()` | 交互模式读取工作目录 |
| `stop()` | 释放资源 |
| `set_lakeview(config)` | 注入 Lakeview 配置 |

辅助结构：

```python
@dataclass
class ConsoleStep:
    agent_step: AgentStep
    agent_step_printed: bool = False
    lake_view_panel_generator: asyncio.Task | None = None
```

`ConsoleStep` 用于记录某个步骤是否已经打印、是否已经启动 Lakeview 异步生成任务，避免重复展示。

### 1.2 状态样式

```python
AGENT_STATE_INFO = {
    AgentStepState.THINKING: ("blue", "🤔"),
    AgentStepState.CALLING_TOOL: ("yellow", "🔧"),
    AgentStepState.REFLECTING: ("magenta", "💭"),
    AgentStepState.COMPLETED: ("green", "✅"),
    AgentStepState.ERROR: ("red", "❌"),
}
```

`generate_agent_step_table(step)` 会把以下内容渲染成 Rich Table：

- 状态与步骤号；
- LLM 响应文本；
- 工具调用名称；
- 每个工具调用的参数与对应结果；
- 反思；
- 错误。

## 2. SimpleCLIConsole

源码：[simple_console.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/cli/simple_console.py)

### 2.1 展示策略

- 步骤在 `THINKING` / `CALLING_TOOL` 时**不打印**，只在 `COMPLETED` 或 `ERROR` 时打印一次；
- 打印时附带本步骤 Token 用量与累计 Token 用量；
- 若启用 Lakeview，会为该步骤创建异步面板生成任务；
- `start()` 轮询等待 `agent_execution` 进入 `COMPLETED` 或 `ERROR`，然后：
  1. 打印 Lakeview 汇总；
  2. 打印执行摘要。

### 2.2 执行摘要

包含：

| 指标 | 说明 |
| --- | --- |
| Task | 任务文本（超长截断） |
| Success | 成功/失败 |
| Steps | 步骤数 |
| Execution Time | 秒 |
| Total Tokens | 输入 + 输出 |
| Input Tokens | 输入 Token |
| Output Tokens | 输出 Token |

最终结果使用 `Panel(Markdown(final_result))` 展示，成功为绿框，失败为红框。

### 2.3 交互输入

- `get_task_input()`：打印 `Task:`，读取 `input()`；`exit`/`quit` 返回 `None`；
- `get_working_dir_input()`：打印 `Working Directory:`，读取 `input()`；
- 仅在 `ConsoleMode.INTERACTIVE` 下生效，否则返回 `None` / 空字符串。

### 2.4 Lakeview 面板

`_create_lakeview_step_display(step)`：

1. 调用 `LakeView.create_lakeview_step(step)`；
2. 若返回 `None` 则不展示；
3. 否则渲染为包含标签、任务描述、细节的 Panel。

## 3. RichCLIConsole

源码：[rich_console.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/cli/rich_console.py)

### 3.1 Textual App

`RichConsoleApp(App[None])` 负责 TUI：

| 组件 | 作用 |
| --- | --- |
| `Header(show_clock=True)` | 顶部标题与时钟 |
| `RichLog(id="execution_log")` | 执行日志 |
| `Input(id="task_input")` | 交互模式任务输入 |
| `Static(id="task_display")` | 当前任务展示 |
| `TokenDisplay(id="token_display")` | 底部 Token 统计 |
| `Footer()` | 快捷键提示 |

快捷键：

```python
BINDINGS = [
    ("ctrl+c", "quit", "Quit"),
    ("ctrl+q", "quit", "Quit"),
]
```

输入建议：

```python
SuggestFromList(["help", "exit", "status", "clear"])
```

### 3.2 命令处理

`handle_task_input()` 根据输入分发：

| 输入 | 行为 |
| --- | --- |
| `exit` / `quit` | 退出 |
| `help` | 显示命令帮助 |
| `clear` | 清空执行日志 |
| `status` | 显示 Agent 当前状态 |
| 其他 | 作为任务执行 |

执行时：

1. 设置 `is_running_task=True`；
2. 在 `task_display` 中显示当前任务；
3. 清空输入框；
4. `asyncio.create_task(_execute_task(task))`；
5. `_execute_task` 调用 `console_impl.agent.run(task, task_args)`；
6. `RUN` 模式完成后延迟 1 秒退出；`INTERACTIVE` 模式清空任务展示并重新聚焦输入框。

### 3.3 `RichCLIConsole`

实现 `CLIConsole` 接口：

- `start()`：创建并运行 `RichConsoleApp`；
- `update_status()`：把步骤写入日志；
- `print_task_details()`：写入任务详情；
- `print()`：写入带颜色的消息；
- `get_task_input()` / `get_working_dir_input()`：Rich 模式返回 `None` / 空字符串，输入由 Textual 处理；
- `set_agent_context(agent, trae_agent_config, config_file, trajectory_file)`：注入 Agent 与上下文；
- `set_initial_task(task)`：RUN 模式初始任务展示。

### 3.4 TokenDisplay

`TokenDisplay(Static)`：

- 重写 `render()` 输出当前 Token 统计；
- `update_tokens(agent_execution)` 从 `total_tokens` 读取输入/输出 Token。

## 4. ConsoleFactory

源码：[console_factory.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/cli/console_factory.py)

```python
ConsoleFactory.create_console(console_type, mode, lakeview_config)
ConsoleFactory.get_recommended_console_type(mode)
```

推荐策略：

| 模式 | 推荐类型 | 原因 |
| --- | --- | --- |
| `RUN` | `SIMPLE` | 单次任务，文本输出足够 |
| `INTERACTIVE` | `RICH` | 需要持续输入、日志区与 Token 状态栏 |

## 5. Lakeview

源码：[lake_view.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/lake_view.py)

### 5.1 目标

Lakeview 用**另一个 LLM** 对 Agent 每步行为做简短摘要与标签，降低阅读长轨迹的成本。它不参与任务决策，只生成展示信息。

### 5.2 两个核心提示词

#### EXTRACTOR_PROMPT

要求模型输出：

```xml
<task>...</task><details>...</details>
```

- `<task>`：不超过 10 个词，概括性、去 bug 细节；
- `<details>`：不超过 30 个词，补充具体细节。

示例：

```xml
<task>The agent is writing a reproduction test script.</task>
<details>The agent is writing "test_bug.py" to reproduce the bug ...</details>
```

#### TAGGER_PROMPT

要求模型从固定标签中选择：

| 标签 | 含义 | Emoji |
| --- | --- | --- |
| `WRITE_TEST` | 编写/修改复现测试 | ☑️ |
| `VERIFY_TEST` | 运行复现测试 | ✅ |
| `EXAMINE_CODE` | 查看/搜索/探索代码 | 👁️ |
| `WRITE_FIX` | 修改源码修复问题 | 📝 |
| `VERIFY_FIX` | 运行测试验证修复 | 🔥 |
| `REPORT` | 向用户报告完成/进展 | 📣 |
| `THINK` | 仅分析思考，无具体动作 | 🧠 |
| `OUTLIER` | 不属于以上类别的操作 | ⁉️ |

输出格式：

```xml
<tags>WRITE_TEST,VERIFY_TEST</tags>
```

### 5.3 `LakeView` 类

构造：

```python
LakeView(lakeview_config: LakeviewConfig | None)
```

- 配置为 `None` 时直接返回，不初始化模型；
- 否则创建独立的 `LLMClient`；
- `steps: list[str]` 保存已处理步骤文本。

主要方法：

| 方法 | 说明 |
| --- | --- |
| `extract_task_in_step(prev_step, this_step)` | 生成 task/details，最多重试 10 次直到标签完整 |
| `extract_tag_in_step(step)` | 生成标签，最多重试 10 次直到所有标签合法 |
| `_agent_step_str(agent_step)` | 把 LLM 响应与工具调用拼成文本 |
| `create_lakeview_step(agent_step)` | 组合任务描述与标签，返回 `LakeViewStep` |
| `get_label(tags, emoji=True)` | 把标签转成 `emoji + TAG` 形式 |

### 5.4 运行细节

- 两个抽取方法都会把 `temperature` 设为 `0.1`；
- 使用 `reuse_history=False`，避免污染主对话历史；
- `extract_tag_in_step()` 在历史步骤文本超过 `300_000` 字符时直接返回空列表，避免超长请求；
- 标签解析正则：

```python
tags_re = re.compile(r"<tags>([A-Z_,\s]+)</tags>")
```

- 若重试后仍不合法，返回空列表或空字符串，不抛异常。

### 5.5 与 Console 的集成

- `Agent.__init__` 根据 `enable_lakeview` 调用 `cli_console.set_lakeview(config.lakeview)`；
- `CLIConsole.set_lakeview()` 创建 `LakeView` 实例或设为 `None`；
- `SimpleCLIConsole` 在步骤完成时创建异步面板任务；
- `start()` 结束时等待所有面板任务并打印汇总。

### 5.6 注意点

- Lakeview 会额外消耗模型调用与 Token；
- 其提示词是面向“软件 bug 修复”场景设计的，通用任务下标签语义可能不完全匹配；
- `create_lakeview_step()` 中虽然计算了 `previous_step_str`，但当前实现没有把步骤追加到 `self.steps`，因此 `previous_step` 实际始终为 `(none)`；
- 轨迹记录器提供 `update_lakeview(step_number, summary)`，但当前主流程未调用，属于预留接口。

## 6. 轨迹记录

源码：[trajectory_recorder.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/trajectory_recorder.py)

### 6.1 文件位置

- 未指定路径：`trajectories/trajectory_YYYYMMDD_HHMMSS.json`；
- 指定 `--trajectory-file`：使用该路径；
- 路径会被 `resolve()` 为绝对路径；
- 父目录自动创建。

### 6.2 生命周期

```mermaid
sequenceDiagram
    participant A as Agent
    participant T as TraeAgent
    participant R as TrajectoryRecorder
    participant L as LLM Client

    A->>R: 构造
    A->>T: set_trajectory_recorder(R)
    T->>L: set_trajectory_recorder(R)
    T->>R: start_recording(task, provider, model, max_steps)
    loop 每次 LLM 调用
        L->>R: record_llm_interaction(...)
    end
    loop 每个 Agent 步骤
        T->>R: record_agent_step(...)
    end
    T->>R: finalize_recording(success, final_result)
```

### 6.3 数据结构

顶层字段：

```json
{
  "task": "",
  "start_time": "",
  "end_time": "",
  "provider": "",
  "model": "",
  "max_steps": 0,
  "llm_interactions": [],
  "agent_steps": [],
  "success": false,
  "final_result": null,
  "execution_time": 0.0
}
```

`llm_interactions[]` 单条：

```json
{
  "timestamp": "...",
  "provider": "anthropic",
  "model": "...",
  "input_messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."},
    {"role": "user", "tool_result": {"call_id": "...", "success": true, "result": "..."}}
  ],
  "response": {
    "content": "...",
    "model": "...",
    "finish_reason": "...",
    "usage": {
      "input_tokens": 0,
      "output_tokens": 0,
      "cache_creation_input_tokens": 0,
      "cache_read_input_tokens": 0,
      "reasoning_tokens": 0
    },
    "tool_calls": [
      {"call_id": "...", "name": "bash", "arguments": {}, "id": "..."}
    ]
  },
  "tools_available": ["bash", "str_replace_based_edit_tool"]
}
```

`agent_steps[]` 单条：

```json
{
  "step_number": 1,
  "timestamp": "...",
  "state": "completed",
  "llm_messages": [],
  "llm_response": {},
  "tool_calls": [],
  "tool_results": [],
  "reflection": null,
  "error": null,
  "lakeview_summary": "..."
}
```

### 6.4 方法

| 方法 | 作用 |
| --- | --- |
| `start_recording(task, provider, model, max_steps)` | 初始化元数据并立即保存 |
| `record_llm_interaction(...)` | 追加一次 LLM 请求/响应并保存 |
| `record_agent_step(...)` | 追加一个 Agent 步骤并保存 |
| `update_lakeview(step_number, summary)` | 为指定步骤补充 Lakeview 摘要并保存 |
| `finalize_recording(success, final_result)` | 写入结束时间、成功标志、最终结果、耗时 |
| `save_trajectory()` | 以 `indent=2, ensure_ascii=False` 写入 JSON |
| `get_trajectory_path()` | 返回轨迹绝对路径 |

### 6.5 序列化细节

- `LLMMessage` → `{role, content, tool_call?, tool_result?}`；
- `ToolCall` → `{call_id, name, arguments, id}`；
- `ToolResult` → `{call_id, success, result, error, id}`；
- Token 用量为 `None` 时使用 `0` 或 `null`；
- 每次追加都会立即 `save_trajectory()`，因此文件在运行过程中持续更新。

### 6.6 使用建议

- 轨迹文件适合做失败复盘、Prompt 调试、Token 成本分析；
- 由于每步都重写整个 JSON，超长轨迹会有 IO 开销；
- 评测脚本会把轨迹保存到每个实例目录下（见 [08-evaluation.md](./08-evaluation.md)）。

## 7. 可观测性链路总结

```text
BaseAgent
  ├── _update_cli_console() ──> CLIConsole.update_status()
  │                                  ├── SimpleCLIConsole 打印步骤
  │                                  └── RichConsoleApp 写日志
  ├── _record_handler() ───────> TrajectoryRecorder.record_agent_step()
  └── LLMClient.chat() ────────> TrajectoryRecorder.record_llm_interaction()

步骤完成
  └── Console._create_lakeview_step_display()
        └── LakeView.create_lakeview_step()
              ├── LLM 生成 task/details
              └── LLM 生成 tags
```

## 8. 注意事项

1. `SimpleCLIConsole.start()` 是轮询等待，依赖 Agent 更新 `agent_execution`；若控制台任务先被取消，需要确保不会悬挂。
2. Rich 模式在 `RUN` 结束后会自动退出 App，交互模式则保持运行。
3. Lakeview 的额外模型调用不写入主轨迹，仅通过 `update_lakeview()` 的预留接口关联。
4. 轨迹文件中的 `agent_steps[].llm_messages` 记录的是该步骤传入的完整消息列表，可能很大。
5. `TrajectoryRecorder` 的异常只打印警告，不会中断任务。

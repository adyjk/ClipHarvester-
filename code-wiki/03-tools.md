# 03 工具系统

对应目录：`trae_agent/tools/`

## 1. 工具层职责

工具层回答两个问题：

1. **模型能做什么**：把每个工具的名称、描述、参数 JSON Schema 暴露给 LLM。
2. **动作如何执行**：把模型返回的 `ToolCall.arguments` 转成真实副作用，并统一返回 `ToolResult`。

设计上，工具不感知 Agent 主循环，也不感知具体 Provider；Provider 差异只影响 Schema 生成细节与少量参数默认值。

## 2. 基础抽象

源码：[base.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/base.py)

### 2.1 数据类

```python
@dataclass
class ToolExecResult:
    output: str | None = None
    error: str | None = None
    error_code: int = 0

@dataclass
class ToolResult:
    call_id: str
    name: str
    success: bool
    result: str | None = None
    error: str | None = None
    id: str | None = None

@dataclass
class ToolCall:
    name: str
    call_id: str
    arguments: dict = field(default_factory=dict)
    id: str | None = None

@dataclass
class ToolParameter:
    name: str
    type: str | list[str]
    description: str
    enum: list[str] | None = None
    items: dict | None = None
    required: bool = True
```

字段来源说明：

- `call_id`：Anthropic 使用工具调用 ID，OpenAI Responses API 使用 `call_id`。
- `id`：OpenAI Responses API 的 item id，用于回填历史消息。
- `name`：Gemini 在工具结果回填时需要函数名。

### 2.2 `Tool` 抽象类

| 成员 | 说明 |
| --- | --- |
| `__init__(model_provider)` | 保存 Provider 名称 |
| `name` / `description` / `parameters` | `cached_property`，首次访问时调用对应的 `get_*` |
| `get_name()` | 抽象方法，工具唯一名称 |
| `get_description()` | 抽象方法，给模型看的能力说明 |
| `get_parameters()` | 抽象方法，返回 `list[ToolParameter]` |
| `execute(arguments)` | 抽象异步方法，返回 `ToolExecResult` |
| `json_definition()` | 组合为 `{name, description, parameters}` |
| `get_input_schema()` | 生成 JSON Schema |
| `close()` | 释放资源，默认空实现 |

### 2.3 OpenAI 严格模式下的 Schema 生成

`get_input_schema()` 会根据 `model_provider == "openai"` 做特殊处理：

1. **所有参数都加入 `required`**；
2. 非必填参数的类型追加 `"null"`，例如 `"string"` → `["string", "null"]`；
3. `object` 类型参数增加 `"additionalProperties": False`；
4. 顶层 schema 增加 `"additionalProperties": False`。

这是为了满足 OpenAI Structured Outputs / 严格函数调用的约束。其他 Provider 保持常规的 `required` 列表。

### 2.4 `ToolExecutor`

```python
class ToolExecutor:
    async def execute_tool_call(tool_call) -> ToolResult
    async def parallel_tool_call(tool_calls) -> list[ToolResult]
    async def sequential_tool_call(tool_calls) -> list[ToolResult]
    async def close_tools()
```

执行细节：

- **名称归一化**：`name.lower().replace("_", "")`，因此 `str_replace_based_edit_tool` 与 `strreplacebasededittool` 都能匹配。
- **未知工具**：返回 `success=False` 的 `ToolResult`，错误信息中列出可用工具。
- **异常兜底**：任何工具异常都会转为 `ToolResult(success=False, error=...)`，不会中断 Agent 主循环。
- **成功判定**：`tool_exec_result.error_code == 0`。
- `parallel_tool_call()` 使用 `asyncio.gather`；Docker 模式下会退化为串行。

## 3. 工具注册表

源码：[tools/__init__.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/__init__.py)

```python
tools_registry = {
    "bash": BashTool,
    "str_replace_based_edit_tool": TextEditorTool,
    "json_edit_tool": JSONEditTool,
    "sequentialthinking": SequentialThinkingTool,
    "task_done": TaskDoneTool,
    "ckg": CKGTool,
}
```

配置中的 `agents.trae_agent.tools` 就是这些名称的列表。默认配置通常启用前四个。

| 配置名 | 类 | Docker 内执行 | 主要用途 |
| --- | --- | --- | --- |
| `bash` | `BashTool` | 是 | 运行命令、测试、脚本 |
| `str_replace_based_edit_tool` | `TextEditorTool` | 是 | 查看/创建/替换/插入文件内容 |
| `json_edit_tool` | `JSONEditTool` | 是 | 用 JSONPath 精确修改 JSON |
| `sequentialthinking` | `SequentialThinkingTool` | 否 | 结构化多步思考 |
| `task_done` | `TaskDoneTool` | 否 | 声明任务完成 |
| `ckg` | `CKGTool` | 否 | 查询代码知识图谱 |

## 4. BashTool

源码：[bash_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/bash_tool.py)

### 4.1 参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `command` | string | 是 | 要执行的 Bash 命令 |
| `restart` | boolean | OpenAI 为是，其他为否 | 是否重启会话 |

### 4.2 行为

- 内部持有 `_BashSession`，首次执行时启动 `/bin/bash`（Unix）或 `cmd.exe /v:on`（Windows）。
- 命令通过 stdin 写入，并在末尾追加哨兵命令：

  ```text
  (命令
  ); echo ,,,,bash-command-exit-__ERROR_CODE__-banner,,,,
  ```

- 通过轮询 stdout 缓冲区查找哨兵，解析退出码；默认超时 120 秒。
- 超时后标记 `_timed_out=True`，后续调用会要求重启。
- 输出末尾换行会被去除，stdout/stderr 缓冲区会清空。
- `close()` 会终止子进程，供 `BaseAgent._close_tools()` 调用。

### 4.3 设计注意

- 会话是**有状态**的：`cd`、环境变量、后台进程会跨调用保留。
- 长时间运行的命令应放后台（提示词也这样要求）。
- 解析依赖哨兵字符串，若命令本身输出相同哨兵文本，可能造成误判。
- 每次读取使用 `self._process.stdout._buffer`，属于 CPython 私有属性，存在版本兼容风险。

## 5. TextEditorTool（`str_replace_based_edit_tool`）

源码：[edit_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/edit_tool.py)

### 5.1 子命令

| 子命令 | 作用 | 关键参数 |
| --- | --- | --- |
| `view` | 查看文件（带行号）或目录（2 层） | `path`、可选 `view_range` |
| `create` | 创建新文件，目标必须不存在 | `path`、`file_text` |
| `str_replace` | 唯一匹配后替换字符串 | `path`、`old_str`、可选 `new_str` |
| `insert` | 在指定行后插入文本 | `path`、`insert_line`、`new_str` |

### 5.2 参数表

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `command` | string（枚举） | `view` / `create` / `str_replace` / `insert` |
| `path` | string | 绝对路径，文件或目录 |
| `file_text` | string | `create` 的文件内容 |
| `insert_line` | integer | 在第 N 行之后插入 |
| `new_str` | string | 替换后的新内容 / 插入内容 |
| `old_str` | string | 要替换的原文 |
| `view_range` | array[int] | `[start, end]`，`end=-1` 表示到文件末尾 |

### 5.3 行为细节

- `validate_path()`：
  - 必须绝对路径；
  - 非 `create` 时路径必须存在；
  - `create` 时路径不能已存在；
  - 目录只允许 `view`。
- `view` 对文件使用 `cat -n` 风格输出；对目录执行 `find <path> -maxdepth 2 -not -path '*/.*'`。
- `str_replace`：
  - 对 file content、old_str、new_str 做 `expandtabs()`；
  - `old_str` 必须唯一，0 次或多于 1 次都会报错；
  - 替换后返回编辑位置附近 `SNIPPET_LINES=4` 行的片段。
- `insert`：`insert_line` 必须在 `[0, 文件行数]` 内；返回插入位置附近片段。
- 输出通过 `maybe_truncate()` 截断，最大 16000 字符。

### 5.4 Docker CLI 版本

源码：[edit_tool_cli.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/edit_tool_cli.py)

这是为 Docker 模式准备的**独立可执行脚本**：

- 不依赖 `trae_agent` 包（为避免容器内缺少项目依赖，内联了最小 `Tool`/`ToolExecResult` 等定义）；
- 用 `argparse` 接收 `--command`、`--path` 等参数；
- 由 PyInstaller 打包为 `edit_tool` 二进制，复制到容器 `/agent_tools`。

## 6. JSONEditTool

源码：[json_edit_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/json_edit_tool.py)

### 6.1 参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `operation` | string（枚举） | 是 | `view` / `set` / `add` / `remove` |
| `file_path` | string | 是 | 绝对路径 |
| `json_path` | string | 视操作 | JSONPath 表达式 |
| `value` | object | 视操作 | 要设置/添加的值 |
| `pretty_print` | boolean | 否 | 默认 `true` |

### 6.2 行为

| 操作 | 行为 |
| --- | --- |
| `view` | 无 `json_path` 时展示整个文件；有则展示匹配值 |
| `set` | `jsonpath_expr.update(data, value)`，要求路径有匹配 |
| `add` | 解析路径的父节点与末级字段/索引，向对象加键或向数组插入 |
| `remove` | 反向遍历匹配项，删除字段或数组元素 |

支持的核心 JSONPath 语法：

- `$` 根节点；
- `.key` 属性；
- `[index]` 数组索引；
- `[*]` 通配；
- `..key` 递归下降；
- `[start:end]` 切片。

### 6.3 错误处理

- 非绝对路径直接拒绝；
- 文件不存在、空文件、非法 JSON 都转为 `ToolError`；
- 无匹配时 `set`/`remove` 返回错误，`view` 返回“无匹配”文本；
- 顶层 `execute()` 捕获所有异常并转为 `ToolExecResult(error_code=-1)`。

### 6.4 Docker CLI 版本

源码：[json_edit_tool_cli.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/json_edit_tool_cli.py)

同样内联最小依赖，用 `argparse` 接收参数，`value` 参数以 JSON 字符串传入，打包为 `json_edit_tool`。

## 7. SequentialThinkingTool

源码：[sequential_thinking_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/sequential_thinking_tool.py)

### 7.1 参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `thought` | string | 是 | 当前思考内容 |
| `thought_number` | integer | 是 | 当前思考序号，>=1 |
| `total_thoughts` | integer | 是 | 预计总思考数，>=1 |
| `next_thought_needed` | boolean | 是 | 是否需要继续思考 |
| `is_revision` | boolean | 否 | 是否修订之前的思考 |
| `revises_thought` | integer | 否 | 被修订的思考序号 |
| `branch_from_thought` | integer | 否 | 分支起点 |
| `branch_id` | string | 否 | 分支标识 |
| `needs_more_thoughts` | boolean | 否 | 是否还需要更多思考 |

### 7.2 状态与输出

- `thought_history: list[ThoughtData]` 保存所有思考；
- `branches: dict[str, list[ThoughtData]]` 保存分支；
- 若 `thought_number > total_thoughts`，自动抬高 `total_thoughts`；
- 返回 JSON 状态：当前序号、总数、是否需要继续、已有分支、历史长度。

### 7.3 设计注意

- 该工具不产生外部副作用，只影响模型自身的推理结构。
- 源码中的可视化 `_format_thought()` 仍保留，但打印语句已注释。
- 参数校验非常严格，类型不符会返回失败结果。

## 8. TaskDoneTool

源码：[task_done_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/task_done_tool.py)

- 名称：`task_done`
- 参数：无
- 执行：返回 `"Task done."`
- 作用：作为 `TraeAgent` 的完成信号。模型调用该工具后，`llm_indicates_task_completed()` 返回 `True`，再经 `_is_task_completed()` 校验补丁。

## 9. CKGTool

源码：[ckg_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/ckg_tool.py)

### 9.1 参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `command` | string（枚举） | 是 | `search_function` / `search_class` / `search_class_method` |
| `path` | string | 是 | 代码库目录 |
| `identifier` | string | 是 | 函数/类/方法名 |
| `print_body` | boolean | 否 | 默认 `true`，是否打印函数体 |

### 9.2 行为

- 按 `path` 缓存 `CKGDatabase`；
- 校验路径存在且是目录；
- 分派到 `_search_function`、`_search_class`、`_search_class_method`；
- 输出超过 `MAX_RESPONSE_LEN`（16000）时截断并提示剩余数量。

底层数据库细节见 [07-docker-ckg.md](./07-docker-ckg.md)。

## 10. MCPTool

源码：[mcp_tool.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/mcp_tool.py)

`MCPTool` 是 MCP Server 工具的适配器：

- `get_name()` / `get_description()` 直接取 MCP `Tool` 的字段；
- `get_parameters()` 把 MCP `inputSchema.properties` 转为 `ToolParameter`；
- `execute()` 调用 `MCPClient.call_tool(name, arguments)`；
- MCP 返回 `isError=True` 时，把首个 content 的文本作为错误；
- 其他异常返回 `error_code=-1`。

MCP 连接与发现流程见 [07-docker-ckg.md](./07-docker-ckg.md)。

## 11. 输出截断

源码：[run.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/run.py)

```python
MAX_RESPONSE_LEN = 16000
TRUNCATED_MESSAGE = "<response clipped><NOTE>...please grep -n...</NOTE>"
```

`maybe_truncate(content, truncate_after)` 在内容超限时截断并附加提示，防止工具输出撑爆上下文。

`run(cmd, timeout=120)` 提供异步子进程执行能力，主要被 `TextEditorTool._view()` 使用。

## 12. 工具失败语义

| 场景 | 返回 |
| --- | --- |
| 参数缺失（如无 `command`） | `ToolExecResult(error=..., error_code=-1)` |
| 路径不存在/非绝对路径 | 错误结果 |
| 工具内部异常 | `ToolExecutor` 捕获并转 `ToolResult(success=False)` |
| 未知工具名 | `ToolResult(success=False, error="Tool '...' not found...")` |
| 命令非零退出 | `success=False`，`result` 仍包含 stdout/输出 |
| 输出过长 | 截断 + `<response clipped>` |

Agent 会把失败结果原样回传给模型，让模型自行调整策略；`TraeAgent` 默认不追加额外反思。

## 13. 新增工具指南

1. 新建 `trae_agent/tools/xxx_tool.py`，继承 `Tool`。
2. 实现 `get_name()`、`get_description()`、`get_parameters()`、`execute()`；需要释放资源时实现 `close()`。
3. 在 `tools/__init__.py` 导入并加入 `tools_registry`。
4. 在 `trae_config.yaml` 的 `agents.trae_agent.tools` 中加入注册名。
5. 若需要 Docker 内执行：
   - 提供独立 CLI 脚本；
   - 加入 `cli.py::build_with_pyinstaller()`；
   - 加入 `DockerToolExecutor` 的命令构造分支。
6. 补充单元测试到 `tests/tools/`。

参数设计建议：

- 文件路径统一要求绝对路径；
- 尽量使用枚举约束 `command`；
- 大输出必须截断；
- 失败时返回结构化错误，不要把异常抛给 Agent 主循环。

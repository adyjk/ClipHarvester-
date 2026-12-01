# 09 依赖关系与调用链

本文从“模块依赖”“运行时调用链”“第三方依赖”三个维度描述项目结构。

## 1. 模块依赖图

```mermaid
flowchart TD
    CLI["cli.py"]
    AGENT["agent/agent.py"]
    BASE["agent/base_agent.py"]
    TRAE["agent/trae_agent.py"]
    BASICS["agent/agent_basics.py"]
    DOCKERM["agent/docker_manager.py"]

    TOOLS_INIT["tools/__init__.py"]
    TOOL_BASE["tools/base.py"]
    TOOL_IMPLS["tools/*_tool.py"]
    DTE["tools/docker_tool_executor.py"]
    CKG["tools/ckg/*"]
    MCP_TOOL["tools/mcp_tool.py"]

    LLM_CLIENT["utils/llm_clients/llm_client.py"]
    LLM_BASE["utils/llm_clients/base_client.py"]
    LLM_IMPLS["utils/llm_clients/*_client.py"]
    LLM_BASICS["llm_basics.py"]
    RETRY["retry_utils.py"]

    CONFIG["utils/config.py"]
    LEGACY["utils/legacy_config.py"]
    CONSOLE["utils/cli/*"]
    LAKE["utils/lake_view.py"]
    TRAJ["utils/trajectory_recorder.py"]
    MCP_CLIENT["utils/mcp_client.py"]
    PROMPT["prompt/agent_prompt.py"]
    CONST["utils/constants.py"]

    CLI --> AGENT
    CLI --> CONFIG
    CLI --> CONSOLE

    AGENT --> TRAE
    AGENT --> BASICS
    AGENT --> TRAJ
    AGENT --> CONSOLE
    AGENT --> CONFIG

    TRAE --> BASE
    TRAE --> BASICS
    TRAE --> PROMPT
    TRAE --> MCP_CLIENT
    TRAE --> TOOLS_INIT
    TRAE --> CONFIG

    BASE --> BASICS
    BASE --> DOCKERM
    BASE --> DTE
    BASE --> TOOLS_INIT
    BASE --> TOOL_BASE
    BASE --> CKG
    BASE --> LLM_CLIENT
    BASE --> LLM_BASICS
    BASE --> CONFIG
    BASE --> CONSOLE
    BASE --> TRAJ

    TOOLS_INIT --> TOOL_IMPLS
    TOOL_IMPLS --> TOOL_BASE
    TOOL_IMPLS --> CKG
    TOOL_IMPLS --> MCP_TOOL
    DTE --> DOCKERM
    DTE --> TOOL_BASE
    MCP_CLIENT --> MCP_TOOL
    MCP_CLIENT --> CONFIG

    LLM_CLIENT --> LLM_BASE
    LLM_CLIENT --> LLM_IMPLS
    LLM_CLIENT --> LLM_BASICS
    LLM_CLIENT --> CONFIG
    LLM_BASE --> LLM_BASICS
    LLM_BASE --> CONFIG
    LLM_BASE --> TOOL_BASE
    LLM_BASE --> TRAJ
    LLM_IMPLS --> LLM_BASE
    LLM_IMPLS --> LLM_BASICS
    LLM_IMPLS --> RETRY
    LLM_IMPLS --> CONFIG

    CONSOLE --> BASICS
    CONSOLE --> CONFIG
    CONSOLE --> LAKE
    LAKE --> LLM_CLIENT
    LAKE --> LLM_BASICS
    LAKE --> BASICS
    LAKE --> CONFIG

    TRAJ --> TOOL_BASE
    TRAJ --> LLM_BASICS
    LLM_BASICS --> TOOL_BASE
    CONFIG --> LEGACY
    CKG --> CONST
```

## 2. 分层依赖规则

理想依赖方向：

```text
cli → agent → tools / llm_clients → 基础数据模型
          ↘ config / console / trajectory / lakeview
```

实际存在的跨层依赖：

| 依赖 | 方向 | 说明 |
| --- | --- | --- |
| `utils/cli/cli_console.py` → `agent/agent_basics.py` | utils → agent | 控制台需要 `AgentStep` / `AgentExecution` 展示状态，属于展示层对领域模型的合理依赖 |
| `utils/lake_view.py` → `agent/agent_basics.py` | utils → agent | 同样为了读取 `AgentStep` |
| `utils/trajectory_recorder.py` → `tools/base.py` | utils → tools | 轨迹需要序列化 `ToolCall` / `ToolResult` |
| `utils/llm_clients/*` → `tools/base.py` | utils → tools | LLM 客户端需要把 `Tool` 转为 Schema，并解析 `ToolCall` |
| `tools/ckg/*` → `utils/constants.py` | tools → utils | 获取本地存储路径 |
| `tools/docker_tool_executor.py` → `agent/docker_manager.py` | tools → agent | Docker 执行器需要容器管理器 |

整体上不存在明显的循环导入；`tools/base.py` 是最底层的共享数据模型，不反向依赖其他业务模块。

## 3. 文件级导入矩阵

行表示“导入方”，列表示“被导入方”，`√` 表示存在直接导入。

| 导入方 \ 被导入 | agent_basics | base_agent | trae_agent | tools.base | tools.registry | llm_client | llm_basics | config | console | trajectory | mcp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cli.py` |  |  |  |  |  |  |  | √ | √ |  |  |
| `agent/agent.py` |  |  | √ |  |  |  |  | √ | √ | √ |  |
| `agent/base_agent.py` | √ |  |  | √ | √ | √ | √ | √ | √ | √ |  |
| `agent/trae_agent.py` | √ | √ |  | √ | √ |  | √ | √ |  |  | √ |
| `tools/*_tool.py` |  |  |  | √ |  |  |  |  |  |  |  |
| `tools/ckg_tool.py` |  |  |  | √ |  |  |  |  |  |  |  |
| `tools/docker_tool_executor.py` |  |  |  | √ |  |  |  |  |  |  |  |
| `utils/llm_clients/llm_client.py` |  |  |  | √ |  |  | √ | √ |  |  |  |
| `utils/llm_clients/base_client.py` |  |  |  | √ |  |  | √ | √ |  | √ |  |
| `utils/cli/cli_console.py` | √ |  |  |  |  |  |  | √ |  |  |  |
| `utils/lake_view.py` | √ |  |  |  |  | √ | √ | √ |  |  |  |
| `utils/trajectory_recorder.py` |  |  |  | √ |  |  | √ |  |  |  |  |
| `utils/mcp_client.py` |  |  |  |  |  |  |  | √ |  |  |  |
| `trae_agent/__init__.py` |  | √ | √ | √ |  | √ |  |  |  |  |  |

## 4. 运行时调用链

### 4.1 任务执行主链

```text
trae-cli
└── trae_agent.cli:main
    └── click: run
        ├── Config.create
        ├── Config.resolve_config_values
        ├── ConsoleFactory.create_console
        ├── Agent.__init__
        │   ├── TrajectoryRecorder.__init__
        │   ├── TraeAgent.__init__ → BaseAgent.__init__
        │   │   ├── LLMClient.__init__ → 具体 Provider Client
        │   │   ├── tools_registry[...] 实例化工具
        │   │   └── ToolExecutor / DockerToolExecutor
        │   ├── cli_console.set_lakeview
        │   └── agent.set_trajectory_recorder
        └── asyncio.run(Agent.run)
            ├── TraeAgent.new_task
            │   ├── get_system_prompt
            │   └── trajectory.start_recording
            ├── TraeAgent.initialise_mcp
            │   └── MCPClient.connect_and_discover
            ├── cli_console.print_task_details
            ├── asyncio.create_task(cli_console.start)
            ├── TraeAgent.execute_task → BaseAgent.execute_task
            │   └── loop:
            │       ├── BaseAgent._run_llm_step
            │       │   └── LLMClient.chat → BaseLLMClient.chat
            │       │       └── trajectory.record_llm_interaction
            │       ├── BaseAgent._tool_call_handler
            │       │   └── ToolExecutor.execute_tool_call
            │       │       └── Tool.execute
            │       └── BaseAgent._finalize_step
            │           ├── trajectory.record_agent_step
            │           └── cli_console.update_status
            ├── trajectory.finalize_recording
            ├── TraeAgent.get_git_diff（可选）
            └── TraeAgent.cleanup_mcp_clients
```

### 4.2 工具执行子链

```text
ToolExecutor.execute_tool_call
├── 名称归一化 name.lower().replace("_", "")
├── 查找 Tool
├── Tool.execute(arguments)
│   ├── BashTool → _BashSession.run → 子进程
│   ├── TextEditorTool → pathlib 读写
│   ├── JSONEditTool → jsonpath_ng
│   ├── SequentialThinkingTool → 内存状态
│   ├── TaskDoneTool → 直接返回
│   ├── CKGTool → CKGDatabase → tree-sitter + SQLite
│   ├── MCPTool → MCPClient.call_tool → MCP Server
│   └── DockerToolExecutor → DockerManager.execute
└── ToolResult
```

### 4.3 配置解析链

```text
Config.create
├── yaml.safe_load
├── ModelProvider(**dict)
├── ModelConfig(**dict)
├── 替换 model_provider 引用
├── LakeviewConfig
├── MCPServerConfig
└── TraeAgentConfig
Config.resolve_config_values
├── TraeAgentConfig.resolve_config_values(max_steps)
└── ModelConfig.resolve_config_values(provider, model, base_url, api_key)
    └── resolve_config_value（CLI > ENV > config）
```

### 4.4 评测链

```text
evaluation/run_evaluation.py: main
├── BenchmarkEvaluation.__init__
│   ├── BENCHMARK_CONFIG
│   ├── load_dataset
│   └── pull_images
├── prepare_trae_agent
│   └── ubuntu 容器 + uv sync + get_archive
├── run_one_instance
│   ├── prepare_experiment_container
│   └── docker exec: trae-cli run --must-patch
├── get_all_preds
└── run_eval
    └── 官方 Harness
```

## 5. 第三方依赖

### 5.1 运行时依赖

来源：`pyproject.toml` 的 `[project.dependencies]`

| 依赖 | 版本约束 | 用途 | 主要使用位置 |
| --- | --- | --- | --- |
| `openai` | `>=1.86.0` | OpenAI Responses API、兼容客户端、Azure | `llm_clients/*` |
| `anthropic` | `>=0.54.0,<=0.60.0` | Anthropic Messages API | `anthropic_client.py` |
| `click` | `>=8.0.0` | CLI 命令组与参数 | `cli.py` |
| `google-genai` | `>=1.24.0` | Gemini API | `google_client.py` |
| `jsonpath-ng` | `>=1.7.0` | JSONPath 解析与修改 | `json_edit_tool.py` |
| `pydantic` | `>=2.0.0` | 声明依赖；当前源码未见直接使用 | — |
| `python-dotenv` | `>=1.0.0` | 加载 `.env` | `cli.py`、评测脚本 |
| `rich` | `>=13.0.0` | 终端表格、面板、Markdown | `utils/cli/*`、`cli.py` |
| `typing-extensions` | `>=4.0.0` | `override` 等类型能力 | 多个模块 |
| `ollama` | `>=0.5.1` | Ollama 本地模型 | `ollama_client.py` |
| `socksio` | `>=1.0.0` | SOCKS 代理支持 | HTTP 客户端间接使用 |
| `tree-sitter-languages` | `==1.10.2` | 多语言 tree-sitter 解析器 | `tools/ckg/*` |
| `tree-sitter` | `==0.21.3` | AST 解析基础库 | `tools/ckg/*` |
| `ruff` | `>=0.12.4` | 代码检查（也作为依赖声明） | 开发/CI |
| `mcp` | `==1.12.2` | MCP 客户端协议 | `mcp_client.py`、`mcp_tool.py` |
| `asyncclick` | `>=8.0.0` | 声明依赖；当前未直接使用 | — |
| `pyyaml` | `>=6.0.2` | YAML 配置解析 | `utils/config.py` |
| `textual` | `>=0.50.0` | Rich TUI | `rich_console.py` |
| `pyinstaller` | `==6.15.0` | Docker 工具打包 | `cli.py::build_with_pyinstaller` |

说明：

- `pydantic` 与 `asyncclick` 在当前源码中未发现直接导入，可能是历史依赖或为后续功能预留。
- `ruff` 通常属于开发工具，但被列入运行时依赖。
- `pyinstaller` 在运行时被调用（首次 Docker 模式构建工具）。

### 5.2 测试依赖

`[project.optional-dependencies].test`：

| 依赖 | 用途 |
| --- | --- |
| `pytest` | 测试框架 |
| `pytest-asyncio` | 异步测试，`asyncio_mode=auto` |
| `pytest-mock` | Mock 支持 |
| `pytest-cov` | 覆盖率 |
| `pre-commit` | 提交前检查 |

### 5.3 评测依赖

`[project.optional-dependencies].evaluation`：

| 依赖 | 用途 |
| --- | --- |
| `datasets` | HuggingFace 数据集加载 |
| `docker` | Docker SDK |
| `pexpect` | 交互式 Shell |
| `unidiff` | 补丁解析 |

`tqdm` 在评测脚本中使用，但未在 `pyproject.toml` 中显式声明，依赖 Harness 环境或间接依赖提供。

## 6. 构建与工具链依赖

| 工具 | 作用 |
| --- | --- |
| `hatchling` | 构建后端 |
| `uv` | 创建虚拟环境、同步依赖、运行命令 |
| `pyinstaller` | 打包 Docker 模式工具 |
| `ruff` | 格式化与静态检查 |
| `mypy` | pre-commit 类型检查（排除 `evaluation/patch_selection`） |
| `codespell` | 拼写检查 |
| `pre-commit` | 统一钩子 |

## 7. 依赖管理建议

1. **固定关键版本**：`tree-sitter`、`tree-sitter-languages`、`mcp`、`anthropic`、`pyinstaller` 都是精确版本，升级需验证 CKG 与工具打包。
2. **Provider SDK 升级**：`openai` 与 `anthropic` 的 API 类型变化较频繁，升级后应跑全部 LLM 客户端单测。
3. **评测依赖隔离**：`evaluation` extra 包含 `docker`、`datasets` 等重依赖，非评测用户无需安装。
4. **可选依赖**：若只使用某一家 Provider，仍会安装全部 SDK；这是当前打包策略的取舍。
5. **类型检查范围**：`mypy` 明确排除 `evaluation/patch_selection`，说明该子系统未纳入严格类型检查。

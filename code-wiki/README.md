# Trae Agent Code Wiki

> 面向开发者与研究者的 Trae Agent 源码导读。
> 分析对象：`https://github.com/bytedance/trae-agent`，分析版本 `0.1.0`，对应提交 `e839e55`。
> 文中源码路径均相对于仓库根目录；源码链接指向 GitHub `main` 分支，便于跨环境阅读。

## 1. 项目是什么

Trae Agent 是字节跳动开源的、基于大语言模型（LLM）的通用软件工程 Agent。它通过 CLI 接收自然语言任务，驱动模型在真实代码仓库中探索、修改、运行命令、验证修复，并输出补丁与完整执行轨迹。

核心特征：

| 特征 | 说明 |
| --- | --- |
| 多模型供应商 | OpenAI、Anthropic、Azure OpenAI、OpenRouter、Doubao、Ollama、Google Gemini |
| 工具生态 | Bash、文本编辑、JSON 编辑、顺序思考、任务完成、代码知识图谱、MCP 外部工具 |
| 透明架构 | Provider、Tool、Agent、Console 均可替换，便于研究与消融实验 |
| 执行可观测 | 控制台实时展示、Lakeview 步骤摘要、JSON 轨迹记录 |
| 隔离执行 | 支持 Docker 镜像 / Dockerfile / 已有容器执行任务 |
| 基准评测 | 内置 SWE-bench、SWE-bench-Live、Multi-SWE-bench 评测脚本与 Patch 选择器 |

## 2. 文档目录

| 文档 | 内容 |
| --- | --- |
| [01-architecture.md](./01-architecture.md) | 整体架构、分层、核心时序、状态机、设计模式与扩展点 |
| [02-agent-core.md](./02-agent-core.md) | Agent 包装层、BaseAgent 主循环、TraeAgent 专用逻辑、执行数据模型 |
| [03-tools.md](./03-tools.md) | 工具抽象、执行器、六个内置工具的参数与行为、失败语义、扩展方式 |
| [04-llm-clients.md](./04-llm-clients.md) | LLM 客户端体系、消息模型、各 Provider 适配、重试与轨迹记录 |
| [05-config-cli.md](./05-config-cli.md) | 配置数据模型、YAML/JSON 配置、优先级、CLI 命令与参数 |
| [06-console-lakeview-trajectory.md](./06-console-lakeview-trajectory.md) | Simple/Rich 控制台、Lakeview 摘要、轨迹文件格式与集成点 |
| [07-docker-ckg.md](./07-docker-ckg.md) | Docker 执行模式、容器生命周期、工具路由、代码知识图谱 CKG |
| [08-evaluation.md](./08-evaluation.md) | 基准评测框架、运行模式、产物布局、Patch Selector Agent |
| [09-dependencies.md](./09-dependencies.md) | 模块依赖关系、运行时调用链、第三方依赖清单 |
| [10-development.md](./10-development.md) | 安装运行、测试、CI、代码规范、常见问题与贡献指南 |

## 3. 快速开始

### 3.1 安装

```bash
git clone https://github.com/bytedance/trae-agent.git
cd trae-agent
uv sync --all-extras
source .venv/bin/activate
```

要求 Python >= 3.12，推荐使用 [uv](https://docs.astral.sh/uv/) 管理环境。

### 3.2 配置

```bash
cp trae_config.yaml.example trae_config.yaml
# 编辑 trae_config.yaml，填入 API Key 与模型
```

最小可用配置：

```yaml
agents:
  trae_agent:
    enable_lakeview: true
    model: trae_agent_model
    max_steps: 200
    tools:
      - bash
      - str_replace_based_edit_tool
      - sequentialthinking
      - task_done

model_providers:
  anthropic:
    api_key: your_anthropic_api_key
    provider: anthropic

models:
  trae_agent_model:
    model_provider: anthropic
    model: claude-sonnet-4-20250514
    max_tokens: 4096
    temperature: 0.5
    top_p: 1
    top_k: 0
    max_retries: 10
    parallel_tool_calls: true
```

### 3.3 运行

```bash
# 单次任务
trae-cli run "为 utils 模块补充单元测试" --working-dir /path/to/project

# 交互模式
trae-cli interactive

# 查看解析后的配置
trae-cli show-config

# 查看内置工具
trae-cli tools
```

### 3.4 测试

```bash
make test
# 或
SKIP_OLLAMA_TEST=true SKIP_OPENROUTER_TEST=true SKIP_GOOGLE_TEST=true uv run pytest tests/ -v
```

## 4. 仓库结构

```text
trae-agent/
├── trae_agent/                 # 主包
│   ├── cli.py                  # Click CLI 入口：run / interactive / show-config / tools
│   ├── agent/                  # Agent 层
│   │   ├── agent.py            # Agent 门面：装配 TraeAgent、轨迹、控制台、MCP
│   │   ├── base_agent.py       # 通用 Agent 主循环与钩子
│   │   ├── trae_agent.py       # 软件工程专用 Agent：系统提示、补丁、完成判定
│   │   ├── agent_basics.py     # AgentStep / AgentExecution / 状态枚举
│   │   └── docker_manager.py   # Docker 容器生命周期与命令执行
│   ├── tools/                  # 工具层
│   │   ├── base.py             # Tool / ToolExecutor / ToolResult / Schema 生成
│   │   ├── bash_tool.py        # 持久化 Bash 会话
│   │   ├── edit_tool.py        # view/create/str_replace/insert
│   │   ├── json_edit_tool.py   # 基于 JSONPath 的 JSON 编辑
│   │   ├── sequential_thinking_tool.py
│   │   ├── task_done_tool.py
│   │   ├── ckg_tool.py + ckg/  # 代码知识图谱查询
│   │   ├── mcp_tool.py         # MCP 工具适配器
│   │   ├── docker_tool_executor.py
│   │   └── run.py              # 子进程执行与输出截断
│   ├── prompt/                 # 系统提示词
│   ├── utils/
│   │   ├── config.py           # YAML 配置模型与解析
│   │   ├── legacy_config.py    # 旧版 JSON 配置
│   │   ├── mcp_client.py       # MCP stdio 客户端
│   │   ├── trajectory_recorder.py
│   │   ├── lake_view.py        # 步骤摘要与标签
│   │   ├── constants.py
│   │   └── llm_clients/        # 多 Provider LLM 客户端
│   │       ├── llm_client.py
│   │       ├── llm_basics.py
│   │       ├── base_client.py
│   │       ├── openai_client.py
│   │       ├── openai_compatible_base.py
│   │       ├── anthropic_client.py
│   │       ├── google_client.py
│   │       ├── ollama_client.py
│   │       ├── azure_client.py
│   │       ├── doubao_client.py
│   │       ├── openrouter_client.py
│   │       └── retry_utils.py
│   └── dist/                   # Docker 模式使用的打包工具二进制
├── evaluation/                 # SWE-bench 系列评测与 Patch Selector
├── server/                     # HTTP Server 设计文档（尚未实现）
├── tests/                      # 单元测试
├── docs/                       # 工具、轨迹、旧配置、路线图
├── trae_config.yaml.example
├── trae_config.json.example
├── pyproject.toml
└── Makefile
```

## 5. 推荐阅读路径

| 角色 | 建议顺序 |
| --- | --- |
| 使用者 | README → 05-config-cli → 07-docker-ckg → 10-development |
| 二次开发者 | 01-architecture → 02-agent-core → 03-tools → 04-llm-clients → 09-dependencies |
| 研究者 | 01-architecture → 02-agent-core → 06-console-lakeview-trajectory → 08-evaluation |

## 6. 核心概念速查

| 概念 | 代表类型 | 一句话说明 |
| --- | --- | --- |
| Agent 门面 | `Agent` | 根据配置创建 `TraeAgent`，挂载轨迹记录器与控制台，统一 `run()` |
| Agent 主循环 | `BaseAgent.execute_task` | 在最大步数内反复“调用模型 → 执行工具 → 记录步骤” |
| 专用 Agent | `TraeAgent` | 注入软件工程系统提示、`task_done` 完成判定、Git Diff 补丁生成 |
| 步骤 | `AgentStep` | 一次完整的思考/工具调用/反思单元 |
| 执行结果 | `AgentExecution` | 整个任务的步骤集合、成功标志、Token 用量、耗时 |
| 工具 | `Tool` 子类 | 暴露 JSON Schema 给模型，并执行具体副作用 |
| 工具执行器 | `ToolExecutor` | 名称归一化、串行/并行调度、异常转 `ToolResult` |
| LLM 客户端 | `LLMClient` | 按 Provider 分派到具体 SDK 适配器 |
| 配置 | `Config` / `ModelConfig` | YAML 解析、模型与 Agent 参数、CLI/环境变量覆盖 |
| 轨迹 | `TrajectoryRecorder` | 将 LLM 交互与 Agent 步骤持续写入 JSON |
| Lakeview | `LakeView` | 用另一个模型为步骤生成简短任务描述与标签 |
| CKG | `CKGDatabase` | 用 tree-sitter 构建 SQLite 代码知识图谱，支持函数/类检索 |
| MCP | `MCPClient` / `MCPTool` | 将外部 MCP Server 的工具接入 Agent |

## 7. 重要约定

- 所有工具接收的 `file_path` / `path` 必须是绝对路径，系统提示会要求模型拼接项目根路径。
- `trae_config.yaml` 被 `.gitignore` 忽略，避免泄露 API Key。
- 配置文件中的缩进只能使用空格，不能使用 Tab。
- Docker 模式下，宿主机工作目录挂载到容器 `/workspace`，打包工具复制到 `/agent_tools`。
- `task_done` 是 Trae Agent 的完成信号；开启 `--must-patch` 时还要求 Git Diff 非空。

## 8. 文档分析范围与限制

- 覆盖 `trae_agent/`、`evaluation/`、`tests/`、`docs/`、根目录构建与配置文件。
- `server/` 目录当前只有设计说明，没有可运行代码，本文仅记录其目标与约束。
- `evaluation/patch_selection/` 是相对独立的实验性子系统，本文在第 8 章单独说明。
- 文中行为描述以源码为准；README 与实现不一致处会在对应章节标注。

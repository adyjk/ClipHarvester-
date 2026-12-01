# 05 配置与 CLI

对应文件：

- `trae_agent/utils/config.py`
- `trae_agent/utils/legacy_config.py`
- `trae_agent/cli.py`
- `trae_config.yaml.example`
- `trae_config.json.example`

## 1. 配置数据模型

```mermaid
classDiagram
    class Config {
        +LakeviewConfig lakeview
        +dict model_providers
        +dict models
        +TraeAgentConfig trae_agent
        +create(config_file, config_string)
        +resolve_config_values(provider, model, model_base_url, api_key, max_steps)
    }

    class ModelProvider {
        +str api_key
        +str provider
        +str base_url
        +str api_version
    }

    class ModelConfig {
        +str model
        +ModelProvider model_provider
        +float temperature
        +float top_p
        +int top_k
        +bool parallel_tool_calls
        +int max_retries
        +int max_tokens
        +bool supports_tool_calling
        +int candidate_count
        +list stop_sequences
        +int max_completion_tokens
        +get_max_tokens_param()
        +should_use_max_completion_tokens()
        +resolve_config_values(...)
    }

    class AgentConfig {
        +list allow_mcp_servers
        +dict mcp_servers_config
        +int max_steps
        +ModelConfig model
        +list tools
    }

    class TraeAgentConfig {
        +bool enable_lakeview
        +resolve_config_values(max_steps)
    }

    class LakeviewConfig {
        +ModelConfig model
    }

    class MCPServerConfig {
        +str command
        +list args
        +dict env
        +str cwd
        +str url
        +str http_url
        +dict headers
        +str tcp
        +int timeout
        +bool trust
        +str description
    }

    Config --> ModelProvider
    Config --> ModelConfig
    Config --> TraeAgentConfig
    Config --> LakeviewConfig
    TraeAgentConfig --|> AgentConfig
    AgentConfig --> ModelConfig
    ModelConfig --> ModelProvider
```

### 1.1 `ModelProvider`

描述某个 Provider 的连接信息：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `api_key` | 是 | API Key |
| `provider` | 是 | Provider 名称，必须能转换为 `LLMProvider` |
| `base_url` | 否 | 自定义 API 地址 |
| `api_version` | 否 | Azure 需要 |

### 1.2 `ModelConfig`

| 字段 | 默认/说明 |
| --- | --- |
| `model` | 模型名 |
| `model_provider` | 配置文件中为字符串，解析后替换为 `ModelProvider` 对象 |
| `temperature`、`top_p`、`top_k` | 采样参数 |
| `parallel_tool_calls` | 是否并行执行工具 |
| `max_retries` | API 重试次数 |
| `max_tokens` | 旧版参数，可选 |
| `supports_tool_calling` | 默认 `True` |
| `candidate_count` | Gemini 专用 |
| `stop_sequences` | Gemini 专用 |
| `max_completion_tokens` | Azure 新模型专用 |

两个辅助方法：

- `get_max_tokens_param()`：优先 `max_completion_tokens`，否则 `max_tokens`，都没有则返回 `4096`。
- `should_use_max_completion_tokens()`：仅当 Provider 为 `azure` 且模型名包含 `gpt-5`、`o3`、`o4-mini` 时为真。

### 1.3 `TraeAgentConfig`

| 字段 | 默认值/说明 |
| --- | --- |
| `enable_lakeview` | `True` |
| `max_steps` | 无默认，必须配置 |
| `model` | 模型配置名，解析后替换为 `ModelConfig` |
| `tools` | 默认 `["bash", "str_replace_based_edit_tool", "sequentialthinking", "task_done"]` |
| `mcp_servers_config` | 从顶层 `mcp_servers` 注入 |
| `allow_mcp_servers` | 从顶层 `allow_mcp_servers` 注入 |

### 1.4 `LakeviewConfig`

Lakeview 使用独立模型配置：

```yaml
lakeview:
  model: lakeview_model
```

若 `enable_lakeview: true` 但没有 `lakeview` 配置，解析时会抛 `ConfigError`。

## 2. YAML 配置结构

示例见仓库根目录 `trae_config.yaml.example`。

### 2.1 完整结构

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

allow_mcp_servers:
  - playwright

mcp_servers:
  playwright:
    command: npx
    args:
      - "@playwright/mcp@0.0.27"

lakeview:
  model: lakeview_model

model_providers:
  anthropic:
    api_key: your_anthropic_api_key
    provider: anthropic
    # base_url: https://api.anthropic.com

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
  lakeview_model:
    model_provider: anthropic
    model: claude-3.5-sonnet
    max_tokens: 4096
    temperature: 0.5
    top_p: 1
    top_k: 0
    max_retries: 10
    parallel_tool_calls: true
```

### 2.2 校验规则

`Config.create()` 的解析顺序与约束：

1. 同时提供 `config_file` 与 `config_string` → `ConfigError`。
2. 以 `.json` 结尾 → 走旧版 JSON 解析。
3. YAML 解析失败 → `ConfigError`。
4. `model_providers` 缺失或为空 → `ConfigError("No model providers provided")`。
5. `models` 缺失或为空 → `ConfigError("No models provided")`。
6. 模型引用的 `model_provider` 不存在 → `ConfigError`。
7. `lakeview` 存在但未指定 `model` → `ConfigError`。
8. `agents` 缺失或为空 → `ConfigError("No agent configs provided")`。
9. Agent 未指定 `model` → `ConfigError`。
10. Agent 引用的模型不存在 → `ConfigError`。
11. `enable_lakeview: true` 但无 `lakeview` 配置 → `ConfigError`。
12. 未知 Agent 名称 → `ConfigError`。

### 2.3 缩进要求

README 特别强调：YAML 字段缩进只能使用空格，禁止 Tab，否则解析失败。

## 3. 配置优先级

### 3.1 实现行为

`resolve_config_value()` 的实际顺序：

```text
CLI 参数 > 环境变量 > 配置文件 > 默认值/None
```

对应代码：

```python
if cli_value is not None:
    return cli_value
if env_var and os.getenv(env_var):
    return os.getenv(env_var)
if config_value is not None:
    return config_value
return None
```

注意：README 中写的顺序是“命令行 > 配置文件 > 环境变量 > 默认值”，与实现不同。**以源码实现为准**。

### 3.2 环境变量映射

`ModelConfig.resolve_config_values()` 会按 Provider 名称构造环境变量名：

```text
<PROVIDER>_API_KEY
<PROVIDER>_BASE_URL
```

例如：

| Provider | API Key | Base URL |
| --- | --- | --- |
| openai | `OPENAI_API_KEY` | `OPENAI_BASE_URL` |
| anthropic | `ANTHROPIC_API_KEY` | `ANTHROPIC_BASE_URL` |
| google | `GOOGLE_API_KEY` | `GOOGLE_BASE_URL` |
| openrouter | `OPENROUTER_API_KEY` | `OPENROUTER_BASE_URL` |
| doubao | `DOUBAO_API_KEY` | `DOUBAO_BASE_URL` |
| azure | `AZURE_API_KEY` | `AZURE_BASE_URL` |
| ollama | `OLLAMA_API_KEY` | `OLLAMA_BASE_URL` |

`.env` 文件由 `cli.py` 中的 `load_dotenv()` 自动加载。

### 3.3 Provider 覆盖规则

若 CLI 传入 `--provider`：

1. 如果该 Provider 已存在于 `model_providers`，直接复用；
2. 如果不存在且未提供 `--api-key`，抛 `ConfigError`；
3. 否则新建 `ModelProvider(api_key, provider, base_url)`。

### 3.4 `--model-base-url` 与 `--api-key`

- 优先于配置文件和同名环境变量；
- 解析后会写回 `model_provider.api_key` / `base_url`。

## 4. 旧版 JSON 配置

源码：[legacy_config.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/legacy_config.py)

当 `--config-file` 以 `.json` 结尾时，`Config.create_from_legacy_config()` 会：

1. 读取 JSON；
2. 取 `default_provider`（默认 `anthropic`）；
3. 取 `max_steps`（默认 20）；
4. 解析 `model_providers` 为 `ModelParameters`；
5. 解析 `mcp_servers`；
6. 解析 `enable_lakeview`、`allow_mcp_servers`；
7. 将默认 Provider 的模型配置转换为新的 `ModelConfig`；
8. 构造 `LakeviewConfig`（若启用）；
9. 返回统一 `Config`。

默认 Provider 缺省时会生成一个 Anthropic 默认配置：

```text
model = claude-sonnet-4-20250514
max_tokens = 4096
temperature = 0.5
top_p = 1
top_k = 0
max_retries = 10
```

旧格式已废弃，建议迁移到 YAML（见 `docs/legacy_config.md`）。

## 5. CLI 总览

源码：[cli.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/cli.py)

入口声明：

```toml
[project.scripts]
trae-cli = "trae_agent.cli:main"
```

命令组：

| 命令 | 作用 |
| --- | --- |
| `trae-cli run` | 执行单次任务 |
| `trae-cli interactive` | 启动交互式会话 |
| `trae-cli show-config` | 展示解析后的配置 |
| `trae-cli tools` | 列出内置工具及描述 |

`main()` 只调用 `cli()`，由 Click 负责分发。

## 6. `trae-cli run`

### 6.1 参数

| 参数 | 说明 |
| --- | --- |
| `task` | 位置参数，任务描述 |
| `--file / -f` | 从文件读取任务；不能与 `task` 同时使用 |
| `--provider / -p` | 覆盖 Provider |
| `--model / -m` | 覆盖模型名 |
| `--model-base-url` | 覆盖 API Base URL |
| `--api-key / -k` | 覆盖 API Key |
| `--max-steps` | 覆盖最大步数 |
| `--working-dir / -w` | 工作目录 |
| `--must-patch / -mp` | 要求生成非空补丁 |
| `--config-file` | 配置文件，默认 `trae_config.yaml`，支持 `TRAE_CONFIG_FILE` |
| `--trajectory-file / -t` | 轨迹文件路径 |
| `--patch-path / -pp` | 补丁输出路径 |
| `--console-type / -ct` | `simple` 或 `rich`，默认 `simple` |
| `--agent-type / -at` | 目前只有 `trae_agent` |
| `--docker-image` | 用镜像启动新容器 |
| `--docker-container-id` | 附着到已有容器 |
| `--dockerfile-path` | 用 Dockerfile 构建镜像 |
| `--docker-image-file` | 从 tar 文件加载镜像 |
| `--docker-keep` | 任务结束后是否保留容器，默认 `True` |

### 6.2 Docker 参数互斥

四个 Docker 参数最多只能提供一个，否则直接 `sys.exit(1)`。

### 6.3 执行流程

```mermaid
flowchart TD
    A["解析参数"] --> B{"Docker 参数数量 > 1?"}
    B -- 是 --> X["报错退出"]
    B -- 否 --> C["构造 docker_config"]
    C --> D["resolve_config_file"]
    D --> E{"Docker 模式?"}
    E -- 是 --> F["check_docker()"]
    F --> G{"CLI + daemon 可用?"}
    G -- 否 --> X
    G -- 是 --> H{"dist 与 _internal 存在?"}
    H -- 否 --> I["build_with_pyinstaller()"]
    H -- 是 --> J
    I --> J["读取任务文本"]
    E -- 否 --> J
    J --> K{"task 与 --file 冲突?"}
    K -- 是 --> X
    K -- 否 --> L["Config.create().resolve_config_values()"]
    L --> M["选择 ConsoleType"]
    M --> N["ConsoleFactory.create_console()"]
    N --> O["处理 working_dir（创建/绝对路径）"]
    O --> P["创建 Agent"]
    P --> Q["非 Docker 模式 os.chdir(working_dir)"]
    Q --> R["组装 task_args"]
    R --> S["asyncio.run(agent.run(task, task_args))"]
    S --> T["输出轨迹路径"]
```

`task_args` 内容：

```python
{
    "project_path": working_dir,
    "issue": task,
    "must_patch": "true" if must_patch else "false",
    "patch_path": patch_path,
}
```

Docker 模式下还会把 `workspace_dir` 写入 `docker_config`。

### 6.4 控制台选择

- `--console-type simple`：`SimpleCLIConsole`；
- `--console-type rich`：`RichCLIConsole`；
- 未指定时由 `ConsoleFactory.get_recommended_console_type(ConsoleMode.RUN)` 返回 `SIMPLE`。

Rich 模式额外调用：

- `set_initial_task(task)`；
- `set_agent_context(agent, config.trae_agent, config_file, trajectory_file)`。

### 6.5 错误处理

- `KeyboardInterrupt`：提示中断，输出部分轨迹路径，退出码 1；
- `DockerException`：提示检查 Docker daemon 与权限；
- 其他异常：打印 traceback，输出轨迹路径，退出码 1。

## 7. `trae-cli interactive`

### 7.1 参数

与 `run` 类似，但没有 `task`、`--file`、`--working-dir`、`--must-patch`、`--patch-path`、Docker 参数。

### 7.2 模式

| ConsoleType | 行为 |
| --- | --- |
| `simple` | 传统循环：输入任务 → 输入工作目录 → 执行；支持 `help`、`status`、`clear`、`exit`/`quit` |
| `rich` | 启动 Textual App，由 `RichConsoleApp` 处理输入与命令 |

`ConsoleFactory.get_recommended_console_type(ConsoleMode.INTERACTIVE)` 推荐 `RICH`。

### 7.3 Simple 交互循环

`_run_simple_interactive_loop()`：

1. `cli_console.get_task_input()`；
2. 若 `help` 打印命令说明；
3. `cli_console.get_working_dir_input()`；
4. 若 `status` 打印 Provider、Model、工具数、配置文件、当前目录；
5. 若 `clear` 清屏；
6. 否则构造 `task_args`，并行启动控制台与 `agent.run()`；
7. 每轮结束后提示轨迹文件路径。

### 7.4 Rich 交互循环

`_run_rich_interactive_loop()`：

1. 若控制台支持 `set_agent_context`，注入 Agent；
2. `await cli_console.start()`，由 Textual App 接管整个交互。

## 8. `trae-cli show-config`

展示：

- General Settings：Default Provider、Max Steps；
- Provider Configuration：Model、Base URL、API Version、脱敏 API Key、Max Tokens、Temperature、Top P；
- Anthropic 额外展示 Top K。

API Key 展示规则：

```text
Set (abcd...wxyz)   # 前后各 4 位
```

若配置文件不存在，会先提示“使用默认配置与环境变量”，但随后仍会调用 `Config.create(config_file)`。由于 `create()` 直接 `open(config_file)`，且只捕获 `yaml.YAMLError`，文件不存在时会抛出未捕获的 `FileNotFoundError`。因此实际使用时必须提供有效的配置文件。

## 9. `trae-cli tools`

遍历 `tools_registry`，实例化每个工具并打印名称与描述。若某个工具实例化失败，会在表格中显示错误信息。

## 10. 配置文件查找

`resolve_config_file(config_file)`：

- 若后缀是 `.yaml` / `.yml`：
  - 优先使用 YAML；
  - 若不存在但同名 `.json` 存在，回退到 JSON 并打印黄色提示；
  - 两者都不存在则报错退出。
- 其他后缀原样返回。

这保证了旧项目使用 `trae_config.json` 时仍可通过默认的 `trae_config.yaml` 参数运行。

## 11. 典型配置示例

### 11.1 OpenAI

```yaml
model_providers:
  openai:
    api_key: your_openai_api_key
    provider: openai
    # base_url: https://api.openai.com/v1

models:
  trae_agent_model:
    model_provider: openai
    model: gpt-4o
    max_tokens: 8192
    temperature: 0.5
    top_p: 1
    top_k: 0
    max_retries: 10
    parallel_tool_calls: true
```

### 11.2 OpenRouter

```yaml
model_providers:
  openrouter:
    api_key: your_openrouter_api_key
    provider: openrouter
    base_url: https://openrouter.ai/api/v1

models:
  trae_agent_model:
    model_provider: openrouter
    model: anthropic/claude-3-5-sonnet
    max_tokens: 8192
    temperature: 0.5
    top_p: 1
    top_k: 0
    max_retries: 10
    parallel_tool_calls: true
```

### 11.3 Ollama

```yaml
model_providers:
  ollama:
    api_key: ollama
    provider: ollama
    base_url: http://localhost:11434/v1

models:
  trae_agent_model:
    model_provider: ollama
    model: qwen3
    max_tokens: 4096
    temperature: 0.5
    top_p: 1
    top_k: 0
    max_retries: 3
    parallel_tool_calls: false
```

## 12. 注意事项

1. `Config.create()` 强制要求至少一个模型 Provider、一个模型、一个 Agent。
2. `enable_lakeview: true` 时必须提供 `lakeview` 配置。
3. `max_steps` 无内置默认值（旧 JSON 默认 20），YAML 必须显式配置。
4. `--file` 与位置参数 `task` 互斥。
5. Docker 模式首次运行会触发 PyInstaller 构建，耗时较长。
6. `show-config` 在无配置文件时仍可能因 `Config.create()` 失败而退出。
7. 非 Docker 模式会改变进程工作目录，注意与并发/相对路径的交互。

# 10 开发、运行与测试

## 1. 环境要求

| 项 | 要求 |
| --- | --- |
| Python | >= 3.12 |
| 包管理 | 推荐 uv |
| 操作系统 | Linux / macOS / Windows（Bash 工具对 Windows 有分支兼容） |
| Docker | 仅 Docker 执行模式与评测需要 |
| 模型 API | 至少一个受支持 Provider 的 API Key |

`.python-version` 与 `pyproject.toml` 都指向 Python 3.12。

## 2. 安装

### 2.1 生产/普通使用

```bash
git clone https://github.com/bytedance/trae-agent.git
cd trae-agent
uv sync --all-extras
source .venv/bin/activate
```

### 2.2 开发环境

```bash
make install-dev
make pre-commit-install
```

`install-dev` 等价于：

```bash
uv venv
uv sync --all-extras
```

### 2.3 Makefile 目标

| 目标 | 作用 |
| --- | --- |
| `make help` | 列出可用命令 |
| `make uv-venv` | 创建 `.venv` |
| `make uv-sync` | 安装全部依赖（含 test/evaluation） |
| `make install-dev` | `uv-venv` + `uv-sync` |
| `make test` | 运行全部测试（跳过部分外部服务） |
| `make uv-test` | 通过 uv 运行测试 |
| `make pre-commit` | 安装并运行 pre-commit |
| `make pre-commit-run` | 运行全部 pre-commit 钩子 |
| `make fix-format` | `ruff format` + `ruff check --fix` |
| `make clean` | 清理构建产物与缓存 |

## 3. 配置

```bash
cp trae_config.yaml.example trae_config.yaml
```

关键字段：

- `agents.trae_agent.model`：引用 `models` 中的键；
- `agents.trae_agent.tools`：工具注册名列表；
- `model_providers`：Provider 连接信息；
- `models`：模型参数；
- `lakeview`：启用 Lakeview 时必需；
- `mcp_servers` / `allow_mcp_servers`：可选 MCP 配置。

完整说明见 [05-config-cli.md](./05-config-cli.md)。

## 4. 运行方式

### 4.1 单次任务

```bash
trae-cli run "为 utils 模块补充单元测试"
trae-cli run "修复 main.py 中的空指针问题" --working-dir /path/to/project
trae-cli run --file task.txt --trajectory-file debug.json
```

### 4.2 交互模式

```bash
trae-cli interactive
trae-cli interactive --console-type rich --provider openai --model gpt-4o --max-steps 30
```

### 4.3 指定 Provider / 模型

```bash
trae-cli run "任务" --provider openai --model gpt-4o
trae-cli run "任务" --provider anthropic --model claude-sonnet-4-20250514
trae-cli run "任务" --provider google --model gemini-2.5-flash
trae-cli run "任务" --provider openrouter --model anthropic/claude-3-5-sonnet
trae-cli run "任务" --provider doubao --model doubao-seed-1.6
trae-cli run "任务" --provider ollama --model qwen3
```

### 4.4 生成补丁

```bash
trae-cli run "任务" --must-patch --patch-path fix.patch
```

- `--must-patch`：要求 Git Diff 非空；
- `--patch-path`：任务结束后写入补丁文件。

### 4.5 Docker 模式

```bash
trae-cli run "任务" --docker-image python:3.11
trae-cli run "任务" --docker-image python:3.12 --working-dir ./workspace
trae-cli run "任务" --docker-container-id 91998a56056c
trae-cli run "任务" --dockerfile-path /abs/path/Dockerfile
trae-cli run "任务" --docker-image-file /abs/path/image.tar
```

首次运行会检查并构建 `trae_agent/dist` 下的工具产物。

### 4.6 轨迹

- 默认写入 `trajectories/trajectory_YYYYMMDD_HHMMSS.json`；
- `--trajectory-file` 可指定路径；
- 轨迹格式见 [06-console-lakeview-trajectory.md](./06-console-lakeview-trajectory.md)。

## 5. 测试

### 5.1 运行方式

```bash
# Make 目标（跳过需要外部服务的测试）
make test

# 直接 pytest
SKIP_OLLAMA_TEST=true SKIP_OPENROUTER_TEST=true SKIP_GOOGLE_TEST=true \
  uv run pytest tests/ -v --tb=short --continue-on-collection-errors
```

### 5.2 测试目录

| 文件 | 覆盖重点 |
| --- | --- |
| `tests/test_cli.py` | CLI 参数解析、长任务字符串、`--file` 读取 |
| `tests/agent/test_trae_agent.py` | `new_task` 参数校验、Git Diff 生成、测试补丁过滤 |
| `tests/tools/test_bash_tool.py` | Bash 会话、命令执行、重启 |
| `tests/tools/test_edit_tool.py` | view/create/str_replace/insert |
| `tests/tools/test_json_edit_tool.py` | JSONPath 的 view/set/add/remove |
| `tests/tools/test_mcp_tool.py` | MCPTool 参数转换与调用 |
| `tests/utils/test_config.py` | YAML/JSON 配置解析与优先级 |
| `tests/utils/test_google_client.py` | Gemini 消息与工具转换 |
| `tests/utils/test_mcp_client.py` | MCP 连接、状态、清理 |
| `tests/utils/test_ollama_client_utils.py` | Ollama 消息解析 |
| `tests/utils/test_openrouter_client_utils.py` | OpenRouter 请求头与客户端创建 |

### 5.3 pytest 配置

来自 `pyproject.toml`：

```toml
[tool.pytest.ini_options]
minversion = "6.0"
addopts = "-ra -q --strict-markers"
testpaths = ["tests"]
asyncio_mode = "auto"
markers = [
  "slow",
  "integration",
  "unit",
]
```

- `asyncio_mode = "auto"`：异步测试无需显式 `@pytest.mark.asyncio`；
- 标记 `slow` 可用于跳过慢测试；
- `--strict-markers` 要求自定义标记必须注册。

### 5.4 覆盖率

```toml
[tool.coverage.run]
source = ["trae_agent"]
omit = ["tests/*"]
```

使用 `pytest-cov` 可生成覆盖率报告。

## 6. 代码规范

### 6.1 Ruff

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["B", "SIM", "C4", "E4", "E9", "E7", "F", "I"]
```

含义：

- `B`：bugbear；
- `SIM`：简化建议；
- `C4`：comprehensions；
- `E4/E9/E7`：pycodestyle 子集；
- `F`：pyflakes；
- `I`：import 排序。

### 6.2 Pre-commit

配置包含：

| Hook | 作用 |
| --- | --- |
| `trailing-whitespace` | 去除行尾空白 |
| `end-of-file-fixer` | 文件末尾换行 |
| `check-yaml` / `check-toml` | 配置语法 |
| `check-added-large-files` | 防止大文件 |
| `detect-private-key` | 防止密钥泄露 |
| `ruff` + `ruff-format` | 检查与格式化 |
| `codespell` | 拼写检查（排除 `*.jsonl`） |
| `mypy` | 类型检查（排除 `evaluation/patch_selection`） |

### 6.3 贡献规范

来自 `CONTRIBUTING.md`：

- 遵循 PEP 8；
- 使用类型注解；
- 编写清晰 docstring；
- 新功能附带测试；
- 保持 PR 聚焦单一功能；
- Python >= 3.12；
- 提交前运行 `make test` 与 pre-commit。

## 7. CI

### 7.1 Unit Tests

`.github/workflows/unit-test.yml`：

- 触发：`pull_request` 与 `push` 到 `main`；
- 仅 `github.repository == 'bytedance/trae-agent'` 时运行；
- 步骤：
  1. `actions/checkout@v4`；
  2. `actions/setup-python@v5`，Python 3.12；
  3. `astral-sh/setup-uv@v6`；
  4. `make uv-sync`；
  5. `make uv-test`。

### 7.2 Pre-commit

`.github/workflows/pre-commit.yml` 运行 pre-commit 钩子，确保格式、静态检查与类型检查通过。

## 8. 常见问题

### 8.1 ImportError

```bash
PYTHONPATH=. trae-cli run "your task"
```

或使用：

```bash
uv run trae-cli run "your task"
```

### 8.2 API Key 不生效

```bash
echo $OPENAI_API_KEY
trae-cli show-config
```

检查：

- 环境变量名是否为 `<PROVIDER>_API_KEY`；
- `.env` 是否在运行目录；
- 配置文件中 `api_key` 是否被 CLI/环境变量覆盖。

### 8.3 找不到 `trae-cli`

```bash
uv run trae-cli run "your task"
```

### 8.4 权限错误

```bash
chmod +x /path/to/your/project
```

### 8.5 Docker 相关

- 确认 Docker CLI 与 daemon 可用：

  ```bash
  docker version
  ```

- 首次 Docker 模式会构建工具，等待时间较长；
- 附着已有容器时不能同时指定 `--working-dir`；
- `--docker-keep false` 才会删除托管容器。

### 8.6 YAML 解析失败

- 只能使用空格缩进，不能使用 Tab；
- 确认 `model_providers`、`models`、`agents` 三段都存在；
- 确认 `model` 引用名与实际键一致。

### 8.7 模型不使用工具

- 确认配置中的 `tools` 包含所需工具；
- 某些模型对工具调用支持较弱，可在 `models` 中设置 `supports_tool_calling: false` 或更换模型；
- `task_done` 是 TraeAgent 的完成信号，若模型不调用，任务会持续到 `max_steps`。

### 8.8 Rich 控制台报 MarkupError

项目已修复过包含方括号的错误消息导致的 Rich MarkupError（见提交 `d9b60cd`）。若仍遇到，可改用：

```bash
trae-cli run "任务" --console-type simple
```

## 9. 扩展开发速查

| 扩展 | 步骤 | 参考 |
| --- | --- | --- |
| 新工具 | 继承 `Tool` → 注册 `tools_registry` → 配置 `tools` | [03-tools.md](./03-tools.md) |
| 新 Provider | 实现 `BaseLLMClient` 或 `ProviderConfig` → 注册枚举与分派 | [04-llm-clients.md](./04-llm-clients.md) |
| 新 Agent | 继承 `BaseAgent` → 扩展 `AgentType` 与 `Agent` | [02-agent-core.md](./02-agent-core.md) |
| 新控制台 | 继承 `CLIConsole` → 在 `ConsoleFactory` 注册 | [06-console-lakeview-trajectory.md](./06-console-lakeview-trajectory.md) |
| 新 Benchmark | 在 `BENCHMARK_CONFIG` 增加配置 | [08-evaluation.md](./08-evaluation.md) |
| MCP 工具 | 配置 `mcp_servers` 与 `allow_mcp_servers` | [07-docker-ckg.md](./07-docker-ckg.md) |

## 10. 项目状态与路线图

`docs/roadmap.md` 列出的方向：

1. **SDK 开发**：无 CLI 的编程接口、流式轨迹记录；
2. **沙箱环境**：隔离任务执行、并行任务；
3. **轨迹分析**：对接 Wandb Weave、MLFlow，提供性能与 Token 分析；
4. **工具与 MCP**：Jupyter Notebook、配置文件等结构化格式支持；
5. **高级 Agentic Flow 与多 Agent**：多 Agent 协作、复杂工作流、领域专用 Agent。

当前 `server/` 目录只有 HTTP Server 设计文档，尚无实现代码。其目标包括：

- 无状态操作；
- 并发请求；
- 统一 JSON 响应（含流式）；
- 基于轨迹 JSON 重现/继续执行；
- 按请求选择模型与输出格式。

## 11. 版本信息

| 项 | 值 |
| --- | --- |
| 包名 | `trae-agent` |
| 版本 | `0.1.0` |
| Python | `>=3.12` |
| License | MIT |
| 技术报告 | arXiv:2507.23370 |
| 分析提交 | `e839e55` |

## 12. 进一步阅读

- 仓库 README：`README.md`
- 工具说明：`docs/tools.md`
- 轨迹说明：`docs/TRAJECTORY_RECORDING.md`
- 旧配置迁移：`docs/legacy_config.md`
- 路线图：`docs/roadmap.md`
- 评测说明：`evaluation/README.md`
- Patch Selector：`evaluation/patch_selection/README.md`

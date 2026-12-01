# 07 Docker 执行、CKG 与 MCP

对应文件：

- `trae_agent/agent/docker_manager.py`
- `trae_agent/tools/docker_tool_executor.py`
- `trae_agent/tools/ckg_tool.py`
- `trae_agent/tools/ckg/base.py`
- `trae_agent/tools/ckg/ckg_database.py`
- `trae_agent/utils/mcp_client.py`
- `trae_agent/tools/mcp_tool.py`

## 1. Docker 执行模式

### 1.1 使用方式

```bash
# 用镜像启动新容器
trae-cli run "任务" --docker-image python:3.11

# 指定镜像并挂载工作目录
trae-cli run "任务" --docker-image python:3.12 --working-dir ./workspace

# 附着到已有容器（不能同时指定 --working-dir）
trae-cli run "任务" --docker-container-id 91998a56056c

# 用 Dockerfile 构建环境
trae-cli run "任务" --dockerfile-path /abs/path/Dockerfile

# 从本地 tar 加载镜像
trae-cli run "任务" --docker-image-file /abs/path/image.tar

# 任务结束后删除容器
trae-cli run "任务" --docker-image python:3.11 --docker-keep false
```

四个来源参数互斥，最多只能提供一个。

### 1.2 CLI 侧准备

`cli.py::run()`：

1. 根据参数构造 `docker_config`；
2. 调用 `check_docker()` 检查：
   - `docker` CLI 是否存在；
   - `docker version` 是否能连通 daemon；
3. 检查 `trae_agent/dist` 与 `trae_agent/dist/_internal` 是否存在；
4. 不存在则调用 `build_with_pyinstaller()` 构建：
   - `edit_tool`
   - `json_edit_tool`
5. 把 `workspace_dir` 写入 `docker_config`。

`build_with_pyinstaller()` 使用 PyInstaller：

```bash
pyinstaller --name edit_tool trae_agent/tools/edit_tool_cli.py
pyinstaller --name json_edit_tool --hidden-import=jsonpath_ng trae_agent/tools/json_edit_tool_cli.py
```

然后把产物复制到 `trae_agent/dist`。

### 1.3 DockerManager 生命周期

源码：[docker_manager.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/agent/docker_manager.py)

常量：

```python
CONTAINER_TOOLS_PATH = "/agent_tools"
container_workspace = "/workspace"
```

构造参数：

| 参数 | 说明 |
| --- | --- |
| `image` | 镜像名 |
| `container_id` | 已有容器 ID |
| `dockerfile_path` | Dockerfile 绝对路径 |
| `docker_image_file` | 镜像 tar 文件 |
| `workspace_dir` | 宿主机工作目录 |
| `tools_dir` | 打包工具目录，通常是 `trae_agent/dist` |
| `interactive` | 保留字段，当前始终走持久 Shell |

`start()` 分支：

1. **Dockerfile**：
   - 要求绝对路径；
   - 以上级目录为构建上下文；
   - 使用唯一 tag `trae-agent-custom:<uuid>`；
   - 构建失败时打印 build log。
2. **镜像文件**：
   - 读取 tar 字节并 `client.images.load(...)`；
   - 取第一个镜像的 tag。
3. **已有容器**：
   - `client.containers.get(container_id)`；
   - `_is_managed = False`，停止时不删除。
4. **镜像启动新容器**：
   - 有 `workspace_dir`：创建目录，挂载到 `/workspace`，`working_dir=/workspace`；
   - 无 `workspace_dir`：直接启动，工作目录 `/workspace`；
   - 容器命令为 `sleep infinity`。
5. 复制工具：
   - `docker cp <tools_dir> <container.id>:/agent_tools`。
6. 启动持久 Shell：
   - `docker exec -it <container.id> /bin/bash`；
   - 使用 `pexpect.spawn`，等待 `$` 或 `#` 提示符，超时 120 秒。

`execute(command, timeout=300)`：

- 只能使用持久 Shell 模式（`_execute_interactive`），无状态模式已注释保留；
- 若 Shell 不存在或已死亡，会尝试重启；
- 发送命令后发送 `echo ---CMD_DONE---$?`；
- 等待 `---CMD_DONE---(\d+)`，解析退出码；
- 过滤掉命令本身的回显行；
- 等待下一个提示符，返回 `(exit_code, cleaned_output)`；
- 超时返回 `(-1, "Error: Command ... timed out ... Partial output: ...")`。

`stop()`：

- 关闭 pexpect Shell；
- 若 `_is_managed`，停止并删除容器；
- 已有容器不会被删除。

### 1.4 DockerToolExecutor

源码：[docker_tool_executor.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/docker_tool_executor.py)

构造：

```python
DockerToolExecutor(
    original_executor,
    docker_manager,
    docker_tools=["bash", "str_replace_based_edit_tool", "json_edit_tool"],
    host_workspace_dir,
    container_workspace_dir,
)
```

路由：

| 工具 | 执行位置 | 容器内命令 |
| --- | --- | --- |
| `bash` | 容器 | 原始 `command` |
| `str_replace_based_edit_tool` | 容器 | `/agent_tools/edit_tool <subcommand> --key 'value'` |
| `json_edit_tool` | 容器 | `/agent_tools/json_edit_tool --key 'value'`，`value` 用 `json.dumps` |
| 其他 | 宿主机 | 回退到原 `ToolExecutor` |

路径转换：

```python
if key == "path" and isinstance(value, str):
    translated = translate_path(value)
```

规则：

- 若配置了 `host_workspace_dir`，且路径位于该目录下，则转换为容器内 `/workspace/<relative>`；
- 否则保持原路径。

限制：

- 只翻译参数名为 `path` 的字段，其他路径参数（如 `file_path`）不会翻译；
- `parallel_tool_call()` 直接调用串行实现；
- 未实现的工具名会抛 `NotImplementedError`，随后被捕获并返回失败 `ToolResult`。

### 1.5 装配关系

```mermaid
flowchart LR
    BA["BaseAgent"] --> TE["ToolExecutor(本地)"]
    BA --> DTE["DockerToolExecutor"]
    DTE --> TE
    DTE --> DM["DockerManager"]
    DM --> C["Container"]
    DM --> SH["pexpect Shell"]
    DTE -- bash/edit/json --> DM
    TE -- 其他工具 --> HOST["宿主机"]
```

### 1.6 注意事项

1. 只有开启 Docker 配置时才会创建 `DockerManager`。
2. `docker_keep=True`（默认）会在任务结束后保留容器，便于排查；`False` 时删除。
3. 附着已有容器时，`workspace_dir` 无效，CLI 帮助中也明确说明。
4. 仓库中 `trae_agent/dist/dist_tools/` 提交了两个预编译工具，但 `DockerToolExecutor` 期望容器内路径是 `/agent_tools/edit_tool`；CLI 的首次构建逻辑会按预期布局生成 `trae_agent/dist/edit_tool` 等文件。若直接使用仓库内预置目录，需注意路径布局差异。
5. 持久 Shell 使用 `pexpect`，依赖交互式 TTY；在某些 CI 环境中可能不稳定。
6. 容器内工具是独立可执行文件，不依赖容器中的 Python 包。

## 2. 代码知识图谱 CKG

### 2.1 目标

CKG（Code Knowledge Graph）用 tree-sitter 解析源码，抽取函数、类、方法及其行号/函数体，存入 SQLite，供模型按名称检索。它解决的是“只知道符号名，想快速定位定义与实现”的场景。

### 2.2 存储位置

源码：[ckg_database.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/ckg/ckg_database.py)

```python
LOCAL_STORAGE_PATH = Path.home() / ".trae-agent"
CKG_DATABASE_PATH = LOCAL_STORAGE_PATH / "ckg"
CKG_STORAGE_INFO_FILE = CKG_DATABASE_PATH / "storage_info.json"
CKG_DATABASE_EXPIRY_TIME = 60 * 60 * 24 * 7  # 1 周
```

- 数据库文件：`~/.trae-agent/ckg/<snapshot_hash>.db`
- 索引信息：`~/.trae-agent/ckg/storage_info.json`
- 过期清理：`clear_older_ckg()` 删除超过 7 天的 `.db`
- 清理时机：每次 `BaseAgent.__init__`

### 2.3 快照哈希

`get_folder_snapshot_hash(folder_path)`：

1. **Git 仓库**：
   - `git status --porcelain` 判断是否有未提交变更；
   - `git rev-parse HEAD` 取提交哈希；
   - 干净：`git-clean-<commit>`
   - 脏：`git-dirty-<commit>-<md5(status)[:8]>`
2. **非 Git 仓库**：
   - 遍历所有非隐藏文件；
   - 用文件名、mtime、size 计算 MD5；
   - `metadata-<md5>`

用途：命中相同哈希时复用已有数据库，否则删除旧库并重建。

### 2.4 数据库 Schema

```sql
CREATE TABLE IF NOT EXISTS functions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    body TEXT NOT NULL,
    start_line INTEGER NOT NULL,
    end_line INTEGER NOT NULL,
    parent_function TEXT,
    parent_class TEXT
);

CREATE TABLE IF NOT EXISTS classes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    body TEXT NOT NULL,
    fields TEXT,
    methods TEXT,
    start_line INTEGER NOT NULL,
    end_line INTEGER NOT NULL
);
```

### 2.5 支持语言

源码：[ckg/base.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/tools/ckg/base.py)

```python
extension_to_language = {
    ".py": "python",
    ".java": "java",
    ".cpp": "cpp",
    ".hpp": "cpp",
    ".c++": "cpp",
    ".cxx": "cpp",
    ".cc": "cpp",
    ".c": "c",
    ".h": "c",
    ".ts": "typescript",
    ".tsx": "typescript",
    ".js": "javascript",
    ".jsx": "javascript",
}
```

数据类：

```python
@dataclass
class FunctionEntry:
    name: str
    file_path: str
    body: str
    start_line: int
    end_line: int
    parent_function: str | None = None
    parent_class: str | None = None

@dataclass
class ClassEntry:
    name: str
    file_path: str
    body: str
    start_line: int
    end_line: int
    fields: str | None = None
    methods: str | None = None
```

### 2.6 构建流程

`CKGDatabase.__init__(codebase_path)`：

1. 计算当前快照哈希；
2. 读取 `storage_info.json` 中的历史哈希；
3. 若一致，复用对应 `.db`；
4. 否则删除旧库，创建新库并写入表结构；
5. 调用 `_construct_ckg()`。

`_construct_ckg()`：

1. 递归遍历代码库；
2. 跳过隐藏文件与隐藏目录；
3. 按后缀映射语言；
4. 懒加载 `tree_sitter_languages.get_parser(language)`；
5. 解析为 AST；
6. 按语言分派到递归访问函数：
   - `_recursive_visit_python`
   - `_recursive_visit_java`
   - `_recursive_visit_cpp`
   - `_recursive_visit_c`
   - `_recursive_visit_typescript`
   - `_recursive_visit_javascript`

### 2.7 查询

`query_function(identifier, entry_type)`：

- 按 `name = ?` 查询 `functions`；
- `entry_type="function"`：只返回 `parent_class IS NULL` 的记录；
- `entry_type="class_method"`：只返回 `parent_class IS NOT NULL` 的记录。

`query_class(identifier)`：

- 按 `name = ?` 查询 `classes`；
- 返回 `ClassEntry` 列表。

### 2.8 CKGTool 输出

| 命令 | 输出 |
| --- | --- |
| `search_function` | `序号. file_path:start-end` + 函数体 |
| `search_class` | 类位置 + Fields + Methods + 类体 |
| `search_class_method` | 方法位置 + 所在类 + 方法体 |

- `print_body` 默认 `true`；
- 超过 16000 字符时截断，并提示还有多少条未展示。

### 2.9 已知限制

源码注释明确列出：

1. 对已索引代码库的子目录会重新构建一份 CKG；
2. 重建是整库重建，没有做增量更新；
3. JavaScript / TypeScript 的 AST 不完整，匿名函数、箭头函数等未被解析。

### 2.10 启用方式

在配置的 `tools` 中加入 `ckg`：

```yaml
tools:
  - bash
  - str_replace_based_edit_tool
  - sequentialthinking
  - task_done
  - ckg
```

工具会自动按 `path` 缓存数据库，首次查询时构建。

## 3. MCP 支持

### 3.1 配置

```yaml
allow_mcp_servers:
  - playwright

mcp_servers:
  playwright:
    command: npx
    args:
      - "@playwright/mcp@0.0.27"
```

`MCPServerConfig` 字段：

| 字段 | 传输方式 | 说明 |
| --- | --- | --- |
| `command` / `args` / `env` / `cwd` | stdio | 启动本地 MCP Server |
| `url` | SSE | 当前未实现 |
| `http_url` / `headers` | Streamable HTTP | 当前未实现 |
| `tcp` | WebSocket | 当前未实现 |
| `timeout` / `trust` / `description` | 通用 | 预留元数据 |

### 3.2 连接与发现

源码：[mcp_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/mcp_client.py)

`MCPClient.connect_and_discover(...)`：

1. 若 `http_url` 或 `url` 存在，抛 `NotImplementedError`；
2. 若 `command` 存在，构造 `StdioServerParameters`，通过 `stdio_client(params)` 建立传输；
3. 若都没有，抛 `ValueError`；
4. `connect_to_server()`：
   - 状态置为 `CONNECTING`；
   - `ClientSession(stdio, write)` 进入 `AsyncExitStack`；
   - `session.initialize()`；
   - 状态置为 `CONNECTED`；
5. `list_tools()` 获取工具列表；
6. 每个 MCP 工具包装为 `MCPTool(self, tool, model_provider)`，追加到容器列表。

状态枚举：

```python
class MCPServerStatus(Enum):
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    CONNECTED = "connected"
```

清理：

- `cleanup(name)` 关闭 `AsyncExitStack`，状态置为 `DISCONNECTED`。

### 3.3 与 Agent 的集成

`TraeAgent.initialise_mcp()`：

1. `discover_mcp_tools()`；
2. 把发现的工具追加到 `self._tools`。

`Agent.run()` 在 `new_task` 之后调用 `initialise_mcp()`。

`TraeAgent.cleanup_mcp_clients()`：

- 遍历 `mcp_clients`，逐个清理；
- 清空列表。

### 3.4 注意事项

1. 仅实现 stdio 传输；SSE、HTTP、WebSocket 配置会直接失败。
2. `allow_mcp_servers` 必须是列表；为 `None` 时 `discover_mcp_tools()` 直接返回。
3. 每个 Server 使用独立 `MCPClient` 与独立 `AsyncExitStack`。
4. 连接失败会清理该客户端并继续下一个 Server，不阻断主任务。
5. MCP 工具结果只取首个 content 文本，复杂多段内容会被忽略。

## 4. 三者关系总结

| 能力 | 解决的问题 | 是否改变推理 | 依赖 |
| --- | --- | --- | --- |
| Docker | 隔离执行环境、保护宿主机、复现环境 | 否，只改变工具执行位置 | Docker、pexpect、PyInstaller 产物 |
| CKG | 快速定位符号定义，减少盲目搜索 | 间接，工具输出进入上下文 | tree-sitter、SQLite |
| MCP | 接入外部工具生态 | 是，扩展动作空间 | MCP Server、stdio |

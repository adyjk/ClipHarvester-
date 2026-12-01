# 02 Agent 核心模块

对应目录：`trae_agent/agent/`

## 1. 模块组成

| 文件 | 核心符号 | 职责 |
| --- | --- | --- |
| `agent.py` | `AgentType`、`Agent` | 门面层：创建具体 Agent、轨迹记录器、控制台、MCP 初始化与生命周期管理 |
| `base_agent.py` | `BaseAgent` | 通用执行主循环、步骤状态推进、工具调用、轨迹/控制台钩子 |
| `trae_agent.py` | `TraeAgent` | 软件工程领域 Agent：系统提示、`task_done` 判定、Git Diff、补丁过滤、MCP 清理 |
| `agent_basics.py` | `AgentState`、`AgentStepState`、`AgentStep`、`AgentExecution`、`AgentError` | 执行数据模型与异常 |
| `docker_manager.py` | `DockerManager` | 容器生命周期与持久 Shell（详见 [07-docker-ckg.md](./07-docker-ckg.md)） |

## 2. 门面层 `Agent`

源码：[agent.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/agent/agent.py)

### 2.1 `AgentType`

当前只有一个枚举值：

```python
class AgentType(Enum):
    TraeAgent = "trae_agent"
```

`Agent.__init__` 支持传入 `AgentType` 或字符串，内部统一转换为枚举。

### 2.2 构造流程

`Agent.__init__(agent_type, config, trajectory_file, cli_console, docker_config, docker_keep)` 的关键步骤：

1. 解析 `agent_type`。
2. 创建轨迹记录器：
   - 指定 `trajectory_file` 时使用指定路径；
   - 否则 `TrajectoryRecorder()` 自动生成 `trajectories/trajectory_YYYYMMDD_HHMMSS.json`。
3. 根据 `AgentType` 创建具体 Agent：
   - 校验 `config.trae_agent` 非空；
   - 将 `docker_config`、`docker_keep` 传入 `TraeAgent`；
   - 调用 `set_cli_console(cli_console)`。
4. 若存在控制台：
   - `config.trae_agent.enable_lakeview` 为真时注入 `config.lakeview`；
   - 否则注入 `None`，关闭 Lakeview。
5. 调用 `agent.set_trajectory_recorder(self.trajectory_recorder)`，同时把记录器传给底层 LLM Client。

### 2.3 `Agent.run()`

`run(task, extra_args, tool_names)` 是外部统一入口，流程如下：

```python
self.agent.new_task(task, extra_args, tool_names)

if self.agent.allow_mcp_servers:
    await self.agent.initialise_mcp()

# 打印任务详情（Task / Provider / Model / Max Steps / Trajectory / Tools）
self.agent.cli_console.print_task_details(task_details)

# 并行启动控制台
console_task = asyncio.create_task(cli_console.start())

try:
    execution = await self.agent.execute_task()
finally:
    await self.agent.cleanup_mcp_clients()

await console_task
return execution
```

设计要点：

- MCP 工具在 `new_task` 之后、执行之前发现，因此系统提示已经构造完成，但工具列表仍可追加。
- 控制台作为独立 `asyncio.Task` 运行，避免阻塞 Agent 主循环。
- `finally` 中再次清理 MCP，防止执行异常导致异步上下文泄漏。

## 3. 执行数据模型 `agent_basics.py`

源码：[agent_basics.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/agent/agent_basics.py)

### 3.1 状态枚举

`AgentState`（任务级）：

| 值 | 含义 |
| --- | --- |
| `IDLE` | 初始状态 |
| `RUNNING` | 执行中 |
| `COMPLETED` | 成功完成 |
| `ERROR` | 异常或超过最大步数 |

`AgentStepState`（步骤级）：

| 值 | 含义 |
| --- | --- |
| `THINKING` | 正在等待 LLM 响应 |
| `CALLING_TOOL` | 正在执行工具 |
| `REFLECTING` | 正在生成反思 |
| `COMPLETED` | 步骤完成 |
| `ERROR` | 步骤异常 |

### 3.2 `AgentStep`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `step_number` | `int` | 从 1 开始 |
| `state` | `AgentStepState` | 当前步骤状态 |
| `thought` | `str \| None` | 预留的思考内容 |
| `tool_calls` | `list[ToolCall] \| None` | 本轮工具调用 |
| `tool_results` | `list[ToolResult] \| None` | 工具执行结果 |
| `llm_response` | `LLMResponse \| None` | 本轮模型响应 |
| `reflection` | `str \| None` | 反思文本 |
| `error` | `str \| None` | 错误信息 |
| `extra` | `dict \| None` | 扩展字段 |
| `llm_usage` | `LLMUsage \| None` | 本步骤 Token 用量 |

### 3.3 `AgentExecution`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `task` | `str` | 原始任务文本 |
| `steps` | `list[AgentStep]` | 所有已完成的步骤 |
| `final_result` | `str \| None` | 最终输出 |
| `success` | `bool` | 是否成功 |
| `total_tokens` | `LLMUsage \| None` | 累计 Token 用量 |
| `execution_time` | `float` | 总耗时（秒） |
| `agent_state` | `AgentState` | 最终任务状态 |

### 3.4 `AgentError`

统一的 Agent 配置/执行异常类型，主要在 `TraeAgent.new_task()` 参数缺失时抛出。

## 4. 通用主循环 `BaseAgent`

源码：[base_agent.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/agent/base_agent.py)

### 4.1 构造与依赖装配

`BaseAgent.__init__(agent_config, docker_config=None, docker_keep=True)`：

| 成员 | 初始化逻辑 |
| --- | --- |
| `_llm_client` | `LLMClient(agent_config.model)`，按 Provider 分派 |
| `_model_config` | `agent_config.model` |
| `_max_steps` | `agent_config.max_steps` |
| `_tools` | 遍历 `agent_config.tools`，通过 `tools_registry[name](model_provider=provider)` 实例化 |
| `_tool_caller` | 默认 `ToolExecutor(self._tools)`；有 Docker 配置时替换为 `DockerToolExecutor` |
| `_cli_console` | 初始为 `None`，由 `Agent` 注入 |
| `_trajectory_recorder` | 初始为 `None`，由 `Agent` 注入 |
| `docker_manager` | 仅 Docker 模式创建，镜像/容器/Dockerfile/工作区来自 `docker_config` |

构造函数最后会调用 `clear_older_ckg()`，清理超过一周的代码知识图谱数据库。

Docker 模式下的工具目录：

```python
project_root = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))  # trae_agent/
tools_dir = os.path.join(project_root, "dist")
```

`DockerToolExecutor` 只把 `bash`、`str_replace_based_edit_tool`、`json_edit_tool` 路由到容器，其余工具仍在宿主机执行。

### 4.2 `execute_task()` 主循环

伪代码：

```python
if docker_manager:
    docker_manager.start()

execution = AgentExecution(task=self._task, steps=[])
messages = self._initial_messages
step_number = 1
execution.agent_state = RUNNING

while step_number <= max_steps:
    step = AgentStep(step_number=step_number, state=THINKING)
    try:
        messages = await self._run_llm_step(step, messages, execution)
        await self._finalize_step(step, messages, execution)
        if execution.agent_state == COMPLETED:
            break
        step_number += 1
    except Exception as error:
        execution.agent_state = ERROR
        step.state = ERROR
        step.error = str(error)
        await self._finalize_step(step, messages, execution)
        break

if step_number > max_steps and not execution.success:
    execution.final_result = "Task execution exceeded maximum steps without completion."
    execution.agent_state = ERROR
```

收尾动作：

- Docker 模式且 `docker_keep=False` 时停止容器；
- `await self._close_tools()` 释放 Bash 会话等资源；
- 记录 `execution_time`；
- 清理 MCP 客户端；
- 最后刷新一次控制台并返回 `AgentExecution`。

### 4.3 `_run_llm_step()` 单步逻辑

1. 将步骤状态设为 `THINKING` 并刷新控制台。
2. 调用 `self._llm_client.chat(messages, self._model_config, self._tools)`。
3. 保存 `llm_response`，刷新控制台。
4. 累加 Token 用量。
5. 判断完成：
   - 若 `llm_indicates_task_completed()` 为真：
     - `_is_task_completed()` 为真：设置 `COMPLETED`、`success=True`、`final_result=content`，返回原消息；
     - 否则：保持 `RUNNING`，返回一条 `user` 消息（如“补丁为空，请继续修复”）。
   - 否则进入 `_tool_call_handler()`。

### 4.4 `_tool_call_handler()` 工具分支

- 无工具调用：返回一条提示消息 `It seems that you have not completed the task.`。
- 有工具调用：
  1. 步骤状态设为 `CALLING_TOOL`，保存 `tool_calls`；
  2. 根据 `model_config.parallel_tool_calls` 选择 `parallel_tool_call` 或 `sequential_tool_call`；
  3. 保存 `tool_results`；
  4. 每个结果包装为 `LLMMessage(role="user", tool_result=result)`；
  5. 若 `reflect_on_result()` 返回非空，追加 `assistant` 反思消息。

### 4.5 可覆写钩子

| 方法 | 默认行为 | 覆写目的 |
| --- | --- | --- |
| `new_task` | 抽象方法 | 初始化任务消息 |
| `execute_task` | 通用循环 | 增加执行前后逻辑 |
| `reflect_on_result` | 把失败工具错误拼成反思 | 自定义反思策略；`TraeAgent` 返回 `None` |
| `llm_indicates_task_completed` | 匹配 “done/completed” 等关键词 | `TraeAgent` 改为检查 `task_done` 工具 |
| `_is_task_completed` | 恒为 `True` | `TraeAgent` 增加“必须产生补丁”校验 |
| `task_incomplete_message` | 通用提示 | `TraeAgent` 返回补丁为空提示 |
| `cleanup_mcp_clients` | 抽象方法 | 子类清理 MCP 客户端 |
| `get_system_prompt` | 无（由子类提供） | 返回领域系统提示 |

### 4.6 轨迹与控制台钩子

- `_record_handler(step, messages)`：若存在轨迹记录器，调用 `record_agent_step(...)`，写入步骤号、状态、消息、响应、工具调用/结果、反思与错误。
- `_update_cli_console(step, execution)`：若存在控制台，调用 `update_status(step, execution)`。
- `_update_llm_usage(response, execution)`：使用 `LLMUsage.__add__` 累加 Token 用量。

## 5. 领域 Agent `TraeAgent`

源码：[trae_agent.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/agent/trae_agent.py)

### 5.1 专属字段

| 字段 | 说明 |
| --- | --- |
| `project_path` | 项目根目录 |
| `base_commit` | 可选，生成 Diff 的基准提交 |
| `must_patch` | `"true"` 时要求最终 Git Diff 非空 |
| `patch_path` | 可选，任务结束后写入补丁的路径 |
| `mcp_servers_config` | MCP Server 配置字典 |
| `allow_mcp_servers` | 允许启用的 MCP Server 名称列表 |
| `mcp_tools` | 发现的 MCP 工具 |
| `mcp_clients` | 已连接的 MCP 客户端，用于清理 |

默认工具名常量：

```python
TraeAgentToolNames = [
    "str_replace_based_edit_tool",
    "sequentialthinking",
    "json_edit_tool",
    "task_done",
    "bash",
]
```

注意：该常量用于“未显式提供工具且 `_tools` 为空”时的兜底；正常 CLI 路径使用配置中的 `tools`。

### 5.2 `new_task()`

参数要求：

- `extra_args` 必须提供，且必须包含 `project_path`，否则抛 `AgentError`。
- `issue` 可选，写入用户消息的“问题描述”部分。
- `base_commit`、`must_patch`、`patch_path` 若存在，会 `setattr` 到实例。

构造的消息序列：

1. `system`：`TRAE_AGENT_SYSTEM_PROMPT`。
2. `user`：
   - `[Project root path]: ...`（Docker 模式固定为 `/workspace`）；
   - 可选 `[Problem statement]: ...`。

若已挂载轨迹记录器，调用 `start_recording(task, provider, model, max_steps)`。

> 源码细节：Docker 分支使用的是原始字符串 `r"[Project root path]:\workspace\n\n"`，因此 `\n` 不会转义为换行，路径也写作 `\workspace` 而非 `/workspace`。这更接近实现瑕疵而非有意设计，阅读或修改时需注意。

### 5.3 `execute_task()`

先调用 `super().execute_task()`，随后：

1. 若存在轨迹记录器，调用 `finalize_recording(success, final_result)`。
2. 若存在 `patch_path`，把 `get_git_diff()` 写入文件。

### 5.4 完成判定

```python
def llm_indicates_task_completed(self, llm_response):
    if llm_response.tool_calls is None:
        return False
    return any(tc.name == "task_done" for tc in llm_response.tool_calls)
```

```python
def _is_task_completed(self, llm_response):
    if self.must_patch == "true":
        patch = self.remove_patches_to_tests(self.get_git_diff())
        if not patch.strip():
            return False
    return True
```

因此：

- 模型必须调用 `task_done` 才可能结束任务；
- 开启 `--must-patch` 时，若补丁为空或仅修改测试目录，会返回“补丁为空”提示并要求继续；
- 完成提示文本为 `ERROR! Your Patch is empty. Please provide a patch that fixes the problem.`

### 5.5 Git Diff 与测试补丁过滤

`get_git_diff()`：

- 若 `project_path` 不是目录则返回空字符串；
- 临时 `chdir` 到项目目录；
- 无 `base_commit`：执行 `git --no-pager diff`；
- 有 `base_commit`：执行 `git --no-pager diff <base_commit> HEAD`；
- 捕获 `CalledProcessError` / `FileNotFoundError` 并返回空字符串；
- 最终恢复原工作目录。

`remove_patches_to_tests(model_patch)`：

- 逐行扫描 `diff --git a/...`；
- 若目标路径包含 `/test/`、`/tests/`、`/testing/`、`test_`、`tox.ini`，则丢弃该文件的所有变更行；
- 用于 SWE-bench 场景，避免模型修改测试代码影响验收。

该函数改编自 Aider 的 Apache-2.0 实现，源码中保留了版权说明。

### 5.6 MCP 初始化与清理

`initialise_mcp()`：

1. 调用 `discover_mcp_tools()`；
2. 若发现工具，追加到 `self._tools`。

`discover_mcp_tools()`：

- 遍历 `mcp_servers_config`；
- `allow_mcp_servers is None` 时直接返回（视为不允许任何 MCP）；
- 名称不在允许列表则跳过；
- 每个 Server 创建独立 `MCPClient`，调用 `connect_and_discover(...)`；
- 成功则保存客户端，失败则清理并继续下一个。

`cleanup_mcp_clients()`：

- 遍历所有客户端，逐个 `cleanup("cleanup")`；
- 清空列表；异常被抑制，避免影响主流程。

### 5.7 系统提示

源码：[agent_prompt.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/prompt/agent_prompt.py)

提示词要求模型遵循固定工程流程：

1. 理解问题；
2. 探索并定位相关代码；
3. **先写复现脚本/测试**；
4. 调试定位根因；
5. 做最小、精准的修复；
6. 严格验证：复现脚本、现有测试、新测试、边界情况；
7. 总结工作。

同时强调：

- 所有 `file_path` 必须使用绝对路径，由 `[Project root path]` 拼接；
- 大量使用 `sequentialthinking` 工具；
- 确认解决后调用 `task_done`。

## 6. Docker 模式的装配关系

`BaseAgent` 在 Docker 模式下的关键对象：

```text
DockerManager
  ├── image / container_id / dockerfile_path / docker_image_file
  ├── workspace_dir -> /workspace
  ├── tools_dir -> /agent_tools
  └── pexpect persistent shell

DockerToolExecutor
  ├── original_executor: ToolExecutor
  ├── docker_tools: {bash, str_replace_based_edit_tool, json_edit_tool}
  ├── host_workspace_dir
  └── container_workspace_dir
```

工具调用路由规则：

- 命中 `docker_tools`：构造容器内命令并通过 `DockerManager.execute()` 执行；
- 未命中：回退到本地 `ToolExecutor`。

细节见 [07-docker-ckg.md](./07-docker-ckg.md)。

## 7. 使用建议与注意事项

1. **自定义 Agent**：优先继承 `BaseAgent`，实现 `new_task`、`get_system_prompt`、`cleanup_mcp_clients`，按需覆写完成判定。
2. **不要依赖自然语言完成信号**：`TraeAgent` 只认 `task_done` 工具；若换模型后模型不使用工具，需要调整提示或覆写判定。
3. **补丁校验会排除测试目录**：这是为 SWE-bench 验收服务的行为，业务场景如确实需要修改测试，应关闭 `--must-patch` 或覆写 `remove_patches_to_tests`。
4. **多任务并发**：`get_git_diff()` 和 CLI 都会切换进程工作目录，非 Docker 模式下不适合同进程并发。
5. **异常处理粒度**：单步异常会被捕获并记录为 `ERROR` 步骤，不会抛出到 CLI；只有 `execute_task` 外层未捕获异常才会写入 `final_result`。

# 01 整体架构

## 1. 设计目标

Trae Agent 的架构围绕三个目标展开：

1. **透明可研究**：Agent 主循环、工具调用、消息转换、轨迹记录都保持显式，便于做消融实验与行为分析。
2. **模块可替换**：LLM Provider、工具、控制台、Agent 类型均通过抽象基类与注册表解耦。
3. **真实工程可用**：支持持久化 Shell、文件编辑、Docker 隔离、Git 补丁生成、MCP 扩展与基准评测。

它不是一个“把所有逻辑塞进一个 Agent 类”的实现，而是典型的**分层 + 组合**架构：

- `cli.py` 负责参数解析与装配；
- `Agent` 门面负责把配置、轨迹、控制台、MCP 组合起来；
- `BaseAgent` 负责通用 ReAct 式主循环；
- `TraeAgent` 只覆写软件工程领域相关钩子；
- `ToolExecutor` 与 `LLMClient` 分别封装“动作空间”和“推理后端”；
- `CLIConsole`、`TrajectoryRecorder`、`LakeView` 作为横切能力旁路接入。

## 2. 分层视图

```mermaid
flowchart TB
    subgraph Entry["入口层"]
        CLI["cli.py<br/>Click 命令"]
        MAIN["trae-cli 入口<br/>pyproject scripts"]
    end

    subgraph Orchestration["编排层"]
        AGENT_FACADE["agent/agent.py<br/>Agent 门面"]
        BASE["agent/base_agent.py<br/>BaseAgent 主循环"]
        TRAE["agent/trae_agent.py<br/>TraeAgent 领域逻辑"]
    end

    subgraph Capability["能力层"]
        LLM["utils/llm_clients<br/>LLMClient + Provider 适配"]
        TOOLS["tools<br/>Tool + ToolExecutor"]
        MCP["utils/mcp_client.py<br/>MCPClient"]
        DOCKER["agent/docker_manager.py<br/>DockerToolExecutor"]
        CKG["tools/ckg<br/>CKGDatabase"]
    end

    subgraph CrossCut["横切层"]
        CONSOLE["utils/cli<br/>Simple / Rich Console"]
        TRAJ["trajectory_recorder.py"]
        LAKE["lake_view.py"]
        CONFIG["utils/config.py"]
    end

    subgraph External["外部系统"]
        PROVIDERS["OpenAI / Anthropic / Google<br/>Azure / OpenRouter / Doubao / Ollama"]
        SHELL["Bash / 文件系统"]
        MCP_SRV["MCP Servers"]
        CONTAINER["Docker Containers"]
    end

    MAIN --> CLI
    CLI --> CONFIG
    CLI --> AGENT_FACADE
    AGENT_FACADE --> TRAE
    AGENT_FACADE --> TRAJ
    AGENT_FACADE --> CONSOLE
    TRAE --> BASE
    BASE --> LLM
    BASE --> TOOLS
    TOOLS --> MCP
    TOOLS --> CKG
    TOOLS --> DOCKER
    DOCKER --> CONTAINER
    LLM --> PROVIDERS
    TOOLS --> SHELL
    MCP --> MCP_SRV
    CONSOLE --> LAKE
    BASE --> CONSOLE
    BASE --> TRAJ
```

### 分层职责

| 层 | 目录 | 职责 | 不负责 |
| --- | --- | --- | --- |
| 入口层 | `trae_agent/cli.py` | 解析 CLI、加载配置、选择控制台、组装 Agent | Agent 执行细节 |
| 编排层 | `trae_agent/agent/` | 任务生命周期、主循环、完成判定、Docker 生命周期 | 具体 API 调用与工具实现 |
| 能力层 | `tools/`、`utils/llm_clients/`、`utils/mcp_client.py` | 动作执行、模型通信、MCP 发现 | 任务级状态机 |
| 横切层 | `utils/cli/`、`trajectory_recorder.py`、`lake_view.py` | 展示、记录、摘要 | 改变执行结果 |
| 配置层 | `utils/config.py`、`legacy_config.py` | 配置建模、校验、覆盖优先级 | 运行期状态 |
| 评测层 | `evaluation/` | 批量跑基准、收集补丁、调用 Harness、Patch 选择 | 在线 Agent 逻辑 |

## 3. 核心对象关系

```mermaid
classDiagram
    direction LR

    class Agent {
        +AgentType agent_type
        +TraeAgent agent
        +TrajectoryRecorder trajectory_recorder
        +run(task, extra_args, tool_names)
    }

    class BaseAgent {
        <<abstract>>
        #LLMClient _llm_client
        #list~Tool~ _tools
        #ToolExecutor _tool_caller
        #int _max_steps
        #list~LLMMessage~ _initial_messages
        +execute_task() AgentExecution
        #_run_llm_step()
        #_tool_call_handler()
        #_finalize_step()
        +reflect_on_result()
        +llm_indicates_task_completed()
        +cleanup_mcp_clients()
    }

    class TraeAgent {
        +str project_path
        +str base_commit
        +str must_patch
        +str patch_path
        +new_task(task, extra_args, tool_names)
        +get_system_prompt()
        +get_git_diff()
        +remove_patches_to_tests(patch)
        +initialise_mcp()
    }

    class ToolExecutor {
        +execute_tool_call(ToolCall) ToolResult
        +parallel_tool_call(list) list
        +sequential_tool_call(list) list
    }

    class Tool {
        <<abstract>>
        +str name
        +str description
        +list~ToolParameter~ parameters
        +json_definition()
        +get_input_schema()
        +execute(arguments) ToolExecResult
    }

    class LLMClient {
        +LLMProvider provider
        +BaseLLMClient client
        +chat(messages, model_config, tools, reuse_history)
    }

    class CLIConsole {
        <<abstract>>
        +start()
        +update_status(step, execution)
        +print_task_details(details)
    }

    class TrajectoryRecorder {
        +start_recording()
        +record_llm_interaction()
        +record_agent_step()
        +finalize_recording()
    }

    class AgentExecution {
        +str task
        +list~AgentStep~ steps
        +bool success
        +LLMUsage total_tokens
        +AgentState agent_state
    }

    class AgentStep {
        +int step_number
        +AgentStepState state
        +LLMResponse llm_response
        +list~ToolCall~ tool_calls
        +list~ToolResult~ tool_results
    }

    Agent --> BaseAgent
    BaseAgent <|-- TraeAgent
    Agent --> TrajectoryRecorder
    Agent --> CLIConsole
    BaseAgent --> LLMClient
    BaseAgent --> ToolExecutor
    ToolExecutor --> Tool
    BaseAgent --> AgentExecution
    AgentExecution --> AgentStep
```

## 4. 一次 `trae-cli run` 的完整时序

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant CLI as cli.py
    participant C as Config
    participant A as Agent
    participant T as TraeAgent
    participant B as BaseAgent
    participant L as LLMClient
    participant E as ToolExecutor
    participant X as Tool
    participant R as TrajectoryRecorder
    participant O as CLIConsole

    U->>CLI: trae-cli run "task" --working-dir ...
    CLI->>C: Config.create(config_file)
    C-->>CLI: Config
    CLI->>C: resolve_config_values(provider, model, ...)
    CLI->>CLI: 选择 Simple/Rich Console
    CLI->>A: Agent(agent_type, config, trajectory_file, console, docker_config)
    A->>R: 创建/自动命名 TrajectoryRecorder
    A->>T: TraeAgent(config)
    T->>T: LLMClient + tools_registry 实例化工具
    A->>O: set_lakeview(enable_lakeview ? config.lakeview : None)
    A->>T: set_trajectory_recorder(recorder)
    CLI->>A: asyncio.run(agent.run(task, task_args))
    A->>T: new_task(task, {project_path, issue, must_patch, patch_path})
    T->>R: start_recording(task, provider, model, max_steps)
    A->>T: initialise_mcp()（若 allow_mcp_servers 非空）
    A->>O: print_task_details(...)
    A->>O: create_task(console.start())
    A->>B: execute_task()
    loop 直到完成或达到 max_steps
        B->>O: update_status(step=THINKING)
        B->>L: chat(messages, model_config, tools)
        L-->>B: LLMResponse(content, tool_calls, usage)
        B->>O: update_status(step)
        alt 模型调用 task_done
            B->>B: _is_task_completed() 检查 must_patch
            B-->>B: AgentState.COMPLETED
        else 存在工具调用
            B->>E: parallel/sequential_tool_call(tool_calls)
            E->>X: execute(arguments)
            X-->>E: ToolExecResult
            E-->>B: list[ToolResult]
            B->>O: update_status(step)
        else 无工具调用
            B->>B: 追加提示“任务未完成”
        end
        B->>R: record_agent_step(...)
        B->>O: update_status(step=COMPLETED)
    end
    B-->>A: AgentExecution
    A->>T: finalize_recording(success, final_result)
    T->>T: 若 patch_path 存在则写入 Git Diff
    A->>O: 等待 console 任务结束
    CLI->>U: 输出轨迹文件路径
```

关键点：

- `Agent.run()` 不是简单 `await execute_task()`，它还要处理 MCP 初始化、Console 生命周期与异常清理。
- `BaseAgent.execute_task()` 内部使用**同步** `LLMClient.chat()`，外层是 `async`；LLM 调用会阻塞事件循环，工具调用则是异步并发。
- 每个步骤结束后立刻写入轨迹文件，因此任务中断也能保留已完成部分。

## 5. Agent 状态机

### 5.1 任务级状态 `AgentState`

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUNNING: execute_task 开始
    RUNNING --> COMPLETED: task_done 且通过完成校验
    RUNNING --> ERROR: 步骤异常 / 超过最大步数
    COMPLETED --> [*]
    ERROR --> [*]
```

### 5.2 步骤级状态 `AgentStepState`

```mermaid
stateDiagram-v2
    [*] --> THINKING
    THINKING --> CALLING_TOOL: 模型返回 tool_calls
    THINKING --> COMPLETED: 模型表示任务完成
    CALLING_TOOL --> REFLECTING: 存在失败结果且启用了反思
    CALLING_TOOL --> COMPLETED: 无需反思
    REFLECTING --> COMPLETED
    THINKING --> ERROR: LLM 调用异常
    CALLING_TOOL --> ERROR: 未捕获异常
    COMPLETED --> [*]
    ERROR --> [*]
```

## 6. 消息与动作模型

Agent 内部不直接使用任何厂商 SDK 的对象，而是统一为三个数据类：

```text
LLMMessage(role, content, tool_call, tool_result)
LLMResponse(content, usage, model, finish_reason, tool_calls)
ToolCall(name, call_id, arguments, id)
ToolResult(call_id, name, success, result, error, id)
```

数据流：

1. `TraeAgent.new_task()` 构造 `system` 消息与 `user` 消息。
2. `LLMClient.chat()` 将统一消息转换为各 Provider 的格式。
3. Provider 返回的工具调用被解析为 `ToolCall`。
4. `ToolExecutor` 执行后将结果包装为 `ToolResult`。
5. `BaseAgent` 把每个 `ToolResult` 包装成 `LLMMessage(role="user", tool_result=...)`，进入下一轮。
6. `TrajectoryRecorder` 在 LLM 交互与步骤两个粒度同时记录。

## 7. 关键设计模式

| 模式 | 位置 | 作用 |
| --- | --- | --- |
| 模板方法 | `BaseAgent.execute_task` / `_run_llm_step` / `_finalize_step` | 固定主循环，子类覆写完成判定、反思、提示等钩子 |
| 工厂方法 | `Config.create`、`ConsoleFactory.create_console`、`LLMClient.__init__` | 根据配置/类型创建具体实现 |
| 注册表 | `tools_registry` | 用字符串名称把配置中的工具名映射到类 |
| 策略 | `BaseLLMClient` 子类、`CLIConsole` 子类 | 运行时替换推理后端与展示方式 |
| 适配器 | `MCPTool`、各 LLM Client | 把外部协议/API 适配为统一接口 |
| 代理 | `DockerToolExecutor` | 在不改变 `ToolExecutor` 契约的前提下，把部分工具转发到容器 |
| 装饰器 | `retry_with` | 为 API 调用统一加随机退避重试 |
| 抽象工厂 | `ProviderConfig` + `OpenAICompatibleClient` | 复用 OpenAI 兼容协议，仅替换客户端创建与请求头 |

## 8. 横切关注点

| 关注点 | 接入点 | 行为 |
| --- | --- | --- |
| 控制台展示 | `BaseAgent._update_cli_console` | 每次状态变化通知 `CLIConsole.update_status` |
| 轨迹记录 | `BaseAgent._record_handler`、各 LLM Client | LLM 交互与 Agent 步骤分别落盘 |
| Lakeview | `CLIConsole.set_lakeview` | 步骤完成后异步生成摘要面板 |
| Docker | `BaseAgent.__init__` | 有 `docker_config` 时创建 `DockerManager` 与 `DockerToolExecutor` |
| MCP | `TraeAgent.initialise_mcp` | 启动时发现外部工具并追加到 `_tools` |
| CKG | `BaseAgent.__init__` | 初始化时清理过期 CKG 数据库；工具按需构建 |

## 9. 扩展点总览

| 想扩展 | 需要改动 | 详见 |
| --- | --- | --- |
| 新增工具 | 继承 `Tool`，注册到 `tools_registry`，在配置 `tools` 中加入名称 | [03-tools.md](./03-tools.md) |
| 新增模型供应商 | 实现 `BaseLLMClient` 或复用 `OpenAICompatibleClient`，在 `LLMProvider` 与 `LLMClient` 中分派 | [04-llm-clients.md](./04-llm-clients.md) |
| 新增 Agent 类型 | 继承 `BaseAgent`，在 `AgentType` 与 `Agent` 中接入 | [02-agent-core.md](./02-agent-core.md) |
| 新增控制台 | 继承 `CLIConsole`，在 `ConsoleFactory` 注册 | [06-console-lakeview-trajectory.md](./06-console-lakeview-trajectory.md) |
| 新增基准 | 在 `BENCHMARK_CONFIG` 增加 `BenchmarkConfig` | [08-evaluation.md](./08-evaluation.md) |
| 接入 MCP Server | 配置 `mcp_servers` 与 `allow_mcp_servers` | [07-docker-ckg.md](./07-docker-ckg.md) |

## 10. 架构层面的注意点

1. **同步 LLM + 异步工具**：`LLMClient.chat()` 是同步方法，在 `_run_llm_step` 中直接调用。若用于高并发服务，需要改为线程池或异步客户端。
2. **全局工作目录**：非 Docker 模式下 CLI 会 `os.chdir(working_dir)`，`TraeAgent.get_git_diff()` 也会临时切换目录。多任务并发时需隔离进程或使用 Docker 模式。
3. **完成判定依赖工具名**：`TraeAgent.llm_indicates_task_completed()` 只检查是否存在 `task_done` 工具调用，不解析自然语言。
4. **反思逻辑被关闭**：`TraeAgent.reflect_on_result()` 返回 `None`，因此默认不会自动追加失败反思；`BaseAgent` 的默认实现仍对子类可用。
5. **MCP 仅实现 stdio**：HTTP、WebSocket 配置会抛 `NotImplementedError`。
6. **Docker 并行退化**：`DockerToolExecutor.parallel_tool_call()` 内部按串行执行。

# 04 LLM 客户端层

对应目录：`trae_agent/utils/llm_clients/`

## 1. 设计目标

LLM 客户端层把七种模型供应商统一成一套接口，使 Agent 主循环不需要关心：

- 厂商 SDK 差异；
- 消息格式差异；
- 工具调用 Schema 差异；
- Token 用量字段差异；
- 特殊模型参数（如 `o3` 不支持 temperature、Azure 使用 `max_completion_tokens`）。

统一入口是 `LLMClient`，统一数据模型是 `LLMMessage` / `LLMResponse` / `LLMUsage` / `ToolCall` / `ToolResult`。

## 2. 目录与类图

```mermaid
classDiagram
    class LLMClient {
        +LLMProvider provider
        +ModelConfig model_config
        +BaseLLMClient client
        +chat(messages, model_config, tools, reuse_history)
        +set_chat_history(messages)
        +set_trajectory_recorder(recorder)
        +supports_tool_calling(model_config)
    }

    class BaseLLMClient {
        <<abstract>>
        +str api_key
        +str base_url
        +str api_version
        +TrajectoryRecorder trajectory_recorder
        +set_chat_history(messages)
        +chat(messages, model_config, tools, reuse_history)
        +supports_tool_calling(model_config)
    }

    class OpenAIClient
    class AnthropicClient
    class GoogleClient
    class OllamaClient
    class OpenAICompatibleClient {
        +ProviderConfig provider_config
        +parse_messages(messages)
    }
    class AzureClient
    class DoubaoClient
    class OpenRouterClient
    class ProviderConfig {
        <<abstract>>
        +create_client()
        +get_service_name()
        +get_provider_name()
        +get_extra_headers()
        +supports_tool_calling()
    }

    LLMClient --> BaseLLMClient
    BaseLLMClient <|-- OpenAIClient
    BaseLLMClient <|-- AnthropicClient
    BaseLLMClient <|-- GoogleClient
    BaseLLMClient <|-- OllamaClient
    BaseLLMClient <|-- OpenAICompatibleClient
    OpenAICompatibleClient <|-- AzureClient
    OpenAICompatibleClient <|-- DoubaoClient
    OpenAICompatibleClient <|-- OpenRouterClient
    OpenAICompatibleClient --> ProviderConfig
```

## 3. 统一入口 `LLMClient`

源码：[llm_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/llm_client.py)

### 3.1 Provider 枚举

```python
class LLMProvider(Enum):
    OPENAI = "openai"
    ANTHROPIC = "anthropic"
    AZURE = "azure"
    OLLAMA = "ollama"
    OPENROUTER = "openrouter"
    DOUBAO = "doubao"
    GOOGLE = "google"
```

### 3.2 分派逻辑

`LLMClient.__init__(model_config)`：

1. 从 `model_config.model_provider.provider` 构造 `LLMProvider`；
2. `match` 到具体客户端；
3. 延迟导入具体模块，避免无关键依赖时导入失败。

| Provider | 具体客户端 | 底层 API |
| --- | --- | --- |
| `openai` | `OpenAIClient` | OpenAI Responses API |
| `anthropic` | `AnthropicClient` | Anthropic Messages API |
| `azure` | `AzureClient` | `openai.AzureOpenAI` + Chat Completions |
| `openrouter` | `OpenRouterClient` | OpenAI 兼容 Chat Completions |
| `doubao` | `DoubaoClient` | OpenAI 兼容 Chat Completions |
| `ollama` | `OllamaClient` | `ollama.chat` |
| `google` | `GoogleClient` | `google-genai` |

### 3.3 公共方法

| 方法 | 说明 |
| --- | --- |
| `chat(messages, model_config, tools=None, reuse_history=True)` | 同步调用模型 |
| `set_chat_history(messages)` | 直接替换底层消息历史 |
| `set_trajectory_recorder(recorder)` | 注入轨迹记录器 |
| `supports_tool_calling(model_config)` | 是否支持工具调用 |

注意：`chat()` 是**同步**方法。`BaseAgent._run_llm_step()` 在 async 函数中直接调用它，因此会阻塞事件循环。

## 4. 统一数据模型

源码：[llm_basics.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/llm_basics.py)

```python
@dataclass
class LLMMessage:
    role: str                      # system / user / assistant
    content: str | None = None
    tool_call: ToolCall | None = None
    tool_result: ToolResult | None = None

@dataclass
class LLMUsage:
    input_tokens: int
    output_tokens: int
    cache_creation_input_tokens: int = 0
    cache_read_input_tokens: int = 0
    reasoning_tokens: int = 0

@dataclass
class LLMResponse:
    content: str
    usage: LLMUsage | None = None
    model: str | None = None
    finish_reason: str | None = None
    tool_calls: list[ToolCall] | None = None
```

`LLMUsage.__add__` 支持逐步骤累加，Agent 用它在 `AgentExecution.total_tokens` 中汇总。

## 5. 抽象基类 `BaseLLMClient`

源码：[base_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/base_client.py)

| 成员 | 说明 |
| --- | --- |
| `api_key` / `base_url` / `api_version` | 从 `ModelProvider` 读取 |
| `trajectory_recorder` | 可选轨迹记录器 |
| `set_trajectory_recorder()` | 注入记录器 |
| `set_chat_history()` | 抽象方法，重置历史 |
| `chat()` | 抽象方法，调用模型 |
| `supports_tool_calling()` | 默认读取 `model_config.supports_tool_calling` |

所有子类都维护自己的 `message_history`，并通过 `reuse_history` 控制是追加还是替换。

## 6. 各 Provider 实现

### 6.1 OpenAIClient（Responses API）

源码：[openai_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/openai_client.py)

特点：

- 使用 `openai.OpenAI(...).responses.create(...)`，不是 Chat Completions。
- 工具 Schema 使用 `FunctionToolParam`，并设置 `strict=True`。
- 输入消息历史类型为 `ResponseInputParam`。
- 输出遍历 `response.output`：
  - `function_call` → `ToolCall`，并追加 `ResponseFunctionToolCallParam` 到历史；
  - `message` → 拼接 `output_text`。
- Token 用量映射：
  - `input_tokens` → `prompt/input`；
  - `output_tokens` → `output`；
  - `input_tokens_details.cached_tokens` → `cache_read_input_tokens`；
  - `output_tokens_details.reasoning_tokens` → `reasoning_tokens`。
- `temperature` 在模型名包含 `o3`、`o4-mini`、`gpt-5` 时不传。
- 工具结果使用 `FunctionCallOutput`，包含 `call_id` 与 `output`。

### 6.2 AnthropicClient

源码：[anthropic_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/anthropic_client.py)

特点：

- 使用 `anthropic.Anthropic(...).messages.create(...)`。
- `system` 消息单独提取到 `system_message`，不进入 `messages`。
- 特殊工具类型：
  - `str_replace_based_edit_tool` → `TextEditor20250429(type="text_editor_20250429")`；
  - `bash` → `ToolBash20250124Param(type="bash_20250124")`；
  - 其他工具 → 普通 `ToolParam`。
- 响应处理：
  - `text` 块累加到 `content`，并追加 assistant 消息；
  - `tool_use` 块转 `ToolCall`，并追加 assistant 消息。
- 工具结果使用 `ToolResultBlockParam`，包含 `tool_use_id`、`is_error`。
- Token 用量包含 `cache_creation_input_tokens` 与 `cache_read_input_tokens`。
- 传入 `temperature`、`top_p`、`top_k`、`max_tokens`。

### 6.3 OpenAICompatibleClient 与 ProviderConfig

源码：[openai_compatible_base.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/openai_compatible_base.py)

这是 Azure、Doubao、OpenRouter 的复用基类，使用 Chat Completions API。

`ProviderConfig` 抽象方法：

| 方法 | 作用 |
| --- | --- |
| `create_client(api_key, base_url, api_version)` | 创建 OpenAI 客户端实例 |
| `get_service_name()` | 重试日志中的服务名 |
| `get_provider_name()` | 轨迹记录中的 provider 名 |
| `get_extra_headers()` | 附加请求头 |
| `supports_tool_calling(model_name)` | 模型能力判断 |

`OpenAICompatibleClient.chat()` 关键逻辑：

1. 解析消息并合并历史；
2. 将 `Tool` 转为 `ChatCompletionToolParam(function=FunctionDefinition(...))`；
3. 获取 Provider 额外请求头；
4. 用 `retry_with` 包装 `_create_response`；
5. 解析 `choice.message.tool_calls` 为 `ToolCall`，`arguments` 做 `json.loads`；
6. 把 assistant 消息（含 tool_calls）写回历史；
7. 记录轨迹；
8. 返回 `LLMResponse`。

Token 参数选择：

```python
if model_config.should_use_max_completion_tokens():
    max_completion_tokens = ...
else:
    max_tokens = ...
```

`should_use_max_completion_tokens()` 仅在 Provider 为 `azure` 且模型名包含 `gpt-5`、`o3`、`o4-mini` 时为真。

`temperature` 同样对 `o3`、`o4-mini`、`gpt-5` 不传。

#### AzureClient

源码：[azure_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/azure_client.py)

- `AzureProvider.create_client()` 要求 `base_url` 非空；
- 使用 `openai.AzureOpenAI(azure_endpoint=base_url, api_version=..., api_key=...)`。

#### DoubaoClient

源码：[doubao_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/doubao_client.py)

- 使用 `openai.OpenAI(base_url=..., api_key=...)`；
- 无额外请求头。

#### OpenRouterClient

源码：[openrouter_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/openrouter_client.py)

- `base_url` 为空时默认 `https://openrouter.ai/api/v1`；
- 支持环境变量：
  - `OPENROUTER_SITE_URL` → `HTTP-Referer`；
  - `OPENROUTER_SITE_NAME` → `X-Title`；
- `supports_tool_calling()` 基于模型名关键词判断（gpt-4、claude-3、gemini、mistral、llama-3 等）。

### 6.4 GoogleClient

源码：[google_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/google_client.py)

特点：

- 使用 `google.genai.Client(api_key=...)`；
- `system` 消息转为 `system_instruction`；
- 历史类型为 `list[types.Content]`；
- 工具 Schema 使用 `types.FunctionDeclaration`；
- 工具调用从 `part.function_call` 解析，`call_id` 用 `uuid.uuid4()` 生成；
- 工具结果必须带 `name`，否则抛 `AttributeError`；
- 结果内容放入 `result_content` 字典，序列化失败时降级为字符串并附带错误；
- `generate_content()` 使用 `GenerateContentConfig`，包含 temperature、top_p、top_k、max_output_tokens、candidate_count、stop_sequences。

### 6.5 OllamaClient

源码：[ollama_client.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/ollama_client.py)

特点：

- 使用 `ollama.chat(messages=..., model=..., tools=...)`；
- `base_url` 为空时默认 `http://localhost:11434/v1`，但实际调用走 Ollama SDK；
- 消息解析兼容 OpenAI Responses 风格；
- `call_id` 与 `id` 都用 `uuid.uuid4()` 生成；
- 不解析 Token 用量（`usage=None`），`finish_reason=None`。

## 7. 重试机制 `retry_with`

源码：[retry_utils.py](https://github.com/bytedance/trae-agent/blob/main/trae_agent/utils/llm_clients/retry_utils.py)

```python
def retry_with(func, provider_name="OpenAI", max_retries=3):
    ...
```

行为：

- 总尝试次数为 `max_retries + 1`；
- 任意异常都会捕获；
- 非最后一次失败时随机休眠 `3~30` 秒；
- 打印 Provider 名称、异常信息与完整 traceback；
- 最后一次仍失败则抛出原异常。

配置来源：`ModelConfig.max_retries`。示例配置通常为 `10`。

注意：

- 这是同步阻塞重试，会阻塞事件循环；
- 对所有异常一视同仁，不区分 4xx/5xx；
- 休眠范围较大，批量评测时可能拉长整体耗时。

## 8. 轨迹记录集成

所有客户端在返回前都会执行类似逻辑：

```python
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="<provider>",
        model=model_config.model,
        tools=tools,
    )
```

记录内容包括：

- 输入消息；
- 响应文本、模型名、finish reason；
- Token 用量；
- 工具调用；
- 当时可用的工具名称列表。

Provider 名称用于轨迹中的 `provider` 字段，通常与 `LLMProvider` 值一致。

## 9. Token 用量映射对照

| 客户端 | input | output | cache | reasoning |
| --- | --- | --- | --- | --- |
| OpenAI Responses | `usage.input_tokens` | `usage.output_tokens` | `input_tokens_details.cached_tokens` | `output_tokens_details.reasoning_tokens` |
| OpenAI 兼容 | `usage.prompt_tokens` | `usage.completion_tokens` | 无 | 无 |
| Anthropic | `usage.input_tokens` | `usage.output_tokens` | `cache_creation_input_tokens` / `cache_read_input_tokens` | 无 |
| Google | `usage_metadata.prompt_token_count` | `candidates_token_count` | `cached_content_token_count` | 无 |
| Ollama | 无 | 无 | 无 | 无 |

## 10. 消息转换要点

| 概念 | OpenAI Responses | OpenAI Chat | Anthropic | Gemini | Ollama |
| --- | --- | --- | --- | --- | --- |
| system | `{"role":"system"}` | SystemMessage | `system` 参数 | `system_instruction` | system 消息 |
| assistant 工具调用 | `function_call` | `tool_calls` | `tool_use` block | `function_call` part | `tool_calls` |
| 工具结果 | `function_call_output` | `tool` 消息 | `tool_result` block | `function_response` part | OpenAI 风格 |
| 历史复用 | `reuse_history` | `reuse_history` | `reuse_history` | `reuse_history` | `reuse_history` |

## 11. 新增 Provider 指南

### 11.1 如果兼容 OpenAI Chat Completions

1. 新建 `xxx_client.py`，实现 `ProviderConfig`：
   - `create_client()` 返回 `openai.OpenAI(...)`；
   - `get_service_name()`；
   - `get_provider_name()`；
   - `get_extra_headers()`；
   - `supports_tool_calling()`。
2. 继承 `OpenAICompatibleClient`，在 `__init__` 中传入 Provider 配置。
3. 在 `LLMProvider` 增加枚举值。
4. 在 `LLMClient.__init__` 的 `match` 中增加分支。
5. 在 `Config` 中通过 `model_providers` 注册名称与 `api_key`/`base_url`。
6. 补充 `tests/utils/` 单测。

### 11.2 如果协议差异较大

直接继承 `BaseLLMClient`，实现：

- `set_chat_history()`
- `chat()`
- 消息解析与工具结果回填
- Token 用量映射
- 轨迹记录调用

## 12. 已知限制

1. `LLMClient` 不支持流式输出，所有响应一次性返回。
2. Chat 调用同步执行，不适合高并发服务端直接复用。
3. `OpenAIClient` 使用 Responses API，与 `OpenAICompatibleClient` 的 Chat Completions 是两套代码路径。
4. Anthropic 对 `str_replace_based_edit_tool` 与 `bash` 使用官方内置工具类型，参数 Schema 由 Anthropic 定义。
5. Google 与 Ollama 的 `call_id` 由本地生成，跨轮次依赖工具结果顺序与名称。
6. 重试策略不区分错误类型，可能对不可重试错误做无意义等待。
7. `AnthropicClient.parse_tool_call()` 在回填工具调用历史时把 `arguments` 用 `json.dumps()` 转成了字符串，而 Anthropic SDK 的 `ToolUseBlockParam.input` 期望对象；多轮工具调用场景需重点验证该路径。

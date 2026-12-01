# 08 评测体系

对应目录：`evaluation/`

## 1. 目标

评测子系统用于在真实软件工程基准上批量运行 Trae Agent，并把生成的补丁交给官方 Harness 判定正确性。支持：

- SWE-bench
- SWE-bench-Live
- Multi-SWE-bench

此外还包含 `patch_selection/`：一个用于在多个候选补丁中选择最优补丁的 Selector Agent。

## 2. 目录结构

```text
evaluation/
├── README.md
├── setup.sh                      # 克隆并安装各 Benchmark Harness
├── run_evaluation.py             # 主评测入口
├── utils.py                      # Benchmark 配置、Docker 工具、Harness 适配
└── patch_selection/
    ├── README.md
    ├── selector.py               # Patch Selector CLI
    ├── analysis.py               # 选择结果统计与可视化
    ├── example/example.jsonl
    └── trae_selector/
        ├── selector_agent.py     # SelectorAgent 主循环
        ├── selector_evaluation.py# 分组、并发、多数投票
        ├── sandbox.py            # 评测容器与持久 Shell
        ├── utils.py              # Patch 清洗、保存、统计
        └── tools/                # 容器内可执行工具与 py312 运行时
```

## 3. 环境准备

```bash
uv sync --extra evaluation
cd evaluation

# 选择并安装 Harness
chmod +x setup.sh
./setup.sh swe_bench
# 或 ./setup.sh swe_bench_live
# 或 ./setup.sh multi_swe_bench
```

`setup.sh` 会：

1. 克隆对应 Harness 仓库；
2. 检出固定 commit，保证可复现；
3. 创建独立 venv；
4. 安装 Harness。

固定 commit：

| Benchmark | Commit |
| --- | --- |
| SWE-bench | `2bf15e1be3c995a0758529bd29848a8987546090` |
| SWE-bench-Live | `cbc2a3ce1d3d0ce588a45ad6730a04623a84a933` |
| Multi-SWE-bench | `9a9bec0f3725e1e5340299192571f3a4c26ea27d` |

## 4. 基准配置

源码：[utils.py](https://github.com/bytedance/trae-agent/blob/main/evaluation/utils.py)

`BenchmarkConfig` 描述一个基准的全部差异点：

| 字段 | 作用 |
| --- | --- |
| `valid_datasets` | 合法数据集列表 |
| `load_dataset` | 数据集加载函数 |
| `image_name` | instance → Docker 镜像名 |
| `problem_statement` | 把 issue 写入实例目录 |
| `working_dir` | 容器内项目目录 |
| `evaluate_harness` | 构造 Harness 命令 |
| `evaluate_harness_before` | 评测前准备（如 Multi-SWE-bench 配置文件） |
| `evaluate_harness_after` | 评测后收集结果 |

### 4.1 SWE-bench

| 项 | 值 |
| --- | --- |
| 数据集 | `SWE-bench`、`SWE-bench_Lite`、`SWE-bench_Verified` |
| 加载 | `datasets.load_dataset("princeton-nlp/<dataset>", split="test")` |
| 镜像 | `swebench/sweb.eval.x86_64.<instance>:latest`，`__` 替换为 `_1776_` |
| 工作目录 | `/testbed/` |
| Harness | `swebench_venv/bin/python -m swebench.harness.run_evaluation` |

### 4.2 SWE-bench-Live

| 项 | 值 |
| --- | --- |
| 数据集 | `SWE-bench-Live/lite`、`/verified`、`/full` |
| 加载 | `SWE-bench-Live/SWE-bench-Live`，split 取最后一段 |
| 镜像 | `starryzhang/sweb.eval.x86_64.<instance>:latest` |
| 工作目录 | `/testbed/` |
| Harness | `swebench_live_venv/bin/python -m swebench.harness.run_evaluation` |

### 4.3 Multi-SWE-bench

| 项 | 值 |
| --- | --- |
| 数据集 | `Multi-SWE-bench-flash`、`Multi-SWE-bench_mini` |
| 加载 | 本地 JSONL 文件 |
| 镜像 | `mswebench/<instance>`，特殊替换后转 `:pr-<number>` |
| 工作目录 | 根据实例 ID 推导 |
| Harness | `multi_swebench_venv/bin/python -m multi_swe_bench.harness.run_evaluation` |

Multi-SWE-bench 评测前会生成 `evaluate_config.json`，并把 `predictions.json` 转为 `predictions.jsonl`。

## 5. 主流程 `BenchmarkEvaluation`

源码：[run_evaluation.py](https://github.com/bytedance/trae-agent/blob/main/evaluation/run_evaluation.py)

### 5.1 构造

`BenchmarkEvaluation.__init__`：

1. 校验 `benchmark` 与 `dataset`；
2. 加载数据集；
3. 连接 Docker；
4. 确定实例列表；
5. 读取 `docker_env_config`；
6. 复制 `trae_config.yaml` 到工作目录；
7. 创建结果目录 `results/<benchmark>_<dataset>_<run_id>/`；
8. 调用 `pull_images()`。

### 5.2 镜像管理

`_image_name(instance_id)`：按 Benchmark 规则生成镜像名。

`_check_images()`：

- 遍历数据集；
- `docker_client.images.get(image_name)` 判断是否存在；
- 记录到 `image_status`。

`pull_images()`：

- 统计缺失镜像；
- 逐个 `images.pull()`；
- 若基础镜像 `ubuntu:22.04` 缺失也会拉取。

### 5.3 构建 Trae Agent 产物

`prepare_trae_agent()`：

1. 检查 `trae-agent.tar`、`uv.tar`、`uv_shared.tar` 是否都已存在；
2. 若存在则跳过；
3. 启动 `ubuntu:22.04` 容器；
4. 挂载：
   - 工作目录 → `/trae-workspace`
   - 仓库根目录 → `/trae-src`（只读）
5. 安装 `curl` 与 `uv`；
6. 复制 `trae_agent`、`pyproject.toml`、`uv.lock` 等；
7. `uv sync` 安装依赖；
8. 用 `get_archive()` 导出：
   - `/trae-workspace/trae-agent` → `trae-agent.tar`
   - `/root/.local/bin/uv` → `uv.tar`
   - `/root/.local/share/uv` → `uv_shared.tar`

产物会被所有实例容器复用，避免重复安装。

### 5.4 准备实例容器

`prepare_experiment_container(instance)`：

1. 根据实例 ID 获取镜像；
2. 创建结果目录 `results/<task_id>/<instance_id>/`；
3. 写入 `problem_statement.txt`；
4. 启动容器，挂载实例目录到 `/instance-data`；
5. 工作目录 `/trae-workspace`；
6. 注入 `docker_env_config["experiment_env"]`；
7. 把构建产物与 `trae_config.yaml` 通过 `put_archive` 放入容器；
8. 解压 `trae-agent.tar`、`uv.tar`、`uv_shared.tar`。

### 5.5 单实例执行

`run_one_instance(instance_id)`：

1. 找到实例；
2. 计算容器内工作目录；
3. 定义容器内路径：
   - 问题描述 `/instance-data/problem_statement.txt`
   - 补丁 `/instance-data/<instance_id>.patch`
   - 轨迹 `/instance-data/<instance_id>.json`
4. 准备容器；
5. 执行：

```bash
source trae-agent/.venv/bin/activate && \
trae-cli run --file /instance-data/problem_statement.txt \
  --working-dir="<working_dir>" \
  --config-file trae_config.yaml --must-patch \
  --patch-path /instance-data/<instance_id>.patch \
  --trajectory-file /instance-data/<instance_id>.json
```

6. 停止并删除容器。

关键点：使用 `--must-patch`，因此补丁为空时 Agent 不会结束；补丁与轨迹直接写入挂载目录，宿主机可即时获取。

### 5.6 批量执行

`run_all()`：

- 使用 `ThreadPoolExecutor(max_workers)`；
- 每个实例一个 future；
- 异常只打印，不中断其他实例。

### 5.7 收集预测

`get_all_preds(instance_ids)`：

- 遍历实例；
- 读取 `<instance_id>.patch`；
- 组装：

```json
{
  "instance_id": "...",
  "model_name_or_path": "trae-agent",
  "model_patch": "..."
}
```

- 写入 `predictions.json`。

### 5.8 调用 Harness

`run_eval()`：

1. 调用 `evaluate_harness_before()`（Multi-SWE-bench 需要）；
2. 构造 Harness 命令；
3. 在 Harness 目录下 `subprocess.run()`；
4. 打印 stdout/stderr；
5. 调用 `evaluate_harness_after()` 收集 `results.json` 等结果。

### 5.9 运行模式

`main()` 提供三种模式：

| 模式 | 行为 |
| --- | --- |
| `expr` | 只生成补丁（`run_one_instance` / `run_all`） |
| `eval` | 只评测已有补丁（`get_all_preds` + `run_eval`） |
| `e2e` | 先生成再评测（默认） |

命令行参数：

```bash
python run_evaluation.py \
  --benchmark SWE-bench \
  --dataset SWE-bench_Verified \
  --working-dir ./trae-workspace \
  --config-file trae_config.yaml \
  --run-id experiment-1 \
  --benchmark-harness-path ./SWE-bench \
  --docker-env-config ./docker_env_config.json \
  --mode e2e \
  --max_workers 4 \
  --instance_ids astropy__astropy-13453
```

### 5.10 产物布局

```text
results/<benchmark>_<dataset>_<run_id>/
├── predictions.json
├── results.json
└── <instance_id>/
    ├── problem_statement.txt
    ├── <instance_id>.patch
    ├── <instance_id>.json       # 轨迹
    └── ...

trae-workspace/
├── trae_config.yaml
├── trae-agent.tar
├── uv.tar
└── uv_shared.tar
```

## 6. Patch Selector Agent

### 6.1 目标

给定同一 Issue 的多个候选补丁，让一个 Agent 阅读代码库、分析候选、选择最可能正确的补丁。它是“集成推理（ensemble reasoning）”思路的实现：生成多个候选，再由选择器收敛。

### 6.2 输入格式

`candidate_path` 为 JSONL，每行：

```json
{
  "instance_id": "django__django-14017",
  "issue": "Issue description...",
  "patches": ["patch diff 1", "patch diff 2"],
  "success_id": [1, 0],
  "regressions": [[], ["test_name"]]
}
```

- `success_id`：1 表示该补丁正确，0 表示错误；用于评测选择器准确率。
- `regressions`：可选，回归测试名称。

### 6.3 运行方式

```bash
python3 evaluation/patch_selection/selector.py \
  --instances_path path/to/swebench-verified.json \
  --candidate_path path/to/patch_candidates.jsonl \
  --result_path path/to/save/results \
  --num_candidate 10 \
  --max_workers 10 \
  --group_size 10 \
  --max_retry 20 \
  --max_turn 200 \
  --config_file trae_config.yaml \
  --model_name MODEL_NAME_IN_CONFIG_FILE \
  --majority_voting
```

参数说明：

| 参数 | 说明 |
| --- | --- |
| `--num_candidate` | 每个实例候选数 |
| `--group_size` | 每组候选数；候选多时分组选择 |
| `--max_workers` | 并发实例数 |
| `--max_retry` | LLM 响应重试次数 |
| `--max_turn` | Selector Agent 最大轮数 |
| `--majority_voting` | 组内多次选择，取频率最高者 |
| `--model_name` | 配置文件中的模型名 |

### 6.4 SelectorAgent

源码：[selector_agent.py](https://github.com/bytedance/trae-agent/blob/main/evaluation/patch_selection/trae_selector/selector_agent.py)

构造：

- 注入 `ModelConfig`、`Sandbox`、项目路径、Issue、候选列表、最大轮数；
- 使用 `bash` 与 `str_replace_based_edit_tool` 两个工具；
- 创建独立 `LLMClient` 与 `TrajectoryRecorder`；
- 系统提示要求模型：

  1. 理解 Issue 与代码库；
  2. 分析每个候选补丁；
  3. 可选地写测试验证；
  4. 选择最佳补丁；
  5. 按固定格式输出：

```text
### Status: succeed
### Result: Patch-x
### Analysis: ...
```

主循环 `run()`：

1. 最多 `max_turn` 轮；
2. 调用 `llm_client.chat()`；
3. 记录轨迹；
4. 用正则解析 `Status` 与 `Result`；
5. 若成功解析到合法 `Patch-x`，返回对应候选；
6. 否则把工具调用交给 `parse_tool_response()`，在沙箱中执行；
7. 超时或失败会重建 Shell；
8. 结束后 `git reset --hard HEAD`、关闭会话、finalize 轨迹。

### 6.5 分组与多数投票

源码：[selector_evaluation.py](https://github.com/bytedance/trae-agent/blob/main/evaluation/patch_selection/trae_selector/selector_evaluation.py)

- `run_instance()` 把候选按 `group_size` 分组；
- 每个组调用 `run_instance_by_group()`；
- 若组内全部正确或全部错误，直接跳过 LLM 选择，保存第一个补丁与统计；
- 已处理的组通过统计文件存在性判断，支持断点续跑；
- `--majority_voting` 时，每组多次选择并取最高频结果；
- `run_all()` 使用 `ProcessPoolExecutor` 并发处理实例。

### 6.6 Sandbox

源码：[sandbox.py](https://github.com/bytedance/trae-agent/blob/main/evaluation/patch_selection/trae_selector/sandbox.py)

- 基于 Benchmark 实例镜像启动容器；
- 挂载 `/tmp`；
- 把 `tools_path` 复制到容器 `/home/swe-bench/`；
- `git checkout <base_commit>`；
- 使用 `pexpect` 启动持久 Bash；
- `Session.execute()` 在容器内执行命令并返回输出；
- 结束时停止容器。

工具目录需要包含 Py312 运行时（README 要求从 Google Drive 下载并解压到 `trae_selector/tools/py312`）。

### 6.7 结果目录

```text
<result_path>/
├── log/group_<id>/<instance_id>_voting_<n>_trail_<m>.json
├── output/group_<id>/<instance_id>.log
├── patch/group_<id>/<instance_id>_<n>.patch
└── statistics/group_<id>/<instance_id>.json
```

- `log`：LLM 交互历史；
- `output`：原始 stdout/stderr；
- `patch`：选中的补丁；
- `statistics`：选择是否正确。

### 6.8 分析

`analysis.py` 可读取统计目录，输出选择准确率等中间结果：

```bash
python3 analysis.py --output_path path/to/results
```

## 7. 注意事项

1. 评测依赖 Docker，且每个实例镜像可能数 GB，需预留磁盘。
2. `prepare_trae_agent()` 的构建产物可复用，但配置变更后需要重新生成。
3. SWE-bench 验收只关心 `model_patch`，因此 `--must-patch` 与测试补丁过滤非常关键。
4. `run_all()` 使用线程并发，每个线程内部再操作 Docker；资源占用较高。
5. Selector 的 `success_id` 仅用于评测选择准确率，不参与选择逻辑。
6. Selector 需要在容器内执行工具，必须准备 `py312` 运行时与工具脚本。
7. 评测脚本中的路径、数据集名称与 Harness 版本强耦合，升级 Harness 时需同步调整。
8. `run_evaluation.py` 内部使用相对导入 `from .utils import ...`，应以包模块方式运行（例如 `python -m evaluation.run_evaluation`）或在包上下文中调用；直接 `python run_evaluation.py` 可能因缺少包上下文而失败。
9. 当未显式传入 `--instance_ids` 时，`BenchmarkEvaluation.__init__` 只给局部变量 `instance_ids` 赋值，未设置 `self.instance_ids`，而 `pull_images()` 会读取该属性，存在 `AttributeError` 风险。建议显式传入实例列表，或修复初始化逻辑。
10. `BenchmarkEvaluation.run_all()` 始终遍历完整数据集，不受 `--instance_ids` 限制；只跑部分实例时使用 `main()` 中的显式分支。

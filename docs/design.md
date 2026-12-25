# Agent 设计草案

> 状态：设计草案，尚无实现代码。

## 1. 目标

面向 InfiniLM 这类 C++ / CUDA 与 Python 混合的仓库，构建能自主完成「理解仓库 → 定位相关代码 → 制定修改方案 → 改码 → 跑测试 → 按反馈迭代修复」的 Coding Agent，并通过组委会规定的统一接口自动运行。

## 2. 运行接口

严格遵循赛题一规定的三份脚本：

- `install.sh`：安装 InfiniLM 与 Agent 依赖（`pip install '.[server]'` 等），不依赖个人账户路径。
- `start_model.sh`：启动 InfiniLM 推理服务，加载指定模型。必须显式设置 `--tool-call-parser`（默认 `none` 会拒绝声明 tools 的请求），模型路径、设备与端口通过配置项传入。
- `run_agent.sh`：

```
./run_agent.sh --repo-path /workspace/repo --task-file /workspace/task.md --output-dir /workspace/output
```

任务结束后自动退出，退出码反映执行状态；`--output-dir` 生成 `agent.log`。

## 3. 模型调用层

复用 InfiniLM 已有的 OpenAI 兼容 tool-calling 协议层，Agent 侧只实现执行与编排：

- 函数定义放请求顶层 `tools` 数组。
- 收到 `tool_calls` 后校验 `finish_reason` 必须为 `tool_calls`，截断与错误不算成功。
- 每个调用执行后追加一条带匹配 `tool_call_id` 的 `role: "tool"` 消息；ID 缺失或重复会被服务端拒绝。
- 开启 `stream_options.include_usage` 取最终 usage，用于 Token 计量，不自行按 chunk 计数。
- 工具参数在本地再做一次 Schema 校验，避免把非法调用写进历史。

## 4. 工具集

原子化、可组合、副作用可控：

- 只读类：读文件（带行号范围）、列目录、按内容检索、按符号检索、读 git 历史与 diff。
- 写入类：应用补丁（unified diff，先 `git apply --check` 再落盘）、新建文件、删除文件。
- 执行类：运行指定命令（构建、测试、格式化），带超时与输出截断。
- 仓库状态类：`git status` / `git diff` 用于确认改动范围，失败时回滚。

## 5. 仓库理解与检索

- 先建立仓库地图：目录树、语言分布、构建入口（`xmake.lua`、CMake）、测试入口（`test/` 下各子目录）。
- 建立符号索引：按 `class` / `struct` / `function` / 宏 抽取定义与引用位置，用于跨文件定位。
- 检索结果按相关度裁剪后再进上下文，控制 Token 开销；C++ 侧体量最大（`csrc` 327 文件、37,620 行），需优先按符号而非全文检索。

## 6. 代码修改与测试迭代闭环

1. 读任务描述，定位相关文件与接口。
2. 生成修改方案（涉及文件、预期影响、验证方式）。
3. 以 unified diff 改码，先 `git apply --check`，通过后落盘。
4. 跑格式化与静态检查：`python scripts/format.py --check`（clang-format / black），必要时本地跑 ruff。
5. 跑相关测试：`test/service`、`test/scripts` 可在无 GPU 环境跑；`test/runtime` 依赖已安装的 native 扩展；`test/native` 与 `test/bench` 需要构建产物与硬件。
6. 解析失败输出，定位到文件与行号，迭代修复；连续失败或改动扩大时回滚到上一可用状态。
7. 收尾：确认 `git diff` 只包含必要改动，输出最终结果。

改码需遵守仓库约束：改动最小化、注释与错误信息用英文、C++ 遵循 Google 风格与默认 `.clang-format`、Python 遵循 PEP 8 / PEP 257、格式化走 `scripts/format.py`。

## 7. 日志与可复核性

`agent.log` 记录：每次模型调用（含 usage）、每次工具执行（参数、结果摘要、耗时）、每次代码修改（补丁内容与哈希）、每次测试验证（命令、退出码、关键输出）、异常与回滚。

自检判据：

- 每一行改动都能追到一次工具调用。
- 保留的改动之前有失败的尝试记录。
- 回滚是真实回滚（工作区状态与记录一致）。
- 日志中的数字可被第三方重算。
- 只读区域未被修改。

## 8. Token 与资源开销

评分含推理资源开销，因此：

- 检索结果裁剪后再入上下文，避免整文件读取。
- 工具输出截断并保留摘要，错误信息只取关键行。
- 每轮设置 Token 预算上限，超出时先收敛范围再继续。
- 计量以服务端 usage 为准，不自行估算。

## 9. 待确认事项

- 组委会指定模型（名称、精度、权重来源）与对应的 tool-call parser。
- 评测环境是否预置 `INFINI_ROOT`、submodule 与厂商 SDK，是否提供基础镜像。
- `agent.log` 的格式粒度与退出码取值约定。
- Token 开销统计口径（是否含重试与失败轮次）。
- 评测任务的时间与资源限制。

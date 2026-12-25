# 赛题一调研结论

调研对象：InfiniLM 仓库（`InfiniTensor/InfiniLM`）与 Agent 赛道赛题一文档（2026-12-21 版）。以下结论均可在公开仓库中复核。

## 1. 模型服务接口

- 服务实现：`python/infinilm/server/inference_server.py`（796 行，FastAPI + uvicorn）。
- 路由：`POST /chat/completions` 与 `POST /v1/chat/completions`（OpenAI 兼容）、`GET /health`、`GET /v1/models` 与 `GET /models`。
- 默认监听 `0.0.0.0:8000`，`host` / `port` 可配置。
- 依赖：`pip install '.[server]'`，即 `fastapi`、`uvicorn`、`jsonschema>=4.18`。
- **`tool_call_parser` 默认值为 `none`，该状态下服务会拒绝声明 tools 的请求。** 因此 `start_model.sh` 必须显式指定 parser，并按 checkpoint 的实际 chat template 选择，不能只看模型架构。
- 可选 parser 共 8 种：`qwen3_coder`、`hermes`、`llama3_json`、`mistral`、`minicpm5`、`glm5`、`deepseek_v4`、`kimi_k3`。

## 2. 工具调用协议

来源：`docs/tool-calling.md` 与 `python/infinilm/server/agent_protocol.py`（328 行）、`python/infinilm/server/tool_parsers/`。

- 函数定义放在请求顶层 `tools` 数组，由 chat template 渲染，不追加到 user 消息。
- 响应为 OpenAI 风格 `tool_calls`：稳定 ID、function name、JSON 编码的 `arguments` 字符串。
- 续接对话须追加 assistant 消息，并为每个调用追加一条 `role: "tool"` 消息，带匹配的 `tool_call_id`；缺失、重复或无关的 ID 会在生成前被拒绝。
- 正常完成时 `finish_reason` 为 `tool_calls`；输出预算耗尽保留 `length`，截断与错误不会变成成功的工具完成。
- 参数按 JSON Schema 校验；畸形调用返回 HTTP 502（普通响应）或错误事件（已打开的 SSE）。`strict: true` 与非本地 JSON Schema 引用被拒绝。
- `tool_choice` 支持 `auto`、`none`、`required` 与具名函数；`parallel_tool_calls: false` 拒绝多个调用。
- `stream_options.include_usage` 可请求最终 usage chunk，用于统计 Token 开销。文档注明基准客户端的输出计数是 content chunk 而非经 tokenizer 校验的 token 数，因此计量应使用 usage。
- **服务进程不执行工具。** 文档明确 Agent 执行、会话、记忆与编排属于 agent 框架或独立集成包，不属于模型处理器或推理引擎，因此执行层必须自行实现。

## 3. 仓库规模与结构

| 目录 | 文件数 | 行数 | 说明 |
|---|---|---|---|
| `csrc/` | 327 | 37,620 | C++ / CUDA（186 个 `.hpp`、130 个 `.cpp`、15 个 `.cc`） |
| `python/` | 82 | 17,383 | Python（98 个 `.py`） |
| `test/` | 22 | 5,468 | 见下 |
| `examples/` | 5 | 1,669 | — |
| `docs/` | 1 | 165 | `tool-calling.md` |

C++ 与 Python 混合，且 C++ 侧体量最大，代码定位与上下文控制是主要难点。

测试分布：`test/service/`（`test_agent_protocol.py` 1345 行、`test_processor_contracts.py`、`request.py`、`fixtures/native_tool_calls.json`）、`test/runtime/`（3 个 Python 用例）、`test/scripts/`（1 个）、`test/native/`（5 个 C++ 用例）、`test/bench/`（9 个 Python 文件）。

## 4. 改码约束

- `CONTRIBUTING.md` 开头即提示「Please review these details before committing, especially for AI-generated code.」
- 通用：改动最小化；文件以换行结尾；注释与错误信息使用英文；标识符在注释与错误信息中用反引号。
- C++：遵循 Google C++ Style Guide，使用默认 `.clang-format`；初始化列表顺序须与成员声明顺序一致。
- Python：遵循 PEP 8，docstring 遵循 PEP 257。
- 格式化统一走 `scripts/format.py`：C / C++ / CUDA（`.h` `.hh` `.hpp` `.c` `.cc` `.cpp` `.cxx` `.cu` `.cuh` `.mlu` `.cl`）用 `clang-format -style=file`，Python 用 `black`，支持 `--check`。
- 提交信息遵循 Conventional Commits；分支名格式 `<type>/xxx-yyyy-zzzz`。

## 5. CI 覆盖范围

PR 触发的检查：

- `host-checks`：`python -m unittest discover -s test/scripts -p "test_base_config_device_detection.py"` 与 `python -m pytest test/service/test_agent_protocol.py test/service/test_processor_contracts.py`。
- `check-format`：`python3 scripts/format.py --ref origin/<base> --check`。
- `ruff`：针对 `scripts/format.py`，ruff 0.15.20，规则集 `E4`、`E7`、`E9`、`F`、`I`。

**PR 门禁不覆盖 `test/runtime`、`test/native`、`test/bench`**，Agent 的自测需要自行组织，不能依赖 CI 发现回归。

## 6. 构建前提

- `xmake.lua:19-21`：必须设置环境变量 `INFINI_ROOT` 指向已安装的 InfiniCore 前缀，否则直接 `raise`。注释说明 Core 负责 SDK 构建，LM 只消费已安装的前缀。
- 可选环境变量：`PYBIND11_INCLUDE`、`PYTHON_INCLUDE_DIR`（显式头文件模式）、`CUDA_HOME` / `CUDA_PATH`、`NEUWARE_HOME`、`ASCEND_HOME_PATH`、`MUSA_ROOT`、`TORCH_LIB`。
- `third_party/InfiniCore` 为 submodule。

本机实测：submodule 为空目录，`import infinilm` 缺少 native 扩展，`pytest test/runtime --collect-only` 报 3 个错误。因此未构建、未部署、未运行任何推理。

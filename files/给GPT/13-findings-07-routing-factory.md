# findings-07 · Routing / Factory（`codeark/models/routing.py`、`codeark/models/factory.py`）

仓库：`D:\desk-top\NVIDIA DGX Spark黑客松\arcanum-spark`，HEAD `a96626a`，`git status --short` 为空。
本次严格只读，未修改/创建/删除仓库内任何文件，未运行仓库代码；仅写入本报告。

## 1. 文件清单

| 文件 | 总行数 | 实际读取范围 |
|---|---:|---|
| `codeark/models/routing.py` | 188（Read 显示；`wc -l`=187，末行无换行符） | 1–188（一次读全） |
| `codeark/models/factory.py` | 941（Read 显示；`wc -l`=940，末行无换行符） | 1–320、320–649、650–941（分段重叠，覆盖最后一行） |

辅助只读确认的文件/范围（仅用于查使用点，不改动）：`codeark/models/__init__.py`（1–22）、`codeark/agents/scout_agent.py`（1–60、180–296）、`codeark/agents/verify_agent.py`（1–50、140–211、650–834、850–1022）、`codeark/agents/deepen_agent.py`（1–55、190–432）、`codeark/agents/arbiter_agent.py`（1–60、140–219）、`codeark/graph/pipeline.py`（1–60、140–189、240–419、470–495）。

## 2. 一句话结论

- `codeark/models/routing.py`：**核心可保真搬迁**。全文件只用 Python 标准库（`math`/`dataclasses`/`typing`/`urllib.parse`/`re`），无网络、无文件 I/O、无子进程、无环境变量；`EndpointConfig`/`StageModels`/`StageTuning` 是纯校验 dataclass，`redact_error` 是纯函数，可原样迁到目标仓 `redact.py`（`EndpointConfig` 的 `api_key` 语义需适配层持有，不进分析核心）。
- `codeark/models/factory.py`：**整体不搬迁（BRIEF R2 §7.4）**。它把 strands 模型构造、多 provider 路由、环境变量/密钥文件凭据读取、本地 llama-server 拓扑、llama.cpp 补丁耦合在一起；P2 需要由同步端口适配层承接模型选择与参数映射，并直接丢弃本地部署、XML/Responses 协议、密钥文件、legacy `make_model` 与并发错峰。

## 3. 必须确认的事实

### 3.1 模型是如何构造的

#### 3.1.1 使用的 strands 类与第三方包装

<!--cite file="codeark/models/factory.py" line="17" -->
```python
import logging
import os
from enum import Enum
from pathlib import Path
from strands.models import OpenAIModel, OpenAIResponsesModel

from ..report_lang import is_en
from .local_step import LocalStepModel
from .routing import EndpointConfig, StageModels, StageTuning
from .xml_model import XMLToolCallModel
```

- 事实：`factory.py` 依赖 `strands.models.OpenAIModel`、`OpenAIResponsesModel`（第 21 行），并引入本地包装 `LocalStepModel`（第 24 行）与 `XMLToolCallModel`（第 26 行）；另依赖 `report_lang.is_en`（第 23 行）。
- P2 改写方式：`factory.py` 不搬迁；模型构造整体由适配层实现，分析核心只调用 `ModelGatewayPort.complete()`。`redact_error` 之外的符号无需在核心保留。
- 原语义可否保留：不能（P2 零第三方依赖，禁止 strands/openai）。
- 不确定项：`LocalStepModel`、`XMLToolCallModel` 的实现未在本任务读取；其联网/流式细节见第 8 节。

<!--cite file="codeark/models/factory.py" line="402" -->
```python
def make_openai_compatible_model(
    model_id: str | None = None,
    base_url: str | None = None,
    api_key: str | None = None,
    timeout: float | None = None,
    *,
    endpoint: EndpointConfig | None = None,
    api_style: str = "chat_completions",
    tool_format: str = "standard_json",
    structured_output_support: str = "json_schema",
    reasoning_effort: str = "default",
) -> OpenAIModel:
```

- 事实：现代构造入口是 `make_openai_compatible_model(...) -> OpenAIModel`，接受单独参数或 `EndpointConfig`，默认 `api_style="chat_completions"`、`tool_format="standard_json"`、`structured_output_support="json_schema"`、`reasoning_effort="default"`。
- P2 改写方式：参数名与取值可作为适配层 `ConfigSnapshot`/请求映射的设计参考，但返回类型不能是 `OpenAIModel`；核心侧应发通用的模型调用请求。
- 原语义可否保留：部分不能（参数语义可映射，协议实现需重写）。
- 不确定项：P2 端口是否支持上述全部参数见第 8 节。

<!--cite file="codeark/models/factory.py" line="414" -->
```python
    """Construct a configured Chat Completions or Responses model.

    Construction performs no network request. XML-like tool formats use a
    non-streaming wrapper so the complete payload can be normalized before
    Strands formats tool events.
    """
```

- 事实：docstring 声明“构造不发起网络请求”；XML 风格工具格式使用 non-streaming wrapper。文件内没有 `streaming` 参数（`grep "stream"` 仅命中第 417 行注释），也没有任何 `async`/`await`。
- P2 改写方式：P2 端口本身是同步单次、无流式，与“构造不联网、无流式”方向一致；不需要保留 strands 的 wrapper。
- 原语义可否保留：部分不能（“无流式”可保留；wrapper 与 SDK 事件格式化不可保留）。
- 不确定项：`OpenAIModel`/`OpenAIResponsesModel` 构造内部是否严格不联网未在 strands 源码中复核，仅据本文件 docstring。

<!--cite file="codeark/models/factory.py" line="457" -->
```python
    params = _reasoning_params(endpoint)
    if endpoint.api_style == "chat_completions" and endpoint.max_tokens is not None:
        params["max_tokens"] = int(endpoint.max_tokens)
    if endpoint.api_style == "chat_completions" and endpoint.temperature is not None:
        params["temperature"] = float(endpoint.temperature)
    client_args = {
        "base_url": endpoint.base_url,
        "api_key": endpoint.api_key,
        "timeout": endpoint.timeout,
    }
```

- 事实：`params` 只合并 `reasoning`/`reasoning_effort`、`max_tokens`、`temperature`；且 `max_tokens`/`temperature` 仅在 `api_style == "chat_completions"` 时合并（`responses` 不传）。`client_args` 携带 `base_url`、`api_key`、`timeout`。
- P2 改写方式：`client_args` 的端点与密钥只能存在于适配层；`params` 中的 `max_tokens`/`temperature`/`reasoning_effort` 如 P2 端口支持则由请求对象携带，不支持则丢弃或写入适配层配置。
- 原语义可否保留：部分不能（参数映射需按 P2 端口 schema 重写）。
- 不确定项：P2 的 `ModelCallRequest` 是否含 `max_tokens`/`temperature`/`reasoning_effort`/`timeout`。

<!--cite file="codeark/models/factory.py" line="467" -->
```python
    if endpoint.api_style == "responses":
        return OpenAIResponsesModel(
            model_id=endpoint.model_id,
            params=params,
            client_args=client_args,
        )
    if endpoint.tool_format not in {"", "standard_json", "json"}:
        return XMLToolCallModel(
            model_id=endpoint.model_id,
            params=params,
            client_args=client_args,
            tool_format=endpoint.tool_format,
        )
```

- 事实：`api_style="responses"` 构造 `OpenAIResponsesModel(model_id, params, client_args)`；`tool_format` 不在 `{"", "standard_json", "json"}` 时构造 `XMLToolCallModel(model_id, params, client_args, tool_format=...)`。
- P2 改写方式：P2 只有同步单端口，没有 Responses/XML 协议分支；适配层可把逻辑模型名映射到后端，但不需要这两个分支，直接丢弃。
- 原语义可否保留：不能（协议与包装类无法在零依赖端口保真）。
- 不确定项：目标端口是否需要区分 responses/chat 两种上游协议（若适配层保留则需配置）。

<!--cite file="codeark/models/factory.py" line="480" -->
```python
    return OpenAIModel(
        model_id=endpoint.model_id,
        params=params,
        client_args=client_args,
    )
```

- 事实：默认分支返回 `OpenAIModel(model_id=..., params=params, client_args=client_args)`。
- P2 改写方式：对应 `ModelGatewayPort.complete(ModelCallRequest)` 的后端实现，不进入分析核心。
- 原语义可否保留：不能（strands 对象不存在于 P2）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="393" -->
```python
def _reasoning_params(endpoint: EndpointConfig) -> dict[str, object]:
    effort = endpoint.reasoning_effort
    if effort in {"", "default"}:
        return {}
    if endpoint.api_style == "responses":
        return {"reasoning": {"effort": effort}}
    return {"reasoning_effort": effort}
```

- 事实：`reasoning_effort` 为 `""`/`"default"` 时不生成参数；`responses` 用 `{"reasoning": {"effort": effort}}`，其余用 `{"reasoning_effort": effort}`。
- P2 改写方式：如端口不暴露 reasoning 参数，则整个函数不迁；如需要，按端口字段名在适配层重写。
- 原语义可否保留：部分不能（形状依赖上游 API 风格）。
- 不确定项：P2 端口是否接受 reasoning effort。

#### 3.1.2 legacy 构造入口 `make_model`

<!--cite file="codeark/models/factory.py" line="341" -->
```python
def make_model(
    provider: ModelProvider | str = ModelProvider.GLM,
    tier: ModelTier | str = ModelTier.FLASH,
) -> OpenAIModel:
    """按 provider/tier 构造 OpenAIModel。

    ⚠️ legacy 档位表入口（2026-09-09 定稿的历史选型）——**现役管线路由不经过
    本函数**：管线四阶段走 make_stage_models_from_env()，按 ARCA_DEPLOYMENT 分流
    到 _REMOTE_ROUTE_DEFAULTS（云端五端点 named-routes）或 _LOCAL_ROUTE_DEFAULTS
    （MI300X 四 llama-server）。本函数仅保留给外部脚本兼容/单独模型构造。
    """
    if isinstance(provider, str):
        provider = ModelProvider(provider)
    if isinstance(tier, str):
        tier = ModelTier(tier)
```

- 事实：`make_model(provider=GLM, tier=FLASH) -> OpenAIModel` 是 legacy 档位表入口；docstring 明确现役管线不经过它（管线走 `make_stage_models_from_env()`）。字符串 provider/tier 会被转换成 `ModelProvider`/`ModelTier`。
- P2 改写方式：不迁移 `make_model`；各 Agent 使用的构造优先级链由端口适配层的配置解析替代（或由核心显式声明 logical model）。
- 原语义可否保留：不能（依赖 strands 与外部 provider 表）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="357" -->
```python
    config = _MODEL_MAP.get((provider, tier))
    if not config:
        raise ValueError(
            f"Unsupported combination: provider={provider.value}, tier={tier.value}\n"
            f"Supported: {list(_MODEL_MAP.keys())}" if is_en() else
            f"不支持的组合: provider={provider.value}, tier={tier.value}\n"
            f"支持: {list(_MODEL_MAP.keys())}"
        )

    runtime = dict(config)
```

- 事实：不支持的 `(provider, tier)` 组合抛 `ValueError`（错误信息按 `is_en()` 切中英文，并列出支持组合）；合法时浅拷贝配置到 `runtime`。
- P2 改写方式：无需保留 legacy 组合校验；若 P2 配置校验失败，用普通 `ValueError`/配置错误报告即可。
- 原语义可否保留：部分不能（错误文案与 provider 枚举不搬）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="367" -->
```python
    env_overrides = {
        ModelProvider.LOCAL_STEP: ("LOCAL_STEP_MODEL", "LOCAL_STEP_BASE_URL"),
        ModelProvider.LOCAL_NEMO: ("LOCAL_NEMO_MODEL", "LOCAL_NEMO_BASE_URL"),
    }
    model_env, url_env = env_overrides.get(provider, (None, None))
    if model_env:
        runtime["model_id"] = os.environ.get(model_env, "").strip() or runtime["model_id"]
    if url_env:
        runtime["base_url"] = os.environ.get(url_env, "").strip() or runtime["base_url"]
```

- 事实：仅 `LOCAL_STEP`/`LOCAL_NEMO` 会读取 `LOCAL_STEP_MODEL`/`LOCAL_STEP_BASE_URL`、`LOCAL_NEMO_MODEL`/`LOCAL_NEMO_BASE_URL` 覆盖配置；空字符串回退默认值。
- P2 改写方式：本地 Step/Nemotron 拓扑不迁移；这些环境变量读取全部留在适配层（如 P2 仍需本地模型，由适配层注入）。
- 原语义可否保留：不能（本地 llama-server 拓扑不在 P2 迁移范围）。
- 不确定项：P2 是否仍需要本地模型端点。

<!--cite file="codeark/models/factory.py" line="377" -->
```python
    api_key = get_key(provider)
    kwargs = {
        "model_id": runtime["model_id"],
        "client_args": {
            "base_url": runtime["base_url"],
            "api_key": api_key,
            "timeout": runtime["timeout"],
        },
    }
    if provider is ModelProvider.LOCAL_STEP:
        return LocalStepModel(**kwargs)
    return OpenAIModel(**kwargs)
```

- 事实：`make_model` 只构造 `model_id` + `client_args{base_url, api_key, timeout}`，**不传** `params`（因此 legacy 路径无 temperature/max_tokens/reasoning 参数）；`LOCAL_STEP` 返回 `LocalStepModel(**kwargs)`，其余返回 `OpenAIModel(**kwargs)`。
- P2 改写方式：legacy 分支整体丢弃；P2 适配层的端口实现按统一 `ModelCallRequest` 构造上游调用。
- 原语义可否保留：不能（返回类型与构造参数均依赖 strands）。
- 不确定项：无。

#### 3.1.3 端点与 API Key 从哪里读（环境变量名与文件路径）

<!--cite file="codeark/models/factory.py" line="228" -->
```python
_ENV_KEY = {
    ModelProvider.GLM: "TOKENROUTER_API_KEY",
    ModelProvider.KIMI: "MOONSHOT_API_KEY",
    ModelProvider.DEEPSEEK: "AMD_API_KEY",
    ModelProvider.QWEN: "AMD_API_KEY",
    ModelProvider.AMD: "AMD_API_KEY",
    ModelProvider.LOCAL_STEP: "LOCAL_API_KEY",
    ModelProvider.LOCAL_NEMO: "LOCAL_API_KEY",
}
```

- 事实：legacy `get_key` 的环境变量映射：GLM→`TOKENROUTER_API_KEY`，KIMI→`MOONSHOT_API_KEY`，DEEPSEEK/QWEN/AMD→`AMD_API_KEY`，LOCAL_STEP/LOCAL_NEMO→`LOCAL_API_KEY`。
- P2 改写方式：凭据只能由适配层读取；分析核心不得读环境变量取凭据（BRIEF §1.3）。这些变量名不需要出现在 P2 核心。
- 原语义可否保留：不能（凭据解析移出核心，由适配层/部署配置决定）。
- 不确定项：P2 适配层实际使用的凭据来源方式。

<!--cite file="codeark/models/factory.py" line="239" -->
```python
def get_key(provider: ModelProvider) -> str:
    """按 provider 返回对应的 API Key（环境变量优先，其次本地 key 文件）。"""
    env_name = _ENV_KEY.get(provider)
    if env_name:
        env_value = os.environ.get(env_name, "").strip()
        if env_value:
            return env_value
    if provider in (ModelProvider.LOCAL_STEP, ModelProvider.LOCAL_NEMO):
        return "local"
```

<!--cite file="codeark/models/factory.py" line="248" -->
```python
    mapping = {
        ModelProvider.GLM: "my-tokenrouter.txt",
        ModelProvider.KIMI: "my-kimi-key.txt",
        ModelProvider.DEEPSEEK: "Radeon Cloud.txt",
        ModelProvider.QWEN: "Radeon Cloud.txt",
        ModelProvider.AMD: "Radeon Cloud.txt",
    }
    return _read_key(mapping[provider], provider)
```

- 事实：`get_key(provider)` 顺序：① 读取 `_ENV_KEY[provider]` 对应环境变量，非空则返回；② `LOCAL_STEP`/`LOCAL_NEMO` 返回字面量 `"local"`；③ 云端 provider 用固定文件名（`my-tokenrouter.txt`、`my-kimi-key.txt`、`Radeon Cloud.txt`）调用 `_read_key(...)`。
- P2 改写方式：不迁移 `get_key`；适配层负责凭据解析并保存到私有配置，不暴露给核心。
- 原语义可否保留：不能（凭据从环境变量/本地文件读入属适配层职责）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="203" -->
```python
def _read_key(filename: str, provider: ModelProvider) -> str:
    """读取 API Key 文件——目录经环境变量 CODERISK_KEY_DIR 注入（P2 隐私：私有路径不入库）。

    P1-7：异常信息仅保留 provider 与错误类别，不输出文件名、目录、环境变量名或绝对路径。
    直接由 read_text() 的异常分类：缺失 → 脱敏 FileNotFoundError；权限不足 → 脱敏
    PermissionError；其他读取错误（含非 UTF-8 解码失败）→ 脱敏通用 OSError。
    """
    key_dir = os.getenv("CODERISK_KEY_DIR", "")
    if not key_dir:
        raise _credential_error(provider, reason="missing") from None
    p = Path(key_dir) / filename
```

- 事实：key 文件目录由环境变量 `CODERISK_KEY_DIR` 注入（默认空）；未设置时抛脱敏的 `FileNotFoundError`；文件路径为 `Path(key_dir) / filename`。
- P2 改写方式：删除；分析核心不读环境变量、不读凭据文件。若适配层需要配置路径，由部署层提供。
- 原语义可否保留：不能（核心禁读文件与凭据）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="214" -->
```python
    try:
        raw = p.read_text(encoding="utf-8-sig")
    except PermissionError:
        raise _credential_error(provider, reason="permission") from None
    except FileNotFoundError:
        raise _credential_error(provider, reason="missing") from None
    except UnicodeError:
        raise _credential_error(provider, reason="read") from None
    except OSError:
        raise _credential_error(provider, reason="read") from None
    return _extract_key(raw)
```

- 事实：读取 key 文件使用 `utf-8-sig` 编码；`PermissionError`→`_credential_error(reason="permission")`、`FileNotFoundError`→`missing`、`UnicodeError`/`OSError`→`read`；成功后 `_extract_key(raw)`。
- P2 改写方式：不迁移；如目标仓需要凭据错误分类，适配层可复用同样分类思想，但错误文案不得泄漏路径。
- 原语义可否保留：不能（文件读取不在核心）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="122" -->
```python
    text = raw.strip()
    # 按行扫描，找含 "key" / "Key：" 的行
    for line in text.splitlines():
        line = line.strip()
        if not line:
            continue
        low = line.lower()
        if low.startswith("key") or "key：" in low or "key:" in low:
            # 去掉标签部分（支持中英文冒号）
            for sep in ("：", ":"):
                if sep in line:
                    candidate = line.split(sep, 1)[1].strip()
                    # 去掉可能的引号
                    candidate = candidate.strip().strip("'\"")
```

<!--cite file="codeark/models/factory.py" line="136" -->
```python
                    if candidate:
                        return candidate
```

- 事实：`_extract_key` 逐行扫描：行首为 `key` 或包含 `key：`/`key:` 时，取第一个中/英文冒号后的值并去除首尾引号，非空即返回。
- P2 改写方式：不迁移（密钥文件解析属适配层）。
- 原语义可否保留：不能（凭据文件不进 P2）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="139" -->
```python
    lines = [l.strip() for l in text.splitlines() if l.strip()]
    if len(lines) == 1:
        return lines[0]
    for l in lines:
        if l.startswith(("sk-", "rc-", "Bearer")):
            return l.replace("Bearer", "").strip()
    return lines[0] if lines else ""
```

- 事实：无标签时：单行直接返回；多行取第一条以 `sk-`/`rc-`/`Bearer` 开头的行（去掉 `Bearer`）；否则返回第一条或空串。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（凭据文件解析属适配层）。
- 不确定项：无。

#### 3.1.4 路由相关的环境变量读取

<!--cite file="codeark/models/factory.py" line="554" -->
```python
def _env_text(name: str) -> str | None:
    value = os.environ.get(name)
    if value is None:
        return None
    value = value.strip()
    return value or None
```

- 事实：`_env_text(name)` 读取 `os.environ.get(name)`，strip 后空串归一为 `None`。这是 factory 路由配置读取环境变量的公共入口。
- P2 改写方式：不迁移；P2 的配置值应由 `ConfigSnapshot` 注入，环境变量读取只能在适配层发生。
- 原语义可否保留：不能（核心不得读环境变量）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="589" -->
```python
def _route_override(prefix: str, field: str, default: object) -> object:
    env_name = f"{prefix}_{field}"
    value = _env_text(env_name)
    if value is None:
        return default
    if field == "TIMEOUT":
        return _parse_env_timeout(env_name, value, float(default))  # type: ignore[arg-type]
    if field == "MAX_TOKENS":
        return _parse_env_int(env_name, value, default)  # type: ignore[arg-type]
    if field == "TEMPERATURE":
        return _parse_env_float(env_name, value, default)  # type: ignore[arg-type]
    return value
```

- 事实：路由覆盖环境变量命名规则为 `{prefix}_{field}`，其中 prefix 为 `ARCA_<STAGE>`（见 3.2 各路由）；支持 `MODEL`/`BASE_URL`/`TIMEOUT`/`API_STYLE`/`TOOL_FORMAT`/`STRUCTURED_OUTPUT_SUPPORT`/`REASONING_EFFORT`/`MAX_TOKENS`/`TEMPERATURE`，其中 `TIMEOUT` 转 float、`MAX_TOKENS` 转 int、`TEMPERATURE` 转 float。
- P2 改写方式：不迁移环境变量覆盖机制；如 P2 需要可配置，由 `ConfigSnapshot` 的字段替代。
- 原语义可否保留：不能（环境变量读取在核心被禁）。
- 不确定项：P2 是否需要保留这些旋钮名称（属适配层配置问题）。

<!--cite file="codeark/models/factory.py" line="562" -->
```python
def _parse_env_timeout(name: str, value: str | None, default: float) -> float:
    if value is None:
        return default
    try:
        return float(value)
    except (TypeError, ValueError) as exc:
        raise ValueError(f"{name} must be a finite number greater than 0") from exc
```

- 事实：`_parse_env_timeout` 对无法转 float 的值抛 `ValueError(f"{name} must be a finite number greater than 0")`（本身不做有限/正数检查，后续 `EndpointConfig`/`StageTuning` 校验）。
- P2 改写方式：不迁移；配置校验改由 P2 手写校验器完成。
- 原语义可否保留：部分不能（错误信息含环境变量名，核心不能读环境变量）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="571" -->
```python
def _parse_env_int(name: str, value: str | None, default: int | None) -> int | None:
    if value is None:
        return default
    try:
        return int(value)
    except (TypeError, ValueError) as exc:
        raise ValueError(f"{name} must be an integer") from exc
```

<!--cite file="codeark/models/factory.py" line="580" -->
```python
def _parse_env_float(name: str, value: str | None, default: float | None) -> float | None:
    if value is None:
        return default
    try:
        return float(value)
    except (TypeError, ValueError) as exc:
        raise ValueError(f"{name} must be a number") from exc
```

- 事实：`MAX_TOKENS`/`TEMPERATURE` 环境变量解析错误分别抛 `ValueError(f"{name} must be an integer")` / `f"{name} must be a number"`。
- P2 改写方式：不迁移；若 P2 保留配置类型校验，改写为普通配置错误。
- 原语义可否保留：部分不能（读 env + 错误信息含变量名）。
- 不确定项：无。

### 3.2 路由：哪个阶段用哪个模型、配置决定与 fallback 规则

#### 3.2.1 四阶段与 `StageModels.resolve/fallback`

<!--cite file="codeark/models/routing.py" line="11" -->
```python
_STAGE_NAMES = {"scout", "verify", "deepen", "arbiter"}
_API_STYLES = {"chat_completions", "responses"}
```

- 事实：合法阶段集合为 `{"scout", "verify", "deepen", "arbiter"}`；合法 API 风格为 `{"chat_completions", "responses"}`。
- P2 改写方式：四阶段名称可保留为逻辑阶段标签；`api_style` 属适配层协议细节，不进入核心。
- 原语义可否保留：能（阶段名保留）；`_API_STYLES` 仅适配层需要。
- 不确定项：无。

<!--cite file="codeark/models/routing.py" line="104" -->
```python
@dataclass(frozen=True, slots=True)
class StageModels:
    """Optional model instances for the four LLM stages.

    A missing stage-specific model falls back to the legacy shared model. If
    both are missing, the stage keeps its existing internal provider fallback.
    """

    scout: Any | None = None
    verify: Any | None = None
    deepen: Any | None = None
    arbiter: Any | None = None
    scout_fallback: Any | None = None
```

- 事实：`StageModels` 为 frozen slots dataclass，字段依次为 `scout`、`verify`、`deepen`、`arbiter`、`scout_fallback`，均为 `Any | None = None`（在 P2 中不能装 strands 模型对象）。docstring 说明：缺阶段专用模型则回退 legacy shared model；两者都缺则阶段保留其内部 provider fallback。
- P2 改写方式：保留一个等价的路由/配置表（逻辑阶段 → 模型配置标识），字段类型改为 stdlib 字符串/配置 dataclass（或直接由适配层持有），分析核心不持有模型对象。
- 原语义可否保留：部分能（路由选择语义可保留；`Any` 模型对象不能保留）。
- 不确定项：P2 是否真需要四阶段独立配置，还是统一模型/单端口。

<!--cite file="codeark/models/routing.py" line="118" -->
```python
    def resolve(self, stage: str, shared_model: Any | None = None) -> Any | None:
        if stage not in _STAGE_NAMES:
            raise ValueError(f"unknown model stage: {stage}")
        specific = getattr(self, stage)
        return specific if specific is not None else shared_model

    def fallback(self, stage: str) -> Any | None:
        if stage not in _STAGE_NAMES:
            raise ValueError(f"unknown model stage: {stage}")
        return self.scout_fallback if stage == "scout" else None
```

- 事实：`resolve(stage, shared_model=None)`：未知阶段抛 `ValueError`；阶段专用非 None 则返回它，否则返回 `shared_model`。`fallback(stage)`：未知阶段抛 `ValueError`；**只有 `scout` 返回 `scout_fallback`**，其余阶段恒返回 `None`。
- P2 改写方式：保留阶段路由解析逻辑；fallback 语义如保留，应表达为“逻辑调用失败后是否允许用备用 logical model 另开一次调用”，由编排层/端口外显式发起。
- 原语义可否保留：部分能（resolve 可保留；fallback 的自动重发语义受 P2 UNKNOWN 规则限制）。
- 不确定项：P2 是否允许 scout 备用模型重发调用（见第 8 节）。

#### 3.2.2 路由选择决策树（`make_stage_models_from_env`）

<!--cite file="codeark/models/factory.py" line="775" -->
```python
def make_stage_models_from_env() -> StageModels | None:
    """Build stage models from dedicated API keys or legacy ``ARCA_*`` vars.

    The dedicated topology is gated on its unique key names
    (``ARCA_SCOUT_PRIMARY_API_KEY`` / ``ARCA_SCOUT_FALLBACK_API_KEY``) so it
    can never misfire on the colliding generic ``ARCA_<STAGE>_API_KEY`` names.
    It uses only ``os.environ`` and the non-sensitive route defaults above and
    never consults key files. Legacy generic ARCA variables remain supported
    for existing callers and tests.

    ``ARCA_DEPLOYMENT=local`` takes precedence over both: the four stages bind
    to the loopback llama-server topology in ``_LOCAL_ROUTE_DEFAULTS`` (no API
    keys involved). Any other non-empty value raises.
    """
```

- 事实：`make_stage_models_from_env() -> StageModels | None` 的拓扑选择由环境变量决定：dedicated 拓扑以专用 key 名（`ARCA_SCOUT_PRIMARY_API_KEY` / `ARCA_SCOUT_FALLBACK_API_KEY`）为门控，避免与通用 `ARCA_<STAGE>_API_KEY` 撞名；dedicated 路径只用 `os.environ` 与路由默认表，**不查 key 文件**；`ARCA_DEPLOYMENT=local` 优先级最高，四阶段绑定 loopback llama-server，不使用 API key；其他非空 `ARCA_DEPLOYMENT` 值抛错。
- P2 改写方式：不迁移该函数；P2 可用 `ConfigSnapshot`/适配层配置直接给出阶段到逻辑模型/端点的映射，不读取 `ARCA_*` 环境变量。
- 原语义可否保留：不能（环境变量驱动 + strands 模型构造）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="789" -->
```python
    deployment = (_env_text("ARCA_DEPLOYMENT") or "").strip().lower()
    if deployment == "local":
        return StageModels(
            **{
                name: _make_model_from_endpoint(_endpoint_from_local_route(name))
                for name in _ARCA_STAGES
            }
        )
    if deployment not in {"", "remote", "cloud"}:
        raise ValueError(
            f"unsupported ARCA_DEPLOYMENT value: expected 'local' or unset, got {deployment!r}"
        )
```

- 事实：`ARCA_DEPLOYMENT` 取值：`"local"` → 四阶段全部走 `_LOCAL_ROUTE_DEFAULTS`；`""`/`"remote"`/`"cloud"` → 继续云端路由判定；其他值 → `ValueError`。`local` 返回的 `StageModels` **没有** `scout_fallback`（只有四阶段）。
- P2 改写方式：本地拓扑与 `ARCA_DEPLOYMENT` 不迁；P2 适配层用自身配置决定后端，不暴露部署枚举给核心。
- 原语义可否保留：不能（本地 llama-server 不迁）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="802" -->
```python
    dedicated_present = bool(
        _env_text("ARCA_SCOUT_PRIMARY_API_KEY")
        or _env_text("ARCA_SCOUT_FALLBACK_API_KEY")
    )
    if dedicated_present:
        named_endpoints = {
            name: _endpoint_from_named_route(name)
            for name in (*_ARCA_STAGES, "scout_fallback")
        }
```

<!--cite file="codeark/models/factory.py" line="811" -->
```python
        models = {
            name: _make_model_from_endpoint(endpoint)
            for name, endpoint in named_endpoints.items()
            if endpoint is not None
        }
        if models:
            return StageModels(**models)
```

- 事实：云端分支先看专用 key 是否存在（`ARCA_SCOUT_PRIMARY_API_KEY` 或 `ARCA_SCOUT_FALLBACK_API_KEY` 非空）。存在则对 `("scout","verify","deepen","arbiter","scout_fallback")` 逐个调用 `_endpoint_from_named_route(name)`，**过滤掉 key 缺失返回 None 的端点**；只要至少有一个模型就返回 `StageModels(**models)`。
- P2 改写方式：不迁移；逻辑等价物是适配层配置中各阶段是否启用及对应逻辑模型名。
- 原语义可否保留：不能（环境变量 + provider 绑定）。
- 不确定项：P2 是否允许部分阶段缺省（回退 shared model）的语义。

<!--cite file="codeark/models/factory.py" line="819" -->
```python
    shared_names = {field: f"ARCA_{field}" for field in _ARCA_ALL_FIELDS}
    shared_present = any(name in os.environ for name in shared_names.values())
    shared: dict[str, str | float] = {}

    if shared_present:
        missing = [
            name
            for field in _ARCA_REQUIRED_FIELDS
            for name in (shared_names[field],)
            if not _env_text(name)
        ]
        if missing:
```

<!--cite file="codeark/models/factory.py" line="831" -->
```python
            raise ValueError(
                "incomplete shared model configuration: missing "
                + ", ".join(missing)
            )
```

- 事实：未命中 dedicated 分支时进入 legacy 通用变量：共享字段名为 `ARCA_MODEL`、`ARCA_BASE_URL`、`ARCA_API_KEY`、`ARCA_TIMEOUT`；只要其中任一变量存在（即使为空串，`any(name in os.environ ...)`）就启用 shared 配置；此时 `ARCA_MODEL`/`ARCA_BASE_URL`/`ARCA_API_KEY` 任一为空/缺失即抛 `ValueError("incomplete shared model configuration: missing ...")`。
- P2 改写方式：不迁移环境变量解析；若 P2 需要“配置不全即报错”，用配置校验 dataclass 实现。
- 原语义可否保留：不能（环境变量读取）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="847" -->
```python
    configs: dict[str, EndpointConfig] = {}
    for stage in _ARCA_STAGES:
        config = _env_endpoint_config(stage, shared, shared_present=shared_present)
        if config is not None:
            configs[stage] = config

    if not configs:
        return None

    models_by_config: dict[EndpointConfig, OpenAIModel] = {}
```

- 事实：四阶段逐个经 `_env_endpoint_config(stage, shared, shared_present=...)` 生成 `EndpointConfig`；如果没有任何阶段被配置（`configs` 为空）返回 `None`；否则用 `EndpointConfig` 作为 dict key 做模型实例去重缓存（`models_by_config`）。
- P2 改写方式：不迁移；P2 中“无模型配置 → None → 各 Agent 默认模型链”这一行为需由适配层的默认配置决策替代。
- 原语义可否保留：部分不能（返回 None 的降级语义可借鉴，strands 模型缓存不可保留）。
- 不确定项：P2 无模型配置时是报错还是使用固定默认模型。

<!--cite file="codeark/models/factory.py" line="856" -->
```python
    models_by_config: dict[EndpointConfig, OpenAIModel] = {}
    models: dict[str, OpenAIModel] = {}
    for stage, config in configs.items():
        model = models_by_config.get(config)
        if model is None:
            model = _make_model_from_endpoint(config)
            models_by_config[config] = model
        models[stage] = model
    return StageModels(**models)
```

- 事实：相同 `EndpointConfig`（值相等，含 `api_key`）的阶段共享同一个模型实例；最终返回 `StageModels(**models)`（缺配置的阶段字段为默认 None）。
- P2 改写方式：共享模型对象改为无状态端口的同一适配器实例即可；不需要此缓存逻辑。
- 原语义可否保留：部分能（“相同端点共享连接”在适配层自然成立）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="722" -->
```python
def _env_endpoint_config(
    stage: str,
    shared: dict[str, str | float],
    *,
    shared_present: bool,
) -> EndpointConfig | None:
    stage_prefix = f"ARCA_{stage.upper()}_"
    stage_names = {field: f"{stage_prefix}{field}" for field in _ARCA_ALL_FIELDS}
    stage_present = any(name in os.environ for name in stage_names.values())
    if not shared_present and not stage_present:
        return None
```

- 事实：`_env_endpoint_config` 检查 `ARCA_<STAGE>_{MODEL,BASE_URL,API_KEY,TIMEOUT}` 是否存在；shared 与 stage 两组都未出现时返回 `None`（该阶段不构造模型）。
- P2 改写方式：不迁移；配置由 `ConfigSnapshot` 提供。
- 原语义可否保留：不能（环境变量）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="736" -->
```python
    for field in _ARCA_REQUIRED_FIELDS:
        value = _env_text(stage_names[field]) or shared.get(field)
        if not value:
            fallback = f"ARCA_{field}"
            missing.append(f"{stage_names[field]} (or {fallback})")
        else:
            values[field] = value

    if missing:
        raise ValueError(
            f"incomplete model configuration for {stage}: missing {', '.join(missing)}"
        )
```

- 事实：阶段级必填字段优先取 `ARCA_<STAGE>_MODEL/BASE_URL/API_KEY`，否则回退 shared 的 `ARCA_MODEL/BASE_URL/API_KEY`；缺失则抛 `ValueError("incomplete model configuration for {stage}: missing ...")`。
- P2 改写方式：不迁移；配置合并逻辑可作为 P2 配置校验参考（阶段覆盖全局）。
- 原语义可否保留：部分不能（环境变量来源不可保留）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="749" -->
```python
    stage_timeout = _env_text(stage_names["TIMEOUT"])
    values["TIMEOUT"] = _parse_env_timeout(
        stage_names["TIMEOUT"],
        stage_timeout,
        float(shared.get("TIMEOUT", _ARCA_DEFAULT_TIMEOUT)),
    )
```

- 事实：阶段 `TIMEOUT` 优先取 `ARCA_<STAGE>_TIMEOUT`，否则用 shared `TIMEOUT`，否则默认 `_ARCA_DEFAULT_TIMEOUT = 180.0`。
- P2 改写方式：超时默认 180s 作为适配层默认配置（若 P2 端口支持超时）；不读环境变量。
- 原语义可否保留：部分能（默认值 180s 可保留为适配层默认）。
- 不确定项：P2 端口超时字段与默认值。

<!--cite file="codeark/models/factory.py" line="757" -->
```python
        return EndpointConfig(
            model_id=str(values["MODEL"]),
            base_url=str(values["BASE_URL"]),
            api_key=str(values["API_KEY"]),
            timeout=float(values["TIMEOUT"]),
            # 2026-10-15 与 named/local 路由对齐：补 REASONING_EFFORT/MAX_TOKENS/TEMPERATURE 覆盖
            reasoning_effort=str(_route_override(stage_prefix, "REASONING_EFFORT", "default")),
            max_tokens=_route_override(stage_prefix, "MAX_TOKENS", None),  # type: ignore[arg-type]
            temperature=_route_override(stage_prefix, "TEMPERATURE", None),  # type: ignore[arg-type]
        )
```

- 事实：legacy 阶段端点构造时还会读取 `ARCA_<STAGE>_REASONING_EFFORT`（默认 `"default"`）、`ARCA_<STAGE>_MAX_TOKENS`（默认 None）、`ARCA_<STAGE>_TEMPERATURE`（默认 None）。
- P2 改写方式：不迁移环境变量覆盖；如 P2 需要这些参数，由配置对象提供。
- 原语义可否保留：部分不能（参数默认值可保留，环境变量读取不可）。
- 不确定项：P2 端口是否支持这些参数。

#### 3.2.3 远端五端点默认路由（`_REMOTE_ROUTE_DEFAULTS`）

<!--cite file="codeark/models/factory.py" line="494" -->
```python
_REMOTE_ROUTE_DEFAULTS: dict[str, dict[str, object]] = {
    "scout": {
        "model_id": "step-5-preview",
        "base_url": "https://api.stepfun.com",
        "api_style": "chat_completions",
        # 2026-09-25 实测：StepFun 服务端已在 API 层把 step3p5 XML 归一化为标准
        # tool_calls，远程路径走 standard_json；step3p5_xml 仅本地 llama.cpp 需要。
        "tool_format": "standard_json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "medium",
        "timeout": 120.0,
        "key_env": "ARCA_SCOUT_PRIMARY_API_KEY",
    },
```

- 事实：远端 scout 默认：`model_id="step-5-preview"`，`base_url="https://api.stepfun.com"`，`api_style="chat_completions"`，`tool_format="standard_json"`，`structured_output_support="json_schema"`，`reasoning_effort="medium"`，`timeout=120.0`，key 环境变量 `ARCA_SCOUT_PRIMARY_API_KEY`。
- P2 改写方式：具体云端 provider 与端点由适配层配置决定；分析核心只需要“scout 阶段”的逻辑标识。若 P2 用不同后端，整条默认值不保留。
- 原语义可否保留：不能（特定云端端点/密钥名不进 P2 核心）。
- 不确定项：P2 是否要求与主项目同模型/同端点。

<!--cite file="codeark/models/factory.py" line="507" -->
```python
    "scout_fallback": {
        "model_id": "gpt-5.6-luna",
        "base_url": "https://api.lmuai.ai",
        "api_style": "responses",
        "tool_format": "json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "none",
        "timeout": 60.0,
        "key_env": "ARCA_SCOUT_FALLBACK_API_KEY",
    },
```

- 事实：远端 scout_fallback 默认：`model_id="gpt-5.6-luna"`，`base_url="https://api.lmuai.ai"`，`api_style="responses"`，`tool_format="json"`，`structured_output_support="json_schema"`，`reasoning_effort="none"`，`timeout=60.0`，key 环境变量 `ARCA_SCOUT_FALLBACK_API_KEY`。
- P2 改写方式：不迁；如 P2 需要 scout 备用模型，由适配层配置并作为显式的新调用处理。
- 原语义可否保留：不能（Responses 协议 + 特定端点）。
- 不确定项：P2 是否需要 scout_fallback 概念（受 UNKNOWN 不重发约束）。

<!--cite file="codeark/models/factory.py" line="517" -->
```python
    "verify": {
        "model_id": "Qwen3.8-Flash-Next",
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "api_style": "chat_completions",
        # 2026-09-25 实测：AMD 服务端已配 qwen3_xml 解析器，API 返回标准 tool_calls。
        "tool_format": "standard_json",

        "structured_output_support": "json_schema",
        "reasoning_effort": "default",
        "timeout": 120.0,
        "key_env": "ARCA_VERIFY_API_KEY",
    },
```

- 事实：远端 verify 默认端点为 AMD Radeon Cloud 的 `Qwen3.8-Flash-Next`，`chat_completions`/`standard_json`/`json_schema`/`reasoning_effort="default"`，`timeout=120.0`，key 环境变量 `ARCA_VERIFY_API_KEY`。
- P2 改写方式：不迁具体端点；verify 阶段逻辑模型由适配层配置。
- 原语义可否保留：不能（云端 provider 配置不进核心）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="529" -->
```python
    "deepen": {
        "model_id": "DeepSeek-V4-Flash",
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "api_style": "chat_completions",
        # 2026-09-25 实测：DSML 在服务端已归一化，API 返回标准 tool_calls。
        "tool_format": "standard_json",

        "structured_output_support": "json_object",
        "reasoning_effort": "high",
        "timeout": 180.0,
        "key_env": "ARCA_DEEPEN_API_KEY",
    },
```

- 事实：远端 deepen 默认端点为 AMD 的 `DeepSeek-V4-Flash`，`chat_completions`/`standard_json`，**`structured_output_support="json_object"`**，`reasoning_effort="high"`，`timeout=180.0`，key 环境变量 `ARCA_DEEPEN_API_KEY`。
- P2 改写方式：不迁；P2 需以提示词 + 手写 JSON 校验替代 `json_object` 的 SDK 约束。
- 原语义可否保留：不能（端点不迁；json_object 约束需重写）。
- 不确定项：P2 是否支持 JSON 模式（端口可能只返回文本）。

<!--cite file="codeark/models/factory.py" line="541" -->
```python
    "arbiter": {
        "model_id": "gpt-6-sol",
        "base_url": "https://api.lmuai.ai",
        "api_style": "responses",
        "tool_format": "json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "high",
        "timeout": 180.0,
        "key_env": "ARCA_ARBITER_API_KEY",
    },
```

- 事实：远端 arbiter 默认：`model_id="gpt-6-sol"`，`api_style="responses"`，`tool_format="json"`，`structured_output_support="json_schema"`，`reasoning_effort="high"`，`timeout=180.0`，key 环境变量 `ARCA_ARBITER_API_KEY`。
- P2 改写方式：不迁；Responses 协议不支持于 P2 端口，全部丢弃。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="603" -->
```python
def _endpoint_from_named_route(name: str) -> EndpointConfig | None:
    spec = _REMOTE_ROUTE_DEFAULTS[name]
    key_env = str(spec["key_env"])
    api_key = _env_text(key_env)
    if not api_key:
        return None
    prefix = f"ARCA_{name.upper()}"
    return EndpointConfig(
        model_id=str(_route_override(prefix, "MODEL", spec["model_id"])),
        base_url=str(_route_override(prefix, "BASE_URL", spec["base_url"])),
        api_key=api_key,
        timeout=float(_route_override(prefix, "TIMEOUT", spec["timeout"])),
        api_style=str(_route_override(prefix, "API_STYLE", spec["api_style"])),
```

- 事实：named 路由先从 `spec["key_env"]` 读 key，缺失直接返回 `None`（跳过该阶段）；存在则构造 `EndpointConfig`，并允许 `ARCA_<NAME>_MODEL/BASE_URL/TIMEOUT/API_STYLE/TOOL_FORMAT/STRUCTURED_OUTPUT_SUPPORT/REASONING_EFFORT/MAX_TOKENS/TEMPERATURE` 覆盖默认值（前缀为 `ARCA_{name.upper()}`，如 `ARCA_SCOUT_FALLBACK`、`ARCA_VERIFY`）。
- P2 改写方式：不迁移；适配层配置决定哪些阶段有端点/逻辑模型。
- 原语义可否保留：不能（环境变量 + 密钥门控）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="616" -->
```python
        tool_format=str(_route_override(prefix, "TOOL_FORMAT", spec["tool_format"])),
        structured_output_support=str(
            _route_override(prefix, "STRUCTURED_OUTPUT_SUPPORT", spec["structured_output_support"])
        ),
        reasoning_effort=str(_route_override(prefix, "REASONING_EFFORT", spec["reasoning_effort"])),
        # 2026-10-15 透传补齐：ARCA_SCOUT_MAX_TOKENS 此前在 named 路由无消费点（安慰剂旋钮，
        # 在册"20000 帽未用满"实为帽从未存在）；补上使 env 块在册旋钮真实生效。默认 None=不变。
        max_tokens=_route_override(prefix, "MAX_TOKENS", None),  # type: ignore[arg-type]
        temperature=_route_override(prefix, "TEMPERATURE", None),  # type: ignore[arg-type]
    )
```

- 事实：named 路由的 `tool_format`/`structured_output_support`/`reasoning_effort`/`max_tokens`/`temperature` 均可被对应 `ARCA_<NAME>_*` 环境变量覆盖；`max_tokens`/`temperature` 默认 None。
- P2 改写方式：不迁；P2 如保留这些配置项，由 `ConfigSnapshot` 提供，不经环境变量。
- 原语义可否保留：部分不能（参数可映射，环境变量覆盖不可保留在核心）。
- 不确定项：无。

#### 3.2.4 本地四阶段默认路由（`_LOCAL_ROUTE_DEFAULTS`）

<!--cite file="codeark/models/factory.py" line="633" -->
```python
_LOCAL_ROUTE_DEFAULTS: dict[str, dict[str, object]] = {
    "scout": {
        "model_id": "muse-scout",
        "base_url": "http://127.0.0.1:8081/v1",
        "api_style": "chat_completions",
        "tool_format": "standard_json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "default",
        "timeout": 300.0,
        # 16000 硬帽（2026-10-22 上调，证据=硬骨 nvs 32 文件仓 6000 撞帽
        # MaxTokensReachedException→0 假设降级，16000 单变量复跑 5 假设全流程
        # 4 CONFIRMED，runs/20261022-hardbone/nvs-{real,mt16k}）；健康输出
        # ~4-6K，病态复读（2026-09-25 复跑实拍：Muse 对重复型 base64 载荷
        # degenerate repetition）仍被 length 截断干净降级，只是烧帽 3→约 8
        # 分钟，temp=0.2 下复读概率低。
```

- 事实：本地 scout 用 `muse-scout`，`http://127.0.0.1:8081/v1`，`timeout=300.0`，`max_tokens=16000`；`chat_completions`/`standard_json`/`json_schema`/`reasoning_effort="default"`。
- P2 改写方式：不迁移本地 llama-server 拓扑；max_tokens/temperature 等若 P2 端口支持，可作为配置参考。
- 原语义可否保留：不能（本地端点与部署不迁）。
- 不确定项：P2 是否仍运行本地模型。

<!--cite file="codeark/models/factory.py" line="648" -->
```python
        "max_tokens": 16000,
        # 2026-09-25 e2e 复跑实测：temp=1.0 下 Muse 采样波动会导致假设回显
        # （12 条规则回显 vs 3 条语义增量，e2e 40m35s vs 10m07s）——Scout 绑低
        # 温度稳定侦察行为；覆盖用 ARCA_SCOUT_TEMPERATURE。
        "temperature": 0.2,
    },
```

- 事实：本地 scout `temperature=0.2`，覆盖环境变量 `ARCA_SCOUT_TEMPERATURE`（注释说明）。
- P2 改写方式：不迁移本地路由；如核心需要低温度，可经请求参数/配置表达（若端口支持）。
- 原语义可否保留：部分不能（参数值可保留，环境变量覆盖不可保真）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="654" -->
```python
    "verify": {
        # 2026-10-17 换模固化（docs/VERIFY-MODEL-AB-DESIGN.md 裁读规则①）：A/B 双 TP
        # （flask_caching 4/5 CONFIRMED vs qwen 全 UNCERTAIN）+ FPR 大样本校验
        # （BrowseSafe++ 148 控制页 1 误报）。qwen-verify 保留 :8182 供 A/B 复跑与
        # 检测岗，env 覆盖 ARCA_VERIFY_MODEL/ARCA_VERIFY_BASE_URL。
        "model_id": "gpt-oss-verify",
        "base_url": "http://127.0.0.1:8085/v1",
        "api_style": "chat_completions",
        "tool_format": "standard_json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "default",
        "timeout": 300.0,
        "max_tokens": None,
        "temperature": None,
    },
```

- 事实：本地 verify 用 `gpt-oss-verify`，`http://127.0.0.1:8085/v1`，`timeout=300.0`，`max_tokens=None`，`temperature=None`；注释称 qwen-verify 保留在 `:8182`，env 覆盖 `ARCA_VERIFY_MODEL/ARCA_VERIFY_BASE_URL`。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="669" -->
```python
    "deepen": {
        "model_id": "r1-deepen",
        "base_url": "http://127.0.0.1:8083/v1",
        "api_style": "chat_completions",
        "tool_format": "standard_json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "default",
        # 2026-10-23 上调 2000→16000（证据=runs/20261023-hardbone/unagi-{np1,dt16k}）：
        # r1-deepen 输入溢出修后（-c 131072），2000 帽成新瓶颈——R1 think 块挤占
        # content 预算致截断，unagi-np1 XXE 链 invoke error 降级占位（3 链 1 失败）；
        # 16000 单变量复跑 0 占位全链推导。低于此值 reasoning 挤占 content 预算
        # 导致截断（2026-09-25 冒烟③结论仍成立，只是 2000 恰好压线）。覆盖用
        # ARCA_DEEPEN_MAX_TOKENS。
        "timeout": 600.0,
        "max_tokens": 16000,
```

- 事实：本地 deepen 用 `r1-deepen`，`http://127.0.0.1:8083/v1`，`timeout=600.0`，`max_tokens=16000`。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="684" -->
```python
        "temperature": None,
    },
```

- 事实：本地 deepen `temperature=None`（服务器默认）。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="686" -->
```python
    "arbiter": {
        "model_id": "gemma-arbiter",
        "base_url": "http://127.0.0.1:8084/v1",
        "api_style": "chat_completions",
        "tool_format": "standard_json",
        "structured_output_support": "json_schema",
        "reasoning_effort": "default",
        "timeout": 300.0,
        "max_tokens": None,
        "temperature": None,
    },
}
```

- 事实：本地 arbiter 用 `gemma-arbiter`，`http://127.0.0.1:8084/v1`，`timeout=300.0`，`max_tokens=None`，`temperature=None`。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="700" -->
```python
def _endpoint_from_local_route(name: str) -> EndpointConfig:
    spec = _LOCAL_ROUTE_DEFAULTS[name]
    prefix = f"ARCA_{name.upper()}"
    try:
        return EndpointConfig(
            model_id=str(_route_override(prefix, "MODEL", spec["model_id"])),
            base_url=str(_route_override(prefix, "BASE_URL", spec["base_url"])),
            api_key=_env_text(f"{prefix}_API_KEY") or "local",
            timeout=float(_route_override(prefix, "TIMEOUT", spec["timeout"])),
```

- 事实：本地路由允许 `ARCA_<STAGE>_MODEL/BASE_URL/TIMEOUT/API_STYLE/TOOL_FORMAT/STRUCTURED_OUTPUT_SUPPORT/REASONING_EFFORT/MAX_TOKENS/TEMPERATURE` 覆盖；`api_key` 取 `ARCA_<STAGE>_API_KEY`，缺省字面量 `"local"`。
- P2 改写方式：不迁移；本地占位 key 机制不需要。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="709" -->
```python
            api_style=str(_route_override(prefix, "API_STYLE", spec["api_style"])),
            tool_format=str(_route_override(prefix, "TOOL_FORMAT", spec["tool_format"])),
            structured_output_support=str(
                _route_override(prefix, "STRUCTURED_OUTPUT_SUPPORT", spec["structured_output_support"])
            ),
            reasoning_effort=str(_route_override(prefix, "REASONING_EFFORT", spec["reasoning_effort"])),
            max_tokens=_route_override(prefix, "MAX_TOKENS", spec["max_tokens"]),  # type: ignore[arg-type]
            temperature=_route_override(prefix, "TEMPERATURE", spec["temperature"]),  # type: ignore[arg-type]
        )
    except ValueError as exc:
        raise ValueError(f"invalid local model configuration for {name}: {exc}") from exc
```

- 事实：本地路由所有字段都可由 `ARCA_<STAGE>_*` 覆盖；`EndpointConfig` 校验失败时包装为 `ValueError(f"invalid local model configuration for {name}: {exc}")`。
- P2 改写方式：不迁移；错误包装语义可简化。
- 原语义可否保留：部分不能（错误分类可借鉴）。
- 不确定项：无。

#### 3.2.5 legacy 档位路由表 `_MODEL_MAP`

<!--cite file="codeark/models/factory.py" line="263" -->
```python
_MODEL_MAP: dict[tuple[ModelProvider, ModelTier], dict[str, str]] = {
    # GLM-5.3 系列（TokenRouter，OpenAI 兼容）
    (ModelProvider.GLM, ModelTier.FLASH): {
        "model_id": "z-ai/glm-5.3-free",
        "base_url": "https://api.tokenrouter.com/v1",
        "timeout": 120.0,
    },
    (ModelProvider.GLM, ModelTier.PRO): {
        "model_id": "z-ai/glm-5.3-free",
        "base_url": "https://api.tokenrouter.com/v1",
        "timeout": 180.0,
    },
```

- 事实：legacy `_MODEL_MAP` 的 GLM 档：FLASH/PRO 均为 `z-ai/glm-5.3-free` @ `https://api.tokenrouter.com/v1`，timeout 分别 120.0/180.0。
- P2 改写方式：不迁移；Agent 默认模型链若需要保留，由适配层/配置提供 logical model 映射。
- 原语义可否保留：不能（provider 端点与免费档配置不进核心）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="276" -->
```python
    (ModelProvider.KIMI, ModelTier.FLASH): {
        "model_id": "kimi-k3",
        "base_url": "https://api.moonshot.cn/v1",
        "timeout": 120.0,
    },
    (ModelProvider.KIMI, ModelTier.PRO): {
        "model_id": "kimi-k3",
        "base_url": "https://api.moonshot.cn/v1",
        "timeout": 180.0,
    },
```

- 事实：Kimi 档：FLASH/PRO 均为 `kimi-k3` @ `https://api.moonshot.cn/v1`，timeout 120.0/180.0。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="287" -->
```python
    (ModelProvider.DEEPSEEK, ModelTier.FLASH): {
        "model_id": "DeepSeek-V4-Flash",
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "timeout": 180.0,
    },
    (ModelProvider.DEEPSEEK, ModelTier.PRO): {
        "model_id": "DeepSeek-V4-Flash",  # AMD 最强 DeepSeek 即 Flash；PRO 语义=验证/深挖主判档
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "timeout": 300.0,
    },
```

- 事实：DeepSeek 档：FLASH/PRO 均为 `DeepSeek-V4-Flash` @ AMD，timeout 180.0/300.0；注释称 AMD 目录无 V4-Pro。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="298" -->
```python
    (ModelProvider.QWEN, ModelTier.FLASH): {
        "model_id": "Qwen3.8-Flash-Next",
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "timeout": 180.0,
    },
    (ModelProvider.QWEN, ModelTier.PRO): {
        "model_id": "Qwen3.8-Flash-Next",
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "timeout": 300.0,
    },
```

- 事实：Qwen 档：FLASH/PRO 均为 `Qwen3.8-Flash-Next` @ AMD，timeout 180.0/300.0。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="309" -->
```python
    (ModelProvider.AMD, ModelTier.FLASH): {
        "model_id": "DeepSeek-V4-Flash",
        "base_url": "https://developer.amd.com.cn/radeon/api/v1",
        "timeout": 180.0,
    },
```

- 事实：AMD FLASH 档：`DeepSeek-V4-Flash` @ AMD，timeout 180.0。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="315" -->
```python
    (ModelProvider.LOCAL_STEP, ModelTier.FLASH): {
        "model_id": "Step-3.7-Flash",
        "base_url": "http://127.0.0.1:8080/v1",
        "timeout": 600.0,
    },
    (ModelProvider.LOCAL_STEP, ModelTier.PRO): {
        "model_id": "Step-3.7-Flash",
        "base_url": "http://127.0.0.1:8080/v1",
        "timeout": 900.0,
    },
```

- 事实：LOCAL_STEP 档：FLASH/PRO 均为 `Step-3.7-Flash` @ `http://127.0.0.1:8080/v1`，timeout 600.0/900.0。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="326" -->
```python
    (ModelProvider.LOCAL_NEMO, ModelTier.FLASH): {
        "model_id": "nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4",
        "base_url": "http://127.0.0.1:8000/v1",
        "timeout": 600.0,
    },
    (ModelProvider.LOCAL_NEMO, ModelTier.PRO): {
        "model_id": "nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4",
        "base_url": "http://127.0.0.1:8000/v1",
        "timeout": 900.0,
    },
```

- 事实：LOCAL_NEMO 档：FLASH/PRO 均为 `nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4` @ `http://127.0.0.1:8000/v1`，timeout 600.0/900.0。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="93" -->
```python
class ModelProvider(str, Enum):
    """支持的 API provider。"""
    GLM = "glm"           # TokenRouter（GLM-5.3，OpenAI 兼容）
    KIMI = "kimi"         # Moonshot Kimi-K3
    DEEPSEEK = "deepseek" # AMD Radeon Cloud (DeepSeek-V4-Flash)
    QWEN = "qwen"         # AMD Radeon Cloud (Qwen-3.8-Flash-Next)
    AMD = "amd"           # AMD Radeon Cloud 通用入口（兼容旧名）
    LOCAL_STEP = "local_step"  # Step-3.7 Flash llama-server（默认 :8080）
    LOCAL_NEMO = "local_nemo"  # Nemotron vLLM/SGLang（默认 :8000）
```

- 事实：`ModelProvider` 为 `str, Enum`，取值 `glm/kimi/deepseek/qwen/amd/local_step/local_nemo`。
- P2 改写方式：不迁移；P2 若需要 provider 标识，应在适配层配置中定义，不进入分析核心。
- 原语义可否保留：不能（外部 provider 集合不适用）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="104" -->
```python
class ModelTier(str, Enum):
    """模型能力档位。"""
    FLASH = "flash"   # 低成本/快速（Scout 首选）
    PRO = "pro"       # 高质量/强推理（Verify/Deepen/Arbiter）
```

- 事实：`ModelTier` 为 `str, Enum`，取值 `flash/pro`；注释称 FLASH 为 Scout 首选、PRO 为 Verify/Deepen/Arbiter。
- P2 改写方式：不迁移；如 P2 保留档位概念，由适配层配置决定。
- 原语义可否保留：部分能（档位概念可参考，枚举本身不属核心）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="904" -->
```python
def make_glm_flash() -> OpenAIModel:
    """GLM-5.3（Scout 默认；model_id=z-ai/glm-5.3-free）。"""
    return make_model(ModelProvider.GLM, ModelTier.FLASH)


def make_kimi_pro() -> OpenAIModel:
    """Kimi-K3（Verify/Deepen/Arbiter 默认）。"""
    return make_model(ModelProvider.KIMI, ModelTier.PRO)
```

- 事实：另有便捷别名 `make_glm_flash()`、`make_kimi_pro()`（以及 `make_deepseek_flash`/`make_qwen_flash`/`make_amd_flash`，第 914–926 行）只是 `make_model` 的包装；本报告任务范围内未见 Agent/pipeline 调用它们。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（strands 模型）。
- 不确定项：无。

#### 3.2.6 Agent 侧初始化 fallback 与运行期 fallback 规则

<!--cite file="codeark/agents/scout_agent.py" line="196" -->
```python
def _make_fallback_scout() -> OpenAIModel:
    """按优先级尝试构造模型，失败则抛出异常。"""
    attempts = (
        lambda: make_model(ModelProvider.GLM, ModelTier.FLASH),
        lambda: make_model(ModelProvider.DEEPSEEK, ModelTier.FLASH),
        lambda: make_model(ModelProvider.QWEN, ModelTier.FLASH),
    )
```

- 事实：Scout 初始化 fallback 顺序：GLM/FLASH → DEEPSEEK/FLASH → QWEN/FLASH；全部失败打印 `model_init_failure_summary("Scout", failures)` 后抛 `RuntimeError`。
- P2 改写方式：初始化 fallback 链不迁移；P2 由适配层提供有效模型配置，配置缺失时应在启动/配置校验阶段明确报错（或使用配置的单一默认模型）。
- 原语义可否保留：不能（多云端 provider 链在 P2 不适用）。
- 不确定项：P2 模型配置缺失时的期望行为（报错/降级）。

<!--cite file="codeark/agents/scout_agent.py" line="258" -->
```python
    used_fallback = False
    try:
        result = await agent.invoke_async(prompt)
    except Exception as primary_exc:
        if fallback_model is None:
            raise
        print(
            f"[Scout] primary failed ({type(primary_exc).__name__}: "
            f"{redact_error(primary_exc)}), trying fallback"
        )
        used_fallback = True
        result = await build_scout_agent(fallback_model, files, profile=profile).invoke_async(prompt)
```

- 事实：Scout 运行期：primary 模型调用抛异常时，若传入了 `fallback_model`（pipeline 从 `stage_models.fallback("scout")` 取，即仅 named 路由的 `scout_fallback`）则用 fallback 模型再调一次；否则 re-raise。异常信息经 `redact_error` 脱敏后打印。
- P2 改写方式：不能自动重发；P2 端口响应丢失记 UNKNOWN 且不自动重发。若要保留“主模型失败换备用模型”，必须由编排层作为一次**新的显式逻辑调用**（新 request_id，或按 P2 规则明确记录）发起，并由规则/策略决定，不能藏在适配器里。
- 原语义可否保留：不能（与 UNKNOWN 不重发冲突；且依赖 strands 异常语义）。
- 不确定项：P2 是否允许同一请求失败后显式换模型另开调用。

<!--cite file="codeark/agents/scout_agent.py" line="277" -->
```python
        except Exception as validation_exc:
            if fallback_model is None or used_fallback:
                raise RuntimeError(
                    f"[Scout] structured output validation failed: {redact_error(validation_exc)}"
                ) from validation_exc
            print(
                f"[Scout] primary output invalid ({type(validation_exc).__name__}: "
                f"{redact_error(validation_exc)}), trying fallback"
            )
```

- 事实：Scout structured output 校验失败（`HypothesisSet.model_validate` 抛错）时：若未配置 fallback 或已经用过 fallback，抛 `RuntimeError`（带脱敏信息）；否则打印并尝试 fallback。
- P2 改写方式：结构化输出校验失败在 P2 应在解析层显式记录（解析失败/降级），是否重试由编排策略决定；不能隐式自动重发。
- 原语义可否保留：部分不能（校验失败可记录；自动换模型重调不可保真）。
- 不确定项：P2 对“结构校验失败”是降级还是允许显式重试一次。

<!--cite file="codeark/agents/scout_agent.py" line="286" -->
```python
            fallback_result = await build_scout_agent(fallback_model, files, profile=profile).invoke_async(prompt)
            fallback_output = getattr(fallback_result, "structured_output", None)
            if isinstance(fallback_output, HypothesisSet):
                return fallback_output
            if isinstance(fallback_output, dict):
                return HypothesisSet.model_validate(fallback_output)
```

- 事实：Scout fallback 调用后同样读取 `structured_output`，接受 `HypothesisSet` 或可校验的 dict；仍不可用则走第 293–296 行 `RuntimeError`。
- P2 改写方式：P2 端口返回文本/结构化结果，需手写校验（不可用 pydantic/strands）；解析失败按降级语义处理。
- 原语义可否保留：部分不能（校验逻辑可手写迁移，fallback 调用本身需重裁定）。
- 不确定项：无。

<!--cite file="codeark/agents/verify_agent.py" line="160" -->
```python
def _make_model_fallback() -> OpenAIModel:
    """按优先级尝试构造模型（2026-09-12：DeepSeek 主判，Kimi 因余额耗尽降备选）。"""
    attempts = (
        lambda: make_model(ModelProvider.DEEPSEEK, ModelTier.PRO),
        lambda: make_model(ModelProvider.KIMI, ModelTier.PRO),
        lambda: make_model(ModelProvider.GLM, ModelTier.PRO),
        lambda: make_model(ModelProvider.QWEN, ModelTier.FLASH),
    )
    failures: list[Exception] = []
```

- 事实：Verify 初始化 fallback 顺序：DEEPSEEK/PRO → KIMI/PRO → GLM/PRO → QWEN/FLASH；失败汇总后抛 `RuntimeError`。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/agents/deepen_agent.py" line="212" -->
```python
def _make_model_fallback() -> OpenAIModel:
    """按优先级尝试构造模型（2026-09-12：DeepSeek 主力，Kimi 因余额耗尽降备选）。"""
    attempts = (
        lambda: make_model(ModelProvider.DEEPSEEK, ModelTier.PRO),
        lambda: make_model(ModelProvider.KIMI, ModelTier.PRO),
        lambda: make_model(ModelProvider.GLM, ModelTier.PRO),
        lambda: make_model(ModelProvider.QWEN, ModelTier.FLASH),
    )
    failures: list[Exception] = []
```

- 事实：Deepen 初始化 fallback 顺序与 Verify 相同：DEEPSEEK/PRO → KIMI/PRO → GLM/PRO → QWEN/FLASH。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/agents/arbiter_agent.py" line="165" -->
```python
def _make_model_fallback() -> OpenAIModel:
    """按优先级尝试构造模型（GLM-5.3 优先 = 去相关第二票）。"""
    attempts = (
        lambda: make_model(ModelProvider.GLM, ModelTier.PRO),
        lambda: make_model(ModelProvider.KIMI, ModelTier.PRO),
        lambda: make_model(ModelProvider.DEEPSEEK, ModelTier.PRO),
        lambda: make_model(ModelProvider.DEEPSEEK, ModelTier.FLASH),
    )
    failures: list[Exception] = []
```

- 事实：Arbiter 初始化 fallback 顺序：GLM/PRO → KIMI/PRO → DEEPSEEK/PRO → DEEPSEEK/FLASH。
- P2 改写方式：不迁移。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/graph/pipeline.py" line="163" -->
```python
    def _model_for(self, stage: str):
        if self.stage_models is None:
            return self.model
        return self.stage_models.resolve(stage, self.model)
```

- 事实：Pipeline 的 `_model_for(stage)`：没有 `stage_models` 时返回共享 `self.model`（通常为 None，交给各 Agent 的初始化 fallback）；有则 `stage_models.resolve(stage, self.model)`（阶段专用优先，其次 shared model）。
- P2 改写方式：P2 适配层用同等规则选择逻辑模型（阶段→模型映射），但分析核心只保留阶段标识，不持有模型对象。
- 原语义可否保留：部分能（选择规则可保留为配置解析）。
- 不确定项：P2 是否支持四阶段不同模型。

<!--cite file="codeark/graph/pipeline.py" line="279" -->
```python
                scout_kwargs = {
                    "prompt_files": safe_files,
                    "agent0_findings": res.agent0_findings,
                    "fallback_model": (
                        self.stage_models.fallback("scout") if self.stage_models else None
                    ),
                }
                if self.memory_service is not None:
                    scout_kwargs["memory_prompt"] = memory_prompt
                res.hypothesis_set = await run_scout(
                    files, self._model_for("scout"), **scout_kwargs
                )
```

- 事实：Pipeline 只给 Scout 传 `fallback_model=self.stage_models.fallback("scout")`（无 stage_models 或非 scout 时为 None）；Scout 使用 `self._model_for("scout")`。Verify/Deepen/Arbiter 没有运行期模型级 fallback，只有初始化 fallback。
- P2 改写方式：P2 不应把 fallback 作为隐式端口行为；如需保留，仅作为编排层显式策略。
- 原语义可否保留：部分不能（fallback 受 P2 不重发约束）。
- 不确定项：是否需要保留 scout_fallback 这一特例。

### 3.3 并发、超时、重试、退避

#### 3.3.1 `StageTuning` 默认值、校验与环境变量

<!--cite file="codeark/models/routing.py" line="130" -->
```python
@dataclass(frozen=True, slots=True)
class StageTuning:
    """Loop-stage invocation tuning (verify/deepen run one call per item).

    ``*_concurrency`` caps simultaneous model calls per stage (1 = serial);
    ``*_delay`` spaces request start times (rate-limit politeness);
    ``*_timeout`` is the per-invoke watchdog for providers that hang past the
    client timeout. Defaults stay serial — enable concurrency only after a
    probe confirms the endpoint tolerates it (e.g. 2026-09-12 AMD free tier
    returned 503 no_available_workers at concurrency 2).
    """

    verify_concurrency: int = 1
    verify_delay: float = 1.0
    verify_timeout: float = 360.0
```

- 事实：`StageTuning` 默认值：`verify_concurrency=1`、`verify_delay=1.0`、`verify_timeout=360.0`；docstring 说明并发上限、请求启动错峰间隔、单次 invoke 看门狗超时；默认串行，因 2026-09-12 AMD 免费档并发 2 返回 503 `no_available_workers`。
- P2 改写方式：P2 为同步单次引擎，默认串行天然一致；`concurrency`/`delay` 不需要保留（串行循环等价于默认 1/1.0s，去掉 delay 不影响单次结果）。`per_invoke_timeout=360s` 是否保留为端口/调用方 deadline 由 P2 裁定。
- 原语义可否保留：部分能（默认串行行为可保持；并发/错峰与 360s 看门狗需端口裁定）。
- 不确定项：P2 端口超时字段与默认 deadline。

<!--cite file="codeark/models/routing.py" line="145" -->
```python
    deepen_concurrency: int = 1
    deepen_delay: float = 1.0
    deepen_timeout: float = 360.0
```

- 事实：`deepen_concurrency=1`、`deepen_delay=1.0`、`deepen_timeout=360.0`。
- P2 改写方式：同 verify；串行执行即可，delay/并发配置丢弃。
- 原语义可否保留：部分能（串行与超时语义见上）。
- 不确定项：无（超时默认同 3.3.1）。

<!--cite file="codeark/models/routing.py" line="149" -->
```python
    def __post_init__(self) -> None:
        for name in ("verify_concurrency", "deepen_concurrency"):
            try:
                value = int(getattr(self, name))
            except (TypeError, ValueError) as exc:
                raise ValueError(f"{name} must be an integer >= 1") from exc
            if value < 1:
                raise ValueError(f"{name} must be an integer >= 1")
            object.__setattr__(self, name, value)
```

- 事实：`concurrency` 字段在校验时转 `int`；非整数或 `<1` 抛 `ValueError(f"{name} must be an integer >= 1")`。
- P2 改写方式：不迁移 `StageTuning` 的并发字段（同步引擎无并发）；若保留配置校验，可复用同样约束。
- 原语义可否保留：部分不能（并发概念不适用）。
- 不确定项：无。

<!--cite file="codeark/models/routing.py" line="158" -->
```python
        for name in ("verify_delay", "deepen_delay"):
            try:
                value = float(getattr(self, name))
            except (TypeError, ValueError) as exc:
                raise ValueError(f"{name} must be a finite number >= 0") from exc
            if not math.isfinite(value) or value < 0:
                raise ValueError(f"{name} must be a finite number >= 0")
            object.__setattr__(self, name, value)
```

- 事实：`delay` 字段转 `float`，必须有限且 `>= 0`，否则 `ValueError`。
- P2 改写方式：delay 不适用，可直接删除。
- 原语义可否保留：不能（同步引擎无需错峰）。
- 不确定项：无。

<!--cite file="codeark/models/routing.py" line="166" -->
```python
        for name in ("verify_timeout", "deepen_timeout"):
            try:
                value = float(getattr(self, name))
            except (TypeError, ValueError) as exc:
                raise ValueError(f"{name} must be a finite number > 0") from exc
            if not math.isfinite(value) or value <= 0:
                raise ValueError(f"{name} must be a finite number > 0")
            object.__setattr__(self, name, value)
```

- 事实：`timeout` 字段转 `float`，必须有限且 `> 0`，否则 `ValueError`。
- P2 改写方式：如保留 timeout 配置，可沿用该约束；在 P2 中建议作为端口/适配层配置校验。
- 原语义可否保留：部分能（约束可保留，位置移到适配层）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="869" -->
```python
_STAGE_TUNING_ENV: dict[str, str] = {
    "verify_concurrency": "ARCA_VERIFY_MAX_CONCURRENCY",
    "verify_delay": "ARCA_VERIFY_INTER_CALL_DELAY",
    "verify_timeout": "ARCA_VERIFY_INVOKE_TIMEOUT",
    "deepen_concurrency": "ARCA_DEEPEN_MAX_CONCURRENCY",
    "deepen_delay": "ARCA_DEEPEN_INTER_CALL_DELAY",
    "deepen_timeout": "ARCA_DEEPEN_INVOKE_TIMEOUT",
}
_TUNING_INT_FIELDS = {"verify_concurrency", "deepen_concurrency"}
```

- 事实：tuning 环境变量名：`ARCA_VERIFY_MAX_CONCURRENCY`、`ARCA_VERIFY_INTER_CALL_DELAY`、`ARCA_VERIFY_INVOKE_TIMEOUT`、`ARCA_DEEPEN_MAX_CONCURRENCY`、`ARCA_DEEPEN_INTER_CALL_DELAY`、`ARCA_DEEPEN_INVOKE_TIMEOUT`；`verify_concurrency`/`deepen_concurrency` 按 int 解析，其余按 float。
- P2 改写方式：不迁环境变量读取；如 P2 保留 tuning，改由 `ConfigSnapshot` 字段注入。
- 原语义可否保留：不能（环境变量读取在核心被禁）。
- 不确定项：P2 是否保留并发/错峰配置（建议不保留）。

<!--cite file="codeark/models/factory.py" line="880" -->
```python
def make_stage_tuning_from_env() -> StageTuning:
    """Read verify/deepen loop tuning from ``ARCA_*`` variables.

    Unset variables keep the serial StageTuning defaults; invalid values raise
    with the variable name (never the value).
    """
    values: dict[str, int | float] = {}
    for field_name, env_name in _STAGE_TUNING_ENV.items():
        raw = _env_text(env_name)
        if raw is None:
            continue
        try:
            parsed = int(raw) if field_name in _TUNING_INT_FIELDS else float(raw)
        except (TypeError, ValueError) as exc:
            raise ValueError(f"{env_name} must be a number") from exc
```

- 事实：`make_stage_tuning_from_env()` 读取上述环境变量；未设置项保留串行默认值；解析失败抛 `ValueError(f"{env_name} must be a number")`（只含变量名不含值）。
- P2 改写方式：不迁移；tuning 配置由适配层/编排层提供，默认串行。
- 原语义可否保留：部分不能（默认串行可保留，环境变量读取不可）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="896" -->
```python
    try:
        return StageTuning(**values)
    except ValueError as exc:
        raise ValueError(f"invalid stage tuning: {exc}") from exc
```

- 事实：`StageTuning(**values)` 校验失败时包装为 `ValueError(f"invalid stage tuning: {exc}")`。
- P2 改写方式：若保留配置对象，错误包装可简化。
- 原语义可否保留：部分能（校验语义可借鉴）。
- 不确定项：无。

#### 3.3.2 端点超时（Endpoints）

<!--cite file="codeark/models/routing.py" line="15" -->
```python
@dataclass(frozen=True, slots=True)
class EndpointConfig:
    """Validated OpenAI-compatible endpoint settings.

    ``api_key`` is intentionally excluded from repr output so accidental debug
    logging cannot expose credentials.
    """

    model_id: str
    base_url: str
    api_key: str = field(repr=False)
    timeout: float = 180.0
    api_style: str = "chat_completions"
    tool_format: str = "standard_json"
    structured_output_support: str = "json_schema"
```

- 事实：`EndpointConfig.timeout` 默认 `180.0`（秒）；`api_key` 使用 `field(repr=False)` 从 repr 输出排除（防止调试日志泄露凭据），但仍参与 dataclass 的相等/哈希。
- P2 改写方式：`EndpointConfig` 可保留为适配层配置模型（stdlib dataclass）；若 P2 分析核心不持有凭据，`api_key` 应移至适配层私有配置而非核心配置。默认 timeout 180s 可作为端口配置默认值。
- 原语义可否保留：部分能（校验/默认值可保留；`api_key` 字段在核心不可保留）。
- 不确定项：P2 端口是否采用 180s 默认超时。

<!--cite file="codeark/models/routing.py" line="30" -->
```python
    reasoning_effort: str = "default"
    # Optional per-request output cap merged into chat-completions params
    # (llama.cpp n_predict / OpenAI max_tokens). None = server default.
    max_tokens: float | None = None
    # Optional sampling temperature merged into chat-completions params
    # (0.0-2.0). None = server default; low values stabilize recon/judging.
    temperature: float | None = None
```

- 事实：`reasoning_effort` 默认 `"default"`；`max_tokens` 与 `temperature` 默认均为 `None`（表示服务器默认）；注释说明 `max_tokens` 对应 llama.cpp `n_predict`/OpenAI `max_tokens`，`temperature` 取值 0.0–2.0。
- P2 改写方式：如 P2 端口支持这些采样参数，可作为 `ConfigSnapshot`/请求字段；不支持则忽略。默认 None 表示不传递。
- 原语义可否保留：部分能（默认 None 与取值范围可保留）。
- 不确定项：P2 是否暴露 max_tokens/temperature 字段。

<!--cite file="codeark/models/routing.py" line="67" -->
```python
        try:
            timeout = float(self.timeout)
        except (TypeError, ValueError) as exc:
            raise ValueError("timeout must be a finite number greater than 0") from exc
        if not math.isfinite(timeout) or timeout <= 0:
            raise ValueError("timeout must be a finite number greater than 0")
```

- 事实：`timeout` 必须可转 float、有限且 `> 0`，否则抛 `ValueError("timeout must be a finite number greater than 0")`。
- P2 改写方式：若 P2 保留超时配置，可原样复用该校验。
- 原语义可否保留：能（纯校验逻辑可保留在适配层）。
- 不确定项：无。

<!--cite file="codeark/models/routing.py" line="73" -->
```python
        if max_tokens is not None:
            try:
                max_tokens = float(max_tokens)  # type: ignore[assignment]
            except (TypeError, ValueError) as exc:
                raise ValueError("max_tokens must be a finite number greater than 0") from exc
            if not math.isfinite(max_tokens) or max_tokens <= 0:  # type: ignore[operator]
                raise ValueError("max_tokens must be a finite number greater than 0")
        if temperature is not None:
            try:
                temperature = float(temperature)  # type: ignore[assignment]
            except (TypeError, ValueError) as exc:
                raise ValueError("temperature must be a finite number within [0, 2]") from exc
            if not math.isfinite(temperature) or not 0 <= temperature <= 2:  # type: ignore[operator]
                raise ValueError("temperature must be a finite number within [0, 2]")
```

- 事实：`max_tokens` 非 None 时必须有限且 `> 0`；`temperature` 非 None 时必须有限且在 `[0, 2]`；否则对应 `ValueError`。
- P2 改写方式：如 P2 保留采样参数，可复用该范围校验。
- 原语义可否保留：能（纯校验逻辑可保留）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="487" -->
```python
_ARCA_STAGES = ("scout", "verify", "deepen", "arbiter")
_ARCA_REQUIRED_FIELDS = ("MODEL", "BASE_URL", "API_KEY")
_ARCA_ALL_FIELDS = (*_ARCA_REQUIRED_FIELDS, "TIMEOUT")
_ARCA_DEFAULT_TIMEOUT = 180.0
```

- 事实：legacy 配置阶段数组 `("scout","verify","deepen","arbiter")`，必填字段 `MODEL`/`BASE_URL`/`API_KEY`，额外 `TIMEOUT`；默认超时 `180.0`。
- P2 改写方式：阶段名可保留为逻辑阶段；默认 180s 可作为适配层默认超时；字段集合由 P2 端口配置 schema 决定。
- 原语义可否保留：部分能（阶段名与 180s 默认值可保留）。
- 不确定项：P2 配置字段集合。

<!--cite file="codeark/models/factory.py" line="450" -->
```python
            timeout=180.0 if timeout is None else timeout,
```

- 事实：`make_openai_compatible_model` 在单独参数路径下，`timeout=None` 时默认 180.0。
- P2 改写方式：作为适配层默认超时参考。
- 原语义可否保留：能（数值可保留在适配层）。
- 不确定项：无。

#### 3.3.3 Agent 侧超时/重试/退避（由 routing/factory 的 timeout 配置驱动）

<!--cite file="codeark/agents/verify_agent.py" line="43" -->
```python
_VERIFY_RETRY_BACKOFF = 5.0  # 单假设调用失败后的退避秒数（模块级常量，单测可monkeypatch）
```

- 事实：Verify 单假设调用失败后的退避常量 `_VERIFY_RETRY_BACKOFF = 5.0` 秒（模块级，可被单测 monkeypatch）。
- P2 改写方式：同步端口无自动重发；该退避重试应删除，或由 P2 编排层显式重试策略承接（且需遵守 UNKNOWN 不重发）。保留 5s 常量对同步引擎无意义。
- 原语义可否保留：不能（与不自动重发规则冲突；无 async sleep）。
- 不确定项：P2 是否允许显式重试一次及退避策略归属。

<!--cite file="codeark/agents/verify_agent.py" line="686" -->
```python
    for attempt in range(2):  # 超时/瞬时故障退避重试一次
        try:
            result = await _aio.wait_for(
                agent.invoke_async(prompt),
                timeout=per_invoke_timeout,
            )
            last_exc = None
            break
        except Exception as exc:
            last_exc = exc
            if attempt == 0:
```

- 事实：Verify `_verify_one` 对单假设调用最多尝试 2 次（超时/瞬时异常重试一次），每次用 `asyncio.wait_for(..., timeout=per_invoke_timeout)` 硬看门狗；`per_invoke_timeout` 默认 360.0（见 `run_verify_split` 签名第 930 行）。
- P2 改写方式：同步端口由 `ModelGatewayPort.complete()` 单次完成；超时/异常按 P2 语义记 UNKNOWN（响应丢失不重发）或由编排层显式发起新 attempt。`asyncio.wait_for` 改为同步调用方/端口超时控制。
- 原语义可否保留：不能（自动重试与 async 看门狗不可保真）。
- 不确定项：P2 是否要求“超时重试一次”这一行为；若要求，需按 attempt 账本显式编排。

<!--cite file="codeark/agents/verify_agent.py" line="697" -->
```python
                # peg-native = llama.cpp 侧 Harmony 解析器整轮拒绝；已知诱因是
                # 单轮多个工具调用。重试时收紧工具使用，给解析器一次干净机会。
                if "peg-native" in str(exc):
                    prompt = base_prompt + (
                        "\n\n【格式修复】上一轮输出未通过服务端 PEG 解析（常见原因="
                        "单轮多个工具调用）。本轮只允许一次工具调用；预跑结果已足够时"
                        "直接输出结构化裁决，不要重复调用工具。"
                    )
                await _aio.sleep(_VERIFY_RETRY_BACKOFF)
```

- 事实：当异常文本含 `"peg-native"` 时，重试 prompt 追加“格式修复”指令（限制一次工具调用）；无论是否命中，第 0 次失败后 `await _aio.sleep(5.0)`。
- P2 改写方式：`peg-native` 是 llama.cpp Harmony 解析器特有故障，P2 无此故障模型 → 对应提示词分支删除；“单轮一次工具调用”的约束若 P2 无 agentic 工具循环则无意义。退避 sleep 删除。
- 原语义可否保留：不能（llama.cpp 特有 + async sleep）。
- 不确定项：无。

<!--cite file="codeark/agents/verify_agent.py" line="708" -->
```python
    if (result is None and retry_agent is not None and last_exc is not None
            and "peg-native" in str(last_exc)):
        no_tool_prompt = (
            "【无工具兜底】上一轮输出未通过服务端 PEG 解析，且带工具重试仍失败。"
            "本次禁止调用任何工具：只根据下方数据块直接输出单个 JSON 对象，"
            "不要代码围栏、不要任何前后缀。\n"
            + data_block
        )
```

- 事实：Verify 在两次失败且异常含 `"peg-native"` 时，改用无工具 `retry_agent` 做一次“纯 JSON”兜底调用（`tools_enabled=False, structured=False`，见 974–977 行构造）。
- P2 改写方式：P2 端口无工具/structured 开关与 PEG 故障；该兜底分支丢弃。若 P2 端口支持，可将“纯文本 JSON”作为提示词/解析策略，但不应是对同一失败传输的隐式重发（UNKNOWN 不重发）。
- 原语义可否保留：不能。
- 不确定项：P2 是否需要“纯 JSON 解析重试”策略。

<!--cite file="codeark/agents/verify_agent.py" line="740" -->
```python
    # 契约修复重试：只在有 id 基准时触发；明确告知模型必须原样输出 id。
    if expected and contract_error:
        repair_prompt = base_prompt + (
            "\n\n【契约修复】你上一次裁决不符合输出契约：" + contract_error + "。"
            f"本次只裁决 {expected}，hypothesis_id 必须原样输出 \"{expected}\"，"
            "不得省略、不得改写为其他假设的 id。"
        )
        repair_agent = retry_agent if (used_no_tools and retry_agent is not None) else agent
```

- 事实：Verify 在结构化结果存在但契约错误（如 `hypothesis_id` 缺失/不符）时，最多再进行一次“契约修复”模型调用（第 740–752 行），必要时再转无工具兜底（第 756–792、806–832 行）。
- P2 改写方式：P2 若需保留，应作为显式的第二次逻辑调用（新 request_id）由编排层发起，不能隐藏在解析层；或直接降级记录（原项目也有 degraded 记录）。
- 原语义可否保留：部分不能（契约修复逻辑可借鉴，自动再次调用需重定语义）。
- 不确定项：P2 是否保留格式/契约修复调用（第 8 节）。

<!--cite file="codeark/agents/deepen_agent.py" line="319" -->
```python
    try:
        result = await asyncio.wait_for(
            agent.invoke_async(
                "请对数据块中的 CONFIRMED 漏洞推演攻击链，严格按系统提示的 JSON 模板输出"
                "单个 JSON 对象。\n" + data_block
            ),
            timeout=per_invoke_timeout,
        )
    except Exception as exc:
        return None, f"[invoke error] {exc}"
```

- 事实：Deepen 单链调用使用 `asyncio.wait_for(..., timeout=per_invoke_timeout)`（`run_deepen` 默认 `per_invoke_timeout=360.0`，第 378 行）；异常被吞掉并返回 `(None, "[invoke error] ...")`，由调用方降级占位。
- P2 改写方式：同步端口调用不再用 `asyncio.wait_for`；超时/异常由端口/编排层按 P2 语义处理（超时记 UNKNOWN 或显式 attempt），不能吞掉错误继续自动重发。
- 原语义可否保留：部分不能（降级占位可保留；异常吞掉/自动修复语义需重写）。
- 不确定项：P2 超时记录的 UNKNOWN 如何驱动后续占位链。

<!--cite file="codeark/agents/deepen_agent.py" line="340" -->
```python
    # 一次性回炉：让模型把自己的输出改写成严格 JSON（只转格式，不改内容）
    try:
        fix = await asyncio.wait_for(
            agent.invoke_async(
                "请把下面这段攻击链分析改写成严格 JSON 对象。只转格式，不得增删内容，"
                "不要代码围栏与任何解释。字段必须是：\n"
                '{"preconditions": ["..."], "lateral_moves": ["..."], '
                '"impact": "...", "remediation": "..."}\n\n'
                "原始分析：\n" + raw[:6000]
            ),
            timeout=per_invoke_timeout,
        )
    except Exception as exc:
        return None, raw + f"\n[repair invoke error] {exc}"
```

- 事实：Deepen 解析失败后有一次“回炉”模型调用（第 341–351 行），要求把原始输出改写成严格 JSON，`raw[:6000]` 作为输入；回炉也失败则返回 `None` 并由调用方生成占位链。
- P2 改写方式：如 P2 保留格式修复，应由编排层显式发起第二次（新 request_id）调用；否则删除，解析失败直接确定性降级占位。
- 原语义可否保留：部分不能（需显式 attempt；依赖 strands 多轮调用）。
- 不确定项：是否保留格式修复调用（第 8 节）。

<!--cite file="codeark/agents/arbiter_agent.py" line="188" -->
```python
    attack_chains: list[AttackChain],
    model: OpenAIModel | None = None,
    max_attempts: int = 2,
) -> FinalReport:
    """汇总三源做合议，返回最终定稿。

    三源都是模型从不可信内容加工的中间产物 → 整体再过隔离层进数据边界。
    失败披露：重试 max_attempts 次仍不可用 → 确定性兜底定稿（conclusion 里
    写明原因），绝不静默返回空 findings。
    """
```

- 事实：`run_arbiter(..., max_attempts=2)`：合议调用失败/不可用最多尝试 2 次，仍失败则走确定性兜底定稿（`_deterministic_fallback_report`）；docstring 声明“绝不静默返回空 findings”。
- P2 改写方式：`max_attempts=2` 的自动重试与 UNKNOWN 不重发冲突；P2 可保留“失败后确定性兜底定稿”的降级语义，但重试需改为显式策略或删除。
- 原语义可否保留：部分不能（确定性兜底可保留；自动重试不可）。
- 不确定项：P2 是否允许对 arbiter 显式重试一次。

<!--cite file="codeark/agents/arbiter_agent.py" line="215" -->
```python
    for attempt in range(1, max_attempts + 1):
        try:
            result = await agent.invoke_async(prompt)
```

- 事实：Arbiter 通过 `for attempt in range(1, max_attempts + 1)` 循环调用 `await agent.invoke_async(prompt)`（默认最多 2 次）。
- P2 改写方式：同步端口单次调用 + 编排层可选显式新 attempt；否则直接落到确定性兜底。
- 原语义可否保留：不能（自动循环重试）。
- 不确定项：无。

### 3.4 所有网络、子进程、文件读写、环境变量读取的使用点

在 `routing.py` 中：**无**网络、无子进程、无文件读写、无环境变量读取（仅 stdlib 导入与纯计算/正则；见 `routing.py` 第 1–7 行卡片）。

在 `factory.py` 中：

| 类型 | 行号 | 内容 |
|---|---|---|
| 环境变量读取 | 210 | `os.getenv("CODERISK_KEY_DIR", "")` |
| 文件读取 | 213–215 | `Path(key_dir) / filename` + `read_text(encoding="utf-8-sig")` |
| 环境变量读取 | 243 | `os.environ.get(env_name, "").strip()`（`get_key`） |
| 环境变量读取 | 373 | `os.environ.get(model_env, "").strip()`（LOCAL_STEP/NEMO model） |
| 环境变量读取 | 375 | `os.environ.get(url_env, "").strip()`（LOCAL_STEP/NEMO base_url） |
| 环境变量读取 | 555 | `os.environ.get(name)`（`_env_text`，被下列各处调用） |
| 环境变量存在性检查 | 730 | `any(name in os.environ for name in stage_names.values())` |
| 环境变量读取 | 789 / 803–804 / 819–845 | `ARCA_DEPLOYMENT`、`ARCA_SCOUT_PRIMARY_API_KEY`、`ARCA_SCOUT_FALLBACK_API_KEY`、`ARCA_MODEL/BASE_URL/API_KEY/TIMEOUT` 等 |
| 环境变量存在性检查 | 820 | `any(name in os.environ for name in shared_names.values())` |
| 网络 | 21、377–388、402–484 | 仅通过 strands 构造客户端（`client_args` 含 base_url/api_key/timeout）；文件内无直接 socket/requests/httpx/http 调用；docstring 声明构造不发起网络请求 |
| 子进程 | 无 | `grep subprocess` 无命中 |
| 文件写入 | 无 | `grep write/open/write_text` 无命中 |
| async | 无 | 两文件均无 `async`/`await` |
| 日志 | 17、49 | `logging.getLogger("strands.models.openai").setLevel(logging.ERROR)` |
| 第三方库 | 21、24、26、23 | `strands.models`（OpenAIModel/OpenAIResponsesModel）、`.local_step.LocalStepModel`、`.xml_model.XMLToolCallModel`、`..report_lang.is_en` |
| 运行时补丁 | 52–88 | `_patch_strands_tool_choice_for_llamacpp()` 在 import 时改写 `OpenAIModel._format_request_tool_choice` |

<!--cite file="codeark/models/factory.py" line="52" -->
```python
def _patch_strands_tool_choice_for_llamacpp() -> None:
    """把 strands 的 dict 形态 tool_choice 改写为 llama.cpp 能吃的字符串形态。

    llama.cpp 的 OpenAI 兼容层只接受字符串 tool_choice（auto/required/none）。
    strands 在 structured_output 场景（arbiter 的 FinalReport、scout 的
    HypothesisSet 等）会用 ``{"tool": {"name": ...}}`` 强制指定工具，
    ``OpenAIModel._format_request_tool_choice`` 把它格式化成
    ``{"type":"function","function":{"name":...}}``；llama-server 不认该类型，
    记 ``W Wrong type supplied for parameter 'tool_choice', using default value``
    并**静默回落 auto**（2026-11-02 srv_gemma.log 34 次实证，对应
    strands/event_loop.py:547/697 传参路径）。回落后果="必须调用该工具"的约束失效，
    模型可能改吐纯文本、解析失败走重试/兜底。

    单工具场景下 "required" 与"指定该工具"语义等价，故把 dict 形态改写为
    "required"（auto/any/None 分支保持原样）。本地 strands 1.54 与钉版的 1.56
```

- 事实：`factory.py` 在 import 时通过 `_patch_strands_tool_choice_for_llamacpp()` 猴子补丁 `strands.models.openai.OpenAIModel._format_request_tool_choice`，把 dict 形态 `tool_choice` 改成 `"required"`（针对 llama.cpp 只接受字符串 tool_choice 的行为）。
- P2 改写方式：不迁移；P2 零第三方依赖、无 strands、无工具调用协议，该补丁整体丢弃。
- 原语义可否保留：不能（strands 内部类补丁 + llama.cpp 特定行为）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="84" -->
```python
    _patched._arca_llamacpp_patched = True  # type: ignore[attr-defined]
    OpenAIModel._format_request_tool_choice = classmethod(_patched)


_patch_strands_tool_choice_for_llamacpp()
```

- 事实：补丁带有 `_arca_llamacpp_patched` 幂等标记，并在模块 import 时立即执行（第 88 行）；`factory.py` 顶部同时设置 `strands.models.openai` logger 级别为 ERROR（第 49 行）。
- P2 改写方式：全部删除；P2 不需要在 import 时修改第三方库。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="49" -->
```python
logging.getLogger("strands.models.openai").setLevel(logging.ERROR)
```

- 事实：`factory.py` 导入时把 `strands.models.openai` logger 设为 ERROR，用于压制 reasoningContent warning。
- P2 改写方式：不迁移；P2 无 strands logger。
- 原语义可否保留：不能。
- 不确定项：无。

### 3.5 `redact_error` 完整逻辑与签名

<!--cite file="codeark/models/routing.py" line="176" -->
```python
def redact_error(error: BaseException | str, *secrets: str) -> str:
    """Return a short error string without credentials or authorization headers."""
    text = str(error)
    for secret in secrets:
        if secret:
            text = text.replace(secret, "[REDACTED]")
    import re

    text = re.sub(r"(?i)(bearer\s+)[^\s,;]+", r"\1[REDACTED]", text)
    text = re.sub(r"(?i)(api[_ -]?key\s*[=:]\s*)[^\s,;]+", r"\1[REDACTED]", text)
    text = re.sub(r"\b(?:sk|ak|org)-[A-Za-z0-9_\-]{8,}", "[REDACTED]", text)
    return text[:1000]
```

- 事实：签名 `redact_error(error: BaseException | str, *secrets: str) -> str`。逻辑：
  1. `text = str(error)`；
  2. 对每个非空 `secret` 做字面量全局替换为 `[REDACTED]`（先于正则）；
  3. 函数内 `import re`（仅标准库）；
  4. 正则一（忽略大小写）：`(bearer\s+)[^\s,;]+` → 保留 `"Bearer "` 前缀，token 替换为 `[REDACTED]`；
  5. 正则二（忽略大小写）：`(api[_ -]?key\s*[=:]\s*)[^\s,;]+` → 保留 `api key=`/`api_key:` 等前缀，值替换为 `[REDACTED]`；
  6. 正则三：`\b(?:sk|ak|org)-[A-Za-z0-9_\-]{8,}` → 整体替换为 `[REDACTED]`（覆盖 `sk-`/`ak-`/`org-` 后至少 8 位字母数字下划线连字符）；
  7. 截断返回前 1000 个字符。
- 事实：模块顶层导入仅 `math`、`dataclasses`、`typing`、`urllib.parse`（`routing.py` 第 4–7 行）以及函数内 `re`；**只用标准库，不联网、不读文件、不读环境变量、无子进程、无 async、无第三方依赖**，也不依赖模块内其他符号（只用正则与字符串方法）。
- P2 改写方式：可**原样迁移**到目标仓 `redact.py`（函数体逐字保留即可）；调用方继续在错误日志/降级原因处调用。注意：它不是 quarantine（只脱敏凭据样式，不隔离提示注入），不能把错误/模型输出文本当作安全边界；若其输出还要进入 prompt 或报告，仍需按 P2 规则处理（数据块/quarantine 或仅日志）。
- 原语义可否保留：能（完整函数可原样保留；仅需确保调用点不把未脱敏文本拼进 prompt）。潜在差异：`redact_error` 会吞掉原异常类型信息（只返回字符串），`str(error)` 可能包含未匹配的密钥形态，且截断 1000 字符；这些是原行为，可原样继承。
- 不确定项：目标仓是否要求与现有脱敏统一（`[REDACTED]` 标记/1000 字截断是否保留）；第 8 节列出。

补充：`scout_agent.py` 第 266/280/284/295 行与 `pipeline.py` 多处调用 `redact_error`（`str(result)[:300]` 也被传入），说明其输入包含**上游模型输出节选**（非仅异常），见 3.6 与 4。

### 3.6 被各 Agent 与 pipeline 实际 import 使用的符号与使用位置

**`factory.py` 的 `__all__`**：

<!--cite file="codeark/models/factory.py" line="28" -->
```python
__all__ = [
    "EndpointConfig",
    "ModelProvider",
    "ModelTier",
    "StageModels",
    "StageTuning",
    "get_key",
    "make_model",
    "make_openai_compatible_model",
    "make_stage_models_from_env",
    "make_stage_tuning_from_env",
    "model_init_failure_summary",
]
```

- 事实：`factory.py` 公开导出 `EndpointConfig`、`ModelProvider`、`ModelTier`、`StageModels`、`StageTuning`、`get_key`、`make_model`、`make_openai_compatible_model`、`make_stage_models_from_env`、`make_stage_tuning_from_env`、`model_init_failure_summary`（其中 `EndpointConfig`/`StageModels`/`StageTuning` 从 `routing.py` 重新导出）。
- P2 改写方式：除 `redact_error` 外不迁移；若 P2 需要配置校验类型，可另写 stdlib dataclass。
- 原语义可否保留：部分不能（导出面整体为 strands/环境变量体系服务）。
- 不确定项：无。

**`routing.py` 的 `__all__`**：

<!--cite file="codeark/models/routing.py" line="9" -->
```python
__all__ = ["EndpointConfig", "StageModels", "StageTuning", "redact_error"]
```

- 事实：`routing.py` 公开导出 4 个符号；其中只有 `redact_error` 被 Agent/pipeline 实际使用；`StageModels`/`StageTuning` 仅 pipeline 类型标注与参数对象使用；`EndpointConfig` 仅 factory 内部（及测试）使用。
- P2 改写方式：`redact_error` 原样迁至 `redact.py`；`StageModels`/`StageTuning`/`EndpointConfig` 由适配层或配置模块按需重写。
- 原语义可否保留：能（`redact_error`）；其余为部分/按需。
- 不确定项：无。

**Agent 与 pipeline 使用点汇总**：

| 使用方 | import 的符号（文件:行） | 使用位置（行） | 用途 |
|---|---|---|---|
| `codeark/models/__init__.py` | `factory` 的 `EndpointConfig`,`ModelProvider`,`ModelTier`,`StageModels`,`get_key`,`make_model`,`make_openai_compatible_model`,`make_stage_models_from_env`（1–10） | 13–20 重导出 | 包级再导出 |
| `codeark/agents/scout_agent.py` | `make_model`,`model_init_failure_summary`,`ModelProvider`,`ModelTier`（factory，22–27）；`redact_error`（routing，28） | `make_model` 199–201；`model_init_failure_summary` 209；`redact_error` 266、280、284、295 | 初始化 fallback 链、失败摘要、错误脱敏打印 |
| `codeark/agents/verify_agent.py` | `make_model`,`model_init_failure_summary`,`ModelProvider`,`ModelTier`（factory，19–24） | `make_model` 163–166；`model_init_failure_summary` 174 | 初始化 fallback 链、失败摘要（未用 `redact_error`） |
| `codeark/agents/deepen_agent.py` | `make_model`,`model_init_failure_summary`,`ModelProvider`,`ModelTier`（factory，25–30） | `make_model` 215–218；`model_init_failure_summary` 226 | 初始化 fallback 链、失败摘要（有自有 `_CRED_RE`/`_redact_creds`，第 363–367 行） |
| `codeark/agents/arbiter_agent.py` | `make_model`,`model_init_failure_summary`,`ModelProvider`,`ModelTier`（factory，22–27） | `make_model` 168–171；`model_init_failure_summary` 179 | 初始化 fallback 链、失败摘要 |
| `codeark/graph/pipeline.py` | `make_stage_tuning_from_env`（factory，28）；`StageModels`,`StageTuning`,`redact_error`（routing，29） | `StageModels`/`StageTuning` 150–151、482；`make_stage_tuning_from_env` 158；`StageModels.resolve` 166；`StageModels.fallback` 283；`StageTuning.*` 338–340、375–377；`redact_error` 255、278、292–293、321、326、343–344、364、380–381、400–401、405 | 类型标注、tuning 读取、四阶段选模、scout fallback、错误脱敏 |
| `codeark/cli.py` | `make_stage_models_from_env`（44） | 137 | 构建 pipeline 的 stage_models（非 Agent/pipeline 本文件，但为实际调用方） |
| `codeark/dashboard.py` | `make_stage_models_from_env`（31） | 145 | 同上（dashboard 非本次范围，仅记录） |

未在 `codeark/agents/` 与 `codeark/graph/pipeline.py` 中使用的 factory/routing 符号：`EndpointConfig`（直接）、`get_key`、`make_openai_compatible_model`、`make_glm_flash`/`make_kimi_pro`/`make_deepseek_flash`/`make_qwen_flash`/`make_amd_flash`、`model_name`、`list_models`、`_MODEL_MAP`、`_REMOTE_ROUTE_DEFAULTS`、`_LOCAL_ROUTE_DEFAULTS`、`_STAGE_TUNING_ENV` 等（仅内部或测试使用）。`make_model` 在四个 Agent 的初始化 fallback 中被直接调用；`make_stage_models_from_env` 在 cli/dashboard 中调用；`make_stage_tuning_from_env` 在 pipeline 中调用。

<!--cite file="codeark/agents/scout_agent.py" line="22" -->
```python
from codeark.models.factory import (
    make_model,
    model_init_failure_summary,
    ModelProvider,
    ModelTier,
)
from codeark.models.routing import redact_error
```

- 事实：Scout 同时从 `factory` import 4 个符号、从 `routing` import `redact_error`（第 28 行）。
- P2 改写方式：P2 中 Agent 迁移时，模型构造符号全部删除，只保留 `redact_error`（迁至 `redact.py` 后改 import 路径）；初始化 fallback 链删除或改配置查找。
- 原语义可否保留：部分不能（`redact_error` 可保留，其余为 strands/配置体系服务）。
- 不确定项：无。

<!--cite file="codeark/agents/verify_agent.py" line="19" -->
```python
from codeark.models.factory import (
    make_model,
    model_init_failure_summary,
    ModelProvider,
    ModelTier,
)
```

- 事实：Verify 只从 `factory` import 上述 4 个符号，不 import `routing.redact_error`。
- P2 改写方式：同 Scout，初始化 fallback 链与 `model_init_failure_summary` 删除/由适配层配置校验替代。
- 原语义可否保留：不能（P2 无多模型初始化 fallback）。
- 不确定项：无。

<!--cite file="codeark/agents/deepen_agent.py" line="25" -->
```python
from codeark.models.factory import (
    make_model,
    model_init_failure_summary,
    ModelProvider,
    ModelTier,
)
```

- 事实：Deepen 只从 `factory` import 上述 4 个符号；其错误脱敏使用自有的 `_CRED_RE = re.compile(r"\b(?:sk|ak|org)-[A-Za-z0-9_]{8,}")`（第 363 行，与 routing 的 `redact_error` 正则不同：不含 `-` 且替换为 `[REDACTED-CREDENTIAL]`）。
- P2 改写方式：Deepen 迁移时删掉 factory import；如 P2 统一用 `redact_error`，可替换自有 `_redact_creds`（需确认标记与字符集差异）。
- 原语义可否保留：部分不能（factory 部分不能；自有脱敏可选择统一到 `redact.py`）。
- 不确定项：是否统一 Deepen 自有脱敏与 `redact_error`（见第 8 节）。

<!--cite file="codeark/agents/arbiter_agent.py" line="22" -->
```python
from codeark.models.factory import (
    make_model,
    model_init_failure_summary,
    ModelProvider,
    ModelTier,
)
```

- 事实：Arbiter 只从 `factory` import 上述 4 个符号，不 import `routing.redact_error`。
- P2 改写方式：初始化 fallback 链与 `model_init_failure_summary` 删除/由适配层配置校验替代。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/graph/pipeline.py" line="28" -->
```python
from codeark.models.factory import make_stage_tuning_from_env
from codeark.models.routing import StageModels, StageTuning, redact_error
```

- 事实：Pipeline 从 `factory` import `make_stage_tuning_from_env`，从 `routing` import `StageModels`、`StageTuning`、`redact_error`。
- P2 改写方式：`redact_error` 改从 `redact.py` import；`StageModels`/`StageTuning` 类型与 tuning 构造改由 P2 配置/adapter 提供（`make_stage_tuning_from_env` 删除，不再读环境变量）。
- 原语义可否保留：部分能（`redact_error` 保留；tuning 配置需重新设计）。
- 不确定项：P2 是否需要 StageTuning 对应配置对象。

<!--cite file="codeark/graph/pipeline.py" line="150" -->
```python
        stage_models: StageModels | None = None,
        tuning: StageTuning | None = None,
        hypothesis_gate: Callable[[Any, list[dict]], Any] | None = None,
        memory_service: Any | None = None,
    ) -> None:
        self.model = model  # None → 各节点用默认免费模型
        self.stage_models = stage_models
        # verify/deepen 循环调用调优：缺省从 ARCA_*_MAX_CONCURRENCY 等环境变量读取
        self.tuning = tuning if tuning is not None else make_stage_tuning_from_env()
        self.hypothesis_gate = hypothesis_gate
        self.memory_service = memory_service
        self.dry = dry
```

- 事实：`CodeRiskGraph.__init__` 接受 `stage_models: StageModels | None` 与 `tuning: StageTuning | None`；未显式传 `tuning` 时调用 `make_stage_tuning_from_env()`（从 `ARCA_*` 环境变量读取，默认串行）。
- P2 改写方式：P2 移除环境变量默认读取；如需 tuning，通过构造参数/`ConfigSnapshot` 显式传入；同步引擎下建议删除并发/延迟字段，仅保留可能的 timeout/deadline 配置。
- 原语义可否保留：部分不能（显式注入可保留；环境变量默认读取不可）。
- 不确定项：P2 是否需要 tuning 对象。

<!--cite file="codeark/graph/pipeline.py" line="336" -->
```python
                res.verifications = await run_verify_split(
                    verify_hypothesis_set, files, self._model_for("verify"), prompt_files=safe_files,
                    inter_call_delay=self.tuning.verify_delay,
                    max_concurrency=self.tuning.verify_concurrency,
                    per_invoke_timeout=self.tuning.verify_timeout,
                )
```

- 事实：Pipeline 将 `tuning.verify_delay`/`verify_concurrency`/`verify_timeout` 传给 `run_verify_split`；后者用 `asyncio.Semaphore`、`asyncio.sleep` 和 `asyncio.wait_for` 实现。
- P2 改写方式：同步单次引擎改为串行循环；`delay`/`concurrency` 删除；`per_invoke_timeout` 若端口不支持则由调用方/线程超时或适配层负责，超时记 UNKNOWN 不自动重发。
- 原语义可否保留：不能（async 并发/错峰不可保真；串行默认行为一致）。
- 不确定项：P2 是否要求保留 360s 看门狗超时。

<!--cite file="codeark/graph/pipeline.py" line="373" -->
```python
                res.attack_chains = await run_deepen(
                    confirmed, files, self._model_for("deepen"), prompt_files=safe_files,
                    inter_call_delay=self.tuning.deepen_delay,
                    max_concurrency=self.tuning.deepen_concurrency,
                    per_invoke_timeout=self.tuning.deepen_timeout,
                )
```

- 事实：Pipeline 将 `tuning.deepen_delay`/`deepen_concurrency`/`deepen_timeout` 传给 `run_deepen`，同样以 async 并发/错峰/看门狗实现。
- P2 改写方式：同步串行循环；删除 delay/concurrency；timeout 交给端口/适配层。
- 原语义可否保留：不能（async 并发不可保真；串行默认一致）。
- 不确定项：无（同 verify）。

<!--cite file="codeark/graph/pipeline.py" line="395" -->
```python
                res.final_report = await run_arbiter(
                    verify_hypothesis_set, res.verifications, res.attack_chains,
                    self._model_for("arbiter"),
                )
```

- 事实：Pipeline 用 `self._model_for("arbiter")` 调 `run_arbiter`，无运行期 fallback_model 参数；失败由 arbiter 内部重试/确定性兜底与 pipeline 外层兜底承接（第 399–406 行）。
- P2 改写方式：改为同步调用端口；保留“arbiter 失败 → 确定性兜底报告”的降级语义（按 P2 schema 重写）。
- 原语义可否保留：部分能（确定性兜底可保留，自动重试不可）。
- 不确定项：无。

<!--cite file="codeark/graph/pipeline.py" line="292" -->
```python
                res.node_errors["scout"] = f"{type(exc).__name__}: {redact_error(exc)}"
                print(f"[Pipeline] ⚠ Scout failed, degrading to rule-baseline hypotheses: {redact_error(exc)}" if is_en() else f"[Pipeline] ⚠ Scout 失败，降级为规则基线假设: {redact_error(exc)}")
```

- 事实：Pipeline 在多个阶段失败时把 `f"{type(exc).__name__}: {redact_error(exc)}"` 写入 `res.node_errors[...]` 并打印；`redact_error` 是防止凭据进入错误/日志/降级原因的统一出口（第 255、278、321、326、343–344、364、380–381、400–401、405 行）。
- P2 改写方式：迁移 `redact_error` 到 `redact.py` 并在 P2 的降级原因/日志处同样使用；但 `node_errors` 若进入报告/提示词，文本仍须按 P2 quarantine 规则处理（`redact_error` 只脱敏密钥样式，不隔离注入）。
- 原语义可否保留：能（脱敏函数原样保留；调用位置按 P2 的降级字段调整）。
- 不确定项：P2 的 `node_errors` 字段是否进入最终报告/提示词。

### 3.7 对目标环境而言：哪些必须由同步端口/适配层承接、哪些可直接不要

**必须由同步端口或适配层承接**：

1. **模型构造与参数映射**：`model_id`、`base_url`、`api_key`、`timeout`、`max_tokens`、`temperature`、`reasoning_effort`、`api_style`、`tool_format`、`structured_output_support` 的解析与到 P2 `ModelCallRequest` 的映射；全部在适配层完成，分析核心只传逻辑阶段/模型标识与通用请求字段。
2. **四阶段路由（逻辑层面）**：`scout/verify/deepen/arbiter` → 逻辑模型/后端的映射，由 `ConfigSnapshot` 或适配层配置提供；阶段名可作为核心内的逻辑标签保留，具体 provider 端点不进入核心。
3. **凭据注入**：`get_key`/`_ENV_KEY`/`CODERISK_KEY_DIR`/密钥文件解析全部移入适配层；核心禁止 `os.environ` 取凭据、禁止文件读取。凭据错误可保留“只报 provider 与类别、不暴露路径/变量名”的脱敏原则。
4. **超时/截止时间**：`EndpointConfig.timeout`（默认 180s）、`ARCA_<STAGE>_TIMEOUT`、`StageTuning` 的 360s per-invoke 看门狗等，须由同步端口/适配层的 deadline 配置或调用方超时承接；超时/响应丢失按 P2 记 `UNKNOWN`，不自动重发（`ModelGatewayPort.complete()` 单次同步）。
5. **响应丢失/超时语义**：原来 agent 侧的自动重试/退避/兜底调用不能藏入端口；端口必须如实返回 UNKNOWN/错误结果，由编排层决定降级或显式新 attempt。
6. **错误脱敏**：`redact_error` 函数原样迁至 `redact.py`，在适配层/编排层的错误与降级字段中使用；若错误文本/上游模型输出还要进入 prompt，必须经 quarantine 数据块（`redact_error` 不能替代 quarantine）。
7. **结构化输出/JSON 解析**：P2 无 strands/pydantic，原 `structured_output_support`（`json_schema`/`json_object`）与 SDK 校验需改为提示词 + 手写 JSON 校验（stdlib dataclass），由核心解析层/适配层承接。
8. **降级占位与失败披露**：Scout 失败退化规则基线、Verify 单条失败/SDK解析失败降级 UNCERTAIN、Deepen 解析失败占位链 + `ChainList.failures` 计数、Arbiter 确定性兜底报告等确定性降级语义应保留在核心；但应使用 P2 自己的 schema/字段，不能依赖 pydantic 或 strands 异常。

**可以直接不要**：

1. `_patch_strands_tool_choice_for_llamacpp`、`strands.models.openai` logger 调整、strands `OpenAIModel`/`OpenAIResponsesModel` 构造。
2. `LocalStepModel`、`XMLToolCallModel` 分支及 `tool_format` 的 XML 包装；`api_style="responses"` 分支。
3. `_MODEL_MAP`、`make_model`、`make_glm_flash`/`make_kimi_pro`/`make_deepseek_flash`/`make_qwen_flash`/`make_amd_flash`、`ModelProvider`/`ModelTier` 枚举（除非适配层需要保留名称）。
4. `get_key`、`_extract_key`、`_read_key`、`_ENV_KEY`、`CODERISK_KEY_DIR` 与所有密钥文件映射。
5. 所有 `ARCA_*` 环境变量读取、`ARCA_DEPLOYMENT=local` 本地 llama-server 拓扑（127.0.0.1:8081/8085/8083/8084；legacy 8080/8000）、本地占位 key `"local"`。
6. `StageTuning` 的 `verify_concurrency`/`deepen_concurrency`/`verify_delay`/`deepen_delay` 及 `make_stage_tuning_from_env()` 的环境变量读取（P2 同步串行；若保留 timeout 只保留数值配置）。
7. `model_name`、`list_models`、`_credential_error`（若适配层已有自己的错误类型）、`_parse_env_*`、`_route_override`、`_endpoint_from_named_route`、`_endpoint_from_local_route`、`_env_endpoint_config`、`make_stage_models_from_env`、`make_openai_compatible_model`。
8. `is_en()` 的中英文错误文案切换逻辑（属于原项目报告语言模块；P2 可用自己的语言/文案策略）。

### 3.8 通用问题简答（Q1–Q4）

- **Q1（原文/quarantine 与 prompt 拼接）**：`routing.py` 不含任何 prompt 拼接、文件内容、路径、标签、工具结果或模型输出处理；`factory.py` 也不构造 prompt，只在错误信息中处理异常文本（`_credential_error`/`model_init_failure_summary` 明确不含模型名、路径、原始异常文本；`redact_error` 仅由调用方使用）。因此这两个文件本身不存在“落 data block 之外拼入 prompt”的路径。需注意调用方：`scout_agent.py` 把模型输出节选 `str(result)[:300]` 交给 `redact_error`（第 295 行）；`pipeline.py` 把 `redact_error(exc)` 写入 `node_errors`（第 292 行等）；在 P2 若这些文本进入最终报告或再次进入 prompt，必须依 P2 规则走 quarantine/数据块，不能仅依赖 `redact_error`。
- **Q2（同步端口改写的调用/工具/重试点）**：本文件不直接调用模型或工具；改写的调用点在各 Agent 的 `agent.invoke_async(...)`（Scout 260、269、286；Verify 689、720、750、767、816；Deepen 321、343；Arbiter 217）以及 retry/repair 调用。P2 全部改为 `ModelGatewayPort.complete()` 同步单次：每次调用带 `request_id`、`attempt`、`operation_id`；重试/fallback/格式修复必须显式新 attempt 或删除；工具调用（strands tools）不再经模型 SDK，P2 确定性工具直接调用。
- **Q3（依赖剥离）**：见第 5 节表。可安全剥离：strands、LocalStepModel/XMLToolCallModel、report_lang、logging、os/pathlib 环境与文件读取、本地路由表、legacy `_MODEL_MAP`、model_name/list_models、llama.cpp 补丁。剥离即改变行为：凭据读取/错误分类（若直接去掉无替代会丢“未配置”明确报错）、per-stage 模型路由与 fallback、结构化输出/tool_format 协议、超时/重试/并发语义。`redact_error` 与 `EndpointConfig`/`StageModels`/`StageTuning` 纯校验部分剥离后不改变语义。
- **Q4（报告/schema/降级语义）**：本文件无报告 schema；有配置 schema（`EndpointConfig`/`StageModels`/`StageTuning`）。P2 需要补充手写校验（stdlib dataclass）如保留配置对象；需要保真的降级语义包括：模型初始化失败分类摘要（`model_init_failure_summary`）、StageModels 缺失阶段回退 shared/内部 fallback、Scout 失败/校验失败降级与 fallback 记录、Verify 逐条降级 UNCERTAIN、Deepen 占位链 + failures 计数、Arbiter 确定性兜底；但 P2 需用自身 schema 和错误码，不能依赖 pydantic/strands。

## 4. 调用点清单表

| 类型 | 文件:行号 | 现状 | P2 处置 |
|---|---|---|---|
| 模型构造 | `codeark/models/factory.py:341-388` | `make_model` 按 provider/tier 构造 `OpenAIModel`/`LocalStepModel`（legacy，Agent 初始化 fallback 用） | 不迁移；初始化 fallback 由适配层配置解析替代 |
| 模型构造 | `codeark/models/factory.py:402-484` | `make_openai_compatible_model` 按 `EndpointConfig` 构造 `OpenAIModel`/`OpenAIResponsesModel`/`XMLToolCallModel` | 不迁移；协议/参数映射归适配层 |
| 路由构造 | `codeark/models/factory.py:603-625` | named route → `EndpointConfig`（key 缺失返回 None；ARCA_<NAME>_* 覆盖） | 不迁移；由 `ConfigSnapshot` 提供阶段配置 |
| 路由构造 | `codeark/models/factory.py:700-719` | local route → `EndpointConfig`（api_key 默认 `"local"`） | 不迁移（本地拓扑不迁） |
| 路由构造 | `codeark/models/factory.py:722-768` | legacy `ARCA_*` shared/stage 配置 → `EndpointConfig` | 不迁移（环境变量读取移出核心） |
| 路由构造 | `codeark/models/factory.py:775-864` | `make_stage_models_from_env` 总入口；无配置返回 None | 不迁移；P2 配置缺失行为需裁定 |
| 模型调用（外部） | `codeark/agents/scout_agent.py:260, 269, 286` | `await agent.invoke_async(prompt)`（主调用 / fallback / 校验失败 fallback） | 改为同步 `ModelGatewayPort.complete()`；显式 attempt；不自动重发 |
| 模型调用（外部） | `codeark/agents/verify_agent.py:689, 720, 750, 767, 816` | 主调用 + 重试 + peg-native 无工具兜底 + 契约修复 + 二次无工具修复 | 同步端口单次；格式/契约修复如需保留改为显式新调用；peg-native 分支删除 |
| 模型调用（外部） | `codeark/agents/deepen_agent.py:321, 343` | 主调用 + 解析失败回炉一次 | 同步端口；回炉改为显式新调用或删除，解析失败走占位链 |
| 模型调用（外部） | `codeark/agents/arbiter_agent.py:217` | `max_attempts=2` 合议调用 | 同步端口单次 + 确定性兜底（或显式重试） |
| 工具调用 | `codeark/models/factory.py:467-484`（protocol 层） | `tool_format`/structured output 影响 strands 工具调用编码；无工具定义 | P2 不迁 strands 工具调用；P2 确定性工具直接调用 |
| 重试/退避 | `codeark/agents/verify_agent.py:686-705` | 最多 2 次；首次失败后 `asyncio.sleep(5.0)`；peg-native 改 prompt | 删除自动重试/退避；如需重试由编排层按 UNKNOWN 规则显式发起 |
| 重试/格式修复 | `codeark/agents/deepen_agent.py:340-351` | 解析失败后回炉一次（严格 JSON） | 改为显式新调用或删除（保留占位链降级） |
| 重试 | `codeark/agents/arbiter_agent.py:188-197, 215-217` | `max_attempts=2`；失败走确定性兜底 | 删除自动重试；保留确定性兜底 |
| 重试/fallback | `codeark/agents/scout_agent.py:258-269, 277-291` | primary 异常/校验失败时换 `fallback_model` 再调 | 不自动重发；如需保留，编排层显式新调用 |
| 文件读取 | `codeark/models/factory.py:210-215` | `CODERISK_KEY_DIR` + `read_text("utf-8-sig")` 读 key 文件 | 不迁；凭据归适配层 |
| 子进程 | `routing.py` / `factory.py` | 无 | 无 |
| 环境变量 | `codeark/models/factory.py:210, 243, 373, 375, 555, 730, 789, 803-804, 820` | 凭据、部署拓扑、阶段覆盖、tuning 全部经环境变量 | 不迁；P2 用 `ConfigSnapshot`/适配层配置注入 |
| 网络 | `codeark/models/factory.py:21, 377-388, 402-484` | 间接：构造 strands 客户端；文件内无直接 HTTP 调用 | 不迁；`ModelGatewayPort.complete()` 适配层唯一网络出口 |
| async | `routing.py` / `factory.py` | 无 | 无；P2 同步调用 |
| 第三方库 | `codeark/models/factory.py:21, 24, 26, 23` | `strands.models`、`LocalStepModel`、`XMLToolCallModel`、`report_lang.is_en` | 不迁；P2 零第三方依赖 |
| 运行时补丁/日志 | `codeark/models/factory.py:49, 52-88` | 修改 strands `OpenAIModel._format_request_tool_choice`；设置 logger level | 不迁 |
| 调试输出 | `codeark/models/factory.py:931-941` | `model_name` 读 `model.get_config()`；`list_models` print 路由矩阵 | 不迁 |

## 5. 依赖剥离表

| 依赖模块 | 用在哪（行号） | 剥离后行为是否改变 | 建议 |
|---|---|---|---|
| `strands.models.OpenAIModel` / `OpenAIResponsesModel` | `factory.py:21, 70, 73-85, 344, 388, 413, 468, 480, 772, 775-864, 904-926` | 是：无法构造/调用模型、无法使用 strands 多轮与 structured_output | 整体剥离（factory 不搬迁）；由同步端口适配层实现 |
| `.local_step.LocalStepModel` | `factory.py:24, 387` | 是（仅 `LOCAL_STEP` 路径；本地部署不迁） | 剥离 |
| `.xml_model.XMLToolCallModel` | `factory.py:26, 474` | 是（非 `standard_json`/`json` 的 tool_format 路径；P2 无 XML tool calls） | 剥离 |
| `..report_lang.is_en` | `factory.py:23, 158, 168, 176, 190, 196, 361, 939` | 是（错误/摘要/调试文案中英文切换） | 由适配层/文案层注入或删除；不阻塞核心 |
| `.routing.EndpointConfig/StageModels/StageTuning` | `factory.py:25, 29-33, 393, 408, 446, 603, 700, 722, 771, 775-864, 880-899` | 否（若在 P2 重写为 stdlib dataclass 并保留字段语义） | 可迁移/由适配层持有；`EndpointConfig` 的 `api_key` 不入核心 |
| `os` / `os.environ` / `os.getenv` | `factory.py:18, 210, 243, 373, 375, 555, 730, 820` | 是（凭据、部署拓扑、路由覆盖、tuning 全依赖环境变量） | 全部剥离出分析核心；由适配层 `ConfigSnapshot` 注入 |
| `pathlib.Path` | `factory.py:20, 213-215` | 是（`CODERISK_KEY_DIR` 密钥文件读取） | 剥离；凭据仅适配层 |
| `logging` | `factory.py:17, 49` | 否（只调 logger level；P2 可换成自身日志） | 剥离/适配层 |
| `enum.Enum` | `factory.py:19, 93-107` | 否（stdlib；若保留 provider/tier 名称） | 不迁（或适配层自行定义） |
| `math` / `dataclasses` / `typing` / `urllib.parse` | `routing.py:4-7, 15-173`；`factory.py` 无 | 否（标准库） | 可原样保留/迁移 |
| `re`（函数内 import） | `routing.py:182-186` | 否（标准库） | 原样迁移 `redact_error` |
| `codeark.models.factory` 的 Agent/pipeline 使用 | `scout_agent.py:22-27`；`verify_agent.py:19-24`；`deepen_agent.py:25-30`；`arbiter_agent.py:22-27`；`pipeline.py:28` | 是（记录到 strands 模型或从环境变量读取 tuning） | 改为适配层/配置注入，或删除 |
| `codeark.models.routing.redact_error` | `scout_agent.py:28`；`pipeline.py:29` | 否（纯 stdlib 脱敏函数） | **原样迁移**到 `redact.py`；调用方改 import |
| `codeark.models.routing.StageModels/StageTuning` | `pipeline.py:29, 150-151, 158, 166, 283, 338-340, 375-377, 482` | 部分（类型/配置语义；模型对象与环境变量读取不可保留） | 由适配层配置对象替代；核心只保留必要字段/值 |
| `codeark.models.factory.make_stage_models_from_env` | `codeark/cli.py:44, 137`；`codeark/dashboard.py:31, 145` | 是（构造 strands 模型） | 不迁；cli/dashboard 不在 P2 迁移范围 |

## 6. 数据结构与 schema 清单

本任务两个文件均**不使用 pydantic**；`routing.py` 使用 stdlib `dataclasses.dataclass(frozen=True, slots=True)` 做输入校验与不可变配置对象；无 `model_dump`/`asdict` 等序列化方法（调用方如需转 dict 需自行 `dataclasses.asdict`，原文件未定义）。

### 6.1 `EndpointConfig`（`routing.py:15-101`）

| 字段 | 类型 | 必填/默认 | 约束/行为 |
|---|---|---|---|
| `model_id` | `str` | 必填 | strip 后非空，否则 `ValueError("model_id must not be empty")` |
| `base_url` | `str` | 必填 | strip 后必须 `urlparse` 为 `http(s)` 且 `netloc` 非空；`path` 为空时补 `/v1`，`rstrip("/")`；丢弃 `params/query/fragment` |
| `api_key` | `str` | 必填 | strip 后非空；`field(repr=False)`（repr 不显示，仍参与 eq/hash） |
| `timeout` | `float` | `180.0` | 转 float；必须 finite 且 `>0` |
| `api_style` | `str` | `"chat_completions"` | strip/lower；必须属于 `{"chat_completions","responses"}` |
| `tool_format` | `str` | `"standard_json"` | strip/lower；非空 |
| `structured_output_support` | `str` | `"json_schema"` | strip/lower；非空（取值 `json_schema`/`json_object` 等，未枚举校验） |
| `reasoning_effort` | `str` | `"default"` | strip/lower；非空 |
| `max_tokens` | `float \| None` | `None` | 非 None 时转 float；必须 finite 且 `>0`；仅 `chat_completions` 时传入 params（`int(max_tokens)`） |
| `temperature` | `float \| None` | `None` | 非 None 时转 float；必须 finite 且 `[0,2]`；仅 `chat_completions` 时传入 params（`float(temperature)`） |

校验器逻辑见上方卡片 `routing.py:52-66`、`67-72`、`73-86`、`88-101`。所有字段经 `object.__setattr__` 归一化写回（frozen dataclass）。

### 6.2 `StageModels`（`routing.py:104-127`）

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `scout` | `Any \| None` | `None` | 阶段专用模型实例 |
| `verify` | `Any \| None` | `None` | 同上 |
| `deepen` | `Any \| None` | `None` | 同上 |
| `arbiter` | `Any \| None` | `None` | 同上 |
| `scout_fallback` | `Any \| None` | `None` | 仅 scout 运行期 fallback 使用 |

方法：`resolve(stage, shared_model=None)`（阶段专用→shared）、`fallback(stage)`（仅 `scout` 返回 `scout_fallback`，其余 None）；未知阶段抛 `ValueError`。无校验器、无序列化。

### 6.3 `StageTuning`（`routing.py:130-173`）

| 字段 | 类型 | 默认 | 校验 |
|---|---|---|---|
| `verify_concurrency` | `int` | `1` | int 转换；`>=1` |
| `verify_delay` | `float` | `1.0` | float 转换；finite 且 `>=0` |
| `verify_timeout` | `float` | `360.0` | float 转换；finite 且 `>0` |
| `deepen_concurrency` | `int` | `1` | int 转换；`>=1` |
| `deepen_delay` | `float` | `1.0` | float 转换；finite 且 `>=0` |
| `deepen_timeout` | `float` | `360.0` | float 转换；finite 且 `>0` |

frozen slots dataclass；`__post_init__` 做转换与校验（见 `routing.py:149-173`）：

<!--cite file="codeark/models/routing.py" line="149" -->
```python
    def __post_init__(self) -> None:
        for name in ("verify_concurrency", "deepen_concurrency"):
            try:
                value = int(getattr(self, name))
            except (TypeError, ValueError) as exc:
                raise ValueError(f"{name} must be an integer >= 1") from exc
            if value < 1:
                raise ValueError(f"{name} must be an integer >= 1")
            object.__setattr__(self, name, value)
```

- 事实：`StageTuning` 校验通过 `__post_init__` 逐字段转换并写回（`concurrency` int >=1；`delay` float >=0；`timeout` float >0）。
- P2 改写方式：若 P2 只保留串行与不带 delay 的配置，则此 dataclass 不需要；若保留 timeout 配置，可用等价的 stdlib 校验器。
- 原语义可否保留：部分能（校验逻辑可保留；并发/延迟字段不适用）。
- 不确定项：无。

### 6.4 枚举（`factory.py:93-107`）

- `ModelProvider(str, Enum)`：`glm`、`kimi`、`deepseek`、`qwen`、`amd`、`local_step`、`local_nemo`。
- `ModelTier(str, Enum)`：`flash`、`pro`。

### 6.5 路由默认表（`factory.py:263-335, 494-551, 633-697`）

- 结构：`dict[stage/provider, dict[字段, 值]]`；字段集合：`model_id`、`base_url`、`api_style`、`tool_format`、`structured_output_support`、`reasoning_effort`、`timeout`、`max_tokens`、`temperature`、`key_env`（远端）等。
- 远端 key `scout`/`scout_fallback`/`verify`/`deepen`/`arbiter`；本地 key `scout`/`verify`/`deepen`/`arbiter`（无 `scout_fallback`）；legacy `_MODEL_MAP` key 为 `(ModelProvider, ModelTier)`。
- 这些表是**不可变常量**（约定上），在 runtime 通过 `dict(config)` 浅拷贝后修改 `runtime["model_id"]`/`["base_url"]`（`factory.py:366-375`），不污染 `_MODEL_MAP`。

### 6.6 返回类型与序列化兼容

- `make_model` / `make_openai_compatible_model` 返回 `OpenAIModel`（`LOCAL_STEP` 返回 `LocalStepModel`），`EndpointConfig` 是 `frozen`、`__hash__` 可用（作为 `models_by_config` dict key，`factory.py:856`）。
- `redact_error` 返回 `str`（最多 1000 字符）；无序列化依赖。
- `model_name(model)` 读取 `model.get_config()["model_id"]`（strands 专有，`factory.py:931-934`）；`list_models()` 打印 `_MODEL_MAP` 调试矩阵（`factory.py:937-941`）。

<!--cite file="codeark/models/factory.py" line="931" -->
```python
def model_name(model: OpenAIModel) -> str:
    """从 OpenAIModel 提取模型名（兼容 strands 内部存储）。"""
    cfg = model.get_config()
    return str(cfg.get("model_id", "?"))
```

- 事实：`model_name` 依赖 strands 的 `model.get_config()` 返回 dict；非 `OpenAIModel` 或无 `get_config` 的对象会失败（P2 无此对象）。
- P2 改写方式：不迁移；如需模型名，直接由 P2 配置/端口响应携带。
- 原语义可否保留：不能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="937" -->
```python
def list_models() -> None:
    """打印支持的模型矩阵（调试用）。"""
    print("Supported model matrix:" if is_en() else "支持的模型矩阵:")
    for (prov, tier), cfg in _MODEL_MAP.items():
        print(f"  [{prov.value}/{tier.value}] {cfg['model_id']} @ {cfg['base_url']}")
```

- 事实：`list_models()` 仅调试打印 legacy 矩阵（含 provider/tier/model_id/base_url），不返回结构；`print` 是输出副作用。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（调试函数无 P2 对应项）。
- 不确定项：无。

## 7. 降级与错误语义

### 7.1 `factory.py` / `routing.py` 内

<!--cite file="codeark/models/factory.py" line="148" -->
```python
def _credential_error(
    provider: ModelProvider | str, *, reason: str = "missing"
) -> FileNotFoundError | PermissionError | OSError:
    """P1-7：凭据配置错误只保留 provider 与类别，不暴露文件名/目录/环境变量名。

    reason 区分故障类别：missing → FileNotFoundError；permission → PermissionError；
    其他读取失败 → 通用 OSError（读取失败），避免把权限/读取错误误报成文件缺失。
    """
```

- 事实：凭据错误按 `reason` 映射异常类型：`"missing"`→`FileNotFoundError`、`"permission"`→`PermissionError`、`"read"`→`OSError`；错误文本只含 provider 与说明，**不暴露文件名/目录/环境变量名**（`is_en()` 切中英文）。`_read_key` 的分类捕获见 3.1.3。
- P2 改写方式：不迁移 `factory._credential_error`；若 P2 适配层需要凭据错误，可保留同样的“只报类别不泄漏路径”原则（可用自身异常类型）。
- 原语义可否保留：部分能（脱敏原则可保留；异常类型/文案依赖原项目）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="185" -->
```python
def model_init_failure_summary(stage: str, failures: list[BaseException]) -> str:
    """P1-7：按阶段汇总初始化失败类别与数量（不含模型名、路径、原始异常文本）。"""
    counts: dict[str, int] = {}
    for exc in failures:
        if isinstance(exc, FileNotFoundError):
            category = "credentials not configured" if is_en() else "凭据未配置"
        else:
            category = type(exc).__name__
        counts[category] = counts.get(category, 0) + 1
    detail = ", ".join(f"{name} x{count}" for name, count in counts.items())
```

- 事实：`model_init_failure_summary(stage, failures)` 把失败按类别计数：`FileNotFoundError` 归为“凭据未配置/credentials not configured”，其他用 `type(exc).__name__`；输出 `"{stage} 模型初始化失败：N 个候选均不可用（类别 x次数）"`（中英文由 `is_en()` 切换）；不包含模型名、路径、原始异常文本。
- P2 改写方式：如 P2 需要初始化/配置失败摘要，可保留同样分类计数语义（用 P2 自己的错误类型/文案）；不必迁用 `is_en()`。
- 原语义可否保留：部分能（计数与脱敏语义可保留，文案语言切换依赖 report_lang）。
- 不确定项：P2 是否需要初始化失败摘要。

<!--cite file="codeark/models/factory.py" line="194" -->
```python
    detail = ", ".join(f"{name} x{count}" for name, count in counts.items())
    if is_en():
        return (
            f"[{stage}] model initialization failed: {len(failures)} candidate(s) "
            f"unavailable ({detail})"
        )
    return f"[{stage}] 模型初始化失败：{len(failures)} 个候选均不可用（{detail}）"
```

- 事实：输出格式英文为 `[stage] model initialization failed: N candidate(s) unavailable (detail)`，中文为 `[stage] 模型初始化失败：N 个候选均不可用（detail）`；`detail` 为 `类别 x次数` 逗号拼接。
- P2 改写方式：若保留该摘要，按 P2 语言/错误码体系重写；不引入 `report_lang.is_en` 到核心。
- 原语义可否保留：部分能。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="156" -->
```python
    name = provider.value if isinstance(provider, ModelProvider) else str(provider)
    if reason == "permission":
        if is_en():
            return PermissionError(
                f"credentials for provider '{name}' are not readable "
                "(permission denied; see the documented credential setup)"
            )
        return PermissionError(
            f"{name} 服务商的凭据文件无法读取（权限不足；请检查文档中的凭据配置说明）"
        )
```

- 事实：`_credential_error` 输出的异常对象本身承载脱敏文本；无日志/计数副作用；调用方（`get_key`/`_read_key`）直接 raise。
- P2 改写方式：不迁移；P2 适配层错误返回给核心时只传错误类别/原因，不传路径/凭据。
- 原语义可否保留：部分能（原则保留）。
- 不确定项：无。

- **初始化失败语义**：`get_key` 在 `CODERISK_KEY_DIR` 未设置或 key 文件缺失时抛脱敏 `FileNotFoundError`；`make_model` 不捕获，各 Agent 的 `_make_model_fallback` 依序尝试候选，全部失败打印摘要并抛 `RuntimeError("All ... models failed to initialize")`。`make_stage_models_from_env` 的失败语义见 3.2.2（不完整 shared/stage 配置抛 `ValueError`；完全无配置返回 `None`；非法 `ARCA_DEPLOYMENT` 抛 `ValueError`；local 配置无效包一层 `invalid local model configuration for {name}`）。
- **`EndpointConfig` 校验错误**：均为 `ValueError`，信息见 6.1；不包含 `api_key` 值。
- **重试/退避/计数**：`routing.py`/`factory.py` **没有**重试、退避、统计计数代码；重试/退避都在 Agent 层（见 3.3.3）。`factory.py` 唯一计数是 `model_init_failure_summary` 的 `counts` 局部字典（瞬时输出用，不持久化）。
- **`redact_error` 错误语义**：不抛异常（除 `str(error)` 本身）；对非匹配敏感串可能残留；固定截断 1000 字；`secrets` 为空字符串被跳过。调用方输出位置：`scout_agent.py` 266/280/284/295（打印/RuntimeError）；`pipeline.py` 255/278/292-293/321/326/343-344/364/380-381/400-401/405（`node_errors`/gate metadata/打印/兜底 reason）。

<!--cite file="codeark/agents/scout_agent.py" line="293" -->
```python
    raise RuntimeError(
        f"[Scout] model did not produce structured HypothesisSet "
        f"(raw={redact_error(str(result)[:300])!r})"
    )
```

- 事实：Scout 最终失败时把原始结果前 300 字经 `redact_error` 脱敏后拼入 `RuntimeError` 文本（`raw=...`）；`pipeline.py` 在捕获后把 `redact_error(exc)` 写入 `node_errors["scout"]` 并打印。
- P2 改写方式：保留 `redact_error` 脱敏；但模型原始输出/错误文本若进入报告或 prompt，必须经 quarantine/数据块；在 `node_errors` 中建议只保留脱敏后的短文本或错误类别。
- 原语义可否保留：部分不能（脱敏保留；文本进入可见面的隔离需按 P2 规则重做）。
- 不确定项：P2 是否把 `node_errors` 写入最终报告/下一次提示词。

### 7.2 Agent/pipeline 降级语义（与 routing/factory 配置相关）

- **Scout**：主调用异常且无 fallback → re-raise，pipeline 捕获后退化规则基线假设（`pipeline.py:291-294`）；有 fallback → 调一次 fallback；结构化输出校验失败且未用过 fallback → 尝试 fallback一次，否则 `RuntimeError`；最终无 `HypothesisSet` → `RuntimeError`（含脱敏 raw 节选）。P2：保留“Scout 失败退化规则基线”的降级，不保留自动 fallback 调用。
- **Verify**：每条假设独立调用；超时/异常重试一次（5s 退避）；`peg-native` 额外触发无工具纯 JSON 兜底；契约错误（`hypothesis_id` 缺失/不符）触发一次修复调用及无工具兜底；全部失败产出 `_degraded_verification(...)`（`verdict=UNCERTAIN`，含失败原因），不拖垮整批；`ChainList`/`VerificationSet` 计数与报告字段属 Agent 层（本文件范围外）。
- **Deepen**：每条 CONFIRMED 独立调用；异常/超时返回 `(None, ...)`；解析失败一次回炉；仍失败生成占位 `AttackChain`（含 `[Deepen ... parse failed]`、原始输出 `_redact_creds(raw[:400])`），`ChainList.failures += 1`；P2 应保留占位链与失败计数语义，去除自动回炉或改为显式新调用。
- **Arbiter**：`max_attempts=2` 重试，异常/不可用均记录 `last_reason`；仍失败走 `_deterministic_fallback_report(...)` 并在 `conclusion` 披露原因；pipeline 外层再捕获异常走同一确定性兜底（`pipeline.py:399-406`）。P2 应保留确定性兜底，不能保留自动重试。
- **Pipeline 级降级**：Azure gate / memory / gate 失败均捕获并写 `node_errors`/metadata（不中断）；各阶段失败分别降级（Scout→规则基线、Verify→规则证实口径、Deepen→占位链、Arbiter→确定性兜底）；P2 需按自身 schema 重建这些降级字段。`redact_error` 是所有降级原因的统一脱敏出口。

## 8. 不可保真项与不确定项汇总

### 8.1 不可保真项（7 条）

1. **strands 模型类与 SDK 能力**（`OpenAIModel`/`OpenAIResponsesModel`/`XMLToolCallModel`/`LocalStepModel`、`structured_output` 的 `json_schema`/`json_object`、工具调用编码、`_format_request_tool_choice` 补丁）：P2 零第三方依赖且只有同步 `ModelGatewayPort.complete()`，无法保真，必须由适配层以纯文本/结构化 JSON 方式重写。
2. **多 provider 路由与四阶段特定端点**（`_REMOTE_ROUTE_DEFAULTS` 五端点、`_LOCAL_ROUTE_DEFAULTS` 四 llama-server、`_MODEL_MAP` 七 provider 档位）：P2 为单端口模型网关，原有 gl/cloud/local/Responses/XML 协议与端口拓扑不可保真；只能保留“阶段→逻辑模型”的概念映射。
3. **环境变量/密钥文件凭据解析**（`CODERISK_KEY_DIR`、`_ENV_KEY`、`get_key`、`_read_key`、`_extract_key`、`ARCA_*_API_KEY`）：BRIEF 要求分析核心禁止读写文件、读环境变量取凭据；只能移到适配层，核心内不能保真。
4. **自动 fallback / 重试 / 退避 / 格式修复链**（Scout 运行期 fallback、Verify 超时重试+5s 退避+peg-native 无工具兜底+契约修复、Deepen 回炉、Arbiter `max_attempts=2`）：P2 规定每次调用 `request_id` 不含 attempt、响应丢失记 `UNKNOWN` 且不自动重发；原自动重发语义与 P2 冲突，不能原样保留。
5. **并发与请求错峰**（`StageTuning` 的 concurrency/delay、`asyncio.Semaphore`、`asyncio.sleep`、`asyncio.wait_for` 看门狗）：P2 为同步单次调用；并发/async 看门狗不可保真（默认值为串行 1/1.0s，故串行化后结果层面影响有限，但配置语义与延迟行为丢失）。
6. **结构化输出/工具协议差异**（`tool_format` `standard_json`/XML/`json`，`structured_output_support` `json_schema`/`json_object`，`api_style` `responses` vs `chat_completions`，`reasoning_effort` 参数形状）：P2 端口仅返回模型响应，不含 SDK 级 schema 约束/工具调用；改写为提示词+手写校验后不能保证与原 SDK 行为等价。
7. **`api_key` 在配置对象中的存在形式**：原 `EndpointConfig` 把 `api_key` 放在 frozen dataclass 中（仅 repr 隐藏，仍参与 eq/hash，并作为 `models_by_config` key）；P2 分析核心不能持有凭据，需拆分为适配层私有配置 + 核心无凭据配置，不能原样保留该数据结构。

### 8.2 不确定项（8 条）

1. **P2 `ModelCallRequest` 的字段能力**：是否支持 `timeout`、`max_tokens`、`temperature`、`reasoning_effort`、`api_style`/`tool_format` 等字段及其类型/默认值；需 GPT 裁定（本任务按边界未读目标仓）。
2. **P2 路由粒度**：是四阶段（scout/verify/deepen/arbiter）各自配置不同逻辑模型/后端，还是统一单模型；`StageModels` 的 `scout_fallback` 是否保留；需 GPT 裁定。
3. **自动重试/fallback 的 P2 表达方式**：在原位置保留为显式新 attempt（同 `request_id`、新 `attempt`/`operation_id`，账本可见）还是全部删除、仅保留确定性降级；`UNKNOWN` 后是否允许任何显式重试；需 GPT 裁定。
4. **格式/契约修复调用是否保留**：Verify 的 id 契约修复与 Deepen 的 JSON 回炉在原项目各是“每失败项一次额外调用”；P2 是否保留（作为新 `request_id`/显式 attempt）或直接降级占位；需 GPT 裁定。
5. **`redact_error` 的目标仓适配**：是否原样保留 `[REDACTED]` 标记、1000 字截断与三条正则；是否与 Deepen 自有 `_redact_creds`（`[REDACTED-CREDENTIAL]`、正则不含 `-`）统一；需 GPT 裁定。
6. **`LocalStepModel` / `XMLToolCallModel` 内部行为**：本次只确认 `factory.py` 引用它们（第 24、26、387、474 行），未读其实现；其是否联网/流式/超时行为需进一步只读核查（不影响本文件“整体不搬迁”的结论）。
7. **`report_lang.is_en()` 的判定逻辑**：本次未读 `codeark/report_lang.py`；`factory.py` 的 `_credential_error`、`model_init_failure_summary`、`make_model` 错误文案与 `list_models` 依赖它；P2 若保留错误摘要需确认语言策略。
8. **超时默认值与归属**：原 `EndpointConfig.timeout=180s`、`StageTuning` per-invoke 看门狗 360s、路由覆盖 `ARCA_<STAGE>_TIMEOUT`（scout 120/verify 120/deepen 180/arbiter 180/本地 300–600s 等）在 P2 应映射为端口 deadline、调用方超时还是适配层配置，以及超时记 `UNKNOWN` 后的后续降级归属；需 GPT 裁定。

*(完)*

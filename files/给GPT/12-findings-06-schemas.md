# findings-06 · `codeark/models/schemas.py` 只读调查报告

- 仓库根：`D:\desk-top\NVIDIA DGX Spark黑客松\arcanum-spark\`
- 实际 HEAD：`a96626a10ca4fa9a8c38291086670baee7a560b5`（短 `a96626a`），工作区 clean（`git status --porcelain` 输出为空）。
  **出入提醒**：BRIEF 与分工消息写的 HEAD `a93226a` 在本仓库中不存在（`git cat-file -t a93226a` → `fatal: Not a valid object name a93226a`），疑为笔误，见 §8 U1。本报告全部基于实际 HEAD `a96626a`。
- 调查方式：只用 Read / `git grep` / `grep` / `wc` / `sed -n` / `od` 等只读文本工具；未 import、未执行仓库内任何代码、未跑测试、未安装任何包。文中凡标「库语义」者，均为 pydantic v2 的公开文档行为，**未在本环境执行验证**。
- 行号约定：未写文件名的 `Lnnn` 指 `codeark/models/schemas.py` 的行号。
- 本文件不含任何非卡片的围栏代码块；全文 264 行里没有 `model_config`、`ConfigDict`、`model_validator`、任何 alias、任何长度约束（grep 计数均为 0）。

## 1. 文件清单

| 文件 | 总行数 | 我读到的行范围 | 角色 |
|---|---|---|---|
| `codeark/models/schemas.py` | 264（末行无换行符，`wc -l` 报 263；Read 工具显示到第 264 行 `    instructions: str`，即最后一行） | 1–264（一次 Read 读全，含最后一行） | **负责文件** |
| `codeark/report_lang.py` | 317 | 1–22 | 辅助：`is_en` 依赖 |
| `codeark/models/__init__.py` | 21 | 1–21（全） | 辅助：包初始化耦合 |
| `codeark/models/factory.py` | 940 | 50–71；另用 grep 读到导入行 15–26 | 辅助：strands 耦合 |
| `codeark/agents/scout_agent.py` | 296 | 186–193、266–295 | 辅助：HypothesisSet 使用点 |
| `codeark/agents/verify_agent.py` | 1022 | 44–69、150–157、440–480、520–531、848–915 | 辅助：VerificationResult / VerificationSet 使用点 |
| `codeark/agents/arbiter_agent.py` | 234 | 26–67、150–167、194–213 | 辅助：FinalReport 使用点 |
| `codeark/agents/deepen_agent.py` | 432 | 144–157、198–211 | 辅助：AttackChain 使用点 |
| `codeark/graph/pipeline.py` | 495 | 48–61、100–115 | 辅助：序列化消费方 |
| `codeark/agents/report_agent.py` | 828 | 264–279 | 辅助：序列化消费方 |
| `codeark/tests/test_final_report_contract.py` | 190 | 30–73 | 辅助：行为测试锚 |
| `codeark/tests/test_sprint_day2.py` | 330 | 48–69 | 辅助：行为测试锚 |

辅助文件均**未通读**，只读了与 schema 行为相关的片段；它们属于其他调查员的分工，本报告只引用其中与 schemas 直接相关的行。辅助文件中以「grep」取得的行号在表格里单独标注，不配卡片。

## 2. 一句话结论

`schemas.py` 是一份**纯数据契约**：9 个 pydantic 模型、3 个 `field_validator`、0 个 `model_validator`、3 个模块级函数，没有任何文件读写、子进程、网络、async、模型调用或重试逻辑。除三点外可在目标约束下保真搬运，这三点是：(a) pydantic 本身要换成 stdlib dataclass + 手写校验；(b) `confidence_to_float` 经 `report_lang.is_en()` 间接读环境变量 `ARCA_REPORT_LANG`（只决定报错文案语言）；(c) 包 `__init__` 让它无法脱离 strands 单独导入。保真的前提是逐项复刻：必填/默认值、两个 Literal 枚举、三处 `ge/le` 范围、仅 `FinalReport` 有的 None→空列表、`FinalReportFinding/Refuted` 的 confidence 强制数值化（垃圾值→0.5）、以及「未知键静默丢弃」。

## 3. 必须确认的事实

### 3.0 导入、导出与全局结构

<!--cite file="codeark/models/schemas.py" line="8" -->
```python
from __future__ import annotations

from typing import Literal

from ..report_lang import is_en

from pydantic import BaseModel, Field, field_validator
```

- 事实：L8 开启注解延迟求值（L146 的 `"HypothesisSet"` 只是字符串，无前向引用解析问题）；L10 只导入 `Literal`；L12 相对导入 `..report_lang.is_en`；L14 只从 pydantic 导入三个名字 `BaseModel / Field / field_validator`——**没有导入 `model_validator`、`ConfigDict`、`AliasChoices`**。版本为 pydantic v2（`field_validator`、`mode="before"` 均为 v2 API；`requirements.txt:9` 与 `requirements-verify.txt:15` 钉 `pydantic>=2.9,<3`，`codeark/pyproject.toml:10` 写 `pydantic>=2.13`，行号来自 grep）。
- P2 改写方式：L14 整行换成 stdlib `dataclasses`；枚举匹配、范围检查、默认值、必填检查全部手写；L12 的 `is_en` 依赖改为由适配层注入的语言标志（见 §5）。
- 原语义可否保留：能（数据契约部分）；报错文案的语言切换需注入后才保真。
- 不确定项：§8 U2（lax 模式细节未执行验证）、U7（补丁版本未钉死）。

<!--cite file="codeark/models/schemas.py" line="16" -->
```python
__all__ = [
    "VulnHypothesis",
    "HypothesisSet",
    "VerificationResult",
    "VerificationSet",
    "AttackChain",
    "FinalReport",
    "AgentHandoff",
    "assign_hypothesis_ids",
    "confidence_to_float",
]
```

- 事实：`__all__` 导出 7 个模型 + 2 个函数。**`FinalReportFinding`（L195）与 `FinalReportRefuted`（L219）不在 `__all__` 内**；`_coerce_confidence_number`（L176）为私有函数。生产代码对这两个嵌套类用显式导入（`codeark/agents/arbiter_agent.py:31-32`）。
- P2 改写方式：新模块的 `__all__` 照抄这 9 个名字即可。
- 原语义可否保留：能。
- 不确定项：无。

### 3.1 两个模块级函数（不属于任何模型，但属于本契约的一部分）

<!--cite file="codeark/models/schemas.py" line="29" -->
```python
# ── confidence 枚举↔float 转换规则（写死，消费方一律走这里，禁止各写各的）──
_CONFEnum_TO_FLOAT = {"high": 0.9, "medium": 0.6, "low": 0.3}
```

- 事实：模块级常量，high=0.9 / medium=0.6 / low=0.3。全仓库只有 L39 一处引用（`git grep -w _CONFEnum_TO_FLOAT` 仅命中 L30 定义与 L39 使用）。注释声明这是唯一口径。
- P2 改写方式：原样搬运为模块级常量。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="33" -->
```python
def confidence_to_float(value: "str | float | int") -> float:
    """high/medium/low 枚举或数值 → [0,1] float。

    枚举口径：high=0.9 / medium=0.6 / low=0.3；数值直接夹到 [0,1]。
    """
    if isinstance(value, str):
        v = _CONFEnum_TO_FLOAT.get(value.strip().lower())
        if v is None:
            raise ValueError(f"Unknown confidence enum: {value!r}" if is_en()
                             else f"未知 confidence 枚举: {value!r}")
        return v
    f = float(value)
    return max(0.0, min(1.0, f))
```

- 事实：返回 [0,1] 的 float，分两条路径。
  1. 字符串：`strip().lower()` 后查 `_CONFEnum_TO_FLOAT`；命中返回 0.9/0.6/0.3；**未命中抛 `ValueError`**，文案二选一：`is_en()` 为真 → `Unknown confidence enum: {原值!r}`，否则 → `未知 confidence 枚举: {原值!r}`（`{value!r}` 用的是**未去空格、未转小写的原值**）。字符串形式的数字（如 `"0.9"`）走不通——会按未知枚举抛错。
  2. 非字符串：`float(value)` 后 `max(0.0, min(1.0, f))` 夹取；`float()` 抛出的 `TypeError / ValueError` **不捕获、直接上抛**（例如 `None` → `TypeError`）。bool 走这条分支（`float(True)` 得 1.0）。
  3. 该函数**不挂在任何 pydantic 校验器上**，是 `verify_agent.py` 的文本兜底路径在 schema 之外调用的（见 §3.5 的卡片）。
- P2 改写方式：函数体逐字搬运（纯 stdlib）；只把 `is_en()` 换成注入的参数。
- 原语义可否保留：能（语言标志注入后）。抛出的异常类型与文案应保持，因为调用方 `codeark/agents/verify_agent.py:904` 用 `except Exception` 兜底后落 0.6。
- 不确定项：NaN / bool 的边界结果是按 Python 语义推导、未执行（§8 U4）。

<!--cite file="codeark/models/schemas.py" line="146" -->
```python
def assign_hypothesis_ids(hypothesis_set: "HypothesisSet") -> None:
    """就地给假设集编号 H1..Hn（按列表顺序，幂等：已有 id 不覆盖）。"""
    for i, h in enumerate(getattr(hypothesis_set, "hypotheses", []) or [], start=1):
        if not getattr(h, "id", ""):
            h.id = f"H{i}"
```

- 事实：就地修改、无返回值；按列表顺序从 1 起编号 `H1..Hn`；只有当 `h.id` 为假值（空串 / None / 缺失）时才赋值，已有 id 不覆盖（幂等）；全部用带默认值的 `getattr`，`hypotheses` 为 None 时也不报错。对模型做属性赋值**不触发校验**（库语义：默认 `validate_assignment=False`）。
- P2 改写方式：逐字搬运；dataclass 的属性赋值同样不触发校验。
- 原语义可否保留：能。
- 不确定项：无。调用点（行号来自 grep）：`codeark/agents/verify_agent.py:950`、`codeark/graph/gate.py:124`、`codeark/graph/pipeline.py:297`。

### 3.2 专项 1：逐模型字段表（9 个 `BaseModel` 子类，每个一张）

全文件统一事实（适用所有表）：**没有任何字段定义 `alias` / `validation_alias` / `serialization_alias`**（grep 计数 0），因此输入键名 = 输出键名 = 字段名（snake_case）；**没有任何 `min_length / max_length / min_items / pattern` 约束**。「必填」= `Field(...)` 无 default 或裸注解，JSON Schema 中会列入 required；「可选」= 有 default 或 default_factory。

#### 3.2.1 `VulnHypothesis`（L49–69）— 10 个字段，9 必填，无校验器

<!--cite file="codeark/models/schemas.py" line="49" -->
```python
class VulnHypothesis(BaseModel):
    """侦察 Agent 提出的单条漏洞假设（尚未验证，仅候选）。"""

    id: str = Field(
        default="", description="假设 ID（H1/H2/...，由 pipeline 确定性分配，验证按 id 对齐）"
    )
    title: str = Field(description="假设的简要标题")
    vuln_type: str = Field(
        description="漏洞类型，如 SQL_INJECTION / COMMAND_INJECTION / PATH_TRAVERSAL"
    )
    file_path: str = Field(description="可疑文件路径（仓库相对路径）")
    line_start: int = Field(description="起始行号")
    line_end: int = Field(description="结束行号")
```

- 事实：类定义前半段（L49–61）。`id` 可选、默认空串，由 pipeline 用 `assign_hypothesis_ids` 确定性分配；其余 6 个字段必填且没有 description 以外的约束。
- P2 改写方式：stdlib dataclass，字段顺序与默认值照搬；**注意 `id` 有默认值却排在必填字段之前**（见 §3.7 R1）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="62" -->
```python
    code_snippet: str = Field(description="相关代码片段")
    attack_path: str = Field(description="推测的攻击路径说明")
    confidence: Literal["high", "medium", "low"] = Field(
        description="模型对假设的置信度：high/medium/low"
    )
    suggested_verification: str = Field(
        description="建议的验证方式（给验证 Agent 的工具方向）"
    )
```

- 事实：类定义后半段（L62–69）。`confidence` 是全文件仅有的两个 `Literal` 字段之一，取值恰好三个，必填；**没有 before 校验器，因此不做 strip / lower，大小写敏感**（库语义：Literal 精确匹配，`"High"`、`" high"`、`0.9` 都会被拒）。
- P2 改写方式：`confidence` 用手写枚举校验：`isinstance(v, str) and v in {"high","medium","low"}`，否则判为校验失败；不得擅自做大小写归一化。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `id` | 52–54 | `str` | 可选 | `""`（`default=""`） | — | 无 | 无 |
| `title` | 55 | `str` | 必填 | — | — | 无 | 无 |
| `vuln_type` | 56–58 | `str` | 必填 | — | —（自由字符串；description 仅举例 SQL_INJECTION / COMMAND_INJECTION / PATH_TRAVERSAL） | 无 | 无 |
| `file_path` | 59 | `str` | 必填 | — | — | 无 | 无 |
| `line_start` | 60 | `int` | 必填 | — | — | 无（无 ge/le） | 无 |
| `line_end` | 61 | `int` | 必填 | — | — | 无 | 无 |
| `code_snippet` | 62 | `str` | 必填 | — | — | 无 | 无 |
| `attack_path` | 63 | `str` | 必填 | — | — | 无 | 无 |
| `confidence` | 64–66 | `Literal["high", "medium", "low"]` | 必填 | — | `high` / `medium` / `low`（大小写敏感） | — | 无 |
| `suggested_verification` | 67–69 | `str` | 必填 | — | — | 无 | 无 |

#### 3.2.2 `HypothesisSet`（L72–80）— 2 个字段，1 必填，无校验器

<!--cite file="codeark/models/schemas.py" line="72" -->
```python
class HypothesisSet(BaseModel):
    """侦察 Agent 对仓库的整体扫描输出。"""

    hypotheses: list[VulnHypothesis] = Field(
        default_factory=list, description="全部漏洞假设"
    )
    coverage_notes: str = Field(
        description="扫描覆盖情况说明，包括未覆盖/未检查的区域，避免静默漏目录"
    )
```

- 事实：`hypotheses` 可选、`default_factory=list`（默认空列表，每实例独立）；`coverage_notes` 必填。**`hypotheses` 没有 None→空列表校验器**，显式传 `null` 会校验失败（库语义），与 `FinalReport` 不对称。
- P2 改写方式：dataclass + `field(default_factory=list)`；`from_dict` 中 `hypotheses` 缺键→`[]`，显式 None→报错（保持不对称，见 §3.7 R5）。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `hypotheses` | 75–77 | `list[VulnHypothesis]` | 可选 | `default_factory=list` → `[]` | — | 无 | 无 |
| `coverage_notes` | 78–80 | `str` | 必填 | — | — | 无 | 无 |

#### 3.2.3 `VerificationResult`（L84–142）— 14 个字段，5 必填，无校验器

<!--cite file="codeark/models/schemas.py" line="84" -->
```python
class VerificationResult(BaseModel):
    """验证 Agent 对单条假设的裁决结果。"""

    hypothesis_id: str = Field(
        default="", description="对应 VulnHypothesis.id（结构化对齐，替代 title 字符串匹配）"
    )
    hypothesis_title: str
    verdict: Literal["CONFIRMED", "REFUTED", "UNCERTAIN"]
    confidence: float = Field(ge=0.0, le=1.0)
    evidence: str = Field(description="工具验证证据原文")
    verification_method: str = Field(description="实际使用的验证方法")
```

- 事实：前 7 个字段。`hypothesis_title`、`verdict`、`confidence`、`evidence`、`verification_method` 必填（其中 `hypothesis_title` 与 `verdict` 连 description 都没有）。`verdict` 是第二个 Literal 字段，三个大写取值，**大小写敏感**。`confidence` 是必填的 float，带闭区间约束 `ge=0.0, le=1.0`，**没有 before 校验器**：字符串 `"high"` 会被拒（库语义：float 字段只接受可解析为数字的输入），所以枚举字符串必须在 schema 之外先转换（§3.5 的 `_coerce_verification`）。
- P2 改写方式：dataclass；`verdict` 手写枚举精确匹配；`confidence` 手写 `isinstance(v, (int, float)) and not isinstance(v, bool) …` 之类的范围检查需先决定是否复刻 lax 隐式转换（§3.7 R8）。**`hypothesis_id` 有默认值却排在必填字段之前**（§3.7 R1）。
- 原语义可否保留：能。
- 不确定项：lax 模式下 str→float、bool→float 的隐式转换细节未执行验证（§8 U2）。

<!--cite file="codeark/models/schemas.py" line="95" />
```python
    evidence_source: str | None = Field(
        default=None,
        description="最主要证据来源（方差治理 D2 溯源，2026-10-25）：repo_file/"
        "tool_result/library_knowledge/reasoning_only；自由字符串入库，"
        "归一化层清洗非法值（junk→None，不用 Literal 防旧输出炸校验）",
    )
    partial_grounding: bool = Field(
        default=False,
        description="派生字段（模型不得产出）：CONFIRMED 且 evidence_source="
        "library_knowledge（证实面含非仓内知识）→ True；方差治理 D2 打标",
    )
```

- 事实：`evidence_source` 可选、默认 None、类型 `str | None`，**故意不用 Literal**（注释：防旧输出炸校验）；description 列出四个期望值 repo_file / tool_result / library_knowledge / reasoning_only，但 schema 不强制，清洗在 `verify_agent._apply_governance` 里做。`partial_grounding` 可选、默认 False，注释声明是派生字段、模型不得产出——但 schema 并不阻止模型填它，靠归一化层覆盖。
- P2 改写方式：两个字段照搬为普通可选字段；`evidence_source` 允许 None 或任意字符串；不要收紧为枚举；派生与清洗逻辑不放进 schema 的 `from_dict`，仍放在治理函数里（§3.5 有卡片）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="106" />
```python
    degraded: bool = Field(
        default=False,
        description="True=invoke/输出契约失败后的降级记录；verdict 的 UNCERTAIN "
        "不代表模型真实判断，聚合与判分不得与真实 UNCERTAIN 混同",
    )
    starving: bool = Field(
        default=False,
        description="方差治理 D3（我方计算，模型不得产出）：证据包饥饿判定——"
        "点名覆盖率 < ARCA_VERIFY_STARVING_COVERAGE（默认 1.0）或包宽率 < "
        "ARCA_VERIFY_STARVING_MIN_FRACTION（默认 0.5，0=关闸）；归一化层清零，"
        "verify_agent pack 侧回填；判分器据此把'证据不足卷'与采样方差分开计数",
    )
```

- 事实：`degraded` 可选、默认 False，语义是「这条记录是契约失败后的降级记录，其 UNCERTAIN 不代表模型真实判断」。`starving` 可选、默认 False，注释声明为「我方计算，模型不得产出」，由归一化层清零、verify_agent 的 pack 侧回填。
- P2 改写方式：照搬为 `bool = False` 字段；`from_dict` 不做特殊处理。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="118" />
```python
    pack_tokens: int = Field(
        default=0,
        description="D3 统计：证据包内容 token 粗估（_est_tokens 口径）",
    )
    pack_coverage: float = Field(
        default=1.0,
        ge=0.0,
        le=1.0,
        description="D3 统计：假设点名文件（file_path + attack_path/"
        "suggested_verification 点名的仓内路径）进包覆盖率 0~1",
    )
```

- 事实：`pack_tokens` 可选、默认 0、**没有范围约束**（负数在 schema 层合法）。`pack_coverage` 可选、默认 1.0、闭区间 `[0.0, 1.0]`。
- P2 改写方式：照搬；`pack_coverage` 在 `from_dict` 中做范围检查，`pack_tokens` 只做 int 类型检查。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="129" -->
```python
    pack_fraction: float = Field(
        default=1.0,
        ge=0.0,
        le=1.0,
        description="D3 统计：包宽率=pack_tokens/全仓 tokens——minpack 类极小包"
        "（4c 饥饿机理）下点名文件被 force 进包、点名覆盖率恒 1.0 的盲区补刀",
    )
    degraded_reason: str = Field(
        default="",
        description="方差治理 D5 降级分类学（台账契约类 #4 设计输入）："
        "contract（id 契约失败）/ parse（PEG/JSON 解析拒绝）/ tool-fail（invoke "
        "异常、超时）/ context（上下文溢出）；非降级记录为空串；判分器按类计数"
        "（契约/解析类可重跑，tool-fail 看基建，context 查证据包）",
    )
```

- 事实：`pack_fraction` 可选、默认 1.0、闭区间 `[0.0, 1.0]`。`degraded_reason` 可选、默认空串，description 给出四类分类学 contract / parse / tool-fail / context 与「非降级为空串」，但**未用 Literal 强制**，是自由字符串。
- P2 改写方式：照搬；`degraded_reason` 不要收紧为枚举。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `hypothesis_id` | 87–89 | `str` | 可选 | `""` | — | 无 | 无 |
| `hypothesis_title` | 90 | `str` | 必填 | — | — | 无 | 无 |
| `verdict` | 91 | `Literal["CONFIRMED", "REFUTED", "UNCERTAIN"]` | 必填 | — | `CONFIRMED` / `REFUTED` / `UNCERTAIN`（大小写敏感） | — | 无 |
| `confidence` | 92 | `float` | 必填 | — | — | `ge=0.0, le=1.0`（闭区间） | 无 |
| `evidence` | 93 | `str` | 必填 | — | — | 无 | 无 |
| `verification_method` | 94 | `str` | 必填 | — | — | 无 | 无 |
| `evidence_source` | 95–100 | `str \| None` | 可选 | `None` | —（自由字符串；期望四值未强制） | 无 | 无 |
| `partial_grounding` | 101–105 | `bool` | 可选 | `False` | — | 无 | 无 |
| `degraded` | 106–110 | `bool` | 可选 | `False` | — | 无 | 无 |
| `starving` | 111–117 | `bool` | 可选 | `False` | — | 无 | 无 |
| `pack_tokens` | 118–121 | `int` | 可选 | `0` | — | 无 | 无 |
| `pack_coverage` | 122–128 | `float` | 可选 | `1.0` | — | `ge=0.0, le=1.0` | 无 |
| `pack_fraction` | 129–135 | `float` | 可选 | `1.0` | — | `ge=0.0, le=1.0` | 无 |
| `degraded_reason` | 136–142 | `str` | 可选 | `""` | —（自由字符串；四类分类学未强制） | 无 | 无 |

#### 3.2.4 `VerificationSet`（L153–161）— 2 个字段，0 必填，无校验器

<!--cite file="codeark/models/schemas.py" line="153" />
```python
class VerificationSet(BaseModel):
    """验证 Agent 的整体输出：对全部假设的裁决列表。"""

    results: list[VerificationResult] = Field(
        default_factory=list, description="全部假设的验证裁决"
    )
    summary: str = Field(
        default="", description="验证阶段总结：哪些确认/证伪/待复核，及共性原因"
    )
```

- 事实：全部可选。`results` 默认空列表；`summary` 默认空串。`VerificationSet()` 空输入合法。`results` 同样**没有** None→空列表校验器。
- P2 改写方式：照搬。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `results` | 156–158 | `list[VerificationResult]` | 可选 | `default_factory=list` → `[]` | — | 无 | 无 |
| `summary` | 159–161 | `str` | 可选 | `""` | — | 无 | 无 |

#### 3.2.5 `AttackChain`（L165–172）— 5 个字段，2 必填，无校验器

<!--cite file="codeark/models/schemas.py" line="165" />
```python
class AttackChain(BaseModel):
    """深挖 Agent 对 confirmed 漏洞的攻击链推演。"""

    title: str = Field(default="", description="攻击链标题（缺省由渲染层补'攻击链 N'）")
    preconditions: list[str] = Field(default_factory=list)
    lateral_moves: list[str] = Field(default_factory=list)
    impact: str
    remediation: str
```

- 事实：`title` 可选默认空串（注释：缺省由渲染层补「攻击链 N」）；`preconditions`、`lateral_moves` 可选默认空列表且没有 description；`impact`、`remediation` 必填。`preconditions` / `lateral_moves` **没有** None→空列表校验器。
- P2 改写方式：照搬；**`title` 等三个有默认值的字段排在必填的 `impact` / `remediation` 之前**（§3.7 R1）。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `title` | 168 | `str` | 可选 | `""` | — | 无 | 无 |
| `preconditions` | 169 | `list[str]` | 可选 | `default_factory=list` → `[]` | — | 无 | 无 |
| `lateral_moves` | 170 | `list[str]` | 可选 | `default_factory=list` → `[]` | — | 无 | 无 |
| `impact` | 171 | `str` | 必填 | — | — | 无 | 无 |
| `remediation` | 172 | `str` | 必填 | — | — | 无 | 无 |

#### 3.2.6 `FinalReportFinding`（L195–216）— 11 个字段，3 必填，1 个校验器

<!--cite file="codeark/models/schemas.py" line="195" />
```python
class FinalReportFinding(BaseModel):
    """裁判官定稿里的单条漏洞条目（CONFIRMED 且攻击链完整）。"""

    title: str
    vuln_type: str
    file_path: str
    line_start: int = 0
    line_end: int = 0
    code_snippet: str = ""
    severity: str = "high"
    confidence: float = Field(
        default=0.9,
        description="D5 强制数字型（0~1；历史 'high'/'0.9' 双形态在解析口收敛）",
    )
```

- 事实：`title` / `vuln_type` / `file_path` 必填。其余用裸默认值语法（不是 `Field(...)`，因此 JSON Schema 里**没有 description**）：`line_start` / `line_end` 默认 0、`code_snippet` 默认空串、`severity` 默认 `"high"` 且是**自由字符串**（不是 Literal，`"critical"`、`"Critical"`、`""` 都合法）。`confidence` 默认 0.9，**`Field` 本身没有 ge/le**，范围由校验器保证。
- P2 改写方式：照搬默认值；`severity` 不收紧为枚举；`confidence` 的归一化见 §3.3 V1。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="209" />
```python
    evidence: str = ""
    attack_path: str = ""
    remediation: str = ""
```

- 事实：最后三个字段，全部可选、默认空串、裸语法。
- P2 改写方式：照搬。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `title` | 198 | `str` | 必填 | — | — | 无 | 无 |
| `vuln_type` | 199 | `str` | 必填 | — | — | 无 | 无 |
| `file_path` | 200 | `str` | 必填 | — | — | 无 | 无 |
| `line_start` | 201 | `int` | 可选 | `0` | — | 无 | 无 |
| `line_end` | 202 | `int` | 可选 | `0` | — | 无 | 无 |
| `code_snippet` | 203 | `str` | 可选 | `""` | — | 无 | 无 |
| `severity` | 204 | `str` | 可选 | `"high"` | —（自由字符串） | 无 | 无 |
| `confidence` | 205–208 | `float` | 可选 | `0.9` | — | Field 无 ge/le；由校验器 V1 保证落在 [0,1] | 无 |
| `evidence` | 209 | `str` | 可选 | `""` | — | 无 | 无 |
| `attack_path` | 210 | `str` | 可选 | `""` | — | 无 | 无 |
| `remediation` | 211 | `str` | 可选 | `""` | — | 无 | 无 |

#### 3.2.7 `FinalReportRefuted`（L219–231）— 4 个字段，0 必填，1 个校验器

<!--cite file="codeark/models/schemas.py" line="219" />
```python
class FinalReportRefuted(BaseModel):
    """D5（台账语义类 #6）：已证伪假设的透传条目——驳判理由进最终报告，
    arbiter 禁把已证伪假设定性当事实写进 conclusion。"""

    hypothesis_id: str = ""
    title: str = ""
    reason: str = Field(default="", description="驳判理由（=verify evidence 原文）")
    confidence: float = Field(default=0.9, description="驳判置信（0~1）")
```

- 事实：全部可选，`FinalReportRefuted()` 空输入合法。`reason` 默认空串；`confidence` 默认 0.9，**`Field` 本身没有 ge/le**，范围由校验器 V2 保证。该类**不在 `__all__`**。
- P2 改写方式：照搬默认值；`confidence` 归一化见 §3.3 V2。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `hypothesis_id` | 223 | `str` | 可选 | `""` | — | 无 | 无 |
| `title` | 224 | `str` | 可选 | `""` | — | 无 | 无 |
| `reason` | 225 | `str` | 可选 | `""` | — | 无 | 无 |
| `confidence` | 226 | `float` | 可选 | `0.9` | — | Field 无 ge/le；由校验器 V2 保证落在 [0,1] | 无 |

#### 3.2.8 `FinalReport`（L234–253）— 3 个字段，0 必填，1 个校验器

<!--cite file="codeark/models/schemas.py" line="234" />
```python
class FinalReport(BaseModel):
    """裁判官的多源合议定稿（供报告 Agent 排版，非成品文档）。"""

    findings: list[FinalReportFinding] = Field(
        default_factory=list, description="CONFIRMED 且攻击链完整的漏洞条目"
    )
    refuted_on_intended: list[FinalReportRefuted] = Field(
        default_factory=list,
        description="D5 透传：REFUTED 裁决及其理由（理由不透传=报告层盲区，台账 #6）",
    )
    conclusion: str = Field(
        default="", description="整体结论：风险概况、主要威胁、建议"
    )
```

- 事实：全部可选，`FinalReport()` 空输入合法。`findings` 与 `refuted_on_intended` 默认空列表，`conclusion` 默认空串。字段名 `refuted_on_intended` 是对外 JSON 键，必须逐字保留。
- P2 改写方式：照搬默认值；两个列表字段的 None 处理见 §3.3 V3。
- 原语义可否保留：能。
- 不确定项：无。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `findings` | 237–239 | `list[FinalReportFinding]` | 可选 | `default_factory=list` → `[]` | — | 无（None→`[]` 由校验器 V3 处理） | 无 |
| `refuted_on_intended` | 240–243 | `list[FinalReportRefuted]` | 可选 | `default_factory=list` → `[]` | — | 无（None→`[]` 由校验器 V3 处理） | 无 |
| `conclusion` | 244–246 | `str` | 可选 | `""` | — | 无 | 无 |

#### 3.2.9 `AgentHandoff`（L257–264）— 5 个字段，5 必填，无校验器

<!--cite file="codeark/models/schemas.py" line="257" />
```python
class AgentHandoff(BaseModel):
    """Agent 间交接的标准格式：传摘要与结构化数据，不传全对话。"""

    from_agent: str
    to_agent: str
    context_summary: str
    structured_data: dict
    instructions: str
```

- 事实：5 个字段全部必填、全部没有默认值与 description；`structured_data` 是**裸 `dict`**（不约束键值类型）。该类是文件最后一行所在的类（L264 是文件末行，无换行符）。`git grep -w AgentHandoff -- "*.py"` 全仓库只命中 L23 与 L257，即**零引用**；仅在 `docs/REFACTOR-PLAN.md:214`、`docs/TECH-STACK.md:108`、`reports/BLUEPRINT_v2.1.md:237` 被提及（行号来自 grep）。L256 的分节注释写明「预留」。
- P2 改写方式：按 BRIEF §1.5「不搬迁」口径可以不搬；若要保留契约完整性则照搬，必填检查 + `dict` 类型检查即可。
- 原语义可否保留：能（但属预留死代码）。
- 不确定项：是否需要为未来兼容而保留——需 GPT 裁定（§8 U8）。

| 字段 | 行号 | 类型注解 | 必填/可选 | 默认值 | Literal 取值 | 数值范围 / 长度约束 | 别名 / 序列化别名 |
|---|---|---|---|---|---|---|---|
| `from_agent` | 260 | `str` | 必填 | — | — | 无 | 无 |
| `to_agent` | 261 | `str` | 必填 | — | — | 无 | 无 |
| `context_summary` | 262 | `str` | 必填 | — | — | 无 | 无 |
| `structured_data` | 263 | `dict`（裸，未参数化） | 必填 | — | — | 无 | 无 |
| `instructions` | 264 | `str` | 必填 | — | — | 无 | 无 |

### 3.3 专项 2：校验器逐字卡片与完整逻辑

**总量**：`@field_validator` 装饰器 3 处（L213、L228、L248），全部 `mode="before"`，全部 `@classmethod`；**`model_validator` 0 个**；`mode="after"` / `mode="wrap"` 0 个。没有任何校验器做 strip、lower 或 None 转换以外的事情。

#### V0 两个校验器共用的私有转换函数 `_coerce_confidence_number`（L176–192）

<!--cite file="codeark/models/schemas.py" line="176" />
```python
def _coerce_confidence_number(value: object) -> float:
    """D5（台账契约类 #2）：FinalReport confidence 强制数字型——历史双形态
    （0.9 vs "0.9" vs "high"）在解析口一次性收敛，schema 重试自愈路径退役。
    映射 high→0.9 / medium→0.6 / low→0.3（与 D1 三档兜底枚举同表）；数字串直转；
    非法值保守落 0.5（不炸校验，同 D2 junk 容忍口径）；越界夹取 [0,1]。"""
```

- 事实：函数签名与文档串。设计意图：历史输出的三种形态（数字 0.9、数字串 "0.9"、枚举 "high"）在解析口一次性收敛为数字；非法值不炸校验而是保守落 0.5；越界夹取到 [0,1]。
- P2 改写方式：整函数逐字搬运。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/models/schemas.py" line="181" />
```python
    try:
        if isinstance(value, bool):
            return 0.5
        if isinstance(value, (int, float)):
            return max(0.0, min(1.0, float(value)))
        s = str(value).strip().lower()
        tiers = {"high": 0.9, "medium": 0.6, "low": 0.3}
        if s in tiers:
            return tiers[s]
        return max(0.0, min(1.0, float(s)))
    except (TypeError, ValueError):
        return 0.5
```

- 事实：完整逻辑按顺序为：
  1. bool → **0.5**（bool 判断放在 int/float 之前，因为 bool 是 int 的子类）。
  2. int / float → `float(value)` 后夹取到 [0,1]（1.5→1.0，-0.1→0.0）。
  3. 其他类型 → `str(value).strip().lower()`（**去空格 + 转小写**，所以 `"MEDIUM"`、`" high "` 都能命中）→ 查**函数内的局部字典** `tiers`（与 L30 的 `_CONFEnum_TO_FLOAT` 数值相同但是另一份拷贝）→ 命中返回 0.9/0.6/0.3。
  4. 未命中 → 当作数字串 `float(s)` 再夹取（`"0.9"`→0.9，`"1.5"`→1.0，`"-0.1"`→0.0）。
  5. 以上任何一步抛 `TypeError` / `ValueError` → **返回 0.5**（`None`→`"none"`→`float` 失败→0.5；`""`→0.5；`"junk"`→0.5；list / dict → 0.5）。
  **该函数永远不抛异常，且恒返回 float。**
- P2 改写方式：逐字搬运；务必保留「bool 先于 int/float」「局部 tiers」「0.5 兜底」「夹取」四个要点，以及 `except` 只捕获 `TypeError / ValueError`。
- 原语义可否保留：能。
- 不确定项：NaN 输入的结果是推导的（`min(1.0, nan)` 得 1.0，于是 `float("nan")` 与 `"nan"` 都会落到 1.0 而非 0.5），未执行验证，见 §8 U4。

| 输入 | 走的分支 | 输出 | 依据 |
|---|---|---|---|
| `True` / `False` | 第 1 步 | `0.5` | L182–183 |
| `0.75`、`1`、`0` | 第 2 步 | `0.75` / `1.0` / `0.0` | L184–185 |
| `1.5`、`2` | 第 2 步 | `1.0` | L185 夹取 |
| `-0.1` | 第 2 步 | `0.0` | L185 夹取 |
| `"high"`、`"HIGH"`、`" high "` | 第 3 步 | `0.9` | L186–189 |
| `"MEDIUM"` | 第 3 步 | `0.6` | L186–189 |
| `"low"` | 第 3 步 | `0.3` | L186–189 |
| `"0.9"`、`" 0.9 "` | 第 4 步 | `0.9` | L190 |
| `"1.5"`、`"-0.1"` | 第 4 步 | `1.0` / `0.0` | L190 |
| `"junk"`、`""`、`None`、`list`、`dict` | 第 5 步 | `0.5` | L191–192 |

测试锚（行号来自 Read）：`codeark/tests/test_final_report_contract.py:51-59` 的参数化用例 `("high",0.9) ("MEDIUM",0.6) ("low",0.3) ("0.9",0.9) (0.75,0.75) (1.5,1.0) (-0.1,0.0) ("junk",0.5)` 与上表一致。

#### V1 `FinalReportFinding._conf_number`（L213–216）

<!--cite file="codeark/models/schemas.py" line="213" />
```python
    @field_validator("confidence", mode="before")
    @classmethod
    def _conf_number(cls, v: object) -> float:
        return _coerce_confidence_number(v)
```

- 事实：只挂在 `FinalReportFinding.confidence` 一个字段上，`mode="before"` 表示在 pydantic 自带的 float 校验**之前**拿到原始值。逻辑就是原样转交 V0。触发规则（库语义）：输入里有 `confidence` 这个键时才触发（**显式 `null` 也触发**→0.5）；键缺失时走默认 0.9，**不触发**（默认 `validate_default=False`）。构造器 `FinalReportFinding(..., confidence=X)` 与 `model_validate({...})` 走同一套校验。由于 V0 恒返回 float，这一字段**永远不会成为校验失败的原因**。
- P2 改写方式：在 `from_dict` / `__post_init__` 里对 `confidence` 先做 V0 再赋值；缺键时保持 0.9（对 0.9 做 V0 结果不变，所以即便对默认值也执行 V0 也等价）。
- 原语义可否保留：能。
- 不确定项：无。

#### V2 `FinalReportRefuted._conf_number`（L228–231）

<!--cite file="codeark/models/schemas.py" line="228" />
```python
    @field_validator("confidence", mode="before")
    @classmethod
    def _conf_number(cls, v: object) -> float:
        return _coerce_confidence_number(v)
```

- 事实：与 V1 **方法名相同、函数体相同**，只是挂在 `FinalReportRefuted.confidence` 上；触发规则与「永不校验失败」的结论同 V1。缺键默认 0.9。
- P2 改写方式：两个类共用同一个手写归一化步骤即可。
- 原语义可否保留：能。
- 不确定项：无。

#### V3 `FinalReport._none_to_empty_list`（L248–253）

<!--cite file="codeark/models/schemas.py" line="248" />
```python
    @field_validator("findings", "refuted_on_intended", mode="before")
    @classmethod
    def _none_to_empty_list(cls, v: object) -> object:
        # D5 打磨（2026-11-08 DSW 块 4 实测）：模型首调传 null 被 schema 拒→
        # 多花一次重试；None 就地收敛空列表，该重试路径退役
        return [] if v is None else v
```

- 事实：一个函数同时挂在 `findings` 与 `refuted_on_intended` 两个字段上（pydantic 对每个字段各调用一次，入参是该字段的原始值）。逻辑只有一行：**`None` → `[]`，其他值原样透传**。只处理 Python `None`（即 JSON `null`）；传字符串、数字、字典等仍会交给 pydantic 的 list 校验并失败。键缺失时走 `default_factory=list`，不触发，结果同样是 `[]`。只作用于 `FinalReport` 的顶层两个字段，不递归。目的见注释：模型首调传 `null` 被 schema 拒绝会多花一次重试，就地收敛后该重试路径退役。
- P2 改写方式：在 `from_dict` 里对这两个键做 `None → []`；**不要**推广到其他模型的列表字段（它们原本会拒绝 None，见 §3.7 R5）。
- 原语义可否保留：能。
- 不确定项：无。

测试锚：`codeark/tests/test_final_report_contract.py:69-72` 断言 `FinalReport.model_validate({"findings": None, "refuted_on_intended": None})` 后两个字段均为 `[]`（行号来自 Read）。

<!--cite file="codeark/tests/test_final_report_contract.py" line="51" -->
```python
@pytest.mark.parametrize("raw,want", [
    ("high", 0.9), ("MEDIUM", 0.6), ("low", 0.3),
    ("0.9", 0.9), (0.75, 0.75), (1.5, 1.0), (-0.1, 0.0), ("junk", 0.5),
])
```

- 事实：V1 / V2 的现有测试锚，对 `FinalReportFinding` 与 `FinalReportRefuted` 的构造器各跑一遍这 8 组输入。
- P2 改写方式：这 8 组用例应原样移植为 P2 手写校验的单测。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/tests/test_final_report_contract.py" line="69" />
```python
def test_none_list_fields_coerced_to_empty():
    # D5 打磨（块 4 实测）：模型首调传 null → 就地收敛空列表，schema 重试退役
    r = FinalReport.model_validate({"findings": None, "refuted_on_intended": None})
    assert r.findings == [] and r.refuted_on_intended == []
```

- 事实：V3 的现有测试锚。
- P2 改写方式：原样移植为 P2 单测。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/tests/test_sprint_day2.py" line="57" />
```python
def test_confidence_to_float_rules():
    assert confidence_to_float("high") == 0.9
    assert confidence_to_float("medium") == 0.6
    assert confidence_to_float("low") == 0.3
    assert confidence_to_float(0.75) == 0.75
    assert confidence_to_float(2) == 1.0        # 数值夹取 [0,1]
    try:
        confidence_to_float("super")
        assert False, "未知枚举应抛 ValueError"
    except ValueError:
        pass
```

- 事实：`confidence_to_float` 的现有测试锚：三档枚举、数值夹取、未知枚举抛 `ValueError`。
- P2 改写方式：原样移植为 P2 单测。
- 原语义可否保留：能。
- 不确定项：无。

**两套 confidence 转换的差异（最易被合并成一个函数而改变行为）**：

| 维度 | `confidence_to_float`（L33–45） | `_coerce_confidence_number`（L176–192） |
|---|---|---|
| 用途 | schema 之外，verify 文本兜底路径 | schema 之内，V1 / V2 的校验器 |
| 未知枚举字符串 | **抛 `ValueError`** | 返回 0.5 |
| `None` / list / dict | `float()` 抛 `TypeError`，不捕获 | 返回 0.5 |
| `bool` | `float(True)` → 1.0 | 0.5 |
| 数字串 `"0.9"` | 当未知枚举抛 `ValueError` | 0.9 |
| 映射表 | 模块级 `_CONFEnum_TO_FLOAT`（L30） | 函数内局部 `tiers`（L187），数值相同但是另一份拷贝 |
| 去空格 / 小写 | 有（L39） | 有（L186） |
| 报错文案随语言切换 | 有（L41 调 `is_en()`） | 不抛错，无文案 |

### 3.4 专项 3：模型级配置及其对 `model_dump` / `model_validate` / round-trip 的影响

<!--cite file="codeark/models/schemas.py" line="49" -->
```python
class VulnHypothesis(BaseModel):
    """侦察 Agent 提出的单条漏洞假设（尚未验证，仅候选）。"""

    id: str = Field(
```

- 事实：本卡是 9 个类之一的形式：类语句与第一个字段之间**没有任何配置块**（另外 8 个类同形，见 §3.2 各卡）。全文件**没有任何 `model_config`、`ConfigDict`、`populate_by_name`、`extra`、`alias_generator`、`validate_assignment`、`validate_default`、`str_strip_whitespace`、`strict`**（grep 计数均为 0，依据 §3.0 第一张卡片的导入行——只导入了三个名字）。因此 9 个模型全部沿用 pydantic v2 默认配置。以下均为**库语义，未执行验证**：
  1. `extra="ignore"`：输入里的未知键被**静默丢弃**，不报错，也不会出现在 `model_dump()` 里。
  2. `strict=False`（lax 模式）：存在隐式类型转换。`str` 字段**不接受** int / float / bool；`int` 字段接受 `"12"`、`12.0`、`True`，拒绝 `12.7`；`float` 字段接受 `"0.9"`、`1`、`True`，拒绝 `"high"`；`bool` 字段接受 `0/1`、`"true"/"false"/"yes"/"no"/"on"/"off"` 等不区分大小写的写法；`list[X]` 接受元组等序列并逐项校验 X，拒绝 `None` 与 `str`。
  3. `validate_assignment=False`：构造完成后给属性赋值**不校验**（`assign_hypothesis_ids` L150、`_apply_governance` 的多处赋值都依赖这一点）。
  4. `validate_default=False`：默认值不经校验，before 校验器对缺键不触发。
  5. `from_attributes=False`：`model_validate` 只接受 dict / mapping，不接受任意对象或 JSON 字符串（JSON 字符串需先 `json.loads` 或用 `model_validate_json`）。
  6. 无 alias：输入键 = 输出键 = 字段名；`model_dump()` 的 `by_alias` 无意义；嵌套模型递归展开为 dict。
  7. `model_dump()` 默认参数（`exclude_none=False`、`exclude_defaults=False`、`exclude_unset=False`）：**输出全部字段**，包括默认值与 `None`（所以 `evidence_source` 为 None 时输出 `"evidence_source": null`）。键顺序 = 字段定义顺序。
  8. `model_dump_json()` 等价的 JSON 形态：`None`→`null`，Literal 输出普通字符串。
  9. round-trip 无损：所有字段类型都是 JSON 原生类型，`model_validate(model_dump())` 与 `model_validate_json(model_dump_json())` 都能还原；`VulnHypothesis.confidence` 输出 `"high"` 再读回仍匹配 Literal；`evidence_source` 的 `None` 再读回合法。
  10. 构造即校验：`VulnHypothesis(...)`、`VerificationResult(**kw)` 与 `model_validate` 走同一套校验。
- P2 改写方式：手写 `from_dict(d)`（对应 `model_validate` / 构造器）与 `to_dict()`（对应 `model_dump`）两个方法；`from_dict` 必须：缺键取默认、未知键忽略、必填缺失报错、逐字段类型检查、嵌套列表逐项递归、在类型检查**之前**跑 V1 / V2 / V3。是否复刻 lax 隐式转换需裁定（§3.7 R8）。
- 原语义可否保留：部分不能——lax 模式的隐式转换细节若不复刻，边界输入的通过/拒绝结果会变化；`extra="ignore"`、默认值、必填、round-trip 均可保真。
- 不确定项：§8 U2。

### 3.5 专项 4：哪些模型是大模型「结构化输出」的 response schema

全仓库（含测试与脚本）`structured_output_model` 的出现点为：4 处生产代码、1 处 eval（`eval/run_single_agent.py:62`）、1 处测试断言（`codeark/tests/test_verify_evidence.py:316`）、smoke 脚本的注释与打印（`scripts/smoke/scout_loop_v2_smoke.py:4, 42`）；以上行号均来自 `git grep -n -w structured_output_model -- "*.py"`。另注：`schemas.py` L83 与 L164 的分节注释分别写着「验证 Agent 输出（预留）」「深挖 Agent 输出（预留）」，但 `VerificationSet` / `VerificationResult` 实际已是生产 response schema，这两处注释已过时；只有 `AttackChain`（未作 response schema）与 `AgentHandoff`（零引用，L256 注释「预留」）的「预留」与事实相符。

<!--cite file="codeark/agents/scout_agent.py" line="187" />
```python
    return Agent(
        name="scout_agent",
        system_prompt=SCOUT_PROFILES[_resolve_profile(profile)],
        tools=tools,
        structured_output_model=HypothesisSet,
        model=model or _make_fallback_scout(),
    )
```

- 事实：`HypothesisSet` 是 Scout Agent 的直接 response schema，嵌套的 `VulnHypothesis` 随之进入。
- P2 改写方式：改为同步端口调用 + 手写 JSON Schema 随请求下发 + 手写校验 `HypothesisSet.from_dict`。
- 原语义可否保留：部分不能——provider 侧的约束生成依赖 strands，见 §8 N2。
- 不确定项：§8 U3。

<!--cite file="codeark/agents/verify_agent.py" line="151" />
```python
    return Agent(
        name="verify_agent",
        system_prompt=VERIFY_SYSTEM_PROMPT,
        tools=tools,
        structured_output_model=VerificationSet,
        model=model or _make_model_fallback(),
    )
```

- 事实：`VerificationSet` 是（多假设）Verify Agent 的直接 response schema，嵌套的 `VerificationResult` 随之进入。
- P2 改写方式：同上。
- 原语义可否保留：部分不能（同上）。
- 不确定项：§8 U3。

<!--cite file="codeark/agents/verify_agent.py" line="529" />
```python
    kwargs = {"structured_output_model": VerificationResult} if structured else {}
```

- 事实：单假设 Verify Agent 在 `structured` 为真时把**单个** `VerificationResult` 直接作为 response schema；为假时不带 schema，走纯文本 + 手工解析（`_coerce_verification`）。
- P2 改写方式：同上，并保留「结构化 / 纯文本」两种模式的分叉。
- 原语义可否保留：部分不能（同上）。
- 不确定项：§8 U3。

<!--cite file="codeark/agents/arbiter_agent.py" line="156" />
```python
    return Agent(
        name="arbiter_agent",
        system_prompt=ARBITER_SYSTEM_PROMPT,
        tools=[],
        structured_output_model=FinalReport,
        model=model or _make_model_fallback(),
    )
```

- 事实：`FinalReport` 是 Arbiter 的直接 response schema，嵌套的 `FinalReportFinding` / `FinalReportRefuted` 随之进入。
- P2 改写方式：同上。
- 原语义可否保留：部分不能（同上）。
- 不确定项：§8 U3。

<!--cite file="codeark/agents/deepen_agent.py" line="204" />
```python
    return Agent(
        name="deepen_agent",
        system_prompt=DEEPEN_SYSTEM_PROMPT,
        tools=[],
        model=model or _make_model_fallback(),
    )
```

- 事实：`build_deepen_agent` 构造的 Agent **没有** `structured_output_model`，所以 `AttackChain` 不是 response schema。
- P2 改写方式：`AttackChain` 只作为文本解析后的校验目标搬运。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/deepen_agent.py" line="156" />
```python
                    elif isinstance(item, dict):
                        try:
                            chains.append(AttackChain.model_validate(item))
```

- 事实：`AttackChain` 实例的来源是从模型自由文本里截取 JSON（`_parse_attack_chains`，`deepen_agent.py:143` 起，行号来自 grep）后逐项 `model_validate`，或直接用关键字构造（`deepen_agent.py:134, 284, 415`，行号来自 grep）。
- P2 改写方式：调用 `AttackChain.from_dict(item)`。
- 原语义可否保留：能。
- 不确定项：无。

| 模型 | 角色 | 证据（文件:行） | 备注 |
|---|---|---|---|
| `HypothesisSet` | **直接 response schema** | `codeark/agents/scout_agent.py:191` | 嵌套 `VulnHypothesis`；校验失败→备用模型重试（`scout_agent.py:274-291`） |
| `VulnHypothesis` | 嵌套 schema（经 `HypothesisSet` 进入 response schema）+ 内部数据对象 | `schemas.py:75`；`codeark/graph/pipeline.py:170` 显式导入（grep） | `assign_hypothesis_ids` 的操作对象 |
| `VerificationSet` | **直接 response schema** | `codeark/agents/verify_agent.py:155` | 嵌套 `VerificationResult` |
| `VerificationResult` | **直接 response schema（单假设）** + 嵌套 schema + 内部数据对象（三重角色） | `codeark/agents/verify_agent.py:529`；`schemas.py:156`；`codeark/agents/verify_agent.py:54, 64, 909` 的 `model_validate`（Read） | 最重的模型：带派生字段、治理归一化、降级记录 |
| `FinalReport` | **直接 response schema** | `codeark/agents/arbiter_agent.py:160`；`eval/run_single_agent.py:62`（eval，按 BRIEF 不搬迁，grep） | 嵌套 `FinalReportFinding` / `FinalReportRefuted` |
| `FinalReportFinding` | 嵌套 schema（随 `FinalReport`） | `schemas.py:237`；`codeark/agents/arbiter_agent.py:31` 显式导入 | 不在 `__all__` |
| `FinalReportRefuted` | 嵌套 schema（随 `FinalReport`） | `schemas.py:240`；`codeark/agents/arbiter_agent.py:32` 显式导入 | 不在 `__all__` |
| `AttackChain` | 文本解析后的校验目标，**非 response schema** | `codeark/agents/deepen_agent.py:158, 171`（行号来自 grep；156–158 已 Read） | `build_deepen_agent` 无 `structured_output_model` |
| `AgentHandoff` | 预留，**零引用** | 仅 `schemas.py:23, 257` | 只在 docs 中被提及 |

**治理归一化不在 schema 里**——以下两张卡片说明「派生字段模型不得产出」是靠 schema 之外的函数保证的，schema 本身对这些字段不做任何限制。

<!--cite file="codeark/agents/verify_agent.py" line="880" />
```python
    if _anchors_enabled():
        v.confidence = snap_confidence(v.confidence)
    src = (v.evidence_source or "").strip().lower()
    v.evidence_source = src if src in _VALID_EVIDENCE_SOURCES else None
    v.partial_grounding = bool(
        v.verdict == "CONFIRMED" and v.evidence_source == "library_knowledge")
    if _BARE_TIER_LABEL_RE.match((v.verification_method or "").strip()):
        v.verification_method = _METHOD_BY_SOURCE.get(
            v.evidence_source or "", "unspecified")
    v.starving = False
    v.pack_tokens = 0
    v.pack_coverage = 1.0
    v.pack_fraction = 1.0
    return v
```

- 事实：`_apply_governance`（定义在 `verify_agent.py:876`）在 `VerificationResult` 构造**之后**用属性赋值做：confidence 吸附、`evidence_source` 清洗（去空格 + 小写，非四值之一→None）、`partial_grounding` 派生、`verification_method` 清洗、`starving` / `pack_tokens` / `pack_coverage` / `pack_fraction` **清零**（覆盖模型可能填的任何值）。全部不触发校验。
- P2 改写方式：该函数照原样搬到 P2 的治理层；手写 dataclass 的属性赋值同样不校验，语义等价。**不要**把这些清洗逻辑塞进 schema 的 `from_dict`，否则构造即被改写，与原流程（先校验、后治理）不同。
- 原语义可否保留：能（`_anchors_enabled()` 另读环境变量 `ARCA_VERIFY_CONFIDENCE_ANCHORS`，`verify_agent.py:867`，属 verify_agent 调查员范围）。
- 不确定项：无。

<!--cite file="codeark/agents/verify_agent.py" line="469" />
```python
    return result.model_copy(update={
        "pack_tokens": tokens,
        "pack_coverage": round(coverage, 4),
        "pack_fraction": round(fraction, 4),
        "starving": starving,
    })
```

- 事实：`_stamp_pack_health`（`verify_agent.py:454` 起）用 `model_copy(update=...)` 回填四个「我方计算」字段；`model_copy(update=)` **不做校验**（库语义），且不改动原对象（返回副本）。
- P2 改写方式：提供「不校验的替换」方法（例如基于 `copy` + 属性赋值的 `replace_unchecked`）。**不能**用 `dataclasses.replace()`，它会重新跑 `__init__` / `__post_init__` 从而触发校验，与原语义不等价。
- 原语义可否保留：能（需选对替换原语）。
- 不确定项：无。

`confidence_to_float` 的唯一生产调用点（文本兜底路径在 schema 之外先转换枚举字符串，再交给 schema 校验）：

<!--cite file="codeark/agents/verify_agent.py" line="896" />
```python
def _coerce_verification(obj: dict, hyp) -> VerificationResult:
    """宽松归一化：confidence 兼容枚举字符串（写死转换规则），字段名容错。"""
    from codeark.models.schemas import confidence_to_float

    data = dict(obj)
    conf = data.get("confidence", 0.6)
    try:
        data["confidence"] = confidence_to_float(conf)
    except Exception:
        data["confidence"] = 0.6
    data.setdefault("hypothesis_id", getattr(hyp, "id", ""))
    data.setdefault("hypothesis_title", getattr(hyp, "title", ""))
    try:
        return _apply_governance(VerificationResult.model_validate(data))
```

- 事实：纯文本兜底路径先取 `confidence`（缺省 0.6），经 `confidence_to_float` 转换，任何异常都落 0.6，补齐 `hypothesis_id` / `hypothesis_title`，再 `VerificationResult.model_validate` 并治理。这解释了为什么 `VerificationResult.confidence` 在 schema 层只收数字：枚举字符串在这里被提前收敛。
- P2 改写方式：逐字搬运，仅把 `model_validate` 换成 `from_dict`、延迟导入改为注入的语言标志。
- 原语义可否保留：能。
- 不确定项：无。

### 3.6 专项 5：类与类之间的嵌套与引用关系

全部为代码内直接可见的关系（行号均来自 Read）：

| 从 | 到 | 关系 | 行号 |
|---|---|---|---|
| `HypothesisSet.hypotheses` | `VulnHypothesis` | 字段类型 `list[VulnHypothesis]` | L75 |
| `VerificationSet.results` | `VerificationResult` | 字段类型 `list[VerificationResult]` | L156 |
| `FinalReport.findings` | `FinalReportFinding` | 字段类型 `list[FinalReportFinding]` | L237 |
| `FinalReport.refuted_on_intended` | `FinalReportRefuted` | 字段类型 `list[FinalReportRefuted]` | L240 |
| `assign_hypothesis_ids(hypothesis_set)` | `HypothesisSet` → `VulnHypothesis.id` | 参数类型 + 就地写 `h.id` | L146、L150 |
| `FinalReportFinding._conf_number` | `_coerce_confidence_number` | 调用 | L216 → L176 |
| `FinalReportRefuted._conf_number` | `_coerce_confidence_number` | 调用 | L231 → L176 |
| `confidence_to_float` | `_CONFEnum_TO_FLOAT` | 查表 | L39 → L30 |
| `confidence_to_float` | `report_lang.is_en` | 调用（环境变量读取的入口） | L41 → `codeark/report_lang.py:18-19` |
| `_coerce_confidence_number` | （无） | 使用函数内局部 `tiers`，不引用 `_CONFEnum_TO_FLOAT` | L187 |

<!--cite file="codeark/models/schemas.py" line="237" />
```python
    findings: list[FinalReportFinding] = Field(
        default_factory=list, description="CONFIRMED 且攻击链完整的漏洞条目"
    )
    refuted_on_intended: list[FinalReportRefuted] = Field(
        default_factory=list,
        description="D5 透传：REFUTED 裁决及其理由（理由不透传=报告层盲区，台账 #6）",
    )
```

- 事实：`FinalReport` 的两个列表字段分别嵌套 `FinalReportFinding` 与 `FinalReportRefuted`（上表前四行的两个）；全文件没有前向引用、没有循环引用、没有自引用模型、没有 Enum 类；`AgentHandoff` 与其他任何模型没有字段级关联；`AttackChain` 与其他模型没有字段级关联。`FinalReportFinding` 与 `VulnHypothesis` 字段高度重合（`title` / `vuln_type` / `file_path` / `line_start` / `line_end` / `code_snippet` / `attack_path`），但**没有代码级引用**，只是语义上的镜像；`VerificationResult.hypothesis_id` 与 `VulnHypothesis.id`、`FinalReportRefuted.hypothesis_id` 之间也仅是语义对齐（见 L88 的 description）。
- P2 改写方式：按上表顺序自底向上定义 dataclass（叶子类在前：`VulnHypothesis`、`VerificationResult`、`FinalReportFinding`、`FinalReportRefuted`、`AttackChain`、`AgentHandoff`；容器类在后），嵌套校验逐层递归。
- 原语义可否保留：能。
- 不确定项：无。

### 3.7 专项 6：改成等价手写校验时的风险点清单

| 编号 | 风险 | 依据 | 建议 |
|---|---|---|---|
| R1 | **dataclass 字段顺序**：`VulnHypothesis`（`id` 有默认值排在必填字段前）、`VerificationResult`（`hypothesis_id`）、`AttackChain`（`title` / `preconditions` / `lateral_moves` 排在 `impact` / `remediation` 前）三个类，stdlib dataclass 会直接抛 `TypeError: non-default argument follows default argument` | L52–55、L87–90、L168–171 | 用 `kw_only=True` 或给必填字段配哨兵默认值；注意 pydantic 原本支持位置参数构造，`kw_only` 会失去这一能力 |
| R2 | **三种 confidence 口径不可混用**：`VulnHypothesis.confidence` 是 Literal 枚举（`0.9` 会被拒）；`VerificationResult.confidence` 是必填且带范围的 float（`"high"` 会被拒）；`FinalReportFinding/Refuted.confidence` 是「什么都收、永不失败」的可选 float | L64–66、L92、L205–216、L226–231 | 三处分别实现，不要抽一个通用 confidence 校验 |
| R3 | **两套转换函数的失败策略不同**：`confidence_to_float` 对未知枚举抛错、对 `None` 抛 `TypeError`、bool→1.0；`_coerce_confidence_number` 一律落 0.5、bool→0.5 | L38–45、L181–192 | 保留两个函数 |
| R4 | **去空格 / 大小写只发生在两处**（L39、L186）；两个 Literal 字段**不做** strip / lower，`"High"`、`"confirmed"`、`"CONFIRMED "` 必须被判为失败 | L64、L91 | 枚举校验用精确匹配 |
| R5 | **None→空列表只在 `FinalReport` 的两个字段**；`HypothesisSet.hypotheses`、`VerificationSet.results`、`AttackChain.preconditions` / `lateral_moves` 传 `null` 必须校验失败 | L248–253；对照 L75、L156、L169–170 | 不要「顺手」给所有列表字段加 None 兼容 |
| R6 | **before 校验器对缺键不触发、对显式 `null` 触发**：`FinalReportFinding` 缺 `confidence` → 0.9；`confidence: null` → 0.5。两者结果不同 | L213、L228；库语义 `validate_default=False` | `from_dict` 里区分「键不存在」与「键为 None」 |
| R7 | **未知键静默丢弃**：`extra="ignore"`，多出来的键不报错、不进输出。dataclass 的 `__init__` 遇到未知关键字会抛 `TypeError` | 库语义（无 `model_config`） | `from_dict` 先按字段名过滤输入 |
| R8 | **lax 隐式转换**：`str` 字段拒绝数字；`int` / `float` / `bool` 字段接受一部分字符串与数字写法。手写校验若用 `str(v)` 一把梭会变宽松，若用严格 `isinstance` 会变严格，两者都改变边界行为 | 库语义 | 需 GPT 裁定是否逐条复刻（§8 N3） |
| R9 | **构造后赋值与 `model_copy(update=)` 不校验**；`dataclasses.replace()` 会校验 | L150；`verify_agent.py:469-474` | 提供不校验的替换方法；属性赋值保持原样 |
| R10 | **`model_dump` 鸭子类型接口**：消费方用 `hasattr(x, "model_dump")` 识别并序列化模型（§6.2）；且 `model_dump()` 会输出 `None` 字段 | `codeark/graph/pipeline.py:56-57` 等 | 要么让 dataclass 提供同名 `model_dump()`，要么同步改这些调用点 |
| R11 | **四个「看起来像枚举」的字段其实是自由字符串**：`severity`（默认 `"high"`）、`vuln_type`、`evidence_source`、`degraded_reason` | L56–58、L95–100、L136–142、L204 | 不得收紧为 Literal |
| R12 | **无范围约束的整数**：`line_start` / `line_end`（`FinalReportFinding` 中默认 0）、`pack_tokens`，0 与负数在 schema 层合法 | L201–202、L118–121 | 不要加 `ge=1` 之类的约束 |
| R13 | **空输入合法性不一致**：`FinalReport()`、`VerificationSet()`、`FinalReportRefuted()` 合法；`HypothesisSet()` 因 `coverage_notes` 必填而不合法 | L78–80 对照 L237–246 | 逐类核对必填集合 |
| R14 | **`__all__` 不含 `FinalReportFinding` / `FinalReportRefuted`**，但 arbiter 显式导入它们 | L16–26；`arbiter_agent.py:31-32` | 新模块必须能被显式导入 |
| R15 | **包初始化耦合 strands**：`codeark/models/__init__.py` 先执行 `factory.py`，后者导入 strands（§5），所以 `schemas.py` 在主仓库无法脱离 strands 导入 | §5 卡片 | P2 中放入独立模块，不经过原包 `__init__` |
| R16 | **`is_en()` 读环境变量**，违反「分析核心不读环境变量」 | L12、L41 | 语言标志经 `ConfigSnapshot` 注入 |
| R17 | **description / docstring 可能是 prompt 的一部分**：Field 的 description 与类 docstring 会进入 pydantic 生成的 JSON Schema（库语义），手写 JSON Schema 时必须逐字保留 | 全文件 | 把带 `description` 的字段的说明文本与类 docstring 当作契约文本逐字搬运 |
| R18 | **嵌套列表逐项校验、整体一次报错**：列表中任一项不合格，整个顶层模型校验失败（库语义：pydantic 聚合所有错误后抛一个 `ValidationError`）。调用方只记录异常类型名与消息 | `codeark/agents/scout_agent.py:280, 283-284` | P2 的校验错误至少要带类型名与可读消息 |
| R19 | **NaN 边界**（推导，未执行）：`min(1.0, nan)` 得 1.0，`confidence_to_float` 与 `_coerce_confidence_number` 遇 NaN 会得到 1.0 而不是 0.5 | L45、L185、L190 | 见 §8 U4 |
| R20 | **调用方依赖的 pydantic API 名**：`model_validate`、`model_dump`、`model_dump_json`、`model_copy`、`structured_output_model`、`model_fields`（未在生产代码使用）需逐一映射 | §4 表 | 按 §4 的映射表改写调用点 |

## 4. 调用点清单

本文件内**没有**模型调用、工具调用、重试、文件读写、子进程、网络、async。下表第一部分是 `schemas.py` 自身的调用点，第二部分是其他文件对本文件所定义对象的使用点（P2 改写时必须一起处理；标注「grep」的行号来自 `git grep -n`，其余来自 Read）。

| 类型 | 文件:行号 | 现状 | P2 处置 |
|---|---|---|---|
| 第三方库（pydantic） | `codeark/models/schemas.py:14` | `from pydantic import BaseModel, Field, field_validator` | 删除，改 stdlib dataclass |
| 第三方库（pydantic `Field`） | `schemas.py:52-69, 75-80, 87-142, 156-161, 168, 198-211, 223-226, 237-246` | `Field(default=..., default_factory=..., ge=..., le=..., description=...)` | 字段默认值 + 手写约束；description 另存为手写 JSON Schema 文本 |
| 第三方库（pydantic 校验器） | `schemas.py:213-214, 228-229, 248-249` | `@field_validator(..., mode="before")` + `@classmethod` | 在 `from_dict` 中做前置归一化 |
| 环境变量（间接） | `schemas.py:12`（导入）、`schemas.py:41`（调用）→ `codeark/report_lang.py:19` | `is_en()` 读 `ARCA_REPORT_LANG`，决定未知枚举报错文案的语言 | 由适配层经 `ConfigSnapshot` 注入语言标志 |
| 相对导入 | `schemas.py:12` | `from ..report_lang import is_en` | 改为从新模块的配置对象取值 |
| 模型调用（response schema 绑定） | `codeark/agents/scout_agent.py:191` | `structured_output_model=HypothesisSet`（strands `Agent`，async 调用在 `scout_agent.py:269, 286`） | 同步端口调用 + 手写 JSON Schema + `from_dict` |
| 模型调用（response schema 绑定） | `codeark/agents/verify_agent.py:155` | `structured_output_model=VerificationSet` | 同上 |
| 模型调用（response schema 绑定） | `codeark/agents/verify_agent.py:529` | `structured_output_model=VerificationResult`（受 `structured` 开关控制） | 同上；保留纯文本分叉 |
| 模型调用（response schema 绑定） | `codeark/agents/arbiter_agent.py:160` | `structured_output_model=FinalReport` | 同上 |
| 模型调用（eval，不搬迁） | `eval/run_single_agent.py:62`（grep） | `structured_output_model=FinalReport` | 不搬迁 |
| 校验入口（model_validate） | `codeark/agents/scout_agent.py:276, 291`；`codeark/agents/verify_agent.py:54, 64, 909`（grep）；`codeark/agents/arbiter_agent.py:50, 64`；`codeark/agents/deepen_agent.py:158, 171`（行号来自 grep；156–158 已 Read）；`codeark/graph/pipeline.py:267`（grep）；`scripts/run-verify-tiers.py:114`（grep） | `X.model_validate(d)` | 改为 `X.from_dict(d)` |
| 关键字构造（等价于校验） | `codeark/agents/arbiter_agent.py:66`（`FinalReport(findings=parsed)`，列表形态兼容）；`codeark/agents/deepen_agent.py:134, 284, 415`（grep）；`codeark/agents/verify_agent.py:911` 起（降级记录） | `X(**kw)` | dataclass 构造 + `__post_init__` 校验 |
| 序列化（model_dump / model_dump_json） | `codeark/agents/arbiter_agent.py:200, 202, 205`；`codeark/graph/pipeline.py:57, 111`；`codeark/agents/report_agent.py:268, 277`；`codeark/agents/verify_agent.py:195, 982`（grep）；`codeark/agents/deepen_agent.py:406`（grep）；`codeark/agents/report_agent.py:808`（grep）；`codeark/dashboard.py:195`（grep，dashboard 不搬迁） | `x.model_dump()` / `x.model_dump_json(indent=2)` | 改为 `to_dict()` / `to_json()`；注意 `model_dump_json(indent=2)` 的缩进格式会影响进入 prompt 的字节数 |
| 鸭子类型探测 | `codeark/graph/pipeline.py:56, 110`；`codeark/agents/report_agent.py:268, 277, 808`（后两处 grep） | `hasattr(x, "model_dump")` | 改为 `isinstance(x, 数据类基类)` 或 `dataclasses.is_dataclass` |
| 无校验更新 | `codeark/agents/verify_agent.py:469-474`（`model_copy(update=...)`）；`codeark/graph/gate.py:123`（`model_copy(deep=True)`，grep） | 绕过校验的替换 / 深拷贝 | 不校验的替换方法 / `copy.deepcopy` |
| 属性直接赋值（无校验） | `schemas.py:150`；`codeark/agents/verify_agent.py:881-892`；`codeark/tests/test_sprint_day2.py:51` | 构造后改属性 | dataclass 行为相同，无需处理 |
| 类型判断 | `codeark/agents/scout_agent.py:272, 288`；`codeark/agents/verify_agent.py:50, 57`；`codeark/agents/arbiter_agent.py:46`；`codeark/agents/deepen_agent.py:154, 330, 355`（154 已 Read，330、355 来自 grep） | `isinstance(x, HypothesisSet)` 等 | dataclass 同样可用 `isinstance` |

**Q1（隔离）小结**：`schemas.py` 自身不把任何文件内容、路径、标签、工具结果或模型输出拼进 prompt——它只有静态的、我方编写的 description 与 docstring。它的**序列化产物**会进入下游 prompt：`codeark/agents/arbiter_agent.py:199-211` 把三份 `model_dump` / `model_dump_json` 结果放进 `sections`，再经 `render_sections(sections)`（`codeark.graph.quarantine`，`arbiter_agent.py:36` 导入）拼入 prompt，即落在 quarantine 数据块内；`verify_agent.py:195, 982`、`deepen_agent.py:406` 三处同类用法属其他调查员范围，本报告未逐行核对是否落在数据块内（§8 U6）。

<!--cite file="codeark/agents/arbiter_agent.py" line="199" -->
```python
    sections = {
        "<scout-hypothesis-set.json>": hypothesis_set.model_dump_json(indent=2),
        "<verification-results.json>": json.dumps(
            [v.model_dump() for v in verifications], ensure_ascii=False, indent=2
        ),
        "<attack-chains.json>": json.dumps(
            [c.model_dump() for c in attack_chains], ensure_ascii=False, indent=2
        ),
    }
```

- 事实：三个上游模型输出（`HypothesisSet`、`VerificationResult` 列表、`AttackChain` 列表）经 `model_dump_json(indent=2)` / `json.dumps(model_dump())` 序列化后作为三个 section，`arbiter_agent.py:211` 用 `render_sections(sections)` 拼入 prompt。
- P2 改写方式：序列化改用 dataclass 的 `to_dict()` / `to_json()`，输出键与顺序保持不变，仍交给已迁移的 `render_sections`。
- 原语义可否保留：能。
- 不确定项：无（是否完全落在隔离数据块内由 arbiter 调查员确认）。

## 5. 依赖剥离表

| 依赖 | 用在哪（行号） | 剥离后行为是否改变 | 建议 |
|---|---|---|---|
| `pydantic`（`BaseModel` / `Field` / `field_validator`） | `schemas.py:14`，以及全部 9 个模型 | **改变**：若不逐项复刻必填 / 默认值 / Literal / 范围 / 三个 before 校验器 / extra=ignore，校验行为会变 | 剥离并手写等价校验；以 §3.7 为核对清单 |
| `codeark.report_lang.is_en` | `schemas.py:12`（导入）、`schemas.py:41`（调用） | 不剥离则违反「分析核心不读环境变量」；剥离后只影响未知 confidence 枚举的报错文案语言，不影响任何校验结果 | 由适配层注入（`ConfigSnapshot` 的语言标志） |
| `codeark/models/__init__.py` → `factory.py` → `strands` | 触发点：任何 `from codeark.models.schemas import ...` 都会先执行包初始化 | 剥离后不再要求安装 strands，schema 行为不变 | 剥离：P2 中放入独立模块，不经过原包 `__init__` |
| `typing.Literal` | `schemas.py:10, 64, 91` | 不变 | stdlib，可保留作注解 |
| `__future__.annotations` | `schemas.py:8` | 不变 | stdlib，可保留 |

<!--cite file="codeark/report_lang.py" line="18" />
```python
def is_en() -> bool:
    return (os.environ.get("ARCA_REPORT_LANG") or "").strip().lower() == "en"
```

- 事实：`is_en()` 直接读环境变量 `ARCA_REPORT_LANG`，去空格、转小写后与 `"en"` 比较。`schemas.py` 对它的唯一调用在 L41，只用于选择 `ValueError` 文案。
- P2 改写方式：不在分析核心调用；由适配层读环境变量后把布尔值经 `ConfigSnapshot` 注入，`confidence_to_float` 增加一个语言参数（默认中文，保持与「env 未设 → 中文」一致）。
- 原语义可否保留：部分不能——原样调用违反 P2 约束；注入后可保真。
- 不确定项：无。

<!--cite file="codeark/models/__init__.py" line="1" />
```python
from .factory import (
    EndpointConfig,
    ModelProvider,
```

- 事实：`codeark/models/__init__.py` 的第一条语句就是导入 `.factory`（`codeark/__init__.py` 只有 5 行且无导入，已核对）。因此导入 `codeark.models.schemas` 必然先执行 `factory.py`。
- P2 改写方式：不沿用这个包结构。
- 原语义可否保留：能（与数据语义无关）。
- 不确定项：无。

<!--cite file="codeark/models/factory.py" line="21" />
```python
from strands.models import OpenAIModel, OpenAIResponsesModel
```

- 事实：`factory.py` 顶层导入 strands（`local_step.py:10`、`xml_model.py:6` 同样导入 strands，`factory.py:24, 26` 导入这两个模块，行号来自 grep）。所以主仓库里 `schemas.py` 事实上依赖 strands 才能被导入。
- P2 改写方式：`factory.py` 按 BRIEF §1.5 整体不搬迁。
- 原语义可否保留：不适用（属被剥离的依赖）。
- 不确定项：无。

## 6. 数据结构与 schema 清单

### 6.1 汇总

逐字段的完整表见 §3.2。合计 **9 个模型、56 个字段**：必填 25 个，可选 31 个；Literal 字段 2 个（L64、L91）；带 `ge/le` 的字段 3 个（L92、L122–128、L129–135）；`default_factory=list` 字段 6 个（L76、L157、L169、L170、L238、L241）。

| 模型 | 行号 | 字段数 | 必填字段 | 可选字段（默认值） | 嵌套 | 校验器 | 角色 |
|---|---|---|---|---|---|---|---|
| `VulnHypothesis` | 49–69 | 10 | title, vuln_type, file_path, line_start, line_end, code_snippet, attack_path, confidence, suggested_verification | id（`""`） | — | 无 | 嵌套 schema + 内部对象 |
| `HypothesisSet` | 72–80 | 2 | coverage_notes | hypotheses（`[]`） | `VulnHypothesis` | 无 | response schema |
| `VerificationResult` | 84–142 | 14 | hypothesis_title, verdict, confidence, evidence, verification_method | hypothesis_id（`""`）、evidence_source（None）、partial_grounding（False）、degraded（False）、starving（False）、pack_tokens（0）、pack_coverage（1.0）、pack_fraction（1.0）、degraded_reason（`""`） | — | 无 | response schema（单假设）+ 嵌套 + 内部对象 |
| `VerificationSet` | 153–161 | 2 | — | results（`[]`）、summary（`""`） | `VerificationResult` | 无 | response schema |
| `AttackChain` | 165–172 | 5 | impact, remediation | title（`""`）、preconditions（`[]`）、lateral_moves（`[]`） | — | 无 | 文本解析后的校验目标 |
| `FinalReportFinding` | 195–216 | 11 | title, vuln_type, file_path | line_start（0）、line_end（0）、code_snippet（`""`）、severity（`"high"`）、confidence（0.9）、evidence（`""`）、attack_path（`""`）、remediation（`""`） | — | V1 | 嵌套 schema |
| `FinalReportRefuted` | 219–231 | 4 | — | hypothesis_id（`""`）、title（`""`）、reason（`""`）、confidence（0.9） | — | V2 | 嵌套 schema |
| `FinalReport` | 234–253 | 3 | — | findings（`[]`）、refuted_on_intended（`[]`）、conclusion（`""`） | `FinalReportFinding`、`FinalReportRefuted` | V3 | response schema |
| `AgentHandoff` | 257–264 | 5 | from_agent, to_agent, context_summary, structured_data, instructions | — | — | 无 | 预留，零引用 |

字段数核对：10 + 2 + 14 + 2 + 5 + 11 + 4 + 3 + 5 = 56；必填 9 + 1 + 5 + 0 + 2 + 3 + 0 + 0 + 5 = 25。

### 6.2 序列化行为（`model_dump` / `model_dump_json`）

<!--cite file="codeark/agents/arbiter_agent.py" line="200" -->
```python
        "<scout-hypothesis-set.json>": hypothesis_set.model_dump_json(indent=2),
```

- 事实：调用方以 `model_dump_json(indent=2)` 把 `HypothesisSet` 整体序列化为 JSON 文本（无 `exclude_none` / `by_alias` 等参数）。另见 §3.4 第 7–9 条：输出全部字段、含默认值与 None、键顺序 = 定义顺序、无别名、嵌套递归、round-trip 无损。消费方一律用默认参数调用（`x.model_dump()` 或 `x.model_dump_json(indent=2)`），没有 `exclude_none` / `by_alias` / `exclude_defaults` 的用法（§4 表）。
- P2 改写方式：`to_dict()` 输出全部字段且保持键顺序；`to_json(indent=2)` 等价 `model_dump_json(indent=2)`（`ensure_ascii` 行为需对齐：pydantic 的 `model_dump_json` 默认不转义非 ASCII 字符，而调用方对 `json.dumps` 显式传了 `ensure_ascii=False`，两处都是非转义）。
- 原语义可否保留：能。
- 不确定项：pydantic `model_dump_json` 的浮点格式（如 `0.9` 是否输出 `0.9`、`1.0` 是否输出 `1.0`）与 stdlib `json.dumps` 是否逐字节一致，未执行比对（§8 U2）。

<!--cite file="codeark/graph/pipeline.py" line="54" -->
```python
def _jsonable(x: Any) -> Any:
    """pydantic 模型→dict / list 递归——供 meta 落盘 JSON。"""
    if hasattr(x, "model_dump"):
        return x.model_dump()
```

- 事实：pipeline 落盘 meta 时用 `hasattr(x, "model_dump")` 识别 pydantic 模型并递归转 dict（`pipeline.py:110-111` 的 `to_dict` 内同样写法）。
- P2 改写方式：若 dataclass 不提供 `model_dump` 方法，这两处判断会失效、模型对象会原样落进 `json.dumps` 而报错；必须同步改为 `isinstance` 或 `dataclasses.is_dataclass` 判断。
- 原语义可否保留：能（需同步改写）。
- 不确定项：无。

### 6.3 反序列化行为（`model_validate` / 构造器）

<!--cite file="codeark/agents/arbiter_agent.py" line="62" -->
```python
            try:
                if isinstance(parsed, dict):
                    return FinalReport.model_validate(parsed)
                if isinstance(parsed, list):
                    return FinalReport(findings=parsed)
```

- 事实：`_normalize_final_report` 对文本截取到的 JSON 区分对象与列表：对象走 `model_validate`，列表则用 `FinalReport(findings=parsed)` 包一层（历史输出的列表形态兼容）。另见 §3.4。`model_validate` 的输入来自三条路：strands 结构化输出得到的对象（已是模型实例则直接使用，如 `scout_agent.py:272`、`arbiter_agent.py:46`）、dict（`scout_agent.py:274-276`、`arbiter_agent.py:48-50`）、文本截取 JSON 后的 dict（`arbiter_agent.py:53-66`、`deepen_agent.py:144-158`，后者 171 行来自 grep）。另有一种**历史兼容**：arbiter 收到列表形态时用 `FinalReport(findings=parsed)` 包一层（`arbiter_agent.py:65-66`）。
- P2 改写方式：`from_dict` 覆盖 dict 输入；「已是实例则原样返回」的分支由调用方用 `isinstance` 处理。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/scout_agent.py" line="274" />
```python
    if isinstance(hyp, dict):
        try:
            return HypothesisSet.model_validate(hyp)
```

- 事实：Scout 对 dict 形态的结构化输出做 `HypothesisSet.model_validate`；失败且还有备用模型时重试备用模型（`scout_agent.py:277-291`），否则抛 `RuntimeError`（`scout_agent.py:279-281`）。
- P2 改写方式：改为 `HypothesisSet.from_dict(hyp)`；重试属 scout 调查员范围。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/tests/test_final_report_contract.py" line="62" />
```python
def test_confidence_default_and_old_archive_roundtrip():
    assert FinalReportFinding(title="t", vuln_type="x", file_path="f").confidence == 0.9
    # 旧归档 JSON（"high" 字符串）重放不炸且语义保持
    old = {"title": "t", "vuln_type": "x", "file_path": "f", "confidence": "high"}
    assert FinalReportFinding.model_validate(old).confidence == 0.9
```

- 事实：历史输出兼容的测试锚——旧归档里 `confidence` 是 `"high"` 字符串，重放时不炸且得到 0.9；缺键时默认 0.9。
- P2 改写方式：原样移植为 P2 单测，保证旧归档 JSON 可重放。
- 原语义可否保留：能。
- 不确定项：无。

### 6.4 JSON Schema 侧的影响（手写 schema 时必须对齐的点）

<!--cite file="codeark/models/schemas.py" line="64" -->
```python
    confidence: Literal["high", "medium", "low"] = Field(
        description="模型对假设的置信度：high/medium/low"
    )
```

- 事实：本卡是一个典型契约要素：`Literal` 的取值集合加上 `Field(description=...)` 的中文说明文字，二者都会进入由 pydantic 模型导出的 JSON Schema。本文件没有任何地方显式生成 JSON Schema；schema 由 strands 在结构化输出时从 pydantic 模型导出（具体机制在仓库外，见 §8 U3）。可以确定的契约要素：required 集合 = §6.1 的「必填字段」列；每个可选字段的 default 值；两个 Literal 的取值集合；三处 `ge/le`；`evidence_source` 的 `str | null`；`structured_data` 的裸 object；键名一律 snake_case（含 `refuted_on_intended`、`vuln_type`、`line_start`）；`Field(description=...)` 的说明文字（用裸默认值语法的字段没有 description）。
- P2 改写方式：手写一份 JSON Schema（或等价的请求侧约束描述），逐字保留 description；是否把 docstring 一并写入 description 取决于 strands 的实际行为，需裁定。
- 原语义可否保留：部分不能——若 P2 网关不支持 response_format / 约束生成，则只能事后校验。
- 不确定项：§8 U2、U3。

## 7. 降级与错误语义

本文件没有重试、超时、计数逻辑；它是被调用方。逐条列出本文件内所有会产生或吞掉错误的位置：

| 位置 | 触发条件 | 行为 | P2 处置 |
|---|---|---|---|
| `schemas.py:41-42` | `confidence_to_float` 收到未知枚举字符串 | 抛 `ValueError`，文案中英二选一 | 保留异常类型；文案经注入的语言标志选择 |
| `schemas.py:44` | `confidence_to_float` 收到非字符串且不可转 float 的值（如 `None`） | `float()` 的 `TypeError` / `ValueError` 不捕获、上抛 | 保留（不捕获） |
| `schemas.py:45` | 数值越界 | 夹取到 [0,1]，不报错 | 保留 |
| `schemas.py:182-183` | `_coerce_confidence_number` 收到 bool | 返回 0.5 | 保留 |
| `schemas.py:185, 190` | 数值越界 | 夹取到 [0,1] | 保留 |
| `schemas.py:191-192` | 任何无法解析的输入 | 返回 0.5，**不抛错** | 保留 |
| `schemas.py:253` | `FinalReport` 的两个列表字段显式为 `null` | 收敛为 `[]`；注释称此举让一次重试路径退役 | 保留 |
| 全部模型 | 必填缺失、类型不符、Literal 不匹配、`ge/le` 越界 | pydantic 抛 `ValidationError`，本文件不捕获、不降级 | 手写校验抛出同类异常，由调用方按原逻辑处理 |

调用方的降级路径（跨文件指针，供其他调查员对账）：

- `codeark/agents/scout_agent.py:274-291`：`HypothesisSet.model_validate` 失败 → 若有备用模型且未用过则重试备用模型 → 仍失败抛 `RuntimeError`；日志只记异常类型名与脱敏消息。
- `codeark/agents/arbiter_agent.py:44-67`（已 Read 的范围）：`_normalize_final_report` 依次尝试「已是实例 / dict / 文本截取 JSON（对象→`model_validate`，列表→`FinalReport(findings=parsed)`）」，全部失败返回 `None`，由重试或确定性兜底接管。
- `codeark/agents/verify_agent.py:896-915`：`confidence_to_float` 失败 → 0.6；`VerificationResult.model_validate` 失败 → 构造 `verdict="UNCERTAIN"`、`confidence=0.3` 的降级记录（`verify_agent.py:911` 起，后续字段未读完）。
- 承载降级 / 统计语义的字段：`degraded`（L106–110）、`degraded_reason`（L136–142）、`starving`（L111–117）、`pack_tokens` / `pack_coverage` / `pack_fraction`（L118–135）。这些字段在 schema 层都是普通可选字段，语义由写入方保证。

## 8. 不可保真项与不确定项汇总

### 不可保真项（4 条）

| 编号 | 是什么 | 为什么 | 需要谁裁定 |
|---|---|---|---|
| N1 | `confidence_to_float` 经 `is_en()` 间接读环境变量 `ARCA_REPORT_LANG` | P2 约束「分析核心不得读环境变量」；原样搬运即违规 | 无需裁定：按 BRIEF §1.3 由适配层经 `ConfigSnapshot` 注入即可保真 |
| N2 | strands 的 `structured_output_model` 提供的 provider 侧约束（把 pydantic 模型变成强制工具调用或 JSON Schema 约束生成） | P2 无 strands / pydantic；只能手写 JSON Schema 随请求下发。若 P2 网关不支持 response_format，则只能事后校验，校验失败率与重试次数会变化 | 需 GPT 裁定：P2 网关是否支持 response_format / 约束生成 |
| N3 | pydantic lax 模式的隐式类型转换 | 手写校验不复刻则边界输入的通过 / 拒绝结果改变（变严或变松）；逐条复刻工作量大且无源码可抄 | 需 GPT 裁定：是否逐条复刻，或接受「更严格」的口径并登记差异 |
| N4 | `model_dump` / `model_validate` / `model_copy` 这组方法名被多个文件以鸭子类型或直接调用的方式依赖 | dataclass 没有这些方法；不改调用点就会在运行时出错 | 无需裁定：按 §4 映射表同步改写调用点，或让 dataclass 提供同名方法 |

### 不确定项（8 条）

| 编号 | 不确定点 | 线索 / 依据 | 需要谁裁定 |
|---|---|---|---|
| U1 | BRIEF 与分工消息写的 HEAD `a93226a` 在仓库中不存在；实际 HEAD 为 `a96626a`（工作区 clean） | `git rev-parse HEAD` → `a96626a10ca4fa9a8c38291086670baee7a560b5`；`git cat-file -t a93226a` → `Not a valid object name` | 需协调方确认是否为笔误，以及是否需要基于别的提交重做 |
| U2 | pydantic 库语义（lax 隐式转换表、`extra="ignore"`、`validate_default=False`、docstring 是否进入 JSON Schema description、`model_dump_json` 的浮点 / 非 ASCII 格式）均为文档知识，未执行验证 | BRIEF 禁止运行代码；仓库内只有 `requirements.txt:9` 的版本范围 `>=2.9,<3` | 需 GPT 裁定是否另开可执行环境做差分测试（同一批输入分别喂 pydantic 与手写校验） |
| U3 | schema 如何下发给模型：`factory.py:56-57` 的注释说 strands 在结构化输出场景用 `{"tool": {"name": ...}}` 强制指定工具；`docs/postmortem-20260925-mi300x-local-e2e.md:30`（grep）说走 `response_format` 的 `json_schema`。两处描述不一致，且 strands 源码在仓库外 | 同左 | 需 GPT 裁定 P2 采用哪种下发方式；并确认 Field description 是否实际进入模型请求 |
| U4 | NaN 与 bool 的边界结果为推导：`confidence_to_float(True)` → 1.0；`confidence_to_float(float("nan"))`、`_coerce_confidence_number(float("nan"))`、`_coerce_confidence_number("nan")` → 1.0（`min(1.0, nan)` 得 1.0） | 按 Python 内置 `min` / `max` 与 `float` 的语义推导，未执行 | 需 GPT 裁定是否保留此怪异行为（保真优先则保留） |
| U5 | 仓库内另有 `engine/` 目录使用 pydantic（`engine/core/llm_client.py:257-266` 的 `schema.model_validate` / `schema.model_json_schema()`，行号来自 grep），它不导入 `codeark.models.schemas`，不在本文件范围 | grep 结果 | 需协调方确认 `engine/` 是否在 P2 搬迁范围内、是否已有调查员负责 |
| U6 | 以下行号只来自 `git grep -n`，未逐行 Read：`codeark/agents/verify_agent.py:195, 982`；`codeark/agents/deepen_agent.py:134, 143, 284, 330, 355, 406, 415`；`codeark/agents/report_agent.py:808`；`codeark/dashboard.py:195`；`codeark/graph/gate.py:123`；`codeark/graph/pipeline.py:170, 267`；`scripts/run-verify-tiers.py:114`；`eval/run_single_agent.py:62`；`codeark/models/factory.py:15-26`（该文件仅 50–71 已 Read）；以及各 `docs/*`、`reports/*`、`requirements*.txt`、`codeark/pyproject.toml` 中的行 | 属其他调查员的负责文件，或非代码文件 | 由对应调查员的报告核实 |
| U7 | pydantic 补丁版本未钉死：`requirements.txt:9` 与 `requirements-verify.txt:15` 为 `>=2.9,<3`；`codeark/pyproject.toml:10` 为 `>=2.13`；`docs/TECH-STACK.md:81` 写 2.9.0；`docs/archive-hackathon/SPRINT-0914-PLAN.md:95` 提到 2.13.5（均为 grep） | 同左 | 需 GPT 裁定以哪个版本的行为为准 |
| U8 | `AgentHandoff` 是零引用的预留模型（L256 注释「预留」），是否需要搬入 P2 | `git grep -w AgentHandoff -- "*.py"` 只命中定义与 `__all__` | 需 GPT 裁定（默认建议不搬） |

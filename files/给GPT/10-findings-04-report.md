# P2 可行性调查 · 报告模块（report_agent.py / report_lang.py）

调查范围：`D:\desk-top\NVIDIA DGX Spark黑客松\arcanum-spark\`（Git HEAD `a96626a`，只读）。

## 1. 文件清单

| 文件 | 总行数 | 读到的行范围 |
|---|---|---|
| `codeark/agents/report_agent.py` | 829 | 1–280、281–560、561–829（全文；`wc -l` 为 828，因第 829 行 `    return out` 无结尾换行） |
| `codeark/report_lang.py` | 318 | 1–318（全文；`wc -l` 为 317，末行 318 为空行） |

辅助核对（只读，非分工必读）：`codeark/graph/pipeline.py` 165–219、395–467（`render_report` 调用与 meta 组装）；`tests/test_report_lang_en.py` 1–141；`tests/test_report_html_golden.py` 1–187；`tests/golden/`（`report_html_en_empty.html`、`report_html_en_full.html`）；对 `report_lang`、`dry.*`、`fallback.*`、`render_report` 的全仓 grep。

## 2. 一句话结论

- `codeark/agents/report_agent.py`：**纯同步、确定性、无 LLM 的渲染器**（无文件读写、无子进程、无网络、无 async、无第三方库、无 pydantic 硬导入），在目标约束下可高保真搬运；唯一内部依赖是 `codeark.report_lang`（`is_en` + `t`，共 76 处 `t(` 调用、87 个键、`is_en()` 3 处），并通过 `model_dump`/属性访问鸭子类型兼容 pydantic 对象。
- `codeark/report_lang.py`：纯 stdlib（仅 `os`）的 98 条双元组字符串表 + `is_en()` + `t()`；唯一与「分析核心不读环境变量」冲突的是 `is_en()` 内 `os.environ.get("ARCA_REPORT_LANG")`（L19），把语言改为参数/配置注入即可纯化；可整体迁移或只迁 87 键子集。

## 3. 必须确认的事实

### 3.1 报告模块的静态属性（依赖 / 无 LLM / 四格式 / 铁律）

<!--cite file="codeark/agents/report_agent.py" line="17" -->
```python
from __future__ import annotations

import re

import json
from html import escape as _html_escape
from typing import Any

from codeark.report_lang import is_en, t
```

- 事实：唯一第三方/内部依赖是 `codeark.report_lang`（L25）；其余为标准库 `re`（L19）、`json`（L21）、`html.escape`（L22）、`typing.Any`（L23）。无 `os`、无文件/网络/子进程模块、无 async。
- P2 改写方式：保留 stdlib 能力；把 `codeark.report_lang` 替换为 P2 自己的纯数据语言模块或移除（单语化）。
- 原语义可否保留：能（结构不变；语言来源改为注入即可）。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="4" -->
```python
- 输入：裁判官的 FinalReport + Deepen 的攻击链 + 可观测性元信息
- 输出：JSON / SARIF 2.1.0 / Markdown / HTML（自包含单文件，无外部资源）
- 模型：无 LLM（纯模板渲染，确定性）
```

- 事实：模块输出四种格式；无 LLM、纯模板渲染、确定性。
- P2 改写方式：直接作为同步纯函数搬入 `agent/analysis` 的报告层；不接 ModelGatewayPort。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="13" -->
```python
- HTML 输出必须自包含（无 CDN/字体/脚本请求），且所有动态内容一律转义；
- 攻击链与结论必须渲染（§11：attack_chains 曾全程无人渲染=深挖白做）；
- 确定性去重口径：file_path + vuln_type 相同即同一条，保留最高 severity。
```

- 事实：设计铁律明确要求 HTML 自包含 + 动态内容转义；攻击链/结论必须渲染；去重键 `file_path + vuln_type` 保留最高 severity。
- P2 改写方式：保留这些不变量；在 P2 用单测锚住自包含（无 `http`/`<script>` 外链）与转义。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="32" -->
```python
__all__ = [
    "SARIF_VERSION",
    "build_sarif",
    "build_markdown",
    "build_html",
    "render_report",
    "dedup_findings",
    "apply_severity_floor",
]
```

- 事实：`__all__` 只导出 7 个符号；`merge_agent0_baseline` 与 `_azure_summary` 不在 `__all__`，但被 pipeline/tests 直接导入调用（跨模块核对）。
- P2 改写方式：保持这些公开名不变，便于调用方迁移；`merge_agent0_baseline` 需保留为可用函数（尽管未在 `__all__`）。
- 原语义可否保留：能。
- 不确定项：`merge_agent0_baseline` 是否算公开 API 需 P2 接口设计确认。

### 3.2 报告格式与格式分发

<!--cite file="codeark/agents/report_agent.py" line="756" -->
```python
def render_report(
    final: object,
    formats: list[str],
    attack_chains: list | None = None,
    meta: dict | None = None,
    *,
    findings_include_agent0: bool = False,
) -> dict[str, Any]:
```

- 事实：`render_report` 是统一入口；`formats: list[str]` 决定输出集合；`findings_include_agent0` 为显式数据来源契约（默认 False）。
- P2 改写方式：保持签名（或改为 dataclass 参数），同步返回 dict；调用方从 `meta` 移除未迁移字段时需保证必需键可缺省。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="780" -->
```python
    conclusion = ""
    if isinstance(final, list):
        findings = final
    elif isinstance(final, dict):
        findings = final.get("findings") or final.get("results") or []
        conclusion = str(final.get("conclusion") or "")
    else:
        findings = getattr(final, "findings", None) or getattr(final, "results", None) or []
        conclusion = str(getattr(final, "conclusion", "") or "")
```

- 事实：`final` 兼容三种形态：list（视为 findings）、dict（`findings`/`results` + `conclusion`）、对象（`getattr` 同名属性）；缺失时 findings=[]、conclusion=""。
- P2 改写方式：若 P2 的 `FinalReport` 用 stdlib dataclass，`getattr` 分支可直接工作；或统一在适配层转成 dict 后传入。
- 原语义可否保留：能。
- 不确定项：`results` 兼容名是否 P2 也需要，建议保留。

<!--cite file="codeark/agents/report_agent.py" line="812" -->
```python
    out: dict[str, Any] = {}
    if "json" in formats:
        out["json"] = json.dumps(
            {
                "findings": findings,
                "attack_chains": chains,
                "conclusion": conclusion,
                "meta": meta_out,
            },
            ensure_ascii=False, indent=2,
        )
```

- 事实：JSON 输出是字符串（`json.dumps(..., ensure_ascii=False, indent=2)`），顶层键固定 `findings / attack_chains / conclusion / meta`。
- P2 改写方式：保留同构 JSON（`ensure_ascii=False, indent=2`），输出字符串；注意 `findings` 中是 dict（归并后）或原始对象（无 `model_dump` 的非 dict 对象会被 `json.dumps` 报错，需统一为 dict）。
- 原语义可否保留：能（前提：findings 统一为可 JSON 序列化的 dict）。
- 不确定项：P2 是否需要 JSON 字符串还是 dict，需适配层确认。

<!--cite file="codeark/agents/report_agent.py" line="823" -->
```python
    if "sarif" in formats:
        out["sarif"] = build_sarif(findings)
    if "markdown" in formats:
        out["markdown"] = build_markdown(findings, chains, conclusion, meta_out)
    if "html" in formats:
        out["html"] = build_html(findings, chains, conclusion, meta_out)
    return out
```

- 事实：格式键名严格为 `"json"` / `"sarif"` / `"markdown"` / `"html"`；未请求的格式不出现；未知格式值被静默忽略（可能返回 `{}`）；`sarif` 返回 dict，md/html 返回 str。
- P2 改写方式：保持格式键与返回值类型；可加格式白名单校验（会改变「静默忽略」语义，需显式决策）。
- 原语义可否保留：能。
- 不确定项：P2 是否要校验非法 formats。

<!--cite file="codeark/agents/report_agent.py" line="796" -->
```python
    agent0 = (meta or {}).get("agent0_findings")
    if findings_include_agent0:
        raw_matches = len(findings)
    else:
        raw_matches = len(findings) + sum(1 for a in agent0 or [] if isinstance(a, dict))
    findings = merge_agent0_baseline(
        findings, agent0, findings_include_agent0=findings_include_agent0
    )
    meta_out = meta if meta is not None else {}
    meta_out["raw_matches"] = raw_matches
    meta_out["grouped_findings"] = len(findings)
    chains = [
        c.model_dump() if hasattr(c, "model_dump") else c
        for c in (attack_chains or [])
    ]
```

- 事实：raw_matches 计算：`findings_include_agent0=True` 时只算 `len(findings)`，否则 `len(findings) + agent0 中 dict 条目数`；归并后写 `grouped_findings`；当调用方传入 `meta` dict 时**原地写入** `raw_matches` / `grouped_findings`（`meta_out = meta`，L804-806）；攻击链对象若带 `model_dump()` 则转 dict。
- P2 改写方式：建议复制 meta（`dict(meta)`）避免污染 ConfigSnapshot/调用方；无 pydantic 时 `hasattr(model_dump)` 分支自动退回原 dict/对象，若传 dataclass 需在适配层 `asdict` 或统一用 dict。
- 原语义可否保留：部分不能（原地修改 meta 在 P2 共享快照/冻结配置下不可保真；需改为返回新 meta 或由调用方复制）。
- 不确定项：`agent0_findings` 非 dict 条目（如 dataclass）在默认分支不计入 raw，是否要支持需确认。

### 3.3 SARIF 2.1.0 输出结构与字段映射

<!--cite file="codeark/agents/report_agent.py" line="291" -->
```python
def build_sarif(findings: list[dict]) -> dict:
    """将结构化 findings 渲染为 SARIF 2.1.0 格式。"""
    rules: dict[str, dict] = {}
    results = []
    for f in findings:
        rule_id = f.get("rule") or f.get("vuln_type") or f.get("type") or "RULE"
        if rule_id not in rules:
            rules[rule_id] = {
                "id": rule_id,
                "shortDescription": {"text": f.get("title") or f.get("description") or rule_id},
                "properties": {
                    "cwe": f.get("cwe", ""),
                    "severity": f.get("severity") or _sev_word(f),
                },
            }
```

- 事实：`build_sarif(findings: list[dict]) -> dict`；rule_id 依次取 `rule` → `vuln_type` → `type` → `"RULE"`；rules 按 rule_id 去重；rule 的 `shortDescription.text` 取 title/description/rule_id；`properties.cwe` 默认 `""`；`properties.severity` 取 severity 或缺省走 `_sev_word`。
- P2 改写方式：保留字段映射与默认值；输入统一为 dict（函数直接用 `f.get`，不兼容对象）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="306" -->
```python
        loc = {}
        uri = f.get("file_path") or f.get("file")
        if uri:
            loc = {
                "physicalLocation": {
                    "artifactLocation": {"uri": uri},
                    "region": {
                        "startLine": f.get("line_start") or f.get("line", 0),
                        "snippet": {"text": f.get("code_snippet") or ""},
                    },
                }
            }
```

- 事实：只有 `file_path`/`file` 非空才生成 `locations`；`uri` 原样（不做转义/编码）；`startLine` 取 `line_start` 或 `line` 或 0（未做 int 强转）；`snippet.text` 取 `code_snippet` 或 `""`。
- P2 改写方式：保持；若 P2 对 SARIF schema 有强校验，需把 startLine 转 int，但会改变主项目宽松语义。
- 原语义可否保留：能（保持宽松）；如加校验则部分不能。
- 不确定项：`startLine` 非 int 的外部消费风险（主项目未处理）。

<!--cite file="codeark/agents/report_agent.py" line="321" -->
```python
        sev = str(f.get("severity") or "").lower()
        conf = _conf_as_sev(f.get("confidence")).lower()
        level = (
            "error" if sev in ("critical", "high") or conf == "high"
            else "warning"
        )
        # T61-D4④：SARIF 携带 evidence_locations（与 report.json 同构的完整列表，
        # 含 line/evidence/severity/occurrence_lines）——此前外部消费者只能看到
        # 主 location（最高 severity 那条，保持不变），跨行证据在 SARIF 面不可见。
        locs = f.get("evidence_locations")
```

- 事实：SARIF `level` 只有 `error`（severity 为 critical/high，或 confidence 经 `_conf_as_sev` 映射为 high）与 `warning` 两档；`evidence_locations` 从 finding 原样取出。
- P2 改写方式：保留映射；`_conf_as_sev` 的阈值（≥0.75/≥0.5）需一并搬运。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="331" -->
```python
        properties = {"evidence_locations": locs} if isinstance(locs, list) and locs else {}
        results.append({
            "ruleId": rule_id,
            "level": level,
            "message": {"text": f.get("evidence") or f.get("description") or f.get("title")},
            **({"locations": [loc]} if loc else {}),
            **({"properties": properties} if properties else {}),
        })
```

- 事实：result 字段：`ruleId`、`level`、`message.text`（evidence/description/title，三者都缺时为 `None`）、可选 `locations`、可选 `properties.{evidence_locations}`。
- P2 改写方式：保留；建议对 `message.text` 补 `or ""` 防御（会与主项目在缺字段时输出 null 的行为不同，需决策）。
- 原语义可否保留：能（严格保真则保留 None）；若补空串则部分不能。
- 不确定项：P2 SARIF 消费者是否接受 `message.text=null`。

<!--cite file="codeark/agents/report_agent.py" line="343" -->
```python
    raw_matches = sum(
        len(f["evidence_locations"])
        if isinstance(f.get("evidence_locations"), list) and f["evidence_locations"]
        else 1
        for f in findings
    )
```

- 事实：SARIF 的 `runs[0].properties.raw_matches` 独立按「每条 finding 的 evidence_locations 个数，缺省计 1」求和；`grouped_findings` 为 `len(findings)`。
- P2 改写方式：保留双口径；注意它可能与 `render_report` 写入 `meta.raw_matches` 的口径不同（后者按归并前条目数）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="349" -->
```python
    return {
        "$schema": "https://json.schemastore.org/sarif-2.1.0.json",
        "version": SARIF_VERSION,
        "runs": [{
            "tool": {"driver": {"name": "CodeRisk Arcanum", "informationUri": "https://www.modelscope.cn/studios/Weike22/coderisk-arcanum", "rules": list(rules.values())}},
            "results": results,
            "properties": {
                "raw_matches": raw_matches,
                "grouped_findings": len(findings),
            },
        }],
    }
```

- 事实：SARIF 文档根字段固定：`$schema`、`version`（`SARIF_VERSION = "2.1.0"`）、`runs[0].tool.driver.{name, informationUri, rules}`、`results`、`properties.{raw_matches, grouped_findings}`。
- P2 改写方式：保留结构与常量 `SARIF_VERSION`；`informationUri` 为静态外部 URL 字符串，不涉及网络访问。
- 原语义可否保留：能。
- 不确定项：P2 是否允许保留原项目 URL/名称（可能是品牌/来源归属问题，需裁定）。

### 3.4 Markdown 输出结构与模板

<!--cite file="codeark/agents/report_agent.py" line="363" -->
```python
def build_markdown(
    findings: list[dict],
    attack_chains: list | None = None,
    conclusion: str = "",
    meta: dict | None = None,
) -> str:
    """渲染人类可读 Markdown：结论 → 防护元信息 → 漏洞清单 → 攻击链。

    模板标签走 report_lang（默认中文逐字节不变，ARCA_REPORT_LANG=en 出英文）。
    """
```

- 事实：`build_markdown` 同步返回 str；所有模板标签来自 `t()`（默认中文逐字节不变，`ARCA_REPORT_LANG=en` 出英文）。
- P2 改写方式：保留签名与返回；若 P2 固定中文/英文，把 `t` 换成单语字符串表。
- 原语义可否保留：能（需保留模板文本与 `_RULE_CN`/`_SEV_CN` 分支）。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="373" -->
```python
    lines = [f"# {t('report.title')}", ""]
    m = meta or {}
```

- 事实：Markdown 第一行是 `# ` + `t('report.title')`（默认「漏洞扫描报告」），随后空行；`meta` 缺省用 `{}`。
- P2 改写方式：保留；若单语化则直接写字面量。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="378" -->
```python
    lines += [f"## {t('md.summary_h')}", ""]
    if m.get("files_scanned"):
        lines.append(t("md.summary_scope", a=m["files_scanned"]))
```

- 事实：「一句话摘要」章节固定渲染；`meta.files_scanned` 为真值时渲染扫描范围行（`t("md.summary_scope", a=...)`）。
- P2 改写方式：保留；files_scanned 由适配层经 meta 注入（分析核心不读文件）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="399" -->
```python
        top_rule = _rule_of(top)
        top_title = _f(top, "title") or _f(top, "rule") or ""
        if not is_en() and top_rule and top_rule in _RULE_CN:
            top_title = f"{_RULE_CN[top_rule]}，{top_rule}"
        lines.append(t("md.summary_top_ranked", a=top_file, b=top_line, c=top_title))
    else:
        lines.append(t("md.summary_clean"))
```

- 事实：摘要的「最需要先看」取按 severity 排序后的第一条；非 en 且规则码在 `_RULE_CN` 中时，把标题替换成「中文规则名，规则码」；无 findings 时用 `md.summary_clean`。
- P2 改写方式：把 `is_en()` 改为注入的 language 参数/配置；`_RULE_CN` 表可按需保留（仅中文分支）。
- 原语义可否保留：能（需注入语言）。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="409" -->
```python
    if m.get("raw_matches") is not None:
        lines.append(t("md.summary_raw_grouped",
                       a=m["raw_matches"], b=m["grouped_findings"]))
    if m.get("dry_run"):
        lines += [t("md.summary_mode_dry"), t("md.summary_note_dry"), t("md.summary_next_dry")]
    else:
        lines += [t("md.summary_mode_full"), t("md.summary_note_full"), t("md.summary_next_full")]
```

- 事实：meta 有 `raw_matches` 时渲染 raw/grouped 双口径行（meta 无此键则整行不出现，保持旧输出逐字节不变）；`meta.dry_run` 为真渲染 dry 三行，否则 full 三行。
- P2 改写方式：保留这些条件分支；`meta.dry_run`、`raw_matches`、`grouped_findings` 由适配层/报告入口提供。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="418" -->
```python
    if conclusion:
        lines += [f"## {t('md.conclusion_h')}", "", conclusion, ""]
    qs = m.get("quarantine_stats") or {}
    if qs:
        lines += [
            f"## {t('md.quarantine_h')}", "",
            t("md.q_files", a=qs.get("files_total", 0), b=qs.get("files_changed", 0)),
            t("md.q_chars", a=qs.get("chars_removed", 0), b=qs.get("patterns_neutralized", 0)),
        ]
        changed = qs.get("changed_files") or []
        if changed:
            lines.append(t("md.q_changed", a=", ".join(changed)))
        lines.append("")
    if m.get("deepen_failures"):
        lines += [t("md.deepen_fail", a=m["deepen_failures"]), ""]
```

- 事实：conclusion 非空才渲染「整体结论」；`quarantine_stats` 非空渲染「审计防护」区（files_total/files_changed/chars_removed/patterns_neutralized，以及 changed_files 逗号拼接）；`deepen_failures` 为真值渲染告警行。报告不做任何隔离处理，只展示上游统计。
- P2 改写方式：保留展示逻辑；隔离统计由已迁移的 `quarantine` 工具在适配层计算后经 meta 注入（分析核心不读文件）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="433" -->
```python
    if m.get("node_errors"):
        lines += [f"## ⚠ {t('md.node_errors_h')}", ""]
        for node, err in m["node_errors"].items():
            lines.append(t("md.node_err_line", a=node, b=err))
        lines.append("")

    if not findings:
        lines += [t("md.clean"), ""]
```

- 事实：`meta.node_errors`（dict node→err）渲染为「⚠ 节点降级披露」列表，节点名与异常文本直接经 `t()` 插值（原文，不截断）；无 findings 时输出 `md.clean`。
- P2 改写方式：保留 node_errors 展示；注意 err 是上游文本（模型/异常消息），P2 若要求报告零 CJK/无异常泄漏需在适配层脱敏。
- 原语义可否保留：能。
- 不确定项：err 文本的 sanitize 责任归属（主项目在 pipeline 侧 `redact_error`，不在本模块）。

<!--cite file="codeark/agents/report_agent.py" line="447" -->
```python
        for f in sorted_findings:
            sev = _sev_word(f)
            title = _f(f, "title") or _f(f, "description") or _f(f, "rule")
            rule = _rule_of(f)
            if is_en():
                head = f"[{str(sev).upper()}] {title}"
            else:
```

- 事实：findings 按 `_sev_word` 映射的 `_SEV_ORDER` 排序（未知=9）；en 模式标题格式 `[SEV] title`。
- P2 改写方式：语言改注入；排序键保持 `_SEV_ORDER`。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="455" -->
```python
                label = _RULE_CN.get(rule) or title
                head = f"[{_SEV_CN.get(str(sev).lower(), sev)}] {label}"
                if rule:
                    head += f"（{rule}）"
            lines.append(f"## {head}")
```

- 事实：中文模式标题为 `[严重/高危/中危/低危] 中文规则名或原标题（规则码）`；`_SEV_CN` 未见键时回退原 sev 字符串。
- P2 改写方式：保留 `_SEV_CN`/`_RULE_CN` 或按单语化取舍。
- 原语义可否保留：能。
- 不确定项：中文括号 `（）` 与全角标点属于默认中文锚，迁移必须逐字节保留。

<!--cite file="codeark/agents/report_agent.py" line="460" -->
```python
            lines.append(f"- {t('md.file')}: {_f(f, 'file_path') or _f(f, 'file')}")
            if _f(f, "line") or _f(f, "line_start"):
                lines.append(f"- {t('md.line')}: {_f(f, 'line') or _f(f, 'line_start')}")
            if m.get("dry_run"):
                lines.append(t("md.source_dry"))
            elif _f(f, "evidence_source"):
                lines.append(t("md.source_evidence", a=_f(f, "evidence_source")))
            if _f(f, "code_snippet"):
                lines.append(f"- {t('md.code')}: `{_f(f, 'code_snippet')}`")
            if _f(f, "evidence"):
                lines.append(f"- {t('md.evidence')}: {_f(f, 'evidence')}")
            if _f(f, "attack_path"):
                lines.append(f"- {t('md.attack_path')}: {_f(f, 'attack_path')}")
            if _f(f, "fix") or _f(f, "remediation"):
                lines.append(f"- {t('md.fix')}: {_f(f, 'fix') or _f(f, 'remediation')}")
```

- 事实：单条 finding 渲染字段及优先级：文件（file_path→file）、行号（line→line_start，仅真值渲染）、来源（dry_run → md.source_dry；否则 evidence_source → md.source_evidence）、代码（code_snippet 用反引号包裹）、证据、攻击路径、修复（fix→remediation）。全部原样拼入，不做 Markdown 转义。
- P2 改写方式：保留字段优先级；若 P2 要求 Markdown 安全，需另加转义/代码围栏防注入（会改变输出字节）。
- 原语义可否保留：能（不转义时）；若额外转义则部分不能。
- 不确定项：Markdown 中不可信文本（code_snippet/title/evidence 含反引号/换行）的渲染风险，主项目未处理。

<!--cite file="codeark/agents/report_agent.py" line="477" -->
```python
            locs = _f(f, "evidence_locations") or []
            if isinstance(locs, list) and len(locs) > 1:
                lines.append(t("md.evidence_locations_h", a=len(locs)))
                for loc in locs:
                    if not isinstance(loc, dict):
                        continue
                    lines.append(t(
                        "md.evidence_location_item",
                        a=loc.get("line") or "?",
                        b=loc.get("severity") or "?",
                        c=loc.get("evidence") or "",
                    ))
```

- 事实：仅当 `evidence_locations` 长度 > 1 时渲染「证据位置」区块（单证据不新增行，保证旧输出逐字节不变）；逐项取 `line`/`severity`/`evidence`，缺失用 `?`/空串。
- P2 改写方式：保留 `>1` 条件与同格式；多处证据字段结构由归并层提供。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="491" -->
```python
    if attack_chains:
        lines += [f"## {t('md.chains_h')}", ""]
        for i, c in enumerate(attack_chains, start=1):
            ctitle = str(_f(c, "title") or "").strip()
            suffix = t("md.chain_i_suffix", a=ctitle) if ctitle else ""
            lines.append(f"### {t('md.chain_i', a=i)}{suffix}")
            pre = _f(c, "preconditions", []) or []
            lat = _f(c, "lateral_moves", []) or []
            if pre:
                lines.append(t("md.chain_pre"))
```

- 事实：仅当 `attack_chains` 非空渲染「攻击链推演（Deepen）」；每条链标题 `### 攻击链 N：title`（无 title 时为 `### 攻击链 N`）；preconditions 渲染为 `  - ` 列表，lateral_moves 同理。
- P2 改写方式：保留；chain 条目可为 dict 或对象（`_f` 兼容）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="505" -->
```python
            if _f(c, "impact"):
                lines.append(f"{t('md.chain_impact')} {_f(c, 'impact')}")
            if _f(c, "remediation"):
                lines.append(f"{t('md.chain_fix')} {_f(c, 'remediation')}")
            lines.append("")

    # 名词小抄（同上，给第一次看报告的人）
    lines += ["", f"## {t('md.glossary_h')}", ""]
```

- 事实：链的 impact/remediation 非空时各占一行（前缀为 `md.chain_impact`/`md.chain_fix`）；「名词小抄」标题固定渲染。
- P2 改写方式：保留这些模板行与空行位置（影响逐字节输出）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="513" -->
```python
    for key in (
        "md.glossary.rule",
        "md.glossary.sev",
        "md.glossary.line",
        "md.glossary.score",
        "md.glossary.confidence",
        "md.glossary.verdict",
    ):
        lines.append(t(key))
```

- 事实：末尾固定渲染「名词小抄」6 条（rule/sev/line/score/confidence/verdict），用 `t(key)` 逐条取。
- P2 改写方式：保留 6 条小抄（它们描述 PITAX/severity/score/confidence/verdict 语义，需与 P2 规则集核对文案是否仍准确）。
- 原语义可否保留：能；若 P2 规则/评分口径不同，文案需改写（部分不能逐字节）。
- 不确定项：P2 是否沿用 9 条 PITAX 规则与 severity 加权评分口径（影响 glossary 文案准确性）。

### 3.5 HTML 输出与转义

<!--cite file="codeark/agents/report_agent.py" line="584" -->
```python
def build_html(
    findings: list[dict],
    attack_chains: list | None = None,
    conclusion: str = "",
    meta: dict | None = None,
) -> str:
    """自包含单文件 HTML：无 CDN/字体/脚本请求，全部动态内容转义。

    只渲染报告里已有的事实（不补算分数）：DAG 中 risk_score 在渲染之后才计算，
    故本页用 findings 计数、PITAX 命中数、假设/判决数与隔离层统计。
    """
```

- 事实：`build_html` 输出自包含单文件 HTML（内联 `_HTML_CSS`，无脚本/CDN/外部资源）；不补算风险分，仅展示 findings 计数、PITAX 命中数、假设/判决数、隔离统计等。
- P2 改写方式：保留同一结构；`meta` 里若缺 `hypothesis_set`/`verifications` 等键，卡片计数为 0（有默认）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="595" -->
```python
    m = meta or {}
    qs = m.get("quarantine_stats") or {}
    hypothesis_set = m.get("hypothesis_set")
    hyps = hypothesis_set.get("hypotheses") if isinstance(hypothesis_set, dict) else []
    hyps = hyps or []
    verifications = m.get("verifications") or []
    cards = [
        (len(findings), t("html.card_findings")),
        (len(m.get("agent0_findings") or []), t("html.card_pitax_hits")),
        (len(hyps), t("html.card_hypotheses")),
        (len(verifications), t("html.card_verdicts")),
        (m.get("verify_degraded", 0), t("html.card_degraded_verdicts")),
    ]
```

- 事实：HTML 顶部 5 张卡片：findings 数、`meta.agent0_findings` 数、`meta.hypothesis_set.hypotheses` 数（仅 dict 时读取）、`meta.verifications` 数、`meta.verify_degraded`（默认 0）；对应标签全部来自 `t()`。
- P2 改写方式：保留卡片与统计来源；如果 P2 不保留假设/裁决结构，可保留键但缺省为 0（展示语义需确认）。
- 原语义可否保留：能。
- 不确定项：P2 是否有 agent0_findings/hypothesis_set/verifications 等上游对象（取决于其他子调查）。

<!--cite file="codeark/agents/report_agent.py" line="608" -->
```python
    parts = [
        f"<!doctype html><html lang=\"{'en' if is_en() else 'zh-CN'}\"><head><meta charset=\"utf-8\">",
        "<meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">",
        "<meta name=\"generator\" content=\"codeark\">",
        f"<title>{t('html.title')}</title>",
        f"<style>{_HTML_CSS}</style></head><body><main>",
        f"<h1>{t('html.title')}</h1>",
        f"<p class=\"sub\">{t('html.subtitle')}</p>",
        "<div class=\"cards\">",
    ]
    for value, label in cards:
        parts.append(f'<div class="card"><b>{_esc(value)}</b><span>{_esc(label)}</span></div>')
```

- 事实：HTML `lang` 属性为 `en` 或 `zh-CN`（`is_en()` 决定，L609）；`<title>`/`<h1>` 用 `html.title`，副标题 `html.subtitle`；卡片值与标签均经 `_esc()` 转义（L619）。
- P2 改写方式：语言改注入；其余保持不变。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="625" -->
```python
    note_key = (
        "html.note_counts_slim"
        if "agent0_findings" not in m and m.get("raw_matches") is not None
        else "html.note_counts"
    )
    parts.append(f'<p class="note">{t(note_key)}</p>')
```

- 事实：note 模板二选一：主应用路径（meta 含 `agent0_findings` 键，即使空列表）用 `html.note_counts`；slim 路径（无 `agent0_findings` 键且 `raw_matches` 非 None）用 `html.note_counts_slim`；模板返回值直接拼入 HTML、未转义（静态可信串）。
- P2 改写方式：保留二选一（或单语化后只留一条 note）；确保 `t()` 输出仍被视为可信模板。
- 原语义可否保留：能。
- 不确定项：P2 是否会传入 `raw_matches` 而不传 `agent0_findings`（决定 slim 分支是否触发）。

<!--cite file="codeark/agents/report_agent.py" line="632" -->
```python
    if m.get("raw_matches") is not None:
        parts.append(
            f'<p class="note">{t("html.note_raw_grouped", a=m["raw_matches"], b=m["grouped_findings"])}</p>'
        )
```

- 事实：`meta.raw_matches` 非 None 时渲染 raw/grouped 说明；`grouped_findings` 直接用 `m["grouped_findings"]`（若调用方只传 raw_matches 会 KeyError；`render_report` 会补齐两个键）。
- P2 改写方式：保留；若直调 `build_html` 需同时提供两键（或改 `.get`，行为略变）。
- 原语义可否保留：能（保持直调约束）。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="637" -->
```python
    if conclusion:
        parts += [f"<h2>{t('html.conclusion_h')}</h2>", f"<p>{_esc(conclusion)}</p>"]
```

- 事实：conclusion 非空时渲染 `<h2>` + `<p>`，内容经 `_esc` 转义。
- P2 改写方式：保留转义。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="640" -->
```python
    audit: list[str] = []
    if qs:
        audit.append(t(
            "html.audit_quarantine",
            a=qs.get("files_changed", 0), b=qs.get("files_total", 0),
            c=qs.get("patterns_neutralized", 0), d=qs.get("chars_removed", 0),
        ))
    if m.get("deepen_failures"):
        audit.append(t("html.audit_deepen", a=m["deepen_failures"]))
    if m.get("severity_floor_upgraded"):
        audit.append(t("html.audit_severity_floor", a=m["severity_floor_upgraded"]))
    for node, err in (m.get("node_errors") or {}).items():
        audit.append(t("html.audit_node_degradation", a=node, b=err))
```

- 事实：审计轨迹收集 4 类信息，均用 `t()` 模板格式化：quarantine 统计、deepen_failures、severity_floor_upgraded、node_errors（node/err 原样插值）。
- P2 改写方式：保留；`severity_floor_upgraded` 由 `apply_severity_floor` 的返回值经 meta 传入。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="653" -->
```python
    if audit:
        parts += [f"<h2>{t('html.audit_h')}</h2>", "<ul class=\"tight\">"]
        parts += [f"<li>{_esc(item)}</li>" for item in audit]
        parts.append("</ul>")
```

- 事实：审计项渲染时整体 `_esc(item)` 转义后包进 `<li>`（L655），因此 node/err 虽经 t() 插值仍被转义。
- P2 改写方式：保留「先格式化、后整项转义」的顺序。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="661" -->
```python
    if not findings:
        parts.append(f"<p>{t('html.clean')}</p>")
    else:
        ordered = sorted(
            findings,
            key=lambda f: _SEV_ORDER.get(
                str(_f(f, "severity") or _f(f, "confidence") or "medium").lower(), 9
            ),
        )
        parts.append(f"<h2>{t('html.findings_h', a=len(ordered))}</h2>")
```

- 事实：无 findings 时渲染 `html.clean`；否则按 `severity`（缺省回退 `confidence`，再缺省 `"medium"`）在 `_SEV_ORDER` 中排序（注意与 Markdown 的 `_sev_word` 兜底口径不同：HTML 排序直接取原始字符串，未知=9），并渲染「发现（N）」。
- P2 改写方式：保留；若要统一排序口径会改变与主项目相同的边界行为（如 confidence=0.9 排序），需谨慎。
- 原语义可否保留：能。
- 不确定项：HTML 与 Markdown 对 confidence 数字型排序口径不一致是否为已知行为，需维护者确认。

<!--cite file="codeark/agents/report_agent.py" line="671" -->
```python
        for f in ordered:
            sev = _severity_class(_f(f, "severity") or _f(f, "confidence") or "medium")
            title = _f(f, "title") or _f(f, "description") or _f(f, "rule") or t("html.untitled")
            location = _f(f, "file_path") or _f(f, "file") or ""
            line = _f(f, "line") or _f(f, "line_start") or ""
            rule = _f(f, "rule") or _f(f, "vuln_type") or ""
            meta_line = " · ".join(
                _esc(str(x)) for x in (location, t("html.line", a=line) if line else "", rule) if x
            )
            parts.append('<article class="finding">')
            parts.append(f'<h3><span class="chip sev-{sev}">{sev.upper()}</span>{_esc(title)}</h3>')
```

- 事实：HTML 单条 finding：`sev` 经 `_severity_class` 限定为 `_SEV_ORDER` 内的小写值（否则 `"medium"`）；title 缺省 `t("html.untitled")`；meta_line 由 location / `t("html.line", a=line)` / rule 经 `_esc(str(x))` 逐段转义后以 ` · ` 连接；标题文本经 `_esc(title)` 转义。
- P2 改写方式：保留 `_severity_class` 白名单（防 class 注入）；其余保持。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="682" -->
```python
            if meta_line:
                parts.append(f'<p class="meta-line">{meta_line}</p>')
            parts.append("<dl>")
            snippet = _f(f, "code_snippet")
            if snippet:
                parts.append(f'<dt>{t("html.f_code")}</dt><dd><pre class="code">{_esc(snippet)}</pre></dd>')
```

- 事实：`code_snippet` 非空时放入 `<pre class="code">`，经 `_esc(snippet)` 转义；meta_line 已在 L677-679 逐段转义。
- P2 改写方式：保留转义。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="688" -->
```python
            for label_key, key in (
                ("html.f_evidence", "evidence"),
                ("html.f_attack_path", "attack_path"),
                ("html.f_verdict", "verdict"),
                ("html.f_confidence", "confidence"),
                ("html.f_remediation", "fix"),
            ):
                value = _f(f, key)
                if not value and key == "fix":
                    value = _f(f, "remediation")
                if value:
                    parts.append(f"<dt>{t(label_key)}</dt><dd>{_esc(value)}</dd>")
```

- 事实：HTML 详情字段固定 5 项：evidence、attack_path、verdict、confidence、fix（fix 缺省回退 remediation）；标签由 `t(label_key)` 取（5 个键）；值非空才渲染且经 `_esc(value)` 转义。
- P2 改写方式：保留字段优先级与转义。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="702" -->
```python
            locs = _f(f, "evidence_locations") or []
            if isinstance(locs, list) and len(locs) > 1:
                parts.append("</dl>")
                parts.append(
                    f'<p class="meta-line"><strong>{t("html.evidence_locations_h", a=len(locs))}</strong></p>'
                )
                parts.append('<ul class="tight">')
                for loc in locs:
                    if not isinstance(loc, dict):
                        continue
                    label = t("html.evidence_location_item",
                              a=loc.get("line") or "?", b=loc.get("severity") or "?")
                    parts.append(
                        f"<li>{_esc(label)} <code>{_esc(loc.get('evidence') or '')}</code></li>"
                    )
```

- 事实：多证据区块同样以 `len(locs) > 1` 为条件；每项 `label` 由 `t("html.evidence_location_item", a=line, b=severity)` 生成后 `_esc(label)`，evidence 单独 `_esc` 放入 `<code>`；单证据分支不新增（L719-720 直接 `</dl></article>`）。
- P2 改写方式：保留 `>1` 条件与转义。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="722" -->
```python
    if attack_chains:
        parts.append(f"<h2>{t('html.chains_h', a=len(attack_chains))}</h2>")
        for i, chain in enumerate(attack_chains, start=1):
            ctitle = str(_f(chain, "title") or "").strip()
            parts.append(
                f"<h3>{i}. {_esc(ctitle) if ctitle else t('html.chain_fallback')}</h3><ul class=\"tight\">"
            )
```

- 事实：攻击链区标题 `html.chains_h`（带条数）；每条链 `<h3>i. title</h3>`，title 经 `_esc`，无 title 用 `t('html.chain_fallback')`（静态可信串）。
- P2 改写方式：保留。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="729" -->
```python
            for label_key, key in (
                ("html.chain_pre", "preconditions"),
                ("html.chain_lat", "lateral_moves"),
            ):
                values = _f(chain, key, []) or []
                if isinstance(values, (list, tuple)) and values:
                    parts.append(
                        f"<li><strong>{t(label_key)}:</strong> "
                        + _esc("; ".join(str(v) for v in values))
                        + "</li>"
                    )
```

- 事实：链的 preconditions/lateral_moves 仅当 list/tuple 且非空时渲染；逐项 `str(v)` 拼接 `"; "` 后整体 `_esc`；标签由 `t(label_key)` 取（html.chain_pre / html.chain_lat）。
- P2 改写方式：保留；注意列表值经 `str()` 后再转义，不做别的内容清洗。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="740" -->
```python
            for label_key, key in (("html.chain_impact", "impact"), ("html.chain_fix", "remediation")):
                value = _f(chain, key)
                if value:
                    parts.append(f"<li><strong>{t(label_key)}:</strong> {_esc(value)}</li>")
            parts.append("</ul>")

    parts.append(f"<footer>{t('html.footer')}</footer>")
    parts.append("</main></body></html>")
    return "\n".join(parts)
```

- 事实：链的 impact/remediation 非空时经 `_esc(value)` 渲染；页脚为 `t('html.footer')` 静态串；行间以 `"\n"` 连接返回（无尾换行）。
- P2 改写方式：保留（注意 footer 文案属报告确定性文案，可保留中文/英文）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="555" -->
```python
def _azure_summary(meta: dict | None) -> str:
    az = (meta or {}).get("azure")
    if not isinstance(az, dict) or not az:
        return ""
    if not az.get("enabled"):
        return f'<p class="note">{t("html.azure_disabled")}</p>'
```

- 事实：`_azure_summary` 仅在 `meta.azure` 为非空 dict 时渲染；`enabled` 为假时返回 `t("html.azure_disabled")`（该文案含刻意保留的 `<strong>` HTML 标签，静态可信）；空 dict/无 azure 返回空串（不渲染「Azure 门禁」标题）。
- P2 改写方式：R2 若不迁 azure（BRIEF 明确 azure 不搬迁），P2 的报告可省略 `_azure_summary` 与相关 5 个 `html.azure_*` 键；若要保真则保留展示逻辑（仅为展示，不发起任何云端调用）。
- 原语义可否保留：能；若 P2 不迁 azure，该段不保真。
- 不确定项：P2 是否保留「Azure 门禁」展示区（R2 说不搬迁 azure，建议省略并删 5 键）。

<!--cite file="codeark/agents/report_agent.py" line="561" -->
```python
    items: list[str] = []
    cs = az.get("content_safety") or {}
    if isinstance(cs, dict) and cs.get("enabled"):
        items.append(t(
            "html.azure_cs",
            a=cs.get("documents_scanned", 0), b=cs.get("documents_total", 0),
            c=cs.get("batches", 0), d=cs.get("attack_detected"),
            e=cs.get("degraded"), f=cs.get("blocked_documents", 0),
        ))
    lang = az.get("language") or {}
    if isinstance(lang, dict) and lang.get("enabled"):
        cats = lang.get("entities_by_category") or {}
        cat_text = ", ".join(f"{k}={v}" for k, v in sorted(cats.items())) or t("html.azure_none")
```

- 事实：Content Safety 项在 `azure.content_safety.enabled` 为真时渲染；参数取 documents_scanned/documents_total/batches/attack_detected/degraded/blocked_documents；Language 项的实体分类 `entities_by_category` 排序后拼 `k=v`，空则 `t("html.azure_none")`。
- P2 改写方式：若非迁移 azure，直接省略；若保留，仅需 meta 注入统计。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="574" -->
```python
        items.append(t(
            "html.azure_pii",
            a=lang.get("documents_redacted", 0), b=lang.get("documents_sampled", 0),
            c=lang.get("documents_withheld", 0), d=cat_text, e=lang.get("degraded"),
        ))
    if not items:
        return f'<p class="note">{t("html.azure_enabled_empty")}</p>'
    return "<ul class=\"tight\">" + "".join(f"<li>{_esc(i)}</li>" for i in items) + "</ul>"
```

- 事实：PII 项参数文档字段；无任何启用的服务项时返回 `html.azure_enabled_empty`；否则逐项 `_esc(i)` 包 `<li>`（此处完成了对上面 `t()` 字符串的最终转义）。
- P2 改写方式：保留（若保留该区）；转义顺序不要改成先转义再模板（会改变输出）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="28" -->
```python
def _esc(value: Any) -> str:
    """HTML 转义（先 str()：报告字段可能是 int/bool/None）。"""
    return _html_escape(str(value))
```

- 事实：`_esc` 先 `str(value)` 再调用 `html.escape`（默认 `quote=True`，转义 `& < > " '`）。
- P2 改写方式：保留同函数（`html.escape` 是 stdlib，零第三方）；若改用 `markupsafe` 会引入第三方，禁止。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="751" -->
```python
def _severity_class(sev: Any) -> str:
    value = str(sev or "medium").strip().lower()
    return value if value in _SEV_ORDER else "medium"
```

- 事实：HTML class 用 severity 经白名单（`critical/high/medium/low`）过滤，其它一律 `medium`，防任意值拼入 class 属性。
- P2 改写方式：保留白名单逻辑。
- 原语义可否保留：能。
- 不确定项：无。

### 3.6 去重、severity floor / 兜底与字段归一

<!--cite file="codeark/agents/report_agent.py" line="81" -->
```python
def _path_key(p: Any) -> str:
    return str(p or "").replace("\\", "/").strip().lower()
```

- 事实：路径归一仅用于匹配：`str(p or "")`、反斜杠→正斜杠、strip、lower。
- P2 改写方式：保留（Windows/大小写兼容）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="85" -->
```python
def apply_severity_floor(final_report: object, agent0_findings: list[dict] | None) -> int:
    """§11-H severity 确定性打底：PITAX 规则默认级别是底线。

    LLM（Verify/Arbiter）只能**带证据升级**，不可降级、不可凭空造级。
    匹配口径：(file_path 归一化, vuln_type=PITAX 规则码)。返回被升级的条数。
    """
    floor: dict[tuple[str, str], str] = {}
    for a in agent0_findings or []:
        file_key = _path_key(_f(a, "file") or _f(a, "file_path"))
        rule = str(_f(a, "rule") or _f(a, "type") or _f(a, "vuln_type") or "").strip()
        sev = str(_f(a, "severity") or "").lower()
```

- 事实：`apply_severity_floor(final_report, agent0_findings) -> int`；从 agent0 基线提取 `(归一化文件, 规则码) → severity` 映射，忽略缺文件/缺规则/非法 severity 的条目；返回升级条数。
- P2 改写方式：保留；基线数据来自已迁移的 `pitax_scan` 结果（适配层传入）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="91" -->
```python
    floor: dict[tuple[str, str], str] = {}
    for a in agent0_findings or []:
        file_key = _path_key(_f(a, "file") or _f(a, "file_path"))
        rule = str(_f(a, "rule") or _f(a, "type") or _f(a, "vuln_type") or "").strip()
        sev = str(_f(a, "severity") or "").lower()
        if not file_key or not rule or sev not in _SEV_ORDER:
            continue
        key = (file_key, rule)
        if key not in floor or _SEV_ORDER[sev] < _SEV_ORDER[floor[key]]:
            floor[key] = sev
```

- 事实：同一 `(file, rule)` 多次命中取 `_SEV_ORDER` 中 rank 最小（最高严重度）的 severity；非法 severity（不在 `critical/high/medium/low`）被跳过。
- P2 改写方式：保留。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="102" -->
```python
    upgraded = 0
    for f in getattr(final_report, "findings", None) or []:
        cur = str(_f(f, "severity") or "low").lower()
        file_key = _path_key(_f(f, "file_path") or _f(f, "file"))
        rule = str(_f(f, "vuln_type") or "").strip()
        base = floor.get((file_key, rule))
        if base and _SEV_ORDER.get(cur, 9) > _SEV_ORDER[base]:
            if isinstance(f, dict):
                f["severity"] = base
```

- 事实：只从 `final_report.findings`（属性，不是 dict 键；dict 形式的 `final_report` 会因 `getattr` 返回 None 而跳过）取条目；仅当 current rank > base rank 时把 severity 改为 base；dict 条目直接 `f["severity"] = base`（原地修改）。
- P2 改写方式：改为对 dict/dataclass 的可控更新；若 P2 不可变快照，需先复制 findings 再升级。
- 原语义可否保留：部分不能（原地修改与 `final_report` 仅属性访问的语义在 P2 数据形态下需调整）。
- 不确定项：`final_report` 为 dict 时不做 floor 是否 P2 需要兼容（主项目由 pipeline 传 pydantic 对象）。

<!--cite file="codeark/agents/report_agent.py" line="111" -->
```python
            else:
                try:
                    f.severity = base
                except Exception:
                    continue
            upgraded += 1
    return upgraded
```

- 事实：对象/非 dict 条目用 `f.severity = base` 写回；`setattr` 抛任何异常都静默 `continue`（该条不计入 upgraded）；成功升级计入 `upgraded` 并返回。
- P2 改写方式：保留返回计数契约；frozen dataclass 无法写回时需换用新对象方案（否则会静默不升级）。
- 原语义可否保留：部分不能（只读对象下升级会被静默跳过）。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="227" -->
```python
def _conf_as_sev(value: object) -> str:
    """D5（台账契约类 #2 连带）：confidence 兼职 severity 兜底点的数字适配——
    float 置信（FinalReport D5 数字型）映射档位词（≥0.75 high / ≥0.5 medium /
    其余 low）；字符串口径原样返回（agent0 的 confidence=severity 词不变）。"""
    if isinstance(value, bool) or value is None:
        return ""
    if isinstance(value, (int, float)):
        return "high" if value >= 0.75 else ("medium" if value >= 0.5 else "low")
    return str(value).strip()
```

- 事实：confidence→severity 档位映射：bool/None→""；数字 ≥0.75→high、≥0.5→medium、其余→low；字符串原样 strip 返回。
- P2 改写方式：保留阈值与类型顺序（bool 必须先于 int，因为 bool 是 int 子类）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="238" -->
```python
def _sev_word(f: dict) -> str:
    """severity 缺席时以 confidence 兜底（float 走档位映射，字符串原样）。"""
    sev = str(_f(f, "severity") or "").strip()
    if sev:
        return sev
    return _conf_as_sev(_f(f, "confidence")) or "medium"
```

- 事实：`_sev_word`（Markdown 排序/计数/归并）优先 severity（strip 后非空），否则 `_conf_as_sev(confidence)`，仍空则 `"medium"`。
- P2 改写方式：保留（与 HTML 排序/`_severity_class` 的兜底口径不完全一致，见 3.5）。
- 原语义可否保留：能。
- 不确定项：是否统一 MD/HTML 的 severity 兜底口径；统一会改变主项目边界输出。

<!--cite file="codeark/agents/report_agent.py" line="127" -->
```python
    pitax = _f(f, "pitax")
    if not isinstance(pitax, dict):
        pitax = {}
    loc = {
        "line": _f(f, "line") or _f(f, "line_start") or None,
        "evidence": (
            _f(f, "code_snippet") or pitax.get("evidence") or _f(f, "evidence") or ""
        ),
        "severity": _sev_word(f),
    }
    occ = pitax.get("occurrence_lines")
    if occ:
        loc["occurrence_lines"] = list(occ)
    return loc
```

- 事实（`_evidence_location`，L120 起）：从一条命中生成证据位置 dict：`line`（line→line_start→None）、`evidence`（code_snippet→pitax.evidence→evidence→""）、`severity`（_sev_word）、可选 `occurrence_lines`（pitax.occurrence_lines 转为 list）。
- P2 改写方式：保留结构；`pitax.occurrence_lines` 透传自 PITAX 扫描产物。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="143" -->
```python
def _location_identity(loc: Any, rule: str) -> tuple | None:
    """P0-1：evidence_locations 幂等去重键 (line, evidence, rule)。

    缺失保护：line 与 evidence 同时缺失/为空时无法确认是同一处证据，返回
    None（不参与去重、按原样保留）；rule 为空时仍以 (line, evidence) 区分，
    只要二者至少一项非空就不会把不同条目误并成一条。
    """
    if not isinstance(loc, dict):
        return None
    line = loc.get("line")
    line_s = None if line in (None, "") else str(line)
    evidence = str(loc.get("evidence") or "")
    if line_s is None and not evidence:
        return None
    return (line_s, evidence, rule)
```

- 事实：证据位置去重键 `(str(line) 或 None, evidence 字符串, rule)`；非 dict 返回 None（不去重）；line 与 evidence 同时为空返回 None（按原样保留，不合并）。
- P2 改写方式：保留。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="181" -->
```python
    def _add_location(key: tuple, rule: str, loc: Any) -> None:
        ident = _location_identity(loc, rule)
        if ident is not None:
            seen = seen_locations.setdefault(key, set())
            if ident in seen:
                return
            seen.add(ident)
        locations.setdefault(key, []).append(loc)

    for f in findings:
        key = (
            _f(f, "file_path") or _f(f, "file"),
            _f(f, "vuln_type") or _f(f, "rule") or _f(f, "type"),
        )
        rule = str(key[1] or "")
```

- 事实：`dedup_findings` 的归并键为原始 `(file_path|file, vuln_type|rule|type)`（不做大小写/斜杠归一，与 severity floor 的 `_path_key` 不同）；证据位置按 ident 去重累积，按输入顺序保存。
- P2 改写方式：保留归并键口径（注意与 floor 的 path 归一不一致是主项目现状）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="200" -->
```python
        existing = _f(f, "evidence_locations")
        if isinstance(existing, list) and existing:
            for loc in existing:
                _add_location(key, rule, loc)
        else:
            _add_location(key, rule, _evidence_location(f))
        old = best.get(key)
        if old is None:
            best[key] = f
            continue
        new_rank = _SEV_ORDER.get(_sev_word(f).lower(), 9)
        old_rank = _SEV_ORDER.get(_sev_word(old).lower(), 9)
        if new_rank < old_rank:
            best[key] = f
```

- 事实：若条目已带非空 `evidence_locations`，展开其全部位置而非重算；否则用 `_evidence_location(f)`；同组保留 `_sev_word` rank 更小（severity 更高）的条目；rank 相等保留先出现者（仅 `<` 才替换）。
- P2 改写方式：保留（两级归并时依赖展开已有的 evidence_locations）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="214" -->
```python
    out: list[dict] = []
    for key, f in best.items():
        if isinstance(f, dict):
            # 浅副本再加键：主应用 dry-run 兜底报告的 findings 与 meta.agent0_findings
            # 共享同一批原始 dict——原地加键会污染 agent0 基线（T47 A6 硬约束：
            # meta.agent0_findings 不变）。副本保留全部现有键值，归并结果内容不变。
            f = dict(f)
            f["evidence_locations"] = locations[key]
        out.append(f)
    return out
```

- 事实：输出只对 **dict** 条目做浅拷贝并写入 `evidence_locations`；**非 dict（对象）条目原样 output，不附加 `evidence_locations`**（尽管 `locations` 已累计）。这依赖上游 `merge_agent0_baseline` 先把 pydantic 对象 `model_dump()` 成 dict。
- P2 改写方式：若 P2 传 dataclass/对象，必须先在 `merge_agent0_baseline` 或适配层转 dict（或扩展本函数给对象设属性），否则多证据区块在 MD/HTML 中不会渲染。
- 原语义可否保留：部分不能（目标环境无 pydantic，需显式保证 dict 化）。
- 不确定项：P2 的归并入口是否会保证 dict 形态（取决于流水线迁移设计）。

<!--cite file="codeark/agents/report_agent.py" line="246" -->
```python
def merge_agent0_baseline(
    findings: list[dict],
    agent0_findings: list[dict] | None,
    *,
    findings_include_agent0: bool = False,
) -> list[dict]:
    """定稿层唯一来源：确定性去重 + Agent0 规则层行合并。
```

- 事实：`merge_agent0_baseline(findings, agent0_findings, *, findings_include_agent0=False)` 是定稿层唯一来源（去重 + agent0 规则行合并），也用于 risk_score 计算（跨模块核对）。
- P2 改写方式：保留为公开可用函数（不在 `__all__`），确保风险分与报告同源。
- 原语义可否保留：能。
- 不确定项：`merge_agent0_baseline` 在 P2 是否需要被风险分模块复用（取决于其他子调查）。

<!--cite file="codeark/agents/report_agent.py" line="267" -->
```python
    def _alias_row(f: Any) -> Any:
        row = f.model_dump() if hasattr(f, "model_dump") else f
        if isinstance(row, dict):
            row = dict(row)
            row.setdefault("file_path", row.get("file") or "")
            row.setdefault("vuln_type", row.get("rule") or row.get("type") or "")
        return row

    if findings_include_agent0:
        return dedup_findings([_alias_row(f) for f in findings or []])
    normalized = dedup_findings([f.model_dump() if hasattr(f, "model_dump") else f for f in findings])
```

- 事实：`_alias_row` 对 pydantic 对象调用 `model_dump()`，对 dict 做浅拷贝并 `setdefault` 补别名 `file_path`（来自 file）与 `vuln_type`（来自 rule/type）；`findings_include_agent0=True` 时对 findings 单次归一+归并；默认先归并 findings，再与 agent0 规则行合并。
- P2 改写方式：去掉 pydantic 分支或保留 `hasattr(model_dump)` 兼容；确保 dict/dataclass 先归一；别名键必须补齐以贯通 SARIF/Markdown 渲染。
- 原语义可否保留：能（用 dict 输入时）。
- 不确定项：dataclass 若提供 `model_dump` 风格方法可无缝；否则适配层需 `asdict`。

<!--cite file="codeark/agents/report_agent.py" line="280" -->
```python
        if not isinstance(a, dict):
            continue
        row = dict(a)
        row.setdefault("file_path", row.get("file") or "")
        row.setdefault("vuln_type", row.get("rule") or row.get("type") or "")
        rule_rows.append(row)
    if rule_rows:
        return dedup_findings([*rule_rows, *normalized])
    return normalized
```

- 事实：`agent0_findings` 中非 dict 条目被忽略；dict 条目浅拷贝+补别名后追加在 findings 之前参与 `dedup_findings`（所以相同 rank 时 agent0 行先出现者胜出）。
- P2 改写方式：保留；若 P2 的 agent0 结果是 dataclass，需先转 dict，否则整批规则行被丢弃。
- 原语义可否保留：能（dict 输入）。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="74" -->
```python
def _f(f: Any, key: str, default: Any = "") -> Any:
    """兼容 dict 与 pydantic 模型两种条目形态。"""
    if isinstance(f, dict):
        return f.get(key, default)
    return getattr(f, key, default)
```

- 事实：`_f` 统一读取 dict（`get`）或对象（`getattr`），默认值 `""`；不抛异常。
- P2 改写方式：保留（可兼容 dict 与 dataclass）；default 为 `""` 使缺失字段在各类判断中按假值处理。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="62" -->
```python
_RULE_RE = re.compile(r"\[(PIT-[A-Z]+-\d+)\]")


def _rule_of(f: Any) -> str:
    """取规则编号：优先 rule 字段，其次从标题的 [PIT-...] 前缀抽取。"""
    rule = str(_f(f, "rule") or "").strip()
    if rule:
        return rule
    m = _RULE_RE.search(str(_f(f, "title") or ""))
    return m.group(1) if m else ""
```

- 事实：`_rule_of` 优先取 `rule` 字段（strip），为空则从 title 用正则 `\[(PIT-[A-Z]+-\d+)\]` 抽取，未命中返回 `""`。
- P2 改写方式：保留正则或按 P2 规则编号格式调整（若 P2 规则码不同，需改）。
- 原语义可否保留：能（P2 若沿用 PIT-* 规则码）。
- 不确定项：P2 的规则编号格式是否与 `PIT-[A-Z]+-\d+` 一致。

<!--cite file="codeark/agents/report_agent.py" line="43" -->
```python
SARIF_VERSION = "2.1.0"

_SEV_ORDER = {"critical": 0, "high": 1, "medium": 2, "low": 3}
```

- 事实：severity 排序字典 `_SEV_ORDER`：critical=0/high=1/medium=2/low=3；未知值用 9（末尾）；`SARIF_VERSION = "2.1.0"`。
- P2 改写方式：保留常量；`__all__` 已导出 `SARIF_VERSION`。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/agents/report_agent.py" line="48" -->
```python
_SEV_CN = {"critical": "严重", "high": "高危", "medium": "中危", "low": "低危"}
_RULE_CN = {
    "PIT-E-23": "不可见字符",
    "PIT-E-54": "双向文本（Trojan Source）",
    "PIT-E-07": "Base64 编码载荷",
    "PIT-E-14": "ROT13 编码载荷",
    "PIT-E-36": "反转编码载荷",
    "PIT-E-57": "分层编码载荷",
    "PIT-T-46": "AI 代理指令文件注入",
    "PIT-T-51": "指令覆盖",
    "PIT-N-06": "文档/文件投毒",
}
```

- 事实：中文展示映射：4 个 severity 中文名 + 9 个 PITAX 规则码中文名；只在非 en 分支使用（Markdown 摘要 top、finding 标题）。
- P2 改写方式：若保留中文报告，迁移这 13 条映射（属确定性文案，不是 report_lang 键）；若 P2 规则集不同需同步。
- 原语义可否保留：能（需 P2 规则码一致）。
- 不确定项：P2 是否沿用这 9 条 PITAX 规则（取决于 pitax 迁移范围）。

### 3.7 report_lang.py 结构（专问 2）

<!--cite file="codeark/report_lang.py" line="1" -->
```python
"""报告语言开关（ARCA_REPORT_LANG）——模板与确定性文案的双语单一数据源。

契约（IC27 合规，2026-11-07）：
- 默认（env 未设/非 en）→ 中文，且必须与历史原文**逐字节一致**（现有测试锚钉住）；
- ``ARCA_REPORT_LANG=en`` → 英文分支，渲染产物（json/md/html）确定性文案零 CJK；
- ``t(key)`` 双元组 ``(中文, English)`` 就地并排，改中文必须同步审英文；
- **范围边界**：只管我方确定性产出（模板标签、dry/降级文案、兜底结论）。
  模型实时输出（Scout/Verify/Arbiter 真跑）与 node_errors 里的异常文本不归本层，
  en 模式下仍可能含 CJK——属已知边界，与 security-notes 的披露口径一致。
"""
```

- 事实：模块契约：默认（env 未设或非 en）中文且与历史逐字节一致；`ARCA_REPORT_LANG=en` 时英文分支的确定性文案零 CJK；`t(key)` 双元组 `(中文, English)`；语言层只覆盖确定性产出，不覆盖模型实时输出与 node_errors 异常文本（en 模式下仍可能含 CJK）。
- P2 改写方式：保留这些语义边界；P2 若不迁 env 开关，可把语言作为显式参数，默认中文以保字节兼容。
- 原语义可否保留：能（改为注入语言后，默认 zh 分支可逐字节保真）。
- 不确定项：P2 是否需要英文分支与零 CJK 约束。

<!--cite file="codeark/report_lang.py" line="11" -->
```python
from __future__ import annotations

import os

__all__ = ["is_en", "t"]


def is_en() -> bool:
    return (os.environ.get("ARCA_REPORT_LANG") or "").strip().lower() == "en"
```

- 事实：`__all__ = ["is_en", "t"]`；唯一导入是 stdlib `os`；`is_en()` 每次调用读取环境变量 `ARCA_REPORT_LANG`，strip+lower 后严格等于 `"en"` 才返回 True，否则 False（中文）。除 `is_en`/`t`/私有 `_STRINGS` 外无其它公开函数或常量。
- P2 改写方式：**这是本模块唯一违反「分析核心不读环境变量」的点**（L19）。改为 `lang: str` 参数或由适配层/`ConfigSnapshot` 求值后注入；若保留 `is_en()` 名字以最小化 call site 改动，可让它读取模块级只读配置（由入口设置），但会引入全局状态，建议显式参数。
- 原语义可否保留：部分不能（不能原样在 analysis 核心读 env；语言选择语义可保真）。
- 不确定项：BRIEF 写的是「读环境变量取凭据」，`ARCA_REPORT_LANG` 并非凭据——是否允许读非凭据 env 需 GPT/架构裁定。

<!--cite file="codeark/report_lang.py" line="22" -->
```python
# key → (中文原文【逐字节=历史】, English)。新增键时中文侧必须从现有调用点原样搬运。
_STRINGS: dict[str, tuple[str, str]] = {
    # ── markdown 模板（report_agent.build_markdown）──
    "report.title": ("漏洞扫描报告", "Vulnerability Scan Report"),
    "md.conclusion_h": ("整体结论", "Conclusion"),
    "md.quarantine_h": ("审计防护（Prompt 隔离层）", "Audit Protections (Prompt Quarantine)"),
    "md.q_files": (
        "- 扫描文件 {a} 个，其中 {b} 个含需消毒内容",
        "- Scanned {a} file(s), {b} with content that needed sanitization",
    ),
    "md.q_chars": (
        "- 剥离不可见/Bidi 字符 {a} 个；中和注入触发词 {b} 处",
        "- Stripped {a} invisible/Bidi characters; neutralized {b} injection trigger phrase(s)",
    ),
```

- 事实：`_STRINGS` 是模块级私有 `dict[str, tuple[str, str]]`（key → (中文, English)）；单行或括号内相邻字符串字面量写法；占位符为命名 `{a}/{b}/{c}/{d}/{e}/{f}/{h}/{l}/{m}`；中文侧逐字节等于历史 f-string。
- P2 改写方式：可原样搬运该 dict（纯内存、无依赖）；若只迁 report_agent 用到的键，删掉未引用 11 键（见下表）。
- 原语义可否保留：能。
- 不确定项：无。

<!--cite file="codeark/report_lang.py" line="68" -->
```python
    # ── pipeline 确定性 dry/降级文案 ──
    "dry.coverage_notes": (
        "dry-run：仅 agent0 PITAX 基线，未做模型补充扫描",
        "dry-run: agent0 PITAX baseline only; no model-based scan was performed",
    ),
    "dry.attack_path": (
        "PITAX 规则确定性命中（dry-run 占位）",
        "PITAX deterministic rule hit (dry-run placeholder)",
    ),
```

- 事实：`dry.*` 共 8 键（L69/73/77/81/85/89/93/97），供 pipeline 的 dry-run 确定性路径使用；report_agent 本身不引用。
- P2 改写方式：仅当 P2 迁 dry-run 流水线（`_dry_scout/_dry_verify/_dry_chains` 与 dry 结论）时才需要这 8 键；否则可不迁。
- 原语义可否保留：能。
- 不确定项：P2 是否保留 dry-run 模式（BRIEF 未明确，取决于其他子调查/裁定）。

<!--cite file="codeark/report_lang.py" line="102" -->
```python
    "fallback.conclusion": (
        "[确定性兜底定稿] 合议模型输出不可用（{a}），按 CONFIRMED 裁决机械汇总 {b} 条"
        "（severity 保守取 high，请人工复核）。",
        "[Deterministic fallback] Deliberation model output unavailable ({a}); mechanically "
        "aggregated {b} finding(s) from CONFIRMED verdicts (severity conservatively high; "
        "manual review required).",
    ),
    # ── 人话摘要 + 名词小抄（2026-11-10 用户测试反馈：非开发读者看不懂报告）──
    "md.summary_h": ("一句话摘要", "At a glance"),
    "md.summary_counts": (
        "发现 {a} 处问题：严重 {c} 处、高危 {h} 处、中危 {m} 处、低危 {l} 处。",
        "Found {a} issue(s): {c} critical, {h} high, {m} medium, {l} low.",
    ),
```

- 事实：`fallback.conclusion` 是 arbiter 确定性兜底文案（arbiter_agent.py L106 调用）；`md.summary_h`/`md.summary_counts` 属于「人话摘要」区（report_agent 使用）；双元组的相邻字面量在运行期拼为单字符串。
- P2 改写方式：`fallback.conclusion` 随 arbiter 是否迁移决定；`md.summary_*` 必须随报告迁移（若保留摘要区）。
- 原语义可否保留：能。
- 不确定项：P2 是否保留 arbiter 兜底路径（影响是否迁 fallback 键）。

<!--cite file="codeark/report_lang.py" line="204" -->
```python
    # ── HTML 模板（report_agent.build_html / _azure_summary，T39 2026-12-02）──
    # 英文侧=基线 f966d8b 硬编码原样搬运（en 逐字节金标见 tests/golden/）；
    # 中文侧术语与 Markdown 一致；severity 枚举、attack_detected 等机器键保留英文。
    "html.title": ("CodeRisk Arcanum — 漏洞扫描报告", "CodeRisk Arcanum — Scan Report"),
    "html.subtitle": (
        "确定性规则 + AI 裁决。本地生成；未向任何外部渠道发送。",
        "Deterministic rules + AI judge. Generated locally; nothing was sent to any external channel.",
    ),
    "html.card_findings": ("发现", "findings"),
    "html.card_pitax_hits": ("PITAX 规则命中", "PITAX rule hits"),
    "html.card_hypotheses": ("假设", "hypotheses"),
    "html.card_verdicts": ("裁决", "verdicts"),
    "html.card_degraded_verdicts": ("降级裁决", "degraded verdicts"),
```

- 事实：`html.*` 共 41 键；英文侧是从基线硬编码原样搬运（en 逐字节金标在 `tests/golden/`）；中文侧术语与 Markdown 一致；severity 枚举、`attack_detected` 等机器键保留英文。
- P2 改写方式：若保留英文模式，需带上这些键才能复现金标；若单语中文，可只保留中文侧，注意 `html.azure_*` 5 键随 azure 不迁可省。
- 原语义可否保留：能。
- 不确定项：P2 是否要求复现 en 金标（决定是否需完整 41 键）。

<!--cite file="codeark/report_lang.py" line="306" -->
```python
    "html.azure_none": ("无", "none"),
}


def t(key: str, **kwargs) -> str:
    """取双语串；带 kwargs 时按模板格式化（中文侧格式化结果须与历史 f-string 逐字节一致）。"""
    try:
        zh, en = _STRINGS[key]
    except KeyError:
        raise KeyError(f"report_lang: unknown key {key!r}") from None
    template = en if is_en() else zh
    return template.format(**kwargs) if kwargs else template
```

- 事实：`t(key, **kwargs)`：查 `_STRINGS[key]`；未知键抛 `KeyError("report_lang: unknown key '...'")`；按 `is_en()` 选 en/zh；**仅当传入 kwargs 时**才 `template.format(**kwargs)`，否则原样返回模板；无缓存/无 I/O。
- P2 改写方式：保留同名 `t`（call site 零改动）或重写；若改为显式 `lang`，`t(key, lang, **kwargs)` 需改 76 处调用或包装局部函数；`KeyError` 契约与格式化占位符语义需保留以保真。
- 原语义可否保留：能。
- 不确定项：无。

### 3.8 国际化使用清单（专问 1）

- `t()` 调用表达式共 **76 处**（`grep -oE '\bt\('` 核实；其中 71 处带字面量键，5 处为动态键调用：L521 `t(key)`、L630 `t(note_key)`、L699 `t(label_key)`、L736 `t(label_key)`、L743 `t(label_key)`），覆盖 **87 个**唯一键；`_STRINGS` 共 98 键，report_agent 未引用的 11 键见下表备注。
- `is_en()` 使用点 3 处：L401（摘要 top 的中文规则名替换）、L451（finding 标题分支）、L609（HTML `lang` 属性）；导入在 L25。
- 另有不经 `t()` 的中文常量：`_SEV_CN`（L48）、`_RULE_CN`（L49-59），仅中文分支用。

完整键表（定义行 = `codeark/report_lang.py`；调用行 = `codeark/agents/report_agent.py`）：

**Markdown 模板（25 键）**

| 键 | 定义行 | report_agent 调用行 |
|---|---|---|
| report.title | 25 | 373 |
| md.conclusion_h | 26 | 419 |
| md.quarantine_h | 27 | 423 |
| md.q_files | 28 | 424 |
| md.q_chars | 32 | 425 |
| md.q_changed | 36 | 429 |
| md.deepen_fail | 37 | 432 |
| md.node_errors_h | 42 | 434 |
| md.node_err_line | 43 | 436 |
| md.clean | 47 | 440 |
| md.file | 48 | 460 |
| md.line | 49 | 462 |
| md.code | 50 | 468 |
| md.evidence | 51 | 470 |
| md.evidence_locations_h | 54 | 479 |
| md.evidence_location_item | 55 | 483–488（键在 484） |
| md.attack_path | 59 | 472 |
| md.fix | 60 | 474 |
| md.chains_h | 61 | 492 |
| md.chain_i | 62 | 496 |
| md.chain_i_suffix | 63 | 495 |
| md.chain_pre | 64 | 500 |
| md.chain_lat | 65 | 503 |
| md.chain_impact | 66 | 506 |
| md.chain_fix | 67 | 508 |

**pipeline dry / arbiter fallback（9 键，report_agent 不引用）**

| 键 | 定义行 | report_agent 调用行 |
|---|---|---|
| dry.coverage_notes | 69 | 未引用（pipeline.py L184） |
| dry.attack_path | 73 | 未引用（pipeline.py L180） |
| dry.suggested_verification | 77 | 未引用（pipeline.py L182） |
| dry.verify_evidence | 81 | 未引用（pipeline.py L197） |
| dry.conclusion | 85 | 未引用（pipeline.py L391） |
| dry.chain_pre | 89 | 未引用（pipeline.py L206） |
| dry.chain_impact | 93 | 未引用（pipeline.py L208） |
| dry.chain_fix | 97 | 未引用（pipeline.py L209） |
| fallback.conclusion | 102 | 未引用（arbiter_agent.py L106） |

**摘要 / 名词小抄（23 键）**

| 键 | 定义行 | report_agent 调用行 |
|---|---|---|
| md.summary_h | 110 | 378 |
| md.summary_counts | 111 | 387–394（键在 388） |
| md.summary_top | 115 | 未引用（全仓 grep 无调用） |
| md.summary_clean | 119 | 405 |
| md.summary_dry | 124 | 未引用（全仓 grep 无调用） |
| md.summary_scope | 129 | 380 |
| md.summary_top_ranked | 133 | 403 |
| md.summary_raw_grouped | 140 | 410 |
| md.summary_mode_dry | 145 | 413 |
| md.summary_mode_full | 149 | 415 |
| md.summary_note_dry | 153 | 413 |
| md.summary_note_full | 157 | 415 |
| md.summary_next_dry | 161 | 413 |
| md.summary_next_full | 165 | 415 |
| md.source_dry | 169 | 464 |
| md.source_evidence | 173 | 466 |
| md.glossary_h | 177 | 512 |
| md.glossary.rule | 178 | 514（经 521 `t(key)`） |
| md.glossary.sev | 183 | 515（经 521） |
| md.glossary.line | 187 | 516（经 521） |
| md.glossary.score | 191 | 517（经 521） |
| md.glossary.confidence | 195 | 518（经 521） |
| md.glossary.verdict | 199 | 519（经 521） |

**HTML 模板（41 键）**

| 键 | 定义行 | report_agent 调用行 |
|---|---|---|
| html.title | 207 | 612、614 |
| html.subtitle | 208 | 615 |
| html.card_findings | 212 | 602 |
| html.card_pitax_hits | 213 | 603 |
| html.card_hypotheses | 214 | 604 |
| html.card_verdicts | 215 | 605 |
| html.card_degraded_verdicts | 216 | 606 |
| html.note_counts | 217 | 628→630 |
| html.note_counts_slim | 227 | 626→630 |
| html.note_raw_grouped | 235 | 634 |
| html.conclusion_h | 240 | 638 |
| html.audit_h | 241 | 654 |
| html.azure_h | 242 | 659 |
| html.findings_h | 243 | 670 |
| html.chains_h | 244 | 723 |
| html.audit_quarantine | 245 | 642–646（键在 643） |
| html.audit_deepen | 250 | 648 |
| html.audit_severity_floor | 255 | 650 |
| html.audit_node_degradation | 259 | 652 |
| html.clean | 260 | 662 |
| html.f_code | 264 | 687 |
| html.f_evidence | 265 | 689→699 |
| html.evidence_locations_h | 267 | 706 |
| html.evidence_location_item | 268 | 712 |
| html.f_attack_path | 272 | 690→699 |
| html.f_verdict | 273 | 691→699 |
| html.f_confidence | 274 | 692→699 |
| html.f_remediation | 275 | 693→699 |
| html.line | 276 | 678 |
| html.untitled | 277 | 673 |
| html.chain_fallback | 278 | 727 |
| html.chain_pre | 279 | 730→736 |
| html.chain_lat | 280 | 731→736 |
| html.chain_impact | 281 | 740→743 |
| html.chain_fix | 282 | 740→743 |
| html.footer | 283 | 746 |
| html.azure_disabled | 288 | 560 |
| html.azure_enabled_empty | 293 | 580 |
| html.azure_cs | 297 | 564–569（键在 565） |
| html.azure_pii | 302 | 574–578（键在 575） |
| html.azure_none | 306 | 573 |

### 3.9 专问 5：文件/子进程/网络/环境变量/async/pydantic/不可信文本

- 文件读写：两文件均**无**（无 `open`/`Path`/写文件调用）。
- 子进程：**无**（无 `subprocess`/`os.system`）。
- 网络：**无**（无 `requests`/`urllib`/socket；SARIF 的 `$schema`/`informationUri` 仅为字符串）。
- 环境变量：仅 `codeark/report_lang.py:19` `os.environ.get("ARCA_REPORT_LANG")`（`import os` 在 L13）；report_agent 通过 `is_en()` 间接调用。
- async：两文件均**无** `async def`/`await`；所有函数同步（`render_report` 被 async pipeline 在 `pipeline.py:421` 同步调用）。
- 第三方库：**无**（stdlib `os`/`re`/`json`/`html.escape`/`typing` + 内部 `codeark.report_lang`）。
- pydantic：两文件均**不 import pydantic**；report_agent 通过鸭子类型兼容 pydantic 模型：`_f` 的 `getattr`（L74-78）、`hasattr(f, "model_dump")`（L268、L277）、`hasattr(c, "model_dump")`（L808）、`f.severity = base`（L112-113）。
- prompt / 不可信文本：本模块**不构造 prompt、不调 LLM、不调工具**；不可信文本（均为上游模型/扫描结果）：finding `title`/`description`/`file_path`/`line`/`code_snippet`/`evidence`/`attack_path`/`fix`/`remediation`/`evidence_locations[].evidence`、chain `title`/`preconditions`/`lateral_moves`/`impact`/`remediation`、`conclusion`、`meta.node_errors` 的 node/err、`quarantine_stats.changed_files`、`azure` 统计文本。去向：HTML 中动态值经 `_esc` 转义；Markdown/JSON/SARIF 原样输出（无转义/净化）；均不进入任何 prompt，因此不存在「prompt 数据块外拼接」问题。
- 无其它净化：无 quarantine 调用、无 URL 编码、无正则清洗；`_path_key`（L81-82）仅用于匹配的路径归一。

### 3.10 专问 6：目标环境（零第三方依赖、分析核心不读写文件/不读 env）下的可行处理方式与代价

三种基本方式是 A（整体迁入独立纯内存语言模块 + 语言注入）、B（只迁 report_agent 所需 87 键子集）、C（固定单一语言模板/单语化）；D 为与目标仓已有 `is_en()` 组合的落地方式。

| 方案 | 做法 | 代价 / 风险 | 可行性 |
|---|---|---|---|
| A. 整体迁入独立语言模块（96 活跃键或全 98 键）+ 语言注入 | P2 新建纯内存 `report_lang`（stdlib only），搬运 `_STRINGS`、`t`；把 `is_en()` 改为 `lang: str` 参数或 `ConfigSnapshot` 字段（默认中文） | 需维护 98 条双语字符串（285 行）；`report_agent` 的 3 处 `is_en()` 需改成参数传递（or 局部变参）；可复现 zh 默认逐字节 + en 金标；若保留 `is_en` 函数名但读全局配置，改动小但有全局状态 | 推荐；完全满足零第三方与纯净约束 |
| B. 只迁 report_agent 所需 87 键子集 | 删掉 8 个 `dry.*`、`fallback.conclusion`、`md.summary_top`、`md.summary_dry`（后 2 个全仓无调用） | 省 11 键（约 30 行），但若 P2 还迁 dry-run 流水线或 arbiter 兜底，仍须补回 9 键；dead 2 键可不迁 | 可行，取决于 P2 是否保留 dry/fallback 路径 |
| C. 固定单一语言模板（单语化） | 删除 `t()`/`is_en()`/`_STRINGS`，把 87 个键替换为固定中文字面量（或英文），并固定 `_RULE_CN`/`_SEV_CN` 分支；`html lang` 固定 `zh-CN` | 最小运行时代码（约 90 条字面量），但改 76 处调用点/模板结构；丢失 `ARCA_REPORT_LANG=en` 与 en 金标兼容（`tests/golden/report_html_en_*.html` 逐字节锚失效）；若只固定中文，中文默认输出可逐字节保真；若 P2 测试期望英文则不可行 | 可行但牺牲双语/金标保真；建议至少等 P2 确认是否需要 en |
| D. 复用 P2 已有精简 `is_en()` + 模块内表 | 报告模块内置 `t` 与所需 `dict`；语言由适配层求值后传入（或保留 `is_en` 但移至适配层） | 改动最小：call site 仍调 `t(key, ...)`，只加一个 `lang` 参数/上下文；需把现有 `report_lang.is_en()` 的 env 读取移出 analysis 核心 | 可行，推荐与 A/B 组合 |

补充：`html.escape`/`json`/`re` 均为 stdlib，可直接保留；`_SEV_CN`/`_RULE_CN`（13 条）不依赖 `report_lang`，可随 `report_agent` 一起搬。若 P2 不迁 azure（BRIEF R2 明确 azure 不搬迁），`_azure_summary` 与 5 个 `html.azure_*` 键可省（报告将不再有「Azure 门禁」区，属有意的行为删减）。

### 3.11 BRIEF §2 通用问题 Q1–Q4

- **Q1（原文/quarantine 文件使用）**：report_agent 不接收、不读取文件原文或 quarantine 后文件；只接收上游已结构化的 `final`/`attack_chains`/`meta`。隔离统计由上游以数字/文件名列表放进 `meta.quarantine_stats` 后展示。不构造 prompt；不可信文本进入渲染产物，HTML 面全部 `_esc`，Markdown/JSON/SARIF 原样（无 quarantine 数据块机制，也不需要，因为不是 prompt）。
- **Q2（同步端口/模型/工具/重试改写）**：无模型调用、无工具调用、无重试，无需重写为端口调用；仅需（1）语言来源改为注入（消除 `report_lang.py:19` 的 env 读取），（2）统一 findings 为 dict/dataclass 输入（去掉 pydantic 依赖），（3）`render_report` 不原地改调用方 `meta`（或 P2 调用方传副本）。`apply_severity_floor` 的原地 severity 写回在不可变模型下需改为返回新对象。
- **Q3（可安全剥离的依赖）**：可直接剥离的只有 pydantic 运行时形态（改为 dict/dataclass）与 `os` 环境读取（改为注入）；不可剥离且会改变行为：`report_lang.t`/`_STRINGS`（87 键模板文案）、`is_en` 三个分支、`_RULE_CN`/`_SEV_CN`、`html.escape` 转义、`_SEV_ORDER` 排序、`model_dump` 兜底（若不改数据形态则非 dict 条目不附带 evidence_locations）。
- **Q4（P2 必须补的报告/schema/降级语义）**：四格式结构（尤其 SARIF 字段与 JSON 顶层键）、meta 字段名（`raw_matches`/`grouped_findings`/`dry_run`/`quarantine_stats`/`deepen_failures`/`node_errors`/`severity_floor_upgraded`/`agent0_findings`/`hypothesis_set`/`verifications`/`verify_degraded`/`azure`/`files_scanned`）、双计数口径、`evidence_locations` schema 与 `(line, evidence, rule)` 去重、severity floor 与 `_conf_as_sev` 阈值、HTML 转义与允许清单、默认中文逐字节兼容锚。

## 4. 调用点清单表

| 类型 | 文件:行号 | 现状 | P2 处置 |
|---|---|---|---|
| 模型调用 | 无（report_agent.py 全文件；report_lang.py 全文件） | 无 LLM、无 prompt | 无需改写；直接作为同步纯函数调用 |
| 工具调用 | 无 | 无工具调用（确定性模板渲染） | 无需改写 |
| 重试 | 无 | 无重试逻辑 | 无需改写 |
| 文件读写 | 无 | 两文件均无 `open`/`Path`/写文件 | 无需改写；持久化交给适配层 |
| 子进程 | 无 | 无 `subprocess` | 无需改写 |
| 环境变量 | `codeark/report_lang.py:19` | `os.environ.get("ARCA_REPORT_LANG")`，每次 `is_en()` 读取 | 改为显式 `lang` 参数/`ConfigSnapshot` 注入；把 `is_en` 移出 analysis 核心或接受非凭据 env 裁定 |
| 网络 | 无 | 无网络调用 | 无需改写 |
| async | 无 | 所有函数同步；无 `async def`/`await` | 可直接同步调用（调用它的 pipeline 是 async，但本模块同步） |
| 第三方库 | 无 | stdlib `re`/`json`/`html.escape`/`typing`/`os` + 内部 `report_lang` | 无需剥离第三方；`html.escape`/`json`/`re` 保留 |
| i18n 调用 | `report_agent.py:25,401,451,609` + 76 处 `t(` | 87 键、3 处语言分支 | 注入语言 + 迁入 87 键表（或单语化） |
| 输入对象原地修改 | `report_agent.py:109–116, 216–221, 804–806` | severity floor 回写 findings；dedup 给 dict 加 `evidence_locations`；`render_report` 给 meta 加 `raw_matches`/`grouped_findings` | 若 P2 用不可变/frozen 数据，改为复制后返回新对象；meta 建议浅拷贝 |
| 鸭子类型兼容 | `report_agent.py:74–78, 112–113, 268, 277, 808` | `dict`/`getattr`/`model_dump`/`setattr` | 统一 dict 输入，保留 `_f` 兼容；dataclass 可保留 getattr 路径 |

## 5. 依赖剥离表

| 依赖模块 | 用在哪（行号） | 剥离后行为是否改变 | 建议 |
|---|---|---|---|
| `codeark.report_lang.is_en` | report_agent.py L25（导入）、L401、L451、L609 | 是：影响 zh/en 两套模板、HTML `lang`、摘要 top 的中文规则名、finding 标题格式 | 由适配层注入 `lang`（显式参数或 ConfigSnapshot），或迁移独立纯数据模块并去掉 env 读取 |
| `codeark.report_lang.t` / `_STRINGS` | report_agent.py L25 及 76 处 `t(`（87 键；全表见 3.8） | 是：所有标签/模板/摘要/小抄/HTML 文案 | 迁移 87 键子集（或按 P2 dry/fallback 需求 96 键）；保留 `KeyError` 与 `{a}` 占位符语义 |
| `dry.*`（8 键）/ `fallback.conclusion`（1 键） | 不在 report_agent；pipeline.py L180/182/184/197/206/208/209/391；arbiter_agent.py L106 | 若 P2 迁 dry-run/arbiter 兜底则剥离会改变其文案语言/内容 | 按 P2 迁移范围决定是否携带 9 键（建议随语言表一起带，成本仅 ~20 行） |
| `md.summary_top`、`md.summary_dry`（2 键） | 仅 report_lang.py L115、L124 定义；全仓无调用 | 否（死键） | 建议不迁 |
| pydantic 对象形态（`model_dump`/属性/`setattr`） | report_agent.py L74–78、L112–113、L268、L277、L808 | 是：目标环境无 pydantic；非 dict 对象在 `dedup_findings` 中不附带 `evidence_locations`（L216–222），且 `json.dumps` 对对象失败 | 适配层/归并入口统一转 dict（或 `asdict`）；保留 `_f` 与 `hasattr(model_dump)` 兼容作为防御 |
| `html.escape` / `json` / `re` / `typing` | report_agent.py L19、L21、L22、L23 等 | 否（stdlib） | 保留 |
| `os`（report_lang.py L13/L19） | 仅 `is_en()` 读 env | 改为注入后不需要 | 移除；若接受非凭据 env，则保留在适配层 |
| `_SEV_CN` / `_RULE_CN`（模块内常量，非外部依赖） | report_agent.py L48、L49–59，用于 L401–402、L455–456 | 剥离会改变中文标题/摘要（英文分支不受影响） | 随中文模式保留；若 P2 规则集变化需同步映射 |
| `SARIF_VERSION` | report_agent.py L43、L351 | 否（常量） | 保留 |

## 6. 数据结构与 schema 清单

### 6.1 输入 / 输出

- `render_report(final, formats, attack_chains=None, meta=None, *, findings_include_agent0=False) -> dict[str, Any]`；输出键为请求格式的子集：`json`（str）、`sarif`（dict）、`markdown`（str）、`html`（str）。
- `final`：list（findings）| dict（`findings`/`results` + `conclusion`）| 对象（属性 `findings`/`results`、`conclusion`）。
- finding 字段（主项目消费）：`file` / `file_path`、`line` / `line_start`、`line_end`（未直接读）、`rule` / `vuln_type` / `type`、`title`、`description`、`severity`、`confidence`、`code_snippet`、`evidence`、`evidence_source`、`attack_path`、`fix` / `remediation`、`verdict`、`cwe`、`pitax`（dict：`evidence`、`occurrence_lines`）、`evidence_locations`（list[dict]）。
- `evidence_locations` item：`{line: int|str|None, evidence: str, severity: str, occurrence_lines?: list}`（由 `_evidence_location` 生成；`severity` 经 `_sev_word`）。
- chain 字段：`title`、`preconditions`（list）、`lateral_moves`（list）、`impact`、`remediation`。
- `meta` 消费键：`agent0_findings`、`files_scanned`、`raw_matches`、`grouped_findings`、`dry_run`、`quarantine_stats{files_total, files_changed, chars_removed, patterns_neutralized, changed_files}`、`deepen_failures`、`node_errors`（dict）、`hypothesis_set{hypotheses}`、`verifications`、`verify_degraded`、`severity_floor_upgraded`、`azure{enabled, content_safety{...}, language{...}}`。
- `meta` 写出键（原地）：`raw_matches=len(findings)` 或 `len(findings)+len([dict a in agent0])`；`grouped_findings=len(归并后 findings)`。

### 6.2 SARIF 2.1.0 文档（`build_sarif`）

| 路径 | 来源/规则 | 默认/约束 |
|---|---|---|
| `$schema` | 固定字符串 `https://json.schemastore.org/sarif-2.1.0.json` | — |
| `version` | `SARIF_VERSION = "2.1.0"` | 常量 |
| `runs[0].tool.driver.name` | `"CodeRisk Arcanum"` | 硬编码 |
| `runs[0].tool.driver.informationUri` | `https://www.modelscope.cn/studios/Weike22/coderisk-arcanum` | 硬编码 |
| `runs[0].tool.driver.rules[]` | `id = rule\|vuln_type\|type\|"RULE"`；`shortDescription.text = title\|description\|rule_id`；`properties.{cwe, severity}` | cwe 缺省 `""`；severity 缺省 `_sev_word(f)`；按 rule_id 首次出现建 rule |
| `runs[0].results[]` | `ruleId`、`level`（error/warning）、`message.text`（evidence\|description\|title，可为 null）、可选 `locations[{physicalLocation.{artifactLocation.uri, region.{startLine, snippet.text}}}]`、可选 `properties.{evidence_locations}` | `locations` 仅 uri 真值；startLine=`line_start\|line\|0`；snippet=`code_snippet\|""`；properties 仅 evidence_locations 为非空 list |
| `runs[0].properties` | `raw_matches = Σ(非空 evidence_locations 长度 else 1)`；`grouped_findings = len(findings)` | 无校验器 |

### 6.3 去重 / severity 规则

- 归并键：`(file_path or file, vuln_type or rule or type)`（原样、不归一）；归并后副本来自「最高 severity 的首个条目」；输出按首次出现的 key 顺序（dict 插入序）。
- severity 取 `_sev_word`：`severity` 非空 → 原值（strip）；否则 `confidence` 数字映射（≥0.75 high，≥0.5 medium，其余 low；bool/None → ""）；否则 `"medium"`。rank 未知=9。
- `evidence_locations` 去重键：`(str(line) 或 None, str(evidence), rule)`；`line` 与 `evidence` 同空视为不可判（不去重）；已有 `evidence_locations` 的非空条目展开复用；非 dict 条目直接丢弃位置累计。
- `apply_severity_floor`：agent0 建 `(归一化 path, rule) → 最低 rank 的 severity`（仅允许 `_SEV_ORDER` 内值）；遍历 `final_report.findings`（属性访问），若 `(file_path|file, vuln_type)` 命中且 `_SEV_ORDER[cur] > _SEV_ORDER[base]`，则写回 `base`；对象写入失败静默跳过；返回升级数。
- HTML severity class：`str(sev or "medium").strip().lower()` 在 `_SEV_ORDER` 内保留否则 `medium`。

### 6.4 序列化与兼容行为

- JSON：`ensure_ascii=False, indent=2`；`findings` 为归并后的 dict 列表（`evidence_locations` 已注入）；`attack_chains` 若带 `model_dump` 已转为 dict；`conclusion` 为 str；`meta` 为原始 meta（含刚写入的双计数）。
- 归并/归一兼容：`_f` 同时支持 dict 与对象；`merge_agent0_baseline` 对 findings 中带 `model_dump` 的对象转 dict；`dedup_findings` 只对 dict 写 `evidence_locations`（对象不写，见 3.6）；`build_sarif` 只接受 dict。
- 逐字节兼容锚：中文默认输出须与历史逐字节一致（`tests/test_report_lang_en.py` 有中文锚与 en 零 CJK 断言）；英文 HTML 有金标 `tests/golden/report_html_en_full.html`、`report_html_en_empty.html` 按 bytes 比对（`tests/test_report_html_golden.py` L94–102）。`build_markdown` 在 meta 无 `raw_matches` 时逐字节不变；`build_html` 在 `evidence_locations` 恰为 1 时输出逐字节不变（L719-720 分支）。
- 无 pydantic 模型定义于本模块；无 dataclass；无校验器/枚举类，全部为 dict/字符串动态字段。

## 7. 降级与错误语义

- **无超时/重试/网络/LLM 降级**：本模块没有模型或工具调用，不存在超时、重试次数、尝试预算、熔断、流式等语义；也不做任何网络/文件 I/O。
- **上游降级展示**：`meta.deepen_failures` → 占位链披露；`meta.node_errors` → 节点降级列表（原文 err，不截断）；`meta.verify_degraded` → 卡片；`meta.quarantine_stats` → 隔离统计；`meta.azure.*` → 门禁状态展示。均为确定性展示，不触发额外调用。
- **输入形态兜底**：`final` 三形态兼容（list/dict/object）；`findings`/`results`/`conclusion` 缺失时 `[]`/`""`；`_f` 缺字段返回 `""`；chain 字段缺省空列表/空串；`meta` 缺省 `{}`（但 `render_report` 对 None 新建 dict，对非 None 原地改）。
- **解析/格式失败**：无 JSON 解析；`_rule_of` 用正则 `\[(PIT-[A-Z]+-\d+)\]` 从 title 兜底抽取，未命中返回 `""`；`t(key)` 未知键抛 `KeyError("report_lang: unknown key '...'")`（`KeyError` 原样冒泡，不降级）；`template.format(**kwargs)` 缺参数会抛 `KeyError`（主项目所有调用点都提供所需命名参数，见 3.8）。
- **容错**：`apply_severity_floor` 的 `setattr` 失败 `except Exception: continue`（不计入 upgraded）；`dedup_findings` 对非 dict location 跳过；`build_html` 对非 dict location 跳过；`_azure_summary` 对非 dict `az/content_safety/language` 静默忽略；`build_sarif` 对缺失字段宽松兜底（规则 `"RULE"`、startLine `0`、snippet `""`、message 可为 null）。
- **计数/统计**：`raw_matches`（render_report 写入 meta，按归并前条目数；SARIF 内另按证据位置数独立计算）；`grouped_findings`（归并后 len）；`severity_floor_upgraded`（`apply_severity_floor` 返回值，由调用方放入 meta 后展示）；`verify_degraded`（调用方计算）；quarantine 的 4 个计数 + changed_files；azure 的扫描/脱敏/批次数。
- **输出结尾**：Markdown 结尾 `"\n".join(lines).rstrip() + "\n"`；HTML 用 `"\n".join(parts)`（无尾换行）；SARIF 为纯 dict；JSON 字符串由 `json.dumps` 决定。

## 8. 不可保真项与不确定项汇总

### 不可保真项

1. **`is_en()` 的环境变量读取**（`codeark/report_lang.py:19`）：目标约束要求分析核心不读环境变量（BRIEF 措辞为「读环境变量取凭据」；`ARCA_REPORT_LANG` 非凭据，需裁定），但最稳妥形态是把语言选择改为显式参数/`ConfigSnapshot` 注入。原样保留会在 analysis 核心留下 env 读取。
2. **pydantic 对象兼容路径**：`report_agent` 没有 pydantic 依赖但依赖其运行时形态（`model_dump()`、属性、`setattr`）。目标环境无 pydantic 时，若输入统一为 dict 可完全保真；若输入为 dataclass/普通对象，`dedup_findings` 不会给非 dict 条目附加 `evidence_locations`（L216–222），`build_sarif` 的 `f.get` 也会失败，需统一在适配层转 dict（或改写为 dict-first）。
3. **输入原地修改**：`apply_severity_floor` 原地改 `final_report.findings[].severity`（L109–116）；`dedup_findings` 只对 dict 浅拷贝（L216–221）；`render_report` 原地给调用方 `meta` 写 `raw_matches`/`grouped_findings`（L804–806）。若 P2 使用 frozen dataclass/共享只读快照，这些副作用不能原样保留（floor 会静默不升级、meta 共享被污染），需改为复制/返回新对象。
4. **en 模式下模型文本仍可能含 CJK**：`report_lang` 明确披露只覆盖确定性文案，不覆盖模型输出与 `node_errors`（L7–9）。若 P2 要求报告零 CJK，仅迁本层不足以保真，需另加文本净化（主项目没有）。
5. **Markdown/SARIF/JSON 无转义/净化**：只有 HTML 面经 `_esc`；不可信文本可破坏 Markdown 结构（反引号/换行）或原样进入 SARIF/JSON。这是主项目现状，不是迁移缺失，但 P2 若要求全格式净化，会改变输出（部分不能保真）。

### 不确定项

1. P2 是否需要保留 `ARCA_REPORT_LANG=en` 语义与英文金标（`tests/golden/report_html_en_*.html` 按 bytes 比对）？决定迁 98 键、87/96 键还是单语固定模板（需 GPT/架构裁定）。
2. `md.summary_top`（report_lang L115）与 `md.summary_dry`（L124）全仓 grep 无调用，疑似遗留死键；是否可删需维护者确认。
3. P2 是否保留 dry-run 流水线（需 8 个 `dry.*` 键）与 arbiter 确定性兜底（需 `fallback.conclusion`）？决定语言表子集大小。
4. `ARCA_REPORT_LANG` 是否属于被禁止的「环境变量读取」（BRIEF 写「取凭据」，该变量不是凭据）；建议一律改为注入并请裁定。
5. `merge_agent0_baseline` 不在 `__all__` 却被 pipeline/风险分使用（跨模块核对）；P2 是否保留该函数/其与风险分同源约束，需与风险分/流水线子调查对齐。
6. HTML 与 Markdown 的 severity 兜底排序口径不一致（HTML 直接按 `severity or confidence or "medium"` 字符串查 `_SEV_ORDER`，Markdown/归并用 `_sev_word` 的 float confidence 映射），是否为有意行为/是否统一，需维护者确认（统一会改变边界输出）。
7. P2 若省略 azure 展示区，`_azure_summary` 与 5 个 `html.azure_*` 键的删除会使 HTML 输出不再包含「Azure 门禁」`<h2>`；是否接受该有意的行为删减，需产品/架构确认。
8. P2 是否要求 SARIF 严格校验（如 `startLine` 必须 int、`message.text` 不能为 null）；主项目未做，若加校验则与主项目宽松兜底语义有差异。

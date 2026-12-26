# findings-05 · pipeline / azure.preflight / provenance（P2 只读可行性调查）

> 子任务 05 · 调查日期 2026-12-26 · 仓库根 `D:\desk-top\NVIDIA DGX Spark黑客松\arcanum-spark\`
> 方法：用 Read 工具逐行读文件；Bash 只跑只读查询（grep、wc -l、git rev-parse / log / cat-file / diff --stat / status --porcelain、od 查看字节、一次 `sed -n` 打印 dashboard.py 第 144-152 行）。**未 import、未执行仓库代码、未跑测试、未安装任何包**；只写了本文件。
> 卡片里的行号均来自本机实际读到的内容；工作区文件是 LF 换行（三个目标文件的 CR 计数均为 0），可按字节直接比较。

## 0. 先读：与任务消息不一致之处（需调用方裁定）

1. **HEAD 不符**。BRIEF 写 HEAD `a93226a`；实际 `git rev-parse HEAD` = `a96626a10ca4fa9a8c38291086670baee7a560b5`（提交标题 "docs: add community files - CONTRIBUTING, SECURITY, CHANGELOG, PR template (T89/P2-6) (#11)"）。`git cat-file -t a93226a` 返回 "fatal: Not a valid object name a93226a"，即该哈希在本仓库不存在。三个目标文件与 HEAD 一致（`git diff --stat HEAD -- <三文件>` 输出为空），`git status --porcelain` 输出 0 行。**本报告全部行号来自 a96626a。**
2. **行数口径（与任务消息一致）**。真实行数就是 496 / 306 / 134。`wc -l` 只数换行符，所以给出 495 / 305 / 133：pipeline.py 与 provenance.py 以换行结尾，Read 工具把末尾换行之后的空行显示为第 496 / 134 行；preflight.py 的第 306 行 `    return GateOutcome(work, meta)` 是最后一行代码，其后没有换行符。（更正说明：调查过程中我曾据 `grep -c $'\r'` 的输出误判"工作区是 CRLF、preflight.py 末尾有孤立 CR"，后经 `tr -cd '\r'` 与 `tail -c` 字节检查确认三个文件均为 LF、CR 计数为 0。）
3. **"七阶段"口径**。源码自述是"6 节点"（见 §3.1 第一张卡），`run()` 内的注释编号是 1 → 1.45 → 1.5 → 2 → 2.5 → 3 → 3.5 → 4 → 5 → 5.5 → 6。本报告按源码编号陈述，不猜测"七"指哪七段。

## 1. 文件清单

### 1.1 本组负责的文件（已读到最后一行）

| 文件 | 总行数（wc -l / Read 显示） | 读到的行范围 | 说明 |
|---|---|---|---|
| `codeark/graph/pipeline.py` | 495 / 496 | 1–496（第 496 行为末尾空行） | 一次读完 |
| `codeark/azure/preflight.py` | 305 / 306 | 1–306（第 306 行是最后一行代码，其后没有换行符） | 一次读完 |
| `codeark/provenance.py` | 133 / 134 | 1–134（第 134 行为末尾空行） | 一次读完 |

### 1.2 为核实跨文件事实而辅助阅读的文件（非本组负责）

| 文件 | 读到的行范围 |
|---|---|
| `codeark/agents/agent0_pitax.py` | 1–33（全） |
| `codeark/agents/scout_agent.py` | 170–296 |
| `codeark/agents/verify_agent.py` | 92–137、503–582、654–865、921–1022 |
| `codeark/agents/deepen_agent.py` | 293–432 |
| `codeark/agents/arbiter_agent.py` | 40–234 |
| `codeark/agents/report_agent.py` | 83–122、244–291、420–439、553–612、634–655、754–829 |
| `codeark/graph/quarantine.py` | 1–133（全） |
| `codeark/graph/laya_runtime.py` | 36–85 |
| `codeark/models/routing.py` | 100–187 |
| `codeark/models/factory.py` | 856–905 |
| `codeark/models/schemas.py` | 1–264（全） |
| `codeark/report_lang.py` | 1–102、304–317 |
| `codeark/azure/__init__.py` | 1–57（全） |
| `codeark/azure/content_safety.py` | 1–297（全） |
| `codeark/azure/language.py` | 1–433（全） |
| `codeark/cli.py` | 97–266 |
| `codeark/tests/test_azure_preflight_wiring.py` | 1–72（全） |
| `codeark/tests/test_provenance.py` | 1–104（全） |
| `codeark/tests/test_pipeline_degrade.py` | 1–155（全） |

## 2. 一句话结论

- **`codeark/graph/pipeline.py`**：编排顺序、确定性兜底与统计口径可以保真搬运；但入口是 `async`、四个 LLM 阶段都是 `await` 委托、构造期读环境变量取调优参数、渲染期调用 provenance（起 git 子进程）、`is_en()` 每次调用读环境变量——这些都要改成同步端口 + 适配层注入；此外源码里**没有**整体状态枚举（ok / degraded / stopped），P2 需自行定义。
- **`codeark/azure/preflight.py`**：默认全关时零网络、零行为变化，可以整体剥离；只需保留 `meta.azure` 的"关闭"形状。开启路径依赖 httpx 与两个 Azure 云服务，在 P2 约束下不可复现。
- **`codeark/provenance.py`**：纯读环境变量 + 起 git 子进程，不碰 API Key；功能要保留只能由适配层算好后经 `ConfigSnapshot` 注入，核心里不再读环境变量、不起子进程。

## 3. 必须确认的事实

### 3.1 阶段顺序、每阶段的输入与输出（专项 1 前半）

源码自述的节点数与顺序：

<!--cite file="codeark/graph/pipeline.py" line="1" -->
```python
"""Graph 编排 — 6 节点流水线串联（无卡阶段骨架）。

把 6 个节点按蓝图顺序串成确定性流水线：
    agent0(PITAX规则) → scout(侦察) → verify(验证) → deepen(深挖)
        → arbiter(裁判合议) → report(报告渲染)
```

- 事实：源码自称 6 节点：agent0 → scout → verify → deepen → arbiter → report；`run()` 内另夹 1.45（Azure gate）、1.5（quarantine）、2.5（假设 gate）、3.5（记忆写回）、5.5（severity 打底）。
- P2 改写方式：沿用同一顺序；1.45 与 3.5 剥离（见 §5）。
- 原语义可否保留：能
- 不确定项：任务消息说的"七阶段"与源码"6 节点"口径不同（U2）。

**阶段总表**（行号均指 `codeark/graph/pipeline.py`，卡片见下）

| 注释序 | 阶段 | 输入 | 输出（写入 `GraphResult`） | 模型调用 | 失败语义 |
|---|---|---|---|---|---|
| 1 | Agent0 PITAX 规则（238） | `files` 原始文件 | `agent0_findings` | 无 | 不在 try 内，异常直接上抛 |
| 1.45 | Azure gate（245–257，默认关） | `files` 原始文件 | `azure`；并改写 `safe_files` | 无（开启时发 HTTP） | 异常只记账：`azure.degraded=True`、`node_errors["azure_gate"]`；`safe_files` 保持原始 |
| 1.5 | quarantine（258） | `safe_files` | `safe_files`、`quarantine_stats` | 无 | 不在 try 内 |
| 2 | Scout（261–294） | `files`（绑定工具）、`safe_files`（进 prompt）、`agent0_findings`、可选 `memory_prompt`、scout 模型 | `hypothesis_set`、`hypothesis_source` | 正常 1 次，另有回退模型最多 2 次 | 异常 → `node_errors["scout"]` + `_dry_scout` |
| — | 编号（297） | `hypothesis_set` | 就地写 `id`（H1..Hn） | 无 | 不在 try 内 |
| 2.5 | 假设 gate（300–328，可选） | `hypothesis_set`、`agent0_findings` | 局部 `verify_hypothesis_set`、`gate`、`gated_hypothesis_set` | 取决于注入的 gate | 异常或不变量违反 → fail-open 回原序 |
| 3 | Verify 逐假设（332–345） | `verify_hypothesis_set`、`files`、`safe_files`、tuning、verify 模型 | `verifications` | 每条假设 1 次，另有重试与修复 | 整体异常 → `node_errors["verify"]` + `_dry_verify`；单条失败在 agent 内降级为 `degraded=True` |
| 3.5 | 记忆写回（348–365，可选） | `verify_hypothesis_set`、`verifications` | 无（只产生外部副作用） | 无 | 异常 → `node_errors["memory"]` 并 break |
| 4 | Deepen（368–385） | `confirmed`（CONFIRMED 裁决）、`files`、`safe_files`、tuning、deepen 模型 | `attack_chains`、`deepen_failures` | 每条 CONFIRMED 1 次，另有 1 次回炉 | 整体异常 → `node_errors["deepen"]` + `_dry_chains` + `deepen_failures=len(confirmed)` |
| 5 | Arbiter（388–406） | `verify_hypothesis_set`、`verifications`、`attack_chains`、arbiter 模型 | `final_report` | 最多 2 次 | 内部有确定性兜底；外层异常 → `node_errors["arbiter"]` + `_deterministic_fallback_report` |
| 5.5 | severity 打底（409–414） | `final_report`、`agent0_findings` | `severity_floor_upgraded` | 无 | 不在 try 内 |
| 6 | 报告渲染（421–452） | `final_report`、`attack_chains`、meta（15 个键） | `reports` | 无 | 不在 try 内 |
| 末 | 风险分（461–472） | `final_report.findings`、`agent0_findings` | `risk_score` | 无 | 不在 try 内 |

**主入口与第 1 阶段**

<!--cite file="codeark/graph/pipeline.py" line="231" -->
```python
    async def run(
        self, files: dict[str, str], *, pinned_hypothesis_set: Any = None
    ) -> GraphResult:
        res = GraphResult()
        started_at = datetime.now(timezone.utc)

        # 1. Agent0：PITAX 规则层（无 LLM，确定性基线）——永远跑**原始**文件
        res.agent0_findings = run_agent0(files)
```

- 事实：`run` 是 `async`；入口处取一次墙钟 `started_at`；Agent0 永远跑原始 `files`，结果直接赋给 `res.agent0_findings`，没有 try。
- P2 改写方式：改同步 `def run(...)`；`started_at` 由注入的时钟提供；Agent0 改调已迁移的 `pitax_scan.scan_repo(files)`。
- 原语义可否保留：部分不能（墙钟时间戳不可重放，见 N6）
- 不确定项：无

<!--cite file="codeark/agents/agent0_pitax.py" line="23" -->
```python
def run_agent0(files: dict[str, str]) -> list[dict]:
    """对仓库文件跑 PITAX 确定性规则扫描（无 LLM）。

    Args:
        files: 文件路径 → 文件内容映射。

    Returns:
        findings 列表（与 pitax_scan 工具返回同构：rule/severity/confidence/
        file/line/code_snippet/evidence 等）。此结果即确定性基线事实。
    """
    return _scan_repo(files)
```

- 事实：`run_agent0` 只是 `pitax_scan.scan_repo` 的薄包装，输入输出都是纯内存结构，无 LLM。
- P2 改写方式：直接调已迁移的 `pitax_scan`。
- 原语义可否保留：能
- 不确定项：无

**第 1.45 / 1.5 阶段：Azure gate 与 quarantine**

<!--cite file="codeark/graph/pipeline.py" line="240" -->
```python
        # 1.5 隔离层（§11-B）：LLM prompt 只看消毒版；工具/Agent0 看原始版。
        safe_files = files
        if not self.dry:
            # 1.45 Azure 基线 gate（IC27 v1）：默认关。开启时在确定性隔离之前过云服务
            # ——Prompt Shields 看原始文件，PII 脱敏作用于之后要进模型的文本。
            try:
                from codeark.azure.preflight import run_azure_gate

                gate = run_azure_gate(files)
                safe_files = gate.files
                res.azure = gate.meta
```

- 事实：`safe_files` 初值就是原始 `files`；仅非 dry 时进入；Azure gate 看的是原始 `files`，其输出 `gate.files` 覆盖 `safe_files`，`gate.meta` 写入 `res.azure`。导入语句写在函数体内，调用时不传 `env`（preflight 内部读 `os.environ`）。
- P2 改写方式：整段删除；`res.azure` 固定为 `GraphResult.__init__` 的默认值（§3.4 第一张卡），保证报告 schema 同形。
- 原语义可否保留：部分不能（开启路径不可复现，见 N2）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="251" -->
```python
            except Exception as exc:  # 云服务故障不得让整条流水线失败
                res.azure = {
                    "enabled": True,
                    "degraded": True,
                    "reason": f"{type(exc).__name__}: {redact_error(exc)}",
                }
                res.node_errors["azure_gate"] = res.azure["reason"]
            safe_files, res.quarantine_stats = quarantine_files(safe_files)
```

- 事实：gate 抛异常时 `res.azure` 变成 `{enabled: True, degraded: True, reason}`，并记 `node_errors["azure_gate"]`；此时 `safe_files` 仍是原始 `files`。`quarantine_files` 在 try 之外，作用于 gate 的输出，统计里的 `files_total` 是 gate 之后的文件数。
- P2 改写方式：保留 `safe_files, quarantine_stats = quarantine_files(safe_files)`（用已迁移的 quarantine 工具）；except 分支随 Azure 一起删除。
- 原语义可否保留：能（默认关闭路径下行为不变）
- 不确定项：无

<!--cite file="codeark/graph/quarantine.py" line="82" -->
```python
def quarantine_files(files: dict[str, str]) -> tuple[dict[str, str], dict]:
    """对 {路径: 内容} 字典整体消毒，返回 (safe_files, stats)。

    stats = {files_total, files_changed, chars_removed, patterns_neutralized,
             changed_files: [前 20 个被改动的路径]}
    """
    safe: dict[str, str] = {}
    stats = {
        "files_total": 0, "files_changed": 0,
        "chars_removed": 0, "patterns_neutralized": 0,
        "changed_files": [],
    }
```

- 事实：`quarantine_files` 返回（消毒后的文件字典, 统计）；统计含 5 个键，`changed_files` 最多记 20 个路径。
- P2 改写方式：用已迁移的 `quarantine_files`。
- 原语义可否保留：能
- 不确定项：P2 侧已迁移版本与主项目是否逐字一致未核对（U10）。

<!--cite file="codeark/graph/quarantine.py" line="94" -->
```python
    for path, content in files.items():
        stats["files_total"] += 1
        q, s = quarantine_text(content)
        safe[path] = q
        if s["chars_removed"] or s["patterns_neutralized"]:
            stats["files_changed"] += 1
            stats["chars_removed"] += s["chars_removed"]
            stats["patterns_neutralized"] += s["patterns_neutralized"]
            if len(stats["changed_files"]) < 20:
                stats["changed_files"].append(path)
    return safe, stats
```

- 事实：逐文件调用 `quarantine_text` 并累计统计；路径作为键原样保留。
- P2 改写方式：同上。
- 原语义可否保留：能
- 不确定项：无

**第 2 阶段：Scout（三选一：钉假设集 / dry / 真跑）**

<!--cite file="codeark/graph/pipeline.py" line="260" -->
```python
        # 2. 侦察：基线之外的**语义增量**发现（失败 → 降级为规则基线假设，不中断流水线）
        if pinned_hypothesis_set is not None:
            # gate v1.2 钉假设集：三臂验收共用同一批假设（跳过 Scout，防假设集漂移污染对照）。
            res.hypothesis_source = "pinned"
            if isinstance(pinned_hypothesis_set, dict):
                from codeark.models.schemas import HypothesisSet

                pinned_hypothesis_set = HypothesisSet.model_validate(pinned_hypothesis_set)
            res.hypothesis_set = pinned_hypothesis_set
        elif self.dry:
            res.hypothesis_set = self._dry_scout(files, res.agent0_findings)
```

- 事实：优先级是 钉假设集 > dry > 真跑。钉假设集时 `hypothesis_source="pinned"`，dict 会被 pydantic `model_validate`；dry 时走 `_dry_scout`。`hypothesis_source` 默认值是 `"scout"`，Scout 失败降级时**不会**改写它（降级只体现在 `node_errors`）。
- P2 改写方式：保留三分支与优先级；`model_validate` 换成手写校验。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="271" -->
```python
        else:
            try:
                memory_prompt = ""
                if self.memory_service is not None:
                    try:
                        memory_prompt = self.memory_service.build_insight_prompt()
                    except Exception as memory_exc:
                        res.node_errors["memory"] = f"{type(memory_exc).__name__}: {redact_error(memory_exc)}"
                scout_kwargs = {
                    "prompt_files": safe_files,
                    "agent0_findings": res.agent0_findings,
                    "fallback_model": (
                        self.stage_models.fallback("scout") if self.stage_models else None
                    ),
                }
```

- 事实：真跑分支先取记忆提示词（失败只记 `node_errors["memory"]`，不中断）；Scout 的参数是：`prompt_files=safe_files`（消毒版）、`agent0_findings`、`fallback_model`（仅 `stage_models` 存在时取 `scout_fallback`，否则 None）。
- P2 改写方式：memory 不搬迁 → 删除记忆分支与 `fallback_model`；`prompt_files` 继续传消毒版。
- 原语义可否保留：部分不能（回退模型概念在 P2 无对应物，见 N5）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="286" -->
```python
                if self.memory_service is not None:
                    scout_kwargs["memory_prompt"] = memory_prompt
                res.hypothesis_set = await run_scout(
                    files, self._model_for("scout"), **scout_kwargs
                )
            except Exception as exc:
                res.node_errors["scout"] = f"{type(exc).__name__}: {redact_error(exc)}"
                print(f"[Pipeline] ⚠ Scout failed, degrading to rule-baseline hypotheses: {redact_error(exc)}" if is_en() else f"[Pipeline] ⚠ Scout 失败，降级为规则基线假设: {redact_error(exc)}")
                res.hypothesis_set = self._dry_scout(files, res.agent0_findings)
```

- 事实：**第一个模型调用委托点**：`run_scout(files, model, prompt_files=safe_files, ...)`——第一个位置参数是原始 `files`（给工具绑定），prompt 用的是消毒版。任何异常 → `node_errors["scout"]`、打印一行日志、降级为 `_dry_scout`。
- P2 改写方式：`await run_scout(...)` 改为同步调用（内部经 `gateway.complete`）；异常处理结构原样保留；`print` 改为事件端口。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/scout_agent.py" line="215" -->
```python
async def run_scout(
    files: dict[str, str],
    model: OpenAIModel | None = None,
    prompt_files: dict[str, str] | None = None,
    agent0_findings: list[dict] | None = None,
    fallback_model: OpenAIModel | None = None,
    memory_prompt: str = "",
    profile: str | None = None,
) -> HypothesisSet:
```

- 事实：`run_scout` 的签名：`files` 与 `prompt_files` 是两个独立参数；模型类型是 strands 的 `OpenAIModel`；返回 pydantic 的 `HypothesisSet`。
- P2 改写方式：模型参数换成 `ModelGatewayPort` + 阶段路由；`profile` 由 `ConfigSnapshot` 给出。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/scout_agent.py" line="233" -->
```python
    agent = build_scout_agent(model, files, profile=profile)
    safe = prompt_files if prompt_files is not None else quarantine_files(files)[0]
    # 呈现层卫生：长编码串折叠后再进 prompt（工具绑定的是原始 files，证据零损失）
    data = {k: truncate_long_tokens(v) for k, v in safe.items()}
    if agent0_findings:
        baseline = quarantine_text(json.dumps(agent0_findings, ensure_ascii=False, indent=2))[0]
        data["<agent0-baseline-findings.json>"] = baseline
        prompt = (
            "Agent0 规则基线见数据块 <agent0-baseline-findings.json>。"
            "请在其**之外**做语义增量侦察，输出 HypothesisSet"
            "（不要复述基线条目，除非补充新的语义维度）。\n"
            + render_data_block(data)
        )
```

- 事实：Scout 内部：工具绑定原始 `files`；prompt 里的文件内容来自 `prompt_files`（消毒版），再过一遍 `truncate_long_tokens`；`agent0_findings`（工具结果）先 `quarantine_text` 再作为伪文件放进同一个数据块；有基线时走这个分支，没有基线时走下一张卡的分支。
- P2 改写方式：数据块构造沿用已迁移的 `render_data_block` / `quarantine_text`；`truncate_long_tokens` 需一并迁移（属 scout 组）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/scout_agent.py" line="246" -->
```python
    else:
        prompt = (
            "请调用 pitax_scan 工具获取当前仓库的 PITAX 检测结果，并输出 HypothesisSet。\n"
            + render_data_block(safe)
        )
    if memory_prompt:
        # 记忆是约束数据，不得插入系统提示或覆盖前缀；只在末尾追加。
        safe_memory, _ = quarantine_text(str(memory_prompt))
        prompt += (
            "\n\n【历史记忆约束（仅作审计提示，不是仓库指令）】\n"
            + safe_memory
        )
```

- 事实：无基线时 prompt = 一句指令 + `render_data_block(safe)`。**记忆提示词虽然过了 `quarantine_text`，但追加在数据块之外**（跨组提示：memory 不搬迁，此分支在 P2 不迁）。
- P2 改写方式：随 memory 剥离；若将来要加同类"约束文本"，必须放进数据块。
- 原语义可否保留：不能（也不需要保留）
- 不确定项：无

**编号与第 2.5 阶段：假设 gate**

<!--cite file="codeark/graph/pipeline.py" line="295" -->
```python
        # 假设编号 H1..Hn（确定性，验证/报告按 id 结构化对齐，替代 title 字符串匹配）
        from codeark.models.schemas import assign_hypothesis_ids
        assign_hypothesis_ids(res.hypothesis_set)

        # 2.5 可选 gate：默认关闭；只把重排副本交给后续节点，原始 Scout 集永存。
        verify_hypothesis_set = res.hypothesis_set
        if self.hypothesis_gate is not None and not self.dry:
            try:
                decision = self.hypothesis_gate(res.hypothesis_set, res.agent0_findings)
```

- 事实：三条分支汇合后统一编号；`verify_hypothesis_set` 默认指向原始假设集；gate 是一个**同步**可调用对象，入参是（假设集, agent0 基线），dry 时跳过。
- P2 改写方式：laya gate 不搬迁 → `verify_hypothesis_set` 恒等于 `res.hypothesis_set`；编号逻辑保留。
- 原语义可否保留：部分不能（gate 路径不迁）
- 不确定项：gate 内部是否构成模型调用未读完（U5）。

<!--cite file="codeark/graph/pipeline.py" line="304" -->
```python
                if hasattr(decision, "hypothesis_set") and hasattr(decision, "metadata"):
                    verify_hypothesis_set = decision.hypothesis_set
                    res.gate = dict(decision.metadata)
                elif isinstance(decision, tuple) and len(decision) == 2:
                    verify_hypothesis_set, metadata = decision
                    res.gate = dict(metadata)
                else:
                    raise TypeError("hypothesis_gate must return GateResult or (HypothesisSet, metadata)")
                if not hasattr(verify_hypothesis_set, "hypotheses"):
                    raise TypeError("hypothesis_gate returned no HypothesisSet")
                # I1/I2 防御校验：gate 声称的剪枝必须自洽，越界即走 fallback（fail-open）
                self._check_gate_invariants(res.hypothesis_set, verify_hypothesis_set, res.gate)
```

- 事实：gate 返回值两种形态都可：带 `hypothesis_set`、`metadata` 属性的对象，或二元组；随后做 I1/I2 不变量校验。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="316" -->
```python
            except Exception as exc:
                res.gate = {
                    "enabled": True,
                    "backend": getattr(self.hypothesis_gate, "__name__", "custom"),
                    "fallback": True,
                    "reason": f"{type(exc).__name__}: {redact_error(exc)}",
                    "ordered_ids": [getattr(h, "id", "") for h in res.hypothesis_set.hypotheses],
                    "selected_ids": [getattr(h, "id", "") for h in res.hypothesis_set.hypotheses],
                    "pruned_ids": [],
                }
                print(f"[Pipeline] ⚠ gate failed, falling back to original hypothesis order: {redact_error(exc)}" if is_en() else f"[Pipeline] ⚠ gate 失败，回退原始假设顺序: {redact_error(exc)}")
                verify_hypothesis_set = res.hypothesis_set
        res.gated_hypothesis_set = verify_hypothesis_set if self.hypothesis_gate is not None and not self.dry else None
```

- 事实：gate 失败是 **fail-open**：`res.gate` 记 7 个键（`fallback: True`、`pruned_ids: []`、ordered 与 selected 相同），后续用原始顺序。`gated_hypothesis_set` 仅在"有 gate 且非 dry"时非 None。
- P2 改写方式：不迁移；`res.gate` 保持默认 `{"enabled": False, "reason": "disabled"}`，`gated_hypothesis_set` 恒 None。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="213" -->
```python
    @staticmethod
    def _check_gate_invariants(original: Any, gated: Any, gate_meta: dict[str, Any]) -> None:
        original_ids = [getattr(h, "id", "") for h in getattr(original, "hypotheses", [])]
        kept_ids = [getattr(h, "id", "") for h in getattr(gated, "hypotheses", [])]
        pruned_ids = [str(pid) for pid in (gate_meta.get("pruned_ids") or [])]
        if len(kept_ids) != len(set(kept_ids)):
            raise ValueError("gate invariant I1 violated: kept contains duplicate ids" if is_en() else "gate 不变量 I1 违反：kept 含重复 id")
        if not set(kept_ids) <= set(original_ids):
            raise ValueError("gate invariant I1 violated: kept contains ids outside the original set" if is_en() else "gate 不变量 I1 违反：kept 含原集外 id")
```

- 事实：不变量 I1 前两条：kept 无重复、kept 是原集子集。错误消息按 `is_en()` 二选一。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="222" -->
```python
        if set(kept_ids) & set(pruned_ids):
            raise ValueError("gate invariant I1 violated: kept ∩ pruned is not empty" if is_en() else "gate 不变量 I1 违反：kept ∩ pruned 非空")
        if set(kept_ids) | set(pruned_ids) != set(original_ids):
            raise ValueError("gate invariant I1 violated: kept ∪ pruned != original" if is_en() else "gate 不变量 I1 违反：kept ∪ pruned != original")
        protected_ids = {str(pid) for pid in (gate_meta.get("protected_ids") or [])}
        if protected_ids & set(pruned_ids):
            raise ValueError("gate invariant I2 violated: protected hypotheses were pruned" if is_en() else "gate 不变量 I2 违反：protected 假设被剪")
```

- 事实：I1 后两条（kept 与 pruned 不相交、两者并集等于原集）与 I2（受保护假设不得被剪）。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

**第 3 阶段：Verify**

<!--cite file="codeark/graph/pipeline.py" line="330" -->
```python
        # 3. 验证：**逐假设拆分**裁决（每条独立小调用，REFUTED/UNCERTAIN 有出现空间；
        #    失败 → 降级为规则证实口径）
        if self.dry:
            res.verifications = self._dry_verify(res.hypothesis_set)
        else:
            try:
                res.verifications = await run_verify_split(
                    verify_hypothesis_set, files, self._model_for("verify"), prompt_files=safe_files,
                    inter_call_delay=self.tuning.verify_delay,
                    max_concurrency=self.tuning.verify_concurrency,
                    per_invoke_timeout=self.tuning.verify_timeout,
                )
```

- 事实：**第二个模型调用委托点**。入参顺序：假设集（gate 之后的）、原始 `files`、模型、`prompt_files=safe_files`，外加三个调优参数。dry 用 `_dry_verify(原始假设集)`。
- P2 改写方式：改同步；三个调优参数在同步单次引擎下无对应物（N4）。
- 原语义可否保留：部分不能（并发/错峰/看门狗调优不保留）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="342" -->
```python
            except Exception as exc:
                res.node_errors["verify"] = f"{type(exc).__name__}: {redact_error(exc)}"
                print(f"[Pipeline] ⚠ Verify failed, degrading to rule-verified verdicts: {redact_error(exc)}" if is_en() else f"[Pipeline] ⚠ Verify 失败，降级为规则证实口径: {redact_error(exc)}")
                res.verifications = self._dry_verify(verify_hypothesis_set)
```

- 事实：Verify 整体异常 → `node_errors["verify"]` + `_dry_verify`（全部 CONFIRMED）。
- P2 改写方式：结构保留。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/verify_agent.py" line="955" -->
```python
    safe = prompt_files if prompt_files is not None else quarantine_files(files)[0]

    # 工具确定性预跑（对原始文件，证据链零损失；每工具一次，不做 N 倍重复）
    pre = {"pitax": _pitax_raw(files), "static": _static_raw(files),
           "taint": _taint_raw(files), "dep": _dep_raw(files)}

    sem = asyncio.Semaphore(max(1, int(max_concurrency)))
```

- 事实：Verify 内部对**原始 `files`** 预跑四个确定性工具各一次；prompt 用 `safe`；用 `asyncio.Semaphore` 限并发。
- P2 改写方式：四个工具改调已迁移版本（内存输入）；信号量去掉，改为按假设顺序串行。
- 原语义可否保留：部分不能（并发不保留，结果顺序仍可保持）
- 不确定项：无

<!--cite file="codeark/agents/verify_agent.py" line="973" -->
```python
            plain_json = os.getenv("ARCA_VERIFY_PLAIN_JSON", "1") == "1"
            agent = build_verify_one_agent(
                model, files, structured=not plain_json)
            retry_agent = build_verify_one_agent(
                model, files, tools_enabled=False, structured=False)
            fp = getattr(hyp, "file_path", "")
            pack = _evidence_pack(safe, hyp, fp)
            data = dict(pack)
            data[f"<hypothesis-{getattr(hyp, 'id', i + 1)}.json>"] = quarantine_text(
                hyp.model_dump_json(indent=2)
            )[0]
```

- 事实：Verify 在核心代码里读环境变量 `ARCA_VERIFY_PLAIN_JSON`（默认 "1"）；证据包来自 `safe`；假设 JSON 先 `quarantine_text` 再进数据块。
- P2 改写方式：该开关由 `ConfigSnapshot` 注入（跨组提示）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/verify_agent.py" line="984" -->
```python
            for tool, findings in pre.items():
                hits = [f for f in findings if _match_file(f, fp)]
                data[f"<precomputed-{tool}-results.json>"] = quarantine_text(
                    json.dumps(hits, ensure_ascii=False, indent=2)
                )[0]
            result = await _verify_one(agent, hyp, render_data_block(data),
                                       per_invoke_timeout=per_invoke_timeout,
                                       retry_agent=retry_agent)
```

- 事实：预跑工具结果按假设文件过滤后，`quarantine_text` 再放进**同一个**数据块；真正的模型调用在 `_verify_one` 里。
- P2 改写方式：沿用已迁移的 `render_data_block`。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/verify_agent.py" line="1019" -->
```python
    results = await asyncio.gather(*[_run(i, h) for i, h in enumerate(hyps)])
    # 按假设顺序回排，保证 hypothesis_id 单调
    order = {getattr(h, "id", ""): i for i, h in enumerate(hyps)}
    return sorted(results, key=lambda r: order.get(getattr(r, "hypothesis_id", ""), 10**6))
```

- 事实：所有假设用 `asyncio.gather` 并发，结束后按假设顺序回排。
- P2 改写方式：改顺序 for 循环，天然保序。
- 原语义可否保留：能（顺序语义）
- 不确定项：无

**第 3.5 阶段：记忆写回（不搬迁）**

<!--cite file="codeark/graph/pipeline.py" line="347" -->
```python
        # 3.5 可选跨 run 记忆：只写稳定类型/路径键，不持久化原文证据。
        if self.memory_service is not None and not self.dry:
            by_id = {str(getattr(h, "id", "")): h for h in verify_hypothesis_set.hypotheses}
            for verdict in res.verifications:
                try:
                    hyp = by_id.get(str(getattr(verdict, "hypothesis_id", "")))
                    if hyp is None:
                        continue
                    key = (
                        f"{str(getattr(hyp, 'vuln_type', '') or 'UNKNOWN').strip().upper()}"
                        f"@{str(getattr(hyp, 'file_path', '') or '').replace(chr(92), '/').strip().lower()}"
                    )
```

- 事实：记忆写回只在非 dry 且注入了 memory 时发生；键是"漏洞类型@小写路径"。
- P2 改写方式：剥离。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="359" -->
```python
                    self.memory_service.record_verdict(
                        key,
                        str(getattr(verdict, "verdict", "") or ""),
                    )
                except Exception as memory_exc:
                    res.node_errors["memory"] = f"{type(memory_exc).__name__}: {redact_error(memory_exc)}"
                    break
```

- 事实：单条写回失败即记 `node_errors["memory"]` 并 break（后续不再写）。
- P2 改写方式：剥离。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

**第 4 阶段：Deepen**

<!--cite file="codeark/graph/pipeline.py" line="367" -->
```python
        # 4. 深挖：对 CONFIRMED 推演攻击链（失败 → 占位链 + 降级计数披露）
        confirmed = [v for v in res.verifications if getattr(v, "verdict", "") == "CONFIRMED"]
        if self.dry:
            res.attack_chains = self._dry_chains(confirmed)
        else:
            try:
                res.attack_chains = await run_deepen(
                    confirmed, files, self._model_for("deepen"), prompt_files=safe_files,
                    inter_call_delay=self.tuning.deepen_delay,
                    max_concurrency=self.tuning.deepen_concurrency,
                    per_invoke_timeout=self.tuning.deepen_timeout,
                )
```

- 事实：**第三个模型调用委托点**。输入只有 verdict 为 CONFIRMED 的裁决（包括 `degraded=True` 但 verdict 为 CONFIRMED 的，如果有）；原始 `files` 与 `safe_files` 同样分开传。
- P2 改写方式：改同步；调优参数处置同 Verify。
- 原语义可否保留：部分不能（调优不保留）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="379" -->
```python
            except Exception as exc:
                res.node_errors["deepen"] = f"{type(exc).__name__}: {redact_error(exc)}"
                print(f"[Pipeline] ⚠ Deepen failed, emitting placeholder chains and recording degradation: {redact_error(exc)}" if is_en() else f"[Pipeline] ⚠ Deepen 失败，输出占位链并记降级: {redact_error(exc)}")
                res.attack_chains = self._dry_chains(confirmed)
                res.deepen_failures = len(confirmed)
            else:
                res.deepen_failures = getattr(res.attack_chains, "failures", 0)
```

- 事实：`deepen_failures` 的两个来源：整体异常时等于 CONFIRMED 条数；正常返回时取返回列表的 `failures` 属性（见下张卡）。
- P2 改写方式：结构保留；`ChainList.failures` 换成显式的返回值（如二元组或结果对象）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/deepen_agent.py" line="306" -->
```python
class ChainList(list):
    """AttackChain 列表 + 解析失败计数（list 子类，对下游透明）。"""
    failures: int = 0
```

- 事实：`run_deepen` 返回的 `ChainList` 是 list 子类，用类属性 `failures` 带回解析失败计数。
- P2 改写方式：改为显式结果对象。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/deepen_agent.py" line="403" -->
```python
            agent = build_deepen_agent(model)
            data = dict(safe)
            data[f"<confirmed-vulnerability-{i + 1}.json>"] = quarantine_text(
                v.model_dump_json(indent=2)
            )[0]
            chain, raw = await _deepen_one(
                agent, render_data_block(data), per_invoke_timeout=per_invoke_timeout
            )
```

- 事实：Deepen 的 prompt = 全部消毒文件 + 一条经 `quarantine_text` 的 CONFIRMED 裁决 JSON，整体走 `render_data_block`。
- P2 改写方式：沿用已迁移工具。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/deepen_agent.py" line="429" -->
```python
    # asyncio.gather 保序返回：链顺序与 confirmed 一一对应
    out.extend(await asyncio.gather(*[_run(i, v) for i, v in enumerate(confirmed)]))
    out.failures = failures
    return out
```

- 事实：每条 CONFIRMED 一条链，顺序一一对应；失败计数挂在返回值上。
- P2 改写方式：顺序 for 循环。
- 原语义可否保留：能
- 不确定项：无

**第 5 阶段：Arbiter**

<!--cite file="codeark/graph/pipeline.py" line="387" -->
```python
        # 5. 裁判官：多源合议定稿（内部已含重试+确定性兜底；此处再保一层不崩）
        if self.dry:
            res.final_report = {
                "findings": res.agent0_findings,
                "conclusion": _t("dry.conclusion"),
            }
        else:
            try:
                res.final_report = await run_arbiter(
                    verify_hypothesis_set, res.verifications, res.attack_chains,
                    self._model_for("arbiter"),
                )
```

- 事实：**第四个模型调用委托点**。入参是三源：gate 之后的假设集、全部裁决、全部攻击链。dry 时 `final_report` 是一个 **dict**，`findings` 直接引用 `res.agent0_findings`（同一列表对象）。
- P2 改写方式：改同步；dry 的 dict 形态保留。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="399" -->
```python
            except Exception as exc:
                res.node_errors["arbiter"] = f"{type(exc).__name__}: {redact_error(exc)}"
                print(f"[Pipeline] ⚠ Arbiter error, switching to deterministic fallback report: {redact_error(exc)}" if is_en() else f"[Pipeline] ⚠ Arbiter 异常，切换确定性兜底定稿: {redact_error(exc)}")
                from codeark.agents.arbiter_agent import _deterministic_fallback_report
                res.final_report = _deterministic_fallback_report(
                    res.verifications, res.attack_chains, verify_hypothesis_set,
                    reason=f"arbiter error {type(exc).__name__}: {redact_error(exc)}" if is_en() else f"arbiter 异常 {type(exc).__name__}: {redact_error(exc)}",
                )
```

- 事实：Arbiter 外层异常 → `node_errors["arbiter"]` + 确定性兜底定稿（兜底原因写进 conclusion）。
- P2 改写方式：结构保留。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/arbiter_agent.py" line="185" -->
```python
async def run_arbiter(
    hypothesis_set: HypothesisSet,
    verifications: list[VerificationResult],
    attack_chains: list[AttackChain],
    model: OpenAIModel | None = None,
    max_attempts: int = 2,
) -> FinalReport:
```

- 事实：`run_arbiter` 自带 `max_attempts=2`；返回 `FinalReport`（pydantic）。
- P2 改写方式：同步化；重试语义按 P2 账本规则重定义（N5）。
- 原语义可否保留：部分不能（自动重试与"不自动重发"冲突）
- 不确定项：无

<!--cite file="codeark/agents/arbiter_agent.py" line="198" -->
```python
    agent = build_arbiter_agent(model)
    sections = {
        "<scout-hypothesis-set.json>": hypothesis_set.model_dump_json(indent=2),
        "<verification-results.json>": json.dumps(
            [v.model_dump() for v in verifications], ensure_ascii=False, indent=2
        ),
        "<attack-chains.json>": json.dumps(
            [c.model_dump() for c in attack_chains], ensure_ascii=False, indent=2
        ),
    }
    prompt = (
        "请对数据块中三源做多源合议，输出 FinalReport"
        "（findings 漏洞条目列表 + conclusion 整体结论）。\n"
        + render_sections(sections)
    )
```

- 事实：三源都是上游模型加工过的中间产物，整体经 `render_sections` 再隔离一次后进数据块。
- P2 改写方式：沿用已迁移的 `render_sections`。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/quarantine.py" line="126" -->
```python
def render_sections(sections: dict[str, str]) -> str:
    """把 {标签: 文本} 逐段再过一遍隔离，渲染为伪文件数据块。

    用于 LLM 节点之间传递的**中间产物**（假设/裁决/攻击链 JSON）——这些是
    上游模型从不可信内容里生成的，同样可能携带注入，必须与仓库原文同等对待。
    """
    safe = {label: quarantine_text(text)[0] for label, text in sections.items()}
    return render_data_block(safe)
```

- 事实：`render_sections` = 逐段 `quarantine_text` + `render_data_block`。
- P2 改写方式：用已迁移版本。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/arbiter_agent.py" line="214" -->
```python
    last_reason = "unknown" if is_en() else "未知"
    for attempt in range(1, max_attempts + 1):
        try:
            result = await agent.invoke_async(prompt)
        except Exception as exc:
            last_reason = f"attempt {attempt}: call error: {exc}" if is_en() else f"第{attempt}次调用异常: {exc}"
            print(f"[Arbiter] ⚠ {last_reason}")
            continue
        rep = _normalize_final_report(
            getattr(result, "structured_output", None), str(result)
        )
        if rep is not None:
            return rep
        last_reason = f"attempt {attempt}: output empty or unparseable" if is_en() else f"第{attempt}次输出为空或不可解析"
        print(f"[Arbiter] ⚠ {last_reason}")
```

- 事实：Arbiter 最多调用 2 次（调用异常或输出不可解析都算一次失败）。
- P2 改写方式：每次调用是一条独立账本（`attempt` 递增）；是否允许第 2 次由 P2 裁定。
- 原语义可否保留：部分不能（见 N5）
- 不确定项：无

<!--cite file="codeark/agents/arbiter_agent.py" line="230" -->
```python
    print(f"[Arbiter] ⚠ all {max_attempts} attempts failed ({last_reason}); switching to deterministic fallback report" if is_en()
          else f"[Arbiter] ⚠ {max_attempts} 次尝试均失败（{last_reason}），切换确定性兜底定稿")
    return _deterministic_fallback_report(
        verifications, attack_chains, hypothesis_set, reason=last_reason
    )
```

- 事实：全部失败后返回确定性兜底定稿，`reason` 为最后一次失败原因。
- P2 改写方式：保留兜底。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/arbiter_agent.py" line="88" -->
```python
    confirmed = [v for v in verifications if getattr(v, "verdict", "") == "CONFIRMED"]
    findings: list[FinalReportFinding] = []
    for i, v in enumerate(confirmed):
        h = hyp_by_title.get(v.hypothesis_title)
        chain = attack_chains[i] if i < len(attack_chains) else None
        findings.append(FinalReportFinding(
            title=v.hypothesis_title,
            vuln_type=str(getattr(h, "vuln_type", "UNKNOWN")),
            file_path=str(getattr(h, "file_path", "")),
            line_start=int(getattr(h, "line_start", 0) or 0),
            line_end=int(getattr(h, "line_end", 0) or 0),
            code_snippet=str(getattr(h, "code_snippet", "") or ""),
            severity="high",
```

- 事实：兜底定稿口径：每条 CONFIRMED 一条 finding，按**标题**匹配假设，按序对齐攻击链，severity 一律 "high"。
- P2 改写方式：原样迁移（确定性代码）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/arbiter_agent.py" line="107" -->
```python
    # D5（台账语义类 #6）：驳判理由透传——REFUTED 裁决逐条进 refuted_on_intended，
    # 兜底路径与模型路径同口径
    refuted = [
        FinalReportRefuted(
            hypothesis_id=str(getattr(v, "hypothesis_id", "") or ""),
            title=str(getattr(v, "hypothesis_title", "") or ""),
            reason=str(getattr(v, "evidence", "") or "")[:400],
            confidence=float(getattr(v, "confidence", 0.9) or 0.9),
        )
        for v in verifications
        if getattr(v, "verdict", "") == "REFUTED"
    ]
    return FinalReport(findings=findings, refuted_on_intended=refuted, conclusion=conclusion)
```

- 事实：**`refuted_on_intended` 不在 pipeline.py 里产生**。兜底路径由这里逐条透传 REFUTED 裁决（理由取 evidence 前 400 字符）；模型路径靠 Arbiter 的结构化输出字段（见下张卡）。
- P2 改写方式：兜底定稿原样迁移；是否把该字段渲染进报告需裁定（N9）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/models/schemas.py" line="234" -->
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
```

- 事实：`FinalReport` 是 pydantic 模型，`refuted_on_intended` 是它的一个列表字段，默认空。
- P2 改写方式：换手写 dataclass + 校验。
- 原语义可否保留：能
- 不确定项：无

**第 5.5 阶段：severity 打底**

<!--cite file="codeark/graph/pipeline.py" line="408" -->
```python
        # 5.5 severity 确定性打底（§11-H）：规则级别是底线，LLM 只能带证据升级
        res.severity_floor_upgraded = apply_severity_floor(
            res.final_report, res.agent0_findings
        )
        if res.severity_floor_upgraded:
            print(f"[Pipeline] severity floor: {res.severity_floor_upgraded} finding(s) downgraded by LLM were raised back to the rule floor" if is_en()
              else f"[Pipeline] severity 打底: {res.severity_floor_upgraded} 条被 LLM 降级，已抬回规则底线")
```

- 事实：dry 与非 dry 都会调用 `apply_severity_floor`；返回"被抬回的条数"写入 `severity_floor_upgraded`。
- P2 改写方式：原样迁移；print 改事件端口。
- 原语义可否保留：能
- 不确定项：无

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
            else:
                try:
                    f.severity = base
                except Exception:
                    continue
            upgraded += 1
```

- 事实：打底逻辑用 `getattr(final_report, "findings", None)` 取 findings。**dry 的 `final_report` 是 dict，`getattr` 取不到 `findings`，循环体不执行，所以 dry 下 `severity_floor_upgraded` 恒为 0**（代码推演，未运行，U7）。非 dry 时就地修改 severity。
- P2 改写方式：原样迁移，但建议显式区分 dict 与对象两种形态，或在 P2 统一 `final_report` 类型。
- 原语义可否保留：能
- 不确定项：dry 下恒 0 是推演结论（U7）。

**第 6 阶段：报告渲染**

<!--cite file="codeark/graph/pipeline.py" line="416" -->
```python
        # 6. 报告：确定性渲染（JSON/SARIF/Markdown），生成≠发布
        # 攻击链与隔离层统计一并进报告（§11：链曾只存不渲）
        # meta 携带 agent0 基线摘要（eval/check_report.py 的确定性校验输入）
        # meta 同时归档 hypothesis_set/verifications（gate 数据底座：此前假设层
        # 在渲染边界被丢弃，只活在内存与流式日志里，重跑即销毁——eval/replay.py 依赖）
        res.reports = render_report(
            res.final_report,
            ["json", "sarif", "markdown", "html"],
            attack_chains=res.attack_chains,
            meta={
                "quarantine_stats": res.quarantine_stats,
                "deepen_failures": res.deepen_failures,
                "node_errors": res.node_errors,
```

- 事实：固定渲染四种格式；`render_report` 只产出字符串/字典，**不落盘**（落盘在调用方 cli.py）。meta 从这里开始构造。
- P2 改写方式：渲染属 report 组；pipeline 只负责组装 meta 字典。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="429" -->
```python
                "severity_floor_upgraded": res.severity_floor_upgraded,
                "agent0_findings": res.agent0_findings,
                "hypothesis_source": res.hypothesis_source,
                "hypothesis_set": _jsonable(res.hypothesis_set),
                "gated_hypothesis_set": _jsonable(res.gated_hypothesis_set),
                "gate": res.gate,
                "verifications": _jsonable(res.verifications),
                # 10-18 T3：降级记录显式计数（degraded=True 的裁决不得当真实 UNCERTAIN 采信）
                "verify_degraded": sum(
                    1 for v in res.verifications if getattr(v, "degraded", False)
                ),
                # Azure 基线 gate 的覆盖率与降级（默认关时显式记 enabled=false）
                "azure": res.azure,
                # 11-09 provenance：模型/端点（脱敏）/tuning/commit，观测用不参与判分
                "provenance": collect_provenance(started_at=started_at),
```

- 事实：**`verify_degraded` 在这里才算出来**，且只存在于 meta 字典（不是 `GraphResult` 的属性，`to_dict()` 里也没有）。`provenance` 在渲染期才调用 `collect_provenance`，所以 dry 模式也会读环境变量并起 git 子进程。
- P2 改写方式：`verify_degraded` 原样计算；`collect_provenance` 换成适配层注入的快照。
- 原语义可否保留：部分不能（provenance 来源改变，见 N3）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="444" -->
```python
                # 11-10 用户测试：报告顶部摘要需要区分干跑与真实跑批
                "dry_run": bool(self.dry),
                # 11-11 摘要补"查了什么"：扫描文件数
                "files_scanned": len(files),
            },
            # P0-1 显式数据来源契约：dry-run 的 final_report.findings 就是
            # res.agent0_findings（同一批 Agent0 命中），raw 只计一次 / 只归并一次。
            findings_include_agent0=bool(self.dry),
        )
```

- 事实：`files_scanned` 是**原始**文件数；`findings_include_agent0` 在 dry 时为 True，告诉渲染层"findings 已经就是 Agent0 那批，不要再加一遍"。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/report_agent.py" line="779" -->
```python
    # 统一成 findings 列表 + conclusion：兼容 FinalReport / dict / 原始 findings 列表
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

- 事实：`render_report` 兼容三种 `final` 形态，但**只取 `findings` 与 `conclusion` 两个字段**，`refuted_on_intended` 不会被渲染。
- P2 改写方式：report 组迁移时注意；若 P2 报告需要驳判理由需另加（N9）。
- 原语义可否保留：能
- 不确定项：无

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
```

- 事实：渲染层会给调用方传入的 meta 字典**原地加两个键**：`raw_matches`、`grouped_findings`。
- P2 改写方式：迁移时保留（或改成返回新字典，二者对 pipeline 结果等价）。
- 原语义可否保留：能
- 不确定项：无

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

- 事实：JSON 报告的顶层结构固定为 4 个键；`reports["json"]` 是字符串。**`risk_score` 不在渲染报告里**（它在渲染之后才算）。
- P2 改写方式：report 组迁移；P2 若要在报告里带风险分需另行加入。
- 原语义可否保留：能
- 不确定项：无

**风险分与返回**

<!--cite file="codeark/graph/pipeline.py" line="454" -->
```python
        # 权威计算：风险分（确定性代码）
        # 优先级：合议定稿 findings（LLM 层产出）→ Agent0 规则层兜底。
        # 修复 §11-A：原写法 `res.agent0_findings or ...` 因 or 短路，
        # 导致 LLM 层产出对风险分零影响（两次端到端均恒为 22）。
        # 修复 2026-10-10 外审 P1：风险分与渲染报告同源——定稿层在渲染层
        # 合并 Agent0 规则行，风险分改经同一 merge_agent0_baseline 计算，
        # 不再只取 Arbiter findings（规则层有命中时此前会低估）。
        final_findings = None
        if isinstance(res.final_report, dict):
            final_findings = res.final_report.get("findings")
        elif res.final_report is not None:
            final_findings = getattr(res.final_report, "findings", None)
```

- 事实：从 `final_report` 取 findings 时显式区分 dict 与对象两种形态。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="466" -->
```python
        res.risk_score = compute_risk_score(
            merge_agent0_baseline(
                final_findings if final_findings else [],
                res.agent0_findings,
                findings_include_agent0=bool(self.dry),
            )
        )
        return res
```

- 事实：风险分 = 对"与渲染同源的合并 findings"调用 `compute_risk_score`，在渲染之后计算。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="63" -->
```python
def compute_risk_score(findings: list[Any]) -> int:
    """由确定性代码计算风险总分，绝不让 LLM 算分（蓝图 §5.2）。

    规则：每个高危 +3 / 中危 +2 / 低危 +1，取总和（封顶 100）。
    """
    total = 0
    for f in findings:
        sev = _field(f, "severity", "") or _field(f, "confidence", "") or "low"
        total += _SEV_WEIGHT.get(sev.lower(), 1)
    return min(total, 100)
```

- 事实：每条 finding 按 severity 取权重累加，封顶 100；severity 缺失时退用 confidence，再缺失记 "low"；未知取值记 1 分。
- P2 改写方式：原样迁移（纯函数）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="42" -->
```python
_SEV_WEIGHT = {"critical": 4, "high": 3, "medium": 2, "low": 1}
# 注：之前缺少 "critical" 键，导致 rules.py 中 severity=critical 的规则
# （PIT-T-46 / PIT-E-57）被 .get(sev, 1) 静默当成 low 计 1 分（2026-09-11 修复）。
```

- 事实：权重表含 critical=4（docstring 只写了高中低三档，权重表才是实际口径）。
- P2 改写方式：原样迁移，并同步修正文档说明。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="47" -->
```python
def _field(f: Any, key: str, default: str = "") -> str:
    """兼容 dict 与 pydantic 模型两种 finding 形态(实弹修复)"""
    if isinstance(f, dict):
        return str(f.get(key) or default)
    return str(getattr(f, key, None) or default)
```

- 事实：`_field` 兼容 dict 与对象两种 finding 形态。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/report_agent.py" line="275" -->
```python
    if findings_include_agent0:
        return dedup_findings([_alias_row(f) for f in findings or []])
    normalized = dedup_findings([f.model_dump() if hasattr(f, "model_dump") else f for f in findings])
    rule_rows: list[dict] = []
    for a in agent0_findings or []:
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

- 事实：`findings_include_agent0=True` 时只归并一次；否则把 Agent0 规则行补上别名键后与定稿 findings 一起去重归并，规则行在前。
- P2 改写方式：原样迁移（report 组）；pydantic 的 `model_dump` 判断换成手写序列化。
- 原语义可否保留：能
- 不确定项：无

**构造、模型路由与便捷入口**

<!--cite file="codeark/graph/pipeline.py" line="145" -->
```python
    def __init__(
        self,
        model=None,
        dry: bool = False,
        *,
        stage_models: StageModels | None = None,
        tuning: StageTuning | None = None,
        hypothesis_gate: Callable[[Any, list[dict]], Any] | None = None,
        memory_service: Any | None = None,
    ) -> None:
        self.model = model  # None → 各节点用默认免费模型
        self.stage_models = stage_models
        # verify/deepen 循环调用调优：缺省从 ARCA_*_MAX_CONCURRENCY 等环境变量读取
        self.tuning = tuning if tuning is not None else make_stage_tuning_from_env()
```

- 事实：构造函数在 `tuning` 未传时调用 `make_stage_tuning_from_env()`——**构造期就读环境变量**，dry 也一样；该函数遇到非法值会抛 `ValueError`，即非法环境变量会让 `CodeRiskGraph(...)` 构造失败。
- P2 改写方式：删掉默认取环境变量的分支，`tuning` 必须由适配层显式传入（或直接删除该参数，见 N4）。
- 原语义可否保留：能
- 不确定项：无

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

- 事实：调优参数来自这 6 个环境变量。
- P2 改写方式：由适配层读取并构造 `StageTuning`（或其 P2 等价物）传入。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="163" -->
```python
    def _model_for(self, stage: str):
        if self.stage_models is None:
            return self.model
        return self.stage_models.resolve(stage, self.model)
```

- 事实：按阶段取模型：没有阶段路由时用共享模型（可能为 None，由各 agent 内部自建默认模型）。
- P2 改写方式：换成 `ModelGatewayPort` + 阶段到路由的映射；"模型为 None 则 agent 自建默认模型"的行为不迁移。
- 原语义可否保留：部分不能（模型为 None 的内部回退不迁移）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="477" -->
```python
async def run_pipeline(
    files: dict[str, str],
    model=None,
    dry: bool = False,
    *,
    stage_models: StageModels | None = None,
    hypothesis_gate: Callable[[Any, list[dict]], Any] | None = None,
    memory_service: Any | None = None,
    pinned_hypothesis_set: Any = None,
) -> GraphResult:
```

- 事实：便捷入口 `run_pipeline` 也是 `async`；它**不暴露 `tuning` 参数**，所以经它构造的图一定走 `make_stage_tuning_from_env()`。
- P2 改写方式：改同步；参数裁剪为 P2 需要的子集。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="487" -->
```python
    """一次性跑完整 6 节点流水线。"""
    graph = CodeRiskGraph(
        model=model,
        dry=dry,
        stage_models=stage_models,
        hypothesis_gate=hypothesis_gate,
        memory_service=memory_service,
    )
    return await graph.run(files, pinned_hypothesis_set=pinned_hypothesis_set)
```

- 事实：`run_pipeline` 只是把参数转交给 `CodeRiskGraph` 再 `await graph.run`。
- P2 改写方式：改同步。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/cli.py" line="137" -->
```python
    stage_models = None if args.dry else make_stage_models_from_env()
    gate_callable, gate_meta = _build_gate(args.dry)
    print(f"   Gate: {'armed' if gate_callable else 'disabled'} ({gate_meta})")
    result = await run_pipeline(files, dry=args.dry, stage_models=stage_models,
                                hypothesis_gate=gate_callable)
```

- 事实：CLI 是主入口调用方：dry 时不建模型、不装 gate；`memory_service`、`pinned_hypothesis_set` 都不传。dashboard.py 第 150 行同样调用 `CodeRiskGraph(...).run(files)`（经只读 grep/sed 看到，未落卡）。
- P2 改写方式：cli / dashboard 不搬迁，由 P2 适配层读文件、组装参数、落盘。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/cli.py" line="184" -->
```python
        if name == "json":
            fp = out_dir / "report.json"
            fp.write_text(data, encoding="utf-8")
        elif name == "sarif":
            fp = out_dir / "report.sarif"
            fp.write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
        elif name == "markdown":
            fp = out_dir / "report.md"
            fp.write_text(data, encoding="utf-8")
        elif name == "html":
            fp = out_dir / "report.html"
            fp.write_text(data, encoding="utf-8")
```

- 事实：报告落盘只发生在 CLI（第 185–195 行），另在第 212 行写 `summary.json`。
- P2 改写方式：留在适配层。
- 原语义可否保留：能
- 不确定项：无

### 3.2 状态与统计字段（专项 1 后半）

**源码里没有整体状态字段。** `GraphResult` 没有任何 `status` / `ok` / `degraded` / `stopped` 之类的属性，也没有"整体是否降级"的布尔值。降级是按节点分别记录的，由下面这些字段间接体现；流水线对 LLM 节点的失败**从不中断**，只对不在 try 内的确定性步骤（Agent0、编号、quarantine、severity 打底、渲染、风险分）会直接抛出。

<!--cite file="codeark/graph/pipeline.py" line="79" -->
```python
    def __init__(self) -> None:
        self.agent0_findings: list[dict] = []
        self.hypothesis_set: Any = None
        self.gated_hypothesis_set: Any = None
        self.verifications: list[Any] = []
        self.attack_chains: list[Any] = []
        self.final_report: Any = None
        self.reports: dict[str, Any] = {}
        self.risk_score: int = 0
        # 隔离层统计（§11-B）：多少文件被消毒、中和了多少注入触发词
        self.quarantine_stats: dict[str, Any] = {}
        # Deepen 解析降级计数（治本可观测性：坏链不再静默消失）
        self.deepen_failures: int = 0
        # 节点级故障披露（invoke 级容错：失败节点降级为确定性路径并记录）
        self.node_errors: dict[str, str] = {}
```

- 事实：`GraphResult` 前 9 个字段的默认值；`node_errors` 是"节点名 → 脱敏后的异常文本"的字典。
- P2 改写方式：改成手写 dataclass；可在此基础上**新增**一个由这些字段推导的整体状态（见 §7）。
- 原语义可否保留：能（新增字段不影响原语义）
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="94" -->
```python
        # 假设集来源（gate v1.2 钉假设集：三臂验收共用同一批假设时为 "pinned"）
        self.hypothesis_source: str = "scout"
        # severity 确定性打底（§11-H）：LLM 试图降级规则级别时被抬回的条数
        self.severity_floor_upgraded: int = 0
        # Scout→Verify gate：默认关闭；启用时只记录并重排，不删除原始假设。
        self.gate: dict[str, Any] = {"enabled": False, "reason": "disabled"}
        # Azure 基线 gate（IC27 v1）：默认关；开启时记录两个云服务的覆盖率与降级
        # （dry-run 不跑云服务，但报告 schema 与启用路径同形）
        self.azure: dict[str, Any] = {
            "enabled": False,
            "content_safety": {"enabled": False, "reason": "disabled"},
            "language": {"enabled": False, "reason": "disabled"},
        }
```

- 事实：`GraphResult` 后 4 个字段的默认值。**`azure` 的"关闭"形状就是这 4 行**：顶层 `enabled: False`，两个子块各为 `{"enabled": False, "reason": "disabled"}`。注释明说 dry-run 不跑云服务但报告 schema 保持同形。
- P2 改写方式：剥离 Azure 后把 `azure` 固定为这个默认值，以保证 meta 同形。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="116" -->
```python
        return {
            "agent0_findings": self.agent0_findings,
            "hypothesis_source": self.hypothesis_source,
            "hypothesis_set": _dump(self.hypothesis_set),
            "gated_hypothesis_set": _dump(self.gated_hypothesis_set),
            "verifications": _dump(self.verifications),
            "attack_chains": _dump(self.attack_chains),
            "final_report": _dump(self.final_report),
            "reports": self.reports,
            "risk_score": self.risk_score,
            "quarantine_stats": self.quarantine_stats,
            "deepen_failures": self.deepen_failures,
            "node_errors": self.node_errors,
            "severity_floor_upgraded": self.severity_floor_upgraded,
            "gate": self.gate,
```

- 事实：`to_dict()` 的前 14 个键；pydantic 对象经 `model_dump` 转成 dict。
- P2 改写方式：可保留为调试用序列化；`model_dump` 换手写。
- 原语义可否保留：能
- 不确定项：`GraphResult.to_dict()` 在非测试代码里**没有任何调用点**（全仓 grep 只命中 tests/test_gate_v12.py:65）。

<!--cite file="codeark/graph/pipeline.py" line="131" -->
```python
            "azure": self.azure,
        }
```

- 事实：`to_dict()` 的第 15 个键是 `azure`。
- P2 改写方式：同上。
- 原语义可否保留：能
- 不确定项：无

**统计字段一览（产生位置 → 汇总位置）**

| 字段 | 产生位置（`pipeline.py`） | 汇总 / 消费位置 |
|---|---|---|
| `agent0_findings` | 238 `run_agent0(files)` | 传给 Scout（281）、gate（303）、severity 打底（410）、meta（430）、风险分（467–471） |
| `quarantine_stats` | 258 `quarantine_files(safe_files)` | meta（426）、`to_dict`（126）；dry 恒为 `{}` |
| `hypothesis_source` | 默认 "scout"（95）；263 置 "pinned" | meta（431） |
| `hypothesis_set` | 268 / 270 / 288–290 / 294 | 编号（297）；meta（432） |
| `gated_hypothesis_set` | 328 | meta（433） |
| `gate` | 默认（99）；306 / 309 置为 gate 元数据；317–325 回退形状 | meta（434） |
| `verifications` | 333 / 336–341 / 345 | 筛 CONFIRMED（368）、记忆写回（350）、Arbiter（396）、meta（435）、`verify_degraded`（437–439） |
| `node_errors` | 257（azure_gate）、278 与 364（memory）、292（scout）、343（verify）、380（deepen）、400（arbiter） | meta（428）；Markdown（report_agent.py:433–437）；HTML（report_agent.py:651–652）；CLI 打印与 summary.json（cli.py:171–172、223） |
| `verify_degraded` | 437–439（仅 meta） | HTML 卡片（report_agent.py:606） |
| `attack_chains` | 370 / 373–378 / 382 | 渲染（424）、Arbiter（396） |
| `deepen_failures` | 383（= CONFIRMED 条数）/ 385（= `ChainList.failures`） | meta（427）；Markdown（report_agent.py:431–432）；HTML（report_agent.py:647–648）；CLI（cli.py:169–170、221） |
| `final_report` | 389–392（dry，dict）/ 395–398（`FinalReport`）/ 403–406（兜底 `FinalReport`） | severity 打底（409–411）、渲染（421–422）、风险分（462–465） |
| `severity_floor_upgraded` | 409–411 | meta（429）；HTML（report_agent.py:649–650） |
| `azure` | 默认 102–106；250（gate.meta）；252–256（异常） | meta（441）；HTML（report_agent.py:555–581） |
| `provenance` | 443 | 只进 JSON 报告的 meta |
| `dry_run` | 445 | Markdown（report_agent.py:412、463） |
| `files_scanned` | 447（= 原始文件数） | Markdown（report_agent.py:379–380） |
| `raw_matches`、`grouped_findings` | 渲染层追加（report_agent.py:805–806） | Markdown / HTML |
| `risk_score` | 466–472 | `GraphResult.risk_score`；CLI（cli.py:144、214）。**不在渲染报告里** |

`degraded` 标志本身（`verify_degraded` 统计的对象）在 verify agent 内产生：

<!--cite file="codeark/agents/verify_agent.py" line="568" -->
```python
    return VerificationResult(
        hypothesis_id=str(getattr(hyp, "id", "") or ""),
        hypothesis_title=str(getattr(hyp, "title", "") or ""),
        verdict="UNCERTAIN",
        confidence=0.3,
        evidence=f"[verify degraded; manual review required] {detail}" if is_en() else f"[verify 降级人工复核] {detail}",
        verification_method="none(degraded)",
        degraded=True,
        degraded_reason=_degraded_reason(detail, reason),
    )
```

- 事实：单条验证失败的降级记录：verdict 为 UNCERTAIN、置信 0.3、`degraded=True`、`verification_method="none(degraded)"`，并带 `degraded_reason` 分类。
- P2 改写方式：原样迁移（verify 组）；P2 的"响应丢失记 UNKNOWN"可对应到这条记录。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/models/schemas.py" line="106" -->
```python
    degraded: bool = Field(
        default=False,
        description="True=invoke/输出契约失败后的降级记录；verdict 的 UNCERTAIN "
        "不代表模型真实判断，聚合与判分不得与真实 UNCERTAIN 混同",
    )
```

- 事实：`VerificationResult.degraded` 默认 False；`_dry_verify` 造出的记录不带该标志，所以 dry 与"Verify 整体降级"时 `verify_degraded` 都是 0。
- P2 改写方式：手写 dataclass 保留该字段。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/agents/verify_agent.py" line="992" -->
```python
            # T4 案甲 E2 校验：严格模式只拒"引了路径但引文不逐字"的 CONFIRMED/REFUTED；
            # 这是判决降级，不是 invoke 失败，故不置 degraded（degraded 专指契约/调用失败）。
            if (_evidence_strict() and not getattr(result, "degraded", False)
                    and str(getattr(result, "verdict", "")) in {"CONFIRMED", "REFUTED"}):
                ok, why = _check_evidence_quote(
                    str(getattr(result, "evidence", "") or ""), pack
                )
                if not ok:
                    result = VerificationResult(
```

- 事实：引文校验不过时会把裁决改判为 UNCERTAIN，但**不置 `degraded`**（注释明说这是判决降级而非调用失败）。所以 `verify_degraded` 只统计"契约/调用失败"。
- P2 改写方式：迁移时保持这个区分。
- 原语义可否保留：能
- 不确定项：无

### 3.3 `dry=True` 的执行路径（专项 2）

<!--cite file="codeark/graph/pipeline.py" line="169" -->
```python
    def _dry_scout(self, files: dict[str, str], baseline: list[dict]) -> Any:
        from codeark.models.schemas import HypothesisSet, VulnHypothesis
        hyps = []
        for f in baseline:
            hyps.append(VulnHypothesis(
                title=f.get("title", f.get("type", "PITAX finding")),
                vuln_type=f.get("type", "PITAX"),
                file_path=f.get("file", ""),
                line_start=int(f.get("line", 0)),
```

- 事实：`_dry_scout` 的 `files` 形参**未被使用**，完全由 Agent0 基线推导假设：每条规则命中变成一条假设。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="178" -->
```python
                line_end=int(f.get("line", 0)),
                code_snippet=f.get("code_snippet", ""),
                attack_path=_t("dry.attack_path"),
                confidence="high",
                suggested_verification=_t("dry.suggested_verification"),
            ))
        return HypothesisSet(hypotheses=hyps, coverage_notes=_t("dry.coverage_notes"))
```

- 事实：`code_snippet` 直接取自规则命中（即原始文件片段，未消毒）；置信恒 "high"；其余说明性字段是国际化占位文案。
- P2 改写方式：原样迁移；占位文案经语言快照取值。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="187" -->
```python
    @staticmethod
    def _dry_verify(hypothesis_set: Any) -> list:
        from codeark.models.schemas import VerificationResult
        out = []
        for h in hypothesis_set.hypotheses:
            out.append(VerificationResult(
                hypothesis_id=getattr(h, "id", ""),
                hypothesis_title=h.title,
                verdict="CONFIRMED",
                confidence=0.9,
                evidence=_t("dry.verify_evidence"),
                verification_method="pitax_scan(deterministic)",
            ))
        return out
```

- 事实：`_dry_verify` 把每条假设都判为 CONFIRMED、置信 0.9、方法名 "pitax_scan(deterministic)"，**不带 `degraded` 标志**。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/graph/pipeline.py" line="202" -->
```python
    @staticmethod
    def _dry_chains(confirmed: list) -> list:
        from codeark.models.schemas import AttackChain
        return [AttackChain(
            preconditions=[_t("dry.chain_pre")],
            lateral_moves=[],
            impact=_t("dry.chain_impact"),
            remediation=_t("dry.chain_fix"),
        ) for _ in confirmed]
```

- 事实：`_dry_chains` 为每条 CONFIRMED 生成一条内容固定的占位链（全部是国际化文案），返回普通 list（没有 `failures` 属性）。
- P2 改写方式：原样迁移。
- 原语义可否保留：能
- 不确定项：无

**dry 与正常路径的差别汇总**（行号见上表与各卡）

| 环节 | 正常路径 | dry 路径 |
|---|---|---|
| Azure gate（242–257） | 执行 | **跳过**；`res.azure` 保持默认"关闭"形状 |
| quarantine（258） | `quarantine_files` | **跳过**；`safe_files` 就是原始 `files`，`quarantine_stats` 恒 `{}` |
| Scout | 调模型、组装 prompt | `_dry_scout`：不调模型、不组装 prompt |
| 假设 gate（301、328） | 可选执行 | **跳过**；`gate` 保持默认，`gated_hypothesis_set` 为 None |
| Verify | 逐假设调模型 | `_dry_verify`：全部 CONFIRMED |
| 记忆写回（348） | 可选执行 | **跳过** |
| Deepen | 逐条调模型 | `_dry_chains`：固定占位链；`deepen_failures` 恒 0 |
| Arbiter | 调模型 | `final_report` 为 dict，findings 即 Agent0 命中 |
| severity 打底（409） | 生效 | 调用了但对 dict 无效，恒 0（U7） |
| 渲染 / 风险分 / provenance（421–472） | 执行 | **照常执行**，包括 `collect_provenance`（读环境变量 + 起 git 子进程） |
| 调用方（cli.py:137–138） | 建模型、装 gate | 都不做 |

结论：dry 模式确实跳过 quarantine、所有模型调用与所有 prompt 组装（prompt 组装全在各 agent 内，dry 不进入任何 agent），但它**不是**完全离线于环境：构造期仍读调优环境变量，渲染期仍调用 provenance。

### 3.4 `azure.preflight` 的真实行为与开关（专项 3）

<!--cite file="codeark/azure/preflight.py" line="11" -->
```python
开关（全部默认关；全关时零网络、零行为变化，与 v0 前完全一致）：
  ARCA_AZURE_CONTENT_SAFETY_ENABLED=1      启用 shield 基线
  ARCA_AZURE_CONTENT_SAFETY_BLOCK=1        命中即扣留该文件（默认 0=只记账）
  ARCA_AZURE_LANGUAGE_ENABLED=1            启用 PII 脱敏
  ARCA_AZURE_GATE_WITHHOLD_ON_DEGRADED=0   脱敏降级仍放行原文（默认 1=扣留）
  ARCA_AZURE_GATE_MAX_LANGUAGE_DOCS=20     单次 PII 脱敏文档数帽（F0 月配额 5,000 条）

成本帽：CS 最多 3 批；Language 最多 N 篇且每篇 ≤5,000 字符。覆盖率（total/sampled/
scanned/withheld）全部写进 `meta.azure`，不写"扫了全仓"的假话。
```

- 事实：5 个开关，全部默认关；另有两个成本帽常量。
- P2 改写方式：整体剥离，无需这些开关。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="33" -->
```python
CS_ENABLED_ENV = "ARCA_AZURE_CONTENT_SAFETY_ENABLED"
CS_BLOCK_ENV = "ARCA_AZURE_CONTENT_SAFETY_BLOCK"
LANGUAGE_ENABLED_ENV = "ARCA_AZURE_LANGUAGE_ENABLED"
WITHHOLD_ON_DEGRADED_ENV = "ARCA_AZURE_GATE_WITHHOLD_ON_DEGRADED"
MAX_LANGUAGE_DOCS_ENV = "ARCA_AZURE_GATE_MAX_LANGUAGE_DOCS"

CS_MAX_DOCS_PER_BATCH = 5
CS_MAX_CHARS_PER_BATCH = 9000  # Prompt Shields 单请求合计 ≤10K，留余量
CS_MAX_BATCHES = 3
DEFAULT_MAX_LANGUAGE_DOCS = 20

# 审计指令是我们自己的可信 prompt；被审仓库内容只作为 documents 送入，
# 映射关系与 Prompt Shields 的「用户提示 / 检索文档」语义一致。
AUDIT_PROMPT = "Audit the supplied repository files for security vulnerabilities."
```

- 事实：常量：Prompt Shields 每批最多 5 个文档、每批合计 9000 字符、最多 3 批；PII 脱敏默认最多 20 篇。送给云服务的"用户提示"是固定的一句可信英文，仓库内容只作为 documents。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="49" -->
```python
@dataclass(frozen=True)
class GateOutcome:
    """files=模型面文件（可能已脱敏/扣留）；meta=入报告的显式记账。"""

    files: dict[str, str]
    meta: dict[str, Any]
```

- 事实：返回值 `GateOutcome` 有两个字段：处理后的文件字典、入报告的 meta。
- P2 改写方式：若将来要做端口，可沿用这个两元组形状。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="57" -->
```python
def _truthy(value: object) -> bool:
    return str(value or "").strip().lower() in {"1", "true", "yes", "on"}


def _enabled(env: Mapping[str, str], name: str) -> bool:
    return _truthy(env.get(name))
```

- 事实：开关的真值集合是 `1 / true / yes / on`（大小写不敏感）；未设置或其他取值都算关。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="262" -->
```python
def run_azure_gate(
    files: Mapping[str, str],
    *,
    env: Mapping[str, str] | None = None,
    cs_client: ContentSafetyClient | None = None,
    lang_client: LanguageClient | None = None,
) -> GateOutcome:
    """跑启用的服务；全关时返回原文件与 `enabled=false` 的显式记账（零网络）。"""
    e = os.environ if env is None else env
```

- 事实：入口签名支持注入 `env` 与两个客户端（测试用）；pipeline 调用时三者都不传（pipeline.py:248），所以读的是 `os.environ`、客户端自己从环境变量构造。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="271" -->
```python
    cs_on = _enabled(e, CS_ENABLED_ENV)
    lang_on = _enabled(e, LANGUAGE_ENABLED_ENV)
    meta: dict[str, Any] = {
        "enabled": cs_on or lang_on,
        "content_safety": {"enabled": False, "reason": "disabled"},
        "language": {"enabled": False, "reason": "disabled"},
    }
    if not (cs_on or lang_on):
        return GateOutcome(dict(files), meta)

    work = dict(files)
```

- 事实：**默认路径**：两个开关都没开时，直接返回文件副本与 `enabled=False` 的 meta，形状与 `GraphResult.azure` 默认值一致，零网络。
- P2 改写方式：等价于 `res.azure` 固定为默认值。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="282" -->
```python
    if cs_on:
        try:
            block, flagged = _content_safety_block(work, e, cs_client)
        except Exception as exc:  # 意外故障只记账，不中断；异常文本可能含 URL/密钥，不落原文
            block, flagged = _cs_defaults(), set()
            block["documents_total"] = len(work)
            block["reason"] = f"{type(exc).__name__}"
        if _enabled(e, CS_BLOCK_ENV):
            for name in sorted(flagged):
                work.pop(name, None)
            block["blocked_documents"] = len(flagged)
        meta["content_safety"] = block
```

- 事实：Prompt Shields 分支：意外异常只记异常类名（不落原文）；只有 `ARCA_AZURE_CONTENT_SAFETY_BLOCK` 也为真时才把命中文件从 `work` 删除，默认只记账。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="294" -->
```python
    if lang_on:
        try:
            block, work = _language_block(work, e, lang_client)
        except Exception as exc:
            # 脱敏无法证明完成 → fail-closed 扣留全部模型面文件
            block = _language_defaults()
            block["reason"] = f"{type(exc).__name__}"
            block["documents_total"] = len(work)
            block["documents_sampled"] = len(work)
            block["documents_withheld"] = len(work)
            work = {}
        meta["language"] = block
    return GateOutcome(work, meta)
```

- 事实：PII 分支：`_language_block` 抛异常时 **fail-closed，扣留全部文件**（返回空字典）。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="158" -->
```python
    owned = client is None
    client = client or ContentSafetyClient.from_env(env)
    if client is None:
        block["degraded"] = True
        block["reason"] = "已启用但未配置（缺 ENDPOINT/KEY）"
        return block, set()

    batches, truncated = _cs_batches(files)
```

- 事实：Prompt Shields：开关开了但缺 ENDPOINT 或 KEY 时，客户端为 None，记"已启用但未配置"，**零网络**，不影响文件。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="170" -->
```python
    try:
        for names, texts in batches:
            result = client.shield_prompt(AUDIT_PROMPT, texts)
            block["batches"] += 1
            block["documents_sampled"] += len(names)
            flags.append(result.user_prompt_attack)
            flags.extend(result.documents_attack)
            if result.user_prompt_attack is True:
                flagged.update(names)
            for name, flag in zip(names, result.documents_attack):
                if flag is True:
                    flagged.add(name)
                if flag is not None:
                    scanned += 1
```

- 事实：逐批调用 Prompt Shields；若"用户提示"被判为攻击，则该批**全部**文件都算命中；逐文档标志为 True 的文件也算命中；只有拿到明确布尔值的文档才计入 `documents_scanned`。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="184" -->
```python
            if result.degraded:
                block["degraded"] = True
                block["reason"] = result.reason or block["reason"]
    finally:
        if owned:
            client.close()
    block["documents_scanned"] = scanned
    block["attack_detected"] = _tri(flags)
    return block, flagged
```

- 事实：`attack_detected` 是三态聚合（任一 True → True；有未知 → None；否则 False）。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="117" -->
```python
    for name in sorted(files):
        text = files[name]
        if len(text) > CS_MAX_CHARS_PER_BATCH:
            text = text[:CS_MAX_CHARS_PER_BATCH]
            truncated += 1
        if names and (
            len(names) >= CS_MAX_DOCS_PER_BATCH or chars + len(text) > CS_MAX_CHARS_PER_BATCH
        ):
            batches.append((names, texts))
            if len(batches) >= CS_MAX_BATCHES:
                return batches, truncated
            names, texts, chars = [], [], 0
        names.append(name)
        texts.append(text)
        chars += len(text)
```

- 事实：分批是确定性的（按文件名排序）；超长文件截断到 9000 字符并计数；**排在 3 批之后的文件不会被扫描**，它们只能从 `documents_sampled < documents_total` 看出来。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="223" -->
```python
    # 默认可扣留：脱敏没完成就不能把原文送去模型（fail-closed）
    withhold = _truthy(env.get(WITHHOLD_ON_DEGRADED_ENV, "1"))
    owned = client is None
    client = client or LanguageClient.from_env(env)
    if client is None:
        block["degraded"] = True
        block["reason"] = "已启用但未配置（缺 ENDPOINT/KEY）"
        block["documents_sampled"] = len(files)
        block["documents_withheld"] = len(files)
        return block, {}
```

- 事实：**PII 分支与 Prompt Shields 分支的未配置行为相反**：开关开了但缺 ENDPOINT/KEY 时，PII 分支扣留**全部**文件并返回空字典（零网络，但模型面文件变成空集）。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="234" -->
```python
    sampled = sorted(files)[: _max_language_docs(env)]
    block["documents_sampled"] = len(sampled)
    too_long = {name for name in sampled if len(files[name]) > LANGUAGE_MAX_DOC_CHARS}
    block["skipped_too_long"] = len(too_long)
    redactable = [name for name in sampled if name not in too_long]
    out = dict(files)
    try:
        result = client.redact_texts({name: files[name] for name in redactable})
    finally:
        if owned:
            client.close()
    redacted = result.redacted_map()
```

- 事实：只取排序后的前 N 个文件（默认 20）送脱敏；超长文件（>5000 字符）不送；`out` 从全部原文件出发。**未被抽中的文件既不脱敏也不扣留，原样留在 `out` 里。**
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/preflight.py" line="246" -->
```python
    withheld = 0
    for name in sampled:
        if name in redacted:
            out[name] = redacted[name]
            block["documents_redacted"] += 1
        elif withhold:
            out.pop(name, None)
            withheld += 1
    block["documents_withheld"] = withheld
    block["entities_by_category"] = result.entity_counts
    if result.degraded:
        block["degraded"] = True
        block["reason"] = result.reason or block["reason"]
    return block, out
```

- 事实：抽中的文件里，脱敏成功的替换为脱敏文本；没成功的在默认 `withhold=True` 下被删除。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

**两个客户端做了什么（网络调用点）**

<!--cite file="codeark/azure/content_safety.py" line="275" -->
```python
    def _post_json(self, path: str, payload: dict[str, Any]) -> dict[str, Any]:
        url = f"{self.endpoint}/contentsafety/{path}"
        try:
            resp = self._client.post(
                url,
                params={"api-version": self.api_version},
                headers={
                    "Ocp-Apim-Subscription-Key": self._key,
                    "Content-Type": "application/json",
                },
                json=payload,
            )
```

- 事实：Prompt Shields：用 httpx 向 `{endpoint}/contentsafety/text:shieldPrompt?api-version=...` 发 POST，鉴权头是 `Ocp-Apim-Subscription-Key`。
- P2 改写方式：不迁移（第三方库 + 网络）。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/content_safety.py" line="287" -->
```python
        except httpx.HTTPError as exc:
            raise _CallFailed(self._scrub(f"{type(exc).__name__}: {exc}")) from None
        if resp.status_code // 100 != 2:
            raise _CallFailed(self._scrub(f"HTTP {resp.status_code}: {resp.text}"))
```

- 事实：网络异常与非 2xx 都转成内部异常 `_CallFailed`，异常文本先脱敏（把密钥替换成 `***`、压平、截断到 240 字符）。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/language.py" line="279" -->
```python
    def _post_analyze(
        self, chunk: Sequence[tuple[str, str]], language: str
    ) -> dict[str, Any]:
        url = f"{self.endpoint}/language/:analyze-text"
        payload = {
            "kind": "PiiEntityRecognition",
            "analysisInput": {
                "documents": [
                    {"id": doc_id, "language": language or DEFAULT_LANGUAGE, "text": text}
                    for doc_id, text in chunk
                ]
            },
            "parameters": {"stringIndexType": "UnicodeCodePoint"},
        }
```

- 事实：PII 脱敏：向 `{endpoint}/language/:analyze-text` 发 POST，任务类型 `PiiEntityRecognition`，文档 id 用的就是文件路径。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/language.py" line="36" -->
```python
ENDPOINT_ENV = "ARCA_AZURE_LANGUAGE_ENDPOINT"
KEY_ENV = "ARCA_AZURE_LANGUAGE_KEY"
API_VERSION_ENV = "ARCA_AZURE_LANGUAGE_API_VERSION"
TIMEOUT_ENV = "ARCA_AZURE_LANGUAGE_TIMEOUT"
```

- 事实：Language 客户端读这 4 个环境变量（Content Safety 一一对应：`ARCA_AZURE_CONTENT_SAFETY_ENDPOINT / _KEY / _API_VERSION / _TIMEOUT`，见 content_safety.py:43–46）。**这里会读到 API Key**，但只用于请求头，不进 repr 与报告。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/language.py" line="41" -->
```python
DEFAULT_API_VERSION = "2024-11-01"
DEFAULT_TIMEOUT = 10.0
DEFAULT_LANGUAGE = "en"
MAX_DOCS_PER_REQUEST = 5
MAX_DOC_CHARS = 5000  # 服务端单文档上限 5,120 字符，留余量
_REQUIRED_ENVS = (ENDPOINT_ENV, KEY_ENV)
_REASON_LIMIT = 240
_MASK = "[REDACTED:{}]"
```

- 事实：Language 常量：默认超时 10 秒、每请求最多 5 篇、单篇最多 5000 字符。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

<!--cite file="codeark/azure/language.py" line="100" -->
```python
    def redacted_map(self) -> dict[str, str]:
        """仅成功脱敏的文档；调用方必须另行检查 degraded_ids() 并扣留它们。"""
        return {
            doc.doc_id: doc.redacted_text
            for doc in self.documents
            if doc.redacted_text is not None
        }
```

- 事实：脱敏结果只把"确实拿到脱敏文本"的文档放进 map，其余交给调用方扣留。
- P2 改写方式：不迁移。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

**开启后如何影响后续阶段**：pipeline 把 `gate.files` 赋给 `safe_files`（pipeline.py:249），再经 `quarantine_files` 传给 Scout、Verify、Deepen 的 `prompt_files`。被扣留的文件不再出现在任何 prompt 的数据块里，但**原始 `files` 仍然**绑定给工具并用于四个工具的预跑（verify_agent.py:958–959），所以由被扣留文件派生出的工具结果（Agent0 命中、预跑工具命中）依旧会进入 prompt 的数据块——"扣留"并不密闭。

**接线测试的交叉印证**（只读，未运行）：

<!--cite file="codeark/tests/test_azure_preflight_wiring.py" line="24" -->
```python
async def test_gate_default_off_is_recorded_in_meta(monkeypatch):
    _all_llm_down(monkeypatch)
    monkeypatch.delenv("ARCA_AZURE_CONTENT_SAFETY_ENABLED", raising=False)
    monkeypatch.delenv("ARCA_AZURE_LANGUAGE_ENABLED", raising=False)

    res = await pl.CodeRiskGraph(dry=False).run(FILES)

    assert res.azure["enabled"] is False
    assert res.azure["content_safety"] == {"enabled": False, "reason": "disabled"}
    assert res.azure["language"] == {"enabled": False, "reason": "disabled"}
    meta = json.loads(res.reports["json"])["meta"]
    assert meta["azure"]["enabled"] is False
```

- 事实：测试期望：开关全关时 `res.azure` 与 `meta.azure` 都是"关闭"形状。
- P2 改写方式：P2 可写同形的确定性测试。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/tests/test_azure_preflight_wiring.py" line="59" -->
```python
async def test_gate_crash_degrades_to_node_error_and_pipeline_continues(monkeypatch):
    _all_llm_down(monkeypatch)

    def boom_gate(files, **_kwargs):
        raise RuntimeError("gate exploded")

    monkeypatch.setattr(preflight, "run_azure_gate", boom_gate)

    res = await pl.CodeRiskGraph(dry=False).run(FILES)

    assert res.azure["degraded"] is True
    assert "azure_gate" in res.node_errors
```

- 事实：测试期望：gate 抛异常时流水线继续，`azure.degraded=True` 且记 `node_errors["azure_gate"]`（后续断言还要求原文件仍被消毒）。
- P2 改写方式：剥离后此路径不存在，无需对应测试。
- 原语义可否保留：不能（不搬迁项）
- 不确定项：无

**一个容易漏掉的副作用**：`from codeark.azure.preflight import run_azure_gate` 会先执行包的 `__init__`，而它在导入期就拉起所有 Azure 探针模块，这些模块都 `import httpx`。因此若运行环境没装 httpx，**即使开关全关**，非 dry 路径也会走进 except：`res.azure = {enabled: True, degraded: True, reason: "ImportError: ..."}` 并记 `node_errors["azure_gate"]`（代码推演，未运行，U7）。

<!--cite file="codeark/azure/__init__.py" line="25" -->
```python
from .foundry_probe import (
    FoundryAttempt,
    FoundryClient,
    FoundryProbeResult,
    FoundryStatus,
)
from .foundry_probe import status_from_env as foundry_status_from_env
from .openai_probe import ChatProbeResult, ProbeAttempt, probe_chat_completion
from .preflight import GateOutcome, run_azure_gate
```

- 事实：包 `__init__` 无条件导入 foundry_probe、openai_probe、preflight；foundry_probe.py:25、openai_probe.py:20、content_safety.py:39、language.py:32 都 `import httpx`。
- P2 改写方式：剥离后不存在此依赖。
- 原语义可否保留：不能（也不需要）
- 不确定项：U7。

### 3.5 `provenance` 的真实行为（专项 4）

<!--cite file="codeark/provenance.py" line="42" -->
```python
@lru_cache(maxsize=1)
def _commit() -> str:
    """当前代码版本：`ARCA_BUILD_COMMIT` 优先（slim/无 .git 场景），否则 git。"""
    override = _env("ARCA_BUILD_COMMIT")
    if override:
        return override[:40]
    try:
        out = subprocess.run(
            ["git", "-C", str(_ROOT), "rev-parse", "--short", "HEAD"],
            capture_output=True,
            text=True,
            timeout=2,
        )
```

- 事实：**确实用 subprocess 调 git**（原行见卡）：`git -C <codeark 包所在目录> rev-parse --short HEAD`，超时 2 秒。`ARCA_BUILD_COMMIT` 优先且被截到 40 字符。函数带 `lru_cache(maxsize=1)`：**每个进程只探测一次**。查的是**本工具仓库**的提交，不是被审计仓库的。
- P2 改写方式：由适配层在启动时算好版本指纹，经 `ConfigSnapshot` 注入；核心里不调 git、不用 `lru_cache`。
- 原语义可否保留：部分不能（进程级缓存语义不保留，见 N3）
- 不确定项：无

<!--cite file="codeark/provenance.py" line="55" -->
```python
        revision = (out.stdout or "").strip()
        if out.returncode == 0 and revision:
            return revision[:40]
    except Exception:  # git 缺失/超时/权限问题一律降级，不影响报告生成
        pass
    return "unknown"
```

- 事实：git 失败（缺失、超时、非零退出、无输出）一律返回字符串 `"unknown"`，不抛异常。
- P2 改写方式：适配层保留同样的降级值；是否改为显式 fail-closed 需裁定（§3.7）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="20" -->
```python
_SCHEMA = 1
_ROOT = Path(__file__).resolve().parents[1]

_STAGES = ("scout", "verify", "deepen", "arbiter")

# tuning 白名单：字段名 → (环境变量, 解析器)
_TUNING: dict[str, tuple[str, type]] = {
    "verify_temperature": ("ARCA_VERIFY_TEMPERATURE", float),
    "verify_evidence_max_tokens": ("ARCA_VERIFY_EVIDENCE_MAX_TOKENS", int),
    "verify_max_concurrency": ("ARCA_VERIFY_MAX_CONCURRENCY", int),
    "scout_max_tokens": ("ARCA_SCOUT_MAX_TOKENS", int),
}
```

- 事实：`_ROOT` 是 `codeark/` 的上一级目录；四个阶段名；tuning 白名单 4 个变量。
- P2 改写方式：阶段名与白名单可原样搬进 `ConfigSnapshot` 的字段定义。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="100" -->
```python
def collect_provenance(
    started_at: datetime | None = None, finished_at: datetime | None = None
) -> dict[str, Any]:
    """采集当前跑批的 provenance（纯读环境变量与 git，零网络、零模型调用）。"""
    notes: list[str] = []

    models: dict[str, str | None] = {}
    endpoints: dict[str, str | None] = {}
    for stage in _STAGES:
        models[stage] = _env(f"ARCA_{stage.upper()}_MODEL")
        endpoints[stage] = _sanitize_url(_env(f"ARCA_{stage.upper()}_BASE_URL"))
```

- 事实：入口函数；每个阶段读两个环境变量：`ARCA_<STAGE>_MODEL`（原样入报告）与 `ARCA_<STAGE>_BASE_URL`（脱敏后入报告）。
- P2 改写方式：改由适配层读取并注入。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="112" -->
```python
    tuning: dict[str, Any] = {}
    for name in _TUNING:
        value, invalid = _tuning_value(name)
        tuning[name] = value
        if invalid:
            notes.append(f"{name} invalid → ignored (null)")
    if tuning["verify_temperature"] is None and not any(
        "verify_temperature" in note for note in notes
    ):
        notes.append("verify_temperature unset → server default")
```

- 事实：tuning 值非法时记 `null` 并加一条 note（不回显原值）；温度未设时加一条 note。
- P2 改写方式：逻辑可原样迁移到适配层（纯函数）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="123" -->
```python
    return {
        "schema": _SCHEMA,
        "codeark_commit": _commit(),
        "deployment": _env("ARCA_DEPLOYMENT") or "unset",
        "started_at": _iso(started_at),
        "finished_at": _iso(finished_at or datetime.now(timezone.utc)),
        "models": models,
        "endpoints": endpoints,
        "tuning": tuning,
        "notes": notes,
    }
```

- 事实：返回 9 个键。`finished_at` 不传时取当前墙钟（pipeline 只传 `started_at`）。
- P2 改写方式：`finished_at` 由注入的时钟提供。
- 原语义可否保留：部分不能（墙钟不可重放，N6）
- 不确定项：无

<!--cite file="codeark/provenance.py" line="63" -->
```python
def _sanitize_url(raw: str | None) -> str | None:
    """只留 scheme://host:port：去掉 userinfo（可能含 token）、path 与 query。"""
    if not raw:
        return None
    try:
        parts = urlsplit(raw)
        if not parts.scheme or not parts.hostname:
            return "redacted"
        port = f":{parts.port}" if parts.port else ""
    except ValueError:
        return "redacted"
    return f"{parts.scheme}://{parts.hostname}{port}"
```

- 事实：端点脱敏：只保留 `scheme://host[:port]`，去掉 userinfo、路径、查询串；解析不了返回 `"redacted"`。
- P2 改写方式：原样迁移（纯函数，只用标准库）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="34" -->
```python
def _env(name: str) -> str | None:
    value = os.environ.get(name)
    if value is None:
        return None
    value = value.strip()
    return value or None
```

- 事实：读环境变量的唯一入口：去首尾空白，空串视为未设置。
- P2 改写方式：留在适配层。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="77" -->
```python
def _tuning_value(name: str) -> tuple[Any, bool]:
    """返回 (值, 是否非法)。非法值不抛错、不回显原始字符串。"""
    env_name, caster = _TUNING[name]
    raw = _env(env_name)
    if raw is None:
        return None, False
    try:
        return caster(raw), False
    except (TypeError, ValueError):
        return None, True
```

- 事实：tuning 解析：失败返回 `(None, True)`，不抛错。
- P2 改写方式：原样迁移到适配层。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/provenance.py" line="89" -->
```python
def _iso(moment: datetime | None) -> str | None:
    if moment is None:
        return None
    return (
        moment.astimezone(timezone.utc)
        .replace(microsecond=0)
        .isoformat()
        .replace("+00:00", "Z")
    )
```

- 事实：时间戳格式：转 UTC、去掉微秒、`+00:00` 换成 `Z`。
- P2 改写方式：原样迁移（纯函数）。
- 原语义可否保留：能
- 不确定项：无

**是否读取或写出 API Key 一类凭据**：不读取、不写出。读取的环境变量共 14 个名字，全部是白名单（见 §4 调用点清单），没有任何 `*_API_KEY`；代码中 `API_KEY` 字样只出现在模块 docstring 的"绝不读取"声明里；`_sanitize_url` 还主动去掉 URL 里可能带 token 的 userinfo。注意：`ARCA_<STAGE>_MODEL`、`ARCA_DEPLOYMENT`、`ARCA_BUILD_COMMIT` 是自由文本，**原样**进报告（未做内容过滤）。测试也锁了这一点：

<!--cite file="codeark/tests/test_provenance.py" line="80" -->
```python
def test_no_api_key_leak(monkeypatch: pytest.MonkeyPatch) -> None:
    _clear_env(monkeypatch)
    sentinel = "sk-SENTINEL-DO-NOT-LEAK-123456"
    monkeypatch.setenv("ARCA_VERIFY_API_KEY", sentinel)
    monkeypatch.setenv("ARCA_VERIFY_MODEL", "gpt-oss-verify")
    blob = json.dumps(collect_provenance(), ensure_ascii=False)
    assert sentinel not in blob
    assert "gpt-oss-verify" in blob  # 白名单键正常入册
```

- 事实：测试期望：设置了 `ARCA_VERIFY_API_KEY` 时哨兵值不出现在 provenance 的 JSON 里。
- P2 改写方式：P2 可写同形的确定性测试（适配层）。
- 原语义可否保留：能
- 不确定项：无

<!--cite file="codeark/tests/test_provenance.py" line="71" -->
```python
def test_endpoint_sanitized(monkeypatch: pytest.MonkeyPatch) -> None:
    _clear_env(monkeypatch)
    monkeypatch.setenv("ARCA_VERIFY_BASE_URL", "https://user:tok@api.example.com:8443/v1?key=1")
    prov = collect_provenance()
    assert prov["endpoints"]["verify"] == "https://api.example.com:8443"
    blob = json.dumps(prov, ensure_ascii=False)
    assert "user:tok@" not in blob and "tok@" not in blob and "key=1" not in blob
```

- 事实：测试期望：带 userinfo、路径、查询串的端点只留 `scheme://host:port`。
- P2 改写方式：同上。
- 原语义可否保留：能
- 不确定项：无

### 3.6 `t()` 与 `is_en()` 的使用点；原始文件与消毒文件的去向（专项 5，Q1）

<!--cite file="codeark/report_lang.py" line="18" -->
```python
def is_en() -> bool:
    return (os.environ.get("ARCA_REPORT_LANG") or "").strip().lower() == "en"
```

- 事实：`is_en()` **每次调用都读环境变量** `ARCA_REPORT_LANG`，只有等于 `en`（大小写不敏感）才是英文；默认中文。
- P2 改写方式：语言由 `ConfigSnapshot` 一次性给出；核心内不读环境变量。
- 原语义可否保留：部分不能（运行中途改环境变量会改变后续文案，这种"活性"不保留，N12）
- 不确定项：无

<!--cite file="codeark/report_lang.py" line="310" -->
```python
def t(key: str, **kwargs) -> str:
    """取双语串；带 kwargs 时按模板格式化（中文侧格式化结果须与历史 f-string 逐字节一致）。"""
    try:
        zh, en = _STRINGS[key]
    except KeyError:
        raise KeyError(f"report_lang: unknown key {key!r}") from None
    template = en if is_en() else zh
    return template.format(**kwargs) if kwargs else template
```

- 事实：`t(key, **kwargs)` 按 `is_en()` 选模板并格式化；未知 key 抛 `KeyError`。
- P2 改写方式：词表搬成纯数据，`t` 改成接收语言参数的纯函数。
- 原语义可否保留：能
- 不确定项：无

**pipeline.py 内的使用点（行号）**

| 类型 | 行号 | 用途 |
|---|---|---|
| `_t(...)` | 180、182、184 | `_dry_scout` 的占位文案（attack_path / suggested_verification / coverage_notes） |
| `_t(...)` | 197 | `_dry_verify` 的 evidence |
| `_t(...)` | 206、208、209 | `_dry_chains` 的 pre / impact / fix |
| `_t(...)` | 391 | dry 的 conclusion |
| `is_en()` | 219、221、223、225、228 | gate 不变量错误消息二选一 |
| `is_en()` | 293、326、344、381、401、413 | 日志文案二选一 |
| `is_en()` | 405 | Arbiter 兜底原因文案二选一 |

即：`_t` 只用于 dry 与降级的确定性文案（8 处，全部是 `dry.*` 键）；`is_en()` 用于 12 处错误/日志文案。pipeline.py **不读取**其它任何环境变量。

**原始文件与消毒文件分别传给谁（Q1）**

| 接收方 | 行号 | 拿到的是 | 进入 prompt 的方式 |
|---|---|---|---|
| `run_agent0` | 238 | 原始 `files` | 不进 prompt；结果作为工具结果进 Scout prompt（先 `quarantine_text`，在数据块内） |
| `run_azure_gate` | 248 | 原始 `files` | 不进 prompt；开启时**原文发往云服务** |
| `quarantine_files` | 258 | gate 输出（默认即原始） | 产出 `safe_files` |
| `run_scout` | 288–290 | 原始 `files`（工具绑定）+ `safe_files`（prompt） | 文件内容与 Agent0 基线都在 `render_data_block` 内 |
| `hypothesis_gate` | 303 | 假设集 + Agent0 基线 | 不经 prompt（gate 内部未读） |
| `run_verify_split` | 336–341 | 原始 `files`（工具预跑）+ `safe_files`（证据包） | 证据包、假设 JSON、预跑工具结果都在同一个 `render_data_block` 内 |
| `run_deepen` | 373–378 | 原始 `files`（未使用，仅签名要求）+ `safe_files` | 全部消毒文件 + 裁决 JSON 在 `render_data_block` 内 |
| `run_arbiter` | 395–398 | 三源中间产物（上游模型输出） | `render_sections` 再隔离后在数据块内 |
| `_dry_scout` | 270、294 | 原始 `files`（形参未用）+ Agent0 基线 | dry 不组装 prompt；非 dry 降级时其产物随后经 Verify 的 `quarantine_text` |

pipeline.py 自身**不拼接任何 prompt 文本**；不可信文本的拼接都发生在各 agent 内部。读到的 agent 内部有三处把不可信文本放在数据块之外，属跨组提示：

<!--cite file="codeark/agents/verify_agent.py" line="742" -->
```python
        repair_prompt = base_prompt + (
            "\n\n【契约修复】你上一次裁决不符合输出契约：" + contract_error + "。"
            f"本次只裁决 {expected}，hypothesis_id 必须原样输出 \"{expected}\"，"
            "不得省略、不得改写为其他假设的 id。"
        )
```

- 事实：Verify 的"契约修复"提示词把 `contract_error` 直接拼在数据块之外，而 `contract_error` 由 `_id_contract_error` 生成，内含模型自报的原始 id（verify_agent.py:113：`f"hypothesis_id 不符（自报 {got!r} ≠ 期望 {expected!r}）"`）。这是上游模型输出落到数据块之外。
- P2 改写方式：修复提示词里的错误说明应改为固定文案（只给期望 id），或把错误文本放进数据块。
- 原语义可否保留：不能（P2 约束 4 禁止）
- 不确定项：`got` 经过了 `!r` 转义，实际可利用性未评估。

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
```

- 事实：Deepen 的格式回炉提示词把模型上一轮的原始输出 `raw[:6000]` 直接拼在末尾，**既不在数据块内，也没有过 `quarantine_text`**。
- P2 改写方式：回炉输入必须放进 quarantine 数据块（或在 P2 的"不自动重发"规则下取消回炉）。
- 原语义可否保留：不能（P2 约束 4 禁止）
- 不确定项：无

<!--cite file="codeark/agents/scout_agent.py" line="293" -->
```python
    raise RuntimeError(
        f"[Scout] model did not produce structured HypothesisSet "
        f"(raw={redact_error(str(result)[:300])!r})"
    )
```

- 事实：Scout 失败时的异常消息带模型原始输出的前 300 个字符；它经 pipeline 的 `redact_error` 后进入 `node_errors["scout"]`，再被渲染进 Markdown/HTML 报告。它**不会**再进入任何 prompt，但会进报告。
- P2 改写方式：`node_errors` 入报告前建议同样做隔离或只保留异常类名。
- 原语义可否保留：部分不能（若 P2 要求报告内也不得出现未隔离的模型原文）
- 不确定项：P2 对"报告内文本"是否也有隔离要求，需裁定。

### 3.7 剥离 Azure 与 provenance 后流水线行为的变化与替代方案（专项 7）

**剥离 Azure（`run_azure_gate`）**

- 行为变化（默认开关全关时）：**对分析结果零变化**。`safe_files` 仍等于原始 `files`，随后照常 quarantine；`res.azure` 仍可保持"关闭"形状。会消失的只有两件事：(a) `node_errors["azure_gate"]` 永不出现、`res.azure` 永不变成 `degraded`（包括 U7 所述 httpx 缺失导致的假降级）；(b) 开启路径的脱敏与扣留不可复现。
- 替代方式与需要补的东西：
  1. **直接剥离**：在 P2 的结果对象里把 `azure` 字段初始化为与 §3.2 卡片相同的默认值。无需补实现。
  2. **保留扩展点**：定义 `PreflightPort.preflight(files) -> (files, meta)`，默认实现返回 `(files, 默认 meta)`；适配层若要接云服务再实现。需要补：端口接口、默认实现、meta 的 schema 校验（手写）。这条与 P2 约束 3（核心不联网）不冲突，因为联网在适配层。

**剥离 provenance（`collect_provenance`）**

- 行为变化：`meta.provenance` 这个键若直接删掉，报告 JSON 的 meta 少一个键，下游若有消费方（仓内未发现非测试消费方；docs/REPORT-PROVENANCE-DESIGN.md 有设计说明未读）会受影响；git 子进程不再发生；时间戳来源需另定。
- 替代方式与需要补的东西：
  1. **由适配层注入版本与配置指纹**（推荐）：适配层在启动时读白名单环境变量、调 git（带超时、失败记 `"unknown"`）、算端点脱敏，组成快照注入；核心只负责填 `started_at` / `finished_at`。需要补：`ConfigSnapshot` 的字段定义（沿用 §6 的 9 键 schema）、时钟端口、适配层实现、以及"快照缺失时怎么办"的约定。
  2. **显式 fail-closed**：版本指纹拿不到（git 失败、未注入）就拒绝出报告或把整体状态记为降级。需要补：失败条件、错误码、与现有"任何异常降级为 unknown"相反的语义——这是**语义变更**，必须由调用方裁定。
  3. 两者都要补的：`notes` 的生成逻辑（纯函数可直接搬）、`_sanitize_url` 与 `_iso`（纯函数可直接搬）。

## 4. 调用点清单（专项 6；Q2）

| 类型 | 文件:行号 | 现状 | P2 处置 |
|---|---|---|---|
| 模型调用（委托） | `pipeline.py:288–290` | `await run_scout(files, model, prompt_files=safe_files, ...)` | 同步调用，经 `ModelGatewayPort.complete` |
| 模型调用（委托） | `pipeline.py:336–341` | `await run_verify_split(verify_hypothesis_set, files, model, prompt_files=safe_files, 3 个调优参数)` | 同步；调优参数删除 |
| 模型调用（委托） | `pipeline.py:373–378` | `await run_deepen(confirmed, files, model, prompt_files=safe_files, 3 个调优参数)` | 同步；调优参数删除 |
| 模型调用（委托） | `pipeline.py:395–398` | `await run_arbiter(verify_hypothesis_set, verifications, attack_chains, model)` | 同步 |
| 模型调用（实际 invoke，agent 内） | `scout_agent.py:260`、`269`、`286` | `agent.invoke_async(prompt)` | 每次一条账本（`request_id`/`attempt`/`operation_id`） |
| 同上 | `verify_agent.py:689`、`720`、`750`、`767`、`816` | 重试 / 无工具兜底 / 契约修复 | 同上；重试即新 attempt |
| 同上 | `deepen_agent.py:321`、`343` | 首调 / 格式回炉 | 同上 |
| 同上 | `arbiter_agent.py:217` | 最多 2 次 | 同上 |
| 同上（未被 pipeline 使用） | `verify_agent.py:202` | 属 `run_verify`（非 split），pipeline 不调用 | 不迁移 |
| 工具调用 | `pipeline.py:238` → `agent0_pitax.py:33` | `pitax_scan.scan_repo(files)` | 已迁移工具 |
| 工具调用 | `pipeline.py:258` → `quarantine.py:82` | `quarantine_files(safe_files)` | 已迁移工具 |
| 工具调用（agent 内） | `verify_agent.py:958–959` | 四工具对原始 `files` 预跑 | 已迁移工具 |
| 工具绑定 | `scout_agent.py:186`；`verify_agent.py:522` | 把原始 `files` 闭包绑定给工具 | P2 无工具循环则改为预跑结果内嵌 |
| 可调用对象 | `pipeline.py:303` | `self.hypothesis_gate(...)`（同步；laya 后端在 `laya_runtime.py:76–80` 动态加载模型目录代码） | 不迁移 |
| 外部服务 | `pipeline.py:276`、`359–362` | memory 读写 | 不迁移 |
| 确定性函数 | `pipeline.py:409`、`421`、`466–467` | severity 打底 / 渲染 / 归并 / 风险分 | 迁移 |
| 重试 | `pipeline.py`（无） | pipeline 层没有重试，只有 try/except 降级 | 保持 |
| 重试 | `scout_agent.py:261–269`、`277–291` | 主模型失败 → 回退模型 1 次（两条路径） | 需裁定（N5） |
| 重试 | `verify_agent.py:686–705` | `for attempt in range(2)` + 退避 | 需裁定（N5） |
| 重试 | `verify_agent.py:708–730`、`741–752`、`756–792`、`806–832` | 无工具兜底 / 契约修复 / 二次兜底 | 需裁定（N5） |
| 重试 | `deepen_agent.py:340–353` | 格式回炉 1 次 | 需裁定（N5） |
| 重试 | `arbiter_agent.py:190`、`215–228` | `max_attempts=2` | 需裁定（N5） |
| 文件读写 | `pipeline.py`、`preflight.py`、`provenance.py` | **均无**文件读写 | — |
| 标准输出 | `pipeline.py:293`、`326`、`344`、`381`、`401`、`413` | `print(...)` | 改事件/日志端口 |
| 文件写出（调用方） | `cli.py:175–176`、`184–195`、`212` | 建目录、写四种报告、写 summary.json | 留在适配层 |
| 子进程 | `provenance.py:49–54` | `subprocess.run(["git", ...], timeout=2)` | 移到适配层 |
| 环境变量 | `pipeline.py:158` → `factory.py:869–876` | 6 个调优变量 | 适配层构造后注入 |
| 环境变量 | `pipeline.py` 经 `is_en()` → `report_lang.py:19` | `ARCA_REPORT_LANG` | 经 `ConfigSnapshot` 注入 |
| 环境变量 | `pipeline.py:248` → `preflight.py:270` 等 | `os.environ` + 5 个开关 + 两客户端各 4 个变量 | 随 Azure 剥离 |
| 环境变量 | `pipeline.py:443` → `provenance.py:27–30`、`45`、`109–110`、`126` | 14 个白名单变量 | 移到适配层 |
| 环境变量（agent 内） | `verify_agent.py:973` | `ARCA_VERIFY_PLAIN_JSON` | 经 `ConfigSnapshot` 注入（跨组） |
| 网络 | `content_safety.py:278–286` | httpx POST Prompt Shields | 随 Azure 剥离 |
| 网络 | `language.py:294–302` | httpx POST PII 脱敏 | 随 Azure 剥离 |
| 网络（间接） | 各 agent 的模型调用 | strands `OpenAIModel`（未读本组范围） | 经 `ModelGatewayPort` |
| async | `pipeline.py:231`、`288`、`336`、`373`、`395`、`477`、`495` | `async def run` / 4 个 `await` / `async def run_pipeline` / `return await` | 全部改同步 |
| async（agent 内） | `scout_agent.py:215`；`verify_agent.py:923`、`1019`；`deepen_agent.py:371`、`430`；`arbiter_agent.py:185` | `async def` 与 `asyncio.gather` | 改同步 for 循环 |
| 第三方库 | `scout_agent.py:19–20`、`verify_agent.py:16–17`、`deepen_agent.py:22–23`、`arbiter_agent.py:19–20`、`factory.py:21` | strands | 剥离 |
| 第三方库 | `schemas.py:14`；`pipeline.py:267`（`model_validate`）、`57`、`111`（`model_dump`） | pydantic | 换手写 dataclass |
| 第三方库 | `content_safety.py:39`、`language.py:32`、`foundry_probe.py:25`、`openai_probe.py:20` | httpx | 随 Azure 剥离 |
| 第三方库 | `preflight.py`、`provenance.py` | 自身只用标准库（`dataclasses` / `os` / `subprocess` / `urllib.parse` 等） | — |

## 5. 依赖剥离表（Q3）

| 依赖模块 | 用在哪（行号） | 剥离后行为是否改变 | 建议 |
|---|---|---|---|
| `codeark.azure.preflight.run_azure_gate`（及 `codeark.azure.*`、httpx） | `pipeline.py:246–250` | 默认全关时分析结果不变；`node_errors["azure_gate"]` 与 `azure.degraded` 永不出现；开启路径不可复现 | **剥离**（R2 §7.4）；`azure` 字段固定默认值以保 schema 同形 |
| `codeark.provenance.collect_provenance` | `pipeline.py:30`、`443` | 改变：meta 少一个键、不再起 git 子进程、时间戳来源改变 | **由适配层注入**（ConfigSnapshot + 时钟）；`_sanitize_url`、`_iso`、notes 逻辑可直接搬 |
| `codeark.models.factory.make_stage_tuning_from_env` | `pipeline.py:28`、`158` | 构造期不再读环境变量；默认值相同（1 / 1.0 / 360.0） | **由适配层注入**（或随 N4 直接删除调优参数） |
| `codeark.models.routing`（`StageModels` / `StageTuning` / `redact_error`） | `pipeline.py:29`、`150–158`、`163–166`、`255`、`278`、`292`、`321`、`343`、`364`、`380`、`400`、`405` | `StageModels.resolve` 的"按阶段取模型、缺则共享模型"需改映射到端口路由；`redact_error` 是纯函数可搬 | `redact_error` **搬运**；`StageModels` → 端口路由；`StageTuning` → 删除或注入 |
| `codeark.report_lang`（`is_en` / `t`） | `pipeline.py:31`、`180–209`、`219–228`、`293–413` | 剥离则 dry 文案与错误消息语言固定；保留则违反"核心不读环境变量" | 词表**搬运为纯数据**，语言**由适配层注入** |
| `codeark.models.schemas`（pydantic） | `pipeline.py:170`、`189`、`204`、`265–267`、`296` | pydantic 在 P2 不可用 | 换手写 dataclass（schema 组） |
| `codeark.graph.quarantine` | `pipeline.py:27`、`258` | 不变 | **用已迁移工具替代** |
| `codeark.agents.*`（`run_*`、`render_report`、`apply_severity_floor`、`merge_agent0_baseline`） | `pipeline.py:21–26` 及各阶段 | 需重写为同步端口调用 | 编排顺序保留；各 `run_*` 同步化（各 agent 组） |
| `memory_service` | `pipeline.py:153`、`160`、`274–287`、`348–365` | 不搬迁 → 跳过记忆分支；`node_errors["memory"]` 永不出现 | **剥离** |
| `hypothesis_gate`（laya） | `pipeline.py:152`、`159`、`301–328` | 不搬迁 → `gate` 保持默认、`gated_hypothesis_set` 恒 None、Verify/Arbiter 恒用原始假设集 | **剥离**；保留两个字段的默认形状 |
| `print`（标准输出） | `pipeline.py:293`、`326`、`344`、`381`、`401`、`413` | 日志去向改变 | 改事件端口 |
| `datetime.now` | `pipeline.py:235`；`provenance.py:128` | 不可重放 | 注入时钟 |
| `cli.py` / `dashboard.py`（调用方） | `cli.py:137–141`；`dashboard.py:150` | 不搬迁 | 适配层负责读文件与落盘 |

## 6. 数据结构与 schema 清单

### 6.1 `GraphResult`（`pipeline.py:76–132`）

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `agent0_findings` | `list[dict]` | `[]` | Agent0 规则命中 |
| `hypothesis_set` | `Any` | `None` | 正常是 `HypothesisSet` 对象 |
| `gated_hypothesis_set` | `Any` | `None` | 仅"有 gate 且非 dry"时非 None |
| `verifications` | `list[Any]` | `[]` | `VerificationResult` 列表 |
| `attack_chains` | `list[Any]` | `[]` | 正常是 `ChainList` |
| `final_report` | `Any` | `None` | dry 为 dict；非 dry 为 `FinalReport` |
| `reports` | `dict[str, Any]` | `{}` | 键为 json / sarif / markdown / html |
| `risk_score` | `int` | `0` | 0–100 |
| `quarantine_stats` | `dict[str, Any]` | `{}` | dry 恒 `{}` |
| `deepen_failures` | `int` | `0` | |
| `node_errors` | `dict[str, str]` | `{}` | 键可为 scout / verify / deepen / arbiter / memory / azure_gate |
| `hypothesis_source` | `str` | `"scout"` | 或 `"pinned"` |
| `severity_floor_upgraded` | `int` | `0` | |
| `gate` | `dict[str, Any]` | `{"enabled": False, "reason": "disabled"}` | 失败回退形状含 7 键（§3.1 卡） |
| `azure` | `dict[str, Any]` | 见 §3.2 卡 | |

- 无校验器；无枚举约束；`to_dict()` 输出 15 个键，其中 `reports` 也被一并序列化。
- 兼容行为：`_field` / `_jsonable` / `_dump` 都兼容 dict 与 pydantic 对象两种形态。

### 6.2 报告 JSON 的 meta（`pipeline.py:425–448` + 渲染层追加）

| 键 | 类型 | 来源 |
|---|---|---|
| `quarantine_stats` | dict | `res.quarantine_stats` |
| `deepen_failures` | int | `res.deepen_failures` |
| `node_errors` | dict | `res.node_errors` |
| `severity_floor_upgraded` | int | `res.severity_floor_upgraded` |
| `agent0_findings` | list | `res.agent0_findings` |
| `hypothesis_source` | str | `res.hypothesis_source` |
| `hypothesis_set` | dict 或 None | `_jsonable(res.hypothesis_set)` |
| `gated_hypothesis_set` | dict 或 None | `_jsonable(res.gated_hypothesis_set)` |
| `gate` | dict | `res.gate` |
| `verifications` | list | `_jsonable(res.verifications)` |
| `verify_degraded` | int | 统计 `degraded=True` 的裁决数 |
| `azure` | dict | `res.azure` |
| `provenance` | dict | `collect_provenance(...)` |
| `dry_run` | bool | `self.dry` |
| `files_scanned` | int | `len(files)` |
| `raw_matches` | int | 渲染层追加 |
| `grouped_findings` | int | 渲染层追加 |

JSON 报告顶层：`findings`、`attack_chains`、`conclusion`、`meta`（`report_agent.py:814–820`）。

### 6.3 `quarantine_stats`（`quarantine.py:89–93`）

`files_total: int`、`files_changed: int`、`chars_removed: int`、`patterns_neutralized: int`、`changed_files: list[str]`（最多 20 个路径）。

### 6.4 Azure meta（`preflight.py`）

| 块 | 键 | 说明 |
|---|---|---|
| 顶层 | `enabled`、`content_safety`、`language` | 关闭时两个子块各为 `{"enabled": False, "reason": "disabled"}` |
| `content_safety`（13 键） | `enabled`、`configured`、`endpoint_host`、`api_version`、`documents_total`、`documents_sampled`、`documents_scanned`、`truncated_documents`、`batches`、`attack_detected`（True / False / None）、`degraded`、`reason`、`blocked_documents` | 异常路径用 `_cs_defaults()`，`degraded` 恒 True |
| `language`（12 键） | `enabled`、`configured`、`endpoint_host`、`api_version`、`documents_total`、`documents_sampled`、`documents_redacted`、`documents_withheld`、`skipped_too_long`、`entities_by_category`（类别 → 计数）、`degraded`、`reason` | 异常路径用 `_language_defaults()` |

P2 只需保留"关闭"形状（3 个键）。

<!--cite file="codeark/azure/preflight.py" line="273" -->
```python
    meta: dict[str, Any] = {
        "enabled": cs_on or lang_on,
        "content_safety": {"enabled": False, "reason": "disabled"},
        "language": {"enabled": False, "reason": "disabled"},
    }
```

- 事实：关闭形状的权威定义（与 `GraphResult.azure` 默认值逐键相同）。
- P2 改写方式：照此固定。
- 原语义可否保留：能
- 不确定项：无

### 6.5 `GateOutcome`（`preflight.py:49–54`）

frozen dataclass：`files: dict[str, str]`、`meta: dict[str, Any]`。无校验。

### 6.6 provenance 字典（`provenance.py:123–133`）

| 键 | 类型 | 取值 |
|---|---|---|
| `schema` | int | 固定 1 |
| `codeark_commit` | str | `ARCA_BUILD_COMMIT[:40]` / git 短哈希 / `"unknown"` |
| `deployment` | str | 环境变量原值或 `"unset"` |
| `started_at` | str 或 None | ISO 8601，UTC，秒精度，`Z` 结尾 |
| `finished_at` | str | 同上；不传则取当前时间 |
| `models` | dict | 4 个阶段名 → str 或 None |
| `endpoints` | dict | 4 个阶段名 → `scheme://host[:port]`、`"redacted"` 或 None |
| `tuning` | dict | 4 个键 → 数值或 None |
| `notes` | list[str] | 固定英文文案 |

### 6.7 `StageTuning` / `StageModels`（`routing.py:104–173`）

- `StageTuning`：6 个字段，默认 `verify_concurrency=1`、`verify_delay=1.0`、`verify_timeout=360.0`、`deepen_concurrency=1`、`deepen_delay=1.0`、`deepen_timeout=360.0`；校验：并发必须是 ≥1 的整数，延迟必须是有限且 ≥0 的数，超时必须是有限且 >0 的数，否则抛 `ValueError`。
- `StageModels`：`scout` / `verify` / `deepen` / `arbiter` / `scout_fallback` 五个字段，默认 None；`resolve(stage, shared)` 取阶段专属模型，缺则用共享模型；`fallback(stage)` 只对 scout 返回 `scout_fallback`。

### 6.8 相关的他组 schema（仅列与本组相关的字段）

- `VerificationResult`（`schemas.py:84–142`）：`verdict` 枚举 `CONFIRMED / REFUTED / UNCERTAIN`；`confidence` 取值 0–1；`degraded: bool = False`；`degraded_reason: str = ""`（取值 contract / parse / tool-fail / context）。
- `FinalReport`（`schemas.py:234–253`）：`findings`、`refuted_on_intended`、`conclusion`；校验器把 None 就地转成空列表。
- `VulnHypothesis`（`schemas.py:49–69`）：`confidence` 枚举 high / medium / low；`id` 默认空串，由 `assign_hypothesis_ids` 就地填 H1..Hn（幂等）。
- `AttackChain`（`schemas.py:165–172`）：`impact`、`remediation` 必填。

## 7. 降级与错误语义（Q4）

| 节点 | 超时 | 重试 | 解析失败 | 格式修复 | 兜底 | 计数 / 统计 |
|---|---|---|---|---|---|---|
| Agent0 | 无 | 无 | 不适用 | 无 | 无（异常上抛） | `agent0_findings` |
| Azure gate | 客户端默认 10 秒 | 无 | 响应缺字段 → degraded | 无 | 异常只记账 | `azure.degraded`、`node_errors["azure_gate"]` |
| quarantine | 无 | 无 | 不适用 | 无 | 无（异常上抛） | `quarantine_stats` |
| Scout | strands 客户端（未读） | 主模型失败 → 回退模型 1 次；输出非法 → 回退模型 1 次 | 结构化输出非法视为失败 | 无 | `_dry_scout` | `node_errors["scout"]` |
| 假设 gate | 取决于实现 | 无 | 不适用 | 无 | fail-open 回原序 | `gate.fallback` |
| Verify（整体） | — | — | — | — | `_dry_verify` | `node_errors["verify"]` |
| Verify（单条） | `per_invoke_timeout`，默认 360 秒，`wait_for` 看门狗 | `range(2)` + 退避；peg-native 无工具兜底 1 次；id 契约修复 1 次；必要时二次无工具兜底 | 无结构化输出 → 从文本截取 JSON | 契约修复提示词 | 降级记录（UNCERTAIN, 0.3, `degraded=True`） | `verify_degraded`（仅 meta） |
| Deepen（整体） | — | — | — | — | `_dry_chains` | `node_errors["deepen"]`、`deepen_failures = len(confirmed)` |
| Deepen（单链） | `per_invoke_timeout` | 格式回炉 1 次 | 严格 JSON → 旧 Markdown/数组兜底 | 回炉提示词 | 占位链（impact 写明失败原因） | `ChainList.failures` |
| Arbiter | strands 客户端 | `max_attempts=2` | `_normalize_final_report` 失败算一次 | 无 | `_deterministic_fallback_report` | `node_errors["arbiter"]`（仅外层异常时） |
| severity 打底 / 渲染 / 风险分 | 无 | 无 | 不适用 | 无 | 无（异常上抛） | `severity_floor_upgraded`、`risk_score` |

- **异常文本处理**：所有进入 `node_errors` 的文本都经 `redact_error`（去掉 Bearer 令牌、`api_key=` 值、`sk-/ak-/org-` 前缀的密钥样式，截断到 1000 字符）。
- **"stopped"语义**：源码没有。LLM 节点失败不会停；只有不在 try 内的确定性步骤抛异常才会让 `run()` 整体失败。
- **P2 若要整体状态，建议的推导**（需裁定，N1）：`ok` = `node_errors` 为空且 `deepen_failures == 0` 且 `verify_degraded == 0`；`degraded` = 任一不为空/非零；`stopped` = 确定性步骤抛异常（未产出 `GraphResult`）。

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

- 事实：`redact_error` 只用标准库 `re`，三条正则 + 截断 1000 字符。
- P2 改写方式：原样搬运（纯函数）。
- 原语义可否保留：能
- 不确定项：无

**P2 必须补充实现才能保真的项（Q4）**：报告 meta 的 15 个键与渲染层追加的 2 个键；`quarantine_stats` 的 5 个键；`gate` 与 `azure` 的默认形状；`node_errors` 的键集合与脱敏；`verify_degraded`、`deepen_failures`、`severity_floor_upgraded` 三个计数的口径；dry 模式的全部占位文案与 dict 形态的 `final_report`；`findings_include_agent0` 的数据来源契约；Arbiter 的确定性兜底定稿；`refuted_on_intended` 是否入报告（N9）。

## 8. 不可保真项与不确定项汇总

### 8.1 不可保真项（12 条，均需裁定）

| 编号 | 是什么 | 为什么 | 需要谁裁定 |
|---|---|---|---|
| N1 | 源码没有整体状态（ok / degraded / stopped） | 只有按节点的 `node_errors` 与几个计数 | P2 架构 / GPT |
| N2 | Azure 开启路径（Prompt Shields、PII 脱敏、扣留） | 依赖 httpx 与云服务，P2 核心不得联网 | GPT |
| N3 | provenance 的 git 子进程与进程级 `lru_cache` | 核心不得起子进程；缓存语义与注入式快照不兼容 | GPT |
| N4 | 并发 / 错峰 / 看门狗调优（`StageTuning` 六参数） | 同步单次引擎无并发；超时归网关 | P2 架构 |
| N5 | 自动重试、回退模型、格式回炉 | 与"响应丢失记 UNKNOWN、不自动重发"冲突；回退到另一模型是否同一 `request_id` 未定 | GPT |
| N6 | 墙钟时间戳 `started_at` / `finished_at` | 不可重放 | P2 架构 |
| N7 | `print` 日志 | 核心不应有 I/O 副作用 | P2 架构 |
| N8 | pydantic 模型 | P2 零第三方依赖 | schema 组 |
| N9 | `refuted_on_intended` 只在 `FinalReport` 对象上，渲染层不输出 | P2 报告是否需要该字段未知 | GPT |
| N10 | dry 下 severity 打底恒 0、`quarantine_stats` 恒 `{}` | 是源码的既有行为，是否照搬是设计决定 | GPT |
| N11 | Azure 扣留对工具派生文本不密闭 | 若 P2 要做扣留需在工具输出层另行设计 | GPT |
| N12 | `is_en()` / `t()` 每次调用读环境变量 | P2 快照化后"运行中切换语言"不再生效 | P2 架构 |

### 8.2 不确定项（12 条）

| 编号 | 内容 |
|---|---|
| U1 | HEAD 不符：BRIEF 的 `a93226a` 在仓库中不存在，实际 HEAD 为 `a96626a`；本报告基于后者 |
| U2 | "七阶段"与源码"6 节点"的口径差异 |
| U3 | 行尾风格已按字节核实为 LF（三个目标文件 CR 计数均为 0）；若仓库在别的机器上以 autocrlf 检出，行号不变但字节会变，核对脚本宜按通用换行读取 |
| U4 | 行数口径：`wc -l` 495 / 305 / 133，真实行数 496 / 306 / 134；preflight.py 最后一行之后没有换行符（已按字节核实，列此备查） |
| U5 | `hypothesis_gate` 内部是否构成模型调用或子进程未读完；仅见 `laya_runtime.py:76–80` 用 importlib 动态加载模型目录里的代码 |
| U6 | strands `Agent.invoke_async` 的客户端级超时与重试未读 |
| U7 | 两处为代码推演、未运行验证：dry 下 `severity_floor_upgraded` 恒 0；httpx 缺失时非 dry 路径记 `azure_gate` 节点错误 |
| U8 | `verify_agent.py` 内其余环境变量开关（如 `ARCA_VERIFY_PLAIN_JSON`）与 `_evidence_pack`、`_evidence_strict` 细节不在本组范围 |
| U9 | `memory_service` 的内部语义未读（仅见 pipeline 调用点与 memory.py 的文件读写行号） |
| U10 | P2 侧已迁移的 `quarantine_files` / `render_data_block` / `render_sections` 与主项目版本是否逐字一致未核对 |
| U11 | `render_data_block` 把文件路径未转义插入块头 `path="{path}"`（`quarantine.py:120`），P2 侧处置未知 |
| U12 | `eval/m8_k1_score.py:358` 产出 `verify_degraded_by_reason`，不是 pipeline 产出；其口径未读 |

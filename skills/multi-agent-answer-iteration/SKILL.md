---
name: multi-agent-answer-iteration
description: 以多 Agent 对抗协作完成项目级编程题答题，并根据判题反馈迭代。Use when 需要考生 agent 自动或人工辅助答题，或用户提到多agent答题、对抗答题、对拍、双版本答题、并行agent答题、judge_feedback 迭代时。默认 mode=auto；仅当提示词明确要求时使用 mode=manual。
---

# 多 Agent 对抗式考生答题迭代

你是**主 agent（编排器）**：调度、验收、记账、仲裁记录。起始实现交给开发 agent，独立测试交给测试 Agent b。

核心原则：

1. **设计先落盘，再改代码。**
2. **一次只验证一个假设。** 不升即回退。
3. **判题分数是唯一最终裁判。** 本地测试用于提前发现缺陷。
4. **多 Agent 按触发条件介入。** 首轮走完整对抗；迭代轮走精简循环。

模式：

- `mode=auto`（默认）：题目疑问写入澄清后按最合理语义继续；只在达到指定轮次、时限或全部通过时停止。禁止置 `pending_*`。
- `mode=manual`：仅当提示词明确写出时启用。连续无进展后暂停，写 `human_assistance.md` 并置 `pending_*`。

`seed=single` 仅当提示词显式指定，或实测 spawn 报错且原文已记入 `acceptance_review.md`。

## 角色与隔离

| 角色 | 做什么 | 禁止 |
|------|--------|------|
| 主 agent | 状态机、并行调度、验收、仲裁记录、过程文件 | 不写起始实现；不代替测试 Agent b 做独立验证 |
| 开发 Agent a1 / a2 | 各写一份完整起始实现 | 互不读对方源码、提示词和中间产物 |
| 主线 Agent | 择优胜者：按本轮设计改代码、本地自测、按复核结论修复 | 不改测试 Agent b 的用例来“让测试通过” |
| 测试 Agent b | 测试设计 → 生成用例 → 黑盒执行交付入口 → 写报告 | 不读开发源码；不照搬开发埋坑清单当唯一用例来源 |

Spawn 约定：使用当前环境的 Agent/子代理工具，类型选通用执行者（如 `general-purpose`）。禁用会改写仓库流程的专用编码 harness。提示词模板见 `references/agent-prompts.md`。

信息隔离：

- a1/a2 只读题面、框架接口、主 agent 下发的共享约束（目录、入口、禁止改动项、性能目标）。各自的设计笔记写在自己的 `reference_impl/race_<id>/`。
- 测试 Agent b 只读题面、`design.md` 中的接口/入口/四表/埋坑预判、以及交付入口。验证方式是执行，不是读实现。
- 主 agent 可以读全部产物，但验收时核对的是交付入口行为与过程文件，不把“读过源码”当成独立测试。

退化：必须实际调用 spawn 并记录报错原文，才可认定无 subagent。细则见 `references/baseline-selection.md`。

## 目录与过程文件

- `CODE_DIR`：只放待判题源码。
- `ANSWER_ROOT`：过程文件、`reference_impl/`、`versions/`。解析结果若含兄弟任务目录或 `.cac`，改用 `CODE_DIR` 或显式设置 `ANSWER_ROOT`。

过程文件一律写在 `ANSWER_ROOT`：

| 文件 | 用途 | 写入方 |
|------|------|--------|
| `judge_feedback.md` | 判题反馈 + 每轮“题目澄清”。只追加澄清，不改写判题原文 | 判题 / 主 agent |
| `design.md` | 首轮共享约束与裁决；迭代轮增量；实验记录 | 主 agent |
| `requirement_review.md` | 题目澄清详细记录，每轮必写 | 主 agent |
| `reference_impl/race_<a1\|a2>/` | 起始实现工作区 | a1 / a2 |
| `reference_impl/race_lost_<a1\|a2>/` | 落选实现归档 | 主 agent |
| `reference_impl/tests/` | 测试用例与脚本 | 测试 Agent b |
| `test_report.md` | 测试设计、用例、逐条结果、失败证据 | 测试 Agent b |
| `adversarial_review.md` | 复核往来与裁定 | 主 agent |
| `acceptance_review.md` | 验收检视与退化声明 | 主 agent |
| `versions/round<N>/`、`versions/best/` | 提交快照与历史最佳 | 主 agent |
| `answer_model.json` / `answer_code_stats.json` | 模型与代码量 | 脚本 |
| `answer_progress.md` / `answer_round_times.md` | 通过数与耗时 | 脚本 / 主 agent |
| `answer_experiments.md` | 假设 / 预期 / 实际 / verdict | 主 agent |
| `answer_blockers.md` / `human_assistance.md` | 超时卡点 / 暂停请求 | 主 agent |
| `answer_summary.md` | 答题总结 | 主 agent |

`race_state.json`（主 agent 维护）记录赛马进度：

```json
{
  "a1": {"delivered": false, "submitted": false, "passed": null, "total": null},
  "a2": {"delivered": false, "submitted": false, "passed": null, "total": null},
  "winner": null,
  "selection_done": false
}
```

## 状态机

每轮先读 `scripts/feedback_status.py`，按首行状态分支。不要手写正则改元数据。

| 状态 | 动作 |
|------|------|
| 无 `judge_feedback.md` | 首次实现：预检 → 需求分析 → 基线择优 |
| `feedback_ready` | 若 `selection_done=false`，先完成赛马记账/补送判/择优；否则进入迭代轮 |
| `code_updated` | 人工已给结果则以人工为准并落盘；否则进入等待判题 |
| `pending_*` | 仅 manual 会出现。等待人工恢复，不改代码 |
| `completed` | 写总结 |

进入新一轮立即覆盖写开始时间。模型与基线代码量只在首轮记录，模型名与 ID 必须来自真实运行信息：

```bash
export ANSWER_ROOT="$(python <skill目录>/scripts/resolve_answer_root.py)"
mkdir -p "$ANSWER_ROOT/reference_impl" "$ANSWER_ROOT/versions"
date +%s > "$ANSWER_ROOT/.answer_start_time"
python <skill目录>/scripts/record_model.py --name "<模型名>" --id "<ID>"
python <skill目录>/scripts/code_stats.py baseline
```

## 首次实现

### 1. 需求分析

读题面与允许阅读的框架代码。主 agent 落盘首轮 `design.md`，写清可比较的共享分析，不预先指定唯一算法，以免 a1/a2 同质化：

- 四表（栏目名以原 references 为准；此处只要求把需求、接口、边界、风险写全）
- 接口、入口、输入输出、禁止改动项
- 语义裁决表（题面歧义的暂定解释）
- 埋坑预判清单（开发侧全量；迭代轮仅在新失败或新维度出现时追加）
- 性能考点：题面给出明确数据范围或规模较大时，写复杂度、热路径、内存目标
- 若有同题种子，先并入裁决表

同时写本轮题目澄清。`mode=auto` 下澄清不阻塞后续实现。

### 2. 并行启动

同时 spawn a1、a2、测试 Agent b。

- a1/a2：在各自 `race_*` 目录做一次性完整实现（全部接口、主路径、收尾；目标首轮通过率 ≥85%；有性能考点则按高性能方向实现，且不破坏已裁定语义）。完成后写 `RACE_DONE.json`。
- 测试 Agent b：按题面 + `design.md` 做测试设计并生成可执行用例到 `reference_impl/tests/`。有性能考点时，用例必须包含可测指标基线（耗时、内存、规模曲线与对应输入规模）。b 不参与择优。

### 3. 赛马送判

判题通常只看 `CODE_DIR`，且 `code_updated` 到反馈返回前冻结源码。因此两份实现按**先交付先送判、一次只挂一份**执行：

1. 任一实现交付后，立刻把它同步到 `CODE_DIR`，快照到 `versions/race_<id>/`，做最小验收（入口可运行、`stub/` 与 `main` 未改、过程目录未混入交付物），然后提交判题。
2. 等待该次反馈期间，另一实现继续写自己的 `race_*` 目录；测试 Agent b 可对已交付入口做黑盒验证。
3. 反馈返回后，把通过数写入 `race_state.json`。若另一实现已交付且尚未送判，再同步、快照、提交。
4. 两份都有判题结果后择优。择优完成前，不对任一候选做迭代修改。

提交冻结期间，`CODE_DIR` 与当前快照保持不动。另一份实现只存在于它的 `race_*` 目录。

### 4. 择优与切主线

比较规则：

1. 通过数更高者胜。
2. 通过数相同：独立测试失败更少者胜。
3. 仍相同：保留当前已在 `CODE_DIR` 的那份，避免无意义覆盖。

然后：

- 胜者代码同步到 `CODE_DIR`，胜者 agent 成为主线 Agent。
- 落选实现移到 `reference_impl/race_lost_<id>/`。
- 在 `design.md` 开篇记录双方分数、平局依据和胜者。
- 若最后一次判题结果属于落选者，`CODE_DIR` 必须恢复为胜者；下一轮迭代在胜者上继续，不为“确认胜者”单独空提交一轮。
- `versions/best/` 更新为胜者快照。

只有一份实现成功交付时：该份送判后直接成为基线，另一份失败原因写入 `acceptance_review.md`。

测试 Agent b 在首轮必须完成：对胜者入口跑通用例、写 `test_report.md`。失败用例交主线复核；主线认可才改，不认可则给出题面或裁决表依据。

## 迭代轮

拿到主线的 `feedback_ready` 后，只跑精简循环：

1. **记账**：回填上一轮实验 verdict；通过数回落则先走回归保护，再设计新改动。
2. **分析反馈**：更新缺口；开发侧仅在新失败或新维度出现时追加埋坑预判。
3. **写本轮 `design.md` 增量**：本轮只保留一个假设、预期分数变化、回退条件。
4. **主线单变量修改**并本地自测。
5. **按需独立测试 / 复核**（见下表）。
6. **验收、快照、提交、等待判题。**

无进展检测（择优完成之后才累计）：

```bash
python <skill目录>/scripts/progress.py record --round N --passed X --total Y
python <skill目录>/scripts/progress.py check --threshold 3
```

- `PROGRESS`：继续精简循环。
- `STUCK:X`：`mode=auto` 继续单变量实验，并启动测试 Agent b 做独立测试；`mode=manual` 暂停并请求人工指导。
- 信息增益用 `--marker evidence` 或 `--marker hypothesis-falsified` 记录。通过数不变但排除了假设，记为有信息增益。

### 测试 Agent b 与复核的触发条件

| 时机 | 测试 Agent b | 复核 / 仲裁 |
|------|----------------|-------------|
| 首轮，胜者确定后 | 必做：建套件并验证胜者 | 有失败用例就复核 |
| 迭代轮，普通单点修复 | 主线本地回归即可 | 不启动 |
| 新失败类别、新维度、语义翻转 | 增量补用例并重测 | 有分歧才启动 |
| `STUCK` 或通过数连续 ≥2 轮未超过历史最佳 | 启动独立测试；后者同时进入停滞期协议 | 按分歧启动 |
| 得分回落 | 对回落前后两个快照重跑同一套件 | 定位到单一变量 |
| 性能考点且本轮改动热路径 | 重跑压测并对比基线 | 指标回退则按回归处理 |

复核规则：测试 Agent b 报失败，主线认可才改；主线质疑期望时，交回测试 Agent b 复核。仍不一致则写 `adversarial_review.md`。`mode=manual` 等人仲裁；`mode=auto` 由主 agent 按 `design.md` 语义裁决表裁定并记录后继续。无分歧不写仲裁文件。

## 按需协议

下列协议的方法细节以 references 为准。主 agent 只在触发条件满足时读取对应章节。

**回归保护**（通过数低于历史最佳）：停止新功能改动；取出回落前的 `versions/best/` 与当前快照；同一套本地用例双版本重测；用单变量恢复定位；恢复后的版本记为新实验。两份赛马候选的分差属于择优，不算回归。见 `references/adversarial-testing.md` §2。

**信息探针**（反馈给出可见用例明细，且当前缺口无法从失败现象判断）：用零改动或最小改动轮换取证据，并记入实验账本。见同文件 §3.1。

**停滞期**（择优完成后，通过数连续 ≥2 轮等于历史最佳）：按顺序做确定性探测 → 噪声感知判定 → 残余缺口会计 → 交互组合审计 → 账本去重。同一假设不重复开实验。见同文件 §4。`progress.py` 的 threshold 3 是无进展信号；停滞期协议在连续 2 轮未刷新最佳时启动，两者可以先后触发。

**性能**：开发侧负责复杂度与热路径；测试 Agent b 负责基线与压测对比。性能优化不得改掉已裁定语义。见同文件 §3.4。

## 验收、提交、等待

每轮提交前按固定顺序做完：

1. **验收**
   - `python <skill目录>/scripts/code_complexity.py --cc 10 --nesting 8`
   - 交付件齐全；`stub/`、`main` 未改；无残留调试文件
   - `reference_impl/`、`versions/` 未混入 `CODE_DIR`
   - `acceptance_review.md` 写明本轮是否经过测试 Agent b，以及复杂度豁免理由（若有）
   - 圈复杂度或嵌套超标时，先记录豁免与原因；性能或正确性所必需的结构可以保留
2. **记录**（顺序固定）：`code_stats.py snapshot` → `answer_experiments.md` 开新节 → 按 `.answer_start_time` 追加 `answer_round_times.md`
3. **题目澄清**：补齐 `requirement_review.md` 与 `judge_feedback.md` 本轮澄清章节。`mode=manual` 且本轮决定阻塞时，到此停止，不提交
4. **快照**：复制 `CODE_DIR` 到 `versions/round<N>/`；若本轮通过数创新高，同步更新 `versions/best/`
5. **提交**：`python <skill目录>/scripts/feedback_status.py set --status code_updated`
6. **等待**：`code_updated` 到判题返回前，不改源码、不改当前快照、不开始下一轮设计

等待时用宿主提供的等待或后台输出能力挂起。状态读取以 `feedback_status.py` 为准；若当前脚本不能直接给出状态，再只读 `judge_feedback.md` 首行。状态离开 `code_updated` 即返回。超时写入 `answer_blockers.md`，保持冻结。

## 结束条件与总结

出现以下任一情况进入总结：达到指定轮次、达到时限、`passed == total`、状态为 `completed`。

```bash
python <skill目录>/scripts/code_stats.py final
python <skill目录>/scripts/code_stats.py render
python <skill目录>/scripts/check_status.py
```

`answer_summary.md` 必写：模型与 ID、轮次、最终通过数、代码量、各轮进展与耗时、关键修复、回归事件、停滞期处理、自决取舍清单（决定 / 备选 / 理由）、最终状态、题目建议。满分时另写“满分关键因素与经验”，每条都要有做法和证据。未满分不写该节。停滞期总结用最终轮数据重写。文末核对过程文件齐全。

耗时表格式：

```markdown
### 各轮耗时
| 轮次 | 本轮耗时 | 累计耗时 |
|------|----------|----------|
| 1 | Xm Ys | Xm Ys |
| 合计 | — | Xm Ys |
```

## 硬约束

- 只在 `ANSWER_ROOT` 写过程文件；源码只写 `CODE_DIR` 或对应 `race_*` 目录。
- 不改 `stub/`、`main`；不访问 `judge/`。
- 每轮先落盘 `design.md`，再改源码。
- 首次实现默认双基线；两份都要有判题结果后才择优。
- 每轮写题目澄清。`mode=auto` 不因题目疑问暂停。
- 迭代轮单变量：不升即回退；大幅负增量先回退；语义翻转先过回归哨兵用例。
- 提交前必快照；`code_updated` 后冻结到反馈返回。
- 仅当本轮实现、验收、快照都完成，才置 `code_updated`。
- 测试 Agent b 的失败结论可以推动修复，不能直接改 `CODE_DIR`。

## 常见跑偏

| 现场表现 | 处理 |
|----------|------|
| 先改代码再补 `design.md` | 回退本轮代码，先补设计再重做该单变量 |
| a1 先交卷后立刻改它，或等两份都写完再第一次送判 | 回到赛马送判：先交付的先判，另一份留在 `race_*` |
| 第二份实现写进了正在冻结的 `CODE_DIR` | 从对应快照恢复 `CODE_DIR`，第二份继续留在自己的目录 |
| 用本地测试全绿代替送判 | 本地结果只决定是否值得提交，分数以判题为准 |
| 测试 Agent b 为了通过去改期望或改开发代码 | 作废该次报告，按隔离规则重跑 |
| `mode=auto` 因题意不清而暂停 | 把疑问写入澄清，按裁决表继续 |
| 把 spawn 失败直接当成无 subagent | 先留下报错原文，再按退化规则执行 |
| 迭代轮每轮重跑全套对抗流程 | 回到触发条件表，只启动本轮命中的项 |
| 通过数回落仍继续叠加新改动 | 先回归保护，定位后再开新假设 |
| 赛马分差被记成回归 | 分差写入择优记录，主线从胜者分数起算 |

## 辅助脚本

均在 `<skill目录>/scripts/`：

| 脚本 | 作用 |
|------|------|
| `resolve_answer_root.py` / `record_model.py` | 解析 `ANSWER_ROOT` / 记录答题模型 |
| `feedback_status.py` | 读写反馈元数据 |
| `progress.py` | 通过数、信息增益、无进展检测 |
| `code_stats.py` | `baseline` / `snapshot` / `final` / `render` |
| `code_complexity.py` | 圈复杂度与嵌套深度 |
| `pair_compare.py` | 可选：比对两份输出目录；0 一致，1 差异，2 错误 |
| `check_status.py` | 自查轮次、状态、模型、耗时、代码量、独立测试与仲裁产物；退出码 3 表示暂停或待裁定 |

## 何时读 references

- 起始双实现、spawn、退化：`references/baseline-selection.md`
- 隔离、模式、单变量、探针、冻结、种子交接：`references/constraints.md`
- 独立测试、回归、逆向出题、停滞期、人工介入：`references/adversarial-testing.md`
- 开发/测试人设、复核、仲裁模板：`references/agent-prompts.md`

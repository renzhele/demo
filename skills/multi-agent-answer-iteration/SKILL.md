---
name: multi-agent-answer-iteration
description: |-
  多 Agent 对抗式考生答题迭代：双开发 agent 起始基线择优 + 独立测试 agent，按判题反馈逐轮迭代提分。
  使用场景：需要考生 agent 对项目级编程题以多 Agent 协作方式自动答题并迭代优化时。默认 mode=auto（不因题目疑问中断，仅达到指定轮次/时限/全部通过才停）；仅提示词明确说明时用 mode=manual（几轮无进展后暂停求人工指导）。
  触发词：多agent答题、对抗答题、对拍、双版本答题、并行agent答题。
allowed-tools: Bash(python:*) read write edit glob grep
---

# 多 Agent 对抗式考生答题迭代

核心思想：**让 AI 互相对抗、人做仲裁**。分数只认判题结果：首轮决定起点，之后每轮只提交能被分数验证的改动。

节奏分两段：

- **首轮**走完整流程：主 agent 落盘公共事实 → a1/a2 各自独立做需求分析、设计、实现 ∥ 测试 Agent b 建测试套 → 先交付先送判 → 择优 → 合并设计。
- **迭代轮**（拿到 `feedback_ready` 后）只走精简循环：记账 → 反馈归因 → 查触发表 → `design.md` 写增量 → 主线改动 + 本地回归 → 验收提交。

提分方法分三级：**必做**项写在主流程里，每次都做；**触发才做**项只在触发条件出现时启动；**选做**项有余力才用。后两级的方法细节在 `references/`，不逐轮重跑。

## 提分方法分级

### 必做

| # | 方法 | 时机 | 完成标准 |
|---|------|------|----------|
| 1 | 吃透题面：四表 + 语义裁决表 + 埋坑预判（逆向出题人思维） | 首轮，a1/a2 各自独立做，编码前 | 写入各自的 `race_<a1\|a2>/design.md`；每条歧义有裁决，每个预判的坑有对应处理或用例 |
| 2 | 性能目标 | 首轮，题面给出数据范围时 | a1/a2 各自的设计写明目标复杂度、热路径、内存压力点；测试套至少含一条最大规模用例 |
| 3 | 起始基线择优（a1/a2） | 首轮 | 两份实现都有判题结果，取通过数高者为基线；两份设计的分歧已记入 `design.md` 的语义分歧清单 |
| 4 | 测试 Agent b 建测试套并黑盒验证 | 首轮，与 a1/a2 并行 | `reference_impl/tests/` 可执行，`test_report.md` 有逐用例结果；此后作为每轮的回归套件 |
| 5 | 反馈归因 + 实验账本 | 每个迭代轮，改代码前 | 上一轮 verdict 已回填；每条失败归入「已定位 / 待验证假设 / 未解释」；已证伪的假设不重试 |
| 6 | 设计先行 + 单变量 | 每个迭代轮 | `design.md` 增量写明改什么、预期通过数、不升如何回退；不确定的语义假设一轮只翻一个 |
| 7 | 不升即回退 | 每个迭代轮 | 通过数未超过历史最佳的改动不保留，从 `versions/best/` 起步 |
| 8 | 本地回归 | 每次提交前 | 测试套全量跑过，原本通过的用例没有变红 |
| 9 | 版本快照 | 每次提交前 | `versions/round<N>/` 已存；创新高时更新 `versions/best/` |
| 10 | 代码质量达标 + 交付红线 | 首轮实现起；每次提交前验收 | 「代码质量要求」各项达标；步骤 4 第 1 条逐项核对通过 |

### 触发才做

每个迭代轮在改代码前对照此表，命中才启动，并读对应 reference。

| 触发条件 | 动作 | 方法 |
|----------|------|------|
| 通过数低于历史最佳 | 回归保护：停止新改动；`versions/best/` 与当前版本跑同一套用例做双版本重测，单变量定位后再继续 | `references/adversarial-testing.md` §2 |
| 出现新的失败类别或新维度 | 埋坑预判清单增量补充；测试 Agent b 增量补用例并重测 | 同上 §1、§3 |
| 本轮要翻转已裁定的语义 | 先更新语义裁决表，测试套作为回归哨兵全量通过后才提交 | `references/constraints.md` |
| 测试 Agent b 与开发结论不一致 | 互相复核（认可才改，不认可给依据）；仍不一致写 `adversarial_review.md`：auto 由主 agent 按语义裁决表自裁并记录，manual 等人工仲裁 | `references/agent-prompts.md` 模板 3/4 |
| 通过数连续 ≥2 轮停在历史最佳 | 进入停滞期协议（确定性探测 → 噪声感知 → 缺口会计 → 交互组合审计 → 账本去重），并启动测试 Agent b 做独立测试 | `references/adversarial-testing.md` §4 |
| `progress.py check` 返回 `STUCK:X` | auto：继续单变量实验，不暂停；manual：写 `human_assistance.md` 后置 `pending_*` | `references/constraints.md` |
| 反馈出现超时或内存类失败，或题面规模大 | 测试 Agent b 建指标基线（耗时/内存/规模曲线）并压测；开发优化热路径，不得改变已裁定语义 | `references/adversarial-testing.md` §3.4 |
| spawn 子 agent 报错 | 报错原文记入 `acceptance_review.md`，再按退化规则执行 | `references/baseline-selection.md` |

### 选做

只在 `references/` 展开，主流程不要求：

- **信息探针**：用零改动或最小改动的一轮判题换证据。要花掉一轮，仅当反馈可见用例明细、本地无法区分假设、剩余轮次富余时使用。→ `references/adversarial-testing.md` §3.1
- **对拍**：用 `pair_compare.py` 比对胜者与落选实现（或新旧版本）的输出，差异点作为语义分歧候选。
- **同题种子交接**：有同题历史结论时并入语义裁决表。→ `references/constraints.md`、`references/adversarial-testing.md`

## 角色与分工

| 角色 | 职责 | 产物 |
|------|------|------|
| 主 agent | 流程状态、并行调度、验收检视、仲裁记录、落盘过程文件（不参与起始的需求分析、设计与实现） | `design.md`、`acceptance_review.md`、`adversarial_review.md` 及各账本 |
| 开发 Agent a1 / a2 | 各自独立完成需求分析、设计、实现 | `reference_impl/race_<a1\|a2>/`（含各自的 `design.md` 与源码）、`RACE_DONE.json` |
| 主线 Agent（择优胜者） | 继续开发、本地回归、修复缺陷 | CODE_DIR 源码 |
| 测试 Agent b | 测试设计 → 生成用例 → 对开发代码做独立黑盒验证 | `reference_impl/tests/`、`test_report.md` |

- 用 Agent 工具 spawn，**类型选 `general-purpose`（禁 `coding-engineer` 等 harness 类型）**；prompt 模板见 `references/agent-prompts.md`。
- **信息隔离**：a1/a2 互不读对方的设计与源码；测试 Agent b 首轮只读题面与 `design.md` 的公共事实，择优后可读合并进来的四表、埋坑预判与语义分歧清单，**始终不读开发源码**，只执行交付入口。
- **退化**：必须实际调用 Agent 工具尝试 spawn 并记录报错，才允许认定「无 subagent」。`seed=single` 仅限提示词显式指定或实测 spawn 报错。

## 过程文件（一律写 ANSWER_ROOT）

| 文件 | 用途 | 写入方 |
|------|------|--------|
| `judge_feedback.md` | 双方通道：判题反馈 + 每轮「题目澄清」章节 | 判题 / 主 agent |
| `design.md` | 首轮公共事实；择优后并入胜者的四表、语义裁决表、埋坑预判、性能目标，以及语义分歧清单；迭代轮增量；开篇记录择优结果 | 主 agent |
| `requirement_review.md` | 题目澄清的详细与历史记录（每轮必写） | 主 agent |
| `reference_impl/` | `race_<a1\|a2>/`（各自的 `design.md` + 源码）、`race_lost_<a1\|a2>/`、`tests/` | a1/a2、b |
| `test_report.md` | 测试设计、用例集、逐用例结果、失败证据 | b |
| `adversarial_review.md` | 缺陷复核往来、仲裁请求与裁定 | 主 agent |
| `acceptance_review.md` | 验收检视与退化声明 | 主 agent |
| `versions/round<N>/`、`versions/best/` | 版本快照 | 主 agent |
| `answer_model.json` / `answer_code_stats.json` | 模型 / 代码量统计 | `record_model.py` / `code_stats.py` |
| `answer_progress.md` / `answer_round_times.md` | 通过数与信息增益 / 每轮耗时 | `progress.py` / 主 agent |
| `answer_experiments.md` | 实验账本（假设 / 预期 / 实际 / verdict） | 主 agent |
| `answer_blockers.md` / `human_assistance.md` | 超时卡点 / 暂停请求 | 主 agent |
| `answer_summary.md` | 答题总结 | 主 agent |

## 主流程

### 步骤 0：目录预检

区分 CODE_DIR（只放源码）与 ANSWER_ROOT（过程文件 + `reference_impl/`）：

```bash
export ANSWER_ROOT="$(python <skill目录>/scripts/resolve_answer_root.py)"   # 未显式设置时
mkdir -p "$ANSWER_ROOT/reference_impl"
```

若解析结果含兄弟任务目录或 `.cac`，改用 CODE_DIR 或显式设置。

### 步骤 1：检查状态并分支

用 `scripts/feedback_status.py` 读写 `judge_feedback.md` 首行元数据（勿手工正则替换）。进入新一轮立即：

```bash
date +%s > "$ANSWER_ROOT/.answer_start_time"                                # 每轮覆盖写
python <skill目录>/scripts/record_model.py --name "<模型名>" --id "<ID>"    # 仅首轮，不可编造
python <skill目录>/scripts/code_stats.py baseline                          # 仅首次实现
```

| 状态 | 去向 |
|------|------|
| 无 `judge_feedback.md` | 步骤 2（首轮） |
| `feedback_ready`，`design.md` 开篇尚无择优记录 | 步骤 2 第 3 条，继续送判另一份或择优 |
| `feedback_ready`，已择优 | 步骤 3（迭代轮） |
| `code_updated` | 人工已给结果则以人工为准落盘；否则步骤 4 第 6 条等待 |
| `pending_*` | 等人工恢复（仅 manual 会出现） |
| `completed` | 步骤 5 |

**停止条件**：全部通过、达到指定轮次、达到时限，三者任一成立即进入步骤 5。`mode=auto` 下没有其他停止理由，禁止置 `pending_*`。

### 步骤 2：首轮

1. **公共事实（主 agent）**：只把不含解读的内容落盘到 `design.md`：题面与框架位置、接口与交付入口、目录约定、禁止改动项；有同题种子一并附上。不写四表，不做语义裁决，不预判坑，这些留给 a1/a2 各自独立完成。
2. **并行 spawn a1、a2、b**：
   - a1/a2 各自独立读题面与框架源码，先在 `reference_impl/race_<a1|a2>/design.md` 落盘四表、语义裁决表、埋坑预判清单，题面给出数据范围时加性能目标，然后才编码。实现要求一次性完整：全部接口、全部路径、收尾，不留桩，目标首轮 ≥85%；按性能目标选数据结构，避免逐元素重复计算。代码从第一版起就满足「代码质量要求」。本地自测后写 `RACE_DONE.json`。
   - 测试 Agent b 只读题面与公共事实，独立设计用例，生成可执行用例到 `reference_impl/tests/`，对先交付的实现黑盒执行，逐用例比对退出码、stdout、磁盘产物，写 `test_report.md`。
3. **送判与择优**（细则见 `references/baseline-selection.md`）：任一实现交付即同步 CODE_DIR 走步骤 4 送判，不等另一份，也不等 b；题目澄清取自所送实现的语义裁决表。同一时刻只有一份在判；冻结期间另一份留在自己的 `race_*` 目录，就绪后占用下一次提交。两份都有判题结果后取通过数高者；通过数相同取 b 测试失败更少者。胜者同步到 CODE_DIR 并成为主线 Agent，落选者移到 `race_lost_<a1|a2>/`，结果记入 `design.md` 开篇。择优可以晚于首轮完成。
4. **合并设计（主 agent，择优后）**：把胜者的四表、语义裁决表、埋坑预判、性能目标并入 `design.md`，作为主线设计。逐条对比 a1、a2 的语义裁决表和 b 的用例期望，凡不一致的条目记入 `design.md` 的「语义分歧清单」，写明各方的解释。这份清单是迭代轮现成的待验证假设。
5. **首轮收尾**：b 按合并后的埋坑预判与语义分歧清单补一轮用例并重测。b 报出的失败用例交主线复核，认可才改，不认可给出题面或裁决表依据。

### 步骤 3：迭代轮

```bash
python <skill目录>/scripts/progress.py record --round N --passed X --total Y
python <skill目录>/scripts/progress.py check --threshold 3
```

1. **记账**：跑上面两条命令，回填上一轮实验 verdict。上一轮改动未让通过数超过历史最佳 → 回到 `versions/best/`。通过数不变但排除了假设，用 `--marker evidence` / `--marker hypothesis-falsified` 记为信息增益。
2. **反馈归因**：每条失败归入「已定位 / 待验证假设 / 未解释」，记下未解释的缺口数；待验证假设优先从语义分歧清单里取；对照 `answer_experiments.md`，已证伪的假设不重试。
3. **查触发表**：命中的项先处理。
4. **写 `design.md` 增量，然后才改代码**：本轮改什么、依据、预期通过数、不升如何回退。
5. **主线改动**：已定位的缺陷可以同轮一起修；不确定的语义假设一轮只翻一个。新增和改动的代码同样满足「代码质量要求」。改完全量跑测试套。
6. 走步骤 4。

### 步骤 4：验收、记录、提交、等待

1. **验收**：
   - 代码质量：跑 `code_complexity.py --cc 10 --nesting 7`，再逐项核对「代码质量要求」中脚本未覆盖的指标；超出上限的先改到达标再提交，只超出目标值的把理由记入 `acceptance_review.md`。
   - 交付件：齐全、`stub/` 与 `main` 未动、无残留文件、`reference_impl/` 与 `versions/` 未混入 CODE_DIR。
   - 在 `acceptance_review.md` 标注本轮是否经过独立测试。
2. **记录**（顺序不可颠倒）：`code_stats.py snapshot` → `answer_experiments.md` 开新节 → 按 `.answer_start_time` 追加 `answer_round_times.md`。
3. **题目澄清**：补齐本轮章节并输出，无新疑问也写「本轮无新增」。manual 阻塞时不提交。
4. **快照**：复制到 `versions/round<N>/`。
5. **提交**：`feedback_status.py set --status code_updated`。此后到判题返回前不改源码、不改快照。
6. **等待**：后台 Python 轮询 + `TaskOutput(block=true)`；勿 Bash `sleep`、勿反复 ScheduleWakeup。输出 `TIMEOUT` 时记入 `answer_blockers.md` 后重新轮询。

```bash
python -c "
import os,time,re,sys
p=os.path.join(os.environ['ANSWER_ROOT'],'judge_feedback.md')
for _ in range(200):
    try:
        s=re.search(r'status=(\w+)',open(p,encoding='utf-8').readline())
        if s and s.group(1)!='code_updated': print(s.group(1)); sys.exit(0)
    except Exception: pass
    time.sleep(30)
print('TIMEOUT')" &
```

### 步骤 5：答题总结

`code_stats.py final && code_stats.py render` 后，运行 `check_status.py` 取各轮耗时，写入 `$ANSWER_ROOT/answer_summary.md`：

```markdown
# 答题总结
## 一、答题过程总结
- 使用模型：<模型名称>（模型 ID: <模型 ID>；来源: <source>）
- 迭代轮次：共 N 轮，最终通过 X/Y 用例

### 各轮耗时
| 轮次 | 本轮耗时 | 累计耗时 |
|------|----------|----------|
| 1 | Xm Ys | Xm Ys |
| 合计 | — | Xm Ys |
```

必写：模型、轮次、代码量（render 四张表）、各轮进展与耗时、关键修复、回归事件、停滞期处理、**自决取舍清单**（决定 / 备选 / 理由）、最终状态；二、题目建议。**满分（`passed==total`）时必写 `### 满分关键因素与经验`**（因素 / 做法 / 证据，禁空话）；未满分不写。停滞期总结须以最终轮数据重写。结尾核对过程文件齐全。

## 代码质量要求

适用于本次答题编写或修改的全部源码；`stub/`、`main` 等不可改动的代码不计。从首轮第一版起就按此写，不留到最后集中重构。

| 层级 | 指标 | 要求 |
|------|------|------|
| 函数 | 有效代码行数（NLOC） | ≤ 50 |
| 函数 | 圈复杂度（CC） | ≤ 20，目标 ≤ 10 |
| 函数 | 控制流嵌套深度 | ≤ 7 |
| 函数 | 参数个数 | ≤ 5 |
| 重复 | 重复代码块（文件内与跨文件） | 不出现 ≥ 10 行的重复 |
| 错误处理 | 异常分支 | 显式处理或上报，不留空 catch / except |
| 文件 | 单文件行数 | 目标 ≤ 500，上限 800，任何情况不超过 2000 |
| 类 | 单个类规模 | ≤ 500 行且方法数 ≤ 25，职责单一 |
| 组织方式 | 自由函数占比 | < 80%，优先用类组织代码 |

- spawn a1/a2 以及把任务交给主线 Agent 时，把这张表原样写进 prompt。
- 为达标而做的重构不改变行为，改完全量跑测试套。纯重构不受「不升即回退」约束：通过数不降即保留，下降按回归保护处理。
- 性能优化不是超标的理由：热路径过长或过深时拆成辅助函数。

## 红线（完整口径见 `references/constraints.md`）

- 过程文件只写 ANSWER_ROOT，源码只写 CODE_DIR；不改 `stub/`、`main`，不访问 `judge/`。
- 先落盘设计再改源码：首轮 a1/a2 写各自的 `race_*/design.md`，迭代轮写 `design.md` 增量。
- 首次实现必经起始基线择优：a1/a2 从需求分析起就各自独立，两份都要送判比较。
- 仅当本轮实现、验收、快照都完成后才置 `code_updated`；置后冻结到判题返回。
- `mode=auto` 不暂停；每轮题目澄清必写。
- 测试 Agent b 不读开发源码，也不改 CODE_DIR。
- 提交的代码不超出「代码质量要求」的任何上限。

## 辅助脚本（`<skill目录>/scripts/`）

| 脚本 | 作用 |
|------|------|
| `resolve_answer_root.py` / `record_model.py` | 解析 ANSWER_ROOT / 记录答题模型 |
| `feedback_status.py` | 容错读写反馈元数据 |
| `progress.py` | 通过数与信息增益记录、无进展检测 |
| `code_stats.py` | 代码量：`baseline` / `snapshot` / `final` / `render` |
| `code_complexity.py` | 圈复杂度与嵌套深度（代码质量的其余指标不在其覆盖范围内） |
| `pair_compare.py` | 选做：比对两份输出目录生成差异报告；0=一致 1=差异 2=错误 |
| `check_status.py` | 自查：轮次、状态、模型、耗时、代码量、独立测试与仲裁产物；退出码 3=暂停/待裁定 |

## 参考资源

- `references/baseline-selection.md` — 起始基线择优步骤、spawn 约定与退化规则
- `references/constraints.md` — 严格约束与方法细则（隔离 / 模式 / 单变量 / 探针 / 停滞期 / 种子交接 / 状态与冻结）
- `references/adversarial-testing.md` — 独立测试验证 §1、回归保护 §2、逆向出题人思维 §3（信息探针 §3.1、性能压测 §3.4）、停滞期协议 §4、种子交接、人工介入接口
- `references/agent-prompts.md` — 开发与测试 Agent 人设模板、缺陷复核协议、仲裁请求模板

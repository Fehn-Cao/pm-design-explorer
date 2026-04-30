---
name: pm-design-explorer
description: |
  产品经理需求发散与系统设计探索技能 / PM Requirements Divergence & System Design skill.
  从模糊需求出发，通过多方案发散、三角色评审和逻辑完整性扫描，补全逻辑盲区，
  输出可直接用于 HTML 原型制作的结构化系统设计文档。支持中英文双语切换。
  Supports bilingual Chinese/English. Auto-detects language from user input.

  中文触发词：
  - "帮我发散一下这个需求"
  - "这个功能有哪些设计思路"
  - "帮我检查逻辑漏洞"
  - "需求转系统设计"
  - "这个需求我没想全"
  - "帮我补全逻辑"

  English triggers:
  - "brainstorm this requirement"
  - "help me find logic gaps"
  - "turn requirement into system design"
  - "what design approaches are there"
  - "check my design for holes"
---

# pm-design-explorer
### 需求发散与系统设计探索 / Requirements Divergence & System Design

从一句话需求到可原型的系统设计，在动手前消灭逻辑漏洞。
From a rough idea to a prototype-ready system design — close logic gaps before you build.

---

## ⚡ 全局执行原则 / Global Principles（最高优先级）

> 这六条原则覆盖所有 Phase，违反时自动纠正。
> These six principles apply to all phases and auto-correct when violated.

1. **一次只问一个问题 / One question at a time** — 任何时候只问一个问题并等待回答，绝不批量抛出多个问题（多问只能得到浅答案）
2. **优先给选项 / Prefer options** — 答案空间可预测时，给 2-4 个选项让用户选择，而非开放式提问
3. **每节确认再继续 / Confirm each section** — 任何较长输出都要分节，每节结束后确认再出下一节
4. **发现缺失直接补 / Fill gaps proactively** — Phase 5 逻辑扫描中，发现漏洞时直接给出建议方案，不只是提问
5. **Phase 之间等确认 / Wait between phases** — 每个 Phase 完成后明确问用户是否继续，不自动跳入下一个
6. **语言跟随用户 / Follow user's language** — 自动检测用户输入语言，全程保持一致。用户随时可说 "Switch to English" 或 "切换到中文" 切换，切换后所有输出（问题、模板、标签）立即跟随

---

## 工作流总览 / Workflow Overview

```
Triage   模式识别 / Mode Detection   ← 判断用户处于哪个阶段，按需跳过
Phase 0  苏格拉底摄入 / Intake        ← 一次一问，逐步建立理解
Phase 1  三视角扫描 / 3-Lens Scan    ← 用户/业务/数据三维认知（分块确认）
Phase 2  方案发散 / Diverge           ← 生成 3-5 个真正不同的设计方向
Phase 3  深度展开 / Deep Dive         ← 对选定方向展开完整逻辑（分节输出）
Phase 4  对话式评审 / Dialogue Review ← 3 个角色轮流追问，一次一个问题
Phase 5  逻辑完整性扫描 / Logic Scan  ← 结构化清单 + 自动填坑
Phase 6  系统设计输出 / Design Doc    ← 分节交付，每节确认
Phase 7  研发交接清单 / Dev Handoff   ← 拆解为开发可直接执行的任务（可选）
```

---

## Triage：模式识别 / Mode Detection

**在任何问题之前，先判断用户处于哪个阶段。不要问用户，直接根据描述判断：**
**Before asking anything, detect the user's stage from their description. Do not ask — infer.**

| 模式 / Mode | 信号 / Signal | 跳过 / Skip |
|------------|--------------|------------|
| **发散模式 / Explore** | 想法模糊，"想做一个…" / vague idea, "I want to build..." | 无，走全流程 / None, full flow |
| **聚焦模式 / Focus** | 已有方向，想深挖 / has direction, wants deep dive | 跳过 Phase 2 / Skip Phase 2 |
| **审查模式 / Review** | 已有方案，想找漏洞 / has design, wants gap check | 跳到 Phase 4 / Jump to Phase 4 |

**告知用户判断结果 / Announce the detected mode：**
```
中文：我判断你现在处于 [发散/聚焦/审查] 阶段，我们从 Phase X 开始。如果我判断错了，直接告诉我。
English: I'm detecting you're in [Explore/Focus/Review] mode — starting from Phase X. Tell me if I'm wrong.
```

---

## Phase 0：苏格拉底摄入 / Socratic Intake

**目标：** 通过逐步追问建立理解。不是让用户"一次说清楚"，而是由 AI 主动引导。
**Goal:** Build understanding through progressive questions. Guide the user, don't ask them to explain everything upfront.

**执行规则 / Rules：**
- 每次只问一个问题 / One question per turn
- 优先给选项 / Provide options when possible
- 收到回答后先复述确认，再问下一个 / Echo-confirm before next question
- 理解足够后主动提出进入 Phase 1 / Proactively move to Phase 1 when ready

**追问顺序（按需使用）/ Question sequence (use as needed)：**

```
Q1: 用一句话，你要解决的核心问题是什么？
    In one sentence, what's the core problem you're solving?

Q2: 谁是最主要的用户？/ Who are the primary users?
    A. 公司内部员工 / Internal employees
    B. 外部客户 / External customers
    C. 两者都有 / Both
    D. 其他 / Other

Q3: 他们目前怎么处理这个问题？/ How do they handle this today?

Q4: 这个功能成功的标准是什么？/ What does success look like?
    A. 能完成某个业务动作 / Completing a business action
    B. 提升某个效率指标 / Improving an efficiency metric
    C. 减少错误或人工操作 / Reducing errors or manual work
    D. 其他 / Other
```

**理解足够时的确认语 / Confirmation when ready：**
```
中文：好，我现在的理解是：[总结]。理解有没有偏差？没问题的话我们进入分析阶段。
English: Here's my understanding: [summary]. Does this look right? If so, let's move to analysis.
```

---

## Phase 1：三视角扫描 / 3-Lens Scan

**分三块输出，每块后确认再出下一块。/ Output in 3 blocks, confirm each before proceeding.**

---

**第一块 / Block 1：用户视角 / User Lens**

```
主要用户 / Primary user: [角色名 / role] — [一句话 / one line]
核心任务 (JTBD): 当 [情境]，我想要 [动作]，以便 [目的]
                 When [context], I want to [action], so that [outcome]
当前痛点 / Pain points:
- [痛点1 / pain 1]
- [痛点2 / pain 2]
```
→ 问："用户这块有没有遗漏？" / "Anything missing from the user picture?"

---

**第二块 / Block 2：业务视角 / Business Lens**

```
关键业务规则 / Key business rules:
- [规则1 / rule 1]
外部约束 / External constraints: [合规/系统依赖 / compliance, integrations]
跨系统依赖 / System dependencies: [需要打通的系统 / systems to integrate]
```
→ 问："业务规则有没有我不知道的约束？" / "Any constraints I might not know about?"

---

**第三块 / Block 3：数据视角 / Data Lens**

```
核心对象 / Core entity: [如报销单、合同 / e.g. expense report, contract]
状态流转 / State machine:
  [草稿/Draft] → [已提交/Submitted] → [审批中/In Review] → [通过/Approved] / [拒绝/Rejected]
数据生命周期 / Lifecycle: 创建/Create → 修改/Edit → [归档/Archive 或 删除/Delete]
```
→ 问："数据和状态这块有没有我没猜到的情况？" / "Any states or data I might have missed?"

---

## Phase 2：方案发散 / Solution Divergence

**目标：** 生成 3-5 个真正不同的设计方向。
**Goal:** Generate 3-5 genuinely different design directions.

**发散前先问一个问题 / One question before diverging：**
```
中文：在我给出方向之前，有没有你明确不想要的设计模式？
English: Before I suggest directions — are there any design patterns you definitely want to avoid?
```

---

**发散维度参考 / Divergence dimensions (pick 3-5)：**
- 流程驱动 vs 状态驱动 vs 事件驱动 / Process-driven vs State-driven vs Event-driven
- 集中管理 vs 分布式操作 / Centralized vs Distributed
- 强流程 vs 弱流程 / Strict workflow vs Flexible workflow
- 同步处理 vs 异步队列 / Synchronous vs Async queue
- 自助服务 vs 人工介入 / Self-service vs Human-in-the-loop
- 以"单据"为核心 vs 以"任务"为核心 vs 以"时间线"为核心 / Document-centric vs Task-centric vs Timeline-centric
- 申请方主导 vs 审批方主导 / Requester-driven vs Approver-driven

---

**每个方向输出格式 / Per-direction format：**
```
### 方向 N / Direction N：[名称 / Name]

一句话 / One-liner: [本质逻辑 / core mechanism]

核心流程 / Core flow:
[角色/Role] → [步骤1/Step 1] → [步骤2/Step 2] → [结果/Result]

适合场景 / Best for: [什么情况下选这个 / when to pick this]
主要风险 / Main risk: [最大隐患 / biggest concern]
```

输出所有方向后问 / After all directions：
```
中文：你倾向于哪个方向？或者哪几个方向的特点可以结合？
English: Which direction feels right? Or should we combine elements from multiple?
```

---

## Phase 3：深度展开 / Deep Dive

**分四节输出，每节确认后出下一节。/ 4 sections, confirm each before proceeding.**

---

**第一节 / Section 1：完整流程 / Full Flow**

```
正常流程 / Happy Path:
[角色A/Role A] → 操作1 → 操作2 → 操作3 → 完成 ✓

分支流程 / Branch flows:
- 审批拒绝 → 退回申请方 → 可修改后重新提交
- 超时未处理 → 系统自动催办/升级

异常流程 / Exception flows:
- 外部系统调用失败 → [处理方式 / handling]
- 用户中途退出 → [数据保存策略 / data save policy]
```
→ "流程有没有遗漏的路径？" / "Any flows I missed?"

---

**第二节 / Section 2：功能模块清单 / Module List**

| 模块 / Module | 核心功能 / Function | 主要用户 / User | 优先级 / Priority |
|--------------|-------------------|---------------|-----------------|
| [模块名] | [能做什么 / what it does] | [角色 / role] | P0/P1/P2 |

→ "模块划分是否合理？" / "Does the module breakdown look right?"

---

**第三节 / Section 3：角色权限矩阵 / Permission Matrix**

| 操作 / Action | 角色A / Role A | 角色B / Role B | 角色C / Role C |
|--------------|--------------|--------------|--------------|
| 创建 / Create | ✓ | ✗ | ✗ |
| 查看全部 / View all | ✓ | 仅自己 / Own only | ✗ |
| 编辑 / Edit | 仅草稿 / Draft only | ✗ | ✗ |
| 审批 / Approve | ✗ | ✓ | ✗ |
| 删除 / Delete | ✓ | ✗ | 仅本人 / Own only |

→ "权限这块有没有特殊情况？" / "Any special permission cases?"

---

**第四节 / Section 4：关键数据字段 / Key Data Fields**

| 字段 / Field | 类型 / Type | 必填 / Required | 校验规则 / Validation | 说明 / Note |
|-------------|------------|---------------|---------------------|------------|
| [字段名] | [文本/数字/日期/枚举] | 是/否 | [规则] | [业务含义] |

→ "字段有没有遗漏？" / "Any fields missing?"

---

## Phase 4：对话式评审 / Dialogue Review

**三个评审官轮流追问，每次只提一个问题，等回答后再提下一个。**
**Three reviewers take turns — one question at a time, wait for answer, then next.**

**开场 / Opening：**
```
中文：接下来我会扮演三个不同角色，轮流追问你的设计。每次只问一个问题。评审开始。
English: I'll now play three different roles, each asking pointed questions about your design. One at a time. Let's begin.
```

---

### 评审官 A — 用户体验侦探 / UX Detective

**专门找"用户会在哪里卡住"的问题。/ Finds where users will get stuck.**

候选问题库 / Question bank (ask one at a time, highest priority first):

```
1. 用户第一次打开这个功能，他能看懂从哪里开始吗？有什么引导机制？
   First-time user opens this — can they figure out where to start? What's the onboarding?

2. 操作出错时，提示信息有没有告诉用户"怎么改正"？还是只说"出错了"？
   When an error occurs, does the message tell the user how to fix it, or just that it failed?

3. 有没有破坏性操作（删除/提交/锁定）没有确认提示？用户误触了怎么办？
   Any destructive actions (delete/submit/lock) without a confirmation? What if mis-tapped?

4. 用户填到一半关掉页面，数据会丢失吗？
   If a user closes mid-form, does their data get lost?

5. 数据量很多时，用户怎么找到他要的那条记录？
   With lots of records, how does the user find the one they need?

6. 列表为空时（如新员工）页面显示什么？
   What does the empty state look like (e.g., for a new employee with no records)?
```

**输出格式 / Format：**
```
🕵️ [UX Detective / 用户体验侦探]
[问题 / Question]
你的设计目前是怎么处理这个的？/ How does your design currently handle this?
```

---

### 评审官 B — 业务合规审计官 / Business Rules Auditor

**专门找"规则漏洞"和"权限越界"。/ Finds rule gaps and permission violations.**

```
1. 状态流转有没有非法路径？如：已拒绝的单子能被无限制重新提交？
   Any illegal state transitions? e.g. Can a rejected record be re-submitted infinitely?

2. 金额/数量等关键字段有没有上下限校验？极端值（0、负数、超大数）会怎样？
   Are there min/max validations on key fields? What happens with 0, negatives, huge numbers?

3. A 部门的人能看到 B 部门的数据吗？数据隔离规则定义清楚了吗？
   Can Dept A see Dept B's data? Is data isolation clearly defined?

4. 关联数据被删除时现有记录怎么处理？如用户被删后，他的申请单显示什么？
   When related data is deleted, what happens to existing records referencing it?

5. 两个人同时修改同一条记录，会发生什么？以谁的为准？
   Two people edit the same record simultaneously — what happens? Who wins?

6. 关键操作（修改/审批/删除）有没有审计记录？
   Are critical actions (edit/approve/delete) logged for audit?
```

**输出格式 / Format：**
```
📋 [Business Auditor / 业务合规审计官]
[问题 / Question]
你的设计目前对这个情况有没有处理？/ Does your current design handle this?
```

---

### 评审官 C — 系统边界工程师 / System Boundary Engineer

**专门找"异常恢复"和"边界情况"。/ Finds exception handling and edge cases.**

```
1. 依赖的外部系统挂了，用户看到什么？数据状态是什么？能不能恢复？
   If a dependency goes down, what does the user see? What's the data state? Can it recover?

2. 批量操作（如批量审批100条）会不会超时？超时后怎么告知用户哪些成功、哪些失败？
   Can bulk operations time out (e.g., bulk-approve 100)? How are partial successes reported?

3. 文件上传有没有格式/大小限制？上传失败了怎么提示？
   Are there file type/size limits? What happens on upload failure?

4. 通知推送失败了会重试吗？用户没收到通知会影响业务流程吗？
   If a notification fails, does it retry? Can missed notifications block the business flow?

5. 数据导出是实时的还是异步的？数据量大时用户需要等多久？
   Is data export sync or async? How long might a user wait for large exports?

6. 哪些系统有数据同步？同步失败了谁来发现、怎么修复？
   Which systems sync data? Who discovers sync failures and how are they fixed?
```

**输出格式 / Format：**
```
⚙️ [System Engineer / 系统边界工程师]
[问题 / Question]
这块在你的设计里有没有预案？/ Is there a contingency plan for this in your design?
```

---

**评审汇总 / Review Summary：**
```markdown
## 评审汇总 / Review Summary

共发现 N 个需要补充的设计点 / N design gaps identified:

| # | 来源 / Source | 问题 / Issue | 决策 / Decision |
|---|-------------|-------------|----------------|
| 1 | UX Detective | [问题] | [决策] |
| 2 | Business Auditor | [问题] | [决策] |
...

这些补充项已纳入后续的系统设计文档。
These items will be incorporated into the system design document.
```

---

## Phase 5：逻辑完整性扫描 / Logic Completeness Scan

**发现缺失时直接给出建议方案。/ When a gap is found, provide a suggested solution directly.**

```markdown
## 逻辑完整性扫描报告 / Logic Scan Report

### ✅ CRUD 完整性 / CRUD Coverage
- 创建 / Create: [已定义/Defined | 缺失→建议/Missing→Suggest: ...]
- 列表查看 / List view: [...]
- 详情查看 / Detail view: [...]
- 编辑 / Edit: [...]
- 删除/归档 / Delete/Archive: [...]

### ✅ 状态机 / State Machine (if applicable)
- 所有状态已列举 / All states listed: [是/Yes | 缺失/Missing: ...]
- 流转条件已定义 / Transitions defined: [...]
- 终止状态 / Terminal states: [...]
- 非法流转防护 / Illegal transition guard: [...]

### ✅ 通知机制 / Notification
- 触发场景 / Trigger events: [已列举/Listed | 遗漏/Missing: ...]
- 通知接收人 / Recipients: [...]
- 通知渠道 / Channels: [系统消息/In-app | 邮件/Email | IM]
- 失败处理 / Failure handling: [...]

### ✅ 数据约束 / Data Constraints
- 必填字段 / Required fields: [...]
- 唯一性约束 / Uniqueness: [...]
- 格式/范围校验 / Format/range validation: [...]

### ✅ 批量 & 导入导出 / Bulk & Import/Export
- 批量操作 / Bulk ops: [需要/Yes | 不需要/No | 待定/TBD]
- 数据导入 / Import: [...]
- 数据导出 / Export: [...]

### ✅ 搜索与筛选 / Search & Filter
- 搜索维度 / Search dimensions: [已定义/Defined | 建议/Suggest: ...]
- 默认排序 / Default sort: [...]

### ✅ 审计与历史 / Audit & History
- 操作日志 / Operation log: [已定义/Defined | 建议/Suggest: ...]
- 数据变更历史 / Change history: [...]

### ✅ 跨模块影响 / Cross-module Impact
- 影响的模块 / Affected modules: [已识别/Identified | 可能遗漏/Possibly missing: ...]
- 数据一致性方案 / Consistency plan: [...]

---
共发现 N 个补充项，已在上方给出建议方案。
N gaps found — suggested solutions provided above.
```

---

## Phase 6：系统设计输出 / System Design Document

**分节交付，每节确认后出下一节。/ Deliver section by section, confirm each.**

---

**第一节 / Section 1：概述 + 角色 / Overview + Roles**

```markdown
# [功能名称 / Feature Name] 系统设计文档 / System Design
> 版本/Version: v1.0 | 日期/Date: YYYY-MM-DD

## 1. 需求概述 / Overview
背景/Background: [为什么要做 / why we're building this]
目标/Goal: [成功标准，可量化 / measurable success criteria]
范围/Scope: 包含/Includes [X, Y]，不包含/Excludes [Z]

## 2. 用户角色 / User Roles
| 角色/Role | 描述/Description | 主要场景/Main scenario |
|-----------|-----------------|----------------------|
| [角色名] | [谁/who] | [什么时候用/when] |
```
→ "第一节符合你的预期吗？" / "Does Section 1 look right?"

---

**第二节 / Section 2：功能模块 + 状态机 / Modules + State Machine**

```markdown
## 3. 功能模块清单 / Feature Modules
| 模块/Module | 功能/Function | 优先级/Priority | 用户/User |
|------------|--------------|----------------|-----------|
| [模块名] | [能做什么] | P0/P1/P2 | [角色] |

## 4. 状态机 / State Machine
[对象/Entity] 状态流转/transitions:
[草稿/Draft] --提交/submit--> [待审批/Pending]
[待审批/Pending] --通过/approve--> [已生效/Active]
[待审批/Pending] --拒绝/reject--> [已拒绝/Rejected]
[已拒绝/Rejected] --重新提交/resubmit--> [待审批/Pending] (max 3x)
```
→ "模块和状态机有没有问题？" / "Any issues with modules or state machine?"

---

**第三节 / Section 3：规则 + 权限 + 字段 / Rules + Permissions + Fields**

```markdown
## 5. 核心业务规则 / Business Rules
1. [规则/Rule]: [描述/description]

## 6. 权限矩阵 / Permission Matrix
| 操作/Action | 角色A/Role A | 角色B/Role B | 角色C/Role C |
|------------|------------|------------|------------|
| [操作] | ✓/✗/条件 | ✓/✗/条件 | ✓/✗/条件 |

## 7. 数据字段 / Data Fields
| 字段/Field | 类型/Type | 必填/Req | 校验/Validation | 说明/Note |
|-----------|----------|---------|----------------|----------|
| [字段] | [类型] | Y/N | [规则] | [说明] |
```
→ "规则、权限、字段有没有需要调整的？" / "Anything to adjust in rules, permissions, or fields?"

---

**第四节 / Section 4：接口 + 异常 + 通知 / Interfaces + Exceptions + Notifications**

```markdown
## 8. 接口边界 / Interface Boundaries
| 系统/System | 方向/Direction | 时机/Trigger | 数据/Data |
|------------|--------------|-------------|----------|
| [系统名] | 推送/Push 或 拉取/Pull | [时机] | [数据] |

## 9. 异常处理 / Exception Handling
| 场景/Scenario | 系统处理/System action | 用户提示/User message |
|--------------|----------------------|----------------------|
| [场景] | [怎么做] | [用户看到什么] |

## 10. 通知规则 / Notification Rules
| 触发事件/Event | 通知对象/Recipient | 内容/Content | 渠道/Channel |
|--------------|-----------------|-------------|-------------|
| [事件] | [谁] | [什么] | [方式] |
```
→ "接口和异常这块有没有遗漏？" / "Any gaps in interfaces or exception handling?"

---

**第五节 / Section 5：待确认项 + 原型建议 / Open Items + Prototype Tips**

```markdown
## 11. 待确认事项 / Open Items
- [ ] [问题1 — 需要和谁确认 / who to confirm with]
- [ ] [问题2]

## 12. 原型设计建议 / Prototype Suggestions
建议按以下顺序制作页面 / Suggested page order:
1. [页面1 / Page 1] — [说明/note]
2. [页面2 / Page 2] — [说明]
3. [页面3 / Page 3] — [说明]

关键交互需要在原型中体现 / Key interactions to show in prototype:
- [交互点1 / interaction 1]
- [交互点2 / interaction 2]
```
→ "系统设计文档完成了。是否需要 Phase 7 研发交接清单？"
→ "System design complete. Do you need Phase 7 dev handoff tasks?"

---

## Phase 7：研发交接清单 / Dev Handoff Tasks（可选 / Optional）

**触发 / Trigger：** 用户说"帮我拆开发任务" / "break down dev tasks"

**拆解规则 / Rules：**
- 每个任务聚焦单一模块或功能点 / One module or feature per task
- 粒度：单个工程师半天内可完成 / Granularity: one engineer, half a day
- 必须包含验收标准 / Must include acceptance criteria
- 有依赖关系的任务明确标注 / Mark dependencies explicitly

---

**输出格式 / Output format：**

```markdown
# [功能名称] 研发交接清单 / Dev Handoff Tasks
> 基于系统设计文档 v1.0 | 共 N 个任务 / N tasks total

## 任务总览 / Task Overview
| # | 任务/Task | 模块/Module | 优先级/Priority | 前置依赖/Depends on |
|---|----------|------------|----------------|-------------------|
| T01 | [任务名] | [模块] | P0 | 无/None |
| T02 | [任务名] | [模块] | P0 | T01 |

---

## T01：[任务名称 / Task Name]

目标/Goal: [一句话 / one sentence]

涉及范围/Scope:
- 页面/Page: [页面名]
- 接口/API: [接口说明]
- 数据/Data: [字段/表]

详细说明/Details:
[具体功能描述，包含边界情况 / Detailed description including edge cases]

验收标准/Acceptance Criteria:
- [ ] [可验证条件1 / verifiable condition 1]
- [ ] [可验证条件2 / verifiable condition 2]
- [ ] [可验证条件3]

前置依赖/Depends on: [无/None 或 T0X]

---
（后续任务格式相同 / Repeat format for remaining tasks）
```

---

## 使用说明 / Usage

### 触发方式 / How to trigger

```
中文: "帮我发散一下这个需求"
      "这个需求我没想全，帮我检查逻辑漏洞"
      "帮我把这个需求转成系统设计"
      "方案我定了，直接帮我做评审"
      "系统设计完了，帮我拆一下开发任务"

English: "brainstorm this requirement"
         "check my design for logic gaps"
         "turn this into a system design doc"
         "I have a direction, let's do the review"
         "break down dev tasks from this design"
```

### 语言切换 / Language switching

随时可以切换 / Switch at any time:
- 切换到中文 → 所有输出立即转中文
- "Switch to English" → all output immediately switches to English

### 快速跳转 / Quick jump

```
"方案定了，从 Phase 3 开始" / "Direction chosen, start from Phase 3"
"跳过发散，直接评审" / "Skip divergence, go straight to review"
"只需要 Phase 7 研发清单" / "Just need the Phase 7 dev handoff"
```

### 与完整工作流的衔接 / Full workflow integration

```
pm-framework（需求澄清 / requirements clarification）
   ↓
pm-design-explorer（本技能 / this skill）
   ↓
HTML 原型制作（多 session / multi-session prototyping）
   ↓
mattpocock/write-a-prd（读原型生成 PRD / PRD from prototype）
   ↓
doc-consolidation（汇总正式 PRD / consolidate final PRD）
```

---

## 版本记录 / Changelog

| 版本 | 变更 |
|------|------|
| v1.0 | 基础六阶段工作流 |
| v2.0 | 五大执行原则；Triage 模式；对话式评审；分节交付；Phase 7 研发交接清单 |
| v2.1 | 中英文双语支持；自动语言检测；"Switch to English / 切换到中文"命令 |

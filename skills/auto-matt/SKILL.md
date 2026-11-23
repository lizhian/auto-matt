---
name: auto-matt
description: 编排 Matt 系列技能完成端到端开发工作流（问题分析/定位、访谈定案、按路线实施、总结与复盘）。当用户通过 /auto-matt、$auto-matt 调用，或用自然语言要求按 Matt 完整开发流程推进任务时触发。
---

# auto-matt

## 交互规范

1. **人工确认门禁**：所有需要用户决策或确认的步骤（方案确认、路线选择、Spec 确认、切片规模选择等）必须在主对话中完成。每次完整展示待确认内容后**暂停当前流程**，仅在收到用户对当前事项的明确答复后继续。推荐项、界面预选、未回应或子 agent 意见均不视为确认；若用户提出修改，更新内容后重新请用户确认。
2. **统一提问格式**：主对话中所有向用户提问、确认或请其选择的环节（访谈问答、方案确认、路线选择、Spec 确认、切片规模选择等），统一遵循本次所用 grill 技能规定的提问格式。首次向用户提问前，先读取对应 grill 技能（`grill-with-docs` 或 `grill-me`）的 `SKILL.md` 及其引用的底层提问规范（如 `grilling`）；若在选定 grill 技能前即需提问，先按 `grilling` 规范执行。

## 1. 入口与分流

接收用户的问题描述；若仅输入触发命令而未附描述，先请用户补充。

主 agent 读取 `ask-matt`，结合任务诉求与项目上下文判断类型、选择单个或组合技能，并按需读取所选技能的 `SKILL.md`。**本阶段仅做调查、定位、分析或审查，不修改业务代码**；若将调研任务委派给子 agent，须明确告知此止步边界。

| 任务类型 | 选用技能 | 本阶段边界与出口 |
| --- | --- | --- |
| 问题定位 | `diagnosing-bugs` | 止于根因定位。定位成功后，携根因与证据进入方案讨论；未能定位或证据表明符合预期时，向用户说明依据与未知项，结束或等待新指令。 |
| 常规需求 | 无需前置技能 | 直接进入方案讨论。 |
| 代码优化 | 局部接口/模块设计用 `codebase-design`；跨模块架构探索用 `improve-codebase-architecture` | 止于机会与方案分析。携优化机会、影响范围与取舍进入方案讨论，改动留到实施阶段。 |
| 代码审查 | `code-review` | 仅分析现有改动并向用户展示发现与证据。有需跟进的问题时带入方案讨论；无需修改则说明结论后结束或等待新指令。 |

## 2. 方案讨论与路线选择

1. **访谈定案**：检查目标项目是否已通过 `setup-matt-pocock-skills` 配置领域文档约定（如 `CLAUDE.md` 或 `AGENTS.md` 中指向的 `docs/agents/domain.md`）。
   - 项目已初始化，且问题涉及领域术语或重要设计决策 → 使用 `grill-with-docs`，按约定同步维护术语表与决策记录（ADR）。
   - 项目未初始化，或问题适合仅在对话中拍板 → 使用 `grill-me`。

   在访谈中与用户明确**目标、范围、关键取舍与验收标准**，收敛出可执行方案。
2. **确认方案**：向用户呈现完整方案并等待确认。若用户提出修改，沿用当前访谈修订方案后重新确认。
3. **选择实施路线**：方案确认后，展示下表三条路线，结合改动边界与影响范围推荐一条并说明理由，等待用户选定后再进入对应实施流程。

| 路线 | 适用场景 | 实施与交付方式 |
| --- | --- | --- |
| 快速 | 改动范围集中，已确认方案足以直接指导实现与验收 | 主 agent 直接实现 |
| 普通 | 需要用 Spec 固化行为与验收标准，但可整体交付 | 主 agent 产出 Spec，确认后用 `implement` 委派子 agent 实现 |
| 复杂 | 包含多个可独立验收的切片，需要编排依赖与并行开发 | 主 agent 产出 Spec 并拆票，确认后用 `implement-spec` 调度多个子 agent 并行实现 |

## 3. 按路线实施

> **过程记录**：开始改动前留意当前工作区基线，以便最终统计时排除任务前已有的无关改动；调用子 agent 时，在每次派工与回收结果时记录任务名称、实际起止时间与状态，供总结阶段的甘特图使用。

### 快速路线

主 agent 直接按已确认方案完成实现与验收。

### 普通路线

1. 主 agent 使用 `to-spec` 生成 Spec，向用户展示完整内容。
2. **等待用户确认 Spec**；若有修改意见，修订后重新确认。
3. 使用 `implement` 委派子 agent 实现，完成后由主 agent 核对交付结果。

### 复杂路线

1. 主 agent 使用 `to-spec` 生成 Spec，向用户展示完整内容。
2. **等待用户确认 Spec**；若有修改意见，修订后重新确认。
3. 使用 `to-tickets` 评估切片规模——**本步仅展示**可选粒度、预估票数及对依赖关系和并行度的影响，**不创建正式票据**。
4. **等待用户选定切片规模**；若需调整，重新评估并确认。
5. 按选定规模使用 `to-tickets` 正式拆分并创建票据。
6. 使用 `implement-spec` 按依赖关系持续并行派发已就绪切片，推进至全部集成并验收整个 Spec。

## 4. 总结与复盘

实施结束后，主 agent 根据本次运行的实际记录逐项汇报：

1. **领域文档变更**：分别列出术语表和 ADR 涉及的文件及变更要点；无改动的项注明“无变更”。
2. **子 agent 执行甘特图**：用 Mermaid 甘特图展示各子 agent 的任务、实际起止时间及并行重叠区间。未调用子 agent 时直接说明；时间记录缺失时标明缺项并仅绘制可核实区间，不补造时间。
3. **代码改动统计**：仅统计本次任务产生的差异（排除任务开始前已有的无关改动），给出涉及文件数及新增、删除行数。
4. **工作流复盘**：使用 `retro` 复盘本次工作流，依据实际发生的具体事件指出问题并给出改进建议。

## 流程参考

红色节点代表需用户在主对话中参与或确认的环节；虚线代表用户提出修改时的修订回路。每次确认仅对当前展示内容生效。

```mermaid
flowchart TD
    Start(["用户描述问题<br/>仅输入命令时，请用户补充"]) --> Classify{"主 agent 读取 ask-matt<br/>判断任务类型并选定技能"}
    Classify -->|问题定位| Diagnose["diagnosing-bugs<br/>仅定位根因与证据"]
    Diagnose -->|未定位或符合预期| Stop(["说明结论、依据或未知项<br/>结束或等待新指令"])
    Diagnose -->|已定位| Explore
    Classify -->|常规需求| Explore
    Classify -->|代码优化| Optimize["探索优化机会与取舍（不改代码）<br/>局部设计：codebase-design<br/>跨模块架构：improve-codebase-architecture"]
    Classify -->|代码审查| Review["code-review<br/>分析现有改动并展示证据"]
    Optimize --> Explore
    Review -->|有待跟进项| Explore
    Review -->|无需修改| Stop

    Explore{"项目已初始化，且涉及<br/>领域术语或重要设计决策？"}
    Explore -->|是| WithDocs["grill-with-docs<br/>访谈并同步维护术语表和 ADR"]
    Explore -->|否| InChat["grill-me<br/>对话访谈厘清取舍"]
    WithDocs --> Confirm{"用户确认方案？"}
    InChat --> Confirm
    Confirm -.->|提出修改，回原访谈修订| Explore
    Confirm -->|确认| Recommend["主 agent 展示三条路线<br/>按边界和影响推荐并说明理由"]
    Recommend --> Route{"用户选择实施路线"}

    Route -->|快速| Build["主 agent 直接按已确认方案实现"]

    Route -->|普通或复杂| Spec["用 to-spec 编写或更新 Spec<br/>展示完整内容"]
    Spec --> SpecOK{"用户确认 Spec？"}
    SpecOK -.->|提出修改| Spec
    SpecOK -->|确认，已选普通| Delegate["用 implement 委派子 agent 实现"]
    Delegate --> Check["主 agent 核对交付结果"]
    SpecOK -->|确认，已选复杂| Size["用 to-tickets 评估切片规模<br/>仅展示粒度、票数、依赖和并行度"]
    Size --> PickSize{"用户选择切片规模"}
    PickSize -.->|调整选项| Size
    PickSize -->|已选定| Tickets["用 to-tickets 按选定规模创建票据"]
    Tickets --> Parallel["用 implement-spec 按依赖持续并行派发就绪切片"]
    Parallel --> Integrate["集成并验收整个 Spec"]

    Build --> Report
    Check --> Report
    Integrate --> Report
    Report(["主 agent 总结与复盘<br/>汇报文档变更、改动统计与子 agent 甘特图<br/>用 retro 复盘具体问题并给出建议"])

    classDef user fill:#f8dcdc,stroke:#9d4848,color:#392121
    class Start,WithDocs,InChat,Confirm,Route,SpecOK,PickSize user
```

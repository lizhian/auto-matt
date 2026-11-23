---
name: auto-matt
description: 用户以 /auto-matt、$auto-matt 或自然语言发起此工作流时，主 agent 组合 Matt 技能定位问题、探索方案，按用户确认的路线实施并复盘。
---

# auto-matt

**由用户决定的步骤必须在主对话中完成。** 每次展示当前待定的问题、方案或产物，请用户作答并停在该步。仅凭用户对当前事项的明确答复推进。推荐项、界面预选、沉默或子 agent 的意见均不能代替答复。用户提出修改时，更新当前内容后再请其确认。

## 向用户提问的格式

**请用户作决定、确认或选择时，主 agent 必须在主对话中严格遵循本次所用 grill 技能规定的提问格式。** 在首次提问前读取该技能的 `SKILL.md`，并按其引用读取实际的提问规范（如 `grilling`）。方案确认、实施路线选择、Spec 确认和切片规模选择也沿用该格式。

## 入口与分流

从用户对问题的描述开始。调用时已附描述就直接使用，只有命令时请用户补充。主 agent 读取 `ask-matt`，结合问题和项目上下文选择单个技能或技能组合。按需读取所选技能的 `SKILL.md`，并把本阶段的结束条件交给执行者。

| 问题类型 | 动作及进入下一阶段的条件 |
| --- | --- |
| 问题定位 | 使用 `diagnosing-bugs`，本阶段止于定位。定位成功，带着根因和证据进入讨论。未能定位或证据表明行为符合预期，向用户说明依据和仍未知的部分，结束或等待新指令。 |
| 正常需求 | 直接进入讨论。 |
| 代码优化 | 局部接口或模块设计使用 `codebase-design`，跨模块的架构探索使用 `improve-codebase-architecture`。带着优化机会、影响和取舍进入讨论，实际改动留到实施阶段。 |
| 代码审查 | 使用 `code-review`，向用户展示发现和证据，带入讨论。审查阶段仅分析现有改动。 |

## 与用户确定方案和路线

1. **共同探索。** 查看目标项目中 `setup-matt-pocock-skills` 建立的领域文档约定（如项目指令指向的 `docs/agents/domain.md`）。项目已初始化且问题涉及项目术语或设计决策时，使用 `grill-with-docs`，按约定维护术语表和决策记录（ADR）。未初始化或问题适合在对话中定案时，使用 `grill-me`。在所选访谈中与用户明确目标、范围和验收条件，形成方案。
2. **确认方案。** 请用户确认访谈得出的方案。用户提出修改时，在同一访谈中修订方案，再请用户确认。
3. **选择实施路线。** 方案确认后，展示下表三条路线，结合本次改动的边界和影响推荐一条并说明理由。等用户选定路线，再按对应步骤执行。

| 路线 | 适用范围 | 由谁实施 |
| --- | --- | --- |
| 快速 | 改动范围集中，已确认的方案足以指导实现和验收 | 主 agent |
| 普通 | 需要用 Spec 约定行为和验收，但可作为一个整体交付 | 主 agent 使用 `implement` 委派子 agent |
| 复杂 | 涉及多个可独立验收的切片，需要安排依赖和并行工作 | 主 agent 使用 `implement-spec` 调度子 agents |

## 按选定路线实施

- **快速** — 用户选定快速路线后，主 agent 直接按已确认的方案实现。
- **普通** — 主 agent 使用 `to-spec` 生成 Spec，给用户查看完整内容。**等用户确认该 Spec**，主 agent 使用 `implement` 调用子 agent 实现，再核对交付结果。
- **复杂** — 主 agent 使用 `to-spec` 生成 Spec，给用户查看完整内容。**等用户确认该 Spec**，再使用 `to-tickets` 评估切片规模。此时只展示可选粒度、预估票数及对依赖和并行度的影响。**等用户选定切片规模**，才使用 `to-tickets` 实际拆分并创建票据，然后使用 `implement-spec` 并行委派已解除依赖的切片，按依赖推进直至集成并验收整个 Spec。

## 总结汇报

实施结束后，主 agent 根据本次运行的实际记录完成以下汇报。

1. 分别列出术语表和 ADR 的文件及变更要点，没有改动的项注明“无变更”。
2. 用 Mermaid 甘特图展示各子 agent 的任务、实际起止时间及重叠区间。派工和收回结果时记录时间与状态。未调用子 agent 时直接说明。时间记录缺失时标注缺项，仅绘制可核实的区间。
3. 按本次任务的差异汇报代码改动规模，给出文件数及新增、删除行数，排除任务开始前已有的无关改动。
4. 使用 `retro` 复盘本次工作流，依据具体事件指出问题并给出改进建议。

## 流程参考

红色节点由用户在主对话中参与。每次确认只对当前展示的内容生效。用户提出修改时，沿回路更新内容，再请用户确认。

```mermaid
flowchart TD
    Start(["用户描述问题<br/>仅输入命令时，请用户补充"]) --> Classify{"主 agent 结合 ask-matt<br/>选择所需技能"}
    Classify -->|问题定位| Diagnose["diagnosing-bugs<br/>调查根因与证据"]
    Diagnose -->|未定位或符合预期| Stop(["说明依据与未知项<br/>结束或等待新指令"])
    Diagnose -->|已定位| Explore
    Classify -->|正常需求| Explore
    Classify -->|代码优化| Optimize["探索优化机会与取舍<br/>局部设计用 codebase-design<br/>跨模块架构用 improve-codebase-architecture"]
    Classify -->|代码审查| Review["code-review<br/>展示发现与证据"]
    Optimize --> Explore
    Review --> Explore

    Explore{"项目已初始化，且问题涉及<br/>项目术语或设计决策？"}
    Explore -->|是| WithDocs["grill-with-docs<br/>按约定维护术语表和 ADR"]
    Explore -->|否| InChat["grill-me<br/>在对话中厘清取舍"]
    WithDocs --> Confirm{"用户确认方案？"}
    InChat --> Confirm
    Confirm -.->|提出修改，沿用原访谈| Explore
    Confirm -->|确认| Recommend["主 agent 展示三条路线<br/>按边界和影响推荐并说明理由"]
    Recommend --> Route{"用户选择实施路线"}

    Route -->|快速| Build["主 agent 直接按已确认的方案实现"]

    Route -->|普通或复杂| Spec["用 to-spec 编写或更新 Spec<br/>展示完整内容"]
    Spec --> SpecOK{"用户确认 Spec？"}
    SpecOK -->|提出修改| Spec
    SpecOK -->|确认，已选普通| Delegate["用 implement 委派子 agent 实现"]
    Delegate --> Check["主 agent 核对交付结果"]
    SpecOK -->|确认，已选复杂| Size["用 to-tickets 评估切片规模<br/>展示粒度、预估票数、依赖和并行度"]
    Size --> PickSize{"用户选择切片规模"}
    PickSize -->|调整选项| Size
    PickSize -->|已选定| Tickets["用 to-tickets 按选定规模创建票据"]
    Tickets --> Parallel["用 implement-spec 按依赖派工<br/>可开工的切片并行实现"]
    Parallel --> Integrate["集成并验收整个 Spec"]

    Build --> Report
    Check --> Report
    Integrate --> Report
    Report(["主 agent 汇报术语表与 ADR 变更、代码改动规模<br/>按实际记录绘制子 agent 甘特图，未委派时注明<br/>用 retro 复盘问题并提出建议"])

    classDef user fill:#f8dcdc,stroke:#9d4848,color:#392121
    class Start,WithDocs,InChat,Confirm,Route,SpecOK,PickSize user
```

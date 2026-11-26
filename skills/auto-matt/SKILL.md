---
name: auto-matt
description: 围绕 Matt 系列技能的通用流程编排器：通过 ask-matt 自动选用合适的单个或组合技能，并按序自动推进各环节（单技能直达、前置入口接力、中段切入、端到端研发主流程）。当用户通过 /auto-matt、$auto-matt 调用，或希望自动选用并串联 Matt 技能推进任务时触发。
---

# auto-matt

## 执行规范

1. **技能强制调用**：凡流程中进入任一 Matt 技能环节，**必须先实际调用该技能，并严格按其原技能定义执行**——`auto-matt` 仅负责选型编排、流程衔接与必要门禁，不改写或截断原技能内部流程、交互格式、确认机制与交付方式。
   - **调用方式**：优先通过宿主技能调用机制触发；若宿主无技能调用工具，或目标技能因 `disable-model-invocation` 未暴露在可用列表中，则在本地技能目录（如与 `auto-matt` 同级的技能目录或宿主技能目录）定位并完整读取该技能的 `SKILL.md` 后按其执行。
   - **递归加载与委派传递**：若该技能引用了其他下级技能或配套文件（如 `grilling`、`domain-modeling`、`tdd`、`code-review`、`writing-for-agents` 等），同样须完整调用或读取；将技能环节委派给子 agent 时，须明确要求其先调用或读取对应技能的 `SKILL.md` 并遵循规范。
   - **禁止自行替代与缺失处理**：`ask-matt` 中的简介仅用于选型分流，不能替代实际调用；**禁止跳过调用、凭技能名或自身理解自行产出替代结果**（如自行生成 Spec、自行拆票、自行复盘等）。若目标技能未安装或无法定位其 `SKILL.md`，立即暂停并告知用户缺少的技能，不静默降级为自行实现。
2. **自动推进与确认门禁**：选定单技能、中段组合链路或实施路线后，简明告知计划链路并按序自动衔接各环节，仅在以下节点于主对话暂停等待用户明确答复：
   - **`auto-matt` 自有门禁**：任务意图跨多条路径存在歧义、前置技能产出后需决定是否转入后续流程、访谈定案后选择实施路线。
   - **原技能自带确认节点**：如 `grill-with-docs` / `grill-me` 访谈、`improve-codebase-architecture` 候选点选、`to-spec` 测试 seam 确认、`to-tickets` 切片审阅等。
   - **确认标准**：暂停时完整展示待确认内容，仅在收到用户明确答复后继续；推荐项、界面预选、未回应或子 agent 意见均不视为确认。用户提出修改时，更新后重新确认。
3. **提问格式边界**：`auto-matt` 自身发起的门禁提问与选择沿用 `grilling` 规定的提问格式（首次需要时按第 1 条先调用 `grilling`）；各 Matt 原技能内部的提问、报告选型或清单审阅，完全遵循原技能自身的交互格式。

> **过程记录**：在首次修改代码前留意当前工作区基线，以便最终统计时排除任务前已有的无关改动；任一阶段调用子 agent 时，在派工与回收结果时记录任务名称、实际起止时间与状态，供研发落地任务的总结甘特图使用。

## 1. 入口分流与路径规划

接收用户任务描述；若仅输入触发命令而未附描述，先请用户补充。

主 agent 先调用 `ask-matt`，结合任务诉求与当前上下文选用合适的单个技能或组合链路，简明告知计划路径后按对应分支推进（意图跨路径存在歧义时，先请用户确认路径）：

| 路径类型 | 适用情况 | 执行方式与去向 |
| --- | --- | --- |
| **单技能直达** | 单个 Matt 技能即可独立闭环（如 `pr`、`triage`、`to-questionnaire`、`wizard`、`teach`、`research`、纯 `code-review`、`setup-matt-pocock-skills`、`writing-for-agents`、`wait-what`、`handoff`、`prototype`、明确小需求的 `tdd` 等） | 直接调用该技能完整执行；若落地了代码实现（如 `tdd`）则进**阶段 4**，否则交付结果即结束；若产出引出后续研发诉求，经用户确认后转入对应路径 |
| **前置入口接力** | 需先诊断、架构巡检、大范围探索或调研再决定后续（如 `diagnosing-bugs`、`improve-codebase-architecture`、`wayfinder`，或带后续开发意图的 `research`、`code-review`、`codebase-design`） | 按原技能完整执行后，依下方产出状态衔接后续阶段 |
| **中段切入** | 用户已携带现成上游产物或明确指定从某环节起跑（如已收敛方案、现成 Spec、已就绪票据） | 跳过已完成阶段，直接切入**阶段 2.2** 或**阶段 3** 对应组合链路 |
| **端到端研发主流程** | 从想法或需求出发，需要访谈收敛方案并落地实现 | 直接进入**阶段 2（方案讨论与路线选择）** |

**前置入口产出衔接**：

- **产出背景、证据或待跟进问题，仍需收敛方案**（如带待修项的 `code-review`、`research`、`codebase-design`，或 `diagnosing-bugs` 发现缺少测试 seam / 涉及大设计取舍）→ 携上下文进入**阶段 2.1（访谈定案）**。
- **已完成内置访谈或决策收敛**（如走完内置 grilling 的 `improve-codebase-architecture`、全部决策已清空的 `wayfinder` 地图）→ 跳过重复访谈，直接进入**阶段 2.2（路线选择）**。
- **已完成端到端闭环修复**（如 `diagnosing-bugs` 完成复现、修复、回归测试与清理）→ 直接进入**阶段 4（总结与复盘）**。
- **结论为无需改动、未能定位，或命中原技能单会话边界**（如 `code-review` 无问题、无法构建复现循环、`wayfinder` 刚完成建图或单票决策且仍有未决项）→ 说明结论、依据或下一步建议后结束。

## 2. 方案讨论与路线选择

1. **访谈定案**（前置技能已完成内置访谈或决策收敛时跳过本步）：
   - 在代码仓库/工作目录内 → 调用 `grill-with-docs`（内部按需懒创建/更新 `GLOSSARY.md` 与 ADR）。
   - 无工作目录的纯讨论场景 → 调用 `grill-me`。

   按所调用技能的原流程推进至与用户达成共识；若某设计问题无法仅靠对话拍板，可按需穿插 `prototype` 验证后再回到定案。
2. **选择实施路线**：确认双方已达成共识后，展示下表三条路线，结合改动边界与影响范围推荐一条并说明理由，等待用户选定后进入阶段 3 自动推进。

| 路线 | 适用场景 | 自动推进链路 |
| --- | --- | --- |
| 快速 | 改动范围集中，已达成共识足以直接指导实现与验收 | 主 agent 直接按共识实现 |
| 普通 | 需要用 Spec 固化行为与验收标准，但可单次完整交付 | `to-spec` → `implement`（主会话） |
| 复杂 | 包含多个可独立验收的切片，需要任务图编排与并行开发 | `to-spec` → `to-tickets` → `implement-spec` |

## 3. 自动推进实施链路

路线选定或中段切入后，主 agent 按链路顺序自动衔接各 Matt 技能，仅在各原技能自带的确认节点暂停对齐，上一环节完成后直接推进下一环节，直至交付并进入阶段 4：

- **快速路线**：主 agent 直接按已确认共识完成实现与验收。
- **普通路线**：调用 `to-spec`（按原流程确认测试 seams 并发布 Spec）→ 自动在主会话调用 `implement`（按原流程完成 `tdd` 实现、测试、`code-review` 与提交）。
- **复杂路线**：调用 `to-spec`（按原流程确认测试 seams 并发布 Spec）→ 自动调用 `to-tickets`（按原流程审阅切片与依赖并发布票据）→ 自动调用 `implement-spec`（按原流程完成并行实现、集成、`code-review` 与验收）。
- **中段切入常用组合**：
  - 已有现成 Spec，需拆票并并行实现：`to-tickets` → `implement-spec`（仅要求拆票时归为单技能直达，发票后结束）。
  - 已有现成 Spec 或单票/少量已就绪票据，直接实现：主会话调用 `implement`。
  - 已有拆好的多票任务图，直接并行实现：调用 `implement-spec`。

## 4. 总结与复盘（仅研发落地任务）

**适用范围**：仅当本次任务完成了代码实现、重构或缺陷修复（阶段 3 各路线、`diagnosing-bugs` 闭环修复，或直达执行的 `implement`、`implement-spec`、`tdd`）时执行本阶段；其余单技能或非实现任务交付原技能结果后直接结束（用户明确要求复盘时再调用 `retro`）。

主 agent 根据本次运行的实际记录逐项汇报：

1. **领域文档变更**：分别列出 `GLOSSARY.md` 和 ADR 涉及的文件及变更要点；无改动的项注明“无变更”。
2. **子 agent 执行甘特图**：用 Mermaid 甘特图展示各子 agent 的任务、实际起止时间及并行重叠区间。未调用子 agent 时直接说明；时间记录缺失时标明缺项并仅绘制可核实区间，不补造时间。
3. **代码改动统计**：仅统计本次任务产生的差异（排除任务开始前已有的无关改动），给出涉及文件数及新增、删除行数。
4. **复盘**：调用 `retro`，按其原流程完成复盘与环境改进建议。

## 流程参考

红色节点代表需用户在主对话中参与或确认的节点（各单技能或前置技能内的原生交互节点亦按原技能在主对话确认）；虚线代表可选衔接。图中凡标注技能名的节点均须按“技能强制调用”执行。

```mermaid
flowchart TD
    Start(["用户描述任务<br/>仅输入命令时，请用户补充"]) --> Classify{"主 agent 调用 ask-matt<br/>选用单个或组合技能并规划路径"}

    Classify -->|单技能直达| Single["按原技能完整执行所选单技能<br/>（如 pr、triage、research、wizard 等）"]
    Single -->|交付产物或结论| End(["交付结果并结束"])
    Single -->|落地代码实现，如 tdd| Report
    Single -.->|用户确认转入后续研发| Explore

    Classify -->|前置入口接力| Pre["按原技能完整执行前置技能<br/>（如 diagnosing-bugs、code-review、<br/>improve-codebase-architecture、wayfinder）"]
    Pre -->|需继续收敛方案| Explore
    Pre -->|已完成内置访谈或决策清空| Recommend
    Pre -->|已完成闭环修复| Report
    Pre -->|无需修改、未能定位或单会话收尾| End

    Classify -->|中段切入| Mid{"已有上游产物"}
    Mid -->|已有收敛方案| Recommend
    Mid -->|已有 Spec 需拆票实现| Tickets
    Mid -->|已有 Spec 或单票直接实现| Impl
    Mid -->|已有票据任务图并行实现| Parallel

    Classify -->|端到端研发主流程| Explore{"在代码仓库/工作目录内？"}
    Explore -->|是| WithDocs["调用 grill-with-docs"]
    Explore -->|否| InChat["调用 grill-me"]
    WithDocs --> Recommend
    InChat --> Recommend

    Recommend["共识确认后展示三条路线<br/>按边界和影响推荐并说明理由"] --> Route{"用户选择实施路线"}

    Route -->|快速| Build["主 agent 直接按已确认共识实现"]
    Route -->|普通| SpecNormal["调用 to-spec<br/>（确认 seams 后发布 Spec）"]
    SpecNormal --> Impl["主会话直接调用 implement"]

    Route -->|复杂| SpecComplex["调用 to-spec<br/>（确认 seams 后发布 Spec）"]
    SpecComplex --> Tickets["调用 to-tickets<br/>（审阅切片后发布票据）"]
    Tickets --> Parallel["调用 implement-spec"]

    Build --> Report
    Impl --> Report
    Parallel --> Report
    Report(["研发落地总结与复盘<br/>汇报文档变更、改动统计与子 agent 甘特图<br/>调用 retro 按原流程复盘"])

    classDef user fill:#f8dcdc,stroke:#9d4848,color:#392121
    class Start,WithDocs,InChat,Route,SpecNormal,SpecComplex,Tickets user
```

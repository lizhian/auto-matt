# auto-matt

围绕 Matt 系列技能的中文通用流程编排器（仅手动 `/auto-matt` 或 `$auto-matt` 触发，不占用常驻上下文）：通过 `ask-matt` 自动选用合适的单个或组合技能，并按序自动推进各环节，同时保持各原技能行为不变。[技能定义](skills/auto-matt/SKILL.md)

- **单技能直达**：适合可由单个 Matt 技能独立闭环的任务（如 `pr`、`triage`、`research`、`wizard`、`tdd` 等），直接调用并交付。
- **前置入口接力**：如 `diagnosing-bugs`、`improve-codebase-architecture`、`wayfinder`、`code-review`，先完整执行原技能，再按产出自动衔接后续阶段或收尾。
- **中段切入**：已携带现成方案、Spec 或票据时，跳过已完成阶段，直接切入路线选择、`to-tickets → implement-spec`、`implement` 或 `implement-spec`。
- **端到端研发主流程**：经 `grill-with-docs` / `grill-me` 访谈定案并选定路线后自动推进：
  - **快速**：调用 `codex-plan`（跳过追问，直接生成开发计划），确认后按计划实施与验证。
  - **普通**：`to-spec` → `implement`。
  - **复杂**：`to-spec` → `to-tickets` → `implement-spec`（Matt 原生多会话路径）。

调用示例：`/auto-matt 搜索结果应保留项目的全局排名`、`/auto-matt 帮我写当前分支的 PR 描述`、`/auto-matt 按 #42 拆票并并行实现`。

## 流程参考

红色节点代表需用户在主对话中参与或确认的节点（各单技能或前置技能内的原生交互节点亦按原技能在主对话确认）；虚线代表可选衔接。图中凡标注技能名的节点均须调用对应技能（其中快速路线调用 `codex-plan` 时显式跳过其追问阶段）。

```mermaid
flowchart TD
    Start(["用户描述任务<br/>仅输入命令时，请用户补充"]) --> Classify{"主 agent 调用 ask-matt<br/>选用单个或组合技能并规划路径"}

    Classify -->|单技能直达| Single["按原技能完整执行所选单技能"]
    Single -->|交付产物或结论| End(["交付结果并结束"])
    Single -->|落地代码实现，如 tdd / implement| Report
    Single -.->|用户确认转入后续研发| Explore

    Classify -->|前置入口接力| Pre["按原技能完整执行前置技能<br/>（如 diagnosing-bugs、code-review、<br/>improve-codebase-architecture、wayfinder）"]
    Pre -->|需继续收敛方案| Explore
    Pre -->|diagnosing-bugs 缺测试 seam| Arch["经确认转入 improve-codebase-architecture"]
    Arch --> Recommend
    Pre -->|wayfinder 决策全部清空| SpecCollapse["调用 to-spec 折叠决策树"]
    SpecCollapse --> Tickets
    Pre -->|已完成内置访谈| Recommend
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

    Recommend["共识确认后展示三条路线<br/>按影响面推荐并说明理由"] --> Route{"用户选择实施路线"}

    Route -->|快速| FastPlan["调用 codex-plan<br/>（跳过追问，直接生成开发计划）"]
    FastPlan --> FastImpl["按计划实施与验证"]
    Route -->|普通| SpecNormal["调用 to-spec<br/>（确认 seams 后发布 Spec）"]
    SpecNormal --> Impl["调用 implement"]

    Route -->|复杂| SpecComplex["调用 to-spec<br/>（确认 seams 后发布 Spec）"]
    SpecComplex --> Tickets["调用 to-tickets<br/>（审阅切片后发布票据）"]
    Tickets --> Parallel["调用 implement-spec"]

    FastImpl --> Report
    Impl --> Report
    Parallel --> Report
    Report(["研发落地总结<br/>汇报文档变更与代码改动统计<br/>按需调用 retro 复盘"])

    classDef user fill:#f8dcdc,stroke:#9d4848,color:#392121
    class Start,WithDocs,InChat,Route,FastPlan,SpecNormal,SpecComplex,SpecCollapse,Tickets user
```

## 安装

使用支持 Agent Skills 的客户端和技能安装工具。在终端执行以下命令，按提示选择目标客户端。

```sh
npx skills add lizhian/auto-matt --skill auto-matt
```

也可以在 Codex 中请 `$skill-installer` 从仓库 `lizhian/auto-matt` 安装 `skills/auto-matt`。

## 在不同客户端使用 codex-plan

[codex-plan](skills/codex-plan/SKILL.md) 将 Codex 的规划流程做成仅手动调用的通用 [Agent Skill](https://agentskills.io/specification)：先只读调查，再多轮对齐意图与实现，决策完备后输出紧凑的 Markdown 实施方案。文件权限由客户端控制。

1. 安装技能：在终端运行 `npx skills add lizhian/auto-matt --skill codex-plan`，或把本仓库的 `skills/codex-plan/` 复制到目标项目的 `.agents/skills/`（客户端使用其他技能目录时，复制到它配置的目录）。
2. 用客户端的入口调用技能，并附上任务描述。

   - **Pi** · `/skill:codex-plan 为搜索功能增加按日期筛选`。[Pi 文档](https://docs.pi.dev/latest/skills)
   - **Antigravity App / CLI** · `/codex-plan 为搜索功能增加按日期筛选`。[Antigravity 文档](https://antigravity.google/docs/skills)
   - **Codex / T3 Code 的 Codex 会话** · `$codex-plan 为搜索功能增加按日期筛选`。[T3 Code 文档](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/composer.md#commands-and-skills)
   - **Orca 桌面端** · 使用其中运行的 agent 的技能入口。例如运行 Pi 时用 `/skill:codex-plan`。[Orca 支持的 agents](https://orca.dev/docs/agents/supported)
   - **没有技能入口的客户端** · 请 agent 读取 `.agents/skills/codex-plan/SKILL.md` 并按其中的流程规划。客户端无法访问文件时，把技能正文和任务描述一起发给它。

3. 方案定稿后，发「按这份方案实施」开始改动。

规划流程源自 [OpenAI Codex 的 Plan 模式模板](https://github.com/openai/codex/blob/afe555b9d3e95b4f58b247212565070f1555bc5d/codex-rs/collaboration-mode-templates/templates/plan.md)。

## 运行条件

`auto-matt` 依赖已安装的 Matt 系列技能，从 `ask-matt` 开始选型分流，仅在代码实现、重构或缺陷修复等研发落地任务结束后汇总文档变更与代码改动统计，并按需调用 `retro` 复盘。快速路线调用本仓库的 `codex-plan`（建议与 `auto-matt` 一并安装；未安装时会自动降级为紧凑开发计划输出）。各环节不限定单会话或单一 agent 执行，当前 agent 可按模型分工与宿主/项目协作规则自行决定直接实现或委派子 agent 协作；复杂路线及依赖子 agent 的原技能（如 `implement-spec`、`code-review`、`improve-codebase-architecture`）需要宿主支持子 agent。[Matt Pocock 技能库](https://github.com/mattpocock/skills)

# auto-matt

[auto-matt](skills/auto-matt/SKILL.md) 是 Matt 系列技能的中文编排器。只有明确提到 `auto-matt`、`/auto-matt` 或 `$auto-matt` 时才启用。它通过 `ask-matt` 选择技能，自动衔接各环节，保留原技能的确认节点和交付要求。

- **单技能直达**适用于一个技能就能完成的任务，例如用 `pr` 起草 PR 描述。
- **前置入口接力**先调用 `diagnosing-bugs`、`code-review` 等技能，根据结果继续或收尾。
- **中段切入**从已有方案、Spec 或票据继续，跳过已完成的环节。
- **端到端研发**从访谈开始，已有共识时跳过。用户可指定路线，也可根据推荐选择。
  - **快速路线**用 `codex-plan` 根据已有共识生成计划。用户看过当前完整方案并明确要求实施后，才开始修改和验证。
  - **普通路线**依次调用 `to-spec` → `implement`。
  - **复杂路线**依次调用 `to-spec` → `to-tickets` → `implement-spec`，也可在拆票后手动逐票推进。

调用示例：`/auto-matt 搜索结果应保留项目的全局排名`、`/auto-matt 帮我写当前分支的 PR 描述`、`/auto-matt 按 #42 拆票并并行实现`。

## 流程参考

红色节点表示需要用户在主对话中参与或确认，虚线表示可选衔接。原技能的交互仍按其要求进行。中途补充约束时，保留原目标和已有成果，只复查受影响的部分。

用户指定的范围和权限同样约束下游技能和子 agent。例如，要求「只讨论，不修改文件」时，访谈仍可澄清术语，但只在对话中记录结论，不写入词汇表或 ADR。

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

    Recommend["沿用已指定的路线<br/>未指定时展示三条路线并推荐"] --> Route{"用户选择的路线"}

    Route -->|快速| FastPlan["调用 codex-plan 只读规划<br/>未安装时直接在对话中规划"]
    FastPlan --> FastGate{"用户看过当前完整方案后的回复"}
    FastGate -->|认可或询问| ReadOnly["保持只读，按需解答"]
    ReadOnly -.->|收到新指令| FastGate
    FastGate -->|要求修订| FastPlan
    FastGate -->|明确要求实施| FastImpl["按计划实施与验证"]
    Route -->|普通| SpecNormal["调用 to-spec<br/>（确认 seams 后发布 Spec）"]
    SpecNormal --> Impl["调用 implement"]

    Route -->|复杂| SpecComplex["调用 to-spec<br/>（确认 seams 后发布 Spec）"]
    SpecComplex --> Tickets["调用 to-tickets<br/>（审阅切片后发布票据）"]
    Tickets --> Parallel["调用 implement-spec"]
    Tickets -.->|用户选择手动推进| Manual["交接票据，按依赖顺序逐票调用 implement"]

    FastImpl --> Report
    Impl --> Report
    Parallel --> Report
    Report(["逐项汇报验收结果和缺口<br/>统计本次改动，按需说明领域文档变化<br/>按需调用 retro 复盘"])

    classDef user fill:#f8dcdc,stroke:#9d4848,color:#392121
    class Start,WithDocs,InChat,Route,FastGate,SpecNormal,SpecComplex,SpecCollapse,Tickets user
```

## 安装

使用支持 Agent Skills 的客户端和技能安装工具。在终端执行以下命令，按提示选择目标客户端。

```sh
npx skills add lizhian/auto-matt --skill auto-matt
```

也可以在 Codex 中请 `$skill-installer` 从仓库 `lizhian/auto-matt` 安装 `skills/auto-matt`。

如果希望先讨论需求和设计，再审阅完整开发计划，确认后才开始实施，可单独安装 [grill-to-plan](skills/grill-to-plan/SKILL.md)。

```sh
npx skills add lizhian/auto-matt --skill grill-to-plan
```

如果希望将 Spec 保存在项目中，可安装 [grill-to-spec](skills/grill-to-spec/SKILL.md)。访谈并确认测试边界后，该技能调用 `to-spec` 生成中文 Spec，默认保存到 `docs/specs/<功能名>.md`，并在对话中展示全文。修订时更新同一文件。只有明确要求时才发布到 Issue 跟踪器，确认实施后才开始开发。

```sh
npx skills add lizhian/auto-matt --skill grill-to-spec
```

## 在不同客户端使用 codex-plan

[codex-plan](skills/codex-plan/SKILL.md) 将 Codex 的只读规划流程封装成可手动调用的 [Agent Skill](https://agentskills.io/specification)。它先调查现状，只追问查不到且会实质改变方案的问题。计划说明目标、关键依据、交付物和边界，并为每个核心目标给出检查方法和通过条件。文件权限由客户端控制。

1. 安装技能：在终端运行 `npx skills add lizhian/auto-matt --skill codex-plan`，或把本仓库的 `skills/codex-plan/` 复制到目标项目的 `.agents/skills/`（客户端使用其他技能目录时，复制到它配置的目录）。
2. 用客户端的入口调用技能，并附上任务描述。

   - **Pi** · `/skill:codex-plan 为搜索功能增加按日期筛选`。[Pi 文档](https://docs.pi.dev/latest/skills)
   - **Antigravity App / CLI** · `/codex-plan 为搜索功能增加按日期筛选`。[Antigravity 文档](https://antigravity.google/docs/skills)
   - **Codex / T3 Code 的 Codex 会话** · `$codex-plan 为搜索功能增加按日期筛选`。[T3 Code 文档](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/composer.md#commands-and-skills)
   - **Orca 桌面端** · 使用其中运行的 agent 的技能入口。例如运行 Pi 时用 `/skill:codex-plan`。[Orca 支持的 agents](https://orca.dev/docs/agents/supported)
   - **没有技能入口的客户端** · 请 agent 读取 `.agents/skills/codex-plan/SKILL.md` 并按其中的流程规划。客户端无法访问文件时，把技能正文和任务描述一起发给它。

3. 看过完整方案后，发「按这份方案实施」开始改动。「方案不错」只表示认可。若要求修订，先查看完整新版，再针对新版下达实施指令。

**快速自检**　用「搜索结果应保留项目的全局排名」试跑。计划应覆盖单独搜到原第 12 名时仍显示第 12 名、清空搜索后恢复全部项目这两种情况。看到计划后回复「方案不错」，项目文件应保持不变。即使快速路线缺少 `codex-plan`，也应通过这项检查。

规划流程源自 [OpenAI Codex 的 Plan 模式模板](https://github.com/openai/codex/blob/afe555b9d3e95b4f58b247212565070f1555bc5d/codex-rs/collaboration-mode-templates/templates/plan.md)。

## 运行条件

- 安装 [Matt 系列技能](https://github.com/mattpocock/skills)，从 `ask-matt` 开始选型。建议同时安装 `codex-plan`，未安装时快速路线仍可在对话中只读规划。
- 各环节按原技能和宿主、项目的协作规则执行。`implement-spec`、`code-review`、`improve-codebase-architecture` 等技能需要宿主支持子 agent。
- 遇阻时先在授权范围内尝试其他可行方法。缺少必需技能或仍受阻时，说明原因，继续完成独立任务。改变交付目标前先征得用户同意。
- 交付时说明验证结果、未完成或未验证的部分及原因。有代码改动时汇报本次改动统计，仅在词汇表或 ADR 有变化时说明变更要点，按需调用 `retro` 复盘。

## License

[MITNC-1.0](LICENSE)

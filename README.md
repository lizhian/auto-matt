# auto-matt

围绕 Matt 系列技能的中文通用流程编排器：通过 `ask-matt` 自动选用合适的单个或组合技能，并按序自动推进各环节，同时保持各原技能行为不变。[技能文档与流程图](skills/auto-matt/SKILL.md)

- **单技能直达**：适合可由单个 Matt 技能独立闭环的任务（如 `pr`、`triage`、`research`、`wizard`、`tdd` 等），直接调用并交付。
- **前置入口接力**：如 `diagnosing-bugs`、`improve-codebase-architecture`、`wayfinder`、`code-review`，先完整执行原技能，再按产出自动衔接后续阶段或收尾。
- **中段切入**：已携带现成 Spec 或票据时，跳过已完成阶段，直接切入 `to-tickets → implement-spec`、`implement` 或 `implement-spec`。
- **端到端研发主流程**：经 `grill-with-docs` / `grill-me` 访谈定案并选定路线后自动推进：
  - **快速**：主 agent 直接按访谈共识实现。
  - **普通**：`to-spec` → 主会话 `implement`。
  - **复杂**：`to-spec` → `to-tickets` → `implement-spec`。

调用示例：`$auto-matt 搜索结果应保留项目的全局排名`、`$auto-matt 帮我写当前分支的 PR 描述`、`$auto-matt 按 #42 拆票并并行实现`。

## 安装

使用支持 Agent Skills 的客户端和技能安装工具。在终端执行以下命令，按提示选择目标客户端。

```sh
npx skills add lizhian/auto-matt --skill auto-matt
```

也可以在 Codex 中请 `$skill-installer` 从仓库 `lizhian/auto-matt` 安装 `skills/auto-matt`。

## 运行条件

`auto-matt` 依赖已安装的 Matt 系列技能，从 `ask-matt` 开始选型分流，仅在代码实现、重构或缺陷修复等研发落地任务结束后汇总统计并调用 `retro` 复盘。复杂路线及依赖子 agent 的原技能（如 `implement-spec`、`code-review`、`improve-codebase-architecture`）需要宿主支持子 agent。[Matt Pocock 技能库](https://github.com/mattpocock/skills)

# auto-matt

一个编排 Matt 系列技能的中文开发工作流，仅做流程衔接与路由门禁，保持各原技能行为不变。[技能文档与流程图](skills/auto-matt/SKILL.md)

- 选**快速**路线时，主 agent 直接按访谈共识实现。
- 选**普通**路线时，调用 `to-spec` 产出 Spec 后，在主会话直接调用 `implement` 实现。
- 选**复杂**路线时，依次调用 `to-spec`、`to-tickets` 与 `implement-spec` 完成拆票与并行实现。

调用示例为 `$auto-matt 搜索结果应保留项目的全局排名`。

## 安装

使用支持 Agent Skills 的客户端和技能安装工具。在终端执行以下命令，按提示选择目标客户端。

```sh
npx skills add lizhian/auto-matt --skill auto-matt
```

也可以在 Codex 中请 `$skill-installer` 从仓库 `lizhian/auto-matt` 安装 `skills/auto-matt`。

## 运行条件

`auto-matt` 依赖已安装的 Matt 系列技能，从 `ask-matt` 开始分流，实施结束后调用 `retro` 复盘。复杂路线及依赖子 agent 的原技能（如 `implement-spec`、`code-review`）需要宿主支持子 agent。[Matt Pocock 技能库](https://github.com/mattpocock/skills)

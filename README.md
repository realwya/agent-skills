# Agent Skills

个人 Agent Skills 合集。每个 skill 是一个独立目录，入口统一为 `SKILL.md`（YAML frontmatter + 正文说明）。

## Skills

| Skill | 说明 |
| --- | --- |
| [`copy-editor`](./copy-editor/) | 深度润色与修改文章／文案：语法、句法、词汇、结构、逻辑与整体风格，并输出完整修订版 |
| [`obsidian-writing-prompts`](./obsidian-writing-prompts/) | 基于 Obsidian 知识库的增量差异笔记生成 3 条写作灵感，并以 callout 格式写入当天日记 |

## 安装

Skill 目录直接放进 agent 的 skills 目录即可，例如：

```bash
git clone https://github.com/realwya/agent-skills.git
cp -R agent-skills/copy-editor agent-skills/obsidian-writing-prompts ~/.agents/skills/
```

不同客户端的默认位置可能不同（常见为 `~/.agents/skills/` 或 `~/.claude/skills/`）。

## 结构约定

```
<skill-name>/
└── SKILL.md
```

`SKILL.md` 的 frontmatter 至少包含 `name` 与 `description`；`description` 决定 skill 何时被触发，写清"做什么"和"什么时候用"。

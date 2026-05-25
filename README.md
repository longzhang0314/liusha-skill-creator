# liusha-skill-creator

`liusha-skill-creator` 是一个中文优先的编程类 Skill 创建向导。它适合用来把“我想沉淀一个排障/测试/前端/后端/DevOps/代码审查流程”这类想法，通过可操作选项整理成可安装的 Skill。

这个仓库同时提供两个版本：

- `codex/liusha-skill-creator`：Codex 版本，适合放到 `~/.codex/skills`
- `claude-code/liusha-skill-creator`：Claude Code 版本，适合放到 `~/.claude/skills`

## 适合场景

- 创建新的编程类 Skill
- 优化已有 Skill 的触发词、流程和验证方式
- 把线上排障、代码规范、测试流程、架构设计方法论沉淀成可复用 Skill
- 给中文用户提供可直接选取的 Skill 创建体验，同时保留 `Spring Boot`、`React`、`Redis`、`CI/CD`、`API`、`TDD` 等常用英文技术词

## 仓库结构

```text
liusha-skill-creator/
├── README.md
├── codex/
│   └── liusha-skill-creator/
│       ├── SKILL.md
│       ├── agents/openai.yaml
│       └── references/programming-skill-wizard.md
└── claude-code/
    └── liusha-skill-creator/
        ├── SKILL.md
        └── references/programming-skill-wizard.md
```

## 安装到 Codex

在仓库根目录执行：

```bash
mkdir -p ~/.codex/skills
cp -R codex/liusha-skill-creator ~/.codex/skills/
```

然后新开一个 Codex 会话，或重启 Codex，让技能列表刷新。

使用示例：

```text
使用 $liusha-skill-creator，帮我创建一个 Spring Boot 排查线上 CPU100 的 skill
```

如果需要确认当前 Codex 是否已经发现该 Skill，可以在本机执行：

```bash
codex debug prompt-input | grep liusha-skill-creator
```

## 安装到 Claude Code

在仓库根目录执行：

```bash
mkdir -p ~/.claude/skills
cp -R claude-code/liusha-skill-creator ~/.claude/skills/
```

然后新开一个 Claude Code 会话，或重启 Claude Code，让技能列表刷新。

使用示例：

```text
使用 $liusha-skill-creator，帮我创建一个 React 组件开发规范 skill
```

也可以直接点名：

```text
请使用 liusha-skill-creator，用中文可操作选项的方式帮我设计一个代码 review skill。
```

## 使用方式

这个 Skill 会优先通过中文可操作选项推进，每轮只问 1-3 个关键问题。普通选项直接点选或选取即可；每个重要问题都会保留“其他/自定义输入”入口。

典型流程：

1. 判断是新建 Skill、优化已有 Skill，还是先整理方案。
2. 确认编程场景，例如排障、测试、前端、后端、DevOps、代码审查。
3. 选择技术生态，例如 Java、Spring Boot、React、Node.js、Python、Redis、Docker。
4. 选择输出结构，例如流程向导、检查清单、TDD 指南、故障排查手册。
5. 规划是否需要 `references/`、`scripts/`、`assets/`。
6. 生成前汇总规格，再创建或修改 Skill。
7. 给出基础验证方法和示例触发语。

## 示例 Prompt

```text
使用 $liusha-skill-creator，帮我创建一个 Spring Boot 排查线上 CPU100 的 skill
```

```text
使用 $liusha-skill-creator，做一个 React 组件开发规范 skill，主要给团队新人使用
```

```text
使用 $liusha-skill-creator，我想创建一个代码 review skill，但还没想清楚，请用可操作选项引导我
```

```text
使用 $liusha-skill-creator，把我们团队的 MySQL 慢 SQL 排查流程沉淀成 skill
```

## Codex 和 Claude Code 版本差异

两个版本的核心能力一致，差异主要在接入和工具描述：

- Codex 版本包含 `agents/openai.yaml`，用于 Codex UI 元数据。
- Claude Code 版本只保留标准 Skill 结构，默认安装到 `~/.claude/skills`。
- Codex 版本会要求优先使用可点击选项 UI，并说明 `request_user_input` 不可用时的编号降级策略。
- Claude Code 版本会强调优先使用宿主环境提供的选择控件；没有控件时才退化为编号选项，用户只需输入序号或短选项名。

## 维护建议

- `SKILL.md` 保持轻量，只放核心流程和触发后的执行规则。
- 较长的选项库、示例、领域知识放到 `references/`。
- 只有需要重复执行的自动化任务才放到 `scripts/`。
- 不建议在 Skill 目录里放额外安装指南、变更日志等无关文件。

## License

你可以按自己的需要补充许可证文件，例如 MIT License。

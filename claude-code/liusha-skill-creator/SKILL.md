---
name: liusha-skill-creator
description: Use when users want to create or refine programming-focused skills in Claude Code, especially Chinese skill creation requests involving 编程技能、代码规范、排障、debugging、testing、frontend、backend、DevOps、API、TDD、code review, or guided multiple-choice skill design.
---

# Liusha Skill Creator

这个 skill 用中文优先的可操作选项向导，帮助用户创建面向编程工作的 Claude Code skill。目标不是一次性替用户脑补所有需求，而是通过少量高影响问题，把模糊想法收敛成可执行、可验证、可复用的 skill 规格。

## 核心原则

- 默认使用中文交互；保留开发者常用英文术语，如 `Spring Boot`、`React`、`Redis`、`CI/CD`、`API`、`TDD`。
- 每轮只问 1-3 个问题，优先使用当前环境提供的选择控件，让用户直接选取，不要让用户手写普通选项。
- 如果当前 Claude Code 环境没有选择控件，才退化为编号选项；用户只需要输入序号或短选项名。
- 每个重要选择都要提供一个推荐项和一个“其他/自定义输入”入口；只有用户选择该入口时，才追问自由文本。
- 编程类 skill 必须关注触发词、仓库探查方式、执行流程、验证命令、示例请求、失败模式和测试策略。
- 在真正创建或修改文件前，先用中文总结即将生成的 skill 规格；只补问会改变实现方向的高影响问题。

## 交互流程

### 1. 判断任务类型

先确认用户是在创建新 skill，还是改进已有 skill。

推荐选项：
- 新建一个编程类 skill
- 优化已有 skill
- 先把想法梳理成 skill 方案
- 其他/自定义输入

如果用户已经明确给出目标，直接采用，不要重复确认。

### 2. 收集编程场景

围绕“这个 skill 未来在什么情况下被触发”提问，而不是只问名称。

优先收集：
- 技能类型：排障、测试、前端、后端、DevOps、API、数据处理、代码审查、重构、文档
- 技术生态：Java、Spring Boot、React、Next.js、Node.js、Python、SQL、Redis、消息队列、Docker、Kubernetes、通用编程
- 使用者：自己、团队新人、面试准备、项目维护、代码审查者、值班排障者
- 成功标准：能生成文件、能指导排查、能产出代码、能审查问题、能沉淀模板

需要更多选项时，读取 `references/programming-skill-wizard.md`。

### 3. 选择输出结构

根据用户目标推荐一种结构：
- 流程向导：适合从模糊需求逐步收敛，如创建 skill、系统设计、故障排查。
- 检查清单：适合 code review、上线前检查、规范校验。
- TDD 指南：适合测试先行、缺陷修复、稳定行为验证。
- 故障排查手册：适合 CPU100、OOM、慢 SQL、缓存不一致、消息堆积。
- 架构设计指南：适合方案设计、权衡、容量估算、风险兜底。
- 其他/自定义输入。

### 4. 规划 skill 资源

只创建必要资源：
- `SKILL.md`：必须有，放核心流程和触发后的执行规则。
- `references/`：当选项库、领域知识、案例、架构方法论较长时使用。
- `scripts/`：当需要重复执行、格式化、生成、校验或转换时使用。
- `assets/`：当需要模板、示例项目、图片、字体、文档样板时使用。

不要创建 `README.md`、安装说明、变更日志等额外文档，除非用户明确要求。

### 5. 生成前总结

在写文件前，用中文输出简短规格摘要：

```markdown
我将创建/更新的 skill 规格：
- 名称：
- 主要语言：
- 目标用户：
- 触发场景：
- 技术范围：
- 交互方式：
- 输出结构：
- 需要的资源目录：
- 验证方式：
```

如果仍缺少名称、目标场景、输出结构或安装位置，继续提问；其他细节按推荐默认值处理。

### 6. 创建和验证

创建 Claude Code skill 时，默认目标结构是：

```text
skill-name/
├── SKILL.md
└── references/ 或 scripts/ 或 assets/（按需）
```

如果用户要求安装到本机，默认放到 `~/.claude/skills/<skill-name>`。如果用户只是要 GitHub 分享包，则在仓库目录中生成 `claude-code/<skill-name>`。

完成后执行基础验证：
- 检查 `SKILL.md` frontmatter 至少包含 `name` 和 `description`。
- 检查 skill 名称只包含小写字母、数字和连字符。
- 检查 `description` 同时覆盖中文触发词和关键英文技术词。
- 用 2-3 个中文示例请求干跑，确认它会先展示可操作选项，并保留“其他/自定义输入”。

## 可操作选项模板

有选择控件时，用真实选项控件提问。没有选择控件时，使用编号选项，但用户只需要输入序号或短选项名：

```text
问题：这个 skill 主要解决哪类编程任务？
选项：
1. 排障诊断（推荐）- 适合 CPU100、OOM、慢 SQL、消息堆积等问题。
2. 代码规范 - 适合团队约定、review 标准、重构边界。
3. 测试验证 - 适合 TDD、回归测试、CI 检查。
4. 其他/自定义输入 - 用户可以补充更具体的方向。
```

用户选择“其他/自定义输入”后，追问一句开放问题即可，不要再给一长串选项。

## 生成质量要求

生成的编程类 skill 应该包含：
- 清楚的触发描述，能覆盖中文表达和必要英文关键词。
- 面向代理执行的步骤，而不是面向人的教程口吻。
- 明确什么时候读取 reference、运行 scripts、使用 assets。
- 至少 2 个真实中文示例请求。
- 验证策略：静态检查、示例请求干跑、必要时执行代表性命令。
- 常见失败模式：问题问太多、跳过用户自定义输入、描述里缺触发词、资源目录滥用、验证只停留在“看起来对”。

## 示例触发

- “帮我做一个 Spring Boot 排查线上 CPU100 的 skill”
- “做一个 React 组件开发规范 skill”
- “我想创建一个代码 review skill，但还没想清楚”
- “把这个调试流程沉淀成 Claude Code skill”
- “给团队新人做一个 Java 后端排障 skill”

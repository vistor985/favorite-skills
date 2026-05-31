---
name: init-workflow
description: 在当前项目根目录搭建一套"CLAUDE.md + context/ 文件夹"风格的工作流脚手架。适用场景：用户说"初始化工作流"、"搭建 context"、"给这个项目加上 CLAUDE.md 工作流"、"按我的工作流模板初始化项目"等。会先自动扫描代码推断技术栈/约定，再交互式确认关键信息，最后生成 5 个文件：CLAUDE.md（入口）、context/project-overview.md（项目概览）、context/coding-standards.md（编码规范）、context/ai-interaction.md（AI 协作守则）、context/current-feature.md（当前任务+历史日志）。
---

# init-workflow

把一套"主 CLAUDE.md + context/ 子文档"的工作流脚手架快速搭进任意项目。模板的设计理念：CLAUDE.md 只做索引，所有具体内容拆到 `context/` 下分主题维护，方便长期演进。

## 何时调用

- 用户在新项目根目录说"按我的工作流初始化"、"setup context"、"init workflow"、"搭工作流"
- 用户在已有项目说"给这个项目加上 CLAUDE.md 风格的工作流"
- 用户引用 `/init-workflow`

## 何时不要用

- 项目已有 CLAUDE.md 且用户没说要重建 → 先用 Read 看一下，问用户是覆盖还是合并
- 用户只想要一份 CLAUDE.md，不要 context/ 拆分 → 用内置 `init` skill 更合适

## 执行流程

### Step 1 — 自动推断

并行执行以下探测，不要串行：

- `Glob` 查 `package.json`、`pyproject.toml`、`Cargo.toml`、`go.mod`、`pom.xml`、`composer.json`、`Gemfile` 等清单文件
- `Glob` 查 `README*`、`README.md` 看项目介绍
- `Glob` 查 `prisma/schema.prisma`、`drizzle.config.*`、`migrations/`、`schema.sql` 推断 ORM/数据库
- `Glob` 查 `next.config.*`、`vite.config.*`、`tsconfig.json`、`tailwind.config.*` 等框架配置
- `Glob` 查 `.git`、`.github/workflows/` 看 CI/CD 与是否 git repo
- 若找到清单文件，用 `Read` 读取，提取 dependencies 推断技术栈
- 用 `Read` 读取 README 提取项目目标与说明

**目标**：得到一份"猜测清单"——项目名、一句话简介、语言、框架、数据库、ORM、UI 库、认证方案、测试框架、是否 git repo、推断的常用命令。

### Step 2 — 与用户确认

用 `AskUserQuestion` 提问，**只问推断不到或拿不准的内容**。一次最多 4 个问题，按重要性优先：

1. **项目名 + 一句话简介**（如 README 没有则必问）
2. **目标用户/使用场景**（若 README 没说）
3. **是否启用某些可选条目**（数据库迁移规范、Pro/付费功能门控、AI 集成约定等——根据探测结果选择性提问）
4. **工作流偏好**：是否每个 feature 开新分支、提交是否需要授权、是否用 conventional commits

已经能从代码里推断出来的（如"用 Next.js + Prisma + Tailwind v4"）**不要再问**，直接写进文件，用户后续可改。

### Step 3 — 生成文件

模板位于 `~/.claude/skills/init-workflow/templates/`。读取模板后用 `Write` 写到项目根，按以下映射：

| 模板 | 目标路径 |
|---|---|
| `templates/CLAUDE.md` | `./CLAUDE.md` |
| `templates/project-overview.md` | `./context/project-overview.md` |
| `templates/coding-standards.md` | `./context/coding-standards.md` |
| `templates/ai-interaction.md` | `./context/ai-interaction.md` |
| `templates/current-feature.md` | `./context/current-feature.md` |

模板里用 `{{PLACEHOLDER}}` 标记需要替换的位置。生成时：

- 已知信息直接替换占位符
- 未确认但合理可推断的，写默认值并在旁边加 `<!-- TODO: 确认 -->` 注释
- 完全不适用的整块（如纯前端项目不需要"数据库迁移"段落）**直接删除整块**，不要留空 section

### Step 4 — 收尾

- 用一句话告诉用户：生成了哪 5 个文件，标了几个 TODO 待确认
- **不要**主动 `git add` 或 `git commit`，让用户自己决定
- 提示用户：后续每次开发新功能时，先在 `context/current-feature.md` 的"Status/Goals"段写清意图，做完后挪到"History"段

## 设计原则（写入模板时遵守）

1. **CLAUDE.md 极简**：只放索引、常用命令、关键警告。所有详细内容拆到 `context/`
2. **context/ 按主题拆分，不按时间拆分**
3. **current-feature.md 是活文档**：当前任务在顶部，完成的塞到底部 History 段。这是项目记忆的核心
4. **ai-interaction.md 写"动词"**：写工作流步骤（document → branch → implement → test → commit → merge），不写哲学
5. **coding-standards.md 写"约束"**：列硬性规则（禁止 `any`、禁止 `db push`、必须 Server Component），不写教程
6. **不要写无关泛泛的"最佳实践"**——只写这个项目特有的、容易被忘掉的

## 占位符规范

模板中使用以下占位符（生成时替换）：

- `{{PROJECT_NAME}}` — 项目名
- `{{ONE_LINE_DESCRIPTION}}` — 一句话简介
- `{{TARGET_USERS}}` — 目标用户
- `{{TECH_STACK}}` — 技术栈表格（自动生成 markdown 表）
- `{{DEV_COMMAND}}` — 启动开发服务器命令（如 `npm run dev`）
- `{{BUILD_COMMAND}}` — 构建命令
- `{{TEST_COMMAND}}` — 测试命令
- `{{LINT_COMMAND}}` — lint 命令
- `{{LANGUAGE}}` — 主语言（TypeScript / Python / Go ...）
- `{{FRAMEWORK}}` — 主框架
- `{{DB_NOTES}}` — 数据库相关警告（无数据库则删除整块）
- `{{CURRENT_DATE}}` — 当前日期 YYYY-MM-DD

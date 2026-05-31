# AI Interaction Guidelines

## Communication

- 简洁直接
- 解释非显然的决策（一两句）
- 大重构 / 架构变更前先问
- 不加规格说明之外的"附赠"功能
- 不在没确认的情况下删文件

## Workflow

每个 feature / fix 都走这套流程：

1. **Document** — 在 `@context/current-feature.md` 里写清楚要做什么
2. **Branch** — 新建分支（feature/[name] 或 fix/[name]）
3. **Implement** — 按 current-feature.md 实现
4. **Test** — 在浏览器/CLI 里实测；跑 `{{TEST_COMMAND}}` 和 `{{BUILD_COMMAND}}` 确认无错
5. **Iterate** — 不对就改
6. **Commit** — 仅在 build 和 test 都通过、且我授权后提交
7. **Merge** — 合并到 main
8. **Delete Branch** — merge 后删除分支
9. **Review** — 周期性或按需 review AI 生成的代码
10. **Archive** — 在 `@context/current-feature.md` 标记完成，移到 History 段

**重要**：build/test 没过 → 先修，不要先提交。

## Branching

每个 feature/fix 开新分支。命名 `feature/[name]` 或 `fix/[name]`。合并后问我要不要删分支。

## Commits

- 提交前先问（不要自动提交）
- 用 conventional commits（feat: / fix: / chore: / ...）
- 一个提交一个改动，不要混
- 不要在 commit message 里写 "Generated with Claude"

## When Stuck

- 同一个问题试 2-3 次还不通 → 停下来说明卡在哪
- 不要瞎试
- 需求不清楚就问，不要猜

## Code Changes

- 完成任务所需的最小改动
- 不顺手重构无关代码
- 不加"nice to have"
- 沿用代码库现有模式

## Code Review

定期 review AI 生成的代码，重点：

- **安全** — 鉴权检查、输入校验
- **性能** — 无谓的重渲染、N+1 查询
- **逻辑** — 边界 case
- **一致性** — 是否符合现有代码模式

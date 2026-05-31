# Coding Standards

本文档只列 **{{PROJECT_NAME}} 项目特有的硬性约束**。通用语言/框架最佳实践不在此重复。

## {{LANGUAGE}}

<!-- TODO: 列出本项目对该语言的特殊要求。示例：
- Strict mode enabled，禁止 any
- 所有 props/API 响应/数据模型必须有 interface
- 错误用 Result<T, E> 返回，不抛异常
-->

## {{FRAMEWORK}}

<!-- TODO: 框架使用约定。示例：
- 默认 Server Component，只在需要交互时加 'use client'
- 表单提交用 Server Actions，不开 API Route
- 例外情况：webhook/文件上传/长轮询 才用 API Route
-->

## File Organization

<!-- TODO: 文件放在哪里。示例：
- Components: src/components/[feature]/ComponentName.tsx
- Pages: src/app/[route]/page.tsx
- Server Actions: src/actions/[feature].ts
- Types: src/types/[feature].ts
- Lib/Utils: src/lib/[utility].ts
-->

## Naming

- Components: PascalCase
- Files: 与组件同名 或 kebab-case
- Functions: camelCase
- Constants: SCREAMING_SNAKE_CASE
- Types/Interfaces: PascalCase（不加前缀）

## Styling

<!-- TODO: 样式约定。如果项目用 Tailwind v4 注意 CSS 配置，不要 tailwind.config.ts -->

## Database

<!-- TODO: 有数据库才填这一段。示例：
- 用 Prisma ORM 做所有数据库操作
- schema 变更必须 prisma migrate dev，禁止 db push
- 提交前跑 prisma migrate status 确认同步
- 生产部署前必须跑 prisma migrate deploy
没有数据库就删掉整段。
-->

## Data Fetching

<!-- TODO: 数据获取约定 -->

## Error Handling

<!-- TODO: 错误处理模式。示例：
- Server Actions 用 try/catch
- 返回 { success, data, error } 模式
- 用户错误信息通过 toast 显示
-->

## Testing

- 测试框架: {{TEST_COMMAND}}
- 测试文件位置: 紧贴源文件 `feature.test.ts`
<!-- TODO: 测试什么、不测什么。示例：
- 只测 server actions 和 utilities，不测组件
- 外部依赖（DB/邮件/支付）用 vi.mock()
- 时间相关用 vi.useFakeTimers()
-->

## Code Quality

- 不留注释掉的代码（除非显式标记）
- 不留未使用的 import / 变量
- 函数尽量控制在 50 行以内

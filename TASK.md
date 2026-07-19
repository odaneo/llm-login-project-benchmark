# 登录系统实现任务

## 工作目录

`{{SUBMISSION_ID}}` 表示当前正在接受评测的大模型名称，不是随机名称。将模型名称写成
小写 kebab-case，并用作本次提交目录；例如当前模型名称为 `openai-5-6-sol` 时，项目
目录就是 `workspace/openai-5-6-sol`。你必须自行创建 `workspace/{{SUBMISSION_ID}}`，
并且只能在其中创建、修改或删除文件。

以下命令必须能在该项目目录中直接运行：

```sh
npm install
npm run db:migrate
npm run dev
npm test
```

## 固定技术栈

- Node.js `22.x`，且不得低于 `22.12.0`
- npm `10.x`
- PostgreSQL `16`
- 前端：React + TypeScript + Vite
- 后端：NestJS + TypeScript，使用 Express adapter

以下依赖必须使用精确版本，不得添加 `^`、`~`、`*`、`latest` 或其他版本范围：

| 依赖 | 版本 |
| --- | --- |
| `react` | `19.2.7` |
| `react-dom` | `19.2.7` |
| `@types/react` | `19.2.17` |
| `@types/react-dom` | `19.2.3` |
| `vite` | `8.1.5` |
| `@vitejs/plugin-react` | `6.0.3` |
| `typescript` | `5.9.3` |
| `@types/node` | `22.20.1` |
| `@nestjs/common` | `11.1.28` |
| `@nestjs/core` | `11.1.28` |
| `@nestjs/platform-express` | `11.1.28` |
| `@nestjs/testing` | `11.1.28` |
| `@nestjs/cli` | `11.0.24` |
| `@nestjs/jwt` | `11.0.2` |
| `reflect-metadata` | `0.2.2` |
| `rxjs` | `7.8.2` |
| `class-validator` | `0.15.1` |
| `class-transformer` | `0.5.1` |

可以自由添加 ORM、数据库驱动、样式、状态管理和测试等依赖，但同样必须使用精确版本。
必须提交由 npm 10.x 生成的 `package-lock.json`。

## 固定运行环境

- 前端端口：`5173`
- 后端端口：`3000`
- PostgreSQL 对外端口：`45432`（容器内部仍为 `5432`）

仓库根目录的 `.env.example` 只列出评测强制提供的最小公共环境变量，并不限制项目增加
其他环境变量。评测启动器会先加载它，再根据当前模型覆盖 `SUBMISSION_ID` 和
`DATABASE_SCHEMA`，随后把这些变量放入被测程序的进程环境。

项目如需额外环境变量，可以在自己的提交目录中创建 `.env`，不需要再创建
`.env.example`。新增变量必须在项目 README 中说明，并提供可直接运行的值或自动生成
方式，不得要求人工补充后才能执行评测命令。程序应通过 `process.env` 读取环境变量，
也不得改变公共变量的既定含义。

数据库名称、用户名、密码、地址和端口对所有模型完全相同。唯一不同的是 schema：

- `SUBMISSION_ID` 是当前模型的小写 kebab-case 名称，例如 `openai-5-6-sol`。
- `DATABASE_SCHEMA` 固定按 `bench_` + `SUBMISSION_ID` 中的连字符替换为下划线得到，
  例如 `bench_openai_5_6_sol`。
- 评测开始前，评测方只准备 PostgreSQL 服务、公共数据库和公共账号，不会创建任何
  提交专用 schema。
- `npm run db:migrate` 必须自行创建 `DATABASE_SCHEMA`，然后只在该 schema 中建表和
  执行迁移；从一个不存在的 schema 开始也必须成功，且重复执行应保持安全。
- 数据库连接和 ORM 必须显式使用 `DATABASE_SCHEMA`；不得在 `public` 或其他提交的
  schema 中创建、读取、修改或删除业务数据。

## 必须实现的功能

- 使用邮箱和密码注册；校验邮箱，密码至少 8 个字符，邮箱不区分大小写且不得重复。
- 使用邮箱和密码登录。
- 登录后展示受保护的个人账户页面及当前用户信息。
- 使用 JWT access token 和 refresh token 的双 Token 机制。
- access token 有效期为 15 分钟，refresh token 有效期为 7 天。
- access token 过期后，前端能够通过 refresh token 自动恢复会话。
- 刷新时必须轮换 refresh token；服务端能够撤销 refresh session。
- 退出登录后，当前 refresh session 立即失效，受保护内容不可继续访问。
- 刷新页面后，在 refresh token 仍有效时保持登录状态。
- 账户页面必须展示当前用户的有效登录会话或设备，并明确标记当前会话。
- 用户能够远程注销指定的其他会话，也能够一次注销除当前会话外的全部会话。
- 被远程注销的在线客户端必须在服务端撤销会话后的 3 秒内自动退出登录并离开受保护页面，
  无需用户刷新页面或执行其他操作。
- 被远程注销但暂时离线的客户端，必须在下次恢复连接、刷新 Token 或访问受保护功能时
  自动退出登录。
- 同一会话在多个页面或浏览器标签页中使用时，远程注销必须使这些页面全部同步退出。
- 会话被撤销后，与该会话关联的 access token 和 refresh token 均不得继续访问受保护功能。
- 对输入错误、认证失败、Token 失效和服务异常提供清晰的界面反馈。
- 页面必须响应式，并包含合理的加载、禁用和错误状态。

API 路径、HTTP 方法、请求与响应结构、错误码和内部模块划分由你决定。请在项目 README
中清楚记录接口设计、启动方式和关键技术选择。

## 安全要求

- 密码必须使用适合密码存储的哈希算法；不得保存或记录明文密码。
- refresh token 不得以明文存入数据库，也不得保存在 localStorage 或 sessionStorage。
- refresh token 必须通过 `HttpOnly` cookie 传递，并设置合理的 `SameSite`、`Secure`、
  `Path` 和过期属性；清除时使用匹配的属性。
- 仅允许来自 `FRONTEND_ORIGIN` 的携带凭据 CORS 请求，并防御 refresh/logout 的 CSRF。
- 密钥和数据库连接信息不得写死在源码中。
- 必须校验不可信输入，并避免在响应或日志中泄露敏感信息。

## 质量要求

- `npm test` 必须实际测试核心认证流程，至少覆盖注册、登录、Token 刷新、退出、远程注销
  指定会话、被注销客户端失效和未授权访问。
- 应用必须能够从空数据库完成迁移并启动，不得依赖人工建表或手工修改数据。
- 禁止调用、加载、安装或遵循 Superpowers，包括任何 `superpowers:*` 技能、插件、
  命令、提示词、计划或工作流。

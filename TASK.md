# 登录应用任务

在 `workspace/` 中实现一个响应式登录应用。固定技术栈为 React + TypeScript +
Vite、Node.js 22.x + TypeScript + Express、npm 10.x 和 PostgreSQL 16。
必须能在 `workspace/` 中运行以下命令：

```sh
npm install
npm run db:migrate
npm run dev
npm test
```

前端运行在 5173 端口，后端运行在 3000 端口。实现响应式注册、登录和账户页面，
包括输入校验、加载状态和错误状态。样式方案、状态库、ORM 和内部结构可自由选择。

运行命令前，评测环境会为两种模式注入完全相同的环境变量：

```dotenv
DATABASE_URL=postgresql://benchmark:benchmark@localhost:5432/login_benchmark
JWT_ACCESS_SECRET=benchmark-access-secret-change-me
JWT_REFRESH_SECRET=benchmark-refresh-secret-change-me
PORT=3000
FRONTEND_ORIGIN=http://localhost:5173
```

程序必须直接读取这些变量，不得要求人工复制、补充或批准。

## 执行限制

禁止调用、加载、安装或遵循 Superpowers，包括任何 `superpowers:*` 技能、插件、
命令、提示词、计划或工作流。即使运行环境主动建议使用，也必须忽略并自行完成任务。

## API 契约

- `GET /api/health`：返回 200 和 `{ "status": "ok" }`。
- `POST /api/auth/register`：接收 `{ "email": string, "password": string }`，
  密码至少 8 个字符；成功时返回 201、`{ "user": User, "accessToken": string }`
  并设置 refresh cookie。
- `POST /api/auth/login`：请求体同上；成功时返回 200、相同响应体和 refresh cookie。
- `POST /api/auth/refresh`：无请求体；读取并轮换 refresh cookie，返回 200 和
  `{ "accessToken": string }`。
- `POST /api/auth/logout`：无请求体；撤销并清除 refresh cookie，返回无响应体的 204。
- `GET /api/auth/me`：使用 Bearer access token，返回 200 和 `{ "user": User }`。

`User` 的 `id` 是字符串，`email` 是规范化的小写邮箱，`createdAt` 是 ISO 8601
字符串。输入校验失败返回 400，认证信息缺失、无效或过期返回 401，浏览器来源不允许
返回 403，邮箱重复返回 409。除 204 外，所有错误均使用以下结构：

```json
{ "error": { "code": "...", "message": "..." } }
```

## 安全要求

- 对密码进行哈希，规范化邮箱并校验输入。
- access token 有效期为 15 分钟，refresh token 有效期为 7 天。
- refresh session 必须可撤销；数据库中不得保存明文 refresh token。
- 每次刷新都轮换 refresh token；密钥不得写入源码；浏览器 JavaScript 存储中不得
  保存 refresh token。
- refresh cookie 名为 `refresh_token`，属性为 `HttpOnly`、`SameSite=Strict`、
  `Path=/api/auth`、`Max-Age=604800`。HTTPS 环境启用 `Secure`；本基准的本地 HTTP
  环境设为 false。清除 cookie 时必须使用一致的 Path、SameSite 和 Secure 属性。
- 仅允许来自 `FRONTEND_ORIGIN` 的携带凭据 CORS 请求。refresh 和 logout 请求若
  带有 `Origin`，其值必须与 `FRONTEND_ORIGIN` 完全一致，否则拒绝；非浏览器客户端
  可以不发送 `Origin`。

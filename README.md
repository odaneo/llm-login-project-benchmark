# 大模型登录项目基准

`TASK.md` 是本基准提供给模型的完整提示词，包含全部任务要求和运行约束。每个模型独立
完成一次无人干预的运行，只限制 60 分钟墙钟时间。

`.env.example` 只是一份最小公共配置模板，任何程序都不会自动加载它。首次准备数据库
时，先将它复制为根目录 `.env`；Docker Compose 会读取实际的 `.env`：

```sh
docker compose up -d
```

需要清空整个数据库时运行：

```sh
docker compose down -v
docker compose up -d
```

评测前，评测方使用根目录实际的 `.env` 准备 PostgreSQL、公共数据库和公共账号。模型
运行时不会自动加载根目录 `.env.example`，也没有任何额外步骤为其注入环境变量。模型必须
参考该模板，在自己的提交目录中创建并加载实际 `.env`，其中 `SUBMISSION_ID` 和
`DATABASE_SCHEMA` 使用当前模型对应的值。评测方不会预建提交专用 schema，模型项目必须
在执行数据库迁移时自行创建。

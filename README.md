# 大模型登录项目基准

`TASK.md` 是本基准提供给模型的完整提示词，包含全部任务要求和运行约束。每个模型独立
完成一次无人干预的运行，只限制 60 分钟墙钟时间。

`.env.example` 只包含本基准强制提供的最小公共配置。模型项目可以在自己的目录中使用
`.env` 定义额外变量，但不需要再提供 `.env.example`，也不得改变公共变量的含义。
使用根目录配置启动 PostgreSQL：

```sh
docker compose --env-file .env.example up -d
```

需要清空整个数据库时运行：

```sh
docker compose --env-file .env.example down -v
docker compose --env-file .env.example up -d
```

运行器会先加载 `.env.example`，再按当前模型覆盖 `SUBMISSION_ID` 和
`DATABASE_SCHEMA`。数据库、用户名和密码对所有模型相同；每个模型只使用自己的 schema。
评测方不会预建提交专用 schema，模型项目必须在执行数据库迁移时自行创建。
为便于复现，每次运行都应随结果记录以下命令的输出：

```sh
docker image inspect postgres:16-alpine --format '{{.Id}}'
```

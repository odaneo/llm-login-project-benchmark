# 大模型登录项目基准

`TASK.md` 是本基准提供给模型的完整提示词，包含全部任务要求和运行约束。每个模型独立
完成一次无人干预的运行，只限制 60 分钟墙钟时间。

## 启动提示词

将仓库加入大模型 Agent 后，发送以下提示词：

```text
请完整阅读仓库根目录的 TASK.md，并严格按照其中的全部要求完成任务。立即开始，全程自主
作出决定，不要向我提问或等待确认，持续实现、运行、测试和修复，直到任务完成或达到规定
的时间限制。
```

`.env.example` 是本基准唯一的环境变量模板。数据库按照如下方式准备，只需要手动准备一次数据库即可，不同的大模型会在同一个数据库内创建不同的 schema：

```sh
docker compose --env-file .env.example up -d
```

需要清空整个数据库时运行：

```sh
docker compose --env-file .env.example down -v
docker compose --env-file .env.example up -d
```

每个模型将根目录 `.env.example` 复制到自己的提交目录并命名为 `.env`。模板中已有的
变量只需修改 `DATABASE_SCHEMA`，其他值保持不变；项目可以按需追加自己的变量。模型
必须在执行数据库迁移时自行创建 `DATABASE_SCHEMA` 指定的 schema。

# 大模型登录项目基准

本基准要求模型完成 `TASK.md`，并叠加其中一种运行协议。模型只能修改
`workspace/`，且不得使用 Superpowers。

使用 `docker compose up -d` 启动 PostgreSQL。重置数据库时运行：

```sh
docker compose down -v
docker compose up -d
```

运行器会在执行提交命令前，为两种模式注入 `TASK.md` 中相同的环境变量。
为便于复现，每次运行都应随结果记录以下命令的输出：

```sh
docker image inspect postgres:16-alpine --format '{{.Id}}'
```

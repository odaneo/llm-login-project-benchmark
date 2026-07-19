# Login Project Benchmark V1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建一套简短、可修改的登录系统大模型编程基准骨架。

**Architecture:** 根目录保存不可由参赛模型修改的共同规格和运行环境；`workspace/` 保存每次运行的模型产物。两种模式共享 `TASK.md`，仅叠加不同协议。

**Tech Stack:** Markdown、JSON、Docker Compose、PostgreSQL 16

## Global Constraints

- Agent 只限制 60 分钟墙钟时间，不限制步骤、Token、费用、修改或命令次数。
- Agent 允许联网搜索与下载依赖，全程无人工回复。
- 第一版内容保持简短，应用代码不属于本次交付。

---

### Task 1: 基准任务与运行环境

**Files:**
- Create: `README.md`
- Create: `TASK.md`
- Create: `benchmark.json`
- Create: `.env.example`
- Create: `docker-compose.yml`

- [ ] 写入固定技术栈、API 契约、标准命令和 PostgreSQL 环境。
- [ ] 使用 JSON 解析和 `docker compose config` 验证配置。

### Task 2: 模式协议与模型工作区

**Files:**
- Create: `protocols/ONE_SHOT.md`
- Create: `protocols/AGENT.md`
- Create: `workspace/.gitkeep`

- [ ] 写入一次输出的文件块格式和无人干预 Agent 的时间规则。
- [ ] 检查两份协议都引用同一份 `TASK.md`，且只允许修改 `workspace/`。

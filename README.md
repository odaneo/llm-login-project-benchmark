# LLM Login Project Benchmark

This benchmark asks a model to implement the task in `TASK.md` together with
one protocol prompt. Models may edit **only** `workspace/`.

Start PostgreSQL with `docker compose up -d`. To reset the database, run:

```sh
docker compose down -v
docker compose up -d
```

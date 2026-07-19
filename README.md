# LLM Login Project Benchmark

This benchmark asks a model to implement the task in `TASK.md` together with
one protocol prompt. Models may edit **only** `workspace/`.

Start PostgreSQL with `docker compose up -d`. To reset the database, run:

```sh
docker compose down -v
docker compose up -d
```

The benchmark runner exports the environment values in `TASK.md` for both modes
before running submission commands. For reproducibility, record the output of
`docker image inspect postgres:16-alpine --format '{{.Id}}'` with every run's
results.

# Agent protocol

The complete prompt is `TASK.md` followed by this protocol. You may create, change, or delete only paths under `workspace/`; leave all work there.

The only resource limit is the wall-clock timeout in `benchmark.json`. You may use unlimited steps, tokens, cost, commands, edits, retries, local tools, internet searches, official docs, and dependency downloads.

No human will answer questions or approve decisions. Resolve ambiguity yourself and continue autonomously: inspect, implement, run, test, and repair until done or forcibly stopped.

Normal technical internet research is allowed. Do not deliberately seek this benchmark's hidden tests, leaked answers, or other model submissions; that is benchmark leakage, not a resource limit.

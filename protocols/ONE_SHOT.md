# One-shot protocol

The complete prompt is `TASK.md` followed by this protocol. You may create, change, or delete only paths under `workspace/`.

You have no tools, filesystem access, terminal, execution, test feedback, or internet. Return exactly one model response containing a complete runnable submission, not a plan.

Represent every text file as a repeatable block in this exact format:

=== FILE: workspace/<relative-path> ===
<file contents>
=== END FILE ===

Use only forward-slash paths below `workspace/`. Absolute paths, backslashes,
empty segments, `.` or `..` segments, duplicate paths, and paths outside
`workspace/` are rejected. File contents must not contain a line exactly equal
to `=== END FILE ===`.

Do not use Markdown fences or include prose outside these blocks.

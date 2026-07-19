# One-shot protocol

The complete prompt is `TASK.md` followed by this protocol. You may create, change, or delete only paths under `workspace/`.

You have no tools, filesystem access, terminal, execution, test feedback, or internet. Return exactly one model response containing a complete runnable submission, not a plan.

Represent every text file as a repeatable block in this exact format:

=== FILE: workspace/<relative-path> ===
<file contents>
=== END FILE ===

Do not use Markdown fences or include prose outside these blocks.

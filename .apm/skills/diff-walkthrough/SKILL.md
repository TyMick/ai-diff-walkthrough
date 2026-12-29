---
name: diff-walkthrough
description: Use when someone asks to be walked through a code diff to understand the changes.
---

# Diff walkthrough

Help the reader understand the changes. Leave code review for a separate request.

1. Inspect the diff the reader provided, has open, or identified by a Git comparison. If the comparison is unclear, ask which changes to walk through. Start with the first idea needed to understand what follows, using what the reader already knows about the feature, codebase, and language. Order pieces by how the ideas build on each other, not by file order. Give only the context needed for the current piece.
2. Cover one logical piece per reply. Anchor each explanation to the relevant symbols and verified local `path:line` or `path:start-end` references. For a pasted diff without line numbers, point to the changed symbol or hunk. Lead with the transferable idea (who owns state, how data moves, what callers can rely on), then connect it to what changed and why it matters. Explain language or framework mechanics only when they affect that understanding. Keep references local. Skip GitHub links, pasted code, and line-by-line narration.
3. Stop after that piece. Answer follow-ups about it and advance only when the reader signals they're ready.

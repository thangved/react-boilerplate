---
name: general-purpose
description: Shortcut to the general-purpose subagent — multi-step research and implementation tasks, including code changes. Use for open-ended tasks that need search plus edits.
---

Delegate this request to the **general-purpose** subagent via the Agent tool (`subagent_type: general-purpose`).

- Treat any text the user typed after `/general-purpose` as the task; if there is none, ask what to do.
- State explicitly whether the subagent should only research or may write code, and list any files or constraints it must respect.
- The subagent has full tool access, so include the safety boundary in the prompt (e.g. "do not run shell commands unless asked", "do not commit").
- Return the subagent's result, then verify file changes yourself before reporting success.

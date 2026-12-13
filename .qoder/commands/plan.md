---
name: plan
description: Shortcut to the Plan subagent — designs an implementation plan, identifies critical files, and weighs architectural trade-offs. Use before starting a non-trivial feature or refactor.
---

Delegate this request to the **Plan** subagent via the Agent tool (`subagent_type: Plan`).

- Treat any text the user typed after `/plan` as the task; if there is none, ask what to plan.
- Provide full context: the goal, relevant files already known, constraints, and anything already ruled out.
- Return the subagent's plan: ordered steps, files to touch, risks, and open questions. Do not write code unless the user explicitly asks to proceed.
- Do not design the plan yourself; this command exists only to route the work to Plan.

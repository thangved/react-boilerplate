---
name: statusline-setup
description: Shortcut to the statusline-setup subagent — configures the custom status line from shell configs and updates settings.json.
---

Delegate this request to the **statusline-setup** subagent via the Agent tool (`subagent_type: statusline-setup`).

- Treat any text the user typed after `/statusline-setup` as the requested status line content; if there is none, ask what they want displayed.
- The subagent reads shell configs, writes the status line script, and updates `settings.json`.
- Show the user the resulting script path and exact settings change before considering the task done.

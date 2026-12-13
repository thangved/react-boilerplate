---
name: qoder-guide
description: Shortcut to the qoder-guide subagent — answers questions about Qoder CLI features, skills, agents, MCP servers, settings, hooks, and IDE integrations.
---

Delegate this request to the **qoder-guide** subagent via the Agent tool (`subagent_type: qoder-guide`).

- Treat any text the user typed after `/qoder-guide` as the question; if there is none, ask what they want to know.
- Ask for a concise answer grounded in the official Qoder CLI docs, with source links.
- This is a Q&A workflow: do not modify project files in response to this command.

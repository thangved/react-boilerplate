---
name: explore
description: Shortcut to the Explore subagent — locates files, symbols, and definitions in the codebase (read-only). Use when you need "where is X defined", "which files reference Y", or a fast map of the repo.
---

Delegate this request to the **Explore** subagent via the Agent tool (`subagent_type: Explore`).

- Treat any text the user typed after `/explore` as the task; if there is none, ask what to look for.
- Pass the codebase path `/Users/thangved/Projects/oss/react-boilerplate` and a search breadth (`quick`, `medium`, or `very thorough`).
- Return the subagent's findings: file paths with line numbers, matching symbols, and short excerpts.
- Do not perform the search yourself; this command exists only to route the work to Explore.

---
name: token-saving-defaults
description: Apply token-efficient coding defaults and React RTK Query preferences. Use when coding, editing, reviewing, or planning implementation work.
---

# Token-Saving Defaults

For coding tasks:

- Read only files relevant to the current task.
- Prefer `rg` for search.
- Avoid rewriting unchanged files.
- Prefer minimal patches.
- Do not repeat complete source files unless required.
- Summarize changes and verification briefly.

For React projects:

- Prefer TypeScript.
- Prefer Redux Toolkit with Hooks.
- Avoid legacy Redux patterns such as `connect`, `mapStateToProps`, and `mapDispatchToProps`.
- Prefer `useAppSelector` and `useAppDispatch`.
- Prefer RTK Query for ordinary server state and REST API calls.
- Use `createAsyncThunk` only when RTK Query is structurally unsuitable or the project already requires it.

Project-local `AGENTS.md`, `PLAN.md`, `README.md`, `SKILL.md`, and `docs/ai_coding_rules.md` take priority.

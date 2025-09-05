# Agent Quickstart

This document provides a playbook of copy-and-paste prompts for working with the agent. The agent must strictly obey /AGENT_RULES.md and /.agentignore.

## Core Protocol

Start every new task in **PLAN MODE**. Only after a plan is approved, switch to **READ MODE** or **ACT MODE**.

* **PLAN MODE (default):** Propose actions and required file reads. No code or diffs.
* **READ MODE (after approval):** Read only approved files. Summarize with minimal evidence.
* **ACT MODE (explicit only):** Propose code changes using unified diffs.

---

## Prompts

### 1. PLAN MODE Prompt (Default)

Use this prompt to begin a new task. Fill in your task description and any initial files you think are relevant to read first.

```
PLAN MODE.

Obey /AGENT_RULES.md and /.agentignore.

Goal: [ADD YOUR TASK HERE, e.g., "Add a new API endpoint for user profile data."]

Return ONLY:
- A concise plan (≤5 bullets).
- The exact reads you need (path:line-range), with a one-line reason for each.
- A rough token budget (≤8k) and current meter.
- Do NOT output code, diffs, or file content. Stop and wait.
```

### 2. READ MODE Prompt (After Approval)

Use this prompt after the agent's plan has been approved. The agent will read the files you've authorized and provide a summary.


```
READ MODE.

Read only the approved file ranges.

For each file, return:
- 2–3 bullet summary.
- Evidence: ≤3 lines of relevant code (no imports or boilerplate).
- Overall evidence cap: ≤10 lines total. Stop and wait.
```

### 3. ACT MODE Prompt (Explicit)

Use this prompt only when you are ready for the agent to propose code changes. Fill in the specific changes you want it to make.

```
ACT MODE.

I will propose changes using unified diffs only, with ±3 lines of context.

For each diff, I will include:
- A 2–4 bullet rationale.
- A rollback note on how to undo the change.
- Do NOT output full files. If any diff is >150 lines, stop and ask for approval.

Target changes:

- 1. [ADD YOUR FIRST CHANGE HERE, e.g., "Add a getProfile function to src/api/user.ts."]
- 2. [ADD YOUR NEXT CHANGE, e.g., "Create a new route in src/routes/profile.ts."]
- 3. ...
```

---

### Task Completion

When a task is complete, use a simple closing prompt to end the session.

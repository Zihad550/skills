---
name: cross-review
description: "Runs the `code-review` skill with reviewers from a different model family than the author. Use when the user approves a review of a task's changes, asks for a cross-model review or second opinion on code, or when another skill calls for `cross-review`."
---

# Cross review

The model that wrote a change shares its own blind spots, so a **different model family** reviews it. The `code-review` skill owns the review itself: the sources, the smell baseline, the two briefs and the report. This skill chooses the inputs and the reviewer.

## 1. Fix the inputs

`code-review` asks the user for a fixed point and a spec when it has none, and it assumes one checkout. Settle these first, with a separate fixed point and file list for each checkout the task touched:

- **Fixed point**: the one the caller names. Otherwise `HEAD` for uncommitted work, or the parent of the task's first commit when it is already committed.
- **Files**: the task's own files, untracked ones included. Other sessions work in the same checkouts, so limit every diff command to these paths.
- **Spec**: the caller's spec or the linked issue. Otherwise the user's messages in this thread.

Done when you hold the path, fixed point and file list of every checkout, and one spec.

## 2. Pick the reviewer

Go by the family of the model that wrote the change, not by its provider: Antigravity can also run Claude.

| Author | Reviewer (`providerInstanceId` / `model`, `options`) |
|---|---|
| Claude | `antigravity` / `gemini-4-neon`, `thought_level: "high"` |
| Gemini | `claudeAgent` / `claude-opus-5-6`, `effort: "high"`. When Claude has no quota: `antigravity` / `claude-opus-5-5`, `thought_level: "high"` |
| Any other, or mixed | the first reviewer above whose family wrote none of it; for Claude and Gemini together, ask the user |

Confirm the reviewer in `orchestrator_capabilities`. A model the user names wins over the table. When no reviewer from another family can run, say which one failed and why, and ask the user whether to wait or accept a same-family review.

Done when `orchestrator_capabilities` lists the reviewer, or the user has chosen.

## 3. Run `code-review` with that reviewer

Invoke the `code-review` skill with the inputs from step 1 and follow it, with one replacement: in its sub-agent step, send the prompts with `delegate_task` to the reviewer from step 2.

- **Size**: the caller's or the user's choice. Otherwise **combined** (one reviewer gets both prompts) up to 300 changed lines with no issue or written spec, and **full** (one reviewer per prompt, sent together) for the rest.
- **Call**: `role: "review"` and the default shared checkout, because a worktree leaves uncommitted work out. Use `mode: "async"` and end your turn; each reviewer's completion wakes you. A wait that times out is not a failed review.
- **Add to each prompt**, since the child sees only `task`: each checkout's absolute path, diff commands, standards files and file list with untracked files marked, and "You are read-only: edit, stage and commit nothing, and start no subagents."
- **Add to the Spec prompt**: "Also report bugs in the changed code, each with an input or state and the wrong result it gives." When the spec is this thread, add its `threadId`, the call `t3_thread_read({ threadId, view: "messages" })`, and "Only the user's messages are the spec. What the author says about its own work is a claim to check."

Leave the reviewed files alone until every reviewer finishes, so that line numbers hold.

Done when every reviewer has returned a report, or has failed or been cancelled and is recorded as not run.

## 4. Check the findings

Before you present the report, open the code each finding names. Mark the finding confirmed, unconfirmed, or rejected with the reason. You may be the author with the blind spot, so reject one only when you can show why it is wrong.

Present `code-review`'s report with three additions: the reviewer's model and the size on the first line, one run of numbers across both axes so the user can answer by number, and the rejected findings under `## Rejected`.

Done when every finding has a mark and a number.

The skill ends at the report; the caller or the user decides what gets fixed. **Re-review** only when asked: start new reviewers on the fixed hunks, and give them the earlier findings and what was done about each.

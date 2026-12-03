---
name: progress-doc
description: "Create or refresh a local progress document for an issue, PR, or coding task. Use when starting tracked work, when the user asks for a progress document or status refresh, and after meaningful milestones in a session that owns one. Show the problem, plan, milestones, validation, blockers, and next actions without making the user read the diff. Usage: /progress-doc [issue-or-pr-target]."
---

# Progress doc

Bring one local Markdown document in sync with the current work. Create it when missing. Reconcile it when present. Keep it useful as a one-minute status review, not as a session transcript.

## Steps

1. **Resolve the target and path.** Take the issue or PR from the arguments, or infer it from the current conversation and branch. Use the primary issue the change resolves as `<target>`; link the other issues it addresses in the document. Use `pr-<n>` for a PR with no linked issue. For work with no issue or PR, use a short kebab-case branch or task name. Ask when the target remains ambiguous.

   Write to `<root>/tmp/draft-progress-<target>.md`, where `<root>` is the current project root or worktree. The `draft-` prefix lets draft sidebars recognize the file. Create `tmp/` when missing. Keep the file local: when `git check-ignore -q tmp/` fails, add `tmp/` to `$(git rev-parse --git-path info/exclude)`. Use one document for the worktree even when it addresses several issues.

   Done when one target and one ignored output path are settled.

2. **Collect the evidence.** Read the existing document first and preserve its accurate milestone history. Read the relevant issue or PR, including its asks and unresolved discussion. Inspect the current conversation for user decisions, separate question drafts, and validation output. Inspect the worktree status, branch commits, and diff with read-only commands. Use read-only code searches to settle the current plan and next action.

   Record only validation results shown by tool output or reported by the user. Label each result with its command and when it ran. Keep this run read-only apart from the progress document and the local exclude file. Extra validation requires a separate user request.

   Done when every ask, milestone, plan change, blocker, and validation entry is supported by evidence or marked unknown.

3. **Write the document.** Start with:

   ```text
   Status: <In progress | Blocked | Waiting for user | Waiting for review | Complete>
   Last updated: <current local date and time>
   Next: <one sentence naming the immediate action>
   ```

   Then use these sections:

   - **Issue**: the problem, requested outcome, scope, source link, and every other issue the change addresses.
   - **Plan**: a checklist of intended work. Mark completed items and revise items when the plan changes.
   - **Progress**: dated entries for meaningful outcomes, decisions, and validation results, newest first. Include important file or command references. Omit routine tool calls and file-by-file narration. Correct inaccurate or superseded entries in place.
   - **Validation**: checks run and their results. Say `Not run` when there is no result.
   - **Next**: ordered, concrete actions needed to finish the current plan.
   - **Blockers**: one line for each unresolved question or external dependency that blocks progress. Link the separate question draft when one exists; otherwise write `Question draft needed: <short question>`. Keep non-blocking questions in their separate drafts. When an answer arrives, remove the blocker and record the decision under **Progress**.

   Keep the document local and uncommitted. Link relevant files, issues, and commands instead of copying code or diffs.

   Done when the status block is current, every section reflects the evidence, the history is accurate, and the next action is clear without reading the diff.

4. **Report.** Reply with the absolute document path and its current status. Leave the document itself out of the chat reply. Done when the user can open the document from the reported path.

## Ongoing updates

When another skill asks for ongoing updates, own this document for the rest of that task. Run these steps again after each meaningful milestone, blocker, plan change, or validation run. One update may cover several related changes in the same milestone. A manual invocation performs one refresh unless ongoing updates were requested.

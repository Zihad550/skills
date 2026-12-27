---
name: reflect
description: "Reflect on this conversation: turn each mistake and correction into a rule, route it to where it will be enforced, and apply the ones you pick."
argument-hint: "[lesson | earlier session]"
disable-model-invocation: true
---

# Reflect

Turn what went wrong in this conversation into rules that stop it happening again. A **lesson** is one mistake plus the rule that would have prevented it. Every lesson lands in the repo the conversation worked in, in the place that enforces it best.

The input is this conversation by default. An argument changes it:

- **A lesson** (`/reflect always run vitest with --pool=forks`): skip step 2 and take that lesson as the only entry.
- **An earlier session** (`/reflect the session that set up devvm`): find it with atuin's thread tools (`atuin_threads_search`, then `atuin_threads_read`) and collect from its record instead.

## Steps

1. **Prepare.** Load the `writing-for-agents` skill; its style governs every rule you write. When the repo root has no `CODING_STANDARDS.md`, create it from [`CODING_STANDARDS-TEMPLATE.md`](CODING_STANDARDS-TEMPLATE.md). Then read the repo's `AGENTS.md` for judgement-call code rules (how to write code, comments, or tests) and carry each into step 6 as a `move` lesson. Done when the skill is loaded, the file exists, and every such rule is listed.

2. **Collect the mistakes.** Go through the conversation for every moment the work was corrected: the user pushed back, asked "why did you", reverted a change, rejected a draft, or relayed a reviewer's requested change; plus any mistake you caught yourself. For each, write what happened and what should have happened, quoting the user's words or naming the tool call. Where several attempts failed before one worked, compare the last failure with the fix and name the difference: that difference is the root cause the rule targets. Drop any entry you cannot trace to a quote or a tool call. When no entry survives, say there is nothing to learn, suggest `/retro` when the session had friction nobody corrected, and stop. Done when every correction in the conversation has a traced entry.

3. **Write the rule.** One imperative line per mistake, stating the behaviour to follow, plus the reason when it isn't obvious. Leave the case itself (issue and PR numbers, names, quotes) out of the rule: it goes in the lessons file and the commit message. Pitch it at the class of mistake, not the instance: "search `src/components/base/` for a component that already renders it before adding one", not "use StatusTag for badges". Done when each rule would have prevented its mistake and would also catch the next mistake of the same kind.

4. **Route each rule** to the first home that fits. Code rules belong to the review, which reads only the diff and has room for them. `AGENTS.md` loads into every session, so it holds only navigation pointers and process rules a diff never shows.
   - **A mechanical code rule** (a fixed pattern a linter or regex can match: a banned API, an import shape, a file location): a deterministic check in the repo's guardrail, whichever is cheapest: its linter, the check script its `AGENTS.md` names (such as `.agents/scripts/check-diff.py`), a pre-commit hook, or a CI job. A repo with no guardrail is a lesson of its own: propose one.
   - **A judgement-call code rule** (consistency across files, matching the surrounding style): the repo's `CODING_STANDARDS.md`, which the `code-review` Standards reviewer reads.
   - **A workflow** (a sequence of steps the agent skipped or ran out of order): the skill that owns that workflow, or a new skill when no skill owns it. Skill sources live in the skills repo, `~/hq/skills` on the host and `~/skills` in a devvm VM; edit or create them there.
   - **A browser-testing gotcha** (locators, mocks, test data): the repo's browser-testing doc, when its `AGENTS.md` points to one (such as `docs/agents/browser-testing.md`).
   - **A navigation miss** (the agent searched long for a file or fact): a navigation pointer in the file the agent already reads at that moment, usually the owning skill or `AGENTS.md`.
   - **A process rule** no skill owns (how to stage, commit, ask, or scope work): the section of the repo's `AGENTS.md` it belongs to, following that file's "Keeping this file current" section; the Failure log only when no section fits.

   The target is always a file in the repo you are working in, never a user-level file such as `~/.claude/CLAUDE.md`. Done when every rule has one target file and section.

5. **Check against what exists.** Search each target for a rule that already covers the lesson: when one does, the lesson sharpens that rule instead of adding a new one. Also find rules the lesson contradicts, and rules the user overruled in this conversation (a teammate or the CTO allowed it): those become removals. A code rule the lesson touches in `AGENTS.md` moves to its check or `CODING_STANDARDS.md`. Done when each lesson is marked add, sharpen, remove, or move.

6. **Write the lessons file and wait.** Write the lessons to `<root>/tmp/draft-reflect-<slug>.md`, where `<root>` is the session's project root and `<slug>` is the issue, PR or topic of the conversation. Create `tmp/` when missing, and when `git check-ignore -q tmp/` fails, add `tmp/` to `$(git rev-parse --git-path info/exclude)`. The `draft-` prefix lets draft sidebars list the file. A later run on the same conversation updates that file and keeps the number of every lesson already in it.

   Number the lessons, most severe first (the cost of the mistake, not how loud the correction was). Give each one the rule text, add, sharpen, remove or move, the target file and section, and the quoted correction behind it. When the session also had friction nobody corrected (a long search, an expensive tool call, missing information), end the file with one line suggesting `/retro`.

   Reply with the file's absolute path, the number of lessons, and the question which numbers to apply; the lessons themselves stay in the file. Then stop until the user picks. Done when the file exists and the user has said which numbers to apply.

7. **Apply the picks.** Read the lessons file again, because the user may have edited it, and make exactly the chosen edits. In `AGENTS.md`, edit only the lines for the picked lessons and leave every other line as it is, because the file may be shared across worktrees and running sessions. For a check, show that it fires on the offending line and count its hits on the current code before keeping it. Done when every picked lesson is applied and nothing else changed.

8. **Report.** Mark each lesson in the file as applied or skipped, then list each file you edited and what changed. Say plainly when an edited file is untracked (check `.git/info/exclude`: a file listed there never shows in `git status`). For a skill change, follow the `ship-skill` skill's commit, register, and install steps. When an edited file is tracked, offer to commit only this run's edits, because uncommitted edits mix with those of parallel sessions: compare `git diff` with the edits you made, then name and leave out any hunk you did not write. Done when the user can see every edit without running `git status`, and has the commit offer when a tracked file changed.

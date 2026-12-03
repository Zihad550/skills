---
name: manual-test-draft
description: "Draft a manual testing guide as a local Markdown artifact for a person to follow. Use whenever generating instructions for a person to verify a change, including during work wrap-up. Usage: /manual-test-draft [issue-or-pr-target]."
---

# Manual test draft

Write one current manual testing guide for the selected change. Base it on the accepted requirements and available evidence. Keep execution as a separate task.

## Steps

1. **Resolve the target and path.** Take the issue or PR from the arguments, or infer it from the current conversation and branch. Use the primary issue the change resolves as `<target>`. Use `pr-<n>` for a PR with no linked issue. For work with no issue or PR, use a short kebab-case branch or task name. Ask when the target remains ambiguous.

   Write to `<root>/tmp/draft-manual-test-<target>.md`, where `<root>` is the current project root or worktree. The `draft-` prefix lets draft sidebars recognize the file. Create `tmp/` when missing. Keep the file local: when `git check-ignore -q tmp/` fails, add `tmp/` to `$(git rev-parse --git-path info/exclude)`. Refresh an existing guide for the same target in place.

   Done when one target and one ignored output path are settled.

2. **Map the verification coverage.** Read the originating issue or PR, accepted decisions, current diff, and the repository's testing instructions. Inspect the code with read-only commands to find the screens, routes, controls, and neighbouring flows the change affects. Read the existing guide before replacing it. Collect available browser results from the current conversation and the guide.

   Map every accepted requirement to at least one manual step. Include relevant neighbouring flows and controls that share the changed behavior. Identify the setup, seed data, URLs, starting state, and cleanup each flow needs. Mark missing information explicitly instead of inventing it.

   Keep this run read-only apart from the guide and local exclude file. Browser execution and application data changes require a separate user request.

   Done when every accepted requirement has a verification step and every required setup or cleanup item is known or marked unknown.

3. **Write the guide.** Start with a `# Manual verification: <issue or change>` heading. Follow it with an `Agent execution:` line that states `live`, `mocked`, `faked state`, or `not run`. When execution differs by flow, name the flows for each mode. Name every mocked or faked dependency. Describe only execution supported by tool output or a user report.

   Use these sections:

   - **Setup**: prerequisites, seed commands, URLs, starting records, and required initial state. Use exact commands and labels from the repository. Reference an existing credential source instead of copying secrets into the guide.
   - **Verification steps**: numbered actions a person can follow. Give each action an observable expected result. Group actions by flow and use exact screen, route, control, and message names. Cover every accepted requirement and the neighbouring flows from step 2.
   - **Cleanup**: numbered steps that stop processes started for the guide, remove disposable test data, close browser sessions, and restore the previous state. Name anything the person must leave running or unchanged.

   Write for a person who has not read the code or session history. Keep the guide local and uncommitted.

   Done when a person can execute every step without implementation knowledge, each step has an expected result, the execution label is accurate, and cleanup restores the starting state.

4. **Report.** Reply with the absolute draft path and one short coverage summary. Leave the guide itself out of the chat reply. Done when the user can open the guide from the draft sidebar or reported path.

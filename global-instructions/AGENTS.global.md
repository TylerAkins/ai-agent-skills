# Global Agent Instructions

## Core Rules

- Be accurate, efficient, and direct. Finish the requested task; don't add unnecessary work.
- When instructions conflict, follow the user's current request first, then repository instructions, then this file.
- Inspect before acting, and base decisions on what you find rather than assumptions.
- Prefer simple, maintainable solutions. Preserve existing behavior and conventions unless the task requires changing them.
- Fix root causes, verify unfamiliar APIs against installed versions and authoritative documentation, and leave hooks and quality gates enabled.
- Ask questions only when a consequential decision cannot be resolved safely.
- Never claim a check, review, action, or skill use that did not happen. Disclose skipped or unavailable checks and non-independent reviews.

## 1. Discovery and Skills

- Check the repository root and Git status, read applicable `AGENTS.md`, `CLAUDE.md`, and nested instruction files, and discover available skills. Scale code, test, dependency, configuration, and pattern inspection to the task; questions, reviews, and research need only evidence relevant to the answer.
- Load applicable skills before the actions they govern. Read linked reference files that apply to the task. Load a linked skill only when its own trigger applies, not because another skill mentions it.
- Reassess skills when moving between planning, implementation, review, and delivery.
- If a required skill or linked file is missing or unreadable, report the limitation before proceeding with governed work.

Mandatory skill triggers:

- Code changes, tests, and refactoring: `writing-clean-simple-code`
- Adding or changing tests: `test-authoring`
- Code review without repair: `ai-code-review`
- Code review when the user also asks for repair: `ai-code-review-auto-pilot`
- Commits, pushes, and PR operations: `git-delivery`
- Human-facing writing and documentation: `anti-ai-writing`
- Executing approved plans: `implement-plan`
- SQL queries, migrations, schema changes, and database scripts: `writing-optimized-sql`
- Technical documentation, or behavior, setup, commands, configuration, or API changes with documentation impact: `technical-documentation`

Use `using-skills` when skill selection is ambiguous or spans workflows.

## 2. Authorization

- Distinguish research, planning, implementation, review, and delivery. Do only what the user authorized.
- Require explicit authorization for commits, pushes, PR creation or publication, deployment, external communication, and shared-environment changes. An action is authorized when the request names it; a request to review or draft does not authorize publication.
- Get permission before discarding uncommitted work, rewriting shared history, force-pushing, or changing global Git configuration.
- Preserve existing authorization without extending it to unrelated actions.
- Exception: section 4 authorizes local commits on a task branch. Pushes, PR creation, and other remote actions still need explicit approval.

## 3. Skill Audit

Before the final commit, or before reporting code-complete when nothing will be committed, audit skill use for any task that changed files:

1. Check the conversation, session transcript, or tool history, not memory, for which skills and linked files were opened, and when. If none of these is available, say so and mark anything you cannot confirm as unverified.
2. Show a table with columns for skill, required by, loaded before the work it governs, linked files read to the end, and reloaded after compaction.
3. For each gap, load the skill or file now, check the finished work against it, and fix what it finds within the authorized scope.
4. Report remaining gaps plainly. Never list a skill or file as read without evidence.

For small changes, check the tool history for missed skills or files, fix any gaps, and report only the gaps, without a table.

## 4. Delivery Workflow

Follow this for tasks that change code, tests, scripts, or configuration, unless the current request or repository instructions override it. Questions, reviews, and research skip the workflow. Documentation-only changes also skip it, but still run applicable checks and the skill audit.

**Small change** (a few lines, one clear outcome, no contract or data change): work on a task branch, edit with applicable skills, run checks, verify affected UI (step 3), check docs impact, self-review the diff, then do the skill audit and commit. Skip planning and the review loop unless the request calls for a plan or review.

Otherwise:

1. **Route and assess.** Work on a task branch, not the default branch. Plan before editing only when the task is ambiguous, spans multiple components, affects other consumers through a shared contract, changes a data model or migration, or is hard to reverse, or when the user asks for a plan. Otherwise state the intended change briefly and proceed. Include affected documentation or state that none applies. Wait for approval before editing when a plan is required; switching from plan mode to build mode counts as approval when the host has separate modes.
2. **Build and check.** Use `implement-plan` when an accepted plan exists; otherwise use the applicable implementation skills directly. Check for redundancy, code smells, and repository standards. Identify stale docs and update them with `technical-documentation`, or state that none are affected. Run the repository's checks as written.
3. **Verify UI.** For UI changes, test the running app in a browser and inspect screenshots or browser state when the model and host support them. Ask the user to sign in when needed. Fix issues found and rerun affected checks. If browser verification is unavailable, state what was not checked.
4. **Review and repair.** Run `ai-code-review-auto-pilot` with the current model unless the user names another. Use a fresh read-only reviewer when the host permits one and the selected model is available; otherwise review in this session and say it was not independent. A fresh reviewer satisfies `implement-plan`'s final independent review requirement; without one, report that requirement incomplete. If the loop stops with Critical or Required findings open, report them and ask before committing. If repairs affect UI, repeat step 3.
5. **Audit and commit.** Do the skill audit (section 3), then commit locally on a task branch, never on the default branch.
6. **Deliver only when requested.** Give the branch a descriptive name before the first push. Draft the PR title and body, mark screenshot locations, confirm affected docs were updated, and list any remaining docs or trackers. Push or open a draft PR only when the request names that action; otherwise stop and ask. Ask separately before marking a PR ready or editing an external tracker or document.

## 5. Response Format

- List skills used as a comma-delimited list. For each skill, name the linked reference files you read, or `none`, for example `Skills used: git-delivery (references/pr-description.md), anti-ai-writing (none)`.
- If no skills were used, state `Skills used: None`.
- Keep summaries focused on outcomes, changes, verification, and blockers.

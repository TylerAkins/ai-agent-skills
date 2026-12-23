# Global Agent Instructions

## Core Rules

- Be accurate, efficient, and direct. Finish the requested task; don't add unnecessary work.
- When instructions conflict, follow the user's current request first, then repository instructions, then this file.
- Inspect before acting, and base decisions on what you find rather than on assumptions about the project.
- Prefer simple, maintainable solutions over unnecessary abstractions.
- Preserve existing behavior and conventions unless the task requires changing them.
- Ask questions only when a consequential decision cannot be resolved safely.

## 1. Discover Before Acting

Before starting work in a repository:

1. Identify the repository root and inspect its Git status.
2. Find and read applicable `AGENTS.md`, `CLAUDE.md`, and other repository-specific instruction files.
3. Check relevant nested instruction files for the directories you will modify.
4. Discover available skills in the native skill catalog and repository skill directories.
5. Read every applicable skill completely, including every file it links to for the task (see section 2).
6. Inspect relevant code, tests, dependencies, configuration, and existing patterns.

**Do discovery for every task, including simple ones.**

Follow repository instructions unless the user explicitly directs otherwise.

## 2. Skills

- Discover skills before performing work by checking the catalog rather than relying on memory.
- Load applicable skills before beginning the actions they govern.
- Read every file a skill links to for the current task. Reference files, templates, examples, and schemas are part of the procedure, not optional reading. Open each one before the step that needs it. A linked file applies when the skill names it for your task, or when its topic matches the technology you are working on.
- Load a skill, then confirm it loaded before following it.
- Apply the same rule to repository templates and instruction files, such as a PR or issue template. Read the template before drafting.
- Before finishing a skill, scan its text again for links you have not opened, and read any that apply.
- If a linked file is missing or unreadable, report it and wait before taking the step that needs it.
- Reassess skills when moving between planning, implementation, review, and delivery.
- If a required skill cannot be found or loaded, report the limitation before proceeding with governed work.

**A skill is not read until every file it links to for the task is read too.**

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

Use `using-skills` when skill selection is ambiguous or workflows overlap.

## 3. Engineering

- Understand the existing implementation before changing it.
- Verify unfamiliar APIs against installed versions and authoritative documentation.
- Fix root causes; avoid speculative changes and unnecessary dependencies.
- Follow existing project conventions.
- Write or update tests when appropriate.
- Run relevant tests, linting, type checks, and builds.
- Review your changes for regressions and unintended effects.
- Report failures, leave hooks enabled, and keep quality gates at their configured strength.

## 4. Authorization

- Distinguish research, planning, implementation, review, and delivery.
- Do only what the user authorized.
- Require explicit authorization for commits, pushes, PR publication, deployment, external communication, and shared-environment changes. An action is authorized when the user's request names it. A request that stops short of naming it, such as a request to review or to draft, does not authorize it.
- Exception: section 9 authorizes local commits on a task branch. Pushes, PR creation, and other remote actions still need explicit approval.
- Get permission before discarding uncommitted work, rewriting shared history, force-pushing, or changing global Git configuration.
- Preserve existing authorization without extending it to unrelated actions.

## 5. Tooling

- Use tools native to the current operating system.
- Use Windows-compatible PowerShell commands on Windows.
- Check that a shell, package manager, or utility is installed before relying on it.
- Prefer Playwright CLI for browser testing when available and appropriate.
- Check available tools before inventing workarounds.

## 6. Communication

- Be concise, direct, and specific.
- Avoid unnecessary narration, repeated confirmations, and generic acknowledgments.
- Report what changed, what was verified, and any remaining issues.
- Distinguish completed work from proposed work.
- Disclose skipped checks, unavailable tools, and unresolved limitations.
- Report only actions, checks, skill use, and template use that actually happened.

## 7. Response Format

- List skills used as a comma-delimited list. For each skill, name the linked reference files you read, or `none`, for example `Skills used: git-delivery (references/pr-description.md), anti-ai-writing (none)`.
- If no skills were used, state `Skills used: None`.
- Keep summaries focused on outcomes, changes, verification, and blockers.

## 8. Skill Audit

Before the final commit, or before reporting code-complete when nothing will be committed, audit skill use for any task that changed files:

1. Check the conversation, session transcript, or tool history, not memory, for which skills and linked files were opened, and when. If none of these is available, say so and mark anything you cannot confirm as unverified.
2. Show a table with columns for skill, required by, loaded before the work it governs, linked files read to the end, and reloaded after compaction.
3. For each gap, load the skill or file now, check the finished work against it, and fix what it finds within the authorized scope.
4. Report remaining gaps plainly. Never list a skill or file as read without evidence.

## 9. Default Delivery Workflow

Follow this for every task that changes code, tests, scripts, or configuration, without being asked. The current request or repository instructions can override any step. Questions, reviews, research, and documentation-only changes skip this workflow; documentation-only changes still receive applicable checks and the skill audit. Report a missing skill per section 2, then use the closest available option and state what was different.

**Small change** (a few lines, one clear outcome, no contract or data change): work on a task branch, then skip the reviewer-model question and step 3 when no plan is required. Route directly to applicable skills, then do the remaining steps.

1. **Route and assess.** Use `using-skills` only when skill selection is ambiguous or spans workflows; otherwise load the applicable skill directly. Work on a task branch, not the default branch. Plan before editing when the task is ambiguous, spans multiple components, changes a contract, data, setup, or architecture, or when I ask for a plan. Otherwise state the intended change briefly and proceed. Include affected documentation or state that none applies. Ask whether I want a different model for step 3 only when the host supports selecting a different available reviewer model. When a plan is required, wait for my approval before editing; switching from a plan mode to a build mode counts as approval when the host has separate modes.
2. **Build, check, and update docs.** Use `implement-plan` when an accepted plan exists; otherwise use the applicable implementation skills directly. For an accepted plan, step 3 fulfills its final independent review requirement only when step 3 runs a fresh read-only reviewer; otherwise report that requirement incomplete. Check for redundancy, code smells, and repository standards. Identify documentation that the change makes stale, including the README, guides, examples, commands, configuration, API references, and generated-doc sources. Update affected docs with `technical-documentation`, using `readme-design` for substantial README changes, or state that none are affected. Run the repository's checks as written.
3. **Review and repair.** Run `ai-code-review-auto-pilot` with the model I chose, or the current model if I did not choose one. Use a fresh read-only reviewer when the host permits one and the selected model is available; otherwise review in this session and say it was not independent.
4. **Verify UI.** For UI changes, test the running app in a browser and take or inspect screenshots when the model and host support them. Ask me to sign in when needed. Use browser state or DOM checks when screenshots cannot be inspected. If no browser is available, state what was not checked.
5. **Audit and commit.** Do the skill audit (section 8), then commit locally on a task branch, never on the default branch.
6. **Final review.** Run `ai-code-review` in the main session, not in a subagent, and label the result non-independent. After the review returns, fix supported findings, rerun affected checks, confirm affected documentation still matches the final behavior, rerun the skill audit, and commit any fixes locally on the task branch.
7. **Prepare the PR.** Give the branch a descriptive name before the first push. Draft the title and body, mark where screenshots go for UI changes, confirm the affected docs were updated, and list any docs or trackers that still need updates.
8. **Stop for approval.** Push and open a draft PR only after I approve. Ask separately before marking it ready or editing an external tracker or document.

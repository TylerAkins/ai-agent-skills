---
name: ai-code-review
description: >-
  Review local diffs, branches, implementation plans, or GitHub pull requests
  against requirements and repository evidence. Use for requested code or plan
  reviews and delegated independent review. Draft concise findings; publish GitHub
  reviews only after approval of the exact verdict, text, and locations.
---

# AI Code Review

## 1. Establish scope and intent

Review without editing, staging, committing, or repairing the candidate. Run
mutating checks in an isolated copy. Read
[anti-ai-writing](../anti-ai-writing/SKILL.md) before drafting feedback.

Establish authoritative requirements, accepted decisions, and repository contracts.
Verify claims in plans, tests, comments, author explanations, and earlier reviews.
Do not invent intent where uncertainty matters. Accepted decisions establish intent,
not the truth of their technical premises. Verify any premise that determines failure
behavior, data semantics, or an external contract against the repository and primary
sources, and record an unverified premise as an open finding.

Pin the target before judging it:

- For local changes, identify the base, candidate commits, and staged, unstaged,
  and untracked files; do not confuse the working tree with HEAD.
- For a GitHub PR, resolve the repository, number, author, head SHA, base SHA,
  merge base, changed files, and linked requirements. Read the exact candidate and
  affected unchanged consumers by import and usage sites of each changed file,
  including components, not just callers of changed symbols.
- For a plan, identify its version and requirements; verify proposed paths,
  interfaces, dependencies, and checks against the repository.

Read applicable root and nested agent instructions, skill catalogs, and review
playbooks before discovery. Load relevant local skills; a mention in chat or a plan
does not prove host activation. Report material gaps from unavailable procedures.

For independent review, give a fresh reviewer raw requirements and the exact
candidate, without author reasoning, self-review, or proposed findings. If no fresh
reviewer is available and permitted, disclose the independence limit. Treat agent
findings as hypotheses and verify them against the candidate and contracts.

## 2. Review the candidate

### Phase 1: Candidate Issue Discovery

Make separate passes for requirements, repository standards, and runtime correctness,
scaled to risk. Check for missing, incorrect, and unauthorized behavior, including
requirements already met by unchanged code. Use the [five-axis rubric](references/review-rubric.md)
for correctness, readability, architecture, security, and performance. Trace
execution, callers, consumers, configuration, failures, and tests; verify unfamiliar
APIs against installed dependency versions. A plan task alone does not require a diff.

Keep a brief working record of requirements checked, consumers traced, high-risk
transitions, candidate findings, and unverified paths. Record behavior and evidence,
not just checked boxes or file names. Treat concerns as hypotheses during discovery;
do not announce blockers yet.
Use separate reviewers only when available and permitted, with the same raw
requirements and candidate; otherwise disclose that the passes were not independent.

Identify the intent each changed behavior must satisfy. The verification pass below
constructs the counterexample that would violate it.

For stateful, asynchronous, or interactive behavior, read
[scope and state coverage](../test-authoring/references/scope-and-state.md). Identify
owners of values and operations. Trace failure, retry, overlap, rollback, identity
change, dismissal, and unmount. Check visible, pending, and persisted state and
tests that control relevant completion orders; happy-path tests do not cover lost
edits or stale work affecting a new owner.

For plans, check dependency order, shared contracts, decisions, acceptance criteria,
and whether proposed checks establish requirements. Do not claim implementation
verification from a plan review.

Run focused checks when useful; confirm selected tests ran. Zero tests is not
coverage, and green tests do not prove completeness. Assess regression sensitivity
in an isolated copy when useful. Record unperformed checks and unavailable paths.

For browser-visible changes, use an available browser tool against a safe local or
preview environment. Check the affected flow, rendered state, and relevant console
or network failures. Browser checks do not prove all async interleavings; report
unavailable safe tooling or environments as coverage limits.

For GitHub, record your own findings and gaps before reading earlier reviews, then
build a complete feedback inventory from live metadata. Retrieve every review body,
every paginated review thread and nested reply, review comments outside threads,
conversation comments, and the author's responses. Include resolved, unresolved,
outdated, and minimized threads. For each item, record its author, location, status,
exact claim, whether the candidate addresses it, and whether it remains valid.
Paginate until the API returns no more items; counts, badges, and UI summaries do not
prove coverage. Verify prior findings against the candidate, distinguish independently
found issues from those found through prior feedback, and deduplicate comments while
retaining valid unresolved blockers. A changed line does not by itself resolve a
thread, and a resolved thread is evidence to recheck, not proof the issue is fixed.
Carry still-valid open blockers and unanswered questions into the verdict and the
draft review body.

### Phase 2: Mandatory Adversarial Verification

Read [adversarial review](references/adversarial-review.md) when the change adds a
guard, computation, metric, failure path, or new tests.

For each possible blocker, make a separate verification pass. State the strongest
plausible author defense, then check the source that could confirm or refute it:
macro expansion, runtime path, schema, contract, tests, or peer implementation as
relevant. Author explanations and tests are evidence to verify, not proof.

A blocker requires all of the following:

- Changed location and reachable trigger.
- Exact code and relevant macro or runtime definition showing failure, invalid data,
  or violation of a named contract under that trigger.
- Causal path to a material consequence.
- Evidence that refutes or limits the strongest plausible defense.

An unverified consumer, speculative effect, or style preference is not a blocker.
Demote useful but unproved concerns to questions or non-blocking notes with the
missing evidence; drop those with no useful action. An unverified material path
prevents a clean approval.

### Settle counterexamples

For every changed computation, guard, branch, or contract, write one counterexample:
the smallest input that violates the intent and is allowed by the schema, the data,
or the documented contract. Derive it from the repository, not from assumption, and
state why it is plausible for this change. Do not enumerate exotic or theoretical
states. Examples include a duplicate source row, an empty or deleted period, a
boundary value, a retried or concurrent operation, a missing reference row, and a
partial batch.

A counterexample is settled by a test or executed check that exercises it, a
documented contract that excludes it, or evidence that an enforced constraint makes
it impossible. If it remains unsettled, it is a Required finding even when you
cannot execute it yourself. It is a concrete coverage gap, not a speculative
effect, so the demotion rule above does not apply. When only execution can settle
it, name the exact command or check and report the review as incomplete until its
result is available. Do not demote it to a note because you cannot prove failure.
The missing check is the defect.

Apply the same evidence bar to cleared paths and corrections. Compute relevant
dates, counts, offsets, or boundaries; trace consumers affected by null returns,
clamps, throws, or fallbacks. Show decisive worked values or named consumers in chat,
or label the path unverified.

### Phase 3: Calibrate findings and choose a verdict

Retain only supported failures, contract violations, or demonstrable maintenance
risks introduced or exposed by the change. Maintenance risk alone is non-blocking.
Give each finding a location, trigger, consequence, and evidence. Distinguish
unrelated existing defects from newly activated paths. State required behavior or
a minimal correction when known; do not invent an implementation. When the correction
is small, self-contained, and verified, prepare a suggested change anchored to the
exact replaced lines in the inline comment. When a suggestion would be unsafe,
unanchorable, or incomplete, state the required behavior instead and say why no
suggestion is offered.

Use impact to distinguish feedback:

- **Critical:** A material security, data loss, or operational failure blocks merge.
- **Required:** A supported contract violation, regression, or coverage gap that
  leaves a changed contract unverified must be addressed.
- **Optional:** A justified improvement that does not block shipping.
- **Nit:** A minor preference or polish item that is useful to the author. Report
  supported nits by default, label each `nit:` in the draft and the posted review,
  and keep them clearly non-blocking. Do not manufacture nits to fill a section.
- **Question:** Intent or evidence is missing; do not present it as a confirmed defect.

Present every retained nit in the draft rather than silently dropping it or moving
it to chat. Nits do not change the verdict by themselves.

Order feedback by consequence; do not manufacture nits or enforce a finding count.
Repository conventions and facts outrank personal preferences. File size,
conditional count, and abstraction choices are clues, not automatic blockers.

Report incomplete coverage even without findings. Coverage includes the
counterexamples for changed behavior and the checks needed to settle them. A test
that cannot fail for the behavior it guards is a coverage defect; when it is the
only coverage for a changed contract, report it as Required. After repairs, verify
earlier triggers, inspect the repair delta, and search the wider candidate and
callers for sibling failures. Changed contracts or approach require expanded
coverage. Material candidate changes reopen affected review; aborted or empty
independent review remains pending.

Choose `APPROVE` only with complete coverage, supported repository patterns,
passing relevant checks, and no actionable feedback. Use `COMMENT` for actionable
non-blocking feedback. A Required finding prevents approval even when the review
event is `COMMENT`; use `REQUEST_CHANGES` only when a verified blocker also exists.
Incomplete coverage prevents approval. For GitHub, write the review body in the
reviewer's voice, put the investigation report in chat, and put finding evidence and
consequences inline or in the body when no truthful inline anchor exists.

Before presenting any review draft, fact-check the exact text against the candidate.
Verify every factual claim, finding severity, count, location, suggested replacement,
verdict, and statement about existing threads or prior reviews. Correct unsupported
text and repeat the audit until it passes. Report material unresolved limits in chat.
For GitHub, use the [pre-publication audit](references/github-review.md#fact-check-the-exact-draft).

## 3. Deliver concise feedback

Write findings as one plain paragraph by default: defect, trigger, impact, evidence,
and required behavior or correction. A test or documentation finding must name the
uncovered behavior or incorrect claim and its consequence.

In chat, summarize architectural impact, blocker proof, non-blocking Notes /
Questions / Nits, and material limits. For local reports, use Summary, Blockers, and
Notes / Questions / Nits; keep empty sections brief and omit routine CI recaps. Label
nits `nit:` and keep the full draft, including every nit, in the review being approved.

For GitHub reviews, follow [GitHub review delivery](references/github-review.md)
for event selection, inline comments, suggested changes, exact body, and publication
approval. Review requests do not authorize unseen publication or pending uploads.

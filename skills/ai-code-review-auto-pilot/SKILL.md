---
name: ai-code-review-auto-pilot
description: >-
  Run ai-code-review in a bounded review-and-repair loop until the candidate has
  no Critical or Required findings or a limit stops the loop. Use when asked to
  review and automatically fix, to iterate until a review is clean, or to run a
  review autopilot on local changes or a branch. Repairs stay local; commits,
  pushes, and GitHub publication remain separate actions. Use ai-code-review
  alone for review without repair, and implement-plan to build an accepted plan.
---

# AI Code Review Auto Pilot

Read [anti-ai-writing](../anti-ai-writing/SKILL.md) before drafting text. This
workflow coordinates [ai-code-review](../ai-code-review/SKILL.md), which stays
read-only and supplies findings. The session running this workflow verifies the
findings, repairs the candidate between reviews, and reruns checks.

The request to use this workflow authorizes local repairs of supported Critical
and Required findings in the reviewed candidate. It does not authorize commits,
pushes, posted reviews, replies, thread resolutions, deployment, or changes
outside the candidate. Repair Optional findings and nits only when the user asks
for them; otherwise report them.

For a GitHub pull request, repair in the local checkout and review that local
candidate. A push, posted review, reply, or thread resolution needs separate
authorization. Report that the remote head still contains each finding until an
authorized push updates it.

## 1. Establish the loop before the first review

- Pin the target as ai-code-review requires: comparison base, candidate commits,
  and staged, unstaged, and untracked files. Confirm the requirements and
  accepted decisions every review in the loop will use.
- Set the cycle limit from the user's request. Without one, review at most three
  times.
- Keep a baseline of the candidate outside the repository, such as its diff and
  untracked file list, so repair deltas can be reported separately from earlier
  work.
- Run the repository checks that verify the candidate and record existing
  failures, so a later failure can be attributed to a repair or not. A recorded
  failure caused by the candidate's own files is still a finding for the review
  to rate.
- Confirm the checkout is safe to edit: a task branch rather than a shared
  integration branch, and no unrelated uncommitted work that repairs could
  tangle with. When either condition fails, stop before the first edit and
  report the branch or mixed changes that need resolving.

## 2. Run each cycle

1. Review the complete candidate with ai-code-review. Use a fresh read-only
   reviewer, such as `independent-reviewer`, when the host permits. Give it the
   raw requirements, the comparison base, and the exact candidate, without
   previous findings, repair explanations, or the wanted outcome. Without a
   fresh reviewer, perform the review in this session and disclose the lost
   independence.
2. Treat each finding as a hypothesis and trace its trigger against the source
   before changing anything. Record one state per finding:

   | State | Evidence | Result |
   | --- | --- | --- |
   | Repair | The trigger and consequence are supported, and intent is settled. | Repair in this cycle. |
   | Needs decision | Intent is missing, requirements conflict, or the repair needs added scope. | Repair the other `Repair` findings, then stop. |
   | Disputed | Source and contract evidence contradict the finding. | Repair the other `Repair` findings, then stop with the evidence. |

   When the reviewer names a settling check it could not run, run it in this
   session or in an isolated copy. Give the result to the reviewer, or record it
   in this session's review, before treating the review as complete. An
   incomplete, aborted, or empty review is not a result for the cycle; complete
   it or stop. Record a Question as Needs
   decision when its answer could change a repair or the requirements.
   Otherwise report it with the other non-blocking findings and continue.
3. Repair each `Repair` finding with the smallest change, following
   [writing-clean-simple-code](../writing-clean-simple-code/SKILL.md). For a
   defect, add or identify a check that fails on the current candidate for that
   trigger and passes after the repair, following
   [test-authoring](../test-authoring/SKILL.md). For an unsettled counterexample,
   the repair is the missing check itself; confirm it fails for the defective
   behavior. Use [root-cause-debug](../root-cause-debug/SKILL.md) when the cause
   is not evident instead of patching the symptom.
4. Rerun the affected checks and the checks from step 1, and confirm which tests
   actually ran. Search the candidate and its callers for sibling instances of
   the same failure.
5. Update the record: mark each finding repaired with its evidence, or open.

Do not edit the candidate while a review of it is running.

## 3. Decide whether to continue

The result is clean only when a completed review of the current candidate
reports complete coverage, raises no Critical or Required finding, and leaves
the checks from step 1 passing or failing only as recorded before the loop.
Nits and Optional findings may remain; report them. A clean first review ends
the loop without repairs.

A review performed in this session can produce a clean result, but that result
is not independent. Report both facts.

Stop early and report why when any of these holds:

- The cycle limit is reached.
- The checkout is not safe to edit (see step 1). Nothing is repaired.
- The same finding, matched by trigger and location, survives two repair
  attempts.
- A finding is Needs decision or Disputed. The other `Repair` findings of that
  cycle are repaired first; report them as repaired but not reviewed again.
- A review stays incomplete, for example because a settling check cannot run or
  a reviewer attempt aborted and cannot be retried.
- A repair would need an unauthorized action or a change outside the candidate.

Otherwise run the next cycle on the complete repaired candidate.

## 4. Report actual state

Report the cycles run, the final review's verdict, coverage, and independence,
each finding's final state, the files changed by repairs, the checks run with
their results, failures that existed before the loop, remaining Optional
findings and nits, and anything that needs the user's decision. Repairs are
uncommitted working changes unless a separate
[git-delivery](../git-delivery/SKILL.md) authorization applies. Do not describe
a result as clean when the last review was incomplete, and do not describe it
as independent when no fresh reviewer performed it.

## Shortcut protections

| Shortcut | Do this instead |
| --- | --- |
| Delete, skip, or weaken a test, assertion, type check, lint rule, hook, or CI gate that exposed a finding. | Repair the behavior. Change a check only with evidence that its expectation contradicts the requirement. |
| Change an expected value to the observed output. | Derive the expectation from the requirements or an independent source. |
| Repair the reported line only. | Search siblings and callers for the same trigger. |
| Re-review only the repair delta. | Review the complete candidate each cycle. |
| Tell the reviewer which findings were fixed, or start reviewers until one raises nothing. | Give the reviewer raw requirements and the candidate. A disputed finding stops the loop. |
| Settle a counterexample with a check that cannot fail. | Confirm the check fails against the defective behavior. |
| Guess the answer to a Question that affects a repair or the requirements. | Stop with Needs decision. |
| Declare a clean result after an incomplete, aborted, or zero-test review. | Complete the review or stop. |
| Fix unrelated existing defects, refactor for a nit, or commit repairs to tidy up. | Leave them out of the loop and report them. |

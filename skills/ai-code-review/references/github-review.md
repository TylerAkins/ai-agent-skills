# GitHub Review Delivery

## Choose the Event

- Use `REQUEST_CHANGES` for confirmed blockers, including still-valid blockers in
  existing threads and findings without an inline anchor.
- Use `COMMENT` for non-blocking findings, suggestions, or questions without blockers.
- Withhold approval when required review or feedback coverage is incomplete.
- Use `APPROVE` only when completed review supports it and no actionable feedback remains.

An incomplete review can report supported findings; it cannot become a clean
approval by adding a caveat.

## Inline Findings

Use verified diff coordinates: `RIGHT` for new lines and `LEFT` for deletions.
Anchor an unchanged-file issue only on a changed line causing or participating in
it, naming the actual affected file. Never use an unrelated line to satisfy the API.
Keep the author mention in the body, not each inline comment.

Prefix every nit with `nit:`. Present every retained nit in the draft and include it
in the posted review unless the user removes it. Keep nits clearly non-blocking and
do not add them where no useful improvement exists.

Do not duplicate an existing finding merely to make a payload nonempty. If a
finding has no truthful anchor or existing thread, include it in the review body
instead of holding it in chat or posting a separate conversation comment.

## Suggested Changes

For every finding with a small, self-contained correction that verified behavior and
repository conventions support, include a suggested-change block. The replacement
must be exact for the selected diff range, preserve surrounding contracts, and be
safe to apply as a single edit. Do not turn an uncertain diagnosis, broad refactor,
or question about intended behavior into a suggested change. If a correction is
possible but not safe to suggest, state the required behavior in the comment and say
why no suggestion is offered. A suggestion does not lower the blocker evidence bar or
change the review verdict by itself.

A suggestion only gets the apply button when it is an inline review comment on the
lines it replaces. Anchor it with an inline diff comment, not the review body, a
file-level comment, or a separate issue comment. Use the reviewed head SHA as
`commit_id`, and use `line` plus `side` rather than the deprecated diff `position`.
For a single line, `line` is the new-file line number and `side` is `RIGHT`. For
multiple lines, set `start_line` to the first new-file line and `start_side` to
`RIGHT`; set `line` to the last new-file line and `side` to `RIGHT`. The selected
range must exactly cover every line replaced by the block and every line must appear
in the reviewed diff on the right side. Do not target a deleted line with `LEFT`;
GitHub does not apply suggestions on deleted lines. If the replacement needs lines
outside the diff, or the range cannot be anchored exactly, omit the suggestion and
state the required behavior. Submit the review; suggestions in a pending review do
not show the apply button.

Place the replacement in a `suggestion` fence in the inline comment. Use one
suggestion block per comment and include no placeholder text, prose explanation, or
omitted lines inside the fence. The fence must contain the complete replacement for
the selected range, not a partial patch, and it must change at least one selected
line. GitHub derives the apply button from the fence and the comment's diff range;
there is no separate suggestion flag in the API. Explain the defect and consequence
outside the fence when they are not already clear from the comment.

For example, after verifying that a nil value must be skipped:

```suggestion
if value == nil {
    continue
}
```

Treat the suggested replacement as a proposed correction and verify it with the
same evidence duty as the finding. Check that it applies to the reviewed head and
does not break the surrounding code. Do not claim it was applied or tested unless
that occurred. Include the complete suggestion text and its inline destination in the
exact draft shown for approval. Never apply a suggestion to the candidate or PR
branch as part of review.

## Open Threads and Prior Feedback

Use the complete feedback inventory from the main review procedure before drafting.
Account for every open thread, not only blockers: reference it in the draft, or record
why it no longer applies. Reply only with separate authorization. Every still-valid
open blocker or unanswered question must appear in the verdict and the draft. Reference
the existing thread instead of posting a duplicate. If a thread was addressed, verify
the repair against the candidate and say so only when the evidence supports it. If a
thread is outdated, confirm whether the current head still contains the defect before
treating it as resolved. Resolved threads do not count as feedback coverage on their
own.

## Review Body

Resolve the PR author and authenticated poster from live metadata. Prefix the body
with `@[author-handle]`. Write one to three short sentences in the poster's natural
voice. Lead with the verdict or the most important result. Include one concrete,
verified detail when it helps the author understand the verdict, such as the behavior
that now works or the main issue to fix. Specific acknowledgment is useful; generic
praise is not. Keep the tone warm and direct; do not soften a finding's severity or
evidence. Vary the wording to fit the actual change; do not paste a canned template.
Do not post a bare status line such as `Issues to address before merging; comments
inline.` Name the actual issue or the work that is ready. Add no headings, summaries,
checklists, CI recaps, or material limitations, and do not post a separate
conversation comment for review findings.

State the feedback accurately:

- Name the feedback types and where they appear, using `inline` or `below`. Mention
  counts only when they help the author scan the review.
- Prefix each nit comment with `nit:`, whether it is inline or in the body. A body
  summary can say that nits are inline, but it should still make their non-blocking
  status clear.
- Refer to existing review threads when the feedback is already there; do not imply
  new comments.
- If a finding has no truthful inline anchor and no existing thread, state it in the
  body with its consequence and required behavior.

These examples show the shape, not required wording:

- APPROVE: `@author The retry now preserves the original error, and the new test covers the timeout path. This is ready.`
- REQUEST_CHANGES: `@author The retry path drops the second failure, so the caller can hang. I left a suggested fix inline.`
- COMMENT with one nit: `@author The pagination change matches the contract. One nit inline about the helper name; nothing blocking.`
- COMMENT with questions and nits: `@author The new flow looks right. I left two questions and a nit inline.`
- Existing threads: `@author I rechecked the open cache-key thread. The fix covers it; one follow-up remains below.`

Match singular and plural wording, the actual feedback types, and the real
locations. Use thread wording for existing feedback. When the review has no inline
comments, write `below` in place of `inline`. Keep prose paragraphs continuous and let
GitHub wrap them. Do not claim to act on behalf of another person or describe the
skill as private unless explicitly requested and factually supported. Only a direct
user request for a different published format overrides this contract; ordinary
posting approval does not.

## Fact-check the Exact Draft

Before presenting the draft, re-read every sentence, inline comment, and suggested
change against the candidate. For each factual claim, identify the file, symbol,
runtime path, test, or API response that supports it and check it again. Fix or
remove anything unsupported, then repeat the audit. Confirm:

- The event and verdict match the retained findings. Required findings are not
  described as optional or as nits, and nits are not described as blocking.
- The body's counts and feedback types match the actual inline comments, threads, and
  suggestions, including every `nit:`. Every retained nit appears in the draft.
- Author handle, PR number, head SHA, base SHA, paths, sides, line numbers, and ranges
  match the reviewed diff and live metadata.
- Each suggested change is an inline diff comment anchored to exactly the selected
  lines on the right side, uses the reviewed head SHA as `commit_id`, and includes
  `start_line` and `start_side` for a multi-line range. It preserves surrounding
  contracts and is valid for the repository. Apply or compile-check it in an isolated
  copy when practical.
- No sentence claims a test, command, check, behavior, or publication that did not
  occur.
- Every open review thread and every conversation comment that states a requirement or
  finding is accounted for in the verdict or body, or is explicitly determined
  irrelevant with evidence. Replies, thread resolutions, and re-review requests remain
  separately authorized. No duplicate comment was added.
- The exact final text follows the writing rules and contains no stale or unsupported
  statement.

Report the audit outcome briefly in chat with the draft, including any material
limits. If any check fails, the draft is not ready to present.

## Approval and Publication

Use read-only API calls to gather review evidence as needed. Before any external
write, present the exact event or action, text, and destination, and obtain user
confirmation under [anti-ai-writing](../../anti-ai-writing/SKILL.md). A request to
review a PR does not authorize publication.

Present the exact event, body, every inline or thread reply, its destination, and the
completed audit outcome. When publication is requested or a posting draft is being
offered, ask “Would you like me to post this review?” and wait for approval. For
drafting-only requests, keep the draft local or in chat without prompting to post.
Exclude incomplete destinations or unsupported examples from approval requests.

Preserve existing approval for unchanged exact text and destinations. Before
presenting the final draft and immediately before posting, recheck head and base
SHAs. If they changed, inspect the affected delta and integration paths, recompute
coordinates, and revise the verdict. Obtain renewed approval for material changes.
Do not create pending reviews or upload pending inlines before approval.

Use the available GitHub connector or CLI without expanding publication scope.
Serialize approved payloads rather than interpolating comment text into shell code.
Validate event, body, reviewed SHA, paths, sides, lines, and ranges against the
reviewed diff, including `start_line` and `start_side` for each multi-line suggestion.
Use the reviewed head SHA as `commit_id`; acknowledge that the remote branch can change
between validation and submission.

After posting, retrieve the resulting review and comments to verify actual text,
event, SHA, and locations. If a response fails ambiguously, check whether the post
exists before retrying. Report actual publication state.

Never dismiss any review, including your own, bot, stale, or fixed reviews, or
configure automatic dismissal. Replies, thread resolutions, and re-review requests
are separate actions requiring their own authorization. Preserve review history.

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

Do not duplicate an existing finding merely to make a payload nonempty. If a
finding has no truthful anchor or existing thread, include it in the fixed body
instead of holding it in chat or posting a separate conversation comment.

## Suggested Changes

Offer a suggested-change block when the correction is small, self-contained, and
fully supported by verified behavior and repository conventions. The replacement
must be exact for the selected diff range, preserve surrounding contracts, and be
safe to apply as a single edit. Do not turn an uncertain diagnosis, broad refactor,
or question about intended behavior into a suggested change. A suggestion does not
lower the blocker evidence bar or change the review verdict by itself.

Place the replacement in a `suggestion` fence in the inline comment. Include no
placeholder text or omitted lines inside the fence. The selected comment range must
match the lines the suggestion replaces. Explain the defect and consequence outside
the fence when they are not already clear from the comment.

For example, after verifying that a nil value must be skipped:

```suggestion
if value == nil {
    continue
}
```

Treat the suggested replacement as a proposed correction and verify it with the
same evidence duty as the finding. Do not claim it was applied or tested unless that
occurred. Include the complete suggestion text and its inline destination in the
exact draft shown for approval. Never apply a suggestion to the candidate or PR
branch as part of review.

## Fixed Review Body

Resolve the PR author and authenticated poster from live metadata. Prefix the
body with `@[author-handle]`, then append one space and exactly one matching
sentence. Do not claim to act on behalf of another person or describe the skill
as private unless explicitly requested and factually supported:

| Event | Sentence |
| --- | --- |
| APPROVE | LGTM. |
| REQUEST_CHANGES | One issue to address before merging; comment inline. |
| REQUEST_CHANGES | Issues to address before merging; comments inline. |
| REQUEST_CHANGES | Unresolved issues remain in the review threads. |
| COMMENT | One question inline. |
| COMMENT | Questions inline. |
| COMMENT | One non-blocking suggestion inline. |
| COMMENT | Non-blocking suggestions inline. |
| COMMENT | One non-blocking issue inline. |
| COMMENT | Non-blocking issues inline. |
| COMMENT | Questions and non-blocking suggestions inline. |
| COMMENT | Questions and non-blocking issues inline. |
| COMMENT | Non-blocking issues and suggestions inline. |
| COMMENT | Questions, non-blocking issues, and suggestions inline. |
| COMMENT | Follow-up remains in the review threads. |

Match singular/plural wording and actual feedback types. Use thread wording for
existing feedback; do not imply new inlines when there are none. When the review
has no inline comments, write `below` in place of `inline` in the matching
sentence. Add no headings, summaries, checklists, CI recaps, praise, limitations,
or separate conversation comments. When a finding has no truthful inline anchor
and no existing thread, append a brief sentence for it at the end of the body
stating the finding, its consequence, and the required behavior. Keep those
sentences plain and limited to such findings. Keep material verification limits
in chat. Only a direct user request for a different published format overrides
this contract; ordinary posting approval does not.

## Approval and Publication

Use read-only API calls to gather review evidence as needed. Before any external
write, present the exact event or action, text, and destination, and obtain user
confirmation under [anti-ai-writing](../../anti-ai-writing/SKILL.md). A request to
review a PR does not authorize publication.

Present the exact event, body, every inline or thread reply, and its destination.
When publication is requested or a posting draft is being offered, ask
“Would you like me to post this review?” and wait for approval. For drafting-only
requests, keep the draft local or in chat without prompting to post. Exclude
incomplete destinations or unsupported examples from approval requests.

Preserve existing approval for unchanged exact text and destinations. Before
presenting the final draft and immediately before posting, recheck head and base
SHAs. If they changed, inspect the affected delta and integration paths, recompute
coordinates, and revise the verdict. Obtain renewed approval for material changes.
Do not create pending reviews or upload pending inlines before approval.

Use the available GitHub connector or CLI without expanding publication scope.
Serialize approved payloads rather than interpolating comment text into shell code.
Validate event, body, reviewed SHA, paths, side, lines, and ranges against the
reviewed diff. Use the reviewed head SHA as `commit_id`; acknowledge that the remote
branch can change between validation and submission.

After posting, retrieve the resulting review and comments to verify actual text,
event, SHA, and locations. If a response fails ambiguously, check whether the post
exists before retrying. Report actual publication state.

Never dismiss any review, including your own, bot, stale, or fixed reviews, or
configure automatic dismissal. Replies, thread resolutions, and re-review requests
are separate actions requiring their own authorization. Preserve review history.

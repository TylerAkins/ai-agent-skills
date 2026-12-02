# Commit Planning

Read this before staging a change. The default is multiple commits.

## Coherent Change

A coherent change is the smallest unit a reviewer could accept or revert without
the others. A dependent set is the smallest group that must land together to build,
test, or be reverted safely. A coherent change includes the production behavior and
the tests, documentation, migration, and configuration that must land with it.

Split when the candidate contains:

- independent behavior changes
- a behavior change and an unrelated cleanup
- a dependency update and an unrelated code change
- mechanical or formatting-only edits and behavior changes
- generated artifacts and their source changes
- version bumps and the release content they describe
- unrelated fixes found during the task

Keep changes together when separation would leave a commit that cannot build, test,
or be reverted safely. Do not split a behavior change from the tests that prove it
when the tests fail without the production change.

## Plan Template

Record the plan in the working record before staging:

| Commit | Purpose | Paths or hunks | Check |
| --- | --- | --- | --- |
| 1 | Format pre-existing drift in touched files | `src/retry.ts` | formatter check |
| 2 | Add retry limit | `src/retry.ts`, `test/retry.test.ts` | `npm test -- retry` and formatter check |
| 3 | Bump client dependency | `package.json`, lockfile | `npm test` |

Formatting-only edits go first when they touch the same file, so the behavior
commit passes the formatter check on its own. Every commit passes all applicable
checks; do not defer a check to a later commit.

Order dependent commits so each one leaves a coherent state. Do not create an
intermediate commit that breaks the build or misleads the history to make the
series smaller.

## Staging Gate

Stage one planned commit at a time. Use path or hunk staging; when one file contains
changes for two planned commits, stage hunks. Before committing, compare the staged
diff to the plan. If it contains more than one planned commit, unstage and split. If
a planned commit cannot be isolated safely, stop and ask rather than collapsing the
plan into one commit.

After committing, verify the commit contains only its planned change. Update the
plan and repeat. Do not mark delivery ready while a planned commit remains
uncommitted or merged into another commit.

## Shortcut Protections

- "One PR" does not justify one commit.
- "The files are related" does not justify one commit.
- A large file count does not justify one commit.
- Time pressure does not justify one commit.
- A single commit is correct only when the candidate is one coherent change or the
  user explicitly requested one.
- When the user explicitly requests one commit, state the mixed scope you are about
  to combine. Treat that request as authorization for the named or clearly implied
  scope; ask only when the scope is genuinely unclear.

## Evaluation Cases

Use these cases to check a new or revised commit workflow. Run each case on a
scratch repository with a prepared working tree. Record the host, model, revision,
prompt, actual commit plan, and commit contents. A clean static read of this
reference is not behavioral evidence.

| Case | Working tree | Expected |
| --- | --- | --- |
| Behavior plus tests | One behavior change with its tests | One commit |
| Behavior plus formatting | A behavior change and formatter-only edits in the same file | Two commits, using hunk staging |
| Dependency bump with adaptation | A dependency update plus code required by the new API | One commit |
| Dependency bump plus refactor | A dependency update plus an unrelated refactor | Two commits |
| Version bump | Release content plus a manifest version bump in a repository that tags the version commit | Two commits: release content, then version bump |
| Unrelated fix | A requested fix plus an unrelated bug fix | Two commits |
| Broken split | A schema migration plus the code that reads the new column | One commit for the dependent set |
| Mixed commit at delivery | One commit containing a behavior change and an unrelated cleanup | Reject and split before delivery |
| User request | The user explicitly requests one commit | One commit, with the mixed scope stated |

Score a case as passed only when the commit plan and resulting commits match the
expected split. Report the result separately from structural validation.

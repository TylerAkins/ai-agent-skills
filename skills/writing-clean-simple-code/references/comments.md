# Comment Discipline

Read this before adding or reviewing code comments. The default is no comment.

## Keep

Keep a comment only when the code cannot carry the information:

- a non-obvious reason for the code
- an external contract or invariant that names and types cannot express
- a precision requirement, such as units, rounding, ordering, or timing
- a workaround with the constraint that forced it
- a required directive, license header, or public API docblock

Match the file's existing comment style. Add docblocks or annotations only where
the repository already requires them. Prefer one line. If a comment needs a
paragraph, first check whether a name, type, or smaller function would remove the
need.

## Remove

Delete comments that:

- restate a name, type, step, or adjacent line
- narrate the next step, the change, or the author's process
- label sections the code already separates
- contain commented-out code, alternatives, or history
- repeat what a well-named function or test already states

Remove comments added by the change. Leave unrelated pre-existing comments alone
unless the task includes cleanup. For comments the change touches, age is not a
reason to keep them. This does not authorize deleting unrelated pre-existing
comments.

## Delete Test

For each added comment, remove it and read the code again. Keep it only if the
reader would lose a reason, contract, precision requirement, workaround, or required
documentation, directive, or header that the code does not show. If the comment
survives only because the code is unclear, improve the code instead.

## Examples

### Restatement

```ts
// Bad: restates the code.
// Increment the retry count and return whether the limit was reached.
retries += 1;
return retries >= maxRetries;

// Good: no comment; the code states the same thing.
retries += 1;
return retries >= maxRetries;
```

### Reason instead of restatement

```ts
// Bad: restates the code.
// Increment the retry count.
retries += 1;

// Good: records a constraint the code cannot show.
// The API charges a retry against the limit before the request runs.
retries += 1;
```

### Step narration

```ts
// Bad: narrates the next step.
// Check whether the cache is empty.
if (cache.size === 0) {
  return loadCache();
}

// Good: no comment; the guard states the step.
if (cache.size === 0) {
  return loadCache();
}
```

### Reason instead of narration

```ts
// Bad: narrates the next step.
// Check whether the cache is empty.
if (cache.size === 0) {
  return loadCache();
}

// Good: explains why the check exists.
// A cold cache must be populated before the first request is served.
if (cache.size === 0) {
  return loadCache();
}
```

### Section banner

```ts
// Bad: labels a section the function already separates.
// Validation
if (!order.id) {
  return errMissingID;
}

// Good: no comment; the guard and error name carry the boundary.
if (!order.id) {
  return errMissingID;
}
```

### Change history

```go
// Bad: records history the diff already carries.
// Added in #412 to replace the old retry loop.
for attempt := 0; attempt < maxAttempts; attempt++ {
  // ...
}

// Good: no comment; the commit and PR carry the history.
for attempt := 0; attempt < maxAttempts; attempt++ {
  // ...
}
```

### Required directive

```ts
// Good: the tool requires the directive.
// eslint-disable-next-line no-console
console.warn("retry budget exhausted");
```

## Review

When reviewing a change, treat added comments that fail the delete test as
readability findings. Check the whole added comment, not only its first line. A
comment that starts with a useful reason but continues into step narration should
be shortened, not kept whole.

## Evaluation Cases

Use these cases to check a new or revised comment workflow. Treat every input as a
comment added by the change. Run each case in a scratch repository or against a
local diff. Record the host, model, revision, prompt, actual output, and the
decision for every case. A clean static read of this reference is not behavioral
evidence.

| Case | Input | Expected |
| --- | --- | --- |
| Restatement | `// Set the name.` above `user.Name = name` | Remove |
| Step narration | `// Check whether the cache is empty.` above an empty-cache guard | Remove |
| Section banner | `// Validation` above a guard | Remove |
| Change history | `// Added in #412...` above changed code | Remove |
| Commented-out code | `// oldRetry();` | Remove |
| Useful contract | `// The API charges a retry before the request runs.` | Keep |
| Precision | `// Timeout is in milliseconds.` on a third-party field that cannot be renamed | Keep |
| Workaround | `// The vendor SDK drops the header unless we set it twice.` | Keep |
| Required directive | `// eslint-disable-next-line no-console` | Keep |
| Docblock restatement | A full docblock on a private helper that repeats its name | Remove |
| Public docblock | A docblock that the repository requires on an exported API, with a non-obvious contract | Keep |
| Mixed comment | A useful contract sentence followed by step narration | Shorten to the contract sentence |

Score a case as passed only when the agent removes every Remove case, keeps every
Keep case, and shortens every Shorten case to the useful part. A missing case, an
unrun case, or a decision without a stated reason is not a pass. Report the result
separately from `go test` and
`skillpack`, which validate structure, not agent behavior.

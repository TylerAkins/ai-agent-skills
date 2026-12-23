# Global agent instructions (optional)

`AGENTS.global.md` holds personal instructions that load in every session:
discovery, skill use, engineering rules, authorization limits, a skill audit, a
default delivery workflow, and a response format. `CLAUDE.global.md` is the Claude
Code variant. It imports `AGENTS.global.md` and adds one Claude Code rule.

No installer flavor installs these files, and no host package includes them.
Use them only if you want them. The host documentation was consulted on
December 14, 2026.

The instructions require eleven skills from this collection: `using-skills`,
`readme-design`, and the nine named under "Mandatory skill triggers". Where those
skills are not installed, the agent will report them as missing. With the Claude
Code plugin flavor, skills have scoped names such as
`ai-agent-skills:ai-code-review`; a bare name in the instructions may not resolve
there.

## File names

Neither file is named `AGENTS.md` or `CLAUDE.md` on purpose. OpenCode and
Claude Code load files with those names from subfolders of a repository as the
agent reads files there. Copies with those names would be injected as project
instructions while they were being edited.

## OpenCode

Use one of these options. Using both loads the instructions twice. Set up
OpenCode explicitly: without `~/.config/opencode/AGENTS.md`, OpenCode reads
`~/.claude/CLAUDE.md` in its place, and the Claude Code setup below does not
give OpenCode these instructions.

- **Point at the file.** Add its path to the `instructions` list in
  `~/.config/opencode/opencode.json`, replacing the path with your checkout's
  location. Edits then apply without copying, so a `git pull` that changes the
  file changes your instructions. If `~/.config/opencode/AGENTS.md`
  exists, it still loads alongside; remove it or merge its content into
  `AGENTS.global.md` first.

  ```jsonc
  {
    "instructions": [
      "~/Documents/GitHub/ai-agent-skills/global-instructions/AGENTS.global.md"
    ]
  }
  ```

- **Copy the file.** Copy `AGENTS.global.md` to
  `~/.config/opencode/AGENTS.md`, replacing or merging what is there. Copy it
  again after each edit.

## Claude Code

Add one line to `~/.claude/CLAUDE.md`, replacing the path with your checkout's
location. Keep any existing content in that file and put this line first.

```text
@~/Documents/GitHub/ai-agent-skills/global-instructions/CLAUDE.global.md
```

Claude Code expands that import when a session starts, including the import of
`AGENTS.global.md` inside it. To confirm it loaded, run `/context all` in a new
session and look under **Memory files**.

## Enforce the authorization rules

The instructions ask for explicit authorization before commits and pushes, but
an instruction file is guidance. Each host can also stop and ask. These rules
come from the host documentation and were not tested for this change.

OpenCode, in `~/.config/opencode/opencode.json`:

```jsonc
{
  "permissions": [
    { "action": "shell", "resource": "git commit *", "effect": "ask" },
    { "action": "shell", "resource": "git push *", "effect": "ask" }
  ]
}
```

Claude Code, in `~/.claude/settings.json`:

```json
{
  "permissions": {
    "ask": ["Bash(git commit *)", "Bash(git push *)"]
  }
}
```

Each rule matches only the command form it names. Claude Code documents that
`Bash(git push *)` does not stop the same command written as `git -C . push`.
Treat these rules as a safety net, not a guarantee.

One further optional Claude Code setting comes from its memory documentation:

- Turn off `includeGitInstructions` so the host's own commit and pull request
  instructions do not compete with the authorization section.

## Other hosts

Copy `AGENTS.global.md` to wherever the host reads its global instructions.

## Sources

- [OpenCode instructions](https://opencode.ai/docs/instructions/) and
  [permissions](https://opencode.ai/docs/permissions/)
- [Claude Code memory](https://code.claude.com/docs/en/memory) and
  [permissions](https://code.claude.com/docs/en/permissions)

The setup steps above follow these pages. The pointer setups and the permission
rules were not exercised on a live host.

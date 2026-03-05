# claude-commands

A collection of reusable prompt templates (skills) for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## What are commands?

Commands are Markdown prompt templates placed in the `commands/` directory. Claude Code loads them as custom skills, making them available via the `/skill-name` shorthand in any conversation.

## Available Commands

### `commit` — Smart Commit

Analyzes repository changes and generates a high-quality git commit following the Conventional Commits specification.

**Specification references:**

- [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/#specification)
- [Angular Commit Message Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)

**Usage:**

```
/commit
```

**What it does:**

1. Inspects the current git diff
2. Stages unstaged changes if needed
3. Generates a conventional commit message with a structured header and explanatory body
4. Runs `git commit` (and optionally pushes)

**Commit types supported:**

| Type | Description |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting / whitespace |
| `refactor` | Code change without feature or bug fix |
| `perf` | Performance improvement |
| `test` | Tests |
| `build` | Build system or dependencies |
| `ci` | CI configuration |
| `chore` | Maintenance |
| `revert` | Revert a commit |

**Ticket reference (optional):**

If your team uses ticket IDs, pass one when invoking the skill and it will be prepended to the summary:

```
fix: PROJ-42, prevent crash when loading empty template
```

**Breaking changes:**

Breaking changes are flagged with `!` in the type and a `BREAKING CHANGE:` footer.

## Installation

Copy or symlink the `commands/` directory into your Claude Code configuration directory, or install individual commands directly via `curl`:

```bash
curl https://raw.githubusercontent.com/xiayuguo/claude-commands/main/commands/commit.md \
  -o ~/.claude/commands/commit.md
```

## Contributing

Add new commands as Markdown files under `commands/`. Use `{{placeholder}}` as a convention to mark dynamic inputs — Claude reads them as contextual hints and fills them in based on the conversation, not via a template engine.

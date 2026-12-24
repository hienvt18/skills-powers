# Installation Guide

## Quick Install (30 seconds)

```bash
git clone https://github.com/hienvt18/skills-powers.git
cp skills-powers/commands/*.md ~/.claude/commands/
```

Restart Claude Code. Type `/think`, `/debug`, etc.

---

## Verify Installation

In Claude Code, type `/` — you should see the new commands in the autocomplete list.

Or run:
```bash
ls ~/.claude/commands/
# Should show: think.md  ship.md  debug.md  audit.md  refactor.md  explain.md  test.md  perf.md  pr.md
```

---

## Installation Options

### Global (all projects)
Commands installed at `~/.claude/commands/` are available in every project.

```bash
cp commands/*.md ~/.claude/commands/
```

### Project-only
Commands at `.claude/commands/` (in your project root) are only available in that project.

```bash
mkdir -p .claude/commands
cp /path/to/skills-powers/commands/*.md .claude/commands/
```

### Selective install
Only want specific commands?

```bash
# Just /debug and /audit
cp commands/debug.md commands/audit.md ~/.claude/commands/
```

---

### Development workflow skills
These have supporting files and refer to each other, so install all of them together, as folders:

```bash
mkdir -p ~/.claude/skills
(cd skills && cp -R brainstorming writing-plans using-git-worktrees executing-plans subagent-driven-development dispatching-parallel-agents test-driven-development systematic-debugging verification-before-completion requesting-code-review receiving-code-review finishing-a-development-branch writing-skills ~/.claude/skills/)
```

### 100x skills
From [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) 0.2.0 (MIT, see `LICENSE-100x`). They need the `100x` command line tool, Node 22+ and git. Install the tool with the checksummed commands in [its install guide](https://github.com/DeadInternetStudios/100x-engineer-skill/blob/v0.2.0/docs/install.md#install-a-pinned-release), but leave out `100x install` if you want the skills in one project only:

```bash
mkdir -p /path/to/project/.claude/skills
for s in "$PWD"/skills/100x* "$PWD"/skills/unslop-text; do ln -s "$s" /path/to/project/.claude/skills/; done
```

---

## Adding CLAUDE.md Behavioral Guidelines

For best results, also add the behavioral guidelines to your project:

```bash
# Append to existing CLAUDE.md
cat /path/to/skills-powers/CLAUDE.md >> ./CLAUDE.md

# Or copy as new file
cp /path/to/skills-powers/CLAUDE.md ./CLAUDE.md
```

---

## Updating

```bash
cd skills-powers
git pull
cp commands/*.md ~/.claude/commands/
```

---

## Uninstall

```bash
rm ~/.claude/commands/think.md \
   ~/.claude/commands/ship.md \
   ~/.claude/commands/debug.md \
   ~/.claude/commands/audit.md \
   ~/.claude/commands/refactor.md \
   ~/.claude/commands/explain.md \
   ~/.claude/commands/test.md \
   ~/.claude/commands/perf.md \
   ~/.claude/commands/pr.md
```

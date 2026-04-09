# Installing What Is Good Job for Claude Code

## Quick install

```bash
# Clone the repo
git clone https://github.com/d-wwei/what-is-good-job.git
cd what-is-good-job

# Copy skill files
mkdir -p ~/.claude/skills/what-is-good-job
cp SKILL.md anti-patterns.md examples.md ~/.claude/skills/what-is-good-job/

# Inject core rules (this is the key step — ensures always-on)
cp cognitive-protocol.md ~/.claude/what-is-good-job.md

# Add reference to CLAUDE.md (skip if already present)
grep -q "what-is-good-job" ~/.claude/CLAUDE.md 2>/dev/null || echo '@~/.claude/what-is-good-job.md' >> ~/.claude/CLAUDE.md
```

## How it works in Claude Code

Claude Code reads `~/.claude/CLAUDE.md` at the start of **every** conversation. By adding the `@~/.claude/what-is-good-job.md` reference, the core cognitive rules are loaded automatically — no manual trigger needed.

The full SKILL.md in `~/.claude/skills/what-is-good-job/` serves as a detailed reference that Claude Code can access when deeper guidance is needed.

### Two layers

| Layer | File | Loaded when | Purpose |
|---|---|---|---|
| Core rules | `~/.claude/what-is-good-job.md` | Every conversation (via CLAUDE.md) | Always-on completion integrity |
| Full reference | `~/.claude/skills/what-is-good-job/SKILL.md` | When agent detects relevance | Detailed anti-patterns, examples, composition guide |

## Verifying installation

Start a new Claude Code conversation and give a multi-part task (e.g., "Add input validation, error messages, and unit tests to this form"). The response should:

- Address all three parts, not just the easiest ones
- Show evidence that changes work (test output, verification)
- Not claim "Done!" until all parts are delivered

## Uninstalling

```bash
# Remove the reference from CLAUDE.md
sed -i '' '/@~\/.claude\/what-is-good-job.md/d' ~/.claude/CLAUDE.md

# Remove files
rm ~/.claude/what-is-good-job.md
rm -rf ~/.claude/skills/what-is-good-job
```

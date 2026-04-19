# Self-Improving Agent (pskoett) 🧠

**Comprehensive self-improvement skill — self-reflection, corrections, error logging, and skill extraction.**

Forked from [pskoett/pskoett-ai-skills](https://github.com/pskoett/pskoett-ai-skills) · License: MIT-0

> This is the full-featured, multi-agent version of the self-improving skill.
> For the lightweight OpenClaw-native version, see [Jonathonwang001/self-improving](https://github.com/Jonathonwang001/self-improving).

## What This Skill Does

Continuous improvement through a closed-loop system:

- **Self-criticism** — Catches own mistakes before they become habits
- **Error logging** — Structured capture of command failures and exceptions
- **Correction tracking** — Logs user corrections with rich metadata
- **Feature requests** — Tracks user-requested capabilities
- **Skill extraction** — Promotes recurring lessons into standalone reusable skills
- **Multi-agent** — Works with Claude Code, Codex, GitHub Copilot, and OpenClaw

## Core Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core skill definition — 67KB comprehensive guide |
| `assets/` | Templates: LEARNINGS.md, SKILL-TEMPLATE.md |
| `scripts/` | Hook scripts: activator, error-detector, extract-skill |
| `hooks/` | OpenClaw hook integration |
| `references/` | Detailed setup guides for each agent |

## Learning Log Files

| File | Content |
|------|---------|
| `.learnings/LEARNINGS.md` | Corrections, knowledge gaps, best practices |
| `.learnings/ERRORS.md` | Command failures, exceptions, stack traces |
| `.learnings/FEATURE_REQUESTS.md` | User-requested capabilities |

## Multi-Agent Support

| Agent | Activation Method |
|-------|------------------|
| **Claude Code** | Hooks (PostToolUse, UserPromptSubmit) |
| **Codex CLI** | Hooks (same pattern) |
| **GitHub Copilot** | Manual prompts + copilot-instructions.md |
| **OpenClaw** | Workspace injection + inter-agent messaging |

## Skill Extraction

This skill can promote recurring lessons into standalone skills:

```bash
./scripts/extract-skill.sh my-new-skill --dry-run
./scripts/extract-skill.sh my-new-skill
```

Triggered when: recurring 3+ times, resolved with fix, non-obvious discovery.

## Installation

**OpenClaw:**
```bash
openclaw skills install https://github.com/Jonathonwang001/self-improving-pskoett-agent
```

**Claude Code / Codex:**
```bash
cp -r skills/self-improvement ~/.claude/skills/
# Enable hooks in .claude/settings.json
```

## Auto-Sync

This repo tracks upstream [pskoett/pskoett-ai-skills](https://github.com/pskoett/pskoett-ai-skills)
via GitHub Actions.

Updates checked weekly (Sunday 03:00 UTC). PR auto-created if upstream has new commits.

## Upstream Source

- **Repo**: [github.com/pskoett/pskoett-ai-skills](https://github.com/pskoett/pskoett-ai-skills)
- **Path**: `skills/self-improvement/`
- **License**: MIT-0

---

*Maintained by @Jonathonwang001 — Fork with auto-sync*

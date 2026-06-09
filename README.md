# agent-pr-review — Agent Skill

[![skills.sh](https://skills.sh/b/ikhattab/agent-pr-review)](https://skills.sh/ikhattab/agent-pr-review)

An [Agent Skill](https://agentskills.io) that teaches agents how to review agent-generated pull requests: what to look for, where issues hide, and how to catch technical debt before it ships.

Works with any agent that supports the open `SKILL.md` format, including **Cursor**, **Claude Code**, **Codex**, and 60+ more via the [skills CLI](https://github.com/vercel-labs/skills).

> Based on [Agent pull requests are everywhere. Here's how to review them.](https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/) by Andrea Griffiths (GitHub Blog, May 2026).

---

## What it does

Your agent will automatically use this skill when you ask about reviewing agent-generated pull requests. It provides:

- **Mental model** — what you're actually reviewing when an agent wrote the code
- **Priority-ordered triage** — scan, classify, and review in priority order
- **5 red flags** — CI gaming, code reuse blindness, hallucinated correctness, agentic ghosting, untrusted input in workflows
- **When to request a smaller PR** — stop wasting review time on unscoped agent work
- **Automated review first** — let Copilot scan before you invest judgment

### Example prompts

```
Review this agent-generated pull request
Check this Copilot PR for CI gaming and duplication
Is this AI-authored PR safe to merge?
Run the agent PR review checklist on this diff
What red flags should I look for in this bot PR?
```

### Example output

The agent will run through the priority-ordered triage steps, flag any of the 5 red flags as blockers, and require evidence (tests that fail on pre-change behavior) for non-trivial logic changes.

---

## Installation

Install with the [skills CLI](https://github.com/vercel-labs/skills) — it auto-detects your agents and symlinks the skill into the right directories:

```bash
npx skills add ikhattab/agent-pr-review
```

Common options:

```bash
# Install globally (available across all projects)
npx skills add ikhattab/agent-pr-review -g

# Install to specific agents
npx skills add ikhattab/agent-pr-review -a cursor -a claude-code

# Non-interactive (CI/CD friendly)
npx skills add ikhattab/agent-pr-review -g -a cursor -y
```

Use without installing:

```bash
npx skills use ikhattab/agent-pr-review@agent-pr-review | claude
```

Browse and discover skills at [skills.sh](https://skills.sh).

### Other install methods

Copy or symlink the `skills/agent-pr-review` folder into your agent's skills directory:

| Agent | Personal (global) | Project-scoped |
|-------|-------------------|----------------|
| **Cursor** | `~/.cursor/skills/agent-pr-review/` | `.cursor/skills/agent-pr-review/` |
| **Claude Code** | `~/.claude/skills/agent-pr-review/` | `.claude/skills/agent-pr-review/` |
| **Codex** | `~/.codex/skills/agent-pr-review/` | `.agents/skills/agent-pr-review/` |

Example (Cursor, global):

```bash
ln -s "$(pwd)/skills/agent-pr-review" ~/.cursor/skills/agent-pr-review
```

---

## Reference files

The skill ships with detailed reference files loaded on demand:

| File | Covers |
|------|--------|
| `references/red-flags.md` | Expanded checklists for all 5 red flags |
| `references/security-workflows.md` | Prompt injection in CI, token permissions, model output execution |

---

## License

MIT — see [LICENSE](./LICENSE)

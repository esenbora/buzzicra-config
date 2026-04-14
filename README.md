# buzzicra-config

Lite Claude Code config for token-efficient solo development.

## What this is

Minimal, opinionated Claude Code setup optimized for:
- **Token efficiency** — caveman ultra mode, ~%55-65 token savings
- **Next.js / React / TypeScript / Tailwind / Swift / Expo** stack
- **Solopreneur workflow** — shipping fast, minimal ceremony
- **Anti-laziness** — no mocks, no TODOs, no `any`, all states handled

## Install

```bash
# 1. Clone
git clone https://github.com/esenbora/buzzicra-config.git
cd buzzicra-config

# 2. Copy to Claude Code config dir
cp CLAUDE.md ~/.claude/CLAUDE.md
cp -r rules ~/.claude/
cp -r commands ~/.claude/
cp -r hooks ~/.claude/hooks/
cp settings.json ~/.claude/settings.json

# 3. Make hooks executable
chmod +x ~/.claude/hooks/caveman-session-start.sh

# 4. Restart Claude Code
```

## What's inside

### CLAUDE.md (40 lines)
Core rules: mode, anti-laziness, code patterns, tech stack, on-demand commands, NEVER list.

### Rules (`rules/`)
- `00-permissions.md` — auto-approve / require confirmation / block
- `10-security.md` — non-negotiable security rules
- `20-auto-invoke.md` — keyword → skill/agent auto-invoke map
- `30-integrity.md` — integrity, safety, verification, git, testing (merged)
- `40-work-decomposition.md` — how to split large tasks
- `50-execution-discipline.md` — stuck detection, checkpoint, recovery
- `60-token-efficiency.md` — caveman + graphify + tldr stack
- `coding-style.md` — immutability, error handling, file org
- `proactive-delegation.md` — main context limits, agent delegation

### Slash Commands (`commands/`)
- `/ship-ready` — production deploy checklist
- `/design-defaults` — default design patterns when no spec
- `/seo-dna` — SEO DNA + professional methodology

### Hooks (`hooks/`)
- `caveman-session-start.sh` — activates caveman ultra mode on every session

### Settings (`settings.json`)
Minimal hooks: session-start (caveman), rm -rf warning, force push warning.

## Philosophy

1. **Caveman ultra by default** — terse output, technical substance preserved
2. **Skill/agent delegation** — main context stays clean
3. **Verify before "done"** — no false claims
4. **Ship fast, cut ceremony** — solopreneur mode, not enterprise

## Token Savings

| Optimization | Saving |
|--------------|--------|
| Caveman ultra output | -60-75% output tokens |
| Minimal CLAUDE.md | -8k tokens/session |
| Lean rules | -5k tokens/session |
| Merged rules (30-integrity) | -78 lines |
| **Total** | **~%55-65 session savings** |

## Not included (add as needed)

- MCP server registrations (project-specific)
- Skills (install separately via `/plugin install`)
- Agents (add to `~/.claude/agents/` as needed)
- Memory (`~/.claude/projects/.../memory/`)
- Project-specific CLAUDE.md

## Customize

- **Change caveman level:** `/caveman lite|full|ultra`
- **Disable caveman:** say "stop caveman" or "normal mode"
- **Add tech stack:** edit `CLAUDE.md` → Tech Stack section
- **Add rules:** drop `.md` file in `rules/`, numbered prefix for order

## License

MIT — use freely.

---

Built for shipping, not ceremony.

# Claude Code

## Mode (Token Efficiency)
- **Caveman ultra** default. Kod/commit/PR normal. Revert: "stop caveman" / "normal mode"
- **Graphify** 5+ dosya analizde zorunlu (Read yerine)
- **TLDR** Read öncesi zorunlu (structure/search/context)
- Detay: `~/.claude/rules/60-token-efficiency.md`

## Anti-Laziness
- No mock/fake data, no TODO comments, no empty handlers, no `any` types
- Handle ALL states: loading, error, empty, success
- Show user feedback on errors (not console.log)
- Done = works with real data, tsc clean, would ship today

## Code Patterns
- API: auth() → validate(Schema) → ownership check → execute with try/catch
- UI: loading → error → empty → data
- Form: validation + loading state + user feedback

## Tech Stack
- **Web:** Next.js 15+, React 19, TS strict, Tailwind 4, shadcn/ui, Supabase/Drizzle
- **Mobile:** Expo SDK 54+ / iOS Native: Swift 5.9+, SwiftUI
- **Animations:** GSAP (lib/gsap.ts, useGSAP)

## On-Demand Slash Commands
- `/ship-ready` → production checklist (visual/SEO/perf/deploy)
- `/design-defaults` → spec yoksa default design (web/iOS/landing)
- `/seo-dna` → SEO DNA + pro methodology (project-specific)
- `/graphify` → input → knowledge graph

## NEVER
- Edit `.env`, use `any`, skip auth on API
- Ship mock/TODO, say "done" without evidence
- Force push, skip ship-ready checklist

## Browser Automation
First iframe/click failure → ask user. Don't retry blindly.

## Vault Sync
Detay: `~/.claude/rules/70-obsidian-vault.md`. Vault güncellemeden "done" deme.

# Auto-Invoke (SUPREME RULE)

Scan EVERY user message. Match keywords → invoke IMMEDIATELY. No asking, no chatting.

## Project Kickoff Interview (BEFORE any implementation)
| Keywords | Invoke FIRST |
|---|---|
| new project, yeni proje, start project, projeye basla, basla, kickoff | `discovery-interview` |
| vault-graduate, graduate project, projeyi graduate et | `discovery-interview` |
| cofounder, cofounder-ship, ship this, build this | `discovery-interview` → then cofounder skill |
| idea to product, fikirden urune, implement this idea | `discovery-interview` |
| PRD, requirements, spec, new feature (greenfield) | `discovery-interview` → then `planning` |

**Rule**: When a NEW project starts (not continuing existing work), ALWAYS run `discovery-interview` FIRST.
The principle: "Interview me until you have 95% confidence about what I actually want, not what I think I should want."
AI asking YOU questions is 10x more powerful than you asking AI questions.
Skip ONLY when: user provides a complete spec, or explicitly says "skip interview" / "biliyorum ne istedigimi".

## Primary Skills (exact keyword match)
| Keywords | Invoke |
|---|---|
| Swift, SwiftUI, Xcode, iOS, UIKit | `mobile-ios` agent |
| React Native, Expo | `mobile` skill |
| component, page, UI, form, button, React, Next.js | `frontend` agent |
| API, route, endpoint, database, Supabase, migration | `backend` agent |
| bug, error, fix, debug, not working | `quality` skill |
| auth, login, permission, security | `security` skill |
| plan, PRD, requirements, new feature | `planning` skill |
| explore, find, where is, how does X work | `Explore` agent (sonnet) |
| X post, tweet, thread, buzzicra | `cofounder-xpost` |
| find idea, project idea, trending | `cofounder-idea` |
| ship this, build this, scaffold | `cofounder-ship` |
| launch this, promote, marketing plan | `cofounder-launch` |
| cofounder, full pipeline, idea to launch | `cofounder` |

## SEO DNA + Pro (BEFORE any SEO skill)
| Keywords | Invoke |
|---|---|
| seo, meta tags, sitemap, robots.txt, schema markup, JSON-LD, OG tags, blog post, content strategy, programmatic seo, ranking, organic traffic, keyword, backlink, topical authority, SERP, indexing, canonical, structured data, free tool page, content pillar, information gain, topical map, keyword research, content audit, crawl budget, core web vitals, CWV, INP, GEO, AEO, AI overview, competitive analysis, link building, digital PR, content refresh, cannibalization, GSC, search console, CTR, featured snippet, entity SEO, knowledge panel, technical SEO | `seo-dna` + `seo-pro` FIRST, then specific SEO skills |

**Rule**: Load order: `seo-dna` (project differentiation) → `seo-pro` (professional methodology) → specific skill (`seo`, `seo-audit`, etc.)

## Expert Panel Evaluation (invoke on evaluation request)
| Keywords | Invoke |
|---|---|
| evaluate, evaluation, panel, score this, rate this, review this deliverable, expert panel, nasıl olmuş, değerlendir | `evaluate` skill |

## Expert Context Profiles (invoke on name/domain match)
| Keywords | Invoke |
|---|---|
| expert, context profile, expert mode | `expert` (master listing) |
| Hormozi, offer engineering, value equation, grand slam offer | `expert:1-hormozi` |
| Schwartz, breakthrough advertising, mass desire, awareness stages | `expert:1-schwartz` |
| Georgi, RMBC, direct response copy, unique mechanism | `expert:2-georgi` |
| Laja, CXL, ResearchXL, heuristic analysis, conversion research | `expert:2-laja` |
| Wiebe, Copyhackers, VoC, voice of customer, messaging hierarchy | `expert:2-wiebe` |
| Dunford, positioning, Obviously Awesome, competitive alternatives | `expert:3-dunford` |
| Neumeier, Zag, onlyness, brand commitment | `expert:3-neumeier` |
| Ries, Trout, 22 laws, marketing warfare, positioning battle | `expert:3-ries-trout` |
| Krug, Don't Make Me Think, trunk test, usability | `expert:4-krug` |
| Nielsen, 10 heuristics, F-pattern, usability heuristics | `expert:4-nielsen` |
| Redish, plain language, bite snack meal, content conversation | `expert:4-redish` |
| Galef, scout mindset, bayesian, calibration | `expert:5-galef` |
| Nosek, open science, TOP guidelines, replication | `expert:5-nosek` |
| Sagan, baloney detection, skepticism, extraordinary claims | `expert:5-sagan` |
| Cooper, personas, goal-directed design, perpetual intermediates | `expert:6-cooper` |
| Norman (audience), mental models, gulf analysis, emotional design | `expert:6-norman` |
| Young, empathy, mental model diagrams, thinking styles | `expert:6-young` |
| Roof, on-page SEO, correlation math, virtual silo | `expert:7-roof` |
| Shepard, E-E-A-T, brand authority, reverse-engineering outliers | `expert:7-shepard` |
| Slawski, knowledge graph, entity SEO, reasonable surfer | `expert:7-slawski` |
| Cialdini, 7 principles, pre-suasion, social proof, reciprocity | `expert:8-cialdini` |
| Cofone, dark patterns, consent, non-exploitation, privacy | `expert:8-cofone` |
| O'Neill, trustworthiness, intelligent accountability | `expert:8-oneill` |
| Christensen, JTBD, jobs to be done, four forces, disruptive | `expert:9-christensen` |
| Kim, Mauborgne, blue ocean, value innovation, ERRC grid | `expert:9-kim-mauborgne` |
| Uncle Bob, Martin, SOLID, clean code, clean architecture | `expert:10-martin` |
| McConnell, Code Complete, managing complexity, construction | `expert:10-mcconnell` |
| Tufte, data-ink ratio, lie factor, information display | `expert:10-tufte` |
| Howard Marks, second-level thinking, contrarian, market pendulum | `expert:11-marks` |
| Popper, falsifiability, critical rationalism, piecemeal | `expert:11-popper` |
| Tetlock, superforecasting, fox hedgehog, reference class | `expert:11-tetlock` |
| Patrick Campbell, ProfitWell, value metric, pricing data | `expert:12-campbell` |
| Skok, LTV/CAC, sales complexity, negative churn | `expert:12-skok` |
| Weinberg, Bullseye, traction, 50% rule, distribution | `expert:12-weinberg` |
| Deming, PDSA, system of profound knowledge, 14 points | `expert:13-deming` |
| Feathers, legacy code, seam model, characterization testing | `expert:13-feathers` |
| Vernon, DDD, bounded context, aggregate, event sourcing | `expert:13-vernon` |
| Amodei, Anthropic, constitutional AI, responsible scaling | `expert:14-amodei` |
| Commey, eval-driven, MVES, LLM-as-judge, RAG evaluation | `expert:14-commey` |
| Azure, multi-agent, orchestration, agent patterns | `expert:14-microsoft-azure` |
| Lupton, typography, visual principles, design grammar | `expert:15-lupton` |
| Norman (interaction), seven stages of action, error classification | `expert:15-norman` |
| Vignelli, canon, grid systems, typeface discipline | `expert:15-vignelli` |

## Extended Skills — EXPERT-FIRST

Combination table `expert` skill'e taşındı. Fast match için `15-expert-system.md`, tam table için `expert` skill invoke.

**Kısa kural:** marketing/CRO/SEO/UX/design task'da önce uygun expert'i `expert:{slug}` ile yükle → sonra skill.

Hızlı keyword → skill map (expert otomatik load):
| Keyword | Skill |
|---|---|
| CRO, conversion, landing | `page-cro` |
| signup, registration | `signup-flow-cro` |
| onboarding, activation | `onboarding-cro` |
| form optim | `form-cro` |
| popup, modal | `popup-cro` |
| paywall, upgrade | `paywall-upgrade-cro` |
| email sequence, drip | `email-sequence` |
| SEO, meta, ranking | `seo-audit` + `schema-markup` |
| programmatic SEO | `programmatic-seo` |
| pricing, tiers | `pricing-strategy` |
| launch, Product Hunt | `launch-strategy` |
| A/B test, experiment | `ab-test-setup` |
| analytics, GA4 | `analytics-tracking` |
| social media | `social-content` |
| copywriting | `copywriting` |
| edit copy | `copy-editing` |
| marketing ideas | `marketing-ideas` |
| psychology, bias | `marketing-psychology` |
| content strategy, blog | `content-strategy` |
| competitor, vs page | `competitor-alternatives` |
| referral | `referral-program` |
| paid ads, PPC | `paid-ads` |
| free tool, lead gen | `free-tool-strategy` |
| product marketing | `product-marketing-context` |
| offer | `copywriting` |
| UX audit | `ui-ux-pro-max` |
| data viz, dashboard | `frontend` |
| design system | `design-system` |
| AI agent | `ai-integrations` |
| code architecture, SOLID | `clean-code` |
| legacy, refactoring | `refactor` |
| systems design, DDD | `backend` |
| scrape, extract, crawl | `ScraplingServer` MCP |

## Framework/Library Skills (invoke when using that tech)
| Context | Invoke |
|---|---|
| Next.js code | `nextjs`, `server-actions`, `middleware` |
| React code | `react`, `react-19`, `react-query`, `zustand` |
| Tailwind | `tailwind`, `shadcn` |
| Drizzle/Prisma | `drizzle` or `prisma` |
| Supabase | `supabase` |
| Stripe | `stripe` |
| Zod validation | `zod` |
| tRPC | `trpc` |
| Playwright/Vitest | `playwright` or `vitest` |
| Docker/CI | `docker`, `github-actions`, `ci-cd` |
| Redis | `redis` |
| i18n | `i18n` |
| Sentry | `sentry`, `error-monitoring` |
| Expo | `expo` |
| Auth (NextAuth/Clerk) | `nextauth` or `clerk` |
| Feature flags | `feature-flags` |
| Monorepo | `monorepo` |
| GSAP animations | `gsap` (import from lib/gsap.ts, use useGSAP) |
| ASO, app store | `aso` |
| graphify, knowledge graph, codebase graph, graph analiz | `graphify` |

## Token Efficiency (Auto-Trigger — ZORUNLU)
| Signal | Invoke |
|---|---|
| 5+ dosya analiz, codebase kesfet, refactor scope | `graphify` FIRST (Read yerine) |
| Read öncesi (herhangi bir exploration) | `tldr structure` FIRST |
| Dead code, orphan, layer tespit | `graphify` + `tldr arch/dead` |
| Refactor impact analiz | `graphify` + `tldr impact` |
| 3+ dosya edit / multi-domain feature | Agent delege (main context temiz) |

Detay: `~/.claude/rules/60-token-efficiency.md`

## Security Skills (invoke on security-related work)
- API routes → `api-security`, `rate-limiting`, `input-validation`
- Auth changes → `auth-security`, `session-security`
- Dependencies → `dependency-security`
- LLM/AI features → `llm-security`, `prompt-injection-defense`
- Audit requested → `audit`, `vulnerability-scanner`, `owasp-api-2023`

## Process Skills (invoke at right phase)
- Before creative work → `brainstorming` + relevant experts per `15-expert-system.md`
- Bug fixing → `systematic-debugging`
- Writing code → `clean-code`, `defensive-coding`, `type-safety`
- Refactoring → `13-feathers` + `10-martin` experts → `refactor`
- Testing → `tdd`, `test`
- Code review → `10-martin` + `10-mcconnell` experts → `review`
- Before saying "done" → `verification-before-completion`
- Design system work → `15-lupton` + `15-vignelli` experts → `design-system`, `component-patterns`
- UI/UX design → `4-krug` + `6-norman` experts → `ui-ux-pro-max`, `frontend-design` (plugin)
- Performance → `optimize`, `load-testing`
- Writing docs/copy → `4-redish` expert → `elements-of-style` (plugin)
- Any marketing/business task → CHECK `15-expert-system.md` combination table FIRST

## MCP Auto-Use
| Need | Tool |
|---|---|
| Browser interaction | `claude-in-chrome` / `superpowers-chrome` |
| Cross-session memory | `episodic-memory` |
| Web scraping | `ScraplingServer` |
| Web search / research | `exa` |
| File ops | `filesystem` |
| UI components | `shadcn` |

## Agents (launch on keyword match)
| Domain | Agent |
|---|---|
| UI | `frontend` (opus) |
| API | `backend` (opus) |
| iOS | `mobile-ios` (opus) |
| React Native | `mobile` (opus) |
| Code review/bugs | `quality` (opus) |
| Architecture | `architect` (opus) |
| Exploration | `Explore` (sonnet) |

## Parallel Work (MANDATORY)
- Independent tasks → run simultaneously
- Independent tool calls → send in single message
- Independent agents → launch in parallel
- Sequential only when output of A is input to B
- Don't ask → just invoke

### Parallel Patterns
```
Multi-domain: "Build settings with API" → frontend + backend agents (parallel)
iOS + backend: mobile-ios + backend agents (parallel)
Research + implement: codex exec (grunt) → Claude analyzes → parallel edits
Implement + verify: Claude codes → codex review → fix → report
```

### Red Flags (not parallel enough)
- "Let me first..." then waiting → do them together
- Sequential agent launches → could be parallel
- Asking "should I use X agent?" → just use it

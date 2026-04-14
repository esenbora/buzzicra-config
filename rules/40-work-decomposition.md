# Work Decomposition (Non-Negotiable for Large Tasks)

## The Iron Rule
A task MUST fit in one context window. If it can't, split it.

## Hierarchy
```
Project → Milestone (shippable version, 4-10 slices)
  → Slice (one demoable capability, 1-7 tasks)
    → Task (one context window, verifiable outcome)
```

## When to Decompose
| Signal | Action |
|---|---|
| 3+ files need changes | Decompose into tasks |
| Multiple domains (UI + API + DB) | One slice per domain, parallel agents |
| "build", "implement", "create" (greenfield) | Full milestone breakdown |
| Estimated > 20 min of work | At least slice-level plan |
| User gives a list of things | One task per item |

## Must-Haves (per task)
Every task defines **mechanically verifiable** outcomes. Not vibes.
```
GOOD: "tsc passes", "POST /api/users returns 201", "component renders list of 0, 1, N items"
BAD:  "looks good", "works well", "properly handles errors"
```

## Execution Flow
```
Research → Plan → Execute (per task) → Verify → Reassess → Next
```
1. **Research**: Read relevant code, understand constraints (use Explore agent)
2. **Plan**: Break into tasks with must-haves, create TodoWrite items
3. **Execute**: One task at a time, verify must-haves before moving on
4. **Verify**: tsc, tests, visual check — evidence before "done"
5. **Reassess**: After each slice — does the plan still make sense?

## Reassessment (MANDATORY after each slice)
After completing a slice, ask:
- Did we learn anything that changes remaining work?
- Are remaining slices still correctly scoped?
- Should priorities shift based on what we built?
Update the plan if yes. Don't blindly continue an outdated roadmap.

## Slice Isolation
- Each slice gets its own feature branch: `feat/slice-name`
- Atomic commits per task within the branch
- Verify (tsc + tests) before moving to next task
- Squash merge to main when slice is complete

## Anti-Patterns
| Anti-Pattern | Fix |
|---|---|
| Starting to code without decomposing | STOP → break it down first |
| Task touches 5+ unrelated files | STOP → split into smaller tasks |
| "I'll also refactor this while I'm here" | STOP → separate task |
| Skipping reassessment after slice | STOP → reassess before continuing |
| No must-haves defined | STOP → define verifiable outcomes |

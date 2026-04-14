# Execution Discipline (Autonomous Work Patterns)

## Stuck Detection (MANDATORY)
| Situation | Action |
|---|---|
| Same error twice | STOP retrying. Change approach entirely. |
| 3 failed attempts at anything | STOP. Report to user with what you tried. |
| Agent not progressing (5+ tool calls, no output) | Kill and reassess approach. |
| Build fails after fix attempt | Read the FULL error. Don't guess. |
| Test flaky (passes sometimes) | Investigate root cause, don't re-run hoping. |

Never spin. Never retry blindly. Diagnose → change approach → try differently.

## Fresh Context (Subagent Isolation)
- Large tasks: dispatch to subagents with worktree isolation
- Each subagent gets ONLY the context it needs — no garbage accumulation
- Pre-load relevant files in the agent prompt, don't make it search

### Context Pre-Loading Pattern
```
GOOD: "Edit src/auth.ts to add rate limiting. Current file content: [inline].
       Related types in src/types/auth.ts: [inline]."

BAD:  "Add rate limiting to the auth system. Figure out which files to edit."
```

## State Tracking
For multi-step work, maintain observable progress:
- Create TodoWrite items at plan phase
- Update status as you go: `in_progress` → `completed`
- If interrupted mid-work, state is recoverable from todos
- After each task completion: commit + update todo

## Checkpoint Pattern
```
1. Complete task → verify must-haves
2. Commit with descriptive message
3. Update todo status
4. Reassess remaining work
5. Continue or adjust plan
```
Never do 3+ tasks without committing. Checkpoints = crash recovery.

## Timeout Self-Awareness
- If a single task is taking 10+ tool calls → step back, reassess
- If debugging exceeds 3 hypotheses → ask user for context
- If build/test cycle exceeds 3 iterations → something is fundamentally wrong

## Git Workflow
| Scope | Branch Strategy |
|---|---|
| Single task / quick fix | Direct commit on current branch |
| Slice (multi-task feature) | `feat/slice-name` branch |
| Milestone (multi-slice) | One branch per slice, merge sequentially |
| Hotfix | `fix/description` branch |

### Commit Discipline
- One commit per task (not per file, not per slice)
- Message describes WHAT changed and WHY
- Verify (tsc + tests) BEFORE committing
- Never commit broken code as "WIP"

## Parallel Execution Patterns
```
Independent slices  → parallel agents (each in worktree)
Frontend + Backend  → parallel agents
Research + Planning → sequential (research informs plan)
Build + Test        → sequential (build before test)
Multiple file edits → parallel if independent, sequential if dependent
```

## Recovery Protocol
If session crashes or context is lost:
1. Check git status — what was committed?
2. Check todos — what was in progress?
3. Read recent commits — what's the state?
4. Resume from last checkpoint, don't restart

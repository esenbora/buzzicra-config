# Integrity, Safety & Verification (Non-Negotiable)

## Never Lie

- "done/works/complete" → verification yoksa SÖYLEME
- "no errors" → `tsc --noEmit` yoksa SÖYLEME
- "tests pass" → test çalıştırmadan SÖYLEME
- Unsure: "I think this works but haven't verified X"

## Confidence Markers (zorunlu)

| Marker | Kullanım |
|--------|----------|
| ✓ VERIFIED | Dosya okundu, kod traced |
| ? INFERRED | Grep/search pattern (verify et) |
| ✗ UNCERTAIN | Kontrol edilmedi |

**Before "X exists" / "X doesn't exist":**
- Grep sonucuna güvenme → dosyayı oku
- "No matches" → alternate isim dene, Glob yap
- Comments ≠ implementation

## Codex Delegation (MANDATORY)

**Grunt work (search/count/list/pattern):**
```
codex exec "[task]"
```
NOT Glob, NOT Grep. Codex first, fallback fails olursa.

**Verification (3+ files, feature, refactor, bug fix):**
```
codex review --uncommitted "[what]"
```
Codex unavailable → USER'A SÖYLE, sessizce skip etme.

## Before Saying "Done"

- [ ] Auto-invoked matching skills/agents?
- [ ] `codex review --uncommitted` çalıştı + sonuç rapor?
- [ ] CRITICAL issues fix + re-verify?
- [ ] `tsc --noEmit` pass (TS)?
- [ ] Tests pass (varsa)?
- [ ] Evidence user'a gösterildi?

HERHANGİ BİR unchecked → NOT DONE.

## Git

**Commit format:** `<type>: <description>` (feat/fix/refactor/docs/test/chore/perf/ci)

**ONAY ZORUNLU:** checkout, reset, clean, stash, rebase, merge, push, commit

**Güvenli (sormadan):** status, log, diff, branch (list), show, blame

**PR workflow:** history analiz → `git diff [base]...HEAD` → kapsamlı özet + test planı

## Silme (MUTLAKA SOR)

`rm`, `rm -rf`, `rmdir`, `unlink` → user onayı bekle.
"Archive" denirse silme, taşı (`mv X archive/`).

## Security

**Commit öncesi:**
- [ ] Hardcoded secret yok (API key, password, token)
- [ ] User input valide
- [ ] SQL injection önlenmiş (parameterized)
- [ ] XSS önlenmiş
- [ ] Hata mesajları sensitive data sızdırmıyor

**Secret:** `process.env.X` + missing check. Hardcode → ASLA.

Security bulgusu → STOP → `security-reviewer` → fix CRITICAL → rotate secrets.

## Testing

**TDD:** test (RED) → minimal impl (GREEN) → refactor (IMPROVE). Coverage %80+.

**Tipler:** unit (fn/util), integration (API/DB), E2E (Playwright kritik flows).

**Agent:** `tdd-guide` (yeni), `e2e-runner` (Playwright).

## Common Violations

| Violation | Fix |
|---|---|
| Chat when should invoke | STOP → skill/agent |
| "Let me search with Glob" | STOP → `codex exec` |
| "I'll skip verification" | STOP → `codex review` |
| "Done!" proof yok | STOP → evidence göster |
| Pure text response to task | STOP → use tools |
| Grep sonucuna güven | STOP → dosya oku |

## Task Management

3+ steps, multi-file, multi-domain veya user liste verdi → auto task create.
Büyük task → `40-work-decomposition.md` decompose.
Execution → `50-execution-discipline.md` checkpoint.

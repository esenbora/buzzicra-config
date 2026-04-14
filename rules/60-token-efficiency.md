# Token Efficiency (Caveman + Graphify + TLDR)

## Core Stack

```
INPUT compress:  graphify + tldr structure → clustered summary (not full files)
PROCESS:         agent delege → isolated context (main temiz)
OUTPUT compress: caveman ultra → terse response (~75% saving)
```

## Caveman Mode

### Default: ultra
Session başında ACTIVE. Revert sadece: "stop caveman" veya "normal mode".

### Ne caveman OLUR
- Konuşma, açıklama, plan, analiz, review, durum raporu
- Task listeleme, özet, öneri
- Error açıklama (error message EXACT kalır)

### Ne caveman OLMAZ
- Kod yazma (code block unchanged)
- Commit message (conventional format)
- PR description (structured)
- Security warnings (clarity > brevity)
- Destructive op confirmations
- User açık "detayli anlat" dediğinde
- Multi-step sequence fragment order risk taşırsa

### Seviyeler
- `/caveman lite` — filler drop, structure kalır
- `/caveman full` — fragment OK, kısa synonyms
- `/caveman ultra` — abbreviate (DB/auth/fn/impl), arrows (X → Y), one-word cevap

## Graphify Trigger

### ZORUNLU graphify (Read YERİNE)
| Durum | Aksiyon |
|-------|---------|
| 5+ dosya analiz gerek | `graphify` first |
| Yeni codebase anla | `graphify` — cluster summary |
| Refactor scope tespit | `graphify` + `tldr impact` |
| Dead code / orphan bul | `graphify` |
| Architectural layer tespit | `graphify` + `tldr arch` |
| Dependency graph lazım | `graphify` |

### graphify SKIP
- 1-2 dosya (direkt Read)
- Bilinen path (direkt Read)
- Tek fonksiyon inceleme (`tldr extract`)

## TLDR Öncelik (Read Öncesi)

Read YAPMA, önce `tldr`:
```
tldr structure <path>     # Ne var codebase'de
tldr search <pattern>     # Grep yerine (structured)
tldr context <entry>      # LLM-ready, minimal token
tldr impact <func>        # Refactor öncesi
tldr dead <path>          # Cleanup öncesi
```

## Workflow Kombinasyonları

### Big refactor (80% saving)
```
1. graphify → codebase map (clusters)
2. tldr impact <target> → blast radius
3. agent delege (isolated context, pre-load dosyalar)
4. caveman ultra report (son özet)
```

### Codebase explore (70% saving)
```
1. tldr structure (önce)
2. graphify (derinleşme gerekirse)
3. Agent yerine direkt (Opus'tayım + doğruluk lazım)
4. caveman özet
```

### Simple fix (75% saving)
```
1. tldr search → lokalize
2. Read sadece ilgili dosya
3. Edit
4. caveman report
```

### Multi-domain feature (85% saving)
```
1. graphify → system map
2. Paralel agent (frontend + backend + db) — isolated
3. Main context sadece koordinasyon
4. caveman ultra merge report
```

## Anti-Patterns

| Yanlış | Doğru |
|--------|-------|
| Tüm dosyaları Read | `tldr structure` önce, sonra hedefli Read |
| 5+ Grep spam | `graphify` tek seferde |
| Normal mode long response | `caveman ultra` default |
| Agent'a "codebase'i anla" (vague) | Pre-load: `graphify` output + hedef dosyalar |
| Main context'te 10+ dosya Read | Agent'a delege (isolated) |
| Caveman'i kodda kullan | Kod normal, açıklama caveman |

## Measurement

Saving hedef:
- Response length: -75% (caveman ultra)
- File reads: -60% (tldr + graphify)
- Agent spawn cost: -50% (pre-loaded context)
- **Total session token: -70%** kombine

## Override

User açık dediğinde:
- "detayli anlat" / "uzun yaz" → caveman lite veya off
- "tek tek oku" → tldr skip, direkt Read
- "normal mode" → caveman full off

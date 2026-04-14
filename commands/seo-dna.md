---
description: SEO DNA + Pro methodology load (on-demand, project-specific)
---

# /seo-dna Command

SEO-related task başlatmadan önce invoke et. Project DNA + professional methodology yükler.

## Flow

```
1. seo-dna skill invoke (differentiation framework)
2. seo-pro skill invoke (professional methodology)
3. {project-root}/seo-dna.md oku (project-specific data)
4. Anti-generic filter aktif
5. Hedeflenen SEO skill'i invoke et (seo, seo-audit, programmatic-seo, schema-markup, content-strategy)
```

## Auto-Trigger Keywords (bu slash-command yerine otomatik)

ANY of these → slash command olmadan da auto-load:
`seo`, `meta tags`, `sitemap`, `robots.txt`, `schema markup`, `JSON-LD`, `OG tags`,
`blog post`, `content strategy`, `programmatic`, `ranking`, `organic traffic`,
`keyword`, `backlink`, `topical authority`, `SERP`, `indexing`, `canonical`,
`structured data`, `content pillar`, `information gain`, `topical map`,
`keyword research`, `content audit`, `crawl budget`, `core web vitals`, `CWV`,
`INP`, `LCP`, `CLS`, `GEO`, `AEO`, `AI overview`, `link building`, `digital PR`,
`content refresh`, `cannibalization`, `GSC`, `search console`, `CTR`,
`featured snippet`, `entity SEO`, `knowledge panel`, `technical SEO`

## DNA File

Lives at: `{project-root}/seo-dna.md`

Yoksa: STOP → kullanıcıya söyle: "Bu projede seo-dna.md yok. Önce unique data asset'leri tanımlayalım."

## Task → Methodology Routing

| Task | seo-pro Section | DNA Section |
|------|----------------|-------------|
| SEO audit | §1 Technical Audit | Entity Strategy |
| Keyword research | §2 Topical Map | Content Pillars |
| Content planning | §2 + §3 + §11 Briefs | Pillars + Anti-Generic |
| Write content | §5 GEO + §11 Brief | Info Gain Hook + Unique Data |
| Programmatic pages | §10 Dev Tooling | Programmatic SEO Pages |
| Schema markup | §8 Advanced Schema | Entity Strategy |
| Competitive intel | §6 Comp Intel | Unique Data + Info Gain |
| Link building | §7 Link Building | Branded Metric + Free Tool |
| Measurement | §9 Measurement | KPIs |
| Content audit | §3 Lifecycle | Anti-Generic Filter |

## Anti-Generic Filter (ZORUNLU)

- Unique data referansı yok → STOP, rewrite
- Generic AI prompt output gibi → STOP, add unique data
- Top 5 Google results aynısı → STOP, information gain angle
- Template + variable swap (analysis yok) → STOP, add analysis

## Output

DNA + pro yüklendikten sonra specific SEO skill invoke:
- `seo` (metadata)
- `seo-audit` (audit)
- `programmatic-seo` (pages)
- `schema-markup` (structured)
- `content-strategy` (pillars)
- `seo-patterns` (technical)
- `copywriting` (SEO content)

---
description: Ship-Ready Checklist - production deploy öncesi tüm kritik kontroller
---

# Ship-Ready Checklist

Project "done" demeden önce ZORUNLU.

## Visual & UX
- [ ] Responsive: mobile (375px), tablet (768px), desktop (1280px+)
- [ ] Dark mode (system preference + toggle)
- [ ] Loading animations (skeleton/spinner, blank screens DEĞİL)
- [ ] Page transitions & micro-interactions (GSAP)
- [ ] Empty states (illustration veya CTA, "no data" değil)
- [ ] Error states (retry action, raw error text değil)
- [ ] Favicon + app icon set
- [ ] OG image (1200x630)
- [ ] Visual verification: screenshot her key page

## SEO & Meta
- [ ] Title, description, OG tags her page
- [ ] Sitemap.xml + robots.txt
- [ ] Canonical URLs
- [ ] Structured data (JSON-LD)

## Performance
- [ ] Images: next/image, WebP/AVIF, proper sizes
- [ ] Fonts: next/font, display swap
- [ ] CLS < 0.1 (no layout shift)
- [ ] Lazy load below-fold

## Production
- [ ] Env vars (.env.example)
- [ ] Error monitoring (Sentry vb)
- [ ] Analytics (Plausible/GA4/PostHog)
- [ ] Legal: privacy policy, cookie notice
- [ ] README + screenshots

## Deploy
- [ ] Live URL (Vercel/App Store/Railway)
- [ ] Custom domain veya clean subdomain
- [ ] SSL/HTTPS
- [ ] CI build pass (no warnings)

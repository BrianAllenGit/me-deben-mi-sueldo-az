# Definition of done, run 2026-12-06

- axe (wcag2a, 2aa, 21a, 21aa, 22aa, best-practice), Spanish and English, 375px and 1280px: 0 violations. Log: audit-report.txt.
- No sideways scroll or elements past the edge at 320, 375 and 768px; buttons at least 44px tall. Screenshots at 320, 375, 768 and 1280 in both languages: docs/screenshots.
- Lighthouse mobile (Docker, lighthouse 12.2.1), es and en: performance 100, accessibility 100, best-practices 100, SEO 100 (docs/screenshots/lighthouse.txt).
- Language toggle works; without JavaScript both languages show. No outside requests, no console errors (strict CSP).
- Head: title, description, canonical and og:url https://camino.earth/me-deben-mi-sueldo-az/, hreflang es/en/x-default, Open Graph, Twitter card, JSON-LD, sitemap, robots, llms.txt, manifest, icons.
- Not run: WebKit/Safari engine, keyboard walkthrough by a person, screen reader, native Spanish read (NEEDS-NATIVE-READ.md), reading azica.gov (blocked, SOURCES.md), Google Rich Results Test.

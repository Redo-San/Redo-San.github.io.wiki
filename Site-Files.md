# Site Files

Everything hosted at the host root of `redo-san.github.io`, file by file.

---

## Pages and styles

| File | Purpose |
| ---- | ------- |
| `index.html` | Branded landing page markup: hero, tool highlights, CTA into the app, full SEO (OG image + Twitter card, JSON-LD, canonical), security hardening (CSP / Referrer-Policy metas), PWA manifest + theme colors, Google site verification, theme/language toggles |
| `style.css` | Base styles extracted from the page: design tokens (dark/light), layout components, brand-mark theme swap, accessibility helpers |
| `responsive.css` | Phone/tablet adaptation mirroring the main project's approach: safe-area insets, touch ergonomics (44px targets), breakpoints at ≤380 / ≤767 / landscape-short / 768–1023 / ≥1200. Deferred via the `media=print` pattern |
| `404.html` | Smart fallback served by GitHub Pages for every unmatched path — maps unknown paths onto `/RedoSan-Authenticity/<path>` so deep links survive. `noindex` |

---

## SEO and discovery

| File | Purpose |
| ---- | ------- |
| `robots.txt` | Host-root robots policy (crawlers fetch `robots.txt` at the host root only) declaring the absolute project sitemap |
| `sitemap.xml` | Host-root **sitemap index** (root landing pages + the project sitemap) so tools resolving `/sitemap.xml` against the bare host get a parseable file instead of a 404 |
| `root-pages.xml` | URL set for host-root pages; referenced by the index above |
| `llms.txt` | Structured summary for AI crawlers (emerging convention): tool catalog with canonical URLs |
| `humans.txt` | Site/team credits in the classic humans.txt format |

---

## Security

| File | Purpose |
| ---- | ------- |
| `.well-known/security.txt` | RFC 9116 security contact file (Contact ×2, Expires, Preferred-Languages, Canonical, Policy) |
| `index.html` metas | Content-Security-Policy and Referrer-Policy hardcoded in the page head |
| `.github/workflows/codeql.yml` | CodeQL analysis on the repository |
| `.github/dependabot.yml` | Weekly dependency updates for Actions/npm ecosystems |

> `.nojekyll` is what keeps `/.well-known/` servable — without it, Jekyll silently drops dot-folders and `security.txt` would 404. See [[Deployment]].

---

## PWA and brand assets

| File | Purpose |
| ---- | ------- |
| `manifest.webmanifest` | PWA manifest with 192/512 px icons including a maskable variant |
| `icon-192.png`, `icon-512.png` | Generated brand icons |
| `og-image.png` | 1200×630 social card |
| `favicon.ico`, `assets/logo.webp` | Legacy favicon and hero logo served from the host root |

---

## Source

| File | Purpose |
| ---- | ------- |
| `README.md` | Repository readme (source of this wiki's content) |
| `.github/workflows/*` | CodeQL + Pages deployment workflows |

---

## Related

- [[Home]]
- [[Deployment]]
- [RedoSan-Authenticity wiki](https://github.com/Redo-San/RedoSan-Authenticity/wiki)

# Redo-San.github.io

**The user site owning the host root of [redo-san.github.io](https://redo-san.github.io/) — brand landing surface and host-root discovery files for the RedoSan ecosystem.**

> The main application lives one level deeper at [`/RedoSan-Authenticity/`](https://redo-san.github.io/RedoSan-Authenticity/), published by that project's own Pages workflow. This repository only hosts the landing page and discovery files; it does not build or mirror the app.

---

## Purpose

| Concern | This repository | [RedoSan-Authenticity](https://github.com/Redo-San/RedoSan-Authenticity) |
| ------- | --------------- | ---------------------------------- |
| Host root `redo-san.github.io/` | Branded landing page (`index.html`) + `404.html` deep-link mapper | — |
| Host-root SEO/discovery | `robots.txt`, `sitemap.xml`, `root-pages.xml`, `llms.txt`, `humans.txt` | Project sitemap referenced from host root |
| Security contact | `.well-known/security.txt` (RFC 9116) | Security policy / advisories |
| PWA assets | `manifest.webmanifest`, icons, OG image | App itself (20+ tools) |
| Application code | — | Watermarking, fingerprinting, C2PA, DID, biometrics, CLI |
| Deployment | GitHub Pages from `main` of this repo | GitHub Pages workflow of the main repo |

---

## Live site

- **Host root**: [https://redo-san.github.io/](https://redo-san.github.io/) — landing page with hero, tool highlights, CTA into the app, full SEO (OG image + Twitter card, JSON-LD, canonical), CSP / Referrer-Policy metas, PWA manifest, Google site verification, theme and language toggles.
- **Application**: [https://redo-san.github.io/RedoSan-Authenticity/](https://redo-san.github.io/RedoSan-Authenticity/) — the 20+ tool suite.

---

## Repository facts

| Field | Value |
| ----- | ----- |
| Language | HTML |
| Default branch | `main` |
| Deployment | GitHub Pages (static, no build step) |
| Jekyll | Disabled via `.nojekyll` (required — see [[Deployment]]) |
| License | GPL-2.0 (project licensing) |
| Homepage | https://redo-san.github.io |

---

## Wiki pages

- [[Site Files]] — file-by-file reference for everything hosted at the host root
- [[Deployment]] — Pages setup, 404 mapping, SEO/discovery files, security contact, PWA assets

---

## Related

- [RedoSan-Authenticity wiki](https://github.com/Redo-San/RedoSan-Authenticity/wiki) — the main project documentation
- [Redo-San wiki](https://github.com/Redo-San/Redo-San/wiki) — profile and toolkit overview
- [Repository](https://github.com/Redo-San/Redo-San.github.io)
